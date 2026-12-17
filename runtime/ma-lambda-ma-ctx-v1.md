# ma-lambda-ma-ctx-v1 — Lambda-ma ctx and record shapes

**Status:** Recommendation
**Version:** 0.1.0
**Date:** 18 December 2026

## Abstract

This document is the normative field catalogue for the records, ctx maps, and
signed statements used by the lambda-ma world profile. It answers what each
record contains, who produces and owns it, how it is published or carried, and
which invariants apply. It does not describe entry, traversal, parentage, or
house behaviour; those flows are in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md). The entity roles that use these
records are described in
[ma-lambda-ma-entities-v1.md](ma-lambda-ma-entities-v1.md).

The runtime ctx is defined by the base runtime in
[ma-runtime-v1.md](ma-runtime-v1.md) §3.4. This document lists only the
lambda-ma profile extension (`house`) and the records that the world profile
adds.

A record name is a shape name, not a `kind`. A record is not an actor, and a
record in `children` is not a parallel child collection: the parent's
`children` map remains the sole authoritative child collection of the node tree.

## 1. Record classes and overview

Lambda-ma uses four kinds of records:

- **Authoritative stored records** — persisted node and service state, including
  the child ctx entries stored in a parent's `children` map and house placement
  records.
- **Derived or published snapshots** — computed from authoritative state when
  needed, including the runtime ctx, room ctx, nested `parent-ctx`, and
  presentation entries. They are never stored as a second source of truth.
- **Signed statements** — portable COSE_Sign1 objects that carry a traversal
  intent, proof, approval, redirect, commit, or passage-fill message. They are
  ordinary message content; verification is explicit at each hop.
- **Ephemeral records** — in-memory delivery aids such as the passage's
  traversal recovery record and a node's roll-call shadow map. They confer no
  authority and are lost on restart.

| Record | Class | Producer / owner | Where it lives or travels | Defined in |
| --- | --- | --- | --- | --- |
| runtime ctx | published snapshot | root | root `:ctx?`, `:ctx` push | §2.1 and ma-runtime-v1 §3.4 |
| child ctx | authoritative stored | parent node | parent `children` under child key | §3.1 |
| `h00man` presence ctx | authoritative stored child ctx | room | room `children` under bare DID | §3.2 |
| node ctx (thing/agent/container/trigger) | published child ctx | node | `:parent <ctx>` and parent `children` | §3.3 |
| passage ctx | published child ctx | passage | `:parent <ctx>` and room/root reference | §3.4 |
| room ctx | derived published snapshot | room | `:look`, nested `parent-ctx`, room broadcasts | §3.5 |
| `parent-ctx` | derived cached snapshot | parent sends, child caches | nested inside `:child` ack | §3.6 |
| `exits` map | room-owned collection | room | stored prop, published in room ctx | §3.6 |
| presentation entry | derived query projection | room or container | `:who?`, `:occupants?`, `:things?`, `:exits?` replies | §3.6 |
| faucet item ctx | published child ctx | faucet host | parent `children` as a thing | §3.7 |
| traversal statements | signed statements | traveller, room, house, passage | message payloads and embedded bytes | §4 |
| house placement record | authoritative stored (source-side view) | house | house registry, `:did-ctx?` | §5 |
| traversal recovery record | ephemeral | passage | in-memory per traveller | §6.1 |
| roll-call shadow map | ephemeral internal | node | in-memory/prop during roll-call | §6.2 |

## 2. Common rules

### 2.1 Runtime ctx profile extension

The runtime ctx is the root-published map defined in
[ma-runtime-v1.md](ma-runtime-v1.md) §3.4 with keys `runtime`, `root`,
`scheduler` (optional), `entrance`, `rev`, and optional profile keys. The
lambda-ma profile adds:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `entrance` | text | MUST | full room DID-URL of the default entry room |
| `house` | text | MAY | full DID-URL of the optional house service |

A runtime that deploys a house advertises it as `house` in the runtime ctx. A
runtime without a house is fully conforming. A bare fragment is never a value
in the runtime ctx.

