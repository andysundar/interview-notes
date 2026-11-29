# HTTP/1.1 vs HTTP/2 vs HTTP/3: System Design Notes

> Goal: understand what stays the same across HTTP versions (semantics), what changes (wire format and transport), and how those changes affect latency, infrastructure, API design and security.
>
> Progression: **HTTP Semantics (shared by all versions) → Caching → HTTP/1.1 → HTTP/2 → HTTP/3 → Side-by-Side Comparison → Infrastructure & Deployment → API Protocols on HTTP (REST, gRPC, GraphQL, streaming) → Security → Interview Q&A**
>
> Related notes: `tcp-system-design-notes.md` (HOL blocking, slow start), `udp-quic-http3-system-design-notes.md` (QUIC internals), `tls-system-design-notes.md` (handshake, ALPN).

---

## 1. Core Idea: Semantics vs Wire Format

Since the 2022 rewrite of the HTTP RFCs, HTTP is defined in layers:

| Layer | RFC | Shared by |
|---|---|---|
| **HTTP Semantics** (methods, status codes, headers, content negotiation, auth, ranges) | **RFC 9110** | All versions |
| **HTTP Caching** | **RFC 9111** | All versions |
| HTTP/1.1 message syntax | RFC 9112 | HTTP/1.1 |
| HTTP/2 | RFC 9113 (+ HPACK RFC 7541) | HTTP/2 |
| HTTP/3 | RFC 9114 (+ QPACK RFC 9204) | HTTP/3 |

**Key interview point:** a `GET /orders/42` with `Cache-Control` and a `200 OK` means exactly the same thing in all three versions. Applications rarely change when upgrading; **what changes is how bytes travel**: text vs binary framing, one request at a time vs multiplexing, TCP vs QUIC.

---

## 2. HTTP Semantics (applies to all versions)

### 2.1 Methods
| Method | Safe | Idempotent | Cacheable | Typical use |
|---|---|---|---|---|
| GET | ✅ | ✅ | ✅ | Read a resource |
| HEAD | ✅ | ✅ | ✅ | Headers only (existence, size, ETag) |
| OPTIONS | ✅ | ✅ | ❌ | Capabilities; **CORS preflight** |
| POST | ❌ | ❌ | Rarely | Create, actions, non-idempotent operations |
| PUT | ❌ | ✅ | ❌ | Replace a resource at a known URI |
| PATCH | ❌ | ❌ (can be made so) | ❌ | Partial update |
| DELETE | ❌ | ✅ | ❌ | Remove |
| **QUERY** (RFC 10008, 2026) | ✅ | ✅ | ✅ (cache key includes the body) | Read-only query whose input goes in the **request body** (complex search/filter) |

- **Safe** = no intended side effects. **Idempotent** = repeating it has the same effect as doing it once.
- **Why it matters in design:** clients, proxies and load balancers may **automatically retry idempotent requests** on connection failure. For non-idempotent operations (payments, order creation), use an **`Idempotency-Key` header** stored server-side so retries are safe.

### 2.1.1 The QUERY method (RFC 10008, Proposed Standard, June 2026)

**Problem it solves:** complex read-only queries (search filters, GraphQL, SQL/JSONPath-like queries, FHIR searches with many parameters) don't fit well in either existing method:

| Option | Problem |
|---|---|
| `GET /search?q=...&filter=...` | URL length limits across proxies/servers/CDNs (only ~8,000 bytes guaranteed), awkward encoding of structured input, query params end up in access logs and browser history (leaks PII/PHI) |
| `GET` with a body | Body has **no defined semantics** for GET; proxies, caches and libraries may drop or reject it |
| `POST /search` with a body | Works, but intermediaries can't tell it's read-only → **no automatic retries, no caching**, looks like a state change |

**QUERY = GET's semantics (safe, idempotent, cacheable) + POST's ability to carry a body.**

```
QUERY /patients HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json

{ "filter": { "birthDate": { "gte": "1980-01-01" }, "condition": "E11" },
  "sort": "-lastVisit", "limit": 50 }

HTTP/1.1 200 OK
Content-Type: application/json
Content-Location: /patients/queries/7f3a          ← optional: URI for this query's results
Location: /patients/queries/7f3a/def              ← optional: URI for the query itself (re-run with GET)
```

| Aspect | GET | QUERY | POST |
|---|---|---|---|
| Safe | ✅ | ✅ | Not necessarily |
| Idempotent | ✅ | ✅ | Not necessarily |
| Cacheable | ✅ | ✅ (cache key **must include the body**) | Rarely, only for later GET/HEAD |
| Request body | No defined semantics | Expected; meaning defined by the resource | Expected |
| Safe to auto-retry | ✅ | ✅ | ❌ |

Key details:
- **`Accept-Query` response header** advertises which query formats a resource accepts, e.g. `Accept-Query: "application/jsonpath", application/sql`.
- **Caching:** caches must include the request content in the cache key and should normalize it first (remove content encoding, normalize JSON formatting) to improve hit ratio.
- Server can return `Location` / `Content-Location` so the query or its results can later be fetched with a plain **GET** (shareable, bookmarkable).
- `204 No Content` can represent "query succeeded, no results"; `415` for unsupported query media type.
- **CORS:** QUERY is not a "simple" method, so browsers always send a preflight `OPTIONS`.

