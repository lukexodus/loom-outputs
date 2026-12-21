## Unaided Synchronization Design

### Advance Organizer

**Goal.** Given a new specification, write the synchronization code yourself and argue two things about it: it never does anything wrong, and nobody who should proceed stays stuck.

**Refreshers**

- **Bounded buffer (ch06.it02):** producers add to a fixed-size queue and consumers remove from it, sleeping on condition variables when it is full or empty.
- **Semaphores (ch06.it03):** a counter where `wait` takes one unit, sleeping if there is none, and `post` adds one.
- **Readers, writers, and starvation (ch06.it04):** a lock can be correct and still let one waiting thread be passed over indefinitely.

**When to use this procedure:** whenever a thread must *wait until something becomes true* about shared memory.

| Word used here | Plain meaning |
| --- | --- |
| Predicate | A true/false expression about shared variables, such as `count > 0` |
| Waiter | A thread sleeping until a predicate may have become true |
| Schedule | One particular order in which the threads' steps happen |
| Drain | Hand out the items already stored before reporting "finished" |

This builds on invariants and mutexes (ch05.it02). It also repeats the argument style you used to defend your futex mutex (ch05.it06), where checking a value and going to sleep had to be one indivisible step.

### Entry Prediction

A queue needs a shutdown feature. A first attempt:

```c
/* consumer: inside q_get, holding q->m */
while (q->count == 0)
    pthread_cond_wait(&q->not_empty, &q->m);

/* q_close */
pthread_mutex_lock(&q->m);
q->closed = 1;
pthread_cond_signal(&q->not_empty);
pthread_mutex_unlock(&q->m);
```

> [!question] Entry Prediction  
> The queue is empty, three consumers are asleep, no producers exist, and `q_close` runs once. How many consumers return from `q_get`?

> [!check]- Answer & Why  
> **None.** `signal` promises to wake at least one waiter, and typically wakes one. That thread re-checks `count == 0`, finds it still true, and sleeps again. The other two were probably never woken.
>
> There are two separate bugs:
>
> 1. The **predicate** ignores `closed`, so waking a thread cannot help it leave.
> 2. The **wake-up** is too small: closing affects every waiter, so it needs `broadcast`.
>
> Fixing only one still leaves threads stuck.

### Conceptual Why + Worked Example

#### Two kinds of failure

Look at two broken queues before naming anything.

| Observed behavior | What went wrong | Can you point at the bad moment? |
| --- | --- | --- |
| `count` is 2, capacity is 2, a producer writes anyway and overwrites an unread item | Something bad **happened** | Yes: the line that overwrote it |
| A consumer sleeps after `close` and never returns | Something good **never happened** | No single line did it |

- A **safety property** says *nothing bad ever happens*. Example: an unread item is never overwritten.
- A **liveness property** says *something good eventually happens*. Example: after `close`, every blocked call returns.

You need both. A queue whose functions all sleep forever never corrupts anything, so it is perfectly safe and completely useless.

A test can catch a safety violation at the step where it occurs. For liveness, a test can only give up waiting (a timeout). To *argue* liveness, you must show that for every sleeper, some thread will wake it with its predicate true.

#### The state-predicate-waker design recipe

| Step | What you write down | Why this step exists |
| --- | --- | --- |
| 1. **State** | Shared variables, the one mutex guarding them, invariants | You cannot say what is "bad" without saying what must stay true |
| 2. **Predicate** | For each blocking call, when it may proceed. Code it as `while (!may_proceed) wait` | A wake-up is only a hint; the state decides |
| 3. **Waker** | Every line that can turn a predicate from false to true, and which threads it wakes | A missing waker is a liveness bug |
| 4. **Argue** | Safety from invariants; liveness from the waker table | Exposes gaps before running anything |
| 5. **Attack** | Hostile schedules by hand, then a stress test | Your argument may have missed a case |

#### Worked example: a queue with shutdown

**Specification**

