## Build a Bounded Blocking Queue

### Advance Organizer

**Goal.** Write a thread-safe queue with a fixed maximum size from a blank file, and predict exactly how it breaks when one `while` becomes an `if`.

**When this applies.** Some threads create work and others finish it, and waiting work must not grow without limit. In the unbounded-channel OOM autopsy (ch05.it01), arrivals outran completions, and the backlog grew until the process was OOM-killed.

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| **Producer** | A thread that adds items |
| **Consumer** | A thread that removes items |
| **Capacity bound** | The maximum number of items the queue may hold |
| **Blocking** | A thread that cannot proceed sleeps until it can |
| **Predicate** | A true/false test on shared data, such as `count == 0` |

**You already have:** mutex lock and unlock, preparing data outside a critical section (ch03.it03), and circular index arithmetic (ch04.it04).

**Two new calls:**

- `pthread_cond_wait(&cv, &mu)` releases the mutex and puts the thread to sleep. Before it returns, it takes the mutex again.
- `pthread_cond_signal(&cv)` wakes at least one thread sleeping on `cv`, if there is one.

Here `cv` is a **condition variable**, a place where threads sleep until another thread tells them to look again.

> [!question] Entry Prediction  
> The queue is empty. This is a first attempt at removing an item:
>
> 
>
```c
pthread_mutex_lock(&q->mu);
if (q->count == 0)
    pthread_cond_wait(&q->not_empty, &q->mu);
item = take_oldest(q);      /* does count-- */
pthread_mutex_unlock(&q->mu);
```
>
> 1. Consumer C1 sleeps in the wait. A producer adds one item and signals. Consumer C2 then arrives and gets the mutex **before** C1. What happens to C1?
> 2. In a different run, the producer signals **before** any consumer is waiting. Is that signal saved for the next waiter?

> [!check]- Answer & Why
>
> 1. C2 takes the only item. C1 later gets the mutex, returns from the wait, and removes from an empty queue. The signal reported that something changed. It did not reserve the item for C1.
> 2. No. A signal with no waiter does nothing. The code above survives this only because it checks `count` first: a later consumer sees `count == 1` and never sleeps. **The queue's data remembers; the condition variable does not.**

### Conceptual Why + Worked Example

#### Why put a bound on it?

Suppose items arrive at 5,000 per second, consumers finish 4,000 per second, and each item occupies 4,096 bytes.

|  | Unbounded | Capacity 10,000 |
| --- | --- | --- |
| Backlog growth | 1,000 items/s | 1,000 items/s until full |
| After 10 minutes | 600,000 items, about 2.29 GiB | 10,000 items, about 39 MiB |
| When full | Never full | Full after 10 s, then `push` waits |

Little's Law, $L = \lambda W$, shows a second effect. With the queue full ($L = 10{,}000$) and consumers completing $\lambda = 4{,}000$ per second, an accepted item spends about $W = 10{,}000 / 4{,}000 = 2.5$ seconds inside. This does not count the time a producer spent waiting to get in.

So choose capacity from two budgets and take the **smaller** result. With a 64 MiB memory budget and a 0.5 s queue-time budget:

- Memory allows $67{,}108{,}864 / 4{,}096 = 16{,}384$ items.
- Time allows $4{,}000 \times 0.5 = 2{,}000$ items.
- Choose 2,000, then check that it has enough headroom for your arrival bursts.

#### Step 1: Write the invariant and predicates first

The invariant, true whenever the mutex is free, is `0 <= count <= cap`.

| Operation | Must wait while | Sleeps on | After changing data, signals |
| --- | --- | --- | --- |
| `push` | `count == cap` (full) | `not_full` | `not_empty` |
| `pop` | `count == 0` (empty) | `not_empty` | `not_full` |

In the single-producer single-consumer ring (ch04.it04), each index had one owner. With many producers and consumers that is no longer true, so one mutex protects everything. Storing `head` and `count` also makes full and empty unambiguous.

#### Step 2: Write the queue

