## Fields That Reach Into the Node

### Advance Organizer

**Where this fits.** In the last unit you read `securityContext` fields, which mostly control *what powers a container's process holds*. This unit reads fields that control *what belonging to the node that process can touch*. The node is the machine running the pod.

**Problem it solves.** A short line of YAML can remove an isolation wall. You need to read a manifest and say, unaided, which node takeover or node data theft that line makes possible, and what evidence would prove it.

**Refreshers**

- **Mounts and sockets:** a host directory or runtime control socket mounted into a container carries the node's files, or control of its runtime, with it.
- **Capabilities and shared PIDs:** a dangerous capability plus a shared host namespace can give more than either one alone.
- **Privileged mode:** one switch turns off many guards at once.
- **securityContext:** these fields become kernel controls such as UID, capability sets, `no_new_privs` and seccomp.

**Three new items**

1. **`hostPath` volume**
2. **Host PID, network and IPC flags**
3. **`privileged` field**

**Two assumptions hold throughout.** Pods use the node's user namespace (the Kubernetes default), so UID 10001 inside is UID 10001 on the node. Run any probe only on a throwaway lab cluster that you own.

---

> [!question] Entry Prediction  
> A team calls this pod hardened: it is non-root, has no capabilities, and cannot gain privileges.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-watcher
spec:
  hostPID: true
  containers:
  - name: agent
    image: registry.example/agent@sha256:<digest>
    securityContext:
      runAsUser: 10001
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: runtime
      mountPath: /host/run
  volumes:
  - name: runtime
    hostPath:
      path: /run/containerd
```
>
> Inside the container:
>
> 
>
```text
$ id
uid=10001 gid=0(root) groups=0(root)
$ grep -E 'CapEff|NoNewPrivs' /proc/self/status
CapEff: 0000000000000000
NoNewPrivs:     1
$ stat -c '%a %u:%g %F' /host/run/containerd.sock
660 0:0 socket
```
>
> **Commit to an answer:** can an attacker with a shell in this container take over the node? Name the check that allows or stops them.
>
> > [!check]- Answer & Why  
> > **Yes.** The socket's mode `660` means its owner (UID 0) and its group (GID 0) may read and write it. The process is not UID 0, but its group *is* GID 0, so the group bits let it connect.
> >
> > The socket controls the container runtime, which can start a new container with full power over the node. Dropping capabilities does not help, because an ordinary permission-bit match needs no capability.
> >
> > Why GID 0? The manifest sets no `runAsGroup`, and this image lists no group for user 10001, so the group falls back to 0.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete, what changes on a live system

A **PodSpec** is the `spec:` section of a pod manifest. The **node agent** (called the *kubelet*) reads it and has the container runtime start the containers.

Compare namespace links on a lab node, in an ordinary pod, and in a pod with `hostPID: true`. The numbers are illustrative; only *same or different* matters.

```text
# On the node
$ sudo readlink /proc/1/ns/pid /proc/1/ns/net
pid:[4026531836]
net:[4026531840]

# Ordinary pod
$ readlink /proc/self/ns/pid /proc/self/ns/net
pid:[4026532511]
net:[4026532448]
$ tr '\0' ' ' < /proc/1/cmdline
/app/server

# Pod with hostPID: true
$ readlink /proc/self/ns/pid /proc/self/ns/net
pid:[4026531836]        <- same as node
net:[4026532602]        <- still separate
$ tr '\0' ' ' < /proc/1/cmdline
/sbin/init              <- the node's first process
```

One flag shared one namespace. The network wall stayed up.

#### Stage 2: Representational, the openings

```mermaid
flowchart LR
  subgraph POD["Pod: container processes"]
    P["Attacker foothold"]
  end
  subgraph NODE["Node: one shared kernel"]
    F["Node files and sockets"]
    PR["All node processes"]
    N["Node network and localhost"]
    I["Node shared memory and queues"]
    D["Node devices and kernel settings"]
  end
  P -->|"hostPath"| F
  P -->|"hostPID"| PR
  P -->|"hostNetwork"| N
  P -->|"hostIPC"| I
  P -->|"privileged"| D
