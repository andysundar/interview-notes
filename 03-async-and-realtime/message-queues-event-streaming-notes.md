# Message Queues & Event Streaming: System Design Notes

> Goal: know when and why to use asynchronous messaging, the difference between queues and logs, how Kafka, RabbitMQ and SQS work internally, how to reason about delivery semantics (at-most-once, at-least-once, exactly-once), ordering, retries and dead letters, and how to apply messaging patterns (outbox, sagas, event sourcing, CQRS) in designs.
>
> Progression: **Why Async → Core Concepts (queue vs pub/sub vs log) → Delivery Semantics → Ordering → Kafka Deep Dive → RabbitMQ Deep Dive → SQS/SNS Deep Dive → Other Systems (Azure, GCP, Pulsar, NATS, Kinesis) → Comparison & Selection → Reliability Patterns (outbox, inbox, idempotency, DLQ, retries) → Messaging Patterns (fan-out, sagas, event sourcing, CQRS, request-reply) → Schemas & Evolution → Backpressure & Scaling → Observability → Interview Q&A**
>
> Related notes: `resilience-patterns-system-design-notes.md` (retries, idempotency, backpressure), `caching-strategies-system-design-notes.md` (CDC invalidation, Redis Streams), `realtime-communication-system-design-notes.md` (pub/sub backplane), `api-gateway-rate-limiting-api-design-notes.md` (webhooks, async APIs).

---

## 1. Why Asynchronous Messaging?

### Synchronous vs asynchronous
```
Synchronous:  Order Service ──HTTP──► Email Service    (order waits; email down = order fails)
Asynchronous: Order Service ──► [Queue/Topic] ──► Email Service (order completes; email processed later)
```

| Benefit | Explanation |
|---|---|
| **Decoupling (time)** | Producer and consumer don't need to be up at the same time |
| **Decoupling (space)** | Producer doesn't know who/how many consumers exist (pub/sub) |
| **Load leveling** | Queue absorbs spikes; consumers process at a steady rate (protects databases, third-party APIs) |
| **Scalability** | Add consumers to increase throughput (competing consumers) |
| **Resilience** | Consumer failures don't fail the producer; messages wait and are retried |
| **Fan-out** | One event → many independent consumers (email, analytics, search indexing, audit) |
| **Lower user-facing latency** | Do slow work (video transcoding, PDF generation, ML inference) in the background |
| **Event history / replay** | Logs (Kafka) allow reprocessing, new consumers reading history, audit trails |
| **Integration** | Connect heterogeneous systems (legacy, partners, HL7 interfaces in healthcare) |

### Costs
| Cost | Explanation |
|---|---|
| **Eventual consistency** | Results aren't immediate; UI and APIs must handle "pending" states |
| Complexity | Brokers to operate, retries, duplicates, ordering, DLQs, schema evolution |
| Debugging | Flows span multiple services and time; need tracing and correlation IDs |
| Duplicates and out-of-order delivery | Consumers must be idempotent and order-aware |
| Harder error handling | No direct response to the producer when processing fails |

### When to use messaging
- Work that doesn't need to finish before responding to the user.
- Spiky traffic in front of a constrained resource.
- Multiple consumers of the same event.
- Integrating services owned by different teams with independent release cycles.
- Streaming data (clickstreams, IoT telemetry, logs, CDC) for analytics and real-time processing.

**Don't use it** when the caller genuinely needs the result immediately (e.g., authorization decision, price quote), or when a simple synchronous call is enough.

---

## 2. Core Concepts

### Messages vs events vs commands
| Type | Meaning | Example | Consumers |
|---|---|---|---|
| **Command** | "Do this" — directed at one handler, may be rejected | `ChargePayment`, `SendEmail` | Exactly one logical handler |
| **Event** | "This happened" — immutable fact, past tense | `OrderPlaced`, `PatientAdmitted` | Zero or many subscribers |
| Query / request-reply | "Tell me" | `GetCreditScore` | One responder |
| Document/message | Data transfer | A full order snapshot | Varies |

### Messaging models
| Model | Behavior | Examples |
|---|---|---|
| **Point-to-point queue** (work queue) | Each message consumed by **one** consumer; deleted after acknowledgment | SQS, RabbitMQ queues, Azure Service Bus queues |
| **Publish/subscribe** | Each subscriber gets its **own copy** | SNS, RabbitMQ fanout/topic exchanges, Service Bus topics, Google Pub/Sub |
| **Log / stream** | Append-only, ordered, **retained** log; consumers track their own **offset**; many consumer groups read independently; replayable | **Kafka**, Kinesis, Azure Event Hubs, Pulsar, Redis Streams, Redpanda |

### Queue vs log (key distinction)
| Aspect | Traditional queue (RabbitMQ, SQS) | Log (Kafka) |
|---|---|---|
| Message lifetime | Deleted when acknowledged | **Retained** for time/size (days, forever with compaction/tiered storage) |
| Consumer position | Broker tracks per-message state | **Consumer tracks offset** |
| Replay | No (once consumed, gone) | **Yes** — rewind offsets |
| Multiple consumers | Needs pub/sub fan-out to separate queues | Many consumer groups read the same log independently |
| Parallelism | Any number of competing consumers per queue | **Bounded by partitions** per consumer group |
| Ordering | Usually per queue (weak with competing consumers) | **Strict per partition** |
| Per-message features | Priorities, TTL, delays, routing, per-message ack/nack | Limited (by design, for throughput) |
| Throughput | High | **Very high** (sequential disk I/O, batching, zero-copy) |
| Best for | Task distribution, work queues, RPC-ish workflows | Event streaming, analytics pipelines, event sourcing, CDC, multi-consumer integration |

---

## 3. Delivery Semantics

