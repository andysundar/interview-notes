# Multi-Region & Disaster Recovery Architecture — System Design Notes

> Goal: design systems that survive the loss of an instance, a zone, a region — or a whole provider service — with explicit RPO/RTO targets; choose between backup & restore, pilot light, warm standby and active-active; handle data replication, failover, failback and split-brain; and justify cost vs resilience in interviews.
>
> Progression: **Why Multi-Region → Failure Domains → Availability Math → RPO & RTO → Multi-AZ First → DR Strategies (backup/restore, pilot light, warm standby, active-active) → Routing Traffic Across Regions → Stateless vs Stateful Tiers → Data Replication Patterns → Consistency & Conflicts → Failover (detection, decision, execution, fencing) → Failback → Dependencies & Static Stability → Cells & Regional Isolation → Backups & Ransomware Resilience → Testing DR → Data Residency & Compliance → Cost → Cloud Building Blocks → Worked Example → Interview Q&A**
>
> Related notes: `database-scaling-system-design-notes.md` (replication, failover, multi-region DBs), `consistency-distributed-transactions-notes.md` (CAP/PACELC, consensus, CRDTs), `dns-system-design-notes.md` (DNS failover limits), `load-balancers-proxies-system-design-notes.md` (global load balancing), `resilience-patterns-system-design-notes.md` (cells, static stability), `deployment-release-engineering-notes.md` (wave deployments).

---

## 1. Why Multi-Region?

| Driver | Explanation |
|---|---|
| **Disaster recovery** | Survive a full region outage (natural disaster, power, network, major provider incident) |
| **Higher availability** | Exceed the availability of a single region (e.g., 99.99%+ targets) |
| **Latency** | Serve users from nearby regions (Mumbai users ↔ India region instead of US) |
| **Data residency / sovereignty** | Keep data in specific jurisdictions (EU GDPR, India DPDP, healthcare contracts) |
| **Scale** | Spread load beyond one region's capacity/quotas |
| Blast radius reduction | Bad deployments or noisy tenants affect one region only |

### Why NOT (or not yet)
| Cost | Detail |
|---|---|
| Money | Duplicate infrastructure, cross-region data transfer, more operations |
| **Complexity** | Data replication, consistency, failover orchestration, testing, debugging |
| Latency of consistency | Strong consistency across regions costs tens–hundreds of ms per write |
| Operational risk | More moving parts; failover mechanisms themselves fail if untested |

**Rule:** do **multi-AZ** well first. Go multi-region when business requirements (RTO/RPO, availability SLA, latency, residency) justify the cost and complexity.

---

## 2. Failure Domains

```
Process / container → Instance / VM / node → Rack → Availability Zone (AZ) → Region → Cloud provider / global service
                                              (data center(s) with independent        (multiple AZs,     (global control planes,
                                               power, cooling, networking)             tens–hundreds km)   DNS, IAM, CDN)
```

| Failure domain | Typical causes | Mitigation |
|---|---|---|
| Process / instance | Crashes, bad hardware, OOM, deploy bugs | Multiple instances, health checks, auto-healing |
| **Availability Zone** | Power/cooling failure, network partition, fire | **Multi-AZ deployments** (zone-redundant services) |
| **Region** | Large-scale outage of regional services, control plane failure, natural disaster, major network event | **Multi-region** architecture with DR strategy |
| Global/provider services | Global DNS, CDN/edge config, identity, global load balancers, bad global config push | Multi-provider for critical edges (DNS, CDN), static stability, avoid hard dependencies on global control planes |
| Software/config (correlated) | Bad deploy or config replicated everywhere, certificate expiry, leap-second-type bugs | **Staged rollouts across regions**, cells, kill switches — multi-region doesn't help if you push the same bug everywhere at once |
| Data corruption / deletion / ransomware | Bugs, operator error, attackers | **Point-in-time backups, immutable backups**, delayed replicas — replication faithfully copies corruption |

**Key insight:** replication protects against **infrastructure loss**, not against **bad data or bad changes**. You need both replicas *and* backups.

### Notable regional/global incidents (lessons)
| Incident | Lesson |
|---|---|
| AWS us-east-1 (Oct 2025) — DynamoDB endpoint DNS automation failure cascaded across many services | Regional dependencies are deep; static stability and multi-region critical paths |
| Azure Front Door (Oct 2025) — a configuration change caused broad global disruption (verify details) | Global edge/config planes are a shared failure domain; staged config rollout; fallback paths |
| CrowdStrike (July 2024) | Correlated failure across all regions via a single global update |
| OVHcloud Strasbourg fire (2021) | Physical data center loss; backups stored in the same site were lost too |
| Facebook (Oct 2021) | Global network/DNS change; recovery tooling depended on the failed system |

---

## 3. Availability Math

### Series (all must work)
```
A_total = A1 × A2 × … × An
Example: LB 99.99% × app 99.95% × DB 99.95% = 99.89%
```
Each additional hard dependency **reduces** availability.

### Parallel (any one suffices)
```
A_total = 1 − (1 − A1) × (1 − A2)
Two independent regions at 99.9% each: 1 − (0.001 × 0.001) = 99.9999% (theoretical)
```
Reality is lower because:
- Failures are **correlated** (same software, same config, same global dependencies).
- **Failover isn't instant or perfect** (detection time, DNS caching, warm-up, human decision time).
- The failover mechanism itself can fail.

