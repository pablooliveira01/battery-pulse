<div align="center">
  <img src="docs/assets/banner.svg" alt="Battery Pulse — Local-First Battery Telemetry Engine for Zepp OS 3.0+" width="100%" />
  <br /><br />
  <img src="docs/assets/icon.png" alt="Battery Pulse Icon" width="88" height="88" />
  <h1>Battery Pulse</h1>
  <p><strong>Local-first battery telemetry engine for Zepp OS 3.0+ smartwatches.</strong></p>

  <p>
    <strong>English</strong> &nbsp;|&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Zepp%20OS-3.0%2B-00d8ff?style=flat-square" alt="Zepp OS 3.0+" />
    <img src="https://img.shields.io/badge/Architecture-Local--First-10b981?style=flat-square" alt="Local-First" />
    <img src="https://img.shields.io/badge/Cloud-Zero%20Cloud-6366f1?style=flat-square" alt="Zero Cloud" />
    <img src="https://img.shields.io/badge/Languages-22%20Locales-0284c7?style=flat-square" alt="22 Languages" />
    <img src="https://img.shields.io/badge/Release-v1.0.0-0f172a?style=flat-square" alt="v1.0.0" />
  </p>
</div>

Battery Pulse turns your Amazfit smartwatch into a precision battery telemetry instrument—recording every percentage transition in the background with minimal overhead, syncing offline batches to your phone on scheduled windows, and rendering rich vector analytics directly inside the Zepp App with **zero accounts, zero ads, and zero cloud tracking**.

---

## Watch Interface Showcase (Round & Square)

Purpose-built adaptive layouts spanning **33 Amazfit models** across **8 circular and square/rectangular resolutions**:

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="docs/assets/en/round-tab1.png" alt="Round Watch — Tab 1: Battery Ring, 7D Chart & Autonomy" width="190" /><br />
        <sub><strong>Round · Tab 1</strong><br />Live Ring, 7D Charge Ramps &amp; Autonomy</sub>
      </td>
      <td align="center">
        <img src="docs/assets/en/round-tab2.png" alt="Round Watch — Tab 2: Sleep vs Day & Last Cycles" width="190" /><br />
        <sub><strong>Round · Tab 2</strong><br />Sleep vs. Day, Segmented Cycles &amp; Sync</sub>
      </td>
      <td align="center">
        <img src="docs/assets/en/square-tab1.png" alt="Square Watch — Tab 1: Clean 24H Trend & Drain Rate" width="190" /><br />
        <sub><strong>Square · Tab 1</strong><br />Clean Layout, 24H Trend &amp; Drain Rate</sub>
      </td>
      <td align="center">
        <img src="docs/assets/en/square-tab2.png" alt="Square Watch — Tab 2: Details, Cycles & Sync Dock" width="190" /><br />
        <sub><strong>Square · Tab 2</strong><br />Centered Cycles &amp; In-Place Sync Dock</sub>
      </td>
    </tr>
  </table>
</div>

---

## Technical Highlights

### 1. Resilient Background Engine on the Watch
- **Multi-Layer Collection:** Combines an instant battery transition listener with a lightweight 10-minute heartbeat and an independent passive 30-minute probe so readings are preserved even across firmware sleeps or heavy workouts.
- **Offline Queue & Scheduled BLE Sync:** Samples buffer safely in local watch storage when Bluetooth is disconnected and transfer automatically in batches on **Balanced (`5x/day`)** or **Eco (`3x/day`)** windows—with bounded retry backoff and zero manual maintenance.
- **Smart Low-Battery Vibration Alert:** Triggers a subtle one-time wrist alert at your chosen threshold (**`15%`**, **`20%`**, or **`25%`**) even with the screen off or in Always-On Display (AOD). Automatically respects quiet night hours (`21:51–08:00`) and rearms only after charging (`+5%` hysteresis).
- **In-Place Watch Sync Feedback:** Tapping **`SYNC`** on Tab 2 animates the dock border and perimeter rim cleanly in-place (`cyan` syncing → `green` up-to-date/uploaded / `amber` queued / `red` error), keeping the full-screen sync HUD dedicated strictly to scheduled alarms.

