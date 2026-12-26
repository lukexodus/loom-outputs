## The Capacity Plan: From Workload to Fleet

### Advance Organizer

**Goal.** You will turn a new LLM workload into a memory budget, a precision choice, a routing and caching design, a replica count, a service-level check and a spending limit. A **replica** is one copy of the model server on its GPU, and the **fleet** is all your replicas together.

**What you already have**

- **Latency budgets:** time to first token (TTFT) is queue wait plus prefill plus the first decode step, and each later token costs one time per output token (TPOT).
- **Choosing a precision:** memory, speed and quality are decided together, with quality checked task by task.
- **Cache affinity:** a prefix cache helps only if the request reaches a replica that holds the prefix.
- **Cold starts and load shedding:** a spike can arrive faster than a new replica can start, so you need standing capacity and a way to refuse excess work.

**Use this procedure** before launching a workload, or when its traffic, prompts, model or price changes.

**Two new tools**

- An **assumption log** is a written list of every input you did not derive yourself. Each row gives the value, where it came from and what it affects.
- A **sensitivity check** changes one assumption to a plausible bad value and recomputes. It asks whether a *decision* changes: replica count, pass or fail on a target, or within or over budget.

```mermaid
flowchart TD
    W["Workload: lengths, peak rate, targets, budget"] --> P["1. Precision, gated by evaluation"]
    P --> M["2. Memory per replica"]
    P --> S["3. Latency check from traces and load sweep"]
    M --> N["4. Replicas: larger of rate need and memory need, plus spare"]
    S --> N
    N --> G["5. Routing, caching, fallback"]
    G --> C["6. Cost and circuit breakers"]
    C --> K{"7. Sensitivity check: does a decision flip?"}
    K -- yes --> R["Change a lever or measure the input"]
    R --> P
    K -- no --> D["Plan plus assumption log"]
```

---

> [!question] Entry Prediction  
> A colleague writes this plan for an 8-billion-weight model in 16-bit:
>
> "The GPU has 48 GB and weights take 16 GB, so 32 GB is free for the KV cache. The GPU does 300 TFLOP/s and each token needs 16 GFLOP, so it makes 18,750 tokens/s. We need only 1,500 tokens/s, so one GPU is enough and each token takes 0.05 ms."
>
> Name at least three places where this fails.

> [!check]- Answer & Why
>
> - **Decode latency is not set by FLOP/s.** Each decode step must read the weights from memory. At 900 GB/s, 16 GB takes about 17.8 ms, over 300 times longer than the arithmetic estimate.
> - **32 GB is not all free.** Runtime buffers, activations and headroom also need memory.
> - **An average token rate says nothing about TTFT.** Requests can wait in a queue while total tokens per second looks healthy.
> - **There is no spare.** Losing the one replica stops the service.
> - **Nothing is labeled as assumed.** "18,750" looks exact, but it assumes the GPU reaches its peak compute rate.

---

### Conceptual Why + Worked Example

#### Why the order matters

Precision comes first because it changes both memory and speed. Memory and latency come next because each can independently force you to add replicas. Cost comes after replica count because the replicas are the cost. The sensitivity check comes last because you can only test a decision after making it.

#### The unseen workload

A customer-support assistant. All GPU specifications and prices in this unit are invented for practice.

| Item | Value |
| --- | --- |
| Peak arrival rate | 6 requests/s |
| Average arrival rate over a month | 2 requests/s |
| Prompt | mean 1,650 tokens, including a 1,000-token system prompt shared by everyone |
| Output | mean 250 tokens, `max_tokens` 600 |
| Prompt + output, 95th percentile (p95) | 3,500 tokens |
| Service targets (SLOs) | p95 TTFT ≤ 1.0 s, p95 TPOT ≤ 50 ms, over 28 days |
| Monthly budget | $5,000 |
| Model | 32 layers, 32 query heads, 8 key/value heads, head dimension 128, 8 billion weights (the shape of Llama 3.1 8B) |
| GPU | 48 GB, 900 GB/s, 300 TFLOP/s, $2.00/hour |
| Cold start | 5 minutes |

#### Start with the traces

