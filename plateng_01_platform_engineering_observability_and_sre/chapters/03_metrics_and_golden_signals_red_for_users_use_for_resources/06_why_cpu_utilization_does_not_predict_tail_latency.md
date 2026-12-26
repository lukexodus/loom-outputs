## Why CPU Utilization Does Not Predict Tail Latency

### Advance Organizer

You already have two ways of looking at a service:

- **RED** describes what users experience: request **R**ate, **E**rrors and **D**uration.
- **USE** checks each resource: **U**tilization (how busy), **S**aturation (work waiting) and **E**rrors.

This unit connects them. It explains how Duration can get much worse while the CPU looks completely relaxed, and gives you the arithmetic to predict it.

Three terms first:

- A **core** is one processor unit that can compute one thing at a time.
- A **database connection** is an open line to the database. A request needs one to run a query.
- A **connection pool** is a fixed set of these lines that requests borrow and return. If all are lent out, the next request waits.

> [!question] Entry Prediction  
> One service instance has 4 cores and a pool of 10 connections. It receives 100 requests per second. Each request holds a connection for 50 ms, returns it, then does 5 ms of CPU work. Average CPU utilization is 12.5%.
>
> For 4 seconds, the database slows down and each query takes 200 ms. Over that whole minute, what happens?
>
> - **A.** CPU rises sharply, and p99 rises with it.
> - **B.** CPU barely changes, and p99 rises a little, to about 200 ms.
> - **C.** CPU barely changes, and p99 rises to nearly 2 seconds.
> - **D.** Nothing visible, because 87.5% of the CPU is spare.

> [!check]- Answer & Why  
> **C.** The minute's average CPU is still 12.5%, and p99 is about 1.9 s. The extra 150 ms of query time is only a small part of the damage. Most of it is time spent **waiting for a connection**, and a waiting request uses no CPU. You will compute both numbers below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, the failure as an event log

These are simplified, illustrative canonical request events. `t` is when the request arrived, measured from the start of the slowdown. No request times out in this first version.

```text
t=0.0s  request_id=r001  pool_wait_ms=0     db_ms=200  total_ms=205   status=ok
t=1.0s  request_id=r101  pool_wait_ms=1000  db_ms=200  total_ms=1205  status=ok
t=2.0s  request_id=r201  pool_wait_ms=2000  db_ms=50   total_ms=2055  status=ok
t=4.0s  request_id=r401  pool_wait_ms=1000  db_ms=50   total_ms=1055  status=ok
t=6.0s  request_id=r601  pool_wait_ms=0     db_ms=50   total_ms=55    status=ok
```

Look at `r201`. Its query was fast (50 ms) because the database had recovered by the time it got a connection. It was still slow, because it spent 2 seconds in line.

That time in line is **queueing delay**: the time between being ready to use a resource and actually getting it.

$$
\text{time in system} = \text{queueing delay} + \text{time being served}
$$

Here, "time in system" means everything from arrival to departure.

#### Step 2: Representational, count a short timeline

To find how many requests pile up, start with a tiny case you can count by hand. Five requests pass through some system during a 10-second window. A ■ means the request is **in flight** (arrived, not yet finished) during that second.

| Request | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Time in system |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | ■ | ■ |  |  |  |  |  |  |  |  | 2 s |
| B |  | ■ | ■ | ■ |  |  |  |  |  |  | 3 s |
| C |  |  |  | ■ | ■ | ■ | ■ |  |  |  | 4 s |
| D |  |  |  |  |  | ■ |  |  |  |  | 1 s |
| E |  |  |  |  |  |  |  | ■ | ■ |  | 2 s |
| **In flight** | 1 | 2 | 1 | 2 | 1 | 2 | 1 | 1 | 1 | 0 | **12 total** |

You can count the ■ marks two ways. Adding **down the columns** and adding **across the rows** must both give 12.

- Average number in flight: $12 / 10 = 1.2$ requests
- Arrival rate: $5 / 10 = 0.5$ requests per second
- Average time in system: $12 / 5 = 2.4$ seconds

Now multiply the last two: $0.5 \times 2.4 = 1.2$. That equals the average number in flight.

#### Step 3: Abstract, Little's law

This is not a coincidence. Let $N$ be the number of requests, $T$ the window length, and $S$ the total number of request-seconds (the ■ count).

$$
\frac{S}{T} = \frac{N}{T} \times \frac{S}{N}
$$

$$
L = \lambda \times W
$$

- $L$ is the average in-flight work.
- $\lambda$ (the Greek letter "lambda") is the arrival rate.
- $W$ is the average time in system.

