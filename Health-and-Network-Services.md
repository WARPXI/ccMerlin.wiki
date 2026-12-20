# Health & Network Services

The **Health** tab is the default landing screen in **ccMerlin**, giving you real-time hardware telemetry across your primary router and all paired AiMesh / Standalone AP nodes, plus quick controls for core services, addons, and network relays.

---

## Top Header Bar Controls

* **Refresh Now (Button):** Triggers an immediate on-demand telemetry and health scan across your primary router and all paired nodes.
* **Auto-Refresh (Checkbox + Interval Dropdown):** Available on **Wi-Fi & LAN Devices** (`10s`, `15s`, `30s`, `60s`) to automatically poll live client telemetry while the browser tab is open.
* **Modules / Settings / Dev (Top-Right Buttons):** Opens the **Modules** manager (to enable/disable optional tabs and daemons), **Settings**, or **Dev** tools (when `.devmode` is enabled).

---

## Router & Managed Node Hardware Health

Each paired router or node displays its own card with live uptime, load average, firmware build, color-coded utilization bars (`RAM`, `JFFS Flash`, `NVRAM Flash`), thermal pills (`CPU` and active Wi-Fi radios), and mounted USB storage.

* **Reboot (Button):** Reboots that specific primary router or managed node after a confirmation prompt.
* **USB Drive Status Pills (`Healthy` / `⚠ Attn` / `⚠ Urgent`):**
  * Flags drives exceeding capacity limits, downgraded from USB 3.0 to USB 2.0 (`480 Mbps`), experiencing kernel Ext4 I/O errors, or remounted Read-Only.
  * Clicking an **Attn** or **Urgent** pill opens an inline details box with the **Auto-Fix (Remount R/W)** button (`mount -o remount,rw`).
* **Restart Wi-Fi Radios (`2.4 GHz`, `5 GHz-1`, `5 GHz-2`, `6E`, `All Wi-Fi` Buttons):** Restarts an individual radio (`wl -i <iface> down/up`) or all wireless interfaces (`service restart_wireless`) on that specific node without rebooting the router.

---

## Installed Services & Utilities

* **Service & Utility Pills (Clickable):** Displays detected Asuswrt-Merlin addons (`Diversion`, `Skynet`, `Unbound`, `spdMerlin`, `connmon`, `vnStat`, `scMerlin`, `BACKUPMON`, `uiScribe`, `WiFiInsight`, `wicens`, and custom addons). Clicking any pill opens an inline drawer showing its version, daemon/PID state, cron schedule, recent syslog lines, and direct WebUI link or restart/refresh button.
* **Quick Services (`dnsmasq`, `Unbound`, `Syslog-ng`, `Cron` Buttons):**
  * Each pill has a live status dot (`Green` = running, `Red` = stopped).
  * Clicking a pill runs a live process, hung-state (`D`/`Z`), and socket responsiveness probe, displaying a **Re-Test Now** button, **Restart** button, process tree, and recent syslog entries with **Download Log** and **Clear Log** buttons.
* **Cron Jobs (`⏱ Cron Jobs (N)` Button):** Expands the live router crontab drawer with a **Download Log** button to export active cron entries.

---

## Network Services Tab (Optional Module)

Appears in the top navigation bar when **Guest / IoT Dual-Stack NTP Relay** or **IPv6 DNS Sync** is enabled under **Modules**.

### Guest / IoT Dual-Stack NTP Relay (`UDP:123`)
* **Sync Relays (Button):** Scans active Guest/IoT bridges (`br1+`) and secondary VPN subnets (`tun2+`) and binds IPv4 & IPv6 `socat` `UDP:123` listeners forwarding to your router's local `ntpd` server (`LAN_IP:123`).
* **Restart Watchdog (Button):** Clears any paused state and restarts the `UDP:123` relay listeners.
* **Pause Watchdog (Button):** Temporarily stops `UDP:123` relay listeners without disabling the module.
* **Live NTP Diagnostics (Button):** Probes local `ntpd` PID, bound `UDP:123` listeners, NAT port `123` rules, and recent NTP syslog lines (**Re-Test Now**, **Download Log**, **Clear Log**).

### IPv6 DNS Sync (`dnsmasq` & `Unbound`)
* Automatically reacts to `ipv6_service`, `wan`, `dnsmasq`, and `unbound` events via `dnsmasq.postconf`.
* **When WAN IPv6 is Disabled:** Enforces `filter-AAAA` and `local=/ip6.arpa/` in `dnsmasq` to prevent AAAA timeouts and IPv6 leaks, while reporting Unbound `do-ip6` status read-only.
* **When WAN IPv6 is Enabled:** Removes `filter-AAAA` and `local=/ip6.arpa/` from `dnsmasq` automatically.

---

[&larr; Back to Home](Home) | [Next: Wi-Fi & LAN Devices &rarr;](Wi-Fi-and-LAN-Devices)
