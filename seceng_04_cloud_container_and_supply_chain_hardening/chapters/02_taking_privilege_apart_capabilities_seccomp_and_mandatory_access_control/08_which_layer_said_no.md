## Which Layer Said No?

### Advance Organizer

**Where you are.** You have met four controls that can refuse a process: the system-call filter (seccomp), permission bits with capabilities, a Linux Security Module (LSM) access profile, and mount options. This unit puts them side by side.

**What you need from earlier units:**

- **Privilege at program launch:** a program's user ID and capability sets are settled when it starts, through set-user-ID bits, file capabilities and `no_new_privs`.
- **Deny-by-default profiles:** a seccomp filter built from a trace allows only listed calls, and gives every other call its default action.
- **Mandatory access control:** an LSM profile adds rules that apply even when permission bits or root would allow the action.

**The problem solved.** Something fails inside a container. You need to name the control that stopped it, prove it, and avoid removing a protection you still need. This unit stays with one running container. Cloud access policies and build pipelines come later in the course.

> [!question] Entry Prediction  
> A process running as root (UID 0) in a container runs `chown` to give a file to user 1000. It prints `Operation not permitted`. Which control blocked it?
>
> A. The call filter  
> B. A missing capability  
> C. The access profile  
> D. The message alone cannot tell you
>
> Commit to one answer and one reason before opening the next block.

> [!check]- Answer & Why  
> **D.** All of A, B and C can produce exactly this message. A missing capability may be the most familiar cause, which makes B a reasonable first *guess*. A guess becomes a diagnosis only after you have inspected the layers and run a test that could prove you wrong.

---

### Concrete-to-Abstract Model

#### A grounded case

You will see Kubernetes examples. Kubernetes is an **orchestrator**, software that starts containers on servers. Each server is called a **node**. A **PodSpec** is the YAML description of what to run. Its `securityContext` block holds the security settings.

```console
# chown 1000:1000 /data/report.txt
chown: changing ownership of '/data/report.txt': Operation not permitted
```

The text after the last colon comes from an **error code**, a number the kernel hands back when a system call fails. The program turns the number into words.

#### The error code is a partial clue

| Code | Message you see | Possible sources |
| --- | --- | --- |
| `EPERM` (1) | Operation not permitted | Missing capability, an ownership rule, a call filter, an access profile denying a capability |
| `EACCES` (13) | Permission denied | Permission bits, an access profile's file rule, a few capability checks, a call filter |
| `EROFS` (30) | Read-only file system | A read-only mount or filesystem, or (unusually) a call filter |
| `ENOSYS` (38) | Function not implemented | The kernel lacks the call, or a call filter is pretending it does |

A call filter appears in every row because **its author chooses the number**. A filter can also kill the process instead, which the shell typically reports as `Bad system call`.

So the code narrows your search. It does not finish it.

#### Layered refusal: every check must pass

```mermaid
flowchart TD
    A["Process makes a system call"] --> S{"Does the call filter allow it?"}
    S -- no --> X["Stopped: the filter picks the error code or kills the process"]
    S -- yes --> K
    subgraph K["Kernel carries out the call (order varies by operation)"]
        P{"Permission bits or capability allow it?"}
        L{"Access profile allows it?"}
        M{"Mount allows this change?"}
    end
    K --> R{"Did every check say yes?"}
    R -- no --> Y["First refusal sets the error; later checks are not reached"]
    R -- yes --> OK["Operation succeeds"]
```

**Invariant:** an operation succeeds only if *every* check that applies to it says yes. One refusal is enough.

Three details matter:

- The call filter goes first, because it runs as the call enters the kernel.
- Permission bits and capabilities work together. Certain capabilities let a process pass a permission bit. They do not override the filter, the access profile or a read-only mount.
- You see only the first refusal. A second one may be waiting behind it.

Recall from the filesystem tree and mounts that **read-only belongs to the mount**, not to the file. The mount that governs a path is the one with the longest mount point matching the start of that path.

Recall also that a container is not a VM. All four checks are run by **one shared kernel**. A kernel flaw can sit underneath all of them, so passing this review does not give VM-grade isolation.

#### Isolation boundary inventory

An **isolation boundary inventory** is a written record of every control around one workload: what was requested, what is actually in force, and what you still do not know.

| Layer | Requested in PodSpec | Read from the live process | Still unknown after reading |
| --- | --- | --- | --- |
| Call filter | `seccompProfile` | `Seccomp:` in `/proc/self/status` (`0` none, `2` filter) | Which calls it refuses. Read the profile itself. |
| Permissions and capabilities | `runAsUser`, `capabilities` | `Uid:` and `CapEff:`, plus `ls -ln` on the file and its directories | Which capability the operation needs |
| Access profile | `appArmorProfile` or `seLinuxOptions` | `/proc/self/attr/current` | The rules inside the profile or label policy |
| Mount options | `readOnly`, `readOnlyRootFilesystem` | `/proc/self/mounts` | Whether another mount reaches the same file |

Also record what is *shared*: `hostPID`, `hostNetwork`, `hostIPC`, and the namespace links under `/proc/self/ns`. These decide what the process can see.

