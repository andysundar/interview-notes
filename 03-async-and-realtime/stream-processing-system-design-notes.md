# Stream Processing: Flink, Kafka Streams, Windows, Event Time & Watermarks — System Design Notes

> Goal: understand how unbounded data is processed continuously and correctly — time semantics, windows, watermarks, late data, state and fault tolerance (checkpoints, exactly-once) — and know how Apache Flink and Kafka Streams work so you can design real-time pipelines (fraud detection, metrics, alerting, ETL) in interviews.
>
> Progression: **Batch vs Streaming → Architectures (Lambda, Kappa) → Core Concepts (streams, tables, operators) → Time Semantics → Windows → Watermarks → Late Data & Triggers → State → Fault Tolerance & Exactly-Once → Joins → Apache Flink Deep Dive → Kafka Streams Deep Dive → Other Engines → Common Patterns → Scaling & Performance → Operations & Observability → Worked Examples → Interview Q&A**
>
> Related notes: `message-queues-event-streaming-notes.md` (Kafka, delivery semantics, outbox/CDC), `consistency-distributed-transactions-notes.md` (exactly-once, clocks), `database-scaling-system-design-notes.md` (sinks, partitioning).

---

## 1. Batch vs Stream Processing

| Aspect | Batch | Stream |
|---|---|---|
| Input | **Bounded** dataset (files, tables) | **Unbounded**, continuously arriving events |
| Latency | Minutes → hours | Milliseconds → seconds |
| Results | Complete for the dataset | Incremental, continuously updated; may be revised |
| Time handling | Data is all present | Must reason about **late and out-of-order** data |
| Failure handling | Rerun the job | Checkpointed state, resume from offsets |
| Examples | Spark, Hadoop MapReduce, dbt/warehouse SQL | Flink, Kafka Streams, Spark Structured Streaming, Beam/Dataflow |

**Key insight (Dataflow model / Beam):** batch is a special case of streaming over a bounded input. Modern engines (Flink, Beam) use one model for both.

### Typical stream processing use cases
| Use case | Example |
|---|---|
| **Real-time analytics & dashboards** | Orders per minute, active users, revenue by region |
| **Fraud / anomaly detection** | Card used in two countries within 10 minutes |
| **Alerting & monitoring** | Error rate > threshold for 5 minutes; patient vitals out of range |
| **Streaming ETL** | Clean, enrich, route events into a lake/warehouse/search index |
| **Event-driven applications** | Order state machines, notifications, inventory updates |
| **Complex Event Processing (CEP)** | Pattern detection across sequences (login fail ×3 → success from new device) |
| **Materialized views** | Continuously maintained aggregates for APIs |
| **Real-time ML features** | Rolling counts/averages for online models (feature stores) |
| CDC processing | Database changes → derived stores, cache invalidation |

---

## 2. Architectures: Lambda vs Kappa

### Lambda architecture
```
            ┌──► Batch layer (Spark/Hadoop over full history) ──► batch views ─┐
Events ─────┤                                                                   ├─► Serving layer (merge)
            └──► Speed layer (stream processing, approximate/recent) ──► RT views ┘
```
| Pros | Cons |
|---|---|
| Batch layer recomputes correct results; speed layer gives low latency | **Two codebases** for the same logic; reconciling results; operational burden |

### Kappa architecture (Jay Kreps)
```
Events ──► Durable log (Kafka, long retention) ──► Stream processor ──► Views/sinks
Reprocessing: start a new job version from the beginning of the log → swap outputs
```
| Pros | Cons |
|---|---|
| **One codebase**, one processing model | Requires replayable log with sufficient retention (tiered storage helps); reprocessing large history in streaming can be slow/costly |

Modern practice: mostly **Kappa-style** with a streaming engine + lakehouse tables (Apache Iceberg/Delta/Hudi/Paimon) for historical queries — sometimes called "streamhouse".

---

## 3. Core Concepts

### Streams and tables (the duality)
| Concept | Meaning |
|---|---|
| **Stream** | Unbounded sequence of immutable events (facts): `PaymentMade`, `PageViewed` |
| **Table** | Current state per key (latest value) — materialized from a changelog stream |
| **Stream → table** | Aggregate/upsert events by key (e.g., latest balance per account) |
| **Table → stream** | Every change to a table is an event (changelog / CDC) |

```
Changelog stream:  (acct1, +100) (acct2, +50) (acct1, -30)
Table (state):     acct1 → 70, acct2 → 50
```
Kafka compacted topics + Kafka Streams KTables embody this duality.

### Dataflow graph
```
Source(s) → map/filter → keyBy → window/aggregate → join → sink(s)
           (stateless)   (shuffle) (stateful)
```
| Operator type | Examples | Needs |
|---|---|---|
| **Stateless** | map, filter, flatMap, projection, parsing, routing | Nothing beyond the event |
| **Stateful** | aggregations, windows, joins, deduplication, pattern detection | **State** (partitioned by key), fault-tolerant storage |

### Partitioning / keying
- **keyBy / groupByKey** shuffles events so all events with the same key reach the same parallel task → that task owns the state for that key.
- Parallelism scales by key; **skewed keys** create hot tasks (same problem as hot shards).

