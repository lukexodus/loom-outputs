## PID Namespaces and PID 1

### Advance Organizer

**Where you are:** Chapter 1, Kernel Isolation. You have given a process its own hostname (UTS namespace) and its own mount list (mount namespace). Now you give it its own **process numbering**.

**Refreshers:**

- **Mount namespaces:** each one has its own list of mounts, so a mount made privately inside one does not appear in the others.
- **Processes and signals:** a *signal* is a short notice the kernel delivers to a process. The process either runs a function it registered for it (a *handler*) or gets the default action, which for SIGTERM is normally to die.

**Problem solved:** a containerized service needs to see only its own processes, stop cleanly when asked, and leave nothing behind when it exits.

**Lab setup:** use your snapshot lab VM and open a root shell with `sudo -i`. The outputs below were observed on Linux 6.18.44, util-linux 2.39.3, `dash` as `sh`, and Python 3.12.3. Your PIDs will differ.

> [!question] Entry Prediction  
> You run `unshare --pid --fork --mount-proc sleep 300`. Inside its new numbering, `sleep` is process number 1. From a second root shell you send it `kill -TERM`. `sleep` registers no handler.
>
> Which happens: **(a)** it dies, **(b)** it keeps running and `kill` reports an error, or **(c)** it keeps running and `kill` reports success? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c).** The first process of a PID namespace is protected. A signal it has no handler for is discarded, and `kill` still returns 0. So "kill succeeded" does not mean "the process received it". Step 3 traces this.

---

### Concrete-to-Abstract Model

#### Step 1: One process, two numbers

```bash
unshare --pid --fork --mount-proc sleep 300 &
U=$!                  # PID of unshare itself
sleep 1               # give it time to start
C=$(pgrep -P $U)      # unshare's child, as the host numbers it
grep -E '^(Name|NSpid)' /proc/$C/status
```

```text
Name:   sleep
NSpid:  444     1
```

The same `sleep` is **444** outside and **1** inside. Leave it running for Step 3.

A **PID namespace** is a separate table of process numbers. Numbering in a new one starts at 1, and namespaces form a tree. A process can see those in its own namespace and in descendant namespaces, but not those in ancestor namespaces. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

```mermaid
flowchart TB
    subgraph HOST["Host PID namespace"]
        SH["your root shell"] -->|starts| U["unshare, host PID 442"]
        subgraph CHILD["Child PID namespace"]
            P["sleep<br/>host PID 444<br/>inside PID 1"]
        end
        U -->|forks| P
    end
```

**Why `--fork` is required.** A process's PID namespace is fixed when it is created. Asking for a new PID namespace therefore affects only children created afterwards, not the caller. `--fork` makes `unshare` create a child and run your program there. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

Without it, the shell stays in the old namespace and its *first child* becomes PID 1:

```bash
unshare --pid sh -c 'echo "me=$$"; /bin/true; echo first=$?; /bin/true'
```

```text
me=427
first=0
sh: 1: Cannot fork
```

The first `/bin/true` was PID 1 of the new namespace, and it exited. After that, creating another process there fails with the error `ENOMEM`. The message is about the dead PID 1, even though the error name suggests a memory shortage. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

#### Step 2: `ps` reads `/proc`, so `/proc` must be fresh

`ps` does not ask "which namespace am I in?". It reads the numbered folders under `/proc`. A `/proc` mount shows the processes of the PID namespace belonging to whoever mounted it. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

Run without `--mount-proc`:

```bash
unshare --pid --fork sh -c 'echo "me=$$"; cat /proc/1/comm; ps -e -o pid,comm | head -4'
```

```text
me=1
process_api          <- the test machine's host PID 1 (yours is likely systemd)
    PID COMMAND
      1 process_api
      2 kthreadd
      3 pool_workqueue_release
```

The shell **is** PID 1, yet `ps` lists the host. Now add the flag:

```bash
unshare --pid --fork --mount-proc sh -c 'echo "me=$$"; cat /proc/1/comm; ps -e -o pid,ppid,comm'
```

```text
me=1
sh
    PID    PPID COMMAND
      1       0 sh
      3       1 ps
```

(PID 2 was the short-lived `cat`.) PPID 0 means the parent is outside this namespace, so it has no number here. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

`--mount-proc` mounts a new proc filesystem just before running the program, and also creates a new mount namespace so the host's `/proc` is not disturbed. [man.archlinux.org](https://man.archlinux.org/man/core/util-linux/unshare.1.en)

