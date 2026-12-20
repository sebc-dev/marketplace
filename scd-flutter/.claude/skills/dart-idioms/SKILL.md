---
name: dart-idioms
description: |
  Dart 3.x language and core-library questions, in any Dart project, Flutter or not (CLI,
  server, package). Dart changed at every release from 3.0 to 3.14, so this is the
  reference for any question on how Dart code type-checks, compiles or behaves at
  runtime, however small: generics, dynamic, exceptions, visibility, naming and patterns
  included. Use when a Dart error or an analyzer message needs explaining; when null
  safety, type promotion or a late field misbehaves; when choosing between a record and
  a class; when a sealed switch stops being exhaustive, a class modifier or a mixin is
  rejected, or an extension type does not enforce its invariant; when writing a
  constructor, equality or copyWith; when an async error is swallowed, a future goes
  unawaited or a Stream matcher of the test package confuses; when configuring
  analysis_options.yaml, picking a lint ruleset or losing a rule to an SDK upgrade; or
  when moving a package to a newer Dart language version or preparing it for Dart 4.
---

# Dart 3.x idioms

Reference SDK: Dart **3.14.x** (stable 3.14.4, released 2026-12-15; Flutter 3.50.3 embeds
3.14.3). Ruleset versions: `lints` 6.1.0, `flutter_lints` 6.0.0, `very_good_analysis` 11.1.0
(verified 2026-12-19 — re-check on every SDK bump).

Canonical sources: `https://dart.dev/changelog` · `https://dart.dev/resources/whats-new` ·
`https://dart.dev/tools/linter-rules` · `https://dart.dev/resources/dart-4-migration` ·
`https://dart.dev/llms.txt` (index of the site's pages).

## Critical rules

These change what code gets written. Apply before writing any Dart.

1. **Infer inside, annotate at the boundary.** No type on an initialized local
   (`var count = 0`). Always annotate parameters, return types, and fields whose type
   is not obvious. Lints: `omit_local_variable_types`, `always_declare_return_types`,
   `type_annotate_public_apis`.
2. **`Object?` for "any value", `dynamic` only to deliberately switch off static
   checking.** `Object?` keeps the check: you must prove the type before calling a
   member.
3. **Structure for promotion instead of reaching for `!` and `?.`.** Flow analysis
   promotes locals and parameters; since Dart 3.2 it promotes fields only when they are
   **private AND final**. A public field, a non-final field, and any getter never
   promote.
4. **`!` needs an invariant the analyzer cannot see.** Otherwise handle the null
   explicitly. A chain like `a!.b!.c!` is a crash site that reads as ordinary code.
5. **`late` is for genuinely deferred initialization**, not for silencing "non-nullable
   must be initialized". If a constructor initializer list does the job, use it. Never
   `late` on a variable whose initialization you then need to test.
6. **Record for a local multi-value return; class for anything with identity.** The
   moment a type carries business meaning, invariants, or outlives the call, it needs a
   name — see the table below.
7. **`sealed` + switch expression buys exhaustiveness — a `default` throws it away.**
   Adding a variant should break the build; a catch-all `default` on a `sealed`/`enum`
   switch silently suppresses that.
8. **Extension types are erased at runtime.** `runtimeType` returns the representation
   type. No runtime encapsulation, no implicit validation, and a cast reaches the
   underlying value. Never use one for runtime safety.
9. **Never a bare `catch` — always an `on` clause.** Catching everything swallows
   `StackOverflowError`, `OutOfMemoryError`, `AssertionError`, `ArgumentError` and hides
   the bug. Do not catch `Error` or its subtypes; use `rethrow` to re-raise.
10. **Every future is awaited, returned, or explicitly `unawaited()`.** `unawaited()`
    silences the lint, not the failure — reserve it for futures expected to succeed.
    Enable both `unawaited_futures` and `discarded_futures`.
11. **Cancel every `StreamSubscription`, close every `StreamController`/`Sink`** in the
    scope that owns it.
12. **`Isolate.run` for CPU-bound work; `async`/`await` is not parallelism.** `await`
    yields to the event loop — real parallelism needs an isolate. Isolates share no
    memory; messages are copied, so large or non-serializable payloads cost.
13. **Override `==` ⇒ override `hashCode`.** Never put custom equality on a mutable
    class. The `==` parameter is already non-nullable `Object` — no manual null test.
14. **Read the language version before choosing constructor syntax.** The package's
    `environment.sdk` lower bound in `pubspec.yaml` decides, not the installed SDK.
    Primary constructors and the concise `new`/`factory` constructor syntax are stable
    from language **3.13** (Dart 3.13, 2026-08-12) and are never a default: *"We don't
    think of primary constructors as inherently superior to in-body constructors"* (Dart
    team blog, 2026-08-20) `[OFFICIAL]`. From language 3.13, `final`/`var` on a
    non-declaring parameter is a compile error (`extraneous_modifier`) — remove it, or
    `dart fix`. Never enable the `use_primary_constructors` lint. Private named
    parameters: check the minimum language version before use.

