# Staff-Level System Design Interview Framework (Google L6/L7 Calibration)

> How to run a 45-minute system design interview the way a strong Staff engineer does: drive ambiguity, quantify, commit to decisions, go deep where it matters, and handle pushback. Use this with the walkthroughs in this folder.

---

## 1. What Interviewers Evaluate at Staff Level

Google-style system design rubrics broadly assess these dimensions (exact wording varies by company):

| Dimension | Senior (L5) signal | **Staff (L6) signal** | Senior Staff+ (L7+) signal |
|---|---|---|---|
| **Problem exploration** | Asks clarifying questions | **Shapes the problem**: identifies the hard parts, negotiates scope, surfaces hidden requirements (consistency, abuse, compliance, cost) | Reframes the problem; questions whether it should be built this way at all |
| **Design** | Produces a working, standard design | Produces a design **justified by numbers and requirements**, with clear component responsibilities and data flows | Designs for organizational and multi-year evolution; platform thinking |
| **Depth** | Explains components | **Goes 2–3 levels deep** on the critical path (data model, consistency, failure handling) without prompting | Deep in several areas; connects low-level mechanics to system-level properties |
| **Trade-offs** | Lists pros/cons | **Makes decisions**: "I choose X because Y; I'd revisit if Z" | Quantifies trade-offs (cost, latency, risk) and their business impact |
| **Failure & operations** | Mentions replication | Systematically analyzes failure modes, overload, deploys, migrations, observability | Designs for blast radius, operability and org boundaries |
| **Communication** | Clear when asked | **Drives the interview**: structured, time-aware, checks in at decision points | Teaches; adapts depth to the interviewer |

**The core difference:** a Senior candidate answers the question; a Staff candidate **owns the problem** — the interviewer feels they're watching someone lead a real design review.

---

## 2. The 45-Minute Plan

| Time | Phase | Output |
|---|---|---|
| 0–5 min | **Clarify & scope** | Functional requirements (prioritized), non-functional requirements (numbers), explicit out-of-scope list |
| 5–10 min | **Estimate** | QPS (avg/peak), storage, bandwidth, hot set → 2–3 design implications stated aloud |
| 10–13 min | **API & data model** | Core APIs/events; key entities, keys, access patterns |
| 13–23 min | **High-level design** | Diagram of components and data flows for the main use cases (write path, read path) |
| 23–38 min | **Deep dives (2–3)** | The hardest parts: consistency, hot spots, scaling, correctness, failure handling — pick proactively, offer options, decide |
| 38–43 min | **Failure modes, operations, evolution** | What breaks, how you detect/mitigate, how it scales 10×, migrations |
| 43–45 min | **Wrap-up** | Summary of key decisions, risks and what you'd do next |

**Time discipline:** say the plan at the start ("I'll spend ~5 minutes on requirements, then estimates, then a high-level design, and I'd like to go deep on X and Y"). Interviewers reward candidates who manage time without being prompted.

---

## 3. Phase Playbooks

### 3.1 Clarify & scope (0–5 min)
Ask questions that **change the design**, not trivia.
| Category | High-value questions |
|---|---|
| Users & scale | How many users/DAU? Read/write ratio? Peak events? Global or regional? |
| Core use cases | Which 2–3 flows matter most? What's explicitly out of scope? |
| **Consistency** | Can users see stale data? Is double-processing acceptable? Money involved? |
| Latency | Interactive (p99 < 200 ms) or async OK? |
| Availability | What's the cost of downtime? Which parts must stay up? |
| Data | Retention? Size of items? Sensitive data (PII/PHI)? Residency? |
| Abuse & fairness | Spam, bots, noisy tenants? |
| Constraints | Existing systems? Team size? Cost sensitivity? Build vs buy? |

Then **summarize** requirements in 3–5 bullets and get agreement. State assumptions when the interviewer says "you decide."

### 3.2 Estimate (5–10 min)
- Keep it to a few minutes; round aggressively.
- **Always end with implications**: "1M QPS reads → caching is mandatory; 2K writes/s fits a single leader per partition; 50 TB/year → partitioned storage, but not exotic."
- If numbers are small, say so: "This fits on one well-sized database; I'll focus on correctness and availability instead of scale."

### 3.3 API & data model (10–13 min)
- APIs for the core flows only; include idempotency keys, pagination, and auth context where relevant.
- Data model with **access patterns**, keys and partitioning; note consistency needs per entity.

### 3.4 High-level design (13–23 min)
- Draw the **write path** and **read path** separately.
- Name responsibilities, not just boxes ("Fan-out service: pushes post IDs into follower timelines").
- Keep it simple first; add complexity only where requirements demand.
- Check in: "Does this cover the main flows? I'd like to go deeper on the feed generation and hot users next."

### 3.5 Deep dives (23–38 min)
Pick the parts where the design can fail:
| Typical deep-dive topics |
|---|
| Data partitioning & hot keys |
| Consistency, ordering, idempotency, exactly-once effects |
| Caching strategy & invalidation |
| Fan-out strategy (push vs pull) |
| Concurrency control (double booking, overselling) |
| Storage engine choice & data layout |
| Multi-region replication & failover |
| Backpressure, rate limiting, overload behavior |
| Security/tenancy isolation |

For each: **options → criteria → decision → residual risk**.
> "Three options: A, B, C. Given our requirement of X and estimate Y, I'll choose B. The risk is Z; I'd mitigate with W and monitor V."

