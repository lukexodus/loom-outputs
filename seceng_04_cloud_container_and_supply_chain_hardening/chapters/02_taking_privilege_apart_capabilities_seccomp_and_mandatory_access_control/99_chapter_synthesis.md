## Chapter 2 Synthesis: Taking Privilege Apart: Capabilities, Seccomp, and Mandatory Access Control

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Manifest and image: what was requested"] --> R["Runtime starts the process"]
    R --> S["Five capability sets"]
    G["Gains at launch: set-user-ID root, file capabilities"] -->|"execve"| S
    N["no_new_privs"] -->|"blocks gains"| G
    S -->|"bounding set limits file grants"| G
    S --> E["Effective set"]
    E -->|"read CapEff and decode"| V["Live evidence"]

    R -->|"installs"| F{"Seccomp filter"}
    T["Trace of exercised paths"] -->|"informs allowlist"| F
    P["Process makes a system call"] --> F
    F -->|"ERRNO or KILL_PROCESS"| X1["Call never runs"]
    F -->|"ALLOW"| C{"Mount, permission and capability checks"}
    E -->|"consulted by"| C
    C -->|"refuse"| X2["Refused by ordinary kernel rules"]
    C -->|"pass"| L{"AppArmor or SELinux policy"}
    R -->|"selects profile"| L
    L -->|"deny"| X3["Refused, possibly logged"]
    L -->|"allow"| O["Operation proceeds on the shared kernel"]
    Q["Forbidden-action probe plus control"] -->|"tests the invariant"| P
```

The diagram is a simplification. The order of checks inside the kernel varies by operation, and passing all of them still does not guarantee success.

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when | Use or expect B when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A:** capability drop **B:** seccomp filter | You want to remove a slice of root's power | You want to stop named system calls before they run | Assuming `drop: ["ALL"]` blocks system calls that need no capability |
| **A:** seccomp **B:** AppArmor or SELinux | The decision depends on the call name or numeric arguments | The decision depends on the object, such as a path or label | Trying to block one file path with seccomp |
| **A:** Effective **B:** Permitted and Bounding | Asking what passes a check **now** | Asking what can be switched on, or gained at a later launch | Reading only `CapEff` and calling the process permanently powerless |
| **A:** set-user-ID root **B:** file capability | The effective UID becomes 0 | Specific capabilities are added and the UID stays the same | Using `ls -l` alone and missing file capabilities |
| **A:** `no_new_privs` **B:** empty bounding set | You want to stop gains at launch, including set-user-ID | You want to stop file capabilities from granting what the bounding set excludes | Assuming an empty bounding set prevents becoming UID 0 |
| **A:** path-based rule **B:** label-based rule | The policy judges the name used to reach the file | The policy judges process label against target label | Blocking one path while a second path stays open |
| **A:** `ERRNO` **B:** `KILL_PROCESS` | The program should receive an error and may continue | The process should end at once | Missing a refusal because the program silently handled the error |
| **A:** read-only mount **B:** permission or policy refusal | "Read-only file system" points you to the mount | "Permission denied" or "Operation not permitted" needs a layer inventory | Treating an error message as proof of which control acted |
| **A:** manifest **B:** live reading | Stating what you intended | Stating what the running process has | Approving a "hardened" workload that was never inspected |

### Interleaved Practice Set

> [!question] Problem 1: The port that will not open  
> A service runs as UID 1000. Its manifest drops `ALL`, adds `NET_BIND_SERVICE`, and sets `allowPrivilegeEscalation: false`. On this node, ports below 1024 require that capability. Binding to port 80 fails.
>
> 
>
```plaintext
CapPrm:     0000000000000000
CapEff:     0000000000000000
CapBnd:     0000000000000400
CapAmb:     0000000000000000
NoNewPrivs: 1
```
>
> (a) Decode `CapBnd` and explain the failure.  
> (b) A colleague runs `setcap cap_net_bind_service=+ep` on the binary and changes nothing else. What happens?  
> (c) Propose a fix that adds no privilege.

> [!check]- Answer & Why  
> **(a)** The nonzero digit `4` is at position $d=2$. It has switch $p=2$ on, so $n = 4(2)+2 = 10$, which is `NET_BIND_SERVICE`. It is only in the bounding set. That is a ceiling, not a capability the process can use now.
>
> **(b)** The program starts but gains nothing. `no_new_privs` stops the new permitted set from exceeding the old, empty one. The bind still fails.
>
> **(c)** Listen on a port such as 8080. If clients need port 80, have the Kubernetes Service accept 80 and forward to 8080.

> [!question] Problem 2: One capability to fix it?  
> A process is UID 0 with an empty effective set. It runs under a **custom** seccomp profile whose default is `SCMP_ACT_ERRNO` and which does not list `mount`. Its AppArmor profile has an explicit `deny mount,` rule. A `mount` call fails with "Operation not permitted". A colleague proposes adding `SYS_ADMIN`. Predict the result.

> [!check]- Answer & Why  
> The call still fails.
>
> - **Seccomp:** `mount` is unlisted, so the default refuses it. A custom profile file does not widen because you added a capability.
> - **Capability:** adding `SYS_ADMIN` could satisfy this check for a UID 0 process, but the call never gets that far.
> - **AppArmor:** even if the filter were changed to allow `mount`, the `deny` rule would still refuse it, possibly without a log line.
>
> The better question is why the workload needs to mount at all. `SYS_ADMIN` is very broad, and it would not fix this failure.

> [!question] Problem 3: Read the filter, then doubt the trace  
> This is an excerpt of a profile. Assume the other calls needed to run the program are handled.
>
> 
>
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    { "names": ["read", "write", "openat", "close"],
      "action": "SCMP_ACT_ALLOW" },
    { "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 1, "op": "SCMP_CMP_EQ" }] }
  ]
}
```
>
> Here `1` means a local (Unix) socket and `2` means an IPv4 socket.  
> (a) What happens to `socket(2, 1, 0)`?  
> (b) Can this profile stop `openat` on `/etc/shadow`?  
> (c) The profile came from one successful test run. Name one risk.

