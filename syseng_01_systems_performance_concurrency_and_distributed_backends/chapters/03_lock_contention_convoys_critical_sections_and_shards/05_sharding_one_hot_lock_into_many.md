## Sharding: One Hot Lock into Many

### Advance Organizer

**Goal.** From a blank file, you will build a hash map whose single lock is split into several. You will also predict its throughput before running it, both when requests spread evenly over keys and when one key is far more popular than the rest.

**Refreshers.**

- *Why More Threads Can Mean Less Throughput:* once one lock is saturated, extra threads only wait in line and add contention overhead.
- *Fine-Grained Locks and Deadlock:* if a thread can hold two locks at once, all threads must take them in one global order to prevent circular wait.

**When this procedure applies.** You have evidence that one lock is the bottleneck, and most operations under it touch just **one key**.

#### The slow backend

A session service counts requests per user. It has 16 worker threads on 16 cores, and one mutex guards the whole map. These numbers are illustrative.

| Threads | Requests/s |
| --- | --- |
| 1 | 121k |
| 2 | 238k |
| 4 | 410k |
| 8 | 440k |
| 16 | 390k |

The off-CPU profile covers 5 seconds, or 80 thread-seconds:

```text
worker;map_add;pthread_mutex_lock;futex_wait    ~63 thread-seconds blocked
```

(A *futex wait* is how Linux puts a thread to sleep until a lock may be free.)

The sweep flattens, cores sit idle, and blocked time points at one lock. Timing each request shows about 2 µs of work that needs the lock and 6 µs that does not.

> [!question] Entry Prediction  
> You replace the one lock with **16 locks**, each guarding one sixteenth of the keys. The one-lock limit was 500k requests/s (one request per 2 µs).
>
> Predict the new limit when (a) keys are equally popular, and (b) 30% of all requests ask for the same key. Is it $16 \times 500\text{k} = 8\text{M}$?

> [!check]- Answer & Why  
> Neither case reaches 8M.
>
> **(a) About 2.0M/s, which is 4×.** Each request takes 8 µs of a thread's time, so 16 threads can finish at most $16 / 8\,\mu s = 2$ million per second. The threads run out before the locks do.
>
> **(b) About 1.45M/s, which is 2.9×.** One key cannot be split across locks. Its lock receives the 30% plus its share of everything else, and that one lock limits the whole service.
>
> These are upper limits. A real run lands at or below them.

---

### Conceptual Why + Worked Example

#### Step 1: Know what you are splitting

A **hash table with buckets** is an array of slots. Each slot, called a **bucket**, holds a short linked list, called a **chain**. A **hash function** turns a key into a scrambled-looking number, and the same key always gives the same number. That number chooses the bucket.

With 4 buckets and made-up hash values:

| Key | hash(key) | hash mod 4 | Result |
| --- | --- | --- | --- |
| 7 | 13 | 1 | starts the chain in bucket 1 |
| 12 | 22 | 2 | starts the chain in bucket 2 |
| 31 | 9 | 1 | joins key 7 in bucket 1's chain |

Looking up key 31 means hashing it, going to bucket 1 and walking that short chain. No other bucket is touched.

#### Step 2: Give each slice its own lock

That last fact is why splitting works. Operations on different buckets share no chain, so they need not exclude each other.

A **shard** is one independent slice of the map, with its own buckets and its own **per-shard lock**. The hash picks the shard first, then the bucket inside it.

```mermaid
flowchart LR
    K["key = 42"] --> H["h = mix(key)"]
    H -->|"high half of h picks the shard"| S1
    subgraph MAP["Sharded map with 3 shards"]
        direction TB
        S0["shard 0: lock 0 + own buckets"]
        S1["shard 1: lock 1 + own buckets"]
        S2["shard 2: lock 2 + own buckets"]
    end
    S1 -->|"h mod NB picks the bucket"| B["bucket 5 of shard 1"]
    B --> N1["node: key 42"]
    N1 --> N2["node: key 908"]
```

Before writing code, check the **protected invariant**. The old lock protected chain links, values and the key count. Each chain and value belongs to exactly one shard, and the count can be kept per shard. So the rule becomes:

> Every field in a shard is read or written only while holding that shard's lock.

The same key always hashes to the same shard. Therefore two threads updating one key always meet at the same lock.

#### Step 3: Build it from a blank file

`busy_ns` burns CPU for a chosen time. It stands in for real work, so that the lock-held and lock-free durations are known.

