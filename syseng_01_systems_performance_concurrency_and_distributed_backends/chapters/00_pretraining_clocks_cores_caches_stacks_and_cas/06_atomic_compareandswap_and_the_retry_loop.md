## Atomic Compare-and-Swap and the Retry Loop

### Advance Organizer

**Goal.** Predict whether each compare-and-swap succeeds under a given interleaving, and write an increment based on it from a blank file.

**Refresher (ch00.it05).** `count++` is a read-modify-write (load, add, store), so two threads can load the same old value and one update gets lost.

**When this procedure applies.** All three of these should hold:

- Threads share **one** value, such as a counter, index or flag.
- The new value is computed from the old one.
- The computation is short and safe to repeat, with no I/O or other side effects.

> [!question] Entry Prediction  
> A request counter drops updates. A teammate "fixes" it by checking that nothing changed before writing:
>
> 
>
```c
long count = 5;                 // shared, ordinary (not atomic)

void naive_increment(void) {
    long old = count;           // line 1: read
    if (count == old) {         // line 2: "nobody changed it"
        count = old + 1;        // line 3: write
    }
}
```
>
> Threads A and B run in this order: A1, A2, B1, B2, A3, B3. What is the final `count`?

> [!check]- Answer & Why  
> **6, not 7.** Both threads pass the check before either one writes. The check was true when it ran and out of date by the time of the write.
>
> Checking and writing are separate steps, so another thread can act between them. The repair needs the check and the write to be **one indivisible step**.
>
> (In real C this code is a data race, which is *undefined behavior*: the language promises nothing about the result. The trace assumes the lines run as written.)

### Conceptual Why + Worked Example

#### The hardware step

**Atomic compare-and-swap (CAS)** is a processor operation that compares a memory location with a value you supply and, only if they match, writes a new value. *Atomic* means no other thread can act on that location between the comparison and the write. On x86-64, C compiles it to the `lock cmpxchg` instruction.

You give it three things:

- **target:** the shared location.
- **expected:** the value you believe is there.
- **desired:** the value you want to put there.

The comparison of the target with `expected` is the **expected-value check**. It asks, "Is the value I based my calculation on still the current value?"

This is what C11's version *means*:

```c
// Meaning only. The hardware does all of this as ONE step.
bool cas(long *target, long *expected, long desired) {
    if (*target == *expected) {
        *target = desired;
        return true;
    }
    *expected = *target;    // report what is really there
    return false;
}
```

Typing those lines into your program would **not** make them atomic. It would recreate the bug from the Entry Prediction. Use `atomic_compare_exchange_strong` from `<stdatomic.h>`.

| Current value | `expected` | `desired` | Returns | Value afterward | `expected` afterward |
| --- | --- | --- | --- | --- | --- |
| 5 | 5 | 6 | `true` | 6 | 5 (untouched) |
| 6 | 5 | 6 | `false` | 6 (untouched) | **6 (refreshed)** |

#### A failed CAS does not wait

A failed CAS **returns `false` immediately**. It does not block, queue or try again. Any retrying is code that you write.

| Another thread got there first | `pthread_mutex_lock` | CAS |
| --- | --- | --- |
| What the call does | Waits until it can take the lock | Returns `false` at once |
| Thread state while waiting | May go off-CPU | There is no waiting inside CAS |
| Who decides what happens next | The lock | Your code: retry, give up or do something else |

The **CAS retry loop** turns this one attempt into a reliable update: load, compute, try to install, and on failure recompute from the fresh value.

```mermaid
flowchart TD
    L["Load the current value into expected"] --> D["Compute desired from expected"]
    D --> C{"CAS: does current equal expected?"}
    C -- "yes" --> W["desired is stored, CAS returns true, leave loop"]
    C -- "no" --> F["expected gets the current value, CAS returns false"]
    F --> D
```

The arrow from failure goes back to **compute**, not just to CAS. A new `expected` needs a new `desired`.

#### Worked example: a complete program

Save this as `cas_inc.c`:

```c
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

#define THREADS 4
#define PER_THREAD 1000000L

static atomic_long counter = 0;                 // (1)

static long increment(atomic_long *c) {
    long expected = atomic_load(c);             // (2)
    long desired;
    do {
        desired = expected + 1;                 // (3)
    } while (!atomic_compare_exchange_strong(   // (4)
                 c, &expected, desired));
    return desired;                             // (5)
}

static void *worker(void *arg) {
    (void)arg;
    for (long i = 0; i < PER_THREAD; i++)
        increment(&counter);
    return NULL;
}

int main(void) {
    pthread_t t[THREADS];
    for (int i = 0; i < THREADS; i++)
        if (pthread_create(&t[i], NULL, worker, NULL) != 0)
            return 1;
    for (int i = 0; i < THREADS; i++)
        pthread_join(t[i], NULL);
    printf("%ld (expected %ld)\n",
           atomic_load(&counter), THREADS * PER_THREAD);
    return 0;
}
```

