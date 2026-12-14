# Changelog

All notable changes to the Deauther Commander release bundles.

## v1.3.0 — 2026-12-15

### Android app 1.3.0

- Added a branded **splash screen** with a digital-rain animation, typewriter
  boot log, progress bar, developer credit and tap-to-skip.
- Reworked the UI into **four tabs**: Monitor, Networks, Control and Console,
  with a custom tab bar and fade transitions.
- **Monitor dashboard**: state / frames / rate / targets tiles, FPS sparkline,
  auto-stop countdown, quick scan/attack/stop, last-run summary and a board card
  (firmware, uptime, heap, persisted settings).
- **Automatic USB connect** on launch, on USB attach and on resume; remembers
  the last VID/PID/device name and falls back to the first supported adapter.
- Added a pulsing attack status dot and haptic feedback on attack start/stop.
- **Console**: dedicated scrollable log with a visible scrollbar, auto-follow
  only while at the bottom, and a **Latest ↓** button to jump back.
- **Access point list**: fixed scrolling, visible scrollbar, scroll position is
  kept across selection refreshes; resets on scan/search/filter changes.
- Keyboard no longer covers the console/AP list when switching tabs.
- **Removed demo mode** completely.
- Branding: developer credit on splash, dashboard footer, About card, console
  footer, notification and menu; added an **Email developer** action.
- Bumped to versionCode 5 / versionName 1.3.0.

### Firmware 1.2.0

- Serial CLI at 115200 8N1 with `cfg`, `save`, `defaults`, `stream on|off`.
- `attack <idx|all> [for <seconds>]` with 1–3600 s auto-stop handled on-board.
- Persistent settings in NVS and `INFO saved=` reporting.
- `STATUS timer=/stream=` telemetry and `EVENT STOPPED timer`.
- Branded boot banner (`RTL8720dn-Deauther cli=1.2.0 by byte-sajid`), help
  footer and `INFO author=byte-sajid`.

### Compatibility

- App 1.3.0 speaks protocol **1.2.0**.
- Firmware 1.1.x still works with polling fallback (no streaming/persistence).

## v1.2.0 — previous

- Initial public serial-CLI firmware and Android app release:
  scan, access point list, attack/stop, tuning, console, export, history.