Read the live process as well as the YAML. For example, a Kubernetes PodSpec with no `seccompProfile` often runs with no filter at all, unless the node is configured to apply a default.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the failing `chown`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-worker
spec:
  containers:
    - name: worker
      image: example/report-worker:1.0
      command: ["sleep", "infinity"]
      securityContext:
        runAsUser: 0
        capabilities:
          drop: ["ALL"]
        seccompProfile:
          type: RuntimeDefault    # the runtime's standard call filter
        appArmorProfile:
          type: RuntimeDefault    # the runtime's standard access profile
      volumeMounts:
        - name: scratch
          mountPath: /data
  volumes:
    - name: scratch
      emptyDir: {}                # temporary empty directory for this pod
```

**Step 1. Record the exact failure.** The command is the `chown` above, the file is owned by `0:0`, and the message is `Operation not permitted`. If a tracing tool is available, it shows the failing call is `fchownat`.

*Why:* filters act on system calls, so you need the call's name and not only the command's.

**Step 2. Take the inventory.**

```console
# grep -E '^(Uid|CapEff|CapBnd|Seccomp):' /proc/self/status
Uid:     0    0    0    0
CapEff:  0000000000000000
CapBnd:  0000000000000000
Seccomp: 2
# cat /proc/self/attr/current
cri-containerd.apparmor.d (enforce)
# grep ' /data ' /proc/self/mounts
/dev/sda1 /data ext4 rw,relatime 0 0
```

*Why:* you check all four before blaming one, because more than one may refuse.

**Step 3. Predict every refusal.**

| Layer | Verdict | Reason |
| --- | --- | --- |
| Call filter | Allows | Standard runtime profiles permit `fchownat` |
| Permissions and capabilities | **Refuses** | Changing the owner needs `CAP_CHOWN` (bit 0), and `CapEff` is all zeros |
| Access profile | Allows | This runtime's default profile adds no restriction on this action |
| Mount | Allows | `/data` is `rw` |

*Why:* being UID 0 is not enough. The capability check looks at the effective set.

**Step 4. Test the filter and mount with a harmless call.**

```console
# chown 0:0 /data/report.txt
# echo $?
0
```

*Why:* this asks to keep the current owner. It uses the same system call but needs no capability. Success (exit status `0`) shows that the call gets through and the mount accepts the change. A filter with an argument condition on the new user ID could still treat `1000` differently, so one more test is needed.

**Step 5. Confirm by changing one thing** in a disposable copy of the pod.

```yaml
        capabilities:
          drop: ["ALL"]
          add: ["CHOWN"]    # test copy only
```

Prediction: `CapEff` becomes `0000000000000001` and the original `chown` succeeds. If it still fails, the diagnosis is incomplete.

**Step 6. Choose the narrowest repair.** A confirming test is not automatically the fix. If the worker only needs its files to belong to user 1000, run it with `runAsUser: 1000`. Files it creates then start with the right owner, and no capability is added.

**Step 7. State the invariant and its probe.** Invariant: *the worker cannot give a file to another user.*

```console
$ touch /data/probe && chown 4242 /data/probe
chown: changing ownership of '/data/probe': Operation not permitted
```

The `touch` must succeed, which shows the directory is writable. If the `chown` succeeds, the invariant is broken.

#### Faded practice: the settings file

The pod runs with `runAsUser: 1000`, drops all capabilities, and uses both `RuntimeDefault` profiles. A stored volume holding an existing settings file is mounted at `/config` with `readOnly: true`.

```console
$ echo "debug=true" >> /config/app.conf
sh: can't create /config/app.conf: Permission denied
$ ls -ln /config/app.conf
-rw-r--r--  1 0  0  42 Dec  1 09:00 /config/app.conf
$ grep ' /config ' /proc/self/mounts
/dev/sda1 /config ext4 ro,relatime 0 0
```

| Layer | Verdict |
| --- | --- |
| Call filter | Allows (ordinary file opening) |
| Permissions and capabilities | *You fill this in* |
| Access profile | Allows (standard profile, this path unrestricted) |
| Mount | *You fill this in* |

> [!question] Complete the diagnosis
>
> 1. Fill in the two missing verdicts.
> 2. A teammate changes only `runAsUser` to `0`. What message appears now?

> [!check]- Answer & Why
>
> 1. **Both refuse.** User 1000 is neither the owner nor in group 0, so only `r--` applies. There is no capability to override it. Separately, the mount is `ro`.
> 2. **`Read-only file system`.** UID 0 matches the file's owner, whose bits are `rw-`, so the permission check now passes even with no capabilities. The mount still refuses.
>
> The first message mentioned only permissions because, when opening an existing file on a read-only volume mount, Linux checks the permission bits before the mount flag. The mount was refusing all along but had not been reached.
>
> If the app should never edit its settings, both refusals are wanted. Keep UID 1000 and the read-only mount. To test the mount layer on its own, run the append as UID 0 in a disposable copy.

#### Repair 1: "`Operation not permitted` tells me which control blocked it"

Return to `report-worker` with `CHOWN` added, so the capability check passes. Now load this custom filter:

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    {
      "names": ["chown", "fchown", "fchownat", "lchown"],
      "action": "SCMP_ACT_ERRNO",
      "errnoRet": 1
    }
  ]
}
```

