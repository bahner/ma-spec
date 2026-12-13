# ma-kinds-v1 — the node kinds

**Status:** Recommendation
**Version:** 1.15.1
**Date:** 13 December 2026

---

## Abstract

A 間 world is built from six node kinds, each extending the base
`/ma/node/0.0.1` protocol ([ma-node-v1.md](ma-node-v1.md)):

| Kind | What it is |
| --- | --- |
| `/ma/thing/0.0.1` | a movable object |
| `/ma/container/0.0.1` | a movable object that holds other objects |
| `/ma/agent/0.0.1` | a movable object that can move itself |
| `/ma/passage/0.0.1` | a passage from one room to another |
| `/ma/room/0.0.1` | a place where people and objects gather |
| `/ma/trigger/0.0.1` | a sensor that counts and reacts |

This document specifies the verbs each kind MUST answer, above the base node
surface. A MUST verb is the minimum a foreign actor needs in order to interact
with that kind, without knowing its implementation. A kind MAY answer many
more; these are the only ones required.

---

## Table of contents

1. [Notational conventions](#1-notational-conventions)
2. [Movable objects](#2-movable-objects)
3. [`/ma/thing/0.0.1`](#3-mathing0001)
4. [`/ma/container/0.0.1`](#4-macontainer0001)
5. [`/ma/agent/0.0.1`](#5-maagent0001)
6. [`/ma/passage/0.0.1`](#6-mapassage001)
7. [`/ma/room/0.0.1`](#7-maroom0001)
8. [`/ma/trigger/0.0.1`](#8-matrigger0001)

---

## 1. Notational conventions

Verbs and replies follow [ma-node-v1.md](ma-node-v1.md) and
[ma-messaging-format-v1.md §2.4](../core/ma-messaging-format-v1.md). A verb
listed here MUST reply `:ok` or `[:ok, <value>]` on success and
`[:error, <reason>]` on failure, unless stated otherwise. Where a verb
carries meaning that is already fully specified elsewhere, that document is
named instead of repeating it.

---

## 2. Movable objects

`thing`, `container`, and `agent` are movable objects. In addition to the base
node surface, they MUST answer:

| Verb | Effect |
| --- | --- |
| `:where?` | reply with the current parent DID-URL, or `"(none)"` |
| `:set-parent <target>` | propose relocation to `<target>` |
| `:hold` | be held by the caller (relocate to the caller) |
| `:recycle` | end the object |

Ownership (`:owner`, `:owner?`, `:claim`, `:set-recovery-secret`) and the full
`:parent`/`:child` handshake are specified in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) and are not repeated here.

---

## 3. `/ma/thing/0.0.1`

A thing is the plain movable object. It has no additional required verbs
beyond the base node surface and the movable-object verbs in §2.

---

## 4. `/ma/container/0.0.1`

A container is a movable object that holds other objects. In addition to §2,
it MUST answer:

| Verb | Effect |
| --- | --- |
| `:contents?` | reply with the list of contained child ctx's, or `[:error, reason]` while locked |
| `:locked?` | reply `"true"` or `"false"` |
| `:lock [secret]` | lock (owner), optionally storing a `secret` for `:unlock` |
| `:unlock [secret]` | unlock (owner, or holder of the secret) |

A container MAY also answer `:open` and `:close` for an unlocked, owner-gated
access state; `:contents?` and the `:children?` query refuse while it is
locked or closed.

---

## 5. `/ma/agent/0.0.1`

An agent is a movable object that can move itself. In addition to §2, it MUST
answer:

| Verb | Effect |
| --- | --- |
| `:move <direction>` | move through the named exit of its current room |
| `:wander [direction]` | move through the named exit, or pick one from the cached room ctx |
| `:exits?` | reply with the exits from the room ctx cached in its last `:child` ack |

`:move <direction>` and `:wander [direction]` are the movement entry points for
an agent — a rubber duck or another movable actor driven by a client or a
scheduler. Both resolve the direction against the exits in the cached room
ctx, build a COSE-signed traversal intent, and send `:leave <intent>` to the
agent's current room. With no direction, `:wander` picks an available exit
from that cached ctx. An agent is always its own traveller: it mints the
`traverseId` and signs the intent with its own identity. It keeps one intent in
flight, in memory, and accepts the passage's relayed `:child` only when it
carries a verified destination commit whose embedded approval names the passage
and whose destination equals the ctx `parent`. It MAY use the attested form
([ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3.2), or, when the passage has
house, send the intent directly to the passage as `:traverse <intent>`; the
passage then obtains the placement from its own house. If the `:child` is lost, it MAY accept the destination's direct
delivery copy, or re-send the same intent to its current room while it is still
there. The passage selects the same destination deterministically for the same
intent, and the destination is idempotent for the same `(intent issuer,
traverseId)`; the repeat returns a freshly signed commit carrying the same ctx
and sets `repeat: true`. A retry never creates a second traversal or a second
child. The passage keeps one bounded recovery record per traveller; the
traveller MAY query it with `:traversal?` and re-send the stored step with
`:resume` ([ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §3, §4.2, and §4.8).

---

## 6. `/ma/passage/0.0.1`

A passage is one top-level node whose known endpoints are the initial
endpoint pair plus the rooms that have notified it with `:endpoint`.
It cannot observe a room's `exits`, so a silent registration is unknown to it.
Every source room MUST register the passage; a destination MAY do so as local
policy. The initial pair is only the first two; a passage MAY
have more. Its candidate destinations are its known endpoints and/or a
configured list of room DID-URLs; it MAY select the destination by local policy,
including a random or surprise rule. The candidate list MAY include rooms the
passage owner does not own; the destination applies its own admission policy.
It has no parent, and each room references it in its own `exits` map under a
cosmetic local name. One passage is one object, so it has one lock. It MUST
answer:

| Verb | Effect |
| --- | --- |
| `:traverse <attestation>` | no-house deployment: verify the source room's attestation and the traveller's signed intent, check the source endpoint and lock, select a destination by local policy (its known endpoints are candidates), sign an attested approval naming that destination, send `:enter <approval>` to it, wait for its `[:ok, <commit>]` or `[:redirect, <redirect>]`; on a redirect verify it and send `:enter <approval> <redirect>` to the redirect's destination; verify the final commit and its own embedded approval, then send `:leave <approval>` to the source room and `[:child, <ctx>, <commit>]` to the traveller, and optionally narrate; on error or timeout send no source removal. House-enabled deployment: verify the attestation for provenance, ask `attestation.house` (falling back to its own house) for the user ctx, use its location, and complete the house-vouched form |
| `:traverse <intent>` | house-enabled only: verify the traveller's direct intent, obtain a signed user ctx from its own configured house, check the location is one of its known endpoints and its lock, select a destination by local policy, sign an approval embedding the user ctx, and complete the common flow; the source house is the placement and user-attribute authority and the source room applies the user-ctx removal |
| `:ends?` | reply with the passage's known endpoint rooms; read-only |
| `:endpoint <room> [remove]` | record a room that has registered this passage, or remove it when `remove` is present; the caller MUST equal `<room>` |
| `:traversal?` | subject-only: reply with the caller's recovery record and derived state, or `[:error, "none"]` / `[:error, "expired"]`; read-only |
| `:resume` | subject-only: re-send the stored step from the caller's recovery record; idempotent and never creates a new traversal |
| `:locked?` | reply `"true"` or `"false"` |
| `:lock [secret]` | lock (owner or a known endpoint room), optionally storing a secret |
| `:unlock <secret>` | unlock with the lock secret or the runtime's `global_key` |
| `:message <slot> <text>` | set a narration proposal by short slot (`leave`, `oleave`, `arrive`, `oarrive`, `nogo`, `onogo`) |
| `:fill <request>` | owner or one of the initial endpoints only: verify the signed fill-request, sign a fill-broadcast, send it once to every known endpoint, and end; no ack or retry |

The passage never commits or removes presence. It sends the destination
`:enter`, waits for the destination's signed `[:ok, <commit>]`, verifies the
commit and its own embedded approval, and only then sends the source room
`:leave`, the traveller `[:child, <ctx>, <commit>]`, and optional narration.
The commit is returned to the passage and is not forwarded to the source room.
On refusal or timeout the passage sends no source removal and reports the
error. See [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §4.2.

---

## 7. `/ma/room/0.0.1`

A room is where people and objects gather. It MUST answer:

| Verb | Effect |
| --- | --- |
| `:enter [<ctx>|<nick>]` | direct self-entry: commit presence and reply with the committed child ctx for a bare DID; an actor ctx MAY be acknowledged with `:ok` or `[:ok, "entered"]`. A map carrying `key` equal to the runtime's `global_key` is admitted even when the room is private |
| `:enter <approval> [<redirect>]` | passage entry: verify that `msg.from` is a passage DID-URL, that the approval carries exactly one proof (a user ctx or a source attestation), and that the proof and embedded intent are valid; when a redirect is present verify it as in §3.9 and require it to name this room. Apply this room's local admission policy (an open room accepts; a room MAY require the passage in `exits`, a key, or another admission rule). Commit presence and reply `[:ok, <commit>]`, where the commit embeds the approval, the redirect when present, the committed ctx, and `repeat: true` for an idempotent repeat; the destination MAY also send the commit directly to the traveller as a delivery copy; or reply `[:redirect, <redirect>]` instead of committing. The passage relays the result to the traveller |
| `:leave` | argument-free self-departure |
| `:leave <intent>` | traversal request: verify the signed intent and presence, and forward an attestation to the passage |
| `:leave <approval>` | passage removal from a registered passage after the passage verified the destination's commit: verify the approval's source attestation (and the attested source `rev` when present), or its user ctx, and apply the user-ctx removal without comparing the local `rev`; remove the named traveller |
| `:leave <did>` | house-targeted departure, accepted only from the exact `ctx.house` DID-URL |
| `:forge <ctx>` | create a new entity owned and parented by `msg.from`, with initial `here` this room; requires `msg.from` in `children` |
| `:dig <direction> [to <name>] [back <direction>] [with <init-or-behaviour>]` | owner-only: create a passage, and a room when no `to` room is named |
| `:dig <passage-did-url> <name>` | owner-only: rebind this room's local exit name to an existing passage and notify it with `:endpoint <self>` |
| `:fill <direction>` | owner-only: remove this room's local exit and send a signed fill-request; the passage accepts it only from its owner or one of the initial endpoints, broadcasts a one-shot fill to every known endpoint, and ends |
| `:exit <name> <passage-did-url>` | register an existing passage locally, then MUST notify it with `:endpoint <self>`; registration is an authority decision and MUST be authenticated per §4.7 |
| `:look` | reply with the room presentation ctx |
| `:exits?` | reply with the room's exits |
| `:who?` | reply with the people present |
| `:occupants?` | reply with the occupants present |
| `:things?` | reply with the known things |
| `:say <text>` | broadcast an in-world speech event |
| `:emote <text>` | broadcast an in-world action event |

Building (`:fill`, `:dig` and its broadcast), ownership (`:claim`, `:owner`), and
the item-transfer pre-check (`:drop`) are specified in
[ma-lambda-ma-v1.md](ma-lambda-ma-v1.md). A room MAY also answer
`:narrate <text> [<approval> [<redirect>]]` (room voice: owner, `#scheduler`, the designated
`trigger` child, or a passage presenting a valid approval or redirect for a
traversal touching this room) and `:narrate-to <did> <text>` (the same voices,
one child), `:remove <did>`,
`:thing <name> [did]`, `:dids?`, `:did? <name>`, and `:help`.

---

## 8. `/ma/trigger/0.0.1`

A trigger is a sensor that keeps per-identity counters and reacts to them with
rules. It MUST answer:

| Verb | Effect |
| --- | --- |
| `:count <did> <name> <delta>` | add `delta` to `counters[did][name]` |
| `:set <did> <name> <value>` | set an absolute counter value (owner) |
| `:reset <did> <name>` | delete / zero a counter |
| `:value? <did> <name>` | reply with the current counter integer |
| `:counters? <did>` | reply with the current counters for that DID |
| `:trigger <id> …` | add, replace, or remove a rule (owner) |
| `:triggers?` | reply with the rule list (owner) |

The complete trigger behaviour is documented in the lambda-ma
`actors/trigger.md`.
