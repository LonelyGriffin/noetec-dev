# Local profiles and cross-vault views

**Document status: Accepted product direction.**

This brief records the product and architecture direction developed during design
exploration. It is the consolidated starting point for delivery planning and
subsequent OpenSpec changes. It is not a normative specification and does not
override an accepted capability specification. Exact requirements, wire formats,
and implementation tasks must be approved through their own changes.

Capability status is independent of this document and of roadmap or Project
completion.

Words such as must and never in this brief describe intended invariants of the
accepted direction; they become normative only in the OpenSpec changes that
accept them.

## 1. Purpose

Noetec should let a person:

- use several local profiles under one operating-system user;
- open profiles and vaults in independent windows;
- restore one profile identity across devices with one recovery phrase;
- replace a compromised root secret while keeping existing vault memberships;
- work with one vault directly, without an additional container;
- create pages and View Blocks that aggregate content from several vaults;
- edit source blocks through those aggregated views and references;
- model tasks, events, recurring activities, and calendars with one Task Block;
- simulate multiple devices and users locally for synchronization testing.

The direction removes the previously considered Workspace as a separate content
container. Vaults are the only containers of content blocks.

## 2. Model overview

```text
Operating-system user
└── Local Noetec profiles
    ├── Profile A
    │   ├── recoverable master identity
    │   ├── catalog of known vaults and local path bindings
    │   ├── bookmarks and local UI state
    │   └── ProfileSession
    │       ├── VaultSession for Vault A
    │       ├── VaultSession for Vault B
    │       └── windows and editing surfaces
    └── Profile B

Vault A page
├── ordinary content blocks
├── View Block → Vault A only or Vaults A, B, and C
└── Reference Block → (vaultId=B, blockId=X)
```

There is no Workspace folder, Workspace journal, Workspace identity, Workspace
page tree, or Workspace-local task collection.

## 3. Local profiles

### 3.1 Operating-system scope

- Profiles belong to the current operating-system user.
- Another operating-system user does not automatically see them.
- Profiles within one operating-system user are a convenience and organization
  boundary, not a security boundary from one another.
- Anyone with access to the unlocked operating-system session can switch between
  its Noetec profiles unless an additional local protection is configured.
- Secure-storage protection is the operating-system user's protection: anyone
  in the unlocked session can reach the stored profile secret and therefore
  every derived membership of that profile.

### 3.2 Everyday use

- The last active profile opens automatically on ordinary application startup.
- Daily profile switching does not require entering the recovery phrase again.
- A window remains bound to its selected profile. Another profile is opened in a
  new window or after the current window has closed its vault contexts and
  returned to profile selection.
- A profile can know and open several vaults.
- The profile supplies the person-facing name and local presentation, not a
  universal public synchronization identity.

### 3.3 Lifecycle operations

These operations are distinct and must not be conflated:

- remove or forget a local profile;
- remove a vault from the profile catalog;
- delete a local vault copy;
- delete local key material;
- revoke a vault user;
- replace a trusted owner key;
- replace the profile root secret and re-root its memberships.

Removing a profile does not implicitly delete vault folders, published history,
or the profile user's memberships. Destructive operations require their own
explicit confirmation and loss-of-access warnings.

## 4. Vault catalog, sessions, windows, and locks

### 4.1 Vaults as the only content containers

Pages, Task Blocks, View Blocks, Reference Blocks, and all other content blocks
belong to a vault. Opening one vault directly provides single-vault editor,
search, task, and View functionality without creating another entity. Calendar,
list, agenda, and similar surfaces are View Blocks on ordinary pages (section 5).

The profile catalog contains vault IDs, local path bindings, and local UI state.
It is not a content store.

### 4.2 Local copies

- One profile has at most one active writable local copy of a given `vaultId`.
- Two profiles can participate in the same logical vault through separate local
  copies with independent writer state and device IDs.
- Two profiles do not concurrently write to one local vault folder.
- A second copy with an already active `vaultId` is reported as a duplicate, not
  silently mounted as another source.
- Moving a vault folder can update the profile's local path binding. If the old
  copy still exists and is active, the application must not silently replace it
  with another copy.

A separate profile restored with the same recovery phrase models another device
of the same user. A different profile identity can model another user. A second
source with the same `vaultId` is not used for either purpose inside one profile.

### 4.3 Sessions and processes

- A `ProfileSession` owns the active `VaultSession` instances for a profile.
- Windows belonging to the same profile share the appropriate vault writers and
  unsaved editing state.
- One profile has one active writer process. A second operating-system process
  for that profile does not obtain independent writers. It opens the profile in
  read-only mode while the first process holds the writer; sources that require
  a writer state show as locked by another process. When the owning process
  exits, the next process acquires the writer normally.
- Independent test processes use different profiles.
- Profile catalog and session-state writes are serialized and coordinated between
  processes rather than resolved by last-writer-wins JSON overwrites.

Closing a window does not implicitly save or discard unsaved changes. Unsaved
changes remain attached to their home vault and original saved bases. If durable
preservation is impossible, the application warns before closing.

## 5. Views are blocks on pages

There is no standalone Saved View entity or separate Saved View database.

A View is a View Block stored on a page in a host vault. Its query definition and
source references are block data and synchronize with that host vault.

A favorite or sidebar shortcut is local profile state. A bookmark may address
either a whole page or a specific block, such as a View Block or a calendar
surface:

```text
(hostVaultId, pageId)
(hostVaultId, pageId, blockId)
```

The shortcut is a bookmark, not a second copy of the query definition. Bookmarks
are added through an explicit "add to panel" action and never create content.
There are no system or generated pages: a vault has no page the application
creates on its own, and a calendar, list, or agenda surface shown while a vault
is open is always a View Block the user placed on an ordinary page, opened
directly or through a bookmark.

