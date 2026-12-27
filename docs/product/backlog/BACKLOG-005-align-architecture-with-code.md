# BACKLOG-005: Align architecture documentation with the code

[Back to the backlog](README.md)

## Problem

Several descriptive architecture documents make factual claims that do not match
the current code. These mismatches mislead contributors about service boundaries,
construction dependencies, event types, system responsibilities, field names, and
search behavior.

## Scope

Correct the following documentation mismatches; this backlog item does not itself
change the architecture documents or code:

- [dependency-injection.md](../../architecture/noetec/dependency-injection.md),
  service convention: the same-file service claim conflicts with the separate
  `*_port.dart` files and the actual `RegistryServiceImpl` location.
- [ui-architecture.md](../../architecture/noetec/ui-architecture.md), unidirectional
  flow, and `dependency-injection.md`, registration order: the no-cycles claim is
  too broad. Construction cycles exist and are broken by lazy closures or callbacks.
- [storage-engine.md](../../architecture/noetec/storage-engine.md), Components, and
  the [architecture README](../../architecture/noetec/README.md), Glossary: changes
  are exposed as a `Stream`, not a notifier.
- [systems.md](../../architecture/noetec/systems.md), User Device: seed display
  is incorrectly called a `Command`, and `IFileSystemService` is omitted from the
  described responsibilities.
- `systems.md`, Entities: the `DeviceIdentity` field is `uuid`, not `deviceId`.
- `storage-engine.md`, Two local databases, and
  [decisions-rationale.md](../../architecture/noetec/decisions-rationale.md), Local
  writer state and rebuildable index: the wording implies FTS-backed search, but
  the FTS mirror is not queried; current search uses `LIKE`.
- `systems.md`, Persistence: `SaveTransactionBuilder` actually lives in
  `sync_v3_system`.
- Optional diagram cleanup in [overview.md](../../architecture/noetec/overview.md)
  and `storage-engine.md`: if the `MaterializedPageSource` edge is retained, it
  should point to `VaultRuntimeAdapter`.

## Wanted outcome

- Each listed statement describes the current code precisely, including the real
  type, field, location, responsibility, dependency, or query mechanism.
- The dependency documentation distinguishes acyclic construction APIs from
  cycles deliberately deferred through lazy closures or callbacks.
- Search documentation distinguishes an FTS mirror from the query path that is
  actually used.
- Diagrams and prose use the same component names and edges.

## Acceptance criteria

- Every mismatch above is corrected or removed, with no stale duplicate wording
  left elsewhere in the affected documents.
- The optional `MaterializedPageSource` edge is either removed or redirected to
  `VaultRuntimeAdapter` consistently in both diagrams.
- Names and locations are checked against the code at the time of the fix.
- No behavioral, protocol, wire-format, or signing-input change is made as part of
  this documentation alignment.
