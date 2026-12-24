## What docker run Actually Does

### Advance Organizer

In ch02.it03 you built a container by hand: you prepared a root filesystem, created namespaces and a cgroup, restricted privileges, and started a program inside.

Docker automates that work and adds one thing your version lacked: **a standard way to package a filesystem, name it, and move it between machines**.

| You already know | This unit adds | Next unit |
| --- | --- | --- |
| Kernel primitives, assembled by hand | Who assembles them for you, and from what package | Making your own package |

The problem it solves: when a container misbehaves in production, you need to know *which files* it started from, *which kernel settings* were applied, and *which program* is responsible for each.

> [!question] Entry Prediction  
> You run `docker run python:3.13-alpine` on a machine that has never seen this image. Commit to answers before reading on.
>
> 1. Does a small operating system boot?
> 2. Which steps from your hand-built version will happen?
> 3. Is the `docker` command you typed the parent process of the container's program?

> [!check]- Answer & Why
>
> 1. **No.** There is no second kernel. The container is a process on the host's kernel.
> 2. **Nearly all of them.** Root filesystem, namespaces, cgroup, `pivot_root`, networking, privilege restriction, and exec. One important exception is that Docker does **not** create a user namespace by default.
> 3. **No.** The `docker` command only sends requests to a background service. A different process ends up as the parent.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one command

```bash
docker run -d --name web --memory 256m --cpus 0.5 -p 8080:8000 \
  python:3.13-alpine python3 -m http.server 8000
```

| Piece | Meaning |
| --- | --- |
| `-d` | Run in the background |
| `--name web` | Call this container `web` |
| `--memory 256m`, `--cpus 0.5` | Resource limits |
| `-p 8080:8000` | Publish host port 8080 to container port 8000 |
| `python:3.13-alpine` | Which package of files to start from |
| `python3 -m http.server 8000` | Program to run (a small web server) |

#### Vocabulary first

- An **image** is a read-only package: files plus default settings.
- A **container** is one instance made from an image: its own writable layer, its own settings, and (while running) its processes. The relation resembles program vs process.
- A **registry** is a server that stores images. Docker Hub is the default one.
- A **daemon** is a long-running background service.

Four programs cooperate:

| Program | What it is | Its job |
| --- | --- | --- |
| `docker` | Command-line client | Sends your request to the Engine |
| **Engine** (`dockerd`) | Daemon | Accepts requests, sets up networking, coordinates |
| **containerd** | Daemon underneath the Engine | Manages container lifecycles and, on newer installs, images |
| **runc** | Short-lived program | Makes the kernel calls that create the container, then exits |

#### Worked example: four stages

