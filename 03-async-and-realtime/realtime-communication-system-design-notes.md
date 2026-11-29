# Real-Time Communication: WebSockets, SSE, WebTransport & Long Polling — System Design Notes

> Goal: choose the right real-time transport, and design a system that can hold millions of persistent connections, fan out messages reliably, survive deploys and failures, and stay secure.
>
> Progression: **The Problem → Short Polling → Long Polling → Server-Sent Events → WebSockets → WebTransport → Other Options (WebRTC, MQTT, push notifications, gRPC streaming) → Comparison & Decision Guide → Architecture at Scale (connection tier, pub/sub backplane, presence) → Delivery Guarantees & Ordering → Connection Lifecycle (auth, heartbeats, reconnection, deploys) → Load Balancing & Capacity → Security → Frameworks & Managed Services → Case Studies → Interview Q&A**
>
> Related notes: `tcp-system-design-notes.md` (keepalives, idle timeouts, HOL blocking), `udp-quic-http3-system-design-notes.md` (QUIC), `http-versions-system-design-notes.md` (HTTP/2 multiplexing), `load-balancers-proxies-system-design-notes.md` (least connections, draining), `caching-strategies-system-design-notes.md` (Redis Pub/Sub, Streams).

---

## 1. The Problem

HTTP is **request/response**: the client asks, the server answers. Real-time apps need the **server to push** data as soon as something happens:

| Use case | Latency need | Direction |
|---|---|---|
| Chat / messaging | < 100–500 ms | Bidirectional |
| Notifications, activity feeds | Seconds | Server → client |
| Live scores, stock tickers, dashboards | < 1 s | Server → client |
| LLM token streaming | Immediate per token | Server → client |
| Collaborative editing (Docs, Figma) | < 100 ms | Bidirectional |
| Multiplayer games | < 50 ms, loss-tolerant | Bidirectional |
| Ride tracking, delivery maps | 1–5 s | Server → client (+ driver → server) |
| IoT telemetry & commands | Varies | Bidirectional |
| Video/voice calls | < 150 ms, loss-tolerant | Peer-to-peer / SFU |

Approaches, from oldest to newest: **short polling → long polling → SSE → WebSockets → WebTransport**.

---

## 2. Short Polling

Client asks repeatedly at a fixed interval.
```
Client: GET /messages?since=42   → 200 []        (nothing new)
        (wait 5 s)
Client: GET /messages?since=42   → 200 []
        (wait 5 s)
Client: GET /messages?since=42   → 200 [msg 43]
```
| Pros | Cons |
|---|---|
| Trivial; works everywhere; stateless servers; cacheable | **Latency up to the poll interval** |
| Easy to scale with standard HTTP infrastructure | **Wasteful**: most responses are empty; load = clients ÷ interval (1M clients / 5 s = 200K req/s) |
| | Battery and data usage on mobile |

**Use when:** updates are infrequent and seconds-to-minutes latency is fine (job status, dashboards refreshing every 30 s), or as a last-resort fallback.

---

## 3. Long Polling

Client sends a request; the server **holds it open** until data is available or a timeout (e.g., 25–30 s), then the client immediately re-requests.
```
Client: GET /events?cursor=42 ──────────────── (server waits…)
Server:                         ◄── 200 [event 43]   (as soon as it happens)
Client: GET /events?cursor=43 ──────────────── (waits…)
Server:                         ◄── 204 (timeout after 30 s, no data)
Client: GET /events?cursor=43 ...
```
| Pros | Cons |
|---|---|
| Near real-time delivery | One request per message batch (HTTP overhead, headers each time) |
| Works through almost any proxy/firewall (plain HTTP) | Server holds many idle requests (needs async I/O) |
| Fallback when WebSockets are blocked | **Gap between responses**: events during reconnect must be buffered server-side (cursor-based resume) |
| | Timeouts must stay below proxy/LB idle timeouts (e.g., < 60 s for ALB) |
| | Ordering/duplication issues if multiple requests overlap |

**Key design element:** a **cursor** (last event ID) so the server can return everything missed since the last response.

**Use when:** fallback transport, environments that block WebSockets/streaming, low-frequency server events with simple infrastructure. Historically used by Facebook chat, early Gmail, Comet-era apps; still used as SignalR/Socket.IO fallback.

---

## 4. Server-Sent Events (SSE)

A standard (WHATWG HTML spec) for **one-way server → client streaming** over a regular HTTP response that never ends.

### Wire format
```
GET /stream HTTP/1.1
Accept: text/event-stream
Last-Event-ID: 41              ← sent automatically on reconnect

HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

retry: 5000                    ← client reconnect delay (ms)

id: 42
event: price-update
data: {"symbol":"INFY","price":1520.5}

id: 43
data: line one
data: line two                 ← multi-line data

: keep-alive comment           ← lines starting with ":" are comments (heartbeats)
```
- Messages separated by a blank line; fields: `id`, `event`, `data`, `retry`.
- **UTF-8 text only** (binary must be base64-encoded).

### Browser API
```javascript
const es = new EventSource("/stream", { withCredentials: true });
es.addEventListener("price-update", e => render(JSON.parse(e.data)));
es.onerror = () => { /* browser auto-reconnects */ };
```

