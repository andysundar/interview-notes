# Capacity Planning & Back-of-the-Envelope Estimation — System Design Notes

> Goal: quickly estimate traffic, storage, bandwidth, memory and server counts in interviews (to justify design choices), and understand how real capacity planning works in production (forecasting, load testing, headroom, autoscaling, cost).
>
> Progression: **Why Estimate → Numbers to Know (powers of two, time, latency, throughput) → Estimation Method → Traffic (QPS) → Storage → Bandwidth → Memory & Caching → Compute & Server Count → Queueing, Utilization & Little's Law → Databases, Partitions & Connections → Worked Interview Examples → Production Capacity Planning → Load & Performance Testing → Autoscaling vs Headroom → Cost Estimation → Interview Tips → Practice Questions**
>
> Related notes: all design notes — estimates drive choices in caching, sharding, CDNs, queues and multi-region.

---

## 1. Why Estimate?

| Purpose | Example |
|---|---|
| **Justify architecture** | "Writes are 600/s — one Postgres primary is fine, no sharding yet" |
| Identify bottlenecks | "Feed reads are 300K QPS — needs caching and fan-out precomputation" |
| Size infrastructure | "~40 app servers, 6 Redis shards, 12 TB storage/year" |
| Detect impossible designs early | "Storing every frame of video uncompressed = petabytes/day" |
| Estimate cost | "Egress ≈ 2 PB/month → CDN essential" |

**In interviews:** be fast, round aggressively, state assumptions, sanity-check, and connect each number to a design decision. Precision isn't the goal — **order of magnitude** is.

---

## 2. Numbers to Know

### Powers of two & data sizes
| Power | Exact | Approx | Name |
|---|---|---|---|
| 2¹⁰ | 1,024 | ~1 thousand (10³) | 1 KB |
| 2²⁰ | 1,048,576 | ~1 million (10⁶) | 1 MB |
| 2³⁰ | ~1.07 × 10⁹ | ~1 billion (10⁹) | 1 GB |
| 2⁴⁰ | ~1.1 × 10¹² | ~1 trillion | 1 TB |
| 2⁵⁰ | ~1.13 × 10¹⁵ | ~1 quadrillion | 1 PB |

| Data type | Typical size |
|---|---|
| char (ASCII) | 1 byte (UTF-8 non-Latin: 2–4 bytes) |
| int / int64 / timestamp | 4 / 8 / 8 bytes |
| UUID | 16 bytes (36 as text) |
| Tweet-like short text | ~100–300 bytes |
| Typical JSON API record | 0.5–2 KB |
| Web page (HTML) | ~100 KB; with assets 1–3 MB |
| Photo (compressed, phone) | ~200 KB–3 MB (thumbnails ~10–50 KB) |
| Audio (MP3, 1 min @128 kbps) | ~1 MB |
| Video (1 min, 1080p streaming ~5 Mbps) | ~35–40 MB; 4K ~ 4× |
| Embedding vector (1,024 float32 dims) | 4 KB |
| Log line | 200 B–1 KB |

### Time
| Unit | Seconds | Shortcut |
|---|---|---|
| 1 day | 86,400 | **≈ 10⁵** (use 100K for quick math) |
| 1 month | ~2.6 million | ≈ 2.5 × 10⁶ |
| 1 year | ~31.5 million | **≈ 3 × 10⁷** |
- **1 million requests/day ≈ 12 requests/second** (10⁶ / 86,400 ≈ 11.6).
- **1 billion requests/day ≈ 12,000 QPS.**
- 1 request/second ≈ 86,400/day ≈ 2.6M/month.

