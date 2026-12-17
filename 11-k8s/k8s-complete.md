# How Kubernetes (K8s) Works — Explained with Diagrams

Kubernetes is a **container orchestrator**. You tell it *what* you want ("run 3 copies of this app"), and it continuously works to make reality match your wish. Everything below is built around that one idea.

> **Progression:**
> **Part 1 — How it works:** Architecture → Control plane → Worker node → Reconciliation loop → Deployment → ReplicaSet → Pod → Life of `kubectl apply` → Networking → Full request path
> **Part 2 — Using it day to day:** Objects, labels & namespaces → Workload types → ConfigMaps → Secrets → Rolling out config changes → Health probes → Resources & QoS → Storage → Scheduling → Autoscaling & self-healing → Rollouts → Accessing apps (port-forward, proxy, exec) → Security → Packaging & GitOps → Observability → Troubleshooting → kubectl cheat sheet → Interview Q&A

---

# Part 1 — How Kubernetes Works

## 1. The Big Picture — Cluster Architecture

A K8s cluster = **Control Plane** (the brain) + **Worker Nodes** (the muscle).

```
┌───────────────────────────────────────────────────────────────────────────┐
│                            KUBERNETES CLUSTER                             │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                          CONTROL PLANE                              │  │
│  │                                                                     │  │
│  │   ┌───────────────┐   ┌──────────────┐   ┌────────────────────┐     │  │
│  │   │  API SERVER   │   │  SCHEDULER   │   │ CONTROLLER MANAGER │     │  │
│  │   │  (front door) │   │ (picks node) │   │ (keeps things true)│     │  │
│  │   └───────┬───────┘   └──────────────┘   └────────────────────┘     │  │
│  │           │                                                         │  │
│  │   ┌───────▼───────┐                                                 │  │
│  │   │     etcd      │  ← the single source of truth (key-value DB)    │  │
│  │   └───────────────┘                                                 │  │
│  └───────────────────────────────┬─────────────────────────────────────┘  │
│                                  │  (everything talks through the API)    │
│             ┌────────────────────┼────────────────────┐                   │
│             │                    │                    │                   │
│   ┌─────────▼────────┐  ┌────────▼─────────┐  ┌───────▼──────────┐        │
│   │  WORKER NODE 1   │  │  WORKER NODE 2   │  │  WORKER NODE 3   │        │
│   │   kubelet        │  │   kubelet        │  │   kubelet        │        │
│   │   kube-proxy     │  │   kube-proxy     │  │   kube-proxy     │        │
│   │   containerd     │  │   containerd     │  │   containerd     │        │
│   │  ┌─────┐ ┌─────┐ │  │  ┌─────┐ ┌─────┐ │  │  ┌─────┐ ┌─────┐ │        │
│   │  │ Pod │ │ Pod │ │  │  │ Pod │ │ Pod │ │  │  │ Pod │ │ Pod │ │        │
│   │  └─────┘ └─────┘ │  │  └─────┘ └─────┘ │  │  └─────┘ └─────┘ │        │
│   └──────────────────┘  └──────────────────┘  └──────────────────┘        │
└───────────────────────────────────────────────────────────────────────────┘
```

In production the control plane is **highly available**: 3 (or 5) control-plane nodes, an odd-sized etcd cluster, and a load balancer in front of the API servers. Managed services (AKS, EKS, GKE) run the control plane for you.

---

## 2. Control Plane Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         CONTROL PLANE                           │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  API SERVER (kube-apiserver)                              │  │
│  │  • The ONLY component that talks to etcd                  │  │
│  │  • REST API: every kubectl command, every internal        │  │
│  │    component, hits this first                             │  │
│  │  • AuthN / AuthZ / Admission control happen here          │  │
│  │  • Stateless → run several replicas behind a LB           │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│          ┌──────────────┼──────────────┬───────────────┐        │
│          ▼              ▼              ▼               ▼        │
│   ┌────────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │
│   │   etcd     │  │ Scheduler │  │Controller │  │  Cloud    │   │
│   │            │  │           │  │ Manager   │  │ Controller│   │
│   │ persistent │  │ "which    │  │           │  │ Manager   │   │
│   │ cluster    │  │  node     │  │ runs the  │  │ (talks to │   │
│   │ state      │  │  fits?"   │  │ built-in  │  │ Azure/AWS/│   │
│   │ (Raft)     │  │           │  │ control   │  │ GCP)      │   │
│   └────────────┘  └───────────┘  │ loops     │  └───────────┘   │
│                                  └───────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

| Component | Job |
|---|---|
| **etcd** | Distributed key-value store using the **Raft** consensus algorithm. Holds the *entire* cluster state. Run 3 or 5 members (survives 1 or 2 failures). Lose it without a backup, lose the cluster. |
| **API Server** | The hub. Validates, authenticates and persists every change. Nothing talks to etcd directly except this. Clients **watch** it for changes instead of polling. |
| **Scheduler** | Watches for Pods with no node assigned → **filters** nodes that can't fit (resources, taints, affinity), **scores** the rest, binds the Pod to the best one. |
| **Controller Manager** | Runs dozens of control loops (Deployment, ReplicaSet, Node, Job, EndpointSlice controllers…). Each one nudges reality toward the desired state. |
| **Cloud Controller Manager** | Bridges to your cloud provider: provisions load balancers, manages node lifecycle, sets routes. |

### The API request pipeline
```
kubectl ─► Authentication ─► Authorization ─► Mutating ─► Schema ─► Validating ─► etcd
           (who are you?)    (RBAC: are you   admission   validation admission
                              allowed?)       (inject      (policy: Pod Security,
                                               defaults,    Kyverno, Gatekeeper)
                                               sidecars)
```

---

## 3. Worker Node Components

```
┌─────────────────────────── WORKER NODE ───────────────────────────┐
│                                                                   │
│   ┌───────────────────────────────────────────────────────────┐   │
│   │  kubelet                                                  │   │
│   │  • The node's "agent". Watches API server for Pods        │   │
│   │    assigned to THIS node.                                 │   │
│   │  • Tells the container runtime to start/stop containers.  │   │
│   │  • Runs health probes (startup / liveness / readiness).   │   │
│   │  • Mounts volumes, injects ConfigMaps & Secrets.          │   │
│   │  • Reports node + Pod status back to API server.          │   │
│   └───────┬───────────────────┬───────────────────┬───────────┘   │
│           │ CRI               │ CNI               │ CSI           │
│   ┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐      │
│   │ Container      │  │ Network plugin │  │ Storage driver │      │
│   │ runtime        │  │ (Calico,       │  │ (Azure Disk,   │      │
│   │ (containerd,   │  │  Cilium, Azure │  │  EBS, PD,      │      │
│   │  CRI-O)        │  │  CNI) gives    │  │  NFS) attaches │      │
│   │ pulls images,  │  │  Pods IPs      │  │  volumes       │      │
│   │ runs containers│  │                │  │                │      │
│   └────────────────┘  └────────────────┘  └────────────────┘      │
│                                                                   │
│   ┌───────────────────────────────────────────────────────────┐   │
│   │  kube-proxy                                               │   │
│   │  • Programs iptables / IPVS / nftables rules so that      │   │
│   │    Service IPs route to the right Pods.                   │   │
│   │  • Can be replaced by eBPF (e.g., Cilium).                │   │
│   └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐         │
│   │ POD           │  │ POD           │  │ POD           │         │
│   │ ┌─────┐┌────┐ │  │ ┌─────┐       │  │ ┌─────┐┌─────┐│         │
│   │ │ app ││side│ │  │ │ app │       │  │ │ app ││ app ││         │
│   │ │     ││car │ │  │ │     │       │  │ │     ││     ││         │
│   │ └─────┘└────┘ │  │ └─────┘       │  │ └─────┘└─────┘│         │
│   │  shared net   │  │               │  │               │         │
│   │  namespace    │  │               │  │               │         │
│   └───────────────┘  └───────────────┘  └───────────────┘         │
└───────────────────────────────────────────────────────────────────┘
```

