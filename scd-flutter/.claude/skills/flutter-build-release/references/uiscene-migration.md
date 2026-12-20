# UIScene migration — an iOS app and the plugins it uses

How an app adopts the `UIScene` lifecycle, and what that imposes on the plugins it depends on.
It does not carry writing a plugin beyond that minimum, nor app extensions. Why the migration is
mandatory, and the Xcode 27 date that Apple has not published, are in the skill body.

Facts dated 2026-12-19/20 against Flutter 3.50.3 (migrator and templates read at the tag) —
re-check at each stable.

- [Automatic migration](#automatic-migration)
- [Manual migration](#manual-migration)
- [Background tasks and `workmanager`](#background-tasks-and-workmanager)
- [Deprecated APIs and multiple scenes](#deprecated-apis-and-multiple-scenes)
- [Plugins](#plugins)
- [False exits](#false-exits)
- [Known bugs](#known-bugs)

## Automatic migration

`flutter run` / `flutter build ios` migrate when these hold, checked in this order
`[OFFICIAL]` (code at the 3.50.3 tag):

1. `Info.plist` exists;
2. the app is not already migrated (test: `contains('UIApplicationSceneManifest')`);
3. `UIMainStoryboardFile == Main`;
4. `AppDelegate` is **identical, character for character**, to a recognised template.

Otherwise the tool warns and the migration is manual. The `flutter create` template is already
migrated in 3.44.0 (byte-identical in 3.50.3): `AppDelegate` conforms to
`FlutterImplicitEngineDelegate`, an empty `SceneDelegate: FlutterSceneDelegate`, plist entry
`$(PRODUCT_MODULE_NAME).SceneDelegate`. The migrator writes `FlutterSceneDelegate` in the plist
instead — both forms are valid.

## Manual migration

`[OFFICIAL]`, the migration guide:

- `AppDelegate` conforms to `FlutterImplicitEngineDelegate`. Plugin registration, method
  channels (`engineBridge.applicationRegistrar.messenger()`) and platform views move into
  `didInitializeImplicitFlutterEngine`.
- Do **not** touch `FlutterViewController` or `window` in
  `application:didFinishLaunchingWithOptions:` — `window` is `nil` there, and the access
  crashes (build warning `flutter-launch-rootvc`).
- A custom `SceneDelegate` subclasses `FlutterSceneDelegate` or conforms to
  `FlutterSceneLifeCycleProvider`, and every override of a method `FlutterSceneDelegate`
  implements **calls `super`**.
- Launch options are `nil` in `application:did/willFinishLaunchingWithOptions:` after
  migration → logic that reads them moves to `scene:willConnectToSession:options:`.

## Background tasks and `workmanager`

`BGTaskScheduler`, `UNUserNotificationCenterDelegate` and
`HKHealthStore.enableBackgroundDelivery` must be configured before launch finishes, but under
UIScene plugin registration is deferred past that point → **the app** calls, from its
`AppDelegate`, the public API the plugin exposes `[OFFICIAL]`.

`workmanager`: call `WorkmanagerPlugin.registerLaunchHandlers()` in
`application(_:didFinishLaunchingWithOptions:)` before the `return` `[MAINTAINER]`. The API
arrives with `workmanager_apple` **0.9.5** (which requires Flutter ≥ 3.38); `workmanager`
**0.9.2+1** is the first umbrella version to require it. The umbrella constraint is a caret
range, so the version **resolved** in `pubspec.lock` decides whether the call compiles.
Non-migrated apps work without it.

## Deprecated APIs and multiple scenes

- `UIScreen.main`, `UIApplication.keyWindow` / `windows` and `delegate.window` are deprecated →
  reach the window through `registrar.viewController?.view.window(Scene)` `[OFFICIAL]`.
- *"Flutter doesn't fully support multiple scenes yet"*. The
  `registerSceneLifeCycle(with:)` / `unregisterSceneLifeCycle(with:)` that an earlier version
  of the page recommended were removed from the docs.

## Plugins

- A migrated plugin requires Flutter ≥ 3.38, adopts `FlutterSceneLifeCycleDelegate` and calls
  `registrar.addSceneDelegate(instance)`, keeping `addApplicationDelegate` for non-migrated
  apps `[OFFICIAL]`. The nine-event mapping table and signatures are on the guide page.
- Migrated, per maintainer CHANGELOGs: `local_auth_darwin` 2.0.2, `flutter_appauth` 12.0.0,
  `workmanager_apple` 0.9.5 `[MAINTAINER]`.
- `geolocator_apple` 2.5.0 depends on no app-lifecycle event; `flutter_secure_storage_darwin`
  0.4.3 listens only to protected-data availability, which Flutter forwards to plugins neither
  before nor after UIScene → the migration changes nothing for either (code read, not
  executed).

## False exits

- `enable-uiscene-migration: false` in `pubspec.yaml` **hides the warning**; it migrates
  nothing, and an unmigrated app still fails under Xcode 27.
- Prefixing `_` to the Application Scene Manifest key ("temporary" disable): under Xcode 27 the
  app does not start, and the migrator then treats the app as already migrated (inference from
  the code, not executed).
- On an iOS 27 device or simulator, an unmigrated app makes the tool exit with
  `kUISceneMigrationRequiredError` (present at 3.50.3, absent at 3.44.0).

## Known bugs

State at 2026-12-19/20. Never write "fixed in 3.x" for these.

- **#198447** (3.50 regression: an app linked with the Intune SDK stuck on the launch screen)
  and **#183814** (white screen after a long background stay): open.
- **#195455** (a plugin receives `didFinishLaunchingWithOptions:` twice → crash when launched
  from a notification or a Live Activity): closed by a bot, **no fix** — the 3.50.3 code has
  the same path (code read, not executed). It only affects plugins that do not adopt
  `FlutterSceneLifeCycleDelegate`.
- **#193016** (state restoration lost): closed by the bot; a maintainer sees restoration work
  on the iOS 27 beta, while a user refiled it, open, as **#198812** (3.50.x, worked around with
  a delay in `main.dart`). **Disagreement, not settled.**