### Features
| Feature | Detail |
|---|---|
| **Automatic reconnection** | Built into `EventSource` with `retry` delay |
| **Resume** | Browser sends `Last-Event-ID` header → server replays missed events |
| Named events | `event:` field → separate listeners |
| Plain HTTP | Works with HTTP/1.1, HTTP/2, HTTP/3; proxies, CDNs, auth cookies, compression (careful with buffering) |

### Limitations
| Limitation | Detail / workaround |
|---|---|
| **One-way** | Client → server via normal HTTP POSTs (fine for most apps) |
| Text only | Base64 for binary |
| **HTTP/1.1 connection limit** | Browsers allow ~6 connections per origin → multiple SSE tabs exhaust it. **HTTP/2/3 fixes this** (streams multiplexed on one connection) |
| `EventSource` can't set custom headers | No `Authorization: Bearer` → use cookies, or a short-lived token in the URL (logged — avoid sensitive tokens), or use `fetch()` with streaming body (libraries like `@microsoft/fetch-event-source`) |
| Proxy buffering | Reverse proxies may buffer responses → disable (`X-Accel-Buffering: no` for NGINX, `proxy_buffering off`), avoid compression that buffers |
| Idle timeouts | Send heartbeat comments every ~15–30 s |

### SSE for LLM token streaming
OpenAI, Anthropic and most LLM APIs stream tokens with SSE (via `fetch` + streaming readers, since requests are POSTs with JSON bodies). SSE fits: server → client only, text, HTTP-friendly, works with existing auth and gateways.

**Use when:** server → client updates (notifications, feeds, dashboards, live scores, progress updates, LLM streaming). Often the **simplest correct choice** — many teams reach for WebSockets when SSE would do.

---

## 5. WebSockets

A **full-duplex, message-oriented** protocol over a single long-lived connection (**RFC 6455**, 2011).

### Handshake (HTTP/1.1 Upgrade)
```
GET /chat HTTP/1.1
Host: chat.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Protocol: chat.v2        ← optional subprotocol negotiation
Origin: https://app.example.com

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat.v2
```
After `101`, the TCP connection carries **WebSocket frames**, not HTTP.
- `ws://` (port 80) and **`wss://`** (TLS, port 443 — always use in production; also passes through more proxies).
- **WebSockets over HTTP/2** (RFC 8441, extended CONNECT) and **over HTTP/3** (RFC 9220) exist, letting a WebSocket be one stream on a shared connection — support varies across servers/proxies.

### Framing
```
| FIN | RSV | Opcode | Mask | Payload len | (Masking key) | Payload |
```
| Opcode | Frame type |
|---|---|
| 0x1 | Text (UTF-8) |
| 0x2 | **Binary** (protobuf, MessagePack, CBOR) |
| 0x0 | Continuation (fragmented messages) |
| 0x8 | **Close** (with status code, e.g., 1000 normal, 1001 going away, 1008 policy violation, 1011 server error) |
| 0x9 / 0xA | **Ping / Pong** (heartbeats) |
- Frame overhead: **2–14 bytes** (vs hundreds of bytes of HTTP headers per request).
- **Client → server frames are masked** (XOR with a random key) to prevent cache-poisoning attacks on intermediaries.
- Extension: `permessage-deflate` compression (CPU/memory cost per connection; beware compression side channels with secrets).

### Browser API
```javascript
const ws = new WebSocket("wss://chat.example.com/ws?ticket=abc123", ["chat.v2"]);
ws.binaryType = "arraybuffer";
ws.onopen = () => ws.send(JSON.stringify({ type: "join", room: "general" }));
ws.onmessage = e => handle(JSON.parse(e.data));
ws.onclose = e => scheduleReconnect(e.code);   // NO automatic reconnection
```

### Strengths & weaknesses
| Strengths | Weaknesses |
|---|---|
| **Bidirectional**, low-latency, low per-message overhead | **No built-in reconnection, resume, acknowledgments, or message ordering across reconnects** — you build them |
| Text and binary | Stateful connections complicate load balancing, autoscaling, deploys |
| Universal browser support; mature server libraries | Some corporate proxies/firewalls interfere (much less with `wss://`) |
| Works for chat, games, collaboration | Over TCP → **head-of-line blocking**; one lost packet stalls all messages |
| | No HTTP semantics after upgrade (caching, status codes, standard middleware) |
| | Browser API can't set custom headers (auth via cookie, ticket, or first message) |
| | **No backpressure in the classic browser API** (`bufferedAmount` only; `WebSocketStream` API with backpressure is emerging) |

**Use when:** frequent **bidirectional** messaging — chat, collaborative editing, multiplayer games (casual), trading UIs sending orders, interactive apps.

---

## 6. WebTransport

A modern API (W3C) and protocol (IETF) for client-server communication over **HTTP/3 (QUIC)**, with an HTTP/2 fallback in drafts.

### Capabilities
| Feature | Detail |
|---|---|
| **Multiple streams** | Many independent bidirectional and unidirectional streams on one session — **no head-of-line blocking between streams** (QUIC) |
| **Unreliable datagrams** | Fire-and-forget messages (like UDP) inside an encrypted, congestion-controlled session — ideal for game state, real-time media, positions |
| Reliable streams | Ordered, reliable byte streams (like TCP, but per stream) |
| Built-in **backpressure** | Uses WHATWG Streams API (`ReadableStream`/`WritableStream`) |
| Connection migration | Survives network changes (QUIC) |
| Fast setup | QUIC 1-RTT / 0-RTT |
| Security | TLS 1.3 always; certificate hashes supported for local/dev servers |

