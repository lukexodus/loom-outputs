## Capabilities and System Call Filters

### Advance Organizer

You have built two kinds of walls so far. **Namespaces** control what a process can *see*, and **cgroups** control how much it can *use*. Neither one decides what a process is *allowed to ask the kernel to do*. This unit adds that control.

Two terms first:

- A **system call** (syscall) is a program's request for the kernel to do something on its behalf, such as open a file, claim a port or change a file's owner.
- A **port below 1024** is called a *privileged port*, because by default Linux does not let just any process listen on it.

| New idea | One-line meaning | Question it answers |
| --- | --- | --- |
| **Linux capabilities** | Root's powers, split into separate switches | *May this process do this privileged thing?* |
| **seccomp filtering** | A checklist the kernel applies to every system call a process makes | *May this process even make this request?* |
| **Least privilege** | Give a process only what its job needs | *Which switches and requests should stay on?* |

**Refresher (ch00.it01):** run experiments in your disposable lab VM, and snapshot it first.  
**Refresher (ch01.it08):** a user namespace maps IDs, so a process can be UID 0 inside while being an ordinary user outside.

### Entry Prediction

> [!question] Commit before reading on  
> You are root. You start a program with two restrictions: the "bind low ports" power is removed, and a filter refuses the system call named `chmod`.
>
> Predict whether each succeeds:
>
> 1. Listening on port 81
> 2. Giving a file to another user with `chown`
> 3. Running the command `chmod 600 f`

> [!check]- Answer & Why
>
> 1. **Fails.** The power needed for a low port is gone.
> 2. **Succeeds.** That is a different power, which you did not remove.
> 3. **Succeeds**, which surprises most people. The `chmod` *command* uses a system call named `fchmodat`, not the one named `chmod`. A filter matches system calls, not command names. You will reproduce this below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: remove one power from root

Open a root shell on the lab VM with `sudo -i`, then set up:

```bash
mkdir -p /tmp/caplab && chmod 755 /tmp/caplab && cd /tmp/caplab
BIND='import socket; s=socket.socket(); s.bind(("127.0.0.1",81)); print("bound port 81")'

python3 -c "$BIND"
setpriv --bounding-set=-net_bind_service python3 -c "$BIND"
```

`setpriv` changes privilege settings and then runs a program. The outputs are:

```text
bound port 81
PermissionError: [Errno 13] Permission denied     (last line of the error)
```

Both runs were UID 0. The only difference was one **capability**, `CAP_NET_BIND_SERVICE`.

Now look at the switches themselves:

```bash
grep -E 'CapEff|CapBnd' /proc/self/status
setpriv --bounding-set=-net_bind_service grep -E 'CapEff|CapBnd' /proc/self/status
```

The first command typically shows `000001ffffffffff` (the exact value depends on the kernel). The second shows `000001fffffffbff`. Each bit in this hexadecimal number is one capability, and bit 10 (value `0x400`) is now off.

- **CapEff** (effective set): the powers the kernel checks right now.
- **CapBnd** (bounding set): the ceiling on powers that can be gained when running further programs.

`setpriv` lowered the ceiling, then ran the program. When root runs a new program, the kernel recalculates its powers under that ceiling, so the new program starts without the bit.

#### Representational: a few switches

| Capability | Lets a process | Typical need |
| --- | --- | --- |
| `CAP_NET_BIND_SERVICE` | Listen on ports below 1024 | Web server on port 80 |
| `CAP_CHOWN` | Change who owns a file | Setup tools |
| `CAP_DAC_OVERRIDE` | Bypass most read/write/execute bit checks | Rarely justified |
| `CAP_KILL` | Signal other users' processes | Process supervisors |
| `CAP_NET_ADMIN` | Change interfaces, routes, NAT | Network tooling |
| `CAP_SYS_TIME` | Set the system clock | Time synchronisation |
| `CAP_SYS_ADMIN` | Mount, set hostname, and much else | A very broad grab-bag; treat it as close to full root |

#### Concrete: filter a system call

Capabilities cover privileged powers only. Changing the mode of *your own* file needs no capability. To block that, you filter the system call.

Save this as `deny.py`. You only need to be able to audit it:

```python
import ctypes, errno, os, sys

lib = ctypes.CDLL("libseccomp.so.2")   # a system library that builds filters
lib.seccomp_init.restype = ctypes.c_void_p
lib.seccomp_init.argtypes = [ctypes.c_uint32]
lib.seccomp_syscall_resolve_name.argtypes = [ctypes.c_char_p]
lib.seccomp_rule_add.argtypes = [ctypes.c_void_p, ctypes.c_uint32, ctypes.c_int, ctypes.c_uint]
lib.seccomp_load.argtypes = [ctypes.c_void_p]

ALLOW = 0x7FFF0000
FAIL = 0x00050000 | errno.EPERM        # refuse with "Operation not permitted"
KILL = 0x80000000                      # end the offending thread

action = KILL if sys.argv[1] == "kill" else FAIL
names = sys.argv[2].split(",")
command = sys.argv[3:]

rules = lib.seccomp_init(ALLOW)        # default: allow everything
for name in names:                     # exceptions: the listed syscalls
    number = lib.seccomp_syscall_resolve_name(name.encode())
    assert lib.seccomp_rule_add(rules, action, number, 0) == 0, name
assert lib.seccomp_load(rules) == 0    # the kernel now enforces the list
os.execvp(command[0], command)         # run the command under the filter
```

#### Worked Example: three runs

```bash
touch f; chmod 644 f
FAMILY=chmod,fchmod,fchmodat,fchmodat2

python3 deny.py fail chmod   chmod 600 f; stat -c %a f
python3 deny.py fail $FAMILY chmod 640 f; stat -c %a f
python3 deny.py kill $FAMILY chmod 640 f; echo $?
```

| Run | What you see | Causal reason |
| --- | --- | --- |
| 1 | Mode becomes `600` | The command used `fchmodat`, which was still allowed |
| 2 | `Operation not permitted`, mode stays `600` | All four related syscalls are refused, even for root with every capability |
| 3 | `Bad system call`, status `159` | The kernel killed the process with signal SIGSYS (31), and the shell reports $128 + 31 = 159$ |

Compare run 3 with the cgroup OOM kill: $128 + 9 = 137$. The same arithmetic tells you *which* signal ended a process.

#### Faded Example

> [!question] Fill in the blanks, then run it
>
> 
>
```bash
python3 deny.py fail $FAMILY sh -c 'chmod 600 f; echo $?'
```
>
> The filter was loaded by Python, but `chmod` here is started by a new shell. The `chmod` will ______ and print status ______, because a filter is ______ by child processes and survives ______.

> [!check]- Answer & Why  
> It will **fail** and print **1**, because a filter is **inherited** by child processes and survives **exec** (running a new program). Once loaded, a process cannot remove its filter. It can only add further restrictions. Without this rule, any program could escape by starting another one.

#### Abstract: the invariant

A request succeeds only if **every gate** lets it through.

```mermaid
flowchart TD
    A[Process makes a system call] --> B{Gate 1: seccomp filter allows it?}
    B -- no --> C[Error returned, or process killed]
    B -- yes --> D{Gate 2: ownership and mode bits permit it?}
    D -- yes --> G[Operation proceeds]
    D -- no, or the action is privileged --> E{Needed capability in effective set, in the right user namespace?}
    E -- yes --> G
    E -- no --> F[Permission error]
```

**Invariant:** a capability cannot unlock a filtered system call, and an allowed system call does not grant a missing capability.

**Boundary:** these are not the only gates. A read-only mount or a security module (AppArmor, SELinux) can still refuse a request that passes both.

### First-Principles Mechanism & Misconceptions

#### Why split root at all?

Every privileged check in the kernel once amounted to "is this UID 0?" A web server that only needed port 80 therefore received the power to do everything. If an attacker took control of it, they got everything too. Capabilities replace that single question with a specific one at each check, such as "does this caller hold `CAP_CHOWN`?"

#### Misconception 1: "Root is all or nothing, so dropping capabilities changes little"

> [!question] Predict  
> You remove **every** capability but stay UID 0. Which of these still work?  
> (a) `chown` a root-owned file to another user (b) read another user's mode-`600` file (c) append to a root-owned mode-`644` file

> [!check]- Answer & Why  
> Only **(c)** works.