### Latency numbers (orders of magnitude, approximate)
| Operation | Time |
|---|---|
| L1 cache reference | ~1 ns |
| Branch mispredict | ~3–5 ns |
| L2 cache reference | ~4–10 ns |
| Mutex lock/unlock | ~20–50 ns |
| Main memory reference | ~100 ns |
| Compress 1 KB (fast compressor) | ~2 µs |
| Read 1 MB sequentially from memory | ~10–50 µs |
| Same-AZ network round trip | ~100–500 µs |
| NVMe SSD random read (4 KB) | ~20–100 µs |
| Read 1 MB sequentially from NVMe | ~200 µs–1 ms |
| Redis/memcached GET (same region) | ~0.2–1 ms |
| Network block storage (EBS/Managed Disk) I/O | ~0.5–2 ms |
| Indexed DB point query | ~1–5 ms |
| HDD seek | ~5–10 ms |
| Cross-AZ round trip | ~1–2 ms |
| Mumbai ↔ Singapore RTT | ~55–65 ms |
| Mumbai ↔ Frankfurt RTT | ~110–130 ms |
| Mumbai ↔ US East RTT | ~190–220 ms |
| TLS handshake on 200 ms RTT (TCP + TLS 1.3) | ~400 ms |
| LLM generation | ~20–100+ ms per output token chunk; seconds per answer |

### Throughput rules of thumb (vary widely — use as starting points)
| Component | Rough capacity per node/instance |
|---|---|
| Simple stateless API server (4–8 vCPU, efficient runtime like .NET/Go/Java) | ~1,000–10,000+ simple requests/s (depends heavily on work per request) |
| Typical business API with DB calls | ~200–2,000 requests/s per instance |
| Nginx/Envoy proxy | Tens of thousands of requests/s per instance |
| PostgreSQL/MySQL primary (well-tuned, good hardware) | ~5K–50K simple queries/s; ~1K–20K writes/s (transaction complexity matters) |
| Redis (single shard, simple ops) | ~100K–500K ops/s (more with pipelining) |
| Kafka broker | ~100s of MB/s; cluster: millions of messages/s |
| Cassandra/ScyllaDB node | ~10K–100K+ writes/s (ScyllaDB higher) |
| Single 10 Gbps NIC | ~1.25 GB/s theoretical |
| WebSocket connections per server (event-driven) | ~100K–1M (memory-bound: ~10–50 KB each) |

**Always say:** "These are rough; I'd validate with load tests."

---

## 3. Estimation Method (step by step)

```
1. Clarify scope & assumptions (users, actions, read/write ratio, data sizes, retention, peak factor)
2. Traffic: DAU × actions/user/day → requests/day → average QPS → peak QPS
3. Storage: new items/day × size × retention × replication (+ indexes, overhead)
4. Bandwidth: QPS × payload size (ingress and egress separately)
5. Memory/cache: hot set (e.g., 20% of daily reads) × object size
6. Compute: peak QPS ÷ per-server capacity × headroom; connections; threads (Little's Law)
7. Sanity-check & tie each number to a design decision
```

### Assumptions checklist
| Assumption | Typical |
|---|---|
| DAU / MAU ratio | 10–50% (social apps higher, enterprise tools lower) |
| **Peak-to-average ratio** | 2–3× typical; 5–10× for events (sales, sports, news, tax/insurance deadlines) |
| Read:write ratio | Social feeds 100:1; e-commerce browse 100:1; chat ~1:1; telemetry write-heavy (1:10+) |
| Replication factor | 3 (databases, object storage internal redundancy is provider-managed) |
| Index/metadata overhead | +20–50% of raw data (DBs), more for search indexes |
| Compression | 2–10× for text/logs/columnar |
| Growth | Plan for 12–24 months; compounded monthly growth |

---

## 4. Traffic Estimation (QPS)

```
Requests/day = DAU × actions per user per day
Average QPS  = requests/day ÷ 86,400  (≈ ÷ 10⁵)
Peak QPS     = average QPS × peak factor
```

### Example
```
50M DAU; each views 20 pages/day and posts 2 times/day
Reads:  50M × 20 = 1B/day → ~11,600 QPS avg → ×3 peak ≈ 35K QPS
Writes: 50M × 2  = 100M/day → ~1,160 QPS avg → ×3 peak ≈ 3.5K QPS
Read:write ≈ 10:1
```
Implications: reads need caching/CDN/replicas; 3.5K writes/s may fit a large single primary or a modestly sharded store, depending on write cost.

