# Internet Protocol (IP): System Design Notes

> Goal: understand IP well enough to reason about addressing, routing, latency, failure modes and cloud network design in a system design interview.
>
> Progression: **Fundamentals → IPv4 → Addressing & Subnetting → Routing → Supporting Protocols → IPv6 → Delivery Models → Cloud/K8s Networking → Design Patterns → Interview Q&A**

---

## 1. Where IP Sits in the Stack

| OSI Layer | TCP/IP Layer | Examples | Unit |
|---|---|---|---|
| 7 Application | Application | HTTP, gRPC, DNS, TLS* | Message |
| 4 Transport | Transport | TCP, UDP, QUIC | Segment / Datagram |
| **3 Network** | **Internet** | **IPv4, IPv6, ICMP** | **Packet** |
| 2 Data Link | Link | Ethernet, Wi-Fi, ARP | Frame |
| 1 Physical | Link | Fiber, copper, radio | Bits |

*TLS sits between transport and application in practice.

### What IP does
- **Addressing**: every interface gets a logical address.
- **Routing / forwarding**: moves packets hop by hop toward the destination.
- **Fragmentation** (IPv4): splits packets that exceed a link's MTU.

### What IP does NOT do
IP is **best-effort, connectionless, stateless**:
- No delivery guarantee (packets can be dropped)
- No ordering (packets can arrive out of order)
- No duplicate protection
- No flow or congestion control

These gaps are filled by **TCP** (or QUIC, or the application itself). Key interview point: *reliability is an end-to-end concern, not a network concern* (the end-to-end principle).

### Encapsulation
```
[ Ethernet hdr | IP hdr | TCP hdr | HTTP payload | Ethernet FCS ]
                 ^ changes? No (except TTL/checksum/NAT)
  ^ rewritten at every hop (MAC addresses change per hop)
```
- **MAC addresses** change at every L3 hop.
- **IP addresses** stay the same end-to-end (unless NAT rewrites them).

---

