## Threads on Cores: Running, Runnable, Blocked

### Advance Organizer

In "Latency, Throughput and Percentiles by Hand" you measured **how long** requests take. This unit asks **where that time goes**.

The problem it solves: a backend takes 34 ms to answer a request, yet its CPU graph is nearly flat. To explain that, you need to know what each thread is doing at every moment. Later work on profiling, locks and thread pools builds on this.

Terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Thread** | One independent path of execution in your program. Refresher: `pthread_create` starts one, `pthread_join` waits for it, and a mutex lets only one hold the lock at a time. |
| **Core** | Hardware that executes one thread at a time. Here it means what the operating system counts as a CPU (what `nproc` prints). |
| **Kernel** | The part of the operating system that handles your system calls and controls the hardware. |
| **Scheduler** | The part of the kernel that decides which thread gets which core. |

> [!question] Entry Prediction  
> A machine has **2 cores**. Four threads start at time 0.
>
> - **Case A:** each thread needs 10 ms of pure computation.
> - **Case B:** each thread calls `read` on its own socket, and each reply arrives 10 ms later. Processing the reply takes almost no time.
>
> When does the **last** thread finish in each case? Write down two numbers before opening the answer.

> [!check]- Answer & Why  
> **Case A: 20 ms.** There are 40 ms of computation and only 2 cores to do it, so at least 40 / 2 = 20 ms must pass. Four threads do not mean four things executing at once.
>
> **Case B: about 10 ms.** A thread waiting for a reply does not need a core. All four can wait at the same time, so their waits overlap.
>
> The thread count and core count are the same in both cases. What differs is **what the threads are doing**.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a slow handler

Each request gets its own thread and its own database socket. A shared mutex, `stats_lock`, protects some statistics.

```c
void *handle(void *arg) {
    struct req *r = arg;
    parse(r);                              /* 2 ms of computing   */
    pthread_mutex_lock(&stats_lock);
    write(r->db, r->query, r->qlen);
    read(r->db, r->reply, sizeof r->reply);/* reply takes 10 ms   */
    stats_record(r);                       /* takes almost 0 ms   */
    pthread_mutex_unlock(&stats_lock);
    render(r);                             /* 2 ms of computing   */
    return NULL;
}
```

The bug: the lock is held **across the database wait**.

Requests A, B and C arrive at time 0 on a 2-core machine. To keep the arithmetic clean, assume:

- Switching threads, `write`, lock and unlock take zero time.
- The whole reply arrives in one `read`.
- The scheduler starts A and B first.
- The mutex goes to whoever has waited longest. (Real pthread mutexes do not promise this order.)

#### Representational: mark every thread at every step

Each thread is in exactly one of three **thread states**:

- **Running:** executing on a core right now.
- **Runnable:** able to execute, but waiting for a core.
- **Blocked:** waiting for something else, such as a lock, arriving bytes or a timer. It could not use a core even if one were free.

<!-- tapestry-visual:start id=ch00.it02.v1 -->
> [!info]- Visual Pending (`ch00.it02.v1` — failed)
> *Two chairs means at most two threads Running; the side room uses no chair.*
> Run `loom weave visuals syseng_01_systems_performance_concurrency_and_distributed_backends` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch00.it02.v1 -->

In the picture, each **chair** is a core, the **bench** holds Runnable threads and the **side room** holds Blocked threads. The analogy breaks in two places. Nothing physically moves, since the kernel only updates its records. And the bench is not a strict first-come line, because the scheduler chooses who goes next.

Now the trace:

| Time (ms) | A | B | C | Busy cores |
| --- | --- | --- | --- | --- |
| 0–2 | Running (parse) | Running (parse) | **Runnable** | 2 |
| 2–4 | Blocked (read, holds lock) | Blocked (lock) | Running (parse) | 1 |
| 4–12 | Blocked (read, holds lock) | Blocked (lock) | Blocked (lock) | **0** |
| 12–14 | Running (render) | Blocked (read, holds lock) | Blocked (lock) | 1 |
| 14–22 | done | Blocked (read, holds lock) | Blocked (lock) | **0** |
| 22–24 | done | Running (render) | Blocked (read, holds lock) | 1 |
| 24–32 | done | done | Blocked (read, holds lock) | **0** |
| 32–34 | done | done | Running (render) | 1 |

Why each key step happens:

1. **0 ms:** three threads want cores but only two exist, so C is Runnable.
2. **2 ms:** A takes the lock, sends its query and blocks in `read`. B asks for the held lock and blocks. Both cores are given up, and C gets one.
3. **4 ms:** C asks for the lock and blocks. Every thread is now waiting.
4. **12 ms:** A's reply arrives. A runs, unlocks and renders. B gets the lock, sends its query and immediately blocks.
5. **22 ms and 32 ms:** the same pattern repeats for B, then C.

Split each request's **wall-clock time** (real elapsed time, as a clock on the wall would show it):

| Request | Running | Runnable | Blocked | Latency |
| --- | --- | --- | --- | --- |
| A | 4 | 0 | 10 | **14** |
| B | 4 | 0 | 20 | **24** |
| C | 4 | 2 | 28 | **34** |

All three did identical work. C is slowest only because it **waited** longest. Over 34 ms, two cores offered 68 core-milliseconds, and the requests used 12.

#### Abstract: the rules behind the trace

```mermaid
stateDiagram-v2
    [*] --> Runnable: thread created
    Runnable --> Running: scheduler picks it
    Running --> Runnable: core taken away
    Running --> Blocked: needs something not ready
    Blocked --> Runnable: awaited event happens
    Running --> [*]: thread finishes
```

With $N$ threads on $C$ cores:

1. At any instant, **at most $C$ threads are Running**.
2. In this model, no core sits idle while a thread is Runnable. (Real kernels aim for this but can briefly miss it.)
3. A woken thread goes to **Runnable** first. It still has to be picked.
4. For each request handled by one thread:

$$
T_{wall} = T_{running} + T_{runnable} + T_{blocked}
$$

---

### First-Principles Mechanism & Misconceptions

#### The context switch

A core has a small set of **registers**: its immediate working values, including which instruction comes next. To move a core from thread X to thread Y, the kernel:

1. saves X's registers,
2. picks Y from the Runnable threads,
3. restores Y's saved registers,
4. lets Y continue exactly where it stopped.

This is a **context switch**. It has two common triggers:

- **Voluntary:** the thread blocks, for example in `read` or on a held mutex.
- **Involuntary:** the kernel **preempts** it, meaning it takes the core away although the thread could have continued. This lets Runnable threads take turns.

A switch is not free. The direct cost is small, typically around microseconds, and varies by machine. During it, the core is not running your code.

#### On-CPU vs off-CPU time

**On-CPU time** is time spent Running. **Off-CPU time** is everything else in the request's life:

$$
T_{on} = T_{running} \qquad T_{off} = T_{runnable} + T_{blocked}
$$

You can measure this split. POSIX gives one clock for elapsed time and another that advances only while the calling thread is using a CPU (including kernel work done for it):

```c
#include <pthread.h>
#include <stdio.h>
#include <time.h>
#include <unistd.h>

static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

static double now_ms(clockid_t c) {
    struct timespec t;
    clock_gettime(c, &t);
    return t.tv_sec * 1e3 + t.tv_nsec / 1e6;
}

static void *waiter(void *arg) {
    double w0 = now_ms(CLOCK_MONOTONIC);
    double c0 = now_ms(CLOCK_THREAD_CPUTIME_ID);
    pthread_mutex_lock(&m);
    double wall = now_ms(CLOCK_MONOTONIC) - w0;
    double cpu  = now_ms(CLOCK_THREAD_CPUTIME_ID) - c0;
    pthread_mutex_unlock(&m);
    printf("wall %.1f ms, on-CPU %.1f ms\n", wall, cpu);
    return NULL;
}

int main(void) {
    pthread_t t;
    pthread_mutex_lock(&m);
    pthread_create(&t, NULL, waiter, NULL);
    usleep(100000);              /* keep the lock about 100 ms */
    pthread_mutex_unlock(&m);
    pthread_join(t, NULL);
    return 0;
}
```

#### Misconception 1: "A blocked thread is still eating CPU"

> [!question] Predict  
> You compile the program above with `gcc -O2 -pthread block.c -o block`. Roughly what two numbers does it print?

> [!check]- Answer & Why  
> **Refute:** expect wall time near 100 ms and on-CPU time near 0 ms.
>
> **Repair:** when the lock is unavailable, `pthread_mutex_lock` asks the kernel to put the thread to sleep. The scheduler does not consider a sleeping thread until an unlock wakes it. Blocked threads cost memory, and switching them out and back costs a little CPU, but the **waiting itself** uses no core time.

On Linux you can split off-CPU time further. The second number in `/proc/<pid>/task/<tid>/schedstat`, where `tid` is the thread's ID, is the nanoseconds that thread has spent Runnable, waiting for a core. The `status` file in the same directory counts `voluntary_ctxt_switches` and `nonvoluntary_ctxt_switches`.

