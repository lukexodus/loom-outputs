## Backpressure, Load Shedding and Bounded Queues

### Advance Organizer

**Where this fits.** This is Chapter 6, Overload and Cascading Failure. You can already limit how long a caller waits and find where a service runs out of capacity. This unit answers the next question: **what should a service do when more work arrives than it can finish?**

**Refreshers**

- **Timeouts and deadline propagation (ch06.it01):** a caller stops waiting after a set time, and passes the remaining time downstream so that services can skip work nobody is waiting for.
- **The knee and headroom (ch06.it04):** near capacity, latency climbs sharply, and headroom is the spare capacity you keep below that point.

**Terms used here**

- **FIFO** (first in, first out): the oldest waiting item is served first. Every queue in this unit is FIFO.
- **Worker:** the part of a service that takes one request and processes it.
- **HTTP 503:** a response code meaning "service unavailable right now".

**The new ideas**

| Term | Plain meaning |
| --- | --- |
| **Admission control** | Deciding, before doing any work, whether to accept a request |
| **Load shedding** | Deliberately refusing or discarding some work to protect the rest |
| **Queue-age limit** | The longest a request may wait before it is discarded |
| **Goodput** | Useful completions per second: correct *and* in time |

Completed throughput counts everything the service finishes. Goodput counts only what still mattered to the caller.

---

> [!question] Entry Prediction  
> A service can finish **100 requests per second**. For 60 seconds, **150 per second** arrive. Each client gives up after **2 seconds**.
>
> - **Service A** accepts every request into a queue.
> - **Service B** refuses new requests whenever 100 are already waiting.
>
> Over those 60 seconds, roughly how many useful responses does each produce? Write down two numbers.

> [!check]- Answer & Why  
> **A: about 600. B: about 6,000.** Both services finish about 6,000 requests. A spends most of its effort on requests whose clients have already left. The walkthrough below shows where the numbers come from.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a failure trace

Here is Service A, which has no queue limit. The server does not know when a client gives up, and clients do not retry in this first model.

```plaintext
t=0.0s   queue_depth=0      overload begins (150/s arriving, 100/s finishing)
t=2.0s   queue_depth=100    req=A arrives, will wait 1.0s   -> in time
t=4.0s   queue_depth=200    req=B arrives, will wait 2.0s   -> at the limit
t=30.0s  queue_depth=1500   req=C arrives, will wait 15.0s
t=32.0s                     req=C client gives up
t=45.0s                     req=C starts processing         -> 13s after the client left
t=60.0s  queue_depth=3000   overload ends
```

No process crashed and the server stayed 100% busy. From about t=4s on, however, **every newly arriving request is doomed**.

The damage also outlasts the burst. Suppose traffic falls to 80 per second at t=60s. The spare capacity is only 20 per second. A new request is late while more than 200 are waiting (200 ÷ 100 per second = 2 seconds). Getting from 3,000 down to 200 takes 2,800 ÷ 20 = **140 more seconds** of late responses.

#### Representational: the same burst with a bound

Service B allows at most 100 waiting requests. At 100 finishes per second, an accepted request waits at most about 1 second.

| Over the 60 s burst | A: unbounded | B: at most 100 waiting |
| --- | --- | --- |
| Arrived | 9,000 | 9,000 |
| Rejected immediately | 0 | 2,900 |
| Completed within the 60 s | 6,000 | 6,000 |
| Completed **and useful** | 600 | 6,000 |
| Still waiting at t=60s | 3,000 | 100 |
| Completed throughput | 100/s | 100/s |
| **Goodput** | **10/s** | **100/s** |

The throughput is identical and the goodput differs tenfold. A dashboard that shows only completed requests would miss the difference.

