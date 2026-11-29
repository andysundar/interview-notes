# Consistency Models & Distributed Transactions: System Design Notes

> Goal: speak precisely about consistency (linearizability vs serializability vs eventual), understand transaction isolation anomalies, apply CAP and PACELC correctly, explain how consensus (Raft/Paxos) works and where it's used, reason about time and ordering, and choose between 2PC, sagas, TCC and other patterns for cross-service transactions.
>
> Progression: **Why It's Hard → Two Different "Consistencies" → Consistency Models (data) → Session Guarantees → Isolation Levels & Anomalies (transactions) → CAP → PACELC → Time, Clocks & Ordering → Consensus (Paxos, Raft) → Leases, Leader Election & Fencing → Distributed Transactions (2PC, 3PC, Percolator, Spanner) → Sagas → TCC → Outbox/Inbox & Idempotency → Workflow Engines → CRDTs → Consistency in Real Products → Choosing → Interview Q&A**
>
> Related notes: `database-scaling-system-design-notes.md` (replication, quorums, lag anomalies), `message-queues-event-streaming-notes.md` (outbox, sagas, exactly-once), `resilience-patterns-system-design-notes.md` (idempotency, retries), `caching-strategies-system-design-notes.md` (cache consistency).

---

## 1. Why This Is Hard

In a distributed system:
- **Messages can be delayed, lost, duplicated or reordered.**
- **Nodes can crash, pause (GC, VM migration) and recover** — a paused node may still believe it's the leader.
- **Clocks drift**; there is no global "now".
- **Partial failure**: some operations succeed, some fail, and you often **can't tell which** (did the remote write happen before the timeout?).
- **Network partitions** split nodes into groups that can't communicate.

Every consistency guarantee is a promise about what clients may observe **despite** these realities, and every guarantee costs latency and/or availability.

---

## 2. Two Different Meanings of "Consistency"

| Term | Context | Meaning |
|---|---|---|
| **C in ACID** | Database transactions | Application invariants hold (constraints, balances ≥ 0) — largely the application's responsibility, aided by atomicity/isolation |
| **C in CAP** | Replicated systems | **Linearizability** — every read sees the most recent write, as if there were one copy |
| "Consistency model" | Replicated/distributed data | Rules about which values reads may return given concurrent writes (linearizable, causal, eventual…) |
| **Isolation (I in ACID)** | Concurrent transactions | How transactions see each other's effects (read committed, snapshot, serializable) |

