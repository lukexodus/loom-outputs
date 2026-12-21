## Unaided: Write and Defend a Futex Mutex

### Advance Organizer

**Goal.** Starting from a blank file, write a working mutex on top of the Linux futex system call. Then defend two claims about it in writing:

1. **Mutual exclusion.** At most one thread is ever inside the critical section.
2. **No stranded sleeper.** No thread stays asleep forever while the lock sits free.

**What you already have.**

- A futex wait puts a thread to sleep only if the word still holds the expected value, and the check and the sleep happen together inside the kernel (ch05.it05).
- A futex wake lets one sleeper continue.
- The uncontended fast path avoids system calls entirely.
- Atomic test-and-set and compare-and-swap (CAS) build a spinlock out of a 0/1 word (ch05.it03).

**New in this unit.**

- **Three-state lock word.** The word holds 0, 1 or 2, so unlock can tell whether anyone might be asleep.
- **Invariant-based correctness argument.** An *invariant* is a sentence about the shared state that is true before and after every atomic step. If it holds at the start and every step preserves it, it holds forever.
- **Adversarial interleaving search.** You write each function as a list of atomic steps and, in every gap between steps, ask which other thread's step would hurt most.

An *atomic step* is one indivisible memory operation, such as a single exchange or CAS. Another thread's atomic step can land between any two of your atomic steps, but never inside one.

**When this applies.** Use it when you must read, audit or write a sleeping lock without a library. It also helps you understand what `pthread_mutex_lock` does internally. Section 5 lists what this lock lacks, and production code should use the library mutex.

---

> [!question] Entry Prediction  
> Here is the two-state futex lock, with the word `w` holding 0 (free) or 1 (locked):
>
> 
>
```c
void lock(atomic_int *w)   { while (atomic_exchange(w, 1) != 0) futex_wait(w, 1); }
void unlock(atomic_int *w) { atomic_store(w, 0); futex_wake_one(w); }
```
>
> A teammate says: "`unlock` makes a system call every time, even when nobody is asleep. Let's skip the wake when there's no contention."
>
> With only the values 0 and 1 available, can `unlock` know when to skip the wake? What goes wrong if it always skips? What is the cost if it never skips?

> [!check]- Answer & Why  
> **No, `unlock` cannot know.** The value 1 means "locked" in two different situations: nobody else is waiting, and three threads are asleep. Reading 1, `unlock` sees the same bits either way.
>
> - **Always skip the wake.** Thread H holds the lock (`w = 1`). Thread A runs `exchange(w, 1)`, gets 1 back, and calls `futex_wait(w, 1)`. The kernel sees `w == 1`, so A sleeps. H then runs `store(w, 0)` and returns without waking anyone. A is asleep, the lock is free, and nothing will ever wake A.
> - **Never skip.** Every unlock costs a system call, roughly a hundred nanoseconds to over a microsecond depending on CPU and mitigations [Inference: varies by machine]. An uncontended atomic costs a few nanoseconds.
>
> **The fix is to put the missing information in the lock word.** A third value, 2, means "locked, and someone may be asleep." Then unlock wakes only when it reads 2.

---

### Conceptual Why + Worked Example

#### Step 1. Give the three values meanings

| Word value | Meaning | Who writes it |
| --- | --- | --- |
| `0` | Free | Only `unlock` |
| `1` | Locked, and no one is known to be asleep | Fast path (CAS from 0) |
| `2` | Locked, and someone may be asleep | A thread that had to wait, or one that was just woken |

The rule behind the design is that a wrong guess has two possible directions, and they cost different things.

- **Over-claiming** (writing 2 when nobody sleeps) costs one wasted wake call.
- **Under-claiming** (leaving 1 when someone sleeps) leaves a sleeper behind forever.

So every choice in the code leans toward writing 2.

```mermaid
stateDiagram-v2
    state "0 Free" as S0
    state "1 Locked, no waiters" as S1
    state "2 Locked, maybe waiters" as S2
    [*] --> S0
    S0 --> S1 : fast path CAS 0 to 1
    S1 --> S0 : unlock reads 1, no syscall
    S1 --> S2 : contender exchanges in 2
    S2 --> S2 : contender exchanges in 2 then sleeps
    S2 --> S0 : unlock reads 2, then wake one
    S0 --> S2 : slow-path exchange reads 0 and writes 2
```

#### Step 2. The code, with the reason for every line