The graph extends this to other arrival rates, each held for 60 seconds. It assumes rejection costs nothing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 300" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Goodput versus offered load (svg_diagram)</title>  
<text x="250" y="18" text-anchor="middle" fill="currentColor">Goodput vs offered load (svg_diagram)</text>  
<line x1="60" y1="250" x2="445" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="60" y2="40" stroke="currentColor" />  
<line x1="250" y1="250" x2="250" y2="50" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<polyline points="60,250 250,50 440,50" fill="none" stroke="`#2a9d8f`" stroke-width="3" />  
<polyline points="60,250 250,50 259.5,110 269,176.7 288,210 345,230 440,236.7" fill="none" stroke="`#e76f51`" stroke-width="3" stroke-dasharray="8 4" />  
<text x="345" y="42" text-anchor="middle" fill="currentColor">bounded queue (solid)</text>  
<text x="360" y="218" text-anchor="middle" fill="currentColor">unbounded (dashed)</text>  
<text x="52" y="54" text-anchor="end" fill="currentColor">100</text>  
<text x="52" y="254" text-anchor="end" fill="currentColor">0</text>  
<text x="60" y="268" text-anchor="middle" fill="currentColor">0</text>  
<text x="250" y="268" text-anchor="middle" fill="currentColor">100 (capacity)</text>  
<text x="440" y="268" text-anchor="middle" fill="currentColor">200</text>  
<text x="250" y="290" text-anchor="middle" fill="currentColor">arriving requests per second</text>  
<text x="16" y="150" text-anchor="middle" fill="currentColor" transform="rotate(-90 16 150)">useful per second</text>  
</svg>

#### Abstract: the invariant

Let $L$ be the number waiting, $\mu$ the service rate, $S$ the processing time and $D$ the client's deadline. A new request's wait is about $L/\mu$, which is Little's law applied to the queue. It is useful only if:

$$
\frac{L}{\mu} + S \le D
$$

So the queue limit $K$ should satisfy:

$$
K \le \mu \times (D - S)
$$

For our service, with $S = 0.01$ s, this gives $K \le 100 \times 1.99 = 199$. We chose 100 to leave a margin for network time and variation.

**Invariant:** *never accept work that you expect to finish too late.*

---

### First-Principles Mechanism & Misconceptions

#### Why goodput collapses

1. Arrivals exceed the service rate, so the queue grows.
2. A longer queue means a longer wait.
3. Once the wait passes the deadline, clients leave.
4. Their requests stay in the queue and still consume capacity.
5. Capacity spent on abandoned work cannot serve anyone still waiting.

A queue does not add capacity. It only **moves work later**. That helps when a burst is short, and hurts when the excess persists.

Starting from an empty queue, with arrival rate $\lambda > \mu$ and ignoring $S$, new requests start missing the deadline after:

$$
t^* = \frac{D \times \mu}{\lambda - \mu} = \frac{2 \times 100}{150 - 100} = 4 \text{ s}
$$

#### Where to shed: two checkpoints

```mermaid
flowchart TD
    A[Request arrives] --> B{"Queue already at max depth?"}
    B -- yes --> R1["Reject now: 503"]
    B -- no --> C["Add to queue with arrival time"]
    C --> D["Worker takes oldest request"]
    D --> E{"Waited longer than age limit?"}
    E -- yes --> R2["Discard without processing: 503"]
    E -- no --> F[Process]
    F --> G["Response within deadline counts as goodput"]
```

The **depth limit** assumes you know the service rate. If a slow database drops the rate from 100 to 20 per second, 100 waiting requests now mean a 5-second wait. Goodput falls to zero once the queue fills, even though the queue is "bounded".

The **age limit** measures the wait directly, so it still works when the service rate changes.

#### Writing the admission check

A `deque` is a list that can efficiently remove items from its front. A **monotonic clock** only moves forward, so it is safe for measuring elapsed time.

```python
from collections import deque
import time

MAX_DEPTH = 100    # most requests allowed to wait
MAX_AGE_S = 1.5    # longest wait worth serving

queue = deque()    # oldest request is on the left

def admit(request):                      # runs when a request arrives
    if len(queue) >= MAX_DEPTH:
        count("requests_shed", reason="queue_full")
        reject(request, status=503)
        return
    request.enqueued_at = time.monotonic()
    queue.append(request)

def work_once():                         # each worker calls this in a loop
    if not queue:
        return
    request = queue.popleft()
    age = time.monotonic() - request.enqueued_at
    if age > MAX_AGE_S:
        count("requests_shed", reason="too_old")
        reject(request, status=503)
        return
    handle(request)
```

`count`, `reject` and `handle` stand for your own functions. At normal speed the longest wait is 1.0 s, so the age limit stays quiet. It acts when the service slows down.

This is a sketch. With several threads, the check and the append must happen as one uninterruptible step. Python's `queue.Queue(maxsize=100)` with `put_nowait` provides that for the depth limit.

