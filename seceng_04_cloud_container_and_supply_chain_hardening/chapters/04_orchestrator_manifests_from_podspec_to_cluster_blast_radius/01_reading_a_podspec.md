## Reading a PodSpec

### Advance Organizer

So far you have studied containers one machine at a time: processes, kernel namespaces, capabilities, images. Real deployments spread containers across many machines, using software called an **orchestrator**. This unit uses Kubernetes, a widely used open-source orchestrator.

The problem to solve is this: someone hands you a text file, and you must say **what will run, where it will run, and which request creates it**. You need that before you can judge how far an attacker could reach from inside it (often called the **blast radius**).

This unit introduces four ideas:

1. Cluster, node, and pod
2. Declarative manifest
3. Cluster API server
4. Cluster namespace

Three things you already know carry over:

- **YAML and JSON** are two ways to write key-value maps and lists. YAML shows nesting by indentation, and JSON uses braces and brackets.
- **An API request** is a client sending a method, a path, and often a body to a server at an address and port.
- **One process, two views:** a containerized process can be PID 1 inside its container while having a different PID on the host.

Cloud IAM policies and CI workflow files come later in the course. This unit stays with the manifest.

**Assumptions for every example:** Linux machines, an ordinary (not sandboxed) container runtime, and no extra network restrictions configured. All command output is illustrative.

---

> [!question] Entry Prediction  
> A team writes this file and sends it to their orchestrator.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: shop
spec:
  containers:
    - name: app
      image: registry.example.com/shop/web:1.4
      ports:
        - containerPort: 8080
    - name: metrics
      image: registry.example.com/shop/metrics@sha256:7d4e...
      args: ["--scrape", "http://127.0.0.1:8080/metrics"]
```
>
> (The digest is shortened for reading.)
>
> Commit to answers before going on:
>
> 1. How many containers start, and on how many machines?
> 2. Can `metrics` reach `app` at `127.0.0.1`, the "this same network namespace" address?
> 3. Does `namespace: shop` create a kernel namespace?

> [!check]- Answer & Why
>
> 1. **Two containers, on one machine.** Both are entries in one pod, and a pod is never split across machines.
> 2. **Yes.** Containers in one pod share a network namespace.
> 3. **No.** `shop` is a grouping of names in the cluster's records. The kernel has never heard of it.
>
> If you missed any of these, note which one. Each is tested again below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The machines and the unit that runs on them

The team has three computers and does not want to log in to each one to start containers by hand.

| Term | Plain meaning | In the example |
| --- | --- | --- |
| **Cluster** | A set of machines managed together as one system | The team's three computers |
| **Node** | One machine in the cluster (physical or virtual), with its own kernel and container runtime | `node-a` |
| **Pod** | The smallest thing the cluster creates and places: one or more containers that always run together on one node and share some kernel namespaces | `web`, holding `app` and `metrics` |

#### Step 2: The file is a description, not a script

A shell script says *do this, then this*. The file above says *this is what should exist*. That is a **declarative manifest**: a text description of a desired object.

| Lines in the file | Question they answer |
| --- | --- |
| `apiVersion`, `kind` | What type of object is this? |
| `metadata` | What is it called, and in which cluster namespace? |
| `spec` | What should it consist of? For a pod, this part is the **PodSpec** |

Saving or editing the file changes nothing in the cluster. Something has to send it.

#### Step 3: Who receives it

The **cluster API server** is the server that accepts requests to create, read, change, and delete cluster objects, and records them. `kubectl` is a command-line client for it.

```text
$ kubectl create -f web.yaml
pod/web created
```

Underneath, the client sends an ordinary API request. Here the YAML has been rewritten as JSON:

```text
POST /api/v1/namespaces/shop/pods
Authorization: Bearer <credential>
Content-Type: application/json

{
  "apiVersion": "v1",
  "kind": "Pod",
  "metadata": { "name": "web", "namespace": "shop" },
  "spec": {
    "containers": [
      { "name": "app",
        "image": "registry.example.com/shop/web:1.4",
        "ports": [ { "containerPort": 8080 } ] },
      { "name": "metrics",
        "image": "registry.example.com/shop/metrics@sha256:7d4e...",
        "args": ["--scrape", "http://127.0.0.1:8080/metrics"] }
    ]
  }
}
```

The server authenticates the sender, checks that the sender is authorized, checks the fields, and stores the object. The word `created` means **stored**. It does not yet mean running.

#### Step 4: From stored record to processes

Two other programs watch the server's records. A **placement step** (called the scheduler) picks a node for any pod that lacks one. A **node agent** (called the kubelet), running on every node, asks the local container runtime to start the pods assigned to it.

```mermaid
sequenceDiagram
    participant C as Client (kubectl)
    participant A as Cluster API server
    participant P as Placement step
    participant N as Node agent on node-a
    participant R as Container runtime
    C->>A: POST /api/v1/namespaces/shop/pods
    A->>A: Authenticate, authorize, check, store
    A-->>C: 201 Created (no process yet)
    P->>A: Finds pod web with no node
    P->>A: Records node-a for pod web
    N->>A: Finds pod web assigned to node-a
    N->>R: Start this pod
    R->>R: Create shared namespaces, then containers
    N->>A: Report status
