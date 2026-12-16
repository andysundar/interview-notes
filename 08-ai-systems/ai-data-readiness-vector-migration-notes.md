# Making Existing Data AI-Ready: Migrating to Vector Databases, Embeddings & Data Pipelines for AI Agents — System Design Notes

> Goal: take data that already lives in relational databases, document stores, file shares and SaaS systems, and make it usable by AI assistants and agents — deciding what to embed vs what to expose as tools, transforming records into retrievable documents, generating and storing embeddings, keeping them fresh and secure, and operating the pipeline at scale.
>
> Progression: **What "AI-Ready Data" Means → Three Access Patterns for Agents (retrieval, tools/APIs, structured queries) → Embeddings Fundamentals → Choosing an Embedding Model → Vector Databases & Indexes → Migration Plan (inventory → classify → design documents → chunk → enrich → embed → load → validate) → Turning Relational Rows into Documents → Unstructured Content Processing → Metadata & Access Control → Initial Backfill → Incremental Sync (CDC) → Re-Embedding & Versioning → Deletes & Compliance → Making Data Usable by Agents (tools, MCP, semantic layer) → Quality & Evaluation → Cost & Capacity → Architecture Reference → Worked Example → Interview Q&A**
>
> Companion note: `rag-retrieval-augmented-generation-notes.md` (how retrieval feeds generation).
> Related: `database-scaling-system-design-notes.md`, `message-queues-event-streaming-notes.md` (CDC/outbox), `storage-engines-database-internals-notes.md` (vector indexes), `security-architecture-system-design-notes.md` (authorization, multi-tenancy).

---

## 1. What "AI-Ready Data" Means

An LLM-based assistant or agent can only be as good as the data it can **find**, **understand**, **trust** and is **allowed** to use.

| Property | Meaning | Typical gap in existing systems |
|---|---|---|
| **Discoverable** | The model/agent can find relevant information for a natural-language question | Data hidden in normalized tables, codes, PDFs, scanned images |
| **Understandable** | Content has enough context to be interpreted (labels, units, relationships, definitions) | Column names like `st_cd`, foreign keys, codes (ICD-10, internal enums) without descriptions |
| **Fresh** | Reflects current state within an agreed lag | Nightly exports, stale indexes |
| **Accurate & deduplicated** | One version of the truth, quality-checked | Duplicates across systems, conflicting values |
| **Governed** | Permissions, PII/PHI handling, lineage, retention | Copying data into a vector store bypasses the source system's access controls |
| **Actionable** | Agents can perform operations safely through well-defined interfaces | Only UI workflows exist, no APIs; APIs without clear semantics |
| **Measurable** | You can evaluate whether answers are correct | No ground-truth question sets |

**Key mindset:** a vector database is **not** a replacement for your system of record. It's a **derived, searchable index** of content, built and maintained by pipelines, with the source database remaining authoritative.

---

## 2. Three Ways Agents Access Enterprise Data

Not all data should be embedded. Choose the access pattern by data shape and question type.

| Pattern | How | Best for | Examples |
|---|---|---|---|
| **1. Semantic retrieval (vector/hybrid search)** | Embed text; retrieve passages by meaning | **Unstructured or semi-structured text**: documents, policies, notes, tickets, emails, knowledge bases, product descriptions, clinical notes, chat transcripts | "What's our policy on refunds after 30 days?" "Summarize similar past incidents" |
| **2. Tools / APIs (function calling, MCP servers)** | Agent calls existing services with typed parameters | **Live, transactional, precise data and actions**; authorization already enforced | "What's the status of order 123?" "Book an appointment Tuesday 10am" "Cancel the subscription" |
| **3. Structured queries (text-to-SQL / semantic layer)** | Agent generates queries against a governed model of tables/metrics | **Aggregations, filters, numbers** over structured data | "How many admissions last month by department?" "Top 10 customers by revenue" |

```
User question ─► Agent (LLM + planner)
                    ├─ search_knowledge(query)        → vector/hybrid index (derived from docs + text fields)
                    ├─ get_patient_appointments(id)    → existing API (authZ, live data)
                    └─ query_metrics(metric, filters)  → semantic layer / read-only SQL over governed views
```

### Why not embed every database row?
| Problem | Explanation |
|---|---|
| Numbers & exact matches | Embeddings capture meaning, not precise values; "orders over ₹10,000 in March" needs SQL filters |
| Freshness | Transactional data (balances, stock, statuses) changes constantly; APIs give live values |
| Aggregations | Vector search returns top-k similar items, not counts/sums |
| Cost & noise | Millions of near-identical rows (log lines, line items) add cost and retrieval noise |
| Security | Duplicating sensitive data widens the attack surface |

**Rule of thumb:** embed **text that people would read to answer questions**; expose **records and actions** through tools; expose **analytics** through a governed query layer.

---

## 3. Embeddings Fundamentals

An **embedding** is a dense numeric vector (e.g., 384–3,072 dimensions) produced by a model such that **semantically similar inputs are close** in vector space.

```
"chest pain on exertion"      → [0.021, -0.113, 0.087, …]  ┐ close
"angina when climbing stairs" → [0.019, -0.108, 0.091, …]  ┘
"invoice overdue reminder"    → [-0.204, 0.055, -0.010, …]   far
```

