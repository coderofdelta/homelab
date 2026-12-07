# 8. Vaultwarden (self-hosted password manager)

Vaultwarden is a lightweight, Bitwarden-compatible server. The official Bitwarden apps and browser extensions connect to it.

**URL:** `https://vault.home.example.uk` (LAN only for now)

## Deploy

1. Pi-hole **Local DNS Records**: `vault.home.example.uk` → `192.168.0.201`
2. `/opt/docker/vaultwarden/compose.yaml` (see `services/vaultwarden/compose.yaml`), then `docker compose up -d`
3. NPM proxy host: `vault.home.example.uk` → `http://192.168.0.201:8222`, Websockets **on** (live sync), Block Common Exploits, **LAN only** access list, wildcard cert, Force SSL, HTTP/2
4. Create the household account(s) in the web vault
5. Close registration: `SIGNUPS_ALLOWED: "false"` → `docker compose up -d`
6. Enable **two-step login** (authenticator app); recovery code stored **outside** the vault

## Clients

Bitwarden browser extension / mobile app → on the login screen choose **Self-hosted** → server URL `https://vault.home.example.uk`.

> ⚠️ Don't create an account on bitwarden.com by mistake. That's Bitwarden's own cloud, a separate service.

## Security decisions

| Control | Reason |
|---|---|
| HTTPS only (wildcard cert via NPM) | Vault clients require it; credentials encrypted in transit |
| Sign-ups disabled | Nobody else on the network can register (attack surface) |
| 2FA on the account | Master password alone isn't enough |
| LAN-only access list | Not reachable from the internet |
| Nightly backup of CT 100 | Vault data included |
| Master password not recoverable | Written down and stored physically; no reset exists |

## Not yet

- **No bulk import** of existing passwords until remote access (Tailscale) and an **off-site, tested backup** exist. A password vault on one SSD is a single point of failure, so the existing password manager runs in parallel for now.
- Admin panel (`ADMIN_TOKEN`) left disabled. It isn't needed, and fewer features means less attack surface.
