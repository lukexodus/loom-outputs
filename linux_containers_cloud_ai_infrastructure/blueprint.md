# Course Blueprint: Linux, Containers, Cloud & AI Infrastructure

- **Expertise Level:** `novice`
- **Learning Goal:** Containerize and operate production services on Linux (namespaces/cgroups, Dockerfiles, Kubernetes scheduling/networking, Terraform IaC, Prometheus observability) and design GPU-aware model-serving infrastructure with clear SLOs and failure recovery — unaided.
- **Assumed Prerequisites:** Everyday computer use: files, folders, installing software, Basic arithmetic including percentages and ratios, Rearranging a single equation, Reading short code snippets at audit level
- **Detected Pre-Training Gaps:** Shell commands and scripts written from a blank file, Linux files, users, permissions, file descriptors, and /proc, Processes, signals, and exit status, CPU time-slicing and virtual memory basics, IP addressing, ports, sockets, DNS, TCP, and HTTP, Minimal Python and a small HTTP service written unaided, YAML and JSON authoring, Units, rates, latency, and throughput, Partial failure, timeouts, retries, and idempotency, Running and inspecting a service on a Linux host

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: A Disposable Linux Lab and the Shell"]
    ch00_it02["ch00.it02: One Directory Tree, Users, and Permissions"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Processes, Signals, and Exit Status"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: File Descriptors, Pipes, and /proc"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Shell Scripts from a Blank File"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: What a Process Consumes: CPU and Memory"]
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Addresses, Routes, and Listening Sockets"]
    ch00_it04 --> ch00_it07
    ch00_it08["ch00.it08: Names and Requests: DNS, TCP, and HTTP"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Minimal Python from a Blank File"]
    ch00_it05 --> ch00_it09
    ch00_it10["ch00.it10: A Small HTTP Service You Write Yourself"]
    ch00_it08 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: YAML and JSON by Hand"]
    ch00_it09 --> ch00_it11
    ch00_it12["ch00.it12: Units, Rates, Latency, and Throughput"]
    ch00_it13["ch00.it13: Partial Failure, Timeouts, and Safe Retries"]
    ch00_it08 --> ch00_it13
    ch00_it10 --> ch00_it13
    ch00_it14["ch00.it14: Keeping a Service Running: systemd and the Journal"]
    ch00_it10 --> ch00_it14
    ch01_it01["ch01.it01: A Container Is a Process"]
    ch00_it03 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Your First Namespace: Hostnames with unshare"]
    ch01_it01 --> ch01_it02
    ch00_it02 --> ch01_it02
    ch01_it03["ch01.it03: Mount Namespaces"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Swapping the Root Filesystem"]
    ch01_it03 --> ch01_it04
    ch00_it05 --> ch01_it04
    ch01_it05["ch01.it05: PID Namespaces and PID 1"]
    ch01_it03 --> ch01_it05
    ch00_it03 --> ch01_it05
    ch01_it06["ch01.it06: Network Namespaces and veth Pairs"]
    ch01_it02 --> ch01_it06
    ch00_it07 --> ch01_it06
    ch01_it07["ch01.it07: Bridges, NAT, and Published Ports"]
    ch01_it06 --> ch01_it07
    ch00_it08 --> ch01_it07
    ch01_it08["ch01.it08: User Namespaces and UID Mapping"]
    ch01_it02 --> ch01_it08
    ch00_it02 --> ch01_it08
    ch01_it09["ch01.it09: cgroups v2: Grouping and Accounting"]
    ch01_it01 --> ch01_it09
    ch00_it05 --> ch01_it09
    ch00_it06 --> ch01_it09
    ch01_it10["ch01.it10: Memory Limits and OOM Kills"]
    ch01_it09 --> ch01_it10
    ch00_it12 --> ch01_it10
    ch01_it11["ch01.it11: CPU Weights, Quotas, and Throttling"]
    ch01_it09 --> ch01_it11
    ch00_it12 --> ch01_it11
    ch02_it01["ch02.it01: Capabilities and System Call Filters"]
    ch00_it01 --> ch02_it01
    ch01_it08 --> ch02_it01
    ch02_it02["ch02.it02: overlayfs: Layers and Copy-on-Write"]
    ch01_it03 --> ch02_it02
    ch00_it02 --> ch02_it02
    ch02_it03["ch02.it03: Build a Container by Hand"]
    ch00_it10 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch01_it05 --> ch02_it03
    ch01_it07 --> ch02_it03
    ch01_it10 --> ch02_it03
    ch01_it11 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: What docker run Actually Does"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Your First Dockerfile from Blank"]
    ch02_it04 --> ch02_it05
    ch00_it10 --> ch02_it05
    ch02_it06["ch02.it06: Build Cache and Multi-Stage Builds"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Signals and Graceful Shutdown"]
    ch02_it05 --> ch02_it07
    ch01_it05 --> ch02_it07
    ch02_it08["ch02.it08: Configuration, Volumes, and Container Networks"]
    ch02_it05 --> ch02_it08
    ch01_it07 --> ch02_it08
    ch02_it09["ch02.it09: Hardening a Production Image"]
    ch02_it01 --> ch02_it09
    ch02_it06 --> ch02_it09
    ch02_it07 --> ch02_it09
    ch03_it01["ch03.it01: Reconciliation: Write a Tiny Control Loop"]
    ch02_it04 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: Control Plane and Node Components"]
    ch03_it01 --> ch03_it02
    ch00_it08 --> ch03_it02
    ch03_it03["ch03.it03: Quorum: Why etcd Needs a Majority"]
    ch03_it02 --> ch03_it03
    ch00_it13 --> ch03_it03
    ch03_it04["ch03.it04: Pods, Deployments, and Labels"]
    ch03_it02 --> ch03_it04
    ch00_it11 --> ch03_it04
    ch03_it05["ch03.it05: Requests, Limits, and QoS Classes"]
    ch03_it04 --> ch03_it05
    ch01_it10 --> ch03_it05
    ch01_it11 --> ch03_it05
    ch03_it06["ch03.it06: How the Scheduler Picks a Node"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Steering Placement"]
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: The Pod Network Model"]
    ch03_it04 --> ch04_it01
    ch01_it07 --> ch04_it01
    ch04_it02["ch04.it02: Services and Cluster DNS"]
    ch04_it01 --> ch04_it02
    ch00_it08 --> ch04_it02
    ch04_it03["ch04.it03: Traffic from Outside: Load Balancers, Gateways, and TLS"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Network Policies"]
    ch04_it02 --> ch04_it04
    ch00_it11 --> ch04_it04
    ch04_it05["ch04.it05: Readiness, Liveness, and Startup Probes"]
    ch04_it02 --> ch04_it05
    ch00_it13 --> ch04_it05
    ch04_it06["ch04.it06: Rollouts, Rollbacks, and Graceful Termination"]
    ch04_it05 --> ch04_it06
    ch02_it07 --> ch04_it06
    ch04_it07["ch04.it07: Configuration, Secrets, and Permissions"]
    ch03_it04 --> ch04_it07
    ch02_it09 --> ch04_it07
    ch04_it08["ch04.it08: State: Persistent Volumes and StatefulSets"]
    ch03_it07 --> ch04_it08
    ch02_it08 --> ch04_it08
    ch04_it09["ch04.it09: Diagnosing a Broken Workload"]
    ch03_it06 --> ch04_it09
    ch04_it05 --> ch04_it09
    ch04_it07 --> ch04_it09
    ch04_it10["ch04.it10: Node Failure, Drains, and Disruption Budgets"]
    ch03_it07 --> ch04_it10
    ch04_it05 --> ch04_it10
    ch05_it01["ch05.it01: Cloud Building Blocks"]
    ch00_it07 --> ch05_it01
    ch00_it08 --> ch05_it01
    ch05_it02["ch05.it02: Cloud Identity and Access"]
    ch05_it01 --> ch05_it02
    ch04_it07 --> ch05_it02
    ch05_it03["ch05.it03: Declaring Infrastructure with Terraform"]
    ch05_it01 --> ch05_it03
    ch03_it01 --> ch05_it03
    ch00_it11 --> ch05_it03
    ch05_it04["ch05.it04: State, Drift, and Reading a Plan"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Shared State, Locking, and Secrets"]
    ch05_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Variables, Modules, and Environments"]
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Provisioning a Cluster with Node Pools"]
    ch05_it06 --> ch05_it07
    ch03_it07 --> ch05_it07
    ch06_it01["ch06.it01: Instrumenting Your Service"]
    ch00_it10 --> ch06_it01
    ch00_it12 --> ch06_it01
    ch02_it08 --> ch06_it01
    ch06_it02["ch06.it02: PromQL: Rates and Aggregation"]
    ch06_it01 --> ch06_it02
    ch00_it12 --> ch06_it02
    ch06_it03["ch06.it03: Percentiles and Histograms"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Observing a Cluster"]
    ch06_it02 --> ch06_it04
    ch03_it05 --> ch06_it04
    ch04_it02 --> ch06_it04
    ch06_it05["ch06.it05: Golden Signals, Logs, and Traces"]
    ch06_it03 --> ch06_it05
    ch04_it09 --> ch06_it05
    ch06_it06["ch06.it06: SLIs, SLOs, and Error Budgets"]
    ch06_it03 --> ch06_it06
    ch06_it07["ch06.it07: Alerting on Burn Rate"]
    ch06_it04 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Incident Response and Recovery"]
    ch04_it06 --> ch06_it08
    ch04_it09 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: What a GPU Is Good At"]
    ch00_it06 --> ch07_it01
    ch00_it12 --> ch07_it01
    ch07_it02["ch07.it02: Inside an Inference Request"]
    ch07_it01 --> ch07_it02
    ch00_it09 --> ch07_it02
    ch07_it03["ch07.it03: Fitting a Model in GPU Memory"]
    ch07_it02 --> ch07_it03
    ch00_it12 --> ch07_it03
    ch07_it04["ch07.it04: Batching, Latency, and Throughput"]
    ch07_it02 --> ch07_it04
    ch06_it03 --> ch07_it04
    ch07_it05["ch07.it05: Queues, Concurrency, and Capacity"]
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch00_it13 --> ch07_it05
    ch07_it06["ch07.it06: GPUs in Containers and Kubernetes"]
    ch07_it01 --> ch07_it06
    ch02_it04 --> ch07_it06
    ch03_it07 --> ch07_it06
    ch07_it07["ch07.it07: Packaging a Model Server and Its Cold Start"]
    ch02_it09 --> ch07_it07
    ch04_it05 --> ch07_it07
    ch04_it08 --> ch07_it07
    ch07_it03 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: SLOs for Model Serving"]
    ch06_it06 --> ch08_it01
    ch07_it04 --> ch08_it01
    ch08_it02["ch08.it02: Telemetry for GPU Serving"]
    ch06_it04 --> ch08_it02
    ch07_it05 --> ch08_it02
    ch07_it06 --> ch08_it02
    ch08_it03["ch08.it03: Routing Requests Across Replicas"]
    ch04_it03 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Autoscaling, Warm Capacity, and Cost"]
    ch05_it07 --> ch08_it04
    ch07_it07 --> ch08_it04
    ch08_it01 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Failure Modes and Detection"]
    ch07_it07 --> ch08_it05
    ch08_it02 --> ch08_it05
    ch08_it06["ch08.it06: Recovery and Graceful Degradation"]
    ch04_it06 --> ch08_it06
    ch04_it10 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Releasing New Models Safely"]
    ch04_it06 --> ch08_it07
    ch06_it07 --> ch08_it07
    ch07_it07 --> ch08_it07
    ch08_it01 --> ch08_it07
    ch08_it08["ch08.it08: Capstone: Design, Defend, and Break It"]
    ch05_it07 --> ch08_it08
    ch06_it08 --> ch08_it08
    ch08_it04 --> ch08_it08
    ch08_it06 --> ch08_it08
    ch08_it07 --> ch08_it08
```

## Chapter 0: Pre-training: The Linux, Code, and Network Floor *(Pre-Training)*

Everything later is a process that reads files and talks over a network, so learn to drive, inspect, and write each of those first.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | A Disposable Linux Lab and the Shell | `mixed` | Kernel vs user space, How the shell finds and runs a program, Snapshot-and-restore lab VM | Everyday computer use: files, folders, installing software | The terminal, the shell, and the Linux kernel are the same thing |
| `ch00.it02` | One Directory Tree, Users, and Permissions | `mixed` | Paths in a single rooted tree, UIDs, GIDs, and root (UID 0), Read, write, and execute bits | ch00.it01 | The kernel decides access by username rather than numeric ID; Read permission on a file is enough even if a parent directory denies execute |
| `ch00.it03` | Processes, Signals, and Exit Status | `mixed` | Program vs process and PIDs, Process tree built by fork and exec, SIGTERM vs SIGKILL, Exit status | ch00.it01 | SIGTERM forcibly destroys a process; Child processes always die when their parent exits |
| `ch00.it04` | File Descriptors, Pipes, and /proc | `mixed` | File descriptors 0, 1, and 2, Redirection and pipes, /proc as a live view of kernel state | ch00.it02, ch00.it03 | A plain > redirect also captures error output; /proc entries are ordinary files stored on disk |
| `ch00.it05` | Shell Scripts from a Blank File | `procedural` | Variables and quoting, Conditionals on exit status, Loops, Strict mode and cleanup traps | ch00.it04, Reading short code snippets at audit level | Quoting a variable is only a matter of style; set -e stops the script on every possible failure |
| `ch00.it06` | What a Process Consumes: CPU and Memory | `conceptual` | CPU time-slicing across cores, Virtual vs resident memory, Page cache, Kernel OOM killer | ch00.it04 | A large virtual memory figure means that much RAM is in use; Low free memory always means the machine is short of memory |
| `ch00.it07` | Addresses, Routes, and Listening Sockets | `mixed` | Network interfaces and IP addresses, CIDR subnets and routes, Ports and listening sockets, Loopback vs all-interface binding | ch00.it04, Basic arithmetic including percentages and ratios | A server bound to 127.0.0.1 is reachable from other machines; A machine has exactly one IP address |
| `ch00.it08` | Names and Requests: DNS, TCP, and HTTP | `mixed` | DNS resolution and caching, TCP connections, HTTP requests and status codes | ch00.it07 | Connection refused and connection timed out mean the same thing; A DNS change reaches every client immediately |
| `ch00.it09` | Minimal Python from a Blank File | `procedural` | Functions and return values, Lists, dictionaries, and loops, Exceptions | ch00.it05, Reading short code snippets at audit level | Assigning a list to a second name makes a copy |
| `ch00.it10` | A Small HTTP Service You Write Yourself | `procedural` | Request handlers and routes, Binding a host and port, Logging to standard output, Signal handlers | ch00.it08, ch00.it09 | Handling Ctrl+C also handles SIGTERM |
| `ch00.it11` | YAML and JSON by Hand | `procedural` | Maps, lists, and scalars, Indentation as structure, Type coercion traps | ch00.it09 | YAML indentation is cosmetic; Unquoted values such as no or 1.10 always stay strings |
| `ch00.it12` | Units, Rates, Latency, and Throughput | `mixed` | Decimal vs binary units, Rate and throughput, Latency | Basic arithmetic including percentages and ratios, Rearranging a single equation | GB and GiB are the same size; Higher throughput implies lower latency |
| `ch00.it13` | Partial Failure, Timeouts, and Safe Retries | `conceptual` | Partial failure, Timeouts, Retries with backoff and jitter, Idempotency | ch00.it08, ch00.it10 | A timeout proves the operation did not happen; Immediate repeated retries always aid recovery |
| `ch00.it14` | Keeping a Service Running: systemd and the Journal | `procedural` | Service unit files, Restart policy, Reading the journal | ch00.it10 | A program started in a terminal with & is a deployed service; A restart policy fixes the cause of a crash |

## Chapter 1: Kernel Isolation: Namespaces and cgroups

A container is an ordinary process whose view is narrowed by namespaces and whose consumption is bounded by cgroups.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | A Container Is a Process | `conceptual` | Container as a host process, Namespace as a scoped view, Shared kernel vs virtual machine | ch00.it03, ch00.it04 | A container is a small virtual machine with its own kernel |
| `ch01.it02` | Your First Namespace: Hostnames with unshare | `mixed` | unshare and nsenter, UTS namespace, Namespace identity and lifetime | ch01.it01, ch00.it02 | Creating one kind of namespace also isolates processes and files |
| `ch01.it03` | Mount Namespaces | `mixed` | Mounting onto a directory, Mount namespace, Mount propagation | ch01.it02 | A new mount namespace starts with an empty filesystem; Any file written inside a mount namespace is hidden from the host |
| `ch01.it04` | Swapping the Root Filesystem | `procedural` | Root filesystem, chroot, pivot_root | ch01.it03, ch00.it05 | chroot is a security boundary; A container's root filesystem supplies its own kernel |
| `ch01.it05` | PID Namespaces and PID 1 | `mixed` | PID namespace, Fresh /proc mount, PID 1 signal rules, Zombie reaping | ch01.it03, ch00.it03 | A PID namespace alone makes ps list only its own processes; SIGTERM stops a namespace's PID 1 even without a handler |
| `ch01.it06` | Network Namespaces and veth Pairs | `procedural` | Network namespace, veth pair, Per-namespace routing table | ch01.it02, ch00.it07 | A new network namespace already has internet access; localhost inside a namespace reaches services on the host |
| `ch01.it07` | Bridges, NAT, and Published Ports | `mixed` | Linux bridge, IP forwarding and source NAT, Destination NAT for published ports | ch01.it06, ch00.it08 | Attaching interfaces to a bridge automatically provides internet access; Publishing a port changes the port the application listens on |
| `ch01.it08` | User Namespaces and UID Mapping | `conceptual` | User namespace, UID and GID mapping, Root inside, unprivileged outside | ch01.it02, ch00.it02 | Root inside a user namespace has root power over the whole host; Without a user namespace, container root is still unrelated to host root |
| `ch01.it09` | cgroups v2: Grouping and Accounting | `mixed` | Unified cgroup hierarchy, Resource controllers, Membership and inheritance | ch01.it01, ch00.it05, ch00.it06 | cgroups control what a process can see; A group limit applies separately to each member process |
| `ch01.it10` | Memory Limits and OOM Kills | `mixed` | memory.max and memory.current, Reclaim before killing, cgroup OOM kill and exit code 137 | ch01.it09, ch00.it12 | Exceeding memory.max only slows the process down; Tools inside a container report the cgroup limit as total memory |
| `ch01.it11` | CPU Weights, Quotas, and Throttling | `mixed` | Proportional sharing with cpu.weight, Quota and period with cpu.max, Throttling | ch01.it09, ch00.it12 | A half-CPU quota runs the process continuously at half speed; Exceeding a CPU limit kills the process as a memory limit can |

## Chapter 2: From Kernel Primitives to Production Images

Add restricted privileges and a copy-on-write disk to get a container, then package it as a reproducible, hardened image.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Capabilities and System Call Filters | `conceptual` | Linux capabilities, seccomp filtering, Least privilege | ch00.it01, ch01.it08 | Root is all or nothing, so dropping capabilities changes little; Namespaces alone make a container a secure sandbox |
| `ch02.it02` | overlayfs: Layers and Copy-on-Write | `mixed` | Lower, upper, and merged directories, Copy-up, Whiteouts | ch01.it03, ch00.it02 | Deleting a lower-layer file from the merged view frees its space; Editing one line of a lower-layer file stores only that line |
| `ch02.it03` | Build a Container by Hand | `procedural` | Assembly order of isolation primitives, Container lifecycle and teardown | ch00.it10, ch01.it04, ch01.it05, ch01.it07, ch01.it10, ch01.it11, ch02.it01, ch02.it02 | Container engines rely on kernel features that ordinary tools cannot reach |
| `ch02.it04` | What docker run Actually Does | `conceptual` | Image vs container, OCI layers and config, Registry tags and digests, Engine, containerd, and runc | ch02.it03 | A tag such as latest permanently identifies one image; Changes made in a running container are saved into its image |
| `ch02.it05` | Your First Dockerfile from Blank | `procedural` | Build context, FROM, COPY, and RUN, ENTRYPOINT vs CMD | ch02.it04, ch00.it10 | RUN instructions execute when the container starts; EXPOSE publishes the port on the host |
| `ch02.it06` | Build Cache and Multi-Stage Builds | `procedural` | Layer cache invalidation, Instruction ordering, Multi-stage builds | ch02.it05 | Removing a file in a later instruction shrinks the image; Instruction order does not affect rebuild time |
| `ch02.it07` | Signals and Graceful Shutdown | `mixed` | Exec form vs shell form, Stop grace period, Minimal init process | ch02.it05, ch01.it05 | docker stop kills the process immediately; A shell-form command reliably passes SIGTERM to the application |
| `ch02.it08` | Configuration, Volumes, and Container Networks | `mixed` | Environment-based configuration, Volumes and bind mounts, User-defined networks with name resolution | ch02.it05, ch01.it07 | Two containers on one host reach each other through localhost; Stopping a container erases its writable layer |
| `ch02.it09` | Hardening a Production Image | `mixed` | Non-root user, Minimal, pinned base images, Secrets kept out of layers | ch02.it01, ch02.it06, ch02.it07 | Deleting a secret in a later layer removes it from the image; A smaller base image is automatically secure |

## Chapter 3: Kubernetes Core: Desired State and Scheduling

Control loops push actual state toward declared state, and the scheduler places pods according to what they request.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Reconciliation: Write a Tiny Control Loop | `mixed` | Declarative desired state, Observe, compare, act loop, Self-healing | ch02.it04, ch00.it05 | Applying a manifest directly starts containers; Self-healing repairs bugs in the application |
| `ch03.it02` | Control Plane and Node Components | `conceptual` | API server and etcd, Scheduler, Controllers, kubelet and container runtime | ch03.it01, ch00.it08 | Running containers stop when the control plane is unavailable; The scheduler starts containers |
| `ch03.it03` | Quorum: Why etcd Needs a Majority | `conceptual` | Replication, Majority quorum, Leader election | ch03.it02, ch00.it13, Basic arithmetic including percentages and ratios | A two-member cluster tolerates one failure; Adding members always makes writes faster |
| `ch03.it04` | Pods, Deployments, and Labels | `mixed` | Pod as shared network and volumes, Deployment and ReplicaSet, Labels and selectors | ch03.it02, ch00.it11 | A pod is just another name for a container; A deleted pod returns with the same identity and IP |
| `ch03.it05` | Requests, Limits, and QoS Classes | `mixed` | Resource requests, Resource limits, QoS classes and node-pressure eviction | ch03.it04, ch01.it10, ch01.it11 | A request caps how much a container may use; A memory request physically sets aside RAM for the container |
| `ch03.it06` | How the Scheduler Picks a Node | `mixed` | Allocatable capacity, Filtering feasible nodes, Scoring, Pending pods | ch03.it05 | The default scheduler decides from live CPU and memory usage; A pod fits whenever total free capacity in the cluster is large enough |
| `ch03.it07` | Steering Placement | `mixed` | Node selectors and affinity, Taints and tolerations, Anti-affinity and topology spread | ch03.it06 | A toleration pulls a pod onto the tainted node; Replicas are guaranteed to land on different nodes by default |

## Chapter 4: Kubernetes Networking and Day-2 Operations

Stable names front disposable pods, while probes, rollouts, and disruption rules decide when traffic can safely reach them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Pod Network Model | `conceptual` | One IP per pod, Pod-to-pod routing without NAT, CNI plugin | ch03.it04, ch01.it07 | Separate pods can reach each other through localhost; A pod's IP survives the pod being replaced |
| `ch04.it02` | Services and Cluster DNS | `mixed` | Virtual ClusterIP, EndpointSlices from selectors, kube-proxy connection balancing, Cluster DNS names | ch04.it01, ch00.it08 | A Service is a proxy process that all traffic passes through; A Service rebalances each request on a long-lived connection |
| `ch04.it03` | Traffic from Outside: Load Balancers, Gateways, and TLS | `mixed` | NodePort and LoadBalancer Services, Layer 7 routing with Gateway API or Ingress, TLS certificates and termination | ch04.it02 | A Gateway or Ingress object routes traffic with no controller installed |
| `ch04.it04` | Network Policies | `mixed` | Default-allow pod traffic, Ingress and egress rules, Isolation once a pod is selected | ch04.it02, ch00.it11 | Network policies are enforced whichever network plugin is installed; One allow rule leaves other traffic in that direction still allowed |
| `ch04.it05` | Readiness, Liveness, and Startup Probes | `mixed` | Readiness probe, Liveness probe, Startup probe | ch04.it02, ch00.it13 | A failed readiness probe restarts the container; A liveness probe should fail whenever a downstream dependency is down |
| `ch04.it06` | Rollouts, Rollbacks, and Graceful Termination | `mixed` | maxSurge and maxUnavailable, Rollback to a prior revision, Termination sequence and preStop | ch04.it05, ch02.it07 | Kubernetes knows a new version is correct even without meaningful probes; A pod stops receiving traffic before it receives SIGTERM |
| `ch04.it07` | Configuration, Secrets, and Permissions | `mixed` | ConfigMaps, Secrets, ServiceAccounts and RBAC | ch03.it04, ch02.it09 | Base64 encoding means a Secret is encrypted; Editing a ConfigMap updates environment variables in running pods |
| `ch04.it08` | State: Persistent Volumes and StatefulSets | `mixed` | Volume claims and storage classes, Reclaim policy, StatefulSet identity | ch03.it07, ch02.it08 | A volume can always follow its pod to any node or zone; A StatefulSet replicates data between its pods |
| `ch04.it09` | Diagnosing a Broken Workload | `procedural` | Events and object status, Current and previous container logs, Failure states such as CrashLoopBackOff | ch03.it06, ch04.it05, ch04.it07 | CrashLoopBackOff is itself the root cause; Deleting the pod fixes a configuration error |
| `ch04.it10` | Node Failure, Drains, and Disruption Budgets | `mixed` | Unreachable nodes and eviction delay, Cordon and drain, PodDisruptionBudget | ch03.it07, ch04.it05 | Pods on a dead node are replaced instantly; A PodDisruptionBudget protects against node crashes |

## Chapter 5: Cloud Primitives and Terraform

Cloud resources are API objects, and Terraform compares declared, recorded, and real state to plan each change.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Cloud Building Blocks | `conceptual` | Regions and availability zones, Virtual networks and subnets, Virtual machines and managed services, Object storage | ch00.it07, ch00.it08 | The provider makes any single virtual machine highly available; A private subnet can never reach the internet |
| `ch05.it02` | Cloud Identity and Access | `conceptual` | Principals, roles, and policies, Short-lived workload identity, Least-privilege scoping | ch05.it01, ch04.it07 | Network reachability implies permission; Long-lived keys in environment variables are the proper way for workloads to authenticate |
| `ch05.it03` | Declaring Infrastructure with Terraform | `procedural` | Providers and resources, init, plan, and apply, Dependency graph from references | ch05.it01, ch03.it01, ch00.it11 | Terraform runs blocks top to bottom like a script; Running plan changes infrastructure |
| `ch05.it04` | State, Drift, and Reading a Plan | `mixed` | State as a map to real objects, Drift, Update in place vs replacement | ch05.it03 | Terraform manages everything that already exists in the account; Renaming a resource block is a harmless refactor |
| `ch05.it05` | Shared State, Locking, and Secrets | `mixed` | Remote backend, State locking, Sensitive data in state | ch05.it02, ch05.it04 | Marking a value sensitive keeps it out of the state file; Committing state to a shared Git repository is a safe way to collaborate |
| `ch05.it06` | Variables, Modules, and Environments | `procedural` | Variables and outputs, Modules, count vs for_each, Isolated state per environment | ch05.it05 | count and for_each behave the same when an item is removed |
| `ch05.it07` | Provisioning a Cluster with Node Pools | `mixed` | Managed control plane, Node pools, Node autoscaling | ch05.it06, ch03.it07 | Kubernetes node autoscaling is triggered by high CPU usage; A managed cluster makes the workloads on it reliable |

## Chapter 6: Observability and SLOs with Prometheus

Turn user experience into time series, set targets for it, and alert on how fast the error budget is being spent.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Instrumenting Your Service | `procedural` | Time series and labels, Counters and gauges, Pull-based scraping | ch00.it10, ch00.it12, ch02.it08 | The application pushes every request to Prometheus; Adding a user ID as a label is harmless |
| `ch06.it02` | PromQL: Rates and Aggregation | `procedural` | Range selectors, rate over counters, Aggregation by label | ch06.it01, ch00.it12 | A graph of a raw counter shows the request rate; Summing counters before taking the rate gives the same result |
| `ch06.it03` | Percentiles and Histograms | `mixed` | Percentiles, Histogram buckets, Quantile estimation | ch06.it02, Rearranging a single equation | Average latency describes what an unlucky user experiences; p99 values from replicas can be averaged into a fleet p99 |
| `ch06.it04` | Observing a Cluster | `mixed` | Exporters, Service discovery, Container and object-state metrics | ch06.it02, ch03.it05, ch04.it02 | Prometheus monitors every workload without configuration; A successful scrape means users are being served |
| `ch06.it05` | Golden Signals, Logs, and Traces | `conceptual` | Latency, traffic, errors, and saturation, Structured logs, Distributed traces | ch06.it03, ch04.it09 | High CPU usage always means users are suffering; More dashboards mean better observability |
| `ch06.it06` | SLIs, SLOs, and Error Budgets | `mixed` | Service level indicator, Service level objective, Error budget | ch06.it03, Basic arithmetic including percentages and ratios | The right availability target is 100%; An SLO and an SLA are the same thing |
| `ch06.it07` | Alerting on Burn Rate | `mixed` | Alert rules and routing, Burn rate, Multi-window alerting | ch06.it04, ch06.it06 | Every resource threshold such as high CPU should page someone; Any brief error spike deserves an immediate page |
| `ch06.it08` | Incident Response and Recovery | `procedural` | Mitigate before full diagnosis, Runbooks, Blameless review | ch04.it06, ch04.it09, ch06.it05, ch06.it07 | The root cause must be found before anything is changed; Human error is a sufficient root cause |

## Chapter 7: GPUs and Model-Serving Mechanics

Serving a model is a budgeting problem: weights and per-request state must fit in GPU memory, and batching trades per-request speed for throughput.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | What a GPU Is Good At | `conceptual` | Massively parallel arithmetic, GPU memory separate from host RAM, Compute-bound vs bandwidth-bound, Driver and CUDA libraries | ch00.it06, ch00.it12 | A GPU is a faster CPU that speeds up any program; A full GPU on a Linux server spills into host RAM automatically, like swap |
| `ch07.it02` | Inside an Inference Request | `conceptual` | Model as weights plus computation, Tokens, Prefill and decode | ch07.it01, ch00.it09 | The model produces the whole answer in a single pass; Each served request retrains the model |
| `ch07.it03` | Fitting a Model in GPU Memory | `mixed` | Weight memory from parameters and precision, KV cache growth, Quantization, Headroom | ch07.it02, ch00.it12, Rearranging a single equation | If the weights fit, the server can handle any load; Lower precision saves memory with no possible effect on output quality |
| `ch07.it04` | Batching, Latency, and Throughput | `mixed` | Continuous batching, Time to first token, Time per output token, Aggregate token throughput | ch07.it02, ch06.it03 | Adding requests to a batch is free for those already running; A new request must always wait for the whole current batch to finish |
| `ch07.it05` | Queues, Concurrency, and Capacity | `mixed` | Little's law, Saturation and queue growth, Admission limits and load shedding | ch07.it03, ch07.it04, ch00.it13, Rearranging a single equation | Latency rises gently and proportionally as load approaches capacity; A longer queue prevents failures |
| `ch07.it06` | GPUs in Containers and Kubernetes | `mixed` | Host driver and container toolkit, Device plugins and Dynamic Resource Allocation, Dedicated GPU node pools, GPU partitioning vs time-slicing | ch07.it01, ch02.it04, ch03.it07 | The container image supplies the GPU kernel driver; Time-slicing a GPU isolates each pod's memory |
| `ch07.it07` | Packaging a Model Server and Its Cold Start | `procedural` | Inference server, Weight storage and caching, Cold-start time budget | ch02.it09, ch04.it05, ch04.it08, ch07.it03, ch07.it06 | A replica is ready as soon as its pod is Running; Baking weights into the image removes cold-start delay |

## Chapter 8: Reliable GPU Serving: SLOs, Scaling, and Recovery

Design backwards from user-facing objectives, then make every failure detectable, contained, and recoverable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | SLOs for Model Serving | `mixed` | Streaming latency indicators, Success as a completed response, Goodput | ch06.it06, ch07.it04 | One latency target suits both interactive and batch traffic; An HTTP 200 on a streamed response proves the request succeeded |
| `ch08.it02` | Telemetry for GPU Serving | `mixed` | GPU device metrics, Queue depth and KV-cache occupancy, Saturation diagnosis | ch06.it04, ch07.it05, ch07.it06 | 100% reported GPU utilization means the GPU is doing all the work it can |
| `ch08.it03` | Routing Requests Across Replicas | `mixed` | Load-aware routing, Prefix-cache affinity, Request-level vs connection-level balancing | ch04.it03, ch08.it02 | Round-robin spreads language-model load evenly |
| `ch08.it04` | Autoscaling, Warm Capacity, and Cost | `mixed` | Pod autoscaling on serving metrics, Scale-up lead time, Warm spare capacity, Cost per token | ch05.it07, ch07.it07, ch08.it01, ch08.it02 | CPU utilization is a good scaling signal for GPU serving; Autoscaling absorbs a sudden spike immediately |
| `ch08.it05` | Failure Modes and Detection | `mixed` | GPU out-of-memory, Device and driver faults, Hung vs crashed server, Inference-level health checks | ch07.it07, ch08.it02 | A live process with an open port is a healthy model server; A pod's memory limit also caps GPU memory |
| `ch08.it06` | Recovery and Graceful Degradation | `mixed` | Draining long-running requests, Bounded retries, Fallbacks and load shedding, Redundancy across failure domains | ch04.it06, ch04.it10, ch08.it03, ch08.it05 | Retrying every failed generation improves availability; Several replicas give redundancy even on one node or zone |
| `ch08.it07` | Releasing New Models Safely | `mixed` | Canary release, Versioned model artifacts, Rollback under tight GPU capacity | ch04.it06, ch06.it07, ch07.it07, ch08.it01 | A default rolling update always makes progress for GPU pods; If the new server starts, the new model is good |
| `ch08.it08` | Capstone: Design, Defend, and Break It | `procedural` | Requirement-to-design traceability, Fault-injection game day | ch05.it07, ch06.it08, ch08.it04, ch08.it06, ch08.it07 | A design is complete once the happy path works |
