## Pods, Deployments, and Labels

### Advance Organizer

**Where you are.** You have built a container from Linux parts: namespaces (scoped views), cgroups (resource control) and layered filesystems. You also know that Kubernetes stores a *desired state* and keeps working to make reality match it. This unit covers the objects you actually write to express that state.

**Two refreshers.**

- *Control plane and node components (ch03.it02):* the API server records what you ask for in etcd, controllers compare it with reality, the scheduler picks a machine (a *node*), and that node's kubelet starts the containers.
- *YAML (ch00.it11):* indentation shows what belongs inside what, and `-` starts a list item.

**The problem solved.** A container you start by hand stays dead if it is removed. Some containers also need to work side by side, sharing a network and files. Kubernetes answers these with three ideas:

| Idea | Question it answers |
| --- | --- |
| **Pod** | Which containers live together, and what do they share? |
| **Deployment** (with its **ReplicaSet**) | How many copies should exist, built from what recipe? |
| **Labels and selectors** | Which Pods count toward that number? |

**Words used throughout.** An **object** is a record the API server stores. A **manifest** is a YAML file describing an object. **`kubectl`** is the command-line program that sends your requests to the API server. The examples assume `kubectl` is connected to a practice cluster in your lab VM. Without one, you can follow every trace on paper. Names, addresses and ages in the outputs are illustrative, and yours will differ.

> [!question] Entry Prediction  
> You ask Kubernetes to keep 3 copies of a web server running.
>
> 1. You delete one copy. Does the same one come back, does a different one appear, or do you stay at 2?
> 2. Next you change the identifying tag on one running copy, without stopping it. How many copies are running a few seconds later?
>
> Write both answers down before opening the block.

> [!check]- Answer & Why
>
> 1. A **different** one appears, with a new name and normally a new IP address. Kubernetes maintains a *count* of copies built from a recipe. It does not preserve individual copies.
> 2. **Four.** The retagged copy keeps running but no longer counts, so a replacement is created to bring the counted total back to 3.
>
> If you missed either, watch for *what is being counted* in the sections below.

---

### Concrete-to-Abstract Model

#### Grounded case: two containers that must cooperate

One program writes a web page every 5 seconds. A second program serves that page. They come from different images, but they need to share files.

```yaml
# duo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: duo
spec:
  volumes:
    - name: shared
      emptyDir: {}          # {} means "an empty map": no extra settings
  containers:
    - name: web
      image: nginx:1.28-alpine
      volumeMounts:
        - name: shared
          mountPath: /usr/share/nginx/html
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date > /data/index.html; sleep 5; done"]
      volumeMounts:
        - name: shared
          mountPath: /data
```

An **`emptyDir`** is a directory that starts empty when the Pod is set up on a node and is destroyed when the Pod is removed. Here both containers mount it, each at its own path.

```bash
kubectl apply -f duo.yaml                                   # send the manifest
kubectl get pods
# NAME   READY   STATUS    RESTARTS   AGE
# duo    2/2     Running   0          20s
kubectl exec duo -c writer -- wget -qO- http://127.0.0.1:80   # run a command inside "writer"
# Thu Dec 24 08:15:02 UTC 2026
```

Read the last command carefully. `writer` asked **its own loopback address** for a web page and got an answer from `web`. That can only happen if both containers are in the **same network namespace**.

#### What is shared, and what is not

A **Pod** is a group of one or more containers that are placed on the same node, started as a unit and removed as a unit.

| Thing | Shared inside one Pod? | Consequence |
| --- | --- | --- |
| Network namespace | **Yes** | Same IP address, same loopback, one set of port numbers |
| Hostname (UTS namespace) | **Yes** | Both see the same hostname |
| A declared volume | **Only by containers that mount it** | Files pass between them |
| Root filesystem | No | Each keeps its own image's files |
| Process list (PID namespace) | No, by default | Each sees only its own processes |

