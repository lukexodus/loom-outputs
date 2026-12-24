## Chapter 8 Synthesis: Reliable GPU Serving: SLOs, Scaling, and Recovery

The chapter is one loop: **define** what a good request is, **measure** whether users get it, **find** what work is waiting for or what has broken, **act**, and **test** that the action worked.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SLO["SLO: good request = completed and on time"]
    DEM["Demand and request lengths"]
    TEL["Telemetry: where is work waiting?"]
    CAP["Load-tested replica capacity at settings that meet the SLO"]
    ROUTE["Routing: move work between replicas"]
    SCALE["Scaling, warm spares, admission limits"]
    COUNT["Replica count: peak plus promised failures"]
    LEAD["Cold start lead time"]
    FAIL["Failure: crash, hang, memory error, device fault"]
    DET["Detection: probes and inference checks"]
    REC["Recovery: drain, bounded retry, fallback, shed"]
    REL["Release: pinned artifact, canary, rollback"]
    TEST["Game day: predict, inject one fault, abort if unsafe"]

    SLO --> TEL
    SLO --> CAP
    DEM --> TEL
    DEM -->|"length mix changes capacity"| CAP
    CAP --> COUNT
    TEL -->|"one replica waiting, others free"| ROUTE
    TEL -->|"all replicas waiting"| SCALE
    LEAD -->|"limits how fast help arrives"| SCALE
    SCALE --> COUNT
    FAIL --> DET
    DET --> REC
    COUNT -->|"survivors must carry the load"| REC
    LEAD -->|"sets recovery time"| REC
    REL -->|"compared by version"| SLO
    LEAD -->|"sets rollback deadline"| REL
    CAP -->|"can one replica be spared?"| REL
    TEST -->|"challenges detection and recovery"| FAIL
    TEST -->|"judged against"| SLO
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **TTFT** vs **TPOT** | A: the wait before the first output is long | B: output arrives slowly after it starts | You fix queueing when generation is the problem, or the reverse. An average TPOT can also hide a freeze. |
| **Throughput** vs **goodput** | A: you ask how much work the system does | B: you ask how much finished acceptably and on time | Bigger batches look like a win while users miss their targets. |
| **Busy** vs **saturated** | A: the GPU shows activity | B: work is waiting | You add GPUs because of a high reading, or miss a CPU bottleneck because GPU activity is low. |
| **Load-aware routing** vs **prefix affinity** | A: request costs vary and queues are uneven | B: many requests share a long prefix | Ignoring reuse repeats prefill. Strong affinity creates a hot spot. |
| **Routing** vs **scaling** | A: capacity exists but is unevenly used | B: total demand exceeds total capacity | Rerouting cannot add capacity, and a new replica may receive nothing from reused connections. |
| **Autoscaling** vs **warm spare** | A: demand changes slowly compared with lead time | B: demand or failure arrives faster than lead time | The new replica is ready after the damage is done. |
| **Readiness** vs **liveness** | A: this replica should stop receiving traffic for now | B: the process is stuck and a restart can help | A slow but healthy server is restarted, pushing load onto the rest. |
| **Retry** vs **fallback** vs **shedding** | Retry: a brief, safe-to-repeat failure with time and budget left | Fallback: a lesser answer is acceptable. Shedding: refusing some work protects the rest | Retries during overload add load and cause more failures. |
| **Ordinary rollout** vs **canary** | A: you only need new Pods to replace old ones | B: you need real evidence about the new version before trusting it | Ready Pods are mistaken for good answers. |

### Interleaved Practice Set

> [!question] 1. The third replica that might do nothing  
> Two replicas serve a chat product, and time to first token at p95 has breached its target.
>
> - Replica A: 14 requests waiting, KV cache 96% full, preemptions rising.
> - Replica B: 0 waiting, KV cache 20% full.
>
> A teammate says, "Add a third replica." What do you check first, and why might the teammate's fix fail?

> [!check]- Answer & Why  
> **Diagnosis:** The service has spare room on B, but work is not reaching it. This points to routing before it points to a total shortage.
>
> **Check how requests are assigned:**
>
> - **Connection-level balancing with reused connections:** all requests on one connection stay on one Pod. Switch to request-level, load-aware routing.
> - **Strong prefix affinity with one popular prefix:** A has become a hot spot. Let load override affinity when A's pressure is high.
>
> **Why a third replica may fail:** existing connections or affinity rules can keep sending work to A, so the new GPU sits idle and costs money.
>
> **Why it matters to users:** A's KV shortage causes preemption, which repeats work and can lower useful throughput.
>
> **Verify:** check waiting requests, preemptions and p95 time to first token on each replica after the change. If both replicas now have queues, you have a capacity problem and scaling is justified.

> [!question] 2. Count the replicas, then count the money  
> Peak demand is 14 requests/s, averaging 500 output tokens each and 6 s in the system. At settings that meet the SLO, one replica sustains 2,000 output tokens/s and 30 requests in progress. The service must still meet the SLO after losing one replica. A replica costs USD 2.00 per hour, and a cold start takes 6 minutes.
>
> (a) How many replicas do you run? (b) What is the cost per million output tokens at peak, and at 4 requests/s with the same fleet? (c) What happens if you run one fewer and a replica dies at peak?