### Definitions
| Semantics | Meaning | How it happens |
|---|---|---|
| **At-most-once** | Delivered 0 or 1 times — may be lost, never duplicated | Ack/commit **before** processing; or fire-and-forget producers |
| **At-least-once** | Delivered 1 or more times — never lost, may duplicate | Ack/commit **after** processing; producer retries on failure |
| **Exactly-once** | Effect happens once | Only achievable within boundaries (transactions within one system) or as **at-least-once + idempotent processing** ("effectively once") |

### Where duplicates come from
```
Producer side:  send → broker stores → ack lost on network → producer retries → duplicate
Consumer side:  process message → crash before ack/commit → redelivered → processed twice
Broker side:    visibility timeout expires while still processing → another consumer gets it
```

### Where losses come from
- Producer doesn't wait for acknowledgment (fire-and-forget, `acks=0`).
- Broker acknowledges before replicating, then the leader dies (`acks=1` in Kafka).
- Consumer acks/commits before processing, then crashes.
- Messages expire (TTL/retention) before being consumed.
- Messages sent to a queue with no binding/subscriber (RabbitMQ unroutable messages without mandatory flag/alternate exchange).

### The practical answer
**Design for at-least-once delivery + idempotent consumers.** "Exactly-once" across arbitrary systems (broker + your database + external APIs) is not generally achievable; within Kafka (read-process-write to Kafka) it is, via transactions.

### Exactly-once in Kafka (EOS)
| Feature | What it does |
|---|---|
| **Idempotent producer** (`enable.idempotence=true`, default in modern clients) | Producer ID + sequence numbers per partition → broker discards duplicate retries; preserves order with retries |
| **Transactions** (`transactional.id`) | Atomically write to multiple partitions **and** commit consumer offsets → read-process-write pipelines are exactly-once |
| `isolation.level=read_committed` | Consumers only see committed transactional messages |
| Kafka Streams `processing.guarantee=exactly_once_v2` | EOS for stream processing apps |
**Limits:** EOS covers Kafka → Kafka. Side effects to external systems (DB writes, emails, payments) still need idempotency or the outbox/inbox patterns.

---

## 4. Ordering

### Ordering guarantees by system
| System | Guarantee |
|---|---|
| Kafka | **Strict order within a partition**; none across partitions |
| Kinesis / Event Hubs | Per shard / partition |
| RabbitMQ | FIFO per queue for a single consumer; with multiple consumers or requeues, effective order breaks; single active consumer / consistent hash exchange help |
| SQS Standard | **Best-effort** ordering (no guarantee) |
| SQS FIFO | Strict order **per message group ID** |
| Azure Service Bus | Ordering via **sessions** (session ID) |
| Google Pub/Sub | Ordering keys (opt-in) |

### Designing for order
- You rarely need **global** order — you need order **per entity** (per order, per account, per patient, per device).
- Use the entity ID as the **partition key / message group ID / session ID** → all events for that entity go to the same partition and are processed sequentially.
- Parallelism comes from many different keys across partitions.

### Things that break ordering
| Cause | Mitigation |
|---|---|
| Multiple partitions for the same entity (wrong key) | Consistent partition key |
| Producer retries reordering batches | Kafka idempotent producer (preserves order with up to 5 in-flight requests) |
| Parallel processing within a consumer | Process per-key sequentially (key-based worker pools) |
| Retries via separate retry queue | Out-of-order processing for that key → use per-key blocking retries or version checks |
| Repartitioning (adding partitions) | Key → partition mapping changes; plan partitions upfront |
| Consumer rebalance mid-processing | Commit carefully; idempotent handlers |

### Handling out-of-order events anyway
- Include **version / sequence numbers** in events; consumers ignore stale events (`if event.version <= stored.version: skip`).
- Event timestamps are unreliable across producers (clock skew); prefer sequence numbers from the source of truth.
- Design commutative operations where possible.

---

## 5. Apache Kafka Deep Dive

### 5.1 Architecture
```
Producers ──► Topic "orders" (partitions spread across brokers, replicated)
                ├─ Partition 0: [0][1][2][3][4][5]...  leader: broker 1, followers: 2, 3
                ├─ Partition 1: [0][1][2][3]...        leader: broker 2, followers: 3, 1
                └─ Partition 2: [0][1][2][3][4]...     leader: broker 3, followers: 1, 2
                          │
Consumer group "billing":  C1 ← P0, P1     C2 ← P2
Consumer group "search":   C1 ← P0         C2 ← P1    C3 ← P2      (independent offsets)
```

| Concept | Meaning |
|---|---|
| **Broker** | Kafka server storing partitions |
| **Topic** | Named stream of records |
| **Partition** | Ordered, append-only log; unit of parallelism, ordering and replication |
| **Offset** | Position of a record in a partition |
| **Record** | Key, value, headers, timestamp |
| **Producer** | Writes records; partitioner chooses partition (hash of key, or sticky/round-robin for null keys) |
| **Consumer group** | Set of consumers sharing work; **each partition assigned to exactly one consumer in the group** |
| **Replication factor (RF)** | Copies of each partition (typically 3) |
| **Leader / followers** | Leader handles reads/writes; followers replicate |
| **ISR (in-sync replicas)** | Followers caught up with the leader |
| **Controller / KRaft** | Metadata management via Kafka's own Raft quorum — **ZooKeeper removed in Kafka 4.0** (2025) |

### 5.2 Why Kafka is fast
- **Sequential disk writes** (append-only) and reads; relies on OS **page cache**.
- **Batching** and **compression** (lz4, zstd, snappy) at the producer.
- **Zero-copy** transfer (`sendfile`) from page cache to network for consumers.
- Partitions spread load across brokers and disks.
- Consumers pull in batches; broker is relatively "dumb" (no per-message state).

