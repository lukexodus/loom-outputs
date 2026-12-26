## Sizing Replicas for a Concurrency Spike

### Advance Organizer

**Goal:** Given a traffic spike, work out how many replicas to run so that requests fit in GPU memory, latency targets hold, and one failure does not break either.

**What you already have:**

- **Memory-limited concurrency (ch03.it07):** the KV-cache budget, divided by the tokens you plan for per request, gives how many requests one replica can hold at once.
- **Safe throughput (ch07.it02):** a load sweep (testing one replica at rising request rates) gives the highest rate at which it still meets its SLO (service level objective, its latency target).
- **Little's Law (ch00.it10):** requests in flight $L$ = arrival rate $\lambda$ × average time in system $W$.

**When this applies:** you have a known or forecast peak, one model on one GPU type, and you need a fixed replica count that covers that peak.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Replica count at peak** | Replicas needed during the busiest period, not on an average day |
| **Binding constraint** | Whichever limit, memory or SLO-compliant rate, demands more replicas |
| **Headroom for a lost replica** | Extra capacity so the survivors can carry the peak when one replica fails |

The symbol $\lceil x \rceil$ means "round $x$ **up** to a whole number", because you cannot run 6.5 replicas.

> [!question] Entry Prediction  
> Traffic averages 8 requests per second (req/s) and peaks at 26 req/s. One replica meets its SLO up to 4 req/s.
>
> 1. A teammate says, "8 ÷ 4 = 2 replicas." What happens during the peak?
> 2. Another says, "The KV cache has room for every request in flight, so latency will be fine." Is that enough?

> [!check]- Answer & Why
>
> 1. Each of the 2 replicas receives 26 ÷ 2 = 13 req/s, more than three times its safe rate. Work arrives faster than it finishes, so queue wait and TTFT (time to first token) climb. The average describes a moment that is not the one hurting you.
> 2. No. Free memory only means a request can be **held**. It says nothing about how fast its prompt is processed or how fast its tokens come out. The worked example shows a replica with spare KV cache and a broken SLO.

### Conceptual Why + Worked Example

#### Why two separate counts?

A replica can run out of two different things:

- **Room.** Every request in flight occupies KV cache until it finishes.
- **Speed.** Prefill and decode share the GPU, so more arrivals eventually push TTFT or TPOT (time per output token) past the target.

Each limit gives its own replica count. You must satisfy **both**, so you take the **larger** one. Adding the two would count the same replicas twice, since each replica supplies room and speed together.

```mermaid
flowchart TD
    P["Peak arrival rate from gateway log"] --> M["Memory count: round up (rate × W ÷ slots per replica)"]
    P --> R["SLO count: round up (rate ÷ safe rate per replica)"]
    K["KV byte arithmetic"] --> M
    S["Load sweep"] --> R
    S -->|"W at the safe rate"| M
    M --> X["Take the larger: binding constraint"]
    R --> X
    X --> H["Add headroom for a lost replica"]
    H --> V{"With one replica gone, do both limits still hold?"}
    V -->|Yes| D["Done"]
    V -->|No| H
```

#### The evidence

**Gateway log** (all replicas combined, one-minute windows):

```
window   arrivals   rate (req/s)
11:58       498        8.3
11:59       522        8.7
12:00      1080       18.0
12:01      1560       26.0   <- peak
12:02      1500       25.0
12:03       720       12.0
day average            8.0
```

**Model and GPU:** 32 layers, 8 KV heads, head dimension 128, FP16 (2 bytes per element). The GPU has 80 GB of VRAM, weights take 16 GB, and runtime and activation overhead takes 4 GB. All GB here are decimal.

**Planning length:** the 95th-percentile request holds 4,000 tokens (prompt + output).

**SLO:** p95 TTFT ≤ 1.0 s and p95 TPOT ≤ 40 ms. "p95" is the value that 95% of requests are at or below.

**Load sweep** (one replica, same request mix as production):

| Rate (req/s) | Mean $W$ (s) | In flight | Output tok/s | p95 TTFT (s) | p95 TPOT (ms) | Preemptions |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 8.0 | 8 | 280 | 0.35 | 24 | 0 |
| 2 | 8.5 | 17 | 560 | 0.48 | 28 | 0 |
| 3 | 9.0 | 27 | 840 | 0.70 | 33 | 0 |
| **4** | **10.0** | **40** | **1,120** | **0.95** | **39** | **0** |
| 5 | 12.0 | 60 | 1,400 | 2.40 | 51 | 0 |
| 6 | 15.0 | 90 | 1,680 | 6.10 | 66 | 0 |

#### Step 1: Find the safe rate and its $W$

The last row meeting both targets is **4 req/s**, so $r_{max} = 4$ and $W = 10$ s.

*Why this $W$?* It describes a replica running the way you intend to run it. A $W$ from an overloaded replica includes long queue waits.

#### Step 2: Find the memory slots per replica

Bytes of KV cache per token:

$$
2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes}
$$

The leading 2 covers keys and values. The final 2 is bytes per element.

KV budget: $80 - 16 - 4 = 60$ GB.

