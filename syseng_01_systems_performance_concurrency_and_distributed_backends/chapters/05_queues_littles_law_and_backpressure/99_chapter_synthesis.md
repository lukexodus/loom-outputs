## Chapter 5 Synthesis: Queues, Little's Law and Backpressure

The chapter in one line: **work that cannot be served yet has to wait somewhere, so decide where it waits, how long it may wait, and what happens when there is no room.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    ARR["Arrivals λ, often bunched"] --> CMP{"How does λ compare with μ?"}
    CAP["Service rate μ, set by workers, locks and other resources"] --> CMP
    CMP -->|"Below μ, little headroom"| CLIFF["Bursts drain slowly: latency cliff"]
    CMP -->|"Above μ"| GROW["Backlog grows by λ − μ per second"]
    CLIFF --> WAIT["Longer time in the system, W"]
    GROW --> WAIT
    WAIT --> HELD["More work held: L = λW"]
    HELD --> BOUND{"Is each waiting place bounded?"}
    BOUND -->|"No"| OOM["Memory grows until OOM kill"]
    BOUND -->|"Yes"| FULL["Queue fills: apply full-queue policy"]
    SYNC["Mutex, predicate, condition variable"] -.->|"implement"| FULL
    FULL -->|"Block"| UP["Pressure moves upstream, TCP window can close"]
    FULL -->|"Reject or drop"| SHED["Excess is shed and counted"]
    WAIT --> TIMEOUT["Client timeouts"]
    TIMEOUT --> RETRY["Retries"]
    RETRY -->|"feedback loop"| ARR
    TIMEOUT --> DEAD["Abandoned work still runs: goodput falls"]
    BUDGET["Retry budget and jittered backoff"] -.->|"cap and spread"| RETRY
    EXPIRY["Deadline expiry at dequeue"] -.->|"removes"| DEAD
    ADAPT["Adaptive concurrency limit"] -.->|"admits less when delay rises"| HELD