```c
#include <pthread.h>
#include <stdlib.h>

typedef struct {
    void **slot;                /* ring of cap pointers               */
    size_t cap, head, count;    /* head = index of the oldest item    */
    pthread_mutex_t mu;         /* protects head, count and the slots */
    pthread_cond_t not_empty;   /* consumers sleep here               */
    pthread_cond_t not_full;    /* producers sleep here               */
} bq_t;

int bq_init(bq_t *q, size_t cap) {
    if (cap == 0) return -1;    /* every push and pop would sleep forever */
    q->slot = calloc(cap, sizeof *q->slot);
    if (!q->slot) return -1;
    q->cap = cap;
    q->head = q->count = 0;
    pthread_mutex_init(&q->mu, NULL);
    pthread_cond_init(&q->not_empty, NULL);
    pthread_cond_init(&q->not_full, NULL);
    return 0;
}

void bq_push(bq_t *q, void *item) {     /* build item BEFORE calling */
    pthread_mutex_lock(&q->mu);         /* check and wait under one lock */
    while (q->count == q->cap)          /* re-test after every wakeup */
        pthread_cond_wait(&q->not_full, &q->mu);
    q->slot[(q->head + q->count) % q->cap] = item;   /* first free slot */
    q->count++;
    pthread_cond_signal(&q->not_empty); /* state first, then signal */
    pthread_mutex_unlock(&q->mu);
}

void *bq_pop(bq_t *q) {
    pthread_mutex_lock(&q->mu);
    while (q->count == 0)
        pthread_cond_wait(&q->not_empty, &q->mu);
    void *item = q->slot[q->head];
    q->head = (q->head + 1) % q->cap;
    q->count--;
    pthread_cond_signal(&q->not_full);  /* one slot freed, wake one */
    pthread_mutex_unlock(&q->mu);
    return item;
}
```

#### Step 3: Why the wait releases the mutex

In the mutex convoy stall (ch03.it01), threads piled up behind a lock. A consumer that slept while **holding** `mu` would be worse: no producer could ever add the item it needs.

`pthread_cond_wait` releases the mutex and begins waiting as one indivisible step. A producer therefore cannot change the queue and signal in a gap between "I saw it was empty" and "I am asleep."

#### Step 4: Why `while`, not `if`

Returning from a wait means "look again." It does not mean "your predicate is now false."

```mermaid
sequenceDiagram
    participant C1 as Consumer C1
    participant P as Producer P
    participant C2 as Consumer C2
    participant Q as Queue and mutex
    C1->>Q: lock, see count = 0
    C1->>Q: wait, releasing the mutex
    P->>Q: lock, add X, count = 1
    P-->>C1: signal not_empty
    P->>Q: unlock
    C2->>Q: get the mutex before C1
    C2->>Q: take X, count = 0, unlock
    Q-->>C1: C1 relocks and wait returns
    Note over C1,Q: With if, C1 pops an empty queue
    Note over C1,Q: With while, C1 sees count = 0 and sleeps
```

A woken thread can find nothing to do for two reasons:

1. **Another thread got there first**, as above.
2. **Spurious wakeup:** POSIX permits a wait to return even when you sent no signal meant to wake it.

With `if`, `count--` on zero wraps around in unsigned `size_t` to 18,446,744,073,709,551,615. The tests `count == 0` and `count == cap` then stop matching, and the bound is gone.

#### Step 5: Why a signal is not a saved message

This consumer waits for "the producer's signal" without testing anything:

```c
pthread_mutex_lock(&q->mu);
pthread_cond_wait(&q->not_empty, &q->mu);   /* BUG: no predicate */
```

| Order | Event | Result |
| --- | --- | --- |
| 1 | Producer adds X and signals | Nobody is waiting, so nothing wakes |
| 2 | Consumer locks and waits | It sleeps beside an available item |
| 3 | No further pushes happen | It can sleep forever |

The `while` loop fixes both mistakes: it skips the wait when an item already exists, and it repeats the wait when a wakeup was useless.

#### Step 6: Prove it

The **conservation test** requires every item to come out exactly once. Capacity 1 forces constant waiting. Append this to the queue code:

```c
#include <stdio.h>
#include <stdint.h>
#include <stdatomic.h>
#define NP 4
#define NC 4
#define PER 50000
static bq_t q;
static atomic_int seen[NP * PER + 1];

static void *prod(void *a) {
    uintptr_t p = (uintptr_t)a;
    for (uintptr_t i = 0; i < PER; i++)
        bq_push(&q, (void *)(p * PER + i + 1));   /* unique ID, never 0 */
    return NULL;
}
static void *cons(void *a) {
    void *x;
    while ((x = bq_pop(&q)) != NULL)              /* NULL means stop */
        atomic_fetch_add(&seen[(uintptr_t)x], 1);
    return NULL;
}
int main(void) {
    pthread_t p[NP], c[NC];
    if (bq_init(&q, 1) != 0) return 1;
    for (int i = 0; i < NC; i++) pthread_create(&c[i], NULL, cons, NULL);
    for (uintptr_t i = 0; i < NP; i++)
        pthread_create(&p[i], NULL, prod, (void *)i);
    for (int i = 0; i < NP; i++) pthread_join(p[i], NULL);
    for (int i = 0; i < NC; i++) bq_push(&q, NULL);   /* one stop each */
    for (int i = 0; i < NC; i++) pthread_join(c[i], NULL);
    long lost = 0, dup = 0;
    for (int i = 1; i <= NP * PER; i++) {
        int n = atomic_load(&seen[i]);
        if (n == 0) lost++;
        if (n > 1) dup++;
    }
    printf("lost=%ld dup=%ld\n", lost, dup);
    return lost || dup;
}
```

Build with `gcc -O2 -Wall -pthread bq.c -o bq`. In test runs on a 2-core Linux machine:

| Build | Result |
| --- | --- |
| `while` | `lost=0 dup=0` |
| `if` in both functions | Over 180,000 of 200,000 IDs lost, plus duplicates; counts varied by run |
| `if`, under ThreadSanitizer (a race detector) | Still broken, with **no warnings** |

The detector was silent because every access still holds the mutex. This is a logic bug, not a data race.

**A more targeted reproducer:** start one consumer on an empty queue, give it time to fall asleep, then wake it without adding anything.

```c
pthread_mutex_lock(&q.mu);
pthread_cond_broadcast(&q.not_empty);   /* wake all; count is still 0 */
pthread_mutex_unlock(&q.mu);
```

The `while` version goes back to sleep. The `if` version returns from `pop` although nothing was pushed. `pthread_cond_broadcast` wakes **all** threads waiting on that condition variable.

### Faded Example

> [!question] Fill the four blanks  
> `bq_pop_batch` removes between 1 and `max` items in one critical section. Assume `max >= 1`.
>
> 
>
```c
size_t bq_pop_batch(bq_t *q, void **out, size_t max) {
    pthread_mutex_lock(&q->mu);
    /* (1) loop header */ ______
        /* (2) sleep   */ ______
    size_t n = q->count < max ? q->count : max;
    for (size_t i = 0; i < n; i++) {
        out[i] = q->slot[q->head];
        q->head = (q->head + 1) % q->cap;
    }
    /* (3) update state */ ______
    /* (4) wake         */ ______
    pthread_mutex_unlock(&q->mu);
    return n;
}
```

> [!check]- Answer & Why
>
> 1. `while (q->count == 0)`: wait only while there is nothing at all to take. Waiting for `max` items could leave a partial batch stuck.
> 2. `pthread_cond_wait(&q->not_empty, &q->mu);`: sleep where `push` signals, releasing the same mutex that protects `count`.
> 3. `q->count -= n;`: subtract exactly what was removed.
> 4. `pthread_cond_broadcast(&q->not_full);`: up to `n` slots are now free, so several producers may be able to proceed. A single signal promises only that at least one wakes, which can leave others asleep beside free slots. Broadcast is safe because every producer re-tests in its `while` loop.

### Boundary Conditions & Failure Modes

#### Wrong wakeup target

Using **one** condition variable for both "full" and "empty", with `signal`, can hang even with `while`. Take capacity 1, one producer P, and consumers C1 and C2:

| Step | Event | Sleeping afterward |
| --- | --- | --- |
| 1 | Both consumers find the queue empty | C1, C2 |
| 2 | P adds A and signals, waking C1; P then finds the queue full | C2, P |
| 3 | C1 removes A and signals, but wakes C2 | P |
| 4 | C1 and C2 both find the queue empty | P, C1, C2 |

Everyone sleeps, although P has room. In test runs, this variant hung all five times. Use two condition variables when waiters need different predicates.

