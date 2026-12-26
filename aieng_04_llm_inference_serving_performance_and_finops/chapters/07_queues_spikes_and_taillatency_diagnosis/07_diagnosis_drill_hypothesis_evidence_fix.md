## Diagnosis Drill: Hypothesis, Evidence, Fix

### Advance Organizer

**Goal.** Given an incident trace you have not seen before, you will name two possible causes, find a measurement that separates them, propose a fix, and state how you will know it worked. A **trace** here means a timeline of **telemetry**, the measurements a running system records about itself.

**What you bring** (one-line refreshers):

- **Retries without retry storms:** retries need limits (a retry budget, plus backoff with random jitter) or they multiply the load on a struggling service.
- **Signatures of the usual suspects:** queueing, prefill interference, preemption and cache misses each leave a recognizable pattern across metrics.

**When to use this procedure:** a latency target is being missed and more than one explanation could be true.

**Three new ideas:**

- **Competing hypotheses** are two or more specific causal stories that could each produce the symptom.
- **Discriminating evidence** is a measurement for which those stories predict *different* results.
- **Verification after the change** is a pass/fail test, written before you apply the fix, showing that the cause is gone and users are better off.

| Step | What you do | What you write down |
| --- | --- | --- |
| 1. Localize | Find the phase and group of requests that got slow | "p95 TTFT, chat route, since 14:00" |
| 2. Compete | State two causal chains | H1: A → B → symptom. H2: C → D → symptom |
| 3. Discriminate | Predict before you look | "If H1, metric X rises. If H2, X stays flat" |
| 4. Fix | Change the thing at the start of the surviving chain | One targeted change |
| 5. Verify | Test against conditions you set in advance | Metric, threshold, window, load |

(H means hypothesis. **TTFT** is time to first token. **p95** is the value that 95% of requests are at or below.)

---

> [!question] Entry Prediction  
> Your chat service is timing out. You open the dashboard and see:
>
> - KV cache occupancy: **98%** (normally 32%)
> - Preemptions (running requests evicted to free cache space): **14 per minute** (normally 0)
> - Waiting requests: **thousands**
>
> A teammate says: "The cache is full. Halve the KV precision so twice as many tokens fit." An earlier load test showed each replica tops out at 5 requests/s, a limit it reaches well before the cache is full.
>
> Will the teammate's change end the incident? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Not on this evidence.** A full cache tells you many sequences are being held. It does not tell you *why* there are so many. More cache room gives no extra GPU time, and the replica's measured limit was throughput, not memory. If requests keep arriving faster than they can be finished, the queue keeps growing.
>
> The trap is treating **the first metric that moves with latency** as the cause. It may be a middle link in the chain, or a result of the slowness itself.

---

### Conceptual Why + Worked Example

#### Why one hypothesis is not enough

With only one story in mind, almost any busy-looking metric seems to confirm it. A second story forces you to ask which observation would come out differently if you were wrong.

Little's Law shows why this matters. Requests in flight equal arrival rate times time in system:

$$
L = \lambda \times W
$$

Anything that raises $\lambda$ (arrivals) or $W$ (time each request spends inside) raises $L$. More requests in flight means more KV cache held. So "the cache filled up" fits many different root causes.

#### The setup

- 4 replicas (identical model servers) behind a gateway. Each finishes at most **5 requests/s**.
- Users send **14 new requests/s**. A typical request is 1,500 prompt tokens + 500 output tokens.
- The gateway waits **3 s** for a first token, then retries, for up to 3 attempts in total. It has no retry budget.
- When the gateway gives up on an attempt, it does **not** cancel it. The replica keeps working on it.
- Target: p95 TTFT ≤ 2 s.

**KV cache arithmetic for this model.** It has 32 layers, 8 key/value heads, head dimension 128, and 2 bytes per element:

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 = 128\text{ KiB}
$$

Each replica has 16 GiB reserved for KV cache:

$$
\frac{16 \times 1{,}073{,}741{,}824}{131{,}072} = 131{,}072 \text{ tokens of capacity}
$$

#### The trace

