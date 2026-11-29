# Service Discovery & Service Mesh: System Design Notes

> Goal: understand how services find each other in dynamic environments, the trade-offs between discovery models, what a service mesh actually does (and costs), how Istio/Linkerd/Cilium differ, and how to decide whether a mesh is worth it.
>
> Progression: **Part A: Service Discovery (problem → models → registries → health & consistency → DNS-based → Kubernetes discovery → multi-cluster) → Part B: Service Mesh (problem → architecture → data plane options → control plane & xDS → traffic management → security & identity → observability → resilience → mesh implementations → multi-cluster → performance & cost → operating a mesh → adoption decision) → Interview Q&A**
>
> Related notes: `load-balancers-proxies-system-design-notes.md` (Envoy, client-side LB, gRPC imbalance), `tls-system-design-notes.md` (mTLS, SPIFFE), `dns-system-design-notes.md` (CoreDNS, ndots), `api-gateway-rate-limiting-api-design-notes.md` (north-south gateway).

---

# Part A — Service Discovery

## 1. The Problem

In modern systems, service instances are **ephemeral**: autoscaling, rolling deploys, container rescheduling, spot instance termination and failures constantly change IP addresses and ports.

```
orders-service wants to call payments-service.
Yesterday: 10.0.1.12:8080, 10.0.2.44:8080
Now:       10.0.1.97:8080, 10.0.3.15:8080, 10.0.3.16:8080 (scaled out), one draining
```

Service discovery answers: **"Where are the healthy instances of service X right now?"**

### Requirements
| Requirement | Why |
|---|---|
| **Registration** | New instances become discoverable quickly |
| **Deregistration** | Dead/draining instances removed quickly |
| **Health awareness** | Only route to instances that can serve |
| **Low latency lookup** | Discovery must not slow every request |
| **High availability** | If discovery fails, everything fails → must degrade gracefully |
| Metadata | Version, zone, weights, protocol, tags (canary, region) |
| Scale | Thousands of services, hundreds of thousands of endpoints, frequent churn |
| Multi-environment | VMs, containers, serverless, multiple clusters/regions/clouds |

### Hardcoding and static config (why not)
Hardcoded IPs or config files break with every scaling event; manual updates are error-prone; no health awareness. Acceptable only for very stable infrastructure (databases behind a fixed endpoint, managed services with DNS names).

---

## 2. Discovery Models

### 2.1 Client-side discovery
```
┌─────────┐ 1. query  ┌──────────────┐
│ Client  │──────────►│   Registry   │ (Eureka, Consul, etcd, K8s API/xDS)
│ (+ LB   │◄──────────│              │
│ library)│ 2. list   └──────────────┘
│         │ 3. pick instance (round robin / P2C / zone-aware)
│         │─────────────────────────► Instance B
└─────────┘
```
| Pros | Cons |
|---|---|
| No extra network hop; per-request LB (fixes gRPC/HTTP2 imbalance) | Discovery + LB logic in **every client language** (libraries to maintain) |
| Client can make smart choices (zone affinity, latency-aware) | Clients coupled to the registry |
| Registry not on the request path (cached lists) | Upgrading the logic means redeploying all services |
Examples: Netflix **Eureka + Ribbon** (historic), **Spring Cloud LoadBalancer**, gRPC client-side LB (DNS or **xDS proxyless**), Finagle, Consul client libraries, Kubernetes headless services + client LB.

### 2.2 Server-side discovery
```
Client ──► Load balancer / router ──(queries registry)──► Instance B
```
| Pros | Cons |
|---|---|
| Clients are simple (just call a stable name/VIP) | Extra hop (latency, cost) |
| Language-agnostic | LB is a component to scale/operate; potential bottleneck |
| Central policy | L4 LBs balance connections, not requests |
Examples: AWS ALB/NLB with target groups, Kubernetes `ClusterIP` Services (kube-proxy), Azure internal LB, NGINX/HAProxy with dynamic upstreams.

### 2.3 Sidecar / proxy-based discovery (service mesh)
```
App A ──localhost──► Sidecar proxy A ──(endpoints pushed by control plane)──► Sidecar B ──► App B
```
Combines both: client-side discovery and LB **outside the application** (in the sidecar), language-agnostic, with central control. Cost: proxy overhead and operational complexity. (Part B.)

### 2.4 DNS-based discovery
Services are discovered via DNS names (`payments.prod.svc.cluster.local`, Consul DNS `payments.service.consul`, cloud private DNS).
| Pros | Cons |
|---|---|
| Universal — every language/tool speaks DNS | TTL caching → **stale endpoints** (clients and runtimes cache beyond TTL) |
| No libraries needed | A/AAAA records carry no health detail, weights, zones or ports (SRV records help a little) |
| | Long-lived connections never re-resolve |
| | Limited response sizes for large endpoint sets |
Good enough for many systems; combine with health-checked registries behind DNS and short TTLs.

### Comparison
| Model | Extra hop | Language-agnostic | Per-request LB | Operational cost |
|---|---|---|---|---|
| Client-side library | No | ❌ | ✅ | Library maintenance |
| Server-side LB | Yes | ✅ | Depends (L7 ✅, L4 ❌) | LB fleet |
| DNS | No | ✅ | ❌ (client picks IP) | Low |
| Sidecar mesh | Yes (local) | ✅ | ✅ | Mesh control plane + proxies |
| Proxyless xDS (gRPC) | No | gRPC only | ✅ | Control plane |