**Adoption caveats (system design):** it's newly standardized, so support varies across HTTP client libraries, frameworks, API gateways, WAFs, CDNs and OpenAPI tooling. Some intermediaries may block unknown methods or not cache them. In a design, say: "QUERY is the standards-track answer; I'd verify gateway/CDN support and keep `POST /search` as a fallback."

**Where it fits:** search APIs, analytics/reporting queries, GraphQL queries (making them cacheable without persisted queries), and FHIR-style searches with long parameter lists (FHIR today uses `POST [base]/[type]/_search` for this).

### 2.2 Status codes to know
| Code | Meaning | Design notes |
|---|---|---|
| 200 OK / 201 Created / 202 Accepted / 204 No Content | Success | 202 for async jobs (return a status URL) |
| 206 Partial Content | Range response | Resumable downloads, video seeking |
| 301 / 308 | Permanent redirect | 308 preserves method + body |
| 302 / 307 | Temporary redirect | 307 preserves method + body |
| 304 Not Modified | Conditional GET hit | Saves bandwidth (ETag / Last-Modified) |
| 400 / 401 / 403 / 404 | Bad request / unauthenticated / forbidden / not found | 401 = "who are you?", 403 = "I know you, but no" |
| 409 Conflict / 412 Precondition Failed | Concurrency conflicts | Optimistic locking with `If-Match` + ETag |
| 413 / 414 / 431 | Body / URI / headers too large | Proxy/server limits |
| 421 Misdirected Request | Wrong server for this host | Relevant with HTTP/2 connection coalescing |
| 425 Too Early | Refused 0-RTT data | TLS 1.3 / QUIC replay protection |
| **429 Too Many Requests** | Rate limited | Send `Retry-After` |
| 500 / 502 / 503 / 504 | Server error / bad gateway / unavailable / gateway timeout | 502/504 usually come from a proxy or LB; 503 + `Retry-After` for load shedding |

### 2.3 Headers that matter in system design
| Header | Purpose |
|---|---|
| `Host` (HTTP/1.1) / `:authority` (HTTP/2, 3) | Virtual hosting, routing |
| `Content-Type`, `Accept`, `Content-Encoding`, `Accept-Encoding` | Content negotiation; compression (gzip, **br**, zstd) |
| `Content-Length` / `Transfer-Encoding: chunked` (1.1 only) | Message framing |
| `Cache-Control`, `ETag`, `Last-Modified`, `Vary`, `Age` | Caching |
| `If-None-Match`, `If-Modified-Since`, `If-Match` | Conditional requests, optimistic concurrency |
| `Range`, `Accept-Ranges`, `Content-Range` | Partial content |
| `Authorization`, `WWW-Authenticate` | Auth (Bearer tokens, Basic) |
| `X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded` | Client info through proxies |
| `traceparent`, `tracestate` | **W3C Trace Context** for distributed tracing (OpenTelemetry) |
| `Retry-After` | Back-off guidance for 429/503 |
| `Strict-Transport-Security` | Force HTTPS (HSTS) |
| `Alt-Svc` | Advertise HTTP/3 |
| `Idempotency-Key` | Safe retries of POST (emerging standard) |
| `Connection`, `Keep-Alive`, `Upgrade` | **HTTP/1.1 only** — forbidden (hop-by-hop) in HTTP/2 and HTTP/3 |

---

## 3. HTTP Caching (applies to all versions)

### Cache layers
```
Browser cache → Service worker → CDN edge → Reverse proxy (Varnish/NGINX) → App cache → DB
```

### `Cache-Control` directives
| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N seconds (browser + shared caches) |
| `s-maxage=N` | Override for shared caches (CDN) |
| `no-cache` | Store, but **revalidate** before each use (not "don't cache"!) |
| `no-store` | Never store (sensitive data, e.g., PHI, banking pages) |
| `private` | Only the browser may cache (user-specific responses) |
| `public` | Shared caches may store, even with auth |
| `must-revalidate` | Don't serve stale after expiry |
| `stale-while-revalidate=N` | Serve stale while refreshing in background → hides origin latency |
| `stale-if-error=N` | Serve stale if origin fails → resilience |
| `immutable` | Never revalidate (fingerprinted assets like `app.3f9a2c.js`) |

### Validation
```
First:  GET /logo.png        → 200, ETag: "abc123", Cache-Control: max-age=60
Later:  GET /logo.png
        If-None-Match: "abc123" → 304 Not Modified (no body)
```

### `Vary`
Tells caches which request headers change the response (`Vary: Accept-Encoding`, `Vary: Accept-Language`). Over-using `Vary` (e.g., `Vary: User-Agent`, `Vary: Cookie`) destroys cache hit ratio.

### Patterns
- **Static assets:** fingerprinted filenames + `Cache-Control: public, max-age=31536000, immutable`.
- **HTML:** short or `no-cache` + ETag, so deploys appear quickly.
- **APIs:** usually `private` or `no-store` for user data; public catalog data can use `s-maxage` + `stale-while-revalidate` at the CDN.
- **Invalidation:** CDN purge APIs, surrogate keys / cache tags (Fastly, Cloudflare), or versioned URLs (preferred).

