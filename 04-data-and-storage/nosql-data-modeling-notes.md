# NoSQL Data Modeling: DynamoDB, Cosmos DB & Cassandra (Access-Pattern Design) — System Design Notes

> Goal: model data for partitioned NoSQL databases by starting from access patterns, choosing partition and sort keys that scale, denormalizing deliberately, avoiding hot partitions and unbounded partitions, and explaining the trade-offs versus relational modeling in interviews.
>
> Progression: **Relational vs NoSQL Modeling Mindset → Core Concepts (partitions, keys, item collections) → The Modeling Process → Key Design Patterns → DynamoDB Deep Dive → Cosmos DB Deep Dive → Cassandra Deep Dive → Comparison → Relationships (1:1, 1:N, M:N) → Hot Partitions & Scaling → Time Series & Large Collections → Secondary Indexes → Transactions & Consistency → Schema Evolution & Migrations → Multi-Tenancy → Worked Examples → Interview Q&A**
>
> Related notes: `database-scaling-system-design-notes.md` (sharding, shard keys), `storage-engines-database-internals-notes.md` (LSM-trees), `consistency-distributed-transactions-notes.md`, `caching-strategies-system-design-notes.md`.

---

## 1. Relational vs NoSQL Modeling Mindset

| Relational (SQL) | Partitioned NoSQL (DynamoDB, Cosmos DB, Cassandra) |
|---|---|
| Model **entities and relationships**, normalize, then write any query | Model **access patterns first**, then design keys and items to serve them |
| Joins at query time | **No (or limited) joins** — pre-join by denormalizing or co-locating data |
| Flexible ad hoc queries | Efficient only for queries the model was designed for |
| Scale up (then shard manually) | Scale out automatically by **partition key** |
| Strong consistency, multi-row ACID by default | Per-partition/item guarantees; transactions limited; tunable consistency |
| Storage optimized (no duplication) | Compute/latency optimized (duplication accepted; storage is cheap) |

**When NoSQL fits:** massive scale with predictable access patterns, single-digit-ms latency at any size, high write throughput, flexible schemas, global distribution.
**When it doesn't:** evolving ad hoc analytics, complex relational queries/joins, many unknown access patterns, small datasets where Postgres is simpler.

> "In SQL you design for the data. In NoSQL you design for the queries."

---

## 2. Core Concepts

| Concept | DynamoDB | Cosmos DB (NoSQL API) | Cassandra |
|---|---|---|---|
| Container | Table | Container (in a database) | Table (in a keyspace) |
| Record | Item (≤ 400 KB) | Item/document (≤ 2 MB) | Row |
| **Partition key** | Partition key (hash) | Partition key (incl. hierarchical up to 3 levels) | Partition key (one or more columns) |
| Ordering within partition | **Sort key** | (query `ORDER BY`; no clustering key, but indexed by default) | **Clustering columns** |
| Group of items with same partition key | Item collection | **Logical partition** (max 20 GB) | Partition (keep small: tens of MB, avoid > ~100 MB) |
| Throughput unit | RCU/WCU (provisioned) or on-demand | **Request Units (RU/s)** | Node capacity (self-managed) / managed service units |
| Secondary indexes | GSI (global, eventually consistent), LSI (same partition key) | Automatic indexing of all properties (configurable policy) | Secondary indexes / SAI (Cassandra 5), materialized views (use cautiously) |
| Change stream | DynamoDB Streams | Change feed | CDC |

### Partitions (the scaling unit)
```
hash(partition key) → physical partition → node
All items sharing a partition key live together, sorted by sort/clustering key
Physical partitions split automatically (DynamoDB/Cosmos) as data/throughput grows
```
- Queries that specify the **partition key** are efficient (single partition).
- Queries without it → **scan / cross-partition fan-out** (expensive, slow at scale).
- Each physical partition has throughput limits → a **hot key** can throttle even if total capacity is high.

---

## 3. The Modeling Process

```
1. Understand the domain: entities, relationships, cardinalities, sizes, growth
2. List ACCESS PATTERNS exhaustively (reads AND writes), with frequency, latency, consistency needs
3. Identify primary key design: partition key (distribution + query isolation) + sort key (ordering/range/hierarchy)
4. Map each access pattern to: base table query, index query, or derived/denormalized copy
5. Decide denormalization & duplication: what is copied where, and how it's kept in sync
6. Validate: partition sizes, hot keys, item sizes, throughput per partition, cost
7. Plan secondary indexes, TTL, streams/change feed for derived views
8. Prototype with realistic data volumes; load test hot paths
```

