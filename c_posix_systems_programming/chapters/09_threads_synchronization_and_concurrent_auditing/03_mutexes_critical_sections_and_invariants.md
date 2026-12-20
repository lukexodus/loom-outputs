## Mutexes, Critical Sections, and Invariants

### Advance Organizer

**Where you are.** In the last unit you saw that `counter++` is really three machine steps: load the value into a register, add 1, store it back. When two threads interleave those steps, one update is lost. Because that is a data race, the C standard also calls the program's behavior undefined (UB).

**The problem this unit solves.** Knowing the bug is not a fix. You need a way to say "only one thread may be inside this stretch of code at a time". The tool is the **mutex** (short for *mutual exclusion*). It is a lock object from `<pthread.h>`.

**What you will be able to do by the end:**

- Use `pthread_mutex_lock` and `pthread_mutex_unlock` to make a **critical section**, meaning the code that touches shared data while the lock is held.
- State the **invariant** a lock protects. An invariant is a sentence about a data structure that must be true whenever no thread is in the middle of changing it.
- Choose the **lock scope**, which is how much code sits between lock and unlock. This is also called granularity (how coarse or fine the locking is).
- Write a thread-safe stack from a blank file that releases its lock on every path.

**Spiral links.** The shared list reuses the linked list from ch05.it05. The "lost node" bug is a leak, so ch04.it04's ownership and cleanup rules apply. The data race is the one from ch09.it02.

> [!question] Entry Prediction  
> A shared list currently reads `head -> A`. Two threads run at the same moment. Thread 1 pushes node `X`, and Thread 2 pushes node `Y`. Each thread runs these two lines, with no lock:
>
> 
>
```c
n->next = l->head;   /* line 1 */
l->head = n;         /* line 2 */
```
>
> Can the finished list be missing `X` or `Y`? If so, write the exact order of the four steps that does it, and say what happens to the missing node's memory.

> [!check]- Answer & Why  
> Yes. One bad order is:
>
> 1. T1 line 1: `X->next = A`
> 2. T2 line 1: `Y->next = A`
> 3. T1 line 2: `head = X`
> 4. T2 line 2: `head = Y`
>
> The final list is `head -> Y -> A`. `X` points at `A`, but nothing points at `X`, so it is unreachable. Nobody can `free` it, so it is leaked.
>
> The cause is the same shape as `counter++`. Both threads read the old `head`, then each writes a new one based on that stale read. The second write silently discards the first. Two statements that must act as one unit were allowed to interleave.

### Concrete-to-Abstract Model

#### Concrete: protect the counter

Type this into `counter.c`. It is the smallest useful mutex program.

```c
#include <pthread.h>
#include <stdio.h>

#define N_THREADS 4
#define N_ITERS   1000000

static long counter = 0;
static pthread_mutex_t counter_lock = PTHREAD_MUTEX_INITIALIZER;

static void *worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < N_ITERS; i++) {
        pthread_mutex_lock(&counter_lock);
        counter++;                          /* critical section: one statement */
        pthread_mutex_unlock(&counter_lock);
    }
    return NULL;
}

int main(void)
{
    pthread_t tid[N_THREADS];

    for (int i = 0; i < N_THREADS; i++) {
        if (pthread_create(&tid[i], NULL, worker, NULL) != 0) {
            fprintf(stderr, "pthread_create failed\n");
            return 1;
        }
    }
    for (int i = 0; i < N_THREADS; i++)
        pthread_join(tid[i], NULL);

    printf("counter = %ld (expected %ld)\n", counter, (long)N_THREADS * N_ITERS);
    return 0;
}
```

Build and run it: `gcc -Wall -Wextra -pthread -O0 counter.c -o counter && ./counter`. The `-pthread` flag is required: it tells the compiler and linker to use the threads library. Run it several times. It should print exactly `counter = 4000000 (expected 4000000)` every time.

**What the new pieces mean:**