---

## 3. Registration Patterns

| Pattern | How | Pros | Cons |
|---|---|---|---|
| **Self-registration** | Instance registers itself on startup, sends heartbeats, deregisters on shutdown (Eureka client, Consul agent API) | Simple; instance knows its readiness | Every service needs registry logic; crashed instances linger until heartbeat timeout |
| **Third-party registration** | A platform component (registrar) watches the infrastructure and registers instances (Kubernetes control plane, Registrator, ECS service discovery, Consul catalog sync) | Services stay unaware; consistent | Depends on platform integration |

**Kubernetes is third-party registration:** the control plane watches pods, readiness probes determine inclusion, and **EndpointSlices** are updated automatically.

---

## 4. Service Registries

| Registry | Consistency model | Notes |
|---|---|---|
| **Kubernetes API (etcd-backed)** | Strongly consistent store (Raft), watched by controllers/proxies | Default for containerized workloads; EndpointSlices for scalable endpoint lists |
| **Consul** (HashiCorp) | Raft-based servers (CP) + gossip (Serf/SWIM) for membership and failure detection; agents on nodes | Health checks, KV, DNS + HTTP API, multi-datacenter, service mesh (Consul Connect). License changed to BSL in 2023 (verify implications) |
| **etcd** | Raft, CP | Primitive building block (K8s); you build discovery on watches + leases |
| **ZooKeeper** | ZAB consensus, CP | Ephemeral znodes disappear when sessions end; used by older Hadoop/Kafka (pre-KRaft) ecosystems, Curator service discovery |
| **Netflix Eureka** | **AP**: peer-replicated, eventually consistent; self-preservation mode keeps registrations during network partitions | Favored availability over consistency — better to call a possibly-dead instance (and retry) than to have no instances |
| **AWS Cloud Map** | Managed | ECS service discovery, DNS + API discovery, health checks via Route 53 |
| Azure | Container Apps/AKS built-in DNS, Service Fabric naming service, Azure Spring Apps (Eureka) | Platform-dependent |
| Nacos (Alibaba) | AP or CP modes | Popular in Spring Cloud Alibaba ecosystems |

### CAP trade-off in registries
| CP registry (Consul servers, etcd, ZooKeeper) | AP registry (Eureka) |
|---|---|
| During a partition, the minority side can't register/update → stale or unavailable reads | Always answers, possibly with stale data |
| Correct view when available | Clients must tolerate dead entries (retries, client-side health) |
**Practical insight:** discovery data is inherently "eventually correct" — instances die between lookup and call. Clients must use **timeouts, retries on another instance, and outlier detection** regardless of registry consistency. Many argue discovery should favor **availability** (cache last known good, keep serving).

---

## 5. Health Checking in Discovery

| Mechanism | Detail |
|---|---|
| Heartbeats / TTL leases | Instance (or agent) renews; missing renewals → removed (Eureka 30 s heartbeats, ~90 s eviction; Consul TTL checks; etcd leases) |
| Active probes | Registry/agent probes HTTP/TCP/gRPC endpoints (Consul checks, K8s readiness probes by kubelet) |
| Gossip failure detection | SWIM protocol (Consul/Serf, memberlist): nodes probe each other, indirect probes reduce false positives, failures disseminated epidemically |
| **Passive / outlier detection** | Clients/proxies eject instances failing real requests (Envoy outlier detection) — the fastest signal |
| Readiness vs liveness | Only **ready** endpoints should be discoverable; draining instances removed before shutdown |

### Detection time vs churn
- Faster detection (short TTLs, frequent probes) = more registry load and more false positives (flapping).
- Typical: **seconds** for K8s readiness-driven endpoint removal; tens of seconds for heartbeat-based registries.
- Bridge the gap with client-side retries and outlier ejection.

### Graceful shutdown sequence (avoid errors during deploys)
1. Instance receives termination signal.
2. Mark not ready / deregister → registry and proxies remove it.
3. **Wait for propagation** (K8s: preStop sleep 5–15 s because endpoint removal and SIGTERM happen concurrently).
4. Drain in-flight requests; stop accepting.
5. Exit.

---

## 6. Kubernetes Service Discovery (deep dive)

