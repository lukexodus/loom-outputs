## securityContext as Kernel Controls

### Advance Organizer

**Where you are.** You can read a PodSpec. This unit covers the part of it that decides how much power a container's process has when it asks the kernel for something.

**What you bring:**

- **User namespaces:** without a user namespace that maps it to another number, UID 0 inside a container is UID 0 to the node's kernel.
- **Privilege at program launch:** when a process runs a new program (`execve`), a set-user-ID root file or file capabilities can give it more privilege, unless `no_new_privs` is set.
- **Reading a PodSpec:** `spec` describes the pod, and `spec.containers` is a list with one key-value map per container.

**The problem.** An attacker who gets code running in your application inherits that process's user ID, capabilities, launch rules and writable files. A `securityContext` is the manifest block that sets those four things.

> [!question] Entry Prediction  
> An image's containerfile has no `USER` line. You run it with each of these settings separately. Write down both predictions before opening the answer.
>
> 1. With only `runAsNonRoot: true`, what UID does the application get?
> 2. With only `allowPrivilegeEscalation: false`, is the effective capability set empty?

> [!check]- Answer & Why
>
> 1. **None, because the container is not started.** `runAsNonRoot` is a check. It does not choose a UID. The image would run as UID 0, so the check fails.
> 2. **No.** The process is still root with the runtime's usual capabilities. This field stops the process from *gaining* privilege at a later program launch. It removes nothing the process already has.

### Concrete-to-Abstract Model

#### The grounded case

Here is a pod with no `securityContext`, running that image. `kubectl exec` runs a command inside a running container. PID 1 is the application.

```text
$ kubectl exec web -- grep -E '^(Uid|Gid|CapPrm|CapEff|CapBnd|NoNewPrivs):' /proc/1/status
Uid:        0   0   0   0
Gid:        0   0   0   0
CapPrm:     00000000a80425fb
CapEff:     00000000a80425fb
CapBnd:     00000000a80425fb
NoNewPrivs: 0

$ kubectl exec web -- grep ' / ' /proc/mounts
overlay / overlay rw,relatime 0 0
```

Read it line by line:

- The process is UID 0 and GID 0. The four numbers are the real, effective, saved and filesystem IDs.
- It holds a set of capabilities. `a80425fb` is a common runtime default. It includes `CHOWN`, `DAC_OVERRIDE`, `SETUID`, `NET_RAW` and others. Other runtimes grant different lists.
- `NoNewPrivs: 0` means a later program launch may add privilege.
- The root filesystem is mounted `rw` (read-write). `overlay` is the filesystem type that stacks the image layers into one directory tree.

#### Two places to write the block

A **pod-level `securityContext`** sits at `spec.securityContext` and supplies settings for all containers. A **container-level `securityContext`** sits inside one entry of `spec.containers`.

| Field | Pod level | Container level |
| --- | --- | --- |
| `runAsUser`, `runAsGroup`, `runAsNonRoot` | yes | yes |
| `capabilities` | no | yes |
| `allowPrivilegeEscalation` | no | yes |
| `readOnlyRootFilesystem` | no | yes |
| `fsGroup` (a group ID applied to volume files) | yes | no |

Two rules follow:

1. Where a field exists at both levels, **the container value wins, field by field**. Setting one field in a container leaves the other pod-level fields in force.
2. Container-only fields must be **repeated in every container**. A hardened first container says nothing about the second.

If you write `capabilities` at pod level, it never takes effect. Strict field checking, which `kubectl` uses by default, rejects it as an unknown field. Looser checking discards it.

#### What each field causes

The **kubelet** is the agent on each node that asks the container runtime to start containers.

```mermaid
flowchart TD
    A["Manifest securityContext<br/>container value beats pod value"] --> B["kubelet on the node"]
    B --> C{"runAsNonRoot true, and UID<br/>is 0 or cannot be checked?"}
    C -- yes --> X["Container not started<br/>CreateContainerConfigError"]
    C -- no --> D["Runtime prepares the process"]
    D --> E["runAsUser, runAsGroup<br/>set UID and GID"]
    D --> F["capabilities drop and add<br/>set the capability sets"]
    D --> G["allowPrivilegeEscalation false<br/>sets no_new_privs"]
    D --> H["readOnlyRootFilesystem true<br/>mounts / read-only"]
    E --> I["execve of the application"]
    F --> I
    G --> I
    H --> I
```