| Concept | Detail |
|---|---|
| Dimensions | Size of the vector; more dims → more expressive, more storage/compute. Some models support **Matryoshka** truncation (use first 256/512 dims with modest quality loss) |
| **Similarity metrics** | **Cosine similarity** (angle), **dot product** (fast; equals cosine for normalized vectors), **Euclidean/L2** distance. Use the metric the model was trained for; normalize vectors when using dot product |
| Token limits | Embedding models accept a maximum input length (e.g., 512–8,192 tokens) → long content must be **chunked** |
| Dense vs sparse | Dense embeddings capture semantics; **sparse** representations (BM25, SPLADE) capture exact terms — combining them (**hybrid search**) beats either alone |
| Asymmetric retrieval | Many models use different prefixes/modes for **queries vs documents** (e.g., "query:" / "passage:") — follow model instructions |
| Multilingual | Multilingual models map different languages into the same space (important for Indian languages, global users) |
| Multimodal | Image/text (CLIP-style) and document-image models for scanned forms, diagrams |
| Domain fit | General models may miss domain semantics (medical, legal, code); evaluate domain-specific or fine-tuned models |

**Important:** vectors from different models (or versions) are **not comparable**. Changing the model means **re-embedding everything**.

---

## 4. Choosing an Embedding Model

| Option | Examples (check current versions/leaderboards) | Pros | Cons |
|---|---|---|---|
| Hosted API | OpenAI text-embedding-3 family, Azure OpenAI, Cohere Embed, Voyage AI, Google Gemini/Vertex embeddings, Amazon Titan / Bedrock | Strong quality, no infra, easy scaling | Per-token cost, rate limits, data leaves your environment (check data handling/BAA/regions), vendor lock-in |
| Open-weight self-hosted | BGE (incl. multilingual BGE-M3), E5, GTE, Nomic, Jina, Snowflake Arctic Embed, sentence-transformers models | Data stays in your network, no per-token fees, fine-tunable | GPU/CPU infrastructure, ops, throughput tuning |
| Domain-specific | Biomedical/clinical, legal, code embedding models | Better domain recall | Narrower; maintenance |

### Selection criteria
| Criterion | Questions |
|---|---|
| **Retrieval quality on YOUR data** | Build an evaluation set (§16) and measure recall@k — public leaderboards (MTEB) are a starting point, not an answer |
| Languages | English only? Hindi/Bengali/regional languages? Mixed scripts? |
| Max input length | Fits your chunk sizes? |
| Dimensions & storage | 10M chunks × 1,536 float32 dims ≈ 61 GB raw vectors (before index overhead) |
| Latency & throughput | Query-time embedding must be fast (tens of ms); batch throughput for backfills |
| Cost | Tokens × price for backfill + ongoing updates + queries |
| **Data residency & compliance** | Can PHI/PII be sent to this endpoint? Region? Contracts (BAA for HIPAA)? |
| Stability | Will the provider deprecate the model? Plan for re-embedding |

---

## 5. Vector Databases & Indexes

### Options
| Category | Examples | When to choose |
|---|---|---|
| **Extensions to your existing database** | **PostgreSQL + pgvector** (HNSW/IVFFlat; pgvectorscale), Azure SQL / SQL Server vector type & functions, MySQL HeatWave, Oracle AI Vector Search | Moderate scale (up to tens of millions of vectors with tuning), want transactions + joins + filters with relational data, fewer systems to run |
| **Search engines with vector support** | **Azure AI Search**, Elasticsearch, OpenSearch (k-NN), Vespa | Need **hybrid search** (BM25 + vectors), filters, facets, semantic ranking — strong default for enterprise RAG |
| Document/NoSQL with vectors | **Azure Cosmos DB** (NoSQL/MongoDB vCore vector search), MongoDB Atlas Vector Search, Redis (vector sets/search), DynamoDB + OpenSearch, Cassandra/DataStax | Vectors stored alongside operational documents |
| **Dedicated vector databases** | Pinecone, Qdrant, Weaviate, Milvus/Zilliz, Chroma, LanceDB | Very large scale, advanced vector features, multi-tenancy primitives, managed serverless |
| Object-storage-native vector stores | Low-cost vector storage on object storage (e.g., newer AWS offerings — verify availability) | Massive, infrequently queried corpora |

**Pragmatic default:** start with what you already operate (Postgres + pgvector, Azure AI Search, Cosmos DB) unless scale or features require a dedicated vector DB.

### Approximate nearest neighbor (ANN) indexes
Exact k-NN compares the query to every vector (O(n)) — too slow at scale. ANN indexes trade a little recall for big speedups.

| Index | How | Trade-offs |
|---|---|---|
| **HNSW** (Hierarchical Navigable Small World) | Multi-layer proximity graph; greedy search from top layer down | **High recall, low latency**, most popular; memory-heavy; slower builds; params `M`, `ef_construction`, `ef_search` |
| **IVF** (inverted file) | Cluster vectors (k-means) into lists; search only nearest clusters (`nprobe`) | Less memory, faster builds; recall depends on `nprobe`; needs training data |
| **IVF-PQ / product quantization** | Compress vectors into codes | Much smaller memory; some recall loss; good for billions |
| **DiskANN / Vamana** | Graph index designed for SSD | Large datasets beyond RAM (used in Azure services) |
| Flat (brute force) | Exact | Small datasets or filtered subsets; ground truth for evaluation |