### 5.3 Durability settings (producer + topic)
| Setting | Recommended for durability | Meaning |
|---|---|---|
| `acks` | **`all`** | Leader waits for all in-sync replicas to persist |
| `min.insync.replicas` (topic/broker) | **2** (with RF=3) | Write fails if fewer than 2 replicas in sync → tolerates 1 broker loss without data loss |
| `replication.factor` | **3** | Survive broker failure; spread across racks/AZs (`broker.rack`) |
| `enable.idempotence` | true | No duplicates from retries, ordering preserved |
| `retries`, `delivery.timeout.ms` | High retries, bounded by delivery timeout | Retry transient failures |
| `unclean.leader.election.enable` | **false** | Never elect an out-of-sync replica as leader (would lose data) |
Trade-off: `acks=all` adds latency (waits for replication); `acks=1` faster but can lose acknowledged writes on leader failure; `acks=0` fire-and-forget.

### 5.4 Consumers & offsets
```
poll() → batch of records → process → commit offsets (stored in internal topic __consumer_offsets)
```
| Commit strategy | Semantics |
|---|---|
| Auto-commit (periodic) | Can commit before processing finishes → **possible loss**, or duplicates on crash |
| Commit **after** processing (manual) | **At-least-once** (duplicates on crash between process and commit) |
| Commit before processing | At-most-once |
| Transactional (offsets in the producer transaction) | Exactly-once for Kafka → Kafka |
| Store offsets in your DB in the same transaction as results | Exactly-once effects into that DB |

Important consumer settings: `max.poll.records`, **`max.poll.interval.ms`** (if processing a batch takes longer, the consumer is considered dead → rebalance → duplicates), `session.timeout.ms`, `auto.offset.reset` (`earliest`/`latest` for new groups).

### 5.5 Rebalancing
- When consumers join/leave/crash or partitions change, the group **rebalances** partition assignments.
- Old "eager" protocol: stop-the-world (all consumers revoke all partitions).
- **Cooperative incremental rebalancing** (`CooperativeStickyAssignor`) and the newer consumer group protocol (KIP-848, broker-driven) minimize disruption.
- **Static membership** (`group.instance.id`) avoids rebalances on quick restarts (rolling deploys).
- Rebalances cause pauses and duplicate processing → keep processing fast, commit frequently, handle revocation callbacks.

### 5.6 Partitions: how many?
| Consideration | Guidance |
|---|---|
| Max consumer parallelism per group | = number of partitions (extra consumers sit idle) |
| Throughput target | partitions ≥ max(target throughput / per-partition producer throughput, target / per-partition consumer throughput) |
| Ordering | Per key → choose key with enough cardinality to spread load |
| Hot partitions | Skewed keys (one big tenant) → key salting, sub-keys, or dedicated topics |
| Too many partitions | More metadata, open files, longer leader elections/recovery, end-to-end latency; KRaft scales much better than ZooKeeper but still be deliberate |
| Changing later | Adding partitions **remaps keys** (breaks per-key order for existing keys); you can't reduce partitions → plan ahead (e.g., 12–48 for a busy topic), over-provision moderately |

### 5.7 Retention & compaction
| Policy | Behavior | Use |
|---|---|---|
| **Delete** (time/size) | Remove segments older than `retention.ms` / beyond `retention.bytes` | Event streams (e.g., 7 days) |
| **Compact** | Keep at least the **latest value per key**; tombstones (null value) delete keys | Changelogs, current state (user profiles, config), Kafka Streams state, CDC tables |
| Compact + delete | Both | Bounded changelogs |
| **Tiered storage** (KIP-405) | Old segments offloaded to object storage (S3/Blob) | Long retention cheaply, faster broker recovery |

### 5.8 Kafka ecosystem
| Component | Purpose |
|---|---|
| **Kafka Connect** | Source/sink connectors (databases, S3, Elasticsearch, Snowflake) without custom code |
| **Debezium** | CDC from database logs (Postgres, MySQL, SQL Server, Oracle, MongoDB) → Kafka |
| **Schema Registry** | Avro/Protobuf/JSON Schema with compatibility rules (Confluent, Apicurio, Azure Schema Registry, AWS Glue) |
| **Kafka Streams / ksqlDB** | Stream processing in JVM apps / SQL |
| **Apache Flink** | Stateful stream processing at scale (windows, joins, event time, exactly-once checkpoints) |
| MirrorMaker 2 / Cluster Linking | Cross-cluster/region replication |
| Managed | Confluent Cloud, **AWS MSK** (incl. Serverless), **Azure Event Hubs (Kafka API)**, Aiven, **Redpanda** (Kafka-compatible C++ implementation), WarpStream-style object-storage-native Kafka |
| Queue semantics | **Share groups / "Queues for Kafka" (KIP-932)**: cooperative consumption with per-message acks beyond partition limits — introduced in Kafka 4.x (check current maturity) |

### 5.9 Kafka limitations
- No per-message acknowledgment/redelivery (in classic consumer groups) — a failing message blocks its partition unless you skip/route it to a DLQ topic.
- No built-in delayed messages, priorities or message TTL per message.
- Consumer parallelism capped by partitions.
- Operational complexity (if self-managed): partition planning, rebalancing, broker sizing, upgrades.
- Not a request/response system.

---

## 6. RabbitMQ Deep Dive

### 6.1 Model (AMQP 0-9-1)
```
Producer ──► Exchange ──(bindings with routing keys/patterns)──► Queue(s) ──► Consumers
```
| Exchange type | Routing |
|---|---|
| **Direct** | Exact routing key match (`payment.failed` → queue bound with `payment.failed`) |
| **Topic** | Pattern match with wildcards (`orders.*.created`, `orders.#`) |
| **Fanout** | Broadcast to all bound queues (ignores key) |
| Headers | Match on message headers |
| Default exchange | Routes by queue name |
| Consistent hash (plugin) | Distribute by hash of key → per-key ordering across queues |

