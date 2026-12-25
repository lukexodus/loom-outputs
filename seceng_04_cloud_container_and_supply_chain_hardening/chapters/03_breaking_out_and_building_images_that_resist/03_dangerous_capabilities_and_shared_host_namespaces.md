## Dangerous Capabilities and Shared Host Namespaces

### Advance Organizer

You can already trace a breakout through a writable host path or a runtime control socket. This unit covers paths that need neither, only a **capability** (one piece of root's power) combined with what the process can **see** and which **kernel** it shares.

Four refreshers:

- **PID namespaces:** a container with a private PID namespace cannot see host processes, while the host can see the container's processes.
- **Network, IPC and hostname namespaces:** each can be private or shared with the host, independently of the others.
- **Capability sets:** the *effective* set is what the kernel checks at the moment of an operation.
- **Breakout tracing:** each step is precondition → action → gain, with evidence, and a *cut point* is a precondition you can remove.

**Scope:** this unit covers one Linux machine. Settings are written as key-value maps in Docker Compose syntax, but the kernel rules do not depend on Docker. Cloud permissions and build pipelines are outside this unit.

> [!question] Entry Prediction  
> Each container runs as root (UID 0), with no user namespace and Docker's usual default capabilities. Assume no Linux Security Module (LSM) policy confines them.
>
> - **A** adds the capability `SYS_PTRACE` and keeps private PIDs.
> - **B** adds no capability but shares the host's PIDs.
> - **C** does both.
>
> For each, what can an attacker inside do to a **host** root process? Commit to an answer before opening.

> [!check]- Answer & Why
>
> - **A: nothing directly.** It can control processes inside its own container, but it has no PID that refers to a host process.
> - **B: more than nothing.** It can list host processes, read their command lines (which may contain passwords), and send them *signals* (short kernel-delivered notices such as "terminate"). It cannot take control of a fully capable host root process.
> - **C: take control of it.** It can make a host process act on the attacker's behalf, which amounts to host root.
>
> **Why:** the capability supplies permission and the shared PID namespace supplies targets. C's effect is much larger than anything A or B can do.

---

### Intuition to Formalism (Concreteness Fading)

#### Three terms first

- **Process tracing (`ptrace`)**: a kernel feature debuggers use to pause another process, read and change its memory, and redirect what it executes. Earlier you traced system calls to *observe* a program. The same feature can also *control* one.
- **`CAP_SYS_ADMIN`** (bit 21): a very broad administration capability. Among many other things, it permits mounting, remounting and joining existing namespaces.
- **`CAP_SYS_MODULE`** (bit 16): permits loading a **kernel module**, which is extra code added to the running kernel.

`CAP_SYS_PTRACE` is bit 19.

#### Worked Example: one capability, everything else dropped

A team runs a "diagnostics" container:

```yaml
services:
  diag:
    pid: host                    # share the host's PID namespace
    cap_drop: [ALL]
    cap_add: [SYS_PTRACE]
    security_opt:
      - apparmor=unconfined      # switch off the AppArmor (LSM) profile
```

Inspecting a process inside it gives this (illustrative output):

```text
$ grep -E '^(Uid|CapEff|Seccomp):' /proc/self/status
Uid:     0  0  0  0
CapEff:  0000000000080000
Seccomp: 2
$ readlink /proc/self/ns/pid /proc/self/ns/user
pid:[4026531836]
user:[4026531837]
$ cat /proc/self/attr/current
unconfined
```

On the host, `readlink /proc/1/ns/pid /proc/1/ns/user` prints **the same two values**.

**Step 1: decode the capability.** Each hex digit covers four bits. The fifth digit from the right covers bits 16–19. It is `8`, the highest of those four, so only bit 19 (`SYS_PTRACE`) is set.  
*Why:* the inspected value shows what the process holds, which is stronger evidence than what the file requests.

**Step 2: compare views.** The PID links match, so the container can name host processes.

**Step 3: ask where the capability counts.** The user links match too. This is the host's original user namespace, so the capability applies to host processes.

**Step 4: check the other layers.** `Seccomp: 2` means a filter is active, but Docker's default filter permits `ptrace` on current kernels. AppArmor is unconfined. One kernel setting, `ptrace_scope`, can also restrict tracing. Assume it is below `3`, the value that blocks all attaching.  
*Why:* every check must pass, so one refusal would stop the path.

**Step 5: state effect and mechanism.**

| Precondition | Action | Gain |
| --- | --- | --- |
| Attacker runs code in `diag` | Picks a host root process by PID | A target |
| Shared PIDs, effective `SYS_PTRACE`, no refusing layer | Attaches and redirects its execution | Code running with that process's identity, capabilities and namespaces |
| Target uses the host's filesystem view and has full capabilities | Acts through that process | Host root |

The same permission also opens `/proc/<host-pid>/root/`, a doorway into that process's view of the filesystem. Ordinary file permission checks still apply, but UID 0 owns most sensitive host files.

**Step 6: cut and verify.** Remove `pid: host` and `SYS_PTRACE`. Either removal breaks this path, and removing both means one later mistake does not restore it.

```yaml
services:
  diag:
    cap_drop: [ALL]
    # no pid: host, no cap_add, default AppArmor profile
```

**Invariant:** no host process is visible from `diag`, and its effective set is empty.

**Probe:** run `sleep 31337` on the host, then inside `diag`:

```text
$ grep -l '3133[7]' /proc/[0-9]*/cmdline     # expected: no output
$ grep CapEff /proc/self/status              # expected: 0000000000000000
```

The brackets stop the search from matching its own command line. On the *original* settings the first probe should find the marker. That shows the probe is able to fail.

#### Representation: the gates

```mermaid
flowchart TD
    A["Compromised process requests an operation"] --> B{"Can it name or reach the target?<br/>(namespace views)"}
    B -- no --> X["No effect on that target"]
    B -- yes --> C{"Does the kernel permission rule pass?<br/>(capability valid over target, or matching identity)"}
    C -- no --> X
    C -- yes --> D{"Do seccomp, LSM and kernel settings all allow it?"}
    D -- no --> X
    D -- yes --> E["Effect on the target"]
```

#### Abstract rule

$$
\text{effect} = \text{reachable target} \land \text{permission valid over it} \land \text{no layer refuses}
$$

To predict an effect, name the **operation** the capability unlocks, the **objects** the process can reach, and the **user namespace** that owns those objects.

---

### First-Principles Mechanism & Misconceptions

#### Why the combination matters

A namespace changes **what a name refers to**. PID 812 inside a private PID namespace and PID 812 on the host are different lookups. A capability changes **what the kernel permits**. Tracing needs both a name for the target and permission over it.

A user namespace limits where that permission is valid. A process that is "root with `SYS_PTRACE`" inside its own user namespace has no such power over processes owned by the host's original user namespace.

#### Why module loading is different

A module runs *as part of the kernel*. The kernel is what enforces namespaces, capabilities, seccomp and LSM rules, so code inside it can bypass all of them. No host namespace needs to be shared, because the target is the kernel every container already uses.

The conditions still matter:

- The capability must be held in the **host's original user namespace**.
- Seccomp and any LSM policy must allow the load.
- The kernel must accept modules. It may have loading disabled or require a trusted signature.
- The module must be compatible with the running kernel.

#### Why `SYS_ADMIN` resists a one-line summary

It unlocks many unrelated operations, so you must ask which one applies to *this* configuration. It can change mounts in the container's own view, including host directories bound into that view. To join another namespace, the process also needs a handle to it, such as `/proc/1/ns/mnt`, and opening that handle has its own permission check.

That check follows the tracing rules. Without `SYS_PTRACE`, matching UID 0 is **not enough**: the caller must also match the target's group IDs, share its user namespace, and hold every capability in the target's permitted set.

#### Misconception 1: "Each setting can be judged on its own"

> [!question] Predict  
> A reviewer approves `pid: host` in one change ("monitoring needs to list processes"). A month later another reviewer approves `SYS_PTRACE` ("debugging needs it"). Both reasons are genuine. Is the result as safe as each review concluded?

> [!check]- Answer & Why  
> **No.** *Refute:* the first review assumed no permission to trace, and the second assumed only container processes were visible. Together they invalidate both assumptions.
>
> *Repair:* re-evaluate the **whole effective configuration** (capabilities, every namespace view, mounts, filters) whenever any part changes.

#### Misconception 2: "Adding one capability is always a small, contained change"

> [!question] Predict  
> A diff adds one line, `cap_add: [SYS_MODULE]`. All namespaces stay private. How far can the effect reach?

> [!check]- Answer & Why  
> **To the whole host**, if there is no user namespace and the other module-loading conditions hold. *Refute:* the size of a diff says nothing about the power of the operation it unlocks.
>
> *Repair:* ask what kernel operation the bit permits and what object that operation changes. Also recheck seccomp: Docker's default filter automatically permits additional system calls, including module loading, when this capability is added.

#### Misconception 3: "A container isolates the kernel like a virtual machine"

> [!question] Predict  
> The same module load is attempted inside a virtual machine with its own guest kernel. What changes?

> [!check]- Answer & Why  
> The module enters the **guest** kernel, not the host's. The attacker may control the whole VM, but reaching the host needs a further flaw or an exposed connection.
>
> *Refute:* container namespaces give separate views over **one shared kernel**. *Repair:* for workloads you do not trust, consider a VM or sandboxed runtime, and still apply least privilege inside it.

---

### Contrasting Cases

In all rows the process is UID 0. Unless stated otherwise, there is no user namespace, other views are private, seccomp is Docker's default, no LSM policy refuses, and kernel settings allow the operation.

| Case | Capability and view | Concrete effect | Mechanism |
| --- | --- | --- | --- |
| 1 | `SYS_ADMIN`; host `/etc` bind-mounted **read-only** | Can modify host `/etc` | Remounts the bind mount read-write |
| 2 | `SYS_MODULE`; all private | Can control the host | Adds code to the shared kernel |
| 3 | `SYS_ADMIN`; host hostname (UTS) namespace shared | Can rename the host (in addition to other `SYS_ADMIN` powers) | The hostname being changed is the host's |
| Non-example | `SYS_PTRACE`; private PIDs | Controls processes **in this container** only | No host process can be named |
| Non-example | `SYS_MODULE`; own user namespace | Module load refused | The capability is not valid for this host-wide operation |

The non-examples are not "harmless". Tracing a neighboring process in the same container can still expose its bearer credentials.

Case 1 teaches an important limit: a read-only mount is only as strong as the process's inability to change it.

#### Faded Example

```yaml
services:
  agent:
    pid: host
    cap_add: [SYS_ADMIN]       # added to Docker's defaults
    security_opt:
      - apparmor=unconfined
```

Inside: `Uid: 0`, `CapEff: 00000000a82425fb`. The user namespace is the host's. Host PID 1 is root with `CapPrm: 000001ffffffffff` (every capability).

> [!question] Complete the trace
>
> 1. Which hex digit shows `SYS_ADMIN`? Is `SYS_PTRACE` present?
> 2. Can the process open `/proc/1/ns/mnt` to join the host's mount view? Why?
> 3. Can you therefore declare the configuration contained?

> [!check]- Answer & Why
>
> 1. The sixth digit from the right is `2` and covers bits 20–23, so bit 21 (`SYS_ADMIN`) is set. The fifth digit is `4` (only bit 18), so bit 19 (`SYS_PTRACE`) is **absent**.
> 2. **No.** UID 0 matches, but PID 1 holds capabilities the agent lacks, and the agent has no `SYS_PTRACE` to override that check.
> 3. **No.** Only one route failed. The agent can still signal host processes and use `SYS_ADMIN` on its own mounts. A host root process with a smaller capability set might also pass the handle check, so that needs inspection.
>
> Adding `SYS_PTRACE` would open the PID 1 route: with `SYS_ADMIN` and the default `SYS_CHROOT`, the agent could then join the host's mount namespace. The cut is to remove `pid: host` and `SYS_ADMIN`, then keep `SYS_PTRACE` absent.

---

### Exit Check (Unassisted Production)

Answer in writing before opening each block.

> [!question] 1. Mechanism recall  
> Why does `SYS_PTRACE` need a shared PID view to affect host processes, while `SYS_MODULE` does not?

> [!check]- Answer & Why  
> Tracing acts on a **particular process**, which must be nameable from the caller's PID namespace. Module loading acts on the **kernel**, which the container already shares. A private view hides targets for the first operation but does nothing to separate kernels for the second.

> [!question] 2. Discrimination  
> Which of these gives a route to host control? All run as container root with seccomp permitting the relevant calls, no LSM restriction, and kernel settings allowing the operation.
>
> - **X:** `SYS_PTRACE`, private PIDs, shared host hostname.
> - **Y:** `SYS_MODULE`, all namespaces private, no user namespace.
> - **Z:** `SYS_PTRACE`, shared host PIDs, own user namespace.

> [!check]- Answer & Why  
> **Only Y**, assuming a compatible module the kernel will accept.
>
> - X shares the wrong view: a hostname namespace gives no process targets.
> - Z can see host processes, but its capability is not valid over those owned by the host's user namespace.
>
> Z is not fully isolated, since visible command lines can still leak information.

> [!question] 3. Novel transfer  
> A debugging container must trace one application container, `app`. A colleague proposes `pid: host` plus `SYS_PTRACE`. Write narrower settings, an invariant, a probe that can fail, and the remaining risk.

> [!check]- Answer & Why
>
> 
>
```yaml
services:
  debug:
    pid: "service:app"       # share only app's PID namespace
    cap_drop: [ALL]
    cap_add: [SYS_PTRACE]
```
>
> **Invariant:** `debug` can see its own and `app`'s processes, but no host-only process.
>
> **Probe:** start the `31337` marker on the host and confirm the search inside `debug` finds nothing. Also confirm that an `app` process *is* visible, so an empty result is not caused by a broken `/proc`.
>
> **LSM:** the default profile may block tracing across containers with different profiles or capabilities. Test it, and if needed write a narrow allowance instead of switching the profile off.
>
> **Remaining risk:** whoever compromises `debug` can control `app` and gains what `app` has, including its credentials and any writable host path. Run `debug` only while needed.

> [!question] 4. Spiral link  
> Connect "one-way visibility" and "root in pieces" to this unit. What does `pid: host` change, and why is dropping most of root's pieces not automatically enough?

> [!check]- Answer & Why  
> A private PID namespace lets the host see in while the container cannot see out. `pid: host` removes that protection against looking outward, though it grants no capability by itself.
>
> Splitting root into capabilities lets you remove powers, but **one remaining piece can be sufficient**. The worked example dropped everything except `SYS_PTRACE` and still had a path to host root because targets were visible and no other layer refused.

---

### Retention Anchors

**Primitives**

- `SYS_PTRACE` (19): inspect and control processes it can name, where the capability is valid.
- `SYS_MODULE` (16): add code to the kernel.
- `SYS_ADMIN` (21): many administration operations. Trace the specific one.

**Causal edges**

- Shared host PIDs + valid `SYS_PTRACE` + no refusing layer → control of host processes → host compromise.
- Valid `SYS_MODULE` in the host's user namespace + kernel accepts the module → kernel control, whatever the other views are.
- `SYS_ADMIN` + changeable read-only bind mount → writable host path.
- Shared host PIDs + UID 0 → visibility and signals, even without `SYS_PTRACE` (unless another layer refuses).

**Refuted misconceptions**

- "Judge each setting alone" → evaluate the combined configuration.
- "One added capability is small" → judge the operation and the object it affects.
- "Containers isolate like VMs" → containers share the host kernel.

**Five-question habit:** What operation? What target? Visible or reachable? Is permission valid over it? Which layer would refuse?
