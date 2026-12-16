# Deployment & Release Engineering: CI/CD, Canary, Blue/Green, Feature Flags — System Design Notes

> Goal: design delivery pipelines and release strategies that let teams ship frequently **and** safely — fast feedback, small reversible changes, automated verification, limited blast radius, and clean rollback — and explain these choices in system design interviews.
>
> Progression: **Why Release Engineering Matters → Deploy vs Release → DORA Metrics → Source Control Strategy → Continuous Integration → Artifacts & Environments → Continuous Delivery vs Deployment → Deployment Strategies (recreate, rolling, blue/green, canary, shadow, rings) → Progressive Delivery & Automated Analysis → Feature Flags → Database & Schema Changes → Configuration Changes → Rollback vs Roll Forward → Platform Specifics (Kubernetes, serverless, PaaS, mobile) → GitOps & Infrastructure as Code → Pipeline Security & Compliance → Organizational Practices → Worked Example → Interview Q&A**
>
> Related notes: `resilience-patterns-system-design-notes.md` (cells, static stability, safe deploys), `observability-system-design-notes.md` (SLOs, burn-rate alerts), `service-discovery-service-mesh-notes.md` (traffic splitting, Argo Rollouts/Flagger), `security-architecture-system-design-notes.md` (supply chain, OIDC for CI), `api-gateway-rate-limiting-api-design-notes.md` (API versioning).

---

## 1. Why Release Engineering Matters

- **Most production incidents are caused by changes** — code deploys, configuration changes, infrastructure updates, feature flag flips, certificate/DNS edits.
- The goal isn't to deploy less; it's to make each change **small, observable, gradual and reversible**.
- High-performing teams deploy **more often** *and* have **lower failure rates** — small batches reduce risk and make problems easy to diagnose.

### Notable change-induced outages (lessons)
| Incident | What happened | Lesson |
|---|---|---|
| **CrowdStrike (July 2024)** | A faulty content/configuration update to the Falcon sensor was pushed broadly at once, crashing millions of Windows machines | Treat content/config like code: staged rollouts, canaries, validation, customer-controlled update rings |
| Facebook (Oct 2021) | Backbone configuration change disconnected data centers; recovery tools depended on the same network | Validate config changes, keep out-of-band recovery paths |
| Fastly (June 2021) | A valid customer configuration triggered a latent bug deployed weeks earlier | Bugs can be latent; fast global rollback and kill switches |
| Cloudflare (Nov 2025) | A generated configuration file for bot management grew unexpectedly and crashed core proxies when propagated | Bound and validate generated configs; gradual propagation; fail-safe handling of bad config |
| Knight Capital (2012) | Inconsistent deployment across servers reactivated old dead code via a repurposed flag → ~$440M loss in 45 minutes | Automated, consistent deployments; remove dead code and stale flags; never reuse flag names |

---

## 2. Deploy vs Release

| Term | Meaning |
|---|---|
| **Deploy** | Put a new version of code/infrastructure into an environment (it may be running but invisible) |
| **Release** | Expose functionality to users |
| Build | Compile/package code into an artifact |
| Rollout | Gradual shifting of traffic/users to a new version |
| Rollback | Revert to a previous known-good version |

**Decoupling deploy from release** (via feature flags, dark launches, traffic routing) is the foundation of safe delivery: you can deploy anytime, release when ready, and turn off without redeploying.

---

## 3. Measuring Delivery: DORA Metrics

From the DevOps Research and Assessment (DORA) program (*Accelerate*):

| Metric | Measures | Elite-performer direction |
|---|---|---|
| **Deployment frequency** | How often you deploy to production | On demand (multiple per day) |
| **Lead time for changes** | Commit → running in production | Less than a day |
| **Change failure rate** | % of deployments causing failures needing remediation | Low (single digits to ~15%) |
| **Time to restore service** (failed deployment recovery time) | How fast you recover from a failed change | Less than an hour |

Throughput (frequency, lead time) and stability (failure rate, recovery time) **improve together** with good practices. Recent DORA reports also track rework/unplanned deployments; benchmarks change yearly, so check the current report.

Other useful signals: build duration, flaky test rate, % changes behind flags, rollback frequency, mean time to detect a bad deploy, pipeline success rate.

---

## 4. Source Control Strategy

| Strategy | Description | Pros | Cons |
|---|---|---|---|
| **Trunk-based development** | Everyone integrates into `main` at least daily; short-lived branches (hours–1–2 days); incomplete work hidden behind feature flags | Continuous integration for real; small merges; enables CD | Requires discipline, good tests, feature flags |
| GitHub flow | Short-lived feature branches + PRs → `main` → deploy | Simple, widely used | Long-lived PRs drift toward GitFlow problems |
| GitFlow | `develop`, `release/*`, `hotfix/*`, long-lived branches | Fits scheduled versioned releases (installed software) | Merge pain, slow integration; poor fit for continuous delivery of services |
| Release branches | Cut a branch per release; fixes cherry-picked | Needed for multiple supported versions (on-prem products, mobile) | Maintenance overhead |

### Monorepo vs polyrepo
| | Monorepo | Polyrepo |
|---|---|---|
| Pros | Atomic cross-project changes, shared tooling, single source of truth, easy refactors | Clear ownership boundaries, independent pipelines, simpler access control |
| Cons | Needs build tooling (affected-only builds, caching), large repo performance | Dependency/version drift, cross-repo changes are slow |
| Tooling | Bazel, Nx, Turborepo, Pants, Gradle/MSBuild with caching | Package registries, Renovate/Dependabot |