```c
/* shmap.c   build: gcc -O2 -Wall -pthread shmap.c -o shmap
 *           run:   ./shmap THREADS SHARDS HOT_PERCENT            */
#define _POSIX_C_SOURCE 200809L
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define MAX_SHARDS 64
#define NB         16384      /* buckets per shard: chains stay short  */
#define NKEYS      10000
#define OPS        100000     /* requests per thread                   */
#define CS_NS      2000       /* work that needs the lock              */
#define OUT_NS     6000       /* work that does not                    */

typedef struct node { uint64_t key, val; struct node *next; } node_t;

typedef struct {
    pthread_mutex_t lock;     /* guards every field below              */
    node_t *bucket[NB];
    size_t count;             /* keys stored in this shard             */
    uint64_t ops;             /* updates routed to this shard          */
} shard_t;

static shard_t shards[MAX_SHARDS];
static int nshards;           /* set before threads start, then fixed  */
static int hot_pct;

static uint64_t mix(uint64_t x) {              /* the hash function    */
    x ^= x >> 30; x *= 0xbf58476d1ce4e5b9ULL;
    x ^= x >> 27; x *= 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

static uint64_t now_ns(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return (uint64_t)t.tv_sec * 1000000000ULL + (uint64_t)t.tv_nsec;
}

static void busy_ns(uint64_t ns) {
    uint64_t end = now_ns() + ns;
    while (now_ns() < end) { }
}

/* High half picks the shard; the low bits pick the bucket. */
static size_t shard_index(uint64_t h) { return (h >> 32) % (unsigned)nshards; }

/* Caller must already hold s->lock. */
static node_t *find_locked(shard_t *s, uint64_t h, uint64_t key) {
    node_t *n = s->bucket[h % NB];
    while (n && n->key != key) n = n->next;
    return n;
}

static void map_add(uint64_t key, uint64_t delta) {
    uint64_t h = mix(key);                 /* outside: private data    */
    shard_t *s = &shards[shard_index(h)];  /* outside: nshards fixed   */
    pthread_mutex_lock(&s->lock);          /* lock ONLY this shard     */
    node_t *n = find_locked(s, h, key);
    if (!n) {                              /* miss: preload only here  */
        n = calloc(1, sizeof *n);
        if (!n) abort();
        n->key = key;
        n->next = s->bucket[h % NB];
        s->bucket[h % NB] = n;
        s->count++;
    }
    n->val += delta;                       /* protected update         */
    s->ops++;
    busy_ns(CS_NS);
    pthread_mutex_unlock(&s->lock);
}

static int map_get(uint64_t key, uint64_t *out) {
    uint64_t h = mix(key);
    shard_t *s = &shards[shard_index(h)];
    pthread_mutex_lock(&s->lock);
    node_t *n = find_locked(s, h, key);
    if (n) *out = n->val;                  /* copy out while locked    */
    pthread_mutex_unlock(&s->lock);
    return n != NULL;
}

static void *worker(void *arg) {
    uint64_t seed = *(uint64_t *)arg;      /* private random state     */
    for (int i = 0; i < OPS; i++) {
        seed += 0x9e3779b97f4a7c15ULL;
        uint64_t r = mix(seed);
        uint64_t key = (r % 100 < (uint64_t)hot_pct) ? 0 : (r >> 8) % NKEYS;
        busy_ns(OUT_NS);                   /* parse, serialize         */
        map_add(key, 1);
    }
    return NULL;
}

int main(int argc, char **argv) {
    if (argc != 4) return 2;
    int nthreads = atoi(argv[1]);
    nshards = atoi(argv[2]);
    hot_pct = atoi(argv[3]);
    if (nthreads < 1 || nthreads > 64 || nshards < 1 || nshards > MAX_SHARDS)
        return 2;

    for (int i = 0; i < nshards; i++)
        if (pthread_mutex_init(&shards[i].lock, NULL)) abort();
    for (uint64_t k = 0; k < NKEYS; k++) map_add(k, 0);   /* preload */
    for (int i = 0; i < nshards; i++) shards[i].ops = 0;

    pthread_t tid[64];
    uint64_t seed[64];
    uint64_t start = now_ns();
    for (int i = 0; i < nthreads; i++) {
        seed[i] = mix((uint64_t)i + 1);
        if (pthread_create(&tid[i], NULL, worker, &seed[i])) abort();
    }
    for (int i = 0; i < nthreads; i++) pthread_join(tid[i], NULL);
    double secs = (now_ns() - start) / 1e9;

    uint64_t total = (uint64_t)nthreads * OPS, busiest = 0, sum = 0, v = 0;
    for (int i = 0; i < nshards; i++)
        if (shards[i].ops > busiest) busiest = shards[i].ops;
    for (uint64_t k = 0; k < NKEYS; k++)
        if (map_get(k, &v)) sum += v;
    printf("T=%d N=%d hot=%d%%  %.0f ops/s  p_max=%.3f  sum_ok=%d\n",
           nthreads, nshards, hot_pct, total / secs,
           (double)busiest / total, sum == total);
    return 0;
}
```

