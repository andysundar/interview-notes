# Caching Strategies: System Design Notes

> Goal: know where to cache, which caching pattern to use, how to keep caches consistent with the source of truth, how to survive cache failures (stampedes, avalanches, hot keys), and how Redis works well enough to design with it confidently.
>
> Progression: **Why Cache → Where Caches Live → Read/Write Patterns → Eviction & TTLs → Invalidation → Consistency Problems & Fixes → Failure Modes (stampede, penetration, avalanche, hot keys) → Multi-Level Caching → Redis Deep Dive → Redis Scaling & HA → Memcached vs Redis → Distributed Cache Design → Observability → Use Cases → Interview Q&A**
>
> Related notes: `cdn-edge-computing-system-design-notes.md` (edge caching), `http-versions-system-design-notes.md` (HTTP caching headers), `load-balancers-proxies-system-design-notes.md` (consistent hashing).

---

## 1. Why Cache?

A cache stores **a copy of data** in a faster or closer location so future requests are served cheaper and faster.

| Benefit | Example |
|---|---|
| **Lower latency** | Redis GET ~0.2–1 ms (in-region network) vs DB query 5–50+ ms vs cross-region call 100–200 ms |
| **Reduced backend load** | 95% hit ratio → database handles 5% of reads → fewer replicas, smaller instances |
| **Higher throughput** | A Redis node handles ~100K+ simple ops/s; far more than a typical relational DB on complex queries |
| **Cost savings** | Cheaper than scaling the database or paying per-request API fees |
| **Resilience** | Serve stale data when the source is down |
| **Smoothing spikes** | Absorb read bursts (product launches, viral content) |

### Latency numbers to anchor decisions (orders of magnitude)
| Operation | Approximate time |
|---|---|
| L1 CPU cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| In-process cache lookup (hash map) | ~100 ns – 1 µs |
| Read 1 MB sequentially from memory | ~tens of µs |
| Same-AZ network round trip | ~100–500 µs |
| Redis GET (same region) | ~0.2–1 ms |
| SSD random read | ~16–100 µs |
| Typical indexed DB query | ~1–10 ms |
| Complex DB query / aggregation | 10 ms – seconds |
| Cross-region round trip | 50–250 ms |

### When NOT to cache
- Data changes on almost every read (low reuse) → hit ratio too low to justify complexity.
- Strong consistency is mandatory and staleness is unacceptable (account balances during transfers, inventory decrement at checkout) — read from the source of truth or use a cache with transactional semantics.
- Data is cheap to compute/fetch already.
- Highly sensitive data where an extra copy increases risk (PHI, secrets) — cache only with encryption, access control and short TTLs, or not at all.
- The cache would hide a database design problem (missing index, N+1 queries) — fix that first.

### The key metric: hit ratio
```
Hit ratio = hits / (hits + misses)
Effective latency = hit_ratio × cache_latency + (1 − hit_ratio) × (cache_latency + source_latency)
```
Example: cache 1 ms, DB 20 ms
- 90% hit → 0.9×1 + 0.1×21 = **3.0 ms**
- 99% hit → 0.99×1 + 0.01×21 = **1.2 ms**
DB load: 90% → 10% of reads reach DB; 99% → 1%. **Going from 90% to 99% cuts DB load 10×.**

Caching follows **Zipf / power-law access patterns** in most systems (a small fraction of keys gets most traffic) — which is why a cache much smaller than the dataset can achieve high hit ratios.

---

## 2. Where Caches Live

```
Browser / mobile app cache
   ↓
CDN / edge cache
   ↓
API gateway / reverse proxy cache (NGINX, Varnish)
   ↓
Application: in-process (L1) cache  ← per instance
   ↓
Distributed (L2) cache: Redis / Valkey / Memcached  ← shared
   ↓
Database: buffer pool, query cache, materialized views, read replicas
   ↓
OS page cache, disk cache
```

| Level | Pros | Cons |
|---|---|---|
| Client (browser/app) | Zero network | Hard to invalidate; per-user |
| CDN | Global, offloads origin | Mostly public/shared content |
| **In-process (L1)** (Caffeine, Guava, `IMemoryCache`, `HybridCache` L1) | Fastest (no network, no serialization), simple | Duplicated per instance, limited by heap, **inconsistent across instances**, lost on restart, GC pressure |
| **Distributed (L2)** (Redis, Memcached) | Shared across instances, large, consistent view across app servers | Network hop, serialization, another system to operate |
| Database-level | Transparent | Limited control; DB still does work |
| Materialized views / precomputed tables | Complex aggregations served fast | Refresh cost, staleness |

---

## 3. Caching Patterns

### 3.1 Cache-aside (lazy loading) — the default
The **application** manages the cache explicitly.
```
READ:
  value = cache.get(key)
  if value is null:                    # miss
      value = db.query(key)
      cache.set(key, value, ttl)
  return value

WRITE:
  db.update(key, newValue)
  cache.delete(key)                    # invalidate (not update) — see §6
```
| Pros | Cons |
|---|---|
| Only requested data is cached (memory-efficient) | First request is slow (miss penalty) |
| Cache failure is non-fatal — app falls back to DB | Stale data possible (race conditions, §6) |
| Works with any data source; flexible | Cache logic spread through application code |
| Simple to reason about | Stampedes on popular key expiry (§7) |

**Use when:** read-heavy workloads, general-purpose caching (most common pattern in interviews and practice).

