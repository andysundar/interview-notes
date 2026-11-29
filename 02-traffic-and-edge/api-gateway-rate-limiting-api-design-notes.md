# API Gateways, Rate Limiting & API Design: System Design Notes

> Goal: design clean, evolvable, secure APIs; know what an API gateway does and where it fits; and be able to implement and justify rate limiting algorithms in a distributed system.
>
> Progression: **Part A: API Gateways (role → features → patterns → products → pitfalls) → Part B: Rate Limiting (why → algorithms → distributed implementation → where to enforce → client behavior) → Part C: API Design (styles → REST resource design → errors → pagination → idempotency & concurrency → versioning & evolution → long-running & bulk operations → webhooks & async → security → documentation) → Interview Q&A**
>
> Related notes: `load-balancers-proxies-system-design-notes.md` (L7 proxies, Envoy), `http-versions-system-design-notes.md` (methods, status codes, QUERY), `caching-strategies-system-design-notes.md` (Redis), `tls-system-design-notes.md` (mTLS).

---

# Part A — API Gateways

## 1. What an API Gateway Is

An **API gateway** is an L7 reverse proxy that acts as the **single entry point** for client requests to a set of backend services, handling cross-cutting concerns so services don't each reimplement them.

```
Mobile / Web / Partners / IoT
            │
            ▼
   ┌─────────────────────┐
   │     API Gateway      │  authN/Z, rate limiting, routing, transformation,
   │                      │  caching, observability, API keys, quotas
   └──┬────────┬────────┬─┘
      ▼        ▼        ▼
  Orders   Payments   Users     (microservices)
```

### Gateway vs related components
| Component | Primary concern | Traffic direction |
|---|---|---|
| **Load balancer** | Distribute traffic across instances of a service | North-south / internal |
| **API gateway** | API management: auth, quotas, routing across services, transformation, developer onboarding | **North-south** (external clients → services) |
| **Service mesh** | Service-to-service: mTLS, retries, telemetry | **East-west** (internal) |
| **Reverse proxy / ingress** | Basic routing, TLS | North-south |
| **WAF / CDN** | Security filtering, caching at the edge | In front of gateway |

Lines blur: Envoy/Kong/NGINX can play several roles; Kubernetes Gateway API standardizes ingress-style routing.

---

## 2. Gateway Features

| Category | Features |
|---|---|
| **Routing** | Path/host/header-based routing to services, versioned routes (`/v1`, `/v2`), canary/weighted routing |
| **Authentication** | API keys, OAuth 2.0 / OIDC token validation (JWT signature, `iss`, `aud`, `exp`), mTLS client certs, HMAC request signing |
| **Authorization** | Scopes/claims checks, coarse-grained policies (fine-grained stays in services), external authz (OPA) |
| **Rate limiting & quotas** | Per key/user/tenant/IP/route; burst + sustained limits; monthly quotas tied to plans |
| **Request/response transformation** | Header injection (user ID, tenant ID, correlation ID), protocol translation (REST ↔ gRPC, SOAP ↔ REST), payload mapping, field filtering |
| **Aggregation / composition** | Combine responses from several services (or delegate to BFF) |
| **Caching** | Response caching for idempotent GETs |
| **Validation** | Request schema validation against OpenAPI, size limits, content-type checks |
| **Security** | WAF integration, IP allow/deny lists, CORS, bot detection, threat protection (JSON depth/size limits) |
| **Resilience** | Timeouts, retries (idempotent only), circuit breakers, load shedding |
| **Observability** | Access logs, metrics per API/consumer, distributed tracing (inject/propagate `traceparent`) |
| **Developer experience** | Developer portal, API key self-service, docs from OpenAPI, usage analytics, monetization/billing |
| **Lifecycle** | Versioning, deprecation headers, mocking, API products/plans |

---

## 3. Gateway Patterns

### 3.1 Single gateway
One gateway for all clients and services.
- ✅ Simple, central policy.
- ❌ Becomes a bottleneck for team autonomy (every change through one team), risk of "god gateway" with business logic, blast radius.

### 3.2 Backend for Frontend (BFF)
A separate gateway/service **per client type** (web BFF, mobile BFF, partner API).
```
Web app ──► Web BFF ───┐
iOS/Android ─► Mobile BFF ─┼──► Microservices
Partners ──► Public API GW ┘
```
- ✅ Tailored payloads (mobile needs smaller responses), owned by the frontend team, independent evolution.
- ❌ Duplication across BFFs; more deployables.
- Often implemented with GraphQL, Node.js, or .NET minimal APIs.

### 3.3 Gateway per domain / team (federated gateways)
Each domain team owns its gateway config/routes under a shared platform (e.g., Kong workspaces, Azure APIM workspaces, Gateway API `HTTPRoute`s per namespace).

### 3.4 Edge gateway + internal gateway
External gateway (public APIs, partners, strict security) + internal gateway or mesh for service-to-service.

### 3.5 GraphQL gateway / federation
A GraphQL router (Apollo Federation, GraphQL Mesh, Hot Chocolate Fusion for .NET) composes subgraphs from multiple services into one schema.

---

## 4. Products (examples)

| Category | Examples |
|---|---|
| Cloud-managed | **AWS API Gateway** (REST/HTTP/WebSocket APIs), **Azure API Management**, Google **Apigee** / API Gateway |
| Open source / self-hosted | **Kong**, **Envoy Gateway**, Tyk, KrakenD, Apache APISIX, Gravitee, Traefik, NGINX |
| .NET | **YARP** (Yet Another Reverse Proxy) — library to build custom gateways/BFFs in ASP.NET Core; Ocelot (older) |
| Java | Spring Cloud Gateway |
| Edge platforms | Cloudflare API Shield, Fastly, Akamai API Gateway |

