# Security & Access Control

This section covers two optional security modules enabled under **Modules -> Security & Access Control**: **Guest / IoT Admin GUI & SSH Lockdown** (`Admin Lock`) and **Dynamic Time Scheduling & Active Session Flusher** (`Time Scheduling`).

---

## Guest / IoT Admin GUI & SSH Lockdown (`Admin Lock`)

Blocks untrusted Guest/IoT VLANs, selected same-subnet (`br0`) Wi-Fi SSIDs, Standalone AP SSIDs, and specific device MAC addresses from reaching your router and node **Admin WebUI** (`80` / `8443`) and **SSH** (`22`) ports—while keeping ASUS *AP Isolation* **OFF** so local LAN devices (such as Google Nest speakers, Chromecast, and smart home hubs) can still communicate with each other.

### Top Summary & Save Controls
* **Admin Lock: Enabled / Disabled (Toggle in Modules):** Enables or clears the `CC_ADMIN_LOCK` firewall chains across your primary router and any configured Standalone APs.
* **Enforcing Lockdown Rules Badge:** Shows the total number of active Layer-2 (`ebtables`) and Layer-3 (`iptables` / `ip6tables`) drop rules currently enforced.
* **Protected Routers, Active Interfaces & Blocked Ports Cards:** Lists your primary router and all paired nodes along with their exact WebUI/SSH ports, selected locked interfaces, and node sync status.
* **Save Lockdown Rules (Button):** Saves your selected interfaces, MACs, and subnets and immediately applies the updated firewall rules.

### Lockdown Rule Sections
1. **Same-Subnet (`br0`) Wi-Fi SSIDs & Device MACs:**
   * **SSID Pill Checkboxes (`wl0.1`, `wl1.1`, etc.):** Select main-subnet Guest/IoT Wi-Fi VAPs to block at Layer 2 (`ebtables`) from reaching any router/node Admin WebUI or SSH port while preserving mDNS/casting cross-talk. *(Leave your personal admin SSIDs unchecked.)*
   * **Pick Online / Offline Devices to Block by MAC... (Searchable Dropdown + Custom MAC Input):** Select individual devices or paste comma-separated MAC addresses (`AA:BB:CC:DD:EE:FF`) to block from Admin WebUI/SSH.
2. **Isolated Guest / IoT VLAN Bridges & Subnets:**
   * **VLAN Bridge Pill Checkboxes (`br1+`, `br52`, etc.):** Blocks isolated Guest Network Pro / YazFi VLAN bridges from Admin WebUI/SSH at Layer 3 (`iptables` / `ip6tables`).
   * **Extra Custom Interfaces & Extra Custom Subnets (Text Inputs):** Optional comma-separated custom interface names or CIDR subnets (`192.168.53.0/24`).
3. **Managed Standalone AP / Repeater Wi-Fi:**
   * **AP SSID Pill Checkboxes:** For paired Standalone APs or Repeaters (`sw_mode` 2 or 3), selects Wi-Fi SSIDs to block via SSH (`cc_admin_lock_ap.sh`). Automatically disables Broadcom Flow Cache (`fc disable`) on that AP while active so Layer-2 bridge rules cannot be bypassed, and restores Flow Cache when disabled.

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
