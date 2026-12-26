## Finding the Knee: Load Tests and Headroom

### Advance Organizer

**Goal.** You will write a small load generator, find where latency starts to bend sharply upward, and work out whether a group of servers still meets its latency target after losing one.

**Two ideas you already have:**

- **CPU and tail latency (ch03.it06):** CPU utilization does not predict tail latency, because requests can be waiting on some other limited resource while the CPU looks idle.
- **Queues and backpressure (ch00.it03):** When work arrives faster than it is served, it waits in a queue, and a bounded queue pushes back on the sender when it fills.

**Words used here:**

- A **load test** sends artificial traffic to a service to see how it behaves.
- A **load generator** is the program that sends that traffic.
- A **fleet** is all the identical instances of one service.
- A **load balancer** spreads incoming requests across the fleet.

**When to use this procedure:** before a launch or a busy season, after a change that alters how much work each request needs, and whenever someone asks, "Can we survive losing a server?"

> [!question] Entry Prediction  
> A service instance has 4 workers. Each worker handles one request at a time, and each request takes 40 ms. Requests arrive at irregular moments, as real users do.
>
> 1. What is the most requests per second it can finish?
> 2. p99 latency is about 70 ms at 40 requests/second and 100 ms at 60. What do you expect at 95?
> 3. A tester runs 8 simulated users. Each sends a request, **waits for the reply**, then sends the next. Can this tester overload the service?

> [!check]- Answer & Why
>
> 1. **100 requests/second.** Each worker finishes $1 / 0.040 = 25$ per second, and there are 4.
> 2. **Several hundred ms** (483 ms in the run below). Extending a straight line would suggest about 150 ms, but waiting grows much faster near the limit.
> 3. **No.** It never has more than 8 requests outstanding. When the service slows, the tester slows with it.

---

### Conceptual Why + Worked Example

#### Start with the failure

This is a constructed scenario that uses numbers measured later in this unit.

| When | What happens |
| --- | --- |
| Before launch | One instance is tested with 8 waiting users. It finishes 99 requests/second with p99 = 82 ms. |
| Team's conclusion | "Peak is 180/second. We run 3 instances. Even 2 could do 198. Safe." |
| Launch day | 3 instances each take 60/second. All is well. |
| Later | One instance fails its readiness check. The other 2 now take 90/second each. |
| Result | p99 passes the 200 ms target, although the team "proved" this could not happen. |

The arithmetic was right. The number 99 answered the wrong question.

#### Two numbers that look alike

- **Offered load** is how many requests per second *arrive*, whether or not the service can keep up.
- **Completed throughput** is how many requests per second the service actually *finishes*.

Below the service's limit, the two are about equal. Above it, completed throughput stops rising while offered load can keep rising. The difference piles up as waiting requests.

The design of your tester decides whether it can create that difference.

```mermaid
flowchart TB
  subgraph W["Waiting tester (closed loop)"]
    A["Service slows"] --> B["Reply arrives later"]
    B --> C["Next request is sent later"]
    C --> D["Offered load drops to match service"]
  end
  subgraph S["Scheduled tester (open loop)"]
    E["Service slows"] --> F["Clock still says send"]
    F --> G["Unfinished requests pile up"]
    G --> H["Latency keeps rising"]
  end
```

Real users arriving at a website mostly behave like the scheduled tester: a new visitor does not know that someone else is still waiting. So use a scheduled tester to find limits.

#### Step 1: Write the generator

This program contains a pretend service, so you can run it without a network. It needs Python 3.9 or later. Save it as `loadtest.py` and run `python loadtest.py`, which takes about four minutes.

`asyncio` lets one program keep many waiting requests in progress at once. A `Semaphore(4)` is a counter of free workers: a request takes one, or waits until one is free.