---

## 4. HTTP/1.1 (1997, current spec RFC 9112)

### Message format (text)
```
GET /api/orders/42 HTTP/1.1\r\n
Host: api.example.com\r\n
Accept: application/json\r\n
Authorization: Bearer eyJ...\r\n
\r\n

HTTP/1.1 200 OK\r\n
Content-Type: application/json\r\n
Content-Length: 27\r\n
Cache-Control: private, max-age=0\r\n
\r\n
{"id":42,"status":"shipped"}
```

### Features (vs HTTP/1.0)
| Feature | Effect |
|---|---|
| **Persistent connections (keep-alive) by default** | Reuse TCP connection for multiple requests |
| **`Host` header mandatory** | Many sites on one IP (virtual hosting) |
| **Chunked transfer encoding** | Stream responses of unknown length |
| Pipelining | Send several requests without waiting — **responses must return in order**; broken by proxies and HOL blocking → **disabled in all browsers** |
| Caching, range requests, content negotiation | Foundation of the modern web |
| `Upgrade` header | Switch protocols (WebSocket, h2c) |

### Message framing (how a receiver knows where a message ends)
1. `Content-Length: N`, or
2. `Transfer-Encoding: chunked` (hex length + data per chunk, `0` terminates), or
3. Connection close (HTTP/1.0 style).

Ambiguity between `Content-Length` and `Transfer-Encoding` when proxies disagree → **HTTP request smuggling** (see §13).

### Limitations
| Limitation | Impact |
|---|---|
| **One outstanding request per connection** | Request N+1 waits for response N (application-level HOL blocking) |
| Browsers open **~6 connections per origin** | More TCP + TLS handshakes, slow starts, server sockets |
| **Verbose, repeated text headers** | Cookies + UA + auth headers sent on every request (often 500 B–2 KB+) |
| No prioritization | Critical CSS competes with images |
| No server-initiated data | Polling, long polling, SSE, or WebSockets needed |

### HTTP/1.1-era workarounds (now mostly anti-patterns under HTTP/2+)
| Workaround | Why it existed | Under HTTP/2/3 |
|---|---|---|
| **Domain sharding** (`img1.`, `img2.` subdomains) | Get more than 6 parallel connections | ❌ Hurts — breaks multiplexing, extra DNS + TLS handshakes |
| **Concatenation / bundling** (one giant JS/CSS) | Fewer requests | ⚠️ Moderate bundling still OK, but huge bundles hurt caching granularity |
| **Image sprites** | Fewer requests | ❌ Unnecessary |
| **Inlining** (data URIs, inline CSS) | Avoid a round trip | ⚠️ Only for truly critical small resources |
| Cookie-less static domains | Avoid sending cookies | Less important (header compression) |

### Where HTTP/1.1 is still used
- Many **backend / origin connections** (LB → app server, CDN → origin).
- Simple tools, scripts, embedded/IoT devices, legacy enterprise and healthcare integrations (HL7 FHIR servers commonly speak 1.1).
- WebSockets (classic `Upgrade` mechanism — RFC 8441 adds WebSockets over HTTP/2, RFC 9220 over HTTP/3).

---

## 5. HTTP/2 (2015, current spec RFC 9113)

Origin: Google's **SPDY** experiment. Goal: fix HTTP/1.1 performance **without changing semantics**.

### 5.1 Binary framing layer
```
+-----------------------------------------------+
| Length (24 bits)                              |
+---------------+-------------------------------+
| Type (8)      | Flags (8)                     |
+-+-------------+-------------------------------+
|R| Stream Identifier (31 bits)                 |
+-+---------------------------------------------+
| Frame Payload                                 |
+-----------------------------------------------+
```
| Frame type | Purpose |
|---|---|
| `HEADERS` (+ `CONTINUATION`) | Request/response headers (HPACK-compressed) |
| `DATA` | Body |
| `SETTINGS` | Connection parameters (max concurrent streams, window size, frame size) |
| `WINDOW_UPDATE` | Flow control credit |
| `RST_STREAM` | Cancel one stream without closing the connection |
| `PING` | Liveness / RTT measurement (keepalive) |
| `GOAWAY` | Graceful connection shutdown: "I won't accept streams above ID N" |
| `PRIORITY` | Old priority scheme (deprecated) |
| `PUSH_PROMISE` | Server push (deprecated in practice) |

### 5.2 Streams & multiplexing
```
One TCP connection
├── Stream 1: GET /index.html   [HEADERS][DATA][DATA]
├── Stream 3: GET /app.js       [HEADERS][DATA]
├── Stream 5: GET /style.css    [HEADERS][DATA][DATA][DATA]
└── Frames interleaved on the wire: H1 H3 D1 H5 D3 D5 D1 D5 ...
```
- **Stream** = one request/response exchange, identified by an ID (client-initiated = odd, server-initiated = even).
- Many streams run **concurrently over one connection** → no application-level HOL blocking, no need for 6 connections.
- `SETTINGS_MAX_CONCURRENT_STREAMS` (commonly 100–250) limits parallelism per connection.
- Streams are cheap: **cancelling** one request (`RST_STREAM`) doesn't kill the connection — unlike HTTP/1.1, where cancelling usually means closing the TCP connection.

