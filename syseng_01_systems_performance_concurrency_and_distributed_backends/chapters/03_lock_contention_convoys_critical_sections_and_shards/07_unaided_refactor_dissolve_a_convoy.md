## Unaided Refactor: Dissolve a Convoy

### Advance Organizer

**Goal.** Take a key-value (KV) service stuck behind one lock, restructure its code (**refactor** it) without changing what it does, and prove two separate things:

1. Threads now spend less time waiting for locks.
2. The service still gives correct results when many threads use it at once.

**What you bring** (one-line refreshers):

- **More threads, less throughput (ch03.it02):** once one lock is the limit, extra threads add waiting and wake-up overhead, not completed work.
- **Sharding (ch03.it05):** splitting data into slices, each with its own lock, stops operations on different slices from waiting for each other.
- **False sharing (ch03.it06):** different variables on one cache line still slow each other down, so per-shard data is aligned to separate lines.

**Two new tools:**

| Term | Plain meaning |
| --- | --- |
| **Before-and-after contention evidence** | The *same* workload run on the old and new code, comparing lock waiting, completed throughput and tail latency |
| **Race-detector stress test** | A program that deliberately hammers shared data from many threads, checks the results, and runs under a tool that reports data races |

**When to use this procedure:** your evidence shows the service is limited by a lock. If it does not, stop and follow the evidence elsewhere.

---

> [!question] Entry Prediction  
> A teammate splits a KV table into 64 shards but leaves one global byte counter:
>
> 
>
```c
pthread_mutex_lock(&shard->lock);              /* lock for this key's shard */
/* ... update the entry ... */
g_bytes = g_bytes - old_len + new_len;         /* one counter for all shards */
pthread_mutex_unlock(&shard->lock);
```
>
> Throughput rises 5×. A stress test that only calls `put` and `get` passes 100 times in a row. Is this safe to ship? Write your reason before opening.

> [!check]- Answer & Why  
> **No.** Two threads working on different shards hold *different* locks, so nothing stops both from doing a read-modify-write on `g_bytes` at once. One update can be lost. This is a data race.
>
> - The 5× throughput counts operations that finished. It says nothing about whether their results are right.
> - The 100 passes mean little because the test never looks at `g_bytes`.
>
> Keep this bug in mind. You will see how a race detector reports it.

---

### Conceptual Why + Worked Example

#### The procedure at a glance

```mermaid
flowchart TD
    A["1. Freeze the workload and measure the old code"] --> B{"Is it lock-bound?"}
    B -- "No" --> X["Stop and chase the real bottleneck"]
    B -- "Yes" --> C["2. Write down the invariants"]
    C --> D["3. Build the stress test and run it on the old code"]
    D --> E["4. Refactor one move at a time"]
    E --> F{"Correctness gate: no race reports and all checks pass?"}
    F -- "No" --> E
    F -- "Yes" --> G{"Performance gate: lock wait per operation fell?"}
    G -- "No" --> A
    G -- "Yes" --> H["5. Report the evidence and its limits"]
```

The two gates are independent. Fast code can be wrong, and correct code can still be slow.

#### The starting code

```c
static pthread_mutex_t g_lock = PTHREAD_MUTEX_INITIALIZER;
static Entry *g_table[65536];          /* hash table with chained buckets */
static size_t g_bytes;                 /* sum of all value lengths */

int kv_put(const char *key, const char *val, size_t vlen) {
    pthread_mutex_lock(&g_lock);
    uint64_t h = hash_str(key);                       /* private work */
    char *copy = malloc(vlen);                        /* private work */
    memcpy(copy, val, vlen);                          /* private work */
    Entry **slot = &g_table[h % 65536];
    Entry *e = *slot;
    while (e && strcmp(e->key, key) != 0) e = e->next;
    if (!e) {
        e = calloc(1, sizeof *e);
        e->key = strdup(key);
        e->next = *slot;
        *slot = e;
    }
    g_bytes = g_bytes - e->vlen + vlen;
    free(e->val);                                     /* private once replaced */
    e->val = copy;
    e->vlen = vlen;
    pthread_mutex_unlock(&g_lock);
    return 0;
}
```

`kv_get` and `kv_del` use the same global lock. Allocation error checks are omitted here and restored in the new version.

#### Step 1: Measure the old code and confirm the cause

The benchmark `kvbench` calls the store directly, so sockets cannot confuse the picture. It runs 8 threads on 8 cores for 10 seconds. All numbers below are illustrative.

