## Building a Lock from Atomics

### Advance Organizer

**Goal.** By the end you can write a working lock in C11, show the exact interleaving that breaks a fake one, and recognize in a scheduler trace when a lock is burning CPU.

**What you already have**

- **Splitting a number into fields:** shifts and masks can pull several values out of one number; today's lock word holds only one value, free or held.
- **FIFO, Shortest-Job, and Round-Robin:** under Round-Robin, each runnable thread gets a time slice and is preempted (forced off the CPU) when the slice ends.
- **Invariants, critical sections, and mutexes:** a critical section is code that touches shared data and must have at most one thread inside it, and a mutex enforces that rule.
- **Shared memory and interleavings:** threads share variables, and their machine-level steps can mix in many orders.

**The new idea.** You have *used* a mutex. Now you will build a simple lock yourself, using:

| Term | Plain meaning |
| --- | --- |
| Test-and-set, compare-and-swap | Hardware-backed operations that look at a value and change it as **one indivisible step** |
| Spinlock | A lock whose waiter keeps retrying in a loop instead of sleeping |
| Spinning versus sleeping cost | CPU time burned by retrying, compared with the price of switching to another thread and back |

**When this procedure applies:** threads in one program share data, the critical section is very short, and the thread holding the lock (the **holder**) is very likely to be running right now.

> [!question] Entry Prediction  
> `locked` is 0 when free and 1 when held. Two threads call `lock()` at about the same time. Can both get in?
>
> 
>
```c
int locked = 0;

void lock(void) {
    while (locked == 1) { }   /* check: wait while held */
    locked = 1;               /* set: claim it */
}
void unlock(void) { locked = 0; }
```

> [!check]- Answer & Why  
> **Yes.** The check and the set are two separate steps. Both threads can check, both see 0, and only then does either one set the flag. Writing 1 a second time raises no error, so neither thread learns that the other got in.

---

### Conceptual Why + Worked Example

#### Step 1: Break the plain flag

Each thread runs `lock(); counter++; unlock();`. Start with `counter = 5`, so the correct result is 7. Remember that `counter++` is really load, add, store.

| Order | Thread T1 | Thread T2 | `locked` | `counter` |
| --- | --- | --- | --- | --- |
| 1 | loads `locked`, sees 0 |  | 0 | 5 |
| 2 | *timer preempts T1* | loads `locked`, sees 0 | 0 | 5 |
| 3 |  | stores `locked = 1` | 1 | 5 |
| 4 |  | loads `counter` (5) | 1 | 5 |
| 5 | stores `locked = 1` | *preempted* | 1 | 5 |
| 6 | loads `counter` (5) |  | 1 | 5 |
| 7 | stores 6 |  | 1 | 6 |
| 8 |  | stores 6 | 1 | **6** |

One increment vanished. At row 5, T1 acts on what it saw at row 1, which is now out of date. On two cores this can happen even without the timer, because both threads execute at once.

This code also contains a **data race**: two threads touch the same ordinary variable without protection, and at least one writes it. C11 then promises nothing about what the program does. The table shows just one failure you could get.

**Would an atomic variable fix it?** C11 offers types such as `atomic_int`, where each single load or store is safe and indivisible. But look at this:

```c
while (atomic_load(&locked) == 1) { }   /* indivisible check */
atomic_store(&locked, 1);               /* indivisible set   */
```

The data race on `locked` is gone, but rows 1, 2, 3 and 5 can still happen exactly as before. **Two indivisible steps do not add up to one indivisible step.** The check and the set must be a single operation.

#### Step 2: Fuse check and set with test-and-set

**Test-and-set** does this, with nothing able to slip in between:

```text
old = flag;          /* remember what was there  */
flag = true;         /* mark it as taken         */
return old;          /* report what you found    */
```

The returned value tells you whether you won:

- `false` means it was free, and you are now the holder.
- `true` means someone else holds it. You wrote `true` over `true`, so nothing changed, and you try again.

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Held : test-and-set returns false, caller becomes holder
    Held --> Held : test-and-set returns true, caller retries
    Held --> Free : holder clears the flag
