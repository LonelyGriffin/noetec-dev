# page-editing Specification

## Purpose
Defines application behavior for editing and saving Noetec pages: editing guarantees, identity establishment, block operations, occurrences and references, unsaved editing base and saved conflicts, and save and recovery.

Status: ACCEPTED.

The signed `.sync` journal is the source of truth for page data. Pages are domain objects materialized from merge state and addressed by stable page IDs; the catalog comes from the writer's current state or derived index. Saved synchronization and crash behavior is defined in the `saved-synchronization` capability; wire formats are in `sync-transactions` and `sync-security`.

MUST and MUST NOT have their RFC 2119 and RFC 8174 meanings.

## Requirements

### Requirement: Block tree and page structure
The system SHALL model one logical block tree per vault in which a page is a root block with `type=page`, a virtual vault root contains the page roots, and every block has a full stable ID and exactly one structural parent. Page titles SHALL be display metadata, not identity or filesystem names.

#### Scenario: Page identity is independent of title
- **GIVEN** a page with a stable page ID
- **WHEN** the page title is changed
- **THEN** the page ID and the identities of its blocks are unchanged

### Requirement: Spatial placement and query results
The system SHALL NOT materialize query results into the block tree, and SHALL associate spatial placement with a `(viewId, blockId)` context rather than with universal coordinates on a block.

#### Scenario: Query rendering does not alter the tree
- **GIVEN** a query block that renders results from other blocks
- **WHEN** the page is displayed
- **THEN** the rendered results are occurrences and are not added to the block tree

### Requirement: Block schema validation
The system SHALL reject block data containing duplicate identities, invalid parents, cycles, duplicate JSON keys, unsafe numbers, or invalid encodings, and SHALL preserve unknown fields and typed payloads that are otherwise valid.

#### Scenario: Cycle is rejected
- **GIVEN** block data in which a block is its own ancestor
- **WHEN** the data is validated
- **THEN** it is rejected

#### Scenario: Unknown fields survive
- **GIVEN** a block with unknown fields and an unknown typed payload
- **WHEN** it is read and written back by a supported edit of another field
- **THEN** the unknown fields and payload are preserved

### Requirement: Operations preserve content, identities, and properties
Every operation MUST preserve content, identities, and properties except for changes explicitly defined by that operation, including when editing unknown or opaque typed payloads.

#### Scenario: Edit unknown typed content
- **GIVEN** an unknown typed block with properties
- **WHEN** the user performs a supported edit, saves, and reopens the page
- **THEN** the payload, block ID, properties, and unknown members are preserved

### Requirement: Unknown typed content stays inspectable
Operations requiring unknown semantics SHALL NOT be applicable without a defined mapping. Unknown typed content MUST remain available for inspection and recovery and MUST NOT be silently downgraded to plain text.

#### Scenario: Operation needing unknown semantics
- **GIVEN** an unknown typed block
- **WHEN** an operation requires interpreting its unknown semantics and no mapping is defined
- **THEN** the operation is not applicable
- **AND** the block remains available for inspection and recovery as unknown typed content

### Requirement: Pages are addressed by stable IDs and reading does not establish identity
The system SHALL address pages, sessions, and semantic references by stable page IDs rather than file paths, and SHALL read and write pages through the engine by page ID. Reading a page through the engine SHALL NOT modify saved state or establish missing identities.

#### Scenario: Read without establishing identity
- **GIVEN** a materialized page with missing identities and unknown typed content
- **WHEN** the page is opened for reading through the engine by page ID
- **THEN** saved state is not modified and no persistent identities are established

### Requirement: Identity ambiguity and retired identities
Page-identity ambiguity MUST NOT be resolved by file path or renumbering. Retired identities MUST NOT be reused. Content similarity MUST NOT recover a retired or missing ID. An unrelated edit MUST NOT establish an opaque identity by rewriting an unsupported region.

#### Scenario: Unrelated edit near an unsupported region
- **GIVEN** a page containing an unsupported region without identity
- **WHEN** the user makes an unrelated edit and saves
- **THEN** no opaque identity is established for the unsupported region and the region is not rewritten

### Requirement: Block operations preserve or assign identities as defined
The system SHALL treat identity and properties for move, one-to-one conversion, wrap, split, merge, unwrap, copy, clear text, and delete as defined in `openspec/reference/block-operations.md`, including that container merging does not implicitly merge child paragraphs, moved children retain IDs, and converting a paragraph to a list wraps it in new list/item containers.