### API sketch
```javascript
const wt = new WebTransport("https://game.example.com:4433/session");
await wt.ready;

// Unreliable datagrams (positions)
const dgWriter = wt.datagrams.writable.getWriter();
dgWriter.write(encodePosition(player));

// Reliable bidirectional stream (chat, inventory changes)
const stream = await wt.createBidirectionalStream();
const writer = stream.writable.getWriter();
await writer.write(encodeMessage({ type: "chat", text: "gg" }));
```

### Status & trade-offs
| Pros | Cons |
|---|---|
| No HOL blocking, datagrams, backpressure, migration | **Newer**: browser support is incomplete across all browsers (check current Safari support), server/library ecosystem still maturing |
| Successor candidate for WebSockets in latency-sensitive apps | Requires HTTP/3 (UDP 443) end to end; UDP may be blocked → need WebSocket fallback |
| Fits cloud gaming, live media (Media over QUIC), real-time collaboration | Load balancers/proxies need QUIC + WebTransport support |
| | Debugging/observability tooling less mature |

**Use when:** latency-sensitive apps that benefit from unreliable delivery or many independent streams (games, live video ingest/delivery experiments, real-time sensor data), with a WebSocket fallback.

---

## 7. Other Real-Time Options

| Technology | What it is | Use cases |
|---|---|---|
| **WebRTC** | Peer-to-peer (or via SFU) media and **data channels** over UDP (SRTP, SCTP over DTLS), with NAT traversal (ICE/STUN/TURN) | Video/voice calls, screen sharing, P2P file transfer, low-latency game data channels |
| **MQTT** | Lightweight pub/sub protocol over TCP (or WebSockets), QoS 0/1/2, retained messages, last will, persistent sessions | **IoT** devices, telemetry, mobile messaging (Facebook Messenger historically used MQTT) |
| **Mobile push notifications** (APNs, FCM, Web Push) | OS-level push through Apple/Google infrastructure, works when the app is closed | Notifications to offline/background apps; **wake app to sync**; not for high-frequency data |
| **gRPC streaming** | Server/client/bidirectional streams over HTTP/2 | **Service-to-service** real-time, mobile apps with gRPC; browsers need gRPC-Web (server streaming only) |
| **GraphQL subscriptions** | GraphQL over WebSocket (`graphql-ws`) or SSE | Apps already using GraphQL |
| HTTP/2 / HTTP/3 streaming responses | Chunked / streamed fetch responses | LLM streaming, progress |
| XMPP | Federated messaging protocol | Legacy chat, WhatsApp historically used a modified XMPP (FunXMPP) |
| AMQP / STOMP over WebSocket | Messaging protocols | Brokers like RabbitMQ to browsers |

### Mobile reality
Mobile OSes **kill background sockets** to save battery. Real-time mobile apps combine:
- **Foreground:** WebSocket/MQTT/SSE connection for live updates.
- **Background/closed:** **push notifications** (APNs/FCM) to alert or trigger a sync.
- On resume: **sync via API** using a cursor (catch up on missed events).

---

## 8. Comparison & Decision Guide

| Aspect | Short polling | Long polling | SSE | WebSocket | WebTransport |
|---|---|---|---|---|---|
| Direction | Client pull | Server push (via held request) | **Server → client** | **Bidirectional** | **Bidirectional + datagrams** |
| Latency | Up to interval | Low (+ reconnect gap) | Low | Lowest (TCP) | Lowest (QUIC) |
| Protocol | HTTP | HTTP | HTTP (`text/event-stream`) | WS over TCP (HTTP upgrade) | HTTP/3 (QUIC) |
| Data | Any | Any | **Text only** | Text + binary | Binary streams + datagrams |
| Auto-reconnect | N/A | Manual | ✅ **Built-in** | ❌ Manual | ❌ Manual |
| Resume missed messages | Cursor | Cursor | ✅ `Last-Event-ID` | Manual (sequence numbers) | Manual |
| HOL blocking | N/A | N/A | Per connection (TCP) / none across HTTP/3 streams | Yes (TCP) | **No (between streams)** |
| Unreliable delivery | ❌ | ❌ | ❌ | ❌ | ✅ Datagrams |
| Backpressure | N/A | N/A | TCP flow control | Limited in browser API | ✅ Streams API |
| Proxy/firewall friendliness | Excellent | Excellent | Very good | Good (`wss://`) | UDP may be blocked |
| HTTP features (auth middleware, caching, compression) | ✅ | ✅ | ✅ | Handshake only | Partial |
| Browser support | Universal | Universal | Universal (modern) | Universal | Partial (growing) |
| Server cost per client | High (requests) | Medium | Low | Low | Low |
| Complexity | Lowest | Low | Low | Medium–High | High |

