## Requests, Limits, and QoS Classes

### Advance Organizer

You know how to cap a process group with a **cgroup** (the kernel's way of limiting and measuring a group of processes), and how a Deployment keeps Pods running. This unit connects the two: a few lines of YAML become cgroup settings on a **node** (a machine that runs Pods).

Three refreshers:

- **Pods and Deployments:** a Pod is one or more containers sharing a network and volumes, and a Deployment replaces Pods that are lost.
- **Memory limits:** when a cgroup reaches `memory.max` and the kernel cannot reclaim enough memory, it kills a process (exit code 137 when the signal is SIGKILL).
- **CPU controls:** `cpu.weight` divides contested CPU time proportionally, while `cpu.max` pauses (throttles) a group that has used its quota for the current period.

**The problem solved:** when a service slows down, restarts, or vanishes, you need to know which setting caused it.

**Assumed throughout:** Linux nodes with cgroup v2, default kubelet settings, resources written per container, and all Pods equally important.

> [!question] Entry Prediction  
> A container asks for `100m` CPU and `128Mi` memory, with limits of `500m` CPU and `256Mi` memory. (`1000m` is one CPU core. `1Mi` is 1,048,576 bytes.) Its node is almost idle. The program suddenly wants **2 cores** and **300 Mi**. What happens?
>
> A. It is held to 100m and 128 Mi.  
> B. It gets 2 cores and 300 Mi, because the node has room.  
> C. Its CPU use is slowed to half a core, and it is killed for memory.  
> D. Both its CPU and its memory are slowed down, and nothing is killed.

> [!check]- Answer & Why  
> **C.** The limits are enforced even on an idle node. CPU time can be handed out later, so going over the CPU limit means **waiting**. Memory already holding data cannot be postponed, so if the kernel cannot reclaim enough below the memory limit, it **kills**. The smaller numbers (A) are requests, which are not ceilings.

---

### Concrete-to-Abstract Model

#### One manifest, read back from the kernel

A **resource request** is the amount you declare the container needs. It is used to choose a node and to decide who gets protected when things are scarce. A **resource limit** is the ceiling the container may not pass.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sleep", "3600"]
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 500m
          memory: 256Mi
```

You can run this on a throwaway practice cluster inside your lab VM. `kubectl` is the command-line client for the API server.

```bash
kubectl apply -f api.yaml
kubectl wait --for=condition=Ready pod/api
kubectl exec api -- cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/cpu.weight /sys/fs/cgroup/memory.max
```

| Manifest line | cgroup file and value | Meaning |
| --- | --- | --- |
| CPU limit `500m` | `cpu.max` = `50000 100000` | 50 ms of CPU time per 100 ms period |
| CPU request `100m` | `cpu.weight` = `17` or `4` | Relative share when CPU is contested |
| Memory limit `256Mi` | `memory.max` = `268435456` | 256 × 1,048,576 bytes |
| Memory request `128Mi` | none by default | Recorded and used in decisions, not enforced as a cap |

The two possible weights come from different versions of the low-level runtime. Newer conversion formulas start with runc 1.3.2 and crun 1.23. Read the file instead of assuming the number. [kubernetes](https://www.kubernetes.io/blog/2026/01/30/new-cgroup-v1-to-v2-cpu-conversion-formula/)

Watch the units: `m` means "thousandths". `memory: 256m` asks for about a quarter of **one byte**, not 256 Mi.

#### Where each number goes

```mermaid
flowchart LR
    RQ["Requests"]
    LM["Limits"]
    RQ --> S["Scheduler counts them as booked on a node"]
    RQ -->|CPU| W["cpu.weight: share under contention"]
    RQ -->|memory| EV["Eviction ranking: is usage above request?"]
    LM -->|CPU| Q["cpu.max: over quota means throttled"]
    LM -->|memory| X["memory.max: cannot reclaim means OOM kill"]
    RQ --> C["QoS class"]
    LM --> C
    C --> O["oom_score_adj: who the kernel kills first"]
```

**Invariant:** *limits are ceilings enforced on one container; requests are claims that matter when choosing a node or when something is scarce.*

#### QoS classes: a label computed from your numbers

A **QoS (Quality of Service) class** is a label Kubernetes gives each Pod when it is created. You do not write it yourself.

| Class | Rule | Plain reading |
| --- | --- | --- |
| `Guaranteed` | **Every** container has CPU and memory requests and limits, and each request equals its limit | "What I claim is all I use" |
| `BestEffort` | **No** container has any CPU or memory request or limit | "I claim nothing" |
| `Burstable` | Everything else | "I claim some, and may use more" |

One shortcut to know: if you write a limit but no request, and the cluster supplies no other default, the request is copied from the limit.

#### Two different ways to die for memory

**1. The container hits its own limit.** The kernel kills it at `memory.max`, and the kubelet (the node's agent) restarts it according to the Pod's restart policy. The Pod stays where it is. The node may have plenty of free memory.

**2. The whole node runs short.** This triggers **node-pressure eviction**: the kubelet ends entire Pods to get memory back. By default it acts when available memory on a Linux node drops below 100Mi. It chooses victims in this order: [github](https://github.com/kubernetes/website/blob/main/content/en/docs/concepts/scheduling-eviction/node-pressure-eviction.md)

1. Is the Pod using **more than it requested**? Those go first.
2. Among them, lower **Pod priority** goes first. Priority is a separate importance number, equal for all Pods in this unit.
3. Then, the Pod **furthest above its request** goes first.

The kubelet does not use the QoS class to decide this order. The class is only a good hint: a `BestEffort` Pod requested zero, so any use is above its request. [github](https://github.com/kubernetes/website/blob/main/content/en/docs/concepts/scheduling-eviction/node-pressure-eviction.md)

**Backstop:** if memory runs out faster than the kubelet can react, the kernel's OOM killer acts. It combines each process's memory use with an adjustment called `oom_score_adj` (higher means killed sooner). The kubelet sets this to -997 for Guaranteed, 1000 for BestEffort, and a value in between for Burstable that falls as the memory request grows. [github](https://github.com/kubernetes/website/blob/main/content/en/docs/concepts/scheduling-eviction/node-pressure-eviction.md)

| What you see | Meaning | What survives |
| --- | --- | --- |
| Container reason `OOMKilled`, restart count rises | A kernel OOM kill (own limit or node-wide) | The Pod |
| Pod status `Failed`, reason `Evicted` | The kubelet reclaimed node resources | Nothing; a Deployment creates a replacement Pod |

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: three Pods on one node

The node has 4 cores and 4 GiB (4096 Mi). Each Pod has one container.

| Pod | Requests (CPU, memory) | Limits (CPU, memory) |
| --- | --- | --- |
| `api` | 100m, 128Mi | 500m, 256Mi |
| `db` | 1, 1Gi | 1, 1Gi |
| `batch` | none | none |

**Step 1: classify.**  
`db` has all four values with request equal to limit, so it is `Guaranteed`. `batch` has none, so it is `BestEffort`. `api` has values but they differ, so it is `Burstable`.  
*Why first:* the class follows from the manifest alone, before anything runs.

**Step 2: `api` wants 2 cores while the node is idle.**  
Two busy threads share one quota of 50 ms. Running side by side, they spend it in 25 ms of real time, then both wait 75 ms for the next period.  
*Why:* `cpu.max` counts CPU time used by the whole group. Idle cores elsewhere do not refill it. Users see latency spikes, not a crash.

**Step 3: `api` memory grows.**  
At 200 Mi nothing happens: that is above the request but below the limit. When it needs to pass 256 Mi, the kernel first tries to reclaim memory. If that fails, it kills a process in the container, and the kubelet restarts the container.  
*Why:* only `memory.max` is a ceiling here.

**Step 4: the node runs short.**

| Consumer | Using | Requested | Above request |
| --- | --- | --- | --- |
| `batch` | 1500 Mi | 0 | **1500 Mi** |
| `api` | 200 Mi | 128 Mi | **72 Mi** |
| `db` | 900 Mi | 1024 Mi | none |
| Everything else on the node | 1410 Mi | not applicable | not applicable |

Available memory is 4096 − 4010 = **86 Mi**, below 100 Mi. `batch` and `api` exceed their requests. `batch` exceeds by more, so it is evicted first. That brings available memory to about 1586 Mi, so eviction stops.  
*Why `api` survives:* removing one Pod was enough.

**Step 5: what if the spike were too fast for the kubelet?**  
The kernel would use these adjustments: `db` = −997, `api` ≈ 1000 − (1000 × 128 / 4096) ≈ 969, `batch` = 1000.  
`batch` is again the most exposed, and `db` the least.

#### Faded example: you finish the steps

A new Pod, `report`, has requests of `200m` CPU and `300Mi` memory, a memory limit of `600Mi`, and **no CPU limit**.

> [!question] Fill the three blanks
>
> 1. `report` is not `Guaranteed` because it has no CPU limit and its memory values differ. Its class is **____**.
> 2. `memory.max` is 629145600. The file `cpu.max` reads **____** `100000`.
> 3. The node runs short while `report` uses 280 Mi, `api` uses 200 Mi, and `db` uses 900 Mi. The first Pod evicted is **____**, because ____.

> [!check]- Answer & Why
>
> 1. **`Burstable`.** It has some requests or limits but does not meet the `Guaranteed` rule.
> 2. **`max`.** With no CPU limit there is no quota, so it can use idle cores. It still has a `cpu.weight` from its request for times of contention.
> 3. **`api`.** It is 72 Mi above its request. `report` uses more memory in total, but it is 20 Mi *below* its request, and `db` is below too. The ranking asks "above your claim?" before "how big are you?". Evicting `api` frees only 200 Mi, and the kubelet continues down the ranking if that is not enough.

#### Misconception repair 1: "A request caps how much a container may use"

It does not. In Step 3, `api` used 200 Mi with a 128 Mi request and nothing stopped it. In Step 2, it used up to 500m with a 100m request. With no CPU limit, it could have used every idle core.

For CPU, a request works more like a **floor under contention**: it sets your weight when everyone wants to run at once. The exact split follows the `cpu.weight` values, so treat request ratios as an estimate.

#### Misconception repair 2: "A memory request physically sets aside RAM"

It does not. No RAM is allocated or fenced off when the Pod starts. `db` requested 1024 Mi but uses 900 Mi, and other processes can use the remaining 124 Mi.

The reservation is **bookkeeping**: the scheduler counts that memory as spoken for when choosing where to put Pods. You can check the kernel side with `kubectl exec api -- cat /sys/fs/cgroup/memory.min`. On default settings, expect `0`, meaning no hard protection.

**Where this changes:** an administrator can turn on kubelet memory protection through a feature called Memory QoS. The default configuration leaves protection off. When configured, the kernel protects requested memory from being reclaimed, to a degree that depends on the policy and class. Even then, it does not fill or pre-allocate that RAM. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> Container P is OOM killed while its node has gigabytes free. Container Q, on another node, uses five times its memory request for a week and is never touched. How can both be correct behavior?

> [!check]- Answer & Why  
> P reached **its own** `memory.max`, set from its limit, and the kernel could not reclaim enough. Free memory elsewhere on the node does not raise that ceiling.
>
> Q's request is not a ceiling. It is below any limit it has, and its node never ran short. Being above the request only raises Q's **risk** if eviction or a node-wide OOM happens.

> [!question] 2. Apply it to a new service  
> A model-serving Pod called `ranker` has one container:
>
> - requests: `200m` CPU, `512Mi` memory
> - limits: `400m` CPU, `2Gi` memory
>
> It normally uses 1.5 Gi. It has one busy thread, and each prediction needs 100 ms of CPU time. A neighbor Pod uses 2 Gi and requested 2 Gi.
>
> (a) Starting at the beginning of a CPU period with a fresh quota, how long does one prediction take?  
> (b) The node runs short. Which of the two is evicted first?  
> (c) Rewrite the resources to remove both problems, and name the cost.

> [!check]- Answer & Why  
> **(a) About 220 ms.** The quota is 40 ms per 100 ms. The thread runs 40 ms, waits, runs 40 ms, waits, then runs the last 20 ms. It finishes at 200 + 20 = 220 ms. Average CPU use can look modest while individual requests are slow.
>
> **(b) `ranker`.** It is 1024 Mi above its request. The neighbor uses more memory but is not above its request.
>
> **(c)** One sound choice:
>
> 
>
```yaml
resources:
  requests: { cpu: "1", memory: 2Gi }
  limits:   { cpu: "1", memory: 2Gi }
```
>
> The single thread now fits within its quota, so a prediction can take about 100 ms if it gets a core. Normal usage is below the request, so `ranker` ranks behind Pods that exceed theirs. The Pod becomes `Guaranteed`.
>
> **Cost:** a full core and 2 Gi are booked even when unused, so fewer Pods fit on each node. `Guaranteed` also does not prevent an OOM kill if the container passes 2 Gi.

---

### Retention Anchors

**Core primitives**

- **Request:** a claim, used for node choice, CPU weight, and memory ranking.
- **Limit:** a ceiling, enforced through `cpu.max` and `memory.max`.
- **QoS class:** `Guaranteed`, `Burstable`, or `BestEffort`, computed from the two above.

**Causal edges**

- Over the CPU limit → **throttled**.
- Cannot stay within the memory limit → **OOM killed**, container may restart.
- Node short of memory → **evicted**, Pods above their requests first.
- Kernel acts before the kubelet → `oom_score_adj` influences **which process dies**.

**Boundary conditions**

- `Guaranteed` is not immunity. Its own limits still apply, and it can still be evicted if the node is in serious enough trouble.
- Higher Pod priority can change the eviction order.
- Shortages of disk space or process IDs are ranked differently from memory.
- Resources can also be set once for a whole Pod (`spec.resources`), a feature that is stable since Kubernetes v1.38. When set for CPU or memory, those values determine the class. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)

**Next:** how the scheduler uses requests to pick a node.