#### Scenario: Paragraph converted to a list
- **GIVEN** a paragraph block with ID P
- **WHEN** the user converts it to a list
- **THEN** new list and item containers with new IDs are created
- **AND** the existing paragraph retains ID P as the wrapped child

#### Scenario: Split retains the first ID
- **GIVEN** a block with ID B and properties
- **WHEN** the block is split
- **THEN** the first result retains ID B and its properties
- **AND** other results receive new IDs and empty properties unless specified

### Requirement: Copying unknown typed content
Copying unknown typed content SHALL create new outer IDs while preserving the payload, SHALL NOT invent descendant identities, and SHALL NOT replace URI-looking strings. Operations requiring interpretation of unknown references or structure are not applicable without an explicit supported mapping.

#### Scenario: Copy of an unknown typed block
- **GIVEN** an unknown typed block whose payload contains URI-looking strings
- **WHEN** the block is copied
- **THEN** the copy has new outer IDs
- **AND** the payload is identical with no new descendant identities and no replaced strings

### Requirement: Property treatment on retired owners
An operation MUST define treatment of properties on retired owners. Conflicting unknown properties MUST NOT be silently discarded or merged by invented rules. An operation without a defined lossless or explicit property-resolution outcome is not applicable.

#### Scenario: Merge with conflicting unknown properties
- **GIVEN** two blocks being merged that carry conflicting unknown properties and no defined resolution
- **WHEN** the merge is attempted
- **THEN** the operation is not applicable and the properties are not silently discarded or merged

### Requirement: Occurrences of a home block
Reference and query blocks SHALL render occurrences of a home block without adding a structural parent. Editing text or properties through an occurrence SHALL edit the home block. Structural operations SHALL be available only in the home page.

#### Scenario: Edit through an occurrence
- **GIVEN** a reference block rendering an occurrence of a home block on another page
- **WHEN** the user edits its text through the occurrence
- **THEN** the home block's text changes
- **AND** no structural parent is added

### Requirement: Reference retargeting
Known merges SHALL retarget absorbed targets to the survivor. Unwrap or delete alone SHALL NOT retarget a container to its first child. Explicit target replacement and cross-page moves SHALL update affected semantic references throughout the vault, including unopened pages. Destination ID collisions SHALL block a move without silent renumbering. Reference updates MUST NOT change non-reference text by string replacement.

#### Scenario: Move a referenced block between pages
- **GIVEN** a block referenced by an unopened page and no destination ID collision
- **WHEN** the user moves the block to another page and saving succeeds
- **THEN** its block ID and properties survive and all affected semantic references target its new address
- **AND** URI-looking non-reference text remains unchanged

#### Scenario: Destination ID collision
- **GIVEN** a block moved to a page that already contains a block with the same ID
- **WHEN** the move is attempted
- **THEN** the move is blocked and no ID is silently renumbered

### Requirement: Copy and references
Copy-internal references SHALL target the copies; references to outside content and incoming references outside the copy SHALL remain unchanged.

#### Scenario: Copy a block range containing an internal reference
- **GIVEN** a copied range in which one block references another block inside the range and a block outside referencing a copied block
- **WHEN** the copy is made
- **THEN** the internal reference in the copy targets the copied block
- **AND** references to outside content and incoming references from outside remain unchanged

### Requirement: Unsaved edits stay on their saved base
An unsaved edit SHALL remain attached to the saved value version from which editing started. Incoming synchronization MUST NOT silently rebase, discard, or replay that edit onto a different version. The editor SHALL represent the original saved version plus the local unsaved branch above it, and every save SHALL record base references to the versions from which editing started, including metadata-only changes.

#### Scenario: Remote saved revision on the original base
- **GIVEN** a local unsaved edit is based on saved version A and a remote saved revision B for the same field arrives from the same base
- **WHEN** the local edit is saved and merged with B
- **THEN** the local transaction bases its changes on A rather than B
- **AND** the concurrent values remain available for explicit conflict resolution

### Requirement: Independent fields merge on save
When an unsaved branch is saved, independent changes to different fields MUST be preserved, and unchanged fields MUST NOT overwrite a remote value merely because the whole block was saved locally.

#### Scenario: Concurrent independent fields
- **GIVEN** two devices based on the same block version
- **WHEN** one changes content and the other changes one property
- **THEN** the merged block contains both changes without a whole-block winner

