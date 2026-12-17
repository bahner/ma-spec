# ma-lambda-ma-v1 - Lambda-ma World Profile

**Status:** Recommendation
**Version:** 0.31.24
**Date:** 18 December 2026

## Abstract

Lambda-ma is an optional world profile for bare `did:ma:` identities, rooms,
passages, containers, and movable actors. It defines no identity actors. The bare
DID in `msg.from` is the only authenticated identity fact at the transport hop.

The profile uses two ctx records:

- **runtime ctx**: root-published service configuration;
- **child ctx**: a room's authoritative presence record, keyed by the
  traveller's DID or actor DID-URL. A bare DID and a full actor DID-URL share
  one key space and one protocol.

Traversal is a portable chain of statements, not a ctx: a traveller signs a
COSE traversal intent; the source room signs a presence attestation, or house
signs a user ctx; the passage signs an approval; and the destination room signs
a commit naming the state it committed. The first three statements travel
forward with the request; the commit is returned to the passage as the
destination's signed reply. Each signature attributes one statement to one
actor; none of them authenticates the transport hop. Ctx, revisions, and
signatures do not authenticate a message. Every authority decision begins
with `msg.from`, and a delegated presence change additionally requires a
verified traversal chain.

## 1. Scope

This profile standardises direct DID room entry, COSE-signed passage traversal,
focused routing, DID presence, actor ctx publication, and parent/child actor
exchange. It uses the runtime ctx defined in
[ma-runtime-v1.md](ma-runtime-v1.md) §3.4, and is a world-layer profile over the
ma inbox service. It is not required for base runtime conformance.

The entity roles and use cases of the profile are described in
[ma-lambda-ma-entities-v1.md](ma-lambda-ma-entities-v1.md). The record and ctx
field shapes are catalogued in [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md).

Actor references crossing a client, runtime, or actor boundary MUST be complete
DIDs or DID-URLs. `root` and `scheduler` are protocol fragment names: their full
DID-URLs are the only wire values, and `#root` and `#scheduler` are prose
shorthand. `house` is the conventional fragment of the house service.
A bare fragment is never a wire value or a stored ctx value.

House is an optional profile service; a runtime without house is fully
conforming, and the traversal protocol does not require it. A passage
configured with house uses it (3.3).

## 2. Runtime

The world profile extends the runtime surface defined in
[ma-runtime-v1.md](ma-runtime-v1.md) with the optional `house` service.

### 2.1 House (optional)

The runtime ctx is extensible. A profile MAY add keys, and additional keys
SHOULD be recognised by every entity with a use for them. The world profile adds
`house`, normally the local `#house` service, when a house is deployed.

A house keeps authoritative placement for bare DIDs and actors. It also sets
the attributes in the user ctx that an actor may not set for itself. That is how
a deployment implements game rules: the house's rules apply to everyone under
it, and no member can grant itself an exception. Rooms remain
authoritative for their own `children`; house is the source-side view that
answers where a traveller is and which attributes apply.

Traversal without house uses the source room's attested form (3.2). House
reports placement and attributes; it never admits anyone. The destination
room's admission policy decides every entry. Section 5 defines house's
registries and wire verbs.

## 3. Entry and Traversal

Traversal has two forms, selected by the passage's own configuration:

| Passage | Form | Placement proof |
| --- | --- | --- |
| no `ctx.house` | attested (3.2) | the source room's signed attestation |
| `ctx.house` | house-vouched (3.3) | a house's signed user ctx |

In the attested form the source room is the placement authority. In the
house-vouched form the source house is, and the room's attestation is
provenance only. House deployment is defined in section 2.

The source room MUST register the passage in its `exits`; that registration is
its consent to be moved from. The destination applies its own admission policy
and needs no registration. The passage verifies every statement
cryptographically and makes no separate house-trust decision. A destination
need not have a house, and a source and destination house need not be the
same.

A room admits presence in two ways:

- **Direct entry:** `:enter [<ctx>|<nick>]`, with no traversal chain (3.5).
- **Passage entry:** `:enter <approval>` from a passage (3.4). The approval
  carries the traveller's intent and exactly one proof.

One traversal has one shape:

```text
traveller      signs intent
passage        signs approval
destination    commits presence and signs commit
passage        relays the commit and committed ctx to the traveller
```

The signed statements are:

```text
intent      = COSE(traveller,   { intent: "traverse", did, source?, passage,
                                  traverseId, expiresAt, issuedAt?,
                                  presenceRev?, name?, nick? })
attestation = COSE(source room, { location, checkedAt, child, house?,
                                  intent: <intent bytes> })
user-ctx    = COSE(house,       { subject, location, child, attributes,
                                  checkedAt, expiresAt, intent: <intent bytes> })
approval    = COSE(passage,     { destination, checkedAt, expiresAt, nonce,
                                  texts?,
                                  attestation: <bytes> | user: <bytes> })
redirect    = COSE(destination, { redirect: "traverse", approval: <bytes>,
                                  destination, checkedAt, expiresAt, house? })
commit      = COSE(destination, { commit: "traverse", approval: <bytes>,
                                  redirect?: <bytes>, repeat?: true, ctx,
                                  committedAt })
```

An approval carries exactly one proof: `attestation`, or `user` (the signed
user ctx). A commit carries the approval it answers, the redirect it followed
when there was one, and the ctx the destination committed. A destination sets
`repeat` when it returns an existing child ctx for a repeated approval. It MAY
answer `[:redirect, <redirect>]` instead of a commit; 3.9 defines that
exchange. The commit is the destination's reply to the passage. The source
room never receives it, and no hop acknowledges it.

`:enter` and the commit exchange are asynchronous request/reply. The passage
sends `:enter`, returns to its mailbox, and handles the commit as a later reply
with `reply_to` set to the `:enter` message ID. It MUST NOT block its message
loop. A one-shot timeout MAY report an error to the traveller; on timeout the
source room is not told to remove anyone.

### 3.1 The traversal intent

A traversal intent is a flat CBOR map signed by the traveller as a
`COSE_Sign1`. It records consent to one movement and makes no presence claim.
It is not a child ctx. It MUST NOT contain `parent`, `kind`, `protocol`,
`actor`, `children`, `exits`, `owner`, `rev`, a destination room, a lock
secret, an admission key, or a deployment-reserved attribute such as mana.

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `intent` | text | MUST | the literal `"traverse"` |
| `did` | text | MUST | bare DID for a bare-DID client, or full actor DID-URL for an agent or thing |
| `source` | text | MUST for an attested intent; MAY be omitted for a direct intent | full DID-URL of the room being left |
| `passage` | text | MUST | full DID-URL of the passage |
| `traverseId` | text | MUST | fresh opaque identifier minted by the traveller |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `issuedAt` | integer | SHOULD | issue time, Unix seconds |
| `presenceRev` | integer | MAY | the traveller's current child `rev` in the source room |
| `name` | text | MAY | presentation hint |
| `nick` | text | MAY | presentation hint |

Example:

```text
{
  intent:      "traverse",
  did:         "did:ma:alice",
  source:      "did:ma:<runtime>#room-a",
  passage:     "did:ma:<runtime>#passage-…",
  traverseId:  "<opaque>",
  presenceRev: 7,
  name:        "Alice Example",
  nick:        "Alice",
  issuedAt:    1765000000,
  expiresAt:   1765000060
}
```

The COSE issuer MUST equal `did`. When the intent is sent to a source room or
directly to a passage, `msg.from` MUST also equal `did`. A receiver MUST verify
the signature, decode the payload as a CBOR map, validate the field types, and
enforce both equalities.

`source` and `passage` are full DID-URLs. The source room MUST have the passage
in its `exits`; the local exit name is cosmetic. A direct intent MAY omit
`source`; only a house-enabled passage accepts it, and house supplies the
location.

`traverseId` identifies one movement. Mint a fresh value for each new intent;
reuse it to retry the same movement. A traveller keeps at most one live intent
and ignores any terminal result for another `traverseId`.

`presenceRev` is an optional optimistic check. When present, the source room
compares it with the current child `rev` and refuses a stale request.

`expiresAt` is absolute Unix seconds and is checked by every receiver that
relies on it: source room, house, passage, destination. A lifetime on the order
of one minute is RECOMMENDED.

An intent travels as `[:leave, <intent>]` to a source room or
`[:traverse, <intent>]` directly to a passage. An intent is issued by the
traveller and carries `intent: "traverse"`; an attestation is issued by a room
and carries `location` and `child`. A receiver distinguishes them by the
verified COSE issuer and payload, never by position.

### 3.2 No-house traversal (attested)

```text
traveller → source room    [:leave, <intent>]
source room → passage      [:traverse, <attestation>]
source room → traveller    [:ok, "accepted"] | [:error, reason]   (optional)

passage → destination      [:enter, <approval>]
destination → passage      [:ok, <commit>] | [:redirect, <redirect>]
                           | [:error, { traverseId, reason }]

passage → source room      [:leave, <approval>]
passage → traveller        [:child, <ctx>, <commit>]
passage → A / B / Alice    [:narrate, <text>, <approval>, <redirect>?]  (optional)
```