### 6.2 Delivery & acknowledgments
| Mechanism | Purpose |
|---|---|
| **Consumer acks** (`basic.ack`, `basic.nack`/`reject` with requeue or not) | At-least-once; unacked messages redelivered if the consumer's channel/connection dies |
| **Prefetch (QoS)** (`basic.qos prefetch_count`) | Limits unacked messages per consumer → backpressure and fair dispatch (e.g., 10–100) |
| **Publisher confirms** | Broker confirms persistence → producer-side at-least-once |
| Persistent messages + durable queues | Survive broker restarts |
| Mandatory flag / alternate exchange | Handle unroutable messages |
| **Dead letter exchange (DLX)** | Rejected (no requeue), expired (TTL) or overflowed messages routed to a DLX → DLQ |
| Message/queue TTL | Expire messages |
| Priority queues | Per-message priorities (with cost) |
| **Delayed messages** | Via delayed-message plugin or TTL + DLX trick |
| Single active consumer | Only one consumer processes a queue at a time (ordering + failover) |

### 6.3 Queue types (RabbitMQ 3.8+ / 4.x)
| Type | Description |
|---|---|
| Classic queues | Single node; classic **mirrored** queues were deprecated and **removed in RabbitMQ 4.0** |
| **Quorum queues** | Replicated via **Raft** across nodes — the recommended durable, highly available queue type; poison message handling (delivery limit) |
| **Streams** | Append-only, replayable log inside RabbitMQ (Kafka-like semantics: offsets, retention, many consumers) |

### 6.4 Strengths & weaknesses
| Strengths | Weaknesses |
|---|---|
| **Flexible routing** (topic/headers exchanges) | Lower throughput than Kafka for massive streams |
| Per-message acks, DLX, TTL, priorities, delays | Queues should stay short — performance degrades with huge backlogs (memory pressure, flow control) |
| Multiple protocols: AMQP 0-9-1, **AMQP 1.0 (native in 4.0)**, MQTT, STOMP | Replay only with streams |
| Great for task queues, RPC-style workflows, complex routing | Clustering and partition handling require care |
| Mature, easy to start; management UI | Scaling single hot queues (one queue lives on one leader) |

Managed: Amazon MQ for RabbitMQ, CloudAMQP. .NET: RabbitMQ.Client, **MassTransit**, NServiceBus (abstractions with outbox, retries, sagas).

---

## 7. Amazon SQS & SNS Deep Dive

### 7.1 SQS Standard vs FIFO
| Aspect | **Standard** | **FIFO** |
|---|---|---|
| Throughput | Nearly unlimited | Limited per queue (higher with **high-throughput mode** and batching — check current limits) |
| Delivery | **At-least-once** (occasional duplicates) | **Exactly-once processing** within a **5-minute deduplication window** (dedup ID or content-based dedup) |
| Ordering | **Best-effort** | **Strict per `MessageGroupId`** |
| Use | Most workloads (idempotent consumers) | Order-sensitive workflows (per account/order) |

### 7.2 Key mechanics
| Concept | Detail |
|---|---|
| **Visibility timeout** | When a consumer receives a message, it's hidden for N seconds (default 30 s, max 12 h). If not deleted in time → becomes visible again → **redelivered** (duplicate risk). Set > max processing time; extend with `ChangeMessageVisibility` for long jobs |
| Delete = ack | Consumer must call `DeleteMessage` after successful processing |
| **Long polling** | `WaitTimeSeconds` up to 20 s → fewer empty responses, lower cost and latency |
| Batching | Send/receive/delete up to 10 messages per call → cost and throughput |
| Retention | Default 4 days, max 14 days |
| Message size | Historically 256 KB (recently increased — verify current max); larger payloads via **claim check** (store in S3, send reference) |
| Delay queues / message timers | Delay delivery up to 15 minutes |
| **Dead-letter queue (DLQ)** | `maxReceiveCount` (redrive policy) → after N failed receives, message moves to DLQ; **DLQ redrive** to move messages back after fixing bugs |
| Scaling consumers | Lambda event source mapping (auto-scales, batch processing, **partial batch failure** reporting), ECS/EKS consumers with queue-depth autoscaling (KEDA) |
| Pricing | Per request (batching reduces cost) |

### 7.3 SNS + SQS fan-out
```
Publisher ──► SNS topic "OrderPlaced"
                 ├──► SQS queue: billing-service
                 ├──► SQS queue: email-service
                 ├──► SQS queue: analytics (with subscription filter policy)
                 └──► Lambda / HTTP endpoint
```
- Each service gets its **own durable queue** (independent retries, DLQs, scaling).
- **Message filtering policies** on subscriptions (attributes or payload-based).
- SNS FIFO + SQS FIFO for ordered fan-out.
- **EventBridge**: event bus with content-based rules, schema registry, cross-account routing, archive & replay, SaaS integrations — higher-level alternative to SNS for event-driven architectures.

### 7.4 Strengths & weaknesses
| Strengths | Weaknesses |
|---|---|
| Fully managed, effectively infinite scale, no capacity planning | No replay (once deleted, gone) — use Kinesis/MSK/EventBridge archive for replay |
| Simple API, cheap at moderate volumes, integrates with Lambda | No complex routing (use SNS/EventBridge) |
| DLQs, delays, FIFO option | Standard: duplicates and no order |
| | Per-request pricing can add up at very high volumes |

---

## 8. Other Messaging Systems

