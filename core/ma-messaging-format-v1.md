# Messaging Format: did:ma

**Version:** 1.1.0
**Status:** Draft

## Abstract

This document specifies the wire message format for the `did:ma` method.
Messages are signed CBOR structures carrying typed, optionally encrypted
payloads between DID-identified actors.

## 1. Message Structure

### 1.1 Fields

| Field | Key | Type | Req | Description |
|---|---|---|---|---|
| Identifier | `id` | string | Yes | Unique message ID (nanoid: `[A-Za-z0-9_-]`). |
| Protocol | `protocol` | string | Yes | Always `"/ma/0.1.0"`. |
| Type | `type` | string | Yes | Message category. See §2. |
| Sender | `from` | string | Yes | DID or DID-URL of the sender. |
| Recipient | `to` | string | No | DID-URL of the recipient. MAY be omitted for broadcasts. |
| Created at | `createdAt` | integer | Yes | Unix epoch seconds (UTC). |
| Expiry | `exp` | integer | No | Expiry as Unix epoch seconds. `0` = never expires. Default `now + 3600`. |
| Content type | `contentType` | string | Yes | MIME type of the decoded payload (e.g. `text/plain`). |
| Reply to | `replyTo` | string | No | `id` of the message being replied to. Absence means this is not a reply. |
| Content | `content` | bytes | Yes | Multicodec-prefixed payload. First bytes are a varint codec identifier; `0x00` (identity) means the payload follows verbatim. |
| Signature | `signature` | bytes | Yes | Raw 3309-byte ML-DSA-65 signature over the unsigned headers. |

Receivers MUST reject messages with an unrecognised `protocol` value.

When `to` is present it MUST be a valid `did:ma` DID-URL as defined by the
`did:ma` method specification. Both a bare DID (`did:ma:<id>`) and a DID URL
with a fragment (`did:ma:<id>#<fragment>`) are valid recipient addresses. Bare
fragments (`#room`, `room`) are not DID URLs and MUST be rejected. A runtime MAY
internally recognise that a recipient DID-URL uses its own base DID and dispatch
it locally without opening an outbound transport connection; that optimisation
is a routing decision inside the runtime and MUST NOT change actor-visible
`from` or `to` fields.

`contentType` describes the semantic type of the **decoded** payload.
It MUST NOT be replaced by a codec label.

### 1.2 Headers

`Headers` is the signed subset of a message. It contains all message fields
except `content`, which is replaced by its BLAKE3 hash.

| Field | Key | Type | Description |
|---|---|---|---|
| Identifier | `id` | string | As in message. |
| Protocol | `protocol` | string | As in message. |
| Type | `type` | string | As in message. |
| Sender | `from` | string | As in message. |
| Recipient | `to` | string | As in message. |
| Created at | `createdAt` | integer | As in message. |
| Expiry | `exp` | integer | As in message. |
| Content type | `contentType` | string | As in message. |
| Reply to | `replyTo` | string | As in message. |
| Content hash | `contentHash` | bytes (32) | BLAKE3 hash of `content`. |
| Signature | `signature` | bytes | Raw 3309-byte ML-DSA-65 signature; empty in unsigned headers. |

### 1.3 Correlation

Every message carries a unique `id`. A reply MUST set `replyTo` to the
originating message `id`. No additional correlation identifier is defined.

## 2. Message Types

The `type` field determines routing and delivery semantics.

### 2.1 Base Types

| Type | Encryption | Description |
|---|---|---|
| `application/vnd.ma.message` | Required | Generic point-to-point envelope. Delivered via `/ma/inbox/0.0.1`. |
| `application/vnd.ma.broadcast` | Forbidden | Signed broadcast without a specific recipient. Delivered via `/ma/inbox/0.0.1`. |

Rules:

1. `application/vnd.ma.message` MUST be transmitted as an encrypted envelope (§4). Receivers MUST reject unencrypted instances.
1. `application/vnd.ma.broadcast` MUST NOT be encrypted. Receivers MUST reject encrypted instances. The `to` field SHOULD be empty.
1. Senders MUST use the most specific applicable type. `application/vnd.ma.message` is the fallback of last resort.

