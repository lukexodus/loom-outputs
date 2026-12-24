---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch01]
status: draft
---

[Ch1 / Container as Process]  
Q: Why does a host's `ps` list a container's processes, while a host does not list processes inside a VM guest individually?
A: Container processes are scheduled by the host kernel. A VM's processes are managed by the guest's own kernel.
Extra: The same process can have one PID inside the container and another on the host.

---

[Ch1 / Container vs VM]  
Q: An Alpine container on an Ubuntu host runs `uname -r`. Whose kernel release appears?
A: The host's.
Extra: The image supplies user-space files, and changing them does not change the running kernel.

---

[Ch1 / Container Lifetime]  
Q: A container's startup script launches a server in the background and then reaches its end. What happens to the server?
A: It is killed, because the container stops when its first process exits.
Extra: Keep the server in the foreground, or have the script `exec` it.

---

[Ch1 / UTS Namespace]  
Q: A process creates a new UTS namespace and has not changed anything yet. What hostname does it see?
A: The same one its creator had, because the new namespace starts as a copy.
Extra: Changes made after the split are independent.

---

[Ch1 / unshare vs nsenter]  
Q: You need a debugging shell that sees the hostname of an already running process. Do you use `unshare --uts` or `nsenter --target PID --uts`?
A: `nsenter`, which joins the existing namespace.
Extra: `unshare` would create a new copy, so later changes would not be shared with the target.

---

[Ch1 / Acting Through Another Process]  
Q: A shell in namespace A asks a daemon in namespace B to set the hostname. Which namespace changes?
A: B, the daemon's.
Extra: An operation takes effect in the namespaces of the process that performs it, not the one that requested it.

---

[Ch1 / Mount Namespace Protection]  
Q: Root in a new mount namespace deletes a file on a filesystem the host also has mounted. Does the host still have the file?
A: No. Both mount tables lead to the same filesystem.
Extra: A mount namespace separates the table of mounts, not the data behind them.

---

[Ch1 / Mount Propagation]  
Q: A mount made inside a new mount namespace unexpectedly appears on the host. What property of the parent mount explains it?
A: Its propagation is `shared`.
Extra: `unshare --mount` defaults to `private`, but other tools may not.

---

[Ch1 / Mount Covering]  
Q: You mount a tmpfs over a directory that contains files, then unmount it. What happens to the original files?
A: They become visible again, because the mount only covered them.
Extra: A process that already held a file or working directory underneath could still reach it while covered.

---

[Ch1 / Root Swap Order]  
Q: In a `pivot_root` setup, why must you `cd` into the new root after bind-mounting it, not before?
A: An earlier `cd` leaves you in the underlying directory, not on the new mount covering it.
Extra: A working directory is not re-resolved when something is later mounted over its path.

---

[Ch1 / Detaching the Old Root]  
Q: A sandbox has called `pivot_root` but left the old root mounted. What is the security failure?
A: The host tree is still reachable through the old root's mount point.
Extra: Unmount it in a private mount namespace before `exec`ing the workload.

---

[Ch1 / chroot vs pivot_root]  
Q: For which kind of job is plain `chroot` a reasonable choice instead of a mount namespace plus `pivot_root`?
A: Trusted work such as system repair or a controlled build.
Extra: `chroot` changes path lookup but is not a security boundary against a privileged process.

---

[Ch1 / Root Filesystem Troubleshooting]  
Q: Inside a new root, a binary exists but running it says `No such file or directory`. What should you suspect?
A: A file needed to load it is missing, typically its dynamic loader.
Extra: For a script, a missing interpreter named on the `#!` line causes the same message.

---

[Ch1 / PID Namespace and fork]  
Q: Why does `unshare --pid` need `--fork` for the launched program to be PID 1?
A: The caller stays in its old PID namespace, and only its children enter the new one.
Extra: Without `--fork`, the first short-lived child becomes PID 1, and after it exits later forks fail.

---

[Ch1 / PID Namespace and /proc]  
Q: In a new PID namespace, `echo $$` prints 1 but `ps` shows host processes. Why?
A: `/proc` is still the instance for the host's PID namespace.
Extra: Mount a fresh `/proc` inside a new mount namespace.

---

[Ch1 / PID 1 Signals]  
Q: A containerized app running as PID 1 ignores a stop request for several seconds, then dies without cleanup. What is the likely cause?
A: It has no SIGTERM handler, so the kernel discards the signal until the runtime sends SIGKILL.
Extra: A blocked SIGTERM is different: it stays pending and an init can collect it.

---

[Ch1 / PID 1 Exit]  
Q: The PID 1 of a namespace exits while worker processes are still running. What happens to the workers?
A: The kernel sends them SIGKILL.
Extra: They get no chance to clean up, so a supervising init should stop them before it exits.

---

[Ch1 / Zombies]  
Q: Why does sending SIGKILL to a zombie not remove it?
A: It has already exited. Only its parent's `wait` frees the remaining record.
Extra: If the parent dies, the adopting process (PID 1 or a subreaper) must reap it.

---

[Ch1 / PID Visibility]  
Q: PID namespaces hide processes in which direction: host from container, or container from host?
A: They hide the host's processes from the container.
Extra: Visibility runs downward, so the host can still see and signal processes in child namespaces.

---

[Ch1 / Network Errors]  
Q: A sender immediately gets `Network is unreachable`. Where do you look first: its own namespace or the destination?
A: Its own namespace: routes and interface state.
Extra: The error means the sender found no usable route for the destination.

---