### 2.2 Encoding and references

- Record maps are flat CBOR text-keyed maps. Unknown keys MUST be tolerated by
  a receiver that has identified the shape.
- Every actor reference in a wire value or stored ctx is a full DID or
  DID-URL. A bare fragment is prose shorthand only. A bare DID appears only as
  the authenticated identity and as the key of a bare-DID presence record.
- `children` is keyed by the child address: a bare DID for `h00man` presence,
  and the child's full actor DID-URL otherwise.
- `actor`, `parent`, `kind`, and `protocol` are structural fields. A parent
  validates `actor` against the sender (or the verified proof), stamps
  `parent`, and stamps `rev` on a committed presence change.
- Presentation data accepted from a child ctx or proof is limited to the
  allowlist `name`, `nick`, `description`, `visible`, and optional presentation
  attributes such as `colour`/`color`, `icon`, and `image`. A merge MUST NOT
  accept structural fields, `children`, `exits`, `owner`, or secrets.
- `visible: "false"` hides a child from published room ctx, nested `parent-ctx`,
  and automatic broadcasts. The child remains in the authoritative `children`
  map and continues to receive broadcasts and direct RPCs.
- `rev` is a monotone revision where present. A lower revision from an
  authorised sender is stale and MUST NOT roll state back.

## 3. Entity and node records

### 3.1 Child ctx

A child ctx is the value stored in a parent's `children` map under the child's
key. See [ma-lambda-ma-entities-v1.md](ma-lambda-ma-entities-v1.md) §2 for the shared
entity model.

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `actor` | text | MUST | the child's address; equals the `children` map key |
| `parent` | text | MUST | the storing parent's full DID-URL |
| `kind` | text | MUST | the actor kind (`h00man`, `agent`, `thing`, `container`, `trigger`, `passage`, or `room`) |
| `protocol` | text | MUST | the child's protocol ID, e.g. `/ma/thing/0.0.1` |
| `name`, `nick`, `description` | text | MUST | presentation identity |
| `visible` | text `"true"` / `"false"` | MAY | `"false"` hides the child from published room state |
| `fixed` | boolean | MAY | `#t` blocks relocation |
| `here` | text | MAY | current room DID-URL for a movable actor |
| `rev` | integer | MUST for bare-DID presence | room-issued monotone presence revision |

The node ctx for a movable actor is its child ctx: see §3.3 for the
per-kind variants. A room's own ctx is the derived room ctx in §3.5. A passage
has the passage ctx in §3.4.

### 3.2 Bare-DID presence ctx (`h00man`)

A bare DID has no entity node. On direct entry the room synthesises this
presence record and stores it in `children` under the bare DID.

| Key | Type | Meaning |
| --- | --- | --- |
| `actor`, `did` | text | the bare DID |
| `parent` | text | the room's full DID-URL |
| `kind` | text | `"h00man"` |
| `protocol` | text | `/ma/agent/0.0.1` |
| `name`, `nick`, `description` | text | presence identity; name and nick default to the DID |
| `rev` | integer | monotone presence revision |

The room's `:enter` reply to a bare DID is `[:ok, <this ctx>]`. The presence
record is also the value stored for that DID in the room's `children` map and
appears in the visible room ctx.

### 3.3 Movable node ctx variants

A movable kind publishes the common node ctx fields from §3.1, with the
following variants:

| Kind | Additional ctx fields | Notes |
| --- | --- | --- |
| thing | none | plain movable object |
| container | none | contents are derived from its own `children`; there is no separate `contents` ctx field |
| agent | none | its live traversal and cached room ctx are internal, not published ctx fields |
| trigger | none | hidden by default (`visible: "false"`); counters, rules, and trigger state are props, not ctx fields |

A trigger's default `visible` is `"false"`; other movable kinds default to
visible. Presentation props default as specified by the base node protocol in
[ma-lambda-ma-node-v1.md](ma-lambda-ma-node-v1.md).

### 3.4 Passage ctx

A passage publishes the common node ctx plus:

| Key | Type | Meaning |
| --- | --- | --- |
| `endpoints` | list of text | full DID-URLs of the rooms that have registered this passage |
| `locked` | text `"true"` / `"false"` | whether the passage lock is engaged |

A passage is top-level and is never a child of either endpoint room. Each room
references it through its own `exits` map; the passage's `endpoints` list is
the passage's own registry of rooms that have notified it with `:endpoint`.

### 3.5 Room ctx

`room-ctx` is the room's published snapshot. `:look` replies with it, and it is
the nested `parent-ctx` in every `:child` acknowledgement sent by a room.

| Key | Type | Meaning |
| --- | --- | --- |
| `protocol` | text | `/ma/room/0.0.1` |
| `kind` | text | `"room"` |
| `actor` | text | the room's full DID-URL |
| `parent` | text | the runtime root's full DID-URL |
| `rev` | integer | monotone room revision, incremented when the room ctx is published |
| `name`, `nick`, `description` | text | room identity |
| `children` | map | child key → child ctx, **visible children only** |
| `exits` | map | local exit name → passage DID-URL; always published, not a child collection |

A room MUST exclude a hidden child (`visible: "false"`) from `children` in the
room ctx, from the nested `parent-ctx`, and from automatic `:arrive` and
`:child-ctx` broadcasts. Hidden children still receive room broadcasts and
answer direct RPCs.

### 3.6 Parent-ctx, exits map, and presentation entries

`parent-ctx` is a cached snapshot nested inside every `:child <ctx>`
acknowledgement. It is the sender's own ctx: the room ctx for a room, and the
node or passage ctx otherwise. A child caches the most recent value it accepts;
a `:child` that carries no `parent-ctx` clears the cache. It is never a second
child collection and is not authenticated beyond the sender check.

The `exits` map is room-owned presentation and source-side consent. Its values
are passage DID-URLs keyed by a cosmetic local name. It is published in the
room ctx as `exits` and is not a child collection. A passage is never admitted,
moved, or forgotten as a child through `exits`.

A presentation entry is a derived projection used when a query needs an entry
for a child or exit that has no stored child ctx in the reply. It SHOULD carry:

| Key | Type | Meaning |
| --- | --- | --- |
| `actor` | text | the child or passage DID-URL |
| `kind` | text | `thing`, `agent`, `container`, `trigger`, `passage`, or `h00man` |
| `protocol` | text | the relevant protocol ID |
| `name`, `nick`, `description` | text | presentation identity |

For an exit entry, `actor` is the passage DID-URL, `kind` is `"passage"`,
`protocol` is `/ma/passage/0.0.1`, and `name`, `nick`, and `description` are
the room's local exit name. `:who?`, `:occupants?`, `:things?`, and `:exits?`
replies derive from the authoritative `children` and `exits` views; they are
never stored as additional collections.

### 3.7 Faucet item ctx and placement record

A faucet item is a virtual member of its host with no entity node. Its
published child ctx is an ordinary thing-shaped record:

| Key | Type | Meaning |
| --- | --- | --- |
| `actor` | text | the item's full DID-URL (`did:ma:<runtime>#<prefix><id>`) |
| `kind` | text | `"thing"` |
| `protocol` | text | `/ma/thing/0.0.1` |
| `parent` | text | the committed parent's DID or DID-URL |
| `name`, `nick`, `description` | text | item presentation from the class, falling back to host presentation |
| `visible` | text `"true"` / `"false"` | class visibility |
| `fixed` | boolean | `#f` for items |
| `here` | text | current room DID-URL, `""` outside a room |

The host's protected `items` prop contains one host-side placement record per
item, keyed by item DID-URL:

| Key | Type | Meaning |
| --- | --- | --- |
| `parent` | text | committed parent |
| `pending-parent` | text | in-flight parent change target, if any |
| `here` | text | current room DID-URL, `""` outside a room |
| `parent-ctx` | map | cached parent snapshot |

The `items` prop is host state, not a parallel child collection; the parent's
`children` map remains the sole authoritative relationship. `:items?` replies
with the current item thing ctx map.

## 4. Signed traversal statements

