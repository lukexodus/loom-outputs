## Condition Variables and the Bounded Queue

### Advance Organizer

**Goal.** By the end you can write, from a blank file, a bounded queue shared by several producer threads and several consumer threads. It must never lose a wakeup, never read an empty slot, and shut down without hanging.

**Prerequisite refresher (ch09.it03).** A mutex lets one thread at a time run the code between `lock` and `unlock`, so a multi-field update like "move `head` and change `count`" can never be seen half-finished by another thread.

**When this procedure applies.** A mutex gives *exclusion* but not *waiting*. If a thread must pause until another thread makes some fact about shared data true ("the queue is non-empty"), the only mutex-only tool is a polling loop: lock, check, unlock, repeat. That burns a whole CPU core doing nothing, which is called **busy-waiting**. A **condition variable** lets the thread sleep and be woken when the fact may have changed.

**You have already used this contract.** In ch07.it01 a `pipe()` made the writer block when the pipe was full and the reader block when it was empty, and the reader saw EOF once every write end was closed (typically 64 KiB of capacity on Linux). The kernel did the sleeping and waking for you. Here you build the same contract in user space, between threads of one process.

**Defaults taken in this unit:** the element type is `int`, capacity is fixed at creation, and "closed" means "producers are finished; consumers drain what is left, then stop."

| Term | Meaning in this unit |
| --- | --- |
| Condition variable (condvar) | A kernel-backed *wait list* plus a wake operation. It stores no data and no count. Type: `pthread_cond_t`. |
| Predicate | A yes/no question about shared state, such as `count == 0`. The thread sleeps until the predicate is false. |
| Spurious wakeup | A thread returns from `pthread_cond_wait` although nobody signaled. POSIX explicitly permits this. |
| Lost wakeup | A signal sent while the waiter was not yet on the wait list, so the waiter sleeps forever. |
| Bounded | The queue has a fixed capacity, so producers must also wait when it is full. |
| Producer / consumer | A thread that adds items / a thread that removes items. |
| Ring buffer | An array used circularly: indexes wrap from `capacity - 1` back to `0` using `%`, the remainder operator. |

> [!question] Entry Prediction  
> Save this as `lost_signal.c`. `main` signals immediately. The waiter thread deliberately arrives one second later.
>
> 
>
```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static pthread_mutex_t m  = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  cv = PTHREAD_COND_INITIALIZER;

static void *waiter(void *arg) {
    (void)arg;
    sleep(1);                         /* arrive late on purpose */
    pthread_mutex_lock(&m);
    pthread_cond_wait(&cv, &m);       /* wait for the signal */
    pthread_mutex_unlock(&m);
    puts("waiter woke");
    return NULL;
}

int main(void) {
    pthread_t t;
    pthread_create(&t, NULL, waiter, NULL);
    pthread_mutex_lock(&m);
    pthread_cond_signal(&cv);         /* send the signal immediately */
    pthread_mutex_unlock(&m);
    pthread_join(t, NULL);
    return 0;
}
```
>
> 
>
```
gcc -Wall -Wextra -g -pthread lost_signal.c -o lost_signal
timeout 3 ./lost_signal; echo "exit=$?"
```
>
> **Predict:** (A) prints `waiter woke`, `exit=0`; (B) prints nothing, then `exit=124`; (C) crashes with a signal. Commit to one answer and a reason before opening the key.

> [!check]- Answer & Why  
> **(B).** `pthread_cond_signal` wakes threads that are *currently on the wait list*. When `main` signals, the wait list is empty because the waiter is still inside `sleep(1)`. The signal wakes nobody and leaves no trace. The condvar has no memory.
>
> When the waiter finally calls `pthread_cond_wait`, it joins an empty list and sleeps. No second signal ever comes, so `pthread_join` in `main` blocks forever. `timeout` kills the process after 3 seconds and reports status `124`, its convention for "timed out."
>
> There is no crash and no error message. A **silent hang** is the typical symptom of a lost wakeup. The one-second head start makes the ordering effectively certain, so this is not a rare race but a reproducible bug.

