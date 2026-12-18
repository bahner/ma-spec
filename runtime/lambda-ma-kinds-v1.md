# ma-lambda-ma-kinds-v1 — Lambda-ma kinds

**Status:** Recommendation
**Version:** 2.0.0
**Date:** 18 December 2026

---

## Abstract

A lambda-ma world is built from node kinds, an optional virtual-item extension,
and service actors. This document defines, for each kind, what it is, what it is
useful for, the verbs it MUST answer, and the shapes of the commands and ctx or
records exchanged with it. It folds the former base-node protocol, entity model,
and record catalogue into one reference.

Behavioural algorithms — entry, traversal routing, parentage, ownership
handoffs, house reconciliation, and authority checks — are specified in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md). This document defines the wire
shapes and command surfaces those algorithms exchange. Where a detail is purely
an algorithm, it is referenced there rather than repeated here.

Companion documents:

- [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) — the behavioural world profile
- [ma-standard-actors-v1.md](ma-standard-actors-v1.md) — the reserved `#root`
  and `#scheduler` actors
- [ma-messaging-format-v1.md](../core/ma-messaging-format-v1.md) — message
  envelopes and term encoding
- [ma-runtime-v1.md](ma-runtime-v1.md) — runtime spec, including the base
  runtime ctx (§3.4)
- [ma-lambda-ma-schedules-v1.md](ma-lambda-ma-schedules-v1.md) — dynamic
  schedules

---

## Table of contents

1. Notational conventions
2. Entity model
3. `/ma/node/0.0.1` — base node kind
4. Movable objects
5. `/ma/thing/0.0.1`
6. `/ma/container/0.0.1`
7. `/ma/agent/0.0.1`
8. `/ma/passage/0.0.1`
9. `/ma/room/0.0.1`
10. `/ma/trigger/0.0.1`
11. `/ma/faucet/0.0.1` (lambda-ma extension)
12. Service actors
13. Shared traversal records
14. Events and reply payloads
15. Conformance checklist

---

## 1. Notational conventions

All content exchanged between actors is CBOR-encoded per
[ma-messaging-format-v1.md §2.4](../core/ma-messaging-format-v1.md).

- An **atom** is a CBOR text string beginning with `:` (e.g. `:ok`, `:look`).
- A **tuple** is a CBOR array whose first element is an atom
  (e.g. `[":enter", ctx]`).
- Verb descriptions use `verb_atom` for atoms and `[verb_atom, arg1, …]` for
  tuples. A request may be sent as either form when no arguments are required.
- `→` separates a request from its reply.
- Arguments in `<angle brackets>` are required; arguments in `[square
  brackets]` are optional.
- Unless stated otherwise, a successful verb replies `:ok` or
  `[:ok, <value>]`, and a failure replies `[:error, <reason>]`, with `reply_to`
  set to the originating message ID.
- Actor references crossing a client, runtime, or actor boundary MUST be full
  DIDs or DID-URLs. `#root`, `#scheduler`, `#house`, and `#concourse` are prose
  shorthand only; a bare fragment is never a wire value or stored ctx value.
- Record maps are flat CBOR text-keyed maps. Receivers MUST tolerate unknown
  keys once they have identified the shape.

---

## 2. Entity model

### 2.1 Actors and the node tree

Every actor has a full DID-URL. A bare DID has no entity node; it is an
authenticated identity that appears as a presence record (`h00man`) in a room's
`children` map. The bare DID and full actor DID-URL share one `children` map
and one presence protocol, keyed by each actor's address.

Every node has exactly one authoritative child collection, `children`. Views
such as `who?`, `occupants?`, `things?`, and `contents?` are derived from it;
they are never stored as parallel child collections. A passage is a top-level
connection, never a child of either endpoint room. A room references a passage
through its own `exits` map, which is local presentation and source-side consent
to leave.

### 2.2 Kind overview

| Type | Protocol / presence | Role | Use |
| --- | --- | --- | --- |
| Node | `/ma/node/0.0.1` | base actor-tree protocol | shared node identity, tree maintenance, props |
| Thing | `/ma/thing/0.0.1` | plain movable object | loose objects, furniture, props, tools |
| Container | `/ma/container/0.0.1` | movable object that holds children | chests, bags, inventories, crates |
| Agent | `/ma/agent/0.0.1` | movable object that can move itself | NPCs, pets, autonomous walkers |
| Passage | `/ma/passage/0.0.1` | top-level connection between rooms | doors, gates, portals, cross-runtime links |
| Room | `/ma/room/0.0.1` | place owning children and exits | locations, zones, gathering spaces |
| Trigger | `/ma/trigger/0.0.1` | room-child sensor with rules | counters, game rules, ambient narration |
| Faucet | `/ma/faucet/0.0.1` | thing extension hosting virtual items | dispensers, consumables, generated props |
| Bare DID presence | room child kind `h00man` | authenticated identity without entity node | human clients such as Operator |
| House | optional service actor | source-side placement and attributes | deployment rules, user-ctx, audit |

The faucet is a lambda-ma extension beyond the six base kinds; its class entity
reports protocol `/ma/faucet/0.0.1` and kind `thing`. A trigger is a base kind
but is hidden by default (`visible: "false"`).

### 2.3 Parentage, placement, and ownership

Three concepts are separate:

- **Parentage** — which actor's `children` map holds the node, or which room
  holds a bare-DID presence record. Parent changes use `:parent`/`:child`.
- **Placement** — the room a movable actor is currently in, published as `here`
  and cascaded by `:here`. A held object is parented to its holder and follows
  the holder's room.
- **Ownership** — optional per-actor state gating authority such as props,
  locks, and policy. Relocation, holding, putting, and taking MUST NOT change
  ownership. `:claim` is the explicit ownership change for an existing actor;
  `:forge` is the creation exception that initialises the new actor's owner and
  parent from `msg.from`.

Ownership summary:

| Type | Claimable | Owner controls | Recovery secret |
| --- | --- | --- | --- |
| Room | yes, first claim/transfer | room props, naming, `dig`, `fill`, exit registration, policy | no separate room flow |
| Passage | yes | passage configuration and `:fill` destruction | node ownership conventions |
| Thing, container, agent, trigger | yes | props, visibility/fixed, locks where applicable | yes |
| Faucet class | yes | class props, `:mint`, item presentation | yes (class) |
| Faucet item | no | n/a — class owns the item | no |
| Bare DID presence | no entity | n/a | n/a |
| Root | no world ownership | root props including `start` via the ordinary node `:prop` gate; runtime/service configuration | n/a |
| Scheduler, house | no world ownership | runtime/service configuration | n/a |

A newly dug room is owned by its digger and starts private (`public: false`)
unless its init overrides that prop. Room props are owner-only even before the
room is claimed; an unowned room refuses `:prop`.

### 2.4 Record classes and sharing

Lambda-ma exchanges four record classes:

- **Authoritative stored records** — persisted state such as child ctx entries
  in a parent's `children` map and house placement records.
- **Derived or published snapshots** — computed from authoritative state when
  needed, such as the runtime ctx, room ctx, nested `parent-ctx`, and
  presentation entries. They are never stored as a second source of truth.
- **Signed statements** — portable `COSE_Sign1` objects carrying traversal
  intent, proof, approval, redirect, commit, or passage-fill messages.
- **Ephemeral records** — in-memory delivery aids such as a passage's traversal
  recovery record and a node's roll-call shadow map. They confer no authority.

