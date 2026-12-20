# State mechanisms, dependency injection and canonical patterns

Source levels: **[PRESCRIPTION]** explicit rule of the official guide ·
**[COMPASS]** convention applied in the reference app · **[MAINTAINER]** package
maintainer position · **[PRACTITIONER]** recognised practitioner opinion ·
**[PRACTICE]** widespread but unnormed · **[OFFICIAL]** framework code, API docs or
release notes · **[NOT DOCUMENTED]** no source settles it.

- [The guide does not pick a winner](#the-guide-does-not-pick-a-winner)
- [Canonical ViewModel](#canonical-viewmodel)
- [`Result` — error handling across the layer boundary](#result--error-handling-across-the-layer-boundary)
- [`Command` — loading state without ad-hoc booleans](#command--loading-state-without-ad-hoc-booleans)
- [Dependency injection](#dependency-injection)
- [Widget composition and the presentation boundary](#widget-composition-and-the-presentation-boundary)
- [Routing](#routing)
- [Positioning secondary sources](#positioning-secondary-sources)
- [What would change these recommendations](#what-would-change-these-recommendations)

## The guide does not pick a winner

**[PRESCRIPTION, High]** The Recommendations page classes `ChangeNotifier`/`Listenables`
as *Conditional*, not *Strongly recommend*: *"The ChangeNotifier API is part of the
Flutter SDK… There are many options to handle state-management, and ultimately the
decision comes down to personal preference."* The case study says the UI *"leans heavily
on view models and ChangeNotifier, but it could've easily been written with streams, or
with other libraries such as riverpod, flutter_bloc, and signals."* The options page now
names **no** community package and points to pub.dev's `#state-management` topic (already
its form on 2026-05-05).

The Flutter team's agent skill that designated `ChangeNotifier` + `provider` and *"STOP AND
ASK THE USER"* (`flutter-state-management`) existed in that form only 2026-03-03 → 2026-03-12
and was removed on 2026-04-21 as experimental; the skill in force
(`flutter-apply-architecture-best-practices`) designates no default (`ChangeNotifier` or
`Listenable`; `provider` or `get_it`). It does not lift the silence above.

**`ChangeNotifier` now lives in `package:listen`** **[OFFICIAL, High]** (framework code at
3.50.3). Since Flutter **3.50.0**, `ChangeNotifier`, `ValueNotifier`, `Listenable` and
`ValueListenable` are defined in `package:listen` (publisher flutter.dev, pure Dart, only
dependency `meta`) and re-exported by `foundation.dart` — no `@Deprecated`, zero code change
for existing imports (PR #189111); it is not listed as a breaking change. The guide still
calls the API *"part of the Flutter SDK"* while the API docs list it under `package:listen`
and their samples `import 'package:listen/listen.dart'` — two official texts, both stated as
they are. API URLs: `api.flutter.dev/flutter/package-listen_listen/…` (the old
`foundation/…` URLs answer 301 there).

**Importing `package:listen` directly** (a ViewModel or Domain file in pure Dart) — executed
2026-12-20, Flutter 3.50.3, Linux, analysis only: the analyzer reports no `ambiguous_import`
even when the file also imports `foundation.dart` (it resolves `VoidCallback` to `listen`'s
typedef and reports `foundation.dart` as `unnecessary_import`); declare `listen: ^1.0.1` as a
direct dependency, otherwise `depend_on_referenced_packages` fires; a file with no Flutter
import can `extend ChangeNotifier`. Not established: behaviour under Flutter < 3.50, analysis
in a package with no `flutter` dependency, and a `package:test` run (not executed). Never
write `^1.0.0`: 1.0.0 (2026-03-04) is an earlier publication with a different description
and an unknown API.

> **[NOT DOCUMENTED]** As of 2026-12-20, no flutter.dev source says whether an app should
> import `package:listen` directly; the Flutter team publishes it as a pure-Dart package and uses it
> in API samples, but its written goal is that existing apps change nothing — a direct import
> is a project choice, not an official recommendation.

The table below states trade-offs. It does not name a winner.

| Approach | Mental model | Guide-compatible | Maintenance (registry, 2026-12-19) | Choose when | Avoid when |
|---|---|---|---|---|---|
| **`StatefulWidget`/`setState`** | Ephemeral state local to a widget, rebuilt via `setState` | Yes — recommended for ephemeral state; not a ViewModel replacement | Flutter SDK core | Purely local, disposable state: form field, animation, active tab | State shared across widgets; business logic; state that must survive a configuration change |
| **`ChangeNotifier` + `ListenableBuilder`** | Observable object calling `notifyListeners()`; widgets listen | Yes — Compass's choice, the MVVM base of the guide | Flutter SDK (`package:listen` since 3.50); `provider` 6.1.6 | ViewModels and repositories in the official architecture; teams staying close to the SDK | Fine-grained notification (O(N) dispatch, documented by provider's maintainer); very large reactive state graphs |
| **`ValueNotifier`/`ValueListenableBuilder`** | Single-value `ChangeNotifier` | Yes — useful for one atomic field in a ViewModel | Flutter SDK | One observable field (counter, flag) | Composite multi-field state |
| **`InheritedWidget`/`InheritedModel`** | Downward propagation through the tree; the basis of `provider` | Yes — the underlying low-level mechanism | Flutter SDK | Writing a DI/state abstraction; understanding `provider` | Day-to-day direct use — verbose and error-prone; prefer `provider` |
| **`provider`** | Wrapper over InheritedWidget: DI + exposing Listenables | Yes — **the guide's DI recommendation** | Maintained (rrousselGit) | DI in the official architecture; exposing ViewModels/repositories | Very fine-grained reactivity, or state living outside the tree |
| **`riverpod`/`flutter_riverpod`** | Compile-safe global providers, no `BuildContext`, built-in cache/async | Yes — named explicitly as viable | 3.5.0 (dash-overflow.net); depends on `listen` since 3.4.0 (`provider.listenable`) | Complex app state, async data with loading/error, testability without widgets | Small apps where ChangeNotifier suffices; a team wanting to stay 100% SDK |
| **`flutter_bloc` (BLoC/Cubit)** | Events → states over streams; strict unidirectional flow | Yes — named explicitly as viable | `bloc` 9.2.3 / `flutter_bloc` 9.1.4, **Flutter Favorite** — the BLoC family requires Dart `^3.14.0` | Enterprise apps, complex event logic, auditable state transitions | Small/CRUD apps — disproportionate boilerplate |

Dart `^3.14.0` maps to Flutter 3.50 through the 3.50 release post only; the framework's own
`pubspec.yaml` declares `^3.13.0-0`. Likes and downloads measure presence in dependency
graphs (`flutter_bloc` pulls `provider`, the framework pulls `listen`), not an architecture
choice; Flutter's Q2 2026 survey asks nothing about state management. `signals` 7.1.0: no
release and no library code on `main` since 2026-05-29, the owner still answers issues, open
compatibility issues with `material.dart` (#505) and the analyzer (#509, #510) — a risk, not
an abandonment (`isDiscontinued: false`, Compass still names it).

### The three competing positions, stated honestly

- **H1 — "stay close to the SDK"** **[COMPASS, High]**: ChangeNotifier + provider. The
  reference app's choice, minimal learning curve, no heavy dependency. Acknowledged limit,
  from provider's own maintainer: O(N) dispatch.
- **H2 — "compile safety and async first"** **[MAINTAINER/PRACTITIONER, Medium]**:
  Riverpod. Compile-time safety, independence from `BuildContext`, native loading/error
  handling. Limit: a different paradigm from classic MVVM, to be reconciled with
  ViewModels.
- **H3 — "event rigour at scale"** **[MAINTAINER, Medium]**: BLoC. Strict separation,
  testability, unidirectional flow enforced by construction. Limit: boilerplate.

The guide arbitrates between them only through Compass's implementation choice (H1), while
explicitly validating H2 and H3.

### Migration thresholds

Do not impose Riverpod or BLoC on an existing project that works. Switch to **Riverpod**
when you need compile safety, async caching and independence from `BuildContext`. Switch
to **BLoC** when you have complex event logic, audit/traceability requirements, or a large
team.

Very Good Ventures (2026), a practitioner position, not an official one: *"flutter_bloc
remains our pick. It gives you predictable state with the BLoC pattern, a clean split
between UI and business logic, and strong testability."*

### Riverpod 3 specifics

**[MAINTAINER, High]** — `riverpod` / `flutter_riverpod` 3.5.0 (2026-11-06).

- **Code generation:** *"Only if you already use code-generation for other things"* —
  macros were cancelled and generation is *"still fairly slow"*.
- **Mutations work without generation:** `final addTodo = Mutation<Todo>();` from
  `package:riverpod/experimental/mutation.dart`, run with `addTodo.run(ref, (tsx) async { … })`
  against a hand-written `NotifierProvider`. But *"Mutations are experimental, and the API may
  change in a breaking way without a major version bump."*
- **`ChangeNotifierProvider` is "legacy":** `import 'package:flutter_riverpod/legacy.dart'`
  (or `hooks_riverpod/legacy.dart`). Two maintainer texts disagree: the migration guide also
  lists `package:riverpod/legacy.dart`, which at 3.5.0 does not export
  `ChangeNotifierProvider`. Since 3.3.0, `ChangeNotifierProvider(disposeNotifier: false)`
  eases migrating from `provider` when a `ChangeNotifier` is shared between providers.
- **3.5.0:** `Ref.exists` deprecated → `provider.exists` (listenable); `provider.future`
  completes with `ProviderDisposedException` instead of a `StateError` when disposed before a
  value; DevTools keep no provider history by default (opt in with
  `debugTrackProviderHistory = true` from `package:riverpod/misc.dart`).
- `riverpod_lint` 3.1.9 requires Dart 3.13.

> **[NOT DOCUMENTED]** As of 2026-12-20 Riverpod does not document primary constructors on a
> `@riverpod` class; keep the classic `class X extends _$X` without a header, and check
> `riverpod_generator`'s changelog before adopting one.

## Canonical ViewModel

**[COMPASS, High]** The ViewModel extends `ChangeNotifier`, exposes public getters, and
calls `notifyListeners()` in a `finally` after loading data through a `switch` on the
`Result`.

```dart
class HomeViewModel extends ChangeNotifier {
  HomeViewModel({required BookingRepository bookingRepository})
      : _bookingRepository = bookingRepository {
    load = Command0(_load)..execute();
  }

  final BookingRepository _bookingRepository;
  late final Command0 load;

  List<BookingSummary> _bookings = [];
  List<BookingSummary> get bookings => _bookings;

  Future<Result<void>> _load() async {
    try {
      final result = await _bookingRepository.getBookingsList();
      switch (result) {
        case Ok<List<BookingSummary>>():
          _bookings = result.value;
        case Error<List<BookingSummary>>():
          // surface the error through the command
      }
      return result;
    } finally {
      notifyListeners();
    }
  }
}
```

## `Result` — error handling across the layer boundary

**[PRESCRIPTION design-patterns/result, High]** A repository returns `Future<Result<T>>`;
it catches exceptions rather than letting them cross the boundary.

```dart
sealed class Result<T> {
  const Result();
  const factory Result.ok(T value) = Ok._;
  const factory Result.error(Exception error) = Error._;
}
final class Ok<T> extends Result<T> {
  const Ok._(this.value);
  final T value;
}
final class Error<T> extends Result<T> {
  const Error._(this.error);
  final Exception error;
}
```

```dart
Future<Result<void>> delete(int id) async {
  try {
    return _apiClient.deleteBooking(id);
  } on Exception catch (e) {
    return Result.error(e);
  }
}
```

Because `Result` is `sealed`, the ViewModel's `switch` is exhaustive — adding a variant
breaks the build rather than silently falling through. See the `dart-idioms` skill for the
exhaustiveness rules.

## `Command` — loading state without ad-hoc booleans

**[PRESCRIPTION design-patterns/command, High]** A `Command` wraps a method and exposes
`running`, `completed`, `error`. `Command0` takes no argument, `Command1` takes one. The
ViewModel exposes commands; the View listens to their state.

```dart
ListenableBuilder(
  listenable: widget.viewModel.load,
  builder: (context, child) {
    if (widget.viewModel.load.running) {
      return const Center(child: CircularProgressIndicator());
    }
    // …render the data
  },
)
```

Classed *Recommend*, not *Strongly recommend* — the pattern is endorsed, not mandatory.

The Compass `ui-layer` page replaced `flutter_command` with its successor **`command_it`**
and demoted it from *Package recommendation* to *Package option* (commit `98af675a`).
`command_it` 10.0.0 (2026-12-13) is pure Dart on `listen ^1.0.1`; `CommandBuilder` moved to
`command_it_flutter`; its changelog requires Flutter 3.50+ (older apps stay on `^9.5.2`) —
by the changelog only: its `pubspec.yaml` carries no `flutter` constraint, so `pub get` on
Flutter < 3.50 does not stop it, and the announced type mismatch was not reproduced.

## Dependency injection

**[PRESCRIPTION, High]** *"Dependency injection prevents your app from having globally
accessible objects, which makes your code less error prone. We recommend you use the
provider package to handle dependency injection."*

```dart
runApp(
  MultiProvider(
    providers: [
      Provider(create: (context) => AuthApiClient()),
      Provider(create: (context) => ApiClient()),
      Provider(create: (context) => SharedPreferencesService()),
      ChangeNotifierProvider(
        create: (context) => AuthRepositoryRemote(
          authApiClient: context.read(),
          apiClient: context.read(),
          sharedPreferencesService: context.read(),
        ) as AuthRepository,
      ),
      Provider(create: (context) => DestinationRepositoryRemote(
        apiClient: context.read(),
      ) as DestinationRepository),
    ],
    child: const MainApp(),
  ),
);
```

Conventions visible in that snippet **[COMPASS, High]**:

- Repositories are cast to their **abstract interface** (`as AuthRepository`) — this is
  what lets development, staging and production implementations be swapped.
- A repository holding session state is exposed via `ChangeNotifierProvider`; stateless
  ones via plain `Provider`.
- Dependencies are resolved with `context.read()`.
- Services and repositories live at the **top** of the tree, so their lifetime is the app.
  ViewModels are typically instantiated at feature/route level.

**Alternative** **[MAINTAINER, High]**: `get_it` (escamoteur/flutter_it) — O(1) access
without `BuildContext`, nested scopes. Compatible with the official architecture but not
the guide's default, which prefers injection through the tree.

**`BuildContext` coupling trap** **[PRESCRIPTION/PRACTICE, High]**: never store or leak a
`BuildContext` into the Data or Domain layers — those layers must not know Flutter exists.
`context.read()` belongs only at the wiring point (provider creation or `build`).
Documented anti-pattern: instantiating a ViewModel inside `build()`
(`final vm = MyViewModel()`), which recreates it on every rebuild.

## Widget composition and the presentation boundary

- **Widgets, not `_buildXxx()` methods** **[PRACTITIONER, Medium]**: extract a widget
  *class* rather than a method returning a `Widget`, to get rebuild boundaries and `const`.
  The guide asks for *"reusable, lean widgets that hold as little logic as possible."*
- **`StatefulWidget` is for ephemeral state only** **[PRESCRIPTION, High]**: animation
  controllers, pre-render loading kick-off. Feature state goes to an externalised ViewModel.
- **The boundary runs through the ViewModel** **[PRESCRIPTION, High]**: the View presents
  and delegates; the ViewModel holds presentation logic (data → UI state); pure business
  logic lives in Repositories (and use-cases if a Domain layer exists).

## Routing

**[PRESCRIPTION, High]** `go_router` is *Recommend*: *"Go_router is the preferred way to
write 90% of Flutter applications. There are some specific use-cases that go_router
doesn't solve…"* The package is **feature-complete** — verbatim from pub.dev: *"This
package is considered feature-complete. The Flutter team's primary focus will be on
addressing bug fixes and ensuring stability."* Route configuration lives in a dedicated
`routing/` folder. Simple routing logic is tolerated in a View; routing is a cross-cutting
concern, never a Data-layer responsibility.

`go_router` 18.0.0 (2026-08-24) migrates to `material_ui`/`cupertino_ui` (minimum Flutter
3.44 / Dart 3.12); 18.2.1 documents that a `GoRouter` is created **once**, never inside
`build`. The effective Flutter floor of 18.x through its `material_ui` dependency was not read.

## Positioning secondary sources

**Code With Andrea** (Andrea Bizzotto, GDE) **[PRACTITIONER, Medium]**: the Riverpod
architecture series and the *feature-first vs layer-first* debate date from **2022–2023**,
therefore **predate** the official MVVM guide. Divergences to flag: (1) a 4-layer
reference architecture (data, domain, application, presentation) with *controller* rather
than *ViewModel*; (2) Riverpod promoted as the foundation, where Compass uses
ChangeNotifier + provider. Convergences: Repository pattern, layer separation,
immutability, dependency injection. Cross-reference it with the guide; do not merge it in.

**`GetX`** is flagged by 2026 practitioner sources as risky (single maintainer, technical
debt) — **[PRACTITIONER, Low]**, not confirmed by the official guide.

## What would change these recommendations

- The official guide promoting `ChangeNotifier` from *Conditional* to *Strongly
  recommend*, or naming a default state package.
- Compass migrating its own state mechanism.
- A maintenance change on `provider` or `go_router` — re-check pub.dev status
  periodically. Minor version numbers are deliberately not pinned here.
