## The Hot Counter: Atomic and Striped Updates

### Advance Organizer

**Goal.** Predict which counter design stops scaling first, then build a counter that keeps scaling.

**Prerequisite refreshers**

- **Compare-and-swap (CAS):** CAS writes a new value only if the variable still holds the value you expected, and a retry loop repeats until that succeeds.
- **False sharing:** threads writing *different* variables on the same cache line (the block of memory that cores pass between their caches, often 64 bytes) still slow each other down.

**When this procedure applies.** Use it when all of these hold:

- Many threads update one statistic (events handled, bytes sent, errors seen).
- Updates are very frequent and reads are rare.
- A profile shows that the update itself costs real time.

### The Slow Service

A telemetry service receives small events. Each of 8 workers parses an event, then calls `record_event()` to add 1 to a global total. The traces below are constructed for teaching, not measured on a real system.

```text
Version A: mutex around total++
offered 30.0M events/s    completed 8.0M events/s
off-CPU profile: worker;handle_event;record_event;pthread_mutex_lock   dominant

Version B: "fixed" with an atomic add
offered 30.0M events/s    completed 19.0M events/s
off-CPU profile: record_event is gone
on-CPU profile:  worker;handle_event;record_event    self time 62%
```

Version B has no lock, yet it still falls short, and its workers are busy spending most of their CPU time adding 1.

> [!question] Entry Prediction  
> You will test four designs with 1, 2, 4 and 8 threads, each thread doing nothing but counting:
>
> 1. A mutex around `total++`
> 2. One shared atomic total
> 3. One atomic slot per thread, slots packed side by side in an array
> 4. One atomic slot per thread, each slot on its own cache line
>
> Which designs stop gaining throughput, and at what thread count? Write down your ranking before opening the answer.

> [!check]- Answer & Why  
> Designs 1, 2 and 3 typically stop gaining as soon as a **second** writing thread appears, and often get slower. Design 1 usually has the lowest ceiling. Design 4 keeps gaining until you run out of cores.
>
> The reason is the same in the first three: several cores need to write the same cache line, so they take turns. Design 3 looks independent in the source code, but the hardware moves whole lines, not individual variables.

### Conceptual Why + Worked Example

#### Step 1: Make the update indivisible with fetch-add

`total++` is a read-modify-write: read, add, write back. Two threads can interleave those steps and lose an update.

**Atomic fetch-add** performs all three as one indivisible operation and returns the value from *before* the add.

```c
_Atomic uint64_t total = 41;
uint64_t old = atomic_fetch_add(&total, 1);   /* old == 41, total == 42 */
```

You could build this with a CAS retry loop. Fetch-add says it directly, with no loop in your code, and on x86 it compiles to a single locked instruction.

#### Step 2: See why "no lock" does not mean "no contention"

To modify a cache line, a core must first hold **exclusive ownership** of it, meaning no other core may use its own copy at that moment. A second core wanting to add must wait for the line to be transferred.

```mermaid
sequenceDiagram
    participant A as Core 0
    participant L as Cache line holding total
    participant B as Core 1
    A->>L: fetch-add requests ownership
    L-->>A: line moves to Core 0
    A->>A: total goes 41 to 42
    B->>L: fetch-add requests the same line
    Note over B: waiting, but still on-CPU
    L-->>B: line moves to Core 1
    B->>B: total goes 42 to 43
```

Your program has no mutex, but the hardware still serializes the writers. That explains the two profiles:

| What waits | Where the time shows up |
| --- | --- |
| Thread sleeping on a mutex | Off-CPU profile |
| Core waiting for a cache line during fetch-add | On-CPU profile, as self time in the updating function |

#### Step 3: Estimate the ceiling

Assume one contended ownership transfer takes about 50 ns. This is an illustrative figure, and real values depend on the machine. If each increment needs its own transfer, then all threads together can do at most about:

$$
X_{\text{shared}} \approx \frac{1}{t_{\text{transfer}}} = \frac{1}{50 \times 10^{-9}\ \text{s}} = 20\ \text{million increments/s}
$$

