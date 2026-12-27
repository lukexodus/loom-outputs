## Trace a Stalled Event Loop

### Advance Organizer

Chapter 6 asks which thread runs which piece of work, and when. You have seen threads wait on a lock (ch03) and work pile up when it arrives faster than it is served (ch05). This unit looks at the simplest scheduler, **one thread serving one line of work**.

It solves a specific puzzle: a server's own timer says a request took 2 ms, but the client says it took 47 ms.

Four terms before we start:

- **Event:** a piece of work that has arrived, here one request. It is **ready** when it can be worked on now.
- **Handler:** the function that deals with one event.
- **Queue:** a line of waiting events. Ours is first in, first out (FIFO).
- **Tail:** the slowest few percent of requests, summarized by a high percentile such as p99.

**Refresher (ch00.it02):** a thread is Running (on a core), Runnable (waiting for a core) or Blocked (waiting for something else).  
**Refresher (ch05.it02):** Little's Law, $L = \lambda W$, says average items in the system equals arrival rate times average time in the system.

> [!question] Entry Prediction  
> One thread serves 100 requests, one arriving every 5 ms. Each needs 2 ms of handler time, except request 5, which needs 50 ms. Write down your answers to both:
>
> 1. How many requests take longer than 2 ms from arrival to reply?
> 2. What is the p99 latency?

> [!check]- Answer & Why  
> **16 requests** are slowed, and **p99 is 47 ms**. The common guess is "one request, the slow one". That counts only the time each request *works* and misses the time it *waits for the thread*. The trace below derives both numbers.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the incident

A service answers `/price` (cheap) and `/report` (expensive) on one thread. Network time is ignored throughout.

```
request  path      client latency   handler timer
R4       /price          2 ms            2 ms
R5       /report        50 ms           50 ms
R6       /price         47 ms            2 ms
R7       /price         44 ms            2 ms
R8       /price         41 ms            2 ms
```

The handler timer starts when the handler starts. R6's timer is honest: its code ran for 2 ms. The other 45 ms passed **before its handler began**.

#### A picture of one worker

Imagine a café with one waiter. Taking an order is quick, so the waiter moves smoothly between many tables. Then one order requires grinding coffee by hand, and the waiter will not stop until it is done. Every other table waits, even one that only wants the bill.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A lone waiter grinds coffee by hand with his back to the room while several guests wait and order slips line up on the counter.](Attachments/ch06_it01_v1.jpg)
*While the only waiter grinds, even the smallest request waits its turn.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

**Mapping:** the waiter is the thread, each visit to a table is a handler, and the order slips are the queue. **Where it breaks:** a real waiter might glance round, notice an urgent table and pause. Our thread cannot switch to another event until the current function returns. Also, you can *see* waiting guests, while a waiting event has no thread of its own and so appears in no thread profile.

#### Representational: draw the time

The first 100 ms of the incident:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) One 50 ms handler delays the requests behind it</title>  
<text x="10" y="24" font-size="14">(svg_diagram) Arrivals, the one loop thread, and waiting time</text>  
<text x="10" y="58">arrivals</text>  
<path d="M90 45V65 M120 45V65 M150 45V65 M180 45V65 M210 45V65 M240 45V65 M270 45V65 M300 45V65 M330 45V65 M360 45V65 M390 45V65 M420 45V65 M450 45V65 M480 45V65 M510 45V65 M540 45V65 M570 45V65 M600 45V65 M630 45V65 M660 45V65" stroke="currentColor" stroke-width="1.5" fill="none" />  
<text x="10" y="102">loop thread</text>  
<g stroke="currentColor" fill="currentColor" fill-opacity="0.25">  
<rect x="90" y="84" width="12" height="28" />  
<rect x="120" y="84" width="12" height="28" />  
<rect x="150" y="84" width="12" height="28" />  
<rect x="180" y="84" width="12" height="28" />  
<rect x="210" y="84" width="300" height="28" />  
<rect x="510" y="84" width="180" height="28" />  
</g>  
<path d="M522 84V112 M534 84V112 M546 84V112 M558 84V112 M570 84V112 M582 84V112 M594 84V112 M606 84V112 M618 84V112 M630 84V112 M642 84V112 M654 84V112 M666 84V112 M678 84V112" stroke="currentColor" fill="none" />  
<text x="360" y="102" text-anchor="middle">R5: one handler, 50 ms</text>  
<text x="600" y="78" text-anchor="middle">R6 to R20, back to back</text>  
<g stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" fill="none">  
<path d="M240 145H510" />  
<path d="M360 175H558" />  
<path d="M510 205H618" />  
</g>  
<rect x="510" y="138" width="12" height="14" />  
<rect x="558" y="168" width="12" height="14" />  
<rect x="618" y="198" width="12" height="14" />  
<text x="10" y="149">R6</text>  
<text x="10" y="179">R10</text>  
<text x="10" y="209">R15</text>  
<text x="375" y="140" text-anchor="middle">waits 45 ms, then runs 2 ms</text>  
<text x="459" y="170" text-anchor="middle">waits 33 ms</text>  
<text x="564" y="200" text-anchor="middle">waits 18 ms</text>  
<path d="M90 230H690 M90 225V235 M210 225V235 M510 225V235 M690 225V235" stroke="currentColor" fill="none" />  
<text x="90" y="250" text-anchor="middle">0</text>  
<text x="210" y="250" text-anchor="middle">20</text>  
<text x="510" y="250" text-anchor="middle">70</text>  
<text x="690" y="250" text-anchor="middle">100 ms</text>  
</svg>