> [!warning] Misconception 1: "A PID namespace alone makes `ps` list only its own processes"  
> **False**, as the run without `--mount-proc` shows. The PID namespace changes the **numbering used by system calls**. `ps` shows whatever the mounted `/proc` describes. You need both.
>
> The mismatch is also confusing to work in. A host PID you read from the old `/proc` means nothing to `kill` inside: in testing it returned `No such process`, although `/proc` still listed it.

#### Step 3: The PID 1 signal rules

With the `sleep` from Step 1 still running:

```bash
kill -TERM $C; echo "rc=$?"
sleep 1; ps -o pid,stat,comm -p $C
kill -KILL $C; sleep 1
ps -p $C >/dev/null && echo alive || echo gone
```

```text
rc=0
    PID STAT COMMAND
    444 S    sleep
gone
```

SIGTERM "succeeded" and did nothing. SIGKILL from the host worked. (util-linux 2.39.3 also printed `sigprocmask unblock failed` here. The child was still killed.)

The first process in a namespace is its **init** process, meaning PID 1. The kernel filters signals aimed at it:

| Sender | Signal | Does PID 1 have a handler? | Result |
| --- | --- | --- | --- |
| Inside or ancestor namespace | catchable, such as SIGTERM or SIGINT | Yes | Handler runs |
| Inside or ancestor namespace | catchable | No | **Discarded** |
| Inside the namespace | SIGKILL, SIGSTOP | Handler impossible | **Discarded** |
| Ancestor namespace (e.g. host) | SIGKILL, SIGSTOP | Handler impossible | **Forced**: killed or paused |

The man page states that members of the namespace can send init only signals it has a handler for, even if they are privileged. Ancestors face the same restriction, except that SIGKILL and SIGSTOP are forcibly delivered. "Ancestor" senders still need ordinary permission to signal the process. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

And the reverse direction, which matters most in operations: when init terminates, the kernel SIGKILLs every process in the namespace. They get no chance to clean up. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

