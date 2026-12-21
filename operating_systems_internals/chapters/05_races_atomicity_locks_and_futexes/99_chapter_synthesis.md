## Chapter 5 Synthesis: Races, Atomicity, Locks, and Futexes

This chapter is one story told in six steps. Threads share data, so their steps interleave. Interleaving can break an update, so we protect the data with a lock. The lock must itself be taken atomically. A spinning lock wastes CPU, so we sleep with a futex. Every one of these steps depends on memory ordering to make the holder's writes visible.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Shared data and two or more threads"] --> B["Interleavings: any legal order of the steps"]
  B --> C["Read-modify-write splits into load, add, store"]
  C --> D["Race: lost update"]
  D --> E["Fix idea: write the invariant, define a critical section"]
  E --> F["Mutex: one holder at a time, every access path uses it"]
  F --> G["The lock itself must be taken in ONE indivisible step"]
  G --> H["Atomic CAS or exchange"]
  H --> I["Spinlock: correct, but waiting burns CPU"]
  I --> J["Holder preempted or blocked: wasted time slices"]
  J --> K["Futex: sleep only when contended"]
  K --> L["Lock word 0, 1, 2 with invariants I1 and I2"]
  F --> M["Memory ordering: unlock is release, lock is acquire"]
  H --> M
  L --> M
  M --> N["Holder's writes are visible to the next holder"]
  L --> O["Correct futex mutex"]
  N --> O
