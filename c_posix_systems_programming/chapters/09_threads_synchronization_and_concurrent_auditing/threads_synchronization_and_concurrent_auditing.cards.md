---
deck: Learning::c_posix_systems_programming
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / pthreads] Contrast `fork` and `pthread_create` for a global variable `counter`: what does the new execution context see?
A: `fork` gives the child its own copy of `counter`; a new thread shares the one `counter` with its creator.
Extra: Threads share the address space (globals, heap, fd table); only `fork` copies it.

---

Q: [Ch9 / pthreads] Why is passing `&i` of a loop variable to `pthread_create` unsafe?
A: `i` is one slot that the loop keeps mutating, and the thread may read it later, after the value changed or the frame is gone.
Extra: `pthread_create` can return before the thread reads its argument, so the pointee must outlive the thread's last use.

---

Q: [Ch9 / pthreads] You must pass each of N threads its own argument. What pattern avoids both sharing and dangling?
A: Allocate one heap block per thread, pass its pointer, and have a single designated owner free it.
Extra: One block per thread means no sharing, and one owner means no double free or use-after-free.

---

Q: [Ch9 / pthreads] How do you detect failure of `pthread_create`, and why can't you check `errno`?
A: It returns `0` on success or an error number directly; the return value is the error code.
Extra: The pthread functions report errors through their return value, not through `errno`.

---

Q: [Ch9 / pthreads] What does `pthread_join(tid, &ret)` do beyond waiting, and what type is `ret`?
A: It also collects the thread function's `void *` return value, through a `void **` out-parameter.
Extra: Joining also releases the thread's resources; a thread never joined nor detached leaks them.

---

Q: [Ch9 / pthreads] Transfer: `main` starts workers, then returns without joining. What happens to the workers?
A: They are killed, because `main` returning ends the whole process and every thread in it.
Extra: Worker output may be cut off or never appear; `pthread_join` is what makes `main` wait.

---

Q: [Ch9 / Data races] Why does `counter++` from two threads lose updates even though it is one C statement?
A: It compiles to load, add, store, and a thread's register snapshot goes stale if another thread stores between its load and store.
Extra: Shared memory plus private registers plus no ordering produces lost updates.

---

Q: [Ch9 / Data races] Define a data race in C11 and state the consequence.
A: Two conflicting accesses (same location, at least one a write) in different threads with no ordering between them; for non-atomic objects this is undefined behavior.
Extra: UB lets the optimizer assume the race never happens, so any outcome is permitted.

---

Q: [Ch9 / Data races] Contrast "a data race returns a stale value" with what the C standard actually permits.
A: The standard permits anything: the compiler may hoist loads, drop stores, or tear values, so the program as a whole has no defined behavior.
Extra: Staleness is only one symptom of a race; undefined behavior is the actual rule.

---

Q: [Ch9 / Data races] Why is `add [mem], 1` still not a safe counter increment across cores?
A: Without a `lock` prefix, the instruction is still a read-modify-write that another core can interleave with.
Extra: One instruction is not one atomic step; atomicity must be requested explicitly.

---

Q: [Ch9 / Data races] Your racy counter printed the right total in ten runs. What can you conclude?
A: Nothing about correctness; one wrong total proves a bug, but clean runs prove nothing.
Extra: Races depend on timing and can hide for long stretches.

---

Q: [Ch9 / Data races] Why is a read of `counter` in `main` after `pthread_join` not a race with the workers' writes?
A: `pthread_create` and `pthread_join` establish ordering, so accesses before create or after join are ordered with the thread's accesses.
Extra: Join makes the thread's writes happen-before whatever follows the join.

---

Q: [Ch9 / Mutexes] A mutex guards a log buffer, but one function reads `n` without locking. Why is the protection broken?
A: A lock only excludes threads that also ask for it, so the unlocked reader can race with a locked writer.
Extra: Protection holds only if every access, including later-written code, takes the lock.

---

