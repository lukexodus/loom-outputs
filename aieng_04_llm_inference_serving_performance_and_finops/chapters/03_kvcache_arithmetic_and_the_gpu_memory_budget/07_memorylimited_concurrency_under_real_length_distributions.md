## Memory-Limited Concurrency Under Real Length Distributions

### Advance Organizer

**Goal.** Compute how many requests fit on one GPU at p50, p95 and maximum length, then defend which figure to plan around.

**You already have:**

- **Workload profiles (ch01.it09):** real traffic has a spread of prompt and output lengths, plus arrival spikes, so no single "request size" describes it.
- **The GPU memory budget (ch03.it06):** VRAM is split into weights, runtime overhead, headroom and KV cache, and only the cache share holds request tokens.

**Use this procedure** when choosing replica counts, or when telemetry looks like this:

```text
14:32:10 replica=gpu-0 running=89 waiting=37 kv_cache_used=0.97 gpu_util=0.58 ttft_p95_s=7.8  (SLO: 2.0 s)
```

The cache is 97% full, 37 requests are waiting, and TTFT misses the SLO by almost four times. GPU utilization is only 58%. More FLOP/s would not create room for one more token. This replica is short of **bytes**.

> [!question] Entry Prediction  
> A replica's cache holds 427,246 tokens. A log of 20 requests shows these total lengths (prompt + output), sorted:
>
> `600, 700, 800, 900, 1000, 1200, 1300, 1500, 1800, 2000, 2200, 2500, 2800, 3200, 3600, 4500, 6000, 9000, 16000, 32000`
>
> A colleague says: "The typical request is 2,000 tokens, so we can run $427{,}246 \div 2{,}000 \approx 213$ at once." Predict what goes wrong.

> [!check]- Answer & Why  
> The 20 lengths add to 93,600, so the **average** is 4,680 tokens, more than twice the median of 2,000. Filling 213 places with this mix needs about $213 \times 4{,}680 = 996{,}840$ tokens, or **2.3 times** the cache.
>
> The median tells you what a middle request looks like. It ignores how large the big ones are, and the big ones take up the memory.

### Conceptual Why + Worked Example

#### The one idea

Every request in flight holds cache for all its tokens. The cache has a fixed capacity, so the number of requests that fit depends on **how many tokens you assume each one holds**.

- **Memory-limited concurrency** ($N$): the most requests that fit in the cache at once, for an assumed length.
- **Planning-length percentile** ($T$): the length you choose to assume, read from your own traffic (p50, p95 and so on).
- **Reservation:** the tokens you set aside per request *in your plan*. A **typical reservation** assumes a middle length such as p50. A **worst-case reservation** assumes the maximum allowed length.

$$
N = \left\lfloor \frac{C}{T} \right\rfloor
$$

Here $C$ is cache capacity in tokens, and $\lfloor\ \rfloor$ means round **down**, because part of a request does not fit. This is a planning calculation. It does not describe how a particular server hands out memory.

```mermaid
flowchart TD
    A["Model config and VRAM budget"] --> B["Cache capacity C in tokens"]
    L["Request log: total tokens per request"] --> D["Sort, then read p50, p95, max"]
    B --> E["N = floor of C / T, for each T"]
    D --> E
    F["Arrival rate x time in system"] --> G["Requests in flight at peak"]
    E --> H["Choose T, then count replicas"]
    G --> H
    H --> I{"Does a bad mix still fit?"}
    I -- "No" --> J["Add replicas, lower length caps, or split classes"]
    J --> H
    I -- "Yes" --> K["Record the figure and the reason"]
```

#### Worked example: the setup

**Workload:** an interactive support assistant with document attachments. The gateway caps prompts at 30,000 tokens and `max_tokens` at 2,000, so no request can exceed 32,000 tokens.

**Gateway log (3 of the 20 records):**

```json
{"id":"r01","prompt_tokens":450,"output_tokens":150,"status":200}
{"id":"r10","prompt_tokens":1600,"output_tokens":400,"status":200}
{"id":"r19","prompt_tokens":15200,"output_tokens":800,"status":200}
```

**Model and GPU:** Llama 3.1 8B (32 layers, 8 KV heads, head dimension 128, 2 bytes per element) on a GPU with 80 GB of VRAM. GB here means decimal, $10^9$ bytes.

