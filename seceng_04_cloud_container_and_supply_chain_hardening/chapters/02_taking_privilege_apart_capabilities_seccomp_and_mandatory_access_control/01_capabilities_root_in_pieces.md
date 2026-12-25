## Capabilities: Root in Pieces

### Advance Organizer

The previous chapter was about what a containerized process can **see** (namespaces). This chapter is about what it can **do**.

The problem is that the traditional Unix model is coarse. A program that needed one special power, such as setting the clock, was run as root (UID 0) and got all of them. An attacker who took over that program got all of them too. Linux breaks root's power into named pieces so that each program can be given only what it needs.

**Two refreshers:**

- **ch00.it02:** the kernel compares a process's numeric user and group IDs with a file's owner, group, and permission bits.
- **ch01.it01:** a container is an ordinary host process that has been given a different view of the system.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Linux capability** | One named slice of root's special power, such as "may change file owners" |
| **Capability check** | The kernel's test, at the moment of a restricted action, for whether the process holds the right slice |
| **Dropping / adding** | Removing capabilities from, or granting them to, a process, usually when a container starts |

A **privileged operation** is an action the kernel refuses unless the process has special authority.

**Scope:** this unit covers capabilities only. Other isolation layers, cloud identity policies, and build pipelines come later. Unless stated otherwise, assume that no additional protection layer is blocking the operation.

> [!question] Entry Prediction  
> Your shell inside a container is UID 0. All capabilities have been dropped. You create a file, so you own it, and then run `chown 1000 report.txt` to give it to user 1000. Does this succeed?
>
> Commit to an answer and a reason before continuing.

> [!check]- Answer & Why  
> **It fails** with `Operation not permitted`. Changing a file's owner requires a capability called `CAP_CHOWN`. Being UID 0 does not supply it, and neither does owning the file.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one Pod, three commands

A **PodSpec** is the key-value file that tells Kubernetes (an orchestrator, which starts and manages containers across machines) how to run containers. Its `securityContext` key holds security settings.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-job
spec:
  containers:
  - name: worker
    image: registry.example/report:1.0
    securityContext:
      runAsUser: 0            # start as UID 0
      capabilities:
        drop: ["ALL"]         # remove every capability
```

Inside the container (illustrative output):

```console
$ id -u
0
$ readlink /proc/self/ns/user
user:[4026531837]                      # the host's original user namespace
$ cd /work                             # directory owned by UID 0, mode 0755
$ touch report.txt
$ chown 1000 report.txt
chown: changing ownership of 'report.txt': Operation not permitted
```

Now change one key and start a new Pod:

```yaml
      capabilities:
        drop: ["ALL"]
        add: ["CHOWN"]        # PodSpec names omit the CAP_ prefix
```

```console
$ cd /work && touch report.txt
$ chown 1000 report.txt                # succeeds, prints nothing
$ ls -ln report.txt
-rw-r--r-- 1 1000 0 0 Dec 25 10:00 report.txt
$ echo done >> report.txt
sh: report.txt: Permission denied
```

#### Worked Example: why each result happened

1. **First `chown` fails.** No ordinary rule lets a process hand a file to another user. The kernel therefore looks for `CAP_CHOWN`, and the process does not hold it.
2. **Second `chown` succeeds.** The same check runs, and this time the capability is present. The UID was 0 both times, so the UID did not make the difference.
3. **The write then fails.** The file now belongs to UID 1000. The process is UID 0 with group 0, so the group bits `r--` apply, and they give no write access. Overriding permission bits needs a different capability, `CAP_DAC_OVERRIDE`, which was not added.

Step 3 shows that capabilities are separate pieces. Holding one gives you nothing from another.

#### Representational: operation to capability

| Operation | Allowed without a capability when… | Otherwise needs |
| --- | --- | --- |
| Change a file's owner | Never, for a real change of owner | `CAP_CHOWN` |
| Change a file's group | You own the file and belong to the new group | `CAP_CHOWN` |
| Read or write a file | Permission bits allow it | `CAP_DAC_OVERRIDE` |
| Mount a filesystem | Never | `CAP_SYS_ADMIN` |
| Set the system clock | Never | `CAP_SYS_TIME` |
| Load code into the kernel (a "module") | Never | `CAP_SYS_MODULE` |
| Reconfigure network interfaces or routes | Never | `CAP_NET_ADMIN` |
| Listen on a network port | The port is at or above a threshold (normally 1024) | `CAP_NET_BIND_SERVICE` |

"DAC" means the ordinary owner, group, and other permission system. `CAP_SYS_ADMIN` covers a very large collection of unrelated operations, so granting it gives away far more than mounting.

#### Abstract: the invariant rule

```mermaid
flowchart TD
    A["Process requests an operation"] --> B{"Blocked regardless, e.g. write to a read-only mount?"}
    B -->|Yes| F["Fails"]
    B -->|No| C{"Do ordinary rules already allow it?"}
    C -->|Yes| S["Succeeds"]
    C -->|No| D{"Does the process hold the required capability?"}
    D -->|No| F
    D -->|Yes| E{"Does that capability reach the target's user namespace?"}
    E -->|No| F
    E -->|Yes| S
