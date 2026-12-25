## PID Namespaces and One-Way Visibility

### Advance Organizer

A container is an ordinary host process that the kernel gives a narrower view of the system. This unit examines one part of that view: **which processes exist, and what their numbers are**.

This matters when you trace a container breakout (code in a container reaching things on the host). A process can only signal a process that it can name. A **signal** is a short message the kernel delivers to a process, for example to tell it to stop.

**Refresher:** two processes share a namespace of a given type exactly when their `/proc/<pid>/ns/<type>` links show the same identifier.

The next unit asks a similar question about the files a container sees.

> [!question] Entry Prediction  
> Inside a container, the web server is listed as PID 1. A root shell in the same container runs `kill -KILL 1`, which tells the kernel to force process 1 to end.
>
> Which process is targeted: the host's startup program or the web server? Does that process die?

> [!check]- Answer & Why  
> The target is the **web server**, because the kernel reads the number `1` from the shell's own point of view. It **does not die**, because the first process of a PID namespace is protected from this signal when it is sent from inside that namespace. Both ideas are built below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one process, two numbers

A Linux host runs two containers, A and B. A prompt ending in `#` is a root shell. `ps` lists processes, and `PPID` means parent process ID.

```text
a-shell# ps -eo pid,ppid,comm
  PID  PPID COMMAND
    1     0 web-server
    7     0 sh
   12     1 build-job
   15    12 compiler
   31     7 ps
```

Now ask the host about the process that A calls `15`. The host knows it as `4409`. The `NSpid` line lists a process's numbers from the reader's level down to the process's own level.

```text
host# grep NSpid /proc/4409/status
NSpid:  4409    15    4
```

One process has **three numbers**. It runs in a namespace (call it C) inside A, which is inside the host. How C was created is not needed here.

The same process, read from inside A, shows a shorter list:

```text
a-shell# grep NSpid /proc/15/status
NSpid:  15      4
```

The host's number has disappeared, because A cannot see upward. (These examples assume each `/proc` listing matches the PID namespace of the shell reading it.)

Notice also `PPID 0` for the web server and `sh`. Their parents are outside A, so those parents have no number that A can use.

#### Representational: boxes inside boxes

Each box is a PID namespace. A box inside another box is its **child**. The outer box is its **parent**, and every box further out is an **ancestor**.

```mermaid
flowchart TB
    subgraph HOST["Host PID namespace pid:[4026531836]"]
        S["systemd<br/>host 1"]
        subgraph A["Container A pid:[4026532198]"]
            W["web-server<br/>host 4312, A 1"]
            SH["sh<br/>host 4357, A 7"]
            subgraph C["Nested C pid:[4026532330]"]
                J["build-job<br/>host 4401, A 12, C 1"]
                K["compiler<br/>host 4409, A 15, C 4"]
            end
        end
        subgraph B["Container B pid:[4026532263]"]
            D["db<br/>host 4520, B 1"]
        end
    end
```

The table shows the number each viewer must use. A dash means the viewer has no way to name that process by PID.

| Viewer is in | systemd | web-server | build-job | compiler | db |
| --- | --- | --- | --- | --- | --- |
| Host | 1 | 4312 | 4401 | 4409 | 4520 |
| A | — | 1 | 12 | 15 | — |
| C (inside A) | — | — | 1 | 4 | — |
| B | — | — | — | — | 1 |

#### Abstract: the invariant

1. **Nested PID numbering:** a process gets one number in its own PID namespace and one in **each ancestor** namespace. It gets no number anywhere else.
2. **One-way visibility:** a sender $S$ can name a target $T$ only if $T$ is in the sender's namespace or in a descendant of it (a child, a child's child, and so on).

$$
S \text{ can name } T \iff ns(T) = ns(S)\ \text{ or }\ ns(T) \text{ is a descendant of } ns(S)
$$

3. **Namespace init:** the first process in a PID namespace is number 1 there. It is called that namespace's **init**.

---

### First-Principles Mechanism & Misconceptions

#### Why visibility runs one way

Recall that a program cannot read the kernel's process records directly. It asks through **system calls**. When a call takes or returns a PID, the kernel translates it using the **caller's** PID namespace.

When a process is created, the kernel records a number for it at its own level and at every level above. Nothing is recorded in the other direction. From inside A, there is no number that means "systemd on the host," so no `kill` request can express it.

#### What namespace init does

- It **adopts orphans** by default: if a parent exits first, its children in that namespace are handed to init.
- Its **death ends the namespace**: the kernel forcibly kills every other process in it, including those in nested namespaces.
- It has **signal protection**, shown below.

