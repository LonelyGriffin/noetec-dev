# Dependency injection

Noetec uses `get_it` as the container plus its companion packages. Rationale:
[decisions-rationale.md](decisions-rationale.md#get_it-di-ecosystem).

| Package | Role |
|---|---|
| `get_it` | DI container |
| `listen_it` | Reactive state: `ValueNotifier`, `ListNotifier`, `MapNotifier` owned by systems |
| `watch_it` | Reactive views: `WatchingWidget` subscribes to specific notifiers |
| `command_it` | Commands: reactive wrappers around sync/async functions (`.isRunning`, `.errors`, `.value`), invoked via `command.run(param)` |

Bloc, Riverpod, and Provider are deliberately not used.

## Single wiring point

`repositories/noetec/lib/app/configure_di.dart` is the only place dependencies
are wired. `configureDI()` registers singletons on `GetIt.instance` in
dependency order (services first, then systems that depend on them). Startup:
`main.dart` → `configureDI()` → `VaultSystem.init()` → `runApp`.

## Conventions

- Services are `abstract interface class IXxxService` with an `XxxServiceImpl` in the same file (`lib/service/`).
- Systems are concrete classes (not behind interfaces) and receive dependencies as **constructor parameters**, never through a global lookup.
- Only widgets look things up (`di<X>()`, `watchValue`).
- The pure-Dart storage engine gets its capabilities through ports (`storage_ports.dart`), not through get_it.

## Test injection

`configureDI({IFileSystemService? fileSystem, ISettingsService? settings, ISecureKeyStore? secureKeyStore})`
accepts fakes for those three services; the rest of the graph stays real.

## Trade-offs to remember

Unidirectional discipline is conventional (review and structure), not enforced
by the framework, and wiring errors surface at lookup time rather than compile
time.