### Requirement: Concurrent same-field changes produce a visible conflict
Concurrent changes to the same content or conflict-policy property SHALL produce a visible conflict containing the competing versions and their base. Automatic three-way merging is not an authoritative saved merge operation. A property SHALL follow its declared conflict or LWW policy; an unknown required policy MUST NOT be guessed, and a user-defined property without a specialized schema SHALL use conflict preservation.

#### Scenario: Concurrent content conflict
- **GIVEN** two devices change the same content concurrently
- **WHEN** their saved transactions synchronize
- **THEN** both versions and their base remain available for visual resolution

### Requirement: Saved conflict resolution
A saved conflict SHALL NOT create a user-visible branch. Resolution SHALL produce a new ordinary saved transaction identifying every resolved version, and other devices SHALL accept that resolution automatically. If another device's concurrent value is exactly equal to the resolution, no additional visible conflict SHALL be created and the versions SHALL remain equivalent for later edits. A different concurrent value SHALL create a new conflict requiring another explicit resolution.

#### Scenario: Resolution applied without another automatic merge
- **GIVEN** a visible content conflict between two versions
- **WHEN** a user saves a resolution covering both versions
- **THEN** other devices apply the resolution without another automatic content merge

#### Scenario: Equivalent concurrent resolution
- **GIVEN** a saved resolution and a concurrent version with exactly equal values
- **WHEN** they synchronize
- **THEN** no additional visible conflict is created
- **AND** later edits based on either equivalent version behave identically

#### Scenario: Different concurrent value after resolution
- **GIVEN** a saved resolution and a concurrent version with a different value
- **WHEN** they synchronize
- **THEN** a new conflict is created requiring another explicit resolution

### Requirement: Editor actions replay deterministically
Editor actions and their recovery records MUST contain every ID they create. Replaying the same actions MUST produce the same identities and domain state as the original editing session.

#### Scenario: Replay of block-creating actions
- **GIVEN** recorded editor actions that created blocks
- **WHEN** the actions are replayed
- **THEN** the same IDs and domain state result

### Requirement: Atomic save of an operation and its reference updates
An operation and its induced cross-page reference updates SHALL form one logical transaction. Completed saving and crash recovery MUST leave either the prior state or the complete result, not an arbitrary subset. Unavailable pages, unsafe writes, or failed merge/index updates MUST NOT be reported as successful completion. Resource limits and invalid encodings MUST NOT result in truncated or lossy documents being saved as complete.

#### Scenario: Recovery of a cross-page operation
- **GIVEN** an operation changes a page and references in other pages
- **WHEN** saving is interrupted and crash recovery completes
- **THEN** either the prior state or the complete operation result remains in merge-state and materialized pages, never a partial result

### Requirement: Page saves follow the synchronization completion contract
The signed `.sync` journal SHALL be the durable authority for saved page data; live JSON page files SHALL be neither written nor read. Durable publication order and recovery mechanics SHALL follow `sync-transactions` §12. The editor SHALL report a page save as complete only when `saved-synchronization` defines it as fully successful; journal publication alone MUST NOT be presented as completed saving.

#### Scenario: Interruption between journal publication and merge/index completion
- **GIVEN** a transaction and seal are durable in the journal but merge-state or the derived index is not yet updated
- **WHEN** a crash occurs
- **THEN** the editor reports recovery pending, not data loss or ordinary successful completion
- **AND** recovery resumes idempotently according to `saved-synchronization`

### Requirement: Local state classification
Writer state and the derived index SHALL preserve the local-state boundaries defined by `saved-synchronization`: unsaved branches and writer state are irreplaceable, while the derived index is rebuildable. Remote saved revisions SHALL be compared through base coverage and field conflict policy, never through file revisions or paths.

#### Scenario: Derived index deleted
- **GIVEN** a vault with an unsaved branch
- **WHEN** the derived index is deleted
- **THEN** the index is rebuilt from the journal and the unsaved branch and writer state remain

### Requirement: Verification scope
Acceptance of this specification SHALL require reproducible read → edit → save → reopen scenarios through the engine by page ID, canonical JSON and transaction wire vectors, and operation/save/recovery cases covering the normative rules of this specification and the `saved-synchronization` capability, including invalid and boundary inputs. Verification SHALL NOT require or generate live page files.

#### Scenario: Verification without live page files
- **GIVEN** the verification suite
- **WHEN** it runs read → edit → save → reopen cases by page ID
- **THEN** no live page files are required or generated
