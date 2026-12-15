# Web App / PWA Integration & Update Guide

Summary of all REST API changes and recommended web dashboard UI updates required for the upgraded ESP32-S3 Water Level Controller firmware.

---

## 1. New Fields in `GET /api/status`

| Group | Field | Type | Description / UI Usage |
|---|---|---|---|
| **Live Pump Runtime** | `well_pump_runtime_secs` | `number` | Live elapsed seconds while Well Pump is ON (`0` when OFF) |
| | `well_pump_started_at` | `string \| null` | IST ISO-8601 start timestamp while ON (`null` when OFF) |
| | `filter_pump_runtime_secs` | `number` | Live elapsed seconds while Filter Pump is ON (`0` when OFF) |
| | `filter_pump_started_at` | `string \| null` | IST ISO-8601 start timestamp while ON (`null` when OFF) |
| **Cumulative Totals** | `total_well_secs` | `number` | Lifetime Well Pump runtime in seconds (persisted in NVS) |
| | `total_well_cycles` | `number` | Lifetime Well Pump run count |
| | `total_filter_secs` | `number` | Lifetime Filter Pump runtime in seconds (persisted in NVS) |
| | `total_filter_cycles` | `number` | Lifetime Filter Pump run count |
| **Daily Summaries** | `today_well_mins` | `number` | Well Pump runtime today (IST calendar day) |
| | `today_filter_mins` | `number` | Filter Pump runtime today (IST calendar day) |
| | `yesterday_well_mins` | `number` | Archived previous IST day's Well Pump minutes |
| | `yesterday_filter_mins` | `number` | Archived previous IST day's Filter Pump minutes |
| **Rapid Depletion Leak Alert** | `rapid_drain_window_mins` | `number` | Configured leak-watch window (`0` = disabled, `1..180` mins) |
| | `rapid_drain_armed` | `boolean` | `true` while actively watching for rapid drain after Main Tank fill |
| **Settling Lockout Threshold** | `min_well_lockout_secs` | `number` | Minimum Well Pump run (`0..600` secs, default `30`) required to trigger settling lockout |
| **Backwash Inhibit Window** | `backwash_inhibit_active` | `boolean` | `true` while automatic pumping is currently held by the scheduled window |
| | `backwash_window_enabled` | `boolean` | Whether the schedule is enabled (defaults to `false`) |
| | `backwash_window_start` | `string` | Window start in IST `"HH:MM"` (default `"06:15"`) |
| | `backwash_window_end` | `string` | Window end in IST `"HH:MM"` (default `"07:45"`) |

### Sample `GET /api/status` Response

```json
{
  "state": "IDLE",
  "fault": "NONE",
  "manual_mode": false,
  "well_pump": false,
  "well_pump_runtime_secs": 0,
  "well_pump_started_at": null,
  "filter_pump": false,
  "filter_pump_runtime_secs": 0,
  "filter_pump_started_at": null,
  "backwash_enabled": true,
  "settling_delay_mins": 360,
  "min_well_lockout_secs": 30,
  "settling_remaining_secs": 0,
  "system_time": "2026-12-02T00:08:33+05:30",
  "timezone": "+05:30",
  "last_settle_refill_time": "2026-12-01T14:10:46+05:30",
  "last_settle_duration_secs": 1420,
  "last_main_refill_time": "2026-12-01T16:30:12+05:30",
  "last_main_duration_secs": 890,
  "total_well_secs": 145200,
  "total_well_cycles": 112,
  "total_filter_secs": 98400,
  "total_filter_cycles": 94,
  "today_well_mins": 45,
  "today_filter_mins": 32,
  "yesterday_well_mins": 40,
  "yesterday_filter_mins": 28,
  "rapid_drain_window_mins": 30,
  "rapid_drain_armed": false,
  "backwash_inhibit_active": false,
  "backwash_window_enabled": false,
  "backwash_window_start": "06:15",
  "backwash_window_end": "07:45",
  "rssi": -74,
  "sensors": {
    "settle_low_wet": true,
    "settle_mid_wet": true,
    "settle_high_wet": true,
    "main_mid_demand": false,
    "main_high_full": true
  },
  "events": [
    "2026-12-02T00:08:33+05:30 - Backwash Power Safeguard: CUT OFF (Critical Low!)",
    "2026-12-02T00:08:26+05:30 - Controller booted.",
    "2026-12-02T00:08:25+05:30 - Power restored -> Resuming Settlement Tank fill."
  ]
}
```

