# Local databases — wiring and pitfalls per engine

How to wire, encrypt, migrate and move each local engine to web. It does not carry the choice
between engines (the skill body, *Choosing a local database*) nor `shared_preferences` (the
skill body's key-value section).

Facts dated 2026-12-19/20: drift 2.36.0, sqlite3 3.9.3, hive_ce 2.25.1, objectbox
5.3.2 / 6.0.0-rc.1, isar_community 3.4.1 — re-check at each stable.

- [drift](#drift)
- [Encrypting a drift database](#encrypting-a-drift-database)
- [sqflite](#sqflite)
- [hive_ce](#hive_ce)
- [isar → isar_community](#isar--isar_community)
- [Engines without a web target](#engines-without-a-web-target)
- [Isolates and write cost](#isolates-and-write-cost)
- [Firestore offline](#firestore-offline)
- [When to re-evaluate](#when-to-re-evaluate)

## drift

- **Dependencies** (drift docs, Flutter tab): `drift`, `drift_flutter`, `path_provider`; dev:
  `drift_dev`, `build_runner` `[MAINTAINER]`.
- **No native SQLite dependency since drift 2.32.0.** drift 2.32.0 moved to `sqlite3` 3.x, which
  bundles SQLite through build hooks. Do not write `sqlite3_flutter_libs` or
  `sqlcipher_flutter_libs` (both published `+eol`, *"Not used anymore"*), and remove
  `sqlite3_native_assets` — now part of `package:sqlite3`. On web, take `sqlite3.wasm` from a
  3.x release.
- **Migrations are tooled**: `make-migrations` generates the steps and their tests, with a schema
  check at runtime.
- **Breaking in the 2.35 line**: 2.35.0 removed `PortToChannel` on `dart:html` types → use
  `WebPortToChannel` on `MessagePort` from `package:web`; 2.35.3 made `QueryRow.data` read-only.
- **Web**: `WasmDatabase`, OPFS preferred, IndexedDB fallback, cross-origin isolation for some
  modes. **The same maintainer disagrees with himself**: the `sqlite3/wasm` API calls itself
  *"not production-ready"*, while drift's `WasmStorageImplementation` docs call OPFS *"very
  reliable"* → test the fallback on every target browser.

## Encrypting a drift database

From drift's encryption page at 2.36.0 and `sqlite3` 3.9.3 `hook.md` `[MAINTAINER]`:

```yaml
# pubspec.yaml of the pub WORKSPACE ROOT (or the app's, outside a workspace)
hooks:
  user_defines:
    sqlite3:
      source: sqlite3mc   # SQLite3MultipleCiphers
```

```dart
NativeDatabase.createInBackground(
  myDatabaseFile,
  setup: (rawDb) {
    assert(rawDb.select('PRAGMA cipher;').isNotEmpty); // the cipher build is really loaded
    rawDb.execute("PRAGMA key = 'passphrase';");
  },
);
```

- **Check the cipher at open.** Dart can silently fall back to the system SQLite when native
  assets fail to load (`dart-lang/sdk#65182`); an empty `PRAGMA cipher` means an unencrypted
  database.
- **An existing unencrypted database cannot take `PRAGMA key`.** Migrate in `isolateSetup`:
  `VACUUM INTO` a temporary copy, `PRAGMA rekey` on the copy, then rename.
- **An existing SQLCipher database**: run `PRAGMA cipher = 'sqlcipher'` then `PRAGMA legacy = 4`
  before `PRAGMA key`.
- **Disagreement, transmitted**: the drift page says *"SQLCipher is no longer supported with a
  straightforward setup"*; `sqlite3` 3.9.3's `hook.md` offers a SQLCipher build via
  `source: sqlcipher`. `source: sqlcipher4` exists only in the unpublished 3.9.4.
- **Key handling** — generation, loss, recovery — is not documented anywhere read.

## sqflite

The official SQL pattern pairs `sqflite` with `sqflite_common_ffi` for mobile and desktop; web
goes through `sqflite_common_ffi_web`, which the page calls *"experimental"* `[OFFICIAL]`.
Migrations are manual (`onUpgrade` / `onDowngrade`).

## hive_ce

`IsolatedHive` for isolate access; Flutter web compiled to Wasm is supported. The README:
*"Writes are readable immediately, but a write can be lost if the process is killed before its
future completes. On the VM, `flush()` waits for pending writes and flushes them to disk."* →
await the write's future; call `flush()` on the VM for a write that must survive (deduced from
that text; it says nothing about web).

## isar → isar_community

- The only breaking change of the fork (3.2.0-dev.1) is the **rename**: `isar_community`,
  `isar_community_flutter_libs`, `isar_community_generator` — rename the imports and regenerate.
  `isar_community` ≥ 3.3.2 requires Dart ≥ 3.9.0.
- 16 KB page support also arrived in 3.2.0-dev.1.
- On-disk format compatibility with an `isar` 3.1.0+1 database: not documented — the skill
  body's box.

## Engines without a web target

ObjectBox (registry, FAQ, issue objectbox-dart #185 open since 2021) and `isar_community`
(registry) have no web target → put a substitute engine behind the Repository for web.
ObjectBox announces no at-rest encryption → encrypt values app-side before writing, which limits
what queries can do (issue #221, contributor reply).

## Isolates and write cost

`[PRACTITIONER, Low]` — nothing here is quoted verbatim from a maintainer.

- `IsolatedHive` is slower than Hive.
- ObjectBox reopens the store per isolate (`Store.fromReference`, third-party blog); the 6.0
  line's changelog deprecates `Store.fromReference` in favour of `Store.attach` `[MAINTAINER]`.
- `drift_sqflite` does not support isolates.
- ObjectBox is slow on single writes and fast in batches — one source, a competing maintainer's
  benchmark, macOS only; the likely motive is one commit per transaction → **group writes in a
  transaction**. No figures descend.

## Firestore offline

`[OFFICIAL]`, from the *Persist data with Cloud Firestore* recipe (2026-12-08):

- Offline persistence is **on by default on Android and Apple, off on web** — enable it with
  `Settings(persistenceEnabled: true)` before any read or write.
- A write's `Future` completes only when the server confirms it → do not block the UI on its
  `await` when users may be offline.
- Desktop is *"beta support for macOS and Windows (local development only)"* — not a production
  desktop target.

## When to re-evaluate

`[PRACTITIONER]` thresholds, not facts: at ObjectBox 6.0 stable, when a `sqlite3` release ships
`sqlcipher4`, and at a doctrine revision of the official choice guide.