You built a network namespace and wired it with a veth pair in ch01.it06. A Pod applies the same primitive with a twist: **several containers join one namespace**. The runtime typically creates that namespace first, held open by a tiny placeholder process (often called the *pause* container). Your containers then join it. This whole shared setup is called the Pod's **sandbox**.

```mermaid
flowchart TB
  subgraph NODE["One node, one Linux kernel"]
    subgraph POD["Pod duo"]
      NET["Shared network namespace<br/>one loopback, one IP address"]
      subgraph WEB["Container web"]
        W["own root filesystem<br/>own process list"]
      end
      subgraph WR["Container writer"]
        R["own root filesystem<br/>own process list"]
      end
      VOL[("emptyDir: shared")]
      WEB --- NET
      WR --- NET
      WR -->|"writes at /data"| VOL
      VOL -->|"read at /usr/share/nginx/html"| WEB
    end
  end
```

**Invariant 1:** containers in a Pod share the network and whatever volumes they both mount. Otherwise they remain separate containers.

(Deleting `duo` takes about 30 seconds. The `writer` shell is PID 1 with no SIGTERM handler, so it ignores the signal until Kubernetes sends SIGKILL after the grace period.)

#### From one Pod to "always three"

`duo` is a **bare Pod**: you created it directly. If you delete it, nothing brings it back, because no controller has been told that it *should* exist in some quantity.

A **Deployment** supplies that instruction:

```yaml
# web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:                      # spec of the DEPLOYMENT
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:                # recipe for each Pod
    metadata:
      labels:
        app: web
    spec:                  # spec of the POD
      containers:
        - name: nginx
          image: nginx:1.28-alpine
```

| Field | Meaning | Why it is needed |
| --- | --- | --- |
| `apiVersion`, `kind` | Which type of object this is | The API server must know how to validate it |
| `metadata.name` | The Deployment's name | How you refer to it later |
| `replicas` | How many Pods you want | The target number in the control loop |
| `selector` | Which labels identify Pods that count | The loop must know what to count |
| `template` | A Pod without a fixed name | The loop must know what to create |

A **label** is a key–value tag on an object, such as `app: web`. A **selector** is a query over labels. With `matchLabels`, a Pod matches if it has **every** listed pair. Extra labels do no harm.

The template's labels must satisfy the selector. Otherwise the Deployment would create Pods it could not count, so the API server rejects the manifest.

#### The chain of ownership

A Deployment does not create Pods directly. It creates a **ReplicaSet**, an object with one job: keep a given number of matching Pods in existence.

```mermaid
flowchart TB
  D["Deployment web<br/>replicas 3 + Pod template"]
  RS["ReplicaSet web-7c9d5b8f6d<br/>selects app=web AND pod-template-hash=7c9d5b8f6d"]
  P1["Pod ...-4kq2x"]
  P2["Pod ...-m8tzp"]
  P3["Pod ...-w5hdn"]
  D -->|"Deployment controller creates and sizes"| RS
  RS -->|"ReplicaSet controller keeps count = 3"| P1
  RS --> P2
  RS --> P3
```

The **`pod-template-hash`** is a short fingerprint of the Pod template. Kubernetes adds it as an extra label automatically. It keeps Pods from different versions of your recipe apart:

- Change `replicas`: the same ReplicaSet gets a new target number.
- Change the template (for example, the image): a **new** ReplicaSet with a new hash is created, and Pods are gradually moved to it.

The ReplicaSet controller is the loop you wrote in ch03.it01. In simplified form:

```python
def reconcile(desired, selector, pods):
    matching = [
        p for p in pods
        if not p["terminating"]
        and all(p["labels"].get(k) == v for k, v in selector.items())
    ]
    diff = desired - len(matching)
    if diff > 0:
        create_pods_from_template(diff)
    elif diff < 0:
        delete_pods(matching, count=-diff)
```