---

### Conceptual Why + Worked Example

#### Concrete: the fix is a flag, not a better signal

Think of a doorbell with no recording. If nobody is home when it rings, the ring is gone. The fix is not ringing harder. You leave a note on the door ("package delivered") that anyone arriving later can read. The note is the **predicate stored in shared state**, and the bell is just the nudge for people already waiting.

Apply this to `lost_signal.c`. Add `static int ready = 0;` and change two places:

```c
/* waiter */
pthread_mutex_lock(&m);
while (!ready) {                      /* read the note first */
    pthread_cond_wait(&cv, &m);       /* sleep only if the note says "not yet" */
}
pthread_mutex_unlock(&m);

/* main */
pthread_mutex_lock(&m);
ready = 1;                            /* write the note, under the mutex */
pthread_cond_signal(&cv);             /* then ring the bell */
pthread_mutex_unlock(&m);
```

Both orders now work:

- **Signal first:** the waiter arrives, sees `ready == 1`, and never waits.
- **Waiter first:** it sleeps, then `main` sets `ready` and signals, and it wakes.

#### Representational: the queue's state

A ring buffer stores items in an array, where `head` is the index of the oldest item and `count` is how many items are stored. New items go at `(head + count) % capacity`. Here `capacity = 4`, `head = 2`, `count = 3`:

| slot | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| contents | C | (free) | A | B |
| role | newest | next write: `(2+3)%4 = 1` | `head`, oldest | middle |

Two predicates cover everything: **empty** is `count == 0` and **full** is `count == capacity`. Tracking `count` explicitly avoids the classic ambiguity where "head equals tail" could mean either empty or full. The invariant the mutex protects, which you first saw as a container invariant in ch05.it05, is `0 <= count <= capacity` and `head < capacity` whenever the mutex is free.

Each condvar is paired with exactly one predicate:

- `not_empty` means "an item is available" (`count > 0`).
- `not_full` means "a free slot is available" (`count < capacity`).

Two condvars are required. With one shared condvar, `pthread_cond_signal` might wake another sleeping *producer* while the *consumer* that could now proceed stays asleep, and the program hangs.

#### Worked Example: version 1, no shutdown yet

```c
#include <pthread.h>
#include <stdlib.h>

typedef struct bq {
    int            *items;       /* heap array, owned by the queue */
    size_t          capacity;
    size_t          head;
    size_t          count;
    pthread_mutex_t lock;
    pthread_cond_t  not_empty;   /* predicate: count > 0        */
    pthread_cond_t  not_full;    /* predicate: count < capacity */
} bq;

bq *bq_create(size_t capacity) {
    if (capacity == 0) return NULL;
    bq *q = calloc(1, sizeof *q);
    if (q == NULL) return NULL;
    q->items = calloc(capacity, sizeof *q->items);
    if (q->items == NULL) { free(q); return NULL; }
    q->capacity = capacity;
    pthread_mutex_init(&q->lock, NULL);
    pthread_cond_init(&q->not_empty, NULL);
    pthread_cond_init(&q->not_full, NULL);
    return q;
}

void bq_destroy(bq *q) {             /* caller guarantees no thread is inside */
    if (q == NULL) return;
    pthread_cond_destroy(&q->not_full);
    pthread_cond_destroy(&q->not_empty);
    pthread_mutex_destroy(&q->lock);
    free(q->items);
    free(q);
}
```

`calloc(1, sizeof *q)` zeroes the struct, so `head` and `count` start at `0`. `bq_create` and `bq_destroy` are the create/destroy pair from ch05.it05. The new part is that the mutex and condvars are *initialized* with `pthread_*_init` and *destroyed* before the memory is freed.

The consumer, annotated:

```c
void bq_pop(bq *q, int *out) {
    pthread_mutex_lock(&q->lock);                          /* [1] */
    while (q->count == 0) {                                /* [2] */
        pthread_cond_wait(&q->not_empty, &q->lock);        /* [3] */
    }                                                      /* [4] */
    *out = q->items[q->head];                              /* [5] */
    q->head = (q->head + 1) % q->capacity;
    q->count--;
    pthread_cond_signal(&q->not_full);                     /* [6] */
    pthread_mutex_unlock(&q->lock);                        /* [7] */
}
```

1. **Lock first.** The predicate `count == 0` reads shared state, so the read must be protected.
2. **Test the predicate.** If it is already satisfied (`count > 0`), skip waiting entirely. This is what makes early signals harmless.
3. **`pthread_cond_wait(&cv, &mutex)` does three things.** It adds this thread to `not_empty`'s wait list and releases the mutex, as one atomic step. It sleeps. After a wakeup it re-acquires the mutex *before returning*. The atomic first step matters. If "unlock" and "join the list" were separate, a producer could push and signal in the gap, and that signal would be lost.
4. **The loop jumps back to [2].** Waking up is not proof that the predicate is true.
5. **Here the thread holds the mutex and the predicate is true.** The invariant holds, so removal is safe.
6. **This pop created a free slot,** so some producer's predicate may now be true. Signal `not_full`, the condvar that producers sleep on.
7. **Unlock.**

Now the same code as a timeline, with one consumer sleeping and one producer arriving:

```mermaid
sequenceDiagram
    participant C as Consumer C
    participant M as mutex
    participant W as not_empty wait list
    participant P as Producer P
    C->>M: lock
    Note over C: count is 0, so the predicate says wait
    C->>W: cond_wait joins list and unlocks, one atomic step
    P->>M: lock succeeds
    Note over P: push item, count becomes 1
    P->>W: signal moves C to runnable
    P->>M: unlock
    C->>M: re-lock inside cond_wait
    Note over C: recheck count, it is 1, so pop
```

The diagram shows the friendly case. The trace below adds a second consumer `C2` who arrives at the wrong moment, which is the reason for the `while`:

| step | thread | action | `count` after | why it matters |
| --- | --- | --- | --- | --- |
| 1 | C1 | lock; `count == 0` is true | 0 | C1 holds the mutex |
| 2 | C1 | `cond_wait`: join `not_empty` list, release mutex, sleep | 0 | atomic; producers can now get in |
| 3 | P | lock; store 7; `count = 1`; signal `not_empty` | 1 | C1 becomes runnable but **cannot return** without the mutex, which P still holds |
| 4 | P | unlock | 1 |  |
| 5 | C2 | arrives fresh; lock; `count == 0` is false; pops 7; unlock | 0 | C2 got to the mutex before C1 |
| 6 | C1 | re-acquires the mutex, returns from `cond_wait` | 0 | the signal meant "something changed," not "an item is reserved for you" |
| 7 | C1 | `while` re-tests: `count == 0` is true; waits again | 0 | an `if` here would continue |

With an `if` at step 7, C1 would read a stale `items[head]` and execute `count--` on a `size_t` that is `0`. Unsigned wraparound turns `count` into 18446744073709551615, so the queue believes it holds billions of items. That is garbage reads followed by out-of-bounds writes.

> [!warning] Misconception 1: "`if (empty) wait` is enough"  
> **Refuted by step 7.** Between the signal and the return from `cond_wait`, another thread can legally change the state. Separately, POSIX allows spurious wakeups, and `pthread_cond_signal` may wake more than one waiter. In all three cases the only safe move is to re-test the predicate after every return, which is exactly what `while` does.

> [!warning] Misconception 2: "A signal is remembered until someone waits"  
> **Refuted by `lost_signal.c`.** A condvar is a wait list, not a counter or a flag. A signal sent to an empty list vanishes. State that must outlive a signal (`count`, `ready`, `closed`) belongs in your own shared variables, protected by the mutex.

#### Abstract: the recipe