A child with `visible: "false"` remains in the authoritative `children` map and
receives broadcasts and direct RPCs, but is excluded from published room ctx,
nested `parent-ctx`, and automatic broadcasts. `rev` is a monotone integer where
present; a lower revision from an otherwise authorised sender is stale and MUST
NOT roll state back.

---

## 3. `/ma/node/0.0.1` — base node kind

### 3.1 Purpose

`/ma/node/0.0.1` is the base protocol for every lambda-ma node. It defines the
four read-only questions every node MUST answer, the shared node ctx fields, and
the recommended tree-maintenance verbs used to parent, repair, and recount the
actor tree. Every lambda-ma kind extends this protocol.

**Use:** shared addressing, presentation, parentage, and tree repair for every
node actor.

### 3.2 Verbs

Every node MUST answer the four read-only questions:

| Verb | Question |
| --- | --- |
| `:name?` | What is your full name? |
| `:nick?` | What short label do people use for you? |
| `:description?` | How would you describe yourself in one line? |
| `:kind?` | What protocol/kind are you? |

A conforming node SHOULD also answer the tree-maintenance verbs:

| Verb | Effect |
| --- | --- |
| `:parent <ctx>` / `:child <ctx>` | propose / acknowledge a parent-child link |
| `:parent?` | reply with the current parent DID-URL |
| `:children?` | reply with the children map (owner-gated; a container MAY answer while open) |
| `:prop <key> [<value>]` | set or clear one text prop (owner; protocol-managed keys are protected) |
| `:roll-call [begin [<seconds>]]` / `:roll-call end` | recount the children into a shadow map |
| `:roll-call-child` | answer a roll-call by re-announcing to the current parent |
| `:phone-home` | re-announce to the current parent |
| `:orphan-root` | fall back to the runtime root as parent |
| `:here <room>` | learn the current room and cascade it to children |

`:forge <ctx>` is defined on `/ma/room/0.0.1` (§9.4.6); other kinds may inherit
the shared creation handler. `:look` and `:about` presentation queries are
defined for movable objects in §4.3.4 and for rooms in §9.4.7.

### 3.3 Node ctx

