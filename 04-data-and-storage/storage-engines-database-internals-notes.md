# Storage Engines & Database Internals: B-trees, LSM-trees, WAL, MVCC — System Design Notes

> Goal: understand how databases actually store, find, change and recover data — so you can explain performance characteristics (why writes are slow, why reads amplify, why tables bloat), choose the right database for a workload, and reason about indexing, durability and concurrency in interviews.
>
> Progression: **Why Internals Matter → Storage Hardware Basics → Data Layout (pages, rows, columns) → Hash Indexes & Log-Structured Basics → B-trees → LSM-trees → B-tree vs LSM Comparison → Write-Ahead Logging & Recovery → Buffer Pool & Caching → MVCC & Concurrency Control → Indexes in Depth → Column Stores → Query Processing → Modern Architectures (disaggregated storage) → Choosing an Engine → Interview Q&A**
>
> Related notes: `database-scaling-system-design-notes.md` (replication, sharding), `consistency-distributed-transactions-notes.md` (isolation levels, anomalies), `caching-strategies-system-design-notes.md` (Redis internals), `stream-processing-system-design-notes.md` (RocksDB state backends).

---

## 1. Why Internals Matter in System Design

| Question you'll face | Internals behind the answer |
|---|---|
| "Why use Cassandra for write-heavy telemetry?" | LSM-trees turn random writes into sequential writes |
| "Why are random UUID primary keys slow in MySQL?" | Clustered B-tree index → random inserts cause page splits and poor cache locality |
| "Why is my Postgres table 5× bigger than its data?" | MVCC dead tuples + vacuum lag (bloat) |
| "How does the database survive a crash mid-write?" | Write-ahead log + redo/undo recovery |
| "Why is a full table scan sometimes faster than an index?" | Random I/O vs sequential I/O; selectivity; cost-based optimizer |
| "Row store or column store for analytics?" | Columnar layout, compression, vectorized execution |
| "Why does fsync latency matter?" | Durable commit = log flush; group commit amortizes it |
| "How does Aurora/Hyperscale differ from classic Postgres/SQL Server?" | Log-is-the-database, disaggregated storage |

---

## 2. Storage Hardware Basics

| Medium | Random read latency (approx.) | Notes |
|---|---|---|
| CPU cache | ~1–10 ns | |
| DRAM | ~100 ns | Volatile |
| NVMe SSD | ~10–100 µs | Massive parallelism (deep queues); random ≈ OK, but sequential still cheaper |
| SATA SSD | ~100 µs | |
| Network block storage (EBS, Azure Managed Disks) | ~0.5–2 ms (varies by tier) | IOPS/throughput limits per volume; network hop |
| HDD | ~5–10 ms (seek) | Random I/O very expensive; sequential decent |
| Object storage (S3/Blob) | ~10–100 ms first byte | Cheap, durable; used for tiered storage, lakehouse |

### Key facts
- Disks read/write in **blocks/pages** (4 KB typical OS page; DB pages 4–16 KB). Reading 1 byte costs a whole page.
- **Sequential I/O ≫ random I/O** (especially HDD and network disks) → log-structured designs exploit this.
- **fsync** forces data to durable media — expensive (from tens of µs on NVMe with power-loss protection to ms on network disks). Durability costs latency.
- SSDs can't overwrite in place: they erase blocks and remap pages internally (**flash translation layer**) → device-level write amplification, wear; garbage collection pauses.
- **Torn writes**: a crash during a page write can leave a partially written page (e.g., 16 KB DB page on 4 KB device sectors) → databases protect with full-page writes or doublewrite buffers.

---

## 3. Data Layout Basics

### Pages
- Databases organize storage into fixed-size **pages** (PostgreSQL 8 KB, SQL Server 8 KB, MySQL InnoDB 16 KB, Oracle configurable).
- Page = header + array of slot pointers + records (slotted page layout) → records can move within a page without changing external references.

### Heap vs clustered organization
| Organization | Description | Examples |
|---|---|---|
| **Heap table** | Rows stored in insertion order wherever space exists; indexes point to row location (TID = page + slot) | **PostgreSQL** tables, SQL Server heaps |
| **Clustered index (index-organized table)** | Rows stored **inside the primary key B-tree leaves**, sorted by PK; secondary indexes store the PK value | **MySQL InnoDB**, SQL Server clustered indexes, Oracle IOTs |

Implications:
| Aspect | Heap (Postgres) | Clustered (InnoDB) |
|---|---|---|
| PK range scans | Random heap fetches | Sequential (rows physically ordered) |
| Secondary index lookup | Index → TID → heap page | Secondary index → PK → PK B-tree traversal (double lookup) |
| Random PK inserts (UUIDv4) | Indexes suffer but heap appends | **Page splits throughout the clustered index**, fragmentation, poor locality → prefer sequential/time-ordered keys (auto-increment, UUIDv7) |
| Row updates moving location | Index updates needed (except HOT) | Secondary indexes unaffected if PK unchanged |

### Row vs column storage
| | Row-oriented | Column-oriented |
|---|---|---|
| Layout | All columns of a row together | Each column stored separately |
| Best for | OLTP: point reads/writes of whole rows | OLAP: scans/aggregations over few columns of many rows |
| Compression | Moderate | Excellent (similar values together) |
| Examples | Postgres, MySQL, SQL Server (rowstore), Oracle | Parquet, ORC, ClickHouse, Snowflake, BigQuery, Redshift, SQL Server columnstore, DuckDB |
(Details in §12.)

---

## 4. Simplest Storage: Append-Only Logs & Hash Indexes

### Append-only log
```
db_set(key, value): append "key,value\n" to file     → O(1), sequential
db_get(key): scan file from end for last occurrence    → O(n)
```
Writes are fast; reads are slow → add an index.