### 3.2 Read-through
The **cache library/provider** loads from the data source on a miss (app talks only to the cache).
```
App → cache.get(key) → (miss) cache calls loader → DB → cache stores → returns
```
| Pros | Cons |
|---|---|
| Cleaner app code; loader centralized | Requires cache that supports loaders (Caffeine `LoadingCache`, .NET `HybridCache.GetOrCreateAsync`, NCache, Hazelcast, DAX for DynamoDB) |
| Easy to add single-flight (one load per key) | Same staleness characteristics as cache-aside |

### 3.3 Write-through
Every write goes **to the cache and the database synchronously** (cache layer writes to DB, or app writes both).
```
App → cache.set(key, value) → cache writes DB → ack
```
| Pros | Cons |
|---|---|
| Cache always has fresh data for written keys | Higher write latency (two writes) |
| Reads after writes hit the cache | Caches data that may never be read (wasted memory) → combine with TTL |
| Simplifies read consistency | Partial failure handling (DB write fails after cache write, or vice versa) |

**Use when:** data is read soon after being written (user profiles, session data, settings).

### 3.4 Write-behind (write-back)
Write to the cache; **asynchronously** persist to the database later (batched).
```
App → cache.set(key, value) → ack immediately
             └─ async queue → batch write → DB
```
| Pros | Cons |
|---|---|
| Very low write latency; absorbs write bursts | **Risk of data loss** if the cache fails before flushing |
| Batching/coalescing reduces DB writes (e.g., counters, view counts) | Complex: ordering, retries, idempotency, conflict handling |
| | Database lags behind (other readers of DB see stale data) |

**Use when:** high-write, loss-tolerant or reconstructable data — view/like counters, metrics, leaderboards, gaming state checkpoints. Prefer a **durable log** (Kafka, Redis Streams with AOF) as the buffer instead of plain memory.

### 3.5 Write-around
Writes go **directly to the database**, bypassing the cache; cache populated only on reads (cache-aside reads).
| Pros | Cons |
|---|---|
| Avoids filling cache with write-once data (logs, bulk imports) | Read-after-write is a miss (or stale if not invalidated) |

### 3.6 Refresh-ahead
Cache proactively refreshes **popular** entries **before** they expire.
| Pros | Cons |
|---|---|
| Hot keys never expire → no miss latency, no stampedes | Wasted work if predictions are wrong; complexity |

Implementations: Caffeine `refreshAfterWrite`, background refresh jobs, `stale-while-revalidate` semantics, probabilistic early refresh (§7).

### Pattern summary
| Pattern | Read path | Write path | Consistency | Best for |
|---|---|---|---|---|
| **Cache-aside** | App: cache → DB on miss | App: DB, then delete cache | Eventual (TTL + invalidation) | General read-heavy |
| Read-through | Cache loads on miss | (combine with any) | Eventual | Cleaner code |
| **Write-through** | Cache | Cache + DB synchronously | Stronger for written keys | Read-after-write data |
| **Write-behind** | Cache | Cache, DB async | Weak (DB lags; loss risk) | Counters, bursty writes |
| Write-around | Cache-aside | DB only | Eventual | Write-once, rarely read |
| Refresh-ahead | Cache (pre-refreshed) | — | Bounded staleness | Hot, predictable keys |

---

## 4. Eviction Policies & TTLs

### Eviction policies (when memory is full)
| Policy | Evicts | Notes |
|---|---|---|
| **LRU** (Least Recently Used) | Least recently accessed | Good general default; vulnerable to scans (one-time bulk reads evict hot data) |
| **LFU** (Least Frequently Used) | Least frequently accessed | Keeps long-term popular items; needs decay so old popularity fades |
| **W-TinyLFU** | Admission filter + LRU segments | Used by **Caffeine**; near-optimal hit ratios, scan-resistant |
| FIFO | Oldest inserted | Simple; poor hit ratio generally |
| Random | Random key | Cheap; surprisingly decent |
| TTL-based | Expired / soonest to expire | |
| ARC / 2Q / SLRU | Combine recency + frequency | Scan resistance |
| S3-FIFO, SIEVE (newer research) | FIFO-based with quick demotion | Simple and competitive with LRU in studies |

### Redis `maxmemory-policy`
| Policy | Behavior |
|---|---|
| `noeviction` | Writes fail with error when full (**default**) — appropriate when Redis is a primary datastore, dangerous for caches |
| `allkeys-lru` | Evict any key, approximate LRU — **typical cache setting** |
| `allkeys-lfu` | Evict any key, approximate LFU — good for skewed popularity |
| `volatile-lru` / `volatile-lfu` / `volatile-ttl` / `volatile-random` | Only keys **with a TTL** are eligible |
| `allkeys-random` | Random |
Redis uses **approximated LRU/LFU** (samples N keys, `maxmemory-samples`) rather than exact structures, to save memory.

### TTL design
| Guidance | Reason |
|---|---|
| Every cache entry should have a TTL (even with explicit invalidation) | Safety net for missed invalidations, bugs, schema changes |
| TTL based on **tolerable staleness**, not just change frequency | Business decides: prices 30 s? user profile 10 min? config 1 h? |
| **Add jitter** (e.g., TTL ± 10–20%) | Prevent many keys expiring simultaneously (avalanche, §7) |
| Shorter TTL for negative results (not-found) | Avoid hiding newly created data |
| Sliding vs absolute expiration | Sliding (reset on access) keeps hot data; absolute bounds staleness — sessions often use sliding with an absolute max |

---

## 5. Cache Invalidation

> "There are only two hard things in Computer Science: cache invalidation and naming things."