```bash
gcc -O2 -g -fno-omit-frame-pointer kv.c bench.c -o kvbench -pthread
# while kvbench is running:
sudo offcputime-bpfcc -f -p $(pidof kvbench) 10 > before.folded
```

Simplified output. Each line is a blocking stack followed by total microseconds spent blocked there:

```text
kvbench;worker;kv_put;pthread_mutex_lock;futex_wait 38200000
kvbench;worker;kv_get;pthread_mutex_lock;futex_wait 27900000
```

A **futex wait** is the kernel sleep a thread enters when a mutex is taken. These two lines total about 66 thread-seconds blocked, out of 80 available (8 threads × 10 s).

As in your unlabeled-endpoint drill (ch01.it08), write the diagnosis note and try to eliminate rivals:

| Explanation | What it predicts | What we saw | Verdict |
| --- | --- | --- | --- |
| CPU saturation | About 8 cores busy | About 2 cores busy | Rejected |
| I/O wait | Blocked stacks in reads or writes | Blocked stacks in mutex lock | Rejected |
| Memory pressure | Swapping, major page faults | Neither | Rejected |
| Lock contention | Flat or falling thread sweep | 1→400k, 2→460k, 8→420k, 16→380k ops/s | Supported |

Notice that going from 8 to 16 threads made things *worse*. Adding workers does not move a lock-bound ceiling. With about 2.0 µs of lock hold time per operation, that ceiling is near $1/(2.0\,\mu s) = 500{,}000$ operations per second.

#### Step 2: Write the invariants before touching code

An invariant is a statement that must be true whenever no thread is halfway through an update.

1. Each key appears at most once.
2. The byte counter equals the sum of the value lengths it covers.
3. A `get` returns one complete value from one `put`, never a mixture.
4. No thread uses memory after it has been freed.

**Why first?** These four lines decide which work may leave the lock, and they become the checks in your test.

#### Step 3: Build the race-detector stress test

**ThreadSanitizer (TSan)** is a race detector built into GCC and Clang. It watches memory accesses as the program runs. It reports two accesses to the same location from different threads, at least one a write, when nothing such as a shared mutex or a thread join forced one to finish before the other.

```c
/* kv.h also declares kv_init, kv_put, kv_get, kv_del and kv_check */
#define CHECK(c) do { if (!(c)) { \
    fprintf(stderr, "FAIL %s:%d %s\n", __FILE__, __LINE__, #c); \
    abort(); } } while (0)
```

```c
/* stress.c (includes omitted) */
enum { THREADS = 8, ITERS = 100000, KEYS = 16, MAXV = 64 };

static void *hammer(void *arg) {
    unsigned seed = (unsigned)(uintptr_t)arg;
    char key[16], val[MAXV], out[MAXV];
    for (int i = 0; i < ITERS; i++) {
        snprintf(key, sizeof key, "k%d", rand_r(&seed) % KEYS);
        int op = rand_r(&seed) % 10;
        if (op < 4) {
            size_t len = 1 + rand_r(&seed) % MAXV;
            memset(val, 'a' + len % 26, len);      /* length decides content */
            CHECK(kv_put(key, val, len) == 0);
        } else if (op < 8) {
            ssize_t n = kv_get(key, out, sizeof out);
            for (ssize_t j = 0; j < n; j++)
                CHECK(out[j] == 'a' + n % 26);     /* catches mixed values */
        } else {
            kv_del(key);                           /* keeps inserts happening */
        }
    }
    return NULL;
}

int main(int argc, char **argv) {
    unsigned base = argc > 1 ? (unsigned)atoi(argv[1]) : 1;
    pthread_t t[THREADS];
    kv_init();                                     /* no-op for the old code */
    for (int i = 0; i < THREADS; i++)
        CHECK(pthread_create(&t[i], NULL, hammer,
                             (void *)(uintptr_t)(base * 100 + i)) == 0);
    for (int i = 0; i < THREADS; i++) CHECK(pthread_join(t[i], NULL) == 0);
    kv_check();                                    /* invariants 1 and 2 */
    puts("ok");
    return 0;
}
```

**Why these choices:**

| Choice | Reason |
| --- | --- |
| Only 16 keys | Threads collide often |
| Deletes in the mix | Without them, each key is inserted once and the insert path is barely tested |
| Values that describe themselves | A reader can detect a wrong length paired with wrong bytes |
| Final `kv_check` | Finds duplicate keys and counter drift |

