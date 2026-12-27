## Autopsy of an Unbounded-Channel OOM

### Advance Organizer

In Chapter 2 you read a memory trace that ended in an OOM kill (the kernel terminating a process to reclaim memory). This unit explains one cause of such a trace, and lets you **calculate the time of death before it happens**.

The patient is `ingestd`, a backend with one network thread and a few worker threads. The network thread hands each request to the workers through a **channel**, which is a queue between threads. This channel is **unbounded**, meaning the code sets no limit on how many items it holds. The thread that adds items is called the **producer**.

```c
struct job { struct job *next; size_t len; char *headers; char *body; };

/* producer: the network thread runs this once per request */
void enqueue(struct queue *q, struct job *j) {
    j->next = NULL;
    pthread_mutex_lock(&q->lock);
    if (q->tail) q->tail->next = j;
    else         q->head = j;
    q->tail = j;               /* never asks how long the list already is */
    pthread_mutex_unlock(&q->lock);
}
```

The list updates are correctly protected by the mutex, and each job is freed after a worker finishes it. Yet the kernel log (abridged, illustrative) ends like this:

```text
Memory cgroup out of memory: Killed process 4127 (ingestd) anon-rss:1952980kB
```

`anon-rss` is resident memory that is not backed by a file, such as your `malloc`'d data once it has been written to. No race and no leak is needed to produce this line.

> [!question] Entry Prediction  
> `ingestd` receives 1,200 requests per second. Its workers can finish 800 per second. Each unfinished request holds 20 KB. With an empty queue the process uses 400 MB, and it is killed at 2,000 MB. (Here 1 KB = 1,000 bytes and 1 MB = 1,000,000 bytes.)
>
> When is it killed after the overload starts?
>
> - A. About 67 seconds
> - B. About 200 seconds
> - C. About 250 seconds
> - D. Never, because the queue holds the extra work until the workers catch up
>
> Commit to one, and write down the arithmetic you used.

> [!check]- Answer & Why  
> **B, 200 seconds.** Only the 400 requests per second that are *not* finished pile up, which is 8 MB per second. The memory left to fill is 2,000 − 400 = 1,600 MB, and 1,600 / 8 = 200 s.
>
> - **A** counts all 1,200 arrivals as piling up and forgets that workers remove 800.
> - **C** forgets that 400 MB was already in use.
> - **D** assumes the workers get a chance to catch up. While 1,200 keep arriving each second, they never do.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one second in the life of the queue

During one second of overload, 1,200 jobs enter and 800 are finished and freed. So 400 jobs are left over. The next second starts with those 400 already there and adds 400 more.

Each leftover job keeps its memory:

| Part of one unfinished job | Bytes |
| --- | --- |
| Copy of the request body | 16,384 |
| Parsed headers | 3,520 |
| `struct job` | 32 |
| Allocator bookkeeping and rounding (assumed) | 64 |
| **Total** | **20,000** |

These bytes are written to, so they are resident, not merely reserved virtual memory.

#### Representational: where the difference goes

```mermaid
flowchart LR
    P["Network thread"] -->|"1,200 jobs/s enter"| Q["Backlog: unfinished jobs"]
    Q -->|"800 jobs/s finish"| D["Done and freed"]
    Q -->|"each job holds 20 KB"| M["Process memory"]
    M -->|"reaches 2,000 MB"| K["OOM kill"]
```

| Seconds of overload | Total arrived | Total finished | Backlog | Resident memory |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 400 MB |
| 50 | 60,000 | 40,000 | 20,000 | 800 MB |
| 100 | 120,000 | 80,000 | 40,000 | 1,200 MB |
| 150 | 180,000 | 120,000 | 60,000 | 1,600 MB |
| 200 | 240,000 | 160,000 | 80,000 | **2,000 MB, killed** |

#### Abstract: three ideas and one rule

**1. Arrival rate versus service rate.** The **arrival rate** $\lambda$ ("lambda") is how many items enter per second. The **service rate** $\mu$ ("mu") is how many items per second the workers can finish *while they always have work waiting*.

**2. Backlog is an accumulating stock.** A **rate** is measured per second. A **stock** is an amount present right now. The backlog $B$ is the stock of items that have entered and not yet finished, including those a worker is processing. It obeys a conservation rule:

$$
B = B_0 + \text{arrived} - \text{finished}
$$

Here $B_0$ is the backlog when you start the clock. With steady rates over $t$ seconds:

$$
B(t) = \max\big(0,\; B_0 + (\lambda - \mu)\,t\big)
$$

The $\max$ is there because a queue cannot hold fewer than zero items.

