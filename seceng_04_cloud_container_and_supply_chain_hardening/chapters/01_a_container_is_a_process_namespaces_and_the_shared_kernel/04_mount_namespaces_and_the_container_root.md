## Mount Namespaces and the Container Root

### Advance Organizer

**Where you are:** Chapter 1 has shown that a container is an ordinary host process with some separate views. This unit covers the view of **files**.

**Refreshers:**

- **The filesystem tree and mounts:** files form one tree starting at `/`, and the mount table records which storage is attached at which directory (the mount point).
- **Namespace identifiers:** two processes share a namespace when their links under `/proc/<pid>/ns` show the same number.

**Problem solved:** given a deployment file and a mount listing, you will be able to say which files a container can reach, and whether a write changes the host.

> [!question] Entry Prediction  
> A container runtime creates a new mount namespace for a container and has not yet done anything else.
>
> 1. How many entries does the new mount table have?
> 2. Later, the container is given a host directory and writes a file into it. Where is that file?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **The same entries as the table it was created from.** The kernel *copies* the table. It does not start empty.
> 2. **In the host directory.** The container gets a second path to the same files, not a duplicate of them.

---

### Concrete-to-Abstract Model

#### The case: a web shop container

An **orchestrator manifest** is a text file telling a cluster manager (here Kubernetes) what to run. A **Pod** is its unit of one or more containers. A **volume** is extra storage attached to a Pod, and `hostPath` means "use this directory from the host."

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop
spec:
  containers:
    - name: web
      image: registry.example/shop:1.4
      volumeMounts:            # where volumes appear inside the container
        - name: config
          mountPath: /etc/shop
          readOnly: true
        - name: uploads
          mountPath: /var/uploads
  volumes:                     # where volumes come from
    - name: config
      hostPath:
        path: /srv/shop/config
    - name: uploads
      hostPath:
        path: /srv/shop/uploads
```

On the host, the web process has PID 4242. The outputs below are illustrative and trimmed (system entries such as `/proc`, `/sys`, and `/dev` are left out).

`findmnt` prints a mount table. `-N 4242` selects the table that process 4242 sees, and `-o` picks the columns.

```text
$ sudo readlink /proc/1/ns/mnt
mnt:[4026531841]
$ sudo readlink /proc/4242/ns/mnt
mnt:[4026532512]

$ findmnt -N 1 -o TARGET,SOURCE,FSTYPE,OPTIONS
TARGET        SOURCE                          FSTYPE   OPTIONS
/             /dev/sda1                       ext4     rw
/data         /dev/sdb1                       ext4     rw

$ sudo findmnt -N 4242 -o TARGET,SOURCE,FSTYPE,OPTIONS
TARGET        SOURCE                          FSTYPE   OPTIONS
/             overlay                         overlay  rw,upperdir=/var/lib/rt/web/upper,...
/etc/shop     /dev/sda1[/srv/shop/config]     ext4     ro
/var/uploads  /dev/sda1[/srv/shop/uploads]    ext4     rw
```

Reading the terms:

- `/dev/sda1` and `/dev/sdb1` are disk partitions on the host. `ext4` is a common on-disk file format.
- `overlay` stacks the image's files under a **writable layer** belonging to this one container, and shows them as one tree. Changes go into the writable layer, and the image stays unmodified.

The two tables differ. Three mechanisms produce that difference.

#### Mechanism 1: a private mount table

Each mount namespace has its own mount table. A new one **starts as a copy** of its creator's table.

Linux can also forward mount changes between tables. The runtime turns off forwarding from the container back to the host before rearranging anything. After that, mounting or unmounting inside the container's table leaves the host's table unchanged. This is the **private mount table**.

It keeps the *list of attachments* private. It does not copy any files.

#### Mechanism 2: bind mounts

A **bind mount** makes an existing directory or file appear at a second path. There is one set of files with two names.

In the listing, `/dev/sda1[/srv/shop/uploads]` means "the directory `/srv/shop/uploads` inside the filesystem on `sda1`, attached here."

Each mount has its own `ro` (read-only) or `rw` (read-write) setting. That setting covers that mount, not necessarily other filesystems mounted beneath it. In Kubernetes, submounts under a `readOnly` volume may still be writable. Making the whole tree read-only takes both `readOnly: true` and `recursiveReadOnly`, on a cluster that supports it. [k8s](https://k8s.io/blog/2024/04/23/recursive-read-only-mounts/)

#### Mechanism 3: switching the root filesystem

The runtime now has a copy of the host's table, so every host path is still visible. It then does the following, in order:

1. It mounts the image tree (the overlay) at a staging directory.
2. It bind-mounts the requested host directories *inside* that tree. This must happen now, while host paths still have names.
3. It makes that tree the new `/`, using a system call named `pivot_root`.
4. It detaches the old root.

Steps 3 and 4 are the **root filesystem switch**. Path lookup now starts in the image tree, so the host's `/etc/shadow` (its password-hash file) has no path leading to it.

#### The picture

```mermaid
flowchart LR
  subgraph C["Container mount table"]
    CR["/ (overlay)"]
    CC["/etc/shop (ro)"]
    CU["/var/uploads (rw)"]
  end
  subgraph D["Files stored on the host disk"]
    IMG["image files"]
    UP["writable layer of this container"]
    CFG["/srv/shop/config"]
    UPL["/srv/shop/uploads"]
    SEC["/etc/shadow"]
  end
  subgraph H["Host mount table"]
    HR["/ (/dev/sda1)"]
  end
  CR -- "reads" --> IMG
  CR -- "changes" --> UP
  CC -- "bind, read only" --> CFG
  CU -- "bind, read and write" --> UPL
  HR --> CFG
  HR --> UPL
  HR --> SEC