### Code review & merge gates
- Required PR reviews (CODEOWNERS), status checks (build, tests, lint, security scans), branch protection.
- Small PRs (< ~400 lines) review faster and better.
- **Merge queues** (GitHub merge queue, Bors-style) test PRs against the latest `main` before merging → keep `main` green at high merge rates.

---

## 5. Continuous Integration (CI)

**CI** = every change is merged frequently into the mainline and automatically built and tested, so integration problems are found within minutes.

### Pipeline stages
```
Commit / PR
  → Restore dependencies (cached)
  → Compile / build
  → Static analysis: lint, formatting, type checks, SAST, secret scanning, dependency (SCA) scanning, IaC scanning
  → Unit tests (fast, parallel)
  → Component / integration tests (Testcontainers for DB, Kafka, Redis)
  → Contract tests (Pact / OpenAPI diff / buf breaking for protobuf)
  → Package artifact (container image, NuGet/npm package, zip) + SBOM + signing + provenance
  → Publish to registry (immutable version/digest)
  → (Optional) ephemeral preview environment per PR
```

### Testing strategy (pyramid / trophy)
| Layer | Volume | Speed | Notes |
|---|---|---|---|
| **Unit** | Many | ms | Business logic; no I/O |
| **Integration / component** | Moderate | seconds | Real dependencies in containers (Testcontainers), in-memory hosting (ASP.NET Core `WebApplicationFactory`) |
| **Contract** | Per API/event | seconds | Consumer-driven contracts prevent breaking other teams without full end-to-end environments |
| End-to-end / UI | Few | minutes | Critical user journeys only (flaky and slow at scale) |
| Non-functional | Periodic/targeted | minutes–hours | Load/performance (k6, JMeter, NBomber), security (DAST), chaos, accessibility |
| **Testing in production** | Continuous | — | Canaries, synthetic monitoring, feature flags, observability — no pre-prod environment perfectly mirrors production |

### CI health practices
| Practice | Why |
|---|---|
| **Keep builds fast** (< ~10 minutes for PR feedback) | Slow CI discourages small commits |
| Dependency & build caching, parallel jobs, affected-only builds | Speed |
| **Fix or quarantine flaky tests immediately** | Flaky tests erode trust; teams start ignoring red builds |
| "Stop the line" when `main` is broken | Broken trunk blocks everyone |
| Hermetic, reproducible builds | Same inputs → same outputs; pinned toolchains (global.json for .NET SDK, lockfiles) |
| Ephemeral build agents | No state leakage between builds; security |

Tools: GitHub Actions, Azure DevOps Pipelines, GitLab CI, Jenkins, CircleCI, Buildkite, TeamCity; build systems Bazel, Nx, MSBuild/dotnet CLI, Gradle.

---

## 6. Artifacts & Environments

### Build once, deploy many
- Build an **immutable artifact once** (container image by **digest**, not mutable tag like `latest`), then **promote the same artifact** through environments (dev → test → staging → prod).
- Environment differences live in **configuration**, not rebuilt code.
- Guarantees what you tested is what you ship; enables reliable rollback to a previous digest.

### Versioning
| Scheme | Use |
|---|---|
| **SemVer** (MAJOR.MINOR.PATCH) | Libraries, public APIs, packages |
| Build number / git SHA | Services (every commit is a release candidate) |
| CalVer (2026.12.1) | Products released on schedules |
Tag artifacts with git SHA + build metadata; record provenance (who built what from which commit).

### Environment strategy
| Environment | Purpose | Notes |
|---|---|---|
| Local/dev | Developer feedback | Containers, .NET Aspire, docker compose, dev databases |
| **Ephemeral preview (per PR)** | Review & test changes in isolation | Kubernetes namespaces/vClusters, Azure Container Apps revisions, Vercel-style previews; cost controls & auto-teardown |
| Integration/test | Cross-service testing | Shared environments drift and become bottlenecks → prefer contract tests |
| **Staging / pre-production** | Production-like verification | Same infra-as-code as prod; anonymized/synthetic data (never raw PHI) |
| Production | Real users | Progressive rollout within production (canary, rings, cells, regions) |

**Environment parity** via infrastructure as code reduces "works in staging" surprises; still, production is unique (scale, data, traffic patterns) → design for safe production rollout rather than perfect staging.

---

## 7. Continuous Delivery vs Continuous Deployment

| | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Definition | Every change is **always releasable**; deployment to production is a **manual decision** (button) | Every change that passes the pipeline **deploys to production automatically** |
| Gate | Human approval (product timing, compliance) | Automated checks only |
| Fit | Regulated environments, coordinated launches | High-maturity web services with strong tests, flags and automated rollback |

Both require automation of everything up to production. Many regulated organizations (healthcare, finance) use continuous delivery with automated evidence collection for approvals.

### Deployment pipeline (example)
```
PR → CI checks → merge to main → build artifact (signed, SBOM)
  → deploy dev (auto) → automated tests
  → deploy staging (auto) → smoke + integration + perf checks
  → [approval gate, if required]
  → production: canary 1% in region A → analyze SLO metrics (bake time)
     → 10% → 50% → 100% region A → region B → region C (waves)
  → post-deploy verification, automated rollback on failure
```

---

## 8. Deployment Strategies

