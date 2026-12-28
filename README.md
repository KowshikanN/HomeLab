# Homelab Infrastructure & Operations

Self-hosted homelab running **OPNsense** routing/DHCP, **Proxmox VE** virtualization, **Docker Compose** application stacks, and **Authentik** single sign-on behind **Nginx Proxy Manager (NPM)**, with **Tailscale** on **OPNsense** for encrypted remote access.

---

## System Architecture

```mermaid
graph TD
    subgraph WAN_Edge [WAN Ingress]
        ISP[ISP Modem / WAN]
    end

    subgraph Switching [Managed Switch]
        SW[TP-Link Managed Switch<br/>192.168.1.2]
    end

    subgraph Firewall [Edge Firewall, DHCP & Tailscale]
        OPN[OPNsense Firewall<br/>Dell OptiPlex Micro<br/>192.168.1.1]
        TS[Tailscale Subnet Router<br/>OPNsense]
    end

    subgraph Hypervisor [Virtualization Host: pve01]
        PVE[Proxmox VE<br/>Dell OptiPlex Micro<br/>192.168.1.10]
        VM100[Ubuntu Server VM<br/>192.168.1.150]
        LXC102[Crafty-Controller LXC 102<br/>192.168.1.151]
    end

    subgraph Docker_Stack [Docker Services on Ubuntu Server VM]
        NPM[Nginx Proxy Manager<br/>Ports 80 / 443 / 81]
        AUTH[Authentik 2026.11.0<br/>Port 9000]
        PDF[Stirling-PDF<br/>Port 8085]
        DOZZLE[Dozzle<br/>Port 8080]
        KUMA[Uptime Kuma<br/>Port 3001]
        HOME[Homepage]
        WUD[What's Up Docker - WUD]
    end

    ISP -->|Port 1: Untagged VLAN 99| SW
    SW -->|Port 2: Trunk VLAN 10, 99| OPN
    SW -->|Port 3: Untagged VLAN 10| PVE
    OPN --> TS
    PVE --> VM100
    PVE --> LXC102
    VM100 --> NPM
    VM100 --> AUTH
    VM100 --> PDF
    VM100 --> DOZZLE
    VM100 --> KUMA
    VM100 --> HOME
    VM100 --> WUD
```

---

## Hardware & Network Layout

### Nodes & Switch
* **Edge Firewall (`gw-fw-01`):** Dell OptiPlex Micro running OPNsense (`192.168.1.1`), handling 802.1Q routing, Kea DHCPv4, DNS, firewall rules, and Tailscale remote access.
* **Hypervisor (`pve01`):** Dell OptiPlex Micro running Proxmox VE (`192.168.1.10`), hosting KVM VMs and LXC containers.
* **Managed Switch (`sw-core-01`):** TP-Link 8-port managed switch (`192.168.1.2`) enforcing VLAN segmentation.
* **Workstation (`wkst-mgmt-01`):** Management workstation / laptop on the LAN for administration and development.

### VLAN & Addressing
* **Subnet:** `192.168.1.0/24` (Gateway: `192.168.1.1`).
* **VLAN 10 (`LAN`):** Internal homelab and client traffic; tagged on the OPNsense trunk port and untagged on switch access ports.
* **VLAN 99 (`WAN`):** Upstream ISP link; untagged on the WAN switch port and tagged on the OPNsense trunk port.
* **Kea DHCPv4 Reservation (`192.168.1.150`):** The Ubuntu Server VM (`02:11:22:33:44:55`) is pinned to `192.168.1.150` via a static reservation in **Services -> Kea DHCP -> Kea DHCPv4 -> Reservations** outside the dynamic pool, with **Match client-id** unchecked on the LAN subnet so Kea matches by MAC address instead of client DUID.

---

## Hosted Services & Reverse Proxy

All web services are exposed through **Nginx Proxy Manager** with SSL (`Force SSL`, `HTTP/2`, `HSTS`) and `*.homelab.example.com` hostnames:

| Service | Internal Target | Endpoint / Access | Auth & Proxy Notes |
| :--- | :--- | :--- | :--- |
| **Authentik** | `http://192.168.1.150:9000` | `https://auth.homelab.example.com` | Centralized IdP (`2026.11.0`); Base URL set to `https://auth.homelab.example.com`; WebSockets enabled. |
| **Stirling-PDF** | `http://192.168.1.150:8085` | `https://pdf.homelab.example.com` | Protected via Authentik Forward Auth; `client_max_body_size 100M` configured in NPM. |
| **Dozzle** | `http://192.168.1.150:8080` | `https://dozzle.homelab.example.com` | Protected via Authentik Forward Auth; WebSockets enabled for live container log streaming. |
| **Homepage** | Internal Docker stack | Homelab dashboard | Displays service status and links. |
| **Uptime Kuma** | `http://192.168.1.150:3001` | Private LAN / Tailscale | Uptime and endpoint monitoring (`2` tag tracked; avoid switching to `2-slim-rootless` without migrating data/permissions). |
| **WUD** | Internal Docker stack | Private LAN / Tailscale | Monitors container image updates; use WUD labels (`wud.watch=false` on PostgreSQL `16-alpine` and `wud.tag.include` on Uptime Kuma) to ignore unwanted tags. |
| **Crafty-Controller** | `https://192.168.1.151:8443` | Local Subnet | Game server management on unprivileged LXC 102 (Debian). |
| **Tailscale** | OPNsense (`192.168.1.1`) | WireGuard mesh | Encrypted remote access without opening admin ports on WAN. |