**Key point:** a **Pod** is the smallest deployable unit — one or more containers sharing a network namespace (one IP) and volumes. Containers in a Pod talk to each other over `localhost`.

### Inside a Pod
```
┌──────────────────────── POD (IP 10.244.1.5) ────────────────────────┐
│                                                                     │
│  1. Init containers  ──► run ONE AT A TIME, to completion, BEFORE   │
│     (db-migrate,          the app starts (wait for DB, migrations,  │
│      wait-for-db)         fetch config)                             │
│                                                                     │
│  2. Main containers run together:                                   │
│     ┌──────────────┐   localhost   ┌──────────────────────┐         │
│     │ app :8080    │◄─────────────►│ sidecar (log shipper,│         │
│     │              │               │ proxy, OTel agent)   │         │
│     └──────┬───────┘               └──────────┬───────────┘         │
│            │       shared volume (emptyDir)   │                     │
│            └──────────────►[ /var/log ]◄──────┘                     │
└─────────────────────────────────────────────────────────────────────┘
```
Native sidecars: an init container with `restartPolicy: Always` starts before the app, keeps running alongside it, and stops after it (stable since Kubernetes 1.33).

---

## 4. The Core Idea — The Reconciliation Loop

This is the heartbeat of Kubernetes. Every controller runs this loop forever:

```
        DESIRED STATE                      ACTUAL STATE
     (what you declared)               (what's running now)
              │                                │
              │  stored in etcd                │  observed from the cluster
              │                                │
              └───────────┬────────────────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   CONTROLLER    │
                 │                 │
                 │  compare & act  │
                 └────────┬────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
         differ?                  match?
              │                       │
              ▼                       ▼
      take action to              do nothing
      close the gap               (wait, repeat)
              │
              └──────────► loop forever
```

You never say *"start a container."* You say *"I want 3 replicas."* K8s figures out the how.

The same pattern powers **Operators**: custom controllers that watch **Custom Resources** (CRDs) like `PostgresCluster` or `Certificate` and reconcile real infrastructure to match.

---

## 5. Object Hierarchy — Deployment → ReplicaSet → Pod

```
   ┌────────────────────────────────────────────────┐
   │  DEPLOYMENT                                    │
   │  "I want 3 replicas of nginx:1.25"             │
   │  • Handles rolling updates & rollbacks         │
   └───────────────────────┬────────────────────────┘
                           │ creates & manages
                           ▼
   ┌────────────────────────────────────────────────┐
   │  REPLICASET                                    │
   │  "Ensure exactly 3 Pods with this template     │
   │   exist at all times"                          │
   └───────────────────────┬────────────────────────┘
                           │ creates & manages
                           ▼
   ┌────────────────────────────────────────────────┐
   │  PODS                                          │
   │  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
   │  │  Pod 1   │  │  Pod 2   │  │  Pod 3   │      │
   │  │ nginx    │  │ nginx    │  │ nginx    │      │
   │  └──────────┘  └──────────┘  └──────────┘      │
   └────────────────────────────────────────────────┘
```

If Pod 2 dies → ReplicaSet notices (2 ≠ 3) → creates a new Pod. You don't lift a finger.

**Rolling update:** the Deployment creates a *new* ReplicaSet (v2) and scales it up while scaling the old one (v1) down. Old ReplicaSets are kept (scaled to 0, up to `revisionHistoryLimit`, default 10), so a rollback just scales an old ReplicaSet back up — fast, no rebuild needed. See §19 for the details.

---

## 6. Life of a `kubectl apply -f deployment.yaml`

```
  YOU                  CONTROL PLANE                         NODE
   │                        │                                 │
   │ 1. kubectl apply       │                                 │
   ├───────────────────────>│                                 │
   │                        │ 2. auth, validate, write to etcd│
   │                        │                                 │
   │                        │ 3. Deployment controller sees   │
   │                        │    new object → creates         │
   │                        │    ReplicaSet                   │
   │                        │                                 │
   │                        │ 4. ReplicaSet controller sees   │
   │                        │    it → creates 3 Pod objects   │
   │                        │    (no node assigned yet)       │
   │                        │                                 │
   │                        │ 5. Scheduler sees pending Pods  │
   │                        │    → picks a node, binds Pod    │
   │                        │    to it                        │
   │                        │                                 │
   │                        │ 6. kubelet on that node ───────>│
   │                        │    notices "a Pod was assigned  │
   │                        │    to me"                       │
   │                        │                                 │
   │                        │              7. kubelet → CRI   │
   │                        │              pulls image, CNI   │
   │                        │              sets up network,   │
   │                        │              starts container   │
   │                        │                                 │
   │                        │ 8. kubelet reports status ──────│
   │                        │<────────────────────────────────│
   │                        │    (Running) → etcd             │
   │                        │                                 │
   │ 9. kubectl get pods    │                                 │
   │<───────────────────────┤                                 │
```

Notice: **nobody tells anyone directly**. Each component watches the API server and reacts. This is why K8s is so resilient — components can crash and restart without losing the plot.

---

## 7. Networking — Three Layers

### Layer 1: Pod-to-Pod (flat network)

```
   Node 1                          Node 2
   ┌──────────────┐                ┌──────────────┐
   │  Pod A       │                │  Pod B       │
   │ 10.244.1.5   │                │ 10.244.2.7   │
   └──────┬───────┘                └──────┬───────┘
          │                               │
          └───────────┬───────────────────┘
                      ▼
              Every Pod gets a unique IP.
              Any Pod can reach any Pod
              WITHOUT NAT. (CNI plugin's job:
              Calico, Cilium, Flannel...)
```

By default **every Pod can reach every other Pod**. Use **NetworkPolicies** (§21) to restrict this.

### Layer 2: Service (stable virtual IP + DNS name)

Pods are ephemeral — they die and get new IPs. A **Service** gives you a stable address and name.

```
   WITHOUT SERVICE                       WITH SERVICE

   Client ──X──> Pod (10.0.1.5)          Client
                    (pod died,              │
                     IP gone)               │  http://my-svc:80
                                            ▼
                                    ┌───────────────┐
                                    │   SERVICE     │
                                    │ ClusterIP:    │
                                    │ 10.96.0.42    │  ← never changes
                                    └───────┬───────┘
                                            │ selector: app=api
                                            │ (only READY Pods are endpoints)
                                 ┌──────────┼──────────┐
                                 ▼          ▼          ▼
                              ┌─────┐   ┌─────┐   ┌─────┐
                              │ Pod │   │ Pod │   │ Pod │
                              └─────┘   └─────┘   └─────┘
                              (any can die; Service keeps working)
```

How a Service finds Pods:
```
Service (selector app=api) ──► EndpointSlice controller ──► EndpointSlice
                                 watches Pods with            [10.244.1.5:8080 ready,
                                 label app=api                 10.244.2.7:8080 ready,
                                                               10.244.3.9:8080 NOT ready]
                                                                     │
                                      kube-proxy on every node ◄─────┘
                                      programs kernel rules: 10.96.0.42:80 → ready Pod IPs
```

