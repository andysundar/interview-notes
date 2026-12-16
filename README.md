# System Design Notes — Index

Study notes for system design interview preparation, grouped by area and listed in suggested study order. Each note ends with practice questions and a one-page cheat sheet.

## Folder structure

```
system-design-notes/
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
├── 09-design-walkthroughs/
├── 10-k8s/
└── 11-linux/

```

---

## 00 · Interview Foundations
Quick estimation skills used in every design discussion.

| # | Topic | Covers |
|---|---|---|
| 0 | [Capacity Planning & Back-of-the-Envelope Estimation](00-interview-foundations/capacity-planning-estimation-notes.md) | Numbers to know, QPS/storage/bandwidth/cache/server estimates, Little's Law, utilization, worked examples, production capacity planning, load testing, cost |

## 01 · Networking Fundamentals
How bytes move between machines, from addressing up to application protocols.

| # | Topic | Covers |
|---|---|---|
| 1 | [Internet Protocol (IP)](01-networking-fundamentals/internet-protocol-system-design-notes.md) | IPv4/IPv6, CIDR & subnetting, NAT, routing & BGP, MTU, anycast, cloud VPC & Kubernetes networking |
| 2 | [TCP](01-networking-fundamentals/tcp-system-design-notes.md) | Handshake, TIME_WAIT, flow & congestion control, Nagle, keepalives, connection management at scale |
| 3 | [UDP, QUIC & HTTP/3](01-networking-fundamentals/udp-quic-http3-system-design-notes.md) | UDP use cases, NAT traversal, QUIC handshake & streams, connection migration, deploying HTTP/3 |
| 4 | [TLS](01-networking-fundamentals/tls-system-design-notes.md) | TLS 1.3 handshake, certificates & PKI, revocation, certificate automation, mTLS, termination patterns |
| 5 | [HTTP/1.1 vs HTTP/2 vs HTTP/3](01-networking-fundamentals/http-versions-system-design-notes.md) | HTTP semantics (incl. QUERY), caching headers, multiplexing, head-of-line blocking, gRPC, security |
| 6 | [DNS](01-networking-fundamentals/dns-system-design-notes.md) | Resolution, caching & TTLs, GeoDNS & traffic routing, cloud/Kubernetes DNS, DNSSEC, DoH/DoT |

## 02 · Traffic & Edge
Getting requests to the right place quickly and safely.

| # | Topic | Covers |
|---|---|---|
| 7 | [CDNs & Edge Computing](02-traffic-and-edge/cdn-edge-computing-system-design-notes.md) | Caching tiers, cache keys, invalidation, origin protection, video delivery, edge functions, multi-CDN |
| 8 | [Load Balancers & Proxies](02-traffic-and-edge/load-balancers-proxies-system-design-notes.md) | L4 vs L7, algorithms, health checks, Envoy, Gateway API, cloud LBs, global load balancing |
| 9 | [API Gateways, Rate Limiting & API Design](02-traffic-and-edge/api-gateway-rate-limiting-api-design-notes.md) | Gateway patterns & BFF, rate limiting algorithms, REST design, pagination, idempotency, versioning, API security |

## 03 · Async & Real-Time Communication
Pushing data to clients and decoupling services.

| # | Topic | Covers |
|---|---|---|
| 10 | [Real-Time Communication](03-async-and-realtime/realtime-communication-system-design-notes.md) | Polling, long polling, SSE, WebSockets, WebTransport, connection tiers at scale, delivery & ordering |
| 11 | [Message Queues & Event Streaming](03-async-and-realtime/message-queues-event-streaming-notes.md) | Queue vs log, delivery semantics, Kafka, RabbitMQ, SQS, outbox/inbox, DLQs, sagas, event sourcing |
| 12 | [Stream Processing](03-async-and-realtime/stream-processing-system-design-notes.md) | Event time, windows, watermarks, late data, state & checkpoints, Flink, Kafka Streams |

## 04 · Data & Storage
Storing, scaling and keeping data correct.

| # | Topic | Covers |
|---|---|---|
| 13 | [Caching Strategies](04-data-and-storage/caching-strategies-system-design-notes.md) | Cache-aside & write patterns, invalidation, consistency races, stampedes, Redis deep dive |
| 14 | [Database Scaling](04-data-and-storage/database-scaling-system-design-notes.md) | Replication, read replicas, lag anomalies, failover, partitioning, sharding & resharding, distributed SQL |
| 15 | [Consistency & Distributed Transactions](04-data-and-storage/consistency-distributed-transactions-notes.md) | Consistency models, isolation levels, CAP, PACELC, clocks, Raft/Paxos, 2PC, sagas, TCC, CRDTs |
| 15a | [NoSQL Data Modeling (DynamoDB, Cosmos DB, Cassandra)](04-data-and-storage/nosql-data-modeling-notes.md) | Access-pattern design, partition/sort keys, single-table design, embedding vs referencing, hot partitions, time series, indexes, multi-tenancy |
| 15b | [Storage Engines & Database Internals](04-data-and-storage/storage-engines-database-internals-notes.md) | B-trees vs LSM-trees, compaction, WAL & crash recovery, buffer pool, MVCC & vacuum, indexes, column stores, query processing |

## 05 · Microservices & Operations
Running many services reliably in production.

