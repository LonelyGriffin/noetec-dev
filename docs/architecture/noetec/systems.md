# Systems, entities, services, view

Per-system catalog of `repositories/noetec/lib/`. Systems are concrete classes
that own reactive state and commands and take dependencies through constructors
(see [dependency-injection.md](dependency-injection.md)). The storage and sync
internals are covered in [storage-engine.md](storage-engine.md) and
[sync-engine.md](sync-engine.md).

## Vault — `lib/systems/vault/`

Root of the domain. `VaultSystem` owns the current vault
(`currentVault: CustomValueNotifier<VaultEntity?>`), the recent-vaults list
(`recentVaults: ListNotifier<VaultEntity>`), and the create/open/close commands.
It reads/writes the vault manifest (`.noetec/vault.json`), creates the vault
directory skeleton, and emits `ClosingEvent` (`closing`) and `vaultCreated`
streams that other systems subscribe to. `RecentVaultsStore`
(`IRecentVaultsStore`, `recent_vaults_store.dart`) persists the recent list via
`ISettingsService`.

Vault creation awaits a mandatory owner-bootstrap callback (`onVaultCreated`)
supplied by the composition root. Failures before bootstrap completes roll back
the partial directory and in-memory vault/device state; failures after cannot
delete the valid vault. The synchronization layout (`.sync/streams`,
`.sync/blobs/sha256`) is created at vault open; the fresh-vault welcome page is
published by the writer as a signed journal transaction after owner bootstrap,
never by direct page-file writes.

## Page — `lib/systems/page_system/`

In-memory document model over engine-materialized pages. `PageSystem` holds
`openPages: Map<String, PageEntity>`, `activePageId`, and an `openPagesVersion`
counter; loads pages only through `MaterializedPageSource`. Sessions persist
`open_page_ids` and `active_page_id` in `.noetec/session.json`.

- `PageCatalogService` — flat, sorted pages-panel catalog (`entries: ListNotifier<PageCatalogEntry>`). Page creation and rename are journal transactions through `VaultRuntimeAdapter`.
- `PageRenameController` — inline rename by page ID.
- Subsystems (created in the `PageSystem` constructor):
  - `editing` (`PageEditingSubsystem`) — applies text edits to the block tree, emits `PageEditAction`s; created-block IDs are generated once at dispatch time.
  - `selection` (`PageSelectionSubsystem`) — cursor/range state.
  - `clipboard` (`PageClipboardSubsystem`) — plain-text copy/cut/paste in block form.
- `PageActionDispatcher` fans each `PageEditAction` out to listeners (notably `PersistenceSystem`).

## Persistence — `lib/systems/persistence_system/`

