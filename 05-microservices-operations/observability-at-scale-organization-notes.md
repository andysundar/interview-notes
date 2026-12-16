# Implementing Observability for a Large Organization — Platform, Standards, Governance & Rollout

> Goal: go beyond "add OpenTelemetry to a service" and design an **observability program** for an organization with many teams, hundreds of services, multiple clouds/regions and regulated data — covering operating model, standards, instrumentation strategy, pipeline architecture, cost governance, SLO and alerting programs, security, vendor strategy, migration and a phased rollout plan.
>
> Progression: **Why Observability Fails at Scale → Goals & Principles → Operating Model (platform team, federation) → Standards (semantic conventions, resource attributes, naming, service catalog) → Instrumentation Strategy (golden paths, auto vs manual, SDK distributions) → Telemetry Pipeline Architecture (agents, gateways, buffering, multi-region, multi-tenant) → Backend Strategy (build vs buy, single vs multi-backend) → Cost Governance (budgets, cardinality, sampling, retention, showback) → SLO Program → Alerting & On-Call Standards → Incident Management Integration → Dashboards & Developer Experience → Security, Privacy & Compliance → Migrating from Legacy/Vendor Tooling → Maturity Model & KPIs → Phased Rollout Plan → Pitfalls → Interview Q&A**
>
> Related notes: `observability-system-design-notes.md` (signals, OpenTelemetry, SLO fundamentals), `deployment-release-engineering-notes.md` (deploy markers, progressive delivery), `resilience-patterns-system-design-notes.md`, `multi-region-disaster-recovery-notes.md`.

---

## 1. Why Observability Fails at Scale

| Symptom | Root cause |
|---|---|
| Every team uses different tools, dashboards and attribute names | No standards or platform; organic growth |
| Traces break at service boundaries | Inconsistent context propagation (some services on vendor agents, some on OTel, legacy B3 headers, queues not instrumented) |
| Telemetry bill grows faster than infrastructure | Unbounded cardinality, verbose logs, 100% trace retention, duplicate collection, no ownership of cost |
| Alert fatigue; incidents found by customers | Cause-based alerts, no SLOs, noisy thresholds per team |
| Slow incident response across teams | No service catalog/ownership, no shared views of dependencies |
| Sensitive data leaks into logs | No redaction standards or pipeline controls |
| Vendor lock-in | Proprietary agents and SDKs embedded in code |
| "Observability" equals dashboards nobody looks at | No workflows (SLOs, on-call, postmortems) connected to telemetry |

**Observability at scale is a socio-technical program**: platform + standards + governance + culture, not a tool purchase.

---

## 2. Goals & Principles

### Program goals (examples)
- Detect user-impacting issues before customers report them (SLO-based alerting).
- Reduce MTTD/MTTR with correlated telemetry and clear ownership.
- Make every service observable by default (golden paths).
- Control telemetry cost (predictable, attributable, optimized).
- Vendor neutrality and portability (OpenTelemetry).
- Compliance: no PII/PHI leakage, audited access, data residency.

### Principles
| Principle | Meaning |
|---|---|
| **OpenTelemetry as the standard** | One instrumentation API/SDK and wire protocol (OTLP); backends are replaceable |
| **Paved road, not mandates only** | Make the right thing the easy thing (templates, libraries, auto-instrumentation) |
| **Standards as code** | Semantic conventions, required attributes, naming rules enforced in CI and pipelines |
| **Central pipeline control** | Sampling, redaction, routing and enrichment in Collector gateways — not in each service |
| **Ownership** | Every service, dashboard, alert and SLO has an owning team (service catalog) |
| **Cost is a first-class metric** | Budgets, showback/chargeback, cardinality limits |
| **User-centric reliability** | SLOs drive alerting and prioritization |
| Secure by default | Redaction at source and in pipeline; RBAC; residency |

---

## 3. Operating Model

### Roles
| Role | Responsibilities |
|---|---|
| **Observability platform team** | Run the pipeline and backends (or vendor integration), SDK distributions, Collector configs, standards, onboarding, cost management, tooling, training |
| **Service/product teams** | Instrument their services (with golden paths), define SLOs, own alerts/dashboards/runbooks, respond on-call |
| SRE / reliability leads | SLO program, incident management, postmortems, reliability reviews |
| Security & compliance | Data classification rules, redaction policies, access reviews, audit/SIEM integration |
| FinOps | Cost reporting, budgets, vendor contracts |
| Architecture / guild ("observability champions" per team) | Standards evolution, feedback, adoption help |

