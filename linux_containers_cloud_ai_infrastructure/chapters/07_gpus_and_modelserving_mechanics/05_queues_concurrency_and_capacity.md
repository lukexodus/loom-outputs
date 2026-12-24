## Queues, Concurrency, and Capacity

### Advance Organizer

**Where you are.** You can tell whether a model fits on a GPU and how batching changes speed. This unit answers the next question: **how many copies of the service do you need, and what happens when too much traffic arrives?**

**Prerequisite refreshers**

- **Fitting a model in GPU memory (ch07.it03):** weights, KV cache and headroom must all fit, so one replica (one running copy of the service) can hold only a limited number of requests at once.
- **Batching (ch07.it04):** continuous batching lets a replica work on several requests together, and a larger batch can raise total throughput while slowing each request's tokens.
- **Timeouts and retries (ch00.it13):** a caller that gives up waiting cannot tell whether the work happened, and retrying adds more requests.
- **Rearranging an equation:** from $a = b \times c$ you get $c = a / b$.

**Words used throughout**

| Word | Plain meaning | Unit |
| --- | --- | --- |
| Arrival rate, $\lambda$ ("lambda") | How often new requests show up | requests/s |
| Time in system, $W$ | Arrival to finished response, **including waiting** | s |
| Concurrency, $L$ | Requests inside at the same moment ("in flight") | requests |
| Slot | Room for one request being worked on | count |
| Service time | Time a request occupies a slot | s |
| Capacity | Most requests the slots can finish per second: slots ÷ service time | requests/s |
| Queue | The line of requests waiting for a slot | requests |
| Utilization | Arrival rate ÷ capacity | % |

---

> [!question] Entry Prediction  
> One replica has 16 slots. Each request needs a slot for 4 s on average, so capacity is $16 / 4 = 4$ requests/s. At 2 requests/s, the average response takes 4.0 s. Requests arrive unevenly, as real users do.
>
> Write down your answers:
>
> 1. Traffic rises to 3.8 requests/s. Is the average response about 4 s, about 7.6 s, or something else?
> 2. Traffic stays at 5 requests/s. What value does the response time settle at?
> 3. Would a waiting line that holds 10,000 requests prevent failures?

> [!check]- Answer & Why
>
> 1. **About 8 s** in the simulation below. It was only about 4.2 s at 3.0 requests/s. The rise is flat at first and then steep, so scaling in proportion to traffic gives the wrong picture.
> 2. **It never settles.** One extra request per second piles up for as long as the overload lasts.
> 3. **No.** It turns quick refusals into slow timeouts, and the server can end up working only on requests nobody is waiting for.

---

### Concrete-to-Abstract Model

#### Step 1: count by hand

One new request arrives every second. Each stays inside for 4 seconds. A `■` means "inside during that second".

```text
second   0  1  2  3  4  5  6  7  8
A        ■  ■  ■  ■
B           ■  ■  ■  ■
C              ■  ■  ■  ■
D                 ■  ■  ■  ■
E                    ■  ■  ■  ■
F                       ■  ■  ■  ■
G                          ■  ■  ■
H                             ■  ■
I                                ■
inside   1  2  3  4  4  4  4  4  4
```

After a short warm-up, **4 requests are always inside**: 1 arrival/s × 4 s = 4.

#### Step 2: why this works for uneven traffic too

Watch for a long time $T$.

1. About $\lambda T$ requests arrive.
2. Each contributes $W$ seconds of "being inside", on average.
3. The total presence is therefore $\lambda T \times W$ request-seconds.
4. The average number inside is total presence divided by time watched: $\lambda T W / T$.

That gives **Little's law**:

$$
L = \lambda \times W
$$

The units check out: $(\text{requests}/\text{s}) \times \text{s} = \text{requests}$.

It can be rearranged as $W = L / \lambda$ or $\lambda = L / W$. It applies to any boundary you draw (the whole service, only the queue, or only the slots), provided all three numbers refer to **that same boundary**.

