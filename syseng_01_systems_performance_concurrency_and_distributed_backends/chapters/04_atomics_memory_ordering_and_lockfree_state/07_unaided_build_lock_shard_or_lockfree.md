## Unaided Build: Lock, Shard or Lock-Free?

### Advance Organizer

**Goal.** You get a piece of shared state and a workload you haven't seen. You choose a design, build it, and show that no item is lost or duplicated under stress.

**When this applies.** A profile shows threads waiting on, or fighting over, shared state, and you must decide what to change.

**What you already have:**

- **Sharding (ch03.it05):** split one hot lock into several, each guarding its own slice of the state.
- **Striped counters (ch04.it01):** give each thread its own atomic slot, and add the slots when reading.
- **SPSC ring (ch04.it04):** one producer and one consumer hand items over, each owning one index.
- **ABA and reclamation (ch04.it06):** a CAS can succeed after a value changed and changed back, so use version tags, and delay freeing memory that others may still read.

**Three new tools:**

| Tool | Plain meaning |
| --- | --- |
| **Access-pattern analysis** | A short written list of who touches the state, how often, what must change together, and how the work spreads. |
| **Measured design choice** | A prediction and a target written first, then a baseline, one change, and the same harness again. |
| **Conservation invariant test** | A stress test proving that every item is accounted for exactly once, or that every quantity moved is explained. |

---

A backend hands each request a buffer from a shared **pool** (a fixed set of reusable buffers). The list of free buffers sits behind one mutex. The numbers below are **illustrative**, not measurements from a real machine.

```text
[Illustrative] one global mutex; one "pair" = one get + one put
threads    million pairs/s
   1            24
   2            11
   4             8
   8             6

off-CPU profile at 8 threads (share of blocked time)
  pthread_mutex_lock <- pool_get    52%
  pthread_mutex_lock <- pool_put    45%
```

> [!question] Entry Prediction  
> A teammate says: "Locks are slow. Replace the mutex with a CAS retry loop on the head of the free list."
>
> 1. Will 8-thread throughput now scale up?
> 2. What new way of corrupting the pool could appear?

> [!check]- Answer & Why
>
> 1. **Probably not.** All 8 threads still write one head word, which lives on one cache line. That line can be writable by only one core at a time, so its ownership still travels from core to core. Failed CAS attempts add retries.
> 2. **ABA.** A thread can install a stale "next" pointer, which puts a buffer that is in use back on the free list. Two requests then write into the same bytes.
>
> The problem is the **sharing**. Swapping the synchronization tool does not remove it.

---

### Conceptual Why + Worked Example

#### Why more threads stop helping

If every operation needs exclusive use of the same cache line for a time $t_{\text{excl}}$, then operations happen one after another:

$$
X_{\max} \approx \frac{1}{t_{\text{excl}}}
$$

Here $X_{\max}$ is the highest number of operations per second. With an illustrative $t_{\text{excl}} = 80$ ns, that is 12.5 million operations per second. A pair is two operations, so about 6 million pairs per second. Adding threads adds waiters, not capacity to complete work.

A design can only beat this ceiling by making the serialized time shorter, or by **having more than one thing to serialize on**.

#### The procedure

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Analyse the access pattern | The pattern decides which designs are even correct. |
| 2 | Write the conservation test and see it fail on a planted bug | A test that has never failed may be checking nothing. |
| 3 | Measure the baseline and state a target | Without a target, any speedup looks like success. |
| 4 | Pick the simplest design that removes the sharing, and predict the result | A wrong prediction shows your model is wrong. |
| 5 | Implement | Change one thing. |
| 6 | Audit, then time with the same harness, then keep or revert | Correctness comes before speed. |

#### Step 1: Access-pattern analysis

| Question | Buffer pool | What it implies |
| --- | --- | --- |
| Who writes, and how often? | Every worker, twice per request | Write-heavy, so tricks that only speed up reads won't help. |
| What must change together? | A free list's contents and its size | This is the protected invariant. |
| Does a caller need one particular item? | No, any free buffer will do | The pool can be split freely. |
| Who returns an item? | The same thread that took it | Each thread can stay on its own slice. |
| Who needs an exact global view? | Only the audit after shutdown | No global lock is needed during the run. |

#### Steps 3 and 4: Target and design

