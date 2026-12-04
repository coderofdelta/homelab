# 6. Reverse proxy & HTTPS (Nginx Proxy Manager + Let's Encrypt)

Every homelab service is now reached by name over HTTPS with a trusted certificate, and **nothing is exposed to the internet**.

| Before | After |
|---|---|
| `http://192.168.0.201/admin` ("Not Secure") | `https://pihole.home.example.uk/admin` 🔒 |
| `https://192.168.0.250:8006` (self-signed warning) | `https://proxmox.home.example.uk` 🔒 |
| `http://192.168.0.201:81` | `https://npm.home.example.uk` 🔒 |

## How it fits together

```
Browser ──HTTPS──> Nginx Proxy Manager (192.168.0.201:443)
                      ├──> Pi-hole   http://192.168.0.201:8080
                      ├──> Proxmox   https://192.168.0.250:8006
                      └──> NPM UI    http://192.168.0.201:81

Name lookup:   *.home.example.uk ──> Pi-hole local DNS ──> 192.168.0.201
Certificate:   Let's Encrypt wildcard *.home.example.uk, proved via Cloudflare DNS-01
```

## Why

- **Encrypts admin logins on the LAN**; before this, the Pi-hole password crossed Wi-Fi in plain text.
- **No browser warnings**, so nobody gets used to clicking through them.
- **Required for Vaultwarden** (password managers need HTTPS).
- **Cloud parallel:** Route 53 (DNS) + ACM (certificates) + ALB (reverse proxy).

## 1. Domain & Cloudflare

- Registered a personal domain (shown here as `example.uk`) at a registrar, added it to **Cloudflare (Free plan)** and switched the nameservers to Cloudflare.
- Cleaned the imported records: deleted the registrar's parked-page `A` records, the `www` CNAME and `_domainconnect`.
- **Kept DMARC** and **added SPF `v=spf1 -all`** at `@`, so nobody can send spoofed email "from" example.uk.
- **No public DNS records for homelab services.** Names exist only in Pi-hole, so the internal layout stays private.
- Cloudflare account protected with **2FA**.

## 2. API token (least privilege)

| Setting | Value |
|---|---|
| Name | `NPM DNS - example.uk` |
| Permission | Zone → **DNS: Edit** only |
| Resources | **Specific zone: example.uk** |
| Expiry | **1 year** (rotation reminder set) |
| IP filtering | None (home IP is dynamic) |

The token lives only in the password manager and in NPM. **Never in this repo.**

## 3. Free port 80 on CT 100

Pi-hole's web UI moved from `80` to `8080` so NPM can use 80/443 (`services/pihole/compose.yaml`):

```yaml
      - "8080:80/tcp"
```

## 4. Deploy Nginx Proxy Manager

```bash
mkdir -p /opt/docker/npm && cd /opt/docker/npm
nano compose.yaml        # contents: services/npm/compose.yaml
docker compose up -d
```

Admin UI on `:81`. The default login was replaced with a strong, unique account on first sign-in.

## 5. Wildcard certificate

**Certificates → Add → Let's Encrypt via DNS**

- Domains: `*.home.example.uk`, `home.example.uk`
- Key type: **ECDSA 256**
- DNS provider: **Cloudflare**; credentials: `dns_cloudflare_api_token=<token>`

Result: a valid certificate for 90 days, renewed automatically by NPM.

**Why a wildcard:** every certificate is published in public **Certificate Transparency** logs. A wildcard hides individual service names.

## 6. Local DNS (Pi-hole)

**Settings → Local DNS Records**

| Domain | IP |
|---|---|
| `pihole.home.example.uk` | 192.168.0.201 |
| `proxmox.home.example.uk` | 192.168.0.201 |
| `npm.home.example.uk` | 192.168.0.201 |

All point to NPM, which forwards each name to the right service.

## 7. Proxy hosts

| Domain | Scheme | Forward to | Websockets |
|---|---|---|---|
| `pihole.home.example.uk` | http | 192.168.0.201:8080 | On |
| `proxmox.home.example.uk` | **https** | 192.168.0.250:8006 | **On** (VM/CT consoles) |
| `npm.home.example.uk` | http | 192.168.0.201:81 | On |

On every host: **Block Common Exploits**, SSL = `*.home.example.uk`, **Force SSL**, **HTTP/2**. HSTS is off for now.

## Risk register

| Risk | Mitigation | Status |
|---|---|---|
| Cloudflare token leaked → DNS changes / rogue certs | Scoped to one zone, DNS edit only, 1-year expiry, stored in password manager | ✅ |
| Cloudflare/domain account takeover | 2FA, auto-renew | ✅ |
| NPM default credentials | Changed at first login | ✅ |
| NPM as single gateway | Updated, LAN-only, each app keeps its own login | ✅ |
| Service names leaked via CT logs | Wildcard certificate | ✅ |
| Internal layout in public DNS | Names only in Pi-hole local DNS | ✅ |
| Internet exposure | **No port forwarding** on the router; remote access will use Tailscale | ✅ |
| "Publicly Accessible" access list | Reachable from LAN only; next step: an access list allowing `192.168.0.0/24` | ⬜ |
| Token expiry breaks renewals | Rotation reminder for Nov 2027 | ✅ |