- `pthread_mutex_t` is a lock object. Its state is either *unlocked* or *locked by one thread*.
- `PTHREAD_MUTEX_INITIALIZER` sets up a mutex that has static storage duration. Use it for a global or `static` mutex.
- `pthread_mutex_lock(&m)` does one of two things. If `m` is unlocked, the caller takes it and continues. If another thread holds it, the caller **blocks**, meaning the operating system puts it to sleep, until the holder unlocks.
- `pthread_mutex_unlock(&m)` releases it and wakes one waiter.
- These calls return `0` on success. They return an error number directly and do not set `errno`. For a correctly initialized default mutex, a failure means a programming bug. The listings in this unit leave their results unchecked to keep the lock structure visible, but they do check `pthread_create` and `malloc`.

#### Representational: what the lock does over time

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant M as counter_lock
    participant T2 as Thread 2
    T1->>M: lock
    Note over M: LOCKED by T1
    T2->>M: lock
    Note over T2: blocked, asleep
    Note over T1: load, add, store counter
    T1->>M: unlock
    Note over M: UNLOCKED, T2 wakes
    M-->>T2: lock granted
    Note over M: LOCKED by T2
    Note over T2: load, add, store counter
    T2->>M: unlock
```

Reading the diagram: T2's three machine steps can never fall *between* T1's three steps. They can only run entirely before or entirely after.

One more guarantee matters. When T1 unlocks and T2 later locks the same mutex, T2 is guaranteed to see every write T1 made while it held the lock. The mutex serializes access and also makes the data visible to the next thread. That is why "a data race is UB" goes away when every access is locked.

#### Abstract: the invariant rule

| Term | Meaning | In the counter |
| --- | --- | --- |
| Critical section | Code between a lock and its matching unlock | `counter++` |
| Invariant | A fact about the data that holds whenever no thread is mid-update | No thread is holding an out-of-date copy of `counter` that it will write back over a newer value |
| Lock discipline | Rule: *every* access to the protected data takes the lock | Every `counter` access sits between lock and unlock |

**The rule.** The invariant is true when a thread acquires the lock. The holder may break it temporarily inside the critical section. The holder must restore it before releasing the lock. Nobody else can look while it is broken, so everybody who acquires the lock finds it true.

The counter is the weakest example, because its invariant is almost trivial. The linked list below shows the idea with a richer invariant.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a shared linked-list push

Start with the data. Bundle the lock *with* the data it guards, in one struct:

```c
struct node {
    int          value;
    struct node *next;
};

struct list {
    pthread_mutex_t lock;     /* guards head AND count, nothing else */
    struct node    *head;
    long            count;
};
```

**The invariant `I`:** *`count` equals the number of nodes reachable from `head`, and the chain ends in `NULL`.*

Now the push. Each comment says whether `I` holds at that point:

```c
static int list_push(struct list *l, int value)
{
    struct node *n = malloc(sizeof *n);
    if (n == NULL)
        return -1;
    n->value = value;                 /* n is private: no other thread can see it yet */

    pthread_mutex_lock(&l->lock);
    n->next = l->head;                /* (1) I still TRUE: n is not reachable yet       */
    l->head = n;                      /* (2) I FALSE: n reachable, count one too small  */
    l->count++;                       /* (3) I TRUE again                               */
    pthread_mutex_unlock(&l->lock);
    return 0;
}
```

**Step-by-step causal reasoning:**

1. `malloc` and filling in `value` happen *before* the lock. The new node is private to this thread. No other thread has a pointer to it, so it cannot be raced on. Putting this work outside the lock keeps the critical section short.
2. Step (1) reads `head` but changes only the private node, so `I` is still true.
3. Step (2) publishes `n` by making it reachable. `count` has not caught up, so `I` is **false** for exactly one statement.
4. Step (3) restores `I`.
5. The unlock happens after `I` is true again. A waiting thread wakes up to a list in a good state.

| After step | `head` chain | `count` | `I` holds? |
| --- | --- | --- | --- |
| lock acquired | `A` | 1 | yes |
| (1) `n->next = head` | `A` (n not reachable) | 1 | yes |
| (2) `head = n` | `n -> A` | 1 | **no** |
| (3) `count++` | `n -> A` | 2 | yes |
| unlock | `n -> A` | 2 | yes |

**The experiment that proves the lock matters.** Put the push in a program with 4 threads, each pushing 25,000 nodes. In `main`, declare `struct list l = { .lock = PTHREAD_MUTEX_INITIALIZER };`, join the threads, then walk the list to count reachable nodes and `free` every node. With the lock, every run prints `expected 100000, count 100000, reachable 100000`.

Now delete the two `pthread_mutex_` lines, rebuild, and run it five times. My runs printed lines like `count 93760, reachable 90021`. The numbers differ from run to run, and neither matches 100000. Both `head` and `count` suffered lost updates, so the invariant is broken permanently. Build the unlocked version with `-g -fsanitize=address` as well. The lost nodes are unreachable, so ASan's leak check reports them (for example, `35648 byte(s) leaked in 2228 allocation(s)`).

> [!question] Faded Step: find the critical section  
> A fixed-size log is shared by many threads:
>
> 
>
```c
#define LOG_CAP 8

