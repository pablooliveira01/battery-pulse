# Changelog

All notable changes to **Battery Pulse** are documented in this file.  
This project adheres to [Semantic Versioning](https://semver.org/) and follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

---

## [1.0.0] — 2026-12-25

Initial public release submitted to the Zepp App Store (`appId: 1144003`).

### Watch App (Zepp OS 3.0+)
- **Adaptive Round & Square UI (33 Models · 8 Targets):** Purpose-built 3-tab vertical interface (`Tab 1`: live battery gauge, interactive `24H / 7D / Cycle` 4-band gradient chart, real drain rate & autonomy; `Tab 2`: Sleep vs. Day breakdown, centered segmented recent cycles & in-place animated `SYNC` dock; `Tab 3`: support QR code).
- **Resilient Background Collection:** Continuous `Battery.onChange` listener with 10-minute heartbeat, independent 30-minute passive read-only probe, atomic watch storage with `.bak` recovery, and offline ring-buffer backfill.
- **Dedicated Alarm Auto-Sync HUD:** Scheduled BLE batch transfers (`Balanced · 5x/day` or `Eco · 3x/day`) with bounded retry backoff, orphan alarm pruning, and automatic exit.
- **Smart Low-Battery Vibration Alert:** Configurable `15%`, `20%`, or `25%` threshold with `+5%` charge hysteresis, quiet-hours deferral (`21:51–08:00`), and screen-off / AOD operation.

### Zepp App Companion
- **3-Tab Telemetry Dashboard:** Clean navigation across **Dashboard**, **Settings**, and **Diagnostics**.
- **8 Vector SVG Charts with Subtle Declarative Animations:**
  - Synchronized **Hero Radial Telemetry Gauge**
  - **"When to Charge?" Autonomy Timeline**
  - **Battery Curve** (`24H | 48H | 7D | Cycle`) with unified sweep reveal, low-battery alert line, charge-peak bolts, and dashed future forecast
  - **24h Circadian Drain Profile** (00h–23h heatmap with night band, peak `%/h` badge, and Peak vs. Most Efficient summary)
  - **7-Day Daily Consumption** with partial current-day detection (excluded from weekly average and best/worst day to avoid early-morning skew)
  - **Day vs. Night Split** with automatic consumption multiplier insight
  - **Discharge Cycle Efficiency** with comparative badges vs. historical average
  - **Live Pipeline Health & `TRACE BG` Sparkline** with 3-stage vertical status flow and human-readable source labels
- **3 Themes & 22 Languages:** *Cyber Dark*, *AMOLED Pure*, and *Clean Light* themes plus a custom language switcher covering all 22 official Zepp OS locales.
- **Local Export & Diagnostics:** Synchronous copyable **JSON** and **CSV** history export, sanitized **AI Diagnostic Prompt** generator, 2-tap destructive log clear, 30-second alarm self-test, and optional **HTTPS Webhook** integration (disabled by default).
