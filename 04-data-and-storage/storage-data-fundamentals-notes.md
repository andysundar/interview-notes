# Storage & Data Fundamentals: File Systems, Block/File/Object Storage, S3, Hot/Cold Tiers, SQL vs NoSQL, OLTP vs OLAP, ACID vs BASE — System Design Notes

> Goal: fill the foundational gaps behind every storage decision in a design interview — what kind of storage to use (block, file, object), how file systems and distributed file systems work, how object storage like S3 behaves, how to tier data by temperature, and how to choose between SQL and NoSQL, OLTP and OLAP, ACID and BASE.
>
> Progression: **Storage Hierarchy → Block vs File vs Object Storage → Local File Systems → Distributed File Systems (GFS, HDFS, Colossus) → Object Storage Fundamentals → Amazon S3 Deep Dive → Hot, Warm & Cold Storage → ACID vs BASE → SQL vs NoSQL → OLTP vs OLAP → Choosing Storage in Designs → Interview Q&A**
>
> Related notes: `storage-engines-database-internals-notes.md`, `database-scaling-system-design-notes.md`, `nosql-data-modeling-notes.md`, `consistency-distributed-transactions-notes.md`, `cdn-edge-computing-system-design-notes.md`.

---

## 1. The Storage Hierarchy

| Layer | Latency | Durability | Cost per GB | Example use |
|---|---|---|---|---|
| CPU caches | ~1–10 ns | Volatile | Highest | — |
| DRAM | ~100 ns | Volatile | High | Caches, in-memory DBs |
| Local NVMe SSD | ~10–100 µs | Lost if instance dies (ephemeral) | Medium | Database data on local disks with replication, scratch space |
| Network block storage | ~0.5–2 ms | Replicated within a zone | Medium | Database volumes, VM disks |
| Network file storage | ~1–10 ms | Replicated | Medium–high | Shared files across many machines |
| **Object storage** | ~10–100 ms first byte | Extremely high (multi-zone) | **Low** | Media, backups, data lakes, logs, static assets |
| Archive storage | Minutes–hours to retrieve | Extremely high | Lowest | Compliance archives, long-term backups |

**Design rule:** keep hot, small, frequently changing data close to compute (memory, SSD, databases); push large, immutable, infrequently accessed data to object and archive storage.

---

## 2. Block vs File vs Object Storage

| | **Block storage** | **File storage** | **Object storage** |
|---|---|---|---|
| Abstraction | Raw fixed-size blocks; OS puts a file system on top | Hierarchical files and directories (POSIX-like) | Flat namespace of **objects** (data + metadata) addressed by key |
| Access | Attached to one machine (usually); SCSI/NVMe over network | Mounted by many clients (NFS, SMB) | HTTP API (`PUT`, `GET`, `DELETE`, `LIST`) |
| Mutability | In-place updates at byte/block level | In-place updates, appends, renames, locks | **Whole-object writes** (no partial in-place update; replace or multipart) |
| Latency | Lowest of network storage | Low–medium | Higher (HTTP round trips) |
| Scale | Per volume (TBs) | Per file system (PBs for scale-out systems) | **Virtually unlimited** (trillions of objects) |
| Metadata | None beyond file system | File attributes (owner, permissions, timestamps) | Rich custom metadata + tags |
| Cost | Medium–high | High | **Low** |
| Examples | AWS EBS, Azure Managed Disks, GCP Persistent Disk, SAN | AWS EFS/FSx, Azure Files/NetApp Files, GCP Filestore, NFS servers, CephFS | **Amazon S3, Azure Blob Storage, Google Cloud Storage**, MinIO, Ceph RGW |
| Best for | Databases, VM boot disks, transactional workloads | Shared app files, legacy apps needing POSIX, home directories, CMS uploads, ML training data needing file semantics | Media, backups, logs, data lakes, static websites, ML datasets, archives |

**Interview tip:** "User uploads → object storage with metadata in a database and delivery via CDN" is the default pattern. Use block storage for databases and file storage only when applications require shared POSIX semantics.

---

## 3. Local File Systems