### Access pattern table (example: e-commerce)
| # | Access pattern | Frequency | Key condition |
|---|---|---|---|
| AP1 | Get customer profile by customer ID | High | PK = CUSTOMER#id, SK = PROFILE |
| AP2 | List a customer's orders, newest first | High | PK = CUSTOMER#id, SK begins_with ORDER# (desc) |
| AP3 | Get order with its line items | High | PK = ORDER#id (all items) |
| AP4 | Orders by status for warehouse (PENDING) | Medium | GSI1: PK = STATUS#PENDING#shard, SK = created_at |
| AP5 | Look up customer by email (login) | High | GSI2: PK = EMAIL#addr |
| AP6 | Products in a category sorted by price | Medium | PK = CATEGORY#cat, SK = PRICE#000123#product |
| AP7 | Monthly sales totals | Low | Analytics pipeline (streams → warehouse), not OLTP queries |

**Write this table before choosing keys.** Interviewers expect you to drive the design from it.

---

## 4. Key Design Patterns

| Pattern | Description | Example |
|---|---|---|
| **Composite sort keys** | Encode hierarchy/sort order in the sort key | `SK = COUNTRY#IN#STATE#WB#CITY#Howrah` → query any prefix level |
| **Item collections / co-location** | Store related entities under the same partition key | Order header + line items under `PK = ORDER#123` → one query returns all |
| **Single-table design** (DynamoDB) | Multiple entity types in one table with generic `PK`/`SK` attributes and type prefixes | `CUSTOMER#1 / PROFILE`, `CUSTOMER#1 / ORDER#2026-12-01#9`, `ORDER#9 / ITEM#1` |
| **Adjacency list** | Model graph edges (M:N) as items; invert via GSI | `PK = USER#a, SK = GROUP#x` + GSI (`SK` as PK) for "members of group x" |
| **Sparse index** | Index only items that have the indexed attribute | GSI on `pending_review_at` exists only on items awaiting review |
| **Overloaded GSIs** | Generic `GSI1PK/GSI1SK` attributes reused by different entity types | Reduces number of indexes |
| **Write sharding** | Append a suffix (0–N) to hot partition keys; reads fan out over N | `STATUS#PENDING#7` |
| **Time bucketing** | Include a time window in the partition key to bound partition size | `PK = (sensor_id, 2026-12-03)` |
| **Materialized aggregates** | Maintain counters/summaries updated on write (or via streams) | `followers_count` on user item |
| **Versioned items** | `SK = v0` (latest) + `v1, v2…` history | Audit trail, optimistic concurrency |
| **Synthetic partition keys** | Combine fields to raise cardinality | Cosmos: `tenantId_userId` |
| **TTL** | Automatic expiry | Sessions, idempotency keys, temporary holds |

---

## 5. DynamoDB Deep Dive

### Primary keys
| Type | Description |
|---|---|
| Simple | Partition key only (key-value access) |
| **Composite** | Partition key + sort key (range queries, item collections) |

### Operations
| Operation | Cost/behavior |
|---|---|
| `GetItem` | Single item by full key — cheapest |
| **`Query`** | One partition key, optional sort key condition (`=, <, >, between, begins_with`), ordered, paginated (1 MB per page) |
| `Scan` | Reads whole table — avoid in hot paths (use for backfills/exports, parallel scan) |
| `PutItem`/`UpdateItem`/`DeleteItem` | With **condition expressions** (optimistic concurrency, uniqueness, state checks) |
| `BatchGetItem`/`BatchWriteItem` | Up to 100 reads / 25 writes per call; not atomic |
| **`TransactWriteItems`/`TransactGetItems`** | ACID across up to 100 items (same region), ~2× capacity cost |
| `PartiQL` | SQL-like syntax over the same operations (no magic joins) |