```

Once it is running, you can ask where it landed:

```text
$ kubectl get pod web -n shop -o wide
NAME   READY   STATUS    IP           NODE
web    2/2     Running   10.244.1.7   node-a
```

`2/2` means two containers of two are ready. There is **one** IP address, belonging to the pod.

#### Step 5: What the kernel sees

On `node-a` there are only processes. Reading each process's namespace links under `/proc/<pid>/ns` gives:

| Link | Node's PID 1 | `app` (node PID 4210) | `metrics` (node PID 4302) |
| --- | --- | --- | --- |
| `net` | `4026531840` | `4026532210` | `4026532210` |
| `ipc` | `4026531839` | `4026532208` | `4026532208` |
| `uts` | `4026531838` | `4026532207` | `4026532207` |
| `mnt` | `4026531841` | `4026532290` | `4026532293` |
| `pid` | `4026531836` | `4026532291` | `4026532294` |
| `user` | `4026531837` | `4026531837` | `4026531837` |

Read across the rows:

- `net`, `ipc`, and `uts` match between the two containers. These belong to the **pod**.
- `mnt` and `pid` differ. By default, each **container** has its own files and its own process numbering.
- `user` matches the node's. In this default setup, the pod got no user namespace of its own.

(Many runtimes also start a tiny placeholder process that holds the pod's shared namespaces open. You may see it, often named `pause`, in the node's process list.)

The same process has two views:

```text
# Inside the app container
$ grep -E '^(NSpid|CapEff)' /proc/1/status
NSpid:  1
CapEff: 00000000a80425fb

# On node-a
$ sudo grep -E '^(NSpid|CapEff)' /proc/4210/status
NSpid:  4210    1
CapEff: 00000000a80425fb
```

This image runs as UID 0. The manifest never mentions capabilities, yet the process holds some, supplied by the runtime's defaults. **A manifest that is silent about something has not necessarily denied it.**

#### Step 6: The abstract rule

```mermaid
flowchart TB
    subgraph CL["Cluster"]
        subgraph NA["Node node-a: one kernel"]
            subgraph P1["Pod shop/web: shared net, IPC, UTS"]
                C1["app: own mount and PID namespaces"]
                C2["metrics: own mount and PID namespaces"]
            end
            subgraph P2["Pod billing/api: its own net, IPC, UTS"]
                C3["api: own mount and PID namespaces"]
            end
        end
    end
```

Notice that `shop` and `billing` get no box. They appear only as part of each pod's name.

> **Reading rule for a Pod manifest**
>
> - **What runs:** one container for each entry in `spec.containers`, from that entry's image.
> - **Where:** in the cluster namespace named by the manifest (or supplied by the client), on one node chosen for the whole pod.
> - **Which request:** `POST /api/v1/namespaces/<cluster-namespace>/pods`, with the manifest as the body.
> - **Isolation:** kernel namespaces follow pod and container boundaries. A cluster namespace creates none.

#### Worked example: applying the rule

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker
spec:
  containers:
    - name: worker
      image: registry.example.com/jobs/worker:3
      command: ["/bin/worker"]
      args: ["--queue", "email"]
```

The team runs `kubectl create -f worker.yaml -n jobs`.

| Step | Conclusion | Why |
| --- | --- | --- |
| 1. Check `kind` | It asks for a pod | `kind` decides what the rest of the file means |
| 2. Count `containers` | One container | Each list entry is one container |
| 3. Read `image` | Tag `3` | A tag is mutable, so the file does not fix the exact content that runs |
| 4. Read `command`, `args` | Runs `/bin/worker --queue email` | These replace the start program and arguments recorded in the image |
| 5. Find the cluster namespace | `jobs` | The manifest omits it, so the client's `-n` supplies it |
| 6. Find the node | Not known from the file | The placement step chooses it |
| 7. Write the request | `POST /api/v1/namespaces/jobs/pods` | The cluster namespace is part of the path |