### Quantization (reduce memory/cost)
| Type | Compression | Notes |
|---|---|---|
| float32 → float16 | 2× | Minimal quality loss |
| **Scalar (int8)** | 4× | Small recall loss |
| **Binary** | 32× | Large loss alone; use with **rescoring** on full-precision vectors |
| Product quantization | 10–60× | Tunable |
| Matryoshka truncation | Fewer dims | Model must support it |

### Filtering with vectors
Most real queries combine semantics with filters (tenant, date, document type, permissions):
| Approach | Issue |
|---|---|
| Post-filtering (ANN then filter) | May return too few results if filters are selective |
| Pre-filtering (filter then exact search) | Accurate; slower for large filtered sets |
| **Filtered ANN** (filter-aware graph traversal, as in modern engines) | Best; check engine support and behavior with highly selective filters |
| Partitioning by tenant (separate index/namespace/partition) | Isolation + performance for multi-tenant |

---

## 6. Migration Plan Overview

```
1. Discover & inventory      → which systems, tables, documents, owners, volumes, sensitivity
2. Define use cases & questions → what will users/agents ask? (drives everything else)
3. Classify data               → embed vs tool vs structured query; sensitivity (PII/PHI); retention
4. Design "retrievable documents" → entity-centric text views + metadata schema + permissions model
5. Extract                      → snapshots for backfill; CDC for changes
6. Transform & clean            → join, denormalize, decode codes, redact, deduplicate, normalize
7. Chunk                        → split long content into retrieval units
8. Enrich                       → metadata, summaries, titles, keywords, contextual prefixes
9. Embed                        → batch embedding with rate limiting, retries, idempotency
10. Load & index                → upsert into vector/hybrid index with metadata + ACLs
11. Validate & evaluate         → counts, sampling, retrieval quality metrics, security tests
12. Operate                     → incremental sync, monitoring, re-embedding, deletion handling
```

Treat it like any data platform project: **data contracts, lineage, idempotent pipelines, observability, and rollback (versioned indexes)**.

---

## 7. Discovery, Use Cases & Classification

### Start from questions, not tables
Collect 50–200 real questions from target users (support agents, clinicians, analysts, customers):
| Question | Data needed | Access pattern |
|---|---|---|
| "What does our discharge policy say about high-risk patients?" | Policy documents | Retrieval |
| "Show my upcoming appointments" | Appointments table (live) | Tool/API |
| "Which clinics had the most no-shows last quarter?" | Appointments + clinics (aggregates) | Semantic layer / SQL |
| "Has this patient reported similar symptoms before?" | Clinical notes (unstructured), encounters | Retrieval filtered by patient + permissions |
| "How do I fix error E1042 on the infusion pump?" | Manuals, past tickets | Retrieval |

### Data classification
| Class | Handling |
|---|---|
| Public / internal knowledge | Embed freely (still with tenant/role metadata) |
| Confidential business data | Embed with ACL metadata; private endpoints; encryption |
| **PII / PHI / payment data** | Minimize; redact or pseudonymize before embedding where possible; ensure embedding provider and vector store are compliant (regions, BAA); strict per-record authorization |
| Secrets / credentials | **Never** embed (scan and exclude) |
| Regulated retention | Respect deletion/retention in derived indexes |

> Embeddings are **not anonymization**: text can be partially reconstructed from embeddings (embedding inversion attacks), and the original chunk text is usually stored alongside vectors anyway. Treat vector stores with the same sensitivity as the source data.

---

## 8. Turning Relational Rows into Retrievable Documents

Normalized tables are optimized for transactions, not for language models. Build **entity-centric text views** ("documents") that read naturally.

### Example: from normalized tables to a document
```
Tables:
  products(id, name, category_id, description, warranty_months, status_cd)
  categories(id, name)
  product_specs(product_id, spec_key, spec_value)
  product_faq(product_id, question, answer)

Generated document (one per product):
  Title: AeroFlow 300 Infusion Pump
  Category: Infusion pumps
  Status: Active (sold and supported)
  Description: Volumetric infusion pump for hospital use…
  Specifications: Flow rate 0.1–999 ml/h; Battery 6 hours; Weight 2.1 kg
  Warranty: 24 months
  FAQs:
    Q: How often should the pump be calibrated?  A: Every 12 months…
Metadata: { product_id: 3001, category: "infusion-pumps", status: "active",
            tenant_id: "global", updated_at: "2026-11-30T10:12:00Z", source: "catalog-db" }
```

### Transformation guidelines
| Guideline | Why |
|---|---|
| **Denormalize** related data into one readable unit per entity (or per logical sub-entity) | Retrieval returns self-contained context |
| **Decode codes and enums** into human text (`status_cd = 'A'` → "Active"; ICD-10 code + description) | LLMs and embeddings understand words, not internal codes |
| Include units, labels and definitions | "Battery 6 hours" not "6" |
| Add titles and section headers | Better embeddings and citations |
| Keep **IDs and source references in metadata** (not just in text) | Filtering, citations, linking back to the system of record, deletion |
| Exclude volatile fields that change constantly (stock counts, balances) | Use tools for live values; avoid constant re-embedding |
| Template-driven generation (SQL views + templates, dbt models) | Reproducible, reviewable, testable |
| Optional **LLM-generated summaries** for complex records | Improves retrieval; validate for hallucinations; label as generated |
| Respect field-level sensitivity | Exclude or redact sensitive columns per use case |

