## Chapter 7 Synthesis: Queues, Spikes, and Tail-Latency Diagnosis

This chapter follows one chain: **queues form → you measure a safe rate → you size for the peak → you survive what arrives too fast → you find and fix what is still slow.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Uneven arrivals and request sizes"] --> Q["Queue forms"]
    U["High utilization: little spare capacity"] --> Q
    Q --> T["Tail TTFT climbs steeply"]

    LS["Load sweep with real workload and SLOs"] --> R["Safe rate per replica"]
    T -->|"sets where the sweep fails"| R

    R --> S["Size for peak: memory limit and SLO limit"]
    S --> F["Add spare replicas for one failure"]

    SP["Spike faster than cold start"] --> B["Backlog grows"]
    F -->|"warm headroom delays or absorbs"| B
    B --> AC["Admission control: cap, hold or shed"]
    B --> Q

    T --> SL["Slice the tail: which requests?"]
    SL --> PH["Compare phases: where is the time?"]
    PH --> SG["Match signatures: queue, prefill, preemption, cache miss"]
    SG --> HY["Hypothesis, prediction, evidence: why?"]
    HY --> FX["Fix and check the pass condition"]
    FX -->|"configuration changed"| LS

    T -->|"timeouts"| RT["Retries"]
    RT -->|"more arrivals"| Q