The source room is authoritative for the traveller's presence. It signs an
attestation binding the intent to the traveller's current child ctx. The passage
verifies the attestation, checks the source endpoint and its lock, and signs an
attested approval naming the destination it selects. The destination admits it
under 3.4 and commits. The passage then removes the traveller from the source
room and relays the destination's ctx and commit to the traveller.

**Source room request.** On `:leave <intent>` the room MUST:

1. verify the intent and require `issuer == did == msg.from`;
2. require `intent == "traverse"`, `source == self`, and `passage` in `exits`;
3. require `expiresAt` in the future;
4. require the traveller in `children`; when `presenceRev` is present, require
   it to equal the stored `rev`;
5. build the attested `child` ctx from its own `children`, never from the
   caller: for a bare DID the synthesised `h00man` presence, for an actor the
   stored ctx with its `kind` and presentation;
6. sign the attestation over the original intent bytes, with its house DID-URL
   as `house` when it has one;
7. send `:traverse <attestation>` to the passage; a failed send is
   `[:error, reason]`;
8. MAY reply `[:ok, "accepted"]`. A refusal is `[:error, reason]`.

The room does not remove the traveller yet and does not wait for the
destination. Local policy MAY refuse; then it signs no attestation and removes
nobody.

**Source room removal.** On `:leave <approval>` from a registered passage the
room MUST verify:

- `msg.from` is a passage full DID-URL in its `exits`;
- the approval is signed by `msg.from`, its `destination` is a full room
  DID-URL, it is unexpired, and it carries `attestation` and no `user`;
- the attestation's issuer and `location` are this room, the intent's `source`
  is this room, and its `passage` is `msg.from`;
- the attested child belongs to the named traveller; when it carries a `rev`,
  the current child's `rev` MUST match; a mismatch is stale and MUST NOT remove
  the current child;
- without a `rev`, `expiresAt` bounds replay; the room SHOULD keep a
  short-lived set of applied `(intent issuer, traverseId)` values. A late
  approval is safe while the attested `rev` still matches the current child.

On success the room removes the traveller if present and saves. A repeat is an
idempotent success. The room does not verify the destination's commit; it trusts
the registered passage. It MUST NOT emit a departure event; the passage
narrates.

**Passage.** The passage MUST verify that the attestation's issuer is a known
endpoint and equals `msg.from`, verify the embedded intent, require
`intent.passage == self` and `intent.source == attestation.location`, check its
lock, select a destination by local policy, and sign an attested approval with
`attestation` and no `user`. It sends `:enter` to the destination and handles
the commit as a reply. On a verified commit it sends `:leave` to the source,
`[:child, <ctx>, <commit>]` to the traveller, and optional narration. On error
or timeout it sends no removal. 4.2 defines the full checks.

An attestation states what the room's own `children` holds. It is not
independent proof of placement: the destination accepts it by local policy. In
a no-house deployment the source room is the only placement authority.

### 3.3 House-enabled traversal (house-vouched)

```text
traveller → passage        [:traverse, <intent>]
  or
traveller → source room    [:leave, <intent>]
source room → passage      [:traverse, <attestation>]   (provenance)

passage → house            [:traverse-ctx, <intent-or-attestation>]
house → passage            [:ok, <user-ctx>] | [:error, reason]

passage → destination      [:enter, <approval>]
destination → passage      [:ok, <commit>] | [:redirect, <redirect>]
                           | [:error, { traverseId, reason }]

passage → location room    [:leave, <approval>]
passage → traveller        [:child, <ctx>, <commit>]
passage → A / B / Alice    [:narrate, <text>, <approval>, <redirect>?]  (optional)
```

The source house is the placement and user-attribute authority for the source
side. The passage asks it, uses its `location`, and never forwards the source
attestation. The destination need not trust or share the source house; it
applies its own admission policy.

**Passage.** The passage verifies the intent, or the attestation and its
embedded intent. For an attested request it asks the house named by
`attestation.house`, falling back to its own `ctx.house`; for a direct intent it
asks its own `ctx.house` (5.2). It verifies the user ctx:

- the issuer is that house;
- `subject` equals `intent.did`;
- `intent` is the original intent bytes;
- `location` is one of the passage's known endpoints;
- the user ctx is unexpired.

The passage MAY use the user ctx's `attributes` for gating or presentation.
House returns all available attributes; there is no per-traversal attribute
request.

A location that is not a known endpoint, an absent or expired placement, and a
house refusal are each a terminal refusal. Otherwise the passage selects a
destination by local policy. Its known endpoints are candidates, and it MAY
name a room outside them. The destination applies its own admission policy. When
a room's attestation claims another location, the passage ignores it and uses
house's location.

The passage signs an approval with `user` and no `attestation`, sends `:enter`,
and handles the commit as a reply. On a verified commit it sends `:leave` to the
house-named location, `[:child, <ctx>, <commit>]` to the traveller, and optional
narration. It does not ask the location room to attest and does not wait for a
removal acknowledgement.

**Location room removal.** On `:leave <approval>` from a registered passage the
location room MUST verify:

- `msg.from` is a passage DID-URL in its `exits`;
- the approval is signed by `msg.from`, its `destination` is a full room
  DID-URL, it is unexpired, and it carries `user` and no `attestation`;
- the user ctx is signed, its `location` is this room, its `subject` is the
  named traveller, its `child` belongs to `subject`, its intent is the original
  signed intent with `intent == "traverse"` and `passage == msg.from`, and both
  the approval and the user ctx are unexpired.

The room then removes the traveller if present and saves. It MUST NOT require
its own attestation and MUST NOT compare its local `rev` or refuse because its
own view differs. Its consent is the `exits` registration. An absent child is an
idempotent success. It MUST NOT emit a departure event; the passage narrates.

**Placement after removal.** The source house need not be the destination's
house. The destination admits a well-formed approval under its own policy; it
needs no house of its own, does not need the passage in its `exits`, and does
not check who issued the proof. Every source room MUST register the passage, so
the passage's direction is anchored at the source. If the location room refuses
the removal, the destination's commit stands and the traveller may remain in
both rooms until the source house reconciles. The destination reports
`:did-ctx` to its own house, never to the source house; cross-house
reconciliation is out of scope. A source house can name a location, not
override the destination's admission decision.

### 3.4 Destination admission

A destination receives a passage entry as `:enter <approval>` from a passage.
It MUST verify the approval before changing `children`:

1. `msg.from` is a passage DID-URL. Registration in `exits` is not a protocol
   requirement; local policy decides.
2. The approval is signed by `msg.from`; `destination` is this room's DID-URL,
   or a redirect received with the approval names this room; `expiresAt` is in
   the future; and its `nonce` has not been used for that passage.
3. The approval carries exactly one proof, `user` or `attestation`, never both
   and never neither. The room MUST verify the proof's COSE signature against
   its issuer's DID document before using any field:
   - **User ctx:** the issuer is a house DID-URL; `subject` is
     the intent's `did`; `location` is a full room DID-URL; the child ctx
     belongs to `subject`; the intent is the original signed bytes; `checkedAt`
     and `expiresAt` are fresh. The room MAY use or ignore `attributes`.
   - **Source attestation:** the issuer is `intent.source`; `location` is
     `intent.source`; `checkedAt` is fresh; the child ctx belongs to
     `intent.did`; the intent is the original signed bytes.
   The proof is evidence of placement, not a second authority. The room applies
   local policy and does not require the issuer to be its own or any configured
   house.
4. The embedded intent is signed by `did`, has `intent == "traverse"`,
   `passage == msg.from`, and `expiresAt` in the future. An attested intent also
   has `source == attestation.location`.
5. The source location is the proof's `location`. Either
   `approval.destination == self`, or `redirect.destination == self` when a
   redirect is present, and the proof and intent agree.
6. If the traveller is already a child, or the room has a cached approval for
   the same `(intent issuer, traverseId)`, this is an idempotent repeat. Reply
   with a fresh commit carrying the existing child ctx and `repeat: true`;
   create no second child and no second arrival.
7. Apply local policy. The room MAY refuse and commit nothing, or redirect under
   3.9.

Local policy decides admission. The room may accept any valid approval (an open
room), require the passage in `exits`, require a key, or refuse. A refusal
rejects the approval; the room MUST NOT accept and then remove the child.

A destination that receives `:enter <approval> <redirect>` MUST also verify the
redirect under 3.9. It MUST NOT commit unless the redirect names it and the
approval is valid.

On acceptance the room MUST:

1. Write or refresh the child ctx with its own `parent` DID-URL, the
   traveller's `actor`/`did`, a monotone `rev`, and only the presentation
   fields allowlisted in 6.1. The room stamps structural fields.
2. Merge presentation data in this order: the verified user ctx's `attributes`
   and `child` presentation fields (house-enabled), the source attestation's
   `child` fields (no-house), the intent's `name`/`nick`, room defaults. Never
   merge structural fields, `owner`, secrets, `children`, or `exits`. A user
   ctx's `subject` must match the traveller and its `expiresAt` must be in the
   future. A room MAY ignore caller-supplied `visible` and require a house or
   owner decision.
