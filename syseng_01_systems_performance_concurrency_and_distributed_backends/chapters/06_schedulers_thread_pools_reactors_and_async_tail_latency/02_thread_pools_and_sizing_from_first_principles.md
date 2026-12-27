## Thread Pools and Sizing from First Principles

### Advance Organizer

**Where you are.** Chapter 6, *Schedulers*. A scheduler here means the part of your service that decides **which thread runs which piece of work, and when**.

**Problem solved.** "How many threads should this service have?" is often answered by copying a number from another project. In this unit you derive it from measurements, and predict what breaks when it is wrong.

**Prerequisites in one sentence each:**

- **Why more threads can mean less throughput (ch03.it02):** if every task must pass through one lock, the lock's hold time caps throughput, and extra threads add contention overhead.
- **Little's Law (ch05.it02):** in a stable system, average items inside = arrival rate × average time inside, $L = \lambda W$.
- **Bounded blocking queue (ch05.it04):** a fixed-capacity queue guarded by a mutex and condition variables, where consumers sleep when it is empty and producers block or get rejected when it is full.

**Three new ideas:** bounded worker pool, CPU-bound vs I/O-bound work, and the pool-size estimate.

> [!question] Entry Prediction  
> A service runs on 8 cores. Requests arrive at 1,000 per second. Each needs **2 ms of computing** and **18 ms of waiting** for a remote database. The team uses 8 worker threads, "one per core", with a queue that holds 100 requests.
>
> Predict: (a) roughly how busy are the CPUs, and (b) what happens to the queue?

> [!check]- Answer & Why  
> **(a)** About **10%**. **(b)** It fills in under a fifth of a second and stays full.
>
> Each request occupies a worker for 20 ms, so 8 workers finish at most $8 / 0.020 = 400$ requests per second. Those 400 requests use only $400 \times 0.002 = 0.8$ cores. The CPUs are idle because the **workers** are all taken, mostly by requests that are waiting.

---

### Concrete-to-Abstract Model

#### Case: the server that creates one thread per connection

This C server calls `pthread_create` for every accepted connection. Each thread loops on `read`, handles requests, and exits when the client disconnects. The container has a 1 GiB memory limit. The trace is illustrative:

```plaintext
t(s)  open_conns  threads  on_CPU  VmSize     VmRSS
  0          40        41       1   0.4 GiB     74 MiB
 60         500       501       4   4.0 GiB    189 MiB
120        2000      2001       5  15.7 GiB    564 MiB
170        3400      3401       5  26.7 GiB    914 MiB
171   [kernel] oom-kill: container exceeded 1 GiB
```

Read it the way you read the RSS growth trace in ch02.it01:

- **VmSize (virtual)** grows by about 8 MiB per thread. That is address space reserved for each thread's stack, using a common Linux default. It is mostly not real memory.
- **VmRSS (resident)** grows by about 0.25 MiB per connection. This is real memory: the touched part of each stack plus a scratch buffer per thread. The kernel also spends memory on each thread and socket, which counts against the container and covers the rest of the gap to 1 GiB.
- **on_CPU** stays near 5. Almost every thread is off-CPU, blocked in `read`, waiting for a client to send something.

This is not a leak, because the memory would come back if clients disconnected. It is retained memory that grows with **the number of clients**, which you do not control.

#### The fix: a bounded worker pool

A **worker** is a thread whose job is to repeatedly take a task and run it. A **bounded worker pool** is a fixed number of workers, created once, that take tasks from a queue of fixed capacity.

The unit of work changes from *a connection* to *a request*. In this unit, assume each connection carries one complete request that is already there to read, so no worker sits waiting on a slow or silent client. The next unit deals with idle connections.

```c
/* From ch05.it04: bq_try_push returns 0 if full; bq_pop sleeps while empty. */
static void *worker(void *arg) {
    bq_t *q = arg;
    for (;;) {
        int fd = bq_pop(q);
        handle_request(fd);          /* read, compute, query DB, write */
        close(fd);
    }
    return NULL;
}

/* startup: NWORKERS is fixed, whatever the client count */
pthread_t tid[NWORKERS];
for (int i = 0; i < NWORKERS; i++)
    if (pthread_create(&tid[i], NULL, worker, &q) != 0) abort();

/* acceptor loop */
for (;;) {
    int fd = accept(listen_fd, NULL, NULL);
    if (fd < 0) continue;
    if (!bq_try_push(&q, fd)) {      /* full: fail fast */
        send(fd, "BUSY\n", 5, MSG_NOSIGNAL);   /* best effort */
        close(fd);
    }
}
```

