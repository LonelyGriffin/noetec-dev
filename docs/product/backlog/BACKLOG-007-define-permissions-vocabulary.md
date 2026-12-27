# BACKLOG-007: Define an interoperable permissions vocabulary

[Back to the backlog](README.md)

## Problem

The current sync-security rules describe only broad `write` and `admin` categories.
They do not enumerate concrete permission identifiers or map operations to those
permissions. Independent implementations therefore cannot make interoperable
authorization decisions.

## Scope

Define the permission model across the normative sync-security reference and
capability specification, including registry representation, operation mapping,
owner-only restrictions, unknown-permission handling, and conformance tests.

## Wanted outcome

- Assign a stable, concrete identifier to every permission that can be granted.
- Provide a complete operation-to-permission mapping for registry changes,
  content writes, invitations, recovery-related operations, device and user
  revocation, and any other protected operation.
- Enumerate operations that are owner-only and state explicitly whether a grant
  can ever authorize them for a non-owner.
- Define deterministic behavior for unknown or unsupported permissions, including
  registry handling and authorization failure behavior; unknown permissions must
  not silently expand access.
- Update the normative reference and specification together, with section
  cross-references, examples, and no contradictory broad-category shorthand.
- Add test vectors and implementation tests covering every permission, protected
  operation, owner-only rule, revoked identities/devices, and unknown values.

## Acceptance criteria

- An independent implementation can determine the required permission and result
  for every protected operation from the normative text alone.
- All concrete identifiers and their serialized representation are specified and
  covered by positive and negative interoperability vectors.
- Owner-only restrictions and unknown-permission behavior are deterministic and
  fail closed against unauthorized access.
- The reference, capability requirements, examples, and automated tests agree.
- Any change to existing wire semantics, registry bytes, or signing inputs is
  called out explicitly and receives separate owner approval rather than being
  introduced as terminology cleanup.
