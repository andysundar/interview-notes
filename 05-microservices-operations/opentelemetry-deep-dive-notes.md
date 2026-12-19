# OpenTelemetry Deep Dive — System Design Notes

> Goal: understand OpenTelemetry (OTel) end to end — the data model, context propagation, SDK internals, the Collector, sampling, Kubernetes and serverless deployment, and the operational traps — well enough to design an organization-wide telemetry platform and defend it in a Staff/Principal interview.
>
> Progression: **What OTel is → Signals & data model → Context propagation → Resources & semantic conventions → API vs SDK → Ways to instrument → .NET in practice → Metrics deep dive → Configuration → OTLP → Collector architecture → Deployment patterns → Sampling → Transformation & redaction (OTTL) → Kubernetes → Serverless/Lambda → Logs → GenAI & agents → Pipeline reliability → Security → Migrating from vendor agents → Troubleshooting → Interview Q&A → Cheat sheet**
>
> Status information is current as of **December 2026**; check the OTel status pages before relying on any "development" feature.
>
> Related notes: `observability-system-design-notes.md` (metrics/logs/traces concepts, SLOs, burn-rate alerting), `observability-at-scale-organization-notes.md` (operating model, standards, cost governance, rollout plan), `12-systems-papers/google-systems-papers-notes.md` (Dapper, Monarch), `11-k8s/k8s.md`.

---

## Table of Contents