| Metric | 13:59 | 14:01 | 14:04 | 14:06 |
| --- | --- | --- | --- | --- |
| Healthy replicas | 4 | **3** | 4 | 4 |
| New user requests/s | 14 | 14 | 14 | 14 |
| Attempts/s reaching replicas | 14 | 22 | 41 | 42 |
| Waiting requests (fleet) | 0 | 300 | 3,000 | 5,700 |
| KV occupancy | 32% | 97% | 98% | 98% |
| Preemptions/min per replica | 0 | 6 | 14 | 14 |
| p95 tokens per attempt (prompt + output) | 2,000 | 2,000 | 2,000 | 2,000 |
| Output tokens/s (fleet) | 7,000 | 7,500 | **10,000** | **10,000** |
| Responses delivered to users/s | 14 | 4 | ≈0 | ≈0 |

Look at the last two rows. Throughput is at its **highest** while users receive almost nothing. This is the lesson from "average tokens/sec hides the user's wait" in its most extreme form: the GPUs are busy producing answers that nobody is waiting for.

#### Step 1: Localize

The delay is before the first token, and it is queue wait. At 14:06, a new attempt waits about

$$
\frac{5{,}700 \text{ waiting}}{20 \text{ finished per second}} = 285 \text{ s}
$$

That is far beyond the 3 s timeout.

#### Step 2: Compete

- **H1 (heavier requests):** requests got longer → each holds more KV cache → fewer fit → queue and preemptions.
- **H2 (retry loop):** losing a replica caused a queue → timeouts caused retries → retries plus abandoned work now exceed even the *full* fleet's capacity → the queue sustains itself.

#### Step 3: Discriminate

Fill in the predictions **before** judging the data.

| Observation | H1 predicts | H2 predicts | Separates them? |
| --- | --- | --- | --- |
| Queue wait rises | Yes | Yes | No |
| KV cache nearly full | Yes | Yes | No |
| Preemptions rise | Yes | Yes | No |
| Retries rise | Yes (slowness causes timeouts) | Yes | No |
| Tokens per attempt | **Rises** | **Flat** | **Yes** |

Four of the five alarming metrics cannot choose between the stories. The fifth can: tokens per attempt stayed at 2,000.

A quick calculation agrees. Before the incident each replica received $14 \div 4 = 3.5$ requests/s, and each stayed about 6 s, so $L = 3.5 \times 6 = 21$ sequences. They held $21 \times 2{,}000 = 42{,}000$ tokens, which is 32% of capacity.

To reach 98% (about 128,000 tokens), H1 needs those 21 sequences to average about 6,100 tokens, three times normal. The trace instead fits **64 sequences of 2,000 tokens**. The cache is full because of *how many* requests are inside, not how big they are. **H2 survives.**

#### The causal chain

```mermaid
flowchart TD
    T["Trigger: one replica lost, 14:00 to 14:02"] --> Q["Queue wait rises"]
    Q --> TO["3 s first-token timeout fires"]
    TO --> R["Gateway sends a retry"]
    TO --> A["Abandoned attempt keeps running"]
    R --> L["Work demanded exceeds fleet capacity"]
    A --> L
    L --> Q
    L --> K["More sequences held: cache fills, preemptions rise"]
```

With 3 replicas, utilization was $14 \div 15 = 0.93$. Queues grow sharply that close to capacity, so waits crossed 3 s.

At 14:02 the fourth replica returned, and utilization from *new* requests fell back to $14 \div 20 = 0.70$. The incident did not end, because attempts were now near $14 \times 3 = 42$ per second.

So **a retry surge is not only ever a symptom.** It began as a symptom of the lost replica and then became the cause that kept the outage alive.

#### Step 4: Fix

Break the loop where it feeds itself.

1. **Cancel abandoned attempts**, including the 5,700 already waiting, by propagating cancellation from gateway to replica.
2. **Add a retry budget**, for example retries no more than 10% of new requests, with exponential backoff and jitter.

Why cancellation matters: with the budget alone, arrivals fall to $14 \times 1.1 = 15.4$ per second, but the stale queue drains only at the spare rate:

$$
\frac{5{,}700}{20 - 15.4} \approx 1{,}240 \text{ s} \approx 21 \text{ minutes}
$$

New users would wait behind dead requests for that whole period.

#### Step 5: Verify

| Check | Pass condition (set in advance) | Why this check |
| --- | --- | --- |
| Mechanism | Attempts ÷ new requests ≤ 1.1 within 2 min | The loop is broken |
| Predicted side effects | KV occupancy near 32% and preemptions near 0, with no memory change | Confirms the cache was a result |
| User outcome | p95 TTFT ≤ 2 s over 10 min, with failures counted as misses | Users are actually served |
| Harm | Errors plus rejections below 1% | The fix did not just turn users away |
| Trigger replay | In a test environment at 14 requests/s, remove a replica for 2 min; service recovers by itself after it returns | Quiet dashboards alone may only mean the trigger is gone |

