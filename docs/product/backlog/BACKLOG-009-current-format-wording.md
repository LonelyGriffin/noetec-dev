# BACKLOG-009: Use current-format wording in documentary text

[Back to the backlog](README.md)

## Problem

Documentary wording presents the current sync format, content-addressed blobs
format, and application architecture as parallel items on an “architecture v1 /
sync v3 / blobs v1” version axis. The owner wants the documentation to describe
these simply as the current effective formats and architecture, without a
historical version-based narrative.

## Scope

Inventory and rewrite documentary phrases such as `version 1 of this architecture`,
`in v1`, status/version claims, and related retention text that frame current
behavior as one parallel version among others. Apply consistent current-format
wording across product, architecture, capability specifications, and the
documentary prose of normative reference documents.

This is a prose task only. Actual wire fields, serialized file formats, stable
format/reference identifiers, and signing inputs are operative protocol data, not
documentary version-axis wording.

## Wanted outcome

- Describe the sync format, blobs format, and architecture as the current
  effective definitions without the parallel architecture-v1/sync-v3/blobs-v1
  narrative.
- Remove or rewrite stale status, version, and retention prose that exists only to
  support that documentary narrative.
- Keep technically necessary version fields and format identifiers where they
  define parsing, compatibility, signatures, or on-disk bytes; explain them as
  such rather than deleting them indiscriminately.
- Record the inventory and classify ambiguous matches before editing so protocol
  meaning is not accidentally changed.

## Acceptance criteria

- A documented search inventory covers the example phrases and related
  version-axis/retention wording, and each match is classified as documentary or
  operative format language.
- Current documentary text no longer presents architecture v1, sync v3, and blobs
  v1 as parallel architecture narratives; remaining version mentions have a
  concrete wire-format, file-format, compatibility, or historical purpose.
- Links and section references still resolve after the wording cleanup.
- No Dart code, protocol bytes, serialized values, signing inputs, or operative
  format behavior changes under this item. Any such change requires separate,
  explicit owner approval.
