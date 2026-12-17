# Linux Performance Analysis & Troubleshooting — System Design Notes

> Goal: diagnose production problems methodically instead of guessing. Know which methodology to apply, which command answers which question, and how the classic Linux failure modes look in practice.
>
> Progression: **Mindset & methodologies (USE, RED, drill-down) → The 60-second checklist → Deeper tools (per resource) → Profiling (perf, flame graphs, off-CPU) → eBPF tracing tools → Troubleshooting framework → 10 real scenarios → Interview Q&A → Cheat sheet**
>
> Related notes in this folder: `linux-os-fundamentals-notes.md` (the concepts behind every metric here), `linux-containers-security-operations-notes.md`, `networking-system-design-notes.md` (Part 10, network troubleshooting).

---

## Table of Contents

**Part 1 — Methodology**
1. [Performance Mindset](#1-performance-mindset)
2. [The USE Method (Resources)](#2-the-use-method-resources)
3. [The RED Method (Services) & How They Fit Together](#3-the-red-method-services--how-they-fit-together)

**Part 2 — Tools**
4. [The 60-Second Checklist](#4-the-60-second-checklist)
5. [Deeper Tools per Resource](#5-deeper-tools-per-resource)
6. [Profiling: perf, Flame Graphs & Off-CPU Analysis](#6-profiling-perf-flame-graphs--off-cpu-analysis)
7. [eBPF Tracing Tools](#7-ebpf-tracing-tools)
8. [strace & Runtime-Specific Tools (.NET, JVM)](#8-strace--runtime-specific-tools-net-jvm)

**Part 3 — Troubleshooting**
9. [A Troubleshooting Framework](#9-a-troubleshooting-framework)
10. [Real Scenarios (Symptom → Diagnosis → Fix)](#10-real-scenarios-symptom--diagnosis--fix)

11. [Interview Q&A](#11-interview-qa)
12. [Cheat Sheet](#12-cheat-sheet)

---

# Part 1 — Methodology

## 1. Performance Mindset

**What it is:** Habits that separate methodical diagnosis from guessing.

| Principle | Meaning |
|---|---|
| **Start from the symptom the user feels** | Latency, errors, throughput, not "CPU is 80%" |
| **Latency is the truth** | Utilization averages hide queuing; percentiles (p99) reveal it |
| **Saturation beats utilization** | Queues (run queue, accept queue, disk queue, thread pool queue) predict latency |
| **Averages lie** | A 1-minute 40% CPU average can hide 100 ms bursts of throttling |
| **Change one thing at a time** | And measure before and after |
| **Rule out the cheap explanations first** | Recent deploy? Config change? Traffic spike? Dependency incident? |
| **Anti-methods to avoid** | "Streetlight" (only using tools you know), random tuning, blaming the network or the database without evidence |

**Queueing intuition (why latency explodes near 100%):**
```
Response time
   ▲
   │                                             │
   │                                            ╱
   │                                          ╱
   │                                       ╱
   │                                 _ ─ ─
   │                      _ _ ─ ─ ─
   │ _ _ _ _ _ _ _ _ ─ ─
   └────────────────────────────────────────────────► Utilization
   0%                  50%           80%      95% 100%
Waiting time grows roughly as  U / (1 − U):  50% → 1×, 80% → 4×, 90% → 9×, 95% → 19×
→ keep latency-sensitive resources well below saturation (headroom), see capacity-planning notes.
```

---

## 2. The USE Method (Resources)

**What it is:** For **every resource**, check **U**tilization, **S**aturation and **E**rrors. Created by Brendan Gregg, it quickly finds the bottleneck resource.

```
For each resource ──►  Utilization: how busy is it?      (% time busy, % capacity used)
                       Saturation:  is work queuing?      (queue length, wait time)
                       Errors:      is it failing?        (error counts)
```

| Resource | Utilization | Saturation | Errors |
|---|---|---|---|
| **CPU** | `mpstat -P ALL` (%usr + %sys per core) | `vmstat` `r` > cores; PSI `cpu`; **cgroup throttling** | Rare (MCE in `dmesg`) |
| **Memory** | `free` (used vs available) | Swapping (`vmstat` si/so), major faults, PSI `memory`, reclaim | OOM kills (`dmesg`), allocation failures |
| **Disk** | `iostat -x` (%util for HDDs; vs provisioned caps for cloud) | `aqu-sz`, `await` rising, PSI `io` | `dmesg` I/O errors, SMART |
| **Network** | `sar -n DEV` (rx/tx vs link/instance cap) | Drops, `ss` Recv-Q/Send-Q, retransmits, accept queue overflows | `ip -s link`, `ethtool -S` errors |
| **File descriptors** | `/proc/sys/fs/file-nr`, `ls /proc/<pid>/fd \| wc -l` | — | `EMFILE` "Too many open files" |
| **Ephemeral ports / conntrack** | `ss -s`, `conntrack -C` | Near limits | Connect failures, "table full" in `dmesg` |
| **Thread / connection pools** (software resources) | Active vs max | Queue length / wait time | Timeouts, rejections |

---

## 3. The RED Method (Services) & How They Fit Together

**RED** (for request-driven services): **R**ate (requests/s), **E**rrors (failed requests/s), **D**uration (latency distribution).

```
          RED says WHICH SERVICE hurts            USE says WHICH RESOURCE is the bottleneck
User ─► [Gateway] ─► [Patient API] ─► [DB]
          RED ok      RED: p99 ↑↑      RED ok
                           │
                           ▼ drill into its hosts/containers
                      USE: CPU throttled? memory pressure? disk await? pool saturated?
                           │
                           ▼ drill into the process
                      Profiling: which code path? (perf / flame graph / dotnet-trace)
```
**Drill-down analysis:** start at the top (service SLO, traces), narrow to a component, then a resource, then a code path. Distributed tracing finds the slow hop; Linux tools explain why that hop is slow.

---

# Part 2 — Tools

## 4. The 60-Second Checklist

The first ten commands to run on a misbehaving Linux host (adapted from Netflix's well-known checklist):

```bash
uptime                 # 1. load averages: rising or falling? (R + D tasks)
dmesg -T | tail        # 2. kernel errors: OOM kills, I/O errors, conntrack full, TCP drops
vmstat 1               # 3. r (run queue), b (blocked), si/so (swap), us/sy/wa/st
mpstat -P ALL 1        # 4. per-CPU balance: one hot core? high %soft (network)? %steal?
pidstat 1              # 5. which processes use CPU (rolling, not a snapshot like top)
iostat -xz 1           # 6. disk r/s, w/s, await, aqu-sz, %util
free -m                # 7. available memory, swap use
sar -n DEV 1           # 8. network throughput per interface vs limits
sar -n TCP,ETCP 1      # 9. new connections/s (active/passive), retransmits/s
top                    # 10. overall check; sort by %CPU / %MEM
```

**What each line answers:**
```
          ┌──────────────────────────────────────────────────────────────────┐
CPU       │ vmstat r > cores? mpstat one core 100%? %steal? cgroup throttling?│
Memory    │ free "available" low? vmstat si/so > 0? dmesg OOM?                │
Disk      │ iostat await ↑, aqu-sz ↑? vmstat wa ↑ / b ↑?                      │
Network   │ sar -n DEV near cap? retransmits ↑? dmesg drops?                  │
Errors    │ dmesg anything at all?                                            │
          └──────────────────────────────────────────────────────────────────┘
```
**Containers/Kubernetes equivalents:** `kubectl top pod/node`, `kubectl describe pod` (restarts, OOMKilled, events), cgroup files (`cpu.stat`, `memory.events`, `memory.current`), node metrics (Prometheus node exporter / cAdvisor).

---

## 5. Deeper Tools per Resource

| Resource | Tools | Look for |
|---|---|---|
| **CPU** | `pidstat -t 1` (per thread), `perf top`, `mpstat`, `/sys/fs/cgroup/cpu.stat`, `runqlat` (eBPF) | Hot threads, run-queue latency, throttling |
| **Memory** | `pidstat -r 1`, `smem` (PSS), `/proc/<pid>/smaps_rollup`, `vmstat` (si/so), `sar -B` (faults), `/proc/pressure/memory`, `memory.events` | Growth trend (leaks), major faults, reclaim, OOM counts |
| **Disk** | `iostat -x`, `pidstat -d 1` (I/O per process), `iotop`, `biolatency` / `biosnoop` (eBPF), `df -h`, `df -i`, `lsof +L1` | Which process does I/O, latency distribution, full disks/inodes |
| **Network** | `ss -tanp`, `ss -s`, `nstat -az`, `sar -n DEV,TCP,ETCP`, `ip -s link`, `ethtool -S`, `tcpretrans` (eBPF), `tcpdump` | Retransmits, drops, socket states, queue overflows |
| **Processes** | `ps -eo pid,stat,pcpu,pmem,nlwp,cmd --sort=-pcpu`, `/proc/<pid>/status`, `/proc/<pid>/limits`, `lsof -p <pid>` | D-state tasks, thread counts, FD counts vs limits |
| **System-wide** | `sar` (history: install sysstat), `atop`, `htop`, `glances` | What changed and when |

**Historical data matters:** `sar` keeps history (`sar -u -f /var/log/sa/saDD`), so you can see what happened *before* you logged in. Continuous metrics (Prometheus node exporter) do the same at fleet scale.

---

## 6. Profiling: perf, Flame Graphs & Off-CPU Analysis

**What it is:** Finding **which code** consumes CPU (on-CPU) or **why threads wait** (off-CPU).

**On-CPU profiling with perf:**
```bash
perf top                                   # live hottest functions system-wide
perf record -F 99 -a -g -- sleep 30        # sample all CPUs at 99 Hz with stacks for 30 s
perf report                                # browse
# Flame graph (Brendan Gregg's FlameGraph scripts)
perf script | stackcollapse-perf.pl | flamegraph.pl > cpu.svg
```

**Reading a flame graph:**
```
         ┌──────────────┐
         │ JsonSerialize│ ← widest box at the TOP of a tower = where CPU time is actually spent
     ┌───┴──────────────┴──┐ ┌───────┐
     │ GetPatientHandler   │ │ Regex │
 ┌───┴─────────────────────┴─┴───────┴──────┐
 │ Kestrel request pipeline                 │
 ├──────────────────────────────────────────┤
 │ thread start                             │  ← bottom = entry points
 └──────────────────────────────────────────┘
 x-axis = share of samples (NOT time order) · y-axis = stack depth · look for wide plateaus
```

**Off-CPU analysis:** if latency is high but CPU is low, threads are **waiting** (locks, I/O, network, sleeps, thread-pool starvation). Tools: `offcputime` (eBPF), thread dumps, `dotnet-stack`, async profilers. Off-CPU flame graphs show where threads block.

**Managed runtimes need symbols:** JIT-compiled code shows as hex addresses unless enabled: .NET `DOTNET_PerfMapEnabled=1`; JVM `perf-map-agent` or **async-profiler** (preferred for Java).

**Continuous profiling:** always-on, low-overhead fleet profiling (Pyroscope/Grafana, Parca, Datadog, cloud profilers) lets you compare flame graphs before and after a deploy.

---

## 7. eBPF Tracing Tools

**What it is:** Safe, low-overhead kernel tracing (see networking notes §37). The BCC tools and **bpftrace** answer questions that counters can't.

```
Question                                      Tool (BCC / bpftrace)
──────────────────────────────────────────────────────────────────────
Which new processes are being started?        execsnoop
Which files are opened (and failing)?         opensnoop
How long do tasks wait in the run queue?      runqlat
Disk I/O latency distribution / per I/O?      biolatency / biosnoop
Which file system ops are slow?               ext4slower / xfsslower
Which TCP connections open/close/retransmit?  tcpconnect / tcpaccept / tcplife / tcpretrans
Where do threads block (off-CPU)?             offcputime
Page cache hit ratio?                         cachestat
DNS lookup latency?                           gethostlatency
Who's being OOM-killed, and why?              oomkill
```

```bash
# bpftrace one-liners
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
bpftrace -e 'kprobe:vfs_read { @bytes[comm] = sum(arg2); }'          # bytes requested by process
```
**In Kubernetes:** run tools from a privileged debug Pod on the node (`kubectl debug node/<node> -it --image=…`), or use eBPF-based platforms (Cilium Hubble, Pixie, Inspektor Gadget).

---

## 8. strace & Runtime-Specific Tools (.NET, JVM)

**strace** shows a process's system calls: great for "what is it waiting on?"
```bash
strace -f -tt -T -p <pid>                  # follow threads, timestamps, time spent in each syscall
strace -c -f -p <pid>                      # summary: which syscalls, how often, how long
strace -f -e trace=network,openat -p <pid> # only network and file opens
```
⚠️ strace uses ptrace and can slow the target **heavily** (sometimes 10×+). In production, prefer eBPF tools, or strace briefly.

**.NET diagnostics (work on Linux and in containers):**
| Tool | Use |
|---|---|
| `dotnet-counters monitor -p <pid>` | Live CPU, GC, heap, thread pool queue length, exceptions, request rate |
| `dotnet-trace collect -p <pid>` | CPU sampling and events → speedscope/PerfView |
| `dotnet-dump collect` / `analyze` | Heap and thread analysis for leaks and deadlocks |
| `dotnet-gcdump` | Lightweight managed heap snapshot |
| `dotnet-stack report -p <pid>` | Current managed stacks (hangs) |
| Thread pool starvation signal | `ThreadPool Queue Length` rising + `Thread Count` growing slowly → sync-over-async/blocking calls |

**JVM:** `jcmd <pid> Thread.print` (thread dump), `jcmd GC.heap_info`, JFR (Java Flight Recorder), async-profiler, `jstat -gcutil`.

---

# Part 3 — Troubleshooting

## 9. A Troubleshooting Framework

```
1. DEFINE      What exactly is wrong? Who's affected? Since when? (SLO, error budget, user impact)
      │
2. MITIGATE    Stop the bleeding first: roll back, fail over, shed load, scale out
      │        (restore service before root-causing)
      ▼
3. CORRELATE   What changed? Deploys, config, traffic, dependencies, infra events, time-of-day patterns
      │
4. LOCATE      RED across services + traces → which component? Which hosts/Pods (all or some)?
      │
5. RESOURCE    USE on that component's hosts/containers → which resource saturates or errors?
      │
6. CODE PATH   Profiling / tracing / dumps → which code, query or call?
      │
7. FIX & PROVE Change one thing, verify with the same metric that showed the problem
      │
8. LEARN       Blameless postmortem: detection gap? alert? runbook? guardrail (limit, test, policy)?
```
**"Some" vs "all" is a powerful split:** if only some Pods/nodes misbehave, suspect the node (noisy neighbor, bad disk, kernel), the zone, or data skew (hot key). If all of them do, suspect a deploy, config, dependency or traffic change.

---

## 10. Real Scenarios (Symptom → Diagnosis → Fix)

### Scenario 1 — p99 latency doubled after moving to Kubernetes; CPU looks low
```
Symptom:   p99 2× worse, average CPU ~40% of limit
Check:     cat /sys/fs/cgroup/cpu.stat → nr_throttled / nr_periods high
           container_cpu_cfs_throttled_periods_total rising with traffic
Diagnosis: CFS quota throttling — many threads (Server GC, thread pool) burn the quota in bursts
Fix:       raise/remove CPU limit (keep accurate requests), or cap parallelism (GC heaps, worker count)
```

### Scenario 2 — Pods restart with exit code 137, no error in app logs
```
Check:     kubectl describe pod → Last State: OOMKilled, Exit Code 137
           memory.events oom_kill > 0; working set trend climbing to the limit
Diagnosis: heap + native memory > container limit (heap % too high, Server GC per-core heaps,
           unbounded caches, large buffers)
Fix:       set GC heap limit % with headroom; Workstation GC / fewer heaps for small Pods;
           bound caches; raise limit based on measured working set; dotnet-gcdump if growing (leak)
```

### Scenario 3 — "Disk full" alerts, but `du` shows plenty of space
```
Check:     df -h → 100%; du -xsh / → much smaller
           lsof +L1 → app.log (deleted) still held open by PID 4211, 38 GB
Diagnosis: log file deleted (or rotated without reopen) while a process still writes to it
Fix:       restart/reload the process (or truncate via /proc/4211/fd/<n>);
           logrotate with copytruncate or a reopen signal; ship logs to stdout/collector
Variant:   df -i → 100% inodes → millions of tiny files (temp/session/cache files)
```

### Scenario 4 — Load average 60 on 16 cores, CPU mostly idle
```
Check:     vmstat 1 → b column high, wa high;  ps -eo stat,pid,cmd | grep '^D'
           iostat -x → huge await on the NFS/EBS device; dmesg → "nfs: server not responding"
Diagnosis: tasks stuck in uninterruptible I/O (D state) on slow or hung storage
Fix:       fix storage path (NFS server, disk throughput cap/burst credits); move hot paths off
           network file systems; timeouts where safe
```

### Scenario 5 — "Too many open files" under peak traffic
```
Check:     cat /proc/<pid>/limits → Max open files 1024
           ls /proc/<pid>/fd | wc -l → near 1024; ss -tan state close-wait | wc -l → large?
Diagnosis: (a) limit too low for a connection-heavy service, or (b) FD leak (sockets in CLOSE_WAIT,
           unclosed files/HttpResponseMessages)
Fix:       (a) raise nofile (systemd LimitNOFILE / container runtime); (b) fix the leak (dispose),
           alert on FD count / CLOSE_WAIT growth
```

### Scenario 6 — Kafka consumers lag after a co-located batch job starts
```
Check:     cachestat / free → page cache hit ratio drops; iostat → read IOPS spike on broker disks
Diagnosis: batch job evicts Kafka's hot data from the page cache → consumers now read from disk
Fix:       isolate brokers (dedicated nodes), size RAM for the hot window, limit the batch job's
           I/O (io.max / separate disks), monitor consumer lag + disk reads together
```

### Scenario 7 — Intermittent 1–3 second connect delays to a busy service
```
Check:     nstat -az | grep -i listen → TcpExtListenOverflows / ListenDrops increasing
           ss -ltn → Recv-Q (accept queue) near Send-Q (backlog)
Diagnosis: accept queue overflows during bursts → SYN/ACK retried after 1 s, 3 s
Fix:       raise somaxconn + app backlog, more accept threads/instances, SO_REUSEPORT,
           avoid blocking in the accept loop (see networking notes §33)
```

### Scenario 8 — Containers take exactly 30 s to stop; in-flight requests fail during deploys
```
Check:     exit code 137 after termination; app logs show no shutdown messages
           Dockerfile: ENTRYPOINT dotnet App.dll  (shell form) or a wrapper script without exec
Diagnosis: SIGTERM never reaches the app (PID 1 is /bin/sh) → SIGKILL at grace period
Fix:       exec-form ENTRYPOINT / exec "$@" / tini; handle SIGTERM; preStop delay for endpoint removal
```

### Scenario 9 — Random latency spikes on some VMs only
```
Check:     mpstat → %steal 10–30% on affected VMs; instance type = burstable; CPU credits exhausted
Diagnosis: noisy neighbors / burstable credit exhaustion
Fix:       fixed-performance instance types for steady load, monitor credits/steal, spread replicas
```

### Scenario 10 — Throughput is fine but sys CPU is very high
```
Check:     mpstat → %sys 50%+; strace -c (briefly) → millions of tiny read/write/futex calls;
           perf top → kernel functions (locks, copy_user, tcp_sendmsg)
Diagnosis: chatty I/O (unbuffered small writes, per-message flush), lock contention, or
           excessive context switching from too many threads
Fix:       buffer/batch I/O, fewer threads (async I/O), reduce lock contention, use batching APIs
```

---

## 11. Interview Q&A

**Q1. How do you approach a "the service is slow" incident on Linux?**
Mitigate first if users are hurting. Then use RED and traces to find the slow component, the 60-second checklist and USE on its hosts/containers to find the saturated resource, and profiling or tracing to find the code path. Fix one thing and verify with the same metric.

**Q2. What's the USE method?**
For every resource (CPU, memory, disk, network, FDs, pools), check utilization, saturation (queues) and errors. Saturation and errors usually point at the bottleneck faster than utilization.

**Q3. Latency is high but CPU is low. Where do you look?**
Off-CPU time: threads waiting on locks, I/O, network, thread-pool starvation or CPU throttling. Use off-CPU profiling, thread dumps, `dotnet-counters` (thread pool queue), cgroup `cpu.stat`, `iostat`, and network retransmits.

**Q4. How do you read a flame graph?**
Each box is a function. Width is its share of samples; the y-axis is stack depth; the x-axis is not time. Look for the widest boxes near the top of each tower: that's where CPU is actually spent.

**Q5. Why prefer eBPF tools over strace in production?**
strace stops the process on every syscall and can slow it 10× or more. eBPF runs safely in the kernel with low overhead and can aggregate in-kernel (histograms), so it's practical on live systems.

**Q6. Why does latency explode as utilization approaches 100%?**
Queueing: waiting time grows roughly as U/(1−U), so going from 80% to 95% busy multiplies waiting time about 5×. Latency-sensitive services need headroom, and saturation metrics predict trouble before utilization reaches 100%.

**Q7. What's your first move if only some Pods are slow?**
Compare the slow and healthy ones: which nodes, zones, kernel versions, data or tenants? Look for node-level issues (steal time, disk, noisy neighbors, throttling) or data skew (hot keys), rather than code bugs.

---

## 12. Cheat Sheet

```
MINDSET     start from user symptom (latency/errors); saturation > utilization; percentiles not averages;
            mitigate first; change one thing; queueing: wait ∝ U/(1−U)
USE         every resource: Utilization · Saturation (queues) · Errors   (CPU, mem, disk, net, FDs, ports, pools)
RED         every service: Rate · Errors · Duration → find the component, then USE on it, then profile
60 SECONDS  uptime · dmesg -T | tail · vmstat 1 · mpstat -P ALL 1 · pidstat 1 · iostat -xz 1 · free -m ·
            sar -n DEV 1 · sar -n TCP,ETCP 1 · top
CONTAINERS  kubectl top/describe; cgroup cpu.stat (throttling), memory.events (oom_kill), memory.current; PSI
PROFILE     perf record -F 99 -a -g → flame graph (wide top boxes); off-CPU for waiting; continuous profiling
eBPF        execsnoop opensnoop runqlat biolatency biosnoop tcpretrans tcplife offcputime cachestat oomkill; bpftrace
STRACE      -c summary / -f -T timings; heavy overhead → brief use only
.NET        dotnet-counters (GC, thread pool queue), dotnet-trace, dotnet-dump, dotnet-gcdump, dotnet-stack
JVM         jcmd Thread.print, JFR, async-profiler, jstat
FRAMEWORK   define → mitigate → correlate changes → locate (RED/traces) → resource (USE) → code → fix & prove → learn
SCENARIOS   throttling p99 · OOMKilled 137 · deleted open files / inodes · D-state load · EMFILE/CLOSE_WAIT ·
            page cache eviction · accept queue overflow · PID 1 SIGTERM · steal time · high sys CPU (chatty I/O)
```