### 5.3 HPACK header compression
- **Static table** (61 common header name/value pairs).
- **Dynamic table** (per connection) of previously sent headers → repeated headers become a 1–2 byte index.
- **Huffman encoding** for literal strings.
- Typical savings: **85–90%** header bytes on repeated requests.
- Designed to resist CRIME-style compression attacks (no cross-header compression of secrets); sensitive headers can be marked "never indexed".
- Dynamic table needs **in-order processing** of header blocks across streams — fine on TCP, but the reason HTTP/3 needed QPACK.

### 5.4 Flow control
- Per stream **and** per connection, using `WINDOW_UPDATE` (initial window 65,535 bytes).
- Lets a receiver throttle one large download without stalling other streams.
- Misconfigured small windows → throughput limited on high-RTT paths (same BDP math as TCP). gRPC and proxies often raise them (BDP-based dynamic windows).

### 5.5 Prioritization
- Original: dependency tree with weights — complex, inconsistently implemented → **deprecated** in RFC 9113.
- Replacement: **Extensible Priorities (RFC 9218)** — `Priority: u=0..7, i` header/frame (urgency + incremental), shared with HTTP/3.

### 5.6 Server Push (dead)
- Server sends resources before the client asks (`PUSH_PROMISE`).
- Problems: pushed resources often already cached → wasted bandwidth; hard to get right.
- **Chrome removed support (2022)**. Use **`103 Early Hints`** + `Link: rel=preload` instead.

### 5.7 Connection coalescing
- A browser can reuse one HTTP/2 connection for **multiple hostnames** if they resolve to the same IP and the TLS certificate covers both names (SAN).
- Saves handshakes (e.g., `www.example.com` and `static.example.com` on one CDN connection).
- If the server can't actually serve that host → it returns **`421 Misdirected Request`**.

### 5.8 Negotiation
- **h2** (over TLS): negotiated via **ALPN** in the TLS handshake → no extra round trip. Browsers only support h2 over TLS.
- **h2c** (cleartext): via `Upgrade: h2c` or prior knowledge — used inside data centers (e.g., gRPC without TLS, Envoy ↔ service).

### 5.9 HTTP/2's remaining problem: TCP head-of-line blocking
```
One TCP connection carrying streams A, B, C.
Packet carrying part of stream B is lost:
→ TCP holds ALL subsequent bytes until retransmission
→ streams A and C stall too, even though their data arrived
```
- With 1–2% packet loss (common on mobile), HTTP/2 on a single connection can perform **worse than HTTP/1.1** with 6 connections (one loss halves the only congestion window; six connections have six independent windows).
- Also: one connection = one TCP congestion window → slow start affects everything.
- **This is the core motivation for HTTP/3.**

### 5.10 Header & lifecycle rules (differences from 1.1)
- Header names **must be lowercase**.
- **Pseudo-headers**: `:method`, `:scheme`, `:authority`, `:path` (request), `:status` (response).
- **No** `Connection`, `Keep-Alive`, `Transfer-Encoding: chunked`, `Upgrade` (framing makes them unnecessary).
- Graceful shutdown with `GOAWAY` → critical for zero-downtime deploys behind load balancers.

---

## 6. HTTP/3 (2022, RFC 9114)

> Details of QUIC are in `udp-quic-http3-system-design-notes.md`. Summary here for comparison.

HTTP/3 = **HTTP semantics mapped onto QUIC streams**, over UDP.

| Aspect | HTTP/3 behavior |
|---|---|
| Transport | **QUIC over UDP** (port 443) |
| Streams | Provided by QUIC; each request = one bidirectional QUIC stream |
| HOL blocking | **Eliminated across streams** (a loss only delays the affected stream) |
| Header compression | **QPACK** (HPACK redesigned to avoid cross-stream blocking) |
| Encryption | **Mandatory TLS 1.3**, built into QUIC |
| Handshake | **1 RTT** (transport + TLS combined); **0-RTT** on resumption (idempotent requests only) |
| Connection migration | Survives IP/port changes (Wi-Fi ↔ cellular) via Connection IDs |
| Framing | HTTP/3 frames (`HEADERS`, `DATA`, `SETTINGS`, `GOAWAY`) — flow control, stream reset and priority signals moved into QUIC |
| Discovery | `Alt-Svc: h3=":443"` header or DNS **HTTPS/SVCB** records; browsers race with TCP and fall back |
| Priorities | RFC 9218 Extensible Priorities |

### When HTTP/3 helps most
- **Mobile and lossy networks** (HOL blocking removal, faster loss recovery).
- **High-latency users** (fewer handshake round trips).
- **Users switching networks** (connection migration).
- **Many parallel resources** on a page.

### When it helps little
- Inside data centers: low RTT, near-zero loss → TCP + HTTP/2 is efficient and cheaper in CPU.
- Already-warm long-lived connections with little loss.

### Costs
- Higher CPU per byte (user-space stack, UDP processing) — improving with GSO/GRO.
- UDP 443 blocked on some networks → must keep TCP fallback.
- Load balancers need UDP + QUIC (Connection ID) awareness.
- Less mature observability (use qlog).

---

## 7. Side-by-Side Comparison

