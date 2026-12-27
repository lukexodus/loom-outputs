---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Mutex Convoy] Why can a mutex convoy persist after the original holder stall has ended?

A: Each queued handoff still costs hold time plus wake-up delay ($h + w$), so the backlog remains while arrivals keep pace with that rate.

Extra: The trigger creates the line, but the cost of passing the lock through sleeping waiters sustains it.

---

Q: [Ch03 / Mutex Convoy] Hold time is $h = 2\,\mu s$, wake-up delay is $w = 8\,\mu s$, and requests arrive every $g = 5\,\mu s$. A line has formed. Does it drain?

A: No, it grows, because $g < h + w = 10\,\mu s$.

Extra: $g > h$ is not enough when every handoff also pays for a wake-up.

---

Q: [Ch03 / Lock Wait Time] How does lock wait time differ from critical-section hold time?

A: Wait time runs from calling lock until owning the mutex, including wake-up delay. Hold time is time spent owning it.

Extra: A short critical section can still have long waits behind a queue.

---

Q: [Ch03 / Convoy Diagnosis] A profile shows wide lock-wait stacks on one mutex. What should you investigate next?

A: What the **holder** was doing while it owned that mutex.

Extra: Waiter stacks show the symptom. Slow work or preemption in the holder can be the cause.

---

Q: [Ch03 / Throughput Ceiling] Every request holds one global lock for a total of $50\,\mu s$. What is the lock-bound throughput ceiling?

A: $1/h = 20{,}000$ requests per second.

Extra: $h$ includes all of a request's holds on that lock, and another resource may impose a lower limit.

---

Q: [Ch03 / Partial Lock Use] Only a quarter of requests take a lock, each holding it for $50\,\mu s$. What ceiling does it place on **total** throughput?

A: $1/(fh) = 80{,}000$ requests per second, with $f = 0.25$.

Extra: Only the fraction that takes the lock consumes its capacity.

---

Q: [Ch03 / Thread-Count Sweep] Why can adding threads first raise throughput and later only lengthen the queue?

A: At first, more unlocked work overlaps. Once the lock is always occupied, extra threads can only wait for it.

Extra: That transition is the knee, where the curve reaches a plateau.

---

Q: [Ch03 / Plateau vs Decline] Past the knee, what can turn a flat throughput curve into a falling one?

A: Growing collision overhead $c$, which lowers the ceiling from $1/h$ toward $1/(h+c)$.

Extra: A decline is possible but not guaranteed.

---

Q: [Ch03 / Critical Sections] A check of shared state and the action relying on it each take the same mutex separately. Why is this still wrong?

A: The state can change between the two holds. The check and action must share one hold.

Extra: Every access can be race-free while the combined operation is still incorrect.

---

Q: [Ch03 / Publish Safely] You move an expensive update outside a lock and compute a new value from the old one. What must you verify before publishing it?

A: Under the lock, verify that the old value used for the computation is still current, then publish in that same hold.

Extra: Without this check, a newer update can be silently overwritten.

---

Q: [Ch03 / Invariants] `available + reserved == total` still holds after a refactor. Why does that not prove the inventory state is valid?

A: Another invariant may be broken, such as `available >= 0`.

Extra: Write down all the required rules before deciding what can move outside the lock.

---

Q: [Ch03 / Private Copies] A function reads shared fields under a lock and formats them after unlocking. What should the formatting code read?

A: Private copies taken during the lock hold.

Extra: Reading the shared fields after unlock is unsafe if another thread can write them, even though this code "only reads".

---

Q: [Ch03 / Lock Granularity] What new failure mode can finer locks introduce while increasing parallelism?

A: Circular-wait deadlock, when operations hold several locks and acquire them in conflicting orders.

Extra: A thread waits for a lock whose owner is, directly or indirectly, waiting for it.

---

Q: [Ch03 / Global Lock Order] Why does acquiring locks only in ascending rank prevent lock-to-lock deadlock?

A: Each wait points to a higher-ranked lock, so a chain of waits cannot loop back to a lower one.

