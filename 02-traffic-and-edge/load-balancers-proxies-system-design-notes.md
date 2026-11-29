# Load Balancers & Proxies: System Design Notes

> Goal: understand how traffic is distributed and controlled at every layer — from packets to HTTP requests to global regions — and be able to choose and justify load balancing designs (L4 vs L7, algorithms, health checks, Envoy/service mesh, global load balancing) in interviews.
>
> Progression: **Proxies (forward vs reverse) → What Load Balancers Do → L4 vs L7 → Algorithms → Health Checking → Session Affinity → Connection Management & Draining → LB Internals & High Availability → Resilience Features (timeouts, retries, circuit breaking, rate limiting) → Envoy → Service Mesh & Client-Side LB → Kubernetes Ingress & Gateway API → Cloud Load Balancers → Global Load Balancing → Failure Modes → Interview Q&A**
>
> Related notes: `tcp-system-design-notes.md` (connections, TIME_WAIT, keepalives), `http-versions-system-design-notes.md` (HTTP/2 multiplexing), `tls-system-design-notes.md` (termination patterns, mTLS), `dns-system-design-notes.md` (GeoDNS), `cdn-edge-computing-system-design-notes.md` (edge).

---

## 1. Proxies: Forward vs Reverse

| | Forward proxy | Reverse proxy |
|---|---|---|
| Acts on behalf of | **Clients** | **Servers** |
| Client knows about it? | Yes (configured or transparent) | Usually no — looks like the server |
| Typical uses | Corporate egress filtering, caching, anonymity, egress IP control, DLP, TLS inspection | Load balancing, TLS termination, caching, compression, auth, routing, WAF, rate limiting |
| Examples | Squid, Zscaler, corporate web proxies, egress gateways | NGINX, HAProxy, Envoy, Traefik, cloud LBs, CDNs, API gateways |

```
Forward:  Client ──► [Forward proxy] ──► Internet servers
Reverse:  Clients ──► [Reverse proxy / LB] ──► Backend servers
```

### Related roles
| Role | What it is |
|---|---|
| **Load balancer** | Reverse proxy (or packet forwarder) whose main job is distributing traffic across backends |
| **API gateway** | L7 reverse proxy + API concerns: auth, rate limiting/quotas, request transformation, API keys, developer portal (Kong, Apigee, AWS API Gateway, Azure API Management) |
| **Sidecar proxy** | Proxy co-located with each service instance (Envoy in Istio) handling its inbound/outbound traffic |
| **Egress gateway** | Controlled exit point for outbound traffic (fixed IPs, policy, auditing) |
| **Ingress controller / Gateway** | Kubernetes entry point for external traffic |

---

## 2. What a Load Balancer Does

| Function | Detail |
|---|---|
| **Distribute load** | Spread requests/connections across backends |
| **Health checking** | Remove unhealthy instances automatically |
| **High availability** | No single backend failure takes down the service |
| **Horizontal scaling** | Add/remove backends behind a stable endpoint (VIP or DNS name) |
| **Abstraction** | Clients see one address; backends can change freely |
| **TLS termination** | Offload crypto, central certificate management |
| **Traffic management** | Routing by path/host/header, canaries, blue/green, A/B |
| **Resilience** | Timeouts, retries, circuit breaking, outlier ejection |
| **Security** | DDoS absorption, WAF integration, rate limiting, hiding backends |
| **Observability** | Central point for metrics, access logs, tracing |

### Where load balancers sit in a typical architecture
```
Users
  │  DNS / GeoDNS / anycast            ← Global load balancing (§15)
  ▼
CDN / edge / WAF                        ← L7 at the edge
  ▼
Regional external LB (L4 or L7)         ← e.g., NLB / ALB / Azure App Gateway
  ▼
Ingress / API gateway (L7)              ← routing, auth, rate limiting
  ▼
Service A ──(sidecar or client-side LB)──► Service B   ← service-to-service LB (§11)
  ▼
Database proxy / connection pooler      ← PgBouncer, ProxySQL, RDS Proxy
```

---

## 3. L4 vs L7 Load Balancing

### Layer 4 (Transport)
Operates on **IP addresses and ports** (TCP/UDP), without understanding application payload.

- Decision made **once per connection** (or per UDP flow) using the 5-tuple.
- Either forwards packets (NAT / DSR / tunneling) or terminates TCP and opens a new connection (proxy mode).
- Examples: AWS NLB, Azure Load Balancer, GCP Network LB, IPVS, Maglev, Katran, HAProxy/Envoy in TCP mode, kube-proxy.

### Layer 7 (Application)
Terminates the client connection, **parses the protocol** (HTTP/1.1, HTTP/2, gRPC, WebSocket), and makes **per-request** decisions.

- Can route by host, path, headers, cookies, method, query, JWT claims.
- Can modify requests/responses, retry, cache, compress, authenticate.
- Examples: AWS ALB, Azure Application Gateway / Front Door, GCP HTTP(S) LB, Envoy, NGINX, HAProxy (HTTP mode), Traefik, API gateways.