**Identity fields.** `runAsUser` and `runAsGroup` set numeric IDs and override the image's `USER`. The number does not need a name inside the image. `runAsNonRoot: true` only verifies that the UID is not 0.

**Capability fields.** `capabilities.drop` removes from the runtime's list, and `capabilities.add` adds to it. Names are written without the `CAP_` prefix. `drop: ["ALL"]` followed by a short `add` list is allowlist construction.

**Privilege-escalation field.** `allowPrivilegeEscalation: false` sets `no_new_privs`. Set-user-ID bits and file capabilities then grant nothing at `execve`.

**Read-only root filesystem field.** `readOnlyRootFilesystem: true` mounts `/` read-only, even against UID 0. Other mounts, such as volumes and `/dev/shm`, keep their own settings.

#### UID changes which capability sets are filled

This is where the five capability sets matter. The values below are what the application holds after it launches, assuming the program file carries no file capabilities and no set-user-ID bit.

| UID and settings | `CapPrm` | `CapEff` | `CapBnd` |
| --- | --- | --- | --- |
| root, defaults | `…a80425fb` | `…a80425fb` | `…a80425fb` |
| root, drop ALL, add `NET_BIND_SERVICE` | `…00000400` | `…00000400` | `…00000400` |
| non-root, defaults | `0` | `0` | `…a80425fb` |
| non-root, drop ALL, add `NET_BIND_SERVICE` | `0` | `0` | `…00000400` |

`0x400` is bit 10, which is `NET_BIND_SERVICE`. It permits binding ports below 1024.

For a non-root process launching an ordinary file, the new permitted set comes from file capabilities and the ambient set. Both are empty here, and these securityContext fields do not fill the ambient set. So **`add` does not hand a non-root application a usable capability**. It only raises the ceiling (the bounding set). The simplest fix for a web server is to listen on a port such as 8080.

#### The invariant

> For every container, the process starts with a non-zero UID and GID, has an empty bounding set, cannot gain privilege at launch, and cannot write to its root filesystem.

| Claim | Probe | Fails if you see |
| --- | --- | --- |
| Non-root identity | `Uid:` and `Gid:` lines | any `0` |
| No capabilities reachable | `CapPrm`, `CapEff`, **`CapBnd`** | any non-zero digit |
| No gain at launch | `NoNewPrivs:` | `0` |
| Read-only root | `/` line in `/proc/mounts` | `rw` |

These fields limit what one process may ask of a **shared** kernel. They do not give the container its own kernel, so a fully hardened container is still not isolated the way a virtual machine is.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: harden `web`

**Input bundle.**

```dockerfile
FROM registry.example/base/node:22
COPY server/ /srv/web/
CMD ["node", "/srv/web/server.js"]
```

The application listens on port 8080, writes temporary files to `/tmp`, and needs no capability. Assume its code files are readable by every user.

**Step 1: trace what a foothold gets.** Assume the attacker can run code inside the application.

| Precondition | Action | Gain | Cut point |
| --- | --- | --- | --- |
| UID 0, root filesystem `rw` | Alter files under `/srv/web` or plant tools | Changes last as long as this container | non-root UID, read-only root |
| `CAP_NET_RAW` effective | Open raw sockets | Craft packets from the pod's network namespace | drop ALL |
| UID 0 with no user namespace | Use any flaw that exposes a node file or process | The kernel treats the attacker as UID 0 there | non-root UID |

**Step 2: set identity at pod level.** Use `runAsUser: 10001` and `runAsGroup: 10001`. *Why:* the image would otherwise run as root. Setting the group too avoids being left with GID 0. Add `runAsNonRoot: true`. *Why, if the UID is already set:* if someone later deletes `runAsUser`, this root image is refused instead of silently running as root.

