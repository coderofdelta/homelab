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

---

### 9. HaGeZi blocklist failed: `403 Forbidden`, then `404 Not found`

- **Symptom:** Update Gravity showed `Status: Forbidden` for the jsDelivr URL, then `Not found` for a `/domains/pro.txt` GitHub URL.
- **Cause:** wrong path. The Pro list is published under `/adblock/`, not `/domains/`.
- **Fix:** `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt` → `Retrieval successful`, 224,064 domains.
- **Lesson:** check list URLs against the maintainer's own docs, and always read the gravity output for each source.

---

### 10. Cloudflare token: "Specific zone" greyed out

- **Cause:** the domain hadn't been added to Cloudflare as a zone yet (it was registered at another registrar).
- **Fix:** added `example.uk` to Cloudflare (Free plan), switched the registrar's nameservers to Cloudflare's, and recreated the token scoped to the zone.

---

### 11. TV not appearing in the Pi-hole query log

- **Cause:** the TV kept using Virgin's DNS (`194.168.4.100` / `194.168.8.100`) until both DNS fields were changed and it was fully power-cycled (standby keeps old settings).
- **Fix:** DNS 1 and 2 = `192.168.0.201`, Save, unplug for 10 seconds.
- **Note:** VIDAA's IP settings screen misaligns labels and values; read the values top to bottom.

---

### 12. `502 Bad Gateway` on `proxmox.home.example.uk`

- **Cause:** a proxy host setting. Proxmox only speaks **HTTPS** on 8006, so a proxy using `http` gets refused.
- **Fix:** Scheme `https`, `192.168.0.250:8006`, Websockets **on**.
- **Test from the proxy's side:** `curl -k -s -o /dev/null -w "%{http_code}\n" https://192.168.0.250:8006` → `200`.

---

### 13. Proxmox loaded via the new name but showed an empty tree

- **Cause:** not logged in. The session cookie belonged to the old IP origin, and the browser treats a new hostname as a different site.
- **Fix:** hard refresh (Cmd+Shift+R) and log in again; if the login box doesn't appear, disable Brave Shields for that site.

---

### 14. Chrome "Dangerous site" warning on the Vaultwarden URL

- **Symptom:** Chrome showed a full-page red **Dangerous site** (Safe Browsing) warning for `vault.home.example.uk`.
- **Cause:** a **false positive**. A brand-new domain serving a Bitwarden-style login page matches Google's phishing heuristics, and Google can't reach the LAN-only server to verify it.
- **Verified before trusting:** certificate issued by Let's Encrypt for `*.home.example.uk`; Pi-hole answers the name locally with `192.168.0.201`; the URL is self-created.
- **Fix:** proceed once verified, report the false positive to Google Safe Browsing, and use the Bitwarden extension/apps (unaffected) day to day.
- **Lesson:** treat warnings like alerts: gather evidence, then decide.

---

### 15. Browser extension sent me to bitwarden.com sign-up

- **Cause:** the Bitwarden extension defaults to Bitwarden's own cloud.
- **Fix:** on the extension login screen change the region to **Self-hosted** with server URL `https://vault.home.example.uk`. The accidental cloud sign-up was never verified and holds no data.

---

### 16. DHCP start-address field blank / CPE count misunderstood

- **Symptom:** "192.168.0. is not a valid IP address"; first attempt used 199 CPEs.
- **Fix:** start `.10`, **190** CPEs → pool `.10–.199`. CPEs count addresses from the start, so 199 would have ended at .208 and still overlapped .201.

---

### 18. `403 Forbidden` from NPM over Tailscale (home LAN fine)

- **Diagnosis:** `grep " 403 " /opt/docker/npm/data/logs/proxy-host-*_access.log | tail -n 3` showed `[Client 172.19.0.1]`, not the phone's `100.x` address.
- **Cause:** traffic from Tailscale is source-NATed on its way into Docker, so NPM sees the **Docker bridge gateway** of its network. An allow rule for `100.64.0.0/10` never matches.
- **Fix:** NPM access list `LAN only` → allow `172.19.0.1/32`; removed the unused `100.64.0.0/10` rule.
- **Watch:** if NPM's Docker network is recreated, the gateway may change. Check with `docker network inspect npm_default | grep -i gateway`.
- **Note:** proxy logs can contain session tokens, so never share them publicly.

---

### 19. `ERR_NAME_NOT_RESOLVED` on the phone over Tailscale (Brave)

- **Diagnosis:** the IP address (`http://192.168.0.201:8080`) loaded over 5G but the name failed, so the route was fine and only DNS was wrong. Safari resolved it.
- **Cause:** Brave's built-in **Secure DNS** bypasses the system/Tailscale DNS (and therefore Pi-hole).
- **Fix:** turn off Secure DNS in Brave, or use Safari.

---

### 20. Container console went black

- **Fix:** open the Proxmox host shell → `pct status 100` → `pct enter 100`. This goes in through the hypervisor, so it doesn't depend on the container console.

---

### 21. Bitwarden app: "Username or password is incorrect"

- **Meaning:** the request reached Vaultwarden, so the network path was working.
- **Cause:** a typo (iPhone auto-capitalisation / trailing space). Test the same login on desktop first, and avoid repeated retries (lockout protection).