These gateway records come from a test run with prefix caching **off**. Times are in seconds on one clock.

```json
{"id":"r1","prompt":1480,"out":201,"arrive":10.00,"start":10.02,"first":10.25,"last":18.25,"status":"ok"}
{"id":"r2","prompt":3000,"out":501,"arrive":10.10,"start":10.55,"first":10.97,"last":30.97,"status":"ok"}
{"id":"r3","prompt":2100,"out":0,"arrive":10.20,"start":10.70,"first":null,"last":null,"status":"cancelled"}
```

| Request | Queue wait | TTFT | TPOT | Reading |
| --- | --- | --- | --- | --- |
| r1 | 0.02 s | 0.25 s | 8.00 ÷ 200 = 40 ms | Little waiting |
| r2 | 0.45 s | 0.87 s | 20.00 ÷ 500 = 40 ms | Half of TTFT is queueing |
| r3 | 0.50 s | none | none | Count it as cancelled; do not drop it silently |

For r2, the time after admission is 0.42 s. A 3,000-token prefill at 8,000 tokens/s takes 0.375 s, and one decode step adds 0.04 s. That matches, so log **effective prefill speed = 8,000 tokens/s**.

#### Step 1: Choose precision

*Why first: every later number depends on it.*

A 4-bit candidate was compared with 16-bit on identical inputs, 500 per task.

| Task slice | 16-bit correct | 4-bit correct | Change |
| --- | --- | --- | --- |
| Intent labeling | 94.0% | 93.8% | −0.2 points |
| Policy questions | 91.0% | 90.6% | −0.4 points |
| Refund arithmetic | 88.0% | 79.0% | **−9.0 points** |

The quality gate is that no slice may drop more than 1 point. **Decision: keep 16-bit.**

The loss from 4-bit is not uniform. Two tasks barely move and one breaks, and the overall average of −3.2 points describes none of them. Read the answers that flipped from right to wrong before deciding.

#### Step 2: Memory per replica

*Why: this sets how many requests one replica can hold at once.*

Each token stores a key and a value in every layer, for each key/value head:

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

Use the **8** key/value heads, not the 32 query heads. This is grouped-query attention, and using 32 would overstate the cache fourfold.

Now apply the GPU memory budget. Weights are 8 billion × 2 bytes = 16 GB. Allow 4 GB of runtime overhead and 10% headroom (4.8 GB).

$$
\text{cache} = 48 - 16 - 4 - 4.8 = 23.2 \text{ GB}
$$

$$
\text{capacity} = \frac{23.2 \times 10^9}{131{,}072} \approx 177{,}000 \text{ tokens}
$$

$$
\text{sequences} = \left\lfloor \frac{177{,}000}{3{,}500} \right\rfloor = 50
$$

The symbol $\lfloor\ \rfloor$ means round down, and $\lceil\ \rceil$ means round up.

If the 1,000 shared tokens are stored once, each request adds only 2,500, giving $(177{,}000-1{,}000)/2{,}500 \rightarrow 70$ sequences. **Plan with 50** and treat caching as spare margin.

#### Step 3: Latency check

*Why: fitting in memory does not mean responding in time.*

**Decode, one request alone.** The per-token floor is weight bytes ÷ bandwidth:

$$
\frac{16 \text{ GB}}{900 \text{ GB/s}} \approx 17.8 \text{ ms}
$$

That caps one stream near 56 tokens/s. Compare the arithmetic-only figure: $16 \text{ GFLOP} / 300 \text{ TFLOP/s} \approx 0.053$ ms. Bandwidth is the slower limit, so it governs. The observed 40 ms sits above the floor and under the 50 ms target.

**Prefill at p95.** Suppose the p95 prompt is 3,000 tokens. Then TTFT is about $0.375 + 0.04 + \text{queue wait}$, which leaves about 0.58 s for queueing.

**Load sweep.** Send increasing traffic to one replica, 1,000 requests per level, and read the TTFT histogram.