```python
import asyncio, math, random, sys

WORKERS = 4       # the pretend service handles 4 requests at once
WORK_S = 0.040    # each request takes 40 ms of work

async def call_service(workers):
    async with workers:              # wait in line for a free worker
        await asyncio.sleep(WORK_S)  # do the work

def percentile(values, p):
    ordered = sorted(values)
    return ordered[math.ceil(p * len(ordered) / 100) - 1]

async def timed_call(workers, due, log):
    await call_service(workers)
    log.append((due, asyncio.get_running_loop().time()))

async def step(rate, seconds=30):
    clock = asyncio.get_running_loop().time
    workers = asyncio.Semaphore(WORKERS)
    rng = random.Random(7)           # same arrivals on every run
    log, tasks, worst_lag = [], [], 0.0
    start = due = clock()
    end = start + seconds
    while due < end:
        await asyncio.sleep(max(0, due - clock()))
        worst_lag = max(worst_lag, clock() - due)
        tasks.append(asyncio.create_task(timed_call(workers, due, log)))
        due += rng.expovariate(rate)  # next send: never waits for a reply
    await asyncio.gather(*tasks)
    ms = [(done - sent) * 1000 for sent, done in log]
    print(f"target={rate:3} offered={len(tasks)/seconds:6.1f} "
          f"completed={sum(d <= end for _, d in log)/seconds:6.1f} "
          f"p50={percentile(ms, 50):6.0f} p99={percentile(ms, 99):6.0f} "
          f"send_lag={worst_lag*1000:.0f}ms")

if __name__ == "__main__":
    for rate in [int(a) for a in sys.argv[1:]] or [40, 60, 70, 80, 90, 95, 110, 130]:
        asyncio.run(step(rate))
```

**Why each key choice matters:**

| Code | Reason |
| --- | --- |
| `create_task(...)` without `await` | Starts the request and moves on, so a slow reply cannot delay the next send. |
| `expovariate(rate)` | Gives random gaps that average `1/rate` seconds. Real arrivals bunch up and spread out. |
| Latency counted from `due` | The clock starts when the request *should* have been sent, so a late generator cannot hide delay. |
| `send_lag` | Shows whether the generator itself is keeping up. |
| Several steps in `rate` | One rate gives one point. Finding a bend needs a series. |

#### Step 2: Read the results

These come from one run of this code (the eight rates run side by side). Your values will differ, especially near the limit.

| Target/s | Offered/s | Completed/s | p50 (ms) | p99 (ms) |
| --- | --- | --- | --- | --- |
| 40 | 41.1 | 40.9 | 42 | 70 |
| 60 | 61.3 | 61.2 | 42 | 100 |
| 70 | 71.4 | 71.3 | 42 | 115 |
| 80 | 82.3 | 82.2 | 54 | 139 |
| 90 | 92.9 | 92.3 | 89 | 274 |
| 95 | 97.8 | 96.6 | 171 | 483 |
| 110 | 113.4 | **97.9** | 2,309 | 4,712 |
| 130 | 132.4 | **98.0** | 5,333 | 10,418 |

The worst `send_lag` was 3 ms, so the generator kept up. Completed throughput levels off near 98, slightly under the theoretical 100 because timers are not exact.

#### Step 3: Locate the knee

The **latency knee** is the region, near capacity, where a small rise in offered load starts to cause a large rise in latency. **Capacity** is the most the service can finish per second.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img">  
<title>p99 latency bends sharply upward near capacity (svg_diagram)</title>  
<rect x="353" y="30" width="71" height="270" fill="`#f0a020`" opacity="0.16" />  
<text x="388" y="290" text-anchor="middle" font-size="14" fill="currentColor">knee</text>  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="25" stroke="currentColor" />  
<line x1="70" y1="192" x2="610" y2="192" stroke="`#d9534f`" stroke-dasharray="3 4" />  
<text x="80" y="186" font-size="12" fill="currentColor">target: 200 ms</text>  
<line x1="211" y1="246" x2="565" y2="206" stroke="`#888888`" stroke-width="2" stroke-dasharray="8 5" />  
<text x="480" y="232" font-size="12" fill="currentColor">straight-line guess</text>  
<polyline points="70,262 211,246 282,238 353,225 423,152 459,39" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<g fill="`#2f7ed8`"><circle cx="70" cy="262" r="4" /><circle cx="211" cy="246" r="4" /><circle cx="282" cy="238" r="4" /><circle cx="353" cy="225" r="4" /><circle cx="423" cy="152" r="4" /><circle cx="459" cy="39" r="4" /></g>  
<line x1="459" y1="39" x2="472" y2="12" stroke="`#2f7ed8`" stroke-width="3" stroke-dasharray="4 3" />  
<text x="482" y="30" font-size="12" fill="currentColor">at 110: 4,712 ms (off chart)</text>  
<g font-size="12" fill="currentColor" text-anchor="middle"><text x="70" y="318">40</text><text x="211" y="318">60</text><text x="353" y="318">80</text><text x="423" y="318">90</text><text x="565" y="318">110</text><text x="340" y="342">offered load (requests per second)</text></g>  
<g font-size="12" fill="currentColor" text-anchor="end"><text x="62" y="304">0</text><text x="62" y="196">200</text><text x="62" y="34">500</text></g>  
<text x="16" y="165" font-size="12" fill="currentColor" text-anchor="middle" transform="rotate(-90 16 165)">p99 latency (ms)</text>  
</svg>

