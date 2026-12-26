## Model Routing: Matching Requests to Model Tiers

### Advance Organizer

**Where you are.** The LLM gateway is the single service every model request passes through. It holds a routing table of models and backends and writes a unified usage log. This unit covers the decision it makes for each request: **which model should answer?**

**What you bring.** Quality must be measured separately for each task, providers charge per million tokens, and a service-level objective (SLO) is a percentile, a threshold and a time window.

**The problem.** If every request goes to one model, you either pay large-model prices for easy work or give hard work to a model that cannot do it.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Model tier** | A group of models with similar capability and price, such as "small" and "large" |
| **Task-based routing rule** | A rule that picks the tier from facts known *before* generation, such as the task name |
| **Escalation** | Sending a request to a larger tier *after* a smaller tier's answer fails an automatic check |

> [!question] Entry Prediction  
> For one task, a small-model attempt costs 30% as much as a large-model attempt. You try the small model first, and its answer passes an automatic check only **20%** of the time. Failures go to the large model. Compared with using only the large model, is this cheaper, the same or more expensive? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **More expensive, by 10%.** Let one large attempt cost 1 unit. Every request pays 0.3 for the small attempt, and 80% *also* pay 1 for the large one:
>
> $$
> 0.3 + 0.8 \times 1 = 1.1
> $$
>
> A rejected answer is still billed. Trying a cheap model first saves money only if it succeeds often enough to repay all the attempts.

### Concrete-to-Abstract Model

#### 1. A concrete case: the gateway log

A company sends every request to its large model. An excerpt from the usage log:

```text
time      req  task             tier   prompt_tok  output_tok  e2e_s  cost_usd
10:02:11  r1   invoice_extract  large  2000        200         3.6    0.009
10:02:12  r2   invoice_extract  large  2000        200         3.6    0.009
10:02:14  r3   dispute_reason   large  6000        1000        15.9   0.033
```

`invoice_extract` is **extraction**: copying named fields, such as the total, out of a document. `dispute_reason` is **multi-step reasoning**: deciding a refund dispute, where each conclusion depends on earlier ones.

The prices below are invented for this unit and are not any provider's price list.

| Tier | Input, per million tokens | Output, per million tokens | One extraction (2,000 in, 200 out) |
| --- | --- | --- | --- |
| Small | $0.20 | $0.80 | $0.00056 |
| Large | $3.00 | $15.00 | $0.009 |

The large tier costs about 16 times as much for the same extraction.

#### 2. Why tiers differ: count the bytes

Suppose you host the tiers yourself, using Llama-3-style 8-billion and 70-billion parameter shapes with 2 bytes per element. Per-token KV-cache size is:

$$
2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times \text{bytes per element}
$$

| Quantity | Small (8B) | Large (70B) |
| --- | --- | --- |
| Weight bytes | 16 GB | 140 GB |
| Layers, KV heads, head dim | 32, 8, 128 | 80, 8, 128 |
| KV bytes per token | 131,072 | 327,680 |
| KV for one extraction (2,200 tokens) | about 288 MB | about 721 MB |
| Sequences fitting in 20 GB of KV space | 69 | 27 |

The large model holds fewer requests at once in the same cache space. Each of its decode steps also reads 8.75 times as many weight bytes. For a single stream, that byte reading sets the speed floor, so a higher GPU FLOP/s rating alone does not remove the gap.

#### 3. Is the small tier good enough for *this* task?

Price cannot answer this. Run both tiers on the same 500 invoices with human-verified answers. The **automatic check** is code that requires valid JSON, an invoice ID, and `subtotal + tax = total`.

| Result on 500 invoices | Count |
| --- | --- |
| Small answer passes the check | 460 |
| …of those, actually correct | 455 |
| Small answer fails and is escalated | 40 |
| …of those, large answer is correct | 38 |
| **Small-first total correct** | **493 (98.6%)** |
| **Large-only total correct** | **495 (99.0%)** |

The team's quality gate is at least 98% correct, so small-first passes.

