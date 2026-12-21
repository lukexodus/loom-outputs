## The Bounded Buffer

### Advance Organizer

**Goal.** Write a correct producer and consumer without help, and explain from a trace why two tempting shortcuts fail.

**When this applies.** Use this procedure when threads hand work to each other through a space with a size limit, such as a queue of network requests or log lines.

**Prerequisite refreshers**

- **ch00.it06:** a `struct` groups fields, and heap nodes linked from `head` to `tail` form a first-in, first-out (FIFO) queue.
- **ch06.it01:** `pthread_cond_wait` releases the mutex and sleeps as one atomic step, then takes the mutex again before returning. `pthread_cond_signal` wakes a sleeper.

**New words**

| Word | Plain meaning |
| --- | --- |
| Producer | A thread that adds items |
| Consumer | A thread that removes items |
| Bounded buffer | A shared queue holding at most `cap` items |
| Predicate | A true/false test on shared data, such as `count == 0` |

A producer must wait while the buffer is full. A consumer must wait while it is empty. The mutex and invariant ideas from ch05.it02 still protect the data, and condition variables add the waiting.

> [!question] Entry Prediction  
> A consumer runs this code. `pop` removes the oldest node and assumes one exists.
>
> 
>
```c
pthread_mutex_lock(&b->lock);
if (b->count == 0)
    pthread_cond_wait(&b->not_empty, &b->lock);
node_t *n = pop(b);
```
>
> Consumer C1 is asleep in the wait. A producer adds one item and signals. Is C1 certain to find that item? Choose yes or no, and name the step that justifies your choice.

> [!check]- Answer & Why  
> **No.** The signal only makes C1 *runnable*. Before C1 runs and gets the mutex back, a second consumer C2 can lock the mutex and take the item. C1 then returns from `wait`, and `if` never looks at `count` again.

### Conceptual Why + Worked Example

#### Step 1: Trace the broken version

Start with an empty buffer, capacity 1, one producer P and two consumers.

| # | Who | What happens | `count` | C1's state |
| --- | --- | --- | --- | --- |
| 1 | C1 | Locks, finds `count == 0`, calls `wait` (unlocks and sleeps) | 0 | blocked |
| 2 | P | Locks, adds item A, signals `not_empty` | 1 | runnable |
| 3 | P | Unlocks | 1 | runnable |
| 4 | C2 | Locks first, skips the wait, takes A, unlocks | 0 | runnable |
| 5 | C1 | Gets the mutex, `wait` returns, continues past the `if` | 0 | running |
| 6 | C1 | Pops an empty list: `head` is `NULL` | 0 | crashes |

```mermaid
sequenceDiagram
    participant C1
    participant B as Buffer and mutex
    participant P
    participant C2
    C1->>B: lock, see count 0
    C1->>B: wait (unlock and sleep)
    P->>B: lock, add A, count 1
    P-->>C1: signal, C1 is now runnable
    P->>B: unlock
    C2->>B: lock, take A, count 0, unlock
    B-->>C1: mutex reacquired, wait returns
    C1->>B: pop without re-testing, SIGSEGV
```

Step 4 is possible because runnable is not the same as running. C1 may sit on a run queue, and it must still obtain the mutex like any other thread.

In step 6, reading `n->next` through a `NULL` pointer accesses address 8 (the position of `next` inside a node on x86-64). That page is not mapped, so the kernel delivers `SIGSEGV`.

#### Step 2: Re-check the predicate in a `while` loop

```c
while (b->count == 0)
    pthread_cond_wait(&b->not_empty, &b->lock);
```

Replay the same schedule. At step 5, `wait` returns, the loop tests `count == 0` again, finds it true, and C1 goes back to sleep. Nothing breaks.

**Misconception to remove: "If `wait` returned, my condition is true."** A return from `wait` means only that you are running again and hold the mutex. The predicate can be false for three reasons:

1. Another thread got there first, as C2 did.
2. POSIX allows `wait` to return even though no thread signaled for you. This is called a **spurious wakeup**.
3. A thread may wake many sleepers when only one can proceed (Step 4).

A signal is therefore a hint: "something changed, look again." OSTEP calls this behavior *Mesa semantics*.