**Step 1: Bytes of cache per token.** *Why: this converts memory into tokens.*

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes per token}
$$

**Step 2: Cache capacity.** *Why: weights, overhead and headroom are not available to requests.* Weights are 16.1 GB. Assume 3.9 GB of overhead and 4.0 GB of headroom.

$$
80 - 16.1 - 3.9 - 4.0 = 56.0 \text{ GB}
$$

$$
C = \frac{56.0 \times 10^9}{131{,}072} \approx 427{,}246 \text{ tokens}
$$

#### Worked example: lengths and concurrency

**Step 3: Read the percentiles.** *Why: the lengths must come from your traffic, not from a guess.* Add prompt and output **for each request**, sort, then use nearest rank:

- p50 is value number $0.50 \times 20 = 10$, which is **2,000**.
- p95 is value number $0.95 \times 20 = 19$, which is **16,000**.
- The maximum is the enforced cap, **32,000**.

**Step 4: Concurrency at each length.** *Why: seeing all the figures shows how much the assumption matters.*

| Planning length | $T$ (tokens) | $N = \lfloor 427{,}246 / T \rfloor$ | Demand if $N$ requests match the log's average (4,680) |
| --- | --- | --- | --- |
| p50 (typical) | 2,000 | **213** | 233% of cache |
| Average | 4,680 | **91** | 99.7% of cache |
| p95 | 16,000 | **26** | 28% of cache |
| Maximum (worst case) | 32,000 | **13** | 14% of cache |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 230" role="img" aria-label="Cache demand for each planning choice (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Cache demand for each planning choice (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Average cache demand when all N places are filled (svg_diagram)</text>  
<text x="10" y="62" fill="currentColor">p50 plan, N=213</text>  
<rect x="160" y="48" width="420" height="20" fill="`#d9534f`" />  
<text x="588" y="63" fill="currentColor">233%</text>  
<text x="10" y="102" fill="currentColor">Average plan, N=91</text>  
<rect x="160" y="88" width="180" height="20" fill="`#e6a23c`" />  
<text x="348" y="103" fill="currentColor">99.7%</text>  
<text x="10" y="142" fill="currentColor">p95 plan, N=26</text>  
<rect x="160" y="128" width="51" height="20" fill="`#4a90d9`" />  
<text x="219" y="143" fill="currentColor">28%</text>  
<text x="10" y="182" fill="currentColor">Max plan, N=13</text>  
<rect x="160" y="168" width="26" height="20" fill="`#888888`" />  
<text x="194" y="183" fill="currentColor">14%</text>  
<line x1="340" y1="35" x2="340" y2="200" stroke="currentColor" stroke-width="2" stroke-dasharray="5,4" />  
<text x="340" y="218" fill="currentColor" text-anchor="middle">Cache capacity (100%)</text>  
</svg>

**Why "size for the average" is not safe.** The average plan lands on the capacity line with no room to spare. Any moment with more long requests than usual goes over it.

#### Worked example: choose and defend

**Step 5: Demand at peak (Little's Law).** *Why: $N$ is what one GPU can hold, and $L$ is what traffic asks for.* The spike brings $\lambda = 10$ requests/s, and each takes $W = 9$ s when not queued.

$$
L = \lambda \times W = 10 \times 9 = 90 \text{ requests in flight}
$$

Replicas are $\lceil L / N \rceil$, where $\lceil\ \rceil$ means round **up**:

| Plan | p50 | Average | p95 | Maximum |
| --- | --- | --- | --- | --- |
| Replicas | 1 | 1 | **4** | 7 |

**Step 6: Stress the plan with a bad mix.** *Why: traffic does not arrive in average proportions.* Suppose 10% of the 90 requests are 32,000 tokens and the rest are 2,000:

$$
9 \times 32{,}000 + 81 \times 2{,}000 = 450{,}000 \text{ tokens}
$$

That exceeds one replica's 427,246, so the one-replica plan fails.

**Decision: plan at p95, with 4 replicas.** The defence:

- The tail is long: the maximum is 16 times the median.
- The work is interactive, so a request that cannot fit waits, and the wait is added to TTFT.
- Planning at the maximum costs 7 replicas. At an illustrative $2.50 per GPU-hour, that is $17.50 per hour against $10.00.

**State the cost of your choice.** The p95 plan assumes all 90 requests are p95-sized at once, so it is conservative: average use is about 25% of the four caches. If the budget cannot pay for this, choose a smaller count using a written stress mix. Do not quietly switch to the average.

**Why concurrency is not a property of the model alone.** The model fixed only the 131,072 bytes per token. VRAM, overhead and headroom set $C$, and your traffic and planning choice set $T$. This same model and GPU gave answers from 13 to 213.

### Faded Example

A multi-step agent runs on Qwen2.5-7B-Instruct (28 layers, 4 KV heads, head dimension 128, 2 bytes per element) on a 48 GB GPU. Weights are 15.2 GB, overhead 2.8 GB and headroom 2.0 GB. The enforced maximum is 40,000 tokens.

Total lengths of 20 requests, sorted (they add to 180,000):

`2000, 2500, 3000, 3000, 3500, 4000, 4500, 5000, 5500, 6000, 6500, 7000, 7500, 8000, 9000, 10000, 13000, 16000, 24000, 40000`

Peak traffic is 3 requests/s, each taking 15 s.

> [!question] Fill the blanks
>
> 1. Bytes per token: $2 \times 28 \times 4 \times 128 \times 2 = 57{,}344$
> 2. Cache bytes: $48 - 15.2 - 2.8 - 2.0 = 28.0$ GB
> 3. Capacity $C$ = **______** tokens
> 4. p50 = **______**, p95 = **______**, average = **______**
> 5. $N$ at p50, average, p95, maximum = **______**
> 6. Requests in flight $L$ = **______**
> 7. Replicas for each of the four plans = **______**
> 8. Does one replica survive 9 requests at 40,000 tokens plus 36 at 6,000? **______**

> [!check]- Answer & Why  
> 3. $C = 28.0 \times 10^9 / 57{,}344 \approx 488{,}281$ tokens.  
> 4. p50 is the 10th value, **6,000**. p95 is the 19th, **24,000**. The average is $180{,}000 / 20 = 9{,}000$.  
> 5. **81, 54, 20, 12**, each rounded down.  
> 6. $L = 3 \times 15 = 45$.  
> 7. **1, 1, 3, 4**, each rounded up.  
> 8. **No.** $9 \times 40{,}000 + 36 \times 6{,}000 = 576{,}000$, which is more than 488,281.
>
> **Why it matters:** the p50 and average plans both say one replica is enough, and a moment with 20% long requests breaks it. Three replicas at p95 hold 15 requests each. The same 20% share is then $3 \times 40{,}000 + 12 \times 6{,}000 = 192{,}000$ tokens per replica, which fits easily.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| A few requests are enormous and rare (under 5%) | p95 cannot see above itself and may fall **below** the average | If average > p95, do not plan at p95. Split the classes or plan higher |
| You add p95 prompt to p95 output | The two may come from different requests | Total each request first, then take the percentile |
| You use the longest length in the log as the maximum | Tomorrow's request can be longer | Use the enforced prompt and output caps |
| You drop cancelled requests | They held cache until they stopped | Count the tokens they actually held |
| You treat $L$ as a ceiling | Little's Law gives an average, and arrivals bunch | Keep spare capacity above $L$ |
| You measure $W$ including queue wait | Waiting requests hold no cache yet | Use unqueued processing time at peak load |
| You treat $N$ as a target | A large batch can break the TPOT SLO first | Use the lower of the memory limit and the latency limit |

#### The hidden trap: long requests linger

A log counts each request **once**. The GPU at a given instant holds whatever is still running, and long requests run longer.

Take 100 arrivals: 90 short ones that take 2 s and 10 long ones that take 20 s. Applying Little's Law to each group, their shares of the requests in flight are in proportion to:

$$
\text{short: } 90 \times 2 = 180 \qquad \text{long: } 10 \times 20 = 200
$$

Long requests are **10% of arrivals but 53% of requests in flight** ($200 / 380$). This is another reason an average taken from the log can understate cache use.

Counting each request at its final length leans the other way, because its cache starts at the prompt length and grows during decode. That makes the count cautious for any one request.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part 1: Unassisted problem  
> A model has 40 layers, 32 query heads, 8 KV heads, head dimension 128 and 2 bytes per element. The GPU has 96 GB. Weights take 26 GB, overhead 4 GB and headroom 6 GB. The enforced maximum is 20,000 tokens.
>
> Total lengths of 20 requests, **unsorted**:
>
> `3300, 800, 12000, 1500, 2600, 5200, 900, 2100, 20000, 1200, 4400, 1900, 8000, 1100, 2400, 6500, 1400, 3800, 1700, 2900`
>
> Peak traffic is 8 requests/s, each taking 7 s.
>
> (a) Find $N$ at p50, p95 and maximum length.  
> (b) Find the replica count for each.  
> (c) Test the p50 replica count against 14 requests at 20,000 tokens plus the rest at 2,400. Which plan do you defend for an interactive product?

> [!check]- Answer & Why  
> **Capacity.** Bytes per token are $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$. Only KV heads count, not the 32 query heads. Cache is $96 - 26 - 4 - 6 = 60$ GB, so $C \approx 366{,}210$ tokens.
>
> **(a)** After sorting, p50 (10th) is 2,400, p95 (19th) is 12,000 and the maximum is 20,000. $N$ is **152, 30 and 18**.
>
> **(b)** $L = 8 \times 7 = 56$. Replicas are **1, 2 and 4**.
>
> **(c)** $14 \times 20{,}000 + 42 \times 2{,}400 = 380{,}800$ tokens, more than 366,210, so one replica fails.
>
> **Defence:** plan at p95 with 2 replicas. The maximum is more than 8 times the median, and waiting hurts TTFT. The stress load split over two replicas is about 190,400 tokens each, which fits. Choose 4 only if you must guarantee that every in-flight request can be maximum-length at once.

> [!question] Part 2: Transfer to a new situation  
> Use the same GPU and model. A log of 1,000 requests now has **960 chat requests of 1,500 tokens** and **40 contract reviews of 120,000 tokens**. Peak traffic is 10 requests/s. Chat takes 4 s and a review takes 30 s.
>
> (a) What does a p95 plan claim for $N$, and why is it wrong?  
> (b) Propose a better layout and count the GPUs.

> [!check]- Answer & Why  
> **(a)** p95 is value number 950 of 1,000, which is 1,500 tokens, so the plan claims $N = 244$. The reviews are only 4% of requests, so p95 never sees them. The average is
>
> $$
> \frac{960 \times 1{,}500 + 40 \times 120{,}000}{1{,}000} = 6{,}240 \text{ tokens}
> $$
>
> That is above p95, a clear warning. Filling 244 places with this mix needs about 1.5 million tokens, over 4 times capacity.
>
> **(b)** Split the two workflow classes into separate replica groups.
>
> - **Chat:** $L = 9.6 \times 4 = 38.4$ and $N = 244$, so **1 GPU**.
> - **Reviews:** $L = 0.4 \times 30 = 12$ and $N = \lfloor 366{,}210 / 120{,}000 \rfloor = 3$, so **4 GPUs**.
>
> The total is **5 GPUs**. The review group is exactly full at the average peak, so a sixth GPU is a sensible spare.
>
> **Why splitting works:** each group now has one predictable length, and reviews cannot fill the cache that chat needs. Note that reviews are 4% of arrivals but $12 / 50.4 \approx 24\%$ of requests in flight. A single shared pool planned at the maximum would need $\lceil 50.4 / 3 \rceil = 17$ GPUs.

### Retention Anchors

**Decision triggers**

- "How many requests fit?" Ask **at what length** before answering.
- Cache nearly full, waiting requests rising, TTFT high: check memory-limited concurrency.
- Long tail with an interactive SLO: start at p95, then stress-test.
- Every request must be able to reach full length at once: plan at the maximum.
- Average above p95, or two clearly different workflow classes: size the classes separately.

**Invariants**

- $N = \lfloor C / T \rfloor$. Round concurrency **down** and replicas **up**.
- $L = \lambda W$ is the demand. $N \times \text{replicas}$ is the supply.
- The model sets bytes per token. The hardware budget sets $C$. Your traffic and risk choice set $T$.

**Error traps**

- "The typical request is 2,000 tokens." The median says nothing about how big the large ones are.
- "The average is safe." It leaves no margin and can understate what is in flight.
- "This model supports N concurrent users." Not without a GPU, a memory budget and a length assumption.
- "p95 covers 95% of the risk." It describes one request's length, not the chance that the whole cache fits.
