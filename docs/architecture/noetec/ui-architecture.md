# UI architecture

Noetec uses a Flux-inspired **unidirectional data flow**. Rationale and
rejected alternatives: [decisions-rationale.md](decisions-rationale.md#unidirectional-data-flow).

## The loop

1. A user action occurs in the View.
2. The View calls `command.run(param)` on a `Command` (from `command_it`) owned by a system.
3. The command's private handler (e.g. `_createVault`, `_openVault`) performs domain work on entities.
4. The handler updates the system's reactive state (notifiers).
5. A `WatchingWidget` observing those notifiers rebuilds.

```mermaid
flowchart LR
    V[View<br/>WatchingWidget] -- "1. user action" --> C[Command<br/>command_it]
    C -- "2. command.run(param)" --> H[Handler<br/>in a system]
    H -- "3. mutates" --> E[Entities / state]
    E --> N[Notifiers<br/>CustomValueNotifier,<br/>ListNotifier, ValueNotifier]
    N -- "4. observed (watchValue)" --> V
    V -- "5. rebuild" --> V
```

Properties:

- **Unidirectional** — no circular dependencies between systems.
- **Explicit** — state changes go through commands.
- **Isolated** — a system never mutates another system's state. If A needs B to act, A calls B's command; A may watch B's state.

## Views

Views are thin `WatchingWidget`s (e.g. `lib/view/widgets/editor_area.dart`,
`lib/view/screens/welcome_screen/welcome_screen.dart`). They render and react,
hold no business logic, and read systems via `di<X>()`, subscribing with
`watchValue<System, T>((s) => s.field)`.

Example: `VaultSystem.createVaultCommand`, `openVaultCommand`, `closeVaultCommand`
(`lib/systems/vault/vault_system.dart`) expose `.isRunning`, `.errors`, `.value`.
Handlers mutate notifiers the system owns (`CustomValueNotifier`,
`ListNotifier`, `ValueNotifier` from `listen_it`, re-exported by `command_it`).

## No ViewModel layer

Systems hold reactive state directly and widgets watch it. Do not introduce a
ViewModel/per-view model. Application controllers such as `UserDeviceController`
follow the same rule: widgets call its commands and watch its notifiers.

## The editor is a variant of the loop

Raw keystrokes do not go through one command per key. Instead:

```mermaid
sequenceDiagram
    participant U as User
    participant UI as UserInputService handlers
    participant PE as PageEditingSubsystem
    participant PEnt as PageEntity (block tree)
    participant D as PageActionDispatcher
    participant PR as PersistenceSystem
    participant W as Editor widgets

    U->>UI: key / IME delta / pointer / clipboard
    UI->>PE: edit request
    PE->>PEnt: mutate block tree
    PE->>D: emit PageEditAction
    D->>PR: notify listeners
    PR->>PR: mark page dirty, snapshot unsaved branch (debounced WAL)
    PEnt-->>W: notifiers fire, widgets rebuild
```

- `UserInputService` routes to `ImeInputHandler`, `KeyboardInputHandler`, `PointerInputHandler`, `ClipboardInputHandler`; all drive `PageEditingSubsystem` (and selection/clipboard subsystems).
- The action dispatch step is the editor's equivalent of a command: it decouples the many micro-edits (insert, delete, split, merge) from persistence.
- IDs of blocks created by an edit (split, paste) are generated **once at dispatch time** and carried in the `PageEditAction`, so replay is deterministic.
- Saving is a separate path: `PersistenceSystem.savePage/saveAll` builds a vault-wide transaction (see [storage-engine.md](storage-engine.md#save-chain)).