A **handler** is code a program registers to run when a signal arrives. `SIGTERM` politely asks a process to exit, and a program can handle it. `SIGKILL` (force end) and `SIGSTOP` (force pause) cannot be handled.

| Signal sent to a namespace's init | SIGTERM, init has a handler | SIGTERM, no handler | SIGKILL or SIGSTOP |
| --- | --- | --- | --- |
| From inside its own namespace | handler runs | discarded | discarded |
| From an ancestor namespace | handler runs | discarded | **takes effect** |

The protection stops a member from accidentally ending its whole namespace. An outside supervisor still needs a guaranteed way to stop it.

A discarded signal produces **no error**. `kill` reports success even though nothing happened.

#### Worked example: deciding what a signal does

Assume every process runs as root (UID 0) with root's usual powers, and no additional security controls are in play. Use this procedure:

1. Find the sender's namespace.
2. Look up the number **in that namespace**. If nothing has that number, the result is `No such process`.
3. Check permission. A non-root sender generally needs a user ID matching the target's, or the result is `Operation not permitted`.
4. If the target is a namespace init, apply the table above.
5. Otherwise, apply the signal normally.

| Command from `sh` in A | Lookup in A | Result and cause |
| --- | --- | --- |
| `kill -TERM 15` | compiler | Delivered. It is not an init, so it ends unless it handles SIGTERM. |
| `kill -KILL 1` | web-server | Discarded. It is A's own init, signaled from inside. |
| `kill -KILL 12` | build-job | **Takes effect.** It is C's init, but A is C's ancestor. The compiler then dies with C. |
| `kill -KILL 4520` | nothing | `No such process`. 4520 is a host number, and A has no such entry. |

Note the third row: "ancestor" does not have to mean the host.

#### Faded example: you finish it

> [!question] Complete the trace  
> Namespace D is a child of the host. Namespace E is a child of D. All processes run as root.
>
| Process | Host number | D number | E number |
| --- | --- | --- | --- |
| D's init | 7000 | 1 | — |
| worker | 7015 | 9 | — |
| E's init | 7040 | 21 | 1 |
| helper | 7052 | 26 | 3 |
>
> Already done: the host reads `NSpid: 7052 26 3` for helper.
>
> 1. What does D's init read on helper's `NSpid` line?
> 2. helper runs `kill -KILL 1`. Who is targeted, and what happens?
> 3. worker runs `kill -KILL 21`. What happens to helper?

> [!check]- Answer & Why
>
> 1. `NSpid: 26 3`. The list starts at the reader's level (D), so the host number is left out.
> 2. The target is **E's init**, because helper's `1` is looked up in E. The signal is discarded, since it comes from inside E.
> 3. **helper dies.** worker is in D, an ancestor of E, so SIGKILL takes effect on E's init. The death of that init makes the kernel kill the rest of E.

#### Misconception 1: "Parent and child namespaces see each other equally"

> [!question] Predict  
> The host can list A's web server as `4312`. Can A therefore list the host's runtime program, the one that started the web server?

> [!check]- Answer & Why  
> **Refute:** No. The web server's `PPID` reads `0` inside A, although it has a parent on the host. That parent has no number in A.
>
> **Repair:** think of a one-way window. A parent namespace sees into its children. A child sees only itself and its own descendants. Two sibling containers, such as A and B, see neither one another.

#### Misconception 2: "PID 1 in a container is the host's init"

> [!question] Predict  
> `a-shell# readlink /proc/1/ns/pid` and `host# readlink /proc/1/ns/pid` both ask about "PID 1". Will the outputs match for container A?

> [!check]- Answer & Why  
> **Refute:** No. A prints `pid:[4026532198]` and the host prints `pid:[4026531836]`. The first is the web server and the second is systemd.
>
> **Repair:** "PID 1" is meaningful only together with a namespace. It means "init *of this namespace*." A container sees the host's init as PID 1 only when it is configured to share the host's PID namespace.

**Boundary condition:** a PID namespace controls process numbering and PID visibility. By itself it does not restrict files or other resources.

---

### Contrasting Cases

An **orchestrator**, such as Kubernetes, runs containers across machines. A **Pod** is a group of containers placed together on one machine. A **PodSpec** is the YAML settings describing that group.

**Case 1: the default (separate PID namespace per container)**

```yaml
spec:
  containers:
    - name: app
      image: example.test/app:1.0
    - name: log-helper
      image: example.test/logs:1.0
```

**Case 2: containers in one Pod share a PID namespace**

```yaml
spec:
  shareProcessNamespace: true
  containers:
    - name: app
      image: example.test/app:1.0
    - name: log-helper
      image: example.test/logs:1.0
```

