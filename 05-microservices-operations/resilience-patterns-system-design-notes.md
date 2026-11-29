# Resilience Patterns: System Design Notes

> Goal: design systems that stay available and predictable when dependencies are slow, failing or overloaded — and avoid turning small failures into outages through retry storms, resource exhaustion and cascading failures.
>
> Progression: **Failure Mindset → Timeouts & Deadlines → Retries (backoff, jitter, budgets) → Idempotency → Circuit Breakers → Bulkheads → Rate Limiting vs Load Shedding → Backpressure → Fallbacks & Graceful Degradation → Hedging & Tail Latency → Health Checks & Self-Healing → Cascading & Metastable Failures → Architectural Resilience (cells, shuffle sharding, static stability) → Implementation (.NET, Java, mesh) → Testing (chaos engineering) → Interview Q&A**
>
> Related notes: `load-balancers-proxies-system-design-notes.md` (outlier detection, retries at proxies), `api-gateway-rate-limiting-api-design-notes.md` (rate limiting, idempotency keys), `service-discovery-service-mesh-notes.md` (mesh resilience), `caching-strategies-system-design-notes.md` (stampedes, stale data).

---

## 1. The Failure Mindset

### Everything fails, all the time
| Failure type | Examples |
|---|---|
| **Crash / unavailable** | Process dies, node lost, AZ outage, deploy bug |
| **Slow (gray failure)** | GC pauses, noisy neighbor, disk degradation, lock contention, network packet loss — **often worse than crashing**, because callers wait |
| **Overload** | Traffic spike, retry storm, thundering herd after recovery |
| **Partial / intermittent** | 1% of requests fail, one bad instance, flaky network path |
| **Incorrect responses** | Bad deploy returns wrong data, corrupted cache |
| **Dependency failure** | Database, third-party API, DNS, identity provider, cloud control plane |
| **Resource exhaustion** | Thread pools, connection pools, file descriptors, memory, disk, ephemeral ports |

### Why distributed systems amplify failure
- **Fan-out math:** if a request calls 10 services each with 99.9% availability, request success ≈ 0.999¹⁰ ≈ **99.0%**.
- **Tail latency amplification:** if one backend has p99 = 1 s and a request fans out to 100 backends, ~63% of requests (1 − 0.99¹⁰⁰) see at least one 1 s response.
- **Coupling:** a slow dependency holds threads/connections in callers → callers slow down → their callers slow down (**cascading failure**).

### Goals of resilience patterns
1. **Fail fast** instead of hanging.
2. **Contain** failures (blast radius).
3. **Recover** automatically from transient faults.
4. **Protect** overloaded components from more load.
5. **Degrade gracefully** instead of failing completely.

### The fallacies of distributed computing (Deutsch & Gosling)
The network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one administrator; transport cost is zero; the network is homogeneous. **Every resilience pattern exists because one of these is false.**

---

## 2. Timeouts

**Every remote call must have a timeout.** Default timeouts are often infinite or very long (e.g., .NET `HttpClient` default 100 s; many DB drivers wait indefinitely; Linux TCP connect can retry for ~2 minutes).

### Types of timeouts
| Timeout | What it bounds | Typical in-datacenter value |
|---|---|---|
| **Connect timeout** | TCP (+TLS) handshake | 100 ms – 1 s (fail fast to dead hosts) |
| **Read / response timeout** | Waiting for response after sending | Based on dependency latency percentiles |
| Per-attempt timeout | Each try in a retry sequence | ≤ overall timeout / attempts |
| **Overall request deadline** | Total time including retries | Caller's SLO budget |
| Idle timeout | Unused connections | Below LB/NAT idle timeouts |
| Pool acquisition timeout | Waiting for a connection from a pool | Short (ms) — waiting for a pool is a symptom of overload |
| Lock / queue wait timeout | Waiting for a resource | Short |

### Choosing timeout values
- Base on **measured latency of the dependency**: e.g., timeout ≈ p99.9 of healthy latency (+ margin). AWS Builders' Library suggests choosing an acceptable **false-timeout rate** (e.g., 0.1%) and setting the timeout at that latency percentile.
- Too long → threads tied up, cascading slowness. Too short → false failures, retries that add load.
- Revisit as dependencies change; alert on timeout rate.

### Deadline propagation (timeout budgets)
```
Client deadline: 1000 ms
 └─ API gateway (used 20 ms) → passes remaining 980 ms
     └─ Orders service (used 100 ms) → calls Payments with 850 ms (minus safety margin)
         └─ Payments → DB query with remaining budget
```
- Each hop passes the **remaining time**, not a fresh fixed timeout → downstream work stops when the caller has already given up (no wasted work).
- gRPC deadlines propagate automatically (`grpc-timeout` header); for HTTP, pass a header (e.g., `X-Request-Deadline`) or use framework support; in .NET, flow a `CancellationToken` linked to the deadline.
- **Server side:** check the deadline before expensive work; abandon queued requests whose deadline has passed.