**DNS (CoreDNS):** every Service gets a name.
```
my-svc                                  (same namespace)
my-svc.payments                         (other namespace)
my-svc.payments.svc.cluster.local       (fully qualified)
pod-0.my-db.payments.svc.cluster.local  (individual Pod behind a headless Service)
```

| Service type | What it does | Use for |
|---|---|---|
| `ClusterIP` (default) | Virtual IP reachable only inside the cluster | Service-to-service traffic |
| `NodePort` | Opens a port (30000–32767) on **every node** that forwards to the Service | Dev/test, or behind your own LB |
| `LoadBalancer` | Asks the cloud for an external load balancer pointing at the Service | Exposing one service externally (L4) |
| `ExternalName` | DNS CNAME to an external hostname | Aliasing an external database/API |
| **Headless** (`clusterIP: None`) | No virtual IP; DNS returns the Pod IPs directly | StatefulSets, client-side load balancing, gRPC |

### Layer 3: Ingress / Gateway API (HTTP routing from outside)

```
                       Internet
                          │
                          ▼
                 ┌─────────────────┐
                 │     INGRESS     │  ← L7 routing by host/path
                 │   CONTROLLER    │     TLS termination
                 │  (or Gateway)   │     (nginx, Traefik, Envoy, App
                 └────────┬────────┘      Gateway, ALB...)
                          │
            ┌─────────────┼─────────────┐
            ▼             ▼             ▼
        api.foo.com   foo.com/web   admin.foo.com
            │             │             │
            ▼             ▼             ▼
        ┌───────┐    ┌───────┐    ┌───────┐
        │ Svc A │    │ Svc B │    │ Svc C │
        └───┬───┘    └───┬───┘    └───┬───┘
            ▼            ▼            ▼
         Pods         Pods         Pods
```

**Ingress vs Gateway API:** the Ingress API is frozen (no new features). **Gateway API** is its successor, with role-separated resources and richer routing (header matching, traffic splitting for canaries, gRPC/TCP routes). The community **ingress-nginx** controller has been retired, so new setups should use a Gateway API implementation (Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, cloud gateways).

```
GatewayClass   (which implementation — owned by platform team)
     │
Gateway        (listeners: ports, hostnames, TLS — owned by cluster ops)
     │
HTTPRoute      (routing rules → Services — owned by app teams)
   /api  → api-svc (90%)  + api-svc-canary (10%)
```

---

## 8. Putting It Together — Full Request Path

```
 User
  │  https://myapp.com/api
  ▼
┌──────────────┐
│ DNS / Cloud  │
│ Load Balancer│
└──────┬───────┘
       ▼
┌──────────────┐
│ Ingress /    │  TLS termination; matches path /api → service "api-svc"
│ Gateway      │
└──────┬───────┘
       ▼
┌──────────────┐
│ Service      │  ClusterIP 10.96.0.42:80
│ (api-svc)    │  kernel rules (set up by kube-proxy) send traffic to a READY Pod
└──────┬───────┘
       ▼
┌──────────────┐
│    Pod       │  your container, running on some node
│  (container) │
└──────────────┘
```

Many ingress controllers skip the ClusterIP hop and send traffic straight to Pod IPs from the EndpointSlices. The result is the same.

---

# Part 2 — Using Kubernetes Day to Day

## 9. Objects, Labels & Namespaces

### Anatomy of every manifest
```yaml
apiVersion: apps/v1          # API group/version
kind: Deployment             # object type
metadata:                    # identity
  name: patient-api
  namespace: clinical
  labels: { app: patient-api, tier: backend }
spec:                        # DESIRED state (you write this)
  ...
status:                      # ACTUAL state (Kubernetes writes this)
  ...
```

### Labels & selectors — how objects find each other
```
 Deployment                 Service                    NetworkPolicy
 selector: app=patient-api  selector: app=patient-api  podSelector: app=patient-api
        │                          │                          │
        └──────────────┬───────────┴──────────────────────────┘
                       ▼
      ┌──────────────────────────────────────┐
      │ Pods labeled  app=patient-api        │
      │               version=v2             │
      └──────────────────────────────────────┘
```
Labels are the glue. A typo in a label means a Service with **no endpoints**.

### Namespaces — virtual clusters
```
┌──────────────────────────── CLUSTER ────────────────────────────┐
│  ┌─ ns: clinical ─────┐  ┌─ ns: billing ───────┐  ┌─ ns: kube-system ─┐
│  │ patient-api        │  │ invoice-api         │  │ coredns           │
│  │ ResourceQuota      │  │ ResourceQuota       │  │ metrics-server    │
│  │ RBAC RoleBindings  │  │ RBAC RoleBindings   │  │                   │
│  │ NetworkPolicies    │  │ NetworkPolicies     │  │                   │
│  └────────────────────┘  └─────────────────────┘  └───────────────────┘
│  Cluster-scoped (no namespace): Nodes, PersistentVolumes,
│  StorageClasses, ClusterRoles, CRDs, Namespaces themselves
└─────────────────────────────────────────────────────────────────┘
```
Namespaces scope names, RBAC, quotas and policies. They are **not** a hard security boundary on their own; add NetworkPolicies, Pod Security and quotas, or use separate clusters for strong isolation.

---

## 10. Workload Types — Which One to Use

```
                     Does it run forever?
                     ┌────────┴────────┐
                    YES                NO (runs to completion)
                     │                  │
       Needs stable identity      Runs on a schedule?
       or its own disk?            ┌────┴────┐
        ┌────┴────┐               YES        NO
       YES        NO               │          │
        │          │            CronJob      Job
   StatefulSet     │
                   │
          One copy on EVERY node?
           ┌────┴────┐
          YES        NO
           │          │
       DaemonSet   Deployment
```

| Workload | What it guarantees | Examples |
|---|---|---|
| **Deployment** | N interchangeable Pods, rolling updates | Web APIs, workers, frontends (stateless) |
| **StatefulSet** | Stable names (`db-0`, `db-1`), stable DNS, one PVC per Pod, ordered start/stop | Databases, Kafka, ZooKeeper, Elasticsearch |
| **DaemonSet** | One Pod per (matching) node | Log collectors, OTel collector agents, CNI, node exporters |
| **Job** | Run Pods until N complete successfully (retries via `backoffLimit`) | DB migrations, batch processing, report generation |
| **CronJob** | Creates Jobs on a cron schedule | Nightly cleanup, scheduled exports |

### StatefulSet vs Deployment
```
Deployment                          StatefulSet
api-7f9c-abcde  ─┐                  db-0 ──► PVC data-db-0 (always the same disk)
api-7f9c-fghij   ├─ random names,   db-1 ──► PVC data-db-1
api-7f9c-klmno  ─┘  shared/no disk  db-2 ──► PVC data-db-2
any can replace any                 db-0 starts first; db-2 stops first
                                    DNS: db-0.db.ns.svc.cluster.local
```

---

## 11. ConfigMaps — Non-Secret Configuration

**What:** a key-value object for **non-sensitive** configuration (feature flags, URLs, log levels, whole config files). Max size **1 MiB**.

**Why:** keep configuration **out of the image**, so the same image runs in dev, staging and prod with different settings (12-factor app).