A View whose sources include more than one vault is an *aggregate View*. A View
with a dynamic "all vaults known to this profile" scope is an aggregate View
when it resolves to more than one vault.

The same block-based editor and projection mechanisms serve:

- a View Block in a directly opened vault;
- a single-vault query;
- a multi-vault query in a host vault;
- list, table, calendar, agenda, kanban, and timeline projections as those
  projections are implemented.

The host vault and the source vaults remain distinct authorities.

## 6. Cross-vault source model

### 6.1 Logical references

View and Reference Blocks store logical addresses such as:

```text
(vaultId, blockId) for external content
```

A bookmark is local profile state. It is never part of a block or a synchronized
definition, and it addresses `(hostVaultId, pageId)` or
`(hostVaultId, pageId, blockId)` as in section 5.

They do not store absolute local paths, private keys, source credentials, or
materialized query results. The profile resolves `vaultId` to a local copy.

A host journal remains valid and materializable when external sources are absent.
External dependencies affect projections, not host-journal signature validity.

### 6.2 Source selection

- The default source scope is an explicit list of `vaultId` values.
- A dynamic "all vaults known to this profile" scope is a separate explicit mode.
- Dynamic scope can produce different results for different profiles and devices.
- The UI shows which sources participated and which are missing or unavailable.
- A View does not search the filesystem for similarly named vaults or mount an
  unknown source automatically.
- A source is connected only through an explicit local binding and the profile's
  own membership or read access.

### 6.3 Sharing and access

Synchronizing a View Block shares its definition, not its results. Access to the
host vault does not grant access to any source vault.

A participant without a source sees an unavailable or unresolved projection. The
host View must not copy source results into the host journal or expose source
content through cached synchronized state.

Editing the query definition requires write access to the host vault. Editing a
result requires write access to that result's source vault. One permission does
not imply the other.

Sharing the definition also reveals metadata to host-vault participants: the
source `vaultId` values, property names used by the query, and its search text.
Participants may therefore learn that a vault exists and what is asked of it
without gaining access. This disclosure is accepted; connecting an external
source to a View is an explicit action with a warning that the View's definition
will be visible to everyone who can read the host vault. Source aliases are
cosmetic and are not presented as anonymity.

## 7. Query and projection behavior

### 7.1 Profile coordinator and indexes

- Each vault retains its own rebuildable derived index.
- A profile-level coordinator queries the participating source indexes and
  combines their results.
- aggregate projections are computed in memory for the lifetime of the open
  surface by default and are not persisted by the profile.
- If profiling later requires a persistent aggregate cache, each source's
  contribution to it is a derived partition of that source's own local copy,
  not profile-level storage and not a combined result. Source-vault cache-loss
  and rebuild rules apply to it, removing a local copy removes that source's
  contribution with it, and the combined projection is never stored. A cache
  partition never holds data from another source.
- No global journal, global writer state, or irreplaceable global SQLite database
  is introduced.

The default result row represents one home block. Multiple references or matching
conditions do not create duplicate editable rows for that home block. A separate
occurrence-oriented projection can be considered later.

### 7.2 Consistency and ordering

An aggregate View is not an atomic snapshot of several vaults. Sources can be at
independent verified heads and refresh independently. The UI must not invent a
global vault revision or causal order.

Sorting uses explicitly selected values. Ties are resolved deterministically,
using `(vaultId, blockId)` where necessary. HLC values from independent vaults do
not establish a global causal order.

### 7.3 Availability

An offline sync transport is not a degraded source state. A verified local copy
remains queryable and editable while offline; the UI may mark it as offline and
show the last synchronization information.

Each source has exactly one of these states for a projection:

| Source state | Rows shown | Editing |
|---|---|---|
| verified local copy, including offline | yes | allowed under ordinary membership |
| no local copy, closed, or locked by another process | unavailable placeholder | no |
| detected rollback or fork, or a verification failure | verified retained state shown read-only with a reason; unverified content not shown | no |
| incompatible schema | unusable placeholder with a reason | no |

The table describes the state of the source only. Editing additionally requires
a membership with write permission in the source vault. A read-only membership
shows rows and permits no editing, and is listed as read-only (8.3).

If no verified state exists at all, the source is an unusable placeholder.

An unavailable source does not fail the entire View. Partial results are clearly
identified as partial and follow the state of their own source. Unverified,
rolled-back, or unusable source data is never presented as current and is not
editable until the source is usable again.

If a source becomes unusable while a draft is open against one of its rows, the
row stays in place with the draft (as in 8.2); Save fails for that row with the
source's reason and the change remains unsaved.

Unknown or incompatible source schemas are reported or excluded according to the
query contract. No property meaning is guessed from a name alone.

## 8. Editing through Views and references

### 8.1 Home-block authority

A query result or external Reference Block renders an occurrence of a home block.
Text and supported property edits are dispatched to the home block's
`VaultSession` and saved in that source vault.

The host vault identity does not sign source changes. The profile's membership in
each source determines whether editing is available.

Inline editing covers text and known compatible properties. Structural operations
such as split, merge, reparenting, and structural reordering remain in the home
page editor unless a later specification explicitly extends them.

### 8.2 Unsaved behavior

- Editing through an aggregate uses the ordinary saved/unsaved model.
- An unsaved edit retains its original saved base.
- Pending edits are visibly marked.
- A row does not jump, disappear, or change groups while its draft is being
  edited; filter membership, sorting, and grouping are recalculated after Save.
- A source change arriving during editing follows ordinary base and conflict
  rules rather than silently rebasing the draft.