[Ch1 / veth Link State]  
Q: You addressed both ends of a veth pair but brought up only one. Will traffic pass?
A: No. Both ends must be up.
Extra: A veth pair behaves like a cable with an interface at each end.

---

[Ch1 / Loopback Scope]  
Q: A container app connects to a database on the host using `localhost` and fails. Why, given separate network namespaces?
A: `localhost` refers to the container's own loopback.
Extra: Loopback reaches a service only if it is in the same network namespace.

---

[Ch1 / Listening Address]  
Q: A published port fails although the app answers `curl 127.0.0.1` inside its namespace. What should you check?
A: Whether the app listens only on loopback instead of the namespace's veth address or `0.0.0.0`.
Extra: Destination NAT delivers the packet to the namespace's network address, not its loopback.

---

[Ch1 / Forwarding vs Source NAT]  
Q: A private-subnet namespace's packets leave the host, but replies never return. Which is the likelier gap: IP forwarding or source NAT?
A: Source NAT.
Extra: With forwarding off the packets would not leave, while an untranslated private source leaves replies with no way back.

---

[Ch1 / FORWARD Policy]  
Q: Bridge, routes, forwarding and NAT look correct, but forwarded traffic is still dropped on a Docker host. What should you inspect?
A: The FORWARD chain's policy and rules, with `iptables -L FORWARD -n`.
Extra: Enabling forwarding does not override a firewall `DROP`.

---

[Ch1 / Conntrack Testing]  
Q: You change a NAT rule, but an existing connection behaves as before. Why?
A: Conntrack keeps applying the translation recorded for that connection.
Extra: Test rule changes with a new connection.

---

[Ch1 / UID Mapping]  
Q: With UID map `0 100000 65536`, a process running as inside UID 33 creates a file. What UID owns it on the host?
A: 100033.
Extra: Map fields are inside start, host start and count, so the offset is preserved.

---

[Ch1 / Inside-Root Limits]  
Q: Root in a new user namespace (map `0 1000 1`) tries to edit a file owned by host root with mode 0644. What happens?
A: Permission is denied, because it acts as host UID 1000 toward that file.
Extra: The unmapped owner displays inside as 65534 (`nobody`).

---

[Ch1 / User Namespace Scope]  
Q: Why can an unprivileged user change the hostname with `unshare --user --map-root-user --uts`, but not with the `--uts` flag removed?
A: Inside-root has power over a UTS namespace owned by its user namespace, not over the host's.
Extra: Each non-user namespace is owned by a user namespace, and that ownership decides where capabilities apply.

---

[Ch1 / cgroups vs Namespaces]  
Q: A process has its own PID, mount and network namespaces but can still exhaust host memory. Which mechanism is missing?
A: A cgroup memory limit.
Extra: Namespaces scope what a process sees, while cgroups account for and limit what it uses.

---

[Ch1 / cgroup Membership]  
Q: You move a parent process into a new cgroup after it has already forked a child. Where is the child?
A: Still in the old cgroup.
Extra: A child inherits its parent's group at fork time, and later moves do not follow.

---

[Ch1 / Memory Charges]  
Q: A process allocates memory in cgroup A and is then moved to B. Which group holds the charge for those existing pages?
A: A.
Extra: Moving a process changes where new charges go, not where old ones sit.

---

[Ch1 / Reclaimable Memory]  
Q: A job with a 200 MiB limit streams a 1 GiB disk file through the page cache. Why need it not be OOM-killed?
A: The kernel can reclaim clean file cache as the job approaches the limit.
Extra: Predict OOM from unreclaimable memory, not total bytes touched.

---

[Ch1 / tmpfs Charging]  
Q: With swap disabled and a 200 MiB limit, why can writing 300 MiB to tmpfs trigger an OOM kill?
A: tmpfs pages are charged to the cgroup and cannot simply be discarded.
Extra: The data stays charged after the writer dies, until the file is removed or truncated.

---

[Ch1 / Exit Code 137]  
Q: A process exits with shell status 137, but its cgroup's `oom_kill` count did not increase. What can you conclude?
A: It was probably killed by a SIGKILL other than an OOM kill in that group.
Extra: Status 137 names the signal, not the sender; also confirm you checked the correct cgroup.

---

[Ch1 / Quota vs Weight]  
Q: A service is throttled while the host has idle CPUs. Is `cpu.max` or `cpu.weight` responsible?
A: `cpu.max`.
Extra: A quota caps usage even when idle, while a weight matters only under contention.

---

[Ch1 / Sibling Weights]  
Q: Two CPU-bound sibling groups with weights 100 and 300 compete for one CPU. What share does the weight-100 group get?
A: 25%.
Extra: This assumes no other competing siblings and no quota that binds.

---

[Ch1 / Threads and Quota]  
Q: With `cpu.max` of `50000 100000`, four busy threads start on four free CPUs with a full budget. How long do they wait after spending it?
A: 87.5 ms.
Extra: Four threads drain 50 ms of CPU time in 12.5 ms of wall time, then wait for the next period.

---

[Ch1 / Throttling Latency]  
Q: A single-thread request needs 80 ms of CPU under a 20 ms per 100 ms quota, arriving at a period start with a full budget. When does it finish?
A: At 320 ms.
Extra: It runs 20 ms in each of four periods, assuming an idle CPU and no burst allowance.

---

[Ch1 / Choosing the Mechanism]  
Q: A container's root must not be host root, even if a process reaches a mounted host file. Which namespace addresses this?
A: The user namespace, with inside UID 0 mapped to an unprivileged host UID.
Extra: A new root filesystem changes which paths are visible, not which host identity a process has.
