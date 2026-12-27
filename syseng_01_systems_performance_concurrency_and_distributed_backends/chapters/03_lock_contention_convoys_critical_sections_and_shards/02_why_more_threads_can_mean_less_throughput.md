## Why More Threads Can Mean Less Throughput

> [Unverified] **Status of this unit:** it contains some inferences and untested claims, tagged where they appear. Tables marked **measured** come from runs on a **1-CPU** Linux virtual machine (kernel 6.18, glibc 2.39, GCC 13.3, `-O2`). Each row is the median of 5 runs of 2 seconds. Your numbers will differ.

### Advance Organizer

**Where you are:** in ch03.it01 you traced a mutex convoy stall. Now you will predict how much throughput one lock can ever allow, and test that prediction.

**Refreshers**

- **Load harness (ch01.it02):** a program that generates repeatable load and records what completes.
- **Speedup ceiling (ch01.it07):** the part you do not improve limits the total speedup (Amdahl).
- **Convoy (ch03.it01):** threads pile up behind a lock and keep passing through it one handoff at a time.
- **Thread states (ch00.it02):** *Running* is on a CPU, *Runnable* is ready but waiting for a CPU, and *Blocked* is waiting for something else.

**Two words for this unit**

- **Hold time $h$:** how long one request keeps the lock.
- **Unlocked time $u$:** the rest of that request, when its thread holds no lock.

> [!question] Entry Prediction  
> Each worker thread repeats this loop: block for 3 ms holding no lock, then lock a shared mutex, block for 1 ms while holding it, and unlock. One thread completes 236 requests/s.
>
> Predict requests/s at **2, 4, 8 and 64 threads**. Will the CPU be busy or mostly idle? Write down your numbers and one sentence of reasoning.

> [!check]- Answer & Why  
> **Measured:** 476, 917, 917 and 911 requests/s. The CPU was about 98% idle or more.
>
> **Why:** two threads can mostly overlap their 3 ms unlocked parts, so throughput about doubles. From about 4 threads on, somebody always wants the lock. Only one thread can spend its 1 ms inside at a time, so extra threads only lengthen the line.

### Concrete-to-Abstract Model

#### The case: a slow ledger service

Picture each request waiting 3 ms on a downstream service, then writing to a shared ledger for 1 ms under one mutex. With 8 threads, the lock's timeline looks like this:

```text
time (ms)   0    1    2    3    4    5
lock held   |T1  |T2  |T3  |T4  |T5  |   one owner at any instant
others      the rest are in their unlocked part, or Blocked at the lock
```

The lock can fit at most about 1000 one-millisecond holds into a second.

```mermaid
flowchart LR
    A["N worker threads"] --> B["Unlocked part, time u<br/>many at once"]
    B --> Q["Line at the mutex<br/>threads Blocked"]
    Q --> C["Critical section, time h<br/>one at a time"]
    C --> D["Request completed"]
    D --> A
```

#### Concept 1: the lock-bound throughput ceiling

If every request must hold the same lock for $h$ seconds, then

$$
X_{max} = \frac{1}{h}
$$

where $X$ is throughput in requests per second. This is the **lock-bound throughput ceiling**. Thread count and core count do not appear in it.

It is your Amdahl limit in another form. One thread achieves $X(1) = 1/(h+u)$. The serial fraction is $s = h/(h+u)$. The best speedup is $1/s$, so the best throughput is $X(1)/s = 1/h$.

Below the ceiling, threads do help. If nothing else limits you, $N$ threads deliver about $N/(h+u)$. The two lines meet at the **knee**, the thread count where the curve flattens:

$$
N^* = \frac{h+u}{h}
$$

If $h$ and $u$ are CPU work rather than waiting, the number of cores is a third limit.

#### Concept 2: contention overhead

$1/h$ is a best case. It assumes the next thread starts useful work the instant the previous one finishes.

**Contention overhead $c$** is the extra cost that appears because threads collide for the lock. For throughput, what matters is the extra time per request during which the lock can do no useful work:

$$
X_{max} = \frac{1}{h + c}
$$

One source of $c$ is a **handoff** to a sleeping thread:

