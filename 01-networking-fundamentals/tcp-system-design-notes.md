# TCP (Transmission Control Protocol): System Design Notes

> Goal: understand TCP deeply enough to reason about latency, throughput, connection management, timeouts and failure modes in a system design interview.
>
> Progression: **What TCP Guarantees → Segment Header → Connection Lifecycle → Reliability → Flow Control → Congestion Control → Performance Tuning → Connection Management at Scale → Failure Modes → TCP vs UDP vs QUIC → Design Patterns → Interview Q&A**

---

## 1. What TCP Provides on Top of IP

IP is best-effort. TCP adds:

| Guarantee | Mechanism |
|---|---|
| **Connection-oriented** | 3-way handshake establishes state on both ends |
| **Reliable delivery** | Sequence numbers + ACKs + retransmission |
| **In-order delivery** | Receiver reorders by sequence number before handing to the app |
| **No duplicates** | Sequence numbers detect and discard repeats |
| **Error detection** | 16-bit checksum over header + payload |
| **Flow control** | Receive window — don't overwhelm the receiver |
| **Congestion control** | Congestion window — don't overwhelm the network |
| **Full duplex** | Both sides send independently on one connection |

### What TCP does NOT provide
- **Message boundaries** — TCP is a **byte stream**. Two `send()` calls of 100 bytes can arrive as one 200-byte `recv()` or as 50 + 150. Applications must **frame** messages (length prefix, delimiter, HTTP Content-Length, gRPC length-prefixed frames).
- **Encryption** — that's TLS.
- **Application-level delivery guarantee** — an ACK means the *peer's kernel* got the bytes, not that the application processed them. You still need app-level acks + idempotency for exactly-once semantics.
- **Latency guarantees** — retransmissions and head-of-line blocking add unpredictable delay.

### Identity of a connection: the 4-tuple
```
(source IP, source port, destination IP, destination port)
```
(Protocol makes it a 5-tuple.) A server on port 443 can hold millions of connections because each client 4-tuple is unique.

---

## 2. TCP Segment Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------------------------------+-------------------------------+
|          Source Port          |       Destination Port        |
+-------------------------------+-------------------------------+
|                        Sequence Number                        |
+---------------------------------------------------------------+
|                    Acknowledgment Number                      |
+-------+-------+-+-+-+-+-+-+-+-+-------------------------------+
| Data  | Rsrvd |C|E|U|A|P|R|S|F|            Window             |
| Offset|       |W|C|R|C|S|S|Y|I|                               |
|       |       |R|E|G|K|H|T|N|N|                               |
+-------+-------+-+-+-+-+-+-+-+-+-------------------------------+
|           Checksum            |         Urgent Pointer        |
+-------------------------------+-------------------------------+
|                    Options (0–40 bytes)                       |
+---------------------------------------------------------------+
```

| Field | Purpose |
|---|---|
| Source / Destination Port | 16 bits each → 0–65535 |
| Sequence Number | Byte offset of the first data byte in this segment (32-bit, wraps) |
| Acknowledgment Number | Next byte expected from the peer (cumulative ACK) |
| Data Offset | Header length (min 20 bytes, max 60) |
| Flags | See below |
| Window | Receive window (bytes the receiver can accept), scaled by Window Scale option |
| Checksum | Over pseudo-header (IPs) + TCP header + data |

### Flags
| Flag | Meaning |
|---|---|
| **SYN** | Synchronize sequence numbers — opens a connection |
| **ACK** | Acknowledgment field is valid (set on almost every segment after the first SYN) |
| **FIN** | Sender is done sending — graceful close of one direction |
| **RST** | Abort the connection immediately |
| **PSH** | Push data to the application now |
| **URG** | Urgent pointer valid (rarely used) |
| **ECE / CWR** | Explicit Congestion Notification signaling |

### Important options (negotiated in SYN)
| Option | Why it matters |
|---|---|
| **MSS** | Max segment size (typically 1460 on Ethernet) |
| **Window Scale** | Shifts the 16-bit window left up to 14 bits → windows up to 1 GB. Without it, max window = 64 KB → throughput cap on high-latency links |
| **SACK Permitted / SACK** | Selective ACK — receiver reports exactly which blocks arrived → retransmit only gaps |
| **Timestamps** | Accurate RTT measurement; PAWS (protection against wrapped sequence numbers on fast links) |
| **TCP Fast Open cookie** | Allows data in the SYN on repeat connections |

**Port ranges:** 0–1023 well-known (needs root on Linux), 1024–49151 registered, 49152–65535 ephemeral (Linux default ephemeral range: 32768–60999 → ~28K ports).

---

## 3. Connection Lifecycle

### 3.1 Three-way handshake (open)
```
Client                                   Server (LISTEN)
  |  SYN, seq=x                         |
  |------------------------------------>|  SYN_RECEIVED
  |  SYN+ACK, seq=y, ack=x+1            |
  |<------------------------------------|
  |  ACK, ack=y+1                       |
  |------------------------------------>|  ESTABLISHED
