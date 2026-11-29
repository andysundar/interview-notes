# Database Scaling: Replication, Partitioning/Sharding & Read Replicas — System Design Notes

> Goal: know the full scaling path for databases — from query tuning to distributed SQL — and be able to reason about replication models, replication lag anomalies, failover, partitioning strategies, shard key selection, resharding, and cross-shard operations in interviews.
>
> Progression: **The Scaling Ladder → Know Your Workload → Single-Node Optimization → Connection Pooling → Replication Fundamentals → Single-Leader Replication → Replication Lag Anomalies → Failover → Multi-Leader → Leaderless (Quorums) → Read Replicas in Practice → Partitioning Basics → Sharding Strategies → Shard Key Design → Cross-Shard Operations → Resharding → Global IDs → Tooling & Managed Options → Distributed SQL (NewSQL) → Multi-Region → Worked Examples → Interview Q&A**
>
> Related notes: `caching-strategies-system-design-notes.md` (offloading reads), `message-queues-event-streaming-notes.md` (CDC, outbox), `load-balancers-proxies-system-design-notes.md` (consistent hashing), `resilience-patterns-system-design-notes.md` (overload, bulkheads).

---

## 1. The Scaling Ladder

Scale **in order** — each step adds complexity. Don't shard a database that a missing index would fix.

```
1. Fix queries & indexes, schema design            (cheapest, biggest wins)
2. Vertical scaling (bigger instance, faster storage)
3. Connection pooling
4. Caching (Redis, CDN, materialized views)
5. Read replicas (scale reads)
6. Functional partitioning (split databases by domain/service)
7. Table partitioning within a node (time/range)
8. Horizontal sharding (scale writes + storage)
9. Distributed SQL / NoSQL designed for horizontal scale
```

| Step | Scales | Complexity added |
|---|---|---|
| Query/index tuning | Everything | Low |
| Vertical scaling | Reads, writes, storage (to a limit) | Low (cost grows non-linearly; ceiling; downtime for resize sometimes) |
| Pooling | Connection count | Low |
| Caching | Reads | Consistency/invalidation |
| Read replicas | Reads | Replication lag, routing |
| Functional partitioning | Reads + writes per domain | Cross-domain joins/transactions disappear |
| Table partitioning | Maintenance, query pruning, large tables | Partition key design |
| **Sharding** | **Writes + storage** | Cross-shard queries/transactions, resharding, operations |
| Distributed SQL | Writes + storage + resilience | Latency, cost, new technology |

**Interview tip:** walk this ladder explicitly before jumping to "shard it".

---

## 2. Know Your Workload First

| Question | Why it matters |
|---|---|
| **Read/write ratio** | 100:1 reads → replicas + caching; write-heavy → sharding, write-optimized stores (LSM-tree: Cassandra, RocksDB) |
| QPS (peak vs average) | Capacity planning |
| Data size and growth rate | When a single node's storage/working set runs out |
| **Working set** (hot data) vs total data | Hot data must fit in memory (buffer pool) for good latency |
| Access patterns | Point lookups by key, range scans, aggregations, joins, full-text, time series |
| Consistency requirements | Can reads be stale? Read-your-writes needed? Cross-entity transactions? |
| Latency SLOs | p99 targets drive replica placement and caching |
| Multi-tenancy | Tenant isolation, noisy neighbors, per-tenant scale |
| Geographic distribution & data residency | Multi-region, partition by region |
| OLTP vs OLAP | Don't run analytics on the OLTP primary — use replicas, warehouses, CDC to lakehouse |

### Back-of-envelope example
```
50M users, 2 KB profile → 100 GB (fits one node easily)
Orders: 5M/day × 1 KB × 365 × 5 years ≈ 9 TB (large; partition by time; archive cold data)
Peak writes: 5M/day ≈ 58/s avg, ×10 peak ≈ 600/s → single primary handles this
Peak reads: 50K/s → replicas + cache
Conclusion: single primary + replicas + cache + time partitioning; sharding not yet needed
```
A well-tuned single PostgreSQL/MySQL primary on modern hardware handles **thousands to tens of thousands of writes/s** and terabytes of data — sharding is needed later than many assume.

---

## 3. Single-Node Optimization (step 1–2)

| Technique | Detail |
|---|---|
| **Indexes** | B-tree for equality/range; composite indexes ordered by selectivity and query shape; covering indexes (INCLUDE); partial indexes; avoid over-indexing (slows writes) |
| Query tuning | `EXPLAIN ANALYZE`; avoid `SELECT *`, N+1 queries (ORM pitfalls), functions on indexed columns, unbounded queries; use keyset pagination |
| Schema design | Right data types, normalization vs targeted denormalization, avoid hot rows (counters → sharded counters) |
| **Write batching** | Bulk inserts, `COPY`, batching in ORMs |
| Transaction scope | Short transactions → fewer locks, less contention, less bloat |
| Maintenance | Vacuum/autovacuum (Postgres), statistics, index rebuilds, bloat monitoring |
| Archiving | Move cold data to cheaper storage/partitions (hot/cold separation) |
| Materialized views / summary tables | Precompute aggregations |
| **Vertical scaling** | More CPU/RAM (buffer pool), faster storage (NVMe, provisioned IOPS) — simplest scaling; cloud instances go to hundreds of vCPUs and terabytes of RAM |
| Hardware/storage | Separate WAL/log volumes, IOPS tuning |

---

## 4. Connection Pooling