### Strategies
| Strategy | How | Pros | Cons |
|---|---|---|---|
| **TTL expiry** | Entries expire after a time | Simple, self-healing | Staleness up to TTL |
| **Explicit delete on write** | Write path deletes affected keys | Fresh quickly | Must know all affected keys; race conditions; failures leave stale entries |
| **Update on write** (set new value) | Write path writes new value into cache | Read-after-write hits | **Race conditions can leave older value** (concurrent writers) — delete is safer |
| **Versioned keys** | Key includes version (`user:42:v17`) or a namespace generation number (`ns:products:gen=5`) | Old entries simply become unreachable; atomic "invalidate all" by bumping generation | Extra lookup for version; old entries linger until evicted |
| **Event-driven / CDC invalidation** | DB change stream (Debezium, DynamoDB Streams, Cosmos DB change feed, SQL Server CDC, Postgres logical replication) → consumer deletes/updates cache keys | Decoupled; catches writes from any source (batch jobs, other services, manual DB fixes) | Infrastructure; lag; ordering per key |
| **Pub/Sub broadcast** | Publish invalidation messages to all app instances (Redis Pub/Sub, Kafka) | Invalidates **L1 in-process caches** across instances | At-most-once delivery (Redis Pub/Sub) → combine with short L1 TTLs |
| **Tag-based** | Associate keys with tags (`product:42`, `category:7`), invalidate by tag | Invalidate related entries together | Must maintain tag → key index (Redis sets) |

### Why delete instead of update on write?
```
Two concurrent writers, cache update approach:
  W1: db.set(x=1)          W2: db.set(x=2)
                           W2: cache.set(x=2)
  W1: cache.set(x=1)       ← cache now has stale 1, DB has 2 — until TTL!
```
Deleting is idempotent and order-insensitive: the next read reloads the latest value from the DB. (But deletes have their own races — see §6.)

### What to invalidate (derived data)
One DB row change can affect many cache entries: the entity itself, lists containing it, aggregates, search results, rendered pages.
Approaches: tags, versioned namespaces, short TTLs for derived/aggregate data, or recompute derived caches from events.

---

## 6. Consistency Problems & Fixes

Caches introduce a **second copy** of data → the system is at best **eventually consistent** between cache and database, unless carefully designed.

### Problem 1: Cache-aside read/write race (stale set after delete)
```
Time  Reader R                         Writer W
 1    cache miss for x
 2    read x from DB → old value (v1)
 3                                     update DB x = v2
 4                                     delete cache x
 5    set cache x = v1   ← STALE, persists until TTL
```
The reader's slow DB read straddles the writer's update + delete.

**Fixes:**
| Fix | How | Notes |
|---|---|---|
| **TTL** | Bounds how long stale data survives | Always do this |
| **Delayed double delete** | Delete cache, update DB, then delete again after a short delay (e.g., > typical read time, via a delayed queue) | Reduces window; not airtight |
| **Leases** (Facebook memcache) | On miss, cache gives the reader a **lease token**; a delete invalidates outstanding leases; a `set` with an invalidated lease is rejected | Prevents stale sets **and** reduces stampedes (only lease holder loads) |
| **Versioning / compare-and-set** | Store a version (DB row version, `updated_at`, LSN); only set the cache if the version is newer (Redis Lua script comparing versions, or `WATCH`/`MULTI`) | Strong protection against out-of-order sets |
| **CDC-driven cache updates** | Only the change-stream consumer writes to the cache, applying events in commit order per key | Single writer per key = no races between app instances |
| **Short TTLs for volatile data** | Accept bounded staleness | Simple |

### Problem 2: Delete fails or service crashes between DB write and cache delete
```
update DB ✔ → crash → cache delete never happens → stale until TTL
```
**Fixes:** TTL safety net; retry deletes via a reliable queue; **transactional outbox** (write "invalidate x" event in the same DB transaction, relay delivers it); CDC-based invalidation (the DB log is the source of truth for changes).