```

| Field | Where it is written | What happens underneath | What still stands in the way |
| --- | --- | --- | --- |
| `hostPath` | `spec.volumes[]`, then used by `volumeMounts[]` | Bind mount of a node path into the container | Permission bits, read-only flag, security module (LSM) policy |
| `hostPID: true` | directly under `spec` | No new PID namespace | UID/GID and capability checks, LSM |
| `hostNetwork: true` | directly under `spec` | No new network namespace | Each service's own authentication; capabilities for traffic capture |
| `hostIPC: true` | directly under `spec` | No new IPC namespace | Permission bits on each IPC object, LSM |
| `privileged: true` | a container's `securityContext` | All capabilities, host devices, seccomp and LSM confinement off, kernel interfaces writable | UID (non-root starts with no effective capabilities); separate namespaces |

#### Stage 3: Abstract, the invariant rule

Each field grants **reach**. The process's identity and capabilities supply **authority**. A path needs both, plus something worth having:

$$
\text{path} = \text{exposed node object} + \text{every remaining check passes} + \text{useful data or influence}
$$

**Invariant:** a container reaches only the node objects its job requires, with only the access that job requires.

**Probe:** for every restriction you claim, attempt the forbidden action. The probe fails your configuration if the action succeeds.

---

### First-Principles Mechanism & Misconceptions

#### Why each field works

**`hostPath` volume.** It has two halves:

```yaml
volumes:                  # half 1: pick a node path
- name: logs
  hostPath:
    path: /var/log/myapp
    type: Directory
containers:
- name: agent
  volumeMounts:           # half 2: place it in this container
  - name: logs
    mountPath: /host/logs
    readOnly: true        # defaults to false
```

The private mount table still exists, but the bind mount places a piece of the node inside it. Note these boundaries:

- `type: Directory` only checks what exists at that path before startup. It restricts nothing afterward.
- `readOnly: true` blocks file changes, but **does not block connecting to a Unix socket**. Requests sent through the socket can still change the node.
- By default, `readOnly` does not extend to other filesystems mounted *beneath* the chosen path.

**Host flags.** Normally the pod gets its own namespace. With a host flag set, its containers join the node's namespace instead. The flag applies to **every container in the pod**.

- **PID:** `/proc` lists node processes, including other pods' processes. Command lines are usually readable by anyone. Environment variables and `/proc/<pid>/root` face stricter identity and capability checks.
- **Network:** `127.0.0.1` now means *the node's* localhost. Connecting to a port needs no root and no capability. Capturing traffic needs `NET_RAW`.
- **IPC:** the pod shares the node's shared memory, message queues and semaphores (tools processes use to exchange data). Common runtimes also mount the node's `/dev/shm`, its shared-memory directory.

**`privileged` field.** It exists only in a *container's* `securityContext`, not the pod-level one. Setting a seccomp profile does not restrain a privileged container. The API also rejects `privileged: true` combined with `allowPrivilegeEscalation: false`.

**Check every container list**, including `initContainers` (containers that run to completion before the main ones start).

#### Misconception 1: "Pod boundaries still hold when a host namespace is shared"

> [!question] Predict  
> Pod A has `hostPID: true` and runs as root with default capabilities. Pod B, on the same node, runs as root with the same defaults and holds a database password in an environment variable. No LSM rule separates them. Can A read it?
>
> > [!check]- Answer & Why  
> > **Refuted: yes, it can.** A sees B's process and can read `/proc/<pid>/environ`. The UIDs and GIDs match, and B holds no capability that A lacks.
> >
> > **Repair:** the kernel does not check pod names. It checks namespaces, identities, capabilities and LSM rules. `hostPID` puts you among every process on the node, including your neighbors'.
> >
> > A label-based LSM policy giving each container its own label could refuse this read. Verify that; do not assume it.

#### Misconception 2: "A non-root pod can safely mount any host path"

> [!question] Predict  
> A pod runs as UID and GID 10001, drops all capabilities, and mounts the node's `/` read-only. Is the node's data safe?
>
> > [!check]- Answer & Why  
> > **Refuted: no.** It can read every file that "other" users may read, provided the parent directories let them through. It can also read files owned by UID 10001 or GID 10001, including another workload's files that reuse those numbers. It may connect to sockets whose permission bits allow it.
> >
> > **Repair:** "non-root" says who you are. Safety depends on what *that identity* can do to *each object exposed*.

#### Misconception 3: "A container is walled off like a virtual machine"

A container is a process on the node's kernel, so a manifest can simply decline to build a wall. A virtual machine has its own guest kernel. Sandboxed runtimes change what some fields reach, so check the runtime's documented behavior.

#### Worked Example: trace, cut, verify

A backup tool only needs to read `/etc/myapp`, but ships like this:

```yaml
spec:
  hostNetwork: true
  containers:
  - name: backup
    image: registry.example/backup@sha256:<digest>
    securityContext:
      runAsUser: 0
    volumeMounts:
    - name: etc
      mountPath: /host/etc
  volumes:
  - name: etc
    hostPath:
      path: /etc