- `q_put(q, v)` blocks while the queue is full. It returns 0 after storing `v`, or -1 if the queue is closed (`v` is not stored).
- `q_get(q, &v)` blocks while the queue is empty and open. It returns 0 with the oldest item, or -1 only when the queue is closed **and** empty.
- `q_close(q)` stops new items and releases every blocked caller.

**Step 1: State.** One mutex `m` guards `buf`, `head`, `count`, and `closed`. These invariants hold whenever `m` is unlocked:

- I1: `0 ≤ count ≤ CAP` and `0 ≤ head < CAP`.
- I2: the stored items are the `count` slots starting at `head`, wrapping around, oldest first.
- I3: `closed` only ever changes from 0 to 1.

**Step 2: Predicates.**

| Call | May proceed when | So it waits while |
| --- | --- | --- |
| `q_put` | `count < CAP` or `closed` | `count == CAP && !closed` |
| `q_get` | `count > 0` or `closed` | `count == 0 && !closed` |

`closed` appears in both because closing must be a reason to stop waiting.

**Step 3: Wakers.**

| State change | Predicate it can make true | Wake call | Why that size |
| --- | --- | --- | --- |
| put: `count++` | consumer's | `signal(not_empty)` | One item lets one consumer proceed |
| get: `count--` | producer's | `signal(not_full)` | One free slot lets one producer proceed |
| close: `closed = 1` | both | `broadcast` on both | Every waiter can now proceed |

```mermaid
flowchart LR
    P["q_put stores an item<br/>count goes up"] -->|signal| NE(["not_empty<br/>consumers sleep here"])
    G["q_get removes an item<br/>count goes down"] -->|signal| NF(["not_full<br/>producers sleep here"])
    C["q_close<br/>sets closed to 1"] -->|broadcast| NE
    C -->|broadcast| NF
    NE --> RC["consumer re-checks:<br/>count above 0, or closed"]
    NF --> RP["producer re-checks:<br/>count below CAP, or closed"]
```

**The code** (`queue.h`; defining functions in a header keeps this experiment to two files)

```c
#include <pthread.h>
#ifndef CAP
#define CAP 2
#endif
struct queue {
    int buf[CAP];
    int head, count, closed;
    pthread_mutex_t m;
    pthread_cond_t not_empty, not_full;
};
#define QUEUE_INIT { .m = PTHREAD_MUTEX_INITIALIZER, \
    .not_empty = PTHREAD_COND_INITIALIZER, .not_full = PTHREAD_COND_INITIALIZER }

int q_put(struct queue *q, int v) {
    pthread_mutex_lock(&q->m);
    while (q->count == CAP && !q->closed)          /* predicate, re-checked */
        pthread_cond_wait(&q->not_full, &q->m);    /* unlock + sleep, atomically */
    if (q->closed) {                               /* why did we leave the loop? */
        pthread_mutex_unlock(&q->m);
        return -1;
    }
    q->buf[(q->head + q->count) % CAP] = v;        /* safe: count < CAP here */
    q->count++;
    pthread_cond_signal(&q->not_empty);
    pthread_mutex_unlock(&q->m);
    return 0;
}

int q_get(struct queue *q, int *out) {
    pthread_mutex_lock(&q->m);
    while (q->count == 0 && !q->closed)
        pthread_cond_wait(&q->not_empty, &q->m);
    if (q->count == 0) {                           /* not "if closed": drain first */
        pthread_mutex_unlock(&q->m);
        return -1;
    }
    *out = q->buf[q->head];
    q->head = (q->head + 1) % CAP;
    q->count--;
    pthread_cond_signal(&q->not_full);
    pthread_mutex_unlock(&q->m);
    return 0;
}

void q_close(struct queue *q) {
    pthread_mutex_lock(&q->m);
    q->closed = 1;
    pthread_cond_broadcast(&q->not_empty);
    pthread_cond_broadcast(&q->not_full);
    pthread_mutex_unlock(&q->m);
}
```

