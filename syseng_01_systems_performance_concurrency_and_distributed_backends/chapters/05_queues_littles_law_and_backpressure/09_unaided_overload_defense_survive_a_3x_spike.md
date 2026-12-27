## Unaided Overload Defense: Survive a 3x Spike

### Advance Organizer

**Goal.** You are handed an unfamiliar backend. You must harden it so that during and after a traffic spike:

- memory stays under a known ceiling, and
- **goodput** (successful results delivered before the caller stops waiting) stays close to capacity.

**What you already have:**

- **Load harness (ch01.it02):** an open-loop generator sends at a fixed rate, whether or not earlier requests have finished.
- **Backpressure (ch05.it06):** a full stage pushes the pressure back to its sender, by blocking or rejecting.
- **Retry storms (ch05.it07):** timeouts cause retries, and retries add load.
- **Adaptive limits (ch05.it08):** a server can shrink or grow its concurrency limit based on measured queue delay.

**When this procedure applies:** requests can arrive faster than you can finish them, and callers stop waiting after some deadline.

Two new terms organize the work:

- **Graceful degradation:** past capacity, the service deliberately gives up some work so that the rest still succeeds on time. Performance levels off instead of collapsing.
- **Overload acceptance test:** a repeatable load run with three phases (normal, spike, normal again) and numeric pass/fail limits written *before* the run.

### Entry Prediction

A service has these properties:

| Property | Value |
| --- | --- |
| Capacity | 1,000 requests/s |
| Normal load | 700 requests/s |
| Spike (3x normal) | 2,100 requests/s for 30 s |
| Client timeout | 200 ms, then up to 2 retries |
| Queue | bounded at 10,000 items of 64 KiB each |
| Full queue | rejects new arrivals immediately |

> [!question] Predict  
> The queue is bounded, so the process cannot run out of memory from it. What is the goodput **60 seconds after the spike ends**, when new requests are back to 700/s?

> [!check]- Answer & Why  
> **About zero, and it stays there.**
>
> A full queue takes $10{,}000 / 1{,}000 = 10$ s to pass through. Every accepted request waits 10 s, but its client gave up after 0.2 s. The server does real work on answers nobody is waiting for.
>
> Each timed-out request is sent 3 times in total, so 700 new requests/s become about 2,100 attempts/s. That exceeds capacity, so the queue stays full **with no spike present**.
>
> Without retries, the queue would drain at $1{,}000 - 700 = 300$ per second and recover after about 33 s. With retries, it does not recover while clients keep behaving this way.

### Conceptual Why + Worked Example

#### Why "it survived" is not "it recovered"

The tempting belief is that a service that lives through a spike will return to normal by itself. The spike only *starts* the failure. A feedback loop can then *keep it going*.

```mermaid
flowchart LR
    S["Spike: the trigger"] -.-> Q["Queue grows long"]
    Q --> W["Wait exceeds client timeout"]
    W --> T["Server finishes abandoned work"]
    T --> R["Clients retry"]
    R --> A["Arrivals exceed capacity"]
    A --> Q
```

Removing the dotted arrow does not break the solid loop. To break it, **work you accept must be likely to succeed**, and work that cannot succeed must cost almost nothing.

A bound measured only in memory does not achieve this. The bound must also be a bound on **waiting time**.

#### The service

A receipt service has one reader thread per connection (at most 512 connections). Readers push requests onto a linked-list queue. Four worker threads on four cores render and sign each receipt. It was OOM-killed (terminated by the operating system for using too much memory) at its 1 GiB limit, the same signature as your unbounded-queue autopsy in ch05.it01.

#### Step 1: Find capacity and the bottleneck

*Rationale: you cannot size any limit without knowing the drain rate.* Use the evidence table method from ch02.it08, under an open-loop ramp.

