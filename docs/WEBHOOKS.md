# Webhooks & Automation Guide

Battery Pulse works **100% offline and local-first by default**. For power users who want smart-home alerts, custom dashboards, or long-term database archiving, the Zepp App includes an **optional HTTPS Webhook** under **Settings → Webhook Integration**.

---

## HTTP Delivery Contract

| Property | Value |
| --- | --- |
| **Default State** | **Disabled (`OFF`)** — zero network traffic until explicitly enabled by the user |
| **HTTP Method** | `POST` |
| **Accepted URLs** | Valid `https://` (recommended) or `http://` (e.g., local LAN Home Assistant), max 512 chars, no whitespace/control chars |
| **Request Timeout** | `6,500 ms` |
| **Delivery Behavior** | Non-blocking, best-effort forwarding immediately after a successful watch → phone sync batch. A failed webhook **never** blocks or discards your local watch/phone history. |
| **Retry Policy** | Single request per sync batch (no aggressive background retry loops that drain phone battery). Status (`OK HTTP 200`, `HTTP 5xx`, `NETWORK_ERROR`) is shown directly inside **Settings → Webhook Integration**. |

### HTTP Headers Sent
- Always included:
  - `Content-Type: application/json`
- Optional (configured in **Settings → Webhook Integration**):
  - `Authorization: Bearer <token>` — sent when **Bearer Token** is provided
  - `<Custom-Header-Name>: <value>` — sent when **Custom Header** is provided in `Key: Value` format (header names must match `[A-Za-z0-9-]+`; CR/LF characters are automatically stripped)

---

## Exact JSON Payload Schema

### 1. Live Telemetry Batch Payload
Sent whenever your watch transfers one or more new battery points to your phone:

```json
{
  "app": "battery-pulse",
  "version": "1.0.0",
  "sentAt": "2026-01-15T15:00:04.120Z",
  "points": [
    { "ts": 1768478400, "pct": 84, "src": "c" },
    { "ts": 1768480200, "pct": 84, "src": "p" },
    { "ts": 1768482000, "pct": 83, "src": "c" }
  ],
  "analytics": {
    "currentPct": 83,
    "status": "stable",
    "charging": false,
    "drainPerDay": 11.4,
    "drainPerHour": 0.48,
    "estAutonomyHours": 174.7,
    "sinceChargeHours": 38.0
  }
}
```

#### Field Reference

| Field | Type | Description |
| --- | --- | --- |
| `app` | `string` | Constant identifier: `"battery-pulse"` |
| `version` | `string` | App version string (e.g., `"1.0.0"`) |
| `sentAt` | `string` | ISO-8601 UTC timestamp when the phone forwarded the webhook |
| `points` | `array` | Chronological list of battery readings received in this batch |
| `points[].ts` | `number` | Unix timestamp in **seconds** (UTC) |
| `points[].pct` | `number` | Integer battery percentage (`0`–`100`) |
| `points[].src` | `string` | Reading source tag: `"c"` (battery % change), `"t"` (10m timer heartbeat), `"p"` (30m passive probe), `"m"` (manual app open), `"s"` (scheduled alarm sync), `"w"` (service wake) |
| `analytics` | `object` *(optional)* | Compact analytics snapshot recalculated right before forwarding |
| `analytics.currentPct` | `number \| null` | Latest battery percentage (`0`–`100`) |
| `analytics.status` | `"stable" \| "calibrating"` | `"stable"` once minimum discharge calibration window is reached |
| `analytics.charging` | `boolean` | `true` if a recent upward charge transition was detected |
| `analytics.drainPerDay` | `number \| null` | Discharge-only consumption rate in `%/day` (`null` while calibrating) |
| `analytics.drainPerHour` | `number \| null` | Discharge-only consumption rate in `%/hour` (`null` while calibrating) |
| `analytics.estAutonomyHours` | `number \| null` | Estimated hours remaining until `0%` (`null` while charging or calibrating) |
| `analytics.sinceChargeHours` | `number \| null` | Hours elapsed since the last detected charge (`null` if no charge seen yet) |

### 2. Connection Test Payload
Sent when tapping **Test Connection** inside **Settings → Webhook Integration**:

```json
{
  "app": "battery-pulse",
  "version": "1.0.0",
  "sentAt": "2026-01-15T15:02:10.000Z",
  "test": true,
  "points": []
}
```

> **Tip:** Check `test === true` (or `points.length === 0`) in your automation to return `200 OK` without writing empty rows into your database.

---

## Ready-to-Use Integration Recipes

### Recipe 1 — Home Assistant (Template Sensors + Low-Battery Notification)

Add trigger-based template sensors to your `configuration.yaml` (using a strong random webhook ID):