```

**Step 1: list the host-reaching fields.** There are two: `hostPath` and `hostNetwork`. Trace each separately, because removing one may leave the other.

**Step 2: find the authority.** The process is UID 0 with the runtime's default capabilities.

**Step 3: trace with evidence.** The node's job scheduler, *cron*, runs commands listed in files under `/etc/cron.d`.

| Path | Precondition | Action | Gain | Evidence needed |
| --- | --- | --- | --- | --- |
| A | Foothold, UID 0, writable `/host/etc`, node runs cron, LSM permits the write | Add a job file under `/host/etc/cron.d` | Code runs as node root | `id`; `rw` in `/proc/self/mountinfo`; cron running on node |
| B | Foothold, shared network, a node service listens on localhost without authentication | Connect to `127.0.0.1:<port>` | Whatever that service offers | Listening sockets in `/proc/net/tcp`; a request succeeds |

Why A works: the file is written by UID 0, and the node's scheduler trusts files in that directory. Path B is **conditional** until you find such a service. Record it as unproven, not as safe.

```mermaid
flowchart LR
  S["Shell in container as UID 0"] --> W["Write to mounted node /etc"]
  W --> C["Node cron reads new job"]
  C --> T["Node root: takeover"]
  S --> L["Reach node localhost"]
  L -->|"only if unauthenticated service"| G["Control of that service"]
```

**Step 4: cut.** Narrow the path, make it read-only, remove host networking and reduce authority.

```yaml
spec:
  containers:
  - name: backup
    image: registry.example/backup@sha256:<digest>
    securityContext:
      runAsNonRoot: true
      runAsUser: 10001
      runAsGroup: 10001
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
      seccompProfile:
        type: RuntimeDefault
    volumeMounts:
    - name: config
      mountPath: /host/config
      readOnly: true
  volumes:
  - name: config
    hostPath:
      path: /etc/myapp
      type: Directory
```

This assumes the node's permission bits let UID or GID 10001 read those files.

**Step 5: probe.**

| Claim | Probe | Configuration fails if |
| --- | --- | --- |
| Config mount is read-only | `touch /host/config/probe` | The file is created (expected error: `Read-only file system`) |
| Network is separate | Compare `readlink /proc/self/ns/net` with the node's | The values match |
| Identity is non-root | `id` | UID or GID is 0 |
| Only intended files are exposed | `ls -R /host/config` | Anything unneeded appears |

#### Faded Example

```yaml
spec:
  hostPID: true
  containers:
  - name: debugger
    image: registry.example/debug@sha256:<digest>   # runs as root
    securityContext:
      privileged: true
```

> [!question] Complete the trace  
> Given: the foothold is a root shell, and `/proc` shows every node process.
>
> 1. What can the attacker open, using PID 1, to reach node files? Which checks now pass?
> 2. Would removing only `hostPID` close node takeover?
> 3. Would removing only `privileged` close all node data paths?
>
> > [!check]- Answer & Why
> >
> > 1. `/proc/1/root`, the root directory as the node's first process sees it. The container has all capabilities and no LSM confinement, so the access check passes. This gives read and write access to node files, which is takeover.
> > 2. **No.** A privileged root process can still see node disk devices and holds `SYS_ADMIN`, so it can mount the node's disk.
> > 3. **No.** `/proc/1/root` should now be refused, since PID 1 holds capabilities this container lacks. But other containers' processes with equal or fewer capabilities and matching identity may still expose environment variables and files, unless LSM rules refuse.
> >
> > **Why:** the two fields create overlapping but independent paths. Remove both, then probe each.

---

### Contrasting Cases

|  | Case A: narrow log reader | Case B: network agent | Case C: privileged, non-root | Non-example: scratch space |
| --- | --- | --- | --- | --- |
| Key setting | `hostPath: /var/log/myapp`, read-only | `hostNetwork: true` | `privileged: true`, `runAsUser: 10001` | `emptyDir: {}` (a new empty directory made for this pod) |
| Reaches existing node objects? | Yes, one directory | Yes, node network | Yes, devices and kernel interfaces | No |
| What decides the gain | What the logs contain and who may read them | Which services trust local callers | Whether the process can become UID 0 | Nothing from the node is handed in |
| Verdict | Can be justified; residual data exposure | Risk even with no capabilities | Latent takeover | A volume, but not a host-reaching one |

**Case C in detail.** UID 10001 starts with an empty effective set, so it cannot use the capabilities directly. But `no_new_privs` cannot be turned on here. If the image contains a usable set-user-ID root binary, running it yields UID 0 with the full bounding set available.

Probe the image for such files: `find / -xdev -perm -4000 -user 0`. An empty result on the root filesystem narrows this path but does not justify keeping `privileged`.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each check.

> [!question] 1. Mechanism recall  
> For `hostPath`, the three host flags and `privileged`, state in one line each what changes underneath.
>
> > [!check]- Answer & Why
> >
> > - `hostPath`: a node path is bind-mounted into the container's mount table.
> > - `hostPID`, `hostNetwork`, `hostIPC`: the pod joins the node's namespace of that kind instead of getting its own.
> > - `privileged`: the container gets all capabilities and host devices, loses seccomp and LSM confinement, and gets writable kernel interfaces.
> >
> > **Why it matters:** if you know the kernel change, you can derive the path without memorizing a list of bad YAML.

> [!question] 2. Discrimination  
> Which of these give reach into the node?
>
> - **A:** an `emptyDir` volume mounted at `/tmp`
> - **B:** a `hostPath` to the runtime socket with `readOnly: true`, process is root
> - **C:** `hostIPC: true`
> - **D:** `capabilities.add: ["NET_BIND_SERVICE"]` (permits listening on low-numbered ports), with no host fields
>
> > [!check]- Answer & Why  
> > **B and C.**
> >
> > B still allows connecting and sending control requests, because read-only does not stop socket use. C shares node IPC objects; the actual gain depends on what exists and on its permission bits.
> >
> > A is fresh storage. D changes authority inside the pod's own network namespace and adds no node object.

> [!question] 3. Novel transfer
>
> 
>
```yaml
spec:
  hostNetwork: true
  containers:
  - name: exporter
    securityContext:
      runAsUser: 65534
      runAsGroup: 65534
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
    volumeMounts:
    - { name: root, mountPath: /host, readOnly: true }
  volumes:
  - name: root
    hostPath: { path: / }