#### Misconception 2: "N threads means N things happen at once"

> [!question] Predict  
> Sixteen image-resize jobs arrive together on a 2-core server. Each needs 10 ms of computation. A developer replaces 2 worker threads with 16, expecting an 8× speedup. When does the whole batch finish under each design?

> [!check]- Answer & Why  
> **Refute:** both finish the batch at **80 ms** (160 ms of computation / 2 cores), ignoring switch cost. Throughput is 200 jobs per second either way.
>
> **Repair:** extra threads add more Runnable waiters, not more cores.
>
> Individual latency can even get worse. With 2 workers, pairs of jobs finish at 10, 20, …, 80 ms, so the median (nearest-rank) is **40 ms**. With 16 threads taking 1 ms turns, pairs finish at 73, 74, …, 80 ms, so the median is **76 ms**. The extra switching adds cost on top.

**Boundary condition:** more threads **can** help when threads spend most of their time Blocked on independent things, as in Case B of the entry prediction.

#### Worked example: fix the handler

**Step 1: find the dominant state.** C spent 28 of 34 ms Blocked. A faster `parse` would barely matter.

**Step 2: ask what the lock protects.** It protects the statistics. Each thread has its own socket, so the database exchange does not need it.

**Step 3: shrink the locked region.**

```c
write(r->db, r->query, r->qlen);
read(r->db, r->reply, sizeof r->reply);  /* wait without the lock */
pthread_mutex_lock(&stats_lock);
stats_record(r);
pthread_mutex_unlock(&stats_lock);
```

**Step 4: trace it again.** This assumes the database still answers each query in 10 ms with three in progress.

| Time (ms) | A | B | C | Busy cores |
| --- | --- | --- | --- | --- |
| 0–2 | Running | Running | Runnable | 2 |
| 2–4 | Blocked (read) | Blocked (read) | Running | 1 |
| 4–12 | Blocked (read) | Blocked (read) | Blocked (read) | 0 |
| 12–14 | Running | Running | Blocked (read) | 2 |
| 14–16 | done | done | Running | 1 |

**Step 5: compare.** Latencies fall from 14, 24, 34 ms to **14, 14, 16 ms**. Batch throughput rises from 3 requests / 34 ms ≈ 88 per second to 3 / 16 ms ≈ 188 per second. Core count, thread count and computation are unchanged. The waits now **overlap**.

#### Faded example: your turn

> [!question] Complete the trace  
> **1 core**, threads X and Y, both created at time 0, X picked first, no locks. Each does 3 ms of computing, then a `read` whose reply takes 4 ms, then 1 ms of computing.
>
| Time (ms) | X | Y |
| --- | --- | --- |
| 0–3 | Running | Runnable |
| 3–6 | Blocked | Running |
| 6–7 | ? | ? |
| 7–8 | ? | ? |
| 8–10 | ? | ? |
| 10–11 | ? | ? |
>
> Fill the gaps, then give each thread's Running, Runnable and Blocked totals.

> [!check]- Answer & Why
>
| Time (ms) | X | Y |
| --- | --- | --- |
| 6–7 | Blocked | Blocked |
| 7–8 | Running | Blocked |
| 8–10 | done | Blocked |
| 10–11 | done | Running |
>
> - **X:** Running 4, Runnable 0, Blocked 4, latency **8 ms**.
> - **Y:** Running 4, Runnable 3, Blocked 4, latency **11 ms**.
>
> X's reply arrives at 3 + 4 = 7 ms. Y sends its query at 6 ms, so its reply arrives at 10 ms. The core is idle from 6 to 7 ms and from 8 to 10 ms because no thread is Runnable.

---

### Contrasting Cases

| Situation | State | On a core? | What it needs next |
| --- | --- | --- | --- |
| Computing a checksum in a loop, on a core | Running | Yes | Nothing |
| Reply has arrived, all cores busy | Runnable | No | A core |
| `read` on an empty socket (default blocking mode) | Blocked | No | Bytes |
| `pthread_mutex_lock` on a held mutex, asleep | Blocked | No | An unlock |

**Non-example: "waiting" that is not Blocked.** Here the socket has been set to non-blocking mode (`O_NONBLOCK`), so `read` returns immediately when no bytes are there:

```c
while ((n = read(fd, buf, sizeof buf)) == -1 && errno == EAGAIN) {
    /* try again at once */
}
```

