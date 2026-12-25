## The Five Capability Sets

### Advance Organizer

**Where this fits.** You know that root's power is split into capabilities, and how to decode one capability mask. A process's status file shows **five** masks, and this unit explains what each one controls. The next unit covers how a program can *gain* privilege when it is launched.

**The problem it solves.** You have a foothold inside a container and you see five different masks. Which one says what an attacker can do?

**Refresher (ch02.it02).** Each hexadecimal digit of a mask holds four bits, and bit number $n$ stands for capability number $n$.

These are the only capabilities used in this unit:

| Mask (leading zeros omitted) | Bit | Capability | Lets a process... |
| --- | --- | --- | --- |
| `0x1` | 0 | `CAP_CHOWN` | change which user owns a file |
| `0x100` | 8 | `CAP_SETPCAP` | remove entries from the bounding set (defined below) |
| `0x400` | 10 | `CAP_NET_BIND_SERVICE` | listen on protected low port numbers |
| `0x1000` | 12 | `CAP_NET_ADMIN` | reconfigure networking |
| `0x2000` | 13 | `CAP_NET_RAW` | build network packets by hand |
| `0x2000000` | 25 | `CAP_SYS_TIME` | set the system clock |

**One new action to know: program launch.** A process can replace the program it is running with a different one. The process ID stays the same. The system call that does this is `execve`. When you type a command, the shell makes a copy of itself, and that copy launches the program. A copy starts with the same five masks as the original.

> [!question] Entry Prediction  
> A process runs as UID 1000. An attacker can make it execute any code they like.
>
> 
>
```text
CapInh: 0000000000000000
CapPrm: 0000000000000001
CapEff: 0000000000000000
CapBnd: 0000000000000001
CapAmb: 0000000000000000
```
>
> 1. Can the attacker's code change a file's owner from inside this process?
> 2. If it launches an ordinary shell instead, can that shell do so?
>
> Commit to yes or no for each before opening the answer.

> [!check]- Answer & Why  
> **1: Yes. 2: No.**
>
> `CapEff` is empty, but `CapPrm` still holds `CAP_CHOWN`. Code inside the process can ask the kernel to switch it on, then use it.
>
> The shell is different. A launch builds new masks, and for this non-root process nothing carries `CAP_CHOWN` across (`CapAmb` is empty). The rest of the unit explains both results.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one process, step by step

A program runs as UID 0 with `CapInh` and `CapAmb` empty. It holds `CAP_CHOWN` and `CAP_SETPCAP`, so its mask is `0x101`. At each step it tries to give a file to another user.

Three verbs are used here. To **lower** a capability is to switch it off in a set, to **raise** it is to switch it on, and to **drop** it is to remove it with the intention of not getting it back.

| Step | What happens | `CapPrm` | `CapEff` | `CapBnd` | Change owner? |
| --- | --- | --- | --- | --- | --- |
| T0 | Program starts | `0x101` | `0x101` | `0x101` | works |
| T1 | Lowers `CHOWN` in Effective | `0x101` | `0x100` | `0x101` | refused |
| T2 | Raises it again | `0x101` | `0x101` | `0x101` | works |
| T3 | Removes it from Permitted and Effective | `0x100` | `0x100` | `0x101` | refused, cannot raise |
| T4 | Launches a new program | `0x101` | `0x101` | `0x101` | **works again** |

Why each step behaves this way:

- **T1:** The kernel's capability check looks at Effective, and the bit is off.
- **T2:** Raising is allowed because the bit is still in Permitted.
- **T3:** A running program cannot add anything to its own Permitted set, so the bit cannot be raised.
- **T4:** The launch rebuilds Permitted and Effective. For UID 0, the rebuild draws on the Bounding set, which still has the bit.

Now replay from T3, but remove the entry from the Bounding set before launching:

| Step | What happens | `CapPrm` | `CapEff` | `CapBnd` | Change owner? |
| --- | --- | --- | --- | --- | --- |
| T3b | Also drops `CHOWN` from Bounding | `0x100` | `0x100` | `0x100` | refused |
| T4b | Launches a new program | `0x100` | `0x100` | `0x100` | refused |