```

### Side-by-Side Discrimination Table

**Concepts that are easy to mix up**

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Peak throughput** vs **safe rate** | Describing the hardware ceiling | Planning capacity | Fleet is "full" but users miss SLOs |
| **Average load** vs **peak load** | Estimating total work or cost over time | Sizing replicas | Queues and failures during busy windows |
| **Memory limit** ($N_{mem}$) vs **SLO limit** ($N_{SLO}$) | Concurrent requests do not fit in the KV cache | Latency fails before memory fills | Money spent on the limit that does not bind |
| **Autoscaling** vs **warm headroom** | Demand changes slowly compared with cold start | Demand jumps faster than cold start | New replicas arrive after users have timed out |
| **Holding** vs **shedding** | The work can still meet its deadline later | It cannot, or the line is full | Stale work consumes capacity |
| **Slicing** vs **phase breakdown** | Asking *which* requests are slow | Asking *where* their time goes | Fixing the wrong group or the wrong stage |
| **Phase** vs **cause** | Locating the extra time | Explaining it with evidence that separates rival ideas | A symptom gets "fixed" and returns |

**The usual suspects**

| Suspect | First clue | What separates it | Typical first fix | Trap |
| --- | --- | --- | --- | --- |
| **Queueing** | Queue wait rises first | Demand exceeds completion capacity, or bursts at high utilization | Add capacity or limit admission | Blaming the model for waiting time |
| **Prefill interference** | Token pauses in other streams | Pauses line up with long prompts entering | Split long prefills into chunks or route them separately | Trusting average TPOT |
| **Preemption** | Preemption count rises | Victim streams freeze midway | Reduce KV pressure | Missing whether requests got bigger or more numerous |
| **Cache miss** | Hit rate falls | Prefill lengthens for similar prompt lengths | Restore the shared prefix or its routing | Buying GPUs for repeated work |

### Interleaved Practice Set

> [!question] Problem 1: The "two replicas are enough" plan  
> A load sweep on one replica gives these results. The SLOs are p95 TTFT ≤ 800 ms, p95 TPOT ≤ 50 ms, and at least 92% of requests meeting both.
>
| Rate (req/s) | p95 TTFT | p95 TPOT | Joint attainment |
| --- | --- | --- | --- |
| 2 | 300 ms | 30 ms | 99% |
| 4 | 450 ms | 36 ms | 98% |
| 6 | 740 ms | 47 ms | 91% |
| 8 | 2,100 ms | 58 ms | 70% |
>
> Average traffic is 12 req/s and peak is 30 req/s. At peak, a request spends 5 s in the system. A replica's memory holds 64 concurrent requests. Each machine hosts 2 replicas, and you must survive one machine failing.
>
> A teammate says, "12 ÷ 8 rounds up to 2 replicas." How many do you need?

> [!check]- Answer & Why  
> **10 replicas, on 5 machines.**
>
> 1. **Safe rate is 4 req/s.** At 6 req/s both p95 values pass, but joint attainment fails.
> 2. $N_{mem} = \lceil 30 \times 5 / 64 \rceil = \lceil 2.34 \rceil = 3$
> 3. $N_{SLO} = \lceil 30 / 4 \rceil = 8$
> 4. $N_{run} = \max(3, 8) + 2 = 10$
>
> After one machine fails, 8 replicas serve 3.75 req/s each, assuming an even split.
>
> **Why the teammate is wrong:** they used average load instead of peak, and a rate that fails the SLOs instead of the safe rate. Adding memory would not help, because the SLO limit binds.

> [!question] Problem 2: Four minutes to wait  
> Your fleet completes at most 20 req/s. Traffic jumps to 30 req/s: 18 interactive and 12 batch. The batch work has a one-hour deadline. New replicas take 240 s to start, after which the fleet completes 40 req/s.
>
> 1. With no controls, how large is the backlog when the replicas arrive?
> 2. If you treat all traffic alike and allow at most 5 s of queue wait, how long may the line be, and roughly how many requests are rejected during the cold start?
> 3. What is a better policy, and what risk remains?

> [!check]- Answer & Why  
> These are smooth-flow estimates.
>
> 1. $(30 - 20) \times 240 = 2{,}400$ requests.
> 2. The cap is $20 \times 5 = 100$ requests. It fills in $100 / 10 = 10$ s. You then reject about 10 req/s for 230 s, or **2,300 requests**. These stay in the attainment denominator.
> 3. **Hold the batch work and serve interactive first.** Interactive demand (18) is below capacity (20), so no interactive shedding is needed on average. The held batch is $12 \times 240 = 2{,}880$ requests. With new capacity, spare is $40 - 30 = 10$ req/s, so it drains in 288 s, well within one hour.
>
> **Remaining risk:** interactive utilization is $18/20 = 90\%$. Bursts will still create queues, so "below capacity" does not guarantee good TTFT.
>
> Also check the autoscaler. If it watches only queue length, a capped or held queue can hide demand. Give it arrival, rejection and held-work counts too.

> [!question] Problem 3: Everyone freezes together  
> Since a document-upload feature launched, chat users see many streams pause for 1–2 s at the same moment. Average TPOT looks normal. Preemption count is zero, and the KV cache is 55% full. A teammate wants more GPU memory.
>
> Give your leading hypothesis, a rival, the evidence that separates them, a fix and a pass condition.

> [!check]- Answer & Why
>
> - **Hypothesis:** long document prefills are interrupting token generation for other streams.
> - **Rival:** preemption is freezing streams. Zero preemptions already counts strongly against it.
> - **Separating evidence:** prefill interference predicts that long pauses begin when long prompts enter the same replica. Check per-request inter-token gaps against those start times.
> - **Fix:** process long prompts in smaller chunks, or send them to separate replicas. Chunking may raise TTFT for the document requests, so measure both groups.
> - **Pass condition (written first):** for example, p99 of each chat request's longest token gap is under 500 ms with the same document traffic, and document TTFT stays within its own limit.
>
> **Why not more memory:** the cache is not full and nothing is being preempted. The average TPOT hides rare, long pauses. Re-run the load sweep after the change.

> [!question] Problem 4: The usual suspect  
> Global p99 TTFT is 3.4 s against a 2 s limit. Splitting by model shows Model B is worse. Splitting by prompt length shows long prompts are worse. Crossing them gives:
>
| p99 TTFT (n) | Short prompts | Long prompts |
| --- | --- | --- |
| Model A | 1.1 s (9,000) | 1.2 s (3,000) |
| Model B | 1.6 s (7,000) | 6.5 s (900) |
>
> For the slowest Model B long-prompt requests, a typical healthy-day breakdown was queue 0.2 s, prefill 1.2 s, other 0.1 s. Today it is queue 0.4 s, prefill 6.0 s, other 0.1 s.
>
> Write the diagnostic sentence. What should you check next?

> [!check]- Answer & Why  
> **Sentence:** "p99 TTFT misses its limit in *Model B, long prompts*, and the extra time is mainly in *prefill*."
>
> Of the 5.0 s increase, 4.8 s is prefill. This says **where**, not **why**.
>
> **Check next:** for this slice, compare prefix cache hit rate, prompt length within the bucket, and concurrent prefill work against the healthy day.
>
> - A cache miss predicts a lower hit rate and more tokens to prefill.
> - Bigger documents predict longer prompts.
> - Contention predicts slower prefill per uncached token.
>
> **Traps avoided:** "long prompts are slow" is incomplete, since Model A's long prompts are fine. "Model B is slow" is also incomplete, since its short prompts meet the limit.

### Novel Transfer Challenge

> [!question] The ticket sale that never recovered  
> A ticket-sale assistant has 10 replicas, 2 per machine. Each replica can **complete** at most 4 req/s, but its highest **SLO-compliant** rate is 3 req/s. Peak user demand is 36 req/s.
>
> One machine fails for 3 minutes, then returns. The app gives up after 5 s and retries immediately, up to 3 times. The server keeps working on abandoned attempts.
>
> Twenty minutes after recovery, arrivals are 80 req/s, completions are 40 req/s, the KV cache is full and preemptions are up. One teammate says, "Throughput is at maximum, so we are fine." Another says, "Buy more GPU memory."
>
> 1. Explain the whole incident.
> 2. What do you do now?
> 3. How many replicas should the fleet have?

> [!check]- Answer & Why  
> **1. The causal chain** (smooth-flow estimates)
>
> - **Before the failure:** each replica received 3.6 req/s, already above its safe rate. The fleet was running at 90% of its completion ceiling.
> - **During it:** 8 replicas complete at most 32 req/s. Even without retries, backlog reaches $(36 - 32) \times 180 = 720$ requests.
> - **The trigger for the loop:** 720 ÷ 32 is about 22 s of waiting, far beyond the 5 s timeout. Users' apps retry.
> - **After recovery:** without retries, 40 req/s of capacity could drain the line while serving 36. With 80 arriving, the backlog keeps growing. **The trigger is gone, but the loop feeds itself.**
>
> Completions of 40 req/s include work nobody is waiting for, so goodput may be close to zero. The cache is full largely because there are **more** requests. Confirm that request sizes have not changed. More memory would admit more work without breaking the loop or necessarily completing it faster.
>
> **2. Act now**
>
> - Cancel abandoned work and drop requests that can no longer meet their deadline.
> - Cap the line. For a 2 s wait allowance, that is about $40 \times 2 = 80$ requests.
> - Limit retries and space them out with increasing, randomized delays.
> - Shed or hold low-priority work until the load is near the safe fleet rate of 30 req/s.
>
> **Pass condition:** user-level attainment, with failed and rejected requests counted, returns to target and stays there. Quieter dashboards alone are not enough.
>
> **3. Size the fleet**
>
> $N_{SLO} = \lceil 36 / 3 \rceil = 12$. Surviving one machine failure needs $12 + 2 = 14$ replicas, or **7 machines**. This assumes memory does not bind and traffic splits evenly.
>
> Extra replicas reduce the chance of starting the loop. Retry limits and admission control are still needed for failures or spikes larger than the plan.