### Timeout anti-patterns
| Anti-pattern | Problem |
|---|---|
| No timeout | Threads/connections held forever → cascading failure |
| Downstream timeout > upstream timeout | Caller gives up; callee keeps working (wasted capacity) |
| Same fixed timeout at every layer | Retries at inner layers exceed outer timeout |
| Timeouts without cancellation | Work continues after timeout (cancel the underlying operation) |

---

## 3. Retries

Retries handle **transient** faults (packet loss, a dying instance, brief overload, leader failover). They are **dangerous under sustained failure** because they multiply load.

### What to retry
| Retry | Don't retry |
|---|---|
| Connection failures, resets, timeouts (if idempotent) | 4xx client errors (400, 401, 403, 404, 422) — will fail again |
| 503 Service Unavailable, 429 (respect `Retry-After`) | Non-idempotent operations without idempotency keys |
| gRPC `UNAVAILABLE`, sometimes `DEADLINE_EXCEEDED`/`RESOURCE_EXHAUSTED` with care | Errors indicating overload when no budget remains |
| Throttling errors from cloud APIs | Business rule failures |

### Backoff strategies
| Strategy | Delay sequence (base 100 ms) | Issue |
|---|---|---|
| Immediate | 0, 0, 0 | Hammers failing service |
| Fixed | 100, 100, 100 | Synchronized clients retry together |
| **Exponential** | 100, 200, 400, 800 … (capped) | Still synchronized across clients |
| **Exponential + full jitter** | random(0, min(cap, base × 2ⁿ)) | **Recommended** — spreads retries evenly |
| Decorrelated jitter | min(cap, random(base, prev × 3)) | Good alternative (AWS article) |

```
full_jitter_delay(attempt) = random_between(0, min(cap, base * 2^attempt))
```
**Why jitter matters:** without it, thousands of clients that failed at the same moment retry at the same moments → synchronized waves of load (thundering herd) that keep the service overloaded.

### Retry amplification (retry storms)
```
User → Gateway (3 tries) → Service A (3 tries) → Service B (3 tries) → DB
Worst case: 3 × 3 × 3 = 27 DB calls for one user request
```
During an outage, this multiplies load exactly when the system is weakest.

### Controlling retries
| Technique | How |
|---|---|
| **Retry at one layer** | Usually the layer closest to the failure or the outermost; others don't retry (or retry only connection-level failures) |
| Low attempt counts | 1–2 retries max (3 total attempts) |
| **Retry budgets** | Allow retries only while retries ≤ X% of requests (e.g., 10–20%) over a window → under widespread failure, retries automatically stop (Finagle, Envoy retry budgets, gRPC retry throttling with token bucket) |
| **Circuit breakers** | Stop retrying a dependency that's clearly down |
| Respect `Retry-After` | Server tells you when to come back |
| Deadline-aware | Don't retry if the remaining deadline can't fit another attempt |
| Retry on different instance | Load balancers/mesh choose another host |
| Server-side signals | Overloaded server returns "don't retry" (e.g., gRPC pushback metadata, custom headers) |

### gRPC retry throttling (token bucket idea)
Each failure decrements tokens, each success increments a fraction; retries only allowed when tokens are above half → retries are automatically disabled when the failure rate is high.

---

## 4. Idempotency (prerequisite for safe retries)

An operation is **idempotent** if performing it multiple times has the same effect as once.

| Operation | Idempotent? |
|---|---|
| GET, PUT (replace), DELETE | Yes (by HTTP semantics) |
| POST (create), "increment balance", "send email" | No — retries cause duplicates |

### Making operations idempotent
| Technique | Example |
|---|---|
| **Idempotency keys** | Client-generated key per logical operation; server stores key → result; duplicates return stored result (payments, orders) |
| Natural keys / unique constraints | `INSERT ... ON CONFLICT DO NOTHING` on `(order_id)` |
| Conditional writes | `UPDATE ... WHERE version = 7` (optimistic concurrency), ETags |
| Set semantics instead of deltas | "Set status = SHIPPED" instead of "advance status" |
| Deduplication in consumers | Store processed message IDs (inbox pattern) |
| Exactly-once illusion | At-least-once delivery + idempotent processing |

**Rule:** never add retries to a non-idempotent operation without idempotency keys.

---

## 5. Circuit Breakers

Prevents a caller from repeatedly calling a dependency that is **failing or overloaded**, giving it time to recover and making the caller fail fast.

### State machine
```
           failure rate ≥ threshold (with min throughput)
  ┌────────┐ ─────────────────────────────────────────► ┌────────┐
  │ CLOSED │                                             │  OPEN  │  all calls fail fast
  │ (calls │ ◄──────────── trial calls succeed ───────── │        │  (or use fallback)
  │  flow) │                  ┌───────────┐              └───┬────┘
  └────────┘ ◄─── success ─── │ HALF-OPEN │ ◄── break duration elapsed
                              │ (limited  │
                              │  trials)  │ ── trial fails ──► OPEN
                              └───────────┘
```

