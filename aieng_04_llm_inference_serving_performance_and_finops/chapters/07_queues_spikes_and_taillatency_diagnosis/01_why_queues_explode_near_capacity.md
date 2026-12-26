## Why Queues Explode Near Capacity

### Advance Organizer

You can already read a request's **queue wait** from its timestamps, and you know it adds straight onto time to first token (TTFT). This unit explains where that wait comes from, and why it grows so sharply when a server gets busy. That matters for cost, because idle hardware is expensive and there is always pressure to run it fuller.

Three refreshers:

- **JSON Lines logs:** a loop reads one line at a time and parses each line into a dictionary.
- **Little's Law:** $L = \lambda \times W$, so requests in flight equal arrival rate times time in system.
- **Nearest-rank percentile:** sort the values and take the one at position $\lceil p/100 \times n \rceil$, where $\lceil\ \rceil$ means "round up".

The new ideas are **utilization**, **queues from uneven arrivals**, and **tail wait near saturation** (saturation means being at or very near full capacity).

Throughout, the model is deliberately small: **one server, handling one request at a time, first come, first served**. A real LLM replica handles many requests together, and we return to that difference below.

> [!question] Entry Prediction  
> A server needs 2 s on average per request. Requests arrive at random moments. You raise traffic until the server goes from busy 50% of the time to busy 95% of the time, which is 1.9 times as many requests.
>
> By roughly what factor does the **p99 queue wait** grow: 2×, 4×, or 12×? Write down your guess before reading on.

> [!check]- Answer & Why  
> About **12×**: from roughly 16 s to roughly 180–200 s in the simulation below. Traffic less than doubles, but the server's spare time shrinks from 50% to 5%, a factor of 10. Spare time is what clears a backlog, so the wait follows the shrinking spare time much more than the growing traffic.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a gateway log

Here is an illustrative log for one replica. Each request takes exactly 2 s of work. Times are seconds on one clock.

```json
{"id":"A","arrived":0.0,"started":0.0,"finished":2.0}
{"id":"B","arrived":4.0,"started":4.0,"finished":6.0}
{"id":"C","arrived":5.0,"started":6.0,"finished":8.0}
{"id":"D","arrived":5.5,"started":8.0,"finished":10.0}
{"id":"E","arrived":6.0,"started":10.0,"finished":12.0}
{"id":"F","arrived":13.0,"started":13.0,"finished":15.0}
```

Queue wait is `started − arrived`, giving **0, 0, 1, 2.5, 4, 0** seconds.

Now measure how busy the server was. It worked for $6 \times 2 = 12$ s out of 15 s, which is **80%**. It was idle 20% of the time, yet request E waited twice as long as its own work took.

Compare the same six requests arriving **evenly**, every 2.5 s. Each one finishes 0.5 s before the next arrives, so every wait is zero. The average load is identical and only the spacing differs.

The cause is that **idle time cannot be saved up**. The server's quiet stretch from 2 s to 4 s did nothing to help the cluster of C, D and E that came later.

#### A familiar picture

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Two panels of one highway and toll booth. With moderate traffic cars pass freely; with slightly more traffic a long line backs up behind the booth.](Attachments/ch07_it01_v1.png)
*Same road, same booth: near capacity, a few extra cars produce a long line.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

In the picture, the **same toll booth** is the server, each car is a request, and the **long waiting line** is the queue. **Moderate traffic** flows because gaps between cars let the booth catch up. **A few more cars** remove those gaps.

**Where the analogy breaks:** on a real highway, crowded drivers slow down and the road can move fewer cars than before. Our server never slows down. It keeps working at full speed, and the line grows only because work arrives in clumps with too little spare time to clear them.

#### Representational: naming the quantities

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Service time** $S$ | Work time for one request, excluding waiting | 2 s |
| **Service rate** $\mu$ | Most requests per second the server can finish, $1/S$ | 0.5 req/s |
| **Arrival rate** $\lambda$ | Requests arriving per second | 0.4 req/s |
| **Utilization** $\rho$ | Fraction of time the server is busy, $\lambda/\mu$ | $0.4/0.5 = 80\%$ |

