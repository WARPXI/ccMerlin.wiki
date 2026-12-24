# VPN Wake on LAN

Standard Wake-on-LAN relies on Layer-2 MAC broadcasts (`255.255.255.255`), which Layer-3 VPN tunnels (**WireGuard**, **OpenVPN**, **IPsec**) drop by design. The **VPN Wake on LAN** tab supervises lightweight `socat` `UDP:9` relay listeners on your router LAN and VPN interfaces so magic packets sent to your router's LAN IP over VPN are caught and broadcast onto `br0`.

---

## Watchdog & Listener Controls

* **Restart Watchdog (Button):** Clears any paused state and starts a single-instance background watchdog plus `socat` `UDP:9` listeners across `br0` and active WireGuard / OpenVPN tunnel interfaces.
* **Stop Watchdog (Button):** Pauses the background watchdog and terminates active `UDP:9` relay listeners.
* **Active Listener Pills (`ACTIVE: LAN / IPsec`, `WireGuard`, `OpenVPN`):** Displays every interface and IP currently bound on `UDP:9` (or `WATCHDOG PAUSED` when stopped).
* **Watchdog Check Interval (Dropdown):** Sets how often the background watchdog verifies `UDP:9` listeners (`5s`, `15s` default, `30s`, `60s`, or `120s`) with live CPU overhead estimates.

---

## Whitelisted socat Wake-on-LAN Devices

For security, **ccMerlin** only relays VPN/LAN unicast magic packets for MAC addresses saved in your whitelist below.

### Polling & Whitelist Controls
* **Wake All (Button):** Sequentially sends Wake-on-LAN packets to all currently offline devices in your saved whitelist.
* **Device Status Polling Rate (Dropdown):** Controls how often the router pings saved targets (`Every 3s`, `5s`, `10s` default, `15s`, `30s`, or `On Tab Open Only`) to update their **CONNECTED / OFFLINE** badge. Runs **only while this tab is open** (`0%` background CPU load).
* **Hide Known Wi-Fi Devices (Checkbox):** Checked by default to filter out wireless devices from the quick-pick dropdown (uncheck to include known Wi-Fi PCs/laptops).
* **Pick PC / Laptop... (Dropdown):** Lists detected computers and servers not yet in your whitelist; selecting one auto-fills its MAC address and name.
* **Manual MAC & Device Name Inputs + Save (Button):** Enter any 12-character MAC address (`AA:BB:CC:DD:EE:FF`) to auto-lookup its known hostname or enter a custom name and click **Save**.

### Per-Device Row Controls
* **Drag-and-Drop Handle (`⋮⋮`):** Drag rows up or down to reorder your saved targets; the order is saved automatically.
* **Wake Now (Button):** Immediately sends a Layer-2 magic packet via `ether-wake -i br0` and verifies when the PC comes online.
* **Edit (Button):** Renames the saved target.
* **Remove (Button):** Deletes the target from your Wake-on-LAN whitelist.
* **Pushover Notifications (`WoL` & `Power-On Monitor` Dropdowns — when Pushover is enabled):**
  * **WoL:** Routes Pushover Wake-on-LAN `SUCCESS`, `Already On`, or `FAILED` alerts to `Off`, `All Admin`, a specific profile, or `All Profiles`.
  * **Power-On Monitor:** Sends a Pushover alert whenever the PC transitions from `OFFLINE` to `CONNECTED` via its physical power button or OS wake (outside a WoL trigger). Includes a 180-second boot grace window so PCs already online before a router reboot are silently baselined without false startup alerts.
* **Email Notifications (`WoL` & `Power-On Monitor` Dropdowns — when Notifications / `amtm` Mail is configured):**
  * **WoL:** Routes Email Wake-on-LAN `SUCCESS`, `Already On`, or `FAILED` alerts independently to `Off`, `All Admin`, a specific profile, or `All Profiles`.
  * **Power-On Monitor:** Sends an Email alert whenever the PC transitions from `OFFLINE` to `CONNECTED` via its physical power button or OS wake (outside a WoL trigger).

---

## VPN & WebUI Wake History Log

* **Download Log (Button):** Exports the full wake history log as a timestamped `.txt` file.
* **Clear Log (Button):** Clears all logged Wake-on-LAN events.
* **Result Badges:**
  * **`SENT` / `LOCAL`:** Magic packet transmitted via `socat` relay or observed as a direct `255.255.255.255` LAN broadcast.
  * **`SUCCESS`:** Target PC answered ping/ARP within the wait window (shows boot time in seconds, or notes *Likely Already On* if below the threshold).
  * **`FAILED`:** Host did not respond within the timeout window or has no IP lease assigned.
  * **`BLOCKED` / `BYPASSED`:** Unlisted MAC rejected by the `socat` whitelist (`BYPASSED` warns if the host still woke via a direct LAN broadcast).

---

[&larr; Previous: Wi-Fi & LAN Devices](Wi-Fi-and-LAN-Devices) | [Next: Security & Access Control &rarr;](Security-and-Access-Control)
