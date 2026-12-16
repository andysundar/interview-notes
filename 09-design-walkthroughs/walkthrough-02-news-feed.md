# Walkthrough 2: Design a News Feed (Social Timeline)

> **Prompt:** "Design the home feed for a social network: users follow others and see recent posts from people they follow."
>
> Why it's asked at Staff level: tests fan-out trade-offs, the celebrity/hot-key problem, caching at massive scale, ranking pipelines, consistency expectations and cost.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Chronological or ranked feed? | Ranking pipeline complexity | Ranked, but candidate generation is mostly recency-based |
| Scale (DAU, posts/day, follows)? | Fan-out cost | 300M DAU, 500M posts/day, avg 200 followees, some accounts with 100M+ followers |
| Post types? | Storage, media | Text + images/video (media in object storage/CDN) |
| Feed freshness requirement? | Fan-out latency | New posts visible to followers within ~10 s typically; minutes acceptable for celebrities |
| Pagination depth? | Timeline cache size | Users mostly read first ~50–200 items |
| Consistency? | Ordering, edits/deletes | Eventual; deletes must propagate quickly (minutes), especially for abuse/legal |
| Global? | Multi-region | Yes; users read from nearest region |

**Requirements summary**
- Functional: post, follow/unfollow, get home feed (paginated), deletes/edits respected, basic ranking.
- Non-functional: feed load p99 < 300 ms, 99.95% availability for reads, eventual consistency, efficient cost at scale.
- Out of scope: ads, notifications, search, DMs (mention integration points).

---

## 2. Estimates (5–10 min)

```
Posts: 500M/day ≈ 6K/s avg, ~20K/s peak
Feed reads: 300M DAU × 20 feed loads/day = 6B/day ≈ 70K/s avg, ~200K/s peak
Fan-out on write (naive): 500M posts × 200 followers avg = 100B timeline inserts/day ≈ 1.2M/s
  — but follower counts are skewed: a post from an account with 100M followers = 100M inserts
Timeline cache: 300M active users × 500 post IDs × 8 bytes ≈ 1.2 TB (+ overhead ~2–3 TB) → distributed in-memory cluster
Post storage: 500M × 1 KB = 500 GB/day text+metadata (~180 TB/year before replication); media separate (PB scale)
```
**Implications:**
1. Reads (200K/s) ≫ writes → precompute feeds (**fan-out on write**) for fast reads.
2. Skewed follower distribution → pure fan-out on write is infeasible for celebrities → **hybrid**.
3. Timeline cache of a few TB is affordable → store **post IDs** only, hydrate post content from a separate cache.

---

## 3. API & Data Model (10–13 min)

```
POST /v1/posts            { text, media_ids[], idempotency_key } → post_id
POST /v1/follows          { followee_id }
GET  /v1/feed?cursor=…&limit=50 → { items: [post views], next_cursor }
DELETE /v1/posts/{id}
```

| Entity | Store | Key / access pattern |
|---|---|---|
| Post | Partitioned KV/wide-column (by post_id) + cache | Get by ID (hydration) |
| User posts index | Wide-column: partition by author_id, cluster by time desc | "Posts by author X since T" (pull path for celebrities) |
| Follow graph | Two tables: `followers(author → follower)`, `followees(user → author)` | Fan-out needs followers; pull needs followees |
| **Timeline (home feed)** | In-memory store (list/sorted set per user) + optional persistent backing | Top N post IDs per user |
| Media | Object storage + CDN | By URL |

Post IDs are **time-sortable (Snowflake-style)** → ordering without extra timestamps; IDs encode creation time.

---

## 4. High-Level Design (13–23 min)

```
WRITE PATH
Client → API → Post service ─► Post store (+ author index) ─► Post-created event (partitioned log)
                                                               │
                                              Fan-out workers ◄┘ (consume, look up followers in batches)
                                                   │ for normal authors: push post_id to each follower's timeline
                                                   ▼
                                         Timeline cache (sharded by user_id)

READ PATH
Client → API → Feed service:
   1. Read precomputed timeline IDs (pushed posts)
   2. Merge with pulled posts from followed celebrities (author index, cached)
   3. Rank candidates (ranking service with features)
   4. Hydrate post content (post cache) + filter (deleted, blocked, privacy)
   5. Return page + cursor
```

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Fan-out strategy
| Strategy | Pros | Cons |
|---|---|---|
| **Push (fan-out on write)** | Fast reads (precomputed), simple read path | Huge write amplification for popular authors; wasted work for inactive followers; slow delivery for celebrities |
| **Pull (fan-out on read)** | No write amplification | Read must query many followees (200 × lookups) → slow, expensive at 200K QPS |
| **Hybrid (decision)** | Push for normal authors; **pull for celebrities** (above threshold, e.g., >100K followers) at read time | Read path merges two sources; threshold tuning |

