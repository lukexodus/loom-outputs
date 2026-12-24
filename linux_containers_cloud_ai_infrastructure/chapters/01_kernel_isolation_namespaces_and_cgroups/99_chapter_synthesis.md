## Chapter 1 Synthesis: Kernel Isolation: Namespaces and cgroups

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    K["One shared host kernel"] --> P["Container: one or more host processes"]
    P --> V["Namespaces: what a process can SEE"]
    P --> U["cgroups: what a group can USE"]

    V --> UTS["UTS: hostname"]
    V --> MNT["Mount: mount table"]
    V --> PID["PID: process numbering"]
    V --> NET["Network: interfaces, routes, ports"]
    V --> USR["User: ID numbering and root scope"]

    MNT -->|"private mounts, pivot_root, unmount old root"| ROOT["Own root filesystem"]
    MNT -->|"allows a private fresh /proc"| PROC["ps agrees with the PID namespace"]
    PID --> PROC
    PID --> ONE["PID 1: signals, reaping, lifetime"]

    NET -->|"veth pair"| BR["Bridge on the host"]
    BR -->|"default route, forwarding, source NAT"| OUT["Outbound access"]
    BR -->|"destination NAT, forwarding, route back"| PUB["Published port"]

    USR -->|"uid_map"| HID["Host UID decides access to host-owned things"]
    USR -->|"owns namespaces created with it"| CAP["Inside-root power over those namespaces"]
    CAP -.-> UTS
    CAP -.-> MNT
    CAP -.-> NET

    U --> TREE["cgroup tree: child inherits group at fork"]
    TREE --> MEM["memory.max"]
    TREE --> CPU["cpu.weight and cpu.max"]
    MEM -->|"reclaim falls short"| OOM["OOM kill: SIGKILL, oom_kill rises"]
    CPU -->|"quota spent"| THR["Throttled until refill: latency"]

    OOM -->|"if the victim is PID 1"| END["Kernel kills the rest: container stops"]
    ONE -->|"PID 1 exits"| END
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or check A when | Use or check B when | Failure if confused |
| --- | --- | --- | --- |
| **Namespace** vs **cgroup** | A: you need a separate view | B: you need accounting or limits | An "isolated" process still consumes the host's memory |
| **Container** vs **VM** | Container: sharing the host kernel is acceptable | VM: you need a separate kernel | Expecting a container to fix or contain a kernel problem |
| **`unshare`** vs **`nsenter`** | `unshare`: create a new namespace | `nsenter`: join an existing one | Debugging a fresh, empty namespace instead of the broken one |
| **`chroot`** vs **`pivot_root` + unmount** | `chroot`: trusted repair or build | Pivot: the old tree must be unreachable | The host tree remains reachable |
| **Mount namespace** vs **root swap** | Namespace: separate mount events | Swap: separate files | Deleting a "private" file that is the host's file |
| **Bridge** vs **IP forwarding** | Bridge: traffic among attached interfaces | Forwarding: traffic the host must route onward | Neighbours ping each other, but the internet is unreachable |
| **Source NAT** vs **destination NAT** | Source: namespace connects out | Destination: outsiders connect in | Publishing a port does not give outbound access, and the reverse |
| **Inside-root** vs **host root** | Inside: target belongs to the user namespace | Host: target belongs to the host | `root` in the prompt is taken as proof of host power |
| **`cgroup.controllers`** vs **`cgroup.subtree_control`** | Controllers: what this group received | Subtree control: what its children receive | A child has no `memory.max` file |
| **`cpu.weight`** vs **`cpu.max`** | Weight: fair sharing under contention | Max: a hard ceiling | Raising weight to cure quota throttling |
| **Memory limit** vs **CPU quota** | Memory: exceeding it can kill | CPU: exceeding it makes the group wait | Looking for a crash when the symptom is latency, or the reverse |

### Interleaved Practice Set

> [!question] 1. The slow stop  
> Your app is PID 1 in its container and has `memory.max` set. Stopping it hangs for about 10 seconds, then reports status 137. A teammate says, "It ran out of memory. Raise the limit."
>
> Write the command that tests this claim, give the more likely cause, and state the fix.

> [!check]- Answer & Why
>
> 
>
```bash
cat /sys/fs/cgroup/<group>/memory.events
```
>
> Check `oom_kill`. If the group has already been removed, search the kernel log with `sudo journalctl -k`.
>
> The likely cause is that PID 1 has no SIGTERM handler. The kernel discards the signal, the stop tool waits out its grace period, and then it sends SIGKILL. Status 137 means SIGKILL, not specifically OOM.
>
> Fix it by adding a SIGTERM handler that cleans up and exits, or by running a small init as PID 1 that forwards signals and reaps children. Raising `memory.max` changes nothing if `oom_kill` is 0.

> [!question] 2. Root without sudo  
> You are host UID 1000. **Write one command from memory** that starts a shell with its own user, hostname and PID namespaces, where you appear as root and `ps` is correct.
>
> Then predict the results inside that shell:
>
> 1. `echo $$`
> 2. `cat /proc/self/uid_map`
> 3. `hostname box`, and its effect on the host
> 4. `touch /tmp/proof`, and its owner as seen from the host
> 5. `cat /etc/shadow`

