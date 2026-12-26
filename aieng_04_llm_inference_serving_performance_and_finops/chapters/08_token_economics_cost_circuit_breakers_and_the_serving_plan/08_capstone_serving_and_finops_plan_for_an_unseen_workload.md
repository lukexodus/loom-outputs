## Capstone: Serving and FinOps Plan for an Unseen Workload

### Advance Organizer

This is the last unit of the course. So far you have solved memory, latency, routing and cost problems mostly one at a time. Here you join them for a workload you have not seen before.

**What you bring** (one line each):

- **Circuit breakers for backends:** stop sending traffic to a backend that keeps failing, then test it with a few probe requests.
- **Diagnosis drill:** state competing hypotheses, find evidence that separates them, fix, then verify.
- **Break-even:** self-hosting wins when monthly volume is high enough to pay for the fixed fleet.
- **Runaway agents:** cap steps and spend, detect repeated calls, and choose what happens on a trip.
- **Capacity plan:** turn peak arrival rate and a measured per-replica limit into a replica count with a spare.

**Two new ideas:**

- An **integrated serving and cost plan** is one document in which every number comes from the workload or a measurement and feeds a later decision.
- A **failure-scenario walkthrough** is a rehearsal on paper. You break something on purpose, then trace the first signal, the control that trips, what the user sees and what it costs.

> [!question] Entry Prediction  
> Peak load is 12 requests per second (req/s). With the shared system prompt cached, one replica meets the latency targets up to 4 req/s. Without cache hits, the limit is 3 req/s. You need enough replicas for peak plus one spare, at $2.00 per replica-hour and 730 hours per month.
>
> A teammate adds the current time to the **first line** of the system prompt. Does this change the latency plan, the cost plan, or both? By how many dollars?

> [!check]- Answer & Why  
> **Both.** The changing first line gives every request a different first block. Block hashes are chained, so every later block misses too.
>
> - With cache: $12 / 4 = 3$, plus 1 spare $= 4$ replicas, or $5,840 per month.
> - Without cache: $12 / 3 = 4$, plus 1 spare $= 5$ replicas, or $7,300 per month.
>
> Keeping the SLO costs $1,460 more each month. Keeping 4 replicas instead removes your spare at peak. A one-line prompt edit is a capacity change.

---

### Concrete-to-Abstract Model

#### Concrete: two requests from the gateway log

Times are in seconds from arrival. Both use the same model.

```plaintext
req  t_arrive  t_start  t_first  t_last  prompt  cached  output
A    0.00      0.04     0.21     10.97   3000    2000    300
B    0.00      2.90     3.40     14.16   3000    0       300
```

| Measure | A | B |
| --- | --- | --- |
| Queue wait (`t_start − t_arrive`) | 0.04 s | 2.90 s |
| Prefill + first token | 0.17 s | 0.50 s |
| TTFT (time to first token) | 0.21 s | 3.40 s |
| TPOT (time per output token after the first) | 36 ms | 36 ms |
| Output tokens ÷ end-to-end time | 27 tokens/s | 21 tokens/s |

The user of B waited **16 times longer** to see anything. The tokens-per-second figure fell by only about a fifth. An average speed spreads the initial wait across the whole answer and hides it.

#### Representational: the histogram

TTFT for 1,000 requests from one busy morning:

| TTFT bucket (s) | Requests | Cumulative |
| --- | --- | --- |
| 0 to 0.25 | 520 | 520 |
| 0.25 to 0.5 | 330 | 850 |
| 0.5 to 1 | 60 | 910 |
| 1 to 2 | 10 | 920 |
| 2 to 4 | 80 | 1,000 |

The mean is roughly 0.5 s. The 95th percentile (p95), the 950th request in sorted order, is between 2 and 4 s. There are two humps, so look for two hidden populations, such as requests like A and requests like B.

#### Structural: how the plan connects

```mermaid
flowchart TD
    W["Workload: lengths, arrivals, SLOs, budget"] --> M["Memory: KV bytes and concurrency"]
    W --> P["Prompt layout and prefix cache"]
    M --> R["SLO-compliant rate per replica"]
    P --> M
    P --> R
    R --> F["Replica count"]
    F --> C["Monthly cost"]
    C --> G["Gateway: routing, limits, fallback"]
    G --> B["Cost circuit breakers"]
    B --> X["Failure walkthrough"]
    X -->|"a scenario breaks SLO or budget"| W
```

The arrow back to the top means you change a requirement or a design choice and run the chain again.

#### Abstract: the invariant