**3. Memory per queued item.** Call it $b$, in bytes. If $M_{\text{base}}$ is the memory used with an empty queue, then while the backlog grows:

$$
M(t) = M_{\text{base}} + b \cdot B(t)
$$

**Time of death.** Set $M(t)$ equal to the limit $M_{\text{limit}}$ and solve for $t$. This is valid only when $\lambda > \mu$:

$$
t_{\text{kill}} = \frac{M_{\text{limit}} - M_{\text{base}} - b\,B_0}{b\,(\lambda - \mu)}
$$

The top is the memory still free. The bottom is the number of bytes by which that free memory shrinks each second.

#### Worked example: measure, then predict

You are watching a live `ingestd` and do not know $b$.

| Step | Action | Why this step |
| --- | --- | --- |
| 1 | Read counters: 1,200 arrive and 800 finish per second, with jobs always waiting. So $\lambda=1200$, $\mu=800$. | $\mu$ is visible only while workers never run out of work. With an empty queue, the finish rate just mirrors arrivals. |
| 2 | At $t=20$ s: backlog 8,000, memory 560 MB. At $t=70$ s: backlog 28,000, memory 960 MB. | Two samples separate what grows from what was already there. |
| 3 | $b = 400\text{ MB} / 20{,}000 = 20$ KB | Extra bytes divided by extra items gives the cost of one item. |
| 4 | Free memory at $t=70$: $2000 - 960 = 1040$ MB | Only the remaining memory matters from now on. |
| 5 | Growth: $400 \times 20$ KB $= 8$ MB/s | This converts items per second into bytes per second. |
| 6 | $1040 / 8 = 130$ s more, so death at $t = 200$ s | This agrees with the table above. |

Step 3 is also a diagnostic check. A heap snapshot diff should show that the growth sits in the job allocations. If it sits elsewhere, the backlog is not your whole explanation.

> [!question] Faded Example  
> A second service has $\lambda = 5{,}000$/s, $\mu = 4{,}200$/s, $b = 4$ KB, an empty-queue footprint of 300 MB, a limit of 1,260 MB and $B_0 = 0$.
>
> 1. Backlog growth per second: $5{,}000 - 4{,}200 = 800$ items/s
> 2. Memory growth per second: ______
> 3. Free memory: ______
> 4. Time of death: ______
> 5. Backlog at death: ______

> [!check]- Answer & Why  
> 2. $800 \times 4{,}000 = 3.2$ MB/s, because only the unfinished items keep memory.  
> 3. $1{,}260 - 300 = 960$ MB, because the baseline is not available to the queue.  
> 4. $960 / 3.2 = 300$ s.  
> 5. $800 \times 300 = 240{,}000$ items. Cross-check: $240{,}000 \times 4$ KB $= 960$ MB, exactly the free memory.

### First-Principles Mechanism & Misconceptions

#### Why the backlog behaves this way

An item leaves the queue only when a worker finishes it. A longer queue does not give a worker more CPU time or shorten its critical section (the code it runs while holding the lock). So in this model, $\mu$ does not rise as $B$ rises.

A bathtub helps: the tap is $\lambda$, the drain is $\mu$, and the water level is $B$. **The analogy breaks in one place.** A fuller tub drains somewhat faster because of water pressure. A fuller queue does not make your workers faster.

The kill is the **symptom**. The **root cause** is $\lambda > \mu$ lasting long enough, combined with a queue that lets the difference pile up.

#### Misconception 1: "A larger queue fixes overload"

> [!question] Predict  
> Operations raises the memory limit from 2,000 MB to 4,000 MB so the queue can grow larger. With the same rates, what happens to the time of death? How long would a request arriving just before death have to wait for its turn?

> [!check]- Answer & Why  
> **Refute:** the process still dies, at $(4000 - 400)/8 = 450$ s.
>
> The backlog is then 180,000 jobs. If workers take jobs in arrival order, a new job waits behind all of them: $180{,}000 / 800 = 225$ s, compared with 100 s at the old limit.
>
> **Repair:** extra room changes *when* memory runs out, not *how fast* it fills. It buys time and lets waiting grow longer.

**Boundary condition:** extra room does save you if the overload *ends* before the memory runs out. A 150-second overload kills nothing at these rates. A larger queue can absorb a temporary excess, but not a permanent one.

#### Misconception 2: "The backlog will drain once the spike eases"

> [!question] Predict  
> After 100 s at $\lambda = 1{,}200$, the backlog is 40,000. Traffic then falls to 1,000 per second, a clear drop on the dashboard. With $\mu = 800$, what does the backlog do next?

