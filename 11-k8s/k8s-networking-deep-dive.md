# Kubernetes Networking Deep Dive — System Design Notes

> Goal: understand Kubernetes networking from the packet up — how Pods get IPs, how packets cross nodes, how Services, DNS, Gateways, egress, NetworkPolicies and service meshes really work — and how to design, scale, secure and troubleshoot cluster networking at Staff/Principal level.
>
> Progression: **The network model → Pod networking on a node → Pod-to-Pod across nodes → CNI plugins → IP address planning → Services & EndpointSlices → kube-proxy modes → Service types & external traffic → Traffic policies & topology → DNS → Ingress vs Gateway API → Cloud load balancers → Egress → NetworkPolicy → Cluster-wide policies → Service mesh → Multi-cluster → Performance & scale → Observability → Troubleshooting → Design scenarios → Interview Q&A → Cheat sheet**
>
> Status notes are current as of **December 2026** (Kubernetes 1.35+ era).
>
> Prerequisites and related notes: `10-linux/networking-system-design-notes.md` (Part 10: packet path, netfilter/conntrack, namespaces/veth, eBPF, ndots trap), `11-k8s/k8s.md` (Services, Ingress basics, NetworkPolicy basics), `05-microservices-operations/service-discovery-service-mesh-notes.md`, `02-traffic-and-edge/load-balancers-proxies-system-design-notes.md`.

---

## Table of Contents