```bash
gcc -std=c11 -O2 -Wall -Wextra -pthread cas_inc.c -o cas_inc && ./cas_inc
```

It should print `4000000 (expected 4000000)`.

| Step | Why it is there |
| --- | --- |
| (1) `atomic_long` | Makes accesses to the counter atomic, so they are not data races. |
| (2) `atomic_load` | Takes a snapshot to calculate from. It may be out of date a moment later, which is acceptable because (4) checks it. |
| (3) compute inside the loop | Every attempt must be based on the latest `expected`. |
| (4) pass `&expected` | CAS needs the address so it can refresh your snapshot on failure. The `!` means "repeat while it fails." |
| (5) `return desired` | This is the exact value *your* successful CAS installed. |

#### Trace one interleaving

The counter starts at 5.

| Step | Thread and action | Result | `counter` | A's `expected` | B's `expected` |
| --- | --- | --- | --- | --- | --- |
| 1 | A loads |  | 5 | 5 |  |
| 2 | B loads |  | 5 | 5 | 5 |
| 3 | B: CAS(5 → 6) | **success** | 6 | 5 | 5 |
| 4 | A: CAS(5 → 6) | **failure** | 6 | **6** | 5 |
| 5 | A recomputes `desired = 7` |  | 6 | 6 | 5 |
| 6 | A: CAS(6 → 7) | **success** | 7 | 6 | 5 |

To predict any CAS, ignore who "started first." Ask only whether the value **at this instant** equals this thread's `expected`.

#### Success is not a lock

A successful CAS protects **only its own comparison and write**. The very next line runs with no protection.

```c
increment(&counter);                  // you installed 6
long my_id = atomic_load(&counter);   // BUG: may already be 7 or more
```

If two threads use this to assign request IDs, both can read 7 and hand out the same ID. The correct version keeps the result of the successful attempt:

```c
long my_id = increment(&counter);     // the value YOU installed
```

### Faded Example

A server may have at most 100 requests in progress. Each new request must either claim a place or be refused. Fill the four blanks.

> [!question] Complete `try_admit`
>
> 
>
```c
#include <stdatomic.h>
#include <stdbool.h>

#define LIMIT 100
static atomic_int in_flight = 0;

bool try_admit(void) {
    int expected = ____(1)____;
    do {
        if (____(2)____)
            return false;
    } while (!atomic_compare_exchange_strong(
                 &in_flight, ____(3)____, ____(4)____));
    return true;
}
```
>
> Then predict: `in_flight` is 99. A and B both load 99 and both pass the check. A's CAS runs first. What does B return?

> [!check]- Answer & Why
>
> 1. `atomic_load(&in_flight)`: the snapshot.
> 2. `expected >= LIMIT`: refuse when no place remains.
> 3. `&expected`: lets a failure refresh the snapshot.
> 4. `expected + 1`: the new value, derived from that snapshot.
>
> **B returns `false`.** A installs 100. B's CAS(99 → 100) fails and sets B's `expected` to 100. The loop body runs again, and `100 >= LIMIT` refuses B.
>
> The limit check must be **inside** the loop. A check made only once before the loop would let B retry with 100 and install 101.
>
> When an admitted request finishes, it gives its place back with `atomic_fetch_sub(&in_flight, 1)`, C11's built-in atomic subtraction.

### Boundary Conditions & Failure Modes

#### Where CAS alone is not enough

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Two related values, such as `balance` and `entry_count` | Each CAS covers one location. Another thread can see one updated and not the other. | Protect both with one mutex. |
| Slow work, I/O or side effects inside the loop | A failed attempt repeats the work, such as sending a message twice. | Keep the loop to pure calculation, or use a mutex. |
| Plain add or subtract | A hand-written loop is extra code. | Use `atomic_fetch_add` or `atomic_fetch_sub`. They return the **old** value. |
| Value goes 5 → 6 → 5 between load and CAS | CAS succeeds because it compares values, not history. | Harmless for a counter. Dangerous if the value is a pointer to memory that was freed and reused. |

#### Traps in the code

- **`counter = counter + 1` on an atomic.** This is an atomic load followed by a separate atomic store, so updates can still be lost. `counter++` on a C11 atomic *is* one atomic update.
- **Other APIs may not refresh `expected`.** C11 does. Java's `compareAndSet`, Go's `CompareAndSwap` and GCC's `__sync_bool_compare_and_swap` only report success or failure, so you must reload inside the loop. Otherwise the loop can spin forever.
- **The `weak` variant.** `atomic_compare_exchange_weak` may occasionally fail even though the values match. A retry loop absorbs this. For a single attempt with no loop, use `strong`.

