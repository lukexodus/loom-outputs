## Releasing New Models Safely

### Advance Organizer

**Domain position.** You can package a model server, set a service level objective (SLO) for it, and alert when that objective is at risk. This unit combines those skills to replace the model in a live service whose graphics processing units (GPUs) are all busy.

**Prerequisite refreshers**

- **Rollouts and graceful termination:** Kubernetes replaces pods in controlled steps, can return to an earlier pod template, and gives a stopping pod time to finish its work.
- **Burn-rate alerting:** burn rate is the observed fraction of bad events divided by the fraction the SLO allows, so a burn rate of 1 spends the error budget exactly on schedule.
- **Cold start:** a new model server must be scheduled, pull its image, obtain and load its weights, and warm up before it can serve.
- **Model-serving SLOs:** a request counts as good only if it meets the stated conditions, such as completing successfully with a short enough time to first token (TTFT).

**Terms used throughout**

| Term | Meaning |
| --- | --- |
| Replica | One running copy of the server. Here each replica is one pod using one GPU. |
| $N$ | Number of replicas, equal to the number of GPUs (no spare). |
| $\lambda$ | Arrival rate: requests per second reaching the service. |
| $c$ | Capacity of one replica: the highest request rate it sustains while still meeting the SLO, measured by a load test. |
| Promote | Give the new version more replicas and traffic. |
| Roll back | Return replicas and traffic to the old version. |

**Problem solved.** A new model can fail in ways that appear only under real traffic. You need to expose it to a limited share of users, judge it against the SLO, and get the old version back, all without an extra GPU.

### Entry Prediction

> [!question] Predict before reading  
> A Deployment has 2 replicas on 2 nodes. Each node has 1 GPU, and each pod requests 1 GPU. The update strategy is the default: `maxSurge: 25%`, `maxUnavailable: 25%`. You change the server image to a new model.
>
> What happens? (a) The pods are replaced one at a time. (b) Both old pods are removed, then both new pods start. (c) Nothing gets replaced.

> [!check]- Answer & Why  
> **(c).** Kubernetes rounds `maxSurge` **up** and `maxUnavailable` **down**. With 2 replicas, 25% is 0.5, so surge becomes 1 and unavailable becomes 0.
>
> The controller may create 1 extra pod but may not remove an old pod until a new one is available. The extra pod needs a GPU, none is free, so it stays `Pending`. The old pods keep serving.
>
> After `progressDeadlineSeconds` (600 seconds by default) the Deployment reports the rollout as failed. It does **not** roll back by itself.

### Concrete-to-Abstract Model

#### The grounded case

A chat service runs model version `v1`.

| Fact | Value |
| --- | --- |
| GPUs and replicas | $N = 4$, no spare, no way to add one |
| Capacity of a `v1` replica | $c_{old} = 4$ requests/s |
| Traffic before 09:00 | $\lambda = 8$ requests/s |
| Traffic from 09:00 (peak) | $\lambda_{peak} = 14$ requests/s |
| SLO | 99% of requests over 30 days complete successfully **and** have TTFT of at most 1 s |

Version `v2` is ready to release. Its capacity is unknown.

#### Concept 1: Versioned model artifacts

A model's behavior depends on more than its weights. A **versioned model artifact** is a release recorded as a set of exact, unchangeable references to everything that shapes its behavior.

```yaml
# Our own release record (not a Kubernetes object)
release: chat-v2
weights_revision: "<full commit hash>"      # not "main" or "latest"
tokenizer_revision: "<full commit hash>"    # turns text into tokens
chat_template_sha256: "<hash>"              # how messages are wrapped into one prompt
generation_defaults_sha256: "<hash>"        # e.g. temperature, stop tokens
server_image: "registry.example.com/infer@sha256:<digest>"
server_args: ["--max-context=8192"]         # illustrative flag
```

The reason is rollback. `kubectl rollout undo` restores an earlier **pod template**. It cannot restore files that the template only names loosely. If the old template says "load `chat/main`" and `main` now points to the new weights, the rolled-back pod loads the new model.

**Invariant:** a rollback restores only what the version pins.

#### Concept 2: Canary release

