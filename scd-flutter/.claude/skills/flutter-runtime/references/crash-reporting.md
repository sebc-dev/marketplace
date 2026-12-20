# Crash reporting — what the SDKs send, consent, declarations

Carries what Sentry and Firebase Crashlytics send by default, how to restrain it, consent and
withdrawal per SDK, and the Apple and Play store declarations. Does not carry symbol upload
(`flutter-build-release`) or Wasm symbolication (`flutter-architecture`); the error hooks
themselves are in the skill body.

Facts dated 2026-12-19/20 against `sentry_flutter` 10.9.0, `firebase_crashlytics` 6.2.0 /
`firebase_core` 5.3.0 — re-check at each SDK release.

- [Sentry 10 — what changed](#sentry-10--what-changed)
- [Sentry — PII defaults](#sentry--pii-defaults)
- [Sentry — Session Replay masking](#sentry--session-replay-masking)
- [Crashlytics 6](#crashlytics-6)
- [Consent and withdrawal](#consent-and-withdrawal)
- [Store declarations](#store-declarations)
- [Hosting](#hosting)
- [The Flutter recipe](#the-flutter-recipe)

## Sentry 10 — what changed

`sentry_flutter` 10.0.0 (2026-10-09) `[MAINTAINER]`:

- Requires Dart 3.12 / Flutter 3.44, iOS 15, macOS 12; **CocoaPods removed** — Swift Package
  Manager on Apple platforms. Android `minSdk` 26 from 10.0.0 to 10.3.x, 24 since 10.4.0.
- A `beforeSend` (or an event processor, `beforeBreadcrumb`, `beforeSendLog`…) that **throws
  drops the event** — handle failures inside a scrubber and return the item or `null`
  explicitly. `beforeSendSpan` is the exception: it logs and keeps the span.
- `sampleRate` runs **after** `beforeSend`, so `beforeSend` also runs for events later sampled
  out — keep it cheap and side-effect free.
- Traces stream by default: `Sentry.startTransaction` / `startChild` are no-ops unless
  `traceLifecycle = SentryTraceLifecycle.static`.
- `enableLogs` / `enableMetrics` removed; `LoggingIntegration` forwards logs by default at
  `Level.INFO` — `minSentryLogLevel: Level.OFF` to opt out.
- `copyWith` removed: mutate the event inside `beforeSend`.
- Native failed-request capture is opt-in on iOS/macOS.
- Desktop: Breakpad by default on Windows and Linux, the report sent at the next start;
  `SENTRY_NATIVE_BACKEND=crashpad` at build time keeps Crashpad.
- 10.8.0 brings back experimental continuous profiling on iOS/macOS — the October migration
  guide still says there is none; the changelog is more recent.
- 10.9.0 (2026-12-18) is known from the pub.dev archive only (no tag or GitHub release on
  2026-12-19) — a republication or retraction remains possible.

## Sentry — PII defaults

- `sendDefaultPii` defaults to **`false`** `[MAINTAINER]`. At `true` it opens HTTP headers, IP
  address, the logged-in user and UI text. It also applies on the web (mapped to JS v11's
  `dataCollection`).
- **The official manual-setup snippet sets `options.sendDefaultPii = true` and enables Session
  Replay** (`sessionSampleRate = 0.1`, `onErrorSampleRate = 1.0`) — never paste it as is. What
  the wizard (`sentry wizard flutter`) writes was not checked.
- Default server-side scrubbing covers only secret-like keys (`password`, `secret`, `token`,
  `bearer`, …) and cards — not `email`, `name` or `phone`. Geolocation is still derived from the
  IP even when IP storage is off.
- The full URL and query string of HTTP requests are *"always sent"*. The 10.8.0
  "sanitization" only masks `user:pass@` and splits query and fragment into breadcrumb/span
  attributes **without removing them** → purge them in `beforeBreadcrumb` and `beforeSendSpan`
  when a URL can carry personal data (read in the Dart HTTP client; `sentry_dio` and other
  integrations not checked).
- Supabase queries are emitted parameterised *"regardless of sendDefaultPii"*.

## Sentry — Session Replay masking

- Defaults: `maskAllText` and `maskAllImages` `true` (`Text`, `EditableText`, `RichText`,
  `Image`); `maskAssetImages` `false` — root-bundle asset images are **not** masked.
- `SensitiveContent` widgets marked `sensitive` / `autoSensitive` are masked even with the two
  defaults off; `notSensitive` does not unmask.
- **Not masked**: widgets from third-party packages and anything drawn with `CustomPaint`
  (maps, charts) → `options.privacy.mask<T>()` or `SentryMask`.
- *"Session Replay masking is best effort"* — *"If a supported component isn't masked, don't
  deploy Session Replay to production until it's fixed."*
- 10.7.0: `SentryFlutter.replay.pauseTouchTracking()` / `resumeTouchTracking()` for screens
  such as a PIN pad.

## Crashlytics 6

- `firebase_crashlytics` 6.0.0 / `firebase_core` 5.0.0 (2026-10-15): platform breaks only —
  Firebase Apple SDK 13 (iOS 15, macOS 11, Xcode ≥ 26.2, no CocoaPods distribution), BoM 35 /
  Crashlytics Android 21.0.0 (`minSdk` 24); no Dart API removed or renamed.
- The Dart 3.12 / Flutter 3.44 floor arrives in **minor** releases (6.1.0 / 5.2.0) and is not
  written in the changelog — read the registry's `environment`.
- No on-device redaction hook is documented (negative finding on one page). Documented: no
  PII in custom logs; breadcrumbs are fed by Google Analytics custom events and their
  parameters.

## Consent and withdrawal

> The legal status of crash reporting is the skill body's `[NOT ESTABLISHED]` box. **Disabling
> collection at start-up and enabling it only after consent, or after a documented exemption
> analysis, is the most defensible position — not a settled obligation.** Closest textual
> support: CNIL mobile-apps recommendation § 6.3 (p. 55-56), *"toute opération de lecture et/ou
> écriture […] qui nécessite un consentement qui serait effectuée au premier lancement de
> l'application est à proscrire"*. EDPB Guidelines 2/2023 v2.0: Art. 5(3) ePrivacy applies to
> an SDK that calls an API. CNIL (p. 21): the SDK provider is a controller when it reads a
> technical identifier for its own diagnostic/telemetry purposes. The German DSK and UK ICO
> "strictly necessary" exemptions are context only (reported second-hand), never a basis for a
> French app.

**Crashlytics** `[MAINTAINER]`:

1. Off by default: `firebase_crashlytics_collection_enabled` `false` (Android manifest) /
   `FirebaseCrashlyticsCollectionEnabled` `false` (Info.plist).
2. After consent: `setCrashlyticsCollectionEnabled(true)`. The value **persists** across
   launches and overrides manifest and plist (manifest read fixed in 4.1.0, flutterfire #13217)
   — so the manifest key only protects an install that never called the setter.
3. Crashes not collected are kept on the device and **sent if collection is enabled later**.
4. On refusal: `setCrashlyticsCollectionEnabled(false)` **then** `deleteUnsentReports()` — it is a
   no-op while automatic collection is on (and `checkForUnsentReports()` then always returns
   `false`).

**Sentry**:

- Defer `SentryFlutter.init` until consent — crashes before it are not captured.
- Or a `beforeSend` returning `null` without consent (a contributor's recommendation in an
  issue, not a doc page).
- `Sentry.close()` on withdrawal; it also closes the native SDK.
- There is **no `enabled` option** in `SentryOptions` / `SentryFlutterOptions` 10.9.0.

> **[NOT DOCUMENTED] — do not assert either way.** Sentry keeps an offline disk cache
> (`maxCacheItems`, 30 by default, Android/iOS/macOS); nothing says whether it is sent, kept or
> purged after `close()` or at the next `init`. Whether a Dart `beforeSend` sees native crashes
> captured by `sentry-cocoa` / `sentry-android` is not established either.

## Store declarations

- Apple: "Crash Data"; Play Data safety: "Crash logs" (App info and performance). Data
  transmitted by an SDK is declared even when it goes to a third party's server.
- A transfer to a *service provider* (*"an entity that processes user data on behalf of the
  developer"*) is not *sharing* on Play — the contract makes the vendor one (Firebase *data
  processor*; Sentry DPA). Pseudonymous data must be disclosed. A 90-day retention is not
  "ephemeral" → declare as collected (a reading, not a text).
- Firebase assigns **no** Data safety category (*"you are solely responsible"*); Android's
  data-type guide names the *Firebase installation ID* under "Device or other IDs". For the
  Crashlytics installation UUID and Firebase Sessions data, the category is the developer's
  reading.
- Apple privacy manifest: `FirebaseCrashlytics`, `FirebaseCore`, `FirebaseInstallations` and
  `Flutter` are on Apple's list of SDKs requiring a manifest and signature (86 entries); Sentry
  is not. The real `sentry-cocoa` 9.37.1 manifest declares CrashData, PerformanceData and
  OtherDiagnosticData, not linked, no tracking, purpose AppFunctionality. **Disagreement**:
  Sentry's FAQ (2025-09-03) also gives Analytics. Sentry through SwiftPM: the skill body's
  `[NOT DOCUMENTED]` box (sentry-cocoa #10035, fixed in 9.36.1, only covers the source build).

## Hosting

- Sentry's EU region (Frankfurt) is irreversible — *"can't be changed"*, a new organisation is
  needed; accounts, organisation settings, DSN keys and Cron check-ins stay in the US.
- Firebase is a *data processor*; Crashlytics retention 90 days; Google adheres to the DPF.

## The Flutter recipe

`cookbook/maintenance/error-reporting` (rewritten 2026-11-10) `[OFFICIAL]`: DSN through
`String.fromEnvironment('SENTRY_DSN')`; without a DSN the SDK stays disabled.
`docs.flutter.dev/reference/crash-reporting` is about crashes of the `flutter` tool, not of an
app.