### Problem 3: Replica lag (read-your-writes violations)
```
Writer: update primary, delete cache
Reader: cache miss → reads from READ REPLICA (still old) → caches old value
```
**Fixes:** on cache miss after recent writes, read from the primary; delay the invalidation until replicas catch up (CDC from replica, or double delete); include version checks; session-level read-your-writes (route user's reads to primary for a short window after their write).

### Problem 4: Multi-level caches (L1 per instance + L2 shared)
L2 deleted, but other instances' **L1 copies** remain stale.
**Fixes:** pub/sub invalidation to all instances, short L1 TTLs (seconds), version stamps checked against L2, or only use L1 for immutable/rarely-changing data.

### Problem 5: Cross-region caches
Each region has its own cache; writes in one region must invalidate caches in all regions.
**Fixes:** replicate invalidation events (Kafka MirrorMaker, CDC per region from replicated DB), regional TTLs, route writes and strongly consistent reads to the home region. Facebook's memcache paper used **remote markers** to handle cross-region replica lag.

### Consistency levels you can promise
| Level | How to achieve |
|---|---|
| **Eventual (bounded by TTL)** | Cache-aside + TTL |
| Eventual, usually fast | Cache-aside + delete on write + CDC/outbox + TTL |
| Read-your-writes (for the writer) | Write-through for the writer's keys, or bypass cache/replicas after writes, or session stickiness to fresh data |
| Monotonic (no going backwards) | Version-checked sets |
| Strong | Don't cache, or cache within a transactional system; or use a cache that is the system of record with synchronous replication (rarely worth it) |

**Interview framing:** "The cache is a derived, eventually consistent copy. I invalidate on write via an outbox/CDC, protect against stale sets with versioned compare-and-set or leases, and keep TTLs as a safety net. Paths requiring strong consistency — like payment balance checks — read from the primary database."

---

## 7. Failure Modes & Mitigations

### 7.1 Cache stampede (thundering herd / dog-piling)
A popular key expires → thousands of concurrent requests miss simultaneously → all hit the database → DB overload → more timeouts → cascading failure.

| Mitigation | How |
|---|---|
| **Single-flight / request coalescing** | Only one request per key loads; others wait for the result (in-process: `SemaphoreSlim`/`Lazy<Task>`, Go `singleflight`, Caffeine, .NET `HybridCache` built-in stampede protection) |
| **Distributed lock** | `SET lock:key token NX PX 5000` → only lock holder loads; others wait/retry or serve stale |
| **Stale-while-revalidate** | Keep serving the old value while one request refreshes in background (store value + soft expiry; hard TTL longer) |
| **Probabilistic early expiration** (XFetch) | Each request refreshes early with probability increasing as expiry approaches: refresh if `now − δ·β·ln(rand()) ≥ expiry` (δ = recompute time) → one request refreshes early, no synchronized expiry |
| **Refresh-ahead** | Background refresh of hot keys |
| **Leases** | Cache grants one loader; others get "retry soon" |
| Never-expiring hot keys + explicit updates | For extremely hot, well-known keys |

### 7.2 Cache penetration
Requests for keys that **don't exist** (in cache or DB) always miss → every request hits the DB. Often malicious (random IDs) or buggy clients.
| Mitigation | How |
|---|---|
| **Negative caching** | Cache "not found" (null sentinel) with a short TTL (e.g., 30–60 s) |
| **Bloom filter** | Check a Bloom filter of existing IDs before querying; "definitely not present" → return 404 immediately (false positives possible, no false negatives). RedisBloom / Redis Stack, or in-process |
| Input validation & rate limiting | Reject malformed IDs; limit per-client request rates |

### 7.3 Cache avalanche
**Many keys expire at the same time** (bulk-loaded with the same TTL), or the **cache cluster fails/restarts** → massive load shift to the database.
| Mitigation | How |
|---|---|
| **TTL jitter** | Randomize TTLs |
| High availability | Replicas, cluster across AZs, fast failover |
| **Circuit breaker / rate limiting on DB path** | Protect DB; degrade gracefully (serve defaults, partial results) |
| Cache warming | Preload hot keys before traffic shifts (after deploy, failover, cold start) |
| Multi-level caching | L1 absorbs load if L2 is down |
| Request coalescing | Reduce duplicate loads |

### 7.4 Hot keys
One key (celebrity profile, flash-sale item, global config) gets enormous traffic → a single Redis shard (single-threaded command execution) saturates its CPU or network.
| Mitigation | How |
|---|---|
| **L1 local cache** for hot keys | Each app instance holds a copy for a few seconds |
| **Key replication / splitting** | Store `hot:item:42:{1..N}` copies on different shards; read a random copy; write all copies |
| Read replicas | Spread reads (with replica staleness) |
| Hot key detection | `redis-cli --hotkeys` (with LFU policy), monitoring, client-side sampling |
| Shard by sub-key | For hot collections (e.g., split a huge leaderboard) |

### 7.5 Big keys
Huge values (MB-sized strings, sets/hashes with millions of members) → slow commands block Redis (single-threaded), network spikes, slow replication/migration, eviction stalls.
| Mitigation | How |
|---|---|
| Keep values small (KBs) | Compress, store references, split into chunks |
| Avoid O(N) commands on large collections | Use `SCAN`/`HSCAN`/`SSCAN`, paginate, `ZRANGE` with limits |
| Delete large keys asynchronously | `UNLINK` instead of `DEL`, `lazyfree-*` settings |
| Detect | `redis-cli --bigkeys`, `MEMORY USAGE` |

### 7.6 Cache becomes a hard dependency
If the app can't function without the cache (e.g., DB can't handle the full load), a cache outage = full outage.
**Mitigations:** capacity plan the DB for degraded mode, or rate-limit/shed load when the cache is down; circuit breakers; fallback values; multi-AZ cache HA; avoid "cache as primary database" unless designed for durability.

### 7.7 Inconsistent serialization / schema changes
Deploying a new code version that reads old cached object shapes → deserialization errors.
**Mitigations:** version cache keys by schema (`user:v3:42`), tolerant readers, or flush the namespace by bumping a generation number.

---

## 8. Multi-Level (Tiered) Caching

```
Request → L1 (in-process, ~µs, seconds TTL) → L2 (Redis, ~ms, minutes TTL) → DB
                ▲                                  │
                └──── invalidation via Pub/Sub ────┘
```

| Aspect | Guidance |
|---|---|
| L1 TTL | Short (1–30 s) unless data is immutable |
| L1 size | Bounded (entry count or memory), W-TinyLFU/LRU |
| Invalidation | Pub/Sub broadcast to all instances + short TTL safety net |
| Good L1 candidates | Config, feature flags, reference data, hot keys, permission sets |
| Poor L1 candidates | Frequently changing per-user data |

### Implementations
| Platform | Library |
|---|---|
| **.NET** | **`HybridCache`** (.NET 9+): L1 (`IMemoryCache`) + L2 (`IDistributedCache`, e.g., Redis), built-in stampede protection, serialization, tag-based invalidation; FusionCache (open source) adds fail-safe (serve stale), backplane for L1 sync, soft/hard timeouts |
| Java | Caffeine (L1) + Redis (Redisson, Lettuce); Spring Cache abstraction; J2Cache |
| Go | ristretto / groupcache (with singleflight) + go-redis |
| Node | lru-cache + ioredis |

---

## 9. Redis Deep Dive

Redis is an **in-memory data structure server** used as a cache, session store, message broker, rate limiter, leaderboard engine, and sometimes as a primary database.