> [!check]- Answer & Why  
> **Refute:** it keeps rising, by $1{,}000 - 800 = 200$ per second. Free memory is $2{,}000 - 1{,}200 = 800$ MB and shrinks at 4 MB/s, so death comes 200 s later, at $t = 300$ s.
>
> **Repair:** "less traffic than before" does not matter. The test is whether $\lambda$ is now below $\mu$.

The graph shows the four possible futures from that same point.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 320" role="img" aria-label="(svg_diagram) Backlog over time for four arrival rates after 100 seconds" style="width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>(svg_diagram) Backlog over time with service rate 800 jobs per second</title>  
 <text x="70" y="16" fill="currentColor">(svg_diagram) Backlog vs seconds, μ = 800/s</text>  
 <line x1="70" y1="270" x2="620" y2="270" stroke="currentColor" />  
 <line x1="70" y1="270" x2="70" y2="30" stroke="currentColor" />  
 <line x1="70" y1="30" x2="620" y2="30" stroke="`#d9480f`" stroke-dasharray="6 4" />  
 <text x="78" y="46" fill="`#d9480f`">memory limit (80,000 jobs)</text>  
 <line x1="250" y1="270" x2="250" y2="150" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
 <polyline points="70,270 250,150" fill="none" stroke="`#e03131`" stroke-width="3" />  
 <line x1="250" y1="150" x2="430" y2="30" stroke="`#e03131`" stroke-width="3" />  
 <line x1="250" y1="150" x2="610" y2="30" stroke="`#f08c00`" stroke-width="3" />  
 <line x1="250" y1="150" x2="610" y2="150" stroke="`#1c7ed6`" stroke-width="3" />  
 <line x1="250" y1="150" x2="610" y2="270" stroke="`#2f9e44`" stroke-width="3" />  
 <text x="140" y="200" fill="currentColor">λ = 1,200</text>  
 <text x="355" y="62" text-anchor="end" fill="currentColor">stays 1,200: dies at 200 s</text>  
 <text x="472" y="100" fill="currentColor">1,000: dies at 300 s</text>  
 <text x="480" y="143" fill="currentColor">800: stuck</text>  
 <text x="480" y="208" fill="currentColor">600: drains</text>  
 <text x="62" y="274" text-anchor="end" fill="currentColor">0</text>  
 <text x="62" y="154" text-anchor="end" fill="currentColor">40k</text>  
 <text x="62" y="34" text-anchor="end" fill="currentColor">80k</text>  
 <text x="70" y="288" text-anchor="middle" fill="currentColor">0</text>  
 <text x="250" y="288" text-anchor="middle" fill="currentColor">100</text>  
 <text x="430" y="288" text-anchor="middle" fill="currentColor">200</text>  
 <text x="610" y="288" text-anchor="middle" fill="currentColor">300</text>  
 <text x="345" y="308" text-anchor="middle" fill="currentColor">seconds</text>  
</svg>

Draining happens only when $\mu > \lambda$, and it takes $B / (\mu - \lambda)$ seconds. At $\lambda = 600$, that is $40{,}000 / 200 = 200$ s. At $\lambda = 800$ the backlog stays at 40,000 for as long as the rates match.

#### What the model assumes

