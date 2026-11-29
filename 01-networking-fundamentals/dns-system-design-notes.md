# DNS (Domain Name System): System Design Notes

> Goal: understand DNS deeply enough to use it for traffic management (failover, GeoDNS, weighted routing), reason about caching and TTL trade-offs, design for DNS failures, and explain DNSSEC and encrypted DNS.
>
> Progression: **What DNS Is → Namespace & Hierarchy → Record Types → Resolution Step by Step → Caching & TTLs → Transport (UDP/TCP/EDNS) → Authoritative Infrastructure (anycast, providers) → Traffic Management (GeoDNS, latency, weighted, failover) → DNS in Cloud & Kubernetes → Client-Side DNS Behavior → DNSSEC → Encrypted DNS (DoT/DoH/DoQ) → Attacks & Outages → Interview Q&A**
>
> Related notes: `internet-protocol-system-design-notes.md` (anycast), `udp-quic-http3-system-design-notes.md` (HTTPS records, DoQ), `tls-system-design-notes.md` (ECH, CAA, ACME DNS-01).

---

## 1. What DNS Is

DNS is a **globally distributed, hierarchical, eventually consistent key-value database** that maps names to data (mostly IP addresses).

```
api.example.com  ──DNS──►  203.0.113.10
```

### Why it matters in system design
| Role | Example |
|---|---|
| Service discovery on the Internet | Clients find your edge/LB by name |
| **Traffic management** | GeoDNS, latency-based, weighted (canary), failover routing |
| Decoupling | Change IPs/providers without changing clients |
| Internal service discovery | Kubernetes CoreDNS, Consul DNS, cloud private zones |
| Ownership proof | ACME DNS-01, domain verification TXT records (Google, Microsoft 365) |
| Email routing & security | MX, SPF, DKIM, DMARC |
| Security policy | CAA (which CAs may issue certs), DNSSEC, HTTPS/SVCB (ECH keys) |

### Key characteristics
- **Read-heavy, write-rare** → aggressively cached at many layers.
- **Eventually consistent** — changes propagate as caches expire (TTL).
- **Hierarchical delegation** — no single server knows everything.
- Mostly **UDP port 53**, TCP 53 for large responses and zone transfers.
- A **critical dependency**: if DNS fails, everything "is down" even when servers are healthy.

---

## 2. Namespace & Hierarchy

```
                         . (root)
          ┌──────────────┼───────────────┐
         com            org              in        ← TLDs (gTLD, ccTLD)
          │              │               │
       example        wikipedia         co         ← second-level domains
          │                              │
   ┌──────┼──────┐                     example
  www    api    mail                     │
                                        www
```

| Term | Meaning |
|---|---|
| **FQDN** | Fully qualified name with trailing dot: `api.example.com.` |
| **Label** | Each part (`api`, `example`, `com`); max 63 chars; whole name max 253 |
| **Root zone** | Top of the tree, served by **13 root server identities** (`a`–`m.root-servers.net`), operated by 12 organizations, each anycast across many sites worldwide (well over a thousand instances in total) |
| **TLD** | `.com`, `.org` (generic), `.in`, `.uk` (country code), `.dev`, `.app` (new gTLDs, HSTS-preloaded) |
| **Zone** | A portion of the namespace managed as one unit by one set of authoritative servers |
| **Delegation** | Parent zone points to the child's name servers via **NS records** (+ glue A/AAAA records if needed) |
| **Registry** | Operates a TLD (e.g., Verisign for `.com`, NIXI for `.in`) |
| **Registrar** | Where you buy a domain (GoDaddy, Namecheap, Cloudflare, Route 53); updates the registry |
| **Authoritative DNS provider** | Hosts your zone (Route 53, Azure DNS, Cloudflare, NS1, Akamai, Google Cloud DNS) — can differ from the registrar |

### Zone vs domain
`example.com` (domain) can delegate `eu.example.com` to a different zone run by a different team/provider — useful for giving teams or regions DNS autonomy.

---

## 3. Record Types

| Type | Purpose | Example |
|---|---|---|
| **A** | Name → IPv4 | `api.example.com. 300 IN A 203.0.113.10` |
| **AAAA** | Name → IPv6 | `api.example.com. 300 IN AAAA 2001:db8::10` |
| **CNAME** | Alias to another name | `www.example.com. CNAME example.cdn.net.` |
| **NS** | Delegates a zone to name servers | `example.com. NS ns1.provider.net.` |
| **SOA** | Start of Authority: primary NS, admin, serial, refresh/retry/expire, **negative-cache TTL** | One per zone |
| **MX** | Mail servers with priority | `example.com. MX 10 mx1.example.com.` |
| **TXT** | Arbitrary text: SPF, DKIM, DMARC, domain verification, ACME challenges | `"v=spf1 include:_spf.google.com ~all"` |
| **SRV** | Service location: priority, weight, port, target | `_sip._tcp.example.com. SRV 10 60 5060 sip1.example.com.` (used by Kubernetes, SIP, XMPP, LDAP, Kerberos) |
| **PTR** | Reverse DNS: IP → name (`10.113.0.203.in-addr.arpa.`) | Mail server reputation, logging |
| **CAA** | Which CAs may issue certificates | `example.com. CAA 0 issue "letsencrypt.org"` |
| **HTTPS / SVCB** (RFC 9460) | Service binding: ALPN (`h3,h2`), ports, IP hints, **ECH config** | `example.com. HTTPS 1 . alpn="h3,h2"` |
| **DS, DNSKEY, RRSIG, NSEC/NSEC3** | DNSSEC (see §12) | |
| **ALIAS / ANAME / Route 53 Alias** | Provider-specific "CNAME at the apex" — resolved server-side into A/AAAA | `example.com → my-alb-123.elb.amazonaws.com` |