### Fan-out multiplies internal traffic
- One user request may cause 10–50 internal calls (microservices, DB queries, cache lookups).
- Example: 35K external QPS × 8 downstream calls = 280K internal RPC/s → affects service mesh, DB and cache sizing.

---

## 5. Storage Estimation

```
Storage/day  = new records/day × record size
Total        = storage/day × retention days × replication factor × (1 + index overhead)
Plus media/blob storage separately (object storage)
```

### Example (social posts with images)
```
Posts: 100M/day × 500 bytes text+metadata = 50 GB/day
Images: 20% of posts have 1 image × 1 MB (+ thumbnails 50 KB) ≈ 20M × 1.05 MB ≈ 21 TB/day
5-year retention:
  Text: 50 GB × 365 × 5 ≈ 91 TB × 3 replicas ≈ 275 TB (+ indexes ≈ 350 TB)
  Images: 21 TB × 1,825 ≈ 38 PB (object storage with tiering: hot → cool → archive)
```
Implications: text in a sharded database; images in object storage + CDN; lifecycle policies to cold tiers; dedupe/compression.

### Useful storage rules
- Separate **metadata (DB)** from **blobs (object storage)**.
- Logs/telemetry often dominate storage → retention tiers.
- Account for **backups** (PITR, snapshots) and **replicas** in other regions.
- Columnar compression for analytics (5–10×).

---

## 6. Bandwidth Estimation

```
Egress bandwidth = read QPS × average response size
Ingress bandwidth = write QPS × average request size
Convert bytes/s → bits/s: × 8
```

### Example (video streaming)
```
1M concurrent viewers × 5 Mbps (1080p) = 5 Tbps egress
Per day (avg 300K concurrent): 300K × 5 Mbps × 86,400 s / 8 ≈ 16 PB/day
```
Implications: only feasible with **CDNs/edge caches** (and ISP-embedded caches); adaptive bitrate; origin shield.

### Example (API)
```
35K QPS × 10 KB responses = 350 MB/s ≈ 2.8 Gbps egress
Compression (gzip/brotli) at 4× → ~0.7 Gbps
```

---

## 7. Memory & Cache Estimation

### 80/20 rule
A small fraction of data serves most reads (Zipf distribution). Cache the hot set.
```
Cache size ≈ daily read volume (unique objects) × hot fraction × object size
Example: 1B reads/day across 200M unique objects; cache top 20% → 40M objects × 1 KB = 40 GB
+ overhead (keys, data structures ~30–50%) ≈ 55–60 GB → Redis cluster of 4–6 shards (+ replicas)
```