### 2.2 Extension Types

Extension services define additional `application/vnd.ma.*` types in separate
documents. All protocol-owned message types use the `application/vnd.ma.*`
media type tree.

| Type | Service | Specification |
|---|---|---|
| `application/vnd.ma.chat` | `/ma/inbox/0.0.1` | [ma-chat-messages-v1.md](ma-chat-messages-v1.md) |
| `application/vnd.ma.emote` | `/ma/inbox/0.0.1` | [ma-emote-messages-v1.md](ma-emote-messages-v1.md) |
| `application/vnd.ma.identity.publish.request` | `/ma/ipfs/0.0.1` | [ma-ipfs-service-v1.md](ma-ipfs-service-v1.md) |
| `application/vnd.ma.ipfs.request` | `/ma/ipfs/0.0.1` | [ma-ipfs-service-v1.md](ma-ipfs-service-v1.md) |
| `application/vnd.ma.crud.request` | `/ma/crud/0.0.1` | [ma-crud-service-v1.md](../runtime/ma-crud-service-v1.md) |
| `application/vnd.ma.crud.reply` | `/ma/crud/0.0.1` | [ma-crud-service-v1.md](../runtime/ma-crud-service-v1.md) |

Profile-specific types MAY be defined outside this specification.
Their semantics are non-normative for the base format.

### 2.3 Standard Content-Type Values

`contentType` is distinct from the `type` routing field. The following values
are defined across 間 protocols:

| `contentType` | Used by | Decoded payload |
|---|---|---|
| `application/cbor` | Any | Arbitrary CBOR value. |
| `text/plain` | Inbox, chat, emote | UTF-8 text. |
| `application/vnd.ma.term` | Inbox, CRUD | CBOR term — either a bare atom (e.g. `:ok`, `:pong`) or a tuple (CBOR array whose first element is a dispatchable atom, e.g. `[:ok, data]`, `[:error, reason]`). See §2.4 and the CRUD service spec for the defined atoms. |
| `application/vnd.ipld.dag-cbor` | Documents, entity nodes | IPLD DAG-CBOR. |

`contentType` carries semantic meaning; it MUST NOT be substituted with a
codec label. Receivers MUST use `contentType` to interpret the decoded payload.

### 2.4 Term Format (`application/vnd.ma.term`)

A term is either an **atom** or a **tuple**:

- **Atom** — a CBOR text string beginning with `:` followed by one or more
  printable UTF-8 code points, excluding whitespace (U+0009, U+000A, U+000D,
  U+0020) and control characters (U+0000–U+001F, U+007F, U+0080–U+009F).
  Examples: `:ping`, `:ok`.
- **Tuple** — a CBOR array (major type 4) whose first element is an atom and
  whose remaining elements are positional arguments of any CBOR value.
  Example: `[":emote", "wiggles its tail."]`.

Reply conventions for actor messages delivered via `/ma/inbox/0.0.1`:

| Term | Meaning |
| --- | --- |
| `:ok` | Success, no return value |
| `[":ok", <value>]` | Success with return value |
| `[":error", <reason>]` | Failure; `<reason>` SHOULD be an atom or text string |
| `:pong` | Liveness reply to `:ping` |

## 3. Signing

Messages are signed with the sender's ML-DSA-65 assertion method key
(see [did:ma DID Document Format](../did-ma-spec-v1.1.md) §3–4).

### 3.1 Signing

1. Copy all message fields into a `Headers` structure.
1. Set `contentHash` to the BLAKE3 hash of `content`.
1. Set `signature` to an empty byte array.
1. Serialize `Headers` to CBOR (RFC 8949).
1. Sign the serialised unsigned header bytes with the sender's ML-DSA-65 private key.
1. Set `signature` on both `Headers` and `Message` to the raw 3309-byte signature.

### 3.2 Verification

1. Resolve the sender's DID document from `from`.
1. Extract the assertion method public key.
1. Copy the message headers and clear `signature`.
1. Serialize the unsigned headers to CBOR.
1. Verify the raw 3309-byte ML-DSA-65 signature against those serialised header
   bytes and the public key.
