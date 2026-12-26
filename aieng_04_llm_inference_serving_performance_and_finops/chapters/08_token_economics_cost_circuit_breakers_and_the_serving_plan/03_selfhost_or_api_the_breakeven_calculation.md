## Self-Host or API: The Break-Even Calculation

### Advance Organizer

**Goal.** Given a month of traffic, find the token volume at which running your own GPUs costs less than paying per token, and confirm that those GPUs can carry that volume within your SLO.

**When this applies.** You have two options that both meet your quality bar:

- **API:** a provider runs the model and bills you for each token.
- **Self-hosting:** you rent GPUs, run the model yourself, and pay for them whether they are busy or idle.

**Three new ideas**

| Idea | Plain meaning | Symbol |
| --- | --- | --- |
| **Fixed monthly fleet cost** | What your fleet (all the replicas you run) costs per month, including the people time to operate it | $F$ |
| **Variable per-token API cost** | A bill that grows with every token: volume × average price | $V \times p$ |
| **Break-even token volume** | The monthly volume where the two bills are equal | $V^*$ |

**What you already have**

- **Provider prompt caches:** input tokens served from a cached prefix are billed at a discount, writing to the cache sometimes costs extra, and caches are kept separate between tenants.
- **Replica sizing:** divide the peak request rate by one replica's SLO-compliant rate, round up, then add headroom for a lost replica.
- **Input vs output cost:** output tokens usually take more GPU time each than input tokens, so the input/output mix matters.

All prices below are **made up for practice**. A month is 30 days, which is 720 hours or 2,592,000 seconds. $V$ counts input plus output tokens, in millions (M) or billions (B).

### Entry Prediction

> [!question] Predict before reading on  
> A support assistant uses 14.4 B tokens a month, and its API bill is $7,920. One GPU replica rents for $1,440 a month. At the fastest rate that still meets the SLO, it could process about 18.7 B tokens a month.
>
> A teammate says: "One replica covers our volume, so we save $6,480 a month." What is missing?

> [!check]- Answer & Why  
> At least three things are missing.
>
> - **Peak traffic.** 18.7 B assumes the replica runs at full SLO-compliant rate all month. Real traffic rises and falls, and you must size for the peak.
> - **A spare.** With one replica, a single failure is a full outage.
> - **Operating effort.** Someone has to deploy, monitor, upgrade, and be on call.
>
> In the worked example, these turn a $1,440 estimate into $9,760, which is more than the API bill.

### Conceptual Why + Worked Example

#### Why the two bills have different shapes

The API bill is a **straight line**: twice the tokens means twice the money (at a fixed mix and hit rate).

The fleet bill is a **staircase**. It stays flat while your current replicas can absorb the peak, then jumps when you need one more.

So the break-even formula

$$
V^* \times p = F \quad\Rightarrow\quad V^* = \frac{F}{p}
$$

is only valid if the fleet priced in $F$ can actually serve $V^*$ tokens. You must check, and sometimes recalculate.

```mermaid
flowchart TD
    A["Gateway log: tokens, hit rate, peak rate"] --> B["Average API price p"]
    A --> C["Load sweep: SLO rate per replica"]
    C --> D["N = serving replicas at peak + spare"]
    D --> M{"Requests in flight fit in KV memory?"}
    M -- "No" --> R["Memory binds: size N by memory"]
    M -- "Yes" --> E["F = GPU bill + operating effort"]
    R --> E
    B --> V["V* = F / p"]
    E --> V
    V --> G{"Can N replicas serve V*?"}
    G -- "No: raise N" --> E
    G -- "Yes" --> H["Compare actual volume, then check the next step"]
```

#### The data

**Gateway unified usage log, one month**

| Field | Value |
| --- | --- |
| Requests | 6,000,000 |
| Mean input / output tokens | 2,000 / 400 |
| Token-weighted cache hit rate (share of input tokens read from cache) | 60% |
| Average / peak arrival rate | 2.3 / 8 requests per second |

**API price per 1M tokens:** fresh input $0.50, cached input $0.10, output $2.00, no cache write premium.

**Load sweep on one replica** (same lengths and hit rate; SLO: p95 TTFT ≤ 1.5 s over the test window)

| Offered requests/s | Total tokens/s | p95 TTFT | Verdict |
| --- | --- | --- | --- |
| 2 | 4,800 | 0.8 s | passes |
| 3 | 7,200 | 1.4 s | **passes: capacity** |
| 4 | 9,600 | 3.9 s | fails |

Notice the last row. Tokens per second went **up** while TTFT broke the SLO. Throughput alone cannot tell you what a user waits for.

#### Step 1: Price the month on the API

*Why: the bill depends on three token types with three prices, so count each separately.*