### Building blocks
| Object | Role |
|---|---|
| **Pod** | Gets its own IP (ephemeral) |
| **Service** | Stable name + virtual IP (ClusterIP) + selector of pods |
| **EndpointSlice** | Lists ready (and not-ready, terminating) pod IPs/ports for a Service; sharded (default up to 100 endpoints per slice) so updates scale (the older single `Endpoints` object didn't scale for large services) |
| **CoreDNS** | Resolves `svc.namespace.svc.cluster.local` → ClusterIP (or pod IPs for headless) and SRV records for named ports |
| **kube-proxy** (iptables / IPVS / nftables) or **eBPF (Cilium)** | Implements ClusterIP → pod IP translation (L4, per connection) |

### Request path (ClusterIP)
```
orders pod → DNS: payments.prod.svc.cluster.local → 10.96.12.7 (ClusterIP, virtual)
          → connect 10.96.12.7:80 → kube-proxy rules DNAT → 10.244.3.15:8080 (a payments pod)
```
- **L4 and per-connection** → HTTP/2/gRPC imbalance (see LB notes).
- iptables mode: rule chains grow O(services × endpoints) → slow updates at large scale; IPVS/nftables/eBPF scale better.

### Discovery variants
| Variant | Use |
|---|---|
| ClusterIP Service | Default internal discovery + L4 LB |
| **Headless Service** (`clusterIP: None`) | DNS returns all ready pod IPs → client-side LB (gRPC), StatefulSets (`pod-0.svc…` stable names) |
| ExternalName | CNAME to an external DNS name |
| Service without selector + manual EndpointSlices | Point to external IPs (databases, VMs) |
| **Topology-aware routing** (`trafficDistribution: PreferClose`, topology hints) | Prefer same-zone endpoints → lower latency and **cross-AZ cost** |
| `internalTrafficPolicy: Local` | Only node-local endpoints (DaemonSet agents like log collectors) |

### Common pitfalls
- `ndots:5` DNS amplification (see DNS notes).
- Long-lived connections never rebalanced after scale-out.
- Readiness probes that check shared dependencies → mass removal.
- Terminating pods still receiving traffic without preStop delays.
- Cross-namespace calls require FQDN (`svc.other-ns`).

---

## 7. Multi-Cluster & Hybrid Discovery

| Need | Options |
|---|---|
| Services across multiple K8s clusters | **Multi-Cluster Services API** (`ServiceExport`/`ServiceImport`, `clusterset.local` DNS) — implementations: GKE MCS, Submariner, Cilium ClusterMesh, Istio multi-cluster, Consul, Linkerd multicluster |
| VMs + Kubernetes | Consul (catalog sync), Istio `WorkloadEntry`, mesh expansion |
| Cross-account/VPC in AWS | **VPC Lattice**, PrivateLink (service endpoints), Cloud Map |
| Azure | Private Link services, AKS Fleet Manager multi-cluster networking (verify current capabilities) |
| Global failover | Locality-aware routing (same zone → same region → other region) in meshes; DNS/global LB for edge |

**Design concerns:** non-overlapping pod/service CIDRs (or overlay/gateways), trust domains for identity, latency-aware routing, failure isolation (a bad control plane push shouldn't break all clusters).

---

# Part B — Service Mesh

## 8. What Problem Does a Service Mesh Solve?

In a microservices architecture, every service needs:
| Concern | Without a mesh |
|---|---|
| Service discovery & L7 load balancing | Client libraries per language |
| Timeouts, retries, circuit breaking | Polly/Resilience4j/etc. configured inconsistently in each service |
| **mTLS & service identity** | Certificates managed per service — rarely done well |
| Authorization between services | Custom middleware |
| Metrics, tracing, access logs | Instrumentation per service, inconsistent |
| Traffic shifting (canary, mirroring) | Custom routing logic or LB config |
| Fault injection | Custom |

A **service mesh** is a dedicated **infrastructure layer** that handles service-to-service communication **transparently**, providing these features uniformly for all services regardless of language, configured centrally.

> "The mesh moves the network concerns out of the application and into the platform."

### Evolution
```
Fat client libraries (Netflix OSS: Ribbon, Hystrix, Eureka — JVM only)
   → Sidecar proxies (Linkerd 1, Envoy-based Istio, Consul Connect)
   → Sidecar-less / ambient (Istio ambient, Cilium eBPF + per-node Envoy)
   → Proxyless (gRPC xDS) for some workloads
```

---

## 9. Architecture: Data Plane & Control Plane

```
                    ┌──────────────────────────────┐
                    │        Control plane          │
                    │  (istiod / Linkerd control /  │
                    │   Consul servers / Cilium op) │
                    │  - service discovery (K8s API)│
                    │  - config (routes, policies)  │
                    │  - certificate authority (CA) │
                    │  - pushes config via xDS      │
                    └───────┬───────────┬──────────┘
                     xDS /  │           │  certs (SDS)
                   config   ▼           ▼
┌────────────── Pod A ─────────────┐   ┌────────────── Pod B ─────────────┐
│  App A ⇄ localhost ⇄ [Proxy A]   │══►│  [Proxy B] ⇄ localhost ⇄ App B   │
└──────────────────────────────────┘mTLS└─────────────────────────────────┘
                    Data plane: proxies on the request path
```

| Plane | Responsibilities | Failure impact |
|---|---|---|
| **Data plane** | Intercept traffic, mTLS, LB, retries, timeouts, metrics, policy enforcement — **per request** | On the hot path: bugs/overload directly affect traffic |
| **Control plane** | Watch platform (K8s API), compute config, issue certificates, push to proxies | Not on the request path: if it fails, proxies keep **last known config**; new config/certs stop updating (certificates eventually expire — watch rotation!) |

### Traffic interception
| Method | How |
|---|---|
| iptables redirection (init container or CNI plugin) | All pod inbound/outbound TCP redirected to the sidecar (e.g., Istio's `istio-init` / Istio CNI) |
| eBPF | Redirect at socket/kernel level (Cilium, some Istio ambient modes) — lower overhead |
| Explicit proxy config | App configured to talk to a local proxy (less transparent) |
| Proxyless | Application library speaks xDS (gRPC) — no interception |

---

## 10. Data Plane Options

### 10.1 Sidecar model
One proxy container **per pod**.
| Pros | Cons |
|---|---|
| Strong isolation (per-workload proxy, per-workload config & identity) | **Resource overhead**: CPU + memory per pod (e.g., tens–hundreds of MB × thousands of pods) |
| Full L7 features everywhere | **Latency**: two proxy hops per call (client sidecar + server sidecar) |
| Mature, well understood | Lifecycle coupling: sidecar must start before app and stop after (K8s **native sidecar containers** — init containers with `restartPolicy: Always` — fixed many ordering issues) |
| | Upgrading the mesh requires restarting all pods |
| | Jobs/CronJobs historically struggled to terminate with sidecars |

### 10.2 Per-node proxy / ambient model
**Istio ambient mode** (GA in Istio 1.24, late 2024):
```
Pod A ──► ztunnel (per node, L4: mTLS, identity, L4 authz, telemetry) ──HBONE──► ztunnel (node B) ──► Pod B
                                     │
                          optional waypoint proxy (Envoy, per namespace/service account)
                          for L7 features: HTTP routing, retries, L7 authz, header-based rules
```
| Pros | Cons |
|---|---|
| Much lower resource usage (no per-pod proxy) | Newer; ecosystem/features still catching up |
| **Pay for L7 only where needed** (waypoints) | Shared node proxy = shared failure domain/noisy neighbor concerns |
| No pod restarts to join/upgrade the mesh | Different debugging model |
| L4 zero-trust (mTLS) for everything by default | |
- **HBONE**: HTTP-Based Overlay Network Encapsulation — tunnels traffic over mTLS HTTP/2 CONNECT between ztunnels.

### 10.3 eBPF-based (Cilium Service Mesh)
- L3/L4 (routing, network policy, load balancing, some encryption via WireGuard/IPsec) handled in **eBPF in the kernel**.
- L7 features via a **per-node Envoy** when needed.
- Mutual authentication via SPIFFE identities (Cilium's mTLS model differs from Istio's; check current capabilities).
- Pros: performance, integrated with CNI and network policy. Cons: kernel requirements, L7 still needs Envoy.

### 10.4 Proxyless
- gRPC libraries implement xDS → get endpoints, LB policies, retries, some security directly from the control plane (Istio and Traffic Director support this).
- Pros: no proxy overhead. Cons: gRPC-only, feature subset, language library parity.

### Comparison
| Model | Overhead | L7 features | Isolation | Upgrade impact | Maturity |
|---|---|---|---|---|---|
| Sidecar | High | Everywhere | Per pod | Restart pods | Most mature |
| Ambient (ztunnel + waypoint) | Low (L4) + targeted L7 | Where waypoints deployed | Per node (L4) | No pod restarts | Newer |
| eBPF + node Envoy | Low | Where configured | Per node | Agent upgrades | Growing |
| Proxyless gRPC | Lowest | Subset | In app | Library upgrades | Niche |

---

## 11. Control Plane & xDS

### Responsibilities
1. **Discovery**: watch Kubernetes Services/EndpointSlices/Pods (and VMs/external registries).
2. **Configuration**: translate high-level CRDs (VirtualService, DestinationRule, HTTPRoute, AuthorizationPolicy) into proxy config.
3. **Distribution**: push config to proxies via **xDS** (gRPC streams).
4. **Identity & certificates**: act as (or integrate with) a CA; issue short-lived workload certificates via **SDS**.
5. **Telemetry configuration**.

### xDS recap
| API | Content |
|---|---|
| LDS | Listeners |
| RDS | Routes |
| CDS | Clusters (upstream services + policies) |
| **EDS** | **Endpoints** (the discovery data!) |
| SDS | Secrets (certificates) |
| ADS | Aggregated, ordered delivery |
| Incremental / Delta xDS | Send only changes — essential at scale |

### Scaling the control plane
| Problem | Mitigation |
|---|---|
| Every endpoint change pushed to every proxy (N services × M proxies) | **Scope config**: Istio `Sidecar` resource / `exportTo` / discovery selectors so each proxy only receives config for services it calls |
| Large config per proxy → memory | Scoping, ambient mode |
| Push storms during mass deploys | Debouncing, delta xDS, horizontal control plane replicas |
| Control plane outage | Proxies keep last config; HA replicas; monitor cert expiry |

---

## 12. Traffic Management

### Capabilities
| Feature | Example |
|---|---|
| **Request-level load balancing** | Least request (P2C), round robin, consistent hash (session affinity by header/cookie), locality-aware |
| **Traffic splitting** | 95% → v1, 5% → v2 (canary); header-based routing (`x-beta-user: true` → v2) |
| **Mirroring / shadowing** | Copy production traffic to v2, discard responses (test with real traffic) |
| Timeouts | Per route |
| **Retries** | Per route: attempts, per-try timeout, retry-on conditions, retry budgets |
| Circuit breaking | Max connections/pending/requests per upstream |
| **Outlier detection** | Eject failing endpoints |
| Fault injection | Inject delays/aborts for chaos testing |
| **Locality failover** | Same zone → same region → other region |
| Egress control | Allow-list external destinations (`ServiceEntry`), egress gateways with fixed IPs |
| Ingress/egress gateways | Mesh-managed edge proxies |

### Istio resources (classic API)
| Resource | Purpose |
|---|---|
| `VirtualService` | Routing rules: match conditions → destinations with weights, retries, timeouts, fault injection, mirroring |
| `DestinationRule` | Policies after routing: subsets (v1/v2 by labels), LB algorithm, connection pools, outlier detection, TLS mode |
| `Gateway` | Ingress/egress gateway listeners |
| `ServiceEntry` | Add external services to the registry |
| `Sidecar` | Scope proxy config/egress |
| `PeerAuthentication` | mTLS mode (PERMISSIVE / STRICT) |
| `AuthorizationPolicy` | Allow/deny rules by identity, namespace, path, method, JWT claims |
| `RequestAuthentication` | Validate end-user JWTs |
| `Telemetry` | Metrics/tracing/logging config |

### Kubernetes Gateway API in meshes (GAMMA)
The **GAMMA initiative** extends Gateway API (`HTTPRoute`, `GRPCRoute`) to east-west mesh traffic by attaching routes to Services → portable routing config across Istio, Linkerd, Cilium and others. Increasingly the recommended API for new setups.

### Canary release example
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: payments, namespace: prod }
spec:
  parentRefs:
    - group: ""          # attach to a Service (GAMMA / mesh)
      kind: Service
      name: payments
  rules:
    - matches: [{ headers: [{ name: x-canary, value: "true" }] }]
      backendRefs: [{ name: payments-v2, port: 8080 }]
    - backendRefs:
        - { name: payments-v1, port: 8080, weight: 95 }
        - { name: payments-v2, port: 8080, weight: 5 }
```
Pair with automated progressive delivery (**Argo Rollouts**, **Flagger**) that shifts weights based on metrics (error rate, latency) and rolls back automatically.

---

## 13. Security: Identity, mTLS & Authorization

### Workload identity
- Each workload gets a cryptographic identity, typically a **SPIFFE ID** derived from its Kubernetes service account:
  `spiffe://cluster.local/ns/payments/sa/payments-api`
- Issued as a **short-lived X.509 certificate (SVID)** (Istio default ~24 h, rotated automatically) via SDS.
- Identity is based on **what the workload is** (service account), not its IP → works with dynamic IPs, across clusters.

### Automatic mTLS
| Mode | Behavior |
|---|---|
| PERMISSIVE | Accept both plaintext and mTLS (migration phase) |
| **STRICT** | Only mTLS → all in-mesh traffic encrypted and authenticated |
| DISABLE | Plaintext (avoid) |
Migration path: install mesh → PERMISSIVE → verify all clients use mTLS (telemetry) → STRICT per namespace → mesh-wide.

### Authorization policies (zero trust)
```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: ledger-allow, namespace: finance }
spec:
  selector: { matchLabels: { app: ledger } }
  action: ALLOW
  rules:
    - from: [{ source: { principals: ["cluster.local/ns/payments/sa/payments-api"] } }]
      to:   [{ operation: { methods: ["POST"], paths: ["/v1/entries"] } }]
```
- Default-deny per namespace + explicit allows = least privilege between services.
- Combine with **end-user JWT validation** (`RequestAuthentication`) and claims-based rules.
- Mesh authz is **coarse-grained** (service-to-service, routes); fine-grained business authorization (does user X own record Y?) stays in the application.

### Trust domains & CAs
- Mesh CA (istiod built-in) or external CA integration (cert-manager istio-csr, Vault, AWS Private CA, SPIRE).
- Multi-cluster: shared root CA (or federated trust bundles) so identities validate across clusters.
- **Root/intermediate rotation** plans required (see TLS notes).

### Compliance relevance (healthcare/finance)
- Encryption in transit everywhere (HIPAA, PCI DSS), verifiable identity per service, audit logs of service-to-service access, policy as code.

---

## 14. Observability

| Signal | What the mesh provides |
|---|---|
| **Metrics** | "Golden signals" per service and per service pair: request rate, error rate, latency histograms (p50/p95/p99), TCP bytes — without app changes (Prometheus format) |
| **Distributed tracing** | Proxies create spans and propagate headers — **but apps must forward trace context** (`traceparent`/`b3`) from inbound to outbound requests, or traces break into fragments. Use OpenTelemetry SDKs/auto-instrumentation in apps |
| Access logs | Per-request logs with source/destination identity, response codes, flags (e.g., `UO` upstream overflow, `UF` upstream failure, `URX` retry limit) |
| Service graph | Topology visualization (Kiali for Istio, Linkerd Viz, Hubble for Cilium) |

**Caveat:** mesh metrics show network-level behavior; they don't replace application metrics (business KPIs, queue depths, DB timings). Telemetry at mesh scale can be expensive (high-cardinality labels) → tune what's collected.

---

## 15. Resilience via the Mesh

| Feature | Guidance |
|---|---|
| Timeouts | Set per route; shorter downstream than upstream (deadline budget) |
| Retries | Only idempotent operations; low attempt counts (1–2); per-try timeouts; **retry budgets**; avoid retries at both app and mesh layers |
| Circuit breakers | Connection/request limits per upstream → fail fast (503 with `UO` flag) |
| Outlier detection | Eject hosts with consecutive 5xx; cap ejection % |
| Locality failover | Prefer local zone, fail over when unhealthy |
| Rate limiting | Local (per proxy) or global via rate-limit service |
| Fault injection | Validate resilience in staging/game days |

**Danger:** misconfigured mesh retries multiply load (app retries 3× × mesh retries 3× × gateway retries 3× = 27×). Define **one retry layer**.

---

## 16. Mesh Implementations

| Mesh | Data plane | Strengths | Considerations |
|---|---|---|---|
| **Istio** | Envoy sidecars or **ambient** (ztunnel + Envoy waypoints) | Most features, large ecosystem, multi-cluster, VM support, Gateway API support, CNCF graduated | Complexity; sidecar overhead (ambient reduces it) |
| **Linkerd** | Rust-based **linkerd2-proxy** (micro-proxy) sidecars | Simplicity, low resource use, strong defaults (auto mTLS), EWMA LB, CNCF graduated | Fewer features than Istio; stable release packaging changed in 2024 (stable builds via Buoyant; verify current licensing/distribution) |
| **Cilium Service Mesh** | eBPF + per-node Envoy | Performance, integrates CNI/network policy/observability (Hubble), sidecar-less | L7 via Envoy; feature set evolving |
| **Consul Connect** | Envoy | Multi-platform (VMs, Nomad, K8s), multi-datacenter, service discovery heritage | BSL license (2023) |
| **Kuma / Kong Mesh** | Envoy | Multi-zone, VMs + K8s, CNCF (Kuma) | Smaller community |
| AWS App Mesh | Envoy (managed control plane) | — | **Discontinued** (AWS announced end of support for Sept 2026; migrate to VPC Lattice or ECS Service Connect — verify) |
| **AWS VPC Lattice** | Managed (no sidecars) | Service-to-service networking across VPCs/accounts, IAM auth, no proxies to run | AWS-specific; different feature set |
| **ECS Service Connect** | Managed Envoy | Simple discovery + resilience for ECS | ECS-only |
| GCP Cloud Service Mesh | Managed Istio / Traffic Director | Managed control plane, proxyless gRPC | GCP-centric |
| Azure | **Istio-based service mesh add-on for AKS** (managed Istio) | Managed upgrades | AKS-specific (Open Service Mesh was archived in 2023) |

---

## 17. Multi-Cluster Mesh

| Topology | Description |
|---|---|
| Single network, multi-primary | Each cluster has its own control plane; pods reach each other directly (flat network) |
| Multi-network | Clusters in different networks; traffic crosses via **east-west gateways** |
| Primary-remote | One control plane manages multiple clusters |
| Mesh federation | Separate meshes with explicit service import/export |

Features: cross-cluster service discovery, **locality-aware failover** (cluster A down → route to cluster B), unified identity (shared trust), global policies.
Risks: control plane blast radius across clusters, network latency between regions, complexity of trust and routing.

---

## 18. Performance & Cost

### Latency
- Each proxy hop adds roughly **sub-millisecond to a few ms** at p50, more at p99 under load (depends on proxy, TLS, filters, CPU limits).
- Sidecar model: **2 hops per call** (client-side + server-side proxy). A request traversing 10 services adds ~20 proxy hops.
- Ambient L4 (ztunnel) adds less; waypoints add an L7 hop where used.

### Resource cost
| Component | Typical consideration |
|---|---|
| Sidecar CPU/memory | Scales with pod count and config size (config scoping reduces memory) |
| Control plane | Scales with number of proxies, services, churn |
| Telemetry backend | Metrics/traces/logs volume (often the hidden cost) |
| mTLS CPU | Handshakes (mitigated by connection reuse) and encryption (cheap with AES-NI) |

### Cost reduction strategies
- Ambient or eBPF-based meshes (no per-pod proxies).
- Config scoping (Istio `Sidecar` resource / discovery selectors).
- Right-size proxy resources; set concurrency (worker threads) appropriately.
- Sample traces; reduce metric label cardinality.
- Mesh only namespaces that need it.

---

## 19. Operating a Mesh

| Area | Practices |
|---|---|
| **Upgrades** | Canary control plane upgrades (Istio revisions/tags), upgrade data plane gradually, follow supported version skew |
| Config validation | `istioctl analyze`, policy CI checks, GitOps with review; bad route configs can black-hole traffic globally |
| Debugging | `istioctl proxy-config` (listeners/routes/clusters/endpoints), Envoy admin `/config_dump`, `/clusters`; access log response flags; `linkerd viz tap` / `linkerd diagnostics`; Hubble flows (Cilium) |
| Certificate health | Monitor workload cert expiry and root CA rotation |
| Startup ordering | Native sidecar containers or `holdApplicationUntilProxyStarts` (Istio) so apps don't call out before the proxy is ready |
| Protocol detection | Name service ports with protocol (`http-`, `grpc-`, `appProtocol`) so the mesh applies L7 handling correctly |
| Non-mesh traffic | Databases, external APIs: decide on `ServiceEntry`, egress gateways, or bypass |
| Ownership | Platform team owns mesh; app teams own their routes/policies (Gateway API role separation) |

### Common failure modes
| Failure | Example |
|---|---|
| Config error → outage | Wrong `VirtualService` host/weights → traffic black-holed |
| Control plane overload | Huge clusters without config scoping → proxies OOM, slow pushes |
| Expired certificates | Root/intermediate rotation missed → mesh-wide mTLS failures |
| Sidecar resource limits | CPU-throttled proxies add latency |
| Retry amplification | Retries at multiple layers |
| Partial mesh | Plaintext clients rejected after switching to STRICT mTLS |
| Init ordering | App starts before proxy → connection failures at startup |

---

## 20. Should You Use a Service Mesh?

### Signals that a mesh is worth it
- Many services (dozens to hundreds+) across **multiple languages**.
- **Zero-trust / compliance** requirements: mTLS everywhere, service identity, auditable service-to-service policies (healthcare, finance, government).
- Need uniform telemetry, traffic shifting (canaries), and resilience policies without per-team implementation.
- Multi-cluster / hybrid environments needing consistent connectivity and identity.
- A **platform team** exists to own and operate it.

### Signals to avoid (or delay) a mesh
- Few services, single language (a resilience library + OpenTelemetry may suffice).
- Small team without platform capacity.
- Extreme latency sensitivity or tight resource budgets (consider ambient/eBPF/proxyless).
- Mostly serverless/managed services (mesh adds little).

### Alternatives / incremental steps
| Need | Lighter alternative |
|---|---|
| Resilience | Polly / Microsoft.Extensions.Http.Resilience (.NET), Resilience4j (Java) |
| Telemetry | OpenTelemetry SDKs + auto-instrumentation |
| mTLS | cert-manager + SPIRE, or CNI-level encryption (Cilium WireGuard) |
| Network policy | Kubernetes NetworkPolicy / Cilium policies |
| Canary routing | Ingress/Gateway API + Argo Rollouts at the edge |
| gRPC LB | Headless services + client-side LB |
| Cross-VPC service networking (AWS) | VPC Lattice |

**Interview framing:** "A mesh trades operational complexity and some latency for uniform security, observability and traffic control. I'd adopt it when the number of services, language diversity or zero-trust requirements make per-service libraries impractical, starting in PERMISSIVE mode, and I'd consider ambient mode to reduce overhead."

---

## 21. Example: Healthcare Microservices Platform

```
Ingress: Azure Front Door/WAF → AKS Gateway (Gateway API, Envoy-based)
           │ end-user JWT (OIDC / SMART on FHIR) validated at gateway
           ▼
Mesh (Istio ambient or sidecar; managed Istio add-on on AKS):
  - STRICT mTLS, SPIFFE identities per service account
  - Default-deny AuthorizationPolicies; explicit allows:
      fhir-api → patient-svc, observation-svc
      billing-svc → claims-svc (POST /claims only)
  - RequestAuthentication: services also validate forwarded user JWT (defense in depth)
  - Timeouts/retries via HTTPRoute (one retry layer), outlier detection
  - Canary releases via Argo Rollouts shifting HTTPRoute weights
  - Egress: ServiceEntry + egress gateway with fixed IPs to payer/partner APIs (allow-listed by partners)
  - Telemetry: OpenTelemetry tracing (apps propagate traceparent), Prometheus metrics, access logs → SIEM (audit)
Discovery: Kubernetes EndpointSlices + CoreDNS; topology-aware routing to cut cross-zone cost
Multi-region: second AKS cluster, locality failover within the same compliance region
```

---

## 22. Interview Usage

### Phrases to have ready
- "Service discovery answers 'where are the healthy instances now'; in Kubernetes, EndpointSlices and CoreDNS do this using readiness probes."
- "Client-side discovery avoids an extra hop and balances per request, but needs a library in every language; server-side discovery keeps clients simple."
- "Discovery data is always slightly stale, so clients need timeouts, retries to another instance and outlier detection."
- "Eureka chose availability over consistency, because calling a possibly dead instance and retrying beats having no instances."
- "A service mesh separates a data plane of proxies on the request path from a control plane that pushes config and certificates over xDS."
- "The mesh gives every workload a SPIFFE identity with short-lived certificates, so mTLS and service-to-service authorization work without app changes."
- "Sidecars cost resources and two proxy hops per call; ambient mode moves L4 security to a per-node proxy and adds L7 waypoints only where needed."
- "Mesh authorization is coarse; object-level checks remain in the application."
- "Apps must still propagate trace headers for distributed tracing to work."

---

## 23. Practice Questions (with short answers)

**Q1. Client-side vs server-side discovery?**
Client-side: client queries the registry and load-balances itself — no extra hop, per-request LB, but needs language-specific libraries. Server-side: client calls a stable LB/VIP that consults the registry — simple clients, extra hop, LB to operate.

**Q2. How does Kubernetes service discovery work?**
Pods matching a Service selector that pass readiness appear in EndpointSlices; CoreDNS resolves the Service name to a ClusterIP (or pod IPs for headless); kube-proxy/eBPF translates ClusterIP connections to pod IPs.

**Q3. Why might DNS-based discovery route traffic to dead instances?**
DNS caching (TTL, runtime caches) and long-lived connections that never re-resolve. Mitigate with short TTLs, connection max age, client retries and outlier detection.

**Q4. CP vs AP service registry — which would you choose?**
Discovery generally favors availability: serving slightly stale endpoints beats failing lookups during partitions, provided clients retry and detect failures. CP stores (etcd, Consul) are still common as backing stores, with clients caching last-known-good data.

**Q5. What does a service mesh provide?**
Transparent service-to-service traffic management (L7 LB, retries, timeouts, circuit breaking, traffic splitting), security (mTLS, workload identity, authorization) and observability (metrics, tracing, logs), configured centrally.

**Q6. Explain data plane vs control plane.**
Data plane: proxies handling every request. Control plane: computes and distributes configuration, endpoints and certificates via xDS; not on the request path — proxies continue with last known config if it fails.

**Q7. What are the costs of a sidecar mesh?**
CPU/memory per pod, two extra hops per call (latency), startup ordering issues, pod restarts for upgrades, operational complexity, telemetry volume.

**Q8. How does Istio ambient mode differ from sidecars?**
A per-node ztunnel provides L4 mTLS, identity and L4 policy without sidecars; optional waypoint proxies provide L7 features per namespace/service account. Lower overhead and no pod restarts, but newer.

**Q9. How does mTLS work in a mesh without changing application code?**
Proxies intercept traffic; the control plane issues short-lived SPIFFE certificates (SDS) tied to service accounts; proxies perform mTLS with each other and enforce identity-based authorization policies.

**Q10. How do you migrate an existing cluster to STRICT mTLS safely?**
Install the mesh, inject proxies (or enable ambient), run in PERMISSIVE mode, use telemetry to confirm all clients use mTLS, then switch namespaces to STRICT gradually; handle non-mesh clients with gateways or exceptions.

**Q11. Why do distributed traces break even with a mesh?**
Proxies can't link inbound and outbound requests inside the application; the app must propagate trace context headers (OpenTelemetry instrumentation does this).

**Q12. How do you do a canary release with a mesh?**
Deploy v2 alongside v1, route a small weight (or header-matched users) to v2 via VirtualService/HTTPRoute, monitor error rate and latency, increase gradually (Argo Rollouts/Flagger automate this), roll back by shifting weights.

**Q13. How do you scale an Istio control plane in a large cluster?**
Scope configuration so proxies only receive relevant services (Sidecar resource, exportTo, discovery selectors), use delta xDS, run multiple istiod replicas, debounce pushes, and consider ambient mode.

**Q14. When would you NOT use a service mesh?**
Few services, one language, small team without platform capacity, mostly serverless/managed components, or tight latency/resource budgets — use resilience libraries, OpenTelemetry and network policies instead.

**Q15. How do services in two Kubernetes clusters discover each other?**
Multi-Cluster Services API (ServiceExport/ServiceImport), a multi-cluster mesh (Istio, Linkerd, Cilium ClusterMesh, Consul) with shared trust and east-west gateways, or cloud service networking (VPC Lattice, Private Link).

---

## 24. One-Page Cheat Sheet

```
SERVICE DISCOVERY
Problem: ephemeral instances → "where are healthy instances of X now?"
Models: client-side (registry + LB library: Eureka/Ribbon, gRPC xDS) | server-side (LB/VIP: ALB, ClusterIP)
        | DNS (universal, stale caches) | sidecar mesh | proxyless gRPC
Registration: self (heartbeats) vs third-party (K8s control plane, Cloud Map, Registrator)
Registries: K8s API/etcd (Raft), Consul (Raft + gossip, DNS/HTTP), ZooKeeper (ephemeral znodes),
            Eureka (AP, self-preservation), Cloud Map, Nacos
Discovery is always slightly stale → timeouts, retry other instance, outlier detection, cache last-known-good
Health: heartbeats/TTL, active probes, SWIM gossip, passive outlier ejection; readiness gates discovery
Shutdown: not ready → propagate (preStop sleep) → drain → exit
K8s: Service + EndpointSlices + CoreDNS + kube-proxy/eBPF (L4, per connection); headless for client LB;
     topology-aware routing; ndots pitfalls; long-lived conn imbalance
Multi-cluster: MCS API (ServiceExport/Import), mesh multi-cluster, Cilium ClusterMesh, VPC Lattice

SERVICE MESH
= infrastructure layer for service-to-service traffic: L7 LB, retries/timeouts/circuit breaking,
  traffic splitting/mirroring, mTLS + identity + authz, metrics/tracing/logs — no app changes
Data plane (proxies, hot path) vs control plane (discovery, config, CA, xDS push; keeps last config if down)
Interception: iptables/CNI, eBPF, proxyless
Data planes: sidecar (isolation, overhead, 2 hops) | ambient: ztunnel L4 per node + waypoint L7 (Istio 1.24 GA)
             | eBPF + node Envoy (Cilium) | proxyless gRPC
xDS: LDS/RDS/CDS/EDS/SDS/ADS, delta xDS; scope config (Sidecar resource) for scale
Traffic: VirtualService/DestinationRule or Gateway API HTTPRoute (GAMMA); canary + Argo Rollouts/Flagger
Security: SPIFFE IDs from service accounts, short-lived certs (~24 h), PERMISSIVE → STRICT mTLS,
          default-deny AuthorizationPolicy, RequestAuthentication (JWT); coarse authZ only
Observability: golden metrics per service pair, access log flags, tracing needs app header propagation
Resilience: one retry layer, budgets, circuit breakers, outlier detection, locality failover
Meshes: Istio, Linkerd (Rust micro-proxy), Cilium, Consul Connect, Kuma; managed: AKS Istio add-on,
        GCP Cloud Service Mesh, AWS VPC Lattice / ECS Service Connect (App Mesh discontinued)
Cost: latency per hop, CPU/memory per proxy, telemetry volume → ambient/eBPF, scoping, sampling
Adopt when: many services, polyglot, zero-trust/compliance, platform team; else libraries + OTel + NetworkPolicy
```

---

### Suggested next topics (in order)
1. Message queues & event streaming (Kafka, RabbitMQ, SQS, delivery semantics)
2. Database scaling (replication, partitioning/sharding, read replicas)
3. Consistency models & distributed transactions (CAP, PACELC, sagas, outbox, CDC)
4. Resilience patterns deep dive (timeouts, retries, circuit breakers, bulkheads, load shedding)
5. Observability (OpenTelemetry, metrics, logs, traces, SLOs)
