# Observability: OpenTelemetry, Metrics, Logs, Traces & SLOs — System Design Notes

> Goal: design observability for distributed systems — what to measure, how to instrument with OpenTelemetry, how metrics/logs/traces fit together, how to sample and control cost, and how to define SLOs and alert on what users actually feel.
>
> Progression: **Monitoring vs Observability → Signals Overview → Metrics (types, RED/USE/golden signals, cardinality, Prometheus) → Logs (structured, correlation, cost) → Traces (spans, context propagation, sampling) → OpenTelemetry (API/SDK, semantic conventions, OTLP, Collector) → OTel in .NET & AWS Lambda → Profiles, Events & eBPF → SLIs, SLOs & Error Budgets → Alerting (burn rates) → Dashboards & Incident Response → Architecture & Cost → Backends → Security & Compliance → Worked Example → Interview Q&A**
>
> Related notes: `resilience-patterns-system-design-notes.md` (what to observe for resilience), `service-discovery-service-mesh-notes.md` (mesh telemetry), `message-queues-event-streaming-notes.md` (tracing async flows), `load-balancers-proxies-system-design-notes.md` (proxy metrics).

---

## 1. Monitoring vs Observability

| | Monitoring | Observability |
|---|---|---|
| Question | "Is the known thing broken?" | "**Why** is it broken — including things we never anticipated?" |
| Approach | Predefined dashboards and threshold alerts on known failure modes | Rich, correlated, high-context telemetry you can slice arbitrarily (by user, tenant, version, region, endpoint) |
| Works for | Known unknowns | **Unknown unknowns** in complex distributed systems |
| Relationship | A subset of observability | Includes monitoring |

**Definition (control theory origin):** a system is observable if you can infer its internal state from its external outputs. In software: can you answer new questions about production behavior **without shipping new code**?

