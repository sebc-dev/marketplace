# Serialisation — choosing a generator, and running build_runner

The arbitration between the three generators, and the `build_runner` mechanics. The rule that
decides *whether* to generate at all — macros are cancelled, generation goes through
`build_runner` — stays in the skill body, because it is what stops an agent producing code that
cannot compile.

<choosing>
## Choosing a serialisation generator

All three run through `build_runner`; they differ in what they handle without a fight.

| Generator | Fits |
|---|---|
| `json_serializable` | Plain DTOs. The smallest tool, and enough for most payloads. 6.15.0 keeps declaring-field order in `toJson` (#1599); reading primary-constructor declaring parameters is a third-party observation, no changelog line says so. 7.0.0 is in preparation (not published) |
| `freezed` + `json_serializable` | Immutable models with unions and `copyWith`. Since **freezed 3.0** the mixed mode requires `sealed class`, which introduced friction with `json_serializable` on **generic** classes (rrousselGit/freezed #1213 — resolution status `[VERIFY per version]`). **freezed 4.x** (4.0.3, 2026-10-17): 4.0.0 is required for a package on language 3.13 (no `final` in constructor parameters — so `@unfreezed` can no longer define immutable fields); 4.0.1 drops the need for `@overrides`. A class written with a Dart **primary constructor** is a *classic class* for Freezed: it generates `copyWith`/`toString`/`==`/`hashCode` but **no JSON** — add `@JsonSerializable()` and write `fromJson`/`toJson` delegating to the generated functions (README; maintainer: *"Getters and Jason should work"* — a declaration, no test read) |
| `dart_mappable` | Polymorphism, generics and inheritance handled natively, which is where the freezed + json_serializable pairing struggles |

Do not pin `build_runner` 2.17.0 (retracted).

**Polymorphic payloads need a discriminator key** in the JSON itself — a `type` field the
generator maps to a subtype. Without one, no generator can decide which class to build, and the
failure lands at runtime on the first payload of the wrong shape.

**Treat an external API's nullability as untrusted.** A field the contract says is non-null will
one day arrive null, and a non-nullable Dart field then throws inside the generated parser,
where the stack trace points at generated code rather than the payload. Parse defensively and
map to the domain type after.
</choosing>

<build_runner>
## build_runner, practically

| Command | Use |
|---|---|
| `dart run build_runner build --delete-conflicting-outputs` | One-off, and in CI |
| `dart run build_runner watch --delete-conflicting-outputs` | While actively editing models |

`--delete-conflicting-outputs` is not optional in practice — omitting it is the recurring
blocking error, raised whenever a previous output no longer matches. Generation also costs real
startup time on a large project, which is the argument for writing `fromJson`/`toJson` by hand
on a handful of small models rather than adopting a generator for them.
</build_runner>
