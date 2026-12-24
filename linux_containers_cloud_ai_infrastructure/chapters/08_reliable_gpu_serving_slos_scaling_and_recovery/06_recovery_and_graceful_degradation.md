## Recovery and Graceful Degradation

> **[Inference] This label covers the whole unit.** The scenarios, numbers and design rules below are my own teaching constructions and reasoning, not measurements of a real system. Statements with citations come from sources I checked. Test any server-specific behavior on your own stack.

### Advance Organizer

**Where you are.** You can route requests across GPU replicas and detect that something has broken. This unit covers what happens next.

**Refreshers**

- **Rollouts and termination:** Kubernetes replaces pods gradually, and each old pod gets a warning signal (SIGTERM) before a forced kill (SIGKILL).
- **Drains and disruption budgets:** a *drain* moves pods off a node, and a PodDisruptionBudget (PDB) limits how many may be taken down on purpose at once.
- **Routing:** a router sends each request to a replica based on signals such as health and load.
- **Detection:** a crashed server has exited, while a hung server is still running but makes no progress.

**Also needed, from earlier**

- A retry is safe only when repeating the work does no harm (ch00.it13).
- Your *error budget* is the amount of failure your service level objective (SLO) allows (ch06.it06).

**The problem.** Failures will happen. You want to limit how many users are hurt, and to know in advance who or what repairs each failure.

**Order of ideas:** draining (planned stops) → bounded retries (one failed request) → fallbacks and shedding (too little capacity) → redundancy (surviving the loss of many things at once).

**Four questions to ask about every failure**

1. What do users see?
2. What recovers automatically?
3. What needs a human?
4. How much error budget does it spend?

> [!question] Entry Prediction  
> A chat service has 4 replicas, all on one GPU node. The router retries every failed request up to 3 times. The node loses power. What do users see, and do the retries help?

> [!check]- Answer & Why  
> Every request fails until replicas are running somewhere else. Four replicas on one node share one power supply, so they fail together. Retries have no healthy place to go, and they add traffic: up to 3 retries means up to 4 attempts per request.

---

### Concrete-to-Abstract Model

#### The running case (hypothetical)

| Quantity | Value |
| --- | --- |
| Traffic | 10 requests/s |
| One replica can serve, within SLO | 4 requests/s |
| Replicas deployed | 4, on 4 separate nodes |
| Average generation time | 8 s |
| SLO | 99.5% of requests complete successfully over 30 days |

First find the budget.

- Requests in 30 days: $10 \times 86{,}400 \times 30 = 25{,}920{,}000$
- Error budget: $0.5\% \times 25{,}920{,}000 = 129{,}600$ failed requests

Then find how many requests are *in flight* (started but not finished). Little's law gives $10 \times 8 = 80$, or about 20 per replica.

You need $10 / 4 = 2.5$, rounded up to **3 replicas**. The fourth is a spare.

#### Idea 1: Draining long-running requests

**Draining a replica** means: stop giving it new requests, let the current ones finish, then exit. It is like a shop that locks the door but serves the people already inside.

Generation makes this harder than for a short web request, because one answer can stream for many seconds.

Kubernetes facts that matter here:

- The default grace period is 30 seconds. A *preStop* hook is a step that runs before SIGTERM, and its time comes out of that same period. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)
- A terminating pod's endpoint is marked not ready, so load balancers stop using it for regular traffic. [kubernetes](https://www.kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/)
- [Inference] Routers take a moment to learn this, so a short preStop wait covers the gap.

**Worked example.** The longest wait for a first token is 5 s. Answers are capped at 1,000 tokens, and each token takes at most 0.03 s.

1. Longest request: $5 + 1000 \times 0.03 = 35$ s. *Why:* the drain must outlast the slowest request you allow.
2. Add a 10 s preStop wait. *Why:* requests may still arrive while routers update.
3. Add a 5 s margin. *Why:* real timings vary.
4. Grace period: $10 + 35 + 5 = 50$ s.

| Time | With 30 s grace | With 50 s grace |
| --- | --- | --- |
| 0 s | preStop starts | preStop starts |
| 10 s | SIGTERM; last request accepted | SIGTERM; last request accepted |
| 30 s | **SIGKILL; stream cut** | still generating |
| 45 s |  | last request finishes |
| 50 s |  | deadline, already exited |

