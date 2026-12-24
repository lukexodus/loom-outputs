## How the Scheduler Picks a Node

### Advance Organizer

**Where you are.** You know that the **scheduler** is a control-plane component, and that a **request** is the amount of CPU or memory set aside for a container. This unit joins those two ideas.

**Prerequisite refresher (ch03.it05).** A request is used to place a pod, a limit is a ceiling enforced by the Linux cgroup, and the QoS class affects which pods are evicted when a node runs short.

**Problem solved.** A new pod exists only as a record in the API server. Something must choose which **node** (a physical or virtual machine that runs pods) will run it, or explain why none can.

**Units used here.** `1000m` (millicores) is one CPU core, so `250m` is a quarter of a core. `Mi` is $2^{20}$ bytes of memory.

**Assumptions.** All pods have equal priority, so no pod is removed to make room for another. Each pod's request is the sum of its containers' requests, with no special startup containers.

> [!question] Entry Prediction  
> Two nodes can each offer 4000m of CPU to pods.
>
| Node | CPU already requested | CPU in use right now |
| --- | --- | --- |
| A | 3500m | 200m |
| B | 1000m | 3600m |
>
> A new pod requests 1000m. Which node can take it? Write down your answer and your reason.

> [!check]- Answer & Why  
> **Node B.** A has only $4000 - 3500 = 500$m left unrequested, even though it is nearly idle. B has 3000m unrequested, even though it is busy. The default scheduler counts **reservations**, not live usage.

---

### Concrete-to-Abstract Model

#### 1. Allocatable capacity: what pods may reserve

Picture a machine with 4 cores and 16 GiB of memory. Pods cannot reserve all of it, because the machine also has to run itself.

| Slice | CPU | Memory |
| --- | --- | --- |
| **Capacity** (the whole machine) | 4000m | 16384Mi |
| minus operating system services | 200m | 512Mi |
| minus Kubernetes node software (kubelet, runtime) | 300m | 1024Mi |
| minus eviction safety margin | none | 512Mi |
| **Allocatable** (available to pods) | **3500m** | **14336Mi** |

The reserved amounts are example settings. Real clusters choose their own.

**Allocatable capacity** is the budget the scheduler works against:

$$
\text{Allocatable} = \text{Capacity} - \text{reservations} - \text{eviction margin}
$$

#### 2. Filtering: can this node take the pod at all?

Suppose pods on that machine already request 3000m, and a new pod asks for 800m.

$$
3000 + 800 = 3800 > 3500
$$

The node is rejected. It does not matter how much memory it has left.

**Filtering** removes every node that fails a hard requirement. The survivors are called **feasible nodes**. For resources, a node passes only if this holds for **each** resource:

$$
\text{already requested} + \text{new request} \le \text{allocatable}
$$

A node also has a maximum number of pods, so it can be rejected as full even with CPU and memory to spare.

#### 3. Scoring: which feasible node is best?