Save-pipeline facade. Listens to `PageActionDispatcher`, maintains per-page
unsaved branches (`UnsavedEditorBranch` → `BranchWalRecord` in writer state),
and builds one vault-wide transaction on `savePage`/`saveAll` via
`SaveTransactionBuilder`, handed to `VaultRuntimeAdapter.publishSave`.
Per-page `clean`/`dirty`/`saving`/`error` notifiers feed the editor tab bar.
The system directory contains `WriterStateStore`, `branch_wal_record.dart`, and
`branch_wal_codec.dart`. Details: [storage-engine.md](storage-engine.md#save-chain).

## Registry — `lib/systems/registry_system/`

Owner-signed user registry (`.sync/users.json`) and per-user device registries
(`.sync/devices/<userId>.json`) with signing, reconciliation and snapshot models
(`registry_signing.dart`, `registry_reconciler.dart`, `registry_record.dart`,
`registry_models.dart`). `RegistryServiceImpl` (`IRegistryService`) is a
standalone security/identity component consumed by onboarding, the sync
pipeline (authorization gate), and writer-state recovery. Local identity stays
with `IUserService` (`.noetec/identity.json`).

## Storage engine — `lib/systems/storage_engine/`

Pure-Dart `VaultReader`, `VaultWriter`, `VaultPublicationCoordinator`,
`VaultSegmentRotator`, `MaterializedPageCatalog`, `PageMaterializer`,
`ObservableValue`, `storage_ports.dart` (`StorageVaultLifecycle`,
`StorageIndex`, `StorageClock`). See [storage-engine.md](storage-engine.md).

## Sync — `lib/systems/sync_system/`

`VaultRuntimeAdapter`, merge engine/state, pipeline/transport/discovery, blobs,
rebuild, outbox publisher, save builder, watcher, authorization. See
[sync-engine.md](sync-engine.md).

## Stream — `lib/systems/stream_system/`

Segment layer: `SegmentOwnerWriter`, `SegmentCodec`, seal codec,
`VerifiedStreamReader`, `StreamPositionTracker`, `hlc_drift.dart`. See
[sync-engine.md](sync-engine.md#stream-layer).

## Index — `lib/systems/index_system/`

Derived index (`.noetec/cache/index.sqlite`) on a worker isolate (inline runner
in tests), fully rebuildable from the journal. Files: `index_system.dart`,
`index_store.dart`, `index_worker.dart`, `index_models.dart`,
`merge_state_indexer.dart`. Owns the `SyncAreaWatcher`, caches remote
verification positions (`positions()` / `savePositions`), and stores the compact
warm-restart cache: normalized `merge_state_*` tables with one independently
hash-verified row per current block plus schema/frontier meta rows (current
heads and positions, never journal history). Hot mutations go through the
incremental `applyTransactions`; full rebuilds are for cold bind, recovery and
gap healing, and a validated cache hit applies only its caught-up tail.
Historical versions and summaries are read from the signed journal on demand. A
missing/corrupt/inconsistent cache sends the next bind down the cold path.
Exposes queries: backlinks, search, block query, calendar, occurrences.

## User Input — `lib/systems/user_input_system/`

`UserInputService` routes platform input to four handlers (`handlers/`):

- `ImeInputHandler` — IME text deltas (`UserRawTextInputWidget` with its `DeltaTextInputClient` is the raw text surface).
- `KeyboardInputHandler` — key events, modifiers, shortcuts.
- `PointerInputHandler` — clicks, drags, selection anchoring.
- `ClipboardInputHandler` — copy/cut/paste/select-all.

All drive `PageEditingSubsystem` and the selection/clipboard subsystems.

## User Device — `lib/systems/user_device_system/`

`UserDeviceController` owns reactive user & device state for the active vault
(`state: CustomValueNotifier<UserDeviceSnapshot?>`) and exposes invitations,
revoke, device rename, identity restore, and seed display as `Command`s backed
by `IUserService`, `IDeviceService`, `IRegistryService`, `IOnboardingService`,
`ISecureKeyStore`. Widgets call its commands and watch its notifiers directly.

## Entities — `lib/entity/`

Pure data, no Flutter UI, no service dependencies.

| Entity | File | Purpose |
|---|---|---|
| `VaultEntity` | `vault.dart` | vault id, name, root path, created-at |
| `Hlc` | `hlc.dart` | hybrid logical clock (`physicalMs`, `counter`, `deviceId`) |
| `PageEntity` | `page/page.dart` | page id, root properties, block tree, selection |
| `BlockEntity` / `TextBlockEntity` | `page/block/` | typed block tree (`id`, `parentId`, `children`, `segments`) |
| `TextSegment` (+ `FormattedSegment`, `LinkSegment`) | `page/block/text/` | styled text runs within a block |
| `SelectionEntity` (+ `NoSelectionEntity`, `SingleCursorSelectionEntity`, `RangeSelectionEntity`, `PageCursorPosition`) | `page/selection.dart` | cursor / range state |
| `PageEditAction` (sealed) | `page/page_edit_action.dart` | edit operations the editor emits (split carries the created block id) |
| `MaterializedPage` / `PageBlock` / `InlineValue` / `BlobReference` | `page/schema/` | shared block schema of materialized pages and sync payloads |
| `StreamId` / `TransactionId` / `ValueVersionId` | `sync_tx/sync_identities.dart` | canonical synchronization identities |
| `SyncTransaction` + `TxChange` family | `sync_tx/transaction.dart` | vault-wide save envelope and change model |
| `DeviceIdentity` | `device/` | local device record: deviceId + metadata only, no key material |
| `UserIdentity` | `user/` | local vault-scoped identity: `userId`/`name`/`publicKey` only; authorization lives in `users.json` |

## Services — `lib/service/`

Interface + implementation pairs that systems depend on through DI.

| Interface | Impl | Purpose |
|---|---|---|
| `IFileSystemService` | `FileSystemServiceImpl` | all file I/O (platform abstraction) |
| `ISettingsService` | `SettingsServiceImpl` | key/value app settings |
| `ISecureKeyStore` | `SecureKeyStoreImpl` | secure storage of keys |
| `ICryptoService` | `CryptoServiceImpl` | signing/hashing primitives |
| `IIdService` | `IdServiceImpl` | ID generation |
| `IDeviceService` | `DeviceServiceImpl` | device identity & attribution |
| `IUserService` | `UserServiceImpl` | single owner of `identity.json`, vault-scoped identity and private-key access |
| `IOnboardingService` | `OnboardingServiceImpl` | owner bootstrap, seed restore, invitations and join |
| `ITrustStore` | `TrustStoreImpl` | trust decisions (TOFU, pinned) |
| `StorageClock` | `HlcServiceImpl` | vault/device-scoped HLC generation and remote receive |

Concrete helpers:

- `InvitationStore` (`invitation_store.dart`) persists owner invitations in
  `.noetec/invitations.json` and serializes status transitions per vault.
- `canonical_json` / `strict_json` implement wire JSON handling;
  `per_vault_lock` serializes local per-vault operations.
- The seal signs exact covered bytes, so no NFC normalization module exists in
  the signing path.

## View — `lib/view/` and `lib/app/`

Thin widgets that read systems via `di<X>()` and subscribe with `watchValue`;
they call commands/handlers but never mutate entities directly.

- `lib/app/` — `main_app_widget.dart` (root, lifecycle saves), `app_shell.dart` (desktop sidebar shell vs mobile bottom-nav), `router.dart` (go_router, redirects between `/welcome` and `/editor` based on `currentVault`).
- `screens/` — `welcome_screen/`; `/editor` builds `AppShell` directly.
- `widgets/` — `icon_rail`, `content_panel` (+ `pages`/`settings`/`bookmarks`/`journal`), `editor_area`, and `editor/` (`PageEditorWidget`, `BlockEditorWidget`, `TextBlockRenderWidget`).