| State | Behavior |
|---|---|
| **Closed** | Normal operation; track failures in a rolling window |
| **Open** | Reject calls immediately (exception or fallback) for a break duration |
| **Half-open** | Allow a limited number of trial requests; success → Closed, failure → Open |

### Configuration parameters
| Parameter | Typical |
|---|---|
| Failure ratio threshold | e.g., 50% over a sampling window |
| Minimum throughput | e.g., ≥ 20 calls in the window (avoid opening on 1 of 2 failures) |
| Sampling window | e.g., 10–30 s (sliding/time-based or count-based) |
| What counts as failure | Exceptions, timeouts, 5xx, slow calls above a threshold (slow-call rate) |
| Break duration | e.g., 5–30 s (exponential or fixed) |
| Half-open trial count | e.g., 1–10 permitted calls |

### Design considerations
| Consideration | Guidance |
|---|---|
| Granularity | Per dependency **and** ideally per endpoint/host — one bad endpoint shouldn't block healthy ones |
| Count slow calls as failures | Gray failures (slowness) are common |
| Fallback when open | Cached data, default value, degraded feature, queued for later |
| Don't count client errors (4xx) | They indicate caller bugs, not dependency health |
| Observability | Emit state change events/metrics; alert on open breakers |
| Distributed instances | Each client instance has its own breaker state (usually fine); shared state rarely needed |
| Interaction with retries | Retries happen **inside** the breaker (breaker sees final outcome) or outside (each try counted) — decide deliberately; typical: retry → circuit breaker → timeout (inner) ordering per library guidance |
| Proxy-level alternative | Envoy outlier detection ejects bad **hosts**; Envoy "circuit breakers" are actually **concurrency limits** (max connections/pending/requests) |

---

## 6. Bulkheads

Named after ship compartments: **isolate resources** so a failure in one part can't sink the whole ship.

```
Without bulkheads:                         With bulkheads:
┌────────────── shared thread pool (200) ──┐  ┌─ Payments pool (50) ─┐┌─ Search pool (50) ─┐┌─ Profile (50) ─┐
│ slow Search calls occupy all 200 threads │  │ unaffected            ││ saturated, rejects ││ unaffected     │
│ → Payments and Profile calls also stall  │  └───────────────────────┘└────────────────────┘└────────────────┘
└──────────────────────────────────────────┘
```

### Types of bulkheads
| Level | Examples |
|---|---|
| **Thread/concurrency pools per dependency** | Separate concurrency limits per downstream (Polly/Resilience4j bulkhead, semaphores) |
| **Connection pools per dependency** | Separate HTTP client/connection pools; DB pools per workload (OLTP vs reporting) |
| **Process/service isolation** | Separate deployments for critical vs non-critical endpoints (checkout vs recommendations) |
| **Queue isolation** | Separate queues/consumers per priority or tenant |
| **Tenant isolation** | Per-tenant quotas, dedicated resources for large tenants, **cell-based architecture** (§13) |
| **Infrastructure isolation** | Separate clusters/node pools/AZs/regions; dedicated database for critical paths |
| Read vs write paths | Read replicas for heavy reads; isolated analytics stores |

### Concurrency limit sizing (Little's Law)
```
concurrency = throughput × latency
e.g., 200 req/s to a dependency × 50 ms avg = 10 concurrent requests → limit ~15–20 with headroom
```
When the dependency slows to 500 ms, the bulkhead (limit 20) caps in-flight requests → excess fails fast instead of consuming all threads.

### Bulkhead + queue
Allow a **small bounded queue** in front of the bulkhead; reject when full (`BulkheadRejected`, 503). Unbounded queues just convert overload into latency and memory exhaustion.

---

## 7. Rate Limiting vs Load Shedding vs Throttling

| Mechanism | Decides based on | Protects | Response |
|---|---|---|---|
| **Rate limiting** | **Client identity** and agreed limits (per key/tenant/IP) | Fairness, quotas, abuse prevention | 429 + Retry-After |
| **Load shedding** | **Server's own health** (CPU, queue depth, latency, concurrency) | The server itself from collapse | 503 (+ Retry-After) or fast rejection |
| **Client-side throttling** | Client's observed rejection rate | The overloaded server (clients back off before sending) | Request not sent |
| Admission control | Capacity/priority at entry | System as a whole | Queue or reject |

A system can respect every client's rate limit and **still** be overloaded (e.g., many clients, expensive requests, degraded capacity) → load shedding is essential.

