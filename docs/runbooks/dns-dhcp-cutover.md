# OPNsense DNS & Kea DHCPv4 Cutover Runbook

This documents the cutover to **OPNsense (`192.168.1.1`)** as the primary **Kea DHCPv4** and **DNS** server on **VLAN 10 (`LAN`)**, resolving subnet mismatches and pinning static infrastructure hosts (including the Ubuntu Server Docker host `VM100` at `192.168.1.150`).

---

## Topology & Target Addressing

| Device / Host | Role | VLAN | Target IP | Assignment |
| :--- | :--- | :--- | :--- | :--- |
| `gw-fw-01` (OPNsense) | Edge Firewall, Router, DHCP, DNS, Tailscale | Trunk (10, 99) | `192.168.1.1` | Static |
| `sw-core-01` (TP-Link TL-SG108E) | Managed 8-port Switch | Mgmt on 10 | `192.168.1.2` | Static |
| `pve01` (Proxmox VE) | Hypervisor | Untagged 10 | `192.168.1.10` | Static |
| `VM100` (Ubuntu Server) | Docker Host (NPM, Authentik, Monitoring) | Untagged 10 | `192.168.1.150` | Kea DHCPv4 Reservation (`02:11:22:33:44:55`) |
| `LXC 102` (Debian) | Crafty-Controller Game Server | Untagged 10 | `192.168.1.151` | Static / Reservation |

* **Subnet:** `192.168.1.0/24`
* **Default Gateway / DNS:** `192.168.1.1`
* **VLAN 99 (`WAN`):** Upstream ISP link (untagged on switch Port 1, tagged on OPNsense trunk Port 2).
* **VLAN 10 (`LAN`):** Internal homelab and client traffic (tagged on OPNsense trunk Port 2, untagged on access ports).

---

## Pre-Cutover Checklist

1. **Confirm physical cabling:**
   * ISP modem → TP-Link switch **Port 1** (Untagged VLAN 99).
   * OPNsense → TP-Link switch **Port 2** (Trunk: Tagged VLAN 10, 99).
   * `pve01` → TP-Link switch **Port 3** (Untagged VLAN 10).
2. **Back up OPNsense configuration:** **System → Configuration → Backups → Download configuration**.
3. **Disable competing DHCP servers:** Ensure the old router/ISP gateway is no longer handing out DHCP leases on VLAN 10.
4. **Record MAC addresses** for every host receiving a static reservation (example placeholder for `VM100`: `02:11:22:33:44:55`).

---

## Step 1: Configure Kea DHCPv4 on OPNsense

1. Navigate to **Services → Kea DHCP → Kea DHCPv4 → Settings**.
   * Check **Enabled** and select **LAN** under **Interfaces**.
   * Set the **Dynamic Pool** outside your static/reserved infrastructure block (e.g., `192.168.1.100` – `192.168.1.149` or `192.168.1.160` – `192.168.1.240`).
2. Configure the LAN subnet options (**Services → Kea DHCP → Kea DHCPv4 → Subnets**):
   * **Subnet:** `192.168.1.0/24`
   * **Routers (gateway):** `192.168.1.1`
   * **DNS servers:** `192.168.1.1`
   * **Domain name:** `homelab.example.com`
   * **Important:** Uncheck **Match client-id** so Kea matches reservations strictly by **MAC address** rather than Linux DHCP client DUIDs.
3. Add static reservations (**Services → Kea DHCP → Kea DHCPv4 → Reservations**):
   * **Subnet:** `192.168.1.0/24`
   * **IP Address:** `192.168.1.150`
   * **MAC Address:** `02:11:22:33:44:55` (replace with actual VM MAC)
   * **Hostname:** `ubuntu-docker-vm`
   * Click **Save** and **Apply**.

---

## Step 2: Configure DNS & Local Overrides

1. Navigate to **Services → Unbound DNS → General**:
   * Confirm **Enable Unbound** is checked and **Network Interfaces** includes **LAN**.
   * Confirm **DHCP registration** (or static override entries) is configured so local hostnames resolve cleanly.
2. Under **Services → Unbound DNS → Overrides → Host Overrides**, add entries for internal services if routing split-horizon DNS directly to Nginx Proxy Manager (`192.168.1.150`):
   * `auth.homelab.example.com` → `192.168.1.150`
   * `pdf.homelab.example.com` → `192.168.1.150`
   * `dozzle.homelab.example.com` → `192.168.1.150`
   * `dashboard.homelab.example.com` → `192.168.1.150`
3. Under **System → Settings → General**, verify upstream DNS resolvers are set and **Allow DNS server list to be overridden by DHCP/PPP on WAN** matches your intended upstream policy.
4. Click **Apply**.

---

## Step 3: Renew Leases & Verify Cutover

### On Linux (`VM100` Ubuntu Server)

Renew the DHCP lease and verify IP, gateway, and DNS:

```bash
sudo netplan apply
ip -br a
ip route
```

*Verification:* Primary interface holds `192.168.1.150/24` with default route via `192.168.1.1`.

### On Windows Management Workstation (`wkst-mgmt-01`)

Release, renew, and flush DNS cache:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ipconfig /all
```

*Verification:* IPv4 address is in `192.168.1.0/24`, Default Gateway is `192.168.1.1`, and DNS Servers show `192.168.1.1`.

### Connectivity & Resolution Checks

```bash
ping -c 4 192.168.1.1
ping -c 4 192.168.1.150
nslookup auth.homelab.example.com 192.168.1.1
```

*Verification:* Zero packet loss to gateway/host and DNS resolves `*.homelab.example.com` to `192.168.1.150`.

---

## Troubleshooting Common Post-Cutover Issues

* **`DNS_PROBE_FINISHED_NXDOMAIN` / `ERR_NAME_NOT_RESOLVED`:**
  * Confirm client DNS points to `192.168.1.1`, flush local DNS cache, and verify Unbound DNS is running on OPNsense (**Lobby → Dashboard → Services**).
* **VM receives wrong IP instead of `192.168.1.150`:**
  * Double-check **Match client-id** is unchecked on the Kea DHCPv4 LAN subnet.
  * Confirm the reserved IP sits **outside** the dynamic DHCP pool.
* **No internet / subnet mismatch (e.g., `192.168.2.x` vs `192.168.1.x`):**
  * Verify switch port VLAN tagging (`Port 1`: Untagged 99, `Port 2`: Tagged 10/99, `Port 3`: Untagged 10) and confirm no stale static IP is left on the client NIC.