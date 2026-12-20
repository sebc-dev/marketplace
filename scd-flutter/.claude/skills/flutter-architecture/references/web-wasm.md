# Shipping `--wasm` in production

Carries the decision to ship a Flutter web app built with `--wasm`, and how to operate it:
eligibility, version floor, kill switch, headers, build flags, symbolication, measurements.
It does not carry the web basics — renderers overview, URL strategy, SEO, PWA, caching —
which stay in the platform-targets reference.

Facts dated 2026-12-19/20 against Flutter 3.50.3 (and `master` HEAD eff9112fed) / Dart
3.14.x — re-check at each stable: the default below is already different on `master`.

- [Who actually gets Wasm](#who-actually-gets-wasm)
- [The Flutter team's position](#the-flutter-teams-position)
- [Version floor and multi-threading](#version-floor-and-multi-threading)
- [Kill switch and blank page](#kill-switch-and-blank-page)
- [Headers](#headers)
- [Build flags](#build-flags)
- [Symbolication](#symbolication)
- [Measurements, and how to read them](#measurements-and-how-to-read-them)
- [Disagreements](#disagreements)

## Who actually gets Wasm

A `--wasm` build also emits the dart2js + CanvasKit bundle `[OFFICIAL]`. At runtime the
loader serves the Wasm build only to browsers allowed by `wasmAllowList` — default in 3.50.x
`{blink: true, gecko: false, webkit: false, unknown: false}` — **and** passing its capability
checks: WasmGC, JS String Builtins, `try_table`/`exnref`, **SIMD** (loader at tag 3.50.3).
So every iOS browser, Safari and Firefox get CanvasKit from a `--wasm` build.

- Firefox < 147 is rejected even with `gecko: true` (PR 193180, no reason published).
- Safari: JS String Builtins from 26.2; streaming `compileOptions` from 26.6; Dart 3.14 works
  around streaming compilation in Safari ≤ 26.5.
- Enabling Safari and Firefox by default exists on `master` only (PR 197741, 2026-12-04); no
  cherry-pick at 3.50.3.

## The Flutter team's position

`[OFFICIAL/MAINTAINER]` JS stays the default because of the package ecosystem; Safari stays
off until its stability matches JS — crashes are not tolerated *"even in the 0.5% case"* —
and on opting in early: *"We would NOT recommend using this in product until we turn it on by
default"* (kevmoo).

## Version floor and multi-threading

- **Floor: 3.50.1.** Multi-threaded FreeType froze or crashed (#193439, #196818 still in
  3.50.0), fixed by #193695 in 3.50.1. The 3.41 skwasm crash (#182367) was fixed in 3.41.4.
- Multi-threading is not a flag: it follows cross-origin isolation (COOP/COEP). Still open
  after 3.50.1: #196484 (a V8 GC every frame) and #199043 (slow `drawVertices`, 2026-12-19).
- Typical fallback: keep `--wasm` and set `forceSingleThreadedSkwasm: true`.

## Kill switch and blank page

- **Kill switch** (code at tag 3.50.3; no doc describes it as a planned fallback): passing
  `renderer: 'canvaskit'` to `_flutter.loader.load({config})` skips the `dart2wasm/skwasm`
  build and serves `main.dart.js` — no recompilation, but a **redeploy** of
  `flutter_bootstrap.js` / `index.html`; it is not a hot setting. There is no "Wasm module +
  CanvasKit" combination. `verboseBuildSelection: true` logs why each build was skipped.
- **Blank page**: if `skwasm.wasm` (or the Wasm binary) fails to load — no
  `application/wasm` type, `gstatic` CDN blocked, dropped connection — `initializeEngine()` /
  `load()` never settles (async IIFE without `catch` in `instantiate_wasm.js`, identical at
  3.50.3 and on `master`). #195983 was closed as a duplicate of **#102265** (open since 2022,
  P2, no PR). **No official fix**: a guard timeout with a fallback in `flutter_bootstrap.js`
  (or an `unhandledrejection` / `window.onerror` listener) is an application construction.
  That a forced reload into `canvaskit` after the timeout works cleanly is **not established**.

## Headers

- `COOP: same-origin` severs OAuth or payment popups — *"any object opened by your document
  in a new BCG can't access it using window.opener"* `[OFFICIAL, MDN]`.
  `same-origin-allow-popups` keeps popups but does **not** make the page
  `crossOriginIsolated`. On one page the choice is binary: popup OAuth **or** multi-threaded
  skwasm — unless the flow redirects, or single-threading is forced. How Firebase's
  `signInWithPopup` behaves under COOP is not established.
- Safari does not support COEP `credentialless`: use `require-corp` plus CORP/CORS on
  sub-resources.
- Serve `.wasm` as `Content-Type: application/wasm`, pre-compressed.

## Build flags

`[OFFICIAL]`

- Imports of `dart:html`, `dart:js`, `dart:js_util` or `package:js`, even transitive, block
  dart2wasm. `flutter build web` runs a Wasm dry-run automatically; `--no-deprecated-js-interop`
  fails the build early.
- `--source-maps` (`main.dart.wasm.map`): keep the maps off public hosting. `--no-strip-wasm`
  (+≈ 47 % binary) is for staging. Release uses `-O2` (Wasm) / `-O4` (JS).
- `--enable-wasm-deferred-loading` is incompatible with `--web-content-hash`.
- Hot restart for Wasm builds was fixed in 3.50.0 (#187898). `dart.library.isolate` is
  `false` under dart2wasm.

## Symbolication

Sentry does not officially symbolicate Flutter Wasm: sentry-dart #1480 offers a workaround
*"not considered to be stable"*, blocked by symbolicator #1867, where work is active but
*"I can't give a timeline yet"*; `sentry_dart_plugin` 3.8.0 never mentions Wasm. dart-lang
`sdk#60711` (no `flutter symbolize` for Wasm) is open. → **If crash symbolication is
required, `--wasm` does not provide it today.**

## Measurements, and how to read them

- The only published production RUM (issue 189618, one consumer app, Samsung S20 FE): a 3.38
  Wasm build without deferred loading **loses** on cellular (+494 ms Fast4G, +2,500 ms
  Slow4G); even the best Wasm build stays heavier than the production dart2js and wins only
  through `engine_init` (≈ 700–850 ms). One app — cite it as such.
- The Flutter team's bench (frame 34.5 → 17.4 ms) defines "Active Time" as `max(build, raster)`
  for multi-threaded Wasm and `build + raster` for JS → **do not cite the "2×"**.
- "58 % of apps compile to Wasm" is telemetry from the dry-run on JS builds; the Flutter team names
  that limit itself.

## Disagreements

Transmitted, not settled:

- Since when DevTools runs Wasm by default: "since late 2024" (blog, 2026-08-17) vs
  2025-12-01 (`flutter/devtools` repository).
- Why Safari and Firefox stay excluded: slow `OffscreenCanvas.transferToImageBitmap` (a
  third party) vs stability (the Flutter team).
- The gain: general (the Flutter team) vs dependent on the build/raster load of the app (third parties).