**Target, written first:** at least 5 times the baseline pairs per second at 8 threads.

**Worth doing at all?** Check the wall-clock decomposition of a real request. If pool operations are only 2% of it, even a 10-times-faster pool gives $1/(0.98 + 0.02/10) \approx 1.018$, or 1.8%. Here we assume the profile showed the pool is a large share.

Use this ladder to pick a candidate.

```mermaid
flowchart TD
    A["Written access-pattern analysis"] --> B{"One producer thread handing items to one consumer thread?"}
    B -- yes --> R["SPSC ring buffer"]
    B -- no --> C{"Only adding to a total, and an inexact read is fine?"}
    C -- yes --> S["Per-thread striped atomics"]
    C -- no --> D{"Whole invariant fits in one machine word?"}
    D -- yes --> E["One atomic or CAS loop"]
    D -- no --> F{"Readers need a complete version and writes are rare?"}
    F -- yes --> P["Publish by pointer with deferred reclamation"]
    F -- no --> G{"Can the work be split by key or by any-item-will-do?"}
    G -- yes --> H["Per-shard locks"]
    G -- no --> I["One mutex with a short critical section"]
    R --> M{"Audit passes and target met?"}
    S --> M
    E --> M
    P --> M
    H --> M
    I --> M
    M -- yes --> K["Keep it and stop"]
    M -- no --> A
```

The pool can be split, so choose **per-shard locks**. Each thread gets a **home shard**, the slice it tries first.

**Prediction:** with 8 threads and 8 shards, the common path shares no lock between threads, so throughput should rise roughly with thread count while cores last.

#### Steps 2 and 5: One program for baseline, design and audit

```c
#define _POSIX_C_SOURCE 200809L
#include <pthread.h>
#include <sched.h>
#include <stdatomic.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#ifndef NSHARD
#define NSHARD 8                 /* -DNSHARD=1 builds the baseline */
#endif
#define NBUF 1024
#define OPS  1000000
/* Not assert(): -DNDEBUG would delete the checks and their side effects. */
#define CHECK(c) do { if (!(c)) { fprintf(stderr, "FAIL line %d: %s\n", \
                      __LINE__, #c); abort(); } } while (0)

typedef struct {
    _Alignas(64) pthread_mutex_t lock;  /* keeps shards on separate lines */
    int top;
    int ids[NBUF];                      /* room for every buffer */
} shard_t;

static shard_t shard[NSHARD];
#ifdef AUDIT
static atomic_int held[NBUF];    /* 1 while some worker owns buffer i */
static int payload[NBUF];        /* plain memory, like real buffer bytes */
#endif

static void pool_init(void) {
    for (int s = 0; s < NSHARD; s++)
        CHECK(pthread_mutex_init(&shard[s].lock, NULL) == 0);
    for (int i = 0; i < NBUF; i++) {
#ifdef AUDIT
        shard_t *s = &shard[0];          /* lopsided start forces stealing */
#else
        shard_t *s = &shard[i % NSHARD];
#endif
        s->ids[s->top++] = i;
    }
}

static int pool_get(int home) {
    for (int k = 0; k < NSHARD; k++) {   /* home first, then the others */
        shard_t *s = &shard[(home + k) % NSHARD];
        pthread_mutex_lock(&s->lock);
        int id = s->top > 0 ? s->ids[--s->top] : -1;
        pthread_mutex_unlock(&s->lock);  /* never hold two: no circular wait */
        if (id >= 0) return id;
    }
    return -1;
}

static void pool_put(int home, int id) {
    shard_t *s = &shard[home];
    pthread_mutex_lock(&s->lock);
    s->ids[s->top++] = id;
    pthread_mutex_unlock(&s->lock);
}

static void *worker(void *arg) {
    int me = (int)(intptr_t)arg;
    for (int n = 0; n < OPS; n++) {
        int id = pool_get(me % NSHARD);
        CHECK(id >= 0);          /* at most 64 of 1024 are ever held */
#ifdef AUDIT
        /* relaxed: the test must not add ordering that hides a pool bug */
        CHECK(atomic_exchange_explicit(&held[id], 1,
              memory_order_relaxed) == 0);          /* duplicate owner? */
        payload[id] = me;
        if (n % 1000 == 0) sched_yield();           /* invite overlap */
        CHECK(payload[id] == me);
        CHECK(atomic_exchange_explicit(&held[id], 0,
              memory_order_relaxed) == 1);
        pool_put((me + n) % NSHARD, id);            /* cross-shard returns */
#else
        pool_put(me % NSHARD, id);
#endif
    }
    return NULL;
}

int main(int argc, char **argv) {
    int nt = argc > 1 ? atoi(argv[1]) : 8;
    CHECK(nt >= 1 && nt <= 64);
    pool_init();
    pthread_t t[64];
    struct timespec a, b;
    clock_gettime(CLOCK_MONOTONIC, &a);
    for (int i = 0; i < nt; i++)
        CHECK(pthread_create(&t[i], NULL, worker, (void *)(intptr_t)i) == 0);
    for (int i = 0; i < nt; i++)
        CHECK(pthread_join(t[i], NULL) == 0);
    clock_gettime(CLOCK_MONOTONIC, &b);

    int seen[NBUF] = {0};        /* conservation: each ID exactly once */
    for (int s = 0; s < NSHARD; s++)
        for (int j = 0; j < shard[s].top; j++) seen[shard[s].ids[j]]++;
    for (int i = 0; i < NBUF; i++) CHECK(seen[i] == 1);

    double sec = (b.tv_sec - a.tv_sec) + (b.tv_nsec - a.tv_nsec) / 1e9;
    printf("threads=%d shards=%d Mpairs/s=%.1f audit=OK\n",
           nt, NSHARD, nt * (double)OPS / sec / 1e6);
}
```