Token capacity: $60 \times 10^9 \div 131{,}072 \approx 457{,}763$ tokens.

Memory-limited concurrency: $457{,}763 \div 4{,}000 = 114.4$, so $C_{mem} = 114$.

*Why round down here?* A 0.4 of a request cannot be held. Slots per replica round down, and replica counts round up.

#### Step 3: Compute both counts at the peak

**Memory count.** First use Little's Law to get requests in flight across the fleet:

$$
L = 26 \times 10 = 260
$$

$$
N_{mem} = \lceil 260 \div 114 \rceil = \lceil 2.28 \rceil = 3
$$

**SLO count:**

$$
N_{SLO} = \lceil 26 \div 4 \rceil = \lceil 6.5 \rceil = 7
$$

#### Step 4: Name the binding constraint

$$
N_{peak} = \max(3, 7) = 7
$$

The **SLO-compliant rate binds**. Buying more memory per replica would not lower this count.

Look at the 5 req/s row: 60 requests in flight against 114 slots, with zero preemptions, yet p95 TTFT is 2.40 s. **The cache fits and the SLO still fails.**

The TTFT histograms (1,000 requests each) show the damage:

```
TTFT bucket      at 4 req/s     at 5 req/s
0    - 0.25 s       180             90
0.25 - 0.5  s       440            260
0.5  - 1.0  s       340            320
1.0  - 2.0  s        35            240   <- misses the target
2.0  - 4.0  s         5             85   <- p95 lands here
over 4 s              0              5
within 1.0 s       96.0%          67.0%
```

Output throughput **rose** from 1,120 to 1,400 tokens/s while the share of requests starting on time collapsed. A throughput figure cannot tell you what users wait for their first token.

#### Step 5: Add headroom for a lost replica

$$
N_{run} = N_{peak} + 1 = 8
$$

*Why?* With exactly 7, one failure leaves 6, each taking $26 \div 6 = 4.33$ req/s. That is above the safe rate. Covering one failure is a common default, but how many failures to survive is your policy choice.

#### Step 6: Verify the failure case

With 7 survivors, each takes $26 \div 7 = 3.71$ req/s, which is at most 4 ✓. Each holds at most about $3.71 \times 10 = 37$ requests on average, under 114 ✓.

**Result: run 8 replicas.**

| Sizing method | Replicas | Per-replica rate at peak | Outcome |
| --- | --- | --- | --- |
| Average load | 2 | 13.0 | Severe queueing |
| Memory only | 3 | 8.7 | Beyond every tested rate that already failed |
| Peak, no headroom | 7 | 3.7 | Fails after one loss (4.33) |
| Peak plus one | 8 | 3.25 | Holds, even after one loss |

### Faded Example

A document-analysis service uses the same model and GPU, so token capacity is still 457,763. Its requests are much longer.

- Planning length: 16,000 tokens
- Peak arrival rate: 9 req/s
- Load sweep: $r_{max} = 2$ req/s, with mean $W = 20$ s at that rate
- Typical requests are far shorter than the planning length, which is why the sweep could hold about 40 at once

> [!question] Fill in the missing steps
>
> 1. $C_{mem}$ = ______
> 2. Fleet requests in flight $L$ = ______
> 3. $N_{mem}$ = ______
> 4. $N_{SLO}$ = ______
> 5. Binding constraint = ______
> 6. Replicas to run = ______
> 7. After losing one replica, does each survivor pass both limits?

> [!check]- Answer & Why
>
> 1. $457{,}763 \div 16{,}000 = 28.6$, rounded **down** to **28**.
> 2. $9 \times 20 = $ **180**.
> 3. $\lceil 180 \div 28 \rceil = \lceil 6.43 \rceil = $ **7**.
> 4. $\lceil 9 \div 2 \rceil = \lceil 4.5 \rceil = $ **5**.
> 5. **Memory**, because 7 > 5. Long requests each occupy a large slice of cache for a long time.
> 6. $7 + 1 = $ **8**.
> 7. Survivors: 7. Memory: $180 \div 7 \approx 25.7$, under 28 ✓. Rate: $9 \div 7 \approx 1.29$, under 2 ✓.
>
> **Why the sweep and the memory count disagree:** the sweep reflects the lengths that actually arrived. The memory count reserves the 95th-percentile length for every slot, which is deliberately cautious. State your planning percentile with the answer, because changing it can change the replica count.

### Boundary Conditions & Failure Modes

#### When the inputs mislead

| Situation | What breaks | What to do |
| --- | --- | --- |
| $W$ taken from a quiet hour | Requests in flight are undercounted | Use $W$ at the safe rate |
| $W$ taken during overload | Queue wait inflates the memory count | Use $W$ at the safe rate |
| Longer prompts or outputs than tested | Both $r_{max}$ and $C_{mem}$ are stale | Re-measure lengths and re-run the sweep |
| Prefix hit rate drops (for example, a timestamp added to the system prompt) | More prefill work, so $r_{max}$ falls | Sweep with a realistic or pessimistic hit rate |
| Agent workflows | One user task makes several model calls | Count **model calls** per second |
| Clients retry after 429 or 503 responses | Real arrivals exceed user demand | Include retries in $\lambda$ and enforce a retry budget |