*Figure: measured p99 latency against offered load (svg_diagram).*

**This refutes the straight-line idea.** From 40 to 60 requests/second, p99 rose 30 ms. Continuing that line predicts about 153 ms at 95. The measured value was 483 ms.

**Why it bends.** Arrivals come in bunches. After a bunch, only the *spare* capacity can clear the backlog. Suppose 10 extra requests are waiting and capacity is 100/second:

| Offered/s | Spare/s | Time to clear 10 extra |
| --- | --- | --- |
| 50 | 50 | 0.2 s |
| 80 | 20 | 0.5 s |
| 90 | 10 | 1 s |
| 95 | 5 | 2 s |

As spare capacity shrinks toward zero, each bunch lingers longer and the next one lands on top of it.

Above capacity there is no spare at all. At the 110 step, about $113 - 98 = 15$ more requests arrive than finish each second. After 30 seconds roughly 450 are waiting, which takes over 4 seconds to work through. A longer test would show even worse latency.

**Choose your safe rate, $K$.** This is the highest tested rate per instance that still meets the latency target. With a target of p99 ≤ 200 ms, $K = 80$. Capacity is about 98, but planning with 98 would break the target.

**The CPU connection (ch03.it06).** The pretend work is a `sleep`, which uses almost no CPU. All 4 workers can be busy, with p99 at 10 seconds, while a CPU graph looks nearly idle. Watch the limited resource, here the workers.

#### Step 4: See what the waiting tester would have said

Save this next to `loadtest.py` as `closed.py`:

```python
import asyncio
from loadtest import call_service, percentile, WORKERS

async def waiting_users(users, seconds=30):
    clock = asyncio.get_running_loop().time
    workers, log = asyncio.Semaphore(WORKERS), []
    end = clock() + seconds
    async def user():
        while clock() < end:
            sent = clock()
            await call_service(workers)   # blocks this user until the reply
            log.append((sent, clock()))
    await asyncio.gather(*(user() for _ in range(users)))
    ms = [(done - sent) * 1000 for sent, done in log]
    print(f"users={users:2} completed={len(log)/seconds:6.1f} "
          f"p50={percentile(ms, 50):4.0f} p99={percentile(ms, 99):4.0f}")

for n in (2, 4, 8, 16):
    asyncio.run(waiting_users(n))
```

| Waiting users | Completed/s | p99 (ms) |
| --- | --- | --- |
| 2 | 49.5 | 41 |
| 4 | 98.9 | 41 |
| 8 | 99.1 | 82 |
| 16 | 99.3 | 164 |

Compare 4 waiting users (98.9/second, p99 41 ms) with the scheduled step at 97.8/second (p99 483 ms). The throughput is nearly the same, but p99 differs about twelvefold. The waiting users take turns neatly, so bunches never form.

Adding users raises latency only as far as Little's law allows: $8 \text{ in flight} / 99 \text{ per second} \approx 81$ ms. It stays there however long you run. A waiting tester is still useful for modelling a fixed set of callers that really do wait. It cannot show you what happens when arrivals exceed capacity.

