---
deck: Learning::operating_systems_internals
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Shared Memory] Why can two threads each running `counter++` 1000 times finish below 2000?
A: Each increment is load, add, store, so both threads can load the same old value, and the later store overwrites the other's update.
Extra: A lost update is a store computed from a stale private copy.

---

Q: [Ch5 / Shared Memory] Why does moving the program onto one core not remove a race?
A: The scheduler can preempt a thread between its load and its store, which produces the same bad interleaving.
Extra: A race needs only an interleaving, not true parallelism.

---

Q: [Ch5 / Shared Memory] A race test passes 10,000 runs. What does that show, and what does it not show?
A: It shows only that the interleavings tried were harmless, not that the race is absent.
Extra: Race outcomes depend on timing, so rare orders can stay hidden for a long time.

---

Q: [Ch5 / Shared Memory] How does the load/add/store trace differ from what C itself promises about an unsynchronized `counter++`?
A: The trace models what particular compiled code does, while C treats the unsynchronized conflicting access as undefined behavior.
Extra: So even a program whose trace looks harmless is not guaranteed to behave.

---

Q: [Ch5 / Mutexes] Why does a mutex protect data only if every access path locks the same mutex?
A: A path that skips the lock can read or write while another thread is mid-update and sees the invariant broken.
Extra: The invariant is guaranteed true only when the mutex is free, so any unlocked access defeats that.

---

Q: [Ch5 / Mutexes] A function holds mutex `m` and calls a helper that also locks `m`. What happens, and what habit catches it?
A: With a non-recursive mutex the thread blocks on itself and deadlocks. The habit is to ask, at every call made under a lock, whether the callee locks the same mutex.
Extra: The lock is held by you, so waiting for it can never end.

---

Q: [Ch5 / Mutexes] A function locks, then hits an error path with an early `return`. What goes wrong, and what is the rule?
A: The mutex stays locked and every later thread blocks forever. Unlock on every exit path, and only once the invariant is true.
Extra: An early exit is a second way out of the critical section, so each one needs its own unlock.

---

Q: [Ch5 / Mutexes] Two fields must always agree, but you read one under the lock and the other outside it. Why is that a bug?
A: A writer can update one field but not yet the other, so the unlocked read sees a state that violates the invariant.
Extra: Fields that must agree belong in the same critical section for both reads and writes.

---

Q: [Ch5 / Atomics] Why is `if (!flag) flag = 1;` not a lock?
A: Another thread can run between the check and the write, so both threads can see "free" and both proceed.
Extra: The lock needs a single indivisible step that tests and claims at once.

---

Q: [Ch5 / Atomics] Why does making `flag` an atomic variable not fix the check-then-set lock?
A: Each operation is atomic on its own, but the pair of operations is not, so the gap between them remains.
Extra: Atomicity applies to one operation, and this bug lives between two.

---

Q: [Ch5 / Atomics] In a CAS-based spinlock retry loop, what must happen to `expected` after each failed CAS, and why?
A: Reset it to the "unlocked" value, because a failed CAS overwrites `expected` with the value it saw.
Extra: Otherwise the next attempt compares against the locked value and the loop can never succeed.

---

Q: [Ch5 / Atomics] When should you choose a spinlock over a sleeping mutex?
A: Choose a spinlock only when the critical section is very short and the holder is running on another core.
Extra: If the holder can be preempted or can block, spinners burn their time slices while the holder cannot make progress.

---

Q: [Ch5 / Atomics] A service shows high CPU, little progress, and a nearly silent `strace`. What do you suspect first, and why does the silence fit?
A: Suspect threads spinning on a lock, then confirm in the code.
Extra: Spinners loop in user space and make no system calls, so `strace` has nothing to show.

---

Q: [Ch5 / Atomics] Why is a correct spinlock not automatically an efficient one?
A: Correctness only means at most one thread gets the lock. A waiter can still spend a whole time slice spinning while the preempted holder cannot run.
Extra: Mutual exclusion is a safety property, while waste is a performance property.

---

Q: [Ch5 / Memory Ordering] What does a release store read by an acquire load of the same variable guarantee?
A: Everything the writer did before the release is visible to the reader after the acquire (happens-before).
Extra: The guarantee exists only if the acquire actually reads the value from that release.

---

Q: [Ch5 / Memory Ordering] Why is an atomic variable not automatically an ordered one?
A: A `relaxed` atomic prevents torn reads and writes but creates no happens-before edge to other data.
Extra: Atomicity protects one location, while ordering links work across locations.

---

Q: [Ch5 / Memory Ordering] Why does data protected by a mutex need no extra ordering annotations?
A: Unlock acts as a release and lock acts as an acquire, so each holder sees the previous holder's writes.
Extra: That is why mutex-protected data stays ordered even when the surrounding code uses plain variables.

---