### Why distributed systems need it
- A single user request touches gateways, services, queues, caches, databases, third parties.
- Failures are partial and emergent (one slow dependency, one bad pod, one tenant's traffic pattern).
- You need to follow a request end to end and correlate across services, infrastructure and time.

---

## 2. Signals Overview

| Signal | What it is | Strengths | Weaknesses | Typical question answered |
|---|---|---|---|---|
| **Metrics** | Numeric measurements aggregated over time (counters, gauges, histograms) | Cheap at scale, fast queries, great for alerting and trends | Lose individual-request detail; cardinality limits | "Is error rate up? Is latency p99 rising?" |
| **Logs** | Timestamped records of discrete events (ideally structured) | Rich detail, flexible | Expensive at volume; hard to correlate without IDs | "What exactly happened in this request?" |
| **Traces** | Causal tree of **spans** for one request across services | Shows where time is spent and where errors originate across services | Sampling needed; instrumentation required | "Which service/dependency made this request slow?" |
| **Profiles** | CPU/memory/allocations by code path over time (continuous profiling) | Pinpoints code-level hotspots | Newer in OTel; overhead considerations | "Which function burns CPU / allocates memory?" |
| Events / wide events | Structured records with many attributes per unit of work | Arbitrary slicing (high cardinality) | Storage/query engine requirements | "Which customers on version X in region Y saw errors?" |

**The value is in correlation:** metric spike → exemplar trace → spans → logs for that trace → profile of the hot code path.

```
Alert: p99 latency SLO burn (metric)
  → click exemplar → trace 4bf92f... (trace)
      → slow span: payments-db query 2.3 s
          → logs with trace_id: "lock wait timeout on table invoices" (log)
              → profile: CPU in JSON serialization during retries (profile)
```

---

## 3. Metrics

### Metric types
| Type | Meaning | Examples | Notes |
|---|---|---|---|
| **Counter** | Monotonically increasing value | requests_total, errors_total, bytes_sent | Query **rates** (`rate()` in PromQL); resets on restart handled by rate functions |
| UpDownCounter | Can increase/decrease (additive) | active_requests, queue_length (when tracked by +/−) | OTel instrument |
| **Gauge** | Point-in-time value | CPU %, memory used, temperature, pool size | Sampled; not additive across time |
| **Histogram** | Distribution of values in buckets | request duration, payload size | Compute percentiles server-side; aggregatable across instances |
| Summary | Client-side quantiles | (Prometheus) precomputed p50/p99 | **Not aggregatable** across instances → prefer histograms |

### Histograms (important)
- **Explicit bucket histograms**: fixed boundaries (e.g., 5, 10, 25, 50, 100, 250, 500 ms, 1 s…). Choose buckets around your SLO thresholds.
- **Exponential (native) histograms**: base-2 exponential buckets with automatic scaling → high resolution, low cost, no bucket tuning (OTel exponential histograms, Prometheus native histograms).
- Percentiles from histograms are **estimates** (interpolated within buckets).
- **Never average percentiles** across instances (p99 of the fleet ≠ mean of each instance's p99) — aggregate histograms, then compute quantiles.

### Methods for what to measure
| Method | For | Metrics |
|---|---|---|
| **RED** (Tom Wilkie) | **Request-driven services** | **R**ate (requests/s), **E**rrors (failed/s or %), **D**uration (latency distribution) |
| **USE** (Brendan Gregg) | **Resources** (CPU, memory, disks, NICs, pools, queues) | **U**tilization, **S**aturation (queue/wait), **E**rrors |
| **Four Golden Signals** (Google SRE) | User-facing systems | **Latency**, **Traffic**, **Errors**, **Saturation** |
| Business/KPI metrics | Product health | Orders/min, sign-ups, checkout conversion, appointments booked, claims processed |

**Latency tip:** track latency of **successful and failed requests separately** — fast errors can make latency look great while users suffer.

### Labels / attributes and cardinality
- Each unique combination of metric name + label values = one **time series**.
- **Cardinality explosion**: labels with unbounded values (user_id, request_id, full URL with IDs, email, trace_id) create millions of series → cost, memory, slow queries, backend outages.

| Good labels (bounded) | Bad labels (unbounded) |
|---|---|
| service, endpoint **route template** (`/orders/{id}`), method, status_code class, region, AZ, version, tenant **tier** | user_id, order_id, raw URL path, IP address, session ID, error message text, timestamps |

Put high-cardinality detail in **traces/logs/wide events**, and link via **exemplars** (a metric sample carries a trace ID).

### Pull vs push
| | Pull (Prometheus scrape) | Push (OTLP, StatsD) |
|---|---|---|
| How | Server scrapes `/metrics` endpoints | Apps/agents send to collector/backend |
| Pros | Server controls rate; easy health detection ("target down") | Works for short-lived jobs (Lambda, batch), through NAT/firewalls; uniform with traces/logs |
| Cons | Needs service discovery & network reachability; short-lived jobs need Pushgateway | Backpressure handling; need collectors |
| Today | Both coexist; Prometheus can ingest OTLP natively (Prometheus 3.x), OTel Collector can scrape Prometheus endpoints |

### Temporality (OTel concept)
- **Cumulative**: counter reports total since start (Prometheus style).
- **Delta**: reports change since last export (some backends prefer, e.g., Datadog/Dynatrace historically).
- Collector processors can convert between them; choose per backend.

### Prometheus essentials
- Data model: metric name + labels → time series; TSDB with ~2 h blocks; local retention typically days–weeks.
- **PromQL**: `rate(http_server_request_duration_seconds_count{status=~"5.."}[5m])`, `histogram_quantile(0.99, sum by (le, route) (rate(..._bucket[5m])))`.
- Recording rules to precompute expensive queries; alerting rules → **Alertmanager** (grouping, inhibition, silencing, routing).
- Scale/long-term storage: **Thanos, Cortex, Grafana Mimir, VictoriaMetrics**, managed (Amazon Managed Service for Prometheus, Azure Monitor managed Prometheus, Grafana Cloud).

---

## 4. Logs

### Structured logging (always)
```json
{
  "timestamp": "2026-11-29T13:05:22.481Z",
  "severity": "ERROR",
  "service.name": "payments-api",
  "service.version": "2.14.0",
  "deployment.environment": "prod",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "tenant_tier": "enterprise",
  "route": "POST /v1/payments",
  "event": "payment_authorization_failed",
  "provider": "stripe",
  "error.type": "TimeoutException",
  "duration_ms": 2003,
  "message": "Payment provider timed out after 2000 ms"
}
```
| Practice | Why |
|---|---|
| **Structured (JSON/key-value), not free text** | Queryable fields; parsing free text is fragile |
| Consistent field names | Use OTel semantic conventions / a shared schema |
| **Include trace_id/span_id** | Jump between logs and traces |
| Stable event names / message templates | Group and count by event type (`"Payment {PaymentId} failed"` — structured logging templates in .NET `ILogger`) |
| Severity levels used consistently | DEBUG/INFO/WARN/ERROR/FATAL; ERROR = needs attention |
| Log **why**, not just what | Include decision context (retry attempt, circuit state, fallback used) |
| Don't log in hot loops | Cost and noise |
| **Never log secrets/PII/PHI** | Tokens, passwords, card numbers, patient data — redact at source and in the pipeline |

### Log levels in production
- INFO for significant business/lifecycle events; DEBUG disabled by default (dynamically enable per service/tenant when debugging).
- ERROR logs should correlate with actionable conditions — not expected client errors (a 404 isn't an error log).

### Log pipeline
```
App (stdout / OTel Logs SDK / ILogger bridge)
  → agent (OTel Collector, Fluent Bit, Vector, Azure Monitor Agent, CloudWatch agent)
    → processing (parse, enrich with k8s/resource attributes, redact, sample, route)
      → storage (Loki, Elasticsearch/OpenSearch, ClickHouse, Splunk, Datadog, CloudWatch Logs,
                 Azure Monitor Logs / Log Analytics, BigQuery)
```

### Controlling log cost
| Technique | Detail |
|---|---|
| Level filtering | Drop DEBUG in prod; per-namespace levels |
| **Sampling** | Keep 100% of errors, sample successful-request logs (e.g., 1–10%) |
| Deduplication / rate limiting | Collapse repeated identical errors |
| Tiered retention | Hot (7–30 days, searchable) → cold/archive (object storage, months/years for compliance) |
| Convert logs to metrics | Count events instead of storing every line |
| Prefer traces for request flows | Span events/attributes instead of many log lines per request |
| Index selectively | Loki indexes labels only (cheap); Elasticsearch indexes everything (powerful, costly) |

### Audit logs ≠ debug logs
Audit logs (who accessed which patient record, admin actions) have **different requirements**: completeness, immutability (WORM storage), long retention, access controls, no sampling. Keep separate pipelines.

---

## 5. Distributed Tracing

### Concepts
```
Trace 4bf92f... (one user request)
└─ Span A: GET /checkout (gateway)                       [0 ms ─────────────────── 820 ms]
   ├─ Span B: POST /orders (orders-svc)                   [10 ms ──────────── 780 ms]
   │   ├─ Span C: SELECT cart (postgres)                  [15 ─ 40 ms]
   │   ├─ Span D: POST /payments/authorize (payments-svc) [45 ms ─────── 700 ms]  ← slow
   │   │   └─ Span E: HTTP POST psp.example.com           [50 ms ────── 690 ms]  ← external
   │   └─ Span F: publish OrderPlaced (kafka producer)    [705 ─ 712 ms]
   └─ ...
```
| Term | Meaning |
|---|---|
| **Trace** | All spans for one end-to-end operation, sharing a **trace ID** |
| **Span** | Timed operation with name, start/end, attributes, status, events, links, parent span ID |
| Span kind | SERVER, CLIENT, PRODUCER, CONSUMER, INTERNAL |
| Attributes | Key-value context (`http.request.method`, `http.route`, `db.system.name`, `messaging.system`, `tenant.tier`) |
| Span events | Timestamped annotations within a span (e.g., exception, retry attempt) |
| **Span links** | Connect spans not in a parent-child relationship (batch consumers processing messages from many traces; fan-in) |
| Status | Unset / Ok / Error (+ description) |
| Resource | Entity producing telemetry (`service.name`, `service.version`, `deployment.environment.name`, `k8s.pod.name`, `cloud.region`) |

### Context propagation
Trace context must travel with requests across process boundaries.
| Mechanism | Format |
|---|---|
| **W3C Trace Context** (standard) | `traceparent: 00-<32-hex trace-id>-<16-hex parent span-id>-<2-hex flags>` (e.g., `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`; flags `01` = sampled); `tracestate` for vendor-specific data |
| **W3C Baggage** | `baggage: tenant.tier=enterprise,feature.flag=new-checkout` — key-value context propagated to all downstream services (don't put sensitive data; it's sent everywhere, including potentially third parties) |
| B3 (Zipkin), X-Ray (`X-Amzn-Trace-Id`), Datadog headers | Legacy/vendor formats; OTel propagators can read/write multiple formats during migrations |

Where propagation must be handled:
- HTTP/gRPC clients and servers (auto-instrumented in most SDKs).
- **Message queues**: inject `traceparent` into message headers/attributes on produce; extract on consume → consumer span is a child (or **linked**, for batches) of the producer span.
- Background jobs, thread pools, async continuations (in-process context propagation — `Activity.Current` flows with `async/await` in .NET).
- Through proxies/gateways/meshes (they must forward or participate).
- Across serverless triggers (SQS → Lambda, Event Hubs → Functions) — often needs explicit handling.

### Sampling
Tracing everything at scale is expensive. Sampling decides which traces to keep.

| Strategy | Where decided | Pros | Cons |
|---|---|---|---|
| **Head-based** (probabilistic, e.g., 10%) | At trace start; decision propagated via `traceparent` sampled flag | Simple, cheap, consistent across services | Misses rare errors/slow requests (decided before outcome known) |
| Parent-based | Follow the parent's decision | Consistent traces | Needs a root sampler |
| Rate-limiting | N traces/s per service | Predictable cost | Biased at high traffic |
| **Tail-based** | After the trace completes (in a Collector) | Keep **all errors, slow traces**, interesting attributes; sample the rest | Must buffer complete traces in memory; all spans of a trace must reach the same collector instance (**load-balancing exporter** by trace ID); more infrastructure |
| Adaptive / dynamic | Adjust rates per endpoint/traffic | Fair representation of low-traffic endpoints | Complexity |

**Common production setup:** head sampling at a moderate rate (or 100% for low-traffic services) + **tail sampling in a Collector gateway** to keep 100% of errors and slow requests + a baseline percentage of successes. Metrics are computed **before** sampling (from all spans or SDK metrics) so rates stay accurate.

### Tracing pitfalls
| Pitfall | Fix |
|---|---|
| Broken traces (missing propagation through queues, custom HTTP clients, thread pools) | Instrument messaging, use instrumented clients, test propagation |
| Span explosion (spans for every loop iteration/cache call) | Instrument meaningful operations; use span events or metrics for fine-grained data |
| High-cardinality span names (`GET /orders/12345`) | Use route templates (`GET /orders/{id}`) as span names; IDs as attributes |
| Sensitive data in attributes (SQL with parameters, headers, bodies) | Sanitize; semantic convention instrumentation avoids params by default |
| Clock skew between hosts | Backends adjust; rely on parent-child structure |

---

## 6. OpenTelemetry (OTel)

**OpenTelemetry** is the CNCF standard for generating, collecting and exporting telemetry (traces, metrics, logs; profiles emerging) — **vendor-neutral** instrumentation with any backend. It merged OpenTracing and OpenCensus (2019).

### Components
| Component | Role |
|---|---|
| **API** | Interfaces used by application and library code to create spans, metrics and logs (no-op without an SDK) — libraries depend only on the API |
| **SDK** | Implementation: sampling, processors (batch span processor), resource detection, exporters |
| **Instrumentation libraries** | Auto-instrument frameworks (ASP.NET Core, HttpClient, gRPC, SQL clients, EF Core, Kafka, Redis, AWS SDK, Spring, Express…) |
| **Zero-code / auto-instrumentation** | Agents that inject instrumentation without code changes (.NET CLR profiler-based auto-instrumentation, Java agent, Python/Node auto-instrumentation, OTel Operator injection in Kubernetes) |
| **Semantic conventions** | Standard attribute names and span/metric names (`http.request.method`, `http.response.status_code`, `url.full`, `server.address`, `db.system.name`, `db.query.text`, `messaging.destination.name`, `rpc.system`, `service.name`, `cloud.provider`, `faas.*`, `gen_ai.*`) — portability across backends and tools |
| **OTLP** | OpenTelemetry Protocol (gRPC on 4317, HTTP/protobuf on 4318) — standard wire format |
| **Collector** | Vendor-agnostic pipeline: receive → process → export |
| Operator (Kubernetes) | Manages Collectors and auto-instrumentation injection |

### Signal maturity (check current status)
| Signal | Status |
|---|---|
| Traces | Stable across major languages |
| Metrics | Stable across major languages |
| Logs | Stable data model/OTLP; SDKs bridge existing logging libraries (ILogger, Log4j, logging) |
| Profiles | In development (OTLP profiles signal, eBPF profiler contributed) |
| Semantic conventions | HTTP stable; database and messaging stabilizing; GenAI conventions in development — use `OTEL_SEMCONV_STABILITY_OPT_IN` during migrations where applicable |

### The OpenTelemetry Collector
```
            ┌──────────────────────── OTel Collector ─────────────────────────┐
OTLP ──────►│ Receivers         Processors                     Exporters      │──► Prometheus / Mimir
Prometheus ►│ (otlp, prometheus,  (memory_limiter, batch,       (otlp, otlphttp,│──► Tempo / Jaeger
Filelog ───►│  filelog, hostmetrics, k8sattributes, resource,    prometheusremote│──► Loki / Elastic
Kafka ─────►│  kafka, k8s_events)   attributes/redaction,         write, loki,   │──► Datadog / Azure Monitor
            │                       filter, transform (OTTL),     datadog, azure │──► S3 (archive)
            │                       tail_sampling, probabilistic  monitor, aws…) │
            │                       _sampler)                                    │
            │ Connectors: spanmetrics (RED metrics from spans), servicegraph,    │
            │             routing, count                                         │
            │ Extensions: health_check, pprof, zpages, auth (oauth2, bearer)     │
            └────────────────────────────────────────────────────────────────────┘
```

Example pipeline config (abbreviated):
```yaml
receivers:
  otlp:
    protocols: { grpc: {}, http: {} }
processors:
  memory_limiter: { check_interval: 1s, limit_percentage: 80, spike_limit_percentage: 20 }
  k8sattributes: {}
  attributes/redact:
    actions:
      - { key: http.request.header.authorization, action: delete }
      - { key: user.email, action: hash }
  tail_sampling:
    decision_wait: 10s
    policies:
      - { name: errors, type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: slow, type: latency, latency: { threshold_ms: 1000 } }
      - { name: baseline, type: probabilistic, probabilistic: { sampling_percentage: 5 } }
  batch: {}
connectors:
  spanmetrics: {}
exporters:
  otlp/tempo: { endpoint: tempo:4317, tls: { insecure: false } }
  prometheusremotewrite: { endpoint: https://mimir/api/v1/push }
service:
  pipelines:
    traces:          { receivers: [otlp], processors: [memory_limiter, k8sattributes, attributes/redact], exporters: [spanmetrics, otlp/tempo] }
    traces/sampled:  { receivers: [otlp], processors: [memory_limiter, tail_sampling, batch], exporters: [otlp/tempo] }
    metrics:         { receivers: [otlp, spanmetrics], processors: [memory_limiter, batch], exporters: [prometheusremotewrite] }
```
(Simplified; a real config would route traces to tail sampling once and generate span metrics before sampling.)

### Deployment patterns
| Pattern | Description | Use |
|---|---|---|
| **Agent** (DaemonSet / sidecar / host agent) | Collector on each node/pod; receives from local apps | Enrich with host/k8s metadata, offload apps quickly, collect host metrics and logs |
| **Gateway** (Deployment, horizontally scaled) | Central collectors receiving from agents | Tail sampling, redaction, routing to multiple backends, auth, egress control |
| Agent + gateway | Most common at scale | Agents → **load-balancing exporter** (trace ID affinity) → tail-sampling gateway tier |
| Direct export (SDK → backend) | Simplest | Small setups, serverless where collectors are impractical (or use a Lambda extension) |

### Why OTel matters for system design
- **Vendor neutrality**: instrument once, change/add backends via Collector config (e.g., Datadog → Grafana stack or Azure Monitor) without touching code.
- **Consistency**: semantic conventions → shared dashboards/queries across services and languages.
- **Library-native instrumentation**: frameworks (ASP.NET Core, HttpClient, gRPC, Kafka clients) increasingly emit OTel-compatible telemetry natively.
- Control: sampling, redaction and routing centrally.

---

## 7. OpenTelemetry in .NET and AWS Lambda

### .NET: OTel maps onto built-in APIs
| OTel concept | .NET API |
|---|---|
| Tracer | `System.Diagnostics.ActivitySource` |
| Span | `System.Diagnostics.Activity` |
| Meter / instruments | `System.Diagnostics.Metrics.Meter`, `Counter<T>`, `Histogram<T>`, `UpDownCounter<T>`, `ObservableGauge<T>` |
| Logs | `Microsoft.Extensions.Logging.ILogger` (bridged to OTel logs; log records carry trace context) |
| Context propagation | `Activity.Current` flows with `ExecutionContext` across `async/await`; `DistributedContextPropagator` |

```csharp
// Program.cs
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("payments-api", serviceVersion: "2.14.0"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSource("Payments.*")                       // custom ActivitySources
        .AddOtlpExporter())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Payments.*")
        .AddOtlpExporter())
    .WithLogging(l => l.AddOtlpExporter());

// Custom instrumentation
static readonly ActivitySource Source = new("Payments.Authorization");
static readonly Meter Meter = new("Payments.Authorization");
static readonly Histogram<double> ProviderLatency =
    Meter.CreateHistogram<double>("payments.provider.duration", unit: "s");

using var activity = Source.StartActivity("AuthorizePayment", ActivityKind.Internal);
activity?.SetTag("payment.provider", provider);
activity?.SetTag("tenant.tier", tier);
var sw = Stopwatch.StartNew();
try { /* call provider */ }
catch (Exception ex)
{
    activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
    activity?.AddException(ex);   // records exception as a span event (newer .NET)
    throw;
}
finally { ProviderLatency.Record(sw.Elapsed.TotalSeconds, new("payment.provider", provider)); }
```
- ASP.NET Core and HttpClient emit standard metrics (e.g., `http.server.request.duration`) natively in recent .NET versions.
- **.NET Aspire** dashboard provides local OTel visualization during development.
- **Azure Monitor OpenTelemetry Distro** (`UseAzureMonitor()`) exports to Application Insights.
- Auto-instrumentation (`OpenTelemetry.AutoInstrumentation`, CLR profiler) adds instrumentation without code changes.
- **Compile-time instrumentation** (source generators / interceptors) is an option where runtime profilers aren't available or overhead/cold-start matters (e.g., Native AOT, serverless) — generate `Activity` wrapping code at build time.

### AWS Lambda considerations
| Concern | Guidance |
|---|---|
| **Cold start overhead** | SDK initialization adds latency; keep instrumentation lean; consider compile-time instrumentation, lazy init, Native AOT-compatible setup |
| **Flush before freeze** | Lambda freezes the execution environment after the handler returns → **force-flush** tracer/meter providers at the end of each invocation (or use an extension that flushes asynchronously) — otherwise spans are lost |
| Export path | SDK → **OTel Collector Lambda extension layer** (local OTLP endpoint, async export after response) or ADOT (AWS Distro for OpenTelemetry) layers, or directly to a backend/X-Ray via OTLP |
| Context propagation from triggers | API Gateway passes `traceparent`/X-Ray headers; for **SQS/SNS/EventBridge/Kinesis**, extract context from message attributes and create **span links** for batch messages |
| Resource attributes | `faas.name`, `faas.version`, `cloud.region`, `faas.invocation_id`, `faas.coldstart` (semantic conventions) |
| X-Ray interoperability | X-Ray accepts OTLP and W3C trace IDs; AWS recommends OTel going forward (X-Ray SDKs/daemon moving to maintenance — verify current guidance) |
| Migration from vendor tracing (e.g., Datadog) | Use OTel propagators that understand both formats during transition, dual-export from the Collector, compare dashboards/SLOs before cutting over |
| Cost | Sample at source for high-volume functions; aggregate metrics (delta temporality / EMF) |

---

## 8. Profiles, Events & eBPF

| Topic | Notes |
|---|---|
| **Continuous profiling** | Always-on low-overhead sampling profiles in production: CPU, allocations, locks, wall time — Grafana Pyroscope, Parca, Datadog Profiler, Azure Monitor profiler, dotnet-trace/EventPipe for .NET |
| OTel profiles | New signal; profiles correlated with traces (span → profile) |
| **eBPF instrumentation** | Kernel-level observation without code changes: network flows, HTTP/gRPC spans, latency (Cilium Hubble, Pixie, Grafana Beyla — contributed to OTel as eBPF instrumentation) — great baseline coverage; less application context than SDK instrumentation |
| **Wide events / canonical log lines** | One rich structured event per request per service with dozens of attributes (user tier, feature flags, cache hit, DB time, retries) → analyze arbitrary dimensions (Honeycomb-style). Traces with rich attributes are effectively wide events |
| Real User Monitoring (RUM) | Browser/mobile telemetry: page load, Core Web Vitals (LCP, INP, CLS), JS errors, mobile crashes; propagate trace context from frontend to backend |
| Synthetic monitoring | Scripted probes from multiple regions (availability from outside, SSL/DNS checks, critical user journeys) |

---

## 9. SLIs, SLOs & Error Budgets

### Definitions
| Term | Meaning | Example |
|---|---|---|
| **SLI** (Service Level Indicator) | A **measurement** of service behavior, ideally as a ratio of good events to valid events | Fraction of `GET /appointments` requests that succeed in < 300 ms |
| **SLO** (Service Level Objective) | **Target** for an SLI over a window | 99.9% of requests over 28 days |
| **Error budget** | Allowed unreliability = 1 − SLO | 0.1% of requests may fail/be slow per 28 days |
| SLA (Service Level Agreement) | **Contract** with consequences (credits/penalties); looser than SLOs | 99.5% monthly availability or service credits |

### Good SLIs (user-centric)
| SLI type | Definition | Measured at |
|---|---|---|
| **Availability** | Good requests / valid requests (exclude client errors like 4xx except 429?) | Load balancer / gateway logs or metrics (closest to user) |
| **Latency** | Requests faster than threshold / valid requests (e.g., < 300 ms) — **threshold-based, not averages** | Same |
| Quality / correctness | Responses not degraded (no fallback) / total | App metrics |
| **Freshness** | Data updated within T / total (pipelines, replicas, search index) | Pipeline metrics |
| Throughput / completeness | Records processed / records expected (batch, streaming) | Pipeline |
| Durability | Data retained / written | Storage |

**Measure close to the user:** load balancer, API gateway, RUM or synthetic probes — server-side metrics miss failures before the server (DNS, TLS, LB issues).

### Choosing SLO targets
| Availability | Allowed downtime / 30 days | Per day |
|---|---|---|
| 99% | ~7.2 hours | ~14.4 min |
| 99.5% | ~3.6 hours | ~7.2 min |
| **99.9%** | **~43.2 minutes** | ~1.44 min |
| 99.95% | ~21.6 minutes | ~43 s |
| 99.99% | ~4.3 minutes | ~8.6 s |
| 99.999% | ~26 seconds | ~0.86 s |

- Higher targets cost exponentially more (redundancy, process, slower change).
- **Dependencies bound you**: if a critical dependency offers 99.9%, your SLO can't realistically exceed it without redundancy.
- Start from user expectations and historical performance; tighten gradually.
- Different SLOs per journey/criticality (checkout 99.95%, recommendations 99%).

### Error budget policy
| Budget state | Action |
|---|---|
| Healthy | Ship features, run experiments, accept risk |
| Burning fast | Investigate, slow risky deploys |
| Exhausted | **Freeze non-critical releases**, prioritize reliability work, postmortems |
Error budgets align product and engineering: reliability becomes a measurable trade-off, not an argument.

### SLO tooling
OpenSLO spec, Sloth / Pyrra (generate Prometheus rules), Google Cloud SLO monitoring, Datadog/New Relic/Honeycomb SLOs, Azure Monitor SLI/SLO features, Nobl9.

---

## 10. Alerting

### Principles
| Principle | Explanation |
|---|---|
| **Alert on symptoms, not causes** | Page on user-facing SLO burn (errors, latency), not on "CPU 80%" |
| Every page must be **actionable** and urgent | If no action is needed now, it's a ticket or dashboard |
| Include context | Runbook link, dashboard, recent deploys, affected SLO, example traces |
| Avoid alert fatigue | Too many alerts → ignored alerts → missed incidents |
| Cause-based alerts as tickets | Disk 85% full, certificate expires in 14 days, replication lag rising |
| Route by ownership | Service owners on call (team-based routing) |

### Burn-rate alerting (Google SRE workbook)
**Burn rate** = how fast the error budget is being consumed relative to the SLO window.
```
burn_rate = observed_error_rate / (1 − SLO)
For SLO 99.9% (budget 0.1%): error rate 1.44% → burn rate 14.4 → budget gone in 30d / 14.4 ≈ 2 days
```
**Multi-window, multi-burn-rate alerts** (for a 30-day SLO):
| Severity | Burn rate | Long window | Short window | Budget consumed if sustained |
|---|---|---|---|---|
| **Page** | 14.4× | 1 h | 5 min | 2% in 1 hour |
| **Page** | 6× | 6 h | 30 min | 5% in 6 hours |
| Ticket | 1× | 3 days | 6 h | 10% in 3 days |
- **Long window** ensures significance; **short window** ensures the problem is still happening (fast reset after recovery).
- Catches both sudden outages and slow burns; low false positives.

### Alerting pipeline
Prometheus/Mimir rules → **Alertmanager** (grouping, deduplication, inhibition — e.g., suppress downstream alerts when upstream is down, silences during maintenance) → PagerDuty/Opsgenie/incident.io → on-call. Cloud equivalents: Azure Monitor alerts + action groups, CloudWatch alarms + SNS.

---

## 11. Dashboards, Debugging & Incident Response

### Dashboard hierarchy
```
1. Service overview (per service): SLOs, RED metrics, saturation, deploy markers, top errors
2. Dependency view: latency/errors per downstream (DB, cache, queues, third parties)
3. Infrastructure: USE metrics for nodes, pods, pools, queues
4. Business KPIs: orders, sign-ups, appointments, claims processed
5. Service map / topology (from traces: service graph connector, mesh telemetry)
```
- Add **deploy annotations** and feature flag changes (most incidents follow changes).
- Avoid dashboard sprawl; standardize templates (dashboards as code: Grafana Jsonnet/Terraform).

### Debugging workflow (using correlated signals)
1. **Alert** fires on SLO burn (what's affected, since when).
2. **Dashboards**: which endpoints/regions/versions? Correlate with deploys.
3. **Traces**: exemplars or trace search for slow/error requests → identify the span/dependency.
4. **Logs** filtered by trace ID → exact errors.
5. **Profiles** / runtime metrics → code-level cause (GC, thread pool starvation, CPU).
6. Mitigate first (rollback, feature flag off, failover, scale), then root cause.

### Incident management
| Practice | Detail |
|---|---|
| Roles | Incident commander, communications lead, subject-matter experts, scribe |
| Severity levels | Defined criteria (SEV1: user-facing outage of critical journey) |
| Status communication | Status page, stakeholder updates at set intervals |
| **Blameless postmortems** | Timeline, impact (SLO budget consumed), contributing factors, action items with owners |
| Metrics | MTTD (detect), MTTA (acknowledge), MTTR (recover/restore), incident frequency, change failure rate (DORA) |
| Runbooks | Linked from alerts; automated where possible |

---

## 12. Observability Architecture & Cost

### Reference architecture
```
Apps (OTel SDKs / auto-instrumentation / eBPF) ──OTLP──► Collector agents (DaemonSet)
Frontend RUM / mobile ──OTLP/HTTP──────────────────────►     │ k8s metadata, batching
Infra (node, k8s events, cloud metrics) ─────────────────►     ▼
                                                   Collector gateway (scaled, LB by trace ID)
                                                     │ tail sampling, redaction, routing,
                                                     │ spanmetrics/servicegraph connectors
                    ┌────────────────────┬───────────┼──────────────┬──────────────────┐
                    ▼                    ▼           ▼              ▼                  ▼
              Metrics store        Trace store   Log store     Profiles store     Archive (S3/Blob)
              (Mimir/Prometheus/   (Tempo/Jaeger/ (Loki/Elastic/ (Pyroscope)       long-term, compliance
               Azure Monitor)      X-Ray/App Ins) ClickHouse)
                    └──────────────────┴─── Grafana / vendor UI / alerting / SLOs ──┘
```

### Cost drivers & controls
| Driver | Control |
|---|---|
| **Metric cardinality** | Label hygiene, drop/aggregate high-cardinality labels in the Collector, cardinality limits per tenant/service, recording rules |
| **Log volume** | Levels, sampling, dedupe, routing low-value logs to cheap storage, shorter hot retention |
| **Trace volume** | Head + tail sampling, drop noisy spans (health checks, readiness probes), limit attributes |
| Retention | Hot vs cold tiers; downsampling metrics for long-term trends |
| Vendor pricing models | Per host, per GB ingested, per span, per active series — model costs before committing; OTel + Collector gives leverage to route data |
| Egress | Collect and process in-region; compress (OTLP gzip/zstd) |
| Duplicate collection | One pipeline; avoid multiple agents collecting the same data |

**Rule of thumb:** observability spend often lands at a noticeable percentage of infrastructure cost; treat telemetry as a product with budgets and owners.

### Reliability of the observability system itself
- Collectors with `memory_limiter`, persistent queues/retries, horizontal scaling.
- Apps must **never block or crash** because telemetry export fails (async batch exporters, bounded queues, drop on overflow).
- Monitor the monitoring (meta-monitoring), and keep a minimal independent alerting path (e.g., external synthetic checks) for when the main observability stack is down.

---

## 13. Backends & Platforms

| Category | Options |
|---|---|
| Open source stacks | **Grafana LGTM** (Loki logs, Grafana, Tempo traces, Mimir metrics, + Pyroscope profiles); Prometheus + Thanos/VictoriaMetrics; **Jaeger** (tracing, OTel-native in v2); OpenSearch/Elasticsearch; SigNoz, Uptrace (OTel-native, ClickHouse-based); ClickHouse-based custom stacks |
| Commercial | Datadog, New Relic, Dynatrace, Honeycomb, Splunk Observability, Elastic Observability, Grafana Cloud, Lightstep (ServiceNow), Chronosphere |
| AWS | CloudWatch (metrics, logs, Application Signals, EMF), **X-Ray** (traces), Amazon Managed Prometheus/Grafana, ADOT |
| Azure | **Azure Monitor**: Application Insights (APM, distributed tracing), Log Analytics (KQL), managed Prometheus, Azure Managed Grafana; Azure Monitor OpenTelemetry Distro |
| GCP | Cloud Monitoring, Cloud Logging, Cloud Trace, Managed Service for Prometheus |

**Choosing:** OTel instrumentation + Collector first (portable), then pick backends by query capabilities (high cardinality?), cost model, retention, compliance (data residency), integration with alerting and incident tools.

---

## 14. Security & Compliance in Telemetry

| Concern | Practice |
|---|---|
| **PII/PHI in telemetry** | Never put patient names, MRNs, diagnoses, emails, tokens in span names, attributes, metric labels or logs; use opaque IDs; redaction processors in the Collector as a safety net; allow-list attributes rather than deny-list for sensitive services |
| SQL/HTTP capture | Disable capture of query parameters, request/response bodies and sensitive headers (`Authorization`, `Cookie`) |
| Baggage | Propagated to downstream (possibly third parties) — never sensitive data |
| Access control | RBAC on observability tools; separate tenants/projects; audit access to logs containing sensitive context |
| Data residency | Keep telemetry in-region when regulations require (EU, India data protection rules, healthcare contracts); check vendor regions and BAAs (HIPAA) |
| Retention & deletion | Align with policy; right-to-erasure considerations if any personal data slips in |
| Transport security | TLS for OTLP, authenticated Collector endpoints (bearer/OAuth2, mTLS), especially for RUM endpoints exposed to the Internet |
| Audit logs | Separate, immutable, complete pipeline (not sampled, not mixed with debug logs) |

---

## 15. Worked Example: Observability for a Healthcare Microservices Platform

```
Instrumentation
  - .NET services: OTel SDK (ASP.NET Core, HttpClient, EF Core/SqlClient, Azure SDK, Kafka/Service Bus)
  - Custom spans/metrics for domain operations: appointment.booking.duration, fhir.validation.errors
  - Resource: service.name, service.version, deployment.environment.name, cloud.region, k8s.*
  - Messaging: traceparent in Service Bus/Kafka headers; consumers create linked spans
  - Lambda/Functions: Collector extension, force flush, span links for batch triggers
  - Frontend: RUM with traceparent propagation to the API gateway

Pipeline
  - Collector agents (AKS DaemonSet) → gateway (tail sampling: 100% errors, >1 s latency, 5% baseline)
  - Redaction: drop http.request.header.*, hash patient identifiers if present, allow-list attributes
  - spanmetrics connector → RED metrics per service/route (computed before sampling)
  - Export: metrics → Azure Monitor managed Prometheus; traces/logs → Application Insights/Log Analytics
    (or Grafana stack); archive → Blob (immutable) for audit-related logs

SLOs (28-day windows, measured at the API gateway)
  - Patient portal: availability 99.9%, latency 95% < 400 ms (read), 99% < 1.5 s (booking)
  - Clinical alerts pipeline: freshness 99.9% of critical lab alerts delivered < 60 s
  - FHIR bulk export: completeness 99.5% of jobs complete within 24 h
Alerts
  - Multi-window burn rate pages (14.4×/1h+5m, 6×/6h+30m); tickets for 1×/3d
  - Cause tickets: cert expiry, queue age, consumer lag, DB replication lag, Collector drops
Dashboards: SLO overview, per-service RED + dependencies, pipeline lag/freshness, deploy markers
Incident process: on-call per team, runbooks linked, blameless postmortems with error budget impact
```

---

## 16. Interview Usage

### Phrases to have ready
- "Metrics tell me something is wrong, traces tell me where, logs tell me why, profiles tell me which code."
- "I'd instrument with OpenTelemetry and route through a Collector so backends can change without code changes."
- "W3C traceparent propagates context across HTTP, gRPC and message headers; batch consumers use span links."
- "Head sampling is cheap but misses rare failures, so a Collector gateway does tail sampling to keep all errors and slow traces, with load balancing by trace ID."
- "RED metrics come from spans before sampling, so rates stay accurate."
- "Labels must be bounded: route templates, not raw URLs; user IDs go in traces, linked to metrics via exemplars."
- "SLIs are good events over valid events, measured close to the user; SLOs set targets and the error budget decides when to slow releases."
- "I page on multi-window burn rates against SLOs, not on CPU thresholds."
- "Sensitive data never goes into telemetry; the Collector redacts as a safety net."

---

## 17. Practice Questions (with short answers)

**Q1. What's the difference between monitoring and observability?**
Monitoring checks known failure modes with predefined dashboards/alerts; observability provides rich, correlated telemetry to investigate unknown failures by asking new questions without new code.

**Q2. RED vs USE?**
RED (rate, errors, duration) for request-driven services; USE (utilization, saturation, errors) for resources like CPU, disks, pools and queues. Golden signals add traffic and saturation for user-facing systems.

**Q3. Why prefer histograms over summaries or averages?**
Histograms are aggregatable across instances and allow percentile estimates; averages hide tail latency; summaries' precomputed quantiles can't be combined.

**Q4. What is cardinality and why does it matter?**
Number of unique time series (metric × label combinations). Unbounded labels (user IDs, raw URLs) explode series counts, cost and query latency. Keep labels bounded; put high-cardinality data in traces/logs.

**Q5. How does trace context propagate through a Kafka pipeline?**
Producer injects `traceparent` into message headers; consumer extracts it and starts a consumer span as a child or linked span (links for batches); continue propagation for downstream messages.

**Q6. Head vs tail sampling?**
Head: decided at trace start (cheap, consistent, misses rare errors). Tail: decided after the trace completes in a Collector (keeps errors/slow traces, needs buffering and trace-ID-aware load balancing).

**Q7. What does the OpenTelemetry Collector provide?**
Vendor-neutral receive/process/export pipelines: batching, memory limits, enrichment (k8s metadata), redaction, sampling, metric generation from spans, routing to multiple backends.

**Q8. How do you instrument AWS Lambda with OpenTelemetry without losing spans?**
Use an OTel/ADOT Lambda layer or Collector extension, force-flush providers before the handler returns, minimize cold start overhead, and propagate context from triggers (span links for SQS batches).

**Q9. Define SLI, SLO, SLA and error budget.**
SLI: measured ratio of good to valid events. SLO: target for the SLI over a window. SLA: contractual commitment with penalties. Error budget: 1 − SLO, the allowed unreliability.

**Q10. How much downtime does 99.9% allow per month?**
About 43 minutes per 30 days.

**Q11. What is burn-rate alerting?**
Alerting on how quickly the error budget is consumed, using multiple windows (e.g., 14.4× over 1 h and 5 min) to catch fast outages and slow burns with few false positives.

**Q12. Why alert on symptoms rather than causes?**
Users feel symptoms (errors, latency); causes (CPU, memory) may not affect users or may be one of many possible causes. Cause-based signals become tickets or dashboard context.

**Q13. How do you control observability costs?**
Bounded labels, log levels and sampling, trace head/tail sampling, dropping noisy telemetry (health checks), tiered retention, downsampling, routing via the Collector and modeling vendor pricing.

**Q14. How do you prevent PHI from leaking into telemetry?**
Use opaque IDs, disable capture of SQL parameters/bodies/headers, allow-list attributes, Collector redaction processors, separate audit pipelines, access controls and in-region storage.

**Q15. A dashboard shows p99 latency fine, but users complain. Why?**
SLIs measured at the wrong place (server vs LB/client), errors fast-failing and hiding latency, averaging percentiles across instances, sampling bias, or issues before the server (DNS/TLS/CDN). Measure close to users (gateway, RUM, synthetics).

---

## 18. One-Page Cheat Sheet

```
Monitoring = known failures; observability = ask new questions without new code
Signals: metrics (cheap, alerting), logs (detail), traces (where across services), profiles (which code),
         wide events (arbitrary slicing); correlate via trace_id + exemplars
Metrics: counter, up-down counter, gauge, histogram (explicit / exponential), summary (non-aggregatable)
         RED (services), USE (resources), golden signals (latency, traffic, errors, saturation), business KPIs
         bounded labels (route templates), no user/request IDs; never average percentiles
         pull (Prometheus) vs push (OTLP); cumulative vs delta temporality; PromQL rate/histogram_quantile
Logs: structured JSON, trace_id/span_id, consistent fields (semconv), levels, no secrets/PII/PHI,
      sample successes, tiered retention, audit logs separate & immutable
Traces: trace → spans (kind, attributes, events, links, status, resource); W3C traceparent/tracestate, baggage;
        propagate via HTTP/gRPC/message headers; span links for batches; route templates as span names
Sampling: head (probabilistic/parent-based), tail (Collector: errors, slow, baseline; LB exporter by trace ID);
          compute RED metrics before sampling (spanmetrics connector)
OpenTelemetry: API, SDK, instrumentation libs, auto/zero-code, semantic conventions, OTLP (4317/4318),
               Collector (receivers → processors → exporters, connectors, extensions), agent + gateway
.NET: ActivitySource/Activity, Meter, ILogger; AddOpenTelemetry().WithTracing/WithMetrics/WithLogging;
      Azure Monitor distro; auto-instrumentation; compile-time instrumentation for AOT/serverless
Lambda: Collector/ADOT layer, force flush before freeze, cold start cost, span links from SQS/SNS/Kinesis
Also: continuous profiling (Pyroscope), eBPF instrumentation, RUM (Core Web Vitals), synthetics
SLI = good/valid events (availability, latency threshold, freshness, correctness) measured near users
SLO targets: 99.9% ≈ 43 min/30d; 99.99% ≈ 4.3 min; error budget policy → release freeze when exhausted
Alerting: symptoms not causes; actionable pages; multi-window burn rates (14.4× 1h/5m, 6× 6h/30m, 1× 3d/6h)
          Alertmanager grouping/inhibition/silences; runbooks; tickets for cause signals
Incidents: IC/comms roles, severity levels, status pages, blameless postmortems, MTTD/MTTR, deploy markers
Cost: cardinality, log volume, trace volume, retention → sampling, dropping, tiering, Collector routing
Security: redact at source + Collector, allow-list attributes, no sensitive baggage, RBAC, residency, TLS/auth
Backends: Grafana LGTM, Prometheus/Mimir/Thanos, Jaeger, Elastic, Datadog, Honeycomb, Azure Monitor/App Insights,
          CloudWatch/X-Ray, SigNoz
```

---

### Suggested next topics (in order)
1. Security architecture (OAuth 2.1/OIDC, zero trust, secrets management, encryption, multi-tenancy isolation)
2. Storage engines & database internals (B-trees vs LSM-trees, WAL, MVCC)
3. Deployment & release engineering (CI/CD, canary, blue/green, feature flags, progressive delivery)
4. Multi-region & disaster recovery architecture (RPO/RTO, active-active, cells)
5. Classic system design walkthroughs (metrics monitoring system, distributed tracing system design, notification system)