```

$$
\text{allowed} = \text{not otherwise blocked} \wedge (\text{ordinary rules permit} \vee \text{holds the capability over the target})
$$

**"Over the target"** connects to ch01.it06. A capability is held relative to a user namespace. It reaches resources belonging to that namespace and to namespaces nested inside it, never to its parent. For file operations, the file's owner and group must also appear in the namespace's ID map.

---

### First-Principles Mechanism & Misconceptions

#### Why the check works this way

The kernel carries out every privileged operation through a system call. Inside that call, the code asks a narrow question such as "does this caller hold `CAP_SYS_TIME` here?" It does not ask "is this caller root?"

UID 0 *looks* decisive because a process started as UID 0 normally receives a generous set of capabilities. The two facts usually travel together, but they are tracked separately.

#### Dropping and adding

A container runtime starts from a default list, then applies your changes. Docker's default, for example, includes `CHOWN`, `DAC_OVERRIDE`, and `NET_BIND_SERVICE` among about a dozen others. It excludes `SYS_ADMIN`, `SYS_TIME`, and `SYS_MODULE`. Defaults differ between runtimes.

`drop: ["ALL"]` followed by a short `add` list states exactly what you intend, so you do not depend on a default. This is least privilege applied to capabilities.

You can inspect what was requested:

```console
$ docker inspect report --format '{{json .HostConfig.CapDrop}} {{json .HostConfig.CapAdd}}'
["ALL"] ["CAP_CHOWN"]
```

The spelling may include or omit `CAP_` depending on the version. This shows the **configuration**. The behavior test is to attempt the operation.

#### Boundary conditions

- **`privileged: true` overrides your lists.** A privileged container receives all capabilities, even if the file also says `drop: ["ALL"]`.
- **The port threshold is adjustable.** Some runtimes lower it to 0 inside containers, so listening on port 80 then needs no capability at all.
- **A capability is necessary for a restricted action, but may not be sufficient.** Other protections can still refuse it.

#### Misconception 1: "A non-root process can never hold a capability"

> [!question] Predict  
> A time-synchronization service runs as UID 123, not 0. Can it ever set the system clock?

> [!check]- Answer & Why  
> **Yes.** A launcher that starts as root can switch the service to UID 123 while deliberately keeping `CAP_SYS_TIME`. The `ntpd` time service is a well-known user of this pattern. The kernel then finds the capability and allows the clock change, whatever the UID.
>
> **Refute:** UID and capabilities are separate properties of a process.
>
> **Repair:** "Non-root processes usually hold no capabilities, but can be given specific ones."
>
> **Kubernetes trap:** writing `add` for a non-root container is not enough. In standard Kubernetes, a capability added to a non-root container does not become one the process can use. Passing it through takes extra machinery, covered later. [kubernetes](https://www.kubernetes.dev/resources/keps/2763/)

#### Misconception 2: "UID 0 always holds every capability"

> [!question] Predict  
> A process is UID 0 with `drop: ["ALL"]`. It tries to read a file owned by UID 1000 with mode `0600`. What happens?

> [!check]- Answer & Why  
> **Permission denied.** UID 0 is not the owner, and the "other" bits are empty. Without a capability that overrides permission bits, the refusal stands.
>
> **Refute:** UID 0 can have zero capabilities.
>
> **Repair:** "UID 0 is a user ID. It often comes with capabilities, and it still owns whatever files are owned by UID 0."

#### Misconception 3: "With all capabilities dropped, a container is as isolated as a VM"

> [!question] Predict  
> A container drops everything and runs as non-root. Is it now separated from the host as strongly as a virtual machine?

> [!check]- Answer & Why  
> **No.** The container still sends its system calls to the host's kernel. A kernel flaw reachable through an operation that needs no capability is still reachable. A virtual machine puts a separate guest kernel in between.
>
> **Repair:** dropping capabilities narrows what the process is authorized to ask of the shared kernel. It does not give the process a different kernel.

---

### Contrasting Cases

#### Same machine, same user, different namespace

This assumes your system lets ordinary users create user namespaces; some distributions restrict it.

```console
$ id -u
1000
$ mount -t tmpfs none /mnt
mount: /mnt: must be superuser to use mount.
$ unshare --user --map-root-user --mount sh
# id -u
0
# mount -t tmpfs none /mnt              # succeeds (tmpfs = in-memory filesystem)
# date -s "2030-01-01"
date: cannot set date: Operation not permitted
```

The new shell holds capabilities in its **new** user namespace. Its private mount table belongs to that namespace, so the mount works. The system clock belongs to the original user namespace, so setting it fails. From the host's view the process is still UID 1000.

#### Side by side

| Case | Setup | Operation | Result | Deciding reason |
| --- | --- | --- | --- | --- |
| A | UID 0, `add: ["SYS_TIME"]`, no user namespace | Set clock | Succeeds | Capability held over the target |
| B | Same, plus `hostUsers: false` (use a separate user namespace) | Set clock | Fails | Capability does not reach the original namespace |
| C | UID 0, all dropped, `privileged: true` | Mount | Succeeds | Privileged mode overrides the drop |
| D (non-example) | UID 1000, none held | Read a root-owned `0644` file | Succeeds | Permission bits allow it, so no capability is involved |

Case D matters because a successful operation does not prove that the process holds any capability.

#### Faded Example

```yaml
securityContext:
  runAsUser: 0
  capabilities:
    drop: ["ALL"]
    add: ["DAC_OVERRIDE"]