#### Step 3: the structure of one replica

```mermaid
flowchart LR
  A["Arrivals<br/>lambda requests/s"] --> G{"Is the number inside<br/>below the limit?"}
  G -- "no" --> R["Refuse at once<br/>429 or 503"]
  G -- "yes" --> Q
  subgraph S["Little's law boundary: L inside, W seconds each"]
    Q["Queue<br/>waiting for a slot"] --> B["16 slots<br/>4 s average per request"]
  end
  B --> D["Responses<br/>at most 4 per second"]
```

The diamond is an **admission limit**: the largest number of requests you allow inside at once. Refusing the excess is called **load shedding**.

#### Step 4: run it

This script imitates the replica. Gaps between arrivals and service times are random, with the averages you choose. The slot model is a simplification: in real continuous batching, service time also changes with batch size and token counts.

Save it as `queue_sim.py` and run `python3 queue_sim.py`.

```python
import heapq, random

def simulate(rate, slots=16, service=4.0, limit=None, n=500_000):
    random.seed(1)                 # same "random" traffic on every run
    free_at = [0.0] * slots        # when each slot next frees up
    inside = []                    # finish times of requests still inside
    clock = total_time = seen = 0.0
    done = 0
    for _ in range(n):
        clock += random.expovariate(rate)        # next arrival, unevenly spaced
        while inside and inside[0] <= clock:     # remove finished requests
            heapq.heappop(inside)
        seen += len(inside)                      # count what a newcomer finds
        if limit is not None and len(inside) >= limit:
            continue                             # refused: never enters
        start = max(clock, free_at[0])           # earliest free slot
        finish = start + random.expovariate(1 / service)
        heapq.heapreplace(free_at, finish)       # heap keeps smallest first
        heapq.heappush(inside, finish)
        total_time += finish - clock
        done += 1
    L = seen / n                   # average number inside
    lam = done / clock             # admitted requests per second
    W = total_time / done          # average seconds inside
    refused = 1 - done / n
    print(f"rate={rate:<5} limit={str(limit):5} L={L:8.1f} lam*W={lam*W:8.1f} "
          f"W={W:7.1f}s refused={refused:.0%}")

for r in (2.0, 3.0, 3.6, 3.8, 3.96):
    simulate(r)
simulate(5.0)                      # overload, unlimited line
simulate(5.0, limit=24)            # overload, 16 slots + 8 waiting
```

`heapq` keeps a list arranged so that the smallest value is always first.

Output:

```text
rate=2.0   limit=None  L=     8.0 lam*W=     8.0 W=    4.0s refused=0%
rate=3.0   limit=None  L=    12.6 lam*W=    12.6 W=    4.2s refused=0%
rate=3.6   limit=None  L=    19.7 lam*W=    19.7 W=    5.5s refused=0%
rate=3.8   limit=None  L=    31.6 lam*W=    31.6 W=    8.3s refused=0%
rate=3.96  limit=None  L=   116.5 lam*W=   116.4 W=   29.4s refused=0%
rate=5.0   limit=None  L= 50103.7 lam*W= 62702.8 W=12545.0s refused=0%
rate=5.0   limit=24    L=    20.7 lam*W=    20.7 W=    5.3s refused=21%
```

Read it in three parts:

- **Rows 1–5:** `L` is counted directly and matches `lam*W`. Little's law holds.
- **Row 6:** they disagree, and the values would keep growing if the run were longer. The system is **not stable**, so there is no long-run average.
- **Row 7:** the limit makes it stable again, and the law holds for the **admitted** requests.

**Invariant:** in a **stable** system (the backlog does not keep growing), long-run $L = \lambda W$.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: how many replicas?

**Given**