### Granularity: what is one "document"?
| Option | Example | Use when |
|---|---|---|
| One per entity | Product, policy, knowledge article | Entity is cohesive and moderately sized |
| One per sub-entity/event | Each support ticket, each clinical note, each encounter summary | Questions target individual events |
| Rollup documents | "Patient medication history summary" | Questions need an overview (regenerate on change) |
| Multiple views of the same entity | Customer-facing vs internal versions | Different audiences/permissions |

---

## 9. Processing Unstructured Content

### Sources
File shares, SharePoint/OneDrive/Google Drive, Confluence/Notion, ticketing systems (Jira, ServiceNow, Zendesk), email, chat (Teams/Slack), PDFs, scanned forms, images, audio/video, EHR documents (discharge summaries, radiology reports), HL7/FHIR resources.

### Pipeline
```
Connector (incremental, with permissions) → file type detection → parsing/extraction → cleanup
→ structure detection (headings, tables, lists) → chunking → enrichment → redaction → embedding → index
```

| Step | Tools / techniques | Notes |
|---|---|---|
| **Parsing PDFs & Office docs** | Azure AI Document Intelligence, AWS Textract, Google Document AI, Unstructured, Apache Tika, Docling, PyMuPDF, LlamaParse | Preserve layout, headings, tables; handle multi-column layouts |
| **OCR** for scans/images | Document Intelligence, Textract, Tesseract | Quality varies — measure; handwriting is hard |
| Tables | Convert to Markdown/HTML or row-wise text; keep headers with each row group | Tables lose meaning when flattened carelessly |
| Images/diagrams | Multimodal model captions/descriptions; multimodal embeddings | Charts and diagrams often contain key facts |
| Audio/video | Speech-to-text transcripts with timestamps & speakers | Chunk by time/topic |
| Email/chat | Thread reconstruction, remove signatures/quoted replies, speaker attribution | Reduce noise |
| HTML/wiki | Strip navigation/boilerplate; keep headings and links | |
| Cleanup | Remove headers/footers, page numbers, duplicate boilerplate, encoding issues | Noise hurts retrieval |
| **Deduplication** | Exact hashes + near-duplicate detection (MinHash/SimHash, embedding similarity) | Duplicate chunks waste context window and bias results |
| Language detection | Route to appropriate models/analyzers | Multilingual corpora |

---

## 10. Chunking

Long content must be split into **chunks** that fit the embedding model and give the LLM focused context. (More detail in the RAG notes.)

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Fixed-size (tokens) with overlap | e.g., 400–800 tokens, 10–20% overlap | Simple, predictable | Splits mid-thought |
| Recursive / separator-based | Split by paragraphs → sentences → words until size fits | Respects natural boundaries | Size varies |
| **Structure-aware** | Split by headings/sections/list items/table boundaries; carry section path | Coherent chunks; great for manuals/policies | Needs good parsing |
| Semantic chunking | Split where embedding similarity between sentences drops | Topic-coherent | More compute; can produce uneven chunks |
| Record-based | One chunk per ticket/note/FAQ entry | Natural for event data | Very long records still need splitting |
| Parent–child (small-to-big) | Embed small chunks, return the larger parent section to the LLM | Precise retrieval + rich context | More storage/complexity |

### Practical defaults
- Start with **structure-aware chunks of ~300–800 tokens** with modest overlap; tune with evaluation.
- Prepend **context** to each chunk before embedding: document title, section headings, entity name, date (e.g., "Discharge Policy › High-risk patients › Follow-up"), or an LLM-generated one-sentence chunk context (**contextual retrieval**).
- Store `chunk_index`, `parent_id`, character/page offsets for citations and reconstruction.

---

## 11. Metadata & Access Control

### Metadata schema (example)
```json
{
  "id": "kb-1042#chunk-3",
  "doc_id": "kb-1042",
  "chunk_index": 3,
  "text": "…chunk text…",
  "embedding": [/* vector */],
  "title": "Discharge Policy",
  "section_path": ["Discharge Policy", "High-risk patients", "Follow-up"],
  "source_system": "sharepoint",
  "source_url": "https://…/DischargePolicy.docx",
  "doc_type": "policy",
  "tenant_id": "hosp-042",
  "department": ["cardiology"],
  "language": "en",
  "sensitivity": "internal",
  "acl": { "groups": ["clinicians-hosp042"], "users": [] },
  "valid_from": "2026-01-01", "valid_to": null,
  "source_updated_at": "2026-11-28T09:30:00Z",
  "ingested_at": "2026-11-28T09:35:12Z",
  "embedding_model": "model-x-v2", "embedding_dim": 1024,
  "content_hash": "sha256:…",
  "pipeline_version": "2026.11.3"
}
```

| Metadata purpose | Fields |
|---|---|
| Filtering | tenant, doc_type, department, date, language, product, region |
| **Security trimming** | ACL groups/users, sensitivity, tenant |
| Freshness & lineage | source timestamps, ingested_at, pipeline_version, content_hash |
| Citations | title, URL, page/section, chunk offsets |
| Lifecycle | embedding_model, valid_from/to, deleted flags |

### Enforcing permissions (critical)
**The vector index must never let users retrieve content they couldn't see in the source system.**