```
                ┌──────────────────────────────────┐
                │ ConfigMap: patient-api-config    │
                │  LOG_LEVEL=Information           │
                │  FHIR_BASE_URL=https://fhir...   │
                │  appsettings.json = {...}        │
                └──────┬───────────────────┬───────┘
          as env vars  │                   │  as files (volume)
                       ▼                   ▼
        ┌────────────────────────────────────────────────┐
        │ POD                                            │
        │  env: LOG_LEVEL=Information                    │
        │  /app/config/appsettings.json  (mounted file)  │
        └────────────────────────────────────────────────┘
```

### Creating ConfigMaps
```bash
# From literals
kubectl create configmap patient-api-config \
  --from-literal=LOG_LEVEL=Information \
  --from-literal=FHIR_BASE_URL=https://fhir.example.com

# From a file (key = file name, value = file content)
kubectl create configmap patient-api-files --from-file=appsettings.Production.json

# From an env file (each line KEY=VALUE becomes a key)
kubectl create configmap patient-api-env --from-env-file=prod.env

# Generate YAML without creating it (to commit to Git)
kubectl create configmap patient-api-config --from-literal=LOG_LEVEL=Information \
  --dry-run=client -o yaml > configmap.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: patient-api-config
  namespace: clinical
data:
  LOG_LEVEL: "Information"
  FHIR_BASE_URL: "https://fhir.example.com"
  appsettings.Production.json: |
    {
      "Features": { "EnableAuditTrail": true },
      "Retry": { "MaxAttempts": 3 }
    }
# immutable: true   # optional: can't be changed; faster for kubelet, safer
```

### Three ways to consume a ConfigMap
```yaml
spec:
  containers:
    - name: api
      image: myacr.azurecr.io/patient-api:1.4.2
      # 1) One key → one env var
      env:
        - name: Logging__LogLevel__Default          # ASP.NET Core: "__" = nested key
          valueFrom:
            configMapKeyRef: { name: patient-api-config, key: LOG_LEVEL }
      # 2) All keys → env vars
      envFrom:
        - configMapRef: { name: patient-api-config }
      # 3) Keys → files in a directory
      volumeMounts:
        - name: config
          mountPath: /app/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: patient-api-config
        items:                                       # optional: pick keys
          - key: appsettings.Production.json
            path: appsettings.Production.json
```

### Env vars vs mounted files — what happens on update?
```
kubectl edit configmap patient-api-config   (change LOG_LEVEL)
        │
        ├──► Env vars          ✗ NOT updated. Read once at container start.
        │                        → needs a Pod restart (rollout).
        │
        ├──► Volume (files)    ✓ Updated automatically after a delay
        │                        (kubelet sync, often up to ~1 minute).
        │                        App must re-read the file (e.g., reloadOnChange).
        │
        └──► Volume + subPath  ✗ NOT updated.
```

### When to use what
| Use | Choice |
|---|---|
| A few simple settings | Env vars via `envFrom` |
| Whole config files (appsettings.json, nginx.conf) | Volume mount |
| Settings that must change without a restart | Volume mount + app watches the file |
| Settings that must never change at runtime | `immutable: true` + a new name per version |
| Passwords, keys, tokens, connection strings with credentials | **Not a ConfigMap** — use a Secret or an external vault |

---

## 12. Secrets — Sensitive Configuration

**What:** like a ConfigMap, but for sensitive data (passwords, API keys, TLS certificates, registry credentials). Max size **1 MiB**.

> ⚠️ **Base64 is encoding, not encryption.** Anyone who can `get` the Secret or read etcd can decode it. Secrets are only safer than ConfigMaps if you add **RBAC**, **encryption at rest** and careful handling.

### What Kubernetes does differently for Secrets
- Stored separately so RBAC can restrict access to them.
- Mounted into Pods on **tmpfs (RAM)**, never written to the node's disk.
- Sent only to nodes that run a Pod needing them.
- Can be **encrypted at rest** in etcd (`EncryptionConfiguration` with a KMS provider; managed clusters offer KMS envelope encryption).

### Secret types
| Type | Use |
|---|---|
| `Opaque` (default) | Arbitrary key-values: passwords, API keys |
| `kubernetes.io/tls` | TLS certificate + private key (`tls.crt`, `tls.key`) for Ingress/Gateway |
| `kubernetes.io/dockerconfigjson` | Pull images from a private registry (`imagePullSecrets`) |
| `kubernetes.io/basic-auth`, `kubernetes.io/ssh-auth` | Structured credentials |
| `kubernetes.io/service-account-token` | Legacy long-lived SA tokens — avoid; use projected short-lived tokens |

### Creating Secrets
```bash
# Generic (values are base64-encoded for you)
kubectl create secret generic db-creds \
  --from-literal=username=patient_app \
  --from-literal=password='S3cure!Pass'

# TLS certificate
kubectl create secret tls api-tls --cert=tls.crt --key=tls.key

# Private registry credentials
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.example.com \
  --docker-username=ci-bot --docker-password="$REG_TOKEN"

# Decode a value (shows why base64 ≠ security)
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-creds
  namespace: clinical
type: Opaque
stringData:                 # plain text here; API server stores it base64-encoded
  username: patient_app
  password: S3cure!Pass     # ⚠️ never commit a real Secret YAML to Git
```

### Consuming Secrets (same three ways as ConfigMaps)
```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: api
      env:
        - name: ConnectionStrings__PatientDb__Password
          valueFrom:
            secretKeyRef: { name: db-creds, key: password }
      volumeMounts:
        - name: tls
          mountPath: /etc/tls
          readOnly: true
  volumes:
    - name: tls
      secret:
        secretName: api-tls
        defaultMode: 0400       # owner read-only
```
**Prefer files over env vars** for secrets: env vars leak into crash dumps, `kubectl describe` output, child processes and logs more easily.

### Production pattern — keep the source of truth outside the cluster
```
┌──────────────────────┐    sync     ┌─────────────────────────┐   mount/env   ┌─────┐
│ Azure Key Vault /    │ ──────────► │ Kubernetes Secret       │ ────────────► │ Pod │
│ AWS Secrets Manager /│  External   │ (created & refreshed    │               └─────┘
│ HashiCorp Vault /    │  Secrets    │  automatically)         │
│ GCP Secret Manager   │  Operator   └─────────────────────────┘
└──────────┬───────────┘
           │  OR mount directly, no K8s Secret needed
           └────────── Secrets Store CSI Driver ──────────────────────────► Pod (/mnt/secrets)

Pod authenticates to the vault with WORKLOAD IDENTITY (no stored credentials):
ServiceAccount ──federated token──► cloud identity (Entra ID / IAM role / GCP SA) ──► vault
```

| Approach | How | Good for |
|---|---|---|
| Plain K8s Secrets + RBAC + encryption at rest | `kubectl`/CI creates Secrets | Small setups |
| **External Secrets Operator** | CRD `ExternalSecret` syncs vault → K8s Secret on a refresh interval | Most production clusters; rotation |
| **Secrets Store CSI Driver** | Mounts vault secrets as files (optional sync to K8s Secret) | Avoid storing secrets in etcd at all |
| Sealed Secrets / SOPS | Encrypt Secret YAML so it **can** live in Git | GitOps without an external vault |
| Vault Agent injector | Sidecar fetches and renews secrets (incl. dynamic DB creds) | Short-lived, dynamic credentials |

### Secrets best practices checklist
- RBAC: only the workload's ServiceAccount and a few admins can `get`/`list` Secrets (`list` reveals all values too).
- Enable encryption at rest (KMS).
- Never commit plain Secret YAML; never bake secrets into images.
- Use workload identity instead of static cloud keys.
- Rotate regularly; mounted files update automatically, env vars need a restart.
- Use `defaultMode: 0400`, `readOnly: true` mounts, and don't log secret values.
- Audit Secret access (API server audit logs).