```

**How to read it:** follow the top chain for *why* each tool exists. Each box exists because the box above it is not enough on its own. The memory-ordering box on the right is the odd one out. It is not a later step but a requirement on every lock in the chain.

### Side-by-Side Discrimination Table

| Pair | Option A | Option B | Choose A when... | Choose B when... | Typical failure |
| --- | --- | --- | --- | --- | --- |
| Check-then-set vs CAS | `if (!flag) flag = 1;` (two steps) | `CAS(flag, 0 → 1)` (one step) | Never for a lock. | Always, for taking a lock. | A: another thread acts in the gap, so two threads both "got it". B: forgetting to reset `expected` after a failed CAS. |
| Spinlock vs sleeping mutex | Spin on an atomic | Sleep until woken | The section is very short and the holder is running on another core. | The holder can be preempted or can block. | A: high CPU, little progress, quiet `strace`. B: needless system calls if every lock call enters the kernel. |
| Plain sleeping lock vs futex mutex | Kernel call on every lock and unlock | One CAS when uncontended, kernel only when contended | You need to understand or audit the design. | Never write your own for production. Use `pthread_mutex`. | A hand-built futex lock can strand a sleeper. |
| Atomic vs ordered | `relaxed` atomic: no tearing | `release` store / `acquire` load: creates a happens-before arrow | You only need a count and nothing else depends on it. | Other data must be visible along with the flag or lock word. | A: reader sees the flag but stale data. B: nothing, apart from some cost. |
| `volatile` vs atomic vs mutex | `volatile`: compiler must not cache that one variable | Atomic or mutex | Never for thread safety. | Atomic for one word, mutex for several fields that must agree. | A: still races and orders nothing else. |
| Wake vs lock acquired | `futex_wait` returns | CAS succeeds | Neither: a return never means the lock is yours. | Only a successful CAS or exchange means you hold the lock. | Treating a return from `futex_wait` as "I own it". Returns can come from `EINTR`, `EAGAIN`, or a wake after which someone else won. |
| Retry writes 1 vs retry writes 2 | After waking, set word to 1 | After waking, set word to 2 | Never in this design. | Always: a woken thread must assume others may still sleep. | A: strands a second sleeper. B: occasionally one extra wake call, which is cheap. |

### Interleaved Practice Set

> [!question] **Problem 1: "One core, so it's safe"**  
> A teammate says: "Our server runs on one core, so `total++` can't race." Later they add a mutex inside `add_sale()`, but a separate `print_report()` reads `total` and `count` with no lock. `total` and `count` must always agree (the average is `total / count`).  
> (a) Is the teammate's one-core claim correct? (b) Name two things still wrong after the mutex was added. (c) What is the invariant, and where must it be true?

> [!check]- Answer & Why  
> (a) No. One core does not remove races. The scheduler can switch threads between the load and the store, so the lost update can still happen.  
> (b) First, `print_report()` is another access path to the same data that does not use the mutex, so the mutex protects nothing for it. Second, `total` and `count` are two fields that must agree, and the reader can run between the two updates and see them disagree.  
> (c) The invariant is "`total` equals the sum of all sales and `count` equals the number of sales". It must be true whenever the mutex is free. `print_report()` must lock before its first read and unlock after its last. Every exit path must unlock.  
> **Sentence to keep:** a mutex protects data only if every access path uses the same mutex.

> [!question] **Problem 2: The "atomic" lock that still fails**
>
> 
>
```c
atomic_int flag = 0;
void lock()   { while (atomic_load(&flag) == 1) { }  atomic_store(&flag, 1); }
void unlock() { atomic_store(&flag, 0); }
```
>
> (a) Why can two threads both enter the critical section? (b) Write the one-line fix for `lock`. (c) After the fix, a stress test shows the program using 100% of two cores while most of the work stalls, and `strace` shows almost nothing. What is the likely cause, and what would you change?

> [!check]- Answer & Why  
> (a) Both threads can read `flag == 0` before either stores 1. Each load and each store is atomic, but the *pair* is not, so there is a gap. Making the flag atomic did not remove the gap.  
> (b) Take the lock in one step, for example `int e; do { e = 0; } while (!atomic_compare_exchange_weak(&flag, &e, 1));`. `expected` is reset to 0 on every retry because a failed CAS overwrites it with the current value.  
> (c) The likely cause is spinning. A holder that is preempted or blocked cannot finish while the waiters burn their time slices. `strace` is quiet because spinning makes no system calls. Confirm in the code, then switch to a sleeping lock, such as `pthread_mutex`, or a futex-based design. Spinning only pays off when the holder is running on another core and the section is very short.

> [!question] **Problem 3: Three threads, one stranded**  
> Lock word: 0 = free, 1 = locked with no known sleepers, 2 = locked and someone may be asleep. A student's `lock` is: try CAS 0 → 1. If that fails, mark the word 2 and `futex_wait(word, 2)`. After waking, **set the word to 1 and try again**. `unlock` exchanges the word with 0 and calls `futex_wake(word, 1)` only if the old value was 2.  
> Thread A holds the lock. B and C both try to lock and go to sleep. Trace what happens next, and say why a 2-thread test would never catch it.

> [!check]- Answer & Why
>
> 1. A holds the lock with word = 1. B fails, sets word to 2 and sleeps. C sees 2 and also sleeps.
> 2. A unlocks. The exchange returns the old value 2, so A wakes one sleeper, say B. The word is now 0.
> 3. B retries and, per the student's design, writes 1 and gets the lock. The word now says "no known sleepers", but C is still asleep.
> 4. B unlocks. The old value is 1, so B calls no wake. C sleeps forever.
>
> The bug is **I2 being violated**: someone is asleep, but the word is 1 and no wake is coming. With only two threads there is never a second sleeper, so a 2-thread test passes. **Fix:** a woken thread writes **2** when it retries. This over-claims at worst, which costs one extra wake call but never strands a sleeper. Over-claiming is the safe direction of error.

> [!question] **Problem 4: Works on my laptop, breaks on the ARM board**  
> A hand-written futex mutex uses `memory_order_relaxed` for every atomic operation. All tests pass on an x86-64 laptop. On an ARM board, the thread that gets the lock sometimes reads the *old* value of a shared struct that the previous holder updated just before unlocking.  
> (a) What is missing? (b) Which operations need which ordering? (c) Does `futex_wake` fix it?

> [!check]- Answer & Why  
> (a) Ordering. Relaxed atomics prevent tearing but create no happens-before arrow, so the previous holder's writes need not be visible to the next holder. x86-64 hides the problem with a stronger hardware ordering, while ARM reorders more.  
> (b) A successful lock operation (the CAS or exchange that takes the lock) needs **acquire**. The unlock exchange needs **release**. Together they give the same arrow as `pthread_mutex_unlock` followed by `pthread_mutex_lock`.  
> (c) No. The ordering must come from the atomic operations on the lock word. A wake only makes a thread runnable, and the woken thread still has to win the lock with an acquiring operation. Passing tests on one machine is not proof of correctness.

### Novel Transfer Challenge

> [!question] **A one-shot "start gate"**  
> Worker threads must not begin processing until a loader thread has finished filling a shared `config` struct. You are asked to build a *gate* with a single word `open`, initially 0.
>
> - `gate_wait()` is called by many workers.
> - `gate_open()` is called once by the loader.
>
> Design both functions using only an atomic load/store and `futex_wait` / `futex_wake`. Then answer:  
> (a) Why does `gate_wait` need a loop? (b) Why must the loader set `open` *before* waking? (c) What memory orderings are needed, and on which operations? (d) Why can you use `futex_wake(&open, INT_MAX)` here, but would not do the same in a mutex's `unlock`? (e) Do you need CAS?

> [!check]- Answer & Why  
> **Design:**
>
> 
>
```c
void gate_wait(void) {
    while (atomic_load_explicit(&open, memory_order_acquire) == 0)
        futex_wait(&open, 0);          // sleep only if still 0
}
void gate_open(void) {
    // fill config first, then:
    atomic_store_explicit(&open, 1, memory_order_release);
    futex_wake(&open, INT_MAX);        // wake every waiter
}
```
>
> (a) `futex_wait` can return for reasons other than a wake (for example `EINTR`), so a return never means the gate is open. The loop re-checks the word after every return.  
> (b) The kernel's check-and-sleep is one step against any wake on that address. If the loader changes the word first, a worker arriving late sees 1, and `futex_wait(&open, 0)` returns at once with `EAGAIN` instead of sleeping. If the loader woke first, a worker could check 0, then miss the wake, then sleep forever.  
> (c) The loader's `store` is **release**. Each worker's `load` is **acquire**. That arrow carries the loader's earlier writes to `config` to every worker's later reads. With `relaxed`, a worker could see `open == 1` and still read a half-filled `config`, especially on ARM.  
> (d) A gate is not exclusive. Once open, *all* waiters may proceed together, so waking everyone is correct. A mutex lets only one thread in, so waking everyone would just have all but one go back to sleep. A mutex's unlock should wake one sleeper, and that sleeper must retry because another thread may win the lock first.  
> (e) No. Only one thread ever writes the word, and only once (0 → 1), so a plain atomic store is enough. CAS is for cases where several threads compete to change the word.
>
> **Chapter ideas reused:** the invariant ("`open == 1` implies `config` is complete"), release/acquire, the futex's check-and-sleep step, the rule "wait only on the value you saw", and the rule that a return from wait is never proof.