```yaml
# Pod spec fragment
terminationGracePeriodSeconds: 50
containers:
  - name: model-server
    lifecycle:
      preStop:
        exec:
          command: ["sleep", "10"]   # the image must contain `sleep`
```

**Boundary conditions**

- Draining helps with *planned* stops such as rollouts and node drains. A power cut gives no time to drain.
- Without an output cap, there is no longest request to plan for.
- The server must keep generating after SIGTERM. I cannot verify this for your inference server, so send SIGTERM during a long request and watch.

#### Idea 2: Bounded retries

A **bounded retry** is a retry with hard limits. [Inference] A sensible policy for generation requires all of these:

| Limit | Why |
| --- | --- |
| No output has reached the user yet | A half-delivered answer cannot be silently restarted |
| The error is likely temporary and tied to one replica | A bad request fails the same way everywhere |
| At most 1 retry, on a different replica | Caps the extra load per request |
| Retries stay under a set share of traffic (a *retry budget*) | Caps the extra load across the whole service |
| Time remains before the overall deadline | A late answer is useless |
| Wait with backoff and jitter | Stops clients retrying in step |
| Only one layer retries | Stops attempts multiplying |

[Inference, based on observed patterns of sampled text generation] When a model picks tokens with randomness, a second attempt can produce different text. You therefore cannot safely glue it onto half of the first answer.

Google's published approach, as summarized by a secondary source, limits each request to three attempts and lets a client retry only while retries stay below 10% of requests. The "1 retry" in the table is a stricter choice for expensive GPU work. [ndthuan](https://ndthuan.com/retry-storms-backoff-jitter-retry-budgets/)

**Worked example: all replicas failing, 10 requests/s**

- 3 attempts per request, no budget: $10 \times 3 = 30$ attempts/s
- With a 10% retry budget: at most $10 \times 1.1 = 11$ attempts/s

#### Idea 3: Fallbacks and load shedding

When capacity is short, choose what gets worse.

- A **fallback** is a prepared, reduced way to answer: a smaller model, a shorter output cap, a stored answer, or a clear "try again later" page.
- **Load shedding** is rejecting some requests quickly at the door, so the accepted ones still succeed.

**Worked example.** Suppose only 2 replicas survive for 10 minutes. Capacity is $2 \times 4 = 8$ requests/s against 10 arriving.

| Choice | Users see | Failed requests | Budget spent |
| --- | --- | --- | --- |
| Accept everything | Queues grow, many time out | Depends on timeouts | Can be large |
| Shed 2 requests/s | 1 in 5 rejected quickly | $2 \times 600 = 1{,}200$ | $1{,}200 / 129{,}600 \approx 0.93\%$ |
| Lower the output cap, so each replica serves 5/s (assume measured) | Shorter answers | 0 from capacity | 0 if shorter answers count as success |

The last row has a catch. Your service level indicator (SLI, the measurement behind the SLO) decides what counts as success. Count degraded answers separately, or the dashboard will look healthy while users get less.

**Boundary condition:** a fallback that needs the same GPUs or the same zone as the main path can fail along with it.

#### Idea 4: Redundancy across failure domains

A **failure domain** is a group of things that one cause can break together. Examples are a GPU, a node, or an availability zone. **Redundancy** means enough spare capacity *outside* the broken domain.

```mermaid
flowchart TD
    R["Router"]
    subgraph ZA["Zone A"]
        subgraph N1["Node 1"]
            P1["Replica 1"]
        end
        subgraph N2["Node 2"]
            P2["Replica 2"]
        end
    end
    subgraph ZB["Zone B"]
        subgraph N3["Node 3"]
            P3["Replica 3"]
        end
        subgraph N4["Node 4"]
            P4["Replica 4"]
        end
    end
    R --> P1
    R --> P2
    R --> P3
    R --> P4
```

Losing Node 1 removes one replica and leaves 3, which is enough. Losing Zone A removes two and leaves 2, which is **not** enough.

**The invariant (the rule that must stay true):**