**Part 1 — Pod Networking**
1. [The Kubernetes Network Model](#1-the-kubernetes-network-model)
2. [Pod Networking on a Single Node](#2-pod-networking-on-a-single-node)
3. [Pod-to-Pod Across Nodes](#3-pod-to-pod-across-nodes)
4. [CNI Plugins Compared (incl. AKS, EKS, GKE)](#4-cni-plugins-compared-incl-aks-eks-gke)
5. [IP Address Planning & Dual-Stack](#5-ip-address-planning--dual-stack)

**Part 2 — Services & DNS**
6. [Services & EndpointSlices](#6-services--endpointslices)
7. [kube-proxy Modes & the Service Packet Path](#7-kube-proxy-modes--the-service-packet-path)
8. [Service Types & External Traffic](#8-service-types--external-traffic)
9. [Traffic Policies & Topology-Aware Routing](#9-traffic-policies--topology-aware-routing)
10. [Cluster DNS (CoreDNS)](#10-cluster-dns-coredns)

**Part 3 — North-South Traffic**
11. [Ingress vs Gateway API](#11-ingress-vs-gateway-api)
12. [Cloud Load Balancer Integration](#12-cloud-load-balancer-integration)
13. [Egress Traffic](#13-egress-traffic)

**Part 4 — Security & East-West**
14. [NetworkPolicy Deep Dive](#14-networkpolicy-deep-dive)
15. [Cluster-Wide & Extended Policies](#15-cluster-wide--extended-policies)
16. [Service Mesh: Sidecar vs Ambient](#16-service-mesh-sidecar-vs-ambient)
17. [Multi-Cluster Networking](#17-multi-cluster-networking)

**Part 5 — Operations**
18. [Performance & Scale Limits](#18-performance--scale-limits)
19. [Network Observability](#19-network-observability)
20. [Troubleshooting Runbook](#20-troubleshooting-runbook)
21. [Design Scenarios](#21-design-scenarios)
22. [Interview Q&A](#22-interview-qa)
23. [Cheat Sheet](#23-cheat-sheet)

---

# Part 1 — Pod Networking

## 1. The Kubernetes Network Model

Kubernetes doesn't implement Pod networking itself. It defines **rules**, and a **CNI plugin** implements them.

**The rules:**
1. Every Pod gets its **own IP address** (all containers in a Pod share it).
2. Pods can reach all other Pods **without NAT**: the IP a Pod sees for itself is the IP others see.
3. Node agents (kubelet, system daemons) can reach all Pods on that node.
4. NetworkPolicies may restrict the above.

**The four communication problems and who solves them:**
| Problem | Solved by |
|---|---|
| Container ↔ container in the same Pod | Shared network namespace → `localhost` |
| **Pod ↔ Pod** (same or different node) | **CNI plugin** (bridge/routes on the node + overlay, routing or cloud VPC between nodes) |
| **Pod → Service** | Service virtual IP + **kube-proxy** (or an eBPF replacement) + **CoreDNS** |
| **External → Service** | NodePort / LoadBalancer Services, **Ingress / Gateway API**, cloud load balancers |

```
                      ┌──────────────── CLUSTER ────────────────────────────────────┐
Internet ─► Cloud LB ─┼─► Gateway/Ingress Pods ─► Service VIP ─► Pod IPs            │
                      │                              ▲                              │
                      │   Pod A ──"orders.shop"──► CoreDNS ─► Service VIP ─► Pod B  │
                      │      │                                                      │
                      │      └── egress ─► SNAT / egress gateway / NAT gateway ─────┼─► external APIs
                      └─────────────────────────────────────────────────────────────┘
Three address spaces:  Node IPs (VPC/VNet)   ·   Pod IPs (pod CIDR)   ·   Service IPs (service CIDR, virtual)
```

**Key insight:** Service IPs are **virtual**. No interface owns them; they exist only as rules (iptables/nftables/eBPF) that rewrite destination addresses to Pod IPs.

---

## 2. Pod Networking on a Single Node

### What happens when a Pod starts
```
kubelet ──CRI──► container runtime (containerd)
                   1. creates the Pod sandbox ("pause" container) + NEW NETWORK NAMESPACE
                   2. calls the CNI plugin binary:  ADD <container-id> <netns-path>
                         (config from /etc/cni/net.d/*.conflist, binaries in /opt/cni/bin)
CNI plugin:        3. creates a veth pair: one end "eth0" inside the Pod netns, one end on the host
                   4. IPAM assigns a Pod IP (from the node's pod CIDR, a pool, or the cloud VPC)
                   5. sets routes (Pod default route → host side) and host routes to the Pod
                   6. returns the IP to the runtime → kubelet reports it in Pod status
App containers join the pause container's network namespace (same IP, same localhost).
On Pod deletion: CNI DEL releases the IP and removes interfaces.
```

### Two common node-local designs
```
(a) BRIDGE (e.g., Flannel, bridge plugin)          (b) ROUTED / point-to-point (e.g., Calico, Cilium)
┌──────────────── Node ─────────────────┐          ┌──────────────── Node ────────────────────┐
│ Pod A 10.244.1.5     Pod B 10.244.1.6 │          │ Pod A 10.244.1.5      Pod B 10.244.1.6   │
│   eth0                 eth0           │          │   eth0                  eth0             │
│    │ veth               │ veth        │          │    │ veth (cali123)      │ veth (cali456) │
│ ┌──┴────────────────────┴──┐          │          │    └── host routes: 10.244.1.5 dev cali123│
│ │ bridge cni0 10.244.1.1   │ ← L2     │          │                     10.244.1.6 dev cali456│
│ └────────────┬─────────────┘ switch   │          │    no bridge; host kernel ROUTES (L3);   │
│              │ host routing / overlay │          │    eBPF CNIs may bypass the host stack   │
│           eth0 (node) 10.0.1.10       │          │           eth0 (node) 10.0.1.10          │
└───────────────────────────────────────┘          └──────────────────────────────────────────┘
```

### CNI specification essentials
| Concept | Detail |
|---|---|
| Operations | `ADD`, `DEL`, `CHECK`, `STATUS`, `GC` (newer spec versions add GC/STATUS) |
| Config | JSON `.conflist` with a **plugin chain** (e.g., main plugin → `portmap` → `bandwidth` → `tuning`) |
| IPAM plugins | `host-local` (per-node range), `dhcp`, `static`, CNI-specific (Calico IPAM, Cilium cluster-pool), cloud IPAM |
| Delivery | CNIs usually run a DaemonSet that installs binaries/config and an agent that programs the dataplane |
| Multiple interfaces | **Multus** (meta-plugin) attaches extra networks (e.g., SR-IOV for telco/HPC); the default network still handles cluster traffic |

**Hands-on look at a node:**
```bash
crictl pods; crictl inspectp <pod-id> | grep -i netns      # find the Pod network namespace
ip netns list                                             # (may need the runtime's netns path)
nsenter --net=/var/run/netns/<cni-xxxx> ip addr           # Pod's view: eth0 + lo
ip link show type veth                                    # host ends of veth pairs
ip route                                                  # routes to local Pod IPs, other nodes' pod CIDRs
ls /etc/cni/net.d/ ; cat /etc/cni/net.d/*.conflist        # which CNI and chain
```

---

## 3. Pod-to-Pod Across Nodes

Three ways to move a packet from Pod A (node 1) to Pod C (node 2):

### (1) Overlay (encapsulation): VXLAN / Geneve / IP-in-IP
```
Pod A 10.244.1.5 ──► node1 ──────────────────────────────────────────► node2 ──► Pod C 10.244.2.7
                       │  ENCAPSULATE                                    │  DECAPSULATE
                       ▼                                                 ▲
   ┌───────────────────────────────────────────────────────────────────────────┐
   │ outer IP 10.0.1.10 → 10.0.1.11 │ UDP 4789 (VXLAN) │ inner IP 10.244.1.5 → 10.244.2.7 │ data │
   └───────────────────────────────────────────────────────────────────────────┘
   The underlying network only sees node IPs → works on any network, no route changes needed.
   Cost: ~50 bytes overhead (VXLAN) → Pod MTU must be smaller (e.g., 1450 on a 1500 network), some CPU.
```

### (2) Native routing (no encapsulation)
```
node1 knows "10.244.2.0/24 via 10.0.1.11" (and vice versa)
  learned via BGP (Calico, Cilium BGP, kube-router) or programmed into cloud route tables
Pod A ──► node1 ──(plain IP packet 10.244.1.5 → 10.244.2.7)──► node2 ──► Pod C
Fast, no MTU loss; requires the network (or cloud routing) to know Pod CIDRs; route table limits apply.
```

### (3) Cloud VPC-native ("Pods are first-class VPC citizens")
```
Pod IPs come from the VPC/VNet subnet itself (secondary IPs / IP prefixes on node NICs)
Pod A 10.0.2.15 ──► node1 NIC ──(VPC fabric routes it like any VM IP)──► node2 NIC ──► Pod C 10.0.3.22
No overlay, Pods directly reachable from VMs, firewalls and peered networks.
Cost: consumes VPC IP addresses quickly → IP planning becomes critical (§5).
```

| | Overlay | Native routing (BGP) | Cloud VPC-native |
|---|---|---|---|
| Underlay requirements | None (just node-to-node IP) | Routers/cloud routes must carry Pod CIDRs | Cloud provider integration |
| Performance | Slight overhead (encap, MTU) | Best | Best |
| Pod IPs visible outside cluster | No (need NAT/LB) | Yes (if routes are advertised) | **Yes** |
| IP consumption from VPC | Only nodes | Only nodes | **Nodes + every Pod** |
| Examples | Flannel VXLAN, Calico VXLAN/IPIP, Cilium VXLAN/Geneve, Azure CNI Overlay | Calico BGP, Cilium native routing, kubenet (cloud routes) | AWS VPC CNI, Azure CNI (pod subnet), GKE VPC-native |

**MTU rule:** Pod MTU = path MTU − encapsulation overhead (and minus IPsec/WireGuard overhead if node-to-node encryption is on). Wrong MTU causes the classic "small requests work, large ones hang" bug.

**Encryption in transit between nodes:** WireGuard or IPsec in the CNI (Cilium, Calico), or mTLS in a service mesh. Cloud VPCs often encrypt at the physical layer, but regulated workloads usually still require workload-level encryption.

---

## 4. CNI Plugins Compared (incl. AKS, EKS, GKE)

### General-purpose CNIs
| CNI | Dataplane | Networking modes | NetworkPolicy | Notable |
|---|---|---|---|---|
| **Flannel** | Linux bridge + VXLAN | Overlay | No (pair with others) | Simplest; dev/small clusters |
| **Calico** | iptables/nftables, **eBPF**, Windows HNS | BGP routing, VXLAN, IPIP | **Yes** + extended Calico policies (global, tiers) | Mature, enterprise features, WireGuard |
| **Cilium** | **eBPF** | Native routing, VXLAN/Geneve, cloud IPAM | **Yes** + L7 & FQDN policies | kube-proxy replacement, Hubble observability, ClusterMesh, mesh features, egress gateway |
| Antrea | Open vSwitch | Overlay / routed | Yes + tiers | VMware ecosystem |
| OVN-Kubernetes | OVN/OVS | Overlay | Yes + AdminNetworkPolicy | OpenShift default |
| Multus | Meta-plugin | Attaches multiple networks | — | Telco, SR-IOV, NFV |

### Managed Kubernetes options
| Provider | Option | How Pods get IPs | Trade-offs |
|---|---|---|---|
| **AKS** | **Azure CNI Overlay** | Private pod CIDR (overlay), node IPs from VNet | Saves VNet IPs; Pods not directly routable from VNet (SNAT to node IP for egress) |
| | Azure CNI (pod subnet / dynamic allocation) | Pod IPs from a VNet subnet | Pods directly reachable; plan large subnets |
| | **Azure CNI Powered by Cilium** | Overlay or VNet IPs + Cilium eBPF dataplane | eBPF performance, Cilium NetworkPolicy (some advanced features vary) |
| | kubenet | Node-local pod CIDRs + route tables | **Being retired** (Microsoft announced retirement in 2028); migrate to Azure CNI Overlay |
| | BYO CNI | Install your own CNI | Full control, full responsibility |
| **EKS** | **Amazon VPC CNI** | Secondary IPs or **/28 prefixes** on ENIs | Pods are VPC IPs; max Pods per node limited by ENIs/IPs (prefix delegation raises it); **security groups for Pods**; custom networking to use secondary CIDRs |
| | Cilium/Calico (chaining or overlay) | Overlay or chained with VPC CNI | Policy/observability features; overlay saves VPC IPs |
| **GKE** | VPC-native (alias IP ranges) | Pod ranges as secondary VPC ranges | Pods routable in VPC; plan secondary ranges |
| | **GKE Dataplane V2** | Cilium-based eBPF dataplane | NetworkPolicy built in, logging, kube-proxy replacement |

**Choosing a CNI:** IP budget (VPC-native vs overlay), need for Pod IPs routable from outside, policy features (L7, FQDN, cluster-wide tiers), scale (eBPF dataplanes scale Services/policies better), observability (Hubble), Windows nodes support, and what your managed platform supports.

---

## 5. IP Address Planning & Dual-Stack

### Three ranges to plan
| Range | Example | Notes |
|---|---|---|
| **Node subnet(s)** | `10.10.0.0/20` (VNet/VPC) | Node count + surge for upgrades + internal LBs |
| **Pod CIDR** | `10.244.0.0/16` (overlay) or VPC subnets (VPC-native) | Per-node blocks (e.g., /24 = up to ~110 Pods per node by default kubelet limit) |
| **Service CIDR** | `10.96.0.0/16` | Virtual IPs for ClusterIP Services; must not overlap anything you route to |

### Sizing example (VPC-native, the dangerous case)
```
300 nodes × 30 Pods/node = 9,000 Pod IPs
+ surge during node-pool upgrades (e.g., +20% nodes → +1,800)
+ warm IP pools some CNIs pre-allocate per node (can double consumption!)
+ internal load balancers, private endpoints, future growth (2–3×)
→ need ~32,000 addresses → at least a /17 just for Pods
With an overlay: VPC only needs ~400 node IPs; Pods use a non-routed /16 (reusable across clusters)
```

| IP exhaustion symptom | Fix |
|---|---|
| Pods stuck `ContainerCreating` with "failed to assign an IP address" | Bigger/extra subnets, prefix delegation (EKS), overlay mode, reduce warm pools |
| Can't peer VNets/VPCs (overlapping ranges) | Plan a global IP registry; overlay pod CIDRs that never leave the cluster can be reused |
| Service CIDR full | Since Kubernetes 1.33, the **ServiceCIDR / IPAddress APIs** (stable) allow adding Service CIDRs without rebuilding the cluster |

**Max Pods per node** is bounded by: kubelet `maxPods` (default 110), CNI/IPAM block size, cloud ENI/IP limits (EKS), and node resources.

### Dual-stack (IPv4 + IPv6)
- Stable since Kubernetes 1.23: Pods and Services can have both families (`ipFamilyPolicy: PreferDualStack`, `ipFamilies: [IPv4, IPv6]`).
- IPv6-only clusters remove IP exhaustion entirely but need IPv6-capable dependencies (NAT64/DNS64 for IPv4-only external services).
- Common in very large clusters (IPv6 pod networking on EKS, for example) and telco.

---

# Part 2 — Services & DNS

## 6. Services & EndpointSlices

```
Service "orders" (selector: app=orders, port 80 → targetPort 8080, ClusterIP 10.96.40.12)
      │
      ▼ EndpointSlice controller watches Pods matching the selector
EndpointSlice "orders-abc12"  (max ~100 endpoints per slice by default; many slices for big Services)
  10.244.1.5:8080  ready=true   serving=true   terminating=false   zone=a  node=n1
  10.244.2.7:8080  ready=true   serving=true   terminating=false   zone=b  node=n2
  10.244.3.9:8080  ready=false  serving=false  terminating=false   (readiness probe failing)
  10.244.1.8:8080  ready=false  serving=true   terminating=true    (shutting down, still serving)
      │
      ▼ consumed by: kube-proxy / eBPF dataplane on every node, ingress/gateway controllers,
                     service meshes, CoreDNS (headless Services)
```

| Concept | Detail |
|---|---|
| **EndpointSlices** | Scalable replacement for the legacy `Endpoints` object (which is **deprecated** since 1.33 for new consumers); updating one Pod rewrites only one small slice instead of one giant object |
| Readiness | Only `ready` endpoints receive new traffic; readiness probes control this |
| **Terminating endpoints** | During shutdown, endpoints are marked terminating; proxies can still use `serving` terminating endpoints if no ready ones exist (smoother rollouts) |
| Topology fields | `zone`, `nodeName`, and **hints** used by topology-aware routing (§9) |
| Services without selectors | You (or a controller) manage EndpointSlices manually → point a Service at external IPs or another cluster |
| `publishNotReadyAddresses` | Include unready Pods (StatefulSet peer discovery) |
| Session affinity | `sessionAffinity: ClientIP` (by source IP, with timeout); prefer stateless apps instead |

---

## 7. kube-proxy Modes & the Service Packet Path

### What kube-proxy does
Runs on every node, watches Services and EndpointSlices, and programs the kernel so that traffic to `ServiceIP:port` is load-balanced (DNAT) to a Pod IP. **It is not in the data path itself**; the kernel (or eBPF) is.

### The packet path for ClusterIP (iptables/nftables modes)
```
Pod A (10.244.1.5) connects to orders 10.96.40.12:80
   │
   ▼ node1 netfilter (PREROUTING/OUTPUT): Service rule matches 10.96.40.12:80
   │   → random/probabilistic choice of an endpoint → DNAT to 10.244.2.7:8080
   │   → conntrack records the translation (reply packets are un-DNATed automatically)
   ▼ routed like normal Pod-to-Pod traffic (§3) to node2 → Pod C
Reply: Pod C → Pod A; conntrack on node1 rewrites source 10.244.2.7:8080 back to 10.96.40.12:80
Load balancing is per CONNECTION, not per request → long-lived connections (gRPC, HTTP/2) stick to one Pod.
```

### Modes
| Mode | How | Status (2026) | Notes |
|---|---|---|---|
| **iptables** | Chains of rules per Service/endpoint | Default mode today | Rule updates slow down with tens of thousands of Services/endpoints; rule matching is sequential-ish |
| **nftables** | nftables sets/maps (more efficient lookups and incremental updates) | **GA since 1.33; recommended on Linux** (kernel ≥ 5.13; planned to become the default) | Intentionally not 100% identical to iptables behavior (e.g., NodePorts on localhost) — test before switching |
| **IPVS** | Kernel IPVS load balancer + iptables for extras | **Deprecated since 1.35; removal planned for 1.40** | Migrate to nftables |
| **eBPF replacement** (Cilium, Calico eBPF, GKE Dataplane V2) | eBPF maps attached at sockets/tc/XDP; no kube-proxy | Production-proven | Socket-level load balancing (translate at `connect()`), better scale, Maglev consistent hashing, DSR options |
| kernelspace | Windows HNS | — | Windows nodes |

```bash
# Which mode? (kubeadm-style clusters)
kubectl -n kube-system get configmap kube-proxy -o yaml | grep -E "mode:"
kubectl -n kube-system logs ds/kube-proxy | grep -i proxier
# Inspect rules
iptables-save -t nat | grep orders            # iptables mode
nft list table ip kube-proxy | less           # nftables mode
cilium-dbg service list                       # Cilium eBPF (inside cilium agent Pod)
conntrack -L -d 10.96.40.12                   # active translations
```

---

## 8. Service Types & External Traffic

| Type | What it creates | Typical use |
|---|---|---|
| **ClusterIP** | Virtual IP inside the cluster | Internal service-to-service |
| **Headless** (`clusterIP: None`) | No VIP; DNS returns Pod IPs (A/AAAA + SRV) | StatefulSets, client-side load balancing (gRPC), databases |
| **NodePort** | Port 30000–32767 on **every** node → Service | Building block for external LBs; dev/test |
| **LoadBalancer** | NodePort + cloud LB provisioned by the cloud controller (or MetalLB on-prem) | Exposing L4 services; Gateway/Ingress controller entry |
| **ExternalName** | DNS CNAME to an external host | Alias for external DBs/APIs (no proxying, no ports remapping) |

### LoadBalancer traffic paths and `externalTrafficPolicy`
```
externalTrafficPolicy: Cluster (default)                  externalTrafficPolicy: Local
Client 203.0.113.9                                        Client 203.0.113.9
   │                                                         │
Cloud LB ─► ANY node (even without a backend Pod)          Cloud LB ─► ONLY nodes with a ready backend Pod
   │  node SNATs source to its own IP, may forward            │  (LB health-checks healthCheckNodePort;
   ▼  to a Pod on ANOTHER node (extra hop)                    ▼   nodes without Pods report unhealthy)
Pod sees source = node IP  ✗ client IP lost              Pod sees source = 203.0.113.9  ✓ client IP preserved
Even spread across Pods ✓                                No extra hop ✓; uneven spread if Pods are unevenly
                                                         distributed across nodes ✗; draining must be handled
```

| Option | Detail |
|---|---|
| **Container-native load balancing** | Cloud LB targets **Pod IPs directly** (GKE NEGs, AWS Load Balancer Controller `target-type: ip`, Azure Application Gateway for Containers) → no NodePort hop, accurate health checks, client IP via proxy protocol or X-Forwarded-For |
| Internal LBs | Annotations/classes for private LBs (`service.beta.kubernetes.io/azure-load-balancer-internal: "true"`, AWS `internal` scheme) |
| `loadBalancerClass` | Choose which controller implements the LB (e.g., AWS LB Controller vs legacy in-tree) |
| `loadBalancerSourceRanges` | Restrict client CIDRs at the LB/NSG level |
| LoadBalancer IP mode (`ipMode: VIP` vs `Proxy`, stable) | Tells kube-proxy whether in-cluster traffic to the LB IP may be short-circuited to Pods, or must go through the external proxy LB (needed when the LB does TLS/proxy protocol) |
| Source IP behind L7 | Use `X-Forwarded-For`/`Forwarded` or PROXY protocol; trust only your own proxies |

---

## 9. Traffic Policies & Topology-Aware Routing

| Field | Values | Effect |
|---|---|---|
| `externalTrafficPolicy` | `Cluster` / `Local` | External traffic: spread vs keep on the receiving node (client IP preserved) |
| `internalTrafficPolicy` | `Cluster` / `Local` | In-cluster traffic: `Local` = only endpoints on the same node (e.g., node-local agents like log collectors, NodeLocal DNS); no fallback → traffic dropped if none local |
| **`trafficDistribution`** | **`PreferSameZone`**, **`PreferSameNode`** (stable in 1.35); `PreferClose` = deprecated alias of PreferSameZone | **Prefer** nearby endpoints, fall back to any healthy endpoint |

```
Zone A                         Zone B                         Zone C
client Pod ──► orders Pod (A)  orders Pod (B)                 orders Pod (C)
   └── with PreferSameZone: traffic stays in zone A while A has healthy endpoints
       → lower latency, no cross-zone data transfer charges
       → risk: zone A overload if traffic per zone is uneven (autoscale per zone / spread Pods evenly)
```

**Design notes:**
- Cross-zone traffic is billed by most clouds; for chatty microservices it can be a major cost line.
- Combine with **topology spread constraints** so each zone has enough endpoints.
- Service meshes offer richer locality-aware load balancing and failover (region/zone/subzone priorities, outlier detection).

---

## 10. Cluster DNS (CoreDNS)

### Records
| Query | Answer |
|---|---|
| `orders.shop.svc.cluster.local` (ClusterIP) | A/AAAA → Service VIP |
| `orders.shop.svc.cluster.local` (headless) | A/AAAA → **all ready Pod IPs** |
| `db-0.db.shop.svc.cluster.local` (StatefulSet + headless) | A → that Pod's IP (stable name) |
| `_grpc._tcp.orders.shop.svc.cluster.local` | SRV → port + target |
| `10-244-1-5.shop.pod.cluster.local` | Pod A record (by IP-derived name) |
| `api.partner.com` | Forwarded upstream (node resolver or configured forwarders) |

### How Pods resolve
```
Pod /etc/resolv.conf  (dnsPolicy: ClusterFirst — the default)
  nameserver 10.96.0.10                 ← kube-dns Service → CoreDNS Pods
  search shop.svc.cluster.local svc.cluster.local cluster.local <node search domains>
  options ndots:5
→ short names ("orders") resolve via search domains
→ external names with < 5 dots try every search domain FIRST → query amplification (the "ndots trap",
  see the Linux networking notes §38)
```

| `dnsPolicy` | Behavior |
|---|---|
| `ClusterFirst` | Cluster DNS, upstream for others (default) |
| `Default` | Inherit the node's resolver config |
| `ClusterFirstWithHostNet` | For `hostNetwork: true` Pods that still need cluster names |
| `None` | Use only `dnsConfig` you supply |

### CoreDNS at scale
| Problem | Fix |
|---|---|
| CoreDNS CPU/latency spikes | Autoscale CoreDNS (cluster-proportional autoscaler / HPA); cache plugin settings |
| ndots amplification | FQDNs with trailing dots, `dnsConfig.options ndots: "2"` for external-heavy apps |
| Occasional 5-second DNS delays | conntrack races on UDP → **NodeLocal DNSCache** (DaemonSet cache on each node, TCP to CoreDNS) |
| Custom domains / conditional forwarding | CoreDNS `forward` / stub domains in the Corefile ConfigMap |
| Observability | CoreDNS Prometheus metrics: request rate, latency, `SERVFAIL`/`NXDOMAIN` rates, cache hits |

---

# Part 3 — North-South Traffic

## 11. Ingress vs Gateway API

### Ingress (legacy, frozen)
- One resource mixing infrastructure and routing; advanced features via **controller-specific annotations** (non-portable).
- The community **ingress-nginx** controller was retired in 2026 → migrate to a Gateway API implementation (tools such as `ingress2gateway` help translate resources).

### Gateway API (the standard)
```
Infrastructure provider     Cluster operator                 Application developer
┌──────────────────┐       ┌──────────────────────────┐     ┌──────────────────────────────┐
│ GatewayClass     │◄──────│ Gateway                  │◄────│ HTTPRoute / GRPCRoute /      │
│ "which           │       │ listeners: :443 HTTPS    │     │ TLSRoute / TCPRoute / UDPRoute│
│ implementation"  │       │ hostnames, TLS certs,    │     │ matches → backendRefs        │
│ (Envoy Gateway,  │       │ allowedRoutes (which     │     │ (Services, weights, filters) │
│ Istio, Cilium,   │       │ namespaces may attach)   │     └──────────────────────────────┘
│ NGINX Gateway    │       │ (+ ListenerSet: teams add│        ReferenceGrant: allow a route
│ Fabric, cloud    │       │ listeners to a shared    │        in ns A to reference a Service/
│ gateways)        │       │ Gateway)                 │        Secret in ns B
└──────────────────┘       └──────────────────────────┘
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: public, namespace: infra }
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        certificateRefs: [{ name: wildcard-example-com }]
      allowedRoutes:
        namespaces: { from: Selector, selector: { matchLabels: { gateway-access: public } } }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: patient-api, namespace: clinical }
spec:
  parentRefs: [{ name: public, namespace: infra }]
  hostnames: ["api.example.com"]
  rules:
    - matches: [{ path: { type: PathPrefix, value: /patients } }]
      backendRefs:
        - { name: patient-api, port: 80, weight: 90 }
        - { name: patient-api-canary, port: 80, weight: 10 }     # canary split
    - matches: [{ headers: [{ name: x-beta-user, value: "true" }] }]
      backendRefs: [{ name: patient-api-canary, port: 80 }]
```

### Recent evolution
| Release | Highlights |
|---|---|
| v1.0 (2023) | Gateway, GatewayClass, HTTPRoute GA |
| v1.1–v1.4 | GRPCRoute GA, mesh support (GAMMA), BackendTLSPolicy, supported-features reporting |
| **v1.5** (early 2026) | Promoted to Standard: **ListenerSet, TLSRoute, HTTPRoute CORS filter, client certificate validation, certificate selection for TLS origination, ReferenceGrant**; release-train model |
| **v1.6** (mid 2026) | **TCPRoute and UDPRoute** to Standard; new experimental `XBackend` resource for backend configuration |

**Standard vs Experimental channels:** Standard = stable guarantees; Experimental = new features that may change. Production platforms should install Standard CRDs unless a feature is essential.

**GAMMA (Gateway API for mesh):** the same Route resources attach to a Service (parentRef: Service) to configure east-west mesh traffic (Istio, Linkerd, Cilium).

| | Ingress | Gateway API |
|---|---|---|
| Role separation | No | Yes (class / gateway / routes) |
| Protocols | HTTP(S) | HTTP, gRPC, TLS, TCP, UDP |
| Traffic splitting, header matching, mirroring, rewrites | Annotations (non-portable) | Portable spec fields |
| Cross-namespace | Limited | Explicit (allowedRoutes, ReferenceGrant) |
| Conformance tests | No | Yes, per feature |

---

## 12. Cloud Load Balancer Integration

```
Option A: L4 cloud LB → NodePort → kube-proxy → Gateway Pods → backend Pods   (two hops, SNAT unless Local)
Option B: L4 cloud LB → Gateway Pod IPs directly (container-native)   → backend Pods
Option C: Cloud L7 LB (managed Gateway/Ingress implementation) → backend Pod IPs directly
          (GKE Gateway, AWS ALB via LB Controller, Azure Application Gateway for Containers)
```

| Decision | Considerations |
|---|---|
| Where TLS terminates | Cloud LB (managed certs, WAF) vs in-cluster gateway (cert-manager, mTLS to backends) vs both (re-encrypt) |
| Managed L7 vs in-cluster gateway | Managed: less to operate, WAF integration, slower config propagation, provider-specific features; in-cluster: portable, fast changes, you operate and scale it |
| Health checks | Point LB health checks at readiness, not liveness; use container-native targets for accuracy |
| Graceful draining | Connection draining on the LB + `preStop` sleep + endpoint termination handling |
| Many Services × LBs | Each `LoadBalancer` Service may create a cloud LB (cost, quotas) → consolidate behind a shared Gateway |
| Private clusters | Internal LBs + private DNS; public exposure only via a controlled edge (Front Door/CloudFront + WAF) |

---

## 13. Egress Traffic

### Default behavior
```
Pod 10.244.1.5 ──► external API 52.10.20.30
   node masquerades (SNAT) Pod IP → node IP (overlay / non-routable Pod IPs)
   then VPC NAT gateway / cloud LB outbound rules SNAT node IP → public IP
VPC-native Pods may egress with their own VPC IP up to the NAT gateway.
```

| Need | Solution |
|---|---|
| **Stable egress IPs** for partner allow-lists | NAT gateway with static IPs per cluster/subnet; **egress gateway** nodes/Pods (Cilium Egress Gateway, Istio egress gateway, Calico egress gateway, OpenShift EgressIP) per namespace/app |
| **SNAT port exhaustion** (many connections to the same destination) | Connection pooling/keep-alive, more NAT IPs, NAT gateway instead of LB outbound rules, avoid per-request connections (see networking notes Scenario 6) |
| Restrict destinations | Egress NetworkPolicies (IP-based), **FQDN-based policies** (Cilium, Calico Enterprise, some managed offerings), egress proxy/firewall (Azure Firewall, AWS Network Firewall) |
| Private access to cloud services | Private endpoints / VPC endpoints instead of internet egress |
| Audit outbound calls | Egress gateway or proxy with logs; flow logs |

---

# Part 4 — Security & East-West

## 14. NetworkPolicy Deep Dive

### Semantics (the rules people get wrong)
1. By default, Pods are **non-isolated**: all traffic allowed.
2. A Pod becomes **isolated for ingress** (or egress) once **any** policy with that `policyType` selects it.
3. Policies are **additive allow-lists**: traffic is allowed if **any** policy allows it. There is no "deny" rule and no ordering.
4. For a connection to succeed, the **egress** side of the source and the **ingress** side of the destination must both allow it (if both are isolated).
5. Replies of allowed connections are automatically allowed (stateful).
6. **Enforced by the CNI.** If your CNI doesn't implement policies, they're silently ignored.

### Default-deny baseline + explicit allows
```yaml
# 1) Default deny all ingress AND egress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: clinical }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# 2) Allow DNS egress for every Pod (otherwise nothing resolves!)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns, namespace: clinical }
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
---
# 3) Gateway → patient-api on 8080; patient-api → postgres on 5432
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: patient-api, namespace: clinical }
spec:
  podSelector: { matchLabels: { app: patient-api } }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: gateway } }
      ports: [{ port: 8080 }]
  egress:
    - to: [{ podSelector: { matchLabels: { app: postgres } } }]
      ports: [{ port: 5432 }]
```

### The AND vs OR trap
```yaml
ingress:
  - from:
      - namespaceSelector: { matchLabels: { team: frontend } }   # ONE peer item with both selectors
        podSelector: { matchLabels: { app: web } }              # → AND: web Pods IN frontend namespaces

ingress:
  - from:
      - namespaceSelector: { matchLabels: { team: frontend } }   # TWO peer items
      - podSelector: { matchLabels: { app: web } }              # → OR: anything in frontend namespaces,
                                                                 #   OR web Pods in THIS namespace
```
A misplaced `-` silently widens access.

### Limitations of the core API
| Limitation | Workaround |
|---|---|
| No explicit deny, no priorities | Cluster-wide policies with tiers (§15) |
| No FQDN/DNS-based rules (only `ipBlock` CIDRs) | Cilium/Calico FQDN policies, egress proxies |
| L3/L4 only (no HTTP paths/methods) | Mesh authorization policies, Cilium L7 policies |
| No logging of denied flows | CNI-specific flow logs (Hubble, Calico flow logs) |
| `hostNetwork` Pods and node traffic handled inconsistently | Host firewall / CNI host policies |
| `ipBlock` vs Pod IPs after SNAT/LB | Policies see post-NAT addresses; external client IPs may be lost unless preserved |

**Testing policies:** validate with tools that simulate/inspect policy (e.g., Cilium's policy verdicts in Hubble, `kubectl` plugins, policy test suites in CI), and always test DNS, health checks and monitoring paths after enabling default-deny.

---

## 15. Cluster-Wide & Extended Policies

### Kubernetes network-policy-api (SIG Network)
- **AdminNetworkPolicy (ANP)** and **BaselineAdminNetworkPolicy (BANP)** let cluster admins set policies that **override** (ANP) or **sit beneath** (BANP) namespace NetworkPolicies, with explicit Allow/Deny/Pass actions and priorities.
- In 2026 these were unified into **`ClusterNetworkPolicy`** (v1alpha2) with a `tier` field (Admin or Baseline); `Allow` was renamed `Accept`. Beta is targeted for late 2026. Implementations include OVN-Kubernetes, Calico, Antrea and others, with varying support.

```
Evaluation order (conceptually):
  Admin tier ClusterNetworkPolicies (by priority): Accept / Deny → stop;  Pass → continue
        ▼
  Namespace NetworkPolicies (developers): allowed → accept; isolated & not allowed → continue
        ▼
  Baseline tier ClusterNetworkPolicies: default guardrails (e.g., "deny cross-tenant by default")
```
Use cases: "no Pod may reach the cloud metadata endpoint", "tenants can't talk to other tenants unless explicitly passed", "always allow monitoring namespace".

### CNI-specific extended policies
| Feature | Cilium | Calico |
|---|---|---|
| Cluster-wide policies | `CiliumClusterwideNetworkPolicy` | `GlobalNetworkPolicy`, policy tiers |
| Explicit deny + ordering | Yes | Yes (order field, tiers) |
| **FQDN egress rules** | Yes (`toFQDNs`, DNS-aware) | Yes (Calico Enterprise/Cloud; some features vary by edition) |
| L7 rules (HTTP, gRPC, Kafka) | Yes (Envoy-based) | Via application layer policy / mesh |
| Identity model | Labels → numeric security identities (IP-independent) | Labels, service accounts, selectors |
| Host/node policies | Yes | Yes (host endpoints) |

---

## 16. Service Mesh: Sidecar vs Ambient

**What a mesh adds on top of Kubernetes networking:** mTLS with workload identity, L7 traffic management (retries, timeouts, per-request load balancing for gRPC/HTTP2, traffic splitting), L7 authorization, and telemetry, without application changes.

```
SIDECAR MODE (classic Istio, Linkerd)               AMBIENT MODE (Istio ambient)
┌──────── Pod ─────────┐                            ┌──── Node ────────────────────────────────┐
│ app ◄─► Envoy/proxy  │◄── mTLS ──►  … every Pod   │ ztunnel (DaemonSet, per node):           │
│        sidecar       │                            │   L4: mTLS (HBONE), identity, L4 policy, │
└──────────────────────┘                            │   telemetry for all Pods on the node     │
+ full L7 everywhere                                 │                                          │
− proxy per Pod: memory/CPU, startup ordering,       │ waypoint proxies (Envoy, per namespace/  │
  upgrades require Pod restarts                      │   service, only where L7 is needed)      │
                                                     └──────────────────────────────────────────┘
                                                     + far lower overhead, no Pod restarts to join
                                                     − L7 only where waypoints are deployed
```

| Question | Guidance |
|---|---|
| Do we need a mesh? | Yes if you need mTLS + identity-based authz across many services, gRPC load balancing, uniform L7 telemetry and traffic shifting; no if a few services and an eBPF CNI + Gateway API cover your needs |
| Mesh vs eBPF CNI features | Cilium offers mTLS/encryption, L7 policy and Gateway API; Istio ambient offers L4 by default with opt-in L7 |
| Operational cost | Control plane upgrades, certificate authority, debugging an extra layer, policy sprawl |
| Kubernetes-native config | Gateway API (GAMMA) routes for mesh traffic; mesh-specific CRDs for authz/telemetry |

---

## 17. Multi-Cluster Networking

| Approach | How | Use |
|---|---|---|
| **Global load balancing / DNS** | Front Door, Cloud Load Balancing, Route 53/Traffic Manager across clusters | Active-active or failover for north-south traffic |
| **Multi-Cluster Services (MCS) API** | `ServiceExport` / `ServiceImport` → `orders.shop.svc.clusterset.local` | East-west discovery across clusters (GKE multi-cluster services, Submariner, Cilium) |
| **Cilium ClusterMesh** | Shared identities, global Services, cross-cluster policies | Multi-cluster with eBPF CNI |
| **Istio multi-cluster** | Shared trust domain, east-west gateways, locality failover | Mesh-based cross-cluster traffic and mTLS |
| Flat routed networks | Non-overlapping Pod CIDRs + routing between clusters | Simple, needs IP planning discipline |
| Gateway per cluster + API calls | Treat clusters as separate services behind gateways | Strong isolation (regulated tenants, cells) |

**Design rules:** non-overlapping Pod/Service CIDRs if clusters must route to each other; one trust domain or federated identities for mTLS; prefer cell-style isolation (each cluster serves a subset of tenants) over chatty cross-cluster calls.

---

# Part 5 — Operations

## 18. Performance & Scale Limits

| Area | Limit / risk | Mitigation |
|---|---|---|
| kube-proxy iptables mode | Rule sync time grows with Services × endpoints; CPU spikes on churn | nftables mode or eBPF dataplane |
| **conntrack table** | `nf_conntrack: table full` → random drops on busy nodes | Raise `nf_conntrack_max`, shorter timeouts, eBPF CNIs with their own tables, avoid connection churn |
| Long-lived connections | Per-connection L4 balancing → hot Pods (gRPC, WebSockets) | L7 balancing (mesh/gateway), client-side balancing with headless Services, max connection age |
| DNS | CoreDNS saturation; ndots amplification; UDP races | NodeLocal DNSCache, autoscaling, FQDNs |
| MTU | Overlay/encryption overhead → fragmentation or blackholes | Set Pod MTU correctly; verify PMTUD/ICMP isn't blocked |
| EndpointSlice churn | Huge Services with frequent rollouts → watch traffic to every node | Spread rollouts, keep Services reasonably sized, eBPF dataplanes |
| Cloud limits | ENIs/IPs per node (EKS), route table entries (routes-based networking), LB quotas, NAT SNAT ports | Prefix delegation, overlay, consolidate LBs, more NAT IPs |
| Node bandwidth & PPS | Instance-type network caps | Bigger nodes, spread chatty Pods, topology-aware routing |
| Cross-zone traffic cost | Billed per GB | `trafficDistribution: PreferSameZone`, zone-aware mesh LB |
| NetworkPolicy scale | Thousands of policies × Pods → slow programming in some dataplanes | Label-based identities (eBPF), cluster-wide baselines instead of per-Pod sprawl |

---

## 19. Network Observability

| Signal | Tools |
|---|---|
| **Flow logs** (who talked to whom, verdict allowed/dropped) | **Cilium Hubble**, Calico flow logs, GKE Dataplane V2 logging, VPC/NSG flow logs (node-level only) |
| Service maps | Hubble UI, mesh telemetry (Kiali), OTel spanmetrics/servicegraph connectors |
| L7 metrics (RED per route) | Gateway/mesh proxies, eBPF L7 visibility, OTel instrumentation |
| DNS health | CoreDNS metrics (latency, errors, cache), NodeLocal DNS metrics |
| Dataplane health | kube-proxy sync latency metrics, Cilium agent metrics, conntrack usage, drops (`nstat`, `ip -s link`) |
| Packet-level | `tcpdump` on veth or node interfaces, `kubectl debug` with netshoot, Retina/Inspektor Gadget for cluster-wide captures |
| Cost | Cross-zone and egress bytes per namespace/service (flow logs + billing exports) |

---

## 20. Troubleshooting Runbook

```
"Service A can't reach Service B"
 │
 ├─1. DNS resolves?           kubectl exec a -- nslookup b.ns.svc.cluster.local   (or getent hosts)
 │      no  → CoreDNS Pods/metrics, NetworkPolicy blocking port 53, dnsPolicy, ndots/search domains
 │
 ├─2. Service has endpoints?  kubectl get endpointslices -l kubernetes.io/service-name=b -n ns
 │      empty → selector/labels mismatch, Pods not Ready (readiness probe), wrong namespace
 │
 ├─3. Port mapping right?     Service port → targetPort (name or number) → containerPort the app listens on
 │                             kubectl exec b-pod -- ss -tlnp   (listening on 0.0.0.0, not 127.0.0.1?)
 │
 ├─4. Pod IP reachable?       kubectl exec a -- curl -sv http://<podIP>:<port>/healthz
 │      no  → NetworkPolicy (both egress of A and ingress of B), CNI health, node-to-node routes/MTU
 │
 ├─5. Service VIP works?      kubectl exec a -- curl -sv http://<clusterIP>:<port>
 │      Pod IP works but VIP doesn't → kube-proxy/eBPF dataplane: logs, rules, conntrack
 │
 ├─6. Policy verdicts         hubble observe --from-pod ns/a --to-pod ns/b --verdict DROPPED
 │
 └─7. Large payloads hang?    MTU/fragmentation (overlay, VPN, IPsec) → ping -M do -s 1400 <podIP>
```

| Symptom | Likely cause |
|---|---|
| External clients get timeouts on some nodes only | `externalTrafficPolicy: Local` with LB sending to nodes without Pods (health check misconfigured) |
| Client IP is always a node IP | `externalTrafficPolicy: Cluster`, SNAT, or missing PROXY protocol/X-Forwarded-For |
| Errors during every rollout | No readiness gate, no `preStop` delay, LB not draining, terminating endpoints not honored |
| One Pod gets all gRPC traffic | L4 balancing of long-lived HTTP/2 connections |
| Pods stuck `ContainerCreating` (IP errors) | Subnet/IP exhaustion, CNI not ready, ENI limits |
| Intermittent 5-second latency | DNS conntrack race, ndots amplification |
| Random connection drops at peak | conntrack table full, SNAT port exhaustion |
| Works without NetworkPolicies, fails with them | Missing DNS egress rule, AND/OR selector mistake, health check/monitoring sources blocked |

**Debug toolbox:**
```bash
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash          # curl, dig, tcpdump, iperf3, mtr
kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>   # inside the Pod's netns
kubectl debug node/<node> -it --image=nicolaka/netshoot             # node-level (iptables, conntrack)
kubectl get svc,endpointslices,networkpolicies -n <ns> -o wide
kubectl -n kube-system logs ds/kube-proxy | tail ; kubectl -n kube-system logs deploy/coredns
cilium status ; cilium connectivity test ; hubble observe -n <ns>    # Cilium clusters
```

---

## 21. Design Scenarios

### Scenario 1 — Multi-tenant healthcare platform on AKS
**Requirements:** many hospital tenants, PHI, partner allow-listing of egress IPs, zero-trust east-west, private by default.
```
Front Door + WAF (public edge, TLS) ──Private Link──► internal LB ──► Gateway API (Envoy-based) Pods
                                                                      │ HTTPRoutes per tenant/app
AKS: Azure CNI Overlay powered by Cilium (saves VNet IPs, eBPF dataplane, Hubble flow logs)
  • Namespaces per tenant group; ClusterNetworkPolicy/Cilium clusterwide baseline:
      deny cross-tenant, deny cloud metadata endpoint, allow monitoring + DNS
  • Namespace default-deny + explicit allows per app
  • mTLS: Istio ambient (L4 everywhere, waypoints only for apps needing L7 authz)
  • Egress: NAT Gateway with static IPs for partner allow-lists; egress gateway for tenants with
    dedicated IP requirements; FQDN policies to approved partner endpoints; Private Endpoints for
    Key Vault, Storage, SQL (no internet path)
  • trafficDistribution: PreferSameZone for chatty internal services (latency + cost)
  • Large or regulated tenants → dedicated clusters/cells; cross-cell traffic only via gateways
```

### Scenario 2 — EKS cluster running out of IP addresses
```
Symptom: new Pods stuck ContainerCreating: "failed to assign an IP address to container"
Cause:   VPC CNI gives every Pod a VPC IP + warm pools; /24 node subnets exhausted
Options:
  1. Prefix delegation (/28 per ENI slot) → more Pods per node, less fragmentation
  2. Custom networking: Pods use a secondary CIDR (e.g., 100.64.0.0/16 CG-NAT range) in new subnets
  3. Tune warm pool settings (WARM_IP_TARGET / MINIMUM_IP_TARGET) to reduce waste
  4. Overlay CNI (Cilium) for Pods that don't need VPC-routable IPs
  5. IPv6 cluster for the long term
Decision driver: do other VPC systems need to reach Pod IPs directly? If not, overlay/secondary CIDR.
```

### Scenario 3 — gRPC service with uneven load and cross-zone costs
```
Symptom: 2 of 12 Pods at 90% CPU, others idle; high inter-zone data transfer bill
Cause:   ClusterIP L4 balancing pins long-lived HTTP/2 connections; clients spread across zones randomly
Fix:     L7 per-request balancing (mesh waypoint / Gateway API GRPCRoute / client-side LB with headless
         Service + periodic reconnect via max connection age)
         + trafficDistribution: PreferSameZone or mesh locality LB
         + topology spread constraints so each zone has capacity
         + HPA per deployment with zone-balanced replicas
```

---

## 22. Interview Q&A

**Q1. Walk through what happens when Pod A calls `http://orders.shop`.**
A resolves `orders.shop` via CoreDNS (search domains → `orders.shop.svc.cluster.local`) to the ClusterIP. The connection hits the node's dataplane (iptables/nftables/eBPF), which DNATs it to a ready Pod IP from the EndpointSlices and records it in conntrack. The CNI routes the packet to the target node (overlay, native routing or VPC) and into the Pod's network namespace via its veth. Replies are un-NATed by conntrack.

**Q2. What's the difference between a Service IP and a Pod IP?**
Pod IPs belong to real interfaces in Pod network namespaces and change when Pods are recreated. Service IPs are virtual, stable addresses that exist only as dataplane rules translating to Pod IPs.

**Q3. Overlay vs VPC-native CNI — how do you choose?**
VPC-native gives directly routable Pod IPs and the best performance but consumes VPC addresses. An overlay conserves IPs and works anywhere but adds encapsulation and hides Pod IPs behind SNAT. Decide based on IP budget, whether external systems must reach Pods, and the managed options available (e.g., Azure CNI Overlay vs pod-subnet mode).

**Q4. Why does gRPC traffic concentrate on a few Pods?**
kube-proxy balances per TCP connection; HTTP/2 multiplexes many requests on long-lived connections. Use L7 load balancing (mesh/gateway) or client-side balancing with headless Services and connection recycling.

**Q5. How do you preserve client source IPs?**
`externalTrafficPolicy: Local` (no SNAT, traffic only to nodes with Pods), container-native load balancing to Pod IPs, or PROXY protocol / X-Forwarded-For at L7.

**Q6. Explain NetworkPolicy semantics and a common mistake.**
Policies are additive allow-lists; a Pod becomes isolated per direction once selected; both source egress and destination ingress must allow traffic. Common mistakes: forgetting DNS egress after default-deny, and the AND/OR selector confusion in `from` peers.

**Q7. How would you enforce "tenants can never talk to each other" cluster-wide?**
Cluster-scoped policy above namespace policies (ClusterNetworkPolicy admin/baseline tiers, or Cilium/Calico cluster-wide policies) that denies cross-tenant traffic, plus namespace default-deny, mesh mTLS authorization, and separate clusters/cells for high-isolation tenants.

**Q8. Ingress or Gateway API for a new platform?**
Gateway API: role separation, portable advanced routing, multiple protocols, conformance testing; the community ingress-nginx controller is retired and the Ingress API is frozen.

**Q9. Which kube-proxy mode would you run in 2026?**
nftables on modern kernels (GA, recommended, planned default), or an eBPF dataplane (Cilium/Calico eBPF/Dataplane V2) for large clusters. IPVS is deprecated and scheduled for removal.

**Q10. How do you reduce cross-zone traffic costs?**
`trafficDistribution: PreferSameZone`, zone-balanced replicas (topology spread), mesh locality load balancing, and measuring cross-zone bytes per service.

**Q11. Pods can't get IPs. Diagnose.**
Check CNI agent health and logs, subnet free IPs, ENI/prefix limits (EKS), warm pool settings, per-node CIDR exhaustion, and Pod density vs `maxPods`; fix with bigger/additional ranges, prefix delegation, overlay mode or IPv6.

---

## 23. Cheat Sheet

```
MODEL        every Pod own IP · Pod↔Pod without NAT · CNI implements it · Service IPs are virtual rules
NODE         pause container holds netns · CNI ADD/DEL: veth pair + IPAM + routes · bridge vs routed · Multus for extra NICs
CROSS-NODE   overlay (VXLAN/Geneve, ~50 B, MTU!) · native routing (BGP/cloud routes) · VPC-native (Pod = VPC IP, IP-hungry)
CNIs         Flannel (simple) · Calico (BGP/eBPF, tiers) · Cilium (eBPF, Hubble, L7/FQDN, ClusterMesh, kube-proxy-free)
             AKS: Azure CNI Overlay / pod subnet / Powered by Cilium (kubenet retiring) · EKS: VPC CNI (+prefix delegation,
             SG for Pods, custom networking) · GKE: VPC-native + Dataplane V2
IPs          node subnet · pod CIDR · service CIDR (extendable via ServiceCIDR API) · surge + warm pools · dual-stack/IPv6
SERVICES     selector → EndpointSlices (ready/serving/terminating, zone hints; Endpoints API deprecated) · per-connection LB
KUBE-PROXY   iptables (default) · nftables (GA 1.33, recommended) · IPVS (deprecated 1.35, removal planned 1.40) ·
             eBPF replacement (Cilium/Calico/Dataplane V2) · DNAT + conntrack
TYPES        ClusterIP · headless (Pod IPs in DNS) · NodePort 30000–32767 · LoadBalancer · ExternalName
EXTERNAL     externalTrafficPolicy Cluster (spread, SNAT) vs Local (client IP, no hop, uneven) · container-native LB ·
             internal LBs · loadBalancerSourceRanges · ipMode VIP/Proxy
TOPOLOGY     internalTrafficPolicy Local · trafficDistribution PreferSameZone / PreferSameNode (GA 1.35) · spread constraints
DNS          svc.ns.svc.cluster.local · headless → Pod IPs · pod-0.svc for StatefulSets · ndots:5 trap · NodeLocal DNSCache
GATEWAY API  GatewayClass → Gateway (listeners, allowedRoutes, ListenerSet) → HTTP/GRPC/TLS/TCP/UDPRoute · ReferenceGrant ·
             v1.5 (ListenerSet, TLSRoute, CORS, client certs) · v1.6 (TCPRoute/UDPRoute) · GAMMA for mesh · ingress-nginx retired
EGRESS       SNAT to node → NAT gateway · static IPs · egress gateways · SNAT port exhaustion · FQDN policies · private endpoints
NETPOL       additive allow-lists · isolation per direction once selected · both sides must allow · default-deny + DNS allow ·
             AND (same item) vs OR (separate items) · CNI must enforce · no deny/FQDN/L7/logging in core API
CLUSTER POL  ClusterNetworkPolicy v1alpha2 (Admin/Baseline tiers, Accept/Deny/Pass) · Cilium/Calico cluster-wide, FQDN, L7
MESH         sidecar (full L7, heavy) vs ambient (ztunnel L4 mTLS per node + waypoints for L7) · gRPC L7 LB · authz
MULTI-CLUSTER global LB/DNS · MCS API (ServiceExport/Import, clusterset.local) · Cilium ClusterMesh · Istio multi-cluster
SCALE        conntrack · iptables rule sync · DNS · MTU · ENI/IP limits · LB quotas · cross-zone cost
DEBUG        DNS → endpoints → ports → Pod IP → VIP → policy verdicts → MTU · netshoot · hubble observe · conntrack -L
```