In everyday language this thread is "waiting for data". To the scheduler it is **Running or Runnable**: it never asks to sleep. It burns on-CPU time and competes with threads that have real work.

**The test:** judge the state by what the kernel can do with the thread, not by what the programmer means it to be doing.

**Tool trap:** Linux tools such as `ps` and `top` show both Running and Runnable as `R`. Blocked threads typically appear as `S`, or `D` for a sleep that signals cannot interrupt (often disk I/O).

---

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> A thread calls `read` on an empty blocking socket. Describe what happens to the thread and its core, from the call until the thread executes again.

> [!check]- Answer & Why  
> The thread goes from Running to **Blocked**. The kernel saves its registers and context-switches the core to another Runnable thread, or leaves the core idle. When bytes arrive, the thread becomes **Runnable**, not Running. When the scheduler picks it, its registers are restored and `read` returns.
>
> The step people skip is Runnable: if all cores are busy, the data is ready but the request is still waiting.

> [!question] 2. Discrimination  
> Two services run on 4 cores. Each row is one typical request.
>
| Service | Wall time | On-CPU | Runnable wait |
| --- | --- | --- | --- |
| P | 200 ms | 4 ms | 1 ms |
| Q | 200 ms | 20 ms | 175 ms |
>
> For each, where does the time go? Would adding cores help?

> [!check]- Answer & Why  
> Blocked = wall − on-CPU − Runnable.
>
> - **P:** 200 − 4 − 1 = **195 ms Blocked**. More cores would hardly help, because cores are not what P waits for. Find the lock, reply or timer it is blocked on.
> - **Q:** 200 − 20 − 175 = **5 ms Blocked**. It mostly waits for a core. More cores, or fewer competing Runnable threads, should help.
>
> Wall and on-CPU time alone give off-CPU time of 196 and 180 ms, which look alike. The Runnable figure separates them.

> [!question] 3. Novel transfer  
> **1 core.** T1 and T2 are created at time 0, and T1 is picked first. The scheduler preempts after 2 ms if another thread is Runnable.
>
> - **T1:** lock `m`, compute 4 ms, unlock, finish.
> - **T2:** compute 1 ms, lock `m`, compute 1 ms, unlock, finish.
>
> Trace both threads. Give each one's Running, Runnable and Blocked time. Ignore switch cost.

> [!check]- Answer & Why
>
| Time (ms) | T1 | T2 |
| --- | --- | --- |
| 0–2 | Running (holds `m`) | Runnable |
| 2–3 | Runnable (holds `m`) | Running |
| 3–5 | Running | Blocked (lock) |
| 5–6 | done | Running |
>
> - **T1:** Running 4, Runnable 1, Blocked 0, total **5 ms**.
> - **T2:** Running 2, Runnable 2, Blocked 2, total **6 ms**.
>
> Preemption does **not** release a mutex. T1 lost the core but kept the lock, so T2 ran until it needed `m` and then blocked.

> [!question] 4. Spiral link: percentiles  
> Ten request latencies in ms: 14, 15, 14, 16, 90, 15, 14, 15, 16, 92. Each request used about 4 ms on-CPU. Find p50 and p90 (nearest-rank). What can you say about the slow requests, and what would you measure next?

> [!check]- Answer & Why  
> Sorted: 14, 14, 14, 15, 15, 15, 16, 16, 90, 92.
>
> **p50** is the 5th value, **15 ms**. **p90** is the 9th value, **90 ms**.
>
> The 90 ms request spent about 86 ms off-CPU, so computation does not explain it. You cannot yet tell Blocked from Runnable. Measure the thread's Runnable wait next. If it is small, look for what the thread was blocked on.

---

### Retention Anchors

**Primitives**

- **Running:** on a core. **Runnable:** needs only a core. **Blocked:** needs something else.
- **Context switch:** save one thread's registers, restore another's.
- **On-CPU:** Running time. **Off-CPU:** Runnable plus Blocked time.

**Causal edges**

- Ask for something unavailable → Blocked → event → Runnable → picked → Running.
- Preempted → Runnable, still holding any locks.
- Lock held across a slow wait → other threads block → waits that could overlap happen one after another.
- More Runnable threads than cores → time spent waiting for a core.

**Refuted**

- ~~A blocked thread keeps consuming CPU.~~ Sleeping while waiting uses no core time. A retry loop does, and it is not Blocked.
- ~~N threads means N things at once.~~ At most $C$ threads execute at any instant.

**One habit:** when a request is slow, split its wall time into Running, Runnable and Blocked **before** changing code.