Dashed lines are waiting and solid blocks are running. While R5 runs, arrivals keep coming at the same pace and nothing leaves.

#### Worked Example: compute every completion time

**Step 1: find when each handler can start.** It needs two things: its event has arrived, *and* the thread has finished the previous handler. So the start is the later of the two.

**Step 2: add the handler's duration** to get the finish. Nothing interrupts it in favor of another event.

**Step 3: subtract the arrival time** to get latency, which is what the client feels.

| Request | Arrives | Starts | Finishes | Waited | Latency |
| --- | --- | --- | --- | --- | --- |
| R1 | 0 | 0 | 2 | 0 | 2 |
| R4 | 15 | 15 | 17 | 0 | 2 |
| **R5** | 20 | 20 | **70** | 0 | **50** |
| R6 | 25 | 70 | 72 | 45 | 47 |
| R7 | 30 | 72 | 74 | 42 | 44 |
| R8 | 35 | 74 | 76 | 39 | 41 |
| R20 | 95 | 98 | 100 | 3 | 5 |
| R21 | 100 | 100 | 102 | 0 | 2 |

**Why the staircase falls by 3 ms:** during the backlog, a request finishes every 2 ms while a new one arrives every 5 ms. Each later arrival therefore waits 3 ms less than the one before.

**Step 4: take percentiles by sorting.** We use the nearest-rank rule: the p-th percentile is the value at position $\lceil pN/100 \rceil$ in the ascending list ($\lceil\ \rceil$ means round up).

Of 100 latencies, 84 equal 2 ms. The other 16 are $5, 8, 11, \dots, 47, 50$ and occupy positions 85 to 100.

| Measure | Without the stall | With the stall |
| --- | --- | --- |
| p50 | 2 ms | 2 ms |
| p90 | 2 ms | 20 ms |
| p95 | 2 ms | 35 ms |
| p99 | 2 ms | 47 ms |
| mean | 2 ms | 6.08 ms |

**Step 5: check it against load.** The thread was busy $99 \times 2 + 50 = 248$ ms out of 500 ms, about **50% utilization**. Little's Law gives $L = 200/\text{s} \times 0.00608\ \text{s} \approx 1.2$ requests in the system on average. Yet at $t = 65$ ms there are 10. Calm averages can hide a sharp pile-up.

#### Abstract: the rule

For event $i$ with arrival $a_i$, handler duration $d_i$, start $s_i$ and finish $f_i$, taken in arrival order:

$$
s_i = \max(a_i,\ f_{i-1}), \qquad f_i = s_i + d_i
$$

$$
\text{latency}_i = f_i - a_i = \underbrace{(s_i - a_i)}_{\text{waiting}} + \underbrace{d_i}_{\text{own work}}
$$

A long $d_i$ appears once as *own work*, then again inside the *waiting* of every request queued behind it.

---

### First-Principles Mechanism & Misconceptions

#### The three new ideas

An **event loop** is a single thread that repeatedly takes the next ready event and calls its handler:

```c
for (;;) {
    struct event ev = queue_pop(&ready);  /* oldest first; waits if empty */
    ev.handler(&ev);                      /* loop resumes only on return */
}
```

`queue_pop` and `struct event` are assumed here. How events get into the queue is a later topic.

**Run-to-completion** means that once a handler starts, this loop starts no other handler until that one returns.