A saved conflict in a field cannot be silently resolved through inline or bulk
editing. Unaffected compatible fields may remain editable. Conflict resolution
for the affected field requires an explicit operation.

### 8.3 Save and bulk operations

A Save spanning several sources creates independent per-vault transactions.
Changes belonging to one vault can form one vault-wide transaction. There is no
atomic transaction or global rollback across vaults.

Partial success is explicit:

- successful vault transactions remain saved;
- failed changes remain unsaved with their reasons;
- retry does not reapply already successful changes;
- the UI does not report the whole operation as saved when only part succeeded.

Read-only and unavailable results are excluded from writes and listed separately.

### 8.4 Creation and movement

Creating through an aggregate View requires a destination vault and page or
container. A View may define a default destination.

Only unambiguous values are inherited from the View:

- a selected calendar date can populate the appropriate temporal property;
- explicit tag or property filters can populate known values;
- arbitrary text searches and complex Boolean expressions are not converted into
  guessed properties.

The user sees the destination and resulting values before creation.

Dragging between calendar dates or property groups changes the assigned property.
Dragging between vault groups does not silently move content. Cross-vault move or
copy is a separate explicit operation with new block IDs and defined reference
consequences.

## 9. Direct cross-vault references

A Reference Block in Vault A may address `(vaultId=B, blockId=X)` and render a
live occurrence of block X. Supported text and property edits use the same
home-block editing rules as a query occurrence.

External references are soft:

- they do not create a structural parent;
- they do not make host-journal verification depend on the source;
- they do not provide globally complete backlinks;
- they do not cascade deletion or permission changes;
- they do not automatically mount unknown vaults.

Backlinks cover connected and indexed sources only and must be presented as
incomplete when external sources could exist elsewhere.

Moving a block within its home vault preserves its block ID and external
references. Merge-related retirement, deletion, or a move to another vault can
leave an external reference unresolved in the initial implementation.

**Future improvement:** define tombstone or merge redirects so external
references can be retargeted safely after supported merge and move operations.
Deletion must not redirect to a guessed or merely similar block.

Reference cycles and excessively deep chains are projection concerns. Rendering
detects cycles and displays a cycle placeholder rather than expanding forever.
They do not invalidate the participating journals.

## 10. One profile identity and per-vault keys

### 10.1 One recovery phrase, any number of vaults

A profile has one fixed-size master secret represented by one recovery phrase.
The phrase does not contain a growing list of vault keys.

Conceptually:

```text
S = profile master secret

K-A = Derive(S, "noetec/vault-key/v1", vaultId=A, generation=A.gen)
K-B = Derive(S, "noetec/vault-key/v1", vaultId=B, generation=B.gen)
K-C = Derive(S, "noetec/vault-key/v1", vaultId=C, generation=C.gen)
```

Each vault has its own generation; the numbers shown here are per vault and are
unrelated to each other.

`generation` is the vault's current key generation recorded in that vault's
registry (10.4), not a local choice. Inputs are encoded unambiguously,
length-prefixed, with `vaultId` treated as untrusted bytes. The profile recovery
signing key (used for recovery receipts, 12.3) is derived from `S` under a
distinct domain string and never under the vault-key domain. The full set of key
roles and their domains is in 10.6.

Keys are derived on demand. Ten, one hundred, or more vaults do not lengthen the
phrase. Concrete derivation algorithms and phrase encoding remain open design
work and require reviewed cryptographic specifications and test vectors.

### 10.2 Isolation and membership

- Vault user keys are not reused between vaults.
- A profile has no required public global `userId`.
- Vault user IDs remain vault-scoped.
- The local profile presentation can show the same person across memberships
  without publishing one cross-vault identifier.
- A profile has one active sync user per vault. Another persona in the same vault
  requires another profile.
- Keys and memberships are not shared automatically between local profiles.
  Explicitly restoring the same profile recovery phrase is different from an
  implicit secure-storage namespace collision.

Membership discovery derives the expected public key for a vault and finds the
corresponding verified user record. A global public user ID is not needed for
this lookup. This also holds after a root secret replacement (10.5): the
registry carries the new derived public key in the same user record.

Public derivation metadata identifies the scheme, version, and current key
generation. An unknown derivation version stops automatic recovery rather than
triggering algorithm guessing.

### 10.3 Creation, invitation, and devices

Creating a vault:

1. establishes a new `vaultId`;
2. derives the profile's initial key for that vault;
3. establishes the owner user and local trusted owner key;
4. creates the initial registries and active device.

Opening an existing vault either finds the profile's current membership or starts
an invitation flow. An invitation authorizes the profile's derived public key for
that vault; it does not create another profile recovery phrase.

The same vault user key is shared by that user's devices. Every device receives
a new `deviceId`, writer state, and stream. Restoring a profile does not reuse a
stream from another device. Device registration is required before contribution,
but an existing user does not require new owner authorization merely because a
device was added.

### 10.4 Rotation

Key rotation uses a new generation:

- the new key is authorized in the vault registry;
- the old key becomes historical;
- affected streams close at their defined boundaries;
- new contributions use newly registered device IDs.

The generation number is part of the vault registry, not local profile state.
The party who authorizes the change (the vault owner; the profile itself for
vaults it owns) chooses `generation = 1 + max(all generations known to it,
including historical)`. The generation is incremented only on: key rotation,
re-invitation after revocation, or merging two identities in the vault. It is
not incremented by forgetting and re-adding the same membership.