| Layer | Evidence | Verdict |
| --- | --- | --- |
| CPU | 4 cores near 100%; signing code is 88% of on-CPU stack samples | **Bottleneck** |
| Locks | Off-CPU profile: queue mutex wait is negligible | Eliminated |
| I/O and syscalls | No long blocking reads or writes under load | Eliminated |
| Memory | Heap snapshot diff: growth is queued 64 KiB request buffers | Symptom of backlog, not a leak |

Each request needs 4 ms of CPU, so capacity is $4 / 0.004 = 1{,}000$ requests/s. Completed rate in the ramp flattens there, which confirms it.

#### Step 2: Write the acceptance test first

*Rationale: limits written after seeing results tend to match the results.* These thresholds are engineering choices for this service, not universal laws.

| Phase | Offered load | Must pass |
| --- | --- | --- |
| Baseline, 60 s | 700/s | goodput ≥ 693/s; p99 ≤ 50 ms |
| Spike, 30 s | 2,100/s | goodput ≥ 900/s; RSS ≤ 300 MiB; no crash |
| Recovery, 60 s | 700/s | within 5 s, back to baseline limits and holds them |

RSS is resident memory. p99 is the latency that 99% of successful requests stay under. The load generator must **retry the way real clients do**. Without retries, this test cannot detect the loop above. Measure latency from each attempt's *intended* send time to avoid coordinated omission.

#### Step 3: List every place work can wait

*Rationale: one unbounded weak link defeats all the other bounds.*

| Waiting place | Current state | Fix |
| --- | --- | --- |
| Kernel socket buffers | Bounded by the kernel; TCP flow control pushes back | Keep, but remember it exists |
| Request buffers (`malloc` per request) | Unbounded | Fixed pool of 128 buffers |
| Work queue | Unbounded | 100 slots |
| Connections | Capped at 512 | Keep |
| Reply `write` to a slow client | Can block a worker indefinitely | Set a send timeout |

#### Step 4: Size the queue from time, not memory

Give queue waiting a budget of 100 ms, half the client's 200 ms. By Little's Law:

$$
L = \lambda W = 1{,}000 \times 0.1 = 100 \text{ items}
$$

The buffer pool then caps request memory at $128 \times 64\text{ KiB} = 8$ MiB, however fast requests arrive. The 128 covers 100 queued, 4 being processed, and some being read.

#### Step 5: Price the rejection

*Rationale: rejected requests still use CPU.* Suppose profiling shows one rejection costs 0.05 ms. In the worst case, every rejected request is retried twice, giving up to 6,300 attempts/s. If $X$ is the accepted rate:

$$
0.004X + 0.00005(6300 - X) = 4 \quad\Rightarrow\quad X \approx 933 \text{ requests/s}
$$

This passes the 900/s target. At 0.1 ms per rejection the same sum gives about 864/s, which **fails**. Cheap rejection is part of the design.

#### Step 6: Reject early, and drop expired work before starting it

```mermaid
flowchart TD
    C["Client request"] --> B{"Buffer free?"}
    B -- "no" --> X["Reply BUSY"]
    B -- "yes" --> Q{"Queue below 100?"}
    Q -- "no" --> X
    Q -- "yes" --> D["Wait in queue"]
    D --> E{"Older than 150 ms?"}
    E -- "yes" --> X
    E -- "no" --> W["Sign receipt, 4 ms"]
    W --> OK["Reply OK"]
```