```mermaid
sequenceDiagram
    participant A as Thread A
    participant L as Mutex
    participant B as Thread B
    A->>L: lock, then useful work (h)
    B->>L: try to lock, B becomes Blocked
    A->>L: unlock, ownership passes to B
    Note over L,B: B owns the lock but is only Runnable (part of c)
    Note over B: Context switch puts B on a CPU (part of c)
    B->>L: useful work (h)
```

Since $c$ can change with thread count, write it $c(N)$. If $c(N)$ grows, throughput falls after the knee instead of staying flat.

**The rule to keep:** an exclusive lock has at most one owner, so completed requests per second × lock time per request can never exceed 1.

**Checkpoint.** A request holds a lock for 0.2 ms. What is the ceiling on 4 cores? On 64 cores?

> [!check]- Answer & Why  
> **5000 requests/s on both.** $1/0.0002 = 5000$. More cores do not let a second thread into the same critical section.

### Worked -> Faded Practice + Misconception Repair

#### Concept 3: the thread-count sweep

A **thread-count sweep** runs the same work at a series of thread counts and compares the results with your prediction.

1. Measure $h$ and $h+u$ using one thread.
2. Write down the predicted ceiling and knee **before** the sweep.
3. Run 1, 2, 4, 8 and so on, going well past the knee.
4. Repeat each point. Report the median and watch the spread.
5. Record completed rate, CPU use and context switches.

This harness is **closed-loop**: each thread starts a new request only after finishing the last. It suits finding capacity. Do not read user-facing latency under a fixed offered load from it.

```c
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <sys/resource.h>

static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static long done;                 /* only touched while holding lock */
static long long deadline_ns;
static long hold_us, free_us;
static long hold_iters, free_iters;
static int cpu_mode;

static long long now_ns(void) {
    struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec * 1000000000LL + t.tv_nsec;
}
static void wait_us(long us) {
    struct timespec t = { us / 1000000, (us % 1000000) * 1000 };
    if (us) nanosleep(&t, NULL);
}
static void burn(long n) { for (volatile long i = 0; i < n; i++) ; }

static void *worker(void *arg) {
    (void)arg;
    while (now_ns() < deadline_ns) {
        if (cpu_mode) burn(free_iters); else wait_us(free_us);
        pthread_mutex_lock(&lock);
        if (cpu_mode) burn(hold_iters); else wait_us(hold_us);
        done++;
        pthread_mutex_unlock(&lock);
    }
    return NULL;
}
static double cpu_s(struct rusage *r) {
    return r->ru_utime.tv_sec + r->ru_stime.tv_sec +
           (r->ru_utime.tv_usec + r->ru_stime.tv_usec) / 1e6;
}
int main(int argc, char **argv) {
    if (argc != 5) { fprintf(stderr, "mode(cpu|wait) threads hold free\n"); return 1; }
    cpu_mode = !strcmp(argv[1], "cpu");
    int n = atoi(argv[2]);
    hold_us = hold_iters = atol(argv[3]);
    free_us = free_iters = atol(argv[4]);
    pthread_t *t = malloc(n * sizeof *t);
    struct rusage a, b;
    getrusage(RUSAGE_SELF, &a);
    long long start = now_ns();
    deadline_ns = start + 2000000000LL;
    for (int i = 0; i < n; i++)
        if (pthread_create(&t[i], NULL, worker, NULL)) { perror("create"); return 1; }
    for (int i = 0; i < n; i++) pthread_join(t[i], NULL);
    double secs = (now_ns() - start) / 1e9;
    getrusage(RUSAGE_SELF, &b);
    printf("%d %.0f %.3f %.4f %.4f\n", n, done / secs, (cpu_s(&b) - cpu_s(&a)) / secs,
           (double)(b.ru_nvcsw - a.ru_nvcsw) / done, (double)(b.ru_nivcsw - a.ru_nivcsw) / done);
    free(t);
    return 0;
}
```

Build with `gcc -O2 -Wall -Wextra -pthread sweep.c -o sweep`. The output columns are threads, requests/s, CPUs busy, voluntary switches per request and involuntary switches per request. *Voluntary* means the thread gave up the CPU to wait. *Involuntary* means the scheduler took the CPU away.

In `wait` mode, `hold` and `free` are microseconds. In `cpu` mode, they are loop iterations.

#### Worked example: predict, then verify