### 8.1 Recreate (big bang)
Stop all old instances, start new ones.
| Pros | Cons | Use |
|---|---|---|
| Simple; no version mixing | **Downtime**; full blast radius; slow rollback | Dev/test; batch jobs; apps that can't run two versions at once |

### 8.2 Rolling update
Replace instances gradually (e.g., one pod/AZ at a time).
```
v1 v1 v1 v1  →  v2 v1 v1 v1  →  v2 v2 v1 v1  →  v2 v2 v2 v1  →  v2 v2 v2 v2
```
| Pros | Cons |
|---|---|
| No downtime; no extra full environment; default in Kubernetes | Old and new versions run **simultaneously** (must be compatible); traffic split is by instance count, not controllable %; rollback = another rolling update (slower); a bad version may reach everyone before detection |

Kubernetes knobs: `maxSurge` (extra pods during rollout), `maxUnavailable`, readiness probes gate progress, `minReadySeconds`, `progressDeadlineSeconds`, PodDisruptionBudgets.

### 8.3 Blue/Green
Run two complete environments: **blue** (current) and **green** (new). Switch traffic all at once (LB/DNS/router), keep blue for instant rollback.
```
          ┌──► Blue (v1)   ← 100% traffic
Router ───┤
          └──► Green (v2)  ← 0% (deployed, smoke-tested)
Switch:   Router → Green 100%; Blue idle (rollback = switch back)
```
| Pros | Cons |
|---|---|
| **Instant switch and instant rollback** | **Double infrastructure** during deploy (cost) |
| Test green in production infrastructure before switching | All users hit the new version at once (full blast radius after switch) |
| No mixed versions serving traffic simultaneously (at switch time) | **Shared databases** must support both versions (schema compatibility); in-flight sessions/long connections need draining |
| | DNS-based switching is slow (TTL caching) → prefer LB/router switching |
Implementations: Azure App Service **deployment slots** (swap), AWS CodeDeploy blue/green (ECS, EC2), Kubernetes service selector switch or Argo Rollouts blue-green, load balancer target group swap.

### 8.4 Canary release
Send a **small percentage** of traffic (or specific users) to the new version, watch metrics, then increase gradually.
```
v1 ████████████████████ 99%      →  95%  →  75%  →  50%  →  0%
v2 ▏                      1%     →   5%  →  25%  →  50%  →  100%
         (analyze error rate, latency, saturation, business KPIs at each step)
```
| Pros | Cons |
|---|---|
| **Limits blast radius**; real production traffic validation | Needs traffic splitting (L7 LB, mesh, gateway) and good observability |
| Data-driven promotion and automatic rollback | Mixed versions → compatibility requirements (APIs, schemas, caches, messages) |
| Catches issues that tests miss (performance, real data edge cases) | Low-traffic services make statistical comparisons noisy (longer bake times) |
| | Sticky user assignment needed for consistent UX (header/cookie-based routing) |
Traffic splitting options: Istio/Linkerd (HTTPRoute weights), Envoy, NGINX/Ingress canary annotations, Gateway API, AWS ALB weighted target groups, Lambda alias weights, Azure Container Apps revision weights, Front Door/Traffic Manager weights (coarser).

### 8.5 Shadow (traffic mirroring / dark launch)
Copy production requests to the new version; **discard its responses**.
| Pros | Cons |
|---|---|
| Test with real traffic, zero user impact | Double load; **side effects** (writes, emails, payments) must be disabled/stubbed; responses not user-visible |
Use: new service rewrites, performance validation, ML model comparison, migrations (compare old vs new responses — "diffy" testing).

### 8.6 A/B testing
Route users to variants to measure **business outcomes** (conversion, engagement), not just technical health. Requires consistent user bucketing, experiment design, statistical significance. Usually implemented with feature flags/experimentation platforms.

### 8.7 Ring / wave / cell-based deployments
Deploy progressively across **rings** of increasing size and risk:
```
Ring 0: internal/dogfood users
Ring 1: canary cell / single AZ in one low-traffic region
Ring 2: one full region
Ring 3: remaining regions in waves (with bake time between waves)
```
- AWS, Azure and Microsoft 365 use wave-based deployments with **bake times** and automatic rollback; never deploy to all regions/AZs at once.
- Combine with **cell-based architecture**: deploy one cell at a time → a bad change hits a fraction of customers.
- For multi-tenant SaaS: early-adopter tenants first, regulated/largest tenants later.

### Strategy comparison
| Strategy | Downtime | Blast radius | Rollback speed | Infra cost | Complexity | Needs version compatibility |
|---|---|---|---|---|---|---|
| Recreate | Yes | 100% | Slow | Low | Lowest | No |
| Rolling | No | Grows to 100% | Medium | Low | Low | Yes |
| Blue/green | No | 100% at switch | **Instant** | High (2×) | Medium | Yes (shared data) |
| **Canary** | No | **Small → growing** | Fast | Low–medium | Medium–high | Yes |
| Shadow | No | None (no user responses) | N/A | High | High | Side-effect isolation |
| Rings/waves | No | Per ring | Fast | Low | Medium | Yes |

**Common combination:** canary within a region + wave rollout across regions + feature flags for user-facing behavior.

---

## 9. Progressive Delivery & Automated Analysis

**Progressive delivery** = canary/blue-green/rings + **automated metric analysis** + automatic promotion or rollback.