Run it on the **old** code first. A failure there means either an existing bug or a faulty test, and you need to know which before refactoring.

#### Step 4, move A: Take private work out of the lock

As in ch03.it03, anything only the current thread can see does not need protection. Hashing, allocating and copying the new value happen *before* locking. Freeing the replaced value happens *after* unlocking. The lookup, pointer swap and counter update stay inside.

#### Step 4, move B: Shard

```c
#ifndef NSHARDS
#define NSHARDS 64
#endif
#ifndef BUCKETS_PER_SHARD
#define BUCKETS_PER_SHARD 1024
#endif

typedef struct {
    _Alignas(64) pthread_mutex_t lock;   /* each shard starts on its own line */
    size_t bytes;                        /* sum of value lengths in THIS shard */
    Entry *buckets[BUCKETS_PER_SHARD];
} Shard;
static Shard g_shard[NSHARDS];

void kv_init(void) {
    for (int i = 0; i < NSHARDS; i++)
        CHECK(pthread_mutex_init(&g_shard[i].lock, NULL) == 0);
}

/* Use different parts of the hash for shard and bucket. */
static Shard *shard_of(uint64_t h) { return &g_shard[h % NSHARDS]; }
static Entry **slot_of(Shard *s, uint64_t h) {
    return &s->buckets[(h / NSHARDS) % BUCKETS_PER_SHARD];
}
static Entry *find_locked(Shard *s, uint64_t h, const char *key) {
    Entry *e = *slot_of(s, h);
    while (e && strcmp(e->key, key) != 0) e = e->next;
    return e;
}
```

The global counter becomes one counter per shard, protected by the same lock as the entries it describes. This example assumes no caller needs a service-wide total. Keeping such a total cheaply is a problem for the next chapter.

#### The new operations

```c
/* vlen must be at least 1 */
int kv_put(const char *key, const char *val, size_t vlen) {
    uint64_t h = hash_str(key);                 /* prepare: no lock */
    Entry *fresh = calloc(1, sizeof *fresh);
    if (!fresh) return -1;
    fresh->key = strdup(key);
    fresh->val = malloc(vlen);
    if (!fresh->key || !fresh->val) {
        free(fresh->key); free(fresh->val); free(fresh);
        return -1;
    }
    memcpy(fresh->val, val, vlen);
    fresh->vlen = vlen;

    Shard *s = shard_of(h);
    char *old = NULL;
    pthread_mutex_lock(&s->lock);               /* publish: short section */
    Entry *e = find_locked(s, h, key);          /* check and act together */
    if (e) {
        s->bytes = s->bytes - e->vlen + vlen;
        old = e->val;
        e->val = fresh->val;
        e->vlen = vlen;
    } else {
        Entry **slot = slot_of(s, h);
        fresh->next = *slot;
        *slot = fresh;
        s->bytes += vlen;
    }
    pthread_mutex_unlock(&s->lock);

    free(old);
    if (e) { free(fresh->key); free(fresh); }   /* e now owns fresh's value */
    return 0;
}

ssize_t kv_get(const char *key, char *out, size_t cap) {
    uint64_t h = hash_str(key);
    Shard *s = shard_of(h);
    ssize_t n = -1;
    pthread_mutex_lock(&s->lock);
    Entry *e = find_locked(s, h, key);
    if (e && e->vlen <= cap) {
        memcpy(out, e->val, e->vlen);           /* MUST stay inside */
        n = (ssize_t)e->vlen;
    }
    pthread_mutex_unlock(&s->lock);
    return n;
}

int kv_del(const char *key) {
    uint64_t h = hash_str(key);
    Shard *s = shard_of(h);
    pthread_mutex_lock(&s->lock);
    Entry **pp = slot_of(s, h);
    while (*pp && strcmp((*pp)->key, key) != 0) pp = &(*pp)->next;
    Entry *e = *pp;
    if (e) { *pp = e->next; s->bytes -= e->vlen; }
    pthread_mutex_unlock(&s->lock);
    if (!e) return -1;
    free(e->key); free(e->val); free(e);        /* unreachable to others */
    return 0;
}
```

**Why is `free(old)` safe outside the lock?** No other thread keeps a pointer to a value after unlocking. `get` copies the bytes while it still holds the lock. Change that rule and this free becomes dangerous.

#### The correctness gate

