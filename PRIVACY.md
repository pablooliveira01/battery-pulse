# Privacy Policy — Battery Pulse

**Effective Date:** January 1, 2026  
**Applies to:** Battery Pulse for Zepp OS (`appId: 1144003`)

Battery Pulse is built on a strict **local-first, privacy-by-design** philosophy. Your smartwatch battery telemetry stays on your own devices by default—with no accounts, no developer servers, no tracking SDKs, and no advertising.

---

## 1. Data Accessed & Permissions Explained

Battery Pulse requests only the minimum Zepp OS permissions required for accurate background battery telemetry and adaptive screen rendering:

| Zepp OS Permission | What It Accesses | Why It Is Needed | Stored or Shared? |
| --- | --- | --- | --- |
| `device:os.bg_service` | Continuous background battery transition listener (`Battery.onChange`) and periodic heartbeat | Records exact battery drops/recharges and triggers the optional low-battery vibration alert while the screen is off or in AOD | Watch & phone local storage only |
| `device:os.alarm` | Scheduled OS wake timers | Runs periodic BLE batch uploads (`5x/day` or `3x/day`) and the lightweight 30-minute passive battery probe | Never transmitted |
| `event:os.health.sleep_status`, `event:os.health.wear_status`, `event:os.system.sleep_mode` | Zero-data system state transition wake triggers | Wakes the passive probe to sample **only** the current battery percentage when entering/exiting sleep or putting on/removing the watch (e.g., charging). **Zero sleep scores, heart rate, or health/biometric data are ever read, stored, or transmitted.** | Only battery `%` + timestamp |
| `data:os.device.info` | Screen `width`, `height`, and `screenShape` (round vs. square) | Adapts the watch interface cleanly across 33 supported Amazfit models (8 screen resolutions) | Never transmitted |

### What Battery Pulse NEVER Collects
- No personal identity (name, email, phone number, Zepp account ID)
- No GPS or location data
- No health, heart rate, sleep quality, SpO₂, step, or biometric records
- No contacts, notifications, messages, or advertising identifiers
- No third-party analytics, crash-reporting SDKs, or behavioral telemetry

---

## 2. Where Your Data Lives

- **On Your Watch:** Battery readings, offline upload queue, and service/alarm health metadata are stored strictly in the watch's private local filesystem.
- **On Your Phone (Zepp App):** Synced readings and computed analytics are stored locally inside the Zepp App's `settingsStorage` (rolling window capped at **1,500 readings / 60 days**).
- **Zero Cloud by Default:** Unless you explicitly enable the optional Webhook feature below, **zero bytes ever leave your phone over the internet**.

---

## 3. Optional User-Configured Webhook

Battery Pulse includes an **optional, OFF-by-default** HTTPS Webhook integration inside **Settings → Webhook Integration**.

- HTTP/HTTPS `POST` requests are sent **only** if you explicitly turn the webhook **ON** and enter your own destination URL (such as your personal Home Assistant, n8n workflow, or private server).
- Any optional Bearer token or custom authentication header you configure is stored locally on your phone and sent **solely** to the URL you specified.
- Battery Pulse never routes webhook traffic through any proxy or intermediary server.

---

## 4. AI Diagnostic Prompt Sanitization

The **Diagnostics** tab includes an optional **Generate AI Prompt** helper that prepares a text summary of your watch service health and battery metrics so you can paste it into an AI assistant of your choice (ChatGPT, Gemini, Claude, etc.).

- Nothing is sent automatically; copying and pasting is 100% manual and initiated by you.
- All webhook URLs, Bearer tokens, and custom authentication headers are **automatically stripped/excluded** before the prompt is generated.

---

## 5. Data Control, Export & Deletion

- **Export Anytime:** Copy your full local history in **JSON** or **CSV** format directly from **Settings → Export Local History**.
- **Clear Event Logs:** Clear recent diagnostic sync logs at any time using the 2-tap confirmation button in **Diagnostics**.
- **Complete Deletion:** Uninstalling Battery Pulse from your smartwatch and the Zepp App removes all locally stored watch and phone data.

---

## 6. Contact & Privacy Inquiries

If you have questions about this Privacy Policy or wish to report a privacy concern, please refer to [`SECURITY.md`](SECURITY.md) or open an issue in this repository.
