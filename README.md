# HydroSense — Dual-Tank Water Level & Pump Controller (PWA)

A mobile-friendly Progressive Web App (PWA) for monitoring and controlling the ESP32-S3 Dual-Tank Water Level Controller over local Wi-Fi or VPN.

## Features

- **Live Telemetry & Tank Sensors**: Displays system state, control mode, Wi-Fi RSSI, 3-level Settlement Tank sensors (`Low`, `Mid`, `High`), and 2-level Main Tank sensors (`Mid`, `High`).
- **Pump & Safeguard Controls**: Manual controls for **Well Pump**, **Filter Pump**, and **Backwash Power Relay**, with live elapsed runtime (`mm:ss`) and start timestamps.
- **Last Refill & Usage Stats**: Tracks completion time and duration of the last refill for both tanks, plus **Today**, **Yesterday**, and **Lifetime** runtime and cycle counts.
- **Smart Protections & Scheduling (Settings)**:
  - **Settling Delay & Lockout Threshold**: Configure settling lockout delay (`1–1440` mins) and minimum Well Pump run threshold (`0–600` secs) with `Xh Ym` countdown display.
  - **Rapid Depletion Leak Guard**: Configurable leak-watch window (`0–180` mins) with high-priority `MAIN_RAPID_DEPLETION` alert banner.
  - **Backwash Inhibit Window**: Daily IST schedule (`HH:MM` start/end, including midnight-crossing windows) to hold automatic pumping.
- **Persisted Event Log**: Scrollable log supporting up to 20 IST ISO-8601 entries.
- **Installable PWA**: Works standalone on Android/iOS home screens with offline app-shell caching (`sw.js`) and optional `?ip=<ESP32_IP>` URL parameter auto-configuration.

## Documentation

- **Firmware API & Integration Guide**: See [docs/web-app-integration-guide.md](docs/web-app-integration-guide.md) for the complete `GET /api/status` schema, `POST` endpoints, validation rules, and UI integration checklist.
