## Futexes: Sleep Only When Contended

### Advance Organizer

**Where you are.** Chapter 5 asks how threads share data safely. In the previous units you built a lock from atomic instructions and learned why acquire and release ordering matter. This unit makes that lock *sleep* instead of burn CPU, and it explains why that is harder than it sounds.

**Three refreshers you will use.**

- *Crossing into the kernel (ch01.it01):* a system call is a trap into kernel mode and a return, which costs far more than an ordinary instruction.
- *Task states (ch01.it03):* a thread that cannot proceed is **blocked** on a wait queue, and when the thing it waits for happens it becomes **runnable**, not running. It still has to be picked by the scheduler.
- *Memory ordering (ch05.it04):* a lock is taken with an *acquire* operation and released with a *release* operation, so the critical section's memory accesses stay inside the lock.

**The problem.** A spinlock (ch05.it03) makes a waiter loop on compare-and-swap, burning a core while the holder may not even be running. Sleeping is better, but only the kernel can block and wake threads, and the kernel cannot see your lock variable. Calling the kernel on every lock operation would be slow, because most locks are free most of the time.

**Three new terms.**

- **Uncontended fast path:** the route taken when no other thread is in the way. For a lock, that is one atomic instruction in user mode and zero system calls. *Contended* means another thread holds the lock or is waiting for it.
- **Futex wait with expected-value check:** `futex_wait(addr, expected)` asks the kernel to put the caller to sleep on a wait queue tied to the address `addr` (a 4-byte integer in user memory), but **only if** `*addr` still equals `expected`. Otherwise it returns immediately with the error `EAGAIN` ("try again").
- **Futex wake:** `futex_wake(addr, n)` makes up to `n` sleepers on that address runnable and returns how many it woke.

A *futex* ("fast userspace mutex") is therefore not a lock. It is a kernel wait queue keyed by an address, and the lock logic stays in user space.

---

> [!question] Entry Prediction  
> One thread, no other threads, calls `pthread_mutex_lock` then `pthread_mutex_unlock` 1,000,000 times. You run it under `strace -f -c -e trace=futex`, which counts futex system calls. Commit before opening the answer.
>
> **(a)** About how many futex calls: 0, about 1, or about 2,000,000?  
> **(b)** Suppose a thread that finds the lock held runs `if (word == 1) sleep();`, where `sleep` is some call that blocks it on a wait queue. In one sentence, what could go wrong?

> [!check]- Answer & Why  
> **(a) Zero.** I measured this: glibc's mutex, one thread, 1,000,000 lock/unlock pairs, and `strace` reported no futex calls at all. With nothing in the way, lock is one compare-and-swap and unlock is one store, both in user mode. The kernel never learns the lock exists.
>
> **(b)** The check and the sleep are two separate steps. In between, the holder can store 0 and call wake. The wake finds an empty queue and does nothing. Then the first thread goes to sleep on a lock that is already free, and no wake is coming. The fix is to make the *kernel* perform the check, which is what `expected` does.

### Concrete-to-Abstract Model

#### Concrete case 1: the uncontended path

A thread runs compare-and-swap on the lock word, changing it from 0 ("free") to 1 ("held"). It succeeds, so the thread owns the lock with no system call. Unlock stores 0 back.

#### Concrete case 2: a contended trace

Threads A, B and C share a lock word, `word`, which starts at 0. The kernel's wait queue for `word` starts empty.

| Step | Who | Action | `word` after | Wait queue | Thread states |
| --- | --- | --- | --- | --- | --- |
| 1 | A | CAS 0→1 succeeds (fast path) | 1 | empty | A running, holds |
| 2 | B | CAS fails (word is 1). Calls `futex_wait(word, 1)`. Kernel sees 1 = 1, so it enqueues B | 1 | [B] | B **blocked** |
| 3 | A | stores 0 (release) | 0 | [B] | B still blocked |
| 4 | A | `futex_wake(word, 1)` returns 1 | 0 | empty | B **runnable**, not yet running |
| 5 | C | CAS 0→1 succeeds before B is scheduled | 1 | empty | C holds. B waits for a core |
| 6 | B | scheduled; wait returns 0. B retries CAS and fails. Calls `futex_wait(word, 1)`: 1 = 1, so it sleeps again | 1 | [B] | B blocked |
| 7 | C | stores 0, then wakes | 0 | empty | B runnable |
| 8 | B | retries CAS and succeeds | 1 | empty | B holds |

Step 5 is the important one. The wake in step 4 did **not** give B the lock. It only made B runnable, and C took the lock in the gap before B ran.

#### Structure

```mermaid
flowchart TD
  L["lock(): CAS word 0 to 1"] -->|"success"| H["Holder. No syscall: fast path"]
  L -->|"fail: word is 1"| W["futex_wait(word, expected = 1)"]
  W --> K{"Kernel, one step against any wake on this address: is word still 1?"}
  K -->|"no: unlock already stored 0"| E["return EAGAIN. Do not sleep"]
  K -->|"yes"| Q["enqueue on this address's queue. Thread BLOCKED"]
  Q -->|"unlock calls futex_wake"| R["thread RUNNABLE. wait returns 0"]
  E --> T["retry CAS"]
  R --> T
  T --> L
```

