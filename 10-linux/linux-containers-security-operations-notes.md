# Linux Containers, Security & Operations — System Design Notes

> Goal: understand containers from first principles (they're just Linux processes), harden Linux hosts and workloads, and run services reliably with systemd, logging and everyday shell tooling.
>
> Progression: **Containers from first principles → Namespaces → cgroups v2 → Images & overlay file systems → Capabilities, seccomp & LSMs → Isolation levels (container vs VM vs sandbox) → Linux security fundamentals → Host hardening → systemd → Logs & journald → Shell for operations → Interview Q&A → Cheat sheet**
>
> Related notes in this folder: `linux-os-fundamentals-notes.md`, `linux-performance-troubleshooting-notes.md`, `networking-system-design-notes.md` (Part 10 covers network namespaces, veth and netfilter); `10-k8s/k8s.md`.

---

## Table of Contents

**Part 1 — Containers from First Principles**
1. [What a Container Really Is](#1-what-a-container-really-is)
2. [Namespaces — What a Process Can See](#2-namespaces--what-a-process-can-see)
3. [cgroups v2 — What a Process Can Use](#3-cgroups-v2--what-a-process-can-use)
4. [Images & Overlay File Systems](#4-images--overlay-file-systems)
5. [Capabilities, seccomp, AppArmor & SELinux](#5-capabilities-seccomp-apparmor--selinux)
6. [Isolation Levels: Containers vs VMs vs Sandboxes](#6-isolation-levels-containers-vs-vms-vs-sandboxes)

**Part 2 — Linux Security**
7. [Users, Groups & Permissions](#7-users-groups--permissions)
8. [Host Hardening Checklist](#8-host-hardening-checklist)

**Part 3 — Operations**
9. [systemd — Running Services](#9-systemd--running-services)
10. [Logs: journald, logrotate & Shipping](#10-logs-journald-logrotate--shipping)
11. [Shell Toolkit for Operations](#11-shell-toolkit-for-operations)

12. [Interview Q&A](#12-interview-qa)
13. [Cheat Sheet](#13-cheat-sheet)

---

# Part 1 — Containers from First Principles

## 1. What a Container Really Is

**What it is:** A container is **an ordinary Linux process** started with:
- **namespaces** → limit what it can **see**,
- **cgroups** → limit what it can **use**,
- a **root file system** from an image (overlay layers),
- **security filters** → limit what it can **do** (capabilities, seccomp, AppArmor/SELinux).

There is no "container" object in the kernel. Docker, containerd and CRI-O just combine these features.

**How it works:**
```
        ┌───────────── one Linux kernel (shared by all containers) ─────────────┐
        │                                                                       │
        │   Container A = process tree          Container B = process tree      │
        │   ┌─────────────────────────────┐     ┌─────────────────────────────┐ │
 SEE ──►│   │ namespaces: pid net mnt uts │     │ namespaces: pid net mnt uts │ │
 USE ──►│   │ cgroup: cpu.max memory.max  │     │ cgroup: cpu.max memory.max  │ │
 DO ───►│   │ caps, seccomp, AppArmor     │     │ caps, seccomp, SELinux      │ │
 FILES ►│   │ rootfs: overlay of image    │     │ rootfs: overlay of image    │ │
        │   └─────────────────────────────┘     └─────────────────────────────┘ │
        └───────────────────────────────────────────────────────────────────────┘

Kubernetes → kubelet → CRI → containerd/CRI-O → runc (OCI runtime) → clone() + namespaces + cgroups + exec
```

**See it from the host:**
```bash
docker run -d --name web nginx
ps -ef | grep nginx                 # the container's processes are normal host processes
PID=$(docker inspect -f '{{.State.Pid}}' web)
ls -l /proc/$PID/ns                 # its namespaces
cat /proc/$PID/cgroup               # its cgroup
sudo nsenter -t $PID -n ip addr     # run a host tool inside its network namespace
```

**Interview angle:** "A container is a process with namespaces, cgroups and a layered root file system, sharing the host kernel." The kernel-sharing part explains both the speed and the security trade-offs.

---

## 2. Namespaces — What a Process Can See

**What it is:** Namespaces give a process its own isolated view of a global resource.

| Namespace | Isolates | Effect inside a container |
|---|---|---|
| **pid** | Process IDs | App sees itself as PID 1; can't see host processes |
| **net** | Interfaces, IPs, routes, ports, iptables | Own IP, own port 80 (see networking notes §36) |
| **mnt** | Mount points | Own root file system and mounts |
| **uts** | Hostname | Own hostname (Pod name) |
| **ipc** | Shared memory, semaphores | Isolated IPC |
| **user** | User/group IDs | Root in the container can map to an **unprivileged** user on the host |
| **cgroup** | cgroup view | Sees only its own cgroup tree |
| time | Some clocks | Rarely used |

**Build one by hand:**
```bash
# New PID, mount, UTS and network namespaces with a fresh /proc
sudo unshare --pid --fork --mount-proc --uts --net bash
hostname sandbox && hostname        # changes only inside
ps aux                              # only bash and ps visible, bash is PID 1
ip addr                             # only a loopback interface, and it's down
```

**Kubernetes Pod:** containers in a Pod **share** net, ipc and uts namespaces (via the pause container) and can optionally share pid (`shareProcessNamespace: true`). Each container keeps its own mnt namespace.

```
Pod
├── pause container  ── holds net / ipc / uts namespaces
├── app container    ── joins them (same IP, localhost)
└── sidecar          ── joins them
```

---

## 3. cgroups v2 — What a Process Can Use

**What it is:** **Control groups** organize processes into a hierarchy and apply resource limits, priorities and accounting. cgroups v2 (one unified hierarchy) is the default on modern distributions and Kubernetes nodes.

**How it works:**
```
/sys/fs/cgroup/                                  (unified hierarchy)
└── kubepods.slice/
    ├── kubepods-burstable.slice/
    │   └── kubepods-burstable-pod<uid>.slice/
    │       └── cri-containerd-<id>.scope/       ← one container
    │            cpu.weight     = 20             ← from requests.cpu (relative share)
    │            cpu.max        = 100000 100000  ← from limits.cpu (quota period)
    │            memory.max     = 536870912      ← from limits.memory (hard limit → OOM kill)
    │            memory.high                     ← soft limit (throttle + reclaim)
    │            pids.max       = 4096           ← fork-bomb protection
    │            io.max                          ← disk IOPS/bandwidth limits
    │            memory.current, cpu.stat, memory.events, io.stat   ← accounting
    └── kubepods-besteffort.slice/ …
```

| Controller | Key files | Notes |
|---|---|---|
| cpu | `cpu.weight`, `cpu.max`, `cpu.stat` | Throttling counters in `cpu.stat` (see OS notes §10) |
| memory | `memory.max`, `memory.high`, `memory.current`, `memory.events` | `memory.events` shows `oom_kill` counts |
| io | `io.max`, `io.weight`, `io.stat` | Per-device limits |
| pids | `pids.max`, `pids.current` | Prevents fork bombs and thread leaks from taking the node down |
| cpuset | `cpuset.cpus`, `cpuset.mems` | Pinning to cores/NUMA nodes |

**Try it with systemd:**
```bash
# Run a command in a transient cgroup with limits
sudo systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% -p TasksMax=100 stress-ng --vm 1 --vm-bytes 300M
systemd-cgtop                      # live per-cgroup CPU/memory/IO usage
```

**PSI (Pressure Stall Information):** `/proc/pressure/{cpu,memory,io}` and per-cgroup `*.pressure` files show the **% of time tasks were stalled** waiting for a resource. This is a direct saturation signal used by modern autoscaling and OOM tools (systemd-oomd).

**Interview angle:** Map Kubernetes requests/limits to cgroup files: requests → weight, CPU limit → quota (throttling), memory limit → max (OOM kill).

---

## 4. Images & Overlay File Systems

**What it is:** A container image is a stack of **read-only layers** plus metadata (OCI format). At runtime, **OverlayFS** merges the layers with a thin writable layer.

**How it works:**
```
                     Container's view: /  (merged)
                                 ▲
        ┌────────────────────────┴───────────────────────┐
        │ upperdir (writable, per container)             │ ← writes go here (copy-on-write);
        ├────────────────────────────────────────────────┤   deleted when the container is removed
        │ layer 3: COPY app.dll            (read-only)   │
        │ layer 2: RUN apt-get install …   (read-only)   │ ← shared by every container using this
        │ layer 1: base image              (read-only)   │   image (saves disk + page cache)
        └────────────────────────────────────────────────┘
Modify a file from a lower layer → whole file copied up to upperdir first (copy-up)
Delete a file → "whiteout" marker in upperdir (the file still takes space in the image!)
```

| Practice | Why |
|---|---|
| Multi-stage builds (SDK stage → runtime/distroless stage) | Small images, no compilers in production |
| Order layers from least to most frequently changed | Better build cache reuse |
| Don't `rm` secrets in a later layer | They remain in the earlier layer → use build secrets |
| Minimal bases (distroless, chiseled .NET images, Alpine with care) | Fewer CVEs, smaller attack surface |
| **Read-only root file system** + `emptyDir` for `/tmp` | Immutability, tamper resistance |
| Write data to volumes, not the writable layer | Overlay writes are slower and ephemeral |
| Pin by digest (`image@sha256:…`), scan, sign (cosign) | Reproducibility and supply-chain security |

---

## 5. Capabilities, seccomp, AppArmor & SELinux

**What it is:** Layers that restrict what a (possibly root) process may do.

```
System call from container process
   │
   ▼
seccomp filter ─────── syscall not allowed? → EPERM / kill          (which SYSCALLS)
   │
   ▼
Capabilities check ─── privileged op without the capability? → EPERM   (which ROOT POWERS)
   │
   ▼
LSM: AppArmor / SELinux ── path/label policy denies? → EACCES       (which FILES/RESOURCES)
   │
   ▼
Normal permissions (UID/GID, rwx)
```

**Capabilities** split root's power into ~40 pieces:
| Capability | Allows | Guidance |
|---|---|---|
| `CAP_NET_BIND_SERVICE` | Bind ports < 1024 | Only if needed (or just listen on 8080) |
| `CAP_NET_ADMIN` | Configure interfaces, iptables | CNI/mesh init containers only |
| `CAP_SYS_PTRACE` | Debug other processes | Debug containers only |
| **`CAP_SYS_ADMIN`** | Mounts, namespaces, much more ("the new root") | **Avoid**: close to full root |
| Best practice | `capabilities: { drop: ["ALL"] }` and add back only what's needed | |

**seccomp:** a syscall allow-list. `RuntimeDefault` blocks dozens of dangerous syscalls (e.g., `kexec_load`, `mount` without caps) with no app impact. Make it the default for all Pods.

**AppArmor (Ubuntu/Debian) vs SELinux (RHEL/Fedora):** Mandatory Access Control. Policies confine processes even if they run as root. SELinux labels files and processes (`container_t`) so a container can't touch host files even through a mount mistake. Keep them **enforcing**, not disabled.

**`privileged: true`** disables almost all of this. Treat it as "root on the node" and allow it only for vetted system components.

---

## 6. Isolation Levels: Containers vs VMs vs Sandboxes

```
Weaker isolation, lower overhead ─────────────────────────────► Stronger isolation, more overhead

Process      Container          Sandboxed container      MicroVM               Full VM
             (shared kernel)    (gVisor: user-space       (Firecracker,         (own kernel,
                                 kernel intercepts         Kata Containers:      hypervisor)
                                 syscalls)                 tiny VM per Pod)
```

| | Containers | gVisor | Kata / Firecracker | VMs |
|---|---|---|---|---|
| Kernel | **Shared** host kernel | User-space kernel | Own guest kernel | Own kernel |
| Escape risk | Kernel bug = possible host escape | Much smaller kernel surface | Hypervisor boundary | Hypervisor boundary |
| Startup | ms | ms | ~100 ms | Seconds–minutes |
| Overhead | Lowest | Syscall-heavy workloads slower | Low–medium | Highest |
| Use for | Trusted workloads, same tenant | Untrusted code, multi-tenant | Serverless (AWS Lambda/Fargate use Firecracker), untrusted tenants | Strong tenant/OS separation |

**Design rule:** for **multi-tenant** platforms running untrusted code (AI agent sandboxes, customer scripts, CI for external contributors), don't rely on plain containers. Use sandboxed runtimes (Kubernetes `RuntimeClass`), microVMs, or separate nodes/clusters per tenant.

---

# Part 2 — Linux Security

## 7. Users, Groups & Permissions

**How it works:**
```
-rwxr-x---  1  appuser  appgroup  4096  app.sh
│└┬┘└┬┘└┬┘     owner     group
│ │  │  └── others: ---  (nothing)
│ │  └───── group:  r-x  (read, execute)
│ └──────── owner:  rwx  (read, write, execute)
└────────── type: - file, d directory, l symlink

Octal: r=4 w=2 x=1 → rwxr-x--- = 750
Directories: r = list names, w = create/delete entries, x = enter/traverse
```

| Concept | Detail | Security note |
|---|---|---|
| UID 0 | root bypasses permission checks | Run services as dedicated non-root users |
| `umask` | Default permission mask for new files (e.g., 027) | Avoid world-readable secrets |
| **setuid/setgid** bits | Program runs with the file owner's privileges (`passwd`) | Audit them: `find / -perm -4000` |
| Sticky bit (`/tmp`) | Only the owner can delete their files | — |
| ACLs | Fine-grained extra permissions (`setfacl`, `getfacl`) | — |
| `sudo` | Controlled privilege escalation via `/etc/sudoers` | Least privilege; log usage; no `NOPASSWD: ALL` |
| Service accounts | `useradd --system --no-create-home --shell /usr/sbin/nologin svc-api` | No interactive login |

**Secrets on Linux:**
- Environment variables are readable from `/proc/<pid>/environ` by the same user or root, and they leak into crash dumps and child processes. Prefer files with `0400` permissions or a secrets agent.
- Keep secrets out of command-line arguments; anyone can see them in `ps`.

---

## 8. Host Hardening Checklist

| Area | Practice |
|---|---|
| Access | SSH keys only (`PasswordAuthentication no`, `PermitRootLogin no`), MFA via identity-aware access; prefer **bastion-less** access (SSM Session Manager, Azure Bastion, Teleport) |
| Least privilege | Dedicated users per service; minimal sudo; no shared accounts |
| Patching | Automated security updates; **immutable infrastructure**: rebuild images, don't patch servers by hand; kernel live patching where needed |
| Attack surface | Minimal OS images (container-optimized OS, Bottlerocket, Azure Linux, Flatcar); remove unused packages and services (`ss -tlnp` to see listeners) |
| Mandatory access control | SELinux/AppArmor enforcing |
| Firewall | Host firewall (nftables) default deny inbound + cloud security groups |
| Kernel settings | `kernel.kptr_restrict`, `kernel.dmesg_restrict`, `net.ipv4.conf.all.rp_filter`, disable unused modules |
| Audit | `auditd` rules for sensitive files/commands; ship logs off-host (attackers delete local logs) |
| Integrity | File integrity monitoring (AIDE, Wazuh), secure/measured boot where available |
| Runtime detection | Falco/Tetragon (eBPF) for unexpected shells, privilege escalation, outbound connections |
| Benchmarks | CIS Benchmarks for the OS and Kubernetes (kube-bench) |
| Secrets & data | Encrypted disks, no secrets in images, env vars or shell history |

---

# Part 3 — Operations

## 9. systemd — Running Services

**What it is:** systemd is PID 1 on most Linux distributions. It starts services in dependency order, restarts them, applies resource limits (via cgroups) and collects logs.

**How it works:**
```
Boot ─► firmware ─► bootloader ─► kernel ─► systemd (PID 1)
                                               │
                              default.target (multi-user.target)
                                ├── network-online.target
                                ├── containerd.service
                                ├── kubelet.service   (Wants/After containerd)
                                └── patient-api.service
Each service runs in its own cgroup: /sys/fs/cgroup/system.slice/patient-api.service/
```

**A production-grade unit file:**
```ini
# /etc/systemd/system/patient-api.service
[Unit]
Description=Patient API
Wants=network-online.target
After=network-online.target

[Service]
Type=notify                         # app signals readiness (sd_notify; .NET: UseSystemd())
User=svc-api
Group=svc-api
WorkingDirectory=/opt/patient-api
ExecStart=/usr/bin/dotnet /opt/patient-api/PatientApi.dll
EnvironmentFile=/etc/patient-api/env      # mode 0400, owned by root
Restart=on-failure
RestartSec=5
TimeoutStopSec=30                   # SIGTERM, then SIGKILL after 30 s

# Resource limits (cgroups + rlimits)
LimitNOFILE=1048576
MemoryMax=2G
CPUQuota=200%
TasksMax=4096

# Hardening (sandboxing)
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/patient-api
CapabilityBoundingSet=
AmbientCapabilities=

[Install]
WantedBy=multi-user.target
```
`systemd-analyze security patient-api` scores how well a unit is sandboxed.

**Everyday commands:**
```bash
sudo systemctl daemon-reload                 # after editing unit files
sudo systemctl enable --now patient-api      # start now + at boot
systemctl status patient-api                 # state, PID, cgroup, last log lines
sudo systemctl restart|stop|reload patient-api
systemctl list-units --failed
systemctl cat patient-api                    # effective unit incl. drop-ins
sudo systemctl edit patient-api              # create an override drop-in
systemd-analyze blame                        # slow boot units
systemctl list-timers                        # scheduled jobs (systemd timers replace cron)
```

---

## 10. Logs: journald, logrotate & Shipping

**How it works:**
```
App stdout/stderr ─┐
syslog() ──────────┼──► journald (binary, indexed, per unit) ──► journalctl
kernel (dmesg) ────┘          │
                              └──► forwarded to rsyslog / an agent ──► central logging
App writing files ─► /var/log/app/*.log ─► logrotate (rotate, compress, delete)
Containers ─► stdout ─► /var/log/containers/*.log (runtime rotates) ─► DaemonSet agent (OTel Collector / Fluent Bit)
```

```bash
journalctl -u patient-api -f                     # follow one service
journalctl -u patient-api --since "1 hour ago" -p err
journalctl -k -b                                 # kernel messages this boot (OOM kills, disk errors)
journalctl -b -1                                 # previous boot (after a crash/reboot)
journalctl --disk-usage ; sudo journalctl --vacuum-size=1G
```

```
# /etc/logrotate.d/patient-api
/var/log/patient-api/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate        # or postrotate: send SIGHUP/SIGUSR1 so the app reopens its file
}
```
**Design rules:** log to stdout in containers; cap local retention (`SystemMaxUse=` in journald.conf); ship logs off-host for durability and security; use structured (JSON) logs with trace IDs.

---

## 11. Shell Toolkit for Operations

**Text processing for incident response:**
```bash
# Top client IPs in an access log
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# Count HTTP status codes
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# Requests slower than 1 s (assuming last field = seconds)
awk '$NF > 1.0' access.log | wc -l

# Errors per minute from timestamps like 2026-12-17T08:10:42
grep -i error app.log | cut -c1-16 | uniq -c

# JSON logs: filter and project fields
jq -c 'select(.level=="Error") | {ts: .timestamp, msg: .message, trace: .traceId}' app.json

# Find large files/directories
du -xh /var | sort -h | tail -20
find / -xdev -type f -size +1G 2>/dev/null

# Run a command on many hosts, 10 in parallel
cat hosts.txt | xargs -P 10 -I{} ssh {} 'uptime'

# Watch something change
watch -n 2 'ss -s'
```

**Safe scripting habits:**
```bash
#!/usr/bin/env bash
set -euo pipefail          # exit on error, undefined vars, failed pipes
IFS=$'\n\t'
trap 'echo "failed at line $LINENO" >&2' ERR
```
Quote variables (`"$var"`), check scripts with `shellcheck`, and move anything over ~100 lines into a real language.

---

## 12. Interview Q&A

**Q1. What is a container, technically?**
A normal Linux process with namespaces (what it sees), cgroups (what it uses), an overlay root file system from an image, and security filters (capabilities, seccomp, LSM), all sharing the host kernel.

**Q2. How do Kubernetes requests and limits map to the kernel?**
CPU requests → `cpu.weight`; CPU limits → `cpu.max` quota (throttling); memory limits → `memory.max` (OOM kill); the Pod's QoS class sets OOM priority.

**Q3. Why is `privileged: true` dangerous?**
It grants all capabilities, disables seccomp/LSM confinement and gives access to host devices. It is effectively root on the node and can escape the container.

**Q4. Containers vs VMs for multi-tenant untrusted code?**
Containers share the kernel, so a kernel vulnerability can break isolation. Use sandboxed runtimes (gVisor), microVMs (Firecracker/Kata) or separate nodes and clusters for untrusted tenants.

**Q5. How would you harden a Linux host?**
Keys-only SSH or bastion-less access, least-privilege users and sudo, automated patching or immutable images, minimal OS, SELinux/AppArmor enforcing, host firewall, auditd plus off-host logs, runtime detection, CIS benchmarks.

**Q6. How do you make a service restart automatically and limit its resources without containers?**
A systemd unit with `Restart=on-failure`, `MemoryMax`, `CPUQuota`, `TasksMax`, `LimitNOFILE` and sandboxing options like `ProtectSystem` and `NoNewPrivileges`.

**Q7. Why shouldn't secrets go in environment variables or command arguments?**
Arguments are visible in `ps`. Environment variables are readable via `/proc/<pid>/environ`, inherited by child processes and often dumped in crash reports or debug pages. Prefer mounted files with tight permissions or a secrets agent.

---

## 13. Cheat Sheet

```
CONTAINER    = process + namespaces (see) + cgroups (use) + overlay rootfs (files) + caps/seccomp/LSM (do); shared kernel
NAMESPACES   pid net mnt uts ipc user cgroup time; Pod shares net/ipc/uts via pause; unshare / nsenter to experiment
CGROUPS v2   /sys/fs/cgroup; cpu.weight (requests) cpu.max (limits→throttle) memory.max (→OOM) memory.high pids.max io.max
             cpu.stat, memory.events, PSI (*.pressure) for saturation; systemd-run -p MemoryMax=…, systemd-cgtop
IMAGES       read-only layers + writable upper (copy-up, whiteouts); multi-stage, distroless, digest pinning, signing
SECURITY     drop ALL caps (avoid CAP_SYS_ADMIN), seccomp RuntimeDefault, AppArmor/SELinux enforcing, no privileged
ISOLATION    container < gVisor < Kata/Firecracker microVM < VM; untrusted multi-tenant code → sandbox/microVM
PERMISSIONS  rwx owner/group/other (750), umask, setuid audit, sudo least privilege, service users with nologin
SECRETS      not in env vars/args/images; files 0400 or secrets agent
HARDENING    SSH keys/bastion-less, patch via immutable images, minimal OS, firewall, auditd, off-host logs, Falco, CIS
SYSTEMD      unit files: Restart, TimeoutStopSec, LimitNOFILE, MemoryMax, CPUQuota, TasksMax, ProtectSystem, NoNewPrivileges
             systemctl status/enable --now/edit/cat; systemd-analyze blame/security; timers instead of cron
LOGS         journalctl -u <svc> -f / -k / -b -1; logrotate copytruncate or reopen signal; stdout in containers; ship off-host
SHELL        awk/sort/uniq -c/jq for incidents; du/find for disk; set -euo pipefail; shellcheck
```