#### Step 5: Check headroom after losing an instance

**Headroom after losing an instance** is how much safe capacity remains above peak load once one instance is gone. With $N$ instances, safe rate $K$ each, and peak offered load $P$:

$$
\text{headroom} = (N-1) \times K - P
$$

Zero or more passes. Negative fails. The smallest fleet that passes is below, where $\lceil \; \rceil$ means "round up":

$$
N_{min} = \lceil P / K \rceil + 1
$$

**Worked example:** $N = 3$, $K = 80$, $P = 180$.

| Step | Calculation | Why |
| --- | --- | --- |
| Load per instance now | $180 / 3 = 60$ | The balancer splits traffic evenly. |
| Load after losing one | $180 / 2 = 90$ | The same traffic lands on fewer instances. |
| Compare with $K$ | $90 > 80$ | p99 was 274 ms at this step, over target. |
| Headroom | $2 \times 80 - 180 = -20$ | The fleet is 20 requests/second short. |
| Minimum fleet | $\lceil 2.25 \rceil + 1 = 4$ | Three carry the peak, plus one that may be lost. |
| Check with 4 | $180 / 3 = 60$ | p99 was 100 ms at this step. |

Notice the trap: at 60 each, the workers are only 60% busy and everything looks comfortable. Today's graphs do not show tomorrow's load on the survivors.

---

### Faded Example

A thumbnail service runs **5 instances**. Peak offered load is **170 requests/second**. The target is **p99 ≤ 300 ms**. These are illustrative scheduled-test results for one instance:

| Offered/s | Completed/s | p99 (ms) |
| --- | --- | --- |
| 20 | 20 | 180 |
| 30 | 30 | 210 |
| 40 | 40 | 260 |
| 45 | 45 | 420 |
| 50 | 48 | 2,100 |
| 60 | 48 | 7,900 |

> [!question] Fill the gaps
>
> 1. Capacity is about **48/second**, because completed throughput stops rising there. (Done for you.)
> 2. The safe rate is $K =$ ______.
> 3. Load per instance today is $170 / 5 = 34$. After losing one it is ______, so the fleet passes / fails.
> 4. $N_{min} =$ ______.
> 5. The largest peak that 5 instances can safely carry is ______.
> 6. In the generator, complete these lines: `due += ______` and `latency = done - ______`.

> [!check]- Answer & Why  
> 2. **$K = 40$.** It is the highest tested rate meeting 300 ms. Using 48 would confuse capacity with a safe rate.  
> 3. $170 / 4 = $ **42.5**, which **fails** because it is above 40. The exact p99 there was not measured, so do not assume it passes.  
> 4. $\lceil 170/40 \rceil + 1 = \lceil 4.25 \rceil + 1 = $ **6**. Always round up, since you cannot run a quarter of an instance.  
> 5. $(5-1) \times 40 = $ **160/second**.  
> 6. `rng.expovariate(rate)` and `due`. The first keeps sending on schedule whatever the replies do. The second counts any lateness in sending as delay.

---

### Boundary Conditions & Failure Modes

The formula is only as good as its assumptions.