T3b is possible because the process has `CAP_SETPCAP` in Effective. T4b stays refused because neither source of the rebuild (Bounding or Inheritable) has the bit.

#### Representational: the five sets

| Set | Status line | Question it answers |
| --- | --- | --- |
| **Effective** | `CapEff` | What can the process use **right now**? |
| **Permitted** | `CapPrm` | What can it **switch on** without launching anything? |
| **Bounding** | `CapBnd` | What is the **ceiling** on privilege handed out by later launches? |
| **Inheritable** | `CapInh` | What is **held over** across launches, without being usable by itself? |
| **Ambient** | `CapAmb` | What will an ordinary program **receive ready to use**, even without UID 0? |

Strictly, each *thread* (one line of execution inside a process) has its own five sets. In the single-threaded examples here, "process" is exact.

An **ordinary program** below means one that brings no privilege of its own. The next unit covers the other kind.

**What feeds the new masks at an ordinary launch:**

```mermaid
flowchart LR
    subgraph before["Before the launch"]
        B["Bounding"]
        I["Inheritable"]
        A["Ambient"]
    end
    subgraph after["After an ordinary launch"]
        P["New Permitted"]
        E["New Effective"]
    end
    B -->|"UID 0 only"| P
    I -->|"UID 0 only"| P
    A -->|"any UID"| P
    P -->|"same contents"| E
    E -->|"checked at each privileged operation"| K["Kernel capability check"]
```

Notice what has **no arrow** into the new sets: the old Permitted and old Effective. That is why T3 did not survive T4.

#### Abstract: the invariant rules

Two symbols help. $A \subseteq B$ means "everything in A is also in B." $A \cup B$ means "everything in A **or** B."

1. **Always:** $\text{Effective} \subseteq \text{Permitted}$.
2. **While one program runs:** Permitted can shrink but never grow.
3. **Ambient has two requirements:** a capability can be in Ambient only while it is in both Permitted and Inheritable. Removing it from either removes it from Ambient.
4. **Ordinary launch, UID 0:** new Permitted = new Effective = $\text{Inheritable} \cup \text{Bounding}$.
5. **Ordinary launch, non-root:** new Permitted = new Effective = Ambient.
6. **Any launch:** Inheritable and Bounding carry over unchanged, and new Permitted stays within $\text{Inheritable} \cup \text{Bounding}$.

These are the default Linux launch rules, within one user namespace.

#### Worked example: from PodSpec to prediction