### 3.6 Failure modes & operations (38–43 min)
Walk through systematically:
| Question | Example answer elements |
|---|---|
| What if a node/zone/region fails? | Replication, failover, RPO/RTO |
| What if a dependency is slow? | Timeouts, circuit breakers, fallbacks |
| What if traffic spikes 10×? | Autoscaling limits, load shedding, queues, caches |
| What if there's a bad deploy? | Canary, feature flags, rollback |
| How do we know it's healthy? | SLIs/SLOs, key metrics, alerts |
| How do we migrate/evolve? | Expand/contract, dual writes, backfills |

### 3.7 Wrap-up (43–45 min)
"Key decisions: … Biggest risks: … If I had more time: …" — leaves a strong final impression.

---

## 4. Handling Pushback

Interviewers push back to test reasoning, not because you're wrong.
| Pushback | Strong response pattern |
|---|---|
| "Why not just use X?" | Acknowledge X's merits, compare against requirements, decide (switch if X is better — changing your mind with reasons is a positive signal) |
| "What if the requirement changes to …?" | Identify which components change, which stay; explain the new trade-off |
| "That won't scale." | Ask which dimension; quantify; propose the scaling step (partitioning, caching, async) |
| "What happens when … fails?" | Walk the failure: detection → blast radius → mitigation → recovery → data correctness |
| "Can you simplify?" | Remove components; state what you lose |
| Silence / "hmm" | Check in: "Should I go deeper here or move on to X?" |

**Never** defend a weak decision stubbornly; **never** abandon a good decision without reasoning.

---

## 5. Signals That Separate Staff From Senior

| Senior-level answer | Staff-level answer |
|---|---|
| "We'll use Kafka for async processing." | "Writes are 50K/s with bursty spikes; I'll buffer through a partitioned log keyed by user ID to preserve per-user order and absorb bursts. Consumers are idempotent because delivery is at-least-once." |
| "Add a cache." | "Read:write is 100:1 and the hot set is ~40 GB, so a cache gives ~95% hit rate. I'll invalidate on write via events and protect against stampedes on celebrity keys with request coalescing." |
| "Use a SQL database." | "Bookings need serializable correctness per clinician slot; the scale is ~50 writes/s, so a single relational primary per region is enough. I'll prevent double booking with a conditional update on the slot row rather than distributed locks." |
| "Replicate across regions." | "RPO of seconds is acceptable for feeds but not for payments; feeds use async replication, payments stay single-region-primary per account with synchronous standby across zones." |
| Lists components | Explains **why each exists** and what breaks without it |
| Mentions monitoring | Names the SLIs, the burn-rate alert and what on-call does |
| Designs for today | Designs for today, **names the 10× bottleneck**, and what they'd change then |

---

## 6. Reusable Building Blocks (decide quickly)

| Need | Default choice | Switch when |
|---|---|---|
| Transactional data, moderate scale | Relational DB, single leader + replicas | Writes/storage exceed one node → partition by entity key |
| Massive key-based access | Partitioned KV / wide-column store | Need ad hoc queries → add search/warehouse via CDC |
| Read-heavy hot data | Cache-aside + TTL + event invalidation | Strong consistency reads → read from primary |
| Async work / decoupling | Durable queue or log (partitioned) | Need replay/multiple consumers → log over queue |
| Ordering per entity | Partition by entity ID | Global order needed (rare) → single sequencer/consensus |
| Exactly-once effects | At-least-once + idempotency keys + dedupe | Kafka→Kafka pipelines → transactions |
| Coordination/leader election | Consensus store (Chubby/etcd/ZooKeeper-style) + fencing tokens | — |
| Cross-service workflows | Saga/orchestration with compensation | Single DB possible → local transaction |
| Large blobs | Object storage + CDN, metadata in DB | — |
| Search | Inverted index fed by CDC | — |
| Analytics | Columnar warehouse/lake fed by CDC/streams | Real-time aggregates → stream processing |
| Global strong consistency | Consensus-replicated DB (Spanner-like) with higher write latency | Latency-sensitive → home-region partitioning |

---

## 7. Phrases That Signal Ownership

- "Before designing, let me confirm the requirements that drive the architecture…"
- "Given these numbers, the bottleneck will be X, so I'll focus the design there."
- "I'll start simple and add complexity only where a requirement forces it."
- "There are two reasonable options here; I'll pick A because…, and the cost is…"
- "The correctness-critical path is…; everything else can be eventually consistent."
- "Let's walk through what happens when this component fails."
- "At 10× scale, the first thing to break is…, and I'd address it by…"
- "If I owned this in production, the SLOs I'd set are…"

---

## 8. Practice Method

1. Pick a walkthrough problem; set a 45-minute timer; talk aloud or write.
2. Compare against the walkthrough: requirements missed, numbers, decisions, deep dives, failure modes.
3. Practice **the pushback section** with a friend or by recording yourself.
4. Re-do the same problem a week later with a twist (10× scale, new constraint).
5. Do mock interviews with Staff+ engineers; ask for rubric-based feedback.

### Walkthroughs in this folder
| # | Problem | Main deep dives |
|---|---|---|
| 1 | Global distributed rate limiter | Algorithms, distributed counting, consistency vs latency, failure policy |
| 2 | News feed | Fan-out strategy, celebrity problem, ranking pipeline, caching |
| 3 | Chat / messaging | Connection tier, delivery guarantees, ordering, presence, multi-device |
| 4 | Distributed key-value store | Partitioning, replication, quorums, conflict resolution, membership |
| 5 | Metrics monitoring & alerting | Ingestion, time-series storage, compression, queries, alerting reliability |
| 6 | Payment system | Idempotency, ledger, state machines, reconciliation, PSP failures |
| 7 | Collaborative document editor | OT vs CRDT, session routing, persistence, presence |
| 8 | Healthcare appointment scheduling | Double-booking prevention, multi-tenancy, compliance, integrations |
