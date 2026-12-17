# Networking for System Design — Notes

> Ordered as a learning path: **model → addressing → local network → routing → transport → application → security → traffic management → end-to-end flow**.
> Each topic has: *What it is*, *How it works*, *How it's used in system design*, and *Interview angle*.
> Topics marked **(added)** were not in the original list but come up often in design discussions.

---

## Table of Contents

**Part 1 — Foundations**
1. [OSI Model (and TCP/IP Model)](#1-osi-model-and-tcpip-model)
2. [Packets & Encapsulation](#2-packets--encapsulation)

**Part 2 — Addressing**
3. [IP Address (IPv4 / IPv6)](#3-ip-address-ipv4--ipv6)
4. [Subnetting & CIDR](#4-subnetting--cidr)
5. [MAC Address](#5-mac-address)
6. [Ports](#6-ports)

**Part 3 — Local Network**
7. [Switch](#7-switch)
8. [ARP](#8-arp)
9. [DHCP](#9-dhcp)
10. [VLAN (added)](#10-vlan-added)

**Part 4 — Getting Between Networks**
11. [Router](#11-router)
12. [Routing Protocols: BGP, Anycast (added)](#12-routing-protocols-bgp-anycast-added)
13. [NAT](#13-nat)
14. [ICMP, Ping, Traceroute (added)](#14-icmp-ping-traceroute-added)
15. [DNS](#15-dns)

**Part 5 — Transport**
16. [TCP](#16-tcp)
17. [UDP](#17-udp)
18. [QUIC (added)](#18-quic-added)

**Part 6 — Application Protocols**
19. [HTTP / HTTPS (1.1, 2, 3)](#19-http--https-11-2-3)
20. [Real-time: Polling, WebSockets, SSE (added)](#20-real-time-polling-websockets-sse-added)
21. [API Styles: REST, gRPC, GraphQL (added)](#21-api-styles-rest-grpc-graphql-added)

**Part 7 — Security**
22. [TLS (and mTLS)](#22-tls-and-mtls)
23. [Firewalls (and Security Groups)](#23-firewalls-and-security-groups)
24. [VPN](#24-vpn)

**Part 8 — Traffic Management**
25. [Proxies (Forward & Reverse)](#25-proxies-forward--reverse)
26. [Load Balancers](#26-load-balancers)
27. [CDN (added)](#27-cdn-added)
28. [API Gateway & Service Mesh (added)](#28-api-gateway--service-mesh-added)

**Part 9 — Putting It Together**
29. [End-to-End: What Happens When You Type a URL](#29-end-to-end-what-happens-when-you-type-a-url)
30. [Cloud Network Reference Architecture (VPC)](#30-cloud-network-reference-architecture-vpc)
31. [Latency Numbers & Performance Levers (added)](#31-latency-numbers--performance-levers-added)

**Part 10 — Design Scenarios (worked examples)**
32. [Scenario 1: Multi-Region Highly Available Web App](#scenario-1-multi-region-highly-available-web-app)
33. [Scenario 2: Real-Time Chat at 10M Concurrent Users](#scenario-2-real-time-chat-at-10m-concurrent-users)
34. [Scenario 3: Hybrid Healthcare Integration (On-Prem HL7 → Cloud FHIR)](#scenario-3-hybrid-healthcare-integration-on-prem-hl7--cloud-fhir)
35. [Scenario 4: Video Streaming Platform](#scenario-4-video-streaming-platform)
36. [Scenario 5: Zero-Trust Microservices on Kubernetes](#scenario-5-zero-trust-microservices-on-kubernetes)
37. [Scenario 6: Troubleshooting Intermittent Outbound Failures](#scenario-6-troubleshooting-intermittent-outbound-failures)

38. [Outro — Cheat Sheet & Interview Checklist](#38-outro--cheat-sheet--interview-checklist)

**Reference:** [Acronym Glossary (Full Forms)](#acronym-glossary-full-forms)

---

## Acronym Glossary (Full Forms)

> Every acronym used in these notes, alphabetically. The layer column shows where it lives in the OSI (Open Systems Interconnection) model, where that applies.

| Acronym | Full form | Layer / Area | One-line meaning |
|---------|-----------|--------------|------------------|
| ACK | Acknowledgement | L4 | TCP flag / message confirming receipt |
| ACM | AWS Certificate Manager | Security | Managed TLS certificates in AWS |
| ACME | Automatic Certificate Management Environment | Security | Protocol for auto-issuing certs (Let's Encrypt) |
| AES-GCM | Advanced Encryption Standard – Galois/Counter Mode | Crypto | Fast authenticated symmetric cipher used in TLS |
| ALB | Application Load Balancer | L7 | AWS's HTTP-aware load balancer |
| API | Application Programming Interface | L7 | Contract for software-to-software calls |
| APIM | API Management | L7 | Azure's API gateway product |
| ARP | Address Resolution Protocol | L2/L3 | Maps IP → MAC on a local network |
| AS / ASN | Autonomous System / Autonomous System Number | L3 | A network (ISP, cloud, company) in BGP routing |
| AWS | Amazon Web Services | Cloud | — |
| AZ | Availability Zone | Cloud | Isolated data center group within a region |
| BBR | Bottleneck Bandwidth and Round-trip propagation time | L4 | Google's TCP congestion-control algorithm |
| BFF | Backend For Frontend | Architecture | API layer tailored to one client type |
| BGP | Border Gateway Protocol | L3 | Routing protocol between networks on the internet |
| CA | Certificate Authority | Security | Trusted entity that signs certificates |
| CAA | Certification Authority Authorization | DNS | Record limiting which CAs can issue for a domain |
| CAM | Content Addressable Memory | L2 | Switch's MAC-to-port lookup table |
| CDN | Content Delivery Network | Edge | Distributed caches close to users |
| CIDR | Classless Inter-Domain Routing | L3 | `10.0.0.0/16` style IP range notation |
| CNAME | Canonical Name | DNS | Alias record pointing to another name |
| CNI | Container Network Interface | Kubernetes | Plugin standard for pod networking |
| CORS | Cross-Origin Resource Sharing | L7 | Browser rules for cross-domain requests |
| CPU | Central Processing Unit | — | — |
| CUBIC | (name, not acronym) | L4 | Default Linux TCP congestion control |
| DASH | Dynamic Adaptive Streaming over HTTP | L7 | Adaptive video streaming format |
| DDoS | Distributed Denial of Service | Security | Flood attack from many sources |
| DHCP | Dynamic Host Configuration Protocol | L7 (config) | Auto-assigns IP, gateway, DNS |
| DKIM | DomainKeys Identified Mail | Email/DNS | Email signing verification |
| DMARC | Domain-based Message Authentication, Reporting and Conformance | Email/DNS | Email policy on top of SPF/DKIM |
| DNAT | Destination Network Address Translation | L3/L4 | Rewrites destination (port forwarding) |
| DNS | Domain Name System | L7 | Names → IP addresses |
| DoH / DoT | DNS over HTTPS / DNS over TLS | L7 | Encrypted DNS |
| DORA | Discover, Offer, Request, Acknowledge | DHCP | The 4 steps of DHCP |
| DR | Disaster Recovery | Architecture | Recovering from regional/site failure |
| ECDHE | Elliptic Curve Diffie-Hellman Ephemeral | Crypto | Key exchange giving forward secrecy |
| EHR | Electronic Health Record | Healthcare | Clinical record system |
| EIP | Elastic IP | Cloud | Static public IPv4 in AWS |
| ENI | Elastic Network Interface | Cloud | Virtual NIC in AWS |
| ETag | Entity Tag | L7 | HTTP version identifier for caching |
| FCS | Frame Check Sequence | L2 | Ethernet frame checksum |
| FHIR | Fast Healthcare Interoperability Resources | Healthcare | HL7's REST-based healthcare API standard |
| FIN | Finish | L4 | TCP flag to close a connection |
| GCP | Google Cloud Platform | Cloud | — |
| gRPC | gRPC Remote Procedure Calls (originally Google RPC) | L7 | HTTP/2 + Protobuf RPC framework |
| HA | High Availability | Architecture | Survives component failures |
| HIPAA | Health Insurance Portability and Accountability Act | Compliance | US health data protection law |
| HL7 | Health Level Seven | Healthcare | Healthcare messaging standards (v2, FHIR) |
| HLS | HTTP Live Streaming | L7 | Apple's adaptive streaming format |
| HOL | Head-of-Line (blocking) | L4/L7 | One stalled item blocks the ones behind it |
| HPACK / QPACK | HTTP/2 / HTTP/3 header compression | L7 | Header compression schemes |
| HSTS | HTTP Strict Transport Security | L7 | Forces browsers to use HTTPS |
| HTTP / HTTPS | Hypertext Transfer Protocol / HTTP Secure | L7 | Web protocol / over TLS |
| ICE | Interactive Connectivity Establishment | NAT traversal | Finds a working P2P path (WebRTC) |
| ICMP | Internet Control Message Protocol | L3 | Errors & diagnostics (ping, traceroute) |
| IDS / IPS | Intrusion Detection / Prevention System | Security | Detects / blocks malicious traffic |
| IKE | Internet Key Exchange | VPN | Key negotiation for IPsec |
| IP | Internet Protocol | L3 | Logical addressing and routing |
| IPsec | Internet Protocol Security | L3 | Encrypted IP tunnels (site-to-site VPN) |
| IS-IS | Intermediate System to Intermediate System | L3 | Interior routing protocol |
| ISP | Internet Service Provider | — | — |
| JSON | JavaScript Object Notation | Data | Text data format |
| JVM | Java Virtual Machine | Runtime | — |
| JWT | JSON Web Token | Auth | Signed token for stateless auth |
| KMS | Key Management Service | Security | Managed encryption keys |
| L1–L7 | Layer 1 – Layer 7 | OSI | Layers of the OSI model |
| LAN / WAN | Local / Wide Area Network | — | Building-scale / long-distance network |
| LB | Load Balancer | L4/L7 | Distributes traffic across backends |
| LDAP / LDAPS | Lightweight Directory Access Protocol (/ over SSL) | L7 | Directory/identity lookups |
| LL-HLS | Low-Latency HLS | L7 | HLS variant with ~2–5 s latency |
| LVS | Linux Virtual Server | L4 | Kernel-level load balancer |
| MAC | Media Access Control | L2 | Hardware address of a NIC |
| MLLP | Minimal Lower Layer Protocol | L7 | Framing for HL7 v2 over TCP |
| MSS | Maximum Segment Size | L4 | Largest TCP payload per packet |
| MTU | Maximum Transmission Unit | L2/L3 | Largest packet a link carries (~1500 B) |
| mTLS | Mutual TLS | Security | Both client and server present certificates |
| MX | Mail Exchanger | DNS | Mail server record |
| NACL | Network Access Control List | L3/L4 | Stateless subnet firewall (AWS) |
| NAT | Network Address Translation | L3/L4 | Rewrites addresses between private/public |
| NGFW | Next-Generation Firewall | L3–L7 | Firewall with app awareness/DPI |
| NIC | Network Interface Card | L1/L2 | Network hardware |
| NLB | Network Load Balancer | L4 | AWS's TCP/UDP load balancer |
| NS | Name Server | DNS | Authoritative server record |
| NTP | Network Time Protocol | L7 | Clock synchronization |
| OSI | Open Systems Interconnection | Model | 7-layer networking model |
| OSPF | Open Shortest Path First | L3 | Interior routing protocol |
| OUI | Organizationally Unique Identifier | L2 | Vendor prefix of a MAC address |
| P2P | Peer-to-Peer | — | Direct client-to-client communication |
| PACS | Picture Archiving and Communication System | Healthcare | Medical imaging storage |
| PAT | Port Address Translation | L4 | Many-to-one NAT using ports |
| PCI DSS | Payment Card Industry Data Security Standard | Compliance | Card data security rules |
| POP | Point of Presence | Edge | CDN/edge location |
| PTR | Pointer (record) | DNS | Reverse DNS lookup |
| QUIC | (originally Quick UDP Internet Connections; now just a name) | L4 | UDP-based transport behind HTTP/3 |
| RDS | Relational Database Service | Cloud | AWS managed databases |
| REST | Representational State Transfer | L7 | Resource-oriented HTTP API style |
| RFC | Request for Comments | Standards | IETF (Internet Engineering Task Force) standard documents |
| RPC | Remote Procedure Call | L7 | Calling a function on another machine |
| RPS | Requests Per Second | Metrics | Throughput unit |
| RST | Reset | L4 | TCP flag to abort a connection |
| RTT | Round-Trip Time | Metrics | Time for a request to go and return |
| S3 | Simple Storage Service | Cloud | AWS object storage |
| SDN | Software-Defined Networking | Cloud | Network controlled by software |
| SG | Security Group | L3/L4 | Stateful instance-level firewall (cloud) |
| SMTP | Simple Mail Transfer Protocol | L7 | Email sending |
| SNAT | Source Network Address Translation | L3/L4 | Rewrites source address (outbound NAT) |
| SNI | Server Name Indication | TLS | Hostname sent in TLS handshake |
| SNMP | Simple Network Management Protocol | L7 | Device monitoring |
| SOA | Start of Authority | DNS | Zone metadata record |
| SPF | Sender Policy Framework | Email/DNS | Which servers may send mail for a domain |
| SPIFFE | Secure Production Identity Framework For Everyone | Security | Standard for workload identities |
| SPOF | Single Point of Failure | Architecture | One component whose failure stops all |
| SQLi | SQL Injection | Security | Injection attack on databases |
| SRV | Service (record) | DNS | Host + port for a service |
| SSE | Server-Sent Events | L7 | One-way server → client stream over HTTP |
| SSH | Secure Shell | L7 | Encrypted remote login |
| SSL | Secure Sockets Layer | Security | Deprecated predecessor of TLS |
| SSM | (AWS) Systems Manager | Cloud | Includes bastion-less Session Manager |
| STUN / TURN | Session Traversal Utilities for NAT / Traversal Using Relays around NAT | NAT traversal | Discover public address / relay media |
| SYN | Synchronize | L4 | TCP flag to start a connection |
| TCP | Transmission Control Protocol | L4 | Reliable, ordered transport |
| TLD | Top-Level Domain | DNS | `.com`, `.in`, `.org` |
| TLS | Transport Layer Security | L4–L7 | Encryption + authentication in transit |
| TTL | Time To Live | L3 / DNS | Hop limit (IP) or cache lifetime (DNS) |
| UDP | User Datagram Protocol | L4 | Connectionless, best-effort transport |
| URL | Uniform Resource Locator | L7 | Web address |
| VIP | Virtual IP | L3 | Floating IP shared by HA nodes |
| VLAN | Virtual Local Area Network | L2 | Logical split of a switched network |
| VOD | Video On Demand | Media | Pre-recorded video streaming |
| VPC | Virtual Private Cloud | Cloud | Your isolated private network in the cloud |
| VPN | Virtual Private Network | L3 | Encrypted tunnel over an untrusted network |
| VRRP | Virtual Router Redundancy Protocol | L3 | Floating VIP failover between routers/LBs |
| VXLAN | Virtual Extensible LAN | L2-over-L3 | Overlay tunneling used in cloud/k8s networks |
| WAF | Web Application Firewall | L7 | Blocks web attacks (SQLi, XSS, bots) |
| WebRTC | Web Real-Time Communication | L7 | Browser P2P audio/video/data over UDP |
| XSS | Cross-Site Scripting | Security | Injecting scripts into web pages |

---

# Part 1 — Foundations

## 1. OSI Model (and TCP/IP Model)

**What it is:** A 7-layer conceptual model that splits networking into responsibilities. Each layer serves the one above and relies on the one below.

| # | OSI Layer | Responsibility | Data unit | Examples | Devices |
|---|-----------|----------------|-----------|----------|---------|
| 7 | Application | App-facing protocols | Data/Message | HTTP, DNS, gRPC, SMTP | L7 LB, API gateway, WAF |
| 6 | Presentation | Encoding, encryption, compression | Data | TLS*, JSON, Protobuf, gzip | — |
| 5 | Session | Session setup/teardown | Data | TLS session*, RPC sessions | — |
| 4 | Transport | Process-to-process delivery, reliability | Segment / Datagram | TCP, UDP, QUIC | L4 LB, NAT (port), firewall |
| 3 | Network | Host-to-host across networks, routing | Packet | IP, ICMP, BGP | Router, L3 switch |
| 2 | Data Link | Node-to-node on same link | Frame | Ethernet, Wi-Fi, ARP, VLAN | Switch, bridge |
| 1 | Physical | Bits on wire/air | Bits | Copper, fiber, radio | Hub, cable, NIC |

\*TLS doesn't map cleanly — it sits between L4 and L7. Say "between transport and application."

**TCP/IP model (what's actually implemented):** 4 layers — *Link* (L1–2), *Internet* (L3), *Transport* (L4), *Application* (L5–7).

**Mnemonic (top-down):** *All People Seem To Need Data Processing.*

**How it's used in system design:**
- **Vocabulary for load balancers & firewalls:** "L4 LB" routes on IP+port (fast, protocol-agnostic); "L7 LB" routes on URL/headers/cookies (smart, costlier).
- **Debugging:** work bottom-up — link up? IP reachable (ping)? port open (telnet/nc)? TLS ok (openssl)? HTTP response right (curl)?
- **Where to terminate what:** TLS termination at L7 edge, DDoS protection at L3/L4, auth at L7.

**Interview angle:** Be ready to say which layer a component operates at and *why that matters* (what it can see, what it can decide on).

---

## 2. Packets & Encapsulation

**What it is:** Data is split into small units and wrapped with headers at each layer as it goes down the stack (encapsulation), then unwrapped going up (decapsulation).

```
Application data:                          [ HTTP request ]
Transport (TCP):                  [TCP hdr][ HTTP request ]          ← segment
Network (IP):              [IP hdr][TCP hdr][ HTTP request ]          ← packet
Data link (Ethernet): [Eth hdr][IP hdr][TCP hdr][ HTTP request ][FCS] ← frame
```

**Key header fields:**
- **IP header:** source IP, destination IP, TTL (hop limit; decremented per router), protocol (TCP=6, UDP=17), total length.
- **TCP header:** source port, destination port, sequence #, ack #, flags (SYN, ACK, FIN, RST), window size.
- **Ethernet header:** source MAC, destination MAC, EtherType.

**MTU (Maximum Transmission Unit):** largest frame payload a link carries — typically **1500 bytes** on Ethernet; jumbo frames ~9000 inside data centers. TCP payload per packet (MSS) ≈ 1460 bytes.
- Packets larger than MTU → fragmentation (slow, often blocked) or dropped with ICMP "fragmentation needed" (Path MTU Discovery).

**Why packets (packet switching) vs dedicated circuits:**
- Links are shared efficiently; packets of many flows interleave.
- Packets can take different routes, arrive out of order, or be lost → TCP fixes this when needed.

**How it's used in system design:**
- **Payload sizing:** a 1 MB response = ~700 packets; fewer round trips and compression matter.
- **VPN/tunnel overhead:** encapsulation adds headers → reduces effective MTU → mysterious hangs if MTU isn't adjusted (classic VPN/overlay network bug).
- **Overlay networks** (Kubernetes CNI, VXLAN) are just packets inside packets.

---

# Part 2 — Addressing

## 3. IP Address (IPv4 / IPv6)

**What it is:** Logical L3 address identifying a network interface so packets can be routed across networks.

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits (~4.3B addresses) | 128 bits (~3.4×10³⁸) |
| Format | `192.168.1.10` | `2001:db8::1` |
| NAT needed? | Practically yes (exhaustion) | Not needed; end-to-end addressing |
| Header | Variable, has checksum | Fixed 40 bytes, simpler |

**Address types:**
- **Public:** globally routable, assigned by ISPs/cloud providers.
- **Private (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — not routable on the internet; need NAT.
- **Loopback:** `127.0.0.1` / `::1` — the host itself.
- **Link-local:** `169.254.0.0/16` — self-assigned when DHCP fails (also used by cloud metadata: `169.254.169.254`).
- **Unicast / Multicast / Broadcast / Anycast** — one-to-one, one-to-group, one-to-all-on-subnet, one-to-nearest.

**Static vs dynamic:** servers/LBs need stable addresses (static, Elastic IP); clients get dynamic (DHCP).

**How it's used in system design:**
- **VPC design:** pick non-overlapping private ranges so you can later peer VPCs / connect on-prem via VPN.
- **IP allowlisting:** partners whitelist your egress IP → you need a stable NAT gateway IP.
- **Rate limiting / geo:** per-IP limits and geo-IP routing (but beware NAT — many users share one IP).
- **Containers:** Kubernetes gives each pod an IP; IP exhaustion in subnets is a real scaling constraint.

---

## 4. Subnetting & CIDR

**What it is:** Splitting an IP range into smaller networks. **CIDR** notation `10.0.1.0/24` means the first 24 bits are the network part; remaining 8 bits are hosts.

**Quick math:**
- Hosts in a subnet = 2^(32 − prefix). Usable = that − 2 (network + broadcast) in classic networking. AWS reserves **5** per subnet.

| CIDR | Total IPs | Typical use |
|------|-----------|-------------|
| /16 | 65,536 | Whole VPC |
| /20 | 4,096 | Large subnet (e.g. k8s nodes/pods) |
| /24 | 256 | Standard subnet |
| /28 | 16 | Tiny subnet (e.g. NAT/LB-only) |
| /32 | 1 | Single host (firewall rules) |
| /0 | Everything | Default route / "anywhere" |

**Subnet mask:** `/24` = `255.255.255.0`. A host ANDs dest IP with its mask: same network → deliver locally (ARP); otherwise → send to default gateway (router).

**Example:** VPC `10.0.0.0/16` split into:
```
10.0.0.0/24   public-subnet-az-a     (load balancers, NAT gateway)
10.0.1.0/24   public-subnet-az-b
10.0.10.0/24  private-app-az-a       (app servers)
10.0.11.0/24  private-app-az-b
10.0.20.0/24  private-db-az-a        (databases, no internet route)
10.0.21.0/24  private-db-az-b
```

**How it's used in system design:**
- **Tiered isolation:** public / private-app / private-db subnets, each with its own route table and security rules.
- **High availability:** one subnet per availability zone per tier.
- **Capacity planning:** under-sized subnets block autoscaling (especially with per-pod IPs).
- **Firewall rules by CIDR:** "allow 5432 only from 10.0.10.0/23" (the app tier).

---

## 5. MAC Address

**What it is:** 48-bit hardware (L2) address burned into a network interface: `00:1A:2B:3C:4D:5E`. First 3 bytes = vendor (OUI).

**IP vs MAC:**
- **IP** = where you're going overall (end-to-end, changes per network).
- **MAC** = the next hop on this link (changes at every router hop).
- Analogy: IP is the city/street on the parcel; MAC is the handoff between delivery trucks.

**How it's used in system design:**
- Mostly invisible in cloud designs — the cloud virtualizes L2.
- Matters for: switch behavior, ARP, DHCP reservations, Wi-Fi/device tracking, and failover tricks (moving a virtual IP/MAC between hosts with gratuitous ARP, e.g. keepalived/VRRP).

---

## 6. Ports

**What it is:** 16-bit number (0–65535) identifying a process/service on a host. IP gets the packet to the machine; the port gets it to the right application.

**Ranges:**
- **0–1023:** well-known (need privilege to bind on Linux).
- **1024–49151:** registered.
- **49152–65535:** ephemeral (client-side source ports; Linux default ~32768–60999).

**Common ports to know:**

| Port | Service | Port | Service |
|------|---------|------|---------|
| 22 | SSH | 443 | HTTPS (+ HTTP/3 over UDP) |
| 25/587 | SMTP | 3306 | MySQL |
| 53 | DNS (UDP+TCP) | 5432 | PostgreSQL |
| 80 | HTTP | 6379 | Redis |
| 123 | NTP | 9092 | Kafka |
| 389/636 | LDAP/LDAPS | 27017 | MongoDB |
| 2575 | HL7 MLLP (common) | 2379 | etcd |

**Socket / 5-tuple:** a connection is uniquely identified by `(protocol, src IP, src port, dst IP, dst port)`.

**How it's used in system design:**
- **Firewall/security group rules** are expressed as ports.
- **Ephemeral port exhaustion:** a proxy/NAT making many outbound connections to the *same* destination can run out of source ports (~28K–64K per dst IP:port). Fixes: connection pooling, keep-alive, more source IPs, more NAT gateways.
- **Service discovery:** Kubernetes Services map a stable port to pods' container ports.
- **Port 443 everywhere:** run non-HTTP protocols over 443 to traverse corporate firewalls.

---

# Part 3 — Local Network

## 7. Switch

**What it is:** L2 device connecting devices within the same network (LAN). Forwards frames based on **MAC address**.

**How it works:**
1. Learns: records `source MAC → port` in its MAC table (CAM table).
2. Forwards: looks up destination MAC → sends out only that port.
3. Unknown destination or broadcast → **floods** all ports (except incoming).

**Hub vs Switch vs Router:**
- **Hub (L1):** repeats everything to everyone. Obsolete.
- **Switch (L2):** sends to the right port within a network.
- **Router (L3):** moves packets *between* networks using IP.
- **L3 switch:** switch with routing capability; common in data centers.

**How it's used in system design:**
- Data center topology: **leaf-spine** (Clos) — every leaf (top-of-rack) switch connects to every spine → predictable, low-latency east-west traffic.
- Explains why same-rack < same-AZ < cross-AZ < cross-region latency.

---

## 8. ARP

**What it is:** Address Resolution Protocol — maps an **IP address → MAC address** on the local network.

**How it works:**
1. Host A wants to send to `10.0.1.5` (same subnet) — or to its gateway if remote.
2. Checks ARP cache. Miss → broadcasts: *"Who has 10.0.1.5? Tell 10.0.1.2."*
3. Owner replies (unicast): *"10.0.1.5 is at AA:BB:CC:..."*
4. A caches it and sends the frame.

**Gratuitous ARP:** a host announces its own IP→MAC unprompted — used for **failover** (a standby takes over a virtual IP and tells the network).

**Security:** ARP has no authentication → **ARP spoofing** enables man-in-the-middle on LANs (another reason for TLS everywhere).

**How it's used in system design:**
- Virtual IP failover (keepalived/VRRP, Pacemaker) for on-prem HA load balancers/DBs.
- Cloud providers replace ARP with their own SDN mapping — which is why you can't do gratuitous-ARP failover in AWS; you move an Elastic IP / ENI via API instead.

---

## 9. DHCP

**What it is:** Dynamic Host Configuration Protocol — automatically assigns IP address, subnet mask, default gateway, DNS servers, and lease time.

**How it works — DORA:**
1. **Discover:** client broadcasts "I need an IP."
2. **Offer:** server offers an IP.
3. **Request:** client requests that IP.
4. **Acknowledge:** server confirms with lease.

Runs over UDP (server 67, client 68). Leases expire and renew (~50% of lease time).

**How it's used in system design:**
- Every cloud VM/container gets config via DHCP-like mechanisms → instances are **ephemeral and IPs change** → never hardcode IPs; use DNS / service discovery.
- **DHCP reservations** for things that need stable IPs on-prem (printers, medical devices, interface engines).
- DHCP options also push DNS search domains and NTP servers.

---

## 10. VLAN (added)

**What it is:** Virtual LAN — logically splits one physical switch network into isolated broadcast domains (802.1Q tag in the frame).

**How it's used:** separating traffic types on-prem (management, storage, guest Wi-Fi, medical devices). In cloud, the equivalent concept is **VPCs/subnets** (implemented with overlay networks like VXLAN).

---

# Part 4 — Getting Between Networks

## 11. Router

**What it is:** L3 device that forwards packets **between networks** using destination IP and a **routing table**.

**How it works:**
1. Receive packet, read destination IP.
2. Find the **longest prefix match** in the routing table.
3. Decrement TTL (drop if 0 → sends ICMP Time Exceeded).
4. Rewrite L2 header with next hop's MAC, forward.

**Routing table example:**
```
Destination      Next hop          Interface
10.0.0.0/16      local             eth0
192.168.0.0/16   vpn-gateway       tun0
0.0.0.0/0        internet-gateway  eth1     ← default route
```
`10.0.5.7` matches `10.0.0.0/16` (more specific than `/0`) → local.

**Default gateway:** where a host sends anything not on its own subnet.

**How it's used in system design:**
- **Cloud route tables** define what a subnet is:
  - *Public subnet* = route `0.0.0.0/0 → Internet Gateway`.
  - *Private subnet* = route `0.0.0.0/0 → NAT Gateway` (outbound only).
  - *Isolated subnet* = no internet route at all.
- **Hybrid connectivity:** routes to on-prem CIDRs via VPN / Direct Connect / ExpressRoute.
- **Transit gateways:** hub-and-spoke routing across many VPCs/accounts.

---

## 12. Routing Protocols: BGP, Anycast (added)

**Static vs dynamic routing:** static routes are configured by hand; dynamic protocols let routers share routes automatically.
- **Interior (within an org):** OSPF, IS-IS.
- **Exterior (between orgs/ISPs):** **BGP** — the protocol the internet runs on. Each network (Autonomous System, ASN) announces which IP prefixes it can reach.

**Anycast:** the *same IP* is announced from many locations; BGP routes each user to the topologically nearest one.

**How it's used in system design:**
- **Global DNS** (e.g. `8.8.8.8`, `1.1.1.1`), **CDNs**, and **DDoS scrubbing** use anycast → low latency + attack traffic spread across POPs.
- Global load balancers (AWS Global Accelerator, GCP global LB) give you one anycast IP for a multi-region app.
- Famous outages (BGP misconfiguration) show it's a single point of failure at internet scale.

---

## 13. NAT

**What it is:** Network Address Translation — rewrites IP addresses (and usually ports) in packets as they cross a boundary, mostly to let many private IPs share one public IP.

**Types:**
- **SNAT / PAT (many-to-one):** private hosts → one public IP, distinguished by source port. Your home router and cloud NAT gateways do this.
- **DNAT (port forwarding):** public IP:port → a private host:port. Used to expose an internal service.
- **1:1 NAT:** one public IP ↔ one private IP (e.g. AWS Elastic IP on an instance).

**How it works (PAT):**
```
10.0.1.5:51000 → 93.184.216.34:443
    NAT rewrites to → 203.0.113.7:62001 → 93.184.216.34:443
NAT table: 62001 ↔ 10.0.1.5:51000
Reply to 203.0.113.7:62001 → translated back to 10.0.1.5:51000
```

**Consequences:**
- Inbound connections can't reach private hosts unless explicitly mapped → NAT acts as a de-facto firewall.
- Breaks peer-to-peer → needs **STUN/TURN/ICE** (WebRTC, VoIP).
- Stateful → NAT table limits, idle timeouts (long-lived idle TCP connections silently die — use keep-alives).

**How it's used in system design:**
- **NAT Gateway** in each AZ lets private app servers call external APIs (payment, email, third-party FHIR endpoints) without being reachable.
- **Stable egress IP** for partner allowlisting.
- **Cost/scale:** NAT gateways charge per GB and have connection limits; for heavy traffic to cloud services, use **VPC endpoints/PrivateLink** to bypass NAT.

---

## 14. ICMP, Ping, Traceroute (added)

**ICMP:** L3 control/error messages — "destination unreachable", "time exceeded", "fragmentation needed", echo request/reply.
- **ping** → echo request/reply: reachability + RTT.
- **traceroute** → sends packets with TTL=1,2,3… and records who returns "time exceeded" → shows each hop.

**How it's used:** network debugging and health checks. Blocking *all* ICMP is a common mistake — it breaks Path MTU Discovery.

---

## 15. DNS

**What it is:** The internet's phonebook — maps names (`api.example.com`) to IPs and other records. Distributed, hierarchical, heavily cached.

**Resolution flow:**
```
Browser cache → OS cache → Recursive resolver (ISP / 8.8.8.8 / VPC resolver)
   → Root server (".")      → "ask .com TLD servers"
   → TLD server (".com")    → "ask example.com's authoritative NS"
   → Authoritative server   → "api.example.com = 203.0.113.10" (TTL 300)
Resolver caches result for TTL → returns to client.
```

**Record types:**

| Record | Purpose |
|--------|---------|
| A / AAAA | Name → IPv4 / IPv6 |
| CNAME | Alias to another name (not at zone apex) |
| ALIAS/ANAME | Cloud-provider apex alias (e.g. Route 53 alias to an LB) |
| MX | Mail servers |
| TXT | Verification, SPF, DKIM, DMARC |
| NS | Authoritative name servers for a zone |
| SOA | Zone metadata |
| SRV | Service host + port (used in service discovery) |
| PTR | Reverse lookup IP → name |
| CAA | Which CAs may issue certs for the domain |

**TTL trade-off:** low TTL (30–60s) = fast failover but more queries; high TTL (hours) = efficient but slow to change. Lower TTL *before* migrations.

**Transport:** UDP 53 normally; TCP 53 for large responses/zone transfers. Encrypted variants: DoH (over HTTPS), DoT (over TLS).

**How it's used in system design:**
- **Load distribution:** multiple A records (round-robin DNS) — crude, no health awareness.
- **GeoDNS / latency-based routing:** send users to nearest region.
- **Failover:** health-checked DNS switches to a standby region (active-passive DR).
- **Weighted routing:** canary / blue-green releases (e.g. 5% to new stack).
- **Service discovery:** internal DNS (Kubernetes CoreDNS: `svc.namespace.svc.cluster.local`, Consul).
- **Pitfalls:** clients/JVMs caching DNS longer than TTL (Java's `networkaddress.cache.ttl`), DNS as a single point of failure (use multiple providers for critical domains).

---

# Part 5 — Transport

## 16. TCP

**What it is:** Connection-oriented, reliable, ordered byte-stream transport.

**3-way handshake (setup — costs 1 RTT):**
```
Client → SYN (seq=x)            → Server
Client ← SYN-ACK (seq=y, ack=x+1) ← Server
Client → ACK (ack=y+1)          → Server     (data can follow)
```

**4-way teardown:** FIN → ACK → FIN → ACK. The side that closes first enters **TIME_WAIT** (~60s on Linux) — many short-lived connections ⇒ TIME_WAIT pile-up.

**Guarantees & mechanisms:**
- **Reliability:** sequence numbers, ACKs, retransmission on timeout/duplicate ACKs.
- **Ordering:** receiver reassembles by sequence number.
- **Flow control:** receiver advertises a window (don't overwhelm the receiver).
- **Congestion control:** slow start, congestion avoidance (Reno/CUBIC/BBR) — don't overwhelm the network.
- **Head-of-line (HOL) blocking:** one lost packet stalls everything behind it in the stream.

**How it's used in system design:**
- Default for anything needing correctness: HTTP/1.1 & 2, gRPC, databases, Kafka, Redis, HL7 MLLP.
- **Connection reuse is the #1 lever:** keep-alive + connection pools (HikariCP, HTTP client pools) avoid handshake + TLS + slow-start costs on every request.
- **Timeouts:** always set connect/read timeouts; a hung TCP connection without timeouts can exhaust thread pools (cascading failure).
- **Long-lived connections + LBs:** L4 LBs pin a connection to one backend → uneven load with gRPC/WebSockets unless you rebalance.
- **Tuning knobs:** `TCP_NODELAY` (disable Nagle for latency-sensitive small writes), keep-alive intervals vs NAT/LB idle timeouts, backlog sizes.

---

## 17. UDP

**What it is:** Connectionless, "fire-and-forget" datagrams. No handshake, no ordering, no retransmission, no congestion control. Just ports + checksum.

**TCP vs UDP:**

| | TCP | UDP |
|---|---|---|
| Connection | Handshake | None |
| Reliability | Guaranteed, ordered | Best effort |
| Overhead | 20+ byte header, state | 8 byte header, stateless |
| Latency | Higher (retransmits, HOL) | Lower |
| Use when | Correctness matters | Freshness > completeness |

**How it's used in system design:**
- DNS queries, NTP, DHCP, SNMP, syslog, StatsD metrics.
- Real-time media: VoIP, video calls (WebRTC), live streaming, online games — a late packet is useless, so don't retransmit.
- **Build reliability on top when needed:** QUIC, game netcode, custom ack schemes.
- UDP amplification attacks (DNS/NTP reflection) → why rate limiting and DDoS protection matter.

---

## 18. QUIC (added)

**What it is:** Modern transport built on UDP, used by **HTTP/3**. Combines transport + TLS 1.3.

**Why it exists:**
- **Faster setup:** 1-RTT handshake (vs TCP 1 + TLS 1–2), **0-RTT** on resumption.
- **No transport HOL blocking:** independent streams — a lost packet only stalls its own stream.
- **Connection migration:** connection ID survives IP changes (Wi-Fi → mobile).
- Lives in user space → evolves faster than kernel TCP.

**How it's used:** CDNs and big web/mobile apps for lossy mobile networks. Caveat: some corporate firewalls block UDP 443 → browsers fall back to HTTP/2.

---

# Part 6 — Application Protocols

## 19. HTTP / HTTPS (1.1, 2, 3)

**What it is:** Request/response application protocol for the web and most APIs. **Stateless** — each request carries what's needed (cookies/tokens for state).

**Request anatomy:**
```
GET /patients/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJ...
Accept: application/fhir+json
```

**Methods & semantics:**

| Method | Use | Safe | Idempotent |
|--------|-----|------|-----------|
| GET | Read | ✅ | ✅ |
| POST | Create / action | ❌ | ❌ (use Idempotency-Key) |
| PUT | Replace | ❌ | ✅ |
| PATCH | Partial update | ❌ | ❌ (generally) |
| DELETE | Remove | ❌ | ✅ |

**Status codes:** 2xx success (200, 201, 204) · 3xx redirect (301, 302, 304 Not Modified) · 4xx client error (400, 401, 403, 404, 409, 429 Too Many Requests) · 5xx server error (500, 502 Bad Gateway, 503 Unavailable, 504 Gateway Timeout).

**Key headers for design:** `Cache-Control`, `ETag`/`If-None-Match` (conditional requests), `Content-Encoding` (gzip/br), `Retry-After`, `X-Forwarded-For`, `Idempotency-Key`, CORS headers.

**Versions:**

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC (UDP) |
| Format | Text | Binary frames | Binary frames |
| Concurrency | 1 request at a time per connection (browsers open ~6) | Multiplexed streams on 1 connection | Multiplexed, independent streams |
| Header compression | None | HPACK | QPACK |
| HOL blocking | App + transport | Transport (TCP) | Neither |

**HTTPS = HTTP over TLS** (port 443). Mandatory today for privacy, integrity, and browser features.

**How it's used in system design:**
- Public APIs (REST, FHIR), webhooks, browser traffic.
- **Caching layers:** CDN and browser caching via `Cache-Control` / ETags.
- **Idempotency** makes retries safe — critical in payments/clinical order submission.
- **429 + Retry-After** for rate limiting; **503** for load shedding.
- **Stateless servers** → horizontal scaling behind a LB; session state goes to Redis/JWT.
- HTTP/2 between services (gRPC) for multiplexing.

---

## 20. Real-time: Polling, WebSockets, SSE (added)

| Technique | How | Direction | Use when |
|-----------|-----|-----------|----------|
| Short polling | Client asks every N seconds | Client → server | Simple, low frequency, tolerant of delay |
| Long polling | Server holds request until data/timeout | Server → client (simulated) | Legacy fallback |
| **SSE** | One HTTP response streams events | Server → client only | Notifications, feeds, LLM token streaming |
| **WebSockets** | HTTP Upgrade → persistent full-duplex TCP | Both ways | Chat, collaboration, live dashboards, games |
| Webhooks | Server calls *your* URL on events | Server → server | Integrations (payments, GitHub) |

**Design concerns for persistent connections:**
- Stateful → need connection-aware LB (sticky or a pub/sub backplane like Redis/Kafka to fan out across servers).
- Plan for reconnect + resume (last event ID).
- Capacity is measured in **concurrent connections** (memory, file descriptors), not RPS.
- LB/NAT idle timeouts → send heartbeats.

---

## 21. API Styles: REST, gRPC, GraphQL (added)

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Transport | HTTP/1.1 or 2 | HTTP/2 | HTTP (usually POST) |
| Payload | JSON (text) | Protobuf (binary) | JSON |
| Contract | OpenAPI (optional) | `.proto` (strict) | Schema (strict) |
| Streaming | Limited (SSE) | Native bi-di streaming | Subscriptions |
| Best for | Public APIs, CRUD, cacheable | Internal service-to-service, low latency | Client-driven aggregation, many frontends |
| Caching | Easy (HTTP caching) | Hard | Hard |

**Rule of thumb:** REST at the edge, gRPC inside, GraphQL as a BFF/aggregation layer when clients need flexible queries.

---

# Part 7 — Security

## 22. TLS (and mTLS)

**What it is:** Transport Layer Security — provides **confidentiality** (encryption), **integrity** (tamper detection), and **authentication** (server identity via certificates). SSL is the deprecated predecessor.

**TLS 1.3 handshake (1-RTT):**
```
Client → ClientHello (supported ciphers, key share, SNI=api.example.com)
Client ← ServerHello (chosen cipher, key share) + Certificate + Finished
         [both derive the same session keys via ECDHE]
Client → Finished  → encrypted application data
```
TLS 1.2 needed 2 RTTs. TLS 1.3 also supports 0-RTT resumption (beware replay for non-idempotent requests).

**Building blocks:**
- **Asymmetric crypto** (ECDHE) for key exchange → **symmetric crypto** (AES-GCM, ChaCha20) for bulk data (fast).
- **Certificates:** server's public key signed by a **Certificate Authority**; client validates the chain to a trusted root, checks hostname and expiry.
- **SNI:** client sends hostname so one IP can serve many certs.
- **Forward secrecy:** ephemeral keys mean stolen long-term keys can't decrypt past traffic.

**mTLS (mutual TLS):** client also presents a certificate → both sides authenticated. Standard for **zero-trust service-to-service** traffic (service meshes do it automatically).

**Termination strategies:**
- **Terminate at LB/edge:** LB decrypts, can inspect/route at L7; traffic inside may be plaintext (or re-encrypted).
- **Re-encrypt (end-to-end):** LB terminates and opens new TLS to backends — required for compliance-heavy domains (HIPAA, PCI).
- **Passthrough:** LB forwards encrypted bytes (L4); backend terminates; LB can't route on content.

**How it's used in system design:**
- HTTPS everywhere; TLS for DB connections, Kafka, Redis in transit.
- **Cert lifecycle:** automate with ACME/Let's Encrypt, AWS ACM, cert-manager; expired certs are a classic outage cause.
- **Performance:** session resumption, TLS 1.3, termination at the edge close to users (CDN).
- **HSTS** forces HTTPS; **certificate pinning** for high-security mobile apps.

---

## 23. Firewalls (and Security Groups)

**What it is:** Filters traffic by rules — allow/deny based on IP, port, protocol, and (for advanced ones) application content.

**Types:**
- **Packet filter (stateless):** checks each packet independently; return traffic needs explicit rules. Example: AWS **Network ACLs** (subnet level).
- **Stateful firewall:** tracks connections; allowing outbound auto-allows the reply. Example: AWS **Security Groups**, iptables conntrack.
- **Next-gen firewall (NGFW):** L7 awareness, deep packet inspection, IDS/IPS.
- **WAF (Web Application Firewall):** L7 HTTP filter — blocks SQLi, XSS, bad bots, rate abuse. Sits at CDN/LB.
- **Host firewall:** iptables/nftables, Windows Firewall.

**Principles:** default deny, least privilege, allow by *identity/group* instead of raw IPs where possible.

**Security group chaining example:**
```
sg-alb:  allow 443 from 0.0.0.0/0
sg-app:  allow 8080 from sg-alb        ← only the LB can reach app servers
sg-db:   allow 5432 from sg-app        ← only app servers can reach DB
egress:  app → 443 to internet via NAT (for external APIs)
```

**How it's used in system design:**
- **Defense in depth:** WAF at edge → SGs per tier → NACLs per subnet → host firewall → app auth.
- **Kubernetes NetworkPolicies** = firewalls between pods.
- **Egress control:** restrict outbound to known domains to limit data exfiltration.

---

## 24. VPN

**What it is:** Virtual Private Network — an encrypted tunnel over an untrusted network that makes remote networks/hosts behave as if they're directly connected.

**Types:**
- **Site-to-site:** connects two networks (on-prem data center ↔ cloud VPC). Usually **IPsec**.
- **Remote access / client VPN:** a user's laptop joins the corporate network (OpenVPN, WireGuard, IPsec, SSL VPN).
- **Mesh/overlay VPN:** WireGuard-based (e.g. Tailscale) for peer-to-peer connectivity.

**Protocols:** IPsec (IKEv2), WireGuard (modern, fast, simple), OpenVPN (TLS-based).

**VPN vs dedicated link:** VPN rides the internet (cheap, quick, variable latency, ~1.25 Gbps per tunnel in AWS). **Direct Connect / ExpressRoute** = private physical link (consistent latency, higher bandwidth, costlier). Common pattern: dedicated link primary + VPN backup.

**How it's used in system design:**
- **Hybrid cloud:** on-prem hospital systems (EHR, PACS, interface engines) ↔ cloud services.
- **Partner integrations:** B2B tunnels for exchanging HL7/claims data.
- **Admin access** to private subnets — though modern designs prefer **zero-trust access** (identity-aware proxies, SSM Session Manager, bastion-less) over broad network VPN access.
- Watch for **overlapping CIDRs** between sites (needs NAT) and **MTU** reductions from tunnel overhead.

---

# Part 8 — Traffic Management

## 25. Proxies (Forward & Reverse)

**What it is:** An intermediary that receives requests and forwards them on behalf of someone.

```
Forward proxy:  [Clients] → [Proxy] → Internet → [Servers]     (acts for clients)
Reverse proxy:  [Clients] → Internet → [Proxy] → [Servers]     (acts for servers)
```

| | Forward proxy | Reverse proxy |
|---|---|---|
| Represents | Clients | Servers |
| Hides | Client identity | Server topology |
| Typical uses | Corporate egress filtering, caching, anonymity, egress allowlisting | TLS termination, load balancing, caching, compression, auth, rate limiting, WAF |
| Examples | Squid, corporate proxies, Zscaler | Nginx, HAProxy, Envoy, Traefik, Cloudflare |

**Transparent proxy:** intercepts traffic without client config.

**Sidecar proxy:** a proxy beside each service instance (Envoy in a service mesh) handling mTLS, retries, metrics.

**Headers to preserve client info:** `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Real-IP`, `Forwarded`, or **PROXY protocol** at L4.

**How it's used in system design:**
- Reverse proxy is the front door of almost every web architecture.
- Single egress proxy for outbound calls → one place for allowlisting, audit logging, stable IPs.
- Caching reverse proxy (Varnish/Nginx) to offload origin.

---

## 26. Load Balancers

**What it is:** Distributes incoming traffic across multiple backends for **scalability**, **availability**, and **zero-downtime deploys**. A specialized reverse proxy.

**L4 vs L7:**

| | L4 (Transport) | L7 (Application) |
|---|---|---|
| Decides on | IP, port, protocol | URL path, host, headers, cookies, method |
| Sees content? | No (works on connections) | Yes (terminates HTTP/TLS) |
| Speed | Very fast, millions of conn/s | Slower, more CPU |
| Features | Passthrough TLS, any TCP/UDP protocol, static IPs | Path routing, header rewrite, auth, WAF, retries, per-request balancing |
| Examples | AWS NLB, HAProxy (TCP), LVS, Maglev | AWS ALB, Nginx, Envoy, GCP HTTP(S) LB |

**Algorithms:**
- **Round robin / weighted round robin** — simple; weights for unequal servers.
- **Least connections / least response time** — good for variable request cost or long connections.
- **IP hash / consistent hashing** — same client/key → same server (cache affinity; consistent hashing minimizes remapping when servers change).
- **Power of two choices** — pick 2 random, choose the less loaded; great at scale.
- **Random** — surprisingly decent at large scale.

**Health checks:** active (LB probes `/health` every N seconds) and passive (eject backends that error/time out — outlier detection). Distinguish **liveness** (process alive) from **readiness** (ready for traffic — DB connected, warmed up).

**Session persistence (sticky sessions):** cookie or IP-based affinity. Avoid when possible — prefer stateless servers + shared session store — because stickiness hurts balancing and failover.

**Other features:** connection draining (finish in-flight requests before removing a node), TLS termination, slow start for new nodes, rate limiting, retries with budgets.

**Where LBs sit (layered):**
```
Users → DNS (GeoDNS / anycast) → CDN/WAF → Global LB → Regional L7 LB
      → service instances → internal L4/L7 LB or service mesh → downstream services/DB proxies
```

**Avoiding the LB as a SPOF:** managed LBs are internally redundant; self-managed use active-passive pairs with a floating VIP (VRRP/keepalived), or multiple LBs behind DNS/anycast.

**How it's used in system design:**
- Horizontal scaling of stateless app tiers.
- **Blue-green / canary** via weighted target groups.
- **Path-based routing** to microservices (`/api/orders → orders-svc`).
- **gRPC/HTTP2 caveat:** use L7 (per-request) balancing — L4 pins long connections to one backend.
- **DB read replicas** behind a proxy (PgBouncer, ProxySQL, RDS Proxy).

---

## 27. CDN (added)

**What it is:** Content Delivery Network — geographically distributed edge servers (POPs) that cache and serve content close to users.

**How it works:** DNS/anycast routes users to the nearest POP → cache hit returns immediately; miss → POP fetches from origin (possibly via an origin shield tier), caches per `Cache-Control`.

**Push vs pull:** pull (fetch on first request; most common) vs push (you upload content ahead of time; good for large, predictable files).

**How it's used in system design:**
- Static assets, images, video (HLS/DASH segments), software downloads.
- **Edge TLS termination** → faster handshakes for distant users.
- **DDoS absorption + WAF** at the edge.
- **Edge compute** (Workers, Lambda@Edge) for auth checks, redirects, A/B routing.
- Cache invalidation strategy: versioned file names (`app.3f9a.js`) beat purge APIs.

---

## 28. API Gateway & Service Mesh (added)

**API Gateway** — the *north-south* front door for APIs (client → services):
- Auth (OAuth2/JWT validation), rate limiting/quotas, request routing, transformation, API keys, usage analytics, versioning.
- Examples: Kong, Apigee, AWS API Gateway, Azure APIM, Spring Cloud Gateway.

**Service Mesh** — handles *east-west* traffic (service ↔ service):
- Sidecar (or ambient) proxies give **mTLS, retries, timeouts, circuit breaking, traffic splitting, and telemetry** without app code changes.
- Examples: Istio, Linkerd, Consul Connect.

| | LB | API Gateway | Service Mesh |
|---|---|---|---|
| Traffic | North-south | North-south | East-west |
| Main job | Distribute load | API management & policy | Reliable, secure service-to-service |
| Awareness | Connections/requests | API consumers, products | Every service instance |

---

# Part 9 — Putting It Together

## 29. End-to-End: What Happens When You Type a URL

`https://app.example.com/dashboard` — every topic in one flow:

1. **URL parse** → scheme `https` → port **443**.
2. **DNS:** browser/OS cache → recursive resolver → root → `.com` TLD → authoritative → A/AAAA record (often a CDN anycast IP; GeoDNS picks nearest).
3. **Local delivery:** destination is off-subnet → send to **default gateway**; **ARP** resolves the gateway's **MAC**; laptop got its IP/gateway/DNS via **DHCP**.
4. **Leaving home:** frame → **switch** / Wi-Fi AP → home **router**, which **NATs** private IP:port to its public IP:port.
5. **Internet routing:** packets hop across ISP **routers**; **BGP** decides paths; **anycast** lands them at the nearest CDN POP. TTL decrements each hop.
6. **Transport:** **TCP** 3-way handshake (1 RTT) — or **QUIC** over **UDP** for HTTP/3.
7. **TLS 1.3 handshake** (1 RTT, combined with QUIC): SNI, certificate validation, key exchange.
8. **HTTP request** sent over the encrypted connection (HTTP/2 or /3 multiplexing).
9. **Edge:** CDN/**WAF** checks the request (**firewall** at L7); cache hit → respond. Miss → forward to origin.
10. **Origin:** cloud **load balancer** (L7) in a public subnet → routes by path to a healthy app instance in a private subnet (**security groups** allow only LB → app).
11. **Inside:** app calls other services (gRPC/mTLS via **service mesh**), DB (TLS, connection pool), cache; outbound third-party calls go via **NAT gateway** or egress **proxy**. On-prem systems reached via **VPN**/Direct Connect.
12. **Response** travels back the same layers; browser renders, then fetches assets (mostly CDN cache hits), reusing the same connection.

**Latency budget sketch (user 100 ms RTT from origin):** DNS (cached: 0) + TCP 1 RTT + TLS 1 RTT + request 1 RTT ≈ 300 ms before server time. With CDN edge at 10 ms RTT + HTTP/3 + connection reuse → tens of ms. *This is why edge termination and connection reuse matter so much.*

---

## 30. Cloud Network Reference Architecture (VPC)

```
                         Internet
                            │
                  Route 53 / DNS (GeoDNS, failover)
                            │
                     CDN + WAF (edge, TLS)
                            │
┌──────────────────── VPC 10.0.0.0/16 (region) ─────────────────────┐
│     Internet Gateway                                              │
│           │                                                       │
│  ┌── Public subnets (AZ-a 10.0.0.0/24, AZ-b 10.0.1.0/24) ──┐      │
│  │   Application Load Balancer      NAT Gateway (per AZ)   │      │
│  └───────────│────────────────────────────▲───────────────┘      │
│              ▼                            │ outbound only         │
│  ┌── Private app subnets (10.0.10.0/24, 10.0.11.0/24) ─────┐      │
│  │   App/K8s nodes   (sg-app: 8080 from sg-alb)            │      │
│  └───────────│─────────────────────────────────────────────┘      │
│              ▼                                                    │
│  ┌── Private data subnets (10.0.20.0/24, 10.0.21.0/24) ────┐      │
│  │   DB primary/replica, Redis  (sg-db: 5432 from sg-app)  │      │
│  └─────────────────────────────────────────────────────────┘      │
│   VPC endpoints / PrivateLink → S3, KMS, other services (no NAT)  │
│   VPN / Direct Connect ↔ on-prem (non-overlapping CIDRs)          │
└───────────────────────────────────────────────────────────────────┘
```

**Design checklist:**
- Multi-AZ for every tier; NAT gateway per AZ (avoid cross-AZ dependency).
- Only LBs/NAT in public subnets; nothing with a public IP in private tiers.
- Plan CIDRs for growth and future peering.
- Private endpoints for cloud services (security + NAT cost).
- Encrypt in transit everywhere (TLS/mTLS); centralize egress if you need auditing.
- Flow logs on for forensics.

---

## 31. Latency Numbers & Performance Levers (added)

**Approximate round-trip times:**

| Path | RTT |
|------|-----|
| Same host (loopback) | < 0.1 ms |
| Same data center / AZ | ~0.2–0.5 ms |
| Cross-AZ (same region) | ~1–2 ms |
| Same continent (cross-region) | ~20–60 ms |
| Trans-Atlantic | ~70–90 ms |
| India ↔ US East | ~180–250 ms |
| Around the world | ~250–300 ms |

Light in fiber ≈ 200,000 km/s → ~5 ms per 1000 km one way. You can't beat physics; you can only reduce **round trips** and **distance**.

**Bandwidth vs latency:** bandwidth = how much per second; latency = how long each trip takes. Most web/API slowness is latency-bound (many round trips), not bandwidth-bound.

**Performance levers:**
1. **Move closer:** CDN, edge, multi-region, read replicas near users.
2. **Fewer round trips:** connection reuse/pooling, HTTP/2/3, TLS 1.3, batching, avoid chatty APIs (N+1 calls).
3. **Fewer bytes:** compression (gzip/brotli), binary formats (Protobuf), pagination, field selection.
4. **Cache:** browser, CDN, reverse proxy, app cache (Redis).
5. **Parallelize:** fan out independent calls; async where possible.
6. **Protect under load:** timeouts, retries with exponential backoff + jitter, circuit breakers, rate limiting, load shedding.

---

# Part 10 — Design Scenarios (Worked Examples)

> Each scenario follows the same structure you'd use in an interview:
> **Requirements → Back-of-envelope numbers → Architecture → Request flow → Key decisions (and why) → Failure handling → Trade-offs → Talking points.**

---

## Scenario 1: Multi-Region Highly Available Web App

**Problem:** A SaaS (Software as a Service) web app with users in India, the US, and Europe. Target: **99.99% availability** (~52 minutes downtime/year), **p95 (95th percentile) page API latency < 200 ms**, and survive a full region outage.

### Back-of-envelope numbers
- User in Kolkata → single origin in US East: RTT ≈ 220 ms.
- Fresh HTTPS request without edge: TCP (1 RTT) + TLS 1.3 (1 RTT) + request (1 RTT) = **~660 ms** before any server work. ❌ Misses target.
- With TLS terminated at a Mumbai edge POP (RTT ~10 ms) and a warm, pooled edge→origin connection: ~30 ms + 1 origin RTT. With a **regional deployment in Mumbai**, origin RTT drops to ~10–20 ms. ✅

### Architecture
```
            Users (IN / US / EU)
                    │
        DNS: latency-based routing + health checks (TTL 60s)
          — or — one Anycast IP via Global Load Balancer
                    │
            CDN + WAF (edge TLS termination)
         ┌──────────┼──────────────┐
         ▼          ▼              ▼
   ap-south-1   us-east-1      eu-west-1        ← 3 regions, each multi-AZ
   [L7 LB]      [L7 LB]        [L7 LB]
   [App x N]    [App x N]      [App x N]        ← stateless, autoscaled
   [Redis]      [Redis]        [Redis]          ← regional cache / sessions
   [DB]  ◄──── replication ───►[DB]             ← see data choice below
```

### Request flow
1. User resolves `app.example.com` → DNS returns the endpoint for the lowest-latency **healthy** region (or anycast routes to nearest edge).
2. TLS terminates at the nearest CDN POP; static assets come straight from cache.
3. Dynamic API calls go from POP → regional **L7 LB** over a persistent, re-encrypted connection.
4. LB routes by path (`/api/*` → app target group) to a healthy instance in any AZ.
5. App reads from regional cache/DB replica; writes go to the region that owns that data.

### Key decisions and why
| Decision | Why |
|----------|-----|
| CDN with edge TLS termination | Cuts handshake RTTs from ~220 ms to ~10 ms each |
| Latency DNS **or** anycast global LB | DNS is simple but clients cache beyond TTL; anycast fails over in seconds without DNS changes |
| Stateless app servers, sessions in Redis/JWT | Any instance/region can serve any request → no sticky sessions |
| Multi-AZ in each region | AZ failure is common; region failure is rare but must be survivable |
| Health checks on a deep `/ready` endpoint | Shallow checks pass while the DB is down → traffic sent to a broken region |

### Data choice (the hard part)
- **Active-passive:** one writable primary region, read replicas elsewhere. Simple, but writes from India pay ~220 ms, and failover needs promotion (RPO — Recovery Point Objective — of seconds of data loss with async replication).
- **Active-active with data partitioned by home region:** each user's data lives in their home region (also helps data residency laws). Cross-region writes are rare.
- **Globally distributed DB** (Spanner, CockroachDB, DynamoDB Global Tables): easiest for the app, but consensus writes cost cross-region RTTs or accept last-writer-wins conflicts.

### Failure walkthrough — region `us-east-1` goes down
1. Health checks fail (e.g. 3 failures × 10 s interval = **~30 s** to detect).
2. DNS stops returning `us-east-1`; resolvers pick it up after TTL (**60 s**) — but some clients/JVMs cache longer → **anycast avoids this tail**.
3. Remaining regions absorb traffic → must be pre-scaled to handle ~1.5× load (N+1 capacity planning).
4. DB: promote replica if the primary was in that region (automated, with fencing to avoid split-brain).
5. **RTO (Recovery Time Objective):** ~1–5 min; **RPO:** seconds (async) or zero (sync/consensus).

### Trade-offs
- More regions = lower latency + higher availability, but **3× infra cost**, cross-region data transfer charges, and harder consistency.
- Low DNS TTL = faster failover, more DNS queries, still unreliable client caching.

### Interview talking points
- Do the RTT math up front — it justifies the CDN and multi-region decisions.
- Separate **traffic failover** (easy: DNS/anycast) from **data failover** (hard: replication, consistency).
- Mention testing failover regularly (game days) — untested DR is not DR.

---

## Scenario 2: Real-Time Chat at 10M Concurrent Users

**Problem:** Design the networking for a WhatsApp/Slack-style chat: 10M concurrent online users, messages delivered in < 500 ms, works on flaky mobile networks, delivers to offline users later.

### Back-of-envelope numbers
- One persistent connection per online user → **10M concurrent WebSocket connections**.
- A tuned gateway server holds ~**100K–500K** idle connections (memory ~10–50 KB each incl. TLS buffers). At 100K/server → **~100 gateway servers** (+ headroom → ~150).
- Messages: 10M users × 1 msg/min ≈ **~170K msgs/s**, each small (~1 KB) → bandwidth is not the bottleneck; **connection count and fan-out are**.

### Architecture
```
Mobile/Web clients
     │  WSS (WebSocket over TLS, port 443)
     ▼
DNS → L4 Network Load Balancer (TCP passthrough or TLS) — long idle timeout
     │
     ▼
┌─────────────── Gateway tier (stateful: holds connections) ───────────────┐
│ gw-1 … gw-150   each keeps: userId → socket                               │
└─────────┬───────────────────────────────────────────────▲────────────────┘
          │ publish                                        │ deliver
          ▼                                                │
  Chat service (stateless) ──► Message store (Cassandra/DynamoDB)
          │
          ├──► Presence/Session registry (Redis): userId → gw-id
          └──► Pub/Sub backplane (Kafka / Redis Pub/Sub / NATS) keyed by gw-id
                     │
     Offline? ──► Push notification service (APNs/FCM — Apple/Firebase push)
```

### Request flow — Alice sends "Hi" to Bob
1. Alice's app already holds a WSS connection to `gw-17`.
2. `gw-17` forwards the message to the **chat service**, which stores it (durable first) and assigns a message ID.
3. Chat service looks up Bob in the **session registry** → `gw-42`.
4. Publishes to `gw-42`'s channel on the backplane → `gw-42` pushes over Bob's socket.
5. Bob's app sends an **application-level ACK** → "delivered" tick back to Alice.
6. If Bob is offline (no registry entry), the message waits in the store and a **push notification** is sent; Bob syncs on reconnect using his last-seen message ID.

### Key decisions and why
| Decision | Why |
|----------|-----|
| WebSocket over TLS on 443 | Full-duplex, traverses corporate firewalls/proxies |
| **L4** LB in front of gateways | Cheap per-connection handling, millions of long-lived connections; L7 per-request balancing adds nothing for one long connection |
| Gateways separate from business logic | Deploying chat logic doesn't drop 10M connections |
| Session registry + pub/sub backplane | Sender and receiver are on different servers; this is how messages cross |
| App-level ACKs + message IDs | TCP ACK only means "reached the kernel", not "the user's app processed it"; mobile connections die silently |
| Store-then-deliver + client resync | Exactly-once *display* via idempotent message IDs over at-least-once delivery |

### Networking gotchas
- **Idle timeouts:** NAT on mobile carriers and LBs drop idle connections (often 30 s – 5 min). Send **heartbeats** (ping/pong every ~30 s) — but tune them; heartbeats drain mobile battery.
- **Reconnect storms:** a gateway deploy or crash makes 100K clients reconnect at once → use **exponential backoff with jitter** and drain gateways gradually during deploys (send a "reconnect elsewhere" message first).
- **File descriptors / ports:** raise `ulimit -n`; each connection is a file descriptor. Inbound connections don't consume ephemeral ports on the server, but the LB → gateway hop might if the LB proxies (NLB passthrough avoids this).
- **Uneven load:** long-lived connections stick to whichever gateway they landed on; new gateways stay empty → use least-connections and periodically shed connections from hot nodes.

### Trade-offs
- WebSocket vs **SSE + HTTP POST**: SSE is simpler and works over HTTP/2, but chat is truly bi-directional and high-frequency → WebSockets.
- Pub/sub per gateway vs per user channel: per-gateway channels keep the backplane at ~150 topics instead of 10M.

### Interview talking points
- Capacity is in **concurrent connections**, not RPS.
- Explain why the gateway tier is stateful and how you still scale and deploy it.
- Delivery guarantees live at the application layer, not TCP.

---

## Scenario 3: Hybrid Healthcare Integration (On-Prem HL7 → Cloud FHIR)

**Problem:** Hospitals run an on-prem EHR and interface engine sending **HL7 v2** messages (admissions, lab results) over **MLLP/TCP**. You're building a cloud platform that converts these to **FHIR** resources and exposes a FHIR API to partner apps. Constraints: **HIPAA**, no PHI (Protected Health Information) over the public internet unencrypted, nothing in the hospital network exposed to the internet, ~**200 messages/s** peak per hospital, zero message loss.

### Architecture
```
┌──────── Hospital data center (192.168.0.0/16) ────────┐
│ EHR ──► Interface engine (Mirth/Rhapsody/Cloverleaf)  │
│               │ HL7 v2 over MLLP (TCP 2575)            │
│        Firewall + VPN gateway                          │
└───────────────┼────────────────────────────────────────┘
                │  Site-to-site IPsec VPN: 2 tunnels (redundant)
                │  (+ Direct Connect/ExpressRoute for bigger sites)
┌───────────────▼──────── Cloud VPC (10.20.0.0/16) ──────────────────────┐
│  Virtual private gateway / Transit gateway                              │
│        │                                                                │
│  Private subnet: Internal L4 NLB ──► MLLP listener pods (x3, multi-AZ) │
│                                         │ persist raw msg, then ACK     │
│                                         ▼                               │
│                                  Queue (Kafka/SQS) ──► HL7→FHIR mapper  │
│                                                          │              │
│                                                  FHIR server + DB       │
│                                                          ▲              │
│  Public edge: WAF ─► API Gateway (OAuth2/SMART on FHIR) ─┘              │
│               (partner apps over HTTPS/TLS 1.2+)                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### Request flow — a lab result
1. EHR emits an `ORU^R01` (lab result) message; the interface engine sends it over an **MLLP-framed TCP** connection through the VPN.
2. The packet is encrypted by **IPsec** at the hospital's VPN gateway, crosses the internet, is decrypted at the cloud VPN gateway, and is **routed** to the internal NLB's private IP.
3. MLLP listener **writes the raw message to durable storage/queue first**, then returns an HL7 **ACK (`MSA|AA`)**. The engine only moves to the next message after the ACK → no loss.
4. The mapper consumes from the queue, converts to FHIR `Observation`/`DiagnosticReport`, and upserts into the FHIR server using the HL7 **Message Control ID (MSH-10)** as an idempotency key (duplicates from retries are harmless).
5. Partner apps call `GET /fhir/Observation?patient=123` via WAF → API gateway (OAuth2 scopes) → FHIR server over TLS.

### Key decisions and why
| Decision | Why |
|----------|-----|
| IPsec site-to-site VPN, 2 tunnels | Encrypted, quick to set up, hospital exposes nothing publicly; two tunnels for HA |
| Direct Connect/ExpressRoute for large hospitals | Consistent latency, higher throughput; keep VPN as backup |
| Internal **L4** NLB for MLLP | MLLP is raw TCP, not HTTP → L7 LB can't parse it |
| Persist-then-ACK + queue | Decouples ingestion from mapping; a mapper bug doesn't make the hospital back up |
| Idempotent upsert on Message Control ID | Engines retry on timeout → duplicates are guaranteed eventually |
| TLS inside the VPC too (or mTLS between services) | HIPAA expectation of encryption in transit end-to-end, not just over the tunnel |
| Separate public edge for FHIR API | Ingress for partners never touches the hospital tunnel path |

### Networking gotchas (very common in real projects)
- **Overlapping CIDRs:** many hospitals use `10.0.0.0/8` or `192.168.0.0/16`. If two hospitals overlap each other or your VPC → you can't route. Fixes: choose an unusual VPC range (e.g. `100.64.0.0/10` carrier-grade NAT space or a rare `10.x`), or **NAT** at the VPN edge to a unique per-hospital range.
- **MTU / MSS:** IPsec adds ~50–70 bytes → effective MTU ~1400. Large HL7 messages (e.g. embedded PDF reports) hang mid-transfer if PMTUD is blocked. Fix: **MSS clamping** (~1360–1379) on the VPN gateway.
- **Idle TCP drops:** MLLP connections are long-lived and quiet at night; firewalls/NAT kill idle state → next message fails. Fix: TCP keep-alive or periodic heartbeat messages, and reconnect logic in the engine.
- **Firewall rules on both sides:** hospital must allow outbound 2575 to your NLB IPs only; your SG allows 2575 only from the hospital's CIDR via the VPN.
- **Ordering:** some flows (ADT — Admit/Discharge/Transfer — events) need per-patient ordering → partition the queue by patient ID.

### Interview talking points
- Show you know the **protocol layer** dictates the LB type (MLLP = TCP → L4).
- Reliability = **application ACK after durable write**, not TCP delivery.
- Call out CIDR overlap and MTU early — they're the top two real-world hybrid-network failures.

---

## Scenario 4: Video Streaming Platform

**Problem:** A video platform with on-demand video (VOD) and live events. Peak **1M concurrent viewers**, average bitrate **5 Mbps** (1080p).

### Back-of-envelope numbers
- Egress at peak = 1,000,000 × 5 Mbps = **5 Tbps**. No single origin or region can serve this → **CDN is mandatory**.
- With a **95% CDN cache hit ratio**, origin egress = 5% → **250 Gbps**; at 99% → 50 Gbps. Every point of hit ratio is huge money.
- A 2-hour 1080p movie at 5 Mbps ≈ **4.5 GB** per viewer-play.

### Architecture
```
Upload: Creator ──HTTPS (pre-signed URL, multipart)──► Object storage (S3)
                                                        │
                                       Transcoding workers (multiple bitrates)
                                                        │
                                          Segments + manifests (HLS/DASH)
                                                        │
Playback:                                         Origin + Origin Shield
Viewer ──DNS/anycast──► CDN edge POP ──miss──► (one regional mid-tier cache)
        ◄── 2–6 s segments over HTTPS (HTTP/2 or HTTP/3) ──
Control plane: API (auth, catalog, entitlement) → issues signed playback URLs
```

### Request flow — playing a video
1. App calls the **API** (REST over HTTPS) → checks entitlement → returns a **signed manifest URL** (expires in minutes).
2. Player fetches the manifest (`.m3u8`/`.mpd`) from the nearest **CDN POP**: a list of bitrate renditions and segment URLs.
3. Player downloads 2–6 s segments over HTTP; measures throughput and **adapts bitrate** (ABR — Adaptive Bitrate) per segment.
4. Popular segments are CDN hits; a miss goes to the **origin shield** (so 300 POPs don't all hit the origin for the same segment), then origin storage.
5. On mobile, **HTTP/3 (QUIC)** helps: lost packets don't stall other streams, and the connection survives Wi-Fi → 4G switching.

### Key decisions and why
| Decision | Why |
|----------|-----|
| HTTP-based streaming (HLS/DASH), not custom protocol | Cacheable by any CDN, passes firewalls, scales like static files |
| Small segments + ABR | Adapts to changing bandwidth; quick start at low bitrate |
| Origin shield | Collapses cache misses; protects origin during viral spikes |
| Signed URLs / tokens at the CDN | Content protection without hitting your API per segment |
| Pre-signed direct uploads to storage | Large uploads bypass your app servers and LB entirely |
| Multi-CDN with DNS steering | Avoid single-CDN outage; choose cheapest/fastest per region |

### Live streaming: latency vs scale trade-off
| Approach | Latency | Scale | Transport |
|----------|---------|-------|-----------|
| Standard HLS/DASH | 15–30 s | Massive (CDN) | HTTP/TCP |
| LL-HLS / Low-latency DASH | 2–5 s | Massive (CDN) | HTTP/TCP (chunked) |
| WebRTC | < 1 s | Harder; needs SFU (Selective Forwarding Unit) servers, not CDN-cacheable | UDP |

Pick by use case: sports broadcast → LL-HLS; video calls/auctions/interactive → WebRTC.

### Interview talking points
- Lead with the bandwidth math — it forces the CDN answer.
- Explain why HTTP streaming over TCP won despite UDP being "made for media": **cacheability and reach beat raw latency** for one-to-many video.
- Mention the thundering herd on a new release → pre-warm caches / shield.

---

## Scenario 5: Zero-Trust Microservices on Kubernetes

**Problem:** A platform with ~80 microservices on Kubernetes handling sensitive data. Security says: "**No implicit trust inside the network** — every call must be authenticated, encrypted, and authorized; a compromised pod must not reach everything."

### Architecture
```
Internet ─► WAF/CDN ─► Cloud L4 LB ─► Ingress Gateway (Envoy, TLS termination)
                                            │ mTLS
             ┌──────────────────────────────┼───────────────────────────┐
             ▼                              ▼                           ▼
   [orders pod | sidecar] ──mTLS──► [payments pod | sidecar] ──mTLS──► [ledger pod | sidecar]
             │
             └─ NetworkPolicy: orders may call payments:8443 only
Mesh control plane (Istio/Linkerd): issues short-lived certs (SPIFFE IDs), pushes routing/policy
Egress Gateway ─► NAT ─► external APIs (allow-listed domains only)
```

### Request flow — `orders` calls `payments`
1. `orders` app makes a plain gRPC call to `payments:8443`; the **sidecar** intercepts it (iptables redirect).
2. Sidecar opens an **mTLS** connection presenting its cert with identity `spiffe://prod/ns/shop/sa/orders`.
3. `payments`' sidecar verifies the cert chain (mesh CA), checks the **authorization policy** ("orders may call `POST /Charge`"), then forwards to the local app.
4. Sidecars apply **timeouts, retries (with budget), circuit breaking**, and emit metrics/traces for every hop.
5. Independently, a Kubernetes **NetworkPolicy** (L3/L4) only allows `orders` pods to reach `payments` pods on 8443 — defense in depth if the mesh is bypassed.
6. If `payments` must call a card network API, traffic leaves via the **egress gateway** (domain allow-list, audit log, stable NAT IP for the partner's allow-list).

### Key decisions and why
| Decision | Why |
|----------|-----|
| mTLS for every hop | Encryption + **workload identity** (not IP-based trust — pod IPs are ephemeral) |
| Short-lived certs (hours), auto-rotated | Stolen certs expire quickly; no manual cert ops |
| L7 authorization policies | "Who may call which method", not just "which port" |
| NetworkPolicies as well | Defense in depth at L3/L4; default-deny per namespace |
| **L7** balancing via sidecars for gRPC | gRPC multiplexes many requests on one HTTP/2 connection; L4 balancing would pin all traffic to one pod |
| Egress gateway | Limits data exfiltration; one audited exit point |

### Trade-offs
- Sidecars add **~1–3 ms latency per hop** and CPU/memory per pod; ambient/sidecar-less meshes reduce this.
- Operational complexity: the mesh becomes critical infrastructure — its control plane needs HA and careful upgrades.
- Alternative for smaller systems: library-based mTLS + JWT service tokens without a mesh.

### Interview talking points
- "Zero trust" = identity per workload + encrypt everything + least-privilege authorization, enforced at multiple layers.
- Point out the gRPC + L4 load-balancing pitfall — interviewers love it.
- North-south (ingress gateway/API gateway) vs east-west (mesh) separation.

---

## Scenario 6: Troubleshooting Intermittent Outbound Failures

**Problem:** A Java service in private subnets calls a third-party API (`api.partner.com`) via a NAT gateway. Under peak load (~3,000 RPS) you see intermittent **connect timeouts** and `Connection reset` errors; at low load everything's fine. The partner says their side is healthy.

### Systematic debugging (bottom-up through the layers)
| Layer | Check | Tool / signal |
|-------|-------|---------------|
| DNS | Is the partner's IP changing? Is the JVM caching an old IP forever? | `dig api.partner.com`, JVM `networkaddress.cache.ttl` |
| L3 | Route to NAT ok? Packet loss? | VPC flow logs, `traceroute`/`mtr` |
| L4 / NAT | Connection count, port allocation errors | NAT gateway metrics (e.g. `ErrorPortAllocation`, active connections), `ss -s`, `netstat` TIME_WAIT counts |
| TLS | Handshake failures/latency spikes | client logs, `openssl s_client` |
| L7 | Are we opening a **new connection per request**? | HTTP client config, connection pool metrics |

### Root cause (classic)
- The HTTP client was created **per request** with no connection pooling → every call does a new TCP + TLS handshake.
- 3,000 RPS × each connection lingering in **TIME_WAIT/NAT tracking** for ~60 s+ → **~180,000 connections** tracked toward **one destination IP:port**.
- A NAT gateway uses its public IP's source ports to tell connections apart. Toward a single destination, one public IP gives at most **~64K ports** (cloud NAT gateways commonly cap around ~55K simultaneous connections per unique destination per IP).
- Ports run out → new connections can't be allocated → **timeouts/resets at peak only**.

### The math that proves it
```
Needed concurrent tuples ≈ new_connections_per_sec × connection_lifetime
                         ≈ 3,000/s × 60 s = 180,000
Available per NAT IP per destination ≈ ~55,000–64,000
→ exhausted at roughly 900–1,000 new connections/s
```

### Fixes (in order of impact)
1. **Connection pooling + keep-alive** (reuse one HTTP client; e.g. Apache/OkHttp pool or Spring `WebClient` with a shared pool). 3,000 RPS at ~50 ms latency needs only ~150 concurrent connections. **Problem gone.**
2. Use **HTTP/2** to the partner if supported → many requests multiplexed on a few connections.
3. Set sane **timeouts** (connect ~1–2 s, read per SLA) and **retries with backoff + jitter** — never unbounded retries, which amplify the overload.
4. If you truly need more outbound connections: add **more public IPs to the NAT gateway** or more NAT gateways, or spread across multiple destination IPs.
5. Fix DNS caching so the client follows the partner's IP changes (bounded JVM DNS TTL).
6. Add alerts on NAT port allocation errors and pool exhaustion.

### Interview talking points
- "Works at low load, fails at high load" → think **resource exhaustion**: ports, file descriptors, connection pools, threads.
- Show the multiplication (rate × lifetime) — it turns a guess into a diagnosis.
- Connection reuse is simultaneously the performance fix and the reliability fix.

---

## 38. Outro — Cheat Sheet & Interview Checklist

**One-line summary of each concept:**

| Concept | One line |
|---------|----------|
| OSI | 7 layers of responsibility; tells you what each component can see and decide on |
| Packet | Data chopped into headered units; MTU ~1500 bytes |
| IP | L3 logical address; private ranges need NAT |
| Subnet/CIDR | Carve address space into isolated tiers per AZ |
| MAC | L2 hardware address for the next hop |
| Port | Identifies the process; 5-tuple identifies the connection |
| Switch | Forwards frames by MAC within a LAN |
| ARP | IP → MAC on local network |
| DHCP | Auto-assigns IP/gateway/DNS — IPs are ephemeral |
| Router | Forwards packets between networks by longest prefix match |
| BGP / Anycast | Internet routing; same IP served from many places |
| NAT | Many private IPs share one public IP; outbound-only by default |
| DNS | Names → IPs; also a routing/failover tool via TTLs |
| TCP | Reliable, ordered, handshake cost — reuse connections |
| UDP | Fast, no guarantees — real-time & simple queries |
| QUIC | UDP-based TCP+TLS replacement behind HTTP/3 |
| HTTP/HTTPS | Stateless request/response; methods, status codes, caching |
| WebSocket/SSE | Persistent connections for real-time |
| TLS / mTLS | Encryption + identity; mTLS authenticates both sides |
| Firewall | Allow/deny by IP/port/app; security groups are stateful |
| VPN | Encrypted tunnel for site-to-site or remote access |
| Proxy | Forward = acts for clients; reverse = acts for servers |
| Load balancer | Spreads traffic, health-checks, enables zero-downtime |
| CDN | Cache and terminate close to users |
| API Gateway / Mesh | North-south API policy / east-west reliability & mTLS |

**Interview checklist — networking points to raise in any design:**
- [ ] How do users reach us? DNS strategy (GeoDNS, failover, TTLs), CDN, anycast.
- [ ] Where is TLS terminated? Is traffic re-encrypted internally (compliance)?
- [ ] L4 or L7 load balancing, and why? Health checks? Stickiness avoided?
- [ ] Protocol choices: REST vs gRPC vs WebSocket/SSE; HTTP/2/3.
- [ ] Network segmentation: public / private / data subnets, security groups, multi-AZ.
- [ ] Egress: NAT gateway, stable IPs, egress proxy, private endpoints.
- [ ] Hybrid connectivity: VPN vs dedicated link, CIDR planning.
- [ ] Resilience: timeouts, retries + backoff + jitter, circuit breakers, rate limiting (429).
- [ ] Security: WAF, DDoS protection, zero-trust / mTLS, least-privilege rules.
- [ ] Latency: RTT math, connection reuse, caching, data locality.

**Common follow-up questions to practice:**
1. What happens when you type a URL? (Section 29)
2. TCP vs UDP — when would you pick UDP?
3. L4 vs L7 load balancer — trade-offs?
4. How does DNS-based failover work, and what are its limits?
5. Forward vs reverse proxy?
6. How would you secure service-to-service communication?
7. Why are WebSockets hard to scale, and how do you do it?
8. How does HTTPS prove the server is who it claims to be?
9. Design the network for a multi-region, HA web app.
10. A service intermittently fails to connect to a third-party API under load — what could it be? *(ephemeral port / NAT connection exhaustion, DNS caching, missing pooling, timeouts)*

**Suggested next step in the learning path:** Caching → Databases & Replication → Messaging/Queues → Consistency & Consensus → Rate Limiting → Observability.