### What to analyze during a rollout
| Signal | Example check |
|---|---|
| Error rate | 5xx rate of canary ≤ baseline + 0.5% |
| Latency | p99 canary ≤ 1.2× baseline |
| Saturation | CPU/memory/connection pools not exceeding thresholds |
| Business KPIs | Checkout success rate, appointment booking completions |
| Logs | New error signatures (exceptions not seen before) |
| SLO burn rate | Error budget burn during rollout below threshold |
| Dependency health | Downstream error rates not rising |

### Canary analysis principles
- Compare **canary vs baseline** (a fresh deployment of the old version receiving the same share of traffic), not canary vs the whole fleet — avoids bias from warm caches/long-running instances.
- Use statistical comparison (e.g., Mann–Whitney tests in **Kayenta**, used by Spinnaker) or threshold rules.
- **Bake time** long enough to see effects (minutes to hours; include traffic peaks; longer for low-traffic services or slow-moving issues like memory leaks).
- Automate rollback on failed analysis; page humans only when needed.

### Tools
| Tool | Notes |
|---|---|
| **Argo Rollouts** | Kubernetes controller: canary/blue-green with steps, traffic routing via Istio/NGINX/ALB/Gateway API, AnalysisTemplates querying Prometheus/Datadog/New Relic |
| **Flagger** | Progressive delivery operator (Flux ecosystem), works with meshes and ingress controllers |
| Spinnaker + Kayenta | Multi-cloud CD with automated canary analysis |
| AWS CodeDeploy | Canary/linear deployments for Lambda, ECS; CloudWatch alarm-based rollback |
| Azure | Container Apps revisions with traffic splitting, App Service slots with traffic routing %, Azure Deployment Environments, safe deployment practices via Azure DevOps/GitHub Actions gates |
| Harness, Octopus Deploy, GitLab | Commercial/integrated CD with verification |

### Argo Rollouts example (abbreviated)
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: appointments-api }
spec:
  replicas: 10
  strategy:
    canary:
      canaryService: appointments-canary
      stableService: appointments-stable
      trafficRouting:
        istio: { virtualService: { name: appointments-vs, routes: [primary] } }
      analysis:
        templates: [{ templateName: success-rate-and-latency }]
        startingStep: 1
      steps:
        - setWeight: 5
        - pause: { duration: 10m }
        - setWeight: 25
        - pause: { duration: 15m }
        - setWeight: 50
        - pause: { duration: 15m }
        - setWeight: 100
  template: { spec: { containers: [{ name: api, image: registry/appointments@sha256:… }] } }
```

---

## 10. Feature Flags (Feature Toggles)

A **feature flag** changes system behavior at runtime **without deploying** new code.

### Flag types (Pete Hodgson's taxonomy)
| Type | Purpose | Lifetime | Dynamism |
|---|---|---|---|
| **Release toggle** | Hide incomplete/unreleased features (trunk-based development, dark launches) | Short (days–weeks) — remove after launch | Changes per release |
| **Experiment toggle** | A/B tests, multivariate experiments | Short–medium | Per user/request |
| **Ops toggle / kill switch** | Disable expensive or risky functionality during incidents; degrade gracefully | Some long-lived | Changed quickly by operators |
| **Permission toggle** | Entitlements: premium features, beta programs, per-tenant features | Long-lived | Per user/tenant |
| Migration toggle | Switch reads/writes between old and new systems during migrations | Medium | Gradual |

### Targeting & rollout
- Percentage rollouts with **consistent hashing** of user/tenant ID (same user always gets the same variant).
- Rules: tenant, region, user segment, app version, device, internal employees, beta list.
- Progressive exposure: internal → 1% → 10% → 50% → 100%.
- **Instant rollback**: flip the flag off (seconds), no redeploy.

### Architecture
```
Flag management service (UI/API, audit log, approvals)
   │ streaming updates / polling
   ▼
SDK in each service (in-memory rule cache) ── evaluates locally per request (µs, no network call)
   │ fallback defaults if service unavailable
   ▼
Evaluation events → analytics/experimentation, flag usage tracking
```
| Design concern | Guidance |
|---|---|
| **Local evaluation** | SDKs cache rules and evaluate in-process → no latency/availability dependency per request |
| Safe defaults | Code must define the default when the flag service is unreachable (usually "off" for new features, "on" for kill switches protecting stability) |
| Consistency across services | Same user should see a coherent experience → evaluate once at the edge and propagate (headers/baggage), or use the same targeting key everywhere |
| Client-side flags | Evaluate server-side when possible; client-side flag rules can leak unreleased feature info; use client-side SDKs with pre-evaluated values |
| Auditability | Who changed which flag when — essential for incident analysis and compliance |
| Change process | Flag changes in production are **production changes** → approvals for sensitive flags, staged percentage changes, monitoring |
| Observability | Include flag state in traces/logs (e.g., `feature_flag.key` / variant attributes per OTel semantic conventions) → correlate errors with flag changes |

### Standards & tools
| Tool | Notes |
|---|---|
| **OpenFeature** (CNCF) | Vendor-neutral flag evaluation API/SDKs (including .NET); swap providers without code changes |
| LaunchDarkly, Split (Harness), Statsig, Optimizely | Commercial platforms with experimentation |
| **Unleash**, Flagsmith, GrowthBook, flagd | Open-source options |
| **Azure App Configuration** feature management + `Microsoft.FeatureManagement` (.NET) | Feature filters (percentage, time window, targeting), variants |
| AWS AppConfig | Feature flags with validators and gradual deployment strategies, CloudWatch alarm rollback |

### Flag debt (the cost)
| Problem | Mitigation |
|---|---|
| Stale flags accumulate → complex code paths, untested combinations | Every release flag gets an owner and expiry date; dashboards of flag age; remove after full rollout |
| Combinatorial explosion | Keep flags independent and few; test main combinations (all-on/all-off + current prod config) |
| Dead code reactivation (Knight Capital) | Delete code and flags together; never reuse flag names |
| Flag service outage | Local caching, defaults, SDK resilience |
| Flags in performance-critical paths | Local evaluation, avoid heavy rule sets |

### Feature flags vs deployment strategies
| | Canary deployment | Feature flag rollout |
|---|---|---|
| Unit of change | **Binary/version** | **Feature/behavior** within a version |
| Rollback | Shift traffic to old version | Flip flag (faster, no infra change) |
| Catches | Crashes, performance regressions, config errors in the new build | Feature-level problems, user experience, business metrics |
| Use together | Canary every deploy for technical safety; flags for releasing features progressively and experiments |

---

## 11. Database & Schema Changes

Schema changes are the hardest part of zero-downtime deployments: during rolling/canary/blue-green deploys, **old and new code run at the same time against the same database**.

### Expand / contract (parallel change)
```
Goal: rename column `name` → `full_name`