---

## 4. Time Semantics

| Time | Definition | Pros | Cons |
|---|---|---|---|
| **Event time** | When the event **actually happened** (timestamp in the event, set by the producer/device) | **Correct, deterministic results**; reprocessing history gives the same answer | Must handle **out-of-order** and **late** events; needs watermarks |
| **Processing time** | Wall-clock time of the machine processing the event | Simple, lowest latency | Results depend on when/where processing happens; **wrong under delays, backlogs, replays** |
| Ingestion time | When the event entered the system (e.g., broker append time) | Middle ground; monotonic-ish | Still not when the event happened |

### Why event time matters
```
Phone goes offline in a tunnel for 10 minutes, then uploads 600 buffered events.
Processing-time window "10:00–10:01" counts them all in the minute they arrived → spike.
Event-time windows place each event in the minute it actually occurred → correct.
```
Other causes of disorder: network delays, retries, multiple partitions read at different speeds, mobile/IoT buffering, backfills/replays, clock skew on devices.

**Default for correctness:** use **event time** for analytics, billing, fraud and alerting; processing time only for "what's happening right now in this system" or when approximate is fine.

---

## 5. Windows

Windows group an unbounded stream into finite chunks for aggregation.

### Window types
```
Tumbling (size 5 min):        |--W1--|--W2--|--W3--|        fixed, non-overlapping
Hopping/sliding (size 10, slide 5): |----W1----|
                                       |----W2----|
                                          |----W3----|      overlapping; event in multiple windows
Session (gap 30 min):        ●●●  ●●      ●●●●   ●          per key; window closes after inactivity gap
                             └──S1──┘     └S2─┘   └S3
Global:                       one window for all time (custom triggers)
```

| Window | Definition | Use case |
|---|---|---|
| **Tumbling** | Fixed size, no overlap | Per-minute counts, hourly billing totals |
| **Hopping / sliding** | Fixed size, advancing by a slide interval; overlap | "Last 10 minutes, updated every minute" moving averages |
| Sliding (per-event, e.g., Kafka Streams sliding windows) | Window relative to each event's timestamp | "Any 10-minute period with > 5 failed logins" |
| **Session** | Dynamic per key, separated by inactivity gap | User sessions, device activity bursts, call durations |
| Global | Single window | Custom triggers (count-based, "every 100 events") |
| Count windows | N events per window | Batch-like micro-aggregations |

### Window aggregation efficiency
- **Incremental aggregation** (reduce/aggregate functions) keeps one accumulator per window/key → O(1) state per window.
- Full window functions (process all elements at end) keep all events → more state; use only when needed (e.g., median, top-N with full context).
- Hopping windows with small slides multiply state (event belongs to size/slide windows) → use pane-based optimizations or approximations.

---

## 6. Watermarks

### The problem
With event time and out-of-order data, **when is a window complete?** Waiting forever = no results; closing too early = missing late events.

### Definition
A **watermark** is a special marker flowing through the stream that asserts: **"No more events with event time ≤ W are expected."** (A heuristic estimate of event-time progress.)

```
Events (event time):  10:01  10:03  10:02  10:06  [WM 10:04]  10:05  10:09  [WM 10:07] ...
Window [10:00, 10:05) fires when watermark passes 10:05
```

### Generating watermarks
| Strategy | How | Trade-off |
|---|---|---|
| **Bounded out-of-orderness** | WM = max event time seen − allowed delay (e.g., 30 s) | Most common; delay = expected disorder; larger delay → more complete, higher latency |
| Monotonic / ascending | WM = max event time (assumes in-order data) | Only for ordered sources |
| Punctuated | Special events in the stream carry watermark info | Source-specific |
| Source-aware (per partition) | Each Kafka partition tracks its own watermark; operator watermark = **minimum across inputs** | Prevents fast partitions from closing windows prematurely |

### Watermark propagation
- Operators with multiple inputs (after shuffle, joins, unions) use the **minimum** watermark of all inputs.
- Consequence: **one slow or idle partition holds back progress for everything**.

### Idle sources
If a partition receives no data, its watermark doesn't advance → windows never close.
**Fix:** idleness detection (`withIdleness(Duration.ofMinutes(1))` in Flink) marks a source idle so it's excluded from the minimum.

### Watermark alignment
If one source is far ahead of another, the operator buffers lots of state waiting for the slow one. **Watermark alignment** (Flink) pauses fast sources to keep them within a drift bound.

### Choosing the out-of-orderness bound
- Measure actual event-time lateness distribution (e.g., p99 delay).
- Bound = latency budget vs completeness trade-off: 99.9% of events within 5 s → 5 s bound; the rest handled as late data.

---

## 7. Late Data, Triggers & Results

### Handling late events (arrive after the watermark passed their window end)
| Strategy | Behavior |
|---|---|
| **Drop** | Default in many engines — simple, loses data |
| **Allowed lateness** | Keep window state for an extra period (e.g., 10 min after watermark); late events **update** the result → emits corrections |
| **Side output / dead-letter stream** | Route too-late events to a separate stream for offline reconciliation |
| Recompute in batch | Lakehouse/batch job corrects results periodically |