Also distinguish:
| | **Linearizability** | **Serializability** |
|---|---|---|
| About | Single objects / registers; **recency** (real-time order) | Multi-object **transactions**; equivalent to *some* serial order |
| Guarantees | Once a write completes, all later reads (in real time) see it | Result equals running transactions one at a time (in some order, not necessarily real-time) |
| Combined | **Strict serializability** = serializable + linearizable (Spanner's "external consistency") |

---

## 3. Consistency Models (Data / Replication)

From strongest to weakest:

```
Strict serializability (external consistency)
        │
Linearizability (single object)
        │
Sequential consistency
        │
Causal consistency
        │
PRAM / FIFO consistency
        │
Session guarantees (read-your-writes, monotonic reads/writes, writes-follow-reads)
        │
Eventual consistency
```

| Model | Guarantee | Example systems / features | Cost |
|---|---|---|---|
| **Linearizable** | Behaves like a single copy; reads see the latest completed write in real time | etcd, ZooKeeper (writes; reads with `sync`), Spanner, CockroachDB, single-leader DB reading from leader, DynamoDB strongly consistent reads (per item) | Coordination on every op; unavailable to minority side during partitions; higher latency |
| **Sequential** | All nodes see operations in the same order, consistent with each client's program order (not necessarily real-time) | Some memory models, ZooKeeper (per-client FIFO + total order of writes) | Coordination |
| **Causal** | Causally related operations seen in the same order everywhere; concurrent ones may differ | MongoDB causal sessions, COPS/Eiger (research), CRDT-based systems with causal delivery | Track dependencies (vector clocks); **available under partitions** — strongest model that is |
| PRAM / FIFO | Writes from one client seen in order by everyone | — | Low |
| **Session guarantees** | Per client session: read-your-writes, monotonic reads, monotonic writes, writes-follow-reads | Cosmos DB "Session" consistency (default), sticky routing, LSN tokens | Low |
| **Eventual** | If writes stop, replicas eventually converge; reads may be stale/out of order | DNS, Cassandra with ONE, DynamoDB default reads, S3 historically (now strong), caches | Lowest latency, highest availability |
| Bounded staleness | Reads lag by at most K versions or T seconds | Cosmos DB Bounded Staleness | Middle ground |

### Causality example (why causal matters)
```
Alice: posts "I'm in hospital" (write A)
Alice: posts "Recovered, all good!" (write B, causally after A)
Bob with eventual consistency might see B then A → confusing
Causal consistency guarantees everyone sees A before B
```

### Example: Cosmos DB's five levels (a great concrete spectrum)
| Level | Guarantee |
|---|---|
| Strong | Linearizable |
| Bounded staleness | Lag ≤ K versions or T time |
| **Session** (default) | Read-your-writes, monotonic reads/writes within a session token |
| Consistent prefix | Never see out-of-order writes (no gaps) |
| Eventual | Convergence only |

---

## 4. Session Guarantees in Practice

| Guarantee | Anomaly prevented | Implementation |
|---|---|---|
| **Read-your-writes** | User doesn't see own update | Read from leader after write; carry write position (LSN/GTID/session token) and read from replicas that have caught up |
| **Monotonic reads** | Data "goes back in time" between reads | Sticky replica per session or position tokens |
| Monotonic writes | One client's writes applied out of order | Single leader per key / sequence numbers |
| Writes-follow-reads | Reply written before the post it replies to is visible | Causal tracking |

These are cheap and cover most user-facing expectations — often the right target instead of full linearizability.

---

## 5. Transaction Isolation Levels & Anomalies

### Anomalies
| Anomaly | Description | Example |
|---|---|---|
| **Dirty write** | Overwrite another transaction's uncommitted write | Two transactions interleave writes to two rows → mixed state |
| **Dirty read** | Read uncommitted data that may roll back | Report shows an order that was rolled back |
| **Non-repeatable read (read skew)** | Same row read twice returns different values; or reading two rows at different points in time | Account balances sum is wrong mid-transfer |
| **Phantom read** | A range query returns different rows when repeated (new rows inserted) | `COUNT(*) WHERE doctor_on_call` changes |
| **Lost update** | Two read-modify-write cycles; one overwrites the other | Two users increment a counter from 10 → both write 11 |
| **Write skew** | Two transactions read overlapping data, make decisions, write **different** rows → invariant broken | Two doctors both see "2 on call", both go off call → 0 on call |

### Isolation levels (ANSI + practice)
| Level | Prevents | Allows | Notes |
|---|---|---|---|
| Read uncommitted | Dirty writes | Dirty reads and everything else | Rarely used |
| **Read committed** | Dirty reads/writes | Non-repeatable reads, phantoms, lost updates, write skew | **Default in PostgreSQL, SQL Server, Oracle** |
| Repeatable read | + non-repeatable reads | Phantoms (per ANSI); behavior varies by DB | **MySQL InnoDB default** (MVCC snapshot + gap locks reduce phantoms); in Postgres, "repeatable read" = snapshot isolation |
| **Snapshot isolation (SI)** | Dirty/non-repeatable reads, phantoms (for reads), lost updates (first-committer-wins in many DBs) | **Write skew** | Implemented via MVCC; SQL Server `SNAPSHOT`, Postgres `REPEATABLE READ`, Oracle "serializable" is actually SI |
| **Serializable** | All of the above | — | Postgres SSI, CockroachDB (default), Spanner, SQL Server (lock-based), FoundationDB |

### How databases implement isolation
| Technique | How | Trade-off |
|---|---|---|
| **Two-phase locking (2PL)** | Shared/exclusive locks held until commit; predicate/range locks for phantoms | Correct but blocking; deadlocks; lower concurrency |
| **MVCC** | Multiple row versions; readers see a snapshot; readers don't block writers | Storage bloat/vacuum; SI unless extra checks |
| **Serializable Snapshot Isolation (SSI)** | MVCC + track read/write dependencies; abort transactions that could produce non-serializable outcomes | Optimistic; aborts under contention → **retry logic required** |
| Optimistic concurrency control (OCC) | Validate at commit that read data didn't change | Good for low contention |
| Deterministic ordering (Calvin, FaunaDB-style) | Agree on transaction order first, then execute | Requires known read/write sets |

### Practical fixes for lost updates and write skew (when not using serializable)
| Technique | Example |
|---|---|
| Atomic operations | `UPDATE counters SET value = value + 1 WHERE id = 1` |
| **Explicit locking** | `SELECT ... FOR UPDATE` before modifying |
| **Optimistic concurrency (version columns / ETags)** | `UPDATE ... SET ..., version = version + 1 WHERE id = ? AND version = ?` → 0 rows updated = conflict |
| Compare-and-set | Redis `WATCH`/Lua, DynamoDB conditional writes, Cosmos DB `If-Match` ETags |
| Materializing conflicts | Create a row representing the constraint (e.g., a `slot` row per room/time) so conflicting transactions lock the same row |
| Unique constraints / exclusion constraints | Postgres exclusion constraints for overlapping bookings |
| Use SERIALIZABLE + retry | Postgres SSI, CockroachDB — retry on serialization failure (`40001`) |

**Interview tip:** "Read committed is the default almost everywhere, which allows lost updates and write skew. For invariants like 'at least one doctor on call' or 'no double booking', I'd use serializable isolation with retries, `SELECT FOR UPDATE`, or a constraint that materializes the conflict."

---

## 6. CAP Theorem

**Brewer's conjecture (2000), proven by Gilbert & Lynch (2002):** in the presence of a **network Partition**, a distributed system cannot provide both **Consistency (linearizability)** and **Availability (every request to a non-failing node gets a non-error response)**.

```
          Partition happens
          ┌──────────────┐      ✂      ┌──────────────┐
          │  Node A      │ ─── X ───── │  Node B      │
          │  (client 1)  │             │  (client 2)  │
          └──────────────┘             └──────────────┘
Client 2 writes x=2 to B. Client 1 reads x from A.
  CP choice: A refuses/blocks (unavailable) to avoid returning stale x
  AP choice: A returns stale x=1 (available, not linearizable)
```

### Correct interpretation
- **P is not optional** in distributed systems — partitions happen. The real choice is **C or A during a partition**.
- It's a choice **per operation/data type**, not per system: a system can be CP for account balances and AP for product reviews.
- "Consistency" means **linearizability** specifically; "availability" means **every** non-failed node responds — a much stricter definition than "five nines".
- When there's **no partition**, you can have both C and A — CAP says nothing about the normal case (that's PACELC).