### ConfigMap vs Secret vs external vault
| | ConfigMap | Secret | External vault |
|---|---|---|---|
| Data | Non-sensitive config | Sensitive values | Sensitive values (source of truth) |
| Stored in etcd | Plain | Base64 (+ encryption at rest if enabled) | Not stored (CSI) or synced copy (ESO) |
| Mounted as | Files on disk / env | Files on **tmpfs** / env | Files (CSI) / synced Secret |
| Rotation, audit, versioning | Manual | Manual | Built in |

---

## 13. Rolling Out Config Changes

Changing a ConfigMap or Secret does **not** restart Pods. Pick a strategy:

```
 Change config
      │
      ├─► A) kubectl rollout restart deployment/patient-api        (manual)
      │
      ├─► B) Hash annotation in the Pod template                   (Helm)
      │      checksum/config: <sha256 of configmap>
      │      config changes → hash changes → Pod template changes → rolling update
      │
      ├─► C) Kustomize configMapGenerator                           (Kustomize)
      │      creates "patient-api-config-7g8h9k" (hash suffix) and updates references
      │      → rolling update, and old ConfigMap still exists for rollback
      │
      ├─► D) Reloader controller watches ConfigMaps/Secrets         (automation)
      │      and triggers rollouts of annotated Deployments
      │
      └─► E) App hot-reloads mounted files                         (no restart)
```

```yaml
# Helm example (B)
spec:
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```
**Best practice:** treat config like code. Version it, roll it out gradually like an image change, and keep a rollback path (versioned or immutable ConfigMaps).

---

## 14. Health Probes

```
Container starts
      │
      ▼
┌─────────────────┐  fails too long  ┌─────────────────────────┐
│ STARTUP probe   │ ───────────────► │ kubelet restarts the    │
│ "Finished       │                  │ container               │
│  booting?"      │                  └─────────────────────────┘
└────────┬────────┘                              ▲
         │ success (other probes start now)      │
         ▼                                       │
┌─────────────────┐  fails                       │
│ LIVENESS probe  │ ─────────────────────────────┘
│ "Still alive or │
│  deadlocked?"   │
└─────────────────┘
┌─────────────────┐  fails  ┌──────────────────────────────────────┐
│ READINESS probe │ ──────► │ Pod REMOVED from Service endpoints   │
│ "Ready for      │         │ (no traffic) — NOT restarted.        │
│  traffic?"      │ ◄────── │ Added back when it passes again.     │
└─────────────────┘ success └──────────────────────────────────────┘
```

```yaml
startupProbe:
  httpGet: { path: /healthz/startup, port: 8080 }
  failureThreshold: 30
  periodSeconds: 5            # up to 150 s to boot
livenessProbe:
  httpGet: { path: /healthz/live, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /healthz/ready, port: 8080 }
  periodSeconds: 5
```

| Rule | Why |
|---|---|
| Liveness checks only the process itself (cheap, no dependencies) | If it checks the database, a DB outage restarts **every** Pod → cascading failure |
| Readiness may check critical dependencies and warm-up | Stops traffic to Pods that can't serve yet |
| Use a startup probe for slow starters | Avoids liveness killing apps during long boots |
| Probe types | `httpGet`, `tcpSocket`, `grpc`, `exec` |

### Graceful shutdown
```
kubectl delete / rollout / scale-in
   │
   ├──► Pod marked Terminating → removed from EndpointSlices (in parallel!)
   ├──► preStop hook runs (e.g., sleep 5–10 s so LBs stop sending traffic)
   ├──► SIGTERM to the app → stop accepting, finish in-flight requests
   ├──► wait up to terminationGracePeriodSeconds (default 30 s)
   └──► SIGKILL if still running
```

---

## 15. Resources, QoS & Quotas

```
              requests                      limits
   ┌─────────────────────────┐   ┌─────────────────────────────┐
   │ What the SCHEDULER uses │   │ Hard ceiling at RUNTIME     │
   │ to place the Pod        │   │ CPU over limit → THROTTLED  │
   │ (guaranteed share)      │   │ Memory over limit → OOMKilled│
   └─────────────────────────┘   └─────────────────────────────┘

Node capacity 4 CPU / 16 Gi
├── Pod A requests 1 CPU / 2 Gi
├── Pod B requests 2 CPU / 4 Gi
└── free to schedule: 1 CPU / 10 Gi  (minus system reservations)
```

```yaml
resources:
  requests: { cpu: "250m", memory: "512Mi" }   # 250m = 0.25 CPU
  limits:   { memory: "512Mi" }                # memory limit = request is common;
                                               # CPU limits often omitted to avoid throttling
```

| QoS class | Condition | Evicted under node memory pressure |
|---|---|---|
| **Guaranteed** | Every container has requests = limits for CPU and memory | Last |
| **Burstable** | Some requests/limits set | Middle |
| **BestEffort** | Nothing set | **First** |

Namespace guardrails:
- **LimitRange**: default and min/max requests/limits per container in a namespace.
- **ResourceQuota**: total CPU, memory, Pods, PVCs, LoadBalancers allowed per namespace.

---

## 16. Storage — Volumes, PV, PVC, StorageClass

```
  Developer                         Platform / Cloud
  ┌──────────────────────┐          ┌───────────────────────────┐
  │ PersistentVolumeClaim│  binds   │ PersistentVolume          │
  │ "I need 20Gi,        │ ───────► │ actual disk: Azure Disk,  │
  │  ReadWriteOnce,      │          │ EBS, GCE PD, NFS...       │
  │  class: managed-ssd" │          └─────────────▲─────────────┘
  └──────────▲───────────┘                        │ created on demand
             │ mounted by                         │ (dynamic provisioning)
  ┌──────────┴───────────┐          ┌─────────────┴─────────────┐
  │ Pod  /data           │          │ StorageClass "managed-ssd"│
  └──────────────────────┘          │ provisioner: CSI driver   │
                                    │ reclaimPolicy, binding    │
                                    └───────────────────────────┘
```

| Volume | Lifetime | Use |
|---|---|---|
| `emptyDir` | Dies with the Pod | Scratch space, sharing files between containers |
| `configMap` / `secret` / `projected` | Tied to the object | Config, credentials, SA tokens |
| `hostPath` | The node's disk | System agents only — avoid for apps (security risk) |
| **PVC** | Independent of the Pod | Databases, uploads, anything that must survive restarts |

| Access mode | Meaning | Typical backend |
|---|---|---|
| `ReadWriteOnce` (RWO) | Mounted read-write by one node | Block disks (Azure Disk, EBS) |
| `ReadWriteOncePod` | Exactly one Pod | Strict single-writer |
| `ReadOnlyMany` (ROX) | Many nodes, read-only | Shared static data |
| `ReadWriteMany` (RWX) | Many nodes read-write | File storage (Azure Files, EFS, NFS) |

`reclaimPolicy: Delete` removes the disk when the PVC is deleted; `Retain` keeps it (safer for important data). Use `WaitForFirstConsumer` binding so zonal disks are created in the same zone as the Pod.

---

## 17. Scheduling — Controlling Where Pods Run