### CNAME rules & gotchas
- A name with a CNAME **cannot have any other records** (no MX/TXT alongside).
- **No CNAME at the zone apex** (`example.com`), because the apex must have SOA and NS → use provider **ALIAS/ANAME/flattening** or an HTTPS record.
- CNAME chains add lookups (each hop may need resolution) → keep chains short.
- CDNs and cloud LBs give you **hostnames, not stable IPs** (`d123.cloudfront.net`, `*.elb.amazonaws.com`) — always CNAME/alias to them; never hardcode their IPs.

### Email security records (often asked in enterprise contexts)
| Record | Role |
|---|---|
| SPF (TXT) | Which servers may send mail for the domain |
| DKIM (TXT at `selector._domainkey`) | Public key to verify message signatures |
| DMARC (TXT at `_dmarc`) | Policy when SPF/DKIM fail (`p=none/quarantine/reject`) + reporting |

---

## 4. Resolution: Step by Step

### Actors
| Actor | Role |
|---|---|
| **Stub resolver** | OS library in the client (`getaddrinfo`); sends recursive queries to a configured resolver; usually minimal caching (OS cache like systemd-resolved, Windows DNS Client) |
| **Recursive resolver** | Does the work of walking the hierarchy and caching: ISP resolver, corporate resolver, **public resolvers** (Google 8.8.8.8, Cloudflare 1.1.1.1, Quad9 9.9.9.9), cloud VPC resolver (AWS Route 53 Resolver at VPC+2 / 169.254.169.253, Azure 168.63.129.16) |
| **Root servers** | Know where each TLD's name servers are |
| **TLD servers** | Know which name servers are authoritative for each domain |
| **Authoritative servers** | Hold the actual records for the zone |

### Full resolution (cold cache)
```
Browser ──► OS stub resolver ──(recursive query, RD=1)──► Recursive resolver
                                                              │
   1. "Where is .com?"           ──iterative──► Root server   │
      ◄── referral: NS a.gtld-servers.net (+ glue)            │
   2. "Where is example.com?"    ──iterative──► .com TLD server
      ◄── referral: NS ns1.dnsprovider.net (+ glue)           │
   3. "What is api.example.com?" ──iterative──► Authoritative (ns1.dnsprovider.net)
      ◄── answer: A 203.0.113.10, TTL 300 (AA flag set)       │
                                                              │
Recursive resolver caches each step ──answer──► stub ──► browser connects
```

- **Recursive query** (stub → resolver): "give me the final answer".
- **Iterative queries** (resolver → servers): "tell me the answer or who to ask next" (**referrals**).
- **Glue records**: if `example.com`'s NS is `ns1.example.com` (inside the zone it serves), the parent provides its IP to avoid a chicken-and-egg loop.
- With warm caches, the resolver usually knows `.com` and often `example.com`'s NS already → only one query (or none).

### Latency
| Scenario | Typical cost |
|---|---|
| Answer in OS/browser cache | ~0 ms |
| Answer in recursive resolver cache | 1 RTT to resolver (few ms to ~30 ms) |
| Cold resolution | Several RTTs (root/TLD usually cached → mostly authoritative RTT); 50–300+ ms |
| CNAME chain to a CDN | Extra lookups per hop |

**Design implications:** DNS is on the critical path of the **first** connection. Use `dns-prefetch`/`preconnect` hints, keep TTLs reasonable, avoid long CNAME chains, use fast anycast authoritative providers.

### Happy Eyeballs
Clients query **A and AAAA** in parallel and race IPv6/IPv4 connections (RFC 8305), preferring IPv6 if it succeeds quickly.

### Reverse lookup
`PTR` records in `in-addr.arpa` (IPv4) / `ip6.arpa` (IPv6), controlled by whoever owns the IP block (your cloud provider/ISP). Important for **mail server reputation**.

---

## 5. Caching & TTLs

### Cache layers
```
App runtime cache (JVM, Node, custom) → Browser cache → OS cache → Home router →
Recursive resolver (ISP/public/corporate) → (authoritative)
```
Every layer may cache. **You control only the TTL you publish — not how each layer honors it.**

### TTL (Time To Live)
- Set per record (seconds). Tells caches how long the answer may be reused.
- Each cache **counts down** the TTL; downstream caches get the remaining time.

### TTL trade-offs
| Low TTL (30–60 s) | High TTL (hours–days) |
|---|---|
| ✅ Fast failover / migrations / traffic shifting | ✅ Fewer queries → lower cost (providers bill per query) |
| ✅ Agile GeoDNS / weighted changes | ✅ Lower latency (more cache hits) |
| ❌ More queries, higher cost, more latency on misses | ✅ Resilience: cached answers survive authoritative outages |
| ❌ More dependent on authoritative availability | ❌ Slow to change; mistakes linger |

