# Troubleshooting log

Problems hit during the build: symptom, cause and fix.

---

### 1. Installer pre-filled the wrong network (`192.168.100.x`)

- **Symptom:** the Proxmox installer suggested IP `192.168.100.2/24`, gateway `192.168.100.1`, hostname `pve.example.invalid`.
- **Cause:** these are Proxmox's **fallback defaults** when no DHCP lease is received. The real home network is `192.168.0.0/24`.
- **Fix:** checked a phone on the same Wi-Fi (`192.168.0.188`), then set `192.168.0.250/24` with gateway `192.168.0.1`.
- **Lesson:** verify pre-filled network values against a known-good device on the same network.

---

### 2. balenaEtcher would not accept the ISO

- **Symptom:** a red "no entry" cursor when dropping the ISO onto Etcher.
- **Cause:** Windows blocks drag-and-drop from a normal app (Explorer) to an elevated (admin) app.
- **Fix:** switched to **Rufus** in **DD Image mode**.

---

### 3. `ERR_ADDRESS_UNREACHABLE` opening the Proxmox web UI

- **Symptom:** Chrome on macOS couldn't reach `https://192.168.0.250`.
- **Causes / fixes:**
  - The URL was missing the port; it must be `https://192.168.0.250:8006`.
  - macOS blocks local network access per app: **System Settings → Privacy & Security → Local Network → enable Chrome**.

---

### 4. "No Proxmox VE repository is enabled"

- **Symptom:** red error in **Updates → Repositories**; the "Update package database" task failed.
- **Cause:** only the enterprise repos (subscription required) were configured, and the Debian repos had been disabled.
- **Fix:** disabled the enterprise repos, re-enabled the Debian repos and added **No-Subscription**. Refresh then returned `TASK OK`.

---

### 5. Pasted commands failed with `^[[200~` and `~`

- **Symptom:** `sed: command not found`, `Unit systemd-resolved~ not found`.
- **Cause:** **bracketed paste** escape codes added by the noVNC console when pasting.
- **Fix:**
  ```bash
  bind 'set enable-bracketed-paste off'
  ```
  Paste one line at a time, or use the **xterm.js** console (Console ▾ → xterm.js), or SSH.

---

### 6. Docker couldn't pull images: `lookup … on [::1]:53: connection refused`

- **Symptom:** `docker compose up -d` failed to resolve `registry-1.docker.io`.
- **Cause:** `/etc/resolv.conf` had been symlinked to `/run/systemd/resolve/resolv.conf`. In a Proxmox LXC, Proxmox writes `resolv.conf` itself; the systemd file had **no upstream nameservers**, so lookups fell back to localhost, where nothing was listening after the stub listener was disabled.
- **Fix:**
  ```bash
  rm /etc/resolv.conf
  printf "nameserver 192.168.0.1\nnameserver 1.1.1.1\n" > /etc/resolv.conf
  ping -c 3 google.com
  ```
  Made it permanent in Proxmox: **CT 100 → DNS → DNS servers: `192.168.0.1 1.1.1.1`**.
- **Lesson:** in an LXC, let Proxmox manage `resolv.conf`; don't follow bare-metal Ubuntu guides blindly.

---

### 7. `pihole setpassword` refused to change the password

- **Symptom:** `webserver.api.password set by environment variable. Please unset it to use this function`
- **Cause:** the password was set with `FTLCONF_webserver_api_password` in `compose.yaml`, which locks it.
- **Fix:** removed that line, ran `docker compose up -d`, then `docker exec -it pihole pihole setpassword`.
- **Lesson:** keep secrets out of config files.

---

### 8. Browser shows "Not Secure" on Pi-hole

- **Cause:** the Pi-hole UI is served over plain HTTP on the LAN; the Proxmox UI uses a self-signed certificate.
- **Risk:** low (LAN only, nothing exposed to the internet), but the admin password crosses the LAN unencrypted.
- **Planned fix:** a reverse proxy (Nginx Proxy Manager / Caddy) with Let's Encrypt certificates on a real domain.
