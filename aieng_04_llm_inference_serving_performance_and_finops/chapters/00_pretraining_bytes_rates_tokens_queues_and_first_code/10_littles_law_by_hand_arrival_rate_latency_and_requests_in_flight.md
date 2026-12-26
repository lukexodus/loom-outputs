## Little's Law by Hand: Arrival Rate, Latency, and Requests in Flight

### Advance Organizer

**Where you are.** This is the last pre-training unit before you start reading real serving data. You will use three earlier ideas:

- **Requests on the wire:** clients send HTTP requests to replicas behind one address, and responses can stream back, time out, or fail with codes such as 429 or 503.
- **Loops and log files:** you can read a JSON Lines file one line at a time and turn each line into a dictionary.
- **Rearranging an equation:** given `a = b × c`, you can solve for `b` or `c`.

**The problem.** Your traffic dashboard says "20 requests per second". How many requests is your service handling *at the same moment*? This matters because each request occupies some of a server's memory (VRAM) for as long as it is there.

> [!question] Entry Prediction  
> A service receives 20 new requests every second. Each one stays for 6 seconds before its response is complete. At a typical moment, how many requests are inside the service?
>
> (a) 6 (b) 20 (c) 120 (d) about 3.3
>
> Commit to an answer and a one-line reason.

> [!check]- Answer & Why  
> **(c) 120.** During any 6-second stretch, 20 × 6 = 120 requests arrive. A request that arrived within the last 6 seconds is still inside, and an older one has left. Answering 20 counts only the newest second's arrivals and forgets that earlier ones haven't finished.

### Concrete-to-Abstract Model

#### The concrete case: a five-request log

A **gateway** is the front-door server that receives requests and passes them on to replicas. Suppose its log covers a 10-second window. The service is empty when the window starts and empty when it ends.

| Request | Arrived at second | Seconds it stayed |
| --- | --- | --- |
| A | 0 | 3 |
| B | 1 | 4 |
| C | 2 | 2 |
| D | 6 | 3 |
| E | 7 | 3 |

Notice that the arrivals are uneven: three close together, a gap, then two more.

#### The picture: one filled cell per request per second

Each ■ means "this request was inside during this second". Column 0 is the time from second 0 to second 1.

|  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Row total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | ■ | ■ | ■ |  |  |  |  |  |  |  | 3 |
| B |  | ■ | ■ | ■ | ■ |  |  |  |  |  | 4 |
| C |  |  | ■ | ■ |  |  |  |  |  |  | 2 |
| D |  |  |  |  |  |  | ■ | ■ | ■ |  | 3 |
| E |  |  |  |  |  |  |  | ■ | ■ | ■ | 3 |
| **Inside** | 1 | 2 | 3 | 2 | 1 | 0 | 1 | 2 | 2 | 1 | **15** |

#### Name the three quantities

- **Arrival rate**, written $\lambda$ (the Greek letter "lambda"), is how many requests arrive per second. Here it is $5 \div 10 = 0.5$ requests/s.
- **Time in system**, written $W$, is how long one request stays, from arriving until its response is complete. We use the average: $15 \div 5 = 3$ s. In this course "latency" in this unit's title means this whole stay.
- **Requests in flight**, also called **concurrency** and written $L$, is how many are inside at once. The bottom row changes every second, so we average it: $15 \div 10 = 1.5$ requests.

Now multiply the first two: $0.5 \times 3 = 1.5$. That is the third.

#### Why it must work: count the same cells two ways

There are 15 filled cells. Call each one a **request-second**: one request inside for one second. You can total them by rows or by columns, and both must give 15.

```mermaid
flowchart TD
    CELLS["15 filled cells<br/>(request-seconds)"]
    CELLS -->|"add by rows"| ROWS["5 requests × 3 s average stay"]
    CELLS -->|"add by columns"| COLS["10 s window × 1.5 average inside"]
    ROWS --> SAME["Same cells, so<br/>5 × 3 = 10 × 1.5"]
    COLS --> SAME
    SAME -->|"divide both sides by 10 s"| LAW["0.5 per s × 3 s = 1.5 inside"]
```

#### The invariant

Replace the numbers with letters. Let $N$ requests arrive in a window of $T$ seconds. Rows give $N \times W$ cells and columns give $T \times L$ cells:

$$
T \times L = N \times W
$$

Divide both sides by $T$, and note that $N \div T$ is $\lambda$:

$$
L = \lambda \times W
$$

This is **Little's Law** (proved in general by John Little in 1961). The units check out: (requests/s) × s = requests. Nothing in the counting asked *when* each request arrived.

Know any two terms and you can find the third:

| You want | Equation |
| --- | --- |
| Requests in flight | $L = \lambda \times W$ |
| Arrival rate | $\lambda = L \div W$ |
| Time in system | $W = L \div \lambda$ |

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: from traffic to replicas

**Given:** 20 requests/s arrive, and each stays 6 s on average. For this example, assume one replica can hold at most 32 requests in flight and the load splits evenly.

1. **Find the concurrency**, because the replica limit is stated in requests inside, not requests per second: $L = 20 \times 6 = 120$.
2. **Divide by the per-replica limit:** $120 \div 32 = 3.75$.
3. **Round up**, because you cannot run part of a replica: 4 replicas, holding up to 128.
4. **Check the margin:** 128 − 120 = 8 spare places. $L$ is an *average*, so real moments will go above 120. Four replicas is a floor, not a safe plan.

#### Worked example 2: check the law with your own loop

Save these five lines as `gateway.jsonl`:

```json
{"id": "A", "arrived_s": 0, "time_in_system_s": 3}
{"id": "B", "arrived_s": 1, "time_in_system_s": 4}
{"id": "C", "arrived_s": 2, "time_in_system_s": 2}
{"id": "D", "arrived_s": 6, "time_in_system_s": 3}
{"id": "E", "arrived_s": 7, "time_in_system_s": 3}
```

Save this as `little.py` in the same folder and run it with `python little.py`:

```python
import json

WINDOW_S = 10   # the log covers 10 seconds

requests = []
with open("gateway.jsonl") as f:
    for line in f:
        requests.append(json.loads(line))

# Route 1: the law
total_time = 0
for r in requests:
    total_time = total_time + r["time_in_system_s"]

arrival_rate = len(requests) / WINDOW_S    # λ
mean_time = total_time / len(requests)     # W
predicted_L = arrival_rate * mean_time     # λ × W

# Route 2: count who is inside, second by second
cells = 0
for second in range(WINDOW_S):             # 0, 1, ... 9
    for r in requests:
        start = r["arrived_s"]
        end = start + r["time_in_system_s"]
        if start <= second < end:          # inside during this second
            cells = cells + 1

counted_L = cells / WINDOW_S
print(arrival_rate, mean_time, predicted_L, counted_L)
```

It prints `0.5 3.0 1.5 1.5`. Route 1 never looks at arrival times beyond counting the requests. Route 2 rebuilds your table column by column. (Checking once per second works here because every time in the log is a whole number.)

#### Faded step 1: all five arrive at once

> [!question] Your turn  
> Keep every stay the same (3, 4, 2, 3, 3 seconds), but make all five requests arrive at second 0. The window is still 10 s.
>
> 1. Fill in the number inside for seconds 0, 1, 2, 3, and 4.
> 2. Find the average $L$ and the highest count (the **peak**).
> 3. Does $L = \lambda \times W$ still hold?

> [!check]- Answer & Why
>
> 1. Counts are **5, 5, 4, 1, 0**, then 0 for the rest. C leaves after 2 s; A, D, and E after 3 s; B after 4 s.
> 2. Average $L = (5 + 5 + 4 + 1) \div 10 = 1.5$. Peak = **5**.
> 3. **Yes.** $\lambda$ is still 0.5 requests/s and $W$ is still 3 s, so $\lambda \times W = 1.5$.
>
> **Why:** moving a row left or right changes which columns its cells land in, but not how many cells it has. The total stays 15. Clumping changed the peak from 3 to 5 and left the average alone. To confirm it, set every `arrived_s` to 0 and rerun your script.

#### Faded step 2: solve for the unknowns

> [!question] Your turn  
> Over a long, steady stretch, 300 requests arrive every 60 seconds, and there are 40 in flight on average. Find $\lambda$, then $W$.