A **canary release** sends a small, controlled share of real requests to the new version while the old version (the **baseline**) keeps serving the rest. Both are measured on the same indicators over the same period. The result decides whether to promote or roll back.

With no spare GPU, the canary's GPU must come from the baseline.

```mermaid
flowchart LR
    U["Users: 8 req/s"] --> R["HTTPRoute splits each request"]
    R -->|"95%"| S1["Service chat-v1"]
    R -->|"5%"| S2["Service chat-v2"]
    S1 --> A["v1 pod on GPU 1"]
    S1 --> B["v1 pod on GPU 2"]
    S1 --> C["v1 pod on GPU 3"]
    S2 --> D["v2 canary pod on GPU 4"]
    R -.->|"request outcomes labeled by version"| P["Prometheus"]
    P -.->|"trigger fires: set v2 share to 0"| R
```

Before taking that GPU, check that the remaining replicas can carry the current traffic:

$$
(N-1)\times c_{old} \ge \lambda
$$

- Before 09:00: $3 \times 4 = 12 \ge 8$. Safe.
- At peak: $3 \times 4 = 12 < 14$. Unsafe.

A canary also has to answer two different questions:

1. **Is it broken?** A small share, such as 5%, answers this while limiting the harm.
2. **Can it carry peak load?** After promotion, each replica must handle $\lambda_{peak}/N = 14/4 = 3.5$ requests/s. At 5% of 8 requests/s, the canary receives only 0.4 requests/s, so it proves nothing about 3.5.

To answer question 2 off-peak, give the single canary 3.5 of the 8 requests/s:

$$
\text{canary share} = \frac{3.5}{8} \approx 44\%
$$

The three baseline replicas then receive 4.5 requests/s, or 1.5 each.

#### Concept 3: Rollback under tight GPU capacity

With spare GPUs, you can leave the old pods running and switch traffic back instantly. Without spares, each old replica you replaced is **gone**, and getting it back costs a drain plus a cold start.

For one replica, with `v1` weights still cached on the node:

| Rollback action | Duration | Capacity effect |
| --- | --- | --- |
| Set the `v2` traffic share to 0 | Seconds | Users stop receiving new `v2` responses |
| Drain and delete the `v2` pod | Up to 2 min | GPU becomes free |
| Cold-start a `v1` pod | 4 min | Fourth replica returns |

Replacing all 4 replicas back, one at a time, takes $4 \times (2+4) = 24$ minutes. If the `v1` weights had to be downloaded again and a cold start took 15 minutes, it would take $4 \times 17 = 68$ minutes.

So a rollback has a **deadline**. It must finish before traffic rises to a level that fewer than $N$ replicas cannot carry:

$$
t_{decide} + t_{rollback} + \text{margin} \le t_{peak}
$$

#### The abstract model

A release with no spare GPU is safe only when all four statements hold.

| Invariant | Question it answers |
| --- | --- |
| Every part of both versions is pinned | Can I get exactly the old behavior back? |
| $(N-1)c_{old} \ge \lambda$ during the change | Can I afford to remove a replica? |
| Canary tested at $\lambda_{peak}/N$ or higher | Will the new version survive the peak? |
| Rollback finishes before the peak | Can I still retreat in time? |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: upgrade `v1` to `v2`

**Step 1: Pin and pre-cache.** Record both release records. Copy the `v2` weights to all four GPU nodes and keep the `v1` weights there.

*Why:* downloading needs no GPU, so it should not consume release time. Keeping `v1` cached keeps rollback short.

**Step 2: Create the canary with zero replicas.** This excerpt omits probes and the weight volume mount.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: chat-v2}
spec:
  replicas: 0
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
  selector:
    matchLabels: {app: chat, version: v2}
  template:
    metadata:
      labels: {app: chat, version: v2}
    spec:
      terminationGracePeriodSeconds: 150
      containers:
        - name: server
          image: registry.example.com/infer@sha256:<digest>
          args: ["--model-dir=/models/chat/<commit-hash>"]
          resources:
            limits:
              nvidia.com/gpu: 1