**Rollback condition:** revert if errors at normal load exceed their pre-incident level.

The replay may still show some slow requests while a replica is missing, since $15.4 > 15$. That is a second finding: the fleet lacks **headroom for a lost replica**, which calls for added capacity or admission control (rejecting excess work early).

---

### Faded Example

Steps 1 and the first hypothesis are done for you. You complete the rest.

**Setup.** A support assistant runs 4 replicas, each receiving 2 requests/s. A prompt is 4,000 tokens: 3,000 of stable customer-specific instructions, then 1,000 that vary. Measured prefill speed is 8,000 tokens/s. Target: p95 TTFT ≤ 1.5 s. One gateway release changed **both** the prompt builder and the load-balancing settings.

| Metric | Before release | After release |
| --- | --- | --- |
| p95 TTFT | 0.9 s | 2.6 s |
| p95 TPOT (time per output token) | 40 ms | 40 ms |
| Arrivals per replica | 2/s | 2/s |
| p95 prompt length | 4,000 | 4,010 |
| Token-weighted cache hit rate | 68% | 4% |
| Cache evictions | Low | High |

**Localized:** TTFT is slow and decoding is not.  
**H1:** the new prompt builder puts changing content near the start → cached prefixes no longer match → more prefill → queueing.

> [!question] Faded Step A: write H2  
> Give a second causal chain for the hit-rate drop, using the other change in the release.

> [!check]- Answer & Why  
> **H2:** the new load-balancing settings dropped prefix-hash affinity (sending requests with the same prefix to the same replica) → one customer's requests scatter across replicas → each replica has its own cache, so the prefix is more often missing or already evicted → more prefill → queueing.
>
> Both changes shipped together, so **timing cannot separate them**.

> [!question] Faded Step B: choose discriminating evidence  
> Which would you check: (i) eviction count, (ii) TPOT, or (iii) the token sequences of two back-to-back requests from the same customer? State what H1 and H2 each predict.

> [!check]- Answer & Why  
> **(iii).** H1 predicts the two sequences differ somewhere inside the first 3,000 tokens. H2 predicts they are identical there but landed on different replicas.
>
> Evictions can rise under either story (many new non-matching blocks, or duplicated prefixes across replicas). TPOT is a decode measure and neither story needs it to change much.

> [!question] Faded Step C: do the arithmetic  
> Find the prefill time per request before and after. Then find the fraction of each second a replica spends on prefill (arrivals per second × prefill time, treated as a simplified estimate). Does the extra prefill alone explain the extra 1.7 s?

> [!check]- Answer & Why  
> Before: $4{,}000 \times 0.32 = 1{,}280$ uncached tokens, so $1{,}280 \div 8{,}000 = 0.16$ s. Busy fraction: $2 \times 0.16 = 0.32$.
>
> After: $4{,}000 \times 0.96 = 3{,}840$ uncached tokens, so $0.48$ s. Busy fraction: $2 \times 0.48 = 0.96$.
>
> The extra prefill is only $0.32$ s. Most of the rest is **queue wait**, because prefill work alone now takes 96% of the time and queues explode near capacity. Cache hits had been freeing prefill capacity.

**The evidence comes back:** request one begins `Request time: 09:02:11` and request two begins `Request time: 09:02:14`. They diverge within the first few tokens.

> [!question] Faded Step D: fix and verify  
> Propose the change and a verification test. What would it mean if the hit rate recovered only to 25%?

> [!check]- Answer & Why  
> **Fix:** move the timestamp after the stable instructions (stable content first, variable content last), or remove it if unused.
>
> **Verify:** over a 30-minute window at 2 or more requests/s per replica, token-weighted hit rate returns to at least 60% and p95 TTFT is ≤ 1.5 s. Also confirm that answers needing the current time are still correct.
>
> **If it recovers only to 25%:** H1 was real but incomplete. Check H2 next. Two causes can be true at once, and verification is how you find the one you missed.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure breaks | What to do |
| --- | --- | --- |
| Neither prediction matches | Both hypotheses are wrong | Write a third; do not bend the data to fit |
| Two causes act together | Fixing one gives partial recovery | Treat the leftover gap as a new symptom |
| The separating metric is not logged | You are left guessing | Add the logging, or try a small reversible change as a test |
| Load drops while you verify | Any fix appears to work | Compare at matched load, or replay it |
| Cancelled or rejected requests are left out | Percentiles improve because slow users vanished | Count them as misses |
| Very few requests in the window | Tail percentiles jump around | Lengthen the window |