**Step 4a: Safety argument.** `pthread_cond_wait` returns only after re-acquiring `m`, so every check and the action that follows happen under one hold of the lock.

- **No overwrite:** at the store, the queue is not closed. The loop has ended, so `count < CAP`.
- **No read of an empty slot:** at the read, `count > 0`.
- **Nothing accepted after close:** `closed` is tested under `m` just before storing, and by I3 it never reverts.
- **No early "finished":** `q_get` returns -1 only if `count == 0`, which after the loop implies `closed`. No put can add items after that.

**Step 4b: Liveness argument.** First state the assumptions: the scheduler eventually runs every runnable thread, every thread waiting for `m` eventually gets it, and every critical section finishes.

- **No lost wakeup:** a thread checks its predicate and goes to sleep without a gap. Any change to the state needs `m`, so it happens either before the check (the thread sees it) or after the thread is asleep (the wake call reaches it).
- **After close:** the broadcast wakes all sleepers. Later callers see `closed` and never sleep. So every blocked call returns.
- **Items do not sit unnoticed:** each stored item sends a signal. The woken consumer either takes an item or finds that another consumer already took it. Either way, items are being consumed. The same holds for free slots.

`signal` is enough for put and get only because both conditions hold: all waiters on that condition variable have the **same predicate**, and one change lets **only one** of them proceed.

**Step 5a: Attack by hand.** Choose the worst moment for each event. Here `CAP` is 1.

| # | Producer P | Consumer C | Closer | `count`, `closed` |
| --- | --- | --- | --- | --- |
| 1 | puts A |  |  | 1, 0 |
| 2 | puts B: full, sleeps |  |  | 1, 0 |
| 3 |  |  | closes, broadcasts | 1, 1 |
| 4 | wakes, sees `closed`, returns -1 |  |  | 1, 1 |
| 5 |  | gets A, returns 0 |  | 0, 1 |
| 6 |  | gets again, returns -1 |  | 0, 1 |

B was rejected and reported as rejected. A was accepted and delivered. Nobody is left asleep.

A second attack: a consumer is signalled, but a newly arriving consumer locks `m` first and takes the item. The signalled one re-checks `count == 0` and sleeps again. That is correct, and it is why the check is `while`, not `if`.

**Step 5b: Attack by machine.** A *stress test* runs the code many times with varying timing. Save this as `stress.c`:

```c
#include <assert.h>
#include <sched.h>
#include <stdio.h>
#include <string.h>
#include "queue.h"
#define NP 3
#define NC 3
#define N 200

static struct queue q = QUEUE_INIT;
static int accepted[NP * N], received[NP * N];
static pthread_mutex_t test_m = PTHREAD_MUTEX_INITIALIZER;

static void *producer(void *arg) {
    int p = *(int *)arg;
    for (int i = 0; i < N; i++) {
        if (q_put(&q, p * N + i) != 0) break;
        accepted[p * N + i] = 1;      /* only this thread writes it */
        if (i % 7 == p) sched_yield();   /* give up the CPU: shakes up timing */
    }
    return NULL;
}
static void *consumer(void *arg) {
    (void)arg;
    int v, last[NP] = { -1, -1, -1 };
    while (q_get(&q, &v) == 0) {
        assert(v > last[v / N]);      /* each producer's items stay in order */
        last[v / N] = v;
        pthread_mutex_lock(&test_m);
        received[v]++;
        pthread_mutex_unlock(&test_m);
    }
    return NULL;
}
int main(void) {
    for (int round = 0; round < 2000; round++) {
        q.head = q.count = q.closed = 0;   /* all threads joined */
        memset(accepted, 0, sizeof accepted);
        memset(received, 0, sizeof received);
        pthread_t p[NP], c[NC];
        int id[NP];
        for (int i = 0; i < NC; i++) pthread_create(&c[i], NULL, consumer, NULL);
        for (int i = 0; i < NP; i++) { id[i] = i; pthread_create(&p[i], NULL, producer, &id[i]); }
        for (int i = 0; i < round % 50; i++) sched_yield();  /* vary close time */
        q_close(&q);
        for (int i = 0; i < NP; i++) pthread_join(p[i], NULL);
        for (int i = 0; i < NC; i++) pthread_join(c[i], NULL);
        for (int v = 0; v < NP * N; v++) assert(received[v] == accepted[v]);
    }
    puts("2000 rounds passed");
    return 0;
}
```

