# Deep-Dive Ladders — Three Levels of Follow-Up Questions per Core Topic

> Goal: practice the part of a Staff/Principal interview that decides the level — the **follow-up questions**. Interviewers pick one component of your design and keep asking "why?" and "what happens when…?" until they find the edge of your knowledge. These ladders rehearse that, one topic at a time.
>
> Each topic has: an **opening prompt**, three follow-up levels with **strong-answer outlines**, **red flags** that cap the level, and the **note to revise** from this repo.
>
> Related: `staff-design-interview-framework.md` (how the whole interview runs) and walkthroughs 1–8 (full designs).

---

## How the Ladders Work

```
Opening prompt         "Add a cache."                          ← everyone answers this
      │
      ▼
L1  Mechanism          "Which pattern? What TTL? What happens on a miss?"
      │                 Senior baseline: correct concepts, named trade-offs
      ▼
L2  Failure & scale    "Two writers race. A hot key melts one node. The cache restarts."
      │                 Strong Senior / Staff: failure modes, numbers, concrete mitigations
      ▼
L3  Judgment           "Is the cache worth it? How does this evolve? What would you measure?"
                        Staff / Principal: trade-offs across the org, cost, operability,
                        when NOT to do it, how to roll it out safely
```

| Level | What the interviewer is testing | What a strong answer sounds like |
|---|---|---|
| **L1** | Do you know how it works? | Precise mechanism, correct vocabulary, one clear trade-off |
| **L2** | Do you know how it breaks? | Specific failure scenario, numbers, mitigation, and its cost |
| **L3** | Can you make and defend decisions? | Options compared against requirements, second-order effects, migration path, how you'd know you were wrong |

### Answer pattern for every follow-up (≈60–90 seconds)
```
1. Direct answer first          "Cache-aside with a 5-minute TTL plus delete-on-write."
2. Why (tie to requirements)    "Reads are 50:1 and we tolerate seconds of staleness."
3. Trade-off / cost             "Short window of stale reads after concurrent writes."
4. Failure mode + mitigation    "Stampede on hot keys → request coalescing."
5. Signal you'd watch           "Hit ratio, origin QPS, p99, stale-read reports."
```

### How to practice
1. Answer the opening prompt out loud (2 minutes) **before** reading the levels.
2. Answer each level in ~90 seconds. Record yourself or practice with a partner.
3. Compare with the outline: did you include **numbers**, a **failure mode** and a **trade-off**?
4. Mark topics where you stalled at L2 or L3, and revise the linked note.
5. Repeat weak topics after a few days. Spaced repetition beats rereading.

---

## Table of Contents

