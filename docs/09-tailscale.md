# 9. Tailscale: secure remote access (zero-trust)

Phone and laptop reach every homelab service **from anywhere**, with **no router ports opened**.

```
iPhone (100.x, on 5G) ──WireGuard──> CT 100 "docker" (100.x, subnet router)
                                         ├── advertises 192.168.0.0/24
                                         └── Pi-hole = DNS for all Tailscale devices
```

## Setup

| Step | Detail |
|---|---|
| Account | Personal tailnet, sign-in via GitHub (2FA). Didn't grant org access. |
| TUN device | CT 100 → Resources → Add → **Device Passthrough** `/dev/net/tun`, then reboot CT. One device granted; the container stays **unprivileged**. |
| Install | `curl -fsSL https://tailscale.com/install.sh \| sh` |
| IP forwarding | `/etc/sysctl.d/99-tailscale.conf`: `net.ipv4.ip_forward = 1`, `net.ipv6.conf.all.forwarding = 1` |
| Join | `tailscale up --advertise-routes=192.168.0.0/24 --accept-dns=false` |
| Approve route | Admin console → Machines → docker → Edit route settings → tick `192.168.0.0/24` (routes need **explicit approval**) |
| Key expiry | Disabled **for the server only**; phones/laptops keep expiry |
| DNS | Admin → DNS → nameserver = CT 100's Tailscale IP, **Override DNS servers** on. Split DNS off, so all lookups go via Pi-hole. |
| Clients | Tailscale app on iPhone + Mac, "Use Tailscale subnets" and "Use Tailscale DNS" on |
| Vault | Bitwarden app → Self-hosted → `https://vault.home.example.uk` |

## Result (tested on 5G, Wi-Fi off)

- ✅ `https://pihole.home.example.uk` loads with a valid certificate
- ✅ Bitwarden app syncs with Vaultwarden
- ✅ Pi-hole ad blocking applies on mobile data

## Security notes

| Control | Why |
|---|---|
| No port forwarding | Nothing exposed to the internet; identity-based access instead (zero trust) |
| Identity provider with 2FA | The tailnet login is the key to the whole network |
| Manual route approval | A compromised device can't silently expose a network |
| NPM access list allows only `192.168.0.0/24` + the Docker gateway that Tailscale traffic arrives from (`/32`) | Narrowest rule that works (see troubleshooting 18) |
| Lost device | Remove it from the Machines page; access cut immediately |