### Decision flow
```
Need data only from server → client?
   └─ YES → SSE (over HTTP/2+). Long polling as fallback.
   └─ NO (client sends frequently too):
        Need unreliable/low-latency datagrams or many independent streams?
           └─ YES → WebTransport (fallback: WebSocket), or WebRTC data channels / custom UDP for games
           └─ NO  → WebSocket (fallback: SSE + POST, or long polling)
App in background on mobile? → Push notifications + sync on resume
IoT devices with constrained networks? → MQTT
Service-to-service streaming? → gRPC streams / Kafka
Updates every few minutes, simplicity first? → Short polling
```

**Common interview pitfall:** choosing WebSockets for a notification feed or LLM streaming. SSE is simpler, HTTP-native, auto-reconnects and resumes; client actions can be plain POST requests.

---

## 9. Architecture at Scale

### Reference architecture
```
Clients (web, mobile)
   │  wss:// or SSE over HTTPS
   ▼
Global LB / edge (anycast, TLS termination, DDoS protection)
   ▼
L4/L7 LB (WebSocket-aware, long idle timeouts, least-connections)
   ▼
┌──────────────────────── Connection / Gateway tier ─────────────────────┐
│  Stateful servers holding persistent connections                         │
│  (handle auth, heartbeats, subscriptions, per-connection send buffers)   │
│  conn-gw-1     conn-gw-2     conn-gw-3   …  (each ~100K–1M connections)  │
└────────┬──────────────────────────┬───────────────────────────────────────┘
         │ subscribe/publish        │ register: user → gateway (presence)
         ▼                          ▼
┌──────────────────┐        ┌────────────────────────┐
│ Pub/Sub backplane│        │ Session/presence store │
│ Redis Pub/Sub,   │        │ Redis (user → gateway, │
│ NATS, Kafka      │        │ last seen, TTL)        │
└────────┬─────────┘        └────────────────────────┘
         ▲ publish events
┌──────────────────┐        ┌────────────────────────┐
│ Business services│ ─────► │ Durable message store  │
│ (chat, orders…)  │        │ (Cassandra/DynamoDB/   │
└──────────────────┘        │  Postgres) + offsets   │
                            └────────────────────────┘
```

### Key design principle: separate connection handling from business logic
- **Connection tier** (stateful, dumb): terminate connections, authenticate, track subscriptions, push bytes. Scales by connection count.
- **Service tier** (stateless, smart): business logic, persistence, authorization decisions. Scales by request rate.
- Connection servers forward client messages to services (HTTP/gRPC/queue) and receive outbound messages via the backplane.
- Deploys of business logic don't drop connections.

### Routing messages to the right connection
| Approach | How | Pros | Cons |
|---|---|---|---|
| **Broadcast via pub/sub** | Every gateway subscribes to topics (rooms, users) it has local subscribers for; publishers publish to topic | Simple, decoupled | Many topics/subscriptions; Redis Pub/Sub is fire-and-forget |
| **Directed routing via registry** | Presence store maps `user → gateway`; sender looks up and sends to that gateway (RPC or per-gateway queue) | Efficient for 1:1 messages | Registry consistency, stale entries |
| **Consistent hashing of users/rooms to gateways** | Route clients to gateway by hash(user/room) | Locality: all members of a room on the same server (great for games/collab) | Rebalancing on scale events |
| **Per-gateway queues** | Each gateway consumes its own queue/partition | Durable delivery to gateway | More infrastructure |

### Pub/sub backplane options
| Backplane | Characteristics |
|---|---|
| **Redis Pub/Sub** | Very fast, simple; **at-most-once**, no persistence (offline subscribers miss messages); single-shard fan-out limits (Redis 7 sharded pub/sub helps in cluster) |
| **Redis Streams** | Persistent log, consumer groups, replay via IDs |
| **NATS / NATS JetStream** | Very high-throughput subject-based pub/sub; JetStream adds persistence and replay |
| **Kafka** | Durable, ordered per partition, replay; higher latency (ms) and not ideal for millions of fine-grained topics (use partitions + filtering) |
| Cloud: Azure Web PubSub/SignalR Service, AWS IoT Core / AppSync, Google Pub/Sub | Managed fan-out |