```mermaid
flowchart LR
    C["Clients"] -->|"λ requests per second"| A["Acceptor thread"]
    A --> F{"Queue full?"}
    F -->|"yes"| R["Reply BUSY now"]
    F -->|"no"| Q["Queue, capacity K"]
    Q --> W["N workers, fixed"]
    W -->|"computing"| P["P cores"]
    W -->|"waiting"| D["Database, D concurrent queries"]
```

Memory held by the service is now limited by $N$ and $K$, not by how many clients show up.

#### CPU-bound vs I/O-bound

While a worker holds one task, its time splits into two parts:

| Symbol | Meaning | Uses a core? |
| --- | --- | --- |
| $C$ | computing (on-CPU) time | yes |
| $B$ | blocked time, waiting for a database, disk or network | no |
| $S = C + B$ | **service time**: how long the task occupies a worker |  |

The **blocking share** is $B/S$.

- **CPU-bound** work has a blocking share near 0. Examples: compression, image resizing, password hashing.
- **I/O-bound** work has a blocking share near 1. Example: a handler that mostly waits for a database.

This is a property you **measure**, not one you guess from a function's name. Wrap the handler with two clocks, at low load:

```c
struct timespec w0, w1, c0, c1;
clock_gettime(CLOCK_MONOTONIC, &w0);
clock_gettime(CLOCK_THREAD_CPUTIME_ID, &c0);
handle_request(fd);
clock_gettime(CLOCK_THREAD_CPUTIME_ID, &c1);
clock_gettime(CLOCK_MONOTONIC, &w1);
/* S = w1 - w0,  C = c1 - c0,  B = S - C */
```

Low load matters because at high load, time spent waiting for a core or a contended lock gets mixed into $B$. An off-CPU profile then tells you **what** $B$ is made of.

$S$ does **not** include time spent in the task queue. A queued task is not occupying a worker.

#### Why blocked time lets you use more workers than cores