Notice the five answers that passed the check but were wrong. **A check can prove that an answer is broken. Passing it does not prove the answer is right.** Only a labeled evaluation slice tells you how many errors slip through.

The same rule applies to a 4-bit version of a model: treat it as a new tier candidate and test it on each task, because quality loss is not uniform across tasks.

#### 4. The structure

```mermaid
flowchart TD
    A["Request with task label"] --> B{"Routing rule"}
    B -->|"simple extraction"| S["Small tier"]
    B -->|"multi-step reasoning"| L["Large tier"]
    S --> C{"Automatic check"}
    C -->|"pass"| R["Return answer"]
    C -->|"fail: escalate once"| L
    L --> D{"Check, if one exists"}
    D -->|"pass or no check"| R
    D -->|"fail"| E["Log failure and return error"]
```

The routing rule is a dictionary lookup, and the check is an ordinary function:

```python
import json

ROUTES = {
    "invoice_extract": {"first": "small", "escalate_to": "large"},
    "dispute_reason":  {"first": "large", "escalate_to": None},
}
DEFAULT = {"first": "large", "escalate_to": None}  # task not yet evaluated

def choose_route(task):
    return ROUTES.get(task, DEFAULT)

def passes_check(reply_text):
    try:
        inv = json.loads(reply_text)
        gap = inv["subtotal"] + inv["tax"] - inv["total"]
        return bool(inv["invoice_id"]) and abs(gap) < 0.01
    except (ValueError, KeyError, TypeError):  # bad JSON, missing field, wrong type
        return False
```

Dispute reasoning goes straight to the large tier. It has no cheap, reliable check here, so a weak small-model answer could pass through unnoticed.

The `DEFAULT` route is a temporary choice for tasks you have not measured. Count how often it is used, then evaluate those tasks.

Escalation is **not** a retry:

|  | Retry | Escalation |
| --- | --- | --- |
| Trigger | A retryable error, such as a 429, 503 or timeout | A response arrived but failed the check |
| Target | Normally the same model | A larger tier |
| Cause addressed | A temporary delivery problem | Output that is not good enough |

#### 5. The invariant

A **small-model-first cascade** means: try the small tier, check the result, and use the large tier only if the check fails. Its average cost per request is:

$$
C_{\text{cascade}} = C_S + C_{\text{check}} + e \times C_L
$$

- $C_S$ and $C_L$ are the costs of one small and one large attempt.
- $C_{\text{check}}$ is the cost of checking.
- $e$ is the **escalation rate**, the fraction of requests that fail the check.

It is cheaper than large-only when $C_{\text{cascade}} < C_L$. Solving for $e$:

$$
e < 1 - \frac{C_S + C_{\text{check}}}{C_L}
$$

> **Invariant:** pick the cheapest route that passes both the task's quality gate and its latency SLO, counting the cost and time of *every* attempt.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Workload per day:** 80,000 extractions and 20,000 disputes. The extraction escalation rate is 8% (40 of 500). The code check costs almost nothing.

**Extraction SLO:** 95% of requests finish within 4 s over 7 days.

**Step 1: find the expected cost of one extraction.** *Why:* every request pays for the small attempt, but only some pay for the large one.

$$
0.00056 + 0.08 \times 0.009 = 0.00128 \text{ dollars}
$$

**Step 2: find the break-even rate.** *Why:* it shows how much the escalation rate can rise before savings vanish.

$$
e < 1 - \frac{0.00056}{0.009} \approx 93.8\%
$$

**Step 3: compute the blended cost.** *Why:* the bill mixes both workflows. **Blended cost per request** is total spend divided by total requests.

| Daily spend | Large for everything | Routed |
| --- | --- | --- |
| 80,000 extractions | $720.00 | $102.40 |
| 20,000 disputes | $660.00 | $660.00 |
| **Total** | **$1,380.00** | **$762.40** |
| **Blended cost per request** | **$0.0138** | **$0.007624** |

Extraction spend falls by about 86%, but the total falls by about 45% because disputes are unchanged.