### Dashboard & Monitoring Snapshots
![Homepage Dashboard](docs/assets/Homepage.png)
![Uptime Kuma Status Board](docs/assets/Uptime_Kuma_status_board.png)

---

## Authentik Forward Auth Setup (NPM)

To protect a service (such as Stirling-PDF or Dozzle) with Authentik Forward Auth:

1. **Authentik Provider:** Create a **Proxy Provider** in **Applications -> Providers** using **Forward auth (single application)** and set **External host** to the service's full `https://` URL.
2. **Authentik Application & Outpost:** Create the **Application** linked to that provider, then edit **authentik Embedded Outpost** under **Applications -> Outposts** to include the application.
3. **NPM Proxy Host:**
   * Set **Scheme** to `http`, **Forward Hostname / IP** to `192.168.1.150`, and **Forward Port** to the target service port.
   * Enable **Websockets Support** and SSL options (`Force SSL`, `HTTP/2 Support`, `HSTS Enabled`).
   * Add the `/outpost.goauthentik.io` and `@goauthentik_proxy_signin` blocks in **Advanced** (pointing `proxy_pass` to `http://192.168.1.150:9000/outpost.goauthentik.io`).
   * Add a `/` **Custom Location** pointing to `http://192.168.1.150:<PORT>` with `auth_request /outpost.goauthentik.io/auth/nginx;`, `error_page 401 = @goauthentik_proxy_signin;`, and identity header forwarding.

---

## Operations, Updates & Backups

### Updating Docker Stacks Safely
1. Back up PostgreSQL before major Authentik upgrades:
   ```bash
   cd ~/docker/authentik
   cp docker-compose.yml docker-compose.yml.bak
   docker compose exec postgresql pg_dump -U authentik -d authentik -cC > "authentik-backup-$(date +%F).sql"
   ```
2. Pull updated images and recreate containers in each stack directory:
   ```bash
   docker compose pull
   docker compose up -d
   ```
3. Clean up unused images once everything is healthy:
   ```bash
   docker image prune -a -f
   ```

### Logs & Update Tracking
![Dozzle Container Logs](docs/assets/Dozzle.png)
![What's Up Docker (WUD) Updates](docs/assets/WUD.png)

### Clean Shutdown & Startup Order
* **Shut down:** Stop VMs/LXCs cleanly in Proxmox -> shut down `pve01` -> power off OPNsense -> power off the TP-Link switch.
* **Start up:** Power on the TP-Link switch -> boot OPNsense -> boot `pve01` (and confirm the Ubuntu Server VM acquires `192.168.1.150`).

### Backups & Triage
* Run regular Proxmox VM/LXC backups (`vzdump`) and keep copies of `~/docker/` Compose/env files and database dumps off the single host disk.
* When troubleshooting an outage, check switch link LEDs, test `ping -c 4 192.168.1.1`, verify `ip -br a` on the Ubuntu VM (`192.168.1.150`), confirm Tailscale status on OPNsense, and inspect container logs via Dozzle or `docker compose logs`.

---

## Repository Docs
<!-- * `docs/architecture-and-operations.md` — Full topology, hardware details, and incident runbook. -->
* [Authentik Setup Guide](docs/guides/authentik_setup_guide.md) — Step-by-step Authentik deployment and NPM Forward Auth walkthrough.
* [DNS & Kea DHCPv4 Cutover Runbook](docs/runbooks/dns-dhcp-cutover.md) — OPNsense VLAN 10 cutover, Kea reservations, Unbound DNS, and triage checks.

## Docker Stacks
* [Authentik](docs/stacks/authentik/docker-compose.yml) — Centralized IdP, PostgreSQL, and worker stack ([`.env.example`](docs/stacks/authentik/.env.example))
* [Dozzle](docs/stacks/dozzle/docker-compose.yml) — Real-time Docker container log viewer
* [Homepage](docs/stacks/homepage/docker-compose.yml) — Homelab dashboard
* [Nginx Proxy Manager](docs/stacks/npm/docker-compose.yml) — Reverse proxy and MariaDB stack ([`.env.example`](docs/stacks/npm/.env.example))
* [Stirling-PDF](docs/stacks/stirling-pdf/docker-compose.yml) — Self-hosted PDF toolkit
* [Uptime Kuma](docs/stacks/uptime-kuma/docker-compose.yml) — Service and endpoint monitoring
* [WUD (What's Up Docker)](docs/stacks/wud/docker-compose.yml) — Container image update tracker ([`.env.example`](docs/stacks/wud/.env.example))