Only the vault owner authors a generation increment, so an increment has one
writer. The owner assigns `1 + max(...)` and the change is ordered by registry
revision ordering. A record whose generation is already used by any record in
the registry, historical or current, is rejected; the owner retries with the
next value. Two owner-authored changes therefore cannot authorize two different
keys under one generation. For a vault owned by the profile, owner and profile
are the same party, so there is no concurrent writer to resolve.

Rotation in one vault does not rotate keys in other vaults. Public recovery
metadata lets a restored profile identify the current generation without
unbounded guessing.

A key found only in historical or revoked state does not authorize new writes.
Recovery must locate a valid current generation or stop with a recovery surface.

Rotation protects against disclosure of a vault key, not against disclosure of
the profile master secret: anyone holding `S` derives every generation. A
compromised recovery phrase requires the separate operation in 10.5.

Generation separates authorization records, not secrets. Every key is derived
from `S`, so a person who still holds `S` can compute the key of a later
generation too. Incrementing the generation prevents a revoked record's key
from being reused under the same record; it does not stop a holder of `S` from
deriving a key the registry authorizes again. Revocation after a compromise of
`S` requires re-root (10.5) or a different profile; it is not a rotation
outcome.

### 10.5 Root secret replacement (re-root)

Replacing a compromised recovery phrase may keep the profile as the same vault
user rather than creating a new user. A vault user is a registry record, and the
user key in that record may be replaced; the record, its membership, and its
history stay the same, the old key becomes historical, and the new derived key
from the new `S` becomes current under a new generation (10.4).

For each known vault:

- **Vault owned by the profile.** The profile authorizes the new key itself,
  using the existing owner-key replacement procedure where the owner key
  changes. When the old `S` is still available, the change is signed by both the
  old and new keys so the continuity of authority is explicit. For every other
  participant of that vault, this is an owner-key replacement and goes through
  the stricter procedure in 12.4, showing both fingerprints; until they accept
  it, the vault is not verified for them. It is the same event as trusted
  owner-key replacement, not a second mechanism.
- **Vault owned by someone else.** The profile sends the vault owner a
  replacement request signed by the old key, asking both for the replacement
  and for the revocation of the old key. The request changes nothing by itself:
  until the owner commits it, the old key remains current and can still sign.
  The profile shows the vault as awaiting the owner and warns that a holder of
  the old phrase can still write; the owner sees the pending request with the
  reason given.
- **Old `S` no longer available.** A key replacement cannot be signed by the old
  key. Recovery then uses the trusted transfer from another device that still
  holds the key, or a vault owner's invitation/manual trust, and the vault sees
  a new user record rather than continuity of the old one.
- **An attacker has already replaced the owner key or the user key.** A request
  signed by the old key is no longer accepted by other participants. This is
  resolved outside the vault by its owner and members, not by the re-root
  procedure.

Re-root also changes the recovery signing key. Where the old `S` is available, it
issues a recovery signing key transition (12.3.1); each affected receipt is
reissued under the new key with the previous receipt as its predecessor. Where
the old `S` is lost, pre-re-root receipts are discarded and trust is
re-established by transfer or owner invitation.

Re-root is a distinct operation from rotation, from owner-key replacement, and
from creating a new profile. Its outcomes per vault are reported as replaced,
awaiting the owner, or to be restored by invitation or transfer.

Re-root replaces `S` on the device where it is performed. Other devices of the
profile still hold the old `S`, derive only historical keys, and cannot write.
Each must either be given the new phrase or be recovered by trusted transfer. A
device that receives the new phrase derives the new keys and registers a new
device; no membership change is needed, because the user record already
authorizes the new key.

### 10.6 Key roles and derivation domains

A profile derives several keys from `S`. Each role has its own domain string, and
a key accepted for one role is never accepted for another.

- **Owner key** — the vault root of trust for a vault the profile owns. Derived
  from `S` and `vaultId` under the owner-key domain, with no generation input.
  Rotation of membership keys in an owned vault therefore does not change the
  owner key, does not replace the trust anchor for other participants, and does
  not require reissuing receipts (12.3). The owner key changes only through
  owner-key replacement, including re-root (10.5).
- **Membership key** — the profile's vault user key, derived from `S`,
  `vaultId`, and `generation` under the vault-key domain (10.1). It changes on
  rotation (10.4) and on re-root (10.5). In an owned vault the profile has both
  an owner key and a membership key; the owner authorizes rotation of its own
  membership key in the registry like any other membership key.
- **Recovery signing key** — signs recovery receipts (12.3) and recovery signing
  key transitions (12.3.1). Its domain is separate from the vault-key domain. It
  changes only on re-root.
- **Device identity** — no independent authorization key, as in the accepted
  sync-security format: a device has a `deviceId` and a signed registry record.

Re-root in an owned vault replaces the owner key and the membership key together;
in a foreign vault it replaces only the membership key.

## 11. Recovery phrase handling

At profile creation, the application explains that the phrase restores every
membership derived from the profile and asks the user to confirm that it has been
backed up before the first vault is created.

The master secret is stored recoverably in operating-system secure storage so the
application can derive keys and show the original recovery phrase again.

Profile security settings provide an explicit recovery-phrase reveal flow:

- the phrase is hidden by default;
- revealing it requires an explicit action;
- a configured local PIN or operating-system confirmation is requested where
  available and appropriate;
- revealing does not rotate the phrase or keys;
- copying uses a separate action and warning;
- the phrase is excluded from logs, diagnostics, crash reports, and ordinary UI
  snapshots.

No application guarantee can protect a revealed phrase from a compromised OS,
malicious clipboard software, or photography of the screen.

The recovery phrase is not an ordinary password. A compromised phrase is handled
by root secret replacement (10.5), which derives the profile's vault keys from a
new secret and re-authorizes them under the same vault user records; rotation
alone does not help against phrase disclosure (10.4). A local PIN can protect
local access but does not replace a compromised master secret.