Utilization is also $\lambda \times S$. This is Little's Law applied to the server alone: the average number of requests being worked on equals arrival rate times work time.

This $\rho$ is **not** the "GPU utilization" gauge on a dashboard. That gauge does not tell you what fraction of the replica's request capacity you are using.

---

### Build It: A Tiny Queue Simulation

#### The one rule

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Is the server free?"}
    B -- Yes --> C["Start now: wait = 0"]
    B -- No --> D["Stand in line until earlier work finishes"]
    D --> E["Start: wait = start - arrival"]
    C --> F["Server is busy until start + service time"]
    E --> F
    F -.->|"delays later arrivals"| B
```

In code, the whole diagram is one line: `start = max(arrival, server_free_at)`. The function `max` returns the larger of two numbers, so a request starts when it has arrived **and** the server is free.

Save this as `queue_sim.py` and run `python queue_sim.py`:

```python
import math
import random

def simulate(utilization, n=1_000_000, mean_service=2.0, seed=1):
    random.seed(seed)                      # same seed = same "random" run
    arrival_rate = utilization / mean_service
    arrival = 0.0
    server_free_at = 0.0
    waits = []
    for _ in range(n):
        arrival += random.expovariate(arrival_rate)   # uneven gap
        start = max(arrival, server_free_at)          # wait if busy
        waits.append(start - arrival)
        server_free_at = start + random.expovariate(1 / mean_service)
    return waits

def percentile(values, p):                            # nearest rank
    ordered = sorted(values)
    rank = math.ceil(p * len(ordered) / 100)
    return ordered[rank - 1]

for u in [0.50, 0.70, 0.80, 0.90, 0.95]:
    waits = simulate(u)
    mean = sum(waits) / len(waits)
    print(u, round(mean, 1), round(percentile(waits, 50), 1),
          round(percentile(waits, 99), 1))
```

`random.expovariate(rate)` draws a random duration whose average is `1 / rate`. Most draws are short and a few are long. It supplies both the uneven gaps between arrivals and the uneven request sizes.

#### Observed output (seconds)

| Utilization | Mean wait | p50 wait | p99 wait |
| --- | --- | --- | --- |
| 50% | 2.0 | 0.0 | 15.6 |
| 70% | 4.6 | 2.2 | 28.1 |
| 80% | 7.9 | 4.7 | 43.5 |
| 90% | 17.8 | 11.6 | 88.2 |
| 95% | 39.0 | 25.3 | 206.3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" width="100%" role="img" aria-label="Queue wait versus utilization (svg_diagram)" font-family="sans-serif" font-size="12">  
<rect width="660" height="370" fill="`#ffffff`" />  
<text x="330" y="18" text-anchor="middle" font-size="14" fill="`#111111`">Queue wait vs utilization (svg_diagram)</text>  
<g stroke="`#dddddd`"><line x1="70" y1="238.6" x2="600" y2="238.6" /><line x1="70" y1="177.3" x2="600" y2="177.3" /><line x1="70" y1="115.9" x2="600" y2="115.9" /><line x1="70" y1="54.5" x2="600" y2="54.5" /></g>  
<g stroke="`#333333`"><line x1="70" y1="300" x2="610" y2="300" /><line x1="70" y1="300" x2="70" y2="30" /></g>  
<g fill="`#333333`" text-anchor="end"><text x="62" y="304">0</text><text x="62" y="243">50</text><text x="62" y="181">100</text><text x="62" y="120">150</text><text x="62" y="59">200</text></g>  
<g fill="`#333333`" text-anchor="middle"><text x="70" y="318">50%</text><text x="187.8" y="318">60%</text><text x="305.6" y="318">70%</text><text x="423.3" y="318">80%</text><text x="541.1" y="318">90%</text><text x="600" y="318">95%</text><text x="335" y="345">Utilization</text></g>  
<text x="20" y="165" transform="rotate(-90 20 165)" text-anchor="middle" fill="`#333333`">Wait (seconds)</text>  
<polyline fill="none" stroke="`#c0392b`" stroke-width="2.5" points="70,280.9 128.9,278.2 187.8,274.8 246.7,270.7 305.6,265.3 364.4,257.7 423.3,246.2 482.2,227.3 511.7,212.1 541.1,189.5 564.7,161.3 588.2,114.2 600,76.4" />  
<polyline fill="none" stroke="`#1f5fa8`" stroke-width="2.5" stroke-dasharray="6 4" points="70,297.5 128.9,297 187.8,296.3 246.7,295.4 305.6,294.3 364.4,292.6 423.3,290.2 482.2,286.1 511.7,282.8 541.1,277.9 564.7,271.8 588.2,261.6 600,253.4" />  
<line x1="600" y1="46.8" x2="600" y2="102.4" stroke="`#c0392b`" stroke-width="1.5" />  
<g fill="`#c0392b`"><circle cx="70" cy="280.9" r="4" /><circle cx="305.6" cy="265.5" r="4" /><circle cx="423.3" cy="246.6" r="4" /><circle cx="541.1" cy="191.8" r="4" /><circle cx="600" cy="46.8" r="4" /></g>  
<text x="500" y="100" text-anchor="end" fill="`#c0392b`">p99 wait (line: theory, dots: seed 1)</text>  
<text x="592" y="245" text-anchor="end" fill="`#1f5fa8`">mean wait (theory)</text>  
<text x="590" y="42" text-anchor="end" fill="`#c0392b`">bar: spread over 8 seeds</text>  
</svg>