| Aspect | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Year (first RFC) | 1997 | 2015 | 2022 |
| Transport | TCP | TCP | **QUIC (UDP)** |
| Encryption | Optional (TLS) | Optional by spec; **TLS-only in browsers** | **Always TLS 1.3** |
| Format | **Text** | **Binary frames** | Binary frames (on QUIC streams) |
| Multiplexing | ❌ (1 request at a time per connection) | ✅ Streams over 1 TCP connection | ✅ Independent QUIC streams |
| Connections per origin (browser) | ~6 | 1 | 1 |
| App-level HOL blocking | ✅ Yes | ❌ No | ❌ No |
| **Transport-level HOL blocking** | Per connection | ✅ **Yes (all streams stall)** | ❌ **No (per stream only)** |
| Header compression | None | HPACK | QPACK |
| Prioritization | None | Tree (deprecated) → RFC 9218 | RFC 9218 |
| Server push | ❌ | Spec'd, effectively dead | Spec'd, effectively unused |
| Setup cost (new connection) | TCP 1 RTT + TLS 1–2 RTT | Same as 1.1 (TCP + TLS) | **1 RTT (0-RTT resumed)** |
| Connection migration | ❌ | ❌ | ✅ |
| Request cancellation | Close connection | `RST_STREAM` | QUIC stream reset |
| Negotiation | Default | ALPN `h2` (or `h2c` cleartext) | `Alt-Svc` / DNS HTTPS record, ALPN `h3` |
| Middlebox compatibility | Excellent | Good | UDP may be blocked |
| CPU cost | Low | Low | Higher |
| Debuggability | Easiest (telnet/curl readable) | Needs tools (binary) | Hardest (encrypted transport; qlog) |
| Best fit | Simple clients, legacy, origin hops | Browsers, **gRPC**, service-to-service | **Mobile/lossy/high-RTT** user traffic at the edge |

### Latency illustration: loading 20 resources at 100 ms RTT, fresh connection
```
HTTP/1.1: 6 connections × (TCP + TLS handshakes), then ~4 sequential rounds of requests
          → roughly 2 RTT setup + ~4 RTT of requests = ~600 ms+ (plus slow start on each)
HTTP/2:   1 connection: 2 RTT setup + ~1 RTT for all requests (multiplexed)
          → ~300 ms (but any packet loss stalls everything)
HTTP/3:   1 RTT setup (0 on resumption) + ~1 RTT requests
          → ~200 ms (and loss only stalls the affected stream)
```
(Simplified — ignores slow start, server time and bandwidth.)

---

## 8. Infrastructure & Deployment

### 8.1 Typical modern topology
```
Browser / mobile app
   │ HTTP/3 (QUIC) with fallback to HTTP/2 over TLS
   ▼
CDN / Edge (TLS termination, caching, WAF)
   │ HTTP/2 or HTTP/1.1 over TLS (pooled, warm connections)
   ▼
Load balancer / API gateway (ALB, Envoy, NGINX, Azure App Gateway)
   │ HTTP/1.1 or HTTP/2 (h2c or TLS)
   ▼
Services (Kestrel, Spring Boot, Go, Node)
   │ gRPC = HTTP/2 between services
   ▼
Other services
```
**Each hop can use a different HTTP version.** Proxies translate: e.g., an HTTP/3 client request becomes HTTP/1.1 to the origin.

### 8.2 Load balancing implications
| Issue | Explanation | Mitigation |
|---|---|---|
| **L4 LB + long-lived HTTP/2 connections** | L4 balances *connections*; one HTTP/2 connection carries thousands of requests → hot backends, new pods get no traffic | Use **L7 (request-level) balancing**: Envoy, ALB, mesh; or client-side LB; set **max connection age** so clients reconnect |
| **gRPC behind Kubernetes Service (kube-proxy)** | Same problem: kube-proxy is L4 → all RPCs go to one pod | Headless service + client-side LB, or service mesh / Envoy / Linkerd (L7) |
| Proxy downgrades to HTTP/1.1 upstream | Loses multiplexing; needs connection pools to origin | Enable HTTP/2 to upstream where supported |
| GOAWAY handling during deploys | Clients must retry streams above the last processed ID | Proper graceful shutdown; LB connection draining |
| HTTP/3 needs UDP | NLB/LB must forward UDP 443 and ideally route on QUIC Connection IDs | Use CDN/edge for HTTP/3 termination |

### 8.3 Server & framework support (examples)
| Component | HTTP/2 | HTTP/3 |
|---|---|---|
| NGINX | ✅ | ✅ (newer versions) |
| Envoy | ✅ | ✅ |
| HAProxy | ✅ | ✅ |
| Caddy | ✅ | ✅ (on by default) |
| ASP.NET Core **Kestrel** | ✅ | ✅ (via MsQuic) |
| Java (Netty, Jetty, Tomcat, Spring Boot) | ✅ | Jetty / Netty incubator support; less mainstream |
| Cloud CDNs (Cloudflare, Akamai, Fastly, CloudFront, Azure Front Door) | ✅ | ✅ |
| AWS ALB | ✅ (clients and targets) | ❌ client-side HTTP/3 (use CloudFront in front) |

(Verify current versions/support before relying on specifics — this changes frequently.)

