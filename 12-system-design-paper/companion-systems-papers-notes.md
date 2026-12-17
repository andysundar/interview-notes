# Companion Systems Papers — MapReduce, Percolator, Dynamo, Raft, Kafka & The Tail at Scale

> Goal: complete the picture started in `google-systems-papers-notes.md`. These six papers cover **batch and incremental processing**, the **leaderless (AP) vs consensus (CP)** split in storage, the **log** as the backbone of data systems, and **tail latency** at scale. Together they appear, directly or indirectly, in almost every system design interview.
>
> Progression: **MapReduce (batch) → Percolator (incremental + transactions) → Dynamo (availability-first storage) → Raft (consensus for strong consistency) → Kafka (the log) → The Tail at Scale (latency of the whole system) → cross-paper patterns → interview Q&A**
>
> Each paper has: *Problem*, *Architecture*, *How it works*, *Trade-offs*, *Descendants*, *Lessons for design interviews*, *Interview questions*.
>
> Related notes: `google-systems-papers-notes.md` (same folder), `04-data-and-storage/consistency-distributed-transactions-notes.md`, `database-scaling-system-design-notes.md`, `03-async-and-realtime/message-queues-event-streaming-notes.md`, `stream-processing-system-design-notes.md`, `05-microservices-operations/resilience-patterns-system-design-notes.md`, `02-traffic-and-edge/api-communication-fundamentals-notes.md` (fan-out/fan-in).

---

## Table of Contents