### Fan-out math (example)
```
Chat room with 10K members, 50 msgs/s → 500K deliveries/s for that room alone.
Live sports: 5M viewers, 1 score update/10 s → 500K messages/s fan-out.
Global presence updates are often the biggest fan-out cost → throttle, batch, and only send to interested clients.
```
Techniques: **batching** (send updates every 100–500 ms), **coalescing** (send only latest state), **topic hierarchy** (subscribe only to what's visible), **sampling** for huge audiences (e.g., reactions counts instead of each reaction).

### Presence
- Gateway records `user:42 → online, gw-7, lastSeen` in Redis with a TTL refreshed by heartbeats.
- Multi-device: store a set of connections per user.
- **Presence fan-out is expensive** (every status change → all contacts). Mitigations: lazy presence (fetch when chat opens), batch updates, only for visible contacts, debounce flapping (mobile network changes).

---

## 10. Delivery Guarantees & Ordering

**WebSocket/SSE transports deliver bytes over one connection — they don't guarantee application-level delivery across disconnects.** You must design it.

### Delivery semantics
| Level | How |
|---|---|
| At-most-once | Push and forget (typing indicators, cursor positions, presence) |
| **At-least-once** | Persist message → push → client **acks** with message ID/sequence → retry unacked; client **dedupes** by ID |
| Effectively-once (for the user) | At-least-once + idempotent client handling (dedupe by message ID) |

### Durable messaging pattern (chat)
```
1. Sender → gateway: {clientMsgId: "c-abc", room: 7, text: "hi"}
2. Chat service persists message → assigns server ID + per-room sequence (seq=1042)
   (idempotent on clientMsgId → no duplicates on sender retry)
3. Ack to sender: {clientMsgId: "c-abc", seq: 1042}
4. Publish to room topic → gateways push to online members
5. Recipients ack (delivered/read receipts) → update per-user cursor
6. Offline/disconnected users: on reconnect, client sends lastSeq per room →
   server returns messages with seq > lastSeq (sync API), then live stream resumes
7. Fully offline mobile users → push notification
```

### Ordering
- Global ordering is expensive and unnecessary — **order per conversation/room/document**.
- Assign **monotonic sequence numbers per room** at the service (single writer per room, DB sequence, or partitioned log like Kafka partition per room key).
- Client sorts by sequence and detects **gaps** (seq 1040 → 1042 → request 1041).
- Clocks are unreliable for ordering; use server-assigned sequences (or Lamport/hybrid logical clocks for distributed cases).

### Resume after reconnect
| Transport | Mechanism |
|---|---|
| SSE | `id:` fields + `Last-Event-ID` header on reconnect → server replays from buffer/log |
| WebSocket | Client sends `{type: "resume", cursors: {room7: 1042}}` after reconnecting |
| Long polling | Cursor in each request |
The server needs a **replay buffer** (Redis Streams, Kafka, DB query by sequence) covering the expected disconnect window; beyond it, fall back to a full resync via API.

---

## 11. Connection Lifecycle

### 11.1 Authentication
| Method | Notes |
|---|---|
| **Cookies** (same-site) | Sent automatically on handshake; **must validate `Origin`** to prevent Cross-Site WebSocket Hijacking |
| **Short-lived ticket in query string** | Client calls `POST /ws-ticket` (with bearer token) → gets a one-time, ~30 s ticket → connects `wss://…?ticket=…`; avoids long-lived tokens in URLs/logs |
| Token in first message | Connect, then send `{type:"auth", token}`; server closes if not received within N seconds — keeps tokens out of URLs |
| `Sec-WebSocket-Protocol` header trick | Pass token as subprotocol value — works but hacky |
| mTLS | Devices / B2B |

**Token expiry on long-lived connections:** connections can outlive access tokens. Options: server tracks expiry and requests a refreshed token over the socket, closes the connection on expiry (client reconnects with a new token), or revalidates periodically. Also handle **revocation** (logout, permission changes) by pushing a close.

**Authorization per subscription:** check the user may join room X / subscribe to topic Y — on every subscribe, not just at connect.

### 11.2 Heartbeats & dead connection detection
- TCP won't tell you a mobile client vanished (no FIN/RST when the network drops).
- Send **ping/pong** (WebSocket control frames or app-level ping) every **15–30 s**; close if no response within ~2 intervals.
- SSE: send comment lines (`: ping`) every 15–30 s.
- Heartbeat interval must be **shorter than every idle timeout on the path** (LB, NAT, proxies — e.g., AWS ALB default 60 s, Azure LB 4 min, NAT gateways ~350 s, mobile carrier NATs can be shorter).
- Balance: frequent heartbeats cost battery and server CPU at millions of connections.

### 11.3 Reconnection
- **Exponential backoff with full jitter** (e.g., base 1 s, cap 30–60 s) to avoid synchronized reconnect storms.
- Resume with cursors (§10).
- Detect network changes (online/offline events) and reconnect promptly.
- Server can send a **reconnect hint** (close code 1012 "service restart"/1001 "going away", or app message with delay) during deploys.

### 11.4 Deploys & draining (the hard part of stateful connections)
| Step | Detail |
|---|---|
| Stop routing new connections to the old instance | Readiness fails / LB deregistration |
| **Gradual drain** | Close existing connections in batches over minutes (not all at once) with a "reconnect" message + jitter |
| Connection max age | Periodically recycle connections (e.g., every few hours) so rolling deploys and rebalancing happen naturally |
| Session resumption | Clients resume via cursors → no lost messages |
| Surge capacity | Remaining instances must absorb reconnects → over-provision during deploys |
| Avoid frequent deploys of the connection tier | Keep it thin and stable; deploy business logic separately |

### 11.5 Backpressure & slow consumers
- A slow client (bad network) causes the server's per-connection send buffer to grow → memory blowup.
- Bound per-connection queues; when full: **drop non-critical messages, coalesce (send latest state only), or disconnect** the slow client (it will resync).
- Monitor send buffer sizes and dropped messages.

---

## 12. Load Balancing & Capacity Planning

### Load balancing persistent connections
| Concern | Guidance |
|---|---|
| L4 vs L7 | Both work; L7 needs WebSocket/SSE support (ALB, Envoy, NGINX, App Gateway all support WebSocket) |
| **Idle timeouts** | Raise LB idle timeout (ALB up to 4000 s) and/or heartbeat below it |
| Algorithm | **Least connections** (connections are long-lived; round robin creates imbalance after scale-out) |
| Stickiness | Not needed for pure WebSocket (connection stays on one server). Needed for **long polling / SSE fallbacks** that span multiple HTTP requests to the same server's in-memory state (e.g., SignalR without backplane, Socket.IO polling transport) |
| **Rebalancing after scale-out** | New instances get only new connections; force gradual reconnects (max connection age) |
| Proxy buffering | Disable for SSE/streams |
| HTTP/2 to backend | Some LBs don't support WebSocket over HTTP/2 to targets; plan protocol per hop |

### Capacity math (example)
```
Target: 10M concurrent connections
Per connection memory: ~10–50 KB (kernel socket buffers + app state + TLS state) → assume 20 KB
  → 10M × 20 KB = 200 GB RAM across the fleet
Per server: 500K connections × 20 KB = 10 GB + overhead → e.g., 32 GB instances
  → 10M / 500K = 20 servers (+ headroom for failures/deploys → ~30)
Heartbeats: 10M / 30 s ≈ 333K ping/pong per second fleet-wide
Messages: 1M msgs/s outbound → ~33K msgs/s per server (+ fan-out spikes)
```
Tuning limits: file descriptors (`ulimit -n`, `fs.file-max`), ephemeral ports on proxies (each proxied connection uses a port to the backend — multiple backend IPs or direct routing), `somaxconn`, TCP buffer sizes, TLS session memory, **event-driven servers** (epoll/io_uring; Kestrel, Netty, Go, Node, Elixir/Phoenix — Phoenix famously demonstrated ~2M connections per server).

### Connection storms
After an outage or deploy, all clients reconnect at once → TLS handshake CPU spikes, auth service overload, thundering herd on resume queries.
Mitigations: jittered backoff (client), connection rate limiting at LB/gateway, TLS session resumption, cheap auth (tickets/JWT verification without DB calls), resume from cache, priority to resumes over new sessions.

---

## 13. Security

| Threat | Mitigation |
|---|---|
| **Cross-Site WebSocket Hijacking (CSWSH)** | Browsers don't enforce CORS on WebSocket handshakes; a malicious site can open a socket with the user's cookies → **validate `Origin` header** against an allow-list; prefer tickets/tokens over cookie-only auth; `SameSite` cookies |
| Unauthenticated/over-privileged subscriptions | Authorize every subscribe/join; tenant isolation in topic names |
| Message injection / XSS | Validate and sanitize message payloads; schema validation; never render raw HTML |
| Resource exhaustion (DoS) | Max message size, max messages/s per connection (rate limiting), max connections per user/IP, idle timeouts, max subscriptions per connection |
| Token leakage in URLs | Short-lived single-use tickets; avoid long-lived tokens in query strings (logged by proxies) |
| Plaintext | Always `wss://` / HTTPS |
| Compression side channels | Be careful with `permessage-deflate` when mixing secrets and attacker-controlled data |
| Long-lived sessions after revocation | Server-initiated close on logout/permission change; periodic revalidation |
| Healthcare/PHI | Minimize PHI in pushed messages (send IDs, fetch details via authorized API); audit access; encrypt; BAA-capable managed services |

---

## 14. Frameworks & Managed Services

### Frameworks
| Framework | Notes |
|---|---|
| **ASP.NET Core SignalR** | Hubs abstraction, transport negotiation (**WebSocket → SSE → long polling**), groups, reconnection (with stateful reconnect option in newer versions), MessagePack protocol; scale-out via **Redis backplane** or **Azure SignalR Service** (offloads connections) |
| **Socket.IO** (Node) | Rooms, namespaces, acks, auto-reconnect, long-polling fallback; Redis/streams adapters for scale-out; custom protocol (not plain WebSocket) |
| Phoenix Channels / LiveView (Elixir) | BEAM VM handles millions of lightweight processes; built-in PubSub, Presence (CRDT-based) |
| Spring WebSocket + STOMP | Broker relay to RabbitMQ/ActiveMQ |
| Centrifugo | Standalone real-time server (WebSocket, SSE, HTTP streaming, WebTransport) with Redis/NATS scaling |
| uWebSockets, ws (Node), gorilla/websocket / coder/websocket (Go), Tokio-tungstenite (Rust) | Low-level libraries |
| Yjs / Automerge, Liveblocks | CRDT-based collaboration on top of WebSocket |

### Managed services
| Service | Notes |
|---|---|
| **AWS API Gateway WebSocket APIs** | Managed connections; routes messages to Lambda/HTTP; push via `@connections` API; per-message/minute pricing; connection duration limits (verify current limits) |
| AWS AppSync | GraphQL subscriptions / Events API |
| AWS IoT Core | MQTT at scale (also usable for mobile/web) |
| **Azure Web PubSub** / **Azure SignalR Service** | Managed WebSocket fan-out; SignalR Service integrates with ASP.NET Core |
| Google Firebase Realtime Database / Firestore listeners | Real-time sync for apps |
| **Cloudflare Durable Objects** | Stateful WebSocket coordination at the edge (one object per room/document), hibernation API |
| Ably, Pusher, PubNub, Stream | Real-time messaging platforms with presence, history, guarantees |

**Build vs buy:** managed services remove connection-tier ops and scale concerns (great for moderate scale or small teams); at very large scale or with strict latency/cost/compliance needs, self-hosted connection tiers are common.

---

## 15. Case Studies (interview-style)

### A. Chat application (WhatsApp/Slack-like)
- **Transport:** WebSocket (bidirectional, frequent messages); push notifications for offline mobile.
- **Architecture:** connection gateways + chat service + durable message store (Cassandra/DynamoDB partitioned by conversation, clustered by sequence) + pub/sub (Kafka/Redis) + presence in Redis.
- **Delivery:** client message IDs for idempotency, server sequence per conversation, acks (sent/delivered/read), resume by `lastSeq`.
- **Group chat fan-out:** small groups fan-out on write; very large channels → read on demand + batched pushes.
- **Scale:** least-connections LB, heartbeats < idle timeouts, jittered reconnects, gradual drains.

### B. Notifications / activity feed
- **Transport:** **SSE** (server → client), HTTP POST for actions; push notifications when app is closed.
- Notifications persisted (inbox per user) → unread counts; SSE stream with `Last-Event-ID` resume.
- Fan-out via topics per user; batch/coalesce noisy events.

### C. LLM chat streaming
- **Transport:** SSE (or fetch streaming) from API → client; tokens as `data:` events, final event with usage/stop reason.
- Gateway: disable buffering, long timeouts, per-user concurrency limits, tokens-per-minute limits.
- Resilience: allow resuming generation by message ID (store partial output), cancel via separate request (`POST /responses/{id}/cancel`) or closing the stream.

### D. Live sports scores / stock ticker (millions of viewers)
- **Transport:** SSE or WebSocket; server → client dominant.
- **Fan-out:** hierarchical — upstream feed → regional relays → edge/connection servers; per-topic subscriptions (`match:123`); **coalesce** (send latest price every 100–250 ms, not every tick); delta encoding; binary formats for tickers.
- CDN-based alternatives: short-TTL cached JSON + polling or HTTP streaming via CDN for massive audiences.

### E. Collaborative editing (Google Docs/Figma-like)
- **Transport:** WebSocket (or WebTransport in future).
- **Concurrency model:** **OT** (Operational Transformation — Google Docs) or **CRDTs** (Yjs, Automerge — offline-friendly, peer merges).
- Route all editors of a document to the **same server/actor** (consistent hashing by document ID, Durable Objects) → single authority orders operations.
- Persist operation log + periodic snapshots; presence (cursors) as at-most-once ephemeral messages.

### F. Ride-hailing live location
- Driver app → server: location every 3–5 s via WebSocket/MQTT (or HTTP batched).
- Rider app ← server: driver position via WebSocket/SSE for the active trip only.
- Geospatial index (Redis GEO, H3 cells) for matching; location updates are at-most-once (latest wins).

### G. Multiplayer game
- **Transport:** UDP (custom), WebTransport datagrams, or WebRTC data channels for state; WebSocket for lobby/chat.
- Authoritative game servers per match; tick rate (20–60 Hz); client prediction + server reconciliation; unreliable state snapshots + reliable channel for critical events.

---

## 16. Interview Usage

### Phrases to have ready
- "If data flows only from server to client, I'd use SSE: it's plain HTTP, reconnects automatically and resumes with Last-Event-ID."
- "WebSockets give full-duplex messaging, but reconnection, acknowledgments and resume are things I must build."
- "WebTransport over HTTP/3 removes head-of-line blocking and adds unreliable datagrams, but I'd keep a WebSocket fallback."
- "I separate a stateful connection tier from stateless business services, connected through a pub/sub backplane."
- "Messages get per-conversation sequence numbers; clients ack and resume from their last sequence after reconnecting."
- "Heartbeats run every 15–30 seconds, below every idle timeout on the path."
- "Reconnects use exponential backoff with jitter, and deploys drain connections gradually to avoid reconnect storms."
- "For millions of connections I budget memory per connection, file descriptors, and least-connections load balancing."
- "For WebSockets I validate the Origin header to prevent cross-site WebSocket hijacking, and authenticate with short-lived tickets."

---

## 17. Practice Questions (with short answers)

**Q1. SSE vs WebSockets — when to choose each?**
SSE for server → client streams (notifications, feeds, dashboards, LLM tokens): HTTP-native, auto-reconnect and resume. WebSockets for frequent bidirectional messaging (chat, collaboration, games), with your own reconnection and delivery logic.

**Q2. Why might long polling still be used today?**
As a fallback when WebSockets/streaming are blocked by proxies or firewalls, and for simple infrastructure with infrequent events. Frameworks like SignalR and Socket.IO fall back to it.

**Q3. What's the HTTP/1.1 limitation for SSE?**
Browsers allow about six connections per origin, so several tabs with SSE streams exhaust them. HTTP/2/3 multiplexes streams on one connection and removes the problem.

**Q4. How do you ensure no chat messages are lost when a client disconnects briefly?**
Persist messages with per-conversation sequence numbers, use client acks, and on reconnect the client sends its last sequence; the server replays missed messages from durable storage, then resumes live streaming. Offline mobile users get push notifications.

**Q5. How do you route a message to a user connected to one of 100 gateway servers?**
Either publish to a topic all relevant gateways subscribe to (pub/sub backplane), or look up the user's gateway in a presence registry (Redis) and send directly to that gateway's queue/RPC endpoint.

**Q6. How do you deploy the connection tier without disrupting millions of users?**
Keep it thin and rarely deployed; drain instances gradually (batches with reconnect hints and jitter), use connection max age, resumable sessions, and extra capacity during deploys.

**Q7. Why do WebSocket connections drop after exactly 60 seconds of silence?**
An idle timeout on a load balancer or proxy (e.g., ALB default 60 s). Send heartbeats more frequently or raise the timeout.

**Q8. How would you authenticate WebSocket connections from a browser?**
Short-lived one-time ticket obtained via an authenticated API call and passed in the URL, or authenticate with the first message; validate `Origin`; handle token expiry and revocation on long-lived connections.

**Q9. What is cross-site WebSocket hijacking?**
A malicious site opens a WebSocket to your server using the victim's cookies, since handshakes aren't subject to CORS. Prevent by validating `Origin`, using tokens/tickets rather than cookies alone, and `SameSite` cookies.

**Q10. How do you handle a slow client that can't keep up with messages?**
Bounded per-connection send queues; coalesce to latest state or drop non-critical messages when full; disconnect persistently slow clients and let them resync.

**Q11. How much memory do 1M WebSocket connections need?**
Roughly 10–50 KB per connection (kernel buffers, TLS, app state) → about 10–50 GB per million, plus headroom, spread across servers with tuned file descriptor limits.

**Q12. When would you use WebTransport?**
Latency-sensitive apps needing unreliable datagrams or many independent streams without head-of-line blocking (games, real-time media, telemetry), where HTTP/3 is available, with a WebSocket fallback.

**Q13. How do you avoid a reconnect storm after an outage?**
Client exponential backoff with full jitter, server-side connection admission rate limits, TLS session resumption, cheap token verification, and resume from cached cursors.

**Q14. How is presence implemented and why is it expensive?**
Heartbeat-refreshed TTL entries in Redis (user → online, gateway, last seen). Each status change fans out to all interested contacts; mitigate with lazy fetching, batching, debouncing and limiting to visible contacts.

**Q15. How would you design live score updates for 10M concurrent viewers?**
SSE/WebSocket via a hierarchical fan-out (feed → regional relays → connection servers), per-match topics, coalesced updates every few hundred ms, binary/delta payloads, heavy horizontal scaling at the edge, and polling a short-TTL CDN-cached endpoint as a fallback.

---

## 18. One-Page Cheat Sheet

```
Short polling: simple, wasteful, latency = interval
Long polling: held request until data/timeout, cursor-based, universal fallback; timeouts < LB idle
SSE: server→client over HTTP (text/event-stream), id/event/data/retry, auto-reconnect + Last-Event-ID resume,
     text only, HTTP/1.1 6-conn limit (use HTTP/2+), disable proxy buffering, heartbeat comments; LLM streaming
WebSocket (RFC 6455): HTTP Upgrade → 101, full duplex, text/binary frames (2–14 B overhead), ping/pong, close codes,
     masked client frames, wss:// always; no built-in reconnect/acks/resume; TCP HOL; over HTTP/2 (RFC 8441), HTTP/3 (RFC 9220)
WebTransport: HTTP/3 (QUIC), multiple streams (no HOL), unreliable datagrams, Streams API backpressure,
     migration; newer, partial browser support, needs UDP → WebSocket fallback
Others: WebRTC (P2P media/data), MQTT (IoT), APNs/FCM push (background mobile), gRPC streaming (services)
Decision: server→client → SSE; bidirectional → WebSocket; datagrams/many streams → WebTransport; background → push
Architecture: stateful connection tier + stateless services + pub/sub backplane (Redis Pub/Sub/Streams, NATS, Kafka)
     + presence registry (Redis TTL) + durable message store
Routing: topic broadcast vs user→gateway registry vs consistent hashing (rooms/docs on same server)
Delivery: at-least-once + acks + client dedupe; per-room sequence numbers; gap detection; resume from lastSeq
Lifecycle: auth via tickets/first message/cookies + Origin check; token expiry handling; heartbeats 15–30 s
     < idle timeouts; reconnect with backoff + jitter; gradual drains; max connection age; bounded send queues
LB: least connections, long idle timeouts, stickiness only for multi-request fallbacks, rebalance via reconnects
Capacity: ~10–50 KB/connection, fd limits, event-driven servers, reconnect storm protection
Security: CSWSH (Origin), per-subscription authZ, message size/rate limits, no PHI in pushes (send IDs)
Frameworks: SignalR (+ Redis backplane / Azure SignalR Service), Socket.IO, Phoenix, Centrifugo;
Managed: AWS API GW WebSocket, AppSync, IoT Core, Azure Web PubSub, Cloudflare Durable Objects, Ably/Pusher
```

---

### Suggested next topics (in order)
1. Message queues & event streaming (Kafka, RabbitMQ, SQS, delivery semantics)
2. Database scaling (replication, partitioning/sharding, read replicas)
3. Consistency models & distributed transactions (CAP, PACELC, sagas, outbox, CDC)
4. Authentication & authorization deep dive (OAuth 2.1, OIDC, JWT, Zanzibar-style authZ)
5. Classic system design walkthroughs (chat app, news feed, notification system)