```c
void kv_check(void) {
    for (unsigned i = 0; i < NSHARDS; i++) {
        Shard *s = &g_shard[i];
        size_t sum = 0;
        pthread_mutex_lock(&s->lock);
        for (unsigned b = 0; b < BUCKETS_PER_SHARD; b++)
            for (Entry *e = s->buckets[b]; e; e = e->next) {
                for (Entry *d = e->next; d; d = d->next)
                    CHECK(strcmp(d->key, e->key) != 0);
                sum += e->vlen;
            }
        CHECK(sum == s->bytes);
        pthread_mutex_unlock(&s->lock);
    }
}
```

Build with tiny shard and bucket counts so that different keys share locks and chains:

```bash
gcc -O1 -g -fsanitize=thread -fno-omit-frame-pointer \
    -DNSHARDS=2 -DBUCKETS_PER_SHARD=2 kv.c stress.c -o stress_tsan -pthread

for i in $(seq 50); do
  TSAN_OPTIONS=halt_on_error=1 timeout 300 ./stress_tsan $i \
|| { echo "FAILED, seed $i"; break; }
done
```

The seed repeats the same sequence of operations, but **not** the same thread interleaving.

**Now prove the test can fail.** Put the entry-prediction bug back on purpose. TSan should report something like this (simplified):

```text
WARNING: ThreadSanitizer: data race
  Write of size 8 by thread T2 (mutexes: write M12):
    #0 kv_put kv.c
  Previous write of size 8 by thread T1 (mutexes: write M40):
    #0 kv_put kv.c
  Location is global 'g_bytes'
```

Read the mutex names: each thread held a lock, but **M12 and M40 are different locks**. Remove the planted bug afterward. A test that has never caught anything has not shown that it can.

#### The performance gate

Raw blocked seconds are misleading when the two versions complete different amounts of work, so normalize:

$$
\text{lock wait per operation} = \frac{\text{total thread-time blocked on locks}}{\text{operations completed in that same run}}
$$

To total the lock stacks:

```bash
awk '/mutex_lock|lll_lock/ {s+=$NF} END {print s/1e6, "thread-s"}' before.folded
```

| 8 threads, 10 s | Old | After move A | After moves A + B |
| --- | --- | --- | --- |
| Lock-blocked thread-seconds (profiled run) | 66 | 40 | 1.9 |
| Operations in that run | 4.0 M | 13 M | 25 M |
| **Lock wait per operation** | **16.5 µs** | **3.1 µs** | **0.08 µs** |
| Completed ops/s (no profiler, median of 5) | 420k | 1.40 M | 2.60 M |
| p99 latency at a fixed 300k/s offered | 240 µs | 45 µs | 12 µs |

| Threads | 1 | 2 | 4 | 8 | 16 |
| --- | --- | --- | --- | --- | --- |
| Old ops/s | 400k | 460k | 445k | 420k | 380k |
| New ops/s | 390k | 770k | 1.50 M | 2.60 M | 2.55 M |

**Why this is convincing:**

- One-thread throughput barely changed, so the gain did not come from doing less work per operation.
- Waiting fell at each move, so you know what each move contributed.
- Latency used the same open-loop rate and was timed from each request's *intended* start, avoiding coordinated omission.

Keep machine, build flags, key mix, value sizes, thread count and duration identical. Never benchmark the TSan build, which is typically many times slower.

---

### Faded Example

Add `kv_swap(a, b)`, which exchanges two keys' values. The keys may live in different shards. Fill in ① to ④.

```c
int kv_swap(const char *a, const char *b) {
    uint64_t ha = hash_str(a), hb = hash_str(b);
    unsigned ia = ha % NSHARDS, ib = hb % NSHARDS;
    unsigned lo = /* ① */,  hi = /* ① */;
    pthread_mutex_lock(&g_shard[lo].lock);
    if (/* ② */) pthread_mutex_lock(&g_shard[hi].lock);

    Entry *ea = find_locked(&g_shard[ia], ha, a);
    Entry *eb = find_locked(&g_shard[ib], hb, b);
    int rc = -1;
    if (ea && eb) {
        size_t la = ea->vlen, lb = eb->vlen;
        /* ③ update the counters */
        char *tmp = ea->val;
        ea->val = eb->val;  ea->vlen = lb;
        eb->val = tmp;      eb->vlen = la;
        rc = 0;
    }
    if (/* ② */) pthread_mutex_unlock(&g_shard[hi].lock);
    pthread_mutex_unlock(&g_shard[lo].lock);
    return rc;
}
```

> [!question] Faded Steps
>
> 1. ① Which shard is locked first?
> 2. ② When is the second lock taken?
> 3. ③ Which counters change?
> 4. ④ What must the stress test do so that TSan and your checks examine this function?