> Licensing/ecosystem note: Redis moved away from the BSD license in 2024 (RSAL/SSPL), prompting the Linux Foundation fork **Valkey** (adopted by AWS ElastiCache/MemoryDB, Google Memorystore and others); Redis 8 later added an AGPLv3 option. Valkey and Redis remain largely protocol-compatible. Other compatible engines: **Dragonfly** (multi-threaded), **KeyDB**, **Garnet** (Microsoft Research, .NET-based). Verify current licensing/offerings before choosing.

### 9.1 Architecture
| Aspect | Detail |
|---|---|
| In-memory | All data in RAM (optionally persisted) |
| **Single-threaded command execution** | Commands run one at a time on the main thread → **every command is atomic**; no locks needed; a slow command blocks everyone |
| I/O threads | Since Redis 6, network read/write can use multiple threads; command execution remains single-threaded |
| Event loop | epoll/kqueue-based, handles tens of thousands of connections |
| Throughput | ~100K–1M+ ops/s per instance depending on command mix, pipelining, value size, hardware |
| Protocol | RESP (RESP3 in Redis 6+) |

**Implication:** avoid O(N) commands on large data (`KEYS *`, `SMEMBERS` on huge sets, `HGETALL` on huge hashes, `FLUSHALL` sync) in production — use `SCAN`, pagination, `UNLINK`.

### 9.2 Data structures and use cases
| Type | Key commands | Use cases |
|---|---|---|
| **String** (binary-safe, ≤512 MB) | `GET`, `SET` (`EX`, `PX`, `NX`, `XX`), `INCR`, `MGET` | Cached objects (JSON/protobuf), counters, distributed locks, rate limit counters |
| **Hash** | `HSET`, `HGET`, `HINCRBY`, `HGETALL` | Objects with fields (user profile), partial updates, per-field counters |
| **List** | `LPUSH`, `RPOP`, `LRANGE`, `BLPOP`, `LTRIM` | Queues (simple), recent items (latest N activities), timelines |
| **Set** | `SADD`, `SISMEMBER`, `SINTER`, `SCARD` | Unique visitors, tags, friend sets, set operations |
| **Sorted Set (ZSet)** | `ZADD`, `ZRANGE`, `ZREVRANGE`, `ZRANK`, `ZINCRBY`, `ZRANGEBYSCORE` | **Leaderboards**, priority queues, time-indexed data, sliding-window rate limiting, delayed jobs |
| **Bitmap** | `SETBIT`, `GETBIT`, `BITCOUNT` | Daily active users (bit per user ID), feature flags per user |
| **HyperLogLog** | `PFADD`, `PFCOUNT`, `PFMERGE` | Approximate unique counts (~0.81% error) in **12 KB** regardless of cardinality |
| **Geospatial** | `GEOADD`, `GEOSEARCH` | Nearby drivers/stores |
| **Streams** | `XADD`, `XREADGROUP`, `XACK`, `XCLAIM` | Append-only log with **consumer groups** (Kafka-lite), event sourcing, job queues with acknowledgments |
| **Pub/Sub** | `PUBLISH`, `SUBSCRIBE` | Fire-and-forget broadcast (cache invalidation, chat fan-out); **no persistence, at-most-once** |
| Modules / Redis Stack (JSON, Search, Bloom, TimeSeries, vector search) | `JSON.SET`, `FT.SEARCH`, `BF.ADD`, vector similarity | Document queries, full-text, Bloom filters, time series, **vector search for RAG** |

### 9.3 Expiration
- `EXPIRE`, `PEXPIRE`, `SET key val EX 60`, `TTL`.
- Expired keys removed **lazily** (on access) + **actively** (background sampling of keys with TTLs).
- TTLs are per key (Redis 7.4+ adds per-field TTL in hashes).

### 9.4 Atomicity tools
| Tool | Purpose | Notes |
|---|---|---|
| Single commands | Atomic by design | `INCR`, `SET NX`, `GETDEL`, `ZINCRBY` |
| **Lua scripts** (`EVAL`) / **Functions** (Redis 7+) | Multi-step atomic logic (compare-and-set with version, rate limiter, lock release) | Script runs atomically — keep it short |
| `MULTI`/`EXEC` | Queue commands, execute together | No rollback on errors; no conditional logic |
| `WATCH` | Optimistic locking with MULTI/EXEC | Transaction aborts if watched key changed |
| **Pipelining** | Send many commands without waiting for each reply | Cuts RTTs dramatically (not atomic) — huge throughput win |

### 9.5 Persistence
| Mode | How | Trade-off |
|---|---|---|
| None | Pure cache | Data lost on restart |
| **RDB snapshots** | Periodic fork + dump to disk | Compact, fast restarts; **lose data since last snapshot**; fork can cause latency spikes/memory doubling (copy-on-write) on large instances |
| **AOF** (append-only file) | Log every write; `appendfsync always / everysec / no` | `everysec` → lose ≤ ~1 s; larger files; background rewrite |
| RDB + AOF | Hybrid (AOF with RDB preamble) | Common for durability |

For a **pure cache**, persistence is often off (or RDB only, for faster warm restarts). For sessions/queues/primary data, use AOF + replicas — or a durable Redis-compatible service (e.g., AWS **MemoryDB** with a multi-AZ transaction log).

### 9.6 Replication
- **Asynchronous** primary → replica replication.
- Replicas serve reads (stale by replication lag).
- **Failover can lose acknowledged writes** (writes not yet replicated). `WAIT numreplicas timeout` forces a write to reach N replicas, but still isn't a full consensus guarantee.
- Lesson: **Redis (classic) is not a strongly consistent store**. Design accordingly (caches: fine; ledgers: no).

