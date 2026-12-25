## Privileged Mode: Many Guards Off at Once

### Advance Organizer

**Where you are:** Chapter 3 of 10 — *Breaking Out, and Building Images That Resist* — Unit 27 of 80 (`ch03.it04`).

**What you already have, briefly refreshed:**

- `ch02.it05` *Reading a Seccomp Profile* — a seccomp profile is a per-syscall allow/deny table; recall that it can fail open (default-allow) or closed (default-deny).
- `ch02.it07` *Mandatory Access Control Profiles* — an LSM policy (path-based like AppArmor, or label-based like SELinux) adds a second, independent check on top of ordinary permission bits and capabilities.
- `ch03.it02` *Host Mounts and Control Sockets* — a single writable host path, or a reachable runtime control socket, can be enough for a container to reach outside itself.
- `ch03.it03` *Dangerous Capabilities and Shared Host Namespaces* — one dangerous capability, combined with a shared (not separate) namespace, is already a chained attack precondition.

Each prior unit examined **one guard at a time**: one dangerous capability, one shared namespace, one writable mount. This unit asks a different question: what happens when a single flag turns off *all* of these guards simultaneously? That configuration is common enough in the wild — build agents, monitoring daemons, and "just make it work" fixes all reach for it — that you need to recognize it instantly from inspection output, not from the word "privileged" in a config file.

> [!question] Entry Prediction  
> A teammate says: *"The privileged flag just means the container runs as root inside — like `sudo` for containers."* Before reading on, write down your own prediction: if you compare the inspection output of a default container against a privileged one, which fields do you expect to differ? And — separately — would giving a **default** (non-privileged) container's process UID 0 alone be enough to get a host root shell?

> [!check]- Answer & Why  
> It is **not** just a user-ID change. You should expect *at least four* independent fields to differ: the capability bitmasks (`CapPrm`/`CapEff`/`CapBnd`), the seccomp setting (moves to "unconfined"), the MAC/LSM setting (moves to "unconfined" or disabled), and the device-cgroup rule (moves to "allow all"). Plain UID 0 inside a default container is *not* enough for a host root shell: that process is still capability-limited, seccomp-filtered, and MAC-confined, as you saw in `ch03.it03`. "Root inside" and "root-equivalent against the host kernel" are different claims — collapsing them is exactly the misconception this unit refutes.

---

### Concrete-to-Abstract Model

**Grounded case.** Here is inspection output for the *same base image*, started two ways. Field names follow standard container-runtime inspection vocabulary; treat them as data, not brand endorsement.

```plaintext
Default container                    Privileged container
----------------------------------   ----------------------------------
"Privileged": false                  "Privileged": true
"CapAdd": []                         "CapAdd": ["ALL"]
"CapDrop": ["ALL"]                   "CapDrop": []
"SecurityOpt": [                     "SecurityOpt": [
   "seccomp=default.json",              "seccomp=unconfined",
   "apparmor=container-default"]        "apparmor=unconfined"]
"DeviceCgroupRules": [               "DeviceCgroupRules": [
   "c 1:3 rwm",  # /dev/null only       "a *:* rwm"]  # ALL devices
   "c 1:5 rwm", ...]
/dev contents: null, zero, random,   /dev contents: full host /dev tree,
  urandom, tty, console, pts/*         including /dev/sda*, /dev/kmsg,
                                       /dev/mem, host loop devices, etc.
```

The same contrast shows up in `/proc/<pid>/status` for the container's main process — the capability lines you learned to read as hexadecimal bitmasks:

```plaintext
Default:    CapPrm: 00000000a80425fb   (narrow set, several bits 0)
            CapEff: 00000000a80425fb
Privileged: CapPrm: 0000003fffffffff   (every defined bit set to 1)
            CapEff: 0000003fffffffff
```

**New concept 1 — Privileged container.** A *privileged container* is one started with a flag that does not set one guard to a looser value — it collapses **capabilities, seccomp, the MAC/LSM layer, and the device cgroup** to their most permissive setting *all at once*, as one bundled action. That bundling is the actual definition; "runs as root" is a side effect learners notice first because it is the most visible, not because it is the mechanism.

