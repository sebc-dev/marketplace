# Widget previews

Writing, placing and theming a widget preview with `@Preview`. It does not carry golden tests
(`flutter-testing`).

Facts dated 2026-12-19/20 against Flutter 3.50.3 — the theming interface is declared unstable;
re-check at each stable.

## Status and launch

Stable since Flutter 3.47 (*experimental* at 3.44) `[OFFICIAL]`. Start it with
`flutter widget-preview start`, or let Android Studio, IntelliJ or VS Code start it on launch.

`.widget_preview/` at the project root is a build cache — **ignore it**. The `app` template's
`.gitignore` carries it, and `flutter widget-preview start` adds it to an **existing** `.gitignore`
(no `.gitignore`, nothing happens); the `package` and `plugin` templates do not carry it
`[OFFICIAL]`, read in the 3.50.3 tool source. Whether an IDE-launched previewer runs the same
migration is not verified.

## What `@Preview` annotates

`@Preview` comes from `package:flutter/widget_previews.dart` and applies to `[OFFICIAL]`:

- top-level functions and static methods that return a `Widget` or a `WidgetBuilder`;
- public widget constructors and factories with no required argument.

Parameters: `name`, `group`, `size`, `textScaleFactor`, `wrapper`, `theme`, `brightness`,
`localizations`. Stack several `@Preview`s on one function for several configurations, or extend
`Preview` / `MultiPreview` for a project-wide annotation.

**A preview outside `lib/` is silently ignored** — at the project root, under `test/`, in a
`previews/` directory. Both detectors skip any library without a `package:` URI (PR #180768,
#192326, in the 3.50.3 source); no warning to the user is established. Put previews under `lib/`.

## Limits — the previewer is built on Flutter web

- No native plugins. `dart:io` / `dart:ffi` APIs **throw when called** (loading still works).
- Asset paths are package-based: `'packages/my_package_name/assets/my_image.png'`.
- An unconstrained widget is constrained to about half the previewer area — set `size`.
- One project or Pub workspace per IDE session.
- Callback arguments to the annotation must be public and constant.

## Theming a preview

`theme:` takes a `PreviewTheme`, i.e. a `PreviewThemeData Function()`. `PreviewThemeData` is an
`abstract base class` with `Widget apply(BuildContext context, Widget child)`, and its source says
*"this interface is not stable and **will change**"* `[OFFICIAL]`.

**No Material or Cupertino implementation exists** — not in `material_ui` 1.14.0, not in
`cupertino_ui` 1.1.8, not in the framework at 3.50.3. The names `MaterialPreviewThemeData` /
`CupertinoPreviewThemeData` from PR #188176's description do not exist. Subclass it, as the PR's own
test does:

```dart
final class MyPreviewTheme extends PreviewThemeData {
  const MyPreviewTheme();

  @override
  Widget apply(BuildContext context, Widget child) =>
      Theme(data: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.lime)), child: child);
}
```

Pass the function, not an instance: `@Preview(theme: MyPreviewTheme.new)`. Layer several with `MultiPreviewThemeData([...])` — the first is the outermost wrapper. The old
form `PreviewThemeData(materialLight:, materialDark:)` no longer compiles (PR #188176, 3.47).

The official page's examples use primary constructors and `material_ui`: do not copy them into a
project whose language version is below 3.13 or that has not migrated to `material_ui`.
