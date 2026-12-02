# 2. Proxmox VE installation

## Create the installer USB

1. Downloaded **Proxmox VE 9.3 ISO Installer** from proxmox.com. I used the standard x86 build, **not** the ARM64 one.
2. Wrote it to a USB stick with **Rufus**:
   - Device: the USB stick
   - Boot selection: `proxmox-ve_9.3-1.iso`
   - When prompted, chose **"Write in DD Image mode"**. This is required for Proxmox.

> balenaEtcher didn't work here because dragging the ISO onto it was blocked; see [troubleshooting](troubleshooting.md).

## Boot the installer

1. Ethernet connected to the router (LAN ports 1–3 on the Virgin Hub; port 4 is 2.5 Gbps and kept free).
2. Pressed **F12** at power-on and chose **`UEFI: USB, Partition 2`** (UEFI rather than Legacy).
3. Selected **Install Proxmox VE (Graphical)**.

## Installer settings

| Screen | Setting |
|---|---|
| Target harddisk | `/dev/sda` – SanDisk 256 GB, ext4 (wipes Windows) |
| Location | United Kingdom / Europe/London / UK keyboard |
| Password | Strong root password (stored in password manager) |
| Email | Real address for alerts |
| Management interface | `nic0` (Intel e1000e) |
| Hostname | `pve.home.lan` |
| IP address | `192.168.0.250/24` |
| Gateway | `192.168.0.1` |
| DNS | `192.168.0.1` |

### Choosing the IP

The installer pre-filled `192.168.100.2/24` with gateway `192.168.100.1`. These are **Proxmox's fallback defaults** used when it gets no DHCP answer, **not** the real network. Using them would have made the server unreachable.

To find the real network, I checked a phone on the home Wi-Fi: its IP was `192.168.0.188`, so the network is `192.168.0.0/24` and the router is `192.168.0.1`.

I chose `.250` because DHCP was handing out high addresses (the phone had `.188`). The next step is to **reserve it on the router** so DHCP never gives it to another device.

## First login

- The server console shows: `https://192.168.0.250:8006/`
- I opened it from the laptop browser, accepted the self-signed certificate warning and logged in as `root`, realm **Linux PAM**.
- After that, the server runs **headless** (no monitor or keyboard).