### Triggers (when to emit results)
| Trigger | Emits |
|---|---|
| Event-time trigger (default) | When the watermark passes window end |
| **Early firings** | Speculative partial results before the window closes (e.g., every 10 s) |
| Late firings | Updated results for late data within allowed lateness |
| Processing-time trigger | Every N seconds of wall time |
| Count trigger | Every N elements |
| Custom | Combinations |

### Accumulation modes (Beam terminology)
| Mode | Each firing emits |
|---|---|
| Discarding | Only new data since last firing (downstream must add) |
| **Accumulating** | Full result so far (downstream must **upsert/replace**) |
| Accumulating & retracting | New result + retraction of previous (for correct downstream aggregation) |

**Design implication:** sinks receiving updated results must be **idempotent upserts** keyed by (key, window) — e.g., `INSERT ... ON CONFLICT UPDATE`, Elasticsearch doc IDs, compacted topics.

### The Dataflow model's four questions
1. **What** results are computed? (transformations/aggregations)
2. **Where** in event time? (windowing)
3. **When** in processing time are results materialized? (watermarks + triggers)
4. **How** do refinements relate? (accumulation modes)

---

## 8. State

### Kinds of state
| Kind | Description | Example |
|---|---|---|
| **Keyed state** | Partitioned by key, accessible only when processing that key | Per-user counters, per-card last location, window contents |
| Operator (non-keyed) state | Per parallel instance | Kafka source offsets, buffers |
| Broadcast state | Same state replicated to all tasks | Rules/config streams (dynamic fraud rules), small lookup tables |

### State backends
| Backend | Characteristics |
|---|---|
| In-memory (heap) | Fast; limited by JVM heap; GC pressure for large state |
| **RocksDB** (embedded LSM-tree on local disk) | Large state (TBs per job), incremental checkpoints; serialization cost per access |
| **Disaggregated / remote state** (Flink 2.0 ForSt) | State primarily in object storage with local caching → faster rescaling and recovery, cloud-native (newer; verify maturity) |
| Kafka Streams state stores | RocksDB (default) or in-memory, backed by **changelog topics** in Kafka |

### State management practices
| Practice | Why |
|---|---|
| **State TTL** | Expire per-key state (e.g., sessions, dedupe IDs) to bound growth |
| Keep state small and keyed | Faster checkpoints/recovery |
| Avoid unbounded keys (e.g., keying by request ID without TTL) | State explosion |
| Schema evolution for state | Changing state types requires compatible serializers (Avro/POJO rules) or migration via savepoints/State Processor API |
| Size estimation | keys × bytes per key × windows retained |

---

## 9. Fault Tolerance & Exactly-Once

### Checkpointing (Flink)
Based on **Chandy–Lamport distributed snapshots**:
```
JobManager periodically injects CHECKPOINT BARRIERS into sources (with source offsets)
Barriers flow with data; each operator snapshots its state when barriers from all inputs arrive
(aligned checkpoints), then forwards the barrier
State snapshots stored in durable storage (S3/Blob/HDFS); checkpoint complete when all acknowledge
On failure: restore all operators from the last completed checkpoint + rewind sources to stored offsets
```
| Concept | Detail |
|---|---|
| Aligned checkpoints | Operator waits for barriers on all inputs (buffers faster inputs) → exactly-once state; alignment can be slow under backpressure |
| **Unaligned checkpoints** | Barriers overtake in-flight data; in-flight buffers included in the snapshot → fast checkpoints under backpressure (larger checkpoints) |
| Incremental checkpoints | Only changed RocksDB files uploaded |
| Checkpoint interval | Trade-off: frequent = less replay after failure, more overhead (typically 10 s – few minutes) |
| **Savepoints** | Manually triggered, portable snapshots for upgrades, rescaling, migrations, A/B versions |

### Exactly-once semantics — internal vs end-to-end
| Scope | How |
|---|---|
| **Exactly-once state** (internal) | Checkpoints + replayable sources (Kafka offsets) → each event affects state exactly once even with replays |
| **End-to-end exactly-once** | Requires the sink to participate: **transactional sinks** (two-phase commit tied to checkpoints, e.g., Kafka transactional producer: pre-commit on checkpoint, commit when checkpoint completes) or **idempotent sinks** (upserts by deterministic key) |
| At-least-once | Faster (no alignment/transactions); duplicates downstream on replay → idempotent consumers |

**Side effects** (sending emails, calling APIs) inside operators are replayed on recovery → make them idempotent or emit to a topic and let a downstream service handle them with dedupe.

### Kafka Streams fault tolerance
- State stores backed by **changelog topics**; on failure, tasks migrate to another instance which restores state from the changelog (or from **standby replicas** — warm copies — for fast failover).
- **`processing.guarantee=exactly_once_v2`**: consume-transform-produce + state changelog writes + offset commits in one Kafka transaction.

---

## 10. Joins in Streams