The thread count does not appear in that expression. Adding workers adds more waiters, not more capacity, which is the same effect you saw when more threads meant less throughput under a lock. It also explains why Version B stalled near 19M events/s.

#### Step 4: Give each thread its own line

**Per-thread striping** splits one logical counter into several slots, called *stripes*. Each worker adds only to its own stripe, and each stripe sits on a separate cache line. The line can then stay in that core's cache, so no transfer is needed for most updates.

```c
#define CACHE_LINE 64
#define NSTRIPES   16

typedef struct {
    alignas(CACHE_LINE) _Atomic uint64_t value;  /* sizeof(stripe_t) becomes 64 */
} stripe_t;

static stripe_t stripes[NSTRIPES];               /* static storage starts at zero */

static void counter_add(unsigned worker_id, uint64_t n) {
    /* Still atomic: a reader loads this slot, and two IDs may map to it. */
    atomic_fetch_add(&stripes[worker_id % NSTRIPES].value, n);
}
```

`alignas(CACHE_LINE)` makes each struct start on a 64-byte boundary. The compiler pads it out to 64 bytes: 8 for the number and 56 unused.

#### Step 5: Aggregate on read

No single variable now holds the total. **Aggregate on read** means computing it only when someone asks, by summing the stripes.

```c
static uint64_t counter_read(void) {
    uint64_t sum = 0;
    for (unsigned i = 0; i < NSTRIPES; i++)
        sum += atomic_load(&stripes[i].value);   /* read each slot indivisibly */
    return sum;
}
```

You have moved the cost from the frequent operation (writing) to the rare one (reading).

```mermaid
flowchart LR
    W0["Worker 0"] -->|fetch-add| S0["Stripe 0 on line A"]
    W1["Worker 1"] -->|fetch-add| S1["Stripe 1 on line B"]
    W2["Worker 2"] -->|fetch-add| S2["Stripe 2 on line C"]
    S0 --> R["Reader sums on demand"]
    S1 --> R
    S2 --> R
```

<!-- tapestry-visual:start id=ch04.it01.v1 -->
> [!info]- Visual Pending (`ch04.it01.v1` — failed)
> *One sheet forces turns; separate sheets allow parallel counting, with the adding done at read time.*
> Run `loom weave visuals syseng_01_systems_performance_concurrency_and_distributed_backends` to retry rendering. (Profile 'Profile 19' is not authenticated for mistral.)
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, a clerk is a core, a sheet is a cache line, and the supervisor is the reader. The analogy breaks in one place: two clerks could easily write in separate columns of one sheet at once, but two cores **cannot** write separate variables on one cache line at once.

#### Step 6: Confirm with a thread sweep

This program runs all four designs.

```c
/* cc -O2 -std=c11 -pthread hot_counter.c -o hot_counter */
#define _POSIX_C_SOURCE 200809L
#include <pthread.h>
#include <stdalign.h>
#include <stdatomic.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define CACHE_LINE  64
#define MAX_THREADS 16
#define ITERS       10000000ULL

static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static uint64_t locked_total;                                   /* design 1 */
static _Atomic uint64_t shared_total;                           /* design 2 */
static alignas(CACHE_LINE) _Atomic uint64_t packed[MAX_THREADS];/* design 3 */
typedef struct { alignas(CACHE_LINE) _Atomic uint64_t value; } stripe_t;
static stripe_t padded[MAX_THREADS];                            /* design 4 */

typedef struct { int design; int id; } job_t;

static void *worker(void *arg) {
    job_t job = *(job_t *)arg;
    for (uint64_t i = 0; i < ITERS; i++) {
        switch (job.design) {
        case 1:
            pthread_mutex_lock(&lock);
            locked_total++;
            pthread_mutex_unlock(&lock);
            break;
        case 2: atomic_fetch_add(&shared_total, 1);           break;
        case 3: atomic_fetch_add(&packed[job.id], 1);         break;
        case 4: atomic_fetch_add(&padded[job.id].value, 1);   break;
        }
    }
    return NULL;
}

static uint64_t read_total(int design) {
    if (design == 1) return locked_total;   /* called after all joins */
    if (design == 2) return atomic_load(&shared_total);
    uint64_t sum = 0;
    for (int i = 0; i < MAX_THREADS; i++)
        sum += design == 3 ? atomic_load(&packed[i])
                           : atomic_load(&padded[i].value);
    return sum;
}

int main(int argc, char **argv) {
    if (argc != 3) {
        fprintf(stderr, "usage: %s design(1-4) threads(1-16)\n", argv[0]);
        return 1;
    }
    int design = atoi(argv[1]), n = atoi(argv[2]);
    if (design < 1 || design > 4 || n < 1 || n > MAX_THREADS) return 1;

    pthread_t thread[MAX_THREADS];
    job_t job[MAX_THREADS];
    struct timespec start, end;

    clock_gettime(CLOCK_MONOTONIC, &start);
    for (int i = 0; i < n; i++) {
        job[i] = (job_t){ design, i };
        if (pthread_create(&thread[i], NULL, worker, &job[i]) != 0) return 1;
    }
    for (int i = 0; i < n; i++) pthread_join(thread[i], NULL);
    clock_gettime(CLOCK_MONOTONIC, &end);

    double secs = (end.tv_sec - start.tv_sec)
                + (end.tv_nsec - start.tv_nsec) / 1e9;
    printf("design=%d threads=%d total=%llu expected=%llu M/s=%.1f\n",
           design, n,
           (unsigned long long)read_total(design),
           (unsigned long long)(ITERS * (uint64_t)n),
           ITERS * (double)n / secs / 1e6);
    return 0;
}
```