| System | Type | Notes |
|---|---|---|
| **Azure Service Bus** | Enterprise broker (queues + topics/subscriptions) | Sessions (ordered per key), duplicate detection, scheduled messages, DLQ, transactions, peek-lock (similar to visibility timeout), AMQP 1.0 — good for business workflows; .NET-friendly |
| **Azure Event Hubs** | Partitioned log (Kafka-compatible endpoint) | High-throughput telemetry/event ingestion, Capture to storage, consumer groups, checkpoints |
| Azure Event Grid | Event routing (push-based, reactive) | Resource events, pub/sub with filtering, MQTT broker support |
| Azure Storage Queues | Simple queue | Cheap, basic |
| **Google Cloud Pub/Sub** | Global managed pub/sub | At-least-once (exactly-once delivery option), ordering keys, push/pull, seek/replay with retention, DLQ |
| **AWS Kinesis Data Streams** | Partitioned log (shards) | Real-time analytics on AWS, on-demand mode, integrates with Lambda/Firehose/Flink |
| **Apache Pulsar** | Log + queue unified | Compute (brokers) separated from storage (BookKeeper), multi-tenancy, geo-replication, tiered storage, shared/key-shared subscriptions (queue semantics on a log) |
| **NATS / JetStream** | Lightweight pub/sub + persistent streams | Very low latency, simple ops, subject-based routing, KV/object store; edge/IoT friendly |
| **Redis Streams** | Log in Redis | Consumer groups, acks (XACK), pending entries list, claim stuck messages; good for moderate volumes |
| ActiveMQ / Artemis | JMS broker | Java/enterprise legacy |
| IBM MQ | Enterprise broker | Banking/mainframe integration, strong transactional guarantees |
| MQTT brokers (EMQX, HiveMQ, Mosquitto, AWS IoT Core) | IoT pub/sub | Device telemetry |

---

## 9. Comparison & Selection

| Criterion | Kafka | RabbitMQ | SQS (+SNS) |
|---|---|---|---|
| Model | Partitioned log | Broker with exchanges & queues (+ streams) | Managed queue (+ pub/sub via SNS) |
| Throughput | **Very high** (millions msg/s per cluster) | High (tens–hundreds of thousands/s) | Very high (managed, Standard) |
| Latency | Low ms (batching trade-offs) | **Sub-ms to ms** | Tens of ms |
| Retention & replay | ✅ Days → forever | Streams only | ❌ (max 14 days, no replay) |
| Ordering | Per partition | Per queue (single consumer) | FIFO per group |
| Per-message ack/retry/DLQ | Manual patterns (retry/DLQ topics) | ✅ Native (DLX) | ✅ Native (redrive) |
| Routing | By topic/partition key | **Rich** (topic/headers exchanges) | Via SNS filters / EventBridge rules |
| Delays / priorities | ❌ | ✅ (plugin/TTL; priorities) | Delays ✅ (≤ 15 min), no priorities |
| Consumer scaling | Bounded by partitions | Any number of consumers | Any number of consumers |
| Ops burden | High self-managed; moderate managed (MSK, Confluent) | Moderate | **None** |
| Best for | Event streaming, CDC, analytics, event sourcing, many consumers, replay | Task queues, complex routing, RPC, per-message workflows | Simple, reliable decoupling on AWS, serverless pipelines |

### Selection guide
| Need | Choose |
|---|---|
| Event backbone, multiple teams consuming the same events, replay, analytics/stream processing | **Kafka** (or Event Hubs/Kinesis/Pulsar/Redpanda) |
| Background jobs / task queue with retries, delays, priorities | **RabbitMQ**, SQS, Azure Service Bus |
| Complex routing rules between services | RabbitMQ (topic exchanges), EventBridge |
| Serverless on AWS, minimal ops | **SQS + SNS / EventBridge** |
| Enterprise workflows on Azure (.NET) | **Azure Service Bus** (sessions, transactions, scheduled messages) |
| IoT devices | MQTT broker → Kafka/Event Hubs for processing |
| Very low-latency internal pub/sub | NATS |
| Already running Redis, moderate volume | Redis Streams |

---

## 10. Reliability Patterns

### 10.1 The dual-write problem
```
BEGIN; INSERT order; COMMIT;     ✔
publish("OrderPlaced")           ✘ (crash / broker down)   → DB has order, no event
—or—
publish first, then DB write fails → event for an order that doesn't exist
```
You can't atomically write to a database and a broker without distributed transactions (2PC/XA — rarely available/desirable).

### 10.2 Transactional outbox
```
BEGIN;
  INSERT INTO orders (...);
  INSERT INTO outbox (id, aggregate_id, type, payload, created_at);   -- same transaction
COMMIT;

Relay (poller or CDC) reads outbox → publishes to broker → marks sent (or deletes)
```
| Relay option | Notes |
|---|---|
| **Polling publisher** | Background job queries unsent outbox rows; simple; adds DB load/latency |
| **CDC (Debezium outbox router)** | Reads DB transaction log → publishes; low latency, no polling load |
| Frameworks | MassTransit / NServiceBus outbox (.NET), Spring Modulith/Eventuate (Java) |
Guarantees **at-least-once** publishing (relay may publish twice after a crash) → consumers must be idempotent. Preserve per-aggregate order by publishing in outbox order with the aggregate ID as key.

### 10.3 Inbox / idempotent consumer
```
BEGIN;
  INSERT INTO processed_messages (message_id) -- unique constraint; conflict → duplicate → skip
  apply business changes
COMMIT;
then ack/commit offset
```
- Dedupe by message/event ID (store for a retention period ≥ redelivery window).
- Or make the business operation naturally idempotent (upserts, conditional updates with versions).

### 10.4 Retries and dead-letter queues
| Failure type | Handling |
|---|---|
| **Transient** (timeout, dependency down) | Retry with exponential backoff + jitter |
| **Permanent / poison message** (bad schema, invalid data, bug) | Don't retry forever → move to **DLQ** after N attempts, alert, inspect, fix, **redrive** |

#### Retry approaches per system
| System | Mechanism |
|---|---|
| SQS | Visibility timeout + `maxReceiveCount` → DLQ; Lambda partial batch failures |
| RabbitMQ | nack without requeue → DLX; delayed retry queues (TTL + DLX back to main queue) with increasing delays; quorum queue delivery limits |
| Kafka | **Retry topics** (`orders.retry.1m`, `orders.retry.10m`) + **DLT** (dead-letter topic); Spring Kafka `@RetryableTopic`; or pause partition and retry in place (blocking — preserves order, stalls partition) |
| Azure Service Bus | MaxDeliveryCount → built-in DLQ; scheduled re-enqueue for delayed retries |

