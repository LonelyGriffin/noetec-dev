# Roadmap

[**English**](ROADMAP.md) · [Русский](ROADMAP_RU.md)

A date-free overview of the development phases and the state of each piece.
This is a "living" document: the structure, statuses, and level of detail change
as development goes on.

Implementation checkmarks and Windows milestone verification below do **not** set
the capability lifecycle status. All six capabilities — `vault-management`,
`page-editing`, `saved-synchronization`, `sync-transactions`, `sync-security`, and
`content-addressed-blobs` — remain **ACCEPTED** pending the
requirement-by-requirement audit in
[BACKLOG-004](backlog/BACKLOG-004-verify-spec-implementation-coverage.md); existing
implementation or milestone acceptance alone does not make a capability
**IMPLEMENTED**.

## Status

- ✅ Done
- 🔨 Now — in progress
- 🔜 Soon — up next
- ⏳ Later — planned for the future

## 🔨 Prototype (alpha version)

Getting the app to a usable prototype on Windows, the platform verified so far.
Plan to test and use it only myself for now.

- ✅ Foundation
  - ✅ Vault management — create/open block-centric journal-only vaults (no legacy-vault migration)
  - ✅ Block-based page model with stable page and block IDs
  - ✅ Local-first, offline-first operation
- 🔨 Basic editor functionality
  - ✅ Basic page/block editor — create, edit, and rename pages by stable page ID
  - ✅ Text editing — selection, clipboard, IME/keyboard/pointer input
  - 🔨 Editor block coverage and round-trip
    - ✅ Text paragraph
    - 🔨 Link
    - 🔜 Header
- 🔨 Basic sync & user system
  - ✅ Device and user identity with signed registries
  - 🔨 Signed journal sync engine — saved-state merge, verification, and recovery; hardening continues
  - 🔨 Manual conflict resolution — merge/resolution engine exists; visual resolution UX remains
  - 🔨 End-to-end sync hardening and verification
  - 🔜 Seed recovery must establish owner trust binding — [BACKLOG-001](backlog/BACKLOG-001-restore-seed-owner-trust.md)
- ⏳ QoL & UI/UX
  - ⏳ Rework the prototype UI into a polished, friendly interface
  - ⏳ Quality-of-life improvements — smoother editing, shortcuts, visual feedback
  - ⏳ User scope settings
  - ⏳ Onboarding and empty states for new users
- ⏳ Polishing and release
  - ⏳ Expand the integration test suite for the prototype scope (currently 5 Windows integration files)
  - ⏳ Refactoring and polish app architecture
  - ⏳ Polish and stabilize the prototype behavior

## ⏳ Expansion (beta version)

An app with rich functionality and full features. I'm planning to test it out with a small, close circle of people.

- ⏳ Full block editor and text-format interoperability
  - ⏳ Extend the editor to full block coverage, with Markdown import/export (future, currently unimplemented)
    - ⏳ lists
    - ⏳ tasks (simple checkboxes)
    - ⏳ code
    - ⏳ quotes
    - ⏳ tables
    - ⏳ callouts
  - ⏳ Tags system
  - ⏳ Slash-commands
  - ⏳ Embeds
  - ⏳ Mathematics formulas
- ✅ Core rebuildable derived SQLite index and warm-restart cache
- ⏳ Meta-properties — status, start/end dates, custom properties
- ⏳ Search
- ⏳ Block references and backlinks
- ⏳ Templates — note and block
- ⏳ Native task blocks
- ⏳ Event handling
- ⏳ Built-in calendar
- ⏳ Agenda views
- ⏳ Board canvas
- ⏳ Query blocks
  - ⏳ Outliner
  - ⏳ Table
  - ⏳ Kanban
  - ⏳ Timeline
- ⏳ Pages history navigation

## ⏳ Sync & collaboration (release candidate)

To create an app that fits a wide audience and different use cases. Server
sync, P2P transport, and live collaboration are deferred and are not
implemented today; devices currently exchange `.sync` contents as files.

- ⏳ Server-based sync — self-hosted or hosted durable replica and central services, with the same verified client-side merge
- ⏳ Teams, roles, and access control (requires server sync)
- ⏳ Peer-to-peer sync — devices synchronize directly
- ⏳ Live collaboration — real-time co-editing (deferred; approach to be designed)
- ⏳ Plugins ecosystem

## ⏳ Independent tooling and data portability (future)

None of the capabilities below are implemented today. The in-process read-only
`VaultReader` module exists, but standalone verification/export tools, a user
CLI, import/export, and MCP are still future work.

- ⏳ Independent verify/export — standalone tools built on the engine module to verify vault journals and export readable content outside the Flutter app
- ⏳ User CLI for verification, export, and related operations
- ⏳ Import/export — Markdown and other user-facing import/export formats
- ⏳ MCP server and skills on top of the engine API
- ⏳ Checkpoints — separately designed replay optimization; current bootstrap/catch-up replays verified journal history with a rebuildable warm cache

## ⏳ Public Documentation

The public-facing material that makes the app discoverable and usable.

- ⏳ Marketing website with feature showcases, setup variants and release notes
- ⏳ Comprehensive user manual and comprehensive video/visual guides
- ⏳ Interactive templates gallery and community-driven showcase
- ⏳ Self-hosting deployment guides and API/developer documentation

## ⏳ Cross platform adaptation

Windows is the verified platform. Android, macOS, and iOS are architectural
targets without build-confirmed support; each platform's build and verification
work is a separate future task.

- ⏳ Android
  - ⏳ Android build, SQLite packaging, lifecycle/IME/runtime checks, and platform adapters
  - ⏳ Android e2e tests on emulators or devices
- ⏳ macOS
  - ⏳ macOS build, SQLite packaging, and sandbox/key/file coordination checks
- ⏳ iOS
  - ⏳ iOS build, SQLite packaging, and key/file coordination and device checks
- ⏳ Linux