struct log {
    pthread_mutex_t lock;
    int n;                    /* number of valid entries */
    int items[LOG_CAP];
};
```
>
> The invariant is `0 <= n <= LOG_CAP`, and `items[0]` through `items[n-1]` hold real entries. Fill in `A` and `B`. Explain why the capacity check needs to be inside the critical section, and what could go wrong if only `items[lg->n] = value; lg->n++;` were locked.
>
> 
>
```c
int log_append(struct log *lg, int value)
{
    int rc = 0;
    /* A */
    if (lg->n >= LOG_CAP) {
        rc = -1;               /* full */
        goto out;
    }
    lg->items[lg->n] = value;
    lg->n++;
out:
    /* B */
    return rc;
}
```

> [!check]- Answer & Why  
> `A` is `pthread_mutex_lock(&lg->lock);` and `B` is `pthread_mutex_unlock(&lg->lock);`.
>
> The critical section is the whole *check-then-act* sequence: test `n`, write the entry, increment `n`. Suppose the check were outside the lock and `n == 7`. Two threads could both pass the test. The first writes `items[7]` and bumps `n` to 8. The second writes `items[8]`, which is **out of bounds**. That is a buffer overflow, and `n` becomes 9, which breaks the invariant for good. A decision based on a value is only valid while that value cannot change, so the lock must cover the decision as well as the update.
>
> The `goto out` is the single-exit cleanup pattern from ch04.it04. The "full" path jumps to the label, where `B` runs. A bare `return -1;` inside the lock would leave the mutex locked forever, and every later `log_append` would block. **Rule: no `return` between a lock and its unlock.**

#### Misconception repair

**Misconception 1: "A mutex protects variables automatically."**  
A mutex knows nothing about `counter` or `head`. It is just a lock that threads agree to take. The protection comes from the agreement. Prove it with a thread that does not follow the agreement:

```c
static void *careless(void *arg)
{
    (void)arg;
    for (int i = 0; i < N_ITERS; i++)
        counter++;                      /* never asks for the lock */
    return NULL;
}
```

Run one `polite` thread (the locked `worker` from above) beside one `careless` thread, 1,000,000 iterations each, built with `-O0`. My runs printed values like `1970844 (expected 2000000)`. The polite thread's lock did nothing, because the careless thread never asked for it. The result varies and the program has UB. The habit that prevents this is to put the mutex in the same struct as the data it guards, and to touch the data only through functions that lock.

**Misconception 2: "Locking only the writers is enough."**  
A reader that skips the lock is the careless thread again. Here is how it goes wrong with the list. Suppose the reader reads `count` and then walks the chain while a writer is between steps (2) and (3):

| Time | Writer (holds lock) | Reader (no lock) |
| --- | --- | --- |
| t1 | `head = n` (step 2) |  |
| t2 |  | reads `count` = 1 |
| t3 |  | walks chain: finds 2 nodes |
| t4 | `count++` (step 3) |  |

The reader observed the invariant while it was false. Even a plain read of a variable that another thread writes is a data race, which is UB. Readers must take the same lock.

#### Lock scope and granularity

Granularity means how much work you put inside one critical section. There are two ways to get it wrong.

- **Too small.** Locking each statement of `list_push` separately would let a thread be interrupted while `I` is false. The critical section must cover the whole span from "invariant true" to "invariant true again", including any check that decides what to do.
- **Too large.** A lock held during slow work makes every other thread wait for it.

Measure the second case. `usleep(1000)` pauses for 1 millisecond. It stands in for a slow `read` from disk or a network.

```c
static void *sleep_inside(void *arg)
{
    (void)arg;
    for (int i = 0; i < 100; i++) {
        pthread_mutex_lock(&total_lock);
        usleep(1000);                   /* lock held while waiting */
        total++;
        pthread_mutex_unlock(&total_lock);
    }
    return NULL;
}