> [!check]- Answer & Why
>
> 
>
```bash
unshare --user --map-root-user --uts --pid --fork --mount-proc bash
```
>
> 1. `1`. `--fork` makes the shell the first process in the new PID namespace.
> 2. `0 1000 1` (with wider spacing).
> 3. It succeeds, and the host name is unchanged. The new UTS namespace belongs to your user namespace.
> 4. The host shows UID 1000. `/tmp` is still the same filesystem, because a mount namespace does not copy files.
> 5. Permission denied. The file belongs to the host, where you have only UID 1000's rights.
>
> `--mount-proc` also creates a mount namespace, so the fresh `/proc` does not replace the host's.
>
> On Ubuntu 24.04 and later, AppArmor may block unprivileged user namespaces, so the command can fail before you reach these steps.

> [!question] 3. The silent published port  
> A namespace `web` has `10.0.0.2/24` and is attached to a bridge at `10.0.0.1`. Its `ip route` shows only `10.0.0.0/24`. Its server listens on `127.0.0.1:80`. The host has forwarding on, the FORWARD chain allows the traffic, and destination NAT sends port 8080 to `10.0.0.2:80`.
>
> A client on another machine connects to port 8080 and hangs. Find **both** faults. What does the client see after you fix only the route?

> [!check]- Answer & Why  
> **Fault 1: no route back.** Destination NAT keeps the client's source address, which is outside `10.0.0.0/24`.
>
> 
>
```bash
sudo ip netns exec web ip route add default via 10.0.0.1
```
>
> **Fault 2: loopback-only listener.** The packet arrives for `10.0.0.2`, where nothing is listening. Make the server listen on `10.0.0.2:80` or `0.0.0.0:80`.
>
> After fixing only the route, the client should see `Connection refused` instead of a hang. The refusal can now get back to it. A changed symptom is progress.

> [!question] 4. The limit that did nothing  
> A server has already forked 4 worker processes. You create a group with `cpu.max` set to `50000 100000` and write **only the parent's PID** to `cgroup.procs`.
>
> One request needs 25 ms of CPU in each worker, all in parallel. Assume 4 idle CPUs, arrival at the start of a period, a full budget and no burst.
>
> 1. What is the request latency now, and what does `nr_throttled` show for this work?
> 2. You restart the server so that all workers are inside the group. What is the latency?
> 3. Would raising `cpu.weight` help?

> [!check]- Answer & Why
>
> 1. **25 ms**, with no throttling from these workers. Moving a parent leaves its existing children in their old group.
> 2. **112.5 ms.** Four workers spend the 50 ms budget in 12.5 ms of wall time. They wait until 100 ms, then run the remaining 12.5 ms each.
> 3. **No.** The quota is a ceiling even on idle CPUs. Raise `cpu.max` (`200000 100000` allows 25 ms here) or reduce the CPU work.

### Novel Transfer Challenge

> [!question] Build an app and its helper  
> You must run an application and a metrics collector on one host, without a container tool. Requirements:
>
> - The collector reads the app's metrics at `127.0.0.1:9000`.
> - Neither can list the other's processes.
> - A collector memory leak must be contained at 64 MiB without the limit killing the app.
> - Restarting the app must not break the collector's connection path.
>
> Decide what is shared and what is separate, then **write the commands**. The programs are `/usr/local/bin/app` and `/usr/local/bin/collector`.

> [!check]- Answer & Why  
> **Design**
>
| Resource | Choice | Reason |
| --- | --- | --- |
| Network namespace | Shared, and named | Both use the same loopback |
| PID namespaces | Separate | Neither sees the other's processes |
| cgroups | Sibling groups | The 64 MiB limit applies only to the collector |
>
> **Shared setup**
>
> 
>
```bash
sudo ip netns add pod
sudo ip -n pod link set lo up

echo +memory | sudo tee /sys/fs/cgroup/cgroup.subtree_control
sudo mkdir /sys/fs/cgroup/pod
echo +memory | sudo tee /sys/fs/cgroup/pod/cgroup.subtree_control
sudo mkdir /sys/fs/cgroup/pod/app /sys/fs/cgroup/pod/collector
echo 64M | sudo tee /sys/fs/cgroup/pod/collector/memory.max
```
>
> **App (first terminal)**
>
> 
>
```bash
sudo sh -c 'echo $$ > /sys/fs/cgroup/pod/app/cgroup.procs
  exec ip netns exec pod unshare --pid --fork --mount-proc /usr/local/bin/app'
```
>
> **Collector (second terminal)**
>
> 
>
```bash
sudo sh -c 'echo $$ > /sys/fs/cgroup/pod/collector/cgroup.procs
  exec ip netns exec pod unshare --pid --fork --mount-proc /usr/local/bin/collector'
```
>
> **Why it works**
>
> - Each shell joins its group **before** starting the program, so every descendant inherits it.
> - `ip netns add` keeps the network namespace alive independently of either process. If the app had created it with `unshare --net`, a restart would create a new one. The collector would stay in the old one, and its `127.0.0.1` would no longer reach the app.
> - The `pod` group holds no processes of its own, so it can pass `memory` to its children.
> - A limit placed on `pod` itself would be shared, and hitting it could kill the app.
>
> **What this does not provide**
>
> - Both programs still run as host root and see the host's files. This is not a security boundary. Add user namespaces or unprivileged users, and separate root filesystems.
> - Each program is PID 1, so each needs a SIGTERM handler or an init in front of it.
