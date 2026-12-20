# System Design Notes — Index

Study notes for Staff-level system design interview preparation, grouped by area and listed in suggested study order. Most notes end with practice questions and a one-page cheat sheet.

## Folder structure

```
interview-notes/
├── README.md
├── 00-interview-foundations/
├── 01-networking-fundamentals/
├── 02-traffic-and-edge/
├── 03-async-and-realtime/
├── 04-data-and-storage/
├── 05-microservices-operations/
├── 06-design-clean-code/
├── 07-security/
├── 08-ai-systems/
│   └── inference/
│       └── cuda/
├── 09-design-walkthroughs/
├── 10-linux/
├── 11-k8s/
│   └── images/
└── 12-systems-papers/
```

## Suggested study path

1. **Foundations:** 00 → 01 → 02
2. **Core distributed systems:** 03 → 04 → 05
3. **Design craft & security:** 06 → 07
4. **Specialized topics:** 08 → 10 → 11 (Linux before Kubernetes: Kubernetes builds on namespaces, cgroups and Linux networking)
5. **Systems papers:** 12 (read after 04 and 05; the papers explain where today's designs came from)
6. **Interview practice:** 09 (read the framework first, then attempt each walkthrough under a 45-minute timer; drill the deep-dive ladders for follow-up questions)

---

## 00 · Interview Foundations
Quick estimation skills used in every design discussion.

| Topic | Covers |
|---|---|
| [Capacity Planning & Back-of-the-Envelope Estimation](00-interview-foundations/capacity-planning-estimation-notes.md) | Numbers to know, QPS/storage/bandwidth/cache/server estimates, Little's Law, utilization, worked examples, production capacity planning, load testing, cost |

## 01 · Networking Fundamentals
How bytes move between machines, from addressing up to application protocols.

| Topic | Covers |
|---|---|
| [Internet Protocol (IP)](01-networking-fundamentals/internet-protocol-system-design-notes.md) | IPv4/IPv6, CIDR & subnetting, NAT, routing & BGP, MTU, anycast, cloud VPC & Kubernetes networking |
| [TCP](01-networking-fundamentals/tcp-system-design-notes.md) | Handshake, TIME_WAIT, flow & congestion control, Nagle, keepalives, connection management at scale |
| [UDP, QUIC & HTTP/3](01-networking-fundamentals/udp-quic-http3-system-design-notes.md) | UDP use cases, NAT traversal, QUIC handshake & streams, connection migration, deploying HTTP/3 |
| [TLS](01-networking-fundamentals/tls-system-design-notes.md) | TLS 1.3 handshake, certificates & PKI, revocation, certificate automation, mTLS, termination patterns |
| [HTTP/1.1 vs HTTP/2 vs HTTP/3](01-networking-fundamentals/http-versions-system-design-notes.md) | HTTP semantics (incl. QUERY), caching headers, multiplexing, head-of-line blocking, gRPC, security |
| [DNS](01-networking-fundamentals/dns-system-design-notes.md) | Resolution, caching & TTLs, GeoDNS & traffic routing, cloud/Kubernetes DNS, DNSSEC, DoH/DoT |
| [Network Simulation](https://protocol-explorer-alpha.vercel.app) | LEARN HOW THE INTERNET WORKS (External Link) |

## 02 · Traffic & Edge
Getting requests to the right place quickly and safely.

| Topic | Covers |
|---|---|
| [CDNs & Edge Computing](02-traffic-and-edge/cdn-edge-computing-system-design-notes.md) | Caching tiers, cache keys, invalidation, origin protection, video delivery, edge functions, multi-CDN |
| [Load Balancers & Proxies](02-traffic-and-edge/load-balancers-proxies-system-design-notes.md) | L4 vs L7, algorithms, health checks, Envoy, Gateway API, cloud LBs, global load balancing |
| [API Gateways, Rate Limiting & API Design](02-traffic-and-edge/api-gateway-rate-limiting-api-design-notes.md) | Gateway patterns & BFF, rate limiting algorithms, REST design, pagination, idempotency, versioning, API security |
| [API & Communication Fundamentals](02-traffic-and-edge/api-communication-fundamentals-notes.md) | CORS & preflight, serialization formats, Protocol Buffers wire format & schema evolution, Avro vs Protobuf, fan-out/fan-in & tail latency |

## 03 · Async & Real-Time Communication
Pushing data to clients and decoupling services.

| Topic | Covers |
|---|---|
| [Real-Time Communication](03-async-and-realtime/realtime-communication-system-design-notes.md) | Polling, long polling, SSE, WebSockets, WebTransport, connection tiers at scale, delivery & ordering |
| [Message Queues & Event Streaming](03-async-and-realtime/message-queues-event-streaming-notes.md) | Queue vs log, delivery semantics, Kafka, RabbitMQ, SQS, outbox/inbox, DLQs, sagas, event sourcing |
| [Stream Processing](03-async-and-realtime/stream-processing-system-design-notes.md) | Event time, windows, watermarks, late data, state & checkpoints, Flink, Kafka Streams |

## 04 · Data & Storage
Storing, scaling and keeping data correct.

| Topic | Covers |
|---|---|
| [SQL Revision](04-data-and-storage/sql_revision_notes.md) | SQL fundamentals revision |
| [Caching Strategies](04-data-and-storage/caching-strategies-system-design-notes.md) | Cache-aside & write patterns, invalidation, consistency races, stampedes, Redis deep dive |
| [Database Scaling](04-data-and-storage/database-scaling-system-design-notes.md) | Replication, read replicas, lag anomalies, failover, partitioning, sharding & resharding, distributed SQL |
| [Consistency & Distributed Transactions](04-data-and-storage/consistency-distributed-transactions-notes.md) | Consistency models, isolation levels, CAP, PACELC, clocks, Raft/Paxos, 2PC, sagas, TCC, CRDTs |
| [Storage Engines & Database Internals](04-data-and-storage/storage-engines-database-internals-notes.md) | B-trees vs LSM-trees, compaction, WAL & crash recovery, buffer pool, MVCC & vacuum, indexes, column stores, query processing |
| [NoSQL Data Modeling (DynamoDB, Cosmos DB, Cassandra)](04-data-and-storage/nosql-data-modeling-notes.md) | Access-pattern design, partition/sort keys, single-table design, embedding vs referencing, hot partitions, time series, indexes, multi-tenancy |
| [NoSQL & Time-Series Databases](04-data-and-storage/nosql_timeseries_notes.md) | NoSQL database families and time-series databases |
| [Graph, Vector & Other Databases](04-data-and-storage/graph_vector_other_db_notes.md) | Graph databases, vector databases and other specialized stores |
| [Storage & Data Fundamentals](04-data-and-storage/storage-data-fundamentals-notes.md) | Block vs file vs object storage, local & distributed file systems (GFS/HDFS), S3 deep dive, hot/cold tiering, ACID vs BASE, SQL vs NoSQL, OLTP vs OLAP |

## 05 · Microservices & Operations
Running many services reliably in production.

| Topic | Covers |
|---|---|
| [Service Discovery & Service Mesh](05-microservices-operations/service-discovery-service-mesh-notes.md) | Discovery models, registries, Kubernetes discovery, mesh architecture, Istio ambient, mTLS, adoption |
| [Resilience Patterns](05-microservices-operations/resilience-patterns-system-design-notes.md) | Timeouts, retries, circuit breakers, bulkheads, load shedding, cascading failures, cells, chaos testing |
| [Observability](05-microservices-operations/observability-system-design-notes.md) | Metrics, logs, traces, OpenTelemetry (.NET & Lambda), sampling, SLOs, burn-rate alerting |
| [Observability at Organizational Scale](05-microservices-operations/observability-at-scale-organization-notes.md) | Operating model, telemetry standards, golden-path SDKs, Collector pipeline architecture, cost governance, SLO program, vendor migration, rollout plan |
| [OpenTelemetry Deep Dive](05-microservices-operations/opentelemetry-deep-dive-notes.md) | Signals & data model, W3C context propagation, resources & semantic conventions, API vs SDK, .NET instrumentation, metrics (temporality, exemplars, cardinality), declarative config, OTLP, Collector architecture & deployment patterns, head vs tail sampling, OTTL redaction, Kubernetes Operator, Lambda, GenAI conventions, pipeline reliability, vendor migration, troubleshooting |
| [Deployment & Release Engineering](05-microservices-operations/deployment-release-engineering-notes.md) | CI/CD, DORA metrics, rolling/blue-green/canary/rings, progressive delivery, feature flags, schema migrations, GitOps |
| [Multi-Region & Disaster Recovery](05-microservices-operations/multi-region-disaster-recovery-notes.md) | Failure domains, RPO/RTO, DR strategies, cross-region data patterns, failover/failback, split brain, backups & ransomware, DR testing |

## 06 · Design & Clean Code
Object-oriented design, low-level design and architecture patterns.

| Topic | Covers |
|---|---|
| [OOP Principles](06-design-clean-code/oop-principles-notes.md) | Object-oriented programming principles |
| [Design Principles](06-design-clean-code/design-principles-notes.md) | Core software design principles |
| [Class Relationships](06-design-clean-code/class-relationships-notes.md) | Relationships between classes |
| [UML Diagrams](06-design-clean-code/uml-diagrams-notes.md) | UML diagram types and notation |
| [Design Patterns](06-design-clean-code/design-patterns-comprehensive.md) | Comprehensive design patterns reference |
| [Low-Level Design (LLD) Interview Notes](06-design-clean-code/lld-interview-notes.md) | LLD interview preparation |
| [Architectural Patterns](06-design-clean-code/architectural-patterns-guide.md) | Software architectural patterns guide |
| [Microservice Design](06-design-clean-code/microservice-design-guide.md) | Microservice design guide |
| [High-Level Design (HLD) Interview Notes](06-design-clean-code/hld_interview_notes.md) | HLD interview preparation |

## 07 · Security
Identity, access, secrets and isolation across the whole system.

| Topic | Covers |
|---|---|
| [Security Architecture](07-security/security-architecture-system-design-notes.md) | OAuth 2.1 & OIDC flows, tokens, DPoP, BFF, workload identity, RBAC/ABAC/ReBAC, zero trust, secrets, encryption, multi-tenant isolation |
| [Cookies, Sessions, JWT & PASETO](07-security/web-authentication-cookies-sessions-jwt-paseto-notes.md) | Transport vs state, cookie attributes & prefixes, server-side sessions, JWT validation & attacks, PASETO v3/v4, token storage, revocation, refresh tokens, ASP.NET Core Data Protection |

## 08 · AI Systems
Preparing enterprise data for AI agents, grounding LLM answers, designing agentic systems, and GPU inference fundamentals.

| Topic | Covers |
|---|---|
| [AI-Ready Data & Vector Migration](08-ai-systems/ai-data-readiness-vector-migration-notes.md) | What to embed vs expose as tools, rows → documents, parsing & chunking, embeddings, vector DBs & ANN indexes, ACLs, backfill, CDC sync, re-embedding, MCP tools |
| [RAG (Retrieval-Augmented Generation)](08-ai-systems/rag-retrieval-augmented-generation-notes.md) | Hybrid search, reranking, query rewriting, GraphRAG, agentic RAG, prompting & citations, evaluation, prompt injection, cost & latency |
| [AI Agents & Multi-Agent Strategies](08-ai-systems/ai-agents-multi-agent-strategies-notes.md) | Workflows vs agents, agent loop & tool design, context engineering & memory, multi-agent topologies, MCP vs A2A, durable execution & human-in-the-loop, failure modes, agent security, evals, cost |
| [Read Aman Chadha's notes on AI](https://aman.ai/) | If you are serious about AI must read it. |

### 08 · AI Systems › Inference › CUDA

| Topic | Covers |
|---|---|
| [CUDA Step-by-Step](08-ai-systems/inference/cuda/CUDA_Step-by-Step_Notes.md) | CUDA programming fundamentals, step by step |
| [CUDA Kernels Step-by-Step](08-ai-systems/inference/cuda/CUDA%20Kernels%20Step-by-Step%20Notes.md) | Writing and understanding CUDA kernels |
| [CPU–GPU Interaction: Complete Execution Walkthrough](08-ai-systems/inference/cuda/CPU-GPU%20Interaction%20Complete%20Execution%20Walkthrough.md) | How work flows between CPU and GPU during execution |

## 09 · Design Walkthroughs (Staff-level practice)
Full 45-minute interview walkthroughs: clarifying questions, estimates tied to decisions, deep dives, failure modes, interviewer pushback, and what separates Staff from Senior answers. Start with the framework.

| Topic | Main deep dives |
|---|---|
| [Staff Design Interview Framework](09-design-walkthroughs/staff-design-interview-framework.md) | Rubric dimensions, 45-minute plan, handling pushback, Staff vs Senior signals |
| [1 · Global Distributed Rate Limiter](09-design-walkthroughs/walkthrough-01-distributed-rate-limiter.md) | Algorithms, local leases vs global accuracy, hot keys, failure policy |
| [2 · News Feed](09-design-walkthroughs/walkthrough-02-news-feed.md) | Hybrid fan-out, celebrity problem, timeline cache, ranking, read-time correctness |
| [3 · Chat / Messaging](09-design-walkthroughs/walkthrough-03-chat-messaging.md) | Connection tier, sequence numbers, delivery guarantees, multi-device sync, presence |
| [4 · Distributed Key-Value Store](09-design-walkthroughs/walkthrough-04-distributed-key-value-store.md) | Range partitioning, Raft per range, Dynamo alternative, LSM engine, membership |
| [5 · Metrics Monitoring & Alerting](09-design-walkthroughs/walkthrough-05-metrics-monitoring-system.md) | Ingestion, TSDB compression, cardinality, query limits, alerting reliability |
| [6 · Payment System](09-design-walkthroughs/walkthrough-06-payment-system.md) | Idempotency at every hop, unknown outcomes, double-entry ledger, reconciliation |
| [7 · Collaborative Document Editor](09-design-walkthroughs/walkthrough-07-collaborative-editor.md) | OT vs CRDT, single owner per document, durable ACKs, offline merge |
| [8 · Healthcare Appointment Scheduling](09-design-walkthroughs/walkthrough-08-healthcare-scheduling-platform.md) | Double-booking prevention, EHR sagas, cells & tenancy, PHI compliance |
| [Deep-Dive Ladders](09-design-walkthroughs/deep-dive-ladders.md) | Three levels of follow-up questions (mechanism → failure & scale → judgment) for 24 core topics, strong-answer outlines, red flags, Staff moves, self-scoring sheet |

## 10 · Linux
How the operating system under every service, container and node really behaves.

| Topic | Covers |
|---|---|
| [Networking for System Design (incl. Linux networking)](10-linux/networking-system-design-notes.md) | OSI to end-to-end flow, addressing, routing, NAT, DNS, TCP/UDP/QUIC, TLS, load balancers, CDN, VPC design; **Linux networking:** kernel packet path, sockets & epoll, TCP states, netfilter/conntrack, namespaces & veth, eBPF/XDP, ndots trap, sysctl tuning, toolkit; 6 design scenarios |
| [Linux OS Fundamentals](10-linux/linux-os-fundamentals-notes.md) | Processes & threads, process states & load average, signals & graceful shutdown, PID 1 in containers, virtual memory, page cache, OOM killer, .NET/JVM memory in containers, CPU scheduling & throttling, NUMA, I/O path, fsync & durability, disk performance, file system gotchas |
| [Linux Containers, Security & Operations](10-linux/linux-containers-security-operations-notes.md) | Containers from first principles, namespaces, cgroups v2, overlay images, capabilities/seccomp/AppArmor/SELinux, containers vs gVisor vs microVMs, permissions, host hardening, systemd units, journald & logrotate, shell toolkit |
| [Linux Performance & Troubleshooting](10-linux/linux-performance-troubleshooting-notes.md) | USE & RED methods, 60-second checklist, tools per resource, perf & flame graphs, off-CPU analysis, eBPF tools, strace, .NET/JVM diagnostics, troubleshooting framework, 10 real scenarios |

## 11 · Kubernetes
Running containers at scale: how the cluster works and how to operate workloads on it.

| Topic | Covers |
|---|---|
| [Kubernetes](11-k8s/k8s.md) | Architecture, reconciliation loop, networking (Services, EndpointSlices, Ingress vs Gateway API), workload types, ConfigMaps & Secrets (external vaults, config rollouts), probes, resources & QoS, storage, scheduling, autoscaling, rollouts, port-forward/exec/debug access, RBAC & NetworkPolicies, Helm/GitOps, troubleshooting, kubectl cheat sheet (architecture diagram in [`images/`](11-k8s/images/k8s-architecture.png)) |
| [Kubernetes Complete](11-k8s/k8s-complete.md) | Kubernetes notes |
| [Kubernetes Networking Deep Dive](11-k8s/k8s-networking-deep-dive.md) | Network model, Pod networking & CNI internals, overlay vs routing vs VPC-native, AKS/EKS/GKE CNI options, IP planning & dual-stack, EndpointSlices, kube-proxy modes (nftables, IPVS deprecation, eBPF), external traffic policies, topology-aware routing, CoreDNS, Gateway API v1.5/v1.6, egress, NetworkPolicy semantics, ClusterNetworkPolicy, sidecar vs ambient mesh, multi-cluster, scale limits, troubleshooting runbook, design scenarios |

## 12 · Systems Papers
The landmark papers behind modern infrastructure: what each system solved, how it works, and what to reuse in designs.

| Topic | Covers |
|---|---|
| [Google Systems Papers](12-systems-papers/google-systems-papers-notes.md) | GFS, Colossus, Chubby, Bigtable, Spanner (TrueTime), Borg, Zanzibar (zookies, ReBAC), Dapper, Monarch — architectures, trade-offs, open-source descendants, cross-paper patterns, interview Q&A, reading list |
| [Companion Systems Papers](12-systems-papers/companion-systems-papers-notes.md) | MapReduce, Percolator, Dynamo (consistent hashing, sloppy quorums, vector clocks), Raft, Kafka, The Tail at Scale (hedged/tied requests) — leaderless vs consensus camps, cross-paper patterns, interview Q&A, reading list |

---

## Suggested next topics
- Staff leadership & behavioral stories
