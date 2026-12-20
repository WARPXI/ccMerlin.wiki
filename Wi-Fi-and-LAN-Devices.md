# Wi-Fi & LAN Devices

The **Wi-Fi & LAN Devices** tab gives you a real-time view of every wireless and wired client connected across your primary router and all paired AiMesh / Standalone AP nodes, along with per-device RF diagnostics, custom labels, link-speed overrides, and granular access controls.

---

## Category & Status Filter Pills

* **All (N):** Shows all active wireless and wired devices (excluding currently blocked devices).
* **IoT (N):** Filters to devices classified as IoT (automatically detected via IoT subnets, IoT Wi-Fi SSIDs, or device name keywords, plus manual overrides).
* **Non IoT (N):** Filters to standard computers, phones, tablets, servers, and trusted LAN devices.
* **Weak / Unauth (N):** Highlights Wi-Fi clients with weak signal (`RSSI <= -73 dBm`) or unauthenticated flags (`0x4008`).
* **Wired (N):** Filters to Ethernet-connected devices on `br0` (with persistent session uptime tracking).
* **Blocked (N):** Lists devices currently isolated by **ccMerlin** (`All Access`, `Wi-Fi Only`, `WAN Only`, or `LAN Only`).
* **Offline (N):** Displays known offline devices from router history along with their last-seen timestamp and 24-hour flap count.

---

## Speed, Radio Band & Search Filters

* **Wired Link Speeds (`10 Mbps`, `100 Mbps`, `1 Gbps`, `2.5 Gbps`, `5 Gbps`, `10 Gbps` Buttons):** Multi-select filter pills for Ethernet clients (visible when viewing **All** or **Wired**).
* **Per-Router Radio Band Pills (`2.4 GHz`, `5GHz-1`, `5GHz-2`, `6E` Buttons):** Dynamically generated for your primary router and each paired node so you can filter clients on specific radios.
* **Search Box:** Instant live filter matching device name, custom label, IP address, MAC address, SSID, router name, or band.

---

## Sortable Table Columns

Each column header includes a **Sort Field Dropdown** and an **Ascending / Descending (`↑` / `↓`) Toggle Button**:

* **Device / IP / MAC:** Sort by `Name`, `IP`, `MAC`, or `Uptime`.
* **Router & SSID:** Sort by `Chan #`, `Band`, `SSID`, `Router`, `Iface`, `IoT/Reg`, or `Label`.
* **Signal & Rates:** Sort by `RSSI`, `SNR`, `Noise`, `TX Rate`, or `RX Rate`.
* **Fails:** Sort by `TX Fails`, `TX Total`, `Fail %`, `Flags`, `Blocked`, or `Flaps 24h` (24-hour connection drops and deauth/disassoc events).

---

## Per-Device Diagnostic & Access Control Drawer

Clicking any device row opens an inline drawer directly beneath that client:

### Diagnostic & Link Controls
* **Kick / Re-Auth Wi-Fi (Button — Wireless Only):** Sends a soft `wl deauthenticate` frame to encourage a sticky client to roam or re-associate cleanly without blocking it.
* **RF Signal & Noise (Button — Wireless Only):** Displays live uplink RSSI, per-antenna average RSSI, noise floor, SNR, Tx/Rx PHY rates, and channel airtime congestion (`In-BSS`, neighbor `OBSS` interference, and non-Wi-Fi RF noise).
* **Link Speed... (Dropdown — Wired Only):** Sets a permanent manual link speed override (`Auto-Detect`, `10 Mbps` through `10 Gbps`) in `/jffs/addons/command-center/link_overrides.db` (ideal for devices behind unmanaged switches).
* **Toggle IoT / Non IoT (Button):** Permanently overrides automatic IoT/Regular classification for that MAC address.
* **Diversion Blocks (Button):** Searches recent `dnsmasq` logs for blocked ad/tracker queries (`0.0.0.0` / `NXDOMAIN`) from that device's IP.
* **Skynet Blocks (Button):** Searches `Skynet` firewall logs for inbound or outbound blocks involving that device's IP.
* **Unbound & Conntrack (Button):** Displays `Unbound` cache hit rate, recursion queue depth, and active outbound `nf_conntrack` flows for that device.
* **Ping (4x) (Button):** Runs a 4-packet ICMP latency and packet-loss test from the router to the device.

### Granular Access Blocking & Device Labels
* **Block All Access / Restore All Access (Button):** Blocks or restores both LAN (`ebtables`) and WAN (`iptables` / `ip6tables` + `conntrack` & Flow Cache flush) plus Wi-Fi association for that MAC.
* **Block Wi-Fi Access (Button — Wireless Only):** Denies Wi-Fi association across all primary and paired node radios (`wl macmode 1`) while allowing wired Ethernet if plugged in.
* **Block WAN Access (Button):** Blocks internet access via `CC_BLOCK` and flushes active flows while keeping local LAN access open.
* **Block LAN Access (Button):** Isolates the device from reaching other LAN clients at Layer 2 (`ebtables`) while keeping its internet access working.
* **Label Device... (Dropdown + Custom Input):** Assigns a built-in device category pill, `Auto-Detect`, `No Label`, or a saved **Custom Label...** (custom labels can be deleted anytime under **Settings -> Saved Custom Device Labels**).

---

[&larr; Previous: Health & Network Services](Health-and-Network-Services) | [Next: VPN Wake on LAN &rarr;](VPN-Wake-on-LAN)
