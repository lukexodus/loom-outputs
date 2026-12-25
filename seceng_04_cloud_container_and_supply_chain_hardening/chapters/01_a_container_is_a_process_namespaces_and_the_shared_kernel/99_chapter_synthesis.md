## Chapter 1 Synthesis: A Container Is a Process: Namespaces and the Shared Kernel

The chapter in one sentence: **a container is an ordinary process that has been given a restricted view and, optionally, limits, while still depending on a kernel.** For any claim about isolation, ask *what it can see, what it can use up, who it is, what it can reach, and which kernel serves it.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    IMG["Image: stored files and defaults"] --> RT["Runtime"]
    REQ["Request or manifest"] --> RT
    RT -->|"system calls"| PROC["Host process"]
    PROC --> KERN["Kernel receiving its system calls"]

    RT -->|"sets the view"| NS["Namespaces: what it can see"]
    RT -->|"sets caps"| CG["cgroups: what it can use up"]
    NS --> PROC
    CG --> PROC

    NS --> CHECK["Compare ns identifiers: shared, separate, unknown"]
    NS --> PID["pid: which processes it can name"]
    NS --> MNT["mnt: which paths are attached"]
    NS --> NIU["net, ipc, uts: network, IPC objects, hostname"]
    NS --> USER["user: which host UID it really is"]

    PID -->|"visibility runs downward only"| SIG["Signal targets and init behaviour"]
    MNT --> HOSTFS["Host-backed paths"]
    USER -->|"decides file permission"| HOSTFS
    HOSTFS -->|"writable, permitted and trusted by host"| BREAK["Possible breakout"]
    NIU -->|"if net is shared"| LOOP["Node loopback reachable"]
    CG -->|"if no cap"| EXH["Resource exhaustion"]

    KERN -->|"if shared with host"| FLAW["Kernel takeover reaches all it manages"]
    SBX["VM or sandboxed runtime"] -->|"adds a kernel-like layer"| KERN
    SBX -.->|"does not remove by itself"| HOSTFS
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Think about A when | Think about B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Image** vs **container** | Changing what future containers start with | Asking what is running right now | You rebuild the image and leave old containers running |
| **Namespace** vs **cgroup** | It should not *see* something | It should not *use up* something | A private view with no cap can still exhaust the node |
| **Separate namespace** vs **separate kernel** | Limiting what a process can see or name | Limiting what a kernel flaw can reach | You treat a kernel bug as contained |
| **PID 1 inside** vs **host PID 1** | The PID namespace is separate | The host's PID namespace is shared | You signal the wrong process, or expect a signal to work when it is discarded |
| **Different `mnt` identifier** vs **hidden host files** | Proving the mount tables are separate | Proving a path is unreachable (list mounts and test it) | Host files stay visible in a "separate" mount namespace |
| **Read-only mount** vs **no mount** | Reading is acceptable but writing through this mount is not | The data must not be read at all | Secrets leak through a `ro` mount |
| **Root inside, no user namespace** vs **root inside, mapped** | The workload is host UID 0 | The workload is an offset host UID | You under-rate or over-rate what it can do to host files |
| **Private `net`** vs **shared `net`** | `localhost` means this container's network setup | `localhost` means the node's | A weakly protected node service is exposed |
| **`ipc` objects** vs **`/dev/shm` and socket files** | Checking System V objects and POSIX message queues | Checking files, which mounts control | You check `ipc` and miss a shared file path |
| **Standard runtime** vs **sandboxed runtime** | The workload's trust level allows sharing the host kernel | Untrusted code needs another layer before the host kernel | You expect the extra layer to fix bad mounts or credentials |

### Interleaved Practice Set

Answer each one before opening it. Assume no restrictions beyond those described (for example, no extra security profile).

> [!question] Problem 1: The partly private container  
> You compare the host's PID 1 with a container process that runs as UID 0.
>
| Type | Host PID 1 | Container process |
| --- | --- | --- |
| `pid` | `4026531836` | `4026532411` |
| `mnt` | `4026531841` | `4026532408` |
| `net` | `4026531840` | `4026531840` |
| `user` | `4026531837` | `4026531837` |
>
> The node runs an unauthenticated admin service on `127.0.0.1:2379`. It also runs an agent with host PID 4120.
>
> 1. Can the container reach the admin service?
> 2. What happens if it runs `kill -9 4120`?
> 3. Can it read the node's `/etc/shadow`?

> [!check]- Answer & Why
>
> 1. **Yes.** The `net` identifiers match, so the container's loopback is the node's loopback.
> 2. **It does not reach the agent.** The number is looked up in the container's own PID namespace. You will normally get `No such process`. If some process inside happens to have PID 4120, that one is targeted instead. Being host UID 0 does not let it name a process it cannot see.
> 3. **Unknown from this table.** A separate `mnt` namespace says the mount tables are separate, not what is in them. Check for host-backed mounts. Because `user` is shared, any such mount would be accessed as host UID 0.

> [!question] Problem 2: Who owns this file?  
> A container's user map is `0 100000 65536`. The host directory `/srv/reports` (mode `0755`) is bind-mounted read-only at `/data`, without ID mapping. The process runs as container root.
>
| File | Host owner and group | Mode |
| --- | --- | --- |
| `key.pem` | `0:0` | `0600` |
| `config.yaml` | `0:0` | `0644` |
| `app.db` | `101000:101000` | `0600` |
>
> For each file, can the process read it or write it? Which container UID owns `app.db`? If a host process edits `config.yaml`, does the container see the change?