**Non-example: no separate PID namespace from the host**

```yaml
spec:
  hostPID: true
  containers:
    - name: app
      image: example.test/app:1.0
```

| Question | Default | `shareProcessNamespace: true` | `hostPID: true` |
| --- | --- | --- | --- |
| Who is PID 1 to `app`? | Its own first process | The Pod's placeholder process (often named `pause`) | The host's init |
| Can `log-helper`, or any second container, see `app`? | No | Yes | Yes, along with all host processes |
| Can `app` see host processes? | No | No | **Yes** |
| Host's `NSpid` for an `app` process | Two numbers | Two numbers | One number |

`hostPID: true` still produces a container, but it removes PID isolation. A root process there can read other processes' command lines and, as far as PID namespaces are concerned, signal them.

#### Invariant and probe

**Invariant:** no application process shares the host's PID namespace.

**Configuration:** set `hostPID: false` (also the default). Keep `shareProcessNamespace: false` unless containers must interact as processes.

**Probe:** find the application's host PID, shown here as `4312`, and compare:

```text
host# readlink /proc/1/ns/pid
pid:[4026531836]
host# readlink /proc/4312/ns/pid
pid:[4026532198]
```

Different identifiers pass. Identical identifiers fail. This probe tests host sharing only. It does not test sharing between containers in a Pod.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> From memory: how many PID numbers does a process have if its namespace is a grandchild of the host's? Why can it not signal a host-only process?

> [!check]- Answer & Why  
> **Three:** one in its own namespace, one in the parent, and one in the host. It cannot signal a host-only process because the kernel looks up PID arguments in the caller's namespace, and that process has no number there. A matching number inside the caller's namespace would refer to a different process.

> [!question] 2. Discrimination  
> In the A/B/C diagram, the host runs `kill -KILL 4312`. Which of web-server, sh, build-job, compiler, db and systemd die? Would the same web server die from `kill -KILL 1` run inside A?

> [!check]- Answer & Why  
> **web-server, sh, build-job and compiler die.** The host is an ancestor of A, so SIGKILL takes effect on A's init, and its death ends A including nested C. db is in sibling namespace B and systemd is above A, so both survive.
>
> From inside A, the web server does **not** die: SIGKILL to one's own namespace init is discarded.

> [!question] 3. Novel transfer  
> A CI workflow is a YAML file that tells a build system what to run. This job runs on a long-lived machine that the team operates itself, and its container processes run as root:
>
> 
>
```yaml
jobs:
  test:
    runs-on: self-hosted
    container:
      image: example.test/builder:2.4
      options: --pid=host
    steps:
      - run: ./run-tests.sh
```
>
> `--pid=host` asks the container runtime to use the host's PID namespace. Suppose `run-tests.sh` is malicious. Trace one attack path, name the fix, and give a probe.

> [!check]- Answer & Why  
> **Path:** malicious test code runs as root in the job container. The container shares the host's PID namespace, so it can name every host process. It can then read their command lines, exposing any secret another process was given as an argument. It can also signal them, for example to stop the program that manages CI jobs, if no other control blocks the signal.
>
> **Fix:** remove `options: --pid=host`.
>
> **Probe:** while a job is running, find one of its processes on the host and compare its `ns/pid` link with `/proc/1/ns/pid`. They must differ.
>
> **Limit:** this closes the PID visibility path only. It does not show that the rest of the job or machine is safe.

> [!question] 4. Spiral link: processes, kernel and system calls  
> A process in container A and a process in container B each make the same system call: "send SIGTERM to PID 1." Why can this affect different processes?

> [!check]- Answer & Why  
> The kernel receives the request along with knowing which process is calling. It interprets `1` in **that caller's PID namespace**. A's request reaches the web server and B's reaches db. Each takes effect only if that init has a SIGTERM handler. Otherwise it is discarded.

---

### Retention Anchors

**Primitives**

- **Nested PID numbering:** one number per level, from a process's own namespace up to the host.
- **One-way visibility:** see your own namespace and below, never above or sideways.
- **Namespace init:** PID 1 of that particular namespace.

**Causal edges**

- PID argument → looked up in the caller's namespace → target, or `No such process`.
- Signal to own init with no handler, or SIGKILL/SIGSTOP from inside → discarded without error.
- SIGKILL from an ancestor → init dies → everything in its namespace and below dies.
- `hostPID: true` → no separate PID view → host processes can be named.

**Refuted misconceptions**

- "Parents and children see each other equally." Visibility runs downward only.
- "A container's PID 1 is the host's init." That is true only when the host's PID namespace is shared.
