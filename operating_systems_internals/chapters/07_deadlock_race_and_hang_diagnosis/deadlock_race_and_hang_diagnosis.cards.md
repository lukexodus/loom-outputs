---
deck: Learning::operating_systems_internals
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Deadlock vs long wait] A thread has waited on a lock for 30 seconds. What must you establish before calling it a deadlock?
A: That the waits form a structure in which no participant can ever proceed, such as a closed cycle with single-holder resources and no timeout.
Extra: Duration is only a symptom, since a slow holder can still finish and release.

---

Q: [Ch7 / Wait-for graph] Why must holders and waiters in a wait-for graph all describe the same instant?
A: Arrows taken from different moments can form a cycle that never existed.
Extra: Replay lock events in order up to one point, then draw each arrow from waiter to current holder.

---

Q: [Ch7 / Cycle vs chain] T1 and T2 wait on each other, and T3 waits on a lock held by T1. Is T3 part of the cause?
A: No. T3 is stuck behind the deadlock, but it is not in the cycle that causes it.
Extra: Removing T3 frees nobody in the cycle, so it is not a useful victim.

---

Q: [Ch7 / Multi-unit resources] An allocation graph has a cycle, but one resource has several units. What do you do before declaring deadlock?
A: Run the cross-off test: repeatedly remove threads whose requests can be met, releasing what they hold.
Extra: A holder outside the cycle may return a unit that frees a waiter inside it.

---

Q: [Ch7 / One-thread deadlock] A function holding a non-recursive mutex calls a helper that locks the same mutex, and the thread blocks. How is this a deadlock with only one thread?
A: The thread is both waiter and holder, so its wait-for arrow points to itself.
Extra: This assumes a normal blocking mutex; error-checking and recursive types behave differently.

---

Q: [Ch7 / Lock ordering] Why does "only request locks of strictly higher rank than any you hold" prevent deadlock among those locks?
A: Every wait-for chain climbs in rank, so it can never return to its starting point.
Extra: It breaks circular wait only if every code path, including read-only ones, obeys the same order.

---

Q: [Ch7 / Ordering same-type locks] `transfer(from, to)` locks `from` and then `to`. Opposite transfers can run concurrently. What is the design fix?
A: Lock the two accounts in order of a fixed, unique key, and handle `from == to` separately.
Extra: Argument position is not a stable rank, because another caller can reverse it.

---

Q: [Ch7 / Try-lock] When a try-lock on the second lock fails, why must the thread release the first before retrying?
A: Otherwise it keeps blocking others while it waits, so the circular dependency can persist as a spin.
Extra: Before releasing, make sure the protected data is not left half updated.

---

Q: [Ch7 / Back-off] Why add randomness to the delay in a try-lock, release, retry loop?
A: To stop competing threads from retrying in step and repeatedly colliding.
Extra: This makes progress likely, not guaranteed.

---

Q: [Ch7 / Testing vs argument] A two-lock path survived 1,000 test runs without hanging. Why is a lock-order argument still needed?
A: Tests sample only some interleavings, while a consistently enforced order rules out the cycle in all of them.
Extra: The rare timing that completes a cycle may appear only under different load or hardware.

---

Q: [Ch7 / Priority inversion] High-priority H waits for a lock held by low-priority L. Why can medium-priority M, which never uses the lock, delay H?
A: M preempts L, so L cannot run far enough to unlock.
Extra: H is blocked, and without inheritance the scheduler sees only L's own low priority.

---

Q: [Ch7 / Inversion vs deadlock] What structurally separates priority inversion from deadlock?
A: Inversion has no wait-for cycle: the lock owner can still finish if it gets CPU time.
Extra: The stall can be unbounded in practice and still trip a watchdog.

---

Q: [Ch7 / Priority inheritance] On one CPU, L needs time r to finish its critical section and M has c of work. What is H's wait with inheritance, and why?
A: r instead of r + c, because L runs at H's priority and M cannot preempt it.
Extra: Inheritance bounds the inversion but does not remove the wait for the critical section.

---

Q: [Ch7 / Inheritance and ownership] Why can't priority inheritance be applied to a plain counting semaphore?
A: It records no owner, so there is no specific thread to boost.
Extra: Any thread may post it, which is unlike a lock that only its owner unlocks.

---

Q: [Ch7 / Inheritance limit] L holds H's lock but is asleep waiting for I/O. Does boosting L's priority get H moving?
A: No. L is not runnable, so priority has no effect until the I/O completes.
Extra: Avoid slow or sleeping work inside critical sections that urgent threads depend on.

---

