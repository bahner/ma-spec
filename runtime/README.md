# runtime — the ma-runtime actor framework

These documents specify **ma-runtime**: a full implementation of an actor
framework built on `did:ma`, geared towards multi-user text-based virtual
reality (think MUD). A runtime hosts *entities* — sandboxed Wasm plugin
actors addressed as `did:ma:<runtime>#<name>` — and provides them with
persistence, scheduling, placement, and identity services.

## How this relates to the other layers

`did:ma` itself ([../did-ma-spec-v1.1.md](../did-ma-spec-v1.1.md)) is a generic
DID and DIDComm model that can be used by many, for many things. ma-runtime
is *one* framework built on top of it. Everything in this directory is
**required for a conforming runtime**, but **irrelevant if you only want
DIDs and messaging** — and it presumes the whole
[core](../core/README.md) conventions layer, with considerable extensions
to the basic message vocabulary.

## Documents

| Document | Defines |
| --- | --- |
| [ma-runtime-v1.md](ma-runtime-v1.md) | The normative runtime spec: manifest (IPLD DAG-CBOR), entity/kind plugin model, services, fragment routing, config, reserved names. |
| [ma-runtime-guide-v1.md](ma-runtime-guide-v1.md) | Prose companion for operators and plugin developers. Start here. |
| [ma-crud-service-v1.md](ma-crud-service-v1.md) | `/ma/crud/0.0.1` — slash-path grammar (`/entities`, `/kinds`, `/config`, `/acl`) for managing a runtime remotely. |
| [ma-standard-actors-v1.md](ma-standard-actors-v1.md) | The built-in actors: `#root` (world and trust root), `#scheduler`. |
| [ma-lambda-ma-node-v1.md](ma-lambda-ma-node-v1.md) | The `/ma/node/0.0.1` base protocol: the four read-only verbs (`:name?`, `:nick?`, `:description?`, `:kind?`) every node MUST answer. |
| [ma-lambda-ma-kinds-v1.md](ma-lambda-ma-kinds-v1.md) | The six node kinds (`thing`, `container`, `agent`, `passage`, `room`, `trigger`) and the verbs each MUST answer. |
| [ma-lambda-ma-entities-v1.md](ma-lambda-ma-entities-v1.md) | Lambda-ma entity model: bare-DID presence, room, passage, container, thing, agent, trigger, faucet, and service actor roles and use cases. |
| [ma-lambda-ma-ctx-v1.md](ma-lambda-ma-ctx-v1.md) | Lambda-ma record and ctx field catalogue: child, room, passage, and faucet ctx shapes, signed traversal statements, house records, and event payloads. |
| [ma-lambda-ma-schedules-v1.md](ma-lambda-ma-schedules-v1.md) | Schedule registration: cron, interval, at, in, random. |
| [ma-lambda-ma-scheme-v1.md](ma-lambda-ma-scheme-v1.md) | ma-scheme — the minimal, sandboxed scripting dialect that runs *inside* entity plugins, letting non-developers define entity behaviour without writing/compiling Wasm. Not to be confused with zscheme (client-side, see [zscheme-v1.md](../zscheme/zscheme-v1.md)). |
| [ma-lambda-ma-v1.md](ma-lambda-ma-v1.md) | Optional lambda-ma world profile: entry, root-published runtime ctx, house registry, room presence, node parent authority, retries, inventory, and movement. Not required for base runtime conformance. |

## Intended audience

- **Runtime developers** implementing or extending a runtime. The
  reference implementation is written in Rust and builds on the
  [ma-core](https://crates.io/crates/ma-core) crate, which provides DID
  handling, the message envelope, transport, ACL, and config — so a new
  runtime does not have to start from the wire format.
- **Plugin developers** writing entity kinds (Wasm/Extism, e.g. via the
  Python actor libraries): read the guide, the standard actors, and the
  schedules spec.
- **Client developers** only need the [core](../core/README.md) layer plus
  the CRUD grammar in this directory if they manage runtimes.
