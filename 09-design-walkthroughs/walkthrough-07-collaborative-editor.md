# Walkthrough 7: Design a Collaborative Document Editor (Google Docs-like)

> **Prompt:** "Design a collaborative text editor where multiple users edit the same document in real time, see each other's cursors, and can work offline."
>
> Why it's asked at Staff level: concurrency control (OT vs CRDT), session routing to a single authority, persistence of an operation log, presence, offline merge, permissions and scale of many small documents.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Rich text or plain text? | Data model complexity | Rich text (paragraphs, formatting), images by reference |
| Concurrent editors per doc? | Session design | Typically < 10; up to ~100 for popular docs (view-only thousands) |
| Scale? | Capacity | 50M DAU, 1M concurrently open documents, ~5M concurrent sessions |
| Offline editing? | OT vs CRDT | Yes, mobile/desktop offline with merge on reconnect |
| Latency? | Architecture | Local edits instant; remote edits visible < 200 ms in-region |
| History/versioning? | Storage | Version history and named versions |
| Comments, suggestions? | Scope | Comments yes (separate service); suggestions out of scope |

**Requirements:** convergence (all users end with identical documents), intention preservation, low-latency collaboration, durability of every acknowledged edit, offline support, permissions (view/comment/edit).

---

## 2. Estimates (5–10 min)
```
Edits: 5M active editors × ~1 op/s while typing (bursty; batch keystrokes every 50–100 ms) → ~1–5M ops/s globally
Per document: typically < 50 ops/s → single-server-per-document is feasible
Storage: op log grows quickly → periodic snapshots + compaction; docs average ~100 KB snapshot
Docs: 1B documents × 100 KB = 100 TB snapshots (+ op history)
```
**Implications:** per-document load is small but the number of documents is huge → **route each active document to one session server** (single authority), scale horizontally by documents.

---

## 3. API & Data Model (10–13 min)

```
HTTP:  GET /docs/{id} → snapshot + version;  POST /docs; permissions APIs
WebSocket per open doc:
  → OP   { doc_id, client_id, base_version, ops[] (insert/delete/format), client_seq }
  ← ACK  { client_seq, server_version }
  ← OPS  { from_version, ops[], author }
  ↔ PRESENCE { cursor, selection, user }   (ephemeral)
```
| Store | Content |
|---|---|
| Document metadata | Owner, ACLs, title, current version, storage pointers |
| **Operation log** | Append-only ops per document (doc_id, version) |
| Snapshots | Periodic full document state at version N (object storage / DB) |
| Comments | Separate service, anchored to document positions (anchors transformed with edits) |

---

## 4. High-Level Design (13–23 min)

```
Clients (editor with local model) ═══WebSocket═══► Gateway ─► Session server owning doc (by consistent hashing /
                                                                  routing table in coordination service)
Session server (per active document):
   - loads latest snapshot + ops since snapshot
   - holds in-memory document state & version
   - receives ops, transforms/merges, assigns versions, appends to op log (durable) → ACK → broadcast
   - broadcasts presence (not persisted)
Op log store (partitioned by doc_id) ◄── durable appends
Snapshotter (async): every N ops/minutes → snapshot to storage; compacts log
Doc service: metadata, permissions, history; Search indexer consumes changes asynchronously
```

---

## 5. Deep Dives (23–38 min)

### Deep dive A: OT vs CRDT
| Aspect | **Operational Transformation (OT)** | **CRDT** |
|---|---|---|
| Idea | Server transforms concurrent ops against each other so they apply in a consistent order | Data structure with unique IDs per element; merges commute automatically |
| Authority | Typically a central server orders ops (Google Docs uses OT with a central server, Jupiter-style) | No central authority needed; peer-to-peer possible |
| Offline | Harder (long divergent histories to transform) | **Natural** (merge any time) |
| Metadata overhead | Small | Larger (element IDs, tombstones) — modern CRDTs (Yjs, Automerge) optimized |
| Complexity | Transformation functions tricky (esp. rich text) | Data structure complexity; garbage collection of tombstones |
| Examples | Google Docs, older Etherpad | Yjs, Automerge, Figma-like (server-authoritative CRDT-inspired), many local-first apps |
**Decision:** with offline as a requirement, use a **CRDT document model with a server-authoritative session** (server still persists and orders for history/permissions, broadcasts updates). If offline weren't required, OT with a central server is a proven alternative.