Q: [Ch7 / Interrupt self-deadlock] Process context takes a `spin_lock` that an interrupt handler also takes. Why can this hang one CPU forever?
A: The handler interrupts the holder on the same CPU and spins, so the holder never resumes to unlock.
Extra: A handler on another CPU would only spin until the holder released.

---

Q: [Ch7 / irqsave vs spin_lock] What protection does `spin_lock_irqsave` add over `spin_lock`?
A: It disables local interrupts, so a handler cannot start on this CPU while the lock is held.
Extra: It does not stop NMIs or interrupts on other CPUs; the lock itself still handles cross-CPU exclusion.

---

Q: [Ch7 / irqrestore] Why restore the saved interrupt state instead of simply enabling interrupts at unlock?
A: The caller may already have had interrupts off, and enabling them would break its protection.
Extra: This makes the locking function safe to call from either interrupt state.

---

Q: [Ch7 / Sleeping in atomic context] Under a spinlock on a non-PREEMPT_RT kernel, you need memory from an allocation that may sleep. How should you restructure the code?
A: Allocate before taking the lock, then lock and install the result.
Extra: Sleeping while atomic can prevent the thread needed for progress from ever running.

---

Q: [Ch7 / Futex evidence] A backtrace shows a glibc mutex wait with futex value 2. What is the next thing to find out?
A: Which thread owns that mutex, so you can draw the waiter-to-owner arrow.
Extra: The value indicates a contended lock, not a deadlock.

---

Q: [Ch7 / Join evidence] A thread is in a futex wait inside `pthread_join`, and the futex value equals another thread's TID. What does this tell you?
A: The joiner is waiting for that thread to exit, so draw an arrow to it.
Extra: If the target is waiting on a lock the joiner holds, the join completes a cycle.

---

Q: [Ch7 / Condition wait evidence] A thread is parked in `pthread_cond_wait`. There is no lock owner to follow, so what do you investigate?
A: The predicate it is waiting for, and which thread is supposed to make it true and signal.
Extra: A wait-for arrow needs a provider, even when the provider is not a lock holder.

---

Q: [Ch7 / Lockdep warning] The kernel reports "possible circular locking dependency" but nothing is hung. What has been found?
A: Conflicting lock-order dependencies that could deadlock under the right timing.
Extra: Compare the two acquisition paths; the warning does not mean the deadlock has occurred.

---

Q: [Ch7 / Data race vs race condition] Code checks a balance under a lock, unlocks, then relocks to withdraw. Every access is locked. What kind of bug is this?
A: A race condition without a data race: the decision can be stale by the time of the action.
Extra: The check and the update must be in one critical section to preserve the invariant.

---

Q: [Ch7 / Silencing a detector] A racy `counter++` is rewritten as an atomic load followed by a separate atomic store. Why is it still wrong?
A: Two threads can load the same value, so one increment is lost.
Extra: Use one atomic read-modify-write or a lock; removing the data race does not make the sequence atomic.

---

Q: [Ch7 / Publication] A writer fills a buffer and then sets `ready`. What must the `ready` store and load provide so the reader sees the filled buffer?
A: A release store, read by an acquire load.
Extra: The ordering applies when the load observes that store; a sleep creates no such guarantee.

---

Q: [Ch7 / Clean detector run] TSan reports nothing on your test suite. What can you conclude about races?
A: Only that it detected none in the executions it observed.
Extra: Unexecuted paths and broken invariants without a data race can go unreported.

---

Q: [Ch7 / Hang snapshots] Why compare thread state, CPU time and context-switch counts at two times instead of reading them once?
A: Lack of progress is a change-over-time property that one snapshot cannot show.
Extra: Also check whether useful work completed during the window, and for which threads.

---

Q: [Ch7 / Spinning deadlock vs livelock] Two threads burn CPU and complete no work. Which observation separates these two diagnoses?
A: Trace lock events: spinning deadlock holds the same locks throughout, while livelock repeatedly acquires and releases them.
Extra: High CPU usage alone fits both.

---

Q: [Ch7 / Livelock vs starvation] One worker never finishes while the others keep completing tasks. Is this livelock or starvation, and why?
A: Starvation, because the system progresses while one worker is repeatedly passed over.
Extra: In livelock, the participants stay active but their retries keep undoing one another's progress.

---

Q: [Ch7 / Lost wakeup] A waiter checks a flag and finds it false; the event and signal occur before it goes to sleep. What design prevents this?
A: Check and update the flag under one mutex, and wait on a condition variable that releases that mutex atomically as it sleeps.
Extra: Recheck the predicate in a loop, since returning from the wait does not prove it is true.