```sh
for d in 1 2 3 4; do for t in 1 2 4 8; do ./hot_counter $d $t; done; done
```

An illustrative shape in million increments per second (not measured, so run it and compare):

| Threads | 1: mutex | 2: shared atomic | 3: packed stripes | 4: padded stripes |
| --- | --- | --- | --- | --- |
| 1 | 60 | 180 | 180 | 180 |
| 2 | 20 | 50 | 50 | 360 |
| 4 | 12 | 30 | 30 | 710 |
| 8 | 8 | 20 | 22 | 1400 |

Check two things. First, `total` must equal `expected`, because a fast wrong counter is useless. Second, designs 3 and 4 differ only in layout, so a large gap between them points to false sharing.

### Faded Example

A file server counts bytes sent. The worker count is known only at runtime, so the stripes live on the heap. Fill the five blanks.

> [!question] Complete the striped byte counter
>
> 
>
```c
typedef struct {
    ________(1) _Atomic uint64_t bytes;
} byte_stripe_t;

byte_stripe_t *bytes_create(size_t nworkers) {   /* nworkers > 0 */
    byte_stripe_t *s = aligned_alloc(________(2), nworkers * sizeof *s);
    if (s == NULL) return NULL;
    for (size_t i = 0; i < nworkers; i++) atomic_init(&s[i].bytes, 0);
    return s;
}

ssize_t send_counted(byte_stripe_t *s, size_t id, int fd,
                     const void *buf, size_t len) {
    ssize_t n = write(fd, buf, len);
    if (n > 0) ________(3)(&s[id].bytes, ________(4));
    return n;
}

uint64_t bytes_total(byte_stripe_t *s, size_t nworkers) {
    uint64_t sum = 0;
    for (size_t i = 0; i < nworkers; i++) sum += ________(5);
    return sum;
}
```

> [!check]- Answer & Why
>
> 1. `alignas(CACHE_LINE)` pads each stripe to a full line. Without it the counter is still correct, but neighbors falsely share.
> 2. `CACHE_LINE`. Plain `malloc` does not promise 64-byte alignment, so stripes could straddle line boundaries.
> 3. `atomic_fetch_add`.
> 4. `(uint64_t)n`, not `len`. A write can be partial, and `-1` means an error, so only bytes the kernel accepted are counted.
> 5. `atomic_load(&s[i].bytes)`, which reads a stripe safely while its worker keeps adding.

### Boundary Conditions & Failure Modes