You can also express this per million tokens delivered to callers. There are 316 million such tokens per day, so the price falls from about $4.37 to $2.41. The rejected attempts are included in the spend but not in the token count.

**Step 4: check the latency SLO.** *Why:* an escalated request waits for both models. Use $\text{E2E} = \text{TTFT} + (\text{output tokens} - 1) \times \text{TPOT}$.

| Path | TTFT | TPOT | E2E for 200 output tokens |
| --- | --- | --- | --- |
| Small only | 0.3 s | 5 ms | about 1.3 s |
| Large only | 0.6 s | 15 ms | about 3.6 s |
| Escalated (small, 0.01 s check, large) |  |  | about 4.9 s |

Every escalated request misses the 4 s threshold. With 8% escalated, at most 92% can meet it, so **this design fails the SLO** despite its low cost.

Cost would tolerate almost 94% escalation. The SLO tolerates only 5%.

**Streaming warning.** This check needs the complete output. The gateway must hold the tokens until the check passes, so the caller's time to first token includes the whole small generation. An escalated caller also waits for the large model. An average tokens/sec figure would not reveal either delay. This may be acceptable when code consumes the result, but it is a serious cost in a chat window.

#### Faded practice

The evaluation slice contains two kinds of invoice:

| Kind | Share of extractions | Failed the check |
| --- | --- | --- |
| Scanned images converted to text | 10% | 31 of 50 (62%) |
| Typed documents | 90% | 9 of 450 (2%) |

The calling application labels each request `scan` or `typed` before generation. You add a rule: scans go **directly to large**, while typed invoices stay small-first. Assume the token counts and latencies above apply to both kinds.

> [!question] Faded Step  
> Scan cost per day is $8{,}000 \times 0.009 = 72$ dollars. Now complete the rest:
>
> 1. Daily cost for the 72,000 typed invoices: $72{,}000 \times (\_\_ + \_\_ \times \_\_)$
> 2. Total daily extraction cost, compared with $102.40
> 3. The percentage of all extractions that are escalated, and whether the SLO passes
> 4. What must you re-test before release?

> [!check]- Answer & Why
>
> 1. $72{,}000 \times (0.00056 + 0.02 \times 0.009) = 53.28$ dollars.
> 2. $72 + 53.28 = 125.28$ dollars, which is **$22.88 more** per day. A 62% escalation rate is still below the 93.8% cost break-even, so cascading scans was cheaper.
> 3. $0.90 \times 0.02 = 1.8\%$. About 98.2% meet the threshold, assuming all other requests finish in time. **The SLO passes**, because scans now wait for one large attempt (3.6 s) instead of two attempts (4.9 s).
> 4. Re-run the quality slice. Scans that previously passed on the small model now go to the large one, so the 98.6% result describes the old route.
>
> **Lesson:** you pay slightly more to meet the latency target. A routing rule is useful when a fact known in advance predicts failure.

#### Misconception repair 1: "The largest model is the safe default"

**Why it is tempting:** the large model often scores higher, so using it everywhere seems to remove risk.

**Why it is wrong:** quality is only one risk. In this case the large tier costs about 16 times as much per extraction, takes 3.6 s instead of 1.3 s, and needs 2.5 times the KV bytes per token. It gains only 0.4 percentage points over the small-first route on the slice, and it still gets 5 invoices wrong. A different latency threshold, such as 2 s, would rule it out entirely. Choose per task, using measurements.

#### Misconception repair 2: "Small-first always saves money"

**Why it is tempting:** the small attempt is so cheap that it looks almost free.

**Why it is wrong:** you also pay for checking and for failures. Replace the code check with a large model acting as a judge. Reading 2,200 tokens at $3 per million costs $0.0066, even before the judge writes anything.

| Check and traffic | Cascade cost | Large only, no check |
| --- | --- | --- |
| Code check, $e = 8\%$ | $0.00128 | $0.009 |
| Judge check, $e = 8\%$ | $0.00788 | $0.009 |
| Judge check, scans with $e = 62\%$ | $0.01274 | $0.009 |

