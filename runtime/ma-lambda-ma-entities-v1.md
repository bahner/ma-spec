# ma-lambda-ma-entities-v1 — Lambda-ma entity model

**Status:** Recommendation
**Version:** 0.1.0
**Date:** 18 December 2026

## Abstract

This document describes the entity and actor types of the lambda-ma world
profile: what each type is, how it relates to the rest of the world, and what
it is useful for. It is the role-and-model companion to three other documents:

- [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) defines the record and ctx field
  shapes these entities publish or consume.
- [ma-lambda-ma-kinds-v1.md](ma-lambda-ma-kinds-v1.md) defines the minimum verb surface of each node
  kind.
- [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) defines the behavioural profile:
  entry, traversal, house, parentage, ownership, authority, and events.

This document does not define a new kind system and does not replace the
protocol verb tables. Where a type is a lambda-ma extension rather than one of
the six base kinds, that is stated explicitly.

## 1. Scope and reading guide

The model is normative for the distinctions on which interoperability depends:
a room is authoritative for its own `children`; a passage is not a room child;
a bare DID is presence, not an identity entity; a trigger is a room child
designated by the room owner; and a faucet's items are virtual members, not
independent entities.

The exact fields of every record named here live in
[ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md). The exact required verbs for the
six base kinds live in [ma-lambda-ma-kinds-v1.md](ma-lambda-ma-kinds-v1.md), and the base node
questions in [ma-lambda-ma-node-v1.md](ma-lambda-ma-node-v1.md). Behavioural rules for movement,
admission, parentage, and house handoffs live in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md).

Normative terms MUST, SHOULD, and MAY follow the conventions of
[ma-runtime-v1.md](ma-runtime-v1.md).

## 2. Common entity model

Every actor has a full DID-URL. A bare DID has no entity node; it is an
authenticated identity that appears as a presence record in a room's
`children` map. Actor references that cross a client, runtime, or actor boundary
are full DIDs or DID-URLs. Bare fragments are prose shorthand only.

The node tree is `/ma/node/0.0.1` ([ma-lambda-ma-node-v1.md](ma-lambda-ma-node-v1.md)). A node has
one authoritative child collection, `children`, keyed by the child's address.
Kind-specific views are derived from `children`; they are never stored as
parallel child collections. A passage is a top-level connection, never a child
of either endpoint room. A room references a passage through its own `exits`
map, which is presentation and source-side consent to leave.

Three concepts are deliberately separate:

- **Parentage** — which actor's `children` map holds the node, or which room
  holds a bare-DID presence record. Parent changes use the ordinary
  `:parent`/`:child` handshake.
- **Placement** — the room a movable actor is currently in, published as
  `here` and cascaded by the parent room's `:here` message. A held object is
  parented to its holder and is not in a room's `children` directly; its
  placement follows its holder's room.
- **Ownership** — optional per-actor state that gates authority, such as who
  may set props, lock a container or passage, or change a room's policy.
  Parentage and ownership are independent: relocating a node or taking it does
  not change its owner, and `:claim` is the explicit ownership transition.
  `:forge` is the creation exception that initialises the new actor's owner and
  parent from `msg.from`.

A room may hide a child from published state with `visible: "false"`. The child
remains in the authoritative `children` map, receives broadcasts, and answers
direct RPCs, but it is excluded from published room ctx and automatic
broadcasts. The trigger kind defaults to hidden.

### 2.1 Summary of types

| Type | Kind / protocol | Node tree role | Can hold children | Movable | Ownable |
| --- | --- | --- | --- | --- | --- |
| Bare DID (`h00man`) | presence record, no entity node | room presence only | no | no | no |
| Room | `/ma/room/0.0.1` | place; authoritative `children` and `exits` | yes | no | yes, room claim |
| Passage | `/ma/passage/0.0.1` | top-level connection, not a room child | no | no | yes |
| Container | `/ma/container/0.0.1` | movable node with contents | yes | yes | yes |
| Thing | `/ma/thing/0.0.1` | plain movable node | yes | yes | yes |
| Agent | `/ma/agent/0.0.1` | movable node that can move itself | yes | yes | yes |
| Trigger | `/ma/trigger/0.0.1` | room-child sensor, hidden by default | yes | yes | yes |
| Faucet class | `/ma/faucet/0.0.1` (extends thing) | movable class host with virtual items | yes (items are virtual) | yes | yes |
| Faucet item | item of the host, presented as `/ma/thing/0.0.1` | parent's child record, no entity node | no | yes | no |
| Root | runtime standard actor | runtime trust anchor and service directory | yes (orphans, relays) | no | no |
| Scheduler | runtime standard actor | timed dispatch | no | no | no |
| House | optional profile service actor | source-side placement and attributes | no (registry) | no | no |