**The sum is not a snapshot.** The reader visits stripes one at a time while writers continue. For a counter that only goes up, the result lies between the true total when the read began and the true total when it ended. That is usually fine for dashboards and wrong for exact decisions.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Each caller needs a unique number | Stripes give no single "old value" | Use one shared fetch-add |
| A hard limit must never be exceeded | Sum-then-check lets threads pass together | Check the value returned by one shared fetch-add |
| Reads are as frequent as writes | Each read visits every stripe's line | Keep one atomic, or re-measure both designs |
| Millions of separate counters | 64 bytes per stripe per counter bloats memory | Stripe only the hot ones |
| Counter is updated rarely | Extra code, no visible gain | Leave the simple version |
| More threads than stripes | Some threads share a stripe and contend | Still correct; add stripes if the profile shows it |

**Line size varies.** Some processors, including Apple's M-series, use 128-byte lines, and some x86 processors fetch lines in pairs. If padded stripes still interfere, test with 128.

**The gain is bounded.** If the counter is only a small fraction of each request's time, removing its cost speeds up the service by only a small amount, as Amdahl's limit predicts.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A service with 32 workers keeps two statistics, `requests` and `errors`, both updated on the request path. Without looking above, write:
>
> - the data layout,
> - `record(worker_id, failed)`,
> - a function returning both totals.
>
> Then name the evidence that would show your change worked.

> [!check]- Answer & Why
>
> 
>
```c
#define WORKERS 32
typedef struct {
    alignas(64) _Atomic uint64_t requests;
    _Atomic uint64_t errors;            /* same writer, same line: fine */
} stats_t;
static stats_t stats[WORKERS];

void record(unsigned id, int failed) {  /* id is in 0..WORKERS-1 */
    atomic_fetch_add(&stats[id].requests, 1);
    if (failed) atomic_fetch_add(&stats[id].errors, 1);
}

void totals(uint64_t *req, uint64_t *err) {
    *req = 0;
    *err = 0;
    for (unsigned i = 0; i < WORKERS; i++) {
        *req += atomic_load(&stats[i].requests);
        *err += atomic_load(&stats[i].errors);
    }
}
```
>
> **Why this layout:** pad between *writers*, not between every field. One worker writing two fields on its own line causes no transfers between cores.
>
> **Evidence:** run the same load before and after. The self time in `record` should shrink in the on-CPU profile, completed rate should rise if this was the bottleneck, and a thread sweep should keep climbing. Totals must match the number of requests sent once the workers stop.
>
> The two totals are not one combined snapshot, so a live error ratio is approximate.

> [!question] Transfer: the in-flight limit  
> A teammate stripes an "in-flight requests" count. A request adds 1 on the worker that accepts it and subtracts 1 on whichever worker finishes it. New requests are rejected when the summed value reaches 100. What can go wrong, and what would you write instead?

> [!check]- Answer & Why  
> **The sum can be a value that never existed.** Suppose the reader has already passed stripe 0 while it held 0. A request then starts on worker 0 and finishes on worker 1 before the reader reaches stripe 1. The reader sees only the subtraction and computes -1, which in an unsigned type is an enormous number.
>
> **The check also races.** Many threads can each read 99 and all admit a request.
>
> Use one shared atomic and decide from the returned value:
>
> 
>
```c
if (atomic_fetch_add(&in_flight, 1) >= 100) {
    atomic_fetch_sub(&in_flight, 1);   /* undo and reject */
    return REJECTED;
}
/* admitted: subtract 1 when the request finishes */
```
>
> This never admits more than 100 at once, though it may briefly reject a request just as space frees up. It keeps the shared cache line, which is the price of an exact limit. Measure whether that price matters at your request rate.

### Retention Anchors

**Decision triggers**

- Lock waits on a simple statistic: consider fetch-add.
- High self time in an atomic update that will not scale with threads: suspect a shared cache line.
- Frequent writes and rare, approximate reads: stripe, pad and sum on demand.
- A unique number or a hard limit: keep one shared atomic.

**Invariants**

- Every update goes to exactly one stripe, atomically.
- The total is the sum of **all** stripes.
- Stripes with different writers sit on different cache lines.

**Common error traps**

- "No lock, so no contention." Cores still take turns owning the line.
- "Separate variables, so independent." Only separate *lines* are independent.
- "The sum is exact right now." It is exact only when no writer is active.
