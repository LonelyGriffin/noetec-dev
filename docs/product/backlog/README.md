# Product and Engineering Backlog

This directory records known unresolved work that must remain visible outside
rollout plans and release notes. Each item has its own file and stable ID. A backlog
item is not an accepted product requirement or a claim about current implementation
coverage. Update the item and its index entry when its status changes.

## Open

| ID | Problem | Priority | Affected area |
|---|---|---|---|
| [BACKLOG-001](BACKLOG-001-restore-seed-owner-trust.md) | Seed recovery does not establish the vault owner trust binding | High for multi-device recovery | Onboarding, sync security, multi-device setup |
| [BACKLOG-002](BACKLOG-002-fix-spec-references-in-code.md) | Dart comments in `noetec` still reference removed documentation paths and a stale skill name | Medium | `noetec` repository |
| [BACKLOG-003](BACKLOG-003-end-to-end-product-tests.md) | No end-to-end tests for the app together with the server | Low until a server exists | Testing, server |
| [BACKLOG-004](BACKLOG-004-verify-spec-implementation-coverage.md) | Accepted capabilities lack a requirement-by-requirement implementation coverage audit | Medium | Specifications, tests, all affected repositories |
| [BACKLOG-005](BACKLOG-005-align-architecture-with-code.md) | Architecture documents contain factual mismatches with the current code | Medium | Architecture documentation |
| [BACKLOG-006](BACKLOG-006-define-normative-terminology.md) | Specialized normative terms lack unambiguous implementable and testable definitions | High | Specifications, reference documents, conformance tests |
| [BACKLOG-007](BACKLOG-007-define-permissions-vocabulary.md) | Broad permission categories do not define interoperable authorization decisions | High | Sync security, specifications, tests |
| [BACKLOG-008](BACKLOG-008-resolve-vault-lifecycle-edge-cases.md) | Vault lifecycle behavior is underspecified at filesystem and recovery boundaries | Medium | Vault management, onboarding, tests |
| [BACKLOG-009](BACKLOG-009-current-format-wording.md) | Documentary version-axis wording obscures the current effective formats and architecture | Low | Product, architecture, specifications, reference prose |
