---
deck: Learning::operating_systems_internals
tags: [weave, ch06]
status: draft
---

# [Inference] This applies to the whole response: the cards, including the new transfer scenarios, are synthesized from your anchors and my knowledge of POSIX semantics. No code was run or checked against documentation.


Q: [Ch06 / Waiting for a Condition] Why does a waiter need a state variable in addition to a condition variable?
A: The condition variable does not remember signals, so the state must record that the event happened.
Extra: A signal sent when nobody is waiting wakes no one, but a later waiter can still check the state.

---

Q: [Ch06 / Waiting for a Condition] Why must `wait` release the mutex and start sleeping as one atomic (indivisible) step?
A: A gap would let the waker change the state and signal before the waiter is asleep.
Extra: That is a lost wakeup. `wait` also retakes the mutex before returning.

---

Q: [Ch06 / Waiting for a Condition] A parent checks `done == 0` under a mutex, then calls `wait`. The child sets `done = 1` without that mutex and signals. What interleaving hangs the parent?
A: The child sets `done` and signals after the parent's check but before the parent sleeps.
Extra: The mutex protects the check only if writers use it too.

---

Q: [Ch06 / Waiting for a Condition] A child thread has an error path that returns before setting `done`. The parent waits for `done`. What must change?
A: The error path must also record completion (and the error) under the mutex, then signal.
Extra: Waiting cannot create an event that no thread will ever report.

---

Q: [Ch06 / Signalling] Under POSIX, what changes safely between "signal then unlock" and "unlock then signal", and what must not change?
A: The signal may move after the unlock, but the state change must stay under the mutex.
Extra: Signalling while holding the mutex is this chapter's convention.

---

Q: [Ch06 / Bounded Buffer] Two consumers use `if (count == 0) wait`. One is woken for one item, but the other consumer takes it first. What does the woken consumer do wrong?
A: It proceeds to remove from an empty buffer because it does not recheck `count`.
Extra: A wakeup is a hint, not a guarantee, so wait in a `while` loop.

---

Q: [Ch06 / Bounded Buffer] At what moments must `count` match the number of stored items?
A: Whenever the mutex is free.
Extra: The holder may break the match briefly while updating, but must restore it before unlocking or waiting.

---

Q: [Ch06 / Bounded Buffer] Why can one shared condition variable plus `signal` stall producers and consumers?
A: The signal can wake a thread of the wrong kind, which sleeps again while the eligible thread stays asleep.
Extra: Use separate `not_empty` and `not_full` condition variables.

---

Q: [Ch06 / Signal vs Broadcast] Threads sleeping on one condition variable each need a different amount of free memory. Memory is freed. `signal` or `broadcast`?
A: `broadcast`, so that every waiter can recheck its own amount.
Extra: `signal` might wake only a thread whose request still does not fit.

---

Q: [Ch06 / Signal vs Broadcast] Why does using `broadcast` make the `while` loop even more important?
A: It wakes many threads, and earlier ones can make the condition false before later ones run.
Extra: Each woken thread must recheck after it retakes the mutex.

---

Q: [Ch06 / Semaphores] A parent must wait for one child to finish, using a semaphore. What starting value, and why?
A: 0, because the event has not happened yet.
Extra: The child's `sem_post` records it, even if the post comes before the parent's wait.

---

Q: [Ch06 / Semaphores] A program has 5 identical database connections. What should the semaphore controlling them start at?
A: 5, one unit for each available connection.
Extra: Each user waits before taking a connection and posts after returning it.

---

Q: [Ch06 / Semaphore vs Condition Variable] An event is announced before anyone waits. How do `sem_post` and a condition-variable signal differ?
A: The post is stored in the semaphore's value, while the signal is not stored.
Extra: A condition variable relies on separate state to remember the event.

---

Q: [Ch06 / Semaphore Accounting] A semaphore starts at 2 and receives 3 posts in total. Seven threads each call `sem_wait` once. With no interruptions, how many remain blocked?
A: 2.
Extra: At most $V_0 + P = 2 + 3 = 5$ waits can succeed.