### 9.7 Distributed locks with Redis
```
Acquire:  SET lock:order:42 <random-token> NX PX 30000
Release:  Lua: if GET lock == token then DEL lock   (never delete someone else's lock)
```
- Good for **efficiency** (avoid duplicate work, e.g., stampede protection, single cron runner).
- **Not safe for correctness** on its own: process pauses (GC), clock issues, or failover can let two holders believe they own the lock. Martin Kleppmann's critique of **Redlock** (multi-node algorithm) recommends **fencing tokens** (monotonically increasing token checked by the protected resource) or a consensus system (ZooKeeper, etcd) for correctness-critical locks.

### 9.8 Memory management
- Plan memory = data + overhead (keys, pointers, encodings ~ tens of bytes per key) + replication buffers + fork copy-on-write headroom (for RDB/AOF rewrite) → keep usage ≤ ~70–75% of RAM if persistence is on.
- Small hashes/lists/sets/zsets use compact encodings (listpack) → group small objects into hashes for memory efficiency.
- **Fragmentation**: `INFO memory` → `mem_fragmentation_ratio`; `activedefrag yes`.
- Use short key names in very large datasets; compress large values (LZ4, Snappy, zstd).

### 9.9 Client best practices
| Practice | Why |
|---|---|
| Connection pooling / multiplexing (StackExchange.Redis multiplexes on one connection; Lettuce too) | Avoid connection storms |
| Pipelining / batching (`MGET`, pipelines) | Fewer round trips |
| Timeouts (connect, command) | Don't hang requests on cache problems |
| Treat cache errors as misses (cache-aside) | Cache failure shouldn't fail the request |
| Serialization: compact formats (MessagePack, protobuf) | Smaller values, faster |
| Key naming convention: `service:entity:id[:field]` (`orders:order:42`) | Readability, scanning, ACL prefixes |
| Avoid `KEYS`; use `SCAN` | `KEYS` blocks the server |
| Use TLS + AUTH/ACLs | Security (see §12) |

---

## 10. Redis Scaling & High Availability

### Deployment modes
| Mode | How | Use |
|---|---|---|
| Standalone | Single instance | Dev, small caches |
| **Primary + replicas + Sentinel** | Sentinel processes monitor, elect, and fail over; clients discover the primary via Sentinel | HA for datasets that fit on one node |
| **Redis Cluster** | Data sharded across multiple primaries, each with replicas; built-in failover | Horizontal scaling (memory + throughput) |
| Proxy-based sharding | Twemproxy, Envoy Redis proxy, cloud proxies | Legacy or client-agnostic sharding |
| Managed | AWS ElastiCache (Redis OSS/Valkey) & MemoryDB, Azure Cache for Redis / Azure Managed Redis, Google Memorystore, Redis Cloud | Offload ops; multi-AZ |