### Core concepts
| Concept | Meaning |
|---|---|
| **Block** | Smallest unit the file system allocates (commonly 4 KB) |
| **Inode** | Metadata record for a file: size, owner, permissions, timestamps, pointers to data blocks (not the name) |
| Directory | A file mapping names → inode numbers |
| Hard link | Another name for the same inode; soft (symbolic) link = file containing a path |
| Superblock | File system-wide metadata (size, free blocks, layout) |
| **Page cache** | OS caches file data in RAM; writes go to cache first ("dirty pages") and are flushed later |
| **`fsync`** | Forces a file's data and metadata to durable storage — the basis of database durability |

### Crash consistency
A crash mid-update can leave metadata and data inconsistent.
| Technique | How | Examples |
|---|---|---|
| **Journaling** | Write intended metadata (or data) changes to a journal first, then apply; replay after crash | ext4, XFS, NTFS |
| **Copy-on-write (CoW)** | Never overwrite in place; write new blocks and atomically switch pointers; enables snapshots and checksums | ZFS, Btrfs, APFS |
| Log-structured | Append all writes sequentially | F2FS (flash) |

### Things that matter for system design
- `write()` returning doesn't mean data is on disk — only `fsync` (or `O_DSYNC`) guarantees durability.
- Many small files are slow (inode and directory overhead) → pack small objects or use object storage/databases.
- Renames are atomic within a file system → write-to-temp-then-rename pattern for safe file updates.
- Large sequential I/O ≫ random small I/O in throughput.

---

## 4. Distributed File Systems

### Google File System (GFS, 2003) — the classic design
```
Client ──metadata ops──► Single MASTER (namespace, file → chunk mapping, chunk locations, leases)
   │
   └──data reads/writes──► CHUNKSERVERS (64 MB chunks, each replicated 3×)
```
| Design choice | Reason |
|---|---|
| Large chunks (64 MB) | Fewer metadata entries, fewer client–master interactions; optimized for big sequential files |
| Single master with metadata in memory | Simple global decisions (placement, re-replication); master kept off the data path |
| 3 replicas across racks | Survive machine and rack failures |
| **Record append** (atomic append at least once) | Many producers append to the same file (logs, MapReduce outputs) |
| Relaxed consistency | Applications tolerate duplicates/padding; checksums and record IDs |
| Leases to a primary replica per chunk | Orders concurrent mutations |

### HDFS (Hadoop)
Open-source GFS-inspired design: **NameNode** (metadata) + **DataNodes** (128 MB blocks by default, 3× replication); NameNode HA with standby + shared edit log; optimized for batch analytics (write-once, read-many).

### Colossus (GFS successor at Google)
Moved metadata from a single master into a scalable distributed store (Bigtable-based), removing the master's memory and scale limits; supports far more files and smaller files; uses erasure coding for efficiency.

### Other systems
| System | Notes |
|---|---|
| CephFS | POSIX file system on Ceph's RADOS object layer |
| Lustre, GPFS (IBM Spectrum Scale) | High-performance computing (very high parallel throughput, ML training) |
| Cloud managed file services | AWS EFS/FSx (Lustre, ONTAP, Windows), Azure Files/NetApp Files, GCP Filestore |
| JuiceFS, Alluxio | File system interfaces/caching over object storage |

### Replication vs erasure coding
| | Replication (3×) | Erasure coding (e.g., Reed–Solomon 6+3) |
|---|---|---|
| Storage overhead | 200% | ~50% |
| Repair cost | Copy one replica | Read several fragments and recompute (more network/CPU) |
| Read latency | Low (any replica) | Higher for degraded reads |
| Use | Hot data | Warm/cold data at scale (object stores, Colossus, HDFS EC) |

**Trend:** data lakes moved from HDFS to **object storage** (S3/ADLS/GCS) with open table formats (Iceberg, Delta, Hudi), separating compute from storage.

---

## 5. Object Storage Fundamentals

### Data model
```
Bucket / container: "patient-documents-prod-in"
Object key: "tenant-042/patients/p-8813/2026/12/discharge-summary.pdf"  (the "/" is just part of the key)
Object: data (bytes) + system metadata (size, ETag, content-type, last-modified) + user metadata + tags
```
- **Flat namespace**: "folders" are a UI illusion over key prefixes.
- Objects are **immutable as a whole**: updates replace the object (or create a new version).
- Accessed over HTTP(S) with signed requests; massive parallelism.