| Approach | How | Trade-offs |
|---|---|---|
| **Security trimming via metadata filters** | Store ACLs (groups/users/tenant) per chunk; at query time filter by the caller's identity claims (groups from the IdP token) | Common and fast; ACLs must be synced when permissions change; group explosion for large ACLs |
| Partition per tenant (index/namespace/collection) | Hard isolation for multi-tenant SaaS | More indexes to manage; good default for B2B |
| Post-retrieval authorization check | Re-check each result against the source system/authorization service (e.g., OpenFGA/Zanzibar) before passing to the LLM | Accurate with live permissions; added latency |
| Agent tools with user-delegated tokens | The agent calls APIs on behalf of the user (OAuth token exchange/OBO) so the source system enforces authZ | Strongest for live data; tool-based |
| Separate indexes per sensitivity level | Different stores/keys for PHI vs general content | Isolation for compliance |

Also: permission changes in the source (user removed from group, document restricted) must propagate to the index quickly — include ACL changes in the sync pipeline.

---

## 12. Initial Backfill

### Process
```
Snapshot source (consistent read: DB snapshot/read replica/export at LSN X)
  → transform to documents → chunk → enrich → embed (batched) → upsert into NEW index version
  → record watermark (LSN/timestamp X) for CDC to resume from
```