> [!check]- Answer & Why  
> $\lambda = 300 \div 60 = 5$ requests/s. Then $W = L \div \lambda = 40 \div 5 = 8$ s.
>
> **Why:** convert the raw count into a per-second rate first, so the units match. You found the average stay without timing any individual request.

#### Misconception repair

**"Requests per second and requests in flight are the same number."** They are different quantities: one is a rate of arrivals, the other a count of what is present. The stay time connects them. At the same 20 requests/s:

| Average stay $W$ | Requests in flight $L$ |
| --- | --- |
| 0.5 s | 10 |
| 1 s | 20 |
| 6 s | 120 |

The two numbers match only when $W$ happens to be exactly 1 s. If responses slow down while traffic stays flat, concurrency still rises.

**"Little's Law only works for evenly spaced arrivals."** Your five-request log was uneven, and the all-at-once version was as uneven as it gets. Both gave 1.5. The law needs averages, not a regular rhythm.

One caution: your experiment held each stay fixed. On a real server, a burst can make requests stay longer. $W$ then goes up, $L$ goes up with it, and the law holds for the new values.

#### Where the law stops

- **Arrivals must not outrun departures over the long run.** If they do, the number inside keeps growing and there is no settled average to compute.
- **Use one boundary for all three terms.** If $L$ counts requests in one replica, then $\lambda$ and $W$ must describe that replica too.
- **Use the same requests for all three terms.** If you leave rejected (429) requests out of $W$, leave them out of $\lambda$ and $L$ as well.
- **Watch the window edges.** The exact match above relied on starting and ending empty. With ongoing traffic, some requests cross the edges, so choose a window much longer than $W$ to keep that error small.
- **It gives averages, not peaks.** Capacity plans need extra room above $L$.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Our traffic is bursty, so $L = \lambda \times W$ can't apply to us." Reply in two or three sentences using the filled-cell picture.

> [!check]- Answer & Why  
> Each request adds as many cells as the seconds it stays, whenever it arrives. Adding those cells by rows gives $N \times W$, and by columns gives $T \times L$, so $L = \lambda \times W$. Burstiness rearranges cells across columns and can raise the peak, but it does not break the equality of the two totals.
>
> **Why this matters:** you can trust the law for average load, and you still need separate headroom for bursts.

> [!question] 2. Apply it to a new case  
> A gateway receives 90,000 requests in 30 minutes, with 400 in flight on average.
>
> 1. What is the average time in system?
> 2. The next day, arrivals are unchanged but the average stay is 12 s. Assume each replica holds at most 100 requests. A manager says, "Traffic is flat, so our 4 replicas are still enough." Are they?

> [!check]- Answer & Why
>
> 1. $\lambda = 90{,}000 \div 1{,}800 = 50$ requests/s, so $W = 400 \div 50 = 8$ s.
> 2. **No.** $L = 50 \times 12 = 600$, which needs at least 6 replicas. Four hold only 400.
>
> **Why:** concurrency depends on both arrival rate and stay time. A 50% longer stay creates 50% more requests in flight with no new traffic. And 4 replicas had no spare room even on the first day.

> [!question] 3. Find the boundary  
> A service can finish at most 8 requests per second. Requests arrive at a steady 10 per second. What is $L$?

> [!check]- Answer & Why  
> There is **no steady value**. About 2 more requests pile up every second, so after one minute roughly 120 extra requests are inside, and the number keeps rising. Eventually clients hit timeouts, or the service starts refusing work with 429 or 503.
>
> **Why:** the law relates settled averages. Here arrivals outrun departures, so $L$ and $W$ keep growing.

### Retention Anchors

**Core primitives**

- **Arrival rate** $\lambda$: requests arriving per second.
- **Time in system** $W$: average seconds one request stays.
- **Requests in flight** $L$: average number inside at once.
- **Little's Law:** $L = \lambda \times W$.

**Causal edges**

- More arrivals per second, same stay → more in flight.
- Longer stays, same arrivals → more in flight.
- Bunched arrivals, same stays → higher peak, same average.

**Boundary conditions**

- Stable system, one boundary, one set of requests.
- Averages only; plan extra room for peaks.

**One-line memory hook:** *rows and columns count the same cells.*

Next, you will open up $W$ and look at what happens during a single request's stay.
