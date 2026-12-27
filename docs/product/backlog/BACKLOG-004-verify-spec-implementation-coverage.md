# BACKLOG-004: Verify specification implementation coverage

[Back to the backlog](README.md)

## Problem

Capabilities now use the lifecycle `DRAFT → ACCEPTED → IMPLEMENTED`. The accepted capabilities still need an explicit coverage audit: their previous migration notes said "implemented for new vaults", but that phrase alone does not verify every requirement and scenario.

## Wanted outcome

- Map every accepted requirement and scenario to its automated or manual verification in the relevant repository.
- Run the applicable checks and record concrete coverage gaps as engineering work.
- Mark a capability `IMPLEMENTED` only when all its accepted requirements are implemented and verified. Until then it remains `ACCEPTED`, including when implementation is partial.
- Include `page-editing` and `vault-management`, which the owner accepted after
  review, in the same coverage audit.
- After a later accepted requirements change, return the affected capability to `ACCEPTED` until the new behavior is verified.

## Notes

- Cover all six accepted capabilities: `vault-management`, `page-editing`,
  `saved-synchronization`, `sync-transactions`, `sync-security`, and
  `content-addressed-blobs`.
- This is verification work, not permission to rewrite requirements to match the current code.