- Peak arrivals: 10 requests/s in total, spread evenly across replicas.
- Time to first token: 0.5 s. Output: 201 tokens. Time per output token: 0.020 s.
- One replica fits and serves 16 requests at once at that speed.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Time in system | $W = 0.5 + 200 \times 0.020 = 4.5$ s | The first token is covered by the 0.5 s, leaving 200 |
| 2. Total concurrency | $L = 10 \times 4.5 = 45$ | Little's law |
| 3. Target per replica | $16 \times 0.75 = 12$ | Keep spare slots for bursts |
| 4. Replicas | $45 / 12 = 3.75$, so **4** | Round **up** |
| 5. Check utilization | $45 / (4 \times 16) = 70\%$ | Within the target |

**Stress the answer.** If one replica is lost, 48 slots remain and $45/48 = 94\%$ are busy. The service is still below capacity, but it is in the steep region where waiting grows fast. Whether to pay for a fifth replica depends on your SLO.

**Two cautions**

- Use a $W$ measured **at the batch size you plan to run**. A $W$ measured with one request at a time would be too optimistic.
- The 75% target is a design choice for this example, not a constant of nature. The next section shows why the right value depends on the number of slots.

#### Misconception 1: "Latency rises gently and in proportion to load"

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" role="img" style="max-width:600px;width:100%;font-family:sans-serif">  
<title>Latency versus utilization (svg_diagram)</title>  
<line x1="60" y1="260" x2="560" y2="260" stroke="currentColor" />  
<line x1="60" y1="260" x2="60" y2="20" stroke="currentColor" />  
<g fill="currentColor" font-size="11">  
<text x="52" y="264" text-anchor="end">0×</text>  
<text x="52" y="240" text-anchor="end">1×</text>  
<text x="52" y="144" text-anchor="end">5×</text>  
<text x="52" y="24" text-anchor="end">10×</text>  
<text x="60" y="276" text-anchor="middle">0%</text>  
<text x="310" y="276" text-anchor="middle">50%</text>  
<text x="435" y="276" text-anchor="middle">75%</text>  
<text x="510" y="276" text-anchor="middle">90%</text>  
<text x="560" y="276" text-anchor="middle">100%</text>  
<text x="310" y="298" text-anchor="middle">Utilization (arrival rate ÷ capacity)</text>  
<text x="70" y="16">Time in system ÷ service time (svg_diagram)</text>  
<text x="80" y="50" fill="`#e8590c`">orange: 1 slot</text>  
<text x="80" y="68" fill="`#1c7ed6`">blue: 16 slots</text>  
<text x="80" y="86" fill="`#868e96`">dashed: "gentle, proportional" guess</text>  
</g>  
<polyline fill="none" stroke="`#868e96`" stroke-width="2" stroke-dasharray="6 5" points="60,236 560,212" />  
<polyline fill="none" stroke="`#e8590c`" stroke-width="2.5" points="60,236 185,228 310,212 360,200 410,180 435,164 460,140 485,100 510,20" />  
<polyline fill="none" stroke="`#1c7ed6`" stroke-width="2.5" points="60,236 310,236 410,235 460,234 485,232 510,227 522,222 535,213 547,183 555,93" />  
</svg>

The curves are standard queueing results for random arrivals and widely varying service times. The simulation agrees closely.

**Why the curve bends**

1. Arrivals come in bunches, so a temporary line forms even below capacity.
2. The line drains using **spare capacity**: capacity minus arrival rate.
3. At 3.0 requests/s, the spare is 1.0 per second, so bunches clear quickly.
4. At 3.96 requests/s, the spare is 0.04 per second. A bunch takes a very long time to clear, and the next one arrives first.

**More slots** keep the curve flat for longer, but the eventual rise is sharper. A replica can look healthy at 85% and be in trouble at 97%.

**Boundary condition:** if requests were perfectly evenly spaced and each took exactly 4 s, there would be no waiting at any rate up to 4 requests/s. Variation creates the curve. The exact shape depends on how much your traffic and service times vary.

#### Worked Example 2: arrivals exceed capacity

