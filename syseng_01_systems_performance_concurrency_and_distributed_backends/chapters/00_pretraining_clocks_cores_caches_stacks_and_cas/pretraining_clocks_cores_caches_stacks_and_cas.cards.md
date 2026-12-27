---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Percentiles] You have 30 latency samples. Which position in the sorted list is the nearest-rank p95?
A: The 29th, since $\lceil 95 \times 30 / 100 \rceil = \lceil 28.5 \rceil = 29$.
Extra: Sort first and round the rank up. The result is always one of the observed samples.

---

Q: [Ch00 / Percentiles] Why does nearest-rank p99 tell you nothing beyond the maximum when you have fewer than 100 samples?
A: The rank $\lceil 0.99n \rceil$ equals $n$, so it picks the largest sample.
Extra: At exactly 100 samples, p99 is the 99th value and can first differ from the maximum.

---

Q: [Ch00 / Percentiles] Out of 1,000 requests, 5 suddenly become very slow and the rest are unchanged. Does nearest-rank p99 jump to the slow value?
A: No. p99 is the 990th value, and the 5 slow requests occupy positions 996 to 1,000.
Extra: Only 0.5% are slow. It takes more than 1% to reach p99.

---

Q: [Ch00 / Percentiles] Why can p99 get far worse while p50 barely changes?
A: A small slow group changes the top of the sorted list, while the middle position still holds an ordinary request.
Extra: p50 takes on the slow value only when about half the requests are affected.

---

Q: [Ch00 / Aggregation] Two servers each report a p99. How do you get the true overall p99?
A: Pool both servers' raw samples, sort again and take the p99 rank.
Extra: A percentile is a position in one sorted list, so averaging two of them has no such meaning.

---

Q: [Ch00 / Latency vs Throughput] How can batching make throughput better and latency worse at the same time?
A: More requests finish per window, but an individual request may wait for its batch to fill or finish.
Extra: Throughput counts completions, while latency times each request from start to end.

---

Q: [Ch00 / Latency Boundaries] Server logs show 30 ms for a request, but the client measured 240 ms. Why can both be correct?
A: The stamps are in different places. The server's interval leaves out network travel and any waiting before it recorded "start".
Extra: Always state where a latency was measured before comparing it with another.

---

Q: [Ch00 / Thread States] What separates a Runnable thread from a Blocked one?
A: A Runnable thread needs only a core. A Blocked thread needs something else to happen first.
Extra: Adding cores can help the first, but does not deliver the event the second is waiting for.

---

Q: [Ch00 / Thread States] A Blocked thread's data arrives. Which state does it enter next?
A: Runnable.
Extra: It becomes Running only when the scheduler picks it for a core.

---

Q: [Ch00 / Blocking vs Retrying] Two threads wait for a flag: one sleeps until woken, the other checks it in a tight loop. Which uses core time while waiting?
A: The looping one. It is Running or Runnable, not Blocked.
Extra: "Waiting" in program logic does not mean off the CPU.

---

Q: [Ch00 / Preemption and Locks] Why can preempting one thread stall several others?
A: It may still hold a lock, so threads that need the lock block until it runs again and releases it.
Extra: Losing the core does not release the lock.

---

Q: [Ch00 / Lock Scope] Ten requests arrive together. Each holds the same lock across a 20 ms database call. About how long until the last one finishes, ignoring other costs?
A: About 200 ms: 180 ms waiting for the lock and 20 ms for its own call.
Extra: The lock forces waits that could have overlapped to happen one after another.

---

Q: [Ch00 / Diagnosis] A request takes 500 ms of wall time, of which 20 ms is Running. What is the most that faster code could save if it cut only CPU time?
A: 20 ms, or 4% of the request.
Extra: Split wall time into Running, Runnable and Blocked first, then work on the large part.

---

Q: [Ch00 / Memory Hierarchy] Roughly how many times slower is a DRAM access than an L1 hit?
A: About 100 times (~100 ns against ~1 ns).
Extra: These are orders of magnitude for estimates, not specifications of your machine.

---

Q: [Ch00 / Cache Lines] Your loop reads only 1 byte from each 64-byte record stored back to back. Why does it still move all the record data through the cache?
A: Memory moves in whole lines, commonly 64 bytes, so each byte you ask for brings its line with it.
Extra: Packing the wanted bytes together would let one line serve many iterations.

---

Q: [Ch00 / Access Patterns] Why is "1,000,000 elements × 100 ns" a poor estimate for scanning an array in order?
A: Neighbouring elements share cache lines, and hardware can often fetch the next lines early, so most accesses avoid a full DRAM wait.
Extra: The full charge per element fits better when each access is a scattered miss that must finish before the next starts.

---