#### Ordering vs retries trade-off (Kafka)
- **Non-blocking retries** (retry topics): partition keeps flowing, but the failed message is processed **out of order** relative to later messages with the same key.
- **Blocking retries**: preserve order, but one bad message stalls the partition (head-of-line blocking).
- Middle ground: park subsequent messages **for the same key** while keeping other keys flowing (more complex).

#### DLQ hygiene
- Include failure metadata (exception, attempt count, original topic/offset, timestamps) in headers.
- Monitor DLQ depth and alert; owners must triage.
- Tooling for replay/redrive after fixes; ensure replay is idempotent.
- Don't let DLQs become graveyards.

### 10.5 Claim check
Large payloads (images, documents, HL7 batches): store in object storage (S3/Blob), send a reference + metadata in the message. Keeps brokers fast; secure the referenced object (short-lived signed URLs / IAM).

---

## 11. Messaging Patterns

### 11.1 Competing consumers (work queue)
Many consumers read from one queue; each message handled by one consumer → horizontal scaling of background work. Autoscale on **queue depth / age of oldest message** (KEDA, Lambda, HPA with external metrics).

### 11.2 Publish/subscribe fan-out
One event → multiple independent consumers (each with its own queue/consumer group). Adding a new consumer requires **no change** to the producer.

### 11.3 Event notification vs event-carried state transfer
| Style | Payload | Pros | Cons |
|---|---|---|---|
| **Event notification** (thin) | `{type: OrderPlaced, orderId}` | Small, no stale data concerns | Consumers call back for details → coupling and load |
| **Event-carried state transfer** (fat) | Full order snapshot | Consumers autonomous (local copies), no callbacks | Larger messages, schema coupling, sensitive data spread |
| Delta events | Changed fields | Compact | Consumers need prior state |

### 11.4 Sagas (distributed transactions without 2PC)
A business transaction spanning services is split into **local transactions**, each publishing an event/command; failures trigger **compensating actions**.
```
Order saga:
  1. Order Service: create order (PENDING)          → OrderCreated
  2. Payment Service: charge card                   → PaymentCompleted | PaymentFailed
  3. Inventory Service: reserve stock               → StockReserved | StockUnavailable
  4. Order Service: mark CONFIRMED
Compensation if step 3 fails: refund payment → cancel order
```
| Style | How | Pros | Cons |
|---|---|---|---|
| **Choreography** | Services react to each other's events | Decentralized, simple for short flows | Hard to see/trace the overall flow; cyclic dependencies |
| **Orchestration** | A saga orchestrator (state machine) sends commands and tracks state | Explicit flow, easier monitoring and changes | Orchestrator becomes a central component |
Tools: **Temporal**, AWS Step Functions, Azure Durable Functions, Camunda/Zeebe, MassTransit/NServiceBus sagas.
Design notes: compensations must be idempotent; some steps can't be undone (sent email) → order steps so irreversible actions happen last; handle timeouts; semantic locks (PENDING states).

### 11.5 Event sourcing
- Store **all state changes as an append-only sequence of events**; current state = fold/replay of events (with snapshots for speed).
- Pros: full audit trail (valuable in healthcare/finance), temporal queries, rebuild projections, natural event publishing.
- Cons: complexity, schema evolution of historical events, eventual consistency of read models, GDPR deletion challenges (crypto-shredding).
- Stores: EventStoreDB/Kurrent, Marten (Postgres, .NET), Axon; Kafka is often used as the distribution log, not usually as the primary event store for per-aggregate loading.

### 11.6 CQRS (Command Query Responsibility Segregation)
- Separate write model (commands, consistency) from read models (denormalized projections optimized for queries).
- Read models updated asynchronously from events (or CDC) → eventual consistency.
- Often combined with event sourcing but not required.

### 11.7 Change Data Capture (CDC)
- Stream database changes (from transaction logs) as events: Debezium, DynamoDB Streams, Cosmos DB change feed, SQL Server CDC, Postgres logical replication.
- Uses: outbox relay, cache invalidation, search indexing (Elasticsearch), data lakes/warehouses, microservice data replication, legacy modernization (strangler pattern).

### 11.8 Request-reply over messaging
- Request includes `reply-to` queue and `correlation-id`; responder publishes the response to the reply queue.
- Useful for long-running or decoupled interactions; adds latency vs HTTP/gRPC. RabbitMQ Direct Reply-to; Service Bus sessions for replies.

### 11.9 Priority and delayed processing
- Separate queues per priority (simplest, avoids starvation with weighted consumers) or broker priorities (RabbitMQ).
- Delayed jobs: SQS delays (≤ 15 min), Service Bus scheduled messages, RabbitMQ delayed exchange, Redis sorted sets, or workflow engines (Temporal timers) for long delays.

---

## 12. Schemas & Evolution

| Concern | Practice |
|---|---|
| Format | **Avro** (compact, schema evolution, popular with Kafka), **Protobuf** (compact, typed, cross-language), JSON (readable, larger, use JSON Schema) |
| **Schema registry** | Central schemas with compatibility enforcement at produce time |
| Compatibility modes | **Backward** (new consumers read old data), **Forward** (old consumers read new data), **Full** (both) |
| Safe changes | Add optional fields with defaults; don't remove required fields or change types |
| Event envelope | `eventId`, `eventType`, `eventVersion`, `occurredAt`, `source`, `correlationId`/`causationId`, `traceparent`, `subject/aggregateId`, `data` — **CloudEvents** standard |
| Versioning | New event type/version for breaking changes; upcasters for old events (event sourcing) |
| Contracts | Document with **AsyncAPI**; consumer-driven contract tests |
| Sensitive data | Minimize PII/PHI in events (IDs + fetch details with authorization), encrypt fields if needed, retention aligned with policy |

---

## 13. Backpressure, Scaling & Performance