> **A plan is valid only if one set of design choices meets the SLOs and the budget, both on a normal day and in each rehearsed failure.** A failure may use a degraded mode, but only one that you chose in advance.

---

### Worked -> Faded Practice + Misconception Repair

All hardware figures, prices and measurements below are **invented for practice**. They are not vendor quotes or benchmarks.

#### Worked Step 0: write down the workload

**TicketDesk** is a support assistant for an online shop.

| Item | Value |
| --- | --- |
| Chat prompt | 3,000 tokens: 2,000 shared and stable, 1,000 variable |
| Chat output | 300 tokens on average |
| Planning length (p95 of prompt + output) | 4,000 tokens |
| Peak arrival rate | 12 req/s, lasting 15 minutes |
| SLO, over 28 days | p95 TTFT ≤ 1.5 s, p95 TPOT ≤ 50 ms |
| Monthly chat volume | 3 million requests |
| Refund agent | 3,000 runs per month |
| Total budget | $7,000 per month |
| Model | 8 billion weights, 32 layers, 8 key/value heads, head dimension 128, 16-bit |
| GPU | 48 GB, 800 GB/s, 300 TFLOP/s, $2.00 per hour |

A TFLOP is one trillion arithmetic operations. The model has the shape of Llama 3.1 8B.

**Why first:** an SLO needs a percentile, a threshold and a window. Without all three you cannot say whether a plan passed.

#### Worked Step 1: memory budget

The KV cache stores a key and a value for each past token so they are not recomputed.

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

The factors are: key and value, layers, key/value heads, head dimension, bytes per number.

Weights take $8 \times 10^9 \times 2 = 16$ GB. Allow 4 GB for runtime and activations (an assumption to measure).

$$
\text{KV budget} = 48 - 16 - 4 = 28\text{ GB}
$$

$$
\text{capacity} = \frac{28 \times 10^9}{131{,}072} \approx 213{,}600 \text{ tokens}
$$

- Without sharing: $213{,}600 / 4{,}000 \approx 53$ sequences.
- With the 2,000-token prefix stored once: $(213{,}600 - 2{,}000) / 2{,}000 \approx 105$ sequences.

**Why:** this is a ceiling on concurrency, whatever the compute speed. Fixed-size blocks allocated on demand, with a table mapping each request to its blocks (the idea behind **PagedAttention**), reduce wasted space. They do not make each token's bytes smaller.

#### Worked Step 2: which hardware limit applies to which phase?

**Decode** produces one token at a time and must read the weights for each step. For one request alone:

$$
\text{TPOT floor} = \frac{16 \text{ GB}}{800 \text{ GB/s}} = 20 \text{ ms}
$$

**Prefill** processes prompt tokens in parallel, so compute usually limits it. At about $1.6 \times 10^{10}$ operations per token:

$$
\text{uncached: } \frac{3{,}000 \times 1.6 \times 10^{10}}{3 \times 10^{14}} = 0.16 \text{ s} \qquad \text{cached: } \approx 0.053 \text{ s}
$$

These are best cases. Request B's measured 0.50 s is slower, as expected.

> **Misconception repair: "More FLOPS means faster single-stream decode."**  
> Decode does 2 operations per weight and reads 2 bytes per weight, so 1 operation per byte. The GPU can do $3 \times 10^{14} / 8 \times 10^{11} = 375$ operations per byte read. The arithmetic units wait for memory. Doubling FLOPS leaves the 20 ms floor unchanged. It can shorten compute-bound prefill.

#### Worked Step 3: measure the rate, then count replicas

A **load sweep** raises the arrival rate on one replica and records the tails.

| req/s | TTFT p95, no cache | TPOT p95, no cache | TTFT p95, cached | TPOT p95, cached |
| --- | --- | --- | --- | --- |
| 2 | 0.8 s | 30 ms | 0.4 s | 28 ms |
| 3 | 1.3 s | 38 ms | 0.7 s | 34 ms |
| 4 | 3.1 s | 52 ms | 1.2 s | 42 ms |
| 5 | 9.8 s | 70 ms | 3.6 s | 57 ms |

The largest passing rate is 3 req/s without cache and 4 req/s with it.

Check memory using Little's Law. At 4 req/s, each request stays about $0.5 + 299 \times 0.040 \approx 12.5$ s, so $L = 4 \times 12.5 = 50$ requests in flight. That is under 105, so **throughput binds, not memory**.

$$
\text{replicas} = \frac{12}{4} + 1 = 4
$$

A new replica takes 8 minutes to start (assumed). That is too slow to protect a 15-minute spike, so keep all 4 running.

**Why the spare:** if one replica fails at peak, three still serve $3 \times 4 = 12$ req/s. That is exactly at the measured limit, with no further margin.