| Rate | Output tokens/s | ≤0.5 s | 0.5–1 s | 1–2 s | >2 s | p95 TPOT |
| --- | --- | --- | --- | --- | --- | --- |
| 2.5 req/s | 625 | 840 | 150 | 10 | 0 | 38 ms |
| 3.0 req/s | 750 | 700 | 270 | 28 | 2 | 42 ms |
| 3.5 req/s | 875 | 560 | 300 | 110 | 30 | 47 ms |

The nearest-rank p95 is request number 950. At 3.0 req/s, 970 requests finish within 1 s, so it passes. At 3.5 req/s only 860 do, so it fails.

Output tokens per second **rose** while the TTFT target **broke**. An average token rate cannot show you what users wait for. **Maximum compliant rate = 3.0 req/s per replica.**

#### Step 4: Count replicas

*Why: take the larger need, because both limits must hold.*

Little's Law uses the **mean** time in system, not p95:

$$
W = 0.5 + (250-1)\times 0.04 \approx 10.46 \text{ s}
$$

$$
L = \lambda W = 6 \times 10.46 \approx 63 \text{ requests in flight}
$$

| Limit | Calculation | Replicas |
| --- | --- | --- |
| Rate | ⌈6 ÷ 3.0⌉ | 2 |
| Memory | ⌈63 ÷ 50⌉ | 2 |
| Spare for one lost replica | +1 | **3 total** |

A 5-minute cold start cannot absorb a sudden peak, so all 3 stay running.

#### Step 5: Routing, caching and fallback

*Why: the replica count holds only if traffic is spread well and failures do not multiply load.*

A second workflow, a refund agent that takes several steps, goes to a larger hosted model.

```mermaid
flowchart TD
    A["Request"] --> L{"Within rate limits?"}
    L -- no --> X["429 with retry-after"]
    L -- yes --> T{"Workflow"}
    T -- support chat --> P["Own pool: fewest outstanding tokens"]
    T -- refund agent --> B{"Budget covers reservation?"}
    B -- no --> H["Ask a human"]
    B -- yes --> M["Larger hosted model"]
    P -- "fails before first token, or breaker open" --> F["Hosted small model"]
    F -- fails --> D["Degraded reply"]
    M -- fails --> D
```

| Setting | Choice | Why |
| --- | --- | --- |
| Prompt order | System prompt first; no timestamps or request IDs in it | Matching must be token-for-token from the start |
| Balancing | Fewest outstanding tokens | Every replica holds the one shared prompt; hashing on it would send everyone to one replica |
| Tenant data | A separate cache salt per tenant for private content | Stops cross-tenant reuse |
| Timeouts | First token 3 s, between tokens 2 s, overall 30 s | 600 tokens × 40 ms is about 24 s |
| Retries | One, only before the first token, on 429 or 503, with backoff and jitter; retry budget 10% | Prevents retry pile-ups |
| Failure after streaming starts | Show that the reply was interrupted | A silent retry would splice two answers |
| Failure breaker | Opens above a set failure rate, then sends probe requests | Stops calling a failing backend |
| Overload | Support chat outranks batch work; shed excess | Protects the interactive target |

Cancel the backend request when the user leaves.

#### Step 6: Cost and circuit breakers

*Why: a fleet has a fixed cost, but an agent's cost grows with its own behavior.*

**Fleet:** $3 \times \$2.00 \times 730 \text{ hours} = \$4{,}380$ per month.

At 2 req/s average, that is about 5.26 million requests and 9.99 billion tokens, or about **$0.44 per million tokens**.

**Agent:** priced at $1 per million input tokens and $4 per million output tokens. Call 1 sends 2,000 tokens, each later call sends 1,000 more, and each returns about 300. Call 1 costs $0.0032, and each later call costs $0.001 more than the one before.

$$
\text{cost of } n \text{ calls} = 0.0032n + 0.001 \times \frac{n(n-1)}{2}
$$

| Calls | Run cost |
| --- | --- |
| 5 (typical) | $0.026 |
| 10 | $0.077 |

**Breaker:** cap each run at $0.08 and 10 calls. Before each call, **reserve** the input cost plus the cost of `max_tokens` (600). Afterward, **settle** to the actual cost. Also trip on the same tool call repeated 3 times. On trip, ask a human. Set a daily budget per tenant too.

