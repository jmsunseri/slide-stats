# Slide Stats

A Pebble watchapp (Emery and Gabbro) that counts ski runs and vertical gained.
The phone runs lift detection, owns the day, and serves a Clay configuration
page; the watch draws the summary and sends commands back. Built with Alloy,
Moddable, and Poco.

## Layout

- `src/embeddedjs/main.js` — watch UI, screens, and AppMessage handling.
- `src/embeddedjs/lib/` — shared watch-side helpers (`detector.js`, `format.js`,
  `day-store.js`).
- `src/pkjs/` — phone runtime: detection, storage, Clay page, settings.
- `src/c/` — Moddable/Pebble glue and XS pool split (`mdbl.c`).
- `test/` — Node tests for the detector, stores, phone runtime, Clay config,
  sync handlers, and restart cases.
- `docs/` — design notes and phone-authoritative architecture.

## Checks

Run all four before cutting a release:

```sh
node --test test/*.test.mjs
pebble build
npm run check-memory
npm run test:boot
```

After changing watch code (`src/embeddedjs/`, `src/c/`) also run
`npm run check-memory` and `npm run test:boot`.

`npm run test:boot` (`tools/boot-smoke.sh`) installs the archive on each
emulator headless, waits for the first frames, then fails on
`fxAbort`, `Slot allocation`, `clip or origin not popped`, or `Fatal Error`.
Logs land in `build/boot-<platform>.log`; screenshots in
`build/boot-<platform>.png`.

The unit tests and memory gate are not enough on their own: both a too-small
slot pool and an unbalanced Poco clip have aborted the app at startup while the
gate reported a healthy margin. `check-memory` models totals, not usage.
The emulator cannot exercise real lift detection (its fake GPS has no
altitude); detection needs a watch and phone outdoors.

## Emulator gotchas

- `pebble install --emulator <platform> --vnc --logs` auto-launches this
  watchapp. Pressing Select to "start" it opens the More ActionMenu instead.
- Every `pebble` command aimed at a running emulator must pass the same `--vnc`
  flag the emulator was started with; a mismatch makes `pebble-tool` kill and
  relaunch it, usually ending in `Emulator launch timed out`.
- A `slide-stats: state send failed` line at startup is a non-fatal race: the
  phone's first `State` push arrives before AppMessage is writable, and the
  following `command refresh` recovers. `PHONESIM ... QemuInboundPacket.footer`
  warnings are emulator noise, not app errors.

## Generated files

`src/pkjs/lib/detector.js` is generated from `src/embeddedjs/lib/detector.js`.
Edit the ES-module source, then run `npm run generate:phone-detector`.
The generated file must keep its `GENERATED` header.

## Releases

Update the version in `package.json` and `package-lock.json` (both the root and
`packages[""]` entries), add the matching section to `CHANGELOG.md`, then tag
`v<version>`. Build metadata takes `versionLabel` from `package.json`.
