# Welcome to the ccMerlin Wiki

**ccMerlin** is a unified WebUI (*Addons -> ccMerlin*) and SSH CLI (`ccmerlin` / `rcc`) dashboard for **Asuswrt-Merlin** (`388.x` & `3006.102+`) delivering live multi-node Wi-Fi/LAN telemetry, granular device blocking, VPN-to-LAN Wake-on-LAN relay, multi-profile Pushover & HTML Email health alerting, a Self-Service LAN/VPN User Portal, Guest/IoT Admin & SSH lockdown, dual-stack NTP relay, IPv6 DNS sync, dynamic Time Scheduling session flushing, and zero-PII diagnostics.

---

## Quick Start & Installation

Run in an SSH terminal on your primary router *(requires **JFFS custom scripts and configs** enabled under Administration -> System)*:

```sh
curl -fsSL https://raw.githubusercontent.com/WARPXI/ccMerlin/main/install.sh -o /tmp/install_cc.sh && sh /tmp/install_cc.sh && rm -f /tmp/install_cc.sh
```

### Everyday Commands

* **Open WebUI:** Refresh your router WebUI and navigate to **Addons -> ccMerlin**.
* **Open SSH CLI Menu:** Run `ccmerlin` or `rcc` anytime.
* **Update to Latest Fixes:** Run `ccmerlin` -> **u** -> **y** (or `/jffs/addons/command-center/command-center.sh amtmupdate`).
* **Uninstall (Zero-Trace):** Run `ccmerlin` -> **z**, or click **Settings -> Uninstall ccMerlin** in the WebUI.

---

## Complete Feature & Control Reference by Section

Click any section below for a detailed breakdown of every button, checkbox, slide toggle, dropdown, and diagnostic tool:

### 1. [Health & Network Services](Health-and-Network-Services)
Router & node hardware cards, per-radio Wi-Fi restarts, USB drive Auto-Fix, Quick Services live diagnostics (`dnsmasq`, `Unbound`, `Syslog-ng`, `Cron`), Guest/IoT NTP Relay, and IPv6 DNS Sync.

### 2. [Wi-Fi & LAN Devices](Wi-Fi-and-LAN-Devices)
Category & radio band filter pills, Wired Link Speeds, sortable columns, and the per-device diagnostic & access-control drawer.

### 3. [VPN Wake on LAN](VPN-Wake-on-LAN)
`socat` UDP:9 relay & watchdog intervals, device polling rates, whitelist controls, drag-and-drop ordering, Pushover per-PC routing, and wake history logs.

### 4. [Security & Access Control (Admin Lock & Time Scheduling)](Security-and-Access-Control)
`CC_ADMIN_LOCK` Layer-2/Layer-3 lockdown rules, Standalone AP Flow Cache handling, and Dynamic Time Scheduling session flushing & temporary time grants.

### 5. [Notifications & User Portal](Notifications-and-User-Portal)
Multi-profile Pushover setup, Self-Service LAN/VPN User Portal controls, Scheduled Health Summaries, and Critical Threshold & Monitored Agent alerts.

### 6. [Scripts, Logs, Modules & Settings](Scripts-Logs-Modules-and-Settings)
Custom script & config editor with automatic backups and `sh -n` syntax validation, Modules manager, zero-PII Debug Report, Historical Device Cleanup, and Settings Backup & Restore.
