# Walkthrough 5: Design a Metrics Monitoring & Alerting System

> **Prompt:** "Design a system that collects metrics from all our services and infrastructure, supports dashboards and queries, and fires alerts reliably."
>
> Why it's asked at Staff level: high-volume ingestion, time-series storage and compression, cardinality, query engines, multi-tenancy and — crucially — **alerting reliability** (the monitoring system must work when everything else is failing). Google's Monarch and Borgmon/Prometheus are reference points.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Scale: sources, series, sample rate? | Ingestion & storage | 1M hosts/containers, 500M active time series, 10 s resolution |
| Push or pull? | Collection design | Both (scrape services in Kubernetes; push from short-lived jobs/serverless) |
| Query patterns? | Storage layout | Dashboards (last hours), alert rules (last minutes, every 30–60 s), ad hoc investigations (days–weeks) |
| Retention? | Tiers | 15 days raw, 13 months downsampled (5 min), longer at 1 h |
| Multi-tenancy? | Isolation, cost | Many teams; per-team quotas |
| Alert latency? | Pipeline design | Fire within 1–2 minutes of condition |
| Global? | Topology | Multiple regions; queries across regions occasionally |

**Requirements:** ingest at scale, fast recent queries, durable long-term storage, reliable alert evaluation and notification, tenant isolation, cardinality controls.

---

## 2. Estimates (5–10 min)

```
Samples: 500M series / 10 s = 50M samples/s ingest
Raw size: 16 bytes/sample (8 B timestamp + 8 B float) → 800 MB/s uncompressed
With Gorilla-style compression (~1.3–2 bytes/sample): ~65–100 MB/s → ~6–9 TB/day
15 days raw: ~100–130 TB (+ replication)
Series index: 500M series × ~200 B labels → ~100 GB index (must be memory-friendly)
Alert rules: 1M rules evaluated every 60 s ≈ 17K rule evaluations/s, each touching recent data
```
**Implications:** compression is essential; recent data in memory; index of series labels is a first-class component; alert evaluation must read from a low-latency recent tier.

---

## 3. Data Model & APIs (10–13 min)

```
Series identity: metric name + labels  e.g. http_server_requests_total{service="orders", route="/v1/orders", code="500", region="in-1"}
Sample: (timestamp, value)
Types: counter, gauge, histogram (native/exponential buckets)

Ingest:  POST /api/v1/push  (OTLP / remote-write, batched, compressed)
Query:   PromQL-like:  sum by (route) (rate(http_server_requests_total{code=~"5.."}[5m]))
Alerts:  rules as code: expr, for: 5m, labels (severity, team), annotations (runbook)
```

---

## 4. High-Level Design (13–23 min)