```
                 Pending Pod
                      │
   ┌──────────────────▼──────────────────┐
   │ FILTER: which nodes CAN run it?     │
   │  • enough CPU/memory (requests)     │
   │  • nodeSelector / node affinity     │
   │  • taints the Pod tolerates         │
   │  • volume zone constraints          │
   └──────────────────┬──────────────────┘
   ┌──────────────────▼──────────────────┐
   │ SCORE: which node is BEST?          │
   │  • spread across zones/nodes        │
   │  • preferred affinity               │
   │  • balanced resource usage          │
   └──────────────────┬──────────────────┘
                      ▼
                 Bind to node
```

| Tool | Effect | Example |
|---|---|---|
| `nodeSelector` | Only nodes with this label | `gpu: "true"` |
| **Node affinity** | Required or preferred node rules | Prefer zone `westeurope-1` |
| **Pod anti-affinity** | Keep replicas apart | Not two `patient-api` Pods on one node |
| **Taints & tolerations** | Nodes repel Pods unless they tolerate the taint | GPU or system node pools |
| **Topology spread constraints** | Spread Pods evenly across zones/nodes (`maxSkew`) | 6 replicas → 2 per zone |
| **PriorityClass** | Higher-priority Pods can preempt lower ones | Critical APIs over batch jobs |
| **PodDisruptionBudget** | Limits voluntary evictions (drains, upgrades) | `minAvailable: 2` |

```
Taint on GPU node:  nvidia.com/gpu=true:NoSchedule
   Pod WITHOUT toleration ──X──► GPU node
   Pod WITH toleration    ─────► GPU node   (toleration allows; affinity is what attracts)
```

---

## 18. Autoscaling & Self-Healing

```
           ┌─────────────── scale PODS ───────────────┐   ┌──── scale NODES ────┐
Metrics ─► │ HPA: more/fewer replicas                 │   │ Cluster Autoscaler  │
(CPU,      │ VPA: bigger/smaller requests             │──►│ or Karpenter:       │
 memory,   │ KEDA: event-driven (queue length, Kafka  │   │ Pending Pods → add  │
 custom)   │       lag), can scale to ZERO            │   │ nodes; idle nodes → │
           └──────────────────────────────────────────┘   │ remove              │
                                                          └─────────────────────┘
```

```
Metrics Server ──► HPA ──► Deployment.spec.replicas ──► new Pods Pending
(CPU/Memory/Custom)                                         │
                                                            ▼ no room on nodes?
                                                  Cluster Autoscaler adds a node
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: patient-api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: patient-api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```
HPA utilization is measured **against requests**, so requests must be set. Don't let HPA and VPA both act on CPU for the same workload.

### Self-healing summary
| Failure | Who reacts | What happens |
|---|---|---|
| Container crashes | kubelet | Restarts it per `restartPolicy` (backoff → CrashLoopBackOff) |
| Liveness probe fails | kubelet | Restarts the container |
| Readiness probe fails | EndpointSlice controller | Removes Pod from Service traffic |
| Pod deleted / fewer than desired | ReplicaSet controller | Creates new Pods |
| Node fails | Node controller | Marks node NotReady; after a timeout (~5 min default) Pods are evicted and recreated elsewhere |
| Not enough capacity | Cluster Autoscaler / Karpenter | Adds nodes |

---

## 19. Deployments & Rollouts

```
Rolling update (replicas=4, maxSurge=1, maxUnavailable=0)

Time ─────────────────────────────────────────────────────────►
v1 ReplicaSet:  ████  ████  ███   ██    █
v2 ReplicaSet:        █     ██    ███   ████     ← new Pod must be READY
Total Pods:     4     5     5     5     5 → 4      before an old one is removed
```

```yaml
spec:
  replicas: 4
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate          # or Recreate (stop all, then start all)
    rollingUpdate:
      maxSurge: 1                # extra Pods allowed during update
      maxUnavailable: 0          # never drop below 4 ready
  minReadySeconds: 10            # Pod must stay ready this long to count
```

```bash
kubectl set image deployment/patient-api api=myacr.azurecr.io/patient-api:1.5.0
kubectl rollout status  deployment/patient-api      # watch progress
kubectl rollout history deployment/patient-api      # list revisions
kubectl rollout undo    deployment/patient-api      # back to previous
kubectl rollout undo    deployment/patient-api --to-revision=3
kubectl rollout pause / resume deployment/patient-api
kubectl rollout restart deployment/patient-api      # new Pods, same spec (e.g., after config change)
```

| Strategy | How in K8s |
|---|---|
| Rolling update | Built in (Deployment) |
| Recreate | Built in (`type: Recreate`) — downtime, for apps that can't run two versions |
| Blue/green | Two Deployments; switch the Service selector or Gateway route |
| Canary | Gateway API weights, service mesh, or Argo Rollouts / Flagger with automated analysis |

---

## 20. Accessing Apps — Port Forwarding, Proxy, Exec & Exposure

### Which access method?
```
Who needs access?
 ├── Just ME, temporarily (debug, admin UI, DB) ──► kubectl port-forward
 ├── Me, to the K8s API or a Service via HTTP ────► kubectl proxy
 ├── Me, INSIDE a container ──────────────────────► kubectl exec / kubectl debug
 ├── Other Pods in the cluster ───────────────────► ClusterIP Service (+ DNS name)
 ├── External users (HTTP/HTTPS) ─────────────────► Ingress / Gateway API
 ├── External clients (TCP/UDP, one service) ─────► Service type LoadBalancer
 └── Quick dev cluster test ──────────────────────► NodePort / minikube service
```

### kubectl port-forward — how it works
```
Your laptop                     Control plane              Node                 Pod
┌──────────────────┐  HTTPS     ┌────────────┐  stream    ┌─────────┐          ┌───────────┐
│ localhost:8080   │──tunnel───►│ API server │───────────►│ kubelet │─────────►│ :80 (app) │
│ (browser / curl) │            └────────────┘            └─────────┘          └───────────┘
└──────────────────┘
• No Service, Ingress or public IP needed — goes through the API server (needs RBAC: pods/portforward)
• Traffic goes to ONE Pod (even for svc/ or deploy/ targets) — no load balancing
• TCP only; the tunnel breaks if that Pod restarts
```

```bash
# Pod
kubectl port-forward pod/patient-api-7f9c-abcde 8080:8080

# Service (kubectl picks one backing Pod; svc port → container targetPort mapping is applied)
kubectl port-forward svc/patient-api 8080:80 -n clinical

# Deployment
kubectl port-forward deploy/patient-api 8080:8080

# Several ports at once
kubectl port-forward svc/rabbitmq 5672:5672 15672:15672

# Let Kubernetes pick a free local port
kubectl port-forward svc/patient-api :80

# Expose to other machines on your network (careful!)
kubectl port-forward --address 0.0.0.0 svc/grafana 3000:80

# Common uses
kubectl port-forward svc/postgres 5432:5432          # connect pgAdmin / psql locally
kubectl port-forward svc/prometheus-server 9090:80   # open Prometheus UI
kubectl port-forward -n argocd svc/argocd-server 8443:443
```

### kubectl proxy — HTTP access to the API server
```bash
kubectl proxy --port=8001
# Kubernetes API
curl http://localhost:8001/api/v1/namespaces/clinical/pods
# Reach a Service through the API server proxy
curl http://localhost:8001/api/v1/namespaces/clinical/services/patient-api:80/proxy/healthz
```