At 20,000 runs per month, the agent costs $520. **Total: $4,900, within $5,000.** If 80\% of runs succeed, each successful task costs $0.026/0.8 \approx \$0.033$.

A hosted small model at $0.20 and $0.80 per million would cost about $0.00053 per request, or about $2,790 per month for this traffic. Self-hosting therefore needs a reason besides price, such as data control. Record that reason.

#### Step 7: Assumption log and sensitivity check

"63 requests" and "$4,900" look exact. They are only as good as these rows.

| # | Assumption | Basis | Affects |
| --- | --- | --- | --- |
| A1 | Peak is 6 req/s | Forecast, not measured | Replicas, cost |
| A2 | Overhead is 4 GB | Estimate | Sequences |
| A3 | Mean output is 250 | Pilot traces | Concurrency, load sweep |
| A4 | 3.0 req/s per replica | Measured with this length mix | Replicas |
| A5 | 20,000 agent runs, about 5 calls each | Guess | Budget |
| A6 | Fallback provider accepts our overflow and data | Unconfirmed | Fallback |

| Change one input | Recompute | Decision flips? |
| --- | --- | --- |
| Peak 6 → 7 req/s | ⌈7 ÷ 3⌉ + 1 = 4 replicas; total $6,360 | **Yes, over budget** |
| Overhead 4 → 8 GB | 41 sequences; ⌈63 ÷ 41⌉ = 2 | No |
| Mean output 250 → 500 | L ≈ 123; ⌈123 ÷ 50⌉ + 1 = 4 | **Yes** |
| Every agent run takes 10 calls | Agent $1,540; total $5,920 | **Yes** |
| Prefix hit rate → 0 | Plan never relied on it | No |

Solving for the breaking point is even more useful. Two replicas handle at most $2 \times 3.0 = 6$ req/s, so **the plan has zero rate margin during a replica loss**.

**Response:** send traffic above 6 req/s to the hosted small model. One extra req/s for one hour a day is about 108,000 requests a month, or about $57. The total becomes about $4,957, provided A6 is confirmed and that model passes the same quality gate.

---

### Faded Example

An internal document assistant. Complete steps B, D and E.

| Item | Value |
| --- | --- |
| Model | 40 layers, 8 key/value heads, head dimension 128, 16-bit, 14 billion weights |
| GPU | 48 GB, 900 GB/s, $2/hour; 4 GB overhead; 4.8 GB headroom |
| Planning length | 8,000 tokens |
| Load | 2 req/s peak; load sweep allows 1.5 req/s per replica |
| Means | TTFT 1.0 s, output 301 tokens, TPOT 45 ms |
| Budget | $5,000 per month |

> [!question] Fill the missing steps  
> **A (done).** Bytes per token = 2 × 40 × 8 × 128 × 2 = 163,840.
>
> **B (yours).** How many sequences fit on one replica?
>
> **C (done).** W = 1.0 + 300 × 0.045 = 14.5 s, so L = 2 × 14.5 = 29.
>
> **D (yours).** How many replicas, and what monthly cost?
>
> **E (yours).** 8-bit weights would occupy 15 GB including overhead beyond the nominal bits. Recompute, then write one assumption and one condition that would break this new plan.

> [!check]- Answer & Why  
> **B.** The cache gets 48 − 28 − 4 − 4.8 = 11.2 GB, which holds about 68,359 tokens, so **8 sequences**. You round down because a partial sequence cannot run to completion.
>
> **D.** Rate needs ⌈2 ÷ 1.5⌉ = 2. Memory needs ⌈29 ÷ 8⌉ = 4. Take the larger and add a spare: **5 replicas, $7,300**, which is over budget. Memory is the binding limit.
>
> **E.** The cache gets 48 − 15 − 4 − 4.8 = 24.2 GB, about 147,705 tokens, so **18 sequences**. Memory needs ⌈29 ÷ 18⌉ = 2, so the total is **3 replicas, $4,380**.
>
> **Assumption:** 8-bit passes the quality gate on every task slice. It is untested here, so this plan is conditional.
>
> **What breaks it:** a failed slice sends you back to 5 replicas. Also rerun the load sweep, because 1.5 req/s was measured at 16-bit. Keeping W = 14.5 s is cautious if decode gets faster.
>
> **Why this lever works:** smaller weights free space for the cache. KV-cache precision is a separate setting and did not change.