| Token type | Volume | Price per 1M | Cost |
| --- | --- | --- | --- |
| Fresh input (40% of 12,000 M) | 4,800 M | $0.50 | $2,400 |
| Cached input (60% of 12,000 M) | 7,200 M | $0.10 | $720 |
| Output | 2,400 M | $2.00 | $4,800 |
| **Total** | **14,400 M** |  | **$7,920** |

The average price (often called the **blended price**) is $p = 7{,}920 / 14{,}400 = \$0.55$ per 1M tokens.

This reuses your hit-rate savings arithmetic. Caching saves $7{,}200 \times (0.50 - 0.10) = \$2{,}880$. Without it, the API bill would be $10,800.

#### Step 2: Size the fleet for the peak

*Why: users arrive at the peak rate, not the monthly average.*

- Serving replicas: $\lceil 8 / 3 \rceil = 3$ (the brackets $\lceil\ \rceil$ mean "round up").
- Add 1 spare for a lost replica, so $N = 4$.

#### Step 3: Check memory

*Why: a replica can pass a throughput estimate and still run out of KV-cache space.*

The model has 32 layers, 8 KV heads, head dimension 128, and a 2-byte KV cache:

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes per token}
$$

The GPU has 48 GB. Subtract 16 GB of weights (8 billion × 2 bytes) and 4 GB of overhead, leaving 28 GB for KV cache. That holds about 213,600 tokens. At a planning length (p95 prompt + output) of 3,500 tokens, **61 sequences** fit.

How many are in flight at capacity? Mean TTFT is 0.6 s and TPOT is 0.02 s:

$$
W = 0.6 + 399 \times 0.02 = 8.58 \text{ s}, \qquad L = \lambda W = 3 \times 8.58 \approx 26
$$

Since $26 < 61$, memory is not the limit. The TTFT SLO is the binding constraint.

#### Step 4: Add up the fixed cost

*Why: GPU rent is not the only bill that arrives regardless of traffic.*

Each replica is one GPU at $2.00 per hour. Operating effort is a quarter of an engineer who costs $16,000 a month.

$$
F = (4 \times \$2.00 \times 720) + \$4{,}000 = \$9{,}760
$$

At today's volume, **the API is cheaper**: $7,920 against $9,760.

#### Step 5: Solve, then check the fleet

$$
V^* = \frac{9{,}760}{0.55} \approx 17{,}745 \text{ M tokens}
$$

*Why check: more volume means a higher peak.* If the traffic keeps the same shape, 17,745 M is 1.23 times today's volume. The peak becomes $8 \times 1.23 = 9.86$ requests/s. That needs $\lceil 9.86/3 \rceil = 4$ serving replicas plus 1 spare, so **5, not 4**. The first answer is invalid.

Recalculate with $N = 5$:

$$
F = \$11{,}200, \qquad V^* = \frac{11{,}200}{0.55} \approx 20{,}364 \text{ M}
$$

Check again: the peak is 11.3 requests/s, which needs 4 serving + 1 spare = 5. It is consistent, so **break-even is about 20.4 B tokens a month**.

#### Step 6: Look past the first crossing

*Why: the next stair can put the API back in front.*

At 21.6 B the peak reaches 12 requests/s, the most that 4 serving replicas can handle. Beyond that, $F$ jumps to $12,640, and the API wins again until about 23.0 B.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 420" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>API straight line versus fleet staircase (svg_diagram)</title>  
<rect x="390.9" y="40" width="37.1" height="320" fill="`#16a34a`" opacity="0.15" />  
<rect x="469.5" y="40" width="210.5" height="320" fill="`#16a34a`" opacity="0.15" />  
<path d="M80 40 V360 H680" fill="none" stroke="currentColor" stroke-width="1" />  
<line x1="212" y1="100" x2="212" y2="360" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="80" y1="325.7" x2="680" y2="74.3" stroke="`#2563eb`" stroke-width="3" />  
<path d="M80 261.3 H104 V228.3 H266 V195.4 H428 V162.5 H590 V129.6 H680" fill="none" stroke="`#d97706`" stroke-width="3" />  
<circle cx="390.9" cy="195.4" r="4" fill="currentColor" />  
<circle cx="469.5" cy="162.5" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="386" y="188" text-anchor="end">20.4 B</text>  
<text x="465" y="154" text-anchor="end">23.0 B</text>  
<text x="218" y="348">today 14.4 B</text>  
<text x="72" y="318" text-anchor="end">6k</text>  
<text x="72" y="227" text-anchor="end">10k</text>  
<text x="72" y="135" text-anchor="end">14k</text>  
<text x="72" y="44" text-anchor="end">18k</text>  
<text x="80" y="378" text-anchor="middle">10</text>  
<text x="230" y="378" text-anchor="middle">15</text>  
<text x="380" y="378" text-anchor="middle">20</text>  
<text x="530" y="378" text-anchor="middle">25</text>  
<text x="680" y="378" text-anchor="middle">30</text>  
<text x="380" y="405" text-anchor="middle">Monthly volume (billion tokens)</text>  
<text x="22" y="200" text-anchor="middle" transform="rotate(-90 22 200)">Monthly cost (USD)</text>  
<text x="130" y="55">API bill (straight line)</text>  
<text x="130" y="75">Fleet bill (staircase)</text>  
<text x="130" y="95">Shaded: self-host cheaper</text>  
</g>  
<line x1="95" y1="51" x2="122" y2="51" stroke="`#2563eb`" stroke-width="3" />  
<line x1="95" y1="71" x2="122" y2="71" stroke="`#d97706`" stroke-width="3" />  
<rect x="95" y="84" width="27" height="12" fill="`#16a34a`" opacity="0.3" />  
</svg>