```

### Side-by-Side Discrimination Table

| Confusable pair | First one | Second one | Failure if you confuse them |
| --- | --- | --- | --- |
| **Near capacity** vs **overload** | $\lambda < \mu$: queues come from bursts and eventually drain. Add headroom or reduce irregularity. | $\lambda > \mu$: the backlog keeps growing. Shed load or raise $\mu$. | You wait for an overloaded queue to "settle" and it never does. |
| **Bigger queue** vs **more capacity** | A bigger queue absorbs a longer burst, at the price of longer waits. | More capacity raises the drain rate $\mu$. | The failure arrives later and replies are staler. |
| **Block** vs **reject** vs **drop** | Block when data must be kept and the producer can safely wait. Reject when the caller must be told now. | Drop when the data may be discarded or replaced. | Blocking under a lock stalls unrelated work. Silent drops lose data unnoticed. |
| **Client timeout** vs **server deadline expiry** | The client stops waiting. | The server discards work that cannot finish in time. | The server keeps computing replies that nobody will read. |
| **Jittered backoff** vs **retry budget** | Backoff changes *when* retries arrive. | A budget limits *how many* arrive. | Retries are nicely spread out and still exceed capacity. |
| **TCP flow control** vs **end-to-end backpressure** | TCP limits the sender when the receiver's buffer fills. | Every stage passes the slowdown upstream. | Your program reads eagerly into an unlimited list, so TCP never pushes back. |
| **Queue bound** vs **concurrency limit** | Caps items waiting in one place. | Caps admitted, unfinished requests (waiting and running). | A short queue sits behind an unlimited number of running requests. |
| **Fixed limit** vs **adaptive limit** | Suits stable capacity and latency. | Suits capacity or latency that changes at runtime. | A number tuned last month admits too much today. |
| `signal` vs `broadcast` | Wakes at least one waiter. Use it when any one waiter can use the change. | Wakes all waiters. Use it when several may proceed or their conditions differ. | The wrong waiter wakes and the one that could proceed stays asleep. |

### Interleaved Practice Set

Work each one before opening the answer. Part of the exercise is deciding which idea applies.

> [!question] Problem 1: The thumbnail service  
> Photo uploads arrive at 500/s. Four independent workers each take 10 ms per thumbnail. Each queued job holds 200 KB, and 600 MB of memory is free. The queue has no limit.
>
> 1. Roughly how long until the OOM kill?
> 2. A job should wait in the queue for no more than 0.5 s. What capacity $K$ would you choose, and how much memory can it hold?
> 3. Users are waiting on the upload response. What should happen when the queue is full, and how often will it happen?

> [!check]- Answer & Why
>
> 1. $\mu = 4 / 0.010 = 400$ jobs/s. The backlog grows by $500 - 400 = 100$ jobs/s, which is $100 \times 200\text{ KB} = 20$ MB/s. So 600 MB lasts about **30 s**.
> 2. With FIFO order and a 10 ms maximum service time, $\lceil K/4 \rceil \times 10\text{ ms} \le 500\text{ ms}$ gives **$K = 200$**. That holds at most $200 \times 200\text{ KB} = 40$ MB of queued jobs.
> 3. **Reject** before changing any state, and tell the user. Under sustained load about **100 uploads/s** are rejected. Count them.
>
> **Why:** the bound protects memory and waiting time. It does not raise $\mu$. To accept all 500/s you need at least 5 workers, and 5 would leave no headroom, so plan for more. This assumes the added workers do not contend for a shared resource.

> [!question] Problem 2: "Just add threads"  
> A service has 32 threads. Each request holds one global lock for 5 ms and does 15 ms of other work outside it. A load test keeps exactly 32 requests outstanding at all times.
>
> 1. What is the highest possible throughput, and what mean latency will the test see?
> 2. What changes with 64 threads and 64 outstanding requests?
> 3. In production, requests arrive randomly at 190/s. What happens to average **lock wait** if the hold time is halved? Use $\text{wait} = \rho s / (2(1-\rho))$, where $s$ is the fixed hold time, and assume threads never run out.

> [!check]- Answer & Why
>
> 1. The lock allows one holder at a time, so the ceiling is $1/0.005 = 200$ requests/s. By Little's Law, $W = L/\lambda = 32/200 = $ **160 ms**.
> 2. Throughput stays at 200/s. Mean latency doubles to $64/200 = $ **320 ms**. The extra requests only wait.
> 3. Before: $\rho = 190 \times 0.005 = 0.95$, so the wait is **47.5 ms**. After: $\rho = 190 \times 0.0025 = 0.475$, so the wait is about **2.3 ms**.
>
> **Why:** halving the hold time doubles the lock's capacity and moves you away from the latency cliff. The wait falls about 20 times, far more than half.

> [!question] Problem 3: The bounded queue that did not help  
> A server reads sensor records from a TCP socket. Two producer threads call this:
>
> 
>
```c
pthread_mutex_lock(&q->m);
if (q->count == q->cap)
    pthread_cond_wait(&q->not_full, &q->m);
