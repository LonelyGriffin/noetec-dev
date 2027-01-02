# Storage engine

Noetec storage is a **journal-only modular monolith**: the verified, signed
journal is the only source of saved document state. A pure-Dart module reads and
writes vaults; the Flutter application adapts it to reactive UI state.
Rationale: [decisions-rationale.md](decisions-rationale.md). Normative behavior:
`page-editing`, `saved-synchronization`, `sync-transactions`, `sync-security`,
and `content-addressed-blobs` with `openspec/reference/`.

## Block-centric model

The journal and materialized domain objects share the schema in
`lib/entity/page/schema/`: `MaterializedPage`, `PageBlock`, `InlineValue`, and
`BlobReference`. `PageMaterializer` builds immutable page snapshots from
merge-state; the editor receives those snapshots through `MaterializedPageSource`.
Structural, occurrence, schema-validation, and unknown-payload rules are owned by
`page-editing` and `sync-transactions`, not redefined here.

Page identity, sessions (`open_page_ids`, `active_page_id` in
`.noetec/session.json`), references, and rename use stable page IDs in the code,
not filesystem paths.

## Components

```mermaid
flowchart TB
    App[Application: PageSystem, PersistenceSystem, VaultSystem]
    RA[VaultRuntimeAdapter<br/>Flutter adapter: status, changes]
    subgraph Engine["storage_engine/ (pure Dart)"]
        VW[VaultWriter]
        VR[VaultReader<br/>read-only, explicit trust anchor]
        VPC[VaultPublicationCoordinator]
        VSR[VaultSegmentRotator]
        MPC[MaterializedPageCatalog]
        PM[PageMaterializer]
        OV[ObservableValue]
        PORTS[storage_ports.dart<br/>StorageIndex, StorageClock, lifecycle]
    end
    WS[(WriterStateStore<br/>.noetec/state.sqlite)]
    IDX[(Index<br/>.noetec/cache/index.sqlite)]
    J[(Journal<br/>.sync/streams)]
    B[(Blobs<br/>.sync/blobs/sha256)]

    App --> RA --> VW
    App -->|MaterializedPageSource| VW
    VW --> VPC & VSR & MPC
    MPC --> PM
    VW --> WS
    VW -->|via ports| IDX
    VW --> J & B
    VR --> J
    PORTS -.- IDX
```

- **`VaultReader`** takes an explicit trust anchor, verifies delivered registries and segments, and materializes a read-only snapshot. It needs no local device identity and creates no writer state or directories, publishes nothing, starts no watcher, and writes nothing.
- **`VaultWriter`** owns an open vault's storage lifecycle: page catalog and reads, publication, sync rounds, conflict resolution, recovery.
  - `VaultPublicationCoordinator` — durable publication/recovery steps.
  - `VaultSegmentRotator` — active-segment finalization and interrupted rotation.
  - `MaterializedPageCatalog` — materializes page snapshots and computes affected pages.
  - `PageMaterializer` — builds immutable `MaterializedPage` (`rootProps` + preorder `blocks`) from merge-state.
- **`storage_ports.dart`** — the application supplies vault lifecycle, index (`StorageIndex`), and clock (`StorageClock`, implemented by `HlcServiceImpl`) capabilities. Filesystem and key access remain external services.
- **`VaultRuntimeAdapter`** (`lib/systems/sync_system/vault_runtime_adapter.dart`) is a thin Flutter adapter: mirrors engine values into notifiers (`status`, `changes`). It owns no parallel orchestration path.
- The engine imports no Flutter, widgets, application notifiers, global DI, or Windows-specific code. It is not a separate package yet.

## Two local databases

Both live under `.noetec`, outside `.sync`, and are never synchronized.

