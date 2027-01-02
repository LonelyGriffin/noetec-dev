# Noetec architecture

Engineering documentation for the `noetec` application (Flutter/Dart,
local-first, block-based notes). Code lives in `repositories/noetec/`.

These documents are **descriptive**: they follow the code and explain where a
concern lives and how the parts fit together. They never override a
specification. If code and a spec disagree, report it; do not rewrite either to
hide the gap.

## Relation to other documentation

| Location | Role |
|---|---|
| `openspec/specs/` | Normative behavior (capabilities such as `vault-management`, `page-editing`, `saved-synchronization`, `sync-transactions`, `sync-security`, `content-addressed-blobs`) |
| `openspec/reference/` | Normative formal documents: wire formats, layouts, field tables |
| `docs/architecture/noetec/` (this folder) | Descriptive: code organization, patterns, diagrams, rationale |
| `docs/product/` | Vision, roadmap, backlog |

## Documents

| Document | Contents |
|---|---|
| [overview.md](overview.md) | What Noetec is technically, layering, `lib/` layout, component diagram |
| [ui-architecture.md](ui-architecture.md) | Flux-style unidirectional flow, commands/handlers/notifiers, editor action loop |
| [dependency-injection.md](dependency-injection.md) | get_it / watch_it / listen_it / command_it conventions |
| [storage-engine.md](storage-engine.md) | Journal-only modular monolith, reader/writer, save chain, writer state vs index, block-centric model |
| [sync-engine.md](sync-engine.md) | Synchronization building blocks in code and their mapping to the normative capabilities |
| [testing.md](testing.md) | Automated/manual test boundaries, conformance evidence, and capability verification |
| [systems.md](systems.md) | Per-system catalog, entities, services, view layer |
| [decisions-rationale.md](decisions-rationale.md) | The why: context, chosen approach, consequences, alternatives |

## Glossary

- **Page catalog** — flat, ordered list of live page roots with stable page IDs and titles. Pages are not filesystem entries.
- **Materialized page** — immutable page snapshot assembled from merge-state (`MaterializedPage`).
- **Open page / page entity** — mutable in-memory block tree behind an open editor tab (`PageEntity`).
- **Unsaved editor branch** — current editor state above its original save base; `BranchWalRecord` is its durable form in writer state.
- **Writer** — pure-Dart owner of an open vault's storage lifecycle (`VaultWriter`).
- **Runtime adapter** — Flutter-facing adapter exposing writer state and events through notifiers (`VaultRuntimeAdapter`).
- **Journal** — the signed, per-device segmented streams; the only authority for saved state.
- **Merge-state** — compact working state derived from the verified journal; not a second history.
- **Writer state** — irreplaceable local SQLite database (`.noetec/state.sqlite`).
- **Derived index** — rebuildable local SQLite database (`.noetec/cache/index.sqlite`).
- **Sync round** — one exchange with a peer. An event describing applied local or remote changes is a **vault changes event**, not another kind of sync round.
