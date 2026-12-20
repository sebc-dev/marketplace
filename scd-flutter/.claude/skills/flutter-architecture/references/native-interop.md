# Native interop — choosing Pigeon, FFIgen, JNIgen or a platform channel

Carries the choice of an interop mechanism, its status, its configuration and its traps. It
does not carry federated-plugin structure, the `package_ffi` template or FFI's absence on
web — those stay in the platform-targets reference.

Facts dated 2026-12-20 against Flutter 3.50.3 / Dart 3.14.x: `pigeon` 31.1.0, `jnigen` 1.1.1,
`ffigen` 23.0.0, `hooks` 2.2.0, `swiftgen` 0.2.0 — re-check at each stable; Pigeon
alone shipped five majors in about six months.

- [Choosing the mechanism](#choosing-the-mechanism)
- [Status — two official texts disagree](#status--two-official-texts-disagree)
- [JNIgen and FFIgen traps](#jnigen-and-ffigen-traps)
- [Configuring JNIgen and FFIgen](#configuring-jnigen-and-ffigen)
- [Enabling Pigeon native interop](#enabling-pigeon-native-interop)
- [Pigeon breaking changes](#pigeon-breaking-changes)
- [Rejecting stale examples](#rejecting-stale-examples)
- [Performance](#performance)

## Choosing the mechanism

- **Pigeon with platform channels** `[OFFICIAL]` is the only mode covering Android, iOS,
  macOS, Windows **and** Linux with zero external toolchain — the docs' option when Windows or
  Linux must be reached.
- **Pigeon with native interop** (direct FFI/JNI) covers Android, iOS and macOS only, and is
  *"in preview and isn't stable for production use"*; Flutter ≥ 3.50.0 is *"strongly
  recommended"*. The docs offer it for synchronous native calls, high-frequency streaming or
  calls from background isolates. The Flutter team's own words: *"Before we recommend Pigeon with
  native interop as the default way to build plugins, we want to hear how it works for
  you"* → not a default for production code.
- A decision tree reading *"This is the default, recommended path"* for Pigeon was published
  on 2026-11-03 and removed on 2026-11-06 (`ab15d37f`) — do not cite it.
- **FFIgen** (C, Objective-C) and **JNIgen** (Java, Kotlin) generate low-level bindings with
  direct memory access; memory management and threading become the caller's job.
- **Swift directly**: `swiftgen` 0.2.0 is *"experimental"* (labs.dart.dev) → do not generate
  it for production; FFIgen reaches Swift only through `@objc` classes, and the docs send
  production Swift plugins to Pigeon.
- JNIgen for Flutter macOS: "Not Yet" in its README table — single maintainer source.

## Status — two official texts disagree

- dart.dev `interop/java-interop.md` (site-www 341f58a, 2026-12-17): *"This interop feature
  is experimental"*.
- Dart 3.14 announcement and the Flutter blog of 2026-11-12: *"FFIgen for Objective-C and
  JNIgen are stable!"*; FFIgen for C has been stable *"for years"*.
- Build hooks: no status is sourced — neither post mentions them.

Both are official; state both. "Stable for Flutter Android only" is a hypothesis, not a fact.

## JNIgen and FFIgen traps

`[OFFICIAL]` unless marked.

- **JNIgen calls are synchronous on the calling thread.** Platform-thread APIs need
  `runOnPlatformThread` (`dart:ui`); Dart callbacks from Java run on their creating isolate,
  so a blocked Java thread waiting on a blocked Dart thread deadlocks.
- **Hard limit of 50,000 active JNI global references.** Call `.release()` or use `.using()`
  blocks; break Dart↔Java cycles with `WeakReference`.
- **`is`/`as` do not check the Java or Objective-C runtime type** — use `x.isA(Foo.type)` /
  `x.as(Foo.type)` (JNIgen) and `.isA()` / `.as()` (Objective-C). Debug double releases with
  `Jni.captureStackTraceOnRelease = true`.
- **Objective-C:** wrap objects captured by Dart closures in `WeakReference` to avoid leaks;
  UI calls run on the main platform thread.
- **FFIgen reads C, not C++** — write a C façade. Disagreement: the docs and README say C
  only, while the 23.0.0 changelog now generates declarations inside C++ `extern "C"` blocks.
- **A blocking FFI call on the UI thread freezes the app** — move it into `Isolate.run`.
- Objective-C `listener`/`blocking` blocks are safe from any thread only when they return
  `void`; `dart compile exe` fails when a dependency has build hooks → `dart build cli`.
  Both rest on the research report only — the official pages were not read by the collection.

## Configuring JNIgen and FFIgen

YAML configuration is deprecated (`ffigen` 23.0.0, `jnigen` 1.0.1) — write the Dart script.
Migration skills `ffigen-migrate-yaml-to-dart` and `jnigen-migrate-yaml-to-dart` live in
`dart-lang/native`. Disagreement: `bind-native-code.md` and the `package_ffi` template of
3.50.3 still ship `ffigen.yaml` (`ffigen: ^20.1.1`).

JNIgen `[MAINTAINER]` — *"typically placed under `tool/jnigen.dart`"*, run with `dart run
tool/jnigen.dart`, and re-run whenever the config or the Java sources change:

```dart
final generator = JniGenerator(
  output: Output(dart: DartOutput(
    path: packageRoot.resolve('lib/src/generated_bindings.dart'),
    structure: OutputStructure.singleFile,
  )),
  input: Input(
    classes: ['com.example.MyClass'],
    sourcePath: [packageRoot.resolve('android/app/src/main/java')],
  ),
  // In a Flutter Android app: androidSdk: AndroidSdk(addGradleDeps: true, androidExample: packageRoot),
);
await generator.generate();
```

Needs a JDK 17–21, and CMake plus a C toolchain to build `package:jni`.

FFIgen `[MAINTAINER]` — `tool/ffigen.dart` with `FfiGenerator`, `Input(entryPoints: [...])`
and `Output(dart: DartOutput(path: ...))`. *"By default, all top level APIs are excluded"*:
without a `Visitor` setting `node.isIncluded = true`, the bindings are **empty**. Objective-C
mode: `objectiveC: const ObjectiveC()`.

## Enabling Pigeon native interop

From `native_interop_guide.md` at tag `pigeon-v31.1.0` `[MAINTAINER]`:

- Toolchain: JDK 17–21 (`flutter config --jdk-dir` or `JAVA_HOME`), an Android SDK
  (`local.properties` or `ANDROID_HOME`), `jnigen` ≥ 1.0.0 and `jni` ≥ 1.1.1 (R8 keep rules);
  Apple: LLVM 9+ / Xcode Command Line Tools.
- Dependencies: `flutter pub add dev:pigeon` · `flutter pub add ffi objective_c meta` ·
  `flutter pub add dev:ffigen dev:swift2objc dev:swiftgen dev:path dev:pub_semver` ·
  `flutter pub add 'jni:^1.1.1' meta` · `flutter pub add 'dev:jnigen:^1.0.0'`.
- Options:

```dart
@ConfigurePigeon(PigeonOptions(
  appDirectory: './',
  dartOptions: DartOptions(),
  kotlinOptions: KotlinOptions(useJni: true,
      jniClassPaths: <String>['build/app/tmp/kotlin-classes/release']),
  swiftOptions: SwiftOptions(useFfi: true, ffiModuleName: 'Runner'),
))
```

- **Compile Kotlin first** (`cd android && ./gradlew compileReleaseKotlin`): JNIgen reads
  bytecode and fails on a schema newer than the compiled classes.
- `@TaskQueue` is a **generation error** — use `@async` with Swift `async` / Kotlin
  `suspend`. `@ProxyApi` is unsupported: keep it in a separate Pigeon file without
  `useFfi`/`useJni`. Swift FFI needs `SwiftOptions.includeErrorClass: true`, with a distinct
  `errorClassName` per file.
- Temporary `.o` files from `ffigen`/`swiftgen` are never committed.
- iOS detaches only an instance published with `registrar.publish(instance)`. **macOS has no
  detach callback** → a plugin holding per-engine state on macOS stays on platform channels.
- With `dartPluginClass`, initialise the API with `late final`; an eager
  `createWithNativeInteropApi()` crashes Android at startup (`F DartJNI : JNI is not
  initialized`).
- `createWithNativeInteropApi()` binds to the most recently registered instance under a given
  `name` (#195877) — do not register several engines under one name.
- Android release: Pigeon ≥ 29.0.7 adds `@Keep`; **test a minified release build**.

## Pigeon breaking changes

`[MAINTAINER]` changelog: 27.0.0 (`toString` overrides, Flutter 3.38 minimum) · 28.0.0
(`suspend`/`async` by default) · 29.0.0 (experimental FFI/JNI) · 30.0.0 (multi-engine
registration, Swift FFI `@HostApi` implementations must be classes) · 31.0.0
(`@EventChannelApi` removed → `Stream<T>` on `@HostApi`) · 31.1.0 (streams under native
interop).

## Rejecting stale examples

An example is stale and must not be copied when it shows: `Config(...)` or
`generateJniBindings` (JNIgen < 1.0.0), `jnigen.yaml` or `ffigen.yaml`, `@EventChannelApi`,
Pigeon < 30 with `useJni`, or an FFIgen config older than 22.0.0 (`Headers`,
`Output.dartFile`, `rename`/`include` callbacks).

## Performance

PR flutter/packages #13265 `[MAINTAINER]`, Android emulator and macOS only: native interop
36 to 3,355× faster than channels on empty or scalar calls, 1.3 to 2.9× on complex objects,
one case slower on Android. The gains assume `pigeon` ≥ 29.2.0. **Order of magnitude only.**
JNI bindings add under a megabyte to an APK (third-party, emulator).

> **[NOT DOCUMENTED]** No published latency measurement covers iOS or a physical Android
> device. The official harness (`dart run tool/benchmark.dart --platform
> <android|ios|macos>`) accepts both: measure in release on the target device before
> migrating for performance.
