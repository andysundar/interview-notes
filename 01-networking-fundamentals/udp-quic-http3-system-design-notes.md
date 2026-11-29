# UDP, QUIC & HTTP/3: System Design Notes

> Goal: know when to use UDP instead of TCP, understand how QUIC rebuilds reliable transport on top of UDP, and be able to explain what HTTP/3 changes for latency, mobile users and infrastructure.
>
> Progression: **Part A: UDP (header → properties → what apps must build → use cases → scale & security) → Part B: QUIC (why → architecture → handshake → streams → reliability & congestion → connection migration → security) → Part C: HTTP/3 (evolution → framing → QPACK → discovery) → Part D: Infrastructure & Design → Interview Q&A**

---

# Part A — UDP (User Datagram Protocol)

## 1. What UDP Is

UDP is a **thin layer over IP**: it adds ports (so multiple apps can share an IP) and an optional checksum. That's it.

| Property | UDP |
|---|---|
| Connection | **None** — no handshake, no state |
| Reliability | **None** — packets can be lost |
| Ordering | **None** — packets can arrive out of order |
| Duplicates | Possible |
| Message boundaries | **Preserved** — one `send()` = one datagram = one `recv()` |
| Flow control | None |
| Congestion control | **None** (the application's responsibility) |
| Header | **8 bytes** (vs TCP's 20–60) |
| Delivery models | Unicast, **broadcast, multicast** (TCP is unicast only) |

**Key mental model:** UDP gives you raw IP packets with ports. Every guarantee you need, you build yourself — or you use a protocol (QUIC, RTP, DTLS) that builds it for you.

---

## 2. UDP Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------------------------------+-------------------------------+
|          Source Port          |       Destination Port        |
+-------------------------------+-------------------------------+
|            Length             |           Checksum            |
+-------------------------------+-------------------------------+
|                          Data ...                             |
+---------------------------------------------------------------+
```

| Field | Notes |
|---|---|
| Source Port | Optional in theory (0 = unused); needed for replies |
| Destination Port | Which app receives it |
| Length | Header + data; max 65,535 bytes |
| Checksum | Optional in IPv4, **mandatory in IPv6** |

### Datagram size in practice
- Theoretical max payload: 65,507 bytes (IPv4).
- **Practical max: stay under the path MTU** — ~1472 bytes payload on 1500-MTU Ethernet (1500 − 20 IP − 8 UDP). Larger datagrams get IP-fragmented → losing one fragment loses the whole datagram, and many firewalls drop fragments.
- Safe conservative sizes: **~1200 bytes** (QUIC's minimum requirement) or 512 bytes (classic DNS limit).

---

## 3. Why Choose UDP?

| Reason | Explanation |
|---|---|
| **No handshake** | First packet carries data → 0 RTT setup |
| **No head-of-line blocking** | A lost packet doesn't stall later ones |
| **Late data is useless** | Real-time voice/video/games prefer dropping old packets over waiting for retransmits |
| **Message-oriented** | Natural fit for request/response of small messages (DNS) |
| **Low overhead** | 8-byte header, no per-connection kernel state |
| **Multicast/broadcast** | Only possible with UDP |
| **Custom transport in user space** | Build your own reliability/congestion logic (QUIC, game netcode, KCP) and iterate without kernel upgrades |
| **Traverses NAT for P2P** | UDP hole punching is far easier than TCP's |

### Why NOT choose UDP
- You need reliable, ordered delivery and don't want to reinvent TCP.
- Some enterprise networks block or throttle UDP (except DNS) → always plan a **TCP fallback**.
- Less mature tooling, fewer hardware offloads, harder debugging.
- You must implement congestion control yourself or you'll hurt the network and other users.

---

## 4. What the Application Must Build on UDP

| Concern | Typical approach |
|---|---|
| Loss detection | Sequence numbers + ACKs/NACKs |
| Recovery | Selective retransmission, or **Forward Error Correction (FEC)** (send redundant data so lost packets can be reconstructed without a round trip) |
| Ordering | Sequence numbers + reorder buffer (or don't care) |
| Duplicate detection | Sequence numbers / message IDs |
| Jitter smoothing | **Jitter buffer** (voice/video): hold packets briefly to play them evenly |
| Congestion control | Rate adaptation (e.g., Google Congestion Control in WebRTC; BBR/CUBIC in QUIC) |
| Fragmentation | Keep messages < MTU, or chunk at the app layer |
| Security | DTLS, SRTP, or QUIC's built-in TLS 1.3 |
| Liveness | Heartbeats; keep NAT bindings alive |
| Identity / anti-spoofing | Tokens / cookies (source IPs are trivially spoofable) |

### Reliability spectrum (game/real-time netcode pattern)
| Channel type | Example data |
|---|---|
| Unreliable, unordered | Player position updates (newest wins) |
| Unreliable, sequenced (drop older) | Continuous state snapshots |
| Reliable, unordered | Chat messages, item pickups |
| Reliable, ordered | Critical game events, login |

---

## 5. Where UDP Is Used

| Use case | Protocol / product | Why UDP |
|---|---|---|
| Name resolution | **DNS** (port 53) | One small request/response, no handshake cost; falls back to TCP for large responses/zone transfers |
| Voice & video calls | **RTP/SRTP**, **WebRTC**, Zoom, Teams, Meet | Low latency; late audio is useless |
| Online gaming | Custom netcode | Tick-based state updates; latency beats reliability |
| Live streaming (low latency) | WebRTC, SRT, RIST | Sub-second latency |
| Web traffic | **QUIC / HTTP/3** | Avoids TCP HOL, faster handshake, user-space evolution |
| VPNs | **WireGuard**, OpenVPN (UDP mode), IPsec NAT-T (UDP 4500) | Avoid TCP-over-TCP meltdown (nested retransmissions) |
| Time sync | **NTP** (123) | Small periodic messages |
| Network config | **DHCP** (67/68) | Broadcast before an IP exists |
| Metrics | **StatsD**, syslog (514) | Fire-and-forget; loss tolerable; never blocks the app |
| Network management | SNMP (161/162) | Lightweight polling/traps |
| Overlay networks | **VXLAN** (4789), Geneve | Encapsulation; UDP source port hashing spreads flows across ECMP paths |
| Service discovery | mDNS (5353), SSDP | Multicast |
| Market data | Multicast feeds | One-to-many, lowest latency |
| Distributed systems | Memberlist / SWIM gossip (Consul, Serf) | Cheap probes; tolerate loss |

> Note: TCP-over-TCP (e.g., VPN over TCP) causes **"TCP meltdown"**: both layers retransmit and back off simultaneously, amplifying latency. That's why most VPNs prefer UDP.

---

## 6. UDP at Scale: Server-Side Concerns

### Socket model
- **One socket can serve all clients** (`recvfrom` returns the sender address) — no per-client accept.
- No kernel per-connection state → the app must track "sessions" itself (e.g., by source IP:port or a session/connection ID).

### Performance techniques
| Technique | Purpose |
|---|---|
| **`SO_REUSEPORT`** | Multiple sockets/threads on the same port; kernel hashes flows across them |
| `recvmmsg` / `sendmmsg` | Batch many datagrams per syscall |
| **GSO / GRO for UDP** (Linux `UDP_SEGMENT`, `UDP_GRO`) | Send/receive large buffers split into many datagrams with one syscall → critical for QUIC performance |
| Large socket receive buffers (`SO_RCVBUF`, `net.core.rmem_max`) | Avoid drops when bursts arrive faster than the app reads |
| eBPF / XDP, DPDK | Kernel bypass for millions of packets/sec |

### Receive buffer drops
If the app reads too slowly, the kernel **silently drops** datagrams when the socket buffer fills. Check `netstat -su` → `receive buffer errors` / `RcvbufErrors`. Common with StatsD/syslog collectors under load.

### Load balancing UDP
- No connection → LBs hash on the 5-tuple and keep **flow affinity** with timeouts.
- Problem: if a client's NAT port changes (or QUIC migrates), the 5-tuple changes and the hash sends it elsewhere → for QUIC, LBs route on the **Connection ID** instead (see §13).
- Cloud: AWS NLB supports UDP; Azure Load Balancer supports UDP; most L7 LBs historically did not.

---

## 7. UDP and NAT

- NATs create a mapping when a UDP packet goes out and expire it after a short idle time (often **30 s – 2 min**, much shorter than TCP mappings).
- **Keep-alives** (every ~15–25 s) are needed for long-lived UDP sessions (VoIP, WebRTC, QUIC with long idle periods).

### NAT traversal for peer-to-peer (WebRTC pattern)
| Component | Role |
|---|---|
| **STUN** | Client asks a public server "what IP:port do you see me as?" → learns its public mapping |
| **UDP hole punching** | Both peers send to each other's public mapping simultaneously → NATs open bindings |
| **TURN** | Relay server when direct connection fails (symmetric NATs, strict firewalls). Costly bandwidth — budget for it (often a meaningful minority of calls need relays) |
| **ICE** | Framework that gathers candidates (host, STUN-reflexive, TURN relay), tests pairs, picks the best |

**Design implication:** a video-calling system needs globally distributed TURN servers and bandwidth budget, not just signaling servers.

---

## 8. UDP Security Concerns

| Threat | Description | Mitigation |
|---|---|---|
| **Source IP spoofing** | No handshake proves the sender owns the IP | Address validation tokens (QUIC Retry, DTLS cookies), ingress filtering (BCP 38) |
| **Reflection / amplification DDoS** | Attacker spoofs victim's IP, sends small queries to servers that return large responses | Don't reply with more than ~3× the request to unvalidated addresses (QUIC's rule); rate limiting; disable open resolvers / `memcached` UDP; anycast scrubbing |
| UDP floods | Raw bandwidth exhaustion | Upstream DDoS protection (AWS Shield, Cloudflare), rate limits |
| No built-in encryption | Plaintext by default | DTLS, SRTP, QUIC, WireGuard |

Famous amplification factors (approximate): DNS ~28–54×, NTP `monlist` ~550×, memcached up to ~50,000× (the 2018 GitHub 1.35 Tbps attack).

---

# Part B — QUIC

## 9. Why QUIC Exists

Problems with TCP + TLS for the modern web:

| Problem | Impact |
|---|---|
| **Handshake latency** | TCP 1 RTT + TLS 1.3 1 RTT = 2 RTTs before the first request (3 with TLS 1.2) |
| **Head-of-line blocking** | HTTP/2 multiplexes streams on one TCP connection; one lost packet stalls *all* streams |
| **Ossification** | Middleboxes inspect and depend on TCP headers → new TCP features (e.g., TFO, new options) fail to deploy |
| **Kernel-bound** | Changing TCP requires OS updates across billions of devices — takes years |
| **No connection migration** | A connection is tied to the 4-tuple; switching Wi-Fi → mobile kills it |
| **Plaintext metadata** | TCP headers (seq numbers, flags) visible and modifiable by middleboxes |

### History
- Developed at Google (~2012, "gQUIC"), deployed for Chrome ↔ Google services.
- Standardized by the IETF as **QUIC v1, RFC 9000** (May 2021), with RFC 9001 (TLS), RFC 9002 (loss detection & congestion control).
- **HTTP/3: RFC 9114** (June 2022), **QPACK: RFC 9204**.
- QUIC v2 (RFC 9369) exists mainly to prevent ossification of version-specific behavior.

---

## 10. QUIC Architecture

```
       HTTP/2 stack                       HTTP/3 stack
+----------------------+        +----------------------+
|        HTTP/2        |        |        HTTP/3        |
+----------------------+        +----------------------+
|         TLS          |        |  QUIC  (streams,     |
+----------------------+        |  reliability, cong.  |
|         TCP          |        |  control, TLS 1.3    |
|                      |        |  built in)           |
+----------------------+        +----------------------+
|          IP          |        |         UDP          |
+----------------------+        +----------------------+
                                |          IP          |
                                +----------------------+
```

**QUIC = TCP's reliability + TLS 1.3 + HTTP/2-style streams, merged into one protocol, running in user space over UDP.**

### Key properties
| Feature | Detail |
|---|---|
| Transport over UDP | Passes through existing NATs/firewalls (mostly); no kernel change needed |
| **Mandatory encryption** | TLS 1.3 integrated; nearly all headers encrypted, not just payload |
| **Multiplexed streams** | Independent byte streams; loss on one doesn't block others |
| **1-RTT handshake, 0-RTT resumption** | Transport + crypto setup combined |
| **Connection IDs** | Connection survives IP/port changes (migration) |
| Reliable & congestion controlled | Per-packet ACKs, modern loss detection, pluggable congestion control |
| User-space implementation | Ship improvements with app/browser releases |
| **Datagrams extension** (RFC 9221) | Unreliable messages inside an encrypted QUIC connection (used by WebTransport, MASQUE) |

### Packet structure (simplified)
```
UDP datagram
└── QUIC packet(s)  (can coalesce several, e.g., Initial + Handshake)
    ├── Header: Long (during handshake) or Short (1-RTT data)
    │     Connection ID, packet number (encrypted)
    └── Encrypted payload = sequence of FRAMES
          STREAM, ACK, CRYPTO, MAX_DATA, MAX_STREAM_DATA,
          PING, NEW_CONNECTION_ID, PATH_CHALLENGE, CONNECTION_CLOSE, ...
```
- **Packets** carry **frames**; frames from many streams can share one packet.
- Packet numbers are **never reused** (even for retransmissions) → no TCP-style retransmission ambiguity; RTT measurement is always accurate.
- Lost *frames* are re-sent in *new* packets, not the lost packet itself.

---

## 11. QUIC Handshake

### 1-RTT (first connection)
```
Client                                          Server
  | Initial[ CRYPTO: TLS ClientHello ]            |
  |---------------------------------------------->|
  |  Initial[ CRYPTO: ServerHello ]               |
  |  Handshake[ CRYPTO: EncryptedExtensions,      |
  |             Certificate, CertVerify, Finished]|
  |  1-RTT[ (optional server data) ]              |
  |<----------------------------------------------|
  | Handshake[ CRYPTO: Finished ]                 |
  | 1-RTT[ STREAM: HTTP request ]                 |
  |---------------------------------------------->|
  |                 1-RTT[ STREAM: response ]     |
  |<----------------------------------------------|
```
**Request is sent after 1 RTT** (vs 2 RTTs for TCP + TLS 1.3).

### 0-RTT (resumption)
- Client remembers session ticket + transport parameters from a previous connection.
- Sends the request **in the very first flight** with 0-RTT keys → response after ~0 extra RTTs.
- ⚠️ **Replay risk:** an attacker can capture and replay 0-RTT data. Only allow **idempotent, safe requests** (e.g., GET) in 0-RTT; servers may reject 0-RTT or use anti-replay (single-use tickets, time windows). HTTP uses `425 Too Early` for this.

### Handshake comparison
| Stack | RTTs before first request byte arrives at server* |
|---|---|
| TCP + TLS 1.2 | 3 |
| TCP + TLS 1.3 | 2 |
| TCP + TLS 1.3 0-RTT (rarely used) | 1 |
| **QUIC (new)** | **1** |
| **QUIC 0-RTT (resumed)** | **0** |

*Counting from the client's perspective until the request can be sent.

### Anti-amplification & address validation
- Client's first Initial packet must be padded to **≥ 1200 bytes**.
- Until the client's address is validated, the server may send **at most 3× the bytes it received** → prevents QUIC servers being used for reflection attacks.
- Server can send a **Retry** packet with a token to validate the address (costs 1 extra RTT) — used under load/attack.

---

## 12. Streams and Head-of-Line Blocking

### Streams
- Lightweight, numbered (stream IDs); **opening a stream costs nothing** (no handshake).
- Types: **bidirectional** or **unidirectional**; client- or server-initiated (encoded in the low 2 bits of the stream ID).
- Each stream is an **ordered, reliable byte stream**; streams are **independent** of each other.
- Flow control at **two levels**: per stream (`MAX_STREAM_DATA`) and per connection (`MAX_DATA`), plus a limit on the number of open streams (`MAX_STREAMS`).

### HOL blocking comparison
```
HTTP/2 over TCP — packet 3 (stream B) lost:
  Stream A: [1][2]   [4]...   ← blocked waiting for 3
  Stream B:       [3 lost]
  Stream C:              [5]  ← blocked waiting for 3
  → everything waits for retransmission of 3

HTTP/3 over QUIC — packet 3 (stream B) lost:
  Stream A: [1][2][4]... ✓ delivered
  Stream B:       [3 lost] ... waits
  Stream C:              [5] ✓ delivered
  → only stream B waits
```

**Caveat:** HOL blocking still exists *within* a single stream (it's ordered), and in HTTP/3 the QPACK header compression design specifically avoids reintroducing cross-stream blocking (see §17).

---

## 13. Connection IDs and Connection Migration

### TCP's limitation
Connection = (src IP, src port, dst IP, dst port). Phone switches from Wi-Fi to 4G → new IP → connection dies → new handshake, lost in-flight requests, video rebuffers.

### QUIC's solution
- Each endpoint picks **Connection IDs (CIDs)**; packets are matched to a connection by CID, not by the 4-tuple.
- When the client's address changes:
  1. Client keeps sending with the same connection (using a new CID from a pool the server provided → avoids linkability/tracking across networks).
  2. Server performs **path validation** (`PATH_CHALLENGE` / `PATH_RESPONSE`) before sending much to the new address.
  3. Congestion state resets for the new path.
- Also handles **NAT rebinding** (NAT silently changes the client's port after idle) — common and otherwise fatal for TCP.

### Infrastructure implications (important!)
- **L4 load balancers** that hash on the 5-tuple will send migrated packets to a different backend → connection breaks.
- Solution: **QUIC-aware load balancing** — servers encode routing info in the CIDs they issue (IETF QUIC-LB draft), and the LB routes by CID. Implementations: Katran (Meta), Envoy, Cloudflare, Google.
- Stateless resets: a server that lost state can send a **Stateless Reset** (using a token derived from the CID) so clients don't hang.

---

## 14. Reliability, Loss Detection & Congestion Control

| Aspect | TCP | QUIC |
|---|---|---|
| Sequence space | Byte sequence numbers; retransmissions reuse them | **Monotonic packet numbers**, never reused |
| RTT ambiguity | Yes (Karn's algorithm needed) | No — every packet is unique |
| ACK info | Cumulative + up to ~3–4 SACK blocks | **ACK frames with many ranges** (up to 256 typical) + **ACK delay** field (receiver reports how long it held the ACK → precise RTT) |
| Loss detection | Dup ACKs, RTO, RACK (modern) | Packet/time threshold (RACK-like) + **Probe Timeout (PTO)** (like TLP) |
| Congestion control | Kernel (CUBIC/BBR) | **Pluggable in user space** — NewReno in the RFC, CUBIC and **BBR** widely used |
| Retransmitting | Bytes in same seq range | Frames re-sent in new packets; can re-prioritize |
| Middlebox interference | Can rewrite/inspect seq/ACKs | Encrypted — cannot |

Flow control (per stream + per connection) is equivalent to TCP's receive window but at two levels.

---

## 15. Security & Privacy

- **TLS 1.3 mandatory** — no plaintext QUIC.
- **Header protection:** packet numbers and most header bits are encrypted; only a few bits (form, connection ID, version on long headers) are visible.
- **Spin bit** (optional): one visible bit lets network operators passively estimate RTT without breaking encryption.
- Prevents middlebox ossification (they can't depend on what they can't see) — but also means **network operators lose visibility** (passive monitoring, IDS/IPS, transparent proxies stop working). Enterprises sometimes block UDP/443 to force TCP fallback so their inspection proxies work.
- Defenses built in: anti-amplification limit, Retry tokens, stateless reset tokens, CID rotation for privacy.

---

## 16. QUIC Trade-offs and Challenges

| Challenge | Detail |
|---|---|
| **CPU cost** | User-space stack + per-packet crypto; historically 2–3× more CPU than TCP+TLS per byte. Mitigated by UDP GSO/GRO, batching, crypto offload, better implementations |
| **UDP blocked/throttled** | Some enterprise/ISP networks block UDP 443 → clients must **fall back to TCP** (browsers do this automatically) |
| **Observability** | Encrypted headers → can't use tcpdump/Wireshark analysis without keys; use **qlog** (structured QUIC event logs) and **qvis** for visualization; `SSLKEYLOGFILE` for decryption in debugging |
| **Load balancer support** | Needs CID-aware routing for migration; UDP LB support is less mature in some products |
| **Kernel offloads** | TCP benefits from decades of NIC offloads (TSO, LRO); UDP/QUIC offloads are newer |
| **DDoS mitigation** | Harder to distinguish legit QUIC from UDP floods; rely on Retry tokens, rate limits |
| **Implementation diversity** | Many stacks (quiche, msquic, ngtcp2, quic-go, lsquic, mvfst, Quinn, s2n-quic) → interoperability and behavior differences |
| **Gains depend on network** | On low-latency, low-loss DC links, benefit over TCP is small; biggest wins on **mobile, lossy, high-RTT** networks |

### Implementations to know
| Implementation | Owner | Notes |
|---|---|---|
| quiche | Cloudflare | Rust; used in Cloudflare edge |
| **MsQuic** | Microsoft | C; used in Windows, **.NET (`System.Net.Quic`, Kestrel HTTP/3)** |
| mvfst | Meta | C++ |
| ngtcp2 | Open source | C; used by curl |
| quic-go | Open source | Go; used by Caddy |
| Quinn / s2n-quic | Open source / AWS | Rust |
| Chromium QUIC | Google | Chrome, Google servers |

> .NET note: ASP.NET Core Kestrel supports HTTP/3 via MsQuic (Windows, and Linux with `libmsquic`); `HttpClient` can use HTTP/3 with `HttpVersion.Version30`.

---

# Part C — HTTP/3

## 17. HTTP Evolution

| Version | Transport | Key features | Main limitation |
|---|---|---|---|
| HTTP/1.0 | TCP | One request per connection | Handshake per request |
| **HTTP/1.1** (1997) | TCP | Keep-alive, chunked encoding, Host header; pipelining (broken in practice) | One outstanding request per connection → browsers open ~6 connections per origin; text headers repeated |
| **HTTP/2** (2015) | TCP (+TLS) | Binary framing, **multiplexed streams**, HPACK header compression, prioritization, server push (deprecated) | **TCP head-of-line blocking**; single connection hurt by loss |
| **HTTP/3** (2022) | **QUIC over UDP** | Streams in the transport, QPACK, 1-RTT/0-RTT, migration | UDP blocking, CPU cost, tooling maturity |

**HTTP semantics are unchanged** (methods, status codes, headers, caching) — only the wire format and transport change. Applications rarely need code changes.

## 18. HTTP/3 Framing & Streams

- Each **request/response = one client-initiated bidirectional QUIC stream**. No HTTP-level stream multiplexing — QUIC does it.
- HTTP/3 frames on request streams: `HEADERS`, `DATA`.
- **Control streams** (unidirectional): one control stream each way carrying `SETTINGS`, `GOAWAY`, etc.
- **QPACK encoder/decoder streams** (unidirectional) for header table updates.
- Graceful shutdown: `GOAWAY` tells the client which requests were/will be processed → client retries the rest on a new connection.
- **Prioritization:** HTTP/2's complex dependency tree was replaced by the simpler **Extensible Priorities** (RFC 9218): `Priority: u=<urgency 0–7>, i` (incremental) header/frame.
- Server Push existed in the spec but is effectively **unused/removed in browsers**; use `103 Early Hints` with `Link: rel=preload` instead.

## 19. QPACK (header compression)

- HPACK (HTTP/2) relies on **in-order delivery** of all headers across streams — on QUIC, that would reintroduce HOL blocking.
- **QPACK** splits it:
  - **Static table** (common headers like `:method GET`).
  - **Dynamic table** updated via a dedicated **encoder stream**; decoder acknowledges on the **decoder stream**.
  - Encoders can choose to only reference **acknowledged** entries → zero blocking, at some loss of compression; or allow a bounded number of **blocked streams** (`SETTINGS_QPACK_BLOCKED_STREAMS`).

## 20. How a Client Discovers HTTP/3

A browser can't know in advance whether a server supports QUIC. Mechanisms:

1. **`Alt-Svc` header** (most common): server responds over HTTP/1.1 or HTTP/2 with
   ```
   Alt-Svc: h3=":443"; ma=86400
   ```
   Browser caches this for `ma` seconds and uses HTTP/3 on subsequent connections. ⇒ **First visit typically uses TCP.**
2. **DNS HTTPS/SVCB records** (RFC 9460): `example.com. HTTPS 1 . alpn="h3,h2"` → client learns HTTP/3 support **before connecting** → can use QUIC on the very first visit. Also carries ECH (Encrypted Client Hello) config.
3. **Happy Eyeballs-style racing:** clients often race QUIC vs TCP and use whichever succeeds first; if UDP is blocked, TCP wins and the client remembers the failure.

ALPN token for HTTP/3 = **`h3`** (HTTP/2 = `h2`).

---

## 21. Related Technologies Built on QUIC

| Technology | What it is | Use |
|---|---|---|
| **WebTransport** | Browser API over HTTP/3: multiple streams + **unreliable datagrams** to a server | Successor to WebSockets for games, live media, real-time collaboration; no TCP HOL |
| **MASQUE** (`CONNECT-UDP`, `CONNECT-IP`) | Proxy UDP/IP traffic over HTTP/3 | Apple iCloud Private Relay, Cloudflare WARP, privacy proxies, VPN-like tunneling |
| **Media over QUIC (MoQ)** | IETF work on low-latency live media delivery over QUIC | Aims to combine CDN scale (HLS/DASH) with WebRTC-like latency |
| **DNS over QUIC (DoQ, RFC 9250)** | Encrypted DNS on QUIC | Lower latency than DNS over TLS/HTTPS |
| **SMB over QUIC** | Windows file sharing over QUIC | Secure remote file access without VPN |

---

# Part D — Infrastructure & System Design

## 22. Deploying HTTP/3 in a System

### Typical architecture
```
Client (browser/app)
   │  HTTP/3 over QUIC (UDP 443)     ← biggest win: lossy, high-RTT last mile
   ▼
CDN / Edge (Cloudflare, Akamai, CloudFront, Azure Front Door, Google Cloud LB)
   │  HTTP/2 or HTTP/1.1 over TCP (warm, pooled connections)
   ▼
Origin load balancer → services
   │  gRPC / HTTP/2 over TCP inside the DC
   ▼
Backends
```
- **Terminate QUIC at the edge.** Most of the benefit comes from the client ↔ edge leg. Inside data centers (low RTT, low loss), TCP is efficient and better supported.
- Keep **TCP (h2/h1.1) listeners alongside UDP 443** — fallback is mandatory.
- Advertise via `Alt-Svc` and/or DNS `HTTPS` records.

### Checklist when enabling HTTP/3 on your own servers
| Item | Notes |
|---|---|
| Open **UDP 443** in security groups / NSGs / firewalls | Easy to forget — TCP 443 alone isn't enough |
| Load balancer supports UDP + QUIC-aware routing | Otherwise migration / NAT rebinding breaks connections |
| Enable UDP GSO/GRO, large UDP buffers | `net.core.rmem_max`, `wmem_max`; CPU efficiency |
| Plan for higher CPU | Benchmark before rollout |
| 0-RTT policy | Allow only idempotent requests; consider disabling for sensitive APIs |
| Observability | qlog, metrics on QUIC vs TCP share, handshake failure rates, fallback rates |
| DDoS posture | Retry tokens under load; upstream UDP filtering that doesn't block legit QUIC |
| Gradual rollout | Measure p50/p95/p99 latency, rebuffer rates, error rates per network type |

### Cloud support (verify current docs before relying on it)
- CDNs: Cloudflare, Akamai, Fastly, Amazon CloudFront, Azure Front Door support HTTP/3 to clients.
- Google Cloud External Application LB supports QUIC/HTTP/3.
- AWS NLB supports UDP and has added QUIC support; ALB is TCP-based on the client side.
- Kubernetes ingress: NGINX (QUIC support in newer versions), Envoy, Caddy, HAProxy support HTTP/3.

## 23. Where Each Protocol Shows Up in Design Interviews

| Design problem | Protocol choice & reasoning |
|---|---|
| **Video calling (Zoom/Meet)** | UDP via WebRTC (SRTP), SFU media servers, STUN/TURN for NAT traversal, jitter buffers, FEC, adaptive bitrate; TCP/TLS fallback through TURN over 443 |
| **Live streaming at scale (YouTube Live, Twitch)** | Ingest via RTMP/SRT; delivery via HLS/DASH over HTTP (increasingly HTTP/3 for mobile); ultra-low latency via WebRTC / LL-HLS / MoQ |
| **Multiplayer game** | UDP with custom reliability channels, client prediction, server reconciliation, tick rate; TCP/WebSocket for lobby/chat |
| **Mobile app API backend** | HTTP/3 at the edge (lossy networks, migration on network switch) → HTTP/2/gRPC inside |
| **DNS / service discovery** | UDP, TCP fallback for large responses; anycast resolvers |
| **Metrics pipeline** | UDP StatsD for fire-and-forget at the host (never blocks app), aggregated agent → TCP/HTTP to the backend |
| **Chat/real-time collaboration** | WebSockets (TCP) today; WebTransport over HTTP/3 as a future option when HOL blocking or unreliable delivery matters |
| **VPN / zero-trust access** | WireGuard (UDP) or MASQUE over HTTP/3 |
| **Stock market data feed** | UDP multicast for fan-out with sequence numbers + TCP retransmission/recovery channel for gaps |

### Phrases to have ready
- "UDP preserves message boundaries but gives no reliability, ordering or congestion control — the app or a protocol like QUIC must add those."
- "For real-time media, late packets are worthless, so we prefer UDP with FEC and a jitter buffer over TCP retransmissions."
- "QUIC merges transport and TLS 1.3, so a new connection needs 1 RTT, and resumption can be 0-RTT — but 0-RTT is replayable, so only idempotent requests."
- "HTTP/2 removed HOL blocking at the HTTP layer; HTTP/3 removes it at the transport layer because QUIC streams are independent."
- "QUIC connections are identified by connection IDs, so they survive Wi-Fi to cellular switches — which needs CID-aware load balancers."
- "I'd terminate HTTP/3 at the edge and use HTTP/2 or gRPC over TCP inside the data center, always keeping a TCP fallback."

---

## 24. Practice Questions (with short answers)

**Q1. Why does DNS use UDP?**
Queries/responses are small and single-shot; UDP avoids a handshake (0 RTT). DNS falls back to TCP for responses larger than the UDP limit (truncation bit set), zone transfers, and increasingly for DNS over TLS/QUIC.

**Q2. Why do video calls use UDP instead of TCP?**
TCP retransmits and stalls the stream for lost packets; a frame arriving 300 ms late is useless. UDP lets the app drop/conceal lost packets, use FEC, and adapt bitrate, keeping latency low.

**Q3. How does QUIC achieve a 1-RTT handshake?**
It combines the transport and TLS 1.3 handshakes: the client's first Initial packet carries the TLS ClientHello, so transport parameters and keys are negotiated together in one round trip.

**Q4. What's the risk of 0-RTT and how do you mitigate it?**
0-RTT data can be replayed by an attacker. Allow only idempotent requests in 0-RTT, use single-use tickets / anti-replay windows, and return `425 Too Early` for unsafe requests.

**Q5. Does HTTP/3 eliminate head-of-line blocking completely?**
It eliminates *cross-stream* blocking at the transport layer. Within a single stream, data is still ordered, so a lost packet delays that stream. QPACK is designed so header compression doesn't reintroduce cross-stream blocking.

**Q6. How does QUIC handle a phone switching from Wi-Fi to 4G?**
Packets are matched by Connection ID, not IP/port. The client continues on the new path, the server validates it with PATH_CHALLENGE/RESPONSE, and the connection survives without a new handshake.

**Q7. You enabled HTTP/3 but most traffic still uses HTTP/2. Why?**
Possible causes: UDP 443 blocked in firewall/security group; clients' networks block UDP; Alt-Svc not sent (or first visit still uses TCP); no DNS HTTPS record; LB doesn't forward UDP; QUIC handshake failures cause fallback.

**Q8. Why might HTTP/3 not help inside a data center?**
DC links have sub-millisecond RTT and very low loss, so handshake savings and HOL improvements are tiny, while QUIC costs more CPU and has fewer offloads. TCP + HTTP/2/gRPC is usually better there.

**Q9. How does QUIC prevent being used for amplification attacks?**
Client Initial packets must be ≥ 1200 bytes, and servers may send at most 3× the received bytes to an unvalidated address; servers can also force address validation with a Retry token.

**Q10. Why do L4 load balancers struggle with QUIC?**
They hash on the 5-tuple; after NAT rebinding or migration the tuple changes and packets go to a different backend that has no connection state. Fix: route by Connection ID (QUIC-LB style encoding).

**Q11. Your StatsD collector loses metrics under load. Why, and what do you do?**
UDP receive buffer overflow — kernel drops datagrams when the app can't read fast enough (`RcvbufErrors`). Increase `SO_RCVBUF`/`rmem_max`, use `SO_REUSEPORT` with multiple readers, batch with `recvmmsg`, aggregate locally, or switch critical metrics to a TCP/HTTP path.

**Q12. Why do VPNs prefer UDP over TCP?**
Tunneling TCP inside TCP causes "TCP meltdown": inner and outer layers both retransmit and back off, multiplying latency under loss. UDP outer transport lets only the inner TCP handle reliability.

**Q13. How does a browser learn a site supports HTTP/3?**
`Alt-Svc: h3=":443"` header on an HTTP/1.1 or HTTP/2 response (cached for later connections), or a DNS HTTPS/SVCB record with `alpn="h3"` (works on the first visit). Clients often race QUIC and TCP.

**Q14. What would you use for a 1M-player real-time game backend?**
UDP with custom netcode (unreliable state snapshots + reliable channel for critical events), authoritative servers per match region, `SO_REUSEPORT` + batching for packet throughput, session tokens against spoofing, DDoS protection upstream; TCP/WebSocket or HTTP for matchmaking, chat and store.

---

## 25. One-Page Cheat Sheet

```
UDP = ports + checksum on IP. 8-byte header. No connection, reliability, ordering, CC.
Preserves message boundaries. Supports multicast/broadcast.
Keep datagrams < MTU (~1200–1472 B). Fragmentation = fragile.
Use for: DNS, VoIP/video (RTP/WebRTC), games, VPNs (WireGuard), NTP, DHCP, StatsD, VXLAN, QUIC.
App must add: seq numbers, ACK/NACK or FEC, jitter buffer, congestion control, security.
Risks: spoofing, reflection/amplification DDoS, silent buffer drops, blocked networks → TCP fallback.
NAT: short UDP timeouts → keepalives; P2P via STUN / hole punching / TURN relay / ICE.

QUIC = TCP reliability + TLS 1.3 + streams, in user space over UDP (RFC 9000, 2021).
Handshake: 1 RTT new, 0 RTT resumed (0-RTT replayable → idempotent only).
Independent streams → no cross-stream HOL blocking. Two-level flow control.
Packet numbers never reused → precise RTT. Pluggable CC (CUBIC/BBR).
Connection IDs → migration (Wi-Fi ↔ cellular), NAT rebinding survival → CID-aware LBs.
Almost everything encrypted → no ossification, but less network visibility (use qlog).
Anti-amplification: ≥1200 B client Initial, server ≤3× until validated; Retry tokens.
Costs: more CPU, UDP blocked sometimes, newer tooling/offloads.

HTTP/3 (RFC 9114, 2022) = HTTP semantics over QUIC. ALPN "h3".
One request = one bidirectional QUIC stream. QPACK replaces HPACK.
Discovery: Alt-Svc header or DNS HTTPS record. Always keep TCP (h2) fallback.
Priorities: RFC 9218 (urgency + incremental). Server push dead → 103 Early Hints.
Deploy: terminate HTTP/3 at the edge/CDN; HTTP/2/gRPC over TCP inside the DC.
Open UDP 443! Biggest gains on mobile, lossy, high-RTT networks.
Built on QUIC: WebTransport, MASQUE (iCloud Private Relay), DoQ, Media over QUIC.
```

---

### Suggested next topics (in order)
1. TLS 1.3 in depth (handshake, certificates, mTLS, ECH)
2. HTTP/1.1 vs HTTP/2 vs HTTP/3 side by side (caching, headers, semantics)
3. WebSockets, Server-Sent Events, WebTransport, long polling
4. DNS in depth
5. Load balancers & proxies (L4 vs L7, Envoy, service mesh)