static void *sleep_outside(void *arg)
{
    (void)arg;
    for (int i = 0; i < 100; i++) {
        usleep(1000);                   /* waiting with no lock held */
        pthread_mutex_lock(&total_lock);
        total++;
        pthread_mutex_unlock(&total_lock);
    }
    return NULL;
}
```

With 4 threads of each kind, timed using `clock_gettime(CLOCK_MONOTONIC, ...)`, my machine gave about 455 ms for `sleep_inside` and about 112 ms for `sleep_outside`. Both versions end with `total = 400`. Only the waiting differs. Inside the lock, the four sleeps happen one after another (4 × 100 × 1 ms). Outside, they overlap. Your exact numbers will differ, but the ratio of about 4 should hold on a machine with at least four cores.

**The scope rule:** take the lock as late as possible and release it as early as possible, but never before the invariant is restored. That is why `list_push` calls `malloc` first. Each `stack_pop` below frees its node after unlocking.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> In three or four sentences, explain why wrapping `counter++` in a lock gives the right total, and why one unlocked `counter++` elsewhere in the program breaks it again. Use the words *invariant* and *critical section*.

> [!check]- Answer & Why  
> Each thread that acquires the lock finds the invariant true: nobody is holding a stale copy of `counter` that will be written back. Inside the critical section the thread loads, adds and stores. Other threads are blocked until the unlock, so no other thread can load a value that this thread is about to overwrite. The previous holder restored the invariant before unlocking, so by induction every holder starts from a good state.
>
> The lock only excludes threads that ask for it. An unlocked `counter++` is not excluded, so it can load, add and store in the middle of someone else's critical section. That reproduces the lost update and is also a data race, which is UB.

> [!question] Exit Check 2: unaided production (the gate)  
> From a blank file, write a thread-safe stack of `int`s with these functions: `stack_init`, `stack_push`, `stack_pop(struct stack *s, int *out)`, `stack_size`, `stack_destroy`. Requirements:
>
> - One mutex, stored in the struct.
> - Write a comment above the struct naming the invariant that the lock protects.
> - `stack_pop` on an empty stack must return `-1`. It must not wait for anything to arrive.
> - Every path must release the lock: no `return` inside a critical section.
> - Allocate before locking and free after unlocking, so the critical sections are as short as possible.
> - Write a test `main` that pushes 40,000 values from 4 threads (each thread pushes 1 through 10,000), joins them, then pops with 4 more threads. The pops must total 40,000 values summing to 200,020,000. Run it under `-fsanitize=address,undefined` and under Valgrind with no reports.
>
> Close attention to what the test must *not* assume: it only checks the totals, not the order in which values come out.

> [!check]- Answer & Why  
> One correct solution (I compiled and ran this with ASan, UBSan and Valgrind, and all were clean):
>
> 
>
```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