| # | Step | Code shape |
| --- | --- | --- |
| 1 | Lock the mutex that guards the shared state | `pthread_mutex_lock(&m);` |
| 2 | Loop on the predicate | `while (!predicate) pthread_cond_wait(&cv, &m);` |
| 3 | Here the predicate holds and you hold the mutex: change the state | `count--; ...` |
| 4 | If the change may satisfy someone else's predicate, wake that condvar | `pthread_cond_signal(&other_cv);` |
| 5 | Unlock | `pthread_mutex_unlock(&m);` |

---

### Faded Example

> [!question] Complete the producer  
> Fill the three blanks, then answer the question under the code.
>
> 
>
```c
void bq_push(bq *q, int value) {
    pthread_mutex_lock(&q->lock);
    while ( /* BLANK 1: predicate "queue is full" */ ) {
        pthread_cond_wait( /* BLANK 2: which condvar? */ , &q->lock);
    }
    q->items[(q->head + q->count) % q->capacity] = value;
    q->count++;
    /* BLANK 3: wake whom, and with which call? */
    pthread_mutex_unlock(&q->lock);
}
```
>
> **Q4.** Suppose a programmer writes `pthread_cond_signal(&q->not_full);` at BLANK 3 by mistake. One consumer is asleep on an empty queue, a producer pushes one item and returns, and no further threads ever run. What happens, and why?

> [!check]- Answer & Why
>
> - **BLANK 1:** `q->count == q->capacity`. This is the "full" predicate. The loop runs while the producer *cannot* proceed.
> - **BLANK 2:** `&q->not_full`. A producer waits for *free space*, which is the fact consumers create when they pop. This mirrors `bq_pop` signaling `not_full` at step [6].
> - **BLANK 3:** `pthread_cond_signal(&q->not_empty);`. The push made an item available, which is the fact consumers sleep on. Signal rather than broadcast is enough because one new item can satisfy only one consumer.
>
> **Q4:** the sleeping consumer **hangs forever**. The wrong signal goes to the `not_full` wait list, which is empty or holds only producers, so the consumer is never woken. The queue now holds an item that nobody will ever take. The rule is that you signal the condvar whose *predicate you just made true*.

---

### Boundary Conditions & Failure Modes

**The model's limits.** The recipe assumes every access to the predicate variables happens with the mutex held, and that each condvar is always used with that same mutex. A condvar is not a lock and not a counter. It only provides "sleep until nudged."

#### Adding shutdown

Producers must be able to say "no more items are coming," or consumers will sleep forever on an empty queue. This is the same job EOF did for pipes. Add one field and change four places:

```c
/* struct bq: add */           int closed;                       /* 0 = open, 1 = closed */
/* bq_push wait loop: */       while (q->count == q->capacity && !q->closed)
/* bq_push after the loop: */  if (q->closed) { unlock; return -1; }
/* bq_pop wait loop: */        while (q->count == 0 && !q->closed)
/* bq_pop after the loop: */   if (q->count == 0) { unlock; return -1; }   /* closed AND drained */
```

```c
void bq_close(bq *q) {
    pthread_mutex_lock(&q->lock);
    q->closed = 1;                               /* the note */
    pthread_cond_broadcast(&q->not_empty);       /* wake ALL consumers */
    pthread_cond_broadcast(&q->not_full);        /* wake ALL producers */
    pthread_mutex_unlock(&q->lock);
}
```

Why `broadcast`? Suppose queue empty, consumers C1, C2, C3 asleep on `not_empty`. If `bq_close` used `signal`, C1 wakes, sees `closed`, returns `-1`, and exits. C2 and C3 stay asleep, and `pthread_join(C2)` in `main` blocks forever. **`signal` wakes at least one waiter; `broadcast` wakes all of them.** Use `broadcast` when one state change can unblock *many* threads: shutdown, or a "go" flag for a group.

#### Failure-mode table