If neither the file nor `-n` names a cluster namespace, `kubectl` uses its currently configured one, which is `default` unless someone changed it.

#### Faded example: your turn

> [!question] Complete the reading  
> The team runs `kubectl create -f api.yaml`.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  namespace: billing
spec:
  containers:
    - name: api
      image: registry.example.com/billing/api:2.0
    - name: proxy
      image: registry.example.com/billing/proxy@sha256:41ab...
```
>
> Fill in:
>
> - Containers started: ___
> - Pod IP addresses: ___
> - Nodes used: ___
> - Request method and path: ___
> - Image whose exact content is fixed by the file: ___

> [!check]- Answer & Why
>
> - **Two containers**, because the list has two entries.
> - **One IP address**, because the pod's containers share a network namespace.
> - **One node**, not named in the file, because a pod is placed as a whole.
> - **`POST /api/v1/namespaces/billing/pods`**, because the cluster namespace goes in the path.
> - **Only `proxy`**, because it is referenced by content digest. The tag `2.0` can be pointed at different content later.

---

### First-Principles Mechanism & Misconceptions

#### Why describe instead of command?

Machines fail and containers crash. A stored description gives the cluster something to compare reality against. If `app` exits, the node agent can restart it, because the record still says it should be running (restarting is the default for a pod).

This has limits:

- **Stored is not running.** A mistyped image name can be accepted and stored, then fail when the node tries to download it.
- **Stored is more than written.** The server fills in defaults, so reading the object back shows fields you never typed.
- **A lone pod is not replaced.** If you delete it, or its node is lost, this manifest alone does not bring it back elsewhere.
- **`containerPort` is documentation.** It neither opens nor blocks a port. A process listening on 9999 is reachable on 9999 whether or not the file lists it.
- **Check for `initContainers`.** Entries in this second list run to completion, in order, before the main containers start.

#### Misconception 1: "A pod and a container are the same thing"

> [!question] Predict  
> In pod `web`, someone opens a shell in `metrics` and lists processes. Will the `app` process appear? Will `curl http://127.0.0.1:8080/` reach it?

> [!check]- Answer & Why  
> The process will **not** appear, but the request **will** reach it. The PID namespaces differ, while the network namespace is shared.

**Refute.** If pod and container were one thing, both answers would match. The table in Step 5 shows that some namespace links are shared and others are not.

**Repair.** A pod is a **group** of containers with a shared network identity and a shared placement. Each container keeps its own image, root filesystem, and (by default) process view. One consequence: two containers in a pod cannot both listen on the same address and port. The second one gets an "address already in use" error.

#### Misconception 2: "A cluster namespace isolates workloads like a kernel namespace does"

A **cluster namespace** is a named scope for objects in the API server's records. It lets `shop` and `billing` each have a pod named `web`, and it gives later rules something to attach to. Creating one attaches no network or kernel restriction by itself.

> [!question] Predict  
> `shop/web` and `billing/api` both run on `node-a`. The `billing/api` pod has IP `10.244.1.9` and listens on 8080. What happens when `app` in `shop/web` requests `http://10.244.1.9:8080/`? Do the two pods run on different kernels?

> [!check]- Answer & Why  
> Under this unit's assumption of no extra network restrictions, **the request reaches the service**, because pods can by default contact each other across cluster namespaces. The service may still reject it with its own authentication. Both pods use **the same kernel**.

**Refute.**

```text
$ kubectl exec -n shop web -c app -- curl -s -o /dev/null -w '%{http_code}\n' http://10.244.1.9:8080/
200
$ kubectl exec -n shop web -c app -- uname -r
6.8.0-45-generic
$ kubectl exec -n billing api -c api -- uname -r
6.8.0-45-generic
```

(`kubectl exec` runs a command inside a named container.) There is also no entry for a cluster namespace under `/proc/<pid>/ns`, because it is not a kernel object.

**Repair.** The two pods do have different network, mount, and PID namespaces. That is because they are **different pods**, and it would be equally true if both were in `shop`.

This also rules out a related belief, that a pod is as isolated as a virtual machine. An attacker who exploits a kernel flaw from `shop/web` is attacking the kernel that `billing/api` depends on. A sandboxed or VM-based runtime can change that boundary. Renaming the cluster namespace cannot.

---

### Contrasting Cases