Capacity is 4 requests/s. Arrivals jump to 5 requests/s. Callers time out after 30 s. At the start, all slots are busy and nobody is waiting. Treat completions as a steady 4/s.

**Saturation and queue growth:** saturation means demand is at or beyond what the resource can do. Above capacity, the backlog (number waiting) grows at

$$
\text{growth} = \text{arrival rate} - \text{capacity} = 5 - 4 = 1 \text{ request/s}
$$

| Newcomer arrives after | Waiting ahead | Queue wait (ahead ÷ 4) | Response time (wait + 4 s) | Result |
| --- | --- | --- | --- | --- |
| 10 s | 10 | 2.5 s | 6.5 s | Success |
| 60 s | 60 | 15 s | 19 s | Success, slow |
| 104 s | 104 | 26 s | 30 s | At the edge |
| 120 s | 120 | 30 s | 34 s | **Timed out** |
| 600 s | 600 | 150 s | 154 s | **Timed out** |

After about 104 s, every newcomer will time out. If the server does not notice that callers have left, it runs at 100% busy while producing **nothing anyone receives**.

#### Misconception 2: "A longer queue prevents failures"

A queue absorbs a **short burst**, because spare capacity later drains it. It cannot absorb **sustained** overload, because there is no spare capacity. A longer queue only delays the failure and makes it worse:

- Callers wait the full timeout before learning anything.
- Slots are spent on abandoned requests.
- Timed-out callers **retry**, which raises the arrival rate further.

**Repair: limit admission using a waiting budget.** Suppose newcomers should typically wait no more than 2 s.

| Step | Calculation |
| --- | --- |
| Waiting places | $2 \text{ s} \times 4 \text{ requests/s} = 8$ |
| Admission limit | $16 \text{ slots} + 8 = 24$ |
| Response time when full | $W = L/\lambda = 24 / 4 = 6$ s |
| Share refused at 5/s | about $(5-4)/5 = 20\%$ |

The simulation gave 5.3 s and 21%. It is not always completely full, because arrivals are random. The 2 s is a typical value, not a guarantee for every request.

**How to refuse well**

- Refuse **before** starting any work, and do it quickly.
- Return a clear status: commonly **503** when the service is overloaded, or **429** when one caller is sending too much.
- Optionally send a `Retry-After` header, which tells the caller how long to wait.
- Callers should retry with backoff and jitter, and only a limited number of times.

An early refusal says "this did not run". A timeout leaves the caller not knowing.

#### Faded Practice

> [!question] Your turn: size it, then protect it  
> One replica has **30 slots**, and a request takes **5 s**. Normal peak traffic is **20 requests/s**. Target at most 75% of slots in use.
>
> - Step 1 (done for you): $L = 20 \times 5 = 100$ requests in flight.
> - Step 2: target concurrency per replica = ____
> - Step 3: number of replicas = ____
> - Step 4: total capacity with that many replicas = ____ requests/s
>
> A surge then holds at **36 requests/s**. Queue wait should be about 1.5 s at most.
>
> - Step 5: admission limit **per replica** = ____
> - Step 6: approximate share refused = ____
> - Step 7: time in system when full = ____

> [!check]- Answer & Why
>
> - **Step 2:** $30 \times 0.75 = 22.5$.
> - **Step 3:** $100 / 22.5 = 4.44$, so **5**. Rounding down would break the target.
> - **Step 4:** $5 \times 30 / 5 = 30$ requests/s.
> - **Step 5:** each replica finishes $30/5 = 6$ requests/s. Waiting places are $1.5 \times 6 = 9$, so the limit is $30 + 9 = 39$.
> - **Step 6:** $(36 - 30)/36 \approx 17\%$.
> - **Step 7:** $39 / 6 = 6.5$ s, which is 5 s of service plus 1.5 s of waiting.
>
> **Why the two calculations differ:** replica sizing plans for comfortable normal operation (75%). The admission limit decides what happens when that plan is exceeded.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the incident  
> A team saw occasional 503 errors. They raised the waiting-line limit from 50 to 5,000. Errors vanished for a few minutes. Then callers began timing out, successful responses fell to almost zero, and the service stayed 100% busy. Explain the causal chain, and say what you would change.

