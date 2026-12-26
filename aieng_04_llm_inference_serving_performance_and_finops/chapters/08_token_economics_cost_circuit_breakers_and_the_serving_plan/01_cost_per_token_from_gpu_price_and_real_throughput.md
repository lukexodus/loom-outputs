## Cost per Token from GPU Price and Real Throughput

### Advance Organizer

**Goal.** Turn a GPU's hourly price and a measured token rate into **cost per million tokens**, and explain why the real figure is often far above the benchmark figure.

**Refresher (load sweep).** A *replica* is one running copy of your model server. In a load sweep, you raise the request rate in steps and record the slow-end latency at each step. The replica's **safe rate** is the highest tested rate that still meets the targets.

**When this applies.** You pay for GPUs (the processors that run the model) by time, whether or not requests are arriving.

**Words used below**

| Term | Plain meaning |
| --- | --- |
| Token | A small chunk of text the model reads or writes |
| SLO (service level objective) | A target with a percentile, a threshold and a time window |
| p95 | 95% of requests are at or below this value |
| TTFT | Time to first token: the wait before text appears |
| TPOT | Time per output token: the gap between later tokens |

Three new ideas appear in this unit:

1. **GPU hourly price:** what one GPU costs you for one hour, busy or idle.
2. **Tokens per hour at SLO-compliant load:** how many tokens a replica can process in an hour *while still meeting the SLO*.
3. **Cost per million tokens:** the hourly bill spread over the tokens served, scaled to one million.

All prices here are made up for practice. In real work, use the rate you are actually billed.

> [!question] Entry Prediction  
> A GPU costs $2.00 per hour. A benchmark shows it reaching 8,000 tokens per second, so a teammate reports about $0.069 per million tokens. In production, traffic averages 1,800 tokens per second.
>
> Is the real cost about the same, about 1.3 times higher, or more than 4 times higher?

> [!check]- Answer & Why  
> **More than 4 times higher:** about $0.309 per million tokens.
>
> The $2.00 is charged for the whole hour. The benchmark figure assumes the GPU processes 8,000 tokens in every second of that hour. It actually processes 1,800, so the same bill is spread over far fewer tokens. The 8,000 rate may also break the latency targets, which the worked example checks.

### Conceptual Why + Worked Example

Think of the calculation as a shared bill. The hour's price is the bill, and every useful token takes an equal share. Fewer tokens means a larger share for each.

$$
\text{cost per million tokens}=\frac{\text{hourly price}}{\text{tokens per hour}}\times 1{,}000{,}000
$$

The units show why this works: dollars per hour divided by tokens per hour leaves dollars per token. Multiplying by 1,000,000 makes the tiny number readable.

#### The situation

A support chat service runs one replica on one GPU at $2.00 per hour.

- The average request has 1,500 prompt tokens (input) and 500 output tokens, so **2,000 tokens** in total.
- The SLO is p95 TTFT ≤ 1.0 s **and** p95 TPOT ≤ 50 ms, measured over each one-hour window.

The load sweep on this replica recorded:

| Request rate (req/s) | Total tokens/s | p95 TTFT | p95 TPOT | SLO |
| --- | --- | --- | --- | --- |
| 1 | 2,000 | 0.35 s | 22 ms | Pass |
| 2 | 4,000 | 0.48 s | 28 ms | Pass |
| 3 | 6,000 | 0.80 s | 39 ms | **Pass** |
| 4 | 7,900 | 3.9 s | 61 ms | Fail |
| 5 | 8,000 | 12 s | 66 ms | Fail |

#### Why the peak does not count

Here are the TTFT histograms (counts of requests in each time range) for 1,000 requests at two of those steps:

| TTFT bucket | At 3 req/s | At 4 req/s |
| --- | --- | --- |
| 0 to 0.5 s | 700 | 310 |
| 0.5 to 1 s | 262 | 270 |
| 1 to 2 s | 28 | 220 |
| 2 to 4 s | 10 | 160 |
| 4 to 8 s | 0 | 40 |

Moving from 3 to 4 req/s raised tokens per second by about 32%. The share of users waiting more than 1 s jumped from 3.8% to 42%. A tokens-per-second average cannot show that wait.