A movable node publishes the common child/node ctx fields. Kinds may add fields
(such as a passage's `endpoints` and `locked`) or replace the published shape
(such as a room's room ctx). A bare-DID presence has its own variant (§9.3.1).

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `actor` | text | MUST | the node's full DID-URL |
| `parent` | text | MUST | the proposed or current parent's address |
| `kind` | text | MUST | the node kind text (`thing`, `container`, `agent`, `trigger`, `passage`, `room`, `h00man`) |
| `protocol` | text | MUST | the node's protocol ID, e.g. `/ma/thing/0.0.1` |
| `name`, `nick`, `description` | text | MUST | presentation identity |
| `visible` | text `"true"` / `"false"` | MAY | `"false"` hides the node from published room state; default visible except trigger |
| `fixed` | boolean | MAY | `#t` blocks relocation |
| `here` | text | MAY | current room DID-URL, `""` outside a room |
| `rev` | integer | MUST on room presence | monotone presence revision where the parent stamps one |

`actor`, `parent`, `kind`, and `protocol` are structural. A parent validates
`actor` against the sender (or verified proof), stamps `parent`, and stamps
`rev` on a committed presence change. Presentation fields accepted from a child
ctx or proof are limited to `name`, `nick`, `description`, `visible`, and
optional presentation attributes such as `colour`/`color`, `icon`, and `image`.
A merge MUST NOT accept structural fields, `children`, `exits`, `owner`, or
secrets.

When stored in a parent's `children` map, the child ctx equals the value keyed
by the child's `actor` address. The same ctx is the parent-facing record the
child announces with `:parent <ctx>`.

### 3.4 Command details

#### 3.4.1 `:name?`, `:nick?`, `:description?`, `:kind?`

```text
Request    :name?  |  :nick?  |  :description?  |  :kind?
Gate       read-only; open to every caller
Reply      [:ok, <text>]
```

They MUST NOT change the node and MUST NOT fail because a value is unset. The
fallbacks are:

| Verb | Fallback |
| --- | --- |
| `:name?` | the node's own address or fragment |
| `:nick?` | the node's name |
| `:description?` | a short non-empty phrase, e.g. `"A node."` |
| `:kind?` | the node's protocol ID |

The exact fallback text is implementation-specific. A room overrides its default
display name with `Construct`.

#### 3.4.2 `:parent` and `:child`

```text
Request    [":parent", <ctx>]    child announces itself to a candidate parent
Reply      :ok  or  [:error, reason]

Request    [":child", <ctx>]     parent acknowledges or refreshes a child
Request    [":child", <ctx>, <commit>]  traversal completion relayed by a passage
Reply      :ok  or  [:error, reason]
```

`ctx` is the child ctx defined in §3.3. Every `:child` acknowledgement embeds
the parent's own ctx under the nested key `parent-ctx`: the room ctx for a room
(§9.3), and the node or passage ctx otherwise. A child caches the most recent
`parent-ctx` it accepts; a `:child` without `parent-ctx` clears the cache. The
nested snapshot is never a second child collection. A child terminates its
membership with a ctx whose `parent` is empty.

`:parent`/`:child` verification, retry idempotency, roll-call, and traversal
completion rules are algorithms in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6.

#### 3.4.3 `:prop`

```text
Request    [":prop", <key>]             clear one prop
           [":prop", <key>, <value>]    set one text prop
Reply      :ok  or  [:error, reason]
Gate       owner; while unowned any caller MAY set props
```

Protocol-managed keys (`owner`, `parent`, `parent-ctx`, `children`, `here`,
`recovery-secret`, `lock-secret`, `locked`, `closed`, `ctx`, `src`, `dst`) MUST
be refused; each has its own verb. Changing a prop-backed ctx field
re-announces the node ctx to its parent.

#### 3.4.4 Roll-call and tree repair

```text
Request    [":roll-call", "begin"]  |  [":roll-call", "begin", <seconds>]
           [":roll-call", "end"]
Request    :roll-call-child  |  :phone-home  |  :orphan-root
Request    [":here", <room-did-url>]
```

`:roll-call begin` builds a temporary shadow `children` map and sends
`:roll-call-child` to known children; each answers by re-announcing with
`:parent <ctx>`. `:roll-call end` swaps the shadow map into the authoritative
`children`. A timed end may be registered through `#scheduler`. The full recount
and repair algorithms are in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6.2.

### 3.5 Notes and invariants

- The four read-only questions are the only MUST verbs in this base protocol;
  tree-maintenance verbs are SHOULD.
- `children` is the single authoritative child collection for every node.
- A node is addressed by its full DID-URL; a bare DID is never a node address.

---

## 4. Movable objects

### 4.1 Purpose

`thing`, `container`, `agent`, and `trigger` are movable objects. A faucet is an
extension of thing. They are ordinary node actors with a `parent` and, when
placed, a `here` room. They can be held, dropped, put into containers, taken
out, relocated, owned, and recycled.

**Use:** the movable content of the world: props, inventory, creatures, sensors,
and dispensable items.

### 4.2 Verbs

In addition to the base node surface (§3), all movable objects MUST answer:

| Verb | Effect |
| --- | --- |
| `:where?` | reply with the current parent DID-URL, or `"(none)"` |
| `:set-parent <target-did-url> [ctx]` | propose relocation to `<target>` |
| `:hold` | be held by the caller (relocate to `msg.from`) |
| `:put <container-did-url>` | initiate a put, or accept a relayed put ctx |
| `:take <item-did-url>` | initiate a take, or accept a relayed take ctx |
| `:recycle` | end the object |
| `:owner`, `:owner?` | read the current owner or `"(none)"` |
| `:claim [<secret>]` | claim ownership, optionally consuming a recovery secret |
| `:set-recovery-secret <secret>` | set a one-time recovery secret (owner) |

Movable objects SHOULD also answer the read-only presentation queries `:look`
and `:about` (§4.3.4). Ownership and handshake algorithms are in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6; the shapes of their commands are
here.

### 4.3 Command details

#### 4.3.1 Ownership verbs

```text
Request    :owner  or  :owner?
Reply      [:ok, <owner-did>]  or  [:ok, "(none)"]

Request    :claim  |  [":claim", <secret>]
Reply      :ok  or  [:error, reason]

Request    [":set-recovery-secret", <secret>]
Gate       owner
Reply      :ok  or  [:error, reason]
```

`:claim` without a secret succeeds only for an unowned actor with no stored
secret. With a secret it consumes the one-time secret and sets `msg.from` as
owner. `:set-recovery-secret` requires an existing owner. Holding, relocation,
and container transfer MUST NOT change ownership.

#### 4.3.2 Relocation verbs

```text
Request    :where?  or  :parent?
Reply      [:ok, <parent-did-or-url>]  or  [:ok, "(none)"]

Request    [":set-parent", <target-did-url>]  or  [":set-parent", <target-did-url>, <ctx>]
Request    :hold
Gate       current parent, owner, orphan-owner recovery, or unowned (see [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6)
Reply      :ok  or  [:error, reason]
```

`:hold` takes its target parent implicitly from `msg.from` (a bare DID), is
ownership-blind, and MUST NOT change ownership. `:set-parent` likewise MUST NOT
change ownership. `:hold` is refused while `fixed: true`. `:recycle` ends the
object; it requires the owner for an owned object (or the faucet owner for a
virtual item).

#### 4.3.3 Container transfer verbs

Relayed transfer records use the text fields `action` (`"put"` or `"take"`),
`id`, `requestor`, `item`, and `container`; the last three are full actor
DID-URLs.

```text
Request    [":put", <container-did-url>]  or  [":put", <transfer-ctx>]
Reply      [:ok, <id>]  or  [:error, reason]
           requestor later receives [:put-event, <event-ctx>]

Request    [":take", <item-did-url>]  or  [":take", <transfer-ctx>]
Reply      [:ok, <id>]  or  [:error, reason]
           requestor later receives [:take-event, <event-ctx>]
```

An event ctx carries `action`, `id`, `requestor`, `item`, `container`, and
`status` (`"ok"` or `"failed"`), with a `reason` on failure. Root only validates
and relays; the container decides admission and the item drives the ordinary
parentage handshake. The full put/take algorithms are in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6.3.

#### 4.3.4 Presentation queries

```text
Request    :look  |  :about
Gate       read-only; open to every caller
Reply      [:ok, <text>]
```

`:look` returns a short human-readable presentation summary; `:about` returns a
richer one. For a thing or agent `:look` is name and description; for a
container it also reflects the locked/closed state and contents summary; for a
passage it reflects its endpoints, owner, and lock state. These two verbs are
SHOULD for movable kinds and MAY be omitted by a kind with no human-readable
presentation. A room MUST answer `:look` with the room ctx map (§9.4.7).

### 4.4 Notes and invariants

- A movable object's parent is its holder or container or room; `here` is its
  current room, `""` outside a room.
- `visible: "false"` hides the object from published room state but it remains
  a child and receives broadcasts and direct RPCs.
- `fixed: true` blocks all relocation (`:set-parent`, `:hold`, `:put`, and the
  item side of `:take`); `:recycle` is a destroy and remains available to the
  owner.
- Faucet virtual items share these verbs but are not independently ownable
  (§11).

---

## 5. `/ma/thing/0.0.1`

### 5.1 Purpose

A thing is the plain movable object. It carries presentation props and the
common node ctx, participates in the ordinary parentage handshake, can be held,
put, taken, dropped, relocated, owned, claimed, or transferred through a
recovery secret, and may be hidden or fixed.

**Use:** loose objects, furniture, props, labels, tools, and any world object
that is moved, examined, owned, or carried.

### 5.2 Verbs

A thing extends `/ma/node/0.0.1` (§3) and the movable-object verbs (§4.2). It
adds no required verbs beyond those surfaces. It answers `:look` and `:about`
as presentation queries (§4.3.4).

### 5.3 Ctx

A thing's published ctx is the common node ctx in §3.3 with no additional
fields. Its contents are not a thing concept; use a container for contents.

### 5.4 Notes

- `fixed: true` blocks relocation; `visible: "false"` hides it from published
  room state.
- Ownership, claiming, and parentage are independent; see §2.3 and §4.3.

---

## 6. `/ma/container/0.0.1`

### 6.1 Purpose

A container is a movable object that holds other actors in its own `children`
map. Its contents view is derived from that one map. A container may be locked,
unlocked, opened, and closed, with owner-gated access.

**Use:** chests, bags, inventories, carried kits, crates, and nested
containers.

### 6.2 Verbs

A container extends `/ma/node/0.0.1` (§3) and the movable-object verbs (§4.2),
and MUST answer:

| Verb | Effect |
| --- | --- |
| `:contents?` | reply with the list of contained child ctxs, or `[:error, reason]` while locked or closed |
| `:locked?` | reply `"true"` or `"false"` |
| `:lock [secret]` | lock (owner), optionally storing a `secret` for `:unlock` |
| `:unlock [secret]` | unlock (owner, or holder of the stored secret) |

A container MAY also answer `:open` and `:close` for an unlocked, owner-gated
access state; `:contents?` and `:children?` refuse while locked or closed.

### 6.3 Ctx

A container's published ctx is the common node ctx in §3.3 with no additional
fields. Its contents are derived from its own `children` map; there is no
separate `contents` ctx field.

### 6.4 Command details

```text
Request    :contents?
Gate       open container
Reply      [:ok, [<child-ctx>, …]]  or  [:error, reason]

Request    :locked?
Reply      [:ok, "true"]  or  [:ok, "false"]

Request    [":lock"]  |  [":lock", <secret>]
Gate       owner
Reply      :ok  or  [:error, reason]

Request    [":unlock"]  |  [":unlock", <secret>]
Gate       owner, or caller presenting the stored secret
Reply      :ok  or  [:error, reason]
```

A bare `:lock` preserves an existing stored secret; providing a secret replaces
it. `:look` returns a short summary reflecting the locked/closed state and
contents; `:about` returns the richer summary (§4.3.4).

### 6.5 Notes and invariants

- A container holds children and travels with its parent; holding or moving it
  does not change its owner.
- Locking a container requires an existing owner; `:lock` never claims
  implicitly.
- Contents are always the container's authoritative `children` map; no second
  contents collection may be stored.

---

## 7. `/ma/agent/0.0.1`

### 7.1 Purpose

An agent is a movable object that can move itself. It is its own traveller: it
mints a `traverseId`, signs a traversal intent, sends `:leave <intent>` to its
current room, and accepts a resulting `:child <ctx> <commit>` only when the
commit chain names its live intent. It keeps one traversal in flight in memory
and may answer `:exits?` from the room ctx cached in its last `:child` ack.

**Use:** NPCs, pets, wandering monsters, delivery actors, ducks, and automated
actors driven by a client or scheduler.

### 7.2 Verbs

An agent extends `/ma/node/0.0.1` (§3) and the movable-object verbs (§4.2), and
MUST answer:

| Verb | Effect |
| --- | --- |
| `:wander [direction]` | move through the named exit, or pick an available exit from the cached room ctx |
| `:exits?` | reply with the exits from the room ctx cached in its last `:child` ack |

### 7.3 Ctx

An agent's published ctx is the common node ctx in §3.3 with no additional
fields. Its live traversal intent and cached room ctx are internal state, not
published ctx fields.

### 7.4 Command details

```text
Request    [":wander"]  |  [":wander", <direction>]
Gate       free agent or owner; agent must be in a room and not fixed
Reply      :ok  or  [:error, reason]
```

With no direction the agent picks an available exit from its cached room ctx.
The movement and commit-verification algorithm is in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3 and §4.2.

```text
Request    :exits?
Gate       read-only
Reply      [:ok, <exit-entry-list>]
```

Exit entries are presentation entries (§9.4.8) derived from the cached room
ctx.

### 7.5 Notes

- An agent is always its own traveller; there is no separate avatar identity
  node in this profile.
- It accepts the relayed `:child` only with a verified destination commit whose
  embedded approval names the passage and whose destination equals the ctx
  `parent`.
- A scheduled `:wander` is authorised because `#scheduler` only dispatches back
  to the fragment that registered the schedule.

---

## 8. `/ma/passage/0.0.1`

### 8.1 Purpose

A passage is a top-level movement connection between room endpoints. It is
never a child of either endpoint room; each room references it through its own
`exits` map under a cosmetic local name. One passage is one object and has one
lock. The passage verifies traversal proofs, selects a destination, signs the
approval, and relays the destination's commit; it never commits or removes
presence itself. Its known endpoints are its initial pair plus rooms that have
notified it with `:endpoint`.

**Use:** doors, gates, portals, secret passages, one-way or two-way routes,
cross-runtime links, and secure connections controlled by a lock secret or the
runtime `global_key`.

### 8.2 Verbs

A passage extends `/ma/node/0.0.1` (§3) and MUST answer:

| Verb | Effect |
| --- | --- |
| `:traverse <attestation>` | verify the source room's attestation and embedded intent, check the source endpoint and lock, select a destination, sign an approval, and route it |
| `:traverse <intent>` | house-enabled only: verify the traveller's direct intent, obtain a `user-ctx` from the passage's house, and route the approval |
| `:ends?` | reply with the passage's known endpoint rooms; read-only |
| `:endpoint <room> [remove]` | record a room that has registered this passage, or remove it when `remove` is present; the caller MUST equal `<room>` |
| `:traversal?` | subject-only: reply with the caller's recovery record and derived state, or `[:error, "none"]` / `[:error, "expired"]`; read-only |
| `:resume` | subject-only: re-send the stored step from the caller's recovery record; idempotent and never creates a new traversal |
| `:locked?` | reply `"true"` or `"false"` |
| `:lock [secret]` | lock (owner or a known endpoint room), optionally storing a secret |
| `:unlock <secret>` | unlock with the lock secret or the runtime's `global_key` |
| `:message <slot> <text>` | set a narration proposal by short slot (`leave`, `oleave`, `arrive`, `oarrive`, `nogo`, `onogo`) |
| `:fill <request>` | verify a signed fill-request from the owner or an initial endpoint, sign a fill-broadcast, send it once to every known endpoint, and end; no ack or retry |

A passage SHOULD also answer the read-only presentation queries `:look` and
`:about` (§4.3.4).

### 8.3 Passage ctx

A passage's published ctx is the common node ctx (§3.3) plus:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `endpoints` | list of text | MUST | full DID-URLs of the rooms that have registered this passage |
| `locked` | text `"true"` / `"false"` | MUST | whether the passage lock is engaged |

A passage is top-level and is never a child of either endpoint room. Its
`endpoints` list is its own registry; a room's `exits` map is the room's local
view and consent. The two are not interchangeable collections.

### 8.4 Command details

#### 8.4.1 `:traverse`

```text
Request    [":traverse", <attestation>]  or  [":traverse", <intent>]
Gate       attestation: signed by a registered source room; intent: signed by
           the traveller and the passage has an advertised house
Reply      :ok when accepted for routing; [:error, reason] on refusal
```

The statement shapes are in §13. The asynchronous approval, destination
`:enter`, commit verification, source `:leave`, traveller `:child` relay, and
narration algorithm are in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.2. A
passage MUST NOT block its message loop waiting for a commit.

#### 8.4.2 Endpoint management

```text
Request    :ends?
Reply      [:ok, [<room-did-url>, …]]

Request    [":endpoint", <room-did-url>]  |  [":endpoint", <room-did-url>, "remove"]
Gate       msg.from MUST equal <room-did-url>
Reply      :ok  or  [:error, reason]
```

An endpoint rooms registers itself; registration is a room-side authority
decision (§9.4.4).

#### 8.4.3 Lock and narration

```text
Request    :locked?
Reply      [:ok, "true"]  or  [:ok, "false"]

Request    [":lock"]  |  [":lock", <secret>]
Gate       owner or a known endpoint room
Reply      :ok  or  [:error, reason]

Request    [":unlock", <secret>]
Gate       caller presents the lock secret or the runtime global_key
Reply      :ok  or  [:error, reason]

Request    [":message", <slot>, <text>]
Reply      :ok  or  [:error, reason]
```

There is no owner unlock bypass; the owner or endpoint room presents the secret
like any caller. The narration slots and their use in traversal are specified
in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.5.

#### 8.4.4 Traversal recovery

```text
Request    :traversal?
Gate       subject-only (msg.from equals the record subject)
Reply      [:ok, <recovery-record-with-state>]
           [:error, "none"]  |  [:error, "expired"]

Request    :resume
Gate       subject-only
Reply      [:ok, <recovery-record>]  or  [:error, reason]
```

The recovery record shape is in §13.9; the `:resume` and `:traversal?` algorithms
are in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.8. The record is an in-memory
delivery aid, never authority, and is lost on restart.

#### 8.4.5 `:fill`

```text
Request    [":fill", <fill-broadcast>]   on an endpoint room
Request    [":fill", <fill-request>]     on the passage from a room
Gate       passage: owner or one of the initial endpoint rooms
Reply      :ok  or  [:error, reason]
```

Fill is one-shot and best-effort; there is no acknowledgement or retry. The
statement shapes are in §13.8 and the algorithm is in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.7.

### 8.5 Notes and invariants

- One passage is one object with one lock; a lock is global, never per player.
- The source room MUST register the passage in `exits`; a destination needs no
  registration and applies its own admission policy.
- A passage is never admitted, moved, or forgotten as a room child.
- `:fill` by a room owner who does not own the passage is a local removal only;
  the passage continues.

---

## 9. `/ma/room/0.0.1`

### 9.1 Purpose

A room is a place where people and objects gather. It is the authoritative owner
of its `children` map and its `exits` map, applies local admission policy,
stores presentation props, and speaks for the place. A room is not movable and
is never held; it is parented to the runtime root. A passage is never a room
child; a room references it through `exits` (§8).

**Use:** locations and zones, gathering places, access-controlled spaces,
construction sites, and the place anchor for entry, traversal, events, and
trigger narration.

### 9.2 Verbs

A room extends `/ma/node/0.0.1` (§3) and MUST answer its base node verbs, plus:

| Verb | Effect |
| --- | --- |
| `:enter [<ctx>]` / `:enter <nick>` | direct entry; commit presence (see §9.4.1) |
| `:enter <approval> [<redirect>]` | passage entry; commit presence and reply `[:ok, <commit>]` (see §9.4.1) |
| `:leave` | argument-free self-departure; idempotent |
| `:leave <intent>` | forward an attested traversal request to a registered passage |
| `:leave <approval>` | passage removal after a verified destination commit |
| `:leave <did>` | house-targeted removal; accepted only from the exact `ctx.house` DID-URL |
| `:forge <ctx>` | create a new entity; the forger MUST be present (see §9.4.6) |
| `:dig <direction> [to <name-or-did>] [back <direction>] [with <init-or-behaviour>]` | owner-only: create a passage and, when `to` names no room, a room |
| `:dig <passage-did-url> <name>` | owner-only: rebind this room's local exit name to an existing passage and notify it with `:endpoint <self>` |
| `:fill <direction>` | owner-only: remove this room's local exit and send a signed fill-request |
| `:fill <fill-broadcast>` | apply a passage-signed fill-broadcast by dropping every local name for that passage |
| `:exit <name> <passage-did-url>` | register an existing passage locally and notify it with `:endpoint <self>` |
| `:look` | reply `[:ok, <room-ctx>]`; read-only (see §9.4.7) |
| `:exits?` | reply with the room's exit entries |
| `:who?` | reply with the people present |
| `:occupants?` | reply with the occupants present |
| `:things?` | reply with the known things present |
| `:say <text>` | broadcast `[:event, :say, <child-ctx>, <text>]` |
| `:emote <text>` | broadcast `[:event, :emote, <child-ctx>, <text>]` |
| `:narrate <text> <approval> [<redirect>]` | passage narration for a traversal touching this room |
| `:narrate <text>` | ambient narration; owner, `#scheduler`, or the designated trigger child |
| `:narrate-to <did> <text>` | direct narration to one child; same gate as `:narrate <text>` |
| `:claim`, `:owner`, `:owner?` | room ownership (first-claim/transfer; no recovery secret) |

A room MAY also answer `:remove <did>`, `:thing <name> [did]`, `:dids?`,
`:did? <name>`, and `:help`. Building, admission, traversal, parentage, and
ownership algorithms are specified in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md);
the shapes of their messages and records are in this section.

### 9.3 Room ctx

`room-ctx` is the room's published snapshot. `:look` replies with it, and every
`:child` acknowledgement sent by a room carries it under `parent-ctx`.

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `protocol` | text | MUST | `/ma/room/0.0.1` |
| `kind` | text | MUST | `"room"` |
| `actor` | text | MUST | the room's full DID-URL |
| `parent` | text | MUST | the runtime root's full DID-URL |
| `rev` | integer | MUST | monotone room revision |
| `name` | text | MUST | room name |
| `nick` | text | MUST | room display name |
| `description` | text | MUST | room description |
| `children` | map | MUST | address → child ctx; visible children only |
| `exits` | map | MUST | local exit name → passage DID-URL |

- `children` is derived from the room's authoritative `children` map with hidden
  children (`visible: "false"`) removed. Hidden children remain children and
  receive broadcasts and direct RPCs.
- `exits` is the room's full `exits` map; it is not a child collection.
- `rev` starts at 0. It increases monotonically each time the room publishes a
  changed ctx; `:look` reads the current value and MUST NOT change it.
- `name`, `nick`, and `description` MUST be present. An unset room uses
  `Construct` as its name and nick and a non-empty default description.
- When the room ctx changes, the room pushes a fresh `:child <ctx>` (with
  `parent-ctx`) to every current child.

#### 9.3.1 Bare-DID presence ctx (`h00man`)

A bare DID has no entity node. Direct entry creates this child record in the
room's `children` map, keyed by the bare DID:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `actor`, `did` | text | MUST | the bare DID |
| `parent` | text | MUST | the room's full DID-URL |
| `kind` | text | MUST | `"h00man"` |
| `protocol` | text | MUST | `/ma/agent/0.0.1` |
| `name`, `nick`, `description` | text | MUST | presence identity; `name` and `nick` default to the DID |
| `rev` | integer | MUST | monotone presence revision |

The room replies to a bare-DID `:enter` with `[:ok, <h00man child-ctx>]`.

### 9.4 Command details

#### 9.4.1 `:enter`

Direct entry:

```text
Request    :enter  or  [":enter", <ctx-or-nick>]
Gate       room policy (public, existing child, valid self-sent ctx, or global_key)
Reply      [:ok, <h00man child-ctx>]   for a bare-DID entry
           :ok or [:ok, "entered"]     for a direct actor entry
Error      [:error, reason]
```

Passage entry:

```text
Request    [":enter", <approval>]  or  [":enter", <approval>, <redirect>]
Gate       passage sender, verified approval and proof, local admission policy
Reply      [:ok, <commit>]
           [:redirect, <redirect>]
Error      [:error, { traverseId, reason }]
```

The verification, admission, and commit algorithms are specified in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3.4 and §3.5.

#### 9.4.2 `:leave`

```text
Request    :leave
Gate       present caller
Reply      :ok  or  [:error, reason]

Request    [":leave", <intent>]
Gate       present traveller; the passage MUST be in the room's exits
Reply      [:ok, "accepted"]  or  [:error, reason]

Request    [":leave", <approval>]
Gate       registered passage with a verified approval/proof
Reply      :ok  or  [:error, reason]

Request    [":leave", <did>]
Gate       msg.from equals the exact ctx.house DID-URL
Reply      :ok  or  [:error, reason]
```

Each form is idempotent where applicable; the traversal and departure
algorithms are in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3.7 and §4.2.

#### 9.4.3 `:dig`

```text
Request    [":dig", <direction>]
           [":dig", <direction>, "to", <name-or-did>]
           [":dig", <direction>, "back", <direction>]
           [":dig", <direction>, "with", <init-or-behaviour>]
Gate       owner
Reply      [:ok, <result-text>]  or  [:error, reason]

Request    [":dig", <passage-did-url>, <name>]
Gate       owner
Reply      :ok  or  [:error, reason]
```

`to`, `back`, and `with` are hard separators. The second form rebinds a local
exit name to an existing passage and notifies it with `:endpoint <self>`. The
building algorithm is in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.7.

#### 9.4.4 `:exit`

```text
Request    [":exit", <name>, <passage-did-url>]
Gate       owner, or an authenticated far-side dig/mirror proof
Reply      :ok  or  [:error, reason]
```

A successful registration notifies the passage with `:endpoint <self>`. A bare
unauthenticated `:exit` MUST be refused; see
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.7.

#### 9.4.5 `:fill`

```text
Request    [":fill", <direction>]
Gate       owner
Reply      [:ok, <result-text>]  or  [:error, reason]

Request    [":fill", <fill-broadcast>]
Gate       passage signature and embedded matching fill-request
Reply      :ok  or  [:error, reason]
```

The local form removes the room's local exit and sends a signed `fill-request`
to the passage. The broadcast form removes every local name for that passage.
The building algorithm is in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.7;
statement shapes are in §13.8.

#### 9.4.6 `:forge`

```text
Request    [":forge", <forge-ctx>]
Gate       msg.from MUST be in this room's `children`
Reply      [:ok, <new-entity-did-url>]
Error      [:error, reason] when the caller is absent, the ctx is invalid, or
           the room's local admission limit is reached
```

| `forge-ctx` key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `kind` | text | MUST | full protocol ID to create, e.g. `/ma/thing/0.0.1` |
| `name` | text | MUST | name of the new entity; MUST NOT be a DID-URL |
| `behaviour` | text | MAY | behaviour CID override for the new entity |

`forge-ctx` MUST NOT contain an `owner` field or caller-supplied initialisation
code or text. The new entity is owned by `msg.from` and proposes its parent
from `msg.from`; its initial `here` is this room. Creation and ownership
algorithms are in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §7.

#### 9.4.7 `:look`

```text
Request    :look  or  [":look"]
Arguments  none
Gate       read-only; any caller
Reply      [:ok, <room-ctx>]
Error      [:error, reason] when an argument is supplied
```

`:look` returns the room ctx defined in §9.3. It does not change state and does
not increment `rev`.

Example reply (abbreviated):

```text
[:ok, {
  protocol: "/ma/room/0.0.1",
  kind: "room",
  actor: "did:ma:<runtime>#room-a",
  parent: "did:ma:<runtime>#root",
  rev: 7,
  name: "Garden",
  nick: "Garden",
  description: "A quiet garden.",
  children: {
    "did:ma:alice": {
      actor: "did:ma:alice",
      did: "did:ma:alice",
      parent: "did:ma:<runtime>#room-a",
      kind: "h00man",
      protocol: "/ma/agent/0.0.1",
      name: "Alice",
      nick: "Alice",
      description: "A direct DID presence.",
      rev: 2
    }
  },
  exits: { north: "did:ma:<runtime>#passage-..." }
}]
```

#### 9.4.8 Presentation queries

```text
Request    :exits?  |  :who?  |  :occupants?  |  :things?
Gate       read-only
Reply      [:ok, [<entry>, …]]
```

Entries are child ctx records from `children` (or projected presentation entries
when no stored ctx exists) and, for `:exits?`, exit entries derived from the
room's `exits` map:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `actor` | text | MUST | the child or passage DID-URL |
| `kind` | text | MUST | `thing`, `agent`, `container`, `trigger`, `passage`, or `h00man` |
| `protocol` | text | MUST | the relevant protocol ID |
| `name`, `nick`, `description` | text | MUST | presentation identity |

An exit entry has `actor` = passage DID-URL, `kind` = `"passage"`, `protocol` =
`/ma/passage/0.0.1`, and the room's local exit name as `name`, `nick`, and
`description`. These views derive from the authoritative `children`/`exits`
collections and are never stored as separate lists.

#### 9.4.9 Speech, emotes, and narration

```text
Request    [":say", <text>]  |  [":emote", <text>]
Gate       present caller
Reply      :ok  or  [:error, reason]
Events     [:event, :say, <child-ctx>, <text>]
           [:event, :emote, <child-ctx>, <text>]

Request    [":narrate", <text>, <approval>]  or
           [":narrate", <text>, <approval>, <redirect>]
Gate       passage presenting a valid approval/redirect for this room
Reply      :ok  or  [:error, reason]

Request    [":narrate", <text>]  |  [":narrate-to", <did>, <text>]
Gate       room owner, #scheduler, or the designated trigger child
Reply      :ok  or  [:error, reason]
```

Narration is broadcast as `[:event, :narrate, <text>]`; `:narrate-to` delivers
the text to one child. Passage narration excludes the traveller where
applicable. See [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.5.

### 9.5 Notes and invariants

- The room's `children` map is the single authoritative child collection;
  `who?`, `occupants?`, and `things?` are derived views.
- A passage is never a room child; `exits` is local consent to leave and never
  destination admission.
- A room MUST NOT publish hidden children in room ctx or automatic broadcasts.
- Room props are owner-only; an unowned room refuses `:prop`.
- A newly dug room is owned by its digger and starts with `public: false`.
- Room ownership has no separate recovery-secret flow; it is first-claim or
  transfer.

---

## 10. `/ma/trigger/0.0.1`

### 10.1 Purpose

A trigger is a room-child sensor that keeps per-identity counters and evaluates
declarative rules over them. It receives the room's event stream as any child
does, counts event names automatically, and asks its parent room to narrate or
act when a rule fires. The room owns its voice; the trigger is a sensor, never
a mouth. A trigger is a base kind and is hidden by default
(`visible: "false"`).

**Use:** game rules, event reactions, scoring, ambient narration, counters,
locks triggered by activity, and per-identity state machines that need no
separate client.

### 10.2 Verbs

A trigger extends `/ma/node/0.0.1` (§3) and the movable-object verbs (§4.2),
and MUST answer:

| Verb | Effect |
| --- | --- |
| `:count <did> <name> <delta>` | add `delta` to `counters[did][name]` |
| `:set <did> <name> <value>` | set an absolute counter value (owner) |
| `:reset <did> <name>` | delete or zero a counter |
| `:value? <did> <name>` | reply with the current counter integer |
| `:counters? [<did>]` | reply with the current counter map, optionally filtered |
| `:trigger <id> …` | add, replace, or remove a rule (owner) |
| `:triggers?` | reply with the rule list (owner) |

### 10.3 Ctx and state

A trigger's published ctx is the common node ctx in §3.3 with no additional
fields; `visible` defaults to `"false"`. Its authoritative state lives in props,
not in ctx fields and not in parallel child collections:

| Prop | Meaning |
| --- | --- |
| `counters` | `{ <did>: { <name>: <int> } }` — DID is the map key |
| `counter-last` | `{ <name>: { did, at } }` — last updater per counter |
| `triggers` | list of rule maps `{ id, on, did?, condition|random, method, text }` |
| `trigger-state` | `{ <trigger-id>: { <did>: { last-value, fired-at, next } } }` |

### 10.4 Command details

```text
Request    [":count", <did>, <name>, <delta>]
Gate       caller is <did> or the room owner; for the room's own DID, any present
           child or the owner
Reply      :ok  or  [:error, reason]

Request    [":set", <did>, <name>, <value>]
Gate       room owner
Reply      :ok  or  [:error, reason]

Request    [":reset", <did>, <name>]
Gate       caller is <did> or the room owner; for the room's own DID, any present
           child or the owner
Reply      :ok  or  [:error, reason]

Request    [":value?", <did>, <name>]
Gate       any child of the room
Reply      [:ok, <integer>]  or  [:error, reason]

Request    [":counters?"]  |  [":counters?", <did>]
Gate       any child of the room
Reply      [:ok, <counter-map>]  or  [:error, reason]
```

Rule verb:

```text
Request    [":trigger", <id>, <counter>, optional "did" <did>,
            optional "once" | "count" <N> | "every" <N> | "within" <S> | "random" <N>,
            <method>, <text…>]
Request    [":trigger", <id>]           remove the rule
Gate       owner
Reply      :ok  or  [:error, reason]

Request    :triggers?
Gate       owner
Reply      [:ok, [<rule-map>, …]]  or  [:error, reason]
```

A rule's `<method>` is sent to the parent room with the rendered text as its
argument (for example `:narrate` or `:narrate-to`). Automatic counters are keyed
by the room's event names verbatim (`:arrive`, `:leave`, `:say`, `:emote`,
`:dig`, `:fill`). The full rule semantics, template expressions, random rules,
and room-narration rules live in the lambda-ma
[`actors/trigger.md`](https://github.com/bahner/lambda-ma/blob/main/actors/trigger.md).

### 10.5 Notes and invariants

- One trigger actor per room is customary; the room owner designates the trusted
  trigger with the room prop `trigger` (a full DID-URL).
- Only the designated trigger child may narrate through the room's narration
  authority.
- A trigger remains a child of the room even while hidden; it receives room
  broadcasts and answers direct RPCs.

---

## 11. `/ma/faucet/0.0.1` (lambda-ma extension)

### 11.1 Purpose

A faucet is a lambda-ma extension of `/ma/thing/0.0.1`, not one of the six base
kinds. The faucet class entity reports protocol `/ma/faucet/0.0.1` and kind
`thing`, so rooms admit it as an ordinary movable thing. It is a routing host:
its entity `attributes.routing` declares a prefix such as `gold-`, and the
class `prefix` prop must match it.

Items are virtual members of the faucet host. They have no `EntityNode`,
mailbox, worker, or independent owner. An item is addressed as
`did:ma:<runtime>#<prefix><id>` and presents itself as a `/ma/thing/0.0.1`
child to its parent. The parent's `children` map remains the authoritative
placement; the faucet's protected `items` prop stores only host-side placement
records (`parent`, `pending-parent`, `here`, `parent-ctx`) and is not a parallel
child collection.

**Use:** coin and token dispensers, ammunition or consumable supplies,
renewable props, gacha-like item generators, and class-level objects whose
individual instances behave like ordinary things without paying for an entity
each.

### 11.2 Verbs

The faucet class extends `/ma/thing/0.0.1` (§5) and the movable-object verbs
(§4.2), and MUST answer:

| Verb | Effect |
| --- | --- |
| `:mint` | create one item, record `pending-parent = msg.from`, announce `:parent` as the item, and reply `[:ok, <item-did-url>]` |
| `:items?` | reply with a map from item DID-URL to its current thing ctx |
| `:prefix?` | reply with the configured prefix |

Inherited thing/node verbs (`:owner`, `:claim`, `:prop`, `:look`, `:hold`,
`:recycle`, …) address the faucet class entity itself.

Item-targeted verbs are dispatched by `msg.to` and answered as the item. Each
item supports the normal thing/node handshake and transfer verbs:

| Item verb | Result |
| --- | --- |
| `:parent` | query without args returns the item parent; with a ctx is refused because items have no children |
| `:child <ctx>` | refresh `parent-ctx`, commit a pending parent, sync `here` when the parent is a room, and notify the old parent |
| `:here <room>` | parent-only room location cascade |
| `:where?`, `:parent?`, `:look`, `:about`, `:name?`, `:nick?`, `:description?` | presentation and placement queries |
| `:hold` | same-room gate from the cached room `parent-ctx` children; proposes the caller as parent |
| `:set-parent <parent> [ctx-map]` | relocation request with optional ctx |
| `:put`, `:take` | item transfer verbs as for a thing |
| `:recycle` | faucet-owner only (directly or via a room relay); removes the record and sends an item departure ctx (`parent: ""`) to the old parent |
| `:roll-call-child`, `:phone-home`, `:report-parent` | standard handshake refresh and repair |

Item-targeted `:owner`, `:owner?`, `:claim`, `:prop`, `:behaviour`,
`:set-recovery-secret`, `:ctx`, and `:children?` reply with an error directing
the caller to the class.

### 11.3 Ctx and item records

The faucet class publishes the common node ctx (§3.3) with `kind: "thing"` and
`protocol: "/ma/faucet/0.0.1"`. Its class props include `prefix`, host
`name`/`nick`/`description`, and item presentation props `item-name`,
`item-nick`, and `item-description`, which fall back to the host presentation
when unset.

An item's published child ctx is thing-shaped:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `actor` | text | MUST | item full DID-URL (`did:ma:<runtime>#<prefix><id>`) |
| `kind` | text | MUST | `"thing"` |
| `protocol` | text | MUST | `/ma/thing/0.0.1` |
| `parent` | text | MUST | committed parent's DID or DID-URL |
| `name`, `nick`, `description` | text | MUST | item presentation from the class, falling back to host presentation |
| `visible` | text `"true"` / `"false"` | MUST | class visibility |
| `fixed` | boolean | MUST | `#f` for items |
| `here` | text | MAY | current room DID-URL, `""` outside a room |

The host `items` prop contains one placement record per item, keyed by item
DID-URL:

| Key | Type | Meaning |
| --- | --- | --- |
| `parent` | text | committed parent |
| `pending-parent` | text | in-flight parent change target, if any |
| `here` | text | current room DID-URL, `""` outside a room |
| `parent-ctx` | map | cached parent snapshot |

The `items` prop is protected from `:prop`; it is host state, not a child
collection.

### 11.4 Command details

```text
Request    :mint
Gate       faucet owner once claimed; unowned faucets accept any caller
Reply      [:ok, <item-did-url>]  or  [:error, reason]

Request    :items?
Gate       read-only
Reply      [:ok, { <item-did-url>: <item-thing-ctx>, … }]

Request    :prefix?
Gate       read-only
Reply      [:ok, <prefix>]  or  [:error, reason]
```

Without a configured prefix, `:mint` refuses. An item's `:recycle` removes it
and sends the old parent a departure ctx (`parent: ""`). On `:shutdown`, the host
announces a departure ctx for every committed item; on `:start`, it clears
interrupted move targets and re-announces each item to its committed parent.
The item's live placement algorithm is in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md)
§6.

### 11.5 Notes and invariants

- Faucet items are virtual members: no independent entity node, mailbox, or
  ownership. The parent's `children` map remains the sole authoritative
  placement.
- Items share the class item presentation, falling back to host presentation.
- Changing item presentation props re-announces every item ctx to its committed
  parent.
- Reference actor details and examples live in the lambda-ma
  [REFERENCE](https://github.com/bahner/lambda-ma/blob/main/REFERENCE.md).

---

## 12. Service actors

### 12.1 Root

Root is the runtime trust anchor and service directory, not a place. It is the
reserved `#root` actor defined in [ma-standard-actors-v1.md](ma-standard-actors-v1.md)
and [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3.6. A client with no room address
sends `:enter` to root; root answers `[:entrance, <room>]` or `[:deny, reason]`
and never admits anyone itself. In lambda-ma the entry room is root's optional
`start` prop, a full room DID-URL set by the ordinary inherited
`/ma/node/0.0.1` `:prop start <did-url>` verb with the ordinary node ownership
gate and no root-specific write-time validation; an invalid or absent value is
treated as unset. Root has no built-in default for `start`.

Root's verb surface is defined in [ma-standard-actors-v1.md](ma-standard-actors-v1.md) §2:
`:ctx?`, `:enter <entry-ctx>`, `:register`, `:orphan <actor> from <parent>`,
`:orphans?`, `:put-request <ctx>`, and `:take-request <ctx>`. Root adopts
orphaned movable actors and relays item transfers. Root is pull-only: it does
not push runtime-ctx or `start` prop updates. `:register` sends the current ctx
once, and actors fetch it with `:ctx?`.

The runtime ctx is the root-published map defined in
[ma-runtime-v1.md](ma-runtime-v1.md) §3.4. The lambda-ma profile adds:

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `entrance` | text | MUST | full room DID-URL of the default entry room, derived from root's `start` prop |
| `house` | text | MAY | full DID-URL of the optional house service |

A runtime without a house is fully conforming. A bare fragment is never a value
in the runtime ctx. `entrance` is required in the lambda-ma profile; root replies
`[:error, reason]` to `:ctx?` when `start` is absent or not a full DID-URL.

### 12.2 Scheduler

The scheduler is the built-in `#scheduler` runtime actor defined in
[ma-standard-actors-v1.md](ma-standard-actors-v1.md) and
[ma-lambda-ma-schedules-v1.md](ma-lambda-ma-schedules-v1.md). It dispatches
named timed messages back to the fragment that registered them. In lambda-ma it
drives agent `:wander`, timed roll-call end, and any actor's own scheduled
verbs. It has no ownership, room placement, or children.

### 12.3 House (optional)

House is an optional lambda-ma profile service actor, conventionally addressed
as `#house` and advertised by the `house` key in the runtime ctx. It keeps one
source-side placement registry keyed by subject DID, accepts room reports of
committed presence, and issues signed `user-ctx` statements carrying placement,
child ctx, and attributes for traversal. It never admits anyone and never
commits presence; the destination room's own policy decides every entry. A bare
DID and an actor DID-URL share its registry key space. House also accepts
optional informative traversal audit evidence.

**Use:** deployment-level game rules and attributes that an actor may not set
for itself, authoritative source-side placement for rule engines, and
audit/handoff coordination.

| Verb | Effect |
| --- | --- |
| `:did-ctx <ctx> [<commit>]` | room reports a committed presence change; house verifies `msg.from == ctx.parent` and an optional commit, then stores the placement |
| `:did-ctx? <subject>` | reply with the stored placement record, or `[:error, reason]` |
| `:traverse-ctx <attestation-or-intent>` | reply `[:ok, <user-ctx>]` or `[:error, reason]`; house signs a `user-ctx` from its stored placement |

```text
Request    [":did-ctx", <child-ctx>]  or  [":did-ctx", <child-ctx>, <commit>]
Gate       msg.from equals ctx.parent and is a recognised room
Effect     store the placement; when the parent changed, send old parent
           [:leave, <subject>]
Reply      :ok  or  [:error, reason]

Request    [":did-ctx?", <subject>]
Gate       read-only until world ACL restricts it
Reply      [:ok, <placement-record>]  or  [:error, reason]

Request    [":traverse-ctx", <attestation>]  or  [":traverse-ctx", <intent>]
Reply      [:ok, <user-ctx>]  or  [:error, reason]
```

The placement record is the child ctx shape in §3.3/§9.3.1, keyed by subject.
The `user-ctx` shape is in §13.4. A passage MUST NOT block its queue waiting for
`:traverse-ctx`; the lookup, verification, and failure-closed algorithms are in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §5.2.

House MAY also accept signed traversal approvals, destination commits, and
child evidence for an informative audit trail when a runtime defines such a
verb. The audit record shape is implementation-defined in this version; it MUST
NOT override a room's `children`, and house failure MUST NOT undo a room commit
or block a traversal.

### 12.4 Reserved fragment names

| Fragment | Actor |
| --- | --- |
| `root` | Runtime trust anchor and runtime-ctx publisher (§12.1) |
| `scheduler` | Dynamic schedule registration (§12.2) |
| `house` | Optional lambda-ma source-side placement and attributes service (§12.3) |
| `concourse` | Conventional entry room fragment often used as the `#root` `start` prop, not a service actor |

These names are reserved across conforming lambda-ma runtimes and MUST NOT be
used for user-defined entities. A bare fragment is prose shorthand; wire values
and stored references are full DID-URLs.

---

## 13. Shared traversal records

### 13.1 COSE statement rules

Every statement is a tagged `COSE_Sign1` byte string with a deterministic CBOR
map payload. The payload issuer is the signer's full DID-URL. A nested statement
inside another payload is ordinary `data` bytes; only the outer object is
verified at that step. A signature attributes a statement to its signer; it
never authenticates the transport hop or replaces `msg.from`. `expiresAt` is
absolute Unix seconds and is checked by every receiver that relies on it. A
statement MUST NOT be stored as a child ctx or merged into `children`.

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

### 13.2 Traversal intent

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

### 13.3 Attestation

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `location` | text | MUST | full DID-URL of the source room |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `child` | map | MUST | the source room's stored child ctx for the traveller |
| `house` | text | MAY | full DID-URL of the house requested for the traversal |
| `intent` | bytes | MUST | the original signed intent bytes |

### 13.4 `user-ctx`

| Key | Type | Required | Meaning |
| --- | --- | --- | --- |
| `subject` | text | MUST | the traveller's DID or DID-URL (intent `did`) |
| `location` | text | MUST | full room DID-URL from house's stored placement |
| `child` | map | MUST | the traveller's stored child ctx at that location |
| `attributes` | map | MUST | the user's full stored attribute map |
| `checkedAt` | integer | MUST | assertion time, Unix seconds |
| `expiresAt` | integer | MUST | absolute expiry, Unix seconds |
| `intent` | bytes | MUST | the original signed intent bytes |

### 13.5 Approval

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

### 13.6 Redirect and `house-redirect`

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

### 13.7 Commit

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

### 13.8 Passage fill statements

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

### 13.9 Traversal recovery record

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

### 13.10 Internal working records

The following are internal working state and are never wire records:

- a node's roll-call shadow map, which holds answers during a roll-call and
  temporarily reconstructs the authoritative `children` map at `end`;
- a child's cached `parent-ctx` snapshot and pending-parent target;
- an agent's single in-flight traversal intent and cached room ctx;
- the passage's endpoint bookkeeping and narration proposals.

They confer no authority and MUST NOT be published or used as alternate child
collections.

---

## 14. Events and reply payloads

### 14.1 Technical replies and messages

| Term | Meaning |
| --- | --- |
| `[:ok, <runtime-ctx>]` | root `:ctx?` reply |
| `[:ctx, <runtime-ctx>]` | root response to `:register`; never a later push |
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
| `[:ok, <text>]` | `:name?`, `:nick?`, `:description?`, `:kind?`, `:look`, `:about` replies |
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
| `[:put-event, <event-ctx>]` / `[:take-event, <event-ctx>]` | item transfer progress to requestor |

### 14.2 World events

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
broadcast. A hidden child's ctx is excluded from automatic `:arrive`, `:leave`,
and `:child-ctx` events. World events are client-facing narrative traffic; they
are not authority for presence or movement. Technical replies and commits carry
the authoritative state.

---

## 15. Conformance checklist

1. Every record is a flat text-keyed CBOR map; unknown keys are tolerated.
2. Every actor reference is a full DID or DID-URL; bare fragments never cross a
   wire boundary.
3. `children` is the single authoritative child collection; `exits` is a room's
   separate consent/presentation map; passages are never room children.
4. A bare DID is an authenticated identity with a presence record, not an entity
   node; bare-DID presence and actor presence share one `children` map and one
   presence protocol, keyed by each actor's address.
5. Parentage, placement, and ownership are separate; relocation or holding MUST
   NOT change ownership; `:claim` (or `:forge` at creation) is the explicit
   ownership transition.
6. `room-ctx` publishes only visible children; hidden children remain children
   and receive broadcasts.
7. Every `:child` acknowledgement carries the sender's own ctx under
   `parent-ctx` (room ctx for rooms, node/passage ctx otherwise) and clears the
   cache when absent.
8. Every traversal statement carries its issuer and expiry; an approval carries
   exactly one of `attestation` or `user`; a commit carries the approval it
   answers and the committed child ctx.
9. The unsigned message sender `msg.from` remains the sole transport
   authentication fact; signatures attribute statements and require explicit
   verification.
10. The passage recovery record is ephemeral, per-subject, delivery-only, and
    never an alternate source of presence truth.
11. A trigger needs the room owner's `trigger` designation before it may use the
    room's narration authority.
12. A faucet item is a virtual member of its host with no independent entity
    node, mailbox, or ownership; the parent's `children` map remains the sole
    authoritative placement.