**Part 1 — Foundations & Data**
1. [Capacity Estimation](#1-capacity-estimation)
2. [Caching](#2-caching)
3. [Replication & Read Replicas](#3-replication--read-replicas)
4. [Sharding & Partitioning](#4-sharding--partitioning)
5. [Consistency Models, CAP & PACELC](#5-consistency-models-cap--pacelc)
6. [Transactions & Isolation Levels](#6-transactions--isolation-levels)
7. [Consensus & Leader Election](#7-consensus--leader-election)
8. [Storage Engines & Indexes](#8-storage-engines--indexes)

**Part 2 — Asynchronous Systems**
9. [Message Queues & Kafka](#9-message-queues--kafka)
10. [Idempotency & Exactly-Once](#10-idempotency--exactly-once)
11. [Stream Processing](#11-stream-processing)

**Part 3 — Traffic & APIs**
12. [Load Balancing](#12-load-balancing)
13. [Rate Limiting](#13-rate-limiting)
14. [API Design](#14-api-design)
15. [Real-Time Connections](#15-real-time-connections)

**Part 4 — Reliability & Operations**
16. [Resilience: Timeouts, Retries & Circuit Breakers](#16-resilience-timeouts-retries--circuit-breakers)
17. [Observability & SLOs](#17-observability--slos)
18. [Multi-Region & Disaster Recovery](#18-multi-region--disaster-recovery)
19. [Deployment & Release Safety](#19-deployment--release-safety)

**Part 5 — Security & Platform**
20. [Authentication & Authorization](#20-authentication--authorization)
21. [Multi-Tenancy](#21-multi-tenancy)
22. [Kubernetes & Containers](#22-kubernetes--containers)

**Part 6 — AI Systems**
23. [RAG](#23-rag)
24. [AI Agents](#24-ai-agents)

**Wrap-up**
25. [Staff Moves That Work on Any Ladder](#25-staff-moves-that-work-on-any-ladder)
26. [Self-Scoring Sheet](#26-self-scoring-sheet)

---

# Part 1 — Foundations & Data

## 1. Capacity Estimation

**Opening prompt:** "Roughly how big is this system? 50 million daily active users posting and reading short messages."

**L1 — "Walk me through QPS and storage."**
- DAU 50M × 20 reads/day = 1B reads/day ÷ ~100K s/day ≈ **10K read QPS average**; peak ≈ 2–3× → **~30K**.
- Writes: 50M × 2 posts/day = 100M/day ≈ 1.2K QPS avg, ~3K peak.
- Storage: 100M × ~1 KB = 100 GB/day ≈ **36 TB/year** before replication (×3 → ~110 TB).
- State assumptions out loud and round aggressively.

**L2 — "Which number changes your design?"**
- Read:write ≈ 10:1 → read path dominates → caching/precomputed timelines.
- 30K peak QPS is fine for a sharded store, but **fan-out multiplies writes**: 3K posts/s × 200 followers = 600K timeline writes/s → this, not raw QPS, forces the fan-out decision.
- 36 TB/year → doesn't fit one node → partitioning from day one; hot/cold tiering for old posts.

**L3 — "How confident are you, and how would you validate before launch?"**
- Biggest uncertainty: follower distribution (celebrities) and peak factor (events). Give ranges, not points.
- Validate with load tests on production-like data, shadow traffic, and a capacity model tied to SLOs (utilization headroom ~60–70% for latency-sensitive tiers).
- Revisit quarterly: growth forecasts, cost per request, and which resource saturates first (Little's Law: concurrency = throughput × latency).

**Red flags:** precise numbers without assumptions; estimates that don't change any decision; ignoring peaks and replication.
**Revise:** `00-interview-foundations/capacity-planning-estimation-notes.md`

---

## 2. Caching

**Opening prompt:** "Reads on the product service are slow. Add a cache."

**L1 — "Which pattern, which TTL, what happens on a miss?"**
- **Cache-aside**: read cache → miss → read DB → populate with TTL. On write: update DB, then **delete** the key (not update).
- TTL chosen from staleness tolerance (e.g., 5 min for catalog, seconds for price/stock).
- Cache what's read-heavy and expensive; key design (`product:{id}:v2`) and serialization (compact, versioned).

**L2 — "Two requests race and the cache ends up stale. Also, one product goes viral."**
- Race: reader misses, reads old value; writer updates DB and deletes key; reader writes old value back → stale until TTL. Mitigations: short TTL as a safety net, **delayed double-delete**, versioned writes (only set if version ≥ cached), or CDC-driven invalidation from the DB log.
- Hot key: one shard saturates → **local in-process cache** (L1) with short TTL, key replication across shards, request coalescing.
- **Stampede** when a hot key expires → single-flight/locking per key, early probabilistic refresh, stale-while-revalidate.
- Cold start after cache restart → warm-up, gradual traffic, protect DB with concurrency limits.

**L3 — "Should this even be a cache? How do you run it org-wide?"**
- Alternatives: fix the query/index, read replicas, denormalized read model (CQRS), CDN for public data. Caches add a consistency problem and an outage dependency.
- Design for **cache failure**: the DB must survive a cold cache at peak, or you've built a hidden single point of failure (shed load, serve degraded).
- Measure: hit ratio by keyspace, origin QPS saved, p99 with and without cache, memory cost per request saved.
- Org scale: shared Redis vs per-service clusters (blast radius, noisy neighbors), key ownership conventions, eviction policy per workload, multi-region cache invalidation.

**Red flags:** "update the cache on write" without discussing races; no plan for stampedes or cache loss; TTL picked without reference to staleness requirements.
**Revise:** `04-data-and-storage/caching-strategies-system-design-notes.md`

---

## 3. Replication & Read Replicas

**Opening prompt:** "The primary database is CPU-bound on reads. Add read replicas."

**L1 — "How does replication work and what does a replica give you?"**
- Primary streams its WAL/binlog to replicas, which replay it. Async by default.
- Replicas scale reads and provide failover candidates; writes still go to one primary.
- Route reads via a proxy or connection strings; replicas lag by ms to seconds.

**L2 — "A user updates their profile, refreshes, and sees the old value. Then the primary dies."**
- Replica lag → **read-your-writes** anomaly. Fixes: read from primary for a short window after the user writes (sticky by session), or wait until the replica's replay position ≥ the write's LSN/GTID, or route that user's reads to the primary.
- Monotonic reads: pin a session to one replica to avoid going "back in time".
- Primary failure with async replication → promoting a replica can **lose the last acknowledged writes** (RPO > 0). Semi-sync/sync to one replica reduces loss at the cost of write latency.
- **Split brain**: old primary comes back accepting writes → fencing (STONITH, epoch/term numbers, revoke old leader's access).

**L3 — "Replicas vs caching vs sharding vs a distributed SQL database — what's your plan for 10× growth?"**
- Replicas scale reads only, add lag complexity, and each replica costs a full copy.
- Path: indexes/query fixes → cache hot reads → replicas → partition writes (functional split first, then sharding) → consider distributed SQL (Spanner, CockroachDB, Aurora Limitless/YugabyteDB) when cross-shard transactions dominate.
- Decide by bottleneck (read CPU vs write throughput vs storage) and team operability.
- Failover must be tested regularly (game days), with automated, fenced promotion and clear client reconnection behavior.

**Red flags:** treating replicas as always up to date; failover with no mention of data loss or split brain.
**Revise:** `04-data-and-storage/database-scaling-system-design-notes.md`

---

## 4. Sharding & Partitioning

**Opening prompt:** "The orders table is 20 TB and writes saturate the primary. Shard it."

**L1 — "What's your shard key and partitioning scheme?"**
- Key by the dominant access pattern: `customer_id` (orders read per customer) → hash partitioning for even distribution.
- Range partitioning when range scans matter (time), at the risk of hot ranges.
- Routing: lookup service or consistent hashing in the client/proxy (Vitess, Citus).

**L2 — "One enterprise customer has 30% of the orders. And you need to add shards."**
- **Hot partition**: split the big tenant (composite key `customer_id + bucket`), isolate whales on dedicated shards, or cell-based placement.
- **Resharding**: use many logical shards (e.g., 4,096) mapped to fewer physical nodes → move logical shards, not rows. Online migration: dual-write or CDC copy → verify → cut over per shard → keep rollback.
- Cross-shard queries (e.g., "all orders yesterday") → scatter-gather or a separate analytics store fed by CDC.
- Cross-shard transactions → avoid by key design; otherwise sagas.

**L3 — "Would you shard at all? What does it cost the organization?"**
- Alternatives first: archive cold data, vertical split by domain, bigger instances, partitioned tables in one DB, distributed SQL that shards transparently.
- Sharding costs: every query must carry the shard key, global uniqueness and secondary indexes get hard, ops tooling per shard (backups, schema migrations ×N), harder analytics.
- Make it a platform capability (Vitess/Citus or managed), not a per-team hand-rolled layer.
- Decision triggers: write throughput or storage that no single node can handle within a 2–3 year horizon.

**Red flags:** shard key chosen without access patterns; no plan for hot keys or resharding; assuming cross-shard joins are free.
**Revise:** `04-data-and-storage/database-scaling-system-design-notes.md`, `nosql-data-modeling-notes.md`

---

## 5. Consistency Models, CAP & PACELC

**Opening prompt:** "Is your system CP or AP?"

**L1 — "Explain CAP correctly."**
- During a **network partition**, a system must choose between consistency (reject or block some requests) and availability (answer, possibly with stale or conflicting data).
- CAP is about partitions only; "CA" isn't a real choice for distributed systems.
- Answer per operation: "Checkout is CP; product reviews are AP."

**L2 — "What about when there's no partition? And what can a client actually observe?"**
- **PACELC**: Else (no partition) choose Latency vs Consistency → synchronous replication across regions costs RTTs on every write.
- Spectrum: linearizable → sequential → causal → read-your-writes / monotonic reads → eventual.
- Show a concrete anomaly: user posts a comment, refreshes, comment missing (eventual) → session guarantees fix it cheaply.
- Tunable quorums (N, R, W): R + W > N gives overlapping reads/writes (but not full linearizability without extra care: sloppy quorums, hinted handoff, clock-based conflict resolution).

**L3 — "Which guarantees does the business actually need, and how do you prove you meet them?"**
- Map invariants to guarantees: "never double-spend" needs linearizable/serializable on the balance; "likes count" tolerates eventual.
- Prefer designs where strong consistency is **narrow** (one partition, one row) and everything else is eventual with reconciliation.
- Verify: Jepsen-style testing, consistency checkers in production (compare replicas, audit invariants), monitoring replication lag and conflict rates.
- Communicate staleness in the product (UX: "updating…") rather than pretending it doesn't exist.

**Red flags:** labeling a whole system CP/AP; "we'll use strong consistency everywhere" without latency cost; confusing ACID consistency with CAP consistency.
**Revise:** `04-data-and-storage/consistency-distributed-transactions-notes.md`

---

## 6. Transactions & Isolation Levels

**Opening prompt:** "Two users book the last seat at the same time. What happens?"

**L1 — "Which isolation level prevents double booking?"**
- Default Read Committed allows both to read "1 seat left" and both to insert → **write skew/lost update**.
- Fixes: atomic conditional update (`UPDATE seats SET held_by=? WHERE id=? AND held_by IS NULL` → check rows affected), `SELECT … FOR UPDATE`, unique constraint on (event, seat), or Serializable isolation.

**L2 — "Serializable is slow and you're getting deadlocks and retries."**
- Pessimistic locking: simple but contention, deadlocks (consistent lock order, short transactions, lock timeouts).
- Optimistic concurrency: version column, retry on conflict; great when conflicts are rare.
- Serializable (SSI in PostgreSQL): aborts on dangerous patterns → app must retry the **whole transaction** idempotently.
- Hot rows (flash sale) → move contention out of the DB: per-seat holds with TTL in Redis, queue requests per event, pre-split inventory into buckets.

**L3 — "Now the booking spans payment and an external EHR/ticketing system."**
- No distributed ACID across services → **saga**: hold seat (TTL) → charge → confirm; compensations: release seat, refund.
- Handle unknown outcomes (payment timeout) with idempotency keys and status reconciliation.
- Outbox pattern so DB state and emitted events don't diverge.
- Define the invariant the business cares about (no double booking vs. no empty seats) and which failure is cheaper (overbook then apologize, like airlines, vs. hold and expire).

**Red flags:** "use a transaction" without isolation level; check-then-insert without a constraint or lock; 2PC across microservices as the default.
**Revise:** `consistency-distributed-transactions-notes.md`, walkthrough 8 (healthcare scheduling)

---

## 7. Consensus & Leader Election

**Opening prompt:** "Only one scheduler instance may run jobs at a time. How?"

**L1 — "How do you elect a leader?"**
- Use a coordination service built on consensus (etcd, ZooKeeper, Consul) or a Kubernetes Lease: acquire a lease with TTL, renew periodically, others watch and take over on expiry.
- Raft basics: terms, majority votes, leader replicates log entries, commit when a majority acknowledges.

**L2 — "The old leader pauses for 40 seconds (GC), the lease expires, a new leader starts, then the old one wakes up."**
- Two leaders believe they're active → **fencing tokens**: each lease grants a monotonically increasing token; downstream resources (DB, storage) reject writes with older tokens.
- Leader should check lease validity before acting and stop if it can't renew (but clocks/pauses make this insufficient alone → fencing is the real fix).
- Quorum sizing: 3 nodes tolerate 1 failure, 5 tolerate 2; even numbers add no tolerance. Cross-region quorums add RTT to every commit.

**L3 — "Do you need a leader at all?"**
- Alternatives: partition the work (each job/shard owned by one worker via consistent hashing or lease per shard) → no single bottleneck; idempotent jobs so duplicates are harmless; queue-based work distribution.
- Operational cost of running etcd/ZooKeeper: disk latency sensitivity, quorum loss = unavailability, upgrades.
- Use the managed/platform primitive (Kubernetes Lease, DynamoDB conditional writes, Azure Blob leases) unless you need more.

**Red flags:** Redis `SETNX` lock with no TTL/fencing for correctness-critical work; even-sized clusters; ignoring process pauses.
**Revise:** `consistency-distributed-transactions-notes.md`, walkthrough 4 (distributed KV store)

---

## 8. Storage Engines & Indexes

**Opening prompt:** "You need to ingest 200K events/s and query recent events per device. Which storage engine?"

**L1 — "B-tree or LSM-tree?"**
- **LSM** (Cassandra, RocksDB, ScyllaDB): writes go to a WAL + memtable, flushed as sorted immutable SSTables → excellent write throughput.
- **B-tree** (PostgreSQL, MySQL): in-place updates in pages → good reads and range queries, more random write I/O.
- For write-heavy time series per device: LSM / wide-column with partition key `device_id + day`, clustering by time.

**L2 — "Read latency spikes every few hours and disk usage doubles temporarily."**
- **Compaction**: merging SSTables competes for I/O and needs free space (size-tiered can need ~2× space); choose leveled (read-heavy) vs size-tiered (write-heavy) vs time-window compaction (TTL'd time series).
- Amplification trade-offs: write amp (LSM compaction, B-tree page rewrites), read amp (LSM checks multiple levels → Bloom filters), space amp.
- Tombstones from deletes/TTL → slow reads until compacted; avoid delete-heavy queue-like patterns.
- Secondary indexes: each one adds write amplification; local vs global indexes in distributed stores.

**L3 — "How would you choose the database for a new platform team?"**
- Start from access patterns, consistency needs, data volume and the team's operational maturity, not the engine.
- Managed services vs self-hosted (ops cost, on-call burden); polyglot persistence connected by CDC rather than one DB for everything.
- Benchmark with realistic data and compaction steady state, not empty-database numbers.

**Red flags:** "NoSQL because it's faster"; ignoring compaction and tombstones; adding indexes without considering write cost.
**Revise:** `04-data-and-storage/storage-engines-database-internals-notes.md`

---

# Part 2 — Asynchronous Systems

## 9. Message Queues & Kafka

**Opening prompt:** "Decouple order placement from email, billing and analytics."

**L1 — "Queue or log? How does Kafka deliver to three consumers?"**
- Kafka topic `OrderPlaced` partitioned by `order_id`; each downstream is its own **consumer group** with independent offsets → fan-out without coupling.
- Queue (SQS/RabbitMQ) for task distribution with per-message ack; log (Kafka) for replay, ordering per key and multiple independent readers.
- Ordering only within a partition.

**L2 — "A consumer is slow, another crashes mid-batch, and one message always fails."**
- Lag grows → scale consumers up to the partition count (partitions cap parallelism); within-partition parallelism needs per-key ordering logic.
- Crash after processing but before committing offset → **reprocessing** (at-least-once) → idempotent consumers.
- Poison message → bounded retries with backoff → **DLQ** (retry topic + dead-letter topic), alert and replay tooling.
- Producer durability: `acks=all`, `min.insync.replicas=2`, replication factor 3, idempotent producer.
- Rebalancing storms → cooperative rebalancing, static membership.

**L3 — "How do you evolve events across 40 teams?"**
- Schema registry with compatibility rules (backward/full), versioned events, ownership per topic.
- Event design: thin (ID) vs fat (state) events, domain events vs CDC events; outbox pattern for consistency with the DB.
- Platform guardrails: quotas, retention per topic, naming conventions, consumer lag SLOs, cost (storage/egress, tiered storage).
- Know when not to use events: request/response needs, strong consistency across steps.

**Red flags:** assuming global ordering; exactly-once by default; no DLQ or replay story.
**Revise:** `03-async-and-realtime/message-queues-event-streaming-notes.md`

---

## 10. Idempotency & Exactly-Once

**Opening prompt:** "The client times out on a payment request and retries. How do you avoid charging twice?"

**L1 — "How does an idempotency key work?"**
- Client generates a unique `Idempotency-Key` per logical operation; server stores key → (request hash, status, response) with a TTL.
- First request processes; duplicates return the stored response. Different body with the same key → reject (409/422).

**L2 — "Two retries arrive concurrently, and the server crashes after charging but before saving the response."**
- Concurrency: insert the key row first with status `IN_PROGRESS` under a unique constraint; the second request waits or returns 409 "in progress".
- Crash window: store the key and the business effect in the **same transaction**; for external calls (payment provider), pass **your** idempotency key downstream and record the provider's reference.
- Unknown outcome (timeout from provider) → don't blindly retry with a new key; query status / reconcile.

**L3 — "Can you build exactly-once end to end?"**
- Exactly-once **delivery** is impossible over unreliable networks; you build **exactly-once effects** = at-least-once delivery + idempotent processing + deduplication.
- Kafka transactions give exactly-once within Kafka (read-process-write); side effects outside Kafka still need idempotency.
- Reconciliation as the final safety net: daily ledger vs provider settlement comparison; correct via compensating entries, never edits.
- Define dedup windows and key scope (per client, per merchant) and their storage cost.

**Red flags:** "Kafka gives exactly-once so we're fine"; idempotency check outside the transaction; generating a new key on retry.
**Revise:** `api-gateway-rate-limiting-api-design-notes.md`, walkthrough 6 (payments)

---

## 11. Stream Processing

**Opening prompt:** "Show the count of failed logins per user over the last 5 minutes, updated in real time."

**L1 — "Which window and which time?"**
- Sliding or hopping window (5 min, slide 1 min) keyed by user, using **event time** (when the login happened), not processing time.
- Engine: Flink or Kafka Streams; state per key in a state store with checkpoints.

**L2 — "Events arrive late and out of order; a job restart double-counts."**
- **Watermarks** estimate event-time progress; allowed lateness updates results for late events; very late data → side output.
- Watermark too aggressive → drops data; too conservative → latency. Idle partitions can stall watermarks.
- Exactly-once state with checkpoints (Flink barrier snapshots) + transactional/idempotent sinks; otherwise restarts duplicate outputs.
- State growth → TTL on state, RocksDB state backend, incremental checkpoints.

**L3 — "Streaming or batch? Who owns this pipeline?"**
- Does the business need seconds-fresh results? Micro-batch or periodic queries on a real-time OLAP store (Pinot, ClickHouse) may be simpler.
- Reprocessing story: replay from Kafka retention or backfill from the lake; versioned job logic.
- Operability: savepoints for upgrades, schema evolution, backpressure monitoring, cost of always-on clusters.

**Red flags:** processing time for business metrics; no late-data policy; ignoring state size.
**Revise:** `03-async-and-realtime/stream-processing-system-design-notes.md`

---

# Part 3 — Traffic & APIs

## 12. Load Balancing

**Opening prompt:** "Put a load balancer in front of the service."

**L1 — "L4 or L7, and which algorithm?"**
- L7 (HTTP-aware) for path routing, TLS termination, per-request balancing, retries; L4 for raw TCP/UDP, passthrough, very high connection rates.
- Algorithms: round robin for uniform requests; **least outstanding requests / power of two choices** for variable latency.
- Health checks: readiness endpoint, outlier ejection.

**L2 — "gRPC traffic all lands on one pod; deploys cause errors; one slow backend drags p99."**
- gRPC/HTTP2 multiplexes on long-lived connections → L4 pins them → use L7 per-request balancing (Envoy/mesh) or client-side balancing with periodic reconnection (max connection age).
- Deploy errors → connection draining, readiness gates, preStop delay so endpoints are removed before shutdown, slow start for new instances.
- Slow backend → outlier detection, least-request, timeouts + hedging for idempotent reads.

**L3 — "Global traffic: how do users reach the right region, and how do you fail over?"**
- DNS (latency/geo, health checks; limited by TTL caching) vs anycast global LB (fast failover, one IP).
- Capacity planning for failover (N+1 regions), avoiding retry storms during failover, regional isolation (cells).
- LB as a shared dependency: config changes are a top outage cause → staged rollout of LB config, validation, fast rollback.

**Red flags:** sticky sessions as default; no draining story; ignoring long-lived connections.
**Revise:** `02-traffic-and-edge/load-balancers-proxies-system-design-notes.md`

---

## 13. Rate Limiting

**Opening prompt:** "Limit each API key to 1,000 requests per minute."

**L1 — "Which algorithm?"**
- Token bucket (allows bursts up to bucket size, refills at a rate) or sliding window counter (smooth, cheap approximation).
- Return `429` + `Retry-After` / RateLimit headers; limit by API key, user, IP, or route.

**L2 — "You have 50 gateway nodes in 3 regions. Redis is the counter store. Redis gets slow."**
- Centralized counters: atomic Lua scripts in Redis, sharded by key; adds a network hop per request.
- Hot keys (one big customer) and Redis latency → **local token buckets with periodic sync / leases** (each node gets a share of the quota), accepting small overshoot.
- Fail-open vs fail-closed when the limiter is down: fail open for availability (with local fallback limits), fail closed for abuse-sensitive endpoints (login, payments).
- Multi-region: per-region quotas or async global reconciliation; exact global limits cost cross-region latency.

**L3 — "Rate limiting vs load shedding vs quotas — what's the product?"**
- Rate limits protect fairness and enforce plans; **load shedding** protects the service from overload by priority regardless of quota; quotas are commercial (monthly).
- Tiered limits per plan, burst allowances, self-service visibility for customers (headers, dashboards).
- Measure false positives (legit traffic throttled) and capacity saved; rollout in shadow/"log-only" mode first.

**Red flags:** fixed window without discussing boundary bursts; no failure policy; perfectly exact global limits as a requirement without cost discussion.
**Revise:** `api-gateway-rate-limiting-api-design-notes.md`, walkthrough 1 (rate limiter)

---

## 14. API Design

**Opening prompt:** "Design the API for listing and updating patient appointments."

**L1 — "Endpoints, methods, status codes, pagination."**
- `GET /patients/{id}/appointments?status=booked&limit=50&cursor=…`, `POST /appointments` (with `Idempotency-Key`), `PATCH /appointments/{id}` with `If-Match` ETag.
- Cursor pagination over offset (stable under inserts, efficient). Consistent error format (Problem Details).
- Complex search with a body → `QUERY` method or `POST /appointments:search`.

**L2 — "Two clinicians edit the same appointment; a client retries a POST; mobile apps lag behind on versions."**
- Optimistic concurrency: ETag/version → `412 Precondition Failed` on conflict.
- Idempotency keys on POST.
- Backward-compatible evolution: additive changes only, tolerant readers, deprecation headers and timelines; breaking changes → new version (`/v2` or media-type versioning).
- Large lists: field selection, compression, rate limits per client.

**L3 — "REST, gRPC or GraphQL across the organization? How do you govern 200 APIs?"**
- REST/JSON at the edge for partners and browsers, gRPC internally for low-latency typed contracts, GraphQL/BFF where many clients need flexible aggregation.
- Governance: API style guide, OpenAPI/proto linting in CI (Spectral, buf breaking), design reviews, a catalog with owners, consistent auth and error semantics.
- Interop standards in regulated domains (FHIR for healthcare) beat custom APIs.

**Red flags:** offset pagination for large data; no idempotency on POST; versioning without a deprecation plan.
**Revise:** `api-gateway-rate-limiting-api-design-notes.md`, `api-communication-fundamentals-notes.md`

---

## 15. Real-Time Connections

**Opening prompt:** "Push new messages to users instantly."

**L1 — "WebSockets, SSE or polling?"**
- WebSockets for bidirectional, frequent messages (chat); SSE for server → client streams over plain HTTP (notifications, LLM token streaming); polling for low-frequency updates.
- Connection tier (gateways holding sockets) separate from business logic.

**L2 — "10M concurrent connections; a gateway node dies; users switch networks."**
- Capacity in connections: ~100K–500K per tuned node → ~50–100 nodes; FDs, memory per connection, heartbeat cost.
- Routing messages to the right gateway: session registry (user → gateway) + pub/sub per gateway.
- Node death → 100K clients reconnect → **jittered exponential backoff**, connection rate limits, drain nodes gracefully during deploys.
- Missed messages → per-conversation sequence numbers; client resyncs from last seen sequence on reconnect.

**L3 — "Multi-region, offline devices, delivery guarantees — what do you promise?"**
- Promise at-least-once delivery with client-side dedup by message ID; durable store before ack; push notifications for offline devices.
- Home-region per conversation vs global replication: latency vs ordering complexity.
- Measure end-to-end delivery latency percentiles and missed-message rates, not just socket counts.

**Red flags:** relying on TCP for delivery guarantees; no reconnect storm plan; stateful gateways with business logic.
**Revise:** `03-async-and-realtime/realtime-communication-system-design-notes.md`, walkthrough 3 (chat)

---

# Part 4 — Reliability & Operations

## 16. Resilience: Timeouts, Retries & Circuit Breakers

**Opening prompt:** "Service A calls B, which calls C. C is slow sometimes."

**L1 — "What timeouts and retries do you set?"**
- Every call has a timeout based on the dependency's p99 and the caller's SLO; propagate **deadlines** so downstream doesn't work on abandoned requests.
- Retries only for idempotent operations and transient errors, with **exponential backoff + jitter**, limited attempts.
- Circuit breaker opens on high failure rate → fail fast → half-open probes.

**L2 — "C has an incident and the whole system goes down."**
- **Retry amplification**: 3 retries at each of 3 layers = up to 27× load on C → retry at one layer only, **retry budgets** (e.g., ≤10% extra), honor `Retry-After`.
- Thread/connection pool exhaustion in A and B → **bulkheads** (separate pools per dependency), concurrency limits.
- Load shedding by priority; fallbacks (cached/default responses); graceful degradation of optional features.
- Metastable failures: system stays down after the trigger is gone (retries, cold caches) → shed load to recover, then ramp up.

**L3 — "How do you make the whole organization resilient, not just one service?"**
- Shared resilience libraries/mesh defaults, dependency criticality tiers, timeouts budgeted along the call chain.
- Cell-based architecture to limit blast radius; static stability (no dependency on control planes during failure).
- Chaos engineering and game days with clear hypotheses; incident reviews feeding guardrails.

**Red flags:** retries everywhere; timeouts longer than the caller's timeout; circuit breakers without fallback behavior.
**Revise:** `05-microservices-operations/resilience-patterns-system-design-notes.md`

---

## 17. Observability & SLOs

**Opening prompt:** "How do you know the system is healthy?"

**L1 — "What do you measure?"**
- RED metrics per service (rate, errors, duration percentiles), USE for resources; structured logs with trace IDs; distributed traces (OpenTelemetry).
- **SLIs** from the user's perspective (successful checkout requests < 500 ms), **SLO** target (99.9% over 30 days).

**L2 — "Alerts are noisy and an outage was found by customers."**
- Alert on **SLO burn rate** (multi-window, e.g., fast burn 14.4× over 1 h and 5 min, slow burn over 6 h) instead of CPU thresholds.
- Error budget policy: budget exhausted → freeze risky launches, prioritize reliability.
- Detection gaps: synthetic probes for critical journeys; client-side telemetry.
- Cardinality explosion (user IDs as labels) → move high-cardinality data to traces/logs; tail-based sampling for traces.

**L3 — "Rolling this out across 300 services with a cost problem."**
- Standards (semantic conventions, required attributes), golden-path SDKs, OTel Collector pipelines (agent + gateway) for routing, sampling and redaction.
- Cost governance: per-team telemetry budgets, retention tiers, sampling policies, dropping unused metrics.
- SLO program: product owners agree on SLOs; reviews; error budgets tied to planning.
- Vendor neutrality via OTLP to ease migrations.

**Red flags:** dashboards without SLOs; alerting on causes instead of symptoms; logging PHI/PII.
**Revise:** `observability-system-design-notes.md`, `observability-at-scale-organization-notes.md`

---

## 18. Multi-Region & Disaster Recovery

**Opening prompt:** "The system must survive a full region outage."

**L1 — "What are RPO and RTO, and which DR strategy fits?"**
- RPO = acceptable data loss window; RTO = acceptable downtime.
- Strategies by cost: backup/restore (hours) → pilot light → warm standby → active-active (seconds/near zero).
- Choose per service tier, from business impact.

**L2 — "Failover day: replication lagged 30 seconds, DNS is cached, and the old region comes back."**
- Async replication → up to 30 s data loss → reconcile afterwards (compare logs, replay, customer communication) or use sync/consensus for critical data (with latency cost).
- Traffic failover: health-checked DNS (TTL caching tail) or global anycast LB; pre-scaled capacity in survivor regions.
- **Split brain**: fence the old region (stop writes, revoke credentials/leases) before promoting; controlled failback with resync.
- Dependencies: identity, secrets, DNS, CI/CD and observability must also work during a region loss.

**L3 — "Active-active everywhere?"**
- Active-active costs: conflict resolution (or data partitioned by home region), complexity, 2× capacity, cross-region egress.
- Often better: active-active for stateless and read paths, single-writer-per-partition for data, warm standby for less critical tiers.
- Regular DR tests with measured RTO/RPO; ransomware scenario (immutable, isolated backups) is a different DR plan than a region outage.

**Red flags:** "active-active" without data conflict strategy; DR plans never tested; ignoring control-plane dependencies.
**Revise:** `05-microservices-operations/multi-region-disaster-recovery-notes.md`

---

## 19. Deployment & Release Safety

**Opening prompt:** "How do you deploy this service 20 times a day safely?"

**L1 — "Rolling, blue/green or canary?"**
- Canary: 1% → 5% → 25% → 100% with automated analysis of error rate and latency against the baseline; automatic rollback.
- Blue/green for fast switch and rollback when running two full stacks is affordable.
- Feature flags decouple deploy from release.

**L2 — "The release includes a database schema change; the canary looks fine but errors appear at 100%."**
- **Expand/contract** migrations: add new column (compatible) → deploy code writing both → backfill → switch reads → remove old column later. Never a breaking schema change in the same release as code.
- Canary blind spots: low traffic misses rare paths, tenant-specific data, time-based issues → canary by cohort/region, longer bake times, synthetic tests.
- Rollback must be safe: forward-compatible data, flags to disable behavior instantly.

**L3 — "How do you raise deployment velocity across the org without more incidents?"**
- Measure DORA metrics (deployment frequency, lead time, change failure rate, time to restore).
- Progressive delivery platform (Argo Rollouts/Flagger), standardized pipelines, policy gates (tests, security scans, SLO health).
- Global config changes deployed like code (staged, validated), since config pushes cause many large outages.
- Ring-based rollouts (internal → small region → everyone) and freeze policies tied to error budgets.

**Red flags:** big-bang deploys; schema changes coupled to code; rollback that's never been exercised.
**Revise:** `05-microservices-operations/deployment-release-engineering-notes.md`

---

# Part 5 — Security & Platform

## 20. Authentication & Authorization

**Opening prompt:** "How do users and services authenticate to your APIs?"

**L1 — "Which flows and tokens?"**
- Users: OAuth 2.1 / OIDC Authorization Code + PKCE via an identity provider; short-lived access tokens, refresh tokens with rotation.
- Services: client credentials or **workload identity** (managed identity, SPIFFE/mTLS) instead of static secrets.
- APIs validate JWTs (signature, issuer, audience, expiry) and check scopes/roles.

**L2 — "A token is stolen; a user is fired and must lose access now; the SPA stores tokens in localStorage."**
- JWTs can't be revoked before expiry → short lifetimes (5–15 min), refresh-token revocation, sender-constrained tokens (DPoP/mTLS), or introspection for high-risk APIs.
- Immediate deprovisioning → revoke sessions at the IdP, deny-list `jti`/session IDs for the token lifetime, continuous access evaluation.
- SPA token theft via XSS → **BFF pattern**: tokens stay server-side, browser holds an HttpOnly, Secure, SameSite cookie.
- Authorization beyond roles: resource-level checks (can this clinician see this patient?) → ABAC/ReBAC.

**L3 — "Design authorization for 50 services and many tenants."**
- Centralized policy (OPA/Cedar/Zanzibar-style ReBAC like OpenFGA) with decentralized enforcement close to data; consistent decision logs for audit.
- Tenant isolation in every token and query; break-glass access with audit for emergencies (healthcare).
- Zero trust: authenticate every hop (mTLS + identity), least privilege, no network-location trust.

**Red flags:** long-lived JWTs with no revocation story; implicit flow; checking roles in the UI only.
**Revise:** `07-security/security-architecture-system-design-notes.md`, `web-authentication-cookies-sessions-jwt-paseto-notes.md`

---

## 21. Multi-Tenancy

**Opening prompt:** "Your SaaS serves 2,000 hospitals. How do you isolate tenants?"

**L1 — "Shared, pooled or siloed?"**
- Silo (database or stack per tenant): strongest isolation, highest cost. Pool (shared tables with `tenant_id`): cheapest, needs strict enforcement. Bridge: schema per tenant or a mix.
- Enforce tenant context everywhere: token claims → row-level security / query filters → cache keys → object storage prefixes → logs.

**L2 — "One large tenant causes noisy-neighbor problems; a bug leaks data across tenants."**
- Noisy neighbor: per-tenant rate limits and quotas, workload isolation (separate queues/partitions), move whales to dedicated cells.
- Leak prevention: database row-level security as defense in depth, tenant ID in every key, automated cross-tenant access tests, per-tenant encryption keys.
- Per-tenant observability (usage, errors, cost).

**L3 — "How does this evolve with enterprise requirements (data residency, customer-managed keys, custom SLAs)?"**
- **Cell-based architecture**: groups of tenants per cell, cells per region → blast-radius limits, residency, independent deploys; tenant router maps tenant → cell; tenant migration between cells.
- Tiered offering: pooled for small tenants, dedicated cells for large or regulated tenants, priced accordingly.
- Operability: fleet-wide schema migrations, per-cell canaries, tenant lifecycle automation (onboarding, offboarding, deletion proofs).

**Red flags:** relying only on application `WHERE tenant_id = ?`; cache keys without tenant; one global blast radius.
**Revise:** `security-architecture-system-design-notes.md`, walkthrough 8

---

## 22. Kubernetes & Containers

**Opening prompt:** "You're moving the service to Kubernetes. What matters?"

**L1 — "Which objects and settings?"**
- Deployment + Service + Gateway/Ingress; ConfigMaps and Secrets (synced from a vault); readiness/liveness/startup probes; requests and limits; HPA; PodDisruptionBudget; topology spread across zones.

**L2 — "After migration, p99 latency doubled and pods restart with exit code 137."**
- CPU limits → CFS **throttling** → check `cpu.stat`; raise/remove CPU limits, keep requests accurate, reduce parallelism.
- Exit 137 → OOMKilled: runtime heap + native memory > limit → set heap limit as % of container memory, right-size from working set.
- Deploy errors → readiness gates, preStop delay, graceful SIGTERM handling (exec-form ENTRYPOINT).
- DNS latency for external calls → ndots/search domains, NodeLocal DNSCache.

**L3 — "One shared cluster or many? How do you run Kubernetes for 100 teams?"**
- Cluster strategy: per environment/region, shared multi-tenant clusters with namespaces + quotas + policies vs dedicated clusters for regulated or noisy workloads.
- Platform engineering: golden paths (templates, Helm/Kustomize), GitOps (Argo CD), policy as code (Kyverno/Gatekeeper), cost visibility per team.
- Upgrades: Kubernetes minor versions every few months → blue/green clusters or surge node pools, API deprecation scanning.
- Know when Kubernetes is overkill (serverless or managed app platforms for small teams).

**Red flags:** liveness probes that check the database; no requests set; secrets in plain manifests in Git.
**Revise:** `11-k8s/k8s.md`, `10-linux/linux-os-fundamentals-notes.md`, `10-linux/linux-performance-troubleshooting-notes.md`

---

# Part 6 — AI Systems

## 23. RAG

**Opening prompt:** "Build a Q&A assistant over 2 million internal documents."

**L1 — "Walk me through the pipeline."**
- Ingest → parse → chunk (structure-aware, ~300–800 tokens with overlap) → embed → index (vector + keyword) with metadata and ACLs.
- Query → (rewrite) → **hybrid retrieval** (BM25 + vectors) → rerank → top-k chunks into the prompt with citations → generate.

**L2 — "Answers are confidently wrong, users see documents they shouldn't, and the embedding model must change."**
- Wrong answers: measure retrieval first (recall@k on a labeled set); fix chunking, add reranker, metadata filters, query rewriting; instruct to answer only from context and cite; abstain when retrieval confidence is low.
- **Permission leaks**: enforce ACLs at retrieval time (filter by user's groups/tenant), sync permission changes via CDC; never rely on the LLM to hide content.
- Model change → re-embed everything into a new index (dual index, backfill, shadow evaluation, switch alias).
- Prompt injection from documents → treat retrieved text as untrusted data, no sensitive tools in the same context.

**L3 — "How do you know it's good, and what does it cost at scale?"**
- Evaluation: retrieval metrics + answer faithfulness/correctness (LLM-as-judge calibrated with humans) + online feedback; regression suite in CI.
- Cost/latency: caching, smaller models for rewriting/reranking, prompt caching, context budgets.
- When RAG is wrong: structured questions → text-to-SQL or tools over the source system; agentic retrieval for multi-hop questions.

**Red flags:** vector-only search; no ACL story; evaluating only by "looks good".
**Revise:** `08-ai-systems/rag-retrieval-augmented-generation-notes.md`, `ai-data-readiness-vector-migration-notes.md`

---

## 24. AI Agents

**Opening prompt:** "Automate prior-authorization preparation with AI agents."

**L1 — "Workflow or agent? Single or multi-agent?"**
- Start with the least autonomy that works: fixed workflow with LLM steps where the process is known; agent loop where steps depend on findings.
- Multi-agent only for wide, parallel, separable work (evidence gathering from several sources), with an orchestrator giving workers explicit contracts (objective, tools, output schema, budget, stop condition).

**L2 — "The agent loops, invents patient data, and a document contains a prompt injection."**
- Loops/cost: max steps, token/time budgets, loop detection, escalation to a human.
- Hallucinations: schema-validated tool outputs, mandatory citations to source records, verifier step, deterministic code for dates/codes.
- Prompt injection: least-privilege tools per agent, untrusted content handled by agents without write/exfiltration tools, human approval before irreversible actions, egress restrictions.
- Reliability: durable execution with checkpoints, idempotent tools, resumable human-in-the-loop pauses.

**L3 — "How do you put agents into production responsibly across the company?"**
- Evaluation: outcome + trajectory metrics, multiple runs per case (pass^k), CI regression gates, online quality signals.
- Governance: agent identity + on-behalf-of user tokens, audit trails of every tool call, model/prompt versioning, data handling agreements (PHI).
- Platform: shared tool layer (MCP servers), observability (OTel GenAI spans), cost attribution per agent/tenant, approved model catalog.
- Measure business outcome (time saved, approval rates) and keep humans accountable for decisions.

**Red flags:** multi-agent by default; agents with broad write access; no evaluation beyond demos.
**Revise:** `08-ai-systems/ai-agents-multi-agent-strategies-notes.md`

---

# Wrap-up

## 25. Staff Moves That Work on Any Ladder

| Move | Example phrasing |
|---|---|
| **Tie back to requirements** | "Given we tolerate 5 seconds of staleness, I'd…" |
| **Quantify** | "At 3K writes/s × 200 followers that's 600K timeline writes/s, so…" |
| **Name the failure mode first** | "The interesting failure here is a stampede when the hot key expires." |
| **Offer options, then choose** | "Three options: A, B, C. I'd pick B because…, and revisit if…" |
| **State the cost of your choice** | "This costs us an extra network hop and a Redis dependency." |
| **Say when NOT to do it** | "If the dataset stays under 1 TB, I wouldn't shard at all." |
| **Make it observable** | "I'd watch hit ratio and origin QPS to know if this works." |
| **Plan the migration** | "Shadow mode first, then 1% of traffic, with a kill switch." |
| **Think organizationally** | "This should be a platform capability so 40 teams don't reinvent it." |
| **Admit the edge, then reason** | "I haven't run this at that scale; here's how I'd reason about it…" |

**Handling a question you can't fully answer:** say what you know, reason from first principles (what must be true, what could break), propose how you'd find out (benchmark, design review, expert). Interviewers reward structured reasoning over bluffing.

---

## 26. Self-Scoring Sheet

Score each topic after practice: **0** = stalled, **1** = partial, **2** = complete with numbers, failure mode and trade-off.

| # | Topic | L1 | L2 | L3 | Revisit on |
|---|---|---|---|---|---|
| 1 | Capacity estimation | | | | |
| 2 | Caching | | | | |
| 3 | Replication | | | | |
| 4 | Sharding | | | | |
| 5 | Consistency / CAP | | | | |
| 6 | Transactions & isolation | | | | |
| 7 | Consensus & leader election | | | | |
| 8 | Storage engines & indexes | | | | |
| 9 | Message queues & Kafka | | | | |
| 10 | Idempotency & exactly-once | | | | |
| 11 | Stream processing | | | | |
| 12 | Load balancing | | | | |
| 13 | Rate limiting | | | | |
| 14 | API design | | | | |
| 15 | Real-time connections | | | | |
| 16 | Resilience | | | | |
| 17 | Observability & SLOs | | | | |
| 18 | Multi-region & DR | | | | |
| 19 | Deployment safety | | | | |
| 20 | AuthN & AuthZ | | | | |
| 21 | Multi-tenancy | | | | |
| 22 | Kubernetes & containers | | | | |
| 23 | RAG | | | | |
| 24 | AI agents | | | | |

**Target before interviews:** every topic ≥ 1 at L3, and your "home" topics (healthcare platforms, observability, .NET/Kubernetes, agentic AI) at 2/2/2. Those are where interviewers will push hardest, based on your background.
