# Google Systems Papers — GFS/Colossus, Chubby, Bigtable, Spanner, Borg, Zanzibar, Dapper & Monarch

> Goal: understand the eight Google systems that shaped modern infrastructure — what problem each solved, how it works, which trade-offs it made, and which open-source and cloud systems descend from it — so you can reuse their ideas (and name them) in Staff/Principal design interviews.
>
> Progression (each builds on the previous): **GFS (storage) → Colossus (storage at larger scale) → Chubby (coordination) → Bigtable (structured storage on GFS + Chubby) → Spanner (global transactions) → Borg (running everything) → Zanzibar (authorization on Spanner) → Dapper (tracing) → Monarch (monitoring) → cross-paper patterns → interview Q&A**
>
> Each paper has: *Problem*, *Architecture*, *How it works*, *Trade-offs*, *Descendants*, *Lessons for design interviews*, *Interview questions*.
>
> Related notes: `04-data-and-storage/storage-data-fundamentals-notes.md` (GFS/HDFS basics), `storage-engines-database-internals-notes.md` (SSTables, LSM), `consistency-distributed-transactions-notes.md` (Paxos, 2PC), `07-security/security-architecture-system-design-notes.md` (ReBAC), `05-microservices-operations/observability-system-design-notes.md`, `11-k8s/k8s.md`, `09-design-walkthroughs/deep-dive-ladders.md`.

---

## Table of Contents

