# API & Communication Fundamentals: CORS, Serialization & Protocol Buffers, Fan-out / Fan-in — System Design Notes

> Goal: fill the communication-layer gaps that come up repeatedly in design interviews — how browsers enforce cross-origin access (CORS), how data is encoded on the wire (JSON, Protobuf, Avro and friends) and how schemas evolve safely, and how to design fan-out and fan-in (scatter-gather) interactions without destroying tail latency.
>
> Progression: **Part A: CORS (same-origin policy → simple vs preflighted requests → headers → credentials → caching → security misconceptions → patterns) → Part B: Serialization (why it matters → text vs binary formats → Protocol Buffers deep dive → Avro, Thrift & others → schema evolution → choosing a format) → Part C: Fan-out & Fan-in (definitions → patterns → tail latency math → techniques → messaging fan-out/fan-in → examples) → Interview Q&A**
>
> Related notes: `http-versions-system-design-notes.md`, `api-gateway-rate-limiting-api-design-notes.md`, `message-queues-event-streaming-notes.md`, `resilience-patterns-system-design-notes.md`, `web-authentication-cookies-sessions-jwt-paseto-notes.md`.

---

# Part A — CORS (Cross-Origin Resource Sharing)

## 1. The Same-Origin Policy (SOP)

An **origin** = **scheme + host + port**.
| URL | Same origin as `https://app.example.com`? |
|---|---|
| `https://app.example.com/page` | ✅ Same |
| `http://app.example.com` | ❌ Different scheme |
| `https://api.example.com` | ❌ Different host (subdomain counts) |
| `https://app.example.com:8443` | ❌ Different port |

**Same-origin policy:** browser JavaScript from one origin **cannot read responses** from another origin by default. This protects users: a malicious site you visit can't use your logged-in cookies to read your bank data via `fetch`.