Why the key choices matter:

| Choice | Causal reason |
| --- | --- |
| Hash before locking | It uses only the caller's key, so it is work outside the lock. |
| `nshards` never changes while running | Changing it could send one key to two different locks. |
| Separate hash bits for shard and bucket | Reusing the same bits can leave most buckets in each shard empty and chains long. |
| `map_get` copies the value | A returned pointer would let the caller read it after unlocking. |
| `ops` lives in the shard | It is updated safely and shows how uneven the traffic is. |
| `sum_ok` at the end | Every request adds 1, so a lost update makes the sum wrong. |

#### Step 4: Predict before you run

| Symbol | Meaning |
| --- | --- |
| $T$ | worker threads (here, no more than the number of cores) |
| $t_{cs}$ | time per request holding the lock |
| $t_{out}$ | time per request holding no lock |
| $p_{max}$ | fraction of all requests going to the busiest shard |
| $X$ | total requests per second |

There are two limits, and the lower one wins.

1. **Threads.** Each request occupies a thread for at least $t_{out} + t_{cs}$.
2. **Busiest lock.** It receives $X p_{max}$ requests each second, holding each for $t_{cs}$. It cannot be busy more than 100% of the time, so $X p_{max} t_{cs} \le 1$.

$$
X \le \min\left(\frac{T}{t_{out}+t_{cs}},\ \frac{1}{p_{max}\,t_{cs}}\right)
$$

Why can't the other shards carry on at full speed? A worker handles requests one after another. Sooner or later it draws one for the busy shard and waits there, unable to serve anything else.

#### Step 5: Account for hot-key skew

**Hot-key skew** means one key, or a few, receives far more than an equal share of requests. Let $h$ be the hot key's fraction of traffic and $N$ the number of shards. If the remaining traffic spreads evenly:

$$
p_{max} \approx h + \frac{1-h}{N}
$$

With $h = 0$ this is $1/N$. As $N$ grows very large it approaches $h$, not zero.