**Refute it yourself:**

```bash
touch a b rootfile
echo secret > b; chown 65534:65534 b; chmod 600 b   # 65534 is "nobody"
chmod 644 rootfile
NOCAPS="setpriv --inh-caps=-all --bounding-set=-all"

$NOCAPS chown 65534 a                      # Operation not permitted
$NOCAPS cat b                              # Permission denied
$NOCAPS sh -c 'echo hi >> rootfile'        # succeeds
```

**Repair:** "root" is two separate things.

1. **A set of capabilities.** Removing them changes a great deal.
2. **An identity, UID 0**, which *owns* most system files. Removing capabilities does not change ownership, so the owner's write bit still applies.

So do both: run as a non-root user **and** hold only the capabilities you need.

A non-root process normally has an empty effective set. To hand it exactly one power, Linux uses an **ambient** capability, one that carries across into the program being run:

```bash
setpriv --reuid=65534 --regid=65534 --clear-groups \
  --inh-caps=+net_bind_service --ambient-caps=+net_bind_service \
  python3 -c "$BIND"          # bound port 81
```

#### Misconception 2: "Namespaces alone make a container a secure sandbox"

> [!question] Predict  
> Root starts a process in new UTS, PID, network, mount and IPC namespaces, with no user namespace. How many capabilities does it have?

> [!check]- Answer & Why  
> **All of them.** Creating namespaces changes what the process sees. It does not switch off any capability.

**Refute it yourself:**

```bash
unshare --uts --pid --net --mount --ipc --fork --mount-proc grep CapEff /proc/self/status
```

The mask is still full. Some things also have no namespace in your list to scope them. The system clock that `date -s` sets is shared, and so are the loaded kernel modules.

**Repair:** each mechanism closes a different door.

| Mechanism | Limits |
| --- | --- |
| Namespaces | What the process can see and name |
| cgroups | How much CPU and memory it can use |
| Capabilities | Which privileged actions it may perform |
| seccomp | Which system calls it can make |

Even with all four, processes **share one kernel**. A kernel bug reachable through an allowed system call can still break out. When you run code you do not trust, a virtual machine is the stronger boundary.

#### Boundary conditions

- **The low-port threshold is a setting.** It is stored in `/proc/sys/net/ipv4/ip_unprivileged_port_start`. Some container setups set it to `0`, and then no capability is needed to listen on port 81.
- **Removal is not undo.** A port already bound stays usable after the process gives up the capability.
- **A filter cannot read file paths.** It sees the syscall number and raw argument values, not the text they point to. "May open the config but not the password file" is a job for permissions and mount namespaces.
- **Deny-lists leak.** Run 1 showed this. Production filters usually use an **allow-list**: refuse by default and permit what is needed.
- **Do not assume a filter is on.** Check the `Seccomp:` line in `/proc/<PID>/status`: `0` means none and `2` means filtering.

### Contrasting Cases

|  | Case A: capability missing | Case B: syscall filtered | Non-example |
| --- | --- | --- | --- |
| Situation | Non-root process listens on port 81 | Root runs `chmod` with the family blocked | Server starts on a port already in use |
| Error | `Permission denied` | `Operation not permitted` or `Bad system call` | `Address already in use` |
| Would full capabilities fix it? | Yes | **No** | No |
| Cause | A privilege check | The request is rejected at entry | A resource conflict, not a privilege limit |

The error text alone does not identify the gate, because a filter can return the same "Operation not permitted" as a failed capability check. Inspect `CapEff` and `Seccomp` in the process's status file.

#### Least privilege, worked through

**Service:** a web API that listens on port 80, reads its own config file, calls a database and logs to standard output.

| Operation | Capability needed? | Why |
| --- | --- | --- |
| Listen on port 80 | `CAP_NET_BIND_SERVICE` | Low port |
| Read its own config | None | The service user owns it, or its group can read it |
| Connect to the database | None | Outgoing connections are not privileged |
| Write logs to stdout | None | The descriptor is already open |

**Minimum:** a non-root user with one capability. In a service unit file:

```ini
[Service]
ExecStart=/usr/local/bin/webapi
User=webapi
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=yes
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```