*Figure (svg_diagram): self-hosting wins briefly, loses at the next step, then stays ahead.*

**Will it stay ahead?** Compare one more serving replica with what it replaces:

- It **costs** $1,440 a month.
- It adds 3 requests/s of peak capacity. At this traffic shape, that is 5,400 M tokens, which would cost $5{,}400 \times 0.55 = \$2{,}970$ on the API.

Each step replaces more than it costs, so the gap eventually stays in your favor, here above about 23 B. This holds only if operating effort stays near $4,000.

#### The misconception: "Self-hosting is always cheaper at scale"

Scale helps **only if** one added replica replaces more API spend than it costs. A spiky workload or a cheap API can fail that test, and then no volume ever breaks even.

Leaving out a single item can also reverse today's verdict:

| What you leave out | Comparison you get | Wrong conclusion |
| --- | --- | --- |
| Nothing | API $7,920 vs fleet $9,760 | (correct: API) |
| Cache discount | API $10,800 vs fleet $9,760 | Self-host |
| Operating effort | API $7,920 vs fleet $5,760 | Self-host |
| Peak and spare | API $7,920 vs fleet $5,440 | Self-host |

The last row uses one replica ($1,440) plus $4,000 of effort.

### Faded Example

A code-review assistant has this month of traffic:

| Item | Value |
| --- | --- |
| Requests | 4,000,000, each with 4,000 input and 1,000 output tokens |
| Cache hit rate | 50% |
| API price per 1M (fresh / cached / output) | $1.00 / $0.20 / $4.00 |
| Peak rate | 5 requests/s |
| SLO-compliant rate per replica | 1.2 requests/s (memory already checked) |
| Replica | 2 GPUs at $2.50 per GPU-hour |
| Spare / operating effort | 1 replica / $8,000 |

**Given:** input is 16,000 M (8,000 M fresh and 8,000 M cached), and output is 4,000 M.

> [!question] Fill in the missing steps
>
> 1. API bill and $p$ = ?
> 2. $N$ and $F$ = ?
> 3. $V^*$ = ?
> 4. Can that fleet serve $V^*$?
> 5. Which option is cheaper at 25,000 M?

> [!check]- Answer & Why
>
> 1. $8{,}000 \times 1.00 + 8{,}000 \times 0.20 + 4{,}000 \times 4.00 = \$25{,}600$. Then $p = 25{,}600 / 20{,}000 = \$1.28$.
> 2. $\lceil 5/1.2 \rceil + 1 = 6$ replicas. Each costs $2 \times 2.50 \times 720 = \$3{,}600$, so $F = 6 \times 3{,}600 + 8{,}000 = \$29{,}600$.
> 3. $V^* = 29{,}600 / 1.28 = 23{,}125$ M.
> 4. Yes. The peak scales to $5 \times 23{,}125/20{,}000 = 5.78$ requests/s. That still needs 5 serving + 1 spare, so no recalculation is needed.
> 5. **The API**, even though 25,000 M is above $V^*$. The peak is 6.25 requests/s, which needs 6 serving + 1 spare = 7 replicas. The fleet costs $33,200 and the API costs $25{,}000 \times 1.28 = \$32{,}000$.
>
> **Why it matters:** "above break-even" is not a permanent verdict when costs move in steps.

### Boundary Conditions & Failure Modes

| What changes | Why the calculation breaks | What to do |
| --- | --- | --- |
| Traffic gets spikier | Replicas follow the peak, but API cost follows total tokens | Recompute with the new peak |
| Prompt or output lengths shift | Both $p$ and replica capacity change | Re-read the log and rerun the load sweep |
| Hit rates differ between the two options | Your replicas have separate caches and their own eviction | Measure each. On the API, hits lower the bill. On your fleet, they can raise capacity |
| Provider charges for cache writes | Some input tokens cost more than the fresh price | Add a separate write line in Step 1 |
| You autoscale | $F$ is no longer "$N$ replicas all month" | Add up actual replica-hours, allowing for cold-start delay |
| Operating effort grows with the fleet | Each stair costs more than GPU rent | Include the extra effort in that step |

