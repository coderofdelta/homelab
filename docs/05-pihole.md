# 5. Pi-hole (network-wide ad blocking)

Pi-hole is a DNS server that blocks ads, trackers and malicious domains for every device that uses it.

## Free port 53

Ubuntu's `systemd-resolved` listens on port 53, which Pi-hole needs:

```bash
sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
systemctl restart systemd-resolved
```

> ⚠️ Do **not** symlink `/etc/resolv.conf` to `/run/systemd/resolve/resolv.conf` in a Proxmox LXC. It broke DNS; see [troubleshooting](troubleshooting.md).

## Deploy

```bash
mkdir -p /opt/docker/pihole && cd /opt/docker/pihole
nano compose.yaml        # contents: services/pihole/compose.yaml in this repo
docker compose up -d
```

Set the admin password **interactively**, so it isn't stored in the compose file:

```bash
docker exec -it pihole pihole setpassword
```

Dashboard: `http://192.168.0.201/admin`

## Configuration

| Setting | Value | Why |
|---|---|---|
| Upstream DNS | **Quad9 (filtered, DNSSEC)**, IPv4 only | Privacy (Swiss non-profit), malware blocking, DNSSEC validation, no ECS |
| Blocklists | Default + **HaGeZi Pro** | Broad ad, tracker and malware coverage with few false positives |
| Custom DNS servers | None | Prevents queries bypassing Quad9 |

Adding a blocklist: **Lists → Address** (paste URL) → **Add blocklist**, then **Tools → Update Gravity → Update**.

```
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/domains/pro.txt
```

## Rollout plan

1. ✅ **One test client** (laptop DNS set to `192.168.0.201`) for a few days.
2. ⬜ Whole network through the router's DHCP DNS setting, **with a fallback** so the internet still works if the server is down.

## Reading the query log

| Entry | Meaning |
|---|---|
| ☁ green | Forwarded to Quad9 |
| Other green | Answered from cache (µs response times) |
| 🚫 `static.doubleclick.net` | Real ad block (Google ad network) |
| 🚫 `mask.icloud.com` | **Deliberate:** disables iCloud Private Relay on this network so Apple devices can't bypass Pi-hole |
| 🚫 `_dns.resolver.arpa` (SVCB) | **Deliberate:** blocks DDR (Discovery of Designated Resolvers), stopping clients from auto-upgrading to encrypted DNS that would bypass Pi-hole |

Typical home block rate: **10–30%**.

## Security takeaways

- **DNS logs are a key detection source:** malware "calling home" shows up here, which is why SIEMs collect them.
- **Encrypted DNS (DoH/DoT) can bypass security filtering**, and enterprises control it for the same reason.
- **Secrets stay out of config files:** files get backed up, copied and committed.
