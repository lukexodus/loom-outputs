## Build a Container by Hand

### Advance Organizer

**Goal:** starting from empty files, put a small web service inside a container that you assemble yourself, check each protection, and remove every trace afterwards.

**When this applies:** use this procedure to learn or debug what a container is made of. It is a teaching build, not a safe place to run untrusted code.

**Two new ideas:**

- **Assembly order:** some isolation steps only work, or only protect you, if they happen before others.
- **Lifecycle and teardown:** a container is created, runs, stops, and is removed. *Teardown* means removing what you created.

**What you reuse:**

| Earlier unit | One-line refresher |
| --- | --- |
| Small HTTP service | A program listens on a port and runs a handler for each request. |
| Swapping the root | `pivot_root` makes a prepared directory become `/`. |
| PID namespaces | The first process in a new PID namespace is PID 1, with special signal rules. |
| Bridges, NAT, ports | A veth pair is a virtual cable, and destination NAT forwards a host port through it. |
| Memory limits | A cgroup that exceeds `memory.max` and cannot reclaim enough gets a process OOM-killed (exit status 137). |
| CPU limits | `cpu.max` gives a quota of CPU time per period. |
| Capabilities, seccomp | Capabilities split root's powers; seccomp filters *system calls* (requests from a program to the kernel). |
| overlayfs | A read-only lower directory plus a writable upper directory appear as one merged directory. |

**Lab setup:** an Ubuntu 24.04 lab VM, with no Docker or extra firewall tool installed. Take a snapshot first.

---

> [!question] Entry Prediction  
> A first draft of a script does these steps in this order:
>
> 1. Give up all capabilities.
> 2. Mount the overlay.
> 3. Create a cgroup and set a memory limit.
> 4. Start the service launcher, which immediately creates the service as a child process. Then move the *launcher* into the cgroup.
>
> Which step fails with an error? Which step fails *silently*? After the service exits, what is still on the machine?

> [!check]- Answer & Why
>
> - **Step 2 fails with an error.** Mounting needs a capability that step 1 threw away.
> - **Step 4 fails silently.** A child starts in its parent's cgroup *at the moment it is created*. Moving the parent later does not move the child, so the service has no memory limit.
> - **Leftovers:** had the mount succeeded, the overlay mount, the cgroup directory, and the files in the upper directory would all remain. A process exiting does not delete them.

---

### Conceptual Why + Worked Example

#### The picture

A container is a host process with several restrictions around it. Some restrictions are prepared **from outside** before the process exists. Others the process applies **to itself**, just before it becomes your service.

```mermaid
flowchart TD
    subgraph HOST["Outside: prepare (run.sh)"]
        T["Register teardown"] --> F["Mount overlay root"]
        F --> C["Create cgroup and write limits"]
        C --> N["Create network namespace, veth, port rule"]
        N --> J["Launcher joins the cgroup"]
    end
    J --> E["Enter network namespace, create mount, UTS, PID namespaces"]
    subgraph IN["Inside: confine (inner.sh, running as PID 1)"]
        E --> P["Set hostname, pivot_root, mount /proc"]
        P --> K["Drop capabilities"]
        K --> S["Load seccomp filter"]
        S --> A["exec the service"]
    end
```

#### One-time preparation: a root filesystem

`debootstrap` is a tool that downloads a small Ubuntu root filesystem into an ordinary directory. It will be your overlay's lower directory.

```bash
sudo apt-get update && sudo apt-get install -y debootstrap curl
sudo mkdir -p /srv/handmade
sudo debootstrap --variant=minbase --components=main,universe \
  --include=python3,python3-seccomp \
  noble /srv/handmade/base http://archive.ubuntu.com/ubuntu/
```

On an ARM machine, replace the address with `http://ports.ubuntu.com/ubuntu-ports/`.

Now make a folder such as `~/handmade` and create the six files below in it.

[Unverified] These scripts are written for Ubuntu 24.04 but were not executed while this unit was authored. Run them only in the lab VM.

#### File 1: `config.sh`, the names used by both setup and teardown

```bash
NAME=handmade
LAB=/srv/handmade
CG=/sys/fs/cgroup/$NAME
NS_FILE=/run/netns/$NAME
VETH_HOST=veth-host
VETH_CT=veth-ct
HOST_IP=10.200.0.1
CT_IP=10.200.0.2
HOST_PORT=8080
CT_PORT=8000
# A list (bash "array") holding one firewall rule, so add and delete match exactly
PUBLISH=(PREROUTING -p tcp -m addrtype --dst-type LOCAL --dport "$HOST_PORT"
         -j DNAT --to-destination "$CT_IP:$CT_PORT")
```