> SOP restricts **reading responses** in browsers. It does not stop the request from being sent in many cases (that's why CSRF exists), and it doesn't apply to non-browser clients (curl, servers, mobile apps).

**CORS** is the standard mechanism by which a **server opts in** to letting specific other origins read its responses.

---

## 2. Simple Requests vs Preflighted Requests

### Simple requests (no preflight)
A request is "simple" if all of these hold:
- Method: `GET`, `HEAD` or `POST`.
- Only CORS-safelisted headers (e.g., `Accept`, `Accept-Language`, `Content-Language`, `Content-Type` with limited values).
- `Content-Type` is one of `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`.

```
Browser → GET https://api.example.com/v1/products
          Origin: https://app.example.com
Server  ← 200 OK
          Access-Control-Allow-Origin: https://app.example.com
          Vary: Origin
Browser: origin matches → JS can read the response
```
If the header is missing or doesn't match, the request **still reached the server** (side effects happened) but the browser **hides the response** from JavaScript.

### Preflighted requests
Anything else (e.g., `PUT`, `PATCH`, `DELETE`, `QUERY`, `Content-Type: application/json`, custom headers like `Authorization` or `X-Request-Id`) triggers a **preflight** `OPTIONS` request first:
```
1. Browser → OPTIONS https://api.example.com/v1/orders/42
             Origin: https://app.example.com
             Access-Control-Request-Method: PATCH
             Access-Control-Request-Headers: authorization, content-type

2. Server  ← 204 No Content
             Access-Control-Allow-Origin: https://app.example.com
             Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
             Access-Control-Allow-Headers: authorization, content-type
             Access-Control-Max-Age: 600
             Vary: Origin

3. Browser → PATCH (actual request) with Origin header
4. Server  ← 200 + Access-Control-Allow-Origin: https://app.example.com
```
**Why preflight exists:** to protect legacy servers that never expected cross-origin `PUT`/`DELETE`/JSON requests from browsers — the server must explicitly agree before the browser sends them.

---

## 3. CORS Headers

### Response headers (server → browser)
| Header | Purpose |
|---|---|
| `Access-Control-Allow-Origin` | Allowed origin: a single exact origin or `*` (any origin, **not allowed with credentials**) |
| `Access-Control-Allow-Methods` | Methods allowed (preflight) |
| `Access-Control-Allow-Headers` | Request headers allowed (preflight) |
| `Access-Control-Allow-Credentials: true` | Allow cookies/HTTP auth/TLS client certs; requires an explicit origin (not `*`) |
| `Access-Control-Expose-Headers` | Response headers JS may read beyond safelisted ones (e.g., `ETag`, `RateLimit`, `Location`, `X-Request-Id`) |
| `Access-Control-Max-Age` | How long the browser may cache the preflight result (seconds; browsers cap it) |
| `Vary: Origin` | **Required when the allowed origin varies per request** so CDNs/caches don't serve one origin's CORS headers to another |

### Request headers (browser → server)
| Header | Purpose |
|---|---|
| `Origin` | Requesting origin (set by browser; can't be forged by page JS) |
| `Access-Control-Request-Method` | Method of the intended request (preflight) |
| `Access-Control-Request-Headers` | Headers of the intended request (preflight) |

---

## 4. Credentials (cookies) and CORS

```javascript
fetch("https://api.example.com/v1/me", { credentials: "include" });
```
Requirements for the browser to expose the response:
- `Access-Control-Allow-Origin: https://app.example.com` (exact, not `*`)
- `Access-Control-Allow-Credentials: true`
- Cookies must also pass **SameSite** rules: cross-site requests only carry cookies with `SameSite=None; Secure`.

**Design implication:** cross-origin cookie authentication is fragile (SameSite, third-party cookie restrictions). Prefer:
- Serving the SPA and API from the **same origin** (e.g., `app.example.com/api` via reverse proxy or BFF) → no CORS at all.
- Or token-based auth in the `Authorization` header (preflight needed, but no cookie issues).

---

## 5. Common CORS Misconfigurations (security)

| Misconfiguration | Risk | Fix |
|---|---|---|
| **Reflecting any `Origin`** back in `Access-Control-Allow-Origin` with credentials allowed | Any website can read authenticated user data | Strict allow-list of exact origins |
| Allowing `null` origin | Sandboxed iframes/local files get access | Never allow `null` |
| Weak origin matching (`endsWith("example.com")` matches `evilexample.com`; regex mistakes) | Attacker-controlled domains allowed | Exact matching against configured list |
| Trusting all subdomains | A compromised/abandoned subdomain (subdomain takeover) gains access | Explicit list; monitor DNS |
| `*` on internal/sensitive APIs without credentials | Data readable by any site if API relies on network location (e.g., intranet) | Authenticate; don't rely on network position |
| Missing `Vary: Origin` | CDN caches one origin's headers → breaks or leaks across origins | Always add when varying |

### CORS is not an authorization mechanism
- CORS only governs **browser JavaScript reading responses**. Attackers can call your API directly with curl.
- Servers must still authenticate and authorize every request.
- CORS doesn't prevent **CSRF** for simple requests (they're sent anyway) → use SameSite cookies, CSRF tokens, and require non-simple requests (JSON + custom headers) for state changes.

---

## 6. CORS in Architecture

| Decision | Guidance |
|---|---|
| Where to implement | Centrally at the **API gateway/edge** (consistent policies) or framework middleware (ASP.NET Core `AddCors`, Spring `@CrossOrigin`/CorsConfiguration) — not ad hoc per endpoint |
| Preflight performance | Each preflight adds a round trip; cache with `Access-Control-Max-Age`; avoid unnecessary custom headers; same-origin designs avoid it entirely |
| CDN caching | `Vary: Origin`; cache preflight responses carefully |
| Multiple frontends | Configuration-driven allow-list per environment (prod vs staging origins) |
| Public APIs (no cookies) | `Access-Control-Allow-Origin: *` acceptable for truly public data with token auth in headers |
| Private Network Access | Browsers are adding protections for public websites calling private/local network addresses (extra preflight checks) — relevant for intranet/device APIs |

---

# Part B — Serialization & Protocol Buffers

## 7. Why Serialization Matters

**Serialization** converts in-memory objects into bytes for storage or transmission; deserialization reverses it. It affects:
| Concern | Impact |
|---|---|
| **Payload size** | Bandwidth, egress cost, latency on mobile networks |
| CPU time | Encoding/decoding cost at high QPS (JSON parsing can dominate CPU in busy services) |
| **Schema evolution** | Whether old and new versions of services can talk during rolling deploys |
| Interoperability | Cross-language support |
| Debuggability | Human readability |
| Security | Unsafe deserialization vulnerabilities (polymorphic type handling, Java native serialization, `BinaryFormatter` in .NET) |

---

## 8. Formats Overview

| Format | Type | Schema | Pros | Cons | Typical use |
|---|---|---|---|---|---|
| **JSON** | Text | Optional (JSON Schema, OpenAPI) | Human-readable, universal, browser-native | Verbose, slower parsing, no native binary/int64/date types, field names repeated | Public REST APIs, configs, web |
| XML | Text | XSD | Mature tooling, namespaces | Very verbose, slow | SOAP, legacy enterprise, HL7 v3/CDA documents |
| **Protocol Buffers** | Binary | **Required** (`.proto`) | Compact, fast, strongly typed, code generation, excellent backward/forward compatibility | Not human-readable; needs schema to decode | gRPC, internal service communication, storage, events |
| **Avro** | Binary | Required (JSON-defined schema) | Very compact (no field tags), schema resolution between writer/reader schemas, great for big data | Reader needs writer schema (schema registry) | Kafka events, Hadoop/data lakes |
| Thrift | Binary | Required (IDL) | RPC framework + serialization (Meta) | Smaller ecosystem today | Legacy Meta-style RPC |
| MessagePack | Binary | None | Compact JSON-like, schemaless | No schema evolution help | Caches, Redis values, real-time apps |
| CBOR | Binary | Optional (CDDL) | IETF standard, compact, used in WebAuthn/COSE | Less common in web APIs | IoT, security protocols |
| FlatBuffers / Cap'n Proto | Binary | Required | **Zero-copy** reads (access fields without parsing) | More complex APIs | Games, mobile, latency-critical paths |
| Parquet / ORC | Columnar files | Embedded | Analytics-optimized, compressed | Not for messages | Data lakes, warehouses |

### Rough comparison (illustrative)
For a typical small record, binary formats are often **2–10× smaller** than JSON and faster to encode/decode; gzip/brotli narrows the size gap for JSON over HTTP but adds CPU. Always benchmark with your own payloads.

---

## 9. Protocol Buffers Deep Dive

### Schema
```proto
syntax = "proto3";
package healthcare.scheduling.v1;

import "google/protobuf/timestamp.proto";

message Appointment {
  string appointment_id = 1;
  string patient_id     = 2;
  string clinician_id   = 3;
  google.protobuf.Timestamp start_time = 4;
  int32  duration_minutes = 5;
  AppointmentStatus status = 6;
  repeated string tags = 7;
  optional string notes = 8;          // explicit presence tracking
  oneof location {
    string clinic_id = 9;
    string video_link = 10;
  }
  reserved 11, 12;                    // numbers of removed fields — never reuse
  reserved "room_number";
}

enum AppointmentStatus {
  APPOINTMENT_STATUS_UNSPECIFIED = 0; // zero value must exist and mean "unknown"
  APPOINTMENT_STATUS_BOOKED = 1;
  APPOINTMENT_STATUS_CANCELLED = 2;
}

service SchedulingService {
  rpc GetAppointment(GetAppointmentRequest) returns (Appointment);
  rpc WatchAppointments(WatchRequest) returns (stream AppointmentEvent);
}
```

### Wire format (how it's compact)
Each field is encoded as **tag + value**, where tag = `(field_number << 3) | wire_type`.
| Wire type | Used for |
|---|---|
| 0 — **VARINT** | int32/64, uint, bool, enum (variable-length: small numbers use 1 byte) |
| 1 — I64 | fixed64, sfixed64, double |
| 2 — **LEN** | string, bytes, embedded messages, packed repeated fields |
| 5 — I32 | fixed32, sfixed32, float |
(3/4 were deprecated groups.)

Key encoding facts:
- **Field names are not on the wire** — only field numbers → small payloads, and renaming fields is wire-compatible.
- **Varints**: 7 bits per byte with a continuation bit; `150` encodes in 2 bytes.
- Negative numbers in `int32/int64` take 10 bytes → use **`sint32/sint64` (ZigZag encoding)** for frequently negative values.
- Default/zero values in proto3 are **not serialized** (absent = default) → use `optional` or wrapper types when you must distinguish "not set" from zero/empty.
- Field numbers 1–15 take one byte for the tag → assign them to frequent fields.
- **Unknown fields are preserved** when parsing and re-serializing (newer proto3 runtimes) → intermediaries don't drop data they don't understand.

### Schema evolution rules (critical for rolling deploys)
| Safe | Unsafe |
|---|---|
| Add new fields with new numbers | **Reusing a field number** for a different meaning |
| Remove fields (mark number and name `reserved`) | Changing a field's type incompatibly (e.g., string ↔ int32) |
| Rename fields (wire-compatible; breaks JSON mapping & generated code names) | Changing field numbers |
| Add enum values (old readers see unknown values → handle UNSPECIFIED/unknown) | Removing enum values still in use; making zero value meaningful |
| Change `int32` ↔ `int64`/`uint32` (compatible with truncation risks) | Moving fields into/out of `oneof` carelessly |
- **Backward compatibility:** new code reads old data. **Forward compatibility:** old code reads new data (unknown fields ignored/preserved).
- Enforce in CI with **`buf breaking`** checks and linting (`buf lint`).

### Protobuf + gRPC
- gRPC uses Protobuf over **HTTP/2** with streaming (unary, server, client, bidirectional), deadlines and status codes.
- Browsers: gRPC-Web via proxy, or Connect protocol; or JSON transcoding (gRPC ↔ REST/JSON at a gateway, e.g., Envoy, ASP.NET Core gRPC JSON transcoding).
- **Well-known types**: `Timestamp`, `Duration`, `Struct`, `Any`, wrappers (`StringValue` etc.), `FieldMask` (partial updates).

### Protobuf pitfalls
| Pitfall | Fix |
|---|---|
| Can't tell "unset" from default in proto3 | `optional` fields or wrapper types |
| Huge messages (default limits ~4 MB in many gRPC implementations) | Streaming, pagination, object storage references |
| Using `Any`/`Struct` everywhere | Loses type safety; prefer explicit messages |
| Breaking changes slip through | `buf breaking` in CI, schema registry for events |
| Debugging binary payloads | `protoc --decode`, grpcurl, server reflection, logging JSON representations |

---

## 10. Avro (for event streams) vs Protobuf

| Aspect | Avro | Protobuf |
|---|---|---|
| Field identification | **No tags on the wire** — reader uses writer's schema to decode | Field numbers on the wire |
| Size | Slightly smaller | Very small |
| Schema needed to read | **Writer schema required** (schema registry provides it via schema ID in message header) | Readable with reader's schema alone (unknown fields skipped) |
| Evolution | Schema resolution rules (defaults for new fields, aliases for renames) | Field numbering rules |
| Dynamic typing | Generic records without code generation (good for data pipelines) | Mostly code-generated |
| Ecosystem | Kafka (Confluent), Hadoop, Spark, data lakes | gRPC, Google ecosystem, microservices |

**Schema registries** (Confluent, Apicurio, AWS Glue, Azure Schema Registry) store versions and enforce **compatibility modes** (backward, forward, full, transitive) at publish time.

---

## 11. Choosing a Format

| Situation | Choice |
|---|---|
| Public REST API, browsers, partners | **JSON** (OpenAPI), optionally with compression |
| Internal service-to-service, low latency, polyglot | **Protobuf + gRPC** |
| Kafka/event streaming, data pipelines | **Avro** or Protobuf with a schema registry |
| Analytics storage | Parquet/ORC |
| Ultra-low-latency reads (games, mobile) | FlatBuffers/Cap'n Proto |
| Cache values | Protobuf/MessagePack (compact), versioned keys |
| Healthcare interoperability | FHIR JSON/XML (standards dictate), HL7 v2 pipe-delimited messages |

### Serialization security
- Never deserialize untrusted data with formats/libraries that instantiate arbitrary types (Java native serialization, .NET `BinaryFormatter` (removed in modern .NET), polymorphic JSON with type metadata).
- Enforce size limits, depth limits and schema validation.
- Validate after deserialization (types ≠ business validity).

---

# Part C — Fan-out & Fan-in

## 12. Definitions

| Term | Meaning |
|---|---|
| **Fan-out** | One request/event triggers **many** downstream operations (calls, messages, writes) |
| **Fan-in** | Results from **many** sources are **collected and combined** into one result |
| **Scatter-gather** | Fan-out a request to many workers/shards in parallel, then fan-in (gather) and merge their responses |
| Fan-out on write vs on read | Precompute results for consumers at write time vs assemble at read time (news feed) |

```
                 ┌──► Service A ──┐
Request ──► Aggregator ──► Service B ──┼──► merge ──► Response
   (fan-out)     └──► Service C ──┘   (fan-in)
```

---

## 13. Fan-out Patterns

| Pattern | Example | Notes |
|---|---|---|
| **Request fan-out (synchronous)** | Product page calls pricing, inventory, reviews, recommendations in parallel | Latency = slowest call; timeouts and partial results essential |
| **Shard scatter-gather** | Search query sent to 100 index shards; top-k merged | Classic search/database pattern (also cross-shard queries) |
| **Message fan-out (async pub/sub)** | `OrderPlaced` → billing, email, analytics, search indexer | Each consumer independent queue/consumer group |
| **Fan-out on write** | Post → inserted into followers' timelines | Write amplification; hybrid for celebrities |
| Notification fan-out | Alert → push, SMS, email to many users | Rate limiting, batching, provider limits |
| **Parallel batch work (map)** | Split a large job into tasks processed by many workers | Queue + workers; MapReduce/Spark |

## 14. Fan-in Patterns

| Pattern | Example | Notes |
|---|---|---|
| **Aggregator / API composition** | BFF merges responses from several services | Handle partial failures, ordering, deduplication |
| **Scatter-gather merge** | Merge sorted top-k from shards (k-way merge) | Use per-shard limits, global ranking |
| **Reduce** | Sum counts from many workers (MapReduce reduce phase) | Commutative/associative operations parallelize well |
| **Workflow join (fan-out/fan-in orchestration)** | Durable Functions / Step Functions parallel branches, then join | Wait for all or N of M; timeouts per branch |
| Event aggregation | Combine events from many sources into one stream (log aggregation) | Ordering per key, backpressure |
| Barrier/countdown | Proceed when all N parts complete (multipart upload complete, batch done) | Track completion state durably |

---

## 15. The Tail Latency Problem

When a request fans out to N backends in parallel, response time = **slowest** backend.
```
P(request is slow) = 1 − (1 − p)^N         p = probability a single call is slow
p = 1% (p99 latency), N = 1   → 1% slow
                      N = 10  → ~9.6% slow
                      N = 100 → ~63% slow
```
**At high fan-out, the backends' p99 becomes the user's median.** (Dean & Barroso, "The Tail at Scale".)

### Techniques to control fan-out/fan-in latency and cost
| Technique | How |
|---|---|
| **Parallelize** independent calls | Async/await `Task.WhenAll`, CompletableFuture, goroutines — never call sequentially if independent |
| **Per-call timeouts within an overall deadline** | Propagate deadlines; cancel outstanding calls when the deadline passes or enough results arrive |
| **Partial results / graceful degradation** | Return the page without reviews if the reviews service is slow; search results from 98 of 100 shards with a "partial" flag |
| **Hedged requests** | Send a backup request to another replica after ~p95 delay (idempotent reads) |
| Tied requests | Send to two replicas; first to start cancels the other |
| Reduce N | Fewer, larger shards for latency-sensitive paths; denormalize to avoid calls; caching aggregated results |
| **Bounded concurrency** | Limit parallel calls per request and globally (semaphores) to avoid overload amplification |
| Batching | Combine many small calls into one batch call (`GetUsers(ids[])`), DataLoader pattern (GraphQL N+1 fix) |
| Two-phase aggregation | Pre-aggregate at intermediate levels (tree fan-in) to reduce coordinator load |
| Caching per-source responses | Avoid repeated fan-out for hot keys |
| Load-aware routing | Send to least-loaded/fastest replicas (EWMA, P2C) |
| Bulkheads | Separate pools per downstream so one slow dependency doesn't stall others |

### Overload amplification
- Fan-out multiplies load: 10K requests/s × 20 calls = 200K internal calls/s.
- **Retries multiply further** → retry budgets, single retry layer.
- Fan-out under overload should **shed work early** (reject at the aggregator) rather than amplify.

---

## 16. Async Fan-out / Fan-in with Messaging

### Fan-out via pub/sub
```
Producer → topic "OrderPlaced"
              ├─► consumer group: billing
              ├─► consumer group: notifications
              └─► consumer group: analytics
```
- Each consumer scales and fails independently; producer unaware of consumers.
- Ordering per key (partition by order ID); idempotent consumers.

### Fan-out/fan-in of work (map-reduce style)
```
Coordinator splits job (e.g., generate 10,000 patient statements)
   → enqueue 10,000 tasks (each idempotent, with job_id)
   → workers process in parallel, write results + mark task done (DB/state store)
   → completion tracking: counter or "remaining tasks" (atomic decrement)
   → when remaining = 0 → fan-in step (merge/zip/notify) triggered exactly once (conditional update)
```
| Concern | Design |
|---|---|
| Completion detection | Atomic counters with conditional "finalize once" update, or workflow engine join |
| Failures | Retries, DLQ for poison tasks, job-level status with partial failure reporting |
| Stragglers | Speculative re-execution of slow tasks (MapReduce backup tasks) |
| Exactly-once fan-in | Idempotent finalize (`UPDATE jobs SET status='DONE' WHERE id=? AND status='RUNNING'`) |
| Tools | Durable Functions fan-out/fan-in, AWS Step Functions Map state, Temporal, Spark/Flink, Celery chords |

---

## 17. Worked Examples

### A. Product page aggregator (sync fan-out/fan-in)
```
GET /product/42 → BFF (deadline 300 ms)
  parallel: catalog (required), price (required), inventory (required, 100 ms timeout → "check availability"),
            reviews (optional, 150 ms → omit), recommendations (optional, 150 ms → popular items fallback)
  fan-in: compose response; required failures → error; optional failures → degraded sections; cache fragments
```

### B. Search across 64 shards (scatter-gather)
```
Query → coordinator → 64 shards in parallel (each returns top 20 with scores)
  per-shard timeout 80 ms; hedge to replica after p95 (40 ms)
  merge 64 × 20 → global top 20; if < 60 shards responded by deadline → return partial with flag
  cache popular queries; route to least-loaded replicas
```

### C. Notification fan-out (async)
```
Event: "Clinic closed tomorrow" for 50,000 patients
  → split into batches of 500 → queue → workers send via SMS/email providers
  rate limits per provider, retries with backoff, DLQ, per-patient dedupe (idempotency key), consent checks
  fan-in: job progress dashboard (sent/failed counts), completion event when all batches done
```

---

## 18. Interview Usage

### Phrases to have ready
- "CORS only controls whether browser JavaScript can read a cross-origin response; the server still authenticates and authorizes every request."
- "JSON with custom headers or non-simple methods triggers a preflight; I cache it with Access-Control-Max-Age or avoid it by serving the API from the same origin."
- "With credentials, the allowed origin must be explicit — never reflect arbitrary origins — and I add Vary: Origin for caches."
- "Internally I use Protobuf with gRPC: field numbers on the wire keep payloads small and let me evolve schemas safely, as long as numbers are never reused."
- "For Kafka events I use Avro or Protobuf with a schema registry enforcing compatibility."
- "Fan-out latency is dominated by the slowest call, so I use deadlines, partial results, hedging and bounded concurrency."
- "For async fan-out/fan-in jobs, tasks are idempotent and the final aggregation runs exactly once via a conditional update or a workflow engine join."

---

## 19. Practice Questions (with short answers)

**Q1. What is an origin, and what does the same-origin policy prevent?**
Scheme + host + port. It prevents scripts from one origin reading responses from another origin in the browser.

**Q2. When does the browser send a preflight request?**
For non-simple requests: methods other than GET/HEAD/POST, non-safelisted headers (e.g., Authorization, custom headers) or content types like application/json.

**Q3. Can you use `Access-Control-Allow-Origin: *` with cookies?**
No. Credentialed requests require an explicit origin and `Access-Control-Allow-Credentials: true`.

**Q4. Does CORS protect your API from attackers?**
No. It only restricts browsers reading responses; attackers can call the API directly. Authentication, authorization and CSRF defenses are still required.

**Q5. What's the most dangerous CORS misconfiguration?**
Reflecting any request Origin into Access-Control-Allow-Origin while allowing credentials — any website can read authenticated users' data.

**Q6. Why is Protobuf smaller than JSON?**
Binary encoding, varints, and field numbers instead of repeated field names; default values omitted.

**Q7. How do you evolve a Protobuf schema safely?**
Add fields with new numbers, never reuse or change numbers/types, mark removed fields reserved, handle unknown enum values, check with buf breaking in CI.

**Q8. Avro vs Protobuf for Kafka?**
Avro: no field tags, needs writer schema via a registry, great for data pipelines and dynamic records. Protobuf: field numbers, readable with reader schema alone, strong code generation; both work with schema registries.

**Q9. Why does high fan-out hurt latency?**
The response waits for the slowest backend; with 100 calls each having a 1% chance of being slow, ~63% of requests are slow.

**Q10. How do you keep a fan-out aggregator fast?**
Parallel calls, per-call timeouts within a deadline, cancellation, partial results for optional data, hedged requests, batching, caching and bounded concurrency.

**Q11. How do you implement fan-out/fan-in for a batch job?**
Split into idempotent tasks on a queue, track completion with atomic counters or a workflow engine, handle retries and DLQs, and finalize exactly once with a conditional update.

---

## 20. One-Page Cheat Sheet

```
CORS
Origin = scheme + host + port; SOP blocks reading cross-origin responses in browsers (not sending)
Simple requests (GET/HEAD/POST + safelisted headers/content types) → no preflight; others → OPTIONS preflight
Headers: Allow-Origin (exact or *), Allow-Methods, Allow-Headers, Allow-Credentials (no * with it), Expose-Headers,
         Max-Age (cache preflight), Vary: Origin
Credentials also need SameSite=None; Secure cookies → prefer same-origin (reverse proxy/BFF) or Authorization header
Misconfigs: reflecting any origin, null origin, sloppy matching, trusting all subdomains, missing Vary
CORS ≠ authorization, ≠ CSRF protection; centralize at gateway/middleware

SERIALIZATION
JSON (readable, verbose) | XML | Protobuf (binary, schema, field numbers, gRPC) | Avro (no tags, writer schema via registry)
| Thrift | MessagePack | CBOR | FlatBuffers/Cap'n Proto (zero-copy) | Parquet/ORC (analytics)
Protobuf wire: tag = (field_number << 3) | wire_type; varints; ZigZag sint for negatives; names not on wire;
               defaults omitted (use optional/wrappers); fields 1–15 = 1-byte tags; unknown fields preserved
Evolution: add new numbers, never reuse/change numbers or types, reserved for removed, UNSPECIFIED = 0, buf breaking in CI
Registries enforce backward/forward/full compatibility; never deserialize untrusted data into arbitrary types; size/depth limits

FAN-OUT / FAN-IN
Fan-out: one → many (parallel calls, pub/sub, fan-out on write, map); fan-in: many → one (aggregate, merge, reduce, join)
Tail at scale: P(slow) = 1 − (1 − p)^N (N=100, p=1% → 63%)
Techniques: parallelize, deadlines + cancellation, partial results, hedged/tied requests, reduce N, batching (DataLoader),
            bounded concurrency, caching, tree aggregation, load-aware routing, bulkheads, retry budgets, shed early
Async: pub/sub consumer groups; work fan-out with idempotent tasks + completion counters + exactly-once finalize;
       stragglers → speculative execution; tools: Durable Functions, Step Functions Map, Temporal, Spark
```