### Models
| Model | Description | Pros | Cons |
|---|---|---|---|
| Centralized | Platform team instruments and owns dashboards/alerts for everyone | Consistency | Bottleneck; poor domain knowledge |
| Fully decentralized | Each team picks tools | Autonomy | Fragmentation, cost, broken traces |
| **Federated (recommended)** | Central platform + standards; teams self-serve and own their service telemetry | Scales with consistency | Requires good platform product and governance |

**Treat the observability platform as an internal product**: roadmap, SLAs/SLOs for the platform itself, documentation, office hours, user feedback, adoption metrics.

---

## 4. Standards

### 4.1 Resource attributes (identify the source)
Required on all telemetry:
| Attribute | Example | Why |
|---|---|---|
| `service.name` | `appointments-api` | Primary grouping key — must be unique and stable |
| `service.namespace` | `scheduling` | Domain/bounded context grouping |
| `service.version` | `2.14.0` / git SHA | Correlate with deployments |
| `deployment.environment.name` | `prod`, `staging` | Environment separation |
| `cloud.provider`, `cloud.region`, `cloud.availability_zone` | `azure`, `centralindia` | Regional analysis |
| `k8s.cluster.name`, `k8s.namespace.name`, `k8s.pod.name` | Auto-added by Collector | Infrastructure correlation |
| `team` / `owner` (custom, e.g., `service.owner`) | `team-scheduling` | Routing alerts, cost attribution |
| `tenant.tier` / cell ID (custom, bounded) | `enterprise`, `cell-07` | Multi-tenant analysis without per-tenant cardinality explosions |

### 4.2 Semantic conventions
- Adopt **OpenTelemetry semantic conventions** for HTTP, RPC, database, messaging, exceptions, cloud, FaaS, GenAI, feature flags.
- Pin to specific semconv versions; plan migrations (e.g., HTTP semconv stabilization changed attribute names → use stability opt-in flags during transitions; Collector `transform` processor to map old ↔ new names).
- Custom attributes: organization namespace prefix (e.g., `acme.patient.cohort`), documented in a **telemetry schema registry** (OTel Weaver can define and validate custom conventions).

### 4.3 Naming & design rules
| Item | Rule |
|---|---|
| Span names | Low-cardinality operation names (`GET /appointments/{id}`, `AppointmentService.Book`) — never raw IDs |
| Metric names | Lowercase dot-separated with units (`appointment.booking.duration` in seconds), follow semconv where available |
| Metric attributes | Bounded values only; review new attributes; per-metric cardinality limits |
| Log structure | JSON, required fields (timestamp, severity, service, trace_id, span_id, event name), message templates |
| Event names | Stable, documented (`payment.authorization.failed`) |
| Units | UCUM-style units (`s`, `ms`, `By`, `{request}`) |

### 4.4 Context propagation standard
- **W3C Trace Context + Baggage** everywhere.
- During migration, configure composite propagators (W3C + vendor/B3) at boundaries.
- Messaging: inject/extract trace context in Kafka/Service Bus/SQS message headers; batch consumers use span links.
- Gateways, meshes and proxies must forward or participate in tracing.
- Baggage allow-list (never sensitive data).

### 4.5 Service catalog
- Central catalog (Backstage, Port, OpsLevel, Cortex, or a simple registry) with: service name (= `service.name`), owner team, on-call rotation, tier/criticality, dependencies, SLOs, runbooks, dashboards, repo links.
- Telemetry validation: unknown `service.name` values flagged; orphaned services detected.

---

## 5. Instrumentation Strategy

### Layers of coverage
```
1. Infrastructure & platform metrics (cloud monitor, Kubernetes, nodes, databases) — collected centrally
2. Zero-code coverage: eBPF / service mesh / auto-instrumentation → baseline RED metrics & traces for all services
3. Library instrumentation via golden-path SDK distributions (HTTP, gRPC, DB, messaging, caches)
4. Business/domain instrumentation by teams (custom spans, metrics, events)
5. Frontend/mobile RUM with trace propagation to backends
```