If each request carries a propagated deadline, you can do better than a fixed age limit: discard it when the time remaining is less than the time needed to process it.

#### Misconception: "Rejecting any request always makes an outage worse"

> [!question] Predict  
> Service B rejected 2,900 requests and Service A rejected none. Which one failed more users?

> [!check]- Answer & Why  
> **Service A, by a wide margin.** Of its 9,000 arrivals, only 600 get a useful response: 8,400 fail. Service B eventually serves 6,100 (6,000 during the burst plus the 100 still waiting) and fails 2,900. A's failures are simply slower and do not appear as rejections.

**Refute.** Accepting a request is not the same as serving it. An accepted request that finishes late is still a failure, and it also consumed capacity.

**Repair.** A rejection is harmful when the request *would have succeeded*. It is helpful when the request would have failed anyway and would have delayed others.

#### Boundary conditions

- **Rejection must be cheap.** Suppose processing takes 10 ms of the server's time and rejecting takes 2 ms. At 150 arrivals per second, goodput falls from 100 to 87.5 per second. At 500 per second, rejections alone use all the time and goodput is zero. Reject as early as possible.
- **Retries change the arrival rate.** Immediate retries turn one rejection into more load. Clients still need exponential backoff, jitter and a retry budget. A `Retry-After` header can suggest when to try again.
- **A shed request is still a bad event.** It counts against the success ratio and spends error budget. Shedding limits the damage; it does not erase it.
- **Keep health checks out of the queue.** A liveness check stuck behind 100 requests may time out and restart a service that is merely busy.
- **Shedding does not replace capacity.** If shedding happens during ordinary peaks, revisit your headroom.

Load shedding here is a reliability control. Defending against deliberate attacks is a security topic outside this unit.

---

### Contrasting Cases

| Case | What happens | Right response |
| --- | --- | --- |
| **Short burst:** 150/s for 3 s, unbounded | Queue peaks at 150; longest wait 1.5 s | All succeed. A limit of 100 would have rejected 50 of them unnecessarily |
| **Sustained overload:** 150/s for minutes | Excess 50/s cannot ever be served in time | Bound the queue and shed about 50/s |
| **Service slows** to 20/s, depth limit only | Full queue means a 5 s wait | Add the age limit; goodput stays near 20/s |
| **Receipt emails**, useful within 1 hour | A long wait is acceptable | A long queue is right, but still bounded |
| **Non-example:** process fully, then return 503 because it is late | Capacity is already spent | This sheds no load. Check *before* the work |

The first row shows the trade-off: a **small limit** keeps waits short, and a **large limit** absorbs bigger bursts. The deadline sets the upper bound.

**Backpressure and shedding differ in what happens to the excess.**

|  | Backpressure | Load shedding |
| --- | --- | --- |
| Action | Make the producer wait or slow down | Refuse or discard the work |
| Fits when | You control the producer, such as a batch job | Arrivals cannot be slowed, such as public users |
| Risk | The wait moves upstream | Some users get an error |

---

### Worked Example, then Faded Example

#### Worked: a price-quote service

**Given:** 4 workers, 20 ms per request, client deadline 1 s, 250 arrivals per second for 30 s.

1. **Capacity.** $4 / 0.02 = 200$ per second. The queue limit depends on how fast work leaves.
2. **Depth limit.** Choose a longest wait of 0.5 s, well inside the deadline. $K = 200 \times 0.5 = 100$.
3. **Time to fill.** The excess is 50 per second, so the queue fills in $100 / 50 = 2$ s. No shedding happens before then.
4. **Shed count.** Arrivals are $250 \times 30 = 7500$. Completions are about $200 \times 30 = 6000$, with 100 still waiting. Shed $= 7500 - 6000 - 100 = 1400$.
5. **Goodput.** About 200 per second, because every accepted request waits at most 0.5 s.
6. **Age limit.** Set 0.8 s. It sits above the normal 0.5 s wait and leaves room for processing before the 1 s deadline.

#### Faded: a thumbnail service

**Given:** 8 workers, 40 ms per request, client deadline 1.04 s, 250 arrivals per second for 30 s. Capacity is $8 / 0.04 = 200$ per second.

> [!question] Step 1: Depth limit  
> You want a longest wait of 0.5 s. What is $K$?

> [!check]- Answer & Why  
> $K = 200 \times 0.5 = 100$. The limit is the number of requests the service can clear within the chosen wait.

