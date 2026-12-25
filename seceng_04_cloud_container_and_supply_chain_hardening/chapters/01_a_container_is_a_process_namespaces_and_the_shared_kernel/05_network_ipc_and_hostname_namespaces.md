## Network, IPC, and Hostname Namespaces

### Advance Organizer

You have seen that a container is an ordinary host process, and that namespaces can give it its own view of process IDs and mounts. This unit adds three more views. The next unit covers user namespaces.

The problem: a single line in a deployment file can remove one of these views. You need to predict what an attacker who controls the process (a **foothold**) then gains.

**Two refreshers**

- **Addresses, ports, and requests:** an IP address picks a network destination, a port picks a listening program there, and that server should authenticate and authorize each API request.
- **Namespace identifiers:** two processes share a namespace of a given type when their `/proc/<pid>/ns/<type>` links show the same bracketed number.

**Words used below**

| Term | Plain meaning |
| --- | --- |
| Kubernetes | Software that runs containers across a group of machines |
| Node | One of those machines (the host) |
| Pod | A group of containers placed together on one node |
| PodSpec | The YAML that describes a pod |
| Socket | A program's endpoint for communication |
| Listen | Wait on a socket for incoming connections |
| Network interface | A network "plug", real or virtual, that can hold IP addresses |
| Loopback (`lo`, `127.0.0.1`, `localhost`) | An interface that leads back into the same network view |
| Hostname | The name the system reports for itself |

---

> [!question] Entry Prediction  
> A node runs an admin API that listens on `127.0.0.1:9000` and asks for no credential. An attacker controls the `web` process in this pod:
>
> 
>
```yaml
spec:
  hostNetwork: true
  containers:
  - name: web
    image: shop/web:1.4
    securityContext:
      runAsUser: 1000
```
>
> 1. Can the attacker send a request to the admin API?
> 2. Does running as UID 1000, not root, stop it?
> 3. What changes if `hostNetwork` is `false`?

> [!check]- Answer & Why
>
> 1. **Yes.** `hostNetwork: true` puts the pod in the node's network namespace, so its `127.0.0.1` is the node's `127.0.0.1`.
> 2. **No.** Connecting to a TCP port does not depend on being root, and this server does not check who is calling.
> 3. The pod gets its own loopback. `127.0.0.1:9000` then means port 9000 *inside the pod*, where the admin API is not listening.

---

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: Which views does this process share?

The container runtime reports that the `web` process has host PID 4817. On the node, you compare it with host PID 1. The numbers are illustrative.

```text
$ sudo readlink /proc/1/ns/{net,ipc,uts}
net:[4026531840]
ipc:[4026531839]
uts:[4026531838]

$ sudo readlink /proc/4817/ns/{net,ipc,uts}
net:[4026531840]
ipc:[4026532290]
uts:[4026531838]
```

**Step 1: compare like with like.** Compare `net` with `net`, and so on, because each type is separated independently.

**Step 2: read the matches.** `net` and `uts` match, so both are shared with the node. `ipc` differs, so it is private.

**Step 3: confirm what sharing exposes.** Run this inside the container:

```text
$ ss -ltn        # list listening TCP sockets
State   Local Address:Port
LISTEN  127.0.0.1:9000      <- the node's admin API
LISTEN  0.0.0.0:8080        <- the web server itself
```

The admin API appears because `ss` reports the sockets of the *reader's* network namespace, and that is the node's.

**Step 4: chain the preconditions.** Foothold in `web` → shared network namespace → service on node loopback → no authentication → attacker can use the admin API. Removing any link that the path depends on breaks it.

`127.0.0.1:9000` means "loopback only". `0.0.0.0:8080` means "every IPv4 address in this network namespace".

#### The picture: a pod with a private network

```mermaid
flowchart LR
  subgraph POD["Pod network namespace"]
    WEB["web process<br/>listens on 0.0.0.0:8080"]
    PLO["pod lo<br/>127.0.0.1"]
    PETH["pod eth0<br/>10.244.1.7"]
    WEB --- PLO
    WEB --- PETH
  end
  subgraph NODE["Node network namespace"]
    BR["virtual switch<br/>10.244.1.1"]
    NETH["node eth0<br/>10.0.3.15"]
    NLO["node lo<br/>127.0.0.1"]
    ADM["admin API<br/>listens on 127.0.0.1:9000"]
    NLO --- ADM
    BR ---|"forwarding"| NETH
  end
  PETH ---|"virtual cable (veth pair)"| BR
  NETH --- OUT["other machines"]
```