A live outage may require **mitigation** (stopping the harm) before you are certain of the cause. Choose a reversible action, record the evidence first, and finish the diagnosis afterward.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the stuttering stream  
> Since 10:00, users say chat replies freeze mid-sentence. Each replica has the same 16 GiB KV pool (128 KiB per token), and prefill speed is 8,000 tokens/s.
>
> - p95 TPOT: 30 ms → **69 ms** (target ≤ 50 ms). A typical reply is 200 tokens.
> - Gaps between tokens show two humps: about **30 ms** and about **7.5 s**.
> - KV occupancy: normally 46%, with peaks of **92%**.
> - Preemptions: 1 per minute per replica, out of 360 completed requests per minute.
> - A document-summary job started at 10:00, sending each replica one **60,000-token** prompt per minute.
>
> Give two hypotheses, the discriminating evidence, a verdict with numbers, a fix, and a verification test.

> [!check]- Answer & Why  
> **H1 (prefill interference):** each long document's prefill stalls the decoding of other sequences.  
> **H2 (preemption):** the cache fills, and evicted sequences pause until restored or recomputed.
>
> **Discriminating evidence:** under H1, all streams on one replica freeze **at the same instant**, when a document starts. Under H2, only the evicted sequence freezes, at its own preemption event.
>
> **Verdict: H1 explains the p95.**
>
> - Stall length: $60{,}000 \div 8{,}000 = 7.5$ s, matching the second hump.
> - Effect on one reply: $7{,}500 \text{ ms} \div 199 \approx 38$ ms added, so $30 + 38 = 68$ ms, close to the observed 69 ms.
> - Preemption touches about $1 \div 360 \approx 0.3\%$ of requests. Moving p95 requires more than 5% to be affected.
>
> The cache peak is real but secondary: one document holds $60{,}000 \times 128$ KiB $\approx 7.3$ GiB, about 46% of the pool, and $46\% + 46\% = 92\%$. That can explain the occasional preemption.
>
> **Fix:** enable chunked prefill (process long prompts in pieces between decode steps), or send the summary job to separate replicas. Chunking slows the document's own first token and does not shrink its cache use. Separate replicas address both but need capacity.
>
> **Verify:** with the summary job still running at the same rate, p95 TPOT ≤ 50 ms over 30 minutes, the 7.5 s hump gone, preemptions no higher, and the summaries still meeting their deadline.

> [!question] Transfer: audit a success claim  
> After an overload, a team adds admission control and reports: "SLO attainment rose from 88% to 98.6%."
>
|  | Before | After |
| --- | --- | --- |
| Requests sent by users | 1,000 | 1,000 |
| Rejected with 429 (too many requests) | 0 | 300 |
| Completed | 1,000 | 700 |
| Completed within target | 880 | 690 |
>
> Did it work? What should the verification rule have said?

> [!check]- Answer & Why  
> **No.** The team divided by completed requests: $690 \div 700 = 98.6\%$. Counting every user request gives $690 \div 1{,}000 = 69\%$, down from 88%. Fewer users were served well.
>
> The rule should have fixed the denominator in advance (all user requests, with rejections counted as misses), capped the rejection rate, and matched the load. Admission control can be a sound tool, but here the threshold appears too strict: before the change, 880 requests met the target, and afterward only 690 did at the same demand. `[Inference]` Loosening the limit and retesting is the natural next step.

---

### Retention Anchors

**Decision triggers**

- A metric "explains" the incident → ask what a different cause would show for the same metric.
- Cache full → check whether requests got **bigger** or there are simply **more** of them.
- Trigger gone but latency still bad → look for a loop that feeds itself, especially retries.
- Every stream freezes together → suspect shared work such as a long prefill. One stream freezes alone → check its own preemption.

**Invariants**

- Evidence that both hypotheses predict cannot choose between them.
- Write the predictions and the pass condition **before** looking at the results.
- Count failed and rejected requests in user-facing results.

**Error traps**

- "It moved when latency moved, so it caused it."
- "Retries are just a symptom."
- "Throughput is high, so users are fine."
- "The dashboard went quiet after the change, so the change worked."
