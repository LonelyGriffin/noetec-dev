# Roadmap

[**English**](ROADMAP.md) · [Русский](ROADMAP_RU.md)

A date-free overview of Noetec's direction. The live task list, priorities, and
status are in the [Noetec Project](https://github.com/users/LonelyGriffin/projects/1).

Project status and milestone completion do not set the capability lifecycle.
Accepted capabilities remain **ACCEPTED** until the
[coverage audit](https://github.com/LonelyGriffin/noetec-dev/issues/5)
verifies every accepted requirement.

## Current foundation

Noetec has a Windows prototype with a block-based editor, stable page and block
IDs, local-first operation, a signed journal, content-addressed attachments, and
file-based synchronization. Saved pages are materialized from the journal rather
than maintained as live page files.

## Prototype — alpha

Make the Windows prototype reliable enough for personal use.

- Finish basic link and heading editing.
- Introduce local profiles with one recovery phrase and derived vault identities.
- Add trusted owner recovery, recovery receipts, and manual trust.
- Isolate profile sessions and processes for multi-device verification.
- Harden synchronization, recovery, and visual conflict resolution.
- Resolve vault lifecycle gaps and expand verification coverage.

[Alpha milestone](https://github.com/LonelyGriffin/noetec-dev/milestone/1)

## Expansion — beta

Grow the editor into a richer personal knowledge tool: additional block types,
import/export, metadata, search, linked content, templates, task-based calendars,
query views, canvas boards, and page history. Connect vaults through aggregate
views, soft cross-vault references, and shared multiwindow sessions. This stage
is intended for testing with a small group.

[Beta milestone](https://github.com/LonelyGriffin/noetec-dev/milestone/2)

## Sync & collaboration — release candidate

Add server and peer-to-peer synchronization, interoperable roles and access
control, live collaboration, and whole-product end-to-end verification, including
multi-profile and multi-vault access scenarios.

[Release candidate milestone](https://github.com/LonelyGriffin/noetec-dev/milestone/3)

## Later workstreams

These directions remain visible in the Project without a release milestone:

- **Independent tooling:** standalone verification/export, a user CLI, MCP, and
  journal replay checkpoints.
- **Public documentation:** a product website, user guides, template gallery,
  self-hosting, and developer documentation.
- **Platforms:** verified Android, macOS, iOS, and Linux support.

## Development contracts and post-RC direction

Before the first release candidate, internal Noetec protocols and formats are
mutable development contracts changed in place. They do not acquire numeric
component versions or development migration/fallback paths. Required JSON
markers are exactly `v: dev`; SQLite development databases use fixed
`PRAGMA user_version = 0` with complete structural validation. Merge-semantic
changes explicitly invalidate development caches and verify cold/warm
equivalence.

The following is **non-normative future direction, not implemented behavior**.
It distinguishes reading old formats, activating new write semantics, and
physically migrating storage. Safe additive extensions that old readers can
ignore without losing convergence or security need no version bump, transition,
or migration. Append-only incompatible changes may use self-describing versioned
envelopes with an authenticated capability/epoch boundary: old segments remain
byte-for-byte verifiable under their original rules, and only later segments use
new semantics after writers are coordinated and old clients stop. Structural,
trust, or identity changes that cannot safely append an epoch require explicit
migration with backup and coordinated writer cutover. Old history is never
automatically rewritten or re-signed as a default upgrade path.

Exact release markers, compatibility, capability negotiation, transition
authorization, rollback protection, mixed-device behavior, migration, and
downgrade policy require a separate owner decision and accepted pre-RC design.
They are not implied by the development contract.

## Planning workflow

Planned product and engineering Issues live in the
[development repository](https://github.com/LonelyGriffin/noetec-dev/issues).
Community bug reports and proposals may remain in the repository where they were opened;
they are triaged in the same Project. Pull requests link to the relevant Issue.