### Hash index over a log (Bitcask-style, used by Riak)
- In-memory hash map: key → byte offset in the log file.
- Reads: one hash lookup + one disk seek. Writes: append + update map.
- **Compaction & merging**: log split into segments; background process rewrites segments keeping only the latest value per key; deletes via **tombstones**.
| Pros | Cons |
|---|---|
| Very fast writes and point reads | All keys must fit in memory |
| Simple crash recovery (rebuild/snapshot map) | **No range queries** |

This idea — **append, then compact in the background** — is the seed of LSM-trees.

---

## 5. B-trees

The dominant index structure in relational databases since the 1970s (Postgres, MySQL InnoDB, SQL Server, Oracle, SQLite, MongoDB WiredTiger (B-tree mode), etcd's bbolt, LMDB).

### Structure (B+ tree, the variant almost everyone uses)
```
                      [ root:  100 | 500 ]
                   /          |            \
        [ 20 | 60 ]      [ 200 | 350 ]      [ 700 | 900 ]       ← internal pages: keys + child pointers
        /   |   \          /   |   \          /   |   \
     [leaf][leaf][leaf] [leaf][leaf][leaf] [leaf][leaf][leaf]   ← leaf pages: keys + values/row pointers
       ↔     ↔     ↔      ↔     ↔     ↔      ↔     ↔            ← leaves linked for range scans
```
| Property | Detail |
|---|---|
| Pages | Each node is a page (e.g., 8–16 KB) |
| **High fan-out** | Hundreds of keys per internal page → shallow trees: **3–4 levels hold billions of rows** |
| Balanced | All leaves at the same depth → predictable O(log n) lookups |
| Sorted | Efficient **range scans** via linked leaves |
| In-place updates | Pages modified in place (with WAL for safety) |

### Operations
| Operation | How |
|---|---|
| Lookup | Root → internal pages → leaf (3–4 page reads; upper levels usually cached in memory → often 1 disk read) |
| Range scan | Find start leaf, follow sibling links |
| Insert | Find leaf; if space, insert; if full → **page split** (half the keys move to a new page, parent gets a new pointer; may cascade up) |
| Delete | Remove key; pages may become underfull (merge/rebalance or leave space — many DBs don't eagerly merge) |
| Update | Modify in place (if same size) |

### Fan-out math
```
8 KB page, ~100-byte key+pointer entries → ~80 entries/page (realistically 100–500 with small keys)
Levels:  1 → 100 ; 2 → 10,000 ; 3 → 1,000,000 ; 4 → 100,000,000 ; 5 → 10,000,000,000
```

### B-tree performance characteristics
| Aspect | Behavior |
|---|---|
| Reads | **Fast and predictable** — one path per lookup; great for point and range reads |
| Writes | Random page writes (each insert touches a leaf somewhere), plus WAL writes → **write amplification** (write a whole page + log for a small change) |
| Space | Pages often 50–70% full after splits (fragmentation); **fillfactor** settings leave room for updates |
| Sequential keys | Inserts always hit the rightmost leaf → efficient (but a **hot spot** for concurrency in very high-insert workloads) |
| Random keys | Inserts spread across leaves → more page splits, more dirty pages, worse cache hit rate |

### Concurrency in B-trees
- **Latches** (short-term locks on in-memory pages) with **latch crabbing/coupling**: lock child, release parent when safe.
- **B-link trees** (Lehman–Yao): right-sibling pointers let readers proceed during splits (used by Postgres).
- Distinguish **latches** (protect in-memory structures, microseconds) from **locks** (protect logical data for transactions).

### Variants
| Variant | Idea | Used by |
|---|---|---|
| **Copy-on-write B-tree** | Never modify pages in place; write new pages up to a new root → atomic root switch, no WAL needed, snapshots for free | LMDB, bbolt (etcd), btrfs, CouchDB |
| Bw-tree | Latch-free, delta records + mapping table | SQL Server Hekaton (in-memory OLTP) |
| B^ε-trees (fractal trees) | Buffers in internal nodes batch writes | TokuDB/PerconaFT |
| Prefix/suffix compression | Store shorter keys in internal nodes | Many engines |

---

## 6. LSM-Trees (Log-Structured Merge-Trees)

Designed for **high write throughput** by converting random writes into sequential writes (O'Neil et al., 1996; popularized by Google Bigtable, LevelDB).

### Architecture
```
Write path:
  client write ──► WAL (append, for durability)
               └──► MemTable (in-memory sorted structure: skip list / balanced tree)
                         │ when full (e.g., 64–256 MB)
                         ▼ flush (sequential write)
                   Immutable SSTable files on disk (Level 0)
                         │ background COMPACTION merges & sorts files
                         ▼
               L1 ──► L2 ──► … ──► Ln   (each level larger, e.g., 10×)

Read path:
  MemTable → immutable MemTables → L0 SSTables (newest first) → L1 … Ln
  (Bloom filters + sparse index + block cache avoid reading most files)
```

### SSTables (Sorted String Tables)
- Immutable files of **sorted key-value pairs**, split into blocks (e.g., 4–64 KB, compressed).
- Per-file **sparse index** (first key of each block) and **Bloom filter** (fast "definitely not here").
- Deletes = **tombstones** (marker records) removed during compaction after they've overtaken older values.

### Compaction strategies
| Strategy | How | Read amp | Write amp | Space amp | Used by |
|---|---|---|---|---|---|
| **Size-tiered (STCS / tiered)** | Merge SSTables of similar size into larger ones | Higher (many overlapping files) | **Lower** | Higher (needs temporary 2× space) | Cassandra default (historically), ScyllaDB, write-heavy workloads |
| **Leveled (LCS)** | Each level has non-overlapping key ranges; files merged into the next level | **Lower** (≈1 file per level) | Higher (data rewritten many times) | Lower | LevelDB, RocksDB default, Cassandra LCS for read-heavy |
| Time-window (TWCS) | Compact within time buckets; drop whole expired buckets | Good for time-ordered queries | Low | Low for TTL data | Cassandra time series |
| Universal / hybrid | Mix of tiered and leveled; per-level tuning | Tunable | Tunable | Tunable | RocksDB universal, ScyllaDB incremental/hybrid |
| FIFO | Delete oldest files | — | Minimal | — | Caches, logs with TTL |

### The RUM trade-off (Read, Update, Memory/space)
You can optimize two of **read amplification**, **write (update) amplification** and **space amplification** at the expense of the third — compaction strategy chooses the balance.

| Amplification | Meaning |
|---|---|
| **Read amplification** | Disk reads per logical read (checking many SSTables/levels) |
| **Write amplification** | Bytes written to disk per byte written by the app (WAL + flush + repeated compactions — often 10–30× in leveled LSMs) |
| **Space amplification** | Disk space used / logical data size (obsolete versions, tombstones awaiting compaction) |

### LSM performance characteristics
| Aspect | Behavior |
|---|---|
| Writes | **Very fast** — append to WAL + insert in memory; sequential flushes |
| Point reads | May check multiple levels; Bloom filters make negative lookups cheap; block cache for hot data |
| Range scans | Must merge iterators across levels (slower than B-tree) |
| Deletes | Tombstones; reads over deleted ranges can be slow until compaction ("tombstone hell" in Cassandra) |
| Compaction | Background CPU and I/O; can cause **latency spikes** and **write stalls** if it falls behind (L0 file count limits) |
| Space | Better compression (immutable, sorted blocks); temporary space for compaction |
| SSD friendliness | Sequential writes, fewer in-place overwrites |

### Where LSM-trees are used
| System | Notes |
|---|---|
| **RocksDB** (fork of LevelDB, Meta) | Embedded engine powering many systems: MyRocks (MySQL), TiKV, CockroachDB (historically; now **Pebble**, a Go LSM), Kafka Streams/Flink state, YugabyteDB DocDB (fork) |
| LevelDB | Google's original embedded LSM |
| **Cassandra, ScyllaDB** | Distributed wide-column stores |
| **HBase, Bigtable** | Range-partitioned tablets with LSM storage |
| InfluxDB (TSM), VictoriaMetrics, Prometheus TSDB (similar ideas) | Time series |
| ClickHouse MergeTree | Column-oriented parts merged in background (LSM-like) |
| Elasticsearch/Lucene | Immutable segments + merges (LSM-like inverted indexes) |
| WiredTiger | Supports LSM mode (B-tree default) |

---

## 7. B-tree vs LSM-tree Comparison

| Aspect | **B-tree** | **LSM-tree** |
|---|---|---|
| Write pattern | Random in-place page writes | Sequential appends + background merges |
| Write throughput | Good | **Excellent** |
| Point read latency | **Predictable, low** | Good with Bloom filters/cache; variable |
| Range scans | **Excellent** (sorted leaves) | Good but merges multiple sources |
| Read amplification | Low (one path) | Higher (multiple levels) |
| Write amplification | Page + WAL per change (moderate–high for small updates) | Repeated compaction rewrites (can be high) |
| Space usage | Fragmentation (partially full pages) | Obsolete versions until compaction; better compression |
| Latency predictability | More predictable | Compaction can cause spikes/stalls |
| Deletes | Immediate (space reused) | Tombstones, reclaimed later |
| Concurrency control | Latches on pages, locks | Immutable files simplify concurrency; memtable synchronization |
| Transactions | Mature (relational DBs) | Supported (RocksDB transactions, TiKV, CockroachDB) |
| Best fit | **OLTP with mixed reads/writes, range queries, strong predictability** | **Write-heavy ingestion (time series, logs, events, IoT, messaging), large datasets on SSD** |
| Examples | Postgres, MySQL InnoDB, SQL Server, Oracle, SQLite, MongoDB WiredTiger | Cassandra, ScyllaDB, RocksDB, HBase, Bigtable, TiKV, CockroachDB (Pebble) |

**Interview framing:** "For write-heavy telemetry I'd pick an LSM-based store like Cassandra or ScyllaDB because writes are sequential appends to a memtable and log. For transactional workloads with range queries and predictable read latency, a B-tree-based relational database fits better. LSMs pay with compaction and read amplification; B-trees pay with random writes and fragmentation."

---

## 8. Write-Ahead Logging (WAL) & Crash Recovery

### The WAL rule
**Before a modified data page is written to disk, the log records describing the change must be durably written first.** And a transaction is **committed** once its commit record is durable in the log.

```
Transaction:  UPDATE accounts SET balance = balance - 100 WHERE id = 1;  COMMIT;

1. Modify page in buffer pool (memory) → page becomes "dirty"
2. Append log record (LSN 1001: page P, old/new values or physical change) to WAL buffer
3. COMMIT: append commit record (LSN 1002), FLUSH WAL to disk (fsync) → acknowledge client
4. Dirty page written to data file LATER (background writer / checkpoint) — maybe minutes later
```
Why: log writes are **sequential and small**; data page writes are random and large. Commit latency = log flush, not data file writes.

| Term | Meaning |
|---|---|
| **LSN** (Log Sequence Number) | Monotonic position in the log; each page records the LSN of its last change (`pageLSN`) |
| Redo | Re-apply logged changes to bring pages up to date after a crash |
| Undo | Roll back changes from transactions that didn't commit |
| **Checkpoint** | Periodically flush dirty pages and record a point in the log from which recovery must start → bounds recovery time and allows old WAL to be recycled |
| **Group commit** | Batch many transactions' commit records into one fsync → huge throughput improvement under concurrency |

### Buffer management policies
| Policy | Meaning | Implication |
|---|---|---|
| **STEAL** | Dirty pages of uncommitted transactions may be written to disk | Need **undo** information |
| **NO-FORCE** | Committed transactions' pages need not be written at commit | Need **redo** information |
Most databases use **STEAL + NO-FORCE** (best performance) → need both redo and undo → **ARIES**.

### ARIES recovery (IBM, Mohan et al.) — the classic algorithm
1. **Analysis**: scan log from last checkpoint; determine dirty pages and active (uncommitted) transactions at crash time.
2. **Redo**: "repeat history" — reapply all logged changes (committed or not) to restore the exact pre-crash state.
3. **Undo**: roll back uncommitted transactions, writing compensation log records (CLRs) so recovery is itself crash-safe.

(PostgreSQL uses redo-only WAL — MVCC keeps old row versions, so uncommitted changes are simply invisible and later vacuumed; no undo pass needed. InnoDB uses redo logs + undo logs.)

### Torn page protection
| Database | Mechanism |
|---|---|
| PostgreSQL | **Full-page writes**: first modification of a page after a checkpoint logs the entire page image in WAL |
| MySQL InnoDB | **Doublewrite buffer**: pages written to a doublewrite area first, then to their final location |
| Others | Checksums to detect, filesystem/storage atomic writes (some cloud storage guarantees 16 KB atomicity) |

### Durability knobs (trade latency for safety)
| Database | Setting | Effect |
|---|---|---|
| PostgreSQL | `synchronous_commit = on/off/local/remote_apply` | `off`: commit returns before WAL flush → may lose last few hundred ms of commits on crash (no corruption) |
| MySQL InnoDB | `innodb_flush_log_at_trx_commit = 1/2/0` | 1: flush at each commit (durable); 2: write to OS cache, flush every second; 0: flush every second |
| MongoDB | `writeConcern j:true`, `w: majority` | Journal + replication acknowledgment |
| Redis | AOF `appendfsync always/everysec/no` | Same trade-off |
| Kafka | Relies on replication (`acks=all`, ISR) more than fsync per message | Durability via replicas |

### What else the WAL enables
| Use | How |
|---|---|
| **Replication** | Ship WAL to replicas (Postgres streaming replication; MySQL binlog is a separate logical log) |
| **Point-in-time recovery (PITR)** | Base backup + archived WAL → restore to any timestamp |
| **CDC** | Logical decoding of WAL (Postgres logical replication, Debezium) / binlog (MySQL) |
| Disaggregated storage | "The log is the database" (Aurora, Neon, Hyperscale) — §14 |

---

## 9. Buffer Pool & Caching

### Buffer pool (buffer cache)
- In-memory cache of disk pages managed by the database (InnoDB buffer pool, SQL Server buffer pool, Postgres shared_buffers + OS page cache).
- Reads: check buffer pool → if miss, read page from disk.
- Writes: modify page in memory (dirty), flushed later by background writers/checkpoints.

### Replacement policies
| Policy | Notes |
|---|---|
| LRU | Simple; vulnerable to **sequential scan pollution** |
| **Midpoint insertion / LRU with old & young sublists** | InnoDB inserts new pages in the middle; promote only if re-accessed → scan resistance |
| **Clock / clock-sweep** | Approximate LRU with usage counters (PostgreSQL) |
| LRU-K, 2Q, ARC | Track frequency + recency |
| Ring buffers for scans | Postgres uses small rings for large sequential scans/VACUUM to avoid flushing the cache |

### Double buffering
PostgreSQL relies partly on the **OS page cache** (shared_buffers typically ~25% of RAM; rest for OS cache) → pages may be cached twice. InnoDB typically uses **O_DIRECT** to bypass the OS cache and manage memory itself (buffer pool often 60–80% of RAM on dedicated hosts).

### Working set rule
Performance cliffs when the **hot working set no longer fits in memory** → every miss becomes disk I/O. Monitor buffer cache hit ratio (should be ~99%+ for OLTP), and size memory to the working set.

---

## 10. MVCC & Concurrency Control

### Why MVCC
Without MVCC, readers and writers block each other (2PL: readers take shared locks, writers exclusive locks). **Multi-Version Concurrency Control** keeps **multiple versions** of rows so:
- **Readers never block writers, writers never block readers.**
- Each transaction reads a consistent **snapshot** as of a point in time.
- Writers still conflict with writers on the same row (locks or first-committer-wins).

### How snapshots work (conceptually)
```
Each row version tagged with creating txn (and deleting/superseding txn).
Snapshot = (my txn ID, list of txns in progress at snapshot time).
A version is visible if: created by a committed txn that finished before my snapshot,
                         and not deleted by such a txn.
```

### Implementation approaches
| Approach | Where old versions live | Examples | Trade-offs |
|---|---|---|---|
| **Append new tuple versions in the main table (heap)** | Old and new versions both in table pages | **PostgreSQL** | Simple reads; **bloat**; needs **VACUUM**; index entries for each version (unless HOT) |
| **In-place update + undo log** | Latest version in table; previous versions reconstructed from **undo logs** | **MySQL InnoDB**, Oracle (undo tablespace) | Table stays compact; long-running transactions make undo grow and old reads slow (walk undo chains); purge thread cleans up |
| **Version store** | Old versions in a separate store | **SQL Server** (tempdb version store for RCSI/snapshot; Accelerated Database Recovery uses a persistent version store in the database) | Isolated growth; tempdb pressure |
| Timestamped key versions | Key + commit timestamp in a KV store | **CockroachDB, TiKV (Percolator), Spanner, FoundationDB** | Natural fit for LSM/KV; garbage collection by TTL |

### PostgreSQL MVCC in detail (frequent interview topic)
| Concept | Detail |
|---|---|
| Tuple headers | `xmin` (creating txn ID), `xmax` (deleting/updating txn ID) |
| UPDATE | = mark old tuple dead (set xmax) + insert new tuple version (new location) |
| DELETE | Set xmax; tuple remains until vacuum |
| **Dead tuples** | Versions invisible to all active transactions |
| **VACUUM** | Reclaims dead tuple space for reuse (doesn't usually shrink files); updates **visibility map** (enables index-only scans) and **free space map** |
| Autovacuum | Background daemon triggered by thresholds (`autovacuum_vacuum_scale_factor`, etc.) — tune for large/high-churn tables |
| **Bloat** | When vacuum can't keep up (or is blocked), tables/indexes grow with dead space → slower scans, more I/O |
| **Long-running transactions** | Hold back the "xmin horizon" → vacuum can't remove dead tuples created after their snapshot → bloat (also replication slots and `hot_standby_feedback` can do this) |
| **HOT (Heap-Only Tuple) updates** | If an update doesn't change indexed columns and the new version fits on the same page, no new index entries are needed → much cheaper updates; leave free space with **fillfactor** (e.g., 80–90) on update-heavy tables |
| **Transaction ID wraparound** | 32-bit txn IDs → must "freeze" old tuples via vacuum before ~2 billion transactions; if neglected, Postgres forces shutdown to prevent data loss → monitor `age(datfrozenxid)` |
| VACUUM FULL / pg_repack | Rewrite table to reclaim disk space (FULL locks the table; pg_repack works online) |

### InnoDB MVCC in detail
| Concept | Detail |
|---|---|
| Clustered index rows | Latest version stored in place, with hidden `DB_TRX_ID` and `DB_ROLL_PTR` (pointer into undo) |
| Undo logs | Store previous versions; consistent reads reconstruct older versions by walking the undo chain |
| **Read view** | Snapshot created at first read (REPEATABLE READ: per transaction; READ COMMITTED: per statement) |
| Purge | Background threads delete undo records no longer needed and remove delete-marked rows |
| History list length | Grows with long-running transactions → slower reads, bigger undo; monitor it |
| Locking reads | `SELECT … FOR UPDATE` reads the latest committed version and locks (not the snapshot) |
| Gap/next-key locks | Prevent phantoms in REPEATABLE READ for locking reads/writes |

### Write–write conflicts under MVCC
| Strategy | Behavior |
|---|---|
| Row locks for writers | Second writer waits for the first to commit/abort (Postgres, InnoDB) |
| **First-committer-wins** | Under snapshot/repeatable read, if a row you want to update was modified by a concurrent committed txn → error ("could not serialize access" in Postgres RR) → retry |
| SSI | Track read/write dependencies to also prevent write skew (Postgres SERIALIZABLE) |
| OCC (validate at commit) | Abort on conflicts; good for low contention |

### Locks vs latches (recap)
| | Locks | Latches |
|---|---|---|
| Protect | Logical database contents (rows, ranges, tables) | In-memory data structures (pages, buffer pool lists) |
| Held for | Transaction duration | Microseconds |
| Deadlock handling | Detection (wait-for graph) + victim abort, or timeouts | Avoided by ordering protocols |

### Deadlocks
- Two transactions each wait for the other's locks → DB detects cycle, aborts one (`40P01` in Postgres, error 1213 in MySQL, 1205 in SQL Server).
- Mitigate: consistent lock ordering (e.g., update rows by ascending ID), shorter transactions, appropriate indexes (fewer rows locked), retry logic.

---

## 11. Indexes in Depth

### Index types
| Index type | Structure | Good for | Examples |
|---|---|---|---|
| **B-tree** | Balanced sorted tree | Equality, range, ORDER BY, prefix LIKE | Default everywhere |
| **Hash** | Hash table | Equality only | Postgres hash indexes, memory engines |
| **GIN** (Generalized Inverted Index) | Inverted index: element → rows | Arrays, JSONB containment, full-text (`tsvector`) | Postgres |
| **GiST / SP-GiST** | Generalized search trees | Geometric/spatial (PostGIS), ranges, nearest neighbor, exclusion constraints | Postgres |
| **BRIN** (Block Range Index) | Min/max per block range — tiny | Huge, naturally ordered tables (time series by timestamp) | Postgres |
| Bitmap indexes | Bitmaps per distinct value | Low-cardinality columns in analytics | Oracle, columnar engines |
| **Inverted index** | Term → posting list of documents | Full-text search | Lucene/Elasticsearch/OpenSearch, SQL Server full-text |
| Spatial (R-tree, geohash, S2, H3) | Spatial partitioning | Geo queries ("nearby drivers") | PostGIS, MongoDB 2dsphere, Redis GEO |
| **Vector indexes** (HNSW, IVF, DiskANN) | Approximate nearest neighbor graphs/clusters | Semantic search, RAG embeddings | pgvector, Azure AI Search, OpenSearch, Pinecone, Milvus, Qdrant, SQL Server/Azure SQL vector support |
| LSM secondary indexes | Separate LSM column families/tables | Lookups by non-key attributes | Cassandra SAI/materialized views, DynamoDB GSIs (eventually consistent) |

### Index design concepts
| Concept | Explanation |
|---|---|
| **Composite index column order** | `(tenant_id, created_at)` supports `WHERE tenant_id = ? AND created_at > ?` and `WHERE tenant_id = ?`, but not `WHERE created_at > ?` alone (leftmost prefix rule). Put equality columns first, then range/sort columns |
| **Covering index / index-only scan** | Index contains all needed columns (`INCLUDE (status, total)`) → no table lookup (Postgres also needs visibility map up to date) |
| **Partial (filtered) index** | Index only rows matching a predicate (`WHERE status = 'PENDING'`) → small, fast |
| Expression index | Index on `lower(email)` |
| Unique index | Enforces uniqueness |
| Selectivity | Fraction of rows matched; low selectivity (many rows) → optimizer may prefer sequential scan |
| **Cost of indexes** | Every index slows writes (must update each), uses space and memory; unused indexes are pure cost |
| Index-organized considerations | InnoDB secondary indexes include the PK → keep PKs small |

### Why the optimizer may ignore your index
- Query returns a large fraction of the table (sequential scan cheaper than random lookups).
- Function on the column (`WHERE date(created_at) = …`) without expression index.
- Type mismatch / implicit cast; leading wildcard `LIKE '%abc'`.
- Stale statistics.
- Composite index column order doesn't match the predicate.

---

## 12. Column Stores & Analytical Engines

### Why columnar is fast for analytics
| Technique | Benefit |
|---|---|
| Read only needed columns | Scan 3 of 100 columns → ~97% less I/O |
| **Compression** (dictionary, run-length, delta, bit-packing, then LZ4/Zstd) | Similar values compress 5–20× → less I/O and memory |
| **Vectorized execution** | Process batches of values (e.g., 1,024) per operator with SIMD → CPU efficiency |
| Late materialization | Operate on compressed column data; build rows only at the end |
| **Zone maps / min-max statistics** | Skip blocks whose min/max can't match the filter (data skipping) |
| Sorting/clustering keys | Better compression and skipping (ClickHouse ORDER BY key, Snowflake clustering) |

### Writes in column stores
Columnar formats are expensive to update row by row. Common approaches:
- Batch/bulk loads (warehouses, Parquet files).
- **Write-optimized delta store + background merge** (LSM-like): ClickHouse MergeTree parts, SQL Server columnstore delta rowgroups, Vertica WOS/ROS.
- Lakehouse table formats (**Apache Iceberg, Delta Lake, Hudi, Paimon**) add ACID transactions, snapshots, schema evolution and deletes (merge-on-read or copy-on-write) on top of Parquet files in object storage.

### Examples
| Engine | Notes |
|---|---|
| Parquet / ORC | Columnar file formats (row groups → column chunks → pages) |
| **ClickHouse** | MergeTree engine, very fast real-time analytics |
| Snowflake, BigQuery, Redshift, Synapse/Fabric Warehouse, Databricks SQL | Cloud warehouses (compute/storage separated) |
| **DuckDB** | Embedded in-process analytics ("SQLite for analytics") |
| Apache Pinot, Druid | Real-time user-facing analytics |
| SQL Server columnstore indexes | Columnar inside an OLTP database (HTAP-ish) |
| TiDB TiFlash, SingleStore, AlloyDB columnar engine | **HTAP**: row store for OLTP + columnar replica for analytics |

---

## 13. Query Processing (How a Query Runs)

```
SQL text
  → Parser (syntax tree)
  → Analyzer/binder (resolve tables, columns, types, permissions)
  → Rewriter (views, rules)
  → Optimizer (cost-based: choose access paths, join order, join algorithms using statistics)
  → Execution plan
  → Executor (iterator/vectorized/compiled)
  → Storage engine (indexes, buffer pool, MVCC visibility)
```

### Cost-based optimization
- Uses **statistics**: row counts, distinct values, histograms, most common values, correlation.
- Estimates cardinalities → chooses plan with lowest estimated cost (I/O + CPU).
- **Bad estimates → bad plans** (wrong join order, nested loops over millions of rows). Keep statistics fresh (`ANALYZE`), use extended/multi-column statistics for correlated columns.
- Plan caching & **parameter sniffing** issues (SQL Server, prepared statements in Postgres): a plan good for one parameter value may be terrible for another.

### Access methods
| Method | When |
|---|---|
| Sequential/full scan | Large fraction of rows, small tables |
| Index scan | Selective predicates, ordered output |
| Index-only scan | Covering index |
| Bitmap index scan (Postgres) | Combine multiple indexes; medium selectivity; fetch heap pages in physical order |

### Join algorithms
| Algorithm | How | Best when |
|---|---|---|
| **Nested loop** (with index) | For each outer row, look up matches in inner (via index) | Small outer input, indexed inner |
| **Hash join** | Build hash table on smaller input, probe with larger | Large unsorted inputs, equality joins (memory-sensitive; spills to disk) |
| **Merge (sort-merge) join** | Sort both inputs (or use sorted indexes), merge | Large inputs already sorted; range joins |

### Execution models
| Model | Description | Used by |
|---|---|---|
| **Volcano / iterator** | Each operator `next()` returns one row | Traditional row stores (Postgres, MySQL) |
| **Vectorized** | `next()` returns a batch of column values | DuckDB, ClickHouse, Snowflake, Velox, SQL Server batch mode |
| **Compiled (code generation)** | Compile query to machine code (LLVM) | HyPer/Umbra, Spark Tungsten, Postgres JIT for expressions |

Reading plans: `EXPLAIN (ANALYZE, BUFFERS)` in Postgres, `EXPLAIN ANALYZE` in MySQL 8, actual execution plans/Query Store in SQL Server.

---

## 14. Modern Architectures: Disaggregated Storage & "The Log Is the Database"

### Traditional
Compute and storage on the same node (local or attached disks); replicas each keep full copies and replay WAL.

### Disaggregated / cloud-native
| System | Design |
|---|---|
| **Amazon Aurora** | Compute nodes send **only redo log records** to a distributed storage service (6 copies across 3 AZs, 4/6 write quorum); storage nodes apply logs to pages themselves → less network traffic, fast crash recovery (no checkpoint-driven redo on the compute node), up to 15 read replicas sharing the same storage |
| **Azure SQL Hyperscale** (Socrates) | Compute + log service (landing zone) + **page servers** (each owns a range of pages, applies log) + Azure Storage; fast backups/restores via snapshots, up to ~100+ TB |
| **Neon** (serverless Postgres), AlloyDB | Postgres compute separated from storage (safekeepers for WAL via Paxos, pageservers, object storage); branching, scale-to-zero |
| **Snowflake, BigQuery, Databricks** | Analytics: object storage + elastic compute clusters |
| CockroachDB / TiDB / Spanner | Shared-nothing distributed KV with Raft/Paxos replication per range |
| Kafka tiered storage, WarpStream | Log data offloaded to object storage |

### Benefits
- Independent scaling of compute and storage; faster failover (new compute attaches to existing storage).
- Read replicas without copying data.
- Instant snapshots/branches, fast PITR.
- Storage-level durability and replication.

### Trade-offs
- Network latency on page misses; complex internals; vendor-specific.

### Embedded & specialized engines
| Engine | Type | Use |
|---|---|---|
| **SQLite** | B-tree, single file, WAL mode | Mobile, edge, desktop, tests; increasingly server-side (LiteFS, Turso/libSQL, Cloudflare D1) |
| **RocksDB / Pebble** | LSM KV | Building block for databases and stateful stream processing |
| LMDB / bbolt | Copy-on-write B-tree (memory-mapped) | Read-heavy embedded KV, etcd |
| WiredTiger | B-tree (MongoDB) with MVCC, compression | Document DB storage |
| Redis | In-memory data structures + RDB/AOF | Cache, real-time structures |
| In-memory OLTP (SQL Server Hekaton, VoltDB, SAP HANA) | Memory-optimized structures, lock-free, logging for durability | Extreme low-latency OLTP |

---

## 15. Choosing a Storage Engine / Database

| Workload | Engine characteristics | Examples |
|---|---|---|
| General OLTP, relational integrity, transactions, range queries | B-tree + WAL + MVCC | PostgreSQL, MySQL InnoDB, SQL Server, Azure SQL, Aurora |
| Write-heavy append workloads (events, IoT, logs, messaging), huge datasets | LSM-tree, partitioned | Cassandra, ScyllaDB, Bigtable, HBase, DynamoDB-style |
| Time series | LSM/columnar, time partitioning, compression, downsampling | TimescaleDB (Postgres + chunks + columnar compression), InfluxDB, ClickHouse, Prometheus TSDB, Azure Data Explorer |
| Analytics / BI | Columnar, vectorized, compute–storage separation | Snowflake, BigQuery, Redshift, ClickHouse, DuckDB, Fabric/Synapse |
| Full-text search | Inverted indexes (Lucene segments) | Elasticsearch/OpenSearch, Azure AI Search |
| Vector search | HNSW/IVF/DiskANN | pgvector, Azure AI Search, OpenSearch, Qdrant, Milvus |
| Key-value cache, low latency | In-memory | Redis/Valkey, Memcached |
| Embedded/edge | Single-file B-tree or LSM | SQLite, RocksDB |
| Distributed SQL with horizontal writes | Raft-replicated LSM ranges + MVCC timestamps | CockroachDB (Pebble), TiDB (TiKV/RocksDB), YugabyteDB, Spanner |
| Graph traversals | Index-free adjacency / native graph storage | Neo4j, Neptune, Cosmos DB Gremlin API |

**Interview approach:** describe the workload (read/write ratio, access patterns, consistency, scale) → map to engine characteristics (B-tree vs LSM vs columnar) → pick a concrete product → mention the operational implications (vacuum, compaction, index maintenance).

---

## 16. Operational Implications (what goes wrong in production)

| Symptom | Internal cause | Remedy |
|---|---|---|
| Postgres table/index bloat, slowing queries | Dead tuples not vacuumed (autovacuum too slow, long transactions, abandoned replication slots) | Tune autovacuum per table, kill idle-in-transaction sessions, monitor slots, pg_repack |
| Postgres emergency "wraparound" vacuum | Transaction ID age near limit | Monitor `age(datfrozenxid)`, ensure freezing vacuums complete |
| MySQL slow inserts with UUIDv4 PKs | Clustered index page splits, random I/O | Sequential/time-ordered PKs (auto-increment, UUIDv7, ordered binary UUIDs) |
| MySQL growing undo / history list length | Long-running transactions | Shorten transactions, monitor |
| Cassandra read latency spikes | Too many SSTables per read, tombstones, compaction backlog | Choose compaction strategy per table, avoid delete-heavy patterns/queue-like tables, TTL with TWCS |
| RocksDB write stalls | L0 file count / pending compaction bytes thresholds | Tune compaction threads, memtable sizes, rate limiter |
| High commit latency | Slow fsync on network disks | Faster storage (provisioned IOPS, local NVMe with replication), group commit, appropriate durability settings |
| Buffer cache hit ratio drops | Working set exceeds memory | More RAM, better indexes, archive cold data, partitioning |
| Lock waits / deadlocks | Long transactions, missing indexes (lock more rows), inconsistent lock ordering | Short transactions, indexes, ordered updates, retries |
| Plan regressions | Stale statistics, parameter sniffing | ANALYZE, extended stats, plan guides/Query Store forcing, query hints sparingly |

---

## 17. Interview Usage

### Phrases to have ready
- "B-trees update pages in place and keep reads predictable with three or four levels for billions of rows; LSM-trees append to a memtable and WAL, flush sorted SSTables and compact in the background, which makes writes very fast at the cost of read and write amplification."
- "Compaction strategy trades read, write and space amplification: leveled favors reads, size-tiered favors writes."
- "Bloom filters let LSM reads skip SSTables that definitely don't contain the key."
- "The write-ahead log makes commits durable with a sequential flush; data pages are written later, and recovery replays the log from the last checkpoint."
- "Group commit amortizes fsync across many transactions."
- "MVCC keeps multiple row versions so readers don't block writers. Postgres stores old versions in the heap and needs vacuum; InnoDB keeps them in undo logs."
- "Long-running transactions are dangerous under MVCC: they block cleanup and cause bloat or undo growth."
- "In InnoDB the primary key is the clustered index, so random UUIDs cause page splits; I'd use time-ordered IDs."
- "Columnar storage wins for analytics because of column pruning, compression and vectorized execution."
- "Aurora and Hyperscale separate compute from storage and ship only the log to storage nodes."

---

## 18. Practice Questions (with short answers)

**Q1. B-tree vs LSM-tree?**
B-trees: in-place page updates, low read amplification, predictable reads and great range scans, but random writes. LSM-trees: sequential writes via memtable + WAL + SSTables with background compaction; excellent write throughput, higher read amplification and compaction overhead.

**Q2. How many levels does a B-tree need for a billion rows?**
With fan-out of a few hundred per page, about 3–4 levels; upper levels stay cached, so lookups typically need about one disk read.

**Q3. What is write amplification?**
Bytes physically written per byte of logical data written — from WAL + page writes in B-trees, and repeated compaction rewrites in LSMs (plus SSD-internal amplification).

**Q4. Why do LSM-trees use Bloom filters?**
To skip SSTables that definitely don't contain a key, avoiding disk reads for negative lookups across multiple levels.

**Q5. Leveled vs size-tiered compaction?**
Leveled: non-overlapping files per level → lower read and space amplification, higher write amplification (read-heavy). Size-tiered: merge similar-sized files → lower write amplification, higher read/space amplification (write-heavy).

**Q6. Explain write-ahead logging.**
Log records describing changes are durably written before the corresponding data pages; a commit is durable once its log record is flushed. After a crash, redo replays the log and undo rolls back incomplete transactions.

**Q7. What happens during ARIES recovery?**
Analysis (find dirty pages and active transactions since the last checkpoint), Redo (repeat history to restore the crash state), Undo (roll back uncommitted transactions with compensation records).

**Q8. Why do checkpoints exist?**
To bound recovery time and allow old WAL to be recycled by flushing dirty pages and recording a safe starting point for redo.

**Q9. How does MVCC let readers avoid blocking writers?**
Writers create new versions instead of overwriting in place (or keep old versions in undo); readers see the version visible to their snapshot, so no read locks are needed.

**Q10. Why does Postgres need VACUUM?**
Updates and deletes leave dead tuples in the heap; VACUUM reclaims their space, updates the visibility map and freezes old transaction IDs to prevent wraparound.

**Q11. How can a long-running transaction hurt a database?**
It holds back MVCC cleanup: Postgres can't remove dead tuples (bloat), InnoDB's undo history grows (slower reads), and locks may be held longer.

**Q12. Why are random UUID primary keys bad in MySQL?**
InnoDB stores rows in the clustered primary key B-tree; random keys insert into random pages, causing page splits, fragmentation, more dirty pages and cache misses. Time-ordered keys append efficiently.

**Q13. What's a covering index?**
An index containing all columns a query needs, enabling an index-only scan without fetching table rows.

**Q14. Why might a query not use an available index?**
Low selectivity (scan cheaper), functions or casts on the column, leading wildcards, wrong composite column order, or stale statistics.

**Q15. Row store vs column store?**
Row stores suit OLTP (whole-row reads/writes); column stores suit analytics (scanning few columns over many rows) with compression, data skipping and vectorized execution.

**Q16. How does Aurora differ from a traditional MySQL/Postgres deployment?**
Compute sends only redo log records to a distributed, replicated storage layer that materializes pages; replicas share storage, crash recovery is fast, and storage scales independently.

**Q17. When would you pick Cassandra over PostgreSQL?**
Very high write throughput, large datasets, simple partition-key access patterns, multi-datacenter availability and tolerance for eventual consistency; Postgres for relational queries, transactions and flexible indexing.

---

## 19. One-Page Cheat Sheet

```
Hardware: DRAM ~100 ns, NVMe ~10–100 µs, network disk ~0.5–2 ms, HDD ~5–10 ms; sequential ≫ random; fsync is costly
Pages: 8 KB (PG, SQL Server), 16 KB (InnoDB); slotted pages; torn-page protection (full-page writes, doublewrite)
Heap (Postgres) vs clustered PK (InnoDB/SQL Server): random PKs hurt clustered indexes → use UUIDv7/sequential
Log + hash index (Bitcask): fast writes/point reads, keys in memory, no ranges; compaction + tombstones
B+ tree: high fan-out, 3–4 levels for billions, sorted linked leaves, page splits, fillfactor, latch crabbing,
         B-link trees; variants: copy-on-write (LMDB/bbolt), Bw-tree, fractal trees
LSM: WAL + memtable → flush SSTables (sorted, immutable, Bloom filter, sparse index) → compaction
     (size-tiered: write-friendly; leveled: read-friendly; TWCS for time series); tombstones; write stalls
RUM: read vs write vs space amplification — pick two
B-tree = predictable reads/ranges, OLTP; LSM = write-heavy ingestion (Cassandra, Scylla, RocksDB, HBase, Pebble)
WAL: log before data; commit = log flush; LSNs; checkpoints; group commit; STEAL/NO-FORCE → redo + undo;
     ARIES: analysis → redo (repeat history) → undo (CLRs); Postgres redo-only + MVCC
Durability knobs: synchronous_commit, innodb_flush_log_at_trx_commit, Mongo j/w, Redis appendfsync
WAL enables replication, PITR, CDC (logical decoding/binlog), log-is-the-database storage
Buffer pool: LRU variants (InnoDB midpoint, PG clock-sweep), scan resistance, working set must fit; PG shared_buffers + OS cache
MVCC: readers don't block writers; snapshots; PG versions in heap (xmin/xmax, VACUUM, bloat, HOT, fillfactor,
      wraparound/freeze); InnoDB in-place + undo (read views, purge, history list); SQL Server version store;
      KV timestamps (Cockroach/TiKV/Spanner); long transactions = cleanup blockers
Write conflicts: row locks, first-committer-wins, SSI, OCC; deadlocks → ordering, short txns, retries
Indexes: B-tree, hash, GIN, GiST, BRIN, bitmap, inverted (Lucene), spatial, vector (HNSW/IVF/DiskANN);
         composite leftmost prefix (equality then range), covering/INCLUDE, partial, expression; indexes cost writes
Columnar: column pruning, compression, vectorized execution, zone maps; delta stores/merges; Parquet + Iceberg/Delta
Query processing: parse → bind → rewrite → cost-based optimize (statistics!) → execute
     joins: nested loop (small outer + index), hash (large equality), merge (sorted); Volcano vs vectorized vs compiled
Cloud-native: Aurora (redo to 6-way storage, 4/6 quorum), Hyperscale (page servers), Neon (safekeepers + pageservers)
Ops: vacuum/bloat, wraparound, UUID PK splits, undo growth, tombstones, compaction stalls, fsync latency, stale stats
```

---

### Suggested next topics (in order)
1. Deployment & release engineering (CI/CD, canary, blue/green, feature flags)
2. Multi-region & disaster recovery architecture (RPO/RTO, active-active, cells)
3. NoSQL data modeling (DynamoDB/Cosmos DB/Cassandra access-pattern design)
4. Search systems (inverted indexes, relevance, Elasticsearch/OpenSearch architecture)
5. Classic system design walkthroughs (URL shortener, chat, news feed, payments, healthcare scheduling)