**New concept 2 — Host device access.** `/dev` entries are files that represent real host hardware (disks, memory, the kernel's own message ring buffer). A default container's device cgroup rule only allows a short, harmless allowlist (`/dev/null`, `/dev/zero`, a pseudo-terminal, …). A privileged container's device cgroup rule is `a *:* rwm` — **a**ll major/minor device numbers, **r**ead, **w**rite, **m**knod — and its `/dev` is bind-mounted from the real host, including raw block devices that hold entire filesystems.

**New concept 3 — Writable kernel interface.** Pseudo-filesystems like `/sys` (sysfs) and parts of `/proc` are not ordinary files — reading or writing them reads or reprograms live kernel state. A default container mounts most of these read-only or hides them entirely. A privileged container mounts them read-write, exposing kernel-tuning and kernel-module-adjacent interfaces to a process that is still, physically, just another entry in the host's process table.

#### Structural view

```mermaid
graph TD
    subgraph "Default container process"
        D1[Capabilities: narrow set] -->|must pass| D2[Seccomp: default profile]
        D2 -->|must pass| D3[MAC/LSM: confined profile]
        D3 -->|must pass| D4[Device cgroup: short allowlist]
        D4 --> DK[Host kernel: narrow reachable surface]
    end
    subgraph "Privileged container process"
        P1[Capabilities: full set] -->|nothing to check| P2[Seccomp: unconfined]
        P2 -->|nothing to check| P3[MAC/LSM: unconfined]
        P3 -->|nothing to check| P4[Device cgroup: allow all]
        P4 --> PK[Host kernel: full reachable surface]
    end
```

**The invariant.** Recall "layered refusal: every check must pass" from `ch02.it08`. The invariant this unit adds a probe for:

> A container's effective reach into host kernel state and hardware is bounded by the **intersection** of its namespace scope, capability set, seccomp filter, and MAC policy — never by any single one of these examined alone.

**Probe that can fail:** inspect the container and check four fields together — `Privileged`, `SecurityOpt` (for `unconfined`), `CapEff` (for the full bitmask), and the device-cgroup rule (for `a *:* rwm`). If **any** of the four shows the permissive value, treat the whole configuration as failing the invariant, even if the other three look fine — because, as you will see next, one of these alone is already an attack precondition.

---

### Worked → Faded Practice + Misconception Repair

**Worked example: one complete host-reach path from a privileged container.**

Using precondition–action–gain notation from `ch03.it03`:

| Step | Precondition | Action | Gain |
| --- | --- | --- | --- |
| 1 | Device cgroup = `a *:* rwm`, full `/dev` bind-mounted | List `/dev`; find the host's root block device node (e.g. a disk device entry absent from any default container) | Visibility of a host storage device from inside the container |
| 2 | `CAP_SYS_ADMIN` present (part of the full capability set) + a device node for that host disk | Mount that block device at a directory inside the container | Read-write access to the **host's actual filesystem tree**, from inside the container |
| 3 | Host filesystem now mounted r/w inside the container | Modify a file the host executes on its own schedule (e.g. a host-side scheduled-job definition, or an authorized-credentials file) | Code execution on the **host**, outside the container's own confinement, at whatever privilege that host mechanism runs with |

A second, faster path exists that never touches disk at all: a writable kernel interface under a mounted cgroup hierarchy can expose a "release agent" file — a path the host kernel itself is told to execute, outside any namespace, whenever a cgroup empties. If that file is writable (it only is when the MAC/LSM layer is unconfined *and* the mount is read-write), a privileged container can register an arbitrary host-side command there. **Evidence for this step** is exactly the writable-kernel-interface concept just introduced: the gain comes from the interface being *writable and kernel-executed*, not from any file-content trick.

Both paths share one **cut point**: either one, alone, breaks the invariant above. Removing `CAP_SYS_ADMIN` alone defeats path one. Keeping the MAC layer confined (not unconfined) alone defeats path two. Neither requires removing the *other* guard to close the hole — which is itself evidence against collapsing "privileged" into a single on/off idea.

> [!check]- Faded step — fill in the missing precondition  
> Given: a container has `CAP_SYS_ADMIN`, an unconfined MAC profile, and a mounted (but read-only) cgroup hierarchy. The release-agent path above does **not** work. What single precondition from the table is missing, and why does its absence alone stop the chain?
>
> **Answer:** The cgroup mount is read-only. Step 2 of the release-agent path requires the interface to be *writable*, not merely reachable. Capability and MAC confinement being loosened is not sufficient by itself — the invariant is an intersection, so a single remaining restriction (read-only mount) is enough to block the path, exactly as the cut-point idea predicts.

**Misconception repair 1 — "Privileged just means running as root inside."** Refuted directly by the table: UID 0 inside a *default* container still faces the full chain (capabilities → seccomp → MAC → device cgroup) at every step. It is the **bundled removal of all four guards**, not the user ID, that produces steps 1–3.

**Misconception repair 2 — "Default seccomp and MAC profiles still apply even when privileged is set."** The inspection output is explicit evidence against this: `SecurityOpt` for a privileged container reads `seccomp=unconfined` and `apparmor=unconfined` (or an equivalent SELinux-disabling setting) — these are not loosened defaults, they are the **default profile replaced with no profile at all**. There is no filter left to read; "default" and "none" are different states, and only an inspection probe — not an assumption — tells you which one you have.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> `ch01.it08` established that a container is not a VM because it shares the host kernel. Explain, using that fact, why a *privileged* container is still not equivalent to a virtual machine — even though it now has full host capabilities and full host device access.

> [!check]- Answer & Why  
> A VM's isolation boundary is a second kernel (the guest kernel) running under a hypervisor; a flaw inside the guest does not, by itself, hand you the host kernel. A privileged container has no second kernel at any point — removing capabilities, seccomp, MAC confinement, and device-cgroup limits only removes the **container runtime's own extra guards** around a process that was always running directly on the single host kernel. "Privileged" maximizes reach *within* an already shared-kernel boundary; it does not add a boundary. This is also why the paths in the worked example end at host code execution rather than at some intermediate guest layer — there was never a second kernel to stop at.

> [!question] Novel application  
> You inspect an unseen container. Its `Privileged` field reads `false`. But `CapAdd` lists `SYS_ADMIN`, and `/dev/mem` from the host has been individually bind-mounted in. `SecurityOpt` still shows the default seccomp profile and a confined AppArmor profile. Using the probe from this unit, is this container "functionally privileged"? What would you check next, and in what order, tying this back to `ch02.it08`'s "which layer said no" idea?

> [!check]- Answer & Why  
> No single field says `true` for "privileged," but the probe checks four fields independently, not the `Privileged` label itself. `CAP_SYS_ADMIN` plus a writable host memory device node is already a known host-reach precondition on its own (direct physical memory access), regardless of what the label says. The next check is **not** "is it privileged" but "which of the four guards, if any, still refuses this specific action" — per `ch02.it08`, you test the actual operation (e.g. attempt to use `/dev/mem`) and read which layer returns the denial, rather than trusting a summary flag. Here, seccomp and MAC are still confined, so *they* may be the layer that still says no to a given syscall even though capability and device access alone look dangerous — the only way to know is to probe each layer against the specific action, not to read one label and stop.

---

### Retention Anchors

**Core primitives introduced:** Privileged container · Host device access · Writable kernel interface.

**Causal edges:**

- privileged flag → {capabilities: full bitmask, seccomp: unconfined, MAC/LSM: unconfined, device cgroup: allow-all} — one action, four simultaneous effects.
- full `/dev` + `CAP_SYS_ADMIN` → mount host disk → host filesystem write → host-scheduled code execution.
- writable kernel interface (e.g. a cgroup release-agent path) + unconfined MAC → direct host-side command execution, no disk step needed.
- any **one** of the four guards remaining confined is sufficient to break a given chain — the invariant is an intersection, so partial loosening is not automatically safe, but a single untouched guard is not automatically unsafe either; each action must be checked against its actual required precondition.

**Boundary conditions:**

- A user-namespace UID remap changes what "privileged" can reach from inside versus outside that namespace — privilege is still relative to a namespace, as established earlier; this unit assumed no such remap.
- A sandboxed runtime or a VM-backed runtime bounds "privileged" at a guest kernel, not the real host kernel — the mechanism in this unit assumes a shared-kernel container runtime, which is the ordinary case this chapter has been building toward.