```bash
gcc -Wall -Wextra -O2 -pthread stress.c -o stress
timeout 60 ./stress; echo "exit=$?"     # exit=124 means it hung
```

The `assert` lines check safety: each accepted item is received exactly once, in order. `timeout` is a practical check for liveness. This passed 2,000 rounds with `CAP` 2, and again with `-DCAP=1`, on a 2-core Linux machine.

#### Why adding a lock is not automatically safer

A common belief is that an extra lock can only make code more cautious. Two changes to this queue show otherwise.

**Change A: an outer lock "for extra protection."**

```c
int safe_get(struct queue *q, int *out) {
    pthread_mutex_lock(&api_lock);
    int r = q_get(q, out);              /* may sleep inside */
    pthread_mutex_unlock(&api_lock);
    return r;
}
/* safe_put wraps q_put with the same api_lock */
```

A consumer finds the queue empty and sleeps. `pthread_cond_wait` releases **only** `q->m`, so the consumer still holds `api_lock`. Every producer now blocks on `api_lock`, and the item the consumer needs can never arrive. Nothing gets corrupted (safety holds), but progress stops (liveness fails).

**Change B: one lock for producers, another for consumers.** Now `count++` and `count--` run under different mutexes. They can interleave as non-atomic read-modify-writes and leave `count` wrong (safety fails). A consumer's check-then-sleep also no longer excludes a producer's update, so a wakeup can be lost (liveness fails).

The useful question is not "how many locks?" but **"which lock protects which invariant, and what is still held while I sleep?"**

### Faded Example

A **latch** lets threads wait until `N` jobs have finished, or until the work is cancelled.

- `latch_done` records one finished job.
- `latch_wait` returns 0 if all jobs finished, or -1 if cancelled first.
- `latch_cancel` has no effect once all jobs have finished.
- Once the outcome is decided, it never changes.

**State (given):** mutex `m` guards `remaining` (starts at `N > 0`) and `cancelled` (starts at 0). There is one condition variable, `decided`.

> [!question] Faded Example: fill blanks ① to ④
>
> 
>
```c
void latch_done(struct latch *l) {
    pthread_mutex_lock(&l->m);
    if (l->remaining > 0 && !l->cancelled) {
        l->remaining--;
        /* ① when should anyone be woken, and with which call? */
    }
    pthread_mutex_unlock(&l->m);
}
void latch_cancel(struct latch *l) {
    pthread_mutex_lock(&l->m);
    if (l->remaining > 0) {
        l->cancelled = 1;
        /* ② wake call */
    }
    pthread_mutex_unlock(&l->m);
}
int latch_wait(struct latch *l) {
    pthread_mutex_lock(&l->m);
    while (/* ③ */)
        pthread_cond_wait(&l->decided, &l->m);
    int r = /* ④ */;
    pthread_mutex_unlock(&l->m);
    return r;
}
```
>
> Then write one safety property and one liveness property, each with a one-sentence argument.

