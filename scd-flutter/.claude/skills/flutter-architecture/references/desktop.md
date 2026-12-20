# Desktop targets — governance, engine, windowing, packaging

Carries the desktop state of Flutter: governance, engine and platform floors, multi-window,
windowing and tray packages, menus, files, and packaging, signing and updating on Windows,
macOS and Linux. It does not carry Android/iOS signing (the `flutter-build-release` skill)
nor how a pointer is detected and handled (the `flutter-ui-interaction` skill).

Facts dated 2026-12-19/20 against Flutter 3.50.3 / Dart 3.14.x — re-check at each stable.
The authoritative corpus is thin here; what has no source is said, not filled by inference.

- [Governance](#governance)
- [Engine and platform floors](#engine-and-platform-floors)
- [Multi-window](#multi-window)
- [Windowing and tray packages](#windowing-and-tray-packages)
- [Native menus and files](#native-menus-and-files)
- [Packaging and updates](#packaging-and-updates)

## Governance

**[OFFICIAL]** The 3.44 blog names Canonical *"lead maintainer and Strategic Steward for
Flutter Desktop"*, leading the roadmap and the three embedders, as a "first step". Written
limit: no Canonical announcement of that role was found; Canonical's last Flutter post dates
from January 2025, and `flutter/flutter`'s triage README still defines `team-linux`,
`team-macos`, `team-windows` without Canonical. Context only — no code decision depends on it.

## Engine and platform floors

- **Impeller is the default on macOS, Linux and Windows since 3.47** `[OFFICIAL]`; the
  per-platform opt-out and the engine detail belong to the `flutter-runtime` skill. Windows
  defaults to OpenGL ES 3 and accepts non-ASCII paths in 3.50 — 3.50 release post only.
- **macOS 12 minimum since 3.47** (PR #188520; `MACOSX_DEPLOYMENT_TARGET` 12.0 at 3.50.3).
- **Intel Macs are on their way out:** macOS 27 requires Apple Silicon. `flutter config
  --enable-macos-arm64-only` (or `FLUTTER_MACOS_ARM64_ONLY=true` in CI, without touching the
  global config) builds arm64-only binaries in release **and** profile; debug stays on the
  host architecture. Available on stable, off by default, announced to become the default.
  With Xcode ≥ 27 the tool warns *"Xcode 27 no longer requires macOS binaries to support the
  x86_64 architecture…"*; the build errors if `arm64` is in `EXCLUDED_ARCHS`.

## Multi-window

**Not usable in a stable app.** At 3.50.3 the framework's windowing API is internal
(`[RE-CHECK each release]`), and each file starts with:

> *"Do not import this file in production applications or packages published to pub.dev.
> Flutter will make breaking changes to this file, even in patch versions."*

- The API is `@internal` and throws `UnsupportedError` when `isWindowingEnabled` is false;
  the `enable-windowing` tool flag is available on `master` only.
- Its shape changes every release (`RegularWindow*` → `Window*`, `sizedToContent` →
  `shrinkWrap` in 3.50; `WindowManager` moved out of `WidgetsApp`; per-type widgets removed on
  `master`, #196002) → class names are at most a dated illustration, never a recipe.
- No absolute-position API, by design. Windows, macOS and Linux only; web returns `null`.
  Satellite windows: Windows at 3.50.3, macOS on `master`, not Linux.
- The 2026-08-24 blog: all windows share **one** widget tree (Riverpod and Bloc work as they
  are), and the example uses `runWidget` instead of `runApp`. The same post names widgets
  since removed — read it for status only.
- **Never generate** the stable-channel activation `isWindowingEnabled = true` that
  `nativeapi_flutter` documents: the framework forbids it on its own object (*"Do not use this
  API"*), and nothing executed settles whether it works.

Third-party options `[MAINTAINER]`: `window_manager` 0.7.2 exposes
`package:window_manager/windowing.dart` (re-exports the `nativeapi_flutter` bridge to
Flutter's window controllers); `desktop_multi_window` 0.3.1 defines its **own**
`WindowController`, same name as the framework's — check which one an import resolves;
`window_manager_plus` 1.0.5 (2024, unverified uploader) has no Linux support.

## Windowing and tray packages

`window_manager` 0.7.2 / `tray_manager` 0.9.2 (READMEs at tags `v0.7.2`, `v0.9.2`)
`[MAINTAINER]`:

- Both require **Flutter ≥ 3.50 / Dart ^3.14** — an app on 3.47 cannot take them.
- Rebuilt on `nativeapi` (`^0.6.3`); no native setup left (`MainFlutterWindow.swift`,
  `my_application.cc`, Windows runner). Linux build machines need `libgtk-3-dev libx11-dev
  libxi-dev`; `libayatana-appindicator3-dev` is no longer needed. macOS 10.15 is the
  package's floor (the Flutter template is at 12).
- The 0.5.x API lives in `package:…/legacy.dart`, entirely `@Deprecated`, *"will be removed
  in a later release"* (no version announced). `window_manager` 0.5.x is *"no longer
  maintained"* (maintainer, 2026-09-21). Write new code against the native API.

Moving from 0.5.x to the native API — the minimum to get right:

| 0.5.x (`legacy.dart`) | Native API |
|---|---|
| `windowManager` | `WindowManager.instance.getCurrent()!` (also `get(id)`, `getAll()`) |
| `await windowManager.setSize(size)` | `window.setSize(size.toNative(), animate)` — setters are **synchronous**, no `await` |
| Flutter `Size`/`Offset`/`Rect`/`Color` | `toNative()` in; `toSize()`, `toOffset()`, `toRect()`, `toColor()` out (nativeapi types are not exported) |
| `setPreventClose(true)` + `onWindowClose` | `window.addListener` on `WindowCloseRequestedEvent`, then `event.request.cancel()` — close requests reach only that window's listeners |
| `setAsFrameless()` | `window.setFrameless(true)` |
| `getId()` | `window.id` for lookups and events; `window.nativeNumber` (macOS) / `window.nativeObject` (Windows) for interop |
| `calcWindowPosition` | `DisplayManager.instance` (`getPrimary()`, each `Display`'s `workArea`) |
| `waitUntilReadyToShow`, `ensureInitialized`, `getDevicePixelRatio` | **no counterpart**: set the properties, then `window.show()` |

Behaviour differences: `grabKeyboard()` works on X11 only (false under Wayland);
`popUpWindowMenu()` does nothing on macOS; `screen_retriever` and `path` are no longer
dependencies.

Tray (`tray_manager` 0.9.2):

- The context-menu trigger defaults to `none` — setting a menu alone does not open it; call
  `setContextMenuTrigger(ContextMenuTrigger.rightClicked)` (the `legacy.dart` bridge enables
  the Linux trigger inside `setContextMenu()`).
- **Linux reports no tray-icon clicks at all**; the panel opens the menu itself.
- Keep a reference to every `TrayIcon`: a garbage-collected wrapper releases its handle and
  the icon disappears.
- `MenuItem.checkbox` → `MenuItemType.checkbox` + `item.state`; a click does not toggle it —
  set it in the click listener.
- GNOME shows the icon only with the AppIndicator extension (Ubuntu ships it enabled).
- 0.8+ compiles on web but every call throws → guard with `kIsWeb`.

`window_manager` #597 (0.6.0 AOT failure on iOS/Android, *"Class with illegal cid"*) is
fixed in `nativeapi` 0.6.0, which 0.7.2 already pulls → **no `dependency_overrides`**, except
for an app pinned on `window_manager` 0.6.0.

`flutter_acrylic` (v1.1.4 of 2024-06-11 — ~2 years without a release, unverified uploader,
treat as poorly maintained).

## Native menus and files

**Native menus**: `PlatformMenuBar` renders through native APIs, but *"Flutter only includes
support for macOS out of the box, but support for other platforms may be provided via
plugins that set `WidgetsBinding.platformMenuDelegate`"*. It is *"especially useful on
macOS, where a system menu is a required part of every application"*. Confirmed limitation
(#162566): `PlatformMenuBar` **wipes the default macOS menus** and does not expose every
system menu. Conversely `MenuBar`/`MenuAnchor` (Material) render a **Flutter-drawn** menu,
available on every platform. Confidence: High (macOS), Low (native Windows/Linux).

**File system**: `path_provider` (flutter.dev, **Flutter Favorite**) supports
Android/iOS/Linux/macOS/Windows — **no Web declared**; 2.1.7 (2026-12-17) requires Flutter
≥ 3.47. Its README warns *"Not all methods are supported on all platforms"* (e.g.
`getDownloadsDirectory()`). `file_selector` (flutter.dev, still v1.1.0 of 2025-11-21 on
2026-12-19) covers all six platforms.

## Packaging and updates

**Tools** `[MAINTAINER]`, registry and repositories read 2026-12-19/20:

- `flutter_distributor` is discontinued → **`fastforge`**. `fastforge` 0.7.x is a Rust
  binary **outside pub.dev** (v0.7.4 on 2026-12-20; pub.dev stays on 0.6.14, the historical
  Dart CLI), installed by `curl -fsSL https://fastforge.dev/install.sh | sh` (pin with
  `FASTFORGE_VERSION="0.7.0"`), configured under `.fastforge/` (`fastforge workflow run …`;
  in CI `fastforge --no-version-check package …`). `distribute_options.yaml` is *legacy,
  kept for compatibility* — not "deprecated".
- Makers: Linux AppImage/DEB/RPM/Pacman/Flatpak/Nix/ZIP/tar.gz, macOS DMG/PKG/ZIP/tar.gz,
  Windows EXE/MSIX/ZIP/tar.gz — **no Snap maker**. The Flatpak maker starts from the prebuilt
  Flutter output, so its bundle is **not receivable on Flathub**.
- `contextual_menu` is discontinued → `nativeapi`. `system_tray` is abandoned (last release
  2023-04-19, `sdk <3.0.0`).
- `auto_updater` 2.0.0 (2026-12-14): the app adds `auto_updater_sparkle` (macOS) and/or
  `auto_updater_winsparkle` (Windows) itself; Flutter 3.50 / Dart 3.14 minimum; still no
  Linux. That nothing runs without them is inferred from `platforms: {}`, not executed.
  `desktop_updater` 3.2.14 (three OSes) is a single-source alternative with no production
  report.
- `msix`: still v3.18.0 (2026-06-27) on 2026-12-19, **Flutter Favorite**, the de facto MSIX
  tool — a personal repository with 67 open issues.

**macOS**: builds are signed and **App Sandbox**-sandboxed by default. Configure
**entitlements** in `macos/Runner/*.entitlements` — e.g. `com.apple.security.network.client`
for network access, without which every network call fails (`SocketException: Operation not
permitted`, #63716). Confirmed trap (`flutter_secure_storage` #686): a signed+notarised app
can lose keychain access without the right entitlements. Outside the Mac App Store, Apple's
notary service requires `[OFFICIAL]` a **Developer ID** certificate, **Hardened Runtime**, a
**secure timestamp**, no `com.apple.security.get-task-allow`, and **`notarytool`** (not
`altool`). Flutter's macOS deployment page does not mention notarisation; only
`platform-integration/macos/building` does. The `dmg` package 0.1.10 (2026-05-04,
`lamnhan.dev`) chains signing (`--options runtime`, `--timestamp`), DMG, `xcrun notarytool
submit … --keychain-profile` and stapling, and needs Python 3 + `dmgbuild` — single
maintainer, low adoption: **an option, not a standard**.

**Windows** `[OFFICIAL]` (Microsoft Learn, Flutter docs):

- Outside the Store, sign with a certificate from a Microsoft Trusted Root Program CA, and the
  app manages its own updates. MSIX through the Store: free signing, the OS checks updates
  every 24 h. Many Windows features need package identity (full MSIX or *sparse* packaging
  with external location); no Flutter page mentions it.
- The docs recommend `msix` — *"The easiest way to create an MSIX distribution for a Flutter
  project is to use the msix pub package."* A `.pfx` signature is required for private
  deployment/testing; the Microsoft Store signs automatically. Win32/COM/WinRT is reachable
  through `dart:ffi` (C ABI).
- Zip or installer distribution (Inno Setup, WiX): ship the Visual C++ redistributables; the
  *application-local* option copies `msvcp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`
  next to the exe (`platform-integration/windows/building`; absent from `deployment/windows`).
  What `msix` or `fastforge` do with these DLLs is not established.

**Linux**:

- The official docs detail **Snap/snapcraft only** (`snapcraft.yaml`, `gnome` extension,
  confinement, Snap Store channels); other formats are delegated to third-party tools —
  **fastforge** and **flatpak-flutter**. There is **no official guide** for
  AppImage/.deb/.rpm/Flatpak.
- Snap `[OFFICIAL]` (Snapcraft): the `flutter-*` extensions work only on core18 with
  Snapcraft ≤ 7; above that, `plugin: flutter` + `extensions: [gnome]` (the Flutter docs'
  template is core22). Under strict confinement, libsecret access for
  `flutter_secure_storage` needs a connection Canonical reportedly usually refuses — a single
  maintainer report, not a rule.
- **Flathub** `[OFFICIAL]`: builds run offline, from source, with no prebuilt binary. Its
  *Generative AI policy* (`docs.flathub.org/docs/for-app-authors/requirements`, commit
  2026-11-21): *"Flathub manifests must not contain AI-generated or AI-assisted content.
  Disclosure does not exempt manifests from this restriction."* AI-generated code,
  documentation or packaging must be disclosed, and *"AI tools or agents must not open or
  automate Flathub submission pull requests, or generate their commit messages, descriptions,
  review comments, or replies."* → **an agent does not write the Flathub manifest and does
  not open the submission PR**; it says so to the human.
