## User Namespaces and UID Mapping

### Advance Organizer

**Where you are.** You know that a container is an ordinary host process with separate views of process IDs, mounts, network, and more. This unit adds a separate view of **identity**: what the number in "UID 0" means.

**Refreshers.**

- The kernel compares a process's numeric user ID (UID) and group ID (GID) with a file's owner, group and other permission bits. Root (UID 0) can normally read and write regardless of those bits.
- Links under `/proc/<pid>/ns` identify a process's namespaces. The same identifier means a shared view.

**The problem this solves.** An attacker has a foothold as root inside a container. What can they touch outside it? Answering that takes some addition, subtraction, and one rule about where root's power applies.

### Entry Prediction

> [!question] Commit before reading on  
> A container process runs as root. An ordinary bind mount gives it a host file, `db.pass`, owned by host `root:root` with mode `0600`. The mount is read-only.
>
> 1. With default, unconfigured settings, can the container read the file?
> 2. A teammate turns on a **user namespace** (a setting that makes the container's user numbers stand for different numbers on the host). Does your answer change?

> [!check]- Answer & Why
>
> 1. **Yes, it can read it.** Without a user namespace, container UID 0 *is* host UID 0, the file's owner. A read-only mount blocks writing, not reading.
> 2. **Yes, it changes to no.** Container UID 0 now stands for some ordinary host UID, such as 100000. That UID is neither the owner nor in the group, and "other" has no bits.
>
> This holds for an ordinary bind mount. One important exception, common in Kubernetes, appears below.

### Concrete-to-Abstract Model

#### Two containers that both say "root"

Inside each of two containers, the `id` command prints `uid=0(root)`. The host tells a different story (`sudo` runs a command as host root):

```text
$ ps -o pid,uid,cmd -p 4121,5307
    PID    UID CMD
   4121      0 sleep infinity
   5307 100000 sleep infinity

$ sudo readlink /proc/1/ns/user /proc/4121/ns/user /proc/5307/ns/user
user:[4026531837]      <- host's first process
user:[4026531837]      <- container A: same as host
user:[4026532601]      <- container B: its own

$ cat /proc/4121/uid_map
         0          0 4294967295
$ cat /proc/5307/uid_map
         0     100000      65536
```

A **user namespace** is a kernel namespace with its own numbering of users and groups. The host's original one is called the **initial user namespace**. Container A still uses it. Container B has its own.

#### Reading a map line

Each line of `uid_map` is a **UID map range** with three numbers:

| Column | Symbol | Meaning | Container B |
| --- | --- | --- | --- |
| 1 | $I$ | first UID **inside** | 0 |
| 2 | $H$ | first UID on the **host** | 100000 |
| 3 | $N$ | **how many** consecutive UIDs | 65536 |

Read the file from the host. In the single level of nesting used here, column 2 is then the real host UID. A second file, `gid_map`, does the same job for groups.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 245" width="100%" role="img" font-size="13" font-family="sans-serif">  
<title>UID offset mapping (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Map line "0 100000 65536" (svg_diagram)</text>  
<text x="200" y="47" fill="currentColor">Inside the container's user namespace</text>  
<rect x="200" y="55" width="420" height="30" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<text x="206" y="75" fill="currentColor">0</text>  
<text x="300" y="75" fill="currentColor" text-anchor="middle">1000</text>  
<text x="614" y="75" fill="currentColor" text-anchor="end">65535</text>  
<line x1="210" y1="85" x2="210" y2="172" stroke="currentColor" />  
<polygon points="205,170 215,170 210,180" fill="currentColor" />  
<line x1="300" y1="85" x2="300" y2="172" stroke="currentColor" />  
<polygon points="295,170 305,170 300,180" fill="currentColor" />  
<line x1="600" y1="85" x2="600" y2="172" stroke="currentColor" />  
<polygon points="595,170 605,170 600,180" fill="currentColor" />  
<text x="450" y="137" fill="currentColor" text-anchor="middle">host = 100000 + (inside − 0)</text>  
<rect x="20" y="180" width="600" height="30" fill="none" stroke="currentColor" />  
<rect x="200" y="180" width="420" height="30" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<text x="30" y="200" fill="currentColor">0 (root)</text>  
<text x="206" y="200" fill="currentColor">100000</text>  
<text x="300" y="200" fill="currentColor" text-anchor="middle">101000</text>  
<text x="614" y="200" fill="currentColor" text-anchor="end">165535</text>  
<text x="20" y="232" fill="currentColor">Host (initial user namespace)</text>  
<line x1="55" y1="180" x2="55" y2="130" stroke="currentColor" stroke-dasharray="4 3" />  
<polygon points="50,132 60,132 55,122" fill="currentColor" />  
<rect x="10" y="80" width="170" height="42" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="18" y="97" fill="currentColor">Host 0 is in no range:</text>  
<text x="18" y="114" fill="currentColor">shows as 65534 (nobody)</text>  
</svg>

#### The arithmetic

For an inside UID $u$ with $I \le u < I+N$:

$$
\text{host UID} = H + (u - I)
$$

Going the other way, for a host UID $h$ with $H \le h < H+N$:

$$
\text{inside UID} = I + (h - H)
$$

- A host UID outside every range is **unmapped**. Inside, it is displayed as the stand-in number 65534, usually named `nobody`.
- An inside UID that no line covers cannot be used. The kernel refuses to let a process become it.

#### Where root's power applies

**Privilege is relative to a namespace.** UID 0 inside a user namespace has root's power only over things that belong to that namespace:

- files whose owner UID **and** GID are both mapped into it
- other namespaces belonging to it, such as the container's own network namespace

For everything else, it is just the ordinary host user $H$.

```mermaid
flowchart TD
    A["Container process tries to read or write a file"] --> R{"Writing through a read-only mount?"}
    R -- Yes --> X["Denied"]
    R -- No --> B{"Is the process UID 0 inside, and are the file's owner and group both mapped?"}
    B -- Yes --> Y["Allowed: root power applies"]
    B -- No --> C["Use host UID and GID against owner, group, other bits"]
    C --> D{"Needed bit present?"}
    D -- Yes --> Z["Allowed"]
    D -- No --> X
```

**Invariant:** access is decided by the identity the kernel compares, not by the name `root` shown inside. This extends the permission check you already know: translate the numbers first, then check.

Unless shown otherwise, assume `gid_map` matches `uid_map` and the process has no extra groups.

### Worked → Faded Practice + Misconception Repair

#### Worked example: what could a breakout reach?

A **Kubernetes** cluster runs containers across many machines. A **Pod** is its unit of one or more containers run together, and a **PodSpec** is the YAML that describes it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-worker
spec:
  hostUsers: false        # do NOT use the host's user namespace
  containers:
  - name: worker
    image: registry.example/report-worker:1.4
    securityContext:
      runAsUser: 0        # root inside
```

Setting `hostUsers: false` became a generally available (stable) Linux feature in Kubernetes v1.36. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/blog/2026/04/23/kubernetes-v1-36-userns-ga/)

Suppose a flaw lets this process reach host files directly, with no translation by the mount. These are the host's numbers (`ls -ln` prints numeric owner and group):

```text
$ cat /proc/7788/uid_map
         0     196608      65536

-rw-r-----  0       42      /etc/shadow
-rw-r--r--  0       0       /etc/hostname
-rw-------  197608  197608  /srv/worker/job.tmp
```

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Check the map | A separate user namespace exists | The YAML is a request. The map shows what the kernel is enforcing. |
| 2. Translate the process | $196608 + (0-0) = 196608$ | File checks use this identity. |
| 3. `/etc/shadow` | **Denied** | Owner 0 and group 42 are unmapped. The "other" bits are empty. |
| 4. `/etc/hostname` | **Read only** | "Other" has read. A user namespace hides nothing that everyone may read. |
| 5. `job.tmp` | **Read and write** | $197608 - 196608 = 1000$. It is mapped, so container root's power applies. |

**Contrast:** delete `hostUsers: false` and the map becomes `0 0 4294967295`. The process is host UID 0, and all three files are readable and writable.

#### Faded practice: two map lines

A **rootless** engine is a container tool started by an ordinary user, here host UID 1000.

```text
         0       1000          1
         1     100000      65536
```

> [!question] Complete the table  
> The first row is done. Its UID falls in line 1, so the host UID is $1000 + (0-0) = 1000$.
>
| Item | Your answer |
| --- | --- |
| Host UID of inside UID 0 | 1000 |
| Host UID of inside UID 33 | ? |
| Can container root read a `0600` file owned by host `100032:100032`? | ? |
| Can container root read a `0600` file owned by host `1000:1000`? | ? |
| Can container root read a `0600` file owned by host `0:0`? | ? |

> [!check]- Answer & Why
>
> - **Inside 33 → host 100032.** Line 2 applies: $100000 + (33-1) = 100032$. Answering 100033 means you forgot to subtract $I = 1$.
> - **`100032`: yes.** It is inside UID 33, which is mapped, so root's power applies.
> - **`1000`: yes.** That is container root itself. It can read the launching user's private files **if it can reach them**, such as through a mount or a breakout.
> - **`0`: no.** Host root is unmapped, and "other" has no bits.

#### Misconception 1: "Container root is automatically unprivileged on the host"

It is not. Container A's map, `0 0 4294967295`, shows that its root is host root. A container can have separate process, mount and network views while sharing the host's user namespace. In Kubernetes, that sharing is the default unless you set `hostUsers: false`. Docker-style user remapping is also something you have to turn on.

#### Misconception 2: "With a user namespace, root inside is risk-free"

The risk shrinks, but these remain:

| What container root can still do | Why |
| --- | --- |
| Take over all files and users inside the container | They are mapped into its namespace. |
| Read or write whatever "other" permits | Ordinary permission bits still apply. |
| Access files owned by any host ID in its range | Two containers given the **same** range are the same identities on shared files. |
| Access some mounted volumes as their owner | The mount can translate ownership. See below. |

An **ID-mapped mount** is a mount with its own ID translation. Kubernetes uses it for volumes in these Pods: files can appear inside as owned by UID 0, while ownership on disk stays unchanged. [docs.kubernetes.io](https://v1-36.docs.kubernetes.io/blog/2026/04/23/kubernetes-v1-36-userns-ga/)

A `hostPath` volume bind-mounts a host directory into a Pod. Add one to `report-worker`:

```yaml
spec:
  hostUsers: false
  containers:
  - name: worker
    image: registry.example/report-worker:1.4
    securityContext:
      runAsUser: 0
    volumeMounts:
    - name: node-conf
      mountPath: /host-conf
  volumes:
  - name: node-conf
    hostPath:
      path: /etc/node-agent
```

A `0600` file owned by host `0:0` in that directory shows as `0 0` inside, **not** `nobody`. Container root is treated as its owner and can read it. Because this mount is writable, it can also change it.

So apply plain offset arithmetic to ordinary mounts. For an ID-mapped volume, compare the container's UID with the owner shown by `ls -ln` **inside**.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "Both containers report `uid=0`, so they are equally dangerous." Explain what is wrong, naming the file you would inspect.

> [!check]- Answer & Why  
> `id` reports the number **as seen inside** the process's user namespace. Inspect `/proc/<pid>/uid_map` from the host. A line `0 0 …` means inside root is host root. A line `0 100000 65536` means it is host UID 100000, with root's power only over things belonging to its namespace. Equal inside numbers can therefore carry very different host access.

> [!question] 2. Trace a cross-container path  
> Containers A and B **both** use the map `0 231072 65536`. An attacker is root in A. The host directory `/srv/shared` is an ordinary writable bind mount in A.
>
> 
>
```text
-rw-------  231105  231105  b-session.key    (written by B)
-rw-r--r--  0       0       policy.conf
-rw-------  0       0       deploy.token
```
>
> Which inside UID wrote the key? What can the attacker read or write? Give one fix.

> [!check]- Answer & Why
>
> - **Writer:** $231105 - 231072 = 33$.
> - **`b-session.key`: read and write.** UID 33 is mapped in A too, so A's root has power over it.
> - **`policy.conf`: read only**, through the "other" bit.
> - **`deploy.token`: neither.** Host root is unmapped.
>
> **Path:** foothold as root in A → shared directory → range shared with B → B's session key stolen or replaced.
>
> **Fix:** remove the shared mount. If sharing is unavoidable, share only what A needs and give A and B non-overlapping ranges. A would then find B's key owner unmapped.

> [!question] 3. Harden and verify  
> A Pod has `hostUsers: false`, `runAsUser: 0`, and the writable `hostPath` shown above. Its map is `0 327680 65536`. The application does not need host files. Write the hardened `spec`, then give checks that **can fail**.

> [!check]- Answer & Why
>
> 
>
```yaml
spec:
  hostUsers: false
  containers:
  - name: worker
    image: registry.example/report-worker:1.4
    securityContext:
      runAsNonRoot: true     # refuse to start as UID 0
      runAsUser: 10001
      runAsGroup: 10001
```
>
> Removing `hostPath` closes the direct route to host files. The non-root UID removes root's power inside the container. The user namespace keeps the host identity unprivileged: $327680 + 10001 = 337681$.
>
| Invariant | Probe | Fails if |
| --- | --- | --- |
| The Pod is not using host identities | `cat /proc/<pid>/uid_map` on the host | column 2 is `0` |
| The app is not inside root | `id -u` inside | it prints `0` |
| The host directory is absent | `grep /host-conf /proc/<pid>/mounts` | any line appears |
>
> Test the application too, since files in its image must be usable by UID 10001.

### Retention Anchors

**Core primitives**

- A **user namespace** gives processes their own user and group numbering.
- A map line reads **inside start, host start, count**.
- Translate with $H + (u - I)$, after checking that $u$ is in the range.

**Causal edges**

- No separate user namespace → container root is host UID 0.
- Separate namespace → host files owned by unmapped IDs get only the ordinary bit check.
- Mapped owner and group → container root's power applies.
- Shared ranges → containers can share identities on shared files.

**Boundary conditions**

- World-readable stays readable.
- ID-mapped volumes change which owner the kernel compares.
- Read-only stops writes, not reads.
- These predictions cover identity, permission bits and mounts. Other restrictions on the host may deny more.
- Kubernetes support also depends on the node's software. In practice it generally needs Linux kernel 6.3 or newer. [kubernetes](https://kubernetes.io/uk/docs/concepts/workloads/pods/user-namespaces/)