ESTABLISHED
```
- Costs **1 RTT** before the client can send data (data can ride on the third ACK).
- **Initial Sequence Numbers (ISN)** are randomized → prevents spoofed injection and confusion with old connections.
- Why 3 and not 2? Both sides must confirm the other received their ISN; also protects against old duplicate SYNs creating bogus connections.

### Server-side queues (critical for scale)
```
SYN arrives ──► SYN queue (half-open, SYN_RECEIVED)
                    │ final ACK arrives
                    ▼
              Accept queue (fully established, waiting for accept())
                    │ app calls accept()
                    ▼
                Application
```
- **SYN queue** size: `net.ipv4.tcp_max_syn_backlog`
- **Accept queue** size: `min(listen(backlog), net.core.somaxconn)`
- If the accept queue fills (app too slow to `accept()`), new connections are dropped or reset → clients see timeouts. Symptom on Linux: `ListenOverflows` in `netstat -s` / `nstat`.

### SYN flood & SYN cookies
- Attacker sends floods of SYNs, never completes → SYN queue fills.
- **SYN cookies:** server encodes connection state in the ISN instead of storing it; only allocates state when a valid ACK returns. Enabled by default on Linux (`tcp_syncookies=1`).

### 3.2 Four-way close (graceful)
```
Active closer                         Passive closer
  |  FIN                               |
  |----------------------------------->|  CLOSE_WAIT  (app must call close())
FIN_WAIT_1                             |
  |  ACK                               |
  |<-----------------------------------|
FIN_WAIT_2                             |
  |  FIN                               |
  |<-----------------------------------|  LAST_ACK
  |  ACK                               |
  |----------------------------------->|  CLOSED
TIME_WAIT (2 × MSL, Linux: 60 s)
  ↓