Q: [Ch00 / Latency Estimates] A request makes 200 database calls one after another, at 0.5 ms round trip each. What is the minimum time spent on round trips?
A: About 100 ms.
Extra: Count × price applies in full because each step waits for the one before. Overlapping calls would not simply add.

---

Q: [Ch00 / Durability] `write()` has returned successfully, then the power fails. Why might the data be gone?
A: The OS had accepted it but had not necessarily stored it on the device. `fsync()` is the step that asks for that.
Extra: `fsync` can take from µs to ms, so measure it on your own device.

---

Q: [Ch00 / Flamegraphs] In a CPU flamegraph, what does a box's width measure?
A: The share of samples that contain that function under the same chain of callers.
Extra: The horizontal position is not time. A flame chart, by contrast, does put time on that axis.

---

Q: [Ch00 / Flamegraphs] A box is very wide but almost none of its top edge is exposed. Where is the CPU time going?
A: Into the functions it calls.
Extra: It has high total time and low self time.

---

Q: [Ch00 / Flamegraphs] `parse` has 8% self time under one caller and 7% under another. What is its overall self time?
A: 15%.
Extra: One function can appear as several boxes, one for each call path.

---

Q: [Ch00 / Flamegraphs] A recursive function appears three times in one stack sample. How much does that sample add to the function's total time?
A: One sample.
Extra: Total time asks whether the function is anywhere on the stack, not how many times.

---

Q: [Ch00 / Flamegraph Limits] A request is slow mostly because it waits on a lock. Why might a CPU flamegraph show no sign of this?
A: It samples threads while they use a core, so Blocked and Runnable time is left out.
Extra: Some profilers sample by elapsed time instead, so check which kind you have.

---

Q: [Ch00 / Lost Updates] `count` is 5 and two threads each run `count++` without synchronization. What interleaving leaves it at 6?
A: Both load 5 before either stores, then both store 6.
Extra: That is one possible outcome. In C the unsynchronized access is a data race, so the behaviour is undefined.

---

Q: [Ch00 / Lost Updates] Why can `count++` lose an update even on a machine with a single core?
A: A thread can be preempted between its read and its write, letting another thread update in that gap.
Extra: Parallel cores are one way to get the bad ordering, not the only way.

---

Q: [Ch00 / volatile] Why does declaring a counter `volatile` not make `count++` safe between threads?
A: It is still a separate read and write, and `volatile` does not order the threads.
Extra: Use an atomic read-modify-write or a mutex.

---

Q: [Ch00 / Atomicity Span] A thread locks to read `count`, unlocks, adds 1, then locks again to write. Why can updates still be lost?
A: Another thread can update between the two critical sections, and the stale result overwrites it.
Extra: One lock must cover the whole read-modify-write.

---

Q: [Ch00 / Data Race vs Lost Update] An increment is written as `atomic_load` followed by `atomic_store`. What can still go wrong?
A: Updates can be lost, because another thread can act between the load and the store.
Extra: C11 atomics avoid a data race here, but two atomic steps are not one atomic update.

---

Q: [Ch00 / Choosing a Tool] Many threads only need to add to one shared counter. Which do you reach for: `atomic_fetch_add` or a CAS loop?
A: `atomic_fetch_add`.
Extra: It performs the whole addition as one atomic operation, so you write no retry logic.

---

Q: [Ch00 / Choosing a Tool] A shared counter must be incremented only while it is below 100. How do you do this without a mutex?
A: Load it, then in a loop: stop if it is at least 100, otherwise CAS from that value to value + 1.
Extra: A separate check followed by `atomic_fetch_add` could let several threads pass the limit.

---

Q: [Ch00 / Choosing a Tool] A transfer must change two account balances together. Why is one CAS per balance not enough?
A: Each CAS protects only its own value, so other threads can see or act on the state between them.
Extra: Use a mutex, and have everything that relies on both balances take it.

---

Q: [Ch00 / CAS Failure] What happens to `expected` when a C11 compare-and-swap fails?
A: It is overwritten with the value currently in the target.
Extra: The target is not changed, and the call returns `false` without waiting.

---

Q: [Ch00 / CAS Retry Bug] `desired = expected + 1;` is set once, before `while (!atomic_compare_exchange_weak(&c, &expected, desired)) {}`. Why can this lose an update?
A: A failure refreshes `expected` but leaves `desired` stale, so a later success can write an old result.
Extra: Recompute `desired` from the current `expected` on every attempt.

---

Q: [Ch00 / CAS Scope] Your CAS changed `state` from FREE to BUSY. Why does that alone not make the next ten lines mutually exclusive?
A: CAS made only that comparison and write atomic. Exclusion lasts only if every thread follows the same claim-and-release protocol.
Extra: Code that touches the data without checking `state` is not stopped by it, and a lock-like flag also needs correct release and memory ordering.