### exec, logs, copy, debug
```bash
kubectl exec -it deploy/patient-api -- /bin/sh            # shell in a container
kubectl exec patient-api-xyz -c sidecar -- env            # run a command in a specific container
kubectl logs -f deploy/patient-api --all-containers       # stream logs
kubectl logs patient-api-xyz --previous                   # logs of the crashed (previous) container
kubectl logs -l app=patient-api --tail=100                # by label
kubectl cp clinical/patient-api-xyz:/app/logs/app.log ./app.log

# Distroless image with no shell? Attach an ephemeral debug container
kubectl debug -it patient-api-xyz --image=busybox --target=api
# Debug a copy of the Pod with a different command
kubectl debug patient-api-xyz -it --copy-to=debug-copy --container=api -- sh
# Debug a node (host filesystem mounted at /host)
kubectl debug node/aks-nodepool1-123 -it --image=ubuntu

# Throwaway test Pod for network checks from inside the cluster
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash
#   inside: curl http://patient-api.clinical/healthz ; nslookup patient-api.clinical
```

### Exposing externally (quick reference)
```bash
kubectl expose deployment patient-api --port=80 --target-port=8080            # ClusterIP
kubectl expose deployment patient-api --type=NodePort --port=80 --target-port=8080
kubectl expose deployment patient-api --type=LoadBalancer --port=80 --target-port=8080
minikube service patient-api     # opens a NodePort service in the browser (minikube)
# kind: use extraPortMappings in the cluster config, or port-forward
```

### Contexts & namespaces (which cluster am I talking to?)
```
~/.kube/config
├── clusters:  aks-dev, aks-prod
├── users:     andy-dev, andy-prod
└── contexts:  dev  = aks-dev  + andy-dev  + namespace clinical
               prod = aks-prod + andy-prod
```
```bash
kubectl config get-contexts
kubectl config use-context dev
kubectl config set-context --current --namespace=clinical
# kubectx / kubens are popular helper tools; k9s is a terminal UI
```

---

## 21. Security

### Identity & RBAC
```
WHO                          CAN DO WHAT                         WHERE
┌──────────────────┐        ┌───────────────────────┐           ┌───────────────────┐
│ User / Group     │        │ Role (namespaced)     │           │ RoleBinding       │
│ (via OIDC/Entra) │──bound─│ ClusterRole (cluster) │──via──────│ (one namespace)   │
│ ServiceAccount   │        │ verbs: get, list,     │           │ ClusterRoleBinding│
│ (for Pods)       │        │ watch, create, ...    │           │ (all namespaces)  │
└──────────────────┘        │ on resources: pods,   │           └───────────────────┘
                            │ secrets, deployments  │
                            └───────────────────────┘
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: read-own-secret, namespace: clinical }
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["db-creds"]     # only this one Secret
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: patient-api-read-secret, namespace: clinical }
subjects:
  - kind: ServiceAccount
    name: patient-api
    namespace: clinical
roleRef:
  kind: Role
  name: read-own-secret
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl auth can-i get secrets -n clinical --as=system:serviceaccount:clinical:patient-api
```

- Each workload gets its **own ServiceAccount**; set `automountServiceAccountToken: false` if it doesn't call the K8s API.
- **Workload identity** (Azure Workload Identity, EKS Pod Identity/IRSA, GKE Workload Identity) maps a ServiceAccount to a cloud identity → no cloud keys in Secrets.

### NetworkPolicy — default deny, then allow
```
Without policies:  every Pod ◄──► every Pod

With policies:
  ┌─────────┐   allowed :8080   ┌─────────────┐   allowed :5432   ┌──────────┐
  │ gateway │ ────────────────► │ patient-api │ ────────────────► │ postgres │
  └─────────┘                   └─────────────┘                   └──────────┘
  ┌──────────────┐                     ✗
  │ other-app    │ ────────────────────┘ denied
  └──────────────┘
```
```yaml
# 1) Default deny all ingress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-ingress, namespace: clinical }
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
# 2) Allow only the gateway to reach patient-api on 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-gateway-to-api, namespace: clinical }
spec:
  podSelector: { matchLabels: { app: patient-api } }
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: gateway } }
      ports: [{ port: 8080 }]
```
NetworkPolicies only work if the CNI enforces them (Calico, Cilium, Azure NPM, etc.). If you deny egress, remember to allow DNS (port 53 to CoreDNS).

### Pod hardening
```yaml
securityContext:              # Pod level
  runAsNonRoot: true
  runAsUser: 10001
  seccompProfile: { type: RuntimeDefault }
containers:
  - name: api
    securityContext:          # container level
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: { drop: ["ALL"] }
```
- **Pod Security Admission** labels on namespaces enforce the Pod Security Standards: `privileged`, `baseline`, `restricted` (`pod-security.kubernetes.io/enforce: restricted`).
- Policy engines (Kyverno, OPA Gatekeeper) enforce custom rules: approved registries, required labels, no `latest` tags.
- Supply chain: scan images, sign them (Sigstore/cosign), verify signatures at admission, use minimal/distroless images.

---

## 22. Packaging & GitOps

```
            ┌─────────────── how you package ───────────────┐
            │ Plain YAML   │ Kustomize        │ Helm         │
            │              │ base + overlays  │ templated    │
            │              │ (dev/prod        │ charts with  │
            │              │  patches)        │ values.yaml  │
            └──────────────┴──────────────────┴──────────────┘
                                   │
                                   ▼
Developer ─► Git repo (desired state) ◄── pull & reconcile ── Argo CD / Flux (in cluster)
   PR/review    ▲                                                   │
                │                                                   ▼
                └──────────── drift detected? sync back ◄──── Cluster
```

| Tool | Best for |
|---|---|
| **Helm** | Packaging reusable apps (charts), installing third-party software, values per environment |
| **Kustomize** | Patching plain YAML per environment without templates (built into `kubectl apply -k`) |
| **Argo CD / Flux** | GitOps: Git is the source of truth; the cluster pulls and reconciles; easy audit and rollback (git revert) |

```bash
helm install patient-api ./chart -f values-prod.yaml -n clinical
helm upgrade --install patient-api ./chart -f values-prod.yaml --atomic   # roll back on failure
helm rollback patient-api 3
kubectl apply -k overlays/prod
kubectl diff -k overlays/prod     # preview changes
```

---

## 23. Observability

```
┌─────────────────────── NODE ───────────────────────┐
│  Pods ──stdout/stderr──► /var/log/containers/*.log │
│                                │                   │
│  DaemonSet agent (OTel Collector / Fluent Bit) ────┼──► logs  ─► Loki / Elastic / Azure Monitor
│  kubelet / cAdvisor metrics ───────────────────────┼──► metrics ─► Prometheus / managed Prometheus
│  App OTel SDK ──OTLP──► Collector ─────────────────┼──► traces ─► Tempo / Jaeger / App Insights
└────────────────────────────────────────────────────┘
```

| Need | Tool |
|---|---|
| Quick CPU/memory | `kubectl top pods` / `kubectl top nodes` (needs metrics-server) |
| Metrics & alerts | Prometheus + kube-state-metrics + Grafana, or managed equivalents |
| Logs | Log to **stdout**; a DaemonSet ships them |
| Traces | OpenTelemetry SDK + OTel Collector (DaemonSet agent and/or gateway Deployment); OTel Operator can auto-instrument |
| Cluster events | `kubectl get events --sort-by=.lastTimestamp` (kept only ~1 hour by default — export them) |

---

## 24. Troubleshooting Playbook