**What the test catches:**

- **Duplicate:** the `held` flag fails at the moment two threads own one buffer.
- **Loss:** the final audit finds an ID with `seen == 0`.
- **Why per ID, not totals:** one lost buffer plus one duplicated buffer still adds up to 1024.
- **Unsafe ordering:** ThreadSanitizer (TSan), a compiler tool that reports data races while the program runs, watches the plain `payload` accesses.

#### Step 6: Audit first, then time

```bash
cc -std=c11 -O2 -pthread -DAUDIT pool.c -o audit && ./audit 8
cc -std=c11 -O1 -g -fsanitize=thread -pthread -DAUDIT pool.c -o tsan && ./tsan 8
cc -std=c11 -O2 -pthread -DNSHARD=1 pool.c -o base
cc -std=c11 -O2 -pthread pool.c -o sharded
for n in 1 2 4 8; do ./base $n; ./sharded $n; done
```

**Sabotage check:** delete the lock and unlock in `pool_put`, then rebuild `audit` and `tsan`. At least one should report a failure. If neither does, strengthen the test before trusting it. Then restore the lock.

The timing builds leave the checks out because the packed `held` flags would cause false sharing and distort the result.

This harness is **closed-loop**: each thread waits for one operation before starting the next. It compares maximum throughput. For a p99 latency claim, use your open-loop harness from ch01.it02 at a fixed offered rate.

#### The rival: a lock-free stack, built and judged fairly

A **Treiber stack** is a linked list used as a stack, with its head updated by CAS. Without a version tag, this interleaving breaks it:

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant H as Free list
    participant T2 as Thread 2
    Note over H: A then B then C
    T1->>H: reads head A and next B
    Note over T1: paused
    T2->>H: pops A
    T2->>H: pops B
    T2->>H: pushes A back
    Note over H: A then C, while T2 holds B
    T1->>H: CAS from A to B succeeds
    Note over H: B then C, although T2 still holds B
    T2->>H: later pushes B
    Note over H: B points to itself and C is unreachable
```

The result is both a **duplicate** (B) and a **loss** (C). The fix packs a tag and an index into one 64-bit word, and every successful change bumps the tag:

```c
static _Atomic uint64_t head;        /* high: tag, low: index+1, 0 = empty */
static _Atomic uint32_t next[NBUF];  /* links, also stored as index+1 */
#define IDX(h) ((uint32_t)(h))
#define TAG(h) ((uint32_t)((h) >> 32))
#define PACK(t, i) (((uint64_t)(t) << 32) | (uint32_t)(i))

static int pop(void) {
    uint64_t old = atomic_load_explicit(&head, memory_order_acquire);
    while (IDX(old) != 0) {
        uint32_t nx = atomic_load_explicit(&next[IDX(old) - 1],
                                           memory_order_relaxed);
        if (atomic_compare_exchange_weak_explicit(&head, &old,
                PACK(TAG(old) + 1, nx),
                memory_order_acquire, memory_order_acquire))
            return (int)IDX(old) - 1;
    }
    return -1;
}