### Properties
| Property | Typical behavior |
|---|---|
| Durability | Designed for extremely high durability via replication/erasure coding across zones (S3 is designed for 99.999999999% — "11 nines") |
| Availability | High (e.g., 99.9–99.99% SLAs depending on class) |
| Consistency | Major clouds now provide **strong read-after-write** consistency for object operations (S3 since Dec 2020) |
| Throughput | Scales horizontally with parallel requests and key prefixes |
| Latency | Tens of ms first byte → not for small hot random reads (put a cache/CDN/DB in front) |
| Cost | Pay per GB-month + requests + data transfer (egress) + retrieval (cold tiers) |

### Common design patterns
| Pattern | Detail |
|---|---|
| **Metadata in DB, bytes in object storage** | DB row stores key, size, checksum, owner, ACL; object storage stores content |
| **Pre-signed URLs** | Clients upload/download directly to object storage with short-lived signed URLs — app servers don't proxy large files |
| Multipart / resumable upload | Large files uploaded in parts in parallel; retry failed parts |
| CDN in front | Cache public/semi-public content near users |
| Event notifications | Object created → queue/function → thumbnailing, virus scanning, indexing |
| Content-addressed keys | Key = hash of content → deduplication, immutable caching |
| Lifecycle tiering | Move objects to cheaper tiers by age; delete after retention |
| Versioning + object lock | Recover from deletes/overwrites; immutability for compliance and ransomware protection |

---

## 6. Amazon S3 Deep Dive (applies broadly to Azure Blob and GCS)

### Basics
| Concept | Detail |
|---|---|
| Buckets | Globally unique names; created in a region |
| Object size | Up to 5 TB; single `PUT` up to 5 GB; **multipart upload** recommended above ~100 MB (parts 5 MB–5 GB, up to 10,000 parts) |
| Keys | Up to 1,024 bytes UTF-8 |
| ETag | Hash-based identifier (MD5 for simple uploads; different for multipart) → use explicit checksums (CRC32C/SHA-256) for integrity |
| Consistency | Strong read-after-write for PUTs, overwrites, DELETEs and LIST |
| **Conditional writes** | `If-None-Match: *` (create only if absent) and `If-Match` (ETag-based compare-and-swap) → simple coordination without external locks |
| Request rates | At least 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second **per prefix**; scales by spreading keys across prefixes |

### Security
| Control | Notes |
|---|---|
| **Block Public Access** | Account/bucket-level guardrails — keep on unless intentionally public |
| IAM policies + bucket policies | Least privilege; condition keys (source VPC endpoint, TLS only, tags) |
| ACLs | Legacy — disable (Object Ownership: bucket owner enforced) |
| Encryption | SSE-S3 (default), **SSE-KMS** (customer-managed keys, audit), DSSE-KMS, client-side encryption |
| Pre-signed URLs | SigV4, limited lifetime (up to 7 days; keep short) |
| VPC endpoints / PrivateLink | Private access without the Internet |
| Access Points | Per-application access policies on shared buckets |
| Logging | CloudTrail data events, server access logs |

### Data protection
| Feature | Use |
|---|---|
| **Versioning** | Keep previous versions on overwrite/delete (delete markers) |
| **Object Lock** (governance/compliance modes, legal hold) | WORM immutability — compliance retention, ransomware resilience |
| Replication (CRR/SRR) | Cross-region or same-region copies; Replication Time Control for SLA-backed replication |
| AWS Backup for S3 | Point-in-time restores |
| MFA Delete | Extra protection for deletes on versioned buckets |

### Storage classes
| Class | Use | Notes |
|---|---|---|
| **S3 Standard** | Hot, frequently accessed | Multi-AZ, low latency |
| S3 Express One Zone | Lowest latency (single-digit ms), single AZ | Analytics/ML hot data |
| **S3 Intelligent-Tiering** | Unknown/changing access patterns | Moves objects between tiers automatically (small monitoring fee) |
| S3 Standard-IA | Infrequent access, millisecond retrieval | Retrieval fees; 30-day minimum storage charge |
| S3 One Zone-IA | Reproducible infrequent data | Single AZ |
| S3 Glacier Instant Retrieval | Archive with ms access (e.g., quarterly) | 90-day minimum |
| S3 Glacier Flexible Retrieval | Archive, minutes–hours retrieval | 90-day minimum |
| S3 Glacier Deep Archive | Lowest cost, ~12+ hours retrieval | 180-day minimum |
(Azure Blob equivalents: Hot, Cool, Cold, Archive access tiers. Check current pricing and minimum durations.)

