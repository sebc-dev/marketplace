# Migrating to `material_ui` and `cupertino_ui`

Moving an app, a package or a design system off `package:flutter/material.dart` and
`package:flutter/cupertino.dart`. It does not carry the M3 theme itself (the skill body) nor
version constraints in general (`flutter-build-release`).

Facts dated 2026-12-19/20 against `material_ui` 1.14.0 (2026-12-14), `cupertino_ui` 1.1.8,
Flutter 3.50.3, Dart 3.14.3 — the packages release weekly; re-check at each stable.

- [Which version a project resolves](#which-version-a-project-resolves)
- [Running the migration](#running-the-migration)
- [Localizations and `gen-l10n`](#localizations-and-gen-l10n)
- [Three classes of breakage](#three-classes-of-breakage)
- [The compatibility bridge](#the-compatibility-bridge)
- [Order, and package authors](#order-and-package-authors)
- [Staying current within 1.x](#staying-current-within-1x)
- [What 2.0 will change](#what-20-will-change)
- [Name the silence](#name-the-silence)

## Which version a project resolves

`material_ui` / `cupertino_ui` 1.0.0 (2026-08-12, the 3.47 release) is the frozen framework code;
later releases follow semver, with weekly releases *planned* — a stated intention, not a measured
calendar `[OFFICIAL]`. Floors declared in the registry `[OFFICIAL]`:

| Versions | Requires |
|---|---|
| `material_ui` 0.0.2 → 1.2.0 · `cupertino_ui` 0.0.2 → 1.0.2 | Flutter ≥ 3.44, Dart `^3.12.0` |
| `material_ui` ≥ 1.4.0 · `cupertino_ui` ≥ 1.1.1 | Flutter ≥ 3.47, Dart `^3.13.0` |

`material_ui` 1.3.0 and `cupertino_ui` 1.1.0 are **retracted** (reason not published). A project
still on Flutter 3.44 therefore resolves at most `material_ui` 1.2.0 and `cupertino_ui` 1.0.2 —
deduced from the registry constraints, `pub get` not run.

## Running the migration

```console
dart fix --apply --code=migrate_design_widgets
```

`migrate_design_widgets` is a Dart SDK lint (since Dart 3.13, stable, in no ruleset, `hasFix`)
`[OFFICIAL]`, read in the SDK source at 3.14.3. What that means in practice:

- It visits **only `import` directives** of the exact URIs `package:flutter/material.dart` and
  `package:flutter/cupertino.dart`. An `export 'package:flutter/material.dart'` gets no diagnostic
  and **is not migrated** — rewrite it by hand.
- It **adds the dependency with no constraint** (`material_ui: any`) — replace it at once with a
  caret.
- A file that imported `material.dart` comes out with **two** imports, `cupertino_ui` and
  `material_ui`.
- Bulk fixing skips generated files ending in `.g.dart`, `.pb*.dart` and `.template.dart`, but
  **not `*.freezed.dart`**.
- The localization transforms are separate, element-level fixes; the guide asks for a second
  `dart fix --apply` run.

Manual route: `flutter pub add material_ui` / `flutter pub add cupertino_ui`, then rewrite the
imports. `very_good_analysis` 11.1.0 enables the lint (opt out with
`migrate_design_widgets: false`).

**CI.** `flutter analyze` has had `--fatal-infos` on by default **since 3.0** — that is not new.
What turns CI red on 3.50 is the new diagnostics on the deprecated imports `[OFFICIAL]`; that they
are reported at *info* severity is carried by third parties only.

## Localizations and `gen-l10n`

Since 3.50, `GlobalMaterialLocalizations`, `kMaterialSupportedLanguages`, `getMaterialTranslation`,
the `MaterialLocalization*` classes and their Cupertino counterparts in `flutter_localizations` are
deprecated ("after v3.47.0-0.0.pre", #192954) `[OFFICIAL]`.

- Keeping `flutter_localizations` next to `material_ui` gives `ambiguous_import` — `dart fix` adds
  the new import and **keeps** the old one. Remove the old import, or restrict it to
  `show GlobalWidgetsLocalizations`.
- Use `GlobalMaterialLocalizations.delegates` from `material_ui`; it includes the Cupertino and
  Widgets delegates.
- A `CupertinoApp` that contains Material widgets needs the Material delegates:
  `GlobalCupertinoLocalizations.delegates` has no `MaterialLocalizations`, and `CupertinoApp` adds
  no default — *"No MaterialLocalizations found"*.
- `gen-l10n` is broken in **3.50.0 and 3.50.1** (#191072): the generated file still uses the
  deprecated delegates, and non-English locales fail at runtime. Fixed in 3.50.2 (PR 194500) —
  upgrade and regenerate. Workaround on 3.50.0/3.50.1: an explicit delegate list
  (`AppLocalizations.delegate, ...GlobalMaterialLocalizations.delegates`) and
  `header: '// ignore_for_file: deprecated_member_use'` in `l10n.yaml`, removed after upgrading.

## Three classes of breakage

1. **API-signature coupling.** A dependency that takes or returns an SDK Material type
   (`FloatingActionButtonLocation`, `ColorScheme`, `TextTheme`) cannot receive the `material_ui`
   one — distinct Dart classes. No app-side workaround: upgrade or replace the dependency.
2. **Missing ancestors.** An unmigrated widget cannot find your `material_ui` `Material`,
   `Scaffold` or `ScaffoldMessenger`. For `Material`, wrap **each** unmigrated widget, never the
   whole app (ink would be drawn under opaque surfaces):

   ```dart
   // ignore: deprecated_member_use
   import 'package:flutter/material.dart' as legacy;

   legacy.Material(type: legacy.MaterialType.transparency, child: LegacyPackageWidget())
   ```

   There is no workaround for `Scaffold.of` or `ScaffoldMessenger.of`.
3. **A migrated dependency in an unmigrated app** — see the bridge section below.

The ancestor checks are **debug assertions**. In release the failure arrives on tap, as
*"Null check operator used on a null value"* `[OFFICIAL]` — test migrated screens in debug, and
exercise UI a dependency shows only conditionally (update prompt, error dialog).

## The compatibility bridge

`MaterialUiCompatibilityBridge` goes in `MaterialApp.builder`, is `@Deprecated` by design, and
injects theme and localizations **downward** — it only helps in a **migrated** app:

```dart
builder: (BuildContext context, Widget? child) {
  // ignore: deprecated_member_use
  return MaterialUiCompatibilityBridge(child: child!);
},
```

What it carries, read in the 1.14.0 source `[OFFICIAL]`: `platform`, `visualDensity`, `colorScheme`
and `textTheme`. **Everything else** — component themes, `extensions`, `typography`,
`pageTransitionsTheme`, `splashFactory`, `materialTapTargetSize`… — falls back to the defaults,
**with no error**. Its default delegates are the deprecated `flutter_localizations` ones; pass
`delegates` to replace them. `CupertinoUiCompatibilityBridge` carries only `brightness`,
`primaryColor`, `primaryContrastingColor`, `barBackgroundColor`, `scaffoldBackgroundColor`,
`selectionHandleColor`, `applyThemeToAll` and nine `CupertinoTextThemeData` styles. Remove the
bridge as soon as the dependencies migrate.

The other direction — a migrated package in an unmigrated app — has no bridge: its widgets fall
back silently to the default light M3 theme. Adding the prefixed
`material_ui.GlobalMaterialLocalizations.delegates` only prevents the localization crash. The fix
is to migrate the app, or stay on the dependency's previous major.

## Order, and package authors

Migrate **internal design system → packages → app**: `ThemeExtension`s do not cross the boundary
(`list_element_type_not_assignable`) `[PRACTITIONER]` — one measured third-party source, consistent
with the official signature-coupling rule.

For a package author, migrating is a **major version**, and the changelog should point to
*"Using migrated dependencies in an unmigrated app"* `[OFFICIAL]`. Examples: `go_router` 18.0.0
("Migrates to material_ui and cupertino_ui"); `alchemist` 0.15.0, whose changelog keeps projects
still importing `material.dart` on 0.14.x (goldens: `flutter-testing`).

## Staying current within 1.x

Behavioural or visual changes shipped in **minor** versions, from the official changelog:
`DropdownButtonFormField.enabled` (1.8.0); `Theme.of`'s fallback follows `defaultTargetPlatform`
(1.8.0); M3 `TabBar` indicator ≥ 24 dp (1.11.0); M3 scrim at 32 % instead of 54 % (1.12.0); modal
bottom sheet respects `PopScope` (1.13.0); 24 px top padding on the `actions` of an otherwise empty
M3 `AlertDialog` (1.14.0). A caret `^1.x` only protects from 2.0.

> **[PRACTITIONER] — a derived recommendation.**
> Commit the lockfile; bump one version at a time, reading the changelog; review goldens image by
> image rather than a blind `--update-goldens`, in an isolated PR, on a single reference OS. The
> official template writes `material_ui: ^1.1.0`; a `^1.14.0` floor is a choice of date, not a
> requirement.

`Typography.material2025` (M3 Expressive) stays opt-in through `ThemeData.typography`.

## What 2.0 will change

`[MAINTAINER]` — open issues, not published decisions. RFC #198921 (2026-12-17) conditions removal
of the SDK libraries on a major of both packages; 2.0.0 is not published as of 2026-12-19, although
#190941 planned it *"around the release of Flutter 3.50 stable"*. Working issue #198187: 2.0 would
drop the re-export of `widgets.dart` — import `package:flutter/widgets.dart` explicitly wherever
core widgets are used. It costs nothing, and `docs.flutter.dev/ui` already recommends it for
design-agnostic packages.

## Name the silence

- How `dart fix` treats a `show`/`hide` import of `material.dart` is **covered by no official test**
  — check those imports by hand after the fix.
- The severity of the deprecated-import diagnostic was not read; only the `--fatal-infos` default
  is established.
- Cupertino side: the `cupertino_ui` changelog declares no breaking entry; beyond the bridge's
  field list above, nothing Cupertino-specific is established.