### 8.4 Connection & timeout settings to think about
- **Keep-alive / idle timeouts**: client pool idle timeout < server idle timeout < LB idle timeout ordering, to avoid racing on closed connections.
- **HTTP/2 `MAX_CONCURRENT_STREAMS`**: too low → client queues requests; too high → a single client can monopolize server resources.
- **HTTP/2 PING keepalive** (gRPC keepalive) to detect dead connections and keep NAT/LB state alive.
- **Header size limits** (431 errors from large cookies/JWTs) — align limits across CDN, LB, and server.
- **Request timeouts and deadlines** propagated across hops.

---

## 9. API Protocols Built on HTTP

| Style | HTTP version | Notes |
|---|---|---|
| **REST / JSON** | Any (1.1 most common to origins) | Resource-oriented, cacheable GETs, idempotency matters; FHIR APIs are RESTful |
| **gRPC** | **HTTP/2 required** (HTTP/3 experimental in some stacks) | Protobuf, streaming (unary, server, client, bidi), deadlines, metadata in headers, status in **trailers** → needs end-to-end HTTP/2 trailer support |
| **gRPC-Web** | HTTP/1.1 or 2 | Browsers can't access HTTP/2 trailers/frames directly → proxy (Envoy) translates |
| **GraphQL** | Any | Usually POST to one endpoint → **breaks HTTP caching** (use persisted queries + GET for cacheability) |
| **Server-Sent Events (SSE)** | 1.1 / 2 / 3 | One-way server → client stream over a normal response; on HTTP/1.1 counts against the 6-connection limit, on HTTP/2+ it's just a stream. Popular for **LLM token streaming** |
| **WebSockets** | 1.1 Upgrade (RFC 6455); over HTTP/2 (RFC 8441); over HTTP/3 (RFC 9220) | Full-duplex messages; classic 1.1 upgrade still most common |
| **WebTransport** | HTTP/3 (with HTTP/2 fallback draft) | Multiple streams + unreliable datagrams; successor candidate to WebSockets |
| **Long polling** | Any | Fallback for real-time when nothing else works |

### gRPC and HTTP/2 specifics worth knowing
- Each RPC = one HTTP/2 stream; method in `:path` (`/package.Service/Method`).
- `grpc-timeout` header carries deadlines; `grpc-status` in trailers.
- Streams enable bidirectional streaming over one connection.
- Pitfalls: L4 load balancing imbalance (see §8.2), proxies that strip trailers, connection-level flow control limiting throughput for large messages, max message size defaults (4 MB in many implementations).

---

## 10. Version Negotiation Summary

```
Client connects TCP + TLS
  ClientHello ALPN: [h2, http/1.1]
  Server picks:     h2        → HTTP/2
                    http/1.1  → HTTP/1.1

Server response includes  Alt-Svc: h3=":443"; ma=86400
  → next connection: client tries QUIC (ALPN h3) on UDP 443,
    often racing TCP; falls back to h2 if UDP fails

Or DNS: example.com HTTPS 1 . alpn="h3,h2"
  → client can try HTTP/3 on the very first connection

Cleartext:
  HTTP/1.1 → Upgrade: h2c   (rarely used)
  Prior knowledge h2c       (internal services, gRPC without TLS)
```

---

## 11. Performance Best Practices by Version

### Universal
- Reuse connections (keep-alive, pooling).
- Compress text (Brotli/zstd for static, gzip fallback).
- Cache aggressively with fingerprinted assets; use `stale-while-revalidate`.
- Use a CDN close to users.
- Minimize redirects (each costs ≥1 RTT, more if cross-origin).
- Keep cookies and headers small.
- Use `103 Early Hints` / `preload` / `preconnect` for critical resources.

### HTTP/1.1
- Bundle critical resources, limit request count.
- Keep-alive on; sharding only if absolutely stuck on 1.1 (usually not worth it).

### HTTP/2
- **Undo domain sharding**; serve from as few origins as possible (enable connection coalescing with SAN certs).
- Moderate bundling — granular modules cache better.
- Set sensible `MAX_CONCURRENT_STREAMS` and flow-control windows.
- Use L7 load balancing for long-lived connections.

### HTTP/3
- Enable at the CDN/edge first; advertise via `Alt-Svc` and DNS HTTPS records.
- Open UDP 443 end to end where terminated.
- Monitor HTTP/3 adoption %, fallback rate, and latency by network type.

### Measuring
- Browser DevTools "Protocol" column (h2, h3), WebPageTest, Lighthouse.
- `curl --http2` / `curl --http3 -w "%{http_version} %{time_connect} %{time_appconnect} %{time_starttransfer}"`.
- RUM metrics: TTFB, LCP, error rates split by protocol.

---

## 12. Choosing a Version: Decision Guide

| Situation | Choice |
|---|---|
| Public website / SPA / mobile API, edge | **HTTP/3 + HTTP/2 fallback** at the CDN |
| Browser ↔ origin without CDN | HTTP/2 over TLS (add HTTP/3 if infrastructure supports UDP/QUIC) |
| Service-to-service RPC | **gRPC over HTTP/2** (or HTTP/1.1 REST with pooling for simplicity) |
| CDN → origin | HTTP/1.1 or HTTP/2 with warm pooled connections |
| IoT / constrained devices | HTTP/1.1 (or MQTT/CoAP instead of HTTP) |
| Legacy integrations (hospital systems, partners) | HTTP/1.1, often with mTLS |
| Real-time bidirectional browser communication | WebSockets today; WebTransport (HTTP/3) where supported |
| Token streaming (LLM responses) | SSE over HTTP/2 or HTTP/3 |