The curve is nearly flat on the left and nearly vertical on the right. That is **tail wait near saturation**.

**A measurement warning.** Changing `seed` from 1 to 8 moves the p99 at 50% only between 15.6 and 15.9 s. At 95% it ranges from **161 to 206 s**, even with a million requests each. Near saturation, backlogs last a long time, so short measurements can badly mislead. With only 2,000 requests and six seeds, the 95% p99 came out between 48 and 86 s.

---

### First-Principles Mechanism & Misconceptions

#### Why: spare capacity drains the backlog

A clump of arrivals creates a backlog. It shrinks only as fast as the server can **outpace** new arrivals, which on average is $\mu - \lambda$.

| Utilization | Drain rate $\mu - \lambda$ | Time to clear 10 extra requests |
| --- | --- | --- |
| 50% | $0.5 - 0.25 = 0.25$ req/s | 40 s |
| 95% | $0.5 - 0.475 = 0.025$ req/s | 400 s |

Slow draining also means the next clump often lands **before the last one has cleared**, so backlogs stack.

#### The formula, from Little's Law

Let $W$ be the mean queue wait and $L$ the average number of requests at the server, waiting or being served.

1. With random arrivals, a newcomer finds $L$ requests ahead of it on average.
2. With this kind of random service time, each of those needs $S$ more on average, even the one already started. So $W = L \times S$.
3. Little's Law gives $L = \lambda \times (W + S)$.

Substitute, using $\rho = \lambda S$:

$$
W = \rho\,(W + S)
$$

Solve this one equation for $W$:

$$
W = S \times \frac{\rho}{1-\rho}
$$

**Worked check at 95%:** $2 \times 0.95 / 0.05 = 38$ s. The simulation gave 39.0 s.

The invariant to remember is the **$1-\rho$ in the denominator**: as spare capacity approaches zero, wait grows without limit. The exact formula holds for one server, random arrivals, this random service pattern, first come first served, and nobody giving up. The p99 is several times the mean (about 5 to 8 times in the table), so the mean alone cannot verify a percentile SLO.

#### Boundary conditions

- **Many slots at once.** I reran the model with 8 requests served in parallel, each still averaging 2 s. The p99 wait was 0.9 s at 50%, 4.7 s at 80%, 10.4 s at 90% and 25 s at 95%. The waits are far smaller, but the sharp climb remains.
- **Real continuous batching** also changes TPOT as the batch changes, so do not copy these numbers onto a GPU. Measure your own replica.
- **Timeouts and retries** are absent here. Retries add arrivals just when the server is busiest, which is one reason you use a retry budget.