The rule says: TCP traffic arriving for this VM on port 8080 goes to the container's port 8000.

#### File 2: `app.py`, the service

```python
import signal, socket, sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = f"hello from {socket.gethostname()}\n".encode()
        self.send_response(200)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

def stop(signum, frame):
    print("SIGTERM received, exiting", flush=True)
    sys.exit(0)

# Required: PID 1 ignores a SIGTERM it has no handler for
signal.signal(signal.SIGTERM, stop)
print("listening on port 8000", flush=True)
# 0.0.0.0 = all interfaces, so traffic from the veth can reach it
ThreadingHTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

#### File 3: `lockdown.py`, the system call filter

```python
import errno, os, sys
import seccomp

rules = seccomp.SyscallFilter(defaction=seccomp.ALLOW)
for name in ["mount", "umount2", "pivot_root", "unshare", "setns"]:
    rules.add_rule(seccomp.ERRNO(errno.EPERM), name)  # "not permitted"
rules.load()
os.execvp(sys.argv[1], sys.argv[1:])  # become the next program; filter stays
```

This is a short *deny list*: everything is allowed except the named calls. Production filters are usually much stricter.

#### File 4: `inner.sh`, confinement from inside

```bash
#!/usr/bin/env bash
set -euo pipefail
ROOT=$1

hostname handmade                 # affects only the new UTS namespace
mount --make-rprivate /           # keep mount changes from spreading to the host

mkdir -p "$ROOT/.oldroot"
cd "$ROOT"
pivot_root . .oldroot             # merged directory becomes /
cd /
mount -t proc proc /proc          # /proc for THIS PID namespace
umount -l /.oldroot               # -l: detach now, release when no longer in use
rmdir /.oldroot

# All privileged work is finished, so lock down and become the service
exec setpriv --bounding-set=-all --inh-caps=-all --no-new-privs \
  python3 /srv/lockdown.py python3 /srv/app.py
```

`setpriv` is a standard command that changes a process's privileges and then runs a program. Here it empties the capability sets. `--no-new-privs` stops later programs from gaining privileges.

Each `exec` replaces the current program while keeping the same process. So the service ends up as **PID 1**.

#### File 5: `run.sh`, preparation and launch

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"              # work from the folder holding this script
source ./config.sh

[[ $EUID -eq 0 ]] || { echo "run with sudo" >&2; exit 1; }
# Refuse to touch resources that already exist
[[ ! -e $CG && ! -e $NS_FILE ]] || { echo "leftovers: run teardown.sh" >&2; exit 1; }

# Remember the host setting we are about to change
cat /proc/sys/net/ipv4/ip_forward > "$LAB/ip_forward.before"

# Register teardown BEFORE creating anything else
trap 'bash ./teardown.sh' EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

# 1. Filesystem
mkdir -p "$LAB/upper/srv" "$LAB/upper/etc" "$LAB/work" "$LAB/merged"
cp app.py lockdown.py "$LAB/upper/srv/"
# Lets the server look up its own name without waiting on DNS
echo "127.0.0.1 localhost $NAME" > "$LAB/upper/etc/hosts"
mount -t overlay overlay \
  -o "lowerdir=$LAB/base,upperdir=$LAB/upper,workdir=$LAB/work" "$LAB/merged"

# 2. Limits: 128 MiB, no swap, half of one CPU
echo "+cpu +memory" > /sys/fs/cgroup/cgroup.subtree_control
mkdir "$CG"
echo 128M > "$CG/memory.max"
echo 0 > "$CG/memory.swap.max"
echo "50000 100000" > "$CG/cpu.max"

# 3. Network
ip netns add "$NAME"              # a named namespace can exist with no process
ip link add "$VETH_HOST" type veth peer name "$VETH_CT"
ip link set "$VETH_CT" netns "$NAME"
ip addr add "$HOST_IP/24" dev "$VETH_HOST"
ip link set "$VETH_HOST" up
ip -n "$NAME" addr add "$CT_IP/24" dev "$VETH_CT"
ip -n "$NAME" link set "$VETH_CT" up
ip -n "$NAME" link set lo up
ip -n "$NAME" route add default via "$HOST_IP"
sysctl -qw net.ipv4.ip_forward=1  # sysctl changes a kernel setting
iptables -t nat -A "${PUBLISH[@]}"

# 4. Launch: join the cgroup first, so every later child inherits it
(
  echo "$BASHPID" > "$CG/cgroup.procs"     # BASHPID = this subshell's PID
  exec nsenter --net="$NS_FILE" \
    unshare --mount --uts --pid --fork \
    bash ./inner.sh "$LAB/merged"
) &
wait $!                           # $! = PID of the job just started
```