```c
#define CAP 100
#define MAX_AGE_NS (150LL * 1000 * 1000)

struct req { int fd; void *buf; int64_t arrived_ns; };

static struct req q[CAP];
static int head, count;                 /* count separates full from empty */
static pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

static bool try_push(struct req r) {    /* never waits for space */
    pthread_mutex_lock(&mu);
    bool ok = count < CAP;
    if (ok) {
        q[(head + count) % CAP] = r;
        count++;
        pthread_cond_signal(&not_empty);
    }
    pthread_mutex_unlock(&mu);
    return ok;
}

static struct req pop(void) {
    pthread_mutex_lock(&mu);
    while (count == 0)                  /* re-check after every wakeup */
        pthread_cond_wait(&not_empty, &mu);
    struct req r = q[head];
    head = (head + 1) % CAP;
    count--;
    pthread_mutex_unlock(&mu);
    return r;                           /* slow work happens unlocked */
}

/* Reader: header already read, len already checked to be <= 64 KiB */
void admit(int fd, size_t len) {
    int64_t t0 = now_ns();              /* monotonic clock */
    void *buf = buf_try_acquire();      /* fixed pool; never waits */
    if (!buf) { skip_body(fd, len); reply_busy(fd); return; }
    if (read_full(fd, buf, len) < 0) { buf_release(buf); drop_conn(fd); return; }
    struct req r = { fd, buf, t0 };
    if (!try_push(r)) { buf_release(buf); reply_busy(fd); }
}

void *worker(void *arg) {
    for (;;) {
        struct req r = pop();
        if (now_ns() - r.arrived_ns > MAX_AGE_NS)
            reply_busy(r.fd);           /* too old: skip the 4 ms */
        else
            sign_and_reply(r);
        buf_release(r.buf);
    }
}
```

The helpers are assumed. A real server must also ensure a connection is not closed and its descriptor number reused while a queued request still refers to it. `skip_body` reads and discards the bytes so the next header starts at the right place in the TCP stream.

#### Step 7: Run the test and compare with the model

These are **predictions from the numbers above**, not measurements:

| Phase | Original | 10,000-slot bound | Hardened |
| --- | --- | --- | --- |
| Before spike | 700/s | 700/s | 700/s |
| During spike | goodput collapses, then OOM kill | goodput collapses | about 933/s |
| After spike | lost queue, restart | about 0 with retries | 700/s in under a few seconds |

In the hardened version an accepted request waits about 110 ms at most, so it succeeds and is not retried. That breaks the loop. If the real run misses the prediction, profile again: your model is missing a cost or a queue.

### Faded Example

A quote service has 16 worker threads. All 2 ms of each request's work happens while holding one global mutex. Evidence shows lock wait dominating the off-CPU profile.

Normal load is 300/s, the spike is 900/s, the client timeout is 300 ms, and each request holds a 32 KiB buffer. Your queue-wait budget is 150 ms.

> [!question] Fill in the missing steps
>
> - **A.** Capacity = ______ requests/s.
> - **B.** Queue slots = ______.
> - **C.** With 5 buffers allowed for readers, the pool holds ______ buffers = ______ MiB.
> - **D.** Workers drop items older than 200 ms. What is the worst-case age at reply? (Hint: where else can a request wait after leaving the queue?)
> - **E.** What happens if you raise the thread count to 32?

> [!check]- Answer & Why
>
> - **A. 500/s.** The lock admits one request per 2 ms: $1 / 0.002$. Thread count does not enter.
> - **B. 75.** $L = 500 \times 0.15$.
> - **C. 96 buffers, 3 MiB.** $75 + 16 + 5 = 96$, and $96 \times 32$ KiB $= 3$ MiB.
> - **D. About 232 ms.** Up to 16 requests held by threads are waiting for the lock. That is a **hidden queue** lasting $16 / 500 = 32$ ms. So $200 + 32 = 232$ ms, which is still under 300 ms. In the ordinary full-queue case it is $150 + 32 = 182$ ms.
> - **E. No more throughput, more waiting.** Capacity stays 500/s and the hidden queue grows to 64 ms. Contention overhead may even lower capacity. To raise capacity, move work outside the lock (prepare-then-publish), then measure again.

### Boundary Conditions & Failure Modes

| When this breaks | Why | What to do |
| --- | --- | --- |
| Capacity changes (slow disk or dependency) | 100 slots now represent a longer wait | Keep the age check; use an adaptive limit driven by queue delay |
| Delay builds before your code sees the request | `t0` misses time in kernel buffers | Trust client-side latency in the test; bound connections |
| Load far above 3x | Rejection alone can saturate the CPU | Reject earlier and cheaper, or limit at the sender |
| Rejecting by not reading | TCP backpressure works, but unread requests age silently | Combine it with explicit BUSY replies and deadlines |
| Slow client on reply | A blocked worker lowers capacity | Send timeout, then drop the connection |
| Crash with 100 queued items | TCP acknowledgment means the peer's kernel received bytes, **not** that your code processed them | Require an application-level reply; make retries safe to apply twice |

