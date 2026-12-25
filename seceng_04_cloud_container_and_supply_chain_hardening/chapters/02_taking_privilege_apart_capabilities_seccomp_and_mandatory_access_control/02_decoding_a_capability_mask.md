## Decoding a Capability Mask

### Advance Organizer

**Goal.** Take a capability line from `/proc/<pid>/status` and name every capability in it, digit by digit, with no decoder tool.

**Refreshers.**

- A **Linux capability** (ch02.it01) is one named piece of root's power, which the kernel checks before a privileged operation and which a container configuration can drop or add.
- The only arithmetic needed is adding small whole numbers, multiplying by 4, and dividing by 4 with a remainder.

**Where this sits.** In ch00.it01, a process asked the kernel for work through system calls, and `/proc` showed the kernel's records about processes. Capabilities are one of those records. `status` is the text view of them.

```mermaid
flowchart LR
    A["Manifest requests<br/>drop / add"] --> B["Container runtime<br/>sets up the process"]
    B --> C["Kernel records<br/>capabilities per process"]
    C --> D["/proc/PID/status<br/>shows a hex mask"]
    D --> E["You decode it<br/>into names"]
    E --> F["Compare with what<br/>the manifest promised"]
```

**When to use it.** Use it when reviewing a running container, checking that a manifest change took effect, or reading captured incident output on a machine with no tools.

**Defaults used here.** The kernel is Linux 5.9 or later, and the inspected process runs as UID 0 unless stated otherwise.

> [!question] Entry Prediction  
> Two processes show these masks:
>
> - A: `00000000000000ff`
> - B: `0000000000200000`
>
> Read as an ordinary number, B (2,097,152) is far bigger than A (255). Which process holds **more** capabilities? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **A holds 8 capabilities. B holds 1.**
>
> The mask is not a count. It is a row of independent on/off switches, one per capability. A has eight switches on (numbers 0 to 7). B has a single switch on, number 21, which is `CAP_SYS_ADMIN`, a very broad capability.
>
> So a numerically larger mask can hold fewer capabilities, and one of them can matter more than all eight of A's.

### Conceptual Why: The Mask Is a Row of Switches

#### The concrete thing you are reading

```bash
$ kubectl exec web -- grep Cap /proc/1/status
CapInh: 0000000000000000
CapPrm: 00000000a80425fb
CapEff: 00000000a80425fb
CapBnd: 00000000a80425fb
CapAmb: 0000000000000000
```

`kubectl exec web --` runs a command inside the running container named `web`. `grep Cap` keeps only the lines containing `Cap`. `/proc/1` is the container's namespace init (PID 1).

These are the **capability lines in process status**. Each label names a different list of capabilities that the kernel keeps for the process. What each list is for belongs to the next unit. All five decode the same way, and the examples here decode the `CapEff` line.

#### Bits and hex digits

A **mask** is a number used as a row of yes/no switches. Each switch is a **bit**: `1` means on, `0` means off.

Writing 64 switches as 64 ones and zeros is hard to read, so the kernel prints them in **hexadecimal** (hex), a way of writing numbers with 16 digit symbols: `0`–`9`, then `a`–`f` for ten to fifteen.

Four switches have $2 \times 2 \times 2 \times 2 = 16$ on/off combinations. Hex has exactly 16 symbols. So **one hex digit stands for exactly four bits**, and no digit affects its neighbors. This is why you can decode one digit at a time.

Inside a digit, the four switches are worth **8, 4, 2, 1** from left to right. The digit's value is the sum of the switches that are on. For example, `b` is eleven, and $11 = 8 + 2 + 1$.

#### Numbering starts at the right