| What breaks | How you notice | What to do |
| --- | --- | --- |
| Generator cannot keep up | `send_lag` grows, or offered falls well below target | Use a stronger or additional generator machine. |
| Generator has a fixed pool of threads or connections | Sends stall once the pool is full | It has become a waiting tester. Watch scheduled versus actual send time. |
| Steps are too short | Overload looks mild | Hold each real step for several minutes and repeat runs near the knee. |
| Failures are mixed with successes | Latency "improves" while errors rise | Count and time them separately. Set a request timeout and record it as a failure. |
| Instances share a dependency, such as a database | Adding instances does not raise the fleet's limit | $N \times K$ is invalid. Test the fleet together and find the hidden bottleneck. |
| Traffic is uneven | One instance is much busier | Plan using the busiest instance. |
| Test traffic is unrealistic | Every request hits the cache | Match the real mix, including cache misses. A cold cache lowers $K$. |
| Retries add load | Offered load exceeds user traffic | Include them in $P$. |
| A whole zone (one location's group of machines) fails | Several instances vanish at once | For $m$ lost: $(N-m) \times K \ge P$. |

**Safety.** Test only services you are authorised to test, preferably a separate test copy. Make sure test requests cannot send real emails or charge real cards.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The search service  
> A teammate tested one instance with 20 waiting users and reports: "187 requests/second at p99 115 ms. We run 4 instances and peak is 450/second, so even 3 give us 561."
>
> Your scheduled test of one instance shows:
>
| Offered/s | Completed/s | p99 (ms) |
| --- | --- | --- |
| 100 | 100 | 90 |
| 140 | 140 | 130 |
| 160 | 160 | 190 |
| 175 | 175 | 390 |
| 190 | 186 | 1,900 |
| 220 | 187 | 6,500 |
>
> The target is p99 ≤ 250 ms. Retries can add up to 10% on top of the 450.
>
> What is wrong with the claim? Does the fleet survive losing one instance? What fleet size do you need?

> [!check]- Answer & Why
>
> - **The flaw:** 20 waiting users cap the requests in flight at 20, and latency settles near $20 / 187 \approx 107$ ms. The test shows capacity under that fixed group of callers. It does not show a safe arrival rate.
> - **Safe rate:** $K = 160$.
> - **Peak:** $450 \times 1.1 = 495$.
> - **After losing one:** $495 / 3 = 165 > 160$, so it **fails**. Headroom is $3 \times 160 - 495 = -15$.
> - **Fleet needed:** $\lceil 495/160 \rceil + 1 = \lceil 3.09 \rceil + 1 = 5$.
>
> Leaving out retries gives $450 / 3 = 150$, which appears to pass. That small omission changes the decision.

> [!question] Problem 2 (transfer): Queue consumers  
> Six **consumers** (programs that take messages from a queue and process them) send receipts. Peak arrival is 240 messages/second.
>
> A teammate filled a test queue with 10,000 messages, let one consumer drain it, measured 50/second, and said, "$6 \times 50 = 300$, so we are fine."
>
> Your scheduled test, publishing at fixed rates, finds 40/second is the highest rate per consumer that meets the target for publish-to-done time. A zone failure would remove **2** consumers.
>
> What did the drain test measure? What happens in a 10-minute zone failure? How many consumers do you need, assuming a failure still removes 2?

> [!check]- Answer & Why
>
> - **The drain test** measured capacity, meaning maximum completed throughput. No messages were arriving on a schedule, so it says nothing about waiting time at a given arrival rate.
> - **During the failure:** 4 consumers remain. Even at full capacity they finish $4 \times 50 = 200$/second against 240 arriving. The backlog grows by 40/second, reaching **24,000 messages** after 10 minutes, and the oldest message keeps getting older. This assumes the queue can hold them. A bounded queue would instead fill and push back on publishers.
> - **Consumers needed:** $\lceil 240/40 \rceil + 2 = $ **8**. The 6 survivors then take 40 each, exactly at the limit with no margin to spare.
> - **Still to check:** whether the email provider and any shared database can handle the full rate. Also check that the surviving consumers can clear any backlog from the moment of failure.
>
> The same method applies without any web requests: arrivals are the offered load, and message age plays the role of latency.

---

### Retention Anchors

**Decision triggers**

- "What is our limit?" → Send at scheduled rates, step upward, and record offered, completed, and p99.
- "Can we lose one?" → Compute $(N-1) \times K - P$.
- Completed throughput goes flat while offered load rises → You are past capacity.

**Invariants**

- $K$ comes from your latency target and sits below capacity.
- $P$ is the peak *offered* load, including retries.
- Latency is counted from when the request was due.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Latency rises steadily until 100% busy." | It stays fairly flat, then bends sharply before the limit. |
| "My tester waits for replies and found no overload." | It slowed down along with the service. |
| "Each instance is only 60% busy." | Recalculate with one instance gone. |
| "CPU is low, so there is room." | Some other resource may already be full. |
| "Capacity is 98, so plan for 98." | Plan with $K$, the rate that still meets the target. |