> [!check]- Answer & Why
>
| File | Read | Write | Reason |
| --- | --- | --- | --- |
| `key.pem` | No | No | Host UID 0 is unmapped, so only the "other" bits apply, and they grant nothing |
| `config.yaml` | Yes | No | It is world-readable, and the mount is `ro` |
| `app.db` | Yes | No | Owner and group are mapped, so container root's power applies, but `ro` blocks writing |
>
> Using $u = I + (h - H)$, `app.db` belongs to container UID $0 + (101000 - 100000) = 1000$. The value is inside the range.
>
> **Yes, the container sees the host's edit.** A bind mount is the same files through a second path, and `ro` does not stop changes made by the host.

> [!question] Problem 3: "I built a container"  
> As root, on a machine with the limit types already enabled, a learner runs:
>
> 
>
```bash
mkdir /sys/fs/cgroup/lab
echo 5 > /sys/fs/cgroup/lab/pids.max
sh -c 'echo $$ > /sys/fs/cgroup/lab/cgroup.procs && exec unshare --pid --fork --mount-proc --uts --ipc --net bash'
```
>
> Predict each result:
>
> 1. Running `cat /etc/shadow` inside.
> 2. Comparing `readlink /proc/self/ns/mnt` inside and on the host.
> 3. Starting `sleep 60 &` repeatedly from this shell. How many succeed?
> 4. Comparing `uname -r` inside and on the host.

> [!check]- Answer & Why
>
> 1. **It succeeds.** `--mount-proc` gives a new mount table that starts as a copy, and nothing switched the root filesystem. There is also no user namespace, so this is host root.
> 2. **The identifiers differ**, even though the host's files are still visible. A separate view type does not mean everything in it is hidden.
> 3. **Three.** The cgroup already holds two processes: `unshare`, waiting for its child, and `bash`. `ps -e` inside does not show `unshare` because it is outside the new PID namespace, but it still counts toward the cap. Further attempts fail, and `pids.events` records that the limit was hit.
> 4. **They match.** No new kernel was started.

> [!question] Problem 4: Two flaws, one node  
> Containers A and B use the standard runtime. Container C uses a VM-based sandboxed runtime. All three were started from `app:v1`.
>
> - On Monday, a library flaw is found in the image. The team rebuilds it and takes no other action.
> - On Tuesday, a flaw is announced in the host's kernel.
>
> What is still exposed after Monday? Does another image rebuild help on Tuesday? Which containers can send system calls directly to the flawed host kernel?

> [!check]- Answer & Why
>
> - **Monday:** all three still run the old files. Containers must be recreated from the rebuilt image. To confirm which processes are old, ask the runtime for each container's host PID, image and start time, then check those PIDs in `/proc`.
> - **Tuesday:** **a rebuild does not help.** The image does not supply the running kernel. The host kernel must be patched, usually followed by a reboot unless live patching applies.
> - **Direct exposure:** **A and B.** C's system calls go to its guest kernel first, so reaching the host flaw needs a further flaw or an open access path. The host should still be patched. C's guest kernel needs its own check and update if it has the same flaw.

### Novel Transfer Challenge

> [!question] The automatic grader  
> A school runs students' submitted programs in Kubernetes. The grader image runs as root.
>
> 
>
```yaml
spec:
  hostNetwork: false
  hostPID: false
  hostIPC: false
  containers:
    - name: grader
      image: grader:v3
      volumeMounts:
        - name: queue
          mountPath: /queue
  volumes:
    - name: queue
      hostPath:
        path: /srv/grader-queue
```
>
> Other facts:
>
> - No user namespace is requested, and no memory or process limits are set.
> - `/srv/grader-queue` holds every student's submission.
> - Every minute, a **root job on the node** runs each script in `/srv/grader-queue/hooks/`.
> - The node has a metrics service on `127.0.0.1:9100`.
>
> A teammate says, "All the host namespaces are off, so a student cannot affect the node."
>
> 1. Describe the most direct route from a student's program to root on the node.
> 2. Name two other harms, and one listed item that is *not* reachable this way.
> 3. Would turning on a user namespace, or using a VM-based runtime, close the main route?
> 4. Propose a fix and a test that proves it.

> [!check]- Answer & Why  
> **1. Main route.** The program runs as host UID 0 and has a writable, host-backed path. It writes a script into `/queue/hooks/`, and the node's root job runs it on the host. No kernel flaw is needed. All three breakout conditions are present: a writable bind, permission to write, and a host program that trusts the file.
>
> **2. Other harms and the non-route.**
>
> - A submission can read or alter other students' work in the shared queue.
> - It can exhaust node memory or process slots, because no caps are set.
> - The metrics service is **not** reachable through `127.0.0.1`, because the network namespace is private. This says nothing about services listening on other addresses.
>
> **3. Neither is sufficient by itself.**
>
> - **User namespace** (`hostUsers: false`): Kubernetes normally uses ID-mapped volumes with it. Container root can then still be treated as the on-disk owner, UID 0, and write the hook. Do not assume the UID offset protects a mounted path.
> - **VM-based runtime:** it helps against host kernel flaws, but the shared host directory is still shared. Writes still land on the node, where the root job trusts them.
>
> **4. Fix, in priority order.**
>
> - Stop the root job from running anything out of a location the workload can write.
> - Give each run only its own input (read-only) and its own output directory. Do not mount the whole queue or `hooks/`.
> - Run as a non-root user.
> - Set memory and process limits.
> - Because the code is untrusted, add a sandboxed runtime to address kernel attack surface.
>
> **Test:** from inside a test submission, try to write to the hook location and to read another test submission. Both should fail. Check on the node that no new hook file appeared, and exceed each limit in a disposable environment to confirm that it is enforced.