### Classification (rough, depends on configuration)
| CP-leaning (prefer consistency) | AP-leaning (prefer availability) |
|---|---|
| etcd, ZooKeeper, Consul (KV), Spanner, CockroachDB, HBase, MongoDB (majority writes/reads), single-leader RDBMS with sync replication | Cassandra/ScyllaDB (with low consistency levels), DynamoDB (eventual reads), Riak, CouchDB, DNS, Eureka, most caches |

### Common misconceptions
| Misconception | Reality |
|---|---|
| "Pick 2 of 3" | You can't "pick" to forgo partitions; choose C vs A when partitions occur |
| "My system is CA" | Only meaningful for single-node systems (no partitions possible) |
| CAP availability = uptime SLA | CAP availability is a formal, stricter property |
| CAP explains latency trade-offs | It doesn't — PACELC does |

---

## 7. PACELC

**Daniel Abadi (2010/2012):** *if* there is a **P**artition, choose **A** or **C**; **E**lse (normal operation), choose **L**atency or **C**onsistency.

```
PACELC:  P → (A | C)    E → (L | C)
```
The **E** part matters more day to day: even without partitions, stronger consistency requires coordination (synchronous replication, consensus round trips, cross-region commits) → higher latency.

| System | Partition | Else | Notes |
|---|---|---|---|
| **DynamoDB** (default) | PA | EL | Eventually consistent reads favor latency; strongly consistent reads available per request |
| **Cassandra** | PA | EL | Tunable (QUORUM moves toward C) |
| Riak | PA | EL | |
| **MongoDB** | PC (majority) | EC/EL (tunable read/write concerns) | Depends on concerns and read preference |
| **Spanner** | PC | EC | Pays latency (TrueTime commit wait, Paxos) |
| CockroachDB | PC | EC | |
| BigTable/HBase | PC | EC | |
| Cosmos DB | Configurable | Configurable | Five levels span the spectrum |
| PNUTS (Yahoo) | PC | EL | Classic example |

**Interview framing:** "During normal operation, strong consistency costs latency because every write needs a quorum or cross-region round trip. For a user's feed I'd choose latency (PA/EL); for payments and inventory I'd choose consistency (PC/EC)."

---

## 8. Time, Clocks & Ordering

### Physical clocks
| Clock | Behavior | Use |
|---|---|---|
| Time-of-day (wall clock) | Synchronized via NTP; **can jump backwards/forwards**; skew between machines (ms to more) | Timestamps for humans; **not** for ordering events across machines |
| Monotonic clock | Only moves forward on one machine | Measuring durations, timeouts |
| PTP / precise sync | Microsecond-level sync (AWS Time Sync, Azure precision time) | Narrow uncertainty windows |

**Danger:** using wall-clock timestamps for **last-write-wins** across nodes → a node with a fast clock silently overwrites newer writes; a node with a slow clock's writes get discarded.

### Logical clocks
| Clock | What it gives | Limitation |
|---|---|---|
| **Lamport timestamps** | Counter incremented per event and max-merged on message receipt → **total order consistent with causality** (if A → B then L(A) < L(B)) | Can't tell if two events are concurrent |
| **Vector clocks / version vectors** | One counter per node → detects **happened-before vs concurrent** | Size grows with number of nodes/clients |
| **Hybrid Logical Clocks (HLC)** | Physical time + logical counter → close to wall time, causality-preserving | Used by CockroachDB, YugabyteDB, MongoDB |
| **TrueTime** (Spanner) | API returns an interval [earliest, latest] with bounded uncertainty (GPS + atomic clocks, typically a few ms) → **commit wait** until uncertainty passes → external consistency | Requires specialized infrastructure (AWS/Azure offer precise time services that enable similar ideas) |

### Ordering techniques in system design
- **Per-entity sequence numbers** assigned by a single writer (leader/partition owner).
- Log offsets (Kafka partition offsets).
- Version numbers / ETags for optimistic concurrency.
- Snowflake/UUIDv7 IDs: roughly time-ordered, **not** a correctness guarantee for causality.

---

## 9. Consensus

### The problem
Get a group of nodes to **agree on a value** (or a sequence of values — a replicated log), even if some nodes crash and messages are delayed, such that:
- **Agreement:** all correct nodes decide the same value.
- **Validity:** the decided value was proposed by some node.
- **Termination:** correct nodes eventually decide.

### Why it matters
Consensus underlies: **leader election**, **replicated state machines** (each node applies the same log of commands in the same order → identical state), distributed locks, configuration/metadata stores, atomic commit in distributed databases, **linearizable** storage.

### Fundamental results
- **FLP impossibility (1985):** in a fully asynchronous system with even one crash failure, no deterministic algorithm guarantees consensus termination. Practical algorithms rely on **timeouts** (partial synchrony) — always safe, live when the network behaves.
- **Quorums:** with **2f + 1** nodes, tolerate **f** failures (3 nodes → 1 failure, 5 → 2). Majorities always overlap → decisions can't conflict.
- Crash-fault tolerant (Paxos/Raft) vs **Byzantine** fault tolerant (PBFT, Tendermint, HotStuff — tolerate malicious nodes with 3f + 1 nodes; used in blockchains, rarely in enterprise systems).