Every statement is a tagged `COSE_Sign1` byte string with a deterministic CBOR
map payload. The payload issuer is the signer's full DID-URL. A nested
statement inside another payload is ordinary `data` bytes; only the outer
object is verified at that step. A signature attributes a statement to its
signer; it never authenticates the transport hop or replaces `msg.from`.
`expiresAt` is absolute Unix seconds and is checked by every receiver that
relies on it. A statement MUST NOT be stored as a child ctx or merged into
`children`.

| Statement | Issuer | Purpose |
| --- | --- | --- |
| traversal intent | traveller | consent to one movement; no presence claim |
| attestation | source room | proof of the traveller's current child ctx in that room |
| `user-ctx` | house | source-side placement and attributes proof |
| approval | passage | routing decision naming a destination and exactly one proof |
| redirect | destination room | one-time re-entry instruction to another room |
| `house-redirect` | house | house-signed endorsement embedded in a redirect |
| commit | destination room | proof of the committed presence change |
| `fill-request` | owner or initial endpoint room | request to end a passage |
| `fill-broadcast` | passage | one-shot broadcast ending the passage at every endpoint |

### 4.1 Traversal intent

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `intent` | text | MUST | the literal `"traverse"` |
| `did` | text | MUST | bare DID for a bare-DID client, or full actor DID-URL for an agent or thing |
| `source` | text | MUST for attested; MAY omit for direct | full DID-URL of the room being left |
| `passage` | text | MUST | full DID-URL of the passage |
| `traverseId` | text | MUST | fresh opaque identifier minted by the traveller |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `issuedAt` | integer | SHOULD | issue time, Unix seconds |
| `presenceRev` | integer | MAY | the traveller's current child `rev` in the source room |
| `name` | text | MAY | presentation hint |
| `nick` | text | MAY | presentation hint |

An intent MUST NOT contain `parent`, `kind`, `protocol`, `actor`, `children`,
`exits`, `owner`, `rev`, a destination room, a lock secret, an admission key, or
a deployment-reserved attribute such as mana.

### 4.2 Attestation

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `location` | text | MUST | full DID-URL of the source room |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `child` | map | MUST | the source room's stored child ctx for the traveller |
| `house` | text | MAY | full DID-URL of the house requested for the traversal |
| `intent` | bytes | MUST | the original signed intent bytes |

### 4.3 `user-ctx`

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `subject` | text | MUST | the traveller's DID or DID-URL (intent `did`) |
| `location` | text | MUST | full room DID-URL from house's stored placement |
| `child` | map | MUST | the traveller's stored child ctx at that location |
| `attributes` | map | MUST | the user's full stored attribute map |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `intent` | bytes | MUST | the original signed intent bytes |

### 4.4 Approval

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `destination` | text | MUST | full DID-URL of the destination room selected by the passage |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `nonce` | text | SHOULD | replay nonce; when absent the idempotency key is `(intent issuer, traverseId)` |
| `texts` | any | MAY | optional narration proposals by slot |
| `attestation` | bytes | exactly one of `attestation` / `user` | source room's attestation bytes |
| `user` | bytes | exactly one of `attestation` / `user` | house-signed `user-ctx` bytes |

An approval MUST carry exactly one proof: `attestation` or `user`, never both
and never neither.

### 4.5 Redirect and `house-redirect`

Redirect, issued by a refusing destination room B:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `redirect` | text | MUST | the literal `"traverse"` |
| `approval` | bytes | MUST | the exact approval bytes being answered |
| `destination` | text | MUST | full DID-URL of the redirect target room C |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `house` | bytes | MAY | optional house-redirect bytes |

`house-redirect`, issued by house B and embedded in a redirect:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `redirect` | text | MUST | the literal `"traverse"` |
| `approval` | bytes | MUST | the exact approval bytes being answered |
| `destination` | text | MUST | full DID-URL of target room C |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |

There is at most one redirect per traversal; a redirected destination MUST
commit or error and MUST NOT redirect again.