### Golden path / SDK distributions
Provide an **internal OTel distribution or bootstrap package** per language:
| Includes | Benefit |
|---|---|
| Pre-configured exporters (OTLP to local agent), resource detection, propagators, sampling defaults | One line of setup |
| Standard instrumentations enabled (ASP.NET Core, HttpClient, gRPC, EF Core/SqlClient, Kafka/Service Bus, Redis) | Consistent coverage |
| Logging integration (ILogger → OTel logs with trace correlation) | Correlated logs |
| Redaction helpers and attribute allow-lists | Compliance |
| Custom semantic convention constants | Consistent names |
| Health/runtime metrics | Standard dashboards work everywhere |

Example (.NET): a NuGet package `Acme.Observability` with `builder.AddAcmeObservability("appointments-api")` configuring tracing, metrics and logging consistently; templates (`dotnet new acme-service`) include it by default.

### Auto vs manual instrumentation
| Auto (agents, operators, eBPF) | Manual / SDK |
|---|---|
| Fast coverage across hundreds of services, legacy apps | Business context, custom spans, precise attributes |
| Kubernetes OTel Operator injection via annotations | Requires developer effort |
| Limited domain context | Higher value for debugging business flows |
**Strategy:** auto-instrument everything for baseline; require manual instrumentation for critical business flows (tier-0/1 services) as part of the definition of done.

### Special environments
| Environment | Approach |
|---|---|
| Serverless (Lambda, Functions) | Collector extensions/layers, force flush, build-time instrumentation where runtime agents are costly (cold start, Native AOT) |
| Mainframes/legacy | Log-based metrics, gateway-level tracing, eBPF where possible |
| Batch/data pipelines | Job-level spans, data freshness and quality metrics |
| Third-party SaaS | Synthetic monitoring, API call instrumentation at your boundary |
| Mobile/web | RUM SDKs, crash reporting, propagate `traceparent` to APIs |

---

## 6. Telemetry Pipeline Architecture

```
            ┌────────────── Per cluster / host ──────────────┐
Apps ─OTLP─►│ OTel Collector AGENT (DaemonSet / sidecar /    │  enrich (k8s attributes), batch, memory_limiter,
eBPF ──────►│ host agent): logs from files, host metrics,    │  basic filtering, forward
            │ kubelet/cAdvisor, Prometheus scrape            │
            └───────────────────────┬────────────────────────┘
                                    │ OTLP (TLS, auth)
                                    ▼
            ┌──────── Regional COLLECTOR GATEWAY tier (autoscaled) ─────────┐
            │ load-balancing exporter (trace-ID affinity) → tail sampling     │
            │ redaction & PII/PHI scrubbing (OTTL transform), attribute       │
            │ validation, cardinality limiting, spanmetrics/servicegraph,     │
            │ routing by team/tenant/environment/signal, cost tagging         │
            └───────┬──────────────────────────────┬──────────────────────────┘
                    │ (optional buffer: Kafka/Event Hubs for durability & fan-out)
                    ▼                              ▼
        Primary backends (metrics/traces/logs)   Secondary destinations
        per region or central (residency)        (SIEM, data lake archive, security analytics)
```

### Design decisions
| Decision | Guidance |
|---|---|
| Agents + gateways | Agents close to workloads (enrichment, local buffering); gateways for central policy (sampling, redaction, routing) |
| **Buffering** (Kafka/Event Hubs) | Decouple ingestion from backends: absorb backend outages and spikes, replay, fan-out to multiple consumers (observability + SIEM + lake) |
| **Regional pipelines** | Keep telemetry in-region for residency and egress cost; global query federation if needed |
| Multi-tenancy in the pipeline | Tenant/team identification (resource attributes or headers), per-team quotas/rate limits, routing to team-specific backends or indexes |
| Scaling gateways | Horizontal autoscaling on queue size/CPU; persistent queues; separate pipelines per signal (logs often largest) |
| Configuration management | Collector configs as code (GitOps), OpAMP for remote management of agent fleets, staged rollout of config changes |
| Reliability | Health checks, self-telemetry of collectors, alert on dropped spans/logs, backpressure handling, apps never blocked by telemetry |
| Security | mTLS/auth between agents and gateways, private endpoints to backends, secrets in vaults |