**Head-of-line blocking** means the item at the front of a line holds up everything behind it, however little those items need.

```mermaid
flowchart LR
    A[New events arrive] --> Q[FIFO queue of ready events]
    Q -->|loop takes oldest| H[Handler runs on the only loop thread]
    H -->|returns| Q
    H -. while it runs, nothing is taken .-> Q
    A -. arrivals do not pause .-> Q
```

The causal chain: one thread has one point of execution → a function call keeps it until return → the next `queue_pop` cannot happen → arrivals accumulate → each queued event inherits the remaining time.

#### Misconception: "the loop runs many requests at once"

> [!question] Predict  
> A dashboard shows 10 requests "in progress" at $t = 65$ ms. You take a stack sample of the loop thread at that instant. How many request handlers appear on its stack?

> [!check]- Answer & Why  
> **Exactly one:** R5's. A thread has one stack and executes one place in the code at a time. The other nine are entries in the queue. None of their handler code has started.

**Refute:** if the 10 requests were executing simultaneously, R6 would have finished near $t = 27$. It finished at $t = 72$.

**Repair:** many requests can be **in the system** at once (their lifetimes overlap), but **at most one handler executes** on the loop at any instant. A loop can still serve many connections because most are quiet at any moment, and a quiet connection costs no handler time.

#### Boundary conditions

- **The operating system can still interrupt.** A context switch may take the loop thread off its core. The handler resumes later, but no other handler from this loop runs in the gap. Run-to-completion is a promise about handlers, not about owning a core.
- **More cores alone do not help.** A single loop thread can use only one at a time.
- **A label does not shorten work.** Marking a function `async`, in languages that have the keyword, does not by itself split a long computation or a blocking call inside it.
- **A backlog drains only if handlers outpace arrivals.** With one arrival every 5 ms and every handler taking 6 ms, the wait grows for as long as that load lasts.
- **One FIFO is a simplification.** Real event loops may keep several queues and pick among them in a more complex order. One thread still runs one handler at a time.
- **A benefit:** two handlers on the same loop never overlap, so data touched *only* by them needs no mutex, provided each handler leaves it consistent before returning.

#### How many requests does one stall hit?

Suppose the slow handler takes $D$, starts on an empty queue, and is followed by requests spaced $T$ apart, each needing $d < T$. The number of requests with raised latency, including the slow one, is

$$
N_{\text{slowed}} = \left\lceil \frac{D - d}{T - d} \right\rceil = \left\lceil \frac{50-2}{5-2} \right\rceil = 16
$$

#### Finding it in a real service

A CPU flame graph of this 500 ms window gives `/report` a width of $50/248 \approx 20\%$ of on-CPU samples. **Width shows total time, not the longest single run.** Twenty-five separate 2 ms calls would look just as wide but block for at most 2 ms each.

To confirm the hypothesis:

1. Record three timestamps per request: arrival, handler start, handler finish. Stamp arrival when the request reaches the server, not when the loop gets to it, or the wait vanishes from your data.
2. Look for the signature: large `start − arrival`, small `finish − start`, and a long handler just before.
3. Run a confirming experiment: replace the `/report` work with a 2 ms stand-in under the same open-loop load. The `/price` tail should fall.

---

### Contrasting Cases

| Case | Slow step | Request spacing | Next `/price` latency | Requests slowed |
| --- | --- | --- | --- | --- |
| **A.** Loop, computation | 50 ms on-CPU | 5 ms | 47 ms | 16 |
| **B.** Loop, `fsync` | 50 ms Blocked | 5 ms | 47 ms | 16 |
| **C.** Loop, sparse traffic | 50 ms either way | 100 ms | 2 ms | 1 (itself) |
| **D.** Non-example: two threads, two free cores, no shared lock | 50 ms on one thread | 5 ms | 2 ms | 1 (itself) |

`fsync` is the call that waits until a file's written data has reached the storage device.

- **A vs B:** the timelines are identical, because the loop cannot take the next event in either. The evidence differs: A shows in a CPU profile, while B leaves the core idle and needs off-CPU profiling or syscall tracing.
- **A vs C:** a slow handler hurts others only if someone arrives behind it.
- **A vs D:** the second thread can take later requests while the first is busy. This protection disappears if every request needs a mutex that the slow one holds for 50 ms.

#### Faded Example

One loop, FIFO order. Times are in ms. The first two rows are done.