```c
#define _GNU_SOURCE
#include <stdatomic.h>
#include <linux/futex.h>
#include <sys/syscall.h>
#include <unistd.h>

typedef struct { atomic_int word; } fmutex;      // 0 free, 1 locked, 2 locked+maybe waiters

static void futex_wait(atomic_int *a, int expected) {
    // Sleeps only if *a == expected at the instant the kernel checks.
    // Returns early on mismatch (EAGAIN) or signal (EINTR); we ignore both.
    syscall(SYS_futex, a, FUTEX_WAIT_PRIVATE, expected, NULL, NULL, 0);
}
static void futex_wake_one(atomic_int *a) {
    syscall(SYS_futex, a, FUTEX_WAKE_PRIVATE, 1, NULL, NULL, 0);
}

void fm_lock(fmutex *m) {
    int c = 0;
    // Fast path: 0 -> 1 in one atomic step. On failure, c receives the value seen (1 or 2).
    if (atomic_compare_exchange_strong_explicit(&m->word, &c, 1,
            memory_order_acquire, memory_order_relaxed))
        return;
    // Slow path. Announce "someone may be asleep" BEFORE sleeping.
    if (c != 2)
        c = atomic_exchange_explicit(&m->word, 2, memory_order_acquire);
    while (c != 0) {                       // c == 0 means our exchange took the lock
        futex_wait(&m->word, 2);           // sleep only while word is still 2
        // We cannot know if other sleepers remain, so re-take the lock as 2, never 1.
        c = atomic_exchange_explicit(&m->word, 2, memory_order_acquire);
    }
}

void fm_unlock(fmutex *m) {
    // ONE atomic step both releases and learns whether anyone might be asleep.
    if (atomic_exchange_explicit(&m->word, 0, memory_order_release) == 2)
        futex_wake_one(&m->word);
}
```

The memory orders matter. The release in `fm_unlock` pairs with the acquire in whichever lock step next reads 0. That pairing makes everything the old holder wrote happen-before everything the new holder reads.

Two design decisions carry most of the weight:

- **The announcing exchange comes first.** The thread writes 2 before it sleeps.
- **The retry exchange writes 2, not 1.** A just-woken thread cannot tell whether other threads are still asleep, so it assumes they are.

#### Step 3. Trace it with three threads

Concrete first: this is a timestamped event log. Threads H, A and B all contend, and the word starts at 0.

| t (µs) | Thread: step | Value read | `word` after | Notes |
| --- | --- | --- | --- | --- |
| 0 | H: CAS 0→1 | 0 | 1 | H holds the lock |
| 1 | A: CAS fails; `exchange(2)` | 1 | 2 | A now heads for `futex_wait(word, 2)` |
| 2 | B: CAS fails | 2 | 2 | `c == 2`, so B skips the exchange and heads for wait |
| 3 | A: `futex_wait(word, 2)` | 2 ✓ | 2 | A asleep |
| 4 | B: `futex_wait(word, 2)` | 2 ✓ | 2 | B asleep |
| 5 | H: unlock `exchange(0)` | **2** | 0 | H must wake someone; the kernel picks A (no order is promised) |
| 6 | H: calls `fm_lock` again, CAS 0→1 | 0 | 1 | H cuts in line ahead of A. This is called *barging* |
| 7 | A (woken): `exchange(2)` | 1 | 2 | Nonzero, so A loops; its write of 2 covers B |
| 7′ | A: `futex_wait(word, 2)` | 2 ✓ | 2 | A back asleep |
| 8 | H: unlock `exchange(0)` | **2** | 0 | Wakes one; suppose B |
| 9 | B: `exchange(2)` | 0 | 2 | B holds, with `word = 2` because A is still asleep |
| 10 | B: unlock `exchange(0)` | **2** | 0 | Wakes A |
| 11 | A: `exchange(2)` | 0 | 2 | A holds |
| 12 | A: unlock `exchange(0)` | 2 | 0 | Wakes nobody; this over-claim cost one harmless wasted syscall |

Look at t=6 and t=7. H barged in, so the word read 1 when A woke. If A had written 1 there, B would have been stranded. That is the reason the retry writes 2.

---

#### Step 4. Adversarial interleaving search

The method has three parts:

1. Break each function into atomic steps.
2. Mark every **gap** between consecutive steps in the same thread.
3. For each gap, ask which step by another thread would hurt most if it landed there. Use **at least three** threads, because some bugs need two sleepers.

