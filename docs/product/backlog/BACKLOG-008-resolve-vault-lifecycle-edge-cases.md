# BACKLOG-008: Resolve vault lifecycle edge cases

[Back to the backlog](README.md)

## Problem

Vault lifecycle behavior is underspecified at filesystem and recovery boundaries.
Missing directories, stale recent entries, non-portable names, partial creation
failures, and rename semantics can otherwise produce inconsistent UI state or
platform-dependent behavior.

## Scope

Resolve and specify the following cases:

- Auto-opening the last vault when its directory is missing: define the visible
  error or fallback, which vault opens next, and how a retry or another selection
  works without an auto-open loop.
- Failed or dead recent-vault entries: define when they remain visible, when they
  are removed, what diagnostic/recovery action is offered, and which failures must
  not erase an entry.
- Portable creation-name validation: define one interoperable rule for directory
  separators, reserved device/file names, trailing dots and spaces, empty names,
  and other cross-platform restrictions, with a clear validation error.
- Filesystem creation failures: define error reporting, cleanup or retention of
  partial directories, and whether local manifest, writer state, recent entries,
  and auto-open state may be written.
- Rename semantics: record explicitly that rename is display-only and leaves the
  vault directory unchanged, including the visible name/path shown afterward.

The separate recent-vault display decision is already made: an entry requires
both a path and a last-accessed value. That rule is not an open question in this
item.

## Wanted outcome

- Vault-management requirements give deterministic UI and filesystem outcomes
  for every listed success and failure path.
- Creation uses portable names and fails safely without reporting a usable vault
  or leaving misleading recent/auto-open state.
- Recent-entry recovery never requires silently copying local state or repeatedly
  opening a known-missing directory.
- Display-only rename is visible and testable, with no unexpected directory move.

## Acceptance criteria

- Requirements and user-facing documentation cover missing-last-vault auto-open,
  stale-entry retention/removal, portable name validation, creation failures, and
  display-only rename.
- Tests cover each portable-name rejection class, representative filesystem
  failures and cleanup, missing-directory recovery, and retry behavior.
- Tests verify that failed creation does not produce a false usable/recent vault
  and that rename changes only the display name, not the directory.
- The already decided path-plus-last-accessed display rule remains intact and is
  not reopened by this work.
