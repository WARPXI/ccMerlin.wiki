# Security & Access Control

This section covers two optional security modules enabled under **Modules -> Security & Access Control**: **Admin Lock: WebUI & SSH Access Control** (`Admin Lock`) and **Dynamic Time Scheduling & Active Session Flusher** (`Time Scheduling`).

---

## Admin Lock: WebUI & SSH Access Control (`Admin Lock`)

Protects your Primary Router and all Managed Nodes' **Admin WebUI** and **SSH** ports across local networks (regular LAN, Wi-Fi, Guest, and VLANs) and VPN tunnels from unauthorized access—without manual bridge or interface selection, and while keeping local LAN cross-talk (such as mDNS, Chromecast, and smart home hubs) open.

* **Dynamic Port Discovery:** Automatically queries NVRAM (`http_lanport`, `https_lanport`, `sshd_port`) on your Primary Router and over SSH on each Managed Node so custom non-stock WebUI and SSH ports are detected and protected automatically.
* **Permanent MAC Requirement:** Turn **OFF** *Private Wi-Fi Address / Randomized MAC* (or custom MAC spoofing in adapter settings) for your wireless or wired connection(s) on trusted admin devices so their MAC address stays permanent and does not lose access.

### Top Summary & Save Controls
* **Admin Lock: Enabled / Disabled (Toggle in Modules):** Enables or clears the `CC_ADMIN_LOCK` Layer-2 (`ebtables`) and Layer-3 (`iptables` / `ip6tables`) firewall chains across your Primary Router and Managed Nodes (`flock 9` serialized to prevent duplicate rules).
* **Protected Targets & Live Enforcement Card:** Lists your Primary Router and all Managed Nodes along with their IPs, dynamically discovered protected WebUI/SSH ports, total **Whitelisted Devices**, **Restricted VPN IPs**, and **Active Firewall Rules** count.
* **Save Lockdown Rules (Button):** Saves your Trusted Admin MAC whitelist, VPN peer restrictions, and section switches and immediately applies the updated firewall rules.

### Lockdown Rule Sections
1. **Trusted Admin Devices Whitelist (Local & VLANs):**
   * **Section Enable / Disable Switch:** Blocks **all** LAN, Wi-Fi, Guest, and VLAN devices from Admin WebUI & SSH by default—allowing **only** your whitelisted Trusted Admin MACs below (immune to randomized or spoofed MACs). Includes smart local-vs-VPN lockout prevention when enabling.
   * **Search & Pick Online / Offline Trusted Admin Devices (Dropdown):** Search across live and historical router devices to add or remove trusted admin devices.
   * **+ Add This Device (Button):** Automatically detects your active browser session's local MAC address and adds it to the whitelist.
   * **Manual MAC Address Input (`+ Add MAC`):** Enter any permanent MAC address (`AA:BB:CC:DD:EE:FF`) manually to whitelist it before it connects.
2. **VPN Tunnel Admin / SSH Restrictions (Blacklist):**
   * **Section Enable / Disable Switch:** VPN tunnels remain **open by default** so your Admin VPN acts as a cellular fallback if you ever get locked out locally. Enabling enforces blocks on any peer toggled with **Restrict Access** below; disabling lifts all VPN blocks while preserving your selections.
   * **Per-Peer Restrict Access Switches:** Lists detected **WireGuard**, **OpenVPN**, **IPsec**, **Instant Guard**, and **PPTP** peers with live **Restrict Access** toggles (`REJECT` on Admin WebUI & SSH ports across primary and managed nodes). *(WireGuard peers use static IPs automatically; for OpenVPN, assign a static IP under VPN Server -> Advanced Settings -> Client-Specific Options.)*
   * **Optional Extra VPN IPs Input:** Enter comma-separated VPN client IPs or CIDR subnets (`10.6.0.4`) to restrict additional dynamic-pool peers.

---

## Dynamic Time Scheduling & Active Session Flusher (`Time Scheduling`)

Stock ASUS Parental Controls only blocks *new* connections when a schedule starts—allowing active games, video streams, and voice calls to stay connected through a block window. This module immediately severs established IPv4/IPv6 `conntrack` and hardware-accelerated (`fc flush`) flows the moment a block begins.

### Header Controls & KPI Cards
* **Parental Controls -> (Link):** Jumps directly to Asuswrt-Merlin's native **Parental Controls -> Time Scheduling** page to add/remove devices or edit blocked hours.
* **Flusher: Enabled / Disabled (Button):** Enables or disables automatic session flushing without altering your underlying stock ASUS Parental Controls rules.
* **Time: 12-Hr (AM/PM) / Time: 24-Hr (Button):** Switches schedule windows and log timestamps between 12-hour AM/PM and 24-hour military format.
* **Sync & Check Now (Button):** Immediately re-reads Parental Controls NVRAM rules, evaluates active block windows, and updates device states.
* **Live KPI Cards:** Displays Parental Controls **Master Switch** state (`ON` / `OFF`), total **Scheduled Devices**, **Currently Blocked**, and **Allowed / Open** counts.

### Per-Device Row Controls & Log
* **Live State Badges (`BLOCKED`, `ALLOWED`, `TEMP UNLOCKED`, `DISABLED`):** Shows whether the device is currently inside a blocked schedule window or temporarily unlocked.
* **+ Grant Time (Dropdown — `+15 Min`, `+30 Min`, `+1 Hour`, `+2 Hours`, `Clear Override`):** Temporarily bypasses a Parental Controls block for that MAC address by inserting a timed `ACCEPT` rule at the top of `PControls`, automatically expiring and re-flushing when the timer ends.
* **Bypass Alert (Dropdown — when Pushover is enabled):** Chooses who receives a Pushover alert if the device is detected with active WAN flows during a blocked window (`Off`, `All Admin`, a specific profile, or `All Profiles`).
* **Kick Now (Button):** Manually flushes all active IPv4/IPv6 `conntrack` and hardware-offloaded flows for that device immediately.
* **Kick & Schedule Enforcement Log:** Displays timestamped block, bypass, time-grant, and manual kick events with **Download Log** and **Clear Log** buttons.

---

[&larr; Previous: VPN Wake on LAN](VPN-Wake-on-LAN) | [Next: Notifications & User Portal &rarr;](Notifications-and-User-Portal)