#### The rules that make it safe

1. **The lock state lives only in `word`.** The kernel keeps only a queue of sleepers per address.
2. **`futex_wait(addr, expected)` checks and enqueues as one step relative to any wake on the same address.** The kernel serializes the two with a lock of its own.
3. **The waker changes `word` first and wakes second.**

**Two-case argument.** Say B decides to sleep and A unlocks at about the same time.

- If A's store to `word` is visible when the kernel runs B's check, the check sees 0, not 1. B gets `EAGAIN` and never sleeps.
- Otherwise B's check and enqueue finish before A's wake runs, so the wake finds B in the queue.

There is no third order. The wake cannot land between B's check and B's enqueue.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a toy futex mutex

I compiled and ran this with 4 threads × 200,000 increments, and the counter came out exact.

```c
#include <stdatomic.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/futex.h>

typedef struct { atomic_int word; } mutex_t;      // 0 = free, 1 = held

static long futex(atomic_int *a, int op, int v) {
    return syscall(SYS_futex, a, op, v, NULL, NULL, 0);
}
static int try_take(mutex_t *m) {                 // CAS 0 -> 1, acquire ordering
    int e = 0;
    return atomic_compare_exchange_strong_explicit(
        &m->word, &e, 1, memory_order_acquire, memory_order_relaxed);
}
void lock(mutex_t *m) {
    if (try_take(m)) return;                      // (1) fast path: no syscall
    for (;;) {                                    // (2) contended path
        futex(&m->word, FUTEX_WAIT_PRIVATE, 1);   // (3) sleep only if word is still 1
        if (try_take(m)) return;                  // (4) woken or refused: look again
    }
}
void unlock(mutex_t *m) {
    atomic_store_explicit(&m->word, 0, memory_order_release);  // (5) change word first
    futex(&m->word, FUTEX_WAKE_PRIVATE, 1);                    // (6) then wake one
}
```

**Why each line is there.**

- **(1)** is the uncontended fast path. Most calls end here, and the kernel is never involved.
- **(3)** passes `1` as `expected` because "I saw it held" is the only reason to sleep. If the word has changed, the kernel refuses.
- **(4)** is a retry because a return from `futex_wait` means only "something happened". It could be a wake, an `EAGAIN` refusal, or a signal (`EINTR`). Step 5 of the trace showed that even a real wake does not give you the lock.
- **(5) before (6)** is rule 3. A sleeper whose check runs after the wake finds the word already 0.

**Replaying the dangerous interleaving.** B's CAS fails at (1). Before B reaches (3), A runs (5) and (6): `word` becomes 0 and the wake finds an empty queue, so it returns 0. B now calls `futex_wait(word, 1)`. The kernel reads `word` and finds 0, not 1. It returns `EAGAIN` and B does not sleep. At (4) B's CAS succeeds.

**Measured cost** (`strace -c -f`, authoring sandbox; strace slows the program and changes how often threads collide, so these counts are illustrative only):

| Program | Lock/unlock pairs | futex calls |
| --- | --- | --- |
| glibc `pthread_mutex`, 1 thread | 1,000,000 | 0 |
| Toy mutex above, 1 thread | 200,000 | about 200,001 (one wake per unlock) |
| Toy mutex above, 4 threads | 800,000 | 800,342 (about 800,000 wakes, a few hundred waits) |

**Honest limit of the toy.** Its `lock` has a fast path, but its `unlock` always makes a wake call, even when nobody is waiting. That is why it makes about one system call per pair, while glibc makes none. Production mutexes record "someone may be waiting" in the lock word so unlock can skip the wake. Doing that safely is subtle, and it is the design problem of the next unit.

#### Faded step

> [!question] Fill in the trace  
> Start: A holds the lock (`word` = 1). B and D have both slept via `futex_wait(word, 1)`, so the queue is [B, D].
>
> 1. A runs `unlock`. Call the sleeper the kernel wakes **X**. What is `word`, and what is in the queue?
> 2. Before X runs, a new thread C does CAS 0→1 and succeeds. What is `word`?
> 3. X is scheduled. What does X do at line (4), then at line (3)? What is the queue afterward?
> 4. Does the remaining sleeper ever get woken? Justify.

> [!check]- Answer & Why
>
> 1. `word` = 0. The queue holds one sleeper, because `futex_wake(word, 1)` woke exactly one. X is **runnable**, not holding the lock.
> 2. `word` = 1. C holds the lock because it got to the word first.
> 3. At (4) X's CAS fails because `word` is 1. X loops to (3) and calls `futex_wait(word, 1)`. The kernel sees 1 = 1 and enqueues X. The queue again has two sleepers.
> 4. Yes. Each sleeper is in the queue only because a holder existed when it slept, and every holder's `unlock` wakes one sleeper. When C unlocks, one sleeper becomes runnable and retries. Each pass wakes one thread and some thread eventually holds the lock, so no sleeper is stranded. This is not fair, though: X lost its turn to C, and nothing in this design promises who goes next.