## Record or class

| Situation | Choice |
|---|---|
| Return two values from one function, consumed immediately | Record |
| Group temporary data inside one function/method | Record |
| Key or tuple used locally, compared by value | Record (value equality by shape) |
| The type has a name in the domain vocabulary | Class |
| It has invariants to validate, or methods | Class |
| It is exposed in a public API, or documented | Class |
| It must survive refactoring and gain fields later | Class |

A name written on a positional record field (`(int value, String name)`) is
documentation only — it has no effect. Named-field order does not affect equality;
positional order does.

## Lint ruleset

| Ruleset | Relationship | Pick it when |
|---|---|---|
| `package:lints/core.yaml` | Critical problems; drives pub.dev scoring | Every package should pass this |
| `package:lints/recommended.yaml` | Superset of core; default of `dart create` | **Default starting point** for pure Dart |
| `package:flutter_lints/flutter.yaml` | Superset of recommended + 10 Flutter rules | Any Flutter project |
| `very_good_analysis` | Strict third-party set (Very Good Ventures) | Team wants mandatory API docs and stricter style — then accept its choices wholesale |

Whichever set you pick, turn on the three analyzer **strict** modes. They eliminate
implicit `dynamic`, which lints alone do not:

```yaml
include: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true       # no implicit cast from dynamic
    strict-inference: true   # flag inference falling back to dynamic
    strict-raw-types: true   # flag raw generics
  exclude:
    - '**.g.dart'
linter:
  rules:
    prefer_final_locals: true
```

## Where authoritative sources disagree

Effective Dart and `very_good_analysis` contradict each other on style. Neither is
wrong; the rule is **intra-project consistency**, so read the project's
`analysis_options.yaml` before choosing.

| Subject | Effective Dart | very_good_analysis |
|---|---|---|
| Imports inside `lib/` | `prefer_relative_imports` | `always_use_package_imports` |
| Local variable types | `omit_local_variable_types` | same (excludes `always_specify_types`) |
| Public API docs | Preferred | `public_member_api_docs` enforced |

## Seams

When a question sits near a seam, decide which side it falls on before answering. This skill is
**language and standard library, any Dart project** — the one skill here still valid outside
Flutter. Everything framework-bound routes out.

| Neighbouring subject | Owner | Where the seam falls |
|---|---|---|
| `pubspec.yaml` constraints, dependency resolution, `dependency_overrides`, Pub workspaces, publishing to pub.dev | `flutter-build-release` | `pubspec.yaml` is neither language nor standard library. Dart 3 breaking changes as **language facts** are here; the tooling strategy that decides *when* to take them is there |
| `BuildContext` and widget lifetime, where a file belongs, the layer contract, DI | `flutter-architecture` | — |
| What rebuilding, reconciling and disposing cost a running app; leaks | `flutter-runtime` | `Isolate.run` as a **language API** is here; moving work off a Flutter UI thread is there |
| Serialisation code generation — `json_serializable`, `freezed`, `dart_mappable`, `build_runner` | `flutter-data` | — |
| Writing or fixing a Flutter test — `WidgetTester`, goldens, flakiness | `flutter-testing` | `test` package idioms and `Future` semantics are here; proving a Flutter app behaves is there |