struct snode {
    int           value;
    struct snode *next;
};

/* Invariant (protected by lock): size equals the number of nodes
   reachable from top, and the chain ends in NULL. */
struct stack {
    pthread_mutex_t lock;
    struct snode   *top;
    long            size;
};

void stack_init(struct stack *s)
{
    pthread_mutex_init(&s->lock, NULL);
    s->top  = NULL;
    s->size = 0;
}

int stack_push(struct stack *s, int value)
{
    struct snode *n = malloc(sizeof *n);   /* private, so outside the lock */
    if (n == NULL)
        return -1;
    n->value = value;

    pthread_mutex_lock(&s->lock);
    n->next = s->top;
    s->top  = n;
    s->size++;
    pthread_mutex_unlock(&s->lock);
    return 0;
}

int stack_pop(struct stack *s, int *out)
{
    struct snode *n = NULL;

    pthread_mutex_lock(&s->lock);
    if (s->top != NULL) {          /* check and unlink in ONE critical section */
        n = s->top;
        s->top = n->next;
        s->size--;
    }
    pthread_mutex_unlock(&s->lock);  /* single unlock: runs on both paths */

    if (n == NULL)
        return -1;                 /* empty */
    *out = n->value;               /* n is private now: unlinked, no other thread has it */
    free(n);
    return 0;
}

long stack_size(struct stack *s)
{
    pthread_mutex_lock(&s->lock);
    long size = s->size;           /* copy out, then unlock */
    pthread_mutex_unlock(&s->lock);
    return size;
}

void stack_destroy(struct stack *s)   /* precondition: all threads have been joined */
{
    struct snode *n = s->top;
    while (n != NULL) {
        struct snode *next = n->next;
        free(n);
        n = next;
    }
    s->top  = NULL;
    s->size = 0;
    pthread_mutex_destroy(&s->lock);
}

#define N_THREADS 4
#define N_ITEMS   10000

struct result {
    struct stack *s;
    long          popped;
    long long     sum;
};

static void *pusher(void *arg)
{
    struct stack *s = arg;
    for (int i = 1; i <= N_ITEMS; i++)
        stack_push(s, i);
    return NULL;
}

static void *popper(void *arg)
{
    struct result *r = arg;
    int v;
    while (stack_pop(r->s, &v) == 0) {
        r->popped++;
        r->sum += v;
    }
    return NULL;
}