**Choosing:** managed (less ops, built-in portal, usage plans, but per-request cost and limits) vs self-hosted (control, performance, Kubernetes-native, but you run it). Consider latency overhead, policy expressiveness, protocol support (gRPC, WebSockets, GraphQL), multi-region/hybrid deployment, and developer portal needs.

---

## 5. Gateway Pitfalls

| Pitfall | Why it hurts | Better |
|---|---|---|
| **Business logic in the gateway** | Creates a distributed monolith; hard to test/version | Keep gateway for cross-cutting concerns; logic in services/BFFs |
| Gateway as single point of failure | Outage = all APIs down | Multi-AZ/multi-region, autoscaling, health checks, config validation |
| Over-aggregation | Gateway waits on many services; tail latency compounds | BFF with timeouts, partial responses |
| Trusting headers from clients | Clients spoof `X-User-Id` | Gateway **strips** incoming identity headers and sets its own after authentication; services trust them only from the gateway (mTLS / network policy) |
| Only edge authorization | Internal callers bypass checks; confused-deputy issues | Defense in depth: services validate tokens/claims too (zero trust) |
| Huge config, manual changes | Drift, outages | Config as code (GitOps, Terraform, APIOps), staged rollouts |
| Ignoring latency overhead | Each hop adds ms | Measure; keep policies efficient; co-locate |
| Gateway-level retries + service retries | Retry storms | Retry at one layer, with budgets |

---

# Part B — Rate Limiting

## 6. Why Rate Limit?

| Goal | Example |
|---|---|
| **Protect availability** | Prevent one client or bug from overwhelming services (DoS, runaway scripts) |
| **Fairness** | Noisy-neighbor isolation in multi-tenant SaaS |
| **Cost control** | Limit expensive operations (LLM calls, SMS, third-party APIs) |
| **Security** | Slow down credential stuffing, brute force, scraping, enumeration |
| **Business/monetization** | Plans and quotas (free: 100 req/min; pro: 10K req/min) |
| **Protect downstream dependencies** | Respect a partner API's limits |

### Related concepts
| Concept | Meaning |
|---|---|
| **Rate limit** | Requests per time unit (short windows: per second/minute) |
| **Quota** | Total allowance over a long period (per day/month), often billing-related |
| **Throttling** | Slowing down or rejecting excess requests (often used interchangeably with rate limiting) |
| **Concurrency limit** | Max in-flight requests at once (protects against slow, expensive requests) |
| **Load shedding** | Server-side rejection based on server health, not client identity |
| **Backpressure** | Signaling upstream to slow down |

---

## 7. Rate Limiting Algorithms

### 7.1 Fixed window counter
```
key = "rl:{client}:{floor(now / 60s)}"
count = INCR key; if count == 1: EXPIRE key 60
allow if count <= limit
```
| Pros | Cons |
|---|---|
| Simple, O(1) memory per client per window | **Boundary burst**: up to **2× limit** across a window edge (100 at 0:59 + 100 at 1:00) |
| Easy in Redis | Bursty reset ("everyone retries at the top of the minute") |

### 7.2 Sliding window log
Store a timestamp per request; count timestamps within the last window.
```
ZREMRANGEBYSCORE key 0 (now - window)
count = ZCARD key
if count < limit: ZADD key now now; allow
```
| Pros | Cons |
|---|---|
| **Exact** — no boundary burst | Memory O(requests per window) per client — expensive at high limits |
| | More Redis work per request |

### 7.3 Sliding window counter (approximation)
Combine current and previous fixed windows, weighted by overlap.
```
estimate = prev_count × (1 − elapsed_in_current / window) + curr_count
allow if estimate < limit
```
Example: limit 100/min, previous window 80, current 30, 25% into current window → 80×0.75 + 30 = 90 → allow.
| Pros | Cons |
|---|---|
| O(1) memory, smooth, much better than fixed window | Approximate (assumes even distribution in previous window) — Cloudflare reported very low error in practice |

### 7.4 Token bucket
Bucket holds up to **capacity** tokens; tokens refill at **rate r**; each request consumes a token (or more for expensive calls).
```
tokens = min(capacity, tokens + (now − last_refill) × rate)
if tokens >= cost: tokens -= cost; allow
else: reject (or wait)
```
| Pros | Cons |
|---|---|
| **Allows controlled bursts** up to capacity while enforcing average rate | Two parameters to tune |
| O(1) state (tokens + timestamp); lazy refill computation | Distributed version needs atomic read-modify-write (Lua) |
| Supports **weighted costs** (expensive endpoint = 10 tokens) | |
Used by: AWS API Gateway (rate + burst), Stripe, many cloud APIs, Envoy local rate limit, Guava `RateLimiter` (smoothed), .NET `TokenBucketRateLimiter`.

### 7.5 Leaky bucket
Requests enter a queue (bucket) and **leak out at a constant rate**; overflow is dropped.
| Pros | Cons |
|---|---|
| **Smooth, constant output rate** — protects fragile downstreams | No bursts; queued requests add latency |
| Good for traffic shaping (network, job processing) | Queue state |
NGINX `limit_req` is leaky-bucket based (`burst` + `nodelay` options).

### 7.6 GCRA (Generic Cell Rate Algorithm)
Leaky-bucket equivalent that stores a single **theoretical arrival time (TAT)** per key → O(1), precise, burst-capable. Used by Redis Cell module, `throttled` (Go), and some edge platforms.
```
TAT = max(TAT, now)
if TAT − now > burst_tolerance: reject
else: TAT += emission_interval; allow
```