**Scoring** gives each surviving node a number, and the highest number wins. The default resource strategy is called LeastAllocated, weighting CPU and memory equally. It prefers the node that would have the largest **fraction** left unreserved after taking the pod. [github](https://github.com/kubernetes/kube-scheduler/blob/v0.27.14/config/v1beta2/types_pluginargs.go)

$$
\text{score} = \frac{\text{CPU left \%} + \text{memory left \%}}{2}
$$

For example, a node left with 25% of its CPU and 50% of its memory unreserved scores $37.5$.

This unit uses a **teaching scheduler** that scores with this rule only. The real one adds other scores, such as a preference for nodes that already hold the container image, so its final choice can differ.

#### 4. The whole path

```mermaid
flowchart TD
    A["Pod record with no node assigned"] --> B["Filter: test every node"]
    B --> C{"Any feasible node?"}
    C -- "No" --> D["Pod stays Pending"]
    D -- "Cluster changes, retry" --> B
    C -- "Yes" --> E["Score the feasible nodes"]
    E --> F["Record the winning node in the API server"]
    F --> G["kubelet on that node starts the containers"]
```

The scheduler only **decides**. As in the control-plane unit (ch03.it02), it records the decision through the API server, and the kubelet does the starting. Writing down that choice is called **binding**. If several nodes tie for the top score, one is picked at random. [docs.kubernetes.io](https://v1-33.docs.kubernetes.io/docs/concepts/scheduling-eviction/_print/)

**Invariant:** when the scheduler places a pod, the total requests on the chosen node, including that pod, do not exceed its allocatable capacity. This promises nothing about actual usage.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: place pod `web` (1000m, 2000Mi)

| Node | Allocatable CPU / memory | Requested CPU / memory | Live CPU |
| --- | --- | --- | --- |
| n1 | 4000m / 8000Mi | 3200m / 3000Mi | 300m |
| n2 | 4000m / 8000Mi | 2000m / 4000Mi | 3700m |
| n3 | 8000m / 16000Mi | 3000m / 14500Mi | 1000m |
| n4 | 8000m / 16000Mi | 5000m / 6000Mi | 500m |

**Step 1: filter.** Add the new request to each node's existing requests. Ignore the live CPU column.

| Node | CPU after | Memory after | Result |
| --- | --- | --- | --- |
| n1 | 4200 > 4000 ✗ | 5000 ≤ 8000 ✓ | rejected: CPU |
| n2 | 3000 ≤ 4000 ✓ | 6000 ≤ 8000 ✓ | feasible |
| n3 | 4000 ≤ 8000 ✓ | 16500 > 16000 ✗ | rejected: memory |
| n4 | 6000 ≤ 8000 ✓ | 8000 ≤ 16000 ✓ | feasible |

*Why this comes first:* a high score must never rescue a node that cannot honor the reservation.

**Step 2: score only the survivors.**

| Node | CPU left | Memory left | Score |
| --- | --- | --- | --- |
| n2 | 1000 / 4000 = 25% | 2000 / 8000 = 25% | 25 |
| n4 | 2000 / 8000 = 25% | 8000 / 16000 = 50% | **37.5** |

**Step 3: bind to n4 and update the table.** n4 now has 6000m and 8000Mi requested.

*Why the update matters:* the next pod is judged against the new reservations, even if `web` has not started running yet.

> [!question] Faded practice: place pod `api` (1500m, 1000Mi)  
> Use the table above, with n4 updated to 6000m / 8000Mi. Two rows are done for you.
>
| Node | Feasible? | Score |
| --- | --- | --- |
| n1 | No: 4700m > 4000m | not scored |
| n2 | Yes | 25 |
| n3 | ? | ? |
| n4 | ? | ? |
>
> Fill in n3 and n4, then say where `api` goes.

> [!check]- Answer & Why  
> **n3:** CPU $3000+1500 = 4500 \le 8000$, and memory $14500+1000 = 15500 \le 16000$. It is feasible. CPU left is 43.75% and memory left is 3.125%, so the score is about **23.4**.
>
> **n4:** CPU $6000+1500 = 7500 \le 8000$, and memory $8000+1000 = 9000 \le 16000$. It is feasible. CPU left is 6.25% and memory left is 43.75%, so the score is **25**.
>
> **Result:** n2 and n4 tie at 25, so the teaching scheduler picks either one at random. n3 rejected `web` but accepts `api`, because feasibility depends on the particular pod.

#### Misconception 1: "The scheduler looks at how busy each node is"

In the worked example, n1 was nearly idle and was rejected. n2 was very busy and was accepted. The default resource scoring considers requested CPU and memory, not actual runtime utilization. [techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/ct-p/4567392)

The reason is that a request is a reservation. An idle program may become busy a second later, and its reserved share must still be there.

- **Requests far above real usage** leave machines idle while new pods cannot be placed.
- **Requests far below real usage** let too many pods share a node, which risks CPU contention, evictions or OOM kills.
- **A pod with no requests** adds nothing to the filter's resource totals. The real scoring code substitutes a small assumed amount so that such pods do not look completely free.

Live usage still matters **after placement**: the kubelet watches real memory and other shortages when deciding to evict.

#### Misconception 2: "It fits if the cluster has enough free capacity in total"

| Node | Unrequested CPU |
| --- | --- |
| m1 | 1500m |
| m2 | 1500m |
| m3 | 1500m |

The cluster has 4500m unrequested, yet a pod requesting 2000m fits nowhere. A pod runs on **one** node. It cannot take CPU from m1 and m2 together, or CPU from one node and memory from another.

#### Pending pods: reading the refusal

A pod that no node can take stays **Pending** and unassigned. It is not discarded. The scheduler tries again when something relevant changes, such as another pod ending or a node being added.

**Try it** in a single-node practice cluster inside your snapshot lab VM (for example, one made with the `kind` tool). Save this as `too-big.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
    - name: app
      image: registry.k8s.io/pause:3.10
      resources:
        requests:
          cpu: "1000"   # 1000 whole cores
```

```bash
kubectl apply -f too-big.yaml
kubectl get pod too-big -o wide   # STATUS Pending, NODE <none>
kubectl describe pod too-big      # read Events at the bottom
kubectl describe node             # read Allocatable and Allocated resources
```

The key event looks like this (abridged):

```text
Warning  FailedScheduling  default-scheduler  0/1 nodes are available: 1 Insufficient cpu.
```

Read it as "zero of one nodes passed filtering, and one lacked unrequested CPU."

**Boundary:** Pending does not always mean unschedulable. A pod that **has** a node can still show Pending while its image downloads. Check the `NODE` column first.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A dashboard shows the cluster using 15% of its CPU, but new pods are Pending with `Insufficient cpu`. A teammate says the scheduler must be broken. Explain what is happening and what you would inspect.

> [!check]- Answer & Why  
> Usage and reservation are different quantities. Existing requests can occupy most of each node's allocatable CPU while the programs use little of it.
>
> Inspect each node's **allocatable** amount and **requested** total, then compare them with the Pending pod's request. If requests are much larger than measured needs, including peaks, lowering them can free reservable space. Otherwise, add capacity.

> [!question] 2. Simulate and diagnose  
> Place P1, P2 and P3 **in that order** with the teaching scheduler.
>
| Node | Allocatable | Already requested |
| --- | --- | --- |
| X | 4000m / 8000Mi | 1500m / 6000Mi |
| Y | 4000m / 8000Mi | 2500m / 2000Mi |
| Z | 2000m / 4000Mi | 0m / 0Mi |
>
| Pod | Requests |
| --- | --- |
| P1 | 1500m / 3000Mi |
| P2 | 2000m / 1000Mi |
| P3 | 1000m / 7000Mi |
>
> For any Pending pod, state the reason counts you expect and give one fix.

> [!check]- Answer & Why  
> **P1 goes to Z.** X fails on memory (9000 > 8000). Y passes, with CPU exactly at 4000m, and scores $(0 + 37.5)/2 = 18.75$. Z scores $(25 + 25)/2 = 25$.
>
> **P2 goes to X.** Y would reach 4500m and Z would reach 3500m, so both fail on CPU. X is the only feasible node and becomes 3500m / 7000Mi.
>
> **P3 is Pending.**
>
| Node | Unrequested before P3 | Fails on |
| --- | --- | --- |
| X | 500m / 1000Mi | CPU and memory |
| Y | 1500m / 6000Mi | memory |
| Z | 500m / 1000Mi | CPU and memory |
>
> Expected reasons: `0/3 nodes are available: 2 Insufficient cpu, 3 Insufficient memory.` The counts add to more than three because one node can fail for two reasons.
>
> The cluster totals are 2500m and 8000Mi unrequested, more than P3 asks for, but no **single** node has enough.
>
> **Possible fixes:**
>
> - Add a node with enough allocatable capacity.
> - Free at least 1000Mi of requests on Y.
> - Lower P3's memory request to 6000Mi or less, only if measurements show the application can safely run that way.
>
> Changing only a limit does not help when the request stays the same.

> [!question] 3. Transfer  
> All your pods are running, but one node is crowded. You add an empty node. Will the scheduler move some running pods onto it?

> [!check]- Answer & Why  
> **No.** The default scheduler places pods that have no node. It does not rebalance pods already placed. The new node can receive Pending pods and later ones, including replacements created by a controller after an old pod is deleted.

---

### Retention Anchors

**Core primitives**

- **Allocatable capacity:** the part of a node that pods may reserve.
- **Filtering:** a yes-or-no test on each node.
- **Scoring:** a ranking of the nodes that passed.
- **Pending:** if unassigned, no node has yet been chosen.

**Causal edges**

- Requests raise a node's reserved total → less room passes the filter.
- No feasible node → the pod stays Pending → a relevant cluster change triggers another try.
- Binding → the kubelet on that node starts the containers.

**Boundary conditions**

- Resource decisions use requests, not live usage.
- Capacity cannot be pooled across nodes for one pod.
- Our score calculation is only one part of the real scheduler's scoring.
- In large clusters, the scheduler may stop searching once it has found enough feasible nodes, so it does not necessarily score every node.
- Priority-based removal of other pods and rules that steer placement can change outcomes. Steering is the subject of the next unit.

**One sentence to keep:** *filter by what each node can still promise, score the survivors, and if there are none, read why each node refused.*