### Downtime budgets
| Availability | Downtime per year | Per 30 days |
|---|---|---|
| 99.9% | ~8.8 hours | ~43 min |
| 99.95% | ~4.4 hours | ~22 min |
| 99.99% | ~53 min | ~4.3 min |
| 99.999% | ~5.3 min | ~26 s |
A single manual regional failover that takes 30 minutes consumes most of a 99.99% annual budget → high availability targets require **automated, practiced failover** or **active-active**.

---

## 4. RPO & RTO

| Term | Definition | Driven by |
|---|---|---|
| **RPO** (Recovery Point Objective) | Maximum acceptable **data loss**, measured in time ("we can lose at most 5 minutes of writes") | Replication mode, backup frequency |
| **RTO** (Recovery Time Objective) | Maximum acceptable **downtime** until service is restored | DR strategy, automation, standby capacity |
| RTA / RPA | Actual achieved values in tests | DR drills |
| MTD (Maximum Tolerable Downtime) | Business limit beyond which damage is unacceptable | Business impact analysis |

```
        Last good data           Disaster              Service restored
             │◄──── RPO (data lost) ────►│◄────── RTO (downtime) ──────►│
─────────────┴───────────────────────────┴──────────────────────────────┴──────► time
```

### Setting targets: business impact analysis (BIA)
- Classify systems by criticality (tier 0: core clinical systems/payments; tier 1: customer-facing; tier 2: internal tools; tier 3: analytics).
- For each: cost of downtime per hour, cost of data loss, regulatory obligations, dependencies.
- Assign RPO/RTO per tier — **not every system needs the same DR**.

| Tier | Example | RPO | RTO | Strategy |
|---|---|---|---|---|
| 0 | Clinical records, payments ledger, identity | ≈ 0 – seconds | Minutes | Active-active or hot standby with sync/near-sync replication |
| 1 | Patient portal, booking | ≤ 1–5 min | < 1 h | Warm standby |
| 2 | Internal admin tools, reporting | ≤ 1 h | Hours | Pilot light |
| 3 | Analytics, batch, dev environments | ≤ 24 h | Day(s) | Backup & restore |

---

## 5. Multi-AZ First

Most availability gains come from **zone redundancy** within a region at modest cost:
| Layer | Multi-AZ approach |
|---|---|
| Compute | Instances/pods spread across ≥ 3 AZs (topology spread constraints, zone-redundant node pools, ASG/VMSS across zones) |
| Load balancers | Zone-redundant LBs (ALB/NLB, Azure Standard LB, App Gateway v2) |
| Databases | Synchronous standby in another AZ (RDS Multi-AZ, Aurora, Azure SQL zone-redundant, Azure Database for PostgreSQL zone-redundant HA) → RPO ≈ 0, failover in seconds–minutes |
| Storage | Zone-redundant storage (S3 standard across AZs, Azure ZRS) |
| Caches/queues | Zone-redundant tiers (ElastiCache Multi-AZ, Azure Cache/Managed Redis zone redundancy, Service Bus Premium zones, Kafka racks = AZs) |
| Capacity | **N+1 AZ capacity**: survive the loss of one AZ without scaling (static stability) — e.g., run at ≤ 66% utilization across 3 AZs |

**Static stability for AZ loss:** pre-provision enough capacity in remaining AZs; don't rely on launching new instances during an AZ event (control planes may be impaired, capacity contested).

---

## 6. DR Strategies

AWS's classic four (applies everywhere), from cheapest/slowest to costliest/fastest:

```
Cost & complexity ──────────────────────────────────────────────────────────►
   Backup & Restore      Pilot Light        Warm Standby       Multi-site Active-Active
   RPO hours, RTO        RPO minutes,       RPO seconds–min,   RPO ≈ 0–seconds,
   hours–days            RTO tens of min    RTO minutes        RTO ≈ 0–minutes
◄──────────────────────────────────────────────────────── Recovery time & data loss
```

| Strategy | What runs in the DR region | RPO | RTO | Cost | Notes |
|---|---|---|---|---|---|
| **Backup & restore** | Nothing; backups copied cross-region | Hours (backup frequency) | Hours–days | Lowest | IaC to rebuild everything; restore times for large DBs can be long — test them |
| **Pilot light** | Core data replicated continuously (DB replica/storage replication); compute **off or minimal** | Minutes | Tens of minutes – hours | Low | Scale up compute on failover (depends on capacity availability and control plane health) |
| **Warm standby** | Scaled-down but **fully functional** copy running; data replicated | Seconds–minutes | Minutes | Medium | Can serve small traffic share; scale out on failover; easiest to test continuously |
| **Hot standby (active-passive)** | Full-capacity copy running, not serving production | Seconds | Minutes | High | Fast failover without scaling |
| **Active-active (multi-site)** | All regions serve production traffic | ≈ 0 – seconds (depends on data design) | ≈ 0 – minutes | Highest | Hardest data story; continuously "tested" by real traffic |

### Choosing
- RTO in hours & RPO in hours → backup & restore.
- RTO < 1 h, modest budget → pilot light / warm standby.
- RTO minutes, RPO near zero, global users → hot standby or active-active.
- **Per tier**: mix strategies across systems.