#### Step 3: State the bounded-buffer invariant

Whenever the mutex is free, all of these hold:

- $0 \le \text{count} \le \text{cap}$
- `count` equals the number of nodes reachable from `head`
- If `count` is 0, `head` and `tail` are `NULL`. Otherwise they point to the oldest and newest nodes.

`wait` releases the mutex, so the invariant must also be true every time you call it.

**Why the loops preserve it:** a producer leaves its loop only when `count < cap`, while holding the mutex. Adding one item therefore cannot exceed `cap`. A consumer leaves only when `count > 0`, so removing one cannot go below 0. Both update the list and `count` before unlocking.

#### Step 4: Choose signal or broadcast

| Call | Effect on threads asleep on that condition variable |
| --- | --- |
| `pthread_cond_signal` | Wakes at least one. You cannot choose which. |
| `pthread_cond_broadcast` | Wakes all of them. They reacquire the mutex one at a time. |

We use two condition variables, so each one holds only one kind of sleeper.

```mermaid
flowchart LR
    P[put adds one item] -->|signal not_empty| C[one sleeping consumer]
    C --> G[get frees one slot]
    G -->|signal not_full| Q[one sleeping producer]
    Q --> P
```

One new item can satisfy only one consumer, and every consumer is waiting for the same thing. Waking one is enough. The same reasoning applies to one free slot and the producers.

#### Step 5: The complete program

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct node { int value; struct node *next; } node_t;

typedef struct {
    node_t *head, *tail;
    int count, cap;
    pthread_mutex_t lock;       /* protects the four fields above that change */
    pthread_cond_t not_full;    /* producers sleep here */
    pthread_cond_t not_empty;   /* consumers sleep here */
} bbuf_t;

static void put(bbuf_t *b, int value) {
    node_t *n = malloc(sizeof *n);   /* still private, so no lock needed */
    if (n == NULL) { perror("malloc"); exit(1); }
    n->value = value;
    n->next = NULL;

    pthread_mutex_lock(&b->lock);    /* lock before testing count */
    while (b->count == b->cap)       /* re-test after every wake */
        pthread_cond_wait(&b->not_full, &b->lock);

    if (b->tail) b->tail->next = n;  /* append at the tail */
    else         b->head = n;
    b->tail = n;
    b->count++;                      /* invariant restored */

    pthread_cond_signal(&b->not_empty);
    pthread_mutex_unlock(&b->lock);
}

static int get(bbuf_t *b) {
    pthread_mutex_lock(&b->lock);
    while (b->count == 0)
        pthread_cond_wait(&b->not_empty, &b->lock);

    node_t *n = b->head;             /* remove from the head */
    b->head = n->next;
    if (b->head == NULL) b->tail = NULL;
    b->count--;

    pthread_cond_signal(&b->not_full);
    pthread_mutex_unlock(&b->lock);

    int value = n->value;            /* unlinked, so private again */
    free(n);
    return value;
}

static bbuf_t box = {
    .cap = 4,
    .lock = PTHREAD_MUTEX_INITIALIZER,
    .not_full = PTHREAD_COND_INITIALIZER,
    .not_empty = PTHREAD_COND_INITIALIZER,
};

static void *producer(void *arg) {
    (void)arg;
    for (int i = 1; i <= 100000; i++) put(&box, i);
    return NULL;
}

static void *consumer(void *arg) {
    long *sum = arg;
    for (int i = 0; i < 100000; i++) *sum += get(&box);
    return NULL;
}