### Lifecycle policy example
```
Rule: prefix "logs/"
  - after 30 days  → Standard-IA
  - after 90 days  → Glacier Flexible Retrieval
  - after 2,555 days (7 years) → expire
  - expire noncurrent versions after 30 days
  - abort incomplete multipart uploads after 7 days
```

### Performance tips
- Parallelize: multipart uploads, byte-range GETs for large objects.
- Spread keys across prefixes for extreme request rates.
- Use CDN for downloads; Transfer Acceleration for long-distance uploads.
- Avoid LIST-heavy designs (keep an index in a database instead of listing millions of keys).
- Small-object overhead: batch small records into larger objects (Parquet files, log batches).

---

## 7. Hot, Warm & Cold Storage

### Data temperature
| Tier | Access pattern | Storage choice | Latency | Cost |
|---|---|---|---|---|
| **Hot** | Frequent reads/writes, user-facing | Memory caches, SSD databases, S3 Standard / Blob Hot | µs–ms | High |
| **Warm** | Occasional access (weekly/monthly) | Standard-IA / Blob Cool, replicas, cheaper DB tiers | ms | Medium |
| **Cold** | Rare access (quarterly/yearly) | Glacier Instant/Flexible, Blob Cold | ms–hours | Low |
| **Archive** | Compliance retention, almost never read | Glacier Deep Archive, Blob Archive, tape | Hours | Lowest |

### Designing tiering
| Consideration | Detail |
|---|---|
| Access pattern analysis | Most data cools quickly (e.g., photos and logs are read mostly in the first days) |
| **Total cost, not just storage price** | Cold tiers add retrieval fees, per-request fees and **minimum storage durations**; frequent reads from cold tiers can cost more than hot storage |
| Retrieval latency vs SLA | Archive retrieval takes hours → unsuitable for anything a user may need on demand |
| Automation | Lifecycle rules, Intelligent-Tiering, time-partitioned tables (drop/move old partitions), Kafka tiered storage |
| Rehydration flow | UX for "your file is being restored" when archived data is requested |
| Compliance | Retention requirements (e.g., medical records retention rules, financial records) and legal holds; immutable storage |
| Indexing cold data | Keep metadata/indexes hot so cold data remains findable |
| Database tiering | Recent rows in OLTP DB; older rows archived to object storage (Parquet) queryable via a warehouse/lake engine |

### Examples
| System | Tiering |
|---|---|
| Social media photos | Recent photos hot + CDN; older photos in infrequent-access tier; originals in cold storage, thumbnails hot |
| Logs/telemetry | 7–30 days searchable hot; 1 year cold object storage; delete after retention |
| Healthcare documents | Active encounters hot; closed records warm/cold; retention per regulation with immutable storage |
| Video platform | Popular videos replicated widely on CDN; long tail stored in cheaper tiers, fetched on demand |

---

## 8. ACID vs BASE

### ACID (traditional transactional databases)
| Property | Meaning |
|---|---|
| **Atomicity** | All operations in a transaction succeed or none do (rollback on failure) |
| **Consistency** | Transactions move the database from one valid state to another (constraints, invariants) |
| **Isolation** | Concurrent transactions don't interfere (degree set by isolation level) |
| **Durability** | Once committed, changes survive crashes (WAL + fsync, replication) |

### BASE (many distributed NoSQL systems)
| Property | Meaning |
|---|---|
| **Basically Available** | The system responds even during failures/partitions (possibly with stale or partial data) |
| **Soft state** | State may change over time without new input as replicas converge |
| **Eventually consistent** | If writes stop, all replicas eventually converge to the same value |