| Join | Description | Example | State needed |
|---|---|---|---|
| **Stream–stream (windowed / interval)** | Match events from two streams within a time bound | Ad impression ⋈ click within 30 min; order ⋈ payment within 1 h | Both sides buffered for the window |
| **Stream–table (enrichment)** | Each stream event looks up current table value by key | Order event + customer profile; transaction + account risk tier | Table materialized locally (KTable/GlobalKTable, Flink broadcast/state) |
| **Temporal (versioned) join** | Look up the table value **as of the event's time** | Order + currency rate valid at order time | Versioned table state |
| Table–table | Join two changelogs; result updates as either changes | Customer ⋈ address (both CDC) | Both tables |
| Foreign-key join | Join tables on non-primary key | Order (customer_id) ⋈ customer | Kafka Streams FK joins |
| **Lookup join (external)** | Query an external DB/cache per event (async I/O) | Enrich with data in Redis/Postgres | Cache + async I/O to avoid blocking |

### Join pitfalls
- Unbounded stream–stream joins without windows → unbounded state.
- Co-partitioning requirement: both inputs must be partitioned by the join key with the same partition count (Kafka Streams enforces; otherwise repartition topics).
- External lookups per event → latency and load; use **async I/O** with bounded concurrency, caching, or ingest the table as a stream (CDC) for local state.
- Late data on one side of a join → missing matches; tune windows and allowed lateness.

---

## 11. Apache Flink Deep Dive