### Redis Cluster details
- Key space split into **16,384 hash slots**: `slot = CRC16(key) mod 16384`; each primary owns a range of slots.
- Clients cache the slot → node map; wrong node responds **`MOVED`** (permanent) or **`ASK`** (during migration) redirects.
- **Multi-key operations** (MGET, transactions, Lua) only work if all keys are in the **same slot** → use **hash tags**: `{user:42}:profile` and `{user:42}:cart` hash only `user:42` → same slot. Beware creating hot slots with overly broad hash tags.
- Resharding moves slots between nodes online.
- Failover: replicas promoted when a majority of primaries agree a primary is down.
- Limitation: a single hot key still lives on one shard (cluster doesn't fix hot keys).

### Scaling options
| Bottleneck | Solution |
|---|---|
| Memory | Cluster sharding, data compression, eviction, smaller values |
| Read throughput | Read replicas (accept lag), L1 caching, hot key replication |
| Write throughput | More shards (cluster), pipelining |
| Single hot key | L1 cache, key splitting/replication |
| Connections | Multiplexing clients, proxies |
| Cross-region | Active-passive replication (Global Datastore), **active-active CRDT-based** geo-replication (Redis Enterprise / Azure Managed Redis Enterprise tiers) — conflict resolution semantics apply |

### Sizing example
```
Cache 50M user profiles × ~1 KB value + ~100 B overhead ≈ 55 GB
+ 25% headroom (fragmentation, buffers, growth) ≈ 70 GB
→ Redis Cluster: 6 shards × ~12 GB each (+ 1 replica per shard across AZs)
Throughput: 200K reads/s ÷ 6 shards ≈ 33K/s per shard → comfortable (headroom for hot keys)
```

---

## 11. Redis vs Memcached

| Aspect | Redis / Valkey | Memcached |
|---|---|---|
| Data model | Rich data structures | Simple key → blob |
| Threading | Single-threaded execution (+ I/O threads) | **Multi-threaded** → scales vertically on many cores |
| Persistence | RDB/AOF | None |
| Replication / HA | Replicas, Sentinel, Cluster | None built in (client-side sharding; some managed services add HA features) |
| Max value | 512 MB | 1 MB default (configurable) |
| Eviction | Configurable policies | LRU (slab-based) |
| Pub/Sub, streams, scripting, transactions | ✅ | ❌ |
| Memory efficiency for simple blobs | Good | Very good (slab allocator) |
| Sharding | Redis Cluster or client | **Client-side consistent hashing** |
| Best fit | General-purpose cache + data structures (counters, leaderboards, locks, rate limiters, queues) | Pure, simple, very large, multi-threaded object cache (Facebook's memcache fleet) |

**Default interview answer:** Redis/Valkey, unless you only need a simple, massively scaled blob cache and want multi-threaded vertical scaling.

---

## 12. Security & Compliance

| Concern | Practice |
|---|---|
| Network exposure | Never expose Redis to the Internet; private subnets/VNet, security groups, Private Link |
| Authentication | `AUTH` / **ACLs** (Redis 6+) per application with least privilege (key prefixes, command restrictions) |
| Encryption | TLS in transit; encryption at rest (managed services) |
| Dangerous commands | Rename/disable `FLUSHALL`, `CONFIG`, `KEYS`, `DEBUG` via ACLs |
| Sensitive data | Avoid caching PHI/PII/secrets where possible; if needed, encrypt values, short TTLs, audit access, ensure compliant service (HIPAA-eligible/BAA) |
| Multi-tenant caches | Include tenant ID in keys; ACLs or separate instances for isolation; never let tenant A read tenant B's keys |
| Cache poisoning | Validate data before caching; don't cache responses based on untrusted inputs |

---

## 13. Observability

| Metric | Why |
|---|---|
| **Hit ratio** (overall and per key prefix) | Effectiveness |
| Latency p50/p99 (client-side and server-side) | Detect slow commands, network issues |
| `evicted_keys`, `expired_keys` | Memory pressure, TTL behavior |
| Memory used / maxmemory, fragmentation ratio | Capacity |
| CPU (main thread) | Single-thread saturation |
| Connected clients, rejected connections | Connection storms |
| Replication lag, failovers | HA health |
| **SLOWLOG**, `LATENCY DOCTOR` | Slow commands |
| Hot keys / big keys reports | Imbalance |
| DB load on cache misses | Impact of cache failures |
| Network bandwidth | Big values, hot keys |

Client-side instrumentation with **OpenTelemetry** (Redis client spans: command, key prefix — avoid full keys if they contain PII).

---

## 14. Common Use Cases (with designs)

| Use case | Design |
|---|---|
| **Database query/object cache** | Cache-aside, TTL + delete on write, versioned keys, single-flight |
| **Session store** | Redis hash per session, sliding TTL, replicas + AOF; or signed JWT cookies to avoid server state |
| **Rate limiting** | Fixed window: `INCR` + `EXPIRE`; **sliding window log**: ZSet of timestamps (`ZADD`, `ZREMRANGEBYSCORE`, `ZCARD`) in a Lua script; **token bucket** in Lua; Redis Cell module |
| **Leaderboard** | Sorted set: `ZINCRBY leaderboard 10 user:42`, `ZREVRANGE 0 9 WITHSCORES`, `ZREVRANK`; shard by region/time window for huge boards |
| **Counters** (views, likes) | `INCR` / `HINCRBY`; write-behind to DB in batches |
| **Unique visitors** | HyperLogLog (approximate) or bitmaps (exact for integer IDs) |
| **Distributed lock** | `SET NX PX` + token + Lua release (efficiency); fencing tokens or etcd/ZooKeeper (correctness) |
| **Job queue** | Streams with consumer groups (`XREADGROUP`, `XACK`, `XAUTOCLAIM` for stuck jobs); or lists (`BLMOVE`) for simple queues |
| **Real-time fan-out** | Pub/Sub for ephemeral events (chat typing indicators, cache invalidation); Streams when delivery must survive disconnects |
| **Geo search** | `GEOADD`, `GEOSEARCH` for nearby entities |
| **Feature flags / config** | L1 cache + Redis + pub/sub invalidation |
| **Idempotency keys** | `SET idem:<key> <response> NX EX 86400` |
| **Semantic cache for LLM apps** | Vector search (Redis/Valkey vector capabilities) for similar prompts → reuse responses (watch correctness/privacy) |
| **Feed/timeline cache** | Lists or ZSets of post IDs per user (fan-out on write), hydrate post bodies from an object cache |

---

## 15. Caching in System Design Interviews

### A standard answer template
1. **What to cache:** identify read-heavy, reused, tolerably-stale data (e.g., product details, user profiles, feed items).
2. **Where:** CDN for public/static; L1 for hot config; Redis for shared object cache.
3. **Pattern:** cache-aside reads; delete on write; write-through for read-after-write data; write-behind for counters.
4. **TTL & eviction:** TTL from staleness tolerance + jitter; `allkeys-lru`/`lfu`.
5. **Consistency:** eventual; outbox/CDC invalidation; versioned sets; strongly consistent paths bypass cache.
6. **Failure handling:** stampede (single-flight, SWR), penetration (negative cache, Bloom filter), avalanche (jitter, HA), hot keys (L1, replication).
7. **Scale:** Redis Cluster sharding, replicas across AZs, sizing estimate.
8. **Metrics:** hit ratio, latency, evictions.

### Phrases to have ready
- "Cache-aside with delete-on-write and a TTL as a safety net is my default."
- "I delete rather than update on writes, because concurrent updates can leave an older value in the cache."
- "To prevent stale sets from slow readers, I'd use versioned compare-and-set or leases."
- "Popular keys get single-flight loading and stale-while-revalidate to avoid stampedes."
- "Non-existent IDs are handled with negative caching and a Bloom filter."
- "TTLs get jitter so keys don't expire together."
- "Redis is fine for caches and rate limiters, but its async replication can lose writes on failover, so it isn't my source of truth for money."

---

## 16. Practice Questions (with short answers)

**Q1. Cache-aside vs write-through?**
Cache-aside: app loads on miss and invalidates on write; memory-efficient, tolerant of cache failure, eventually consistent. Write-through: writes update cache and DB synchronously; fresh reads after writes, but higher write latency and caches unread data.

**Q2. Why delete the cache entry on update instead of updating it?**
Concurrent writers can apply cache updates out of order and leave an older value. Deleting is idempotent; the next read loads the latest value from the DB.

**Q3. Describe the classic cache-aside race and how to fix it.**
A reader misses, reads the old value from the DB, then a writer updates the DB and deletes the cache, then the reader sets the old value. Fix: TTL, delayed double delete, leases, version-checked sets, or CDC as the single cache writer.

**Q4. How do you prevent a cache stampede on a hot key?**
Single-flight/request coalescing, a distributed lock so one request recomputes, stale-while-revalidate, probabilistic early expiration, refresh-ahead.

**Q5. What is cache penetration and how do you handle it?**
Repeated lookups for non-existent keys bypass the cache and hit the DB. Cache negative results briefly, use a Bloom filter of valid IDs, validate input and rate limit.

**Q6. What's a cache avalanche?**
Many keys expire at once or the cache cluster fails, flooding the DB. Use TTL jitter, HA caches, circuit breakers on DB access, cache warming and L1 fallback.

**Q7. How do you handle a hot key in Redis Cluster?**
Cluster doesn't spread one key. Add an L1 in-process cache with a short TTL, replicate the key across shards (`key:{1..N}`), use read replicas, or redesign the access pattern.

**Q8. Why is Redis single-threaded and what does that imply?**
Command execution on one thread makes every command atomic and avoids locking overhead. Slow O(N) commands block all clients, so avoid `KEYS`, huge collections and long Lua scripts.

**Q9. How do multi-key operations work in Redis Cluster?**
All keys must map to the same hash slot. Use hash tags (`{user:42}:a`, `{user:42}:b`).

**Q10. Is a Redis lock safe for protecting a bank transfer?**
Not on its own: async replication, failover, GC pauses and clock issues can create two holders. Use fencing tokens checked by the resource, database transactions/constraints, or a consensus-based lock (etcd/ZooKeeper).

**Q11. How do you keep L1 in-process caches consistent across 50 instances?**
Short L1 TTLs plus pub/sub invalidation broadcasts (Redis Pub/Sub, Kafka), or version checks against L2; or limit L1 to immutable/rarely changing data. (.NET HybridCache/FusionCache provide this.)

**Q12. How would you size a Redis cache?**
Estimate hot working set (keys × (value + key + ~overhead)), add headroom for fragmentation, replication buffers and fork copy-on-write (~25–50%), choose shard count for memory and ops/s per shard, add replicas across AZs.

**Q13. When would you use write-behind?**
High-volume, loss-tolerant or reconstructable writes such as view counters, likes, metrics, game state checkpoints; batch flushes reduce DB load. Prefer a durable buffer (Kafka/Streams with AOF) if loss matters.

**Q14. How do you invalidate caches when other systems also write to the database?**
Use CDC (Debezium/change feed/logical replication) to emit change events from the DB log and invalidate/update cache entries, so every write path is covered.

**Q15. Redis vs Memcached?**
Redis: rich data structures, persistence, replication, cluster, scripting, pub/sub/streams. Memcached: simple multi-threaded blob cache with client-side sharding. Default to Redis/Valkey unless you need only massive simple caching.

---

## 17. One-Page Cheat Sheet

```
Cache = derived, eventually consistent copy; hit ratio drives everything (90%→99% = 10× less DB load)
Levels: client → CDN → proxy → L1 in-process → L2 Redis → DB buffer/materialized views
Patterns: cache-aside (default: read miss → DB → set; write → DB → DELETE cache)
          read-through (loader in cache), write-through (sync both), write-behind (async, loss risk),
          write-around (writes skip cache), refresh-ahead (pre-refresh hot keys)
Eviction: LRU, LFU, W-TinyLFU (Caffeine); Redis maxmemory-policy allkeys-lru / allkeys-lfu (default noeviction!)
TTL: from staleness tolerance; always set; add jitter; short TTL for negative results
Invalidation: TTL, delete on write, versioned keys/namespaces, tags, CDC/outbox, pub/sub for L1
Races: stale set after delete → leases, version CAS (Lua), double delete, CDC single writer
Replica lag & multi-region → read primary after writes, delayed invalidation, regional invalidation events
Stampede: single-flight, lock, SWR, XFetch probabilistic early refresh, refresh-ahead
Penetration: negative cache + Bloom filter. Avalanche: TTL jitter, HA, circuit breakers, warming
Hot keys: L1, key replication, replicas. Big keys: split, SCAN, UNLINK
Redis: single-threaded execution (atomic commands), I/O threads, data structures (string, hash, list, set,
       zset, bitmap, HLL, geo, streams, pub/sub, JSON/search/vector), Lua/Functions, pipelining
Persistence: RDB (snapshot), AOF (everysec ≈ ≤1 s loss); async replication → failover can lose writes
HA/scale: Sentinel; Cluster (16384 slots, MOVED/ASK, hash tags {..}); managed services; Valkey fork
Locks: SET NX PX + token + Lua release; fencing tokens/etcd for correctness
.NET: HybridCache (L1+L2, stampede protection, tags); FusionCache (fail-safe, backplane)
Security: private network, TLS, ACLs, no PHI unless required (encrypt, short TTL, compliant service)
```

---

### Suggested next topics (in order)
1. Database scaling (replication, partitioning/sharding, consistent hashing, read replicas)
2. Consistency models & distributed transactions (CAP, PACELC, sagas, outbox, CDC)
3. Message queues & event streaming (Kafka, RabbitMQ, SQS, delivery semantics)
4. API gateways, rate limiting algorithms and API design
5. Resilience patterns (timeouts, retries, circuit breakers, bulkheads, load shedding)
