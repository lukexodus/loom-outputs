## CAS on Pointers: A Lock-Free Stack

### Advance Organizer

**Goal.** Write `push` and `pop` with compare-and-swap (CAS) loops, and predict which thread retries for any given order of steps.

**Refreshers**

- **ch00.it06:** CAS changes a shared value only if it still equals the value you expect, all as one indivisible step, and a failed attempt is retried with the newer value.
- **ch04.it03:** A release store that is read by an acquire load makes everything written before the store visible to the thread that loaded.

**The problem, as a trace.** A backend keeps pending jobs in a **stack**, a collection where the last item added is the first removed (LIFO). The top item is called the **head**. A mutex guards it. The trace below is illustrative, not a measurement.

```text
t=0.000 ms  W1  lock(stack) acquired
t=0.001 ms  W1  preempted (the OS takes it off the CPU), still holding the lock
t=0.002 ms  W2  lock(stack) -> sleeps
t=0.002 ms  W3  lock(stack) -> sleeps
t=0.003 ms  W4  lock(stack) -> sleeps
t=4.000 ms  W1  runs again, finishes the push, unlocks

off-CPU profile (stacks weighted by wait time):
  worker;job_push;pthread_mutex_lock    <- wide
```

The critical section needed about a microsecond, but three threads waited about 4 ms, because the lock's owner was not running. A lock-free stack removes **this specific failure**. It does not remove competition for the head.

**Use this procedure when** many threads share a LIFO collection and each change can be made by replacing **one pointer**.

**Ground rule for this whole unit.** Each node is pushed **at most once**. A popped node is **not freed or pushed again** while any thread is still using the stack. Nodes can come from an array allocated before the threads start and freed after they are all joined.

| New idea | Plain meaning |
| --- | --- |
| Pointer CAS | A CAS whose compared and stored values are addresses |
| Lock-free progress | Some thread always gets an operation finished, even if others are paused |
| Retry under contention | When threads compete for one value, losers redo their work |

> [!question] Entry Prediction  
> Both variables below are accessed atomically. The stack is `head → A`. T1 pushes B and T2 pushes C.
>
> 
>
```c
void push_naive(struct stack *s, struct node *n)
{
    n->next = atomic_load(&s->head);   /* step L */
    atomic_store(&s->head, n);         /* step S */
}
```
>
> The order is: T1 runs L, T2 runs L, T1 runs S, T2 runs S. What does the stack hold? Would a race detector complain?

> [!check]- Answer & Why  
> The stack is `head → C → A`. **B is lost.** Both threads linked their node to A, and T2's store overwrote T1's.
>
> A race detector has no data race to report here, because every access to the shared `head` is atomic. The bug is that L and S are **two** steps, and another thread can act between them. The fix is to make step S conditional: store only if `head` still holds what L returned.

---

### Conceptual Why + Worked Example

#### From a counter to a pointer

In ch00.it06 you retried a CAS on a number. The shape is the same here.

|  | Counter | Stack push |
| --- | --- | --- |
| Shared value | an integer | the address of the top node |
| Read | `old = count` | `old = head` |
| Prepare | `new = old + 1` | `n->next = old` |
| Publish | CAS `count`: `old` to `new` | CAS `head`: `old` to `n` |

The C call is `atomic_compare_exchange_weak_explicit(&head, &old, desired, success_order, failure_order)`:

- If `head == old`, it stores `desired` in `head` and returns true.
- Otherwise it **writes the current head into `old`** and returns false, so you do not need to reload.
- The `weak` form may also fail **spuriously**, meaning it reports failure even though the values matched. A loop handles that. The traces in this unit assume it does not happen.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 230" width="100%" role="img" aria-label="Before the CAS, head points to A while private node C also points to A. After the CAS, head points to C, which points to A.">  
<title>Push as a single pointer change (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="70" width="70" height="34" />  
<rect x="280" y="70" width="70" height="34" />  
<rect x="140" y="22" width="90" height="34" stroke-dasharray="5 4" />  
<line x1="80" y1="87" x2="278" y2="87" marker-end="url(#casArrow)" />  
<line x1="350" y1="87" x2="408" y2="87" marker-end="url(#casArrow)" />  
<line x1="230" y1="40" x2="292" y2="68" stroke-dasharray="5 4" marker-end="url(#casArrow)" />  
<rect x="10" y="180" width="70" height="34" />  
<rect x="140" y="180" width="90" height="34" />  
<rect x="280" y="180" width="70" height="34" />  
<line x1="80" y1="197" x2="138" y2="197" marker-end="url(#casArrow)" />  
<line x1="230" y1="197" x2="278" y2="197" marker-end="url(#casArrow)" />  
<line x1="350" y1="197" x2="408" y2="197" marker-end="url(#casArrow)" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="55" y="20">Before CAS</text>  
<text x="45" y="92">head</text>  
<text x="315" y="92">A</text>  
<text x="440" y="92">NULL</text>  
<text x="185" y="44">C (private)</text>  
<text x="55" y="162">After CAS</text>  
<text x="45" y="202">head</text>  
<text x="185" y="202">C</text>  
<text x="315" y="202">A</text>  
<text x="440" y="202">NULL</text>  
</g>  
</svg>

Until the CAS succeeds, C is **private**: only its pushing thread can reach it. One successful CAS makes it public. This is prepare-then-publish with no lock.

#### Worked example: `push`

```c
#include <stdatomic.h>
#include <stddef.h>

struct node {
    int value;
    struct node *next;             /* set before the node is published */
};

struct stack {
    _Atomic(struct node *) head;   /* the one shared value that changes */
};

/* Set it up before creating threads: atomic_init(&s.head, NULL); */

/* Caller sets n->value first. n has never been pushed before. */
void push(struct stack *s, struct node *n)
{
    /* 1. READ: which node do I think is on top? */
    struct node *old = atomic_load_explicit(&s->head, memory_order_relaxed);

    do {
        /* 2. PREPARE: put my private node above it */
        n->next = old;
        /* 3. PUBLISH: point head at n, only if head is still old */
    } while (!atomic_compare_exchange_weak_explicit(
                 &s->head, &old, n,
                 memory_order_release,     /* success */
                 memory_order_relaxed));   /* failure */
}
```

| Choice | Why |
| --- | --- |
| First load is `relaxed` (atomic, but orders nothing else) | `push` only copies the address and never reads the node behind it |
| Success is `release` | `value` and `next` must be visible to whoever later acquires this pointer |
| Failure is `relaxed` | Nothing was published, and the new `old` is only copied |
| `n->next = old` is inside the loop | After a failure `old` has changed, so the link must be rebuilt |

#### Trace: two pushes collide

```mermaid
sequenceDiagram
    participant T1 as T1 pushes B
    participant H as head
    participant T2 as T2 pushes C
    Note over H: head = A
    T1->>H: load
    H-->>T1: old = A
    T2->>H: load
    H-->>T2: old = A
    Note over T1,T2: each links its own node to A
    T2->>H: CAS expect A, store C
    H-->>T2: success, head = C
    T1->>H: CAS expect A, store B
    H-->>T1: fail, old = C
    Note over T1: rebuild B.next = C
    T1->>H: CAS expect C, store B
    H-->>T1: success, head = B
```

The result is `head → B → C → A`. Nothing is lost.

**Prediction rule:** a CAS succeeds if `head` equals the thread's `old` **at the instant the CAS runs** (ignoring spurious failure). Who read first does not matter. Here T1 read first and still retried, because T2's CAS ran first.

---

### Lock-Free Progress and Retry Under Contention

#### What "lock-free" promises

An operation is **lock-free** if, while threads keep running it, **at least one** of them finishes in a finite number of steps, no matter which other threads are paused.

The stack above meets this for two reasons:

1. A paused thread holds nothing that others must wait for.
2. A CAS fails (spurious cases aside) only when `head` differs from `old`. That happens only if another thread's CAS succeeded, so **someone else finished**.

The promise is for the group, **not for you**. One unlucky thread can lose again and again while others keep succeeding. "Lock-free" therefore does not mean "no thread retries or waits."

| Question | Mutex stack | CAS stack |
| --- | --- | --- |
| A thread pauses mid-operation | Others needing the lock wait | Others carry on |
| What does a loser do? | Waits, typically asleep | Retries, using CPU |
| Where does the cost show? | Off-CPU profile, lock wait time | CPU profile, failed-CAS count |
| Is each thread guaranteed a turn? | A default pthread mutex gives no fairness guarantee | No |

#### What retries cost

Consider a simplified **lockstep model**: $N$ threads each push once, all holding the same `old`. One wins each round, and all the losers try again together. The total number of CAS attempts is

$$
N + (N-1) + \dots + 1 = \frac{N(N+1)}{2}
$$

| Threads $N$ | Successful pushes | CAS attempts | Attempts per push |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 1.0 |
| 2 | 2 | 3 | 1.5 |
| 8 | 8 | 36 | 4.5 |
| 16 | 16 | 136 | 8.5 |

Real hardware does not run in lockstep, so use this to understand the trend, not to forecast a number.

Each attempt also needs the cache line holding `head`. On x86-64, even a failed CAS takes exclusive ownership of that line, so the line keeps moving between cores. This is the lesson of ch03.it02 again: **more threads can mean less throughput**. Removing the mutex did not remove the shared point everyone must pass through.

So lock-free code is **not automatically faster**. An uncontended mutex is cheap. Under heavy contention, sleeping waiters may leave more CPU for useful work than constant retries do. Compare both versions on your workload with a thread-count sweep.

---

### Faded Example: `pop`

Fill in the five blanks. `pop` returns the old top node, or `NULL` if the stack is empty.

> [!question] Complete the code, then predict the trace
>
> 
>
```c
struct node *pop(struct stack *s)
{
    struct node *old =
        atomic_load_explicit(&s->head, /* (1) memory order */);

    while (/* (2) is there something to pop? */) {
        struct node *next = /* (3) */;
        if (atomic_compare_exchange_weak_explicit(
                &s->head, &old,
                /* (4) new head */,
                memory_order_acquire,
                /* (5) failure order */))
            break;
    }
    return old;
}
```
>
> **Trace:** the stack is `head → C → B → A`. T1 loads, then T2 loads, then T2 does its CAS, then T1 does its CAS. Who retries, and what does each thread return?

> [!check]- Answer & Why
>
> 1. `memory_order_acquire`, because you are about to read `old->next`.
> 2. `old != NULL`
> 3. `old->next`
> 4. `next`
> 5. `memory_order_acquire`. A failure gives you a **new** node pointer, and the next loop iteration reads through it.
>
| Step | Thread | Action | `head` afterward |
| --- | --- | --- | --- |
| 1 | T1 | loads `old = C` | C |
| 2 | T2 | loads `old = C` | C |
| 3 | T2 | reads `next = B`, CAS C to B succeeds | B |
| 4 | T1 | reads `next = B`, CAS C to B **fails**, `old = B` | B |
| 5 | T1 | reads `next = A`, CAS B to A succeeds | A |
>
> T1 retries once. T2 returns C and T1 returns B, so no node is handed out twice.
>
> **Why a match is safe here:** nodes are never pushed again. A node that is at `head` now has therefore never been popped, and its `next` is still the one set when it was pushed.
>
> **A detail on visibility:** every change to `head` in this design is a CAS. C keeps an earlier push's release effective through later CAS operations on the same variable. So an acquiring reader also sees the fields of nodes deeper in the stack. Adding a plain store to `head` elsewhere would break that chain.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Freeing a popped node while threads run | Another popper may still be about to read `old->next`: use-after-free | Keep the ground rule. ch04.it06 covers safe reuse |
| Pushing a popped node again | A matching `head` no longer proves your saved `next` is right | Same rule |
| Also keeping a separate `size` counter | `head` and `size` change at different instants | One CAS protects one value. Use a mutex if both must agree |
| Checking `head != NULL` before calling `pop` | Another thread may empty the stack in between | Check what `pop` returns |
| Logging or I/O inside the retry loop | It repeats on every failure | Do one-time work outside the loop |
| Calling `malloc` to create nodes | The allocator may use locks, so the whole path may not be lock-free | Preallocate nodes |
| Assuming all atomics are lock-free | Some types or platforms use a hidden lock | Check with `atomic_is_lock_free(&s->head)` |
| Jobs must run oldest first | A stack serves the newest first, so old jobs can sit underneath | Use a different structure |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. First write `push` and `pop` from memory. Run several pushing and popping threads over preallocated nodes, built with `-std=c11 -pthread -fsanitize=thread`. A clean run is supporting evidence, not proof.

> [!question] Problem 1: Predict the retries  
> The stack is `head → X`. T1 runs `push(P)`, T2 runs `pop()`, and T3 runs `push(Q)`.
>
> Schedule:
>
> 1. T2 loads.
> 2. T1 loads.
> 3. T3 loads, then does its CAS.
> 4. T2 does a CAS.
> 5. T1 does a CAS.
> 6. T1 does a CAS.
> 7. T2 does a CAS.
> 8. T2 does a CAS, if it still needs one.
>
> Give the result of each CAS, the retries per thread, what T2 returns, and the final stack.

> [!check]- Answer & Why
>
| Step | CAS | Result | `head` afterward |
| --- | --- | --- | --- |
| 3 | T3: X to Q | succeeds | `Q → X` |
| 4 | T2: expects X | fails, `old = Q` | `Q → X` |
| 5 | T1: expects X | fails, `old = Q` | `Q → X` |
| 6 | T1: Q to P | succeeds | `P → Q → X` |
| 7 | T2: expects Q | fails, `old = P` | `P → Q → X` |
| 8 | T2: P to Q | succeeds | `Q → X` |
>
> Retries: T3 none, T1 one, T2 two. T2 returns **P**, which was the top when its CAS succeeded. The final stack is `Q → X`.
>
> T2 started first but finished last. The system kept making progress (T3, then T1) while T2 lost, which is exactly what lock-free allows.

> [!question] Problem 2: Write `take_all`  
> Write `struct node *take_all(struct stack *s)`. It detaches the whole stack in one successful CAS and returns the old top, so one thread can process the chain privately. Choose the memory orders.

> [!check]- Answer & Why
>
> 
>
```c
struct node *take_all(struct stack *s)
{
    struct node *old =
        atomic_load_explicit(&s->head, memory_order_relaxed);

    while (old != NULL &&
           !atomic_compare_exchange_weak_explicit(
               &s->head, &old, NULL,
               memory_order_acquire,
               memory_order_relaxed)) {
        /* old was refreshed by the failed CAS */
    }
    return old;
}
```
>
> The load and the failure path can be `relaxed` because nothing is read through `old` before success. Success needs `acquire` because the caller then walks the chain. One CAS removes any number of nodes, so a consumer touches the contended `head` far less often than by popping one at a time. The ground rule still applies, since other threads may hold old pointers.

> [!question] Transfer: The "improved" service  
> A team replaces a mutex stack with your CAS stack and runs 32 workers on 8 cores. Lock waits vanish from the off-CPU profile. CPU usage is now near 100%, completed requests per second have **fallen**, and the CPU flamegraph shows a wide frame in `push`. A teammate proposes 64 workers. State a layer hypothesis, a confirming experiment, and a fix direction.

> [!check]- Answer & Why  
> **Hypothesis:** retry under contention, with ownership of the cache line holding `head` moving between cores. The clean off-CPU profile shows only that threads stopped sleeping on the lock. Their waiting can now be happening on-CPU. A wide `push` frame alone does not prove this.
>
> **Confirming experiment:**
>
> - Count failed CAS attempts in per-thread, padded counters. A single shared counter would add new contention.
> - Sweep the thread count and record failures per success along with completed requests per second.
> - Run the mutex version under the same load.
>
> The hypothesis gains support if failures per success climb as throughput falls. It is weakened if failures stay near zero, in which case look elsewhere in the `push` path.
>
> **Fix direction:** touch the shared head less. Options include one stack per shard, or building a private chain and publishing it with one CAS. Sharding gives up a single global LIFO order, so check that the service does not need it.
>
> **64 workers is the wrong move:** 8 cores are already busy, and extra threads add competitors and context switches without adding a place to publish.

---

### Retention Anchors

**Decision triggers**

- Preempted lock holders stall everyone, and the change fits in one pointer: consider a CAS stack.
- Off-CPU waits disappear but CPU rises and throughput falls: count failed CAS attempts.
- Two values must change together: one pointer CAS is not enough.

**Invariants**

- A node is private until the publishing CAS succeeds.
- Every change to `head` goes through CAS.
- A node is pushed at most once and stays allocated while threads run.
- To predict a CAS, compare `head` **now** with that thread's `old`.

**Error traps**

- A load followed by a store is not a CAS, even when both are atomic.
- In `push`, relink `n->next` after every failure. In `pop`, reread `next` from the new `old`.
- "Lock-free" means the group progresses. It promises neither zero retries nor higher speed.
