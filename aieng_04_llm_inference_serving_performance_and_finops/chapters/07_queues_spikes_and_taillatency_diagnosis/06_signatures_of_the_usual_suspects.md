## Signatures of the Usual Suspects

### Advance Organizer

You can already split a request into queue wait, prefill and decode, and find which requests are slow. This unit answers the next question: **what usually causes that shape of slowness?**

A **signature** is a recognisable combination of measurements that move, and stay still, together. The measurements come from **telemetry**, the numbers a running system records about itself.

Four refreshers:

- **Preemption:** when KV-cache blocks run out, the server evicts a running request and later swaps it back in or recomputes it.
- **Cache lifetime:** reusable prefix blocks can disappear through expiry or eviction under memory pressure.
- **Queues near capacity:** waiting time climbs steeply as arrivals approach the rate a replica can finish them.
- **Slicing the tail:** split slow requests by phase and by attributes such as prompt length or replica.

The four signatures are **queueing**, **prefill interference**, **preemption** and **cache miss**.

> [!question] Entry Prediction  
> A chat service's p95 TTFT (95% of requests get their first token within this time) rises from 0.15 s to 0.75 s. Queue wait stays near 0.02 s, TPOT barely changes, preemptions stay at 0, and the cache hit rate falls from 92% to 0%. A teammate says, "Double the replicas." Will that restore TTFT? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **No.** Queue wait is tiny, so requests are not waiting for a free server. Each request now has to prefill far more tokens itself. A new replica does that work at the same speed and starts with an empty cache.

### Intuition to Formalism

#### Concrete: one replica, five windows

A chat replica sends every request a 6,000-token shared system prompt plus about 500 tokens of user text. It runs at most 24 requests at once. A **window** is the stretch of time being measured.

| Measurement | Healthy | Window A | Window B | Window C | Window D |
| --- | --- | --- | --- | --- | --- |
| Arrivals | 1/s | **3/s** | 1/s | 1/s | 1/s |
| Queue wait p95 | 0.02 s | **2.8 s** | 0.03 s | **1.9 s** | 0.03 s |
| TTFT p95 | 0.15 s | **2.9 s** | 0.20 s | **2.0 s** | **0.75 s** |
| TPOT p95 | 32 ms | 38 ms | 42 ms | 34 ms | 31 ms |
| Longest gap between tokens, p95 | 60 ms | 70 ms | **4.0 s** | **6.0 s** | 60 ms |
| Preemptions in window | 0 | 0 | 0 | **14** | 0 |
| Token-weighted cache hit rate | 92% | 92% | 87% | 92% | **0%** |

The preemption figure is how much the preemption counter **increased** during the window. The "longest gap" is the worst pause each request saw between two tokens.

#### A picture: the same food counter, failing four ways

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Four-panel comparison of a food counter showing a long queue, a giant order blocking small plates, a half-made dish set aside for restarting, and prepared ingredients being discarded and chopped again.](Attachments/ch07_it06_v1.jpg)
*One counter, four faults: too many customers, one giant order, no worktop space, repeated preparation.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

| Picture | Serving meaning | Where the mark appears |
| --- | --- | --- |
| **Queueing:** line out the door | More requests than running slots can clear | Queue wait |
| **Prefill interference:** giant order blocks the pass | One long prompt delays other requests' tokens | Gaps during decode |
| **Preemption:** half-made dish shoved aside | A running request loses its KV blocks | A freeze during decode, preemption count |
| **Cache miss:** ingredients chopped again | Prompt tokens that could be reused are recomputed | Prefill time, hit rate |

**Where the picture breaks:** a GPU processes many requests together in each batch step, not one dish at a time. A cache miss also need not mean anything was thrown away. The text may no longer match exactly, or the request may have reached a different replica.

#### Abstract: the invariant rule

Each fault enters the request lifecycle at a particular place:

$$
\text{TTFT} = \text{queue wait} + \text{prefill} + \text{first token step}
$$

- A delay in **getting a slot** appears in queue wait.
- **Extra prompt work** appears in prefill.
- **Interruption of generation** appears in the gaps between tokens.

So ask which part grew, then check the counter that explains why.