| Concern | Practice |
|---|---|
| **Don't hammer production** | Read from replicas/snapshots/exports; throttle |
| **Idempotency** | Deterministic chunk IDs (`doc_id#chunk_n` or content hash) → safe retries and upserts |
| Embedding API limits | Batch requests (many inputs per call), parallel workers with token-bucket rate limiting, exponential backoff + jitter on 429s, use batch APIs where offered (cheaper, async) |
| Checkpointing | Resume after failures without re-embedding everything (track processed IDs/watermarks) |
| **Content-hash caching** | Skip re-embedding unchanged text (hash → embedding cache) |
| Bulk loading | Load vectors in bulk, then build/optimize ANN indexes (building HNSW after bulk load is often faster) |
| Consistency with CDC | Start CDC capture **before** the snapshot finishes (or from the snapshot's LSN) so no changes are missed; dedupe overlaps via idempotent upserts |
| Monitoring | Docs processed/sec, tokens/sec, error rates, cost so far, ETA |

### Pipeline compute options
Azure Data Factory/Fabric pipelines, Databricks/Spark, AWS Glue, Airflow/Dagster/Prefect orchestrations, Azure Functions/Container Apps jobs, Kubernetes jobs, built-in indexers (Azure AI Search indexers with integrated vectorization and skillsets), managed knowledge-base services (e.g., Bedrock Knowledge Bases, Vertex AI Search) for simpler cases.

---

## 13. Incremental Sync: Keeping Vectors Fresh

### Change capture options
| Method | How | Notes |
|---|---|---|
| **CDC from database logs** | Debezium (Postgres/MySQL/SQL Server/Oracle/MongoDB) → Kafka/Event Hubs → embedding workers; SQL Server CDC/Change Tracking; Cosmos DB change feed; DynamoDB Streams | Captures every change, low latency, no app changes |
| **Transactional outbox** | App writes domain events (e.g., `ProductUpdated`) in the same transaction → relay → embedding pipeline | Business-level events, explicit contracts |
| Timestamp polling | `WHERE updated_at > watermark` | Simple; misses deletes unless soft-deleted; clock/ordering issues |
| Source connectors with delta APIs | SharePoint/Graph delta queries, Confluence/Jira webhooks, Google Drive changes API | For SaaS content |
| Indexer schedules | Azure AI Search indexers with change detection & deletion detection | Managed option |

### Update pipeline
```
Change event (entity_id, op, version/LSN)
  → debounce/coalesce rapid updates per entity (e.g., 30–60 s)
  → load full current entity state from source (read model/API) — events may be partial/out of order
  → rebuild document → chunk → compare content hashes with existing chunks
  → embed only changed chunks → upsert; delete chunks that no longer exist (chunk count may shrink)
  → update ACL/metadata-only changes without re-embedding
```

| Concern | Practice |
|---|---|
| Ordering | Use version/LSN; ignore stale events (`if event.version <= indexed.version: skip`) |
| Partial updates | Re-read current state from the source rather than patching from events |
| **Metadata-only changes** (permissions, status) | Update metadata without new embeddings (cheaper) |
| Freshness SLO | Define acceptable lag (e.g., 95% of changes searchable within 5 minutes); monitor end-to-end lag |
| Backpressure | Bulk updates (migrations, mass imports) → queue and throttle; prioritize interactive updates |
| Failure handling | Retries, DLQ for poison documents (parse failures), alerting |

---

## 14. Re-Embedding & Index Versioning

You **will** re-embed: better models, changed chunking, new enrichment, bug fixes.

### Blue/green index migration
```
index v1 (model A, chunking v1)  ← serving traffic
build index v2 (model B, chunking v2) from source in parallel (backfill + CDC dual-write)
evaluate v2 vs v1 on the golden question set (+ shadow traffic)
switch alias/route: "kb-current" → v2   (instant rollback: point back to v1)
keep v1 for rollback window → delete
```
| Practice | Why |
|---|---|
| Store `embedding_model` and `pipeline_version` per record | Know what produced each vector |
| **Index aliases** (search engines) or versioned collections | Zero-downtime switches |
| Dual-write CDC to old and new index during migration | No gap in freshness |
| Never mix vectors from different models in one index | Similarity becomes meaningless |
| Budget re-embedding cost | Same token volume as backfill |
| Keep source text and transformation code versioned | Reproducible rebuilds |

---

## 15. Deletes, Retention & Compliance

| Requirement | Implementation |
|---|---|
| Source record deleted | CDC delete event → delete all chunks by `doc_id` (deterministic IDs make this easy); periodic reconciliation job compares source IDs vs index IDs to catch misses |
| **Right to erasure** (GDPR, DPDP) | Find all derived artifacts: vector index, caches, logs, evaluation datasets, fine-tuning data, backups (per retention policy) |
| Retention policies | `valid_to`/TTL metadata; scheduled purges |
| Legal hold | Suspend deletion for flagged records |
| Audit | Log ingestion, deletion and access (who retrieved which documents) |
| Residency | Vector stores and embedding endpoints in approved regions |
| Encryption | At rest (CMK where required), in transit, private endpoints |
| **Backups of vector indexes** | Usually rebuildable from source — decide whether to back up (faster recovery) or rebuild (simpler compliance) |

---

## 16. Making Data Usable by Agents (Beyond Vectors)

### Tools over existing systems
- Wrap existing APIs as **agent tools** with clear names, descriptions, typed parameters and examples (function calling).
- **Model Context Protocol (MCP)**: an open standard for exposing tools, resources and prompts to AI applications via MCP servers (e.g., a "patients" MCP server exposing `search_patients`, `get_appointments`, `create_referral`).
- Design tools around **tasks** (`book_appointment`) rather than raw CRUD; return concise, structured results (JSON with only needed fields) to save context tokens.
- **Authorization:** tools execute with the **end user's delegated identity** (OAuth token exchange/OBO), not a superuser service account; enforce object-level checks in the API.
- **Safety:** read-only tools by default; write/destructive tools require confirmation (human-in-the-loop), idempotency keys, rate limits, audit logs.
- Validate tool inputs server-side (agents can hallucinate parameters); return actionable error messages.

### Semantic layer for structured questions
| Component | Purpose |
|---|---|
| Curated, read-only views / data marts | Stable, documented tables for agents (not raw OLTP schemas) |
| **Data catalog & descriptions** | Table/column descriptions, business definitions, units, sample values, allowed joins |
| Metrics layer | Pre-defined metrics ("active patients", "no-show rate") with canonical SQL (dbt Semantic Layer, Cube, LookML, Power BI semantic models) |
| Text-to-SQL guardrails | Read-only credentials, row-level security, query timeouts and row limits, allow-listed schemas, query validation, cost limits |
| Example queries | Few-shot examples of question → SQL improve accuracy |

### Knowledge graphs (optional)
For highly connected domains (patients ↔ conditions ↔ medications ↔ providers), a graph (Neo4j, Cosmos DB Gremlin, Neptune) or **GraphRAG**-style entity/relationship extraction supports multi-hop questions ("Which patients on drug X also saw cardiology?") better than flat chunks.

### Agent-friendly data documentation
- Glossary of domain terms and abbreviations (clinical abbreviations, internal acronyms).
- Entity descriptions and relationships.
- "How to answer common questions" playbooks (which tool/index to use).
- These can themselves be retrievable documents and system prompt material.

---

## 17. Quality, Validation & Evaluation

### Pipeline validation
| Check | Example |
|---|---|
| Completeness | Source entity count vs indexed doc count per type/tenant |
| Freshness | Max/avg lag between source update and index update |
| Parsing quality | Empty/garbled text rates, OCR confidence, table extraction spot checks |
| Chunk stats | Distribution of chunk sizes; very short/very long chunks |
| Duplicates | Near-duplicate rate |
| Sensitive data | PII/PHI detectors on chunks (Presidio, cloud DLP) to verify redaction |
| ACL coverage | Every chunk has ACL/tenant metadata; no "public by accident" |
| Embedding sanity | Norms, NaNs, dimension mismatches, model version consistency |

### Retrieval evaluation (before agents use it)
- **Golden dataset:** questions with known relevant documents/chunks (from SMEs, logs, or LLM-generated then human-reviewed).
- Metrics: **recall@k**, precision@k, **MRR**, **nDCG** (see RAG notes).
- Compare: chunking strategies, embedding models, hybrid vs vector-only, reranking.
- **Security tests:** users from tenant A must never retrieve tenant B chunks; users without group membership must not retrieve restricted documents.

### Data quality fixes often beat model changes
Bad parsing, missing titles, undecoded codes, duplicates and stale content cause more failures than embedding model choice.

---

## 18. Cost & Capacity Estimation

### Embedding cost (formula)
```
Backfill tokens = Σ (chunk tokens incl. overlap & context prefixes)
Example: 2M documents × avg 3 chunks × 500 tokens = 3B tokens
Cost = tokens / 1M × price per 1M tokens (check current provider pricing; batch APIs are often cheaper)
Ongoing = daily changed chunks × tokens + query embeddings (queries are short but frequent)
```
Self-hosted: throughput per GPU (chunks/sec) × hours → backfill time and GPU cost.

### Storage estimate
```
Vectors: N chunks × dims × bytes per dim
  6M chunks × 1,024 dims × 4 bytes (float32) ≈ 24.6 GB raw
  + ANN index overhead (HNSW graph links: often ~1.2–2× extra depending on M)
  + chunk text & metadata (6M × ~3 KB ≈ 18 GB)
  int8 quantization: vectors ≈ 6.1 GB; binary ≈ 0.8 GB (with full-precision rescoring copy on disk)
Replicas × 2–3 for HA/throughput
```

### Query capacity
- Query latency budget (e.g., < 100 ms retrieval) → HNSW in memory, appropriate `ef_search`, replicas for QPS.
- Hybrid search + reranking adds latency (reranker tens–hundreds of ms).

---

## 19. Reference Architecture

```
                 ┌───────────────────────── Sources ─────────────────────────┐
                 │ SQL Server/Postgres  Cosmos/Mongo  SharePoint/Confluence  │
                 │ Ticketing/CRM        File shares   EHR/FHIR, PDFs, scans  │
                 └──────┬──────────────────┬─────────────────────┬──────────┘
         CDC (Debezium) │ outbox events    │ connectors (delta)  │ batch exports
                        ▼                  ▼                     ▼
                 ┌──────────────── Change stream (Kafka / Event Hubs) ───────────────┐
                 └──────────────────────────────┬─────────────────────────────────────┘
                                                ▼
            ┌───────────── Processing workers (Container Apps/K8s/Functions/Spark) ─────────────┐
            │ load current entity → build document (templates) → parse/OCR → clean/dedupe        │
            │ → redact PII/PHI → chunk (structure-aware) → enrich (titles, context, metadata, ACL)│
            │ → content-hash check → embed (batched, rate-limited) → upsert/delete               │
            └────────────────────────────────────┬───────────────────────────────────────────────┘
                                                 ▼
       ┌──────────── Retrieval layer ────────────┐        ┌──────── Governance ─────────┐
       │ Hybrid index (vector + BM25 + filters)  │        │ catalog, lineage, DLP, audit │
       │ versioned indexes/aliases, per-tenant   │        │ eval datasets, quality checks│
       └─────────────────────┬───────────────────┘        └──────────────────────────────┘
                             ▼
     ┌──────────── Agent / RAG application ────────────┐
     │ search tool (security-trimmed) + domain API tools│──► existing services (user-delegated authZ)
     │ (MCP servers) + semantic layer for metrics       │──► read-only governed views
     └──────────────────────────────────────────────────┘
Observability: pipeline lag, throughput, errors, cost; retrieval quality dashboards
```

---

## 20. Worked Example: Healthcare SaaS — Making Data Ready for a Clinical & Operations Agent

```
Goals
  - Clinician assistant: answer questions over policies, clinical guidelines, device manuals and the
    patient's own notes; operations agent: scheduling questions and actions

Classification & access patterns
  - Policies, guidelines, manuals, internal KB → embed (hybrid index, per-tenant + global partitions)
  - Clinical notes, discharge summaries (PHI) → embed in a separate PHI index, per-tenant partition,
    patient_id + encounter metadata, strict ACLs (care-team relationship check post-retrieval)
  - Appointments, medications, lab values (structured, live) → tools via existing FHIR/REST APIs
    (SMART on FHIR scopes, user-delegated tokens) exposed through an MCP server
  - Operational metrics (no-show rates, utilization) → semantic layer over read-only views with RLS

Transformations
  - FHIR resources → readable text (codes decoded: ICD-10/LOINC/RxNorm display names, units)
  - Notes: section-aware chunking (HPI, Assessment, Plan), contextual prefix
    "Patient <pseudonymous id>, Encounter 2026-11-20, Cardiology, Discharge summary › Plan"
  - Policies: heading-based chunks with section paths and effective dates (valid_from/to)
  - De-duplication of templated text blocks; OCR for scanned referral letters with confidence threshold

Embedding & storage
  - Embedding endpoint in-region with BAA (or self-hosted multilingual model on AKS GPUs)
  - Azure AI Search (hybrid + semantic ranker) or Postgres + pgvector per tenant group;
    CMK encryption, private endpoints, India/EU/US residency per tenant

Freshness
  - CDC (SQL Server CDC / Debezium) + FHIR subscription events → Event Hubs → workers
  - Freshness SLO: 95% of note updates searchable < 5 min; ACL changes < 1 min (metadata-only updates)

Governance
  - PHI detection checks, audit log of every retrieval (user, patient, chunk IDs), deletion propagation,
    blue/green index versions with evaluation gates (recall@10 on 300 clinician-validated questions)
```

---

## 21. Interview Usage

### Phrases to have ready
- "The vector store is a derived index, not the system of record; pipelines keep it in sync and the source stays authoritative."
- "I'd embed unstructured text people read to answer questions, expose live records and actions as tools, and route aggregate questions to a governed semantic layer."
- "Normalized rows become entity-centric documents with decoded codes, units and titles, and IDs live in metadata for filtering, citations and deletes."
- "Chunks get structure-aware boundaries and a contextual prefix; deterministic chunk IDs and content hashes make the pipeline idempotent and cheap to rerun."
- "Freshness comes from CDC or an outbox: debounce changes, rebuild the document from current state, re-embed only changed chunks, and update ACLs without re-embedding."
- "Permissions are enforced at retrieval time with security trimming on ACL metadata, per-tenant partitions, and post-retrieval checks for sensitive data."
- "Changing the embedding model means re-embedding everything, so I version indexes and switch aliases after evaluation, blue/green style."
- "Embeddings aren't anonymization; PHI in vector stores needs the same controls as the source."

---

## 22. Practice Questions (with short answers)

**Q1. Should we embed every table in our database?**
No. Embed text that answers natural-language questions; use APIs/tools for live transactional data and actions, and a semantic layer/text-to-SQL for aggregations and precise filters.

**Q2. How do you convert relational data into something useful for semantic search?**
Denormalize related tables into entity-centric documents with readable text (decoded codes, labels, units, titles), keep IDs and attributes as metadata, generate via versioned templates/views.

**Q3. How do you keep the vector index in sync with the database?**
CDC or outbox events → debounce → rebuild document from current source state → chunk → hash comparison → re-embed changed chunks → upsert/delete; plus periodic reconciliation and freshness monitoring.

**Q4. What happens when you switch embedding models?**
All vectors must be regenerated because different models' spaces aren't comparable. Build a new index version in parallel, dual-write changes, evaluate, then switch an alias; keep the old index for rollback.

**Q5. How do you enforce document permissions in RAG/agent retrieval?**
Store ACLs/tenant metadata per chunk and filter by the user's identity at query time (security trimming), partition per tenant, re-check sensitive results with the authorization service, and propagate permission changes quickly.

**Q6. HNSW vs IVF?**
HNSW: graph-based, high recall and low latency, memory-heavy. IVF: clustering-based, less memory and faster builds, recall depends on probes; often combined with quantization at very large scale.

**Q7. How do you reduce vector storage cost?**
Quantization (int8/binary with rescoring), smaller or Matryoshka-truncated dimensions, deduplication, not embedding low-value data, tiered/disk-based indexes.

**Q8. How do you handle deletions and right-to-erasure?**
Deterministic IDs linking chunks to source records, CDC delete events, reconciliation jobs, and purging derived copies (indexes, caches, logs, eval sets) per policy.

**Q9. Postgres + pgvector or a dedicated vector database?**
pgvector for moderate scale with relational joins, transactions and fewer systems; search engines (Azure AI Search, OpenSearch) for hybrid search and filtering; dedicated vector DBs for very large scale or advanced vector features.

**Q10. How do you safely let an agent take actions on existing systems?**
Expose task-oriented tools (e.g., via MCP) that call existing APIs with the user's delegated token, validate inputs server-side, require confirmation for writes, use idempotency keys, rate limits and audit logs.

**Q11. What data quality issues hurt AI answers the most?**
Poor parsing/OCR, missing context (titles, sections), undecoded codes, duplicates, stale or conflicting versions, and missing metadata for filtering.

**Q12. How do you estimate the cost of embedding a large corpus?**
Total tokens = documents × chunks per document × tokens per chunk (including overlap and context prefixes); multiply by the price per million tokens (or GPU throughput for self-hosted); add ongoing change volume and query embeddings.

---

## 23. One-Page Cheat Sheet

```
AI-ready data: discoverable, understandable, fresh, accurate, governed, actionable, measurable
Vector store = derived index; source of truth stays in the DB
Access patterns: retrieval (unstructured text) | tools/APIs & MCP (live records, actions) | semantic layer/text-to-SQL (aggregates)
Embeddings: dense vectors, cosine/dot/L2 (normalize for dot), token limits → chunking, dense + sparse = hybrid,
            query vs passage modes, multilingual/multimodal, model change = full re-embed
Model choice: evaluate on YOUR questions (recall@k), languages, max length, dims, latency, cost, residency/BAA
Vector stores: pgvector, Azure SQL vectors, Azure AI Search, Elastic/OpenSearch, Cosmos DB, MongoDB Atlas,
               Pinecone, Qdrant, Weaviate, Milvus; start with what you operate
ANN: HNSW (recall/latency, memory), IVF(-PQ) (memory), DiskANN (SSD); quantization int8/binary + rescoring;
     filtered ANN, per-tenant partitions
Plan: inventory → questions → classify → document design → extract → transform → chunk → enrich → embed → load
      → validate → operate
Rows → documents: denormalize, decode codes, units, titles, exclude volatile fields, IDs in metadata, templates
Unstructured: layout-aware parsing, OCR, tables → markdown, image captions, transcripts, cleanup, dedupe
Chunking: structure-aware 300–800 tokens + overlap, contextual prefixes, parent-child, deterministic chunk IDs
Metadata: tenant, type, dates, language, ACLs, sensitivity, source URL, model version, content hash
Security: security trimming by ACL metadata, tenant partitions, post-retrieval authZ, sync permission changes,
          embeddings ≠ anonymization, PHI controls, residency, CMK, private endpoints
Backfill: snapshot/replica, idempotent upserts, batching + rate limits + backoff, checkpoints, hash cache, CDC from snapshot LSN
Incremental: CDC/outbox/delta APIs → debounce → reload current state → re-embed changed chunks only →
             metadata-only updates for ACLs → freshness SLO + reconciliation
Re-embedding: versioned indexes, aliases, dual-write, evaluate, switch, rollback window
Deletes: deterministic IDs, delete events, reconciliation, purge derived copies (caches, logs, eval sets)
Agents: task-oriented tools with user-delegated auth, confirmations for writes, MCP servers, semantic layer, glossary
Quality: completeness, freshness, parsing, dedupe, PII checks, ACL coverage, golden question sets, tenant isolation tests
Cost: tokens = docs × chunks × tokens; storage = N × dims × bytes + index overhead + text; quantize
```