| Event | Arrives | Duration | Starts | Finishes | Latency |
| --- | --- | --- | --- | --- | --- |
| E1 | 0 | 4 | 0 | 4 | 4 |
| E2 | 3 | 30 | 4 | 34 | 31 |
| E3 | 6 | 4 | ? | ? | ? |
| E4 | 9 | 4 | ? | ? | ? |
| E5 | 40 | 4 | ? | ? | ? |

> [!question] Complete E3, E4 and E5  
> Then decide: can a request that was merely stuck behind the slow one have *higher* latency than the slow one itself?

> [!check]- Answer & Why
>
| Event | Starts | Finishes | Latency |
| --- | --- | --- | --- |
| E3 | 34 | 38 | 32 |
| E4 | 38 | 42 | 33 |
| E5 | 42 | 46 | 6 |
>
> **Yes.** E3 (32 ms) and E4 (33 ms) both exceed E2 (31 ms). They arrive close behind it, so they inherit almost all of its remaining time and also wait for each other. The request with the worst latency is therefore not necessarily the one that caused the problem.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a request whose handler takes 2 ms can have a latency of 47 ms. Write the start-time rule.

> [!check]- Answer & Why  
> $s_i = \max(a_i, f_{i-1})$. The handler cannot start until the thread returns from the previous one. R6 arrived at 25, the thread was free at 70, so it waited 45 ms and then ran for 2 ms. Its handler timer covered only those 2 ms.

> [!question] 2. Discrimination  
> Which log shows head-of-line blocking?
>
> - **Log X:** `/price` client latency 40 ms, handler timer 40 ms.
> - **Log Y:** `/price` client latencies 38, 34, 30 ms, handler timers all 1 ms.

> [!check]- Answer & Why  
> **Log Y.** The time is spent *before* the handler, and it shrinks steadily as a backlog drains. In Log X the time is *inside* the `/price` handler, so that handler is slow itself. It may go on to block others, but these rows do not show that it was blocked.

> [!question] 3. Novel transfer  
> A chat server runs one event loop. A message arrives every 4 ms and takes 1 ms. Across 200 messages, one handler also flushes a log with `fsync` and takes 25 ms in total. The queue is empty when it starts, and more than enough messages follow it.
>
> 1. How many messages are slowed?
> 2. What are p95 and p99?
> 3. A load tester sends one message, waits for the reply, then sends the next. What p99 does it report?

> [!check]- Answer & Why
>
> 1. $\lceil (25-1)/(4-1) \rceil = 8$. Their latencies are 25, 22, 19, 16, 13, 10, 7, 4 ms.
> 2. There are 192 values of 1 ms. **p95** is position 190, which is **1 ms**. **p99** is position 198, which is **19 ms**. Only 4% of messages were slowed, so p95 cannot see them.
> 3. **1 ms.** The tester stops sending during the stall, so no messages line up behind it. It records one 25 ms sample and 199 samples of 1 ms. This is coordinated omission: the measurement method removes the victims.

> [!question] 4. Spiral link (ch03.it01, ch00.it01)  
> How is a stalled event loop like a mutex convoy, and how does it differ? Why would reporting only the median of the 100-request incident mislead?

> [!check]- Answer & Why  
> **Alike:** one resource admits one user at a time. Handler duration plays the role of lock hold time, and queue wait plays the role of lock wait. A long hold builds a backlog.  
> **Different:** convoy waiters are threads, visible as Blocked in an off-CPU profile, and handing the lock between them can add context-switch cost. Loop waiters are queue entries with no thread, so you need timestamps to see them.  
> **Median:** p50 stays at 2 ms while p99 is 47 ms, because 84 of the 100 requests were unaffected.

---

### Retention Anchors

**Primitives**

- **Event loop:** one thread, take an event, call its handler, repeat.
- **Run-to-completion:** this loop starts nothing else until the handler returns.
- **Head-of-line blocking:** the front item's duration becomes everyone else's wait.

**Causal edges**

- Long handler → queue cannot drain → later requests wait → tail latency rises.
- On-CPU or Blocked, the loop thread is equally unavailable to the queue.
- Arrivals close behind a stall → more victims.
- `latency = waiting + own work`, so a handler timer alone misses the waiting.

**Refuted**

- ✗ "A single-threaded loop executes many requests at once." Many may be pending, but one handler executes.
- ✗ "Only the slow request is slow." Here one slow handler slowed 16 requests.
- ✗ "50% utilization means no queueing problem." The average was about 50%, and the queue still reached 10.