3. Exclude a hidden child (`visible: "false"`) from the room ctx and automatic
   arrival broadcasts. It remains a child and receives broadcasts.
4. Save the child.
5. Sign a commit with `commit: "traverse"`, the approval bytes, the redirect
   bytes when present, `repeat: true` for an idempotent repeat, the committed
   child ctx, and `committedAt`. Reply `[:ok, <commit>]` as a normal actor reply
   with `reply_to` set to the `:enter` message ID. The commit's issuer is the
   room's DID-URL. The destination MAY also send
   `[:child, <ctx>, <commit>]` directly to the traveller as a delivery copy.
6. When the room has a `ctx.house`, send
   `:did-ctx <committed-child-ctx> <commit>` to it. House derives the subject
   from the ctx's `actor`. This is asynchronous; house failure does not undo
   the commit. A room without a local house does not report.

On refusal the room replies `[:error, { traverseId, reason }]` and commits
nothing. It MAY also send the traveller an error. If it commits but cannot sign
a commit, it replies `[:error, reason]`; the entry is idempotent, so a repeat
approval repairs the missing proof.

A passage entry writes `children` directly. It is not a `:parent` announcement
and does not change ownership. It is silent: the room MUST NOT emit an
`:arrive` event. The passage narrates (4.5).

The room consumes the approval `nonce`, or without one the
`(intent issuer, traverseId)` pair, in a short-lived in-memory set. A repeat is
an idempotent success with a fresh commit. A failed verification commits
nothing.

### 3.5 Direct entry

Direct entry is `:enter [<ctx>|<nick>]` with no traversal chain. The room admits
it when any of these holds:

- `msg.from` is already a child;
- the room is public (`public: true`, the default);
- the caller is an agent, thing, or bare-DID client presenting a valid
  self-sent ctx its policy accepts;
- the map carries a `key` equal to the runtime's `global_key`.

Traversal issues no grants and no per-room keys. A private room without
`global_key` admits only an existing child or a caller its policy accepts. A
direct entry map is read for the `key` break-glass field only.

On a direct commit the room:

1. writes or refreshes the child ctx with its own `parent` and, for a bare DID,
   a monotone `rev`;
2. accepts presentation from the self-sent ctx or nick, including `visible`
   unless policy reserves it, but never structural fields, `owner`, or the
   room's collections;
3. replies `[:ok, <committed-child-ctx>]` for a bare DID; an actor ctx MAY be
   acknowledged with `:ok` or `[:ok, "entered"]`;
4. broadcasts one arrival event unless the child is hidden.

A bare DID gets the synthesised `h00man` presence ctx defined in 6.1. An
actor ctx keeps its `kind` and presentation; the room stamps `parent` and
`rev`. A repeated direct entry is idempotent and MUST NOT broadcast a second
`:arrive`.

A client accepts an entry reply only when `reply_to` matches its newest active
request and `msg.from` is the requested room. A timeout does not discard an
accepted ctx.

`global_key` is the daemon-local break-glass value from `ma.yaml`, injected into
actor config. It is never exposed or writable over CRUD; absent or empty
disables it.

### 3.6 Root redirect

Root never commits presence. It accepts an `:enter` carrying a ctx map and
replies:

```text
[:entrance, "did:ma:<runtime>#concourse"]
```

Root replies `[:deny, reason]` when it refuses the entry, for example because
the caller has no access or the runtime cannot name an entry target. Root MUST NOT reply
`[:ok, …]`. A bare or non-map `:enter` is a usage error. The entry ctx is
discovery data, not a traversal intent; root verifies no COSE and involves no
passage.

A client with no room address sends root an `:enter` map, then sends an ordinary
direct `:enter` (3.5) to the named room. The redirect is not a traversal.
`[:deny, reason]` is terminal; the client MUST NOT invent a fallback.

### 3.7 Departure

A present DID departs with an argument-free `:leave`. The room removes
`msg.from`; an absent traveller still gets `:ok`, and no second departure event
is emitted.

A room also accepts `:leave <approval>` from a registered passage, verifies it
as in 3.2 or 3.3, and removes the named traveller if present. A repeat is
idempotent. The passage sends this only after a verified destination commit. The
room does not receive the commit and emits no departure event; the passage
narrates.

A room accepts a targeted `:leave <did>` only from its exact `ctx.house`. That
form is house coordination, not a traversal completion.

After committing presence a room with a `ctx.house` MUST send
`:did-ctx <ctx> [<commit>]` to that exact DID-URL. House derives the subject
from the ctx's `actor`. The ctx `parent` MUST be the sending room. A
passage-mediated commit includes the destination's commit; a direct entry may
omit it, and house accepts it only from a recognised room (5).

A client SHOULD say goodbye when it moves: on committing presence in a new room,
send the old room an argument-free `:leave`. A client SHOULD also treat a
broadcast whose child ctx names another room as another place's story: do not
render or cache it, and send that room an argument-free `:leave` so its stale
record is repaired. `:leave` is idempotent, so multiple paths are harmless.

### 3.8 Traveller recovery

The destination of a live traversal is the exception to stale-room repair. The
passage relays the destination's committed ctx and commit as
`[:child, <ctx>, <commit>]`. The traveller MUST cache it, MUST use `commit.ctx`
as authoritative, and MUST accept it from the passage named in its live intent
or from the commit's issuer (the destination) as a delivery copy, with a
verified commit whose embedded approval names that passage. A duplicate `:child`
carrying the same commit is idempotent. The ctx `parent` MUST equal the
approval's `destination`, or the embedded redirect's `destination` when there is
one. When the commit carries a `redirect`, the traveller also verifies that its
COSE issuer equals the approval's `destination`, that its `approval` bytes equal
the commit's approval, and that its `destination` equals the committing room.
The top-level `:child` ctx is the same record for the ordinary handshake and
MUST NOT override `commit.ctx`.

The traveller MUST NOT send the destination `:leave` while the traversal is in
flight, and MUST NOT change its current room from an unproved `:child` or from
narration. Only a valid entry reply or a proof-carrying traversal `:child`
changes the room. This is the exception to the pending-parent rule in 6: a
verified commit authorises the change without a pending proposal.

A timeout or error is not conclusive while the intent is live. If the passage
reports an error, the source room was not told to remove the traveller, so the
traveller remains there. If a `:child` arrived, its ctx is authoritative even if
other messages were lost.

If the traveller has no `:child`, it MUST NOT assume failure. The destination
MAY send the committed ctx and commit directly as a delivery copy; the
traveller accepts it under the same checks as the passage's relay. The traveller
MAY also ask the passage `:traversal?` for its recovery record, or send
`:resume` to re-send the stored step (4.8). Both are subject-only and
idempotent. A committed record returns the commit and ctx, so the traveller can
enter the destination directly; a redirect or pending record makes the passage
re-send the appropriate `:enter`.

A traveller MAY also re-send the same intent to the source room while it is
still a child there. Destination selection is deterministic for a given intent
and `traverseId`, and the destination is idempotent for the same
`(intent issuer, traverseId)`, so the repeat returns a fresh commit carrying the
existing child ctx and creates no second child or arrival. The source room does
not re-admit a traveller it has already removed.

### 3.9 Destination redirection (re-entry)

A destination MAY refuse a passage entry and redirect it to another room. This
is the re-entry path for a closed destination: the room, or its house, selects
an open room it administers — a reception room, a lobby, `#jail` — and the
traveller is placed there.

The original destination B replies with a signed redirect instead of a commit:

```text
redirect      = COSE(B, { redirect: "traverse", approval: <approval bytes>,
                          destination: <room C>, checkedAt, expiresAt,
                          house?: <house-redirect bytes> })
house-redirect = COSE(house B, { redirect: "traverse",
                                 approval: <approval bytes>,
                                 destination: <room C>,
                                 checkedAt, expiresAt })
```

B MUST verify the approval as in 3.4 before redirecting and MUST NOT commit the
traveller. B MAY consult its house and embed the house's signed statement as
`house`. If the house refuses, B sends `[:error, reason]` and does not redirect.
The redirect is signed by B. The redirect target C MAY be on another runtime.

The passage verifies the redirect: its issuer is B (the approval's
`destination`), its `approval` bytes are the exact approval, its `destination`
is a full room DID-URL other than B and the source location, it is unexpired,
and any embedded house statement binds the same approval and destination. The
passage then sends:

```text
passage → C    [:enter, <approval>, <redirect>]
C → passage    [:ok, <commit>] | [:error, { traverseId, reason }]
```

C MUST verify the approval, the redirect, and its own admission policy before
committing. Its commit embeds both the original approval and the redirect:

```text
commit = COSE(C, { commit: "traverse", approval: <approval bytes>,
                   redirect: <redirect bytes>, ctx: <ctx>, committedAt })
```

A redirected destination MUST commit or error; it MUST NOT redirect again.
There is exactly one redirect per traversal, so no redirect chain can form. For
a given intent and `traverseId`, B MUST choose the same target on a repeat. The
passage, the traveller, and every narration recipient verify the redirect chain.
The source room removes on the original approval and does not need to know C.