### 7.7 Concurrency limiter
Limit **in-flight** requests (semaphore) rather than rate. Protects against slow or expensive requests (report generation, LLM calls). Adaptive variants adjust limits from latency (Netflix concurrency-limits, Envoy adaptive concurrency). .NET: `ConcurrencyLimiter`.

### Comparison
| Algorithm | Burst handling | Accuracy | Memory | Typical use |
|---|---|---|---|---|
| Fixed window | 2× at boundaries | Low | O(1) | Simple quotas, daily limits |
| Sliding log | None (exact) | Exact | O(N) | Low-volume, strict limits (login attempts) |
| Sliding window counter | Smooth | High (approx.) | O(1) | General API limits |
| **Token bucket** | Bursts up to capacity | High | O(1) | **Most API rate limiting** |
| Leaky bucket | Smoothed (queued) | High | O(queue) | Traffic shaping, protecting downstreams |
| GCRA | Configurable | High | O(1) | Precise distributed limiting |
| Concurrency | N/A | — | O(1) | Expensive/slow operations |

**Default interview answer:** token bucket (or sliding window counter) in Redis with an atomic Lua script, keyed per client + route, with layered limits.

---

## 8. Distributed Rate Limiting

With many gateway/service instances, limits must be enforced **across instances**.

### Options
| Approach | How | Pros | Cons |
|---|---|---|---|
| **Centralized store (Redis)** | Each request does an atomic check in Redis (Lua script) | Accurate global limits | +~1 ms per request; Redis is a dependency (fail open/closed?); hot keys for big clients |
| **Local limits per instance** | Global limit ÷ number of instances | No network calls, fast | Inaccurate with uneven load balancing or autoscaling |
| **Local + async sync** | Local counters, periodically reconciled with a central store | Fast, approximately global | Temporary overshoot |
| **Rate limit service** | Gateway calls a dedicated service (Envoy global rate limit service → Redis) | Central policy, reusable | Extra hop |
| **Two-tier** | Local token bucket for bursts/DoS + global Redis limit for quotas | Best of both | Complexity |

### Redis token bucket (atomic Lua sketch)
```lua
-- KEYS[1] = bucket key; ARGV: capacity, refill_rate_per_sec, now_ms, cost
local cap, rate, now, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1]) or cap
local ts = tonumber(b[2]) or now
tokens = math.min(cap, tokens + (now - ts) / 1000 * rate)
local allowed = tokens >= cost
if allowed then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 1000) * 2)
return { allowed and 1 or 0, tokens }
```
- Atomic because Redis executes scripts single-threaded.
- Use **server time** consistently (pass gateway time or use `redis.call('TIME')`) to avoid clock skew issues.
- In Redis Cluster, the key determines the shard → large tenants become hot keys → shard their limits (e.g., split bucket across N sub-keys with capacity/N each).

### Failure policy
| Policy | When |
|---|---|
| **Fail open** (allow if limiter unavailable) | Availability matters more than strict limits (most internal APIs) |
| **Fail closed** (reject) | Security-critical limits (login attempts, OTP sends, expensive paid operations) |
| Fallback to local limits | Middle ground |

---

## 9. Designing a Rate Limiting System

### What to key on
| Key | Use |
|---|---|
| API key / client ID | Partner and public APIs |
| User ID (from token) | Per-user fairness |
| **Tenant ID** | Multi-tenant SaaS noisy-neighbor protection |
| IP address / subnet | Anonymous endpoints, login, signup; beware NAT/CGNAT (many users share one IP) and IPv6 (use /64 prefixes) |
| Route / operation | Different limits for cheap vs expensive endpoints |
| Combined | `tenant + route`, `user + operation` |

### Layered limits (typical)
```
Edge/CDN:   per-IP coarse limits, DDoS & bot protection
Gateway:    per API key / tenant: 1000 req/s burst, 50K req/min sustained, monthly quota by plan
Service:    per-operation concurrency limits; per-user limits on expensive actions (exports, AI calls)
Dependency: client-side limiter respecting third-party API limits
```