static void push(int id) {
    uint64_t old = atomic_load_explicit(&head, memory_order_relaxed);
    do {
        atomic_store_explicit(&next[id], IDX(old), memory_order_relaxed);
    } while (!atomic_compare_exchange_weak_explicit(&head, &old,
                 PACK(TAG(old) + 1, id + 1),
                 memory_order_release, memory_order_relaxed));
}
```

A stale `nx` is harmless here: the tag has moved on, so the CAS fails and retries. The release in `push` pairs with the acquire in `pop`.

| threads (**illustrative**) | 1 mutex | tagged CAS stack | 8 shards |
| --- | --- | --- | --- |
| 1 | 24 | 30 | 24 |
| 2 | 11 | 14 | 47 |
| 4 | 8 | 9 | 92 |
| 8 | 6 | 7 | 175 |

**Measured design choice:** the CAS stack is correct but misses the target, while shards meet it. Keep the shards. Your real numbers will differ, so let your own table decide.

Lock-free still has a real advantage: a thread paused mid-operation cannot block everyone else, whereas a paused lock holder can start a convoy (ch03.it07). It guarantees that *some* thread makes progress. It does not guarantee speed.

---

### Faded Example

**New workload.** A warehouse service moves stock between 1,024 items. Eight threads run `move_stock(from, to, qty)`. Both balances must change together, and stock must never go negative. Items are chosen evenly. One mutex is the measured bottleneck.

```c
#define NITEM 1024
#define NLOCK 64
#define START 1000L
static pthread_mutex_t lk[NLOCK];   /* initialised before threads start */
static long stock[NITEM];           /* all set to START before threads start */

/* returns 1 if moved, 0 if the source had too little */
static int move_stock(int from, int to, long qty) {
    int a = from % NLOCK, b = to % NLOCK;
    int first  = /* (1) */;
    int second = /* (2) */;
    pthread_mutex_lock(&lk[first]);
    if (/* (3) */) pthread_mutex_lock(&lk[second]);
    int ok = stock[from] >= qty;
    if (ok) { stock[from] -= qty; stock[to] += qty; }
    /* (4) release what you took */
    return ok;
}

/* In each worker; row delta[me] is private to that worker. */
if (move_stock(f, t, q)) { delta[me][f] -= q; delta[me][t] += q; }

