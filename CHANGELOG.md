# Changelog

All notable changes to Slide Stats are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-07

### Added

- Phone-authoritative lift state, with a native ActionMenu on the watch for
  controlling the current lift.
- Watch memory budget guardrails, including a `check-memory` script for CI.
- Pebble iconography for the calendar and disconnected states, including a
  dedicated check-connection icon when no GPS fix is available.

### Changed

- Redesigned the watch UI around phone-authoritative state instead of on-watch
  controls.
- Lift start and end now use mirrored vibration rhythms so the two are easier
  to tell apart.
- Reduced watch memory use across the app.
- Moved undo to the bottom of the watch UI.
- Removed pause, end-day, and manual sync actions now handled by the phone.
- Refined calendar rendering so binder ticks are centered into T shapes.

### Fixed

- Corrected the disconnected/GPS status indicator on the watch face.

## [0.1.0] - 2026-11-23

### Added

- Initial release: lift detection with headless tests and CI.
- Watch UI, day store, formatting, and PKJS stats.
- Phone sync and Clay configuration page.
- Phone-backed Today and Season history.
- Lift detector settings, theme settings, and unit-aware configuration.
- Season picker and per-season data purge tools.