### Data flows per signal (typical)
| Signal | Path |
|---|---|
| Metrics | SDK/Prometheus scrape → agent → gateway → Prometheus-compatible backend (Mimir/Thanos/managed) or vendor |
| Traces | SDK → agent → gateway (tail sampling) → trace backend; spanmetrics → metrics backend |
| Logs | stdout/files → agent (filelog receiver) or OTLP logs → gateway (parse, redact, sample) → log backend + archive |
| Profiles | Continuous profiler agents → profiling backend |
| Security-relevant logs | Copy to SIEM (Sentinel/Splunk) via routing |

---

## 7. Backend Strategy

### Build vs buy
| Option | Pros | Cons |
|---|---|---|
| **Commercial SaaS** (Datadog, New Relic, Dynatrace, Honeycomb, Splunk, Elastic Cloud, Grafana Cloud, Chronosphere) | Fast time to value, rich UX, less ops | Cost at scale (per host/GB/span/series), data residency limits, lock-in if proprietary agents used |
| **Self-hosted OSS** (Grafana LGTM: Mimir, Loki, Tempo, Pyroscope; Prometheus/Thanos; Jaeger; OpenSearch; ClickHouse-based stacks like SigNoz) | Cost control at scale, data control/residency, flexibility | Significant engineering and on-call burden; scaling expertise needed |
| **Cloud-native** (Azure Monitor/Application Insights + managed Prometheus/Grafana; CloudWatch/X-Ray/Managed Prometheus; Google Cloud Observability) | Integrated with cloud services, compliance features, simpler procurement | Multi-cloud gaps, query/UX limits, cost model specifics |
| **Hybrid** | Use best fit per signal/use case (e.g., metrics self-hosted, traces SaaS, logs to cloud log analytics + cheap archive) | Integration complexity; multiple UIs |

**OpenTelemetry + Collector** keeps this decision reversible: instrumentation stays the same while routing changes.

### Evaluation criteria
- Query capabilities (high-cardinality exploration, trace search, correlation across signals, exemplars).
- Scale limits and performance at your volume.
- Pricing model predictability; cost at 2–3× growth.
- Data residency regions, compliance certifications (HIPAA BAA, SOC 2, ISO 27001).
- OTel-native ingestion (OTLP) and semantic convention support.
- RBAC, SSO, audit logs, multi-tenancy (team isolation).
- SLO and alerting features, incident tool integrations.
- APIs for dashboards/alerts as code (Terraform providers).

---

## 8. Cost Governance

### Cost drivers
| Driver | Typical culprit |
|---|---|
| Metric series count | High-cardinality labels (user IDs, URLs, pod names in long-retention metrics) |
| Log volume | Debug logs in prod, verbose request/response logging, duplicate shipping |
| Trace volume | 100% sampling of high-traffic services, health-check spans |
| Retention | Long hot retention for everything |
| Per-host pricing | Many small nodes/containers |
| Duplicate tools | Multiple agents collecting the same data for different vendors |

### Controls
| Control | Implementation |
|---|---|
| **Budgets per team/service** | Ingest quotas (GB/day logs, active series, spans/s); alerts at 80%; showback dashboards |
| **Showback/chargeback** | Attribute cost via `service.owner`/team attributes; monthly reports to engineering leads |
| **Cardinality limits** | Collector processors to drop/aggregate high-cardinality attributes; backend per-tenant series limits; CI linting of metric definitions |
| **Sampling policies** | Org-wide defaults: tail sampling keeps 100% errors + slow traces + X% baseline; per-service overrides through config |
| **Log policies** | INFO default in prod; sample successful request logs; drop health checks; structured logs only; convert high-volume logs to metrics |
| **Retention tiers** | Hot (searchable) 7–30 days; warm/cold archive (object storage) for compliance; downsample metrics for long-term trends |
| Drop low-value telemetry | Health/readiness probes, noisy library debug spans, duplicate metrics |
| Review new telemetry | "Telemetry design review" for new services (what signals, cardinality estimate, retention) |
| Vendor contract strategy | Commit discounts, negotiate based on forecast; avoid per-host traps with containers |