> [!check]- Answer & Why  
> **(a)** The name matches but the condition is false, so the default applies. The call does not run and returns an error.
>
> **(b)** No. A seccomp argument condition cannot read the path text behind an address. The call passes the filter, then permission checks and any MAC policy decide.
>
> **(c)** An unexercised branch may need another call. For example, an error-reporting path might open an IPv4 socket only when something breaks. Trace that branch, and decide whether the access is justified before allowing it.

> [!question] Problem 4: The secret with two addresses  
> A UID 0 process has no effective capabilities. A key file is owned by root with mode `0400`. The AppArmor profile allows file access broadly but denies reading `/app/secret/key`. The same file is also mounted at `/backup/key`.
>
> Can the process read it through each path? What would you change?

> [!check]- Answer & Why
>
> - **`/app/secret/key`:** refused. Ordinary permissions pass because the process owns the file, then AppArmor denies that path. There may be no log line.
> - **`/backup/key`:** allowed under the stated profile. The path rule does not cover this name.
>
> Remove the second mount if it is not needed. Otherwise deny both paths, or better, allow only the paths the program needs. A label-based policy would judge the same target label through either path.
>
> **Probe:** reading both paths as the service process must fail. **Control:** reading them in a test copy without the deny rule must succeed.

### Novel Transfer Challenge

> [!question] The homework grader  
> A school runs student-submitted programs in containers. The team says: "Submissions run as non-root with zero capabilities, so they are locked down." The image contains a set-user-ID root helper. A host directory is mounted writable at `/results`, and it holds root-owned grade files.
>
> Readings from a running submission:
>
> 
>
```plaintext
Uid:        1000  1000  1000  1000
CapInh:     0000000000000000
CapPrm:     0000000000000000
CapEff:     0000000000000000
CapBnd:     00000000a80425fb
NoNewPrivs: 0
Seccomp:    0
AppArmor:   unconfined   (read from /proc/<pid>/attr/current)
```
>
> 1. Show how the team's claim fails.
> 2. Would `drop: ["ALL"]` alone close the path?
> 3. Propose a hardened setup, with an invariant, a probe and a control.

> [!check]- Answer & Why  
> **1. The path**
>
> Student code runs the helper. Its effective UID becomes 0, and its new permitted and effective sets are filled from the inheritable and bounding sets. The bounding mask `a80425fb` is a list of 14 capabilities, including `DAC_OVERRIDE`, `SETUID` and `NET_RAW`.
>
> If the helper can be steered into running or writing what the student chooses, the grade files in `/results` can be changed. A seccomp value of `0` means no filter, and `unconfined` means no AppArmor profile adds a restriction.
>
> **2. Drop `ALL` alone**
>
> No. It empties the bounding set, but the helper can still change the effective UID to 0. UID 0 owns the grade files, so ordinary permission bits can let it write them with no capability at all.
>
> **3. Hardened setup**
>
| Change | What it closes |
| --- | --- |
| `allowPrivilegeEscalation: false` | Set-user-ID and file-capability gains at launch |
| `drop: ["ALL"]` | The default capability list |
| Remove the helper | An unneeded route to UID 0 |
| Remove the `/results` mount and return results another way | Direct access to grade files |
| `RuntimeDefault` or tested `Localhost` seccomp profile | System calls the profile refuses |
| A tested AppArmor profile | Object access the policy does not permit |
| `readOnlyRootFilesystem: true` | Writes to the container's root mount |
>
> **Expected readings:** `NoNewPrivs: 1`, `CapBnd` all zeros, `Seccomp: 2`, and the intended AppArmor profile name.
>
> **Invariant:** a submission cannot obtain effective UID 0 through program launch, and cannot modify any stored grade.
>
> **Probe:** in a test image, add a root-owned set-user-ID copy of `id`, then run it with `-u` from a submission. It must print `1000`. Also try to open a dummy grade file for writing, which must fail.
>
> **Control:** in an isolated test copy without the protections, the same `id` probe prints `0` and the dummy file can be written. This shows the probes can detect the failure.
>
> **Remaining limit:** every submission still shares the host kernel. For code you treat as hostile, consider running it behind a separate kernel, such as in a virtual machine.