```

There is no separate user namespace. `/work/key.pem` is owned by `1000:1000` with mode `0600`.

**Step 1 (done for you): read `key.pem`.** Permission bits deny UID 0, because it is neither the owner nor in group 1000. The process holds `CAP_DAC_OVERRIDE` in the original user namespace. **Succeeds.**

> [!question] Step 2  
> Run `chown 0 /work/key.pem`. Predict the result and name the deciding capability.

> [!check]- Answer & Why  
> **Fails.** Changing the owner needs `CAP_CHOWN`. The ability to read and write the file's contents does not include the ability to change who owns it.

> [!question] Step 3  
> Run `mount -t tmpfs none /mnt`. Predict and justify.

> [!check]- Answer & Why  
> **Fails.** Mounting needs `CAP_SYS_ADMIN`, which is not on the list. UID 0 does not substitute for it.

> [!question] Step 4  
> Change `runAsUser` to `1000`, keep the same lists, and try to read a root-owned `0600` file in standard Kubernetes.

> [!check]- Answer & Why  
> **Fails.** The non-root program does not actually receive the added capability, so only the permission bits count, and they deny access. Reading the YAML alone would suggest the opposite.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, list the questions that decide whether an operation succeeds. Why is "is it UID 0?" the wrong single question?

> [!check]- Answer & Why  
> Ask in turn:
>
> 1. Is it blocked regardless, for example by a read-only mount?
> 2. Do ordinary rules already allow it?
> 3. If not, does the process hold the required capability?
> 4. Does that capability reach the target's user namespace?
>
> UID 0 alone is insufficient because capabilities can be removed from it, granted to other UIDs, or limited to a child user namespace. UID still matters for question 2.

> [!question] 2. Discrimination  
> A process is UID 1000, also belongs to group 2000, holds no capabilities, and owns `a.txt` (mode `0600`). Which succeed?  
> (a) Read `a.txt`  
> (b) `chgrp 2000 a.txt`  
> (c) `chown 2000 a.txt`  
> (d) Mount a filesystem

> [!check]- Answer & Why  
> **(a) and (b) succeed.** For (a), the owner bits allow reading. For (b), an owner may move a file to a group they belong to.
>
> **(c) and (d) fail.** (c) changes the owner and needs `CAP_CHOWN`. The `2000` there is a user ID, unrelated to membership in group 2000. (d) needs `CAP_SYS_ADMIN`.

> [!question] 3. Novel transfer: trace and harden  
> An attacker has a foothold in this container. Can they make the **node** (the host machine) run their commands? The node runs scheduled commands listed in files under `/etc/cron.d`, which is owned by UID 0 with mode `0755`.
>
> 
>
```yaml
spec:
  containers:
  - name: worker
    image: registry.example/report:1.0
    securityContext:
      runAsUser: 0
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: node-etc
      mountPath: /host-etc
  volumes:
  - name: node-etc
    hostPath:               # bind mount of a node directory
      path: /etc