---

## 13. Security Considerations

| Issue | Version | Details | Mitigation |
|---|---|---|---|
| **Request smuggling** | Mostly 1.1 (and 2→1.1 downgrades) | Front-end and back-end disagree on message boundaries (`Content-Length` vs `Transfer-Encoding`) → attacker hides a second request inside the first (cache poisoning, auth bypass, session hijack) | Reject ambiguous requests, normalize at the edge, use HTTP/2 end-to-end, same parsing rules on all hops, keep proxies patched |
| **H2 → H1 downgrade smuggling** | 2 → 1.1 | Front-end accepts HTTP/2, re-serializes to HTTP/1.1 with injected headers (e.g., CRLF in header values) | Strict header validation at the proxy |
| **HTTP/2 Rapid Reset (CVE-2023-44487)** | 2 | Attacker opens streams and immediately cancels them (`RST_STREAM`) → huge request rate without hitting concurrency limits; record-breaking DDoS attacks in 2023 (hundreds of millions of requests/sec) | Patched servers/proxies, limit reset rates per connection, close abusive connections |
| **CONTINUATION flood (2024)** | 2 | Endless `CONTINUATION` frames exhaust memory/CPU before headers complete | Patched implementations; header size limits |
| HPACK bomb / header DoS | 2 / 3 | Small compressed headers expand massively | Limit decoded header list size (`SETTINGS_MAX_HEADER_LIST_SIZE`) |
| Slowloris | 1.1 (and others) | Hold connections open by sending headers slowly | Header/body timeouts, connection limits, reverse proxy buffering |
| 0-RTT replay | 3 (and TLS 1.3) | Replayed early requests | Only idempotent requests; `425 Too Early` |
| UDP amplification | 3 | Spoofed sources | QUIC 3× anti-amplification limit, Retry tokens |
| Cleartext HTTP | All | Interception, injection | HTTPS everywhere + HSTS |
| Large headers / cookies | All | 431 errors, memory pressure | Size limits; slim JWTs/cookies |
| Hop-by-hop header abuse | 1.1 | `Connection: X-Auth-User` strips headers at proxies | Proxies must sanitize |

---

## 14. Interview Usage: Where HTTP Versions Come Up

1. **"Design a high-traffic web app / news site / e-commerce frontend"** → CDN with HTTP/3 + HTTP/2 fallback, caching headers, fingerprinted assets, stale-while-revalidate, Early Hints.
2. **"Design a microservices backend"** → gRPC over HTTP/2 internally, L7 load balancing (Envoy/mesh) because of long-lived connections, deadlines, retries only for idempotent calls.
3. **"Design a mobile app backend for users on flaky networks"** → HTTP/3 at the edge (no HOL blocking, connection migration, 0-RTT for safe GETs), small payloads, idempotency keys.
4. **"Design chat / live updates / LLM streaming"** → WebSockets vs SSE vs WebTransport, effect of HTTP/2 multiplexing on SSE connection limits.
5. **"Why are our gRPC services unbalanced?"** → L4 balancing of HTTP/2 connections.
6. **"How do you do zero-downtime deploys?"** → GOAWAY, connection draining, keep-alive timeouts, retries on idempotent requests.
7. **Healthcare (FHIR) integrations** → REST over HTTP/1.1 or HTTP/2 with TLS/mTLS, `If-Match`/ETags for versioned resource updates (FHIR uses `ETag: W/"versionId"`), `Prefer` header, `_summary` and paging for payload size.

### Phrases to have ready
- "HTTP semantics are shared across versions; only the framing and transport change."
- "HTTP/2 removed head-of-line blocking at the HTTP layer through multiplexing, but TCP still blocks all streams on a lost packet; HTTP/3 fixes that with QUIC streams."
- "Domain sharding and sprites were HTTP/1.1 workarounds; under HTTP/2 they hurt performance."
- "Because HTTP/2 multiplexes many requests on one long-lived connection, I need request-level (L7) load balancing."
- "I'd terminate HTTP/3 at the CDN and use HTTP/2 or gRPC inside the data center."
- "Retries are safe for idempotent methods; for POSTs I'd use an Idempotency-Key."

---

## 15. Practice Questions (with short answers)

**Q1. What problem did HTTP/2 solve, and what problem remained?**
It replaced one-request-at-a-time connections with multiplexed streams and compressed headers (HPACK), so one connection serves many concurrent requests. TCP-level head-of-line blocking remained: one lost packet stalls all streams.

**Q2. Why can HTTP/2 be slower than HTTP/1.1 on lossy mobile networks?**
HTTP/2 uses one TCP connection; a loss stalls every stream and halves the single congestion window. HTTP/1.1's six connections have independent windows and stalls.

**Q3. What changed in HTTP/3 besides the transport?**
QPACK replaced HPACK to avoid cross-stream blocking; stream management and flow control moved into QUIC; TLS 1.3 is mandatory; discovery via Alt-Svc/DNS; connection migration and 1-RTT/0-RTT setup.