The pod has a way out through a **veth pair**, a virtual cable with one end in each namespace. No line runs from the pod's loopback to the node's loopback.

#### The abstraction

| Namespace | What each one has its own copy of | If shared with the node, the process can... |
| --- | --- | --- |
| **Network** (`net`) | Interfaces, IP addresses, routes, firewall rules, port numbers | **Reach** node loopback services, **read** the node's listening sockets, claim free ports (low-numbered ports need extra privilege) |
| **IPC** (inter-process communication, `ipc`) | Certain shared memory blocks, message queues, and counters used for coordination (semaphores) | **List** the node's objects, and read or change those whose permissions allow it |
| **Hostname** (`uts`, a historical name) | Hostname and a related legacy domain name | **Read** the node's name, and **rename** the node only if it also holds extra administrative privilege |

The general rule: a name is looked up inside the caller's own namespace of the matching type.

$$
\text{result} = \text{lookup}(\text{name},\; ns_T(p)), \qquad T \in \{\text{net}, \text{ipc}, \text{uts}\}
$$

Here $p$ is the process and $ns_T(p)$ is its namespace of type $T$. The name can be an address and port, an IPC object's key, or a request for "my hostname".

---

### First-Principles Mechanism & Misconceptions

#### Why the rule holds

The kernel is still one kernel, but it keeps **separate tables** for each namespace and picks the table based on who is asking.

- **Network:** each socket belongs to one network namespace. A packet for `127.0.0.1` goes to that namespace's loopback and never leaves it. This is also why two private pods can both listen on port 8080.
- **IPC:** programs find an IPC object by a number called a **key**. The same key in two IPC namespaces refers to two unrelated objects.
- **Hostname:** each UTS namespace stores its own name string. Changing a private one leaves the node's name alone.

Containers **in the same pod** share these three views by default. So one container can reach another in that pod through `localhost`.

#### Boundary conditions

**Sharing changes what can be found, not every permission.** A server can still reject an unauthenticated request. IPC objects still have owner, group, and other permissions. Renaming the host still needs extra privilege, covered later in this chapter.

**Hostname in Kubernetes.** A PodSpec has no `hostUTS` field. On common runtimes, `hostNetwork: true` also gives the pod the node's UTS namespace. Check the `uts` link to confirm it.

**Not all local communication follows the namespace you might expect.** A **Unix socket** connects processes on one kernel without an IP address.

| Mechanism | What controls who can find it |
| --- | --- |
| Unix socket with a file path | The mount table |
| **Abstract** Unix socket (a name with no file, shown with `@`) | The **network** namespace |
| Shared memory files under `/dev/shm` | The mount table |

Two consequences follow:

- Common runtimes also bind-mount the node's `/dev/shm` into a container when you request host IPC. One setting therefore opens two mechanisms.
- A real flaw in the containerd runtime (public vulnerability ID CVE-2020-15257) exposed a control interface on an abstract socket. A container using host networking and running as UID 0 could reach it. It was fixed in versions 1.3.9 and 1.4.3.

#### Misconception 1: "A private network namespace means no network access"

> [!question] Predict  
> A pod has `hostNetwork: false` and ordinary cluster networking. Can its process contact another machine?

> [!check]- Answer & Why  
> **Usually yes.**
>
> **Refute:** "private" means the pod has its *own* interfaces and routes. It does not mean they are empty. The runtime and cluster networking connect the virtual cable and set up forwarding.
>
> **Repair:** a private namespace decides *which network setup applies*. Routes and filtering rules decide *where traffic can go*. A private pod may still reach other pods, the internet, and the node's non-loopback addresses.
>
> In many clouds it may also reach a **metadata service** (often `169.254.169.254`) that hands out bearer credentials for the node. Whether it can depends on cloud settings and filtering, so test it.

#### Misconception 2: "`localhost` inside a container means the host machine"

> [!question] Predict  
> A database listens on the node at `127.0.0.1:5432`. An app in a private pod connects to `localhost:5432`. What answers?