| Gap | Worst intruder | What happens | What saves us |
| --- | --- | --- | --- |
| `exchange(2)` → `futex_wait(2)` (in the slow path) | The holder runs a complete unlock | Unlock reads 2 and wakes, but nobody is queued yet. Then `word = 0`, and A's wait sees 0 ≠ 2 and returns at once | The **expected-value check** (ch05.it05). A retries `exchange(2)`, reads 0, and takes the lock |
| `exchange(0)` → `futex_wake` (in unlock) | A newcomer's CAS 0→1 | Newcomer holds with `word = 1`. The woken sleeper's `exchange(2)` reads 1 and puts the word back to 2 | The retry writes **2**, so the word returns to 2 |
| After wake → before retry `exchange` | Another unlock, or a barger | The woken thread may find the lock held. It rewrites 2 and sleeps again | Same: the word is restored to 2 before sleeping |
| Fast-path CAS → slow-path exchange | The holder unlocks (reads 1) | The slow path's exchange reads 0, so the thread takes the lock with `word = 2` | Over-claim: one wasted wake later, nothing worse |

Each defense is either the kernel's atomic check-and-sleep or the rule "write 2 whenever unsure."

#### Step 5. The invariant-based defense

**Vocabulary.** A *holder* is a thread whose acquiring step has happened and whose unlock exchange has not. A *sleeper* is a thread blocked inside `futex_wait` after the kernel's check passed.

**Claim 1: mutual exclusion.** The invariant is **I1: `word == 0` exactly when there is no holder.**

- **Entering.** A thread becomes a holder only by an atomic step that *read 0* (a successful CAS, or an exchange returning 0). That same step writes 1 or 2, so the word is nonzero from that instant.
- **Staying.** The only step that writes 0 is the unlock exchange, and only the holder runs it.
- **Conclusion.** While the holder is inside, the word stays nonzero. Every other thread's acquiring step needs to read 0, so none can succeed until the holder's unlock. ∎

**Claim 2: no stranded sleeper.** The invariant is **I2 (wake duty): if any thread is asleep, then (a) `word == 2`, or (b) a wake is on its way.** In (b), either an unlocker has read 2 and not finished `futex_wake`, or a woken thread has not yet run its next `exchange(word, 2)`.

I2 holds at the start because nobody is asleep. Check every kind of step:

| Step | Why I2 still holds |
| --- | --- |
| A thread goes to sleep | The kernel checked `word == 2` at that moment, so (a) holds |
| Unlock reads 1 | If a sleeper exists and `word` is 1, then (a) was false, so (b) held before, and (b) is untouched |
| Unlock reads 2 | That unlocker now owes a wake, so (b) holds |
| `futex_wake` runs | One sleeper becomes the woken thread and owes an `exchange(2)`. If others remain asleep, (b) holds |
| CAS 0→1 | It needs `word == 0`, so (a) was already false and (b) already held. Unchanged |
| Any `exchange(word, 2)` | The word is now 2, so (a) holds. This is how a woken thread *discharges* its duty |

No step makes both (a) and (b) false while someone sleeps. If the lock is free (`word == 0`) and someone sleeps, then (b) holds. A runnable thread therefore owes a wake or a re-write of 2, and the sleepers are handed down one at a time. ∎ [This assumes the thread owing the duty is not killed, which is one of the boundaries below.]

#### Step 6. Run it, and know what the run means

```c
// stress.c   build: gcc -O2 -Wall -pthread stress.c -o stress
#include <pthread.h>
#include <stdio.h>
/* ...paste fmutex, futex_wait, futex_wake_one, fm_lock, fm_unlock here... */
static fmutex m;
static long counter;                 // plain long, protected only by m
#define N 4
#define ITERS 1000000
static void *work(void *arg) {
    for (int i = 0; i < ITERS; i++) { fm_lock(&m); counter++; fm_unlock(&m); }
    return NULL;
}
int main(void) {
    pthread_t t[N];
    for (int i = 0; i < N; i++) pthread_create(&t[i], NULL, work, NULL);
    for (int i = 0; i < N; i++) pthread_join(t[i], NULL);
    printf("counter=%ld expected=%d\n", counter, N * ITERS);
    return 0;
}
```

A wrong counter means exclusion failed. A hang means a sleeper was stranded. A correct counter *proves nothing by itself*, and Section 4 shows why.

---

### Faded Example

> [!question] Faded Step A: complete the trace  
> Start: H holds the lock, A is asleep, `word = 2`. N is a newcomer. Fill every blank.
>
| Step | Thread: operation | Value read | `word` after | Consequence |
| --- | --- | --- | --- | --- |
| s1 | H: unlock `exchange(0)` | ___ | ___ | H must now call ___ |
| s2 | N: `fm_lock` CAS 0→1 | ___ | ___ | N holds (barged) |
| s3 | H: `futex_wake` | n/a | ___ | Wakes ___ |
| s4 | A: `exchange(2)` | ___ | ___ | A then ___ |
| s5 | N: unlock `exchange(0)` | ___ | ___ | Does N wake? ___ |
| s6 | A: `exchange(2)` | ___ | ___ | A ___ |