### Load shedding strategies
| Strategy | How |
|---|---|
| **Concurrency-based** | Reject when in-flight requests exceed a limit (fixed or adaptive) |
| **Queue-based** | Reject when queue length or **queue wait time** exceeds a threshold (better signal than length) |
| Latency-based | Reject when latency rises above SLO targets |
| CPU/memory-based | Reject when utilization is critical |
| **Priority / criticality-based** | Drop low-priority traffic first (Google's criticality levels: CRITICAL_PLUS, CRITICAL, SHEDDABLE_PLUS, SHEDDABLE); e.g., keep checkout, shed recommendations and analytics |
| **Deadline-aware** | Drop queued requests whose client deadline has already passed (work nobody will use) |
| **LIFO under overload** | Serve newest requests first (oldest likely timed out already); Facebook used adaptive LIFO + CoDel-style queue management |
| Shed early | Reject at the edge/gateway before doing expensive work (authentication, deserialization) |

### Adaptive concurrency limits
Automatically discover the right concurrency limit using latency feedback (TCP-congestion-control-inspired):
- **Netflix concurrency-limits** (Vegas/Gradient algorithms), **Envoy adaptive concurrency filter**.
- When latency rises above a baseline (min RTT), reduce the limit; when healthy, increase it (AIMD).

### Client-side adaptive throttling (Google SRE)
Each client tracks `requests` and `accepts` over the last ~2 minutes and rejects locally with probability:
```
P(reject) = max(0, (requests − K × accepts) / (requests + 1))      K ≈ 2
```
When the backend rejects most requests, clients stop sending most of them → the backend spends less effort rejecting and recovers faster.

### Cost of rejection
Rejecting must be **cheap**. If rejecting still requires full TLS, auth, parsing and DB lookups, the server collapses anyway. Shed as early and cheaply as possible.

---

## 8. Backpressure

Signal upstream to **slow down** instead of buffering unboundedly.

| Context | Mechanism |
|---|---|
| TCP | Receive window / flow control |
| HTTP/2, gRPC, QUIC | Stream and connection flow control windows |
| Reactive streams | Demand signaling (`request(n)`) — Project Reactor, Akka Streams, .NET `System.Threading.Channels` bounded channels (`BoundedChannelFullMode.Wait/DropOldest`) |
| Message queues | Consumers pull at their pace; producers see queue depth/lag; broker flow control (RabbitMQ) |
| Services | 429/503 with Retry-After; bounded queues that reject |
| Pipelines (Kafka consumers) | Pause partitions, limit in-flight batches |

**Golden rule: every queue must be bounded.** Unbounded queues hide overload until memory runs out, and requests waiting in them have often already timed out at the caller.

---

## 9. Fallbacks & Graceful Degradation

When a dependency fails, **return something useful** instead of an error.

| Fallback strategy | Example |
|---|---|
| **Cached / stale data** | Serve last known product price list, stale-if-error at CDN, cached recommendations |
| Default value | Default shipping estimate, generic recommendations ("popular items") |
| Degraded feature | Hide reviews widget; disable personalization; search without spell-correct |
| Alternative provider | Secondary payment gateway, backup SMS provider, alternate LLM model |
| Queue for later | Accept order, process payment asynchronously, notify user later |
| Read-only mode | Allow browsing when writes are failing |
| Static page | "We're experiencing issues" served from CDN |

### Graceful degradation design
- **Classify features by criticality**: core (checkout, login, viewing patient records) vs non-core (recommendations, analytics, badges).
- Non-core dependencies must never break core flows: **timeouts + circuit breakers + fallbacks** around them, often with aggressive timeouts.
- **Feature flags / kill switches** to manually disable expensive features during incidents ("brownout").
- Brownouts can also be automatic: progressively disable optional features as load rises.
- Communicate degradation in the UI honestly.

### Fallback pitfalls
| Pitfall | Problem |
|---|---|
| Fallback that calls another overloaded dependency | Moves the failure instead of containing it |
| Rarely exercised fallback code | Breaks when finally needed → test it (chaos, game days) |
| Silent incorrectness | Showing stale balances or stock levels as current can cause real harm — label or refuse for critical data |
| Fallback more expensive than the original | Amplifies load |

---

## 10. Hedging & Tail Latency

From Google's "The Tail at Scale" (Dean & Barroso):

| Technique | How | Trade-off |
|---|---|---|
| **Hedged requests** | Send the request to one replica; if no response after ~p95 latency, send a second copy to another replica; use whichever returns first, cancel the other | Small extra load (~5%) for large p99 reduction. **Only for idempotent reads** |
| Tied requests | Send to two replicas simultaneously with a note; whichever starts processing first tells the other to cancel | Lower extra load than naive duplication |
| Speculative retries | Retry before timeout when slower than expected | Similar to hedging |
| Micro-partitioning & selective replication | Many small partitions + replicate hot partitions | Balance load, reduce hot spots |
| Latency-aware LB | Route away from slow replicas (EWMA, P2C) | |
| Good-enough responses | Return partial results when some shards are slow (search, feeds) | Completeness vs latency |

Supported in: Polly v8 hedging strategy, gRPC hedging policy, Envoy request hedging, Cassandra speculative retry.

**Caution:** hedging adds load — disable or cap during overload (use budgets).

---

## 11. Health Checks & Self-Healing

| Mechanism | Purpose |
|---|---|
| Liveness probe | Restart stuck processes (deadlocks) — keep shallow |
| **Readiness probe** | Remove from load balancing when not ready (startup, draining, overloaded) |
| Startup probe | Allow slow starts without liveness kills |
| Outlier detection (passive) | Eject instances failing real traffic |
| Auto-healing | Orchestrators replace failed instances (K8s, ASGs, VMSS) |
| Autoscaling | Add capacity based on load (but **scaling is slower than spikes** — minutes) |
| Self-preservation | Stop evicting when too many instances look unhealthy simultaneously (likely a monitoring/network problem, not mass failure) |

### Health check pitfalls (recap)
- Deep checks against shared dependencies → whole fleet marked unhealthy → total outage.
- Liveness failures under load → restarts → less capacity → more load (death spiral).
- Fail-open/panic thresholds in LBs exist for this reason.

---

## 12. Cascading & Metastable Failures

### Cascading failure anatomy
```
1. Dependency D slows down (GC, disk, bad query)
2. Callers' threads/connections wait on D → pools exhausted
3. Callers become slow → their callers' pools exhaust
4. Health checks fail under load → instances removed → remaining instances get more load
5. Retries at every layer multiply load on D
6. Autoscaling adds cold instances that fall over immediately
→ Whole system down, even though only D had a problem
```
**Breakers in the chain:** timeouts, bulkheads, circuit breakers, retry budgets, load shedding, shallow health checks, slow start for new instances.

### Metastable failures
A system enters a **bad stable state** that persists **even after the trigger is removed**, sustained by a feedback loop (Bronson et al., "Metastable Failures in Distributed Systems").
| Trigger | Sustaining loop |
|---|---|
| Brief load spike | Retries keep load above capacity even after the spike ends |
| Cache cluster restart | Cold cache → DB overload → slow responses → timeouts → retries → DB stays overloaded |
| Brief network blip | Mass reconnects + TLS handshakes overload servers → more failures → more reconnects |
| GC pause | Requests time out → retried → more memory pressure → more GC |

**Signs:** the system doesn't recover on its own after the trigger is gone; throughput (goodput) collapses while load stays high.

**Defenses:** retry budgets, jittered backoff, load shedding that keeps goodput high, client-side throttling, cache warming and request coalescing, admission control during recovery, **ability to drop work quickly** (deadline checks), operating with headroom (don't run at 90% utilization), and runbooks to **reduce load manually** (disable retries, block non-critical traffic) to break the loop.

### Goodput vs throughput
Under overload, a server may process many requests whose callers have already timed out → **throughput high, goodput (useful completed work) near zero**. Load shedding and deadline checks maximize goodput.

---

## 13. Architectural Resilience

### Redundancy & isolation
| Pattern | Detail |
|---|---|
| Multi-AZ deployments | Survive data center failures; N+1 or N+2 capacity per AZ loss |
| Multi-region (active-passive / active-active) | Survive regional outages; data replication strategy is the hard part |
| **Cell-based architecture** | Split the system into independent **cells** (complete stacks serving a subset of customers/tenants), with a thin routing layer; a bad deploy or poison request affects only one cell (AWS, Slack, DoorDash use cells) |
| **Shuffle sharding** | Assign each customer a random small subset of workers (e.g., 2 of 8); a problematic customer affects only workers in their shard, and few other customers share the same combination → blast radius drops dramatically (Route 53 uses this) |
| **Static stability** | System keeps working when a dependency (especially a control plane) fails — e.g., pre-provisioned capacity in each AZ so losing one AZ needs no new launches; data plane keeps serving with last known config |
| **Constant work** | Do the same amount of work regardless of load/changes (e.g., push full config every interval instead of deltas) → no surprising load spikes during incidents (AWS Builders' Library) |
| Control plane vs data plane separation | Data plane (serving) must not depend on control plane (management APIs) availability |
| Avoid circular dependencies | Recovery tools must not depend on the failing system (Facebook 2021 DNS/BGP lesson) |
| Asynchronous decoupling | Queues between components absorb spikes and isolate failures |
| Deployment safety | Canaries, progressive rollouts per cell/AZ/region, automatic rollback, feature flags |

### Capacity & headroom
- Run with headroom (e.g., ≤ 60–70% utilization at peak) so failover and spikes don't tip into overload.
- Load test to find the **breaking point** and how the system behaves past it (does goodput collapse or plateau?).
- Pre-scale for known events.

---

## 14. Pattern Composition (order matters)

A typical client-side pipeline for an outbound call:
```
Request
  → Rate limiter (client-side, respect quotas)
    → Total request timeout (overall deadline)
      → Retry (with backoff + jitter, budget, idempotent only)
        → Circuit breaker (fail fast if dependency is down)
          → Bulkhead / concurrency limiter
            → Per-attempt timeout
              → Hedging (idempotent reads only)
                → Actual call
  ← Fallback (wraps the whole pipeline or specific failures)
```
This mirrors the **.NET `AddStandardResilienceHandler()`** default order: rate limiter → total timeout → retry → circuit breaker → attempt timeout.

### Server-side pipeline
```
Incoming request
  → Admission control / load shedding (cheap, early)
  → Rate limiting per client/tenant
  → Deadline check (drop already-expired work)
  → Bulkhead per endpoint/priority
  → Handler (with outbound calls using the client pipeline)
```

### Typical defaults (starting points, tune with data)
| Setting | Starting value |
|---|---|
| Connect timeout | 1 s (in-DC: 200–500 ms) |
| Per-attempt timeout | p99.9 of dependency latency |
| Total timeout | Caller SLO budget |
| Retries | 2 retries, exponential backoff with jitter, budget ~10–20% |
| Circuit breaker | 50% failures over 30 s with ≥ 20 calls, break 15–30 s |
| Bulkhead | Little's Law × 1.5–2 headroom |
| Queue | Small, bounded, reject when wait time exceeds a threshold |

---

## 15. Implementation Toolkit

### .NET
| Library | Notes |
|---|---|
| **Polly v8** | Resilience pipelines: retry, circuit breaker, timeout, rate limiter, **hedging**, fallback; telemetry via `System.Diagnostics.Metrics` |
| **Microsoft.Extensions.Http.Resilience** | Built on Polly v8; `AddStandardResilienceHandler()` for `HttpClient` (rate limiter, total timeout, retry, circuit breaker, attempt timeout), `AddStandardHedgingHandler()` |
| `System.Threading.RateLimiting` | Token bucket, fixed/sliding window, concurrency limiters; ASP.NET Core rate limiting middleware (`AddRateLimiter`) |
| `System.Threading.Channels` | Bounded channels for backpressure |
| `CancellationToken` | Deadline/cancellation propagation (always pass through to I/O) |
| ASP.NET Core | Request timeouts middleware, health checks (`AddHealthChecks`), Kestrel limits (max concurrent connections, request body size) |

```csharp
builder.Services.AddHttpClient<PaymentsClient>(c => c.BaseAddress = new("https://payments"))
    .AddStandardResilienceHandler(o =>
    {
        o.AttemptTimeout.Timeout = TimeSpan.FromMilliseconds(800);
        o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(3);
        o.Retry.MaxRetryAttempts = 2;              // exponential backoff + jitter by default
        o.CircuitBreaker.FailureRatio = 0.5;
        o.CircuitBreaker.MinimumThroughput = 20;
        o.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(15);
    });
```
(Remember: POST payments need idempotency keys before enabling retries for them, or configure retries only for safe methods.)

### Java / JVM
| Library | Notes |
|---|---|
| **Resilience4j** | CircuitBreaker, Retry, Bulkhead (semaphore & thread pool), RateLimiter, TimeLimiter; Spring Boot integration |
| Netflix Hystrix | Pioneered patterns; **in maintenance mode** — use Resilience4j |
| Spring Cloud Circuit Breaker | Abstraction over Resilience4j |
| Netflix concurrency-limits | Adaptive concurrency |

### Other
| Ecosystem | Tools |
|---|---|
| Go | `sony/gobreaker`, `failsafe-go`, `x/time/rate`, `singleflight` |
| Infrastructure | Envoy/Istio/Linkerd (timeouts, retries, outlier detection, circuit breakers, adaptive concurrency), API gateways, cloud LBs |
| Platform | Kubernetes probes, PodDisruptionBudgets, HPA, priority classes |

### Library vs mesh
| Library (in-app) | Mesh/proxy |
|---|---|
| Application-aware: knows idempotency, business fallbacks, cancellation | Language-agnostic, uniform, centrally configured |
| Fallbacks with business logic | Can't do business fallbacks |
| Per-language implementations | Network-level only |
**Use both deliberately:** mesh for outlier detection, connection limits, mTLS, basic timeouts; app for fallbacks, idempotency-aware retries, deadlines. Avoid **double retries**.

---

## 16. Observability for Resilience

| Signal | Why |
|---|---|
| Timeout rate per dependency | Detect slow dependencies and mis-tuned timeouts |
| Retry rate & retry-budget exhaustion | Early warning of amplification |
| Circuit breaker state changes | Dependency health; alert when open |
| Bulkhead/limiter rejections | Saturation per dependency |
| Load shedding rate by priority | Overload severity |
| Queue depth and **queue wait time** | Hidden latency |
| p50/p95/p99/p99.9 latency per dependency | Tail behavior |
| **Goodput** vs throughput | Detect metastable collapse |
| Saturation: pool usage, CPU, memory, GC pauses | Capacity headroom |
| Fallback usage rate | How often users get degraded experience |
| SLOs & error budgets | Decide when reliability work takes priority |
Distributed tracing shows where time goes (and which retries happened) across services.

---

## 17. Testing Resilience: Chaos Engineering

### Principles
1. Define **steady state** (SLO metrics).
2. Hypothesize it holds under a fault.
3. Inject real-world faults (latency, errors, instance/AZ loss, dependency outage, packet loss, clock skew, CPU/memory pressure).
4. Observe; minimize blast radius (start small, in staging, then production with safeguards).
5. Automate and run continuously.

### Tools
| Tool | Scope |
|---|---|
| Netflix Chaos Monkey / Simian Army | Instance termination (origin of the practice) |
| **AWS Fault Injection Service (FIS)** | AWS resources, AZ power interruption scenarios |
| **Azure Chaos Studio** | Azure resources, AKS faults (via Chaos Mesh) |
| Chaos Mesh, LitmusChaos | Kubernetes |
| Gremlin | Commercial platform |
| Toxiproxy | Network faults for tests (latency, timeouts, resets) |
| Istio/Envoy fault injection | HTTP delays/aborts per route |
| Polly chaos strategies (Simmy) | In-app fault injection in .NET |

### Game days
Scheduled exercises simulating major failures (region evacuation, database failover, third-party outage) to validate runbooks, alerts, fallbacks and team response.

---

## 18. Worked Example: Checkout Flow

```
Client → Gateway (rate limit per user, load shedding by priority: checkout = critical)
  → Checkout service (deadline 3 s)
      ├─ Inventory service: per-attempt 300 ms, 1 retry (idempotent reserve with reservation ID),
      │                     circuit breaker, bulkhead 30
      ├─ Pricing service:   200 ms timeout, fallback = cached price list (≤ 5 min old, flagged)
      ├─ Payments (external PSP): idempotency key per order, attempt timeout 2 s,
      │                     retries only on connection errors/503 with budget,
      │                     circuit breaker → fallback = secondary PSP or "pending payment" queue
      ├─ Recommendations:   100 ms timeout, no retries, fallback = omit widget (non-critical)
      └─ Notifications:     async via queue (never on the critical path)
  Order written with outbox → events published reliably
```
Failure scenarios:
- **Recommendations down:** checkout unaffected (timeout + fallback).
- **Payments PSP slow:** breaker opens → orders accepted as "payment pending", processed later; users informed.
- **Traffic spike 5×:** gateway sheds browsing/recommendation traffic first; checkout prioritized.
- **Pricing cache stale beyond limit:** fail the checkout rather than charging a wrong price (correctness over availability for money).

---

## 19. Interview Usage

### Phrases to have ready
- "Every network call gets a connect timeout, a per-attempt timeout and an overall deadline that propagates downstream."
- "Retries are limited to idempotent operations, use exponential backoff with full jitter, and are capped by a retry budget at a single layer."
- "Circuit breakers fail fast when a dependency is clearly unhealthy and count slow calls as failures."
- "Bulkheads give each dependency its own concurrency limit, so one slow dependency can't exhaust all threads."
- "Rate limiting enforces fairness per client; load shedding protects the server based on its own health and drops low-priority work first."
- "Every queue is bounded, and queued requests whose deadlines have passed are dropped."
- "Non-critical features degrade gracefully with fallbacks; critical correctness paths like payments fail safely rather than guessing."
- "To avoid metastable failures, I keep headroom, use retry budgets and client-side throttling, and have a way to shed load quickly."
- "Cells and shuffle sharding limit blast radius; static stability keeps the data plane running when control planes fail."

---

## 20. Practice Questions (with short answers)

**Q1. Why are slow dependencies often worse than dead ones?**
Dead dependencies fail fast (connection refused); slow ones tie up threads, connections and memory in callers, causing cascading slowness. Timeouts, bulkheads and slow-call-aware circuit breakers address this.

**Q2. How do you choose a timeout value?**
From the dependency's measured latency distribution (e.g., p99.9 plus margin) and an acceptable false-timeout rate, constrained by the caller's remaining deadline. Revisit as latency changes.

**Q3. What is deadline propagation and why does it matter?**
Passing the remaining time budget downstream so each service stops work once the original caller has given up, preventing wasted work and overload.

**Q4. Why add jitter to retries?**
Without jitter, clients that failed together retry together, producing synchronized load spikes. Full jitter spreads retries uniformly over time.

**Q5. How do retries cause outages, and how do you prevent it?**
Retries at multiple layers multiply load during failures (3 × 3 × 3 = 27×). Retry at one layer, limit attempts, use retry budgets, backoff + jitter, circuit breakers and respect Retry-After.

**Q6. Explain the circuit breaker states.**
Closed (normal, tracking failures) → Open after the failure threshold (fail fast) → Half-open after a break duration (limited trial calls) → Closed on success or back to Open on failure.

**Q7. What's a bulkhead? Give an example.**
Resource isolation per dependency or workload: separate concurrency limits/connection pools for payments vs search, so search slowness can't exhaust threads needed for payments.

**Q8. Rate limiting vs load shedding?**
Rate limiting enforces per-client limits for fairness and quotas (429). Load shedding rejects work based on the server's own overload signals and priorities to keep it alive (503), even when clients are within their limits.

**Q9. What is a metastable failure?**
A degraded state that persists after the trigger is gone, sustained by feedback loops like retries or cold caches. Prevent with retry budgets, load shedding, headroom, request coalescing and fast work-dropping.

**Q10. When would you use hedged requests?**
For idempotent, latency-sensitive reads with high tail latency (search, key-value reads). Send a backup request after ~p95 delay and cancel the slower one; cap with budgets to avoid overload.

**Q11. How do you make a payment API safe to retry?**
Idempotency keys stored with the payment result in one transaction; duplicates return the original result; retries only on safe failure types; circuit breaker and fallback (queue as pending).

**Q12. What's wrong with unbounded queues?**
They hide overload, grow memory until crash, and make requests wait so long that callers time out — the server then does useless work. Bound queues, reject early and drop expired work.

**Q13. What is static stability?**
Designing systems to keep operating without needing to change or call control planes during failures — e.g., pre-provisioned capacity per AZ and data planes that keep serving with last known configuration.

**Q14. How does shuffle sharding reduce blast radius?**
Each customer is assigned a random small subset of workers; a poisonous customer affects only its subset, and very few other customers share exactly the same subset, so most customers remain unaffected.

**Q15. Library-based resilience or service mesh?**
Both: the mesh provides uniform network-level protections (outlier detection, connection limits, basic timeouts); application libraries handle idempotency-aware retries, business fallbacks and cancellation. Avoid duplicate retries across layers.

**Q16. How do you test that resilience patterns actually work?**
Chaos engineering (fault injection for latency, errors, instance/AZ loss) with defined steady-state SLOs, starting with small blast radius; game days for major scenarios; Toxiproxy/Simmy in integration tests.

---

## 21. One-Page Cheat Sheet

```
Failures: crash, slow (gray — worst), overload, partial, incorrect, dependency, resource exhaustion
Fan-out: 0.999^10 ≈ 99%; tail latency amplifies with fan-out
TIMEOUTS: connect (fast), per-attempt (≈ p99.9), total deadline (SLO); propagate remaining budget
          (gRPC deadlines, CancellationToken); downstream < upstream; cancel work on timeout
RETRIES: transient + idempotent only; exponential backoff + FULL JITTER; 1–2 retries; ONE layer;
         retry budgets (~10–20%); respect Retry-After; deadline-aware; retry on another host
IDEMPOTENCY: keys, unique constraints, conditional writes, consumer dedupe — before enabling retries
CIRCUIT BREAKER: closed → open (failure ratio + min throughput, incl. slow calls) → half-open trials;
                 per dependency/endpoint; fallback when open; metrics on state changes
BULKHEADS: per-dependency concurrency/connection pools, separate deployments, queues, tenants, cells;
           size with Little's Law (throughput × latency)
RATE LIMIT (per client, 429) vs LOAD SHEDDING (server health, priority, 503) vs client-side throttling
Load shedding: concurrency/queue-wait/latency/CPU signals, priority classes, drop expired deadlines,
               LIFO/CoDel under overload, adaptive concurrency (Netflix, Envoy), reject cheaply & early
BACKPRESSURE: bounded queues everywhere; flow control; bounded channels; consumer-paced pull
FALLBACKS: stale cache, defaults, degraded features, alternate provider, async queue, read-only;
           classify critical vs non-critical; kill switches/brownouts; test fallbacks; don't fake money/stock data
HEDGING: backup request after ~p95 (idempotent reads), tied requests; cap during overload
HEALTH: shallow liveness, readiness for traffic, outlier ejection, panic thresholds, slow start
CASCADING: slow dep → pool exhaustion → upstream slowness → health ejection → retries → collapse
METASTABLE: persists after trigger (retries, cold cache, reconnect storms) → budgets, shedding, headroom
ARCHITECTURE: multi-AZ/region, cells, shuffle sharding, static stability, constant work,
              control/data plane separation, no circular recovery deps, async decoupling, safe deploys
ORDER (client): rate limit → total timeout → retry → circuit breaker → bulkhead → attempt timeout → (hedge) → call; fallback around
.NET: Polly v8, Microsoft.Extensions.Http.Resilience (AddStandardResilienceHandler / Hedging),
      System.Threading.RateLimiting, Channels; Java: Resilience4j; Mesh: Envoy/Istio (no double retries)
TEST: chaos engineering (FIS, Azure Chaos Studio, Chaos Mesh, Gremlin, Toxiproxy, Simmy), game days
OBSERVE: timeouts, retries, breaker state, rejections, queue wait, tail latency, goodput, fallback rate, SLOs
```

---

### Suggested next topics (in order)
1. Message queues & event streaming (Kafka, RabbitMQ, SQS, delivery semantics)
2. Database scaling (replication, partitioning/sharding, read replicas)
3. Consistency models & distributed transactions (CAP, PACELC, sagas, outbox, CDC)
4. Observability (OpenTelemetry, metrics, logs, traces, SLOs, alerting)
5. Classic system design walkthroughs (URL shortener, news feed, chat, notification system)