- **Steady rates.** If a rate changes, split time into phases and carry $B$ from one phase into the next.
- **Open-loop load.** Senders keep sending without waiting for replies. In a closed-loop test, each client waits for its reply, which limits the backlog and can hide this failure.
- **One memory limit, no swap.** A container limit is enforced by a *cgroup* (the kernel's resource accounting group), which also counts file cache and some kernel memory. The model assumes job memory dominates the growth.
- **Memory may not fall as the queue drains.** The allocator can keep freed pages resident for reuse.

#### What dies with the process

At the kill, 80,000 unfinished jobs exist only in that process's memory, so they are lost. TCP may already have acknowledged their bytes to the senders. That acknowledgement means the receiving kernel took the bytes, **not** that your application processed the request.

### Contrasting Cases

All cases start with 1,600 MB free.

| Case | Rates | What accumulates | Outcome |
| --- | --- | --- | --- |
| **A. Large items** | $\lambda=1200$, $\mu=800$ | 400 jobs/s × 20 KB = 8 MB/s | Dies in 200 s |
| **B. Small items** | $\lambda=1200$, $\mu=800$ | 400 jobs/s × 200 B = 80 KB/s | Dies in 20,000 s (about 5.6 hours) |
| **C. More workers, lock-bound** | $\lambda=1200$, $\mu$ stays 800 | Same as A | Still dies in about 200 s |
| **D. Non-example: a leak** | $\lambda=600$, $\mu=800$ | Backlog stays 0; each finished request leaks 2 KB, so 1.2 MB/s | Dies in about 1,333 s, but **not** from backlog |

- **A versus B:** both have the same overload. A 10-minute load test of B adds only 48 MB and can easily pass as healthy. Watch the backlog, not only memory.
- **A versus C:** "lock-bound" means one lock already limits how many jobs finish per second. Extra threads wait for that lock, so $\mu$ does not rise. Their stacks also use some memory.
- **A versus D:** memory climbs in both. In A it follows the backlog and the jobs are still reachable and due to be freed. In D it follows finished requests, and the memory is never freed.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Write the expressions for backlog, memory and time of death. For the last one, say when it does not apply.

> [!check]- Answer & Why  
> $B(t)=\max(0, B_0+(\lambda-\mu)t)$, because a stock changes by what enters minus what leaves and cannot be negative.
>
> $M(t)=M_{\text{base}}+b\,B(t)$ while growing, because each unfinished item holds $b$ bytes.
>
> $t_{\text{kill}}=(M_{\text{limit}}-M_{\text{base}}-bB_0)/(b(\lambda-\mu))$. It does not apply when $\lambda \le \mu$, since the backlog is then not growing and cannot by itself fill the remaining memory.

> [!question] 2. Discrimination  
> Two services each gain 3 MB of resident memory per second.
>
> - **X:** 1,000 requests/s arrive, 1,000 finish, and the backlog stays near zero.
> - **Y:** 1,000 requests/s arrive, 850 finish, and the backlog rises by 150 per second.
>
> Diagnose each, and give the per-item or per-request memory figure.

> [!check]- Answer & Why  
> **X is not a backlog problem.** Nothing is piling up in the queue. A leak or other retained growth of about 3 KB per request is a hypothesis to test with a heap snapshot diff.
>
> **Y fits backlog growth:** $b = 3 \text{ MB} / 150 = 20$ KB per queued item. A snapshot diff showing the growth in job allocations would confirm it.
>
> The same memory slope has different causes, so memory alone cannot separate them.

> [!question] 3. Novel transfer  
> A thumbnail service uses 500 MB when idle and is killed at 4,000 MB. Each unfinished image holds 2.5 MB. Workers finish 40 per second. Arrivals are 50 per second for the first 60 s, then jump to 90 per second.
>
> When is it killed? What would happen if arrivals instead fell to 30 per second at $t=60$?

> [!check]- Answer & Why  
> **Phase 1:** $10 \times 60 = 600$ images, holding 1,500 MB, so memory is 2,000 MB.
>
> **Phase 2:** growth is $50 \times 2.5 = 125$ MB/s with 2,000 MB free, giving 16 s. It dies at **$t = 76$ s**. The backlog carries across phases, which is why you cannot apply the second rate from an empty queue.
>
> **If arrivals fall to 30:** the backlog drains at 10 per second and empties 60 s later, at $t=120$ s. No kill occurs. Resident memory may stay near 2,000 MB if the allocator keeps the freed pages.

> [!question] 4. Spiral link: autopsy discipline  
> In the `ingestd` incident, off-CPU profiling shows workers mostly blocked on one mutex. There are 4 workers, each job takes 5 ms in total, and 1.25 ms of that holds the mutex. A teammate proposes 8 workers. Write the diagnosis: symptom, cause of the growth, verdict on the proposal and a confirming experiment.

> [!check]- Answer & Why  
> **Symptom:** resident memory rises until the OOM kill.
>
> **Cause of the growth:** arrivals (1,200/s) exceed service (800/s). The lock alone permits at most $1 / 0.00125 = 800$ jobs/s.
>
> **Verdict:** 8 workers will not raise that ceiling. More threads add waiters, not finished jobs.
>
> **Experiment:** run a thread-count sweep under the same offered load and confirm that $\mu$ stays flat. Then shorten the critical section, measure $\mu$ again, and check that the backlog slope equals $\lambda-\mu$. The target is $\mu > \lambda$, with some way to drain what has already piled up.

### Retention Anchors

**Primitives**

- $\lambda$: items entering per second.
- $\mu$: items the workers can finish per second when work is always waiting.
- $B$: unfinished items present now.
- $b$: bytes held by each one.

**Causal edges**

- $\lambda > \mu$ → backlog grows by $\lambda-\mu$ per second → memory grows by $b(\lambda-\mu)$ per second → OOM kill when free memory is used up.
- $\lambda = \mu$ → backlog holds where it is.
- $\lambda < \mu$ → backlog drains at $\mu-\lambda$ per second until empty.

**Refuted misconceptions**

- "A larger queue fixes overload." It delays the kill and allows longer waits.
- "The backlog drains once traffic eases." It drains only if arrivals drop **below** the service rate.