### 4.6 Commit

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `commit` | text | MUST | the literal `"traverse"` |
| `approval` | bytes | MUST | the approval bytes being answered |
| `redirect` | bytes | MAY | the redirect bytes followed, if any |
| `repeat` | boolean | MAY | `true` when returning an existing child ctx for an idempotent repeat |
| `ctx` | map | MUST | the committed child ctx |
| `committedAt` | integer | MUST | commit time, Unix seconds |

The commit is the destination's reply to the passage. The top-level `:child`
ctx relayed with the commit is the same record and MUST NOT override
`commit.ctx`.

### 4.7 Passage fill statements

`fill-request`:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `fill` | text | MUST | the literal `"passage"` |
| `passage` | text | MUST | full DID-URL of the passage to end |
| `requestedAt` | integer | MUST | request time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |

`fill-broadcast`:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `fill` | text | MUST | the literal `"passage"` |
| `passage` | text | MUST | full DID-URL of the ended passage |
| `request` | bytes | MUST | the original signed fill-request bytes |
| `checkedAt` | integer | MUST | broadcast time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |

Fill is one-shot and best-effort; there is no acknowledgement or retry.

## 5. House records

### 5.1 Placement record

House keeps one placement record per subject. It is the child ctx reported by a
room through `:did-ctx <ctx> [<commit>]` and uses the child ctx shapes in §3.1
and §3.2. House derives the subject from `ctx.actor` and accepts the report
only when `msg.from` equals `ctx.parent` and the room is recognised as a world
room under local policy. When a commit is present, `commit.ctx` MUST match the
reported ctx.

The placement record is a source-side view: rooms remain authoritative for
their own `children`. House stores the latest accepted record and returns it to
`:did-ctx? <subject>`. A bare DID and an actor DID-URL share the same subject
key space. When the parent changes, house notifies the previous full parent
DID-URL with `[:leave, <subject>]`.

### 5.2 Audit evidence

House MAY accept signed traversal approvals, destination commits, and child
evidence for an informative audit trail when a runtime defines such a verb.
The exact storage shape of an audit record is implementation-defined and is
not part of the wire contract in this version. An audit trail is informative:
it MUST NOT be used to override a room's `children`, and a house failure MUST
NOT undo a room commit or block a traversal.

## 6. Passage, traveller, and internal records

### 6.1 Traversal recovery record

Each passage keeps one in-memory recovery record per traveller address
(`intent.did`: bare DID for a bare-DID client, full DID-URL for an agent),
keyed by that address. It is a delivery aid, not authority; every stored
artifact is re-verified before use.

| Key | Type | Meaning |
| --- | --- | --- |
| `intent` | bytes | the signed traversal intent |
| `attestation` | bytes | optional source room attestation bytes |
| `user` | bytes | optional house `user-ctx` bytes |
| `approval` | bytes | optional passage approval bytes |
| `redirect` | bytes | optional redirect bytes |
| `commit` | bytes | optional destination commit bytes |
| `updatedAt` | integer | last update, Unix seconds |
| `expiresAt` | integer | retention/expiry, Unix seconds |

`:traversal?` replies with `[:ok, <record>]` plus a derived `state`
(`sourced`, `pending`, `redirected`, or `committed`), or `[:error, "none"]` /
`[:error, "expired"]`. A new intent with a different `traverseId` replaces the
record; the same `traverseId` resumes it. The record is memory-only and lost on
restart; a lost record is not authority and never changes a room's `children`.

### 6.2 Internal working records

The following are internal working state and are never wire records:

- a node's roll-call shadow map, which holds answers during a roll-call and
  temporarily reconstructs the authoritative `children` map at `end`;
- a child's cached `parent-ctx` snapshot and pending-parent target;
- an agent's single in-flight traversal intent and cached room ctx;
- the passage's roll-call and endpoint bookkeeping.

They confer no authority and MUST NOT be published or used as alternate child
collections.

## 7. Events and reply payloads

### 7.1 Technical replies and messages

