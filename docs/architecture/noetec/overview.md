# Overview

Noetec is a **local-first, block-based note editor** built in Flutter/Dart. The
editor works on a typed in-memory block tree. Saves become vault-wide
state-based transactions in a signed journal. A pure-Dart storage engine applies
them to merge-state and a rebuildable SQLite index and materializes readable
pages by stable page ID. No live page files are maintained.

Current storage architecture, in one sentence: a **journal-only, block-centric
vault** with vault-wide state-based transactions, per-device segmented streams
with end seals, content-addressed attachments, separate irreplaceable local
writer state, and a rebuildable SQLite index. Witnesses, checkpoints, and
shared SQLite are not part of the current version; any future checkpoint
mechanism must remain a replay optimization and needs a separate design.
Markdown v3, per-page OpLog, live JSON page files, and the v2 sync pipeline were
removed; there is no migration path.

Details: [storage-engine.md](storage-engine.md), [sync-engine.md](sync-engine.md).

## Layering

| Layer | Path | Rule |
|---|---|---|
| Entity | `lib/entity/` | Pure data. No Flutter UI, no services |
| Service | `lib/service/` | Infrastructure and domain-adjacent services behind interfaces (`IXxxService`) |
| Systems | `lib/systems/` | Feature systems: own reactive state and commands; concrete classes |
| View | `lib/view/` | Thin widgets; watch notifiers, never mutate state |
| App | `lib/app/` | Composition: DI, root widget, shell, router |

State flows one way (see [ui-architecture.md](ui-architecture.md)); there is no
ViewModel layer. The pure-Dart storage engine under
`lib/systems/storage_engine/` has no Flutter, widget, global-DI, or
Windows-specific dependency.

## Filesystem boundaries

These conventions apply throughout `repositories/noetec`, including tests:

- Build and inspect native filesystem paths with `package:path` (`join`,
  `basename`, `dirname`, `relative`, etc.), not separator concatenation or
  string-prefix stripping.
- Apply the same rules to test fixtures and assertions. Do not hide path
  mismatches by normalizing every access in filesystem fakes.
- Keep canonical document, sync, and signing paths slash-separated across
  platforms; convert them to native paths only at the filesystem boundary.
- Test path changes with Windows and POSIX cases while preserving wire formats
  and signing inputs.
- Treat path-audit warnings as review prompts, not errors to suppress with
  maintained exception lists.

## Directory layout

```
repositories/noetec/lib/
├── main.dart                 Entry point: configureDI() → VaultSystem.init() → runApp
├── app/                      App composition: DI, root widget, shell, router
│   ├── configure_di.dart     All get_it registrations (the single wiring point)
│   ├── main_app_widget.dart  Root widget (MaterialApp.router + lifecycle saves)
│   ├── app_shell.dart        Desktop/mobile layout shell
│   └── router.dart           go_router: /welcome ↔ /editor (redirects on vault state)
├── entity/                   Pure domain data
│   ├── vault.dart            VaultEntity
│   ├── hlc.dart              Hlc — hybrid logical clock
│   ├── page/                 Page, blocks, text segments, selection, edit actions
│   │   └── schema/           Shared block schema: MaterializedPage/PageBlock/InlineValue/BlobReference
│   ├── sync_tx/              Sync v3 identities, transaction envelope, changes, order keys, codecs
│   ├── device/               DeviceIdentity
│   └── user/                 UserIdentity
├── service/                  Infrastructure services (interfaces + impls)
├── systems/
│   ├── vault/                VaultSystem, recent vaults
│   ├── page_system/          PageSystem + editing/selection/clipboard subsystems, catalog
│   ├── persistence_system/   Save facade; v3/ holds WriterStateStore and branch WAL
│   ├── registry_system/      User/device registries
│   ├── storage_engine/       Pure-Dart VaultReader/VaultWriter and ports
│   ├── sync_v3_system/       Merge, pipeline, transport, blobs, runtime adapter
│   ├── stream_v3_system/     Segment/seal layer of the journal
│   ├── index_system/         Derived SQLite index
│   ├── user_input_system/    IME/keyboard/pointer/clipboard handlers
│   └── user_device_system/   User & device management controller
└── view/                     screens/ and widgets/
```

## Component diagram

```mermaid
flowchart TB
    subgraph View["view/ (WatchingWidgets)"]
        W[Screens and widgets]
    end
    subgraph Systems["systems/ (Flutter side)"]
        VS[VaultSystem]
        PS[PageSystem<br/>editing / selection / clipboard]
        PD[PageActionDispatcher]
        PRS[PersistenceSystem]
        UIS[UserInputService + handlers]
        UDC[UserDeviceController]
        RS[RegistrySystem]
        IX[IndexSystem]
        RA[VaultRuntimeAdapter]
    end
    subgraph Engine["storage_engine/ (pure Dart)"]
        VW[VaultWriter]
        VR[VaultReader]
        PORTS[storage_ports.dart]
    end
    subgraph Sync["sync_v3 / stream_v3 (pure Dart building blocks)"]
        SP[SyncPipeline / Transport]
        MS[MergeState / MergeEngine]
        ST[Segments / VerifiedStreamReader]
        BL[BlobStore]
    end
    subgraph Svc["service/"]
        S[FileSystem, Settings, SecureKeyStore, Crypto, Id, Device, User, Onboarding, TrustStore]
    end

    W -->|command.run| VS & PS & UDC
    W -.watch.-> VS & PS & PRS & RA & UDC
    UIS --> PS
    PS --> PD --> PRS
    PRS -->|publishSave| RA --> VW
    PS -->|MaterializedPageSource| VW
    VW --> SP & MS & ST & BL
    VW --> PORTS
    PORTS -.implemented by.-> IX
    PORTS -.implemented by.-> S
    RS --> S
    VW --> RS
```

The sync subgraph lists pure-Dart building blocks. `VaultRuntimeAdapter` lives in
the same `sync_v3_system/` directory but is the Flutter-facing exception.