### Measuring value
- Cost per service vs incidents detected/resolved, MTTR improvements.
- Telemetry usage analytics: which dashboards/queries/alerts are used; delete unused ones.

---

## 9. SLO Program

### Rollout
```
1. Identify critical user journeys (CUJs) per product: login, search, checkout, book appointment, view lab results
2. Define SLIs measured near users (gateway/LB metrics, RUM, synthetics): availability, latency thresholds, freshness
3. Set initial SLOs from historical performance + business expectations; start achievable, tighten later
4. Implement SLOs as code (OpenSLO/Sloth/Pyrra/vendor Terraform) with standard burn-rate alerts
5. Error budget policy agreed with product leadership (release slowdowns/freezes when exhausted)
6. Review SLOs monthly/quarterly; report reliability to leadership
```

### Governance
| Element | Practice |
|---|---|
| Tiering | Tier-0/1 services must have SLOs and burn-rate alerts before production launch (production readiness review) |
| Dependency SLOs | Platform services (identity, gateway, databases, messaging) publish SLOs consumers rely on |
| Reporting | Org-wide SLO dashboard; error budget burn trends; top budget consumers |
| Decision-making | Error budgets inform roadmap prioritization (reliability work vs features) |
| Avoid vanity SLOs | SLOs must reflect user experience and be actionable |

---

## 10. Alerting & On-Call Standards

| Standard | Detail |
|---|---|
| **Page only on user impact** | SLO burn-rate alerts (multi-window) for paging; cause-based signals as tickets |
| Every alert has: owner, severity, runbook link, dashboard link, description of impact | Alert templates enforce this (alerts as code) |
| Routing | Via service catalog ownership to the right on-call rotation (PagerDuty/Opsgenie/incident.io/Azure Monitor action groups) |
| Deduplication & grouping | Alertmanager-style grouping by service/incident; inhibition of downstream alerts during upstream outages |
| **Alert quality reviews** | Monthly review: alerts fired, actionable %, false positives, noisy alerts removed/tuned |
| On-call health | Pages per shift budget (e.g., < 2 actionable pages per 12-hour shift), sleep-hour pages tracked, compensation/rotation fairness |
| Maintenance windows | Silences tied to change records |
| Synthetic & external monitoring | Independent of the main observability stack for "is it down?" detection |

---

## 11. Incident Management Integration

| Capability | Implementation |
|---|---|
| Declare incident from alert | ChatOps (Slack/Teams) bots create incident channels, pull dashboards, page owners |
| Shared context | Service map/dependency graph, recent deploys and flag changes (deploy markers from CI/CD, feature flag audit events), ongoing incidents in dependencies |
| Roles & severities | Org-wide definitions; incident commander training |
| Status communication | Status pages, stakeholder updates |
| Postmortems | Blameless template with timeline (auto-generated from telemetry/chat), SLO impact, action items tracked to completion |
| Learning loop | Trends across postmortems (top causes: changes, dependencies, capacity) → platform improvements (better canary analysis, guardrails) |

---

## 12. Dashboards & Developer Experience

| Practice | Detail |
|---|---|
| **Standard dashboards generated automatically** | Every service gets RED + runtime + dependency dashboards from semantic conventions (no manual building) |
| Dashboards as code | Grafana (Jsonnet/Grafonnet, Terraform), vendor Terraform providers; reviewed in PRs |
| Hierarchy | Executive/business → product journey SLOs → service → dependency → infrastructure |
| Deploy & flag annotations | Automatic markers from CI/CD and feature flag systems |
| Service maps | From traces (servicegraph connector) |
| **Correlation UX** | Metric → exemplar trace → logs for trace → profile; one-click links |
| Local development | .NET Aspire dashboard / local OTel Collector + Jaeger so developers see telemetry before production |
| Documentation & training | Instrumentation guides, query cookbooks, "observability 101" onboarding, office hours |
| Templates | Service templates include instrumentation, SLO definitions and alert templates |

---

## 13. Security, Privacy & Compliance