> [!check]- Answer & Why
>
> 1. The 503s showed that arrivals were sometimes above capacity.
> 2. Raising the limit did not raise capacity. It only allowed more requests to wait.
> 3. Under sustained overload, the backlog grew at arrival rate minus capacity.
> 4. Queue wait eventually exceeded the callers' timeout.
> 5. The server then spent its slots on abandoned requests, and retries added more arrivals.
>
> **Change:** set the waiting limit from the waiting budget (budget × capacity), so it is far smaller than 5,000. Refuse the excess quickly, bound retries, and drop requests whose caller has already given up. Then add capacity if the demand is real and lasting.

> [!question] 2. New situation: a slow dependency  
> A document-preview service (no GPU) runs **4 Pods**. Each handles **4 requests at once**. Traffic is a steady **50 requests/s**, and a request normally takes **0.2 s** with no waiting. A storage system it depends on slows down, so each request now takes **0.8 s**. Callers time out after **5 s**.
>
> 1. What were capacity and $L$ before the slowdown?
> 2. What happens during it, and how soon do new requests start timing out without a limit?
> 3. With a waiting budget of 0.4 s, what is the admission limit per Pod, and what share is refused?
> 4. Can you apply $L = \lambda W$ to the unlimited case during the slowdown?

> [!check]- Answer & Why
>
> 1. There are 16 slots. Capacity is $16/0.2 = 80$ requests/s, and $L = 50 \times 0.2 = 10$. Utilization is 62.5%.
> 2. Capacity falls to $16/0.8 = 20$ requests/s, so the backlog grows by 30 per second. After $t$ seconds, the wait is $30t/20 = 1.5t$. A timeout occurs when $1.5t + 0.8 > 5$, so **after about 2.8 s**.
> 3. Waiting places are $0.4 \times 20 = 8$ in total, or 2 per Pod. The limit is $4 + 2 = 6$ per Pod. Refused share is $(50-20)/50 = 60\%$. Time in system when full is $24/20 = 1.2$ s.
> 4. **No.** The backlog keeps growing, so there is no stable long-run average. With the limit in place, you can apply it to the admitted requests.
>
> **The transfer lesson:** traffic never changed. Capacity fell because service time rose. Overload can come from either side of the comparison. Refusing 60% is painful, but it lets the other 40% succeed instead of nearly all of them timing out.

---

### Retention Anchors

**Core primitives**

- **Little's law:** $L = \lambda W$. Concurrency equals arrival rate times time in system.
- **Capacity:** slots ÷ service time.
- **Backlog growth under overload:** arrival rate − capacity.
- **Admission limit:** slots + waiting places, where waiting places ≈ waiting budget × capacity.
- **Replicas:** $\lceil L \div \text{target concurrency per replica} \rceil$, where $\lceil \cdot \rceil$ means round up.

**Causal edges**

- Uneven arrivals → temporary lines → less spare capacity means slower draining → latency climbs steeply near capacity.
- Arrivals above capacity → growing backlog → timeouts → retries → even more arrivals.
- Admission limit → bounded line → bounded wait → admitted requests still succeed.
- Slower service → lower capacity → possible overload with no change in traffic.

**Boundary conditions**

- Little's law uses **long-run averages of a stable system**, with one consistent boundary.
- It says nothing about percentiles such as p99, or about any single request.
- It does **not** predict how $W$ will change at a new load. You must measure or model that.
- The curve's exact shape depends on slot count and on how much arrivals and service times vary.
- A queue helps with short bursts, not with sustained overload.

**Next:** ch07.it06, GPUs in Containers and Kubernetes.