Q: [Ch9 / Mutexes] What is an invariant relative to a critical section?
A: A condition that is true when you acquire the lock, may be false inside, and must be true again before you unlock.
Extra: Restoring it before every unlock guarantees each later holder sees a consistent state.

---

Q: [Ch9 / Mutexes] Why must `if (n >= LOG_CAP)` and the write that follows sit in the same critical section?
A: Otherwise another thread can fill the buffer between the check and the write, so the check is stale when acted on.
Extra: A check followed by an action is a compound operation that must be atomic with respect to the lock.

---

Q: [Ch9 / Mutexes] A function has `return -1;` between `pthread_mutex_lock` and `unlock`. What goes wrong?
A: The mutex is never released, so every other thread that needs it blocks forever.
Extra: Use a single-exit pattern so every path reaches the unlock.

---

Q: [Ch9 / Mutexes] Contrast a critical section that is too large with one that is too small.
A: Too large (e.g. holding the lock across a slow read) serializes other threads; too small leaves the invariant broken where other threads can see it.
Extra: Lock as late and unlock as early as possible, but never before the invariant is restored.

---

Q: [Ch9 / Mutexes] Why are writes made by one lock holder visible to the next holder?
A: Unlock followed by lock creates an ordering between the two critical sections.
Extra: This is the ordering that the racy counter was missing.

---

Q: [Ch9 / Condvars] Why must `pthread_cond_wait` always be wrapped in `while (!predicate)` and not `if`?
A: Another thread may consume the item first, and spurious wakeups are allowed, so the predicate must be rechecked after waking.
Extra: A wakeup means "look again", not "the predicate is true".

---

Q: [Ch9 / Condvars] What does it mean that `pthread_cond_wait` is atomic with respect to the mutex?
A: Releasing the mutex and joining the wait list happen as one step, so a signal cannot slip in between.
Extra: It returns holding the mutex again, so the predicate check after it is safe.

---

Q: [Ch9 / Condvars] Why does a signal sent before anyone waits cause a silent hang later?
A: A condvar remembers nothing, so a signal with no waiter is lost and a later waiter sleeps forever.
Extra: The shared variables (`count`, `ready`, `closed`) are the memory; check them before waiting.

---

Q: [Ch9 / Condvars] A bounded queue has "not full" and "not empty" conditions. Why use two condvars?
A: Two different predicates need separate wait lists, so a signal wakes a thread that actually cares about that condition.
Extra: Signaling the wrong condvar leaves the intended sleeper asleep.

---

Q: [Ch9 / Condvars] Why use `pthread_cond_broadcast` and not `signal` when a queue is closed?
A: Closing can unblock many waiters, and `signal` wakes only one, so the rest would hang and `pthread_join` would never return.
Extra: Use broadcast when one change frees many waiters (shutdown, start gate).

---

Q: [Ch9 / Condvars] Producers can finish. What must the consumers' predicate and the close operation include?
A: A `closed` flag in the predicate (wait while empty and not closed), set under the mutex and followed by a broadcast.
Extra: Without it, consumers wait forever for items that will never come.

---

Q: [Ch9 / Condvars] Which invariants hold at every unlock of a bounded queue's mutex?
A: `0 <= count <= capacity` and `head < capacity`.
Extra: Predicate variables are read and written only with the mutex held, which keeps these true for every observer.

---

Q: [Ch9 / Condvars] Transfer: your program calls `bq_destroy` and then joins the worker threads. What is wrong?
A: Destroying the mutex or condvar while threads may still use them is undefined behavior; join first, then destroy.
Extra: Destroy only when no thread can touch the object.

---

Q: [Ch9 / Deadlock] Name the four conditions that must all hold for deadlock.
A: Mutual exclusion, hold-and-wait, no preemption, and circular wait.
Extra: Breaking any one prevents deadlock; lock ordering breaks circular wait.

---

Q: [Ch9 / Deadlock] Why does a single global lock order prevent deadlock even though threads still hold and wait?
A: If every thread acquires locks in increasing rank, no cycle of waits can form, so circular wait is impossible.
Extra: The other three conditions can remain true; one broken condition is enough.