| Area | Controls |
|---|---|
| **Data classification for telemetry** | Define what may appear in telemetry: no secrets, no credentials, no PHI/PII by default; IDs pseudonymized |
| Redaction in depth | At source (SDK allow-lists, instrumentation options to disable SQL parameter/body capture) **and** in gateways (OTTL rules, regex detectors, hashing) **and** backend-side scanning |
| Access control | SSO + RBAC per team/environment; restricted access to logs from sensitive services; audit logs of access |
| Residency | Regional pipelines/backends; no cross-border telemetry for regulated tenants |
| Retention | Per data class and regulation; deletion workflows |
| Audit vs debug separation | Audit logs (who accessed patient records) in a separate immutable pipeline → SIEM/compliance store, never sampled |
| Vendor compliance | BAAs, DPAs, certifications, sub-processor reviews |
| Incident response | Process for "sensitive data found in logs": purge, rotate secrets, fix source |

---

## 14. Migrating from Legacy or Vendor-Specific Tooling

Many organizations start with proprietary agents (e.g., Datadog, New Relic, AppDynamics, X-Ray SDKs) or homegrown logging. A typical migration to OpenTelemetry:

```
Phase 0: Inventory   → services, languages, agents, dashboards, alerts, monitors, SLOs, integrations, costs
Phase 1: Foundation  → OTel Collector agent/gateway tier, standards, SDK distributions, propagators (W3C + legacy)
Phase 2: Dual-ship   → instrument with OTel; Collector exports to BOTH old vendor and new backend
                       (or vendor ingests OTLP directly), compare data parity (counts, latencies, trace completeness)
Phase 3: Migrate assets → dashboards, monitors/alerts, SLOs recreated (as code) on new semantics; teams validate
Phase 4: Cutover     → disable proprietary agents service by service; keep composite propagators until all
                       services emit W3C context
Phase 5: Decommission → remove old agents/SDK code, contracts wind-down, cost savings tracked
```
| Challenge | Mitigation |
|---|---|
| Broken traces between migrated and unmigrated services | Composite propagators reading/writing both W3C and vendor headers; migrate call chains together where possible |
| Metric name/semantics differences | Mapping tables; recording rules; Collector transforms; recreate alerts carefully (validate thresholds) |
| Serverless/Lambda specifics | Lambda layers/extensions, force flush, compile-time instrumentation to keep cold starts low; compare vendor extension overhead |
| Feature gaps (APM features, profilers, RUM) | Decide per capability; hybrid during transition |
| Team bandwidth | Platform team does most work (auto-instrumentation, Collector routing); teams validate and own custom instrumentation |
| Cost of dual-shipping | Time-box parallel run per service (e.g., 2–4 weeks) |

---

## 15. Maturity Model & KPIs

### Maturity levels
| Level | Characteristics |
|---|---|
| 1. Reactive | Logs on servers, ad hoc dashboards, customers report outages |
| 2. Monitored | Centralized logs/metrics, threshold alerts, per-team tools |
| 3. Observable | Standardized OTel instrumentation, distributed tracing, correlated signals, service catalog |
| 4. SLO-driven | SLOs and burn-rate alerting for critical journeys, error budget policies, postmortem learning loop |
| 5. Optimized | Automated canary analysis, AIOps-assisted triage, cost-optimized pipelines, observability as part of every design review |

### Program KPIs
| KPI | Target direction |
|---|---|
| % services onboarded to standard instrumentation (by tier) | ↑ (100% tier-0/1) |
| % critical journeys with SLOs + burn-rate alerts | ↑ |
| **Trace completeness** (traces spanning expected services without breaks) | ↑ |
| MTTD / MTTR | ↓ |
| % incidents detected by monitoring vs customers | ↑ monitoring |
| Actionable alert ratio; pages per on-call shift | ↑ / ↓ |
| Telemetry cost per service / per request / % of infra spend | Stable or ↓ |
| Cardinality violations, dropped telemetry rate | ↓ |
| PII/PHI leakage findings | → 0 |
| Developer satisfaction with observability tools (surveys) | ↑ |

---

## 16. Phased Rollout Plan (example: 12 months)