**Step 1, measure the hold time.** `./sweep wait 1 1000 0` gave 907/s, so $h = 1/907 \approx 1.10$ ms.  
*Why:* with no unlocked part, one thread's rate is set by the hold alone. We asked for 1 ms, but the measured value includes the sleep running long.

**Step 2, measure the whole request.** `./sweep wait 1 1000 3000` gave 236/s, so $h+u \approx 4.24$ ms.  
*Why:* this gives the slope of the rising part of the curve.

**Step 3, predict.** The ceiling is 907/s, the knee is $4.24/1.10 \approx 3.9$ threads, and $X(N) \approx \min(236N,\ 907)$.  
*Why:* take whichever limit is lower. Waiting uses almost no CPU, so cores are not the limit here.

**Step 4, sweep and compare (measured).**

| Threads | Predicted/s | Measured/s | CPUs busy | Voluntary switches/request |
| --- | --- | --- | --- | --- |
| 1 | 236 | 236 | 0.005 | 2.00 |
| 2 | 472 | 476 | 0.008 | 2.30 |
| 4 | 907 | 917 | 0.022 | 3.00 |
| 8 | 907 | 917 | 0.022 | 3.00 |
| 16 | 907 | 914 | 0.023 | 3.00 |
| 32 | 907 | 914 | 0.024 | 3.00 |
| 64 | 907 | 911 | 0.025 | 3.00 |

**Step 5, interpret.** Two one-thread measurements predicted the whole curve closely. Each request sleeps twice, giving 2 switches. [Inference] The third switch at 4 or more threads is the request blocking once on the mutex.

This run shows a **plateau** (a flat top) but no real decline. [Inference] A handoff costing microseconds is too small to matter much beside a hold of 1 ms.

#### Faded example: find the contention overhead

Now the work is short CPU loops, with $u$ near zero. The mutex is changed to a **priority-inheritance** mutex. For this exercise, the property that matters is that unlocking with a waiter present passes ownership to that waiter. Replace the static initializer with a plain declaration, and add this at the start of `main`:

```c
pthread_mutexattr_t at;
pthread_mutexattr_init(&at);
pthread_mutexattr_setprotocol(&at, PTHREAD_PRIO_INHERIT);
pthread_mutex_init(&lock, &at);
```

**Measured**, using `cpu <N> 2000 0`:

| Threads | Requests/s | CPUs busy | Voluntary switches/request |
| --- | --- | --- | --- |
| 1 | 1,006,878 | 1.0 | 0.00 |
| 2 | 1,067,401 | 1.0 | 0.00 |
| 4 | 475,965 | 1.0 | 0.28 |
| 8 | 195,854 | 1.0 | 1.00 |
| 16 | 188,118 | 1.0 | 0.99 |
| 64 | 187,654 | 1.0 | 1.00 |

> [!question] Faded Step  
> Step 1 is done for you: $h = 1/1{,}006{,}878 \approx 0.99\ \mu s$.
>
> 2. Compute the effective lock time per request, $h + c$, at 64 threads.
> 3. Compute $c$.
> 4. What fraction of the lock's time goes to useful work?
> 5. Which column explains where $c$ comes from?

> [!check]- Answer & Why  
> 2. $h+c = 1/187{,}654 \approx 5.33\ \mu s$.  
> 3. $c \approx 5.33 - 0.99 = 4.34\ \mu s$.  
> 4. $0.99/5.33 \approx 19\%$.  
> 5. Voluntary switches rise from 0 to about 1 per request.
>
> **Why:** [Inference] nearly every request now blocks and has to be woken and switched in before the lock does useful work again. This is the convoy from ch03.it01. The CPU stays fully busy while throughput drops by more than 5 times.

**Same work, default mutex (measured):** median throughput stayed between about 1.00 and 1.05 million/s from 1 to 64 threads, with almost no voluntary switches. Individual runs varied from about 0.85 to 1.12 million/s.

[Inference] The default mutex lets the thread already running take the lock again without handing it to a sleeper each time. So a plateau does not guarantee a decline. **The size of $c$ depends on the lock, the work and the machine, which is why you sweep.**

[Unverified] On multi-core machines, contention can have additional costs and the curve may look quite different. These 1-CPU runs do not test that.

#### Misconception repair

