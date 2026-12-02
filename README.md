# 🏠 Homelab

A self-hosted home server built on a Lenovo ThinkCentre M710q Tiny, running Proxmox VE. It provides family services (ad blocking, and later photos, passwords and media) and is a hands-on lab for **DevOps, cloud and security** skills.

> Built and documented step by step. Every problem hit along the way is recorded in [troubleshooting](docs/troubleshooting.md).

---

## 📦 Hardware

| Component | Detail |
|---|---|
| Model | Lenovo ThinkCentre M710q Tiny (ex-corporate, bought used on eBay) |
| CPU | Intel Core i5-7500T (4 cores, 2.7–3.3 GHz, 35W) |
| RAM | 32 GB DDR4-2400 (HyperX Impact 2×16GB kit, upgraded from stock) |
| Storage | 256 GB SanDisk SATA SSD (2× M.2 slots free for expansion) |
| Network | 1 GbE Intel (e1000e) → Virgin Media Hub |
| Power | APC Back-UPS ES 700 (battery-backed outlet) |
| Idle power | ~8–15 W |

## 🌐 Network

| Device | IP | Role |
|---|---|---|
| Virgin Media Hub | 192.168.0.1 | Router / gateway |
| Proxmox host (`pve`) | 192.168.0.250 | Hypervisor (web UI on :8006) |
| CT 100 `docker` | 192.168.0.201 | Ubuntu 24.04 LXC running Docker |

```
Internet
   │
Virgin Media Hub (192.168.0.1)
   │
   ├── Laptop / phones (DHCP)
   │
   └── Proxmox VE host "pve" (192.168.0.250)
          └── LXC 100 "docker" (192.168.0.201)
                 └── Pi-hole (Docker) ── upstream: Quad9 (filtered, DNSSEC)
```

## 🧰 Stack

| Layer | Technology |
|---|---|
| Hypervisor | Proxmox VE 9.3 (Debian 13 "trixie") |
| Container host | Ubuntu 24.04 LTS LXC (unprivileged, nesting enabled) |
| Container runtime | Docker + Docker Compose |
| DNS / ad blocking | Pi-hole v6 + HaGeZi Pro blocklist, Quad9 upstream |

## ✅ Progress

- [x] Hardware: RAM upgrade to 32 GB, BIOS configured (VT-x, VT-d, power-on after power loss, Secure Boot off)
- [x] Proxmox VE 9.3 installed with a static IP
- [x] Repositories: enterprise disabled, no-subscription enabled, Debian repos enabled
- [x] Host fully updated
- [x] Ubuntu 24.04 LXC with Docker
- [x] Pi-hole deployed with Docker Compose (tested on one client)
- [x] Upstream DNS switched from Google to Quad9 (filtered, DNSSEC)
- [x] Snapshots taken at each milestone
- [ ] DHCP reservations on the router for .250 and .201
- [ ] Pi-hole for the whole network (with a fallback DNS)
- [ ] Tailscale for secure remote access
- [ ] Vaultwarden (password manager)
- [ ] Immich (photo backup)
- [ ] Scheduled Proxmox backups + off-site copy to AWS S3
- [ ] Reverse proxy with real TLS certificates (Nginx Proxy Manager / Caddy + Let's Encrypt)
- [ ] UPS integration with NUT for clean automatic shutdown
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Security lab: Wazuh SIEM

## 📚 Documentation

1. [Hardware & BIOS](docs/01-hardware.md)
2. [Proxmox installation](docs/02-proxmox-install.md)
3. [Post-install: repositories & updates](docs/03-post-install.md)
4. [Docker LXC container](docs/04-docker-lxc.md)
5. [Pi-hole](docs/05-pihole.md)
6. [Troubleshooting log](docs/troubleshooting.md)

## 🧠 Skills practised

- **Virtualisation:** Proxmox VE, LXC containers, snapshots, resource allocation
- **Linux administration:** Debian/Ubuntu, `apt`, systemd, networking, DNS resolution
- **Containers:** Docker, Docker Compose, persistent volumes
- **Networking:** static IP planning, subnets (CIDR), gateways, DNS
- **Security:** patch management, least privilege (unprivileged containers), secrets kept out of config files, DNS filtering, DNSSEC, preventing DNS bypass (DoH discovery, iCloud Private Relay)
- **Troubleshooting:** systematic diagnosis of DNS and connectivity faults

## 🔐 Security notes

- No passwords or secrets are stored in this repository.
- The Proxmox and Pi-hole web interfaces are reachable **only on the local network**; nothing is port-forwarded to the internet.
- Remote access will be added through Tailscale (WireGuard-based VPN), not by opening router ports.