This allow-by-default filter is **for demonstration only** and is not a hardened profile. The `chown` prints `Operation not permitted` again, the same words as the missing capability produced.

Change `errnoRet` to `30`, and it prints `Read-only file system` although `/data` is still `rw`. The message reports a number. It does not report who chose it.

The order can mislead too. For `chown`, Linux checks for a read-only mount before the capability. For the append above, it checked permission bits before the mount. Do not memorize one fixed order for the last three layers.

#### Repair 2: "I can loosen one layer because the others are redundant"

Layers overlap only partly. Consider `report-worker` with its original settings:

| Attempted operation | Call filter | Permissions and capabilities | Typical access profile |
| --- | --- | --- | --- |
| Give a file to user 1000 | Allows | **Refuses** | Allows |
| Create a new user namespace | **Refuses** | Allows (none needed) | Allows |
| Set the system clock | **Refuses** | **Refuses** | Allows |

- In the first row, the capability check is the only barrier. Adding `CHOWN` removes it.
- In the second row, the filter may be the only barrier. Setting seccomp to `Unconfined` removes it on many hosts, exposing more of the shared kernel.
- The third row looks redundant. However, common runtime default filters **adjust to the capabilities you grant**. Adding `SYS_TIME` passes the capability check and also opens the clock-setting calls in the filter. One edit loosens two layers.

Redundancy is something you demonstrate for a particular operation. You cannot assume it for a whole layer.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> You fix the control behind an error, rerun the command, and get a *different* error. Why is this expected, and what should you have done before the first fix?

> [!check]- Answer & Why  
> Every applicable check must pass, and the first refusal ends the attempt. Removing it lets the call travel far enough to meet the next one. Before changing anything, take the full inventory and predict **all** refusing layers. A new error does not show that your first finding was wrong, and it does not justify loosening everything.

> [!question] 2. Apply it to a new case  
> An indexing service runs as UID 1000 with no capabilities and the `RuntimeDefault` call filter.
>
> 
>
```console
$ touch /var/cache/app/index
touch: /var/cache/app/index: Permission denied
$ ls -ldn /var/cache/app
drwx------  2 1000  1000  4096 Dec  1 09:00 /var/cache/app
$ cat /proc/self/attr/current
indexer (enforce)
$ grep ' / ' /proc/self/mounts
overlay / overlay rw,relatime 0 0
```
>
> No other mount point lies on this path. The node's log has no `apparmor="DENIED"` line. A colleague says, "So AppArmor is innocent. If that fails, set it to `Unconfined`."
>
> Name the likely blocker, evaluate the colleague's claim, and give a confirming test, a repair, and an invariant with a probe.

> [!check]- Answer & Why  
> **Likely blocker: the access profile.** The user owns the directory and has `rwx`, so permissions pass. The governing mount is `/`, which is `rw`. The standard filter permits ordinary file creation. A custom profile is in force.
>
> **The missing log line does not clear it.** In AppArmor, an explicit `deny` rule is silent by default. Read the profile on the node. Suppose you find:
>
> 
>
```text
profile indexer {
  file,
  deny /var/cache/** w,
}
```
>
> **Confirming test:** in a test environment, change `deny` to `audit deny`, reload the profile, and repeat the `touch`. It should still fail and now produce a log line naming the path and profile. This adds evidence without loosening anything.
>
> **Repair:** narrow the `deny` rule so that it no longer covers `/var/cache/app/`, while still protecting whatever else under `/var/cache` needs it. Adding an allow rule is not enough, because `deny` takes precedence.
>
> **Why not `Unconfined`:** it removes every restriction in the profile, including any that no other layer repeats.
>
> **Invariant and probe:** suppose `/var/cache/shared/` must stay unwritable. Then `touch /var/cache/shared/probe` must fail and log a denial. Keep `audit` on that rule, and in the test environment make the directory otherwise writable by UID 1000, so that the profile is the layer being tested. Also check that `touch /var/cache/app/index` succeeds.

---

### Retention Anchors

**Core primitives**

- **Layered refusal:** every applicable check must say yes.
- **Error code:** a clue about the failure, not the identity of the control.
- **Boundary inventory:** requested setting, live reading, and remaining unknowns for each layer.

**Causal edges**

- Call reaches filter → filter refuses → the kernel never performs the operation.
- One refusal removed → a later one may appear.
- Capability added → the runtime's default filter may also widen.
- Explicit AppArmor `deny` → refusal, possibly with no log line.

**Boundary conditions**

- UID 0 with an empty effective set is still bound by capability checks, although it passes permission bits on files it owns.
- In Kubernetes, `capabilities.add` alone does not normally give a non-root user that capability in its effective set.
- Read-only is a property of a mount, so check the mount that governs the path.
- All layers depend on one shared kernel.

**Your routine:** record the failure, inventory all four layers, predict every refusal, change one thing in a test copy, then write an invariant with a probe that can fail.