```mermaid
flowchart TD
    S["Compare bad window with healthy window"] --> P{"Preemption count rising?"}
    P -->|Yes| PS["Preemption signature"]
    P -->|No| H{"Cache hit rate sharply down?"}
    H -->|Yes| CS["Cache-miss signature"]
    H -->|No| Q{"Queue wait sharply up?"}
    Q -->|Yes| QS["Queueing signature"]
    Q -->|No| G{"Long token gaps when long prompts arrive?"}
    G -->|Yes| IS["Prefill-interference signature"]
    G -->|No| N["None of these four: inspect workload mix"]
```

The order matters. Preemption and cache misses can **create** a queue, so check them before blaming traffic. The result is your first suspect, not proof. Two signatures can appear together.

### First-Principles Mechanism & Misconceptions

#### Worked example 1: queueing (Window A)

A typical answer is 400 tokens at 30 ms each, so it occupies a slot for about 12 s.

**Step 1: find the healthy concurrency**, using Little's Law:

$$
L = \lambda \times W = 1 \times 12 = 12 \text{ requests}
$$

This fits within 24 slots.

**Step 2: apply the burst.** At 3 requests/s, holding all of them would need $3 \times 12 = 36$ slots. Only 24 exist.

**Step 3: find the line's growth.** The replica finishes about $24 \div 12 = 2$ requests/s. Once the slots are full, the line grows by $3 - 2 = 1$ request each second.

**Step 4: find the wait.** Six seconds after the slots fill, 6 requests are waiting. A new arrival waits about $6 \div 2 = 3$ s.

**Why the signature looks this way:** excess requests wait *outside* the running batch. Queue wait grows, while TPOT rises only modestly because the batch cannot exceed 24.

#### Worked example 2: prefill interference (Window B)

A user pastes a 40,000-token document. This replica prefills about 10,000 tokens/s and has **chunked prefill off** (it does not split a long prompt into pieces).

$$
\text{stall} = \frac{40{,}000}{10{,}000} = 4 \text{ s}
$$

Every request currently decoding shares the GPU with that prefill, so they all pause together. Queue wait and preemptions stay low. The hit rate dips slightly because the pasted text is new, while the shared prompt still hits.

With 500-token chunks, each piece takes about $500 \div 10{,}000 = 0.05$ s and can run alongside decode steps. The long freeze becomes many small slowdowns. The trade-off is that the long request may wait longer for its own first token.

#### Worked example 3: preemption (Window C)

A new "write a full report" feature pushes outputs toward 2,500 tokens. The model has 32 layers, 8 KV heads, head dimension 128 and 2-byte KV values. The KV budget is 8 GiB (1 GiB is 1,073,741,824 bytes).

**Step 1: bytes per token.** The leading 2 counts keys and values.

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes}
$$

**Step 2: capacity.**

$$
\frac{8 \times 1{,}073{,}741{,}824}{131{,}072} = 65{,}536 \text{ tokens}
$$

**Step 3: memory at admission.** The shared prompt is stored once, so 24 requests hold about $6{,}000 + 24 \times 500 = 18{,}000$ tokens. They all fit.

**Step 4: memory after growth.** At 2,500 output tokens each, they would need $6{,}000 + 24 \times 3{,}000 = 78{,}000$ tokens. That exceeds 65,536.

**Step 5: when blocks run out.** If all 24 grow evenly:

$$
6{,}000 + 24 \times (500 + n) = 65{,}536 \quad\Rightarrow\quad n \approx 1{,}980
$$

So requests are admitted successfully and evicted **midway through their answers**. (This ignores block rounding.)

**Step 6: what the victim sees.** It pauses 6 s, waiting for free blocks and then rebuilding its own KV entries. Its TTFT already happened, so it does not change. Its TPOT becomes:

$$
30 \text{ ms} + \frac{6{,}000 \text{ ms}}{2{,}499 \text{ gaps}} \approx 32.4 \text{ ms}
$$

**Average TPOT almost hides a 6-second freeze.** Look at the longest gap and the preemption count. Queue wait also rises because evicted requests need slots and blocks again, leaving less room for new arrivals.