### Capacity
| Unit | Meaning |
|---|---|
| **RCU** | 1 strongly consistent read/s of up to 4 KB (or 2 eventually consistent reads/s); transactional reads cost 2 |
| **WCU** | 1 write/s of up to 1 KB; transactional writes cost 2 |
| Modes | **On-demand** (pay per request, spiky/unknown traffic) vs **provisioned** (+ auto scaling, reserved capacity; cheaper for steady load) |
| Per-partition limits | ~3,000 RCU and ~1,000 WCU per physical partition (adaptive capacity and split-for-heat help, but a single key's throughput is bounded) |
| Item size | ≤ 400 KB (store large blobs in S3 with a pointer — claim check) |

### Secondary indexes
| | **GSI** (Global Secondary Index) | **LSI** (Local Secondary Index) |
|---|---|---|
| Key | Any partition key + sort key | **Same partition key**, different sort key |
| Consistency | **Eventually consistent** only | Strong or eventual |
| Creation | Anytime | **Only at table creation** |
| Capacity | Own throughput | Shares table's |
| Limits | Default quota ~20 per table | 5 per table; **10 GB limit per item collection** when LSIs exist |
| Projection | KEYS_ONLY / INCLUDE / ALL (affects storage & write cost) | Same |
**Default to GSIs**; LSIs only for strongly consistent alternate sort orders within a partition.

### Features to use in designs
| Feature | Use |
|---|---|
| **Condition expressions** | Prevent overwrites (`attribute_not_exists(PK)`), uniqueness, optimistic locking (`version = :v`), state machines |
| **Uniqueness constraints** | Extra item per unique value (`PK = EMAIL#a@b.com`) written in a transaction with the main item |
| **DynamoDB Streams** | Change data capture → Lambda/Kinesis: update aggregates, search indexes, caches, analytics, outbox-like publishing |
| TTL | Free deletes of expired items (async, within ~days; filter expired items in reads if exact timing matters) |
| Global Tables | Multi-region active-active replication (LWW conflict resolution; a strongly consistent multi-region option exists — verify) |
| PITR & backups | Recovery |
| DAX | In-memory cache for microsecond reads (eventually consistent) |
| Export to S3 / zero-ETL integrations | Analytics without scanning the table |

### Single-table design example
```
PK                 SK                            Attributes                      GSI1PK            GSI1SK
CUSTOMER#C1        PROFILE                       name, email, tier               EMAIL#a@x.com     CUSTOMER#C1
CUSTOMER#C1        ORDER#2026-12-01T10:00#O9     total, status                   STATUS#PENDING#3  2026-12-01T10:00
ORDER#O9           META                          customer_id, address, status
ORDER#O9           ITEM#P42                      qty, price, product_name
PRODUCT#P42        META                          name, category, price           CATEGORY#pumps    PRICE#00129900
```
- AP1: `GetItem(CUSTOMER#C1, PROFILE)`; AP2: `Query(PK=CUSTOMER#C1, SK begins_with ORDER#, ScanIndexForward=false)`; AP3: `Query(PK=ORDER#O9)`; AP4/5/6 via GSI1.

| Single-table pros | Single-table cons |
|---|---|
| Fewer round trips (fetch heterogeneous items in one query), fewer tables/indexes to manage | Harder to understand, evolve and analyze; tooling/ORM friction; analytics need exports |
**Modern guidance:** single-table is a technique, not a religion — use multiple tables when entities have different access patterns, lifecycles or ownership (e.g., per microservice).

---

## 6. Azure Cosmos DB Deep Dive (NoSQL API)

### Resource model
`Account → Database → Container → Items` (JSON). Throughput (RU/s) provisioned at database or container level, **autoscale**, or **serverless**.

### Request Units (RUs)
- Normalized cost of operations: a **1 KB point read by id + partition key ≈ 1 RU**; writes cost more (~5+ RU per KB, depending on indexing); queries vary by complexity and partitions touched.
- Inspect `x-ms-request-charge` / `RequestCharge` in SDK responses to measure.
- Throttling returns **429** with retry-after → SDKs retry; design for it.

### Partitioning
| Concept | Detail |
|---|---|
| **Logical partition** | All items with the same partition key value — **max 20 GB** |
| Physical partition | Up to ~50 GB storage and **~10,000 RU/s**; holds many logical partitions; managed automatically |
| Choosing the key | High cardinality, even distribution of storage **and** RU consumption, used in most queries (filter by it), immutable |
| **Hierarchical partition keys** (subpartitioning, up to 3 levels) | e.g., `/tenantId, /userId, /sessionId` → large tenants exceed 20 GB by spreading across sub-keys while queries scoped to tenant remain efficient |
| Synthetic keys | Concatenate fields (`tenantId-yyyyMM`) when no natural key fits |
| `id` | Unique within a logical partition; point reads need `id` + partition key |

### Queries
| Query type | Cost |
|---|---|
| **Point read** (`ReadItemAsync(id, pk)`) | Cheapest — prefer for key lookups |
| Single-partition query (filter includes partition key) | Efficient |
| **Cross-partition query** | Fans out to all physical partitions → higher RU and latency; acceptable for rare queries, not hot paths |
SQL-like syntax over JSON (`SELECT * FROM c WHERE c.tenantId = @t AND c.status = 'OPEN'`), no cross-container joins (JOIN only within an item's arrays).

### Indexing policy
- Default: **all properties indexed automatically** (great for flexibility; increases write RU and storage).
- Tune: exclude large/unqueried paths, add **composite indexes** for multi-property `ORDER BY`/filters, spatial and vector indexes (vector search supported).

### Embedding vs referencing
| Embed (store related data inside the document) | Reference (separate items, link by ID) |
|---|---|
| Data read together, 1:few, bounded growth, changes together | Unbounded arrays (comments, events), independently updated, shared across many parents, large |
| One point read gets everything | Multiple reads or denormalized copies |
Example: order with embedded line items (bounded) ✔; blog post with embedded unbounded comments ✘ → comments as separate items with `postId` partition key.

### Other features
| Feature | Use |
|---|---|
| **Change feed** | CDC for materialized views, denormalization sync, search indexing, event publishing (Azure Functions trigger, change feed processor) |
| Consistency levels | Strong, Bounded staleness, **Session (default)**, Consistent prefix, Eventual |
| Transactional batch / stored procedures | ACID within **one logical partition** |
| Optimistic concurrency | `_etag` with `IfMatchEtag` |
| TTL | Container- or item-level expiry |
| Multi-region | Read regions; multi-region writes with conflict resolution (LWW or custom) |
| APIs | NoSQL (native), MongoDB (RU and vCore), Cassandra, Gremlin, Table, PostgreSQL (distributed, Citus-based — verify current naming) |

### Modeling patterns in Cosmos DB
- **Container per access pattern** or mixed entity types in one container (with a `type` property) sharing a partition key — similar to single-table design.
- **Denormalize via change feed**: e.g., `orders` container partitioned by `customerId`, plus an `orders-by-product` container partitioned by `productId`, maintained from the change feed.
- Keep hot documents small (RU scales with size); split rarely-used large properties.

---

## 7. Apache Cassandra (and ScyllaDB) Deep Dive

### Data model
```sql
CREATE TABLE messages_by_channel (
  channel_id  uuid,
  bucket      text,          -- e.g., '2026-12' to bound partition size
  message_id  timeuuid,      -- time-ordered
  author_id   uuid,
  body        text,
  PRIMARY KEY ((channel_id, bucket), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC)
  AND default_time_to_live = 0;
```
| Element | Role |
|---|---|
| **Partition key** `(channel_id, bucket)` | Determines node placement (consistent hashing); all rows for it stored together |
| **Clustering columns** `message_id` | Sort order within the partition; enable range queries |
| Primary key | Partition key + clustering columns (uniquely identifies a row) |

### Query-first design (one table per query)
- **Each query should be answered by a single partition read** of a table designed for it.
- Duplicate data across tables (`messages_by_channel`, `messages_by_user`) — writes are cheap (LSM-tree), reads must be fast.
- Allowed query predicates: equality on all partition key columns, then equality/range on clustering columns **in order**. Anything else → `ALLOW FILTERING` (scans; avoid).
- Chebotko diagrams: conceptual model → application workflow (queries) → logical tables → physical tables.

### Partition sizing
| Guideline | Why |
|---|---|
| Keep partitions bounded (tens of MB; avoid > ~100 MB and millions of rows) | Large partitions → slow reads, compaction pressure, heap pressure, repair issues, hot nodes |
| Use **time buckets** or other sub-keys | Bound growth (`(sensor_id, day)`) |
| Estimate: rows per partition × row size | Validate during design |

### Writes, deletes & tombstones
- Writes are upserts (no read-before-write); LSM storage → very high write throughput.
- Deletes create **tombstones**; heavy deletes/updates of collections and queue-like patterns cause "tombstone storms" → slow reads, `TombstoneOverwhelmingException`.
- Prefer **TTL with TimeWindowCompactionStrategy (TWCS)** for time-series data; avoid using Cassandra as a queue.

### Consistency & transactions
| Feature | Detail |
|---|---|
| Tunable consistency | Per query: `ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`; `W + R > RF` for read-your-writes |
| **Lightweight transactions (LWT)** | `INSERT … IF NOT EXISTS`, `UPDATE … IF col = x` (Paxos) — compare-and-set; slower; use sparingly |
| Batches | Logged batches for atomicity across tables for the same logical write (not for performance); unlogged batches within one partition |
| Counters | Special counter columns (not idempotent on retry) |

### Secondary access
| Option | Notes |
|---|---|
| Denormalized query tables | Preferred approach |
| **Storage-Attached Indexes (SAI)** (Cassandra 5.0) | Much better secondary indexing than legacy 2i; still best combined with partition key restriction |
| Materialized views | Server-maintained denormalization — historically considered experimental/risky; many teams avoid |
| Search integration | Elasticsearch/OpenSearch via CDC for flexible queries |

### ScyllaDB / managed options
ScyllaDB (C++ rewrite, shard-per-core, Cassandra-compatible), DataStax Astra DB, Amazon Keyspaces, Azure Managed Instance for Apache Cassandra, Cosmos DB for Apache Cassandra.

---

## 8. Comparison

| Aspect | DynamoDB | Cosmos DB | Cassandra / ScyllaDB |
|---|---|---|---|
| Operations | Fully managed serverless | Fully managed | Self-managed or managed services |
| Data model | Key-value / wide items (JSON-ish attributes) | JSON documents | Wide-column rows (CQL) |
| Query flexibility | Key-based + GSIs | **SQL over JSON**, auto-indexing, cross-partition queries possible | CQL limited to key/clustering predicates (+ SAI) |
| Partition limits | Per-partition throughput; 10 GB item collection only with LSIs | 20 GB per logical partition (hierarchical keys help) | Practical partition size limits (keep small) |
| Consistency | Eventually or strongly consistent reads (single region) | 5 levels | Tunable per query |
| Transactions | Up to 100 items, single region | Within a logical partition | LWT per partition; logged batches |
| Multi-region | Global Tables | Turnkey multi-region (single/multi-write) | Multi-DC replication built in |
| Change streams | DynamoDB Streams / Kinesis | Change feed | CDC (more effort) |
| Pricing model | RCU/WCU or on-demand per request | RU/s (provisioned/autoscale/serverless) | Infrastructure (nodes) |
| Sweet spot | AWS serverless apps, predictable key-based access at any scale | Azure apps needing flexible document queries + global distribution | Very high write throughput, time series, multi-DC, avoiding cloud lock-in |

---

## 9. Modeling Relationships

| Relationship | DynamoDB | Cosmos DB | Cassandra |
|---|---|---|---|
| **1:1** | Same item, or same partition with different SK | Embed | Same row/table |
| **1:few** (bounded) | Attributes/list in item, or item collection | **Embed array** | Collection columns (small) or clustering rows |
| **1:many** (unbounded) | Item collection: `PK = PARENT#id, SK = CHILD#…`; paginate | Separate items with parent ID as partition key | Clustering rows in a parent-keyed partition (bucket if large) |
| **M:N** | Adjacency list + inverted GSI | Reference items in both directions or "edge" items; Gremlin for graph traversal | Two tables (`users_by_group`, `groups_by_user`) |
| Hierarchies | Composite sort keys (`begins_with`) | Path properties + queries | Clustering columns |
| Lookups by alternate attribute | GSI or uniqueness item | Index (automatic) or lookup container | Lookup table (`users_by_email`) |

### Keeping duplicated data in sync
| Technique | Notes |
|---|---|
| Write all copies in the same request | Transactions (DynamoDB TransactWrite, Cosmos transactional batch within a partition, Cassandra logged batch) |
| **Asynchronous via change streams** | Streams/change feed/CDC update derived copies (eventually consistent; idempotent handlers) |
| Duplicate only immutable or rarely-changing data | E.g., product name on an order line (historical value is correct anyway) |
| Accept staleness | Counts, display names in feeds |

---

## 10. Hot Partitions & Scaling

### Causes
| Cause | Example |
|---|---|
| Low-cardinality key | `PK = status` (only a few values) |
| Skewed popularity | Celebrity user, viral product, biggest tenant |
| Time-based keys | `PK = date` → all writes today hit one partition |
| Monotonic patterns | Sequential IDs in range-partitioned systems |
| Global counters | One item updated by everyone |

### Fixes
| Fix | How |
|---|---|
| Higher-cardinality keys | `customer_id` instead of `country` |
| **Write sharding / salting** | `PK = STATUS#PENDING#<0..9>`; reads query all N shards in parallel |
| Time bucketing + entity | `(device_id, hour)` |
| Hierarchical partition keys (Cosmos) | `/tenantId/userId` |
| Sharded counters | N counter items; sum on read (or aggregate via streams) |
| Caching hot reads | DAX, Redis, CDN |
| Dedicated containers/tables for whales | Isolate giant tenants |
| Burst handling | On-demand/autoscale modes, adaptive capacity |

### Capacity estimation example (DynamoDB)
```
Writes: 5,000 orders/s × 2 KB items → 2 WCU each → 10,000 WCU
Reads:  20,000 reads/s × 3 KB, eventually consistent → 1 RCU = 2 reads → 10,000 RCU
Per-partition limits (1,000 WCU) → needs ≥ 10 partitions worth of distinct, evenly used keys
Key = customer_id (millions of values) → fine; key = status → disaster
```

---

## 11. Time Series & Large Collections

| Challenge | Pattern |
|---|---|
| Unbounded growth per entity | Bucket by time in the partition key: `(device_id, 2026-12-03)` |
| Querying latest N | Sort/clustering key by timestamp descending; query newest bucket first, then older buckets |
| Retention | TTL (DynamoDB TTL, Cosmos TTL, Cassandra TTL + TWCS) |
| Aggregations | Rollup tables (hourly/daily summaries) maintained via streams/stream processing |
| Very high ingest | Batch writes; consider purpose-built time-series DBs (Timestream, InfluxDB, Azure Data Explorer, TimescaleDB, ClickHouse) |
| Bucket size choice | Expected events per bucket × size → stay within partition limits |

---

## 12. Secondary Index & Query Strategy

| Need | Approach |
|---|---|
| Alternate key lookup (email → user) | GSI / lookup item / lookup table |
| Filter by status within an entity | Sort key encoding (`SK = STATUS#OPEN#date`) or sparse GSI |
| Global "all items with status X" | Sharded GSI key (`STATUS#X#shard`) |
| Full-text, fuzzy, faceted search | **Stream to a search engine** (OpenSearch/Elasticsearch/Azure AI Search) |
| Ad hoc analytics | **Export/stream to a warehouse/lakehouse** (S3 + Athena, Synapse Link/Fabric mirroring for Cosmos DB, Spark) |
| Geospatial | Geohash/H3 cell in sort key, or Cosmos spatial indexes, or dedicated geo store |

**Avoid:** `Scan`/cross-partition queries/`ALLOW FILTERING` on hot paths; `FilterExpression` in DynamoDB doesn't reduce consumed read capacity (filters after reading).

---

## 13. Transactions & Consistency in Models

| Requirement | Approach |
|---|---|
| Atomic update of related items | Co-locate under one partition key (Cosmos transactional batch, Cassandra unlogged batch within partition) or DynamoDB transactions (≤ 100 items) |
| Uniqueness | DynamoDB: uniqueness items + conditional writes in a transaction; Cassandra: LWT `IF NOT EXISTS`; Cosmos: unique key policy (within a logical partition) or dedicated lookup items |
| Optimistic concurrency | DynamoDB version attribute + condition; Cosmos `_etag`; Cassandra LWT |
| Idempotent writes | Idempotency key items with TTL; conditional puts |
| Cross-partition/cross-service consistency | Sagas, outbox via streams/change feed |
| Read-your-writes | DynamoDB strongly consistent reads (base table only); Cosmos session consistency; Cassandra QUORUM/QUORUM |

---

## 14. Schema Evolution & Migrations

| Change | Strategy |
|---|---|
| Add attribute | Just start writing it; readers handle missing values (defaults) |
| Rename/restructure attribute | Version field (`schemaVersion`) + read-time upgrade ("lazy migration") + background backfill |
| New access pattern | Add GSI (DynamoDB backfills it), add composite index (Cosmos), new query table + backfill (Cassandra) |
| Change partition key | **Requires copying data** to a new table/container (backfill + dual-write or stream-based migration, then cut over) |
| Large backfills | Parallel scans/exports, throttled writes, idempotent, resumable; watch capacity costs |

Getting the partition key wrong is expensive — validate it early with realistic data and load tests.

---

## 15. Multi-Tenancy in NoSQL

| Model | Implementation |
|---|---|
| Pooled | Tenant ID as (part of) partition key: `PK = TENANT#t1#USER#u9`; Cosmos hierarchical keys `/tenantId/userId` |
| Container/table per tenant | Strong isolation; management overhead at scale |
| Account per tenant | Strongest isolation, per-tenant keys/regions |
| Access control | DynamoDB IAM `dynamodb:LeadingKeys` condition to restrict access to a tenant's partition keys; Cosmos resource tokens/RBAC; application-level enforcement |
| Noisy neighbors | Per-tenant throughput (Cosmos container per big tenant, DynamoDB table per big tenant), application rate limits |
| Cost attribution | Track RU/RCU/WCU per tenant (diagnostics, request charges) |

---

## 16. Worked Examples

### A. Chat application (Cassandra/ScyllaDB)
```
Queries: messages in a channel newest-first (paginate); channels for a user; unread counts
Tables:
  messages_by_channel ((channel_id, bucket), message_id DESC)   bucket = 10-day window (Discord-style)
  channels_by_user    ((user_id), last_activity DESC, channel_id)
  unread_counts       ((user_id), channel_id) counter or periodically materialized
Writes: message insert + update channels_by_user (async via event); TTL for ephemeral channels
Hot channels: cache recent messages; request coalescing
```

### B. Patient appointment platform (Cosmos DB, multi-tenant healthcare)
```
Access patterns:
  AP1 Patient's upcoming appointments                    → container appointments, PK /tenantId/patientId
  AP2 Clinician's schedule for a day                     → container schedule, PK /tenantId/clinicianId/date (hierarchical)
  AP3 Book appointment atomically (slot + appointment)   → slot and booking in same logical partition
                                                            (/tenantId/clinicianId/date) via transactional batch + _etag
  AP4 Patient view of booking created in AP3             → change feed copies booking into appointments container
  AP5 Clinic-wide no-show report                         → analytical store / Fabric mirroring, not OLTP queries
Indexing: exclude clinical free-text paths; composite index (status, startTime)
TTL: temporary slot holds expire after 10 minutes
Consistency: session (read-your-writes for the booking user)
```

### C. E-commerce orders (DynamoDB single-table)
See §5 example: customer profile, orders by customer (sort key time), order + items co-located, GSI for status (sharded), GSI for email uniqueness/lookup, Streams → OpenSearch for product search and → S3 for analytics.

### D. IoT telemetry (DynamoDB or Cassandra)
```
PK = DEVICE#id#2026-12-03 (daily bucket), SK = timestamp
Latest reading: separate DEVICE#id / LATEST item updated with condition (timestamp newer)
Rollups: stream processing → hourly aggregates table
TTL: raw data 30 days; rollups 2 years
```

---

## 17. Interview Usage

### Phrases to have ready
- "I'd start by listing access patterns with frequencies before choosing keys."
- "The partition key must have high cardinality, spread both storage and throughput, and appear in my hot-path queries; the sort key gives ordering, ranges and hierarchy."
- "I co-locate data that's read together under one partition key so a single query returns it — that's how NoSQL replaces joins."
- "For alternate access paths I use GSIs or query-specific tables, kept in sync through streams or the change feed."
- "Unbounded partitions get time buckets; hot keys get write sharding or caching."
- "Uniqueness in DynamoDB is a separate item per unique value written in a transaction with conditional checks."
- "Ad hoc analytics and full-text search don't belong in the OLTP NoSQL store; I stream changes to a warehouse or search engine."
- "Choosing the wrong partition key means migrating data to a new table, so I validate it early with realistic data and load tests."

---

## 18. Practice Questions (with short answers)

**Q1. How does data modeling differ between relational and NoSQL databases?**
Relational: normalize entities, query flexibly with joins. NoSQL: design from known access patterns, choose partition/sort keys, denormalize and co-locate data so each query hits one partition.

**Q2. What makes a good partition key?**
High cardinality, even distribution of storage and requests, present in most queries, immutable, and not time-monotonic for high-write workloads.

**Q3. GSI vs LSI in DynamoDB?**
GSI: any key, created anytime, own capacity, eventually consistent. LSI: same partition key with alternate sort key, strongly consistent option, only at table creation, 10 GB item-collection limit.

**Q4. How do you enforce unique emails in DynamoDB?**
Write the user item and a separate `EMAIL#address` item in a transaction with `attribute_not_exists` conditions; the transaction fails if the email exists.

**Q5. How do you handle a hot partition?**
Increase key cardinality, write-shard with suffixes and fan-out reads, bucket by time, cache hot reads, isolate whales, use hierarchical keys (Cosmos).

**Q6. What is single-table design and when would you avoid it?**
Storing multiple entity types in one table with generic keys to serve access patterns with fewer requests. Avoid when entities have different lifecycles/owners, analytics needs are heavy, or the team needs simpler evolution.

**Q7. Embed or reference in Cosmos DB?**
Embed bounded, co-accessed data that changes together; reference unbounded, independently updated or shared data.

**Q8. Why does Cassandra recommend one table per query?**
Reads must be single-partition and ordered by clustering columns for efficiency; duplicating data per query is cheap because writes are cheap.

**Q9. What are tombstones and why do they hurt?**
Delete markers in LSM storage; reads must skip them until compaction removes them, so delete-heavy or queue-like patterns slow reads and can fail queries.

**Q10. How do you support search and analytics on a NoSQL store?**
Stream changes (DynamoDB Streams, Cosmos change feed, Cassandra CDC) to a search engine and a warehouse/lakehouse; don't scan the OLTP store.

**Q11. How would you model time-series sensor data?**
Partition by device + time bucket, sort by timestamp, TTL for raw data, separate latest-value item, rollup tables via stream processing.

**Q12. What happens if you choose the wrong partition key?**
Hot partitions, throttling, oversized partitions and expensive cross-partition queries; fixing it requires migrating data to a new table/container with backfill and dual writes.

---

## 19. One-Page Cheat Sheet

```
Mindset: access patterns first; design keys; denormalize; no joins; one query → one partition
Concepts: partition key (distribution, isolation), sort/clustering key (order, range, hierarchy), item collections
Process: entities → access pattern table (freq, latency, consistency) → keys → indexes → duplication & sync →
         validate sizes, hot keys, throughput, cost → prototype & load test
Patterns: composite sort keys, co-location, single-table, adjacency list + inverted index, sparse index,
          overloaded GSIs, write sharding, time buckets, materialized aggregates, versioned items, TTL
DynamoDB: items ≤ 400 KB; GetItem/Query (avoid Scan); conditions; transactions ≤ 100 items (2× cost);
          RCU = 4 KB strong read/s (2 eventual), WCU = 1 KB write/s; ~3,000 RCU/1,000 WCU per partition;
          GSI (eventual, anytime) vs LSI (creation only, 10 GB collection); Streams, TTL, Global Tables, DAX
Cosmos DB: RU (1 KB point read ≈ 1 RU), logical partition ≤ 20 GB, physical ~50 GB/10K RU/s,
           hierarchical partition keys, point reads > single-partition queries ≫ cross-partition,
           auto-indexing (tune), embed vs reference, change feed, 5 consistency levels, batch within partition, _etag
Cassandra: PRIMARY KEY ((partition cols), clustering cols); query-first, one table per query; bounded partitions
           (time buckets); tombstones → TTL + TWCS, no queues; tunable consistency; LWT for CAS; SAI (5.0)
Relationships: embed/co-locate 1:few; item collections 1:many; adjacency lists/two tables M:N; lookup items for alt keys
Sync duplicates: transactions or streams/change feed (idempotent, eventual)
Hot partitions: cardinality, sharding, buckets, hierarchical keys, caching, whale isolation
Search/analytics → stream to search engine / warehouse; never scan hot paths
Evolution: additive attributes, schemaVersion + lazy migration, new indexes, partition key change = data migration
Multi-tenant: tenant in partition key, hierarchical keys, IAM LeadingKeys, per-tenant containers for whales
```
