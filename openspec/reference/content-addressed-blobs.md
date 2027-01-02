# Noetec Content-Addressed Blobs

> Normative reference for the `content-addressed-blobs` capability.
> Section numbers are stable: requirements in `openspec/specs/content-addressed-blobs/spec.md` cite them.

**Status: accepted target contract. Implementation exists for new vaults, but
the capability remains ACCEPTED pending the
[requirement-by-requirement coverage audit](https://github.com/LonelyGriffin/noetec-dev/issues/5).**

This contract defines transport-independent immutable whole-file attachment objects
and their references. Object semantics apply to any transport; current verified
transport coverage is file synchronization only. Transaction semantics are defined
in [sync transactions](sync-transactions.md) (capability `sync-transactions`).

**MUST**, **MUST NOT**, **SHOULD**, and **MAY** have their RFC 2119 and RFC 8174
meanings.

## 1. Object identity

An object is the complete original byte sequence of one file. The current
development contract uses SHA-256. The logical identity is the ordered pair
`(algorithm, hash)` where
`algorithm` is `sha256` and `hash` is the full 64-character lowercase hexadecimal
digest of the exact object bytes.

Original filename, extension, MIME, creation time, and other descriptive metadata
are not identity. Two references with different metadata MAY identify the same
object. Changing one byte produces a different object.

The hash proves integrity. It does not prove authorship, confidentiality,
availability, or freshness. A signed transaction MUST bind each blob reference to
its author and intended block semantics.

## 2. Storage layout

The vault-wide object path is:

```text
.sync/blobs/sha256/<prefix>/<fullHash>
```

`prefix` is the first two lowercase hexadecimal characters of `fullHash`. The full
filename remains the complete hash. A hash MUST be validated as exactly 64
lowercase hexadecimal characters before it is used in a filesystem path;
separators, traversal, and alternate encodings are invalid.

All authorized devices use the same namespace. Per-device duplication is not part
of object identity.

## 3. References

A typed block reference has this logical form:

```json
{
  "algorithm": "sha256",
  "hash": "<64 lowercase hex characters>",
  "size": 182736,
  "mime": "image/png",
  "name": "diagram.png"
}
```

`algorithm`, `hash`, and `size` are required. `size` is the exact byte length of
the original object. `mime` and `name` are descriptive and untrusted until the
application applies its own preview/security rules.

Unknown reference members MUST be preserved. Readers MUST reject malformed hashes,
unsafe sizes, and type-confused known members rather than guessing an object.

## 4. Publication

A writer MUST:

1. read the source incrementally rather than requiring the entire object in memory;
2. write to a temporary file on the target filesystem;
3. compute and verify the full hash and byte size;
4. close the temporary file and publish it with an atomic rename when supported;
5. treat an already existing object with the same verified identity as success;
6. publish the required object before publishing a transaction that references it.

A reader or downloader MUST use the same temp/verify/publish boundary. A partial or
hash-mismatched object MUST NOT become visible under its final content-addressed
name.

Repeated publication and duplicate delivery are idempotent. Two devices publishing
the same valid object produce the same bytes and path.

## 5. Delivery and pending objects

Transports MAY deliver a signed transaction before its referenced object. The
reader MUST retain the valid transaction and represent the attachment as pending
or unavailable. This condition is not a signature failure and MUST NOT cause the
transaction to be rejected or partially applied.

The object becomes available only after its size and hash verify. A reader MAY
request it again from the shared folder, server, or peers. A permanently missing
object is an availability failure; a different object MUST NOT be substituted.

Publishing the object before its transaction reduces pending states but does not
eliminate transport reordering.

## 6. Mutation and retention

Objects are immutable. Editing an attachment creates a new object and a new block
reference; it does not modify the old object.

Objects are retained indefinitely under the current development contract.
Current-state reachability alone MUST NOT be used to delete an object because
historical transactions may still reference
it. Orphaned objects left by an interrupted publication MAY be considered only by
a future explicit retention protocol with history-wide reachability and safety
rules.

Chunking, pack files, destructive GC, and encryption-aware content hashing are
outside the current development contract.

## 7. Compatibility

Each reference identifies its hash algorithm explicitly. A different hash
algorithm or chunked representation requires an algorithm-specific contract.
Readers MUST NOT infer the algorithm from hash length or silently accept a
truncated digest.

Compression or encryption changes the definition of stored bytes and requires a
separate encoding profile. The current development contract stores the original
bytes without an application-mandated compression or encryption envelope.

## 8. Conformance evidence

Tests MUST cover:

- known SHA-256 vectors and streaming versus one-shot hashing;
- identical content deduplication and different content separation;
- case-sensitive canonical paths and traversal rejection;
- interrupted writes and hash/size mismatches;
- repeated and concurrent publication of the same object;
- reference-before-object delivery and later recovery;
- preservation of historical references and unknown reference members;
- Windows and POSIX filesystem boundaries.