> [!check]- Answer & Why
>
> - ① `if (l->remaining == 0) pthread_cond_broadcast(&l->decided);` The predicate becomes true only on the last job, and then **every** waiter may proceed.
> - ② `pthread_cond_broadcast(&l->decided);` Cancellation also releases everyone.
> - ③ `l->remaining > 0 && !l->cancelled` This is the negation of "finished or cancelled".
> - ④ `(l->remaining == 0) ? 0 : -1`
>
> **Safety:** all `latch_wait` calls report the same outcome. `done` refuses to count after cancel, and `cancel` refuses once `remaining` is 0, so at most one of the two outcomes can ever become true.
>
> **Liveness:** if all `N` jobs call `done`, or someone calls `cancel`, every waiter returns. The transition that decides the outcome broadcasts, and later waiters skip the loop. If a job crashes without calling `done` and nobody cancels, waiters stay blocked. That is an assumption you must state.
>
> Using `signal` at ① would release one waiter and could leave the others asleep permanently.

### Boundary Conditions & Failure Modes

| Limit | What it means | What to do |
| --- | --- | --- |
| An informal argument can miss cases | You argue only about schedules you thought of | Follow it with adversarial testing |
| A passing stress test is not proof | It samples some schedules, not all | Vary sizes, thread counts, timing and machines; keep the invariants in `assert` |
| Liveness depends on assumptions | With a full queue, no consumer and no `close`, `q_put` waits forever, as specified | Write down who is obliged to act |
| "Progress" is not "fairness" | These mutexes and condition variables do not promise first-come, first-served order, so one producer could be repeatedly overtaken | If each caller must get a turn, add an admission policy and argue it separately |
| Spurious wakeups | POSIX allows a wait to return even without a matching signal | Always loop on the predicate |
| Destroying the queue | `q_close` does not mean all threads have left the queue | Join every user before destroying mutexes or condition variables |

**Does the test detect real bugs?** I planted three in `queue.h`, one at a time, and ran each 20 times on the same 2-core machine:

| Planted bug | Result |
| --- | --- |
| `signal` instead of `broadcast` in close | Timed out in 20 of 20 runs |
| `if` instead of `while` around the waits | Assertion failed in 20 of 20 runs |
| `q_get` quits on `closed` without draining | Assertion failed in 20 of 20 runs |

This shows the harness is sensitive to these three mistakes on that machine. It says nothing certain about other mistakes.

### Exit Check (Unassisted Problem & Transfer)

Work on paper or in an editor before opening either key.

> [!question] Unassisted Problem: a memory budget  
> A program shares a budget of `total` units.
>
> - `acquire(n)` blocks until `n` units are available, then takes all `n` at once. It returns 0 on success. It returns -1 if `n` is invalid or the budget is closed.
> - `release(n)` returns units previously acquired, even after close.
> - `close()` makes blocked and future `acquire` calls return -1.
>
> Produce: (1) state and invariant, (2) predicate, (3) waker table, (4) code, (5) safety and liveness arguments, (6) one hostile schedule, and one thing your design does **not** guarantee.

> [!check]- Answer & Why  
> **State:** `m` guards `avail` and `closed`; `total` never changes after setup. Invariant: `0 ≤ avail ≤ total`, and `avail` plus all units currently held equals `total`.
>
> **Predicate:** proceed when `avail >= n || closed`.
>
> **Wakers:** `release` and `close` both **broadcast** on one condition variable, `changed`.
>
> 
>
```c
struct budget { int total, avail, closed;
                pthread_mutex_t m; pthread_cond_t changed; };

int budget_acquire(struct budget *b, int n) {
    if (n <= 0 || n > b->total) return -1;   /* n > total would sleep forever */
    pthread_mutex_lock(&b->m);
    while (b->avail < n && !b->closed)
        pthread_cond_wait(&b->changed, &b->m);
    if (b->closed) { pthread_mutex_unlock(&b->m); return -1; }
    b->avail -= n;
    pthread_mutex_unlock(&b->m);
    return 0;
}
void budget_release(struct budget *b, int n) {
    pthread_mutex_lock(&b->m);
    b->avail += n;
    pthread_cond_broadcast(&b->changed);
    pthread_mutex_unlock(&b->m);
}
void budget_close(struct budget *b) {
    pthread_mutex_lock(&b->m);
    b->closed = 1;
    pthread_cond_broadcast(&b->changed);
    pthread_mutex_unlock(&b->m);
}
```
>
> **Safety:** units are subtracted only after `avail >= n` was checked under the same lock hold, so `avail` never goes negative. No acquire succeeds after close. The upper bound assumes callers release only what they hold.
>
> **Liveness:** every change that could satisfy a waiter wakes all of them. A request that fits, on a budget where it stays fitting until the thread runs, succeeds. Close releases everyone.
>
> **Why `signal` fails:** A wants 3, B wants 1, and `avail` is 0. `release(1)` signals, and suppose A wakes. A sees `1 < 3` and sleeps. B stays asleep although its unit is free. The waiters have **different predicates**, and the waker cannot choose the right one.
>
> **Not guaranteed:** a request for many units can be starved by a steady stream of small ones that keep `avail` low. This resembles writer starvation. Preventing it requires an admission policy, such as serving requests in arrival order.