> [!check]- Answer & Why  
> **(a) Five replicas.**
>
> - Token check: 14 × 500 = 7,000 tokens/s, and 7,000 / 2,000 = 3.5, so 4.
> - Concurrency check (Little's law): 14 × 6 = 84 in progress, and 84 / 30 = 2.8, so 3.
> - Take the stricter result, 4, then add 1 for the promised failure: **5**.
>
> **(b)**
>
> - Peak: 7,000 × 3,600 = 25.2 million tokens/hour. USD 10 / 25.2 ≈ **USD 0.40**.
> - At 4 requests/s: 7.2 million tokens/hour. USD 10 / 7.2 ≈ **USD 1.39**.
>
> The same spare capacity costs more per token when demand is low.
>
> **(c)** With 4 replicas, one death leaves 3, which handle 12 requests/s. The shortfall is 2 requests/s. If 4 requests/s is also the most each can complete, about 2 × 360 = **720 requests** queue or are rejected during the cold start. This assumes detection is included in the 6 minutes.
>
> Little's law works with averages, so a load test must still confirm the percentiles.

> [!question] 3. The restart storm  
> A liveness probe asks for a short generation with a 2 s timeout and restarts the container after 3 failures. During a spike, healthy but slow replicas restart one after another. The client and the gateway each retry a failed request up to 3 times.
>
> Trace the chain of events and give three changes.

> [!check]- Answer & Why  
> **Chain:** load raises latency → the probe treats slow as dead → a replica restarts and pays a cold start → survivors get more load → their probes fail too.
>
> **Retries amplify it.** Each layer makes up to 4 attempts (1 original + 3 retries), so one user request can become **4 × 4 = 16** attempts.
>
> **Changes:**
>
> 1. Make liveness judge **progress**: observed token progress when busy, a tiny generation when idle. The threshold must exceed the longest legitimate pause.
> 2. Retry in **one layer only**, with few attempts, safe cases, a retry budget and a deadline.
> 3. Add an **admission limit** so excess work is rejected quickly instead of building a backlog.
>
> A restart can clear broken process state. It does nothing to create capacity.

> [!question] 4. A canary with no spare GPU  
> You have 4 GPUs and 4 replicas, each handling 4 requests/s. Night load is 5 requests/s and climbs past 12 requests/s at 07:00. You will replace one old replica with a canary receiving 5% of traffic. Cold start takes 8 minutes and drain takes up to 2 minutes. Your rollback trigger is "more than 2% bad requests across the service".
>
> (a) Can you free a GPU tonight? (b) What is wrong with the trigger? (c) What is the latest time to start a rollback? (d) What does this canary fail to test?

> [!check]- Answer & Why  
> **(a) Yes, at night.** Three old replicas give $(4-1) \times 4 = 12$ requests/s, which covers 5.
>
> **(b) It dilutes the canary.** If 20% of canary requests are bad, they add only 5% × 20% = **1%** to the service total. The trigger may never fire. Judge the canary **by version**. At 0.25 requests/s, collecting 500 canary requests takes about 33 minutes, so plan that into the window.
>
> **(c) 06:50 at the latest**, plus whatever safety margin you choose. Rollback means removing traffic, draining (2 min), freeing the GPU and cold-starting the old version (8 min).
>
> **(d) Capacity.** The canary receives 0.25 requests/s against a capacity of 4 requests/s for the old version. Load-test the new version with peak-like prompt and output lengths before trusting it at 07:00.

### Novel Transfer Challenge

> [!question] The overnight translation run  
> A publisher runs 4 replicas, one per GPU. By day, editors watch streamed suggestions. Overnight, 36,000 documents (about 800 output tokens each) must be translated between 22:00 and 06:00. A few night editors remain, and one replica can serve them. Editors arrive in full at 07:00.
>
> Load tests show each replica produces 2,000 tokens/s at interactive settings and 3,000 tokens/s at large-batch settings, which miss the editors' latency target. Changing settings needs a restart (10 min). A batch request takes at most 40 s.
>
> A manager proposes: "Put all four GPUs on large-batch settings all night, retry every failed document until it works, and call it a success if the Pods stay Running and responses return 200."
>
> Critique the proposal and give a better plan, including one game day test.

> [!check]- Answer & Why  
> **Start with the requirement.** The job needs 36,000 × 800 = 28.8 million tokens in 28,800 s, an average of only **1,000 tokens/s**. All four GPUs are not needed, and using them leaves night editors with no replica that meets their target.
>
> **Plan:**
>
> - Keep 2 replicas interactive, so editors still have one if the other fails.
> - Run 2 on large-batch settings for 6,000 tokens/s. The job takes 4,800 s (80 minutes).
> - Keep batch work in a separate queue and pool, so it cannot fill the editors' KV cache or queue.
>
> **Fix the success test.** A document succeeds only if it has an end marker, an acceptable finish reason and no error, and is saved by the deadline. A 200 status is sent too early to prove this, and an output cut off at the length limit is not a finished translation. Track saved documents over time, because a Running Pod can be hung.
>
> **Fix the retries.** Use a few attempts in one layer, then set the document aside for inspection. Saving by document ID prevents duplicate results.
>
> **Protect the morning.** Give shutdown a grace period longer than 40 s, and confirm that the server really drains. Switch back as soon as the job finishes. The theoretical latest start is about 06:49 (40 s drain + 10 min restart), with no margin.
>
> **Game day test:**
>
> - **Steady state:** 6,000 batch tokens/s, and editors within their latency target.
> - **Fault:** stop one batch replica at 22:30 and assume it does not return.
> - **Prediction:** 10.8 million tokens are done and 18 million remain. At 3,000 tokens/s, the job finishes at about **00:10**, slightly later if unfinished requests must be redone.
> - **Abort:** editors miss their latency target, or batch progress falls below the rate still needed to finish by 06:00.
>
> **The transferable idea:** size from the deadline, keep enough capacity for the promised failure, and measure completed work instead of signs of life.