1. EXPAND (backward-compatible migration)
   - Add column full_name (nullable); keep name
2. DEPLOY code v2: write both name and full_name; read full_name with fallback to name
3. BACKFILL: copy name → full_name in batches (throttled, resumable)
4. DEPLOY code v3: read and write only full_name
5. CONTRACT (after all old versions are gone and rollback window passes)
   - Drop column name
```
Each step is independently deployable and reversible; never combine a breaking schema change with the code that depends on it.

### Rules for compatible migrations
| Safe (additive) | Unsafe without expand/contract |
|---|---|
| Add nullable column / column with default (check engine behavior for large tables) | Rename/drop columns or tables |
| Add table | Change column type |
| Add index **concurrently/online** | Add NOT NULL without default on populated tables |
| Add optional fields to messages/APIs | Change semantics of existing fields |

### Online schema change tools & techniques
| Technique | Notes |
|---|---|
| PostgreSQL | `CREATE INDEX CONCURRENTLY`, `ADD COLUMN` with constant default is fast (Postgres 11+), add constraints `NOT VALID` then `VALIDATE`; set **`lock_timeout`** to avoid blocking queues behind DDL locks |
| MySQL | Online DDL (`ALGORITHM=INPLACE/INSTANT`), **gh-ost**, **pt-online-schema-change** for large tables |
| SQL Server | Online index operations, resumable index builds |
| Vitess / PlanetScale | Online DDL workflows |
| Large backfills | Batched updates with throttling (replication lag aware), idempotent and resumable |

### Running migrations
| Approach | Notes |
|---|---|
| **Separate migration step in the pipeline** (before deploying code that needs it) | Clear ordering, single execution, visible failures — preferred |
| Kubernetes Job / init container (single run with locking) | Ensure only one instance runs migrations |
| App runs migrations on startup | Simple but risky with many replicas (races), slow startups, permissions (app shouldn't need DDL rights) |
| Tools | EF Core migrations (generate idempotent scripts / **migration bundles**), Flyway, Liquibase, DbUp, Atlas, Alembic |

### Rollback & data
- Code rollback is easy; **data rollback isn't**. Design migrations to be forward-compatible so old code still works after the migration (that's what makes code rollback safe).
- Destructive steps (drop) happen last, after a waiting period.
- Backups/PITR before risky migrations; test migrations on production-sized copies (anonymized).

### Other compatibility surfaces during mixed-version deploys
| Surface | Guidance |
|---|---|
| APIs | Additive changes; version breaking changes; consumers tolerant of unknown fields |
| **Messages/events** | Schema registry compatibility (backward/forward); new consumers deployed before producers emit new fields |
| Caches | Version cache keys or serialization formats (`v2:user:42`) |
| Sessions/cookies | Both versions must read each other's session data |
| Configuration | New config keys optional with defaults |

---

## 12. Configuration Changes Are Deployments

Many outages come from configuration, not code: feature flags, routing rules, WAF rules, DNS, certificates, IAM policies, firewall rules, rate limits, ML models, content updates.

| Practice | Detail |
|---|---|
| **Config as code** | Version-controlled, reviewed, tested (GitOps) |
| **Validation** | Schema validation, size limits, semantic checks before rollout (reject generated files that are unexpectedly large or malformed) |
| **Staged rollout** | Same canary/wave approach as code (AWS AppConfig deployment strategies, Azure App Configuration snapshots, staged flag rollouts) |
| Fail-safe consumers | Systems receiving bad config should keep last known good config instead of crashing |
| Fast rollback | Revert to previous config version instantly |
| Audit | Who changed what, when, why |
| Separate dynamic config from secrets | Secrets in vaults; config in config services |

---

## 13. Rollback vs Roll Forward

| | Rollback | Roll forward (fix forward) |
|---|---|---|
| Action | Revert to the previous known-good version/config/flag | Deploy a new fix |
| Speed | Fast when automated (seconds–minutes) | Depends on diagnosis + pipeline speed |
| Risk | Low if changes are backward compatible; **can't undo data migrations or external side effects** | New change under pressure may introduce new bugs |
| Default | **Rollback first to mitigate**, then fix forward calmly | When rollback isn't possible (irreversible migrations, security fixes, external dependencies changed) |

**Prerequisites for reliable rollback:** immutable artifacts, previous version retained/deployable, backward-compatible schemas, automated rollback triggers, practiced rollbacks (game days), flags as the fastest rollback for features.

### Automated rollback triggers
- Canary analysis failure.
- SLO burn-rate alert during or shortly after a deployment.
- Health checks failing / crash loops / progress deadline exceeded.
- Error signature spikes.

---

## 14. Platform Specifics

### Kubernetes
| Concern | Mechanism |
|---|---|
| Rolling updates | Deployment `strategy.rollingUpdate` (`maxSurge`, `maxUnavailable`) |
| Health gating | Readiness probes, startup probes, `minReadySeconds`, `progressDeadlineSeconds` |
| Graceful shutdown | preStop hook sleep, `terminationGracePeriodSeconds`, app handles SIGTERM (drain) |
| Availability during node maintenance | PodDisruptionBudgets |
| Progressive delivery | Argo Rollouts / Flagger with mesh or ingress traffic splitting |
| Packaging | Helm charts, Kustomize overlays |
| Rollback | `kubectl rollout undo` (but in GitOps, revert the Git commit instead) |
| Images | Pin by digest; signed images verified by admission policies |

### Serverless & PaaS
| Platform | Release mechanisms |
|---|---|
| **AWS Lambda** | Immutable **versions** + **aliases** with weighted routing (e.g., 10% to new version); CodeDeploy canary/linear (`Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`) with CloudWatch alarm rollback; SAM/CDK support |
| AWS ECS | Rolling, blue/green via CodeDeploy, deployment circuit breaker with automatic rollback |
| **Azure App Service** | **Deployment slots** (staging → swap with warm-up; swap back to roll back), traffic routing % to slots |
| **Azure Container Apps** | Revisions with traffic weights (multiple revision mode), labels for testing |
| Azure Functions | Slots (on supported plans) |
| Google Cloud Run | Revisions with traffic splitting and tags |

### Mobile & desktop clients
| Challenge | Practice |
|---|---|
| Can't roll back installed apps | Server-driven behavior via feature flags/remote config; kill switches |
| Store review delays | Plan releases; expedited reviews for critical fixes |
| Many versions in the wild | **APIs must support old app versions** for months; version-aware APIs; minimum supported version + forced upgrade prompts |
| Gradual release | App Store **phased release** (7-day), Google Play **staged rollouts** (% of users) with halt option |
| Monitoring | Crash reporting (Crashlytics, Sentry, App Center successors), RUM per app version |

### Web frontends
- Immutable, fingerprinted assets on a CDN; atomic switch of the HTML/manifest.
- Keep old asset versions available (users on old pages load old chunks).
- Feature flags and canary by cookie/header; preview deployments per PR.

---

## 15. GitOps & Infrastructure as Code

### Infrastructure as Code (IaC)
| Tool | Notes |
|---|---|
| **Terraform / OpenTofu** | Multi-cloud declarative; state management; plan/apply |
| **Bicep / ARM** | Azure-native declarative |
| AWS CDK / CloudFormation | AWS-native |
| **Pulumi** | IaC in general-purpose languages (incl. C#) |
| Crossplane | Kubernetes-native control plane for cloud resources |
Practices: modules, code review of `plan` output, policy-as-code (OPA/Conftest, Sentinel, Azure Policy, Checkov), drift detection, separate state per environment, least-privilege deploy identities.

### GitOps
**Git is the source of truth for desired state; an in-cluster agent continuously reconciles the actual state to match.**
```
Developer PR → merge to env repo/folder (e.g., image digest bump by CI)
     → Argo CD / Flux detects change → applies to cluster → continuously reconciles drift