### Consumer scaling
| System | Scale by |
|---|---|
| Kafka | Add consumers up to partition count; increase partitions (plan for key remapping); optimize per-consumer throughput (batching, async I/O, parallel per-key processing like Confluent Parallel Consumer) |
| SQS / RabbitMQ / Service Bus | Add consumers freely; tune prefetch/batch size; autoscale on backlog |

### Lag & backlog metrics
- **Kafka consumer lag** = latest offset − committed offset (per partition); also **time lag** (age of oldest unprocessed message) — more meaningful for SLOs.
- SQS: `ApproximateNumberOfMessagesVisible`, **`ApproximateAgeOfOldestMessage`**.
- Autoscale consumers on lag/age (KEDA scalers for Kafka, SQS, Service Bus, RabbitMQ).

### Backpressure
- Brokers buffer, but consumers should **pull at their own pace** (prefetch limits, `max.poll.records`).
- If downstream (DB, API) is the bottleneck, limit consumer concurrency rather than adding consumers (more consumers just overload the DB faster).
- Producers: handle broker throttling (Kafka quotas, RabbitMQ flow control, SQS throttling) with backoff; bounded in-memory buffers.

### Throughput tuning (Kafka)
| Knob | Effect |
|---|---|
| `batch.size`, `linger.ms` | Larger batches → higher throughput, slightly higher latency |
| `compression.type` (lz4/zstd) | Less network/disk, more CPU |
| Partitions | Parallelism |
| `fetch.min.bytes`, `fetch.max.wait.ms` | Consumer batching |
| Async processing within consumer | Higher throughput (careful with ordering and commits) |

### Capacity estimation example
```
Clickstream: 200K events/s × 1 KB = 200 MB/s ingress
Replication factor 3 → 600 MB/s written across cluster
Retention 7 days: 200 MB/s × 86,400 × 7 ≈ 121 TB × 3 replicas ≈ 363 TB (or tiered storage)
Partitions: if one consumer handles ~10K events/s → ≥ 20 partitions; choose 48 for headroom
```

---

## 14. Observability & Operations

| Signal | Why |
|---|---|
| Consumer lag / oldest message age | Are consumers keeping up? |
| Throughput (in/out), error rates | Health |
| DLQ depth and inflow | Poison messages, bugs |
| Redelivery / retry counts | Transient issues, visibility timeout tuning |
| Rebalance frequency (Kafka) | Instability, slow processing |
| Under-replicated partitions, offline partitions, ISR shrinks | Kafka durability risk |
| Queue length (RabbitMQ), memory/disk alarms, flow control | Broker pressure |
| End-to-end latency (produce → consume) | SLOs |
| **Distributed tracing** | Propagate `traceparent` in message headers; OpenTelemetry messaging semantic conventions (producer/consumer spans, links) |
| Correlation & causation IDs | Follow business flows across events |

Operational practices: infrastructure as code for topics/queues, ACLs per service (least privilege), encryption in transit/at rest, quotas per client, capacity planning, upgrade runbooks, replay procedures.

---

## 15. Worked Example: Healthcare Event Platform

**Prompt:** "Hospitals send admissions, lab results and orders; downstream services need them for billing, alerts, analytics and patient portals."

```
Hospital systems (HL7 v2 / FHIR) ──► Integration engine / FHIR API ──► Kafka (or Event Hubs)
   topics: patient-admissions, lab-results, orders     (key = patientId → per-patient order)
   schema registry (Avro/Protobuf), CloudEvents envelope, PHI minimized (IDs + references)

Consumers (independent consumer groups):
   ├─ Clinical alerts service  → critical lab results → push notifications (SLO: < 30 s, lag alerting)
   ├─ Billing service           → Azure Service Bus queue for claim jobs (sessions per encounter,
   │                              scheduled retries, DLQ with ops dashboard)
   ├─ Patient portal projection → read model (CQRS), idempotent upserts by event version
   ├─ Analytics                 → Kafka Connect sink → data lake (de-identified)
   └─ Audit                     → compacted + long-retention topic (compliance)

Producers use transactional outbox (EF Core + MassTransit/Debezium) → no lost events
Consumers: inbox dedupe by eventId, retries with backoff → retry topics → DLT + alerting
Security: mTLS/SASL, ACLs per service, encryption at rest, retention per policy
Tracing: traceparent in headers end to end
```

---

## 16. Interview Usage

### Phrases to have ready
- "I'd decouple the slow, non-critical work (emails, indexing, analytics) through a queue so the user request completes quickly."
- "Queues delete messages once acknowledged; Kafka retains an ordered log per partition so many consumer groups can read and replay it."
- "Delivery is at-least-once, so consumers are idempotent — they dedupe by event ID in the same transaction as their writes."
- "Ordering only matters per entity, so I partition by order ID or patient ID."
- "To avoid the dual-write problem, I write events to an outbox table in the same transaction and relay them via CDC."
- "For durability in Kafka: replication factor 3, min.insync.replicas 2, acks=all, idempotent producers, no unclean leader election."
- "Poison messages go to a DLQ after a few retries with backoff, with alerting and a redrive tool."
- "For multi-step workflows across services I'd use an orchestrated saga with compensating actions."
- "Consumers autoscale on lag or age of the oldest message, but concurrency is capped to protect the database."

---

## 17. Practice Questions (with short answers)

**Q1. Queue vs log — what's the difference?**
A queue deletes messages after acknowledgment and distributes each to one consumer; a log retains ordered records, consumers track offsets, multiple groups read independently and can replay.

**Q2. How do you achieve exactly-once processing?**
Generally: at-least-once delivery plus idempotent consumers (dedupe by message ID, upserts, conditional writes). Within Kafka, idempotent producers + transactions + read_committed give exactly-once for read-process-write to Kafka.

**Q3. How do you guarantee ordering of events per order?**
Use the order ID as the partition key (Kafka), message group ID (SQS FIFO) or session ID (Service Bus); process each key sequentially; use version numbers to discard stale events.