#### Misconception repair

**Belief 1: "Every pthread mutex operation is a system call."**

- *Evidence against:* 1,000,000 uncontended lock/unlock pairs produced zero futex calls under `strace`.
- *Mechanism:* the lock word is ordinary user memory. Lock is a compare-and-swap and unlock is a store. A system call happens only when a thread must sleep or wake a sleeper.
- *Boundary:* contention is where the kernel gets involved, and in the toy above unlock calls wake unconditionally.

**Belief 2: "A futex wake hands the lock to the thread it wakes."**

- *Evidence against:* trace steps 4 to 6, where C took the lock between B's wake and B's first instruction.
- *Mechanism:* wake moves a thread from blocked to runnable. It does not touch the lock word. Ownership is decided by whoever wins the next CAS, so a woken thread must retry.
- *Boundary:* **priority-inheritance futexes differ.** A mutex created with `PTHREAD_PRIO_INHERIT` uses `FUTEX_LOCK_PI` and `FUTEX_UNLOCK_PI`. Its word holds the owner's thread ID, so the kernel knows who owns it and can raise a low-priority holder to the priority of a waiting real-time thread. On unlock the kernel picks the top waiter and writes that thread's ID into the word, so ownership is passed in the kernel instead of raced for. Everything above describes ordinary futex wake.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Read a trace  
> `strace -f` on a program using the toy mutex shows this line:
>
> `[pid 4012] futex(0x5581e0, FUTEX_WAIT_PRIVATE, 1, NULL) = -1 EAGAIN (Resource temporarily unavailable)`
>
> (a) What happened? (b) Is it a bug? (c) What does thread 4012 do next?

> [!check]- Answer & Why  
> (a) Thread 4012 saw the lock held and called `futex_wait` with expected value 1. By the time the kernel read the word it was no longer 1, so the holder had already unlocked. The kernel refused to sleep. (b) It is not a bug. It is the expected-value check closing the gap between deciding to sleep and sleeping. (c) It returns to the retry step and runs the compare-and-swap again, which will probably succeed.

> [!question] Exit Check 2: Transfer to a different problem  
> A main thread prepares data, then sets a flag `ready` from 0 to 1. Several worker threads must not touch the data until `ready` is 1, and they should sleep rather than spin. Using only `futex_wait(addr, expected)`, `futex_wake(addr, n)` (passing `n = INT_MAX` wakes every sleeper) and atomic loads and stores, write (a) the worker code and (b) the main thread's release code. Then explain (c) what happens if main sets `ready` *before* a worker starts waiting, and (d) which acquire/release pairing the data needs.

> [!check]- Answer & Why
>
> 
>
```c
// worker
while (atomic_load_explicit(&ready, memory_order_acquire) == 0)
    futex(&ready, FUTEX_WAIT_PRIVATE, 0);      // sleep only if still 0
// ... use the data ...

// main
// ... prepare the data ...
atomic_store_explicit(&ready, 1, memory_order_release);   // change word first
futex(&ready, FUTEX_WAKE_PRIVATE, INT_MAX);               // then wake everyone
```
>
> (a, b) The expected value is 0 because "not ready yet" is the only reason to sleep. Main changes the word first and wakes second, as in rule 3.  
> (c) A worker that loads 1 never calls wait. A worker that loaded 0 just before main's store gets `EAGAIN` from the kernel, because the word is now 1, and its next load sees 1. Neither sleeps forever, by the same two-case argument.  
> (d) Main's release store pairs with the worker's acquire load. A worker that sees `ready == 1` is therefore guaranteed to see the prepared data.

### Retention Anchors

**Core primitives**

- `futex_wait(addr, expected)`: sleep on the queue for `addr` only if `*addr == expected`. Otherwise return `EAGAIN` at once.
- `futex_wake(addr, n)`: make up to `n` sleepers runnable and return how many it woke.
- Uncontended fast path: one CAS to lock and no system call.

**Causal edges**

- Kernel check and enqueue form one step against any wake on that address, so a wake cannot slip between deciding to sleep and sleeping.
- Waker changes the word first, then wakes, so a late sleeper sees the new value and refuses to sleep.
- Wake only makes a thread runnable, so a woken thread must retry the CAS, and other threads may take the lock first.
- Sleeping only under contention avoids both the spinlock's wasted CPU and a system call on every lock operation.

**Boundary conditions**

- The toy `unlock` always calls wake, so it makes one system call per pair even without waiters. Removing that call safely needs more information in the lock word, which is the next unit's work.
- `futex_wait` can return for reasons other than a wake (for example `EINTR` from a signal), so a return never means "the lock is mine".
- Nothing here promises fairness or who wakes first.
- Priority-inheritance futexes (`FUTEX_LOCK_PI`) store the owner's thread ID and pass ownership in the kernel on unlock, so the "wake means retry" rule does not apply to them.

**Next:** ch05.it06 asks you to write and defend a futex mutex unaided.