#### Misconception 1: "Average load is below capacity, so there is no queue"

> [!question] Predict  
> A replica can finish 0.5 req/s. Its dashboard shows an hourly average of 0.4 req/s. Can requests be waiting?

> [!check]- Answer & Why  
> **Refute:** yes. The gateway log above has exactly this load, with waits up to 4 s. The simulation at 80% has a mean wait of about 8 s and a p99 of about 44 s.
>
> **Repair:** an average says how much work arrives, not **when**. Work arriving in clumps must wait, and idle time from earlier cannot be spent on it. "Below capacity" only means the line can eventually clear.

#### Misconception 2: "At 90% utilization we have a comfortable 10% margin"

> [!question] Predict  
> Your replica runs at 90%. Traffic rises by just 5%. Using $S = 2$ s, what happens to the mean wait?

> [!check]- Answer & Why  
> **Refute:** new utilization is $0.90 \times 1.05 = 0.945$. Mean wait goes from $2 \times 0.90/0.10 = 18$ s to $2 \times 0.945/0.055 \approx 34$ s. A 5% traffic rise nearly **doubles** the wait. A 12% rise would push utilization past 100%.
>
> **Repair:** the margin is not something waiting time shrinks by in proportion. Compare $\rho/(1-\rho)$: it is 1 at 50%, 4 at 80%, 9 at 90% and 19 at 95%.

---

### Contrasting Cases

All four cases run at **95% utilization** with a 2 s average service time. In the code, "even gap" means replacing the gap draw with `1 / arrival_rate`, and "fixed size" means replacing the service draw with `mean_service`.

| Arrivals | Request sizes | Mean wait | p99 wait |
| --- | --- | --- | --- |
| Even | Fixed | 0 s | 0 s |
| Random | Fixed | about 19 s | about 88 s |
| Even | Random | about 18 s | about 92 s |
| Random | Random | about 39 s | about 206 s |

High utilization **alone** does not create the line. Unevenness does, and it can come from arrival times or from request sizes. LLM traffic usually has both, since prompt and output lengths vary.

**Non-example: overload.** At 110% utilization, work arrives faster than it can ever be finished. The mean wait was about 709 s after 10,000 requests and about 8,850 s after 100,000. There is no settled value, because the line grows for as long as you run. Even perfectly regular traffic would queue here, and the formula above does not apply.

#### Worked Example, then Faded Example

The log earlier was the worked case: for each request, `start = max(arrival, previous finish)`, then `wait = start − arrival`, then `finish = start + 2`.

> [!question] Faded Example  
> Service time is 2 s. Arrivals are at 0, 0.5, 1, 9, 10 and 16 s.
>
> The first two are done for you: request 1 waits 0 and finishes at 2; request 2 starts at 2, waits 1.5 and finishes at 4.
>
> Find the other four waits, then the nearest-rank p50 and p99 of all six.

> [!check]- Answer & Why
>
| Request | Arrival | Start | Finish | Wait |
| --- | --- | --- | --- | --- |
| 3 | 1 | 4 | 6 | 3 |
| 4 | 9 | 9 | 11 | 0 |
| 5 | 10 | 11 | 13 | 1 |
| 6 | 16 | 16 | 18 | 0 |
>
> Sorted waits are 0, 0, 0, 1, 1.5, 3. p50 is at rank $\lceil 3 \rceil = 3$, so **0 s**. p99 is at rank $\lceil 5.94 \rceil = 6$, so **3 s**.
>
> Request 4 waits nothing because the server finished at 6 and sat idle. That idle time did not help request 5, which arrived 1 s after request 4 began.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a server that is idle 10% of the time can still have long waits.

> [!check]- Answer & Why  
> Arrivals and request sizes are uneven, so work sometimes piles up, while idle time from quiet periods cannot be stored for later. The pile clears only using spare capacity, which is small at 90%, so it drains slowly and the next clump often adds to it.
>
> A complete answer needs both **unevenness** (why a line forms) and **little spare capacity** (why it persists).