**Q4. What is the dual-write problem and how does the outbox pattern solve it?**
Writing to a DB and a broker can't be atomic, so one may fail. The outbox stores the event in the same DB transaction as the state change; a relay (poller/CDC) publishes it reliably (at-least-once).

**Q5. Your Kafka consumer group keeps rebalancing. Why?**
Processing exceeds `max.poll.interval.ms`, consumers crash or are slow to heartbeat, frequent deploys without static membership, or eager rebalancing. Fix: smaller batches/faster processing, tune timeouts, cooperative-sticky assignor or new protocol, static membership.

**Q6. How many partitions should a topic have?**
Enough for the target throughput and maximum consumer parallelism (partitions = max consumers per group), with headroom since adding partitions later remaps keys; avoid excessive partitions.

**Q7. What settings make Kafka writes durable?**
`acks=all`, replication factor 3 across racks/AZs, `min.insync.replicas=2`, idempotent producer, `unclean.leader.election.enable=false`.

**Q8. How do SQS visibility timeouts cause duplicates?**
If processing takes longer than the visibility timeout, the message becomes visible again and another consumer processes it. Set the timeout above max processing time, extend it for long jobs, and make consumers idempotent.

**Q9. How do you handle poison messages?**
Limit retries (with backoff), then route to a DLQ/DLT with failure metadata, alert, investigate, fix and redrive. In Kafka, decide between blocking retries (preserve order) and retry topics (keep flowing).

**Q10. Kafka vs RabbitMQ vs SQS for background job processing?**
RabbitMQ or SQS (or Service Bus): per-message acks, retries, delays, DLQs, unlimited competing consumers. Kafka fits event streaming and multi-consumer replayable logs, less so per-job workflows.

**Q11. Choreography vs orchestration for sagas?**
Choreography: services react to events, decentralized, harder to understand as flows grow. Orchestration: a central state machine issues commands and handles compensation, clearer monitoring; tools like Temporal, Step Functions, Durable Functions.

**Q12. How do you evolve event schemas without breaking consumers?**
Schema registry with compatibility rules, additive optional fields with defaults, new versions/types for breaking changes, tolerant readers, AsyncAPI contracts and consumer contract tests.

**Q13. How do you scale consumers when the backlog grows?**
Autoscale on lag/oldest message age (KEDA, Lambda); for Kafka up to partition count; but cap concurrency to what downstream dependencies can handle.

**Q14. What's a compacted topic used for?**
Keeping the latest value per key indefinitely (changelogs, current entity state, Kafka Streams state stores, CDC tables) with tombstones for deletes.

**Q15. How would you send large files through a message system?**
Claim check: upload to object storage, send a message with a reference and metadata, secure access to the object.

**Q16. Event notification vs event-carried state transfer?**
Notification events carry only IDs (consumers fetch details — fresh data, more coupling/load); state transfer events carry full data (consumers autonomous, larger messages, more data spread).

---

## 18. One-Page Cheat Sheet

```
Why: decoupling (time/space), load leveling, scaling, resilience, fan-out, background work, replay
Cost: eventual consistency, duplicates, ordering, ops, debugging
Commands (do X, one handler) vs Events (X happened, many subscribers)
Models: queue (point-to-point, delete on ack) | pub/sub (copy per subscriber) | log (retained, offsets, replay)
Semantics: at-most-once (ack before) | at-least-once (ack after; default) | exactly-once = at-least-once + idempotency
           (Kafka EOS: idempotent producer + transactions + read_committed, Kafka→Kafka only)
Ordering: per partition/group/session; key by entity ID; version numbers for stale events; retries can reorder
KAFKA: brokers, topics, partitions (order + parallelism), offsets, consumer groups (1 partition → 1 consumer),
       RF=3, min.insync.replicas=2, acks=all, idempotence, no unclean election; KRaft (ZooKeeper gone in 4.0);
       commit after processing; max.poll.interval.ms; cooperative/static membership rebalances;
       retention delete/compact, tiered storage; Connect, Debezium, Schema Registry, Streams, Flink;
       retry topics + DLT; share groups (KIP-932) for queue semantics
RABBITMQ: exchanges (direct/topic/fanout/headers) → bindings → queues; acks, prefetch, publisher confirms,
          DLX, TTL, priorities, delayed plugin; quorum queues (Raft), streams; mirrored queues removed in 4.0
SQS: Standard (at-least-once, best-effort order, ~unlimited) vs FIFO (group ordering, 5-min dedup);
     visibility timeout, delete = ack, long polling (20 s), batching (10), DLQ redrive, delays ≤ 15 min,
     retention ≤ 14 days; SNS fan-out + filters; EventBridge (rules, archive/replay)
Others: Azure Service Bus (sessions, dedup, scheduled, DLQ), Event Hubs (Kafka API), Pub/Sub, Kinesis,
        Pulsar, NATS JetStream, Redis Streams, MQTT for IoT
Reliability: outbox (same txn + poller/CDC), inbox/idempotent consumer, retries w/ backoff, DLQ + redrive,
             claim check for large payloads
Patterns: competing consumers, fan-out, thin vs fat events, sagas (choreography/orchestration, compensations),
          event sourcing, CQRS, CDC, request-reply (reply-to + correlation-id), priority/delay queues
Schemas: Avro/Protobuf/JSON Schema + registry, backward/forward/full compatibility, CloudEvents envelope, AsyncAPI
Scale: partitions = max parallelism; autoscale on lag/age (KEDA); cap concurrency for downstream; batching/compression
Observe: lag & oldest age, DLQ depth, redeliveries, rebalances, under-replicated partitions, traceparent in headers
```

---

### Suggested next topics (in order)
1. Database scaling (replication, partitioning/sharding, read replicas)
2. Consistency models & distributed transactions (CAP, PACELC, consensus, sagas)
3. Stream processing (Flink, Kafka Streams, windows, event time, watermarks)
4. Observability (OpenTelemetry, metrics, logs, traces, SLOs)
5. Classic system design walkthroughs (notification system, news feed, chat, payment system)