#### Worked example 4: cache miss (Window D)

A release puts the current time at the **top** of the system prompt. The first block now differs, so every later chained block hash differs too.

|  | Before | After |
| --- | --- | --- |
| Uncached tokens per request | 500 | 6,500 |
| Prefill at 10,000 tokens/s | 0.05 s | 0.65 s |
| Token-weighted hit rate | $6{,}000 / 6{,}500 = 92\%$ | 0% |
| Rough share of each second spent prefilling at 1 request/s | 5% | 65% |

The extra 0.60 s goes directly into TTFT. The extra prefill work also uses up spare capacity, so a cache miss can later produce a queue.

If only half the app servers have the new release, the TTFT histogram shows **two humps**:

| TTFT bucket | Healthy (1,000 requests) | Half miss (1,000 requests) |
| --- | --- | --- |
| up to 0.2 s | 960 | 482 |
| over 0.2 to 0.5 s | 30 | 17 |
| over 0.5 to 1.0 s | 8 | 498 |
| over 1.0 s | 2 | 3 |

#### Faded example: your turn

A document assistant has 4 replicas. Users ask several questions about their own 20,000-token document, adding about 300 new tokens each time. Someone changes routing from prefix-hash affinity to round-robin. Effective prefill speed is 10,000 tokens/s.

**Step 1 (done for you):** preemptions are 0 and queue wait is still 0.02 s, but follow-up TTFT has jumped and the hit rate has fallen.

> [!question] Steps 2 and 3  
> Compute follow-up prefill time on a hit and on a full document miss. Then name the signature and a first lever. What second signature might this cause?

> [!check]- Answer & Why  
> **Step 2:** a hit takes $300 / 10{,}000 = 0.03$ s. A miss takes $20{,}300 / 10{,}000 = 2.03$ s.
>
> **Step 3:** this is the **cache-miss** signature. The first lever is to restore prefix-hash affinity, because each replica has a separate cache.
>
> **Second signature:** with chunked prefill off, those roughly 2-second prefills can stall other requests' decoding. Fix the upstream miss first, since it creates the long prefills.

#### Misconception: "Every latency spike means more GPUs"

> [!question] Predict  
> For which of Windows A to D is adding replicas the most direct response?

> [!check]- Answer & Why  
> **Window A.** Its demand exceeds the available running slots. The others also involve a cause that more hardware leaves in place.

**Refute, then repair:**

| Signature | What another replica does | First lever to consider |
| --- | --- | --- |
| Queueing | Adds slots, after a cold-start delay | Add replicas; use admission control or load shedding meanwhile |
| Prefill interference | May expose fewer streams to each long prompt, but the stall can remain | Enable or tune chunked prefill |
| Preemption | Can relieve memory pressure by spreading load | First check running limit, output caps and KV precision |
| Cache miss | Adds another separate, initially empty cache | Restore stable prompt ordering or affinity; address eviction |

These levers have trade-offs. A lower running limit can turn preemptions into queue wait. A tighter output cap can cut answers short. Lower KV precision needs quality checks on each task, because effects may differ between tasks.

Two dashboard traps lead to the same mistake:

- **Average tokens/s is not TTFT.** During Window A, total throughput can look excellent because the batch is full, while users wait seconds to start.
- **More GPU FLOPS do not set the single-stream decode floor.** For 16 GB of weights and 1,000 GB/s of memory bandwidth, the floor is $16 / 1{,}000 = 0.016$ s per token. Another identical replica has the same floor.

### Contrasting Cases

|  | Preemption | Prefill interference |
| --- | --- | --- |
| Shared symptom | Stream freezes | Stream freezes |
| Who freezes | Evicted requests; others can continue | Requests decoding alongside the long prefill |
| Trigger | KV blocks run out | A long prompt arrives |
| Preemption count | Rises | Does not rise |

|  | Queueing | Cache miss |
| --- | --- | --- |
| Shared symptom | High TTFT | High TTFT |
| Part that grows first | Queue wait | Prefill |
| Hit rate | About unchanged | Falls |
| Typical trigger | Arrivals exceed completion rate | Prefix, routing or cache lifetime changes |

