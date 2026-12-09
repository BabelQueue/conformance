# BabelQueue Conformance Suite

The **single, language-neutral set of cases every BabelQueue SDK must satisfy.**
It is the executable form of the wire contract — if two SDKs both pass this suite,
a message one produces is consumable by the other.

> Canonical source. Each SDK **vendors** a copy under `tests/conformance/` (kept in
> sync from here). Published at <https://babelqueue.com> in human form.

## Contents

| Path | What |
| :--- | :--- |
| `schema/message-envelope.schema.json` | The canonical envelope JSON Schema (draft-07). Validates **producer** output (`job` required). |
| `fixtures/*.json` | Canonical envelopes — one per case (pure envelopes, schema-validatable). |
| `manifest.json` | The case list: each case's fixture file, whether it's `valid`, and the `expect` values a consumer must derive. Drives a generic runner in any language. Since 1.5.0 it also carries a top-level `conformance_version`, the `sections` scope map and the `exceptions` list. |
| `schema/results.schema.json` | JSON Schema (draft 2020-12) of the **results file** an SDK's conformance run emits ([ADR-0032](https://babelqueue.com)). See [Results format](#results-format-adr-0032). |
| `schema/results.example.json` | A valid example results file (checked against the schema in CI). |
| `fetch.sh` | Downloads a released suite, verifies its checksum, and either unpacks it or checks a vendored copy against it. See [Release asset and `fetch.sh`](#release-asset-and-fetchsh). |
| `CONFORMANCE_VERSION` | The suite's SemVer (K-14). Vendored next to `manifest.json` so every SDK records which revision it runs; the canonical repo is tagged `v<version>`. `-pre` = not yet tagged. |

## What an SDK must do (per `manifest.json` case)

Decode each fixture with the SDK's core, then:

- **`valid: true`** — the envelope is acceptable:
  - `accepts(envelope)` is **true**;
  - the resolved URN equals `expect.urn` (accepting `urn` as an inbound alias for `job`);
  - `data` equals `expect.data`; `attempts` equals `expect.attempts`;
  - `meta.lang` / `meta.schema_version` equal `expect.lang` / `expect.schema_version`;
  - if `expect.dead_letter` is present, the message carries a matching `dead_letter` block.
- **`valid: false`** — the SDK must **reject** it: `accepts(envelope)` is **false**
  (e.g. unknown `meta.schema_version`, or no `job`/`urn`).

Per-message fields (`meta.id`, `trace_id`, `meta.created_at`) are intrinsically
unique and are asserted for **presence/shape**, not value.

**Exact key spelling, last wins.** Envelope keys (`job`, `urn`, `trace_id`, `data`, `meta` and
its members, `attempts`, `dead_letter`) are matched **case-sensitively**: `JOB`, `Data` or
`meta.Queue` is an *unknown key* — never the canonical field — and is preserved and re-emitted
like any other unknown key (`invalid-wrong-case-job`, `wrong-case-keys-roundtrip`). A key that
appears twice follows **last wins** and is never merged (`duplicate-keys-last-wins`: the second
`job` and the second `data` object replace the first).

> Note: `urn-alias.json` uses `urn` instead of `job`. That is a **consumer
> tolerance**, not valid *producer* output — so it intentionally would NOT pass
> the producer JSON Schema (which requires `job`), but a consumer's `accepts()`
> must still accept it.

## Broker-binding conformance (`manifest.json` → `sqs`, `asb`, `pulsar`, `kafka`, `artemis`)

The `cases` above lock the **envelope** (broker-agnostic). The `sqs` block locks the
**Amazon SQS binding** ([broker-bindings.md §3](https://babelqueue.com)) — the native
projection and reconciliation each SQS transport adds on top of the identical body.
Every SDK that ships an SQS transport must satisfy it:

- **`sqs.attribute_projection`** — encode `attribute_projection.envelope_file`, run the
  transport's produce-side projection, and assert the resulting native
  `MessageAttributes` equal `attribute_projection.message_attributes` **exactly** (same
  keys, `DataType` `String` for ids/strings and `Number` for counters, same `StringValue`).
- **`sqs.attempts_reconciliation`** — for each case, the consume-side reconciliation MUST
  yield `expected_attempts` = `max(body_attempts, ApproximateReceiveCount − 1)`: a first
  delivery reads `0`, an absent/garbage count is ignored, and a runtime-incremented count
  is never lowered. A **drop-in driver** that instead surfaces the broker's native count
  (e.g. Laravel's `SqsJob::attempts()` = `ApproximateReceiveCount`) is **exempt** and
  documents that divergence.

Per-message attribute values reuse `fixtures/order-created.json`, so the expected
projection is deterministic. SDKs without an SQS transport ignore this block.

The `asb` block locks the **Azure Service Bus binding**
([broker-bindings.md §4](https://babelqueue.com)) the same way. Every SDK that ships an
ASB transport must satisfy it:

- **`asb.property_projection`** — encode `property_projection.envelope_file`, run the
  transport's produce-side projection, and assert the native message fields equal
  `property_projection.message` (`subject` = the URN, `correlation_id` = `trace_id`,
  `message_id` = `meta.id`, `content_type` = `application/json`) and the
  `ApplicationProperties` equal `property_projection.application_properties` **exactly** —
  as native AMQP-typed values (`bq-schema-version` and `bq-created-at` stay **numbers**,
  `bq-source-lang` a **string**; not the `DataType`-wrapped strings SQS uses).
- **`asb.attempts_reconciliation`** — for each case, the consume-side reconciliation MUST
  yield `expected_attempts` = `max(body_attempts, delivery_count − 1)`: a first delivery
  (`DeliveryCount` 1) reads `0`, `DeliveryCount ≤ 1` leaves the body's own count untouched,
  and a runtime-incremented count is never lowered. The rule is **identical** for the
  native-consumer SDKs (.NET/Java/Node, native `Abandon`) and the Transport+App SDKs
  (Python/Go, republish-retry).

The five ASB SDKs (`babelqueue-dotnet-azureservicebus`, `babelqueue-java-azureservicebus`,
`@babelqueue/azure-service-bus`, `babelqueue` Python `AsbTransport`,
`babelqueue-go/azureservicebus`) vendor this manifest via `sync.sh` and run this block from
the vendored copy. SDKs without an ASB transport ignore this block.

The `pulsar` block locks the **Apache Pulsar binding**
([broker-bindings.md §5](https://babelqueue.com)) the same way. Every SDK that ships a
Pulsar transport must satisfy it:

- **`pulsar.property_projection`** — encode `property_projection.envelope_file`, run the
  transport's produce-side projection, and assert the native message `properties` equal
  `property_projection.properties` **exactly**. Pulsar properties are **string→string**, so
  every value is a string — `bq-job` = the URN, `bq-trace-id` = `trace_id`, `bq-message-id`
  = `meta.id`, and the stringified `bq-schema-version` (`"1"`), `bq-source-lang`, and
  `bq-attempts` (`"0"`). The payload stays the byte-identical envelope; the native publish
  time mirrors `meta.created_at` (broker-set, body authoritative — not asserted).
- **`pulsar.attempts_reconciliation`** — for each case, the consume-side reconciliation MUST
  yield `expected_attempts` = `max(body_attempts, redelivery_count)`. Pulsar's
  `RedeliveryCount` is **0-based** (0 on first delivery) so it maps directly with **no −1**;
  a runtime-incremented count is never lowered, and `redelivery_count` 0 leaves the body's
  own count untouched (the runtime retries by republishing with attempts+1, resetting the
  broker count to 0). The rule is **identical** for the native-consumer SDKs
  (.NET/Java/Node) and the Transport+App SDKs (Python/Go).

The five Pulsar SDKs (`babelqueue-dotnet-pulsar`, `babelqueue-java-pulsar`,
`@babelqueue/pulsar`, `babelqueue` Python `PulsarTransport`, `babelqueue-go/pulsar`) vendor
this manifest via `sync.sh` and run this block from the vendored copy. SDKs without a
Pulsar transport ignore this block.

The `kafka` block locks the **Apache Kafka binding**
([broker-bindings.md §6](https://babelqueue.com)) the same way. Every SDK that ships a Kafka
transport must satisfy it:

- **`kafka.property_projection`** — encode `property_projection.envelope_file`, run the
  transport's produce-side projection, and assert the native record `headers` equal
  `property_projection.headers` **exactly**. Kafka headers are **bytes**, decoded as UTF-8
  strings — `bq-job` = the URN, `bq-trace-id` = `trace_id`, `bq-message-id` = `meta.id`, and
  the stringified `bq-schema-version` (`"1"`), `bq-source-lang`, and `bq-attempts` (`"0"`).
  The record value stays the byte-identical envelope and the record timestamp mirrors
  `meta.created_at` (Unix ms).
- **`kafka.attempts_reconciliation`** — for each case, the consume-side reconciliation MUST
  yield `expected_attempts` = the **`bq-attempts` header when present** (authoritative — Kafka
  has no native delivery count), else the body's own `attempts` (the fallback for a
  non-BabelQueue producer). This is **not a max**: the header overrides the body even when
  lower. A `null` `header_attempts` means the header is absent. The rule is **identical**
  across all five Kafka SDKs.

The five Kafka SDKs (`babelqueue-dotnet-kafka`, `babelqueue-java-kafka`, `@babelqueue/kafka`,
`babelqueue` Python `KafkaTransport`, `babelqueue-go/kafka`) vendor this manifest via
`sync.sh` and run this block from the vendored copy. SDKs without a Kafka transport ignore
this block.

### `schema_version_gate` — version-gate before decoding (`sqs`, `asb`, `kafka`, `artemis`, `pulsar`)

Each of the five broker blocks also carries a **`schema_version_gate`** table that locks the
consumer-side version gate ([broker-bindings.md](https://babelqueue.com) §3.7 / §4.7 / §5.7 /
§6.7 / §7.7) across SDKs. The table names the native `property` the gate reads
(`bq-schema-version` for SQS, ASB, Kafka and Pulsar; `bq_schema_version` — underscores, ADR-0017 —
for Artemis), the `fixture` that is always the (valid) message body, and a list of `cases`, each
with either a `value` or `"absent": true`, and the `expect`ed verdict:

- **`decode`** — the gate lets the message through to the normal decode path: value `"1"`, or an
  **absent** or **blank** property. Blank means the empty string or only ASCII whitespace
  (space, `\t`, `\n`, `\v`, `\f`, `\r`) — the same set in every SDK. (The body's
  `meta.schema_version` check still runs afterwards.)
- **`reject`** — the gate rejects/quarantines the message **without decoding the body**
  (poison/DLQ path): any other present value. The value is compared as-is and is **never
  trimmed**: `"2"`, `"01"`, `"x"`, `" 1"`, `"1 "` and `"\t1\n"` all reject, and so do values made
  of **non-ASCII** whitespace (NBSP U+00A0, U+0085, U+3000) or a BOM (U+FEFF) — those are *not*
  blank. A gate that trims before comparing, or that uses a unicode-aware blank check
  (`str.isspace()`, `char.IsWhiteSpace`, `Character.isWhitespace`), fails these cases.

The `asb` table additionally has JSON-**number** cases, because ASB `ApplicationProperties` are
AMQP-typed and `bq-schema-version` is a native number there: **any AMQP integral type**
(byte/short/int/long, signed or unsigned) with value `1` decodes; any other numeric value (`2`,
`0`, non-integral `1.5`) and any other type rejects. A JSON number carries no width, so a runner
MUST exercise integral `1` and `2` at both **int32 and int64** width. A floating-point `1.0`
is a native AMQP float/double, **not** integral `1`, and rejects. JSON parsers in several
languages (Go, Node) cannot tell `1.0` from `1`, so that case carries an explicit
`"value_type": "float"` marker and a runner MUST hand the SDK a real floating-point value
(`float32` and `float64` where the language has both), never an integer. A language with a
single number type (JavaScript: an AMQP float `1.0` arrives as the number `1`) cannot represent
the case and its runner skips it explicitly; this is the documented JavaScript exception in
[broker-bindings.md §4.7](https://babelqueue.com), where such a runtime MAY accept float `1.0`
as `1`. A reader that ignores the marker sees `1` and fails the case loudly rather than passing
silently. Since the body is always valid, a `reject` verdict can only come from the property
gate. SDKs that have not yet wired a runner for this key ignore it.

The `asb`, `kafka` and `artemis` tables also have a `{"value": null, "expect": "decode"}` case: a
property (header) that is present with a null value is treated exactly like an absent one, so the
runner MUST put the key into the message with a null value (not omit it), and an SDK must not
stringify the null (Kafka headers: never the text `"null"`). A reader whose message API cannot carry
a null application property (e.g. a JMS client that cannot set one) skips the case explicitly and
asserts that it skips. SQS and Pulsar cannot carry a null value and have no such case.

## Idempotency conformance (`manifest.json` → `idempotency`)

The `idempotency` block locks the **consumer-side dedupe contract** (ADR-0022) that every
SDK's optional idempotency helper must honour — `idempotency.Wrap` (Go),
`Idempotent::wrap` (PHP), `idempotency.wrap` (Python), `Wrap` (Node), `Idempotent.wrap`
(Java). It is **broker-free**: the helper never touches the wire envelope (the `cases`
above stay byte-identical), so this block governs only the consume-side **decision** —
*run the handler, or skip-and-ack* — keyed on `meta.id`. Any SDK that ships the helper
must satisfy it; an SDK without it ignores the block.

- **`idempotency.dedup_key`** — the dedupe key is `meta.id` **verbatim** (the canonical
  per-message identity, distinct from `trace_id`). Encode `dedup_key.envelope_file` and
  assert the SDK keys its seen-set on exactly `dedup_key.expected_key` — two deliveries
  with the same `meta.id` are the **same** message and collapse to one effect; messages
  sharing a `trace_id` but with distinct `meta.id` are **distinct** effects.
- **`idempotency.sequences`** — each case drives **one** handler wrapped by the helper,
  backed by **one** seen-set store, through an ordered `deliveries` list. For each
  delivery the SDK derives the effect: **`run`** = the wrapped handler is invoked (the
  side-effect fires) and, on `outcome: "ok"`, the id is remembered; **`skip`** = an
  already-remembered id is recognised, the handler is **not** invoked, and the delivery
  is acked. `outcome` is the handler's result for a `run`: `ok` (remembered) or `throw`
  (raises — the id is left **unmarked**, so a later redelivery runs it again; retry/DLQ
  still apply). `forget_before: true` evicts the id from the store before that delivery.
  After replaying the whole sequence, the total number of side-effects (the `run`+`ok`
  invocations) MUST equal `expected_effects`.

The six sequences pin the whole contract: a duplicate delivery runs **once**; an
at-least-once redelivery storm is a **no-op**; distinct ids each run; a **throw** leaves
the id unmarked (retry survives the guard); a missing `meta.id` **fails open** (runs, never
silently dropped); and `forget` allows a re-run. This is at-least-once delivery collapsed
to an **exactly-once effect** by the consumer — seen-set, post-success dedupe, **not**
exactly-once delivery and **not** an in-flight concurrency lock.

The five core SDKs (`php-sdk`, `babelqueue-python`, `babelqueue-go`, `babelqueue-node`,
`babelqueue-java`) vendor this manifest via `sync.sh`; each runs the block against its
in-memory reference store. The reference `InMemoryStore` is process-local; the same
three-method `Store` interface (`seen` / `remember` / `forget`) backs a shared
Redis/DB store for a fleet — the contract here is **store-agnostic**, it asserts the
decision sequence, not a backend.

## Behaviour conformance (`manifest.json` → `roundtrip`, `data_shape`, `forbidden_keys`, `payload_schema_unicode`, `payload_schema_keywords`, `extension_write`, `encode_reject`)

These seven blocks lock **behaviour** every SDK core must share on top of the envelope
`cases` — what happens when a message is decoded and written back. A runner that does
not know a block skips it (all existing runners look sections up by name), so adding a
block never turns an old runner red. JSON pointers are **RFC 6901** (`/meta/vendor_flag`).
"Same value" means JSON deep-equality **with type distinction**: `true` ≠ `1`, `{}` ≠ `[]`.

**Unknown case fields are ignored.** A runner reads only the case fields it knows; an extra
field (for example a field added by a later suite version) never fails the case and never
makes the runner skip it. This is the field-level counterpart of the block-level rule above
(a runner skips a block it does not know). A runner evaluates an optional field only when the
case carries it; a case without the field behaves exactly as it did before the field existed.

### `roundtrip` — unknown keys survive re-emit

Contract basis: consumers MUST ignore unknown keys ([message-envelope.md](https://babelqueue.com) §4, §8).
Ignoring must not mean **deleting**: retry, DLQ, redrive and outbox relay all decode and
re-encode, so an SDK that drops unknown keys silently breaks forward compatibility (GR-5).

Case shape: `{ "name", "file", "description", "expect_attempts", "expect_preserved": { "<pointer>": <value> }, "producer_schema_valid"?, "expect_absent_after_reencode"?, "apply_dead_letter"?, "expect_dead_letter"? }`.

Runner: decode `file` (MUST be accepted) → `attempts + 1` → encode → parse the output and
assert `attempts == expect_attempts` and every `expect_preserved` pointer holds the given
value. Key order and whitespace are **not** asserted. Decoding a `roundtrip` fixture MUST
NOT emit any warning (none of these fixtures carries a forbidden key; when `job` is missing
or blank, `urn` is the source of the identity, not a dropped key) — the runner asserts the
SDK's warning hook stayed silent. If the case has `expect_absent_after_reencode` (1.4.0),
none of its pointers may exist in that same re-encoded output.

**`apply_dead_letter` / `expect_dead_letter` (1.4.0, optional).** A dead-letter move is a
re-emit too (message-envelope.md §8 rule 7), so it must keep unknown keys. When a case carries
`apply_dead_letter: { "reason", "original_queue" }`, the runner, after the `attempts + 1` step,
moves the decoded message to the dead-letter queue with **the SDK's own DLQ helper** (the code
path its worker uses on retry exhaustion — in Java this includes each of the four adapters'
DLQ paths), with `reason` one of `failed` / `unknown_urn` / `poison`, and parses the
**dead-letter copy** instead of the plain re-encode. Every assertion of the case
(`expect_attempts`, `expect_preserved`, `expect_absent_after_reencode`) is then evaluated on that
copy. `expect_dead_letter` is a map `{ "<dead_letter sub-field>": <value> }`: the copy MUST carry
a `dead_letter` object (message-envelope.md §10b) and each listed sub-field MUST deep-equal the
value. Anything else the helper needs or writes (`error`, `exception`, `failed_at`, `attempts`,
`lang`) is runner-chosen or SDK-determined and is **not** asserted. A runner that does not know
these fields ignores them and runs the case as a plain roundtrip, which the case also passes —
so an old runner stays green but does not cover the DLQ path until it is wired.

| Case | Expected behaviour |
| :--- | :--- |
| `unknown-meta-roundtrip` | `meta.vendor_flag` (`true`) and nested `meta.vendor_ctx` come back unchanged; `attempts` 0 → 1. |
| `unknown-toplevel-roundtrip` | Top-level `extra_top` (`1`) comes back unchanged; `attempts` 1 → 2. |
| `unknown-lang` | `meta.lang: "cobol"` decodes without error and is re-emitted as `"cobol"`. Since 1.11.0 it matches the open tag pattern and passes the producer schema (ADR-0040). |
| `malformed-lang` | (1.11.0) `meta.lang: "Rust 1"` (does not match `^[a-z][a-z0-9-]*$`) decodes without error and is re-emitted as `"Rust 1"` (ADR-0040 consumer tolerance); `attempts` 0 → 1. |
| `empty-data-roundtrip` | `data: {}` comes back as an **object** `{}`, never `[]`. |
| `wrong-case-keys-roundtrip` | A valid envelope that also carries `JOB`, `Data` and `meta.Queue`: the canonical `job` / `data` / `meta.queue` are unchanged and the three wrongly cased keys come back with their own values; `attempts` 0 → 1. |
| `meta-ext-vendor-roundtrip` | (1.4.0) Vendor blocks under `meta.ext.<vendor>` (`acme`, `globex`) with nested objects and arrays come back unchanged (ADR-0031); `attempts` 0 → 1. |
| `dead-letter-roundtrip` | (1.4.0) Moved to the DLQ with `apply_dead_letter` (`reason: failed`, `original_queue: orders`): `meta.id` / `queue` / `lang` / `created_at` / `schema_version`, `meta.vendor_flag`, `meta.ext.acme`, top-level `extra_top`, `trace_id` and `data` come back unchanged, and `dead_letter.reason` / `dead_letter.original_queue` carry the requested values; `attempts` 2 → 3. |
| `urn-only-roundtrip` | (1.4.0) Only `urn`, no `job`: accepted, the URN is read from `urn`, the re-emit has `/job` = the URN and no `/urn`. No warning (the alias is the identity source). |
| `blank-ascii-job-urn-fallback` | (1.4.0) `job` is two spaces, `urn` present: the blank `job` counts as absent, so the URN falls back to `urn`; re-emit has `/job` = the URN and no `/urn`. Blank means empty or only ASCII whitespace (space, `\t`, `\n`, `\v`, `\f`, `\r`). |

`producer_schema_valid: false` (on `malformed-lang` and `urn-only-roundtrip`) marks a
**consumer-tolerance** fixture: like `urn-alias`, it intentionally fails the producer JSON
Schema (`meta.lang` must match `^[a-z][a-z0-9-]*$` there; `job` is required) but a consumer MUST
still accept and faithfully re-emit it. Until 1.10.0 `unknown-lang` (`"cobol"`) carried the flag
too, because `meta.lang` was a closed enum; since 1.11.0 (ADR-0040) it is an open pattern, `"cobol"`
matches it, and the flag is removed from that case.

### `data_shape` — `data` is always an object

Case shape: `{ "name", "mode": "encode" | "decode", ... }`.

- **`mode: "encode"`** — `{ "urn", "queue", "data", "expect_encoded_data_json" }`. Build a new
  envelope with the SDK's producer API and assert the raw JSON text of the emitted `data`
  value, insignificant whitespace removed, equals `expect_encoded_data_json`.
- **`mode: "decode"`** — `{ "file", "valid", "reason" }`. Decode `file`; the verdict must equal
  `valid` (`false` = rejected, as for the invalid envelope `cases`).

| Case | Expected behaviour |
| :--- | :--- |
| `empty-data` | Encoding an empty map emits `"data":{}` — never `"data":[]` (the PHP pitfall). |
| `data-array-rejected` | A fixture whose `data` is `[1, 2]` is **rejected** on decode. |

### `forbidden_keys` — warn on decode, never emit

Policy **K-15** (R0 reading): decoding a message that carries a non-canonical key
([message-envelope.md](https://babelqueue.com) §10) **succeeds with a warning**, so old
producers keep working; encoding **never** emits the key. The forbidden key is therefore
**not** captured into the unknown-key extras — otherwise "preserve unknown keys" and
"never emit forbidden keys" would contradict each other.

Case shape: `{ "name", "file", "forbidden_key": "<pointer>", "expect": "warn", "expect_absent_after_reencode": ["<pointer>", ...], "expect_preserved"? }`.

Runner: decode `file` → MUST succeed **and** the SDK MUST surface at least one warning
(its logger / warning hook) naming the key → re-encode the decoded message unchanged →
none of `expect_absent_after_reencode` may exist in the output, and (1.4.0, optional) every
`expect_preserved` pointer (`{ "<pointer>": <value> }`) holds the given value in that same
re-encoded output.

ADR-0031 (c)
makes the decode warning a MUST and makes **encode reject** a forbidden key (see
`encode_reject` below); decode itself stays lenient.

| Case | Expected behaviour |
| :--- | :--- |
| `forbidden-key-timestamp` | Top-level `timestamp` → decode warns; re-encoded envelope has no `/timestamp`. |
| `forbidden-key-meta-max-retries` | `meta.max_retries` → decode warns; re-encoded envelope has no `/meta/max_retries`. |
| `forbidden-key-meta-attempts` | `meta.attempts` (draft shadow of top-level `attempts`) → decode warns; re-encoded envelope has no `/meta/attempts`; top-level `/attempts` is unaffected. |
| `forbidden-key-meta-source` | `meta.source` → decode warns; re-encoded envelope has no `/meta/source`. |
| `forbidden-key-meta-ts` | `meta.ts` → decode warns; re-encoded envelope has no `/meta/ts`. |
| `forbidden-key-job-and-urn` | (1.4.0) Both `job` and top-level `urn` present: `job` wins, `urn` is dropped with a warning naming `/urn`; re-encoded envelope keeps `/job` and has no `/urn`. |
| `forbidden-key-job-nonascii-space-and-urn` | (1.4.0) `job` is only U+2003 (not ASCII whitespace, so **not** blank): `job` wins, `urn` is dropped with a warning, **no** fallback to `urn`; re-encoded envelope keeps `/job` = U+2003 and has no `/urn`. |

### `extension_write` — the producer `meta` write API (1.4.0)

ADR-0031 (b):
Go `WithMeta(key, value)`, Python `make(meta=)`, Node `MakeOptions.meta`, PHP `make(meta:)`,
Java `make(urn, data, queue, traceId, Map meta)`, .NET `Make(meta:)`. There is no top-level
write API.

Case shape: `{ "name", "description", "urn", "queue", "data", "meta": { "<key>": <value> }, "expect_envelope": { "<pointer>": <value> } }`.

Runner: build the message with the SDK's producer API from `urn`, `queue`, `data` and the
`meta` entries (a vendor block is supplied as the whole `ext` value) → encode → parse the
output → every `expect_envelope` pointer holds the given value → then decode that output,
`attempts + 1`, encode and parse again and assert the same pointers plus `/attempts == 1`
(extension keys survive a retry hop). Per-message fields (`meta.id`, `trace_id`,
`meta.created_at`) are not asserted by value; key order and whitespace are not asserted.

| Case | Expected behaviour |
| :--- | :--- |
| `flat-scalar-key` | A flat key (`vendor_flag: true`) sits in `meta` next to the core keys. |
| `vendor-block-under-ext` | `meta.ext.acme` with nested object and array survives. |
| `two-vendors-in-one-ext` | `meta.ext.acme` and `meta.ext.globex` both survive. |
| `several-flat-keys-mixed-types` | String, integer, array and `{}` values keep name, value and type. |
| `non-ascii-value` | A non-ASCII value is value-equal after parse (the runner compares parsed values, so `\uXXXX` escaping in the output is accepted). |

### `encode_reject` — encode refuses forbidden and colliding keys (1.4.0)

ADR-0031 (b), (c):
encode **rejects** (an `error` in Go, an exception elsewhere; never a silent drop) a forbidden
key (also when it arrives through preserved extras), a collision with a core `meta` key (`id`,
`queue`, `lang`, `schema_version`, `created_at`) and a repeated extension key.

Case shape: `{ "name", "description", "urn", "queue", "data", "expect": "reject", "offending_key", <one input field> }` where the input is one of:

- `meta` — entries passed through the producer `meta` write API;
- `meta_entries` — the same as an ordered `[key, value]` list, for a **repeated** key a JSON
  object cannot express (SDKs whose write API takes one map per call skip these cases);
- `extras_top` / `extras_meta` — entries the runner places into the message's preserved
  unknown-key container at top level / under `meta`, by whatever test access the SDK has,
  standing for extras carried over from an inbound message (the write API has no top-level keys).

Runner: build → encode MUST fail and produce no envelope JSON. `offending_key` is
informational; a runner MAY assert the error mentions it.

| Case | Rejected input |
| :--- | :--- |
| `reject-top-level-timestamp`, `reject-top-level-urn` | forbidden top-level key via `extras_top` |
| `reject-meta-max-retries`, `-attempts`, `-source`, `-ts` | forbidden `meta` key via the write API |
| `reject-forbidden-meta-key-in-extras` | forbidden `meta` key via `extras_meta` |
| `reject-core-meta-id`, `-queue`, `-lang`, `-schema-version`, `-created-at` | core `meta` key collision |
| `reject-repeated-key` | `ext` supplied twice (`meta_entries`) |

### `payload_schema_unicode` — string length is code points

Same shape and runner as `payload_schema`: `{ "schema", "cases": [{ "name", "data", "valid" }] }`.
`minLength` counts **Unicode code points** — not UTF-8 bytes (Go `len`), not UTF-16 code
units (Java/.NET/JS `length`), not grapheme clusters (.NET `StringInfo`).

| Case | Value | `minLength` | Code points | Expected |
| :--- | :--- | :---: | :---: | :--- |
| `ascii-3cp-min3` | `"abc"` | 3 | 3 | valid |
| `turkish-2cp-min3` | `"ğü"` | 3 | 2 (4 UTF-8 bytes) | invalid |
| `turkish-3cp-min3-boundary` | `"ğüş"` | 3 | 3 | valid |
| `emoji-1cp-min2` | `"😀"` | 2 | 1 (2 UTF-16 units) | invalid |
| `emoji-plus-ascii-2cp-min3` | `"😀a"` | 3 | 2 (3 UTF-16 units) | invalid |
| `combining-2cp-min2` | `"é"` (é, decomposed) | 2 | 2 (1 grapheme) | valid |

`maxLength` is not covered by this section: it arrived with the Draft-07 keyword subset in
1.10.0 (**K-17**) and its cases are in `payload_schema_keywords` below.

### `payload_schema_keywords` — union types, numeric equality, unsupported keywords (1.10.0)

Scope `core`. Governing decisions: ADR-0024 (SDK payload schema validation) and K-17 (the dependency-free
Draft-07 subset: `type`, `required`, `properties`, `additionalProperties`, `items`, `enum`, `const`,
`minLength`, `maxLength`, `minimum`). The section pins the three points on which the six SDK validators
used to differ. It is inline and opt-in like `payload_schema`; the wire envelope is untouched
(`schema_version: 1`).

Shape: `{ "description", "cases": [{ "name", "schema", "data", "valid", "warnings"? }] }`. Unlike
`payload_schema`, **each case carries its own `schema`**. The runner registers the case's `schema` and
collects the warnings that registration produces, then validates `data` and asserts `valid` **and** the
warning set. The case id in `results.json` is the `name`.

| Rule | Behaviour pinned |
| :--- | :--- |
| Union `type` | `type` may be an array (`["string", "null"]`); the value is valid if it matches ANY listed type. `integer` accepts every integral number (`1.0`, `1e0`, `1e2` valid; `1.5` invalid). `boolean` never matches `0`/`1`; `null` matches only `null`. Works at the root, inside nested `properties` and in `items`. |
| Numeric equality in `const` / `enum` | Numbers compare by mathematical value: `1`, `1.0` and `1e0` are equal, `2.5` equals `2.50`. The rule is recursive through arrays (in order) and objects (key order irrelevant, key set equal). `true` is not `1`, `false` is not `0`, `"1"` is not `1`, `null` equals only `null`. A runner MUST NOT reject or normalise a number literal such as `1.0` before comparing. |
| Unsupported keyword | Does **not** change the verdict (it is evaluated as if absent), but registration produces exactly one warning per unsupported keyword occurrence. |

**Warning comparison rule.** A warning is `{ "pointer", "keyword" }`. `pointer` is the RFC 6901 JSON Pointer,
inside the schema document, of the schema object that carries the keyword (the root is `""`; then
`/properties/<name>`, `/items`, `/additionalProperties`; `~` is written `~0` and `/` is written `~1` in a
property name). The expected warnings are the case's `warnings` list compared as a **set** of
`{pointer, keyword}` pairs: order is irrelevant, the message text is the SDK's own and is never compared,
and an absent `warnings` field means the expected set is empty (the runner asserts that no warning is
produced). The walk descends only into the object values of `properties`, `items` and
`additionalProperties`; it never descends into the value of an unsupported keyword (`allOf`,
`definitions`, ...), which counts as one warning, and the names inside `properties` are property names, not
keywords (a property called `title` or `pattern` does not warn).

**Annotations never warn:** `$schema`, `$id`, `title`, `description`, `examples`, `default`, `$comment`, and
every keyword starting with `x-` (for example the ADR-0030 `x-gdpr-sensitive`). Everything else outside the
ten supported keywords is unsupported, including `maximum`, `pattern`, `format`, `maxItems`, `$ref`,
`definitions`, `allOf` and `multipleOf`.

Because an unsupported keyword is evaluated as absent, a case that uses one a full Draft-07 validator
enforces (`pattern`, `maximum`, `allOf`, `$ref`) has the **subset's** verdict, not Draft-07's. For that
reason the reference Draft-07 cross-check of this repo's CI does not cover this section.

| Group | Cases |
| :--- | :--- |
| Union types | `union-string-null-*` (string, null valid; number, boolean invalid), `union-integer-null-*` (`1.0`, `1e2`, null valid; `1.5` invalid), `union-integer-boolean-rejects-numeric-string`, `type-integer-*`, `union-nested-*` (nested `properties`, `minimum` still applies), `union-items-*` |
| `const` numeric equality | `const-number-*` (`1` against `1`, `1.0`, `1e0` valid; `true`, `"1"`, `1.5`, `null` invalid), `const-1.0-accepts-integer-1`, `const-true-rejects-1`, `const-false-rejects-0`, `const-null-*` |
| `enum` numeric equality | `enum-numbers-*` (`[1, 2.5]` against `2.50`, `1.0` valid; `3`, `"1"`, `true` invalid), `enum-mixed-*`, `enum-object-*` |
| Recursive equality | `const-object-*` (`{"a":[1]}` against `{"a":[1.0]}` valid; `[true]`, longer array, extra key, reordered array invalid; key order ignored) |
| Unsupported keywords | `unsupported-*`: `pattern` / `format` / `maxItems` / `maximum` / `minProperties` / `multipleOf` / `$ref` / `allOf` / `definitions` at the root, in `properties`, `items`, `additionalProperties` and deeply nested; pointer escaping; one warning per occurrence; a container keyword is one warning and not descended |
| Annotations and non-warnings | `annotations-never-warn`, `x-prefixed-keywords-never-warn`, `annotation-and-unsupported-mixed-warns-only-for-unsupported`, `property-names-are-not-keywords`, `all-supported-keywords-produce-no-warnings` |
| `maxLength` (code points) | `max-length-*`: `"abc"` and `"ğüş"` (3 code points, 6 UTF-8 bytes) and three emoji (3 code points, 6 UTF-16 units) against `maxLength` 3 valid (a byte counter rejects the Turkish and emoji values, a UTF-16 counter rejects the emoji value); four emoji against 3 invalid; decomposed `é` (2 code points, 1 grapheme) against `maxLength` 1 invalid (a grapheme counter accepts it) |

An SDK whose validator has not implemented these rules fails the section until its parity phase lands
(R1 parity plan, phases 02-04).

## Sections, scopes and exceptions (1.5.0, ADR-0032)

Every block of `manifest.json` is a **section**. The top-level `sections` map assigns each
section exactly one **scope** — `core`, a binding it exercises (`redis`, `amqp`, `sqs`,
`asb`, `pulsar`, `kafka`, `artemis`; the `rabbitmq` section's scope is `amqp`), or `otel`.
`otel` is not a broker: it is the optional OpenTelemetry code (the W3C `traceparent` extract/inject
code of ADR-0028 and, since 1.9.0, the spans, metrics and `trace_id` mapping of ADR-0038 / ADR-0039;
in the core of Node and .NET, a separate module for Go, Python, Java and PHP), so only a
package that carries it runs the `otel` sections. A runner enumerates sections from this map
rather than from a hard-coded list, runs the sections whose scope the package carries, and
**tolerates a section newer than the suite version it implements** (it does not crash on it).
That tolerance is not a pass: for the version it pins, every in-scope section MUST be run and
reported, and an unimplemented in-scope section means the package is not Compatible (`skip`
is never a way to leave a section out — see below). A section whose scope the package does not
carry is simply absent from its results; the required sections are all `core` sections plus
the sections of every binding in `bindings`.

The top-level `exceptions` list records deliberate, ADR-backed, family-level non-support, e.g.
`{"family": "php", "binding": "asb", "adr": "ADR-0021"}` (PHP has no conformant Azure Service
Bus path). A binding under an exception is **not** listed in `bindings` and its sections are
**absent** from `results.json`; it is not a `skip`. A `skip` is only for an individual case of
an in-scope section and always cites an ADR.

A deviation from the wire contract is never a reason to skip: for example a Redis transport
that does not use the §1.1 key layout fails `redis_layout` and the SDK is fixed. Details the
contract leaves open are not pinned by any section. Since 1.6.0 the Redis available-at formula,
the delayed/reserved migration, the reserve/release behaviour and the legacy `:processing` sweep
are pinned (see "Added in 1.6.0" below); the Kafka tier numbering is pinned by the `backoff`
blocks and the retry delay formula by `retry_backoff`, and, since ADR-0035, the DLQ record of a poison body by `poison_dlq`. Since 1.7.0 the body classification outside Kafka is pinned by `identity_verdict` and the Pulsar max-attempts settle decision by `pulsar_exhaustion` (see "Added in 1.7.0" below). Since 1.8.0 the version-gate settle rule (Pulsar, Artemis, SQS, Azure Service Bus) is pinned by `version_gate_pulsar` / `version_gate_artemis` / `version_gate_sqs` / `version_gate_asb` (see "Added in 1.8.0" below).

Six sections were added in 1.5.0. Each is kept to what the wire contract actually pins; where
the contract is silent the section says so in its `description` and tests nothing.

| Section | Scope | Pins |
| :--- | :--- | :--- |
| `trim` | `core` | ADR-0032 §5: the ASCII whitespace set (space, `\t`, `\n`, `\r`, `\f`, `\v`) is trimmed from the `make` input (URN, `trace_id`); U+00A0, U+2003 and U+3000 are *not* whitespace and stay in the value; blank `job` / `urn` / `trace_id` on decode and `accepts`; re-emit never trims (a non-blank `job` and `trace_id` survive byte-for-byte, GR-4). |
| `job_type` | `core` | ADR-0032 §6: a non-string `job` (null, number, boolean, object, array) is ignored and decode MUST warn; a blank-string `job` falls back to `urn` without a warning; a non-string `urn` is ignored; with no valid identity decode raises. |
| `delay` | `sqs` | broker-bindings §3.4–3.5: `DelaySeconds` on standard queues, the 900 s cap and FIFO per-message delay raising `BabelQueueException`, and the `ChangeMessageVisibility` timeout of a release. |
| `backoff` | `kafka` | broker-bindings §6.3–6.5, two separate rules: the requested-delay rule (§6.4: smallest tier ≥ the requested delay, `bq-delay` = the requested delay, `bq-original-topic`; reject above the largest tier) and the retry/release rule (§6.5: tier `n = min(attempts_before, N−1) + 1`, `bq-delay` = that tier's ms, `bq-attempts = attempts_before + 1`, `bq-original-topic`, body `attempts` in sync; no tiers configured is rejected). The two rules are not merged. |
| `traceparent` | `otel` | ADR-0028 / ADR-0025: consumer-side extraction of the W3C `traceparent` header (valid header wins, malformed or absent header falls back to the `trace_id`-derived hex, never raises). The `00-<32hex>-<16hex>-<2hex>` structure is pinned, and (1.9.0) the finer W3C rules: a header with version `ff`, an all-zero trace-id or parent-id, or any upper-case hex is ignored; the out-of-band carriage on a real transport is covered by each SDK's own transport tests, not by this section. |
| `redis_layout` | `redis` | broker-bindings §1.1: the key names of the Laravel-compatible layout (`queues:<q>`, `:delayed`, `:reserved`, `:notify`). In 1.5.0 names only; 1.6.0 adds behavioural blocks (below). |

### Added in 1.6.0 (ADR-0033, ADR-0034, ADR-0035)

Version 1.6.0 locks the Redis delay/recovery behaviour, the Kafka retry-tier arithmetic and the
Kafka poison trigger set. It is a MINOR: the only v1.5.0 case expectation that changed is the `backoff.retry_republish`
correction, which contradicted broker-bindings §6.5 (see below); every other change is additive.

| Section / block | Scope | Pins |
| :--- | :--- | :--- |
| `redis_delay` (new section) | `redis` | broker-bindings §1.6: the delayed score `floor(now) + ceil(delay)` (integer epoch seconds) with the clock pinned by the case (`now`), fractional `now` and `delay` included (`now = 1000.7`, `delay = 1.5` gives `1002`). It is a separate section because `delay` is scoped `sqs` and a section has exactly one scope. The 1.0–3.5 s live-timing window is not a fixture. |
| `backoff.topic_names`, `retry_attempt_tier`, `default_tiers`; `backoff.retry_republish` (rewritten, see below) | `kafka` | broker-bindings §6.4–6.5 and ADR-0034 §9: the retry topic name `<topic>.retry.<n>` (`n` starts at 1), the tier of a retry `min(attempts_before, N−1) + 1` (the last tier is kept when the tiers run out) and the RECOMMENDED tier constant `[5000, 30000, 300000, 1800000]`. The "`<n>` undefined" note is gone. Kafka does not apply `retry_backoff`: a retry republish uses the tier, not the formula. |
| `retry_backoff` (new section) | `core` | broker-bindings §6.5 / ADR-0034 §9: the delay formula table `d(n) = min(max, retry_backoff × multiplier^(n−1))` (`max = 0` is uncapped): `jitter = none` exact values including the defaults `multiplier = 1`, `max = 0`; `full` only the bound `[0, d(n)]`. It is a `core` section of its own (moved out of `backoff`, which is scoped `kafka`) because the formula belongs to the SDK core retry policy of every transport, not to Kafka. |
| `redis_layout.delayed_score`, `migrate`, `reserve`, `pcall_poison`, `release` | `redis` | broker-bindings §1.1, §1.6, §1.7 (zset layout): due delayed items move to the ready list (`score <= floor(now)`), expired reservations return to ready after the delayed pass, in chunks of 100, one notify token per moved item; a reserve hands the handler the raw member byte for byte and stores it in `:reserved` with `attempts + 1`; a body that cannot be decoded or whose `attempts` is not a number is stored raw and reported as poison (the A1 `pcall` guard); a release deletes the reservation and writes the SDK-encoded body to `:delayed` with only `attempts` changed (unknown keys, their types and `{}` versus `[]` survive, ADR-0031). |
| `redis_layout.processing_sweep`, `processing_token`, `late_ack`, `identical_copies`, `retry_after_null`, `lrem_count`, `malformed_member`, `orphan` | `redis` | broker-bindings §1.7 (legacy `:processing` layout, A11/A13/K1): the sweep moves only the expired item to the end of the ready list byte for byte with `attempts` unchanged; a deadline member is `<32 lowercase hex token>:<raw>`; an ack with the token of an already swept reservation changes nothing; byte-identical copies carry separate members and one ack touches only its own; a member that does not match the format is only `ZREM`'d; an `LREM` that returns 0 only `ZREM`s the member (orphan cleanup); `retry_after: null` writes a `+inf` score so the item itself is never swept, but it is not a kill switch: a consumer with `null` still runs the sweep before every reserve and recovers a foreign expired member (case `retry_after_null/null-consumer-still-sweeps-foreign-expired-member`); `LREM` count is 1. Blocks `legacy_release_gate` and `legacy_dlq_gate` pin the §1.7 gate: `ZREM` of `<token>:<raw>` first, a result of 1 runs `LREM` and the rest in the same script, a result of 0 (stale token) touches nothing; both a stale and a valid token are covered. The reserve deadline is `floor(now) + retry_after` (§1.1). |
| `poison_dlq` (new section) | `core` | ADR-0035 / error-handling §6: the DLQ record of a poison body, any binding. Case `{name, body \| body_base64, expect: {shape, record, splice_literals?, splice_keys?}}` (`body_base64` is the exact bytes of a body that is not valid UTF-8). `splice`: a valid-UTF-8 single JSON object without a top-level `dead_letter` key becomes the object plus `dead_letter`. `wrapper`: everything else (empty, not JSON, JSON that is not an object, trailing data, a leading BOM, an object that already carries `dead_letter`, invalid UTF-8) is `{raw, raw_encoding?}`: `raw` is the plain string for valid UTF-8 with `raw_encoding` absent (writers never emit `utf8`), or the standard padded base64 with `raw_encoding: "base64"` for invalid UTF-8; U+FFFD substitution is forbidden. A runner removes `dead_letter` (after checking `reason == "poison"` and `original_queue`) and compares the rest as parsed JSON, never as bytes. "Object" is strict RFC 8259: a body with a `NaN` / `Infinity` / `-Infinity` literal or an unpaired surrogate escape (key or value) is `wrapper` with plain `raw`. `splice_or_wrapper` (with a non-empty `splice_literals`) is for an object body a re-encoding writer cannot carry losslessly (`1e400`, `-1e400`, `1e-400`, an integer beyond int64, a decimal beyond double precision, nesting depth 600, a member name repeated at the top level or nested, whose re-encode keeps only the last value): the runner accepts EITHER the wrapper `{raw: body}` OR a byte-level splice, which must pass three structural checks: the record text contains every `splice_literals` entry verbatim, the record has no top-level `raw` / `raw_encoding` member, and its distinct top-level member names other than the single `dead_letter`, compared as a set, equal the set `splice_keys` (the body's own distinct top-level names: order and repeats do not matter, so a body that repeats a top-level name lists it once; a runner whose parser cannot represent a value reads them with a tolerant scanner). A re-encode that rounds, nulls, writes `Infinity` or collapses a repeated member is a failure. A depth or resource limit that stops the writer's parser leads to the wrapper. |
| `redis_layout.pcall_poison` `encode-fails-*` (4 cases) | `redis` | ADR-0033 A1 / broker-bindings §1.1: the *second* `pcall` of the reserve Lua, around `cjson.encode`. The inputs are envelope bodies with a numeric `attempts` and a non-finite literal in `data` (`1e400`, `-1e400`, `NaN`, `Infinity`): `cjson.decode` accepts them, `cjson.encode` refuses to serialise a non-finite number, so only the re-encode fails (the one generic way to make a decodable body fail there). The expected result is the raw body in `:reserved` and `{job, job}`, as for a decode failure. |
| `redis_layout.dlq_key`, `legacy_dlq_key` (1.12.0) | `redis` | broker-bindings §1.1 (DLQ rows of the zset key table) / §1.7, ADR-0043, error-handling §6: the default DLQ is an ordinary queue `<queue>.dlq` written with the layout of its queue. Zset: the ready list `<key_prefix><queue>.dlq` (default `queues:<queue>.dlq`) plus one token on `<key_prefix><queue>.dlq:notify` per record; legacy: the bare list `<queue>.dlq`, no notify. Two blocks, split by layout like the other `legacy_*` blocks: `dlq_key` (zset; `dlq-zset-failed-writes-prefixed-list-and-notify`, `dlq-zset-poison-writes-prefixed-list-and-notify`, `dlq-zset-dotted-queue-writes-prefixed-list-and-notify`) and `legacy_dlq_key` (`dlq-legacy-failed-writes-bare-list-without-notify`, `dlq-legacy-poison-writes-bare-list-without-notify`). Each drives one `dead_letter` step (`reason` `failed` or `poison`) with the SDK's default DLQ naming and asserts counts only (`dlq_count`, `dlq_notify_count`, `other_layout_dlq_count` = 0, `reserved` / `processing` emptied, `ready_count` 0); the DLQ record's content stays with `poison_dlq`. A runner that claims 1.12.0 MUST run `dlq_key` in full (every Redis SDK implements the zset layout; the one exception is a package with no Redis consumer, below) and `legacy_dlq_key` if the SDK implements the legacy `:processing` layout; a zset-only transport (Laravel `babelqueue-redis`) omits `legacy_dlq_key` as a whole, as it omits `legacy_release_gate` and `legacy_dlq_gate` (ADR-0033), which is not a skip of a case. A transport that writes the zset DLQ record elsewhere (Node and Java wrote the bare `<queue>.dlq` before ADR-0043) fails and is fixed, not skipped. Exception (ADR-0010, ADR-0033): a package whose Redis transport only publishes and has no consumer (`php-sdk` `RedisTransport`) cannot drive the `reserve` step these cases start with; like the other behavioural blocks that need a Redis consumer it reports each case of `dlq_key` as `skip`, citing ADR-0010/ADR-0033 and saying the package has no Redis consumer and the consumer behaviour is run by `babelqueue/laravel` against live Redis. |
| `kafka_poison` (new section) | `kafka` | broker-bindings §6 and ADR-0034 §10 / ADR-0032 §6: case `{name, body, expect}` with `expect` one of `ok` (decodes), `no_identity` (valid JSON object but no usable `job` / `urn`) or `poison` (the consumer routes the record to the DLQ). A repeated top-level key is last-wins, so "duplicate job number then string" (`{"job":5,"job":"urn:x"}`) is `ok`; three rows of the old table change classification in total: `{"job":5}` and `{"job":"urn:x","job":5}` poison → `no_identity`, and "duplicate job number then string" poison → `ok`.  It replaces the five per-SDK copies of `poison-trigger-set.json`. |

Runner contract for `redis_layout`: the cases in its `cases` array need no Redis; the behavioural
blocks need a live Redis (`redis:7`). When `BQ_REQUIRE_REDIS` is set, an unreachable Redis is a
**failure**, never a skip; when it is unset the runner skips the behavioural blocks and logs it.
Each SDK's Redis transport CI sets `BQ_REQUIRE_REDIS` together with a `redis:7` service
container. The block-level case DSL (`layout`, `state`, ordered `steps` with `now`, ops
`push_delayed` / `migrate` / `reserve` / `release` / `ack` / `sweep` / `dead_letter` and, since 1.13.0, `terminal` and, since 1.14.0, `retry`; count expectations `ready_count` / `dlq_count` and, since 1.12.0, `dlq_notify_count` / `other_layout_dlq_count`; since 1.13.0 the expectation `logged`; since 1.14.0 `processing_json`, `ready_json` and the `raw_json` of a `deadlines` entry) is documented in the
`redis_layout` section `description` of `manifest.json`; a runner therefore needs hooks that run
the SDK's migrate and sweep steps on their own and that inject the clock. The migrate and sweep
chunk size is 100, so the cases that exercise it only check completeness (everything moved), not
the intermediate state of a partial chunk.

The `trim` cases pin the ASCII-trim rule of `make` only. Some of them feed `make` a Unicode-space
or space-padded URN; that fixes what the blank check does with it, not that such strings are
well-formed URNs. The contract defines no rejection of them today, so the expectation stands:
`make` must accept them and not fail the blank check. Should URN grammar validation
(urn-naming §2, lowercase ASCII) ever be added to `make`, these cases would be updated in a new
suite version together with an ADR; until then an SDK that rejects them fails the case.

Case ids used by a runner (and by the results file) follow one rule: a section's `cases`
array yields the case's `name`, or `<section>#<0-based index>` when it has none; a sub-key that
has its own `cases` array yields `<sub-key>/<name>` (`<sub-key>/<0-based index>` when
unnamed); any other object sub-key is a single case keyed by the sub-key; `description` and
`schema` are not cases; the top-level `cases` array is the section named `cases`.

### Added in 1.7.0 (ADR-0036)

Version 1.7.0 locks the post-R1 parity rules that can be tested without a broker: how a body is
classified outside Kafka, and the Pulsar max-attempts settle decision. It is a MINOR: two new
sections, no existing case or expectation changes.

| Section | Scope | Pins |
| :--- | :--- | :--- |
| `identity_verdict` (new section) | `core` | ADR-0036 decision 4 / ADR-0032 §6: case `{name, body, expect}` with `expect` one of `ok` (the body decodes into an envelope with a valid identity) or `poison` (it does not: a decode error, or no valid identity). A runner feeds `body` (the raw message body as a JSON string) to the SDK core decoder. The case set starts with every `kafka_poison` case (same names, bodies and order) with `no_identity` mapped to `poison`, so the two sections stay in step; 5 extra rows after them pin the ADR-0036 decision 4 bodies `kafka_poison` does not hold (a `job` of `""`, `" \t"`, `null` or `{}` next to a valid `urn` is `ok`; a tab-only `job` without `urn` is `poison`); since 1.13.0 30 more rows (name prefix `surrogate `) pin the lone-surrogate rule of ADR-0045 (see "Added in 1.13.0"). A CI oracle derives the first 92 and checks the extras with its own identity rule (a lone surrogate is `poison`) and, for the surrogate rows, with an independent JSON-text scanner. Outside Kafka a `poison` body takes the poison route (never a handler, never the unknown-URN strategies, ADR-0035 record with `reason: poison`), exactly as on Kafka. The out-of-band identity edge (`bq-job` on Pulsar / Kafka) is not covered. |
| `pulsar_exhaustion` (new section) | `pulsar` | ADR-0036 decisions 1 and 2 / broker-bindings §5.5: the settle decision as a pure function. Case `{name, kind, body_attempts?, bq_attempts?, redelivery_count, max_attempts?, dead_letter, on_unknown_urn?, expect}`; `kind` is `failed`, `unknown_urn` or `poison`; `max_attempts` absent = the default 3; `on_unknown_urn` absent = `fail`; `dead_letter` is a boolean. `reconciled = max(bq_attempts or body_attempts, redelivery_count)`, `counted = reconciled + 1`, and `expect.outcome` is `retry` (`counted < max_attempts`), `dlq` (with `reason` and, for `failed` / `unknown_urn`, `dead_letter_attempts = counted`) or `drop`. A `poison` body has no decodable attempts (its inputs are `bq_attempts` and `redelivery_count` only), is never retried when dead-lettering is on, and takes the bounded `fail` path when it is off. Rows that carry `on_unknown_urn` apply only to an SDK with that strategy option (the Go and Python runtimes and the PHP `Consume\Dispatcher`); a runner for the Java, .NET or Node consumer reports them as `skip`, not `pass`. A CI oracle recomputes every `expect` from the inputs. Since 1.13.0 (ADR-0044 decision 4) `dead_letter: false` has ONE meaning for every SDK: nothing is written to a DLQ (the dead-lettering setting is off, or the PHP `Dispatcher` has no `DeadLetterPublisher`). The `dead_letter` strategy with it off is therefore a `drop` for both kinds (rows `poison-dead-letter-strategy-dlq-off-drops` and `unknown-urn-dead-letter-strategy-dlq-off-drops`, renamed from `...-dead-letters` and `...-dead-letters-directly`); before 1.13.0 Go and Python (and Rust) kept writing a record and carried `expect.outcome_no_writer` for the PHP `Dispatcher`. That field is gone; a runner written for 1.12.0 that reads it when present and otherwise asserts `expect.outcome` passes unchanged. `drop` is the terminal drop of ADR-0044 (acknowledge and one warning log); this broker-less section does not assert the log. On Kafka the `Dispatcher` rethrows instead, outside this Pulsar-scoped section. |

What stays outside conformance (no broker-less test): the DLQ write itself, the acknowledgement
after a successful write and the negative acknowledgement after a failed one, the PHP queue name
of ADR-0036 decision 3, and ADR-0036 decisions 5 and 7. Each SDK covers them in its own tests and
in the live interop proofs.

### Added in 1.8.0 (ADR-0037)

Version 1.8.0 locks the version-gate settle rule of ADR-0037 decision 1 and widens the runners that must run
`poison_dlq`. It is a MINOR: four new sections, no existing case or expectation changes.

| Section | Scope | Pins |
| :--- | :--- | :--- |
| `version_gate_pulsar`, `version_gate_artemis`, `version_gate_sqs`, `version_gate_asb` (new sections) | `pulsar`, `artemis`, `sqs`, `asb` (one each) | ADR-0037 decision 1 / broker-bindings §5.7 (Pulsar), §7.7 (Artemis), §3.7 (SQS), §4.7 (Azure Service Bus): how a consumer settles a delivery whose schema-version property is present, not null, not blank and not the supported version, as a pure function. Each section holds 17 cases `{name, on_unknown_urn?, dead_letter, dlq_write?, bq_attempts?, expect}` (the same 17 inputs in all four; only the expected outcome differs by binding) and the member `incoming_bodies`. `on_unknown_urn` is `fail` \| `delete` \| `release` \| `dead_letter` (absent = `fail`; only the Java, .NET and Node Pulsar and Azure Service Bus consumers have no strategy option (the Azure Service Bus ones have just an `onUnknownUrn` callback) and report a non-`fail` row of `version_gate_pulsar` / `version_gate_asb` as `skip` citing ADR-0037; every row of `version_gate_artemis` and `version_gate_sqs` is asserted by every SDK that ships a consumer; `release` behaves as `fail` here; the gate reads only the explicitly configured strategy, `fail` when none is set, and an `onUnknownUrn` hook or the strategy a hook implies never affects it). `dead_letter` is `on` \| `off`. `dlq_write` (`ok` \| `fails`; absent = `ok`) is read only on rows whose `expect.outcome` writes a record; it is present on those rows and, as an input that must not matter since 1.13.0, on the `dead_letter`-strategy rows with `dead_letter: off`. `bq_attempts` (a string) is present only to show the outcome does not depend on it. `expect.outcome`: `ack` (acknowledged and dropped, logged), `dlq_raw` (the raw record to `<queue>.dlq`, then ack), `unsettled` (the write failed: neither acked nor retried, reported), `native` (`sqs` and `asb` only: left to the broker's native mechanism, reported). With dead-lettering off and any strategy other than `delete` (the `dead_letter` strategy included since 1.13.0, ADR-0044 decision 4) the outcome is `ack` on `pulsar` and `artemis` and `native` on `sqs` and `asb`. Every `dlq_raw` row carries `expect.record: incoming_body`: the record body equals the incoming body byte for byte and has no `dead_letter` block, checked against each body of `incoming_bodies` (raw bodies in deliberately non-canonical form, so a writer that re-encodes fails). `expect.outcome_no_writer` was present on the `dead_letter` strategy with `dead_letter: off` until 1.12.0; since 1.13.0 no row carries it (those rows expect `ack` / `native` for every SDK, the Go and Python runtimes included); a runner written for 1.12.0 that reads it when present and otherwise asserts `expect.outcome` passes unchanged. The trigger (which property values gate) is not part of these sections; the per-binding `schema_version_gate` blocks lock it. Kafka and RabbitMQ are out of scope. |

**One section per binding.** Like `redis_delay`, each `version_gate_<binding>` section has exactly one scope
(ADR-0032 §2): a package carrying the binding runs and reports all 17 cases of its section, and a package
that does not carry it has no such section in its results. There is no row-level scope.

**Laravel (ADR-0037 decision 4, GR-6).** The Laravel `babelqueue-sqs` and Artemis drivers keep their own
version-gate handling (`BabelQueueDispatcher`): with the DLQ enabled they publish an envelope with a
`dead_letter` block, with it disabled they throw and let `failed_jobs` take the message. They therefore
cannot satisfy `version_gate_sqs` / `version_gate_artemis`. The Laravel package reports **every case** of
each of those two sections as `skip` with the reason `ADR-0037 decision 4`; that is the explicit,
ADR-backed use of `skip` the results format allows, not an omission. Symfony is not covered by the
exception.

**Producer-only transports.** A package whose SQS or Artemis (STOMP) transport only produces (for example
`php-sdk` `SqsTransport` / `StompTransport`) has no consumer to settle a delivery with. It follows the rule
the existing `sqs` / `artemis` binding sections already apply to a produce-only transport (the
consume-side cases are `n/a`, footnote below the `sqs` table): it reports each case of
`version_gate_sqs` / `version_gate_artemis` as `skip`, with a reason that cites `ADR-0037` and says the
package has no consumer for the binding. The rows belong to packages that ship a consumer.

**`poison_dlq` is required in more runners.** The existing `poison_dlq` section (ADR-0035, 1.6.0) is
required for the runners of the Artemis, SQS and Azure Service Bus packages of Java, .NET and Node, and for
`@babelqueue/bullmq` (ADR-0037 decisions 2 and 3). Each such runner drives the cases through the record
builder its consumer actually uses (`PoisonRecord` / `buildPoisonRecord` or the package's own writer), so a
package cannot pass while its consumer writes a different shape. No case changes.

What stays outside conformance (no broker-less test): the DLQ write itself and ack-after-write against a
live broker, the native mechanisms (SQS `RedrivePolicy`, Azure Service Bus `$DeadLetterQueue`), the bullmq
failed set and `UnrecoverableError`, Laravel `failed_jobs`, and the Node Redis `deadLetterQueue: null`
setting. Each package covers them in its own tests and in the live interop proofs.

### Added in 1.9.0 (ADR-0038, ADR-0039)

Version 1.9.0 locks the OpenTelemetry span shape, the metric set and the non-UUID `trace_id` rule of the R1
OTel plan. It is a MINOR: three new sections and six `traceparent` cases, no existing case or expectation
changes. All three sections have scope `otel` and are inline (`expect` in the manifest, no fixture files);
a package that carries the optional OpenTelemetry module lists `otel` in `bindings` and reports every case.

| Section | Scope | Pins |
| :--- | :--- | :--- |
| `span-shape` (new) | `otel` | ADR-0038 section 4 and 5: the producer span (`send <queue>`, kind `PRODUCER`) and consumer span (`process <queue>`, kind `CONSUMER`) for one message, the attribute map (every listed key exact, an extra `babelqueue.*` key forbidden, other semconv keys allowed; broker `messaging.system` from the `system` option, `babelqueue` when absent or empty; `messaging.operation.type` / `.name`; `messaging.destination.name` only when the queue is known; `messaging.message.id`; `messaging.message.conversation_id`; `messaging.consumer.group.name` only when the option is given; `babelqueue.urn`, `babelqueue.schema_version`, `babelqueue.attempts`), the deprecated keys dual-emitted for one MINOR (`messaging.operation`, `messaging.babelqueue.attempts`), the no-destination name `send` / `process`, and `error.type` presence on a failure (value not asserted). 37 cases. |
| `trace-id` (new) | `otel` | ADR-0038 section 7 and `message-envelope.md` section 5.1: a non-UUID `trace_id` is preserved byte for byte on decode, re-emit and a downstream message, and `make` stores it with only the ADR-0032 ASCII trim; the OTel TraceID mapping (decode a 32-hex UUID with or without hyphens and in any case, hash anything else, including the all-zero value and a value with surrounding ASCII space or a trailing newline) is pinned to the Go reference `otel.TraceIDOf`. 43 cases. |
| `metrics` (new) | `otel` | ADR-0039: the five instruments (name, kind, unit, attribute key set, forbidden high-cardinality attributes), the data points of one successful and one failing consume, a publish, the no-destination and no-meter cases, and the `babelqueue.dlq.messages` trigger rule at the level of the observer event: a successful BabelQueue DLQ write and a successful SDK-initiated native dead-letter count +1 with one attribute set; a failed write, a failed native call, a native no-op (SQS), a broker's own dead-letter and a disabled DLQ count 0. 29 cases. |
| `traceparent` | `otel` | Six new cases (`version-ff-ignored`, `zero-trace-id-ignored`, `zero-parent-id-ignored`, `uppercase-trace-id-ignored`, `uppercase-parent-id-ignored`, `uppercase-flags-ignored`): an invalid header is ignored and behaves like no header. |

Case shapes are described in each section's `description`. Producer (`send`) `span-shape` cases use the placeholders `$produced.meta.id` and `$produced.trace_id`, because a producer generates `meta.id` itself and stamps the active trace's id into `trace_id`, and `$produced.meta.queue` where the case gives no usable queue, because the SDK resolves it; the runner substitutes the produced envelope's values. The five `dead_letter` cases with `observer_called: false` are marked `sdk_test_required`: no event is delivered, so a runner reports them `pass` trivially and only the SDK's own transport or core test enforces the rule. Failure cases assert only that `error.type` is a
present, non-empty string: its value is a language-specific type name (ADR-0038 section 6). The deprecated
transition keys appear in every `span-shape` expectation until the conformance version that follows their
removal.

### Added in 1.13.0 (ADR-0044, ADR-0045)

Version 1.13.0 locks the two spec gaps found by the Rust SDK plan (ACTION_PLAN X-29, X-30). It is a MINOR: no new
section and no schema change; one block pair in `redis_layout`, new `identity_verdict` rows, and one correction
of `pulsar_exhaustion` that a MINOR may make because the old expectation is replaced by the new contract
(listed in `CHANGELOG.md`, "Compatibility"). The wire envelope stays `schema_version: 1`.

| Section / block | Scope | Pins |
| :--- | :--- | :--- |
| `identity_verdict`, 30 new rows (names start `surrogate `) | `core` | ADR-0045 / message-envelope §6.1 / error-handling §7. A body that holds, in ANY JSON string (an object member name or a value, at any depth, in a known member, in `data` or in an unknown member), a surrogate `\uXXXX` escape that is not part of a valid pair is `poison`. **A runner asserts:** the SDK core decoder classifies the row's `body` as `expect` (`poison` = decode fails, `ok` = decodes with a valid identity), and a decoder that substitutes U+FFFD or `?`, passes the body through or reports `ok` fails. Poison rows: a lone high, a lone low, a high then a non-low escape, a high then a literal character, a low then a high, two highs, a lone high after a valid pair, the last high and last low code units, uppercase hex, a lone high after an escaped backslash, a lone high in a nested array, a lone surrogate before or after a valid pair, in a `data` member name, in `job`, in `trace_id`, in `meta.id`, in an unknown top-level member's value and name. `ok` rows (every valid pair is written as escape text, never as the character it decodes to): a valid pair (lower and upper case hex), two pairs in a row, a pair between literal characters, the first and last valid pair, a valid pair in a member name and in `job`, an escaped backslash in front of surrogate-looking text (`"\\ud800"` is six plain characters), the code units just outside the range (`\ud7ff`, `\ue000`) and a raw non-BMP character. Runners that keep an expected-count table update it (97 → 127). The first 92 rows still mirror `kafka_poison`, which is not extended; a Kafka consumer uses the same core decoder. |
| `pulsar_exhaustion`, 2 rows renamed and changed | `pulsar` | ADR-0044 decision 4: the `dead_letter` strategy with dead-lettering off never writes. `poison-dead-letter-strategy-dlq-off-drops` and `unknown-urn-dead-letter-strategy-dlq-off-drops` expect `drop` (they were `dlq` for a writable target, with `outcome_no_writer: drop`); `outcome_no_writer` leaves the section. **A runner asserts** `expect.outcome` for every row as before. The Go, Python and Rust runners change behaviour (see ADR-0044 consequences); the PHP `Dispatcher` and the Java/.NET/Node consumers already dropped. |
| `version_gate_pulsar`, `_artemis`, `_sqs`, `_asb`, 2 rows each changed | `pulsar` / `artemis` / `sqs` / `asb` | ADR-0044 decision 4 amends ADR-0037 decision 1: the `dead_letter` strategy with dead-lettering off never writes the raw record. `dead-letter-dlq-off-write-ok` and `dead-letter-dlq-off-write-fails` now expect `ack` (`pulsar`, `artemis`) or `native` (`sqs`, `asb`) in every SDK, with no `record` and no `outcome_no_writer`; their `dlq_write` input stays and must not matter (a writable target, a failing target: same settle). Names and row counts are unchanged. **A runner asserts** `expect.outcome` as before; Go and Python (Pulsar, Artemis, SQS, ASB runners) change behaviour, the Java/.NET/Node/PHP consumers already settled it so. |
| `redis_layout.dlq_disabled` (zset), `redis_layout.legacy_dlq_disabled` (legacy), 3 cases each | `redis` | ADR-0044 / broker-bindings §1.3 "Max attempts and DLQ off" / error-handling §6.1: the terminal drop with the DLQ off. Cases `dlq-off-{zset,legacy}-handler-failure-at-cap-acks-and-logs-exhausted`, `…-unknown-urn-fail-at-cap-acks-and-logs-unknown-urn`, `…-dead-letter-strategy-acks-and-logs-dead-letter-disabled`. Each case `reserve`s (zset) or seeds (legacy) one message with stored `attempts: 2`, then runs ONE `terminal` step. **A runner:** configures the SDK's real consumer path with dead-lettering OFF (no explicit DLQ queue or key), the SDK's max-tries / max-attempts setting at `max_attempts` (3), a handler for the body's URN that always throws (`trigger: handler_fails`) or no handler for it with strategy `on_unknown_urn` (`trigger: unknown_urn`), lets the consumer settle the reservation, and asserts (a) the reservation is gone (`reserved: []` / `processing: []`, `deadlines: []`), nothing is released or delayed (`ready_count: 0`, zset `delayed: []`), the DLQ was not written (`dlq_count`, `dlq_notify_count`, `other_layout_dlq_count` all 0), and (b) `expect.logged`: it captures the SDK's warning-level records during the step (a capturing logger or observer) and finds EXACTLY ONE whose `reason` equals `expect.logged.reason` (a structured field `reason`, or the substring `reason=<value>`) and which contains the body's `meta.id`, its `trace_id` and the queue name. `reason` is `exhausted`, `unknown_urn` or `dead_letter_disabled` (ADR-0044 decision 2). `fail` and `dead_letter` rows (the ones with `on_unknown_urn`) apply only to an SDK with the strategy option; the Java and .NET Redis consumers apply a fixed `dead_letter`, run that row and report the `fail` row as `skip` citing ADR-0044. Laravel `babelqueue-redis` reports its `handler_fails` and `fail` rows as `skip` citing ADR-0037 (decision 4) and ADR-0044 (`failed_jobs`), runs the `dead_letter` row, and omits `legacy_dlq_disabled` (zset only, ADR-0033). `php-sdk` `RedisTransport` (no consumer) reports every case as `skip` citing ADR-0010/ADR-0033, as for `dlq_key`. A poison body is not covered: Redis dead-letters it in every configuration. Live Redis and `BQ_REQUIRE_REDIS` as for every behavioural block. |

What stays outside conformance (no broker-less test): the drop log of Kafka, RabbitMQ, SQS, Artemis, Pulsar and
Laravel (each SDK locks its warning record, its fields and its bounded retry with its own unit tests), and the
SDK-side encode behaviour for a lone surrogate (ADR-0045 decision 4, a SHOULD).

### Added in 1.14.0 (ADR-0044, ADR-0033)

Version 1.14.0 locks two Redis behaviours that the Go SDK fixed and the other Redis SDKs must match (plan
`2026-12-09-x29-followup-rust-mq`). It is a MINOR: no new section, no schema change; one new block in `redis_layout`
and one new expectation on the existing `pcall_poison` cases. The wire envelope stays `schema_version: 1`.

| Section / block | Scope | Pins |
| :--- | :--- | :--- |
| `redis_layout.pcall_poison`, 14 cases gain `expect.notify: 0` | `redis` | broker-bindings §1.1 / §1.3, ADR-0033 A1: the reserve Lua `LPOP`s `:notify` on the poison branch exactly as on the decodable one, because the popped message consumed its wake-up token whichever way it went. Every `pcall_poison` case seeds `notify: 1`, so the token count after the pop is 0; a poison head must not leave a stray wake-up behind. The old description said the notify handling after a poison pop was "deliberately not pinned"; that sentence is gone. **A runner asserts** the existing `notify` expectation (LLEN of `<key_prefix><queue>:notify`), which it already implements for `reserve` and `migrate`. Existing expectations are untouched. |
| `redis_layout.legacy_retry_delay` (new block, 12 cases) | `redis` | broker-bindings §1.7 "A failed handler: counted and re-armed" and §1.3 "Below the cap", ADR-0044 decision 6: in the legacy `:processing` layout a handler failure (or an unknown URN under `fail`) below the cap is counted (`attempts + 1`) and delayed. The delay is the first of the explicit release delay, the retry backoff and `retry_after` that is greater than 0 (a 0, null or unset step falls through, a zero never wins over a later positive one); the reservation is re-armed in place with the score `floor(now) + delay`. With `retry_after` null or 0 and no other delay the item is released at once, counted. The 12 rows cover each step of the precedence, the zero and null fall-throughs, the `floor(now)` rule, the immediate release (null and 0 lease) and an unknown URN under `fail`. **A runner:** adds the op `retry` (drives the SDK's real consumer path below the cap with the clock pinned to `now`, `max_attempts` 3, `backoff` as a fixed retry delay, `release_delay` as the SDK's explicit failure delay where it has one) and the expectations `processing_json`, `ready_json` and `raw_json` in a `deadlines` entry (bodies compared as parsed JSON: only `attempts` changes). The block applies to an SDK that implements the legacy layout; the rows with a positive `release_delay` are `skip` (citing ADR-0044) in an SDK with no explicit failure delay option (Go), the `on_unknown_urn` row only applies to an SDK with the strategy option. |

Compatibility: every existing expectation other than the 14 added `notify: 0` is untouched. The Go runner passes both
additions on release. A runner built on 1.13.0 that implements `notify` already passes `pcall_poison` once its
SDK consumes the token on the poison branch (the Laravel pop script does); a runner without the `retry` op needs it before it
can claim 1.14.0.

## Results format (ADR-0032)

A conformance run emits one `results.json`, validated by `schema/results.schema.json` (see
`schema/results.example.json`): `sdk`, `version`, `conformance_version`, `generated_at`
(RFC 3339; UTC recommended), `bindings` and `sections` — section → case id → `{"status": "pass" | "fail" | "skip",
"reason"?}`. `bindings` is **every transport/binding the package carries**, derived from its
modules (`otel` when it carries the OpenTelemetry module: the traceparent code and, since 1.9.0, spans and metrics), and it **MUST be complete**: leaving a
carried binding out is not a way to narrow the scope. A real file lists every case of every
in-scope section; `schema/results.example.json` is abbreviated. A `skip` is only for an
individual case of an in-scope section and MUST carry a `reason` that cites the ADR which makes
the case not applicable (`ADR-NNNN`). The schema only checks the *shape*; that the ids match
the manifest is checked by the consumer of the results.

## Release asset and `fetch.sh`

A `v<version>` tag publishes a GitHub release with two assets: the deterministic
`babelqueue-conformance-<version>.tar.gz` (root directory `babelqueue-conformance-<version>/`
holding `CONFORMANCE_VERSION`, `manifest.json`, `schema/`, `fixtures/` and `LICENSE`) and its
`SHA256SUMS`. The tarball is reproducible (sorted entries, fixed mtime, owner 0, `gzip -n`), so
two builds of the same tree have the same sha256.

```bash
./fetch.sh 1.5.0 /tmp/conformance            # download, verify, unpack (dest must be empty)
./fetch.sh --check 1.5.0 tests/conformance   # exit 1 if the vendored copy differs
```

`fetch.sh` needs only `curl`, `tar` and `sha256sum` (or `shasum -a 256`). It refuses an asset
whose checksum does not match, or whose entries escape the single root directory; `--check`
compares with `diff -r`, ignoring `LICENSE` (which is not vendored). It also rejects an asset
that contains a symlink, hardlink or special file. The checksum gives **integrity, not
authenticity**: `SHA256SUMS` is published beside the asset, so it detects corruption, not a
release whose asset and `SHA256SUMS` were both replaced; a consumer that needs authenticity
pins the expected hash (or the exact tag) itself. Set
`BQ_CONFORMANCE_BASE_URL` to read the assets from another location (a `file://` URL or a local
mirror) instead of the GitHub release; the default is
`https://github.com/BabelQueue/conformance/releases/download/v<version>`.

## Running it in an SDK

Each SDK ships a conformance test that loads `manifest.json` + `fixtures/` from its
vendored `tests/conformance/` copy and runs the **envelope** checks above:

- PHP: `vendor/bin/phpunit` (the `ConformanceTest`).
- Python: `python -m unittest` / `pytest` (`test_conformance.py`).

The **`sqs`** block is run by each SDK's SQS transport against the same vendored
manifest — **wired + green in all six**:

| SDK | Test | Reads | `attribute_projection` | `attempts_reconciliation` |
| :--- | :--- | :--- | :---: | :---: |
| Go | `babelqueue-go/sqs` `TestSqsConformance` | core's `testdata/conformance/` | ✅ | ✅ |
| Python | `babelqueue-python` `test_sqs_conformance.py` | `tests/conformance/` | ✅ | ✅ |
| Node | `@babelqueue/sqs` `sqs-conformance.test.ts` | `test/conformance/` | ✅ | ✅ |
| Java | `babelqueue-java-sqs` `SqsConformanceTest` | `src/test/resources/conformance/` | ✅ | ✅ |
| .NET | `babelqueue-dotnet-sqs` `SqsConformanceTests` | copied `conformance/` | ✅ | ✅ |
| PHP | `php-sdk` `SqsConformanceTest` | `tests/conformance/` | ✅ | n/a¹ |

¹ `php-sdk`'s `SqsTransport` is produce-only; the consume-side reconciliation lives in
the Laravel `babelqueue-sqs` driver, which surfaces the broker's native count (exempt per
the block's note). The three standalone transport repos (node-adapters, `babelqueue-java-sqs`,
`babelqueue-dotnet-sqs`) vendor their own copy via `sync.sh` (added to its targets).

## Suite version history

- **1.14.0** — ADR-0044 / ADR-0043 follow-up (plan `2026-12-09-x29-followup-rust-mq`). Pins the notify token a poison
  pop consumes (`redis_layout.pcall_poison`: 14 cases gain `notify: 0`) and adds the block `redis_layout.legacy_retry_delay`
  (12 cases; the `retry` op and the `processing_json` / `ready_json` / `raw_json` expectations): in the legacy layout a handler failure
  below the cap is counted and re-armed with the first of release delay, backoff and `retry_after` that is greater than 0, or
  released at once when none is. No section, schema or envelope change.
- **1.13.0** — ADR-0044 (DLQ-disabled fate, X-29) and ADR-0045 (a lone surrogate escape is poison, X-30).
  Adds the blocks `redis_layout.dlq_disabled` and `legacy_dlq_disabled` (3 cases each; the `terminal` op and the
  `logged` expectation: with the DLQ off an exhausted handler, an unknown URN under `fail` and the `dead_letter`
  strategy are acked, nothing is written or retried, and exactly one warning with the expected `reason` is
  logged), and 30 `identity_verdict` rows for the lone-surrogate rule. Corrects two `pulsar_exhaustion` rows
  (the `dead_letter` strategy with dead-lettering off is a `drop`; the rows are renamed and `outcome_no_writer`
  leaves the section) and the eight `version_gate_*` `dead_letter`-with-off rows (now `ack` / `native`, no `outcome_no_writer`). No new section; `fetch.sh`, `sync.sh` and `schema/` (except the example's version and
  two example entries) are untouched. See `CHANGELOG.md`.

- **1.12.0** — error-handling.md §7 / message-envelope.md §8 rule 2 (Rust SDK QA, scenario S5).
  Corrects the `redis_layout.processing_sweep` case `sweep-runs-before-every-reserve`: its body had no `meta`, so a
  consumer that applies the contract's version gate at reservation reports it as `poison`, not `delivered`; the body now
  carries a valid `meta` (`schema_version: 1`), still in deliberately non-canonical form (the only existing expectation
  that changes, and it changes because it contradicted the contract). Adds four `redis_layout.reserve` cases
  (`schema-version-2-is-poison`, `schema-version-missing-is-poison`, `schema-version-null-is-poison`,
  `meta-missing-is-poison`): a zset reservation of a body whose `meta.schema_version` is not `1` is `poison`, which
  Redis dead-letters in every configuration. Also adds the blocks `redis_layout.dlq_key` and `legacy_dlq_key` (three + two cases, ADR-0043): the
  default Redis DLQ is an ordinary queue `<queue>.dlq` written with its queue's layout (zset
  `<key_prefix><queue>.dlq` + `:notify`, legacy the bare list); the `dead_letter` op gains an optional `reason` and
  works in the zset layout, and `expect` gains the optional counts `dlq_notify_count` and `other_layout_dlq_count`.
  No new section; `fetch.sh`, `sync.sh` and `schema/` (except the example's version) are untouched. See `CHANGELOG.md`.

- **1.11.0** — ADR-0040, R2-E4.
  Opens the producer-language tag: `meta.lang` and `dead_letter.lang` in `schema/message-envelope.schema.json` are
  now `^[a-z][a-z0-9-]*$` instead of the six-value enum (the schema is byte-identical to
  `.ssot/contracts/message-envelope.schema.json`). Adds the roundtrip case `malformed-lang` (`meta.lang: "Rust 1"`,
  `producer_schema_valid: false`, decoded and re-emitted unchanged). Corrects one existing expectation: `unknown-lang`
  (`"cobol"`) now matches the pattern, so its `producer_schema_valid: false` flag is removed (the flag contradicted the
  contract once the enum was opened). No other case changed; `fetch.sh`, `sync.sh` and `schema/results.schema.json` are
  untouched. See `CHANGELOG.md`.

- **1.10.0** — ADR-0024, K-17.
  Adds the `core`-scoped section `payload_schema_keywords` (66 cases): union `type` arrays, numeric equality in
  `const` / `enum` (recursive; `1` = `1.0` = `1e0`, `true` is not `1`), the one-warning-per-unsupported-keyword
  registration rule with the annotation exceptions, and `maxLength` in code points. Additive: no v1.9.0 case or
  expectation changed; `fetch.sh`, `sync.sh` and `schema/results.schema.json` are untouched. An SDK whose payload
  validator has not implemented these rules fails the new section until its parity phase lands. See `CHANGELOG.md`.

- **1.9.0** — ADR-0038, ADR-0039.
  Adds the `otel`-scoped sections `span-shape` (the producer and consumer span name, kind and exact attribute
  map, with the deprecated transition keys), `trace-id` (the non-UUID `trace_id` rule and the OTel TraceID
  mapping) and `metrics` (the five instruments, their data points and the `babelqueue.dlq.messages` trigger
  rule), plus six `traceparent` cases for the finer W3C validity rules. Additive: no v1.8.0 case or expectation changed;
  `fetch.sh` and `schema/results.schema.json` are untouched. An SDK that has not implemented ADR-0038 /
  ADR-0039 fails the new sections until its parity phase lands. See `CHANGELOG.md`.

- **1.8.0** — ADR-0037.
  Adds the sections `version_gate_pulsar`, `version_gate_artemis`, `version_gate_sqs` and `version_gate_asb` (one scope
  each: the version-gate settle rule, `ack` | `dlq_raw` | `unsettled` | `native`, with byte-for-byte raw records) and makes `poison_dlq`
  required for the Artemis, SQS and Azure Service Bus packages of Java, .NET and Node and for
  `@babelqueue/bullmq`. Additive: no v1.7.0 case or expectation changed; `fetch.sh` is untouched. An SDK that
  has not implemented ADR-0037 fails the new section until its parity phase lands. See `CHANGELOG.md`.

- **1.7.0** — ADR-0036.
  Adds the sections `identity_verdict` (`core`: every `kafka_poison` body, `no_identity` mapped to `poison`)
  and `pulsar_exhaustion` (`pulsar`: the max-attempts settle decision, `retry` | `dlq` | `drop`). Additive:
  no v1.6.0 case or expectation changed; `fetch.sh` is untouched. An SDK that has not implemented ADR-0036
  fails the new sections until its parity phase lands. See `CHANGELOG.md`.

- **1.6.0** — ADR-0033, ADR-0034, ADR-0035.
  Adds the sections `redis_delay` (`redis`), `kafka_poison` (`kafka`), `retry_backoff` (`core`) and `poison_dlq` (`core`, ADR-0035; plus four `redis_layout.pcall_poison` `encode-fails-*` cases); the `backoff` blocks
  `topic_names`, `retry_attempt_tier` and `default_tiers`; and the `redis_layout`
  behavioural blocks `delayed_score`, `migrate`, `reserve`, `pcall_poison`, `release`,
  `processing_sweep`, `processing_token`, `late_ack`, `identical_copies`, `retry_after_null`,
  `lrem_count`, `malformed_member`, `orphan`, `legacy_release_gate` and `legacy_dlq_gate`, with the runner contract (`BQ_REQUIRE_REDIS`).
  Corrects `backoff.retry_republish` to the §6.5 attempt-to-tier rule (the key stays; the earlier
  `release_delay_ms` expectation contradicted §6.5). Otherwise additive: no other v1.5.0 case expectation changed. Vendored copies may be red on the new cases
  until each SDK implements ADR-0033 / ADR-0034. See `CHANGELOG.md`.

- **1.5.0** — ADR-0032.
  Adds the sections `trim`, `job_type` (scope `core`), `traceparent` (`otel`), `delay` (`sqs`),
  `backoff` (`kafka`) and `redis_layout` (`redis`); the top-level `conformance_version`,
  `sections` (section → scope) and `exceptions` keys of `manifest.json`; the results format
  (`schema/results.schema.json`, `schema/results.example.json`); and the release asset
  (`babelqueue-conformance-<version>.tar.gz` + `SHA256SUMS`) with `fetch.sh`. Additive: no
  existing case, fixture or schema changed, and a runner may ignore a section newer than the version it pins.
  Vendored copies may be red on the new cases until each SDK implements ADR-0032.

- **1.4.0** — ADR-0031.
  Adds the blocks `extension_write` and `encode_reject`; the `forbidden_keys` cases
  `forbidden-key-job-and-urn` and `forbidden-key-job-nonascii-space-and-urn`; the `roundtrip`
  cases `meta-ext-vendor-roundtrip`, `urn-only-roundtrip` and `blank-ascii-job-urn-fallback`;
  the `roundtrip` case `dead-letter-roundtrip` (a DLQ move keeps unknown keys); and the
  optional case fields `expect_preserved` (on `forbidden_keys`),
  `expect_absent_after_reencode`, `apply_dead_letter` and `expect_dead_letter` (on `roundtrip`). Additive: no existing case, fixture or
  schema changed, and a case without the new fields behaves as before. Vendored copies may
  be red on the new cases until each SDK implements ADR-0031.
- **1.3.0** — adds the `cases` entries `invalid-wrong-case-job` (a `JOB` key is not `job`: the
  message has no identity) and `duplicate-keys-last-wins` (repeated `job` / `data` keys: last
  wins, never merged), and the `roundtrip` case `wrong-case-keys-roundtrip` (wrongly cased
  keys are unknown keys and survive re-emit). Additive: no existing case, block, fixture or
  schema changed; the Go core was the only one that needed a decode change.
- **1.2.0** — adds the `asb` `schema_version_gate` case `{"value": 1.0, "value_type": "float",
  "expect": "reject"}` (a floating-point `1.0` is not integral `1`) and the optional `value_type`
  case key; adds `{"value": null, "expect": "decode"}` to the `asb`, `kafka` and `artemis` gates (a
  present-but-null property / header is treated as absent); removes the "unspecified and not tested" note. Additive: no existing case, block,
  fixture or schema changed.
- **1.1.0** — adds `schema_version_gate` to the `sqs`, `asb`, `kafka`, `artemis` and `pulsar`
  blocks (additive; no existing block, fixture or schema changed).
- **1.0.0** — initial tagged suite.

## Keeping copies in sync

`conformance/` is the source of truth. Run `./sync.sh` to copy `schema/`,
`fixtures/`, `manifest.json` and `CONFORMANCE_VERSION` into each sibling SDK's vendored directory (paths
differ per SDK — Go `testdata/`, Java `src/test/resources/`, the rest
`tests/conformance/`).

Drift is guarded automatically:

- **`./sync.sh --check`** — diffs every vendored copy against the canonical suite
  and exits non-zero on drift (the local counterpart to the CI guard). Run it
  before committing fixture changes.
- **Each SDK's CI** has a `conformance` job that shallow-clones this repo **at the release
  tag it pins** (`git clone --depth 1 --branch vX.Y.Z …`) and diffs its vendored copy against that
  tag's `CONFORMANCE_VERSION`/`manifest.json`/`fixtures/`/`schema/` — so a stale or hand-edited
  copy turns the SDK's build red, and unreleased changes on `main` never break an SDK's CI.
- **This repo's CI** validates the canonical suite itself (every fixture/schema is
  valid JSON, `manifest.schema_version` is 1, and every case's `file` exists with
  the right `expect`/`reason` block). It also checks `CONFORMANCE_VERSION` is SemVer and
  cross-checks the behaviour blocks against a reference Draft-07 validator (Python
  `jsonschema`): roundtrip/forbidden-key fixtures pass the envelope schema (except
  `producer_schema_valid: false`), `data-array-rejected` fails it, every pointer exists
  in its fixture, and the `payload_schema_unicode` verdicts match.
  `payload_schema_keywords` is outside that cross-check: its verdicts are the subset's, not Draft-07's
  (see its section above); the SDK runners are its oracle.

So, to release a suite change: edit fixtures here → bump `CONFORMANCE_VERSION` → commit, push
and tag `vX.Y.Z` → `./sync.sh` → in each SDK, commit the vendored copy together with the
`--branch vX.Y.Z` bump in its `ci.yml`. CI catches a copy that disagrees with its pinned tag (re-vendored
without the pin bump, or the reverse); an SDK left behind on both the old copy and the old pin
stays green, so run `./sync.sh --check` here to find it.