**Stage 1: PULL (get the package).** The Engine looks for the image locally. By default it downloads only when the image is not already present. If it is missing, the download fetches a list of parts, then each part. [docs.docker.com](https://docs.docker.com/reference/cli/docker/container/run/)

*Why parts?* A part you already have, perhaps shared with another image, need not be downloaded again.

**Stage 2: UNPACK (make a root filesystem).** Each downloaded layer is extracted into its own directory. Those become overlayfs **lower** directories. Docker then gives `web` a new, empty **upper** directory and mounts the **merged** view.

*Why a fresh upper?* The shared layers stay untouched, so many containers can reuse them.

**Stage 3: ISOLATE (build the walls).**

- A cgroup is created. `memory.max` is set to $256 \times 1024 \times 1024 = 268{,}435{,}456$ bytes. `cpu.max` is set to `50000 100000`, meaning 50 ms of CPU time per 100 ms period.
- New mount, PID, network, and UTS namespaces are created. Docker also creates two you have not needed: IPC (private inter-process communication objects) and cgroup (hides the host's cgroup paths).
- `pivot_root` moves into the merged directory, and a fresh `/proc` is mounted.
- The Engine connects a veth pair to its bridge (`docker0`) and adds NAT rules, so host port 8080 reaches container port 8000.

*Why before the program starts?* A limit or wall applied afterwards would leave a window where the program runs unrestricted.

**Stage 4: EXEC (become the program).** Capabilities are reduced, a seccomp filter is applied, and `python3` is exec'd as PID 1 in its PID namespace. For this image, the words after the image name replace its default command. runc then exits.

#### Representational: who talks to whom

```mermaid
sequenceDiagram
    participant C as docker CLI
    participant E as Engine
    participant D as containerd
    participant R as runc
    participant K as Linux kernel
    C->>E: Create container from image
    E-->>C: No such image
    C->>E: PULL it
    E->>D: Fetch and UNPACK layers
    C->>E: Create container (again), then start
    E->>D: New writable layer and runtime settings
    D->>R: Via a shim, build from these settings
    R->>K: ISOLATE (namespaces, cgroup, pivot_root)
    E->>K: Network (veth, bridge, NAT)
    D->>R: Start
    R->>K: EXEC python3 (limits on privilege applied first)
    Note over R: runc exits, the shim stays as parent
```

A **shim** is a small helper process, one per container here, that stays behind to hold the container's input and output and to collect its exit status.

#### Matching Docker to your hand-built version

| Stage | By hand | Docker | Who does it |
| --- | --- | --- | --- |
| Pull | Obtained a root filesystem yourself | Downloads image parts from a registry | containerd* |
| Unpack | Made lower, upper, merged | Same overlayfs structure | containerd* |
| Isolate | Wrote cgroup files | Same files | runc |
| Isolate | `unshare`, `pivot_root`, fresh `/proc` | Same kernel features | runc |
| Isolate | veth, bridge, NAT | Same, using `docker0` | Engine |
| Isolate | User namespace mapping | **Off by default** | Nobody |
| Exec | Dropped privileges, ran program | Default capability set and seccomp profile, then exec | runc |

*This depends on the install. Fresh installs of Engine 29.0 and later use containerd's image storage by default, while upgraded installs keep the older overlay2 storage until it is switched. In the older arrangement, the Engine does pull and unpack itself. [docs.docker.com](https://docs.docker.com/engine/storage/containerd/)

#### Abstract: the invariant

$$
\text{run} = \text{pull (if missing)} + \text{create} + \text{start}
$$

**Create** prepares the writable layer and records settings. **Start** builds the isolation and execs the program. Docker introduces no new kind of isolation here: the walls are kernel features you have already used.

#### Run it and prove it

In a root shell on your lab VM with Docker installed, run the `docker run` command above, then:

```bash
PID=$(docker inspect -f '{{.State.Pid}}' web)    # host's number for the container's PID 1

readlink /proc/self/ns/{pid,net,mnt,uts,user}    # your shell
readlink /proc/$PID/ns/{pid,net,mnt,uts,user}    # the container

CG=/sys/fs/cgroup$(cut -d: -f3 /proc/$PID/cgroup)
cat $CG/memory.max $CG/cpu.max

grep -w overlay /proc/$PID/mountinfo             # lowerdir= and upperdir=
ps -o pid,ppid,user,cmd -p $PID
ps -o pid,cmd -p $(ps -o ppid= -p $PID)          # the parent
curl -sI http://localhost:8080

docker rm -f web                                 # tear down
```

Expect four namespace identities to differ and `user` to match. The limits should read `268435456` and `50000 100000`. The parent should be a `containerd-shim` process, and `curl` should return status 200.

---

### First-Principles Mechanism & Misconceptions

#### What is inside an image

Images follow a published standard from the **OCI** (Open Container Initiative), so different tools can read them. Three terms make it readable:

- A **digest** is a fingerprint computed from exact bytes (here with SHA-256). Change one byte and you get a different fingerprint.
- A **blob** is a chunk of bytes stored and fetched by its digest.
- A **layer** is a blob holding an archive (many files bundled into one, usually compressed) of filesystem changes: files added, changed, or deleted.

Two small JSON documents (JSON is a text form of maps and lists) tie these together. The digests below are shortened and made up.

```jsonc
// MANIFEST: the packing list
{
  "config": { "digest": "sha256:c0c0…" },
  "layers": [ { "digest": "sha256:1a1a…" },      // bottom
              { "digest": "sha256:2b2b…" } ]     // top
}
// CONFIG: the defaults
{
  "architecture": "amd64",                       // CPU type
  "config": { "Cmd": ["python3"],                // default command
              "Env": ["PATH=/usr/local/bin:/usr/bin:/bin"] },
  "rootfs": { "diff_ids": ["sha256:d1d1…", "sha256:d2d2…"] }
}
```

The two layer lists differ because the manifest fingerprints the blobs as transferred, while a diff ID fingerprints the uncompressed layer archive. [raw.githubusercontent.com](https://raw.githubusercontent.com/opencontainers/image-spec/v1.1.1/config.md)

**Why digests matter causally:** the manifest names its parts by digest. So a manifest's own digest fixes the whole image: you cannot swap a layer without changing the manifest, and therefore its digest.

#### Two different "config" files

|  | Image config | Runtime `config.json` |
| --- | --- | --- |
| Where it comes from | Shipped in the image | Generated on your host at run time |
| Contains | Defaults | Defaults **plus your flags**: limits, namespaces, privileges |
| Who reads it | Engine or containerd | runc |

runc never contacts a registry. It receives a **bundle** (a `config.json` and a root filesystem) and builds what it describes.

#### Names: tags and digests

```mermaid
flowchart TD
    T["Tag: python:3.13-alpine<br/>(movable label)"] -.->|currently points to| I["Index, named by digest<br/>(one entry per CPU type)"]
    I --> A["Manifest for amd64"]
    I --> B["Manifest for arm64"]
    A --> C["Config blob"]
    A --> L1["Layer blob 1"]
    A --> L2["Layer blob 2"]
```

A **tag** is a human-readable label that the publisher can repoint. A **digest reference** (`name@sha256:…`) names exact content. An **index** is a list of manifests for different CPU types. If you give no tag, Docker assumes `latest`.

#### Misconception 1: "`latest` identifies one image"

> [!question] Predict  
> Server A first ran `shop/api:latest` on Monday. On Wednesday the publisher pushed (uploaded) a new version under `latest`. On Friday, server B runs it for the first time, and server A recreates its container with the same command. Same code on both?

> [!check]- Answer & Why  
> **No.** A already has something locally called `shop/api:latest`, so the default pull policy does not ask the registry. A runs Monday's content. B has nothing, so it downloads Wednesday's.

**Refute:** `latest` is only the default tag name. It promises neither "newest" nor "unchanging".

**Repair:** a tag answers "what does this label point to *now*, on *this* machine?" For identical content, deploy by digest. `--pull always` rechecks the tag, but the tag can still move between two servers' pulls.

**Boundaries of the repair:**

- A digest guarantees *which bytes*, not that they are bug-free or still stored in the registry.
- An index digest can resolve to different manifests on amd64 and arm64.

The IMAGE ID that Docker displays also varies: newer containerd-based setups show a manifest digest (or an index digest) where older ones showed the config digest. Compare like with like. [labs.iximiuz.com](https://labs.iximiuz.com/tutorials/container-image-from-scratch)

#### Misconception 2: "Changes in a container are saved into its image"

> [!question] Predict  
> What does the second command print?
>
> 
>
```bash
docker run --name a alpine:3.22 sh -c 'echo hello > /note'
docker run --rm alpine:3.22 cat /note
```
>
> (`--rm` removes the container when it exits.)

> [!check]- Answer & Why  
> **An error: no such file.** The first write went into container `a`'s upper directory. The second container got its own empty upper directory over the same lower layer.

**Refute** by looking at where the file went:

```bash
docker diff a      # prints: A /note   (A = added, relative to the image)
```

**Repair:**

```mermaid
flowchart BT
    L["Image layers (read-only, shared)"]
    U1["Container a: upper dir with /note"]
    U2["Second container: its own empty upper dir"]
    L --> U1
    L --> U2
```

| Event | Container `a`'s `/note` | Image |
| --- | --- | --- |
| Program exits or container stops | Kept | Unchanged |
| Container started again | Still there | Unchanged |
| `docker rm a` | **Discarded** | Unchanged |

**Boundary:** `docker commit a my-alpine` (run before removing `a`) packages the upper directory as an extra layer of a **new** image. The original image still does not change.

#### Why three programs instead of one?

Each has a narrow job. runc can exit once the container is running because the kernel, not runc, maintains the namespaces and enforces the limits. The shim lets containerd restart without killing container processes. Keeping containers running through an *Engine* restart also needs a setting called live restore.

**Where this unit's model breaks or changes:**

- **macOS or Windows with Docker Desktop:** Linux containers run inside a Linux virtual machine, so these `/proc` checks belong inside that machine, not your desktop.
- **A different runtime in place of runc:** some alternatives add stronger isolation, such as a small virtual machine per container.
- **Flags that remove walls:** `--network host` skips the private network namespace.

---

### Contrasting Cases

#### Three ways to name "the same" software

| Reference | Can its content change? | Good for |
| --- | --- | --- |
| `python` | Yes (means `python:latest`) | Quick experiments |
| `python:3.13-alpine` | Yes, the tag can be repointed | Following updates within a chosen line |
| `python@sha256:…` | No | Reproducible deployment and rollback |

#### Image, container, and a non-example

|  | Image | Container | **Non-example:** virtual machine disk image |
| --- | --- | --- | --- |
| Writable? | No | Yes, in its upper layer | Typically yes, when the machine runs |
| Has its own kernel? | No | No, shares the host's | Usually yes |
| How it starts | It does not run by itself | Kernel creates isolated processes | A virtual machine boots from it |

The word "image" appears in both worlds. A container image supplies user-space files and defaults, not a kernel to boot.

#### Faded Example

The image `shop/api:v2` is **not** present locally. Its config's default command is `/app/server`, and the server listens on port 80.

```bash
docker run -d --name api --memory 512m --cpus 1.5 -p 9000:80 shop/api:v2
```

> [!question] Complete stages 2 to 4
>
> 1. **Pull (done for you):** nothing is local, so the tag is looked up in the registry, then the manifest, config, and missing layers are downloaded.
> 2. **Unpack:** the layers become ______, and `api` gets ______.
> 3. **Isolate:** `memory.max` = ______, `cpu.max` = ______, and NAT sends ______ to ______.
> 4. **Exec:** the program is ______, its PID inside is ______, and its parent on the host is ______.

> [!check]- Answer & Why  
> 2. Read-only **lower** directories, and a **new empty upper** directory. This protects the shared layers.  
> 3. $512 \times 1024 \times 1024 = 536{,}870{,}912$. `150000 100000`, because 1.5 CPUs is 150 ms of CPU time per 100 ms period, spread over more than one core. Host port **9000** goes to container port **80**.  
> 4. **`/app/server`**, since no words follow the image name. PID **1** in the new PID namespace. The parent is the **shim**, because runc has exited.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each key.

> [!question] 1. Mechanism recall  
> Trace `docker run` for an image that is not local. Name each stage, its hand-built equivalent, and the program responsible.

> [!check]- Answer & Why
>
> - **Pull:** obtaining a root filesystem. containerd on newer default installs (Engine on the older storage).
> - **Unpack:** lower, upper, merged. Same owner as pull.
> - **Isolate:** cgroup files, namespaces, `pivot_root`, `/proc` (runc); veth, bridge, NAT (Engine).
> - **Exec:** restrict privileges and exec (runc, which then exits, leaving the shim).
>
> The order matters: files must exist before they can be the root, and restrictions must be in place before your program runs.

> [!question] 2. Discrimination  
> Classify each as image, container, tag, or digest reference, and say whether it can change:  
> (a) `api:stable` (b) `api@sha256:9f…` (c) the thing `docker diff` examines (d) the read-only package that three running copies share

> [!check]- Answer & Why
>
> - (a) **Tag.** It can be repointed.
> - (b) **Digest reference.** The content it names cannot change without the digest changing.
> - (c) **Container.** Its upper layer can change.
> - (d) **Image.** It is read-only, and each copy writes to its own upper layer.

> [!question] 3. Novel transfer  
> A teammate fixes a live bug with `docker exec`, which starts another process inside a running container's namespaces (like your `nsenter`), and edits a source file there. The service is restarted inside that same container and works. Tonight a script removes the container and runs a new one from the same digest. What happens, and what would have to change for the fix to last?

> [!check]- Answer & Why  
> **The bug returns.** The edit caused a copy-up into that container's upper layer, which removal discards. The digest still names the original files. A lasting fix needs a **new image** containing the change, deployed by its new digest. `docker commit` would technically capture it, but leaves no repeatable record of how the image was made.

> [!question] 4. Novel transfer  
> You run a web server with `--network host` and `--memory 256m`. Which parts of your isolation trace change, and which do not?

> [!check]- Answer & Why  
> **Changes:** no private network namespace, so no veth pair and no port publishing (`-p` has nothing to translate and is ignored). The server's listening port is directly on the host.  
> **Unchanged:** the image layers and writable layer, the mount and PID namespaces, and the 256 MiB cgroup limit. Each wall is a separate kernel feature, so removing one does not remove the others.

> [!question] 5. Spiral link: overlayfs and your hand build  
> Containers X and Y come from one image. X deletes `/etc/motd`, a file in an image layer. What happens on disk, what does Y see, and how much image storage was freed?

> [!check]- Answer & Why  
> X's upper directory gets a **whiteout** that hides the lower file from X's merged view. **Y still sees the file**, because the lower layer is shared and unchanged. **Nothing is freed:** hiding a file is not removing it from the layer.

---

### Retention Anchors

**Lean primitives**

- **Image:** read-only layers plus default settings.
- **Container:** image, its own writable layer, run settings, and processes while running.
- **Manifest:** lists the config and layers by digest.
- **Tag:** movable label. **Digest:** content fingerprint.
- **Engine** coordinates, **containerd** manages, **runc** creates and exits.

**Causal edges**

- Image missing locally → pull. Present → the default policy uses it without rechecking.
- Layers → lower directories. New container → new upper directory.
- Image defaults + your flags → runtime `config.json` → kernel isolation → exec.
- runc exits → shim remains as parent.

**Refuted misconceptions**

- ~~`latest` is one fixed, newest image.~~ It is only a default, movable label.
- ~~Writing in a container updates the image.~~ Writes go to that container's upper layer and are discarded when it is removed.
