# Walkthrough 3: Design a Chat / Messaging System (WhatsApp/Slack-like)

> **Prompt:** "Design a messaging system supporting 1:1 and group chats with delivery and read receipts, on mobile and web, with multiple devices per user."
>
> Why it's asked at Staff level: persistent connections at scale, delivery guarantees, ordering, offline sync, multi-device consistency, presence fan-out and operability during deploys.

---

## 1. Clarify & Scope (0–5 min)

| Question | Why | Assumed answer |
|---|---|---|
| Scale? | Connection tier, storage | 500M DAU, 100M concurrent connections at peak |
| Message volume & size? | Throughput, storage | 40 messages/user/day ≈ 20B/day; avg 100 bytes text; media separate |
| Group size? | Fan-out | Up to 1,000 members (large channels out of scope or handled differently) |
| Delivery guarantees? | Protocol design | At-least-once delivery, no visible duplicates, per-conversation ordering |
| Message history? | Storage | Stored server-side and synced across devices (Slack-like); (WhatsApp-style E2E with device-only storage is a variant) |
| E2E encryption? | Server visibility | Mention as variant; assume server can store ciphertext (design shouldn't depend on reading content) |
| Multi-device? | Sync model | Up to 5 devices per user, all receive messages |
| Presence & typing indicators? | Fan-out cost | Yes, best-effort |

**Requirements:** send/receive in < 300 ms p99 when both online, offline delivery on reconnect, receipts, ordering per conversation, multi-device sync, push notifications when offline.

---

## 2. Estimates (5–10 min)

```
Messages: 20B/day ≈ 230K/s avg, ~700K/s peak (before group fan-out)
Group fan-out: assume avg 3 recipients incl. devices → ~2M deliveries/s peak
Connections: 100M concurrent × ~20 KB memory each ≈ 2 TB RAM total
   at 500K connections/server → 200 servers (+50% headroom → ~300)
Storage: 20B × 150 B (with metadata) ≈ 3 TB/day ≈ 1.1 PB/year (×3 replicas)
Heartbeats: 100M / 30 s ≈ 3.3M/s tiny packets
```
**Implications:** event-driven connection servers; write-optimized partitioned storage (wide-column/LSM); separate connection tier from business logic; push notifications for offline users.

---

## 3. API & Protocol (10–13 min)

Client ↔ server over **WebSocket** (or MQTT/custom over TLS) with a small message protocol:
```
→ SEND   { client_msg_id, conversation_id, body, sent_at_client }
← ACK    { client_msg_id, server_msg_id, seq }            (server accepted & persisted)
← MSG    { conversation_id, seq, server_msg_id, sender, body, created_at }
→ DELIVERED { conversation_id, up_to_seq }                 (device received)
→ READ      { conversation_id, up_to_seq }
→ SYNC   { cursors: { conv_id: last_seq, … } }             (after reconnect)
← SYNC_BATCH { messages[], new_cursors }
```
REST APIs for history paging, conversation management and media upload (pre-signed URLs).

### Data model
| Table | Key | Purpose |
|---|---|---|
| messages | partition `(conversation_id, bucket)`, cluster `seq DESC` | Ordered history per conversation, bounded partitions |
| conversations | `conversation_id` | Members, type, settings, latest seq |
| user_conversations | partition `user_id`, cluster `last_activity DESC` | Inbox list |
| device_cursors | `(user_id, device_id)` → per-conversation delivered/read seq | Sync & receipts |
| sessions (presence/routing) | `user_id` → {device → gateway node} (in-memory store, TTL) | Routing live messages |

---

## 4. High-Level Design (13–23 min)

```
Devices ══WebSocket══► Connection gateways (stateful, millions of sockets, auth, heartbeats)
                          │ forward client frames                     ▲ push frames
                          ▼                                           │
                    Message service (stateless)                  Delivery router
                     1. validate membership/auth                  (looks up recipient devices' gateways
                     2. assign per-conversation seq               in session registry; publishes to
                     3. persist (idempotent on client_msg_id)     per-gateway channels)
                     4. ACK to sender                                  ▲
                     5. publish MessageCreated (partitioned log, ──────┘
                        key = conversation_id)
                                │
                                ├──► Push notification service (offline devices → APNs/FCM)
                                ├──► Search indexing, moderation, analytics (async)
Session registry (in-memory KV): user/device → gateway, presence TTL
Media: pre-signed upload → object storage → CDN; messages carry media references
```

---

## 5. Deep Dives (23–38 min)

### Deep dive A: Ordering & sequence numbers
- **Per-conversation monotonic sequence** assigned by a single writer per conversation:
  - Option 1: conversation partitioned to one message-service instance (consistent hashing) holding an in-memory counter persisted with the message.
  - Option 2: atomic increment on the conversation row (`UPDATE … SET seq = seq + 1 RETURNING seq`) — simple, contention only for very busy groups.
  - Option 3: partitioned log offsets as sequence (partition key = conversation_id).
- **Decision:** atomic counter per conversation in the conversations store (busy groups are bounded at 1,000 members; contention acceptable), with the message insert idempotent on `(conversation_id, client_msg_id)`.
- Clients order by `seq`, detect gaps (got 1040 then 1042 → request 1041 via SYNC).

### Deep dive B: Delivery guarantees (at-least-once, no visible duplicates)
```
Sender: retries SEND with the same client_msg_id until ACK (dedupe on server)
Server: persists first, then ACKs (durability before acknowledgment)
Recipient devices: receive MSG; dedupe by server_msg_id; send DELIVERED up_to_seq
Gateway/delivery failures: device reconnects → SYNC with cursors → server sends seq > cursor
```
- Durable source of truth = message store + per-device cursors; live push is an optimization.
- Push notification for devices not connected (with collapse keys to avoid floods).

### Deep dive C: Connection tier & routing
| Concern | Design |
|---|---|
| Server tech | Event-driven (epoll/io_uring), e.g., Erlang/Elixir, Go, Netty, .NET Kestrel; ~500K–1M connections per node |
| Routing a message to a device | Session registry lookup (user → device → gateway) then send to that gateway's inbox channel (pub/sub or direct RPC) |
| Heartbeats | 15–30 s app-level pings; below NAT/LB idle timeouts |
| Deploys | Drain gateways gradually with reconnect hints + jittered backoff; clients resume with SYNC |
| Load balancing | L4 with least-connections; long-lived connections rebalanced via max connection age |
| Reconnect storms | Client jittered exponential backoff, server admission rate limiting, cheap token validation |

### Deep dive D: Group messages & multi-device fan-out
- Message stored **once** per conversation; fan-out is of **notifications/deliveries**, not copies.
- Delivery router expands members → devices; online devices get pushes; offline get push notifications.
- For groups up to 1,000 members this is fine; very large channels (100K+) use pull-on-open + batched notifications (different design).

### Deep dive E: Presence (often a hidden cost)
- Naive: every status change fans out to all contacts → enormous traffic.
- Design: presence stored with TTL refreshed by heartbeats; **subscribe only for conversations currently visible on screen**; batch and debounce changes; "last seen" fetched lazily.

---

## 6. Failure Modes & Operations (38–43 min)

| Failure | Mitigation |
|---|---|
| Gateway crash | Clients reconnect to another gateway; SYNC resumes; no message loss (store is source of truth) |
| Message store partition slow | Timeouts + retries (idempotent); backpressure to clients ("sending…" state) |
| Delivery router backlog | Partitioned log buffers; scale consumers; SLO on delivery lag |
| Push provider outage | Retry queues; messages still sync on app open |
| Region failure | Users reconnect to another region; conversations homed per region with async replication (RPO seconds) — or multi-region store with per-conversation home |
| Hot group (busy channel) | Rate limit per conversation; sequence contention → move to partition-owner model |
| Abuse/spam | Per-user send rate limits, content moderation async, block lists checked at send time |

**SLIs:** send-to-ACK latency, end-to-end delivery latency (online recipients), delivery success within 1 min, reconnect success rate, SYNC latency, push delivery rate.

---

## 7. Scaling 10× & Evolution
- Connections: more gateways; regional affinity.
- Storage: time-bucketed partitions, TTL/archival tiers, compression.
- E2E encryption: server stores ciphertext per device (Signal protocol: sender encrypts per recipient device); server design unchanged except for fan-out of encrypted payloads and key distribution service.
- Large channels: separate broadcast architecture.

---

## 8. Interviewer Pushback

| Pushback | Strong answer |
|---|---|
| "Why persist before pushing to the recipient?" | "So an ACK means durable; if we pushed first and crashed, the sender thinks it's sent but history loses it. Persist-then-ACK costs a few ms but gives clear guarantees." |
| "Can you guarantee exactly-once delivery?" | "Delivery is at-least-once; clients dedupe by server message ID and senders dedupe by client message ID, so users see each message exactly once." |
| "Why not Kafka partition offsets as sequence numbers?" | "Valid option — it gives order per partition; but partition offsets are shared across many conversations, so I'd still need per-conversation sequences for gap detection on clients." |
| "What happens during a gateway deploy with 500K connections?" | "Drain over minutes with reconnect hints and jitter; clients SYNC on reconnect; capacity headroom absorbs the moved connections." |
| "How do you scale presence?" | "Only for visible conversations, debounced, TTL-based, lazily fetched last-seen." |

---

## 9. Staff vs Senior Answer
| Senior | Staff |
|---|---|
| WebSocket + DB | Separates connection tier, message service and delivery router with clear guarantees |
| "Messages are ordered" | Per-conversation sequence design with gap detection and sync protocol |
| Ignores multi-device | Device cursors, receipts per device, sync after reconnect |
| Ignores deploys/reconnect storms | Draining, jitter, admission control, SYNC-based recovery |
| Presence broadcast | Recognizes presence as a fan-out cost problem and scopes it |

## 10. Common Mistakes
- Treating live push as the source of truth (messages lost on disconnect).
- Global ordering instead of per-conversation ordering.
- Storing a copy of each group message per member.
- No idempotency on send retries.