Redirecting is how a destination hands the traveller to its own house's rules.
If C refuses, the traveller remains in the source room. Accepting C means
entering under C's runtime and house, and the traveller follows those rules or
aborts.

## 4. Passages and Traversal

### 4.1 The passage node

A passage is one top-level `/ma/passage/0.0.1` node. Its known endpoints are the
initial endpoint pair created by `:dig`, plus the rooms that have notified it
with `:endpoint <self>`. It cannot observe a room's `exits`, so a
silent registration is unknown to it. Every source room MUST register the
passage; a destination MAY do so as local policy. The initial pair is only the
first two; a passage MAY have more.

Its candidate destinations are its known endpoint URLs and/or a configured list
of room DID-URLs. Routing policy selects one and MAY be fixed, round-robin,
random (a URL roulette), or any other local rule; the destination can therefore
be a surprise to the traveller. The candidate list MAY include rooms the passage
owner does not own, and the passage MAY name a room outside it. In every case
the destination's own admission policy decides. A passage is a child of neither
room and has no parent.

A room references a passage through its own `exits` map (local name → passage
DID-URL), published in the room ctx as `exits`. The local name is cosmetic, and
endpoint rooms MAY name the same passage differently. One passage is one object,
so it has one lock. A source room's registration is its consent to the passage
as a mover; a destination's registration is its local admission policy. The
initial pair is seeded at creation. A room that registers a passage MUST notify
it with `:endpoint <self>`; a room that removes its local exit SHOULD notify it
with `:endpoint <self> remove`. Known endpoints persist across restarts, and a
repeated `:endpoint` is idempotent. A source that does not register the passage
is refused when it sends `:traverse`, and a destination that does not register
it decides by local policy. A destination need not be owned by the passage
owner; its owner may register it and notify the passage, or its policy may
accept an approval without registration.

The chain names both the source room and the passage, so every receiver decides
its role by comparison:

| Receiver | Role |
| --- | --- |
| `intent.source` room | verifies presence, signs the attestation, sends `:traverse`, and removes only on the passage's removal after a verified commit |
| house | verifies the attestation or direct intent and returns a signed user ctx; it does not decide room policy |
| passage | verifies the proof, checks the source endpoint and its lock, obtains a user ctx when needed, selects a destination, signs the approval, sends `:enter`, verifies the commit, then sends the source removal, relays `:child` with the commit, and optionally narrates |
| destination room | verifies the proof and its local policy, commits presence, replies `[:ok, <commit>]`, and MAY send a delivery copy to the traveller |
| traveller | signs the intent, sends `[:leave, <intent>]` to the source room or `[:traverse, <intent>]` to the passage, and accepts a relayed `:child` only with a verified commit matching its live `traverseId` |

An exit MAY carry local presentation flags such as `visible`. They are local
policy and never substitute for admission or chain verification.

### 4.2 Passage routing (`:traverse`)

A passage receives one of two request forms on `:traverse`:

- `:traverse <attestation>` — the traveller's intent wrapped by an endpoint
  room. Both forms of passage accept it; a house-enabled passage uses it for
  provenance.
- `:traverse <intent>` — a direct intent, accepted only by a house-enabled
  passage.

The passage's configuration selects the approval form:

- With `ctx.house`, it MUST use the house-vouched form. For an attestation it
  asks the house named by `attestation.house`, falling back to its own
  `ctx.house`; for a direct intent it asks its own `ctx.house`. It uses the
  returned `location` and signs an approval carrying `user` and no
  `attestation`. If the location is not one of its endpoints, it refuses. The
  attestation is verified for provenance and not forwarded.
- Without house, it MUST require the attested form, use
  `attestation.location`, and sign an approval carrying `attestation` and no
  `user`. It MUST refuse a direct intent.

An attestation is issued by an endpoint room and carries `location` and
`child`; an intent is issued by the traveller and carries
`intent: "traverse"`. A receiver distinguishes them by the outer COSE issuer and
payload, never by position.

For either request form the passage MUST:

1. verify the outer COSE signature and payload type;
2. for an attestation, require its issuer to be one of its known endpoint rooms
   and to equal `msg.from`, verify the embedded intent, and require
   `intent.passage == self`, `intent.source == attestation.location`, and
   `expiresAt` in the future;
3. for a direct intent, require its issuer to equal `intent.did` and `msg.from`,
   require `intent == "traverse"`, `intent.passage == self`, and `expiresAt` in
   the future;
4. determine the source location:
   - a house-enabled passage sends `:traverse-ctx <attestation>` to
     `attestation.house` for an attested request, or `:traverse-ctx <intent>`
     to its own `ctx.house` for a direct intent. It verifies the user ctx: its
     issuer is that house, its `subject` is `intent.did`, its `intent` bytes are
     the original intent, its `location` is one of the passage's known
     endpoints, and it is unexpired. It uses the user ctx's `location`;
   - a no-house passage uses `attestation.location`;
5. require the source location to be one of the passage's known endpoints,
   then select the destination by local policy. Its known endpoints are candidate
   destinations; a two-endpoint passage normally selects the other endpoint,
   and a passage with more endpoints MAY select any of them, including by a
   random or surprise rule. It MAY also name a room outside its known set; that
   room's local admission policy decides. It SHOULD select a destination other
   than the source. The selection MUST be deterministic for the same intent and
   `traverseId`, so a repeat chooses the same destination; a random or roulette
   policy MUST derive its randomness from the intent. The approval names exactly
   one destination; that destination MAY redirect once under 3.9;
6. check its own lock. A locked passage refuses the request immediately with a
   terminal error to the traveller and/or the source location, and does not
   contact the destination;
7. use the user ctx's `attributes` when the passage needs them. A house-enabled
   passage already obtained them in the same user ctx; it MUST NOT reuse that
   user ctx for a later traversal. It MAY keep the user ctx in the recovery
   record for the same traversal (4.8). There is no separate attribute request.
   A no-house passage cannot consult house. A passage that requires an attribute
   and cannot obtain a verified fresh value MUST refuse;
8. sign the approval with `destination`, `checkedAt`, `expiresAt`, a fresh
   `nonce` unique to this approval, optional `texts`, and exactly one proof: the
   user ctx as `user` with no `attestation`, or the original attestation bytes
   as `attestation` with no `user`. A retry of the same intent reuses the stored
   approval and its nonce; a new approval MUST carry a new nonce;
9. send `:enter <approval>` to the destination room and return to its queue.
   The commit or redirect arrives as a reply, not as a blocking return;
10. on `[:redirect, <redirect>]`, verify the redirect: its COSE issuer is the
    destination room, its `approval` bytes are the exact approval the passage
    sent, its `destination` is a full room DID-URL other than the original
    destination and the source location, it is unexpired, and any embedded
    `house` statement binds the same approval and destination. Send
    `:enter <approval> <redirect>` to the redirect's destination and continue
    waiting. A second redirect is refused;
11. on `[:ok, <commit>]`, verify the commit's COSE signature and require its
    issuer to equal the committing room (`msg.from`). Unpack the embedded
    approval and require its COSE issuer to be the passage, its `destination`
    to be the original destination, and it to be unexpired. When the passage
    followed a redirect, require `commit.redirect` to equal the redirect it
    sent, that redirect's issuer to equal the approval's `destination`, and its
    `destination` to equal the committing room. Require `commit.ctx.parent` to
    equal the committing room, `commit.ctx.actor` (or `did`) to equal the
    intent's `did`, `intent.passage` to equal the passage, and the source
    location to be a known endpoint other than the committing room. The passage
    MAY re-verify the embedded proof; its own approval signature already covers
    those bytes. Then send `:leave <approval>` to the source location, send the
    traveller `[:child, <commit.ctx>, <commit>]`, and narrate unless
    `commit.repeat` is true. These sends are independent; the passage does not
    wait for acknowledgement of them;
12. on `[:error, { traverseId, reason }]` or timeout, send the traveller the
    error and MUST NOT send the source room a removal. The traveller remains in
    the source room. The passage MAY also send the source room an error.

The commit carries the approval the passage signed, any redirect it followed,
and the ctx the destination committed.
The passage MUST relay `commit.ctx` unchanged and MUST NOT fabricate or alter
`parent` or `rev`.

The passage MUST NOT commit or remove presence, MUST NOT accept an attested
`:traverse` from a room that is not one of its known endpoints, and MUST NOT
approve an expired or unverifiable chain. It keeps one in-memory recovery record per
traveller (4.8) and the endpoint registry (4.1). If the passage restarts, the
record is lost; the source room is not told to remove the traveller, and the
traveller may re-send the same intent, use `:resume` if the record survived, or
rely on the destination's delivery copy.

A passage that cannot determine a valid destination, is locked, cannot reach the
destination, or cannot obtain a required attribute MUST send a terminal error to
the requesting traveller and/or the source location. It MUST NOT leave an
identified request without an answer or a timeout.

**Recovery.** `:traversal?` returns the caller's record, and `:resume` re-sends
the stored step; both are subject-only and idempotent (4.8). A new intent with a
different `traverseId` replaces the record; the same `traverseId` resumes it.

### 4.3 Admission

Admission is defined in 3.4. The responsibilities divide as follows:

