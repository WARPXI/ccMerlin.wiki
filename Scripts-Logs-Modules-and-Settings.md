# Scripts, Logs, Modules & Settings

This final guide covers the **Scripts & Logs** tab, the **Modules** manager, and all diagnostic, cleanup, backup, and theme controls under **Settings**.

---

## Scripts & Logs Tab (Optional Module)

Provides safe browser-based inspection, editing, automatic timestamped backups, and `sh -n` syntax validation across your primary router and all paired nodes.

### Top Toolbar Controls
* **Rescan Scripts (Button):** Re-scans `/jffs/scripts/`, `/jffs/configs/`, Entware addon configs, and log directories across your primary router and paired nodes.
* **Download All (.txt) (Button):** Exports a single combined `.txt` archive of all cached scripts and config files across all nodes.
* **+ New Script (Button):** Creates a new executable (`0755`) custom `.sh` script under `/jffs/scripts/user_custom_scripts/` on your primary router or a paired node.

### Collapsible File Sections
1. **Custom User Scripts:** Standalone custom scripts in `/jffs/scripts/` and `/jffs/scripts/user_custom_scripts/` (`View / Edit` opens the inline editor).
2. **Addon Scripts & System Hooks:** Shared Asuswrt-Merlin event hooks (`services-start`, `firewall-start`, `service-event`, `post-mount`, etc., which open Read-Only by default for safety) and installed addon scripts.
3. **Config Files:** Router and addon configs (`/jffs/configs/*.add`, `*.conf*`, `unbound.conf`, Diversion configs, etc.) with plain-English descriptions.
4. **Log Files:** Read-only viewer for `/jffs/addons/*.log` and custom script logs.

### Inline Script & Config Editor Controls
* **Backup & Save Script (Button):** Displays a live save progress modal, creates a timestamped `.bak` copy in `/jffs/addons/command-center/backups/`, runs `sh -n` syntax validation on shell scripts (blocking broken saves), writes the file, and updates the live cache while keeping the editor open.
* **Unlock Hook for Editing (Button — Shared Hooks Only):** Unlocks a read-only system hook for intentional editing while keeping auto-backup and `sh -n` validation active.
* **Backups Dropdown + Restore Backup / Delete Backup (Buttons):** Restores any previous timestamped backup over the active file or permanently deletes old `.bak` files.
* **Download (Button):** Downloads that individual script, config, or log file to your computer.

---

## Modules Manager (`Modules` Button in Top Header)

Lets you enable or disable **all** top-level feature tabs and background daemons independently. Each module card shows a live badge indicating which top tab or feature it adds, plus a live **Open Tab ->** shortcut when active:

* **Core Feature Tabs:** `Health Tab` (**Health & Hardware Telemetry**) and `Devices Tab` (**Wi-Fi & LAN Devices Telemetry**). Enabled by default on fresh installs; disabling hides the tab and pauses its background polling cron (`ccMerlin_health` / `ccMerlin_telemetry`) while preserving saved settings.
* **Security & Access Control:** `Admin Lock`, `Time Sched`, and `User Portal`.
* **Network, VPN & Time Services:** `VPN WoL`, `NTP Relay`, and `IPv6 DNS Sync`.
* **System Files & Diagnostics:** `Scripts Tab` (`Scripts & Logs`).
* **Alerts & Health Reports:** `Notifications` (HTML Email & Critical Alerts) and `Pushover` (Instant Alerts & User Portal integration).

---

## Settings Tab

### Updates & Installation
* **Check for Update / Install vX.Y.Z (Button):** Queries GitHub `main` for newer releases (blocking unintended downgrades), downloads all files into staging, verifies strict 1-to-1 `SHA256SUMS` checksums (with `/usr/sbin/openssl` fallback for routers without Entware) and `sh -n` syntax, and installs updates in place while preserving all configs, databases, and SSH keys.
* **Force Reinstall (Button):** Pre-checks remote version parity (warning if GitHub hosts an older version) and re-downloads and verifies all core scripts & WebUI files with live progress feedback while preserving all saved settings, profiles, device labels, and SSH keys.

### Debug Report (Zero-PII Diagnostics)
* **Generate Report (Button):** Compiles router & node firmware, thermals, RAM/NVRAM/JFFS/USB storage, installed `amtm` addons, active Merlin hooks, `dnsmasq`/`Unbound`/`httpd`/`crond`/`socat` health, and scrubbed syslog lines—automatically removing all IPs, MACs, IPv6 addresses, SSIDs, usernames, and device names.
* **Copy Report / Download .txt (Buttons):** Copies the scrubbed report to your clipboard or downloads it as a `.txt` file for sharing on SNBForums or GitHub.

### Managed Nodes & Access Points
* Displays your primary router and all paired AiMesh / Standalone AP nodes with **Details** (shows SSH user, port, key path, and copyable public key) and **Test SSH** buttons. *(Add, remove, or run **Option 5: Repair / Refresh Node SSH Key** via `ccmerlin` -> `1` in SSH.)*

### Saved Custom Device Labels & Themes
* **Saved Custom Device Labels:** Lists custom labels created in the device drawer with individual **Delete** pills.
* **Themes:** 24 built-in dark WebUI themes (`Merlin Slate`, `Midnight GitHub`, `ROG Crimson`, `Nord Frost`, `Violet Nebula`, `Carbon Teal`, `Dracula Neon`, `Catppuccin Mocha`, `Tokyo Night`, `Gruvbox Warm`, and more) applied instantly across the entire WebUI.

### Offline & Historical Device Cleanup
* **View (Dropdown):** Switch between `Standard (Auto-Hide Ghosts)`, `Duplicates & Replaced Only`, `All Offline (Grouped)`, `Randomized MACs Only`, and `Hidden Only`.
* **Sort (Dropdown) & Search Box:** Sort offline devices by `Last Seen`, `Name (A-Z / Z-A)`, `IP Address`, or `MAC Address`.
* **Hide / Unhide (Row Button):** Tucks an offline entry out of the main list non-destructively without deleting its ASUS nickname.
* **Remove / Remove Selected (N) / Clear All Offline (Buttons):** Permanently scrubs selected offline MACs from ASUS NVRAM (`custom_clientlist`), Network Map cache (`/jffs/nmp_cl_json.js`), and **ccMerlin** history (while protecting saved Wake-on-LAN targets).

### Backup & Restore ccMerlin Settings & Uninstall
* **Download Settings Backup (.tar.gz) (Button):** Exports all **ccMerlin** configs, Pushover/Portal profiles, device labels, link-speed overrides, and Wake-on-LAN targets into a `.tar.gz` archive (excluding SSH private keys for security).
* **Restore Backup (.tar.gz) (Button):** Inspects the uploaded `.tar.gz` archive, checks node SSH pairing and `socat`/`Unbound` dependencies with a warning prompt if needed, and restores your settings.
* **Uninstall ccMerlin (Button):** Performs a zero-trace uninstall across your primary router and all paired nodes, removing the WebUI tab, cron jobs, hooks, firewall rules, SSH keys, and `/jffs/addons/command-center/`.

---

[&larr; Previous: Notifications & User Portal](Notifications-and-User-Portal) | [Back to Home &rarr;](Home)
