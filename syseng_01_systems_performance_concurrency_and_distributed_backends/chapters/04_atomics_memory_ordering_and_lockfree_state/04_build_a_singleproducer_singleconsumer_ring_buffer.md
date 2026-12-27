## Build a Single-Producer Single-Consumer Ring Buffer

### Advance Organizer

**The situation.** A backend has one thread reading requests from the network and one thread writing log records. The first hands work to the second through a queue protected by a mutex. You have already moved slow work outside the lock, yet off-CPU profiling still shows both threads waiting on it (illustrative folded stacks, weighted by milliseconds waited):

```text
net_reader;handoff_push;pthread_mutex_lock 140
log_writer;handoff_pop;pthread_mutex_lock  125
```

**The goal.** From a blank file, build a queue that passes items between these two threads with no mutex.

The terms you need:

| Term | Meaning |
| --- | --- |
| Producer / consumer | The thread that puts items in / the thread that takes them out |
| SPSC | Single producer, single consumer: exactly one of each |
| Ring buffer | A fixed array reused in a circle |
| Slot | One element of that array |
| `tail` | Index of the slot the producer writes **next** |
| `head` | Index of the slot the consumer reads **next** |

**Prerequisite refresher (ch04.it03):** when an acquire load reads the value written by a release store, everything the writer did before the store happens-before everything the reader does after the load.

**When this applies:** one fixed producer thread, one fixed consumer thread, in the same process, with a fixed maximum number of waiting items.

> [!question] Entry Prediction  
> A ring has 4 slots, with `head = tail = 0`. "Empty" means `head == tail`. A naive push writes `buf[tail]` and then sets `tail = (tail + 1) % 4`, with no other check. The producer pushes 4 items and the consumer takes none. What does the consumer see?

> [!check]- Answer & Why  
> It sees an **empty** queue. After four pushes, `tail` has gone 1, 2, 3, 0, so `head == tail` again. All four items are in memory but invisible, and a fifth push would overwrite the first. The two indices alone cannot tell "nothing written" from "everything written". You must add a rule.

### Conceptual Why + Worked Example

#### Step 1: Move the indices in a circle

The `%` operator ("modulo") gives the remainder after division. Advancing an index by one slot in an array of $N$ slots is:

$$
\text{next}(i) = (i + 1) \bmod N
$$

With $N = 4$, the index goes 0, 1, 2, 3, 0, 1, and so on. Returning from the last slot to slot 0 is called **wrap-around**. This is **circular index arithmetic**.

Because of wrap-around, `tail` can be numerically smaller than `head`. The number of occupied slots is still:

$$
\text{used} = (\text{tail} - \text{head} + N) \bmod N
$$

Adding $N$ keeps the value from going below zero before the remainder is taken.

#### Step 2: Decide what "full" means

The rule used here is to **always leave one slot empty**. This is the **full vs empty convention**:

| State | Test |
| --- | --- |
| Empty | `head == tail` |
| Full | `(tail + 1) % N == head` |

An array of $N$ slots therefore holds at most $N - 1$ items. You give up one slot so that the two states never look the same.

The picture below shows $N = 8$ with `head = 6` and `tail = 2`. The occupied arc runs through slots 6, 7, 0 and 1, crossing the wrap point. Slots 2, 3 and 4 can still be filled. Slot 5, just behind `head`, must stay empty. The reserved slot is not a fixed place: it moves as `head` moves.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Eight-slot ring numbered clockwise. Slots 6, 7, 0 and 1 are occupied. Head points to slot 6 and tail to slot 2. Slots 2, 3 and 4 are free, and slot 5 is reserved empty.](Attachments/ch04_it04_v1.jpg)
*head = 6, tail = 2: four items wrap past slot 7, and one slot behind head is never filled.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

#### Worked simulation through wrap-around

Here $N = 4$, so at most 3 items fit. A dash means the slot is free (old bytes may still be there).