```

`chat-v2` has its own Service. The existing `chat-v1` Deployment and Service are assumed to select `version: v1`. The route names both Services:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: chat}
spec:
  parentRefs: [{name: public-gateway}]
  rules:
    - backendRefs:
        - {name: chat-v1, port: 8000, weight: 100}
        - {name: chat-v2, port: 8000, weight: 0}
```

*Why:* here `weight` means a relative **traffic share** and has nothing to do with model weights. Separate Deployments let you set replica counts and traffic shares independently, which a single rolling update cannot do.

**Step 3: Write the rollback trigger before releasing.** The SLO allows 1% bad requests. Roll back if **any** of these occurs:

| Trigger | Condition |
| --- | --- |
| Canary SLO | Burn rate above 6 (more than 6% bad) in both the 10-minute and 2-minute windows, with at least 200 requests in 10 minutes |
| Correctness | Any required test prompt fails |
| Server health | Canary restarts, runs out of GPU memory, or reports a device fault |
| Baseline harm | `v1` also crosses the burn threshold after losing a GPU |
| Deadline | Promotion is not complete by 08:20 |

```promql
(1 - sum(rate(gen_requests_good_total{version="v2"}[10m]))
     / sum(rate(gen_requests_total{version="v2"}[10m]))) > 6 * 0.01
and
(1 - sum(rate(gen_requests_good_total{version="v2"}[2m]))
     / sum(rate(gen_requests_total{version="v2"}[2m]))) > 6 * 0.01
and
sum(increase(gen_requests_total{version="v2"}[10m])) >= 200
```

The two counter names are examples that your gateway or application would need to export. Count at the gateway, so that requests to a hung server still appear as bad when they time out.

*Why each choice:*

- **Filter to `version="v2"`.** A service-wide average hides the canary. If `v1` is 0.5% bad and a canary with a 5% share is 40% bad, the total is $0.95(0.5\%) + 0.05(40\%) \approx 2.5\%$. That is a burn rate of only 2.5, while the canary's own burn rate is 40.
- **Require 200 requests.** A percentage from a handful of requests swings too widely to act on.
- **Use two windows.** The longer one shows the problem is sustained, and the shorter one shows it is still happening.
- **Set a deadline of 08:20.** A full 24-minute rollback would finish at 08:44, leaving 16 minutes before the peak.

The threshold of 6, the windows, and the sample minimum are design choices for this service, not universal constants.

**Step 4: Free one GPU, then start the canary.**

```bash
kubectl scale deployment/chat-v1 --replicas=3
kubectl get pods -l app=chat,version=v1 --watch   # wait until the stopping pod disappears
kubectl scale deployment/chat-v2 --replicas=1
kubectl rollout status deployment/chat-v2 --timeout=10m
```

*Why:* a terminating pod still holds its GPU until it has stopped. The route already sends 100% to `v1`, and three replicas can carry 8 requests/s.

**Step 5: Test before any user traffic.** Send a fixed set of prompts with checkable answers to the `chat-v2` Service from inside the cluster. Check, for example, that requested JSON parses, known facts and sums are correct, and responses stop where they should.

*Why:* a server can return HTTP 200 with useless text.

**Step 6: Shift 5%, then 44%.** Apply the route with shares 95/5, observe, then apply 56/44. Advance only if the canary is at most 1% bad over the step, has at least 200 requests, and no trigger has fired. Between 1% and 6% bad, hold and investigate without promoting.

**Observed run**

| Time | State | Evidence | Decision |
| --- | --- | --- | --- |
| 07:00 | `v1` scaled to 3 | Old pod drains | Wait |
| 07:06 | Canary ready | Test prompts pass by 07:12 | Shift 5% |
| 07:42 | 5% step complete | 720 requests, 0.4% bad | Shift 44% |
| 07:46 | 44% load | Waiting queue grows; 18% bad in both windows | **Roll back** |

Here `v2` uses more memory per replica, leaving less room for the KV cache (the per-request working memory). It runs fewer requests at once, so under load they queue and TTFT rises. The 5% step could not show this.

**Step 7: Roll back.** Apply the route with shares 100/0 first, then:

```bash
kubectl logs deployment/chat-v2 > chat-v2-canary.log   # evidence disappears with the pod
kubectl scale deployment/chat-v2 --replicas=0
kubectl get pods -l app=chat,version=v2 --watch        # wait until gone
kubectl scale deployment/chat-v1 --replicas=4
kubectl rollout status deployment/chat-v1
```

*Why this order:* stop user harm first, release the GPU second, restore capacity third, and diagnose afterward. The rollback finishes near 07:52, well before 09:00.

**If the 44% step had passed**, you would replace the remaining replicas one at a time. The rule is to **move traffic away before removing a replica, and add traffic only after its replacement is Ready.**

| Before removing a `v1` pod, set `v2` share to | After the new `v2` pod is Ready, set share to |
| --- | --- |
| 33% (ready: 2 `v1`, 1 `v2`) | 50% |
| 67% (ready: 1 `v1`, 2 `v2`) | 75% |
| 100% (ready: 0 `v1`, 3 `v2`) | 100%, now on 4 replicas |

#### Faded practice

A second service has $N = 6$, $c_{old} = 5$, $\lambda = 18$ before 10:00, and $\lambda_{peak} = 27$. Draining takes 3 minutes and a cached cold start takes 5.

> [!question] Complete steps 2 to 4
>
> 1. *(Done for you)* Removing one replica leaves $5 \times 5 = 25 \ge 18$, so a canary is affordable.
> 2. What traffic share tests the canary at peak per-replica load?
> 3. What load does each baseline replica carry then?
> 4. With a 15-minute margin, what is the latest time to begin a rollback of all six replicas?

> [!check]- Answer & Why  
> 2. Each replica must carry $27/6 = 4.5$ requests/s at peak. The share is $4.5/18 = 25\%$. A share based only on replica count, $1/6 \approx 17\%$, would give the canary 3 requests/s and leave the peak untested.  
> 3. The baseline receives $18 - 4.5 = 13.5$ requests/s across 5 replicas, or $2.7$ each. This is below 5, so the test does not overload the baseline.  
> 4. A full rollback takes $6 \times (3+5) = 48$ minutes. With the margin, $10{:}00 - 48 - 15 = 08{:}57$. After that, you can no longer promise to restore the whole fleet before the peak.

#### Misconception repair 1: "A default rolling update always makes progress"

With every GPU occupied, the outcome depends on the replica count.

| Replicas | Surge (rounded up) | Unavailable (rounded down) | Result |
| --- | --- | --- | --- |
| 1, 2, or 3 | 1 | 0 | **Stalls:** new pod stays `Pending` |
| 4 | 1 | 1 | Progresses by giving up 1 old replica |
| 8 | 2 | 2 | Progresses by giving up 2 old replicas |

Progress, when it happens, is paid for with serving capacity. For the 4-replica chat service at peak, a default rollout would leave 3 ready replicas and 12 requests/s of capacity against 14 requests/s of demand. Setting `maxSurge: 0, maxUnavailable: 1` prevents the stall, but it does not make the capacity loss affordable.

#### Misconception repair 2: "If the new server starts, the new model is good"

A readiness probe answers only the question it was written to ask, usually "can this server respond now?"

| Failure | Why startup checks can miss it | What catches it |
| --- | --- | --- |
| Wrong chat template | The server returns fluent or garbled text with HTTP 200 | Test prompts |
| Larger memory use per replica | One probe request fits easily | Canary at peak per-replica load |
| Slower decoding | A short probe finishes quickly | Time per output token on real requests |
| Worse answers on your tasks | No error is raised | Task-specific test prompts |

A canary reduces risk but cannot prove a model correct. It detects only what your indicators and test prompts measure.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Causal explanation  
> A canary at 5% traffic is healthy for an hour. The team promotes it, and the service misses its SLO at the daily peak. Explain how both observations can be true.

> [!check]- Answer & Why  
> At 5%, the canary's request rate may be far below the rate each replica faces after promotion at peak. With little work, requests do not queue and the KV cache does not fill. If the new version's capacity is below $\lambda_{peak}/N$, its queue grows only once load reaches that level. Arrivals then exceed completions, TTFT rises, and requests become bad. The 5% step tested whether the version was broken, not whether it had enough capacity.