With the judge, the break-even escalation rate drops from 93.8% to about 20.4%. On scans, the cascade costs about 42% *more*.

**Cache boundary.** A small model's KV cache cannot be reused by the large model, because each model computes its own keys and values. An escalated request needs its prompt processed again, apart from any prefix the large tier has already cached for itself. Base $C_S$ and $C_L$ on the billed cached and uncached tokens in your log.

**Logging rule.** Write one row per attempt, with the same request ID, tier, check result, tokens, cost and timing. Add the rows to get the true cost of a request.

### Exit Check (Production & Transfer)

> [!question] Transfer: a text-to-SQL assistant  
> Users ask questions, and a model writes a database query. The check runs the query on a read-only copy and fails it if the database reports an error.
>
|  | Small | Large |
| --- | --- | --- |
| Price per million tokens, input / output | $0.50 / $1.50 | $4 / $12 |
| Generation E2E | 2 s | 6 s |
>
> Each request uses 3,000 input and 500 output tokens. The check takes 0.5 s and has negligible cost. The overall escalation rate is 30%. The SLO is 90% within 8 s over 30 days.
>
> Questions needing one table are 70% of traffic and fail 6% of the time. Questions needing several tables are 30% and fail 86% of the time. The application knows which tables are needed before calling the gateway.
>
> 1. Explain why a cascade's savings depend on the escalation rate.
> 2. Compute the cost per request for large-only and for cascading everything. Does cascading everything meet the SLO?
> 3. Design a better rule, then compute its cost and best-case SLO attainment.
> 4. Name one quality risk this check cannot catch.

> [!check]- Answer & Why  
> **1.** Every request pays for the small attempt. Escalated requests also pay for the large one. Savings come from the large calls avoided, so more failures mean fewer savings.
>
> **2.** $C_S = 0.0015 + 0.00075 = 0.00225$ and $C_L = 0.012 + 0.006 = 0.018$ dollars.  
> Cascade: $0.00225 + 0.30 \times 0.018 = 0.00765$ dollars, 57.5% cheaper.  
> An escalated request takes at least $2 + 0.5 + 6 = 8.5$ s. At most 70% meet 8 s, so the **SLO fails**.
>
> **3.** Send multi-table questions directly to large and keep single-table questions small-first.
>
> $$
> 0.70 \times (0.00225 + 0.06 \times 0.018) + 0.30 \times 0.018 \approx 0.00773 \text{ dollars}
> $$
>
> Only $0.70 \times 0.06 = 4.2\%$ are escalated, so best-case attainment is 95.8%. This can meet the SLO, provided the other requests finish within 8 s. It costs barely more than cascading everything, because multi-table questions almost always paid for both models anyway.
>
> **4.** A query can run without error and still answer the wrong question, for example by summing the wrong column. Measure this on a labeled per-task slice and apply a quality gate, with a rollback condition if the route falls below it.

### Retention Anchors

**Core primitives**

- **Tier:** a capability and price class.
- **Routing rule:** chooses a tier *before* generation.
- **Automatic check:** returns pass or fail *after* generation.
- **Escalation:** one move to a larger tier after a failed check.
- **Blended cost per request:** all spend, including rejected attempts, divided by requests.

**Causal edges**

- Higher escalation rate → more requests pay twice → smaller savings.
- Escalation → two generations in sequence → longer E2E and possible SLO misses.
- A check on the complete output → tokens are held back → later first token.
- A known property that predicts failure → a direct route → fewer wasted attempts and less waiting.
- Larger model → more weight and KV bytes → slower decode floor and fewer sequences in the same cache space.

**Boundary conditions**

- Cost break-even is $e < 1 - (C_S + C_{\text{check}}) / C_L$. Meeting it says nothing about quality or latency.
- A passed check does not guarantee a correct answer.
- Re-measure when prompts, models, prices or the mix of traffic changes.
- Without a reliable check, a cascade has no sound signal for escalation, so choose the tier directly from evaluation results.

**Next:** this unit handled answers that arrived but were not good enough. The next one handles a model that is unavailable or too slow to answer.