| Symptom | Cause | Fix |
| --- | --- | --- |
| Garbage values, `count` near `18446744073709551615`, ASan out-of-bounds | `if` instead of `while` around `cond_wait` | re-test the predicate in a loop |
| Process hangs silently, no CPU use | lost wakeup: predicate not in shared state, or signal sent before state change | set the state under the mutex, then signal |
| Hang at shutdown; some consumers exit, others never do | `signal` where `broadcast` was needed, or `closed` not tested in the wait loops | `broadcast` on close; add `!q->closed` to both predicates |
| Item sits in queue while a consumer sleeps | signaled the wrong condvar | signal the condvar of the predicate you just made true |
| Undefined behavior | `pthread_cond_wait` called without holding the mutex; or `bq_destroy` while a thread is still inside | always lock first; join all threads before destroying |
| Intermittent wrong totals | a predicate variable read or written outside the mutex (a data race, which is UB) | every access to `count`, `head`, `closed` under `q->lock` |

Two further notes. `pthread_*` functions return an error number (`0` means success) instead of setting `errno`, so production code checks `rc != 0`. This unit omits those checks to keep the focus on waiting logic. Calling `signal` while holding the mutex, as done here, is always correct. Calling it after unlocking is also allowed but is an optimization this unit does not need.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: unassisted production  
> **Do not look at the worked code.** In a blank `bq.h` and `bq.c`, implement this interface (the header declares `struct bq` without its fields, and only `bq.c` defines them, so callers can hold a `bq *` but cannot touch the internals):
>
> 
>
```c
/* bq.h */
#ifndef BQ_H
#define BQ_H
#include <stddef.h>
typedef struct bq bq;
bq  *bq_create(size_t capacity);   /* NULL on failure or capacity 0 */
int  bq_push(bq *q, int value);    /* 0 = stored; -1 = queue closed */
int  bq_pop(bq *q, int *out);      /* 0 = got item; -1 = closed AND empty */
void bq_close(bq *q);              /* no more pushes; consumers drain, then get -1 */
void bq_destroy(bq *q);            /* caller guarantees no thread is inside */
#endif
```
>
> Then compile against this harness, `bq_test.c` (4 producers, 3 consumers, 10000 items each):
>
> 
>
```c
#include "bq.h"
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

#define PRODUCERS 4
#define CONSUMERS 3
#define PER_PRODUCER 10000

static bq *q;
static long long sums[CONSUMERS];     /* one slot per consumer: no sharing */
static long counts[CONSUMERS];

static void *producer(void *arg) {
    (void)arg;
    for (int i = 1; i <= PER_PRODUCER; i++)
        if (bq_push(q, i) != 0) break;
    return NULL;
}

static void *consumer(void *arg) {
    int id = *(int *)arg;             /* points into main's array, which outlives the thread */
    int v;
    while (bq_pop(q, &v) == 0) { sums[id] += v; counts[id]++; }
    return NULL;
}

int main(int argc, char **argv) {
    size_t cap = argc > 1 ? (size_t)strtoul(argv[1], NULL, 10) : 8;
    q = bq_create(cap);
    if (q == NULL) return 2;
    pthread_t p[PRODUCERS], c[CONSUMERS];
    int ids[CONSUMERS];
    for (int i = 0; i < CONSUMERS; i++) { ids[i] = i; pthread_create(&c[i], NULL, consumer, &ids[i]); }
    for (int i = 0; i < PRODUCERS; i++) pthread_create(&p[i], NULL, producer, NULL);
    for (int i = 0; i < PRODUCERS; i++) pthread_join(p[i], NULL);
    bq_close(q);
    for (int i = 0; i < CONSUMERS; i++) pthread_join(c[i], NULL);
    long long total = 0; long n = 0;
    for (int i = 0; i < CONSUMERS; i++) { total += sums[i]; n += counts[i]; }
    long long want = (long long)PRODUCERS * PER_PRODUCER * (PER_PRODUCER + 1) / 2;
    printf("items=%ld (want %d) sum=%lld (want %lld)\n",
           n, PRODUCERS * PER_PRODUCER, total, want);
    bq_destroy(q);
    return (n == PRODUCERS * PER_PRODUCER && total == want) ? 0 : 1;
}
```
>
> **Acceptance (all must pass):**
>
> 
>
```
gcc -Wall -Wextra -g -fsanitize=address,undefined -pthread bq.c bq_test.c -o bq_test
for cap in 1 2 8 64; do timeout 20 ./bq_test $cap; echo ''cap=$cap exit=$?"; done
gcc -Wall -Wextra -g -pthread bq.c bq_test.c -o bq_vg
timeout 120 valgrind --leak-check=full --error-exitcode=9 ./bq_vg 3
```
>
> Expected line for every run: `items=40000 (want 40000) sum=200020000 (want 200020000)` with `exit=0`. Exit `124` means a hang. Capacity `1` is the harshest test because every push and pop must wait on the other side.

