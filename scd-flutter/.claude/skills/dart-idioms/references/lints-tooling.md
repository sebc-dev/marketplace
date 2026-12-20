# Lint rulesets, analyzer configuration and Dart 3 migration hazards

Versions verified 2026-12-19: SDK Dart **3.14.x**, `lints` **6.1.0** (2026-01-30;
`7.0.0-wip` on `main` adds none of the 3.13/3.14 lints), `flutter_lints` **6.0.0**
(2025-05-27), `very_good_analysis` **11.1.0** (2026-12-01 on the registry, Dart
`^3.14.0`). **Re-verify on every SDK bump** — rules are added and removed between minor
versions.

- [The three official sets](#the-three-official-sets)
- [Evolution of `lints`](#evolution-of-lints)
- [`very_good_analysis` 11.x](#very_good_analysis-11x)
- [Minimal `analysis_options.yaml`](#minimal-analysis_optionsyaml)
- [Dart 3.0 language breaking changes](#dart-30-language-breaking-changes)
- [Dart 3.13 and 3.14 breaking changes](#dart-313-and-314-breaking-changes)
- [Moving a package to a newer language version — `dart migrate`](#moving-a-package-to-a-newer-language-version--dart-migrate)
- [`_` is non-binding since Dart 3.7](#_-is-non-binding-since-dart-37)
- [Lints removed or replaced in Dart 3.x](#lints-removed-or-replaced-in-dart-3x)
- [Fine-grained deprecation (Dart 3.10)](#fine-grained-deprecation-dart-310)
- [Features that must not be presented as stable](#features-that-must-not-be-presented-as-stable)
- [Dated sources to discount](#dated-sources-to-discount)

## The three official sets

They form a superset chain:

- **`package:lints/core.yaml`** — critical problems; *all* code should pass. Drives
  pub.dev scoring (pub points are awarded on passing `core` lints).
- **`package:lints/recommended.yaml`** — superset of `core`; adds anomaly detection and
  idiomatic style. Enabled by default by `dart create`.
- **`package:flutter_lints/flutter.yaml`** — superset of `recommended` plus Flutter rules.

### Verified delta of `flutter_lints` 6.0.0 over `recommended` — 10 rules

`avoid_print`, `avoid_unnecessary_containers`, `avoid_web_libraries_in_flutter`,
`no_logic_in_create_state`, `prefer_const_constructors_in_immutables`,
`sized_box_for_whitespace`, `sort_child_properties_last`,
`use_build_context_synchronously`, `use_full_hex_values_for_flutter_colors`,
`use_key_in_widget_constructors`.

Most are Flutter-specific; only `avoid_print` is meaningful in pure Dart.

## Evolution of `lints`

| Version | Change |
|---|---|
| **5.0.0** (SDK ≥ 3.5) | `recommended` **+** `invalid_runtime_check_with_js_interop_types`, `unnecessary_library_name`; **−** `avoid_null_checks_in_equality_operators` (deprecated) |
| **5.1.0** | `core` **+** `unintended_html_in_doc_comment` |
| **6.0.0** (Dart ≥ 3.8) | `core` **+** `strict_top_level_inference`; `recommended` **+** `unnecessary_underscores` |
| **6.1.0** (min SDK ≥ 3.8) | `recommended` **+** `use_null_aware_elements`, `no_wildcard_variable_uses`; new `dart format` style |

These additions encode Dart 3 practice: `strict_top_level_inference` forces annotation
where top-level inference would silently fail; `unnecessary_underscores` reflects `_`
becoming non-binding.

## `very_good_analysis` 11.x

Strict third-party set from Very Good Ventures (verified publisher). Combines Effective
Dart, the pedantic legacy and VGV's internal rules. Notable enablements: strict typing
blocking implicit `dynamic` casts, `prefer_const_constructors`, `prefer_final_fields`,
`sort_constructors_first`, `public_member_api_docs`, `always_use_package_imports`.

### Delta 10.x → 11.1.0 `[MAINTAINER]`

- **11.0.0-rc.1** (2026-08-17) adds `use_declaring_parameters`,
  `unnecessary_primary_constructor_body`, `initialize_in_field_declaration`,
  `unnecessary_const_in_enum_constructor`, `unnecessary_type_name_in_constructor`,
  `empty_container_bodies`, `async_return_with_no_await`, and configures automatic
  trailing commas.
- **11.1.0** (2026-12-01 on the registry; the changelog says 2026-11-27 — the registry date
  is when it became available) requires Dart **`^3.14.0`**; adds `future_sync_value`,
  `unnecessary_this_alias` and `migrate_design_widgets` — the latter flags every import of
  `package:flutter/material.dart` / `cupertino.dart`; fix with
  `dart fix --apply --code=migrate_design_widgets` or opt out with
  `migrate_design_widgets: false` (the migration itself: `flutter-ui-interaction`);
  removes `use_late_for_private_fields_and_variables` and `use_primary_constructors`;
  renames `no_runtimeType_toString` to `no_runtimetype_tostring` (casing only — existing
  `// ignore:` comments keep working).
- 11.1.0 enables `prefer_generic_function_type_aliases` and
  `use_function_type_syntax_for_parameters` (read in `analysis_options.11.1.0.yaml`).

### Rules deliberately excluded, with the stated reason

Exclusions as stated for 10.2.0 — not re-verified for 11.x.

| Excluded rule | Reason given |
|---|---|
| `always_specify_types` | Incompatible with `omit_local_variable_types` |
| `prefer_double_quotes` | Incompatible with `prefer_single_quotes` |
| `prefer_relative_imports` | Incompatible with `always_use_package_imports` |
| `prefer_final_parameters` | Incompatible with `avoid_final_parameters` |
| `unnecessary_final` | Incompatible with `prefer_final_locals` |
| `avoid_null_checks_in_equality_operators` | Deprecated, removal planned (dart-lang/sdk #59514) |
| `library_names`, `package_prefixed_library_names` | Superseded by `unnecessary_library_name` (dart-lang/lints #172) |
| `close_sinks` | False positives (dart-lang/linter #1381) |
| `use_decorated_box` | Malfunctions (#3286) |
| `prefer_void_to_null` | False positives (#4758) |
| `omit_obvious_property_types` | Incompatible with `type_annotate_public_apis` (#60642) |
| `avoid_implementing_value_types` | VGV needs to implement value types for test mocks/fakes |
| `annotate_redeclares`, `avoid_futureor_void`, `unsafe_variance`, `unnecessary_async`, `omit_obvious_local_variable_types`, `specify_nonobvious_local_variable_types` | Marked **experimental** |

The takeaway is broader than the table: dart.dev states it plainly — *"Linter rules can
have false positives, and they don't all agree with each other."* Choosing a set is a
team decision. What matters is **intra-project consistency** plus the three `strict-*`
analyzer modes, whichever set you pick.

## Minimal `analysis_options.yaml`

```yaml
include: package:lints/recommended.yaml   # or very_good_analysis/analysis_options.yaml

analyzer:
  language:
    strict-casts: true       # forbid implicit casts from dynamic
    strict-inference: true   # flag inference falling back to dynamic
    strict-raw-types: true   # flag raw generics
  exclude:
    - '**.g.dart'            # generated code
linter:
  rules:
    prefer_final_locals: true
    # public_member_api_docs: false   # targeted opt-out
```

The three `strict-*` modes sit at the **analyzer** level, not the lint level. They are
the principal lever for eliminating implicit `dynamic`, and lints alone will not do it.
**[OFFICIAL]**

## Dart 3.0 language breaking changes

- Classes can **no longer be used as a mixin** by default — the `mixin class` (or
  `mixin`) modifier is required. Inherited anti-pattern: mixing in an ordinary class.
- `switch` `case`s are now interpreted as **patterns**, not constant expressions → rule
  `invalid_case_patterns` detects ambiguous code. A `continue` may only target a
  loop/switch label.
- `:` as the separator for a named parameter's default value is an **error** — use `=`.

**[OFFICIAL]** (dart.dev/changelog, dart-3-migration)

## Dart 3.13 and 3.14 breaking changes

**3.13** (2026-08-12):

- `final`/`var` on a non-declaring parameter is a compile error (`extraneous_modifier`) —
  both are reserved for primary-constructor declaring parameters. Remove the modifier or
  run `dart fix`; use `parameter_assignments` to forbid reassignment. On language ≤ 3.12,
  `avoid_final_parameters` + `var_with_no_type_annotation` find them ahead of the bump.
- A type-promotion soundness fix, marked *Breaking change* (SDK #62889).
- `avoid_private_typedef_functions` and `one_member_abstracts` are deprecated.
- New `dart format` style at language ≥ 3.13 (imports separated into sections, wider block
  formatting) → **reformat in a separate commit** when bumping.
- `dart format` crashed on enums with primary constructors: fixed in **3.13.2**
  (2026-08-25).

**3.14** (2026-11-11):

- The synchronous `Isolate` APIs that appeared in 3.13 (`Isolate.runSync`,
  `Isolate.create`, `Isolate.shutdownSync`, …) are **removed** — exposed by accident.
  Never prescribe them.
- `toString()` on SIMD values (`Float32x4`, `Int32x4`, `Float64x2`) returns `'V128'`.
- `Process` on macOS spawns through `posix_spawn`: `PATH` is resolved with the parent's
  `PATH` — pass an absolute `executable` path.
- `dart:mirrors` is deprecated (`deprecated_member_use`); removal is announced for Dart 4.
- `dart.library.isolate` evaluates to `false` under dart2wasm.

**[OFFICIAL]** (SDK CHANGELOG 3.13.0 / 3.13.2 / 3.14.0)

## Moving a package to a newer language version — `dart migrate`

`dart migrate` (Dart 3.14) raises `environment.sdk` and applies the fixes the new language
version requires. **[OFFICIAL]** (dart.dev `tools/dart-migrate`)

- Projects whose lower bound is ≥ 3.0 only.
- Without `--target-sdk` it raises the lower bound by **one** minor (`^3.12.0` →
  `^3.13.0`); the target can never exceed the installed SDK.
- `--dry-run`, `--apply`, `--target-sdk`, `--step=prepare|bump|cleanup|all`; the default is
  `prepare,bump`, `cleanup` (adopting new features) is optional.
- A dependency check runs first; if any step fails, nothing is modified.
- It does not check version control → **commit before `--apply`**.
- `dart migrate` runs its own migrations whatever lints are enabled; `dart fix` only fixes
  diagnostics of **enabled** lints and never touches the SDK constraint.
- **Pub workspaces — two official texts disagree**: the 3.14.0 CHANGELOG says *"Dependent
  packages migrate together in lockstep"*; `tools/dart-migrate` says it *"doesn't support Pub
  workspaces yet"*. 3.14.3 (2026-12-08) rejects workspace roots (SDK #65165). In a
  workspace: update each member's `pubspec.yaml`, then `dart fix --apply` and
  `dart analyze` across the workspace (Dart 4 guide, SDK #65176).

Two related tools:

- `dart run -e` / `--eval` (3.14) needs a complete program with `main()` —
  `dart run -e 'print(1)'` is refused; pin a package with `-P '<pkg>:<constraint>'` (`:`,
  not `@`).
- `dart run <pkg>[:<exe>]@[<descriptor>]` (3.12) runs a remote package's executable,
  compiled AOT — no VM options or debugging flags.

## `_` is non-binding since Dart 3.7

Variables and parameters named `_` are **non-binding**: they can no longer be read or
referenced. This is intentional — it aligns with pattern wildcards. Inherited
anti-pattern: depending on a parameter named `_`. Lint `unnecessary_underscores`
(recommended 6.0) accompanies the change. **[OFFICIAL]**

## Lints removed or replaced in Dart 3.x

- `iterable_contains_unrelated_type` and `list_remove_unrelated_type` **removed** →
  replaced by the broader `collection_methods_unrelated_type`.
- `avoid_null_checks_in_equality_operators` **deprecated** (removal planned). Corollary:
  stop writing a manual null test inside `operator ==` — the parameter is non-nullable
  `Object`.
- Removed at the Dart 3 migration, all obsolete under sound null safety: `avoid_as`,
  `enable_null_safety`, `invariant_booleans`, `prefer_bool_in_asserts`, `super_goes_last`,
  `always_require_non_null_named_parameters`, `avoid_returning_null`,
  `avoid_returning_null_for_future`.

**[OFFICIAL]** (changelog + dart-lang issues)

## Fine-grained deprecation *(Dart 3.10)*

`@Deprecated.extend()`, `@Deprecated.implement()` and `@Deprecated.subclass()` deprecate a
**specific use** (extension / implementation / subclassing) without deprecating the whole
class. A `remove_deprecations_in_breaking_versions` lint accompanies them. An emerging
good practice for library API evolution.

**Confidence: Medium** — recent feature, documented in the "Announcing Dart 3.10" blog
post. Treat as *recent*, not as long-settled practice.

## Features that must not be presented as stable

- **The `use_primary_constructors` lint** — announced *experimental* in the 3.13.0
  CHANGELOG, its dart.dev page answers 404, absent from `linter_rules.json`, removed by
  `very_good_analysis` 11.1.0-rc.1. Primary constructors themselves are stable since
  language 3.13.
- **Private named parameters** — documented as a new feature in the 3.12 cycle. Check the
  minimum language version before use.
- Experimental lints: `unsafe_variance`, `avoid_futureor_void`, `unnecessary_async`,
  `annotate_redeclares`.

**Confidence: Medium** — these are in flux. Marked `[EXPERIMENTAL]`.

## Dated sources to discount

The RydMike linting comparison (December 2023) remains useful for its **methodology** of
comparing rulesets (supersets, coverage percentages) but predates several major versions
(`lints` 5.x/6.x, `very_good_analysis` 6→10). Do not reuse its rule counts or version
numbers as current.