> [!question] 2. Discrimination  
> Classify each replica as *no queueing expected*, *uneven traffic near saturation*, or *overload*.
>
> - **X:** 95% busy, a scheduler sends identical-size jobs at exact regular intervals.
> - **Y:** 92% busy, user chat traffic, most waits short, some very long, backlog sometimes returns to zero.
> - **Z:** arrivals average 0.6 req/s, capacity is 0.5 req/s, waits rise all hour.

> [!check]- Answer & Why
>
> - **X: no queueing expected.** With one request at a time, each job finishes before the next arrives. Any size variation or timing jitter would change this.
> - **Y: uneven traffic near saturation.** The line does clear, but slowly, which produces the long tail.
> - **Z: overload.** $\rho = 0.6/0.5 = 1.2$. The line cannot clear while this traffic continues. Smoothing the arrivals would not fix it; you need less work or more capacity.

> [!question] 3. Novel transfer  
> A replica averages $S = 1.5$ s and receives 0.4 req/s at random. Use the one-server model.
>
> 1. What are $\rho$ and the mean wait?
> 2. A product launch raises traffic by 50%. What is the new mean wait?
> 3. What is the highest arrival rate that keeps mean wait at or below 3 s?
> 4. Is that enough to promise "p99 wait ≤ 3 s"?

> [!check]- Answer & Why
>
> 1. $\rho = 0.4 \times 1.5 = 0.6$. $W = 1.5 \times 0.6/0.4 = 2.25$ s.
> 2. $\lambda = 0.6$, so $\rho = 0.9$ and $W = 1.5 \times 0.9/0.1 = 13.5$ s. That is **6 times** the wait from 1.5 times the traffic.
> 3. Rearrange $W = S\rho/(1-\rho)$ into $\rho = W/(W+S) = 3/4.5 \approx 0.667$. Then $\lambda = \rho/S \approx 0.44$ req/s.
> 4. **No.** That limit concerns the mean. The p99 is far higher, so a percentile SLO needs the percentile measured or simulated, and allows much less traffic.

> [!question] 4. Spiral link: latency histograms  
> Here are wait histograms from the simulation (seed 1), as percentages of requests.
>
| Wait bucket | Run P | Run Q |
| --- | --- | --- |
| exactly 0 s | 50.0 | 5.0 |
| 0–5 s | 35.7 | 11.1 |
| 5–20 s | 14.0 | 26.6 |
| 20–60 s | 0.3 | 36.0 |
| over 60 s | 0.0 | 21.3 |
>
> Which run is at 95% utilization? What two hidden populations does the zero bucket reveal? Why is the median of Run P a poor health signal?

> [!check]- Answer & Why  
> **Q is at 95%**: its mass has moved into the long tail. The two populations are requests that **found the server free** (zero wait) and requests that **found it busy** (positive wait). The free share equals $1-\rho$: 50% in P and 5% in Q.
>
> P's median is 0 s even though about 14% of its requests waited more than 5 s. As with any long-tailed histogram, the middle hides what the slowest users experience.

---

### Retention Anchors

**Primitives**

- Utilization: $\rho = \lambda S = \lambda/\mu$, the fraction of time busy.
- Queue rule: `start = max(arrival, server_free_at)`.
- Mean wait in the simple model: $W = S\,\rho/(1-\rho)$.

**Causal edges**

- Uneven arrivals or sizes → clumps of work → a queue, even below capacity.
- Higher $\rho$ → less spare capacity → slower draining → backlogs stack.
- Near saturation → tail wait climbs steeply → TTFT suffers, and short measurements become unreliable.
- Running hardware fuller → more requests per machine, paid for in waiting time. Whether that trade is acceptable depends on the workflow: a person in a chat notices what an overnight batch job may not.

**Refuted**

- ✗ "Average load below capacity means no queue." Timing matters, and idle time cannot be saved.
- ✗ "90% busy leaves a comfortable 10% margin." At 90%, a 5% traffic rise nearly doubles the mean wait.
