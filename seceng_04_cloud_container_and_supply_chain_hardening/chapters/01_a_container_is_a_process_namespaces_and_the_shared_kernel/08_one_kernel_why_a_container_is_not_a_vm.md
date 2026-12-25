## One Kernel: Why a Container Is Not a VM

### Advance Organizer

You are in Chapter 1, *A Container Is a Process*. In **ch01.it07, Build Isolation by Hand**, you gave a process its own namespaces and resource limits using ordinary kernel features.

This unit asks what you did *not* give it: **its own kernel**. That decides how far an attack can spread when the kernel itself has a bug, which is the first link to check in any container-breakout path.

| You already know | This unit adds |
| --- | --- |
| Namespaces change what a process sees | They do not change **which kernel** serves it |
| A container is an ordinary host process | All such processes expose one **shared attack surface** |
| A kernel answers system calls | A **virtual machine** or **sandboxed runtime** changes which kernel answers |

> [!question] Entry Prediction  
> A container built from a Debian image runs on an Ubuntu machine, with every namespace type separated.
>
> 1. Whose kernel version does `uname -r` (print the running kernel's release) show inside it?
> 2. If code inside triggers a serious kernel bug, can other containers be affected?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The Ubuntu machine's kernel.** The Debian image supplies files and programs. It does not boot a kernel.
> 2. **Yes.** Every container on that machine is served by the same kernel. Namespaces are records *inside* that kernel, so a flaw in the kernel sits underneath them.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three shells on one physical machine

Three terms first:

- A **virtual machine (VM)** is a software-imitated computer that boots **its own kernel**, called the *guest kernel*.
- The **hypervisor** is the host-side software that creates VMs and controls their access to the real hardware.
- The **boot ID** is a random identifier a kernel generates each time it starts. It is readable at `/proc/sys/kernel/random/boot_id`.

The outputs below are illustrative.

```console
# Shell 1: directly on the host
host$ uname -r
6.8.0-45-generic
host$ cat /proc/sys/kernel/random/boot_id
3f1c9a52-7d0e-4b8a-9c11-2a6f0e5d8b41
host$ readlink /proc/self/ns/pid
pid:[4026531836]

# Shell 2: inside a container on that host
ctr# uname -r
6.8.0-45-generic                          <- same
ctr# cat /proc/sys/kernel/random/boot_id
3f1c9a52-7d0e-4b8a-9c11-2a6f0e5d8b41      <- same
ctr# readlink /proc/self/ns/pid
pid:[4026532198]                          <- different

# Shell 3: inside a VM on that host
vm$ uname -r
6.1.112                                   <- different
vm$ cat /proc/sys/kernel/random/boot_id
b72e04d9-1a5c-4f3e-8e27-90c4d1a7f6b2      <- different
vm$ readlink /proc/self/ns/pid
pid:[4026531836]                          <- same as host!
```

#### Reading the evidence

**Shell 2** has a new PID namespace but the same boot ID. It has a separate *view* and the same *kernel*.

**Shell 3** shows the same namespace number as the host. This does **not** mean they share a namespace. Each kernel gives its first PID namespace that same fixed number. Namespace numbers can only be compared **within one kernel**.

This connects to two earlier units:

- **ch00.it01:** a process asks the kernel for services through system calls.
- **ch01.it01, One Process, Two Views:** one process can have different PIDs inside and outside. There are two views, but still one process and one kernel doing the bookkeeping.

#### Representational: who answers the system call?

A **sandboxed runtime** is a container runtime that puts an extra kernel-like layer between the workload and the host kernel. One design runs the workload in a small VM. Another runs a substitute kernel as an ordinary program on the host.

```mermaid
flowchart TB
    subgraph Ordinary["Ordinary containers"]
        A["Container A"]
        B["Container B"]
    end
    subgraph VMpath["VM boundary"]
        W["Workload"] -->|system calls| GK["Guest kernel"]
    end
    subgraph Sandbox["Application-kernel sandbox"]
        S["Workload"] -->|system calls| SK["Substitute kernel, a host process"]
    end
    A -->|system calls| HK["Host kernel"]
    B -->|system calls| HK
    GK -->|virtual hardware requests| HV["Hypervisor, host side"]
    HV --> HK
    SK -->|limited system calls| HK
```

#### Abstract: the reach rule

Let $k$ be the kernel that answers a workload's system calls.

$$
\text{reach of a full compromise of } k = \text{everything } k \text{ manages}
$$

To get beyond $k$, an attacker needs **another precondition**: a second flaw in the surrounding boundary, or an access path that was deliberately opened, such as a shared directory or a stolen credential.

---

### First-Principles Mechanism & Misconceptions

#### Shared-kernel attack surface

The **shared-kernel attack surface** is all the host kernel code that a container can cause to run, mainly by making system calls.

Why don't namespaces remove it? A namespace changes **which objects a request can name**: which PIDs, which mounts, which network interfaces. The request is still carried out by host kernel code. If that code has a memory or logic error, the error happens inside the component that enforces the namespaces.

A **control group** does not help here either. It limits *how much* memory or processor time a workload uses, not *which kernel code* it can reach.

#### A real case: "Copy Fail" (CVE-2026-31431)

A **CVE** number is a public identifier for a known vulnerability. One new term is needed: the **page cache** is the kernel's in-memory copy of file contents, reused for later reads.

This flaw, publicly disclosed on April 29, 2026, sat in the kernel's cryptography code. It let an unprivileged attacker overwrite 4 bytes in the cached copy of any file they could read. Because that cache is shared between containers and the host, the damage could cross container lines. [github](https://github.com/3jee/copy-fail-go)[microsoft](https://www.microsoft.com/en-us/security/blog/2026/05/01/cve-2026-31431-copy-fail-vulnerability-enables-linux-root-privilege-escalation/)

The causal chain:

1. The attacker runs code in container A. This is the foothold.
2. A can *read* a file whose cached copy others also use. Two containers from the same image can be reading the same underlying file.
3. The bug changes the cached copy, even though A has no write permission.
4. Another process, possibly more trusted, reads or runs the altered copy.

Step 4 matters. The kernel flaw crosses the boundary, but **how far the attack gets depends on who else uses that file**. One published test found no host escape where the file belonged only to the container, and an escape where a host directory was mounted in. [github](https://github.com/SeanRickerd/cve-2026-31431/blob/main/README.md)

#### Misconception 1: "Containers give VM-grade kernel isolation"

> [!question] Predict  
> A team says: "Our container has its own hostname, its own PID 1 and its own root filesystem. It behaves like a separate machine, so it has a separate kernel." Which observation would prove them wrong?

> [!check]- Answer & Why  
> **Refute:** its boot ID is identical to the host's. Its `uname -r` matches too.
>
> **Repair:** hostname, PID numbering and root filesystem are *views* the shared kernel presents. A VM differs because a second kernel actually boots. "Looks like a separate machine" and "has a separate kernel" are different claims.

#### Misconception 2: "With every namespace in place, a kernel bug stays inside"

> [!question] Predict  
> A team adds user, PID, mount, network, IPC and UTS namespaces. Does this contain a flaw that lets any process corrupt kernel memory?

> [!check]- Answer & Why  
> **Refute:** no. All six are implemented by the kernel being corrupted.
>
> **Repair:** namespaces are still worthwhile. They block many ordinary access paths, and may make a particular exploit harder. But they are not a second boundary under the kernel. To contain kernel flaws, change which kernel receives the workload's system calls, and patch the host.

#### How the two stronger boundaries work

|  | VM | Application-kernel sandbox |
| --- | --- | --- |
| Who receives system calls | A real guest Linux kernel | A substitute kernel running as a host process |
| Example | Kata Containers (a small VM per pod) | gVisor (its substitute kernel is called the *Sentry*) |
| Bug in the ordinary Linux kernel | Guest copy: damage stays in that VM unless a second flaw exists | The workload's calls mostly do not reach the vulnerable host code directly |
| What can still fail | Guest kernel, hypervisor, shared resources | The Sentry, the host kernel, shared resources |

gVisor's documentation explains that the Sentry handles system calls itself but may make a limited set of calls to the host kernel. So the host surface is **smaller, not zero**. Some features, including certain device drivers, are passed through to the host, and flaws in those drivers remain exploitable surface. [gvisor](https://gvisor.dev/docs/architecture_guide/intro)[Wikipedia](https://en.wikipedia.org/wiki/GVisor)

#### Boundary conditions

- **A patched host does not patch a guest.** A VM with its own vulnerable kernel is still vulnerable *inside*.
- **Containers inside one VM share its guest kernel.** The reach rule applies again at that level.
- **A cloud "host" is often itself a VM.** A bug in its kernel reaches the containers on that VM. Reaching a neighboring VM needs a further flaw.
- **A second kernel does not undo configuration.** Mounted host directories, network access and credentials remain usable.

#### Worked example: tracing reach from a manifest

Kubernetes is an **orchestrator**, a program that runs containers across many machines. Each machine is a **node**. A **pod** is a group of containers placed together on one node, and its `spec` section (the *PodSpec*) says how to run them.

Node `node-1` runs two pods. `payroll` holds a database credential. `uploader` processes files sent by strangers.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: uploader
spec:
  containers:
    - name: convert
      image: registry.example/convert:1.4
```

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Find the foothold | A malicious file gives code execution in `uploader` | Reach is measured from where the attacker starts |
| 2. Find the kernel | No `runtimeClassName`, so it uses the cluster default. Assume that is an ordinary runtime | This decides who receives system calls |
| 3. Apply the reach rule | A kernel takeover affects everything on `node-1` | Namespaces sit inside that kernel |
| 4. Name the victim | `payroll`'s processes and credential are exposed | An attack path ends at something valuable |

The hardened version selects a different runtime:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass          # a named runtime choice for the cluster
metadata:
  name: vm-isolated
handler: kata               # what the nodes actually run
---
apiVersion: v1
kind: Pod
metadata:
  name: uploader
spec:
  runtimeClassName: vm-isolated
  containers:
    - name: convert
      image: registry.example/convert:1.4
```

Now a kernel takeover from `uploader` reaches its **guest**. Getting to `payroll` through the kernel needs a second flaw.

**Invariant:** the untrusted workload never shares a kernel with `payroll`.

**Probe that can fail:** read the boot ID in `uploader` and on `node-1`. If they match, the invariant is broken. A mismatch is necessary evidence; also check the `handler` and the node's runtime setup.

#### Faded example: your turn

A third pod is added to `node-1`. Assume `gvisor` correctly selects gVisor.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-shipper
spec:
  runtimeClassName: gvisor
  containers:
    - name: ship
      image: registry.example/ship:2.0
      volumeMounts:
        - name: nodelogs
          mountPath: /logs
  volumes:
    - name: nodelogs
      hostPath:             # a directory from the node itself
        path: /var/log
```

> [!question] Complete the trace
>
> 1. Foothold: code execution in `ship`.
> 2. Kernel receiving its system calls: ______
> 3. Effect of an ordinary host-kernel system-call bug: ______
> 4. A path the sandbox does **not** remove: ______

> [!check]- Answer & Why  
> 2. **The Sentry**, gVisor's substitute kernel.  
> 3. **The direct route is much harder**, because the workload's call is handled by the Sentry and does not simply run the flawed host code. It is not impossible: the Sentry still uses the host kernel.  
> 4. **The mounted `/var/log`.** The attacker can read whatever the mount and permissions allow, and write if they allow that. No kernel bug is needed. Remove the mount if unnecessary. If it is needed, narrow the path and add `readOnly: true`, remembering that read-only still permits reading secrets found in logs.

---

### Contrasting Cases

|  | Case A: VM-based pod | Case B: gVisor pod | **Non-example:** namespaced container with limits |
| --- | --- | --- | --- |
| Separate views? | Yes | Yes | Yes |
| Separate kernel-like layer? | Yes, a guest Linux kernel | Yes, a substitute kernel | **No** |
| `uname -r` shows | The guest's release | A value gVisor supplies | The host's release |
| Ordinary kernel takeover from the workload | Reaches the guest | Must deal with the Sentry first | Reaches the whole node |
| Is it a sandboxed runtime? | Yes | Yes | **No, however tidy it looks** |

Current gVisor releases report `4.19.0-gvisor`, while releases from before late April 2026 reported plain `4.4.0`. That string is chosen by the software. It does not describe the host, and it is not proof of isolation on its own. [github](https://github.com/curie-eng/curie/issues/4420)

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why adding more namespaces cannot contain a host-kernel flaw.

> [!check]- Answer & Why  
> Namespaces are bookkeeping enforced **by** the host kernel. System calls from the container still execute that kernel's code. A flaw that takes over the enforcer also defeats what it enforces.

> [!question] 2. Discrimination  
> Machine M reports release `6.8.0-45-generic` and boot ID `aaa…`. Classify X, Y and Z relative to M.
>
|  | `uname -r` | Boot ID |
| --- | --- | --- |
| X | `6.8.0-45-generic` | `aaa…` |
| Y | `6.8.0-45-generic` | `c41…` |
| Z | `4.19.0-gvisor` | `e09…` |

> [!check]- Answer & Why
>
> - **X shares M's kernel**, for example as an ordinary container. The boot ID matches.
> - **Y runs a different kernel instance** with the same release, such as a VM or another machine. Equal versions do not prove a shared kernel.
> - **Z is consistent with a gVisor sandbox.** Confirm with the runtime configuration. These two values alone do not show that Z runs on M.

> [!question] 3. Novel transfer  
> A review finds this, on nodes where `runc` is the common ordinary container runtime. The team writes: "Untrusted jobs are sandboxed, and our image is Alpine, so host Ubuntu kernel bugs don't apply." Judge both claims and give the fix.
>
> 
>
```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: sandboxed
handler: runc
```

> [!check]- Answer & Why
>
> - **"Sandboxed" is false.** The name is only a label. The `handler` selects an ordinary runtime, assuming the node maps `runc` in the standard way.
> - **"Alpine avoids Ubuntu kernel bugs" is false.** An image supplies files, not the running kernel.
> - **Fix:** install a VM-based or gVisor runtime on the nodes, point `handler` at it, have untrusted pods set `runtimeClassName`, and keep patching the node kernel. Verify from inside a running pod that its boot ID differs from the node's.

> [!question] 4. Spiral link  
> A program is PID 1 inside a container and PID 48211 on the host. It makes a system call. How many processes and how many kernels are involved? What changes if it runs inside a VM instead?

> [!check]- Answer & Why  
> **One process and one kernel.** The two PIDs are two views of the same process (ch01.it01), and the call goes to the host kernel (ch00.it01).
>
> Inside a VM, the call goes to the **guest kernel**. The host does not list the guest's process as an ordinary process of its own. It sees the software running the VM.

---

### Retention Anchors

**Primitives**

- **Shared-kernel attack surface:** host kernel code a workload can cause to run.
- **VM:** a software computer with its own guest kernel.
- **Sandboxed runtime:** adds a kernel-like layer between workload and host, either a small VM or a substitute kernel.

**Causal edges**

- Same kernel → a kernel takeover reaches everything that kernel manages.
- Second kernel → crossing needs a further flaw or an open access path.
- Mounts and credentials → paths that no extra kernel removes by itself.

**Refuted**

- ✗ "A container isolates the kernel like a VM." Its boot ID shows one shared kernel.
- ✗ "All namespaces in place means kernel bugs stay inside." The bug is in what enforces them.

**One question to ask of any manifest:** *which kernel receives this workload's system calls, and who else depends on it?*