---

Q: [Ch06 / Semaphore Bounded Buffer] A consumer locks the buffer and then waits for the item count. Why can this hang forever on an empty buffer?
A: It sleeps holding the lock that the producer needs to add an item.
Extra: `sem_wait` releases no other lock, so wait for the count first and then lock.

---

Q: [Ch06 / Semaphore vs Mutex] Why can an accidental extra `sem_post` break a semaphore used as a lock?
A: It can raise the value above what was intended and let two threads into the critical section.
Extra: A semaphore has no owner and is not capped at its starting value of 1.

---

Q: [Ch06 / Semaphores] Exactly K threads are waiting on a semaphore. How do you release all of them?
A: Post K times.
Extra: A semaphore has no broadcast operation.

---

Q: [Ch06 / Semaphores] `sem_wait` returns -1 with `errno` equal to `EINTR`. Why is it unsafe to continue into the protected work?
A: The call was interrupted by a Unix signal and took no unit.
Extra: Code that still needs the unit should retry the wait.

---

Q: [Ch06 / Choosing a Primitive] A thread must wait until X and Y are both true at the same moment. Which tool is usually clearest?
A: A mutex and condition variable with a `while` loop that checks both.
Extra: A single semaphore wait takes one unit and does not check a compound condition.

---

Q: [Ch06 / Readers-Writers] Why can a writer starve when new readers may enter whenever other readers are inside?
A: Overlapping readers can keep the `readers` count from ever reaching 0.
Extra: The writer needs exclusive access, so it needs that count to drain.

---

Q: [Ch06 / Readers-Writers] New readers wait whenever `writers_waiting > 0`. Which starvation can this create?
A: Reader starvation, if writers keep arriving so that a writer is always waiting or active.
Extra: Every admission policy (the rule for who may enter) favors someone, so decide whose wait to bound.

---

Q: [Ch06 / Diagnosis] A thread stays blocked, gets no wakeups, and shows no run-queue latency (delay waiting for a CPU after becoming ready). Where do you look first?
A: At the lock's admission rule.
Extra: A thread that never becomes ready is not being delayed by the scheduler.

---

Q: [Ch06 / Reader-Writer Lock vs Mutex] Reads dominate, but each critical section is tiny. Why might a plain mutex still be faster?
A: The reader-writer lock's bookkeeping can cost more than the read concurrency saves.
Extra: Read-heavy use alone is not enough; critical sections should also be long relative to that cost.

---

Q: [Ch06 / Design Method] A specification says "`get` blocks until an item is available or the queue is closed." What do you write before any locking code?
A: The predicate (the condition for proceeding): `count > 0 || closed`.
Extra: The matching wait loop is `while (count == 0 && !closed)`.

---

Q: [Ch06 / Shutdown] You add a `closed` state to a queue with sleeping producers and consumers. Why is updating their predicates not enough?
A: Sleeping threads also need to be woken when `closed` changes, using `broadcast`.
Extra: Every change that can make a predicate true needs a waker.

---

Q: [Ch06 / Draining] A closed queue still holds items, and the specification requires draining. What should `get` do?
A: Return an item, and report closed only once the queue is empty.
Extra: "Closed" and "empty" are separate facts.

---

Q: [Ch06 / Semaphore Shutdown] A closed semaphore-based queue has several sleeping consumers, but shutdown posts only once. How do they all exit?
A: Each exiting consumer posts again before it leaves.
Extra: This passes the wakeup from one waiter to the next.

---

Q: [Ch06 / Safety vs Liveness] A design never corrupts data, but one thread can wait forever. Which property fails?
A: Liveness (needed progress eventually happens).
Extra: Safety means nothing bad happens, and it does not show that work finishes.

---

Q: [Ch06 / Verification] A concurrent queue passes a million-run stress test. What can you conclude about untested interleavings?
A: Nothing is proven about them.
Extra: Argue safety and liveness from stated assumptions, then attack the argument.