**Compare like with like.** Both options must pass the same quality gate and SLO. If quantization is what makes your fleet affordable, test it on each task slice, because quality loss can be uneven across tasks.

**A third option exists.** Your gateway can send steady base traffic to your fleet and overflow to an API through a fallback chain. That needs fewer peak replicas, but price the overflow tokens and test that the fallback meets the SLO.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: no hints
>
| Item | Value |
| --- | --- |
| Requests per month | 10,000,000, each with 3,000 input and 600 output tokens |
| Cache hit rate | 50% |
| API price per 1M (fresh / cached / output) | $1.00 / $0.20 / $3.00 |
| Peak rate | 12 requests/s |
| SLO-compliant rate per replica | 2 requests/s |
| Replica | 2 GPUs at $3.00 per GPU-hour |
| Spare / operating effort | 1 replica / $6,000 |
| Model KV shape | 40 layers, 8 KV heads, head dim 128, 2 bytes |
| KV budget per replica / planning length | 40 GB / 5,000 tokens |
| Mean TTFT / TPOT | 0.8 s / 0.02 s |
>
> Find the break-even volume, confirm memory, and state what you would do today.

> [!check]- Answer & Why  
> **API.** $15{,}000 \times 1.00 + 15{,}000 \times 0.20 + 6{,}000 \times 3.00 = \$36{,}000$ for 36,000 M, so $p = \$1.00$.
>
> **Memory.** Each token takes $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes. The budget holds about 244,000 tokens, or 48 sequences. In flight: $W = 0.8 + 599 \times 0.02 = 12.78$ s and $L = 2 \times 12.78 \approx 26$. Memory does not bind.
>
> **Fleet today.** $\lceil 12/2 \rceil + 1 = 7$ replicas at $4,320 each, plus $6,000, gives $F = \$36{,}240$.
>
> **First solve.** $V^* = 36{,}240$ M. The peak becomes about 12.08 requests/s, which needs 7 serving replicas, not 6.
>
> **Second solve.** With 8 replicas, $F = \$40{,}560$ and $V^* = 40{,}560$ M. The peak is about 13.5 requests/s, still 7 serving. **Break-even is about 40.6 B.**
>
> **Today:** stay on the API. The $240 gap looks like a near tie, but any growth in peak forces an eighth replica, and the current 6 serving replicas are already at their limit.
>
> **Beyond:** the API wins again from 42 B to about 44.9 B. In the long run, each serving replica costs $4,320 and replaces $6,000 of API spend, so self-hosting eventually stays ahead if effort stays flat.

> [!question] Transfer: the morning burst  
> A report generator gets most of its traffic in a short morning burst, so its peak rate is **10 times** its monthly average. Requests use 3,600 tokens, $p = \$0.50$, and a replica costs $4,320 a month and handles 2 requests/s within the SLO.
>
> A manager says: "Volume will grow 100 times next year, so self-hosting will surely pay off." Assume the traffic shape stays the same. Is the manager right? What would have to change?

> [!check]- Answer & Why  
> **No.** Test one serving replica.
>
> - It covers 2 requests/s at peak, which is 0.2 requests/s on average.
> - That is $0.2 \times 2{,}592{,}000 = 518{,}400$ requests, or about 1,866 M tokens a month.
> - On the API those tokens cost about $933. The replica costs $4,320.
>
> Every step adds far more cost than it replaces, so growth **widens** the loss. A spare and operating effort make it worse.
>
> **What would have to change:** let $r$ be the peak-to-average ratio. One replica replaces $9{,}331 / r$ dollars of API spend, so it beats $4,320 only when $r < 2.16$. You could get there by spreading deferrable reports across the day, if users accept that. A higher SLO-compliant rate or cheaper GPUs would also move the threshold. Passing this test is necessary but not enough: the volume must still pay for the spare and the operating effort.

### Retention Anchors

**Decision triggers**

- "Should we self-host?" Start with the gateway log and a load sweep, not the GPU price.
- You have just computed $V^* = F/p$. Resize the fleet at $V^*$ before believing it.
- "It gets cheaper at scale." Compare the cost of one more replica with the API spend it replaces.

**Invariants**

- The API bill follows **total tokens**.
- The fleet bill follows **peak load, in steps**.
- $V^*$ holds only for the stated mix, hit rate, traffic shape, SLO, and prices.

**Error traps**

| Trap | Fix |
| --- | --- |
| Sizing from average rate or peak tokens/s | Use the SLO-compliant rate at peak arrivals |
| Using the undiscounted API input price | Price fresh and cached tokens separately |
| Counting only GPU rent | Add the spare and the operating effort |
| Stopping at the first crossing | Check the next stair |