| Step | Operation | `head` | `tail` | Slots 0–3 | Used | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | start | 0 | 0 | – – – – | 0 | empty: `head == tail` |
| 1 | push A | 0 | 1 | A – – – | 1 | write slot 0, advance |
| 2 | push B | 0 | 2 | A B – – | 2 |  |
| 3 | push C | 0 | 3 | A B C – | 3 | now full |
| 4 | push D | 0 | 3 | A B C – | 3 | **rejected**: (3+1)%4 = 0 = `head` |
| 5 | pop → A | 1 | 3 | – B C – | 2 | read slot 0, advance |
| 6 | pop → B | 2 | 3 | – – C – | 1 |  |
| 7 | push D | 2 | 0 | – – C D | 2 | `tail` wraps to 0 |
| 8 | push E | 2 | 1 | E – C D | 3 | full: (1+1)%4 = 2 = `head` |

#### Step 3: Give each index exactly one writer

| Variable | Written by | Read by |
| --- | --- | --- |
| `tail` | producer only | both |
| `head` | consumer only | both |
| `buf[i]` | producer, while the slot is free | consumer, while the slot is occupied |

This rule is called **single-owner indices**. No two threads ever update the same index, so no update can be lost and no mutex or compare-and-swap is needed.

A shared `count` field would break the rule. Both threads would modify it: a plain `count++` would be a data race, and an atomic fetch-add would make both threads write one more shared cache line on every operation.

#### Step 4: Order two handoffs, one in each direction

A slot changes hands twice. The producer gives a **filled** slot to the consumer through `tail`. The consumer gives an **emptied** slot back through `head`. Each direction needs its own release/acquire pair.

```mermaid
sequenceDiagram
    participant P as Producer
    participant M as Shared memory
    participant C as Consumer
    P->>M: write buf[t]
    P->>M: release store to tail
    M-->>C: acquire load sees new tail
    C->>M: read buf[t]
    C->>M: release store to head
    M-->>P: acquire load sees new head
    P->>M: after wrapping, overwrite buf[t]
```

The first pair ensures the consumer sees the item. The second ensures the consumer has finished reading before the producer overwrites it.

A thread loading **its own** index can use `memory_order_relaxed`, which means the load is atomic but promises no ordering with other memory. That is enough because nobody else writes that index.

#### Step 5: The complete program

```c
#include <assert.h>
#include <pthread.h>
#include <sched.h>
#include <stdatomic.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>

#define N 8                /* 8 slots, at most 7 items */
#define ITEMS 1000000

typedef struct {
    int buf[N];
    _Alignas(64) _Atomic size_t head;   /* consumer writes */
    _Alignas(64) _Atomic size_t tail;   /* producer writes */
} spsc_t;

static spsc_t q;           /* static storage: starts zeroed, so empty */

bool spsc_push(spsc_t *r, int v) {
    /* my own index: no ordering needed */
    size_t t = atomic_load_explicit(&r->tail, memory_order_relaxed);
    size_t next = (t + 1) % N;
    /* acquire: the consumer is done with any slot it has given back */
    if (next == atomic_load_explicit(&r->head, memory_order_acquire))
        return false;                          /* full */
    r->buf[t] = v;                             /* 1. fill the slot */
    atomic_store_explicit(&r->tail, next,      /* 2. then publish it */
                          memory_order_release);
    return true;
}

bool spsc_pop(spsc_t *r, int *out) {
    size_t h = atomic_load_explicit(&r->head, memory_order_relaxed);
    /* acquire: makes the producer's slot write visible */
    if (h == atomic_load_explicit(&r->tail, memory_order_acquire))
        return false;                          /* empty */
    *out = r->buf[h];                          /* 1. copy the item out */
    atomic_store_explicit(&r->head, (h + 1) % N,  /* 2. then free the slot */
                          memory_order_release);
    return true;
}

static void *producer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS; i++)
        while (!spsc_push(&q, i)) sched_yield();   /* wait for room */
    return NULL;
}

static void *consumer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS; i++) {
        int v;
        while (!spsc_pop(&q, &v)) sched_yield();   /* wait for an item */
        assert(v == i);              /* nothing lost, repeated, reordered */
    }
    return NULL;
}

int main(void) {
    pthread_t p, c;
    pthread_create(&p, NULL, producer, NULL);
    pthread_create(&c, NULL, consumer, NULL);
    pthread_join(p, NULL);
    pthread_join(c, NULL);
    puts("OK");
    return 0;
}
```

Build it with ThreadSanitizer, the compiler's race detector:

```bash
gcc -std=c11 -O2 -g -pthread -fsanitize=thread spsc.c -o spsc && ./spsc
```