---

## 2. Behavioral Changes to Existing `GET /api/status` Fields

- **New `fault` enum value:** Handle `"MAIN_RAPID_DEPLETION"` in fault banners and status mappings (existing values: `"NONE"`, `"SETTLE_SENSORS_INVERTED"`, `"WELL_PUMP_RUNTIME_EXCEEDED"`, `"FILTER_PUMP_RUNTIME_EXCEEDED"`).
- **`events` array size & format:**
  - Now holds up to **20** persisted entries (previously 5 RAM-only entries) and **no longer includes empty `""` placeholder entries** (length is `0..20`).
  - Each entry now starts with full ISO-8601 IST date + time (`"YYYY-MM-DDTHH:MM:SS+05:30 - <message>"`) instead of time-only (`"HH:MM:SS+05:30 - <message>"`). Update any string splitting or timestamp formatting in the UI.
- **IST Timestamps (`system_time`, `last_*_refill_time`):** Accurate IST (`+05:30`) backed by automatic UTC -> DS3231 NTP sync. Standard JavaScript `new Date(ts)` parses them directly without offset workarounds.
- **Manual Run Telemetry & Settling Rest Behavior:**
  - `last_settle_duration_secs`, `last_settle_refill_time`, `last_main_duration_secs`, and `last_main_refill_time` now update after **manual** pump stops, pump-to-pump switches, `/api/auto`, `/api/reset`, and safety shutoffs as well as automatic fills.
  - Running the Well Pump manually for at least `min_well_lockout_secs` (default `30` seconds) automatically enters `"SETTLING_LOCKOUT"` when stopped (even if the High sensor was not reached, and across power outages).
  - Running the Filter Pump manually **during** `"SETTLING_LOCKOUT"` remains permitted, and automatic low-water backwash protection stays active unless Backwash Power itself is manually overridden; returning to Auto preserves the remaining settling countdown.
  - `manual_mode` automatically resets to `false` (Automatic) on every power reboot and at midnight IST.

---

## 3. New & Updated `POST` Endpoints

### New Endpoints

#### `POST /api/reset_lifetime`
- **Parameters:** `pump=all|well|filter` *(optional, defaults to `all`)* — resets cumulative lifetime seconds and cycle counters in flash memory without affecting today's/yesterday's summaries.
- **Success Response (`200 OK`):**
  ```json
  {
    "status": "ok",
    "reset": "all",
    "total_well_secs": 0,
    "total_well_cycles": 0,
    "total_filter_secs": 0,
    "total_filter_cycles": 0
  }
  ```
- **Error Response (`400 Bad Request`):** Invalid `pump` value.

#### `POST /api/min_well_lockout`
- **Parameters:** `secs=0..600` (minimum Well Pump runtime in seconds required to start settling lockout on stop/power-outage; default `30`)
- **Success Response (`200 OK`):**
  ```json
  { "status": "ok", "min_well_lockout_secs": 30 }
  ```
- **Error Response (`400 Bad Request`):** Missing or out-of-range/non-integer `secs`.

#### `POST /api/rapid_drain`
- **Parameters:** `mins=0..180` (`0` disables rapid-depletion monitoring; `1..180` sets the leak-detection window in minutes)
- **Success Response (`200 OK`):**
  ```json
  { "status": "ok", "rapid_drain_window_mins": 30 }
  ```
- **Error Response (`400 Bad Request`):** Missing or out-of-range/non-integer `mins`.