1. Verify that `contentHash` equals the BLAKE3 hash of `content`.
1. Verify that `createdAt` is within the acceptable clock window (see §5).

## 4. Encryption

Message types that require encryption MUST be enclosed in an `Envelope`
before transmission. The envelope provides end-to-end confidentiality for
both headers and content.

### 4.1 Envelope Fields

| Field | Key | Type | Description |
|---|---|---|---|
| ML-KEM ciphertext | `mlKemCiphertext` | bytes (1088) | ML-KEM-768 encapsulated key (ciphertext). |
| Encrypted content | `encryptedContent` | bytes | 24-byte nonce followed by XChaCha20-Poly1305 ciphertext of `content`. |
| Encrypted headers | `encryptedHeaders` | bytes | 24-byte nonce followed by XChaCha20-Poly1305 ciphertext of the serialised `Headers`. |

### 4.2 Encryption

1. Perform ML-KEM-768 encapsulation with the recipient's `keyAgreement` public key → `(mlKemCiphertext, sharedSecret)`, where the shared secret is 32 bytes.
1. Derive two 32-byte symmetric keys via BLAKE3 key derivation:
   - Content key: context `"/ma/0.1.0"`
   - Headers key: context `"ma"`
1. For each of `content` and serialised `Headers`: generate a random 24-byte nonce, encrypt with XChaCha20-Poly1305, store as `nonce || ciphertext`.
1. Serialize the envelope to CBOR.

Context labels are version-bound. Changing them in a future protocol version
will break decryption of messages encrypted under prior labels. This is
intentional.

### 4.2.1 Local routing exception

A runtime MAY deliver a message directly through an internal entity queue
without enclosing it in an `Envelope` when the target's base DID exactly equals
the runtime's own base DID. The base DID comparison removes any fragment and
MUST compare the complete remaining DID; textual prefix matching is forbidden.

This exception applies only when no part of the delivery crosses a registered
transport boundary. It MAY also be used for a fragment-addressed entity that
has its own key material. A delivery that crosses a transport boundary MUST
follow the message type's encryption requirement, including when both endpoints
run on the same host or advertise the same transport endpoint.

After a remote message has been decrypted and verified at ingress, a runtime
MAY route the resulting `Message` through its internal queues without
re-encrypting it. The authenticated `from` value MUST remain unchanged.

### 4.3 Decryption

1. Deserialise the envelope from CBOR.
1. Perform ML-KEM-768 decapsulation of `mlKemCiphertext` with the recipient's decapsulation key → shared secret.
1. Derive the same two symmetric keys using the same context labels.
1. Split each ciphertext into nonce (first 24 bytes) and ciphertext.
1. Decrypt headers and content with XChaCha20-Poly1305.
1. Verify the decrypted message as in §3.2.

## 5. Replay Protection

Receivers SHOULD maintain a sliding-window replay guard.

| Parameter | Default | Description |
|---|---|---|
| Retention window | 120 s | How long message IDs are remembered. |
| Clock skew | 30 s | Maximum permitted sender/receiver clock difference. |
| Default exp | `now + 3 600 s` | Applied when `exp` is absent. |

Algorithm:

1. Reject if `createdAt > now + skew`.
1. If `exp != 0`, reject if `now > exp + skew`.
1. Reject if `id` was seen within the retention window.
1. Otherwise accept and record `id`.

## 6. Wire Format

All messages and envelopes are CBOR-encoded (RFC 8949) for transport.

## References

- [did:ma DID Document Format](../did-ma-spec-v1.1.md)
- [Inbox Service v1](ma-inbox-service-v1.md)
- [IPFS Service v1](ma-ipfs-service-v1.md)
- [CRUD Service v1](../runtime/ma-crud-service-v1.md)
- [ACL Model v1](ma-acl-v1.md)
- [RFC 8949 — CBOR](https://www.rfc-editor.org/rfc/rfc8949)
- [FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [RFC 8439 — ChaCha20-Poly1305](https://www.rfc-editor.org/rfc/rfc8439)
- [BLAKE3](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf)
- [Multicodec table](https://github.com/multiformats/multicodec/blob/master/table.csv)
- [nanoid](https://github.com/ai/nanoid)
