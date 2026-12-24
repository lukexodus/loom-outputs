## State: Persistent Volumes and StatefulSets

### Advance Organizer

**Where you are.** You can run replicated, networked, configurable workloads on Kubernetes. So far a replaced pod has been treated as disposable. A database cannot be, because its replacement needs the old data.

**Two refreshers:**

- **Steering placement:** the scheduler first filters out nodes that break a pod's rules (such as node affinity or taints), then scores the rest, and a pod with no feasible node stays Pending.
- **Container volumes:** a volume is storage mounted into a container's mount namespace at a chosen directory, so writes there bypass the container's own filesystem layers.

**The problem this unit solves.** Given a file written by a pod, you should be able to predict whether it survives a container restart, a pod replacement, the loss of a node, or the deletion of the request for its storage.

**Three new ideas:** volume claims with storage classes, reclaim policy, and StatefulSet identity.

> [!question] Entry Prediction  
> A pod writes three files:
>
> 1. `/tmp/layer.txt`, in the container's own filesystem.
> 2. `/cache/cache.txt`, in an **emptyDir** (an empty scratch directory that Kubernetes creates for one pod).
> 3. `/data/data.txt`, on storage the pod requested separately from its own definition.
>
> Which files remain after (a) the container's main process exits and is restarted in the same pod? Which remain after (b) the pod is deleted and a new one replaces it? Write down your six yes/no answers and one reason.

> [!check]- Answer & Why
>
| File | (a) Container restart | (b) Pod replacement |
| --- | --- | --- |
| `/tmp/layer.txt` | No | No |
| `/cache/cache.txt` | Yes | No |
| `/data/data.txt` | Yes | Yes |
>
> **Why:** each file lasts as long as the thing that holds it. Kubernetes restarts a container by creating a **new** container from the image, with a fresh, empty overlayfs upper directory. The emptyDir belongs to the pod. The separately requested storage belongs to neither.
>
> If you expected `/tmp` to survive, you may be thinking of `docker restart`, which reuses the same container and keeps its upper directory.

---

### Concrete-to-Abstract Model

#### A grounded case

A shop's order program runs in a pod and appends each order to a file. In overlayfs, a new file lands in the container's **upper directory** (the writable layer), and changing a file from the image first copies it up there. That layer is discarded with the container. The orders must therefore live somewhere with a longer lifetime than the container, and longer than the pod.

```mermaid
flowchart TB
  subgraph NODE["Node (one machine)"]
    subgraph POD["Pod"]
      subgraph CTR["Container"]
        W["Writable layer: /tmp"]
      end
      E["emptyDir: /cache"]
    end
    L["Persistent volume on this node's disk"]
  end
  N["Persistent volume on a network disk, outside every node"]
```

Read the boxes as **lifetimes**: destroying a box destroys everything inside it. A **network disk** here means a disk served by a separate storage system, which can be connected to more than one node.

#### The claim chain

Kubernetes splits "I need storage" from "here is the actual storage".

| Object | Plain meaning | Analogy |
| --- | --- | --- |
| **PersistentVolumeClaim** (claim, PVC) | A request: how much space, what kind of access, which class | An order form |
| **PersistentVolume** (PV) | The cluster's record of one real piece of storage | The item delivered |
| **StorageClass** | A named recipe for making volumes | A catalogue entry |
| **Provisioner** | The program that follows the recipe and creates the storage | The warehouse worker |

```mermaid
flowchart LR
  P["Pod mounts /data"] -->|names| C["Claim: 1Gi, class standard"]
  C -->|selects recipe| S["StorageClass standard"]
  S -->|provisioner creates| V["PersistentVolume"]
  C <-->|bound one-to-one| V
  V -->|points to| D[("Bytes on a disk")]
```

A pod names a **claim**, never a disk. A replacement pod that names the same claim gets the same volume. A claim and a volume are **bound**: paired exclusively with each other.

Three settings shape the outcome:

- **Access mode.** `ReadWriteOnce` means read-write from **one node** at a time. Two pods on that same node can both use it. (`ReadWriteOncePod` is the stricter one-pod version.)
- **Binding mode.** `WaitForFirstConsumer` delays creating the volume until a pod using the claim is being scheduled, so the storage is made somewhere that pod can run.
- **Node affinity on the volume.** A volume can carry a rule listing which nodes can reach it. The scheduler obeys that rule along with the pod's own rules.

#### Reclaim policy

The **reclaim policy** answers one question: *when the claim is deleted, what happens to the volume?*