## Name the silence

Say what has no prescription, and what would lift it — an unlabelled claim gets obeyed as one.

Standing silence here: **nothing arbitrates between Effective Dart and `very_good_analysis`
where they disagree** — relative vs package imports, mandatory public API docs. Both are
published positions; neither is *the* official one, so the rule is intra-project consistency and
nothing beyond it, which is why the table above states the disagreement rather than resolving
it. *What would lift this:* a dart.dev position on the contested rules — a third-party ruleset
asserting one does not count.

**Two official texts disagree on the `strict-*` modes.** The Dart 3.13.0 CHANGELOG says
`no_raw_types` / `no_dynamic_casts` *replace* `strict-raw-types` / `strict-casts`;
dart.dev/tools/analysis (last commit 2026-12-09) still recommends all three modes, and
`very_good_analysis` 11.1.0 keeps them without enabling the two lints. Keep the three modes (as
the config above does); swapping `strict-raw-types` for `no_raw_types` is an option, not a
default — `no_dynamic_casts` is narrower than `strict-casts`, and enabling mode + lint
doubles the reports (both third-party observations, `[PRACTITIONER]`). *What would lift this:*
dart.dev stating the intent.

## References

Load one when the work reaches that depth. Each is self-contained.

- [`references/types-null-safety.md`](references/types-null-safety.md) — inference
  boundaries, `dynamic` vs `Object?`, promotion failures and their exact causes, `late`,
  `!`, generics and Dart's covariance hazard.
- [`references/dart3-features.md`](references/dart3-features.md) — records, patterns and
  destructuring, class modifiers, switch exhaustiveness and guards, extension types,
  async and isolates, error handling, API design and naming, `==`/`hashCode`,
  `copyWith`, doc comments, library organization.
- [`references/lints-tooling.md`](references/lints-tooling.md) — the three official
  rulesets and their deltas, `lints` 5.0→6.1 evolution, `very_good_analysis` 11.x delta
  and exclusions with their stated reasons, noisy lints, Dart 3.0 and Dart 3.13/3.14
  breaking changes, `dart migrate` versus `dart fix`, removed lints, experimental
  features not to rely on.
- [`references/dart-4-readiness.md`](references/dart-4-readiness.md) — what Dart 4 removes
  at the language and library level, with the detection and fix for each. Load when
  bumping a package's SDK constraint, removing pre-3.0 code, or auditing for Dart 4.

## Symptom index

| Symptom | Reference |
|---|---|
| "Property cannot be promoted" on a field | [types-null-safety.md](references/types-null-safety.md) |
| `LateInitializationError` at runtime | [types-null-safety.md](references/types-null-safety.md) |
| Null check operator used on a null value | [types-null-safety.md](references/types-null-safety.md) |
| `TypeError` writing into a covariantly-typed list | [types-null-safety.md](references/types-null-safety.md) |
| Switch not flagged when a variant is added | [dart3-features.md](references/dart3-features.md) |
| "Switch expression must be exhaustive" | [dart3-features.md](references/dart3-features.md) |
| Extension type not enforcing its invariant | [dart3-features.md](references/dart3-features.md) |
| Unhandled asynchronous error / silent failure | [dart3-features.md](references/dart3-features.md) |
| `copyWith` cannot set a field back to null | [dart3-features.md](references/dart3-features.md) |
| Class can no longer be used as a mixin | [lints-tooling.md](references/lints-tooling.md) |
| Lint rule not found / removed after SDK bump | [lints-tooling.md](references/lints-tooling.md) |
| Two lint rules fighting each other | [lints-tooling.md](references/lints-tooling.md) |
| `_` no longer readable as a variable | [lints-tooling.md](references/lints-tooling.md) |
| `extraneous_modifier` on a parameter after a language bump | [lints-tooling.md](references/lints-tooling.md) |
| A promotion that compiled before an SDK upgrade is rejected | [types-null-safety.md](references/types-null-safety.md) |
| `deprecated_member_use` on `dart:mirrors`, or a pre-3.0 constraint that no longer resolves | [dart-4-readiness.md](references/dart-4-readiness.md) |