```

No arrow runs from the container to `/etc/shadow`. Two arrows land on directories the host also uses.

#### The rule you can apply

To judge a path inside a container, find the mount line whose mount point is the **longest leading match** of that path.

| Governing line | A write goes to | Existing host files can change? |
| --- | --- | --- |
| `overlay` root | This container's writable layer | No |
| Host bind, `rw` | The host directory itself | **Yes**, if permission bits allow |
| Host bind, `ro` | Nowhere (refused) | No, but reading is still possible |

The writable layer does occupy host disk space. In this unit, "changes the host" means altering a file that the host uses under its own path.

**Invariant:** a container can reach only its image tree and what is explicitly mounted into it. Every writable host bind is therefore a deliberate door out, and must be justified.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a schedule viewer

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: schedule-viewer
spec:
  containers:
    - name: app
      image: registry.example/schedule-viewer:2.0
      securityContext:
        runAsUser: 0           # start the process as UID 0
      volumeMounts:
        - name: schedules
          mountPath: /app/schedules
  volumes:
    - name: schedules
      hostPath:
        path: /etc/cron.d
```

```text
TARGET          SOURCE                    FSTYPE   OPTIONS
/               overlay                   overlay  rw,...
/app/schedules  /dev/sda1[/etc/cron.d]    ext4     rw
```

**Cron** is the host's scheduled-job runner. It runs the jobs written in files under `/etc/cron.d`, as the user each job names.

Assume the app only needs to *display* schedules, an attacker has taken control of the app process, and no extra host security policy applies. Assume also the usual Kubernetes default: the kernel treats this container's UID 0 as the host's UID 0 when checking file permissions.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. Find the non-image lines | `/app/schedules` | Only these can reach existing host files. |
| 2. Translate the source | `sda1` is the host's `/`, so this is host `/etc/cron.d` | The name inside the container hides what the directory is for. |
| 3. Check the mount option | `rw` (the manifest omitted `readOnly`) | The mount will not refuse writes. |
| 4. Check permissions | The directory is owned by UID 0 with owner write | UID 0 may create files there. |
| 5. Ask who trusts these files | Host cron executes them | A file write becomes code execution. |

**Attack path:** control of the app → writable bind of `/etc/cron.d` → create a job naming `root` → host cron runs it as root, outside the container.

The mount namespace worked exactly as designed. The manifest opened the door.

**Hardened version** (changed part of the manifest):

```yaml
      securityContext:
        runAsUser: 10001       # an ordinary, non-root UID
      volumeMounts:
        - name: schedules
          mountPath: /app/schedules
          readOnly: true
```

`readOnly` removes write access through this path. The non-root UID is a second barrier, following least privilege. The job files can still be read, which the app needs.

**Probes that can fail:**

- `ls /app/schedules` should succeed, showing the needed access still works.
- `touch /app/schedules/probe` should fail with **`Read-only file system`**.
- If it says `Permission denied` instead, the check has **not** passed. The UID was stopped, but the mount may still be writable.

#### Faded step: finish the trace

A report job produces this listing. The host table is the one shown earlier (`sda1` at `/`, `sdb1` at `/data`). The process runs as UID 0.

```text
TARGET       SOURCE                      FSTYPE   OPTIONS
/            overlay                     overlay  rw,...
/reports     /dev/sdb1[/reports]         ext4     rw
/etc/report  /dev/sda1[/srv/report]      ext4     ro
```

> [!question] Complete the trace
>
> 1. What host path is behind `/reports`?
> 2. What happens on a write to `/reports/q4.csv`, to `/etc/report/limits.conf`, and to `/tmp/cache.bin`?