### Comparison
| | ACID | BASE |
|---|---|---|
| Priority | Correctness and consistency | Availability and scale |
| Consistency | Strong (per transaction) | Eventual (tunable in many systems) |
| Typical systems | PostgreSQL, MySQL, SQL Server, Oracle, Spanner, CockroachDB | Cassandra, DynamoDB (default reads), Riak, CouchDB, DNS, many caches |
| CAP leaning | CP (prefer consistency during partitions) | AP (prefer availability during partitions) |
| Use cases | Payments, ledgers, inventory, bookings, medical orders | Feeds, likes, analytics counters, shopping carts, telemetry, session data |

### Nuances (Staff-level)
- It's a **spectrum, not a binary**: DynamoDB offers strongly consistent reads and ACID transactions; Cassandra offers tunable consistency and lightweight transactions; Cosmos DB offers five consistency levels; Spanner/CockroachDB provide ACID at global scale (with latency costs).
- Many modern "NoSQL" databases provide **ACID within a partition/item** and BASE across partitions.
- Choose **per data type**: one product may use ACID for orders and BASE for recommendations.

---

## 9. SQL vs NoSQL

### Comparison
| Aspect | SQL (relational) | NoSQL (key-value, document, wide-column, graph) |
|---|---|---|
| Data model | Tables, rows, columns, fixed schema, relationships | Flexible: key-value, JSON documents, wide rows, graphs |
| Schema | Schema-on-write (enforced) | Schema-flexible (enforced by application or optional validation) |
| Queries | Rich SQL: joins, aggregations, ad hoc queries | Optimized for known access patterns; limited joins |
| Transactions | Multi-row/multi-table ACID | Often per item/partition; some support multi-item transactions |
| Scaling | Vertical + read replicas; sharding is harder (or distributed SQL) | **Horizontal partitioning built in** |
| Consistency | Strong by default | Often eventual by default; tunable |
| Maturity/tooling | Decades of tooling, BI integration, SQL skills | Varies by product |
| Examples | PostgreSQL, MySQL, SQL Server, Oracle; distributed SQL: Spanner, CockroachDB, YugabyteDB | DynamoDB, Cosmos DB, MongoDB, Cassandra/ScyllaDB, Redis, Neo4j |

### NoSQL families
| Type | Model | Examples | Good for |
|---|---|---|---|
| Key-value | Key → opaque value | Redis, DynamoDB (core), Memcached | Caching, sessions, simple lookups at scale |
| Document | Key → JSON document | MongoDB, Cosmos DB, Couchbase | Flexible entities read as a unit |
| Wide-column | Partition key → sorted rows of columns | Cassandra, ScyllaDB, Bigtable, HBase | High write throughput, time series |
| Graph | Nodes and edges | Neo4j, Neptune, Cosmos DB Gremlin | Relationship traversals (social, fraud, knowledge graphs) |
| Search | Inverted index | Elasticsearch, OpenSearch | Full-text and faceted search |
| Time-series | Time-ordered metrics | Prometheus, InfluxDB, TimescaleDB | Metrics, IoT |
| Vector | Embeddings + ANN index | pgvector, Pinecone, Qdrant | Semantic search, RAG |

### Decision guide
| Choose SQL when | Choose NoSQL when |
|---|---|
| Data is relational with integrity constraints | Access patterns are known and key-based |
| Transactions span multiple entities (orders, payments, bookings) | Massive scale (writes/storage) beyond a single node, needing built-in partitioning |
| Ad hoc queries, reporting, evolving query needs | Flexible or rapidly changing schemas |
| Moderate scale (most systems!) | Very high write throughput (events, telemetry) |
| Team skills and tooling favor SQL | Global distribution with tunable consistency |

**Staff-level framing:** "Default to a relational database unless a requirement — scale, write throughput, access pattern or availability — pushes me elsewhere. Large systems are usually **polyglot**: relational for transactional core, key-value/wide-column for high-volume data, search for text queries, a warehouse for analytics, connected by CDC."

---

## 10. OLTP vs OLAP