Do not drop a request halfway through changing shared state. Drop it **before** starting, or finish it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the suggestion service  
> Solve this on paper without looking back.
>
> - 8 cores and 8 worker threads.
> - Each request uses 3 ms of CPU with no lock, then 1 ms of CPU updating statistics under one global mutex.
> - The queue is an unbounded linked list, with 16 KiB per item.
> - Normal load is 600/s, and the spike is 1,800/s for 60 s.
> - Clients time out at 100 ms and retry twice.
>
> 1. What is the capacity, and what limits it?
> 2. Ignoring retries, how much queued memory builds up during the spike, and how long does draining take afterward?
> 3. Propose the concurrency fix and new overload limits.
> 4. What is wrong with using only a 1,800/s spike to test your fixed version?

> [!check]- Answer & Why  
> **1. 1,000/s, limited by the lock.** The cores alone would allow $8 / 0.004 = 2{,}000$/s, but the mutex allows only $1 / 0.001 = 1{,}000$/s.
>
> **2. About 750 MiB and 120 s.** Backlog is $(1800 - 1000) \times 60 = 48{,}000$ items, at 16 KiB each. It drains at $1000 - 600 = 400$/s. With retries it may never drain, because 600/s becomes up to 1,800 attempts/s.
>
> **3.** Give each thread its own statistics stripe and aggregate on read. Capacity should rise to about 2,000/s; confirm this with a thread sweep and a new profile. Then budget, for example, 40 ms of queue wait: $2000 \times 0.04 = 80$ slots. Use a fixed buffer pool of about 96 (1.5 MiB), and drop items older than about 70 ms. A full queue gives about 44 ms total, well within 100 ms. Keep rejection cheap.
>
> **4. It no longer overloads anything.** 1,800/s is below the new capacity, so the BUSY path and expiry path may never run. Keep the 3x phase, and add one clearly above capacity, such as 3,000/s. Set goodput, memory and recovery limits for it in advance. Untested overload code is unverified code.

> [!question] Transfer: sensor readings  
> Sensors send a reading every second and never retry. A dashboard shows only the **latest** value per sensor. A 3x burst arrives. Should a full queue reject the newest item, as the receipt service does? What should your acceptance test measure?

> [!check]- Answer & Why  
> **No.** Here a newer reading makes an older one worthless. Drop the oldest, or better, keep one slot per sensor and overwrite it. Memory is then bounded by the number of sensors, assuming that number is capped.
>
> Goodput becomes "useful fresh values," so test **data age** at the dashboard: for example, the age of each active sensor's value stays under a stated limit during the spike and returns to normal within a stated time afterward.
>
> Graceful degradation means choosing *which* work loses value least. That depends on what the caller needs. If every reading had to be recorded for billing, overwriting would be data loss, and you would need backpressure or durable storage.

### Retention Anchors

**Decision triggers**

- Queue with no limit → calculate growth as arrival rate minus service rate.
- Limit chosen in items → convert it to waiting time: $W = L / \lambda$.
- Goodput stays low after load returns to normal → look for retries and abandoned work.
- Flat throughput as threads increase → look for a lock or another serial resource.

**Invariants**

- Every waiting place has a bound.
- Accepted work can still meet its deadline.
- Rejected or expired work costs far less than completed work.
- The pass criteria include **recovery**, not only survival.

**Common error traps**

- "Memory is bounded, so overload is solved."
- "The spike ended, so the service will heal."
- Load testing without retries.
- Forgetting that threads holding requests while waiting for a lock form a queue.
- Treating bytes delivered by TCP as work completed.
