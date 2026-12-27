# Block operations: identity and property treatment

Normative reference for the `page-editing` capability (requirement "Block operations preserve or assign identities as defined"). Status: ACCEPTED, same as `page-editing`.

| Operation | Identity | Properties |
|---|---|---|
| Move or one-to-one conversion | Preserve | Preserve |
| Wrap | New container ID; preserve children | Children retain theirs; no automatic inheritance |
| Split | First result retains ID; others new | First retains; others empty unless specified |
| Merge | First in document order survives; others retire | Survivor retains; retired owners require resolution |
| Unwrap | Container retires; children survive | Children retain; container requires resolution |
| Copy | All copied block IDs new | Copy |
| Clear text | Preserve | Preserve |
| Delete | Retire through a tombstone | Explicit deletion |

## Notes

- Container merging does not implicitly merge child paragraphs. Moved children retain IDs.
- Converting a paragraph to a list wraps the existing paragraph in new list/item containers rather than assigning its ID to either container.
- Copying unknown typed content creates new outer IDs while preserving the payload and not inventing descendant identities or replacing URI-looking strings.
- Operations requiring interpretation of unknown references or structure are not applicable without an explicit supported mapping.
- An operation MUST define treatment of properties on retired owners. Conflicting unknown properties MUST NOT be silently discarded or merged by invented rules. An operation without a defined lossless or explicit property-resolution outcome is not applicable.