```
Sources (apps, exporters, OTel SDKs)
   │ scrape (agents per cluster) / push (OTLP)
   ▼
Collection agents (per node/cluster): batching, relabeling, drop high-cardinality labels, local buffer
   ▼
Ingestion gateways (stateless): auth, tenant quotas, cardinality limits, validation
   ▼
Distributors → hash(series) → INGESTERS (replicated 3×, hold recent 2 h in memory + WAL)
                                   │ flush compressed blocks every 2 h
                                   ▼
                     Object storage (long-term blocks) + compactor (merge, downsample, retention)
                                   ▲
Query frontend (split by time, cache results) → Queriers (fan out: ingesters for recent data,
                                                 store gateways for historical blocks) → merge, dedupe replicas
Rule/alert evaluators (sharded by rule group) → query recent data → Alert manager (dedupe, group, route,
                                                 silence, inhibit) → paging/chat/email
Meta-monitoring: separate minimal stack watching the monitoring system itself
```
(This mirrors horizontally scalable Prometheus-compatible systems like Cortex/Mimir/Thanos; Google's Monarch is a regional in-memory design with global query federation.)

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Time-series storage & compression
| Technique | Detail |
|---|---|
| Columnar per series chunks | Samples for one series stored contiguously in time chunks (e.g., 120 samples / 2 h) |
| **Delta-of-delta timestamps** | Regular intervals compress to ~1 bit/sample |
| **XOR float compression** (Gorilla) | Consecutive similar values compress well → ~1.37 bytes/sample average reported by Facebook's Gorilla |
| Inverted index on labels | label=value → posting list of series IDs; intersect for queries |
| Block structure | 2 h blocks immutable → compacted into larger blocks (days) |
| Downsampling | 5 min and 1 h aggregates (min/max/sum/count) for long-range queries |
| Object storage for history | Cheap durable storage; queries pull index + chunks with caching |

### Deep dive B: Cardinality (the #1 operational risk)
- A label like `user_id` or `request_id` explodes series count → memory OOM in ingesters, index bloat, cost.
- Controls: per-tenant active-series limits, per-metric limits, label allow-lists, relabeling/dropping at agents, cardinality analysis tooling ("top series by metric/label"), reject with clear errors.
- **Staff point:** cardinality limits are a governance + product decision (communicate, give teams tools), not just a technical cap.

### Deep dive C: Alerting reliability
| Concern | Design |
|---|---|
| Alerts depend on the system being monitored | Run alert evaluation **close to sources (per region)**, not only globally; minimal dependencies |
| Ingestion lag → false negatives | Track ingestion delay; rules can require data freshness; alert on "no data" (absent series) |
| Duplicate evaluation | Rule groups sharded with leader election per shard; HA pairs with alert dedupe in the alert manager |
| Notification delivery | Alert manager cluster (gossip-replicated state), multiple channels, retries, escalation |
| **Watching the watcher** | Meta-monitoring stack independent of the main one + **dead man's switch** (always-firing heartbeat alert; if it stops arriving, page) |
| Alert quality | SLO burn-rate rules, grouping, inhibition (don't page 300 services when the network is down) |

### Deep dive D: Query performance
- Query frontend splits long ranges into day-sized subqueries, caches results (immutable past data).
- Queriers fan out; replicas deduplicated by series identity.
- Recording rules precompute expensive aggregations.
- Limits: max series per query, max samples, timeouts per tenant → protect from runaway queries.

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Mitigation |
|---|---|
| Ingester crash | 3× replication across AZs; WAL replay on restart; queries dedupe |
| Ingestion spike (e.g., incident → more metrics, new deploy with bad labels) | Rate/cardinality limits per tenant, backpressure to agents (buffer locally), shed lowest-priority tenants |
| Object storage slowness | Historical queries degrade; recent queries & alerting unaffected (served from ingesters) |
| Region outage | Regional independence for alerting; global queries partially unavailable |
| Query of death | Per-tenant query limits, timeouts, isolation (separate query pools) |
| Self-monitoring failure | Dead man's switch, external synthetic checks |

**SLIs for the monitoring system itself:** ingestion success rate, ingestion lag, query latency p99 (recent vs historical), rule evaluation lag/missed evaluations, notification delivery latency.

---

## 7. Scaling 10× & Evolution
- Ingesters scale horizontally by series hash; shuffle sharding of tenants to limit blast radius.
- Native/exponential histograms reduce series count for latency metrics.
- Tiered retention and per-tenant retention policies.
- Exemplars link metrics to traces; integrate with logs/traces (OTel).

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not store metrics in a general-purpose DB?" | "50M samples/s with time-ordered append, heavy compression and label-based queries fit a specialized TSDB; general DBs would cost 10× more storage and index poorly on labels." |
| "Push or pull?" | "Both: pull for long-lived services (health detection, central control), push for short-lived jobs and serverless; normalize at the gateway." |
| "How do you know alerts work during a major outage?" | "Regional alert evaluation, minimal dependencies, HA alert managers, a dead man's switch and an independent meta-monitoring stack." |
| "A team adds `user_id` as a label — what happens?" | "Agents/gateways enforce per-metric and per-tenant limits; the new series are rejected or the label dropped, the team is notified with tooling showing the offending metric." |
| "Why 3× replication in ingesters if blocks go to object storage?" | "Recent 2 h of data lives only in ingesters until flush; replication protects alerting and recent queries from node loss." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| Prometheus + Grafana | Explains ingestion, storage, query and alerting tiers with scaling and isolation |
| Ignores cardinality | Treats cardinality as the main risk with governance |
| Alerts as a feature | Designs alerting reliability (regional, HA, dead man's switch, meta-monitoring) |
| No query protection | Query frontends, caching, limits, isolation |

## 10. Common Mistakes
- Single centralized alert evaluator depending on cross-region queries.
- No limits on series/labels.
- Treating monitoring as non-critical (it's critical during incidents).
