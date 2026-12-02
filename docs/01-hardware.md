# 1. Hardware & BIOS

## Why a mini PC?

Ex-corporate "Tiny/Mini/Micro" PCs (Lenovo Tiny, HP Mini, Dell Micro) are popular for homelabs:

- **Cheap:** a complete working machine costs about £100–150 used.
- **Low power:** about 8–15 W idle, roughly £20–35 a year running 24/7.
- **Quiet and small:** the size of a hardback book.
- **Reliable:** business-grade hardware designed to run all day.
- **Well supported:** Proxmox, Debian and Ubuntu run with no driver issues.

Trade-offs: limited drive bays (no RAID), no full-size GPU, and no ECC memory or out-of-band management such as iDRAC/iLO.

## Buying notes

- I checked the **exact CPU model** before buying; "i5" alone in a listing can mean anything from 4th to 9th generation.
- The 7th-gen i5 has DDR4, supports up to 32 GB RAM and has good Intel Quick Sync for media transcoding.
- I checked the **power adapter was included** (20V, 3.25A, 65W, Lenovo slim tip).
- I preferred sellers with high feedback and clear photos of the actual unit.
- The unit arrived with an **i5-7500T**, slightly better than the i5-7400T in the listing.

## RAM upgrade

- Installed a **HyperX Impact DDR4-2400 2×16 GB kit** (`HX424S14IBK2/32`), which is the M710q's maximum.
- A matched pair runs in **dual-channel** mode.
- Each stick goes in at about a 30–45° angle and is pressed flat until both side clips click. No gold contacts should be visible.
- Verified in the BIOS: **32768 MB @ 2400 MHz**.

## BIOS settings (F1 at boot)

| Menu | Setting | Value | Why |
|---|---|---|---|
| Advanced → CPU Setup | Intel Virtualization Technology | Enabled | Required for VMs (KVM) |
| Advanced → CPU Setup | VT-d | Enabled | Device passthrough (e.g. to VMs) |
| Power | After Power Loss | Power On | Server restarts by itself after a power cut |
| Security → Secure Boot | Secure Boot | Disabled | Simplifies the Linux install |

Save with **F10**. Pressing **Esc** at the top level asks "Reset without saving?", so answer **No**.

## Storage layout found in the BIOS

| Slot | Contents |
|---|---|
| SATA Drive 1 | SanDisk SD9TB8W 256 GB (boot drive) |
| M.2 Drive 1 | Empty |
| M.2 Drive 2 | Empty |

The free M.2 slots are reserved for a future NVMe drive for VM storage.

## Power

- Plugged into the **battery backup** row of an APC Back-UPS ES 700, not the surge-only row and not the MASTER outlet.
- The Virgin Media Hub is on the battery row too, so the network stays up during a power cut.
- Next step: connect the UPS data port to the server and use **NUT** for automatic clean shutdown.