| Policy | On claim deletion | Typical source |
| --- | --- | --- |
| `Delete` | The volume record and the underlying storage are destroyed | Default for volumes made by a StorageClass |
| `Retain` | The record and the data are kept for a person to deal with | Set on purpose for data that matters |

Deleting a **pod** does not trigger this policy. Deleting a **claim** does. Each volume gets its own copy of the policy when it is created, so editing the class later leaves existing volumes unchanged.

#### StatefulSet identity

A Deployment treats its pods as interchangeable. A **StatefulSet** is a controller that gives each pod a lasting identity made of three parts:

1. **A numbered name:** `db-0`, `db-1`. The number is called the **ordinal**.
2. **A DNS name:** `db-0.db.default.svc.cluster.local`. This needs a **headless Service**, a Service with `clusterIP: None`, so DNS returns pod IPs directly instead of one virtual IP.
3. **Its own claim:** `data-db-0`, stamped out from a template.

| Survives pod replacement | Can change |
| --- | --- |
| Pod name, DNS name, claim | Pod IP, processes, memory, writable layer, emptyDir |

By default it creates pods in order (`db-1` waits until `db-0` is Ready), and scaling down removes the highest number first.

#### The invariant

To get old data back, ask three questions in order:

1. **Still there?** Did the disruption destroy the place holding the bytes?
2. **Still named?** Does the new pod refer to the same claim, and that claim to the same volume?
3. **Still reachable?** Is there a feasible node that can reach the volume?

A "no" to any one means the new pod does not get its data.

| Where the file lives | Container restart | Pod replacement | Node destroyed | Claim deleted |
| --- | --- | --- | --- | --- |
| Writable layer | Lost | Lost | Lost | No claim involved |
| emptyDir | Kept | Lost | Lost | No claim involved |
| PV on node's disk | Kept | Kept, on that node only | **Lost** | Depends on reclaim policy |
| PV on network disk | Kept | Kept, on nodes that can reach it | Kept if the storage system is unharmed | Depends on reclaim policy |

---

### Worked -> Faded Practice + Misconception Repair

#### Setup

Work inside your lab VM, with a snapshot taken. This unit assumes `kind` (a tool that runs each Kubernetes node as a container) and `kubectl` (the command-line client for the API server) are installed.

```bash
kind create cluster --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
kubectl get storageclass
```

Expected (age column omitted):

```text
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false
```

