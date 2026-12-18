# ma-standard-actors-v1 — Standard Runtime Actor Interfaces

**Status:** Recommendation
**Version:** 1.4.8
**Date:** 13 December 2026

---

## Abstract

This document specifies the actor-to-actor messaging interfaces for two
actors: `#root`, which every 間 runtime MUST provide, and `#scheduler`, which
a runtime SHOULD provide. They are pervasive enough across conforming
runtimes that standardising their verb vocabulary and reply terms enables
portable plugins to be written once and deployed on any compliant runtime.

The fragment names `root` and `scheduler` are **reserved** across
all 間 runtimes. A runtime MUST NOT use these names for user-defined entities.

This specification defines only the **wire protocol** — what terms an actor
sends to each of these actors, and what terms it receives back. Implementation
language, backing store, and internal host-function names are
implementation-specific and outside the scope of this document.

Companion documents:

- [ma-messaging-format-v1.md](../core/ma-messaging-format-v1.md) — message-type
  definitions and term format
- [ma-runtime-v1.md](ma-runtime-v1.md) — runtime specification (§16 Reserved
  names registry)
- [ma-lambda-ma-schedules-v1.md](ma-lambda-ma-schedules-v1.md) — static schedule format

---

## Table of contents

1. [Notational conventions](#1-notational-conventions)
2. [`#root` — world and trust root](#2-root--world-and-trust-root)
3. [`#scheduler` — dynamic schedule registration](#3-scheduler--dynamic-schedule-registration)
4. [Reserved fragment names](#4-reserved-fragment-names)

---

## 1. Notational conventions

All content exchanged between actors is CBOR-encoded per
[ma-messaging-format-v1.md §2.4](../core/ma-messaging-format-v1.md).

- An **atom** is a CBOR text string beginning with `:` (e.g. `:ok`, `:ping`).
- A **tuple** is a CBOR array whose first element is an atom
  (e.g. `[":forge", ctx]`).
- Verb descriptions use the form `verb_atom` for atoms and
  `[verb_atom, arg1, arg2, …]` for tuples.
- `→` separates a request from its reply.
- Arguments in `<angle brackets>` are required; arguments in `[square
  brackets]` are optional.
- All reply terms are returned as ordinary `application/vnd.ma.message`
  messages with `contentType` `application/vnd.ma.term` and `reply_to` set to
  the originating message ID.

---

## 2. `#root` — world and trust root

### 2.1 Purpose

Root is the runtime's local trust anchor and, when its profile defines an entry
target, world entry point. Every runtime MUST provide it under the reserved
fragment `root`. It is an ordinary entity
loaded from the manifest; it is not a lifecycle manager. Actor creation is
`:forge` on a room (see [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) §7) or the
runtime's `ma_create_entity` host primitive, and actor removal is `:recycle`
or CRUD.

Root does not impersonate an identity, enter rooms, move an identity, or
forward identity commands.

### 2.2 Verbs

| Verb | Effect |
|------|--------|
| `:ctx?` | reply `[:ok, <runtime-ctx>]` as defined in [ma-runtime-v1.md](ma-runtime-v1.md) §3.4, including profile keys such as `entrance` and `house` in lambda-ma |
| `:enter <entry-ctx>` | never commit presence: reply `[:entrance, <entrance>]` using the entry target defined by the runtime's profile (in lambda-ma, root's `start` prop), or `[:deny, reason]` when root refuses the entry (no access, or no valid entry target configured); the entry ctx is discovery data, not a traversal chain |
| `:register` | argument-free: send the current runtime ctx once to the caller's local full actor DID-URL in `msg.from` as `:ctx <ctx>`; root does not retain the caller or push later updates |
| `:orphan <actor> from <parent>` | owner request for a live actor, or named-parent request for an unavailable actor, to repair parentage |
| `:orphans?` | reply with the ctxs of root's live orphaned children |
| `:put-request <ctx>` | validate and relay one item-to-container transfer |
| `:take-request <ctx>` | validate and relay one item-out-of-container transfer |

Root MUST NOT answer `:enter` with `[:ok, …]`. Root MUST reply `[:deny, reason]`
when no valid entry target is configured (in lambda-ma, when root's `start`
prop is absent or not a full DID-URL). `:ctx?` MUST reply `[:error, reason]`
when the runtime's `root` reference or an applicable profile-required reference
is not configured as a full DID-URL.

A runtime MAY additionally route a specifically addressed `#root :publish`
request to its identity publisher. That is a transport-level runtime hook, not
part of root's world verb set, and does not make root an entity-lifecycle
manager. [ma-runtime-v1.md](ma-runtime-v1.md) §7.5 defines the publication.

### 2.3 ACL

Any local actor MAY send `:register` and `:ctx?` to root. Remote peers SHOULD be
kept out by the runtime's ordinary ACL policy. Root grants no authority merely
by answering `:register`. Root is pull-only: it MUST NOT push or propagate a
later runtime-ctx change to registered actors. When the runtime ctx changes,
root MUST increase `rev`; an actor fetches the current ctx with `:ctx?` or by
sending `:register` again.

---

## 3. `#scheduler` — dynamic schedule registration

### 3.1 Purpose

Wasm modules have no access to timers or system clocks — a sandboxed entity
plugin cannot wake itself up. All timed dispatch must originate from native
OS code outside the Wasm sandbox. `#scheduler` is the standardised native
actor that holds a real clock and delivers messages to entities at requested
times.

From an entity's point of view, a scheduled dispatch is an ordinary incoming
message with `msg.from` set to `did:ma:<runtime>#scheduler`. The entity has
no internal clock and no way to distinguish a scheduled call from any other.

A runtime SHOULD provide `#scheduler`. It is a **native (non-Wasm) system
actor** and cannot be replaced by a plugin. It accepts schedule-registration
messages addressed to the full DID-URL `did:ma:<runtime>#scheduler` from
entities on the same runtime, registers caller-owned jobs with the OS
scheduler, and delivers the verb as a synthetic message when the time arrives.

`#scheduler` lets any entity on the same runtime register timed verb
dispatches for **itself only** — recurring (`:cron`, `:interval`), one-shot
(`:at`, `:in`), or random re-trigger (`:random`). Schedules do not survive a
runtime restart, so registration MUST happen on **every** load, not just the
first — see the per-load lifecycle signal in
[ma-runtime-v1.md §13.2](ma-runtime-v1.md#132-plugin-abi)
(e.g. the `:start` signal for a kind hosting ma-scheme,
[ma-lambda-ma-scheme-v1.md §3.4](ma-lambda-ma-scheme-v1.md#34-the-start-signal--script-definable-every-load)).

### 3.2 Verbs

All schedule verbs share a common 4-element prefix. Extra positional
arguments (position 5+) are appended to the dispatched verb as inline args.

```
[<name>, <type>, <spec>, <verb_or_tuple>, extra_args…]  →  :ok
```

| Position | Type | Description |
|----------|------|-------------|
| 0 | text | Caller-defined schedule name |
| 1 | atom | Schedule type: `:cron`, `:interval`, `:at`, `:in`, or `:random` |
| 2 | text or integer | Type-specific spec (see §3.3) |
| 3 | atom or array | Verb atom (`:tick`) or tuple (`[":grow", "plants+=1"]`) to dispatch |
| 4+ | any | Extra positional args appended to the dispatched verb |

`#scheduler` MUST key schedules by `(msg.from, name)`. Re-registering the same
`name` from the same `msg.from` MUST overwrite the previous schedule
definition.

This overwrite is strict latest-wins: callbacks associated with superseded
definitions MUST NOT dispatch and MUST NOT self-reschedule.

`#scheduler` MUST ignore or reject any attempt to specify a third-party target.
Dispatch target is always `msg.from` (the registering caller).

On parse error: `[":error", <reason>]`

#### 3.2.1 `:cron`

Fires on a recurring cron schedule indefinitely.

```
[<name>, ":cron", <spec>, <verb>]  →  :ok
```

`spec` is a 6-field cron string (`"sec min hour day month weekday"`) or an
English schedule string. See [ma-lambda-ma-schedules-v1.md §4](ma-lambda-ma-schedules-v1.md).

#### 3.2.2 `:interval`

Fires every N seconds indefinitely.

```
[<name>, ":interval", <duration>, <verb>]  →  :ok
```

`duration` is a compact duration string (e.g. `"30m"`, `"1h"`). See
[ma-lambda-ma-schedules-v1.md §3](ma-lambda-ma-schedules-v1.md).

#### 3.2.3 `:at`

Fires once at a specific Unix timestamp (seconds).

```
[<name>, ":at", <timestamp_secs>, <verb>]  →  :ok
```

`timestamp_secs` is a CBOR integer. If the timestamp is in the past the verb
fires immediately.

#### 3.2.4 `:in`

Fires once after a relative duration.

```
[<name>, ":in", <duration>, <verb>]  →  :ok
```

`duration` is a compact duration string (e.g. `"30s"`, `"1h30m"`). The job is
removed after it fires.

#### 3.2.5 `:random`

Fires after a uniform random delay between 1 and `max_secs` seconds, then
self-reschedules.

```
[<name>, ":random", <max_secs>, <verb>]  →  :ok
```

`max_secs` is a CBOR integer ≥ 1.

#### 3.2.6 Introspection

`#scheduler` SHOULD accept two introspection verbs, each as a bare atom or a
singleton array:

| Verb | Reply |
|------|-------|
| `:help` | Implementation-defined text summary of the wire format and types |
| `:list` | `[":ok", [<schedule-map>, …]]` |

Each schedule map has the text keys `name`, `owner`, `type`, `spec`, and
`call`, mirroring the registration fields above. Results MUST be sorted by
`owner`, then `name`; an empty registry replies `[":ok", []]`. Only live
in-memory jobs appear, and a registration still in flight SHOULD NOT be listed.

`:list` exposes every schedule registered on the runtime, so implementations
SHOULD grant it only to the runtime owners (`/grp/owners`) in the
`#scheduler` ACL, for example through a `+owners` principal.

### 3.3 Dispatch

When a schedule fires, the runtime sends a synthetic message to the owner
entity (`msg.from` that registered the schedule) containing the registered
verb as CBOR content. The dispatch bypasses
all ACL checks — the runtime is the trusted caller.

### 3.4 ACL

`#scheduler` SHOULD restrict registration to entities on the same runtime
(local origin). Remote peers SHOULD NOT be able to register schedules unless
the operator explicitly opens access.

---

## 4. Reserved fragment names

The following fragment names are reserved across all 間 runtime
implementations. They MUST NOT be used for user-defined entities.

| Fragment | Actor |
|----------|-------|
| `root` | Runtime trust anchor and runtime-ctx publisher (§2) |
| `scheduler` | Dynamic schedule registration (§3) |

These names are also listed in the normative reserved-names registry at
[ma-runtime-v1.md §15](ma-runtime-v1.md).
