# BACKLOG-006: Define normative terminology

[Back to the backlog](README.md)

## Problem

Normative documents use specialized terms without one precise, shared definition.
Readers cannot reliably implement or test behavior when a term's meaning depends
on surrounding prose, an example, or knowledge of the current implementation.

## Scope

Define each of the following, or replace it with clearer normative language:

- rotation twins;
- sealed spanning finalization;
- home block and home page;
- explicitly defined protocol marker;
- shared canonical domain comparison;
- shared canonical JSON codec and escaping profile;
- restricted order-key schema;
- catalog;
- HLC, including its expansion at first use;
- related conformance vocabulary, including requirement levels and the meanings
  of valid/invalid, accept/reject, and canonical/equivalent where those terms are
  used normatively.

## Wanted outcome

- Give every retained term one unambiguous definition with its inputs, outputs,
  boundary conditions, and observable conformance result.
- Add stable section references from normative uses to the defining section;
  avoid definitions that exist only in examples or implementation commentary.
- Define the shared canonical comparison and JSON rules precisely enough for
  independent implementations to produce the same result, including escaping and
  rejected inputs.
- State the restricted order-key schema and catalog membership explicitly rather
  than by reference to current code.
- Expand `HLC` as “Hybrid Logical Clock” at its first use in each self-contained
  normative document.
- Replace ambiguous terminology where a precise shared definition cannot be
  retained.

## Acceptance criteria

- Every listed term is either defined in a stable normative section or removed in
  favor of explicit language, and every normative use points to that definition.
- Definitions include implementable validation rules and testable examples or
  vectors for boundary and failure cases.
- Independent implementations can determine the same accept/reject and
  canonical/equivalent outcomes from the text alone.
- Terminology cleanup does not silently change protocol semantics, serialized
  bytes, signing inputs, or file formats. Any such semantic change requires a
  separate, explicit owner-approved change.