#### Why this works

- **An out-of-date index is safe.** The producer may see an older `head` and report "full" when a slot has just opened. The consumer may see an older `tail` and report "empty". Both errors only delay work; neither touches a slot the thread does not own.
- **`_Alignas(64)` prevents false sharing** (ch03.it06). It puts `head` and `tail` on separate cache lines, assuming 64-byte lines, so one side's writes do not invalidate the line holding the other side's index. Each thread still has to read the other's index.
- **The test is evidence, not proof.** A clean run shows no failure in the interleavings that happened. The ownership and ordering argument is what justifies the design.

To judge the effect on the service, compare before-and-after profiles under the same load. Removing the mutex does not by itself guarantee higher completed throughput.

### Faded Example

> [!question] Fill the gaps  
> **Part A.** This ring carries request records. Fill blanks ① to ⑥.
>
> 
>
```c
bool push(ring_t *r, struct req v) {
    size_t t = atomic_load_explicit(&r->tail, /* ① */);
    size_t next = /* ② */;
    if (next == atomic_load_explicit(&r->head, /* ③ */)) return false;
    r->slot[t] = v;
    atomic_store_explicit(&r->tail, next, /* ④ */);
    return true;
}

bool pop(ring_t *r, struct req *out) {
    size_t h = atomic_load_explicit(&r->head, memory_order_relaxed);
    if (/* ⑤ */) return false;
    *out = r->slot[h];
    /* ⑥ one statement */
    return true;
}
```
>
> **Part B.** With $N = 5$, `head = 3` and `tail = 1`, how many items are queued, and how many more pushes succeed with no pops?

> [!check]- Answer & Why
>
> 1. `memory_order_relaxed`: the producer is the only writer of `tail`.
> 2. `(t + 1) % N`: circular advance.
> 3. `memory_order_acquire`: pairs with the consumer's release store to `head`, so reusing the slot happens after the consumer's read.
> 4. `memory_order_release`: publishes the slot contents together with the new `tail`.
> 5. `h == atomic_load_explicit(&r->tail, memory_order_acquire)`: the empty test, with the ordering that makes the record visible.
> 6. `atomic_store_explicit(&r->head, (h + 1) % N, memory_order_release);` and it must come **after** the copy. Otherwise the producer could overwrite the record while you are reading it.
>
> **Part B:** used = (1 − 3 + 5) % 5 = **3**. The ring holds at most 4, so **one** push succeeds. Then `tail = 2`, and (2+1)%5 = 3 = `head`, which is full.

### Boundary Conditions & Failure Modes

#### A second producer breaks it

It is tempting to think that because the indices are atomic, another producer can call the same `push`. It cannot. Each load and store is atomic, but "read `tail`, write the slot, store `tail`" is a sequence that another producer can interleave with.

| Order | Producer P1 | Producer P2 | Result |
| --- | --- | --- | --- |
| 1 | reads `tail` = 0 |  |  |
| 2 |  | reads `tail` = 0 | both chose slot 0 |
| 3 | writes A to slot 0 |  |  |
| 4 |  | writes B to slot 0 | A is overwritten |
| 5 | stores `tail` = 1 |  |  |
| 6 |  | stores `tail` = 1 | one item, two "successes" |

A is silently lost. The two unsynchronized writes to slot 0 are also a data race, which in C is **undefined behavior** (the language guarantees nothing about what the program then does). Adding threads here adds bugs, not capacity.

With several producers, give **each producer its own ring** and have the one consumer visit them in turn. This is per-thread striping applied to queues. Order is kept within each ring, not across rings. Alternatively, keep one queue and use a mutex.

#### Other ways it fails

| Mistake or limit | What happens | Fix |
| --- | --- | --- |
| Relaxed store to `tail` | Consumer may read a slot before its contents are visible | Release store |
| Relaxed store to `head` | Producer may overwrite a slot still being read | Release store |
| Publishing `tail` before writing the slot | Consumer can take an unwritten item | Write, then publish |
| $N = 1$ | Usable capacity is 0, so every push fails | Use $N \ge 2$ |
| Plain `malloc` for `spsc_t` | 64-byte alignment is not guaranteed | `aligned_alloc(64, sizeof(spsc_t))`, then `atomic_init` both indices |
| Items are pointers | Producer changing the object after push causes a race | Finish the object before push, then stop touching it |
| Tight loop on an empty or full ring | Burns CPU, which appears as **on-CPU** width in a flamegraph | Decide deliberately how the caller waits, drops or rejects |
| Process crashes | Queued items vanish | A successful push means "in memory", not "processed" or "saved" |

