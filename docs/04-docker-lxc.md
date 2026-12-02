# 4. Docker LXC container

All apps run in Docker inside **one Ubuntu LXC container**, which keeps the Proxmox host clean.

## Download the template

**local (pve) → CT Templates → Templates**, search `ubuntu`, choose **`ubuntu-24.04-standard`**, then **Download**.

| Version | Type | Support | Choice |
|---|---|---|---|
| 24.04 Noble | LTS | to 2029 | ✅ widest guide and Docker compatibility |
| 26.04 Resolute | LTS | to 2031 | fine |
| 26.10 | Interim | ~9 months | avoid for servers |

## Create the container (Create CT)

| Tab | Setting |
|---|---|
| General | CT ID `100`, hostname `docker`, **Unprivileged ✅**, **Nesting ✅**, strong root password |
| Template | `local` → `ubuntu-24.04-standard` |
| Disks | `local-lvm`, **32 GB** (8 GB default is too small for Docker) |
| CPU | 2 cores |
| Memory | 4096 MB, swap 512 MB |
| Network | `eth0` on `vmbr0`, IPv4 **static** `192.168.0.201/24`, gateway `192.168.0.1`, IPv6 none |
| DNS | Set to `192.168.0.1 1.1.1.1` (see note) |
| Confirm | Start after created |

**Why unprivileged:** root inside the container maps to an unprivileged user on the host, which limits the damage from a breach.
**Why nesting:** Docker needs it to run inside LXC.

## Install Docker

In the container console:

```bash
apt update && apt upgrade -y
apt install -y curl
curl -fsSL https://get.docker.com | sh
docker run hello-world   # prints "Hello from Docker!"
```

## App layout

One folder per app, all under `/opt/docker`, so a single directory backup covers every app's config and data:

```
/opt/docker/
├── pihole/
├── immich/        (planned)
└── vaultwarden/   (planned)
```

## Snapshots

**100 (docker) → Snapshots → Take Snapshot** at each milestone:

- `docker-installed`
- `pihole-installed`
