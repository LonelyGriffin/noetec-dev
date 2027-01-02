# Decisions and rationale

The condensed *why* behind the architecture. Each section records context, the
chosen approach, consequences, and important alternatives. Current behavior and
wire formats are specified elsewhere (`openspec/specs/`, `openspec/reference/`);
how the code realizes them is in the sibling architecture docs. Revise a section
in place when a decision changes.

## Unidirectional data flow

**Context.** A growing set of features (vault management, editing, persistence,
sync) needs predictable, testable state management. In a reactive UI, state
mutated from many places yields circular dependencies, hidden side effects, and
untraceable flows.

**Decision.** Flux-inspired unidirectional flow: user action in the View →
`command.run(param)` on a system's Command → handler performs domain operations
on entities → handler updates the system's notifiers → a `WatchingWidget`
rebuilds. Properties: unidirectional (no circular dependencies between
systems), explicit (all state changes via commands), isolated (a system cannot
mutate another's state), cross-system communication by calling the other
system's command (watching its state is allowed, mutating is not).

**Consequences.**
- (+) Explicit, traceable flow; transitions testable at the command boundary; circular dependencies structurally prevented.
- (+) Thin views: no business logic or direct entity mutation.
- (−) More boilerplate: every state change needs a command, even trivial ones.
- (−) Indirection: readers follow command → handler → notifier.

**Alternatives rejected.**
- Direct two-way binding / mutable shared state: hidden side effects, cycles, hard to test.
- Bloc / event-sink: similar guarantees with heavier ceremony (events + states + blocs); the chosen stack gets the same one-way flow with less indirection.
- Redux-style single global store: normalization burden and indirection unnecessary when feature systems each own reactive state.

See [ui-architecture.md](ui-architecture.md).

## get_it DI ecosystem

**Context.** A Flutter app needing DI and state management consistent with the
unidirectional flow. Options: Bloc, Riverpod, Provider, the get_it family.

**Decision.** `get_it` container plus `listen_it` (notifier collections owned by
systems), `watch_it` (`WatchingWidget` subscribes to specific notifiers), and
`command_it` (reactive command wrappers with `.isRunning`, `.errors`,
`.value`). Bloc, Riverpod, Provider are not adopted. There is no ViewModel
layer: systems hold reactive state and widgets watch it directly.

**Consequences.**
- (+) No ViewModel indirection; services hold reactive state that widgets watch.
- (+) The libraries integrate by design with get_it: one coherent stack.
- (+) Less boilerplate than Bloc's event/state/bloc triplet while preserving command-driven flow.
- (−) Smaller community and fewer learning resources and examples.
- (−) Unidirectional discipline is conventional (review and structure), not framework-enforced; Bloc enforces more mechanically.
- (−) Weaker compile-time safety than Riverpod; wiring errors surface at lookup time.

**Alternatives rejected.**
- Bloc: heavier ceremony per feature for the same guarantees.
- Riverpod: powerful compile-safe provider graph but a separate paradigm with more concepts; the team prefers notifiers on systems.
- Provider: adequate for simple cases, weaker as a DI container, no integrated command/notifier tooling.

See [dependency-injection.md](dependency-injection.md).

## Block-centric vault and stable identities

**Context.** Blocks need stable identities across edits and moves between pages;
page history, page paths, and block identity must not constrain one another. The
previous Markdown format made its text grammar responsible for in-band block
metadata and sync input. The product requires local ownership of an open,
documented journal and independent access to user data; ordinary external
editing is secondary to a typed, deterministic block model.

**Decision.** Use one logical block tree with stable identities. Pages are root
blocks, while references and queries provide occurrences without introducing
additional structural parents. Pages are materialized from the verified journal
through the storage engine; titles are display metadata rather than identity.
Journal and materialized domain objects share one block schema, and no live page
files or parallel snapshots compete with saved history. Structural and editing
rules are specified by `page-editing` and `sync-transactions`.
Implementation exists for new vaults; old vaults are not migrated. Full
capability coverage remains `ACCEPTED` pending [coverage audit](https://github.com/LonelyGriffin/noetec-dev/issues/5).

**Consequences.**
- Cross-page moves preserve identity and can be recorded atomically.
- Page rename no longer changes stream identity or signing input.
- Typed block schema supports standard parsing, typed properties, deterministic transactions, block-level local changes without Markdown metadata rules.
- Unknown application versions can preserve data they do not understand.
- Validation and unknown-data preservation become shared engine concerns rather than editor-only behavior.
- One logical tree does not require one atomic write or one physical file.

**Alternatives rejected.**
- Markdown with in-band metadata: identity and parsing depend on ambiguous source placement.
- A Djot profile: better inline grammar but still needs a custom typed block/property layer.
- A custom outline DSL: new parser, escaping, canonicalization, preservation rules with no gain for the shared schema.
- Page container separate from blocks: another identity and structural model without required benefit.
- Multiple structural parents: complicates move, deletion, ordering, conflicts; references give the needed occurrences.
- SQLite as primary document store: couples saved-state authority and sync to a local database rather than the open signed journal.

## State-based vault-wide sync

**Context.** Per-page streams cannot express a cross-page move plus reference
updates as one signed atomic unit and multiply files by pages and devices. A
state-based model suits small blocks, but whole-block last-writer-wins loses
independent edits to different fields, and HLC alone does not establish
causality. Automatic three-way content merge needs historical base values and a
delivery-order-independent merge version model; the project chose explicit user
resolution for the initial development contract.

**Decision.** Use vault-wide, state-based saved transactions so a cross-page
operation has one atomic history boundary. Versions carry explicit causal bases;
concurrent content remains available for explicit saved resolution, while unsaved
editor branches retain their original base. Per-device segmented streams and end
seals provide the publication and authentication boundary. The exact transaction,
merge, stream, and seal rules belong to `sync-transactions` and `sync-security`;
editor behavior belongs to `page-editing` and `saved-synchronization`.

Keep the derived index disposable and separate from irreplaceable writer state.
A durable outbox is the owner's recovery source for interrupted publication.
Complete canonical property and conversion declarations identify merge semantics
without numeric schema or mapping revisions. Every merge-semantic change
explicitly invalidates affected development caches and verifies cold/warm
equivalence after the tested index deletion/rebuild path; `v: dev` and identical
declarations do not establish cross-build semantic compatibility. The
architectural choice is therefore a journal-backed state machine with local
recovery state, not a collection of independently synchronized page documents.

Implementation exists for new vaults; full capability coverage remains
`ACCEPTED` pending [coverage audit](https://github.com/LonelyGriffin/noetec-dev/issues/5). The earlier v2 sync and Markdown v3 storage were
removed with no migration. Later simplifications: checkpoints removed,
independent per-block tombstones, minimal exact-byte seals, compact
merge-state, warm-restart cache.

**Consequences.**
- One atomic signed history boundary for cross-page changes, independent of paths.
- Independent property edits merge without whole-block overwrite.
- Saved content merge does not depend on delivery order or historical three-way base reconstruction.
- Conflict resolution is explicit saved user work, not a user-visible branch.
- Unsaved edits keep their causal base during remote sync.
- One end seal minimizes closed-segment verification; active-tail recovery matters because a torn active segment is temporarily unverifiable.
- Finalization is a same-bytes step, never a fork signal.
- Full history is retained under the current development contract. Remote cursor loss after cache deletion is an accepted reset; old own-stream sequence numbers are never reused.
- Merge-state can act as compact working state while the verified journal remains the full history; compaction removes payloads, not causal knowledge.

**Alternatives rejected.**
- Per-page streams: no cross-page atomicity, many streams.
- Whole-block LWW: loses independent field edits.
- Automatic three-way content merge: needs merge versions, historical bases, N-way semantics to be authoritative.
- Operation-based text patches: smaller payloads but diff/reconstruction complexity.
- A signature on every transaction: duplicates signatures in a single-owner segment.
- Intermediate seals after every active transaction: adds persistent seals; one replaceable seal chosen.
- Trusted cursors outside the cache for every remote stream: preserves rollback detection after cache deletion but adds a second security-state store; reset semantics accepted.
- A third-party binary CRDT document: does not replace saved-history/authorship model and adds a native dependency.

See [sync-engine.md](sync-engine.md).

## Segment-seal authentication

**Context.** The shared sync folder is untrusted transport. Write access to it
must not let a party forge another user's contributions or introduce
unauthenticated merge input. Verification must work locally without an
authentication server. Vault-wide streams make the segment seal, rather than a
page projection or an individual block operation, the useful authentication
boundary.

**Decision rationale.** One user key signs each segment with Ed25519, and the
covered history is verified before application. Active and sealed segments share
one exact-byte seal format, so finalization is a role change without re-signing.
The exact format and recovery rules are specified by `sync-transactions` and
`sync-security`; the important architectural consequence is that authentication
is local and independent of the transport provider.

**Consequences.**
- Segments are tamper-evident and attributable to a user-key holder, not to a
  physical device.
- Closed segments need one signature verification rather than one per entry.
- A durable local outbox lets the owner recover an invalid active segment from
  its exact intended bytes; readers do not repair the delivered source.
- Signatures do not provide confidentiality, availability, freshness, complete
  history, or protection against deletion and rollback.

**Alternatives rejected.**
- Transport access alone: does not authenticate contributions.
- One symmetric secret for all users: any holder could forge another user's work.
- Signing every transaction: duplicates signatures inside a single-owner stream.
- Signing a page projection: authenticates a snapshot, not the atomic vault-wide
  saved history.
- A mandatory authentication server: adds infrastructure and online dependence.
- Collective consensus: adds coordination without fitting the chosen trust model.

## HLC drift as diagnostics

**Context.** A correctly signed transaction can carry an excessively future-dated
clock. Excluding it and its suffix would make the resulting state depend on each
reader's wall clock and would leave causal descendants without their parents.
Clock anomalies remain useful diagnostics, but they are not a safe authority for
history eligibility.

**Decision rationale.** Apply future-dated remote transactions under the ordinary
merge rules and surface a warning. Base references establish causality; HLC is
used for deterministic tie-breaking only where a field explicitly selects that
policy. No delayed-eligibility state or later automatic activation of an excluded
suffix is needed.

**Consequences.**
- Devices with different local clocks converge on the same verified history.
- Suspicious timestamps remain visible without hiding user content.
- A future HLC cannot silently resolve ordinary content conflicts through LWW.
- A clock warning is not certified time and does not prove clock honesty.

**Alternatives rejected.**
- Excluding the future-dated suffix: makes merge results clock-dependent.
- Excluding only one transaction: breaks its causal descendants.
- Clamping or rewriting timestamps: changes signed data and introduces
  reader-local ordering values.
- Using remote observed time as the bound: lets a remote writer influence the
  clock against which it is checked.

## Vault-scoped user keys and signed device registries

**Context.** A vault can have several users, each with several devices, and one
physical device can serve several users. Authority belongs to the user, while a
device ID only labels a declared stream. Sharing one user key across that user's
devices avoids turning every device into an independent cryptographic principal.

**Decision rationale.** Use one Ed25519 key pair per user per vault. The owner key
is the root of trust; there is no public participation mode, device certificate,
or device key hierarchy. Streams are identified by `(userId, deviceId)` and a
signed device registry is mandatory. The owner confirms new users and their
permissions. Invitation transport and key-transfer mechanics are separate design
concerns rather than implicit trust shortcuts.

**Consequences.**
- Separate vault keys isolate authority between vaults.
- Signed registries prevent one user from forging another user's device
  authorization, but cannot prevent transport deletion or rollback.
- A holder of a user key can act as any device of that user; device registration
  does not protect against the key holder itself.
- Every device holding the owner key has owner authority. Independent revocation
  of one owner device is therefore not an available permission boundary.
- Writer-state loss starts a new device identity; old stream sequences are not
  reused.

**Alternatives rejected.**
- Separate device keys and certificates: stronger device-level control at the
  cost of substantially more key management and verification.
- No device registry or automatic acceptance of unknown IDs: weakens the strict
  authorization boundary.
- One user key across vaults: couples otherwise independent authority.
- A separate vault root key: adds a management layer without a current product
  benefit.
- Cross-stream witnesses: still cannot guarantee freshness and add complexity.
- Legacy-format compatibility: would preserve two trust models during a
  pre-release clean break.

## Content-addressed whole-file attachments

**Context.** Attachments need vault-wide deduplication, stable identity across
renames, integrity verification, and the same semantics across transports. Paths
and original filenames are mutable metadata and cannot provide those properties.

**Decision rationale.** Store each whole original file in one vault-wide
content-addressed namespace rather than tying attachment identity to a path,
filename, or device. Verification and incremental publication let transactions
and objects arrive independently without inventing a second attachment history.
Historical references retain their objects instead of applying current-state-only
garbage collection. Hash algorithms, object layout, publication, and retention
rules are specified by `content-addressed-blobs`.

**Consequences.**
- Identical files deduplicate, and independent writers cannot create conflicting
  contents under one valid hash.
- Whole-file replacement is simple but inefficient for large files with small
  edits.
- Historical retention grows with each distinct attachment version.
- A hash proves integrity, not authorship, availability, or freshness.
- Future encryption requires a separate choice between plaintext and ciphertext
  hashing and its deduplication consequences.

**Alternatives rejected.**
- Per-device blob namespaces: lose vault-wide deduplication and couple identity
  to the uploader.
- Chunked content addressing: improves deltas and resumable transfer but adds
  manifests, assembly, and more complex retention.
- Pack files: reduce file counts but require indexes and a new publication and
  retention protocol.
- Inline bytes in transactions: bloat signed history and lose independent object
  delivery.
- Path-based attachment identity: conflates rename, content, and identity.

## Local writer state and rebuildable index

**Context.** Global blocks, backlinks, full-text search, query views, calendars
and long histories need indexed access; rebuilding from JSON/JSONL on every
read is too expensive. A native local index is acceptable, but a SQLite database
inside `.sync` would be copied independently of SQL transaction boundaries. Not
all local data is a cache: derived search data can be rebuilt, but the owner's
last stream sequence and unfinished publication state cannot always be recovered
from shared storage after a rollback or missing tail. Mixing the two makes an
allegedly disposable database irreplaceable.

**Decision.** Two separate local SQLite databases under `.noetec`, outside
`.sync`, never synchronized.
- `.noetec/state.sqlite` — irreplaceable writer state: device ID, owner's last sequence and head, active-segment identity, durable publication outbox and crash recovery information, unsaved edit logs with original value-version bases. Not a cache; not rebuilt from shared history. Saving a transaction and advancing writer state are one local atomic operation. Loss means the device gets a new device ID and a new stream. Private keys stay in OS secure storage.
- `.noetec/cache/index.sqlite` — derived pages, blocks, properties, references, conflicts, blob availability, FTS, view data, cached remote verification positions, and the compact merge-state warm-restart cache. It memoizes deterministic journal materialization and may be discarded on schema or integrity failure; historical details remain available from the journal. Cache layout and fallback behavior are described in [storage-engine.md](storage-engine.md) and [sync-engine.md](sync-engine.md).

Deleting the index loses optimization and cached rollback knowledge; the reset
device may accept an older correctly signed shared history, an explicit
limitation of the trust model. Nothing irreplaceable may live only there.
Expensive work runs outside the UI isolate. Both databases use fixed development
`PRAGMA user_version = 0` plus complete structural validation of required tables,
ordered columns, constraints, indexes, and invariant rows; neither has an
independent numeric component version. Only the index may be discarded on
schema/integrity failure. No migrations or backward compatibility exist before
RC: a nonzero marker or malformed same-zero writer schema is rejected unmodified
and follows the explicit recovery flow, while a malformed index is rebuilt
without touching writer state, journal history, or unsaved branches. Local schema
changes use the same in-place development-contract policy as wire formats.

**Consequences.**
- Derived data can be deleted without destroying unsaved work or reusing old own-stream sequences.
- Save publication and writer-head advancement share a local transaction.
- Queries, backlinks, search, incremental verification need not scan the full journal.
- Cache loss is non-destructive to irreplaceable data but may reset rollback protection.
- Writer-state loss has an explicit outcome: a new device identity.
- Native SQLite/FFI is an allowed dependency; heavy calls must not block the UI isolate.
- A shared SQLite file is unsuitable: file sync does not reproduce SQLite ACID boundaries or reliably deliver WAL/journal companions.

**Alternatives rejected.**
- One SQLite database for everything: non-disposable, or writer state lost on cache clear.
- A small writer-state file: separate atomic updates are harder to coordinate with outbox and unsaved logs than one SQL transaction.
- Trusted remote cursors in writer state: excluded from the simpler trust model.
- Full JSONL scan per query: does not scale.
- Shared per-device SQLite databases: torn/stale/incomplete binary copies, unmergeable by file sync.
- A pure-Dart custom index: reinvents storage and FTS that SQLite provides.

See [storage-engine.md](storage-engine.md#two-local-databases).

## Journal-only storage and modular monolith

**Context.** The signed journal was already authoritative, but live JSON page
projections added a second file lifecycle: path-based sessions and rename,
external source validation, projection backups, and a recovery stage after
merge/index. They offered no real external editing, yet damage to them could
block the main save pipeline. The runtime also combined storage orchestration
with application lifecycle and Flutter-facing notifiers; independent
verification, future CLI/MCP clients, and server reuse need a module that reads
and writes a vault without widget dependencies. A separate package would add
versioning and public-API costs before an independent consumer exists.

**Decision.** The verified journal is the only source of saved document state.
Live `pages/*.noetec.json` projections and the page v4 file codec are removed.
Pages are domain objects materialized from merge state; the catalog comes from
current state or the derived index. Page identity, sessions, references, rename
use stable page IDs. Old vaults and sessions are not migrated. A completed local
save follows `outbox + own head → required blobs → journal → merge + index →
complete`. Read and write entry points stay inside the existing package as a
modular monolith; the storage module imports no Flutter, widgets, or application
notifiers; the application adapter converts events into reactive UI state; no
second orchestration path or separate package during the transition. Read-only
opening takes an explicit trust anchor and has no side effects (no local device
identity needed, no writer state or directories, no publishing, no watcher, no
vault modification); writer opening owns lifecycle, saves, sync rounds,
conflict resolution, recovery. Transaction, seal, registry, CAS, merge,
tombstone, unsaved-branch and frontier semantics are unchanged; writer-state
schema may change without migration; cold replay and validated warm cache stay
equivalent. CLI, MCP, server/P2P transports, live collaboration and checkpoints
are separate future work. Windows is the verification platform;
Android, macOS, iOS remain architectural targets, not verified platforms.

**Consequences.**
- One saved-state authority; no external-projection recovery path.
- Save completion no longer depends on writing readable page files.
- Cold and warm restarts materialize pages directly for editor and catalog.
- Independent tools can use the module without the Flutter UI.
- Ordinary external editing and live third-party file workflows are removed; non-application access uses the open journal format and the reference implementation.
- Future platform adapters must address OS constraints without changing deterministic protocol results.

**Alternatives rejected.**
- Mandatory JSON projections: keep inspection but retain path identity, external-source handling, and an unnecessary durable save stage.
- Optional one-way projection mirror: possible future integration, not core.
- Extract a separate Dart package now: premature versioning before an independent consumer.
- Shared SQLite as document authority: rejected with the sync design; SQLite stays local state or a rebuildable cache.

See [storage-engine.md](storage-engine.md).
