## Chapter 6 Synthesis: Overload and Cascading Failure

**The chapter in one sentence:** work takes longer, so it piles up, and the system's reactions (retries, restarts, ejections) can add still more work until the pile sustains itself.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Trigger: slow dependency, traffic burst, or lost instance"] --> W["Requests spend longer in the system"]
    W --> S["Slots and memory fill up"]
    S --> Q["Queues grow"]
    Q --> TO["Callers time out"]
    TO --> R["Retries multiply across layers"]
    R -->|"loop 1: more arrivals"| Q
    TO --> DW["Dead work: busy server, little goodput"]
    DW -->|"capacity wasted"| Q
    S --> K["OOM kill or failed health probe"]
    K --> F["Fewer instances, larger share each"]
    F -->|"loop 2: more load on survivors"| S
    R --> M["Metastable: failure continues after trigger ends"]
    F --> M

    D1["Deadlines passed down and enforced"] -.->|"limits"| DW
    D2["Backoff, jitter, retry budget"] -.->|"limits"| R
    D3["Admission control, bounded and aged queues"] -.->|"limits"| Q
    D4["Bulkheads, breakers, fallbacks"] -.->|"contains"| S
    D5["Headroom and local-only health probes"] -.->|"prevents"| F
```

**How to read it:** solid arrows show how damage spreads. Dotted arrows show where each defense acts. No single defense covers every arrow.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Timeout **B:** Deadline propagation | You need to limit how long *you* wait | Services below must know the time left and stop | You give up, but downstream keeps working |
| **A:** Backoff + jitter **B:** Retry budget | You need to spread retries over time | You need to limit the *total* number of retries | Retries are spread out but still too many |
| **A:** Backpressure **B:** Load shedding | The sender can actually slow down or wait | Work keeps arriving and some must be refused | Waiting senders pile up, or you discard work that could have waited |
| **A:** Queue depth limit **B:** Queue age limit | You need to cap how much can pile up | You must not process work that is already too old | A short queue still holds stale work when service slows |
| **A:** Bulkhead **B:** Circuit breaker | One dependency must not take every slot | Calls are failing and you should stop sending them for a while | A bulkhead alone keeps sending doomed calls; a breaker alone may react too late to save a shared pool |
| **A:** Circuit breaker **B:** Fallback | You are deciding *whether to call* | You are deciding *what to return instead* | Calls are refused quickly, but the page still fails |
| **A:** Capacity **B:** Usable rate K | Describing the most an instance can complete | Planning, because K still meets the latency target | No headroom: latency is already bad at your "safe" load |
| **A:** Local health check **B:** Dependency check | Deciding whether *this* instance is broken | Reporting or alerting on a shared service | One shared fault ejects or restarts every instance |
| **A:** Ordinary overload **B:** Metastable failure | Backlog falls once the trigger ends | Backlog stays or grows after the trigger has gone | You wait for a recovery that will not come |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The slow product page  
> A product page service receives 40 requests per second. Each one calls a Delivery Estimate service, which normally answers in 50 ms. These calls use a pool of 20 slots that Search calls also use.
>
> Delivery Estimate stalls. The page's timeout is 2 seconds, but traces show the estimate's spans running for 8 seconds. Both the page code and its client library make up to 3 attempts.
>
> 1. How many slots do the estimate calls want normally, and during the stall (ignore retries)?
> 2. Why does Search get slow?
> 3. What is the worst-case number of calls per page request?
> 4. A teammate says, "Just cut the timeout to 250 ms." Is that enough?

> [!check]- Answer & Why
>
> 1. Slots wanted = rate × time held. Normally 40 × 0.05 = **2**. In the stall, 40 × 2 = **80**, but only 20 exist, so the pool fills in about half a second.
> 2. Search shares the pool. Its calls wait for a slot even though Search itself is healthy.
> 3. 3 × 3 = **9**.
> 4. **No, not on its own.** With one attempt, 40 × 0.25 = 10 slots, which fits. If all 9 attempts run back to back and time out, 40 × 9 × 0.25 = **90** slots.
>
> **What to do:**
>
> - Retry at **one** layer only, within one overall deadline.
> - Give the estimate calls their **own pool** so Search is protected.
> - Add a **circuit breaker** with a fallback such as "Delivery date shown at checkout."
> - Pass the remaining time downstream **and enforce it**. The 8-second spans show the deadline is missing or ignored.

> [!question] Problem 2: "We're only 65% busy"  
> You run 5 instances. Load tests show each one meets the latency target up to **100 requests per second** and saturates near 120. Peak offered load, including retries, is **420 per second**. CPU at peak is about 65%.
>
> A teammate proposes: "Remove and restart any instance that answers its health check slowly."
>
> 1. Can you lose one instance at peak?
> 2. What could the proposal cause if two instances drop out?
> 3. Name two changes you would make.

> [!check]- Answer & Why
>
> 1. **No.** (N − 1) × K − P = 4 × 100 − 420 = **−20**. Each survivor would get 105 per second, which misses the latency target. Timeouts and retries could then push the load higher.
> 2. With 3 left, each gets 420 / 3 = **140 per second**, above saturation. Queues grow, health checks slow down, more instances are removed, and the share rises again. This is a shrinking-capacity spiral.
> 3. Any two of these:
>    - **Add an instance.** With 6, losing one leaves 5 × 100 − 420 = **+80**.
>    - **Shed excess load** early, at each instance's limit, so survivors keep completing work.
>    - **Do not restart for slowness caused by load.** Remove an instance only if the fault is local *and* its peers can carry the traffic.
>
> CPU at 65% does not change the answer. The measured limit K is what counts, and another resource may be the one that fills.

> [!question] Problem 3: The database is fine now  
> A service can complete 100 requests per second. Users normally send 70 original requests per second. Callers time out after 1 second and make up to 3 attempts.
>
> A database slowdown ended ten minutes ago. Still, attempts arrive at **210 per second**, successes are about 5 per second, and the queue is full at **2,000** items.
>
> 1. Calculate the amplification factor A.
> 2. Why are successes so low when the server is busy?
> 3. Would a restart fix it?
> 4. Give your mitigation in order.

> [!check]- Answer & Why
>
> 1. A = attempts / originals = 210 / 70 = **3**.
> 2. A request at the back of the queue waits 2,000 / 100 = **20 seconds**. Its caller left after 1 second, so the server is doing **dead work**.
> 3. **No.** A restart empties the queue, but 210 arrive for every 100 that can be served. The queue grows by 110 per second, so within about 1 second there is again more than 1 second of work waiting.
> 4. In order:
>    - **Add no harm:** do not add retries or restart repeatedly.
>    - **Cut the flow:** limit retries with a budget and reject excess early. With a 10% budget, load is about 70 × 1.1 = **77 per second**, under capacity.
>    - **Clear the stock:** discard queued work that is too old. With a 0.5-second age limit, the queue bound is about 100 × 0.5 = **50**.
>    - **Verify:** backlog falling, A dropping toward 1.1 or lower, successes recovering.
>    - **Repair:** fix the settings for good, then load test with and without the fix.
>
> This is **metastable failure**: the trigger is gone, but the retry loop sustains the bad state.

> [!question] Problem 4: 600 phones, one error  
> 600 phone apps submit an order at about the same moment. All time out, wait exactly 2 seconds, and send again. A developer says, "We use exponential backoff, so they're spread out."
>
> 1. Is the developer right?
> 2. If each app instead waits a random time across a 3-second window, about how many arrive in each 100 ms slice?
> 3. What must be true before resending an **order** is safe and allowed?

> [!check]- Answer & Why
>
> 1. **No.** Apps that fail together and wait the same time return together. Backoff *moves* the burst; jitter *flattens* it.
> 2. N × b / w = 600 × 0.1 / 3 = about **20 per slice**. The total is still 600, so jitter does not replace a retry budget.
> 3. A timeout means the outcome is **unknown**, so the order may already exist. Then:
>    - All attempts for one order carry the **same idempotency key**.
>    - The server records that key **atomically** (all or nothing) with the order.
>    - The error is retryable, an attempt remains, time remains, and the budget allows it.

### Novel Transfer Challenge

> [!question] The parking meters come back online  
> A city has **12,000 parking meters**. Each stores payment records and uploads them through 4 gateway instances to a database. Each instance meets its latency target up to **50 uploads per second**. Normal live traffic totals **100 per second**.
>
> A network outage lasts 20 minutes. When it ends, every meter has one batch to send, and all reconnect within 2 seconds. Then:
>
> - Meters time out after 10 seconds and make up to 4 attempts, 5 seconds apart.
> - The gateway makes up to 3 attempts at each database write.
> - Gateway memory climbs, and instances are killed for running out of memory.
> - The health check runs a database query. A failure restarts the instance.
>
> Explain the cascade, then design a recovery that **loses no payment records**.

> [!check]- Answer & Why  
> **The cascade**
>
> - **Burst:** about 6,000 uploads per second against a capacity of 4 × 50 = 200.
> - **Amplification:** 4 × 3 = up to **12** database attempts per batch.
> - **Memory spiral:** waiting uploads hold memory → an instance is killed → survivors get a larger share → more kills.
> - **Probe fault:** the database slows → every health check fails → all instances may restart together.
> - **Synchronization:** fixed 5-second waits bring the meters back in waves.
>
> **Recovery, in order**
>
> 1. **Add no harm.** Make the restart check test only the gateway process, not the database.
> 2. **Cut the flow.** Turn off gateway retries. Cap concurrent uploads per instance, and reject the rest cheaply, before loading the batch into memory. Open a breaker if database writes keep failing.
> 3. **Spread the backlog.** Have meters send at random times over, say, 10 minutes: 12,000 / 600 = **20 per second**. Total load is 120, or about 132 with 10% retries. That still fits if one instance is lost (3 × 50 = 150). If meters cannot be reconfigured remotely, the gateway's admission limit has to do this work.
> 4. **Clear the stock.** Discard queued uploads too old to finish within the meter's 10-second timeout.
> 5. **Verify.** Watch for stable memory, no new kills, a falling count of unsent batches, and successful live payments.
> 6. **Repair.** Add jitter, a retry budget, and one retrying layer. Then load test a mass reconnect.
>
> **The key twist: shedding must not mean losing data.**
>
> - A meter deletes a record **only after** the gateway confirms it was saved.
> - A rejected or discarded upload stays on the meter. After its last attempt, the meter tries again later, after a long random wait.
> - Each batch has a stable idempotency key, such as meter ID plus batch number, recorded atomically with the write. A write that succeeded but timed out is then not charged twice.
>
> **Why this transfers:** meters are not web users, but the same questions apply. What arrives, what has piled up, what multiplies it, and what keeps it going?