Rollback = git revert
```
| Benefits | Considerations |
|---|---|
| Audit trail (Git history), easy rollback, drift correction, pull-based (cluster pulls; CI doesn't need cluster credentials) | Secrets handling (External Secrets/SOPS), repo structure (app vs env repos), promotion workflows (Kargo, Argo CD ApplicationSets), multi-cluster management |

### Environment promotion patterns
- **Folder/branch per environment** in a config repo with automated PRs bumping image digests (Renovate/Image Updater/Kargo).
- Promotion gated by tests and analysis in the previous environment.
- Same artifacts and manifests; environment-specific overlays only (Kustomize/Helm values).

---

## 16. Pipeline Security & Compliance

### Securing the pipeline (it can deploy to production — it's a prime target)
| Control | Detail |
|---|---|
| **OIDC federation** to clouds | No long-lived cloud credentials in CI (GitHub Actions → Azure/AWS/GCP federated credentials) |
| Least-privilege deploy identities | Per environment; production deploy identity separate |
| Protected branches & environments | Required reviews; environment protection rules (required reviewers for prod) |
| Pin third-party actions/plugins | By commit SHA; review updates; restrict allowed actions |
| Isolated, ephemeral runners | No secrets persisted; separate runners for untrusted PRs (forks) |
| Secret scanning & masking | Prevent leaks in logs |
| **Supply chain integrity** | SBOMs, signed artifacts (cosign/Notation), SLSA provenance attestations, verify at deploy (admission controllers) |
| Dependency hygiene | Automated updates (Dependabot/Renovate), vulnerability gates with risk-based thresholds |

### Compliance in regulated environments (healthcare, finance)
| Requirement | Automated approach |
|---|---|
| **Change management / approvals** | PR reviews + environment approvals recorded automatically; link changes to tickets |
| Separation of duties | Author ≠ approver; automated pipeline (not humans) performs deployments |
| Audit trail | Immutable logs of who approved/deployed what, when, with which artifact digest and test evidence |
| Validated environments | IaC-defined, reproducible; documented test evidence per release (relevant for regulated medical software) |
| Data protection | No production PHI in lower environments; synthetic/anonymized data |
| Release notes & traceability | Generated from commits/PRs; requirement ↔ test ↔ release traceability |
"Compliance as code" turns audits into queries over pipeline records instead of manual change-board meetings.

---

## 17. Organizational Practices

| Practice | Why |
|---|---|
| **Small batches** | Easier review, testing, diagnosis, rollback |
| You build it, you run it | Teams own deployments, alerts and on-call for their services |
| Deployment windows & freezes | Avoid high-risk periods (peak sales, holidays, open enrollment for health insurance); emergency process for fixes |
| Release trains | Fixed cadence for coordinated releases (mobile apps, large orgs) |
| Change calendars & announcements | Awareness across teams for risky changes |
| Post-deployment verification | Smoke tests, synthetic checks, dashboards with deploy markers |
| **Blameless postmortems** on failed changes | Improve pipeline guardrails (add tests, checks, analysis) |
| Platform engineering / internal developer platform | Golden paths: templates with CI/CD, observability, security baked in (Backstage, Azure Deployment Environments) |
| Measure DORA metrics | Track improvement objectively |

---

## 18. Worked Example: Releasing a New Appointment-Booking Flow (Healthcare SaaS on AKS)

```
Code & CI
  - Trunk-based development; new flow behind release flag `booking-v2` (OpenFeature + Azure App Configuration)
  - PR checks: build (.NET), unit + Testcontainers integration tests, Pact contract tests with
    Scheduling/Notifications services, SAST, secret scanning, dependency scan
  - Merge queue → build container image once (digest), SBOM, cosign signature, SLSA provenance
  - GitHub Actions authenticates to Azure via OIDC (no stored secrets)