- The source room registers the passage in `exits`; that registration is its
  consent.
- The passage verifies the chain, its lock, and any attribute it requires,
  selects the destination, and never commits or removes presence.
- The destination verifies the approval, proof, expiry, replay, redirect, and
  its own policy, commits presence, and signs the commit.

A room MAY impose any admission rule on any role it plays: a key, a ticket, a
local `exits` requirement, or another rule. The protocol requires only the
source room's `exits` registration and a valid approval.

### 4.4 Passage locks

A passage MAY be locked. Its owner or a known endpoint room locks it with
`:lock [secret]`; a lock is global and never per-player. A caller holding the
secret, or the runtime's `global_key`, opens it for everyone with
`:unlock <secret>`. A locked passage refuses a `:traverse` immediately, and the
traveller remains in the source room.

A locked passage is a door, not a wall: it stops this route only. Whether the
traveller may reach the room another way is decided by that room's policy.

### 4.5 Narration

The passage narrates a traversal. After approving, it sends narration to the
source room, the destination room, and the traveller. The rooms broadcast the
text to their children; the passage does not broadcast to children directly.

A room MUST accept `:narrate <text> <approval> [<redirect>]` from a passage when
the approval's destination is this room, the proof's `location` is this room,
or the redirect when present names this room, and the proof is valid for a
traversal touching that room. That is a narrow passage-narration authority; it
grants no other `:narrate` power, and the room MUST NOT require owner authority
for it.

A passage-mediated `:enter` or `:leave` is silent. The room MUST NOT emit an
automatic `:arrive` or `:leave` event for it, and MUST NOT substitute its own
event when the passage sends no narration. Narrative follows the presence
change: the room MUST NOT broadcast arrival for a traveller it has not
committed, nor departure for a traveller it has not removed.

The six text slots remain available:

| Field | Audience |
| --- | --- |
| `leave` | the traveller, on departure |
| `oleave` | the others in the source room |
| `arrive` | the traveller, on arrival |
| `oarrive` | the others in the destination room |
| `nogo` | the traveller, on refusal |
| `onogo` | the others in the source room |

A passage MUST answer `:message <slot> <text>` to set the narration proposal
for one short slot (`leave`, `oleave`, `arrive`, `oarrive`, `nogo`, `onogo`).
The caller MUST be the passage owner or a known endpoint room. An unknown slot
is refused.

The passage MAY compose these into the narration it sends to each audience, or
send its own text. If it sends no narration for a room, that room's children see
no traversal event. The destination's `:child` is a technical ctx, not a world
event. When the passage narrates to the traveller directly, it SHOULD send only
the others-facing text to the room, and the room MUST exclude the traveller from
that broadcast.

A room MUST emit at most one narration event per passage message. The passage
MUST NOT narrate a commit whose `repeat` flag is true; a repeat may still relay
the ctx and commit.

The room's `:narrate` and `:narrate-to` verbs remain owner, scheduler, and
trigger presentation tools outside traversal.

### 4.6 Traversal invariants

1. **Authentication.** `msg.from` authenticates the transport hop. A COSE
   statement attributes one statement to one actor and grants only what the
   receiver's policy accepts. A receiver MUST verify every level it relies on.
2. **One intent per movement.** An intent names one traveller, one passage, and
   one `traverseId`; its issuer, `did`, and, for a source room request,
   `msg.from` agree. A traveller keeps at most one live intent.
3. **Source consent.** The source room MUST hold the passage in `exits`, verify
   current presence, and attest from its own `children`. It removes only after
   a verified destination commit.
4. **One destination.** A traversal has one final destination: the approval's
   destination, or the single redirect target. A redirected destination commits
   or errors. A multi-hop journey uses separate intents and passages.
5. **One proof.** An approval carries exactly one of `attestation` and `user`.
   A destination verifies the proof it receives and does not select a form from
   house identity.
6. **House is the source-side authority.** A house contributes placement and
   attributes; it never overrides the destination's admission policy.
7. **Silence.** The passage narrates; a room does not narrate a passage-mediated
   presence change.
8. **Registration.** `:exit` is an authority decision and MUST be authenticated
   (4.7).
9. **Fill.** One signed request, one broadcast, no acknowledgement, no retry.

Retries, expiry, and replay are specified in section 8.

### 4.7 Building and renaming passages (`:dig`)