```yaml
template:
  - trigger:
      - platform: webhook
        webhook_id: "replace_with_a_long_random_secret_id"
        allowed_methods:
          - POST
        local_only: false
    condition:
      - condition: template
        value_template: "{{ trigger.json.test is not defined and trigger.json.analytics is defined }}"
    sensor:
      - name: "Watch Battery Level"
        unique_id: battery_pulse_level
        device_class: battery
        unit_of_measurement: "%"
        state_class: measurement
        state: "{{ trigger.json.analytics.currentPct | int }}"
        attributes:
          charging: "{{ trigger.json.analytics.charging }}"
          status: "{{ trigger.json.analytics.status }}"
          last_sync: "{{ trigger.json.sentAt }}"

      - name: "Watch Drain Rate"
        unique_id: battery_pulse_drain_day
        unit_of_measurement: "%/day"
        state_class: measurement
        state: "{{ trigger.json.analytics.drainPerDay | float(0) | round(1) }}"

      - name: "Watch Estimated Autonomy"
        unique_id: battery_pulse_autonomy_hours
        unit_of_measurement: "h"
        state_class: measurement
        state: "{{ trigger.json.analytics.estAutonomyHours | float(0) | round(1) }}"
```

Optional Home Assistant automation to alert your phone or flash a smart lamp when your watch drops below `20%`:

```yaml
automation:
  - alias: "Notify when Amazfit watch battery is low"
    trigger:
      - platform: numeric_state
        entity_id: sensor.watch_battery_level
        below: 20
    condition:
      - condition: template
        value_template: "{{ not state_attr('sensor.watch_battery_level', 'charging') }}"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "Watch Battery Low"
          message: >
            Amazfit battery is at {{ states('sensor.watch_battery_level') }}%
            (~{{ states('sensor.watch_estimated_autonomy') }}h remaining).
```

Set your Battery Pulse Webhook URL to:
`https://your-ha-domain.example/api/webhook/replace_with_a_long_random_secret_id`

---

### Recipe 2 — n8n Workflow (Ingest, Guard Test Pings & Route Alerts)

1. Add a **Webhook** node:
   - **HTTP Method:** `POST`
   - **Path:** `battery-pulse`
   - **Authentication:** Header Auth (e.g., `X-API-Key` matching the Custom Header field in Battery Pulse)
2. Add an **IF** node to skip test pings:
   - Condition: `{{ $json.body.test }}` is not equal to `true`
3. Add a **Code** node (or Telegram/Discord/Slack node) to extract and route metrics:

```json
{
  "watch_pct": "={{ $json.body.analytics.currentPct }}",
  "drain_per_day": "={{ $json.body.analytics.drainPerDay }}",
  "autonomy_days": "={{ ($json.body.analytics.estAutonomyHours / 24).toFixed(1) }}",
  "batch_points": "={{ $json.body.points.length }}",
  "is_low": "={{ !$json.body.analytics.charging && $json.body.analytics.currentPct <= 20 }}"
}
```

From the `is_low` branch, trigger Telegram, Pushover, email, or archive every point from `body.points` into Google Sheets / PostgreSQL / Notion.

---

### Recipe 3 — InfluxDB v2 + Grafana (Line Protocol Mapping)

Forward Battery Pulse batches through a tiny webhook receiver (or n8n HTTP Request node) into InfluxDB v2 `/api/v2/write?org=YOUR_ORG&bucket=telemetry&precision=s`:

#### Line Protocol Mapping Example
Each item in `points` maps directly to a time-series point with second precision (`precision=s`):

```text
watch_battery,app=battery-pulse,src=c pct=84i 1768478400
watch_battery,app=battery-pulse,src=p pct=84i 1768480200
watch_battery,app=battery-pulse,src=c pct=83i 1768482000
watch_battery_stats,app=battery-pulse,status=stable current_pct=83i,drain_per_day=11.4,drain_per_hour=0.48,est_autonomy_h=174.7,since_charge_h=38.0 1768482004
```

#### Sample Grafana Flux Query (Battery Curve + Daily Drain)

```flux
from(bucket: "telemetry")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r._measurement == "watch_battery" and r._field == "pct")
  |> aggregateWindow(every: v.windowPeriod, fn: last, createEmpty: false)
```

---

## Security Best Practices

- **Always prefer `HTTPS`** whenever your endpoint is reachable over the internet; reserve plain `http://` strictly for trusted private LAN addresses (such as a local Home Assistant IP).
- **Authenticate every endpoint:** Use a long random webhook path, a **Bearer Token**, or a **Custom Header** (e.g., `X-API-Key: <random-secret>`).
- **Disabled by default for a reason:** Keeping webhooks `OFF` guarantees zero outbound network activity for users who only want local watch + phone telemetry.
- **Diagnostics never leak secrets:** Even when webhooks are enabled, the built-in **Generate AI Prompt** helper automatically strips your URL, token, and custom headers before displaying diagnostic text.