Wrong memory orders can pass many test runs, especially on one kind of CPU. A passing run does not make them correct.

**Another valid convention:** let `head` and `tail` count upward forever, use `counter % N` to pick the slot, and test full as `tail - head == N`. This uses all $N$ slots. With unsigned counters, $N$ should be a power of two so that slot positions stay consistent when the counter itself overflows. Pick one convention and never mix their tests.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Blank file  
> Without looking above, write an SPSC ring of 16 slots carrying `uint64_t` values, plus a two-thread test that checks order. Run it under ThreadSanitizer.
>
> Then hand-simulate a **5-slot** ring from empty: push a, push b, push c, pop, pop, push d, push e, push f, push g. Which calls fail, and what are the final `head` and `tail`?

> [!check]- Answer & Why  
> **Code checklist:**
>
> - Each index has one writer.
> - Own index is loaded relaxed, the other side's with acquire.
> - Both index updates are release stores.
> - The slot is accessed **before** the index is published.
> - The capacity is 15 items.
> - The test ends cleanly with no race report.
>
> **Simulation:** only **push g fails**. Final `head = 2`, `tail = 1`. The queue holds c, d, e, f, which is $N - 1 = 4$ items. At push g, (1+1)%5 = 2 = `head`.

> [!question] 2. Transfer: bytes from a socket  
> A producer thread calls `read()` on a TCP socket **directly into** a byte ring, with no temporary buffer. One `read()` needs one unbroken stretch of memory.
>
> With $N = 8$, `head = 2`, `tail = 6`:
>
> 1. What length should you pass to `read()`?
> 2. It returns 1. What do you store, and how?
> 3. What length comes next if `head` has not moved?
> 4. What must you do when that length is 0?

> [!check]- Answer & Why  
> For the producer, with `h = head` and `t = tail`, the unbroken free stretch is:
>
> 
>
```c
size_t room = (h > t) ? h - t - 1
                      : N - t - (h == 0 ? 1 : 0);
```
>
> 1. **2** (slots 6 and 7). Three slots are free in total (6, 7, 0), but slot 0 is not contiguous with slot 7.
> 2. Store `tail = 7` with **release**. A partial read publishes only the bytes actually received. If `read()` returns 0 or −1, publish nothing and handle end of stream or the error.
> 3. **1** (slot 7). After that, `tail` wraps to 0, and the next stretch is 1 byte (slot 0). Slot 1 stays reserved.
> 4. **Do not call `read()`.** Asking a socket for 0 bytes returns 0, which your code could mistake for the peer closing the connection.

> [!question] 3. Design review  
> A teammate adds a second consumer thread calling `spsc_pop` on the same ring "to double throughput". What can go wrong, and how would you support two consumers with this code?

> [!check]- Answer & Why  
> Both consumers can read the same `head`, copy the same item and process it twice. A delayed consumer can also store an old value and move `head` **backward**, so items are delivered again. The single-owner rule for `head` no longer holds.
>
> Use **two rings**, one per consumer, with the single producer choosing which to fill. Each ring then has exactly one producer and one consumer. You lose ordering across the two rings, and any speed gain still has to be shown by measurement under the same load.

### Retention Anchors

**Decision trigger:** exactly one thread puts, exactly one thread takes, and a fixed maximum is acceptable. If either count can exceed one, this code does not apply to that ring.

**Invariants:**

| Rule | Form |
| --- | --- |
| Advance | `(i + 1) % N` |
| Empty | `head == tail` |
| Full | `(tail + 1) % N == head` |
| Capacity | $N - 1$ |
| Ownership | producer writes `tail`, consumer writes `head` |
| Ordering | use the slot, then release the index; acquire the other side's index before using the slot |

**Error traps:**

- `head == tail` means empty **only because** you never let the ring fill all $N$ slots.
- Atomic indices do not make two producers or two consumers safe.
- The handoff goes both ways. Protecting only `tail` leaves slot reuse broken.
- A clean stress test does not replace the ownership and ordering argument.