#### What happens with many threads

A thread has no fixed limit on retries, because others can keep winning. Each failed attempt uses CPU time.

All the threads also need the same cache line, which must move between cores as they take turns writing. Under heavy *contention* (many threads wanting the same data at once), adding threads can leave throughput flat or reduce it. CAS makes this update correct, but it does not make shared data free.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before starting.

> [!question] A. Write it from a blank file  
> Four threads each call `next_worker()` 100,000 times. The function hands out worker slots 0 to 7 in rotation: it returns the current slot and advances a shared cursor, wrapping from 7 to 0. Use a CAS retry loop. Count how often each slot is returned and print the counts.

> [!check]- Answer & Why
>
> 
>
```c
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

#define THREADS 4
#define CALLS 100000
#define WORKERS 8

static atomic_int cursor = 0;
static atomic_long hits[WORKERS];   // static, so starts at zero

static int next_worker(void) {
    int expected = atomic_load(&cursor);
    int desired;
    do {
        desired = (expected + 1) % WORKERS;
    } while (!atomic_compare_exchange_strong(
                 &cursor, &expected, desired));
    return expected;                // the slot this call claimed
}

static void *run(void *arg) {
    (void)arg;
    for (int i = 0; i < CALLS; i++)
        atomic_fetch_add(&hits[next_worker()], 1);
    return NULL;
}

int main(void) {
    pthread_t t[THREADS];
    for (int i = 0; i < THREADS; i++)
        if (pthread_create(&t[i], NULL, run, NULL) != 0)
            return 1;
    for (int i = 0; i < THREADS; i++)
        pthread_join(t[i], NULL);
    for (int i = 0; i < WORKERS; i++)
        printf("slot %d: %ld\n", i, atomic_load(&hits[i]));
    return 0;
}
```
>
> Every slot should show **50000**. The successful CAS operations form one rotation of 400,000 steps, and 400,000 / 8 = 50,000.
>
> Returning `expected` is correct because success leaves it unchanged: it is the value you replaced. Reading `cursor` again after the loop could return another thread's slot.

> [!question] B. Predict each CAS  
> `counter` is 10. Threads T1, T2 and T3 all load it and compute 11. A thread that fails recomputes before its next attempt. CAS attempts then happen in this order: **T2, T1, T3, T3, T1, T1**. Give each result and the final value.

> [!check]- Answer & Why
>
| Attempt | CAS | Result | `counter` afterward |
| --- | --- | --- | --- |
| T2 | 10 → 11 | success | 11 |
| T1 | 10 → 11 | failure, `expected` becomes 11 | 11 |
| T3 | 10 → 11 | failure, `expected` becomes 11 | 11 |
| T3 | 11 → 12 | success | 12 |
| T1 | 11 → 12 | failure, `expected` becomes 12 | 12 |
| T1 | 12 → 13 | success | 13 |
>
> The final value is **13**: three increments, none lost. T1 failed twice and never blocked. Each failure happened because another thread had changed the counter.

> [!question] C. Transfer: review this patch
>
> 
>
```c
long expected = atomic_load(&counter);
long desired = expected + 1;
while (!atomic_compare_exchange_strong(&counter, &expected, desired)) {
}
```
>
> `counter` is 0. A and B both run the first two lines, then B attempts its CAS, then A runs its loop. What is the final value?

> [!check]- Answer & Why  
> **1. One increment is lost.**
>
> B's CAS(0 → 1) succeeds. A's CAS(0 → 1) fails and refreshes A's `expected` to 1. A's `desired` is **still 1**, so its retry is CAS(1 → 1). That succeeds and changes nothing.
>
> The CAS did exactly what it was told. The bug is that `desired` came from an old snapshot. Move the calculation inside the loop.

### Retention Anchors

**Decision triggers**

| You see | Reach for |
| --- | --- |
| Add or subtract on one shared number | `atomic_fetch_add` / `atomic_fetch_sub` |
| A conditional or custom update on one value | CAS retry loop |
| Several values that must change together | Mutex |

**Invariants**

- CAS succeeds only if the current value equals `expected` at that instant.
- Success stores `desired`. Failure stores nothing in the target, and C11 refreshes `expected`.
- Every `desired` is computed from the `expected` it will be checked against.
- The loop is: **load → compute → CAS → on failure, compute again**.

**Error traps**

- "A failed CAS waits its turn." It returns `false` immediately.
- "I won the CAS, so the next lines are safe." Only that one comparison and write were protected.
- "The loop retries, so it must be right." A `desired` computed outside the loop can lose updates.