The real controller also records an **owner** on each Pod it controls, and it will not take a Pod that another controller owns.

**Invariant 2:** the ReplicaSet acts on **how many Pods match right now**. It has no memory of which particular Pods used to exist.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: delete, then relabel

**Step 1: create and inspect.**

```bash
kubectl apply -f web.yaml
kubectl get pods --show-labels
# NAME                   READY   STATUS    RESTARTS   AGE   LABELS
# web-7c9d5b8f6d-4kq2x   1/1     Running   0          5m    app=web,pod-template-hash=7c9d5b8f6d
# web-7c9d5b8f6d-m8tzp   1/1     Running   0          5m    app=web,pod-template-hash=7c9d5b8f6d
# web-7c9d5b8f6d-w5hdn   1/1     Running   0          5m    app=web,pod-template-hash=7c9d5b8f6d
kubectl get pods -o wide      # extra columns; trimmed here to name and IP
# web-7c9d5b8f6d-4kq2x   10.244.0.5
# web-7c9d5b8f6d-m8tzp   10.244.0.6
# web-7c9d5b8f6d-w5hdn   10.244.0.7
```

*Reasoning:* a Pod name reads as Deployment name, template hash, then a random suffix.

**Step 2: delete one Pod.**

```bash
kubectl delete pod web-7c9d5b8f6d-4kq2x --wait=false   # return immediately
kubectl get pods
# web-7c9d5b8f6d-4kq2x   1/1   Terminating         0   5m
# web-7c9d5b8f6d-m8tzp   1/1   Running             0   5m
# web-7c9d5b8f6d-w5hdn   1/1   Running             0   5m
# web-7c9d5b8f6d-r9cvl   0/1   ContainerCreating   0   1s
```

*Reasoning, link by link:*

1. The API server marks `4kq2x` for deletion, and its kubelet begins stopping it.
2. The ReplicaSet no longer counts a terminating Pod, so it sees 2 where it wants 3.
3. It creates **one new Pod object** from the template. It does not wait for the old one to finish exiting.
4. The scheduler picks a node, and that kubelet builds a **new sandbox**. `-o wide` would now show a new address such as `10.244.0.9`.

`ContainerCreating` means the node is still setting the Pod up. The `Terminating` line may vanish before you see it.

**Step 3: relabel a Pod.**

```bash
kubectl label pod web-7c9d5b8f6d-m8tzp app=debug --overwrite
kubectl get pods -L app       # -L adds a column showing the "app" label
# NAME                   READY   STATUS    RESTARTS   AGE   APP
# web-7c9d5b8f6d-m8tzp   1/1     Running   0          7m    debug
# web-7c9d5b8f6d-w5hdn   1/1     Running   0          7m    web
# web-7c9d5b8f6d-r9cvl   1/1     Running   0          2m    web
# web-7c9d5b8f6d-z6bns   1/1     Running   0          4s    web
kubectl get rs                # rs = ReplicaSet
# NAME             DESIRED   CURRENT   READY   AGE
# web-7c9d5b8f6d   3         3         3       7m
```

*Reasoning:* `m8tzp` no longer matches, so the ReplicaSet **releases** it (removes itself as owner). It now counts 2 and creates `z6bns`. Nothing told `m8tzp` to stop, so it keeps running with no controller.

This is a practical debugging move. You pull a misbehaving Pod out of the set, a healthy replacement takes its place, and you inspect the original. Delete it yourself afterwards.

#### Faded step 1: complete the manifest

> [!question] Fill the three blanks  
> Run 2 copies of an API, selected by **both** `app: api` and `tier: backend`.
>
> 
>
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    ______          # blank A
  template:
    metadata:
      ______        # blank B
    spec:
      ______        # blank C: one container "api", image registry.example.com/shop/api:1.4.0
```

> [!check]- Answer & Why
>
> 
>
```yaml
  selector:
    matchLabels:
      app: api
      tier: backend
  template:
    metadata:
      labels:
        app: api
        tier: backend
    spec:
      containers:
        - name: api
          image: registry.example.com/shop/api:1.4.0