---

### Boundary Conditions & Failure Modes

| The procedure breaks when | Why | What to do |
| --- | --- | --- |
| Prompt or output lengths shift | The measured per-replica rate no longer applies | Rerun the load sweep |
| You add up percentiles | Phase p95s do not sum to the end-to-end p95 | Use the sum as a budget; verify by measuring |
| The spike is very short | Little's Law describes a steady average, not a burst filling a queue | Test with bursty arrivals; shed load |
| Capacity depends on cache hits | Eviction or a changed prefix removes the saving | Size for misses, or monitor hit rate with a fallback |
| Memory is nearly full | Preemption adds tail latency | Watch preemption counts and cap admitted sequences |
| Fallback shares the same rate limit or dependency | Both routes fail together | Check independence |
| The model stores its cache differently | The bytes-per-token formula no longer matches | Read the model config and serving engine documentation |
| Two assumptions move together | One-at-a-time checks miss the combination | Also test the most plausible pair |

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper or in a text file, without sizing calculators.

#### Problem 1: Build the plan

> [!question] A coding assistant
>
> - **Model:** 48 layers, 8 key/value heads, head dimension 128, 16-bit, 20 billion weights.
> - **GPU:** 80 GB, 2,000 GB/s, $4/hour. Overhead 6 GB, headroom 10%.
> - **Lengths:** p95 prompt + output 12,000 tokens. Mean output 401. Each repository has its own 4,000-token context at the start of the prompt.
> - **Traffic:** spikes to 3 req/s within one minute. Cold start is 6 minutes.
> - **Measured:** mean TTFT 0.8 s, mean TPOT 30 ms, 1.6 compliant req/s per replica with caching off.
> - **SLOs:** p95 TTFT ≤ 1.5 s, p95 TPOT ≤ 40 ms.
> - **GPU budget:** $12,000 per month.
> - **Auto-fix agent:** hosted at $1 per million input and $4 per million output. Call *k* sends 8,000 + 2,000(*k* − 1) tokens and returns about 500. `max_tokens` is 1,000. Cap is $0.15 per run.
>
> Produce: (a) the TPOT floor; (b) sequences per replica; (c) replicas and cost; (d) a fix if needed; (e) routing, caching and fallback choices; (f) how many agent calls are admitted; (g) three assumption rows and one breaking point.

> [!check]- Answer & Why  
> **(a)** 40 GB ÷ 2,000 GB/s = **20 ms**. The observed 30 ms is plausible and meets 40 ms.
>
> **(b)** Bytes per token = 2 × 48 × 8 × 128 × 2 = 196,608. The cache gets 80 − 40 − 6 − 8 = 26 GB, about 132,000 tokens, so **11 sequences**.
>
> **(c)** W = 0.8 + 400 × 0.03 = 12.8 s and L = 38.4. Rate needs 2; memory needs ⌈38.4 ÷ 11⌉ = 4. With a spare, **5 replicas, $14,600**. Over budget.
>
> **(d)** 8-bit weights, assumed to be about 22 GB, leave 44 GB, or **18 sequences**. Memory then needs 3, giving **4 replicas, $11,680**. This requires passing per-task evaluation and a new load sweep.
>
> Prefix sharing alone is not enough. With 8 repositories cached on a replica, it gives about 12 sequences, and memory still needs 4.
>
> **(e)**
>
> - Put repository context first and keep it stable.
> - Route by a hash of that context, and spill elsewhere when a replica's outstanding tokens get too high. Affinity helps here because prefixes differ by repository.
> - Salt caches per tenant.
> - Keep all replicas running, since a 6-minute start cannot meet a 1-minute spike.
> - Set timeouts and a retry budget, and fall back to an independent backend that passes the quality gate, then to a degraded reply.
>
> **(f)** Actual cost of call *k* is 0.010 + 0.002(*k* − 1). The reservation is 0.012 + 0.002(*k* − 1). Before call 8, spent 0.112 + reserved 0.026 = 0.138, so admit. Before call 9, 0.136 + 0.028 = 0.164, so trip. **8 calls.**
>
> **(g)** Sample rows: 8-bit passes every slice (untested); peak is 3 req/s (given); 1.6 req/s still holds at 8-bit (unmeasured).
>
> **Breaking point for the 4-replica plan:** three surviving replicas hold 54 sequences. 54 ÷ 12.8 ≈ **4.2 req/s**. Above that, you need overflow routing or another replica.