#### `POST /api/backwash_window`
- **Parameters:**
  - `enabled=1|0` *(required)*
  - `start=HH:MM` and `end=HH:MM` *(optional if only toggling `enabled`; both required when updating times; `00:00..23:59`, `start != end`; supports midnight-crossing windows such as `23:30` -> `01:00`)*
- **Success Response (`200 OK`):**
  ```json
  {
    "status": "ok",
    "backwash_window_enabled": true,
    "backwash_window_start": "06:15",
    "backwash_window_end": "07:45",
    "backwash_inhibit_active": false
  }
  ```
- **Error Response (`400 Bad Request`):** Invalid `enabled`, malformed `HH:MM`, missing pair, or identical `start` and `end`.

### Stricter Validation on Existing Endpoints

| Endpoint | Validation Change |
|---|---|
| `POST /api/well_pump` | `state` **must** be `"1"` or `"0"` (other values now return HTTP `400`) |
| `POST /api/filter_pump` | `state` **must** be `"1"` or `"0"` (other values now return HTTP `400`) |
| `POST /api/backwash_power` | `state` **must** be `"1"` or `"0"` (other values now return HTTP `400`) |
| `POST /api/set_delay` | `mins` **must** be an integer `1..1440` (`0` and non-numeric strings now return HTTP `400`) |
| `POST /api/sync_time` | Optional offline fallback only (internet NTP syncs the clock automatically). Requires a valid UTC Unix timestamp (`>= 1700000000`, e.g. `Math.floor(Date.now() / 1000)`) — returns HTTP `400` on invalid values; do **not** add `+19800`. |

---

## 4. Recommended UI Implementation Checklist

- [x] **Live Pump Cards (Well & Filter):**
  - While `well_pump` / `filter_pump` is `true`, render live elapsed time (`well_pump_runtime_secs` / `filter_pump_runtime_secs`, e.g., `mm:ss`) and `"Started at HH:MM:SS"` parsed from `well_pump_started_at` / `filter_pump_started_at`.
  - Hide or show idle state when `*_started_at` is `null`.
- [x] **Usage & Lifetime Stats Card:**
  - Display **Today** vs **Yesterday** runtime minutes (`today_well_mins`, `today_filter_mins`, `yesterday_well_mins`, `yesterday_filter_mins`).
  - Display **Lifetime Totals**: `total_well_secs` / `total_filter_secs` (formatted as hours & minutes) alongside `total_well_cycles` / `total_filter_cycles`, plus a Reset button wired to `POST /api/reset_lifetime` (with confirmation prompt).
- [x] **Settling Lockout Threshold Setting:**
  - Add a numeric input (`0..600` seconds, default `30`) bound to `min_well_lockout_secs` and wired to `POST /api/min_well_lockout`.
- [x] **Rapid Depletion Leak Guard UI:**
  - Show a high-priority leak alert banner with a Reset action when `fault === "MAIN_RAPID_DEPLETION"`.
  - Show a subtle status pill (e.g., *"Leak watch active"*) when `rapid_drain_armed === true`.
  - Add a settings control (`0..180` mins or Enable toggle + minutes input) wired to `POST /api/rapid_drain`.
- [x] **Scheduled Backwash Inhibit UI:**
  - Display an *"Auto-fill held (Backwash Window)"* badge when `backwash_inhibit_active === true`.
  - Add an Enable toggle + two `<input type="time">` fields (`start` / `end`, defaulting to `06:15`–`07:45`) wired to `POST /api/backwash_window`.
- [x] **Event Log Panel:**
  - Make scrollable for up to 20 persisted entries.
  - Parse full ISO-8601 IST timestamps (`YYYY-MM-DDTHH:MM:SS+05:30`) cleanly (showing date when entries span multiple days).
- [x] **Manual Sync Time Button (Optional):**
  - Hide or move to an Advanced/Diagnostics menu since NTP now syncs automatically whenever Wi-Fi is connected.