**"Adding threads or workers increases throughput."**  
This is true only while something other than the lock is the limit. Going from 1 to 4 threads raised the ledger case from 236 to 917/s. Going from 4 to 64 gained nothing. With the handoff mutex, adding threads cut throughput sharply.

**"The cores are idle, so more threads will help."**  
In the ledger case, 64 threads left the one CPU about 97% idle and still completed about 911/s. Idle CPU showed that threads were waiting, not that more waiters would help. More cores would not raise $1/h$ either.

**Diagnostic habit:** compare measured throughput with $1/h$. If they are close, this lock is your bottleneck resource. To go higher, the lock time per request has to change.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without using the word "slow", explain why a service can plateau behind a mutex and then decline as threads are added.

> [!check]- Answer & Why  
> Only one thread can own the mutex, so requests pass through it in series. Once it is always occupied, completions cannot exceed $1/h$, and extra threads join the line. If collisions also add time in which the lock does no useful work, such as waking and switching in the next owner, the ceiling becomes $1/(h+c)$. A decline happens when $c$ grows with thread count.
>
> A complete answer separates the two effects: **$h$ causes the plateau, and growth in $c$ causes the decline.**

> [!question] B. New service (hypothetical numbers)  
> A payment service runs on 8 cores. Each request does 2 ms of CPU parsing with no lock, a 0.5 ms blocking ledger write under one mutex, and a 7.5 ms downstream call with no lock. With 64 threads it completes 1,900/s. A teammate proposes 256 threads to reach 3,000/s. What do you predict, and what must change?

> [!check]- Answer & Why  
> **256 threads will not reach 3,000/s.**
>
> - The lock ceiling is $1/0.0005 = 2000$/s.
> - The knee is $10/0.5 = 20$ threads, so 64 is already far past it.
> - The core limit is $8/0.002 = 4000$/s, so cores are not binding.
> - CPU use is about $1900 \times 0.002 = 3.8$ cores, which explains why half the machine looks idle.
>
> Reaching 3,000/s needs $h + c \le 0.333$ ms. The hold must get shorter. Confirm with a sweep, and check that the measured hold time matches the assumed 0.5 ms.

> [!question] C. New waiting behavior  
> A **spin lock** makes a waiter retry in a loop, like your CAS retry loop, instead of sleeping. On the 1-CPU machine, `pthread_spin_lock` with a long CPU hold (`cpu <N> 20000 0`) measured:
>
| Threads | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- |
| Requests/s | 21,250 | 10,677 | 5,582 | 2,754 |
>
> The CPU was 100% busy throughout. Explain the pattern. Which kind of time is growing?

> [!check]- Answer & Why  
> Throughput roughly halves each time the thread count doubles. $h$ itself did not get longer in CPU work, so **contention overhead** is growing.
>
> [Inference] The scheduler sometimes takes the CPU from the owner while it holds the lock. The owner is then Runnable, not Running. Each waiter scheduled ahead of it spends its turn retrying a lock that cannot be released yet. More threads means more wasted turns before the owner runs again.
>
> "100% CPU busy" does not mean 100% useful work.

**Ready to move on?** You are ready if you can compute $1/h$ and $N^*$ for an unfamiliar handler, and explain what a measured gap below $1/h$ means. If not, redo the worked example with `hold = 2000` and `free = 6000` in `wait` mode.

### Retention Anchors

**Core primitives**

- **Lock-bound throughput ceiling:** $1/h$.
- **Contention overhead:** collision costs that can turn the ceiling into $1/(h+c)$.
- **Thread-count sweep:** predict, vary only the thread count, repeat and compare.

**Causal edges**

- More threads → more overlap of unlocked work → higher throughput, up to the knee.
- Lock always occupied → longer line → plateau.
- Growing $c$ → less useful lock time → decline.
- Shorter $h$ → higher ceiling.

**Boundary conditions**

- $h$ is the **total** time one request holds this lock, even across several acquisitions.
- If only a fraction $f$ of requests take it, the ceiling on total throughput is $1/(fh)$.
- Cores, devices or downstream services can impose a lower limit than the lock.
- A decline is possible, not guaranteed.

**Next, ch03.it03:** shrink the critical section, which lowers $h$, without breaking what the lock protects.