The CPU limit is $50{,}000 / 100{,}000 = 0.5$ of one CPU.

#### File 6: `teardown.sh`, removal

```bash
#!/usr/bin/env bash
set -u                            # no -e: one failed step must not skip the rest
cd "$(dirname "$0")"
source ./config.sh

# 1. Processes: ask, wait up to about 5 s, then force
if [[ -d $CG ]]; then
  for pid in $(cat "$CG/cgroup.procs"); do kill -TERM "$pid" 2>/dev/null; done
  for _ in {1..50}; do
    [[ -z $(cat "$CG/cgroup.procs" 2>/dev/null) ]] && break
    sleep 0.1
  done
  echo 1 > "$CG/cgroup.kill"      # SIGKILL everything still in the cgroup
  grep '^oom_kill ' "$CG/memory.events"    # save evidence before deleting it
  for _ in {1..50}; do rmdir "$CG" 2>/dev/null && break; sleep 0.1; done
fi

# 2. Network
iptables -t nat -D "${PUBLISH[@]}" 2>/dev/null
ip link del "$VETH_HOST" 2>/dev/null
ip netns del "$NAME" 2>/dev/null
[[ -f $LAB/ip_forward.before ]] &&
  sysctl -qw "net.ipv4.ip_forward=$(cat "$LAB/ip_forward.before")"

# 3. Filesystem: delete only after the unmount is confirmed
mountpoint -q "$LAB/merged" && umount "$LAB/merged"
if ! mountpoint -q "$LAB/merged"; then
  rm -rf "${LAB:?}/upper" "${LAB:?}/work" "${LAB:?}/merged"
  rm -f "$LAB/ip_forward.before"
fi
```

`${LAB:?}` makes the command stop if `LAB` is empty, which protects you from deleting `/upper` by mistake.

#### Run and verify

In terminal 1:

```bash
sudo bash run.sh
```

In terminal 2:

```bash
curl http://10.200.0.2:8000       # expect: hello from handmade
PID=$(pgrep -f '^python3 /srv/app.py')
grep -E 'NSpid|CapEff|NoNewPrivs|^Seccomp:' /proc/$PID/status
cat /proc/$PID/cgroup             # expect: 0::/handmade
```

| Expected field | What it shows |
| --- | --- |
| `NSpid: <number> 1` | One process: an ordinary PID on the host, PID 1 inside |
| `CapEff: 0000000000000000` | No capabilities in effect |
| `NoNewPrivs: 1` | It cannot gain privileges through later programs |
| `Seccomp: 2` | A system call filter is active |

To test the published port, run `curl http://<VM address>:8080` from **another** machine that can reach the VM.

Press Ctrl-C in terminal 1, then confirm the removal:

```bash
ip netns list                     # no "handmade"
ls -d /sys/fs/cgroup/handmade     # No such file or directory
grep handmade /proc/mounts        # no output
sudo iptables -t nat -S PREROUTING    # no rule for port 8080
```

#### Misconception: "Container software uses secret kernel features"

You just reached every mechanism with ordinary tools:

| Protection | What you used |
| --- | --- |
| Separate filesystem | `mount`, `pivot_root` |
| Separate views | `unshare`, `nsenter`, `ip netns` |
| Resource limits | `mkdir` and `echo` in `/sys/fs/cgroup` |
| Network path | `ip`, `iptables` |
| Fewer privileges | `setpriv`, a few lines of Python |

Container software such as Docker asks the same kernel for these things. What it adds is automation, bookkeeping, and stricter defaults.

#### The general rule: assembly order

Now generalize from the scripts. Ask of each step: **what must already be true, and what happens if it is not?**

| Order | Why | If reversed |
| --- | --- | --- |
| Overlay before `pivot_root` | The new root must exist as a mount point | Error |
| Private mounts before `pivot_root` | The kernel rejects shared mounts here | Error |
| Join cgroup before creating children | Membership is inherited at creation | **Silent:** no limit |
| Mount `/proc` after entering the PID namespace | `/proc` reflects the namespace it was mounted for | **Silent:** shows host processes |
| Mounts before dropping capabilities | Mounting needs privilege | Error |
| Mounts before the seccomp filter | The filter blocks `mount` | Error |
| Limits and network before launch | The service never runs unlimited or unconnected | Brief gap |