push(q, item);
pthread_cond_signal(&q->not_empty);
pthread_mutex_unlock(&q->m);
```
>
> A parser thread takes records from `q` and appends them to an ordinary unlimited list. A database writer drains that list. The database slows down.
>
> 1. What can go wrong in the code?
> 2. After you fix the code, why does memory still grow?
> 3. What change makes the TCP sender slow down?
> 4. If only each sensor's latest reading matters, what would you do instead?

> [!check]- Answer & Why
>
> 1. A woken producer does not re-test. Another producer may fill the free slot first, or the wakeup may be spurious, so `push` can **overwrite** a full queue. Use `while`.
> 2. The parser moves records straight into the unlimited list. `q` rarely stays full, so the growth has moved downstream.
> 3. Bound the list too, and make the parser block when it is full. Then `q` fills, the producers block, `read()` stops, the TCP window closes and the sender's `write()` eventually blocks.
> 4. Keep reading, and **replace the oldest reading** for each sensor in a bounded structure. Count what you replace.
>
> **Why:** one unlimited hop defeats every bound upstream of it. Blocking is right when records must be kept and the sender can wait.

> [!question] Problem 4: The two-second stall  
> A server can complete 1000 requests/s and receives 800/s. Its FIFO queue is unlimited. Clients time out after 200 ms and retry up to 3 times. The server stalls for 2 s and then returns to full speed.
>
> 1. Why might it stay broken after the stall ends?
> 2. You add deadline expiry and a 10% retry budget. Why can it recover now?
> 3. Later, capacity falls to 700/s. Unqueued latency is 20 ms and the queueing-delay target is 30 ms. About what concurrency limit should an adaptive limiter settle around?

> [!check]- Answer & Why
>
> 1. The stall leaves at least $800 \times 2 = 1600$ requests queued. A new arrival waits about 1.6 s, far beyond 200 ms. Only about $\mu D = 1000 \times 0.2 = 200$ queued requests can be served in time. Retries can push arrivals toward $800 \times 4 = 3200$/s, so the queue grows while the server works on abandoned requests.
> 2. Expiry discards dead work cheaply. The budget holds arrivals to about $800 \times 1.1 = 880$/s, **below** the 1000/s capacity, so the backlog can drain. Expiry needs the server to know each request's deadline. A queue bound is still needed to protect memory.
> 3. $R(W_0 + T) = 700 \times (0.020 + 0.030) = $ **35**. Expect a sawtooth around it. The excess is now rejected, because a retry budget alone cannot fix first-time arrivals exceeding capacity.
>
> **Why:** removing the trigger does not remove the feedback loop. Without any retries, the 1600 backlog would have cleared in $1600/200 = 8$ s.

### Novel Transfer Challenge

> [!question] The hospital lab morning rush  
> This is a simplified, made-up lab. Two analysers each process one blood sample per minute. Samples normally arrive at 1.5/min, but for a two-hour morning rush they arrive at 3/min. A sample is unusable 60 minutes after it is drawn. If a ward has no result after 45 minutes, it draws a new sample and sends that too. The lab's sample rack is very large, and staff say this means "we never turn anything away."
>
> 1. Without redraws, what is the backlog at the end of the rush, and how long does it take to clear?
> 2. Why do redraws and spoiled samples make this worse?
> 3. Design a policy: what limit, where is it enforced, and what happens to old samples?
> 4. One analyser breaks. What must change?

> [!check]- Answer & Why
>
> 1. The backlog grows by $3 - 2 = 1$/min for 120 minutes, giving **120 samples**. At the end of the rush, a new sample waits about $120/2 = 60$ minutes. Clearing takes $120 / (2 - 1.5) = $ **240 minutes** after the rush.
> 2. Samples arriving after about minute 90 wait more than 45 minutes, so they trigger redraws. Each redraw adds an arrival while the original still sits in the rack. Running spoiled or duplicated samples uses analyser time and produces no useful result.
> 3. One reasonable design:
>    - **Limit:** $L = \lambda W = 2 \times 45 = 90$ samples at most. Choose about 80 for margin.
>    - **Where:** count every unfinished sample, including those in transit and on the analysers. Check the count **before the blood is drawn**. Wards defer non-urgent draws, which is backpressure to the source.
>    - **Old samples:** remove spoiled and superseded ones before they reach an analyser, and tell the ward.
>    - **Redraws:** cap them, and let a ward see that its sample is still queued so it does not redraw blindly.
>    - **Urgent samples:** reserve room or give them priority. The simple FIFO waiting estimate then no longer holds for routine samples, so check their waits separately.
> 4. $\mu$ falls to 1/min, below even normal arrivals. A limit of 80 now means an 80-minute wait, so cut it to about 40, ideally by adjusting from measured turnaround time. Since $1.5 > 1$, work must also be deferred or sent elsewhere for as long as the fault lasts.
>
> **Why:** a large rack is an unbounded queue in practice. A limit does not create analyser capacity. It makes the excess wait where it can do so safely, before a perishable sample exists.