#### Worked Step 4: unit economics

Fleet cost: $4 \times \$2 \times 730 = \$5{,}840$ per month.

Monthly tokens: $3\text{M} \times 3{,}300 = 9{,}900$ million, so the realised cost is $\$5{,}840 / 9{,}900 = \$0.59$ per million tokens.

At continuous full SLO-compliant load, one replica would serve 47.5 million tokens per hour, or $0.042 per million. The 14-fold gap is mostly idle capacity bought for spikes and failure.

Compare a small API model at $1 per million input tokens, $0.10 per million cached input tokens and $4 per million output tokens:

- One uncached request: $\$0.0030 + \$0.0012 = \$0.0042$.
- One cached request: $\$0.0010 + \$0.0002 + \$0.0012 = \$0.0024$.
- Break-even with caching: $\$5{,}840 / \$0.0024 \approx 2.43$ million requests per month.

At 3 million requests, self-hosting wins, $5,840 against $7,200. The margin would disappear if volume fell by about a fifth.

#### Worked Step 5: should you quantize to 4-bit?

Run the same inputs through both versions and inspect the answers that flip.

| Task slice (200 inputs each) | 16-bit passes | 4-bit passes | Pass → fail | Fail → pass |
| --- | --- | --- | --- | --- |
| FAQ answers | 192 | 190 | 5 | 3 |
| Refund arithmetic | 182 | 150 | 38 | 6 |
| Tool-call JSON | 196 | 181 | 17 | 2 |

**Decision: stay at 16-bit.** The SLO is already met, memory does not bind, and two slices fail the quality gate (no slice may drop more than 2 percentage points).

> **Misconception repair: "4-bit degrades every task equally."**  
> FAQ fell by 1 point, JSON by 7.5 and arithmetic by 16. One blended score would hide where the damage is. Also, weight quantization does not automatically shrink the KV cache. KV precision is a separate setting.

#### Worked Step 6: gateway, caching and fallback

The **gateway** is the single service every model call passes through.

| Workflow | Primary | Fallback | Last resort | Priority |
| --- | --- | --- | --- | --- |
| Chat | Self-hosted | Small API model | Help articles and a support ticket | High |
| Refund agent | Large API model | Hold the case | Human agent | Medium |
| Nightly summaries | Self-hosted, off-peak | Wait | Run next night | Low, shed first |

**Design questions, with recommendations:**

| Question | Recommendation and reason |
| --- | --- |
| Route by a hash of the first prompt block? | **No.** All chats share it, so they would all hit one replica. Route to the replica with the least token-weighted outstanding work. |
| Keep follow-up turns on one replica? | **Yes, with a load limit.** Hash the conversation ID and overflow when that replica is busy. |
| How should the prompt be ordered? | **Stable first, variable last.** Put timestamps and request IDs at the end. |
| Should tenants share cached blocks? | **Not across trust boundaries.** Add a tenant-specific cache salt if the service gains other customers. |
| Retry after streaming has started? | **No silent retry.** Send a visible error so two different answers are never spliced together. |

**Protective settings (starting values):**

- Set per-tenant requests-per-minute and tokens-per-minute token buckets. Return 429 with `retry-after`.
- Cap chat `max_tokens` at 800.
- Use a 4 s first-token timeout, a 3 s idle timeout between tokens and a 60 s overall deadline.
- Retry only retryable errors, once, with exponential backoff and jitter. Retries may not exceed 10% of requests.
- Open the backend breaker when 10 of the last 20 attempts fail. After 30 s, go half-open and send 3 probes.
- When a client disconnects, cancel the upstream call so that its work stops.

#### Worked Step 7: per-workflow cost circuit breakers

The refund agent resends a growing context at every step. It starts at 4,000 input tokens, adds 2,000 per step and typically outputs 500 per step. The large model costs $3 per million input and $15 per million output tokens.

| Run | Input tokens | Output tokens | Cost |
| --- | --- | --- | --- |
| Typical, 6 steps | 54,000 | 3,000 | $0.207 |
| Capped, 8 steps | 88,000 | 4,000 | $0.324 |

If 80% of typical-cost runs succeed, the cost per successful task is $\$0.207 / 0.8 = \$0.26$. Failed runs still cost money.

**Controls:**

- Each run: at most 8 steps and $0.35.
- Loop detector: the same tool with the same arguments 3 times asks a human.
- **Reserve, then settle:** before step 3, reserve $8{,}000$ input tokens plus a maximum of 800 output tokens, which is $\$0.024 + \$0.012 = \$0.036$. Replace the reservation with actual usage afterwards.
- Monthly windows: $650 for the agent and $500 for chat fallback.
- Daily fallback window: $100.