A *PodSpec* is the part of a Kubernetes manifest (the orchestrator's configuration file) that describes which containers to run and how.

```yaml
spec:
  containers:
    - name: web
      image: registry.example.com/web:1.4
      securityContext:
        runAsUser: 0
        capabilities:
          drop: ["ALL"]
          add: ["CHOWN", "NET_BIND_SERVICE"]
```

Inside the running container, `grep '^Cap' /proc/1/status` shows:

```text
CapInh: 0000000000000000
CapPrm: 0000000000000401
CapEff: 0000000000000401
CapBnd: 0000000000000401
CapAmb: 0000000000000000
```

1. **Decode.** `0x401` is bit 0 plus bit 10: `CHOWN` and `NET_BIND_SERVICE`. This matches the `add` list.
2. **Use now.** Read `CapEff`: both.
3. **Switch on.** Read `CapPrm`: both, so nothing extra is hidden.
4. **Later launch.** The UID is 0, so take $\text{Inh} \cup \text{Bnd}$ = `0x401`. A shell started by an attacker gets both.
5. **Harden.** Suppose the application listens on port 8080 and never changes file owners. It needs neither capability, so delete the `add` line.
6. **State an invariant and a probe.** "All five masks are zero." Rerun the `grep`. The probe fails if any line has a non-zero digit.

### First-Principles Mechanism & Misconceptions

**Why separate "using" from "holding"?** The kernel consults Effective at the moment of a privileged operation. Permitted limits what the program may put there. A careful program keeps a capability lowered until the one moment it needs it. If a bug or a hostile input steers its *normal* code into a file operation at another time, the capability is off.

This protection has a limit. An attacker who can run **their own code** in the process can raise the bit first.

**Why a Bounding set?** Rules about the current program say nothing about the next one. The Bounding set follows the process through copies and launches. Entries can be removed but not restored within the same user namespace.

**Why Inheritable and Ambient?** A non-root process loses Permitted and Effective at an ordinary launch unless something carries them over. Inheritable alone does not do that for an ordinary program. Ambient, added in Linux 4.3, does.

#### Misconception 1: "Only the Effective set matters for risk"

> [!question] Predict  
> An audit script reports a process as harmless whenever `CapEff` is zero. Name two different ways such a process could still end up using a capability.

> [!check]- Answer & Why  
> **Refute:** there are at least two routes.
>
> - The bit is in `CapPrm`, so code in the process raises it.
> - The process is UID 0 and the bit is in `CapBnd` or `CapInh`, so launching any ordinary program delivers it into Effective.
>
> **Repair:** Effective describes this instant. For risk, read `CapPrm` for what can be switched on, then use the UID with `CapInh`, `CapBnd`, and `CapAmb` to work out what a launch can deliver.

#### Misconception 2: "Lowering a capability from Effective removes it permanently"

> [!question] Predict  
> A UID 0 startup program lowers `CAP_NET_ADMIN` in Effective, then launches the real application. The Bounding set still contains it. Does the application have it?

> [!check]- Answer & Why  
> **Yes.**
>
> **Refute:** lowering only clears a bit in Effective. Permitted still has it, and the UID 0 launch rule rebuilds both sets from $\text{Inh} \cup \text{Bnd}$ anyway.
>
> **Repair:** to remove it for good from a UID 0 process, take it out of Bounding, Inheritable, Permitted, and Effective. Ambient then loses it automatically.

#### Boundary conditions

- **Leaving UID 0.** When a process switches all its user IDs from 0 to non-zero, the kernel by default clears Permitted, Effective, and Ambient. Inheritable and Bounding stay. A program can ask to keep Permitted, which is how a state like the Entry Prediction can arise.
- **Bounding does not revoke.** Removing a bit from Bounding leaves copies already in Permitted, Effective, Inheritable, or Ambient where they are.
- **User namespaces.** All five masks are relative to the process's user namespace. A full mask inside a child user namespace is not full privilege over the host.
- **Not a virtual machine.** Five zero masks do not give a container its own kernel. Its system calls still go to the kernel shared with the host, so a flaw in that kernel can still matter.

### Contrasting Cases

Read the columns side by side. A, B, and C each use `CAP_NET_ADMIN` (`0x1000`).

|  | A: quiet but armed | B: ceiling only | C: carried across | Non-example: a bit that grants nothing yet |
| --- | --- | --- | --- | --- |
| UID | 1000 | 1000 | 1000 | 1000 |
| `CapInh` | `0` | `0` | `0x1000` | `0x1000` |
| `CapPrm` | `0x1000` | `0` | `0x1000` | `0` |
| `CapEff` | `0` | `0` | `0x1000` | `0` |
| `CapBnd` | `0x1000` | `0x1000` | `0x1000` | `0` |
| `CapAmb` | `0` | `0` | `0x1000` | `0` |
| Use now? | no | no | **yes** | no |
| Switch on? | **yes** | no | already on | no |
| Ordinary program after launch gets it? | no | no | **yes** | no |

B and the non-example both have a non-zero mask but no usable capability. Neither is proven safe against every launch, because the bit is still within $\text{Inh} \cup \text{Bnd}$. Whether a program can turn that ceiling into real privilege is the next unit's question.

#### Faded example: you finish it

```yaml
securityContext:
  runAsUser: 1000
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
```

```text
CapInh: 0000000000000000
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 0000000000000400
CapAmb: 0000000000000000
```

> [!question] Complete steps 2 to 5
>
> 1. **Decode (done):** `0x400` is `NET_BIND_SERVICE`, present only in Bounding.
> 2. **Use now:** ?
> 3. **Switch on:** ?
> 4. **After an ordinary launch:** ?
> 5. **Did the `add` line give the application what its author likely intended?**

> [!check]- Answer & Why  
> 2. **Nothing.** `CapEff` is zero.  
> 3. **Nothing.** `CapPrm` is zero, so there is nothing to raise from.  
> 4. **Nothing.** The process is non-root and Ambient is empty.  
> 5. **No.** The `add` line left the capability in the ceiling only. A manifest states a request; the status file shows the result. One fix is to have the application listen on a high port such as 8080 and remove the `add` line, which also lowers the ceiling to zero.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Which set does the kernel consult for a privileged operation? What does each of the other four control?

> [!check]- Answer & Why  
> The kernel consults **Effective**. The others control how privilege can reach it:
>
> - **Permitted** limits what can be raised now.
> - **Bounding** caps what later launches can hand out, and limits what can be newly added to Inheritable.
> - **Inheritable** is kept across launches but is not usable by itself.
> - **Ambient** delivers capabilities to ordinary programs across a launch, including for non-root processes.

> [!question] 2. Discrimination  
> Both processes run as UID 1000, have `CapEff` zero, and have `CapBnd` = `0x2000`.
>
> - **P:** `CapInh` = `0x2000`, `CapPrm` = `0`, `CapAmb` = `0`
> - **Q:** `CapInh` = `0x2000`, `CapPrm` = `0x2000`, `CapAmb` = `0x2000`
>
> Each launches an ordinary program. Which new program can build network packets by hand, and why?

> [!check]- Answer & Why  
> **Only Q's.** For a non-root ordinary launch, new Permitted and Effective come from Ambient. Q's empty Effective set does not matter, because it is not a source for the launch. P has the bit in Inheritable, which alone delivers nothing to an ordinary program.

> [!question] 3. Novel transfer  
> A scheduled job in a container runs as UID 0 with no separate user namespace. An attacker controls it.
>
> 
>
```text
CapInh: 0000000000000000
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 0000000002000000
CapAmb: 0000000000000000
```
>
> What can the attacker do about the system clock? Give a fix, an invariant, and a probe.

> [!check]- Answer & Why  
> **Path:** `0x2000000` is bit 25, `CAP_SYS_TIME`. Nothing is usable or raisable now. But the process is UID 0, so launching any ordinary program gives it $\text{Inh} \cup \text{Bnd}$ in Permitted and Effective. That new program can set the clock, which the container shares with the host.
>
> **Fix:** drop all capabilities in the container's configuration so the Bounding set is empty. Also run the job as non-root if it does not need UID 0.
>
> **Invariant:** `CAP_SYS_TIME` is absent from all five sets.
>
> **Probe:** read the `Cap` lines of the job's process and check bit 25 in each. The probe fails if any of them has it set.

> [!question] 4. Spiral link (ch02.it01: root in pieces)  
> A teammate says: "Capabilities split root into pieces, so UID 0 no longer matters once we have trimmed `CapEff`." What is wrong?

> [!check]- Answer & Why  
> The pieces are real, but UID 0 still changes the launch rule: the kernel refills Permitted and Effective from $\text{Inheritable} \cup \text{Bounding}$. Trimming Effective therefore does not last. UID 0 also still matches the owner permission bits on root-owned files, with no capability needed. Reduce both: the sets **and** the UID.

### Retention Anchors

**Primitives**

- **Effective:** use now.
- **Permitted:** may switch on.
- **Bounding:** ceiling for later launches.
- **Inheritable:** held over, inert by itself for ordinary programs.
- **Ambient:** delivered through ordinary launches.

**Causal edges**

- In Permitted → can be raised into Effective → passes the capability check.
- UID 0 + ordinary launch → $\text{Inh} \cup \text{Bnd}$ becomes Permitted and Effective.
- Non-root + ordinary launch → Ambient becomes Permitted and Effective.
- Removed from Permitted or Inheritable → removed from Ambient.

**Refuted misconceptions**

- "Only Effective matters." Permitted and the launch sources can refill it.
- "Lowering is permanent." Lowering is a reversible off switch.
- "A short mask makes a container like a VM." The kernel is still shared.
