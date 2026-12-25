# Architecture Overview

Battery Pulse is engineered as a **four-layer, local-first telemetry pipeline** designed specifically for the tight RAM, flash, and power budgets of Zepp OS 3.0+ smartwatches.

---

## High-Level 4-Layer Pipeline

```mermaid
flowchart LR
    subgraph L1["1 · Watch UI"]
        UI["3-Tab Dashboard<br/>Live Ring · 24H/7D/Cycle Chart<br/>Sleep vs Day · Cycles · Sync Dock"]
        HUD["Alarm Sync HUD<br/>Dedicated Auto-Sync<br/>Auto-Exit on Complete"]
    end

    subgraph L2["2 · Background Capture"]
        SVC["Background Service<br/>Instant % Change Listener<br/>10m Heartbeat · Low-Bat Alert"]
        PRB["30m Passive Probe<br/>Read-Only Health Check<br/>Sleep / Wear Wake Triggers"]
    end

    subgraph L3["3 · Atomic Queue & BLE Sync"]
        STO["Watch Local Storage<br/>Append-Safe Log<br/>Atomic State + Backup Recovery"]
        BLE["Scheduled BLE Batching<br/>Balanced 5x/d or Eco 3x/d<br/>Bounded Retry Backoff"]
    end

    subgraph L4["4 · Zepp App (Phone Local-First)"]
        ENG["Local Analytics Engine<br/>60-Day History (1,500 pts)<br/>Unidirectional Prefs Push"]
        WEB["3-Tab Companion UI<br/>8 Vector SVGs · 3 Themes<br/>JSON/CSV Export · AI Prompt"]
        WH["Optional HTTPS Webhook<br/>Off by Default"]
    end

    SVC --> STO
    PRB --> STO
    STO --> UI
    STO --> BLE
    HUD --> BLE
    UI <--> BLE
    BLE <--> ENG
    ENG <--> WEB
    ENG -.->|"User-enabled only"| WH
```

---

## Core Engineering Principles

### 1. Multi-Layer Capture Without Fighting the Watch OS
Smartwatch operating systems aggressively reclaim background memory during magnetic charging or GPS workouts. Battery Pulse handles this gracefully instead of fighting the firmware:
- **Primary Background Service** listens directly to battery percentage transitions and writes compact records locally while also enforcing the low-battery vibration rule with the screen off or in AOD.
- **Independent 30-Minute Passive Probe** wakes briefly on a lightweight system alarm and on sleep/wear state transitions solely to sample the current battery percentage and observe whether the primary service is still running. By design, the passive probe **never** forces a cold service restart from the background—preventing memory spikes or OS stability errors. Opening the watch app once seamlessly restores the service whenever needed.

### 2. Offline-First Watch Queue & Resilient BLE Sync
- **Zero Data Loss Without Bluetooth:** Every reading is appended safely to local watch storage (with atomic backup recovery for state metadata). If your phone is out of range for hours or days, samples remain queued on the watch.
- **Fixed Windows + Bounded Retry:** Scheduled syncs wake at predictable daytime windows (**Balanced `5x/day`**: `09:00 / 12:00 / 15:00 / 18:00 / 21:00`, or **Eco `3x/day`**: `09:00 / 15:00 / 21:00`). If Bluetooth is unavailable, retries use bounded backoff (`+10m → +20m → +30m`, never overshooting the next window and never waking during quiet hours).
- **Single Source of Truth for Preferences:** All user preferences live exclusively in the Zepp App on your phone and propagate unidirectionally to the watch during sync—eliminating conflicting settings between phone and wrist.

### 3. Clean Battery Analytics (Distortion-Free Math)
- **Discharge-Only Drain Rate:** Charging ramps are automatically detected and excluded from discharge slope calculations so plugging in your watch mid-week never corrupts your real `%/day`, `%/h`, or estimated autonomy.
- **Partial Current-Day Exclusion:** Early-morning partial usage (for example, `4%` spent by `09:30` today) is visually distinguished on the 7-day chart with a translucent dashed bar and **excluded from the 7-day weekly average, Best/Worst Day, and `24H vs 7D Avg` delta** until sufficient hours have elapsed (with automatic fallback when no complete prior day exists yet).
- **Circadian 24-Hour Profiling:** Discharge segments are distributed proportionally across calendar hour boundaries (`00h–23h`) while discarding charge intervals and extreme sensor outliers, revealing true overnight standby efficiency vs. daytime peak hours.

### 4. Thoughtful Low-Battery Wrist Alerts
- **Screen-Off & AOD Capable:** Evaluated directly inside the watch background pipeline so you don't need to open the app to be warned.
- **+5% Hysteresis (No Repeat Buzzing):** Once triggered at your chosen threshold (`15%`, `20%`, or `25%`), the alert will not fire again due to small percentage fluctuations; it rearms only after charging back above `threshold + 5%`.
- **Quiet-Hours Protection (`21:51–08:00`):** Alerts crossed overnight are silently deferred until morning so your watch never vibrates while you sleep.

### 5. Zero-Leak Separation Between Watch and Phone
- The watch binaries remain ultra-compact and strictly isolated from phone-side analytics, SVG chart builders, and localization dictionaries.
- All 8 animated vector SVG visualizations are generated on the phone side as pure self-contained markup (`data:image/svg+xml;base64,...`) without `<script>`, `<foreignObject>`, or heavy blur filters, maintaining smooth 60 fps scrolling across Android WebView and iOS WKWebView.