The short form is **prepare → join → enter → lock → run**.

#### The general rule: lifecycle and teardown

```mermaid
stateDiagram-v2
    [*] --> Prepared: host resources created
    Prepared --> Running: process launched
    Running --> Stopped: last process exits
    Stopped --> Removed: teardown deletes resources
    Prepared --> Removed: a setup step fails
    Removed --> [*]
```

**Stopped is not removed.** What disappears by itself depends on what is holding it.

| Resource | Gone when the last process exits? |
| --- | --- |
| Unnamed PID, UTS, and mount namespaces | Yes |
| Mounts made inside the mount namespace, such as `/proc` | Yes |
| Named network namespace and its veth pair | No, the name keeps it alive |
| Cgroup directory | No |
| Overlay mount made on the host | No |
| Files in the upper directory | No |
| Firewall rule and `ip_forward` setting | No |

Teardown therefore **stops processes first**, then removes what the host still holds. It is *idempotent* (safe to run twice), and it works after a half-finished setup.

The one change left in place is enabling the CPU and memory controllers, which the system normally has on already.

---

### Faded Example

The service now needs two additions. Fill in every blank before opening the key.

**A. Outbound connections.** Traffic leaving the container must use the VM's address as its source. The rule is given:

```bash
# config.sh
EGRESS=(POSTROUTING -s "$CT_IP/32" ! -o "$VETH_HOST" -j MASQUERADE)
# run.sh, in the network section
______________________________
# teardown.sh, in the network section
______________________________
```

**B. A private scratch `/tmp`** held in memory (a `tmpfs` filesystem), limited to 16 MiB:

```bash
# inner.sh: after which line, and before which line?
mount -t ______ -o size=16m tmpfs ______
# teardown.sh
______________________________
```

> [!question] Fill the blanks  
> Write the missing lines, give the position of the `inner.sh` line, and explain why A and B need different teardown.

> [!check]- Answer & Why  
> **A**
>
> 
>
```bash
iptables -t nat -A "${EGRESS[@]}"               # run.sh, before launch
iptables -t nat -D "${EGRESS[@]}" 2>/dev/null   # teardown.sh
```
>
> The rule lives in the **host's** network namespace. No process of the container holds it, so only an explicit delete removes it. This gives access by IP address. Looking up names would also need a suitable `/etc/resolv.conf` in the container.
>
> **B**
>
> 
>
```bash
mount -t tmpfs -o size=16m tmpfs /tmp
```
>
> Put it after `pivot_root` and `cd /`, and before `exec setpriv`. Earlier, `/tmp` would mean the host's `/tmp`. Later, both the missing capability and the filter would block the mount.
>
> **No teardown line is needed.** The mount exists only in the container's mount namespace, so it disappears with the last process. Data stored there also counts toward the cgroup's memory limit.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| `run.sh` receives SIGKILL | Its trap cannot run, and the container may keep running | Run `sudo bash teardown.sh` |
| VM powers off | Running kernel state is lost, but files in `upper` remain | Run `teardown.sh` to delete them |
| You start a second copy | The guard refuses because names collide | Give each its own names, addresses, and port; a bridge can join them |
| `curl` to port 8080 from the VM itself fails | Locally created traffic does not pass `PREROUTING` | Use `10.200.0.2:8000` locally |
| Another firewall blocks forwarding | The published port does not respond | Add matching allow rules and their removal |
| The service starts child processes | As PID 1 it may inherit zombies | It must reap them |
| Exit status 137 | The process got SIGKILL, from OOM *or* something else | Check the printed `oom_kill` count |

**Security limit:** this build has no user namespace, so UID 0 inside is UID 0 on the host. Dropping capabilities does not change file ownership checks. For example, some kernel settings under `/proc/sys` may still be writable and affect the whole machine. The kernel is also shared. **Do not run untrusted code in it.**

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted build  
> Close the worked example. From blank files, run a one-time job, `report.py`, in a container. The job prints its hostname and exits with status 3. Requirements:
>
> - An overlay root on the same `base` directory
> - A 64 MiB memory limit with no swap, and a quarter of one CPU
> - No connection to any outside network
> - No capabilities, and no way to gain new privileges
> - The script itself exits with status 3
> - Nothing is left behind, even if a setup step fails
>
> Write the scripts, then list the commands that prove the cleanup worked.

