# CDNs & Edge Computing: System Design Notes

> Goal: understand how CDNs reduce latency and origin load, how to design caching (keys, TTLs, invalidation), how traffic gets routed to the edge, how media and APIs are accelerated, and when to run code at the edge.
>
> Progression: **Why CDNs → Architecture (PoPs, tiers) → Request Routing (DNS vs anycast) → Caching Fundamentals → Cache Keys → Invalidation → Origin Protection → Dynamic Content & API Acceleration → Video/Media Delivery → Security at the Edge → Edge Computing → Multi-CDN → Observability & Cost → Failure Modes → Interview Q&A**
>
> Related notes: `dns-system-design-notes.md` (GeoDNS, CNAMEs), `internet-protocol-system-design-notes.md` (anycast, BGP), `tcp-system-design-notes.md` (handshakes, slow start), `tls-system-design-notes.md` (edge termination), `http-versions-system-design-notes.md` (Cache-Control, HTTP/3).

---

## 1. Why CDNs Exist

A **Content Delivery Network** is a globally distributed network of servers (**Points of Presence, PoPs**) that sit between users and your origin, serving content from a location close to the user.

### Problems CDNs solve
| Problem | How a CDN helps |
|---|---|
| **Latency (physics)** | Light in fiber ~5 µs/km; Mumbai ↔ US-East RTT ~200 ms. A nearby PoP cuts RTT to ~5–20 ms for cached content and handshakes |
| **Handshake cost** | TCP + TLS handshakes terminate at the edge (short RTT); edge → origin uses warm, pooled connections |
| **Origin load** | Cache hits never reach the origin → fewer servers, lower egress cost |
| **Bandwidth & scale** | Large events (sales, launches, live sports) served from thousands of edge servers |
| **Availability** | Serve stale content if origin fails; absorb traffic spikes |
| **Security** | DDoS absorption, WAF, bot management, TLS at scale, hide origin IP |
| **Last-mile performance** | HTTP/3, modern TLS, image optimization, compression at the edge |

### Rough numbers to anchor the discussion
- A well-tuned static site can reach **95–99% cache hit ratio** (CHR) → origin sees 1–5% of requests.
- Mumbai user → Mumbai PoP: ~5–15 ms RTT vs ~200 ms to a US origin.
- Cloud egress from origin is usually more expensive than CDN egress, and CDN → origin traffic from the same cloud is often discounted or free (e.g., CloudFront ↔ AWS origins).