```
kubectl get pods
   │
   ├── Pending ───────────► kubectl describe pod → Events:
   │                         • "Insufficient cpu/memory" → lower requests / add nodes
   │                         • "didn't tolerate taint"   → add toleration / right node pool
   │                         • PVC unbound               → check StorageClass / zone
   │
   ├── ImagePullBackOff ──► wrong image/tag, private registry without imagePullSecrets,
   │                        registry auth/network
   │
   ├── CrashLoopBackOff ──► kubectl logs <pod> --previous
   │                        • app exception, missing config/Secret, bad command
   │                        • liveness probe too aggressive
   │
   ├── OOMKilled ─────────► kubectl describe pod (Last State: OOMKilled)
   │                        → raise memory limit / fix leak / tune runtime heap
   │
   ├── CreateContainerConfigError ─► referenced ConfigMap/Secret/key doesn't exist
   │
   ├── Running but not Ready ──────► readiness probe failing → check endpoint & dependencies
   │
   └── Running & Ready but unreachable
          ├── kubectl get endpointslices -l kubernetes.io/service-name=<svc>
          │     empty? → Service selector doesn't match Pod labels / wrong targetPort
          ├── DNS: kubectl run tmp --rm -it --image=nicolaka/netshoot -- nslookup <svc>
          ├── NetworkPolicy blocking?
          └── Ingress/Gateway: check route, host, TLS secret, controller logs
```

---

## 25. kubectl Cheat Sheet

```bash
# Inspect
kubectl get pods -o wide -n clinical          # with node & IP
kubectl get all -n clinical
kubectl get pods -l app=patient-api -w        # watch by label
kubectl describe pod <pod>                    # events, probes, mounts
kubectl get pod <pod> -o yaml                 # full spec + status
kubectl explain deployment.spec.strategy      # built-in docs
kubectl api-resources                         # all resource types

# Change
kubectl apply -f k8s/                         # declarative (preferred)
kubectl diff -f k8s/                          # preview
kubectl scale deployment/patient-api --replicas=5
kubectl delete -f k8s/
kubectl label pod <pod> debug=true
kubectl annotate deployment/patient-api owner=team-clinical

# Nodes & maintenance
kubectl cordon <node>                         # no new Pods
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # evict (respects PDBs)
kubectl uncordon <node>
kubectl top nodes / kubectl top pods

# Output tricks
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods --sort-by=.status.startTime
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
```

---

## 26. Interview Q&A

**Q1. What happens when you run `kubectl apply` for a Deployment?**
The API server authenticates, authorizes, runs admission and stores it in etcd. The Deployment controller creates a ReplicaSet, which creates Pods. The scheduler binds Pods to nodes, and each node's kubelet starts the containers via the runtime and reports status.

**Q2. ConfigMap vs Secret?**
Both inject configuration as env vars or files. Secrets are for sensitive data, get separate RBAC, are mounted on tmpfs and can be encrypted at rest — but are only base64-encoded by default. Production systems usually sync from an external vault.

**Q3. You changed a ConfigMap but the app still uses the old value. Why?**
Env vars are read only at container start, and `subPath` mounts never update. Restart (rollout restart), use a hash annotation or Kustomize generator to trigger rollouts, or mount as a volume and have the app reload the file.

**Q4. Liveness vs readiness vs startup probes?**
Startup: has it booted (protects slow starters). Liveness: is it alive — failure restarts the container. Readiness: can it serve — failure only removes it from Service endpoints.

**Q5. How does a Service route traffic to Pods?**
A selector matches Pod labels; the EndpointSlice controller lists ready Pod IPs; kube-proxy (or eBPF) programs node rules so the Service's virtual IP forwards to those Pods. CoreDNS gives it a stable name.

**Q6. How do you access a database inside the cluster from your laptop?**
`kubectl port-forward svc/postgres 5432:5432`, which tunnels through the API server to one Pod. It needs RBAC permission and is for temporary debugging, not production access.

**Q7. Deployment vs StatefulSet vs DaemonSet?**
Deployment: interchangeable stateless replicas. StatefulSet: stable identity, ordered rollout, a persistent volume per replica. DaemonSet: one Pod per node for agents.

**Q8. Requests vs limits?**
Requests are what the scheduler reserves; limits are runtime ceilings. CPU over limit is throttled; memory over limit is OOMKilled. Together they decide the QoS class and eviction order.

**Q9. How do you secure a cluster?**
RBAC with least privilege and per-workload ServiceAccounts, workload identity, NetworkPolicies (default deny), Pod Security Standards (restricted), secrets in an external vault with encryption at rest, image scanning and signing, admission policies, private API endpoint and audit logs.

**Q10. A Pod is stuck in Pending. How do you debug it?**
`kubectl describe pod` and read the events: insufficient resources, taints without tolerations, unmet affinity, or an unbound PVC. Then fix requests, node pools, tolerations or storage.

**Q11. How do you achieve zero-downtime deployments?**
Rolling updates with `maxUnavailable: 0`, readiness probes, graceful shutdown (preStop delay + SIGTERM handling), PodDisruptionBudgets, and canaries via Gateway API or Argo Rollouts.

**Q12. Ingress vs Gateway API?**
Ingress is a simple, frozen L7 API with controller-specific annotations. Gateway API is its role-oriented successor with portable support for traffic splitting, header matching and non-HTTP protocols.

---

## 27. Quick Cheat Sheet

| Concept | One-liner |
|---|---|
| **Pod** | Smallest unit; 1+ containers sharing network/storage |
| **ReplicaSet** | Keeps N identical Pods alive |
| **Deployment** | Manages ReplicaSets; gives rolling updates & rollbacks |
| **StatefulSet** | Stable names + one disk per replica, ordered start/stop |
| **DaemonSet** | One Pod per node (agents) |
| **Job / CronJob** | Run to completion / on a schedule |
| **Service** | Stable virtual IP + DNS name + load balancing over ready Pods |
| **EndpointSlice** | The list of ready Pod IPs behind a Service |
| **Ingress / Gateway API** | HTTP(S) routing into the cluster (Gateway API is the successor) |
| **ConfigMap** | Non-sensitive config as env vars or files |
| **Secret** | Sensitive config; base64 only — add RBAC, encryption at rest, external vault |
| **PVC / PV / StorageClass** | Request storage / actual disk / how disks get created |
| **Probes** | Startup (booted?), liveness (restart?), readiness (send traffic?) |
| **Requests / limits** | Scheduling reservation / runtime ceiling |
| **HPA / VPA / Cluster Autoscaler** | Scale Pods out / Pods up / nodes |
| **Taints & tolerations, affinity** | Keep Pods off nodes / attract Pods to nodes |
| **PDB** | Minimum available Pods during voluntary disruptions |
| **RBAC / ServiceAccount** | Who can do what / identity for Pods |
| **NetworkPolicy** | Firewall rules between Pods |
| **Namespace** | Virtual cluster partition for multi-tenancy |
| **etcd** | The cluster's database — the source of truth |
| **kubelet** | Node agent that actually runs containers |
| **kube-proxy** | Programs network rules for Services |
| **Scheduler** | Decides which node a Pod runs on |
| **port-forward** | Temporary tunnel from your laptop to one Pod via the API server |

---

### The one-sentence summary

> You declare a **desired state**; the **API server** records it in **etcd**; **controllers** continuously compare it to reality and create/delete **Pods**; the **scheduler** places those Pods on nodes; **kubelet** runs them with their **ConfigMaps**, **Secrets** and **volumes**; **Services**, **kube-proxy** and **Ingress/Gateway** make them reachable; **probes**, **autoscalers** and **controllers** keep them healthy. Everything is a loop, and nothing is imperative.

---

### Kubernetes Architecture and Self Healing Flow

![Kubernetes Architecture](./images/k8s-architecture.png "Kubernetes Architecture")