### Architecture
```
            ┌──────────────── JobManager ────────────────┐
Client ───► │ Dispatcher, ResourceManager, JobMaster       │
 (job graph)│ (scheduling, checkpoint coordination,        │
            │  failure recovery; HA via ZooKeeper/K8s)     │
            └───────┬──────────────────────────┬──────────┘
                    ▼                          ▼
             TaskManager 1               TaskManager 2      (JVM workers)
             [slot][slot][slot]          [slot][slot][slot]  each slot runs a pipeline of subtasks
```
| Concept | Meaning |
|---|---|
| Job graph → execution graph | Logical operators → parallel subtasks |
| **Parallelism** | Number of parallel instances per operator |
| Task slots | Resource units in TaskManagers |
| Operator chaining | Fuse stateless operators in one thread (less serialization) |
| **Key groups** | State is sharded into max-parallelism key groups → enables rescaling by redistributing key groups (set `maxParallelism` thoughtfully; it can't change later without state migration) |
| **Credit-based flow control** | Network backpressure: receivers grant credits; slow downstream naturally slows upstream (no buffer explosion) |
| Deployment | Kubernetes (Flink Kubernetes Operator), YARN, standalone; application vs session mode |

### APIs (layers)
| API | Use |
|---|---|
| **Flink SQL / Table API** | Declarative streaming SQL (windows via TVFs: `TUMBLE`, `HOP`, `CUMULATE`, `SESSION`), joins, CDC connectors, upsert sinks — most productive for analytics/ETL |
| **DataStream API** | Full control: custom state, timers, watermarks, side outputs (Java; Python via PyFlink) |
| ProcessFunction | Lowest level: per-event logic with **keyed state and event-time/processing-time timers** |
| **CEP library** | Pattern detection (`begin("fail").times(3).next("success").within(5 min)`) |
| (DataSet API) | Legacy batch API — removed in Flink 2.0 in favor of unified DataStream/Table APIs |

### Example: event-time tumbling window (DataStream, Java-ish)
```java
WatermarkStrategy<Txn> wm = WatermarkStrategy
    .<Txn>forBoundedOutOfOrderness(Duration.ofSeconds(30))
    .withTimestampAssigner((t, ts) -> t.eventTimeMillis())
    .withIdleness(Duration.ofMinutes(1));

env.fromSource(kafkaSource, wm, "txns")
   .keyBy(Txn::cardId)
   .window(TumblingEventTimeWindows.of(Duration.ofMinutes(1)))
   .allowedLateness(Duration.ofMinutes(5))
   .sideOutputLateData(lateTag)
   .aggregate(new SumAndCount())          // incremental aggregation
   .sinkTo(upsertSink);                   // idempotent upsert keyed by (cardId, windowStart)
```

### Example: Flink SQL
```sql
CREATE TABLE orders (
  order_id STRING, region STRING, amount DECIMAL(10,2),
  order_time TIMESTAMP(3),
  WATERMARK FOR order_time AS order_time - INTERVAL '30' SECOND
) WITH ('connector' = 'kafka', 'topic' = 'orders', 'format' = 'avro-confluent', ...);

SELECT window_start, window_end, region, SUM(amount) AS revenue, COUNT(*) AS orders
FROM TABLE(TUMBLE(TABLE orders, DESCRIPTOR(order_time), INTERVAL '1' MINUTE))
GROUP BY window_start, window_end, region;
```

### Flink strengths
- True streaming (event-at-a-time), low latency (ms), high throughput.
- First-class **event time, watermarks, timers**.
- Large, fault-tolerant **state** with checkpoints/savepoints; exactly-once.
- Unified batch + streaming; rich connectors (Kafka, Kinesis, Pulsar, JDBC, Elasticsearch, Iceberg/Paimon, CDC via Flink CDC).

### Flink considerations
- Operational complexity (cluster, checkpoints, upgrades with state compatibility).
- JVM tuning, RocksDB tuning for large state.
- Managed options: **Amazon Managed Service for Apache Flink**, **Confluent Cloud for Apache Flink**, Ververica, Aiven, Alibaba Realtime Compute; Azure HDInsight on AKS offered Flink (check current availability).

---

## 12. Kafka Streams Deep Dive

### What it is
A **Java library** (not a cluster) for building stream processing applications that read from and write to Kafka. Your app instances **are** the processing cluster; scaling = running more instances.

### Core abstractions
| Abstraction | Meaning |
|---|---|
| **KStream** | Record stream (each record an independent event) |
| **KTable** | Changelog stream as an updatable table (latest value per key), partitioned |
| **GlobalKTable** | Fully replicated table on every instance (small reference data; no co-partitioning needed for joins) |
| Processor API | Low-level: custom processors, state stores, punctuators (timers) |
| State stores | RocksDB/in-memory, backed by changelog topics |

### Architecture
```
Input topic partitions ──► Stream tasks (1 task per input partition group)
                             │ state stores (RocksDB) ──► changelog topics (compacted)
                             │ repartition topics (after key changes: selectKey/groupBy)
                             ▼
                        Output topics
Instances in the same application.id form a consumer group → tasks spread across instances
```
| Concept | Detail |
|---|---|
| Parallelism | Max = number of input partitions (tasks) |
| Repartition topics | Created automatically when re-keying before stateful ops (extra network/storage cost) |
| Co-partitioning | Joined streams/tables must have the same partition count and key |
| **Standby replicas** (`num.standby.replicas`) | Warm state copies on other instances → faster failover |
| **Interactive queries** | Query local state stores from your app (with RPC between instances to find the right one) → build lightweight serving layers |
| Exactly-once | `exactly_once_v2` transactions |
| Windowing | Tumbling, hopping, sliding, session windows; **grace period** = allowed lateness; `suppress()` to emit only final window results |
| Time | Event time from record timestamps (TimestampExtractor); stream time advances with observed timestamps per task (no separate watermark mechanism like Flink) |

### Example
```java
StreamsBuilder b = new StreamsBuilder();
KStream<String, Payment> payments = b.stream("payments");
KTable<String, Account> accounts = b.table("accounts");          // compacted topic

payments
  .join(accounts, (p, a) -> enrich(p, a))                          // stream–table join (co-partitioned by accountId)
  .groupByKey()
  .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)))
  .count(Materialized.as("payments-per-5min"))
  .suppress(Suppressed.untilWindowCloses(Suppressed.BufferConfig.unbounded()))
  .toStream()
  .filter((k, count) -> count > 20)
  .to("suspicious-accounts");
```

### Kafka Streams vs Flink
| Aspect | Kafka Streams | Flink |
|---|---|---|
| Deployment | **Library inside your app** (any JVM service, containers) | Separate cluster/service |
| Sources/sinks | **Kafka only** (Connect for others) | Many connectors |
| State | Local RocksDB + Kafka changelogs | RocksDB/heap/disaggregated + checkpoints to object storage |
| Time & watermarks | Stream time + grace periods (simpler) | Full watermark model, idleness, alignment, timers |
| Scaling | Up to input partitions; add instances | Parallelism per operator; rescale via savepoints/autoscaler |
| Exactly-once | Kafka transactions (Kafka → Kafka) | Checkpoints + transactional/idempotent sinks |
| SQL | ksqlDB (separate product) | Flink SQL built in |
| Best for | Microservice-embedded processing, Kafka-centric event-driven apps, moderate state | Large-scale, complex event-time analytics, many sources/sinks, large state, CEP |
| .NET | Streamiz.Kafka.Net (community port) | No native .NET API (use SQL/managed services) |

---

## 13. Other Engines & Platforms

| Engine | Notes |
|---|---|
| **Spark Structured Streaming** | Micro-batch (default) with continuous/real-time modes evolving; unified with Spark batch/SQL; event-time watermarks; great with Delta Lake/Databricks; higher latency (100s of ms–seconds) than Flink typically |
| **Apache Beam** (+ Google **Dataflow**) | Portable programming model (the Dataflow model: windows, triggers, accumulation); runs on Dataflow, Flink, Spark |
| **ksqlDB** | SQL over Kafka Streams; push/pull queries |
| **Azure Stream Analytics** | Managed SQL-like streaming on Event Hubs/IoT Hub; windowing functions; low-ops |
| Azure Databricks / Fabric Real-Time Intelligence | Spark streaming / Eventstreams + KQL databases (Azure Data Explorer lineage) for real-time analytics |
| **Amazon Managed Service for Apache Flink** (formerly Kinesis Data Analytics) | Managed Flink |
| Kinesis Data Firehose | Managed delivery (buffering, simple transforms) to S3/Redshift/OpenSearch |
| **Streaming databases**: RisingWave, Materialize | Incrementally maintained materialized views in SQL (Postgres-compatible), query results directly |
| Apache Paimon / Iceberg / Delta / Hudi | Lakehouse table formats with streaming reads/writes ("streamhouse") |
| Real-time OLAP sinks: **Apache Pinot, Apache Druid, ClickHouse**, StarRocks | Sub-second analytical queries over streaming data (user-facing analytics) |
| Bytewax, Arroyo, Quix, Pathway | Python/Rust-centric newer engines |
| Apache Storm / Samza | Earlier generation (Storm: at-least-once tuples; Samza: LinkedIn, Kafka-centric) |

---

## 14. Common Stream Processing Patterns

| Pattern | How |
|---|---|
| **Filtering & routing** | Split streams by type/priority to different topics |
| **Enrichment** | Stream–table join with reference data (CDC-fed), or async lookups with caching |
| **Deduplication** | Keyed state of seen event IDs with TTL (window ≥ max duplicate delay) |
| **Windowed aggregation** | Counts, sums, averages, percentiles per key per window |
| **Top-K / heavy hitters** | Windowed counts + top-N per window; approximate: Count-Min Sketch, Space-Saving |
| **Approximate distinct counts** | HyperLogLog per window (unique users) |
| Percentiles | t-digest / DDSketch (mergeable sketches) |
| **Sessionization** | Session windows per user |
| **Pattern detection (CEP)** | Sequences within time bounds (Flink CEP, MATCH_RECOGNIZE in SQL) |
| **Dynamic rules** | Broadcast state carrying rules (fraud thresholds) updated at runtime without redeploy |
| Alerting with hysteresis | Fire when condition persists N minutes; resolve after recovery period; debounce flapping |
| **Stateful entity tracking** | Keyed state machine per order/device/patient with timers (e.g., "no heartbeat in 5 min → alert") |
| Materialized views | Continuous aggregates written to upsert sinks / OLAP stores |
| CDC fan-out | Debezium → stream processor → search index, cache, warehouse |
| Backfill / reprocessing | New job version reads from the start of the log or a lakehouse table; write to new output; switch consumers |

### Timers (very useful for "absence" detection)
```
On each heartbeat for device X: update lastSeen, (re)register event-time timer at lastSeen + 5 min
When timer fires and no newer heartbeat: emit DeviceOffline(X)
```
This is natural in Flink `KeyedProcessFunction` and Kafka Streams punctuators.

---

## 15. Scaling & Performance

| Concern | Guidance |
|---|---|
| **Parallelism** | Match source partitions; Kafka Streams max = partitions; Flink operators can have different parallelism |
| **Key skew** | Hot keys overload one task → two-phase aggregation (pre-aggregate with salted keys, then merge), local/mini-batch aggregation (Flink SQL `table.optimizer.agg-phase-strategy`), split hot keys |
| Backpressure | Identify the slow operator (Flink UI backpressure/busy metrics); scale it, optimize, or async I/O for external calls |
| Serialization | Efficient formats (Avro/Protobuf), avoid generic Kryo fallback in Flink, reuse objects |
| State size | TTL, incremental aggregation, avoid storing raw events when sums suffice |
| Checkpoint tuning | Interval, incremental checkpoints, unaligned checkpoints under backpressure, local recovery |
| Network | Minimize shuffles (keyBy only when needed), operator chaining |
| External I/O | Async I/O with bounded capacity; batching sinks; idempotent writes |
| Rescaling | Flink: savepoint → restart with new parallelism (or reactive mode/autoscaler); Kafka Streams: add instances (≤ partitions) |
| Latency vs throughput | Buffer timeouts/batching (Flink `execution.buffer-timeout`), mini-batching in SQL, Kafka producer `linger.ms` |

### Capacity sketch
```
Input: 500K events/s, 1 KB each → 500 MB/s
Kafka: 64 partitions → ~7.8K events/s per partition
Flink: source parallelism 64; aggregation per user (10M active users × 200 B state ≈ 2 GB, RocksDB)
Windows: 1-min tumbling, 30 s out-of-orderness, 5 min allowed lateness → state for ~7 windows per key worst case
Checkpoint every 60 s, incremental to S3/Blob
Sink: upserts to Pinot/ClickHouse + compacted Kafka topic for downstream services
```

---

## 16. Operations & Observability

| Metric | Why |
|---|---|
| **Consumer lag** (records and **time lag**) | Is the job keeping up? |
| **Watermark lag** (now − current watermark) | Event-time progress; stuck watermarks (idle partitions) stop windows |
| Late events dropped / side-output volume | Tune out-of-orderness and lateness |
| **Checkpoint duration, size, failures** | Health of fault tolerance; long checkpoints → slow recovery |
| Backpressure / busy time per operator | Bottleneck detection |
| Throughput (records in/out per second) | Capacity |
| State size per operator | Growth, TTL effectiveness |
| Restart count / time since last restart | Stability |
| End-to-end latency (event time → sink time) | SLO |
| Sink errors and retries | Downstream health |

### Operational practices
- **Savepoint before every upgrade**; test state compatibility (operator UIDs must be stable — set explicit `uid()` on stateful operators in Flink).
- Blue/green job deployments for logic changes that require reprocessing.
- Schema registry with compatibility checks for input/output topics.
- Dead-letter topics for poison records (deserialization failures shouldn't crash the job).
- Unit tests with test harnesses (Flink `MiniCluster`/operator test harness, Kafka Streams `TopologyTestDriver`), including out-of-order and late event scenarios.
- Alert on stalled watermarks and growing lag.

---

## 17. Worked Examples

### A. Real-time card fraud detection
```
Kafka topics: card-transactions (key = cardId), card-profiles (CDC, compacted), fraud-rules (broadcast)

Flink job:
  source(transactions) with event-time WM (bounded 10 s, idleness 1 min)
  ├─ enrich: stream–table join with card profile (state from CDC topic)
  ├─ broadcast rules (thresholds per merchant category) → dynamic evaluation without redeploy
  ├─ keyed state per card: last location + time → "impossible travel" check
  │     (distance / time > 900 km/h → flag)
  ├─ sliding window 10 min / slide 1 min: count & sum per card → velocity rule
  ├─ CEP: 3 declines followed by approval within 5 min
  └─ score → sink:
        fraud-alerts topic (exactly-once, transactional) → case management service (idempotent by alertId)
        features → online feature store (Redis) for ML model
Latency target: < 1–2 s from transaction to decision (synchronous authorization path may instead
call a low-latency scoring service that reads features maintained by this job)
```

### B. Patient vitals monitoring (healthcare)
```
Bedside devices → IoT gateway (MQTT) → Event Hubs/Kafka (key = patientId)
Stream job (Flink / Azure Stream Analytics):
  - event time from device timestamp; WM 15 s; idleness for disconnected devices
  - per-patient keyed state: rolling 5-min averages (sliding windows), NEWS-style early warning score
  - alert only if abnormal for ≥ 2 consecutive windows (debounce), resolve with hysteresis
  - timers: "no data for 2 min" → device disconnected alert
  - late/out-of-order readings → corrections for charts, not re-alerts
Sinks: alerts topic → clinician notification service (idempotent, audited);
       time-series store (ADX/TimescaleDB) for charts; lakehouse for research (de-identified)
Compliance: PHI minimization in events, encryption, audit, retention policies
```

### C. Real-time product analytics dashboard
```
Clickstream → Kafka → Flink SQL:
  sessionization (session windows, 30-min gap), funnel steps per session,
  1-min tumbling aggregates per page/country, HLL unique users
→ Apache Pinot / ClickHouse (upsert by window) → dashboard queries < 1 s
Backfills: rerun job from Iceberg tables or Kafka tiered storage into new tables, then switch
```

---

## 18. Interview Usage

### Phrases to have ready
- "I'd use event time, because processing time gives wrong results whenever events are delayed, buffered or replayed."
- "Watermarks estimate event-time progress: once the watermark passes a window's end, the window fires. The out-of-orderness bound trades latency for completeness."
- "One idle partition can stall the watermark, so I'd configure idleness detection."
- "Late events within the allowed lateness update results; later ones go to a side output for reconciliation, so sinks must be idempotent upserts keyed by key and window."
- "State is partitioned by key and checkpointed with barrier-based snapshots, so after a failure the job restores state and rewinds Kafka offsets: exactly-once for state."
- "End-to-end exactly-once needs transactional or idempotent sinks; external side effects must be idempotent."
- "Kafka Streams is a library embedded in services and limited to Kafka; Flink is a cluster engine with richer event-time handling, connectors and large state."
- "For hot keys I'd pre-aggregate with salted keys and merge in a second stage."
- "Timers per key make absence detection easy, like flagging a device with no heartbeat for five minutes."

---

## 19. Practice Questions (with short answers)

**Q1. Event time vs processing time — when does it matter?**
Whenever events can be delayed, reordered, buffered (mobile/IoT) or replayed. Event time gives correct, reproducible results; processing time is simpler but results depend on when data arrives.

**Q2. What is a watermark?**
A marker asserting that no events with timestamps ≤ W are expected anymore; it drives when event-time windows and timers fire. Typically max event time seen minus an out-of-orderness bound.

**Q3. How do you handle late data?**
Allowed lateness to update results (with upsert sinks), side outputs for too-late events, periodic batch reconciliation; tune the watermark bound using measured lateness.

**Q4. Tumbling vs hopping vs session windows?**
Tumbling: fixed, non-overlapping (per-minute counts). Hopping: fixed size, overlapping with a slide (moving averages). Session: dynamic per key, closed by an inactivity gap (user sessions).

**Q5. Why might a Flink job's windows never fire?**
The watermark isn't advancing: an idle or empty partition holds the minimum watermark back, timestamps are missing/wrong, or a source is stuck. Use idleness detection and check timestamp assignment.

**Q6. How does Flink achieve exactly-once state?**
Checkpoint barriers flow through the dataflow; operators snapshot state when barriers arrive; completed checkpoints include source offsets; on failure, state is restored and sources rewound.

**Q7. How do you get end-to-end exactly-once into an external database?**
Idempotent upserts with deterministic keys (e.g., key + window start), or a transactional sink coordinated with checkpoints (two-phase commit). Avoid non-idempotent side effects inside operators.

**Q8. Kafka Streams or Flink?**
Kafka Streams for Kafka-in/Kafka-out processing embedded in microservices with moderate state and simpler time handling; Flink for large-scale event-time analytics, many connectors, large state, CEP and SQL.

**Q9. How do you join a stream of orders with customer data?**
Stream–table join: materialize customer data as a table from a compacted/CDC topic (KTable/Flink state), co-partitioned by customer ID, or a GlobalKTable/broadcast for small data; use temporal joins if the value must be as of the order time.

**Q10. What causes state to grow unbounded and how do you prevent it?**
Unwindowed joins, dedupe sets without TTL, keys with unbounded cardinality, long allowed lateness. Use windows, state TTL, incremental aggregation and bounded lateness.

**Q11. How do you handle a hot key in a streaming aggregation?**
Two-phase aggregation: add a random salt to the key, pre-aggregate in parallel, then remove the salt and merge; or local mini-batch pre-aggregation before the shuffle.

**Q12. Lambda vs Kappa architecture?**
Lambda: separate batch and speed layers (two codebases). Kappa: a single streaming pipeline over a replayable log; reprocess by replaying into a new job version. Kappa is the common modern choice.

**Q13. How would you detect that a device stopped sending data?**
Keyed state with event-time (or processing-time) timers per device, re-registered on each event; when the timer fires without newer events, emit an offline alert.

**Q14. How do you upgrade a stateful streaming job safely?**
Take a savepoint, ensure stable operator UIDs and compatible state schemas, deploy the new version from the savepoint (or blue/green with replay for incompatible logic), monitor lag and watermarks.

**Q15. What metrics show a streaming job is unhealthy?**
Growing consumer/time lag, stalled watermark, increasing checkpoint duration or failures, sustained backpressure, rising late-event drops, frequent restarts.

---

## 20. One-Page Cheat Sheet

```
Batch = bounded; streaming = unbounded, continuous, out-of-order; batch ⊂ streaming (Dataflow/Beam model)
Use cases: real-time analytics, fraud, alerting, streaming ETL, CEP, materialized views, ML features, CDC
Lambda (batch + speed layers) vs Kappa (one streaming pipeline over replayable log) → Kappa + lakehouse
Stream/table duality: changelog ⇄ table (KTable, compacted topics)
Stateless (map/filter) vs stateful (aggregate/window/join/dedupe/CEP); keyBy shuffles by key
Time: EVENT time (correct, needs watermarks) vs processing time (simple, wrong under delay) vs ingestion
Windows: tumbling, hopping/sliding, session (gap), global, count; incremental aggregation
WATERMARK = "no events ≤ W expected"; bounded out-of-orderness (max ts − delay); min across inputs;
           idle sources stall it → withIdleness; watermark alignment for skewed sources
Late data: drop | allowed lateness (updates) | side output | batch reconciliation
Triggers: on watermark, early (speculative), late; accumulation: discarding / accumulating / retracting
Dataflow questions: what, where (event time), when (processing time), how (refinements)
Sinks: idempotent upserts keyed by (key, window) or transactional
State: keyed, operator, broadcast; backends heap / RocksDB / disaggregated (Flink 2.0 ForSt); TTL; schema evolution
Fault tolerance: Chandy–Lamport checkpoints (barriers, aligned/unaligned, incremental), savepoints;
                 exactly-once state; end-to-end EOS needs transactional (2PC) or idempotent sinks
Kafka Streams: library; KStream/KTable/GlobalKTable; RocksDB + changelog topics; repartition topics;
               co-partitioning; standby replicas; interactive queries; grace + suppress; exactly_once_v2
Flink: JobManager/TaskManagers, slots, parallelism, key groups (maxParallelism), credit-based backpressure,
       SQL (TUMBLE/HOP/CUMULATE/SESSION TVFs), DataStream, ProcessFunction timers, CEP, async I/O
Joins: stream–stream (windowed/interval), stream–table (enrichment), temporal (as-of), table–table, FK, lookup
Patterns: dedupe (state + TTL), enrichment, top-K (CMS), distinct (HLL), percentiles (t-digest),
          sessionization, dynamic rules (broadcast), timers for absence detection, alert hysteresis
Scale: partitions = parallelism, salt hot keys (two-phase agg), async I/O, avoid shuffles, tune checkpoints
Observe: lag (records/time), watermark lag, late drops, checkpoint duration/failures, backpressure, state size
Engines: Flink, Kafka Streams, Spark Structured Streaming, Beam/Dataflow, ksqlDB, Azure Stream Analytics,
         Managed Flink (AWS/Confluent), RisingWave/Materialize; sinks: Pinot, Druid, ClickHouse, Iceberg/Paimon
```

---

### Suggested next topics (in order)
1. Storage engines & database internals (B-trees vs LSM-trees, WAL, MVCC, indexing)
2. Data modeling for NoSQL (DynamoDB/Cosmos DB/Cassandra access-pattern design)
3. Observability (OpenTelemetry, metrics, logs, traces, SLOs)
4. Data platforms (lakehouse, Iceberg/Delta, warehouses, OLAP engines)
5. Classic system design walkthroughs (ad click aggregation, metrics monitoring system, fraud detection)
