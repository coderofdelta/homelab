# 7. Backups & hardening quick wins

## Nightly backups (Proxmox)

**Datacenter → Backup → Add**

| Setting | Value | Why |
|---|---|---|
| Storage | `local` | 72 GB directory storage on the SSD |
| Schedule | `03:00` daily | Quiet time on the network |
| Selection | CT 100 (`docker`) | Holds every app: Pi-hole, NPM (certs), Vaultwarden |
| Mode | **Snapshot** | Container keeps running during the backup |
| Compression | ZSTD | Fast and small |
| Retention | **keep-last=3** | Three nights of history; older ones pruned automatically |

First manual run: **finished in 53 s, status OK** (`vzdump:100`).

**Limits (known and accepted for now):**
- Backups sit on the **same SSD** as the container. They protect against mistakes, not a dead disk.
- Next: an off-site copy to AWS S3 (3-2-1 rule).

## DR test: restore drill (7 Dec 2026)

**Goal:** prove the nightly backup can rebuild every app without touching production.

| Step | Detail |
|---|---|
| Restore from | **local → Backups** (not CT 100 → Backup, which would overwrite the live container) |
| Target | **CT 999**, `local-lvm`, **Unique** ticked (new MAC), hostname `docker-restore-test`, not auto-started |
| Isolation | IP changed to `192.168.0.209/24` **before** first boot to avoid clashing with live `.201` |
| Verify | `hostname -I` → .209; `docker ps` → **npm Up, pihole Up (healthy)**; `ls /opt/docker` |
| Clean up | CT 999 shut down and destroyed (purge + unreferenced disks) |

**Result:** ✅ NPM (config + certificates) and Pi-hole (lists + settings) restored and running. Backup size 1.56 GB; restore completed in minutes.

**Finding (RPO gap):** Vaultwarden was **missing** from the restore. It had been installed *after* the 12:13 backup, so the vault was in no backup at all.
**Fix:** immediate manual backup of CT 100. **Lesson:** after any significant change (new app, imported data), run **Backup now** instead of waiting for 03:00.

| Term | Meaning here |
|---|---|
| **RPO** (Recovery Point Objective) | Max data loss accepted, currently **up to 24 h** (nightly backups) |
| **RTO** (Recovery Time Objective) | Time to restore service, **minutes** for CT 100 from local backup |

## NPM access list: LAN only

**Access Lists → Add**: name `LAN only`, rule **allow `192.168.0.0/24`** (everything else denied), no extra auth.
Applied to every proxy host, so admin UIs answer only to the home network (403 for anything else).
When Tailscale is added, its range `100.64.0.0/10` must be allowed too.

## DHCP range vs static IPs (Virgin Media Hub 5)

Static addresses (.201, .250) sat inside the hub's DHCP pool (`.10` + 245 devices → .10–.254), so the hub could hand them to another device and cause an IP conflict.

**Fix:** **Advanced settings → DHCP**: start `192.168.0.10`, **Number of CPEs = 190** → pool is **.10–.199**.
- "Number of CPEs" is a **count from the start address**, not the last address (199 would have ended at .208 and still covered .201).
- Static range **.200–.254** is now reserved by convention: `.201` docker, `.250` Proxmox; TV to move to `.210`.
- Never apply with a blank start-address field ("192.168.0. is not a valid IP").

## Proxmox audit trail

The Cluster log records every `successful auth for user 'root@pam'`. Unexpected login times would be a red flag; these logs will feed Wazuh later.