| # | Topic | Covers |
|---|---|---|
| 16 | [Service Discovery & Service Mesh](05-microservices-operations/service-discovery-service-mesh-notes.md) | Discovery models, registries, Kubernetes discovery, mesh architecture, Istio ambient, mTLS, adoption |
| 17 | [Resilience Patterns](05-microservices-operations/resilience-patterns-system-design-notes.md) | Timeouts, retries, circuit breakers, bulkheads, load shedding, cascading failures, cells, chaos testing |
| 18 | [Observability](05-microservices-operations/observability-system-design-notes.md) | Metrics, logs, traces, OpenTelemetry (.NET & Lambda), sampling, SLOs, burn-rate alerting |
| 18b | [Deployment & Release Engineering](05-microservices-operations/deployment-release-engineering-notes.md) | CI/CD, DORA metrics, rolling/blue-green/canary/rings, progressive delivery, feature flags, schema migrations, GitOps |
| 18a | [Observability at Organizational Scale](05-microservices-operations/observability-at-scale-organization-notes.md) | Operating model, telemetry standards, golden-path SDKs, Collector pipeline architecture, cost governance, SLO program, vendor migration, rollout plan |
| 18c | [Multi-Region & Disaster Recovery](05-microservices-operations/multi-region-disaster-recovery-notes.md) | Failure domains, RPO/RTO, DR strategies, cross-region data patterns, failover/failback, split brain, backups & ransomware, DR testing |

## 06 · Security
Identity, access, secrets and isolation across the whole system.

| # | Topic | Covers |
|---|---|---|
| 19 | [Security Architecture](06-security/security-architecture-system-design-notes.md) | OAuth 2.1 & OIDC flows, tokens, DPoP, BFF, workload identity, RBAC/ABAC/ReBAC, zero trust, secrets, encryption, multi-tenant isolation |
| 19a | [Cookies, Sessions, JWT & PASETO](06-security/web-authentication-cookies-sessions-jwt-paseto-notes.md) | Transport vs state, cookie attributes & prefixes, server-side sessions, JWT validation & attacks, PASETO v3/v4, token storage, revocation, refresh tokens, ASP.NET Core Data Protection |

## 07 · AI Systems
Preparing enterprise data for AI agents and grounding LLM answers in it.

| # | Topic | Covers |
|---|---|---|
| 20 | [AI-Ready Data & Vector Migration](07-ai-systems/ai-data-readiness-vector-migration-notes.md) | What to embed vs expose as tools, rows → documents, parsing & chunking, embeddings, vector DBs & ANN indexes, ACLs, backfill, CDC sync, re-embedding, MCP tools |
| 21 | [RAG (Retrieval-Augmented Generation)](07-ai-systems/rag-retrieval-augmented-generation-notes.md) | Hybrid search, reranking, query rewriting, GraphRAG, agentic RAG, prompting & citations, evaluation, prompt injection, cost & latency |

## 08 · Design Walkthroughs (Staff-level practice)
Full 45-minute interview walkthroughs: clarifying questions, estimates tied to decisions, deep dives, failure modes, interviewer pushback, and what separates Staff from Senior answers. Start with the framework.

| # | Topic | Main deep dives |
|---|---|---|
| 22 | [Staff Design Interview Framework](08-design-walkthroughs/staff-design-interview-framework.md) | Rubric dimensions, 45-minute plan, handling pushback, Staff vs Senior signals |
| 23 | [Global Distributed Rate Limiter](08-design-walkthroughs/walkthrough-01-distributed-rate-limiter.md) | Algorithms, local leases vs global accuracy, hot keys, failure policy |
| 24 | [News Feed](08-design-walkthroughs/walkthrough-02-news-feed.md) | Hybrid fan-out, celebrity problem, timeline cache, ranking, read-time correctness |
| 25 | [Chat / Messaging](08-design-walkthroughs/walkthrough-03-chat-messaging.md) | Connection tier, sequence numbers, delivery guarantees, multi-device sync, presence |
| 26 | [Distributed Key-Value Store](08-design-walkthroughs/walkthrough-04-distributed-key-value-store.md) | Range partitioning, Raft per range, Dynamo alternative, LSM engine, membership |
| 27 | [Metrics Monitoring & Alerting](08-design-walkthroughs/walkthrough-05-metrics-monitoring-system.md) | Ingestion, TSDB compression, cardinality, query limits, alerting reliability |
| 28 | [Payment System](08-design-walkthroughs/walkthrough-06-payment-system.md) | Idempotency at every hop, unknown outcomes, double-entry ledger, reconciliation |
| 29 | [Collaborative Document Editor](08-design-walkthroughs/walkthrough-07-collaborative-editor.md) | OT vs CRDT, single owner per document, durable ACKs, offline merge |
| 30 | [Healthcare Appointment Scheduling](08-design-walkthroughs/walkthrough-08-healthcare-scheduling-platform.md) | Double-booking prevention, EHR sagas, cells & tenancy, PHI compliance |

---

## Suggested next topics
- Deep-dive ladders (three levels of follow-up questions per core topic)
- Google systems papers (GFS/Colossus, Bigtable, Spanner, Borg, Chubby, Zanzibar, Dapper, Monarch)
- Staff leadership & behavioral stories