> [!check]- Answer & Why
>
> 
>
```c
/* bq.c */
#include "bq.h"
#include <pthread.h>
#include <stdlib.h>

struct bq {
    int            *items;
    size_t          capacity;
    size_t          head;
    size_t          count;
    int             closed;
    pthread_mutex_t lock;
    pthread_cond_t  not_empty;
    pthread_cond_t  not_full;
};

bq *bq_create(size_t capacity) {
    if (capacity == 0) return NULL;
    bq *q = calloc(1, sizeof *q);
    if (q == NULL) return NULL;
    q->items = calloc(capacity, sizeof *q->items);
    if (q->items == NULL) { free(q); return NULL; }
    q->capacity = capacity;
    pthread_mutex_init(&q->lock, NULL);
    pthread_cond_init(&q->not_empty, NULL);
    pthread_cond_init(&q->not_full, NULL);
    return q;
}

int bq_push(bq *q, int value) {
    pthread_mutex_lock(&q->lock);
    while (q->count == q->capacity && !q->closed)
        pthread_cond_wait(&q->not_full, &q->lock);
    if (q->closed) {
        pthread_mutex_unlock(&q->lock);
        return -1;
    }
    q->items[(q->head + q->count) % q->capacity] = value;
    q->count++;
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->lock);
    return 0;
}

int bq_pop(bq *q, int *out) {
    pthread_mutex_lock(&q->lock);
    while (q->count == 0 && !q->closed)
        pthread_cond_wait(&q->not_empty, &q->lock);
    if (q->count == 0) {                 /* closed and drained */
        pthread_mutex_unlock(&q->lock);
        return -1;
    }
    *out = q->items[q->head];
    q->head = (q->head + 1) % q->capacity;
    q->count--;
    pthread_cond_signal(&q->not_full);
    pthread_mutex_unlock(&q->lock);
    return 0;
}

void bq_close(bq *q) {
    pthread_mutex_lock(&q->lock);
    q->closed = 1;
    pthread_cond_broadcast(&q->not_empty);
    pthread_cond_broadcast(&q->not_full);
    pthread_mutex_unlock(&q->lock);
}

void bq_destroy(bq *q) {
    if (q == NULL) return;
    pthread_cond_destroy(&q->not_full);
    pthread_cond_destroy(&q->not_empty);
    pthread_mutex_destroy(&q->lock);
    free(q->items);
    free(q);
}
```
>
> **Why each choice is required:**
>
> - **`while` with a two-part predicate** (`count == 0 && !closed`): the thread keeps sleeping only while there is nothing to take *and* no shutdown. After the loop, `count == 0` can only mean "closed and drained," so that test distinguishes the two exits.
> - **Drain before stopping:** items already queued when `bq_close` runs are still delivered, because `bq_pop` returns `-1` only when `count == 0`. That is why the harness total matches exactly.
> - **`signal` per push/pop, `broadcast` on close:** one new item or one new free slot satisfies at most one waiter, but shutdown unblocks everyone.
> - **Two condvars:** a push can never wake a producer by mistake, and a pop can never wake a consumer by mistake.
> - **Every access to `count`, `head`, `closed` is under `lock`,** so there are no data races, and the `size_t` underflow from the worked trace cannot happen.
> - **`bq_destroy` frees `items` then the struct,** completing the create/destroy pair, so Valgrind and ASan report no leaks.
>
> **If your run hangs (`exit=124`):** with capacity `1` only, suspect a wrong-condvar signal in push or pop. If the hang appears only at the end, suspect `signal` in `bq_close` or a missing `!q->closed` in one of the two wait loops. If the totals are wrong without a hang, suspect `if` instead of `while`, or an access outside the mutex.