### Paxos (Lamport)
- Roles: proposers, acceptors, learners.
- Two phases: **Prepare/Promise** (proposer gets a majority to promise not to accept lower-numbered proposals) and **Accept/Accepted** (majority accepts the value).
- **Multi-Paxos:** stable leader skips phase 1 for subsequent log entries.
- Correct but notoriously hard to understand and implement; variants used in Spanner, Chubby, Megastore.

### Raft (Ongaro & Ousterhout, 2014) — designed for understandability
```
Roles: Leader (one per term) | Followers | Candidates

1. Leader election
   - Followers expect heartbeats; after a randomized election timeout (e.g., 150–300 ms), a follower
     becomes a candidate, increments the TERM, votes for itself, requests votes.
   - Wins with a majority → leader for that term. Randomized timeouts avoid split votes.
   - A node only votes for candidates whose log is at least as up to date as its own (election restriction).

2. Log replication
   Client → Leader appends command to its log → AppendEntries RPC to followers
   → entry COMMITTED once stored on a majority → leader applies to state machine, replies to client
   → followers apply committed entries in order.

3. Safety
   - Terms act as logical clocks; stale leaders (lower term) step down when they see a higher term.
   - Committed entries are never lost (any future leader must have them, thanks to majority overlap + election restriction).
   - Log matching: if two logs share an entry at an index/term, all previous entries match.

4. Extras: snapshots/log compaction, membership changes (joint consensus / single-server changes),
   leader leases or ReadIndex for linearizable reads without writing to the log.
```

### Where consensus is used
| System | Algorithm | Purpose |
|---|---|---|
| **etcd** | Raft | Kubernetes state store, config, leader election |
| Consul | Raft | Service catalog, KV, sessions |
| ZooKeeper | ZAB (Paxos-like) | Coordination, locks, config (classic Hadoop/Kafka) |
| **Kafka (KRaft)** | Raft variant | Cluster metadata (replaced ZooKeeper) |
| CockroachDB, YugabyteDB, TiKV | Raft (per range/tablet) | Replicated data ranges |
| Spanner | Paxos (per split) + TrueTime | Replicated data |
| RabbitMQ quorum queues | Raft | Replicated queues |
| MongoDB replica sets | Raft-inspired protocol | Primary election |
| Redis Sentinel/Cluster | Gossip + voting (not full consensus) | Failover |
| Aurora storage | Quorum writes (4/6) | Storage durability (not a general consensus log) |

### Consensus costs and limits
- Every committed write needs a **majority round trip** → latency ≈ RTT to the median-fastest majority; cross-region groups → tens to hundreds of ms per write.
- Throughput limited by the leader (mitigated by partitioning data into many independent Raft groups — "multi-Raft").
- Even-sized clusters add no fault tolerance (4 nodes tolerate 1 failure, same as 3) → use odd sizes.
- **Don't use a consensus store as a general database** (etcd has size limits, e.g., a few GB recommended).

---

## 10. Leases, Leader Election & Fencing

### Leader election via a coordination service
- Use etcd/Consul/ZooKeeper (or Kubernetes Lease objects) to elect one active instance (e.g., single scheduler, single writer per partition).
- **Leases:** leadership valid for a time period; must be renewed.

### The problem: zombie leaders
```
Leader A acquires lease (30 s) → long GC pause (40 s) → lease expires → B becomes leader
A wakes up, still thinks it's leader → writes to storage → CORRUPTION (two writers)
```