Each switch has a **bit position**, and that position **is** the capability number. The rightmost switch is number 0. Numbers increase leftward.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 642 228" width="100%" fill="none" stroke="currentColor" font-family="sans-serif" font-size="14">  
 <title>Hex 425 expanded into capability numbers (svg_diagram)</title>  
 <text x="321" y="18" text-anchor="middle" fill="currentColor" stroke="none">Mask ending in 425, expanded (svg_diagram)</text>  
 <rect x="24" y="30" width="182" height="32" rx="4" />  
 <rect x="230" y="30" width="182" height="32" rx="4" />  
 <rect x="436" y="30" width="182" height="32" rx="4" />  
 <g fill="currentColor" stroke="none" text-anchor="middle">  
 <text x="115" y="51">digit d=2 is "4"</text>  
 <text x="321" y="51">digit d=1 is "2"</text>  
 <text x="527" y="51">digit d=0 is "5"</text>  
 <text x="46" y="82">8</text><text x="92" y="82">4</text><text x="138" y="82">2</text><text x="184" y="82">1</text>  
 <text x="252" y="82">8</text><text x="298" y="82">4</text><text x="344" y="82">2</text><text x="390" y="82">1</text>  
 <text x="458" y="82">8</text><text x="504" y="82">4</text><text x="550" y="82">2</text><text x="596" y="82">1</text>  
 </g>  
 <g fill="currentColor" fill-opacity="0.25">  
 <rect x="70" y="90" width="44" height="32" />  
 <rect x="322" y="90" width="44" height="32" />  
 <rect x="482" y="90" width="44" height="32" />  
 <rect x="574" y="90" width="44" height="32" />  
 </g>  
 <rect x="24" y="90" width="44" height="32" /><rect x="116" y="90" width="44" height="32" /><rect x="162" y="90" width="44" height="32" />  
 <rect x="230" y="90" width="44" height="32" /><rect x="276" y="90" width="44" height="32" /><rect x="368" y="90" width="44" height="32" />  
 <rect x="436" y="90" width="44" height="32" /><rect x="528" y="90" width="44" height="32" />  
 <g fill="currentColor" stroke="none" text-anchor="middle">  
 <text x="46" y="111">0</text><text x="92" y="111">1</text><text x="138" y="111">0</text><text x="184" y="111">0</text>  
 <text x="252" y="111">0</text><text x="298" y="111">0</text><text x="344" y="111">1</text><text x="390" y="111">0</text>  
 <text x="458" y="111">0</text><text x="504" y="111">1</text><text x="550" y="111">0</text><text x="596" y="111">1</text>  
 <text x="46" y="142">11</text><text x="92" y="142">10</text><text x="138" y="142">9</text><text x="184" y="142">8</text>  
 <text x="252" y="142">7</text><text x="298" y="142">6</text><text x="344" y="142">5</text><text x="390" y="142">4</text>  
 <text x="458" y="142">3</text><text x="504" y="142">2</text><text x="550" y="142">1</text><text x="596" y="142">0</text>  
 <text x="321" y="170">bottom row = bit position = capability number</text>  
 <text x="321" y="220">counting starts at the right and moves left</text>  
 </g>  
 <path d="M600 192 L42 192 M54 184 L42 192 L54 200" />  
</svg>

The shaded switches are 0, 2, 5 and 10. That mask holds four capabilities.

#### The rule

Count **digits** from the right, starting at $d = 0$. Inside a digit, call the switch position $p$, where the switches worth 1, 2, 4, 8 have $p = 0, 1, 2, 3$. Then:

$$
n = 4d + p
$$

Here $n$ is the capability number. Each digit to the right of yours accounts for four numbers, hence $4d$.

### Lookup Tables

#### Digit to switch positions

| Digit | Sum | $p$ on | Digit | Sum | $p$ on |
| --- | --- | --- | --- | --- | --- |
| `0` | none | none | `8` | 8 | 3 |
| `1` | 1 | 0 | `9` | 8+1 | 0, 3 |
| `2` | 2 | 1 | `a` | 8+2 | 1, 3 |
| `3` | 2+1 | 0, 1 | `b` | 8+2+1 | 0, 1, 3 |
| `4` | 4 | 2 | `c` | 8+4 | 2, 3 |
| `5` | 4+1 | 0, 2 | `d` | 8+4+1 | 0, 2, 3 |
| `6` | 4+2 | 1, 2 | `e` | 8+4+2 | 1, 2, 3 |
| `7` | 4+2+1 | 0, 1, 2 | `f` | 8+4+2+1 | 0, 1, 2, 3 |

You can always rebuild this table: subtract 8, 4, 2, 1 in that order, whenever each one fits.

#### Capability numbers (the `CAP_` prefix is omitted)

| $d$ | $p=0$ | $p=1$ | $p=2$ | $p=3$ |
| --- | --- | --- | --- | --- |
| 0 | 0 CHOWN | 1 DAC_OVERRIDE | 2 DAC_READ_SEARCH | 3 FOWNER |
| 1 | 4 FSETID | 5 KILL | 6 SETGID | 7 SETUID |
| 2 | 8 SETPCAP | 9 LINUX_IMMUTABLE | 10 NET_BIND_SERVICE | 11 NET_BROADCAST |
| 3 | 12 NET_ADMIN | 13 NET_RAW | 14 IPC_LOCK | 15 IPC_OWNER |
| 4 | 16 SYS_MODULE | 17 SYS_RAWIO | 18 SYS_CHROOT | 19 SYS_PTRACE |
| 5 | 20 SYS_PACCT | 21 SYS_ADMIN | 22 SYS_BOOT | 23 SYS_NICE |
| 6 | 24 SYS_RESOURCE | 25 SYS_TIME | 26 SYS_TTY_CONFIG | 27 MKNOD |
| 7 | 28 LEASE | 29 AUDIT_WRITE | 30 AUDIT_CONTROL | 31 SETFCAP |
| 8 | 32 MAC_OVERRIDE | 33 MAC_ADMIN | 34 SYSLOG | 35 WAKE_ALARM |
| 9 | 36 BLOCK_SUSPEND | 37 AUDIT_READ | 38 PERFMON | 39 BPF |
| 10 | 40 CHECKPOINT_RESTORE |  |  |  |