Extra: Every code path must obey one unique, stable ranking.

---

Q: [Ch03 / Lock Reacquisition] You hold locks ranked 2 and 5. Why is unlocking 2 and then reacquiring it while holding 5 unsafe?

A: Reacquiring 2 is a downward acquisition, which can close a circular wait.

Extra: The order applies to every acquisition, including a reacquisition.

---

Q: [Ch03 / Deadlock Boundary] All mutexes follow one global order. Why can holding one during `pthread_join` still hang the program?

A: The joined thread may need that mutex before it can exit.

Extra: Lock ordering does not cover cycles involving joins, socket replies or other non-lock waits.

---

Q: [Ch03 / Shard Invariant] Why must a given key always map to the same shard lock?

A: So that all accesses to that key's data exclude one another.

Extra: Two different locks protecting the same data provide no mutual exclusion between their holders.

---

Q: [Ch03 / Hot-Key Skew] One key receives 20% of operations and the rest spread evenly over 16 shards. What is the busiest shard's approximate share?

A: $p_{max} \approx 0.2 + 0.8/16 = 0.25$.

Extra: Its lock ceiling is about 4× the single-lock ceiling, not 16×, at the same hold time.

---

Q: [Ch03 / Hot-Key Limit] Why can adding more shards not remove the bottleneck caused by a single hot key?

A: Hashing still sends every operation for that key to one shard.

Extra: With hot-key share $h$, $p_{max}$ approaches $h$, not zero, as shard count grows.

---

Q: [Ch03 / Sharding Prediction] With $T=8$, $t_{out}=6\,\mu s$, $t_{cs}=2\,\mu s$ and $p_{max}=0.25$, which bound limits predicted throughput?

A: The thread bound: 1 million operations per second, below the busiest-lock bound of 2 million.

Extra: This is a predicted upper limit, not a measured result.

---

Q: [Ch03 / Shard Experiment] Why can a shard-count comparison mislead if hash-table chain lengths also change?

A: A speed difference may come from shorter lookups as well as from less lock contention.

Extra: Hold chain length constant to isolate the effect of shard count.

---

Q: [Ch03 / Sharded Counters] Threads holding different shard locks update one plain global counter. Why is this a data race?

A: Their different locks do not exclude one another from the counter.

Extra: The counter needs its own stated protection, such as an atomic or a consistently used lock.

---

Q: [Ch03 / False vs True Sharing] What distinguishes false sharing from true sharing between cores?

A: False sharing uses different bytes on the same cache line. True sharing uses the same data. Coherence traffic requires at least one writer.

Extra: Padding can separate false sharers, while true sharing calls for a design change.

---

Q: [Ch03 / False Sharing] Why can two threads scale poorly while updating separate counters with no mutex?

A: If the counters share a cache line, writes on different cores repeatedly transfer ownership of the whole line.

Extra: The resulting stalls raise cycles per instruction even though the program's data is logically independent.

---

Q: [Ch03 / Padding vs Alignment] Per-thread structs are padded to one cache-line size and have hot fields at both ends. Why can unaligned array elements still false-share?

A: Each element can straddle a line boundary, placing its tail on the same line as the next element's head.

Extra: Padding sets the spacing, while alignment sets where line boundaries fall within it.

---

Q: [Ch03 / Shard Memory Layout] Keys and locks are well distributed, but cores still stall on writes to adjacent shard locks. What layout problem should you test?

A: False sharing between neighbouring lock or shard fields.

Extra: Check the machine's cache-line size, separate the fields and measure again.

---

Q: [Ch03 / Refactor Verification] A refactor reduces lock wait, but throughput barely changes. What should you conclude next?

A: Another limit may now dominate, so find the new bottleneck.

Extra: Lower wait on one lock does not guarantee a matching end-to-end speedup.

---

Q: [Ch03 / TSan Evidence] Why is a clean ThreadSanitizer stress run insufficient to establish concurrency correctness?

A: It covers only executed behaviour, and race-free code can still violate an invariant.

Extra: Combine TSan with invariant checks, and plant a bug to show that the test can catch it.