> [!check]- Answer & Why  
> **① A fixed global order:**  
> `lo = ia < ib ? ia : ib;` and `hi = ia < ib ? ib : ia;`  
> If one thread swaps (x, y) while another swaps (y, x), both still lock the lower shard first, so no circular wait can form.
>
> **② `hi != lo`.** Two keys can share a shard. Locking a default mutex again in the thread that already holds it is an error that typically hangs that thread.
>
> **③ Both shards' counters:**
>
> 
>
```c
g_shard[ia].bytes = g_shard[ia].bytes - la + lb;
g_shard[ib].bytes = g_shard[ib].bytes - lb + la;
```
>
> Bytes can move between shards even though the service holds the same total amount. The arithmetic also works when `a` and `b` are the same key.
>
> **④** Call `kv_swap` with two random keys, mixed with `put`, `get` and `del`. Random choice reaches the different-shard, same-shard and same-key cases. The existing value check still works because each length travels with its bytes. Keep the `timeout`, so that a deadlock shows up as a failure.

---

### Boundary Conditions & Failure Modes

#### A clean race report can still hide a wrong program

Suppose "insert only if absent" takes the lock twice: once to check and once to insert.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant S as Shard (locked for each step)
    participant B as Thread B
    A->>S: lock, look for k, not found, unlock
    B->>S: lock, look for k, not found, unlock
    A->>S: lock, insert k, unlock
    B->>S: lock, insert k, unlock
    Note over S: Key k now appears twice
```

Every access is locked, so there is **no data race** and TSan stays silent. The invariant is still broken. Only your own check catches it. The check and the action must share one critical section.

#### What each piece of evidence can tell you

| Evidence | What it supports | What it does **not** prove |
| --- | --- | --- |
| Higher throughput | More operations finish | That their results are correct |
| Lower lock wait | Less contention | That invariants survived |
| Passing stress run | No check failed this time | That no data race exists |
| Silent TSan run | No race detected in what ran | Anything about code or situations that did not run |

TSan does not need two accesses to collide at the same instant. It can still miss a race: the path may never run, or the threads may happen to pass through some shared lock between the two accesses, which orders them in that run only. Repetition raises confidence. It never becomes proof, so also review which lock protects each piece of shared data.

#### When sharding or measurement misleads

- **Hot-key skew:** if one key receives most requests, its shard lock remains a single queue, however many shards exist.
- **A leftover shared lock:** a global logger or statistics mutex can keep the convoy alive. Read the *new* blocking stacks.
- **Whole-table operations:** visiting shards one at a time does not capture the table at a single instant. Decide whether callers need that.
- **Spinning locks:** a lock that loops while waiting burns CPU time, so an off-CPU profile under-reports its waiting.
- **Tool startup failure:** if TSan stops with "unexpected memory mapping", try `setarch $(uname -m) -R ./stress_tsan`, which disables address randomization for that run.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and write your answers before opening either key.

> [!question] Unassisted Refactor: Session Store  
> This service stops scaling at 2 threads. `session_create` also takes `g_lock`.
>
> 
>
```c
int session_touch(const char *sid, time_t now) {
    char line[128];
    pthread_mutex_lock(&g_lock);
    Session *s = find(sid);
    if (!s) { pthread_mutex_unlock(&g_lock); return -1; }
    s->expires = now + TTL;
    s->hits++;
    int n = snprintf(line, sizeof line, "%lu touch %s hits=%lu\n",
                     ++g_next_seq, sid, s->hits);
    write(g_log_fd, line, n);
    pthread_mutex_unlock(&g_lock);
    return 0;
}