**Part 1 — Concepts**
1. [What OpenTelemetry Is (and Isn't)](#1-what-opentelemetry-is-and-isnt)
2. [Signals & Data Model](#2-signals--data-model)
3. [Context Propagation](#3-context-propagation)
4. [Resources & Semantic Conventions](#4-resources--semantic-conventions)

**Part 2 — Instrumentation**
5. [API vs SDK Architecture](#5-api-vs-sdk-architecture)
6. [Ways to Instrument](#6-ways-to-instrument)
7. [.NET in Practice](#7-net-in-practice)
8. [Metrics Deep Dive](#8-metrics-deep-dive)
9. [SDK Configuration](#9-sdk-configuration)

**Part 3 — The Pipeline**
10. [OTLP — The Protocol](#10-otlp--the-protocol)
11. [Collector Architecture](#11-collector-architecture)
12. [Deployment Patterns](#12-deployment-patterns)
13. [Sampling](#13-sampling)
14. [Transformation & Redaction (OTTL)](#14-transformation--redaction-ottl)

**Part 4 — Production**
15. [Kubernetes](#15-kubernetes)
16. [Serverless & AWS Lambda](#16-serverless--aws-lambda)
17. [Logs Strategy](#17-logs-strategy)
18. [GenAI & Agent Observability](#18-genai--agent-observability)
19. [Pipeline Reliability & Self-Monitoring](#19-pipeline-reliability--self-monitoring)
20. [Security & Privacy](#20-security--privacy)
21. [Migrating from Vendor Agents](#21-migrating-from-vendor-agents)
22. [Troubleshooting](#22-troubleshooting)

**Part 5 — Interview Prep**
23. [Interview Q&A](#23-interview-qa)
24. [Cheat Sheet](#24-cheat-sheet)

---

# Part 1 — Concepts

## 1. What OpenTelemetry Is (and Isn't)

**What it is:** a vendor-neutral CNCF standard and toolkit for **generating, collecting and exporting telemetry** (traces, metrics, logs, profiles). Instrument once, send anywhere.

**What it isn't:** a backend. OTel doesn't store or visualize data; you send it to Jaeger/Tempo, Prometheus/Mimir, Elastic, Azure Monitor, Datadog, Grafana Cloud, Honeycomb, ClickHouse, etc.

```
┌──────────────────────── YOUR SERVICES ────────────────────────┐
│  App code ─► OTel API ─► OTel SDK (sampling, batching, export)│   or zero-code agents / eBPF (OBI)
└───────────────────────────────┬───────────────────────────────┘
                                │ OTLP (gRPC 4317 / HTTP 4318)
                                ▼
┌──────────────────────── OTEL COLLECTOR ───────────────────────┐
│ receivers ─► processors (enrich, filter, sample, redact,      │
│              batch) ─► exporters                              │
└──────────────┬──────────────────┬──────────────────┬──────────┘
               ▼                  ▼                  ▼
         Traces backend     Metrics backend     Logs backend      (any vendor or open source)
```

### Components
| Component | Purpose |
|---|---|
| **Specification** | Cross-language rules for API, SDK, data model, protocol |
| **Semantic conventions** | Standard names for attributes, spans, metrics (`http.request.method`, `db.system.name`) |
| **API** | What libraries and apps call; a no-op unless an SDK is installed |
| **SDK** | Implementation: sampling, processing, aggregation, exporting |
| **Instrumentation libraries** | Ready-made instrumentation for frameworks (ASP.NET Core, HttpClient, gRPC, Kafka, SQL) |
| **Zero-code instrumentation** | Agents/auto-instrumentation (Java agent, .NET auto-instrumentation, Python/Node), eBPF (OBI) |
| **OTLP** | Wire protocol for all signals |
| **Collector** | Vendor-agnostic pipeline: receive, process, export |
| **Operator** | Kubernetes operator for Collectors and auto-instrumentation injection |
| **OpAMP** | Protocol for remote management of agents/Collectors (fleet config, health) |

### Maturity snapshot (December 2026)
| Area | Status |
|---|---|
| Traces, metrics, logs (spec + OTLP) | Stable (logs API/SDK maturity varies by language) |
| **Profiles** (4th signal) | **Public alpha** since March 2026 (OTLP format, Collector pipeline support, eBPF profiler); not for critical production use |
| **Declarative configuration** (YAML SDK config) | Schema **stable** (1.0.0) in 2026; language implementations rolling out |
| **OBI** (OpenTelemetry eBPF Instrumentation, ex-Grafana Beyla) | **v1.0.0** in 2026 |
| Semantic conventions: HTTP, database, RPC (core), Kubernetes | Stable (Kubernetes conventions stable in semconv v1.42.0, June 2026) |
| **GenAI semantic conventions** | **Development**; moved to a separate `semantic-conventions-genai` repo in June 2026 |
| Span Event API | **Deprecated** in 2026 in favor of emitting events through the Logs API |
| Collector | Core modules and many components stable (e.g., OTTL v1, k8sattributes v1.0.0); distributions still versioned 0.x |

---

## 2. Signals & Data Model

### Traces
```
TRACE  trace_id = 4bf92f3577b34da6a3ce929d0e0e4736
│
├── SPAN "GET /patients/{id}"   kind=SERVER   span_id=a1  parent=—   status=Unset   180 ms
│   attributes: http.request.method=GET, http.route=/patients/{id}, http.response.status_code=200
│   ├── SPAN "SELECT patients"   kind=CLIENT   span_id=b2  parent=a1                 40 ms
│   │     db.system.name=postgresql, db.operation.name=SELECT
│   └── SPAN "POST fhir/Observation" kind=CLIENT span_id=c3 parent=a1                120 ms
│         ├─ (remote) SPAN in fhir-service kind=SERVER parent=c3 …
│
└── LINK (from a batch-consumer span to the producer spans it processed)
```

| Span field | Meaning |
|---|---|
| `trace_id` (16 bytes), `span_id` (8 bytes), `parent_span_id` | Identity and tree structure |
| Name | Low-cardinality operation name (`GET /patients/{id}`, never the raw URL with IDs) |
| **Kind** | `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`, `INTERNAL` → backends derive service maps and RED metrics |
| Start/end timestamps | Duration |
| Attributes | Key-values following semantic conventions |
| **Status** | `Unset` (default), `Ok` (explicitly), `Error` (with description) |
| Events | Timestamped annotations (e.g., exceptions); new code should emit events via the **Logs API** |
| **Links** | Relate spans across traces (batch processing, fan-in, async follow-ups) |

### Metrics
Measurements aggregated into time series: **Counter, UpDownCounter, Histogram, Gauge** (synchronous) and **Observable** variants (callbacks). Details in §8.

### Logs
OTel doesn't ask you to replace your logging library. It **bridges** existing loggers (ILogger, Log4j, SLF4J, Python logging) into the OTel log data model, adding `trace_id`/`span_id`, resource and severity. Events (structured, named occurrences) are logs with an event name.

### Profiles (alpha)
Sampled stack traces (CPU, memory) in a pprof-compatible OTLP format, linkable to `trace_id`/`span_id` → "show me the code that ran during this slow span".

### Baggage
Key-value pairs propagated with context across services (e.g., `tenant.id=42`, `synthetic=true`). **Not** automatically added to telemetry; you copy selected baggage into attributes (e.g., with a span processor). Never put secrets or PII in baggage: it's sent to every downstream service, including third parties.

### Correlation across signals
```
Trace span ──(trace_id/span_id on log records)──► Logs
   │
   └──(exemplars: sample trace_ids attached to histogram buckets)──► Metrics
Resource attributes (service.name, k8s.pod.name …) are shared by all signals → pivot between them
```

---

## 3. Context Propagation

**What it is:** carrying trace context (and baggage) across process boundaries so spans from different services join one trace.

### W3C Trace Context (default)
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
             │  trace-id (32 hex)                parent-id (16 hex) flags (01 = sampled)
             version
tracestate:  vendor1=opaque,ot=th:8     ← vendor/OTel-specific data (e.g., sampling threshold)
baggage:     tenant.id=42,synthetic=true
```

### How it flows
```
Service A                                        Service B
┌─────────────────────────────┐                  ┌──────────────────────────────┐
│ active span (trace T, span S)│                  │ propagator EXTRACTS headers  │
│ HttpClient instrumentation  │ ── HTTP request ─►│ → new SERVER span, parent = S│
│ propagator INJECTS headers  │   traceparent     │ → becomes the active context │
└─────────────────────────────┘                  └──────────────────────────────┘
In-process: context is stored in an ambient "current context"
            (.NET: Activity.Current via AsyncLocal; Java: ThreadLocal/Context; Go: context.Context)
```

### Propagation across asynchronous boundaries
| Boundary | How |
|---|---|
| HTTP / gRPC | Headers / metadata (automatic with instrumentation libraries) |
| **Kafka, Service Bus, SQS, RabbitMQ** | Inject into **message headers/properties**; consumer extracts → `CONSUMER` span; for batches, use **links** to each producer context |
| Background jobs / queues in DB | Store `traceparent` with the job record |
| Thread pools / async code | Runtime context flows automatically if you don't break it (avoid starting work on raw threads without context) |
| Across untrusted boundaries | Strip or restart incoming context at the edge (don't trust external trace IDs or baggage blindly) |

**Other propagators:** B3 (Zipkin), Jaeger, AWS X-Ray, OT-trace. Configure several during migrations (`OTEL_PROPAGATORS=tracecontext,baggage,b3multi`).

**Most common cause of broken traces:** a hop that doesn't propagate (custom HTTP client, message broker without header injection, an API gateway/proxy that drops headers, a language without instrumentation).

---

## 4. Resources & Semantic Conventions

### Resource = "who produced this telemetry"
Attributes attached to **every** signal from a process.

| Attribute | Example | Why it matters |
|---|---|---|
| **`service.name`** | `patient-api` | Primary grouping in every backend (mandatory in practice) |
| `service.version` | `1.14.2` | Compare releases, canary analysis |
| `service.namespace` | `clinical` | Group services |
| `service.instance.id` | Pod UID / unique ID | Distinguish instances |
| `deployment.environment.name` | `prod` | Separate environments (renamed from `deployment.environment`) |
| `cloud.provider`, `cloud.region` | `azure`, `westeurope` | Location |
| `k8s.namespace.name`, `k8s.pod.name`, `k8s.deployment.name` | — | Kubernetes context (often added by the Collector) |
| `host.name`, `container.id`, `process.runtime.name` | — | Infrastructure correlation |

Resource detectors add cloud/host/container attributes automatically (SDK detectors or the Collector's `resourcedetection` processor).

### Semantic conventions
Standard attribute names make telemetry portable across languages and vendors.

| Domain | Examples |
|---|---|
| HTTP | `http.request.method`, `http.route`, `http.response.status_code`, `url.full`, `server.address` |
| Database | `db.system.name`, `db.namespace`, `db.operation.name`, `db.query.text` (sanitized) |
| Messaging | `messaging.system`, `messaging.destination.name`, `messaging.operation.type` |
| RPC | `rpc.system`, `rpc.service`, `rpc.method` |
| Exceptions | `exception.type`, `exception.message`, `exception.stacktrace` |
| GenAI (development) | `gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens` |

**Stability and migrations:** conventions move from Development → Release Candidate → Stable. When names change (e.g., the 2023 HTTP rename `http.method` → `http.request.method`), instrumentations support an opt-in transition: `OTEL_SEMCONV_STABILITY_OPT_IN=http/dup` emits old and new names during migration, then `http` emits only the new ones. Plan dashboard and alert migrations accordingly.

**Org-specific attributes:** use a namespaced prefix (`acme.tenant.id`, `acme.feature.flag`) and document them in a shared registry, so teams don't invent `tenantId`, `tenant_id` and `TenantID`.

---

# Part 2 — Instrumentation

## 5. API vs SDK Architecture

```
               APPLICATION / LIBRARIES
                       │ call
                       ▼
               ┌───────────────┐   Libraries depend ONLY on the API → no SDK conflicts,
               │   OTel API    │   no-op when the app doesn't install an SDK
               └───────┬───────┘
                       │ implemented by
┌──────────────────────▼─────────────────────────────────────────────────────┐
│ SDK                                                                        │
│ TRACES:  TracerProvider ─► Sampler ─► SpanProcessor(s) ─► SpanExporter      │
│          (resource)        (head)     Batch (default)     OTLP / console    │
│                                       or Simple (sync)                      │
│ METRICS: MeterProvider ─► Views (rename, drop, buckets, attribute filter)   │
│          ─► Aggregation ─► MetricReader (periodic push / Prometheus pull)   │
│          ─► MetricExporter                                                  │
│ LOGS:    LoggerProvider ─► LogRecordProcessor (batch) ─► LogRecordExporter  │
│ CONTEXT & PROPAGATORS (TextMap: tracecontext, baggage, …)                   │
└────────────────────────────────────────────────────────────────────────────┘
```

| Concept | Key point |
|---|---|
| **Provider per signal** | Configured once at startup; holds the resource |
| **Batch processor** | Buffers spans/logs and exports asynchronously; settings: max queue size, batch size, schedule delay, export timeout. When the queue is full, **data is dropped** (by design, to protect the app) |
| Simple processor | Exports synchronously per span: only for debugging |
| Exporter | OTLP is the default choice; console/debug for local development |
| **Shutdown/flush** | Call `ForceFlush`/`Shutdown` on exit (critical for short-lived processes and Lambda) |
| Library rule | Libraries use the API only; applications own SDK configuration |

---

## 6. Ways to Instrument

| Approach | How | Pros | Cons |
|---|---|---|---|
| **Zero-code agents** | Java agent, .NET auto-instrumentation (CLR profiler + startup hooks), Python/Node auto-instrumentation | Fast coverage, no code changes | Less control; startup overhead; version coupling |
| **eBPF (OBI)** | Out-of-process, protocol-level capture of HTTP/gRPC/SQL/Redis/Kafka from the kernel | Works for any language incl. compiled binaries; no restarts in many cases | Limited depth (no business attributes); Linux only; needs privileges |
| **Instrumentation libraries** | Add packages for frameworks (ASP.NET Core, HttpClient, EF Core, gRPC, Kafka) | Standard spans/metrics, controlled | Needs SDK setup code |
| **Native instrumentation** | Frameworks emit OTel-compatible telemetry themselves (.NET `System.Diagnostics`, many cloud SDKs) | Best fidelity, no wrappers | Coverage varies |
| **Manual instrumentation** | Your own spans, attributes, metrics, events | Business context (tenant, order type, outcome) | Effort; consistency requires standards |
| **Compile-time / source generation** | Generate instrumentation at build time (e.g., Roslyn source generators in .NET, Go compile-time instrumentation) | No runtime reflection or profiler; good for cold starts (Lambda) and AOT | Build tooling to maintain |

**Recommended layering:** platform-provided zero-code or library instrumentation for breadth → manual spans and attributes for business meaning → eBPF for services you can't change.

---

## 7. .NET in Practice

.NET implements the OTel API through **built-in** `System.Diagnostics` types; the OTel .NET SDK plugs into them.

| OTel concept | .NET type |
|---|---|
| Tracer | `ActivitySource` |
| Span | `Activity` |
| Span kind | `ActivityKind` |
| Attributes | `activity.SetTag(...)` |
| Status | `activity.SetStatus(ActivityStatusCode.Error, "...")` |
| Meter / instruments | `System.Diagnostics.Metrics.Meter`, `Counter<T>`, `Histogram<T>`, `UpDownCounter<T>`, `Gauge<T>`, observable variants |
| Logs | `ILogger` (bridged by the OTel logging provider) |
| Context | `Activity.Current` (AsyncLocal) |

### Setup (ASP.NET Core)
```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r
        .AddService(serviceName: "patient-api", serviceVersion: "1.14.2")
        .AddAttributes(new[] { new KeyValuePair<string, object>("deployment.environment.name", "prod") }))
    .WithTracing(t => t
        .AddSource("PatientApi")                       // your ActivitySource name(s)
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation())
    .WithMetrics(m => m
        .AddMeter("PatientApi")                        // your Meter name(s)
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation())
    .WithLogging()
    .UseOtlpExporter();                                // one OTLP exporter for all signals (env-configurable)
```

### Manual spans and metrics
```csharp
public sealed class AppointmentService
{
    private static readonly ActivitySource Source = new("PatientApi");
    private static readonly Meter Meter = new("PatientApi");
    private static readonly Counter<long> Booked =
        Meter.CreateCounter<long>("appointments.booked", unit: "{appointment}");
    private static readonly Histogram<double> BookingDuration =
        Meter.CreateHistogram<double>("appointments.booking.duration", unit: "s");

    public async Task<Appointment> BookAsync(BookingRequest req, CancellationToken ct)
    {
        using var activity = Source.StartActivity("BookAppointment", ActivityKind.Internal);
        activity?.SetTag("acme.tenant.id", req.TenantId);
        activity?.SetTag("acme.appointment.type", req.Type);   // low-cardinality business context
        var sw = Stopwatch.StartNew();
        try
        {
            var result = await _repo.BookAsync(req, ct);
            Booked.Add(1, new("acme.appointment.type", req.Type), new("outcome", "booked"));
            return result;
        }
        catch (SlotTakenException ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, "slot taken");
            activity?.AddException(ex);
            Booked.Add(1, new("acme.appointment.type", req.Type), new("outcome", "conflict"));
            throw;
        }
        finally
        {
            BookingDuration.Record(sw.Elapsed.TotalSeconds, new KeyValuePair<string, object?>("acme.appointment.type", req.Type));
        }
    }
}
```
`StartActivity` returns `null` when nothing listens or the trace isn't sampled. Always use `?.` and avoid expensive attribute computation unless `activity.IsAllDataRequested`.

### .NET specifics to remember
- ASP.NET Core and `HttpClient` (in recent .NET versions) emit **built-in metrics** following semantic conventions (e.g., `http.server.request.duration`).
- **Zero-code option:** OpenTelemetry .NET auto-instrumentation (environment variables + CLR profiler) for apps you can't modify.
- **Native AOT and Lambda:** avoid reflection-heavy setup; source-generated instrumentation helps cold starts.
- Use the **Azure Monitor OpenTelemetry distro** or a vendor distro if mandated, but keep OTLP + Collector as the default path for portability.

---

## 8. Metrics Deep Dive

### Instruments
| Instrument | Sync/async | Use for | Example |
|---|---|---|---|
| **Counter** | Sync | Monotonic increasing totals | Requests, errors, bytes sent |
| **UpDownCounter** | Sync | Values going up and down | Active connections, queue items in flight |
| **Histogram** | Sync | Distributions (latency, sizes) | Request duration |
| **Gauge** | Sync | Current value set at a point in time | Temperature reading, config value |
| ObservableCounter | Async (callback) | Monotonic values read from elsewhere | CPU time from the OS |
| ObservableUpDownCounter | Async | Up/down values read periodically | Memory in use, pool size |
| ObservableGauge | Async | Sampled current value | Queue depth, thread count |

### Aggregation & temporality
```
CUMULATIVE temporality (Prometheus style):  t1: 100   t2: 150   t3: 210   (total since start)
DELTA temporality:                          t1: 100   t2:  50   t3:  60   (since last export)

Choose per backend: Prometheus/Mimir expect cumulative; some vendors prefer delta.
Delta is cheaper for SDK memory (no need to remember every series forever);
cumulative is robust to lost exports. Set with
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE = cumulative | delta | lowmemory
```

### Histograms
| Type | Detail |
|---|---|
| Explicit-bucket histogram | Fixed boundaries; choose buckets around your SLO thresholds (e.g., 0.1, 0.25, 0.5, 1, 2.5 s) |
| **Exponential histogram** | Buckets scale automatically with high resolution and bounded size → accurate percentiles without hand-tuned buckets (if your backend supports it) |

### Exemplars
Sample measurements stored with the `trace_id`/`span_id` of the active span. Click a latency spike on a dashboard → jump to an example trace.

### Views (SDK-side reshaping)
- Rename metrics, change histogram buckets, **drop attributes** (reduce cardinality), drop whole instruments.
- Example: drop `user.id` from all metrics; switch `http.server.request.duration` to exponential buckets.

### Cardinality — the #1 metrics cost and stability problem
```
series = metric × unique combinations of attribute values
http.server.request.duration × 40 routes × 5 methods × 8 status codes × 300 pods ≈ 480,000 series
Add user.id (1M values) → hundreds of billions of potential series → backend meltdown
```
| Control | Where |
|---|---|
| Never use unbounded values (IDs, emails, raw URLs, timestamps) as metric attributes | Code review, lint rules |
| Use `http.route` templates, not paths | Instrumentation |
| SDK **cardinality limits** (default ~2,000 series per metric; overflow goes to a special overflow series) | SDK |
| Views to drop attributes | SDK |
| `transform`/`filter`/`attributes` processors, metric budgets per team | Collector |
| High-cardinality detail belongs in **traces/logs**, not metrics | Design rule |

---

## 9. SDK Configuration

### Environment variables (universal)
```bash
OTEL_SERVICE_NAME=patient-api
OTEL_RESOURCE_ATTRIBUTES=service.version=1.14.2,deployment.environment.name=prod,service.namespace=clinical
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-agent:4318       # local agent Collector
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf                # or grpc (port 4317)
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.10                             # 10% of new root traces
OTEL_PROPAGATORS=tracecontext,baggage
OTEL_METRIC_EXPORT_INTERVAL=60000                        # ms
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=cumulative
OTEL_SEMCONV_STABILITY_OPT_IN=http,database
OTEL_SDK_DISABLED=false                                  # kill switch
```

### Declarative configuration (YAML, stable schema)
One file configures all signals consistently across languages; selected with `OTEL_CONFIG_FILE`.
```yaml
file_format: "1.0"
resource:
  attributes:
    - name: service.name
      value: patient-api
tracer_provider:
  sampler:
    parent_based:
      root:
        trace_id_ratio_based:
          ratio: 0.1
  processors:
    - batch:
        exporter:
          otlp_http:
            endpoint: http://otel-agent:4318/v1/traces
meter_provider:
  readers:
    - periodic:
        interval: 60000
        exporter:
          otlp_http:
            endpoint: http://otel-agent:4318/v1/metrics
```
(Exact keys follow the opentelemetry-configuration schema; check your language's support status.)

**Platform rule:** apps set only identity (service name/version) and business instrumentation. Endpoints, sampling and exporters are injected by the platform (environment variables, declarative config, Kubernetes Operator) so they can change without code releases.

---

# Part 3 — The Pipeline

## 10. OTLP — The Protocol

| Aspect | Detail |
|---|---|
| Transports | **gRPC** (port 4317) and **HTTP** (port 4318; `/v1/traces`, `/v1/metrics`, `/v1/logs`, `/v1development/profiles`) |
| Encoding | Protobuf (default); JSON over HTTP for debugging/browsers |
| Compression | gzip (recommended for anything crossing networks) |
| Retries | Exponential backoff on retryable errors (`UNAVAILABLE`, HTTP 429/503 with `Retry-After`) |
| **Partial success** | Server can accept some items and report how many were rejected and why |
| Auth | Headers (`OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer …"`), mTLS |
| Structure | Resource → Scope (instrumentation library + version) → items (spans/points/log records) → efficient grouping |

**gRPC vs HTTP:** gRPC is efficient for steady high-volume streams between Collectors; HTTP/protobuf is easier through proxies, load balancers and firewalls and works in browsers and serverless. Many platforms standardize on HTTP from apps and gRPC between Collector tiers.

---

## 11. Collector Architecture

```
┌─────────────────────────────────── COLLECTOR ───────────────────────────────────┐
│ EXTENSIONS: health_check · pprof · zpages · file_storage · auth (oauth2/bearer)  │
│             · opamp (fleet management)                                           │
│                                                                                  │
│ PIPELINE traces:   RECEIVERS ──► PROCESSORS (ordered) ──► EXPORTERS              │
│                    otlp          memory_limiter            otlp (vendor/tier 2)  │
│                    zipkin        k8sattributes             loadbalancing         │
│                                  resourcedetection         debug                 │
│                                  transform / redaction                           │
│                                  tail_sampling                                   │
│                                  batch                                           │
│ PIPELINE metrics:  otlp, prometheus, hostmetrics, kubeletstats ─► … ─► prometheusremotewrite / otlp
│ PIPELINE logs:     otlp, filelog ─► … ─► otlp / elasticsearch / loki-compatible  │
│                                                                                  │
│ CONNECTORS join pipelines: traces ─► spanmetrics / servicegraph ─► metrics       │
│                            routing (send tenant A's data to pipeline A)          │
└──────────────────────────────────────────────────────────────────────────────────┘
```

| Component type | Role | Common examples |
|---|---|---|
| **Receivers** | Ingest data (push or pull) | `otlp`, `prometheus` (scrape), `filelog`, `hostmetrics`, `kubeletstats`, `k8s_cluster`, `k8sobjects`, `kafka`, `jaeger`, `zipkin` |
| **Processors** | Transform in order | `memory_limiter`, `batch`, `k8sattributes`, `resourcedetection`, `resource`, `attributes`, `transform` (OTTL), `filter`, `redaction`, `tail_sampling`, `probabilistic_sampler`, `cumulativetodelta` |
| **Exporters** | Send out | `otlp`, `otlphttp`, `prometheusremotewrite`, `prometheus`, `kafka`, `loadbalancing`, `file`, `debug`, vendor exporters |
| **Connectors** | Exporter of one pipeline + receiver of another | `spanmetrics` (RED metrics from spans), `servicegraph`, `routing`, `count`, `forward` |
| **Extensions** | Non-pipeline capabilities | `health_check`, `zpages`, `pprof`, `file_storage` (persistent queues), auth extensions, `opamp` |

### Example configuration (agent → gateway)
```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }

processors:
  memory_limiter:            # FIRST: refuse data before the process runs out of memory
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20
  k8sattributes: {}          # add pod/namespace/deployment metadata
  resourcedetection:
    detectors: [env, system, azure, aks]
  transform:
    trace_statements:
      - context: span
        statements:
          - delete_key(attributes, "http.request.header.authorization")
  batch:                     # near the END: efficient export
    send_batch_size: 8192
    timeout: 5s

exporters:
  otlp/gateway:
    endpoint: otel-gateway.observability.svc:4317
    sending_queue:
      enabled: true
      storage: file_storage  # persistent queue survives restarts
    retry_on_failure:
      enabled: true

extensions:
  health_check: {}
  file_storage:
    directory: /var/lib/otelcol/queue

service:
  extensions: [health_check, file_storage]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, resourcedetection, transform, batch]
      exporters: [otlp/gateway]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, resourcedetection, batch]
      exporters: [otlp/gateway]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, resourcedetection, batch]
      exporters: [otlp/gateway]
```

**Processor order rule of thumb:** `memory_limiter` → enrichment (`k8sattributes`, `resourcedetection`) → filtering/redaction/transform → sampling → `batch`.

### Distributions
| Distribution | Contents |
|---|---|
| Core (`otelcol`) | Small set of core components |
| **Contrib** (`otelcol-contrib`) | Almost everything; convenient but large attack surface |
| K8s / OTLP distros | Curated sets for Kubernetes or OTLP-only forwarding |
| **Custom build (OCB, OpenTelemetry Collector Builder)** | Only the components you need → smaller binary, fewer CVEs: recommended for production platforms |
| Vendor distros | AWS ADOT, Splunk, Grafana Alloy, Elastic, etc. |

---

## 12. Deployment Patterns

```
1. NO COLLECTOR        app ──OTLP──► backend
                        simplest; but app-side retries/buffering, vendor config in every app

2. AGENT               app ──► Collector on the same host (DaemonSet / sidecar) ──► backend
                        local, cheap hops; host/K8s enrichment; offloads the app quickly

3. GATEWAY             apps ──► load balancer ──► Collector pool (Deployment) ──► backends
                        central policy: auth, sampling, redaction, routing, secrets in one place

4. AGENT + GATEWAY     apps ─► agents (enrich, batch) ─► gateway tier 1 (loadbalancing exporter
   (recommended at        by trace_id) ─► gateway tier 2 (tail sampling, redaction, routing)
    scale)               ─► backends
```

| Pattern | Use when |
|---|---|
| No Collector | Prototypes, tiny systems |
| Agent | Kubernetes/VMs: host metrics, log files, K8s metadata, fast local export |
| Gateway | Central control, multiple backends, secrets management, egress control |
| **Agent + gateway** | Large organizations; **required for tail sampling** (all spans of a trace must reach the same instance) |
| Sidecar | Per-Pod isolation or special per-app processing; more overhead than a DaemonSet |

### Scaling the gateway
- Stateless processors scale horizontally behind a load balancer.
- **Stateful processing** (tail sampling, span-to-metrics per trace, cumulative-to-delta) needs **sticky routing**: the `loadbalancing` exporter hashes `trace_id` (or service/metric identity) to a fixed backend Collector instance.
- Autoscale on CPU/memory and on queue/refused metrics; give each tier headroom for traffic spikes.
- **OpAMP** lets a management server push config, watch health and upgrade Collector fleets.

---

## 13. Sampling

### Head sampling (decided at the start of the trace, in the SDK)
| Sampler | Behavior |
|---|---|
| `always_on` / `always_off` | Keep all / none |
| `traceidratio` | Keep a fraction based on trace ID (deterministic per trace) |
| **`parentbased_traceidratio`** | Root spans sampled by ratio; children follow the parent's decision → **complete traces** across services (the default choice) |
| Rate-limiting / custom samplers | Per-route rules (e.g., always sample `/checkout`, drop `/health`) |

Newer spec work on **consistent probability sampling** encodes the sampling threshold in `tracestate` (`ot=th:…`) so downstream components can estimate counts and combine sampling stages correctly.

### Tail sampling (decided after the trace completes, in the Collector)
```
All spans ─► tier-1 gateway ──loadbalancing exporter (hash trace_id)──► tier-2 gateway instance
                                                                         │ buffer spans by trace
                                                                         │ wait decision_wait (e.g., 10 s)
                                                                         ▼
                                    policies: keep if status=ERROR
                                              keep if latency > 2 s
                                              keep if attribute acme.tenant.tier = "enterprise"
                                              keep 5% of everything else (probabilistic)
                                              rate-limit per service
```

| | Head sampling | Tail sampling |
|---|---|---|
| Where | SDK (app) | Collector gateway |
| Sees | Only the start of the trace | The whole trace (errors, latency) |
| Cost | Cheapest: unsampled spans are never created/exported | Must transmit and buffer **all** spans first |
| Keeps rare errors/slow traces | No (only by chance) | **Yes** |
| Complexity | Low | High: sticky routing, memory sizing, late spans |

**Common production combination:** head-sample generously (or 100%) at the SDK, then tail-sample in the gateway to keep all errors and slow traces plus a small baseline; generate **RED metrics before sampling** (spanmetrics connector or SDK metrics) so metrics stay accurate.

**Sampling metrics vs traces:** never compute request counts from sampled traces unless the sampling rate is recorded and adjusted for.

---

## 14. Transformation & Redaction (OTTL)

**OTTL (OpenTelemetry Transformation Language)** is the Collector's language for modifying telemetry; it reached **v1 (stable)** in 2026 for traces, metrics and logs.

```yaml
processors:
  transform:
    error_mode: ignore
    trace_statements:
      - context: span
        statements:
          # normalize a legacy attribute name
          - set(attributes["acme.tenant.id"], attributes["tenantId"]) where attributes["tenantId"] != nil
          - delete_key(attributes, "tenantId")
          # mask emails anywhere in db.query.text
          - replace_pattern(attributes["db.query.text"], "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+", "****")
    log_statements:
      - context: log
        statements:
          - set(severity_text, "ERROR") where severity_number >= SEVERITY_NUMBER_ERROR
  filter/drop-health:
    error_mode: ignore
    traces:
      span:
        - attributes["http.route"] == "/healthz"
  redaction:
    allow_all_keys: true
    blocked_values:
      - "\\b\\d{3}-\\d{2}-\\d{4}\\b"     # SSN-like patterns
      - "\\b(?:\\d[ -]*?){13,16}\\b"     # card-number-like patterns
```

| Use case | Processor |
|---|---|
| Rename/normalize attributes, fix units, set severity | `transform` |
| Drop noise (health checks, debug logs, unused metrics) | `filter` |
| Mask/remove PII | `transform`, `redaction`, `attributes` |
| Route by tenant/team/environment | `routing` connector |
| Add static attributes | `resource`, `attributes` |

---

# Part 4 — Production

## 15. Kubernetes

```
┌─────────────────────────────── CLUSTER ────────────────────────────────┐
│ OpenTelemetry OPERATOR                                                 │
│  • OpenTelemetryCollector CRs → manages agent DaemonSet + gateway      │
│  • Instrumentation CR → injects auto-instrumentation into Pods via     │
│    annotation: instrumentation.opentelemetry.io/inject-dotnet: "true"  │
│  • Target Allocator → shards Prometheus scrape targets across          │
│    Collector replicas                                                  │
│                                                                        │
│ NODE (each)                                                            │
│  Pods ──OTLP──► AGENT Collector (DaemonSet, hostPort or node-local svc) │
│                   receivers: otlp, filelog (/var/log/pods),            │
│                              kubeletstats, hostmetrics                 │
│                   processors: k8sattributes, resourcedetection, batch  │
│                              │                                         │
│ GATEWAY Collector (Deployment + HPA) ◄───────────────────┘              │
│   k8s_cluster / k8sobjects receivers (one instance, cluster events),   │
│   tail sampling, redaction, routing ──► backends                       │
└────────────────────────────────────────────────────────────────────────┘
```

| Concern | Practice |
|---|---|
| K8s metadata | `k8sattributes` processor (reached **v1.0.0** in 2026) adds pod, namespace, deployment, node, labels/annotations; needs RBAC to read Pods/ReplicaSets |
| Container logs | `filelog` receiver on the agent parses CRI log format from `/var/log/pods` |
| Node/pod metrics | `kubeletstats` (agent) + `k8s_cluster` (single gateway replica, or leader election) |
| App endpoint | Send to the node-local agent (downward API `status.hostIP` or an internal traffic policy Service) |
| Prometheus metrics | `prometheus` receiver with the Operator's **Target Allocator** to spread scrapes |
| Auto-instrumentation | `Instrumentation` CR + Pod annotations per language (.NET, Java, Python, Node, Go via eBPF) |
| Resources | Set requests/limits; `memory_limiter` must be below the container limit; watch OOMKills of Collectors |
| Security | Least-privilege RBAC, restricted Pod Security, custom slim Collector builds |

---

## 16. Serverless & AWS Lambda

```
Lambda execution environment
┌─────────────────────────────────────────────────────────────────┐
│ Function code + OTel SDK (or auto-instrumentation layer)        │
│        │ OTLP to localhost                                      │
│        ▼                                                        │
│ Collector as a LAMBDA EXTENSION (OTel / ADOT layer)             │
│   decouple processor → export AFTER the response is returned    │
└──────────────────────────────┬──────────────────────────────────┘
                               ▼  OTLP → gateway Collector / backend
```

| Challenge | Mitigation |
|---|---|
| **Cold start overhead** | Lightweight SDK setup, avoid reflection-heavy auto-instrumentation, compile-time/source-generated instrumentation, Native AOT where possible |
| Export delaying the response | Collector extension with the **decouple** processor; export after the invocation |
| Lost telemetry when the environment freezes | `ForceFlush` at the end of each invocation (or extension lifecycle hooks) |
| Context from triggers (API Gateway, SQS, SNS, EventBridge) | Extract `traceparent` from headers/message attributes; X-Ray propagator if mixing with AWS tracing |
| Cost per invocation | Sample at the head; send directly to a regional gateway Collector |
| Metrics model | Delta temporality or aggregation in the gateway (functions are short-lived) |

---

## 17. Logs Strategy

| Option | How | When |
|---|---|---|
| **SDK log bridge** | `ILogger`/Log4j/SLF4J → OTel logs → OTLP | New services; automatic trace correlation; structured attributes |
| **File/stdout collection** | Apps log JSON to stdout → `filelog` receiver parses, adds K8s metadata | Legacy apps, polyglot fleets, existing log shipping |
| Both (careful) | Avoid duplicates: pick one path per service |

**Correlation:** ensure `trace_id` and `span_id` appear on every log record (the SDK bridge does this automatically; for stdout logging, include them in the JSON format).

**Events:** structured, named occurrences (e.g., `appointment.booked`, GenAI events) are emitted through the Logs API with an event name, replacing span events in new instrumentation.

**Cost control:** severity-based sampling or filtering, dropping debug logs in production by default, shorter retention for verbose logs, converting repeated log lines into metrics.

---

## 18. GenAI & Agent Observability

| Item | Detail |
|---|---|
| Conventions | `gen_ai.*` spans, metrics and events for model calls, embeddings, tool execution and agents (`create_agent`, `invoke_agent`, `execute_tool`) — status **Development**; now maintained in the `semantic-conventions-genai` repository |
| Key attributes | `gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.agent.name`, `gen_ai.conversation.id` |
| Metrics | Token usage and operation duration histograms → cost and latency dashboards per model/agent/tenant |
| Prompts & completions | Opt-in content capture (usually as events/logs) — **sensitive data**: off by default, redacted, access-controlled, short retention |
| Agent traces | One trace per agent run: `invoke_agent` → LLM calls → `execute_tool` spans → sub-agent spans; links for async handoffs |
| Stability strategy | **Pin the convention version** your instrumentations emit; use the opt-in transition variables when upgrading; isolate dashboards from renames |

---

## 19. Pipeline Reliability & Self-Monitoring

**Design principle:** telemetry must never take down production, and losing some telemetry is acceptable; losing the application is not.

```
App SDK: bounded queue ─(full)─► drop + count          Collector: memory_limiter ─► refuse (backpressure)
          export async, timeouts                              sending_queue (memory or persistent)
                                                              retry_on_failure with backoff
                                                              ─► backend down? queue fills ─► drop oldest/refuse
```

| Signal to watch (Collector self-telemetry) | Meaning |
|---|---|
| `otelcol_receiver_accepted_*` / `refused_*` | Ingest volume; refusals = backpressure (often memory_limiter) |
| `otelcol_processor_dropped_*` / filtered counts | Data intentionally or unintentionally dropped |
| `otelcol_exporter_sent_*` / `send_failed_*` | Delivery success to backends |
| `otelcol_exporter_queue_size` vs `queue_capacity` | Backend slowness building up |
| CPU/memory, restarts, OOMKills | Sizing |
| SDK-side dropped spans/logs (runtime metrics/internal logs) | App queue too small or exporter too slow |

**Practices:**
- Dedicated **monitoring of the monitoring**: Collector metrics scraped into a separate, minimal pipeline/backend.
- Persistent queues (`file_storage`) on gateways that must survive restarts or backend outages.
- Load test the pipeline at peak + headroom; size tail-sampling memory for `traces/s × decision_wait × average trace size`.
- Version and roll out Collector config like code: validation (`otelcol validate`), canary Collectors, automatic rollback.

---

## 20. Security & Privacy

| Risk | Control |
|---|---|
| PII/PHI in attributes, logs, prompts, SQL text | Instrumentation hygiene (no payloads), sanitized `db.query.text`, Collector `redaction`/`transform`, allow-lists of attribute keys for regulated tenants |
| Secrets in headers (Authorization, cookies) | Don't capture headers by default; explicitly delete sensitive keys |
| Baggage leaking to third parties | Strip baggage at egress; never put secrets/PII in baggage |
| Untrusted incoming trace context | Restart traces at the public edge or validate; don't let external callers force sampling |
| Unauthenticated OTLP endpoints | mTLS or token auth (auth extensions) on gateways; network policies |
| Data residency | Route by region/tenant (`routing` connector) to in-region backends |
| Large Collector attack surface | Custom builds with only needed components, image scanning, non-root, read-only file systems |
| Retention & access | Shorter retention for sensitive signals, RBAC in backends, audit access to prompts/logs |

In healthcare, treat telemetry stores as systems that may hold PHI: BAAs/DPAs with vendors, encryption, access audit, and minimization by default.

---

## 21. Migrating from Vendor Agents

```
PHASE 1  Collector first     Deploy Collectors; receive existing vendor formats where possible
                             (e.g., vendor receivers, Prometheus, Zipkin) and export to the CURRENT vendor
PHASE 2  Dual-ship           Instrument with OTel SDKs; export OTLP to Collector → current vendor AND
                             new backend; compare span counts, latency percentiles, error rates
PHASE 3  Propagation bridge  Configure multiple propagators (tracecontext + vendor format) so
                             traces stay connected across migrated and unmigrated services
PHASE 4  Cut over by tier    Migrate dashboards, SLOs and alerts (semantic convention names differ!)
                             → switch exporters in the Collector → remove vendor agents
PHASE 5  Clean up            Remove dual propagation, old attributes, duplicate pipelines
```

| Pitfall | Mitigation |
|---|---|
| Broken traces between old and new services | Multiple propagators during migration |
| Different metric names/units/temporality | Mapping table; transform processor; recreate dashboards from OTel names |
| Losing vendor-specific features (APM profiling, RUM) | Inventory features first; keep vendor-specific pieces where needed |
| Performance regressions | Benchmark SDK overhead and cold starts (serverless) before broad rollout |
| Big-bang migration | Service-by-service with dual shipping and acceptance criteria |

---

## 22. Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| No telemetry at all | Wrong endpoint/protocol/port (4317 gRPC vs 4318 HTTP), SDK not initialized, `OTEL_SDK_DISABLED` | Debug/console exporter, Collector `debug` exporter, SDK internal logs (`OTEL_LOG_LEVEL` / .NET self-diagnostics) |
| Traces broken into pieces | Missing propagation at a hop (proxy, broker, custom client), different propagators | Inspect headers (`traceparent`), add message header injection, align `OTEL_PROPAGATORS` |
| Missing child spans | `ActivitySource` name not registered (`AddSource`), library not instrumented | Register sources/meters; add instrumentation packages |
| Spans dropped under load | SDK batch queue full, exporter too slow | Increase queue/batch size, export to a local agent, check Collector refusals |
| Metrics series explosion | High-cardinality attributes | Views to drop attributes, Collector filters, cardinality limits |
| Wrong rates/negative values | Temporality mismatch (delta vs cumulative), counter resets | Set temporality preference; `cumulativetodelta`/`deltatocumulative` processors |
| Collector OOMKilled | No/incorrect `memory_limiter`, tail-sampling buffers, large batches | Limiter below container limit, size tail sampling, scale out |
| Duplicate logs | Both SDK bridge and file collection enabled | Choose one path per service |
| Spans missing in serverless | No flush before freeze | `ForceFlush`, Lambda extension with decouple processor |

Useful tools: Collector `debug` exporter (verbosity: detailed), `zpages` extension (live pipeline/trace view), `pprof` extension, `otelcol validate`, telemetrygen (load generator for testing pipelines).

---

# Part 5 — Interview Prep

## 23. Interview Q&A

**Q1. Why OpenTelemetry instead of a vendor agent?**
Vendor neutrality (instrument once, change backends via Collector config), standard semantic conventions across languages, native support in frameworks and cloud SDKs, and central control of cost, sampling and privacy in the Collector. Trade-offs: more components to operate and some vendor-specific features may be missing.

**Q2. What's the difference between the API and the SDK?**
The API is what code calls and is a no-op without an SDK, so libraries can depend on it safely. The SDK, configured by the application, implements sampling, processing, aggregation and export.

**Q3. How does a trace cross from an HTTP service into Kafka and on to a consumer?**
The producer instrumentation injects `traceparent` into message headers within a `PRODUCER` span; the consumer extracts it and starts a `CONSUMER` span with that parent, or with links when processing batches from many producers.

**Q4. Head vs tail sampling — what would you deploy?**
Parent-based ratio sampling at the SDK for cost control, plus tail sampling in a gateway tier (routed by trace ID with the loadbalancing exporter) to keep every error and slow trace and a small baseline. RED metrics come from unsampled data via SDK metrics or the spanmetrics connector before sampling.

**Q5. Why use a Collector at all?**
Decouple apps from backends, offload retries/batching, enrich with K8s/cloud metadata, apply organization-wide policies (redaction, filtering, sampling, routing, auth) in one place, and change destinations without redeploying apps.

**Q6. How do you control metrics cost?**
Ban unbounded attributes, use route templates, SDK views and cardinality limits, Collector filters, per-team budgets, delta vs cumulative choice per backend, and put high-cardinality detail in traces/logs with exemplars linking them.

**Q7. How would you roll out OTel across 300 services?**
Platform-owned golden path: standard SDK setup packages per language, injected configuration, agent + gateway Collectors with OpAMP management, semantic convention registry for custom attributes, dual shipping during migration, dashboards/SLOs rebuilt on OTel names, pipeline self-monitoring and cost governance. See `observability-at-scale-organization-notes.md`.

**Q8. What can go wrong with tail sampling?**
All spans of a trace must reach the same instance (sticky routing), memory grows with traces/s × decision wait, late spans after the decision are lost or sampled inconsistently, and scaling events reshuffle routing. Size it, monitor it, and keep head sampling as a first-stage cost control.

**Q9. How do you avoid leaking PHI through telemetry?**
Instrument without payloads, sanitize DB statements, disable header/body capture by default, use Collector redaction and allow-lists, strip baggage at egress, route to in-region backends, restrict access and retention.

**Q10. What's new in OpenTelemetry recently?**
Profiles as a fourth signal (public alpha, 2026), stable declarative configuration, OBI eBPF instrumentation at v1.0, OTTL v1, stable Kubernetes conventions, deprecation of the span event API in favor of log-based events, and GenAI conventions moving to their own repository (still in development).

---

## 24. Cheat Sheet

```
WHAT       vendor-neutral spec + API + SDK + instrumentation + OTLP + Collector (+ Operator, OpAMP); not a backend
SIGNALS    traces (spans: kind, status, attributes, links) · metrics · logs (bridge existing loggers; events via Logs API) ·
           profiles (alpha 2026) · baggage (propagated, not auto-recorded; no PII)
CONTEXT    W3C traceparent 00-<trace 32hex>-<parent 16hex>-<flags> + tracestate + baggage; inject/extract;
           message headers for queues; links for batches; ambient context (.NET Activity.Current)
RESOURCE   service.name (!), service.version, deployment.environment.name, k8s.*, cloud.*; detectors
SEMCONV    http.request.method, http.route, db.system.name, messaging.*, gen_ai.* (development, own repo);
           OTEL_SEMCONV_STABILITY_OPT_IN=http/dup for migrations; namespaced custom attributes + registry
SDK        providers per signal · sampler · batch processor (bounded queue, drops when full) · exporter · flush on exit
INSTRUMENT zero-code agents · OBI eBPF (v1.0) · instrumentation libraries · native (.NET System.Diagnostics) · manual ·
           source-generated (cold starts/AOT)
.NET       ActivitySource=Tracer, Activity=Span, Meter/Counter/Histogram, ILogger bridge; AddOpenTelemetry().WithTracing/
           WithMetrics/WithLogging().UseOtlpExporter(); AddSource/AddMeter or nothing is collected
METRICS    Counter, UpDownCounter, Histogram, Gauge, Observable*; cumulative vs delta; exponential histograms;
           exemplars; views; cardinality limits (~2,000/metric default); IDs never as metric attributes
CONFIG     OTEL_SERVICE_NAME, OTEL_RESOURCE_ATTRIBUTES, OTEL_EXPORTER_OTLP_ENDPOINT/PROTOCOL, OTEL_TRACES_SAMPLER(_ARG),
           OTEL_PROPAGATORS; declarative YAML (stable schema) via OTEL_CONFIG_FILE; platform injects, apps don't hardcode
OTLP       gRPC 4317 · HTTP 4318 (/v1/traces|metrics|logs) · protobuf (+JSON) · gzip · retries · partial success
COLLECTOR  receivers → processors → exporters; connectors (spanmetrics, servicegraph, routing); extensions
           (health_check, zpages, file_storage, auth, opamp); order: memory_limiter → enrich → filter/redact → sample → batch;
           custom builds with OCB
DEPLOY     none · agent (DaemonSet) · gateway (Deployment) · agent+gateway (tail sampling via loadbalancing exporter)
SAMPLING   head: parentbased_traceidratio (cheap, complete traces) · tail: errors/slow/tenant policies (needs sticky routing,
           memory) · RED metrics before sampling
OTTL       v1 stable: transform/filter/redaction for normalization, PII masking, noise removal, routing
K8S        Operator (Collector CRs, Instrumentation CR injection, Target Allocator) · k8sattributes v1 · filelog · kubeletstats
LAMBDA     extension layer + decouple processor · ForceFlush · lightweight/source-generated instrumentation
RELIABLE   bounded queues, memory_limiter, persistent sending_queue, retries; self-metrics (refused, send_failed, queue size)
SECURITY   no payloads/headers by default, redaction, strip baggage at egress, mTLS/auth on OTLP, residency routing
MIGRATE    Collector first → dual ship → multi-propagator bridge → migrate dashboards/SLOs → cut over → clean up
```