---

Q: [Ch9 / Deadlock] Why rank locks by an integer id rather than comparing pointers with `<`?
A: Relational comparison of pointers to unrelated objects is not well defined in C, and ids give a stable, meaningful ranking.
Extra: Ids can be assigned at creation time and used consistently everywhere.

---

Q: [Ch9 / Deadlock] Your server hangs and every thread is in `pthread_cond_wait` with no mutex owner. Is it a lock-cycle deadlock?
A: No, it is a lost wakeup: nobody holds a lock, so there is no cycle; the waiters just never get signaled.
Extra: Check the predicate and the signal or broadcast logic, not the lock order.

---

Q: [Ch9 / Deadlock] What is the GDB sequence to diagnose a hung threaded program?
A: `info threads`, then `thread apply all bt`, then `thread N` and `frame K` into a stuck frame, then print the mutex's owner (`m->__data.__owner` on glibc) and follow the chain.
Extra: Following owner to waiter around the cycle exposes a lock-order deadlock; the `__owner` field is glibc-specific.

---

Q: [Ch9 / Deadlock] Locking a default mutex twice in the same thread: what does POSIX say, and what does glibc do?
A: POSIX leaves it undefined; glibc hangs.
Extra: The thread waits for itself to unlock, a one-thread deadlock.

---

Q: [Ch9 / Audit tools] What does a TSan data-race report tell you?
A: Two accesses, at least one a write, to the same location with no synchronization between them.
Extra: The report points at the exact lines to protect or order.

---

Q: [Ch9 / Audit tools] A TSan run on your tests is clean. What can you claim?
A: Only that no race was observed on the executed paths; it is not proof of correctness.
Extra: Dynamic tools judge only the executions they see, so the workload must exercise error paths and contention.

---

Q: [Ch9 / Audit tools] Why do you need separate builds for ASan and TSan?
A: The two sanitizers cannot be combined in one binary, as both instrument memory accesses in incompatible ways.
Extra: Valgrind also does not combine with them, so run each tool in its own build and run.

---

Q: [Ch9 / Audit tools] Contrast what TSan/Helgrind find that GDB hang triage does not, and vice versa.
A: TSan/Helgrind find races and lock-order conflicts that may not hang this run; GDB triage explains a hang that is happening now.
Extra: Use the sanitizers to prevent bugs and GDB to diagnose one in progress.

---

Q: [Ch9 / Capstone] Why does a single-exit cleanup structure prevent leaks in the capstone server?
A: Every error and normal path jumps to one cleanup block that frees owned resources, so no path can skip a free.
Extra: This is invariant I1: one owner, one cleanup.

---

Q: [Ch9 / Capstone] Why does the capstone forbid nested locks and I/O under a lock (I4)?
A: Without nesting there is no lock-order cycle, and without blocking I/O under a lock a slow client cannot stall the queue.
Extra: Holding a lock across blocking work serialized threads about 4 times slower in the earlier experiment.

---

Q: [Ch9 / Capstone] Why should the server handle SIGINT by setting a flag and then exit normally?
A: A normal exit lets cleanup run and lets leak checkers report; dying mid-signal skips both.
Extra: The flag-and-handle pattern keeps the handler async-signal-safe while the main loop does the real shutdown.

---

Q: [Ch9 / Capstone] Why does the audit workload need to include error paths such as malformed requests or dropped clients?
A: Dynamic tools only judge executions they observe, so unexercised error paths stay unaudited.
Extra: A clean report means "none found on these workloads", not "none exist".

---

Q: [Ch9 / Capstone] Why run the audit after each milestone and not once at the end?
A: A report then names the few lines you just wrote, instead of burying the bug in the whole program.
Extra: Smaller diffs between audits make cause and effect obvious.

---

Q: [Ch9 / Capstone] The acceptor blocks when the queue is full. What design limit does this reveal?
A: Backpressure is handled by blocking, with no overload policy or client fairness, so the design suits modest connection counts.
Extra: A stalled client can also hold a worker for up to the 2-second timeout.