> [!check]- Answer & Why  
> **Not the node's database.** Either another program in the same pod answers on port 5432, or the connection is refused.
>
> **Refute:** `localhost` is looked up in the caller's network namespace.
>
> **Repair:** read `localhost` as "this network namespace". It is the node only when the container shares the node's network.

#### Worked Example 2: Harden and verify

**Step 1: remove the sharing the app does not need.** The web server only has to serve its own port.

```yaml
spec:
  hostNetwork: false   # own loopback, ports, and hostname
  hostIPC: false       # own IPC objects
  containers:
  - name: web
    image: shop/web:1.4
    securityContext:
      runAsUser: 1000
      runAsNonRoot: true   # refuse to start as UID 0
```

Both `false` values are the defaults. Writing them records your intent for reviewers.

**Step 2: protect the server too.** Require authentication and authorization on the admin API. The pod may still reach the node by other addresses if the server's listening address ever changes.

**Step 3: state the invariant.** "`web` has its own network namespace and cannot get an accepted unauthenticated request into the node's admin API."

**Step 4: probe it, with checks that can fail.**

| Run where | Probe | Passing result | Why it is needed |
| --- | --- | --- | --- |
| Node | `curl http://127.0.0.1:9000/status` | Server responds | Proves the service is running, so later failures mean something |
| Node | `sudo readlink /proc/1/ns/net /proc/<pid>/ns/net` | Numbers differ | Tests the separation itself |
| `web` | `curl -m 2 http://10.0.3.15:9000/status` | No connection, or request rejected | Tests the node's non-loopback address |
| `web` | `curl -m 2 http://10.244.1.1:9000/status` | No connection, or request rejected | Tests the virtual switch address |

A refused `127.0.0.1:9000` from inside `web` would only show that nothing in the *pod* listens there. It says little about the node.

#### Faded Example: host IPC

A pod has `hostIPC: true` and `runAsUser: 2000`. On the node:

```text
$ ipcs -m          # list shared memory blocks
key         owner   perms   bytes
0x0000a1b2  1000    666     1048576
0x0000c3d4  root    600     4096
```

**Step 1 (done):** `hostIPC: true` means the pod looks up IPC objects in the node's table, so it can list both blocks.

**Step 2 (done):** listing a block is different from opening it. The kernel checks the block's permissions.

> [!question] Complete steps 3 and 4  
> 3. Which block can UID 2000 read and change, and why?  
> 4. Give the configuration change and one probe that could fail.

> [!check]- Answer & Why  
> 3. **`0x0000a1b2`.** UID 2000 is not the owner, but `666` grants read and write to "other" users. The `600` block grants access only to its owner, root.  
> 4. Set `hostIPC: false`. Compare the `ipc` link of the container process with the node's PID 1: they must differ. Also run `ipcs -m` inside the new container: the node's key `0x0000a1b2` should be absent.
>
> **Why both fixes matter in practice:** tightening `666` protects that one block. Removing host IPC also protects other node objects, including ones created later with loose permissions.

---

### Contrasting Cases

| Case | Setting | `localhost` means | Main consequence |
| --- | --- | --- | --- |
| A. Ordinary private pod | `hostNetwork: false` | The pod | Separate loopback, but traffic can still leave |
| B. Host-network pod | `hostNetwork: true` | The node | Node loopback services become reachable |
| C. Isolated test container | `docker run --network none` | The container | Only loopback is provided, so there is no IP route out |
| D. Host hostname only | `docker run --uts host` | The container | Node name is readable; network is still private |
| E. Host IPC only | `hostIPC: true` | The pod | Node IPC objects are visible; network is still private |

**A versus C** separates "private" from "disconnected". **B versus D** shows that each namespace type is an independent choice in the runtime, even though Kubernetes commonly couples hostname to host networking.

**Non-example: the path does not use these three namespaces.** A container has a private network, but the runtime's control socket file (such as `/var/run/docker.sock`) is bind-mounted into it.

```yaml
volumes:
- name: runtime-sock
  hostPath:              # bind-mount a node path into the pod
    path: /var/run/docker.sock
```

If a container mounts this volume and has permission to open the socket, it can instruct that runtime, including to start containers with broad access to the node. The network namespace does not block this, because the socket is found through a **file path**. Remove the mount.

---

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Two processes on one node both connect to `127.0.0.1:8080` and reach different programs. Explain how, and name the check that would confirm your explanation.