> [!question] Problem B: transfer to a new setting  
> Four worker threads must not start their job until `main` finishes loading a configuration file, and `main` might finish *before* any worker starts or *after* all of them are already waiting. Using one mutex, one condvar, and one `int go` flag, write `gate_wait()` (called by each worker) and `gate_open()` (called once by `main`). State which wake call you used and why, and explain what happens in each ordering.

> [!check]- Answer & Why
>
> 
>
```c
static pthread_mutex_t gate_lock = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  gate_cv   = PTHREAD_COND_INITIALIZER;
static int go = 0;

static void gate_wait(void) {
    pthread_mutex_lock(&gate_lock);
    while (!go)
        pthread_cond_wait(&gate_cv, &gate_lock);
    pthread_mutex_unlock(&gate_lock);
}

static void gate_open(void) {
    pthread_mutex_lock(&gate_lock);
    go = 1;
    pthread_cond_broadcast(&gate_cv);
    pthread_mutex_unlock(&gate_lock);
}
```
>
> - **`broadcast`:** one state change (`go = 1`) must release *all four* waiters. `signal` would release at least one but could leave the others asleep, the same shutdown hang as before.
> - **`main` first:** `go` is already `1` when a worker arrives, so the `while` test fails immediately and the worker passes through without waiting. The earlier broadcast reached an empty wait list and did nothing, but the flag preserved the information.
> - **Workers first:** they sleep on `gate_cv`, `gate_open` sets the flag and wakes them all, and each re-acquires the mutex in turn and re-tests `go`, which is now true.
> - **Same two ideas as the queue:** the predicate lives in shared state under the mutex, and every wait is in a `while`. The gate is one-shot because `go` is never reset.

---

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| A thread must sleep until another thread changes shared data | mutex + condvar + predicate stored in shared variables |
| Any `pthread_cond_wait` | wrap it as `while (!predicate)`, never `if` |
| You just made someone's predicate true | `pthread_cond_signal` on *that predicate's* condvar |
| One change can free many waiters (shutdown, start gate) | `pthread_cond_broadcast` |
| Two different predicates | two condvars |
| Producers can finish | add a `closed` flag to the predicates and broadcast on close |

**Invariants**

- `pthread_cond_wait` releases the mutex and joins the wait list as one atomic step, and returns holding the mutex again.
- A condvar remembers nothing; `count`, `ready`, and `closed` are the memory.
- Predicate variables are read and written only with the mutex held.
- At every unlock: `0 <= count <= capacity` and `head < capacity`.

**Error traps**

| Trap | Why it bites |
| --- | --- |
| "I signaled, so it will wake later" | a signal with no waiter is gone, so a silent hang follows |
| `if` instead of `while` | another thread can take the item first, and spurious wakeups are allowed |
| Signal the "other" condvar by mistake | the right sleeper never wakes |
| `signal` at shutdown | only one of several waiters wakes, and `pthread_join` hangs |
| `bq_destroy` before joining threads | undefined behavior |

**Spiral connections.** The `pipe()` contract from ch07.it01 (block when full, block when empty, EOF when all writers are done) is the same contract as `bq_push`, `bq_pop`, and `bq_close`. The ring buffer's `count`/`capacity`/`head` invariants are the container invariants of ch05.it05, now guarded by a mutex. The mutex-protected critical section from ch09.it03 is step 1 and step 5 of the recipe.

**Next:** ch09.it05 widens from one queue to programs that hold more than one mutex.