`dig <direction> [to <name-or-did>] [back <direction>] [with <init-or-behaviour>]`
is an owner-only room command. `to`, `back`, and `with` are hard separators, so a
multi-word room name never swallows the return direction. `to` names an existing
room or creates a room named by the remaining words (default: a generated room);
`back` names the same passage in the destination room (default: the source
direction); `with` supplies an optional init snippet or behaviour reference for
a newly created room. The room creates the passage (and, when no room is named,
the room), registers the local exit, SHOULD mirror it in the destination with
`:exit` (the destination's admission policy may not require it), and only then
broadcasts `[:event, :dig, <child-ctx>, <direction>]`. The new passage's initial
endpoint pair seeds its known endpoints.

A `dig <passage-did-url> <name>` form rebinds this room's local exit name to an
existing passage, MUST NOT dig a new one, and MUST notify the passage with
`:endpoint <self>`. A local exit name is cosmetic and independent per room.
`fill <direction>` is owner-only, like `dig`. It removes this room's local
exit and broadcasts `[:event, :fill, <child-ctx>, <direction>]`.

A room that is leaving a shared passage without destroying it uses
`:endpoint <self> remove`; the other endpoints keep their exits and the
passage continues.

A `fill` also sends a COSE-signed fill-request to the passage. The passage
accepts it only from its owner or one of the initial endpoint rooms:

```text
fill-request = COSE(room, { fill: "passage", passage: <passage DID-URL>,
                            requestedAt, expiresAt })
```

The passage verifies that `msg.from` is its owner or one of the initial endpoint
rooms, that the request is signed by `msg.from`, that the requesting room is a
known endpoint, and that the request names the passage. It then signs and sends
a fill-broadcast once to every known endpoint:

```text
fill-broadcast = COSE(passage, { fill: "passage",
                                 passage: <passage DID-URL>,
                                 request: <fill-request bytes>,
                                 checkedAt, expiresAt })
```

Each endpoint verifies that the passage is in its `exits`, verifies the
passage's COSE signature, and verifies that the embedded request names the same
passage. It removes every local name for that passage and broadcasts
`[:event, :fill, ...]`; it does not ack. The passage ends after sending the
broadcast.

Fill is one-shot and best-effort: there is no retry and no acknowledgement. A
room that does not receive the broadcast keeps a stale local exit; a later
`:traverse` to the ended passage fails, and the room can remove the stale exit
locally. A `fill` by a room owner who does not own the passage is a local
removal only; the passage continues. The room owner controls `dig` and `fill`,
and only the passage owner can destroy the passage.

A newly dug room and its passage are owned by the digger. A newly dug room
starts private (`public: false`, "under construction") unless its init overrides
that prop. `dig` reports the new passage's lock secret; that secret opens the
passage's lock and is not a room admission key.

Registration is an authority decision. A room MUST NOT accept an arbitrary
`:exit <name> <passage-did-url>` from any caller. For an owned room, only the
owner (or a caller the owner's policy explicitly delegates to) may register an
exit. For an unowned room, registration MUST be tied to a verifiable far-side
dig, for example a nonce or signature from the source room that created the
passage, or to the exact configured house or root reference. A bare
unauthenticated `:exit` MUST be refused. When `dig` mirrors an exit into an
unowned destination, the mirror MUST carry that far-side proof; the source
room's owner gate does not authenticate the destination's registration. The
digger need not own the destination: the destination's owner or its local
admission policy decides whether to accept. A successful registration MUST
notify the passage with `:endpoint <self>`.

The digger's client follows the `[:event, :dig, …]` broadcast by building a
signed traversal intent for the new passage and sending `:leave <intent>` to the
room. The room forwards the attestation to the passage as `:traverse`.

### 4.8 Traversal recovery record

The passage MUST keep one in-memory recovery record per traveller, keyed by the
traveller address (`intent.did`: the bare DID for a bare-DID client, the full
DID-URL for an agent), so that `:resume` can complete a lost traversal. It is a
delivery aid, not authority: the signed intent, proof, approval, redirect, and
commit remain the authority for everything they state.

```text
traversals[subject] = {
  intent:       <intent bytes>,
  attestation?: <attestation bytes>,
  user?:        <user ctx bytes>,
  approval?:    <approval bytes>,
  redirect?:    <redirect bytes>,
  commit?:      <commit bytes>,
  updatedAt:    <unix seconds>,
  expiresAt:    <unix seconds>
}
```

The passage creates or updates the record as the traversal progresses: the
intent and proof on the request, the approval when it selects a destination,
the redirect when B redirects, and the commit when the destination commits. It
MUST verify every stored artifact before using it.

There is exactly one record per subject. The protocol allows one live intent
per traveller, so a new intent with a different `traverseId` replaces the
record and starts a new traversal; a new intent with the same `traverseId`
resumes it. An intent with the same `traverseId` but a different `passage` is
not a resume and replaces the record. A traveller SHOULD ask `:traversal?`
before starting a
different-traverseId intent, because replacement discards the old completion.

`:traversal?` (no argument) is subject-only: it compares `msg.from` with
`intent.did` and returns `[:ok, <record>]` with the stored artifacts and a
derived `state` (`sourced`, `pending`, `redirected`, or `committed`), or
`[:error, "none"]` / `[:error, "expired"]`. It MUST NOT return another
subject's record.

`:resume` (no argument) is subject-only and idempotent. It re-sends the missing
step from the record: the stored commit to the traveller as
`[:child, <ctx>, <commit>]`, the stored `[:enter, <approval>, <redirect>]` to
the redirected room, or the stored `[:enter, <approval>]` to the destination.
If the record holds only the intent and proof, or its approval has expired
while the intent is still valid, it re-runs the approval step deterministically
before sending. It replies `[:ok, <record>]` and sends the stored step
separately. It MUST NOT create a new traversal, a new approval, or a second
child; the destination is idempotent for the same
`(intent issuer, traverseId)`. If the record has no usable artifact or has
expired, it replies `[:error, reason]`.

A completed record is kept for `:resume` until a new intent for the same subject
replaces it. A scheduled cleanup MAY delete a record after its `expiresAt`;
until then the record may simply remain. `expiresAt` is
`max(intent.expiresAt, committedAt + retention)`, where `retention` is a local
configuration value. The passage MAY register the cleanup with the runtime's
`#scheduler` and MUST also check `expiresAt` lazily on lookup. The record is
memory only and is lost on restart; a lost record is not authority and does not
change a room's `children`.

## 5. House Registry and Handoffs

House is an optional runtime service (section 2). It keeps one ctx registry,
keyed by the subject DID. A bare DID and a DID with a fragment share the same
key space; the presence of a fragment does not select a different registry or a
different algorithm.

On `:did-ctx <ctx> [<commit>]`, house derives the subject from the ctx's
`actor` and verifies that `msg.from` equals `ctx.parent`. It accepts a placement
report only from a room it recognises as a world room: a room in its configured
room registry, or a room presenting a valid destination commit. Being on the
same runtime is not sufficient unless the room is also in that registry. A bare
report from an unknown room MUST be refused. The optional `commit` is the
destination room's signed traversal commit (3.4); house verifies it and requires
`commit.ctx` to match `ctx`. A passage-mediated placement update MUST carry it,
and a direct entry may omit it. House stores the new ctx and, when the
previously stored ctx named a different parent, sends `:leave <subject>` to that
old full parent DID-URL. `:did-ctx? <subject>` returns the stored ctx; the
lookup is open until world ACL policy restricts it.

House MUST NOT impersonate an identity or forward identity commands. A room
accepts a targeted `:leave <did>` only when `msg.from` equals its exact
`ctx.house` DID-URL.

### 5.1 Traversal audit

A destination room that has a `ctx.house` reference MUST send house
`:did-ctx <ctx> [<commit>]` after every committed presence change. A passage
commit includes the commit; a direct entry omits it. House verifies that
`msg.from` is the `ctx.parent` room, verifies the commit when present, and
requires `commit.ctx` to match the reported ctx. It then stores the new
placement. This is an asynchronous registry update; its failure MUST NOT undo
the commit and MUST NOT block the traversal.

House MAY also accept signed traversal approvals, destination commits, and child
evidence for audit when a runtime defines such a verb. Such an audit is
informative: rooms remain authoritative for their own `children`, and house's
placement view is eventually consistent.

### 5.2 User ctx lookup

A passage with a configured house MUST consult the source house before signing
any approval: `attestation.house` for an attested request (falling back to its
own `ctx.house` when none is named), or its own `ctx.house` for a direct
intent. House returns the traveller's signed user ctx:
current placement, child ctx, and all available attributes. There is no
per-traversal attribute request; the passage decides which attributes it uses
and MAY ignore the rest. A passage without house does not consult house and
uses the source attestation instead.

The request carries either an attestation or a direct intent:

```text
passage → house    [:traverse-ctx, <attestation> | <intent>]
house → passage    [:ok, <user-ctx>]  |  [:error, reason]
```

The request is an asynchronous request/reply. The passage returns to its queue
and handles the answer as a later reply with `reply_to` set to the
`:traverse-ctx` message ID. It MUST NOT block its queue on house.

House MUST verify the payload: for an attestation, its signature, the embedded
intent, and the source room's signature; for a direct intent, the intent's
signature and expiry. In both cases it MUST use its own stored placement for
`intent.did` and MUST NOT trust the claimed location in the attestation or the
intent. It returns a `COSE_Sign1`-signed user ctx containing at least `subject`,
`location`, `child`, `attributes`, `checkedAt`, `expiresAt`, and the original
`intent` bytes. `attributes` is the user's stored attribute map and MUST be
returned in full; house MUST NOT filter it by a caller-supplied request.

The passage MUST use the returned user ctx only for the current traversal and
MUST NOT reuse it for a later traversal. It MAY keep it in the recovery record
for `:resume` of the same traversal (4.8). If a passage requires an attribute
and house is absent, unreachable, or refuses, the passage MUST refuse the
traversal; it MUST NOT fall back to an older user ctx or a caller-supplied
value.

When house is the authority for a presentation attribute such as visibility,
the room MUST accept it only from a verified user ctx. A room that does not
delegate that attribute to house MAY accept it from the traveller or the source
attestation. If a house-backed attribute is unavailable, the room MUST use its
default or a room-owned value, never an unverified caller claim.

### 5.3 House and traversal authority

The source house is the placement and user-attribute authority for the source
side. Its user ctx is evidence: it does not decide whether a passage may move
the traveller, and it does not decide the destination's admission. The
destination need not share or trust the source house.

A house that is authoritative for a deployment MAY refuse to issue a user ctx;
the passage then refuses the traversal. A house that is offline MUST NOT cause a
fallback to a room's claim: the passage fails closed.

### 5.4 House-vouched user ctx

A traveller MAY send a traversal intent directly to a passage as
`:traverse <intent>` (section 3.3). The passage obtains the traveller's user ctx
from its configured house and signs the house-vouched approval.

House MUST verify the intent's COSE signature and require its issuer to equal
`intent.did`, `intent == "traverse"`, a `passage` value, and `expiresAt` in the
future. It MUST look up its own latest stored placement for `intent.did` and
MUST NOT trust a `source` value in the intent. It signs:

```text
user-ctx = COSE(house, {
  subject:    intent.did,
  location:   <room DID-URL>,
  child:      <stored child ctx>,
  attributes: <map>,
  checkedAt,
  expiresAt,
  intent:     <original intent bytes>
})
```

`location` and `child` MUST come from house's stored placement, not from the
caller. `attributes` MUST be the user's stored attribute map, returned in full
and not filtered by a caller-supplied request. House MUST fail closed when it
has no unexpired placement for the subject. It does not decide whether the
passage may move the traveller; that is the passage's and destination's policy.

The passage checks that `location` is one of its known endpoints, MAY use
`attributes`, signs an approval embedding the user ctx as `user` with no source
`attestation`, and sends it to the destination. The destination verifies the
user ctx and applies its local admission policy. The passage then sends
`:leave <approval>` to `location`; the source room verifies the user ctx and
applies the removal without requiring its own attestation or comparing its
local `rev`. The source room's `exits` registration is its consent to the mover.

A house-vouched traversal requires the source room to register the passage. The
source and destination houses need not be the same; the destination needs no
house and no `exits` registration. A destination MAY redirect under 3.9, and
the redirect target may be on another runtime. The attested form is the fallback
for a source side without house.

## 6. Actor Parentage

`/ma/node/0.0.1` is the only actor tree. Every actor may have children,
and the single `children` map is keyed by full actor DID-URLs. A bare DID has
no entity node; its presence is a child record in a room's `children` map, not
a separate actor tree.

A node MUST have exactly one authoritative collection of child ctx records:
`children`. Implementations MUST NOT store parallel child collections split by
kind, lifecycle, state, inventory, occupancy, or another category. Those views
MAY be derived by filtering `children`, but MUST NOT become additional sources
of truth.

A passage is a top-level node with no parent; it is not a child of either
room. Each room keeps a separate `exits` map (local name → passage DID-URL),
published in the room ctx as `exits`. The map is not a child collection: a
passage is never admitted, moved, or forgotten as a child, and the local name
conveys no authority. An implementation MUST NOT model a passage as a room
child.

Actor transfer is parent-authoritative. The child requests `:parent <ctx>`
from the candidate parent; the parent confirms with `:child <ctx>`; the child
commits the new parent and informs its former parent. House may coordinate
old-parent cleanup, but it does not change this protocol.

Valid retries are idempotent and MUST repair lost messages rather than loop:

- A parent that receives a valid repeated `:parent <ctx>` MUST confirm again
  with `:child <ctx>`, which repairs a lost confirmation.
- A child that receives `:child <ctx>` naming the in-memory **pending parent**
  (set by its own proposal or by `:hold`) MUST commit the confirmation. A
  differing confirmation that does not name the pending parent MUST be refused:
  it is a stale broadcast from a previous parent. After committing a changed
  parent the child informs its former parent with `:parent <ctx>` naming the new
  parent, and the former parent forgets the child.
- A `:child <ctx>` from the already-committed parent is a refresh, not a move:
  the child updates its cached parent-facing ctx (and `parent-ctx`) without
  changing parentage and without requiring a pending proposal.
- A confirmation exactly matching the committed ctx is a terminal
  acknowledgement: the child replies success without sending another
  `:parent`, preventing a response-to-response loop.
- When a ctx kind defines a monotone `rev`, a confirmation with a lower
  revision than the committed ctx is a successful stale acknowledgement. The
  child MUST NOT roll state back, increment its revision, or send another
  `:parent` in response.

A **verified traversal completion** is the exception to the pending-parent
rule: the destination may be unknown to the traveller before the move. The
destination's `:child <ctx>` ack MUST carry the approval as a nested `traverse`
proof. The traveller MUST accept a new parent only when the approval verifies,
its embedded `destination` equals the ack sender, and its intent `traverseId`
matches the traveller's live intent, and it then commits the new parent without
a pending proposal. Without a valid approval it MUST refuse the ack as a
foreign parent. A bare-DID client follows the same rule before it changes its
current room. The exception applies only to a live traversal.

A parent whose own ctx changes (e.g. a room's occupancy) MUST push a fresh
`:child <ctx>` to every current child, not only to the child that triggered
the change. This reuses the same `:parent`/`:child` idempotent-retry rules and
is not a separate wire form; the pushed `ctx` MUST still satisfy the base
identity rules (`actor` names the child, `parent` names the sender). A parent's own
richer self-description (e.g. a room's current occupants) MAY travel as an
additional field on that same `ctx`, nested under the key `parent-ctx` as
defined in 6.1, so it cannot collide with the child's own
name/nick/description fields. A child
SHOULD cache the most recent `parent-ctx` it accepts so it can introspect its
parent's kind and contents without a separate round trip; this cached data is
not authenticated beyond the sender check above and MAY be incomplete or absent
at the parent's discretion. A `:child` that carries no `parent-ctx` clears the
cache rather than leaving a stale snapshot.

A child announces its own termination with a ctx whose `parent` is empty; the
parent forgets it. `:parent?` returns an actor's current parent. `:children?`
returns the `children` map and is owner-gated; a container MAY answer it (and
`:contents?`) to any caller while unlocked and open.

A node SHOULD answer `:prop <key> [<value>]`: a non-empty `<value>` sets the
text prop, and an omitted or empty value clears it. The owner sets props; while
the node is unowned any caller may. Protocol-managed keys (`owner`, `parent`,
`parent-ctx`, `children`, `here`, `recovery-secret`, `lock-secret`, `locked`,
`closed`, `ctx`, `src`, `dst`) MUST be refused; each has its own verb.

Root adopts orphaned movable actors: thing, container, agent, and trigger. An
owner requests repair of a live actor with `:orphan <actor> from <parent>` on
root; for an unavailable actor, the named parent may request the same repair.
`:orphans?` lists the ctxs of root's live orphaned children.

Ownership is optional per-actor state gating parentage authority; it is a
profile convention, not part of the `/ma/node/0.0.1` handshake itself.
Parentage is placement, not ownership: a successful `:parent`/`:child`
transfer, including one triggered by `:set-parent` or `:hold`, MUST NOT change
an existing actor's owner. An actor with no owner MAY be freely proposed to a
new parent by any caller and remains unowned after that transfer. An owned
actor accepts a transfer request only from `msg.from` equal to its current
parent, its owner, or a holder of its recovery secret (below); an unrelated
caller's request MUST be refused. `:owner?` returns the current owner DID, or
none.

An owner MAY set a recovery secret on their actor. Presenting that secret with
`:claim <secret>` reassigns ownership to the presenting `msg.from` and clears
the secret, without requiring a message from the current owner. An unowned
actor with no stored secret accepts an argument-free `:claim` from any caller.
For an existing actor, `:claim` is the only ownership-changing convention
verb. `:forge` is the creation exception: it initialises a new actor's owner
from `msg.from` as specified in section 7. These are convention verbs; this
profile does not mandate their exact wire form beyond the ctx and authority
rules above.

A convention trigger verb, `:set-parent <target-parent-did-url> [ctx]`, sent
directly to the child actor, is this profile's reference way to make an actor
initiate the `:parent`/`:child` handshake of its own accord. It is not itself
part of the normative handshake in section 6 above and other trigger names
remain conforming, but implementations SHOULD accept `:set-parent` for
interop with this profile's reference actors. `:set-parent` MUST NOT change
ownership.

Two further convention trigger verbs cover the common case of an actor being
held by, or dropped by, a bare-DID caller rather than another parented actor:

- `:hold`, sent to the child actor with no argument, initiates the same
  handshake with the target parent taken implicitly from `msg.from` (a bare
  DID, never a DID-URL). It lets a caller that is not itself an addressable
  parent, such as an avatar, become an actor's parent. `:hold` is
  ownership-blind: any caller present alongside the object MAY hold it
  regardless of who owns it, and a successful hold MUST NOT change ownership.
- `:drop`, sent to a candidate parent (not the object being moved), is an
  advisory capacity pre-check that MAY be refused independently of the
  handshake itself; a caller conventionally sends it before triggering
  `:set-parent`/`:hold` on the object, but it never itself changes parentage.

Both are convention verbs outside the normative handshake, like
`:set-parent`.

### 6.1 The child ctx record

The normative field catalogue for these shapes and the other lambda-ma
records is [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md).

A child ctx is the record stored in the parent's `children` map under the
child's key. It is a flat text-keyed map; receivers MUST tolerate unknown keys.
`actor`, `parent`, `kind`, and `protocol` are structural: the parent validates
`actor` against the sender and stamps `parent`, and it stamps `rev` on a
committed presence change. Presentation fields accepted from a child ctx or a
proof are limited to the allowlist (`name`, `nick`, `description`, `visible`,
and optional presentation attributes such as `colour`/`color`, `icon`, and
`image`); a merge MUST NOT accept structural fields, `children`, `exits`,
`owner`, or secrets.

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

A movable kind's child ctx is its node ctx. A trigger defaults to
`visible: "false"`. A passage adds `endpoints` (the list of rooms that have
registered it) and `locked` (`"true"` or `"false"`). A container has no
additional ctx fields; its contents are derived from its own `children` map.

A bare DID has no entity node; the room synthesises its presence record as a
`h00man` child ctx:

| Key | Type | Meaning |
| --- | --- | --- |
| `actor`, `did` | text | the bare DID |
| `parent` | text | the room's full DID-URL |
| `kind` | text | `"h00man"` |
| `protocol` | text | `/ma/agent/0.0.1` |
| `name`, `nick`, `description` | text | presence identity; name and nick default to the DID |
| `rev` | integer | monotone presence revision |

#### Room ctx

`room-ctx` is a room's published snapshot. `:look` replies with it, and it is
the nested `parent-ctx` in every `:child` acknowledgement sent by a room. It is
a flat text-keyed map:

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
room ctx, from the `parent-ctx` snapshot, and from automatic `:arrive` and
`:child-ctx` broadcasts. The child remains in the authoritative `children` map
and continues to receive room broadcasts and direct RPCs.

#### Parent-ctx and child acknowledgements

Every `:child <ctx>` acknowledgement carries the sender's own ctx as a nested
`parent-ctx` field: the room ctx for a room, and the node or passage ctx
otherwise. The child caches this snapshot; a `:child` without `parent-ctx`
clears the cache. It is never a second child collection.

The entry replies that carry a child ctx are:

- a direct bare-DID entry replies `[:ok, <h00man child-ctx>]`;
- a direct actor entry replies `:ok` or `[:ok, "entered"]` and sends a
  `:child <ctx>` acknowledgement with the nested `parent-ctx`;
- a passage entry replies `[:ok, <commit>]`; the commit embeds the committed
  child ctx, and the passage relays `[:child, <ctx>, <commit>]` to the
  traveller.

A visible new child is announced to the other children as
`[:event, :arrive, <child-ctx>]`; a changed known child is broadcast to the
room's children as `[:event, :child-ctx, <child-ctx>]`. After a room's ctx changes it MUST push a
fresh `:child <ctx>` to every current child, so each child's cached `parent-ctx`
stays current.

### 6.2 Roll-call (tree recount)

Any node MAY answer `:roll-call [begin [<seconds>]|end]` and `:roll-call-child`.
The owner or the current parent authorises a roll-call; a timed `end` may also
come from `#scheduler`. `begin` starts a shadow map and sends an argument-free
`:roll-call-child` to each known child. Each child answers by re-announcing to
its current parent with the ordinary `:parent <ctx>`; the parent records each
answer in the shadow map. A child with a parent change in flight does not answer
the old parent's roll-call, because its pending destination is where it will
land. `end` swaps the shadow map in as the authoritative
`children` collection; a child that never answered is dropped. If nobody
answered while the live collection was non-empty, the live collection is kept
and the result is reported as no answers. `begin <seconds>` registers one timed
`end` through `#scheduler`. Roll-call has no parenting side effects: answering
is an ordinary idempotent `:parent` announcement.

### 6.3 Item transfer through root

Container transfer is a two-phase, root-relayed form over the same parentage
handshake. Root is a pure relay: it validates the transfer ctx and forwards it,
but it never relocates an item or decides spatial admission. Root needs no
entity directory for this: the ctx names the item and container, and root
forwards to those addresses. Entity existence belongs to the runtime manifest,
not to root's state. Root is in the message path, not the parentage or
admission path: the container decides `:put`, the item decides `:take`, and the
`:parent`/`:child` handshake commits the move. House is not part of an ordinary
item transfer; a container whose local policy uses house attributes consults
house itself.

`:put <container-did-url>` is sent to the item. The item validates the caller,
mints a transfer `id`, sends `:put-request <ctx>` to root, and replies
`[:ok, id]`. The ctx has text fields `action` (`"put"`), `id`, `requestor`,
`item`, and `container`, of which the last three MUST be full actor DID-URLs.
Root validates the ctx, sends the requestor `:put-event <ctx>` with status
`"ok"` (accepted for relay), and sends `:put <ctx>` to both the container and the
item. The container checks lock, closed state, capacity, and location; on refusal
it sends the requestor `:put-event` with status `"failed"` and a `reason`,
superseding the initial relay acknowledgement. The item then drives the ordinary
`:set-parent` handshake to the container.

`:take <item-did-url>` is sent to the container. It checks lock/closed state and
that the named item is a child, mints an `id`, sends `:take-request <ctx>` to
root, and replies `[:ok, id]`. Root validates the ctx, sends the requestor
`:take-event <ctx>`, and relays `:take <ctx>` to the item; the item drives the
ordinary `:hold` handshake to the requestor. A relayed `:take` is authorised only
when it comes from the root of the containing actor's runtime and the item still
names that container as its parent.

## 7. Entity Creation (`:forge`)

A room accepts `:forge <ctx>` as a direct request to create a new entity. There
is no avatar-mediated or root-mediated creation path. The room is the creation
gate and the new entity's location, not its parent. It MUST require the forger
to be present in its `children`; a forge from an absent caller is refused with
`[:error, reason]`.

Forge ctx MUST contain:

| Key | Type | Meaning |
| --- | --- | --- |
| `kind` | text | Protocol id of the kind to create, e.g. `/ma/thing/0.0.1`. |
| `name` | text | Name of the new entity. |

Forge ctx MAY contain:

| Key | Type | Meaning |
| --- | --- | --- |
| `behaviour` | text | Optional behaviour CID override for the new entity. |

Forge ctx MUST NOT contain an `owner` field. The new entity's owner is always
the bare DID or actor DID-URL in `msg.from` of the `:forge` request.

The new entity's `parent` is also `msg.from`: a forged entity is born into the
forger's hand, never into the room's `children`. Its initial `here` is the room.

Forge ctx MUST NOT contain caller-supplied initialisation code or text. The
room is solely responsible for the new entity's initial state.

The room MAY refuse a `:forge` request for any local policy reason (for example,
an occupancy limit) by replying `[:error, reason]`. On refusal, no entity is
created.

On acceptance, the room:

1. Creates the new entity with `owner` and `parent` set to `msg.from`, and
   initial `here` set to its own full DID-URL.
2. Replies `[:ok, <new actor DID-URL>]`.

The new entity's genesis then proposes itself to `msg.from` through the
ordinary `:parent`/`:child` exchange (section 6).

## 8. Authority and Revisions

`msg.from` is the sole authenticated fact for the transport hop. A room
authorises direct DID presence only when `msg.from` equals the bare DID key.
Actor parent/child flows authorise the exact full actor DID-URL specified by
their ctx.

A delegated presence change is authorised only by a verified approval. There
are four presence-commit paths:

- **Direct entry:** the room commits or refreshes the presence of `msg.from`
  itself (3.5).
- **Attested passage entry:** an approval carrying a verified source room
  attestation, received from a passage (3.2, 3.4).
- **House-vouched passage entry:** an approval carrying a verified user ctx,
  received from a passage (3.3, 3.4).
- **Redirected passage entry:** an approval whose destination is another room,
  presented with a verified redirect naming this room (3.9).

The destination applies its local admission policy and verifies whichever proof
the approval carries. An approval carries exactly one of `attestation` and
`user`, never both and never neither. Removals are the traveller's own
argument-free `:leave`, a registered passage's `:leave <approval>`, or a
house-targeted `:leave <did>` (3.7).

A COSE signature proves which entity signed a statement; it does not make the
statement true. A source attestation is a claim about that room's own
`children`. A destination commit is trusted at the passage hop only after the
commit and its embedded approval verify. A user ctx is evidence about placement
and attributes. In every case the receiver's own policy decides what the
statement is worth. Implementations MUST NOT treat a signature as a substitute
for the checks in sections 3 and 4.

The room's `children` map is the single authoritative child collection.
The intent, attestation, approval, redirect, and commit describe one movement;
they are never stored as a parallel child list, occupancy list, or inventory. A
destination that caches an approval for idempotency keeps it in a short-lived
in-memory set, not as a second source of presence truth.

Each authoritative child ctx, and each room or container ctx, has a monotone
revision. A lower revision from an otherwise authorised sender is
stale and MUST NOT roll state back. Revisions order authoritative snapshots and
retries; they never substitute for sender authentication or chain verification.
A child `rev` is bumped by the room on each committed presence change, including
a passage entry. The optional `presenceRev` in an intent is an optimistic read
of that revision; a mismatch is a stale request, not an authority bypass.

Retries are idempotent:

- a repeated `:leave <intent>` is safe and changes no presence;
- a repeated approval at the destination MUST reply with the existing committed
  child ctx and MUST NOT create a second child or arrival;
- a repeated `:leave <approval>` at the source room is an idempotent success;
- a retry approval re-sends `:enter` and MAY re-send the idempotent source
  removal; duplicate destination replies complete at most once.

Freshness and replay are enforced at every hop:

- the intent, approval, redirect, and user ctx carry absolute `expiresAt`; an
  expired value is a refusal at the authorising stage;
- the source room compares the attested source child `rev` with the current
  child before removing; a mismatch MUST NOT remove the current child;
- the destination consumes `(passage, nonce)` or, when no nonce is present,
  `(intent issuer, traverseId)`;
- a passage keeps one in-memory recovery record per traveller (4.8). It is a
  delivery aid, not authority; its `repeat` flag only suppresses duplicate
  narration.

A source room's `exits` map is an authority list, not presentation. Registering
a passage authorises it to move travellers from that room and to send removal
and narration for a traversal. A destination's registration is local admission
policy. Implementations MUST protect `:exit` registration as specified in 4.7.

## 9. Replies and World Events

Lambda-ma has two separate message layers.

The technical layer uses actor replies and direct technical messages. Queries,
structured state, configuration, validation, and errors MUST use `:ok`,
`[:ok, value]`, `[:redirect, <redirect>]`, or `[:error, reason]`. Examples
include `:enter`, `:leave`, `:traverse`, `:redirect`, `:traversal?`,
`:resume`, `:ends?`, `:look`, `:who?`, `:exits?`, `:contents?`, `:did?`, and
`:owner?`.

A traversal is ack-gated at the destination hop. The passage sends
`:enter <approval>` and handles the destination's `[:ok, <commit>]`,
`[:redirect, <redirect>]`, or `[:error, …]` as a later reply. Only after a
verified commit does it send the source removal, relay the committed ctx
and commit to the traveller as `:child`, and optionally narrate (3, 4.2).
In the house-vouched form it first obtains and verifies the signed user ctx
from the source house; the rest of the flow is identical. A refusal is a
technical `[:error, reason]` from the actor that refuses, and any of the
source room, passage, or destination MAY send it directly to the
traveller. A refusal MUST NOT be expressed as a presence change.

Root's `[:deny, reason]` is a policy refusal for an unqualified entry. It is
terminal and is not a traversal error.

The world-event layer uses unsolicited `[:event, <name>, <args…>]` messages.
Arrival,
departure, child ctx refresh (`:child-ctx`), speech, emotes, transfer,
world-building outcomes (`:dig`, `:fill`), and ambient narration (`:narrate`)
are events. A room emits their narrative text
after its authoritative local state change, except that a passage-mediated
`:enter` or `:leave` is silent by default and the passage supplies the
traversal narration (section 4.5). Clients display these events and MUST NOT
derive or invent an alternate narrative from an actor acknowledgement. A room's
`:narrate` and `:narrate-to` verbs emit `[:event, :narrate, <text>]`; they are
authorised for the room owner, the runtime `#scheduler`, the designated
`trigger` child while it is present, or a passage presenting a valid approval
or redirect for a traversal touching that room.

The passage's narration is the traversal event. The passage's relayed `:child`
and the destination's commit are technical messages, not world events. A commit
marked `repeat` or a repeated `:child` MUST NOT emit a second traversal
narration unless the passage explicitly sends one.

A direct, non-broadcast notice MAY use `[:print, text]`.