## 2. IPv4 Packet Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------+-------+---------------+-------------------------------+
|Version|  IHL  |   DSCP/ECN    |          Total Length         |
+-------+-------+---------------+-----+-------------------------+
|         Identification        |Flags|     Fragment Offset     |
+---------------+---------------+-----+-------------------------+
|      TTL      |    Protocol   |        Header Checksum        |
+---------------+---------------+-------------------------------+
|                       Source Address                          |
+---------------------------------------------------------------+
|                    Destination Address                        |
+---------------------------------------------------------------+
|                    Options (if IHL > 5)                       |
+---------------------------------------------------------------+
```

| Field | Size | Why it matters |
|---|---|---|
| Version | 4 bits | 4 for IPv4 |
| IHL | 4 bits | Header length in 32-bit words (min 5 = 20 bytes) |
| DSCP / ECN | 8 bits | QoS marking; ECN signals congestion without drops |
| Total Length | 16 bits | Max packet = 65,535 bytes |
| Identification, Flags, Offset | 32 bits | Fragmentation & reassembly; **DF** (Don't Fragment) flag |
| TTL | 8 bits | Decremented per hop; at 0 → dropped + ICMP "Time Exceeded". Prevents routing loops; powers `traceroute` |
| Protocol | 8 bits | 6 = TCP, 17 = UDP, 1 = ICMP, 50 = ESP |
| Header Checksum | 16 bits | Header only; recomputed every hop (TTL changes) |
| Source / Destination | 32 bits each | The addresses |

**Overhead to remember:** IPv4 header = 20 bytes min, TCP = 20 bytes min → 40 bytes per packet. Relevant when estimating bandwidth for tiny messages (e.g., IoT telemetry, chat heartbeats).

---

## 3. IPv4 Addressing

### Basics
- 32 bits → ~4.3 billion addresses, written as dotted decimal: `192.168.10.25`
- Split into **network prefix** + **host part**, defined by a mask.

### CIDR (Classless Inter-Domain Routing)
Notation `a.b.c.d/n` — first `n` bits are the network.

| CIDR | Mask | Total addresses | Usable hosts (traditional) |
|---|---|---|---|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 4,096 | 4,094 |
| /24 | 255.255.255.0 | 256 | 254 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 (point-to-point links) |
| /31 | — | 2 | 2 (RFC 3021 point-to-point) |
| /32 | 255.255.255.255 | 1 | Single host route |

Formula: addresses = `2^(32 − n)`.

> **Cloud gotcha:** AWS reserves **5** addresses per subnet (network, VPC router, DNS, future use, broadcast). Azure also reserves 5. So a /24 gives 251 usable IPs in AWS/Azure, and a /28 gives just 11.

### Worked subnetting example
`10.0.0.0/16` → split into /20s for 16 subnets:
```
10.0.0.0/20    10.0.0.0  – 10.0.15.255
10.0.16.0/20   10.0.16.0 – 10.0.31.255
10.0.32.0/20   ...
...
10.0.240.0/20  10.0.240.0 – 10.0.255.255
```
Quick mental trick: in a /20, the third octet increments in blocks of `2^(24−20) = 16`.

### Special address ranges (memorize)

| Range | Purpose |
|---|---|
| `10.0.0.0/8` | Private (RFC 1918) |
| `172.16.0.0/12` | Private (172.16 – 172.31) |
| `192.168.0.0/16` | Private |
| `100.64.0.0/10` | Carrier-grade NAT (CGNAT) shared space |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local (APIPA); also cloud metadata `169.254.169.254` |
| `0.0.0.0/0` | Default route / "any" |
| `224.0.0.0/4` | Multicast |
| `255.255.255.255` | Limited broadcast |

> **Security note:** `169.254.169.254` is the cloud instance metadata endpoint — the classic SSRF target. Mention IMDSv2 / blocking it when designing services that fetch user-supplied URLs.

### Historical classes (only know they existed)
Class A (/8), B (/16), C (/24) — replaced by CIDR in 1993 because they wasted address space.

---

## 4. NAT (Network Address Translation)

Created to cope with IPv4 exhaustion. Rewrites IP (and usually port) on packets crossing a boundary.

| Type | Description | Example |
|---|---|---|
| SNAT / PAT (NAT overload) | Many private hosts share one public IP, distinguished by source port | Home router, AWS NAT Gateway |
| DNAT | Rewrites destination — exposes an internal service | Port forwarding, load balancers |
| 1:1 NAT | Fixed private ↔ public mapping | AWS Elastic IP on an instance |
| CGNAT | ISP-level NAT on top of home NAT | Mobile networks |

### How PAT works
```
Private 10.0.1.5:51000  ──►  NAT  ──►  Public 203.0.113.7:40001  ──► Server
Private 10.0.1.6:51000  ──►  NAT  ──►  Public 203.0.113.7:40002  ──► Server
          (NAT keeps a translation table: private ip:port ↔ public port)
```

### System design implications
- **Port exhaustion:** one public IP has ~64K ports per destination (IP, port, protocol). High-fan-out services (crawlers, services calling one third-party API heavily) can exhaust NAT ports → add more NAT IPs or use connection pooling / keep-alive.
- **Stateful:** NAT tables have idle timeouts (AWS NAT GW: 350 s). Long-lived idle TCP connections silently die → use TCP keepalives or app-level heartbeats (WebSockets, gRPC keepalive).
- **Breaks peer-to-peer:** inbound connections can't reach NATed hosts → need STUN/TURN/ICE (WebRTC), or relay servers.
- **Loss of client IP:** behind proxies/NAT the server sees the NAT IP → use `X-Forwarded-For` or **PROXY protocol**.
- **Cost:** cloud NAT gateways charge per GB — routing S3/DynamoDB traffic through VPC endpoints instead avoids NAT charges.

---

## 5. Routing and Forwarding

### Key concepts
- **Routing** (control plane): building the routing table — who knows how to reach what.
- **Forwarding** (data plane): looking up each packet's destination and sending it out the right interface.
- **Longest Prefix Match (LPM):** the most specific route wins.

```
Routing table:
  0.0.0.0/0      → ISP gateway        (default)
  10.0.0.0/16    → VPC local
  10.0.5.0/24    → VPN tunnel