#### Limits of the design

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Arrivals exceed completions for a long time | Queue stays full and producers keep waiting | A bound limits queued items; it adds no processing capacity |
| Many threads, tiny work per item | All operations contend on `mu`, a lock-bound throughput ceiling | Profile first; adding threads may only add contention |
| Caller holds lock A during `push` on a full queue, and consumers need A | Circular wait: deadlock | Do not call a waiting operation while holding another lock |
| Estimating total memory | Items held by waiting producers and busy consumers are outside `count` | If each thread holds at most one item, budget `cap + producers + consumers` items |
| Stopping consumers | This queue has no close operation | Join producers, then push one `NULL` per consumer; ordinary items must not be `NULL` |
| Destroying the queue | Destroying a condition variable with sleepers is undefined behavior | Join all users first |
| Expecting waiters to be served in order | Items leave oldest first, but sleeping **threads** have no such guarantee | Do not rely on wake order |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: build, then predict  
> **A.** Close this page. From a blank file, write `bq_init`, `bq_push`, `bq_pop` and a conservation test.
>
> **B.** Replace `while` with `if` in `push`. Capacity is 2, `head = 0`, and the slots hold `[A, B]`. Producer P1 is asleep trying to push C. A consumer pops once and signals. Before P1 gets the mutex, producer P2 pushes D. P1 then resumes. Give the final slots, `head` and `count`. What do the next three pops return?

> [!check]- Answer & Why  
> **A.** Your code passes if it prints `lost=0 dup=0` over repeated runs and also has: a nonzero capacity check, both waits inside `while`, two condition variables, state changes and their checks under one mutex, and a signal to the *opposite* side. A passing stress test is evidence, not proof, so inspect these by eye too.
>
> **B.**
>
| Event | Slots | head | count |
| --- | --- | --- | --- |
| Start | [A, B] | 0 | 2 |
| Consumer pops A | [-, B] | 1 | 1 |
| P2 pushes D | [D, B] | 1 | 2 |
| P1 resumes without re-testing | [D, C] | 1 | **3** |
>
> P1 writes at index `(1 + 2) % 2 = 1`, overwriting B, which nobody has read. The next three pops return **C, D, C**: B is lost and C is delivered twice. Since `count = 3` no longer equals `cap = 2`, the next producer does not wait either.

> [!question] Transfer: a byte budget  
> Item sizes now range from 20 bytes to many megabytes, so an item count no longer bounds memory well. Change the queue so queued payload never exceeds `budget` bytes, while keeping `cap` ring slots. Give the wait predicate, the handling of an item larger than `budget`, and the wake call used by `pop`. Explain the wake choice with `budget = 100`, two queued 50-byte items, and waiting producers needing 80 and 20 bytes.

> [!check]- Answer & Why  
> Store each item's length beside its pointer, and keep a `used` byte total.
>
> 
>
```c
/* in push, before locking; budget never changes after init */
if (len > q->budget) return -1;     /* it could never fit */
pthread_mutex_lock(&q->mu);
while (q->count == q->cap || len > q->budget - q->used)
    pthread_cond_wait(&q->not_full, &q->mu);
/* store item and len, then count++, used += len, signal not_empty */

/* in pop: take the entry, then count--, used -= its len */
pthread_cond_broadcast(&q->not_full);
```
>
> Popping one 50-byte item leaves `used = 50`. With `signal`, the 80-byte producer might be the one woken. It still cannot fit and sleeps again, while the 20-byte producer, which **can** fit, stays asleep. `broadcast` lets every producer test its own predicate.
>
> Two details matter. Writing `len > budget - used` avoids overflow in `used + len`, and is safe because `used <= budget`. Broadcast does not guarantee fairness: a steady stream of small items could keep a large one waiting indefinitely.

### Retention Anchors

**Decision triggers**

- Producers can outrun consumers: set a capacity bound, sized from both memory and queue time.
- A thread must wait for shared data to change: use a mutex, a predicate and a condition variable.
- One change may enable several waiters, or waiters need different amounts: consider `broadcast`.

**Invariants**

- `0 <= count <= cap` whenever the mutex is free.
- Every wait has this shape: **lock → `while` (cannot proceed) wait → change data → signal or broadcast → unlock**.
- A wakeup is a request to re-test, never permission to proceed.

**Error traps**

| Trap | Failure to expect |
| --- | --- |
| `if` around the wait | Removal from empty, or overwrite when full |
| Wait with no predicate | An earlier signal is missed and the thread sleeps |
| One condition variable plus `signal` | The wrong waiter wakes, and all may end up asleep |
| Race detector reports nothing | Logic and waiting bugs can remain |

**Next:** waiting is one possible response to a full queue. The next unit, *Full Queue: Block, Reject or Drop*, asks when it is the right one.