This is **Little's law**. It holds for averages when you use the same boundary and window for all three, and work is not steadily piling up. Requests cut off at the window edges make it approximate, and the error shrinks as the window gets long compared with one request.

You may draw the boundary anywhere. Draw it around the connection pool alone, and $W$ is the time each connection is held:

| Pool condition | Connections needed: $\lambda \times W$ | Available | Result |
| --- | --- | --- | --- |
| Healthy | $100 \times 0.05 = 5$ | 10 | Half are free |
| Slow database | $100 \times 0.2 = 20$ | 10 | Pool exhausted, line grows |

In the second row, the pool can finish only $10 / 0.2 = 50$ requests per second while 100 arrive. The line grows without settling, so 20 is the demand, not a number you would ever see on the pool.

### First-Principles Mechanism & Misconceptions

#### Why CPU stays low

CPU utilization is built from **finished computing** only:

$$
U_{\text{CPU}} = \frac{\text{requests computed per second} \times \text{CPU seconds per request}}{\text{number of cores}}
$$

Nothing in this formula counts waiting. During the slowdown only 50 requests per second get through the pool, so $U_{\text{CPU}} = (50 \times 0.005) / 4 = 6.25\%$. CPU **falls** while users suffer more.

```mermaid
flowchart LR
    A["Database query slows"] --> B["Connections held longer"]
    B --> C["All 10 connections lent out"]
    C --> D["New requests wait in line"]
    D --> E["p99 latency rises"]
    B --> F["Fewer requests get through per second"]
    F --> G["CPU busy fraction falls"]
    E -.->|"if callers time out"| H["Callers retry"]
    H -.-> D
```

#### Worked Example: predict the p99 spike

**Assumptions:** requests arrive evenly, are served first come, first served, never time out, and are never retried. The pool's finishing rate changes instantly when the database slows or recovers.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the finishing rate during the stall | $10 / 0.2 = 50$ per s | The pool limits how fast work leaves |
| 2. Find the line after 4 s | $(100 - 50) \times 4 = 200$ waiting | Arrivals minus departures accumulates |
| 3. Find the drain time after recovery | $200 / (200 - 100) = 2$ s | New arrivals keep coming while the backlog clears |
| 4. Count affected requests | $100 \times (4 + 2) = 600$ of 6000 | Anyone arriving while a line exists can be delayed |
| 5. Locate p99 | 1% of 6000 is 60, and 600 are affected | The slowest 60 must come from the delayed group |

Now find how long they waited. The request arriving at 2 s is about number 200. The pool finishes its 200th request at second 4, so that request waited about 2 s.

| Arrival time (s) | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wait (s) | 0 | 1 | **2** | 1.5 | 1 | 0.5 | 0 |

Waits exceed 1.8 s for arrivals between 1.8 s and 2.4 s. That is $0.6 \times 100 = 60$ requests, exactly the slowest 1%. So the p99 **wait** is about 1.8 s. Adding query and CPU time gives a p99 **response time** of about 1.9 s.

| Measure for that minute | Healthy minute | Minute with the stall |
| --- | --- | --- |
| Average CPU | 12.5% | 12.5% |
| p50 latency | 55 ms | 55 ms |
| p99 latency | 55 ms | about 1.9 s |
| Errors | 0 | 0 |

CPU matches exactly because the same 6000 requests each did the same 5 ms of computing. They only did it at different times.

#### Faded Example: your turn

A different instance has 2 cores and 8 connections. It receives 40 requests per second. Each holds a connection for 100 ms, then uses 10 ms of CPU. For 5 seconds, the hold time becomes 400 ms. The same assumptions apply.

**Given:** healthy demand is $40 \times 0.1 = 4$ connections, and healthy CPU is $(40 \times 0.01) / 2 = 20\%$.

> [!question] Faded Step 1  
> During the stall, what is the finishing rate, and how long is the line after 5 s?

> [!check]- Answer & Why  
> The rate is $8 / 0.4 = 20$ per second. The line is $(40 - 20) \times 5 = 100$ requests. Demand is $40 \times 0.4 = 16$ connections but only 8 exist, so the shortfall accumulates.

> [!question] Faded Step 2  
> How long does the line take to drain, and is this minute's p99 a delayed request?

> [!check]- Answer & Why  
> After recovery the pool finishes $8 / 0.1 = 80$ per second, while 40 still arrive. Draining takes $100 / (80 - 40) = 2.5$ s. Delayed arrivals number $40 \times 7.5 = 300$ out of 2400, or 12.5%. That is far more than 1%, so p99 is a delayed request.