### Deep dive B: Single authority per document
- Route all editors of a document to the **same session server** → simple ordering, in-memory state, low latency.
- Routing: consistent hashing of doc_id over session servers, or a coordination-service lease ("server X owns doc Y until lease expiry") with fencing tokens on op-log appends (prevents two servers writing after failover).
- Hot documents (thousands of viewers): editors to the owner; **viewers via fan-out tier** (read replicas of the session broadcasting updates).

### Deep dive C: Durability & ack semantics
- Client applies edits locally immediately (optimistic).
- Server appends ops to the durable log **before ACK** (batch appends every ~20–50 ms for efficiency).
- Unacked ops kept in client buffer and resent after reconnect (idempotent via client_id + client_seq).
- Snapshots every N ops → fast load; op log retained for history (compacted to version checkpoints over time).

### Deep dive D: Offline & reconnect
- Client stores CRDT state + pending updates locally.
- On reconnect: exchange state vectors (what each side has seen) → send missing updates both ways → converge.
- Permissions re-validated on reconnect (user may have lost edit access while offline → reject or convert to suggestions/copy).

### Deep dive E: Presence & cursors
- Ephemeral, never persisted; throttled (e.g., 10 updates/s per user), dropped under load.
- Cursor positions expressed in CRDT/OT-relative positions so they stay correct as text changes.

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Handling |
|---|---|
| Session server crash | Lease expires → new owner loads snapshot + log; clients reconnect and resend unacked ops (idempotent) |
| Split brain (two owners) | Fencing tokens on op-log writes; log rejects stale owner |
| Op log store slow | Backpressure: clients see "saving…"; edits buffered locally |
| Corrupted/malicious ops | Server validates ops (schema, size, permissions) before applying |
| Region outage | Documents' home region; failover to another region using replicated op log (async → RPO seconds; clients resend unacked ops, reducing effective loss) |
| Document too large / too many tombstones | Snapshot + garbage collection, size limits |

**SLIs:** edit round-trip latency (op sent → ACK), remote edit propagation latency, save durability (unacked ops older than 5 s), session failover time, document load time.

---

## 7. Scaling 10× & Evolution
- Horizontal session servers by document count; autoscale on active docs.
- Cold documents served from snapshots only (no session server until opened).
- Large-scale viewing: broadcast tier/CDN-style fan-out for read-only viewers.
- AI features (summaries, suggestions) as async consumers of the change stream, writing suggestions as normal ops.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Google Docs uses OT — why CRDT?" | "OT works well with a central server and short divergence. Our offline requirement favors CRDT merges; I still keep a server authority for persistence, permissions and history." |
| "Why one server per document? Isn't that a SPOF?" | "Per-document load is tiny, and a single owner makes ordering and in-memory state simple. Failover uses leases, fencing and the durable op log; clients resend unacked ops." |
| "What if 10,000 people view a doc?" | "Editors go to the owner; viewers get updates via a broadcast tier fed by the owner, so the owner's fan-out stays bounded." |
| "How do you avoid losing edits?" | "Local buffer until ACK; server ACKs only after durable append; idempotent resend after reconnect." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| "Use WebSockets and a DB" | Defines convergence requirements, picks OT vs CRDT based on offline needs |
| Ignores ordering authority | Single owner per document with leases and fencing |
| Ignores durability semantics | Clear ACK-after-durable-append contract and client buffers |
| No hot-document plan | Separate viewer broadcast tier |

## 10. Common Mistakes
- Last-write-wins on whole documents.
- Persisting every keystroke synchronously without batching.
- Storing presence durably.
- Forgetting permission changes during offline edits.
