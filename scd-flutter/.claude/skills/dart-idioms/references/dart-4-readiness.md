# Preparing a package for Dart 4

What Dart 4 removes at the **language and library** level, how to detect each removal on
Dart 3.14, and how to fix it. It does not carry the `dart pub global` exit or the SDK
constraint policy of a release pipeline (`flutter-build-release`).

Living guide read 2026-12-17 (site-www `341f58a`); Dart 4 is *"tentatively scheduled for
release in Q2'2027"*. Point to the guide (`https://dart.dev/dart-4`) rather than freezing the
list — it changes as deprecations land. **[OFFICIAL]** unless marked otherwise.

## Two kinds of change

- **Unversioned** — applies as soon as you run the SDK, whatever `environment.sdk` says.
- **Language-versioned** — applies only once the package's language version (the
  `environment.sdk` lower bound) reaches that version.

## Pre-3.0 language versions — unversioned

Dart 4 removes language versions below 3.0 from pub, the analyzer and every compiler. A
lower bound below `3.0.0` no longer resolves — including `^2.19.0` and
`'>=2.19.0 <4.0.0'` — and a `// @dart=2.x` comment fails analysis and compilation.

- Find overrides with `^\s*// *@dart *= *2\.\d+`; find pre-3.0 dependencies with
  `dart pub outdated`.
- Below `3.0.0`: raise to at least `^3.0.0` by hand and follow the Dart 3 migration guide —
  `dart migrate` rejects packages below 3.0.0.
- `^3.x.y` keeps the `<4.0.0` upper bound, and Dart 4 will **not** rewrite it (Dart 3 did).

## Legacy web libraries — unversioned

Removed: `dart:html`, `dart:indexed_db`, `dart:js`, `dart:js_util`, `dart:svg`,
`dart:web_audio`, `dart:web_gl`, `package:js` — and `dart:html_common`, which the page
omits but SDK #64523 and the 3.15.0 CHANGELOG list.

- Check now: `flutter build web --no-deprecated-js-interop` (or
  `dart compile js --no-deprecated-js-interop web/main.dart`).
- Replace the browser libraries with `package:web`, `dart:js` / `dart:js_util` /
  `package:js` with static `dart:js_interop`.
- Conditional imports on `dart.library.html` / `dart.library.js` → `dart.library.js_interop`;
  the legacy conditions evaluate to `false` under Wasm and under the flag.
- Rejection by default in 3.15 is "Unreleased" at 2026-12-19: Flutter stable 3.50.3
  (Dart 3.14.3) still accepts the old interop by default.

## `dart:mirrors` — unversioned

Deprecated since 3.14 (`deprecated_member_use`), a compile error in Dart 4. Locate with
`dart analyze` and `dart pub deps`. Replacements by use: `Isolate.resolvePackageUriSync`
(or `Platform.script`) for URI lookups; `package:analyzer` for static inspection;
`Enum.values` / `Enum.byName` and exhaustive `switch` for dispatch; `build_runner` +
`source_gen` for code generation; `package:reflectable` when reflection-like APIs are
unavoidable.

## `package:dart_internal` — unversioned

Discontinued (registry upper bound `<3.16.0`); resolution fails in Dart 4. Find it with
`dart pub deps`, then remove the dependency or the package that pulls it in.

## Deprecated syntax — language-versioned

- **Several `show`/`hide` on one directive** — a compile error from language **3.15**
  (analyzer warning since 3.8.0). Keep at most one `show` or one `hide` per directive.
- **Old function-type syntax** — `typedef void Handler(int x);` and inline
  `bool callback(int x)` parameters become errors at language 4.0. Detect with
  `prefer_generic_function_type_aliases` (`core`) and
  `use_function_type_syntax_for_parameters` (`recommended`); all four rulesets of this
  skill enable them, `very_good_analysis` 11.1.0 included. Fix:
  `dart fix --apply --code=prefer_generic_function_type_aliases,use_function_type_syntax_for_parameters`.

```dart
typedef Handler = void Function(int value);
void register(bool Function(int value) predicate) {}
```

## IA32

Three official texts are not reconciled (SDK #59698, CHANGELOG 3.10.0, the guide) on how
much IA32 support remains; SDK #59698 states Flutter is not affected.