> [!question] Transfer: the same shutdown idea with semaphores  
> A coworker builds the queue with semaphores `empty` (starts at `CAP`) and `full` (starts at 0), plus mutex `m`:
>
> 
>
```c
put:   sem_wait(&empty); lock(m);
       if (closed) { unlock(m); return -1; }
       store; unlock(m); sem_post(&full); return 0;
get:   sem_wait(&full);  lock(m);
       if (count == 0) { unlock(m); return -1; }
       remove; unlock(m); sem_post(&empty); return 0;
close: lock(m); closed = 1; unlock(m);
       sem_post(&full); sem_post(&empty);
```
>
> Three consumers are blocked on an empty queue and `close` runs. What happens? Repair it without counting threads, then argue why `count == 0` in `get` can only mean the queue is closed.

> [!check]- Answer & Why  
> **Failure:** `close` posts `full` once, so one consumer returns -1 and two stay blocked. This is a liveness failure. A semaphore has no broadcast.
>
> **Repair:** every thread that leaves because of shutdown passes the unit on.
>
> 
>
```c
put:  if (closed) { unlock(m); sem_post(&empty); return -1; }
get:  if (count == 0) { unlock(m); sem_post(&full); return -1; }
```
>
> One posted unit now releases blocked consumers one after another. The same applies to producers. Unlike a condition-variable signal, a post is remembered in the counter, so a consumer that arrives later also finds it.
>
> **Why `count == 0` implies closed:** before close, each unit posted on `full` corresponds to one stored item, so a successful `sem_wait(&full)` guarantees an item is there for that thread. `close` adds exactly one extra unit with no item, and an exiting consumer takes one and returns one. So finding no item is possible only after close. Since no put stores after close, the queue stays empty.
>
> This code also assumes `sem_wait` is not interrupted by a signal handler. If it can be, check for an error with `errno == EINTR` and retry.
>
> **What transfers:** state, predicate, waker still applies. Only the waking mechanism changed.

### Retention Anchors

**Decision triggers**

| When you see... | Ask or do... |
| --- | --- |
| "Block until..." in a specification | Write the predicate first |
| A new state such as `closed` or `cancelled` | Add it to every affected predicate and add its wakers |
| Waiters with different needs on one condition variable | Use `broadcast`, or give each kind its own condition variable |
| A semaphore queue that needs shutdown | Each exiting waiter passes the unit on |
| A proposal to add a lock | Ask what it protects and what stays held during sleep |

**Invariants of the method**

- Check the predicate and act on it under the same mutex hold.
- Wait in a `while` loop.
- Every transition that can make a predicate true has a waker.
- Argue safety **and** liveness, state your assumptions, then attack.

**Common error traps**

- "It never corrupts data, so it is correct." It may never finish.
- "I signalled, so the waiter will proceed." It proceeds only if its predicate is true.
- "`closed` means return immediately." Check whether the specification requires draining.
- "More locks are safer." A lock held during sleep can block the only thread able to wake you.
- "The stress test passed, so it is proven." It only failed to find a bug.