| Case | Containers | Same node? | Same network namespace? | Same kernel? |
| --- | --- | --- | --- | --- |
| A. `app` and `metrics` in pod `shop/web` | 2 | Always | Yes | Yes |
| B. Pods `shop/web` and `shop/cart` | Separate pods | Maybe | No | Only if on the same node |
| C. Pods `shop/web` and `billing/api` | Separate pods | Maybe | No | Only if on the same node |

B and C give identical answers. Changing the cluster namespace changed **no column**.

**Non-example:** this manifest starts nothing.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
```

It is sent as `POST /api/v1/namespaces` and creates one record. No process, no node, and no kernel namespace results. It must exist before a pod can be created in `shop`, or the pod request is refused as "not found".

**A probe that can fail.** To test the claim "these two containers are in the same pod-level network", run `readlink /proc/1/ns/net` in each. The claim is false if the values differ. Matching cluster namespace names would prove nothing.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Starting from a saved YAML file, list the events that lead to a running process. At which point does the client's `created` message appear?

> [!check]- Answer & Why
>
> 1. A client sends the manifest to the API server.
> 2. The server authenticates, authorizes, checks, and stores it. **`created` appears here.**
> 3. The placement step assigns a node.
> 4. That node's agent asks the container runtime to start the pod.
> 5. The runtime sets up the namespaces and starts the container processes.
>
> `created` comes before any process exists, so it cannot serve as evidence that the workload runs.

> [!question] 2. Discrimination  
> A colleague says: "I put the untrusted job in its own cluster namespace, so even if it gets a kernel exploit, billing is safe." Assess this using precondition, action, and gain.

> [!check]- Answer & Why  
> The claim is false as stated.
>
> - **Precondition:** the attacker runs code in the job's container, and the job shares a node with a billing pod. There is also a kernel flaw reachable from that container.
> - **Action:** exploit the flaw.
> - **Gain:** control of the node's kernel, and with it the billing processes on that node.
>
> The cluster namespace appears in none of these preconditions, so it cuts nothing. Cuts would have to act on a real precondition, such as running the job on a separate node or under a sandboxed runtime, or removing the reachable flaw.

> [!question] 3. Novel transfer  
> A client whose configured cluster namespace is `default` runs `kubectl create -f bundle.yaml`. State what will run, where, and which requests are sent. Point out anything that might surprise the author.
>
> 
>
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: reports
---
apiVersion: v1
kind: Pod
metadata:
  name: nightly
spec:
  containers:
    - name: render
      image: registry.example.com/reports/render:stable
    - name: fetch
      image: registry.example.com/reports/fetch:2
      ports:
        - containerPort: 9000
```
>
> (`---` separates two manifests in one file.)

> [!check]- Answer & Why  
> **Requests, in file order:**
>
> 1. `POST /api/v1/namespaces`
> 2. `POST /api/v1/namespaces/default/pods`
>
> **What runs:** two containers, `render` and `fetch`, in one pod with one IP, on one node that the file does not name.
>
> **Surprises:**
>
> - The pod lands in **`default`**, not `reports`. Declaring a namespace earlier in the file does not move later objects into it. The pod needs `metadata.namespace: reports`.
> - Both images use tags, so their content is not fixed.
> - `containerPort: 9000` does not restrict `fetch` to that port.

> [!question] 4. Spiral link: one process, two views  
> Inside `render`, its main process is PID 1. On the node it is PID 5120. A shell in `fetch` runs `ps` and sees no renderer. Explain all three observations. Has the renderer crashed?

> [!check]- Answer & Why  
> PID 1 and PID 5120 are **one process** seen from two PID namespaces: the node can see into the container's numbering, but not the reverse. `fetch` has its own PID namespace by default, so it cannot see the renderer even though both are in one pod. Its `ps` output is therefore **no evidence of a crash**. Check the pod's status through the API server, or inspect from the node.

---

### Retention Anchors

**Primitives**

- **Cluster:** machines managed as one system. **Node:** one machine with one kernel.
- **Pod:** containers placed together that share network, IPC, and hostname namespaces.
- **Manifest:** a description of what should exist.
- **API server:** receives and records requests about cluster objects.
- **Cluster namespace:** a scope for object names, not a kernel object.

**Causal chain**

File → API request → stored object → node assigned → node agent → container runtime → processes

**Refuted beliefs**

- "Pod equals container." A pod can hold several, with some views shared and others separate.
- "A cluster namespace is a sandbox." It adds no kernel boundary.
- "`created` means running." It means stored.
- "Unlisted means blocked." Manifest silence leaves defaults in place.

**Reading habit:** ask *kind, containers, images, cluster namespace, node, request*, in that order.
