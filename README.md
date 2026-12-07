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
| CT 100 `docker` | 192.168.0.201 | Ubuntu 24.04 LXC running Docker (Pi-hole, Nginx Proxy Manager) |

| Service | URL |
|---|---|
| Proxmox | https://proxmox.home.example.uk |
| Pi-hole | https://pihole.home.example.uk/admin |
| Nginx Proxy Manager | https://npm.home.example.uk |
| Vaultwarden | https://vault.home.example.uk |

> These names resolve **only inside my home network** (Pi-hole local DNS). Nothing is exposed to the internet.

```
Internet
   │
Virgin Media Hub (192.168.0.1)
   │
   ├── Laptop / phones (DHCP)
   │
   └── Proxmox VE host "pve" (192.168.0.250)
          └── LXC 100 "docker" (192.168.0.201)
                 ├── Vaultwarden (Docker) ── password manager
                 ├── Nginx Proxy Manager (Docker) ── HTTPS for *.home.example.uk
                 └── Pi-hole (Docker) ── upstream: Quad9 (filtered, DNSSEC)
```

## 🧰 Stack

| Layer | Technology |
|---|---|
| Hypervisor | Proxmox VE 9.3 (Debian 13 "trixie") |
| Container host | Ubuntu 24.04 LTS LXC (unprivileged, nesting enabled) |
| Container runtime | Docker + Docker Compose |
| DNS / ad blocking | Pi-hole v6 + HaGeZi Pro blocklist (~305k domains), Quad9 upstream |
| Password manager | Vaultwarden (Bitwarden-compatible) |
| Remote access | Tailscale (WireGuard) subnet router in CT 100 |
| Backups | Proxmox vzdump, nightly 03:00, keep-last=3 |
| Reverse proxy / TLS | Nginx Proxy Manager + Let's Encrypt wildcard (Cloudflare DNS-01) |

## ✅ Progress

- [x] Hardware: RAM upgrade to 32 GB, BIOS configured (VT-x, VT-d, power-on after power loss, Secure Boot off)
- [x] Proxmox VE 9.3 installed with a static IP
- [x] Repositories: enterprise disabled, no-subscription enabled, Debian repos enabled
- [x] Host fully updated
- [x] Ubuntu 24.04 LXC with Docker
- [x] Pi-hole deployed with Docker Compose
- [x] Pi-hole rolled out per device (Mac, Hisense TV); HaGeZi Pro blocklist loaded
- [x] Upstream DNS switched from Google to Quad9 (filtered, DNSSEC)
- [x] Snapshots taken at each milestone
- [ ] Pi-hole for the whole network (with a fallback DNS)
- [x] Tailscale subnet router: remote access + Pi-hole DNS from anywhere, no open ports
- [x] Vaultwarden with HTTPS + Bitwarden extension (self-hosted)
- [x] Vaultwarden sign-ups closed and 2FA enabled
- [ ] Immich (photo backup)
- [x] Nightly Proxmox backups (keep 3)
- [ ] Test-restore backup (DR test)
- [ ] Off-site backup copy to AWS S3
- [x] Domain `example.uk` on Cloudflare, SPF/DMARC anti-spoofing records
- [x] Nginx Proxy Manager with a Let's Encrypt wildcard certificate (DNS-01, scoped API token)
- [x] HTTPS for Proxmox, Pi-hole and NPM via local DNS names
- [x] NPM access list restricting all services to the LAN
- [x] DHCP pool shrunk to .10–.199 so static IPs can't clash
- [ ] UPS integration with NUT for clean automatic shutdown
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Security lab: Wazuh SIEM

## 📚 Documentation

1. [Hardware & BIOS](docs/01-hardware.md)
2. [Proxmox installation](docs/02-proxmox-install.md)
3. [Post-install: repositories & updates](docs/03-post-install.md)
4. [Docker LXC container](docs/04-docker-lxc.md)
5. [Pi-hole](docs/05-pihole.md)
6. [Reverse proxy & HTTPS](docs/06-reverse-proxy-https.md)
7. [Backups & hardening](docs/07-backups-and-hardening.md)
8. [Vaultwarden](docs/08-vaultwarden.md)
9. [Tailscale remote access](docs/09-tailscale.md)
10. [Troubleshooting log](docs/troubleshooting.md)

## 🧠 Skills practised

- **Virtualisation:** Proxmox VE, LXC containers, snapshots, resource allocation
- **Linux administration:** Debian/Ubuntu, `apt`, systemd, networking, DNS resolution
- **Containers:** Docker, Docker Compose, persistent volumes
- **PKI & web:** TLS, Let's Encrypt, ACME DNS-01 challenge, wildcard certificates, reverse proxying, websockets
- **Networking:** static IP planning, subnets (CIDR), gateways, DNS
- **Security:** patch management, least privilege (unprivileged containers), secrets kept out of config files, DNS filtering, DNSSEC, preventing DNS bypass (DoH discovery, iCloud Private Relay), least-privilege API tokens, key rotation, SPF/DMARC, Certificate Transparency awareness, a documented risk register
- **Troubleshooting:** systematic diagnosis of DNS and connectivity faults

## 🔐 Security notes

- No passwords, API tokens or certificates are stored in this repository (`.gitignore` excludes app data and certificate folders).
- The Proxmox and Pi-hole web interfaces are reachable **only on the local network**; nothing is port-forwarded to the internet.
- Remote access will be added through Tailscale (WireGuard-based VPN), not by opening router ports.