> [!check]- Answer & Why
>
| Step | Value read | `word` after | Consequence |
| --- | --- | --- | --- |
| s1 | 2 | 0 | H must call `futex_wake_one` |
| s2 | 0 | 1 | N holds (barged) |
| s3 | n/a | 1 | Wakes A |
| s4 | 1 | 2 | A's exchange read nonzero, so A loops and calls `futex_wait(word, 2)`. The word is 2, so it sleeps again |
| s5 | 2 | 0 | **Yes**, N wakes A, because N reads 2 |
| s6 | 0 | 2 | A takes the lock |
>
> The point is s4. The word was 1 when A woke, because N had barged in. A wrote 2 anyway, which is what keeps I2 true: the word returns to 2 before anyone sleeps again, so N's unlock reads 2 and wakes A.

> [!question] Faded Step B: complete the exclusion proof  
> Fill the blanks in the proof of I1.
>
> "A thread becomes a holder only through an atomic step that ___ . That step also writes ___ , so the word is nonzero. The only step that writes ___ is ___ , and only the ___ runs it. Therefore no other thread can ___ until the holder unlocks."

> [!check]- Answer & Why  
> "...that **reads 0** (a successful CAS or an exchange returning 0). That step also writes **1 or 2**, so the word is nonzero. The only step that writes **0** is **the unlock exchange**, and only the **holder** runs it. Therefore no other thread can **read 0 (and so cannot acquire)** until the holder unlocks."
>
> Each blank is one link in the argument. Acquiring requires reading 0. Holding keeps the word nonzero. Only the holder can write 0. That chain is the full proof.

---

### Boundary Conditions & Failure Modes

**Passing a stress test does not prove correctness.** Take the subtle mutant **M1**: change *only* the retry line inside the loop to `c = atomic_exchange(&m->word, 1);`, writing 1 instead of 2.

- **With 2 threads, M1 never fails.** At most one thread can be asleep. A woken thread that reads nonzero finds the word at 1, so its next `futex_wait(word, 2)` returns immediately without sleeping. A long test with 2 threads passes every time.
- **With 3 threads, M1 can fail.** H holds, A and B both sleep (`word = 2`). H unlocks, reads 2 and wakes A. A runs `exchange(1)`, reads 0, and holds with `word = 1`. B is still asleep. A's unlock reads 1 and wakes nobody. B is stranded with the lock free. This is the step where I2 breaks, because A's write of 1 discharged its wake duty while leaving the word at 1.

A test can only show that a bug exists. It cannot show that none exists, because it covers a tiny sample of the possible interleavings. A bug that needs one preemption in a one-instruction window can survive billions of runs and then appear in production. That is why you pair tests with the invariant argument and the gap search.

**What this lock does not do.** Use a library mutex whenever you can.

| Missing feature | Consequence |
| --- | --- |
| Priority inheritance | A low-priority holder preempted by medium-priority threads can block a high-priority waiter indefinitely |
| Robustness | If the holder dies, the word stays nonzero forever and every waiter sleeps forever |
| Fairness | Barging lets running threads take the lock ahead of sleepers, which can starve a sleeper under heavy load |
| Recursion, timeouts, error checking | Locking twice from one thread hangs it. Unlock by a non-holder breaks I1 |
| Cross-process use | This uses the `_PRIVATE` futex ops, which are valid only within one process |

**Alignment and size.** The futex word must be a naturally aligned 32-bit integer. Packing extra fields into it with masks and shifts (as in ch00.it04, for example `word & 3` and `word >> 2`) invalidates the proof above. One exchange would then change several fields at once, so you would redo the invariants from scratch.

**Spurious returns.** `futex_wait` returning early (EINTR, or an EAGAIN mismatch) is harmless. The loop simply runs `exchange(2)` again.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unaided production  
> Close this page. In a blank file, write `fm_lock` and `fm_unlock` using the three-state word (0, 1, 2) and the helper wrappers. Then write the defense in two short paragraphs: one stating invariant I1 and why it gives mutual exclusion, one stating invariant I2 and naming the two gaps in your code where an adversary can hurt you and what covers each.

