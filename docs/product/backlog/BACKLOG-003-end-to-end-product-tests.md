# BACKLOG-003: End-to-end tests across the whole product

[Back to the backlog](README.md)

## Problem

Integration tests live inside the `noetec` repository and cover the app alone.
Once the server exists, nothing verifies the product as a whole: the app syncing
through the server, and the same behavior across app versions.

## Wanted outcome

- A place for cross-repository end-to-end tests (a separate repository or a
  dedicated package) that starts a server, runs one or more app instances, and
  checks the sync and recovery specs end to end.
- A skill that describes how to run them, next to the existing
  `noetec-integration-testing` skill.

## Notes

- Blocked until a server implementation exists.
- Decide repository placement when the server repository is created.