### Typical TTL choices
| Record | TTL |
|---|---|
| NS / delegation at parent (TLD) | Often 1–2 days (set by the registry) — **NS changes are slow** |
| Stable infrastructure (MX, apex records that rarely change) | 1 h – 1 day |
| Endpoints behind health-checked failover / GeoDNS | **30–60 s** |
| CDN / cloud LB aliases | Provider-managed (Route 53 alias uses target's TTL, typically 60 s) |
| Before a planned migration | **Lower TTL days in advance** (at least one old-TTL period before the change), migrate, then raise again |

### Migration playbook (classic interview question)
1. Lower TTL (e.g., 86400 → 60) **at least one old TTL period** before the cutover.
2. Run old and new endpoints in parallel.
3. Change the record.
4. Monitor traffic on both; keep old endpoint alive until traffic drains (some clients ignore TTLs).
5. Raise TTL again.

### Negative caching (RFC 2308)
- `NXDOMAIN` (name doesn't exist) and `NODATA` (name exists, no record of that type) answers are also cached.
- Duration = min(SOA record TTL, SOA "minimum" field).
- **Gotcha:** querying a name *before* creating it (e.g., automation polls `new-service.example.com` before the record exists) caches NXDOMAIN → the name appears "missing" for minutes after creation.

### Clients that ignore TTLs
| Client | Behavior |
|---|---|
| **Java (JVM)** | `networkaddress.cache.ttl` — historically **cached forever with a SecurityManager**; default 30 s otherwise. Set explicitly (e.g., 30–60 s) for cloud apps behind changing IPs (ELBs) |
| **.NET** | No built-in DNS cache beyond the OS, but **`HttpClient` keeps pooled connections open** → it never re-resolves while connections live. Set `SocketsHttpHandler.PooledConnectionLifetime` (e.g., 2–5 min) or use `IHttpClientFactory` |
| Go | Re-resolves per new connection; long-lived pooled connections have the same issue |
| Browsers | Own caches (Chrome ~1 min), may use DoH |
| Long-lived connections (gRPC, DB pools, WebSockets) | DNS change only takes effect on reconnect → set max connection age |
| Some ISP resolvers | Enforce minimum TTLs or serve stale |

> **Key insight:** "DNS failover takes TTL seconds" is optimistic. Real-world tail can be minutes to hours because of connection reuse and misbehaving caches. For fast failover, combine DNS with **anycast** or **load balancer–level** failover.

### Serve-stale (RFC 8767)
Resolvers may serve **expired** answers when authoritative servers are unreachable → improves resilience during authoritative outages (Cloudflare, Google and Unbound support it).

---

## 6. DNS Transport

| Aspect | Detail |
|---|---|
| Default | **UDP 53** — one request datagram, one response |
| Classic size limit | 512 bytes UDP payload |
| **EDNS(0)** (RFC 6891) | Extension advertising larger UDP buffer sizes, flags (DO bit for DNSSEC), options (ECS, cookies). DNS Flag Day 2020 recommended **1232 bytes** to avoid IP fragmentation |
| Truncation (TC bit) | If the response is too big, server sets TC → client retries over **TCP 53** |
| TCP 53 | Large responses (DNSSEC, many records), **zone transfers** (AXFR full, IXFR incremental) between primary and secondary servers. **Firewalls must allow TCP 53** |
| Encrypted | DoT (TCP 853), DoH (HTTPS 443), DoQ (QUIC 853) — see §13 |

### Message structure (brief)
Header (ID, flags: QR, AA authoritative answer, TC, RD recursion desired, RA recursion available, RCODE) → Question → Answer → Authority → Additional sections.

### Response codes
| RCODE | Meaning |
|---|---|
| NOERROR | Success (may have empty answer = NODATA) |
| **NXDOMAIN** | Name does not exist |
| **SERVFAIL** | Resolver couldn't get an answer (authoritative down, **DNSSEC validation failure**, lame delegation) |
| REFUSED | Server refuses (e.g., not authoritative, recursion not allowed) |

---

## 7. Authoritative DNS Infrastructure

### Making authoritative DNS highly available
| Technique | Detail |
|---|---|
| **Multiple NS records** | Resolvers try others if one fails; spread across networks |
| **Anycast** | Each NS IP announced from many PoPs → low latency + DDoS absorption (all major providers) |
| **Primary/secondary** | Zone transfers (AXFR/IXFR, NOTIFY) to secondaries, possibly another provider |
| **Multi-provider DNS** | NS records from two providers (e.g., Route 53 + Cloudflare/NS1). Survives a provider outage (the Dyn 2016 lesson). Requires keeping zones in sync (OctoDNS, DNSControl, Terraform) — harder with provider-specific features (GeoDNS, alias records, DNSSEC signing) |
| Long TTLs on NS/glue | Resolvers keep knowing where to go during disruptions |

### Managed providers & SLAs
- **AWS Route 53** advertises a **100% availability SLA** for the DNS data plane — one of the few 100% SLAs in AWS. Control-plane (record changes) is a separate, less available dependency → **don't make failover depend on control-plane API calls; use health checks (data plane)**.
- Azure DNS, Google Cloud DNS, Cloudflare, NS1, Akamai Edge DNS offer similar anycast networks.

### DNS as code
Manage zones with **Terraform, OctoDNS, DNSControl** → reviewable changes, multi-provider sync, rollbacks. Many outages come from manual DNS edits.

---

## 8. DNS-Based Traffic Management

DNS can return **different answers to different clients** — the basis of global traffic management.

| Policy | How it decides | Use case |
|---|---|---|
| **Simple** | Same answer for everyone (possibly multiple IPs) | Basic |
| **Round robin / multivalue** | Return several IPs, rotate order | Crude load spreading (no health awareness unless provider checks) |
| **Weighted** | % of responses per endpoint | **Canary releases, blue/green, gradual migrations** (e.g., 95/5) |
| **Failover (active-passive)** | Primary unless its health check fails | DR region |
| **GeoDNS / geolocation** | Client location (country/continent/state) | Data residency (EU users → EU region), localized content, compliance |
| **Geoproximity** | Distance + bias | Shift load between nearby regions |
| **Latency-based** | Region with lowest measured latency from client's network | Multi-region active-active |
| **IP-based / CIDR routing** | Client's IP prefix | ISP-specific routing, enterprise networks |

### How the authoritative server "knows" the client's location
- It **only sees the recursive resolver's IP**, not the user's.
- Works well when the resolver is near the user (ISP resolvers).
- Breaks with **public resolvers** (8.8.8.8 user in Mumbai might be served via a resolver site elsewhere) or corporate VPN resolvers (all users appear at HQ).
- **EDNS Client Subnet (ECS, RFC 7871):** resolver forwards a truncated client subnet (e.g., /24) to the authoritative server → better geo decisions. Trade-offs: **privacy** leak and **lower cache efficiency** (cache per subnet). Google Public DNS sends ECS to authoritative servers that support it; **Cloudflare 1.1.1.1 does not send ECS** (privacy).

### Health checks
- Provider probes endpoints (HTTP/HTTPS/TCP) from multiple locations; unhealthy endpoints are removed from answers.
- Combine with low TTL (30–60 s).
- Use **calculated/composite health checks** (e.g., region healthy only if LB + DB health endpoints pass).
- Beware "fail open": if all endpoints are unhealthy, most providers return all of them rather than nothing.

### DNS vs anycast vs global load balancers
| Approach | Failover speed | Granularity | Notes |
|---|---|---|---|
| **DNS-based (GeoDNS, latency, failover)** | TTL + client caching (tens of seconds to minutes; long tail) | Per resolver (or subnet with ECS) | Simple, cheap, works with any backend |
| **Anycast (one IP, BGP)** | Seconds (BGP reconvergence) | Network topology | Great for DDoS and stateless/short traffic; harder to steer precisely |
| **Global L7 LB / edge proxy** (Cloudflare LB, Azure Front Door, AWS Global Accelerator, GCP global LB) | Near-instant (proxy decides per request/connection) | Per request | Usually anycast front + health-aware routing behind; costs more |

**Common production pattern:** DNS (CNAME) → anycast edge (CDN/Front Door/Global Accelerator) → regional LBs. DNS points to the edge, and the edge does fast failover.

---

## 9. DNS in Cloud and Hybrid Networks

### Public vs private zones
| Zone type | Visible to | Use |
|---|---|---|
| Public hosted zone | Internet | Customer-facing names |
| **Private hosted zone / Private DNS zone** (Route 53 private zones, Azure Private DNS) | Only associated VPCs/VNets | Internal services, DB endpoints |

### Split-horizon DNS
Same name, **different answers** inside vs outside:
- `api.example.com` → public LB IP externally, private IP internally.
- Common with **Private Link / Private Endpoints**: `mystorage.blob.core.windows.net` resolves to a private IP inside the VNet via a `privatelink.*` private zone. Misconfigured private DNS is the #1 cause of "private endpoint doesn't work" issues.

### Hybrid DNS (on-prem ↔ cloud)
```
On-prem DNS ──conditional forwarder (aws.internal)──► Route 53 Resolver inbound endpoint
Route 53 Resolver outbound endpoint ──forwarding rule (corp.local)──► On-prem DNS
```
- Azure equivalent: **Azure DNS Private Resolver** (inbound/outbound endpoints).
- Needed for hybrid healthcare setups (hospital on-prem AD/DNS + cloud workloads).

### Cloud gotchas
- AWS VPC resolver has a **per-ENI query rate limit (~1024 packets/s)** → high-QPS services need local caching (NodeLocal DNSCache, dnsmasq, systemd-resolved).
- Cloud LB IPs change → always use alias/CNAME, never cache IPs long-term.
- DNS firewall (Route 53 Resolver DNS Firewall, Azure DNS security policy) to block exfiltration domains.

---

## 10. DNS in Kubernetes

### CoreDNS service discovery
| Name | Resolves to |
|---|---|
| `my-svc.my-ns.svc.cluster.local` | Service ClusterIP |
| Headless service (`clusterIP: None`) | **All pod IPs** (A records) — used for client-side load balancing (gRPC), StatefulSets |
| `pod-0.my-svc.my-ns.svc.cluster.local` | Stable per-pod name (StatefulSet) |
| `_grpc._tcp.my-svc.my-ns.svc.cluster.local` | SRV records for named ports |

### The `ndots:5` problem (very common performance issue)
Pod `/etc/resolv.conf`:
```
search my-ns.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```
- Any name with **fewer than 5 dots** is first tried with each search suffix.
- `api.stripe.com` (2 dots) → queries `api.stripe.com.my-ns.svc.cluster.local`, `...svc.cluster.local`, `...cluster.local` (all NXDOMAIN), then the real name — **×2 for A and AAAA = up to 8 queries per lookup**.
- Effects: extra latency, CoreDNS overload, conntrack races (UDP drops → 5 s timeouts).

**Fixes:**
- Use FQDNs with a trailing dot for external names (`api.stripe.com.`).
- Lower `ndots` via `dnsConfig` (e.g., `ndots: 2`).
- **NodeLocal DNSCache** (per-node caching agent) to cut latency and avoid conntrack issues.
- Scale CoreDNS (autoscaler), tune its cache plugin.

---

## 11. Client-Side DNS Behavior & Resilience Patterns

| Pattern | Why |
|---|---|
| **Cache DNS in the app with bounded TTL** | Avoid per-request lookups; respect changes |
| **Bound connection lifetime** | Pick up DNS changes on long-lived pools (`PooledConnectionLifetime`, gRPC max connection age) |
| **Retry with other returned IPs** | Many clients try only the first IP; good clients iterate all A/AAAA records |
| **Timeouts on resolution** | Default resolver timeouts (5 s × retries) can stall requests |
| **Don't put DNS lookups on hot paths** | Pre-resolve, use connection pools |
| **Stale-on-error** | Keep using last known good answer if resolution fails (app-level serve-stale) |
| **Monitor DNS** | Synthetic checks of resolution from multiple regions, SERVFAIL/NXDOMAIN rates, CoreDNS latency |
| **Avoid circular dependencies** | Don't host your DNS (or tools needed to fix DNS) on infrastructure that depends on that DNS |

### Browser hints
```html
<link rel="dns-prefetch" href="//cdn.example.com">
<link rel="preconnect" href="https://api.example.com">
```

---

## 12. DNSSEC (DNS Security Extensions)

### Problem it solves
Classic DNS has **no authentication** — a resolver can be tricked into caching forged answers (cache poisoning, e.g., the 2008 **Kaminsky attack**). DNSSEC lets resolvers **verify answers are authentic and unmodified** using digital signatures.

### What DNSSEC provides / doesn't
| Provides | Does NOT provide |
|---|---|
| Data origin authentication | **Confidentiality** (answers still plaintext → that's DoT/DoH) |
| Data integrity | Protection between stub and resolver (unless stub validates) |
| Authenticated denial of existence (NSEC/NSEC3) | Protection if the authoritative zone itself is compromised |

### Record types
| Record | Purpose |
|---|---|
| **DNSKEY** | Zone's public keys |
| **RRSIG** | Signature over a set of records (RRset) |
| **DS** (Delegation Signer) | Hash of the child zone's key, published in the **parent** zone → links the chain |
| **NSEC / NSEC3** | Signed proof that a name doesn't exist (NSEC3 hashes names to limit **zone walking**) |

### Keys
| Key | Role |
|---|---|
| **KSK** (Key Signing Key) | Signs the DNSKEY set; its hash is the DS record in the parent; rotated rarely |
| **ZSK** (Zone Signing Key) | Signs the zone's records; rotated more often |
(Many modern setups use a single **CSK** — combined key.) Algorithms: ECDSA P-256 (algorithm 13) is the common modern choice — smaller signatures than RSA → smaller responses.

### Chain of trust
```
Root zone (trust anchor: root KSK, built into validating resolvers)
   │ DS for .com (signed by root)
.com zone (DNSKEY) 
   │ DS for example.com (signed by .com)
example.com zone (DNSKEY)
   │ RRSIG over A record
api.example.com A 203.0.113.10  ✔ validated
```
Resolver validates each link from the root down. Valid → sets **AD (Authenticated Data)** flag. Invalid → **SERVFAIL** (the user sees "site down").

### Operational risks (why many sites don't deploy DNSSEC)
| Risk | Detail |
|---|---|
| **Validation failures = total outage** | Expired RRSIGs, key rollover mistakes, DS mismatch after changing providers → all validating resolvers return SERVFAIL |
| Key rollovers | Must follow timing rules (pre-publish / double-signature); mistakes break the domain |
| Provider migration | Must coordinate DS records with the registrar; multi-provider DNSSEC is complex (multi-signer model) |
| Larger responses | Signatures increase size → more TCP fallback, amplification potential |
| Interaction with GeoDNS/dynamic answers | Requires online signing (most managed providers support it) |
| Low end-to-end benefit for HTTPS | TLS already authenticates the server, so DNS spoofing usually leads to a cert error rather than silent compromise |

### When to use it
- Recommended/required for government (.gov), banking, some regulated sectors, email security (**DANE** for SMTP uses TLSA records and requires DNSSEC).
- With managed providers (Route 53, Cloudflare, Azure DNS) signing is largely automated — the main risk becomes **DS record management at the registrar** during migrations.
- Always **monitor** signature validity and DS consistency (DNSViz, Verisign DNSSEC Debugger).

---

## 13. Encrypted DNS: DoT, DoH, DoQ

### Problem
Classic DNS queries (stub → resolver) are **plaintext UDP**: anyone on the path (Wi-Fi operator, ISP) can **see** which sites you visit and **tamper** with answers. DNSSEC protects integrity of data, not privacy of the query.

| Protocol | RFC | Transport / Port | Notes |
|---|---|---|---|
| **DoT** (DNS over TLS) | RFC 7858 | TLS over TCP **853** | Dedicated port → easy for networks to identify and **block or allow**; Android "Private DNS" uses DoT |
| **DoH** (DNS over HTTPS) | RFC 8484 | HTTPS **443** (HTTP/2 or HTTP/3) | Looks like normal web traffic → hard to block; built into browsers (Firefox, Chrome, Edge), Windows 11, iOS/macOS |
| **DoQ** (DNS over QUIC) | RFC 9250 | QUIC **853** | Lower latency, no HOL blocking, 0-RTT |
| ODoH (Oblivious DoH) | RFC 9230 (experimental) | Via a proxy | Proxy sees client IP but not query; resolver sees query but not client IP |
| DNSCrypt | Not IETF | Custom | Older alternative |

### What encrypted DNS protects
- Stub ↔ recursive resolver hop only (privacy + integrity).
- Resolver ↔ authoritative is still mostly plaintext (some work on encrypted recursive-to-authoritative exists).
- The **resolver operator** still sees all your queries → choosing a trusted resolver matters.
- SNI in TLS still leaks the hostname unless **ECH** is used (ECH keys come from DNS HTTPS records — and should be fetched over encrypted DNS).

### Enterprise impact (important trade-off)
| Concern | Detail |
|---|---|
| **Bypassing corporate DNS controls** | Browser DoH to a public resolver bypasses security filtering, split-horizon names (internal hosts fail to resolve), logging and DLP |
| Mitigations | Enterprise policies to disable or point DoH at the corporate resolver; **canary domain** `use-application-dns.net` (Firefox disables default DoH if it returns NXDOMAIN); block known public DoH endpoints; run an internal DoH/DoT resolver; **DDR** (Discovery of Designated Resolvers, RFC 9462) lets clients upgrade to the network's own encrypted resolver |
| Compliance | Healthcare/finance networks need DNS logs for security monitoring → standardize on approved encrypted resolvers |

### Comparison
| | Plain DNS | DNSSEC | DoT/DoH/DoQ |
|---|---|---|---|
| Integrity of answer | ❌ | ✅ (end-to-end from zone) | ✅ (only stub ↔ resolver hop) |
| Privacy of query | ❌ | ❌ | ✅ (from network observers) |
| Authenticates the zone data | ❌ | ✅ | ❌ (trusts the resolver) |
They're **complementary**: DNSSEC protects data authenticity; encrypted transports protect privacy on the last hop.

---

## 14. Attacks & Notable Outages

### Attacks
| Attack | Description | Defense |
|---|---|---|
| **Cache poisoning** | Forged responses inserted into resolver cache (Kaminsky 2008: guess 16-bit transaction ID) | Source port + ID randomization, 0x20 case randomization, DNSSEC, DNS cookies |
| **DDoS on authoritative DNS** | Overwhelm name servers → domain unreachable | Anycast providers, multi-provider DNS, longer TTLs, serve-stale |
| **DNS amplification/reflection** | Spoofed queries to open resolvers → large responses to victim | Disable open resolvers, Response Rate Limiting (RRL), BCP 38 |
| **Random subdomain (water torture)** | Queries for random non-existent names bypass caches and hammer authoritative servers | Rate limiting, NSEC aggressive caching (RFC 8198), provider protection |
| **DNS hijacking** | Registrar account takeover or NS change redirects the domain | **Registrar lock / registry lock**, MFA on registrar accounts, CAA, monitoring NS/DS changes |
| **Subdomain takeover** | Dangling CNAME to a deleted cloud resource (S3 bucket, Azure app, Heroku) → attacker claims it | Remove DNS records when deprovisioning; scan for dangling records; Azure/AWS domain verification features |
| **DNS tunneling / exfiltration** | Data encoded in queries (`base64data.attacker.com`) bypasses firewalls | DNS firewalls, anomaly detection on query length/entropy/volume |
| **DNS rebinding** | Domain alternates public/private IPs to attack internal services via the browser | Validate `Host` headers, block private IPs in public answers on resolvers, auth on internal services |
| Typosquatting / homograph | Lookalike domains for phishing | Register variants, monitoring |

### Outages worth knowing (great for interviews)
| Incident | What happened | Lesson |
|---|---|---|
| **Dyn DDoS (Oct 2016)** | Mirai IoT botnet DDoSed Dyn's managed DNS → Twitter, GitHub, Netflix, Reddit etc. unreachable in parts of the US/EU | **Multi-provider authoritative DNS**; longer TTLs help during outages |
| **Facebook (Oct 2021)** | Backbone config change → DNS servers withdrew their own BGP routes (they did that when they lost backbone connectivity) → facebook.com, Instagram, WhatsApp unresolvable for ~6 hours; internal tools also depended on it | Avoid circular dependencies; out-of-band access; careful health-based route withdrawal |
| **Akamai Edge DNS (Jul 2021)** | Software config bug → widespread outage of major sites | Multi-provider DNS for critical domains |
| **AWS us-east-1 (Oct 2025)** | A race condition in DNS automation left the DynamoDB regional endpoint with an **empty DNS record** → cascading failures across many AWS services and customers | DNS automation needs safeguards and validation; regional dependency awareness; client-side stale-on-error helps |
| Various certificate & DNSSEC incidents | Expired signatures / DS mismatches → SERVFAIL for entire TLDs or domains | Monitoring, automated signing, careful rollovers |

> "It's always DNS" is a running joke among SREs because DNS is a hidden dependency of almost everything.

---

## 15. DNS in System Design Interviews: Where It Shows Up

1. **Global, multi-region architecture** → "Route 53 / Azure Traffic Manager latency-based or geolocation routing with health checks and 60 s TTLs, pointing to regional LBs; or DNS to an anycast global LB (Front Door / Global Accelerator) for faster failover."
2. **Disaster recovery** → failover routing (active-passive), health checks on composite signals, pre-lowered TTLs, plus client connection lifetime limits; acknowledge DNS failover isn't instant.
3. **Data residency (healthcare/GDPR)** → GeoDNS routes EU users to the EU region, but **don't rely on DNS alone for compliance** — enforce residency at the application/data layer too (GeoDNS can be wrong with VPNs/public resolvers).
4. **Canary / blue-green** → weighted records (e.g., 95/5), but note caching makes the split approximate; L7 weighted routing is more precise.
5. **URL shortener / any web service** → DNS → CDN → LB → services; mention TTLs and DNS as the first hop.
6. **Designing a DNS service itself** (rare but possible) → anycast PoPs, in-memory zone data, global control plane pushing changes, health checking, DDoS protection, per-query billing, eventual consistency.
7. **Kubernetes microservices** → CoreDNS service discovery, headless services for gRPC client-side LB, ndots tuning, NodeLocal DNSCache.
8. **Security** → DNSSEC, CAA, registrar lock, subdomain takeover prevention, DNS firewall, encrypted DNS policy.

### Phrases to have ready
- "DNS is an eventually consistent, heavily cached system, so changes take at least the TTL to propagate, and some clients take longer."
- "I'd keep TTLs around 60 seconds on records used for failover and lower TTLs ahead of planned migrations."
- "GeoDNS sees the resolver's location, not the user's, unless the resolver sends EDNS Client Subnet."
- "For fast regional failover I'd put an anycast global load balancer behind DNS rather than rely on DNS alone."
- "DNSSEC gives integrity and authenticity of DNS data; DoH and DoT give privacy on the client-to-resolver hop. They solve different problems."
- "To survive a DNS provider outage, I'd use two authoritative providers managed as code."

---

## 16. Debugging Toolkit

| Command | Use |
|---|---|
| `dig api.example.com` | Query via the default resolver (shows TTL, flags, server) |
| `dig api.example.com +trace` | Walk the delegation from the root yourself |
| `dig @8.8.8.8 api.example.com A` | Query a specific resolver |
| `dig @ns1.provider.net api.example.com +norecurse` | Ask the authoritative server directly (bypass caches) |
| `dig example.com NS` / `SOA` / `CAA` / `TXT` / `HTTPS` | Specific record types |
| `dig +dnssec example.com` / `delv example.com` | DNSSEC records and validation |
| `dig +short -x 203.0.113.10` | Reverse lookup |
| `dig api.example.com +subnet=203.0.113.0/24 @8.8.8.8` | Test ECS / GeoDNS answers |
| `nslookup`, `Resolve-DnsName` (PowerShell) | Windows equivalents |
| `kdig +tls` / `kdig +https` (Knot) | Test DoT / DoH |
| `resolvectl status`, `/etc/resolv.conf` | Which resolver the host uses (Linux) |
| `ipconfig /displaydns`, `ipconfig /flushdns` | Windows cache |
| `kubectl exec ... -- nslookup my-svc` | In-cluster resolution |
| Web tools | DNSViz (DNSSEC), whatsmydns.net (global propagation), crt.sh (certs), Google Admin Toolbox Dig |

### Common symptoms
| Symptom | Likely cause |
|---|---|
| Works on some networks, not others | Caching (old TTL), split-horizon, ISP resolver issues, GeoDNS |
| SERVFAIL everywhere | DNSSEC failure (expired signature, DS mismatch), authoritative servers down, lame delegation |
| NXDOMAIN right after creating a record | Negative caching from an earlier lookup |
| Private endpoint resolves to public IP | Missing private DNS zone link / conditional forwarder |
| Random 5 s delays in Kubernetes | UDP conntrack race / CoreDNS overload / ndots amplification |
| Old IP still used long after change | App caching (JVM), pooled long-lived connections |
| Email rejected as spam | Missing/incorrect SPF, DKIM, DMARC, or PTR |

---

## 17. Practice Questions (with short answers)

**Q1. Walk through what happens when you type `api.example.com` in a browser.**
Browser cache → OS stub resolver → recursive resolver (cache) → if cold: root (referral to .com) → .com TLD (referral to example.com's NS) → authoritative server returns the A/AAAA record with a TTL → resolver caches and returns it → browser connects (Happy Eyeballs for IPv4/IPv6).

**Q2. You need to migrate a service to a new IP with minimal disruption. What do you do with DNS?**
Lower the TTL at least one old-TTL period in advance, run both endpoints, switch the record, monitor and keep the old endpoint until traffic drains (clients ignore TTLs), then restore a higher TTL.

**Q3. Why can't you put a CNAME at the zone apex, and how do you point `example.com` to a load balancer?**
The apex must hold SOA and NS records, and a CNAME can't coexist with other records. Use provider alias/ANAME/CNAME flattening (Route 53 Alias, Cloudflare flattening, Azure alias records) or an HTTPS record.

**Q4. Why might GeoDNS route an Indian user to the US region?**
The authoritative server sees the recursive resolver's IP, which may be in another country (public resolver PoP, corporate VPN). ECS helps if the resolver supports it; otherwise use anycast/global LB routing.

**Q5. DNS failover TTL is 60 s, yet some users still hit the failed region 15 minutes later. Why?**
Clients and runtimes caching beyond TTL (JVM), long-lived pooled connections that never re-resolve (HttpClient, gRPC), resolvers enforcing minimum TTLs. Fix with connection lifetime limits, client retries across endpoints, and LB/anycast-level failover.

**Q6. What is the difference between DNSSEC and DoH?**
DNSSEC signs DNS data so resolvers can verify authenticity and integrity end to end from the zone owner. DoH encrypts the client-to-resolver connection for privacy and in-transit integrity. Neither replaces the other.

**Q7. What happens if DNSSEC signatures expire?**
Validating resolvers return SERVFAIL — the domain becomes unreachable for most users. Requires automated signing and monitoring.

**Q8. How do you protect your company from a DNS provider outage like Dyn 2016?**
Use two authoritative providers (NS records from both), keep zones in sync with DNS-as-code, use reasonable TTLs, avoid provider-only features that can't be replicated, and monitor resolution externally.

**Q9. Your Kubernetes services make slow external API calls and CoreDNS CPU is high. Why?**
`ndots:5` search-path expansion multiplies each external lookup into several NXDOMAIN queries (×2 for A/AAAA). Use FQDNs with a trailing dot, lower ndots, add NodeLocal DNSCache, scale CoreDNS.

**Q10. What is a subdomain takeover and how do you prevent it?**
A DNS record (often CNAME) points to a deleted cloud resource that an attacker can recreate and control, serving content on your domain. Remove records when deprovisioning resources and continuously scan for dangling records.

**Q11. Why does a private endpoint (Azure Private Link / AWS PrivateLink) resolve to a public IP?**
The VNet/VPC isn't linked to the private DNS zone (`privatelink.*`), or on-prem/custom DNS isn't forwarding to the cloud resolver. Fix the zone link or conditional forwarding.

**Q12. Why do DNS providers bill per query, and how does TTL affect cost?**
Each resolver cache miss hits the authoritative servers. Lower TTL → more cache misses → more queries → higher cost and more load.

**Q13. How would you implement a canary release using DNS, and what's the limitation?**
Weighted records (e.g., 95% old, 5% new). Limitation: weights apply per resolver response, and caching makes the split coarse and sticky; L7 weighted routing gives more precise control.

**Q14. How does DNS relate to TLS certificate issuance?**
ACME DNS-01 challenges prove domain control via TXT records (required for wildcards); CAA records restrict which CAs can issue for the domain.

---

## 18. One-Page Cheat Sheet

```
DNS = hierarchical, distributed, cached, eventually consistent name → data DB
Root (13 identities, anycast) → TLD → authoritative; delegation via NS (+ glue)
Stub → recursive resolver (recursive query) → root/TLD/authoritative (iterative, referrals)
Records: A, AAAA, CNAME (not at apex; alone), NS, SOA, MX, TXT (SPF/DKIM/DMARC/verification),
         SRV, PTR, CAA, HTTPS/SVCB (ALPN h3, ECH), DS/DNSKEY/RRSIG/NSEC (DNSSEC), ALIAS (provider)
TTL: low (30–60 s) = agility + cost; high = caching + resilience; lower before migrations
Negative caching (NXDOMAIN) uses SOA minimum; serve-stale helps during outages
Clients ignore TTLs: JVM cache, long-lived pools (.NET PooledConnectionLifetime, gRPC max age)
UDP 53, TCP 53 for big answers (TC bit) + AXFR/IXFR; EDNS0, 1232-byte buffer
HA: anycast providers, multiple NS, multi-provider DNS (Dyn 2016), DNS as code
Route 53 data plane 100% SLA; don't depend on control plane for failover
Traffic mgmt: weighted (canary), failover, geolocation (residency), latency, geoproximity
GeoDNS sees resolver IP; ECS shares client subnet (privacy/cache trade-off)
Fast failover: DNS → anycast global LB (Front Door / Global Accelerator) → regions
Cloud: private zones, split horizon, Private Link DNS, resolver endpoints for hybrid
K8s: CoreDNS, headless services, ndots:5 amplification → FQDN dot, NodeLocal DNSCache
DNSSEC: signs data (KSK/ZSK, DS chain to root), AD flag; failures = SERVFAIL outage
DoT 853 / DoH 443 / DoQ 853: encrypt stub↔resolver; enterprises must manage DoH bypass
Attacks: poisoning, DDoS, amplification, hijack (registrar lock+MFA), subdomain takeover,
         tunneling, rebinding
Outages: Dyn 2016, Facebook 2021, Akamai 2021, AWS us-east-1 DynamoDB DNS 2025
```

---

### Suggested next topics (in order)
1. CDNs and edge computing (builds on DNS + anycast)
2. Load balancers & proxies (L4 vs L7, Envoy, global load balancing)
3. WebSockets, SSE, WebTransport, long polling
4. API gateways, rate limiting and API design
5. Service discovery & service mesh