> [!question] Faded Step 3  
> What is the longest wait, and what is CPU utilization **during** the stall?

> [!check]- Answer & Why  
> The 100th request finishes being served as the stall ends at second 5. It arrived at $100 / 40 = 2.5$ s, so it waited about 2.5 s. CPU is $(20 \times 0.01) / 2 = 10\%$, half its healthy value, because half as many requests reach the computing step.

#### Hidden bottleneck resource

The **bottleneck** is the resource that limits how much work gets through. It is a **hidden bottleneck resource** when your telemetry does not measure it, so your USE check never looks at it.

Examples include connection pools, a fixed set of worker threads (workers inside a program that each handle one task at a time), locks (only one request may proceed), and caps on simultaneous calls to a dependency.

To expose a pool, record the wait separately from the query. This sketch assumes a generic `pool` object:

```python
start = time.monotonic()
try:
    conn = pool.acquire(timeout=5.0)   # waits here if every connection is lent out
finally:
    # recorded even when acquiring fails
    event["pool_wait_ms"] = (time.monotonic() - start) * 1000

try:
    start = time.monotonic()
    rows = conn.query(sql)
finally:
    event["db_ms"] = (time.monotonic() - start) * 1000
    pool.release(conn)                 # always give the connection back
```

Then add USE measures for the pool: connections in use (gauge), requests waiting (gauge) and acquire timeouts (counter). A gauge read only now and then can miss a 6-second episode. The per-request `pool_wait_ms` field still records it, provided you keep the slow events when sampling successes.

#### Misconception 1: "CPU utilization predicts tail latency"

> [!question] Predict  
> A system adds more instances whenever CPU exceeds 70%. Does it react to the slow database in the first example?

> [!check]- Answer & Why  
> **Refute:** No. CPU drops from 12.5% to 6.25% during the stall, so the 70% rule never fires.
>
> **Repair:** CPU utilization is evidence about the CPU. To detect user pain, watch request duration directly. To explain it, apply USE to every resource a request can wait for.

#### Misconception 2: "Low CPU means plenty of spare capacity"

> [!question] Predict  
> CPU is at 12.5%. Can this instance handle 8 times the traffic, or 800 requests per second?

> [!check]- Answer & Why  
> **Refute:** No. The cores could compute $4 / 0.005 = 800$ requests per second, but the healthy pool can pass only $10 / 0.05 = 200$. During the stall it passes only 50.
>
> **Repair:** A service's capacity is set by its **smallest** resource capacity. Real headroom here was 2 times when healthy, and less than none during the stall.

#### Boundary conditions

- **CPU can be the bottleneck.** Then it matters a great deal, as case C below shows.
- **Averages can hide CPU trouble too.** One busy single-threaded process on 4 cores reads as only 25% for the machine. Short bursts also vanish in a minute average.
- **Real arrivals are bursty.** Waiting starts before a resource is 100% busy on average, and grows steeply as it nears full.
- **A bigger pool is not automatically a fix.** It helps if the database can handle more simultaneous queries. If the database is overloaded, more queries can slow it further.
- **Little's law gives averages, not p99.** The p99 came from working out which requests waited.

### Contrasting Cases

Picture two kitchens. In both, the cooks look equally unhurried. In one, orders flow out. In the other, every shelf of the shared oven is occupied and order tickets pile up toward the door.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![Two kitchens with equally relaxed cooks. The left has a free oven shelf, one ticket and plates leaving. The right has every oven shelf full and a long line of tickets reaching the door.](Attachments/ch03_it06_v1.jpg)
*Equally calm cooks, very different waits: the limit is the full oven, not the cooks.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

**Mapping:** cooks are the CPU, oven shelves are pooled connections, and tickets are waiting requests. **Where it breaks:** you can see tickets pile up in a kitchen, but a waiting request is invisible unless you record it. You also cannot tell from the picture whether adding oven shelves would help a struggling database.

Now the same ideas in numbers, for a 4-core instance with 10 connections during a sustained condition:

|  | **A: Healthy** | **B: Pool bottleneck** | **C: CPU bottleneck** | **D: Non-example, slow without queueing** |
| --- | --- | --- | --- | --- |
| Arrivals per second | 100 | 100 | 100 | 20 |
| Connection hold time | 50 ms | 200 ms | 50 ms | 200 ms |
| CPU time per request | 5 ms | 5 ms | 45 ms | 5 ms |
| CPU utilization | 12.5% | 6.25% | 100% | 2.5% |
| Connections in use | about 5 | 10 | about 5 | about 4 |
| Where work waits | nowhere | at the pool | at the CPU | nowhere |
| Latency | steady 55 ms | climbing | climbing | steady 205 ms |