Database
  - Expand migration (new table + nullable columns) as a separate pipeline step via EF Core migration bundle;
    lock_timeout set; index created concurrently
  - Backfill job (throttled, resumable); contract migration scheduled two releases later

Deployment (GitOps with Argo CD + Argo Rollouts + Istio)
  - CI opens PR bumping image digest in the env config repo → staging auto-sync → automated E2E smoke +
    synthetic journeys (synthetic patients, no PHI)
  - Production wave 1: canary cell in India region: 5% → 25% → 50% → 100% with AnalysisTemplates
    (5xx rate, p99 latency, booking success rate, SLO burn) and 15-minute bakes; auto-rollback on failure
  - Waves 2–3: EU then US cells after 24 h bake; regulated large-hospital tenants last

Release
  - Flag rollout: internal staff tenant → pilot clinics (opt-in) → 10% of tenants → 100%
  - Kill switch: `booking-v2` off reverts to the old flow instantly
  - Experiment: measure booking completion vs old flow

Compliance & cleanup
  - Approvals, artifact digests, test evidence and flag changes recorded automatically for audit
  - Flag `booking-v2` removed (code + config) within two weeks of 100%; old flow code deleted
```

---

## 19. Interview Usage

### Phrases to have ready
- "I'd separate deploy from release: deploy continuously, release with feature flags, and turn features off without redeploying."
- "Build once, promote the same immutable artifact by digest through environments; only configuration differs."
- "Canary releases limit blast radius: send a few percent of traffic to the new version, compare against a baseline on error rate, latency and business metrics, then promote or roll back automatically."
- "Blue/green gives instant switch and rollback at the cost of duplicate capacity, and the shared database must work with both versions."
- "Across regions I deploy in waves with bake times, one cell or region at a time, never everywhere at once."
- "Schema changes follow expand and contract, so old and new code both work during the rollout and rollback stays safe."
- "Configuration and feature flag changes are production changes: validated, staged, audited and reversible."
- "My default during an incident is roll back first, then fix forward."
- "Feature flags need owners and expiry dates; stale flags are technical debt and a risk."
- "I'd track DORA metrics: deployment frequency, lead time, change failure rate and time to restore."

---

## 20. Practice Questions (with short answers)

**Q1. Continuous delivery vs continuous deployment?**
Continuous delivery keeps every change releasable with a manual decision to deploy to production; continuous deployment automatically deploys every change that passes the pipeline.

**Q2. Blue/green vs canary?**
Blue/green runs two full environments and switches all traffic at once (instant rollback, double cost, full exposure at switch). Canary shifts a small, growing percentage of traffic with metric analysis (smaller blast radius, needs traffic splitting and observability).

**Q3. What's the risk of rolling updates?**
Old and new versions serve traffic simultaneously (compatibility required), the traffic split isn't controllable, and a bad version may roll to the whole fleet before problems are detected.

**Q4. How do you decide whether a canary is healthy?**
Compare canary against a baseline on error rate, latency percentiles, saturation, business KPIs and new error signatures over a sufficient bake time, using thresholds or statistical tests; roll back automatically on failure.

**Q5. How do you deploy a breaking database change with zero downtime?**
Expand/contract: add new structures compatibly, deploy code that writes both and reads new with fallback, backfill, switch reads/writes to new, then remove old structures after the rollback window.

**Q6. Why "build once, deploy many"?**
The exact tested artifact reaches production (no rebuild drift), promotions are fast, and rollback means redeploying a known previous digest.

**Q7. What are the types of feature flags?**
Release (hide unfinished features), experiment (A/B tests), ops/kill switches (disable risky functionality), permission (entitlements per user/tenant), migration toggles.

**Q8. What are the dangers of feature flags?**
Flag debt and stale code paths, untested combinations, dependency on the flag service, inconsistent experiences across services, and accidental reactivation of dead code. Mitigate with ownership, expiry, cleanup, local evaluation and defaults.

**Q9. Rollback or roll forward during an incident?**
Roll back first to restore service quickly when changes are backward compatible; roll forward when rollback is impossible (irreversible data changes, security fixes) or the fix is trivial and fast.

**Q10. How would you deploy to 20 regions safely?**
Waves: canary in a low-traffic region/cell, bake with automated analysis, then progressively larger waves with bake times; halt and roll back automatically on SLO burn; never deploy all regions simultaneously.

**Q11. How do you release mobile app changes safely?**
Phased/staged store rollouts, server-controlled feature flags and kill switches, backward-compatible APIs supporting older app versions, minimum version enforcement, crash monitoring per version.

**Q12. What is GitOps?**
Desired state lives in Git; an agent (Argo CD/Flux) continuously reconciles clusters to it. Changes via PRs, rollback via git revert, automatic drift correction, pull-based deployment credentials.

**Q13. How do you secure a CI/CD pipeline?**
OIDC federation instead of stored cloud keys, least-privilege environment-specific identities, protected branches and environment approvals, pinned dependencies/actions, ephemeral runners, secret scanning, signed artifacts with SBOMs and provenance verified at deploy.

**Q14. How do you handle releases in a regulated healthcare environment?**
Continuous delivery with automated approvals evidence: PR reviews, environment approvals, separation of duties, immutable audit trail linking artifacts to tests and tickets, validated IaC environments, no PHI in lower environments.

**Q15. What do DORA metrics measure?**
Throughput (deployment frequency, lead time for changes) and stability (change failure rate, time to restore service).

**Q16. Why treat configuration changes like code deployments?**
Config changes cause many major outages and propagate instantly; they need validation, review, staged rollout, monitoring, fast rollback and audit just like code.

---

## 21. One-Page Cheat Sheet

```
Most incidents = changes → small, observable, gradual, reversible changes
Deploy (code running) ≠ release (users see it); decouple with flags, dark launches, routing
DORA: deployment frequency, lead time, change failure rate, time to restore (throughput + stability together)
Source control: trunk-based + short-lived branches + flags; merge queues; monorepo needs affected builds/caching
CI: fast (<10 min), build → static analysis/SAST/SCA/secrets → unit → integration (Testcontainers) → contract tests
    → package once (digest) + SBOM + signature + provenance; fix flaky tests; stop the line
