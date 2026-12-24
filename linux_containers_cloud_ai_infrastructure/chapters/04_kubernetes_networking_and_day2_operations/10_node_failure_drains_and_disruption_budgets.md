## Node Failure, Drains, and Disruption Budgets

### Advance Organizer

**Where you are.** You can tell Kubernetes what you want (a Deployment), influence where pods land, and check whether a pod is healthy. This unit asks what happens when a whole **node** (one machine in the cluster) goes away.

**Two refreshers.**

- **Steering placement (ch03.it07):** selectors, affinity and spread rules guide which nodes a pod may use, and a **taint** on a node repels pods that lack a matching **toleration** (a pod's permission to put up with that taint).
- **Probes (ch04.it05):** a pod that is not **Ready** is taken out of Service traffic, while a failed liveness check restarts its container.

**The problem.** A node can leave in two very different ways.

|  | Sudden death | Planned drain |
| --- | --- | --- |
| Example | Power cable pulled | You are about to patch the machine |
| Warning | None | You choose the moment |
| Kubernetes term | Involuntary disruption | Voluntary disruption |
| New ideas | Unreachable nodes, eviction delay | Cordon, drain, PodDisruptionBudget |

An **eviction** means removing a pod from its node. A **disruption** is anything that takes a pod out of service.

> [!question] Entry Prediction  
> A Deployment has 3 replicas, one on each of 3 nodes. Node `n2` loses power at time 0. Default settings apply.
>
> 1. At 20 seconds, is traffic still being sent to the pod on `n2`?
> 2. Roughly when is a replacement pod created: within 5 seconds, 1 minute, or 6 minutes?

> [!check]- Answer & Why
>
> 1. **Yes.** Nothing has told the cluster that `n2` is gone, so the Service still lists that pod.
> 2. **About 6 minutes.** The cluster first waits to be sure the node is silent (about 50 s), then waits longer in case it comes back (300 s).
>
> If you guessed "within 5 seconds", you assumed the cluster *sees* the failure. It only notices that messages stopped arriving.

### Concrete-to-Abstract Model

#### The case

Your `web` Deployment runs pods `web-a`, `web-b` and `web-c` on nodes `n1`, `n2` and `n3`. Each pod can handle 100 requests per second, and users send 220 per second. So you have 300 of capacity for 220 of demand.

The spread rule is a *preference* (one pod per node if possible), so two pods may share a node when necessary.

#### How silence becomes a decision

Each node's kubelet (the agent that runs pods there) sends a **heartbeat**, an "I am still here" signal. It does this by renewing a **Lease**, a small timestamped record in the API server, every 10 seconds.

From outside, a dead node and a node with a broken network look identical: both are quiet. This is the partial-failure problem, and the only tool is a timeout.

1. **About 50 s of silence:** the node controller marks `n2` as `Ready=Unknown`. It adds the taint `node.kubernetes.io/unreachable`, and marks the pods there not Ready, so Services stop sending them traffic.
2. **300 s more:** the taint has the effect `NoExecute`, meaning "remove pods already here that do not tolerate this". Kubernetes automatically gives ordinary pods a toleration lasting 300 seconds.
3. **Eviction:** when that expires, `web-b` is marked for deletion. The ReplicaSet controller now counts too few pods and creates a replacement.

The defaults are 50 seconds before the node is deemed Unknown, then a 5 minute toleration. Older clusters (before version 1.32) used 40 seconds for the first wait, and any cluster can change these numbers. [sigs.k8s.io](https://kueue.sigs.k8s.io/docs/tasks/manage/setup_failure_recovery/)[kbbwiki](https://kbbwiki.com/post/eviction/)

#### Timeline of sudden death

```mermaid
sequenceDiagram
    participant K as kubelet on n2
    participant A as API server
    participant N as Node controller
    participant R as ReplicaSet controller
    participant S as Scheduler
    K->>A: renew Lease every 10 s
    Note over K: t = 0, n2 loses power
    Note over K,A: silence
    N->>A: t about 50 s, mark n2 Unknown, add taint, mark web-b not Ready
    Note over N: 300 s toleration counts down
    N->>A: t about 350 s, delete web-b
    R->>A: only 2 live pods, create web-d
    S->>A: assign web-d to a healthy node
    Note over A: t about 380 s, web-d is Ready (assumes 30 s to start)
```

| Time after failure | Pods actually serving | Capacity vs 220 demand | What users feel |
| --- | --- | --- | --- |
| 0 to 50 s | 2 | 200 | About 1 in 3 new requests goes to the dead pod and fails |
| 50 to 380 s | 2 | 200 | Traffic avoids the dead pod, but the other two are overloaded |
| After 380 s | 3 | 300 | Recovered |

**Invariant:** capacity returns only when a *new pod is Ready on a healthy node*.

$$
T_{\text{back}} \approx T_{\text{detect}} + T_{\text{tolerate}} + T_{\text{start}} = 50 + 300 + 30 = 380 \text{ s}
$$

This is your tiny control loop (ch03.it01) again: observe, compare, act. Here several loops run in a chain, and each waits for the previous one to change what it sees.

#### Shortening the wait

You can set the toleration yourself in the pod template:

```yaml
tolerations:
  - key: node.kubernetes.io/unreachable
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 30
```

The trade-off: a 90-second network glitch would now cause a needless replacement. A node that stops reporting `Ready=False` uses a sibling taint, `node.kubernetes.io/not-ready`, which needs its own entry.

> [!question] Faded step: finish the timeline  
> With `tolerationSeconds: 30` and a pod that takes 20 s to become Ready, when does capacity return?
>
> $T_{\text{back}} \approx 50 + \_\_\_ + \_\_\_ = \_\_\_$

> [!check]- Answer & Why  
> $50 + 30 + 20 = 100$ s. You changed only the middle term. The 50 s detection wait is a cluster-wide setting, so a pod's toleration cannot shorten it.

#### Planned removal: cordon and drain

When you *know* a node is going away, you can move its pods without any timeout guessing.

- **Cordon** marks a node as closed to new pods. Pods already there keep running.
- **Drain** cordons the node, then asks the API server to evict its pods one by one. Each pod gets the normal shutdown sequence (preStop, SIGTERM, grace period, then SIGKILL if needed).
- **Uncordon** reopens the node. Pods that moved away do **not** move back on their own.

A replacement is created as soon as the old pod starts terminating. But drain by itself does **not** wait for that replacement to be Ready. If two of your pods share a node, both can be evicted together.

#### The safety rule: PodDisruptionBudget

A **PodDisruptionBudget (PDB)** is an object that says how many matching pods must stay healthy (Ready) during voluntary evictions.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: web
```

You write either `minAvailable` (the floor) or `maxUnavailable` (how many may be missing). The arithmetic is:

$$
\text{allowed disruptions} = \text{healthy now} - \text{required healthy} \quad (\text{never below } 0)
$$

If the result is 0, the API server refuses the eviction with `429 Too Many Requests`, and `kubectl drain` retries.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: drain `n2` without dropping requests

**Step 1: find the floor.** $220 / 100 = 2.2$, and you cannot run part of a pod, so at least **3** pods must be Ready.

**Step 2: leave room to move one.** With 3 replicas and `minAvailable: 3`, allowed disruptions are $3 - 3 = 0$, so the drain would wait forever. A budget cannot create capacity. Run **4** replicas.

**Step 3: note the placement.** `n1` has `web-a`, `n2` has `web-b` and `web-c`, `n3` has `web-d`. The other nodes have room for two more pods.

**Step 4: check the budget before acting.**

```bash
kubectl get pdb web      # expect ALLOWED DISRUPTIONS: 1
```

**Step 5: drain.**

```bash
kubectl drain n2 --ignore-daemonsets
```

A **DaemonSet** is a controller that keeps one pod on every node, for jobs such as networking. Evicting its pod is pointless because it belongs on that node, so the flag tells drain to skip it.

**Step 6: follow the causes.**

```mermaid
sequenceDiagram
    participant Y as kubectl drain
    participant A as API server
    participant C as Controllers and scheduler
    Y->>A: cordon n2
    Y->>A: evict web-b
    A-->>Y: accepted, 4 healthy and 3 required
    Y->>A: evict web-c
    A-->>Y: refused 429, 3 healthy and 3 required
    C->>A: create web-e on a healthy node
    Note over A: about 30 s, web-e Ready, 4 healthy
    Y->>A: retry evict web-c
    A-->>Y: accepted
    C->>A: create web-f on a healthy node
    Note over A: about 60 s, web-f Ready, 4 healthy
```

The refusal appears as a message saying the eviction would violate the pod's disruption budget. Here that is the safety rule working, so wait.

**Step 7: finish.** Patch the machine, then run `kubectl uncordon n2`. Serving capacity never fell below 300.

Drain may also stop and ask for more flags: `--delete-emptydir-data` if a pod uses `emptyDir` (scratch space deleted with the pod), and `--force` for a pod with no controller, which **nothing will recreate**.

#### Faded practice

`api` has 5 replicas and a PDB with `minAvailable: 4`. One pod on `n3` is in CrashLoopBackOff. You drain `n1`, which holds 2 healthy pods.

> [!question] Fill in the blanks
>
> - Healthy now: $5 - 1 = 4$ (done for you)
> - Required healthy: ___
> - Allowed disruptions: ___
> - What does the drain do? ___

> [!check]- Answer & Why
>
> - Required healthy: **4**
> - Allowed disruptions: $4 - 4 = 0$
> - The drain cordons `n1`, then **keeps retrying and evicts neither healthy pod**.
>
> The crash already used up the whole budget, even though you did not cause it. Fix the crashing pod (start with its previous container logs). Loosening the budget would let you proceed, but only by accepting 3 healthy pods.

#### Misconception 1: "Pods on a dead node are replaced instantly"

**False.** With defaults it takes about 6 minutes to *create* the replacement, plus startup time. Self-healing is automatic, not immediate. To survive the gap, run **spare replicas already Ready** and make clients use timeouts and safe retries.

#### Misconception 2: "A PodDisruptionBudget protects against node crashes"

**False.** A PDB is a gate on *requests to evict*. A power failure sends no request.

| What removes the pod | Can the PDB stop it? |
| --- | --- |
| `kubectl drain` (eviction requests) | **Yes** |
| Node loses power | No |
| Eviction after the unreachable toleration expires | No |
| kubelet node-pressure eviction (memory or disk running out) | No |
| `kubectl delete pod` | No |
| Deployment rolling update | No, `maxSurge` and `maxUnavailable` control it |

Pods lost in these ways still **count** against the budget, so later drains become stricter.

#### Boundary conditions: where the simple picture breaks

- **StatefulSet pods are not replaced automatically.** Its pod `db-0` has a unique identity. The dead node cannot confirm that `db-0` stopped, so the pod stays `Terminating`. After you have *verified the machine is off*, you can delete the Node object or mark it with the `node.kubernetes.io/out-of-service` taint. Guessing wrong could leave two copies writing the same data.
- **The node may be alive but cut off.** Its old containers can keep running while replacements start elsewhere. When it reconnects, its kubelet learns of the deletion and stops them.
- **The node returns early.** If it recovers before the toleration expires, its pods stay where they are.
- **No room means no recovery.** The replacement stays Pending if no healthy node passes its requests and placement rules. A *required* one-pod-per-node rule on 3 nodes would cause exactly this.
- **Many nodes go quiet at once.** Kubernetes may slow or halt evictions, because the fault could be on the control plane's side of the network.

#### Optional lab: watch both timelines

`kind` is a tool that runs a practice cluster whose "nodes" are containers. In your lab VM, with Docker, `kind` and `kubectl` installed, save this as `cluster.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
```

```bash
kind create cluster --config cluster.yaml
kubectl create deployment web --image=nginx --replicas=3
kubectl get pods -o wide            # pick a node that has a web pod
docker stop kind-worker2            # sudden death (use your chosen node)
kubectl get nodes -w                # watch about 50 s, then Ctrl+C
kubectl get pods -o wide -w         # watch about 5 more minutes
docker start kind-worker2
kubectl drain kind-worker --ignore-daemonsets
kubectl uncordon kind-worker
```

Right after the node goes quiet, the pod list may still say `Running`. That is the node's last report, not current fact.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> Why does Kubernetes wait after a node goes silent, and why does a drain need no such wait?

> [!check]- Answer & Why  
> Silence is ambiguous. The node may be dead, restarting, or only cut off from the network. Waiting avoids replacing pods because of a short glitch, at the price of slower recovery.
>
> A drain is an explicit instruction from someone who knows the node is leaving. There is nothing to infer, so eviction and replacement can start at once. The kubelet is also alive to shut containers down cleanly and confirm it.

> [!question] 2. Apply it to a model server  
> A model server has 4 replicas and a PDB with `minAvailable: 3`. Each replica handles 5 requests per second, demand is 12 per second, and a new replica needs 240 s to load its model. Default timings apply, and healthy nodes have spare room for replacements.
>
> At 02:00:00 a node holding **2** replicas loses power.
>
> a. When is capacity restored, and is there a shortfall meanwhile?  
> b. At 02:03:00 a colleague drains a different node holding 1 replica. What happens?  
> c. Name one change that would have prevented the shortfall.

> [!check]- Answer & Why  
> **a.** Detection ends at about 02:00:50, eviction happens at about 02:05:50, and the replacements are Ready at about **02:09:50**. Until then, 2 replicas give 10 requests per second against a demand of 12, so there is a shortfall for almost 10 minutes. The PDB did nothing to stop this.
>
> **b.** Only 2 replicas are healthy and 3 are required, so allowed disruptions are 0. The eviction is **refused** and retried. The node is still cordoned, which shrinks the room available to replacements, so your colleague should stop the drain and uncordon it.
>
> **c.** Run enough replicas, spread out, that losing any one node still leaves at least 3. For example, 4 replicas on 4 different nodes. A shorter toleration would shrink the outage but not remove it, because detection and the 240 s model load remain.

### Retention Anchors

**Core primitives**

- **Unreachable node:** its heartbeats stopped. About 50 s to detect, then a 300 s toleration.
- **Cordon:** no new pods. **Drain:** cordon plus eviction requests.
- **PDB:** allowed disruptions = healthy now − required healthy.

**Causal edges**

- Power lost → silence → `Unknown` and taint → toleration expires → deletion → replacement → Ready → capacity back.
- Drain → eviction request → budget check → shutdown and replacement → Ready → budget frees up → next eviction.

**Boundary conditions**

- A PDB limits voluntary evictions only. It never adds capacity or prevents crashes.
- A budget with zero allowed disruptions blocks a drain.
- StatefulSet pods on a silent node need a verified, manual decision.
- Recovery requires somewhere for the new pod to run.