#### When the fleet is not evenly loaded

The formulas assume each replica gets an equal share. Prefix-hash affinity routing can break that.

With 8 replicas at 26 req/s, a replica receiving 20% of traffic gets 5.2 req/s and misses the SLO, even though the fleet average is 3.25. The largest safe share is $4 \div 26 \approx 15\%$. Check the **busiest** replica.

#### When the headroom is too small

If two replicas share one physical machine, one machine failure removes two replicas. Size headroom for the **largest group that can fail together**.

#### What the arithmetic does not promise

- Little's Law gives an **average** number in flight. Momentary bursts go higher.
- A one-minute window can hide a sharper burst lasting a few seconds.
- A peak larger than the one you planned for is not covered.

Treat the result as a plan to confirm with a fleet-level load test.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: size a chat service
>
> - Model: 40 layers, 8 KV heads, head dimension 128, FP16
> - GPU: 48 GB VRAM, 20 GB weights, 4 GB overhead
> - Planning length: 2,000 tokens
> - Traffic: 15 req/s average, 45 req/s peak
> - Load sweep: $r_{max} = 7$ req/s, mean $W = 6$ s at that rate
> - Policy: survive the loss of one replica
>
> How many replicas do you run, and which constraint binds?

> [!check]- Answer & Why  
> **Per token:** $2 \times 40 \times 8 \times 128 \times 2 = 163{,}840$ bytes.
>
> **KV budget:** $48 - 20 - 4 = 24$ GB.
>
> **Token capacity:** $24 \times 10^9 \div 163{,}840 \approx 146{,}484$.
>
> **Slots:** $146{,}484 \div 2{,}000 = 73.2$, so 73.
>
> **Memory count:** $L = 45 \times 6 = 270$, and $\lceil 270 \div 73 \rceil = 4$.
>
> **SLO count:** $\lceil 45 \div 7 \rceil = 7$.
>
> **The SLO-compliant rate binds. Run 7 + 1 = 8 replicas.**
>
> **Check after one loss:** $45 \div 7 \approx 6.4$ req/s, under 7 ✓, and about 39 in flight, under 73 ✓.
>
> **Trap avoided:** sizing from the average gives $\lceil 15 \div 7 \rceil = 3$, so each replica would take 15 req/s at peak.

> [!question] Transfer: an agent service on paired replicas
>
> - Peak: users start 3 tasks per second, and each task makes 6 model calls
> - Per replica: $C_{mem} = 20$, $r_{max} = 3$ calls/s, mean $W = 10$ s per call
> - Each machine hosts 2 replicas, and you must survive losing one machine
>
> (a) How many machines do you need?  
> (b) A teammate proposes storing the KV cache in 8-bit instead of FP16, doubling $C_{mem}$ to 40. Does the fleet halve?

> [!check]- Answer & Why  
> **(a)** Calls arrive at $\lambda = 3 \times 6 = 18$ per second.
>
> Memory: $L = 18 \times 10 = 180$, and $\lceil 180 \div 20 \rceil = 9$.
>
> SLO: $\lceil 18 \div 3 \rceil = 6$.
>
> Memory binds, so $N_{peak} = 9$. A machine failure removes 2 replicas, so you need $9 + 2 = 11$. Machines come in pairs of replicas, so run **6 machines (12 replicas)**.
>
> **(b)** No. The new memory count is $\lceil 180 \div 40 \rceil = 5$, but the SLO count is still 6. The binding constraint **switches** to the SLO rate. You need $6 + 2 = 8$ replicas, or **4 machines**, a one-third reduction.
>
> Before accepting it, compare answers on identical inputs for each task type, since lower precision may hurt some tasks and not others. Also re-run the load sweep, because $r_{max}$ and $W$ may change.

### Retention Anchors

**Procedure**

$$
N_{mem} = \left\lceil \frac{\lambda_{peak} \times W}{C_{mem}} \right\rceil \qquad N_{SLO} = \left\lceil \frac{\lambda_{peak}}{r_{max}} \right\rceil
$$

$$
N_{run} = \max(N_{mem}, N_{SLO}) + \text{replicas lost in one failure}
$$

When machines host several replicas, round up to whole machines.

**Decision triggers**

- Someone quotes average traffic: ask for the peak and its time window.
- Someone says "it fits in memory": ask for p95 TTFT and TPOT at that rate.
- Request lengths, prefix hit rate, precision, or routing change: re-check the inputs.

**Invariants**

- Memory binds when $C_{mem} < r_{max} \times W$. Otherwise the SLO rate binds or the two tie (rounding can make the counts equal).
- Improving the non-binding limit does not reduce the replica count.
- The plan must still hold **after** the failure.

**Common traps**

- Sizing from average load.
- Treating a fitting KV cache as proof of meeting latency targets.
- Counting user tasks when you should count model calls.
- Assuming traffic splits evenly across replicas.

**Related Topics:** ch00.it10 (Little's Law), ch03.it07 (memory-limited concurrency), ch07.it02 (load sweeps), and next, ch07.it04 on spikes that arrive faster than a fleet can respond.