---

## 7. Routing Traffic Across Regions

| Mechanism | How | Failover speed | Notes |
|---|---|---|---|
| **DNS-based** (Route 53, Azure Traffic Manager, NS1, Cloudflare DNS) | Failover/latency/geo/weighted records with health checks | TTL + client caching → tens of seconds to minutes (long tail longer) | Simple, protocol-agnostic; clients and resolvers may cache past TTL; long-lived connections don't re-resolve |
| **Anycast global load balancer** (Azure Front Door, AWS Global Accelerator / CloudFront, GCP global external LB, Cloudflare LB) | Single global IP/hostname; edge routes to healthy region per request/connection | Seconds | Best UX and speed; edge becomes a critical (global) dependency |
| Client-side region selection | App picks region from config/health probes | App-controlled | Mobile/gaming SDKs, multi-endpoint clients |
| Application routing layer | Directory maps tenant/user → home region | Controlled | Needed for geo-partitioned data (§9) |

### Routing policies
| Policy | Use |
|---|---|
| Failover (priority) | Active-passive DR |
| Latency/performance | Active-active, nearest healthy region |
| Geolocation/geofencing | Data residency, legal restrictions |
| Weighted | Gradual traffic shifts, region migrations, failback |
| Home-region routing | Users/tenants pinned to the region holding their data |

### Health signals for regional failover
- Deep, composite health: LB health + application synthetic transactions + database writability.
- Avoid flapping: require sustained failure; manual override.
- Health checks from **multiple external vantage points**.
- Don't base failover decisions solely on components inside the failing region.

---

## 8. Stateless vs Stateful Tiers

| Tier | Multi-region approach | Difficulty |
|---|---|---|
| **Stateless compute** (APIs, workers) | Deploy identical stacks per region via IaC/GitOps; scale independently | Easy |
| Static assets | CDN + replicated object storage | Easy |
| **Caches** | Regional caches, warmed locally; treat as disposable (avoid cross-region cache replication unless needed) | Easy–medium (cold-cache stampede after failover) |
| Sessions | Stateless tokens (JWT) or replicated session store; users may need to re-login after failover (acceptable?) | Medium |
| Queues/streams | Regional brokers; replicate if messages must survive region loss (MirrorMaker 2, Cluster Linking, Service Bus geo-replication/geo-DR) | Medium–hard (duplicates, offsets) |
| **Databases** | Replication strategy determines RPO/RTO and consistency | **Hard** |
| Search indexes | Rebuild from source of truth or replicate (cross-cluster replication) | Medium |
| Secrets, keys, certificates | Replicate to DR region (Key Vault backup/geo, KMS multi-region keys) — encrypted data is useless without keys | Often forgotten |
| Identity | IdP availability across regions (managed IdPs are usually global; self-hosted need DR) | Critical dependency |
| Configuration & feature flags | Available in all regions with local caching | Medium |

**The data tier is the hard part.** Compute is a solved problem with IaC; data replication, consistency and failover drive the architecture.

---

## 9. Data Replication Patterns Across Regions

### 9.1 Single primary region + async replicas (active-passive data)
```
Region A (primary): reads + writes ──async replication──► Region B (replica): reads (stale), DR target
```
| Pros | Cons |
|---|---|
| Simple; strong consistency in primary; read scaling in B | **RPO = replication lag** (seconds) on failover; writes from far users pay cross-region latency; failover promotes replica |
Examples: Aurora Global Database (~1 s typical lag, managed failover), Azure SQL **failover groups** / active geo-replication, Cosmos DB single-write region, Postgres/MySQL cross-region replicas, Redis geo-replication (passive).

### 9.2 Synchronous cross-region replication
- Writes acknowledged only after the remote region persists → **RPO 0**.
- **Write latency = cross-region RTT** (e.g., Mumbai ↔ Singapore ~60 ms; Mumbai ↔ Frankfurt ~120 ms) per commit.
- Use only for small, critical datasets, or nearby region pairs, or consensus-based databases.

### 9.3 Consensus-based global databases
- Spanner, CockroachDB, YugabyteDB, Aurora DSQL (verify capabilities), Cosmos DB strong consistency (with constraints): Raft/Paxos across ≥ 3 regions.
- Survive region loss with RPO 0 and automatic leader re-election.
- Write latency ≈ RTT to a quorum of regions; place 3 regions close together (e.g., within a continent) to keep latency acceptable.

### 9.4 Geo-partitioned (home region per user/tenant)
```
India tenants  → India region (primary for their data) ──replica──► Singapore (DR)
EU tenants     → Frankfurt (primary)                   ──replica──► Amsterdam/Paris (DR, still EU)
US tenants     → Virginia (primary)                    ──replica──► Oregon (DR)
Global directory: tenant → home region (replicated everywhere)
```
| Pros | Cons |
|---|---|
| Local latency for each tenant's writes, **data residency** compliance, blast radius per region, strong consistency per partition | Cross-region access for users traveling/collaborating across regions is slower; directory/routing layer; tenant moves require migration |
Very common for B2B SaaS and healthcare.