Compromise of the master phrase compromises all memberships derived from it
until the replacement takes effect in each vault.

## 12. Trusted vault recovery

Identity recovery, owner trust, and device registration are separate questions:

- identity identifies the profile user's keys;
- owner trust identifies the authoritative vault registry and history;
- device registration identifies the new writer stream.

### 12.1 Why folder contents cannot establish trust alone

A replaced shared folder can contain a self-consistent registry signed by an
attacker's owner key and can copy the user's public key into that registry. The
signature can be valid under the included owner key without being the original
vault authority.

Consequently, finding the profile's public key in a folder does not prove that
the folder is the genuine vault. No automatic unconditional trust-on-first-use
is allowed.

### 12.2 Trust establishment paths

The model supports:

1. local creation of a vault by the profile (`created-here`);
2. a trusted invitation (12.2.1) (`invitation-authenticated`);
3. trusted transfer from an existing device (`trusted-transfer`);
4. explicit manual trust: with a fingerprint comparison (`fingerprint-verified`)
   or without it (`manual-accepted`).

After any of these, the profile signs a recovery receipt (12.3) with the
corresponding basis.

A profile-derived owner key supports recovery of vaults owned by that profile. A
member cannot derive another owner's key and needs independent trusted binding
evidence.

#### 12.2.1 Trusted invitation

An invitation is trusted only when it reaches the user through a channel chosen
by the owner outside the vault folder — a code or file the owner hands over —
and it names the owner key and the fingerprint the owner intends to be trusted.
An invitation found inside a vault folder or beside it is folder content: it
establishes no trust and is recorded as `manual-accepted` if the user accepts it
anyway.

### 12.3 Profile-signed recovery receipts

After trust is established, the profile signs a recovery receipt. A receipt
binds only the vault and the trusted owner key — `(vaultId, ownerPublicKey)` —
together with the profile recovery format, the basis on which trust was
established, and a reference to any predecessor receipt. The expected user key
is not fixed by the receipt: after the owner key is trusted, it is read from the
vault registry (the current generation), so a membership key rotation does not
require reissuing receipts. A receipt is reissued only when the trusted owner
key changes, and on re-root (12.3.1), which changes the signing key.

The basis records how trust was established:

- `created-here` — the profile created the vault;
- `invitation-authenticated` — through a trusted invitation;
- `trusted-transfer` — from an existing device;
- `fingerprint-verified` — a manual decision after comparing fingerprints;
- `manual-accepted` — accepted without independent fingerprint verification.

A receipt stored with synchronized data remains untrusted evidence until its
profile recovery signature verifies. A receipt protects against a substituted
folder, not against someone holding the recovery phrase.

On recovery:

1. the phrase restores the relevant profile recovery key;
2. the receipt signature and binding are verified;
3. only then is the indicated owner key trusted;
4. registries and history undergo ordinary verification; the current user key
   generation is read from the registry;
5. the new device is registered before writing.

A `manual-accepted` receipt is accepted on a new device only after one explicit
confirmation that names it as accepted without fingerprint verification. Other
bases do not require that confirmation, but the basis is shown during recovery.

Missing or invalid evidence stops automatic recovery and requests trusted
transfer or manual trust. There is no insecure fallback to folder-provided trust.

The receipt is stored in the vault folder, in a file signed by the profile
recovery key. It must travel with the vault to be useful to a new device, so
every participant of that vault can see it, including the fact and time of the
recovery decision and the chosen basis. This disclosure is accepted. A receipt
kept only in local state does not help a fresh device.

A receipt names its predecessor. The chain is per `(vaultId, ownerPublicKey)`;
the newest link retained in local state is the local version. A receipt for a
different owner key starts a new chain only through the replacement procedure in
12.4. Versions do not solve freshness on a fresh device. An attacker who can
roll back the entire folder may present an older valid receipt. Recovery after
security-sensitive owner-key replacement may therefore require a current profile
recovery backup or trusted transfer. Rollback and revocation behavior must be
specified explicitly before the receipt format is accepted.

Successful manual trust creates a recovery receipt with its actual basis
(`fingerprint-verified` or `manual-accepted`) so later devices can verify that
prior profile decision and see how it was reached.

#### 12.3.1 Recovery signing key transition

Re-root replaces `S` and with it the recovery signing key. A receipt signed by
the previous key does not verify under the new phrase, so re-root must not leave
existing receipts unreadable.

A key transition names the previous recovery signing key, the new one, and the
profile, and is signed by both keys when the old `S` is available (10.5). A
device holding the new phrase accepts a receipt signed by an earlier key only
when an unbroken chain of transitions, each verified, leads from the current
recovery signing key to that key. A key outside the chain is never accepted.
Someone holding the old `S` can still sign with the old key, so the old key is
accepted only as a predecessor in a verified transition, never as current.

After re-root the profile reissues each affected receipt under the current key,
with the previous receipt as its predecessor. When the old `S` is lost, no
transition can be signed; pre-re-root receipts are discarded and trust is
re-established by trusted transfer or owner invitation, producing new receipts.

In a vault owned by the profile, re-root is at once an owner-key replacement and
a recovery signing key transition: it is one event. Other participants accept the
new owner key through the procedure in 12.4; the profile's own devices accept the
reissued receipts through the transition chain.

### 12.4 Manual trust

Manual trust pins only `(vaultId, ownerPublicKey)`. It does not:

- grant membership;
- disable registry, signature, or history verification;
- authorize a historical or revoked user key;
- bypass device registration.

