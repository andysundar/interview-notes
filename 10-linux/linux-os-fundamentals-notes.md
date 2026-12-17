# Linux OS Fundamentals for System Design — Processes, Memory, CPU & Storage I/O

> Goal: understand how the Linux kernel runs, schedules and feeds your services, well enough to explain latency, memory and I/O behavior in a design review and to diagnose production problems from first principles.
>
> Progression: **Processes & threads → Signals & graceful shutdown → PID 1 in containers → Memory (virtual memory, page cache, OOM killer) → Runtime memory in containers (.NET, JVM) → CPU scheduling & throttling → Storage I/O path & durability → Interview Q&A → Cheat sheet**
>
> Each topic has: *What it is*, *How it works*, *How it's used in system design*, and *Interview angle*.
>
> Related notes in this folder: `networking-system-design-notes.md` (Linux networking, Part 10), `linux-containers-security-operations-notes.md`, `linux-performance-troubleshooting-notes.md`.

---

## Table of Contents

**Part 1 — Processes**
1. [Processes, Threads & the Kernel](#1-processes-threads--the-kernel)
2. [Process States & Load Average](#2-process-states--load-average)
3. [Signals, Exit Codes & Graceful Shutdown](#3-signals-exit-codes--graceful-shutdown)
4. [PID 1, Zombies & Orphans in Containers](#4-pid-1-zombies--orphans-in-containers)

**Part 2 — Memory**
5. [Virtual Memory & Page Faults](#5-virtual-memory--page-faults)
6. [Page Cache & "Free" Memory](#6-page-cache--free-memory)
7. [Swap, Overcommit & the OOM Killer](#7-swap-overcommit--the-oom-killer)
8. [Runtime Memory in Containers (.NET & JVM)](#8-runtime-memory-in-containers-net--jvm)

**Part 3 — CPU**
9. [CPU Scheduling, Context Switches & CPU Time Breakdown](#9-cpu-scheduling-context-switches--cpu-time-breakdown)
10. [CPU Limits & Throttling (cgroups)](#10-cpu-limits--throttling-cgroups)
11. [NUMA, CPU Pinning & Noisy Neighbors](#11-numa-cpu-pinning--noisy-neighbors)

**Part 4 — Storage I/O**
12. [The I/O Path: VFS → Page Cache → Block Layer → Disk](#12-the-io-path-vfs--page-cache--block-layer--disk)
13. [Durability: write(), fsync & Direct I/O](#13-durability-write-fsync--direct-io)
14. [Disk Performance: IOPS, Throughput, Latency & Cloud Disks](#14-disk-performance-iops-throughput-latency--cloud-disks)
15. [File System Gotchas in Production](#15-file-system-gotchas-in-production)

16. [Interview Q&A](#16-interview-qa)
17. [Cheat Sheet](#17-cheat-sheet)

---

# Part 1 — Processes

## 1. Processes, Threads & the Kernel

**What it is:** A **process** is a running program with its own virtual address space, file descriptors and credentials. A **thread** is an execution path inside a process; threads share the address space. In Linux both are **tasks** scheduled by the kernel.

**How it works:**
```
┌──────────────────────── USER SPACE ────────────────────────┐
│  Process A (PID 100)                 Process B (PID 200)   │
│  ┌───────────────────────────────┐   ┌──────────────────┐  │
│  │ code │ heap │ stacks │ mmaps  │   │ own address space│  │
│  │ thread 1  thread 2  thread 3  │   │ thread 1         │  │
│  │ (share memory + open FDs)     │   │                  │  │
│  └───────────────┬───────────────┘   └────────┬─────────┘  │
└──────────────────┼────────────────────────────┼────────────┘
                   │ system calls (read, write, mmap, clone, futex…)
┌──────────────────▼────────────────────────────▼────────────┐
│ KERNEL: scheduler │ memory manager │ VFS/file systems      │
│         network stack │ drivers │ cgroups │ namespaces     │
└────────────────────────────────────────────────────────────┘
                   │
                 Hardware (CPU, RAM, disks, NIC)
```

**Creating processes — fork + exec:**
```
Shell (PID 50)
   │ fork()  → child is a copy (memory shared copy-on-write: pages copied only when written)
   ▼
Child (PID 51) ── exec("/usr/bin/dotnet") ──► replaces its memory with the new program
   │
   └── exit(code) → parent collects it with wait()
```

| Concept | Why it matters in design |
|---|---|
| **System call** = user → kernel transition | Each costs ~100 ns–µs; chatty I/O (tiny reads/writes) burns CPU in `sys` time → batch and buffer |
| **Copy-on-write fork** | Redis `BGSAVE` forks for snapshots: memory can briefly grow (up to 2×) if writes are heavy during the save |
| **Threads share memory** | Fast communication, but one crash kills all threads; needs locking |
| **Processes isolate** | A crash affects one process; communication via IPC/sockets |
| `/proc/<pid>/` | Live view of a process: `status`, `limits`, `fd/`, `maps`, `smaps`, `environ`, `cgroup` |

**Interview angle:** "System calls and context switches are not free" explains why batching, buffering and event loops matter.

---

## 2. Process States & Load Average

**What it is:** Every task is in one state at a time. The states tell you whether the system is CPU-bound, I/O-bound or stuck.

**How it works:**
```
                    scheduled
      ┌─────────── R (Running / Runnable) ◄────────────┐
      │                  │        │                    │
      │ waits for event  │        │ waits for disk /   │ woken up
      │ (socket, timer,  │        │ NFS / some kernel  │
      │  lock)           │        │ locks              │
      ▼                  │        ▼                    │
S (Interruptible sleep) ─┘   D (Uninterruptible sleep) ┘
  normal idle waiting         cannot be killed, even by SIGKILL, until I/O returns

T (Stopped: SIGSTOP / debugger)        Z (Zombie: exited, parent hasn't called wait())
```

| State | In `ps`/`top` | Many tasks in this state means |
|---|---|---|
| `R` | Running/runnable | CPU demand; if > CPU cores → **run-queue saturation** |
| `S` | Sleeping | Normal (waiting on network, timers) |
| **`D`** | Uninterruptible | **I/O problems**: slow disk, hung NFS/network storage |
| `Z` | Zombie | Parent not reaping children (bug, or missing init in a container) |
| `T` | Stopped | Debugging or job control |

**Load average** (`uptime`: 1, 5, 15-minute averages) = average number of tasks **in R or D**.
```
4-core machine:
  load 2.0 → ~50% busy (if R)        load 4.0 → saturated
  load 12  → work is queuing → check: is it CPU (R) or I/O (D)?
             vmstat "r" column = runnable, "b" column = blocked in D
```
Load average is not CPU utilization. A host with 0% CPU use can show load 50 if NFS hangs.

**How it's used in system design:** run-queue length (saturation) predicts latency better than CPU %. A service at 70% CPU with a long run queue still has queuing delay.

**Interview angle:** "High load with low CPU" → tasks in D state → I/O or network storage.

---

## 3. Signals, Exit Codes & Graceful Shutdown

**What it is:** **Signals** are asynchronous notifications sent to a process. They're how orchestrators ask services to stop, reload or dump diagnostics.

**Common signals:**
| Signal | # | Default action | Used for |
|---|---|---|---|
| `SIGHUP` | 1 | Terminate | Often repurposed: **reload config** (Nginx, HAProxy) |
| `SIGINT` | 2 | Terminate | Ctrl+C |
| `SIGQUIT` | 3 | Core dump | JVM thread dump |
| `SIGKILL` | 9 | Kill (**cannot be caught**) | Forced stop, OOM killer |
| `SIGSEGV` | 11 | Core dump | Invalid memory access |
| `SIGTERM` | 15 | Terminate (**can be caught**) | **Polite stop request** (Kubernetes, systemd, `docker stop`) |
| `SIGCHLD` | 17 | Ignore | Child exited → parent should `wait()` |
| `SIGUSR1/2` | 10/12 | Terminate | App-defined (log reopen, diagnostics) |

**Exit codes:** `128 + signal number` when killed by a signal.
| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 / 2 | App error / misuse |
| **137** | 128 + 9 → SIGKILL (**OOM killer** or forced kill after grace period) |
| **143** | 128 + 15 → SIGTERM (normal stop) |
| 139 | 128 + 11 → segmentation fault |

**Graceful shutdown timeline (Kubernetes/systemd):**
```
t=0     SIGTERM sent (Pod also removed from Service endpoints, in parallel)
        │  app: stop accepting new work → finish in-flight requests →
        │       commit offsets / flush buffers → close DB connections → exit(0)
        ▼
t≤30s   app exits cleanly (exit 143 or 0)
        ── OR ──
t=30s   grace period ends (terminationGracePeriodSeconds / systemd TimeoutStopSec)
        → SIGKILL → exit 137, in-flight work lost
```
| Runtime | How to handle SIGTERM |
|---|---|
| .NET Generic Host | Built in: `IHostApplicationLifetime.ApplicationStopping`; set `HostOptions.ShutdownTimeout` **below** the orchestrator's grace period |
| Java/Spring Boot | Shutdown hooks; `server.shutdown=graceful` |
| Node.js | `process.on('SIGTERM', ...)` → `server.close()` |
| Go | `signal.NotifyContext` → `server.Shutdown(ctx)` |

**How it's used in system design:** zero-downtime deploys, safe scale-in, and queue consumers that don't lose or duplicate work all depend on correct SIGTERM handling.

**Interview angle:** Exit code 137 means killed by SIGKILL. Check `OOMKilled` vs "grace period exceeded".

---

## 4. PID 1, Zombies & Orphans in Containers

**What it is:** In a container, your app is often **PID 1** of its PID namespace. PID 1 has special duties and special behavior.

**How it works:**
```
Normal host                              Container (own PID namespace)
PID 1 = systemd                          PID 1 = YOUR APP (e.g., dotnet / java / node)
 • reaps orphaned zombies                 • kernel applies NO default action for signals
 • handles signals properly                 PID 1 hasn't installed a handler for → SIGTERM may be IGNORED
                                          • orphaned child processes are re-parented to it
                                            → if it never calls wait(), ZOMBIES accumulate

Orphan: parent dies → child re-parented to PID 1
Zombie: child exited, parent never called wait() → process table entry stays (PID leak)
```

**Classic Dockerfile bug — shell form:**
```dockerfile
# ✗ Shell form: PID 1 is /bin/sh, which does NOT forward SIGTERM to your app
ENTRYPOINT dotnet PatientApi.dll

# ✓ Exec form: your app is PID 1 and receives SIGTERM directly
ENTRYPOINT ["dotnet", "PatientApi.dll"]

# ✓ If the app spawns children (scripts, workers): use a tiny init that forwards signals and reaps zombies
ENTRYPOINT ["/usr/bin/tini", "--", "dotnet", "PatientApi.dll"]
#   or: docker run --init …
```
If a shell wrapper script is needed, end it with `exec "$@"` so the app replaces the shell as PID 1.

| Symptom | Cause | Fix |
|---|---|---|
| Pods always take the full 30 s to stop, then exit 137 | SIGTERM not reaching or not handled by the app | Exec-form ENTRYPOINT, handle SIGTERM, `tini` |
| `<defunct>` processes piling up; "fork: Resource temporarily unavailable" | Zombies not reaped; PID limit (`pids.max`) hit | `tini`/`dumb-init`, fix parent to `wait()` |

**Interview angle:** "Why does my container take 30 seconds to stop?" → PID 1 signal handling.

---

# Part 2 — Memory

## 5. Virtual Memory & Page Faults

**What it is:** Each process sees its own large, private **virtual address space**. The kernel maps virtual **pages** (usually 4 KB) to physical RAM frames on demand using page tables.

**How it works:**
```
Process virtual address space                Page table            Physical RAM
┌───────────────────────┐ high
│ stack (per thread)    │ ───────────────────► mapped ───────────► frame 812
│        ↓              │
│   (unmapped gap)      │
│ mmap: shared libs,    │ ───────────────────► mapped ───────────► frame 77 (shared by all
│ memory-mapped files   │                                           processes using libc)
│        ↑              │
│ heap (malloc / GC)    │ ───────────────────► NOT yet mapped ──► first touch = PAGE FAULT
│ data / code           │                                         → kernel allocates a frame
└───────────────────────┘ low
```

| Term | Meaning |
|---|---|
| **VSZ / VIRT** | Virtual memory reserved (often huge, mostly meaningless) |
| **RSS / RES** | Resident memory actually in RAM (includes shared pages) |
| PSS | RSS with shared pages divided among sharers (fairer for totals) |
| **Minor page fault** | Page in RAM but not mapped yet → cheap (µs) |
| **Major page fault** | Page must be read from disk (swap or file) → expensive (ms) |
| Anonymous memory | Heap/stack, not backed by a file → can only go to swap |
| File-backed memory | Code, mmapped files, page cache → can be dropped and re-read |
| TLB | CPU cache of address translations; huge pages (2 MB) reduce TLB misses |
| **Transparent Huge Pages (THP)** | Kernel auto-merges pages; causes latency spikes/memory bloat for some DBs → Redis, MongoDB and others advise disabling or `madvise` |

**How it's used in system design:** Rising major faults mean the working set doesn't fit in RAM. Latency jumps from microseconds to milliseconds.

---

## 6. Page Cache & "Free" Memory

**What it is:** Linux uses otherwise unused RAM to cache file data (**page cache**). Reads hit RAM instead of disk; writes are buffered and flushed later.

**How it works:**
```
$ free -h
              total   used   free   shared  buff/cache   available
Mem:           31Gi   9Gi    0.8Gi   0.2Gi     21Gi         21Gi
                              ▲                  ▲              ▲
              "free" looks scary          page cache       what apps can actually get
                                          (reclaimable)    → THIS is the number to watch

RAM:  [ app memory 9G ][ page cache 21G ───────────────────── ][free 0.8G]
                          ▲ shrinks automatically when apps need memory
```
"Linux ate my RAM" is normal: unused RAM is wasted RAM.

**How it's used in system design:**
| System | Relies on page cache for |
|---|---|
| **Kafka** | Recent messages served from page cache; sequential writes; `sendfile` zero-copy to consumers. Size brokers with RAM for the "hot" window of data |
| PostgreSQL | `shared_buffers` + OS page cache (double caching is by design) |
| Elasticsearch/Lucene | Index files via mmap → leave ~50% of RAM for page cache, not heap |
| Static file servers | Hot files served from RAM |

**Containers:** page cache used by a container's files is **charged to its cgroup**. Kubernetes uses the **working set** (usage minus inactive file cache) for eviction and `kubectl top`. A container with high "usage" may still be fine, but a working set approaching the limit is not.

**Interview angle:** "Free memory is near zero, should we add RAM?" → check `available`, swap activity and major faults first.

---

## 7. Swap, Overcommit & the OOM Killer

**What it is:** What Linux does when memory runs out.

**How it works:**
```
Memory pressure rises
   │
   ├─1─► Reclaim page cache (drop clean file pages, write back dirty ones)
   ├─2─► Swap out anonymous pages (if swap enabled) → major faults later → LATENCY
   └─3─► Still no memory → OOM KILLER picks a victim (highest oom_score) → SIGKILL (exit 137)

In a cgroup (container) with a memory limit:
   usage hits memory.max → reclaim within the cgroup → still over → OOM kill INSIDE that cgroup
   (memory.high = soft limit: throttles and reclaims before the hard limit)
```

| Concept | Detail |
|---|---|
| **Overcommit** | Linux lets processes reserve more memory than exists (`vm.overcommit_memory`: 0 heuristic default, 1 always, 2 strict). Allocation succeeds; failure appears later as an OOM kill |
| `oom_score_adj` (−1000 to 1000) | Bias the OOM killer; −1000 = never kill (used for critical system daemons) |
| Kubernetes QoS → OOM priority | BestEffort killed first, Guaranteed last (kubelet sets `oom_score_adj`) |
| Swap on servers | Often disabled for latency-sensitive services (Kubernetes historically required it off; newer versions support swap with restrictions) |
| Evidence | `dmesg -T \| grep -i -E 'killed process\|oom'`, `kubectl describe pod` → `OOMKilled`, exit 137 |

**Node vs container OOM:**
```
Container limit hit      → only that container killed, restartCount++, reason OOMKilled
Node out of memory       → kubelet EVICTS Pods (memory pressure, by QoS & usage over requests)
                           and/or kernel OOM killer acts on the node
```

**Interview angle:** Set memory requests to real usage and limits with headroom. Alert on working set vs limit, and treat restarts with exit code 137 as an incident signal.

---

## 8. Runtime Memory in Containers (.NET & JVM)

**What it is:** Managed runtimes size their heaps and thread pools from what they *think* the machine has. In containers, that must come from **cgroup limits**, not the host's RAM.

**How it works:**
```
Container memory limit: 1 GiB  (cgroup memory.max)
┌─────────────────────────────────────────────────────────────────┐
│ Managed heap (GC)  │ native memory: thread stacks, JIT code,    │
│                    │ runtime metadata, TLS buffers, mmaps,      │
│                    │ native libs (e.g., gRPC/SQL drivers)       │
└─────────────────────────────────────────────────────────────────┘
 ▲ heap limit must leave room for non-heap memory, or the KERNEL kills the process (137)
   even though the GC never saw an OutOfMemoryException
```

| | .NET | JVM |
|---|---|---|
| Container-aware | Yes (reads cgroup limits) | Yes (modern JDKs) |
| Default heap limit | Heap hard limit defaults to **75%** of the container memory limit | Max heap defaults to **25%** of container memory (often too small) |
| Tune with | `DOTNET_GCHeapHardLimitPercent` / `GCHeapHardLimit`; Server vs Workstation GC; `DOTNET_GCHeapCount`; `DOTNET_GCConserveMemory` | `-XX:MaxRAMPercentage=70` (instead of fixed `-Xmx`); `-XX:ActiveProcessorCount` |
| CPU awareness | `Environment.ProcessorCount` reflects CPU limit | Detects CPU quota |
| Gotcha | **Server GC** creates one heap per core → high memory in small containers; consider Workstation GC or fewer heaps | 25% default wastes memory; too high a % leaves no room for metaspace/threads/direct buffers |

**How it's used in system design:** right-size Pods by measuring heap and non-heap memory under load. Set the runtime limit explicitly. Alert before the working set approaches the container limit.

**Interview angle:** "Pods restart with 137 but the app never logs out-of-memory" → the kernel killed it: non-heap memory or a heap limit too close to the container limit.

---

# Part 3 — CPU

## 9. CPU Scheduling, Context Switches & CPU Time Breakdown

**What it is:** The kernel scheduler decides which runnable task runs on each core and for how long.

**How it works:**
```
Per-core run queues (CFS; replaced by EEVDF from kernel 6.6 — same "fair share" idea)
Core 0: [ task A ][ task B ][ task C ]   ← each gets CPU time proportional to its WEIGHT
Core 1: [ task D ]                       (nice value / cgroup cpu.weight)
Core 2: [ task E ][ task F ]             load balancer migrates tasks between cores
Core 3: [ idle ]

Context switch = save registers/state of one task, load another (µs + cache/TLB warm-up cost)
  voluntary   → task blocked (I/O, lock)   — many = I/O-heavy or lock contention
  involuntary → time slice used up         — many = CPU contention (too many runnable threads)
```

**Reading CPU time (`top`, `mpstat`, `vmstat`):**
| Field | Meaning | High value suggests |
|---|---|---|
| `us` | User code | App computation (profile it) |
| `sy` | Kernel code | Many syscalls, small I/O, networking, lock contention |
| `ni` | Low-priority (niced) user code | Background jobs |
| `id` | Idle | — |
| **`wa`** | Idle **while waiting for I/O** | Storage bottleneck (not CPU work) |
| `hi` / **`si`** | Hardware / software interrupts | Heavy network packet processing |
| **`st`** | **Steal**: hypervisor gave your vCPU to another VM | Noisy neighbor or burstable instance out of credits |

**How it's used in system design:** too many threads leads to context-switch overhead and cache thrashing, which is why thread pools are sized near the core count for CPU work and async I/O is used for waiting work.

---

## 10. CPU Limits & Throttling (cgroups)

**What it is:** Containers get CPU through cgroup settings. **Requests** become a weight (share under contention). **Limits** become a hard quota per period, and exceeding it causes **throttling**.

**How it works:**
```
Kubernetes                       cgroup v2
requests.cpu: 500m   ───────►   cpu.weight   (relative share when CPU is contended)
limits.cpu:   1      ───────►   cpu.max = "100000 100000"  (100 ms quota per 100 ms period)

Multi-threaded app with limit = 1 CPU, 8 busy threads:
Period (100 ms):  |████ quota used in first 12.5 ms ████|──────── THROTTLED 87.5 ms ────────|
                   8 threads × 12.5 ms = 100 ms           no thread can run → requests wait
                                                          → p99 latency spikes
Average CPU usage over a minute may look like only ~40% of the limit!
```

| Signal | Where |
|---|---|
| Throttled periods/time | `cat /sys/fs/cgroup/cpu.stat` → `nr_throttled`, `throttled_usec`; Prometheus `container_cpu_cfs_throttled_periods_total` |
| Ratio to alert on | throttled periods ÷ total periods (e.g., > 5–10%) |

**Options:**
| Approach | Trade-off |
|---|---|
| Raise or **remove CPU limits** (keep accurate requests) | Common for latency-sensitive services; relies on requests for fair sharing; needs namespace quotas/governance |
| Reduce parallelism (fewer threads, GC heaps, worker counts) | Match concurrency to the limit |
| Guaranteed QoS + static CPU manager (exclusive cores) | Predictable latency; less efficient packing |

**Interview angle:** "p99 latency got worse after moving to Kubernetes, but CPU usage is low" → check CPU throttling first.

---

## 11. NUMA, CPU Pinning & Noisy Neighbors

**What it is:** Hardware and virtualization effects that matter at high performance.

**NUMA (Non-Uniform Memory Access):**
```
┌──────── Socket 0 ────────┐        ┌──────── Socket 1 ────────┐
│ cores 0–15  │ local RAM  │◄──────►│ cores 16–31 │ local RAM  │
└──────────────────────────┘        └──────────────────────────┘
                       interconnect (remote access adds latency)

Thread on core 3 reading memory attached to socket 1 → remote access → higher latency
```
- Large databases, caches and high-frequency trading pin processes and memory to one NUMA node (`numactl`, Kubernetes Topology Manager).
- `lscpu`, `numactl --hardware`, `numastat` show the layout and remote accesses.

**CPU pinning/affinity:** `taskset`, Kubernetes static CPU manager (Guaranteed Pods with integer CPUs get exclusive cores) → fewer cache misses and migrations, more predictable latency.

**Noisy neighbors:**
| Source | Signal | Mitigation |
|---|---|---|
| Other VMs on the host | `%st` steal time | Bigger or dedicated instances, avoid burstable types for steady load |
| Other Pods on the node | CPU/memory/I/O contention, throttling | Requests/limits, anti-affinity, dedicated node pools |
| Burstable instance credits | Sudden slowdowns after sustained load | Monitor credits; use fixed-performance instances |

---

# Part 4 — Storage I/O

## 12. The I/O Path: VFS → Page Cache → Block Layer → Disk

**What it is:** The layers a `read()` or `write()` goes through before reaching the disk.

**How it works:**
```
App: write(fd, buf)            read(fd, buf)
        │                           │
        ▼                           ▼
┌─────────────────────────────────────────────────────────┐
│ VFS (Virtual File System): one API for every file system│
└───────────────────────────┬─────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────┐
│ PAGE CACHE                                              │
│  write → copy into cache, mark page DIRTY, return       │ ◄── fast, NOT yet durable
│  read  → hit: return from RAM │ miss: go to disk        │
└───────────────────────────┬─────────────────────────────┘
                            │ write-back (background flusher, or fsync)
                            ▼
┌─────────────────────────────────────────────────────────┐
│ File system (ext4 / XFS): journaling, allocation        │
├─────────────────────────────────────────────────────────┤
│ Block layer: request queues, merging, I/O scheduler     │
│   (none / mq-deadline for NVMe & SSD, bfq for desktop)  │
├─────────────────────────────────────────────────────────┤
│ Device driver ──► NVMe SSD / cloud network disk         │
└─────────────────────────────────────────────────────────┘
```

**Dirty page write-back:**
| Setting | Meaning |
|---|---|
| `vm.dirty_background_ratio` (or `_bytes`) | Above this % of memory dirty → background flushing starts |
| `vm.dirty_ratio` (or `_bytes`) | Above this % → **writing processes are blocked** until data is flushed (sudden write stalls) |

Large write bursts (log floods, big file copies) can hit `dirty_ratio` and stall unrelated writes on the same disk.

**Readahead:** sequential reads prefetch the next blocks, which is why sequential I/O is fast and why Kafka and log-structured stores favor it.

---

## 13. Durability: write(), fsync & Direct I/O

**What it is:** The difference between "the OS accepted my write" and "my data survives a power loss".

**How it works:**
```
write()        → data in page cache (RAM)          lost on crash/power failure ✗
fsync(fd)      → data + metadata flushed to disk   durable ✓ (if the device honors flushes)
fdatasync(fd)  → data (+ only essential metadata)  durable, slightly cheaper
O_DIRECT       → bypass page cache (app manages its own cache; e.g., ScyllaDB, some MySQL/Oracle configs)
O_SYNC/O_DSYNC → every write is synchronous

Safe file replacement:
  write temp file → fsync(temp) → rename(temp, final) (atomic) → fsync(directory)
```

| System | Durability approach |
|---|---|
| PostgreSQL / MySQL InnoDB | WAL/redo log + `fsync` on commit; **group commit** batches many transactions into one fsync |
| Kafka | Doesn't fsync each message by default; durability from **replication** (`acks=all`, `min.insync.replicas`) |
| Redis | AOF with `appendfsync everysec` (lose ≤ ~1 s) or `always` (slow, safest) |
| etcd | fsync on every write → **needs low-latency disks** (slow fsync = leader elections, cluster instability) |

**Design rule:** durability costs fsync latency. Systems scale by **batching** (group commit) or by **replicating** to other machines instead of waiting for local disk.

**Interview angle:** "Is the data safe once write() returns?" No, only after fsync or replication acknowledges it.

---

## 14. Disk Performance: IOPS, Throughput, Latency & Cloud Disks

**What it is:** The three dimensions of storage performance, and the caps cloud disks impose.

| Metric | Meaning | Matters for |
|---|---|---|
| **IOPS** | I/O operations per second | Small random I/O (databases, indexes) |
| **Throughput** | MB/s | Large sequential I/O (logs, Kafka, backups, analytics) |
| **Latency** | Time per I/O (`await`) | Commit latency, p99 of DB queries |
| Queue depth | Outstanding I/Os | NVMe/cloud disks need parallelism to reach rated IOPS |

```
Throughput = IOPS × I/O size
  10,000 IOPS × 4 KB   =  40 MB/s
  10,000 IOPS × 256 KB = 2.5 GB/s (but the disk's MB/s cap will hit first)
```

**Reading `iostat -x 1`:**
| Column | Meaning | Watch for |
|---|---|---|
| `r/s`, `w/s` | Reads/writes per second | Near the disk's IOPS cap |
| `rkB/s`, `wkB/s` | Throughput | Near the MB/s cap |
| `r_await`, `w_await` | Average latency (ms), incl. queueing | Rising = saturation |
| `aqu-sz` | Average queue size | Persistently high = backlog |
| `%util` | Time the device was busy | **Misleading for SSD/NVMe/cloud disks** (they serve many I/Os in parallel); use await and caps instead |

**Cloud disk realities:**
| Reality | Design impact |
|---|---|
| Network-attached disks (EBS, Azure Managed Disks, PD) have **provisioned IOPS and MB/s caps**, sometimes tied to size | Size or provision for IOPS, not just capacity |
| **Burst credits** on some disk/instance types | Performance falls off a cliff when credits run out |
| **VM-level caps** on total disk throughput | A large disk on a small VM is capped by the VM |
| Local NVMe (instance store) | Very fast, but **data lost** when the VM stops → use with replication (Kafka, Cassandra) |
| Higher latency than local disk (~ms) | fsync-heavy systems (etcd, databases) need premium/low-latency tiers |

---

## 15. File System Gotchas in Production

| Problem | Symptom | Diagnose | Fix |
|---|---|---|---|
| **Inode exhaustion** | "No space left on device" but `df -h` shows free space | `df -i` | Fewer small files; bigger inode ratio; clean temp/cache dirs |
| **Deleted but open files** | `df` says full, `du` says much less | `lsof +L1` (deleted files still open) | Restart/reload the process holding them; rotate logs with `copytruncate` or signal-based reopen |
| Log growth | Disk fills, app crashes | `du -xh / \| sort -h \| tail` | logrotate, journald limits, ship logs off-host, container log size limits |
| `atime` updates | Extra writes on every read | `mount` options | `noatime`/`relatime` (relatime is the common default) |
| Many files in one directory | Slow listings and lookups | — | Shard into subdirectories (hash prefixes) or use object storage |
| Container writable layer | Writes to the container's overlay layer are slow and lost on restart | — | Use volumes (emptyDir/PVC) for data and scratch |
| Read-only root file system | App fails writing temp files | Logs | Mount an `emptyDir` at `/tmp` |
| NFS/network FS hangs | Tasks stuck in `D`, high load | `ps -eo state,cmd \| grep '^D'` | Timeouts/soft mounts where safe; avoid network FS on critical paths |

---

## 16. Interview Q&A

**Q1. A host has load average 40 on 8 cores, but CPU is 10% busy. What's happening?**
Load counts tasks in R and D states. Low CPU plus high load means tasks are blocked in uninterruptible I/O (slow disk, hung NFS). Check `vmstat` (`b` column), `ps` for D-state tasks and `iostat`.

**Q2. Pods restart with exit code 137 and no error in the app logs. Why?**
SIGKILL, usually the kernel OOM killer when the container hits its memory limit (reason `OOMKilled`). Common cause: runtime heap plus non-heap memory exceeds the limit. Measure the working set and set the runtime heap limit as a percentage with headroom.

**Q3. Why does `free` show almost no free memory on a healthy server?**
The page cache uses spare RAM and is reclaimable. Watch `available`, swap activity and major page faults instead.

**Q4. p99 latency doubled after moving to Kubernetes, but CPU usage looks low.**
CFS quota throttling: multi-threaded bursts use the CPU limit early in each 100 ms period and then stall. Check throttling metrics; raise or remove limits, keep requests accurate, or reduce parallelism.

**Q5. Is data durable when write() returns?**
No. It's in the page cache. Durability needs fsync/fdatasync (or O_DSYNC/O_DIRECT with device flushes) or acknowledged replication.

**Q6. Why does my container take 30 seconds to stop?**
The app isn't receiving or handling SIGTERM: shell-form ENTRYPOINT, PID 1 behavior, or no shutdown handler. Use exec form or tini, and handle SIGTERM.

**Q7. Why does Kafka need lots of RAM even though the JVM heap is small?**
Kafka relies on the OS page cache for reads and writes and uses zero-copy sends. The free RAM is the cache.

**Q8. Disk shows 100% %util but the app seems fine — problem?**
Not necessarily on SSD/NVMe/cloud disks, which handle parallel I/O. Look at await latency, queue size and the provisioned IOPS/throughput caps.

**Q9. Why is etcd sensitive to disk performance?**
It fsyncs every write to its WAL. Slow fsync delays heartbeats and commits, causing leader elections and API server latency.

---

## 17. Cheat Sheet

```
PROCESSES   process = address space + FDs; threads share memory; fork (copy-on-write) + exec; /proc/<pid>/
STATES      R run · S sleep · D uninterruptible (I/O!) · Z zombie · T stopped; load avg = R + D (not CPU %)
SIGNALS     SIGTERM 15 (polite, catchable) → grace period → SIGKILL 9 (uncatchable); SIGHUP reload
EXIT CODES  137 = SIGKILL (OOM / grace exceeded) · 143 = SIGTERM · 139 = segfault
PID 1       no default signal handling, must reap zombies → exec-form ENTRYPOINT, tini/dumb-init, `exec "$@"`
MEMORY      VSZ meaningless, RSS resident, PSS fair share; minor vs major faults; THP off/madvise for DBs
PAGE CACHE  spare RAM caches files; watch "available" not "free"; Kafka/ES depend on it; counted in cgroup
OOM         reclaim → swap → OOM killer (oom_score); cgroup memory.max → container OOMKilled (137)
RUNTIMES    .NET heap limit default 75% of container; Server GC heap per core; JVM default 25% → MaxRAMPercentage
CPU         us/sy/wa/si/st; run queue > cores = saturation; context switches voluntary vs involuntary
THROTTLING  limits → cpu.max quota per 100 ms; bursts stall → p99 spikes; check nr_throttled
NUMA        remote memory slower; pin big DBs; steal time = noisy neighbor VM
I/O PATH    VFS → page cache (dirty pages) → FS → block layer/scheduler → device; dirty_ratio stalls writers
DURABILITY  write() ≠ durable; fsync/fdatasync; temp + fsync + rename; group commit; replication (Kafka acks=all)
DISKS       IOPS × size = MB/s; await & queue > %util; cloud caps & burst credits; local NVMe is ephemeral
GOTCHAS     df -i (inodes), lsof +L1 (deleted open files), log rotation, D-state NFS hangs, overlay writes
```