**Budget check:** $\$5{,}840 + \$650 + \$500 = \$6{,}990 \le \$7{,}000$.

#### Worked Step 8: failure-scenario walkthrough

| Injected failure | First signal | Control and user effect | Money and capacity effect |
| --- | --- | --- | --- |
| Timestamp at prompt start | Cache hit rate drops to near 0 | Alert, then roll back the prompt; users see slow first tokens | Fleet limit drops from 16 to 12 req/s, so the spare is gone |
| One replica dies at peak | Errors from one backend | Its breaker opens; interrupted streams show an error | Three replicas carry 12 req/s with no margin |
| Whole fleet fails at peak | All backends time out | Fallback to API, then help articles when the cap trips | About $181 per hour; the $100 daily cap lasts about 33 minutes |
| Agent loops | Same call repeats | Loop detector asks a human | Run stops at or before $0.35 |
| Traffic doubles to 24 req/s | Waiting requests climb | Shed batch, overflow to API, then return 429 | Overflowing 8 req/s costs about $121 per hour |

The fleet-failure row also needs about 2.4 million API tokens per minute. If your provider quota is lower, the fallback exists only on paper.

To diagnose slowness, match the signature before changing anything:

| Signature | Discriminating evidence |
| --- | --- |
| Queueing | Waiting count and queue wait rise together |
| Prefill interference | Gaps between tokens spike when long prompts arrive; consider chunked prefill |
| Preemption | KV cache is full and the preemption count rises |
| Cache miss | Cached tokens fall and prefill time rises for similar prompts |

#### Worked Step 9: assumption log and sensitivity

| Assumption | What breaks if it is wrong | Check |
| --- | --- | --- |
| Cache-on sweep matches production | 4 replicas may be too few | Replay real prompt lengths and hit rates |
| 4 GB overhead | Memory capacity is overstated | Read memory use under load |
| 3M monthly requests | Below 2.43M, the API is cheaper | Review volume monthly |
| 15-minute spikes | Longer spikes may justify autoscaling | Plot arrival rate over time |
| No charge for API cache writes | API costs are understated | Read the provider's price sheet |

> **Misconception repair: "Plan latency first, then plan cost separately."**  
> Prompt order changed replica count. A first-token timeout triggers fallback, which spends money. A spending cap changes what users receive. Each choice has both a latency effect and a cost effect, so review them in the same table.

---

#### Faded Practice: when memory takes over

A new workload uses a **40-layer** model with 8 key/value heads, head dimension 128 and 16-bit numbers. Weights take 20 GB and overhead 4 GB on the same 48 GB GPU.

- Planning length is 6,000 tokens, with no shared prefix.
- The load sweep passes the SLOs up to 2 req/s, using short test requests.
- Real requests stay in the system for 14 s.
- Peak is 6 req/s, you need one spare, and the budget is $6,000 per month.

**Given:** bytes per token $= 2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$.

> [!question] Faded Step 1: how many sequences fit?

> [!check]- Answer & Why  
> $48 - 20 - 4 = 24$ GB. Then $24 \times 10^9 / 163{,}840 \approx 146{,}400$ tokens, and $146{,}400 / 6{,}000 \approx 24$ sequences. Round down because a partial sequence cannot be served.

> [!question] Faded Step 2: can one replica really take 2 req/s? How many replicas do you need?

> [!check]- Answer & Why  
> $L = 2 \times 14 = 28$, which exceeds 24. Memory binds: $\lambda = 24 / 14 \approx 1.7$ req/s. Then $6 / 1.7 = 3.5$, which rounds up to 4, plus 1 spare gives **5 replicas** at $7,300. The short-request sweep did not represent production lengths.

> [!question] Faded Step 3: propose one change that fits the budget, and name its risk.

> [!check]- Answer & Why  
> Cap prompt plus output at 5,000 tokens: $146{,}400 / 5{,}000 \approx 29$ sequences, which covers 28. If the sweep's 2 req/s holds at real lengths, you need $6/2 + 1 = 4$ replicas, or $5,840.
>
> **Risks:** truncation may hurt answers, and 29 against 28 is very tight. Test quality per task, rerun the sweep with real lengths and watch preemptions. The 14 s figure is conservatively held unchanged here.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Explain how weight quantization could change both latency and cost, and why it might change neither your SLO result nor your bill.