The manual flow shows the vault ID, source, owner-key fingerprint, discovered
membership, and why automatic recovery failed. Independent fingerprint
verification is recommended; the two outcomes are the `fingerprint-verified` and
`manual-accepted` bases of 12.3.

If the profile has no previous binding, this is initial manual trust. If a new
owner key conflicts with retained trust, replacement is a separate stricter
procedure showing both old and new fingerprints. The ordinary initial-trust
dialog cannot replace an existing trust anchor.

## 13. Task and calendar model

### 13.1 One Task Block

There is no separate Event Block type. One Task Block supports strict,
schema-defined property combinations:

- `status` for completion state;
- `due` for a deadline;
- `start/end` for a scheduled interval;
- `recurrence` for a series;
- `reminders` for reminder definitions.

A task can have both a scheduled interval and a deadline. Recurrence can apply to
tasks and event-like scheduled activities. Arbitrary custom properties do not
implicitly enable calendar behavior.

The property combinations, validation, conflict policies, and occurrence override
semantics require their own accepted specification.

### 13.2 Temporal values

The temporal model must distinguish:

- date-only values for all-day activities and date-based deadlines;
- floating local date-time without a zone (for example 09:00 in whatever zone
  the user is in);
- zoned local date-time with an explicit timezone for recurring wall-clock
  events;
- exact instants for deadlines and other absolute points;
- start/end ranges;
- daylight-saving-time behavior.

Floating time is the ordinary default for personal scheduled tasks; a timezone
is attached only when the value must denote a moment in a specific zone.

Converting every value to a UTC timestamp loses the intent of floating and
recurring local wall-clock events and is not sufficient.

### 13.3 Recurrence and occurrences

A recurring Task is one home block with recurrence rules and exceptions. Ordinary
future occurrences are computed, not materialized as separate home blocks.

An occurrence is identified by:

```text
(taskBlockId, recurrenceId)
```

The model distinguishes:

- changing only this occurrence;
- changing this and future occurrences;
- changing the whole series;
- completing or skipping one occurrence;
- completing the whole series.

"This and future" must not rewrite past occurrence history or completion. It is
a split: a new series with a new `blockId` is created for the future
occurrences, and the original series receives an `UNTIL` boundary. The
recurrence rule is never mutated in place, so merge treats the two series as
independent blocks and occurrences of the old series after the split no longer
exist. The new series' `blockId` is derived deterministically from the split:
the same source block and the same first future occurrence produce the same new
block on every device, so two devices performing the same "this and future"
create one series, not two. If the future contents differ, ordinary merge
conflict rules apply to its properties. Completing one occurrence does not
complete the entire series. Exact recurrence rules, exception encoding, and
merge behavior remain open specification work.

### 13.4 Reminders and future sources

Reminder definitions belong to the Task and synchronize with it. Initial
notification delivery, dismiss, and snooze state are device-local. Completing the
Task or occurrence synchronizes and can stop reminders everywhere.
Synchronized dismiss and snooze can be considered later.

External calendar subscriptions are deferred. The source architecture must leave
room for read-only and later writable calendar adapters, secure credential
storage, and explicit import without representing subscriptions as hidden vaults.

Direct-vault and multi-vault calendars use the same temporal query and occurrence
engine; only their source sets differ.

## 14. Multi-device and synchronization testing

Multiple profiles and separate local copies provide a local synchronization test
environment, but ordinary folder copying is not device creation.

A supported "copy as a new device" operation starts from a closed vault or an
engine-coordinated consistent snapshot. It distinguishes:

- another device of the same sync user, requiring explicit key recovery or
  transfer and new device registration;
- a different sync user, requiring invitation and authorization.

It never silently copies writer state, stream sequence, outbox, or private keys.
Raw copying of a running vault is unsupported. Raw duplicate-writer copies remain
useful as negative recovery and fork-detection tests.

Independent test devices use independent operating-system processes, profiles,
local copies, and locks. Multiple windows in one process are not sufficient for
crash isolation.

The same environment supports concurrent edits, offline work, delayed delivery,
folder rollback, cache loss, trust recovery, and fault injection. It does not
eliminate residual testing with different OS users, secure stores, clocks, and
physical devices.

Recovery verification includes unsuccessful as well as successful paths:

- unknown derivation schemes and wrong generations;
- current, historical, and revoked keys;
- forged, superseded, and missing recovery receipts;
- a recovery signing key transition chain: a valid chain, a broken chain, and a
  receipt signed by an old key presented as current;
- re-root with the old phrase lost, where pre-re-root receipts are discarded;
- `manual-accepted` receipt confirmation on a new device;
- re-root: an owned vault changed under both old and new keys, a foreign vault
  awaiting the owner, the old phrase lost, and the attacker already replaced the
  key;
- initial manual trust and rejected trust-anchor replacement;
- new-device registration;
- registry and history rollback.

Cross-vault verification includes disconnected sources, duplicate `vaultId`
copies, read-only memberships, partial Save, conflicted properties, reference
cycles, and termination of one profile process without damaging another.

These cases are acceptance evidence for their respective changes, not optional
follow-up testing.

## 15. Clean break

No migration from the current development state is planned:

- no existing user data requires preservation;
- old development vaults need not open under the new identity model;
- no legacy recovery mode is retained;
- no adoption path converts old random keys into derived keys;
- no encrypted private-key escrow is added for migration.

This is a deliberate pre-user clean break. Incompatible security or wire formats
must be identified explicitly rather than silently presented as compatible with
the current version.

The new identity model changes the current `sync-security` development contract
in place rather than declaring a next numeric format. The separate change
`add-profile-derived-identity` identifies the affected structures:

- the user registry's strict `v: dev` envelope and each user record, which
  carries the derivation scheme, public derivation metadata, and generation;
- the owner key as a record separate from the membership key, because the owner
  key does not change with generation (10.6);
- history boundaries per generation (10.4);
- new signed files outside streams: recovery receipts and recovery signing key
  transitions (12.3, 12.3.1).

Stream layout, seal signing input, device registry, and verification rules remain
governed by the current unversioned development contract. The signature algorithm
and key sizes are unchanged; only the provenance of keys changes. Exact field
encodings are decided in that change.

The direction changes accepted requirements in existing specifications. They are
not rewritten by this brief; each is changed by a delta in the relevant change:

- `sync-security`:
  - *Private key protection* — one stored profile secret is the source of every
    membership key; vault keys are derived in memory. The accepted requirement
    currently protects each key separately, so the change weakens that boundary
    to the profile's secure storage and must state this, not only add the
    derivation;
  - *Owner key establishment*, *Vault creation* — the owner key is derived from
    the profile secret under its own domain, independent of generation, and is
    not a generation of the membership key (10.6);
  - *Owner key replacement is a separate procedure* — re-root of an owned vault
    and owner-side execution of a foreign re-root request use it; other
    participants accept the new owner key through the same procedure;
  - *Additional user device*, *User invitation flow*, *Invitation alone does not
    authorize* — an invitation authorizes the profile's derived public key, and
    a device obtains its key from the profile derivation rather than a transfer;
  - *User record contents*, *Historical keys and boundaries* — a user record
    carries the derivation scheme, public derivation metadata, and its
    generation; the owner key is recorded separately from the membership key;
    boundaries are per generation;
  - *Key rotation outcomes* — rotation binds to a registry generation with the
    rules in 10.4;
  - *Key rotation procedure is implementation-defined* — constrained by the
    generation rule in 10.4;
  - *Local writer state* — a restored profile registers a new device ID and
    stream;
- `page-editing`:
  - *Occurrences of a home block* and *Reference retargeting* — extended to
    external occurrences in other vaults as in 8 and 9;
- `vault-management`:
  - *Only one vault is open at a time*, *Auto-open the last vault on restart* —
    replaced by profile sessions: the profile is active, it may hold several
    vaults, and the last active profile opens at startup;
  - *Recent vaults persist across restart*, *Open a vault from the recent list*,
    *Remove a vault from the recent list without deleting data*, *Display recent
    vault information*, *Reject opening a recent vault whose directory is
    missing* — move to the profile catalog.

Vault creation, rename, close, delete, and the vault name display remain and act
within a profile.

## 16. Security and integrity invariants

The following invariants apply across the detailed designs:

- Profile, vault user, and device are different concepts.
- One profile does not imply one key reused across vaults.
- A local profile never signs with a host vault identity for source changes.
- A host View does not grant source access.
- Query results and external occurrences are not copied into a host journal.
- A host journal remains verifiable without its external sources.
- One local vault copy has one writer authority.
- aggregate writes have per-vault outcomes, never fictitious global atomicity.
- A historical or revoked key is not a current membership.
- Recovery evidence does not bypass verification or device registration.
- Missing trusted evidence never falls back to silent folder trust.
- Derived indexes and aggregate caches are rebuildable and are not authorities.
- An aggregate projection stores no source data outside that source's local
  copy; no profile-level store holds query results.
- A recovery receipt binds a vault to an owner key and records the basis of
  trust; it never substitutes for registry verification.
- A recovery receipt is accepted only under the current recovery signing key or
  through a verified transition chain from it (12.3.1).
- A compromised root secret is replaced by re-root under the same vault user
  records where the old key or the vault owner authorizes it; rotation alone is
  not a remedy for root-secret disclosure.

## 17. Deliberate limitations and deferred work

The direction explicitly accepts these limitations:

- no atomic transactions across vaults;
- no globally complete backlinks;
- no atomic global snapshot for aggregate Views;
- unresolved external targets after some retirement and cross-vault move cases;
- no recovery-receipt freshness guarantee on a fresh device with a rolled-back
  folder;
- one master-phrase compromise affects all derived memberships until re-root
  takes effect, and re-root depends on the old phrase, a live device, or the
  vault owner's authorization;
- a first manual acceptance can permanently pin an attacker's key and then
  propagate to future devices as `manual-accepted` with one acknowledgment;
- an interval in a foreign vault between the re-root request and the owner's
  decision, during which the old phrase can still write;
- receipts signed before a re-root verify only through a transition signed by
  the old recovery signing key; when the old phrase is lost, pre-re-root
  receipts are not usable and trust must be re-established by transfer or
  owner invitation;
- a synchronized View definition reveals its source vault IDs and query text to
  host-vault readers;
- profiles within one OS user are not isolated from that user;
- calendar subscriptions are deferred;
- synchronized reminder dismiss and snooze are deferred;
- real-device and OS-specific verification remains necessary.

Future external-target redirects are a planned improvement, not permission to
guess targets in the initial implementation.

## 18. Delivery sequence

Implementation should be divided into independently reviewable and verifiable
changes. Alpha delivers phases A and B; beta delivers C, D, E, and F.

The first review scope is profile identity and trust recovery: one recovery
phrase with derived per-vault keys (10), key roles and domains (10.6), recovery
receipts and the recovery signing key transition (12.3, 12.3.1), and re-root
(10.5). The remaining sections — sessions, aggregate Views, cross-vault editing,
references, and calendar depth — are a direction to be detailed by their own
changes; their details are proposals, not yet accepted requirements.

### A. Profile and derived identity