### Major providers
Akamai, Cloudflare, Fastly, Amazon CloudFront, Azure Front Door, Google Cloud CDN / Media CDN, Bunny, Edgio-era platforms, plus regional players. Many large companies also run **private CDNs** (Netflix Open Connect, Google Global Cache, Meta's edge) inside ISP networks.

---

## 2. CDN Architecture

```
                    Users (worldwide)
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌───────────┐ ┌───────────┐ ┌───────────┐
   │ Edge PoP  │ │ Edge PoP  │ │ Edge PoP  │   Tier 1: many small PoPs near users
   │ Mumbai    │ │ Frankfurt │ │ Virginia  │   (TLS termination, cache, WAF, edge compute)
   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
         │ cache miss  │             │
         ▼             ▼             ▼
   ┌───────────────────────────────────────┐
   │  Regional / mid-tier cache            │   Tier 2: fewer, bigger caches
   │  ("parent", "shield", "regional edge")│   (aggregate misses)
   └───────────────────┬───────────────────┘
                       │ miss
                       ▼
               ┌──────────────┐
               │ Origin shield│   Optional single designated PoP per origin
               └──────┬───────┘
                      ▼
               ┌──────────────┐
               │   Origin     │   S3/Blob, LB + app servers, media packager
               └──────────────┘
```

### Components inside a PoP
| Component | Role |
|---|---|
| Anycast / load balancer | Distributes incoming connections across servers in the PoP |
| **Reverse proxy cache** | NGINX/Varnish/ATS-like or custom (Cloudflare's Pingora, Fastly's Varnish-based) |
| Storage tiers | RAM (hottest), SSD/NVMe, sometimes HDD for long tail |
| TLS termination | Certificates for millions of customer domains (SNI-based selection) |
| Security stack | DDoS filtering, WAF, bot management, rate limiting |
| Edge compute runtime | Workers / Functions (V8 isolates, WebAssembly) |
| Logging/metrics pipeline | Streams logs to customers and analytics |

### Within-PoP cache efficiency
- **Consistent hashing** of URLs across servers in a PoP → each object stored once per PoP instead of on every server (higher effective capacity, higher hit ratio).
- **Request collapsing / coalescing**: many simultaneous misses for the same object → only one request goes upstream; others wait (prevents thundering herd).

### Tiered caching (why mid-tiers matter)
Without tiers: N edge PoPs each miss independently → origin sees up to N requests per object.
With tiers: edge misses go to a regional parent → origin sees ~1 request per object per parent (or 1 with an origin shield).
```
Origin requests per new object:
  No tiering:      ~#PoPs (hundreds)
  Regional tier:   ~#regions (handful)
  Origin shield:   ~1
```
**Trade-off:** extra hop latency on misses, and the shield is a concentration point (choose a shield location close to the origin).

---

## 3. Getting Users to the Right PoP (Request Routing)

| Method | How | Pros | Cons |
|---|---|---|---|
| **DNS-based** | Your hostname CNAMEs to the CDN (`www.example.com → example.cdn.net`); CDN's authoritative DNS returns the IP of a nearby/healthy PoP based on resolver location, latency maps, load | Fine-grained steering, load-aware | Based on resolver location (ECS helps); caching delays changes |
| **Anycast** | Same IP advertised from all PoPs via BGP; network delivers to the "nearest" PoP | Simple, fast failover (withdraw route), natural DDoS spreading | Less control over steering; BGP "nearest" ≠ lowest latency; route changes can break long connections |
| **Hybrid** | Anycast IPs per region returned by DNS | Balance of both | More complex |

- **Cloudflare**: anycast everywhere (same IPs at every PoP).
- **Akamai**: primarily DNS-based mapping with very many PoPs (including inside ISPs).
- **CloudFront, Fastly, Azure Front Door, Google**: mixes of DNS steering and anycast.

### Onboarding patterns
| Pattern | How |
|---|---|
| CNAME setup | `www.example.com CNAME d111.cloudfront.net` (apex needs ALIAS/flattening) |
| Full DNS delegation | Move NS to the CDN (e.g., Cloudflare) — CDN also becomes your DNS provider |
| TLS | CDN obtains/manages certificates (ACME, often automatic) or you upload yours |
| SaaS custom domains | Each customer's domain CNAMEs to you; CDN issues certs on demand ("Cloudflare for SaaS", Fastly/Akamai equivalents) |

---

## 4. Caching Fundamentals

### Request flow at the edge
```
Request → Edge computes cache key → lookup
   HIT   → serve from cache (check freshness)
   STALE → revalidate (conditional request with ETag/If-Modified-Since) or serve stale
   MISS  → fetch from parent tier / origin → store (if cacheable) → serve
```

### What controls caching
1. **Origin response headers** (`Cache-Control`, `Expires`, `ETag`, `Last-Modified`, `Vary`, `Set-Cookie`).
2. **CDN configuration** (cache rules/behaviors that override or supplement headers, default TTLs, min/max TTL).
3. **CDN-specific headers**: `Surrogate-Control` (Fastly/Akamai), `CDN-Cache-Control` (RFC 9213, targeted at CDNs), `Cloudflare-CDN-Cache-Control` → set **edge TTL separately from browser TTL**.

### Important directives (recap from HTTP notes)
| Directive | Edge behavior |
|---|---|
| `public, max-age=N` | Cacheable by edge and browser for N s |
| `s-maxage=N` | Edge TTL (overrides max-age for shared caches) |
| `private` | Edge must not cache (user-specific) |
| `no-store` | Nobody caches |
| `no-cache` | Cache but revalidate every time |
| `stale-while-revalidate=N` | Serve stale up to N s while refreshing asynchronously → hides origin latency |
| `stale-if-error=N` | Serve stale if origin errors/unreachable → resilience |
| `immutable` | Browser never revalidates (fingerprinted assets) |

### Default cacheability gotchas
- Responses with **`Set-Cookie`** are usually **not cached** (or cookies stripped) → watch frameworks adding session cookies to every response.
- Requests with `Authorization` aren't cached unless explicitly allowed.
- Most CDNs only cache `GET`/`HEAD` by default (QUERY support varies).
- `Vary: *` or `Vary: Cookie` kills cacheability.
- Error responses (404, 5xx) can be cached briefly (**negative caching**) — useful against floods of 404s, dangerous if a transient 5xx gets cached long.

### Cache hit ratio (CHR)
```
CHR = cache hits / total requests     (request-based)
Byte hit ratio = bytes served from cache / total bytes   (often more important for cost)
Origin offload = 1 − (origin requests / edge requests)
```
Ways to improve CHR:
- Long TTLs on versioned/fingerprinted assets.
- Normalize cache keys (strip irrelevant query params, sort params, lowercase).
- Tiered caching / origin shield.
- Avoid unnecessary `Vary` and cookies.
- `stale-while-revalidate`.
- Larger cache (more PoP storage — not under your control except plan/tier).

### Long-tail content
Objects requested rarely (old photos, deep catalog videos) get evicted (LRU-like policies) → low CHR. Tiered caches and larger mid-tier storage help; private CDNs pre-position content (Netflix fills Open Connect appliances overnight based on predicted popularity).

---

## 5. Cache Keys

The **cache key** determines which requests share a cached response.

Default: `scheme + host + path + query string` (varies by provider).

### Designing keys
| Decision | Guidance |
|---|---|
| **Query strings** | Include only params that change the response (allow-list). Exclude tracking params (`utm_*`, `fbclid`, `gclid`) — otherwise each campaign link is a separate cache entry |
| Param order | Normalize/sort (`?a=1&b=2` = `?b=2&a=1`) |
| **Headers** | Add only when needed (`Accept-Encoding` handled specially; `Accept-Language` if localized) |
| Device type | Prefer responsive design; if variants needed, use a normalized header (`X-Device: mobile/desktop`) computed at the edge instead of raw `User-Agent` |
| Cookies | Avoid; if needed, include only the specific cookie (e.g., `currency`, `ab_group`) |
| Geography | Include country only for geo-specific content |
| Host | Include for multi-tenant/multi-domain setups (avoid cross-tenant leakage) |

### Cache key risks
| Risk | Description |
|---|---|
| **Cache poisoning** | An *unkeyed* input (e.g., `X-Forwarded-Host` header) changes the response; attacker's poisoned response is cached and served to everyone. Mitigate: don't let unkeyed headers influence responses; normalize/strip headers at the edge |
| **Web cache deception** | Attacker tricks the CDN into caching a private page (e.g., `/account/profile.css` served by the app as `/account/profile` with user data, but the CDN caches because of the `.css` extension). Mitigate: cache by explicit rules + origin `Cache-Control: private`, not by extension alone; return 404 for unexpected paths |
| **Data leakage** | User-specific response cached without user in key → served to others. Always mark personalized responses `private`/`no-store` |
| Fragmentation | Too many key variations → low CHR |

---

## 6. Cache Invalidation

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

### Strategies
| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Versioned / fingerprinted URLs** | `app.3f9a2c.js`, `/v42/logo.png`; new deploy = new URL | Instant, no purge needed, infinite TTLs, safe rollbacks | Needs build tooling; HTML must reference new names (HTML itself short-TTL) |
| **TTL expiry** | Let objects expire naturally | Simple | Staleness up to TTL |
| **Purge by URL** | API call to evict specific objects | Precise | Many URLs → many calls; propagation time |
| **Purge by tag / surrogate key** | Responses tagged (`Surrogate-Key: product-42 category-7`); purge all objects with a tag | Invalidate related content (product page, listings, API responses) in one call | Requires tagging discipline at origin |
| **Purge by prefix / wildcard** | `/images/products/*` | Broad | Can cause origin stampede |
| **Purge everything** | Nuclear option | Fixes anything | **Thundering herd** on the origin; avoid in production peaks |
| **Soft purge** | Mark stale instead of deleting → still serve stale while revalidating | Avoids origin spikes | Briefly stale |
| **Event-driven invalidation** | CMS/DB change events → purge API (via queue) | Near-real-time freshness | Pipeline to maintain; must handle purge failures/retries |

### Purge propagation
- Fastly advertises purges in roughly ~150 ms globally; Cloudflare and others in seconds; CloudFront invalidations have historically taken longer (seconds to minutes) and charge beyond a free quota. (Check current provider docs.)
- Design for **eventual consistency**: a purge isn't atomic across all PoPs.

### Recommended pattern
```
Static assets:   fingerprinted URLs + Cache-Control: public, max-age=31536000, immutable
HTML pages:      short edge TTL (e.g., 60 s) + stale-while-revalidate + purge on publish
API (public):    s-maxage short + surrogate keys + event-driven purge
API (private):   no caching at edge (private/no-store), or edge auth + per-user keys only if carefully designed
```

---

## 7. Origin Protection & Design

### Protecting the origin
| Technique | Purpose |
|---|---|
| **Origin shield / tiered cache** | Collapse misses → origin sees far fewer requests |
| **Request collapsing** | One upstream fetch for concurrent misses |
| **stale-while-revalidate / stale-if-error** | Serve during refresh or origin failure |
| **Lock down origin to CDN only** | Allow only CDN IP ranges (CloudFront managed prefix lists, Cloudflare IP lists), **authenticated origin pulls (mTLS)**, secret header checked by origin, or private connectivity (Cloudflare Tunnel, Azure Front Door Private Link, CloudFront VPC origins) → attackers can't bypass the CDN/WAF |
| **Origin access control for object storage** | S3 Origin Access Control (OAC), Azure Blob with Front Door Private Link → bucket not public |
| Rate limits on cache-busting | Attackers append random query strings to force misses (`?x=random`) → normalize/allow-list query params, rate limit at edge |
| Origin failover | Primary + secondary origin groups (another region or static fallback bucket) |
| Capacity planning | Origin must survive **cold cache** scenarios (new deploy with purge-all, CDN failover to another provider, region-wide eviction) |

### Thundering herd scenarios
| Trigger | Mitigation |
|---|---|
| Purge-all during peak | Soft purge, staggered purges, versioned URLs |
| Popular object expires simultaneously everywhere | Request collapsing, tiered cache, SWR, TTL jitter |
| CDN provider failover to a cold second CDN | Pre-warm, keep second CDN carrying some traffic (active-active multi-CDN) |
| Launch / ticket sale | Pre-warm caches, waiting room at edge |

---

## 8. Dynamic Content & API Acceleration

Even **uncacheable** content benefits from a CDN:

| Technique | Benefit |
|---|---|
| **Edge TLS termination** | TCP + TLS handshake over ~10 ms instead of ~200 ms |
| **Warm, persistent edge → origin connections** | No handshake or slow start per user request |
| **Optimized backbone routing** | CDN's private network / route optimization (Cloudflare Argo, Akamai SureRoute, CloudFront via AWS backbone, Azure Front Door via Microsoft WAN) avoids congested public Internet paths |
| **HTTP/2 / HTTP/3 to clients** | Even if origin only speaks HTTP/1.1 |
| **Compression** | Brotli/gzip/zstd at the edge |
| **Micro-caching** | Cache dynamic responses for 1–5 s → huge offload for hot endpoints (e.g., trending feed, scoreboard) with near-real-time freshness |
| Connection coalescing | Fewer connections per user |
| **103 Early Hints** | Edge sends preload hints while origin generates HTML |
| Edge-side includes (ESI) / edge composition | Cache page fragments separately (static layout + dynamic user widget) |

### Latency example: dynamic API call, Mumbai user → US-East origin (RTT 200 ms)
```
Without CDN (new connection):
  TCP 200 + TLS 200 + request/response 200 + server time  ≈ 600 ms + server
With CDN (PoP in Mumbai, warm connection to origin):
  TCP 10 + TLS 10 + edge→origin request 200 (warm, no handshake) + server ≈ 220 ms + server
```

### Caching APIs at the edge
| API type | Edge strategy |
|---|---|
| Public read-only (catalog, prices, config, feature flags) | Cache with short `s-maxage` + surrogate-key purges |
| Personalized (cart, profile) | `private`/`no-store`; accelerate only |
| Search/GraphQL | Cache via GET/persisted queries or QUERY method (if supported); key on normalized body/params |
| Auth-required but same for all authorized users (e.g., B2B docs) | Validate JWT at the edge, then serve from shared cache (key excludes user) |
| Healthcare/PHI | **Never cache PHI at shared edge caches**; `no-store`; check provider compliance (BAA availability for HIPAA) |

---

## 9. Video & Large Media Delivery

Video is the majority of Internet traffic and the classic CDN use case.

### Adaptive Bitrate Streaming (ABR)
```
Source video → Encoder/transcoder → multiple renditions (240p…4K, different bitrates)
             → Packager → segments (2–6 s chunks) + manifest/playlist
             → Origin (storage / just-in-time packager)
             → CDN → Player picks bitrate per segment based on measured bandwidth
```
| Protocol | Notes |
|---|---|
| **HLS** (Apple) | `.m3u8` playlists + segments; universal |
| **MPEG-DASH** | `.mpd` manifests; codec-agnostic |
| **CMAF** | Common segment format usable by HLS and DASH → store once, serve both |
| **LL-HLS / LL-DASH** | Low-latency variants (~2–5 s glass-to-glass) using partial segments |
| **WebRTC** | Sub-second latency for interactive streams (different architecture: SFUs, not caches) |

### Why ABR works well with CDNs
- Segments are just **HTTP objects** → cacheable, scalable, work with any CDN.
- For live events, every viewer requests the same few segments → **extremely high CHR** at edges; request collapsing is critical as a new segment appears.
- Manifests change frequently (live) → short TTLs; segments are immutable → long TTLs.

### Large file delivery
- **Range requests** (`206 Partial Content`) for seeking and resumable downloads; CDNs may fetch/cache in chunks ("slice" caching).
- Software updates / game patches: pre-position, peer-assisted delivery, or dedicated download CDNs.
- **Signed URLs / signed cookies / tokens** to protect paid content (CloudFront signed URLs, Akamai token auth); DRM (Widevine, FairPlay, PlayReady) for content protection.

### Image optimization at the edge
Resize, crop, convert to WebP/AVIF based on `Accept` header and device, quality tuning — via URL parameters (`/img/w=400,f=auto/photo.jpg`) or automatic. Cache each variant (normalize variants to avoid key explosion).

---

## 10. Security at the Edge

| Capability | Purpose |
|---|---|
| **DDoS protection** | Volumetric (L3/L4) absorbed by huge anycast capacity; L7 floods mitigated by rate limiting, challenges, bot detection |
| **WAF** | Block OWASP Top 10 patterns (SQLi, XSS), virtual patching of known CVEs (e.g., Log4Shell rules rolled out within hours) |
| **Bot management** | Distinguish humans, good bots (search engines) and bad bots (scrapers, credential stuffing) via fingerprinting, behavior, challenges (Turnstile/CAPTCHA) |
| **Rate limiting** | Per IP / API key / path at the edge, before origin |
| **API protection** | Schema validation, JWT validation, mTLS for API clients at the edge |
| **TLS at scale** | Managed certificates, modern ciphers, HSTS, minimum TLS version enforcement |
| **Hide origin** | Origin IP not exposed (DNS points to CDN) — but leaks via old DNS records, email headers, subdomains; enforce origin lockdown |
| **Geo-blocking / IP reputation** | Compliance, sanctions, abuse reduction |
| **Waiting rooms** | Queue users during traffic spikes (ticket sales, vaccine registration portals) |
| **Zero Trust access** | Edge-based identity-aware proxies (Cloudflare Access, Akamai EAA, Zscaler) replace VPNs |

### DDoS scale reference
Record DDoS attacks are measured in **multiple Tbps** (volumetric) and **hundreds of millions of requests/sec** (HTTP/2 Rapid Reset, 2023). Only large anycast networks can absorb these → a core reason to front public services with a CDN.

### Security pitfalls
- Caching authenticated content (data leakage).
- Cache poisoning / web cache deception (see §5).
- Origin reachable directly (bypasses WAF).
- Overly broad WAF rules blocking legitimate traffic (always use "log/simulate" mode first).
- Trusting `X-Forwarded-For` from anyone — only trust the CDN's client-IP header (`CF-Connecting-IP`, `True-Client-IP`, `X-Forwarded-For` appended by known CDN ranges).

---

## 11. Edge Computing

### What it is
Running **your code inside CDN PoPs** (or other edge locations), close to users, instead of only in central cloud regions.

### Edge platforms
| Platform | Runtime model | Notes |
|---|---|---|
| **Cloudflare Workers** | V8 isolates (JS/TS, WebAssembly; Python, Rust via Wasm) | Runs in every PoP, ~ms cold starts; ecosystem: KV, Durable Objects, D1 (SQLite), R2 (object storage), Queues, AI inference |
| **Fastly Compute** | WebAssembly (Rust, Go, JS…) | Very fast startup; strong isolation per request |
| **Akamai EdgeWorkers** (+ Linode/Akamai Cloud compute) | JS on V8 | Plus distributed cloud compute |
| **AWS CloudFront Functions** | Lightweight JS | Sub-ms, header/URL manipulation only, at all edge locations |
| **AWS Lambda@Edge** | Node.js/Python Lambda | Runs in regional edge caches; more capable, slower cold starts, higher cost |
| **Azure Front Door Rules Engine** | Declarative rules | Plus Azure Functions in regions behind |
| **Vercel / Netlify Edge Functions, Deno Deploy** | V8 isolates | Frontend-framework integrated (Next.js middleware) |

### Isolates vs containers
| | V8 isolates / Wasm | Containers / microVMs (Lambda) |
|---|---|---|
| Cold start | ~0–5 ms | 100 ms – seconds |
| Memory per instance | ~MBs | 100s of MBs |
| Density | Thousands per machine | Fewer |
| Language support | JS/TS, Wasm-compiled languages | Anything |
| Limits | CPU time per request (ms-scale), limited APIs, no arbitrary TCP sockets / native libs (improving) | More flexible |

### Good edge use cases
| Use case | Why at the edge |
|---|---|
| **Request routing / rewrites / redirects** | A/B routing, localization, legacy URL redirects without origin hits |
| **Authentication checks** | Validate JWT/session tokens, reject unauthorized requests early |
| **Personalization of cached content** | Assemble cached page + small personalized bits (geo, A/B bucket, logged-in state) |
| **A/B testing & feature flags** | Assign bucket at the edge, consistent per user via cookie |
| **Header manipulation & security headers** | CSP, HSTS, CORS |
| **Bot filtering, custom rate limits** | Stop abuse before origin |
| **Image/content transformation** | Resize, format conversion |
| **Edge API aggregation (BFF)** | Combine several origin calls, cache parts |
| **Geo-compliance routing** | Route EU users to EU origin, block restricted regions |
| **Static site generation + edge rendering (SSR)** | Render pages near users (Next.js/Remix at edge) |
| **AI inference at the edge** | Small models / embeddings close to users (Workers AI and similar) |
| **IoT/telemetry pre-processing** | Filter/aggregate before sending to core |

### Poor edge use cases
| Anti-pattern | Why |
|---|---|
| Heavy, long-running compute | CPU-time limits, cost |
| **Chatty access to a central database** | Edge function in Mumbai calling a DB in US-East on every request → worse latency than running in the region (each DB round trip = 200 ms) |
| Strongly consistent, write-heavy workloads | Global consistency requires coordination across regions |
| Large dependencies / native libraries | Runtime limits |
| Regulated data processing without controls | Data might be processed in many jurisdictions unless restricted |

> **Key insight:** edge compute helps when the code can run with **data that's at the edge** (cache, request, cookie, edge KV) or when it **reduces round trips**. If every request needs the central database, put compute next to the database.

### State at the edge
| Store | Consistency | Use |
|---|---|---|
| **Edge KV** (Cloudflare KV, Fastly KV/Config Store, Vercel Edge Config) | **Eventually consistent** (global propagation can take seconds to ~1 minute); read-optimized | Config, feature flags, redirects, allow-lists |
| **Durable Objects** (Cloudflare) | Strongly consistent single-instance actor per key (lives in one location) | Coordination: chat rooms, counters, rate limiters, collaborative editing sessions |
| **Edge SQL** (Cloudflare D1, Turso/libSQL replicas) | Single primary + read replicas | Read-heavy relational data close to users |
| Object storage (R2, S3 + CDN) | Strong read-after-write per object (provider-dependent) | Assets, uploads |
| Global databases (DynamoDB Global Tables, Cosmos DB, Spanner, CockroachDB) | Configurable; multi-region | Edge functions read from nearest replica |
| Cache API | Per-PoP, ephemeral | Memoize computed responses |

**Consistency trade-off:** data that's fast everywhere is either eventually consistent or has a single home location (latency for far users). This is the CAP/PACELC trade-off showing up at the edge.

### Edge compute in a design
```
User → Edge PoP
        ├─ Edge function: auth check (JWT), A/B bucket, geo routing, rate limit
        ├─ Cache lookup (HTML shell, API responses)
        └─ Miss/dynamic → regional origin (nearest region with data)
                            └─ Regional DB replica / primary
```

---

## 12. Multi-CDN

### Why
| Reason | Detail |
|---|---|
| **Resilience** | A single CDN outage can take you down (Fastly June 2021: one customer's config change triggered a bug → major sites offline ~1 hour; Cloudflare Nov 2025: a malformed, oversized bot-management configuration file crashed core proxies → widespread outage of many major sites) |
| Performance | Different CDNs perform better in different countries/ISPs (e.g., India, China, Africa) |
| Cost / negotiation | Commit splits, leverage |
| Capacity | Very large events (live sports, OTT launches) |
| Compliance / geography | China requires local ICP license and in-country providers |

### How traffic is split
| Method | Notes |
|---|---|
| **DNS-based steering** | Managed DNS (NS1, Route 53, Azure Traffic Manager, Akamai/IBM NS1 Connect, Cedexis-style RUM) returns CDN A or CDN B by weight, geo, or **real user measurements (RUM)** |
| Client-side switching | Video players switch CDN per segment on errors/throughput (common in OTT: manifest contains multiple CDN base URLs) |
| Edge-level failover | One CDN as primary, origin-level failover to another |

### Challenges
- **Feature parity**: WAF rules, edge functions, cache rules, purge APIs differ → abstract via config-as-code (Terraform) or limit to common features.
- **Cache warmth**: secondary CDN with little traffic has a cold cache → origin spike on failover. Run active-active with meaningful share.
- **Certificates & TLS**: same domains on multiple CDNs; certificate management for each.
- **Purges**: must purge on all CDNs.
- **Observability**: normalize logs/metrics across providers.
- **Cost**: committed spend on each.

---

## 13. Observability & Cost

### Metrics to monitor
| Metric | Why |
|---|---|
| **Cache hit ratio** (request + byte) by path/content type | Efficiency, cost |
| Origin offload, origin request rate | Origin capacity planning |
| **TTFB** at edge vs origin | Latency breakdown |
| Edge and origin error rates (4xx/5xx), `5xx` from origin vs edge | Distinguish origin problems from CDN problems |
| Bandwidth / egress by region | Cost |
| Real User Monitoring (RUM): LCP, TTFB, video start time, rebuffering ratio | User experience |
| Purge latency & failures | Freshness |
| WAF/bot blocks, false positives | Security tuning |

### Debug headers
| Header | Provider |
|---|---|
| `X-Cache: Hit from cloudfront` / `Miss from cloudfront`, `X-Amz-Cf-Pop` | CloudFront |
| `CF-Cache-Status: HIT/MISS/EXPIRED/BYPASS/DYNAMIC`, `CF-Ray` | Cloudflare |
| `X-Served-By`, `X-Cache`, `X-Cache-Hits` | Fastly |
| `X-Cache` / `X-Akamai-*` (with debug Pragma headers) | Akamai |
| `X-Azure-Ref`, `X-Cache` | Azure Front Door |
| `Age` (standard) | Seconds the object has been in cache |

### Cost model
| Cost element | Notes |
|---|---|
| Egress bandwidth (per GB, by region) | Usually largest; India/South America/Africa/Oceania often pricier than US/EU |
| Requests (per 10K/1M) | Matters for small-object, high-RPS APIs |
| Origin egress (cloud → CDN) | Often free/discounted from same-cloud origins |
| Edge compute (per request / CPU time) | Watch high-traffic functions |
| Purges/invalidations beyond quota | CloudFront charges per path after free tier |
| Security add-ons (WAF rules, bot management, DDoS advanced) | Often significant |
| Log streaming | Volume-based |

Cost levers: higher CHR, tiered cache/shield, compression and modern image formats, right-sizing video bitrates, committed-use contracts, multi-CDN negotiation.

---

## 14. Failure Modes

| Failure | Symptom | Mitigation |
|---|---|---|
| Origin down | 5xx at edge | `stale-if-error`, origin failover groups, static fallback page |
| CDN provider outage | Site unreachable worldwide | Multi-CDN with DNS steering, documented bypass (DNS to origin, if origin can take the load and is protected) |
| Bad CDN config deploy | Global breakage in seconds (config propagates fast) | Config-as-code, staged rollouts, canary PoPs, quick rollback |
| Cache poisoning | Wrong/malicious content served to many users | Key design, strip unkeyed headers, purge |
| Cached private data | Data leak | `private`/`no-store`, key design, review rules |
| Purge storm | Origin overload | Versioned URLs, soft purge, shield |
| Stale content | Users see old prices/pages | Shorter TTLs + event-driven purges, surrogate keys |
| Certificate expiry or misissuance at edge | TLS errors | Managed certs, expiry monitoring |
| Geo-routing errors | Users sent to far PoP | RUM monitoring, provider support, anycast |
| Edge function bug | Every request fails | Feature flags, gradual rollout, fail-open design for non-critical logic |
| Thundering herd on new object (e.g., live segment) | Origin spike | Request collapsing, shield |

---

## 15. Reference Architectures

### A. Global web app / e-commerce
```
User → DNS (CNAME to CDN) → Anycast CDN edge
   ├─ WAF + bot mgmt + rate limit
   ├─ Edge function: geo → currency/locale, A/B bucket, auth pre-check
   ├─ Static assets: fingerprinted, 1-year immutable TTL
   ├─ HTML: 60 s edge TTL + SWR, purge on publish
   ├─ Public APIs (catalog, prices): micro-cache 5–30 s + surrogate keys
   └─ Private APIs (cart, checkout): pass-through, accelerated
         ↓ (origin shield)
   Regional LB (locked to CDN IPs / mTLS) → services → DB
```

### B. Video streaming (VOD + live)
```
Ingest → transcode (ABR ladder) → package (CMAF, HLS/DASH, DRM) → origin storage
  → origin shield → multi-CDN (DNS/RUM steering + player-side CDN switching)
  → players (ABR selection per segment)
Manifests: short TTL (live); segments: long TTL, immutable; signed URLs/tokens
```

### C. Multi-tenant SaaS with custom domains
```
customer.com CNAME → tenants.saas.com (CDN)
CDN issues certs per custom hostname (ACME, on demand)
Edge function maps Host → tenant ID → routes to tenant's region / cell
Cache key includes Host (no cross-tenant leakage)
```

### D. Healthcare patient portal (compliance-aware)
```
CDN/WAF (provider with BAA where PHI transits) → TLS 1.2+/1.3
Static UI assets cached; all PHI API responses Cache-Control: no-store
Edge: WAF, bot protection, rate limiting, geo restrictions
Origin locked down (Private Link / mTLS) → re-encrypted to backends
Audit logging, no PHI in URLs (use POST/QUERY bodies), log scrubbing at edge
```

---

## 16. Interview Usage: Where CDNs Show Up

1. **Almost every user-facing design** (URL shortener, Instagram, YouTube, news site, e-commerce): "Static assets and media served via CDN, with fingerprinted URLs and long TTLs."
2. **Read-heavy, global designs**: "Edge caching + origin shield cuts origin load by 95%+; micro-caching for hot dynamic endpoints."
3. **Video platforms**: ABR (HLS/DASH), segment caching, live request collapsing, multi-CDN, signed URLs.
4. **Flash sales / ticketing**: edge waiting rooms, rate limiting, pre-warmed caches, origin protection.
5. **Latency questions**: edge TLS termination + warm origin connections + HTTP/3.
6. **Security**: DDoS absorption, WAF, origin lockdown.
7. **Edge compute**: auth at edge, A/B testing, personalization, geo routing — and its limits (data locality, consistency).

### Phrases to have ready
- "I'd serve fingerprinted static assets from the CDN with a one-year immutable TTL, and keep HTML on a short TTL with stale-while-revalidate."
- "An origin shield collapses misses so the origin sees roughly one request per object instead of one per PoP."
- "Even uncacheable API traffic benefits because TLS terminates at a nearby PoP and the edge reuses warm connections to the origin."
- "Personalized responses are marked private or no-store; the cache key never includes user-specific data unless it's deliberately designed."
- "Edge functions help only when the data they need is at the edge; otherwise compute should sit next to the database."
- "To survive a CDN outage, I'd run active-active multi-CDN with DNS steering so the secondary cache stays warm."

---

## 17. Practice Questions (with short answers)

**Q1. How does a CDN reduce latency for content that can't be cached?**
TLS and TCP handshakes terminate at a nearby PoP (short RTT), the edge keeps warm persistent connections to the origin, routes over an optimized backbone, and serves HTTP/2/3 to the client.

**Q2. Your cache hit ratio is 40%. How do you improve it?**
Inspect misses by path; normalize cache keys (drop `utm_*` params, sort params), remove unnecessary `Vary`/cookies, fingerprint assets and lengthen TTLs, add tiered caching/origin shield, use `stale-while-revalidate`, micro-cache hot dynamic endpoints.

**Q3. How do you deploy a new frontend version without serving stale JS?**
Fingerprinted asset filenames with immutable long TTLs; HTML with a short TTL (or purge on deploy) references the new filenames. Old and new assets coexist, enabling instant rollbacks.

**Q4. What is an origin shield and what's its trade-off?**
A designated mid-tier cache that all edge misses go through, so the origin sees ~one request per object. Trade-off: extra hop on misses and a concentration point (choose near origin).

**Q5. How do you invalidate all pages showing product 42 when its price changes?**
Tag responses with surrogate keys (`product-42`) and purge by tag from an event-driven pipeline on price change; combine with short TTLs as a safety net.

**Q6. Explain web cache poisoning and how to prevent it.**
An unkeyed request input (e.g., `X-Forwarded-Host`) alters the response, which gets cached and served to all users. Prevent by not letting unkeyed headers affect responses, normalizing/stripping headers at the edge, and keying on anything that legitimately varies the response.

**Q7. How do you stop attackers bypassing your CDN and hitting the origin directly?**
Allow only CDN IP ranges, use authenticated origin pulls (mTLS) or a secret header, or connect privately (tunnels/Private Link); keep the origin IP out of public DNS and other leaks.

**Q8. Where would you use edge compute, and where not?**
Use it for auth checks, redirects, A/B bucketing, geo routing, personalization of cached pages, bot filtering and image transforms. Avoid it for logic that needs many round trips to a central database or strong global consistency.

**Q9. How would you design live-stream delivery for 10 million concurrent viewers?**
ABR encoding into CMAF segments, packager origin, origin shield, request collapsing for each new segment, multi-CDN with RUM-based steering and player-side failover, short-TTL manifests and long-TTL segments, signed URLs, and pre-provisioned capacity.

**Q10. Why use multi-CDN, and what's the hardest part?**
Resilience to provider outages, regional performance and cost leverage. Hardest parts: feature parity (rules, WAF, edge code), keeping secondary caches warm, and unified purging/observability.

**Q11. A purge-all during peak traffic took down the origin. What should have been done?**
Use versioned URLs to avoid broad purges, soft purge (serve stale while revalidating), tag-based targeted purges, origin shield and request collapsing, and staggered purges.

**Q12. Can you cache authenticated API responses at the edge?**
Only if the response is identical for all authorized users: validate the token at the edge and cache on a key that excludes the user. User-specific responses must be `private`/`no-store`. Never cache PHI/PII in shared caches.

**Q13. Why might an edge function make an API slower?**
If it calls a central database or API multiple times per request, each call pays the long-haul RTT from the edge. Running the logic in the region next to the data, or caching data at the edge, is faster.

**Q14. How do you measure whether your CDN is effective?**
Request and byte hit ratio, origin offload, edge vs origin TTFB, RUM metrics (LCP, TTFB by country), error rates split by edge vs origin, video start time and rebuffering, cost per GB served.

---

## 18. One-Page Cheat Sheet

```
CDN = global PoPs between users and origin: cache + TLS termination + security + compute
Routing to PoP: DNS mapping (resolver-based, ECS) vs anycast (BGP) vs hybrid
Tiers: edge → regional/mid-tier → origin shield → origin; request collapsing; consistent hashing in PoP
Cache control: Cache-Control (s-maxage, private, no-store, SWR, stale-if-error, immutable),
               CDN-Cache-Control / Surrogate-Control for edge-only TTLs
Not cached by default: Set-Cookie, Authorization, non-GET, Vary: Cookie
CHR (request + byte), origin offload — target 90%+ for static-heavy sites
Cache key: allow-list query params, strip utm_*, normalize; add headers/cookies sparingly
Risks: cache poisoning (unkeyed inputs), web cache deception, private data leaks, fragmentation
Invalidation: fingerprinted URLs (best) > tag/surrogate-key purge > URL purge > purge-all (herd!)
Soft purge, event-driven purges; purges are eventually consistent across PoPs
Origin protection: shield, collapsing, SWR/stale-if-error, lock origin to CDN (IP lists/mTLS/private link)
Dynamic acceleration: edge TLS, warm origin conns, backbone routing, HTTP/3, micro-caching (1–5 s), 103 Early Hints
Video: ABR (HLS/DASH/CMAF), segments immutable long TTL, manifests short TTL, signed URLs, DRM
Security: DDoS (Tbps-scale), WAF, bots, rate limits, waiting rooms, trust only CDN client-IP header
Edge compute: isolates/Wasm (ms cold start, CPU limits) vs Lambda@Edge; good for auth, routing,
              A/B, personalization, transforms; bad for chatty central-DB access
Edge state: KV (eventual), Durable Objects (strong, single location), edge SQL replicas
Multi-CDN: resilience (Fastly 2021, Cloudflare Nov 2025), DNS/RUM steering, keep secondary warm
Healthcare: never cache PHI at shared edges; no-store; BAA-capable provider; no PHI in URLs
```

---

### Suggested next topics (in order)
1. Load balancers & proxies (L4 vs L7, Envoy, global load balancing)
2. Caching strategies beyond the CDN (Redis, cache-aside, write-through, consistency)
3. WebSockets, SSE, WebTransport, long polling (real-time delivery)
4. API gateways, rate limiting and API design
5. Service discovery & service mesh