> [!question] Step 2: Unbounded comparison  
> With no limit, after how many seconds do new arrivals start missing the deadline? How many useful responses result in total?

> [!check]- Answer & Why  
> The longest useful wait is $1.04 - 0.04 = 1.0$ s. So $t^* = 1.0 \times 200 / 50 = 4$ s. About $250 \times 4 = 1000$ arrivals are useful, giving a goodput of roughly **33 per second** over 30 s.

> [!question] Step 3: Bounded result  
> With your $K$, how many requests are shed in the 30 s?

> [!check]- Answer & Why  
> $7500 - 6000 - 100 = 1400$. About 6,000 useful responses complete, six times the unbounded result.

> [!question] Step 4: Age check  
> Complete this line so that stale work is discarded, using an age limit of 0.8 s: `if ______:`

> [!check]- Answer & Why  
> `if time.monotonic() - request.enqueued_at > 0.8:`. It runs after removing the request from the queue and **before** processing, so no capacity is spent on it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> How can a server be 100% busy, with steady completed throughput, while goodput is zero?

> [!check]- Answer & Why  
> Arrivals exceeded the service rate long enough that the queue wait passed the deadline. Every completion is now for a client who has left. Busy time and throughput measure work done, not whether anyone could use it.

> [!question] 2. Discrimination  
> Which of these is load shedding?  
> (a) A client stops waiting after 2 s.  
> (b) A worker discards a request that waited too long, before processing it.  
> (c) A batch producer blocks because the queue is full.

> [!check]- Answer & Why  
> **Only (b).** The service deliberately discards work and saves capacity. In (a) the server may still do the work. (c) is backpressure: the work is delayed, not dropped.

> [!question] 3. Novel transfer  
> A report service has 4 workers, and each report takes 0.5 s. Users give up after 10 s. Requests arrive at 12 per second for 2 minutes.
>
> Write an admission check, choose both limits, and predict the number of useful responses with and without the bound.

> [!check]- Answer & Why  
> **Capacity:** $4 / 0.5 = 8$ per second.
>
> **Limits:** one good choice is a longest queue wait of 8 s, so $K = 64$, with an age limit of 9 s. Since $9 + 0.5 < 10$, a request that passes the age check can still finish in time.
>
> 
>
```python
def admit(request):
    if len(queue) >= 64:
        reject(request, status=503)
        return
    request.enqueued_at = time.monotonic()
    queue.append(request)

# in the worker, before processing:
if time.monotonic() - request.enqueued_at > 9.0:
    reject(request, status=503)
    return
```
>
> **Unbounded:** the longest useful wait is 9.5 s, so $t^* = 9.5 \times 8 / 4 = 19$ s. About $12 \times 19 = 228$ responses are useful.
>
> **Bounded:** about $8 \times 120 = 960$ useful responses. Of 1,440 arrivals, roughly $1440 - 960 - 64 = 416$ are shed.
>
> Other limits are valid if the wait plus processing time stays within the deadline.

> [!question] 4. Spiral link (ch00.it03)  
> Earlier, a message queue buffered bursts between a producer and a consumer. When does that buffer stop being protection, and what are your two options?

> [!check]- Answer & Why  
> It stops protecting when arrivals exceed the service rate for long enough that waiting work misses its deadline or the queue reaches its bound. You can **apply backpressure** if the producer can safely wait, or **shed load** if it cannot. A larger buffer only postpones that choice while the excess lasts.

---

### Retention Anchors

**Primitives**

- **Admission control:** decide at the door.
- **Load shedding:** refuse or discard some work to protect the rest.
- **Queue-age limit:** do not process work that has waited too long.
- **Goodput:** useful completions per second.

**Causal edges**

- Arrivals above service rate → queue grows → wait grows → deadlines missed → capacity wasted → goodput falls.
- Depth limit → bounded wait at a known service rate.
- Age limit → stale work discarded even when the service slows.
- Cheap, early rejection → capacity kept for requests that can still succeed.

**Refuted**

- "Rejecting always makes an outage worse." Accepting work that cannot finish in time can be far worse.
- "A queue adds capacity." It only moves work later.
- "Any bound is enough." The bound must fit the deadline and the service rate.

**Next Steps:** rebuild the admission check from memory, then look at one queue in a system you know. Write down its limit, its service rate and how long its callers will wait.
