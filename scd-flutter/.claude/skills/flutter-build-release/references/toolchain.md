# Toolchain — the Android and iOS build chain of an app

What the Flutter tool demands of an app's Android and iOS build: tool minimums, Gradle and
Kotlin migrations, split-per-ABI version codes, flavors, release-mode launch checks, SwiftPM
and CocoaPods, Xcode floors. It does not carry signing, the UIScene migration or desktop
targets — the skill body routes to those.

Facts at the 3.50.3 tag, read 2026-12-19/20 (Dart 3.14.3 embedded) — re-check at each stable.

- [Android tool minimums](#android-tool-minimums)
- [`gradle.properties` flags](#gradleproperties-flags)
- [Built-in Kotlin and the new AGP DSL](#built-in-kotlin-and-the-new-agp-dsl)
- [Split-per-ABI version codes](#split-per-abi-version-codes)
- [Flavors](#flavors)
- [Release-mode launch checks](#release-mode-launch-checks)
- [Google Play deadlines and deferred components](#google-play-deadlines-and-deferred-components)
- [Supported platforms](#supported-platforms)
- [iOS — SwiftPM and CocoaPods](#ios--swiftpm-and-cocoapods)
- [Xcode](#xcode)

## Android tool minimums

Read from the tool's source at the 3.50.3 tag `[OFFICIAL]`:

| Tool | Error below | Warning below | Template |
|---|---|---|---|
| AGP | **9.1.1** | 9.3.1 | 9.3.1 — AGP **10 is refused** |
| Gradle | **9.3.1** | 9.5.0 | 9.5.0 |
| KGP (when applied) | 2.4.10 | 2.4.20 | 2.4.20 |
| Java | 17 | 17 | — |

Defaults: `minSdk` 24 (error below 23), `compileSdk` / `targetSdk` 36, NDK 28.2.13676358.
`compileSdk` 36 does not mean Flutter targets API 37: the minimum-versions guide says AGP 9.1.1
*prepares* for Android 17, the default stays 36.

Compatibility pairs `[OFFICIAL]`: AGP 9.3.1 needs Gradle ≥ 9.5.0; AGP 9.1.1 works with Gradle ≥
9.3.1; Gradle 9 needs Java 17+ — if Flutter picks an older JDK, `flutter config
--jdk-dir=<JDK_DIR>`. AGP goes in the `plugins {}` block of `android/settings.gradle.kts`,
Gradle in `distributionUrl` of `android/gradle/wrapper/gradle-wrapper.properties`.

## `gradle.properties` flags

`flutter create` writes `android.builtInKotlin=false` and `android.newDsl=false`. When either
is missing, the tool adds it **only** through `flutter run` / `flutter build` (IDE runs
included) — never through `./gradlew`, opening `android/` as an Android Studio project, `flutter
build aar`, or an add-to-app host build `[OFFICIAL]`. Set them by hand in those cases (for
add-to-app, in the host's `gradle.properties`). Symptom: a `./gradlew` build fails in CI while
`flutter build` passes on a laptop.

## Built-in Kotlin and the new AGP DSL

- Migrate to built-in Kotlin **only if KGP is applied** — a project that does not apply KGP
  stays as it is `[OFFICIAL]`.
- `android.builtInKotlin=true` needs Flutter 3.47+ **and** every plugin migrated. Applying KGP
  is deprecated on AGP 9 and its support is scheduled for removal (#184837).
- The gestures: remove the `kotlin-android` plugin and the `kotlinOptions` block, add a
  `kotlin { compilerOptions { … } }` block.
- `android.newDsl=true` only once the app and its plugins use `androidComponents.onVariants`
  instead of the legacy variant APIs **and** run with `builtInKotlin=true` — `kotlin-android`
  rejects the new DSL, so keep both at `false` while any plugin applies it.
- In 3.50 the Flutter Gradle Plugin itself moved to AGP's Variant API
  (`androidComponents.onVariants`).

## Split-per-ABI version codes

The monotonic-build-number rule is in the skill body; this is its 3.50 mechanics `[OFFICIAL]`.

- In 3.50, Flutter writes the per-ABI offset (`abiOffset * 1000 + versionCode`) straight into
  `output.versionCode`. A custom script that reads or multiplies that value **silently inflates
  the codes** (and can overflow 32 bits); Play accepts higher numbers and refuses to go back
  down, so the mistake cannot be rolled back. Compute from `flutter.versionCode` instead.
- Since 3.50.1, `--split-per-abi` needs a positive base `versionCode`: the fix is
  `versionCode = flutter.versionCode` in `defaultConfig`.
- Verify the produced artefact: `apkanalyzer manifest version-code
  build/app/outputs/flutter-apk/app-arm64-v8a-release.apk`.
- `-P force-version-code-ignoring-abi=true` is for distribution outside Google Play only.

## Flavors

- An `app_name` set by `resValue()` in a flavor **fails the build under AGP 9+** (*"Product
  Flavor … contains custom resource values, but the feature is disabled"*) → one `strings.xml`
  per flavor `[OFFICIAL]`.
- Prefer `abiFilters` in `defaultConfig` rather than in product flavors.
- Adaptive icons: override the adaptive-icon XML (or its foreground/background) per flavor —
  replacing the PNGs alone leaves the default icon on Android 8.0+.
- Windows and Linux have native flavors since 3.47: `--flavor` works without CMake changes;
  `FLUTTER_APP_FLAVOR` is visible only after `add_subdirectory(${FLUTTER_MANAGED_DIR})`.
- No manual multidex configuration any more (min API 24); read `key.properties` with
  `getProperty(...)`, not `as String` casts.

## Release-mode launch checks

Two Android changes in 3.50 that only bite in release `[OFFICIAL]`:

- **`Intent` sender verification.** `FlutterActivity` / `FlutterFragmentActivity` ignore the
  initial-route, Dart-entrypoint and cached-engine extras from an unverified sender, falling
  back to manifest metadata, then `"/"` / `main`. Deep links must match an `<intent-filter>`.
  Debug and profile skip the check → symptom: a deep link that works in debug lands on the home
  screen in release.
- **Engine flags.** Flags passed through `Intent` extras (`--dart-flags`, `--route`,
  `--trace-startup`…) are ignored in release; `flutter run --release --use-application-binary`
  with engine flags is a fatal error. Benchmark in profile mode, or declare flags in the
  manifest or native host code.

## Google Play deadlines and deferred components

- **16 KB pages.** On Google Play, apps targeting API 35+ must support 16 KB memory pages on
  64-bit devices: *"Starting February 1, 2027, if your app updates don't support 16 KB memory
  page sizes, you won't be able to release these updates."* `[OFFICIAL]` (page updated
  2026-12-09). Native libraries shipped by database packages are the known risk —
  `flutter-data`.
- **Deferred components.** The move from `play:core` to Play Feature Delivery 2.1.0
  (`feature-delivery`, `feature-delivery-ktx`) is in **no** stable at 3.50.3 (*"Landed in
  version: TBD"*, *"In stable release: Not yet"*). Switching before the stable that ships it
  is the embedding crash of #195160.

## Supported platforms

At 2026-12-19 (`reference/supported-platforms`) `[OFFICIAL]`: Android 24 to 37, **iOS 15 to
27**, macOS 12 to 27 (Tahoe 26 is the last release for Intel Macs), Windows 10 and 11.

## iOS — SwiftPM and CocoaPods

- SwiftPM is on by default since 3.44, with a CocoaPods fallback for dependencies that lack
  it. Turning it off is discouraged: *"disabling SwiftPM won't be allowed in the future"*
  `[OFFICIAL]`.
- Remove CocoaPods (four steps: `pod deintegrate`, the files, the `#include` lines of the
  xcconfigs, clean and build) **only** once every dependency supports SwiftPM.
- A plugin must support SwiftPM **and** CocoaPods *"until further notice"*.
- The CocoaPods trunk has been read-only since **2026-12-02**: *"no new versions or pods will
  be added to trunk"*, and *"This will keep all existing builds working"* `[MAINTAINER]`. So
  `pod install` of already-published versions keeps working; moving to SwiftPM is hygiene and
  update tracking, not an outage. Not established: how long the CDN lives, and the announced
  archival of the Specs repo was not done at 2026-12-20.
- **Disagreement, not settled**: `platform-integration/ios/setup.md` and `macos/setup.md` say
  *"install the latest version of CocoaPods"*, while the SwiftPM pages put CocoaPods *"in
  maintenance mode"*.

## Xcode

The tool requires Xcode 15 and recommends 16 — a constant of `xcode.dart`, published on no doc
page. That is not enough to ship: the App Store has required **Xcode 26+** since 2026-04-28,
and apps uploaded since 2026-09-09 must target iOS 13+ (Apple *Upcoming Requirements*)
`[OFFICIAL]`.