> [!check]- Answer & Why  
> Fewer weight bytes mean less data to read at each decode step, which can lower TPOT. They also free memory for KV cache. If TPOT or memory was the binding limit, the rate per replica may rise and the replica count may fall.
>
> If queue wait or compute-bound prefill is the limit, gains are smaller. Replicas come in whole numbers, so a modest gain may not remove one. Quality can also fail on particular tasks, which rules the change out whatever it saves.

> [!question] 2. Unseen workload: write the whole plan  
> Use the TicketDesk model, GPU and API prices. A report service has:
>
> - 1,000-token prompts with no shared prefix, and 1,000-token outputs
> - planning length of 2,500 tokens
> - peak of 5 req/s, of which 3 req/s is interactive and 2 req/s can wait until night
> - a measured SLO-compliant limit of 1.5 req/s per replica, at TPOT 40 ms and TTFT 0.4 s
> - 2 million requests per month and a $6,000 budget
>
> Without a sizing calculator, state the binding limit, replica count, cost, self-host or API choice, gateway design, breakers and one rehearsed failure.

> [!check]- Answer & Why  
> **Memory:** $213{,}600 / 2{,}500 \approx 85$ sequences. Each request stays about $0.4 + 999 \times 0.040 \approx 40$ s, so $L = 1.5 \times 40 = 60$. Throughput binds.
>
> **Replicas:** sizing for all 5 req/s gives $\lceil 5/1.5 \rceil + 1 = 5$ replicas, or $7,300, which is over budget. The symbol $\lceil\ \rceil$ means round up. Defer the 2 req/s of batch work: $\lceil 3/1.5 \rceil + 1 = 3$ replicas, or $4,380. Confirm that night capacity can finish the backlog.
>
> **API comparison:** one request costs $\$0.001 + \$0.004 = \$0.005$, so 2 million cost $10,000. Self-host.
>
> **Gateway:** use least token-weighted outstanding work. Prefix caching offers little here. Give interactive work priority and shed batch first. Set the overall deadline well above 40 s, and set the output cap from the measured length distribution.
>
> **Breakers:** backend failure breaker, plus monthly and daily API fallback caps. For example, reserve $1,000 per month and $100 per day. Fleet plus reserve is $5,380.
>
> **Rehearsal:** if one of 3 replicas dies at peak, two carry 3 req/s, which meets the interactive limit with batch paused. If all fail, fallback costs $3 \times 3{,}600 \times \$0.005 = \$54$ per hour, so check the API quota too.
>
> **Also:** this workload is decode-heavy, so quantization is worth testing on each task slice.

> [!question] 3. Injected incident  
> After a TicketDesk release, arrival rate and cache hit rate are unchanged. Mean output rose from 300 to 900 tokens. KV cache use is pinned near 100%, preemptions jumped from 0 to 40 per minute and p95 TPOT is failing. Diagnose it, act and verify.

> [!check]- Answer & Why  
> **Diagnosis:** longer outputs hold memory longer. At 4 req/s, time in system is now roughly $0.5 + 899 \times 0.042 \approx 38$ s, so $L \approx 152$. Average unique tokens per sequence are about 1,900, so only about $(213{,}600 - 2{,}000)/1{,}900 \approx 111$ fit. The result is preemption.
>
> **Ruled out:** unchanged arrival rate argues against a traffic spike, and unchanged hit rate argues against cache loss.
>
> **Act:** roll back the release. If that takes time, lower the output cap, shed batch work and overflow within the fallback budget. Note that the existing 800 cap was too loose to prevent this.
>
> **Verify:** output lengths return to normal, preemptions return to 0, p95 TPOT is at most 50 ms and fallback spend stops rising.

---

### Retention Anchors

**Core primitives**

- KV bytes per token $= 2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes}$
- KV budget $=$ VRAM $-$ weights $-$ overhead
- Requests in flight: $L = \lambda W$
- Single-stream TPOT floor $=$ weight bytes $\div$ bandwidth
- Replicas $= \lceil \text{peak rate} / \text{compliant rate} \rceil + \text{spare}$
- Cost per million tokens $=$ cost $\div$ millions of tokens served

**Causal edges**

- Cache miss → more prefill → lower compliant rate → more replicas → higher cost
- Longer output → longer time in system → more concurrency → full KV cache → preemption
- Backend failure → fallback → per-token spend → budget breaker → degraded mode

**Boundary conditions**

- A replica limit holds only for the lengths, hit rate and settings you tested.
- Average tokens/s cannot tell you p95 TTFT.
- Quantization is accepted per task slice, not on one average.
- A fallback counts only if its quota, quality and budget can carry the traffic.
- A plan is finished when its failures have been rehearsed and its assumptions have a named check.