The "can hold children" column describes the protocol capability, not a
requirement to use it. Not every actor is expected to be a parent.

## 3. Entity types

### 3.1 Bare DID and `h00man` presence

A bare DID is an authenticated identity, not an entity. Lambda-ma defines no
identity actor behind it. When a bare DID enters a room directly, the room
synthesises a `h00man` presence record in its own `children` map, keyed by the
bare DID. The record carries the fields defined in
[ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) §3.2, including `actor`, `did`,
`parent`, `kind: "h00man"`, `protocol: "/ma/agent/0.0.1"`, presentation, and a
monotone `rev`.

A bare DID can enter directly or through a passage, speak and emote through
its room, hold and drop movable actors (the target parent of `:hold` is the
caller's bare DID), and be tracked by a house. It cannot own an entity, hold
children in its own entity node (there is none), or be addressed by a full
DID-URL fragment. Its presence exists only as long as a room holds the child
record.

**Use:** human clients such as Operator, simple test clients, and any actor
whose identity is a DID without a hosted node entity.

### 3.2 Room

A room is a place. It is the authoritative owner of its `children` map (which
includes bare-DID presence records, movable actors, containers, triggers, and
other room children) and of its own `exits` map. It applies local admission
policy for direct and passage entry, stores presentation props, speaks for the
place through `:say`, `:emote`, and `:narrate`, and exposes the published room
ctx through `:look` and every `:child` acknowledgement.

A room has separate ownership rules from a movable node: its props are
owner-only even before the room is claimed, so an unowned room must be claimed
before it can be named or extended. A newly dug room is born owned by its
digger and starts private (`public: false`, "under construction") unless its
init overrides that prop. The conventional entry room fragment is `#concourse`;
the default empty-room display name remains `Construct` in the lambda-ma
implementation.

A room is not a general-purpose container and never stores a passage as a
child. It references a passage in `exits` under a cosmetic local name. A room
MUST NOT publish a hidden child (`visible: "false"`) in its room ctx or
automatic broadcasts.

**Use:** locations and zones, gathering places, access-controlled spaces,
construction sites, and the place anchor for entry, exit traversal, events, and
trigger narration.

### 3.3 Passage

A passage is a top-level movement connection between room endpoints. It is
never a child of either endpoint room. Each room holds the passage only through
its public `exits` map under its own local name; the name is cosmetic and the
two ends may use different words for the same passage.

One passage is one object and therefore has one lock. A room registers a passage
in `exits` as its consent to be left; a destination applies its own admission
policy and needs no registration. The passage routes a traversal, verifies the
proof, selects a destination, signs the approval, and relays the destination's
commit. It does not itself commit or remove presence. The full traversal flow is
in [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3 and §4; the record shapes are in
[ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) §4.

A passage's known endpoints are its initial pair plus rooms that have notified
it with `:endpoint`. A passage may have more than two endpoints. It supports
local narration slots (`leave`, `oleave`, `arrive`, `oarrive`, `nogo`, `onogo`),
locks, traversal recovery, and the `:dig`/`:fill`/rename building verbs. A
passage is owned; its owner controls destruction through `:fill`, while the
owner or an endpoint room may lock it.

**Use:** doors, gates, portals, secret passages, one-way or two-way routes,
cross-runtime links, and secure connections controlled by a lock secret or the
runtime `global_key`.

### 3.4 Container

A container is a movable node that holds other actors in its own `children`
map. Its contents view is derived from `children`; it is not a separate
collection. A container may be locked, unlocked, opened, and closed, and its
lock state is owner-controlled. It can be carried by a room child or by another
parent, and held by a bare DID. Its own ctx is the node ctx defined in
[ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) §3.3, with no extra control fields.

**Use:** chests, bags, inventories, carried kits, crates, and nested
containers. Container `:contents?` answers with child ctxs; the container's
own ownership and lock govern access to those contents.

### 3.5 Thing

A thing is the plain movable object. It carries presentation props and node ctx
fields, participates in the normal `:parent`/`:child` handshake, can be held,
put, taken, dropped, relocated with `:set-parent`, and owned, claimed, or
transferred through a recovery secret. `fixed: true` blocks relocation;
`visible: false` hides it from published room state. A thing has no special
contents protocol; it is still a node and may technically hold children, but
ordinary things are leaf objects.

**Use:** loose objects, furniture, props, labels, tools, and any world object
that is moved, examined, owned, or carried.

### 3.6 Agent

An agent is a movable node that can move itself. Like a thing, it is parented to
a room or holder and presents a node ctx. Unlike a thing, it owns its own
traveller side: it mints a `traverseId`, signs a traversal intent, sends
`:leave` to its room, and accepts a resulting `:child <ctx> <commit>` only when
the commit chain names its live intent. It keeps one traversal in flight in
memory and may answer `:exits?` from the room ctx cached in its last `:child`
acknowledgement. A scheduled `:wander` is authorised because the scheduler only
dispatches back to the fragment that registered the schedule.

An agent may have children. It is always its own traveller; there is no
separate avatar identity node in this profile.

**Use:** NPCs, pets, wandering monsters, delivery actors, ducks, and automated
actors that respond to schedules or room events and move through passages.

### 3.7 Trigger

A trigger is a room-child sensor that keeps per-identity counters and evaluates
declarative rules over them. It is a lambda-ma kind
(`/ma/trigger/0.0.1`) and a movable node, but is deliberately hidden by default
(`visible: "false"`). It receives the room's event stream as any child does and
counts event names automatically (`:arrive`, `:leave`, `:say`, `:emote`,
`:dig`, `:fill`). Its authoritative state lives in props (`counters`,
`counter-last`, `triggers`, `trigger-state`), not in separate child lists.

The room owner designates the trigger with the room prop `trigger` (a full
DID-URL); only that designated child may use the room's narration authority.
The room owns its voice; the trigger is a sensor and never a mouth. A rule
condition can fire once, on a count, on every multiple, when a different DID
updates within a time window, or at a random update point. The trigger sends
the rendered action to its parent room (for example `:narrate` or
`:narrate-to`).

**Use:** game rules, event reactions, scoring, ambient narration, counters,
locks triggered by activity, and per-identity state machines that need no
separate client. The detailed trigger protocol lives in the lambda-ma
[`actors/trigger.md`](https://github.com/bahner/lambda-ma/blob/main/actors/trigger.md)
and the minimum kind verbs in [ma-lambda-ma-kinds-v1.md](ma-lambda-ma-kinds-v1.md) §8.

### 3.8 Faucet and virtual items

A faucet is a lambda-ma extension of `/ma/thing/0.0.1` (not one of the six
base kinds in [ma-lambda-ma-kinds-v1.md](ma-lambda-ma-kinds-v1.md)). The faucet class entity reports
protocol `/ma/faucet/0.0.1` and kind `thing`, so rooms admit it as an ordinary
movable thing. It is a routing host: its entity `attributes.routing` declares a
prefix such as `gold-`, and the class `prefix` prop must match it.

Items are **virtual members** of the faucet host. They have no `EntityNode`,
mailbox, worker, or independent owner. An item is addressed as
`did:ma:<runtime>#<prefix><id>` and presents itself as a `/ma/thing/0.0.1`
child to its parent. The parent's `children` map remains the authoritative
placement; the faucet's protected `items` prop stores only host-side placement
records (`parent`, `pending-parent`, `here`, `parent-ctx`) and is not a parallel
child collection. Items share the class's item presentation props
(`item-name`, `item-nick`, `item-description`, falling back to the host
`name`/`nick`/`description`), and an item's own `visible`/`fixed: #f` come from
the class. Item-targeted ownership, prop, claim, recovery-secret, behaviour,
ctx, and children verbs are refused; they direct the caller to the class.

Class verbs include `:mint` (create one item and propose it to the caller),
`:items?` (current item thing ctx map), and `:prefix?`. Items answer the normal
thing handshake and transfer verbs, dispatched by `msg.to`; `:recycle` is the
faucet-owner removal path. On shutdown the host announces a departure ctx
(`parent: ""`) for every committed item. The item ctx and placement record are
defined in [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) §3.7. Reference actor
details live in
[lambda-ma REFERENCE](https://github.com/bahner/lambda-ma/blob/main/REFERENCE.md).

**Use:** coin and token dispensers, ammunition or consumable supplies,
renewable props, gacha-like item generators, and class-level objects whose
individual instances should behave like ordinary things without paying for an
entity each.

## 4. Service actors

### 4.1 Root

Root is the runtime trust anchor and service directory, not a place. It is the
reserved `#root` actor defined in
[ma-standard-actors-v1.md](ma-standard-actors-v1.md). A client with no room
address sends `:enter` to root; root always answers `[:entrance, <room>]` or
`[:deny, reason]` and never admits anyone itself. Root answers `:ctx?` with the
runtime ctx, accepts local actor `:register` subscriptions, adopts orphaned
movable actors, and may relay item transfer requests. It does not forward
identity commands.

**Use:** room discovery for new clients, runtime service directory, orphan
adoption, and the root parent/relay for nodes that need a runtime-level anchor.
Wire details: [ma-standard-actors-v1.md](ma-standard-actors-v1.md) and
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3.6.

### 4.2 Scheduler

The scheduler is the built-in `#scheduler` runtime actor defined in
[ma-standard-actors-v1.md](ma-standard-actors-v1.md) and
[ma-lambda-ma-schedules-v1.md](ma-lambda-ma-schedules-v1.md). It dispatches named timed messages
back to the fragment that registered them. In lambda-ma it drives agent
`:wander`, timed roll-call end, and any actor's own scheduled verbs. It is not
a world entity and has no ownership, room placement, or children.

### 4.3 House (optional)

House is an optional lambda-ma profile service actor, conventionally addressed
as `#house` and advertised by the `house` key in the runtime ctx. It keeps one
source-side placement registry keyed by subject DID, accepts room reports of
committed presence, and issues signed `user-ctx` statements carrying placement,
child ctx, and attributes for traversal. It never admits anyone and never
commits presence; the destination room's own policy decides every entry. A
bare DID and an actor DID-URL share its registry key space. House also accepts
optional informative traversal audit evidence.

**Use:** deployment-level game rules and attributes that an actor may not set
for itself, authoritative source-side placement for rule engines, and
audit/handoff coordination. Wire details: [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md)
§2.1 and §5; records: [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) §5.

## 5. Relationships and composition

### 5.1 What owns which collection

| Owner | Collection | Contents | Notes |
| --- | --- | --- | --- |
| Room | `children` | every room child, including bare-DID presence | authoritative; visible/hidden filtering applies to publication only |
| Room | `exits` | local name → passage DID-URL | not children; room's consent to leave and its published exit list |
| Container | `children` | contained actors | its contents view is derived from this one map |
| Any node | `children` | child actor records | one authoritative collection per node |
| Faucet host | `items` prop | item placement records | host-side registry, not a parallel child collection |
| House | placement registry | subject → reported child ctx | source-side view; rooms remain authoritative |
| Passage | recovery map | subject → traversal recovery record | in-memory delivery aid, not authority |

### 5.2 Ownership matrix

| Entity | Claimable | Owner controls | Recovery secret | Notes |
| --- | --- | --- | --- | --- |
| Room | yes, first-claim/transfer | room props, naming, `dig`/`fill`/exit registration, policy | no separate room recovery-secret flow | unowned room refuses `:prop`; dug room born owned by digger |
| Passage | yes | `:fill` destruction, passage config | follows node ownership conventions | owner or endpoint room may lock; one lock per passage |
| Container | yes | props, lock/open/close | yes | holding and relocation do not change owner |
| Thing | yes | props, visibility/fixed, relocation policy | yes | plain movable object |
| Agent | yes | props, visibility/fixed | yes | remains its own traveller |
| Trigger | yes | props/state and rule configuration | yes | room owner must also designate it via room `trigger` prop to narrate |
| Faucet class | yes | class props, `:mint`, item presentation | yes (class) | items are not separately ownable |
| Bare DID | no entity | n/a | n/a | presence record only |
| Root / Scheduler / House | no world ownership | runtime/service configuration | n/a | service actors, not world-owned objects |

`claim` is the explicit ownership-changing verb for an existing movable node. A
recovery secret is set by the owner and consumed by an authenticated `:claim`.
Parentage changes (`:set-parent`, `:hold`, container transfer) MUST NOT change
ownership. See [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §6 for the normative
rules.

### 5.3 Passage versus room versus container

- A **room** is a place: its children are present there, and its `exits` map
  references connections it consents to use.
- A **container** is a movable holder: its children are contents and it travels
  with its parent.
- A **passage** is an edge between rooms: it is top-level, is not a child of
  either endpoint, and owns neither endpoint's contents. Its local name in each
  room is cosmetic.

A passage is never admitted, moved, or forgotten as a room child. A room's
`children` view and a passage's `endpoints` view must not be modelled as the
same collection.

## 6. Entity to record map

The record names below are defined in
[ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md). Behavioural rules are in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md).

| Entity | Authoritative state | Published or derived records | Signed or ephemeral records |
| --- | --- | --- | --- |
| Bare DID | room `children` entry | `h00man` child-ctx, room-ctx `children` entry | intent (as traveller) |
| Room | `children`, `exits`, props, policy | room-ctx, `parent-ctx`, presentation entries, `:exits?` view | attestation; destination commit; redirect; fill-request |
| Passage | endpoints, lock state, narration slots | passage ctx (`endpoints`, `locked`), `parent-ctx` | intent/attestation/user-ctx/approval/redirect/commit, fill-request/broadcast |
| Container | `children`, lock/access state, props | node ctx, `parent-ctx`, contents view | n/a |
| Thing | props, placement, owner | node ctx, `parent-ctx` | n/a |
| Agent | props, placement, owner, live traversal | node ctx, `parent-ctx`, cached room-ctx | intent/approval/commit, traversal completion `:child` |
| Trigger | counter/rule props, designation | node ctx (hidden default) | none directly; consumes room events, sends narration |
| Faucet class | props, item registry | faucet class node ctx, `items` registry | item departure ctx (`parent: ""`) |
| Faucet item | host `items` placement record | item thing ctx in parent's `children` | handshake `:parent`/`:child` as item |
| House | placement registry | `:did-ctx?` placement record | signed `user-ctx`, optional audit evidence |
| Root | runtime config, subscribers, orphans | runtime ctx, orphan ctx list | `[:entrance, room]`, `[:deny, reason]` |
| Scheduler | schedule registrations | none | dispatches scheduled messages to registrants |

## 7. Use-case patterns

- **Social place:** a room with bare-DID presences and agents, speaking and
  emoting. The room's authoritative `children` updates broadcast to every child;
  the room ctx gives clients the visible occupant map and exits.
- **Buildable world:** rooms owned by builders, passages created with `:dig`,
  containers and things for props and inventory, and `fill` to remove a passage
  or endpoint safely.
- **Movement with rules:** a house holding source-side placement and attributes;
  a passage with `ctx.house` uses signed `user-ctx` proofs; a destination room
  enforces its own public/private/redirect policy. A destination may redirect
  once to a reception room or jail.
- **Inventory and transport:** a bare DID or agent holds a container; the
  container holds things; `:put`/`:take` and `:set-parent` run the ordinary
  handshake; ownership stays with the item's owner, not its holder.
- **Autonomous actors:** agents registered with `#scheduler` wander through
  exits, keeping one live traversal and checking commits against their own
  signed intent.
- **Reactive world:** a hidden trigger child counts room events per DID and
  asks its parent room to narrate or act when a rule fires. The room owner
  designates the trigger; no client needs to poll.
- **Supplies without entity sprawl:** a faucet class holds a prefix and item
  presentation; `:mint` creates virtual item children that behave like things
  in rooms and containers without each item being its own entity.

## 8. Conformance notes

An implementation conforming to this model MUST preserve the following
distinctions:

1. A room's `children` map is the single authoritative child collection; views
   such as `who`, `agents`, `things`, and `occupants` are derived from it.
2. A passage is top-level and is never a room child; a room references it only
   through `exits`.
3. A bare DID is an authenticated identity with a presence record, not an
   entity node; bare-DID presence and agent presence share one `children`
   map and one presence protocol, keyed by each actor's address.
4. Parentage, placement, and ownership are separate; relocation or holding MUST
   NOT change ownership, and `:claim` (or `:forge` at creation) is the explicit
   ownership transition.
5. A hidden child (`visible: "false"`) remains an authoritative child but is
   never published in room ctx or automatic broadcasts.
6. A trigger is a room child and needs the room owner's `trigger` designation
   before it may use the room's narration authority.
7. A faucet item is a virtual member of its host with no independent entity
   node, mailbox, or ownership; the parent's `children` map remains the sole
   authoritative placement.
