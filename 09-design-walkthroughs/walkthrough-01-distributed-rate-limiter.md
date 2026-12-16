# Walkthrough 1: Design a Global Distributed Rate Limiter

> **Prompt:** "Design a rate limiting service used by all of our public APIs worldwide. Clients are identified by API key. Limits differ by plan."
>
> Why it's asked at Staff level: small surface, but it tests distributed counting, consistency-vs-latency trade-offs, failure policies, hot keys, multi-region reasoning and operability.

---

## 1. Clarify & Scope (0–5 min)

### Questions that change the design
| Question | Why it matters | Assumed answer |
|---|---|---|
| What's being limited — requests/s, requests/day, concurrent requests, cost units? | Algorithm choice | Requests per second (burst) + requests per day (quota); some endpoints weighted |
| How precise must limits be? Is 5–10% overshoot acceptable? | Global strict vs approximate | Short-window limits may overshoot ~10%; daily paid quotas should be accurate within ~1% |
| Global or per-region limits? | Cross-region coordination | Limit is **global per API key** |
| Traffic volume? | Scale of counters | 5M requests/s peak globally across 6 regions |
| Number of keys and plans? | Memory, config distribution | 10M API keys, ~20 plans + per-customer overrides |
| Latency budget added per request? | Placement (inline vs async) | < 1 ms p99 added at the gateway |
| Fail open or closed if the limiter is down? | Availability vs protection | Fail open for normal APIs; closed for abuse-sensitive endpoints (login, OTP) |
| Who consumes it? | Integration | API gateways (Envoy-like) in every region |

### Requirements summary
- **Functional:** enforce per-key limits (per-second burst + daily quota), per-endpoint weights, plan-based configuration with overrides, return 429 + headers.
- **Non-functional:** < 1 ms p99 overhead, 5M checks/s, highly available (limiter outage must not take APIs down), global accuracy within agreed tolerances, observable (who is being throttled and why).
- **Out of scope:** DDoS mitigation at network layer (edge/CDN handles), billing.

---

## 2. Estimates (5–10 min)

```
Checks: 5M/s peak globally, ~1M/s per large region
Keys: 10M total; active per second maybe 500K
State per key per window: ~64 bytes (counter, timestamps) × a few windows → ~200 bytes
Active state: 500K × 200 B = 100 MB (tiny) — even all 10M keys ≈ 2 GB
```
**Implications (say aloud):**
1. Memory is not the problem — **request rate and latency are**.
2. A network round trip to a central store per request (~0.5–1 ms in-region, ~100+ ms cross-region) breaks the latency budget if done synchronously across regions → **cross-region coordination must be asynchronous**.
3. 5M ops/s to a central counter store is feasible but expensive and a hot-spot risk for big customers → **local aggregation** is valuable.

---

## 3. API & Configuration (10–13 min)

### Decision API (called by gateways; ideally in-process library + sidecar)
```
check(key_id, endpoint, cost=1) → { allowed: bool, remaining: int, reset_at: ts, retry_after_ms: int, policy_id }
```
### Response to client
```
HTTP 429 Too Many Requests
Retry-After: 2
RateLimit-Policy: "burst";q=100;w=1, "daily";q=1000000;w=86400
RateLimit: "burst";r=0;t=2
```
### Policy configuration
```
plan: pro
limits:
  - name: burst,  algorithm: token_bucket, rate: 100/s, capacity: 200
  - name: daily,  algorithm: fixed_window_quota, limit: 1,000,000/day, accuracy: strict
endpoint_weights: { "POST /v1/search": 5, default: 1 }
overrides: { key_123: { burst.rate: 1000/s } }
```
Config stored in a config service (versioned, audited), pushed to all gateways; **gateways cache config locally** (no per-request lookups).

---

## 4. High-Level Design (13–23 min)

```
Client ─► Regional API gateway (Envoy) ──► backend services
             │  in-process limiter (local token buckets + local counters)
             │      │ every 100–500 ms: report deltas, fetch global view
             ▼      ▼
       Regional limit service (stateless) ──► Regional counter store (Redis-like, sharded by key)
                                                   │ async replication of per-region usage
                                                   ▼
                                      Global aggregation (each region publishes usage deltas;
                                      every region computes global usage per key)
Config service ──push──► gateways (local cache)
```

### Two-tier design
| Tier | Purpose | Consistency |
|---|---|---|
| **Local (in gateway process)** | Burst limits with token buckets; immediate decision with zero network calls | Approximate (per gateway instance) |
| **Regional shared counters** | Aggregate usage across all gateway instances in a region | Near-exact within region |
| **Global aggregation** | Combine usage across regions for global limits | Eventually consistent (lag ~1 s) |

### Request flow
1. Gateway receives request → identifies `key_id`, plan, endpoint weight.
2. **Local check** against the key's local allowance (derived from its global limit share) → decide immediately.
3. Increment local counters; asynchronously batch-report deltas to the regional store (every ~100 ms).
4. Regional store aggregates; global aggregator syncs regional totals across regions (every ~0.5–1 s).
5. Gateways periodically refresh each active key's **allowance** = what's left of the global limit, allocated to this region/instance.

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Algorithm choice
| Algorithm | Fit |
|---|---|
| Fixed window | Daily quotas (simple, accurate counts); boundary bursts acceptable for daily windows |
| Sliding window log | Exact but O(requests) memory — not at 5M/s |
| Sliding window counter | Smooth per-minute limits, O(1) |
| **Token bucket** | **Burst limits** — allows bursts up to capacity, enforces average rate, supports weighted costs |
| GCRA | Equivalent to token bucket with one timestamp; elegant for distributed stores |
**Decision:** token bucket (or GCRA) for per-second burst limits; fixed-window counters for daily quotas.