Case C could follow a deployment that added expensive computation. The cores can handle only $4 / 0.045 \approx 89$ requests per second.

Case D matters because it is slow **without** queueing delay. All its extra time is spent being served, so a bigger pool would change nothing.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> (a) In a 20-second window, 40 requests arrive and spend 60 request-seconds in the system in total. All start and finish inside the window. Find $\lambda$, $W$ and $L$.  
> (b) Explain in two sentences how p99 can rise while CPU falls.

> [!check]- Answer & Why  
> (a) $\lambda = 40/20 = 2$ per second, $W = 60/40 = 1.5$ s, and $L = 60/20 = 3$. This agrees with $2 \times 1.5 = 3$.
>
> (b) A full resource makes requests wait, which adds to their response time but uses no CPU. It also lets fewer requests reach the computing step each second, so CPU does less work.

> [!question] 2. Discrimination  
> Three services each show a p99 jump. What is limiting each one?
>
| Service | CPU | Pool in use | `pool_wait_ms` | `db_ms` |
| --- | --- | --- | --- | --- |
| X | 9% | 10 of 10 | very high | slightly higher |
| Y | 8% | 3 of 10 | near 0 | very high |
| Z | 98%, work waiting | 4 of 10 | near 0 | normal |

> [!check]- Answer & Why
>
> - **X: the pool.** It is full and requests wait for it. A small rise in hold time can exhaust a pool that was already close to full.
> - **Y: slow queries without queueing.** The time is spent being served, and connections are free. Investigate the query or database.
> - **Z: the CPU.** It is busy and has work waiting. Here CPU does help explain latency.

> [!question] 3. Novel transfer  
> An instance allows at most 4 simultaneous calls to a payment provider. Requests arrive at 8 per second, and each call normally takes 250 ms. The provider slows to 1 s per call for 30 s, with no timeouts. About how long does a request arriving at the end of that period wait? Would more CPU cores help?

> [!check]- Answer & Why  
> Normal demand is $8 \times 0.25 = 2$ slots. Slow demand is $8 \times 1 = 8$, but only 4 exist, so 4 calls finish per second. The line grows by $8 - 4 = 4$ per second, reaching 120 after 30 s. A new arrival waits about $120 / 4 = 30$ s.
>
> More cores would not help, because the limit is the 4 call slots and how long each is held. The newest request's wait equals the length of the slowdown only because of these particular rates, so do not reuse that as a rule.

> [!question] 4. Spiral link: retry storms and backpressure  
> Return to the 4-second database stall. Callers now give up after 1 s and retry once, and the service does not cancel abandoned work.  
> (a) What happens to the line?  
> (b) Suppose instead there are no retries, and at most 20 requests may wait for a connection, with the rest rejected immediately. What are the longest wait and roughly how many are rejected during the stall?

> [!check]- Answer & Why  
> (a) Requests over 1 s are abandoned by their callers but stay in line, while retries join behind them. In the original run at least about 330 requests take longer than 1 s. Retries raise the arrival rate, so the line grows faster and drains more slowly. Connections are spent on answers nobody will read. This is the self-feeding loop from the retry storm trace.
>
> (b) The longest wait is about $20 / 50 = 0.4$ s. During the stall, 400 arrive, 200 finish and 20 wait, so about 180 are rejected. That is 3% of the minute's requests.
>
> This is the bounded queue and backpressure from the message-queue cases. You accept some fast, visible errors that spend error budget, in exchange for much shorter waits.

**Scope note:** this unit treats a full pool as a reliability fault. Investigating whether hostile traffic caused it belongs to the security courses (SecEng 05 for attacker timelines).

### Retention Anchors

**Primitives**

- **Queueing delay:** time spent waiting for a resource before being served.
- **Little's law:** $L = \lambda W$, meaning in-flight work = arrival rate × time in system.
- **Hidden bottleneck resource:** a limit on throughput that your telemetry does not measure.

**Causal edges**

- Longer hold time → more connections needed → pool full → line grows → p99 rises.
- Full pool → fewer requests computed per second → CPU falls.
- Caller timeouts and retries → higher arrival rate → longer line.
- Bounded line → shorter waits, but visible rejections.

**Refuted**

- ~~CPU utilization predicts tail latency.~~ It describes only the CPU's computing.
- ~~Low CPU means plenty of spare capacity.~~ The smallest resource capacity sets the limit.