> [!check]- Answer & Why  
> Your code should match all four items below. Any one missing is a bug.
>
> 1. **Fast path:** a CAS from 0 to 1 that returns on success, using acquire order.
> 2. **Announce before sleeping:** an `exchange(word, 2)` before the first `futex_wait`, skipped only if you already saw 2.
> 3. **Retry writes 2:** the exchange inside the loop writes 2 and the loop stops only when that exchange reads 0. `futex_wait` uses expected value 2.
> 4. **Unlock is one atomic exchange to 0**, with release order, followed by a wake only if the old value was 2.
>
> Your defense should include: I1 (word is 0 exactly when there is no holder; only the holder can write 0) and I2 (a sleeper exists implies `word == 2` or a wake is on its way). The two gaps are `exchange(2)` → `futex_wait` (covered by the kernel's expected-value check) and `exchange(0)` → `futex_wake` or woken-thread → retry (covered by the retry writing 2).
>
> **Common wrong turns:** writing 1 in the retry, waiting on 1 instead of 2, or unlocking with a read followed by a store. All three break I2.

> [!question] Problem 2: transfer, find the bug a test would miss  
> A teammate "optimizes" `fm_unlock` to avoid a write on the fast path:
>
> 
>
```c
void bad_unlock(fmutex *m) {
    int old = atomic_load_explicit(&m->word, memory_order_relaxed);
    if (old == 1) { atomic_store_explicit(&m->word, 0, memory_order_release); return; }
    atomic_store_explicit(&m->word, 0, memory_order_release);
    futex_wake_one(&m->word);
}
```
>
> The lock code is unchanged. (a) Using only **two** threads, H (holder) and T, give an interleaving that leaves T asleep with the lock free. (b) Which invariant fails, at which step? (c) Why might a stress test never catch it? (d) How do you fix it?

> [!check]- Answer & Why  
> **(a)** Start with H holding and `word = 1`.
>
> 1. H: `load` reads 1.
> 2. T: CAS 0→1 fails and sees 1. T's `exchange(2)` reads 1, so `word = 2`.
> 3. T: `futex_wait(word, 2)`. The word is 2, so T sleeps.
> 4. H: since it read 1 earlier, it executes `store(0)` and returns without waking anyone.
>
> Result: `word = 0`, T is asleep, nobody holds the lock, and nothing is on its way to wake T.
>
> **(b)** I2 fails at step 4. The plain store overwrote a 2 with 0 and discharged no wake duty. At that moment a sleeper exists, `word` is 0, and no wake is on its way.
>
> **(c)** The window is the gap between H's `load` and its `store`, one instruction wide. T must complete two atomic steps and enter a system call inside that gap, so H would have to be preempted at exactly that point. The failure shows up as a rare hang rather than a wrong counter, so it can survive an enormous number of test iterations and still appear in production under load.
>
> **(d)** Decide and write in **one atomic step**: use `atomic_exchange(&m->word, 0, release)` and wake only if it returned 2. This is the same lesson as the non-atomic read-modify-write from earlier in the chapter. Reading, deciding and then writing is an RMW split into pieces, and another thread can act in the middle.

---

### Retention Anchors

**Decision triggers**

- You need a sleeping lock and a library is available → use `pthread_mutex`. This design is for understanding and auditing. [Inference: glibc's normal mutex uses the same 0/1/2 scheme, described in Drepper's "Futexes Are Tricky"; check the source for your version.]
- You are reviewing a futex lock → list the atomic steps, mark the gaps, and test every gap with **three or more** threads.
- Anything read-then-written around a lock word → ask whether it must be one atomic exchange.

**Invariants to carry**

- **I1:** `word == 0` exactly when there is no holder. Only the holder writes 0.
- **I2:** if anyone is asleep, then `word == 2` or a wake is on its way.
- **Direction of error:** over-claiming (writing 2) costs a syscall. Under-claiming leaves a sleeper behind.

**The three values**

| 0 | 1 | 2 |
| --- | --- | --- |
| Free | Locked, no known sleepers | Locked, someone may be asleep |

**Error traps**

- **Retry writes 1.** It passes 2-thread tests and strands the second sleeper.
- **Waiting on the wrong expected value.** Waiting on 1 returns immediately and turns the lock into a syscall busy-loop. Waiting on 0 is meaningless.
- **Read-then-store unlock.** It opens a one-instruction window.
- **"My stress test passed."** That shows only the interleavings the test happened to try.
- **Forgetting acquire/release.** Without them, the holder's writes need not be visible to the next holder.
- **Treating this as production-ready.** It has no priority inheritance, no robustness, no fairness and no timeouts.
