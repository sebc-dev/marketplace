# Start-up cost — measuring cold start and the first frame

Carries how to measure and diagnose a slow cold start or a late first frame on Android and
Apple platforms, and what the published evidence does and does not establish. Does not carry
app size (`--analyze-size`) or deferred components — both belong to `flutter-build-release`.

Facts dated 2026-12-20 against Flutter 3.50.3; issue states as of that date — re-check at each
stable.

- [What Flutter documents](#what-flutter-documents)
- [`--trace-startup`](#--trace-startup)
- [System metrics: what they include](#system-metrics-what-they-include)
- [Which backend is running](#which-backend-is-running)
- [What the issues establish](#what-the-issues-establish)
- [Recipe](#recipe)
- [Levers and non-levers](#levers-and-non-levers)

## What Flutter documents

- **The loading sequence**, five conceptual steps shared by full apps and add-to-app:
  resources, engine library, Dart VM + snapshot, isolate + `main()`/`runApp()`, surface
  `[OFFICIAL]`. The current page gives **no
  figure** for any step — per-phase numbers circulating online are an undated third-party copy
  of figures the publisher removed, older than Impeller: do not quote them.
- **The first-frame metric**: the time at which `WidgetsBinding.instance.firstFrameRasterized`
  is true; Flutter's own dashboard tracks `timeToFirstFrameRasterizedMicros` `[OFFICIAL]`.
- `--trace-startup` is **no longer documented as a measurement tool** anywhere on the site; it
  survives only as an example engine flag on a breaking-change page.

## `--trace-startup`

`flutter run --trace-startup` (profile; debug too). Since 3.50 it is **ignored in Android
release builds** when passed through the `Intent`.

It writes `start_up_info.json` and `start_up_timeline.json` (the raw timeline) to the build
directory (`build/` by default) unless the tool's test-outputs environment variable is set
(read in `flutter_tools` `tracing.dart` / `run_cold.dart` at the 3.50.3 tag). Keys of
`start_up_info.json`, exactly:

| Key | Meaning |
|---|---|
| `engineEnterTimestampMicros` | Timestamp of the `FlutterEngineMainEnter` event — the origin |
| `timeToFrameworkInitMicros` | Origin → *Framework initialization* |
| `timeToFirstFrameMicros` | Origin → first frame **built** (kept for old benchmarks) |
| `timeToFirstFrameRasterizedMicros` | Origin → first frame **rasterised** |
| `timeAfterFrameworkInitMicros` | Framework init → first frame built |

Every duration counts from `FlutterEngineMainEnter`, so everything before it — process start,
`Application.onCreate`, dyld, native plugins — is excluded (a reading of the code, not a
documented statement). If the event is missing the tool stops with *"Engine start event is
missing in the timeline. Cannot compute startup time."*

## System metrics: what they include

**Android `Displayed` (TTID)** — `am start -W`, or `adb logcat | grep Displayed`. With
`FlutterActivity` in `RenderMode.surface` (the default for an opaque app), the embedding holds
the first Android draw until the Flutter UI is displayed, so TTID **includes** Flutter's first
frame. Not with a `FlutterFragment` by default (`shouldDelayFirstAndroidViewDraw = false`). On
API 29+ `FlutterActivity` calls `reportFullyDrawn()` at that same first frame, so a default TTFD
does **not** measure a loaded screen — unless the app overrides `onFlutterUiDisplayed` or calls
`reportFullyDrawn()` later. (Embedding source read at the 3.50.3 tag.)

Android vitals treats as excessive a cold start ≥ 5 s, warm ≥ 2 s, hot ≥ 1.5 s, measured on TTID
`[OFFICIAL]`. Macrobenchmark `StartupTimingMetric` (COLD) and Perfetto measure the whole process
— they cover what `--trace-startup` excludes.

**Apple** `[OFFICIAL]`:

- `XCTApplicationLaunchMetric()` — time to the first frame **and** to the end of any extended
  launch tasks (`extendLaunchMeasurement`); `init(waitUntilResponsive:)` (iOS 14+) extends it
  until the main thread responds.
- MetricKit `MXAppLaunchMetric` — `histogrammedTimeToFirstDraw`,
  `histogrammedOptimizedTimeToFirstDraw` (prewarmed launches, iOS 15.2+),
  `histogrammedExtendedLaunch` (iOS 16+).
- Xcode Organizer and MetricKit use the time to first frame; drawing the launch screen does not
  stop the counter. Instruments: the *App Launch* template.

> **[NOT DOCUMENTED] — do not assert either way.** No source says whether that "first frame" is
> a first draw of the iOS embedding or Flutter's first rasterised frame.

## Which backend is running

Grep Logcat for the **message**, not the prefix — the prefix carries a source line number that
changes between versions. At 3.50.3:

- `Using the Impeller rendering backend (Vulkan).`
- `Using the Impeller rendering backend (Vulkan with Validation Layers).`
- `Using the Impeller rendering backend (OpenGLES).`
- INFO: `Known bad Vulkan driver encountered, falling back to OpenGLES.`

Skia emits **no** equivalent line: no line at all means Skia. In 3.50.3 a known-bad driver is
rejected before the Vulkan context exists, so the double Vulkan → OpenGLES line reported in
#193502 (3.44.9) no longer appears. The 3.52 beta adds fallback reasons (#194764).

## What the issues establish

User measurements, n ≈ 3, heterogeneous protocols, Flutter 3.32-3.47, **none on 3.50.3** — a
direction, not a law.

- **On entry-level Android, backend initialisation dominates**; a Pixel 6 shows no gap
  (#175577, open, P2).
- **Measured case** (3.47.2, Galaxy Tab A7 Lite, `am start -W`): Impeller GLES compiles its
  shaders before the first frame **when the app's data directory is empty** — 3 241-3 654 ms
  against 676-908 ms with Skia; with data present, roughly equal. Measure cold **both after
  wiping app data and without**, or the first-launch-after-install cost stays invisible.
- **Disagreement, not settled.** Reporters (#175577, #193502) see raster or pipeline
  initialisation dominate, the first frame rasterised seconds after it is built. The maintainer
  (chinmaygarde, #175577) attributes the cost "likely" to pipeline initialisation but notes that
  internally it usually completes **before** the VM is set up. Carry both positions.
- #193502 (Adreno ≤ 650) is closed by #193875, present in 3.50.3 — the fix targets the Vulkan
  probe, not the ≈ 91 ms of GLES pipeline pre-build.
- The +17 % of #192364 is declared stale by its own author ("what survives is the raster
  tail").
- Parallel GLES shader compilation (#194022, gated by #194830; motivated by a Windows start-up
  issue, #191860, still open) is in the 3.51 and 3.52 betas and in **no** stable — re-measure at
  the next stable. The P1 Android regression it caused (#194824) is closed.
- #194481: one commit made "home loaded" 33 ms slower and the first frame 48-63 ms faster —
  **the direction of a start-up regression depends on the metric: name it.**

## Recipe

The plugin's recipe, not a publisher's protocol:

1. Profile or release build, physical device, forced cold start, N ≥ 10 runs; report median and
   spread.
2. Three layers: system (TTID / Macrobenchmark / XCTest), `--trace-startup` (engine-relative),
   field (vitals, MetricKit).
3. Read the built → rasterised slice (`timeToFirstFrameMicros` vs
   `timeToFirstFrameRasterizedMicros`) **before** optimising `main()`.

## Levers and non-levers

- `deferFirstFrame()` / `allowFirstFrame()` delay the first frame on purpose; they do not make
  start-up faster `[OFFICIAL]`.
- Pre-warming a `FlutterEngine` only helps add-to-app; it does nothing for the cold start of a
  full Flutter app.
- **Baseline Profiles**: no Flutter page mentions them; #143129 (P3) is still open at the
  proposal stage; any gain on Dart AOT code is undemonstrated — write no expected gain.
- Deferred components target download size, not start-up — see `flutter-build-release`.