**Q4. Should you still use domain sharding?**
No. With HTTP/2/3 it adds DNS lookups and handshakes and prevents multiplexing on one connection. Consolidate onto one origin (or rely on connection coalescing).

**Q5. Why does gRPC require HTTP/2?**
It relies on multiplexed streams (including bidirectional streaming), binary framing, and **trailers** to send the final status after the response body.

**Q6. Your gRPC clients send all traffic to one pod after scaling out. Why?**
HTTP/2 connections are long-lived; an L4 load balancer (kube-proxy) only balances new connections. Use an L7 proxy/mesh, client-side load balancing, or a max connection age.

**Q7. What is HTTP request smuggling?**
Proxies and backends disagree on where a request ends (Content-Length vs Transfer-Encoding), letting an attacker inject a hidden request. Mitigate by normalizing/rejecting ambiguous requests and using consistent parsing or HTTP/2 end to end.

**Q8. What was the HTTP/2 Rapid Reset attack?**
Clients open and immediately reset streams in a tight loop, generating enormous request rates without exceeding concurrent stream limits. Patched by rate-limiting stream resets and closing abusive connections.

**Q9. Why was HTTP/2 server push abandoned and what replaced it?**
It often pushed already-cached resources, wasted bandwidth and was hard to tune. Replaced by `103 Early Hints` with `Link: rel=preload`.

**Q10. How does a client know it can use HTTP/3?**
`Alt-Svc: h3=":443"` in an earlier HTTP/1.1 or HTTP/2 response, or a DNS HTTPS record advertising `alpn="h3"`. Clients usually race QUIC and TCP and fall back to HTTP/2.

**Q11. What does `Cache-Control: no-cache` mean?**
The response may be stored, but must be revalidated with the origin (e.g., via ETag) before each reuse. `no-store` means never store.

**Q12. How do you make a POST retry-safe?**
Client sends a unique `Idempotency-Key`; the server stores the key with the result and returns the same result for duplicates instead of re-executing.

**Q13. When would you NOT bother with HTTP/3?**
Internal service-to-service traffic in a data center (low RTT/loss, CPU cost, tooling), or when infrastructure can't pass UDP. HTTP/2 or HTTP/1.1 with pooling is sufficient.

**Q14. SSE vs WebSockets for streaming LLM tokens?**
SSE: simple one-way server → client stream over standard HTTP, works with proxies/CDNs and HTTP/2 multiplexing, automatic reconnect. WebSockets: needed for full-duplex low-latency bidirectional messaging. For token streaming, SSE is usually enough.

**Q15. Your search API needs complex structured filters that exceed URL limits. GET, POST or QUERY?**
QUERY (RFC 10008): it carries the filter in the body like POST but stays safe, idempotent and cacheable like GET, so retries and caching work and sensitive parameters stay out of URLs and logs. Check that clients, gateways and CDNs support it; keep `POST /search` as a fallback.

---

## 16. One-Page Cheat Sheet

```
Semantics (RFC 9110) + Caching (RFC 9111) are shared by HTTP/1.1, /2, /3.
Safe: GET HEAD OPTIONS QUERY. Idempotent: + PUT DELETE. POST needs Idempotency-Key for safe retries.
QUERY (RFC 10008): safe + idempotent + cacheable, query in the body; cache key includes body; Accept-Query header.
Caching: max-age, s-maxage, no-cache (=revalidate), no-store, private, immutable, SWR, ETag + 304, Vary.

HTTP/1.1: text, keep-alive, Host header, chunked; 1 request at a time per connection;
          browsers open ~6 connections; pipelining dead; request smuggling risk (CL vs TE).
HTTP/2:   binary frames, multiplexed streams on 1 TCP conn, HPACK, per-stream flow control,
          RST_STREAM cancel, GOAWAY drain, ALPN h2 (h2c cleartext), coalescing (421),
          push dead → 103 Early Hints; TCP HOL blocking remains.
HTTP/3:   QUIC over UDP, independent streams (no transport HOL), QPACK, TLS 1.3 mandatory,
          1-RTT / 0-RTT, connection migration, Alt-Svc / DNS HTTPS discovery, TCP fallback.

Anti-patterns under h2/h3: domain sharding, sprites, giant bundles.
L4 LB + long-lived h2/gRPC = imbalance → L7 / client-side LB / max connection age.
gRPC = HTTP/2 + protobuf + trailers; gRPC-Web for browsers.
SSE for one-way streams (LLM tokens); WebSockets for full duplex; WebTransport on h3.
Edge: HTTP/3 + h2 fallback at CDN; inside DC: HTTP/2/gRPC or HTTP/1.1 pools.
Security: smuggling (1.1), Rapid Reset + CONTINUATION flood (h2), 0-RTT replay (h3), header limits.
```

---

### Suggested next topics (in order)
1. DNS in depth (resolution, caching, TTLs, GeoDNS, DNSSEC, DoH/DoT)
2. WebSockets, SSE, WebTransport, long polling (real-time communication patterns)
3. Load balancers & proxies (L4 vs L7, Envoy, service mesh)
4. CDNs and edge computing
5. API design: REST vs gRPC vs GraphQL, versioning, pagination, rate limiting