**Step 3: drop capabilities.** Use `drop: ["ALL"]` with no `add`. *Why, if non-root already shows `CapEff` as zero:* the bounding set is still full, so a set-user-ID root program could collect those capabilities.

**Step 4: block gain at launch.** Use `allowPrivilegeEscalation: false`. *Why, if the bounding set is now empty:* without it, a set-user-ID root program still turns the process into UID 0. That UID has no capabilities but owns root's files.

Steps 3 and 4 are separate layers:

| Non-root process runs a set-user-ID root program | Resulting UID | Resulting capabilities |
| --- | --- | --- |
| Neither control | 0 | default list |
| Drop ALL only | 0 | none |
| `no_new_privs` only | 10001 | none effective, ceiling still full |
| Both | 10001 | none, ceiling empty |

**Step 5: freeze the root filesystem and give back one writable place.** An `emptyDir` is an empty scratch directory that Kubernetes creates for the pod. Mounting one at `/tmp` keeps the application working.

**Result.**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  securityContext:              # pod level: shared identity
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
  containers:
    - name: web
      image: registry.example/shop/web:1.4   # pin a digest in real bundles
      ports:
        - containerPort: 8080
      securityContext:          # container level: repeat per container
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

**Step 6: verify with the same probes.**

```text
Uid:        10001   10001   10001   10001
Gid:        10001   10001   10001   10001
CapPrm:     0000000000000000
CapEff:     0000000000000000
CapBnd:     0000000000000000
NoNewPrivs: 1
overlay / overlay ro,relatime 0 0
```

Remaining exposure: `/tmp` is writable, so an attacker can still place files there and run them. The application's own memory, readable files and network access are also unchanged.

#### Faded practice: harden `api`

> [!question] Fill the blanks  
> The image ends with `USER appuser`, and inside the image `appuser` is UID 1001, GID 1001. The application listens on port 9000 and writes only to `/var/cache/api`. It needs no capability.
>
> 
>
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: ____
    runAsGroup: ____
  containers:
    - name: api
      image: registry.example/shop/api:2.0
      securityContext:
        allowPrivilegeEscalation: ____
        capabilities:
          ____: ____
        readOnlyRootFilesystem: ____
      volumeMounts:
        - name: cache
          mountPath: ____
  volumes:
    - name: cache
      emptyDir: {}
```
>
> Also predict what happens if you delete the `runAsUser` line.

> [!check]- Answer & Why
>
> 
>
```yaml
runAsUser: 1001
runAsGroup: 1001
allowPrivilegeEscalation: false
capabilities:
  drop: ["ALL"]
readOnlyRootFilesystem: true
mountPath: /var/cache/api
```
>
> - **1001** matches the image's own user, so file ownership inside the image still works.
> - **`false` and drop ALL** close both routes to more privilege: the launch gain and the ceiling.
> - **The mount path** is the only place the application writes. Mounting all of `/var` would open more than needed and hide the image's files there.
>
> **Without `runAsUser`,** the container is not started. The image gives a *name*, and the kubelet cannot confirm that a name maps to a non-zero number. The error says the image has a non-numeric user and it cannot verify the user is non-root.

#### Misconception repair

**"`runAsNonRoot: true` turns a root image into a non-root one."** It changes no UID. With the root image from the worked example and only this field, the manifest is accepted by the API, and then the pod's status shows:

```text
CreateContainerConfigError
Error: container has runAsNonRoot and image will run as root
```

To change the identity, use `runAsUser` or a numeric `USER` in the containerfile. The check also ignores the GID and does not watch for later UID changes.

**"`allowPrivilegeEscalation: false` drops all capabilities."** Here is the root image with only that field:

```text
Uid:        0   0   0   0
CapEff:     00000000a80425fb
CapBnd:     00000000a80425fb
NoNewPrivs: 1
```

Only the last line changed. "No escalation" means *no more than you already have*, and this process already has a lot.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A container sets only `runAsUser: 10001`. Its `CapEff` is all zeros. Explain how an attacker inside it could still end up holding capabilities, and name the two fields that each interrupt this.

> [!check]- Answer & Why  
> Zero effective capabilities describes the process **now**. Its bounding set still holds the default list, and `NoNewPrivs` is 0. If the image contains an exploitable set-user-ID root program, or one that simply runs commands, launching it gives effective UID 0 and fills the capability sets up to the bounding set.
>
> - `allowPrivilegeEscalation: false` stops the launch from granting anything.
> - `capabilities.drop: ["ALL"]` empties the ceiling, so there is nothing to collect. On its own it would still allow the change to UID 0.

> [!question] 2. Audit an unseen bundle  
> The `api` containerfile ends with `USER root`. For **each** container, state whether it starts, and if it does, predict `Uid`, `CapEff`, `CapBnd`, `NoNewPrivs` and whether `/` is writable. Assume the default list `a80425fb`. Then write a corrected manifest block **from memory**.
>
> 
>
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
  containers:
    - name: api
      image: registry.example/shop/api:3.1
      securityContext:
        runAsUser: 0
        allowPrivilegeEscalation: false
    - name: metrics
      image: registry.example/tools/metrics:2.0
      securityContext:
        capabilities:
          add: ["NET_BIND_SERVICE"]
        readOnlyRootFilesystem: true
```