### Worked Example: A Pod With No Capability Settings

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
    - name: web
      image: registry.example/web:1.4
```

The status output shown earlier gave `CapEff: 00000000a80425fb`. The manifest says nothing about capabilities. What did the container get?

**Step 1: Discard the leading zeros.** This leaves `a80425fb`. *Why:* zero digits have no switches on. Removing zeros on the **left** does not renumber anything, because numbering starts on the right.

**Step 2: Index the digits from the right.**

| $d$ | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| digit | `a` | `8` | `0` | `4` | `2` | `5` | `f` | `b` |

*Why:* $d$ fixes which block of four capability numbers each digit controls.

**Step 3: Expand each nonzero digit and apply $n = 4d + p$.**

| $d$ | digit | $p$ on | $n = 4d+p$ | Names |
| --- | --- | --- | --- | --- |
| 0 | `b` | 0, 1, 3 | 0, 1, 3 | CHOWN, DAC_OVERRIDE, FOWNER |
| 1 | `f` | 0, 1, 2, 3 | 4, 5, 6, 7 | FSETID, KILL, SETGID, SETUID |
| 2 | `5` | 0, 2 | 8, 10 | SETPCAP, NET_BIND_SERVICE |
| 3 | `2` | 1 | 13 | NET_RAW |
| 4 | `4` | 2 | 18 | SYS_CHROOT |
| 6 | `8` | 3 | 27 | MKNOD |
| 7 | `a` | 1, 3 | 29, 31 | AUDIT_WRITE, SETFCAP |

**Step 4: Count the switches.** $3+4+2+1+1+1+2 = 14$ capabilities. *Why:* the number of names must equal the number of switches that are on. A mismatch means a digit was expanded wrongly.

**Step 5: State the security finding.** An empty `securityContext` does not mean "no capabilities". The container received the runtime's default list, here the 14 used by Docker and containerd. It includes `NET_RAW` (raw network packets) and `DAC_OVERRIDE` (bypass of file permission checks). It does not include `SYS_ADMIN`, because digit $d=5$ is `0`. Other runtimes can have different defaults, which is a reason to read the mask instead of assuming.

### Faded Example: Does the Hardened Pod Match Its Manifest?

The reviewed manifest promises a single capability:

```yaml
      securityContext:
        capabilities:
          drop: ["ALL"]
          add: ["NET_BIND_SERVICE"]   # manifests omit the CAP_ prefix