### Deep dive B: Distributed accuracy vs latency
Options for a global per-key limit of 1,000 req/s served by 300 gateway instances in 6 regions:

| Option | How | Latency | Accuracy | Verdict |
|---|---|---|---|---|
| 1. Central store, synchronous check per request | Every request does an atomic increment in one global store | Cross-region RTT (100+ ms) | Exact | ✘ violates latency |
| 2. Regional store, synchronous; global limit split statically per region | Each region gets limit/6 | ~0.5–1 ms | Wrong if traffic is uneven (key uses only Mumbai → gets 1/6 of its limit) | ✘ unfair |
| 3. **Regional store sync + dynamic regional shares** | Region's share proportional to recent regional usage, recomputed every second from global aggregates | ~0.5–1 ms | Overshoot bounded by sync interval × rate | ✔ for strict-ish limits |
| 4. **Local token buckets with leases** | Each gateway leases a batch of tokens (e.g., 50) from the regional store; refills when low | ~0 ms most requests | Overshoot ≤ outstanding leases | ✔ best latency |

**Decision:**
- **Burst limits:** option 4 (local leases) for latency; overshoot bounded by lease size × instances (tune lease size per key's limit; small keys get small leases or go to regional store directly).
- **Daily paid quotas:** option 3 with stricter sync — overshoot of a few seconds of traffic on a daily quota is ≪ 1%.

**Quantify overshoot:** global limit 1,000/s, sync every 1 s, 6 regions → worst case each region allowed its share plus drift ≈ ≤ 1 s of excess traffic ≈ up to ~10% momentarily for spiky keys → acceptable per requirements.

### Deep dive C: Hot keys (one giant customer)
- A customer with a 100K req/s limit concentrates on one counter key in the regional store → single shard hot.
- Mitigations: **local leases** reduce store operations by 50–100×; **sub-key sharding** (`key_123#0..15`) with allowance split across sub-keys; dedicated limiter shards for top customers.

### Deep dive D: Failure policy
| Failure | Behavior |
|---|---|
| Regional store unavailable | Gateways continue with local buckets using last known allowance (degraded accuracy) → **fail open** with conservative local caps; alert |
| Global aggregation lagging/partitioned | Regions fall back to static share or last known shares; accept temporary unfairness |
| Abuse-sensitive endpoints (login/OTP) | **Fail closed** or use stricter local limits; these use per-region limits (global precision not needed) |
| Config service down | Gateways keep last config; new plan changes delayed |
| Gateway restart | Local state lost → small burst allowance reset; bounded by lease design |

**Key principle:** the rate limiter must never be a bigger availability risk than the abuse it prevents.

---

## 6. Operations & Observability (38–43 min)

| Item | Detail |
|---|---|
| SLIs | Limiter decision latency (p99 < 1 ms), check availability, % decisions made in degraded mode, global sync lag |
| Business metrics | Throttled requests per key/plan/endpoint; top throttled customers |
| Customer experience | Headers, dashboards for customers to see their usage, alerts to customers at 80% of quota |
| Safe rollout of limit changes | Shadow mode (log would-be throttles) before enforcing new policies; staged rollout by region |
| Abuse | Separate per-IP and per-account limits at the edge for anonymous traffic |
| Testing | Load tests with skewed key distributions; chaos tests killing the regional store |

---

## 7. Scaling 10× & Evolution

| At 50M checks/s | Change |
|---|---|
| Regional store ops | Larger leases, more local aggregation, more shards |
| Config size | Push deltas; partition config by key range |
| More dimensions (per user + per key + per endpoint + global service protection) | Hierarchical limits evaluated locally; layered with server-side load shedding |
| Cost-based limits (e.g., LLM tokens) | Pre-charge estimated cost, reconcile actual cost after response |

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not just use Redis with a Lua script?" | "That's exactly the regional store, and it's correct within a region. The problem is global limits and 5M/s: a synchronous cross-region call per request breaks latency, and big customers create hot shards. Local leases plus async global aggregation fix both." |
| "Your limits overshoot. A customer could exceed their quota." | "Yes, bounded by lease size and sync interval — I estimated ≤ ~1 s of excess traffic. For daily billing quotas that's < 0.01%. If the business needs exact enforcement for a specific limit, I'd route that key to synchronous regional checks and accept ~1 ms latency." |
| "What if the store is down?" | "Fail open with conservative local caps for normal endpoints, fail closed for abuse-sensitive ones, alert, and recover state from the next sync." |
| "How do you handle a customer upgrade mid-day?" | "Config push updates bucket parameters immediately; counters persist, so the new limit applies to remaining usage." |
| "Isn't this over-engineered?" | "If limits were per-region or traffic were 10K/s, a single Redis per region would be enough. The global requirement and 5M/s drive the two-tier design." |

---

## 9. Staff vs Senior Answer

| Senior | Staff |
|---|---|
| Picks token bucket + Redis | Separates burst vs quota semantics with different algorithms and accuracy targets |
| Ignores cross-region latency | Quantifies RTT vs latency budget and designs async global aggregation |
| "Fail open" | Differentiated failure policy by endpoint risk |
| No hot-key thinking | Leases, sub-key sharding, dedicated shards for big customers |
| Doesn't mention rollout | Shadow mode for new limits, customer-visible usage, abuse layering |

## 10. Common Mistakes
- Synchronous global counter per request.
- Treating all limits as needing exact global precision.
- No failure policy, or failing closed globally (limiter outage = API outage).
- Forgetting config distribution and caching.
- Not mentioning response headers / client behavior (Retry-After, backoff).
