# Frequently Asked Questions (FAQ)

---

## 1. How do I stop Android or iOS from killing the Zepp App in the background?

Battery Pulse's watch service runs independently on your smartwatch, so **your battery readings are never lost** even if your phone is disconnected. However, for **scheduled automatic BLE syncs** to succeed without opening your phone, the Zepp App must be allowed to stay alive in the background:

### Android
- **Samsung (One UI):** *Settings → Apps → Zepp → Battery → **Unrestricted***; also disable *Put unused apps to sleep* for Zepp under *Device Care → Battery → Background usage limits*.
- **Xiaomi / Redmi / POCO (HyperOS / MIUI):** *Settings → Apps → Manage apps → Zepp → Battery saver → **No restrictions***, enable **Autostart**, and lock the Zepp App card in the Recent Apps switcher.
- **Motorola:** *Settings → Apps → Zepp → App battery usage → **Unrestricted***, and disable *Adaptive Battery* restrictions for Zepp.
- **Google Pixel / Stock Android:** *Settings → Apps → Zepp → App battery usage → Allow background usage → **Unrestricted***.

### iOS
- Keep **Background App Refresh** enabled for the Zepp App (*Settings → Zepp → Background App Refresh*) and avoid force-swiping the Zepp App closed from the App Switcher.

> **Tip:** If you ever see `QUEUE > 0` or `NO_BLE` in Diagnostics, your samples are still safe on the watch—simply ensure Bluetooth is on and tap **`SYNC`** on Tab 2 (or wait for the next sync window).

---

## 2. What is the difference between Balanced (5x/day) and Eco (3x/day) sync?

Both modes collect the **exact same continuous battery resolution** on your watch—only how often the watch wakes Bluetooth to upload batches to your phone changes:

| Schedule | Daily Sync Windows | Best For |
| --- | --- | --- |
| **Balanced · 5x/day** *(Default)* | `09:00 · 12:00 · 15:00 · 18:00 · 21:00` | Fresher daytime charts inside the Zepp App and more frequent webhook updates |
| **Eco · 3x/day** | `09:00 · 15:00 · 21:00` | Maximum watch battery efficiency with fewer Bluetooth wake cycles |

You can switch anytime in **Zepp App → Settings → Sync Schedule** (no settings menu needed on the watch).

---

## 3. How long does initial calibration take?

Right after installing Battery Pulse, the dashboard displays **`CALIBRATING`** until enough real discharge data has been observed:
- **Drain Rate (`%/day`, `%/h`) & Estimated Autonomy:** Requires at least **4 hours** of non-charging discharge coverage and at least **3% battery drop** (charging intervals are ignored so they never distort your rate).
- **Sleep vs. Day Split:** Populates after your first overnight sleep period (`00:00–06:59`) plus daytime usage (`07:00–23:59`).
- **24h Circadian Drain Profile:** Requires discharge coverage across at least **6 distinct hours of the day**, becoming richest after 2–3 days of normal wear.
- **Last Cycles:** Populates after completing your first discharge cycle following a recharge.

---

## 4. Why is today's incomplete bar excluded from the 7-day average and Best/Worst Day?

Suppose your watch normally uses **15%/day**, and you open the Zepp App at **09:30 AM** when today has only used **4%** so far. Including an unfinished morning bar in your 7-day average would artificially drag the average down and falsely crown today as your "Best Day (4%)" while making your last 24h look unusually high.

Battery Pulse automatically detects when today has fewer than **18 hours elapsed or fewer than 18 hours of sample coverage**, styles today's bar as **semi-translucent with a dashed border**, and excludes it from the weekly average and Best/Worst Day until the day matures (falling back to today only on a brand-new install with no prior complete days).

---

## 5. How do JSON/CSV Export and the AI Diagnostic Prompt work?

Because the Zepp App's built-in settings sandbox does not allow writing files directly to your phone's `Downloads` folder, Battery Pulse uses a fast, zero-permission copy workflow:

- **Export Local History (Settings tab):** Tap **EXPORT JSON** or **EXPORT CSV**. A confirmation panel appears immediately with the reading/row count and byte size. Tap the short-labeled copy field (**`Copy JSON`** / **`Copy CSV`**) → long-press the text → **Select all** → **Copy**, then paste into Notes, a file editor, Excel/Sheets, or any analysis tool.
  - CSV columns: `timestamp_iso,timestamp_sec,battery_pct,source`
- **AI Diagnostic Prompt (Diagnostics tab):** Tap **GENERATE AI PROMPT** to build a self-contained troubleshooting brief in your selected language. Copy and paste it into ChatGPT, Gemini, or Claude to get instant plain-language help interpreting service health, alarms, and battery patterns. **All webhook URLs, Bearer tokens, and custom headers are automatically excluded.**

---

## 6. How does the Low-Battery Vibration Alert work with the screen off or in AOD?

When enabled in **Zepp App → Settings → Low-Battery Vibration on Watch**:
- The watch monitors your battery directly in the background and fires a crisp vibration burst when your level reaches your chosen threshold (**`15%`**, **`20%`**, or **`25%`**)—even if the screen is completely off or in Always-On Display.
- **No Repeated Buzzing:** After firing once, the alert locks until you charge above **`threshold + 5%`** (for example, charging to `25%` rearms a `20%` alert).
- **Quiet Night Hours (`21:51–08:00`):** If your watch crosses the threshold while you are asleep, vibration is silently deferred until morning (`08:00`).

---

## 7. Why does `SVC OFF` or `svcDead` occasionally appear after charging or a long workout?

Zepp OS may temporarily suspend background services when memory is reclaimed during magnetic charging or GPS-heavy workouts. Battery Pulse's independent 30-minute passive probe keeps sampling your battery during that time and logs a `Stopped` (`d`) marker rather than forcing an unsafe restart. Simply **open Battery Pulse once on your watch** to restore the continuous background service.