> [!check]- Answer & Why  
> They are in different network namespaces. The kernel resolves the loopback address and port using the caller's namespace, so each has its own loopback and its own set of port numbers. Confirm by comparing their `/proc/<pid>/ns/net` links: the numbers should differ.

> [!question] 2. Discrimination  
> Compared with the node's PID 1, a container process has a **different** `net` number, the **same** `ipc` number, and a **different** `uts` number. Which of these can it do through namespace sharing?
>
> (a) Connect to the node's `127.0.0.1`  
> (b) List the node's System V shared memory (the kind `ipcs -m` shows)  
> (c) Rename the node

> [!check]- Answer & Why  
> **Only (b).** Matching `ipc` numbers mean a shared IPC object table. (a) fails because loopback is private. (c) fails because changing the hostname in a private UTS namespace affects only that namespace. Opening a listed block still depends on its permissions.

> [!question] 3. Novel transfer  
> A CI (continuous integration) workflow is a file that tells a build system what to run automatically. This one runs on a **self-hosted runner**, meaning a build machine you operate yourself.
>
> 
>
```yaml
on: pull_request          # runs when someone proposes a code change
jobs:
  test:
    runs-on: self-hosted
    steps:
    - uses: actions/checkout@v4
    - run: docker run --rm --network host --uts host -v "$PWD:/src" ci/tests:1.2 /src/run-tests.sh
```
>
> A helper on the runner listens on `127.0.0.1:7000` and returns a deployment bearer credential to any caller. The tests only need to download public packages.
>
> Trace the attack path, rewrite the command, and give a probe that can fail.

> [!check]- Answer & Why  
> **Path:** a proposed change edits `run-tests.sh` → the runner executes it (assuming the project lets that change run) → host networking makes the runner's loopback reachable → the helper asks for no authentication → the script receives the deployment credential and can send it elsewhere.
>
> **Hardened command:**
>
> 
>
```bash
docker run --rm -v "$PWD:/src:ro" ci/tests:1.2 /src/run-tests.sh
```
>
> Dropping `--network host` keeps outbound downloads on the default private network while separating loopback. Dropping `--uts host` hides the runner's name. The `:ro` makes the source mount read-only, which is extra least privilege if the tests do not write there.
>
> **Probe** (run from a shell in the runner's own network namespace):
>
> 
>
```bash
host_ns=$(readlink /proc/self/ns/net)
box_ns=$(docker run --rm ci/tests:1.2 readlink /proc/self/ns/net) &&
  test "$host_ns'' != ''$box_ns"
```
>
> It fails if the container cannot run or shares the network. It tests the runtime setup, so also review the workflow line for `--network host`.
>
> **Remaining work:** require authentication on the helper, and test that the container cannot reach it through the runner's other addresses. Better still, do not run proposed code on a machine that holds deployment credentials. A change to the workflow or test code must not be trusted merely because it runs in a container.

> [!question] 4. Spiral link: addresses, ports, and API requests  
> The admin API now listens on `0.0.0.0:9000` and requires a bearer credential. A private pod has a route to the node at `10.0.3.15`, with no filtering. What happens when it sends a request without a credential, and with a stolen valid one?

> [!check]- Answer & Why  
> The connection reaches the server in both cases, because `0.0.0.0` includes `10.0.3.15`. Without a credential, a correctly built server rejects the request. With a stolen valid bearer credential, the server accepts whatever that credential is authorized to do, because possession is what a bearer credential proves. You need network filtering, narrow authorization, and protection of the credential. A private network namespace provides none of those by itself.

---

### Retention Anchors

**Primitives**

- `net`: interfaces, addresses, routes, ports, loopback, abstract Unix sockets.
- `ipc`: System V shared memory, semaphores, and message queues, plus POSIX message queues (another standard style of queue).
- `uts`: hostname.

**Causal edges**

- Shared `net` → node loopback reachable → any weakly protected local service is exposed.
- Shared `ipc` → node objects visible → permissions decide access.
- Shared `uts` → node name readable → rename only with extra privilege.
- File-path sockets and `/dev/shm` → controlled by mounts, so inspect those separately.

**Refuted**

- "Private network means no network." It means a separate network setup.
- "`localhost` is the host." It is the current network namespace.

**Review habit:** inspect the manifest, compare the namespace links, then send a request that should fail and confirm that it does.