```
>
> Lab evidence (parent directories are traversable):
>
> 
>
```text
644 0:0  /host/etc/app/db.conf                  (contains a password)
660 0:0  /host/run/containerd/containerd.sock
LISTEN   127.0.0.1:9000                         (admin page, no login)
```
>
> The exporter only needs to read `/var/lib/metrics`. Trace each path, say which is *not* open, then give the cuts and probes.
>
> > [!check]- Answer & Why  
> > **Open, node data:** foothold, then read `db.conf` through the "other" read bit, gaining the database password.
> >
> > **Open, node service:** foothold, then connect to `127.0.0.1:9000`, gaining whatever the admin page controls. You need to inspect its functions before claiming takeover.
> >
> > **Not open as shown:** the runtime socket. UID 65534 is not 0, GID 65534 is not 0, and "other" has no access. This assumes there is no extra group membership; confirm with `id`.
> >
> > **Cuts:** mount only `/var/lib/metrics` read-only, and remove `hostNetwork`. Keep the identity and capability restrictions. If the password was exposed, change it.
> >
> > **Probes:** `cat /host/etc/app/db.conf` must fail. A connection to `127.0.0.1:9000` must not reach the node's admin page. The network namespace link must differ from the node's. Reading the intended metrics must still succeed.

> [!question] 4. Spiral link: breakout tracing and privileged mode  
> A reviewer says: "`privileged: false` is set, so we have no node takeover risk." The pod also has `hostPID: true`, runs as root and adds `SYS_PTRACE`. Write the path as precondition, action and gain. Name the evidence that could break it.
>
> > [!check]- Answer & Why  
> > **Precondition:** foothold as UID 0, `SYS_PTRACE` effective, shared node PIDs, and no LSM rule refusing access to node processes.
> >
> > **Action:** open `/proc/1/root`.
> >
> > **Gain:** the node's files with root identity, leading to takeover if the files are writable.
> >
> > **Evidence:** check `CapEff`, compare PID namespace links, read the LSM label in `/proc/self/attr/current`, and attempt to list `/proc/1/root` in the lab. A runtime's default path-based profile may refuse this step. Check the denial audit log.
> >
> > **Cut points:** remove `hostPID`, remove `SYS_PTRACE`, and run as non-root. `privileged: false` rules out one switch, not every combination that rebuilds its power.

---

### Retention Anchors

**Primitives**

- `hostPath` = a piece of the node's filesystem inside the container.
- `hostPID`, `hostNetwork`, `hostIPC` = join the node's namespace, for the whole pod.
- `privileged` = many guards off, for one container.

**Causal edges**

- Field → reach. UID, GID, capabilities and LSM → authority. Reach + authority + value → path.
- Writable node file that node root consumes → code as node root.
- Runtime socket you may connect to → control of the node.
- Shared network → node localhost, with no privilege needed to connect.
- Shared PIDs → neighbors become visible, and sometimes readable.
- Each independent path needs its own cut and its own failing-capable probe.

**Refuted**

- ✗ "The pod boundary survives a shared namespace."
- ✗ "Non-root makes any host mount safe."
- ✗ "Read-only neutralizes a socket."
- ✗ "`privileged: false` means no takeover path."
