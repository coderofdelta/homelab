# 3. Post-install: repositories & updates

## Why repositories matter

Proxmox is built on Debian. Software and security patches come from **APT repositories**:

| Repository | Purpose | Status |
|---|---|---|
| Debian (`trixie`, `trixie-updates`) | Base operating system | ✅ Enabled |
| Debian security (`trixie-security`) | Security patches | ✅ Enabled |
| Proxmox **no-subscription** | Proxmox updates, free for home use | ✅ Enabled |
| Proxmox **enterprise** (pve, ceph) | Same updates, paid subscription only | ❌ Disabled |

Without a subscription, the enterprise repos return errors and **block all updates**.

## Steps (web UI)

1. Select the **node** `pve` (not Datacenter, and not the storage or network items under it).
2. **Updates → Repositories**:
   - Disabled `pve-enterprise` and `ceph … enterprise`.
   - Made sure both **Debian** repos were **enabled** (they had been disabled by mistake).
   - **Add → No-Subscription → Add**.
   - Status changed from a red error ("No Proxmox VE repository is enabled") to a yellow warning ("not recommended for production"), which is fine for a homelab.
3. **Updates → Refresh**, which ran `apt-get update` and ended with `TASK OK`.
4. **Updates → Upgrade**, which ran `apt full-upgrade`.
5. **Reboot**, needed for kernel updates to take effect.

## Equivalent CLI

```bash
apt update
apt full-upgrade -y
reboot
```

## Ongoing

- Check **Updates** weekly: Refresh, then Upgrade.
- This is **patch management**, a core security control (unpatched systems are a leading cause of breaches).