So the replica's usable rate is **6,000 tokens/s**, not 8,000.

#### A memory check on the sweep

The **KV cache** is GPU memory holding saved values for every token of every active request. For this model (32 layers, 8 key/value heads, head dimension 128, 2 bytes per element):

$$
2\times32\times8\times128\times2=131{,}072\ \text{bytes per token}
$$

A full 2,000-token request holds 262,144,000 bytes. With 24 GB (decimal) left for the cache after weights and overhead, about **91** full-length requests fit.

At 3 req/s, each request spends about 16 s in the system. Little's Law gives $3\times16=48$ requests in flight, which fits. At 4 and 5 req/s, demand reaches the memory limit and requests wait. This explains why TTFT climbs so sharply.

#### Step 1: Write the hourly bill

One replica × one GPU × $2.00 = **$2.00 per hour**.

*Why:* you are billed for GPUs that are switched on, not for tokens produced.

#### Step 2: Convert the safe rate to tokens per hour

$$
6{,}000\ \text{tokens/s}\times3{,}600\ \text{s}=21{,}600{,}000\ \text{tokens per hour}
$$

*Why:* price is per hour, so throughput must be per hour too.

#### Step 3: Find the floor cost

$$
\frac{2.00}{21{,}600{,}000}\times1{,}000{,}000=\$0.093
$$

*Why:* this is the **floor**, the lowest cost this setup reaches at this request mix while meeting the SLO. It assumes the replica runs at its safe rate all hour.

#### Step 4: Use the traffic you really served

The gateway log for one hour shows:

```text
window=14:00-15:00   replicas=1   gpus_billed=1
requests_completed=3240
prompt_tokens=4860000
output_tokens=1620000
p95_ttft=0.35s   p95_tpot=23ms
```

Total tokens are $4{,}860{,}000+1{,}620{,}000=6{,}480{,}000$.

$$
\frac{2.00}{6{,}480{,}000}\times1{,}000{,}000=\$0.309
$$

*Why:* this is the **realized cost**, what you actually paid per million tokens.

#### Step 5: Connect the two with utilization

**Utilization** here means tokens served ÷ tokens the replica could serve within the SLO:

$$
u=\frac{6{,}480{,}000}{21{,}600{,}000}=0.30
$$

$$
\text{realized cost}=\frac{\text{floor cost}}{u}=\frac{0.093}{0.30}\approx\$0.309
$$

*Why:* at a fixed bill, halving the tokens doubles the cost of each one. Here 70% of the safe capacity was paid for and unused.

This is **not** the "GPU utilization %" shown by monitoring tools. That gauge reports that the GPU was busy, not how much useful work it did.