`NoNewPrivileges` stops the service and its children from gaining privileges by running another program. `@system-service` is systemd's predefined allow-list of calls that ordinary services commonly use.

**Better still:** listen on port 8080 and let destination NAT publish it as port 80. The service then needs **no capability**, so both capability lines can be `CapabilityBoundingSet=` with an empty value and no ambient line.

The method is to start with nothing, add only what a named operation requires, then test every path, including rare ones such as shutdown and error handling.

> [!question] Faded Example: a backup agent  
> It runs as a non-root user, must **read** every file under `/home`, and sends the data to a server on port 9000.
>
> Capability: ______. Is `CAP_NET_BIND_SERVICE` needed? ______, because ______.

> [!check]- Answer & Why  
> **`CAP_DAC_READ_SEARCH`**, which bypasses permission checks for reading files and entering directories. **No**, `CAP_NET_BIND_SERVICE` is not needed, because the agent makes an outgoing connection and does not listen on a low port.
>
> `CAP_DAC_OVERRIDE` would be wrong because it also allows writing. The chosen capability is still powerful: a compromised agent could read every secret it can reach, so limit which files are visible to it.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why can a root process with every capability still fail to make a system call?

> [!check]- Answer & Why  
> The seccomp filter is applied when the system call enters the kernel, before the operation's own permission and capability checks. A refused request never reaches the point where capabilities would matter.

> [!question] 2. Discrimination  
> Name the likely mechanism in each:  
> (a) A process exits with status `159`.  
> (b) Root's `chown` is refused. `Seccomp: 0`, and bit 0 of `CapEff` is off.  
> (c) A process exits with status `137` shortly after its memory use reached `memory.max`.

> [!check]- Answer & Why  
> (a) **A seccomp kill** is the likely cause: $159 = 128 + 31$, which is SIGSYS. Confirm it in the kernel log, since another sender could deliver the same signal.  
> (b) **A missing capability.** Bit 0 is `CAP_CHOWN`, and no filter is active.  
> (c) **A cgroup OOM kill**: $137 = 128 + 9$, SIGKILL. This is a resource limit, not a privilege restriction.

> [!question] 3. Novel transfer  
> A metrics program runs as root. It reads general system statistics from `/proc` and serves them on port 9100. A colleague proposes adding `CAP_SYS_ADMIN` "to be safe". State the minimum privileges and justify them.

> [!check]- Answer & Why  
> Run it as a **non-root user with no capabilities**. General statistics in `/proc` are readable by ordinary users, and port 9100 is above 1023. Add an allow-list filter and no-new-privileges. `CAP_SYS_ADMIN` matches no operation the program performs and would greatly widen the damage from a compromise. If a particular statistic is refused, identify that exact operation before granting anything.

> [!question] 4. Spiral link (ch01.it08)  
> A process is UID 0 in a new user namespace and a new UTS namespace created with it. Its `CapEff` is full. Predict the result of (a) changing the hostname and (b) setting the system clock.

> [!check]- Answer & Why  
> (a) **Succeeds**, and only the new UTS namespace sees the change. (b) **Fails** with "Operation not permitted". Capabilities count only over things belonging to that user namespace and its descendants. The new UTS namespace belongs to it, while the system clock does not.
>
> Verify from your root shell:
>
> 
>
```bash
unshare --user --map-root-user --uts sh -c 'hostname demo; hostname; date -s 2000-01-01'
hostname
```

### Retention Anchors

**Primitives**

- Capability: one separable piece of root's power.
- Effective set: checked now. Bounding set: ceiling for later programs.
- seccomp: a per-process system call filter, inherited and not removable.
- Least privilege: each grant must match a named operation.

**Causal edges**

- Filter refuses the call → capabilities are never consulted.
- Capability removed → the matching privileged operation fails, while ordinary owner access remains.
- New namespaces → different view, same capabilities (a new *user* namespace changes where they apply).

**Refuted**

- ✗ "Root is all or nothing." → Capabilities and UID 0 are separate; restrict both.
- ✗ "Namespaces make a secure sandbox." → Add capability limits, filters and cgroups, and remember the kernel is still shared.
- ✗ "Blocking `chmod` blocks the `chmod` command." → Filters match system calls, and several calls can do the same job.