0. [How These Papers Connect](#0-how-these-papers-connect)
1. [MapReduce (2004)](#1-mapreduce-2004)
2. [Percolator (2010)](#2-percolator-2010)
3. [Dynamo (2007)](#3-dynamo-2007)
4. [Raft (2014)](#4-raft-2014)
5. [Kafka (2011)](#5-kafka-2011)
6. [The Tail at Scale (2013)](#6-the-tail-at-scale-2013)
7. [Dynamo vs Raft-Based Systems](#7-dynamo-vs-raft-based-systems)
8. [Cross-Paper Patterns](#8-cross-paper-patterns)
9. [Interview Q&A](#9-interview-qa)
10. [Cheat Sheet](#10-cheat-sheet)
11. [Reading List](#11-reading-list)

---

## 0. How These Papers Connect

```
PROCESSING                       STORAGE & CONSISTENCY                  DATA MOVEMENT
┌────────────────────┐          ┌────────────────────────────┐        ┌──────────────────────┐
│ MapReduce (batch,  │          │ Dynamo: AP, leaderless,    │        │ Kafka: distributed   │
│ on GFS)            │          │ eventual consistency       │        │ commit log; pull     │
│        │ too slow  │          │        ▲ the two big camps │        │ consumers; replay    │
│        ▼ for fresh │          │        ▼                   │        └──────────┬───────────┘
│ Percolator         │          │ Raft: CP, leader-based     │                   │ feeds
│ (incremental, txns │──uses───►│ consensus (etcd, Cockroach,│                   ▼
│ on Bigtable)       │          │ TiKV, Kafka KRaft)         │◄── KRaft ── stream processing,
└────────────────────┘          └────────────────────────────┘             CDC, event sourcing

CROSS-CUTTING: The Tail at Scale — why big fan-out systems are slow, and how to make them "tail-tolerant"
```

| Paper | Category | One-line idea | Descendants |
|---|---|---|---|
| **MapReduce** | Batch processing | Users write `map` and `reduce`; the framework handles distribution, shuffle and failures | Hadoop, Spark, Flink batch, Beam/Dataflow |
| **Percolator** | Incremental processing | Snapshot-isolation transactions + observers on top of Bigtable | TiDB/TiKV transaction model |
| **Dynamo** | Key-value store (AP) | Consistent hashing + sloppy quorums + vector clocks → always writable | Cassandra, Riak, Voldemort, ScyllaDB |
| **Raft** | Consensus | Understandable leader-based replicated log | etcd, Consul, CockroachDB, TiKV, Kafka KRaft |
| **Kafka** | Messaging / log | Partitioned append-only log; consumers track offsets; page cache + zero-copy | Kafka ecosystem, Redpanda, Pulsar (related), Kinesis, Event Hubs |
| **The Tail at Scale** | Latency engineering | Variability × fan-out = slow requests; hedge, tie, micro-partition | Hedged requests in gRPC/Envoy, Finagle, most RPC stacks |

---

## 1. MapReduce (2004)

*"MapReduce: Simplified Data Processing on Large Clusters", Dean & Ghemawat — OSDI 2004.*

### Problem
Google engineers repeatedly wrote custom distributed programs to process crawled documents and logs (inverted indexes, link graphs, statistics). Each one re-solved parallelization, data distribution, load balancing and failure handling.

### Programming model
```
map(k1, v1)            → list(k2, v2)        e.g., (doc_id, text) → [(word, 1), …]
shuffle: group by k2   → (k2, list(v2))      done by the framework
reduce(k2, list(v2))   → list(v3)            e.g., (word, [1,1,1]) → (word, 3)
```

### Architecture and execution
```
Input files on GFS, split into M pieces (16–64 MB)
      │
      ▼
MASTER: assigns M map tasks and R reduce tasks to idle workers, tracks state, handles failures
      │
 ┌────┴────────────────────── MAP PHASE ───────────────────────────┐
 │ Worker 1: read split (near the data: GFS locality) → map() →    │
 │           write intermediate pairs to LOCAL DISK, partitioned   │
 │           into R files by hash(key) mod R  (optional COMBINER)   │
 └────┬────────────────────────────────────────────────────────────┘
      │ SHUFFLE: reducers fetch their partition from every mapper (RPC), then SORT by key
 ┌────▼────────────────────── REDUCE PHASE ────────────────────────┐
 │ Worker: for each key → reduce(key, values) → append to output    │
 │         file on GFS (one file per reduce task)                   │
 └──────────────────────────────────────────────────────────────────┘
```

### Fault tolerance and performance
| Mechanism | Detail |
|---|---|
| **Re-execution** | Master pings workers; on failure, re-runs its in-progress tasks **and its completed map tasks** (their output was on the dead machine's local disk) |
| Deterministic functions | Re-execution gives the same result as a sequential run; output committed by atomic rename |
| **Backup tasks (speculative execution)** | Near the end, duplicate the remaining in-progress tasks; whichever finishes first wins → cuts the long tail from stragglers (bad disks, overloaded machines) |
| **Data locality** | Schedule map tasks on or near machines storing the input split → saves network bandwidth |
| Combiner | Partial reduce on the map side (e.g., sum word counts locally) → less shuffle data |
| Skipping bad records | Deterministic crashes on specific records → skip them after repeated failures |
| Master failure | Rare (single machine) → abort and let the user retry |

### Trade-offs
- Great throughput for huge batch jobs; **high latency** (minutes to hours) and full reprocessing of all data for each run.
- Every stage writes to disk → iterative algorithms (ML, graph) are slow.
- Only two stages; complex pipelines become chains of jobs.

### Descendants
Hadoop MapReduce; **Spark** (in-memory datasets, DAGs of stages, much faster for iterative work); FlumeJava and MillWheel → **Dataflow/Apache Beam**; Flink. Ideas such as data locality, shuffle by key and speculative execution remain everywhere.

### Lessons for design interviews
- **Move computation to data**; minimize data shuffled across the network.
- Make tasks **idempotent and deterministic** so failures are handled by retrying.
- Partition by key (hash) so all values for a key meet in one place.
- Stragglers dominate completion time at scale → speculative/backup execution.

### Interview questions
- **Why re-run completed map tasks after a worker dies?** Their output lived on that worker's local disk and is now unreachable to reducers.
- **What's a combiner and when can you use it?** A local pre-aggregation; valid when the reduce operation is commutative and associative (sum, max).
- **Why did Spark largely replace MapReduce?** In-memory data sharing across stages, general DAGs and better APIs, especially for iterative and interactive work.

---

## 2. Percolator (2010)

*"Large-scale Incremental Processing Using Distributed Transactions and Notifications", Peng & Dabek — OSDI 2010.*

### Problem
Google's web index was rebuilt with MapReduce batches: even if a small fraction of pages changed, the whole pipeline reran → new pages took days to appear. Google wanted to **update the index incrementally** as each document was crawled, which requires concurrent updates to shared data **with transactions**, something Bigtable (single-row atomicity) lacked.

### Key ideas
```
PERCOLATOR = Bigtable  +  cross-row, cross-table ACID transactions (SNAPSHOT ISOLATION)
                       +  a TIMESTAMP ORACLE (strictly increasing timestamps)
                       +  OBSERVERS (code triggered when a column changes)
```

### How transactions work (client-driven 2PC, state kept in Bigtable)
```
Every data cell has extra columns:   data | lock | write   (all versioned by timestamp)

1. start_ts = oracle.get()          → reads see the snapshot at start_ts
2. Buffer writes in the client
3. PREWRITE (phase 1): for each cell, check no newer write and no lock → write data@start_ts
                       and a LOCK; one cell's lock is the PRIMARY, the others point to it
4. commit_ts = oracle.get()
5. COMMIT (phase 2): replace the primary lock with a WRITE record (commit_ts → start_ts)
                     ← this single-row Bigtable operation is the commit point
6. Asynchronously convert secondary locks to write records

Crash recovery: a reader finding a stale lock checks the PRIMARY:
  primary committed → roll the secondary forward;  primary still locked & owner dead → roll back
```

| Component | Role |
|---|---|
| **Timestamp oracle** | Centralized server handing out monotonically increasing timestamps; batches requests for throughput |
| **Observers** | Like database triggers: run when a watched column changes; chains of observers implement the pipeline |
| Notifications | A special "notify" column; workers scan for dirty cells and run observers (at most one observer run per change in effect) |

### Trade-offs
- Index freshness improved dramatically (Caffeine), but **cost per document** was much higher than MapReduce: many small transactions, lock columns, extra reads.
- Snapshot isolation allows **write skew** (not serializable).
- The timestamp oracle is a central dependency (mitigated by batching and replication).
- Best when updates are small relative to the dataset and latency matters; MapReduce is still better for full recomputation.

### Descendants
**TiDB/TiKV**'s optimistic transactions follow the Percolator model (PD acts as the timestamp oracle). The general idea of incremental view maintenance appears in streaming systems and change-data-capture pipelines.

### Lessons for design interviews
- **Batch vs incremental** is a latency vs cost trade-off; choose by freshness requirements.
- You can layer multi-row transactions on a store with only single-row atomicity: locks as data, a primary lock as the commit point, lazy cleanup.
- A centralized timestamp source is simple and works if batched; Spanner's TrueTime and HLCs are alternatives.

### Interview questions
- **How does Percolator commit atomically across rows?** The commit point is a single-row write that replaces the primary lock with a write record; all secondary locks reference the primary.
- **What happens if a client crashes mid-commit?** Later readers find its locks and resolve them by checking the primary: roll forward if committed, roll back if not.
- **Why not just use MapReduce?** Batch latency: incremental processing makes freshly crawled pages searchable in minutes rather than days.

---

## 3. Dynamo (2007)

*"Dynamo: Amazon's Highly Available Key-value Store", DeCandia et al. — SOSP 2007.*

### Problem
Amazon's shopping cart and similar services must **always accept writes**, even during server failures and network partitions, with latency guaranteed at the **99.9th percentile**. Strong consistency was less important than availability ("add to cart" must never fail).

### Techniques
| Problem | Technique | Advantage |
|---|---|---|
| Partitioning | **Consistent hashing with virtual nodes** | Incremental scalability; load spread evenly; heterogeneous machines get more vnodes |
| High availability for writes | **Vector clocks** with reconciliation during reads | Version size decoupled from update rate |
| Temporary failures | **Sloppy quorum + hinted handoff** | Writes succeed even when some replicas are down |
| Permanent failures | **Anti-entropy with Merkle trees** | Replicas sync in the background with minimal data transfer |
| Membership & failure detection | **Gossip protocol** | Decentralized; no central registry |

### Architecture
```
            Consistent hash ring (each physical node owns many virtual nodes)
                         A ─── B
                       /         \
                     H     key K   C        Key K hashes between A and B
                     |      ●      |        → coordinator = B; PREFERENCE LIST = next N
                     G             D          distinct physical nodes: B, C, D  (N = 3)
                       \         /
                         F ─── E

Write(K) with N=3, W=2: coordinator writes locally + sends to C, D → success after 2 ACKs
Read(K)  with N=3, R=2: ask replicas, wait for 2 replies → return all concurrent versions
R + W > N (2 + 2 > 3) → read and write sets overlap (when the preference list is healthy)
```

### Handling failures
```
D is down during Write(K):
  SLOPPY QUORUM → write goes to the next healthy node E, with a HINT "this belongs to D"
  HINTED HANDOFF → when D recovers, E hands the data back to D and deletes its copy
  → writes stay available, at the cost of possibly reading stale data meanwhile

Replicas diverge permanently (e.g., missed hints):
  ANTI-ENTROPY → each node keeps a MERKLE TREE per key range; compare root hashes,
                 descend only into differing branches → sync just the differing keys
```

### Versioning and conflicts
```
Vector clocks: list of (node, counter) per object version
  v1 [(Sx,1)] → v2 [(Sx,2)] → concurrent updates by two coordinators:
      v3 [(Sx,2),(Sy,1)]       v4 [(Sx,2),(Sz,1)]   ← neither descends from the other: CONFLICT
  Read returns BOTH → application merges SEMANTICALLY (cart = union of items) → writes v5
  Side effect: deleted cart items can reappear (union "resurrects" them)
  Simpler policy used by many descendants: last-writer-wins by timestamp (risks lost updates)
```

### Tunable trade-offs
| (N, R, W) | Behavior |
|---|---|
| (3, 2, 2) | Typical balanced setting |
| (3, 1, 3) | Fast reads, slow/less available writes |
| (3, 3, 1) | Always-writable, slower reads |
| R + W ≤ N | Lower latency, may read stale data |

### Descendants
**Cassandra** (Dynamo-style distribution + Bigtable data model), **Riak**, **Voldemort**, ScyllaDB. **Note:** Amazon **DynamoDB** is a different system — its 2022 paper describes leader-based replication with Multi-Paxos per partition, not Dynamo's leaderless design.

### Lessons for design interviews
- **Availability-first design**: accept writes always, resolve conflicts later; make conflicts a product decision (merge semantics).
- Consistent hashing with virtual nodes for elastic partitioning.
- Quorums (N, R, W) let you tune latency vs consistency per use case.
- Background repair (hinted handoff, Merkle trees, read repair) is part of the design, not an afterthought.
- Measure SLAs at **p99.9**, not averages.

### Interview questions
- **Does R + W > N give strong consistency?** It gives overlapping quorums, but sloppy quorums, hinted handoff, concurrent writes and clock-based conflict resolution mean it is **not linearizable** in general.
- **Why vector clocks instead of timestamps?** They detect concurrent (conflicting) updates instead of silently dropping one; the cost is pushing merges to the application.
- **When would you choose a Dynamo-style store?** Write-heavy, availability-critical, partition-tolerant workloads where conflicts are rare or mergeable (carts, sessions, telemetry, user activity).

---

## 4. Raft (2014)

*"In Search of an Understandable Consensus Algorithm", Ongaro & Ousterhout — USENIX ATC 2014 (extended version and Ongaro's PhD thesis cover more).*

### Problem
Paxos is notoriously hard to understand and to implement correctly as a full replicated log. Raft provides equivalent fault tolerance with a design optimized for **understandability**: decompose into leader election, log replication and safety.

### Roles and terms
```
                times out, starts election
   ┌──────────┐ ───────────────────────────► ┌───────────┐  receives votes from majority ┌────────┐
   │ FOLLOWER │                              │ CANDIDATE │ ─────────────────────────────►│ LEADER │
   └──────────┘ ◄─────────────────────────── └───────────┘                               └────────┘
        ▲        discovers current leader or new term                                       │
        └──────────────────────────── discovers higher term ────────────────────────────────┘

TERMS: logical clock, increments with each election. Each term has at most one leader.
Randomized election timeouts (e.g., 150–300 ms) make split votes rare.
```

### Log replication
```
Client ──► LEADER appends entry to its log (index, term, command)
             │ AppendEntries RPC (also the heartbeat), includes previous index + term
             ▼
  Follower 1  ✓ stored      Follower 2  ✓ stored      Follower 3  ✗ slow
             │
  Majority (leader + 2 of 4 followers in a 5-node cluster) stored it → entry COMMITTED
             → leader applies to its state machine → replies to client
             → followers learn the commit index in the next AppendEntries and apply it

Log matching: if two logs have an entry with the same index and term, the logs are
identical up to that index. Followers with conflicting entries get them overwritten
by the leader (consistency check on previous index + term).
```

### Safety rules
| Rule | Why |
|---|---|
| **Election restriction:** vote only for a candidate whose log is at least as up to date (last term, then last index) | Guarantees the new leader has all committed entries (leader completeness) |
| Leaders commit entries from **previous terms only indirectly**, by committing an entry of their own term | Prevents a subtle case where an older-term entry could be overwritten after appearing committed |
| Majority quorums | Any two majorities overlap → committed data survives |

### Practical extensions
| Extension | Purpose |
|---|---|
| **Snapshots / log compaction** | Bound log size; send snapshots to lagging followers |
| Membership changes (joint consensus, or one server at a time) | Change cluster size safely |
| **Linearizable reads** via ReadIndex or leader leases | Prevent a deposed leader serving stale reads |
| Pre-vote | Prevent a partitioned node from disrupting the cluster with higher terms |
| Learners / non-voting members | Catch up new nodes without affecting quorum |
| Multi-Raft | Many Raft groups, one per data range (CockroachDB, TiKV, YugabyteDB) |

### Trade-offs
- Every write needs a majority round trip → latency bounded by the median of the closest majority; cross-region quorums are slow.
- Single leader per group is a throughput bottleneck → shard into many groups.
- Unavailable without a majority (CP).

### Descendants
**etcd** (Kubernetes), **Consul**, HashiCorp Vault storage, **CockroachDB**, **TiKV/TiDB**, YugabyteDB, **Kafka KRaft** (metadata quorum replacing ZooKeeper), RabbitMQ quorum queues, MongoDB's replication protocol (Raft-inspired).

### Lessons for design interviews
- Consensus = replicated log + majority quorums + elected leader with terms (fencing built in).
- 3 nodes tolerate 1 failure, 5 tolerate 2; place members across failure domains; write latency depends on quorum placement.
- Scale consensus by **sharding into many groups**, not by growing one group.
- Reads need care to be linearizable.

### Interview questions
- **How does Raft prevent two leaders?** A node needs votes from a majority to win a term and each node votes once per term; any old leader learns of the higher term and steps down. Clients and followers reject messages from stale terms.
- **When is an entry committed?** When the leader has replicated an entry from its current term to a majority; earlier entries are then committed too.
- **Why are election timeouts randomized?** To avoid repeated split votes where several candidates start elections simultaneously.
- **How would you serve fast reads from a Raft cluster?** Leader leases or ReadIndex for linearizable reads; follower reads for bounded-stale reads.

---

## 5. Kafka (2011)

*"Kafka: a Distributed Messaging System for Log Processing", Kreps, Narkhede & Rao — NetDB 2011. Later evolution documented in Kafka design docs and KIPs.*

### Problem
LinkedIn produced huge volumes of logs and activity events (page views, clicks, metrics) needed by both **offline** (Hadoop) and **online** consumers. Traditional message queues offered rich per-message semantics but couldn't handle this throughput or keep data for replay; log aggregators were batch-only.

### Architecture (original paper)
```
Producers ──► BROKERS ──► Consumers (PULL)
             topic "page_views" = partitions spread across brokers

 Partition 0 (on broker 1):  [segment 000…] [segment 1834…] [active segment → append]
                              offset 0 1 2 3 4 5 6 7 8 9 …            ▲ new messages
 Consumer group "hadoop-loader":  reads p0 at offset 812, p1 at 901 …
 Consumer group "realtime-alerts": reads p0 at offset 9 990 …        (independent offsets)
```

### Design choices that made it fast and simple
| Choice | Why |
|---|---|
| **Partitioned append-only log** stored as segment files | Sequential disk I/O; partitions = unit of parallelism |
| **Messages addressed by offset** (no per-message IDs or indexes beyond a sparse offset index) | Minimal overhead |
| **Consumers pull** and **track their own offsets** | Consumers go at their own pace; easy replay by rewinding; broker stays stateless about consumption |
| **Rely on the OS page cache** instead of an in-process cache | Avoids double buffering and GC overhead; warm after restarts |
| **Zero-copy `sendfile`** from page cache to socket | Saves copies and syscalls |
| **Batching and compression** of message sets | Throughput |
| Time-based retention (e.g., 7 days), not deletion on consumption | Multiple consumers, replay, simple broker |
| Consumer groups with partition assignment | Load balancing; ordering per partition |
| ZooKeeper (originally) for membership, partition ownership and consumer offsets | Coordination |

### What came after the paper
| Feature | Added later |
|---|---|
| **Replication** (leader per partition, followers, **in-sync replicas (ISR)**, `acks=all`, `min.insync.replicas`) | Kafka 0.8 |
| Offsets stored in an internal Kafka topic (`__consumer_offsets`) | Instead of ZooKeeper |
| Log compaction (keep latest value per key) | Changelog/table semantics |
| **Idempotent producer and transactions** (exactly-once within Kafka) | Kafka 0.11 |
| Kafka Streams, Connect, schema registries | Ecosystem |
| **KRaft** (Raft-based metadata quorum replacing ZooKeeper; ZooKeeper removed in Kafka 4.0) | Recent |
| **Tiered storage** (old segments in object storage) | Recent |

### Trade-offs
- Ordering only within a partition; parallelism capped by partition count; repartitioning changes key → partition mapping.
- Consumers handle at-least-once by default → idempotent processing needed.
- Not a task queue: no per-message acknowledgements or delays natively (newer "share groups" work addresses queue-like use cases).

### Descendants
The Kafka ecosystem (Confluent, MSK, Event Hubs Kafka API), **Redpanda**, Apache Pulsar (log + separate storage), AWS Kinesis (similar model). The "log as the source of truth" idea underpins CDC (Debezium), event sourcing and stream processing.

### Lessons for design interviews
- **The log is a universal integration primitive**: many independent readers, replay, ordering per key.
- Pull-based consumers with self-managed offsets scale better than broker-tracked acknowledgements.
- Use the OS (page cache, sequential I/O, zero-copy) rather than fighting it.
- Durability through replication across brokers, not per-message fsync.

### Interview questions
- **Why is Kafka so fast?** Sequential appends, batching, compression, page cache instead of heap caching, zero-copy transfer, and simple offset-based reads.
- **Queue vs log?** A queue deletes a message once one consumer acks it; a log retains messages for a time, and each consumer group keeps its own position, enabling fan-out and replay.
- **How do you get ordering for a customer's events?** Use the customer ID as the message key so all their events land in one partition.
- **How does Kafka avoid losing acknowledged writes?** Replication factor 3, `acks=all`, `min.insync.replicas=2`, and no unclean leader election.

---

## 6. The Tail at Scale (2013)

*"The Tail at Scale", Dean & Barroso — Communications of the ACM, 2013.*

### Problem
In large online services, a request fans out to many servers. Even if each server is usually fast, **rare slow responses** on any of them make the overall request slow. Eliminating all variability is impossible, so systems must become **"tail-tolerant"**, the way they became fault-tolerant.

### The math
```
Each server: 1% of responses take ≥ 1 s (p99 = 1 s)
Request fans out to N servers and waits for all:
   N = 1    →   1% of requests slow
   N = 100  →   1 − 0.99^100 ≈ 63% of requests slow
→ at high fan-out, a component's p99 becomes the user's MEDIAN
```

### Why variability happens
| Source | Example |
|---|---|
| Shared resources | CPU, caches, memory bandwidth, network with co-located jobs |
| Background daemons | Periodic jobs, log compaction, GC |
| Global resource sharing | Network switches, shared file systems |
| Maintenance | Garbage collection, compaction, data reconstruction |
| Queueing | Multiple layers of queues amplify variability |
| Hardware | Power/thermal throttling, SSD garbage collection |

### Techniques
**Within a single request (short-term adaptation):**
```
HEDGED REQUESTS
  send to replica A ── if no reply by ~p95 latency ──► also send to replica B ── use first reply,
  cancel the other.  The paper's example: 99.9th percentile dropped from ~1,800 ms to ~74 ms
  while sending only ~2% extra requests.

TIED REQUESTS
  enqueue the request on A and B at once, each tagged with the other's identity
  → when one server STARTS executing it, it tells the other to cancel
  → avoids duplicate work while escaping queueing delays
```

**Across requests (longer-term adaptation):**
| Technique | Idea |
|---|---|
| **Micro-partitioning** | Many more partitions than machines (e.g., 20 per machine) → fine-grained load balancing and fast recovery |
| **Selective replication** | Extra replicas for hot items/partitions |
| **Latency-induced probation** | Temporarily exclude slow servers; keep sending shadow requests to see when they recover |
| Good-enough results | Return results from 98% of shards rather than waiting for the slowest (search) |
| Canary requests | Send a risky request to one or two servers first to avoid crashing all of them with a "query of death" |
| Service classes & priorities | Interactive requests ahead of batch in queues |
| Reduce head-of-line blocking | Break long-running requests into smaller pieces |
| Coordinate background activity | Throttle or synchronize maintenance so it doesn't randomly hit every request |

### Descendants
Hedging and retry policies in gRPC and Envoy, Finagle "backup requests", load balancers using least-request or power-of-two choices, speculative execution in data systems, outlier detection in service meshes.

### Lessons for design interviews
- **Measure and design for p99/p99.9**, especially at high fan-out.
- Hedge only **idempotent** reads and cap the extra load (hedge after the p95 delay, retry budgets).
- Reduce fan-out where possible; return partial results with flags; isolate background work.
- Variability is a system property: queueing, GC, noisy neighbors and maintenance all need design attention.

### Interview questions
- **Why does fan-out hurt latency?** The request waits for the slowest call; small per-server tail probabilities compound: 1 − (1 − p)^N.
- **Hedged vs tied requests?** Hedged: send a second copy after a delay, use whichever answers first. Tied: send two copies immediately and the first to start cancels the other, avoiding duplicate execution.
- **When would hedging make things worse?** For non-idempotent operations, or during overload when extra requests add load; use budgets and stop hedging when the system is saturated.

---

## 7. Dynamo vs Raft-Based Systems

| | Dynamo-style (leaderless) | Raft/Paxos-based (leader per group) |
|---|---|---|
| CAP leaning | **AP**: always writable | **CP**: unavailable without a majority |
| Writes | Any replica coordinates; sloppy quorums | Through the leader; majority commit |
| Consistency | Eventual (tunable quorums); conflicts possible | Linearizable per group |
| Conflict handling | Vector clocks + app merge, or last-writer-wins | None needed: a single order of operations |
| Repair | Hinted handoff, read repair, Merkle-tree anti-entropy | Leader brings followers up to date; snapshots |
| Latency | Low; tunable R/W; no leader hop | Leader round trip + quorum; cross-region costly |
| Examples | Cassandra, Riak, ScyllaDB | etcd, CockroachDB, TiKV, YugabyteDB, Spanner (Paxos), DynamoDB (Multi-Paxos) |
| Choose for | High-volume, availability-critical, mergeable data | Correctness-critical data, transactions, metadata, coordination |

---

## 8. Cross-Paper Patterns

| Pattern | Where | Reuse it when |
|---|---|---|
| **Re-execution of deterministic, idempotent work** | MapReduce, Kafka consumers, Percolator cleanup | Any batch or async processing |
| **Speculative / hedged execution** | MapReduce backup tasks, Tail at Scale hedging | Long tails dominate completion time |
| **Partition by key** | MapReduce shuffle, Kafka partitions, Dynamo ring | Parallelism with per-key grouping/ordering |
| **Consistent hashing + virtual nodes** | Dynamo | Elastic, decentralized partitioning |
| **Quorums** | Dynamo (sloppy), Raft (strict majority) | Replication with tunable or guaranteed consistency |
| **Leader + term/epoch** | Raft, Kafka partition leaders | Ordering and fencing stale leaders |
| **Append-only log as truth** | Kafka, Raft log, Percolator write records | Replication, replay, integration, audit |
| **Lazy / background repair** | Dynamo anti-entropy, Percolator lock cleanup | Keep the fast path simple; heal later |
| **Use the OS and hardware well** | Kafka page cache & zero-copy, MapReduce locality | High-throughput data systems |
| **Batch vs incremental** | MapReduce vs Percolator | Freshness vs cost decisions |
| **Design for the tail** | Dynamo p99.9 SLAs, Tail at Scale | Every user-facing system with fan-out |

---

## 9. Interview Q&A

**Q1. Design a distributed key-value store. Dynamo-style or Raft-style?**
Ask about consistency and availability needs first. Carts, sessions or telemetry → Dynamo-style (consistent hashing, N=3 with R/W quorums, hinted handoff, anti-entropy, merge or LWW). Account balances or metadata → range-partitioned Multi-Raft with leases for reads. See walkthrough 4.

**Q2. Design a word count over 10 TB of logs, then make it near-real-time.**
Batch: MapReduce/Spark with combiners and data locality. Near-real-time: stream logs into Kafka, aggregate with Flink/Kafka Streams in windows by event time, store counts in a serving store; replay from Kafka for corrections.

**Q3. Why does Kafka use pull instead of push?**
Consumers control their rate (no overload), can batch efficiently, can rewind to replay, and brokers stay simple without per-consumer delivery state.

**Q4. How does Raft guarantee a committed entry is never lost?**
It's stored on a majority; any future leader must win votes from a majority, which overlaps with that majority, and the election restriction only elects candidates whose logs are at least as up to date.

**Q5. A search request fans out to 200 shards and p99 is terrible. What do you do?**
Hedge or tie requests to replicas, per-shard timeouts with partial results, micro-partitioning and selective replication of hot shards, probation for slow servers, reduce GC and background interference, and measure per-shard tail latency.

**Q6. Percolator vs Spanner for multi-row transactions?**
Both use 2PC with locks. Percolator layers client-driven transactions on Bigtable with a central timestamp oracle and snapshot isolation; Spanner builds transactions into the database with Paxos-replicated participants, TrueTime and external consistency.

**Q7. What's the difference between Dynamo and DynamoDB?**
Dynamo (2007) is a leaderless, eventually consistent design with vector clocks. DynamoDB is a managed service whose published design uses leader-based Multi-Paxos replication per partition, offering strongly consistent reads and transactions as options.

---

## 10. Cheat Sheet

```
MAPREDUCE   map → shuffle (hash(key) mod R, sort) → reduce · master + workers · GFS input/output, local intermediate ·
            re-execute failures (incl. completed maps) · backup tasks for stragglers · locality · combiner → Hadoop, Spark, Beam
PERCOLATOR  incremental processing on Bigtable · snapshot isolation · timestamp oracle · data/lock/write columns ·
            primary lock = commit point · lazy lock cleanup · observers/notifications → TiDB/TiKV
DYNAMO      AP, always writable · consistent hashing + vnodes · preference list N · sloppy quorum R/W · hinted handoff ·
            vector clocks + app merge · Merkle-tree anti-entropy · gossip · p99.9 SLAs → Cassandra, Riak (≠ DynamoDB)
RAFT        follower/candidate/leader · terms · randomized election timeouts · AppendEntries (+heartbeat) · majority commit ·
            election restriction · snapshots · ReadIndex/leases · Multi-Raft → etcd, CockroachDB, TiKV, KRaft
KAFKA       partitioned append-only log · offsets · pull consumers, consumer groups · page cache + sendfile + batching ·
            retention not deletion · later: ISR replication, acks=all, idempotence/transactions, compaction, KRaft, tiered storage
TAIL        1 − (1 − p)^N · variability sources (sharing, GC, queues, maintenance) · hedged & tied requests ·
            micro-partitions, selective replication, probation, good-enough results, canary requests, priorities
CAMPS       leaderless AP (Dynamo) vs leader-based CP (Raft/Paxos) — choose per data type
```

---

## 11. Reading List

| Paper | Venue / year | Read first |
|---|---|---|
| MapReduce: Simplified Data Processing on Large Clusters | OSDI 2004 | §2 (model), §3 (implementation, fault tolerance, backup tasks) |
| Large-scale Incremental Processing Using Distributed Transactions and Notifications (Percolator) | OSDI 2010 | §2 (design: transactions, timestamps, notifications) |
| Dynamo: Amazon's Highly Available Key-value Store | SOSP 2007 | §4 (system architecture), Table 1 (techniques summary), §6 (lessons) |
| In Search of an Understandable Consensus Algorithm (Raft) | USENIX ATC 2014 | §5 (the algorithm) with Figure 2 (the one-page summary) |
| Kafka: a Distributed Messaging System for Log Processing | NetDB 2011 | §3 (architecture and design principles) |
| The Tail at Scale | CACM 2013 | Whole article (short) |

**Good follow-ups:** "The Log: What every software engineer should know about real-time data's unifying abstraction" (Jay Kreps, 2013 blog), "Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service" (USENIX ATC 2022), the Raft visualization at raft.github.io, Spark's RDD paper (NSDI 2012), and Jepsen analyses of the databases you use.
