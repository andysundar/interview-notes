# How Kubernetes (K8s) Works — Explained with Diagrams

Kubernetes is a **container orchestrator**. You tell it *what* you want ("run 3 copies of this app"), and it continuously works to make reality match your wish. Everything below is built around that one idea.

---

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
│  │   │               │   │              │   │                    │     │  │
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
│   │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │        │
│   │  │  kubelet   │  │  │  │  kubelet   │  │  │  │  kubelet   │  │        │
│   │  │ kube-proxy │  │  │  │ kube-proxy │  │  │  │ kube-proxy │  │        │
│   │  │ containerd │  │  │  │ containerd │  │  │  │ containerd │  │        │
│   │  │ ┌──┐ ┌──┐  │  │  │  │ ┌──┐ ┌──┐  │  │  │  │ ┌──┐ ┌──┐  │  │        │
│   │  │ │Pod│ │Pod│ │  │  │  │ │Pod│ │Pod│ │  │  │  │ │Pod│ │Pod│ │  │        │
│   │  │ └──┘ └──┘  │  │  │  │ └──┘ └──┘  │  │  │  │ └──┘ └──┘  │  │        │
│   │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │        │
│   └──────────────────┘  └──────────────────┘  └──────────────────┘        │
└───────────────────────────────────────────────────────────────────────────┘
```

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
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│          ┌──────────────┼──────────────┬───────────────┐        │
│          ▼              ▼              ▼               ▼        │
│   ┌────────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │
│   │   etcd     │  │ Scheduler │  │Controller │  │  Cloud    │   │
│   │            │  │           │  │ Manager   │  │ Controller│   │
│   │ persistent │  │ "which    │  │           │  │ Manager   │   │
│   │ cluster    │  │  node     │  │ runs the  │  │ (talks to │   │
│   │ state      │  │  fits?"   │  │ built-in  │  │  AWS/GCP) │   │
│   └────────────┘  └───────────┘  │ control   │  └───────────┘   │
│                                  │ loops     │                  │
│                                  └───────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

| Component | Job |
|---|---|
| **etcd** | Distributed key-value store. Holds the *entire* cluster state. Lose it, lose the cluster. |
| **API Server** | The hub. Validates, authenticates, and persists every change. Nothing talks to etcd directly except this. |
| **Scheduler** | Watches for Pods with no node assigned → picks the best node based on resources, affinity, taints. |
| **Controller Manager** | Runs dozens of control loops (Deployment, ReplicaSet, Node, Job controllers…). Each one nudges reality toward the desired state. |
| **Cloud Controller Manager** | Bridges to your cloud provider: provisions load balancers, attaches volumes, etc. |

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
│   │  • Runs health probes (liveness / readiness).             │   │
│   │  • Reports node + Pod status back to API server.          │   │
│   └───────────────────────┬───────────────────────────────────┘   │
│                           │ CRI (Container Runtime Interface)     │
│   ┌───────────────────────▼───────────────────────────────────┐   │
│   │  Container Runtime (containerd / CRI-O)                   │   │
│   │  • Pulls images, creates containers, manages namespaces   │   │
│   └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│   ┌───────────────────────────────────────────────────────────┐   │
│   │  kube-proxy                                               │   │
│   │  • Programs iptables/IPVS rules so that Service IPs       │   │
│   │    route to the right Pods.                               │   │
│   └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐               │
│   │   POD       │  │   POD       │  │   POD       │               │
│   │ ┌───┐ ┌───┐ │  │ ┌───┐       │  │ ┌───┐ ┌───┐ │               │
│   │ │app│ │side│ │  │ │app│       │  │ │app│ │app│ │               │
│   │ │   │ │car│ │  │ │   │       │  │ │   │ │   │ │               │
│   │ └───┘ └───┘ │  │ └───┘       │  │ └───┘ └───┘ │               │
│   │  shared net │  │             │  │             │               │
│   │  namespace  │  │             │  │             │               │
│   └─────────────┘  └─────────────┘  └─────────────┘               │
└───────────────────────────────────────────────────────────────────┘
```

**Key point:** a **Pod** is the smallest deployable unit — one or more containers sharing a network namespace and storage. Containers in a Pod talk to each other over `localhost`.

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

**Rolling update:** Deployment creates a *new* ReplicaSet (v2), scales it up while scaling the old one (v1) down. That's why rollbacks are instant.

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
   │                        │    to it                         │
   │                        │                                 │
   │                        │ 6. kubelet on that node ───────>│
   │                        │    notices "a Pod was assigned  │
   │                        │    to me"                       │
   │                        │                                 │
   │                        │              7. kubelet → CRI   │
   │                        │              pulls image,       │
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

### Layer 2: Service (stable virtual IP)

Pods are ephemeral — they die and get new IPs. A **Service** gives you a stable address.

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
                                            │ load balances via
                                            │ kube-proxy iptables/IPVS
                                 ┌──────────┼──────────┐
                                 ▼          ▼          ▼
                              ┌─────┐   ┌─────┐   ┌─────┐
                              │ Pod │   │ Pod │   │ Pod │
                              └─────┘   └─────┘   └─────┘
                              (any can die; Service keeps working)
```

Service types: `ClusterIP` (internal), `NodePort` (exposes on each node's IP), `LoadBalancer` (cloud LB).

### Layer 3: Ingress (HTTP routing from outside)

```
                       Internet
                          │
                          ▼
                 ┌─────────────────┐
                 │     INGRESS     │  ← L7 routing by host/path
                 │   CONTROLLER    │     (nginx, Traefik, ALB...)
                 │                 │
                 └────────┬────────┘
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
│   Ingress    │  matches path /api → service "api-svc"
└──────┬───────┘
       ▼
┌──────────────┐
│ Service      │  ClusterIP 10.96.0.42:80
│ (api-svc)    │  kube-proxy picks a healthy Pod
└──────┬───────┘
       ▼
┌──────────────┐
│    Pod       │  your container, running on some node
│  (container) │
└──────────────┘
```

---

## 9. Quick Cheat Sheet

| Concept | One-liner |
|---|---|
| **Pod** | Smallest unit; 1+ containers sharing network/storage |
| **ReplicaSet** | Keeps N identical Pods alive |
| **Deployment** | Manages ReplicaSets; gives rolling updates & rollbacks |
| **Service** | Stable virtual IP + load balancing over Pods |
| **Ingress** | HTTP(S) routing into the cluster |
| **ConfigMap / Secret** | Inject config & credentials into Pods |
| **Namespace** | Virtual cluster partition for multi-tenancy |
| **etcd** | The cluster's database — the source of truth |
| **kubelet** | Node agent that actually runs containers |
| **kube-proxy** | Programs network rules for Services |
| **Scheduler** | Decides which node a Pod runs on |

---

### The one-sentence summary

> You declare a **desired state**; the **API server** records it in **etcd**; **controllers** continuously compare it to reality and create/delete **Pods**; the **scheduler** places those Pods on nodes; **kubelet** runs them; **kube-proxy** and **Ingress** make them reachable. Everything is a loop, and nothing is imperative.

---

### Kubernetes Architecture and Self Healing Flow

![Kubernetes Architecture](./images/k8s-architecture.png "Kubernetes Architecture")