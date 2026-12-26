## Hit Rate, TTFT, and the Arithmetic of Savings

### Advance Organizer

**Goal.** From a request log, you will work out how much prompt work prefix caching removes, predict the new time to first token (TTFT), and calculate how much prefill capacity is freed.

**What you already have:**

- **Latency budgets:** TTFT = queue wait + prefill time + first token step. *Prefill* is the model reading the prompt before it writes anything.
- **Block matching:** only the leading, full blocks of a prompt that match cached tokens exactly can be reused.

**When to use this procedure.** Use it when requests share the start of their prompts (a system prompt, a document, an agent's history) and someone asks what caching will buy.

> [!question] Entry Prediction  
> A dashboard says **9 of 10 requests hit the prefix cache**.
>
| Requests | Prompt tokens each | Cached tokens each |
| --- | --- | --- |
| 6 short Q&A | 2,500 | 2,000 |
| 3 contract reviews | 20,000 | 2,000 |
| 1 upload | 5,000 | 0 |
>
> A teammate concludes: "We skip 90% of prompt work, and answers will stream faster." Predict the real share of prompt work skipped, and what happens to streaming speed.

> [!check]- Answer & Why  
> Only **22.5%** of prompt tokens are skipped: 18,000 cached out of 80,000. Streaming speed for a request's own output does **not** improve.
>
> Counting hits gives every request one vote, but prefill work grows with tokens. A hit that covers 2,000 of 20,000 tokens still leaves 90% of that prompt to compute. Caching removes prefill work, and output tokens are produced later, during decode.

### Conceptual Why + Worked Example

#### Why tokens are the unit of savings

A cached block already holds the key and value tensors for its tokens, so the model does not compute them again. Only the remaining tokens go through prefill.

```mermaid
flowchart LR
    P["Prompt: P tokens"] --> C["Cached: C tokens<br/>(leading full blocks)"]
    P --> U["Uncached: P - C tokens"]
    C --> S["Prefill skipped"]
    U --> F["Prefill runs"]
    S --> K["Freed prefill capacity"]
    F --> T["First token arrives (TTFT)"]
    T --> D["Decode: later output tokens<br/>TPOT unchanged by caching"]
```

Three quantities follow. In them, $P$ is prompt tokens, $C$ is cached tokens, and $R$ is the **effective prefill speed**: tokens actually computed per second.

**1. Token-weighted hit rate:** the share of all prompt tokens that came from the cache. Add first, then divide.

$$
h = \frac{\sum C}{\sum P}
$$

**2. TTFT saved by cached tokens.** With queue wait $W_q$ and first token step $t_1$:

$$
\text{TTFT} = W_q + \frac{P - C}{R} + t_1 \qquad \text{so} \qquad \text{TTFT saved} = \frac{C}{R}
$$

This assumes queue wait and $R$ stay the same.

**3. Freed prefill capacity:** the prefill time you no longer spend each second. With arrival rate $\lambda$ (requests per second) and mean cached tokens $\bar{C}$:

$$
\text{freed capacity} = \frac{\lambda \times \bar{C}}{R}
$$

The result is in **GPU-seconds per second**. A value of 0.5 means you have freed half of one GPU's time.

#### The trace

The team turned caching on and logged one line per request. These three lines represent the three request types:

```json
{"id":"q1","class":"qa",    "prompt_tokens":2500, "cached_tokens":2000,"output_tokens":501,"queue_s":0.05,"prefill_s":0.05}
{"id":"r1","class":"review","prompt_tokens":20000,"cached_tokens":2000,"output_tokens":501,"queue_s":0.05,"prefill_s":1.80}
{"id":"u1","class":"upload","prompt_tokens":5000, "cached_tokens":0,   "output_tokens":501,"queue_s":0.05,"prefill_s":0.50}
```

Other facts: first token step 0.03 s, TPOT (time per output token) 0.02 s, arrival rate 1 request/s, and 2 replicas with one GPU each.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 285" role="img" aria-label="Ten prompt bars drawn to token scale. Most of the total length is computed tokens in the three long contract reviews.">  
<title>Cached and computed prompt tokens per request (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="10" y="18" font-size="14" font-weight="bold">Prompt tokens per request, bar length to scale (svg_diagram)</text>  
<text x="10" y="49">Q&amp;A 1</text><text x="10" y="69">Q&amp;A 2</text><text x="10" y="89">Q&amp;A 3</text><text x="10" y="109">Q&amp;A 4</text><text x="10" y="129">Q&amp;A 5</text><text x="10" y="149">Q&amp;A 6</text>  
<text x="10" y="169">Review 1</text><text x="10" y="189">Review 2</text><text x="10" y="209">Review 3</text><text x="10" y="229">Upload</text>  
<text x="180" y="99">80% cached each</text>  
<text x="616" y="189">10% each</text>  
<text x="242" y="229">0% cached</text>  
<text x="128" y="262">Cached (prefill skipped)</text>  
<text x="338" y="262">Computed (prefill runs)</text>  
</g>  
<g fill="`#2a9d8f`">  
<rect x="90" y="38" width="50" height="14" /><rect x="90" y="58" width="50" height="14" /><rect x="90" y="78" width="50" height="14" /><rect x="90" y="98" width="50" height="14" /><rect x="90" y="118" width="50" height="14" /><rect x="90" y="138" width="50" height="14" /><rect x="90" y="158" width="50" height="14" /><rect x="90" y="178" width="50" height="14" /><rect x="90" y="198" width="50" height="14" /><rect x="110" y="251" width="14" height="14" />  
</g>  
<g fill="`#e76f51`">  
<rect x="140" y="38" width="12.5" height="14" /><rect x="140" y="58" width="12.5" height="14" /><rect x="140" y="78" width="12.5" height="14" /><rect x="140" y="98" width="12.5" height="14" /><rect x="140" y="118" width="12.5" height="14" /><rect x="140" y="138" width="12.5" height="14" /><rect x="140" y="158" width="450" height="14" /><rect x="140" y="178" width="450" height="14" /><rect x="140" y="198" width="450" height="14" /><rect x="90" y="218" width="125" height="14" /><rect x="320" y="251" width="14" height="14" />  
</g>  
</svg>

The hit rate by tokens is the teal share of all the bar length.

#### Step 1: Measure the prefill speed

Divide **uncached** tokens by prefill time.

- q1: $(2500 - 2000) / 0.05 = 10{,}000$ tokens/s
- r1: $18{,}000 / 1.80 = 10{,}000$ tokens/s
- u1: $5{,}000 / 0.50 = 10{,}000$ tokens/s

*Why:* skipped tokens cost no prefill time here. Dividing q1's full 2,500 tokens by 0.05 s would report a false 50,000 tokens/s.

#### Step 2: Compute the hit rate

```python
import json

prompt = cached = hits = n = 0
with open("requests.jsonl") as f:
    for line in f:
        r = json.loads(line)
        n += 1
        prompt += r["prompt_tokens"]
        cached += r["cached_tokens"]
        hits += r["cached_tokens"] > 0

print("request hit rate:", hits / n)
print("token-weighted hit rate:", cached / prompt)
```

The same ten requests can produce three different "hit rates":

| Metric | Calculation | Result | What it tells you |
| --- | --- | --- | --- |
| Request-level hit rate | 9 hits / 10 requests | 90% | How often *anything* was reused |
| Average of per-request shares | (6×80% + 3×10% + 0%) / 10 | 51% | A typical request's share, with all sizes weighted equally |
| **Token-weighted hit rate** | 18,000 / 80,000 | **22.5%** | **Share of prompt work removed** |

*Why the third:* the three reviews hold 60,000 of the 80,000 tokens. Their size must count.

#### Step 3: Predict TTFT with caching off and on

| Type | Off: $W_q + P/R + t_1$ | On: $W_q + (P-C)/R + t_1$ | Saved |
| --- | --- | --- | --- |
| Q&A | 0.05 + 0.25 + 0.03 = 0.33 s | 0.05 + 0.05 + 0.03 = 0.13 s | 0.20 s (61%) |
| Review | 0.05 + 2.00 + 0.03 = 2.08 s | 0.05 + 1.80 + 0.03 = 1.88 s | 0.20 s (10%) |
| Upload | 0.58 s | 0.58 s | 0 |

*Why both hits save 0.20 s:* each skips 2,000 tokens, and $2000 / 10{,}000 = 0.20$. The prompt's total length does not enter the saving, only its share of the original wait.

#### Step 4: Check the percentiles

You saw earlier that average tokens/sec hides the user's wait. One headline hit rate hides it too. Using nearest-rank percentiles on these ten requests:

| TTFT | Off | On |
| --- | --- | --- |
| P50 (5th of 10) | 0.33 s | 0.13 s |
| P95 (10th of 10) | 2.08 s | 1.88 s |

*Why:* the median request is a Q&A, where most of the prompt is cached. The slowest requests are reviews, where most of it is not. Ten requests are enough to show the arithmetic, but far too few to trust a real P95.

#### Step 5: Compute the prefill load

The mean prompt is 8,000 tokens and the mean cached count is 1,800.

- Off: $1 \times 8000 / 10{,}000 = 0.80$ GPU-seconds per second (40% of 2 GPUs)
- On: $1 \times 6200 / 10{,}000 = 0.62$ (31% of 2 GPUs)
- Freed: $1 \times 1800 / 10{,}000 = 0.18$, which is 22.5% of the old prefill load

*Why it matches $h$:* both are the fraction of prompt tokens no longer computed. If prefill alone limited traffic, you could accept $1/(1 - 0.225) \approx 1.29$ times as many requests. Decode and memory limits may stop you sooner.

#### Step 6: Check end-to-end time

A Q&A reply has 501 output tokens, so decode after the first token takes $500 \times 0.02 = 10$ s.

End-to-end time goes from 10.33 s to 10.13 s, only about 2% shorter. *Why:* each output token still needs a pass through the model that reads the weights and attends over all earlier tokens. Cached keys and values are the same size as freshly computed ones, so that step gets no cheaper.

### Faded Example

An agent runs four steps. Each step's prompt begins with the whole previous prompt, then adds new material.

| Step | Prompt tokens | Cached tokens |
| --- | --- | --- |
| 1 | 4,000 | 0 |
| 2 | 6,000 | 4,000 |
| 3 | 8,000 | 6,000 |
| 4 | 10,000 | 8,000 |

$R$ = 8,000 tokens/s, $W_q$ = 0.10 s, $t_1$ = 0.02 s. Requests with this mix arrive at 2 per second across 4 single-GPU replicas.

> [!question] Fill in the missing steps
>
> 1. Request-level hit rate = 3 / 4 = 75% *(done for you)*
> 2. Token-weighted hit rate = ______
> 3. Step 4 TTFT, caching off = ______ and on = ______
> 4. Which step has the longest TTFT with caching on? ______
> 5. Prefill load off = ______, on = ______, freed = ______

> [!check]- Answer & Why  
> 2. $h = 18{,}000 / 28{,}000 \approx 64.3\%$. Sum the tokens before dividing. It is below 75% because step 1 reuses nothing and every later step still has 2,000 new tokens.  
> 3. Off: $0.10 + 10{,}000/8{,}000 + 0.02 = 1.37$ s. On: $0.10 + 2{,}000/8{,}000 + 0.02 = 0.37$ s. The saving is $8{,}000/8{,}000 = 1.00$ s.  
> 4. **Step 1**, at $0.10 + 0.50 + 0.02 = 0.62$ s. Steps 2 to 4 each take 0.37 s. The uncached first request is now the slowest, although it has the shortest prompt.  
> 5. The mean prompt is 7,000 tokens and the mean uncached count is 2,500. Off: $2 \times 7000/8000 = 1.75$. On: $2 \times 2500/8000 = 0.625$. Freed: 1.125 GPU-seconds per second, which is 64.3% of 1.75.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $R$ computed from total prompt tokens | Prefill speed looks far too high on cached requests | Divide by $P - C$ |
| Shared text ends partway through a block | You count tokens that cannot be reused | Round **down** to full blocks |
| The whole prompt matches | The formula suggests zero prefill | At least the last prompt token must still be processed |
| Queue was caused by prefill backlog | The fixed-$W_q$ prediction may understate the improvement | Re-measure queue wait with caching on |
| Prefill load exceeds available GPUs | The queue keeps growing, so no steady TTFT exists | Check load against capacity first |
| Very few uncached tokens | Fixed overheads make time differ from $(P-C)/R$ | Compare predictions with traces |
| One blended rate over several workflows | A high-reuse class hides a low-reuse one | Compute $h$ and percentiles per class |
| Cancelled requests dropped from the log | Prefill work that ran goes uncounted | Include every request whose prefill ran |

**About streaming speed.** On a busy shared server, long prefills can stall other requests' decoding. Less prefill work can mean fewer stalls, so their *measured* TPOT may improve. The decode step itself is not faster.

These calculations also assume that the blocks are still cached when a request arrives. How long they stay available is the next unit's question.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A support service has a **3,010-token** system prompt, and the block size is **16 tokens**. Nothing after the system prompt repeats. Assume every request finds its blocks cached.
>
> - 90% of requests are chats with 4,008 prompt tokens.
> - 10% are attachment requests with 43,008 prompt tokens.
> - $R$ = 12,000 tokens/s, $W_q$ = 0.05 s, $t_1$ = 0.02 s.
> - 5 requests/s arrive across 8 single-GPU replicas.
> - The SLO (service target) is P95 TTFT ≤ 2 s.
>
> Find:
>
> 1. Cached tokens per request.
> 2. Request-level and token-weighted hit rates.
> 3. TTFT for both types, off and on.
> 4. Whether the SLO is met.
> 5. Prefill load, off and on.
> 6. The minimum cached tokens an attachment request would need to meet 2 s.

> [!check]- Answer & Why
>
> 1. $3010/16 = 188.125$, so 188 full blocks, or **3,008 tokens**. The partial block cannot be reused.
> 2. Request-level: **100%**. The mean prompt is $0.9 \times 4008 + 0.1 \times 43008 = 7908$, so $h = 3008/7908 \approx$ **38%**.
> 3. Chat: 0.40 s off, **0.15 s** on. Attachment: 3.65 s off, **3.40 s** on. Both save about 0.25 s.
> 4. **Not met.** Attachments are the slowest 10%, so P95 falls among them, at about 3.40 s. A 100% request hit rate does not protect the tail.
> 5. Off: $5 \times 7908/12{,}000 \approx 3.30$ GPU-seconds per second. On: $5 \times 4900/12{,}000 \approx 2.04$. That is about 41% falling to 26% of 8 GPUs.
> 6. Allowed uncached tokens: $(2 - 0.05 - 0.02) \times 12{,}000 = 23{,}160$. Required cached tokens: $43{,}008 - 23{,}160 = 19{,}848$. Round **up** to full blocks: $1241 \times 16 =$ **19,856**. Here you round up because you need at least this much. Reaching it would require much of the attachment to repeat exactly, at the start of the prompt. Otherwise, consider another lever such as a prompt length cap.

> [!question] Transfer: a new pattern  
> Four requests arrive. One is a follow-up on a long document: 50,000 prompt tokens, 48,000 of them cached. Three are unrelated: 2,000 prompt tokens each, none cached. $R$ = 10,000 tokens/s. Ignore queue wait and the first token step.
>
> Colleague A says: "The hit rate is only 25%, so caching barely matters."  
> Colleague B says: "About 86% of tokens are cached, so answers will stream 7 times faster."
>
> Evaluate both, and say what happens to median and worst-case prefill time.

> [!check]- Answer & Why  
> **A is wrong.** The request-level rate is 25%, but $h = 48{,}000/56{,}000 \approx 86\%$. The one hit covers most of the work. Request-level hit rate can understate savings as well as overstate them.
>
> **B is wrong.** The factor $1/(1 - h) = 7$ describes how much more traffic of this mix *prefill alone* could absorb. It says nothing about TPOT, which caching does not change.
>
> **Latency:** with caching off, the times are 0.2, 0.2, 0.2 and 5.0 s. With caching on, all four are 0.2 s. The median does not move, while the worst case falls by 4.8 s. This reverses the worked example, where the median gained far more than the tail. You need the per-request distribution to know which will happen.

### Retention Anchors

**Decision triggers**

- You hear "hit rate": ask **"of requests, or of tokens?"**
- You need capacity freed: use token totals and arrival rate.
- You need a user's wait: compute TTFT per request, then take percentiles by workflow class.

**Invariants**

- $h = \sum C / \sum P$: add first, then divide.
- TTFT saved $= C/R$, with queue wait and prefill speed unchanged.
- Freed prefill time per second $= \lambda \bar{C} / R$.
- Only leading, full, exactly matching blocks count toward $C$.

**Error traps**

- "90% of requests hit, so 90% of work is saved." Token shares decide this.
- "Caching makes generation faster." It shortens prefill, not the decode step.
- "A high hit rate fixes P95." The slowest requests may be mostly uncached.
- "Prefill speed is prompt tokens ÷ prefill time." Use uncached tokens.