Q: [Ch5 / Memory Ordering] Why does `volatile` not make a shared variable thread-safe?
A: It only stops the compiler from caching that one variable, and it orders no other memory accesses.
Extra: It adds no atomicity and no happens-before edge.

---

Q: [Ch5 / Memory Ordering] Code that lacks ordering works on x86-64 but fails after a port to ARM. Why?
A: Compiler reordering exists on every machine, and ARM's hardware reorders more than x86-64 typically does, so the missing ordering was hidden.
Extra: Passing tests on one machine is not proof of correct ordering.

---

Q: [Ch5 / Futexes] Why does `futex_wait(addr, expected)` take an expected value rather than just sleeping?
A: The kernel checks `*addr == expected` and enqueues the sleeper as one step against any wake, so a wake cannot slip in between deciding to sleep and sleeping.
Extra: If the value differs, it returns `EAGAIN` at once, which prevents a lost wakeup.

---

Q: [Ch5 / Futexes] Why must the waker change the lock word before calling `futex_wake`?
A: A thread arriving late then sees the new value and refuses to sleep, instead of sleeping on a wake that has already happened.
Extra: Wake first, then change, would reopen the lost-wakeup window.

---

Q: [Ch5 / Futexes] Why must a thread retry its CAS after `futex_wait` returns?
A: A wake only makes the thread runnable, and another thread may take the lock before it runs.
Extra: Priority-inheritance futexes differ, because the kernel passes ownership on unlock.

---

Q: [Ch5 / Futexes] Why can a return from `futex_wait` never be read as "the lock is mine"?
A: It can return for other reasons, such as `EINTR` from a signal, and even after a real wake the lock may be taken.
Extra: The caller always loops back to the acquire attempt.

---

Q: [Ch5 / Futexes] A futex lock is used by threads that mostly do not contend. What does it save compared with a spinlock and with a system-call-per-operation lock?
A: The uncontended path is one CAS with no system call, and a thread sleeps only under contention.
Extra: That avoids both the spinlock's wasted CPU and a kernel entry on every lock operation.

---

Q: [Ch5 / Futexes] What is the cost of the toy futex mutex whose `unlock` always calls wake?
A: It makes one system call per lock/unlock pair even when nobody is waiting.
Extra: Removing it safely needs the lock word to record whether sleepers may exist.

---

Q: [Ch5 / Futex Mutex] Why is writing 2 when you are not sure you are alone safe, and what does writing too little cost?
A: Over-claiming with 2 costs only an extra wake syscall at unlock, while under-claiming with 1 can leave a sleeper that is never woken.
Extra: This is invariant I2: if anyone sleeps, the word is 2 or a wake is on its way.

---

Q: [Ch5 / Futex Mutex] Why must a thread that slept re-acquire the lock by writing 2, not 1?
A: It cannot know whether other sleepers remain, so writing 1 lets `unlock` skip the wake and strands them.
Extra: This bug passes 2-thread tests, because the second sleeper only exists with 3 or more threads.

---

Q: [Ch5 / Futex Mutex] In the contended path, what expected value should `futex_wait` use, and what goes wrong with 1 or 0?
A: Use 2, the value just written. Waiting on 1 mismatches the word and returns at once, which turns the lock into a syscall busy-loop. Waiting on 0 is meaningless because 0 means free.
Extra: The expected value must be the state you want to sleep through.

---

Q: [Ch5 / Futex Mutex] Why should `unlock` be one atomic exchange to 0 rather than read, then store?
A: A read-then-store leaves a one-instruction window in which the word can change, so the unlocker can act on stale information. An exchange returns what the word was at the instant of release.
Extra: If the returned old value is 2, wake one sleeper; otherwise no system call is needed.

---

Q: [Ch5 / Futex Mutex] Why must only the holder ever write 0 to the lock word (invariant I1)?
A: `word == 0` must mean exactly "no holder". If a non-holder wrote 0, a second thread could acquire while the first still holds the lock.
Extra: Releasing is the holder's act alone.

---

Q: [Ch5 / Futex Mutex] When reviewing someone's futex lock, how do you find bugs that a stress test misses, and why use 3 or more threads?
A: List each atomic step, mark the gaps between them, and test every gap with 3 or more threads.
Extra: Some bugs, such as a stranded second sleeper, need a third thread to show up.

---

Q: [Ch5 / Futex Mutex] What breaks if the lock CAS lacks acquire ordering or the unlock lacks release ordering?
A: The previous holder's writes need not be visible to the next holder, so the lock excludes threads without ordering the data they protect.
Extra: A lock must provide both mutual exclusion and happens-before between holders.

---

Q: [Ch5 / Futex Mutex] You need a sleeping lock and a library is available. What do you use, and what is this futex design for?
A: Use `pthread_mutex`. The futex design is for understanding and auditing.
Extra: [Inference] glibc's normal mutex uses the same 0/1/2 scheme (Drepper, "Futexes Are Tricky"); check the source for your version.