int main(void) {
    pthread_t p[2], c[2];
    long sum[2] = {0, 0};
    for (int i = 0; i < 2; i++) {
        pthread_create(&c[i], NULL, consumer, &sum[i]);
        pthread_create(&p[i], NULL, producer, NULL);
    }
    for (int i = 0; i < 2; i++) {
        pthread_join(p[i], NULL);
        pthread_join(c[i], NULL);
    }
    printf("total=%ld expected=10000100000 left=%d\n",
           sum[0] + sum[1], box.count);
    return 0;
}
```

Build and run it:

```bash
gcc -Wall -Wextra -pthread -O2 bb.c -o bb && ./bb
```

In my test (Linux, gcc 13.3, glibc 2.39, one CPU), five runs printed the expected total with `left=0`. A build using ThreadSanitizer, a tool that detects data races, reported none. When I changed only the consumer's `while` to `if`, 20 of 20 runs ended in a segmentation fault. Your failure rate may differ because scheduling differs. Passing runs do not prove correctness; the invariant argument is what supports it.

### Faded Example

#### A. Why one condition variable with `signal` can hang

Now producers and consumers share **one** condition variable, `changed`. Capacity is 1, both functions use `while`, and both use `signal`.

> [!question] Fill in (a) to (d) so the run fails
>
| # | What happens | `count` | Asleep on `changed` |
| --- | --- | --- | --- |
| 1 | C1 finds the buffer empty and waits | 0 | C1 |
| 2 | C2 finds it empty and waits | 0 | C1, C2 |
| 3 | P adds A and signals C1. P then tries to add B, finds it full, and waits | 1 | C2, P |
| 4 | C1 takes A and signals. Which thread wakes? **(a)** | 0 | **(b)** |
| 5 | C1 asks for another item and waits | 0 | **(c)** |
| 6 | The thread from (a) runs. What does it do? **(d)** | 0 | ? |

> [!check]- Answer & Why
>
> - **(a)** C2. The library is allowed to choose it.
> - **(b)** P only.
> - **(c)** P and C1.
> - **(d)** C2 tests `count == 0`, finds it true, and waits. Now P, C1 and C2 are all asleep.
>
> No thread is left to signal, so the program hangs permanently. The threads are **blocked**, not starved: none is runnable, and they use no CPU. You would expect `strace -f` to show them parked in futex wait calls.
>
> **Why it failed:** C1 freed a slot, which only a producer could use, but its signal reached a consumer. With two condition variables, a signal on `not_full` can reach only a producer.
>
> In my test of this design, 20 of 20 runs were still hung at a 10-second timeout. The same program with two condition variables finished 20 of 20 times.

**Misconception to remove: "One condition variable with `signal` is always enough."** The `while` loop prevented bad removals here, but it cannot wake a thread that stays asleep.

#### B. Let consumers exit cleanly

Consumers should take every remaining item and then stop. Add a field `int closed`, initially 0. Assume `bb_close` is called only after all producers have returned. (The name `close` is already used by POSIX.)

> [!question] Fill blanks (1) to (4)
>
> 
>
```c
/* returns 1 with an item, or 0 when closed and empty */
static int get(bbuf_t *b, int *out) {
    pthread_mutex_lock(&b->lock);
    while ( ___(1)___ )
        pthread_cond_wait(&b->not_empty, &b->lock);
    if ( ___(2)___ ) {
        ___(3)___ ;
        return 0;
    }
    /* remove the head, update count, signal not_full, unlock as before */
    /* store the value in *out, free the node */
    return 1;
}

static void bb_close(bbuf_t *b) {
    pthread_mutex_lock(&b->lock);
    b->closed = 1;
    ___(4)___ ;
    pthread_mutex_unlock(&b->lock);
}
```

> [!check]- Answer & Why
>
> 1. `b->count == 0 && !b->closed`. Sleep only if there is nothing to take *and* more may still arrive.
> 2. `b->count == 0`. After the loop, an empty buffer implies it is closed. If items remain, the consumer takes one even though `closed` is set.
> 3. `pthread_mutex_unlock(&b->lock)`. Returning while holding the mutex would block every other consumer.
> 4. `pthread_cond_broadcast(&b->not_empty)`. Closing changes the answer for **every** sleeping consumer. A single `signal` could leave the others asleep forever.

### Boundary Conditions & Failure Modes

| Situation | What can go wrong | What to do |
| --- | --- | --- |
| Sleepers on one condition variable need different things | `signal` wakes one that cannot proceed | Use separate condition variables, or `broadcast` |
| `broadcast` used where one wake is enough | Still correct with `while` loops, but wasteful | Prefer `signal` when any one sleeper can use the change |
| `count` or `closed` changed without the mutex | Data race, and the lost wakeup returns | Test and change predicate data under the same mutex |
| Threads sleeping on one condition variable pass different mutexes | Undefined behavior | Pair all concurrent waits with one mutex |
| You expect the longest sleeper to go next | Neither call promises FIFO order | Do not build correctness on wake order |

**The cost of broadcast:** with 1,000 sleeping consumers and one new item, all 1,000 may wake. One takes the item and 999 go back to sleep, adding context switches and mutex contention for nothing. This pile-up is often called a *thundering herd*.

**A lucky test is not a boundary.** With one producer and one consumer, the two-thread race from Step 1 cannot occur, but spurious wakeups are still allowed. Keep the `while`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Write it from a blank file  
> Close this unit first. A print server keeps job numbers in `int jobs[8]; int n;`, used as a stack (newest job served first). Many threads call `put(job)` and `get()`.
>
> Declare the synchronization variables, write both functions, state the invariant, and name the predicate that makes each function wait.

> [!check]- Answer & Why
>
> 
>
```c
#define CAP 8
static int jobs[CAP], n;
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t not_full = PTHREAD_COND_INITIALIZER;
static pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