**Figure (svg_diagram): the tallest bar sets the lock limit (4 shards).**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-label="Shard load for uniform keys and for a 30 percent hot key">  
<title>Shard load, uniform versus hot key (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle">  
<text x="152" y="24" font-weight="bold">Uniform keys</text>  
<text x="472" y="24" font-weight="bold">30% hot key</text>  
<g fill="`#6b93c9`"><rect x="40" y="125" width="44" height="75" /><rect x="100" y="125" width="44" height="75" /><rect x="160" y="125" width="44" height="75" /><rect x="220" y="125" width="44" height="75" /><rect x="360" y="147.5" width="44" height="52.5" /><rect x="420" y="147.5" width="44" height="52.5" /><rect x="480" y="147.5" width="44" height="52.5" /><rect x="540" y="147.5" width="44" height="52.5" /></g>  
<rect x="360" y="57.5" width="44" height="90" fill="`#d9663f`" />  
<text x="62" y="118">25%</text><text x="122" y="118">25%</text><text x="182" y="118">25%</text><text x="242" y="118">25%</text>  
<text x="382" y="50">47.5%</text><text x="442" y="140">17.5%</text><text x="502" y="140">17.5%</text><text x="562" y="140">17.5%</text>  
<text x="62" y="218">S0</text><text x="122" y="218">S1</text><text x="182" y="218">S2</text><text x="242" y="218">S3</text>  
<text x="382" y="218">S0</text><text x="442" y="218">S1</text><text x="502" y="218">S2</text><text x="562" y="218">S3</text>  
<rect x="190" y="238" width="14" height="14" fill="`#d9663f`" /><text x="240" y="250">hot key</text>  
<rect x="320" y="238" width="14" height="14" fill="`#6b93c9`" /><text x="396" y="250">all other keys</text>  
</g>  
<line x1="30" y1="200" x2="280" y2="200" stroke="`#222222`" />  
<line x1="350" y1="200" x2="600" y2="200" stroke="`#222222`" />  
</svg>

#### Step 6: Work the numbers, then test them

Here $t_{cs} = 2\,\mu s$, $t_{out} = 6\,\mu s$ and $T = 16$, so the thread limit is 2.0M/s.

| Shards | $p_{max}$, uniform | Predicted limit | $p_{max}$, 30% hot | Predicted limit |
| --- | --- | --- | --- | --- |
| 1 | 1.000 | 0.50M | 1.000 | 0.50M |
| 4 | 0.250 | 2.00M | 0.475 | 1.05M |
| 16 | 0.063 | 2.00M | 0.344 | 1.45M |
| 64 | 0.016 | 2.00M | 0.311 | 1.61M |

```bash
for n in 1 4 16 64; do ./shmap 16 $n 0; ./shmap 16 $n 30; done
```

On a machine with fewer than 16 cores, use one thread per core and recompute the thread limit.

Expect measured values at or below the table. Sleeping and waking threads costs time that the model ignores. The gap is likely to be large when the busiest lock is near 100% utilization, as in the uniform 4-shard case. Check that the printed `p_max` matches your estimate and that `sum_ok=1`.

**The misconception to drop:** "N shards give N times the throughput." Going from 1 to 16 shards here gives at most 4× with uniform keys and 2.9× with the hot key. Sharding raises one limit, and then the next limit takes over. As in your earlier thread sweeps, a new ceiling still exists.

---

### Faded Example

A rate limiter has $T = 8$ threads on 8 cores, $t_{cs} = 4\,\mu s$, $t_{out} = 6\,\mu s$ and $N = 8$ shards.

**Part 1: prediction.** The first two steps are done for you.

- Thread limit: $8 / 10\,\mu s = 800\text{k/s}$
- One-lock limit: $1 / 4\,\mu s = 250\text{k/s}$
- Uniform keys, 8 shards: **____**
- One key takes 40% of traffic: $p_{max} =$ **____**, limit = **____**

**Part 2: code.** The service needs an exact total key count *at one instant*.

```c
size_t map_size(void) {
    size_t total = 0;
    /* (A) ______________________________ */
    for (int i = 0; i < nshards; i++) total += shards[i].count;
    /* (B) ______________________________ */
    return total;
}
```

> [!question] Fill the gaps  
> Complete both parts. Then say what would be lost if you locked, read and unlocked one shard at a time.

> [!check]- Answer & Why  
> **Part 1.**
>
> - Uniform: the lock limit is $8 / 4\,\mu s = 2\text{M/s}$, so the answer is $\min(800\text{k}, 2\text{M}) = 800\text{k/s}$. That is 3.2×, not 8×.
> - Skewed: $p_{max} = 0.4 + 0.6/8 = 0.475$. The lock limit is $1/(0.475 \times 4\,\mu s) \approx 526\text{k/s}$, about 2.1×.
>
> **Part 2.**
>
> 
>
```c
/* (A) */ for (int i = 0; i < nshards; i++) pthread_mutex_lock(&shards[i].lock);
/* (B) */ for (int i = nshards - 1; i >= 0; i--) pthread_mutex_unlock(&shards[i].lock);
```
>
> Taking locks in ascending index order is the global lock order, so two callers cannot form a circular wait. Holding all of them stops every writer, so the counts belong to the same instant. Reverse-order unlocking is a tidy convention; the acquisition order is what prevents deadlock.
>
> Locking one shard at a time is race-free for each read and blocks far less. But shards already counted can change while you count later ones, so the sum may match no single moment. That is fine for a dashboard, but not for enforcing an exact limit.
>
> The exact version stalls all shards, so keep it off the hot path.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| The lock was never the bottleneck | Throughput barely moves | Profile first. Sharding cannot speed up I/O or lock-free work. |
| One key dominates | Extra shards approach $1/(h\,t_{cs})$ and stop helping | Shorten $t_{cs}$, or change how often that key must be touched. |
| A global counter is updated under shard locks | Different locks do not exclude each other, so this is a data race | Keep counts per shard, or guard the global one with its own lock. |
| One operation touches two keys | Opposite lock order can deadlock | Lock by ascending shard index. |
| Both keys land in the same shard | Locking a default mutex twice hangs or is undefined | Lock it once. |
| Shard count changes during traffic | One key may be guarded by two locks | Keep it fixed, or stop all access while rebuilding and moving the entries. |
| More busy threads than cores | The formula overstates the thread limit | Use the core count for CPU-bound threads. |

**Choosing a shard count.** Estimate the busiest lock's utilization, $X_{target}\, p_{max}\, t_{cs}$. As a starting heuristic, not a law, aim below about 0.5. For uniform keys at 2M/s with a 2 µs critical section, that means $4/N \le 0.5$, so at least 8 shards. If $X_{target}\, h\, t_{cs}$ already exceeds 0.5, adding shards alone cannot meet this target.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Blank-file build  
> Close this page. Write a sharded map with `add` and `get`, a multithreaded driver, a hot-key option and a correctness check. Compile it, predict two configurations, then run them.

> [!check]- Answer & Why  
> Compare your file against these points:
>
> - Each shard owns a lock and the data that lock guards, because a shared chain under two locks is unprotected.
> - A key always maps to the same shard, so its updates exclude each other.
> - Shard and bucket selection use different hash bits, which keeps chains short.
> - Every mutex is initialized before the threads start.
> - `get` copies the value while locked.
> - The final sum equals the number of increments, which would expose lost updates. One passing run does not prove the code is race-free.
> - Both predictions were written down before the run, and measured values are explained against them.

> [!question] B. Unseen prediction and decision  
> A service has 12 threads on 12 cores, $t_{cs} = 3\,\mu s$, $t_{out} = 9\,\mu s$, 32 shards, and one key taking 50% of requests.
>
> 1. Predict the limit.
> 2. Which helps more: **(i)** going to 64 shards, or **(ii)** moving 1.5 µs of work from inside the lock to outside it?

> [!check]- Answer & Why  
> **1.** The thread limit is $12 / 12\,\mu s = 1.0\text{M/s}$. Next, $p_{max} = 0.5 + 0.5/32 \approx 0.516$, so the lock limit is $1/(0.516 \times 3\,\mu s) \approx 646\text{k/s}$. The lock wins: about **646k/s**.
>
> **2.**
>
> - (i): $p_{max} \approx 0.508$, giving about 656k/s. That is under 2% better, because the hot key's 50% did not move.
> - (ii): $t_{cs} = 1.5\,\mu s$ and $t_{out} = 10.5\,\mu s$. The lock limit becomes about 1.29M/s, while the thread limit stays 1.0M/s. The result is **1.0M/s**, about 55% better.
>
> Choose (ii), provided the moved work does not depend on the protected data staying unchanged.

> [!question] C. Transfer: a new failure  
> After sharding, a billing service adds a function that moves quota between users. Under load, the whole service occasionally freezes with idle CPUs.
>
> 
>
```c
size_t i = shard_index(mix(from)), j = shard_index(mix(to));
pthread_mutex_lock(&shards[i].lock);
pthread_mutex_lock(&shards[j].lock);
/* check balance, subtract from one, add to the other, unlock both */
```
>
> Name both ways this can hang, and write the corrected locking.

> [!check]- Answer & Why  
> **Hang 1: circular wait.** One thread moves A to B while another moves B to A, with A and B in different shards. Each holds the lock the other needs.
>
> **Hang 2: self-deadlock.** When `i == j`, the thread locks the same default mutex twice. POSIX leaves this undefined for the default type, and on Linux it typically hangs.
>
> 
>
```c
size_t lo = i < j ? i : j;
size_t hi = i < j ? j : i;
pthread_mutex_lock(&shards[lo].lock);
if (hi != lo) pthread_mutex_lock(&shards[hi].lock);

/* use find_locked for both keys; check balance; move quota */

if (hi != lo) pthread_mutex_unlock(&shards[hi].lock);
pthread_mutex_unlock(&shards[lo].lock);
```
>
> Ordering by shard index, not by argument position, gives every thread the same order. Both locks stay held across the check and both updates. Releasing between them would let another thread spend the same balance, or see quota missing from both users.

---

### Retention Anchors

**Decision triggers**

- A flat thread sweep, idle cores and blocked time on one lock, with mostly single-key work: consider sharding.
- One shard's wait time or `ops` count far above the rest: suspect skew or a poor hash before adding shards.

**Invariants**

- One key maps to one shard, and so to one lock.
- A shard's data is touched only under its lock.
- Multiple shard locks are taken in ascending index order, with each taken once.

**The prediction**

$$
X \le \min\left(\frac{T}{t_{out}+t_{cs}},\ \frac{1}{p_{max}\,t_{cs}}\right), \qquad p_{max} \approx h + \frac{1-h}{N}
$$

**Common traps**

- Expecting N× from N shards.
- Forgetting that a single hot key cannot be split by hashing.
- Leaving a global counter outside the new locking rule.
- Comparing shard counts while chain lengths also change.
- Reporting the predicted limit as if it were a measurement.