### Response behavior
```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
RateLimit-Policy: "default";q=100;w=60
RateLimit: "default";r=0;t=30
Content-Type: application/problem+json

{ "type": "https://api.example.com/errors/rate-limited",
  "title": "Too Many Requests", "status": 429,
  "detail": "Limit of 100 requests per 60 seconds exceeded." }
```
- **`429 Too Many Requests`** + **`Retry-After`** (seconds or HTTP date).
- **`RateLimit` / `RateLimit-Policy` headers** (IETF httpapi draft; older de facto `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`) so clients can self-throttle. (Check the current draft/RFC status.)
- Use `503 Service Unavailable` + `Retry-After` for **server overload / load shedding** (not the client's fault).

### Client-side behavior (well-behaved clients)
- Honor `Retry-After`; **exponential backoff with full jitter**.
- Client-side token bucket to stay under known limits.
- Queue and batch work; avoid synchronized retries (thundering herd at window resets).

### Advanced topics
| Topic | Detail |
|---|---|
| **Weighted costs** | Charge more tokens for expensive operations (search, export, LLM tokens) |
| **Adaptive / dynamic limits** | Tighten limits when backends are unhealthy |
| **Priority classes** | Reserve capacity for critical traffic (checkout > browsing; interactive > batch) |
| **Fairness across tenants** | Weighted fair queuing; per-tenant concurrency caps |
| **LLM APIs** | Limit both **requests/min** and **tokens/min** (input + output tokens), plus concurrency |
| Shadow mode | Log would-be rejections before enforcing new limits |
| Allow-lists | Internal services, health checks, partners with contracts |

---

# Part C — API Design

## 10. API Styles

| Style | Strengths | Weaknesses | Best for |
|---|---|---|---|
| **REST (HTTP + JSON)** | Universal, cacheable, simple tooling, human-readable | Over/under-fetching; many round trips for complex views; loose contracts unless OpenAPI | Public APIs, CRUD resources, partner integrations, FHIR |
| **gRPC (HTTP/2 + Protobuf)** | Fast, compact, strongly typed contracts, streaming, code generation, deadlines | Browser support needs gRPC-Web; less human-readable; L7 LB needed | Internal service-to-service, low latency, polyglot microservices |
| **GraphQL** | Client chooses fields, one round trip for nested data, strong schema, great for BFF | Caching harder (POST), N+1 resolver problems, complex authorization per field, query cost/DoS risk | Frontend-driven apps with varied views, aggregation layers |
| **Async / event-driven** (Kafka, webhooks, AsyncAPI) | Decoupling, scalability, real-time notifications | Eventual consistency, harder debugging | Integrations, notifications, event streaming |
| **WebSockets / SSE** | Real-time push | Connection management | Chat, live updates, token streaming |
| SOAP | Strict contracts, WS-* standards | Verbose | Legacy enterprise, some healthcare/finance |

**Common combination:** REST (or GraphQL) externally via gateway/BFF, gRPC internally, events for asynchronous integration.

---

## 11. REST Resource Design

### Principles
| Principle | Guidance |
|---|---|
| **Resources as nouns** | `/orders`, `/orders/{orderId}`, `/customers/{id}/orders` — not `/getOrders` |
| **HTTP methods for actions** | GET read, POST create, PUT replace, PATCH partial update, DELETE remove, QUERY (RFC 10008) for complex safe queries |
| Plural collection names | `/patients`, `/patients/123` |
| Shallow nesting | Max 1–2 levels (`/customers/42/orders`); use filters for deeper relations (`/orders?customerId=42`) |
| **Actions that don't fit CRUD** | Sub-resource or controller resource: `POST /orders/42/cancel`, `POST /payments/{id}/refunds` (creates a refund resource) |
| Consistent naming | `kebab-case` or `camelCase` in URLs/JSON consistently; ISO 8601 dates (`2026-11-29T12:30:00Z`); UTC |
| Stable IDs | Opaque IDs (UUIDv7/ULID, which are time-sortable) rather than auto-increment integers (enumeration risk, sharding issues) |
| Statelessness | Each request carries all context (token); no server session affinity |
| HATEOAS | Links to related actions/resources — rarely fully used, but `next` links in pagination are common |

### Example API
```
POST   /v1/orders                         → 201 Created, Location: /v1/orders/ord_01J...
GET    /v1/orders/ord_01J...              → 200
GET    /v1/orders?status=shipped&limit=50&cursor=...  → 200 (paginated)
PATCH  /v1/orders/ord_01J...              → 200 (If-Match: "etag")
POST   /v1/orders/ord_01J.../cancel       → 202 Accepted (async) / 200
DELETE /v1/orders/ord_01J...              → 204
```

### Request/response design
- Return the created/updated resource (or at least its ID and `Location`) to avoid extra GETs.
- Use **envelopes sparingly**: plain resource for single objects; `{ "data": [...], "nextCursor": "..." }` for lists.
- **Partial responses**: `?fields=id,name,status` to reduce payloads (mobile).
- **Expansion**: `?expand=customer,items` to embed related resources (Stripe-style).
- Money as **integer minor units + currency** (`{"amount": 1999, "currency": "INR"}`) — never floats.
- Enums as strings; be prepared for unknown values (tolerant readers).
- **Null vs absent** semantics defined (important for PATCH).

### PATCH formats
| Format | Content-Type | Notes |
|---|---|---|
| **JSON Merge Patch** (RFC 7396) | `application/merge-patch+json` | Send changed fields; `null` deletes; simple; can't modify array elements individually |
| **JSON Patch** (RFC 6902) | `application/json-patch+json` | List of operations (`add`, `remove`, `replace`, `test`); precise, supports conditional `test` ops |

---

## 12. Errors

### Use correct status codes
| Situation | Code |
|---|---|
| Validation error | 400 (or 422 Unprocessable Content for semantic validation) |
| Missing/invalid credentials | 401 + `WWW-Authenticate` |
| Authenticated but not allowed | 403 (or 404 to avoid revealing existence) |
| Not found | 404 |
| Method not allowed | 405 + `Allow` |
| Conflict (duplicate, state conflict) | 409 |
| Precondition failed (ETag mismatch) | 412 |
| Precondition required (missing If-Match) | 428 |
| Unsupported media type | 415 |
| Rate limited | 429 + `Retry-After` |
| Server bug | 500 |
| Upstream failure / timeout | 502 / 504 |
| Overloaded / maintenance | 503 + `Retry-After` |

### Problem Details (RFC 9457, replaces RFC 7807)
```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Your request is not valid.",
  "status": 422,
  "detail": "2 fields failed validation.",
  "instance": "/v1/orders",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [
    { "field": "items[0].quantity", "code": "min", "message": "Must be at least 1." },
    { "field": "shippingAddress.postalCode", "code": "format", "message": "Invalid postal code." }
  ]
}
```
- Machine-readable `type`/codes for clients; human-readable `title`/`detail`.
- Include a **trace/correlation ID** for support.
- **Never leak** stack traces, SQL errors, internal hostnames.
- ASP.NET Core supports Problem Details natively (`AddProblemDetails()`, `Results.Problem`, `ValidationProblem`).

---

## 13. Pagination, Filtering & Sorting

### Pagination styles
| Style | Example | Pros | Cons |
|---|---|---|---|
| **Offset/limit** | `?offset=200&limit=50` | Simple, random page access ("page 5 of 20") | `OFFSET N` scans and discards N rows (slow for deep pages); **items shift** when data is inserted/deleted (duplicates/skips) |
| Page number | `?page=5&size=50` | User-friendly | Same as offset |
| **Cursor (opaque)** | `?cursor=eyJpZCI6...&limit=50` → response includes `nextCursor` | Stable under inserts/deletes, efficient, works with sharded/NoSQL stores | No random access; cursor encodes state (sort key + ID) |
| **Keyset / seek** | `?after_id=ord_123&limit=50` or `WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC` | Uses index → O(log n) per page regardless of depth | Requires a stable, unique, indexed sort key; complex for multi-column sorts |
| Time-based | `?since=2026-11-01T00:00:00Z` | Sync/delta APIs | Clock/ordering edge cases |

**Recommendation:** cursor-based (keyset under the hood) for large or frequently changing collections and public APIs; offset only for small admin lists. Make cursors **opaque** (base64-encoded, optionally signed) so you can change the implementation.

### Response shape
```json
{
  "data": [ { "id": "ord_1" }, { "id": "ord_2" } ],
  "nextCursor": "eyJjIjoiMjAyNi0xMS0yOVQxMjowMDowMFoiLCJpZCI6Im9yZF8yIn0",
  "hasMore": true
}
```
Optional `Link` header (`rel="next"`). Avoid exact `totalCount` on huge datasets (expensive `COUNT(*)`) — offer approximate counts or make it optional.

### Filtering & sorting
- Filters as query params: `?status=shipped&createdAfter=2026-01-01`.
- Sorting: `?sort=-createdAt,name` (minus = descending).
- Limit allowed filter/sort fields to indexed ones (performance + security).
- Complex search → `QUERY` method or `POST /search` with a body.
- Cap `limit` (e.g., max 100) and set a default.

---

## 14. Idempotency & Concurrency Control

### Idempotency keys (for safe retries of POST)
Networks fail **after** the server processes a request; the client doesn't know whether it succeeded → retry may double-charge.
```
POST /v1/payments
Idempotency-Key: 6f1c2d8e-4b0a-4c55-9a1e-2f3d4c5b6a7e
```
Server logic:
1. Look up key (scoped per client/tenant + endpoint).
2. **Not found** → insert key with status `in_progress` atomically (unique constraint / `SET NX`), process request, store response (status + body), mark complete.
3. **Found & complete** → return the **stored response** (same status/body).
4. **Found & in progress** → `409 Conflict` (or wait).
5. **Same key, different payload** → `422`/`409` (detect via request hash).
6. Expire keys after a retention window (e.g., 24 h – 7 days).

Best: store the idempotency record **in the same database transaction** as the business write. Pattern used by Stripe, Adyen, and the IETF `Idempotency-Key` header draft.

### Optimistic concurrency with ETags
Prevent **lost updates** (two clients edit the same resource):
```
GET /v1/patients/123           → 200, ETag: "v7"
PUT /v1/patients/123
If-Match: "v7"                 → 200, ETag: "v8"     (if unchanged)
                               → 412 Precondition Failed (if someone else updated it)
```
- ETag derived from a row version / `updated_at` / hash.
- Require `If-Match` on updates for contended resources (`428 Precondition Required` if missing).
- **FHIR** uses exactly this: `ETag: W/"versionId"` + `If-Match` for version-aware updates.

### Conditional create
`If-None-Match: *` on PUT → create only if the resource doesn't exist (avoid overwrites).

---

## 15. Versioning & API Evolution

### Versioning strategies
| Strategy | Example | Pros | Cons |
|---|---|---|---|
| **URI path** | `/v1/orders` | Visible, easy routing/caching, most common | "Version the whole API" coarse-grained |
| Query param | `/orders?api-version=2025-10-01` | Easy (Azure REST APIs use dated versions) | Easy to forget; caching keys |
| Header | `Accept: application/vnd.example.v2+json` or `Api-Version: 2` | Clean URLs, per-resource versions | Less visible; harder to test in browser |
| **Date-based versions** | `Stripe-Version: 2024-06-20` pinned per account | Granular evolution, clients upgrade on their schedule | Server must maintain transformations across versions |
| No versioning (evolve compatibly) | — | Simplest when possible | Requires strict compatibility discipline |

### Backward-compatible (non-breaking) changes
- Add new endpoints.
- Add **optional** request fields; add response fields.
- Add new enum values **only if** clients were told to tolerate unknown values.
- Loosen validation.

### Breaking changes (need a new version)
- Remove/rename fields or endpoints; change types/formats; make optional fields required.
- Change semantics, error codes, defaults, pagination behavior, auth requirements.

### Evolution practices
| Practice | Detail |
|---|---|
| **Tolerant reader** (Postel's law for clients) | Clients ignore unknown fields, handle unknown enum values |
| **Contract testing** | Consumer-driven contracts (Pact), OpenAPI diff checks in CI (oasdiff, Optic) to catch breaking changes |
| **Deprecation signaling** | `Deprecation` header (RFC 9745) + `Sunset` header (RFC 8594) with date + `Link` to migration docs; announce via changelog/portal/email |
| Usage telemetry | Know who still calls old versions before removing them |
| Support window | e.g., 12–24 months for public APIs; shorter internally |
| Expand/contract | Add new field → migrate clients → stop writing old → remove (also for DB schemas) |
| gRPC/Protobuf rules | Never reuse field numbers; mark removed fields `reserved`; add fields with new numbers |

---

## 16. Long-Running Operations, Bulk & Batch

### Async request-reply pattern
```
POST /v1/reports            → 202 Accepted
                              Location: /v1/operations/op_123
                              Retry-After: 5
GET  /v1/operations/op_123  → 200 { "status": "running", "progress": 40 }
GET  /v1/operations/op_123  → 200 { "status": "succeeded",
                                    "resultUrl": "/v1/reports/rep_789" }
```
- Alternatives to polling: **webhooks** on completion, SSE/WebSocket progress.
- Support cancellation (`POST /operations/op_123/cancel` or `DELETE`).
- Google AIP-151 / Azure LRO guidelines formalize this.
- FHIR **Bulk Data Access** (`$export`) uses exactly this pattern (`202` + `Content-Location` status URL, NDJSON output files).

### Bulk operations
- `POST /v1/orders:batchCreate` (Google style) or `POST /v1/orders/bulk`.
- Return **per-item results** (some succeed, some fail) → `207 Multi-Status` or 200 with an itemized result array.
- Limit batch size; make each item idempotent.

### File uploads/downloads
- Large uploads: **pre-signed URLs** directly to object storage (S3/Blob/GCS) — API issues a short-lived signed URL; client uploads directly (doesn't flow through your servers); then notify/confirm.
- Resumable/multipart uploads (S3 multipart, tus protocol).
- Downloads: signed URLs, `Range` support, CDN.

---

## 17. Webhooks & Event-Driven APIs

### Webhook design
| Concern | Practice |
|---|---|
| **Security** | Sign payloads (HMAC-SHA256 with per-subscriber secret, include timestamp: `Webhook-Signature: t=...,v1=...`); verify on receipt; reject old timestamps (replay protection); HTTPS only; optionally mTLS |
| **Delivery** | At-least-once with retries (exponential backoff over hours/days), dead-letter after max attempts, manual redelivery in dashboard |
| **Idempotency** | Include unique event ID; receivers dedupe |
| **Ordering** | Not guaranteed — include sequence numbers/timestamps or send "thin" events (ID only) and let receivers fetch current state |
| Payload | Event type, ID, timestamp, version, data (or link) |
| Receivers | Respond 2xx quickly, process async (queue) |
| Standards | **Standard Webhooks** spec, CloudEvents format |

### Thin vs fat events
| Thin (`{ "type": "order.updated", "id": "ord_1" }`) | Fat (full order in payload) |
|---|---|
| Receiver fetches latest state → no ordering issues, less sensitive data in transit | No extra call; receiver may process stale/out-of-order data |

### Event APIs
- Document with **AsyncAPI**; payload format **CloudEvents**.
- Schema registry for Avro/Protobuf/JSON Schema with compatibility rules.

---

## 18. API Security

### Authentication options
| Method | Use | Notes |
|---|---|---|
| **API keys** | Server-to-server, simple partner identification | Identify the app, not the user; easy to leak; rotate; pair with IP allow-lists or HMAC; never in URLs |
| **OAuth 2.0 Client Credentials** | Machine-to-machine with scopes | Short-lived access tokens from an authorization server |
| **OAuth 2.0 Authorization Code + PKCE** | User-delegated access for web/mobile/SPAs | Standard for apps acting on behalf of users; **OAuth 2.1** consolidates best practices (PKCE required, no implicit flow) |
| **OIDC** | User authentication (ID token) on top of OAuth | Login |
| **JWT access tokens** | Stateless validation at gateway/services | Validate signature, `iss`, `aud`, `exp`, `nbf`; short lifetimes; don't put sensitive data in claims (base64, not encrypted) |
| Opaque tokens + introspection | Revocable, central control | Introspection call (cache results) |
| **mTLS** | High-assurance B2B, IoT, internal | Certificate-bound tokens (RFC 8705) |
| HMAC request signing | AWS SigV4-style integrity of requests | Prevents tampering/replay with timestamps |
| **SMART on FHIR** | Healthcare apps (OAuth 2 + scopes like `patient/Observation.read`) | Healthcare-specific profile |

### Authorization
- Gateway: coarse checks (valid token, required scopes).
- Service: **object-level authorization** — does this user/tenant own `order 123`? (Most API breaches are here.)
- Models: RBAC, ABAC, ReBAC (Zanzibar-style: OpenFGA, SpiceDB), policy engines (OPA, Cedar).

### OWASP API Security Top 10 (2023) — know the themes
1. **Broken Object Level Authorization (BOLA)** — accessing other users' objects by changing IDs.
2. Broken Authentication.
3. **Broken Object Property Level Authorization** — mass assignment / excessive data exposure.
4. **Unrestricted Resource Consumption** — no rate limits, size limits, pagination caps.
5. Broken Function Level Authorization — calling admin endpoints.
6. Unrestricted Access to Sensitive Business Flows — automation abuse (ticket scalping).
7. **Server-Side Request Forgery (SSRF)**.
8. Security Misconfiguration.
9. Improper Inventory Management — forgotten old versions/shadow APIs.
10. Unsafe Consumption of APIs — trusting third-party API responses.

### Other practices
- Validate input against schemas; reject unknown fields where appropriate (prevents mass assignment).
- Size limits (body, headers, JSON depth, array lengths); GraphQL query depth/cost limits.
- No sensitive data in URLs (logged everywhere) — use bodies/headers; **no PHI in query strings**.
- CORS configured narrowly; CSRF protection for cookie-based auth.
- Audit logging (who accessed what — required for HIPAA).
- Encrypt in transit (TLS 1.2+), at rest; secrets in vaults.

---

## 19. Documentation & Developer Experience

| Practice | Tooling |
|---|---|
| **Contract-first design** with OpenAPI 3.1 | Design review before implementation; generate server stubs/clients |
| Interactive docs | Swagger UI, Redoc, Scalar; ASP.NET Core built-in OpenAPI generation (`Microsoft.AspNetCore.OpenApi`) |
| SDKs | Generated (OpenAPI Generator, Kiota, NSwag) or handcrafted |
| Linting / style guides | Spectral rules; company API guidelines (Microsoft REST API Guidelines, Google AIP, Zalando guidelines) |
| Sandbox environments & test keys | Stripe-style test mode |
| Changelog & versioning policy | Published, predictable |
| Consistent conventions | Naming, pagination, errors, dates, IDs across all APIs |
| Examples for every endpoint | Request/response samples |
| Observability for consumers | Request IDs in responses, usage dashboards |
| gRPC | `.proto` files as contract, `buf` for linting and breaking-change detection |
| GraphQL | Schema-first, introspection (disabled for public prod if sensitive), persisted queries |

---

## 20. Putting It Together: Example Design

**Prompt:** "Design the public API platform for a healthcare SaaS (patients, appointments, observations) used by hospitals and third-party apps."

```
Partners / apps
   │  TLS 1.3, OAuth 2.0 (SMART on FHIR scopes), mTLS for B2B
   ▼
Edge (CDN/WAF): DDoS, bot protection, per-IP coarse limits
   ▼
API Gateway (Azure APIM / Kong / Envoy Gateway):
   - JWT validation, scope checks, tenant ID extraction (strip client-sent identity headers)
   - Rate limiting: token bucket per client_id + tenant (Redis), plan quotas, 429 + Retry-After
   - Request validation (OpenAPI/FHIR profiles), size limits
   - Routing: /fhir/R4/* → FHIR service; /v1/* → platform APIs
   - Observability: traceparent, per-consumer metrics, audit logs
   ▼
Services (mesh mTLS): object-level authorization (patient belongs to tenant + consent checks)
   ▼
Data stores (tenant-partitioned, encrypted)
```
API design details:
- Resources: `/Patient/{id}`, `/Appointment?patient={id}&date=ge2026-12-01` (FHIR search semantics), cursor-based paging (`Bundle.link[next]`).
- Updates with `If-Match` (ETag = version) → 412 on conflict.
- `Idempotency-Key` on POST (appointment booking).
- Errors: `OperationOutcome` (FHIR) or Problem Details (non-FHIR APIs).
- Bulk export via async `$export` (202 + status URL).
- Webhooks/subscriptions for appointment changes (signed, at-least-once, thin events).
- Versioning: FHIR version in path (`/R4`), platform APIs `/v1`, `Deprecation`/`Sunset` headers.
- No PHI in URLs or logs; `Cache-Control: no-store` on PHI responses.

---

## 21. Interview Usage

### Phrases to have ready
- "The gateway handles cross-cutting concerns like auth, rate limiting and routing; business logic stays in services or BFFs."
- "The gateway strips any identity headers from clients and sets its own after validating the token."
- "I'd use a token bucket in Redis with an atomic Lua script, keyed by client and route, and return 429 with Retry-After."
- "Fixed windows allow 2× bursts at boundaries, so I'd use a sliding window counter or token bucket."
- "Limits are layered: per-IP at the edge, per-tenant at the gateway, concurrency limits for expensive operations."
- "For retry-safe POSTs I'd require an Idempotency-Key and store the response with the business write in one transaction."
- "Cursor-based pagination is stable under concurrent inserts and stays fast for deep pages."
- "Updates use ETags with If-Match to prevent lost updates."
- "Breaking changes get a new version; old versions get Deprecation and Sunset headers and usage tracking before removal."
- "The biggest API security risk is broken object-level authorization, so every service checks ownership, not just the gateway."

---

## 22. Practice Questions (with short answers)

**Q1. What's the difference between an API gateway and a service mesh?**
Gateway: north-south entry point for external clients (auth, quotas, API keys, transformation, developer portal). Mesh: east-west service-to-service traffic (mTLS, retries, telemetry). Many systems use both.

**Q2. When would you use the BFF pattern?**
When different clients (web, mobile, partners) need different payload shapes, aggregation and release cycles; each frontend team owns its BFF.

**Q3. Compare token bucket and leaky bucket.**
Token bucket allows bursts up to capacity while enforcing an average rate; leaky bucket smooths output to a constant rate (queues or drops excess). APIs usually prefer token bucket; leaky bucket for traffic shaping.

**Q4. What's wrong with fixed window rate limiting?**
Bursts of up to 2× the limit at window boundaries and synchronized client retries at resets. Use a sliding window counter or token bucket.

**Q5. How do you implement rate limiting across 50 gateway instances?**
Central atomic counters in Redis (Lua scripts) or a rate-limit service; optionally local token buckets for burst/DoS protection plus global quotas; decide fail-open vs fail-closed; shard hot tenant keys.

**Q6. Rate limit by IP or by user?**
By authenticated identity (API key/user/tenant) where possible; IP-based only for anonymous endpoints (login, signup), accounting for NAT/CGNAT and IPv6 prefixes.

**Q7. Offset vs cursor pagination?**
Offset is simple and supports page jumps but is slow for deep pages and shifts with inserts/deletes. Cursor/keyset is stable and fast but has no random access. Use cursor for large/changing datasets.

**Q8. How do you make a payment POST safe to retry?**
Client sends an `Idempotency-Key`; server stores key + request hash + response atomically with the payment; duplicates return the stored response; conflicting payloads are rejected.

**Q9. How do you prevent lost updates when two users edit the same record?**
Optimistic concurrency: return an ETag; require `If-Match` on updates; return 412 if the version changed; client refetches and merges.

**Q10. How do you evolve an API without breaking clients?**
Only additive changes in a version, tolerant readers, contract tests and OpenAPI diff checks in CI; for breaking changes create a new version, signal deprecation with Deprecation/Sunset headers, track usage and migrate clients.

**Q11. How should a long-running report generation API work?**
`POST` returns `202 Accepted` with a status URL (operation resource); clients poll with `Retry-After` hints or receive a webhook; results available at a result URL; supports cancellation.

**Q12. How do you secure webhooks?**
HTTPS, HMAC signatures with timestamps (replay protection), per-subscriber secrets with rotation, unique event IDs for dedupe, retries with backoff, receivers acknowledge quickly and process asynchronously.

**Q13. What is BOLA and how do you prevent it?**
Broken Object Level Authorization: a user accesses another user's object by changing an ID. Enforce ownership/tenant checks in every service for every object access; don't rely on unguessable IDs or gateway checks alone.

**Q14. REST vs gRPC vs GraphQL for a new system?**
REST for public/partner APIs and cacheable resources; gRPC for internal low-latency typed service calls and streaming; GraphQL for frontend-driven aggregation (often in a BFF), with query cost limits and careful authorization.

**Q15. What should a 429 response include?**
`Retry-After`, rate limit headers (limit, remaining, reset/policy), and a Problem Details body explaining which limit was exceeded.

**Q16. How would you rate limit an LLM-backed API?**
Multiple dimensions: requests per minute, tokens per minute (input + output, estimated then reconciled), and concurrent requests per tenant; weighted token-bucket costs, priority tiers and per-plan quotas.

---

## 23. One-Page Cheat Sheet

```
API GATEWAY
Single entry point (north-south): routing, authN (JWT/OAuth/API keys/mTLS), coarse authZ, rate limits & quotas,
transformation, validation, caching, observability, dev portal, versioning
Patterns: single gateway, BFF per client, federated per domain, edge + internal, GraphQL federation
Products: AWS API GW, Azure APIM, Apigee, Kong, Envoy Gateway, Tyk, KrakenD, APISIX, YARP (.NET), Spring Cloud GW
Pitfalls: business logic in gateway, SPOF, trusting client identity headers, retry storms, only-edge authZ

RATE LIMITING
Fixed window (2× boundary burst) | Sliding log (exact, O(N)) | Sliding window counter (approx, O(1)) |
Token bucket (bursts + avg rate, weighted costs — default) | Leaky bucket (smooth output) | GCRA | Concurrency limits
Distributed: Redis + atomic Lua; rate-limit service; local + global two-tier; fail open vs closed; shard hot keys
Keys: API key, user, tenant, IP (NAT/IPv6 /64), route; layered: edge → gateway → service → dependency
Response: 429 + Retry-After + RateLimit headers + problem+json; 503 for overload
Clients: honor Retry-After, exponential backoff + full jitter, client-side buckets
LLM APIs: requests/min + tokens/min + concurrency

API DESIGN
Styles: REST (public), gRPC (internal), GraphQL (BFF/frontend), events/webhooks (async)
REST: nouns, plural, shallow nesting, methods for verbs, action sub-resources, opaque IDs (UUIDv7/ULID), ISO 8601 UTC,
      money in minor units, ?fields / ?expand, JSON Merge Patch vs JSON Patch
Errors: correct status codes; RFC 9457 Problem Details; trace IDs; no internals leaked
Pagination: cursor/keyset (stable, fast) > offset (simple, slow deep pages); cap limit; avoid exact counts
Idempotency-Key for POST (store response in same txn); ETag + If-Match → 412 (FHIR versionId)
Versioning: path /v1 (common), header, date-based; additive changes only; Deprecation (RFC 9745) + Sunset (RFC 8594)
LRO: 202 + operation status URL + Retry-After; webhooks; FHIR $export
Bulk: per-item results; uploads via pre-signed URLs; resumable multipart
Webhooks: HMAC + timestamp, at-least-once, event IDs, thin events, backoff + DLQ, Standard Webhooks/CloudEvents
Security: OAuth 2.1 + PKCE, client credentials, short-lived JWTs (validate iss/aud/exp), mTLS, SMART on FHIR;
          object-level authZ in services (BOLA #1), size limits, no PHI in URLs, audit logs; OWASP API Top 10
DX: contract-first OpenAPI 3.1, linting (Spectral), breaking-change checks, SDKs, sandbox, changelog
```

---

### Suggested next topics (in order)
1. Database scaling (replication, partitioning/sharding, read replicas)
2. Consistency models & distributed transactions (CAP, PACELC, sagas, outbox, CDC)
3. Message queues & event streaming (Kafka, RabbitMQ, SQS, delivery semantics)
4. Real-time communication (WebSockets, SSE, WebTransport, long polling)
5. Authentication & authorization deep dive (OAuth 2.1, OIDC, JWT, Zanzibar-style authZ)