### Fencing tokens
- The lock/lease service issues a **monotonically increasing token** with each grant (e.g., etcd revision, ZooKeeper zxid).
- Every write to the protected resource includes the token; the **resource rejects tokens lower than the highest seen**.
```
A gets token 33 → pauses
B gets token 34 → writes with 34 (storage records max=34)
A wakes → writes with 33 → REJECTED
```
- This is why Redis-based locks (Redlock) are considered unsafe for correctness without fencing (Kleppmann's critique): the lock alone can't stop a paused ex-holder.

### Practical guidance
| Need | Tool |
|---|---|
| Efficiency lock (avoid duplicate work; harmless if occasionally duplicated) | Redis `SET NX PX`, DB advisory locks |
| Correctness lock (must never have two holders acting) | Consensus-based lease (etcd/ZooKeeper) **plus fencing tokens** enforced by the resource, or design so the resource itself serializes writes (conditional writes, DB transactions) |

---

## 11. Distributed Transactions

### The goal
Atomically commit changes across **multiple databases/partitions/services**: all commit or all abort.

### 11.1 Two-Phase Commit (2PC)
```
Coordinator                    Participant A        Participant B
   │── PREPARE ──────────────────►│                    │
   │── PREPARE ───────────────────────────────────────►│
   │◄─ YES (locked, durable) ─────│                    │
   │◄─ YES ────────────────────────────────────────────│
   │ (writes COMMIT decision to its log)               │
   │── COMMIT ───────────────────►│                    │
   │── COMMIT ────────────────────────────────────────►│
```
| Phase | What happens |
|---|---|
| Prepare (vote) | Each participant durably prepares (writes redo/undo, holds locks) and votes YES/NO; YES = promise to commit if asked |
| Commit/abort | Coordinator decides (all YES → commit; any NO/timeout → abort), logs decision, notifies participants |

### 2PC problems
| Problem | Explanation |
|---|---|
| **Blocking** | If the coordinator crashes after participants voted YES, participants are **"in doubt"** — they can't commit or abort on their own and hold locks until the coordinator recovers |
| Latency | Multiple round trips + forced log writes |
| Availability | Every participant must be up; overall availability = product of participants' availability |
| Lock contention | Locks held across network round trips |
| Heterogeneity | XA support varies; cloud services/message brokers/HTTP APIs usually can't participate |
| Coordinator is a SPOF | Unless replicated (e.g., via consensus) |

**3PC** adds a pre-commit phase to reduce blocking but assumes bounded network delays — rarely used in practice. **Making the coordinator fault tolerant via consensus** (Paxos Commit, Spanner) is the practical fix.

### Where 2PC-style commits work well
- **Inside a distributed database** (Spanner, CockroachDB, YugabyteDB, TiDB, FoundationDB) where the system controls all participants, replicates coordinator state with consensus, and optimizes (parallel commits, one-phase commit for single-range transactions).
- **Percolator** (Google, used by TiDB): snapshot isolation transactions on Bigtable using a timestamp oracle, primary lock as commit point, and lazy cleanup.
- XA transactions across a database and a message broker in traditional enterprise stacks (JTA, MSDTC) — increasingly avoided.

### Spanner in one paragraph
Data split into Paxos-replicated groups; cross-group transactions use 2PC where the **coordinator and participants are Paxos groups** (non-blocking in practice); **TrueTime** timestamps + commit wait give **external consistency** (strict serializability) globally; lock-free snapshot reads at past timestamps.

### Across microservices: avoid 2PC
Microservices own separate databases, often different technologies and third-party APIs → 2PC is impractical. Use **sagas**, **TCC**, **outbox/inbox** and **idempotency** instead, accepting eventual consistency with explicit intermediate states.

---

## 12. Sagas

A **saga** is a sequence of **local transactions**, each in one service, where each step publishes an event/command that triggers the next step. If a step fails, previously completed steps are undone with **compensating transactions**.

```
T1 → T2 → T3 → T4        (happy path)
T1 → T2 → T3 ✗  → C2 → C1   (compensate in reverse)
```

### Example: order placement
| Step | Service | Local transaction | Compensation |
|---|---|---|---|
| T1 | Order | Create order (status PENDING) | Cancel order (REJECTED) |
| T2 | Payment | Authorize payment | Void/refund authorization |
| T3 | Inventory | Reserve items | Release reservation |
| T4 | Shipping | Create shipment (**pivot**) | — (after this point, only forward recovery) |
| T5 | Order | Mark CONFIRMED | — |

### Choreography vs orchestration
| | **Choreography** | **Orchestration** |
|---|---|---|
| How | Services subscribe to each other's events and react | A central **orchestrator** (state machine) sends commands and handles replies |
| Pros | Loose coupling, no central component, simple for 2–4 steps | Explicit, visible workflow; easier error handling, timeouts, versioning, monitoring |
| Cons | Hard to understand/trace as it grows; risk of cyclic dependencies; logic scattered | Orchestrator can become a "god service"; extra component |
| Tools | Kafka/SNS/Service Bus events | **Temporal**, AWS Step Functions, Azure Durable Functions, Camunda/Zeebe, Netflix Conductor, MassTransit/NServiceBus sagas |

### Transaction types within a saga
| Type | Meaning |
|---|---|
| **Compensatable** | Can be undone by a compensating transaction (before the pivot) |
| **Pivot** | Go/no-go point; once it commits, the saga runs to completion |
| **Retryable** | After the pivot; guaranteed to eventually succeed (retry until done) |
**Design rule:** order steps so that **irreversible or hard-to-compensate actions** (shipping, sending emails, charging external parties without void capability) happen **at or after the pivot**.

### Compensation is not rollback
- Compensations are **semantic** undo (refund, cancel, release) — the original action happened and may be visible (e.g., a temporary card authorization appears on a statement).
- Compensations must be **idempotent** and **retryable** (they can fail too — retry until they succeed; alert humans if stuck).
- Some actions can't be undone (email sent) → send a follow-up ("your order was cancelled").

### Sagas lack isolation (ACD, no I)
Other transactions can see intermediate states → anomalies:
| Anomaly | Example |
|---|---|
| Lost update | Saga 1 updates order; saga 2 overwrites it before saga 1 completes |
| Dirty read | Another service reads a PENDING reservation as final |
| Fuzzy/non-repeatable read | Steps read data that changed between steps |

### Countermeasures (from Chris Richardson's Microservices Patterns)
| Countermeasure | How |
|---|---|
| **Semantic lock** | Mark records with states like `*_PENDING`; other operations respect or wait/fail on pending records |
| Commutative updates | Design operations that can be applied in any order (debit/credit) |
| Pessimistic view | Reorder steps to minimize the risk of dirty reads (do risky steps in retryable phase) |
| Reread value | Before updating, re-read and verify unchanged (optimistic check) |
| Version file | Record operations to reorder them correctly when they arrive out of order |
| By value | Choose saga vs distributed transaction per request based on risk (e.g., high-value transactions get stronger handling) |

### Saga implementation checklist
- Persist saga state (orchestrator DB or workflow engine history).
- Use the **outbox** to publish commands/events atomically with local changes.
- **Idempotent** handlers (dedupe by saga ID + step).
- **Timeouts** for each step (and compensation on timeout).
- Correlation IDs and tracing across steps.
- Visibility: dashboards of saga states; manual intervention tools for stuck sagas.
- Version workflows carefully (in-flight sagas use old definitions).

---

## 13. TCC (Try-Confirm/Cancel)

A **reservation-based** protocol (popular in payments and booking systems):
```
Try:     each participant reserves resources (hold seat, freeze funds) — tentative, time-limited
Confirm: if all Try succeed → confirm reservations (make them permanent)
Cancel:  if any Try fails/times out → cancel reservations (release holds)
```
| Aspect | TCC | Saga |
|---|---|---|
| Intermediate state | Explicit reservations (not visible as final) | Committed local transactions (visible) |
| Isolation | Better — resources held, not consumed | Weaker |
| Requirements | Every participant implements Try/Confirm/Cancel APIs | Participants implement actions + compensations |
| Fit | Seats, inventory holds, fund freezes, hotel/flight bookings | General long-running workflows |
Must handle: idempotent Confirm/Cancel, Cancel arriving before Try (empty rollback), reservations expiring (timeouts), retries. Example frameworks: Seata (Java), custom implementations.

Real-world analogy: **card payment authorization (Try) → capture (Confirm) or void (Cancel)**.

---

## 14. Outbox, Inbox & Idempotency (the glue)

| Pattern | Purpose |
|---|---|
| **Transactional outbox** | Atomically persist state change + event/command in the same local transaction; relay publishes (poller/CDC) → no lost messages, no phantom messages |
| **Inbox / idempotent consumer** | Record processed message IDs in the same transaction as effects → duplicates ignored |
| **Idempotency keys** | Clients and saga steps can retry safely |
| Correlation/causation IDs | Trace and debug multi-step flows |
| Exactly-once *effects* | = at-least-once delivery + idempotent processing |

(Detailed in the messaging notes.)

---

## 15. Workflow Engines (Durable Execution)

Instead of hand-building saga orchestrators, **durable execution** platforms persist workflow state and replay code deterministically after failures.

| Tool | Notes |
|---|---|
| **Temporal** (and Cadence) | Workflows as code (Go, Java, TypeScript, Python, **.NET SDK**); event-sourced history; automatic retries, timers (days/months), signals, queries, versioning; activities must be idempotent |
| **AWS Step Functions** | JSON/ASL state machines; Standard (exactly-once workflow, long-running) vs Express (high-volume, at-least-once) |
| **Azure Durable Functions / Durable Task** | Orchestrator functions in C#/JS/Python; fan-out/fan-in, human interaction, eternal orchestrations; **Durable Task Scheduler** backend |
| Camunda / Zeebe | BPMN-based orchestration (business-visible workflows) |
| Netflix Conductor, Restate, DBOS | Other durable execution options |

**Why they help:** reliable retries, timeouts and compensations; visibility into every running workflow; less custom plumbing. **Constraints:** workflow code must be deterministic (no direct I/O, random, current time — use SDK APIs); payload/history size limits; versioning of long-running workflows.

---

## 16. CRDTs (Conflict-Free Replicated Data Types)

Data structures that can be updated independently on replicas and **merged automatically** with guaranteed convergence (**strong eventual consistency**) — no coordination needed.

| CRDT | Behavior | Use |
|---|---|---|
| G-Counter / PN-Counter | Per-replica counters summed (increment / increment+decrement) | Likes, views, distributed counters |
| G-Set, 2P-Set, **OR-Set** | Sets with add/remove semantics that merge | Shopping carts, tags, presence |
| LWW-Register | Last-writer-wins with timestamps | Simple fields (accepts data loss on concurrency) |
| **Sequence CRDTs** (RGA, Yjs, Automerge) | Collaborative text/lists | Google Docs-like editors, Figma-like apps, local-first apps |
| Maps/JSON CRDTs | Nested structures | App state sync |

**Where used:** Redis Enterprise active-active, Riak, Azure Cosmos DB conflict resolution options (custom), Phoenix Presence, collaborative editing (Yjs/Automerge), offline-first mobile apps.
**Limits:** can't enforce global invariants (e.g., "balance ≥ 0", "unique username") — those need coordination.

---

## 17. Consistency in Real Products (quick reference)

| Product | Default / options |
|---|---|
| PostgreSQL | Read committed; repeatable read = snapshot isolation; serializable = SSI. Replicas async by default (configurable sync) |
| MySQL InnoDB | Repeatable read (MVCC + gap locks); async/semi-sync replication; Group Replication (Paxos-based) |
| SQL Server / Azure SQL | Read committed (Azure SQL uses **RCSI** — read committed snapshot — by default); snapshot and serializable available |
| Oracle | Read committed; "serializable" is snapshot isolation |
| **DynamoDB** | Eventually consistent reads by default; **strongly consistent reads** per request (same region, not on GSIs); ACID **transactions** (`TransactWriteItems`) within a region; Global Tables multi-region (LWW; newer strong multi-region option — verify) |
| **Cosmos DB** | Five consistency levels (default Session); multi-region writes with conflict resolution (LWW or custom) |
| **Amazon S3** | **Strong read-after-write consistency** for all PUTs/DELETEs and list operations (since Dec 2020); conditional writes (If-None-Match/If-Match) now available |
| Azure Blob Storage | Strong consistency within a region (geo-replicas async) |
| MongoDB | Tunable write concern (`w: majority`), read concern (`majority`, `linearizable`), causal sessions; multi-document ACID transactions |
| Cassandra | Tunable per query (ONE, QUORUM, LOCAL_QUORUM, ALL); lightweight transactions (Paxos) for CAS |
| Spanner / CockroachDB | Serializable / strict serializable, distributed transactions |
| Redis | Single node atomic commands; async replication (failover can lose writes); `WAIT` for replica acks |
| Kafka | Ordered per partition; `acks=all` + ISR for durability; transactions for EOS |
| etcd / ZooKeeper | Linearizable writes; etcd linearizable reads by default (serializable reads optional) |

---

## 18. Choosing Consistency in Designs

| Data / operation | Typical choice | Why |
|---|---|---|
| Money movement, ledgers, account balances | **Strong** (single-leader/serializable DB, consensus); double-entry ledger with idempotent transfers | Invariants must hold; auditability |
| Inventory decrement at checkout, seat booking | Strong for the reservation (conditional writes, `SELECT FOR UPDATE`, TCC holds) | Avoid overselling/double booking |
| Unique usernames/emails | Strong uniqueness (unique constraint, single partition owner, conditional put) | Global invariant |
| Patient medication orders / allergies (healthcare) | Strong + versioned updates (ETags) + audit | Safety-critical |
| User profile edits | Read-your-writes (session) | User expectation, cheap |
| Social feed, likes, view counts | Eventual (CRDT counters, async aggregation) | Scale and latency matter more |
| Search indexes, recommendations, analytics | Eventual (CDC pipelines) | Derived data |
| Configuration / leader election / service metadata | Linearizable store (etcd/Consul/ZooKeeper) | Correct coordination |
| Cross-service business workflows | Sagas/TCC with explicit PENDING states, outbox/inbox | Microservices can't share a transaction |
| Cache | Eventual with TTL + invalidation | Derived copy |

**Golden rule:** be strongly consistent **where invariants live**, and eventually consistent everywhere else — with explicit UI states ("processing", "pending confirmation") for asynchronous flows.

---

## 19. Worked Example: Booking an Appointment Across Services (Healthcare)

```
Services: Scheduling (slots), Patient, Billing/Insurance eligibility, Notifications

Requirement: never double-book a clinician slot; insurance check may be slow/unavailable.

Design:
1. Scheduling service owns slots (single database, strong consistency):
   TRY: reserve slot → UPDATE slots SET status='HELD', hold_id=?, expires_at=now()+10min
        WHERE slot_id=? AND status='AVAILABLE'   (1 row = success; 0 rows = taken)
   (unique/conditional write = no double booking without distributed locks)
2. Orchestrated saga (Temporal / Durable Functions):
   a. Hold slot (TCC Try)                      — compensation: release hold
   b. Verify insurance eligibility (timeout 5 s, retry w/ backoff; fallback: mark "verification pending")
   c. Create appointment record (PENDING → CONFIRMED)  ← pivot
   d. Confirm slot (TCC Confirm: HELD → BOOKED)  — retryable
   e. Send confirmation (outbox → notification service) — retryable, idempotent
   Failure before pivot → compensations: release hold, cancel pending appointment.
   Hold expiry job releases abandoned holds (handles orchestrator crashes / Cancel lost).
3. All commands/events via outbox; consumers idempotent by (sagaId, step).
4. Patient sees "Booking…" then "Confirmed"; read-your-writes for the patient's own appointment list.
5. Audit trail of every state transition (compliance).
```

---

## 20. Interview Usage

### Phrases to have ready
- "Linearizability is about recency of single objects; serializability is about transactions behaving as if run one at a time. Spanner gives both: strict serializability."
- "CAP only constrains behavior during partitions: then I choose between linearizability and availability, per operation. PACELC adds that in normal operation I'm trading latency for consistency."
- "Most databases default to read committed, which allows lost updates and write skew; for invariants I'd use serializable with retries, row locks, or constraints."
- "Raft elects a leader per term with randomized timeouts and commits log entries once a majority stores them, so 5 nodes tolerate 2 failures."
- "Leases alone can't prevent a paused ex-leader from writing; the resource must check fencing tokens."
- "2PC blocks if the coordinator dies after prepare, so across microservices I use sagas with compensations, the outbox pattern and idempotent consumers."
- "In a saga I put irreversible steps after the pivot and use semantic locks like PENDING states to cope with the lack of isolation."
- "For reservations like seats or funds, TCC gives better isolation: try holds resources, then confirm or cancel."
- "CRDTs give convergence without coordination, but can't enforce invariants like uniqueness or non-negative balances."

---

## 21. Practice Questions (with short answers)

**Q1. Linearizability vs serializability?**
Linearizability: single-object operations appear instantaneous and respect real-time order (reads see the latest write). Serializability: transactions' outcome equals some serial order (not necessarily real-time). Strict serializability combines both.

**Q2. State the CAP theorem precisely.**
During a network partition, a replicated system must choose between linearizable consistency and availability (every non-failed node responding). Without partitions, both are possible; it says nothing about latency.

**Q3. What does PACELC add?**
Even without partitions, there's a latency vs consistency trade-off: strong consistency requires coordination round trips (e.g., DynamoDB/Cassandra are PA/EL; Spanner is PC/EC).

**Q4. Give an example of write skew and how to prevent it.**
Two doctors simultaneously check that two are on call and each removes themselves, leaving none. Prevent with serializable isolation, `SELECT ... FOR UPDATE` on the rows read, or materializing the constraint as a lockable row/constraint.

**Q5. How does Raft commit a log entry?**
The leader appends it, replicates via AppendEntries; once a majority has stored it (in the leader's current term), it's committed, applied to the state machine and acknowledged.

**Q6. Why do consensus clusters use an odd number of nodes?**
A majority of 2f + 1 tolerates f failures; adding a node to make it even increases quorum size without increasing fault tolerance.

**Q7. Why is a Redis lock not enough to protect a shared file from concurrent writers?**
A holder can pause (GC) past lock expiry while another acquires it; both then write. The storage must reject stale writers using fencing tokens issued with the lock (or use conditional writes).

**Q8. What are the main problems with 2PC?**
Blocking when the coordinator fails after prepare (participants hold locks in doubt), latency, reduced availability, lock contention, and lack of support across heterogeneous services/APIs.

**Q9. How do sagas differ from ACID transactions?**
Sagas are sequences of local transactions with compensations; they provide atomicity (eventually, via compensation), consistency and durability, but no isolation — intermediate states are visible.

**Q10. Choreography or orchestration?**
Choreography for simple, few-step flows with loose coupling; orchestration (Temporal, Step Functions, Durable Functions) for complex flows needing visibility, timeouts and error handling.

**Q11. What's a pivot transaction?**
The go/no-go step of a saga; before it, steps are compensatable; after it, steps are retryable until completion. Put irreversible actions at or after the pivot.

**Q12. When would you use TCC instead of a saga?**
When intermediate states shouldn't be visible as final and resources can be reserved: seats, inventory holds, fund freezes. Try reserves, Confirm finalizes, Cancel releases.

**Q13. Why not order events by wall-clock timestamps?**
Clocks drift and jump; last-write-wins by timestamp can silently drop newer writes. Use sequence numbers from a single writer, logical clocks (Lamport/vector/HLC) or consensus logs.

**Q14. What are vector clocks for?**
Detecting whether two versions are causally related or concurrent, so concurrent conflicting updates can be resolved (siblings, merge) instead of silently overwritten.

**Q15. Which consistency would you choose for a social feed vs a bank transfer?**
Feed: eventual (with read-your-writes for the author). Transfer: strong — single-leader serializable ledger with idempotent operations (or a consensus-based DB), possibly a saga with reservations across services.

**Q16. Can CRDTs enforce that an account balance never goes negative?**
No. CRDTs guarantee convergence without coordination but can't enforce global invariants that need agreement; use coordination (escrow/reservations, single owner) for such constraints.

---

## 22. One-Page Cheat Sheet

```
"Consistency": ACID C (invariants) ≠ CAP C (linearizability) ≠ isolation (transactions)
Linearizable (single object, real-time) vs serializable (txns, some order); strict serializable = both
Models: linearizable > sequential > causal (strongest available under partition) > PRAM >
        session (read-your-writes, monotonic reads/writes, writes-follow-reads) > eventual; bounded staleness
Cosmos DB levels: strong, bounded staleness, session (default), consistent prefix, eventual
Anomalies: dirty read/write, non-repeatable read (read skew), phantom, lost update, write skew
Isolation: read uncommitted < read committed (default PG/SQL Server/Oracle) < repeatable read (MySQL default)
           < snapshot (MVCC; allows write skew) < serializable (2PL, SSI, deterministic)
Fixes: atomic updates, SELECT FOR UPDATE, version columns/ETags/conditional writes, materialize conflicts,
       constraints, serializable + retry (40001)
CAP: during partition choose C (linearizable) or A (all nodes respond); per operation; "CA" only single node
PACELC: Partition → A/C; Else → Latency/Consistency (Dynamo/Cassandra PA/EL; Spanner/Cockroach PC/EC)
Clocks: wall (skew, jumps — not for ordering), monotonic (durations), Lamport (causal total order),
        vector (detect concurrency), HLC (Cockroach/Yugabyte/Mongo), TrueTime (Spanner commit wait)
Consensus: agreement despite crashes; FLP → use timeouts; 2f+1 nodes tolerate f; Paxos (prepare/accept),
           Raft (terms, randomized election timeouts, AppendEntries, commit on majority, election restriction)
           used by etcd, Consul, ZooKeeper (ZAB), KRaft, CockroachDB, Spanner, RabbitMQ quorum queues
Leases + FENCING TOKENS (resource rejects stale tokens); Redis locks = efficiency only
2PC: prepare/vote → commit/abort; blocking on coordinator failure, latency, availability; OK inside
     distributed DBs (coordinator via consensus, Spanner/Percolator); avoid across microservices
SAGAS: local txns + compensations; choreography vs orchestration (Temporal, Step Functions, Durable Functions);
       compensatable → pivot → retryable; no isolation → semantic locks (PENDING), commutative updates,
       reread values; idempotent steps, timeouts, outbox, saga state persistence
TCC: Try (reserve, expiring) → Confirm / Cancel; card auth/capture/void analogy; handle empty rollback
Glue: outbox, inbox, idempotency keys, correlation IDs → exactly-once effects
CRDTs: counters, OR-sets, sequences (Yjs/Automerge); converge without coordination; no global invariants
Choose: strong where invariants live (money, inventory, uniqueness, clinical orders); eventual elsewhere,
        with explicit pending UI states
```

---

### Suggested next topics (in order)
1. Storage engines & database internals (B-trees vs LSM-trees, WAL, MVCC, indexing)
2. SQL vs NoSQL data modeling (DynamoDB/Cosmos/Cassandra access-pattern design)
3. Observability (OpenTelemetry, metrics, logs, traces, SLOs)
4. Security architecture (AuthN/AuthZ, OAuth 2.1/OIDC, zero trust, secrets, encryption)
5. Classic system design walkthroughs (payment system, booking system, chat, news feed)