Environments: build once, promote same artifact; config differs; ephemeral PR environments; staging parity via IaC;
              no production PHI below prod
Continuous delivery (manual prod decision) vs continuous deployment (automatic)
Strategies: recreate (downtime) | rolling (maxSurge/maxUnavailable, mixed versions) |
            blue/green (instant switch/rollback, 2× cost, shared DB compatibility) |
            canary (small % → growing, metric analysis) | shadow/mirroring (no user impact, stub side effects) |
            A/B (business metrics) | rings/waves/cells with bake times (never all regions at once)
Progressive delivery: canary vs baseline, error/latency/saturation/KPIs/SLO burn, bake time, auto-rollback;
                      Argo Rollouts, Flagger, Spinnaker/Kayenta, CodeDeploy, Container Apps revisions, slots
Feature flags: release, experiment, ops/kill switch, permission, migration; consistent hashing per user/tenant;
               local evaluation + safe defaults; audit; OpenFeature; App Configuration/AppConfig/LaunchDarkly/Unleash;
               flag debt → owners + expiry + cleanup; never reuse flags (Knight Capital)
Schema changes: expand → dual write → backfill → switch → contract; online DDL (CONCURRENTLY, gh-ost), lock_timeout;
                migrations as separate pipeline step (EF bundles, Flyway, Liquibase); compatible messages/caches/sessions
Config = deployments: config as code, validation & size limits, staged rollout, last-known-good fallback, audit
Rollback first, fix forward later; prerequisites: immutable artifacts, compatible schemas, automation, practice
Platforms: K8s (probes, preStop, PDBs, digests), Lambda aliases + CodeDeploy, App Service slots, Container Apps
           revisions, mobile phased rollouts + remote flags + old API support, CDN atomic frontend switches
GitOps: Git = desired state, Argo CD/Flux reconcile, revert to roll back; IaC (Terraform, Bicep, Pulumi) + policy as code
Pipeline security: OIDC federation, least privilege, environment approvals, pinned actions, ephemeral runners,
                   SBOM + signing + SLSA provenance verified at admission
Compliance: automated approvals evidence, separation of duties, audit trail, validated environments
```

---

### Suggested next topics (in order)
1. Multi-region & disaster recovery architecture (RPO/RTO, active-active, cells)
2. NoSQL data modeling (DynamoDB/Cosmos DB/Cassandra access-pattern design)
3. Search systems (inverted indexes, relevance, Elasticsearch/OpenSearch architecture)
4. Capacity planning & back-of-the-envelope estimation
5. Classic system design walkthroughs (URL shortener, chat, news feed, payments, healthcare scheduling)