```

#### Step 3: The complete spinlock

In C11 the type is `atomic_flag`. It has two states, set and clear.

```c
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

typedef struct { atomic_flag held; } spinlock_t;

static spinlock_t lk = { ATOMIC_FLAG_INIT };   /* starts clear (free) */
static long counter = 0;                       /* protected by lk     */

static void spin_lock(spinlock_t *l) {
    /* true = it was already held, so keep trying */
    while (atomic_flag_test_and_set(&l->held)) { }
}

static void spin_unlock(spinlock_t *l) {
    atomic_flag_clear(&l->held);               /* mark free */
}

static void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 1000000; i++) {
        spin_lock(&lk);
        counter++;                             /* critical section */
        spin_unlock(&lk);
    }
    return NULL;
}

int main(void) {
    pthread_t a, b;
    if (pthread_create(&a, NULL, worker, NULL) != 0) return 1;
    if (pthread_create(&b, NULL, worker, NULL) != 0) return 1;
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("%ld\n", counter);                  /* expected: 2000000 */
    return 0;
}
```

Build it with `gcc -std=c11 -Wall -Wextra -pthread spin.c -o spin`.

Why each part is there:

1. `ATOMIC_FLAG_INIT` gives the lock a known starting state: free.
2. The `while` loop has an empty body because the retry *is* the waiting.
3. `spin_unlock` needs only to clear the flag. The next test-and-set will then return `false` to exactly one caller.
4. `counter` can stay an ordinary `long` because every access happens while holding `lk`.

C11 also has `_explicit` versions of these operations with extra settings. Use the plain forms shown here; the settings belong to the next unit.

Now replay the attack, starting again at `counter = 5`:

| Order | T1 | T2 | Flag |
| --- | --- | --- | --- |
| 1 | test-and-set returns `false`, T1 wins |  | set |
| 2 | loads `counter` (5), then is preempted |  | set |
| 3 |  | test-and-set returns `true`, retries | set |
| 4 |  | test-and-set returns `true`, retries | set |
| 5 | runs again, stores 6, clears |  | clear |
| 6 |  | test-and-set returns `false`, T2 wins | set |
| 7 |  | loads 6, stores 7, clears | clear |

The result is 7. Notice rows 3 and 4: correct, but wasted work. Keep that in mind for Step 5.

#### Step 4: Compare-and-swap, the more general tool

**Compare-and-swap (CAS)** says: "change this value to `desired` only if it still equals `expected`." C11 calls it compare-exchange:

```c
atomic_compare_exchange_strong(&word, &expected, desired)
```

| Situation | What happens to `word` | What happens to `expected` | Returns |
| --- | --- | --- | --- |
| `word == expected` | becomes `desired` | unchanged | `true` |
| `word != expected` | unchanged | **overwritten with the current value of `word`** | `false` |

A lock built from it, with 0 for free and 1 for held:

```c
static atomic_int word = 0;