**Three denominators, one price (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 140" width="100%" role="img">  
<title>Served, safe and peak token rates for one GPU price (svg_diagram)</title>  
<rect x="40" y="60" width="126" height="36" fill="currentColor" opacity="0.7" />  
<rect x="166" y="60" width="294" height="36" fill="currentColor" opacity="0.2" />  
<rect x="460" y="60" width="140" height="36" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<path d="M166 52V104 M460 52V104 M600 52V104" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-size="13" text-anchor="middle" font-family="sans-serif">  
<text x="166" y="28">served 1,800 tok/s</text>  
<text x="166" y="45">USD 0.309 per M</text>  
<text x="460" y="28">safe 6,000 tok/s</text>  
<text x="460" y="45">USD 0.093 per M</text>  
<text x="594" y="28">peak 8,000</text>  
<text x="594" y="45">USD 0.069 per M</text>  
<text x="103" y="120">used</text>  
<text x="313" y="120">paid for, unused</text>  
<text x="530" y="120">breaks SLO</text>  
</g>  
</svg>

#### Step 6: See what extra idle capacity does

Suppose you add a spare replica so one can fail without an outage. The bill becomes $4.00 per hour for the same 6,480,000 tokens:

$$
\frac{4.00}{6{,}480{,}000}\times1{,}000{,}000=\$0.617
$$

The spare may well be worth buying, but it is **not free**. It doubled the realized cost.

#### Step 7: Work backward from a budget

If the budget is $0.15 per million tokens on one $2.00 replica, rearrange for tokens per hour:

$$
\text{tokens per hour}=\frac{2.00}{0.15}\times1{,}000{,}000\approx13{,}333{,}000
$$

That is about 3,700 tokens/s, or 62% of the safe 6,000. Below that average load, this setup misses the budget.

#### The whole procedure

```mermaid
flowchart TD
    P["Price per GPU-hour × GPUs running"] --> B["Hourly bill"]
    S["Load sweep checked against every SLO line"] --> C["Safe tokens per hour"]
    T["Real traffic"] --> R["Tokens served per hour"]
    B --> F["Floor cost: bill ÷ safe tokens × 1,000,000"]
    C --> F
    B --> A["Realized cost: bill ÷ served tokens × 1,000,000"]
    R --> A
    C --> U["Utilization: served ÷ safe"]
    R --> U
```

**Link back to SLOs.** An SLO is part of the price. If the TTFT target tightens to 0.5 s, the sweep's safe rate drops to 2 req/s, or 4,000 tokens/s. The floor rises from $0.093 to $0.139.

With one replica and unchanged traffic, today's realized cost stays at $0.309. The tighter target reduces the room to grow before you need a second replica.

### Faded Example

A coding assistant runs **3 replicas**. Each replica uses **2 GPUs** at $1.50 per GPU-hour. The average request has 2,200 prompt and 300 output tokens. The SLO is p95 TTFT ≤ 1.0 s and p95 TPOT ≤ 50 ms.

Sweep for **one replica**:

| Rate (req/s) | Total tokens/s | p95 TTFT | p95 TPOT |
| --- | --- | --- | --- |
| 1.5 | 3,750 | 0.6 s | 30 ms |
| 2.0 | 5,000 | 0.9 s | 42 ms |
| 2.5 | 6,200 | 2.8 s | 48 ms |

Real traffic across the whole fleet averages **2.4 req/s**.

> [!question] Fill the missing steps
>
> 1. Fleet bill: 3 replicas × ___ GPUs × $___ = $___ per hour.
> 2. Safe rate for one replica: ___ tokens/s, because ___.
> 3. Safe tokens per hour for one replica: ___.
> 4. Floor cost (one replica's bill ÷ its safe tokens): $___ per million.
> 5. Tokens served per hour by the fleet: 2.4 × ___ × 3,600 = ___.
> 6. Realized cost: $___ per million.
> 7. Fleet utilization: ___%.

> [!check]- Answer & Why
>
> 1. $3\times2\times1.50=\$9.00$ per hour. Every GPU in every replica is billed.
> 2. **5,000 tokens/s.** At 2.5 req/s, TPOT passes but TTFT is 2.8 s. Every SLO line must pass.
> 3. $5{,}000\times3{,}600=18{,}000{,}000$.
> 4. One replica costs $3.00 per hour, so $3.00/18{,}000{,}000\times10^6=\$0.167$.
> 5. $2.4\times2{,}500\times3{,}600=21{,}600{,}000$.
> 6. $9.00/21{,}600{,}000\times10^6=\$0.417$.
> 7. The fleet's safe rate is $3\times5{,}000=15{,}000$ tokens/s. Served is 6,000 tokens/s, so utilization is **40%**. Check: $0.167/0.40\approx0.417$.

### Boundary Conditions & Failure Modes

**The result holds only for the measured setup**

- **The request mix changes.** Longer prompts, longer outputs or a different prefix-cache hit rate (how often saved prompt work is reused) change the safe rate. Sweep again with realistic traffic.
- **The model or hardware changes.** A GPU with more FLOP/s (arithmetic per second) may not decode much faster, because single-stream decoding is usually limited by how fast weights are read from memory. Measure it.
- **You compress the model.** 4-bit quantization (storing numbers in fewer bits) may raise throughput, but quality can fall on some tasks and not others. Count the saving only after each task type passes its quality check.

**The denominator can mislead**

- **Which tokens you count.** This unit uses input plus output tokens, a *blended* figure. Counting only output tokens in the worked example gives a floor of $0.370 instead of $0.093. Always label the basis. The next unit separates input from output.
- **Wasted work.** Tokens from failed, cancelled or retried requests use GPU time without helping anyone. Leave them out of useful tokens.
- **Averages over uneven traffic.** A 30% average can hide short periods near 100%. Use the average for cost, and use peaks and latency targets to decide how many replicas you need.

**Idle capacity and special cases**

- **Idle is paid for, but using it can add no GPU cost.** A batch job (work with a relaxed deadline) can run on GPUs that stay on anyway. It must yield to interactive traffic so their SLO still holds.
- **Turning replicas off** lowers the bill, but restarting one takes time and can hurt TTFT during a spike.
- **Near-zero traffic** makes cost per token extremely large. With zero tokens it is undefined, so report the hourly bill.
- **GPU cost only.** Staff time, storage and networking are not in this figure.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: Unassisted  
> A summarization service runs 2 replicas, each on one GPU costing $4.00 per hour. The average request has 900 input and 300 output tokens. The SLO is p95 TTFT ≤ 2 s.
>
> One replica's sweep shows p95 TTFT of 1.4 s at 6 req/s and 5.1 s at 8 req/s, where it processes 9,000 tokens/s. Real traffic across both replicas averages 4.5 req/s.
>
> Find the floor cost, the realized cost and the utilization.

> [!check]- Answer & Why
>
> - **Safe rate:** 6 req/s × 1,200 tokens = 7,200 tokens/s. The 9,000 figure is rejected because it breaks the TTFT target.
> - **Floor:** $7{,}200\times3{,}600=25{,}920{,}000$ tokens per hour, so $4.00/25{,}920{,}000\times10^6=\$0.154$.
> - **Realized:** $4.5\times1{,}200\times3{,}600=19{,}440{,}000$ tokens per hour. The bill is $8.00, so the cost is **$0.412** per million.
> - **Utilization:** $5{,}400/14{,}400=37.5\%$. Check: $0.154/0.375\approx0.412$.
>
> The most common slip is dividing one replica's price by the whole fleet's tokens. The bill and the tokens must cover the same GPUs.

> [!question] Problem B: Transfer  
> You must choose a GPU for one workload and one SLO.
>
| GPU | Price per hour | Peak tokens/s | Safe tokens/s |
| --- | --- | --- | --- |
| A | $2.00 | 8,000 | 6,000 |
| B | $3.50 | 16,000 | 9,000 |
>
> A vendor says B is cheaper per token. Each replica uses one GPU, and you can ignore spares. Which GPU costs less at a steady 1,800 tokens/s? At a steady 8,500 tokens/s?

> [!check]- Answer & Why  
> **The vendor used peak rates.** At peak, A is $0.069 and B is $0.061 per million. At safe rates, the floors are A $0.093 and B $0.108, which reverses the ranking.
>
> **At 1,800 tokens/s,** each option needs one replica:
>
> - A: $2.00/6{,}480{,}000\times10^6=\$0.309$
> - B: $3.50/6{,}480{,}000\times10^6=\$0.540$
>
> **A wins,** because both serve the same tokens and A's bill is smaller.
>
> **At 8,500 tokens/s,** A needs two replicas because one can safely serve only 6,000. B needs one. The hour has 30,600,000 tokens.
>
> - A: $4.00/30{,}600{,}000\times10^6=\$0.131$
> - B: $3.50/30{,}600{,}000\times10^6=\$0.114$
>
> **B wins,** although its floor is higher. Replicas come in whole units, and A's second one is mostly unused. B is near its safe limit, though, so bursts or growth could force a second B replica and change the answer.

### Retention Anchors

**Decision triggers**

- Someone quotes cost per token → ask: *at what load, under which SLO, and counting which tokens?*
- Someone quotes peak tokens per second → ask for the latency percentiles at that rate.
- You add replicas or headroom → recalculate the realized cost.

**Invariants**

- Cost per million = hourly bill ÷ tokens per hour × 1,000,000.
- Realized cost = floor cost ÷ utilization, when both use the same GPUs and request mix.
- The bill and the token count must cover the same GPUs and the same hour.

**Error traps**

- *"Peak throughput sets our cost."* Only load that meets the SLO is usable, and only traffic actually served is realized.
- *"Idle capacity is free."* You pay for every switched-on GPU-hour.
- Forgetting to multiply by GPUs per replica.
- Treating the GPU utilization gauge as the share of safe capacity used.
