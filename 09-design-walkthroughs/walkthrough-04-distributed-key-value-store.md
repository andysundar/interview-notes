# Walkthrough 4: Design a Distributed Key-Value Store

> **Prompt:** "Design a highly available, scalable key-value store (get/put/delete) used by many internal services."
>
> Why it's asked at Staff level: it's pure distributed systems — partitioning, replication, consistency models, failure detection, membership, repair and storage engines. Interviewers probe deeply (Dynamo/Cassandra vs Spanner/etcd-style designs).

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Consistency required? | AP (Dynamo) vs CP (Raft per shard) design | Offer both; tenants choose per keyspace — I'll design CP-per-partition with optional eventually consistent reads, and discuss the Dynamo alternative |
| Value sizes? | Storage engine, network | Up to 1 MB, typical 1 KB |
| Scale? | Partitioning | 100 TB data, 2M ops/s (80% reads) |
| Latency? | Replication mode | p99 < 10 ms in-region |
| Multi-region? | Replication topology | Region-local clusters; async cross-region replication for DR (stretch: global) |
| Operations? | Features | get, put (with optional compare-and-set), delete, range scan by key prefix (nice to have), TTL |
| Durability? | Replication factor | No acknowledged write loss on single node/AZ failure |

**Requirements:** linearizable reads/writes per key by default (opt-in stale reads), horizontal scale, survive AZ failure, automatic rebalancing, p99 < 10 ms.

---

## 2. Estimates (5–10 min)

```
Data: 100 TB × RF 3 = 300 TB raw; at 4 TB usable per node (leaving headroom) → ~75–100 nodes
Ops: 2M/s; per node ~25K–50K ops/s → 40–80 nodes for throughput → storage dominates
Partitions ("ranges"/"tablets"): target ~10 GB each → 10,000 ranges; ~100–300 ranges per node
  (small ranges → fast rebalancing and recovery)
```
**Implications:** range-based partitioning with many small ranges; per-range replication group; storage-bound sizing.

---

## 3. API (10–13 min)

```
Get(key, consistency = LINEARIZABLE | BOUNDED_STALE(ms)) → value, version
Put(key, value, ttl?, if_version?) → version         (CAS when if_version set)
Delete(key, if_version?)
Scan(start_key, end_key, limit) → [(key, value)]      (within a keyspace)
```
Clients use a **smart client library** caching the range → leader map (refreshed on redirects).

---

## 4. High-Level Design (13–23 min)

```
Clients (smart library: routing cache)
   │
   ▼
Storage nodes ── each hosts many RANGES; each range = Raft group of 3 replicas across 3 AZs
   │   range leader handles writes & linearizable reads; followers replicate log
   │   local storage engine: LSM-tree (RocksDB-like) per node, WAL
   ▼
Placement/metadata service (itself a small Raft-replicated store, Chubby/etcd-like):
   - range directory: key range → replicas, leader hint
   - node membership & health
   - rebalancing decisions (split, merge, move replicas)
```

### Why this shape (state it)
- **Range partitioning** supports prefix scans and splits hot/large ranges dynamically (Bigtable/Spanner/CockroachDB style).
- **Raft per range** gives linearizable per-key semantics and automatic leader failover; many small groups spread load.
- **Metadata service** is tiny and rarely on the data path (clients cache routing).

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Partitioning
| Option | Pros | Cons | Decision |
|---|---|---|---|
| Hash partitioning (consistent hashing) | Even distribution, no hot sequential writes | No range scans | Use if scans unnecessary |
| **Range partitioning with auto-split** | Scans, splits hot/large ranges | Sequential keys create hot ranges | ✔ default; mitigate sequential hot spots with **load-based splitting** and recommending hashed key prefixes for monotonic keys |

- Split when a range > 10 GB or > X QPS; merge small neighbors.
- Rebalance by moving replicas (add new replica → catch up via snapshot + log → remove old).

### Deep dive B: Replication & consistency
- **Write path:** client → range leader → append to Raft log → replicate to followers → commit on majority (2 of 3) → apply to storage engine → ack.
- **Linearizable reads:** served by leader holding a **leader lease** (avoid a log round trip per read); lease must expire before a new leader serves → relies on bounded clock drift; alternative: ReadIndex (confirm leadership with a heartbeat quorum).
- **Stale reads:** followers serve reads at a known applied index → lower latency, read scaling, bounded staleness.
- Fault tolerance: RF 3 tolerates 1 replica loss; place replicas in 3 AZs → survives an AZ outage.