> [!question] 2. Transfer: plan and decide  
> A code-completion service has 3 replicas on 3 single-GPU nodes. $c_{old} = 6$, night traffic is 9 requests/s, and peak is 15. A colleague proposes changing the model name in the Deployment, keeping the default strategy, and using `kubectl rollout undo` if needed. The template loads the revision `main`.
>
> Draft a safer plan. Then decide what to do if, at your larger canary step, the canary is 9% bad in both windows over 3,000 requests, while the baseline is 0.4% bad. The SLO allows 1% bad.

> [!check]- Answer & Why  
> **Faults in the proposal**
>
> - With 3 replicas, the default gives surge 1 and unavailable 0, so the rollout stalls with a `Pending` pod.
> - `main` can change, so undoing the template may not restore the old model.
> - Nothing tests output quality, peak capacity, or an SLO trigger.
>
> **Plan**
>
> 1. Pin both releases to hashes and digests, and cache both on all nodes.
> 2. At night, confirm $2 \times 6 = 12 \ge 9$. Remove one old replica and wait for it to stop.
> 3. Start the canary and run test prompts before sending user traffic.
> 4. Send a small share, then enough to reach $15/3 = 5$ requests/s: $5/9 \approx 56\%$. The baseline then carries about 2 requests/s per replica.
> 5. Before starting, set a canary-only burn trigger with a sample minimum, and a deadline that allows all three replicas to be restored before the peak.
>
> **Decision: roll back.** The canary burn rate is $9\%/1\% = 9$, above a threshold of 6 (or your stated equivalent). The healthy baseline points to `v2` or its configuration rather than a service-wide problem. Set its share to 0, save logs, delete the pod, then restore the third old replica.
>
> The service-wide bad fraction would be about $0.44(0.4\%) + 0.56(9\%) \approx 5.2\%$. A service-wide threshold of 6% would miss this, even with more than half the traffic on the canary.

> [!question] 3. Boundary transfer  
> Traffic is now a constant 11 requests/s, all day, with $N = 3$ and $c_{old} = 5$. Can you run the canary under the same SLO? What are your options?

> [!check]- Answer & Why  
> Not without breaking the capacity condition: $2 \times 5 = 10 < 11$. Removing a replica makes demand exceed capacity, so the queue grows regardless of how good `v2` is.
>
> You can postpone, obtain a temporary GPU, or explicitly accept reduced service during a window: shed some requests or use a fallback, and count the cost against the error budget. Changing `maxSurge` or `maxUnavailable` changes which pods move, but it creates no capacity.

### Retention Anchors

**Core primitives**

- **Versioned model artifact:** weights, tokenizer, template, settings, server image, and flags, each pinned exactly.
- **Canary release:** real traffic split between old and new, judged by version on the same indicators.
- **Rollback under tight capacity:** remove traffic, free the GPU, then cold-start the old version.

**Causal edges**

- No free GPU → surge pod stays `Pending` → rollout stalls if nothing may be removed.
- Replica removed → less capacity → queue growth if $\lambda$ exceeds what remains.
- Small canary share → low per-replica load → capacity problems stay hidden.
- Canary mixed into a service-wide average → bad fraction diluted → trigger fires late or never.
- Mutable model reference → template rollback may load different files.
- Longer cold start → earlier rollback deadline.

**Boundary conditions**

- With $N = 1$ and no spare GPU, you cannot run old and new side by side. Expect downtime or use a fallback.
- If no period satisfies $(N-1)c_{old} \ge \lambda$, this method requires extra capacity or deliberate load shedding.
- The capacity formulas assume identical GPUs, one per replica, and evenly balanced requests.
- An off-peak test can mislead if peak requests have longer prompts or outputs than off-peak ones.
- With very low traffic, the sample minimum may not be reached before the deadline. Do not treat missing evidence as a pass.
- Per-request splitting can send turns of one conversation to different versions. If users would notice, keep each conversation on one version.
- If the new version changes something outside the server, such as the request format clients must send, restoring pods alone may not restore the service.