### 9.5 Multi-leader / multi-region writes
- Every region accepts writes; asynchronous replication between regions; **conflicts** possible.
- Examples: DynamoDB Global Tables (last-writer-wins; newer strongly consistent multi-region option — verify), Cosmos DB multi-region writes (LWW or custom resolution), Cassandra multi-DC (`LOCAL_QUORUM`), Redis Enterprise active-active (CRDTs).
| Pros | Cons |
|---|---|
| Local writes everywhere, survives region loss without promotion | **Conflict resolution** (data loss with LWW), no global invariants (uniqueness, balances), complex reasoning |

### Choosing a data pattern
| Requirement | Pattern |
|---|---|
| Simple app, DR only, RPO seconds OK | Single primary + async cross-region replica |
| RPO 0, can tolerate higher write latency | Synchronous/consensus (nearby regions) |
| Global users, residency, tenant-scoped data | **Geo-partitioned home regions** + per-partition DR replica |
| Always-writable everywhere, commutative/mergeable data (carts, counters, presence, preferences) | Multi-leader with CRDTs/LWW |
| Money, inventory, clinical orders | Single writer per entity (home region or consensus DB) — never LWW |

---

## 10. Consistency & Conflicts in Multi-Region

| Issue | Description | Mitigation |
|---|---|---|
| **Replication lag** | Readers in replica regions see stale data | Read-your-writes routing to home region; session tokens; accept staleness for non-critical reads |
| **Lost writes on failover** | Async writes not yet replicated when primary region fails | Accept RPO; or sync/consensus; reconcile after failback (lost transactions may still exist in old primary's log) |
| **Write conflicts** (multi-leader) | Concurrent updates to the same record in two regions | Conflict avoidance (home region per record), CRDTs, custom merge, LWW (lossy) |
| Global uniqueness | Two regions create the same username/order number | Region-prefixed IDs (UUIDv7/Snowflake with region bits), single owner region for uniqueness, consensus DB |
| Ordering | Events from different regions interleave | Per-entity ordering in home region; sequence numbers per partition |
| Clock skew | LWW with skewed clocks drops newer writes | Hybrid logical clocks, avoid LWW for important data |
| Caches | Stale caches in other regions after writes | Regional invalidation events, short TTLs |
| Async workflows | In-flight sagas/jobs during failover | Durable workflow state replicated, idempotent steps, reconciliation jobs |

---

## 11. Failover

### Phases
```
1. DETECT     → health checks, SLO burn alerts, provider status, synthetic monitoring
2. DECIDE     → automatic vs human decision (is it really a regional outage? partial? flapping?)
3. FENCE      → stop writes in the failed region (prevent split brain)
4. PROMOTE    → make DR data writable (promote replica / failover group / change write region)
5. SCALE      → ensure DR capacity (warm standby scale-out; pre-provisioned in hot standby)
6. REDIRECT   → shift traffic (global LB / DNS / client config)
7. VERIFY     → synthetic transactions, error rates, data integrity checks
8. COMMUNICATE→ status page, customers, regulators (if required)
```

### Automatic vs manual failover
| | Automatic | Manual (human-in-the-loop) |
|---|---|---|
| Speed | Seconds–minutes | Tens of minutes (paging, assessment, approval) |
| Risk | **False positives** → unnecessary failover with data loss (RPO > 0), flapping, split brain | Slower RTO |
| Fits | Stateless tiers, consensus DBs, systems with RPO 0, well-tested automation | Stateful async-replicated systems where failover loses data — business decides if losing seconds of data beats waiting |
**Common practice:** automatic failover for stateless routing; **one-click, pre-approved, automated runbook** for data-tier failover triggered by a human (e.g., AWS Route 53 Application Recovery Controller, Azure SQL failover groups with manual or grace-period-based automatic policies).

### Split brain & fencing
- If the "failed" region is actually alive (partitioned) and keeps accepting writes while the DR region is promoted → **two primaries** → divergent data.
- Fencing techniques:
  - Revoke write access in the old region (routing controls, disable writers, revoke credentials, stop compute).
  - Database-level: demote old primary on recovery; epoch/term numbers; leases.
  - Use **routing control planes designed to be highly available** (Route 53 ARC data plane across 5 regions) instead of relying on the failing region's control plane.
- Applications must reject writes when they lose the write lease/role.

### Failover pitfalls
| Pitfall | Example |
|---|---|
| DR region lacks capacity | Quotas/instance limits not raised; everyone fails over to the same region during a provider outage |
| Missing dependencies in DR | Secrets, certificates, DNS zones, third-party allow-listed IPs, partner VPNs, licenses only in primary |
| Config drift | DR stack outdated vs primary (manual changes) |
| Data/schema mismatch | Migrations not applied in DR |
| DNS caching | Clients keep resolving to the failed region |
| Cold caches | Stampede on DR databases after failover |
| Hidden cross-region dependencies | DR region's services still call something in the failed region (auth, config, logging) |
| Runbook rot | Untested runbook steps fail during the real event |

---

## 12. Failback

Returning to the original region after recovery — often riskier than failover because it's done under less pressure and less practiced.
| Step | Detail |
|---|---|
| Resynchronize data | Rebuild the old primary as a replica of the current primary (don't trust old data); reconcile writes that existed only in the old region (lost transactions from async replication) |
| Validate | Integrity checks, row counts, checksums, application-level reconciliation |
| Planned switchover | Low-traffic window; **planned failover** with zero data loss (drain writes, wait for replication to catch up, then switch) |
| Gradual traffic shift | Weighted routing back (10% → 50% → 100%) |
| Or don't fail back | Some designs treat regions symmetrically — simply keep running in the new primary |

---

## 13. Dependencies & Static Stability

### Map dependencies per region
- Internal services, databases, queues, caches.
- **Shared/global services**: identity provider, DNS, CDN/edge, global LB, secrets managers, container registries, artifact repositories, CI/CD, monitoring, feature flags, third-party APIs (payment processors, SMS, EHR integrations).
- **Control planes** (APIs to create/modify resources) vs **data planes** (serving traffic).

### Principles
| Principle | Practice |
|---|---|
| **Static stability** | DR region must operate without making changes during the event: pre-provisioned capacity, pre-deployed code, pre-replicated secrets/config, pre-established network paths |
| Avoid control-plane dependencies in failover | Don't require creating resources, changing IAM, or editing DNS via a control plane that may be impaired; use data-plane mechanisms (pre-created routing controls, health-check-based failover) |
| **Regional independence** | Each region should run with no synchronous calls to other regions on the request path |
| Replicate artifacts | Container images in regional registries (geo-replication), packages cached |
| Observability per region | Monitoring that survives the region's loss (separate region or SaaS); alerting not dependent on the failed region |
| Third-party redundancy | Secondary providers for critical external dependencies (SMS, email, payments) where feasible |
| Break-glass access | Admin access paths that work when the primary region/IdP is down |

---

## 14. Cells & Regional Isolation

- **Cell-based architecture**: each region contains one or more independent cells (complete stacks serving a subset of tenants/users) with a thin routing layer.
- Benefits: a failure (bad deploy, poison tenant, overload) affects one cell; cells are the unit of deployment waves and capacity.
- Regions as fault-isolation boundaries: **no cross-region synchronous dependencies**, separate deployments (deploy region by region with bake time), separate quotas.
- Global components (routing layer, tenant directory, identity) must be **extremely simple, highly available and rarely changed** — they're the remaining shared fate.
- Shuffle sharding of tenants across cells further limits correlated impact.

---

## 15. Backups & Ransomware Resilience

Replication ≠ backup. Replicas copy deletions, corruption and encryption by attackers instantly.

### The 3-2-1(-1-0) rule
- **3** copies of data, on **2** different media/services, **1** offsite (another region/account).
- **+1** immutable or air-gapped copy (WORM/object lock, logically isolated vault).
- **+0** errors in restore tests.

### Backup design
| Practice | Detail |
|---|---|
| Point-in-time recovery (PITR) | Continuous log backups (WAL/binlog) → restore to any second within retention (managed DBs: typically 7–35 days) |
| Snapshots | Periodic full/incremental snapshots of volumes/databases |
| **Cross-region copies** | Backups replicated to DR region |
| **Cross-account / isolated vault** | Backups in a separate account/subscription with separate credentials (AWS Backup vault lock / logically air-gapped vaults, Azure Backup immutable vaults with soft delete) → a compromised production account can't delete them |
| **Immutability** | Object Lock (compliance mode), immutable blob storage policies, vault lock |
| Encryption | With keys that are themselves backed up/replicated (and protected from deletion) |
| Retention | Business/regulatory requirements (e.g., HIPAA documentation retention commonly 6 years; medical records retention varies by jurisdiction) |
| **Restore testing** | Regularly restore to an isolated environment; measure restore time (large DB restores can take hours → affects RTO) |
| Application-consistent backups | Coordinate across stores (DB + object storage + search) or accept per-store consistency with reconciliation |
| Delayed replicas | Replica intentionally lagging (e.g., 1–24 h) to recover from logical errors quickly |

### Ransomware scenario plan
- Detection (unusual mass encryption/deletion, backup deletion attempts).
- Isolate affected accounts/regions; rotate credentials.
- Restore from immutable backups into a **clean environment** (rebuild from IaC, not from potentially compromised hosts).
- Define a "minimum viable business" recovery order (identity → core data → critical apps).

---

## 16. Testing DR

> "A DR plan that hasn't been tested is a hypothesis."

| Test type | Description |
|---|---|
| Tabletop exercise | Walk through runbooks with the team; find gaps cheaply |
| Component failover tests | Fail over a database, a cache, a queue in isolation |
| **Region evacuation / game day** | Shift all production traffic out of a region (planned) and run from the other region(s) |
| Backup restore drills | Restore databases/storage to isolated environments; validate data; measure time |
| **Chaos engineering** | Inject AZ/region failures (AWS FIS AZ power interruption scenarios, Azure Chaos Studio), dependency outages, latency |
| Continuous verification | Warm standby/active-active receive real or synthetic traffic constantly → failover paths always exercised |
| DR audits | Verify capacity quotas, IaC parity, secrets/certs presence in DR region, runbook freshness |

Track **actual RPO/RTO achieved** in each drill vs targets; fix gaps; repeat at least annually (quarterly for tier 0).

---

## 17. Data Residency & Compliance

| Concern | Design implication |
|---|---|
| **Residency laws** (GDPR, India DPDP Act and sectoral rules, healthcare contracts, government data) | DR region must be **inside the same jurisdiction** when required (e.g., EU primary → EU DR; India primary → India DR, e.g., Central India ↔ South India) |
| Paired regions | Azure region pairs (e.g., Central India ↔ South India) offer sequential platform updates and prioritized recovery; some newer regions have no pair or use AZs only (verify per region) |
| Backups & logs | Backups, logs, telemetry and support access also subject to residency |
| **HIPAA contingency plan** | Requires a data backup plan, disaster recovery plan, emergency mode operation plan, testing and revision procedures, and criticality analysis |
| Healthcare clinical safety | Downtime procedures (read-only access to critical patient info, paper workflows), emergency access |
| Contracts/SLAs | Customer-facing RPO/RTO commitments must match tested reality |
| Encryption keys | Keys must be available in DR region under the same jurisdiction/control (customer-managed keys) |

---

## 18. Cost Considerations

| Cost driver | Notes |
|---|---|
| Standby compute | Pilot light ≪ warm standby ≪ hot standby/active-active |
| **Cross-region data transfer** | Replication traffic billed per GB; chatty cross-region calls are expensive and slow |
| Duplicate storage | Replicas + backups + cross-region copies |
| Licenses | Some licenses charge for standby instances (check DR licensing terms) |
| Operational overhead | Testing, tooling, people |
| Reserved capacity | Capacity reservations in DR region for guaranteed failover |

Optimization: tier systems by criticality; use warm standby at reduced scale with autoscaling; active-active where traffic justifies it (capacity isn't idle); compress/minimize replicated data; avoid cross-region synchronous calls.

---

## 19. Cloud Building Blocks (reference)

### AWS
| Need | Services |
|---|---|
| Global routing | Route 53 (health checks, failover/latency/geo), **Route 53 Application Recovery Controller** (readiness checks, routing controls, zonal shift), Global Accelerator, CloudFront |
| Databases | **Aurora Global Database** (managed planned/unplanned failover), RDS cross-region replicas, **DynamoDB Global Tables**, ElastiCache Global Datastore, DocumentDB global clusters |
| Storage | S3 Cross-Region Replication (RTC for SLA-backed replication time), Multi-Region Access Points |
| Backup/DR | AWS Backup (cross-region, cross-account, vault lock), **AWS Elastic Disaster Recovery** (block-level replication of servers) |
| Keys/secrets | KMS multi-region keys, Secrets Manager replication |
| Testing | Fault Injection Service |

### Azure
| Need | Services |
|---|---|
| Global routing | **Azure Front Door** (anycast L7), **Traffic Manager** (DNS), cross-region Load Balancer |
| Databases | **Azure SQL failover groups** / active geo-replication, Azure SQL Hyperscale geo-replicas, Azure Database for PostgreSQL/MySQL geo-replicas & geo-backups, **Cosmos DB multi-region** (single or multi-write, configurable consistency, service-managed failover) |
| Storage | GRS/RA-GRS/GZRS/RA-GZRS (geo-redundant storage; customer-initiated failover), object replication |
| Messaging | Service Bus geo-disaster recovery (metadata) / geo-replication (data, Premium), Event Hubs geo-DR / geo-replication |
| Backup/DR | Azure Backup (immutable vaults, cross-region restore), **Azure Site Recovery** (VM replication & orchestrated failover) |
| Keys/secrets | Key Vault (geo-replicated within paired regions for availability; backup/restore within geography), Managed HSM multi-region replication |
| Kubernetes | Multiple AKS clusters per region + GitOps (Flux/Argo), Azure Kubernetes Fleet Manager |
| Testing | Azure Chaos Studio |

### GCP
Global external Application LB, Cloud DNS routing policies, **Spanner** multi-region, Cloud SQL cross-region replicas, Firestore multi-region, dual/multi-region Cloud Storage buckets, Backup and DR Service.

(Service capabilities change frequently — verify specifics such as automatic failover options and replication SLAs.)

---

## 20. Reference Architectures

### A. Warm standby (common for business apps)
```
                      Azure Front Door / Route 53 (priority routing, health probes)
                         │ 100%                                   │ 0% (or small %)
              ┌──────────▼──────────┐                  ┌──────────▼──────────┐
              │ Region A (primary)  │                  │ Region B (warm)     │
              │ AKS / ECS: 30 pods  │                  │ AKS / ECS: 6 pods   │ ← autoscale on failover
              │ Azure SQL primary   │──async geo-rep──►│ SQL geo-secondary   │ (RPO seconds)
              │ Blob (GZRS)         │──geo-replication►│ RA-GZRS read access │
              │ Redis (regional)    │                  │ Redis (cold/warm)   │
              │ Key Vault           │                  │ Key Vault (replica) │
              └─────────────────────┘                  └─────────────────────┘
Failover runbook: fence A → failover group switch → scale B → Front Door priority → verify
RTO ~15–30 min, RPO seconds
```

### B. Active-active with geo-partitioned data (global SaaS)
```
Global: anycast edge (Front Door/Cloudflare) → tenant directory (replicated, tiny, cached)
Regions: India, EU, US — each with cells; every tenant has a home region (writes) + DR pair in same jurisdiction
Stateless services in all regions; requests for a tenant routed to its home region
Per-region DB primary for its tenants + replica in DR pair; consensus DB for global directory/identity metadata
Region failure → tenants homed there fail over to their DR pair (pre-approved runbook or automated with fencing)
```

### C. Active-active with multi-region writes (mergeable data)
```
Shopping carts / user preferences / presence in Cosmos DB multi-write or DynamoDB Global Tables
Orders and payments: routed to a single home region per customer (no LWW on money)
```

---

## 21. Worked Example: Healthcare SaaS Platform (India, EU, US customers)

```
Requirements
  - Tier 0: clinical records & medication orders — RPO ≤ 5 s, RTO ≤ 15 min, residency per country
  - Tier 1: patient portal & scheduling — RPO ≤ 1 min, RTO ≤ 30 min
  - Tier 2: reporting/analytics — RPO 24 h, RTO 24 h
  - HIPAA/contractual contingency plans; India data stays in India, EU data in EU

Architecture
  - Edge: Azure Front Door (WAF, TLS) + tenant directory (Cosmos DB multi-region, tiny, cached at edge services)
  - Regions & pairs: Central India ↔ South India; West Europe ↔ North Europe (or Germany pairs); East US 2 ↔ Central US
  - Each primary region: zone-redundant AKS (3 AZs, N+1 capacity), zone-redundant Azure SQL/PostgreSQL,
    Service Bus Premium (zones), Redis zone-redundant, Key Vault + Managed HSM (per-tenant keys)
  - Tier 0 data: zone-redundant primary + **geo-replica in paired region** (failover group); consider synchronous
    commit within region and async cross-region (RPO seconds) — documented with customers
  - Tier 1: warm standby in paired region (scaled-down AKS via GitOps, autoscale on failover)
  - Tier 2: backup & restore (geo-redundant backups, IaC rebuild)
  - Messaging: Service Bus geo-replication; consumers idempotent; outbox replays after failover
  - Secrets/keys/certs replicated to DR region in same geography; container registry geo-replication
  - Observability in a separate region/SaaS; status page off-platform

Failover (per geography)
  - Detection: SLO burn + external synthetic transactions + provider health signals
  - Decision: on-call incident commander triggers pre-approved runbook (manual for tier 0 because RPO > 0)
  - Execution (automated pipeline): fence primary (disable writes via routing control & app write-lease),
    SQL failover group switch, scale DR AKS, Front Door origin priority change, verify, communicate
  - Clinical downtime procedures: read-only cached summaries for clinicians if the full stack is unavailable

Backups
  - PITR 35 days; weekly long-term retention (years) in immutable vault in a separate subscription
  - Quarterly restore drills; annual region evacuation game day per geography; measured RTO/RPO recorded for audit
```

---

## 22. Interview Usage

### Phrases to have ready
- "I'd start with multi-AZ and N+1 zone capacity; multi-region comes from RTO/RPO, latency or residency requirements."
- "RPO is how much data we can lose, RTO is how long we can be down; I'd set them per system tier from a business impact analysis."
- "The four DR strategies trade cost for recovery speed: backup and restore, pilot light, warm standby, and active-active."
- "Compute is easy to replicate with IaC; the data tier decides the design: async replicas give RPO of seconds, consensus databases give RPO zero at the cost of cross-region write latency."
- "For global SaaS I'd geo-partition: each tenant has a home region for writes plus a DR replica in the same jurisdiction."
- "Failover must fence the old primary to prevent split brain, and rely on data-plane mechanisms rather than control planes that may be impaired."
- "Static stability means the DR region already has capacity, code, secrets and network paths, so failover requires no new provisioning."
- "Replication copies corruption and ransomware instantly, so we also keep immutable, cross-account backups and test restores."
- "A DR plan isn't real until we've run region evacuation drills and measured the achieved RTO and RPO."

---

## 23. Practice Questions (with short answers)

**Q1. Define RPO and RTO.**
RPO: maximum acceptable data loss measured in time. RTO: maximum acceptable time to restore service. RPO depends on replication/backup; RTO on the DR strategy and automation.

**Q2. Compare the four DR strategies.**
Backup & restore (cheapest, hours–days), pilot light (data replicated, minimal compute, tens of minutes+), warm standby (scaled-down full stack, minutes), active-active (all regions serve, near-zero RTO/RPO depending on data, most expensive and complex).

**Q3. Why isn't replication a backup?**
Replication propagates deletions, corruption and ransomware encryption immediately. Backups (especially immutable, point-in-time, isolated) let you recover to a state before the problem.

**Q4. How do you achieve RPO zero across regions?**
Synchronous replication or consensus-based databases across regions (Spanner, CockroachDB, etc.), accepting higher write latency (≈ cross-region RTT) — usually with nearby regions.

**Q5. Why might DNS-based failover be slow?**
DNS caching beyond TTL in resolvers and clients, long-lived connections that don't re-resolve, health check intervals. Anycast global load balancers fail over faster.

**Q6. What is split brain and how do you prevent it during regional failover?**
Both regions accept writes after a partition, diverging data. Prevent with fencing (revoke write access in the old region, leases/epochs, routing controls), and demote the old primary before it rejoins.

**Q7. Automatic or manual failover for an async-replicated database?**
Often human-triggered but fully automated runbooks, because failover loses data (RPO > 0) and false positives are costly; automatic for stateless routing or consensus-based systems with RPO 0.

**Q8. What is static stability in DR?**
The DR region can take over without provisioning or reconfiguring through possibly impaired control planes: capacity, code, secrets, certificates and network paths are pre-provisioned.

**Q9. How do you handle data residency with DR?**
Choose DR regions in the same jurisdiction (e.g., India ↔ India, EU ↔ EU), keep backups/logs/telemetry in-region, and use geo-partitioned home regions per tenant.

**Q10. Active-active with multi-region writes — what's the main challenge?**
Write conflicts and global invariants: concurrent updates in different regions need resolution (LWW loses data, CRDTs for mergeable data); money, inventory and uniqueness need a single owner or consensus.

**Q11. What commonly breaks during a real failover?**
Insufficient DR capacity/quotas, missing secrets/certificates/allow-listed IPs, config drift, unapplied schema migrations, hidden dependencies on the failed region, DNS caching, cold caches, outdated runbooks.

**Q12. How do you fail back safely?**
Rebuild the old primary as a replica, reconcile data written only in the old region, validate, then do a planned zero-data-loss switchover and shift traffic gradually — or keep running in the new region.

**Q13. Two regions at 99.9% each — is the system 99.9999% available?**
Only in theory. Correlated failures (shared software/config/global dependencies), imperfect failover and detection time reduce it substantially.

**Q14. How do you protect against a bad deployment taking down all regions?**
Deploy region by region (waves) with bake times and automated rollback, cell-based isolation, staged config/flag rollouts — multi-region doesn't help if the same bad change hits every region simultaneously.

**Q15. How would you test DR without risking production?**
Tabletop exercises, isolated restore drills, component failovers in staging, then planned region evacuation game days in production during low traffic, plus chaos experiments; measure achieved RPO/RTO.

---

## 24. One-Page Cheat Sheet

```
Why multi-region: DR, availability, latency, residency, scale, blast radius — costs money + complexity; multi-AZ first
Failure domains: instance → AZ → region → global/provider; correlated failures (config, deploys) cross regions;
                 replication ≠ protection from corruption/ransomware
Availability: series multiplies (A1×A2…), parallel 1−∏(1−Ai) in theory; reality: correlation + failover time
RPO = data loss tolerance; RTO = downtime tolerance; set per tier via business impact analysis
Multi-AZ: zone-redundant compute/LB/DB (sync standby)/storage/caches; N+1 AZ capacity (static stability)
DR strategies: backup & restore (hours–days) → pilot light (data replicated, compute minimal) →
               warm standby (scaled-down full stack) → hot standby → active-active (all serve)
Routing: DNS failover (TTL/caching limits) vs anycast global LB (seconds) vs client selection vs home-region directory;
         composite health from multiple vantage points; avoid flapping
Tiers: stateless easy (IaC/GitOps), caches disposable (stampede!), sessions, queues (geo-replication, dupes),
       DATA hard; replicate secrets/keys/certs/images/config too
Data patterns: single primary + async replicas (RPO = lag) | sync/consensus (RPO 0, write latency = RTT) |
               geo-partitioned home regions (residency, local writes) | multi-leader (conflicts: LWW/CRDT)
Money/inventory/uniqueness → single writer per entity or consensus; never LWW
Failover: detect → decide → FENCE → promote → scale → redirect → verify → communicate;
          automate runbooks; human trigger when RPO > 0; split brain prevention; use data-plane controls (Route 53 ARC)
Failback: resync old primary as replica, reconcile lost writes, planned switchover, gradual traffic shift
Static stability: pre-provisioned capacity, no control-plane changes during failover, no cross-region sync calls,
                  regional registries, observability outside failed region, break-glass access
Cells: independent stacks per region; deploy waves; simple, rarely-changed global layer; shuffle sharding
Backups: 3-2-1-1-0, PITR, cross-region + cross-account immutable vaults, delayed replicas, restore drills (time them!)
Testing: tabletop, component failover, restore drills, region evacuation game days, chaos (FIS, Chaos Studio)
Compliance: DR in same jurisdiction, HIPAA contingency plan (backup, DR, emergency mode, testing), clinical downtime procedures
Cost: standby compute, cross-region transfer, storage, licenses, people → tier systems
Cloud: AWS (Route 53 ARC, Global Accelerator, Aurora Global DB, DynamoDB Global Tables, S3 CRR, Backup, Elastic DR);
       Azure (Front Door, Traffic Manager, SQL failover groups, Cosmos multi-region, GZRS, Site Recovery, Backup);
       GCP (global LB, Spanner, multi-region storage)
```

---

### Suggested next topics (in order)
1. NoSQL data modeling (DynamoDB/Cosmos DB/Cassandra access-pattern design)
2. Search systems (inverted indexes, relevance, Elasticsearch/OpenSearch architecture)
3. Capacity planning & back-of-the-envelope estimation
4. Classic system design walkthroughs (URL shortener, chat, news feed, payments, healthcare scheduling)
5. Interview framework (requirements → estimates → API → data model → high-level design → deep dives → trade-offs)
