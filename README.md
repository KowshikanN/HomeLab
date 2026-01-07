# HomeLab
---
# Proxmox VE Infrastructure & Virtualization

## 🏗️ Hardware Architecture

- **Node Name:** `pve-01`
- **Model:** Dell OptiPlex 7040 Micro (SFF)
- **CPU:** Intel® Core™ i5-6500T (4C/4T @ 2.50GHz)
- **Memory:** 16GB DDR4 2133MHz
- **Storage:** 256GB NVMe SSD (Boot/VMZ) + [Add Secondary Storage if any]
- **Power Management:** 65W OEM Adapter monitored for thermal stability under 24/7 load.

## 🛠️ Hypervisor Configuration

- **Environment:** Proxmox VE 8.x (Debian-based)
- **Networking:** \* **Bridge:** `vmbr0` (Linux Bridge)
  - **Address:** `<PRIVATE_STATIC_IP>` (Management Interface)
- **Optimization:**
  - Implemented **lm-sensors** for real-time CPU thermal monitoring.
  - Configured **LXC Containers** for lightweight service isolation.

## 🛡️ Security & Maintenance

- **Access Control:** Restricted Web GUI access to internal network and encrypted tunnels only.
- **Monitoring:** Custom shell scripts implemented to track CPU package temperatures and resource overhead.
- **Troubleshooting:** Managed "Out-of-Band" via Tailscale SSH when physically disconnected from the LAN.