Packet to 10.0.5.9 → matches /0, /16, /24 → /24 wins → VPN tunnel
```

### Hop-by-hop forwarding
Each router only decides the **next hop**. No router knows the full path. This is why IP scales globally.

### Routing protocol families

| Category | Protocol | Type | Where used |
|---|---|---|---|
| IGP (inside an org) | OSPF | Link-state (Dijkstra) | Enterprise / DC networks |
| IGP | IS-IS | Link-state | Large ISPs, some DCs |
| IGP | RIP | Distance-vector (hop count) | Legacy |
| EGP (between orgs) | **BGP** | Path-vector | The Internet; also inside modern DCs |

### BGP — the protocol of the Internet
- Internet = ~75K+ **Autonomous Systems (AS)**, each with an ASN (e.g., Google AS15169, Cloudflare AS13335).
- ASes advertise which prefixes they can reach, with the AS path.
- Route selection is **policy-driven** (business relationships, local preference, AS-path length), not shortest-latency.
- **Convergence is slow** (seconds to minutes).

#### BGP failure stories (great interview material)
- **Route leaks / hijacks:** an AS announces prefixes it doesn't own → traffic misrouted (e.g., the 2008 Pakistan Telecom / YouTube incident). Mitigation: **RPKI** (route origin validation).
- **Facebook outage, Oct 2021:** a config change withdrew BGP routes to Facebook's DNS servers → the whole company dropped off the Internet, including internal tools. Lesson: don't make your recovery tooling depend on the system that failed; avoid single control planes.

### Data center routing
Modern DCs use **Clos / leaf-spine** topologies with **BGP + ECMP** (Equal-Cost Multi-Path):
- Multiple equal paths between any two racks.
- **ECMP** hashes on the 5-tuple (src IP, dst IP, src port, dst port, protocol) → a single flow stays on one path (no reordering), different flows spread out.
- Implication: one giant flow (elephant flow) can't use more than one path's bandwidth → parallelize transfers across multiple connections.

---

## 6. MTU, Fragmentation and Path MTU Discovery

- **MTU:** max packet size a link carries. Ethernet = **1500 bytes**. Jumbo frames = 9000 (inside DCs; AWS supports 9001 within a VPC).
- **MSS** (TCP Maximum Segment Size) = MTU − IP header − TCP header = 1500 − 20 − 20 = **1460 bytes**.

### Fragmentation (IPv4)
- Router splits a too-large packet; destination reassembles.
- **Bad for performance and reliability:** losing one fragment loses the whole packet; reassembly costs CPU/memory; firewalls often drop fragments; fragments lack port info (breaks ECMP/load balancers).
- IPv6 routers **never** fragment — only the source can.

### Path MTU Discovery (PMTUD)
1. Sender sets DF flag.
2. Router with smaller MTU drops the packet and sends ICMP "Fragmentation Needed" with its MTU.
3. Sender reduces packet size.

**Classic production bug — PMTUD black hole:** a firewall blocks all ICMP → sender never learns → large packets silently vanish. Symptoms: SSH connects, but large responses / TLS handshakes hang. Fix: allow ICMP type 3 code 4 (IPv4) / ICMPv6 type 2; use **MSS clamping** on VPN/tunnel endpoints.

### Tunnel overhead
VPNs, VXLAN, GRE, IPsec all add headers → effective MTU drops (VXLAN adds ~50 bytes; AWS VPN effective MTU ~1400 or less). Always consider this in hybrid-cloud or overlay network designs.

---

## 7. Supporting Protocols

### ICMP
Control and error messages for IP.
| Message | Use |
|---|---|
| Echo Request/Reply | `ping` |
| Time Exceeded | `traceroute` (sends packets with TTL 1, 2, 3…) |
| Destination Unreachable | Host/port/network unreachable; Fragmentation Needed |
| Redirect | Better next hop exists |

> Don't block all ICMP — it breaks PMTUD and diagnostics. Rate-limit instead.

### ARP (IPv4) / NDP (IPv6)
Maps IP → MAC on the local network.
```
Who has 10.0.1.1? Tell 10.0.1.5     (broadcast)
10.0.1.1 is at aa:bb:cc:dd:ee:ff    (unicast reply)
```
- Risk: ARP spoofing (man-in-the-middle on a LAN).
- Cloud VPCs don't use real ARP broadcasts — the hypervisor/virtual switch answers.
- **Gratuitous ARP** is used for fast failover of a virtual IP (VIP) between HA nodes (keepalived/VRRP).

### DHCP
Automatic IP assignment: **DORA** — Discover → Offer → Request → Acknowledge. Gives IP, mask, gateway, DNS, lease time.

### DNS (the bridge from names to IPs)
Not part of IP, but inseparable in system design:
- Resolution chain: stub resolver → recursive resolver → root → TLD → authoritative.
- **TTL tradeoff:** low TTL = faster failover but more query load; high TTL = cache-friendly but slow to change.
- Used for: GeoDNS (route by client location), weighted routing (canary/blue-green), health-checked failover (Route 53, Azure Traffic Manager).
- Limitation: clients and resolvers cache beyond TTL → DNS failover is never instant. For fast failover prefer anycast or a load balancer VIP.

---

## 8. IPv6

### Why
IPv4 exhaustion (IANA ran out in 2011; regional registries soon after). NAT was a workaround, not a fix.

### Addressing
- **128 bits** → 3.4 × 10³⁸ addresses.
- Hex groups: `2001:0db8:0000:0000:0000:ff00:0042:8329`
- Compression: drop leading zeros; replace one run of zero groups with `::` → `2001:db8::ff00:42:8329`
- Standard subnet size is **/64** (64-bit network + 64-bit interface ID). A site typically gets a /48 or /56.

| Prefix | Type |
|---|---|
| `::1/128` | Loopback |
| `fe80::/10` | Link-local (always present on every interface) |
| `fc00::/7` (`fd00::/8` in practice) | Unique Local Addresses — private-ish |
| `2000::/3` | Global unicast |
| `ff00::/8` | Multicast |

### Header: simpler, fixed 40 bytes
```
| Version | Traffic Class | Flow Label |
| Payload Length | Next Header | Hop Limit |
| Source Address (128 bits) |
| Destination Address (128 bits) |
```
Changes from IPv4:
- **No header checksum** (link and transport layers already check) → faster forwarding.
- **No router fragmentation**; fragmentation moved to an extension header used by the source only.
- **Extension headers** chained via "Next Header" instead of options.
- **Flow Label** helps ECMP hash flows consistently.
- **No broadcast** — multicast and anycast instead.

### Address configuration
- **SLAAC** (Stateless Address Autoconfiguration): host builds its own address from the router-advertised prefix.
- **DHCPv6**: stateful alternative.
- Privacy extensions randomize interface IDs.

### Transition mechanisms
| Mechanism | Idea |
|---|---|
| **Dual stack** | Run IPv4 and IPv6 side by side (most common) |
| Tunneling (6in4, 6to4) | IPv6 packets inside IPv4 |
| **NAT64 + DNS64** | IPv6-only clients reach IPv4 servers (common on mobile networks) |
| Happy Eyeballs (RFC 8305) | Clients race IPv6 and IPv4 connections, use whichever wins |

### System design relevance
- Kubernetes clusters at scale hit IPv4 pod-IP exhaustion → IPv6 or dual-stack clusters.
- AWS charges for public IPv4 addresses (since Feb 2024) → IPv6 has a cost angle.
- End-to-end addressability without NAT simplifies P2P and IoT — but you still need firewalls (no NAT ≠ no security).

---

## 9. Delivery Models

| Model | Meaning | Example uses |
|---|---|---|
| **Unicast** | One → one | Almost all traffic |
| **Broadcast** | One → all on the subnet (IPv4 only) | ARP, DHCP Discover |
| **Multicast** | One → subscribed group | IPTV, financial market feeds, service discovery (mDNS) — rarely supported across the public Internet or in public clouds |
| **Anycast** | One → **nearest** of many nodes sharing an IP | DNS root servers, CDNs, DDoS protection, Google 8.8.8.8, Cloudflare 1.1.1.1 |

### Anycast deep dive (high-value for system design)
- Same prefix announced via BGP from many locations; routing delivers each client to the "closest" (in BGP terms) site.
- **Benefits:** low latency, automatic failover (withdraw the route at a site → traffic shifts), **DDoS absorption** (attack traffic spreads across all sites).
- **Caveat:** a route change mid-connection can send packets to a different site → breaks TCP state. Works best for short-lived or stateless traffic (DNS/UDP, short HTTP); CDNs add connection-tracking tricks to handle it.
- Examples: AWS Global Accelerator, Cloudflare's network, Google Cloud's global load balancer (single anycast VIP worldwide).

---

## 10. IP in Cloud Networking

### VPC / VNet design
```
VPC 10.0.0.0/16  (region: ap-south-1)
├── AZ-a
│   ├── Public subnet   10.0.0.0/20   → route 0.0.0.0/0 → Internet Gateway
│   ├── Private subnet  10.0.16.0/20  → route 0.0.0.0/0 → NAT Gateway
│   └── Data subnet     10.0.32.0/20  → no internet route
├── AZ-b
│   ├── Public   10.0.48.0/20
│   ├── Private  10.0.64.0/20
│   └── Data     10.0.80.0/20
└── (leave space unallocated for growth)
```

### Design rules
1. **Plan CIDRs globally from day one.** Overlapping ranges make VPC peering, Transit Gateway and on-prem VPN impossible without NAT hacks. Keep an IPAM (IP address management) registry.
2. **Size for growth** — subnets can't easily be resized. Pods/containers consume IPs fast (EKS with VPC CNI gives every pod a VPC IP).
3. **Tier subnets by exposure**: public (LBs, bastions), private (app), isolated (DB).
4. **Spread across AZs** for availability.
5. **Use private endpoints** (AWS PrivateLink / Azure Private Link) to reach managed services without traversing the Internet or NAT.

### Connectivity options
| Need | Option |
|---|---|
| VPC ↔ VPC (few) | VPC Peering (non-transitive) |
| VPC ↔ many VPCs / on-prem | Transit Gateway / Azure Virtual WAN (hub-and-spoke) |
| Expose one service privately to another account | PrivateLink (no CIDR overlap concerns) |
| On-prem ↔ cloud | Site-to-site VPN (IPsec, over Internet) or Direct Connect / ExpressRoute (dedicated) |

### Security layers
- **Security Groups:** stateful, per-instance/ENI, allow rules only.
- **NACLs:** stateless, per-subnet, allow and deny rules (must allow return traffic / ephemeral ports 1024–65535).
- IP allow-listing is weak identity — prefer mTLS / workload identity (zero trust) for service-to-service auth.

---

## 11. IP in Kubernetes

| Concept | IP behavior |
|---|---|
| **Pod IP** | Each pod gets its own IP; all pods can reach each other without NAT (the K8s network model) |
| **Service ClusterIP** | Virtual IP, implemented by kube-proxy (iptables/IPVS) or eBPF (Cilium) as DNAT to pod IPs |
| **NodePort / LoadBalancer** | Expose services outside the cluster |
| **CNI plugin** | Decides how pod IPs work: overlay (Flannel VXLAN, Calico IP-in-IP) vs native VPC routing (AWS VPC CNI, Azure CNI) |
| **NetworkPolicy** | L3/L4 firewall rules by pod labels / namespaces / CIDRs |

Gotchas:
- **Pod CIDR, Service CIDR and VPC CIDR must not overlap** with each other or with peered networks.
- Overlay networks reduce MTU (VXLAN −50 bytes) → misconfigured MTU causes mysterious hangs.
- `externalTrafficPolicy: Local` preserves client source IP but can unbalance load; `Cluster` balances evenly but SNATs the client IP away.
- Pod IPs are ephemeral — never hardcode; use Services/DNS.

---

## 12. Load Balancing and IP

| Layer | Operates on | Examples | Notes |
|---|---|---|---|
| **L4** | IP + port (5-tuple) | AWS NLB, Azure LB, IPVS, Maglev | Very fast, millions of conn/s, can preserve client IP, no HTTP awareness |
| **L7** | HTTP headers, path, cookies | AWS ALB, Envoy, NGINX, Azure App Gateway | TLS termination, routing by path/host, retries; client IP via `X-Forwarded-For` |

### Techniques
- **VIP (Virtual IP):** clients hit one IP; the LB distributes.
- **Consistent hashing on the 5-tuple** (Google Maglev) → flows stick to a backend even as LB nodes change.
- **Direct Server Return (DSR):** request goes via LB, response goes directly server → client. Huge win when responses are much larger than requests (video streaming).
- **Source IP preservation:** PROXY protocol (L4) or `X-Forwarded-For` / `Forwarded` headers (L7). Needed for rate limiting, geo-logic, audit logs.

---

## 13. Latency and Performance Numbers

| Item | Approximate value |
|---|---|
| Speed of light in fiber | ~200,000 km/s (~5 µs per km) |
| Same-AZ round trip | < 1 ms (often 100–500 µs) |
| Cross-AZ round trip (same region) | ~1–2 ms |
| Mumbai ↔ Singapore | ~55–65 ms RTT |
| Mumbai ↔ Frankfurt | ~110–130 ms RTT |
| Mumbai ↔ US East | ~190–220 ms RTT |
| Transatlantic (NY ↔ London) | ~70–80 ms RTT |

Implications:
- A TCP + TLS 1.3 handshake costs ~2 RTTs before the first byte (1 for TCP, 1 for TLS) → over 200 ms RTT, that's ~400 ms of pure latency. Mitigate with: edge termination (CDN), connection reuse, HTTP/2 multiplexing, **QUIC/HTTP/3** (combines transport + TLS handshake, 0-RTT resumption).
- Physics can't be optimized away → put data/compute closer to users (multi-region, edge, CDNs).

---

## 14. Security at the IP Layer

| Threat | Description | Mitigation |
|---|---|---|
| IP spoofing | Forged source IP | Ingress filtering (BCP 38), uRPF; TCP handshake makes spoofed connections hard |
| Volumetric DDoS | Flood bandwidth (UDP floods, amplification via DNS/NTP/memcached) | Anycast scrubbing (Cloudflare, AWS Shield), rate limiting |
| SYN flood | Exhaust connection state | SYN cookies, LB/proxy absorbs |
| BGP hijack | Steal prefixes | RPKI, monitoring |
| SSRF to internal IPs | App fetches attacker-controlled URL that resolves to `169.254.169.254` or `10.x` | Validate resolved IP (after DNS!), block private ranges, IMDSv2 |
| DNS rebinding | Domain resolves to public then private IP | Re-check IP at connection time |

**IPsec:** IP-layer encryption & authentication (AH, ESP; tunnel vs transport mode). Used for site-to-site VPNs. Most app traffic uses TLS instead. WireGuard is the modern lightweight alternative.

---

## 15. How to Use IP Knowledge in a System Design Interview

You won't be asked "draw the IPv4 header" for a senior/staff role. You'll be expected to make good **networking decisions** while designing. Typical places it shows up:

1. **Global traffic entry** → "GeoDNS or anycast for routing users to the nearest region; anycast for faster failover and DDoS absorption."
2. **Region layout** → "VPC per region with non-overlapping CIDRs, public/private/data subnets across 3 AZs, Transit Gateway hub."
3. **Private service access** → "PrivateLink for cross-account services; VPC endpoints for object storage to avoid NAT cost."
4. **Load balancing** → "L4 NLB in front for raw throughput / static IPs, L7 (Envoy/ALB) for path routing and retries."
5. **Long-lived connections** (chat, WebSockets, gaming) → "NAT/LB idle timeouts → heartbeats every ~30 s; sticky routing by connection; L4 LB for connection-heavy loads."
6. **High outbound fan-out** (webhooks, crawlers) → "Watch NAT port exhaustion; multiple egress IPs; connection pooling; publish egress IPs for customers to allow-list."
7. **Hybrid cloud** (very common in healthcare) → "Direct Connect/ExpressRoute with VPN backup, mind MTU over tunnels, coordinate CIDRs with the hospital's on-prem ranges."
8. **Multi-tenant SaaS** → "Tenant isolation via separate VPCs or PrivateLink; don't rely on IP allow-listing alone."

### Interview phrases to have ready
- "IP is best effort, so reliability, ordering and idempotency are handled at the transport or application layer."
- "Longest prefix match decides the route, so a more specific route can override the default — useful for steering traffic through a firewall or VPN."
- "ECMP hashes per flow, so to use aggregate bandwidth I'd parallelize across connections."
- "DNS failover is bounded by TTL and resolver caching; anycast or LB-level failover reacts faster."

---

## 16. Debugging Toolkit

| Tool | Use |
|---|---|
| `ip addr`, `ip route` | Interfaces & routing table (Linux) |
| `ping` | Reachability, RTT |
| `traceroute` / `mtr` / `tracert` | Path and per-hop latency/loss |
| `ping -M do -s 1472 host` | Test path MTU (1472 + 28 = 1500) |
| `dig`, `nslookup` | DNS resolution |
| `ss -tanp`, `netstat` | Socket states (TIME_WAIT, ESTABLISHED counts) |
| `tcpdump`, Wireshark | Packet capture |
| `curl -v --resolve` | Test a specific IP for a hostname |
| VPC Flow Logs / NSG Flow Logs | Cloud-level accept/reject records |
| `ipcalc` / `sipcalc` | Subnet math |

---

## 17. Practice Questions (with short answers)

**Q1. How many usable IPs does a /26 give in AWS?**
2^6 = 64 total − 5 reserved = **59**.

**Q2. A host in a private subnet can't reach the Internet. Checklist?**
Route table has `0.0.0.0/0 → NAT GW`; NAT GW sits in a public subnet whose route goes to the IGW; NAT has an Elastic IP; security group allows outbound; NACL allows outbound **and** inbound ephemeral ports; DNS resolution works.

**Q3. Why do large HTTPS responses hang while small ones work over a VPN?**
MTU/PMTUD black hole — tunnel overhead lowers MTU, ICMP "Fragmentation Needed" is blocked. Fix: allow ICMP, clamp MSS, or lower interface MTU.

**Q4. Your service makes 100K req/s to one partner API from behind a single NAT IP and starts failing. Why?**
SNAT port exhaustion (~64K ports per destination IP:port), worse with TIME_WAIT. Fix: keep-alive/connection pooling, more NAT IPs, spread across NAT gateways.

**Q5. Anycast vs GeoDNS for global routing?**
Anycast: one IP, BGP picks nearest, fast failover, DDoS spreading, but route flaps can break long TCP sessions. GeoDNS: per-region IPs, fine-grained control, but failover limited by TTL/caching and uses resolver location, not client location (unless EDNS Client Subnet).

**Q6. Why doesn't IPv6 have a header checksum?**
Link layer (Ethernet CRC) and transport layer (TCP/UDP checksums, mandatory for UDP over IPv6) already detect errors; removing it speeds up forwarding because TTL/hop-limit changes no longer require recomputation.

**Q7. Why does a single large file transfer between two DC hosts not use full fabric bandwidth?**
ECMP pins a flow to one path by hashing its 5-tuple. Use multiple parallel streams (different source ports).

**Q8. Two companies merge and both used 10.0.0.0/16. How do you connect them?**
Options: re-IP one side (best long term, painful); NAT between them (works, complicates debugging/logging); PrivateLink-style service exposure for specific services only (no routing needed); IPv6 for new connectivity.

**Q9. How does traceroute work?**
Sends probes with TTL = 1, 2, 3…; each router that decrements TTL to 0 returns ICMP Time Exceeded, revealing itself. Destination answers with Port Unreachable (UDP) or Echo Reply (ICMP).

**Q10. Why might a server log the wrong client IP?**
NAT, proxies or L7 load balancers replace the source IP. Read `X-Forwarded-For` (trust only from known proxies) or enable PROXY protocol on L4 LBs.

---

## 18. One-Page Cheat Sheet

```
IP = best-effort, connectionless, hop-by-hop. Reliability lives above it.
IPv4: 32-bit, 20B header, TTL, fragmentation by routers possible
IPv6: 128-bit, 40B fixed header, no checksum, no router fragmentation, /64 subnets
CIDR: hosts = 2^(32-n); AWS/Azure reserve 5 per subnet
Private: 10/8, 172.16/12, 192.168/16; CGNAT 100.64/10; metadata 169.254.169.254
Routing: longest prefix match; OSPF/IS-IS inside, BGP between ASes
DC: leaf-spine + BGP + ECMP (per-flow hashing)
MTU 1500, MSS 1460; tunnels shrink MTU; don't block ICMP
NAT: port exhaustion, idle timeouts, hides client IP, breaks inbound P2P
Anycast: nearest node, DDoS absorption, fast failover; careful with long TCP
DNS failover bounded by TTL + caching
Plan non-overlapping CIDRs globally; IPAM from day one
K8s: pod CIDR ≠ service CIDR ≠ VPC CIDR; CNI decides overlay vs native
Latency is physics: ~5 µs/km in fiber → go to the edge, reuse connections, QUIC
```

---

### Suggested next topics (in order)
1. TCP (handshake, congestion control, TIME_WAIT, head-of-line blocking)
2. UDP and QUIC / HTTP/3
3. DNS in depth
4. Load balancers & proxies (L4 vs L7, Envoy, service mesh)
5. CDNs and edge networking