$$
\text{replicas left after losing the worst domain} \ge \text{replicas needed}
$$

A *topology spread constraint* asks the scheduler to place pods evenly across domains:

```yaml
topologySpreadConstraints:
  - maxSkew: 1                        # zone counts differ by at most 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule  # hard rule; a pod may stay Pending
    labelSelector:
      matchLabels:
        app: chat-model
```

Use a second constraint with `kubernetes.io/hostname` to spread across nodes too.

A PDB does a different job. It limits how many replicas are down at once from voluntary disruptions. It cannot prevent involuntary ones, such as hardware failure, although they count against it. Deleting pods or deployments directly also bypasses it. [kubernetes.io +2](https://kubernetes.io/docs/concepts/workloads/Pods/disruptions)

Check shared dependencies too. If every replica loads weights from storage in one zone, replacement pods elsewhere may be unable to start when that zone fails.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked: one node dies (running case)

Assume detection takes 15 s and every in-flight request on that node had started streaming.

1. **In-flight losses:** about 20. *Why:* 80 in flight across 4 replicas.
2. **New requests sent to the dead replica:** $2.5 \times 15 = 37.5$, about 38. *Why:* it receives a quarter of 10 requests/s until detected.
3. **Without retry:** $20 + 38 = 58$ failures, or $58 / 129{,}600 \approx 0.045\%$ of budget.
4. **With one retry before the first token:** those 38 can succeed elsewhere. About 20 failures remain, or $0.015\%$. This assumes the failure is noticed before each request's deadline.
5. **Remaining capacity:** $3 \times 4 = 12 \ge 10$, so no shedding is needed.

| Question | Answer |
| --- | --- |
| Users see | Some streams cut; possibly a short delay for others |
| Automatic | Router removes the replica and retries safe requests. Kubernetes later evicts the pod (about 5 minutes by default for an unreachable node) and creates a replacement |
| Human | Repair or replace the node; act if the replacement stays Pending for lack of a free GPU |
| Budget | About 0.015% with retry |

The replacement still needs a cold start, so the spare is gone until it is ready.

#### Misconception 1: "Retrying every failed generation improves availability"

It helps only when the failure is brief or local **and** spare capacity exists.

- **Overload:** retries add work to a service that already has too much.
- **Timeouts:** the GPU may already have spent time on the failed attempt, and may still be spending it if the attempt was not cancelled.
- **A request that itself causes a crash** (for example, by exhausting GPU memory): retrying can carry the crash to the next replica.
- **Stacked layers:** client, gateway and application each making 3 attempts gives $3 \times 3 \times 3 = 27$ attempts.

#### Misconception 2: "Several replicas give redundancy"

Put all 4 replicas on one node and let it die for 10 minutes. Failures are about $80 + 10 \times 600 = 6{,}080$, or **4.7%** of the monthly budget. With separate nodes and no retry it was 58. The replica count was the same; the placement differed.

#### Faded: one GPU fails

Traffic is 6 requests/s. Each of 4 replicas serves up to 2 requests/s. Generation averages 10 s. The SLO is 99% over 30 days. One replica's GPU faults and detection takes 20 s. Requests are spread evenly, and all in-flight ones are streaming.

Given: the budget is $1\% \times (6 \times 2{,}592{,}000) = 155{,}520$ failures.

> [!question] Complete the four answers
>
> 1. How many failures occur without retry, and with one safe retry?
> 2. Can the remaining replicas carry the traffic?
> 3. What recovers automatically?
> 4. What needs a human?

> [!check]- Answer & Why
>
> 1. In flight: $6 \times 10 = 60$, so 15 per replica. Arrivals during detection: $1.5 \times 20 = 30$. Without retry there are 45 failures (about 0.029% of budget). With retry there are about 15 (about 0.0096%), because only streams that had already started are unrecoverable.
> 2. Yes. $3 \times 2 = 6$ requests/s, exactly the traffic. There is no headroom left, so any rise or second failure means queueing or shedding.
> 3. An inference-level health check removes the replica from routing, and safe requests are retried.
> 4. Someone must investigate the device, cordon and drain the node, and restore a healthy GPU. Restarting the container may not repair a hardware fault.

#### Faded: should the router retry?

> [!question] Decide for each
>
> - A. Connection refused, nothing sent to the user.
> - B. Stream breaks after 300 tokens.
> - C. "Prompt exceeds the maximum length."
> - D. "Overloaded", and the retry budget is used up.

> [!check]- Answer & Why
>
> - **A: Yes,** once, on another replica, if the deadline allows. Nothing was delivered and the fault looks local.
> - **B: No automatic retry.** Show that the answer was interrupted and let the user choose to regenerate.
> - **C: No.** The request is the problem, so every replica should reject it.
> - **D: No.** Another attempt adds load. Fail quickly and tell the client when to try again.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A service is slightly overloaded. A teammate raises retries from 1 to 5 "to improve the success rate." Explain the chain of events you expect.

> [!check]- Answer & Why  
> Some requests fail because demand exceeds capacity. Each failure now produces more attempts, so demand rises further. Queues lengthen, more requests pass their deadlines, and those produce still more retries. GPU time goes to attempts nobody will receive, so goodput (useful completed work) can fall. The fix is to reduce demand by shedding early and capping retries, or to add capacity.

> [!question] 2. Review a new design  
> A summarization service needs **4 replicas** at peak and runs 4, in one zone, two per node. Answers are capped at 2,000 tokens at up to 0.04 s each, with up to 10 s before the first token. The grace period is the default. Client, gateway and application each make 3 attempts. You have 3 zones available. Use a 10 s preStop wait and a 10 s margin.
>
> Fix the placement, the grace period and the retries. Then: at 5 requests/s with a 99.9% SLO over 30 days, how much budget does a 4-minute total outage spend?

> [!check]- Answer & Why  
> **Placement:** use at least **6 replicas, 2 per zone**, on separate nodes. Losing a zone leaves 4. With 5 replicas spread 2, 2, 1, the worst loss leaves only 3.
>
> **Grace period:** the longest request is $10 + 2000 \times 0.04 = 90$ s. Add 10 s preStop and 10 s margin for **110 s**. The 30 s default would cut long streams.
>
> **Retries:** three layers allow 27 attempts. Pick one layer, allow 1 retry before the first token, add a retry budget, and pass down one overall deadline.
>
> **Budget:** total requests are $5 \times 2{,}592{,}000 = 12{,}960{,}000$, so the budget is 12,960 failures. The outage fails about $5 \times 240 = 1{,}200$ new requests, or **9.3%** of the budget, plus any streams that were in flight.

> [!question] 3. Transfer  
> A server is hung: its process is alive and its port accepts connections, but no tokens appear. Answer the four questions.

> [!check]- Answer & Why
>
> - **Users see:** waiting, then timeouts.
> - **Automatic:** only what your checks can detect. A check that runs a tiny generation can remove the replica from routing (readiness) and, after repeated failures, restart it (liveness). A port check alone would miss this.
> - **Human:** find the cause, especially if it recurs or the restart fails.
> - **Budget:** every affected request that misses its deadline, so it grows with detection time.
>
> **Boundary:** a heavily loaded replica can also be slow to answer a check. Restarting it would remove capacity when you need it most, so use thresholds that separate "busy" from "stuck".

You are ready to move on if you can answer all three without looking back, and can say why each number appears.

---

### Retention Anchors

**Core primitives**

- **Drain:** stop new work, finish current work, exit.
- **Bounded retry:** few attempts, one layer, safe cases only, within a budget and a deadline.
- **Fallback and shedding:** choose what degrades before overload chooses for you.
- **Redundancy:** enough capacity survives the loss of a whole failure domain.

**Causal edges**

- Grace period shorter than the longest request → cut streams.
- Unlimited retries during overload → more load → more failures.
- Replicas sharing a domain → they fail together.
- Faster detection → fewer requests sent to a dead replica → less budget spent.

**Boundary conditions**

- Draining does not help with sudden power or hardware loss.
- Retries cannot create capacity.
- A PDB does not stop hardware failures.
- Spreading across zones does not protect against a region-wide failure or a shared dependency.

**Next:** releasing new models safely (ch08.it07), where the change you make yourself is the possible source of failure.