| Phase | Timeline | Deliverables |
|---|---|---|
| **0. Discovery & strategy** | Weeks 0–6 | Inventory, pain points, cost baseline, target architecture, build/buy decisions, standards draft, executive sponsor, KPIs |
| **1. Foundation** | Months 2–4 | Collector agent/gateway tiers in all clusters/regions; redaction & sampling policies; SDK distributions for main languages (.NET, Java, Node, Python, Go); service catalog with owners; standard dashboards; local dev setup |
| **2. Pilot** | Months 3–5 | 3–5 representative teams (including one serverless and one legacy service); end-to-end traces across a critical journey; first SLOs; feedback and fixes |
| **3. Scale onboarding** | Months 5–9 | Tier-0/1 services onboarded (auto-instrumentation + golden path), messaging propagation, RUM for key apps, SLOs for all critical journeys, burn-rate alerting, on-call standards |
| **4. Governance & cost** | Months 6–12 | Budgets & showback, cardinality limits, retention tiers, alert quality reviews, telemetry design reviews in architecture process |
| **5. Migration & decommission** | Months 6–12 | Dual-ship then cut over from legacy vendors/agents; dashboards/alerts as code migrated; contract changes |
| **6. Optimize** | Ongoing | Automated canary analysis using SLO metrics, profiling, AIOps-assisted triage, maturity reassessment |

### Success criteria for go-live per service ("production readiness")
- [ ] `service.name`, version, environment, owner attributes present.
- [ ] Traces propagate across inbound/outbound HTTP/gRPC/messaging.
- [ ] RED metrics and runtime metrics on standard dashboard.
- [ ] Structured logs with trace correlation, no sensitive data (scanner passes).
- [ ] SLOs (tier-0/1) with burn-rate alerts routed to owning on-call.
- [ ] Runbooks linked from alerts; catalog entry complete.
- [ ] Telemetry budget estimated and within limits.

---

## 17. Common Pitfalls

| Pitfall | Better approach |
|---|---|
| Buying a tool and calling it done | Program with standards, ownership, SLOs, training |
| Mandating instrumentation without paved roads | Provide distributions, templates, auto-instrumentation |
| Instrumenting everything at 100% fidelity | Sampling, budgets, purpose-driven telemetry |
| Letting each team invent attribute names | Semantic conventions + schema registry + CI checks |
| Ignoring context propagation through queues and legacy headers | Propagation standards, composite propagators, messaging instrumentation |
| Dashboards nobody owns | Dashboards as code with owners; prune unused |
| Paging on CPU and disk thresholds | SLO burn-rate paging; cause alerts as tickets |
| Observability backend as a single point of failure | Independent synthetic alerting path; resilient pipelines with buffering |
| Telemetry containing PHI | Redaction at source + pipeline + audits |
| Big-bang vendor migration | Dual-ship, phased cutover, parity validation |

---

## 18. Interview Usage

### Phrases to have ready
- "At scale, observability is a program: a platform team, standards, golden paths, governance and SLO-driven alerting — not just a tool."
- "I'd standardize on OpenTelemetry with W3C trace context and semantic conventions, so backends stay replaceable."
- "A Collector agent tier enriches and forwards; a regional gateway tier handles tail sampling, redaction, cardinality limits and routing, with Kafka buffering for resilience and fan-out."
- "Teams own their service telemetry through golden-path SDK distributions; the platform owns the pipeline and standards."
- "Cost is governed with per-team budgets, showback, cardinality limits, sampling policies and retention tiers."
- "Every tier-0 and tier-1 journey gets SLOs with burn-rate alerts routed through the service catalog to the owning on-call."
- "Vendor migrations go through a dual-ship phase with composite propagators, then service-by-service cutover."
- "Sensitive data is redacted at the source and again in the pipeline, with separate immutable audit logs."

---

## 19. Practice Questions (with short answers)

**Q1. How would you roll out observability across 300 microservices owned by 40 teams?**
Federated model: platform team builds OTel Collector pipelines, SDK distributions, standards and a service catalog; auto-instrument for baseline coverage; pilot with a few teams; onboard by tier with production-readiness criteria; SLOs for critical journeys; governance for cost and alert quality.

**Q2. How do you keep telemetry costs under control?**
Bounded attributes and cardinality limits, tail sampling (keep errors/slow), log levels and sampling, dropping low-value telemetry, retention tiers, per-team budgets with showback, telemetry design reviews, vendor contract strategy.

**Q3. Why use Collector gateways instead of exporting directly from services?**
Central control of sampling, redaction, enrichment and routing without code changes; tail sampling needs complete traces; buffering and retries; backend changes without redeploying services.