| Term | Meaning |
| --- | --- |
| `[:ok, <runtime-ctx>]` | root `:ctx?` reply |
| `[:ctx, <runtime-ctx>]` | root push to a registered actor |
| `[:entrance, <room-did-url>]` | root `:enter` discovery reply |
| `[:deny, reason]` | root policy refusal |
| `[:ok, <h00man-child-ctx>]` | room `:enter` reply for a bare DID |
| `[:ok, "entered"]` or `:ok` | room `:enter` acknowledgement for an actor ctx |
| `[:ok, <commit>]` | destination room `:enter <approval>` reply |
| `[:redirect, <redirect>]` | destination refusing an approval with one redirect |
| `[:error, { traverseId, reason }]` | traversal refusal carrying the traveller's id |
| `[:error, reason]` | ordinary technical refusal |
| `[:ok, <room-ctx>]` | room `:look` reply |
| `[:ok, <entry-list>]` | `:who?`, `:occupants?`, `:things?`, `:exits?` reply |
| `[:ok, <children-map>]` | `:children?` owner-gated reply |
| `[:ok, <child-ctx-list>]` | `:contents?` reply from an open container |
| `[:ok, <record>]` | `:traversal?` or `:resume` reply from a passage |
| `[:child, <ctx>]` | ordinary parent acknowledgement (with nested `parent-ctx`) |
| `[:child, <ctx>, <commit>]` | verified traversal completion relayed by a passage |
| `[:parent, <ctx>]` | child announcing itself to a parent |
| `[:here, <room-did-url>]` | parent cascading current room placement |
| `[:did-ctx, <ctx>]` or `[:did-ctx, <ctx>, <commit>]` | room placement report to house |
| `[:traverse-ctx, <attestation-or-intent>]` | passage request to house for `user-ctx` |
| `[:leave, <intent>]` | traveller intent sent to source room |
| `[:leave, <approval>]` | passage removal sent to source/location room |
| `[:leave, <did>]` | house-targeted departure accepted from `ctx.house` |
| `[:enter, <approval>]` or `[:enter, <approval>, <redirect>]` | passage entry to destination |
| `[:traverse, <attestation>]` or `[:traverse, <intent>]` | request to passage |

### 7.2 World events

World events use the single envelope `[:event, <name>, <args…>]`:

| Event | Args | Meaning |
| --- | --- | --- |
| `:arrive` | `<child-ctx>` | visible child entered or announced |
| `:leave` | `<child-ctx>` | visible child departed or was removed |
| `:child-ctx` | `<child-ctx>` | a known child's stored ctx changed |
| `:say` | `<child-ctx>`, `<text>` | speech in the room |
| `:emote` | `<child-ctx>`, `<text>` | action in the room |
| `:dig` | `<child-ctx>`, `<direction>` | passage/room built |
| `:fill` | `<child-ctx>`, `<direction>` | exit removed or passage ended |
| `:narrate` | `<text>` | ambient narration from the room |

`:narrate-to <did> <text>` is a direct targeted narration action, not a
broadcast. A hidden child's ctx is excluded from automatic `:arrive`,
`:leave`, and `:child-ctx` events. World events are client-facing narrative
traffic; they are not authority for presence or movement. Technical replies
and commits carry the authoritative state.

## 8. Conformance checklist

1. Every record is a flat text-keyed CBOR map; unknown keys are tolerated.
2. Every actor reference is a full DID or DID-URL; bare fragments never cross a
   wire boundary.
3. `children` is the single authoritative child collection; `exits` is a room's
   separate consent/presentation map; passages are never room children.
4. `room-ctx` publishes only visible children; hidden children remain children
   and receive broadcasts.
5. Every `:child` acknowledgement carries the sender's own ctx under
   `parent-ctx` (room ctx for rooms, node/passage ctx otherwise) and clears the
   cache when absent.
6. Every traversal statement carries its issuer and expiry; an approval carries
   exactly one of `attestation` or `user`; a commit carries the approval it
   answers and the committed child ctx.
7. The unsigned message sender `msg.from` remains the sole transport
   authentication fact; signatures attribute statements and require explicit
   verification.
8. The passage recovery record is ephemeral, per-subject, delivery-only, and
   never an alternate source of presence truth.