void cas_lock(void) {
    int expected = 0;                 /* I only take a free lock     */
    while (!atomic_compare_exchange_strong(&word, &expected, 1)) {
        expected = 0;                 /* failure overwrote it: reset */
    }
}
void cas_unlock(void) { atomic_store(&word, 0); }
```

Test-and-set always writes "taken". CAS writes only when the old value matches, and can store any value you choose, such as the holder's ID.

#### Step 5: Count the cost of spinning

A spinning thread is **running**, not blocked. The scheduler sees a thread using the CPU and charges it for that time.

A sleeping lock moves the waiter to a wait queue instead. That costs roughly two context switches: one away from the waiter and one back. Assume these round numbers (measure real ones on your own machine):

- Critical section: 100 ns
- Sleeping and resuming: about 10 µs in total
- Round-Robin time slice: 4 ms

**Case A: the holder is running on another core.** The waiter spins for about 100 ns or less. Sleeping would cost about 100 times as much. Spinning wins.

**Case B: one core, and the holder is preempted inside the critical section.** Suppose it needs just 1 µs more to finish. Threads 4101 (holder) and 4102 (waiter) share CPU 0:

```text
log:   11.999999  tid 4101 took the lock
trace: [000] 12.000000 sched_switch: prev_pid=4101 prev_state=R ==> next_pid=4102
trace: [000] 12.004000 sched_switch: prev_pid=4102 prev_state=R ==> next_pid=4101
log:   12.004001  tid 4101 unlocked
```

(Trace fields are trimmed for readability.)

| Time (s) | Who is on the CPU | Useful work? |
| --- | --- | --- |
| 12.000000 to 12.004000 | 4102, spinning | None. The only thread that can free the lock is waiting for this CPU. |
| 12.004000 to 12.004001 | 4101 | Finishes and unlocks |

The waiter burned $4000\ \mu s$. Sleeping would have cost about $10\ \mu s$ of switching, so spinning was $4000 / 10 = 400$ times more expensive. With three spinning waiters ahead of the holder in the queue, the waste becomes $3 \times 4 = 12$ ms.

This resembles the convoy effect from scheduling: one delayed thread makes everyone behind it wait.

**Reading the evidence**

- `prev_state=R` for the holder means it was preempted while still runnable. It did not choose to sleep.
- A spin loop like this makes no system calls, so `strace` shows nothing while it spins.
- The trace alone does not prove spinning. You also need the source code, or other evidence of what 4102 was executing.

**Optional experiment:** run `time ./spin`, then `time taskset -c 0 ./spin` (`taskset -c 0` restricts the program to CPU 0). Compare CPU time, and repeat with more threads, updating the expected count. Results vary with how often preemption lands inside the critical section.

---

### Faded Example

This lock stores the holder's ID, so that a thread that is not the holder cannot unlock it. IDs are positive and unique; 0 means free.

> [!question] Fill blanks A to E, then answer F
>
> 
>
```c
static atomic_int owner = 0;

void owner_lock(int my_id) {
    int expected = __A__;
    while (!atomic_compare_exchange_strong(&owner, &expected, __B__)) {
        __C__;
    }
}

int owner_unlock(int my_id) {   /* 1 = unlocked, 0 = not yours */
    int expected = __D__;
    return atomic_compare_exchange_strong(&owner, &expected, __E__);
}
```
>
> **F.** Delete line C. Thread 1 holds the lock and thread 2 calls `owner_lock(2)`. Trace the first two attempts.

> [!check]- Answer & Why
>
> - **A = `0`**: you may take the lock only if it is free.
> - **B = `my_id`**: winning records who holds it, in the same indivisible step.
> - **C = `expected = 0`**: a failed attempt replaced `expected` with the holder's ID.
> - **D = `my_id`**: unlock only if you are the recorded holder.
> - **E = `0`**: mark it free.
>
> **F.**
>
| Attempt | `expected` going in | `owner` | Outcome |
| --- | --- | --- | --- |
| 1 | 0 | 1 | Fails, and `expected` becomes 1 |
| 2 | 1 | 1 | **Succeeds**, and `owner` becomes 2 |
>
> Thread 2 has taken a lock that thread 1 still holds. The atomic operation did exactly what it was asked; the request was wrong.

---

### Boundary Conditions & Failure Modes

A spinlock can be **correct** (one holder at a time) and still behave very badly.

| Condition | What goes wrong | Better choice |
| --- | --- | --- |
| More runnable threads than available cores | A preempted holder leaves waiters burning slices | Sleeping mutex |
| All threads pinned to one CPU | While a waiter spins there, the holder cannot run | Sleeping mutex |
| Long critical section, or one that may block (for example on file I/O) | Waiters spin for the whole duration | Sleeping mutex |
| cgroup CPU quota | Spinning uses up quota, which can get the holder throttled too | Sleeping mutex |
| High-priority `SCHED_FIFO` spinner on the holder's CPU | The lower-priority holder may never run, or only in a small share the kernel reserves as a safeguard | Do not spin here |
| Same thread locks twice | It waits for itself forever | Fix the code path |
| Heavy competition | No waiting line: one thread can lose repeatedly and be starved | A lock designed for fairness |

Two further limits:

- `atomic_flag_clear` does not check ownership. Any thread can clear the flag and break the lock.
- The Linux kernel uses spinlocks internally because it can control preemption around them. Ordinary user-space code cannot simply forbid the scheduler from preempting a holder.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: open the log exactly once  
> Several threads run this. `open_log()` must be called only once.
>
> 
>
```c
static atomic_int claimed = 0;