Databases have limited connection capacity: **PostgreSQL uses a process per connection** (memory-heavy, typically hundreds to low thousands max); MySQL uses threads. Microservices × replicas × pool size can easily exceed limits (e.g., 50 services × 20 pods × 20 connections = 20,000).

| Solution | Notes |
|---|---|
| App-side pools | Npgsql/ADO.NET pooling, HikariCP — size small (Little's Law: throughput × query time; often 10–30 per instance) |
| **External poolers** | **PgBouncer** (transaction pooling mode: many client connections → few server connections; caveats with session features like prepared statements/advisory locks/`SET`), Odyssey, PgCat, Supavisor; **ProxySQL** for MySQL |
| Managed proxies | **AWS RDS Proxy**, Azure Database for PostgreSQL built-in PgBouncer, Cloud SQL connectors |
| Serverless concerns | Lambda/Functions open many connections → use proxies or HTTP-based data APIs |
| Bigger pool ≠ faster | Beyond the DB's core count, more concurrent queries increase contention; queue at the pool instead |

---

## 5. Replication Fundamentals

**Replication** = keeping copies of the same data on multiple nodes.

| Why replicate | Detail |
|---|---|
| **High availability** | Survive node/AZ failures via failover |
| **Read scaling** | Serve reads from replicas |
| **Latency** | Replicas near users (other regions) |
| Disaster recovery | Copies in another region |
| Offloading workloads | Analytics, backups, reporting on replicas |

### Three replication architectures
| Architecture | Writes go to | Examples |
|---|---|---|
| **Single-leader** (primary-replica) | One leader | PostgreSQL, MySQL, SQL Server AGs, MongoDB replica sets, Redis, Kafka partitions |
| **Multi-leader** (multi-primary) | Several leaders (often one per region) | MySQL group replication (multi-primary mode), BDR for Postgres, CouchDB, Cosmos DB multi-region writes, DynamoDB Global Tables |
| **Leaderless** | Any replica (quorums) | Cassandra, ScyllaDB, DynamoDB internals (Dynamo-style), Riak |

### Synchronous vs asynchronous replication
| Mode | Behavior | Trade-off |
|---|---|---|
| **Synchronous** | Leader waits for replica(s) to confirm before acknowledging the write | No data loss on failover (RPO = 0) but higher write latency; a slow/failed sync replica blocks writes |
| **Asynchronous** | Leader acknowledges immediately; replicas catch up | Fast writes; **replication lag**; failover can **lose recently acknowledged writes** |
| **Semi-synchronous** | Wait for at least one replica (others async) | Common compromise (MySQL semi-sync, Postgres `synchronous_standby_names` with ANY 1) |
| Quorum-based (Raft/Paxos) | Majority must persist | Consistent and available with majority (Spanner, CockroachDB, etcd, Aurora's 4/6 storage quorum) |

### Replication mechanisms
| Mechanism | Description |
|---|---|
| Statement-based | Replay SQL statements (non-determinism problems: `NOW()`, `RAND()`) |
| **WAL / physical shipping** | Ship storage-engine log (Postgres streaming replication); byte-level identical replicas; same major version required |
| **Logical (row-based)** | Ship row changes (MySQL row-based binlog, Postgres logical replication) → cross-version, selective tables, feeds CDC |
| Storage-level | Shared/distributed storage replicates (Aurora, Azure SQL Hyperscale, AlloyDB) — compute replicas read the same storage |

---

## 6. Single-Leader Replication in Detail

```
Clients (writes) ──► Primary ──WAL/binlog stream──► Replica 1 (AZ-b)  ◄── reads
                                    └─────────────► Replica 2 (AZ-c)  ◄── reads
                                    └─────────────► Replica 3 (other region, DR) 
```
| Aspect | Detail |
|---|---|
| Writes | Only on primary → write throughput limited to one node |
| Reads | Primary + replicas |
| New replica setup | Snapshot/backup + replay log from snapshot position |
| Replica catch-up | Replays log from last applied position after disconnect |
| Cascading replication | Replicas replicate from replicas to reduce primary load |
| Delayed replicas | Intentionally lag (e.g., 1 h) to recover from accidental deletes |

**Pros:** simple mental model, no write conflicts, strong consistency on the primary.
**Cons:** write scalability ceiling, failover complexity, lag on replicas.

---

## 7. Replication Lag Anomalies (and fixes)

With async replicas, reads may observe stale data. Classic anomalies (from *Designing Data-Intensive Applications*):

### 7.1 Read-your-writes (read-after-write) violation
```
User updates profile → write to primary
User refreshes page → read from lagging replica → sees old profile → "my change was lost!"
```
**Fixes:**
- Read the user's **own data** from the primary (e.g., profile owned by the user).
- After a write, route that user's reads to the primary for a time window (e.g., 10–60 s) — "sticky primary after write".
- Track the **write's log position** (LSN/GTID); read from a replica only if it has replayed past that position (Postgres `pg_last_wal_replay_lsn`, MySQL `WAIT_FOR_EXECUTED_GTID_SET`, MongoDB causal consistency sessions, Azure Cosmos DB session consistency tokens).
- Return the updated object in the write response so the UI doesn't need to re-read.

### 7.2 Monotonic reads violation
```
Read 1 hits replica A (fresh) → sees new comment
Read 2 hits replica B (more lagged) → comment disappears
```
**Fix:** route each user/session consistently to the same replica (hash user ID), or use position-based reads.

### 7.3 Consistent prefix reads violation
Observing effects before causes (an answer before its question), typically in partitioned systems where partitions replicate independently.
**Fix:** write causally related data to the same partition; causal consistency tracking.

### Monitoring lag
- Postgres: `pg_stat_replication` (write/flush/replay lag), MySQL: `Seconds_Behind_Source` (imperfect) or heartbeat tables (pt-heartbeat).
- Alert on lag; **remove lagging replicas from the read pool** automatically (proxies like ProxySQL can do this).
- Causes of lag: long-running transactions on primary, heavy writes, replica under-provisioned, long queries on replica conflicting with replay (Postgres `hot_standby_feedback`, `max_standby_streaming_delay` trade-offs), network.

---

## 8. Failover

When the primary fails, promote a replica.

### Steps
1. **Detect** failure (health checks, timeouts — risk of false positives during pauses).
2. **Choose** the new primary (most up-to-date replica; consensus among nodes or an orchestrator).
3. **Reconfigure** clients (DNS/VIP/proxy update) and other replicas to follow the new primary.
4. Prevent the old primary from accepting writes if it returns (**fencing**).

### Failover risks
| Risk | Description | Mitigation |
|---|---|---|
| **Data loss** | Async replica promoted without latest writes | Synchronous/semi-sync replica as failover target; quorum commit |
| **Split brain** | Two nodes both believe they're primary and accept writes | Fencing (STONITH), consensus-based leader election (etcd/Consul in Patroni), lease-based leadership, quorum witnesses |
| False failover | Slow primary (GC, network blip) declared dead | Reasonable detection timeouts, multiple health signals |
| Client confusion | Apps keep writing to old primary via cached DNS/connections | Short TTLs, proxies that redirect, connection resets, retries |
| Conflicting auto-increment IDs | New primary reuses IDs the old one assigned but didn't replicate (GitHub 2012 MySQL incident type) | Avoid relying on auto-increment uniqueness across failover; global ID generators |

### Tooling
| Database | HA tooling |
|---|---|
| PostgreSQL | **Patroni** (with etcd/Consul/K8s), pg_auto_failover, Stolon, CloudNativePG (Kubernetes operator), repmgr |
| MySQL | Orchestrator, MySQL InnoDB Cluster/Group Replication, MHA (legacy), Vitess |
| SQL Server | Always On Availability Groups, failover cluster instances |
| Managed | RDS Multi-AZ (sync standby, ~1–2 min failover), **Aurora** (~30 s failover, replicas share storage), Azure SQL/Flexible Server zone-redundant HA, Cloud SQL HA |

**RPO/RTO:** RPO (Recovery Point Objective) = acceptable data loss; RTO (Recovery Time Objective) = acceptable downtime. Sync replication → RPO 0; automatic failover → RTO seconds–minutes.

---

## 9. Multi-Leader Replication

Each leader accepts writes and replicates to others asynchronously.

```
Region A leader ◄────── async ──────► Region B leader
   ▲ local writes                         ▲ local writes
```
| Use case | Why |
|---|---|
| Multi-region writes with low local latency | Users write to nearest region |
| Offline clients | Each device is a "leader" (mobile apps, collaborative editors) |
| Datacenter outage tolerance | Each region operates independently |

### The core problem: write conflicts
Two leaders modify the same record concurrently → conflict detected only later.

| Conflict resolution | How | Notes |
|---|---|---|
| **Last-write-wins (LWW)** | Highest timestamp wins | Simple; **silently loses data**; clock skew issues (Cassandra, DynamoDB Global Tables, Cosmos DB default) |
| Conflict avoidance | Route all writes for a record to its "home" leader | Most practical approach (e.g., user's home region) |
| Merge / application logic | Custom resolver (Cosmos DB stored procedure resolvers, CouchDB revision trees) | App complexity |
| **CRDTs** | Data types that merge deterministically (counters, sets, maps, text) | Riak, Redis Enterprise active-active, Automerge/Yjs |
| Version vectors | Detect concurrency; keep siblings for app to resolve | Dynamo-style |

**Interview guidance:** prefer single-leader per data partition with "home region" routing; use multi-leader only when necessary and with explicit conflict handling.

---

## 10. Leaderless Replication & Quorums

Dynamo-style systems (Cassandra, ScyllaDB, Riak; DynamoDB's internal design origins).

### Quorums
- **N** = replicas per key, **W** = replicas that must acknowledge a write, **R** = replicas queried on read.
- If **W + R > N**, read and write sets overlap → a read sees at least one up-to-date replica (in the absence of edge cases).
- Typical: N=3, W=2, R=2 (`QUORUM` in Cassandra); `LOCAL_QUORUM` for multi-datacenter.
| Config | Effect |
|---|---|
| W=N, R=1 | Fast reads, writes fail if any replica down |
| W=1, R=N | Fast writes, slow reads |
| W=1, R=1 | Fast, available, **eventual** consistency (stale reads likely) |
| W=2, R=2 (N=3) | Balanced; tolerates 1 node down |

### Mechanisms keeping replicas in sync
| Mechanism | Description |
|---|---|
| **Read repair** | On read, stale replicas detected and updated |
| **Hinted handoff** | If a replica is down, another node stores the write as a "hint" and forwards it later |
| **Anti-entropy** | Background repair comparing data via **Merkle trees** (`nodetool repair`) |
| Sloppy quorums | Accept writes on non-home nodes during partitions (availability over consistency) |

### Caveats
Quorums don't guarantee linearizability (concurrent writes, LWW with clock skew, sloppy quorums, failed writes partially applied). Lightweight transactions (Paxos in Cassandra) give compare-and-set at higher cost.

---

## 11. Read Replicas in Practice

### Routing reads
| Approach | Notes |
|---|---|
| Application-level routing | Separate connection strings: `WriteDb` (primary) and `ReadDb` (replica endpoint); route queries by intent (EF Core: separate DbContexts; Spring: `@Transactional(readOnly=true)` + routing datasource) |
| Proxy-based | ProxySQL (query rules, lag-aware), Pgpool-II, HAProxy, Vitess vtgate |
| Managed reader endpoints | **Aurora reader endpoint** (load-balanced across replicas), Azure SQL read scale-out (`ApplicationIntent=ReadOnly`), Cloud SQL replicas |
| Driver-level | MySQL Connector/J load-balancing, MongoDB `readPreference=secondaryPreferred` |

### What to send to replicas
| Send to replicas | Keep on primary |
|---|---|
| Browsing/listing/search pages, public content | Reads that must reflect the user's latest write |
| Reports, analytics, exports (or a dedicated analytics replica) | Reads inside write transactions (read-modify-write) |
| Background jobs tolerant of staleness | Uniqueness checks, balance checks, inventory reservations |
| | Anything requiring strong consistency |

### Replica types by platform
| Platform | Notes |
|---|---|
| PostgreSQL streaming replicas | Physical, read-only; long queries can conflict with replay |
| MySQL replicas | Binlog-based; parallel replication to reduce lag; GTIDs for failover |
| **Amazon Aurora** | Up to 15 replicas sharing the same distributed storage volume → typically low lag (milliseconds), fast failover; **Aurora Global Database** for cross-region read replicas (~1 s lag) |
| Azure SQL Database | Read scale-out replica (Business Critical/Premium), Hyperscale named replicas, geo-replication |
| Azure Database for PostgreSQL/MySQL Flexible Server | Read replicas, cross-region replicas |
| MongoDB | Secondaries with read preferences |
| Cosmos DB / DynamoDB | Managed; consistency levels choose staleness trade-off |

### Limits of read replicas
- Don't scale **writes** (every replica replays all writes).
- Each replica holds **the full dataset** (storage doesn't scale out).
- Replication lag and the anomalies above.
- Many replicas increase primary load (WAL senders) — use cascading replication.

---

## 12. Partitioning Basics

**Partitioning** = splitting data into smaller pieces.

| Type | Description |
|---|---|
| **Vertical partitioning** | Split **columns** into separate tables (e.g., move large blobs or rarely used columns out); or split **tables** by domain into different databases (**functional partitioning**: users DB, orders DB, catalog DB — common with microservices) |
| **Horizontal partitioning** | Split **rows** across partitions by a key |
| **Within one node** (table partitioning) | DB-native partitions on a single server: Postgres declarative partitioning (range/list/hash), MySQL partitioning, SQL Server partition functions |
| **Across nodes** (**sharding**) | Partitions placed on different servers |

### Table partitioning (single node) — often underused
```sql
CREATE TABLE events (id bigint, tenant_id int, created_at timestamptz, payload jsonb)
  PARTITION BY RANGE (created_at);
CREATE TABLE events_2026_11 PARTITION OF events
  FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
```
| Benefit | Detail |
|---|---|
| **Partition pruning** | Queries filtering on the partition key scan only relevant partitions |
| Cheap data lifecycle | Drop/detach old partitions instead of massive `DELETE`s (retention policies, archiving) |
| Smaller indexes per partition | Better cache efficiency, faster maintenance |
| Tiering | Old partitions on cheaper storage |
Tools: `pg_partman` for automated time partitions; TimescaleDB hypertables for time series.

---

## 13. Sharding Strategies

**Sharding** distributes rows across multiple database servers (shards), each holding a subset. Scales **writes and storage** horizontally.

### 13.1 Range-based sharding
```
Shard 1: user_id 1 – 10M
Shard 2: user_id 10M – 20M
Shard 3: created_at 2026-01 … 2026-06
```
| Pros | Cons |
|---|---|
| Efficient range queries within a shard | **Hot spots**: monotonically increasing keys (timestamps, auto-increment IDs) send all new writes to the last shard |
| Easy to split ranges (dynamic splitting) | Uneven distribution if data is skewed |
Used by: HBase, Bigtable, Spanner, CockroachDB, TiDB, MongoDB range sharding (with automatic splits/balancing).

### 13.2 Hash-based sharding
```
shard = hash(user_id) mod N
```
| Pros | Cons |
|---|---|
| Even distribution of keys, avoids sequential hot spots | **Range queries scatter** across all shards |
| Simple | `mod N` → changing N **remaps almost all keys** (massive data movement) |
Fix for remapping: **consistent hashing** (with virtual nodes) or **fixed number of logical shards** (below).

### 13.3 Consistent hashing
Keys and nodes placed on a hash ring; key belongs to the next node clockwise; **virtual nodes** spread each physical node across the ring for balance. Adding/removing a node moves only ~1/N of keys. Used by Cassandra, DynamoDB (origins), Riak, many caches.

### 13.4 Directory-based (lookup) sharding
A lookup service/table maps keys (or key ranges, tenants) → shard.
```
tenant_id → shard
acme      → shard-07
globex    → shard-02  (large tenant → dedicated shard)
```
| Pros | Cons |
|---|---|
| **Flexible placement** (move individual tenants, dedicated shards for big customers) | Directory is a critical dependency (cache it heavily, replicate it) |
| Easy rebalancing per key | Extra lookup |
Common for **multi-tenant SaaS**.

### 13.5 Logical shards (virtual shards) mapped to physical servers — the practical favorite
```
key → logical shard: hash(key) mod 4096   (fixed forever)
logical shard → physical server: mapping table (changes when rebalancing)
  logical 0–1023    → db-1
  logical 1024–2047 → db-2 …
```
- Rebalancing = **moving whole logical shards** between servers (no rehashing of keys).
- Examples: **Instagram** (thousands of logical shards as Postgres schemas on fewer physical servers), **Notion** (hundreds of logical shards across tens of Postgres instances, later expanded), Vitess keyspace ranges, Citus shard placement, Cosmos DB/DynamoDB internal partitions.

### 13.6 Geographic / entity-based sharding
- Shard by region (EU users in EU shard) → **data residency** and latency.
- Shard by tenant (B2B SaaS), by customer, by game world, by chat server/guild.

### Strategy comparison
| Strategy | Distribution | Range queries | Rebalancing | Best for |
|---|---|---|---|---|
| Range | Can skew/hot spot | ✅ Efficient | Split/merge ranges | Time series (with care), ordered scans |
| Hash (mod N) | Even | ❌ Scatter | Painful | Avoid raw mod N |
| Consistent hashing | Even (with vnodes) | ❌ | Moves ~1/N keys | KV stores, caches |
| Directory | Controlled | Depends | Flexible per key | Multi-tenant SaaS |
| **Logical shards + mapping** | Even | ❌ (within logical shard ✅) | Move logical shards | Most self-managed sharded SQL |
| Geo | By region | Within region | Per region | Residency, latency |

---

## 14. Choosing a Shard Key

The shard key is the **most important and hardest-to-change decision**.

### Criteria
| Criterion | Explanation |
|---|---|
| **High cardinality** | Many distinct values → can spread across many shards |
| **Even distribution** of data and traffic | Avoid skew (one tenant = 40% of traffic) |
| **Query isolation** | Most queries should include the shard key → hit one shard |
| **Transaction locality** | Data that must be updated atomically together should share a shard |
| Avoid monotonic hot spots | Don't range-shard on timestamps/auto-increment for write-heavy data |
| Stability | The key value shouldn't change (changing it = moving the row) |
| Growth | Supports future scale (e.g., tenant growth) |

### Examples
| System | Good shard key | Why |
|---|---|---|
| Social app (user content) | `user_id` | Most queries are per user; user's data co-located |
| Multi-tenant SaaS / EHR platform | `tenant_id` (+ sub-key for huge tenants) | Isolation, tenant-scoped queries, data residency |
| Chat (Discord-like) | `channel_id` (+ time bucket) | Messages queried per channel by time |
| E-commerce orders | `customer_id` (customer views) or `order_id` (hash) | Depends on dominant access pattern |
| IoT telemetry | `device_id` + time bucket | Spread writes, query per device over time |
| URL shortener | hash(`short_code`) | Point lookups only |

### Hot keys / skew mitigation
| Technique | Detail |
|---|---|
| Composite keys / buckets | `channel_id + month` (Discord's bucketing), `device_id + day` |
| **Key salting** | Append random suffix 0–9 to hot keys → spread writes; reads fan out across 10 sub-keys |
| Dedicated shards for whales | Directory sharding: move big tenants to their own shards/cells |
| Caching hot reads | Celebrity profiles in cache |
| Write coalescing | Buffer counters and flush (e.g., like counts) |

---

## 15. Cross-Shard Operations

Sharding's biggest cost: anything spanning shards becomes hard.

| Operation | Challenge | Approaches |
|---|---|---|
| **Queries without the shard key** | Must query all shards (**scatter-gather**) → latency of the slowest shard, load × shards | Secondary index tables keyed by the other attribute (global index), search engine (Elasticsearch) fed by CDC, denormalized lookup tables (email → user_id) |
| **Joins across shards** | No native joins | Co-locate related data on the same shard (same shard key), denormalize, application-side joins, **reference tables replicated to all shards** (Citus reference tables, small lookup data) |
| Aggregations/analytics | Scatter-gather or impossible at scale | Stream to a data warehouse/lakehouse (CDC → Snowflake/BigQuery/Synapse/ClickHouse) |
| **Cross-shard transactions** | Atomicity across servers | Avoid by design (shard key = transaction boundary); **sagas** with compensation; 2PC (XA) — slow, blocking, coordinator failure issues; distributed SQL handles it internally |
| Unique constraints across shards | Each shard enforces locally only | Global uniqueness table (e.g., `usernames` table sharded by username), or include shard key in the unique constraint |
| Global ordering/pagination | Merge sorted results from shards | Per-shard cursors, k-way merge, time-ordered IDs |
| Schema changes | Must apply to every shard | Automated migrations (Vitess Online DDL, gh-ost, pt-online-schema-change), backward-compatible expand/contract |
| Backups & consistency snapshots | Per shard; no global point-in-time | Accept per-shard consistency or coordinated snapshots |

### Global secondary index example
```
users table sharded by user_id
users_by_email table sharded by email: (email → user_id)
Login: look up users_by_email (1 shard) → user_id → users (1 shard)
Keep in sync: write both in a saga/outbox, or derive via CDC (eventual consistency)
```
DynamoDB **GSIs** and Cosmos DB patterns do exactly this (GSIs are eventually consistent).

---

## 16. Resharding (Rebalancing)

Eventually shards fill up or get hot → move data **online** without downtime.

### Approaches
| Approach | Description |
|---|---|
| **Move logical shards** | With logical→physical mapping, copy a logical shard to a new server, catch up, switch mapping |
| Split shards | Split a range or a logical shard into two (doubling) |
| Consistent hashing node add | Stream affected key ranges to new nodes (Cassandra bootstrap, streaming) |
| Managed auto-splitting | DynamoDB, Cosmos DB, Spanner, CockroachDB, TiDB, MongoDB balancer split/move automatically |

### Online migration recipe (self-managed)
```
1. Provision target shard(s)
2. Bulk copy snapshot of data to move
3. Catch up via replication / CDC from source (binlog/WAL, Debezium)
4. (Optional) Dual-write or shadow-read to verify; compare checksums/row counts
5. Briefly block writes for the moving key range (seconds) or use routing-layer cutover
6. Flip routing (directory/mapping) to the new shard
7. Keep source read-only for rollback window; then delete moved data
```
Tools: **Vitess** (`Reshard`, `MoveTables` workflows with VReplication), Citus shard rebalancer, gh-ost for schema changes, custom tooling at Instagram/Notion/Figma.

### Planning ahead
- **Over-partition early**: thousands of logical shards on a few servers → future scaling = moving logical shards.
- Keep shard routing in a central layer (library/proxy) so apps don't hardcode topology.
- Practice resharding before you're in an emergency.

---

## 17. Global Unique IDs

Auto-increment IDs break with sharding (collisions) and failover.

| Approach | Format | Pros | Cons |
|---|---|---|---|
| **UUIDv4** | 128-bit random | No coordination | Random inserts fragment B-tree indexes (poor locality); large |
| **UUIDv7** (RFC 9562) | Timestamp + random | Time-ordered → index-friendly, no coordination | 128 bits |
| **ULID** | Timestamp + random, lexicographically sortable | Sortable, URL-safe text | Similar to UUIDv7 |
| **Snowflake-style** (Twitter) | 64-bit: 41-bit timestamp + 10-bit machine/shard ID + 12-bit sequence | Compact, time-ordered, shard ID embeddable | Needs worker ID assignment; clock skew handling |
| Instagram-style | Timestamp + logical shard ID + per-shard sequence (generated in Postgres) | Shard derivable from ID | Custom |
| DB sequences with offsets | Shard k: IDs k, k+N, k+2N… | Simple | Rigid when N changes |
| Ticket server / range allocation | Central service hands out ID blocks | Short IDs | Central dependency (mitigate with block allocation) |

**Tip:** embedding the (logical) shard ID in the ID lets you route by ID without a directory lookup.

---

## 18. Tooling & Managed Options

### Sharding layers for relational databases
| Tool | Database | Notes |
|---|---|---|
| **Vitess** | MySQL | Powers YouTube (origin), Slack, GitHub, PlanetScale; vtgate query routing, resharding workflows, online DDL |
| **Citus** | PostgreSQL | Distributed tables, reference tables, co-location; Azure Cosmos DB for PostgreSQL (verify current product naming/status) |
| ProxySQL | MySQL | Query routing, read/write split |
| Application-level sharding | Any | Library computes shard; full control, more code (Instagram, Notion, Figma's approach evolved to horizontally sharded Postgres) |
| Postgres FDW-based / pgcat / Neon / others | PostgreSQL | Emerging options; evaluate carefully |

### Natively distributed databases
| Database | Partitioning model | Notes |
|---|---|---|
| **DynamoDB** | Hash on partition key (+ sort key for ranges within a partition) | Auto-splitting partitions, adaptive capacity; design access patterns first; GSIs eventually consistent; per-partition throughput limits (hot partition awareness) |
| **Azure Cosmos DB** | Logical partitions by partition key, mapped to physical partitions | Choose high-cardinality partition key; **hierarchical partition keys** for large tenants; 20 GB logical partition limit (verify); 5 consistency levels |
| **Cassandra / ScyllaDB** | Consistent hashing on partition key; clustering columns for order within partition | Write-optimized (LSM), tunable consistency; partition size limits; query-first data modeling |
| **MongoDB** | Range or hashed shard keys; chunks balanced across shards | Resharding supported in newer versions; zone sharding for geo |
| Bigtable / HBase | Range-partitioned tablets/regions | Row key design critical (avoid sequential keys) |
| Elasticsearch/OpenSearch | Fixed primary shards per index (+ replicas) | Shard count set at index creation (reindex/split to change); index-per-time-period patterns |

---

## 19. Distributed SQL (NewSQL)

Relational semantics (SQL, ACID transactions, secondary indexes) with **automatic sharding and replication**.

| Database | Notes |
|---|---|
| **Google Spanner** | Range-sharded splits, Paxos replication, **TrueTime** (GPS/atomic clocks) for external consistency, global transactions |
| **CockroachDB** | Postgres wire-compatible, ranges replicated via Raft, serializable isolation by default, geo-partitioning |
| **YugabyteDB** | Postgres-compatible (reuses PG query layer), Raft-replicated tablets |
| **TiDB** | MySQL-compatible, TiKV (Raft) storage, HTAP with TiFlash columnar |
| Amazon Aurora DSQL | Serverless distributed SQL, multi-region active-active (newer — verify capabilities) |
| Azure SQL Hyperscale | Not sharded writes, but separates compute and storage (up to ~100 TB+), fast replicas |

### Trade-offs
| Pros | Cons |
|---|---|
| Horizontal write scale without application sharding | Higher per-transaction latency (consensus round trips; cross-region commits are slow) |
| Distributed ACID transactions | Cost; operational/learning curve |
| Automatic rebalancing, HA via consensus | Hot ranges still possible (sequential keys) |
| Geo-partitioning for residency/latency | Compatibility gaps with Postgres/MySQL features |

---

## 20. Multi-Region Databases

| Pattern | Description | Consistency / RPO |
|---|---|---|
| **Primary region + cross-region read replicas** | Writes in one region; reads local everywhere; DR failover | Async → RPO seconds; writes from far regions are slow |
| **Active-passive DR** | Standby region, promoted on disaster | RPO = replication lag; RTO minutes |
| **Geo-partitioned (home region per user/tenant)** | Each user's data lives (and is written) in their home region | Strong per partition; residency compliance; cross-region access is slow |
| **Multi-leader / multi-region writes** | Writes accepted in all regions | Conflicts (LWW/CRDT/custom) — DynamoDB Global Tables, Cosmos DB multi-write |
| **Consensus across regions** | Spanner/CockroachDB multi-region | Strong consistency; write latency ≈ cross-region RTT |

Managed examples: Aurora Global Database (~1 s replication, managed failover), Azure SQL failover groups / active geo-replication, Cosmos DB multi-region (configurable consistency), DynamoDB Global Tables, Spanner multi-region configs.

**Key question in interviews:** "Which data needs strong consistency globally?" Usually little (payments ledger, inventory) → keep that in one home region or consensus DB; replicate everything else asynchronously.

---

## 21. Worked Examples

### A. Read-heavy social/news app
```
Primary (writes) + 5 read replicas across AZs + Redis cache
Reads: feeds/profiles from cache → replicas; user's own profile from primary for 30 s after edits
Later: shard posts/users by user_id into logical shards (Instagram model) when writes/storage outgrow one primary
Analytics via CDC → warehouse (never on OLTP primary)
```

### B. Multi-tenant healthcare SaaS (EHR-like)
```
Shard key: tenant_id (hospital/clinic) → directory sharding
  - small tenants packed onto shared shards (logical shards per tenant)
  - large hospital systems on dedicated shards (or dedicated cells)
  - data residency: EU tenants on EU shards, India tenants on India-region shards
Per shard: primary + sync standby (RPO 0, zone-redundant) + async read replicas for reporting
Patient-scoped queries always include tenant_id (+ patient_id) → single-shard queries
Cross-tenant analytics: de-identified CDC feed → warehouse
IDs: UUIDv7 (index-friendly, no coordination)
Migrations: expand/contract applied per shard by automated pipeline
Rebalancing: move a tenant = copy + CDC catch-up + directory flip
```

### C. Chat messages at massive scale (Discord-style)
```
Cassandra/ScyllaDB: partition key (channel_id, bucket) where bucket = time window,
clustering by message_id (Snowflake, time-ordered) DESC
→ bounded partition sizes, per-channel time-range queries hit one partition
Hot channels: request coalescing layer in front of DB, caching recent messages
```

### D. Time-series telemetry
```
Range partition by time (daily/hourly partitions), sub-partition or shard by device_id hash
Drop old partitions for retention; downsampled rollups for long-term
Or purpose-built: TimescaleDB, InfluxDB, ClickHouse, Azure Data Explorer
```

---

## 22. Interview Usage

### Phrases to have ready
- "Before sharding, I'd tune queries and indexes, scale vertically, add pooling, caching and read replicas."
- "Read replicas scale reads, not writes or storage, and introduce replication lag."
- "For read-your-writes, I'd read from the primary right after a user's write, or wait for the replica to pass the write's log position."
- "Asynchronous failover can lose acknowledged writes, so the failover target is a synchronous standby, and fencing prevents split brain."
- "Sharding scales writes and storage; the shard key should have high cardinality, spread load evenly, and match the dominant query so most queries hit one shard."
- "I'd use thousands of logical shards mapped to fewer physical servers, so rebalancing means moving logical shards rather than rehashing keys."
- "Cross-shard queries go through a global index or a search/analytics system fed by CDC; cross-shard transactions are avoided by design or handled with sagas."
- "IDs are time-ordered UUIDv7 or Snowflake IDs rather than auto-increment."
- "Leaderless stores use quorums: with W + R > N, reads overlap the latest write."

---

## 23. Practice Questions (with short answers)

**Q1. Your database CPU is at 90% from reads. What do you do?**
Find and fix expensive queries/indexes first, add caching for hot reads, then add read replicas (routing tolerant reads there), and scale vertically if needed.

**Q2. Why don't read replicas help a write-heavy workload?**
Every replica must replay all writes; writes still go through one primary. Scale writes with batching, vertical scaling, functional partitioning or sharding.

**Q3. A user updates their profile but sees old data on refresh. Why and how do you fix it?**
Read from a lagging async replica. Route the user's reads to the primary after writes, use LSN/GTID-aware replica reads, or return the updated object from the write.

**Q4. What is split brain and how do you prevent it?**
Two nodes both acting as primary and accepting writes. Prevent with consensus-based leader election, leases, quorum witnesses and fencing the old primary.

**Q5. Synchronous vs asynchronous replication?**
Sync: no data loss on failover, higher write latency, blocked writes if the sync replica fails. Async: fast writes, lag, possible loss of recent writes on failover. Semi-sync/quorum is a common compromise.

**Q6. How do you choose a shard key?**
High cardinality, even distribution of data and traffic, present in most queries, keeps transactional data together, stable, and not monotonically increasing for range sharding.

**Q7. Why is `hash(key) mod N` problematic?**
Changing N remaps nearly all keys, requiring massive data movement. Use consistent hashing or a fixed number of logical shards with a mapping table.

**Q8. How do you query users by email when users are sharded by user_id?**
Maintain a global index table sharded by email (email → user_id), updated transactionally via outbox/saga or CDC; or use a search index.

**Q9. How do you handle a transaction that spans two shards?**
Redesign so the transaction boundary matches the shard key; otherwise use a saga with compensations; 2PC is possible but slow and fragile; or use a distributed SQL database.

**Q10. How would you reshard without downtime?**
Copy data to new shards, catch up with CDC/replication, verify, briefly pause writes for the moving range, switch routing, keep the old copy for rollback. Logical shards make this a move rather than a rehash.

**Q11. What's a hot partition and how do you fix it?**
A shard/partition receiving disproportionate traffic (celebrity user, big tenant, sequential keys). Fix with key salting/bucketing, dedicated shards for large tenants, caching, and avoiding monotonic keys.

**Q12. Explain quorum reads and writes.**
With N replicas, write to W and read from R; if W + R > N, the read set overlaps the write set so reads see the latest write (barring edge cases like concurrent writes and sloppy quorums).

**Q13. Why not use auto-increment IDs in a sharded system?**
Collisions across shards and risks during failover; use UUIDv7/ULID or Snowflake-style IDs (time-ordered for index locality, optionally embedding shard IDs).

**Q14. When would you choose a distributed SQL database over manual sharding?**
When you need horizontal write scale with ACID transactions and secondary indexes without building sharding infrastructure, and can accept higher per-transaction latency and cost.

**Q15. Multi-leader replication — what's the main problem?**
Write conflicts from concurrent updates in different leaders. Prefer conflict avoidance (home region per record); otherwise LWW (data loss risk), CRDTs or custom merge logic.

**Q16. How does table partitioning differ from sharding?**
Table partitioning splits a table into partitions on the same server (pruning, easy retention); sharding distributes partitions across servers to scale writes and storage.

---

## 24. One-Page Cheat Sheet

```
Ladder: queries/indexes → vertical → pooling → caching → read replicas → functional split →
        table partitioning → sharding → distributed SQL/NoSQL
Know: read/write ratio, QPS, data size, working set, access patterns, consistency, residency, OLTP vs OLAP
Pooling: PgBouncer (transaction mode), RDS Proxy, ProxySQL; small pools (Little's Law)
Replication: single-leader | multi-leader (conflicts: LWW, avoidance, CRDTs) | leaderless (quorums N/W/R, W+R>N,
             read repair, hinted handoff, Merkle anti-entropy)
Sync (RPO 0, latency) vs async (lag, failover loss) vs semi-sync/quorum (Raft/Paxos)
Mechanisms: statement, WAL/physical, logical/row (CDC), storage-level (Aurora, Hyperscale)
Lag anomalies: read-your-writes (primary after write, LSN/GTID wait, session tokens), monotonic reads
               (sticky replica), consistent prefix (co-locate causal data); monitor lag, eject lagging replicas
Failover: detect → elect → reconfigure → fence; risks: data loss, split brain, false failover, ID reuse;
          Patroni/CloudNativePG, Orchestrator, Multi-AZ, Aurora (~30 s); RPO/RTO
Read replicas: scale reads only; route stale-tolerant reads; strong-consistency reads on primary; Aurora reader endpoint
Partitioning: vertical/functional vs horizontal; table partitioning (pruning, drop old partitions, pg_partman)
Sharding: range (hot spots on monotonic keys), hash (scatter ranges; mod N remaps), consistent hashing (vnodes),
          directory (flexible, tenants), LOGICAL SHARDS → physical mapping (rebalance by moving), geo
Shard key: high cardinality, even load, in most queries, transaction locality, stable, non-monotonic
Hot keys: bucketing (channel_id + month), salting, dedicated shards, caching
Cross-shard: scatter-gather, global index tables/GSIs, search/warehouse via CDC, reference tables,
             avoid cross-shard txns (sagas; 2PC last resort), global uniqueness tables
Resharding: copy → CDC catch-up → verify → brief write pause → flip routing → rollback window (Vitess, Citus)
IDs: UUIDv7/ULID (sortable), Snowflake (64-bit time+machine+seq), Instagram (time+shard+seq); not auto-increment
Tools: Vitess (MySQL), Citus (Postgres), DynamoDB, Cosmos DB (partition keys, hierarchical keys),
       Cassandra/Scylla, MongoDB, Bigtable; NewSQL: Spanner, CockroachDB, YugabyteDB, TiDB, Aurora DSQL
Multi-region: primary + regional replicas, active-passive DR, geo-partitioned home regions,
              multi-writer (conflicts), consensus (latency = cross-region RTT)
```

---

### Suggested next topics (in order)
1. Consistency models & distributed transactions (CAP, PACELC, isolation levels, consensus, sagas)
2. Storage engines & database internals (B-trees vs LSM-trees, WAL, MVCC, indexing)
3. SQL vs NoSQL data modeling (DynamoDB/Cosmos/Cassandra access-pattern design)
4. Observability (OpenTelemetry, metrics, logs, traces, SLOs)
5. Classic system design walkthroughs (URL shortener, news feed, chat, payment system)