> [!check]- Answer & Why  
> **`api` does not start.** Its `runAsUser: 0` overrides the pod's 10001, while `runAsNonRoot: true` is still inherited. The two contradict each other. `allowPrivilegeEscalation: false` has no bearing on this check.
>
> **`metrics` starts:**
>
| Item | Value | Cause |
| --- | --- | --- |
| `Uid` | 10001 | inherited from pod level |
| `CapEff` | 0 | non-root process, empty ambient set |
| `CapBnd` | `00000000a80425fb` | nothing dropped, and the added capability was already in the list |
| `NoNewPrivs` | 0 | field not set |
| `/` | read-only | field set |
>
> Its GID is not set by the manifest, so it comes from the image setup and may be 0.
>
> **Corrected block**, assuming neither application needs a capability or a port below 1024:
>
> 
>
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
  containers:
    - name: api
      image: registry.example/shop/api:3.1
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
        readOnlyRootFilesystem: true
    - name: metrics
      image: registry.example/tools/metrics:2.0
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
        readOnlyRootFilesystem: true
```
>
> If either application writes files, add an `emptyDir` mounted at only that path. The `USER root` line is overridden here, but changing it to a numeric non-root user protects the image wherever else it runs.

> [!question] 3. Break a weak probe  
> A teammate declares a container hardened because `CapEff` is zero and `touch /probe` fails. Why is this not enough?

> [!check]- Answer & Why  
> A non-root UID alone produces both results. `CapEff` is zero even with a full bounding set. `touch /probe` fails with **Permission denied** because `/` is normally owned by root, even when it is mounted `rw`. A read-only mount reports **Read-only file system** instead.
>
> A useful probe must be able to fail when the control is missing. Read `CapBnd`, `NoNewPrivs` and the mount options for `/`.

### Retention Anchors

**Core primitives**

| Field | What it causes | What it does not do |
| --- | --- | --- |
| `runAsUser` / `runAsGroup` | sets UID / GID | drop the bounding set |
| `runAsNonRoot` | refuses a UID 0 or unverifiable start | pick a UID |
| `capabilities.drop` / `add` | edits the runtime's capability list | give non-root a usable added capability |
| `allowPrivilegeEscalation: false` | sets `no_new_privs` | remove capabilities |
| `readOnlyRootFilesystem` | mounts `/` read-only | freeze other mounts |

**Causal edges**

- Non-root UID, then `execve` of an ordinary file, gives empty permitted and effective sets.
- Full bounding set, plus set-user-ID root, plus no `no_new_privs`, gives capabilities back.
- Read-only `/` needs explicit writable mounts for the paths the application writes.

**Boundary conditions**

- The container value overrides the pod value one field at a time.
- Capability, escalation and read-only fields are needed on every container.
- Writable mounts remain places to plant files.
- The kernel is still shared. These controls narrow the attack surface without creating a VM boundary.

**Write from memory:** pod level holds `runAsNonRoot`, `runAsUser`, `runAsGroup`. Each container holds `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem: true`.