int main(void)
{
    struct stack s;
    pthread_t tid[N_THREADS];
    struct result res[N_THREADS] = {0};

    stack_init(&s);
    for (int i = 0; i < N_THREADS; i++)
        pthread_create(&tid[i], NULL, pusher, &s);
    for (int i = 0; i < N_THREADS; i++)
        pthread_join(tid[i], NULL);
    printf("after pushes: size = %ld (expected %d)\n",
           stack_size(&s), N_THREADS * N_ITEMS);

    for (int i = 0; i < N_THREADS; i++) {
        res[i].s = &s;
        pthread_create(&tid[i], NULL, popper, &res[i]);
    }
    long popped = 0;
    long long sum = 0;
    for (int i = 0; i < N_THREADS; i++) {
        pthread_join(tid[i], NULL);
        popped += res[i].popped;
        sum += res[i].sum;
    }
    printf("popped = %ld, sum = %lld (expected %lld), size = %ld\n",
           popped, sum,
           (long long)N_THREADS * N_ITEMS * (N_ITEMS + 1) / 2, stack_size(&s));

    stack_destroy(&s);
    return 0;
}
```
>
> **Why each choice is right:**
>
> - **The invariant** (`size` equals the reachable node count) is broken between `s->top = n` and `s->size++`, and restored before the unlock, exactly as in the list push.
> - **The check `s->top != NULL` is inside the lock.** Outside, two poppers could both see a non-empty stack with one node, and both pop it. That is a double free, which is UB.
> - **Every path unlocks.** There is no `return` between lock and unlock. The empty case simply skips the `if` body and falls through to the one unlock. The `-1` return happens after the lock is released.
> - **`free` happens after the unlock.** Once the node is unlinked, only this thread holds a pointer to it, so freeing it does not need the lock. Shorter critical sections mean less waiting.
> - **`stack_pop` copies the value out** into `*out` instead of handing back a pointer to the node. A pointer into protected memory could be freed by another thread the moment you unlock, which would be a use-after-free.
> - **`stack_destroy` has a precondition.** Destroying a mutex that is locked or still in use is UB, so call it only after joining every thread that touched the stack.
> - **Thread arguments** point at `main`'s locals. That is safe because `main` joins every thread before those locals go out of scope, so they outlive all threads.
> - **The popper results** go into a separate `struct result` per thread. Each thread writes only its own slot, and the totals are added after the joins, so no further lock is needed.
>
> Common mistakes: an early `return -1;` inside `stack_pop`'s critical section (leaves the lock held forever); reading `size` in `stack_size` without the lock; dereferencing `n->value` after the node has been freed.

> [!question] Exit Check 3: transfer to a new structure  
> A struct holds two statistics for a stream of readings:
>
> 
>
```c
struct stats {
    pthread_mutex_t lock;
    long count;        /* how many readings so far */
    long total;        /* sum of all readings so far */
};
```
>
> Write the invariant that ties the fields together. Then say which lines of `stats_add(struct stats *st, long reading)` and of `stats_average(struct stats *st)`, which computes `total / count`, must be in a critical section. What is wrong with locking inside `stats_add` but reading both fields outside any lock in `stats_average`?

> [!check]- Answer & Why  
> The invariant is that `total` is the sum of exactly `count` readings, so the two fields are consistent with each other.
>
> In `stats_add`, both `st->count++` and `st->total += reading` belong in one critical section, because the invariant is false between them. In `stats_average`, the reads of `st->total` and `st->count` must be inside one critical section too. Copy both into local variables while locked, unlock, then divide. The division uses only locals, so it needs no lock.
>
> The reader must take the lock too, for two reasons. A reader that reads the two fields outside the lock can see one updated and the other not, giving a wrong average, and the reads are a data race (UB). Also, if `count` is `0` you must check that case and avoid dividing by zero. Check it on the local copy, after unlocking.
>
> This is the same structure as the list: one lock per structure, covering every field that appears in the invariant, and held by readers as well as writers.

### Retention Anchors

**Core primitives**

- `pthread_mutex_lock` / `pthread_mutex_unlock` bracket a **critical section**. A thread that finds the mutex held sleeps until the holder unlocks.
- Bundle the mutex with the data it guards. The data is touched only through functions that lock.
- An **invariant** is true when you acquire the lock and must be true again before you release it. Inside, it may be false.
- Take the lock as late as possible and release it as early as possible, but never before the invariant is restored.

**Causal edges**

- The lock excludes other threads only if they also ask for it → a single unlocked access breaks the protection (the careless thread).
- The invariant is restored before each unlock → every later holder finds it true.
- A check followed by an action (`n >= LOG_CAP`, then write) must sit in one critical section → otherwise the check can go stale before the action runs.
- A `return` between lock and unlock → a lock that is never released → every other thread blocks forever.
- Unlock and lock create an ordering → writes made by one holder are visible to the next.

**Boundary conditions**

- A lock protects data **only if every access takes it**. That includes reads, and it includes code written later by someone else.
- Holding a lock across blocking work (a slow read, a sleep) serializes the other threads. In the experiment it was about 4 times slower.
- A critical section that is too small leaves the invariant broken in view of other threads. Cover the whole span from true to true.
- Do not return a pointer into protected memory. Copy the data out while holding the lock.
- Destroy a mutex only when no thread can still be using it, for example after joining every thread.
- This unit uses one mutex per structure. A thread that finds nothing to pop must simply return an error, because it cannot yet wait for a change. Waiting properly is the subject of the next unit, ch09.it04 (condition variables and the bounded queue).