| Aspect | **OLTP** (Online Transaction Processing) | **OLAP** (Online Analytical Processing) |
|---|---|---|
| Purpose | Run the business: orders, payments, bookings | Analyze the business: reports, dashboards, BI, ML features |
| Queries | Many short reads/writes touching few rows by key | Few complex queries scanning millions–billions of rows |
| Latency | Milliseconds | Seconds–minutes (sub-second for real-time OLAP) |
| Concurrency | Thousands of concurrent transactions | Fewer concurrent heavy queries |
| Data freshness | Real time | Minutes–hours (or near real time with streaming) |
| Storage layout | **Row-oriented**, B-tree indexes | **Column-oriented**, compression, vectorized execution |
| Schema | Normalized (3NF) | Denormalized: star/snowflake schemas (fact + dimension tables), wide tables |
| Data volume | GB–TB of current state | TB–PB of history |
| Examples | PostgreSQL, MySQL, SQL Server, Aurora, DynamoDB | Snowflake, BigQuery, Redshift, Synapse/Fabric, Databricks, ClickHouse, Druid, Pinot, DuckDB |

### Moving data from OLTP to OLAP
```
OLTP databases ──CDC (Debezium/change feeds)──► streaming (Kafka) ──► lakehouse (Iceberg/Delta on object storage)
              └─ batch ETL/ELT (Airflow, dbt, Data Factory) ─────────────► warehouse ──► BI dashboards, ML
```
| Term | Meaning |
|---|---|
| ETL | Extract, transform, then load into the warehouse |
| **ELT** | Load raw data first, transform inside the warehouse (dbt) — modern default |
| Star schema | Central fact table (events/transactions) + dimension tables (customer, product, time) |
| Data lake | Raw files on object storage |
| **Lakehouse** | Data lake + table format (ACID, schema evolution, time travel) + SQL engines |
| HTAP | Hybrid systems serving both (TiDB + TiFlash, SingleStore, AlloyDB columnar engine, SQL Server columnstore) |
| Real-time OLAP | Pinot, Druid, ClickHouse for user-facing analytics with sub-second queries on fresh data |

### Why not run analytics on the OLTP database?
- Long scans compete for CPU, I/O and buffer cache with user transactions → latency spikes.
- Row layout is inefficient for column aggregations.
- Long-running queries hold back MVCC cleanup (bloat) and may block or be blocked.
- Mitigations: read replica for light reporting; CDC to a warehouse for real analytics.

---

## 11. Choosing Storage in Designs (quick reference)

| Data | Storage choice |
|---|---|
| User profiles, orders, bookings, payments | Relational DB (ACID), partitioned when needed |
| Sessions, caches, rate-limit counters | Redis/Memcached |
| High-volume events, messages, time series | Wide-column/LSM stores, time-series DBs, Kafka for streams |
| Images, videos, documents, backups | **Object storage** + metadata DB + CDN |
| Shared files for legacy apps/ML training | Managed file storage (NFS/SMB, Lustre for HPC) |
| Database volumes, VM disks | Block storage (or local NVMe with replication) |
| Full-text search | Search engine fed by CDC |
| Analytics, BI, ML training data | Lakehouse/warehouse (columnar) |
| Relationships/traversals | Graph DB |
| Embeddings | Vector index (pgvector, search engine, vector DB) |
| Compliance archives | Archive tier with immutability (object lock) |

---

## 12. Interview Usage

### Phrases to have ready
- "User uploads go to object storage via pre-signed URLs; the database stores metadata, and a CDN serves downloads."
- "Block storage backs databases, file storage is for shared POSIX access, and object storage is for large immutable data at low cost."
- "S3 is strongly consistent for read-after-write today, scales by key prefix, and supports conditional writes, versioning and object lock."
- "I'd tier data by temperature with lifecycle rules, watching retrieval fees and minimum storage durations."
- "ACID vs BASE is a spectrum; I choose per data type — ACID for money and bookings, eventual consistency for feeds and counters."
- "I default to SQL unless scale or access patterns push me to NoSQL, and I keep analytics off the OLTP database by streaming changes to a warehouse."
- "GFS used a single metadata master, large replicated chunks and record appends; Colossus distributed the metadata to remove the master bottleneck."

---

## 13. Practice Questions (with short answers)

**Q1. Block vs file vs object storage?**
Block: raw volumes attached to a machine (databases, VM disks). File: shared hierarchical POSIX files mounted by many clients. Object: flat key-addressed immutable objects over HTTP, massively scalable and cheap (media, backups, lakes).