**Q4. How do you ensure consistent telemetry across teams and languages?**
Semantic conventions and required resource attributes, internal SDK distributions per language, templates, a telemetry schema registry, CI linting, Collector validation/transforms.

**Q5. How would you migrate from a proprietary APM vendor to OpenTelemetry?**
Inventory, build OTel foundation, dual-ship with parity checks, composite propagators for mixed fleets, recreate dashboards/alerts as code, cut over service by service, remove old agents, track savings.

**Q6. How do you prevent PHI from appearing in logs and traces?**
Classification rules, instrumentation settings that avoid parameters/bodies, attribute allow-lists in SDKs, Collector redaction processors, scanning and audits, separate audit-log pipeline, RBAC and residency controls.

**Q7. What KPIs show the observability program is working?**
Onboarding coverage by tier, trace completeness, SLO coverage, MTTD/MTTR, share of incidents detected by monitoring, actionable alert ratio and on-call load, telemetry cost per service, leakage findings.

**Q8. Centralized vs federated observability ownership?**
Centralized gives consistency but becomes a bottleneck without domain knowledge; decentralized fragments tools and costs; federated (central platform + standards, team-owned service telemetry) scales best.

**Q9. How do you make sure traces aren't broken across asynchronous messaging?**
Standard messaging instrumentation that injects/extracts W3C context in message headers, span links for batch consumers, tests in CI for propagation, trace completeness metrics.

**Q10. What should a production-readiness checklist include for observability?**
Required resource attributes, propagation, RED/runtime metrics, structured correlated logs without sensitive data, SLOs and burn-rate alerts with runbooks, catalog ownership, telemetry budget.

---

## 20. One-Page Cheat Sheet

```
At scale = program: platform team + standards + golden paths + governance + SLO culture
Principles: OTel standard, paved roads, standards as code, central pipeline control, ownership, cost as metric, secure default
Operating model: federated — platform owns pipeline/standards/SDKs; teams own service telemetry, SLOs, alerts
Standards: resource attributes (service.name/namespace/version, environment, region, owner, tier/cell),
           semconv (pinned versions, migrations via transforms), custom namespace + schema registry (Weaver),
           low-cardinality span/metric names, units, structured logs, W3C trace context + baggage allow-list,
           service catalog (owner, on-call, tier, SLOs, runbooks)
Instrumentation: infra metrics → zero-code (eBPF/mesh/operator) → golden-path SDK distributions → business spans → RUM;
                 serverless (extensions, flush, build-time instrumentation)
Pipeline: agents (enrich, buffer) → regional gateways (LB by trace ID, tail sampling, redaction, cardinality limits,
          spanmetrics, routing) → optional Kafka buffer → backends + SIEM + archive; residency per region; OpAMP/GitOps configs
Backends: SaaS vs self-hosted OSS (LGTM, Prometheus, Jaeger, ClickHouse) vs cloud-native vs hybrid; OTel keeps it reversible
Cost: budgets per team, showback/chargeback, cardinality limits, sampling defaults, log policies, retention tiers,
      drop low-value data, telemetry design reviews, usage analytics
SLO program: critical user journeys → SLIs near users → SLOs as code → burn-rate alerts → error budget policy → reviews
Alerting: page on user impact, owner + runbook + dashboard required, catalog routing, grouping/inhibition,
          alert quality reviews, on-call health budgets, independent synthetic monitoring
Incidents: ChatOps, deploy/flag markers, service maps, blameless postmortems, learning loop
DX: auto-generated dashboards, dashboards/alerts as code, correlation links, local Aspire/Jaeger, training
Security: telemetry data classification, redaction at source + gateway + scanning, RBAC, residency, retention,
          separate immutable audit logs, vendor BAAs/DPAs
Migration: inventory → foundation → dual-ship (parity) → assets as code → service cutover (composite propagators) → decommission
Maturity: reactive → monitored → observable → SLO-driven → optimized; KPIs: coverage, trace completeness,
          SLO coverage, MTTD/MTTR, actionable alerts, cost per service, leakage → 0
Rollout: discovery → foundation → pilot → scale by tier → governance & cost → migrate → optimize
```