- local profile creation and recovery;
- recovery-phrase storage and reveal;
- derived per-vault keys, generation rules, and public generation metadata;
- owner creation and membership discovery;
- device identity and registration;
- profile-signed recovery receipts with their trust basis;
- owner-fingerprint comparison dialog;
- trusted owner recovery, manual trust, and trust-anchor replacement;
- clean break without migration.

### B. Sessions and process isolation

- profile and vault sessions;
- vault catalog and local path bindings;
- writer and process locks;
- independent test profiles and processes;
- multiwindow support after the session foundation is stable.

### C. Read-only aggregate Views

- single-vault View Blocks first;
- explicit external source bindings;
- read-only aggregation across at least two source vaults;
- bookmarks;
- offline, partial, unverified, and unavailable projections.

The first vertical slice demonstrates a synchronized host View reading multiple
sources without copying results and without inline editing.

### D. Cross-vault editing

- external occurrences;
- source-routed unsaved edits;
- per-vault Save and partial success;
- destination-aware creation;
- bulk operations and conflict handling.

### E. Direct references, rotation, and re-root

- direct cross-vault Reference Blocks;
- cycle handling and incomplete backlinks;
- key rotation procedure and owner-key replacement in the UI;
- root secret replacement (re-root) across owned and foreign vaults, with the
  recovery signing key transition and receipt reissue.

The trust recovery delivered in phase A is a prerequisite for these items, but
rotation and re-root do not block direct references, and the two groups do not
need to wait for one another.

### F. Calendar depth

- temporal properties and base calendar/agenda;
- recurrence and occurrence overrides;
- per-occurrence completion;
- reminders;
- timezone and DST behavior;
- later external source adapters.

## 19. Roadmap and Issue organization

### Prototype — alpha

Alpha includes the new foundation before existing recovery and synchronization
work is completed:

- local profiles and one recovery phrase;
- derived vault identities and generation rules;
- profile-signed recovery receipts, trusted owner recovery, and manual trust;
- the clean break.

This direction affects existing work on owner-trust recovery (#2),
synchronization hardening (#12), multi-device verification (#14), onboarding
(#16), and application architecture (#18).

### Expansion — beta

Beta includes:

- full multiwindow UX;
- single-vault and aggregate View Blocks;
- cross-vault editing;
- soft cross-vault references;
- task-based calendar and agenda;
- recurrence, overrides, reminders, and timezone behavior.

Existing query (#25), references (#22), metadata (#21), and task/calendar (#23)
work provides parent or prerequisite tracks. The task/calendar track no longer
assumes a separate Event Block type.

### Release candidate and later verification

Whole-product E2E (#4), interoperable permissions (#8), and teams/access control
(#28) must include relevant multi-profile and multi-vault access scenarios.
Coverage audit work (#5) incorporates newly accepted capabilities.

Roadmap documents remain short direction documents. GitHub Issues remain concise
work items and link to this brief and their OpenSpec changes. A broad parent
track may need several implementation Issues and changes.

## 20. OpenSpec and documentation lifecycle

The intended order is:

```text
This product brief
→ roadmap and Issue graph
→ select an implementation Issue
→ create its OpenSpec change
→ owner review and requirement acceptance
→ implementation
→ verification
→ merge and archive the change
→ close the completed Issue
```

Issues track work and status. They do not duplicate this brief. OpenSpec changes
turn one scoped part of the brief into proposal, design, normative deltas, and
implementation tasks.

Likely change boundaries include:

1. `add-profile-derived-identity` (also declares the new security format
   version, 15);
2. `recover-vault-trust-with-profile`;
3. `isolate-profile-vault-sessions`;
4. `support-multiple-profile-windows`;
5. `add-query-blocks`;
6. `add-aggregate-query-views`;
7. `edit-cross-vault-occurrences`;
8. `add-cross-vault-references`;
9. `add-task-calendar-foundation`;
10. `add-task-recurrence-reminders`;
11. `replace-profile-root-secret` (re-root);
12. `replace-vault-owner-key`.

Complex changes include `proposal.md`, `design.md`, spec deltas, and `tasks.md`.
Tasks identify the affected repository. Planning pull requests reference but do
not close implementation Issues. Code and archive pull requests follow the
repository workflow and owner merge rules.

Expected normative documentation areas include profile identity, a versioned
security format, trusted recovery, cross-vault references, View Block payloads,
temporal values, and recurrence. Exact reference document boundaries are decided
in their changes. Architecture documentation follows the implementation and does
not override accepted requirements.

Archiving a change or completing a milestone does not automatically make a
capability `IMPLEMENTED`.

## 21. Open design questions

These topics are intentionally not treated as already decided:

- recovery-phrase encoding, entropy, checksum, and word list;
- key-derivation algorithms and domain separation;
- secure-storage details and profile locking on each platform;
- public derivation metadata encoding;
- recovery receipt encoding including the trust basis, storage locations,
  revocation, and rollback limits;
- recovery signing key transition encoding and receipt reissue after re-root;
- owner-key replacement, re-root request format, and current profile recovery
  backup formats;
- View Block payload, query language, schema compatibility, and projections;
- whether a persistent aggregate cache is ever needed and its source-vault
  partition layout;
- external Reference Block encoding and future redirect records;
- precise cross-vault move/copy behavior;
- Task property schema and conflict policies;
- recurrence rules, exception encoding, and occurrence merge behavior;
- timezone data versioning and DST edge-case behavior;
- reminder delivery integration and later synchronized dismiss/snooze;
- platform window implementation and interprocess lock mechanics;
- final OpenSpec change names and reference-document boundaries.

Each requires explicit design and, where normative behavior or formats change,
owner acceptance before implementation claims conformance.