**Q2. Why store uploads in object storage rather than a database?**
Cheaper per GB, virtually unlimited scale, high durability, CDN integration, direct client upload via pre-signed URLs; databases stay small and fast with only metadata.

**Q3. What does `fsync` guarantee and why do databases care?**
It forces data and metadata to durable storage; without it, acknowledged writes may sit in the OS page cache and be lost on power failure. Databases fsync their WAL on commit.

**Q4. Describe GFS's architecture.**
A single master holds metadata (namespace, chunk locations) in memory; chunkservers store 64 MB chunks replicated 3×; clients get metadata from the master and read/write data directly from chunkservers; record append supports concurrent producers.

**Q5. Replication vs erasure coding?**
Replication (3×) costs 200% overhead with fast reads and simple repair; erasure coding (e.g., 6+3) costs ~50% overhead with more expensive reconstruction — used for warm/cold data.

**Q6. How would you design S3 usage for a photo-sharing app?**
Pre-signed multipart uploads to a private bucket, event-triggered processing (thumbnails, scanning), metadata in DB, CDN for delivery, lifecycle rules to cheaper tiers for old originals, versioning, encryption and Block Public Access.

**Q7. When is cold storage more expensive than hot storage?**
When data is read frequently: retrieval and request fees plus minimum storage duration charges can exceed the savings.

**Q8. ACID vs BASE?**
ACID guarantees atomic, consistent, isolated, durable transactions (correctness first); BASE favors availability with soft state and eventual consistency (scale first). Many systems mix them.

**Q9. SQL or NoSQL for a new service?**
Start from data shape, access patterns, transactions and scale: relational by default for transactional, relational data; NoSQL for key-based access at very large scale, flexible schemas or extreme write volumes.

**Q10. Why separate OLTP and OLAP?**
Analytical scans hurt transactional latency and suit columnar storage; stream data via CDC/ETL into a warehouse or lakehouse optimized for analytics.

**Q11. What's a lakehouse?**
Object storage data lake plus a table format (Iceberg/Delta/Hudi) providing ACID transactions, schema evolution and time travel, queried by multiple engines.

---

## 14. One-Page Cheat Sheet

```
Hierarchy: DRAM → local NVMe → network block → network file → object → archive (cheaper, slower)
Block (EBS/Managed Disks): DB volumes, single attach, lowest latency
File (EFS/Azure Files/Filestore/NFS/SMB): shared POSIX, many clients
Object (S3/Blob/GCS): flat keys, whole-object writes, HTTP, unlimited scale, cheap, 11 nines (S3 design)
Local FS: blocks, inodes, directories, page cache, fsync for durability, journaling (ext4/XFS) vs CoW (ZFS/Btrfs),
          temp-file + atomic rename
Distributed FS: GFS (single master, 64 MB chunks ×3, record append, relaxed consistency), HDFS (NameNode/DataNodes,
                128 MB blocks), Colossus (distributed metadata), CephFS, Lustre; replication vs erasure coding
Object patterns: metadata in DB + bytes in object store, pre-signed URLs, multipart, CDN, events, lifecycle, versioning, lock
S3: buckets/keys, 5 TB objects, multipart > ~100 MB, strong read-after-write, conditional writes (If-None-Match/If-Match),
    ≥3,500 writes & 5,500 reads/s per prefix, Block Public Access, SSE-KMS, versioning, Object Lock, CRR,
    classes Standard / Express One Zone / Intelligent-Tiering / Standard-IA / One Zone-IA / Glacier IR / Flexible / Deep Archive
Tiering: hot/warm/cold/archive; total cost incl. retrieval & minimum durations; lifecycle rules; keep indexes hot
ACID (atomicity, consistency, isolation, durability) vs BASE (basically available, soft state, eventual) — a spectrum, choose per data
SQL vs NoSQL: relational integrity + ad hoc queries + multi-row ACID vs key-based access + built-in partitioning + flexible schema;
              polyglot persistence connected by CDC
OLTP (row store, short transactions, normalized) vs OLAP (columnar, scans, star schemas, warehouses/lakehouses);
     CDC/ELT pipelines; HTAP & real-time OLAP (Pinot, Druid, ClickHouse)
```