```
>
> **Why:** the selector says what to count, and the template's labels make each new Pod countable. `containers` is a list even with one entry, because a Pod can hold several.

#### Faded step 2: put the label back

> [!question] Predict before running  
> In the worked example you now have `m8tzp` (`app=debug`) and three managed Pods. You run:
>
> 
>
```bash
kubectl label pod web-7c9d5b8f6d-m8tzp app=web --overwrite
```
>
> What happens to ownership, and how many Pods remain?

> [!check]- Answer & Why  
> `m8tzp` matches again (it never lost its `pod-template-hash`) and has no owner, so the ReplicaSet **adopts** it. It now counts 4 where it wants 3, so it deletes one. **Three remain.**
>
> The victim need not be `m8tzp`. The controller ranks candidates, and with all of them healthy it often removes a newer one such as `z6bns`. Do not rely on a specific choice.

#### Misconception repair 1: "A Pod is just another name for a container"

**Why it is tempting:** most Pods hold exactly one container, so the two look alike.

**What breaks it:** `duo` shows `2/2`, meaning two of two containers are ready. They share a network but not a root filesystem:

```bash
kubectl exec duo -c web -- ls /data
# ls: /data: No such file or directory
```

`/data` exists only in `writer`. A Pod is the **wrapper** that gives containers a shared network, optional shared volumes and a common fate on one node.

A helper container beside the main one is often called a **sidecar**. Put containers in one Pod only when they must live and be placed together. A web server and its database normally belong in separate Pods, so that each can be replaced or multiplied on its own.

#### Misconception repair 2: "A deleted Pod comes back with the same identity and IP"

**Why it is tempting:** the replacement has a similar name, and a crashed *container* really does restart in place.

The distinction is between a container restart and a Pod replacement:

|  | Container crashes inside a Pod | Pod is deleted (Deployment-managed) |
| --- | --- | --- |
| Who acts | kubelet on that node | ReplicaSet controller |
| Pod name and object UID | Same | **New** |
| IP address | Same (sandbox survives) | **Newly assigned** |
| `emptyDir` contents | Kept | **Lost** |
| Files written in the container's own filesystem | Lost | Lost |
| `RESTARTS` column | Goes up | New Pod starts at 0 |

An **object UID** is a unique ID the API server gives each object. It is unrelated to the Linux user IDs you studied.

An old address could by chance be handed out again. The rule is that you **must not depend** on getting it.

#### Where this model stops applying

- **Self-healing needs a controller.** A bare or released Pod that is deleted stays deleted.
- **The ReplicaSet counts Pods, not correct answers.** A Pod whose container keeps crashing still counts. The kubelet restarts the container, and no replacement Pod is made. A program that is running but returning wrong results also still counts.
- **A failed node is not replaced instantly.** When a node stops responding, Kubernetes waits several minutes by default before replacing its Pods.
- **Stable names are not offered here.** Deployments treat Pods as interchangeable. Software that needs a fixed identity uses a different kind of controller.
- **A Deployment's selector cannot be edited** after creation (in `apps/v1`). Choose it deliberately.
- **Avoid overlapping selectors** between controllers. It makes it confusing to tell which one is responsible for a Pod.

---

### Exit Check (Production & Transfer)

Close the sections above and attempt all three on your own.

> [!question] 1. Write it from blank  
> Write a Deployment named `report` with 4 replicas, selected by **both** `app: report` and `env: prod`. Each Pod has:
>
> - `server`: image `nginx:1.28-alpine`, serving files from `/usr/share/nginx/html`
> - `generator`: image `busybox:1.36`, writing the date to `/out/index.html` every 10 seconds
>
> The two containers must share that file. If you have a cluster, apply your file and confirm that every Pod shows `2/2`.

> [!check]- Answer & Why
>
> 
>
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report
spec:
  replicas: 4
  selector:
    matchLabels:
      app: report
      env: prod
  template:
    metadata:
      labels:
        app: report
        env: prod
    spec:
      volumes:
        - name: pages
          emptyDir: {}
      containers:
        - name: server
          image: nginx:1.28-alpine
          volumeMounts:
            - name: pages
              mountPath: /usr/share/nginx/html
        - name: generator
          image: busybox:1.36
          command: ["sh", "-c", "while true; do date > /out/index.html; sleep 10; done"]
          volumeMounts:
            - name: pages
              mountPath: /out
```
>
> **Check yourself:**
>
> - `apiVersion` is `apps/v1`, not `v1`.
> - Template labels include both selected pairs.
> - `volumes` sits in the **Pod** spec, level with `containers`.
> - Each `volumeMounts` name matches the volume name.
> - Four Pods means four separate `emptyDir` directories. Files are shared within a Pod, never between these Pods.