0. [How the Systems Fit Together](#0-how-the-systems-fit-together)
1. [GFS — Google File System (2003)](#1-gfs--google-file-system-2003)
2. [Colossus — GFS's Successor](#2-colossus--gfss-successor)
3. [Chubby — Lock Service (2006)](#3-chubby--lock-service-2006)
4. [Bigtable — Structured Storage (2006)](#4-bigtable--structured-storage-2006)
5. [Spanner — Globally Distributed Database (2012)](#5-spanner--globally-distributed-database-2012)
6. [Borg — Cluster Management (2015)](#6-borg--cluster-management-2015)
7. [Zanzibar — Global Authorization (2019)](#7-zanzibar--global-authorization-2019)
8. [Dapper — Distributed Tracing (2010)](#8-dapper--distributed-tracing-2010)
9. [Monarch — Planet-Scale Monitoring (2020)](#9-monarch--planet-scale-monitoring-2020)
10. [Cross-Paper Patterns](#10-cross-paper-patterns)
11. [Interview Q&A](#11-interview-qa)
12. [Cheat Sheet](#12-cheat-sheet)
13. [Reading List & How to Read a Systems Paper](#13-reading-list--how-to-read-a-systems-paper)

---

## 0. How the Systems Fit Together

```
                          ┌─────────────────────────────────────────────────┐
                          │ BORG — runs every service below on shared       │
                          │ clusters (scheduling, restarts, naming)         │
                          └─────────────────────────────────────────────────┘
   COORDINATION              STORAGE STACK                       USES / OBSERVES
┌───────────────┐      ┌──────────────────────────┐        ┌─────────────────────────┐
│ CHUBBY        │◄─────│ BIGTABLE                 │        │ ZANZIBAR (authorization)│
│ locks, leader │ uses │ sorted map, tablets      │        │   stores ACLs in ────┐  │
│ election,     │      └───────────┬──────────────┘        └──────────────────────│──┘
│ small files   │                  │ stores SSTables/logs in                      │
└───────▲───────┘      ┌───────────▼──────────────┐        ┌───────────────────── ▼ ─┐
        │ uses         │ GFS → COLOSSUS           │◄───────│ SPANNER (global SQL,    │
        └──────────────│ distributed file system  │ stores │ TrueTime, Paxos groups) │
     (Borg, Bigtable)  └──────────────────────────┘ files  └─────────────────────────┘

   DAPPER: traces requests across all of these   MONARCH: monitors all of these
```

| System | Category | One-line idea | Open-source / cloud descendant |
|---|---|---|---|
| **GFS** | File storage | Single metadata master + big replicated chunks, optimized for appends | HDFS |
| **Colossus** | File storage | Distributed metadata (in Bigtable) + erasure coding | Behind GCS, Bigtable, Spanner |
| **Chubby** | Coordination | Paxos-replicated lock service with consistent client caching | ZooKeeper, etcd |
| **Bigtable** | Wide-column store | Sorted (row, column, time) map split into tablets on GFS | HBase, Cassandra (data model), Cloud Bigtable |
| **Spanner** | Distributed SQL | Paxos per shard + 2PC + TrueTime → external consistency globally | Cloud Spanner, CockroachDB, YugabyteDB |
| **Borg** | Cluster manager | Declarative jobs, priorities, quotas, high utilization by mixing workloads | Kubernetes |
| **Zanzibar** | Authorization | Relation tuples + rewrite rules + zookies for consistency | SpiceDB, OpenFGA, Ory Keto, Permify |
| **Dapper** | Tracing | Trace/span IDs propagated by common libraries, sampled | Zipkin, Jaeger, OpenTelemetry |
| **Monarch** | Monitoring | In-memory, regionally partitioned time-series DB with global query | Cloud Monitoring; Borgmon (its predecessor) inspired Prometheus |

---

## 1. GFS — Google File System (2003)

*"The Google File System", Ghemawat, Gobioff, Leung — SOSP 2003.*

### Problem
Store huge files (multi-GB crawls, logs, MapReduce data) across thousands of cheap, failure-prone machines. Workload: large **sequential reads**, large **appends** by many producers, few random overwrites. Component failures are the norm, not the exception.

### Architecture
```
                 metadata (small, fast)
Client ───────────────────────────────────► MASTER (single)
  │   1. "file X, chunk index 3?"            • namespace + file → chunk mapping (in RAM)
  │ ◄──────────────────────────────────────  • chunk → replica locations (asked from chunkservers)
  │   2. chunk handle + replica locations    • leases, placement, re-replication, GC
  │                                          • operation log + checkpoints (replicated)
  │   3. read/write DATA directly
  ▼
CHUNKSERVERS  (64 MB chunks stored as Linux files, each chunk replicated 3×)
┌────────────┐  ┌────────────┐  ┌────────────┐
│ chunk 3 (P)│  │ chunk 3    │  │ chunk 3    │   P = primary replica holding the lease
│ chunk 9    │  │ chunk 12   │  │ chunk 9    │
└────────────┘  └────────────┘  └────────────┘
```

### How it works
| Mechanism | Detail |
|---|---|
| **Master off the data path** | Clients cache chunk locations and talk to chunkservers directly → one master can serve a huge cluster |
| Metadata in memory | < 64 bytes per 64 MB chunk → petabytes of data with GBs of master RAM; fast global decisions |
| **Operation log + checkpoints** | Metadata changes logged and replicated to remote machines before acknowledging; recovery = load checkpoint + replay log; "shadow masters" serve read-only metadata |
| **Leases** | Master grants a primary replica a lease (60 s) per chunk; the primary orders all mutations → consistent order across replicas without the master |
| **Data flow ≠ control flow** | Data is pushed along a chain of chunkservers (pipelined, network-topology-aware); then the primary commits the order |
| **Record append** | Atomic append at least once at an offset chosen by GFS → many producers append to one file without locks; duplicates/padding possible |
| **Relaxed consistency** | Regions can be "defined", "consistent but undefined", or inconsistent; applications use checksums, record IDs and checkpoints to cope |
| Re-replication & rebalancing | Master restores replica counts by priority (chunks closest to loss first) and spreads replicas across racks |
| Lazy garbage collection | Deleted files renamed/hidden, reclaimed later via heartbeat reconciliation → simple and robust |
| Snapshots | Copy-on-write at the chunk level |

### Write path
```
1. Client asks master: who holds the lease for chunk C? → primary P + secondaries S1, S2
2. Client pushes data to the nearest replica → forwarded along a chain P/S1/S2 (buffered, not applied)
3. Client sends write request to P → P assigns serial order, applies, forwards order to S1, S2
4. Secondaries apply in the same order → ACK to P → P replies to client
   (any failure → client retries → possible duplicates/inconsistent region for that write)
```

### Trade-offs
| Choice | Benefit | Cost |
|---|---|---|
| Single master | Simple, global knowledge | Memory and metadata-ops ceiling; failover not instant |
| 64 MB chunks | Few metadata entries, few master interactions | Small files become hot spots; wasted lookups for small reads |
| Relaxed consistency | High append throughput, simple concurrency | Pushes complexity into applications |
| Co-designed with apps | Optimized for Google's workloads | Not a general-purpose POSIX file system |

### Descendants
**HDFS** (NameNode/DataNodes, 128 MB blocks) copied the design almost directly. The single-master limits led to Colossus at Google and to NameNode HA/federation in Hadoop.

### Lessons for design interviews
- **Separate metadata (control plane) from data (data plane)** and keep the coordinator off the hot path.
- Design for failure as the normal case: replication, checksums, automatic re-replication.
- Co-design the storage semantics with the workload (append-heavy → record append).
- Leases let one replica order operations without a central bottleneck.

### Interview questions
- **Why can a single master scale?** Clients only ask it for metadata, cache the answers, and move data directly with chunkservers; metadata fits in RAM.
- **Why did GFS outgrow the single master?** Metadata memory and operation rate grew with file count (especially small files), and failover took too long for interactive services like Gmail.
- **What does "at least once" record append imply for applications?** Readers must tolerate duplicates and padding (record IDs, checksums).

---

## 2. Colossus — GFS's Successor

*No full paper; described in Google Cloud blog posts and talks (e.g., "A peek behind Colossus, Google's file system", 2021).*

### Problem
GFS's single master limited the **number of files** and metadata operations, and its failover was too slow for latency-sensitive, always-on services. Google also needed better storage efficiency than 3× replication at exabyte scale.

### Architecture
```
Client library (Colossus client: encoding, placement-aware reads/writes)
   │
   ├── metadata ──► CURATORS (scale horizontally, stateless control logic)
   │                    │ store file system metadata in
   │                    ▼
   │               BIGTABLE (metadata as rows)  ── itself stored on a smaller Colossus,
   │                                               bootstrapped down to a tiny Chubby-backed root
   ├── data ──────► D FILE SERVERS (disk/flash servers holding encoded file fragments)
   │
   └── background ► CUSTODIANS (durability checks, re-encoding, rebalancing, garbage collection)
```

### Key ideas
| Idea | Why |
|---|---|
| **Distributed metadata in Bigtable** | Metadata scales horizontally → orders of magnitude more files than GFS |
| Curators separate from metadata storage | Control logic scales independently and fails independently |
| **Erasure coding (Reed–Solomon)** | Much lower storage overhead than 3× replication for most data |
| Client-side encoding | Spreads work across clients instead of central servers |
| Hot data on flash, cold on disk | Placement by access patterns; caching tiers |
| Recursive stack | Colossus stores Bigtable's data; Bigtable stores Colossus's metadata; a small root breaks the cycle |

### Descendants and lessons
- Powers Google Cloud Storage, Bigtable, Spanner, BigQuery and more.
- Mirrors the industry move from single-NameNode HDFS to object storage and erasure coding.
- **Lesson:** when a central coordinator becomes the bottleneck, move its state into a horizontally scalable store and make the coordinators stateless.

---

## 3. Chubby — Lock Service (2006)

*"The Chubby lock service for loosely-coupled distributed systems", Burrows — OSDI 2006.*

### Problem
Many Google systems needed **leader election**, configuration and a reliable naming root. Rather than give every team a Paxos library (hard to use correctly), build a **highly available lock service** with a familiar file-system-like API.

### Architecture
```
         ┌────────────── Chubby CELL (typically 5 replicas) ──────────────┐
Clients  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ ┌────────┐  │
(library)│  │ MASTER   │ │ replica  │ │ replica  │ │replica │ │replica │  │
  │      │  │(elected  │ │          │ │          │ │        │ │        │  │
  │ RPC  │  │ by Paxos,│◄┼──── Paxos-replicated database (small files, │  │
  └─────►│  │ has a    │ │     locks, metadata) ─────────────────────────┼──┘
         │  │ lease)   │ │          │ │          │ │        │ │        │
         │  └──────────┘ └──────────┘ └──────────┘ └────────┘ └────────┘
         └────────────────────────────────────────────────────────────────┘
All client requests go to the master; writes commit via Paxos to a majority.
```

### How it works
| Feature | Detail |
|---|---|
| **Coarse-grained locks** | Held for hours or days (e.g., "I am the Bigtable master"), not per request → low load |
| File-system namespace | `/ls/cell/bigtable/master` — locks and small files (config, addresses) in one model |
| **Advisory locks** | Clients must check them; the lock doesn't block access to data |
| **Sessions + KeepAlives** | Client holds a session lease renewed by KeepAlive RPCs; if the master can't be reached, a grace period lets clients survive master failover |
| **Consistent client caching** | Clients cache file data; master **invalidates** caches before changing data → reads mostly served locally |
| Events | Notifications on file changes, lock acquisition, master failover |
| **Sequencers** | A lock holder gets a sequencer (lock name + generation number) and passes it to servers, which reject stale sequencers → this is a **fencing token** |
| Name service | Chubby files used like DNS with consistent caching and no TTL guessing |
| Proxies & partitioning | Scale reads and connection counts |

### Trade-offs
- Optimized for **availability and correctness**, not throughput; only ~5 replicas, one master serves everything.
- Most load is KeepAlives and cache invalidation, not lock operations.
- Teams sometimes abused it as a general data store or for fine-grained locks → Chubby added limits and reviews.

### Descendants
**ZooKeeper** (znodes, ephemeral nodes, watches, ZAB consensus), **etcd** (Raft, leases, watches; Kubernetes' store), Consul. The Kubernetes `Lease` object is the same leader-election idea.

### Lessons for design interviews
- **Centralize consensus in a service** rather than embedding Paxos in every system.
- Leader election = lease + **fencing token**; process pauses make leases alone unsafe.
- Coarse-grained coordination scales; fine-grained per-request locking through a consensus service doesn't.
- Caching with server-driven invalidation gives consistency without per-read round trips.

### Interview questions
- **Why a lock service rather than a Paxos library?** Easier for teams to use correctly, fits existing code structure, supplies naming/config, and needs only one client to be up (with a majority of the cell) rather than a quorum of the app's own servers.
- **How does Chubby prevent a paused old leader from corrupting data?** Sequencers (fencing tokens) checked by downstream servers, plus lock-delay after an expired holder.
- **Why are Chubby locks coarse-grained?** Fine-grained locks would require huge throughput and low latency from a strongly consistent service; coarse locks keep load low and availability high.

---

## 4. Bigtable — Structured Storage (2006)

*"Bigtable: A Distributed Storage System for Structured Data", Chang et al. — OSDI 2006.*

### Problem
Store petabytes of structured data (web index, Google Earth, Analytics) with high throughput and low latency, scaling to thousands of machines, without a full relational model.

### Data model
```
A sparse, distributed, persistent, multi-dimensional SORTED map:
   (row key: string, column: "family:qualifier", timestamp: int64) → value: bytes

Row key (sorted)        contents:html (versions)          anchor:cnnsi.com   anchor:my.look.ca
"com.cnn.www"           t6: "<html>…"  t5: "<html>…"       "CNN"              "CNN.com"
"com.cnn.www/sports"    t9: "<html>…"
  ▲ reversed domain → pages of one site are adjacent (locality)
```
| Concept | Detail |
|---|---|
| Rows | Sorted lexicographically; **single-row operations are atomic** (no multi-row transactions in the original) |
| **Tablets** | Contiguous row ranges (~100–200 MB) → the unit of distribution and load balancing |
| Column families | Declared up front; unit of access control, compression and locality; qualifiers are unlimited and sparse |
| Timestamps | Multiple versions per cell; GC by "keep last N" or "keep newer than X" |

### Architecture
```
Client library ──(cached tablet locations)──► TABLET SERVERS (serve reads/writes for many tablets)
     │                                              │ persist to
     │                                              ▼
     │                                         GFS: commit log + SSTables
     ▼
MASTER (one active, elected via CHUBBY): assigns tablets, balances load, detects
        dead tablet servers, schema changes — NOT on the data path

Locating a tablet (3 levels, all cached by clients):
Chubby file ──► ROOT tablet ──► METADATA tablets ──► user tablet ──► tablet server
```

### How it works (an LSM-tree, before the name was common)
```
WRITE: append to commit log (GFS) → insert into MEMTABLE (sorted, in memory) → ACK
          memtable full → MINOR COMPACTION: flush to an immutable SSTable on GFS
          many SSTables → MERGING COMPACTION → MAJOR COMPACTION (one SSTable, drops deleted data)
READ:  merge view of memtable + SSTables (newest first)
          BLOOM FILTERS skip SSTables that can't contain the row/column
          block cache + scan cache in tablet server memory
```
| Optimization | Purpose |
|---|---|
| **Locality groups** | Group column families into separate SSTables; can be kept in memory |
| Compression per block | Similar adjacent rows compress very well |
| **Shared commit log per tablet server** | Fewer GFS files and seeks; recovery sorts the log by tablet |
| Chubby for liveness | Each tablet server holds a Chubby lock; losing it = stop serving (fencing) |

### Trade-offs
- Row-level atomicity only → applications built secondary indexes and cross-row consistency themselves (leading to Percolator and later Spanner).
- Row-key design determines performance: sequential keys (timestamps) create hot tablets.
- Depends on GFS and Chubby availability.

### Descendants
**HBase** (direct clone on HDFS + ZooKeeper), **Cassandra** (Bigtable data model + Dynamo distribution), Accumulo, ScyllaDB, **Cloud Bigtable**. The SSTable/memtable/compaction design lives on in LevelDB/RocksDB and most LSM stores.

### Lessons for design interviews
- **Row-key design is schema design**: put what you query together adjacent; avoid monotonically increasing keys (salt or hash prefixes).
- Range partitioning into tablets enables scans and dynamic splitting, at the cost of hot ranges.
- Build on lower layers' guarantees (GFS durability, Chubby election) instead of reimplementing them.

### Interview questions
- **How does Bigtable find the tablet for a row?** Three-level lookup (Chubby → root tablet → METADATA tablet → user tablet), with aggressive client caching and prefetching.
- **Why are writes fast?** Sequential commit-log append plus in-memory memtable; random I/O deferred to background compaction.
- **What happens when a tablet server dies?** It loses its Chubby lock; the master reassigns its tablets; new servers recover by replaying the relevant part of the commit log.
- **How would you store time series in Bigtable?** Key like `metric#host#reversed_or_bucketed_time` to spread writes and enable range scans per series.

---

## 5. Spanner — Globally Distributed Database (2012)

*"Spanner: Google's Globally-Distributed Database", Corbett et al. — OSDI 2012. Follow-up: "Spanner: Becoming a SQL System" (SIGMOD 2017).*

### Problem
Applications (starting with Google's ads backend, F1) needed **SQL-like schemas, ACID transactions across rows and shards, and global replication**: everything Bigtable lacked, at global scale.

### Architecture
```
UNIVERSE (deployment)
└── ZONES (unit of physical isolation; many per region)
    └── SPANSERVERS, each serving many SPLITS (tablets of key ranges)
            Each split is replicated across zones/regions by its own PAXOS GROUP:

      Region A               Region B               Region C
  ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
  │ split 7 LEADER │◄───►│ split 7 replica│◄───►│ split 7 replica│   ← Paxos group for split 7
  │ split 9 replica│◄───►│ split 9 LEADER │◄───►│ split 9 replica│   ← Paxos group for split 9
  └────────────────┘     └────────────────┘     └────────────────┘
 Leaders hold lock tables (2PL for read-write txns) and act as 2PC participants.
```

### TrueTime — the key idea
```
TT.now()  returns an INTERVAL  [earliest, latest]   — true time is guaranteed to be inside it
          uncertainty ε (half the width) typically a few milliseconds
          built from GPS receivers + atomic clocks in every data center (time masters)

Read-write transaction commit with COMMIT WAIT:
  1. Acquire locks, (2PC across Paxos groups if multi-split), pick commit timestamp
        s ≥ TT.now().latest
  2. COMMIT WAIT: wait until TT.now().earliest > s   (≈ 2ε, a few ms)
  3. Release locks, make the commit visible
  ⇒ any transaction that starts after this one commits gets a LARGER timestamp
  ⇒ EXTERNAL CONSISTENCY (linearizability for transactions) across the planet
```

### Transaction types
| Type | How | Cost |
|---|---|---|
| **Read-write** | Two-phase locking at Paxos leaders; **2PC** across groups with one coordinator leader; Paxos makes each participant highly available | Cross-region Paxos + commit wait |
| **Read-only** | Lock-free **snapshot reads** at a timestamp; served by any replica that is up to date enough ("safe time") | Often local, no locks |
| Snapshot reads in the past | Read at a chosen timestamp (bounded staleness) | Cheapest, local |
| Schema changes | Atomic at a future timestamp, no blocking | — |

### Data model features
- **Interleaved tables** (e.g., `Albums` rows stored with their parent `Users` row) → locality: a user's data in one split → fewer distributed transactions.
- Semi-relational at first; later full SQL (Spanner SQL, F1 Query); Cloud Spanner offers GoogleSQL and PostgreSQL dialects.

### Trade-offs
| Benefit | Cost |
|---|---|
| Externally consistent global transactions | Write latency includes cross-region Paxos and commit wait |
| No application-level sharding | Hotspots from sequential keys (avoid monotonically increasing primary keys) |
| Simple programming model | Needs special clock hardware (TrueTime) — or a weaker substitute elsewhere |

### Descendants
**Cloud Spanner**. **CockroachDB** and **YugabyteDB** use Raft groups per range and **hybrid logical clocks** without atomic clocks: they handle clock uncertainty with read restarts and bounded clock skew assumptions instead of commit wait. Amazon Aurora DSQL and others pursue similar goals with different mechanisms.

### Lessons for design interviews
- **Shard + replicate each shard with consensus + 2PC across shards** is the standard distributed SQL architecture.
- **Bounded clock uncertainty** can buy ordering guarantees; waiting out the uncertainty is the price.
- Read-only transactions at snapshots avoid locks; place leaders near writers; use locality (interleaving) to keep transactions single-shard.
- Most real systems don't need external consistency for everything; know what it costs.

### Interview questions
- **What problem does TrueTime solve?** Assigning globally meaningful commit timestamps so that commit order matches real-time order without a central timestamp oracle.
- **What is commit wait and why is it needed?** Waiting until the chosen timestamp is definitely in the past everywhere, so no later transaction can get a smaller timestamp; costs ~2ε per write.
- **How do CockroachDB/YugabyteDB differ?** Hybrid logical clocks with a maximum clock offset; uncertainty handled via read restarts and clock-skew limits, giving serializability with weaker real-time guarantees in some cases.
- **Why is a monotonically increasing primary key bad in Spanner?** All inserts go to the last split → hot spot on one Paxos leader; use UUIDv4, hashed or bit-reversed keys.

---

## 6. Borg — Cluster Management (2015)

*"Large-scale cluster management at Google with Borg", Verma et al. — EuroSys 2015. Related: Omega (2013), "Borg, Omega, and Kubernetes" (ACM Queue, 2016).*

### Problem
Run hundreds of thousands of jobs from thousands of applications across clusters of tens of thousands of machines with **high utilization**, high availability and minimal operator effort.

### Architecture
```
            ┌───────────────────── CELL (~10K machines) ─────────────────────┐
borgcfg /   │  BORGMASTER (logically one; 5 replicas, Paxos, checkpoints)    │
web UI ────►│   • handles RPCs, owns cell state (jobs, tasks, machines)      │
            │   • SCHEDULER (separate process, works on cached state)        │
            │          │ assign task → machine                               │
            │          ▼                                                     │
            │  BORGLET on every machine: starts/stops tasks, manages         │
            │  resources (cgroups/containers), reports state (master polls)  │
            │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐  … 10,000 machines │
            │  │borglet │ │borglet │ │borglet │ │borglet │                    │
            │  └────────┘ └────────┘ └────────┘ └────────┘                    │
            └────────────────────────────────────────────────────────────────┘
Naming: Borg Name Service (BNS) names written to Chubby → service discovery
```

### Key concepts
| Concept | Detail | Kubernetes equivalent |
|---|---|---|
| **Job / task** | A job = N identical tasks (declarative config) | Deployment/ReplicaSet → Pods |
| **Alloc** | Reserved resources on a machine where several tasks can run together | Pod |
| **Priority** | Production (latency-sensitive) vs non-production (batch); higher preempts lower | PriorityClass, preemption |
| **Quota** | Per-user/team admission control by priority band | ResourceQuota |
| Scheduling | **Feasibility checking** (constraints, resources) → **scoring** (packing, spreading, minimizing preemption) | Filter → score in kube-scheduler |
| **Resource reclamation** | Estimate actual usage; give the unused reservation to batch work (overcommit) | Requests vs limits, QoS classes |
| Isolation | Linux cgroups/containers per task | Containers, cgroups |
| Naming & discovery | BNS in Chubby | Services + DNS (etcd-backed) |

### Results and insights from the paper
- **Mixing production and batch workloads** on shared machines needs significantly fewer machines than separate clusters.
- Masters scale via caching, equivalence classes (score groups of identical tasks once) and relaxed randomization (examine a sample of machines).
- Availability: tasks rescheduled automatically; Borgmaster replicas and Borglets keep running tasks even if the master is down (**static stability**).

### Lessons that shaped Kubernetes ("Borg, Omega, and Kubernetes")
| Borg pain point | Kubernetes fix |
|---|---|
| Jobs as the only grouping → hacks to manage subsets | **Labels and selectors** for flexible grouping |
| Tasks shared the host's IP and ports → port allocation complexity | **One IP per Pod** |
| Optimized for Google's internal power users | API-first, declarative, extensible (CRDs, controllers) |
| Monolithic master | Controllers reconciling via a shared API server (influenced by Omega's shared-state design) |
| Good: allocs, introspection, declarative config, priorities | Kept: Pods, rich status/events, YAML, PriorityClass |

### Lessons for design interviews
- Utilization comes from **overcommit + priorities + preemption**, and needs strong isolation.
- Keep the data plane running when the control plane fails (static stability).
- Declarative desired state + reconciliation is the operating model for large fleets.

### Interview questions
- **How does Borg achieve high utilization?** Mixing prod and batch, resource reclamation (overcommitting reservations based on observed usage) and preemption by priority.
- **What happens if the Borgmaster is down?** Running tasks keep running (Borglets continue); only changes and rescheduling stop.
- **Name two Kubernetes design choices that came from Borg lessons.** Labels instead of rigid job grouping; IP per Pod instead of shared host ports.

---

## 7. Zanzibar — Global Authorization (2019)

*"Zanzibar: Google's Consistent, Global Authorization System", Pang et al. — USENIX ATC 2019.*

### Problem
Hundreds of Google services (Drive, YouTube, Calendar, Cloud) need permission checks ("can user U view document D?") that are **correct, consistent, fast and highly available**, with shared semantics such as groups nested inside groups and folders that grant access to their contents.

### Data model — relation tuples
```
object#relation@user           user = a user ID or a USERSET (object#relation)

doc:readme#owner@user:10
doc:readme#viewer@group:eng#member      ← everyone who is a member of group:eng
group:eng#member@user:11
group:eng#member@group:platform#member  ← nested group
doc:readme#parent@folder:A              ← document lives in folder A
```

### Namespace configuration — userset rewrite rules
```
name: "doc"
relation { name: "owner" }
relation { name: "editor"
  userset_rewrite { union {
    child { _this {} }                                   # direct editors
    child { computed_userset { relation: "owner" } }     # owners are editors
  } } }
relation { name: "viewer"
  userset_rewrite { union {
    child { _this {} }
    child { computed_userset { relation: "editor" } }    # editors are viewers
    child { tuple_to_userset {                           # viewers of the parent folder
        tupleset { relation: "parent" }
        computed_userset { object: $TUPLE_USERSET_OBJECT relation: "viewer" } } }
  } } }
```
Check(`doc:readme#viewer@user:11`) → is user 11 a direct viewer? an editor? an owner? a member of a viewer group? a viewer of folder A?

### APIs
| API | Purpose |
|---|---|
| **Check** | "Does user U have relation R on object O?" (the hot path) |
| **Write** | Add/remove tuples (with optimistic concurrency) |
| **Read** | List tuples (for UIs, debugging) |
| **Expand** | Return the effective userset tree (who has access) |
| **Watch** | Stream tuple changes (to build secondary indexes/caches) |

### The "new enemy" problem and zookies
```
Problem A: Alice removes Bob from a folder, THEN adds secret doc to it.
           If the check for Bob uses a stale ACL snapshot → Bob sees the new doc.
Problem B: An ACL is updated, then content changes; checks evaluated out of order.

Solution: ZOOKIE = opaque consistency token (encodes a Spanner timestamp)
  1. Client writes content change → asks Zanzibar for a "content-change check"
     → receives a zookie, stores it with the content version
  2. Later checks pass the zookie → Zanzibar evaluates with an ACL snapshot
     AT LEAST AS FRESH as the zookie  → respects causal order
  3. Otherwise Zanzibar may use slightly stale (cheap, cacheable) snapshots
```

### Architecture and performance tricks
```
Client ─► aclservers (Check/Read/Write/Expand) ─► Spanner (tuples per namespace, replicated globally)
              │  distributed cache, consistent hashing by object/check
              │  request hedging, deduplication of concurrent identical checks
              ├─► Leopard index: flattened group membership for deep nested groups
              └─► Watch servers ─► change streams
```
| Trick | Why |
|---|---|
| Snapshot reads at slightly stale timestamps by default | Cacheable, served from nearby replicas |
| Zookies for freshness only when required | Strong consistency where it matters, speed elsewhere |
| **Leopard** set-intersection index | Deeply nested groups are expensive to traverse recursively |
| Hot-spot handling (lock table to dedupe identical checks, caching of popular objects) | Viral documents/groups |
| Hedged requests | Cut tail latency |

The paper reports trillions of tuples, millions of checks per second, low-millisecond typical latency and very high availability.

### Descendants
**SpiceDB** (AuthZed), **OpenFGA** (Auth0/Okta, CNCF), **Ory Keto**, **Permify**, Warrant. Cedar (AWS Verified Permissions) solves similar problems with a policy language rather than tuples.

### Lessons for design interviews
- **Relationship-based access control (ReBAC)** models sharing, groups and hierarchies naturally; RBAC alone struggles with "folders grant access to contents".
- Centralize authorization **data and semantics**, but keep checks fast with caching, snapshots and indexes.
- Consistency tokens (zookies) let you pay for strong consistency only when ordering matters.
- In healthcare: clinician ↔ care team ↔ patient ↔ encounter relationships fit ReBAC well (plus break-glass with audit).

### Interview questions
- **What is a relation tuple?** `object#relation@user`, where the user can itself be a set like `group:eng#member`.
- **What's the new enemy problem and how do zookies solve it?** Stale ACL evaluation can expose content to users who were just removed; zookies force checks to use an ACL snapshot at least as new as the content change.
- **How would you design authorization for Google Drive–style sharing?** Zanzibar-style tuples with rewrite rules (owner ⊂ editor ⊂ viewer, folder inheritance), check API with caching, Watch to keep search indexes ACL-aware.

---

## 8. Dapper — Distributed Tracing (2010)

*"Dapper, a Large-Scale Distributed Systems Tracing Infrastructure", Sigelman et al. — Google Technical Report 2010.*

### Problem
A single user request (e.g., web search) fans out to thousands of servers across many services. Engineers couldn't tell **which service caused latency**. Requirements: ubiquitous deployment, continuous monitoring, **low overhead**, and **application-level transparency** (developers shouldn't have to instrument code).

### Model
```
TRACE (one request) = tree of SPANS

Span A: frontend  [trace=T1 span=A parent=—]  ├──────────────────────────────────────┤
  Span B: backend1  [T1, B, parent=A]            ├────────────┤
  Span C: backend2  [T1, C, parent=A]            ├──────────────────────────┤
    Span D: storage   [T1, D, parent=C]                ├──────────────┤
                                                    time ─────────────────────────►
Each span: name, start/end timestamps (client send/recv, server recv/send), annotations
```

### How it works
| Mechanism | Detail |
|---|---|
| **Context propagation in shared libraries** | Trace/span IDs carried automatically by the common RPC framework, threading and callback libraries → near-zero app changes |
| Annotations | Optional app-level timestamped notes and key-value data |
| **Sampling** | Only a fraction of requests traced (initially 1 in 1,024); adaptive sampling for low-traffic services |
| **Out-of-band collection** | Spans written to local log files → collected by daemons → stored in Bigtable (row per trace, column per span) |
| Latency to availability | Traces available within seconds to minutes (not inline with requests) |
| Overhead | Very small CPU/latency impact due to sampling and async logging |

### Trade-offs
- Head-based uniform sampling misses rare slow or failed requests → later systems added tail-based sampling and always-on error capture.
- Sampling made trace data incomplete for exact counts → metrics remain separate.
- Asynchronous work (queues, batching) is hard to represent as a single tree.

### Descendants
**Zipkin** (Twitter), **Jaeger** (Uber), OpenTracing + OpenCensus (Google) → **OpenTelemetry** (W3C Trace Context headers). Every APM vendor's tracing follows Dapper's span model.

### Lessons for design interviews
- **Instrument the platform, not each application**: shared libraries, service mesh and OTel auto-instrumentation give coverage.
- Sampling is mandatory at scale; choose head vs tail sampling based on what you need to catch.
- Keep collection out of the request path; telemetry must never take down production.
- Propagate context across async boundaries (message headers) or traces break.

### Interview questions
- **How does a span know its parent?** The caller passes trace ID and span ID in the request (RPC metadata / `traceparent` header); the callee records the caller's span as parent.
- **Why sample, and what do you lose?** Volume and cost; you lose rare events unless you use tail-based sampling or always keep errors and slow requests.
- **How do you trace through Kafka?** Inject context into message headers; consumers create spans linked to the producer span.

---

## 9. Monarch — Planet-Scale Monitoring (2020)

*"Monarch: Google's Planet-Scale In-Memory Time Series Database", Adams et al. — VLDB 2020.*

### Problem
Borgmon (Google's earlier per-team, pull-based monitoring) was hard to operate at scale: each team ran its own instances, configs were complex, and there was no global view. Google needed a **multi-tenant monitoring service** for all of Google, with global queries and alerting that keeps working during outages.

### Architecture
```
                             GLOBAL
            ┌────────────────────────────────────────────┐
            │ Root mixers · Root index servers ·         │◄── global queries (fan out to zones)
            │ Root evaluators (global standing queries)  │
            └───────────────────┬────────────────────────┘
          ┌─────────────────────┼──────────────────────────┐
          ▼                     ▼                          ▼
   ZONE (region) A         ZONE B                      ZONE C      ← each zone works independently
 ┌───────────────────────────────────┐
 │ Ingestion routers → Leaf routers  │◄── clients PUSH time series
 │ LEAVES: in-memory time series,    │
 │   range-assigned by target        │
 │   (+ recovery logs to disk)       │
 │ Zone mixers · Zone index servers  │◄── zone-level queries, query pushdown to leaves
 │ Zone evaluators (alerts/rollups)  │
 └───────────────────────────────────┘
```

### Data model
| Concept | Example |
|---|---|
| **Target** (monitored entity, typed schema) | `ComputeTask { user, job, cluster, task_num }` |
| **Metric** (typed, with its own fields) | `/rpc/server/latency { service, command }` |
| Value types | Ints, doubles, booleans, strings, and **distributions** (histograms, enabling percentiles without raw data) |
| Time series key | Target fields + metric fields; stored near data source location |

### Key design choices
| Choice | Why |
|---|---|
| **In-memory storage** (with logs for recovery, not on the critical path) | Low-latency queries and alerting; monitoring must not depend on the systems it monitors (e.g., not built on Bigtable/Colossus for the hot path) |
| **Regional zones, mostly autonomous** | A zone keeps ingesting and alerting even if global components or other zones fail |
| **Availability over consistency (AP)** | Partial results during failures are better than no monitoring |
| Push-based collection | Centralized, multi-tenant service instead of per-team scrapers |
| Query pushdown + field-hint indexes | Send computation to leaves; prune which leaves to ask |
| **Standing queries** | Periodic queries for alerting and pre-aggregation, evaluated close to data |
| Collection-time aggregation (deltas, distributions) | Reduce cardinality and volume before storage |

### Descendants
**Google Cloud Monitoring** (Managed Service for Prometheus stores data in Monarch). Borgmon, Monarch's predecessor, inspired **Prometheus**; Thanos/Cortex/Mimir address Prometheus's global-view and scale limits, much like Monarch did for Borgmon.

### Lessons for design interviews
- **Monitoring must be more available than what it monitors** and must not share fate with it (independent stack, in-memory, regional autonomy).
- Choose AP for observability: partial data beats none during incidents.
- Store **distributions** (histograms) to compute percentiles at scale; aggregate early to control cardinality.
- Push computation to data (query pushdown), and evaluate alerts close to where data lands.

### Interview questions
- **Why is Monarch in-memory and not built on Bigtable?** To avoid circular dependencies (monitoring the storage it relies on) and to keep alerting latency low; logs exist for recovery only.
- **Why prefer availability over consistency for monitoring?** During incidents, operators need some signal immediately; slightly incomplete data is acceptable.
- **How would you design a metrics system for 1B time series?** Regional ingestion, sharding by target, in-memory recent data with downsampled long-term storage, histograms for latency, cardinality controls, query fan-out with pushdown, regional alert evaluation (see walkthrough 5).

---

## 10. Cross-Paper Patterns

| Pattern | Where it appears | Reuse it when |
|---|---|---|
| **Separate control plane from data plane** | GFS master, Bigtable master, Colossus curators, Borgmaster | Any system with a coordinator: keep it off the hot path |
| **Single leader, then scale it out** | GFS → Colossus; Borgmon → Monarch | Start simple; plan the escape when metadata or ops grow |
| **Leases + fencing tokens** | GFS chunk leases, Chubby sequencers, Bigtable tablet-server locks | Leader election, exclusive ownership |
| **Log + checkpoint for state** | GFS operation log, Bigtable commit log, Borgmaster checkpoints | Any durable state machine |
| **Consensus per shard** | Spanner Paxos groups (also CockroachDB/Yugabyte Raft) | Scalable strongly consistent storage |
| **LSM: memtable + immutable SSTables + compaction** | Bigtable | Write-heavy storage |
| **Range partitioning + dynamic splitting** | Bigtable tablets, Spanner splits | Ordered keys, scans, elastic scaling |
| **Client-side caching of metadata** | GFS, Bigtable tablet locations, Chubby caches | Reduce coordinator load |
| **Consistency tokens / snapshots** | Spanner timestamps, Zanzibar zookies | Pay for freshness only when needed |
| **Declarative desired state + reconciliation** | Borg, Kubernetes | Fleet and config management |
| **Priorities, quotas, overcommit** | Borg | Shared platforms with mixed workloads |
| **Sampling** | Dapper | High-volume telemetry |
| **Don't share fate with what you monitor; prefer AP** | Monarch | Observability, alerting, control planes |
| **Instrument shared libraries** | Dapper, Borg tooling | Platform-wide capabilities with no app changes |
| **Co-design with the workload** | GFS record append, Bigtable row keys | When generic semantics are too expensive |

**Recurring theme:** each system made a bold simplification (single master, relaxed consistency, coarse locks, sampling, AP monitoring), shipped, then evolved when scale demanded it. In interviews, show that you know both the simplification and its expiry date.

---

## 11. Interview Q&A

**Q1. Design a distributed file system (GFS/HDFS-style).**
Single metadata service with in-memory namespace and an operation log replicated for durability; large chunks replicated 3× (or erasure-coded) across racks; clients get metadata once and stream data directly; leases to a primary per chunk for mutation order; heartbeats for liveness and re-replication; checksums; evolve the metadata service to a sharded store when file counts grow (Colossus).

**Q2. How would you implement leader election safely?**
Lease in a consensus-backed store (Chubby/ZooKeeper/etcd/Kubernetes Lease) plus a monotonically increasing fencing token checked by every resource the leader writes to. Leases alone fail under process pauses.

**Q3. Bigtable vs Spanner — when would you choose each?**
Bigtable/Cloud Bigtable/HBase for massive key-range workloads with single-row atomicity (time series, IoT, analytics serving). Spanner for relational data needing multi-row ACID transactions and global consistency, accepting higher write latency and cost.

**Q4. Explain how Spanner achieves external consistency.**
Each shard replicated via Paxos; 2PC across shards; commit timestamps chosen from TrueTime intervals; commit wait until the timestamp is certainly past, so commit order matches real time everywhere.

**Q5. What did Kubernetes learn from Borg?**
Declarative jobs, Pods (allocs), priorities and preemption, and requests vs actual usage came from Borg. Labels instead of rigid jobs, IP per Pod, an extensible API and controllers fixed Borg's pain points.

**Q6. Design a permission system for a document-sharing product.**
Zanzibar-style ReBAC: tuples for owners/editors/viewers/groups/parent folders, rewrite rules for inheritance, a fast Check API with caching and snapshot reads, consistency tokens for content changes, Watch to update search indexes, audit logs.

**Q7. How does distributed tracing work and how do you control its cost?**
Trace and span IDs propagated through shared libraries/headers; spans recorded asynchronously and assembled by trace ID; sampling (head-based, plus tail-based to keep errors and slow traces) and retention tiers to control cost.

**Q8. Why should a monitoring system prefer availability over consistency?**
During incidents operators need signal immediately; partial data is useful, no data is not. And monitoring must not depend on the systems it monitors.

**Q9. Which single idea from these papers do you use most in practice?**
(Personal answer.) For example: separating the control plane from the data plane, or fencing tokens. Tie it to a system you built: "our session service…", "our OTel pipeline…".

---

## 12. Cheat Sheet

```
GFS        single master (metadata in RAM, op log + checkpoints, off data path) · 64 MB chunks ×3 · leases to primary ·
           data pipelined along chain · record append at-least-once · relaxed consistency · lazy GC → HDFS
COLOSSUS   curators (stateless) + metadata in Bigtable · D file servers · custodians · Reed–Solomon · recursive stack
CHUBBY     5-replica Paxos cell · coarse-grained advisory locks + small files · sessions/KeepAlives/grace period ·
           consistent client caching via invalidation · sequencers = fencing tokens → ZooKeeper, etcd
BIGTABLE   sorted (row, column, timestamp) → bytes · row atomicity · tablets (range splits) · master via Chubby ·
           3-level location lookup · memtable + commit log + SSTables + compactions + Bloom filters → HBase, Cassandra
SPANNER    splits replicated by Paxos groups · 2PL + 2PC across groups · TrueTime [earliest, latest] · commit wait ·
           external consistency · lock-free snapshot reads · interleaved tables → Cloud Spanner, CockroachDB (HLC)
BORG       cells ~10K machines · Borgmaster (Paxos, checkpoints) + scheduler + Borglets · jobs/tasks/allocs ·
           priorities, quotas, preemption, reclamation (overcommit) · BNS in Chubby → Kubernetes (labels, IP/Pod)
ZANZIBAR   tuples object#relation@user(set) · rewrite rules (union, computed_userset, tuple_to_userset) ·
           Check/Read/Write/Expand/Watch · zookies vs new-enemy problem · Spanner · Leopard · caching/hedging → SpiceDB, OpenFGA
DAPPER     trace tree of spans (trace id, span id, parent) · propagation in shared libraries · sampling (1/1024) ·
           async collection to Bigtable → Zipkin, Jaeger, OpenTelemetry
MONARCH    in-memory TSDB · autonomous regional zones + global query/alerting · push ingestion · targets + metrics ·
           distributions · query pushdown · standing queries · AP over consistency · Borgmon successor (Prometheus cousin)
PATTERNS   control/data plane split · leases + fencing · log + checkpoint · consensus per shard · LSM ·
           range splits · consistency tokens · reconcile desired state · sampling · monitoring must not share fate
```

---

## 13. Reading List & How to Read a Systems Paper

| Paper | Venue / year | Read first |
|---|---|---|
| The Google File System | SOSP 2003 | §2 (design overview), §3 (interactions) |
| A peek behind Colossus (blog) | Google Cloud blog, 2021 | Whole post (short) |
| The Chubby lock service | OSDI 2006 | §2 (design), §2.4 (sequencers), §2.8 (sessions) |
| Bigtable | OSDI 2006 | §2 (data model), §5 (implementation), §6 (refinements) |
| Spanner | OSDI 2012 | §3 (TrueTime), §4 (concurrency control) |
| Spanner: Becoming a SQL System | SIGMOD 2017 | Distributed query execution |
| Large-scale cluster management at Google with Borg | EuroSys 2015 | §2–§3 (user view, architecture), §8 (lessons) |
| Borg, Omega, and Kubernetes | ACM Queue 2016 | Whole article (short, very interview-relevant) |
| Zanzibar | USENIX ATC 2019 | §2 (model, consistency, zookies), §3 (architecture) |
| Dapper | Google Tech Report 2010 | §2 (model), §4 (sampling), §6 (experiences) |
| Monarch | VLDB 2020 | §2–§4 (architecture, data model, ingestion) |

**Good companions (not Google):** Dynamo (Amazon, SOSP 2007), Raft (USENIX ATC 2014), Kafka (NetDB 2011), "The Tail at Scale" (CACM 2013, Google), MapReduce (OSDI 2004), Percolator (OSDI 2010).

**How to read a systems paper (≈ 90 minutes each):**
1. **Abstract + introduction:** what problem, what constraints, what's new?
2. **Architecture diagram:** draw it yourself from memory afterwards.
3. **Read path and write path:** trace one request end to end.
4. **Failure handling:** what happens when each component dies?
5. **Evaluation:** which numbers matter, and what workload were they measured on?
6. **Limitations / lessons sections:** often the most interview-relevant part.
7. **Write a one-page summary** in this format: problem → key idea → architecture → trade-offs → descendants → one idea to reuse.
