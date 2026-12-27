# BACKLOG-002: Update documentation references in the noetec repository

[Back to the backlog](README.md)

## Problem

Documentation moved from `noetec/docs/` to this workspace: specs and contracts
became OpenSpec specs and reference documents, ADRs were converted into specs and
architecture documents, and product documents live in `docs/product/`. The current
search finds 74 matching lines in 60 Dart files in `repositories/noetec` that still
point to `docs/contracts/...`, `docs/specs/...`, or `docs/decisions/...`, which no
longer exist there. No Markdown files remain in that measured reference set.

The comment in `repositories/noetec/scripts/run_integration_tests.dart` also names
the stale `integration-testing` skill; its actual name is
`noetec-integration-testing`.

## Wanted outcome

- Every such reference names the new document by a stable identifier (for example
  the capability or reference name) rather than a relative path.
- `noetec/docs/README.md` and `AGENTS.md` carry one table mapping each identifier to
  its location in the workspace.
- Pointers to the deleted `STORAGE_REDESIGN_PLAN.md` and
  `JOURNAL_ONLY_ENGINE_PLAN.md` are replaced with the relevant architecture
  document or removed.
- The integration-test runner comment names `noetec-integration-testing` instead
  of `integration-testing`.

## Notes

- Comments only; do not change behavior, wire formats, or signing inputs.
- Find the path references with
  `rg "docs/(contracts|specs|decisions)" repositories/noetec` and check the skill
  name separately in `scripts/run_integration_tests.dart`.