**Non-example: longer answers alone.** End-to-end time (E2E) rises, but queue wait, TTFT, TPOT, preemptions and hit rate stay put. At TTFT 0.4 s and TPOT 30 ms:

- 200 output tokens: $0.4 + 199 \times 0.03 = 6.37$ s
- 800 output tokens: $0.4 + 799 \times 0.03 = 24.37$ s

This matches none of the four signatures. The requests are slower because they contain more work.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A 1,000-token answer has normal TTFT, 30 ms ordinary gaps and one 5 s preemption pause. Estimate its TPOT, and explain why TTFT did not move.

> [!check]- Answer & Why  
> $\text{TPOT} \approx 30 + 5{,}000 / 999 = 35$ ms. TPOT averages the pause over 999 gaps. TTFT ended when the first token arrived, before the eviction.

> [!question] 2. Discrimination  
> Two windows both show 3 s token gaps and normal TTFT. In X, a 30,000-token prompt arrives, all decoding streams pause together and preemptions are 0. In Y, six requests pause, others continue and preemptions rise by 6. Name each signature.

> [!check]- Answer & Why  
> **X is prefill interference:** $30{,}000 / 10{,}000 = 3$ s matches the shared pause. **Y is preemption:** only the evicted requests lose progress, and the counter records it.

> [!question] 3. Novel transfer: memory  
> A replica can hold 65,536 KV tokens. A new workload has 3,000-token prompts, up to 1,000 output tokens, no shared prefix and a running limit of 20. Can it preempt? What limit covers the worst case?

> [!check]- Answer & Why  
> Yes. The worst case is $20 \times 4{,}000 = 80{,}000$ tokens, which exceeds capacity. Since $65{,}536 / 4{,}000 = 16.4$, a limit of **16** covers it, before allowing for any extra block overhead. Excess demand would then wait in the queue.

> [!question] 4. Novel transfer: gateway fallback  
> The gateway falls back from pool A to pool B. TTFT rises from 0.10 s to 0.70 s. B has flat queue wait, normal TPOT, no preemptions and a low hit rate that slowly recovers. What is happening? Should B be scaled immediately?

> [!check]- Answer & Why  
> This is a **cache-miss** signature from B's cold cache. Fallback moved the requests but not the cached blocks. The evidence does not call for immediate scaling, because requests are not queueing. If fallback traffic raises queue wait, capacity becomes a concern too.

> [!question] 5. Spiral link: hit rate and savings  
> In Window D, only half the requests hit the 6,000-token prefix. Each request has 6,500 prompt tokens. Find the token-weighted hit rate and average prefill time saved. Why can p95 TTFT still look like a full miss?

> [!check]- Answer & Why  
> Average cached tokens are $0.5 \times 6{,}000 = 3{,}000$, so the hit rate is $3{,}000 / 6{,}500 \approx 46\%$. Average saving is $3{,}000 / 10{,}000 = 0.3$ s. About half the requests are still slow, far more than the slowest 5%, so p95 falls in the miss group.

> [!question] 6. Spiral link: continuous batching  
> Chunked prefill shortens the freezes. Does it remove the work of processing a long prompt?

> [!check]- Answer & Why  
> No. It divides the same prompt work across more batch steps so decoding can progress between or alongside the pieces. Avoiding the work requires reuse, such as a valid prefix-cache hit, or a shorter prompt.

### Retention Anchors

**Lean primitives**

- **Queueing:** queue wait rises first because demand exceeds completion capacity.
- **Prefill interference:** long prompts cause token pauses in other requests.
- **Preemption:** preemption count rises, and victims can freeze midway.
- **Cache miss:** hit rate falls and prefill lengthens.

**Causal edges**

- Longer outputs → more time in system and more KV tokens → possible preemption
- Preemption → evicted work returns → possible queueing
- Cache miss → more prefill → possible prefill interference and queueing

**Refuted**

- "Every spike needs more GPUs." First find the part of the lifecycle that changed.
- "Normal average TPOT means smooth streaming." One long freeze can hide in the average.
- "High tokens/s means users start quickly." Total throughput does not measure TTFT.