### Comparison
| Aspect | L4 | L7 |
|---|---|---|
| Sees | IP, port, protocol | Full HTTP: URL, headers, cookies, body |
| Granularity | **Per connection** | **Per request** |
| Routing options | Port/IP based | Host, path, header, cookie, method, weights |
| TLS | Passthrough (or terminate in TLS-aware L4) | Terminates TLS (can re-encrypt) |
| Performance | Very high (millions of conn/s, Tbps); low latency | Lower per-node throughput; more CPU (parsing, TLS) |
| Protocol support | Any TCP/UDP (databases, MQTT, gaming, custom) | HTTP-family (some support gRPC, WebSocket, TCP fallback) |
| Client IP visibility | Preserved (packet forwarding) or via PROXY protocol | Via `X-Forwarded-For` / `Forwarded` headers |
| Retries | No (can't replay a byte stream) | Yes (idempotent requests) |
| Long-lived HTTP/2/gRPC | **Imbalanced** (one connection carries many requests) | **Balanced per request** |
| Observability | Bytes, connections | Status codes, latency per route, traces |
| Static IPs | Common (NLB Elastic IPs) | Usually DNS name (ALB) |
| Cost | Cheaper per GB | More expensive per request/LCU |

### When to use which
| Scenario | Choice |
|---|---|
| Web apps, REST APIs, microservices routing | **L7** |
| gRPC / HTTP/2 service-to-service | **L7** (or client-side LB) |
| Non-HTTP TCP/UDP (databases, MQTT, SMTP, game servers, VoIP) | **L4** |
| Extreme throughput / low latency, millions of connections | **L4** |
| Need static IPs for client allow-listing | **L4** (or Global Accelerator in front of L7) |
| End-to-end TLS / mTLS to backend (passthrough) | **L4** (SNI-based routing possible) |
| Common combination | **L4 in front of L7 fleet** (e.g., NLB → Envoy/NGINX fleet; Google Maglev → GFE) |

### L4 forwarding modes
| Mode | How | Pros | Cons |
|---|---|---|---|
| **NAT (full proxy)** | LB rewrites dst (and often src) IP | Simple; works anywhere | Return traffic must go through LB; LB sees both directions |
| **DSR (Direct Server Return)** | LB rewrites only MAC (same L2) or tunnels; backend replies **directly to client** | LB handles only small inbound traffic → huge scale (responses ≫ requests, e.g., video) | Backends need VIP configured on loopback; no response inspection |
| **IP-in-IP / GUE tunneling** | LB encapsulates packet to backend; backend decapsulates and replies directly | DSR across L3 networks | Encapsulation overhead (MTU) |
| **TCP proxy (terminate)** | LB terminates TCP, opens new connection to backend | Can do TLS, buffering, protect backends from slow clients | Two connections; client IP lost (needs PROXY protocol) |

### Preserving client IP
| Method | Layer | Notes |
|---|---|---|
| Packet forwarding (no SNAT) | L4 | Backend sees real client IP; return path must route back through LB or use DSR |
| **PROXY protocol** (v1 text / v2 binary) | L4 | LB prepends a header with original client IP/port; backend must be configured to expect it (otherwise parsing breaks) |
| `X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded` (RFC 7239) | L7 | Each proxy appends; **trust only the entries added by your own proxies** (rightmost trusted hop) — the leftmost value is client-controlled and spoofable |

---

## 4. Load Balancing Algorithms

### Static algorithms
| Algorithm | How | Good for | Weakness |
|---|---|---|---|
| **Round robin** | Rotate through backends | Homogeneous backends, similar request costs | Ignores load and request cost |
| **Weighted round robin** | More requests to higher-weight backends | Mixed instance sizes, canaries (weight 5%) | Still load-unaware |
| **Random** | Pick at random | Simple, stateless, many LB instances | Variance in small samples |
| **IP hash / source hash** | Hash client IP → backend | Simple stickiness | Imbalanced behind NAT (many users share an IP); rehash on backend changes |

### Dynamic (load-aware) algorithms
| Algorithm | How | Good for | Weakness |
|---|---|---|---|
| **Least connections** | Backend with fewest active connections | Long-lived connections (WebSockets, DB) | Connection count ≠ load for multiplexed protocols |
| **Least outstanding requests** (least request) | Fewest in-flight requests | Variable request durations; HTTP/2, gRPC | Needs L7 visibility; global state across LB nodes is approximate |
| **Power of Two Choices (P2C)** | Pick **2 random** backends, send to the less loaded | Near-optimal balance with no global coordination; **Envoy's default least-request** uses this idea | Slightly worse than perfect knowledge, but robust |
| **Least response time / EWMA / Peak-EWMA** | Track latency (exponentially weighted) × load | Heterogeneous performance, noisy neighbors; Linkerd and Finagle use EWMA-style balancing | Feedback loops if latency signals are noisy |
| **Weighted least request** | Combine weights + outstanding requests | Mixed fleets | Tuning |

### Why "pick the least loaded globally" is dangerous
With many independent LB nodes, each sees the same "least loaded" backend → all send to it simultaneously → **herding**. Randomization (P2C) avoids this. This is a classic result ("The Power of Two Choices in Randomized Load Balancing", Mitzenmacher).

### Hash-based (consistent) algorithms
| Algorithm | How | Use |
|---|---|---|
| **Consistent hashing (ring hash / Ketama)** | Backends placed on a hash ring (with virtual nodes); key maps to next backend clockwise; adding/removing a backend moves only ~1/N keys | Cache affinity (memcached, CDN within-PoP), sticky sessions without cookies, sharded stateful services |
| **Rendezvous (HRW) hashing** | For each key, compute score(key, backend) for all; pick the highest | Simple, even distribution, minimal disruption |
| **Maglev hashing** (Google) | Builds a lookup table for near-perfect balance and minimal disruption; O(1) lookup | L4 LBs (Google Maglev, Envoy `MAGLEV` policy, Meta Katran) — ensures all LB nodes pick the same backend for a flow without shared state |
| **Bounded-load consistent hashing** | Consistent hashing with a cap (e.g., 1.25× average) per backend; overflow spills to next | Avoid hot keys overwhelming one backend (used by Vimeo, HAProxy option) |

### Choosing (rules of thumb)
| Situation | Algorithm |
|---|---|
| Stateless HTTP, uniform requests | Round robin or random |
| Variable latency requests, HTTP/2/gRPC | **Least request / P2C** or EWMA |
| WebSockets / long-lived TCP | Least connections |
| Caches / stateful shards | **Consistent hashing** (bounded load if hot keys) |
| Many independent LB nodes for L4 | Maglev / consistent hashing on 5-tuple |
| Canary rollout | Weighted |

### Slow start / warm-up
New backends (cold JIT, empty caches, cold connection pools — very relevant for .NET and JVM) can be overwhelmed if they immediately receive their full share. **Slow start mode** ramps traffic over a window (ALB slow start, Envoy `slow_start_config`, HAProxy `slowstart`).

---

## 5. Health Checking

### Active health checks
LB periodically probes each backend.
| Type | Check |
|---|---|
| TCP | Can open a connection |
| HTTP(S) | `GET /healthz` returns 2xx within timeout |
| gRPC | gRPC Health Checking Protocol |
| Custom | Script/command |

Parameters: interval (e.g., 5–10 s), timeout, **unhealthy threshold** (e.g., 2–3 failures), **healthy threshold** (e.g., 2–5 successes). Detection time ≈ interval × unhealthy threshold.

### Passive health checks / outlier detection
LB observes real traffic: consecutive 5xx, connect failures, timeouts → **eject** the backend for a period (exponential backoff), then reintroduce. Envoy **outlier detection**: consecutive 5xx, success-rate outliers relative to peers, failure percentage; with a **max ejection percent** to avoid ejecting the whole fleet.

### Designing health endpoints
| Endpoint | Purpose | Should check |
|---|---|---|
| **Liveness** (`/livez`) | "Is the process stuck? Restart me." | Process responsive only — **not** dependencies |
| **Readiness** (`/readyz`) | "Should I receive traffic?" | Warmed up, can serve; local critical dependencies; returns failure during shutdown |
| Startup | "Still initializing" | Long startup tolerance |
| Deep health (diagnostics) | Ops visibility | Dependencies, versions — not used by LB |

### Health check anti-patterns
| Anti-pattern | Consequence |
|---|---|
| Health check calls the shared database | DB blip → **all** backends marked unhealthy → total outage (cascading failure) |
| Liveness checks dependencies | Dependency outage → mass restarts → makes things worse |
| Too-aggressive thresholds | **Flapping**; healthy instances ejected under load spikes |
| Health endpoint behind auth or rate limits | False failures |
| Health check traffic too frequent across many LB nodes | Self-inflicted load (100 LB nodes × 1/s × N backends) |

### Fail-open behavior
If **all** backends appear unhealthy, many LBs **route to all of them anyway** (AWS ALB/NLB fail open; Envoy's **panic threshold**, default 50% healthy) — because a health check bug shouldn't cause total outage. Know this behavior for your LB.

---

## 6. Session Affinity (Sticky Sessions)

Route a client's requests to the same backend.

| Method | How | Notes |
|---|---|---|
| **Cookie-based** (LB-generated) | LB sets a cookie (ALB `AWSALB`, App Gateway `ApplicationGatewayAffinity`) | Most common for HTTP |
| Application cookie | LB hashes an app cookie (session ID) | |
| Source IP hash | Hash client IP | Breaks behind NAT/mobile networks; changes on network switch |
| Header / consistent hash | Hash user ID or tenant ID header | Good for stateful services/caches |

### Why to avoid stickiness when possible
- **Uneven load** (heavy users pinned to one backend).
- Scaling and deploys disrupt sessions; failover loses in-memory state.
- Blocks effective autoscaling and draining.

### Better: make services stateless
Store sessions in Redis / distributed cache / database, or use stateless tokens (JWT). Use stickiness only when there's a real need: WebSocket/real-time affinity, in-memory caches per shard, legacy apps, stateful game/chat servers (and then prefer explicit routing via consistent hashing on a stable key).

---

## 7. Connection Management & Draining

### Connection reuse
- L7 LBs maintain **pools of persistent connections** to backends (keep-alive / HTTP/2) → backends avoid per-request handshakes.
- Clients ↔ LB and LB ↔ backends are **separate connections** (different counts, protocols, TLS).

### Timeouts to align
```
client idle timeout  <  LB idle timeout  <  backend keep-alive timeout
```
If the backend closes an idle connection first, the LB may send a request on a closing connection → sporadic **502 / connection reset** errors. Rule: **the upstream (backend) keep-alive timeout must exceed the LB's idle timeout** (e.g., ALB idle 60 s → backend keep-alive 65–75 s).

### Connection draining / deregistration delay
When removing a backend (deploy, scale-in):
1. Mark it draining: no **new** connections/requests.
2. Let in-flight requests finish (deregistration delay: AWS default 300 s — usually lower it to 30–60 s for HTTP APIs).
3. Backend fails readiness, stops accepting, completes work, sends `Connection: close` (HTTP/1.1) or **GOAWAY** (HTTP/2), then exits.

Kubernetes nuance: endpoint removal and pod `SIGTERM` happen **concurrently** → add a **preStop sleep** (5–15 s) so LBs/proxies stop routing before the app shuts down.

### Long-lived connections (WebSockets, gRPC streams)
- Draining can take hours → set **max connection age / max stream duration** with graceful reconnect.
- On deploy, clients reconnect → avoid **thundering herd** with jittered backoff and gradual drains.
- L4 balances only at connect time → after scale-out, new instances get traffic only from new connections → force periodic reconnection.

### Overload protection at the LB
| Mechanism | Purpose |
|---|---|
| Max connections / max pending requests per backend | Prevent backends from being overwhelmed (Envoy circuit breakers) |
| Queue limits + fast failure (503) | Bounded latency instead of unbounded queuing |
| Adaptive concurrency | Dynamically limit concurrency based on latency (Envoy adaptive concurrency filter, Netflix concurrency-limits) |
| Load shedding by priority | Drop low-priority traffic first |

---

## 8. Load Balancer Internals & High Availability

### "Who load-balances the load balancer?"
| Pattern | How | Notes |
|---|---|---|
| **Active-passive pair** | VRRP/keepalived: virtual IP moves to standby on failure (gratuitous ARP) | Classic on-prem (F5, HAProxy pairs); standby capacity idle; failover in seconds |
| **Active-active with ECMP** | Routers spread flows across many LB nodes via BGP ECMP; each LB node advertises the VIP | Horizontal scale; needs **consistent hashing (Maglev)** so all LB nodes map a flow to the same backend, and connection tracking for stability when LB nodes change |
| **DNS across LB nodes/IPs** | Multiple A records | Simple; slow failover |
| **Cloud-managed** | Provider runs a distributed, multi-AZ fleet behind a DNS name or anycast IP | ALB scales nodes behind its DNS name (another reason never to cache ALB IPs) |

### Large-scale software LBs
| System | Organization | Notes |
|---|---|---|
| **Maglev** | Google | Software L4 LB on commodity servers; ECMP + Maglev hashing + connection tracking; fronts Google Front Ends (L7) |
| **Katran** | Meta | eBPF/XDP-based L4 LB; IP-in-IP encapsulation + DSR |
| **Unimog** | Cloudflare | L4 LB on every edge server (XDP) |
| **GLB** | GitHub | L4 director with stateless design + "second chance" routing for draining |
| IPVS | Linux kernel | L4 virtual servers; used by kube-proxy IPVS mode |
| **Cilium / eBPF** | Open source | Replaces kube-proxy with eBPF-based service LB, Maglev option, DSR |

### Typical two-tier pattern at scale
```
Internet → BGP/ECMP → [L4 tier: Maglev/Katran/NLB] → [L7 tier: Envoy/GFE/NGINX fleet] → services
            (stateless-ish, packet level, huge throughput)   (TLS, HTTP routing, policies)
```
L4 tier lets the L7 fleet scale horizontally and be drained/upgraded node by node.

---

## 9. Resilience Features at the Proxy Layer

### Timeouts
| Timeout | Purpose |
|---|---|
| Connect timeout | Fail fast to dead backends (in-DC: 100 ms–1 s) |
| Request / route timeout | Upper bound on total request time |
| Per-try timeout | Bound each retry attempt |
| Idle timeout | Clean up idle connections |
| Stream / max duration | Long-lived streams |
**Deadline propagation**: pass remaining budget downstream (gRPC deadlines, `x-envoy-expected-rq-timeout-ms`) so lower layers don't keep working after the caller gave up.

### Retries
- Retry only **idempotent** requests (or with idempotency keys) on **retriable** conditions (connect failure, 503, reset, `retriable-status-codes`).
- **Exponential backoff + jitter**.
- **Retry budgets** (e.g., retries ≤ 20% of requests) instead of fixed counts → prevents **retry storms** that multiply load during incidents. With 3 layers each retrying 3×, one failing request can become 27 backend requests.
- **Retry on a different host** (host selection retry predicates).
- **Hedged requests**: send a duplicate to another backend if the first is slow (tail latency reduction; costs extra load — use only for idempotent reads, after p95 delay).

### Circuit breaking
| Style | How |
|---|---|
| **Envoy circuit breakers** | Hard limits per upstream cluster: max connections, max pending requests, max requests, max retries → excess fails fast with 503 |
| **Classic circuit breaker** (Hystrix/Polly/Resilience4j pattern) | Closed → Open after error threshold (fail fast) → Half-open (trial requests) → Closed |
| Outlier detection | Per-host ejection (see §5) |

### Rate limiting
| Type | How |
|---|---|
| Local | Each proxy instance enforces a token bucket (no coordination; approximate globally) |
| **Global** | Proxy calls a rate-limit service (Envoy RLS backed by Redis) for shared quotas |
| Algorithms | Token bucket, leaky bucket, fixed window, **sliding window** |
| Keys | IP, API key, user/tenant ID, route |
| Response | `429 Too Many Requests` + `Retry-After` (+ `RateLimit-*` headers) |

### Other L7 features
Request mirroring/shadowing (send copy of traffic to a new version without affecting responses), fault injection (delays/aborts for chaos testing), header manipulation, compression, CORS, JWT validation, external authorization (ext_authz to OPA/auth service), WAF integration, request buffering (protects backends from slow uploads).

---

## 10. Envoy Proxy

Envoy is a high-performance L4/L7 proxy written in C++ (originally at Lyft, CNCF graduated). It's the data plane for **Istio, AWS App Mesh (legacy), Consul Connect, Gloo, Contour, Emissary, Envoy Gateway**, and is used at the edge by many companies.

### Core concepts
```
Downstream client
     │
     ▼
┌──────────────────────────── Envoy ─────────────────────────────┐
│ Listener (IP:port)                                              │
│   └─ Listener filters (TLS inspector, PROXY protocol, HTTP inspector)
│   └─ Filter chain (selected by SNI, ALPN, source IP…)          │
│        └─ Network filters (TCP proxy, Redis, Mongo, Kafka…)    │
│        └─ HTTP Connection Manager (HCM)                        │
│              └─ HTTP filters (JWT authn, ext_authz, RBAC,      │
│                 rate limit, Lua, Wasm, CORS, fault, gzip, router)
│              └─ Route configuration (virtual hosts → routes)   │
│                     │ match host/path/headers → cluster        │
│ Cluster (logical upstream service: LB policy, health checks,   │
│          circuit breakers, outlier detection, TLS context)     │
│   └─ Endpoints (IP:port of upstream hosts, by locality/priority)│
└─────────────────────────────────────────────────────────────────┘
     │
     ▼
Upstream services
```

| Term | Meaning |
|---|---|
| **Downstream / Upstream** | Client side / backend side of Envoy |
| **Listener** | Where Envoy accepts connections |
| **Filter chain** | Pluggable processing pipeline (network + HTTP filters) |
| **Route** | Matching rules → cluster (with weights, retries, timeouts, rewrites) |
| **Cluster** | Group of upstream endpoints + policies |
| **Endpoint** | A single upstream host |
| **Locality** | Region/zone/sub-zone of endpoints → zone-aware routing, failover by priority |

### Dynamic configuration: xDS APIs
A **control plane** (Istio's istiod, Envoy Gateway, Gloo, custom go-control-plane) streams config to Envoys via gRPC:
| API | Configures |
|---|---|
| **LDS** | Listeners |
| **RDS** | Routes |
| **CDS** | Clusters |
| **EDS** | Endpoints |
| **SDS** | Secrets (TLS certs/keys — enables cert rotation without restart) |
| **ADS** | Aggregated stream for ordered, consistent updates |
| ECDS, RTDS | Extension config, runtime flags |

Config changes apply **without restarts**; Envoy also supports **hot restart** (new process takes over listening sockets).

### Threading model
- One main thread (config, admin) + **N worker threads**; each worker owns its connections end to end (no locking on the hot path).
- Kernel distributes accepted connections across workers (`SO_REUSEPORT` option).
- Per-worker connection pools to upstreams.

### Load balancing in Envoy
| Policy | Notes |
|---|---|
| `ROUND_ROBIN` | Weighted round robin |
| `LEAST_REQUEST` | **P2C** with outstanding requests (weighted variants) — common default choice |
| `RANDOM` | |
| `RING_HASH` | Consistent hashing (Ketama) — header/cookie/IP-based affinity |
| `MAGLEV` | Consistent hashing with better balance, fixed table |
| Zone-aware routing | Prefer same-zone endpoints (lower latency, **lower cross-AZ data transfer cost**) while maintaining balance |
| Priority / locality failover | Fail over to other zones/regions when local healthy percentage drops |
| Panic threshold | Route to all hosts if healthy % falls below threshold (default 50%) |

### Observability
- Rich **stats** (per listener, cluster, route: request counts, latencies, retries, ejections, circuit-breaker overflows) → Prometheus.
- **Access logs** (configurable format, gRPC access log service).
- **Distributed tracing** (generates/propagates trace context; integrates with OpenTelemetry, Zipkin, Jaeger, Datadog).
- **Admin interface** (`/clusters`, `/config_dump`, `/stats`) for debugging.

### Extensibility
Lua filters, **WebAssembly (Wasm) filters**, `ext_proc` (external processing over gRPC), dynamic modules in newer versions.

### Envoy vs NGINX vs HAProxy (quick comparison)
| | Envoy | NGINX | HAProxy |
|---|---|---|---|
| Strength | Dynamic config (xDS), service mesh, observability, gRPC/HTTP/2 | Web server + reverse proxy, static content, huge ecosystem | Extremely fast, mature L4/L7 LB, rich LB algorithms |
| Config | API-driven (xDS) or YAML | Files (reload); NGINX Plus has API | Files + runtime API, Data Plane API |
| HTTP/3 | ✅ | ✅ (newer versions) | ✅ |
| Typical role | Mesh sidecar, edge gateway, K8s Gateway | Ingress, web server, reverse proxy | Edge/on-prem LB, TCP LB |

---

## 11. Service-to-Service Load Balancing

### Options
| Model | How | Pros | Cons |
|---|---|---|---|
| **Centralized L7 LB / internal ALB** | Service A → internal LB → Service B | Simple, language-agnostic | Extra hop, LB is a scaling/cost point, less locality awareness |
| **Client-side LB (library)** | Client discovers endpoints (DNS, service registry, xDS) and balances itself | No extra hop, request-level balancing, fast | Per-language libraries (gRPC, Finagle, Spring Cloud LoadBalancer, Ribbon-era), upgrades across services |
| **Sidecar proxy (service mesh)** | Envoy/Linkerd proxy next to each instance | Language-agnostic, mTLS, retries, metrics uniformly | Resource overhead (CPU/memory per pod), added latency (~sub-ms to ms per hop), operational complexity |
| **Node-level proxy / ambient mesh** | Per-node proxy (Istio ambient ztunnel for L4 + waypoint proxies for L7; Cilium) | Less overhead than sidecars | Newer; different failure domains |
| **Proxyless gRPC (xDS)** | gRPC library speaks xDS directly to the control plane | Mesh features without sidecars | gRPC-only, feature subset |
| **Lookaside LB** | Client asks an LB service which backend to use, then connects directly | Central intelligence, direct data path | Extra control traffic |

### The gRPC / HTTP/2 imbalance problem (very common interview question)
- gRPC uses **long-lived HTTP/2 connections** multiplexing many RPCs.
- An **L4 LB** (including Kubernetes `ClusterIP` via kube-proxy) balances **connections** → each client pins to one backend → hot spots, and new pods get no traffic until clients reconnect.
- Fixes:
  1. **L7 proxy / service mesh** balancing per request (Envoy, Linkerd).
  2. **Client-side LB** with a **headless Service** (DNS returns all pod IPs) + `round_robin` policy in gRPC.
  3. **`MaxConnectionAge`** on the server so clients periodically reconnect (with grace period).

### Zone-aware routing & cost
Cross-AZ data transfer is billed in most clouds → prefer same-zone backends when healthy (Envoy zone-aware routing, Kubernetes **Topology Aware Routing / `trafficDistribution: PreferClose`**), but keep enough balance to avoid overload when zones are uneven.

---

## 12. Service Mesh (brief)

| Concern | Mesh provides |
|---|---|
| Traffic | Per-request LB, retries, timeouts, circuit breaking, traffic splitting (canary), mirroring, fault injection |
| Security | **Automatic mTLS** with workload identities (SPIFFE), authorization policies |
| Observability | Golden metrics per service pair, tracing context propagation, access logs |

| Mesh | Data plane | Notes |
|---|---|---|
| **Istio** | Envoy sidecars, or **ambient mode** (ztunnel + waypoints) | Most feature-rich; complexity |
| **Linkerd** | Rust micro-proxy | Simpler, lightweight; EWMA LB |
| **Cilium Service Mesh** | eBPF + Envoy per node | Sidecar-less; integrates with Cilium CNI |
| Consul Connect | Envoy | Multi-platform (VMs + K8s) |
| AWS VPC Lattice | Managed | Service-to-service connectivity across VPCs/accounts without managing proxies |

**When a mesh is worth it:** many services, multiple languages, zero-trust/mTLS requirements (healthcare/finance), need for uniform traffic policies and telemetry. **When not:** a handful of services, small team, latency/resource-sensitive workloads where libraries suffice.

---

## 13. Kubernetes: Services, Ingress & Gateway API

### Service types
| Type | Behavior |
|---|---|
| `ClusterIP` | Virtual IP inside the cluster; **L4** via kube-proxy (iptables/IPVS) or eBPF (Cilium) |
| Headless (`clusterIP: None`) | DNS returns pod IPs → client-side LB |
| `NodePort` | Port on every node |
| `LoadBalancer` | Provisions a cloud L4 LB (NLB, Azure LB) |
| `externalTrafficPolicy: Local` | Preserves client IP, avoids extra node hop; but only nodes with pods receive traffic → possible imbalance |
| `externalTrafficPolicy: Cluster` | Even spread, but SNAT hides client IP and adds a hop |

### Ingress (L7)
- `Ingress` resource + an **ingress controller** (NGINX-based, Traefik, HAProxy, AWS Load Balancer Controller → ALB, Azure Application Gateway for Containers, GKE Ingress).
- Limited spec (host/path routing); features exposed via **vendor-specific annotations** → non-portable.
- **Note:** the community `ingress-nginx` controller was announced for retirement by Kubernetes SIG Network (best-effort maintenance ending around March 2026) — teams are migrating to Gateway API implementations. (Verify the current status.)

### Gateway API (successor to Ingress)
| Resource | Owner (role-oriented) |
|---|---|
| `GatewayClass` | Infra provider (which implementation) |
| `Gateway` | Cluster operator (listeners, ports, TLS) |
| `HTTPRoute`, `GRPCRoute`, `TLSRoute`, `TCPRoute`, `UDPRoute` | Application teams (routing rules) |
| `ReferenceGrant` | Cross-namespace permissions |

Advantages: expressive routing (header matching, weighted splits, mirroring, timeouts) in the **spec** rather than annotations, role separation, multiple protocols, also used for mesh (GAMMA initiative). Implementations: Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, Kong, Traefik, GKE Gateway, AWS (VPC Lattice / LB controller), Azure Application Gateway for Containers.

---

## 14. Cloud Load Balancers (reference)

### AWS
| Service | Layer | Notes |
|---|---|---|
| **ALB** | L7 (HTTP/1.1, HTTP/2, gRPC, WebSocket) | Path/host/header routing, weighted target groups, OIDC/Cognito auth, WAF integration, Lambda targets; **DNS name, IPs change** |
| **NLB** | L4 (TCP, UDP, TLS) | Millions of req/s, static IPs/Elastic IPs per AZ, preserves client IP, TLS termination optional, PrivateLink provider |
| **GWLB** | L3 (GENEVE) | Insert third-party firewalls/IDS appliances transparently |
| CLB | Legacy | Avoid |
| **Global Accelerator** | Anycast L4 front door | 2 static anycast IPs, AWS backbone routing, fast regional failover to NLB/ALB/EC2 |
| Route 53 | DNS-based global LB | Latency, geo, weighted, failover policies + health checks |
| CloudFront | CDN / L7 edge | Plus Lambda@Edge / CloudFront Functions |
| VPC Lattice | Service networking | Managed service-to-service L7 |

### Azure
| Service | Scope / Layer | Notes |
|---|---|---|
| **Azure Load Balancer** | Regional L4 (Standard SKU; cross-region tier exists) | TCP/UDP, HA ports, zone-redundant |
| **Application Gateway** (v2) | Regional L7 | WAF, path routing, autoscaling, end-to-end TLS; **Application Gateway for Containers** for AKS (Gateway API) |
| **Front Door** | Global L7 (anycast edge) | CDN + WAF + global HTTP LB, Private Link to origins |
| **Traffic Manager** | Global DNS-based | Priority, weighted, performance, geographic routing |
| API Management | API gateway | Policies, quotas, developer portal |

### GCP
| Service | Notes |
|---|---|
| **Global external Application LB** | **Single anycast IP worldwide**, L7, Google Front Ends, Cloud CDN/Armor integration — truly global (not DNS-based) |
| Regional Application LB | Envoy-based regional L7 |
| Network LB (passthrough / proxy) | L4 |
| Internal LBs | L4/L7 inside VPC |

---

## 15. Global Load Balancing (GSLB)

Distribute users across **regions/data centers** for latency, availability, compliance and capacity.

### Approaches
| Approach | How | Failover speed | Pros | Cons |
|---|---|---|---|---|
| **DNS-based GSLB** (Route 53, Traffic Manager, NS1, F5 GTM) | Return regional endpoint per client (geo, latency, weighted, failover) + health checks | TTL + client caching (tens of s → minutes, long tail) | Simple, cheap, any protocol | Resolver-based location, caching delays, no per-request control |
| **Anycast** (one IP from many regions via BGP) | Network routes to nearest site | Seconds (BGP withdrawal) | Fast failover, DDoS spreading, static IPs | Coarse steering; BGP "nearest" ≠ lowest latency; route shifts can break long TCP connections |
| **Anycast front + L7 proxy** (GCP global LB, Azure Front Door, Cloudflare LB, AWS Global Accelerator (L4) / CloudFront) | Client connects to nearest edge; edge picks healthy region per request/connection | Near-instant | Best UX, per-request routing, edge TLS, WAF | Cost, provider coupling |
| **Client-side / app-level** | Mobile app or SDK picks region (config, latency probes) | App-controlled | Full control (e.g., game region selection) | Client complexity |

### Routing policies
| Policy | Purpose |
|---|---|
| Latency / performance | Lowest RTT region |
| Geolocation | **Data residency** (EU users → EU), compliance, licensing |
| Weighted | Gradual migration, canary regions |
| Failover (active-passive) | DR |
| Active-active | All regions serve; requires data replication strategy |
| Capacity/load-aware | Spill to neighbor region when one is saturated (GCP global LB, Front Door) |

### Global LB design considerations
| Consideration | Detail |
|---|---|
| **Data layer is the hard part** | Routing users to another region only helps if their data is there: replication (async → possible data loss, RPO > 0), multi-region databases, or region-pinned users (cells) |
| Session/state | Stateless services + replicated session store, or route users to their "home" region consistently |
| Health signals | Composite health per region (LB + app + DB), avoid flapping, manual override switch |
| Failover capacity | Surviving regions must absorb failed region's traffic (N+1 capacity planning) |
| Failback | Controlled, gradual (weights), after data resync |
| Split-brain | Ensure writes go to one primary per data partition during failover |
| Compliance | Geo routing alone isn't sufficient for residency — enforce at data layer |
| Testing | Regular game days / region evacuation drills |

### Example: global API for a healthcare SaaS (Asia, EU, US)
```
Client → Azure Front Door / Cloudflare (anycast, TLS, WAF)
   ├─ Route by tenant's home region (header/JWT claim/subdomain) — data residency
   ├─ Health-based failover only within the same compliance boundary (EU ↔ EU)
   ▼
Regional L7 gateway (App Gateway / Envoy) → AKS services (mesh mTLS) → regional DB
```

---

## 16. Common Failure Modes

| Failure | Cause | Mitigation |
|---|---|---|
| **Hot backend** | Sticky sessions, L4 + long-lived connections, bad hashing, hot keys | Least-request/P2C, L7 balancing, max connection age, bounded-load hashing |
| **Retry storm** | Retries at multiple layers during an outage | Retry budgets, backoff + jitter, retry at one layer only, circuit breakers |
| **Cascading failure** | Slow dependency → threads/connections exhausted → upstream fails | Timeouts, bulkheads, circuit breakers, load shedding |
| **Thundering herd on recovery/deploy** | All clients reconnect at once | Jittered reconnects, slow start, gradual drains |
| **Health check mass ejection** | Health check depends on shared dependency | Shallow readiness, max ejection %, panic threshold |
| **502s during deploys** | Backend closes connections before LB stops routing; keep-alive timeout mismatch | Draining, preStop sleep, backend keep-alive > LB idle timeout |
| Cold instances overloaded | New pods get full share immediately | Slow start, warm-up |
| Client IP lost | SNAT/proxying | PROXY protocol, XFF with trusted hops |
| **Spoofed `X-Forwarded-For`** | Trusting leftmost value | Use rightmost-trusted-hop logic; LB overwrites/sanitizes |
| LB capacity limits | Sudden spikes beyond pre-scaled capacity (cloud LBs scale gradually) | Pre-warming (provider support), load testing, NLB/anycast for bursts |
| Single LB as SPOF | Non-redundant appliance | Active-active, multi-AZ, managed LBs |
| Config push breaks everything | Global config change | Staged rollouts, validation, canary proxies, fast rollback |
| Cross-zone cost explosion | Random routing across AZs | Zone-aware routing |

---

## 17. Interview Usage: Where LBs Show Up

1. **Every design's entry point**: "DNS → CDN/WAF → regional L7 LB across 3 AZs → stateless service autoscaling group/pods."
2. **Choosing L4 vs L7**: L7 for HTTP routing, retries, gRPC; L4 for non-HTTP protocols, static IPs, extreme throughput, TLS passthrough.
3. **Real-time systems (chat, gaming)**: L4 or WebSocket-aware L7 with least-connections, connection draining, consistent hashing on user/room ID, reconnect jitter.
4. **Microservices**: service mesh or client-side LB; explain gRPC imbalance; retries/timeouts/circuit breaking; mTLS.
5. **Caching tier**: consistent hashing (bounded load) for cache shards.
6. **Multi-region**: global LB choice (DNS vs anycast+L7), data residency, failover capacity, data replication.
7. **Deploys**: canary via weighted routing, blue/green, draining, slow start.
8. **Rate limiting & API gateway** placement.

### Phrases to have ready
- "L4 balances connections and L7 balances requests — so for HTTP/2 and gRPC I need L7 or client-side balancing."
- "I'd use power-of-two-choices least-request balancing: it's close to optimal without global coordination and avoids herding."
- "Readiness checks should be shallow; if every instance checks the shared database, a DB blip ejects the whole fleet."
- "Retries need budgets and jitter, and only one layer should retry, otherwise retries multiply load during incidents."
- "For global traffic, I'd use an anycast edge with L7 routing for fast failover, and route tenants to their home region for data residency."
- "Backend keep-alive timeout must exceed the load balancer's idle timeout to avoid sporadic 502s."

---

## 18. Practice Questions (with short answers)

**Q1. When would you choose an L4 load balancer over L7?**
Non-HTTP protocols (databases, MQTT, game/UDP traffic), static IP requirements, very high throughput/low latency, TLS passthrough for end-to-end mTLS. Often L4 fronts an L7 fleet.

**Q2. Why do gRPC services behind a Kubernetes ClusterIP get unbalanced, and how do you fix it?**
kube-proxy balances TCP connections; gRPC multiplexes many RPCs over one long-lived HTTP/2 connection. Fix with an L7 proxy/mesh, client-side LB with a headless service, or server `MaxConnectionAge`.

**Q3. Explain Power of Two Choices.**
Pick two backends at random and send to the one with fewer outstanding requests. It achieves near-optimal balance without global state and avoids herding when many LB nodes act independently.

**Q4. How does consistent hashing help a cache tier, and what's its weakness?**
Adding/removing a node remaps only ~1/N keys, preserving cache hits. Weakness: hot keys overload a node — use bounded-load consistent hashing or replicate hot keys.

**Q5. What's the difference between liveness and readiness checks?**
Liveness: is the process healthy enough to keep running (restart if not); readiness: should it receive traffic now. Readiness can fail during warm-up or shutdown; neither should deeply depend on shared dependencies.

**Q6. Users see sporadic 502 errors through your ALB. Common causes?**
Backend keep-alive timeout shorter than ALB idle timeout (backend closes reused connection), deploys without draining/preStop delay, backend crashes or resets, malformed responses, health check flapping.

**Q7. How do you deploy without dropping requests?**
Readiness fails on SIGTERM, preStop sleep, LB deregistration/draining, graceful shutdown completing in-flight requests, HTTP/2 GOAWAY, slow start for new instances, canary weights.

**Q8. How do you preserve client IP through an L4 and an L7 load balancer?**
L4: packet forwarding without SNAT, or PROXY protocol. L7: `X-Forwarded-For`/`Forwarded`, trusting only values appended by your own proxies.

**Q9. How do you prevent retry storms?**
Retry only idempotent requests, exponential backoff with jitter, retry budgets (e.g., ≤20% extra load), single retry layer, circuit breakers, and deadlines propagated across services.

**Q10. DNS-based global load balancing vs anycast global LB?**
DNS: simple and protocol-agnostic, but failover depends on TTL and caching, and location is the resolver's. Anycast + L7 edge: one IP, near-instant failover, per-request routing and edge TLS, at higher cost and provider coupling.

**Q11. What is Envoy's xDS?**
A set of gRPC APIs (LDS, RDS, CDS, EDS, SDS, ADS) through which a control plane dynamically pushes listeners, routes, clusters, endpoints and certificates to Envoy without restarts.

**Q12. Sticky sessions: when are they acceptable?**
When state genuinely lives on the instance (WebSocket connections, game/chat rooms, per-shard caches, legacy apps). Prefer externalized session state; if affinity is needed, hash on a stable key rather than source IP.

**Q13. Who load-balances the load balancers?**
Active-passive pairs with a floating VIP (VRRP), or active-active LB fleets behind router ECMP using consistent hashing (Maglev) so any LB node picks the same backend; in the cloud, the provider runs a multi-AZ fleet behind a DNS name or anycast IP.

**Q14. Why use zone-aware routing?**
Lower latency and lower cross-AZ data transfer costs, while still spilling across zones if local capacity is insufficient.

**Q15. Ingress vs Gateway API?**
Ingress is minimal (host/path) with non-portable annotations; Gateway API is role-oriented, expressive (header matching, weights, mirroring, multiple protocols) and portable across implementations — the recommended path forward.

---

## 19. One-Page Cheat Sheet

```
Forward proxy = for clients (egress); reverse proxy = for servers (LB, TLS, cache, WAF, API gateway)
L4 = per connection, IP/port, any TCP/UDP, fast, static IPs, passthrough TLS; can't retry
L7 = per request, host/path/header routing, retries, TLS termination, gRPC-aware, more CPU
L4 modes: NAT, DSR (responses bypass LB), IP-in-IP tunneling, TCP proxy
Client IP: PROXY protocol (L4), X-Forwarded-For (L7, trust only own hops)
Algorithms: RR, weighted RR, random, least conn (long-lived), least request / P2C (HTTP/2, gRPC),
            EWMA (latency-aware), consistent hashing / rendezvous / Maglev (affinity, caches, L4 fleets),
            bounded-load hashing (hot keys); slow start for cold instances
Health: active (probes) + passive (outlier ejection, max ejection %); liveness ≠ readiness;
        shallow readiness; fail open / panic threshold
Stickiness: cookie or hash; avoid — externalize state
Timeouts: client idle < LB idle < backend keep-alive; draining + preStop sleep; GOAWAY; max connection age
Resilience: connect/request/per-try timeouts, deadline propagation, retries (idempotent, backoff+jitter,
            budgets), hedging, circuit breakers, outlier detection, rate limiting (local/global), load shedding
LB HA: VRRP active-passive; ECMP + Maglev active-active; cloud LBs behind DNS/anycast
Scale pattern: L4 tier (Maglev/Katran/NLB) → L7 tier (Envoy/GFE/NGINX)
Envoy: listeners → filter chains → HCM + HTTP filters → routes → clusters → endpoints; xDS (LDS/RDS/CDS/EDS/SDS/ADS);
       P2C least request, ring hash, Maglev, zone-aware, outlier detection, stats/tracing, Wasm
Service-to-service: central LB vs client-side vs sidecar mesh vs ambient vs proxyless gRPC
gRPC imbalance: L4 + long-lived HTTP/2 → L7/mesh, headless + client LB, MaxConnectionAge
K8s: ClusterIP (L4), headless, LoadBalancer, externalTrafficPolicy; Ingress → Gateway API
Cloud: AWS ALB/NLB/GWLB/Global Accelerator/Route 53; Azure LB/App Gateway/Front Door/Traffic Manager;
       GCP global external Application LB (single anycast IP)
Global LB: DNS (simple, slow failover) vs anycast + L7 edge (fast, per request); data layer is the hard part
```

---

### Suggested next topics (in order)
1. Caching strategies (Redis, cache-aside, write-through, invalidation, consistency)
2. API gateways, rate limiting algorithms and API design
3. WebSockets, SSE, WebTransport, long polling (real-time communication)
4. Service discovery & service mesh deep dive
5. Resilience patterns (timeouts, retries, circuit breakers, bulkheads, load shedding)