static void put(int job) {
    pthread_mutex_lock(&m);
    while (n == CAP)
        pthread_cond_wait(&not_full, &m);
    jobs[n++] = job;
    pthread_cond_signal(&not_empty);
    pthread_mutex_unlock(&m);
}

static int get(void) {
    pthread_mutex_lock(&m);
    while (n == 0)
        pthread_cond_wait(&not_empty, &m);
    int job = jobs[--n];      /* copy out while still locked */
    pthread_cond_signal(&not_full);
    pthread_mutex_unlock(&m);
    return job;
}
```
>
> **Invariant:** when `m` is free, $0 \le n \le 8$ and `jobs[0]` through `jobs[n-1]` hold the pending jobs.
>
> **Wait predicates:** `put` waits while `n == CAP`, and `get` waits while `n == 0`.
>
> **Why copy before unlocking:** the array slot is still shared, and a producer can overwrite it once you unlock. This differs from the linked list, where the removed node became private.

> [!question] 2. Transfer: a limit measured in bytes  
> A message queue allows at most 100 bytes in total.
>
> - `put` runs `while (used + size > 100) wait(not_full);`, then adds the message and signals `not_empty`.
> - `get` removes the oldest message, subtracts its size from `used`, and calls `signal(not_full)`.
>
> The queue holds a 60-byte message (older) and a 40-byte one. Producer A sleeps wanting to add 70 bytes, and producer B sleeps wanting to add 20. A consumer takes one message, then does nothing for an hour.
>
> (a) Can B stay asleep although its message fits? (b) Why do the `while` loop and two condition variables not prevent this? (c) What is the fix, and its cost? (d) Must the `signal(not_empty)` change too, if any consumer accepts any message?

> [!check]- Answer & Why  
> **(a)** Yes. The consumer removes 60, leaving `used = 40`. The signal may wake A, but $40 + 70 = 110 > 100$, so A sleeps again. B was never woken, although $40 + 20 = 60$ fits. No further signal arrives during that hour.
>
> **(b)** `while` stops A from overfilling the queue, but cannot wake B. Both are producers on `not_full`, yet their predicates depend on different sizes, so they are not interchangeable.
>
> **(c)** Use `pthread_cond_broadcast(&not_full)`. Every waiting producer re-checks its own size: A sleeps and B proceeds. The cost is extra wakeups on every `get`.
>
> **(d)** No. One new message can be taken by any one consumer, so `signal` is enough.

### Retention Anchors

**Procedure:** lock → `while` (cannot proceed) wait → change the data → signal or broadcast → unlock.

**Invariant:** $0 \le \text{count} \le \text{cap}$, and `count` matches the stored items whenever the mutex is free.

**Decision triggers**

- One change helps one sleeper, and any sleeper will do: `signal`.
- Sleepers wait for different things: separate condition variables. If they differ by individual amounts, `broadcast`.
- A state change affects everyone, such as closing: `broadcast`.

**Error traps**

- `if` around `wait` treats a hint as a guarantee.
- A shared condition variable can deliver a signal to a thread that cannot use it.
- `broadcast` does not remove the need for `while`; it increases it.