> [!question] 2. Predict a sequence  
> Starting with your 4 healthy `report` Pods, give the total number of Pods and what changed after each step. The steps are cumulative.
>
> 1. Delete one Pod.
> 2. Change one Pod's label to `env=staging`.
> 3. In a *different*, still-managed Pod, the `server` process crashes.
> 4. Delete the Deployment.

> [!check]- Answer & Why
>
> 1. **4.** A replacement with a new name appears, because the matching count fell to 3.
> 2. **5.** The relabelled Pod fails the two-part selector. It is released and keeps running, and a fourth matching Pod is created.
> 3. **5.** Same Pod name and IP, with `RESTARTS` at 1. The kubelet restarts the container, and the matching count never changed. The shared file is still there.
> 4. **1.** Removing the Deployment also removes its ReplicaSet and the 4 Pods that ReplicaSet owns. The `env=staging` Pod has no owner, so it survives until you delete it.

> [!question] 3. Diagnose something new  
> A teammate puts two different API programs in one Pod template. Both listen on port 8080. One container keeps crashing. They also saved a Pod's IP address in another program's settings, and it stopped working after a cleanup that deleted Pods. Explain both failures causally and propose a fix for the first.

> [!check]- Answer & Why  
> **Crash:** both containers share one network namespace, so they share one set of ports. Whichever starts second cannot bind 8080 ("address already in use") and exits. The kubelet restarts it, and it fails again. Binding to loopback would not help, since loopback is shared too. **Fix:** give them different ports. If they do not need to live together, use separate Deployments.
>
> **Saved IP:** deleting a Pod did not restart it. The controller created a new Pod with a new sandbox and a newly assigned address. Anything that stores a single Pod's IP breaks at the next replacement. Kubernetes has a separate mechanism for a stable address, covered in a later unit.

**Pass standard:** you wrote exercise 1 without looking, and in exercise 2 you got all four counts *with* reasons. If not, rewrite the manifest tomorrow from an empty file.

---

### Retention Anchors

**Core primitives**

- **Pod:** containers sharing a network namespace and mounted volumes, on one node, with one lifetime.
- **ReplicaSet:** keeps N matching Pods in existence.
- **Deployment:** holds the Pod template and replica count, and manages ReplicaSets.
- **Labels and selectors:** tags on objects, and the query that decides what is counted.

**Causal edges**

- Template changes → new hash → new ReplicaSet.
- Matching count too low → create from template.
- Matching count too high → delete the surplus.
- Pod stops matching → released, still running → replacement created.
- Container crashes → kubelet restarts it in the same Pod.
- Pod deleted → a *different* Pod is created, if a controller owns the count.

**Boundary conditions**

- No controller means no replacement.
- A counted Pod is not necessarily a working one.
- Pod names, addresses and `emptyDir` data are disposable.

**One sentence to keep:** *Kubernetes preserves the number of matching Pods, not any particular Pod.*