### Other memory estimates
| Item | Estimate |
|---|---|
| Sessions | concurrent users × session size (e.g., 5M × 2 KB = 10 GB) |
| WebSocket connections | connections × 10–50 KB (10M × 20 KB = 200 GB across fleet) |
| In-memory index (e.g., HNSW vectors) | N × dims × 4 bytes × (1.5–2 for graph) |
| JVM/.NET heap | Working objects + GC headroom (don't plan to 100%) |

---

## 8. Compute & Server Count

```
Servers needed = peak QPS ÷ (QPS per server × target utilization) + redundancy (N+1 / per-AZ)
```

### Example
```
Peak 35K QPS; each instance handles ~1,000 QPS at 100% CPU; target 60% utilization
→ 35,000 ÷ (1,000 × 0.6) ≈ 59 instances
Spread across 3 AZs; survive one AZ loss: each AZ must handle 50% of load → 59 × 1.5 ≈ 88 instances
(Or accept degraded capacity during AZ loss with load shedding)
```

### CPU-time method
```
CPU cores needed = QPS × CPU time per request
35K QPS × 5 ms CPU/request = 175 core-seconds/s = 175 cores at 100% → ~290 cores at 60% target
```

### GPU/LLM inference (rough)
```
Throughput depends on model size, batch size, tokens in/out, hardware.
Requests/s × (input + output tokens) = tokens/s needed → divide by tokens/s per GPU (from benchmarks) → GPUs
For hosted APIs: tokens/min rate limits and cost per million tokens dominate
```

---

## 9. Queueing, Utilization & Little's Law

### Little's Law
```
L = λ × W
L = average number of items in the system (concurrency)
λ = arrival rate (throughput)
W = average time in system (latency)
```
| Use | Example |
|---|---|
| **Concurrency / thread pool size** | 2,000 req/s × 50 ms = 100 concurrent requests in flight |
| **DB connection pool** | 500 queries/s × 10 ms = 5 connections busy on average → pool ~10–20 |
| Queue backlog | Producer 1,000 msg/s, consumer 800 msg/s → backlog grows 200/s → 720K/hour |
| WebSocket servers | 1M users online × average session 30 min → connection churn ≈ 1M / 1,800 s ≈ 555 new connections/s |

### Utilization and latency
For a simple queue (M/M/1), waiting time grows as **ρ / (1 − ρ)** where ρ = utilization:
| Utilization | Relative queueing delay |
|---|---|
| 50% | 1× |
| 70% | ~2.3× |
| 80% | 4× |
| 90% | 9× |
| 95% | 19× |
**Implication:** latency explodes near 100% utilization → plan for **60–70% peak utilization** for latency-sensitive services (higher for batch).

### Tail latency & fan-out
If a request fans out to N backends, the slowest dominates: with 100 parallel calls each having 1% chance of being slow, ~63% of requests are slow → hedging, caching, fewer dependencies.

---

## 10. Databases, Partitions & Connections

| Estimate | Method |
|---|---|
| Write capacity of one primary | Measure; typical 1K–20K writes/s → beyond that consider batching, partitioning, sharding or write-optimized stores |
| Read replicas | Read QPS ÷ per-replica capacity (after caching) |
| **Shards** | max(storage ÷ storage per shard, write QPS ÷ writes per shard) × headroom |
| Partitions (Kafka) | throughput ÷ per-partition throughput; consumers ≤ partitions |
| DynamoDB/Cosmos capacity | RCU/WCU or RU/s per operation × rate; per-partition limits (hot keys) |
| Connections | Instances × pool size ≤ DB max connections (use proxies like PgBouncer/RDS Proxy) |
| Index size | Rows × (key size + pointer ~ 20–40 bytes) |

### Example: sharding decision
```
Orders: peak 20K writes/s, average 5K writes/s; 2 KB per order row + ~50% index overhead = 3 KB stored
Daily data: 5K × 86,400 ≈ 430M orders/day × 3 KB ≈ 1.3 TB/day
1-year hot retention: ≈ 470 TB (× 3 replicas ≈ 1.4 PB)

Per shard (assumed): ~5K writes/s comfortably, ~4 TB storage
Shards for writes:  20K ÷ 5K = 4
Shards for storage: 470 TB ÷ 4 TB ≈ 118
→ Storage dominates: ~120 shards (+ headroom), OR keep 3 months hot (~120 TB ≈ 30 shards)
  and archive older orders to object storage/warehouse
```
Lesson: compute both the write-driven and storage-driven shard counts, take the larger, and **challenge assumptions** — retention, archiving and compression often change the answer by an order of magnitude.

---

## 11. Worked Interview Examples

### A. URL shortener
```
Assumptions: 100M new URLs/month; read:write 100:1; 10-year retention; 500 bytes per record
Writes: 100M / 2.6M s ≈ 40/s avg (peak ~100/s)
Reads: 4,000/s avg (peak ~10–20K/s)
Storage: 100M × 12 months × 10 years = 12B records × 500 B = 6 TB (+ replicas ≈ 18 TB)
Short code length: base62; 62^7 ≈ 3.5 trillion ≫ 12B → 7 characters is enough
Cache: top 20% of daily reads; daily unique ~ hot set few GB → single Redis cluster
Bandwidth: 20K × 500 B = 10 MB/s (trivial)
Design implications: a sharded KV store or even a single large DB + cache; CDN/edge redirects for hot links
```

### B. Twitter/X-like news feed
```
Assumptions: 300M DAU; 2 posts/day; 100 feed views/day; average 200 followers; celebrities with millions
Posts: 600M/day ≈ 7K writes/s avg, ~20K peak
Feed reads: 30B/day ≈ 350K QPS avg, ~1M peak → feed must be precomputed/cached
Fan-out on write: 600M posts × 200 followers = 120B timeline inserts/day ≈ 1.4M/s → expensive
  → hybrid: fan-out on write for normal users, fan-out on read for celebrities
Timeline cache: 300M users × 800 post IDs × 8 bytes ≈ 1.9 TB (+ overhead) → Redis cluster(s)
Media: separate object storage + CDN
```

### C. Chat (WhatsApp-like)
```
Assumptions: 500M DAU; 40 messages sent/user/day; 100 bytes/message; 30% online concurrently
Messages: 20B/day ≈ 230K msgs/s avg, ~700K peak
Storage (if stored 1 year): 20B × 100 B × 365 ≈ 730 TB (× 3 replicas ≈ 2.2 PB) → Cassandra/ScyllaDB-class store
Connections: 150M concurrent × 20 KB ≈ 3 TB RAM across connection servers;
  at 500K connections/server → 300 servers (+ headroom ≈ 450)
Bandwidth: 700K msgs/s × ~1 KB on the wire ≈ 700 MB/s
```

### D. Video platform (YouTube-like, simplified)
```
Uploads: 500 hours of video per minute → 30K hours/hour
Storage per hour of 1080p source + transcoded renditions ≈ 5–10 GB → ~150–300 TB/hour of new storage (!)
Viewing: 1B hours watched/day ≈ 42M hours/hour ≈ 42M concurrent streams avg × 3 Mbps ≈ 125 Tbps
→ CDN + ISP caches, tiered storage, transcoding farms (GPU/ASIC), popularity-based replica placement
```

### E. Healthcare appointment platform (enterprise SaaS)
```
Assumptions: 2,000 hospitals/clinics; 20M patients; 200K appointments/day; portal views 5M/day
Writes: 200K bookings/day (+ updates ×3) ≈ 7 writes/s avg; peak (Monday 9–10am) maybe 50/s
Reads: 5M/day ≈ 60 QPS avg, peak ~500 QPS
Storage: appointments 73M/year × 2 KB ≈ 150 GB/year; clinical documents dominate (PDFs, images: TBs)
Conclusion: scale isn't the challenge — correctness (no double booking), security, multi-tenancy,
availability and compliance are. A well-designed relational DB per region/cell is sufficient.
```
(Good interview point: **don't over-engineer** when estimates show modest scale.)

---

## 12. Production Capacity Planning

### Process
```
1. Measure current usage: traffic, resource utilization (CPU, memory, I/O, connections), saturation, latency
2. Model demand drivers: users, tenants, transactions per user, seasonality, product launches, marketing events
3. Forecast: trend + seasonality (weekly/monthly/yearly), planned events, business projections (12–24 months)
4. Determine per-unit cost: resources per 1,000 requests / per tenant / per transaction (from load tests)
5. Plan capacity = forecast peak × per-unit resources × (1 + headroom) + redundancy (N+1, AZ/region loss)
6. Identify long-lead items: quotas, reserved capacity, hardware/GPU availability, licenses, DB scaling limits
7. Review regularly (monthly/quarterly) and after incidents/launches
```

### Headroom targets (typical)
| Resource | Peak target |
|---|---|
| Latency-sensitive CPU | 50–70% |
| Memory | < 80% (avoid swapping/OOM; GC headroom) |
| Disk | < 70–80% (growth, compaction, maintenance space) |
| Network | < 60–70% |
| DB connections | < 70–80% of max |
| Queue consumers | Throughput > producer peak with margin; lag SLO |
| Survive failure domain loss | Remaining capacity handles full load (N+1 instances, AZ loss) |

### Key capacity signals
- **Saturation** (queue depth, thread pool queues, connection pool waits, CPU throttling in containers).
- Latency percentiles vs utilization curves (knee points).
- Error rates under load (timeouts, 429/503).
- Cost per unit of work trending.

---

## 13. Load & Performance Testing

| Test type | Purpose |
|---|---|
| **Load test** | Expected peak load → verify SLOs |
| **Stress test** | Increase until failure → find breaking point and failure behavior (graceful degradation?) |
| Soak/endurance test | Hours/days at normal load → memory leaks, resource exhaustion, slow degradation |
| Spike test | Sudden jumps → autoscaling and cold-start behavior |
| Capacity/per-unit test | Single instance to saturation → requests/s per instance at target latency |
| Failover test | Capacity during AZ/instance loss |

### Practices
- Realistic traffic mix (endpoints, payload sizes, user think time, cache hit ratios) — replay sanitized production traffic when possible.
- Production-like data volumes (index sizes and cache behavior change with data size).
- Test the whole system (DB, caches, queues, third-party stubs with realistic latency).
- Measure **percentiles**, not averages; watch for coordinated omission in load tools.
- Tools: k6, JMeter, Gatling, Locust, NBomber (.NET), Azure Load Testing, AWS Distributed Load Testing.

---

## 14. Autoscaling vs Headroom

| Approach | Pros | Cons |
|---|---|---|
| Static over-provisioning | Instant capacity, simple | Costly |
| **Reactive autoscaling** (CPU, RPS, queue depth, custom metrics; HPA/KEDA, VMSS/ASG) | Cost-efficient for gradual changes | **Lag** (minutes to provision + warm up); can't absorb sudden spikes; control-plane dependency |
| Scheduled scaling | Predictable daily/weekly patterns (business hours, Monday mornings) | Requires known patterns |
| **Predictive autoscaling** | Forecast-based pre-scaling | Model accuracy |
| Serverless | Scales per request | Cold starts, concurrency limits, cost at high steady load |

**Practice:** baseline capacity + headroom for sudden spikes and AZ loss, autoscaling for gradual changes, pre-scaling for known events, load shedding when all else fails. Remember **downstream limits** (DB connections, third-party rate limits) — scaling the app tier can overload the database.

---

## 15. Cost Estimation

```
Monthly cost ≈ compute (instances × hourly price × 730 h) + storage (GB-month × tier price)
             + data transfer (egress GB × price; cross-AZ/cross-region traffic)
             + managed services (per request/RU/RCU/WCU) + licenses + observability + support
```
| Lever | Effect |
|---|---|
| Reserved instances/savings plans | Lower compute price for steady load |
| Spot/preemptible | Cheap for fault-tolerant batch |
| Storage tiering & lifecycle | Hot → cool → archive |
| CDN & compression | Reduce egress |
| Caching | Reduce DB cost |
| Right-sizing & autoscaling | Remove idle capacity |
| Avoid cross-AZ/region chatter | Data transfer charges add up |
| Observability data hygiene | Telemetry can be a large cost line |
| Unit economics | Cost per tenant / per transaction / per active user → pricing decisions |

---

## 16. Interview Tips

| Tip | Why |
|---|---|
| **State assumptions explicitly** and round (86,400 ≈ 10⁵) | Speed and clarity |
| Separate reads vs writes, average vs peak | Different design implications |
| Use scientific notation | Avoid arithmetic errors |
| Sanity-check results ("is 3 PB/day plausible?") | Catch mistakes |
| **Connect every number to a design decision** | That's the point of estimation |
| Don't overspend time (2–5 minutes) | Interview time is limited |
| Know when scale is small | Avoid over-engineering (healthcare SaaS example) |
| Mention validation | "I'd confirm with load tests and production metrics" |

### Quick conversions to memorize
```
1M/day ≈ 12/s     10M/day ≈ 120/s     100M/day ≈ 1.2K/s     1B/day ≈ 12K/s
1 KB × 1M = 1 GB    1 KB × 1B = 1 TB    1 MB × 1M = 1 TB    1 MB × 1B = 1 PB
1 Gbps ≈ 125 MB/s   1 TB/day ≈ 12 MB/s ≈ 100 Mbps
```

---

## 17. Practice Questions (with short answers)

**Q1. 10M DAU each making 30 requests/day — average and peak QPS?**
300M/day ÷ ~10⁵ ≈ 3,500 QPS average; with 3× peak ≈ 10K QPS.

**Q2. How much storage for 50M new 2 KB records/day for 3 years with 3 replicas?**
50M × 2 KB = 100 GB/day × 1,095 ≈ 110 TB × 3 ≈ 330 TB (+ index overhead).

**Q3. How large should a cache be?**
Estimate the hot working set (e.g., 20% of daily-accessed objects) × object size + data-structure overhead; validate hit ratio vs size curves.

**Q4. How many servers for 50K peak QPS if one server handles 2,000 QPS?**
At 60% target utilization: 50,000 ÷ 1,200 ≈ 42; add AZ-failure headroom (×1.5 for 3 AZs) ≈ 63.

**Q5. What is Little's Law and how do you use it?**
L = λ × W: concurrency equals throughput × latency. Use it to size thread pools, connection pools, queues and connection counts.

**Q6. Why not run servers at 90% CPU?**
Queueing delay grows sharply near saturation (ρ/(1−ρ)), so tail latency explodes, and there's no headroom for spikes or failures.

**Q7. How do you estimate bandwidth for serving images?**
Read QPS × average image size (bytes/s) × 8 for bits/s; account for CDN offload, compression and peak factors.

**Q8. How many characters for a short URL code to support 100 billion URLs?**
Base62: 62⁶ ≈ 57B (not enough), 62⁷ ≈ 3.5T → 7 characters.

**Q9. How do you plan capacity in production?**
Measure current usage, model demand drivers, forecast with seasonality and events, derive per-unit resource needs from load tests, add headroom and redundancy, track long-lead items, review regularly.

**Q10. Autoscaling or headroom?**
Both: baseline + headroom for spikes and failure domains, autoscaling for gradual changes, scheduled/predictive scaling for known patterns, load shedding as last resort; mind downstream limits.

**Q11. Your estimate shows petabytes per day of storage. What do you do?**
Sanity-check assumptions, then design for it: object storage with lifecycle tiering, compression, deduplication, retention limits, or reconsider what data must be stored.

---

## 18. One-Page Cheat Sheet

```
Powers: 2^10≈10^3 (KB), 2^20≈10^6 (MB), 2^30≈10^9 (GB), 2^40≈10^12 (TB), 2^50≈10^15 (PB)
Time: day 86,400 ≈ 10^5 s; month ≈ 2.6×10^6 s; year ≈ 3×10^7 s
1M/day ≈ 12/s; 1B/day ≈ 12K/s; 1 Gbps ≈ 125 MB/s; 1 TB/day ≈ 12 MB/s
Latency: memory 100 ns; NVMe 20–100 µs; same-AZ RTT 0.1–0.5 ms; Redis ~0.5 ms; DB query 1–5 ms;
         cross-AZ 1–2 ms; Mumbai↔US ~200 ms
Method: assumptions → QPS (avg, peak) → storage (× retention × replicas × overhead) → bandwidth →
        cache (hot 20%) → compute (QPS ÷ capacity ÷ utilization + N+1) → sanity check → design decisions
Peak factor 2–3× (5–10× events); read:write ratios drive caching/replicas vs sharding
Little's Law: L = λ × W (pools, concurrency, backlogs)
Utilization: queueing ∝ ρ/(1−ρ) → target 60–70% for latency-sensitive services
Fan-out: internal calls multiply load; tail latency grows with fan-out
Shards = max(storage/shard, writes/shard) × headroom; Kafka partitions = throughput ÷ per-partition
Production: measure → forecast (trend, seasonality, events) → per-unit cost from load tests → headroom
            + failure-domain redundancy → long-lead items → regular review
Testing: load, stress, soak, spike, per-instance capacity, failover; realistic data & mix; percentiles
Scaling: headroom + autoscaling + scheduled/predictive + load shedding; respect downstream limits
Cost: compute + storage + egress/cross-region + managed services + observability; reserved/spot, tiering, CDN
Interview: state assumptions, round, sanity-check, tie numbers to decisions, don't over-engineer small scale
```