Refinements:
- **Only fan out to active users** (logged in within ~30 days); inactive users' feeds are rebuilt on demand when they return (pull + backfill).
- Celebrity posts: cached per-author "recent posts" lists → each feed read fetches a handful of celebrity lists (cheap, highly cacheable).
- Threshold based on follower count and posting frequency.

### Deep dive B: Timeline storage & cache
| Decision | Reason |
|---|---|
| Store **post IDs + small metadata** (author, timestamp, score hints) per user, capped at ~500–800 entries | Bounded memory; users rarely scroll deeper |
| Shard by user_id | Even distribution; each feed read hits one shard |
| Replicate cache (2–3 replicas) | Availability; cache is semi-durable (rebuildable from post store + follow graph) |
| Rebuild on miss | Cold users: pull from followees' author indexes, populate cache |
| Post content cache separate | One copy of each post shared by millions of timelines |

### Deep dive C: Ranking pipeline (Staff candidates mention scope boundaries)
```
Candidate generation (~500–1,000 post IDs: pushed + celebrity pulls + recommendations)
  → lightweight filtering (seen, blocked, muted, deleted)
  → feature fetch (author affinity, engagement counts, recency, media type) from feature store
  → scoring model (served online; p99 budget ~50–80 ms)
  → diversity/business rules (avoid 5 posts in a row from one author)
  → page of 50 + cursor (snapshot of ranked list cached briefly per session for stable pagination)
```
- Ranking features updated by stream processing (engagement counters).
- Fallback: if ranking service is slow/unavailable → serve recency-ordered feed (graceful degradation).

### Deep dive D: Deletes, privacy and correctness
- Deleted posts: mark tombstone in post store; **filter at hydration time** (cheap, immediate) rather than removing from millions of timelines; background cleanup.
- Unfollow: filter at read time using followee set (cached) + async removal.
- Privacy changes (account goes private): read-time authorization filter.
**Principle:** fan-out is an optimization; **correctness checks happen at read time**.

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Mitigation |
|---|---|
| Fan-out backlog (viral event) | Partitioned log absorbs bursts; autoscale workers; prioritize active users; SLO on fan-out lag |
| Timeline cache shard loss | Replicas; rebuild from sources on miss (rate-limited to avoid stampede) |
| Ranking service down | Recency fallback |
| Celebrity post stampede | Per-author recent-posts cache with request coalescing; CDN for media |
| Region failure | Feeds served from other regions (timelines replicated async or rebuilt); posting continues in nearest healthy region |
| Bad deploy of ranking model | Shadow/canary models, online metrics guardrails |

**SLIs:** feed load latency p99, feed availability, fan-out lag (post → visible in follower feeds p95), cache hit ratio, ranking timeout rate.

---

## 7. Scaling 10× & Evolution
- 10× followers per user: increase celebrity threshold logic, more pull, more caching of author lists.
- Storage tiering: older posts to cheaper storage; timelines capped.
- Cost: inactive-user fan-out skipping saves a large fraction of writes.
- Multi-region: posts replicated globally (async); fan-out executed per region for local users.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why not pull for everyone with heavy caching?" | "At 200K feed reads/s × ~200 followees, that's ~40M author-list reads/s even with caching — expensive and latency-sensitive. Push makes the common case one cache read; I only pull for the few celebrities." |
| "How do you pick the celebrity threshold?" | "Based on fan-out cost vs read cost: when an author's followers × posts/day exceeds what fan-out workers can deliver within the freshness SLO, switch to pull. Probably ~100K followers; tune with metrics." |
| "What if a user follows 5,000 celebrities?" | "Cap pulled authors per request (top-N by affinity), and precompute a merged celebrity feed per heavy user asynchronously." |
| "How do you keep pagination stable while ranking changes?" | "Cache the ranked candidate list per session for a few minutes keyed by cursor; new posts appear on refresh." |
| "How do you remove a deleted post from 50M timelines?" | "I don't eagerly — hydration filters tombstoned posts immediately; background jobs clean up." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| Chooses push or pull | Quantifies both, chooses hybrid with a threshold and inactive-user optimization |
| Stores full posts in timelines | Stores IDs, hydrates from shared cache |
| Ignores deletes/privacy | Read-time correctness filters; fan-out as optimization |
| No degradation plan | Recency fallback, fan-out lag SLO, stampede protection |

## 10. Common Mistakes
- Fan-out to all followers of celebrities.
- Unbounded timelines.
- Ranking without latency budget or fallback.
- Forgetting media/CDN and post hydration.