void maybe_open(void) {
    if (atomic_load(&claimed) == 0) {
        atomic_store(&claimed, 1);
        open_log();
    }
}
```
>
> (a) Write an interleaving that calls `open_log()` twice.  
> (b) Rewrite the function using one atomic read-and-change operation.  
> (c) After your fix, may a losing thread safely assume the log is already open?

> [!check]- Answer & Why  
> **(a)** T1 loads 0. T2 loads 0. T1 stores 1 and calls `open_log()`. T2 stores 1 and calls `open_log()`. Each load and store is indivisible, but the gap between them is open.
>
> **(b)**
>
> 
>
```c
void maybe_open(void) {
    int expected = 0;
    if (atomic_compare_exchange_strong(&claimed, &expected, 1)) {
        open_log();
    }
}
```
>
> Only one caller can change 0 to 1. No loop or reset is needed because losers do not retry. An `atomic_flag` with `if (!atomic_flag_test_and_set(&flag))` is equally good.
>
> **(c) No.** `claimed == 1` means someone has *taken the job*, not finished it. The winner may still be inside `open_log()`. To make others wait, you need a lock held around the whole opening step, with the "is it open?" check made under that lock.

> [!question] 2. Transfer: diagnose the trace  
> Threads 5001, 5002 and 5003 are pinned to CPU 2 and use `spin_lock`. The critical section needs 50 µs of CPU time. Ignore switch overhead.
>
> 
>
```text
log:   20.000000  tid 5001 took the lock
trace: [002] 20.000020 sched_switch: prev_pid=5001 prev_state=R ==> next_pid=5002
trace: [002] 20.003020 sched_switch: prev_pid=5002 prev_state=R ==> next_pid=5003
trace: [002] 20.006020 sched_switch: prev_pid=5003 prev_state=R ==> next_pid=5001
```
>
> Both 5002 and 5003 call `spin_lock` as soon as they run.
>
> (a) When does 5001 unlock, and how long was the lock held?  
> (b) How much CPU time was wasted?  
> (c) Was 5001 blocked?  
> (d) How would the trace likely differ with a sleeping mutex?  
> (e) Would three free cores, one per thread, remove the need to consider this problem?

> [!check]- Answer & Why  
> **(a)** 5001 ran for 20 µs, so it needs 30 µs more. It resumes at 20.006020 and unlocks at **20.006050**. The lock was held for 6.050 ms instead of 50 µs, which is $6050 / 50 = 121$ times longer.
>
> **(b)** 5002 and 5003 each spun for 3 ms, so **6 ms** of CPU time was wasted.
>
> **(c) No.** `prev_state=R` shows it was runnable. It was waiting for the CPU, not for an event.
>
> **(d)** A waiter that goes to sleep would leave the CPU quickly with `prev_state=S`, well before its slice ends. That returns the CPU to 5001 much sooner.
>
> **(e)** It greatly reduces the risk, because all three can run at once and waits are usually short. It does not guarantee it: other programs, interrupts or a CPU quota can still stop the holder while waiters spin.

---

### Retention Anchors

**Decision triggers**

| When you see | Think |
| --- | --- |
| `if` or `while` on a shared flag, followed by a separate write | Broken lock: there is a gap |
| A CAS retry loop | Is `expected` reset after every failure? |
| Very short section, holder running on another core | Spinning can pay off |
| Holder can be preempted or can block | Prefer a sleeping mutex |
| High CPU use, little progress, quiet `strace` | Suspect spinning, then confirm in the code |

**Invariant:** between one unlock and the next, at most one thread is told "you got it".

**Error traps**

- "I check, then set, so it is locked." Another thread can act between the two.
- "I made the flag atomic, so it is fixed." Separate atomic operations still leave a gap.
- "The lock is correct, so it is efficient." A correct spinlock can waste whole time slices.

**One-line model:** *take the lock in one indivisible step, and remember that spinning helps only if the holder can make progress while you spin.*