This class makes volumes on **the node's own disk**. Save the following as `db.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None              # headless
  selector: {app: db}
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db              # which Service gives pods their DNS names
  replicas: 2
  selector:
    matchLabels: {app: db}
  template:
    metadata:
      labels: {app: db}
    spec:
      containers:
        - name: shell
          image: busybox:1.36  # tiny image with basic shell tools
          # PID 1 installs a SIGTERM handler, so it can be stopped cleanly
          command: ["sh", "-c", "trap 'exit 0' TERM; while true; do sleep 1; done"]
          volumeMounts:
            - {name: data, mountPath: /data}
            - {name: cache, mountPath: /cache}
      volumes:
        - name: cache
          emptyDir: {}
  volumeClaimTemplates:        # one claim per pod
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 1Gi
```

This is a stand-in for a database: a shell that lets you write files by hand.

#### Worked Example: one file in each place

**Step 1. Create, then confirm one claim per pod.**

```bash
kubectl apply -f db.yaml
kubectl get pods -l app=db     # repeat until both show READY 1/1
kubectl get pvc -o custom-columns=CLAIM:.metadata.name,VOLUME:.spec.volumeName
```

(`custom-columns` prints only the fields you list.) You should see `data-db-0` and `data-db-1`, each paired with a different volume named `pvc-…`.

*Why:* the template produced a separate request for each ordinal.

**Step 2. Write the three files.**

```bash
kubectl exec db-0 -- sh -c 'echo layer > /tmp/layer.txt; echo cache > /cache/cache.txt; echo "order 17" > /data/data.txt'
```

**Step 3. Restart the container, keeping the pod.**

```bash
kubectl exec db-0 -- kill 1
kubectl get pod db-0           # wait for READY 1/1, RESTARTS 1
kubectl exec db-0 -- cat /tmp/layer.txt /cache/cache.txt /data/data.txt
```

```text
cat: can't open '/tmp/layer.txt': No such file or directory
cache
order 17
command terminated with exit code 1
```

*Why:* PID 1 handled SIGTERM and exited, and the kubelet started a new container in the same pod. The writable layer is new, while both volumes were mounted again. The final line appears because `cat` could not read one file.

**Step 4. Replace the pod.**

```bash
kubectl get pod db-0 -o wide   # note IP and NODE
kubectl delete pod db-0
kubectl get pod db-0 -o wide   # repeat until READY 1/1
kubectl exec db-0 -- cat /cache/cache.txt /data/data.txt
```

The cache file is missing and `order 17` is still there. The name is again `db-0`; the IP will usually differ.

*Why:* the emptyDir ended with the old pod. The StatefulSet made a new pod with the same name, which named the same claim.

**Step 5. Check the DNS name, then check for copies.**

```bash
kubectl exec db-1 -- nslookup db-0.db.default.svc.cluster.local
kubectl exec db-1 -- cat /data/data.txt
```

The first command returns the current IP of `db-0`. The second reports **No such file or directory**.

*Why:* `db-1` can *find* `db-0` over the network, but it mounts its own volume. Nothing copied the order.

**Step 6. Block the node that holds the data.** Replace `kind-worker` with the NODE you saw for `db-0`.

```bash
kubectl taint nodes kind-worker demo=block:NoSchedule
kubectl delete pod db-0
kubectl get pod db-0           # STATUS stays Pending
PV=$(kubectl get pvc data-db-0 -o jsonpath='{.spec.volumeName}')
kubectl get pv "$PV" -o yaml   # find the nodeAffinity section
```

(`jsonpath` extracts one field from an object.) The volume's rule requires the hostname `kind-worker`.

*Why:* the volume requires that node and the taint forbids it. The other worker is healthy but cannot reach the bytes, so no node is feasible.

```bash
kubectl taint nodes kind-worker demo=block:NoSchedule-   # trailing minus removes it
kubectl exec db-0 -- cat /data/data.txt                  # once Ready: order 17
```

**Step 7. Scale down and back up.**

```bash
kubectl exec db-1 -- sh -c 'echo "only on db-1" > /data/data.txt'
kubectl scale statefulset db --replicas=1
kubectl get pvc -o name        # both claims are still listed
kubectl scale statefulset db --replicas=2
kubectl exec db-1 -- cat /data/data.txt   # once Ready: only on db-1
```

*Why:* by default, a StatefulSet removes pods on scale-down but keeps their claims. The returning `db-1` finds the claim with its name.

#### Faded Practice: survive claim deletion

> [!question] Fill the four blanks, then predict  
> You must delete the StatefulSet **and** the claim `data-db-0`, then get `order 17` back.
>
> 
>
```bash
PV=$(kubectl get pvc data-db-0 -o jsonpath='{.spec.volumeName}')
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"____"}}'   # (1)
kubectl delete statefulset db
kubectl delete pvc data-db-0

# The kept volume still records the old claim in a field called claimRef
kubectl patch pv "$PV" --type=json -p '[{"op":"remove","path":"/spec/____"}]'   # (2)

kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ____             # (3)
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  volumeName: ____       # (4) ask for one specific volume
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f db.yaml
kubectl exec db-0 -- cat /data/data.txt   # after db-0 is Ready
```
>
> (`patch` changes selected fields of an existing object.)
>
> **Predict:** what would `/data` contain if you skipped blanks 2 to 4 and applied `db.yaml` right after deleting the claim?

> [!check]- Answer & Why
>
> 1. `Retain`. It must be set **before** the claim is deleted, or `Delete` destroys the storage.
> 2. `claimRef`. It identifies the specific old claim object. A new claim with the same name is a different object, so the volume stays reserved until you clear this field.
> 3. `data-db-0`. The StatefulSet reuses an existing claim only if the name matches its pattern: template, set name, ordinal.
> 4. `$PV`. This pairs your new claim with the kept volume.
>
> The final command prints `order 17`.
>
> **If you skip 2 to 4:** the StatefulSet creates a new `data-db-0`, the provisioner makes a new empty volume, and `/data` is empty. The old bytes still exist but nothing refers to them. They are **still there** but not **still named**.
>
> You had to delete the StatefulSet first because Kubernetes holds back the removal of a claim while a pod is using it.

#### Misconception Repair

**Misconception 1: "A volume follows its pod to any node."**

Step 6 disproves it: a healthy node sat free while `db-0` stayed Pending. A volume goes only where its storage can be reached. A node-disk volume is tied to one node. A network disk widens the choice, but perhaps only to a particular group of nodes, which the volume's node affinity records. A volume does not make unreachable bytes move.

**Misconception 2: "A StatefulSet replicates my data."**

Step 5 disproves it: `db-1` had no copy of the order. A StatefulSet provides stable names and separate storage. **The application** must copy data between pods, using its own replication and, where needed, leader election and majority quorum. Without that, `replicas: 3` means three separate datasets.

#### Boundary conditions

- **Two different "retention" settings exist.** A StatefulSet's `persistentVolumeClaimRetentionPolicy` decides whether **claims** are deleted when the set is deleted (`whenDeleted`) or scaled down (`whenScaled`). Both default to `Retain`. A volume's reclaim policy decides what happens to the **volume** after its claim is gone.
- **`Retain` is not a backup** (a separate copy). It does not protect against disk failure, a bad write, or `rm` inside the pod.
- **Requested size is not always enforced.** The `kind` provisioner does not cap a volume at `1Gi`.
- **One name, one pod.** A StatefulSet will not create a second `db-0` while the old pod is still recorded in the cluster. In the node-loss questions below, assume the node is permanently destroyed and its old pod records have been removed.

---

### Exit Check (Production & Transfer)

Answer without scrolling up, and explain each answer with "still there, still named, still reachable".

> [!question] 1. Lost node  
> A StatefulSet `queue` has 3 replicas. Each has a claim `data-queue-N` on a node-disk volume with policy `Delete`. The application does not replicate. The node holding `queue-1` is destroyed. What happens to the replacement pod and the data? What must you do to get `queue-1` running again?

> [!check]- Answer & Why  
> **The data is lost.** Its only copy was on the destroyed disk, so it is not *still there*.
>
> **The replacement stays Pending.** The claim `data-queue-1` still exists and is still bound to a volume whose node affinity names the dead node. No node is feasible. The reclaim policy has not acted, because nobody deleted the claim.
>
> **Recovery:** delete the claim `data-queue-1`, then the pod `queue-1`. The StatefulSet can then create a new claim and pod. If the pod reappeared before the old claim finished being removed and is still Pending, delete the pod once more. The new volume is **empty**. Old data can return only from a backup.

> [!question] 2. Two settings  
> A StatefulSet has `whenDeleted: Delete`. Its volumes have reclaim policy `Retain`. You delete the StatefulSet, then apply the same file again. What do the new pods see, and where is the old data?

> [!check]- Answer & Why  
> **The new pods see empty volumes.** `whenDeleted: Delete` removes the claims along with the set. `Retain` then keeps the old volumes and their bytes. The new claims do not take over those volumes, which still record the old claims, so the provisioner makes new ones.
>
> The old data is safe on the retained volumes, and a person must reconnect each one, as in the faded practice.

> [!question] 3. Design a model server  
> A program serving an AI model needs:
>
> - **Model weights** (the large file of learned numbers): 40 GB, downloadable again from a company file server at 200 MB/s.
> - **User feedback records:** created by this service and stored nowhere else.
>
> A replaced pod must have its weights on hand within 60 seconds, even if it lands on a different node. Calculate the re-download time, then choose storage for each item. Say what your choice still does not protect against.

> [!check]- Answer & Why  
> **Download time:** $40{,}000 \text{ MB} \div 200 \text{ MB/s} = 200 \text{ s}$, which exceeds 60 s.
>
> **Weights:** an emptyDir fails, because every pod replacement repeats the 200 s download. A node-disk volume also fails the requirement, because it cannot follow the pod to another node. Use a persistent volume on a **network disk** that the other nodes can reach, already filled with the weights. A StatefulSet can give each replica its own. You must still measure how long reconnecting the disk and loading the file take. `Delete` can be acceptable here because the weights can be downloaded again, at the cost of 200 s.
>
> **Feedback records:** a network-disk volume with `Retain`. Because this is the only source, add backups, plus application-level replication if the service must keep the records available when one copy fails.
>
> **Not protected:** `Retain` and a network disk do not undo corrupted or deleted files, and do not survive failure of the storage system itself. A StatefulSet adds no copies.

---

### Retention Anchors

**Core primitives**

| Primitive | One line |
| --- | --- |
| Claim (PVC) | The request a pod names |
| Volume (PV) | The record of real storage, with its reclaim policy and reach |
| StorageClass | The recipe a provisioner follows |
| Reclaim policy | The volume's fate **after claim deletion** |
| StatefulSet identity | Stable ordinal name, DNS name, and claim |

**Causal edges**

- Container restarted → new writable layer → files there vanish.
- Pod removed → emptyDir removed, claim untouched.
- Claim deleted → `Delete` destroys the storage; `Retain` keeps it unattached.
- Volume reachable from limited nodes → scheduler choices limited → possibly Pending.
- StatefulSet replaces a pod → same name → same claim.

**Boundaries**

- Persistent means "outlives the pod", not "outlives every failure".
- `ReadWriteOnce` limits nodes, not pods.
- Stable identity is not replication, and retention is not backup.

**Recall line:** *Still there? Still named? Still reachable?*

**Cleanup:** `kind delete cluster`
