# Sync engine (sync v3)

How the sync v3 building blocks are organized in code. Normative rules live in
the `sync-transactions`, `sync-security`, `content-addressed-blobs`, and
`saved-synchronization` capabilities and in `openspec/reference/`. This page
maps them to code; it does not restate the protocol.

## Mapping to capabilities

| Capability | Main code |
|---|---|
| `sync-transactions` | `lib/entity/sync_tx/`, `sync_v3_system/save_transaction_builder.dart`, `merge_engine.dart`, `merge_state.dart`, `stream_v3_system/*` |
| `sync-security` | `registry_system/`, `sync_v3_system/sync_authorization.dart` (`FileSyncRegistriesProvider`), `stream_v3_system/segment_seal*.dart`, `ICryptoService`, `ITrustStore` |
| `content-addressed-blobs` | `sync_v3_system/blob_store.dart`, `blob_sync.dart`, `blob_publication.dart` |
| `saved-synchronization` | `VaultWriter.runSyncRound`, `sync_pipeline.dart`, `sync_transport.dart`, `sync_discovery.dart`, conflict resolution on `VaultWriter` |

## Building blocks

| Block | Files (under `lib/systems/`) | Role |
|---|---|---|
| Save builder | `sync_v3_system/save_transaction_builder.dart` | `BlockSaveBase`, `SaveTransactionBuilder`, `UnsavedEditorBranch`, `CopyIdAssignment` |
| Merge | `sync_v3_system/merge_engine.dart`, `merge_state.dart`, `merge_state_codec.dart` | Classification, working state, and warm-cache codec |
| Schema registry | `sync_v3_system/block_schema_registry.dart` | Built-in property merge policies and registered type-conversion mappings |
| Journal history | `sync_v3_system/journal_causal_history.dart` | On-demand hydration of causal parents and historical value versions |
| Pipeline | `sync_v3_system/sync_pipeline.dart`, `sync_transport.dart` (`FileSyncTransport`), `sync_discovery.dart` | Incremental sync round over the shared `.sync` area |
| Rebuild | `sync_v3_system/sync_rebuild.dart` (`SyncStateRebuilder`) | Cold full-history materialization |
| Publication | `sync_v3_system/outbox_segment_publisher.dart` (`OutboxSegmentPublisher`) | Atomic active-segment publication, torn-write repair |
| Blobs | `sync_v3_system/blob_store.dart`, `blob_sync.dart`, `blob_publication.dart` (`BlobPublicationCoordinator`) | Content-addressed attachments |
| Watching | `sync_v3_system/sync_area_watcher.dart` (owned by `IndexSystem`) | create/change/delete/rename events with content revisions |
| Stream layer | `stream_v3_system/` | `SegmentOwnerWriter`, `SegmentCodec`, `VerifiedStreamReader`, `StreamPositionTracker`, `hlc_drift.dart` |
| Registry/security | `registry_system/`, `sync_v3_system/sync_authorization.dart` | Owner-signed `users.json`, per-user `devices/<userId>.json`, per-round authorization |
| Adapter | `sync_v3_system/vault_runtime_adapter.dart` | Flutter-side exposure |

### Stream layer

- `SegmentOwnerWriter` and `IoSegmentPublisher` implement segment writes and publication. Seal authentication is specified by `sync-security`; segment lifecycle and recovery are specified by `sync-transactions` §9.
- `SegmentCodec` is the strict parser and signature verifier, not a second stream classifier.
- `VerifiedStreamReader` is the shared classifier used by the incremental pipeline, state rebuilder, and bind-time materialization.
- `StreamPositionTracker` carries verified positions and stream suspension state for those paths.
- `segment_outbox_adapter.dart` bridges writer-state recovery records to `SegmentOwnerWriter`; `segment_file_publisher.dart` provides the `dart:io` atomic publisher.

### Merge state

`MergeState` is the in-memory working representation used by `MergeEngine`.
`MergeStateCodec` serializes the current-state subset for the warm-restart cache;
`JournalCausalHistory` hydrates historical transaction/version metadata from the
journal when merge classification needs it. The cache contents, eviction
boundaries, and causal rules are specified by `sync-transactions` §5 and §11.

### Index and watchers

`IndexSystem` owns the derived index and the sync-area watcher, caches remote
verification positions so stale deliveries cannot roll accepted state back
across restarts, and applies transactions incrementally
(`IndexSystem.applyTransactions`, called from `VaultWriter.publishSave` and sync
rounds; stream positions commit in the same SQL transaction). The watcher is
surfaced to the engine through `StorageIndex.syncAreaEvents`.

### Registry and security components

`RegistryServiceImpl` (`IRegistryService`) is a standalone security/identity
component used by onboarding (owner bootstrap, invitations), the sync pipeline
(authorization gate), and writer-state recovery. Local operator identity stays
with `IUserService` (`.noetec/identity.json`); the registry authorizes streams
and does not own local identity state.

## A sync round

```mermaid
sequenceDiagram
    participant Wt as SyncAreaWatcher (IndexSystem)
    participant W as VaultWriter.runSyncRound
    participant T as FileSyncTransport
    participant R as FileSyncRegistriesProvider
    participant V as VerifiedStreamReader
    participant M as MergeState
    participant I as Index
    participant P as PageSystem

    Wt-->>W: .sync change event (StorageIndex.syncAreaEvents)
    W->>R: load registries (per-round authorization)
    W->>T: discover segments
    W->>W: filterSegmentsAtOrAboveFrontier(cached positions)
    W->>V: verify + classify (growth/fork/gap/...)
    V-->>W: verified suffixes
    W->>M: merge newly verified suffixes
    W->>I: applyTransactions + advance positions (one SQL tx)
    W->>P: vault changes event; refresh open CLEAN pages
```

Dirty pages are never rebased. Conflicts (field/structural/identity) surface
on notifiers; `resolveFieldConflict` / `resolveStructuralConflict` publish
explicit user resolutions as ordinary transactions. Blobs are fetched through
`BlobStore`. Rounds use the same `filterSegmentsAtOrAboveFrontier` rule as the
warm bind: sealed files below a cached head are never fetched; the cached head
and newer segments are verified; streams without a cached position are read in
full.

## Cold vs warm bind

`VaultWriter._bindLocked` seeds the position tracker from cached verification
positions (rollback/fork protection).

```mermaid
flowchart TD
    A[bind open vault] --> WS{Writer state usable?}
    WS -- no --> REC[Stop: explicit recovery surface<br/>recoverLostWriterState: new device identity + new stream]
    WS -- yes --> B{Consistent compact merge-state cache in index?}
    B -- yes --> WARM[Warm: verify cached heads and bytes at/above cached frontiers;<br/>merge incrementally]
    WARM --> C{Any inconsistency?<br/>corrupt/foreign cache, schema mismatch,<br/>missing or contradicting head bytes}
    C -- yes --> COLD
    C -- no --> DONE[Bound; pending publications resumed]
    B -- no --> COLD[Cold: SyncStateRebuilder.materialize<br/>full accepted history of every delivered stream]
    COLD --> DONE
```

- Warm: sealed history below a cached head is never read; fails closed to cold on any inconsistency.
- Cold: replays the FULL accepted history into an empty merge-state (fresh devices and cache resets alike). History covered by cached positions is replayed, not filtered; forks suspend the stream; gaps/invalid bytes are reported and skipped.
- Live rounds stay incremental (`SyncPipeline.runRound`).
- Both paths must produce equivalent results.