CLOSED
```
- TCP is full duplex, so each direction closes separately (**half-close** is possible: `shutdown(SHUT_WR)`).
- **RST** = abortive close, no TIME_WAIT, unsent data discarded. Sent when: connection to a closed port, app closes with unread data, `SO_LINGER` with 0 timeout, firewalls/LBs killing idle connections.

### 3.3 State machine summary
```
CLOSED → LISTEN → SYN_RCVD → ESTABLISHED          (server open)
CLOSED → SYN_SENT → ESTABLISHED                   (client open)
ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED   (active close)
ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED                 (passive close)
```

### 3.4 TIME_WAIT — the most asked-about state
**Why it exists:**
1. Ensures the final ACK can be retransmitted if lost (peer would resend FIN).
2. Lets old delayed segments from this 4-tuple expire, so they don't corrupt a new connection reusing the same 4-tuple.

**Who gets it:** the side that **closes first** (active closer).

**Why it hurts at scale:**
- A client opening many short connections to the **same destination IP:port** holds each ephemeral port in TIME_WAIT for 60 s.
- ~28K ephemeral ports / 60 s ≈ **~470 new connections/sec** sustained to one destination before port exhaustion (`EADDRNOTAVAIL` / "Cannot assign requested address").

**Fixes (in order of preference):**
1. **Reuse connections** — HTTP keep-alive, connection pools, HTTP/2 multiplexing. Best fix.
2. Let the **client** close (servers then don't accumulate TIME_WAIT — though servers in TIME_WAIT cost little since they don't consume ephemeral ports).
3. `net.ipv4.tcp_tw_reuse=1` — safely reuse TIME_WAIT sockets for *outgoing* connections (relies on timestamps).
4. Widen `ip_local_port_range`; use multiple source IPs or destination IPs.
5. ❌ Never use `tcp_tw_recycle` — removed in Linux 4.12; broke clients behind NAT.

### 3.5 CLOSE_WAIT pile-up
- Many sockets in **CLOSE_WAIT** = the peer closed, but **your application never called `close()`**.
- Almost always an **application bug**: leaked connections, missing `finally`/`using`/`try-with-resources`, unreturned pooled connections.
- Leads to file-descriptor exhaustion ("Too many open files").

---

## 4. Reliability Mechanics

### Sequence numbers & cumulative ACKs
- Every byte has a sequence number. ACK = "I've received everything up to byte N−1; send N next."
- **Delayed ACK:** receivers wait up to ~40 ms (Linux) / 200 ms (Windows) to piggyback ACKs or ack every 2nd segment → fewer packets.

### Retransmission triggers
| Trigger | How | Speed |
|---|---|---|
| **RTO (Retransmission Timeout)** | No ACK within RTO → resend; RTO doubles each retry (exponential backoff) | Slow (min RTO on Linux = 200 ms; initial RTO = 1 s) |
| **Fast Retransmit** | 3 duplicate ACKs → resend the missing segment without waiting for RTO | Fast (~1 RTT) |
| **SACK-based recovery** | Receiver lists received blocks; sender fills exact holes | Efficient for multiple losses |
| **RACK / TLP** (modern Linux) | Time-based loss detection; Tail Loss Probe recovers lost last segments quickly | Fast, handles tail losses |

### RTO calculation (Jacobson/Karels)
```
SRTT   = (1 − α)·SRTT + α·RTT_sample        α = 1/8
RTTVAR = (1 − β)·RTTVAR + β·|SRTT − RTT|    β = 1/4
RTO    = SRTT + 4·RTTVAR   (min 200 ms on Linux, RFC says 1 s)
```
- **Karn's algorithm:** don't take RTT samples from retransmitted segments (ambiguous).

### Why this matters in design
- A single lost packet at the **tail** of a response (no further segments to trigger dup ACKs) can cost an RTO → **+200 ms or more** latency. This is a major contributor to **tail latency (p99/p999)**.
- Connect timeout: SYN retries back off 1 s, 2 s, 4 s, 8 s… (`tcp_syn_retries=6` → ~127 s total on Linux!). **Always set application-level connect timeouts** (e.g., 1–3 s inside a DC).

---

## 5. Flow Control (protecting the receiver)

- Receiver advertises **rwnd** (receive window) = free space in its receive buffer.
- Sender may have at most `min(rwnd, cwnd)` bytes **in flight** (sent but unacked).
- **Zero window:** receiver buffer full → sender stops, sends periodic **window probes**. Indicates a slow consumer application (not the network).
- **Silly Window Syndrome:** tiny windows → tiny segments → inefficiency. Avoided by Nagle (sender side) and Clark's algorithm (receiver doesn't advertise tiny windows).

### Sliding window visual
```
 Sent & ACKed | Sent, not ACKed | Can send now | Can't send yet
──────────────|─────────────────|──────────────|──────────────
              ^                         ^
         SND.UNA                SND.UNA + window
```

### Bandwidth-Delay Product (BDP) — must-know formula
```
BDP = bandwidth × RTT
Max throughput per connection ≈ window / RTT
```
Example: 1 Gbps link, 100 ms RTT → BDP = 1e9 × 0.1 / 8 = **12.5 MB** in flight needed.
- With a 64 KB window (no window scaling): 64 KB / 0.1 s = **~5 Mbps** — on a 1 Gbps link!
- Fix: window scaling + large buffers (`net.ipv4.tcp_rmem`, `tcp_wmem`; Linux autotunes up to the max).

**Interview use:** "Cross-region replication between Mumbai and US-East (~200 ms RTT) is limited by window/RTT per connection, so I'd ensure large socket buffers, use BBR, and run parallel streams."

---

## 6. Congestion Control (protecting the network)

The sender keeps a **congestion window (cwnd)** — its estimate of what the network can carry.

### 6.1 Classic phases (Reno / NewReno)
```
cwnd
 ^
 |                 loss (3 dup ACKs)
 |              /\        /\
 |             /  \      /  \      ← Congestion Avoidance (AIMD sawtooth)
 |            /    \____/    \___
 |   ssthresh/
 |         /  ← Slow Start (exponential)
 |       /
 |  ____/
 +----------------------------------------> time
                         timeout → cwnd = 1 MSS, back to slow start