| | Writer state | Derived index |
|---|---|---|
| File | `.noetec/state.sqlite` | `.noetec/cache/index.sqlite` |
| Nature | Irreplaceable, device-local | Fully rebuildable from the verified journal |
| Holds | device/user id; own stream seq/head; active-segment identity; durable outbox; active-segment entry bytes; unsaved-branch WAL | pages, blocks, properties, references, conflicts, blob availability, FTS, views, cached remote verification positions, compact merge-state cache |
| Loss | Device cannot continue its stream: new device identity + new stream from seq 1 (`recoverLostWriterState`) | Optimization and cached rollback knowledge lost; next bind does cold full replay |
| Schema | Fixed development `PRAGMA user_version = 0` plus complete structural validation; every mismatch is rejected (`WriterStateUnusableException`) without modification | Fixed development `PRAGMA user_version = 0` plus complete structural validation; only this disposable database may be discarded and rebuilt on schema/integrity failure |

The marker is fixed for all pre-RC development changes; neither database has an
independent numeric component version. Validation covers required tables,
ordered columns, constraints, indexes, and invariant rows rather than trusting
`user_version` alone. A nonzero marker or malformed same-zero writer schema is
unusable and remains untouched pending explicit recovery. A malformed index is
rebuilt without touching writer state, journal history, or unsaved branches.

Private keys stay in OS secure storage, never in either database. Missing or
unusable writer state **never** silently recreates: the bind stops with an
explicit recovery surface.

Writer-state tables: `meta`, `own_stream`, `outbox` (stage `recorded` /
`journalPublished` / `mergeApplied`; mandatory `required_blobs` JSON array),
`active_entries`, `branches` (+ `branch_base/current/created/deletes`).
Implementation: `lib/systems/persistence_system/writer_state_store.dart`.

The index runs on a worker isolate (inline runner in tests). See
[systems.md](systems.md).

## Save chain

A local save is one vault-wide `SyncTransaction` published through
`VaultWriter.publishSave`:

```mermaid
sequenceDiagram
    participant P as PersistenceSystem
    participant A as VaultRuntimeAdapter
    participant W as VaultWriter
    participant WS as WriterState (SQLite)
    participant BP as BlobPublicationCoordinator
    participant J as Journal (OutboxSegmentPublisher)
    participant M as MergeState + Index

    P->>P: SaveTransactionBuilder builds transaction
    P->>A: publishSave
    A->>W: publishSave
    W->>WS: outbox record + own head advance (one SQL tx)
    W->>BP: publish required CAS blobs
    W->>J: append to active segment + seal (temp + rename)
    W->>M: merge + index (IndexSystem.applyTransactions)
    W->>WS: markComplete
    W-->>P: complete, page is clean
```

`VaultPublicationCoordinator` implements the durable order specified by
`sync-transactions` §12; observable completion and recovery states are specified
by `saved-synchronization`. Recovery entry points are `pendingPublications()` and
`activeSegmentEntries()`, with segment reconstruction handled by
`OutboxSegmentPublisher` and the stream-layer outbox adapter.

`SaveTransactionBuilder` supplies the transaction and its causal inputs. Page
creation, rename, deletion, and the fresh-vault welcome page all pass through the
same writer path rather than a separate page-file lifecycle.

### Unsaved branches

`PersistenceSystem` keeps, per page, an `UnsavedEditorBranch`: the full editor
state above its original `BlockSaveBase`, persisted debounced as a
`BranchWalRecord`. Remote changes never rebase it. `SaveTransactionBuilder`
emits changed fields only, created IDs, top-level deleted roots with full
descendant sets, placements/order keys.

The save has a **snapshot boundary**: edits dispatched while saving are not in
the transaction. After `markComplete` each saved page re-bases on the merged
state; a page with no remaining edits has its durable branch removed, while
during-save edits stay dirty with their only durable copy in the branch WAL.

Branch recovery runs in `PageSystem.loadPage` before `pageOpened`: the record
replays state-based and byte-deterministically (no action replay, no random
IDs), including deletions derived from the base-current diff. A corrupted
branch record blocks saves with an explicit banner action that stops protecting
the blocked state but leaves its rows intact. Page loading awaits storage
recovery before reading the engine.

## Materialized pages

`PageSystem` loads pages only through `MaterializedPageSource` by stable page
ID, building `PageEntity` directly from the `MaterializedPage` snapshot (no
intermediate DTO). The page root's properties (including `title`) stay outside
the descendant block list. The catalog (`PageCatalogService.entries`) comes from
`MaterializedPageSource.listPages()`.