```
>
> Write the attack chain, a fix, and one invariant with a probe.

> [!check]- Answer & Why  
> **Chain:**
>
> 1. The attacker has a foothold as UID 0.
> 2. There is no separate user namespace, so this is the node's UID 0.
> 3. The node's `/etc` is mounted writable.
> 4. UID 0 **owns** `cron.d`, so the owner bits permit creating a file there.
> 5. The node runs that file's commands.
>
> No capability was needed, so dropping all of them did not break the chain.
>
> **Fix:** remove the host mount and stop using UID 0. The separate user namespace is an extra layer and needs support from the node.
>
> 
>
```yaml
spec:
  hostUsers: false
  containers:
  - name: worker
    image: registry.example/report:1.0
    securityContext:
      runAsUser: 10001
      runAsNonRoot: true
      capabilities:
        drop: ["ALL"]
```
>
> **Invariant:** the workload has no path to the node's `/etc` and cannot give files to UID 0.
>
> **Probes:**
>
> - `grep ' /host-etc ' /proc/self/mountinfo` must find nothing.
> - `touch /tmp/p && chown 0 /tmp/p` must fail at the `chown`.
>
> The first probe finds a match on the original Pod, which shows that it is able to fail. These probes check only the named path and operation, so also review the manifest for other host mounts.

> [!question] 4. Spiral link (ch00.it02 and ch01.it06)  
> A container's UID 0 is mapped to host UID 100000 (range 65536). It holds `CAP_CHOWN` inside that user namespace. A plain bind mount, with no ownership translation, exposes a file owned by host UID 0. Can it `chown` that file to itself?

> [!check]- Answer & Why  
> **No.** Host UID 0 is outside the mapped range 100000 to 165535. The file appears as owned by an unmapped placeholder user, and the namespace's `CAP_CHOWN` does not reach it. Ordinary rules do not help either, because the process is not the owner.

---

### Retention Anchors

**Primitives**

- Capability: one named slice of root's power.
- Capability check: made at the time of the operation, for a specific target.
- Drop and add: set the list explicitly, with `drop: ["ALL"]` first.

**Causal edges**

- Ordinary rules allow the operation → no capability needed.
- Ordinary rules refuse → the matching capability must reach the target.
- Child user namespace → its capabilities do not reach the parent's resources.
- UID 0 plus a writable host mount → host files can be changed, even with no capabilities.
- `privileged: true` → the drop list no longer protects you.

**Refuted**

- "Non-root can never hold a capability." It can, though Kubernetes `add` alone will not deliver it.
- "UID 0 always holds every capability." It can hold none.
- "No capabilities means VM-grade isolation." The kernel is still shared.

**Next:** finding out which capabilities a running process actually holds, instead of trusting the configuration.