```

| Phase | Rule |
|---|---|
| **Slow start** | cwnd starts at **IW = 10 MSS** (~14.6 KB, RFC 6928); **doubles every RTT** until `ssthresh` or loss |
| **Congestion avoidance** | cwnd grows **+1 MSS per RTT** (additive increase) |
| **On 3 dup ACKs** (fast recovery) | `ssthresh = cwnd/2`, `cwnd = ssthresh` (multiplicative decrease) |
| **On RTO** | `ssthresh = cwnd/2`, `cwnd = 1 MSS`, restart slow start |

**AIMD** (Additive Increase, Multiplicative Decrease) is what makes TCP flows share bandwidth fairly and keeps the Internet stable.

### 6.2 Slow start consequences for design
- A new connection can't send fast immediately. Data sent in RTT 1: ~14 KB, RTT 2: ~28 KB, RTT 3: ~56 KB…
- **Keep first-response payloads under ~14 KB** for the fastest first paint (critical CSS, initial HTML).
- **Connection reuse keeps cwnd warm** → huge win for latency. But `tcp_slow_start_after_idle=1` (Linux default) resets cwnd after idle periods → consider disabling on servers with long-lived, bursty connections.

### 6.3 Modern algorithms

| Algorithm | Signal | Notes |
|---|---|---|
| **Reno / NewReno** | Packet loss | Classic AIMD |
| **CUBIC** | Packet loss | Default on Linux/Windows/macOS. cwnd grows as a cubic function of time since last loss → fills high-BDP links faster than Reno |
| **BBR** (Google) | Measured bottleneck bandwidth + min RTT | Model-based, not loss-based. Much better on lossy/long-haul links (e.g., mobile, intercontinental); avoids filling buffers (reduces bufferbloat). Used by Google, YouTube, many CDNs. BBRv1 could be unfair to CUBIC flows; BBRv2/v3 improve this |
| **DCTCP** | ECN marks | Data-center TCP: reacts to the fraction of ECN-marked packets → very low queueing latency inside DCs |
| **Vegas** | Delay increase | Historical delay-based approach |

Set on Linux: `sysctl net.ipv4.tcp_congestion_control=bbr` (with `fq` qdisc).

### 6.4 Bufferbloat
Oversized router buffers absorb packets instead of dropping them → loss-based TCP keeps filling them → latency balloons (hundreds of ms) with no loss signal. Mitigations: AQM (CoDel, fq_codel), BBR, ECN.

### 6.5 ECN (Explicit Congestion Notification)
Routers **mark** packets (IP header CE bit) instead of dropping when queues build; receiver echoes via ECE; sender reduces cwnd and sets CWR. Congestion signal without loss → no retransmit delay.

---

## 7. Small-Packet Behaviors: Nagle & Delayed ACK

### Nagle's algorithm
- If there's unacked data in flight, buffer small writes until an ACK arrives or a full MSS accumulates.
- Reduces tiny-packet overhead (40 bytes of header for 1 byte of data in telnet days).

### The Nagle + Delayed ACK interaction (classic latency bug)
```
Client writes header (small) → sent
Client writes body (small)   → Nagle holds it, waiting for ACK
Server delays ACK (~40 ms) waiting for more data
→ 40 ms (or 200 ms on Windows) stall per request
```
**Fix:** `TCP_NODELAY` (disable Nagle) for latency-sensitive, request/response protocols — most RPC frameworks, Redis clients, database drivers, gRPC, and game servers do this. Alternatively write the whole message in one `send()` (use buffered writers / `writev`).

**Related:** `TCP_CORK` (Linux) — explicitly hold data until uncorked, useful for sendfile + headers. `TCP_QUICKACK` — disable delayed ACK temporarily.

---

## 8. Keepalives and Timeouts

### TCP keepalive
- Sends probes on an idle connection to detect a dead peer.
- Linux defaults: idle **7200 s (2 hours)**, then 9 probes every 75 s → ~2h11m to detect death. **Far too slow for services.**
- Tune per socket: `TCP_KEEPIDLE`, `TCP_KEEPINTVL`, `TCP_KEEPCNT` (e.g., 30 s / 10 s / 3).

### Why idle connections die silently
Middleboxes (NAT gateways, firewalls, load balancers) drop idle flow state:
| Middlebox | Typical idle timeout |
|---|---|
| AWS NAT Gateway | 350 s |
| AWS NLB | 350 s (TCP) |
| AWS ALB | 60 s (configurable) |
| Azure Load Balancer | 4 min default (4–30 configurable) |
| Corporate firewalls | Often 5–60 min |

After the timeout, the next packet hits nothing → RST or black hole.

**Design rule:** keepalive interval (TCP or app-level heartbeat) < smallest idle timeout on the path. Also set **client pool idle timeout < server/LB idle timeout** to avoid reusing a connection the other side just closed (common source of sporadic `connection reset by peer` errors).

### Application-level heartbeats
TCP keepalive only proves the peer *kernel* is alive. For WebSockets, gRPC streams, MQTT, and DB connections, use protocol-level pings (WebSocket ping/pong, gRPC keepalive, HTTP/2 PING) to verify the *application*.

### Timeouts to always set
| Timeout | Typical in-DC value |
|---|---|
| Connect timeout | 100 ms – 3 s |
| Read/response timeout | Based on p99.9 of the dependency + margin |
| Idle (pool) timeout | Below LB/NAT idle timeout |
| Overall request deadline | Propagated across services (gRPC deadlines) |

> `TCP_USER_TIMEOUT` (Linux): maximum time transmitted data may stay unacknowledged before the connection is forcibly closed — detects dead peers during active sends faster than default retransmission (~15 min with `tcp_retries2=15`).

---

## 9. Head-of-Line (HOL) Blocking

TCP delivers bytes **strictly in order**. If segment 5 is lost, segments 6–20 sit in the kernel buffer until 5 is retransmitted, even if they belong to unrelated requests.

| Protocol | HOL blocking at app layer | HOL blocking at transport |
|---|---|---|
| HTTP/1.1 (no pipelining) | One request per connection at a time | Yes |
| HTTP/2 over TCP | Solved (multiplexed streams) | **Yes — one lost packet stalls all streams** |
| HTTP/3 over QUIC (UDP) | Solved | **Solved — streams independent** |

On lossy networks (mobile), HTTP/2's single connection can perform *worse* than HTTP/1.1's six parallel connections. This was a key motivation for QUIC.

---

## 10. Connection Management at Scale

### 10.1 Connection pooling
- Opening a connection = 1 RTT (TCP) + 1 RTT (TLS 1.3) or 2 RTT (TLS 1.2) + slow start + CPU for crypto.
- **Pools** amortize this. Size by Little's Law: `pool size ≈ throughput × avg latency` (e.g., 1000 req/s × 20 ms = 20 connections), plus headroom.
- Pitfalls: stale connections after LB idle timeout; pool too large overwhelming databases (each Postgres connection is a process → use PgBouncer); unequal load when a pool pins to a few backends.

### 10.2 The C10K → C10M problem
Handling many concurrent connections:
- One thread per connection doesn't scale (memory for stacks, context switches).
- Use **event-driven I/O**: `epoll` (Linux), `kqueue` (BSD/macOS), IOCP (Windows), `io_uring` (modern Linux). Frameworks: Netty, NGINX, Node.js, Go netpoller, ASP.NET Core Kestrel, Java virtual threads (Loom).
- Per-connection memory = socket buffers (KBs to MBs) + app state → budget it: 1M idle WebSockets × ~10 KB = ~10 GB.

### 10.3 Limits to tune for high connection counts
| Limit | Setting |
|---|---|
| File descriptors | `ulimit -n`, `fs.file-max`, `fs.nr_open` |
| Accept queue | `net.core.somaxconn`, `listen()` backlog |
| SYN backlog | `net.ipv4.tcp_max_syn_backlog` |
| Ephemeral ports (clients/proxies) | `net.ipv4.ip_local_port_range` |
| Memory | `net.ipv4.tcp_mem`, `tcp_rmem`, `tcp_wmem` |
| Conntrack table (if NAT/iptables) | `net.netfilter.nf_conntrack_max` |

### 10.4 Scaling the accept path
- **`SO_REUSEPORT`:** multiple processes/threads bind the same port; kernel load-balances incoming connections across them → no single accept bottleneck (used by NGINX, Envoy).
- `SO_REUSEADDR`: allows binding a port with connections in TIME_WAIT (needed for quick server restarts).

### 10.5 Graceful shutdown / zero-downtime deploys
1. Stop accepting new connections (deregister from LB / fail readiness probe).
2. Wait for LB **deregistration delay / connection draining** (AWS default 300 s; tune lower).
3. Finish in-flight requests; for HTTP/1.1 send `Connection: close`, for HTTP/2 send **GOAWAY**.
4. Close idle keep-alive connections.
5. Exit.
Long-lived connections (WebSockets) need app-level "reconnect" signals and clients with **jittered reconnect backoff** to avoid a thundering herd onto remaining nodes.

### 10.6 Load balancing long-lived connections
- L4 LBs balance **connections**, not requests. With long-lived HTTP/2 or gRPC connections, a new backend gets no traffic until clients reconnect → imbalance.
- Fixes: L7 (request-level) balancing (Envoy, service mesh), client-side load balancing (gRPC with lookaside / xDS), **max connection age** (server forces periodic reconnects, e.g., gRPC `MaxConnectionAge`).

---

## 11. TCP Performance Optimizations

| Technique | What it saves |
|---|---|
| **Connection reuse / keep-alive** | Handshakes + slow start |
| **HTTP/2 multiplexing** | Fewer connections, warm cwnd |
| **TLS 1.3** | 1 RTT handshake (vs 2 in TLS 1.2); 0-RTT resumption (replay risk — only for idempotent requests) |
| **TLS session resumption** | Avoids full key exchange |
| **TCP Fast Open (TFO)** | Data in SYN on repeat connections (limited deployment; middlebox issues) |
| **Edge termination (CDN)** | Handshakes happen over short RTT to a nearby PoP; PoP → origin uses warm, long-lived connections |
| **Increase initial cwnd** | Faster first bytes (IW10 is standard) |
| **BBR** | Better throughput on long/lossy paths |
| **Large buffers + window scaling** | Fill high-BDP links |
| **`TCP_NODELAY`** | Removes Nagle stalls for RPC |
| **Jumbo frames (9000 MTU) in DC** | Fewer packets, less CPU per byte |
| **Offloads: TSO/GSO/GRO, kernel bypass (DPDK), RDMA** | CPU efficiency at very high throughput |
| **`sendfile` / zero-copy** | Avoid user-space copies for static file serving |

### Latency budget example (new HTTPS connection, Mumbai user → US-East origin, RTT 200 ms)
```
DNS lookup                ~ 0–200 ms (cached → 0)
TCP handshake             1 RTT = 200 ms
TLS 1.3 handshake         1 RTT = 200 ms
HTTP request/response     1 RTT = 200 ms (+ server time)
Slow start for 100 KB     +2–3 RTT = 400–600 ms
─────────────────────────────────────────────
≈ 1.0–1.4 s before the full response arrives
```
With a CDN PoP in Mumbai (RTT ~10 ms) and a warm PoP→origin connection: handshakes cost ~20 ms, and only the origin fetch pays the long-haul RTT. **This is why CDNs speed up even dynamic, uncacheable content.**

---

## 12. Failure Modes & Debugging

| Symptom | Likely cause |
|---|---|
| `Connection refused` | RST from host: nothing listening on that port (or firewall REJECT) |
| Connect timeout | SYN dropped: firewall/security group DROP, host down, routing, full SYN/accept queue |
| `Connection reset by peer` | Peer/LB sent RST: idle timeout killed connection, app crashed, closed with unread data, reused stale pooled connection |
| `Broken pipe` (EPIPE) | Writing to a connection the peer already closed |
| Many `TIME_WAIT` on client | Short-lived outbound connections → reuse connections |
| Many `CLOSE_WAIT` | App not closing sockets (leak) |
| Many `SYN_RECV` | SYN flood or clients not completing handshake |
| `EADDRNOTAVAIL` | Ephemeral port exhaustion |
| `Too many open files` | FD limit; possibly a socket leak |
| Requests stall exactly ~40 ms / 200 ms | Nagle + delayed ACK |
| Large transfers hang, small work | MTU / PMTUD black hole |
| Throughput far below link speed on long links | Small windows (BDP), packet loss with CUBIC → BBR, tune buffers |
| Spiky p99 latency | Retransmissions (RTO), GC pauses, queueing; check `netstat -s` retransmit counters |

### Tools
| Tool | Use |
|---|---|
| `ss -tanp` / `ss -s` | Socket states and counts |
| `ss -ti` | Per-connection cwnd, rtt, retransmits, congestion algorithm |
| `netstat -s` / `nstat` | Retransmits, listen overflows, resets |
| `tcpdump -i any port 443` | Capture; analyze in Wireshark (look for retransmissions, dup ACKs, zero windows, RSTs) |
| `iperf3` | Measure achievable throughput |
| `curl -w "%{time_connect} %{time_appconnect} %{time_starttransfer}"` | Break down connect / TLS / TTFB |
| `sysctl -a | grep tcp` | Kernel TCP settings |
| eBPF tools (`tcpretrans`, `tcplife`, `tcpconnect`) | Low-overhead production tracing |

---

## 13. TCP vs UDP vs QUIC

| Aspect | TCP | UDP | QUIC (over UDP) |
|---|---|---|---|
| Connection | Yes (handshake) | No | Yes |
| Reliability | Yes | No | Yes (per stream) |
| Ordering | Strict, whole connection | None | Per stream |
| HOL blocking | Yes | N/A | No (between streams) |
| Encryption | Separate (TLS) | None | Built-in (TLS 1.3), mandatory |
| Handshake cost | 1 RTT + TLS 1 RTT | 0 | 1 RTT combined; 0-RTT resumption |
| Congestion control | Kernel | App's responsibility | User-space, pluggable (CUBIC/BBR) |
| Connection migration (Wi-Fi → 4G) | No (4-tuple changes = new connection) | N/A | Yes (connection IDs) |
| Header overhead | 20–60 B | 8 B | ~20+ B, encrypted |
| Middlebox ossification | High | Low | Low (encrypted, hard to interfere) |
| CPU cost | Low (kernel, offloads) | Lowest | Higher (user-space crypto, fewer offloads) |
| Used by | HTTP/1.1, HTTP/2, DBs, gRPC, SSH, Kafka | DNS, VoIP, video calls, games, metrics (StatsD) | HTTP/3, Google, YouTube, Meta, Cloudflare |

### When to choose what
- **TCP:** default for most service-to-service traffic, databases, message brokers, anything needing reliability with mature tooling.
- **UDP:** real-time media/gaming where late data is useless (drop rather than retransmit), DNS, telemetry where loss is acceptable, or when building your own protocol (QUIC, WebRTC).
- **QUIC / HTTP/3:** user-facing traffic over mobile/lossy networks, connection migration, faster handshakes.

---

## 14. TCP in System Design Interviews: Where It Shows Up

1. **Chat / notification system (WebSockets, long-lived TCP)**
   - Millions of concurrent connections → event-driven servers, FD/memory budgeting, `SO_REUSEPORT`.
   - Heartbeats below LB/NAT idle timeouts; detect dead clients quickly.
   - Deploys: drain + jittered reconnects to avoid thundering herd.
   - L4 LB with connection-aware routing, or a gateway layer that maps user → connection server (stored in Redis).

2. **Microservices / RPC**
   - gRPC over HTTP/2: persistent connections, `TCP_NODELAY`, deadlines, client-side load balancing or `MaxConnectionAge` to rebalance.
   - Connection pools sized by Little's Law; timeouts on every hop; retries with backoff + jitter + idempotency keys.

3. **Video streaming / large downloads**
   - Throughput bounded by window/RTT → CDNs, BBR, parallel range requests (chunked segments in HLS/DASH).

4. **Cross-region replication (DBs, Kafka MirrorMaker, S3 replication)**
   - High BDP → large buffers, BBR, multiple parallel connections, compression, batching.

5. **API gateway / reverse proxy**
   - Terminate TCP + TLS at the edge; maintain warm connection pools to upstreams; watch ephemeral ports on the proxy (proxy is a client to every upstream).

6. **Payments / exactly-once processing**
   - TCP ACK ≠ processed. A timeout after sending means *unknown* outcome → idempotency keys + reconciliation.

### Phrases to have ready
- "TCP is a byte stream, so we need explicit message framing."
- "A TCP ACK only means the peer's kernel received it — we still need application-level acknowledgments and idempotency."
- "Connection reuse avoids handshake RTTs and keeps the congestion window warm."
- "Per-connection throughput is capped at window / RTT, so for long-haul transfers we need large windows or parallel streams."
- "HTTP/2 removes HOL blocking at the HTTP layer but not at the TCP layer; HTTP/3 over QUIC fixes that."
- "Keepalive intervals must be shorter than the smallest idle timeout on the path."

---

## 15. Practice Questions (with short answers)

**Q1. Why does the handshake need three messages, not two?**
Both sides must exchange and acknowledge their ISNs; the third message confirms the client received the server's ISN and protects against old duplicate SYNs creating half-open phantom connections.

**Q2. Your API gateway throws "Cannot assign requested address" under load. Cause and fix?**
Ephemeral port exhaustion toward an upstream — many short-lived connections sitting in TIME_WAIT. Fix: upstream keep-alive / connection pooling, `tcp_tw_reuse`, wider port range, more upstream IPs.

**Q3. A server shows 50,000 sockets in CLOSE_WAIT. What's wrong?**
Peers closed their side but the application never called `close()` — a socket/connection leak in the app code.

**Q4. Every request to a small internal service takes ~40 ms extra. Why?**
Nagle's algorithm interacting with delayed ACKs when a request is written in multiple small writes. Set `TCP_NODELAY` or write the request in a single buffer.

**Q5. You transfer files from Mumbai to Virginia (200 ms RTT) over a 10 Gbps link and get 50 Mbps. Why?**
Throughput ≈ window / RTT. 50 Mbps × 0.2 s ≈ 1.25 MB window. Need BDP = 10 Gbps × 0.2 s = 250 MB. Increase socket buffers / enable window scaling, use BBR (loss tolerant), parallel streams.

**Q6. After a deployment, new pods get almost no traffic from a gRPC client. Why?**
gRPC uses long-lived HTTP/2 connections; an L4 balancer distributes connections, not requests. Use L7/client-side load balancing or set `MaxConnectionAge` so clients reconnect periodically.

**Q7. Users on mobile get worse performance with HTTP/2 than HTTP/1.1. Why?**
HTTP/2 multiplexes everything over one TCP connection; packet loss stalls all streams (TCP HOL blocking) and halves a single cwnd. HTTP/1.1 used ~6 connections with independent windows. HTTP/3/QUIC solves this.

**Q8. Clients intermittently see "connection reset by peer" on the first request after an idle period. Why?**
The pooled connection was idle longer than the LB/server idle timeout; the far side closed it. Set the client pool idle timeout lower than the server/LB timeout, enable keepalives, and retry idempotent requests on stale-connection errors.

**Q9. How does TCP know a packet was lost?**
Either 3 duplicate ACKs (fast retransmit), SACK/RACK time-based detection, or the retransmission timer (RTO) expiring.

**Q10. Why is TCP slow start relevant to web performance?**
New connections start at ~10 segments (~14 KB) and double per RTT. A 100 KB response needs several round trips on a fresh connection. Reuse connections, keep critical first-response data under ~14 KB, and terminate near users with a CDN.

**Q11. How would you detect a client that disappeared without closing (e.g., phone lost signal)?**
No FIN/RST arrives, so the server sees nothing. Use app-level heartbeats (e.g., ping every 30 s, drop after 2–3 missed) or tuned TCP keepalive / `TCP_USER_TIMEOUT`.

**Q12. Does a successful `send()` mean the server received the data?**
No. It means the data was copied into the local kernel send buffer. Even a TCP ACK only means the peer kernel received it. Only an application-level response confirms processing.

---

## 16. One-Page Cheat Sheet

```
TCP = reliable, ordered, byte stream, full duplex, flow + congestion controlled
No message boundaries → frame your messages
Connection = 4-tuple (src IP, src port, dst IP, dst port)
Open: SYN → SYN/ACK → ACK (1 RTT). Close: FIN/ACK each direction
TIME_WAIT: active closer, 60 s on Linux → port exhaustion on chatty clients → reuse connections
CLOSE_WAIT pile-up = app forgot to close()
SYN queue + accept queue (somaxconn) → overflows drop connections; SYN cookies vs floods
Loss detection: 3 dup ACKs, SACK/RACK, RTO (min 200 ms, exponential backoff)
Flow control: rwnd (receiver). Congestion control: cwnd (network). In-flight ≤ min(rwnd, cwnd)
Throughput ≤ window / RTT. BDP = bandwidth × RTT. Need window scaling for > 64 KB
Slow start: IW10 (~14 KB), doubles per RTT; AIMD afterwards
CUBIC = Linux default (loss-based). BBR = model-based, great on long/lossy paths. DCTCP in DCs
Nagle + delayed ACK = 40/200 ms stalls → TCP_NODELAY for RPC
Default keepalive = 2 hours → tune or use app heartbeats < LB/NAT idle timeout
Pool idle timeout < server/LB idle timeout
HTTP/2 fixes app HOL, not TCP HOL; QUIC fixes both + 1-RTT/0-RTT + migration
L4 LB balances connections, not requests → long-lived gRPC needs L7/client LB or MaxConnectionAge
Always set connect + read timeouts and deadlines; ACK ≠ processed → idempotency
```

---

### Suggested next topics (in order)
1. UDP and QUIC / HTTP/3
2. TLS (handshake, certificates, mTLS)
3. HTTP/1.1 vs HTTP/2 vs HTTP/3
4. DNS in depth
5. Load balancers & proxies (L4 vs L7, Envoy, service mesh)