Take 1 core and tasks with $C = 2$ ms and $B = 6$ ms. While one worker waits, another can compute.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 258" role="img" font-family="sans-serif" font-size="12">  
<title>Four workers keep one core busy (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="258" fill="`#ffffff`" />  
<text x="16" y="20" fill="`#111827`" font-size="13">Four workers keep one core busy (svg_diagram)</text>  
<text x="16" y="49" fill="`#111827`">Worker 1</text>  
<text x="16" y="77" fill="`#111827`">Worker 2</text>  
<text x="16" y="105" fill="`#111827`">Worker 3</text>  
<text x="16" y="133" fill="`#111827`">Worker 4</text>  
<text x="16" y="177" fill="`#111827`">The core</text>  
<g fill="`#e5e7eb`" stroke="`#9ca3af`">  
<rect x="96" y="34" width="512" height="22" />  
<rect x="96" y="62" width="512" height="22" />  
<rect x="96" y="90" width="512" height="22" />  
<rect x="96" y="118" width="512" height="22" />  
</g>  
<g fill="`#2563eb`">  
<rect x="96" y="34" width="64" height="22" />  
<rect x="352" y="34" width="64" height="22" />  
<rect x="160" y="62" width="64" height="22" />  
<rect x="416" y="62" width="64" height="22" />  
<rect x="224" y="90" width="64" height="22" />  
<rect x="480" y="90" width="64" height="22" />  
<rect x="288" y="118" width="64" height="22" />  
<rect x="544" y="118" width="64" height="22" />  
</g>  
<g fill="`#2563eb`" stroke="`#ffffff`" stroke-width="2">  
<rect x="96" y="160" width="64" height="26" />  
<rect x="160" y="160" width="64" height="26" />  
<rect x="224" y="160" width="64" height="26" />  
<rect x="288" y="160" width="64" height="26" />  
<rect x="352" y="160" width="64" height="26" />  
<rect x="416" y="160" width="64" height="26" />  
<rect x="480" y="160" width="64" height="26" />  
<rect x="544" y="160" width="64" height="26" />  
</g>  
<g fill="`#ffffff`" text-anchor="middle">  
<text x="128" y="177">W1</text>  
<text x="192" y="177">W2</text>  
<text x="256" y="177">W3</text>  
<text x="320" y="177">W4</text>  
<text x="384" y="177">W1</text>  
<text x="448" y="177">W2</text>  
<text x="512" y="177">W3</text>  
<text x="576" y="177">W4</text>  
</g>  
<g fill="`#111827`" text-anchor="middle">  
<text x="96" y="206">0 ms</text>  
<text x="224" y="206">4</text>  
<text x="352" y="206">8</text>  
<text x="480" y="206">12</text>  
<text x="608" y="206">16</text>  
</g>  
<rect x="96" y="226" width="14" height="14" fill="`#2563eb`" />  
<text x="116" y="238" fill="`#111827`">computing (2 ms)</text>  
<rect x="260" y="226" width="14" height="14" fill="`#e5e7eb`" stroke="`#9ca3af`" />  
<text x="280" y="238" fill="`#111827`">blocked, core is free (6 ms)</text>  
</svg>

Four workers fill the core exactly. With three, the core sits idle 2 ms in every 8. A fifth has no gap to fill. This picture assumes perfectly regular timing, which real traffic does not have.

#### The invariant: derive the pool size

**Step A: how many workers does the load need?** Apply Little's Law to the set of busy workers. Tasks arrive at $\lambda$ per second and each stays $S$ seconds, so the average number of busy workers is $\lambda S$. To leave **headroom** (spare capacity for bursts, avoiding the queueing-delay cliff), aim for a worker utilization $U_w$ of about 0.7 to 0.8:

$$
N_{\text{load}} = \frac{\lambda S}{U_w}
$$

**Step B: how many workers can the cores feed?** Each busy worker is computing a fraction $C/S$ of the time. With $N$ busy workers, about $N \cdot C/S$ want a core at once. Keep that within $P$ cores times a target CPU utilization $U_{cpu}$:

$$
N_{\text{cpu}} = P \cdot U_{cpu} \cdot \frac{S}{C} = P \cdot U_{cpu} \cdot \left(1 + \frac{B}{C}\right)
$$

This is the well-known sizing formula from *Java Concurrency in Practice* (Goetz et al.). It applies to C threads just as well.

**Step C: check the other ceilings.** Whatever $N$ you choose, throughput cannot exceed the smallest of:

$$
\lambda_{max} = \min\left(\frac{N}{S},\ \frac{P}{C},\ \frac{D}{B_{db}},\ \frac{1}{t_{lock}}\right)
$$

| Term | Ceiling |
| --- | --- |
| $N/S$ | workers |
| $P/C$ | cores |
| $D/B_{db}$ | downstream limit: $D$ concurrent queries, each taking $B_{db}$ |
| $1/t_{lock}$ | one global lock held $t_{lock}$ per task |

The downstream term assumes query time stays constant up to $D$. Verify that with a load test.

**The pool-size estimate:** choose $N$ at or above $N_{\text{load}}$ and, normally, at or below $N_{\text{cpu}}$. If $N_{\text{load}} > N_{\text{cpu}}$, the machine cannot carry the load at your targets. Reduce $C$, add cores, or reject work. A larger pool will not fix it.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the service from your prediction

Given $P = 8$, $\lambda = 1000$/s, $C = 2$ ms, $B = 18$ ms (all database), queue capacity $K = 100$.

**1. Service time.** $S = 2 + 18 = 20$ ms. Blocking share $= 90\%$.  
*Why:* $S$ is what one task costs in **worker** time.

**2. CPU feasibility first.** Cores busy $= \lambda C = 1000 \times 0.002 = 2$ of 8 (25%).  
*Why:* if this exceeded 8, no pool size would help, and you could stop here.

**3. Workers needed.** $\lambda S = 20$ busy on average. With $U_w = 0.75$, $N_{\text{load}} = 26.7$, so at least 27.  
*Why:* 20 workers would mean 100% utilization, where any burst piles up.

**4. CPU ceiling.** With $U_{cpu} = 0.8$: $N_{\text{cpu}} = 8 \times 0.8 \times 10 = 64$.  
*Why:* beyond this, a fully busy pool starts crowding the cores.

**5. Choose and check.** Pick $N = 32$. Capacity is $32 / 0.020 = 1600$/s. The database must allow at least 32 concurrent queries if every worker may be querying at once.

**6. Size the queue.** A full queue of 100 drains in $100 / 1600 \approx 63$ ms. That is the rough worst-case queue wait, so confirm it is acceptable.

**Predicted behaviour at other sizes** (steady arrivals, database not limiting):

| $N$ | Completed/s | Rejected/s | Cores busy | Resident memory for workers |
| --- | --- | --- | --- | --- |
| 8 | 400 | 600 | 0.8 | 2 MiB |
| 16 | 800 | 200 | 1.6 | 4 MiB |
| **32** | **1000** | **0** | **2.0** | **8 MiB** |
| 2000 | 1000 | 0 | 2.0 | up to 500 MiB |

**Too few** has a recognizable failure signature: idle CPU, full queue, rising rejections.

**Too many** looks harmless on a calm day, since the extra threads sleep in `bq_pop`. The cost is memory once they have been used, and lost protection. If the database slows down, 2,000 workers can all send it queries at once. A pool of 32 sends at most 32, and the queue fills and rejects instead.

**7. Confirm with an experiment.** Run an open-loop load test with a thread-count sweep (8, 16, 32, 64, 128). Compare completed rate, p99 latency and CPU against your predictions. A mismatch means a measurement or an assumption is wrong.

#### Faded step: your turn

> [!question] Size this service  
> $P = 4$ cores, $\lambda = 400$/s, $C = 5$ ms, $B = 15$ ms. Targets: $U_w = 0.8$, $U_{cpu} = 0.8$.
>
> 1. $S = 20$ ms (done for you).
> 2. Cores busy = ______
> 3. $N_{\text{load}}$ = ______
> 4. $N_{\text{cpu}}$ = ______
> 5. Your choice of $N$, and its capacity = ______
> 6. Predict completed rate, rejections and CPU if someone sets $N = 6$.

> [!check]- Answer & Why  
> 2. $400 \times 0.005 = 2$ cores (50%), so the load is feasible.  
> 3. $400 \times 0.020 / 0.8 = 10$. On average 8 workers are busy, and 2 more give headroom.  
> 4. $4 \times 0.8 \times (20/5) = 12.8$, so 12.  
> 5. Anything from 10 to 12. With 12, capacity is $\min(12/0.020,\ 4/0.005) = \min(600, 800) = 600$/s. The range is narrow because this work is much less I/O-bound than the worked example.  
> 6. Capacity is $6 / 0.020 = 300$/s. About 100/s are rejected once the queue fills, and CPU sits at $300 \times 0.005 = 1.5$ cores (38%).

#### Misconception repair

**"One thread per connection scales indefinitely."**

- *Why it feels right:* each thread's code is simple, and it works with 40 clients.
- *Where it breaks:* thread count follows client count. Idle clients still hold memory, and the trace ended in an OOM kill with only about 5 threads computing.
- *Replace it with:* threads are sized by **work in progress**, under a fixed bound. Connections are a different quantity.

**"More threads means more throughput."**

- *Why it feels right:* in the worked example, going from 8 to 32 workers took throughput from 400 to 1,000.
- *Where it breaks:* that worked only while $N/S$ was the smallest ceiling. Suppose each request also held one global mutex for 0.5 ms. Then nothing gets past $1/0.0005 = 2000$/s, whether you run 64 threads or 512. As in ch03.it02, extra contenders can form a convoy and push throughput **down**.
- *Replace it with:* more workers help only when workers are the bottleneck resource.

**"One pool size is correct for every workload."**

- *Why it feels right:* a default such as "twice the cores" is easy to remember.
- *Where it breaks:* on 8 cores, a pure computing task ($B = 0$) has $N_{\text{cpu}} \approx 8$ at full utilization. A task with $C = 1$ ms and $B = 99$ ms has $N_{\text{cpu}} = 800$. These differ by 100 times on the same machine.
- *Replace it with:* pool size is an output of $\lambda$, $C$, $B$, $P$ and downstream limits. When those change, recompute.

---

### Exit Check (Production & Transfer)

> [!question] 1. "The CPU is at 16%, so we have plenty of capacity"  
> An 8-core service has 16 workers. $\lambda = 800$/s, $C = 4$ ms, $B = 46$ ms, all of $B$ being database time. The service is rejecting most requests.
>
> (a) Explain causally why CPU is only 16%.  
> (b) How many workers would $U_w = 0.8$ call for?  
> (c) You then learn the database accepts only 25 concurrent queries. What changes?

> [!check]- Answer & Why  
> **(a)** $S = 50$ ms, so 16 workers complete at most $16/0.050 = 320$/s. Those use $320 \times 0.004 = 1.28$ cores, which is 16% of 8. Workers run out long before cores do. Low CPU is a symptom here, not evidence of spare throughput.
>
> **(b)** $800 \times 0.050 / 0.8 = 50$. This is within $N_{\text{cpu}} = 8 \times 0.8 \times 12.5 = 80$.
>
> **(c)** The database caps throughput at $25/0.046 \approx 543$/s. A pool of about 28 reaches that ceiling (25 querying plus about 2 computing, rounded up). A pool of 50 cannot exceed it, because the extra workers only wait for a query slot. To serve 800/s, each query must take at most $25/800 \approx 31$ ms, or the database must safely accept more concurrency. Also check headroom: meeting 31 ms exactly means running the database at 100%.

> [!question] 2. Transfer: two kinds of work, one pool  
> An 8-core service handles **lookups** ($\lambda = 2000$/s, $C = 1$ ms, $B = 4$ ms) and **reports** ($\lambda = 2$/s, $C = 1.5$ s, $B = 0.5$ s). A teammate computes $2000 \times 0.005 + 2 \times 2 = 14$ busy workers on average and proposes one pool of 20.
>
> Predict what goes wrong, then redesign.

> [!check]- Answer & Why  
> **What goes wrong.** The average hides two very different service times. Reports arrive in bursts, and each holds a worker for about 2 s. When several overlap, they take workers that lookups need. In a bad burst all 20 hold reports, and 5 ms lookups wait behind them for seconds. That is head-of-line blocking. Those reports would also want about $20 \times 0.75 = 15$ cores on an 8-core machine, stretching everything further.
>
> **Redesign: two pools, each with its own bounded queue.**
>
> - *Lookups:* 10 busy on average, so about 14 workers ($U_w \approx 0.7$). Capacity is 2,800/s.
> - *Reports:* 4 busy on average, so about 6 workers. Capacity is 3/s. Even with all 6 busy they demand about 4.5 cores, leaving room for the 2 cores lookups need.
>
> The report pool's size is now a **deliberate cap** on how much of the machine reports can take. Reject or defer reports when their small queue fills. The cores are still shared, so verify lookup p99 under a report burst.

---

### Retention Anchors

**Core primitives**

- **Bounded worker pool:** fixed $N$ threads plus a queue of fixed capacity $K$.
- **CPU-bound vs I/O-bound:** decided by the measured blocking share $B/(C+B)$.
- **Pool-size estimate:** $N_{\text{load}} = \lambda S / U_w$, checked against $N_{\text{cpu}} = P \cdot U_{cpu}(1 + B/C)$.

**Causal edges**

- More blocked time → each worker uses less core → more workers are useful.
- Too few workers → $N/S$ below $\lambda$ → queue fills → rejections while CPU is idle.
- Too many workers → more memory, more possible contention, and more load pushed downstream during a slowdown.
- Shared pool with mixed service times → slow tasks hold workers → fast tasks wait.

**Boundary conditions**

- The formulas use **averages**. Bursts need headroom and a load test.
- Measure $C$ and $B$ at low load, and keep queue wait out of $S$.
- A lock or a downstream limit can cap throughput below anything the pool size suggests.
- The estimate is a **starting hypothesis**. The thread-count sweep confirms or rejects it.
