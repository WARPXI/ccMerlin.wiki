# Notifications & User Portal

Enable **Notifications** (and optionally **Pushover** and **User Portal**) under **Modules** to configure instant Pushover alerts, scheduled HTML Email & Pushover health digests, critical threshold monitoring, and a self-service LAN/VPN portal for family members.

---

## Pushover Notification Profiles (Notifications Tab)

* **+ Add Admin Profile / + Add Profile (Button):** Creates an Admin or Secondary Pushover recipient profile.
* **Import Existing Keys (Button — shown when `connmon` or `wicens` keys are detected):** Imports existing Pushover User Key and App API Token settings automatically.
* **Admin Profile Card:**
  * The **Admin** profile holds your primary Pushover **User Key** and **App API Token** (stored privately with `chmod 600` and scrubbed from all exports).
  * **Edit / Test / Remove (Buttons):** Update credentials, send a live test notification, or remove the profile.
  * **Critical Health & Node/SSH Alerts (Checkbox):** Routes router/node threshold and service alerts to Admin.
  * **Time Extension Requests (Checkbox):** Routes `+15m` to `+2h` extra-time requests submitted from the User Portal to Admin.
* **Secondary Profiles Summary Box:** Lists non-Admin family profiles with live status pills (`Pushover: Ready` / `Needs Key`, `Email: Ready` / `Not Set`, `Portal: Enabled` / `Disabled`) and a **Manage Users ->** shortcut to the **User Portal** tab.

---

## Email Notification Setup (`amtm Mail`)

* **Status Pill (`amtm Mail: Ready` / `Needs Setup (amtm -> em)`):** Verifies `/jffs/addons/amtm/mail/email.conf`. Configure SMTP credentials in SSH via `amtm` -> `em`.
* **Send Test Email (Button):** Sends a `[TEST]` HTML Health Report email via `amtm Mail` (disabled automatically when `amtm Mail` is not configured).

---

## Notifications & Critical Alerts

* **Critical Alerts: Enabled / Disabled (Header Toggle Button):** Master switch enabling or pausing the 15-minute background threshold & agent check cron (`ccMerlin_alertchk`).

### 1. Scheduled Health Summary
* **Summary Delivery (`Send via Email` & `Send via Pushover` Slide Toggles):** Choose whether scheduled digests send via HTML Email, Pushover summary, or both.
* **Schedule / Hour / Minute / Day (Dropdowns):** Set frequency (`Disabled`, `Daily`, or `Weekly`) and delivery time.
* **Included Health Sections (Checkboxes):** Toggle `Router & Node Hardware`, `WAN & IPv6 Status`, `Storage & USB Health`, `Clients & Connected Devices`, and `ccMerlin Crons, Hooks & Services`.
* **Save Summary Settings (Button):** Saves schedule and channel preferences.
* **Test Email Summary & Test Pushover Summary (Buttons):** Send an immediate on-demand `[TEST]` summary to Email or Pushover individually (each button is automatically greyed out if its service isn't configured/enabled).

### 2. Critical Thresholds & Monitored Agents
* **Alert Delivery (`Send via Email` & `Send via Pushover` Slide Toggles):** Choose where real-time threshold and service failure alerts are dispatched.
* **Threshold & Timing Inputs:**
  * **Max CPU Temp (C):** Triggers a critical alert when primary router or node CPU temperature reaches this limit (default `85°C`).
  * **Max RAM (%) & Max Disk / JFFS (%):** Triggers an alert when memory, `/jffs`, or mounted USB partition usage exceeds your percentage limit (default `85%`).
  * **Check Interval (Dropdown):** Controls how frequently thresholds and agents are evaluated (`Every 15 Min`, `30 Min`, `Every Hour`, `Every 6 Hours`).
  * **Alert Cooldown (Min):** Minimum minutes between repeat alerts for the same agent (default `60` minutes).
* **Monitored Agents (Checkboxes):** Toggle monitoring for `Mesh / AP Node Offline`, `Crons & Hooks`, `WoL Relay (UDP:9)`, `NTP Relay (UDP:123)`, `Admin Lock`, `IPv6 DNS Sync`, `SSHD + Node SSH`, and `User Portal` (also monitors USB read-only mounts, Ext4 superblock errors, and USB 3.0 downgrades).
* **Save Threshold & Agent Rules (Button):** Saves and applies all threshold and agent settings.

---

## ccMerlin User Portal (LAN / VPN)

An isolated `socat` micro-listener (`TCP:8099` by default) protected by the `CC_PORTAL` firewall chain (`br0`, `wgs+`, `tun+`, `ipsec+` only; WAN and Guest/IoT blocked).

### Portal Service Controls (Admin WebUI -> User Portal Tab)
* **Port Input + Set Port (Button):** Configures the TCP listening port (default `8099`).
* **Restart Watchdog / Pause Watchdog (Buttons):** Supervises or temporarily pauses the `socat` portal daemon and `CC_PORTAL` firewall rules.
* **Show Wi-Fi Card in User Portal (Checkbox) + SSID Slide Toggles + Save WiFi Settings (Button):** Displays selected Wi-Fi SSIDs, passwords, and scannable QR codes on the User Portal.

### Secondary User Profile Permissions & Self-Service Controls
* **Allow Portal (Slide Toggle) + Username & Password/PIN:** Enables or suspends portal login for that user (passwords are stored as salted hashes; disabling login still preserves their Pushover/Email alert delivery).
* **Allowed Permissions (Checkboxes):**
  * `Allow WoL Result Alerts (SUCCESS / FAILED)`
  * `Allow Manual PC Power-On Monitor Alerts`
  * `Allow Portal "Wake PC" Button`
  * `Allow User to Change Password/PIN`
  * `Allow Critical Health & Node/SSH Alerts`
  * `Allow "Request More Time" Button`
* **Assigned Wake-on-LAN PCs & Time Scheduling Visibility (Slide Toggle):** Assigns specific PCs for portal **Wake PC** buttons and exposes active **Parental Controls -> Time Scheduling** status & **Request More Time** buttons (`+15 Min` to `+2 Hours`).
* **Self-Service Portal Page (`http://<Router-IP>:8099`):** Lets signed-in family members update their own Pushover User Key and Email address, choose their delivery channel (`Pushover Only`, `Email Only`, `Both`), toggle their allowed alert types, send a **Test Push** or **Test Email**, wake assigned PCs, request extra screen time, scan Guest Wi-Fi QR codes, and update their password.

---

[&larr; Previous: Security & Access Control](Security-and-Access-Control) | [Next: Scripts, Logs, Modules & Settings &rarr;](Scripts-Logs-Modules-and-Settings)