### 2. 3-Tab Zepp App Dashboard & 8 Animated Vector SVGs
Open Battery Pulse inside the Zepp App to explore three focused tabs—**Dashboard**, **Settings**, and **Diagnostics**:
- **8 Declarative SVG Telemetry Charts** (crisp on Android WebView & iOS WKWebView, respecting `prefers-reduced-motion`):
  1. **Hero Radial Telemetry Gauge** — Synchronized arc draw-in and traveling luminous tip marker with an integrated 2×2 KPI panel.
  2. **"When to Charge?" Autonomy Timeline** — Compact horizontal countdown from `Now (%)` → ideal charge / alert milestone → estimated `0%`.
  3. **Battery Curve (`24H | 48H | 7D | Cycle`)** — Single linear sweep reveal, discharge/charge gradients, low-battery threshold line, charge-peak bolts, and dashed future forecast.
  4. **24h Circadian Drain Profile** — Hourly intensity heatmap (`00h–23h`) highlighting overnight sleep vs. daytime peaks (`%/h`).
  5. **7-Day Daily Consumption** — Gradient bars, charge-day markers, collision-free weekly average, and **automatic exclusion of the incomplete current day** from averages and Best/Worst Day stats.
  6. **Day vs. Night Split** — Proportional split bar with automatic consumption multiplier insight (e.g., `Day uses 3.9× more than sleep`).
  7. **Discharge Cycle Efficiency** — Rounded gradient rails comparing each closed cycle against your historical average.
  8. **Live Pipeline Health & `TRACE BG` Sparkline** — 3-stage vertical health flow (`Background Service` → `30m Probe & Offline Queue` → `Sync & App`) with human-readable trace labels (`Drop · Timer · Probe · Stopped`).
- **3 Visual Themes & 22 Languages:** Instant switching between **Cyber Dark**, **AMOLED Pure**, and **Clean Light**, plus a custom language picker covering all **22 official Zepp OS locales**.
- **Built-In Power Tools:** Synchronous copyable **JSON / CSV export**, **sanitized AI Diagnostic Prompt** (zero credentials included), 2-tap destructive log clear, 30-second alarm self-test, and **optional HTTPS Webhooks** (disabled by default).

### 3. Privacy by Design
- **100% Local-First:** All watch readings and up to 60 days (1,500 readings) of phone history stay strictly on your own devices.
- **No Accounts, No Ads, No Hidden Telemetry:** Zero developer servers, zero analytics SDKs, zero health/biometric data access.
- **Every Permission Justified:** Full permission breakdown in [`PRIVACY.md`](PRIVACY.md).

---

## Quick Links & Support

| Resource | Description |
| --- | --- |
| [Architecture Overview](docs/ARCHITECTURE.md) | 4-layer conceptual pipeline, offline resilience, and analytics design |
| [Webhooks & Automation Guide](docs/WEBHOOKS.md) | Exact JSON HTTP contract + Home Assistant, n8n, and Grafana/InfluxDB recipes |
| [Device & Language Compatibility](docs/COMPATIBILITY.md) | Full matrix of 33 supported Amazfit models (8 targets) & 22 locales |
| [FAQ & Troubleshooting](docs/FAQ.md) | Android/iOS background tips, 5x vs. 3x sync, calibration, JSON/CSV export & AI prompt |
| [Privacy Policy](PRIVACY.md) | Complete permission audit and local-first privacy guarantees |
| [Changelog](CHANGELOG.md) | Release history starting from `v1.0.0` |
| [Security Policy](SECURITY.md) | Responsible reporting channel for security or privacy concerns |

### Community Issue Forms
- [Report a Bug](.github/ISSUE_TEMPLATE/bug_report.yml) — Share watch model, OS details, and sanitized diagnostics
- [Suggest a Translation Fix](.github/ISSUE_TEMPLATE/translation_fix.yml) — Help polish any of the 22 supported languages
- [Request a Feature or Integration](.github/ISSUE_TEMPLATE/feature_request.yml) — Propose new analytics or webhook recipes

---

<div align="center">
  <sub>
    <strong>Battery Pulse</strong> — All Rights Reserved.<br />
    The application source code is proprietary and closed-source. This public repository serves as the official hub for documentation, privacy transparency, webhook integrations, and community support.
  </sub>
</div>