### Deep dive C: The Dynamo-style alternative (show breadth)
| Aspect | Raft-per-range (CP) | Dynamo-style leaderless (AP) |
|---|---|---|
| Writes during partition | Minority side unavailable | Always writable (sloppy quorum, hinted handoff) |
| Consistency | Linearizable per key | Tunable quorums (W + R > N), conflicts possible |
| Conflict resolution | None needed | Vector clocks / LWW / application merge |
| Repair | Raft log catch-up / snapshots | Read repair, anti-entropy with Merkle trees |
| Best for | Metadata, inventory, configs, correctness-critical data | Shopping carts, sessions, high write availability |
**Decision:** CP default because most internal consumers need correctness (CAS, uniqueness); offer an AP keyspace mode later if write availability under partitions is critical.

### Deep dive D: Storage engine
- **LSM-tree** (memtable + WAL + SSTables + compaction): high write throughput; Bloom filters for point reads; leveled compaction for read-heavy keyspaces.
- Raft log and engine WAL: avoid double-writing (use the Raft log as WAL or co-locate).
- TTL via compaction filters; tombstones cleaned after replication safety window.
- Values up to 1 MB: large values stored separately (value log / blob separation) to reduce write amplification.

### Deep dive E: Failure detection & membership
- Nodes heartbeat to the placement service; Raft groups detect leader failure via election timeouts.
- Node declared dead after timeout → placement service schedules replacement replicas for its ranges (from remaining replicas).
- Avoid **rebalancing storms**: rate-limit replica movements; wait before replacing (node may be restarting).
- Gray failures (slow node): track per-replica latency, transfer leadership away from slow nodes.

---

## 6. Failure Modes & Operations (38–43 min)

| Scenario | Behavior |
|---|---|
| Single node failure | Affected ranges elect new leaders in ~1–3 s; under-replicated ranges re-replicated in background |
| AZ failure | Each range loses ≤ 1 replica → still has majority → available; re-replication after AZ returns or into remaining AZs if capacity |
| Network partition | Minority-side replicas can't commit writes; clients redirected to majority-side leaders |
| Metadata service down | Clients keep cached routing; data path continues; splits/rebalances pause |
| Hot key | Load-based split can't split a single key → cache in front, or key-level replication of reads via follower reads |
| Disk corruption | Checksums; replace replica from healthy peers |
| Cluster-wide bug in new version | Rolling upgrades by AZ, canary nodes, version compatibility for Raft messages |

**SLIs:** per-operation latency p99 by keyspace, error rate, under-replicated ranges, leader election rate, rebalancing queue, disk utilization, compaction debt.

---

## 7. Scaling 10× & Evolution
- More nodes; ranges split automatically; placement service handles more ranges (keep metadata hierarchical: meta-ranges as in Bigtable/Spanner).
- Multi-region: async replicas for DR; or global consensus (Spanner-style) for specific keyspaces with higher write latency; or geo-partitioned leaders (leader placed near data's primary users).
- Transactions across keys: add a transaction layer (Percolator-style or parallel commits) — mention as extension.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not consistent hashing like Dynamo?" | "If we didn't need scans and CAS-style linearizability, hashing with leaderless quorums is great. Our consumers need per-key correctness, so I chose range-partitioned Raft groups; hashed key prefixes still help with sequential keys." |
| "Raft leaders are bottlenecks." | "Each range has its own leader and we have thousands of ranges, so leadership is spread across nodes; hot ranges split by load." |
| "How do linearizable reads avoid a Raft round trip?" | "Leader leases with bounded clock drift, or ReadIndex confirmation; followers can serve bounded-stale reads." |
| "What if the placement service is wrong about a node being dead?" | "Raft safety doesn't depend on it — only majority commits matter. Mis-detection may cause unnecessary re-replication, which I rate-limit and delay." |
| "How do you handle a 1 MB value hot key?" | "Cache it close to clients, use follower reads, and push the owning team to shard the value." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| "Use consistent hashing and replicate 3×" | Chooses partitioning by requirement (scans, CAS), explains splits and rebalancing |
| Quorum math only | Contrasts CP-per-range vs AP-leaderless with when to choose each |
| Ignores read path consistency | Leader leases/ReadIndex vs follower reads |
| Ignores metadata & membership | Placement service, routing caches, rebalancing storms, gray failures |
| No storage engine depth | LSM choice, compaction, value separation, TTL |

## 10. Common Mistakes
- Single global leader.
- Forgetting how clients find data (routing).
- Assuming quorums give linearizability.
- No plan for rebalancing and hot keys.