#### Problem 2: Diagnose the tail

> [!question] After a release, the coding assistant slows down
>
| Signal | Before | After |
| --- | --- | --- |
| p95 TTFT | 0.85 s | 2.3 s |
| p95 TPOT | 30 ms | 31 ms |
| p95 queue wait | 0.02 s | 0.03 s |
| Preemptions | 0 | 0 |
| Token-weighted hit rate | 65% | 2% |
| p95 prompt tokens | 11,000 | 11,000 |
| p95 uncached prompt tokens | 4,000 | 11,000 |
>
> Effective prefill speed is 5,000 tokens/s. Name the cause, the hypotheses you rejected, the next evidence to collect and how to verify a fix.

> [!check]- Answer & Why  
> **Cause: a cache-miss signature.** Prefill alone predicts the change: 4,000 ÷ 5,000 = 0.8 s before and 11,000 ÷ 5,000 = 2.2 s after.
>
> **Rejected:** queueing (wait is flat), preemption (count is zero) and longer prompts (length is unchanged).
>
> **Still competing:** the release changed the prefix, routing stopped sending repositories to their replicas, or entries are being evicted or expiring.
>
> **Discriminating evidence:** compare the token sequences of two requests for one repository, before and after. A difference near the start indicates cache-busting content. Identical tokens point to routing or eviction, so check replica assignment and eviction counts.
>
> **Verify:** after the fix, under comparable load, the hit rate should recover and p95 TTFT should return to the target. Adding replicas would have cost money without removing the cause.

#### Transfer: No one is waiting

> [!question] A nightly batch job  
> Summarize 2,000,000 tickets in 8 hours. One replica sustains 12 req/s in a large-batch setting, with 4 s mean time in system, and holds 60 sequences. The GPU costs $2/hour and the budget is $150 per night. Which parts of the procedure change? Size the fleet and add a spending limit.

> [!check]- Answer & Why  
> **What changes:** the target is a completion deadline, so TTFT and TPOT percentiles no longer drive the plan. Larger batches that slow each request are acceptable.
>
> **Size:** 2,000,000 ÷ 28,800 s ≈ 69.4 req/s, so ⌈69.4 ÷ 12⌉ = **6 replicas**. Memory holds, since 12 × 4 = 48 ≤ 60.
>
> **Spare:** if one of 6 is lost all night, 5 finish only 1,728,000 tickets. **7 replicas** still finish with one lost, at 7 × 8 × $2 = **$112**.
>
> **Limit:** reserve GPU spending per hour against a cap such as $130, track completed tickets, cap retries, and alert a person if progress falls behind.
>
> **Assumption to log:** 12 req/s holds for these ticket lengths. At 9 req/s, 7 replicas finish only about 1.81 million, so the plan breaks.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A new workload | Start the assumption log before the arithmetic |
| A memory question | Bytes per token, then cache budget, then sequences |
| Slow TPOT | Check weight bytes ÷ bandwidth and batching |
| Slow TTFT | Split it into queue wait and prefill |
| A proposal to lower precision | Demand paired results for every task slice |
| An agent loop | Set step, spend and repeated-call limits, and reserve before calling |

**Invariants**

- Replicas = max(rate need, memory need) + spare.
- Little's Law takes mean time; the latency target takes a percentile.
- A plan is finished only when you can say what value of which input breaks it.

**Error traps**

- A precise number built on a guess is still a guess. Write the guess down.
- FLOP/s does not set single-stream decode time.
- Average tokens per second does not show TTFT.
- One average quality score can hide a broken task.
- Using query heads instead of key/value heads inflates the cache estimate.