```

The running container reports:

```bash
CapEff: 0000000000081400
```

> [!question] Fill the missing steps  
> **Given.** Without leading zeros the mask is `81400`.
>
| $d$ | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- |
| digit | `8` | `1` | `4` | `0` | `0` |
>
> **Modeled.** $d=2$, digit `4`: $p=2$, so $n = 4(2)+2 = 10$, NET_BIND_SERVICE.
>
> **Your turn.**
>
> 1. Decode $d=3$.
> 2. Decode $d=4$.
> 3. What mask should the manifest have produced?
> 4. Does the invariant "only NET_BIND_SERVICE is present" hold?

> [!check]- Answer & Why
>
> 1. Digit `1` gives $p=0$, so $n = 4(3)+0 = 12$: **NET_ADMIN**. The digit is small, but it can reconfigure the networking of the container's network namespace.
> 2. Digit `8` gives $p=3$, so $n = 4(4)+3 = 19$: **SYS_PTRACE**, which allows inspecting and controlling other processes visible to it.
> 3. Only bit 10: $d=2$, $p=2$, worth 4, giving `0000000000000400`.
> 4. **It fails.** Two extra capabilities are present.
>
> **Why this matters.** The manifest is a request. The status line is the kernel's record. A mismatch may mean a different manifest version was deployed or something changed the spec on the way to the cluster. The mask alone cannot say which, so compare the deployed PodSpec next.

### Boundary Conditions & Failure Modes

#### Reading the wrong thing

- **Wrong process.** `/proc/self/status` describes the process doing the reading (your `grep`), not the service. Name the PID you mean.
- **Wrong line.** Always record the label with the mask. The five lines can differ.
- **Non-root process.** A container running as a non-root UID can show zeros in `CapEff` even though the manifest adds a capability. The next unit explains why. Never infer the mask from the YAML.

#### Reading too much into the mask

- **All switches on.** `000001ffffffffff` is all 41 capabilities, numbers 0 to 40. A container marked `privileged: true` typically shows this.
- **Kernel age.** The highest number depends on the kernel. CHECKPOINT_RESTORE (40) arrived in Linux 5.9, so older kernels have shorter full masks. `cat /proc/sys/kernel/cap_last_cap` reports the highest number the running kernel knows. [man7](https://www.man7.org/linux/man-pages/man7/capabilities.7.html)
- **Namespace scope.** The mask lists capabilities but does not say **which user namespace** they apply to. Privilege is relative to a namespace.
- **Presence is not success.** A switch that is on does not guarantee the operation will succeed. The mask answers only which capabilities are listed.
- **A container is not a VM.** In an ordinary runtime, the host's kernel is the one checking these capabilities. A short mask reduces what the process may ask of that shared kernel, but it does not give the container its own kernel. A virtual machine with a guest kernel is a different boundary.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Monitoring agent  
> A manifest says `drop: ["ALL"]` and `add: ["BPF", "PERFMON"]`. The running agent, as UID 0, reports:
>
> `CapEff: 000000c000002000`
>
> Name every capability, say whether the pod matches the manifest, and write the mask you expected.

> [!check]- Answer & Why  
> Count from the right: the `2` is at $d=3$ and the `c` is at $d=9$.
>
> - $d=3$, digit `2`: $p=1$, so $n=13$, **NET_RAW**.
> - $d=9$, digit `c`: $p=2,3$, so $n=38, 39$, **PERFMON** and **BPF**.
>
> **No match.** NET_RAW is extra. The expected mask is `000000c000000000`.
>
> **Why the trap works.** The familiar-looking `c000...` part is correct, so a skim passes it. The single `2` near the right is a separate capability. Every nonzero digit must be decoded.

> [!question] Problem 2 (transfer): A full mask seen from the host  
> On a host, you inspect a containerized process with host PID 4312:
>
> 
>
```bash
$ grep CapEff /proc/4312/status
CapEff: 000001ffffffffff
$ cat /proc/4312/uid_map
         0     100000      65536
```
>
> A colleague says: "All capabilities, so this is full host root." Decode the mask, judge the claim, and name one further check.

> [!check]- Answer & Why  
> **Decode.** Digits $d=0$ to $d=9$ are `f`, giving numbers 0 to 39. Digit $d=10$ is `1`, giving number 40. All 41 capabilities are listed.
>
> **Judge.** The claim does not follow. The UID map shows that UID 0 inside corresponds to UID 100000 outside, which points to a separate user namespace. The capabilities are then relative to that namespace and do not grant root's power over resources belonging to the host's initial user namespace.
>
> **Further check.** Compare `readlink /proc/4312/ns/user` with `readlink /proc/1/ns/user` on the host (with enough privilege to read both). Different identifiers confirm separate user namespaces.
>
> **Still not safe by default.** The process uses the host's kernel, so a kernel flaw reachable from inside that namespace remains an attack path. A user namespace is not VM-grade isolation.

> [!question] Problem 3 (reverse direction): Write the invariant  
> A service should have exactly CHOWN and NET_BIND_SERVICE. What 16-digit mask should a probe expect?

> [!check]- Answer & Why  
> Run $n = 4d+p$ backwards: divide $n$ by 4. The whole-number result is $d$ and the remainder is $p$.
>
> - CHOWN, $n=0$: $d=0$, $p=0$, worth 1.
> - NET_BIND_SERVICE, $n=10$: $d=2$, $p=2$, worth 4.
>
> The mask is `0000000000000401`. Digit $d=1$ stays `0` as a placeholder. Leaving it out would move the `4` and name a different capability.

### Retention Anchors

**Decision triggers**

- A review claims a container is "hardened": read the status mask of the actual service process.
- A manifest has no capability settings: expect the runtime's default list, not zero.
- A mask ends in many `f`s: check for a privileged configuration, then check the user namespace.

**Procedure**

1. Keep the line's label and the PID.
2. Index digits from the **right**, starting at 0.
3. Expand each nonzero digit into 8, 4, 2, 1.
4. Compute $n = 4d+p$ and look up the name.
5. Check that the number of names equals the number of switches on.
6. Compare with the expected mask.

**Invariant and probe**

- Invariant: the service process's `CapEff` contains no capability outside the approved list.
- Probe that can fail: `grep CapEff /proc/<pid>/status`, decoded and compared with the expected mask.

**Error traps**

| Trap | Correction |
| --- | --- |
| "A bigger number means more capabilities" | Count the switches that are on, not the value |
| "Bit 0 is on the left" | Bit 0 is the rightmost |
| Treating a hex digit as one capability | One digit covers four capabilities |
| Dropping zeros inside or at the right end | Only leading (left) zeros are safe to drop |
| Trusting the YAML as proof | Read the kernel's record |