> [!check]- Answer & Why  
> `report.py`:
>
> 
>
```python
import socket, sys
print(socket.gethostname(), flush=True)
sys.exit(3)
```
>
> `job-inner.sh`:
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
hostname job
mount --make-rprivate /
mkdir -p "$1/.oldroot"
cd "$1"
pivot_root . .oldroot
cd /
mount -t proc proc /proc
umount -l /.oldroot
rmdir /.oldroot
exec setpriv --bounding-set=-all --inh-caps=-all --no-new-privs \
  python3 /srv/report.py
```
>
> `job.sh`:
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname ''$0")"
LAB=/srv/handmade
JOB=$LAB/job
CG=/sys/fs/cgroup/handmade-job
[[ $EUID -eq 0 ]] || { echo "run with sudo" >&2; exit 1; }
[[ ! -e $CG && ! -e $JOB ]] || { echo "leftovers exist" >&2; exit 1; }

cleanup() {
  set +e
  if [[ -d $CG ]]; then
    echo 1 > "$CG/cgroup.kill"
    for _ in {1..50}; do rmdir "$CG" 2>/dev/null && break; sleep 0.1; done
  fi
  mountpoint -q "$JOB/merged'' && umount ''$JOB/merged"
  mountpoint -q "$JOB/merged'' || rm -rf ''${JOB:?}"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

mkdir -p "$JOB/upper/srv'' ''$JOB/work" "$JOB/merged"
cp report.py "$JOB/upper/srv/"
mount -t overlay overlay \
  -o "lowerdir=$LAB/base,upperdir=$JOB/upper,workdir=$JOB/work'' ''$JOB/merged"

echo "+cpu +memory" > /sys/fs/cgroup/cgroup.subtree_control
mkdir "$CG"
echo 64M > "$CG/memory.max"
echo 0 > "$CG/memory.swap.max"
echo "25000 100000" > "$CG/cpu.max"

(
  echo "$BASHPID'' > ''$CG/cgroup.procs"
  exec unshare --mount --uts --pid --net --fork bash ./job-inner.sh "$JOB/merged"
) &
wait $!
```
>
> Check:
>
> 
>
```bash
sudo bash job.sh; echo $?                      # job, then 3
ls -d /sys/fs/cgroup/handmade-job /srv/handmade/job   # neither exists
grep handmade/job /proc/mounts                 # no output
```
>
> **Why:** `unshare --net` creates a new, unconnected network namespace. It needs no name, veth, or firewall rule, so there is no network teardown. `wait` passes on the job's exit status, and the cleanup function does not replace it. A seccomp filter would be a welcome extra, though it was not required.

> [!question] 2. Transfer: "Every cleanup command succeeded"  
> A teammate's teardown runs only these commands while the service is still running:
>
> 
>
```bash
ip netns del handmade
umount /srv/handmade/merged
rm -rf /srv/handmade/upper /srv/handmade/work
```
>
> All three report success, yet `curl http://10.200.0.2:8000` still answers. Explain why, and state the correct fix.

> [!check]- Answer & Why
>
> - `ip netns del` removed only the **name**. The running process still holds the network namespace, so the veth pair and service still work.
> - The host's `umount` removed only the **host's** view of the overlay. The container's mount namespace has its own, so the filesystem is still in use.
> - Deleting `upper` and `work` underneath a live overlay is unsafe, and the behavior is not defined.
> - The cgroup, firewall rule, and forwarding setting were never touched.
>
> **Fix:** stop every process first, using the cgroup to find them all and force any that remain. Then remove the rule, network, mount, directories, and cgroup, and restore the forwarding setting. Success from a removal command does not prove that the thing is gone, so verify it.

**You pass** if your build in question 1 meets all six requirements without copying, and your answer to question 2 identifies the still-running process as the cause.

---

### Retention Anchors

**Decision triggers**

| When you see... | Think... |
| --- | --- |
| "Not permitted" during setup | Did privileges get dropped or filtered too early? |
| A limit that has no effect | Is the *service's* PID in that cgroup? |
| Host processes visible inside | Was `/proc` mounted for the new PID namespace? |
| A resource surviving after removal | What process or name still holds it? |
| A failed restart with "already exists" | Teardown did not finish |

**Invariants**

- Prepare → join → enter → lock → run.
- Stop processes before removing what they use.
- Every host-side create needs a matching remove.
- Register teardown before creating the things it removes.

**Error traps**

- "The process exited, so the container is gone."
- "No error message means the protection is active." Check `/proc/<PID>/status` and `/proc/<PID>/cgroup`.
- "It is in a container, so root inside is harmless."