/* After joining all workers. */
for (int i = 0; i < NITEM; i++) {
    long expected = START;
    for (int w = 0; w < nworkers; w++) expected += /* (5) */;
    CHECK(/* (6) */);
}
```

> [!question] Fill the gaps  
> Complete (1) to (6). Then answer (7): why is checking only that the total stock equals `NITEM * START` too weak? And (8): why not make each `stock[i]` an atomic and drop the locks?

> [!check]- Answer & Why
>
> 1. `a < b ? a : b`
> 2. `a < b ? b : a`. Every thread takes locks in ascending order, so no circular wait can form.
> 3. `second != first`. Two items can map to the same lock, and locking a default mutex twice from one thread is an error that typically hangs.
> 4. Release in this way:
>
>    
>
   ```c
   if (second != first) pthread_mutex_unlock(&lk[second]);
   pthread_mutex_unlock(&lk[first]);
   ```
> 5. `delta[w][i]`
> 6. `stock[i] == expected && stock[i] >= 0`
> 7. A move applied **twice**, or to the **wrong pair** of items, still preserves the total. Per-item accounting exposes both.
> 8. The check `stock[from] >= qty` and the two updates form one invariant spanning two words. Separate atomics let another thread slip in between the check and the subtraction.
>
> **Still to do before shipping:** plant a bug, run TSan, and compare with the single-mutex baseline on the same harness. Adjacent mutexes may share a cache line, so pad them if measurement shows false sharing.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| One key takes most of the traffic | Sharding leaves that shard as hot as the old lock | Redesign the hot key's state, for example by striping it if it is only a total. |
| One thread gets and another puts | Home shards drain, and the steal path scans many locks | Redo the analysis, since the handoff is now the pattern. |
| A reader needs one exact global value | Reading shards one at a time mixes different moments | Lock all shards in order, or accept and document the inexact read. |
| Slow work happens inside the lock | Sharding only hides it | Move the work outside the lock first. |
| Version tag wraps around | A very long pause across exactly $2^{32}$ changes would fool the CAS | Very unlikely here, but state the assumption. |
| Tests pass | Unexecuted interleavings remain unchecked | Run long and repeatedly, on the target hardware. |
| TSan is silent | It reports data races, not every logic bug; ABA on atomics is not itself a data race | Keep the conservation test. |

Cache lines are 64 bytes on many processors and larger on some, so check your target before choosing the padding.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the session table
>
> - A table holds 200,000 sessions, loaded at startup. None are added or removed.
> - 16 threads handle requests. Each looks up one session and updates `hits` and `last_seen`, which must always agree.
> - Under the single mutex, each thread also formats a log line.
> - Every 10 seconds a reporter adds up all `hits`. A slightly inexact total is acceptable.
> - Sessions are accessed evenly. Throughput at 16 threads is lower than at 2.
>
> Write: (a) the access-pattern analysis, (b) your changes in order, (c) the conservation test, and (d) how you decide to keep the design.

> [!check]- Answer & Why  
> **(a)** All 16 threads write. The invariant is the pair `hits` and `last_seen` **within one session**. Operations touch one key, keys are spread evenly, the table's structure never changes, and the only global read may be inexact.
>
> **(b)** First move log formatting outside the lock and measure again, because it is the cheapest change and may be most of the hold time. If lock wait still dominates, use per-shard locks chosen by hashing the session ID, with more shards than threads (try 64 and 256). The reporter locks one shard at a time.
>
> Two separate atomics would let a reader see a new `hits` with an old `last_seen`. Packing both into one word and using CAS is a valid rival only if both fit.
>
> **(c)** Each worker counts privately how many requests it sent to each session. After joining, require `hits[s]` to equal the sum of those counts for **every** `s`. To test the pairing, have the audit build write the new `hits` value into `last_seen`, and let an auditor thread check they are equal under the shard lock. Plant a bug to see each check fail, and run TSan.
>
> **(d)** State the target before changing anything. Sweep 1, 2, 4, 8 and 16 threads with the same harness. Check p99 with the open-loop harness. Keep the simplest design that meets the target.

> [!question] Transfer: the routing table  
> 32 threads read a routing table on every request. One admin thread replaces the **whole** table every few seconds. Each request must see one complete version. A teammate proposes 64 shard locks over the entries. What do you choose, what is the main danger, and what do you conserve?

> [!check]- Answer & Why  
> **Shard locks are the wrong shape.** They keep each entry consistent, not the whole version, so a request could mix old and new routes. Readers would also write to lock words on every request.
>
> **Choose prepare-then-publish.** Build the new table privately, publish its pointer with a release store, and have each request do **one** acquire load and use that pointer throughout.
>
> **Main danger:** freeing the old table while a reader still uses it. Use deferred reclamation, freeing only after every reader that could hold the old pointer has moved past it.
>
> **Conserve versions:** every published table is exactly one of current, awaiting reclamation, or freed once. Also check that no reader touches a freed table, using AddressSanitizer, a tool that reports use of freed memory.
>
> Here a lock-free read path **is** the right choice, because the access pattern calls for it: reads are constant, writes are rare, and the invariant is "one whole version".

---

### Retention Anchors

**Decision triggers**

| You notice | First candidate |
| --- | --- |
| One producer, one consumer | SPSC ring |
| A total that is updated often and read rarely | Striped atomics |
| Invariant fits one word | Atomic or CAS |
| Rare replacement, constant reads | Pointer publication plus deferred reclamation |
| Independent keys or interchangeable items | Per-shard locks |
| Invariant spans several keys | Locks in one global order |

**Invariants**

- Every item is accounted for **exactly once**.
- Choose a test that would **catch the bug**: per item beats totals.
- Predict first, change one thing, and reuse the same harness.

**Error traps**

- "Lock-free is the default best." One contended word is still one contended cache line.
- "More threads will help." They cannot raise a serialized ceiling.
- "It passed once." Show the test can fail, then run it repeatedly.
- Timing with audit flags on, which measures your test instead of your design.

**One-line recall:** analyse the pattern, remove the sharing if you can, prove conservation, and let measurement decide.