> [!check]- Answer & Why
>
> 1. **`/data/reports`.** The bracketed path is measured from the top of *that filesystem*. `sdb1` is attached at `/data`, so you join the two.
> 2. - `/reports/q4.csv`: **changes the host file** `/data/reports/q4.csv`. It is a writable bind.
>    - `/etc/report/limits.conf`: **refused**, because that mount is `ro`.
>    - `/tmp/cache.bin`: goes to the **writable layer**. No line for `/tmp` exists, so the longest match is `/`, the overlay.

One trap: binding a *whole* filesystem shows the device with no brackets. A plain `/dev/sdb1` in a container listing is still host data.

#### Misconception repair 1: "A new mount namespace starts empty"

Right after creation, and before the runtime rearranges anything, you would see two different identifiers:

```text
host process:  mnt:[4026531841]
new process:   mnt:[4026532512]
```

Yet both tables would list the same mounts, and the new process could still name the host's `/etc/shadow`. Permission bits would still apply, but nothing would be hidden.

**Repair:** a different identifier proves the *table* is separate. It says nothing about what the table *contains*. Read the listing.

#### Misconception repair 2: "Writes through a bind mount stay inside the container"

Back in the web shop:

```text
# inside the container
$ echo "hello from web" > /var/uploads/note.txt

# on the host
$ cat /srv/shop/uploads/note.txt
hello from web
```

No syncing or exporting happened. Both paths name **one file**. Removing the container discards its writable layer, but `note.txt` remains on the host.

**Repair:** separate *private table* from *private files*. The table entry belongs to the container, while the files behind it belong to the host. For file access, a container is only as walled off as its mount table and permission checks make it. It is not a separate computer.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A teammate says: "The container can't read the host's `/etc/shadow` because it has its own mount namespace." What is missing from this explanation? Answer in two or three sentences.

> [!check]- Answer & Why  
> A new mount namespace begins as a copy, so by itself it hides nothing. The private table lets the runtime **switch the root to the image tree and detach the old root** without disturbing the host, which removes every path to the host's file. A bind mount that includes `/etc/shadow` would give it a path again.

A **containerfile** is the recipe for building an image, and `COPY` places a file into that image.

```dockerfile
FROM registry.example/base:12
COPY app.conf /etc/app/app.conf
```

The image built from it runs with this Pod spec:

```yaml
spec:
  containers:
    - name: agent
      image: registry.example/agent:3.1
      securityContext:
        runAsUser: 0
      volumeMounts:
        - name: hostfs
          mountPath: /host
          readOnly: true
  volumes:
    - name: hostfs
      hostPath:
        path: /
```

Facts: the host has `sda1` at `/` and `sdb1` at `/data`. The runtime brings filesystems mounted beneath the source along with it. `/etc/shadow` is owned by UID 0 with mode `640`. No extra host security policy applies.

> [!question] B. Predict and harden  
> Predict each action, then propose a fix.
>
> 1. Read `/host/etc/shadow`
> 2. Create `/host/etc/cron.d/job`
> 3. Overwrite `/host/data/reports/q4.csv` (owned by UID 0, owner-writable)
> 4. Edit `/etc/app/app.conf`

> [!check]- Answer & Why
>
> 1. **Succeeds.** Read-only blocks changes, not reads, and UID 0 owns the file. The root switch is effectively undone for reading, because the whole host tree is bound back in.
> 2. **Refused** (`Read-only file system`). This path is on the top bind, which is `ro`.
> 3. **Can succeed and change the host.** `/host/data` is a separate mount for `sdb1`, and plain `readOnly` need not cover it.
> 4. **Succeeds, host unaffected.** `COPY` put this file in the image, so the change goes to the writable layer.
>
> **Fix:** remove the `/` mount. Mount only the specific directory the agent needs, with `readOnly: true`, and run as a non-root UID if that UID can read what is required. If that directory has filesystems beneath it, also set `recursiveReadOnly: Enabled`. Adding only the recursive setting to the `/` mount would stop writes but still expose the host's secrets.
>
> **Verify:** run `findmnt` from the host, and check that every host-backed line is one you intended and shows `ro`.

---

### Retention Anchors

**Core primitives**

- **Private mount table:** a separate list of attachments that starts as a copy.
- **Bind mount:** one set of files reachable by a second path.
- **Root filesystem switch:** make the image tree `/`, then detach the old root.

**Causal edges**

- Copy → make changes private → mount the image and binds → switch root → unlisted host paths become unreachable.
- Writable bind + permission to write + a host program that trusts the file → possible breakout.

**Boundary conditions**

- A different `mnt` identifier does not show what is visible.
- `ro` stops writes through that mount. It does not stop reads, or changes made by the host.
- `ro` on a parent may leave submounts writable.
- Image paths write to the container's layer. Host bind paths write to the host.

**Three questions for any listing:** What is host-backed? What is its real host path? Who trusts or must protect those files?