void session_reap(time_t now) {
    pthread_mutex_lock(&g_lock);
    /* walk every bucket; unlink and free sessions with expires <= now */
    pthread_mutex_unlock(&g_lock);
}
```
>
> Requirements: log IDs must be unique but need not be in order. Reaping need not happen at one instant. The file is an access log, not used for crash recovery, and is opened in append mode.
>
> Deliver: (a) the baseline evidence, (b) the invariants, (c) refactored `touch` and `reap`, (d) a stress test design, (e) your acceptance criteria.

> [!check]- Answer & Why  
> **(a) Baseline.** A thread sweep, off-CPU lock stacks, lock wait per completed touch, throughput, and p99 at a fixed offered rate. Rule out CPU, memory and I/O explanations.
>
> **(b) Invariants.** Session IDs are unique. A session is never used after being freed. `hits` equals the number of successful touches. Log IDs never repeat.
>
> **(c) Refactor.** Each shard gets a lock, buckets and its own `next_seq`.
>
> 
>
```c
int session_touch(const char *sid, time_t now) {
    uint64_t h = hash_str(sid);
    Shard *sh = shard_of(h);
    pthread_mutex_lock(&sh->lock);
    Session *s = find_locked(sh, h, sid);
    if (!s) { pthread_mutex_unlock(&sh->lock); return -1; }
    s->expires = now + TTL;
    unsigned long hits = ++s->hits;          /* copy results to locals */
    unsigned long seq = ++sh->next_seq;
    pthread_mutex_unlock(&sh->lock);

    char line[128];
    int n = snprintf(line, sizeof line, "%u:%lu touch %s hits=%lu\n",
                     (unsigned)(h % NSHARDS), seq, sid, hits);
    if (n < 0 || n >= (int)sizeof line || write(g_log_fd, line, n) != n)
        fputs("access log failure\n", stderr);
    return 0;
}

void session_reap(time_t now) {
    for (unsigned i = 0; i < NSHARDS; i++) {
        Shard *sh = &g_shard[i];
        Session *dead = NULL;
        pthread_mutex_lock(&sh->lock);
        for (unsigned b = 0; b < BUCKETS_PER_SHARD; b++) {
            Session **pp = &sh->buckets[b];
            while (*pp) {
                Session *s = *pp;
                if (s->expires <= now) {
                    *pp = s->next; s->next = dead; dead = s;
                } else pp = &s->next;
            }
        }
        pthread_mutex_unlock(&sh->lock);
        while (dead) {
            Session *s = dead; dead = s->next;
            free(s->sid); free(s);
        }
    }
}
```
>
> The pair (shard number, shard sequence) is unique without a global counter. Formatting and `write` use private copies, so they need no shard lock. `session_create` must check for the ID and insert it under one shard lock.
>
> A short write is reported rather than retried here, because another thread's line could land between the two pieces.
>
> **(d) Stress test.** Run create, touch and reap concurrently on a few IDs and two shards. Use a fake clock and a tiny `TTL`, so expiry actually happens. Have each thread return its count of successful touches through `pthread_join`. Afterward, compare that total with the log's line count and check that no log ID repeats. To check `hits`, add a separate run without reaping and compare each session's final value with its successful touches. Run many seeds under TSan.
>
> **(e) Accept only if** every check passes, TSan is silent, a planted bug is caught, lock wait per touch falls sharply and one-thread throughput is about unchanged. All threads still append to one file, which may become the next point of waiting inside the kernel. If new blocking stacks sit under `write`, report that.

> [!question] Transfer: The "Faster Get"  
> A teammate changes `get` to copy only the value's *pointer and length* under the lock, then runs `memcpy` after unlocking. Throughput doubles for large values. Their stress test loads all keys first, then 16 threads call only `get`. TSan is silent across 1,000 runs. Do you approve?

> [!check]- Answer & Why  
> **Reject it.** The pointer now outlives the lock. A concurrent `put` or `del` can free the value while the reader is copying it, breaking invariant 4.
>
> The test is silent because nothing writes or frees during the reads. A thousand repetitions of the wrong situation add nothing. Add `put` and `del` on the same keys, and TSan has a chance to report the unsafe access.
>
> The throughput gain is real and irrelevant to safety. `free(old)` outside the lock was safe only because readers never kept pointers. With the tools covered so far, keep the copy inside the critical section.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Flat or falling thread sweep plus blocked lock stacks | Start this procedure |
| Allocation, formatting or I/O inside a lock | Ask whether it touches shared data |
| One global variable updated under shard locks | Treat it as a race |
| Operation needing two shards | Lock in a fixed order, and only once if they match |
| Lock wait falls but throughput barely moves | Find the new bottleneck |

**The invariant to carry:** every piece of shared mutable data has a stated protector, and every check-then-act happens inside one critical section.

**The evidence sentence:** "Under the same workload, lock wait per operation fell from X to Y; the stress test ran N times under TSan with no reports or failed checks, and it caught a planted bug."

**Error traps**

- "It passed, so there is no race." A pass describes only what ran and what was checked.
- "It is faster, so it is right." Speed and correctness need separate evidence.
- "No race, so no concurrency bug." Split check-then-act can be race-free and wrong.
- "More threads will clear the queue." More threads can lengthen it.