> [!warning] Misconception 2: "SIGTERM stops a namespace's PID 1 even without a handler"  
> **False.** The "default action is to die" rule that you learned for ordinary processes is not applied to PID 1. No handler means the signal is thrown away. SIGINT is covered too: in testing, **Ctrl+C did not stop** a foreground `unshare --pid --fork --mount-proc sleep 308`. `unshare` itself ignores SIGINT and SIGTERM while waiting, and `sleep` as PID 1 has no handler. Kill the host PID with SIGKILL from a second shell. [manpages.debian.org](https://manpages.debian.org/trixie/util-linux/unshare.1.en.html)

#### Step 4: Zombie reaping

When a process exits, its parent still needs to learn *how* it ended. The kernel keeps a small record until the parent asks, using a call named `wait`.

- A **zombie** is a child that has ended but has not yet been waited for. It runs no code, but it still occupies a slot in the kernel's process table. [manpages.debian.org](https://manpages.debian.org/testing/manpages-dev/wait.2.en.html)
- **Reaping** means calling `wait`, which frees that record.
- An **orphan** is a process whose parent exited first. It is adopted by the init process of its parent's PID namespace. [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)

```mermaid
flowchart LR
    R["Running child"] -->|exits| Z["Zombie (Z):<br/>exit status held"]
    Z -->|parent calls wait| G["Record freed"]
    R -->|parent exits first| O["Orphan:<br/>adopted by PID 1"]
    O -->|exits| Z
```

So PID 1 inherits a cleanup duty. A program that never expected to have children may never call `wait`, and zombies then pile up.

**The invariant:** *PID 1 is the namespace's anchor. It receives only what it has asked to handle (except a forced kill or stop from above), it adopts orphans, and when it ends, everything in the namespace ends.*

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a tiny init

**Goal:** stop a service cleanly. PID 1 must accept SIGTERM, pass it to the worker, collect the worker's status, and exit. Save this as `tiny-init.sh`:

```sh
#!/bin/sh
sleep 300 &                  # 1. the worker, a child of PID 1
child=$!
trap 'echo "init: got TERM, forwarding"; kill -TERM "$child"' TERM   # 2.
wait "$child"; status=$?     # 3.
if kill -0 "$child" 2>/dev/null; then   # 4.
    wait "$child"; status=$?
fi
echo "init: child status $status"
exit "$status"               # 5.
```

| Line | Why it is there |
| --- | --- |
| 1 | The worker is PID 2, so normal signal defaults apply to it |
| 2 | Registering a handler is what lets SIGTERM reach PID 1 at all |
| 3 | `wait` reaps, and it returns early if a trapped signal arrives |
| 4 | `kill -0` sends nothing and only checks that the PID still exists. If so, the first `wait` was interrupted, so wait again |
| 5 | PID 1 reports the worker's result to the outside |

`set -e` is left out on purpose: an interrupted `wait` returns a nonzero status, which would end the script too early.

Run it and stop it:

```bash
unshare --pid --fork --mount-proc sh tiny-init.sh &
U=$!; sleep 1; C=$(pgrep -P $U)
kill -TERM $C; wait $U; echo "unshare status=$?"
```

```text
init: got TERM, forwarding
Terminated
init: child status 143
unshare status=143
```

**Causal trace:** host sends SIGTERM → PID 1 has a handler, so it is delivered → handler forwards it to PID 2 → PID 2 has no handler but is not PID 1, so it dies → PID 1 reaps it → PID 1 exits.

A status above 128 is the shell's way of saying "ended by a signal": $143 = 128 + 15$, and SIGTERM is signal 15.

This script teaches the mechanism. It handles one child and one signal, and SIGTERM arriving before line 2 is discarded. In production, use a purpose-built small init program or make your service handle these duties itself.

#### Faded step 1: the unreaped orphan

```bash
unshare --pid --fork --mount-proc sh -c '( sleep 1 & ); exec sleep 5' &
U=$!; sleep 2; C=$(pgrep -P $U)
nsenter --target $C --pid --mount ps -e -o pid,ppid,stat,comm
```

The parentheses start a temporary copy of the shell that launches `sleep 1` and exits at once. `exec` then replaces the PID 1 shell with `sleep 5`.

> [!question] Fill in the blanks  
> At the 2-second mark:
>
| PID | PPID | STAT | COMMAND |
| --- | --- | --- | --- |
| 1 | 0 | S | ? |
| 3 | ? | ? | sleep |
>
> Why is that second row still there? What will exist after the 5-second sleep ends?

> [!check]- Answer & Why  
> PID 1 is `sleep`. PID 3 has **PPID 1** and **STAT Z**.
>
> The temporary shell (PID 2) exited, so `sleep 1` was orphaned and adopted by PID 1. It finished after 1 second. PID 1 is now the program `sleep`, which never calls `wait`, so the record stays.
>
> When PID 1 exits, the namespace is torn down and the zombie record goes with it. You cannot remove a zombie by killing it, because it has already ended. It must be reaped.

#### Faded step 2: PID 1 leaves early

> [!question] Predict
>
> 
>
```bash
unshare --pid --fork --mount-proc sh -c 'sleep 301 & sleep 2; echo "pid1 exiting"'
```
>
> `sleep 301` has about 299 seconds left when the shell prints its message. What happens to it, and could a SIGTERM handler in that process have saved its cleanup work?

> [!check]- Answer & Why  
> It is killed at once. Afterwards `pgrep -af '^sleep 301$'` on the host finds nothing.
>
> The shell was PID 1. Its exit makes the kernel send **SIGKILL** to the rest of the namespace. SIGKILL cannot be handled, so no SIGTERM handler would run. Any graceful shutdown must finish **before** PID 1 exits.

---

### Exit Check (Production & Transfer)

Work these without scrolling up.

> [!question] 1. Explain the cause  
> A colleague says: "`kill -TERM` returned 0, so the service got the signal. And as root inside the container I can always `kill -KILL 1`." Correct both claims and explain the difference between inside and outside.

> [!check]- Answer & Why  
> A return value of 0 means the request was accepted. It does not show that a handler ran. If PID 1 has no SIGTERM handler, the kernel discards the signal.
>
> `kill -KILL 1` from inside is also discarded, even for root, which protects init from accidents within its own namespace. SIGKILL from an ancestor namespace is forced through, so the outside can always end the namespace.

> [!question] 2. Transfer: a slow, unclean stop  
> A service is started with `unshare --pid --fork --mount-proc sh wrapper.sh`. To stop it, an operator sends SIGTERM to PID 1, waits 10 seconds, then sends SIGKILL.
>
> 
>
```sh
#!/bin/sh
echo "wrapper: starting"
python3 worker.py
echo "wrapper: worker exited"
```
>
> 
>
```python
# worker.py
import time
print("worker: ready", flush=True)
while True:
    time.sleep(1)
```
>
> (a) Trace what happens at each moment. (b) Would changing line 3 to `exec python3 worker.py` fix it?

> [!check]- Answer & Why  
> **(a)** PID 1 is `sh` and the worker is PID 2. SIGTERM goes to PID 1, which has no handler, so it is discarded. Nothing forwards it to the worker. After 10 seconds SIGKILL ends `sh`, and the kernel then SIGKILLs the worker. No cleanup runs and `wrapper: worker exited` never prints.
>
> **(b)** No. `exec` makes Python PID 1, so the signal now arrives at the right process, but Python leaves SIGTERM at its default. A default on PID 1 means "discard". (Python does install a SIGINT handler, so SIGINT would behave differently.)

> [!question] 3. Production: fix it and prove it  
> Without looking back, rewrite both files so that one SIGTERM stops the service cleanly. Then write the commands that prove (i) the worker is PID 1 and (ii) it exits with status 0 without needing SIGKILL.

> [!check]- Answer & Why
>
> 
>
```sh
#!/bin/sh
echo "wrapper: starting"
exec python3 worker.py
```
>
> 
>
```python
import signal, sys, time

def stop(signum, frame):
    print("worker: got SIGTERM, cleaning up", flush=True)
    sys.exit(0)

signal.signal(signal.SIGTERM, stop)
print("worker: ready", flush=True)
while True:
    time.sleep(1)
```
>
> 
>
```bash
unshare --pid --fork --mount-proc sh wrapper.sh &
U=$!; sleep 1; C=$(pgrep -P $U)
grep NSpid /proc/$C/status            # last number must be 1
kill -TERM $C; wait $U; echo "status=$?"   # expect the cleanup line, then status=0
```
>
> `exec` puts Python at PID 1, and the handler makes SIGTERM deliverable. Both are needed here. If your worker starts its own child processes, it must also forward signals to them and reap them, or you keep a small init as PID 1 to do that.
>
> **Pass standard:** you wrote the handler and `exec`, and your proof checks both the PID and the exit status.

---

### Retention Anchors

**Core primitives**

- **PID namespace:** a separate process-numbering table, arranged in a tree.
- **Fresh `/proc`:** what makes `ps` agree with that numbering.
- **PID 1:** filtered signals, adopter of orphans, anchor of the namespace.
- **Reaping:** `wait` frees a zombie's record.

**Causal edges**

- `--pid` without `--fork` → first child becomes PID 1 → it exits → later forks fail.
- Old `/proc` → `ps` shows the host, whatever `$$` says.
- No handler on PID 1 → SIGTERM discarded → forced kill later → no cleanup.
- PID 1 exits → kernel SIGKILLs everything else in the namespace.
- Orphan exits and PID 1 never waits → zombie remains.

**Boundary conditions**

| Rule | Where it stops applying |
| --- | --- |
| Unhandled signals are discarded | Only for a namespace's PID 1. Other processes get normal defaults |
| "No handler means discarded" | A *blocked* signal (deliberately held back for later) is not discarded. It stays pending, so an init that blocks SIGTERM and collects it itself still receives it ([kernel source](https://raw.githubusercontent.com/torvalds/linux/master/kernel/signal.c)) |
| Orphans go to PID 1 | A nearer ancestor can declare itself a "subreaper" and adopt them instead |
| Exited children become zombies | Not if the parent explicitly sets SIGCHLD (the "a child ended" signal) to be ignored |
| Processes inside are hidden from each other's namespaces | Only downward visibility is blocked. The host still sees and can kill everything inside [man.archlinux.org](https://man.archlinux.org/man/pid_namespaces.7.en.raw)[manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/resolute/man2/wait.2.html) |

**Sources:** [pid_namespaces(7)](https://man.archlinux.org/man/pid_namespaces.7.en.raw) · [unshare(1)](https://manpages.debian.org/trixie/util-linux/unshare.1.en.html) · [wait(2)](https://manpages.ubuntu.com/manpages/resolute/man2/wait.2.html). Command outputs come from test runs on the versions listed under Lab setup, trimmed to the relevant lines.

**Next:** this process now has its own numbering, but it still shares the host's network. That is the next unit.
