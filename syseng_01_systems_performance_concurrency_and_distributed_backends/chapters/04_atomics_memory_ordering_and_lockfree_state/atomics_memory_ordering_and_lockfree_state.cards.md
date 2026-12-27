---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Hot Counter] A shared atomic counter has no lock. Why can it still stop scaling as threads are added?
A: Every update needs exclusive ownership of the same cache line, so cores take turns.
Extra: Removing the lock removes lock waiting, not coherence traffic.

---

Q: [Ch04 / Hot Counter] A profile shows lock waits around a mutex that protects only a statistics total. What is the first replacement to consider?
A: An atomic fetch-add.
Extra: This fits because the invariant is one independent read-modify-write; it may still contend on the cache line.

---

Q: [Ch04 / False Sharing] Two threads update two different atomic variables, yet slow each other down. What layout property explains this?
A: Both variables occupy the same cache line (false sharing).
Extra: Coherence works on lines, not variable names; padding or alignment separates them.

---

Q: [Ch04 / Striped Counter] Each stripe is usually written by one thread, but two threads can map to the same stripe. Why must stripe updates remain atomic?
A: The colliding threads could otherwise race and lose increments.
Extra: Striping reduces sharing; it does not guarantee exclusive ownership unless the mapping does.

---

Q: [Ch04 / Striped Counter] Writers are still active while a reader sums all stripes. What must the reader not assume about the result?
A: That it is an exact snapshot of one instant.
Extra: Stripes are read at different times; the sum is exact once writers are quiescent and their updates are visible to the reader.

---

Q: [Ch04 / Striped vs Shared] Why is a striped counter the wrong design for issuing unique ticket numbers?
A: No single atomic operation decides the next number across all stripes.
Extra: Unique sequences and hard global limits need one point of agreement, unless ranges or quotas are explicitly pre-partitioned.

---

Q: [Ch04 / Publication] A writer stores `data` and then a plain `ready` flag. Why might another thread see `ready` without seeing `data`?
A: No happens-before link orders the writer's stores for the reader; the compiler or CPU may reorder their effects.
Extra: In C/C++, concurrent conflicting plain accesses are a data race and therefore undefined behavior.

---

Q: [Ch04 / Source Order vs Visibility] Source order preserves the writing thread's own view. What additional thing is needed for another thread to rely on that order?
A: A cross-thread happens-before link.
Extra: Program order chains through that link to make earlier writes visible.

---

Q: [Ch04 / Publication Testing] A publication test passes millions of times on x86. Why does this not establish correctness?
A: Tests sample executions; they do not create a missing happens-before link.
Extra: x86's relatively strong hardware ordering does not stop compiler transformations permitted by the language.

---

Q: [Ch04 / C and C++ Ordering] Why is a `volatile bool ready` insufficient to publish ordinary data between threads?
A: `volatile` creates no inter-thread happens-before relation.
Extra: This is C/C++ behavior; Java's `volatile` has different semantics.

---

Q: [Ch04 / Timing vs Ordering] A reader sleeps long enough that the writer has almost certainly finished. Why is reading the data still unsafe without another link?
A: Elapsed time creates no happens-before relation.
Extra: Scheduling likelihood is not a memory-model guarantee.

---

Q: [Ch04 / Mutex Visibility] Thread A writes data under mutex `m1`; thread B later locks only `m2`. Why do these operations not publish A's data to B?
A: Unlocking one mutex does not synchronize with locking a different mutex.
Extra: Another happens-before path could make the access safe, but these two operations alone do not.

---

Q: [Ch04 / Thread Join] A worker writes a plain result and exits. Why can its creator safely read it after a successful `join` without a mutex?
A: Thread completion synchronizes with the return from `join`.
Extra: The guarantee does not cover a read made before joining.

---

Q: [Ch04 / Release Store] What reordering does a release store forbid for reads and writes that precede it?
A: They cannot move after the release store.
Extra: Cross-thread visibility also requires a matching synchronization, typically an acquire load that reads the released value.

---

Q: [Ch04 / Acquire Load] What reordering does an acquire load forbid for reads and writes that follow it?
A: They cannot move before the acquire load.
Extra: An acquire by itself does not synchronize with an unrelated writer.

---

Q: [Ch04 / Synchronizes-With] A release store and acquire load target the same atomic. What must also happen for this handoff to synchronize?
A: The load must read the value from that release store or its release sequence.
Extra: Merely using acquire and release somewhere in both threads is insufficient.

---

Q: [Ch04 / Missed Signal] An acquire load returns the old "not ready" value. What does this load guarantee about the newly prepared data?
A: Nothing.
Extra: The reader must not access the data through that handoff until it observes the publication.

---

Q: [Ch04 / Half a Handoff] A release store publishes `ready`, but the reader observes it with a relaxed load and no fence. Why is reading the plain data still unsafe?
A: The relaxed load does not complete a synchronizes-with edge.
Extra: The symmetric mistake, a relaxed store with an acquire load, also lacks the link.

---

Q: [Ch04 / Release Boundary] A producer modifies a plain field after release-storing `ready`. Why is that modification not covered by the handoff?
A: Release publishes operations before it, not writes made afterward.
Extra: A concurrent reader of that field creates a new race unless separately synchronized.

---

Q: [Ch04 / Relaxed Boundary] When can a relaxed atomic be sufficient for cross-thread communication?
A: When its own value is the only information the reader relies on.
Extra: Atomicity still applies, but no ordering is supplied for unrelated data.

---

Q: [Ch04 / One-Time Handoff] A reader has acquired a published object. Why can the writer not immediately overwrite it for the next message?
A: The reader may still be using it.
Extra: Reuse needs a reverse handoff establishing that the reader has finished.

---

Q: [Ch04 / SPSC Capacity] Why does an `N`-slot ring using only `head` and `tail` hold at most `N - 1` items?
A: One slot stays unused to distinguish full from empty.
Extra: Empty is `head == tail`; filling every slot would produce the same index state.

---

Q: [Ch04 / SPSC State] In an 8-slot ring with `head = 3` and `tail = 2`, may the producer put another item?
A: No; the ring is full.
Extra: `(2 + 1) % 8 == head`.

---

Q: [Ch04 / SPSC Slot Reuse] Why must the consumer release-store `head` after reading a slot?
A: To tell the producer that the read is finished before the slot is reused.
Extra: The producer completes this reverse handoff with an acquire load of `head`.

---

Q: [Ch04 / SPSC Index Ownership] Why may the sole producer load its own `tail` with relaxed ordering?
A: No other thread writes `tail`, so that load imports no other thread's work.
Extra: Its update of `tail` still needs release ordering to publish the slot.

---

Q: [Ch04 / SPSC Boundary] Why do atomic indices not make the SPSC algorithm safe for two producers?
A: Both can observe the same `tail` and claim the same slot.
Extra: Individually atomic loads and stores do not make slot reservation atomic.

---

Q: [Ch04 / CAS vs Load-Store] Why is an atomic load of `head` followed by an atomic store not equivalent to CAS?
A: Another thread can change `head` between the two operations, and the store can overwrite that change.
Extra: CAS compares and replaces as one atomic step.

---

Q: [Ch04 / CAS Prediction] T1 saves `old = A`; T2 then changes `head` to `B`. What happens when T1 attempts `CAS(head, old, C)`?
A: It fails because current `head` is `B`, not `A`.
Extra: C/C++ compare-exchange updates `old` to `B` on failure.

---

Q: [Ch04 / Treiber Push] After a failed push CAS updates `old`, what must happen to the new node before retrying?
A: Set `n->next = old` again.
Extra: Retaining the previous link could disconnect nodes added by other threads.

---

Q: [Ch04 / Treiber Pop] After a failed pop CAS returns a new `old`, why must `next` be reread?
A: The saved `next` belongs to the previous node, not the new candidate.
Extra: Handle an empty stack before dereferencing `old`; concurrent reclamation also needs protection.

---

Q: [Ch04 / CAS Publication] Why does a successful push CAS need release ordering?
A: It publishes the node's initialized contents and `next` link.
Extra: A popper must acquire the pointer before dereferencing it, including a pointer returned by a failed CAS before retrying.

---

Q: [Ch04 / Lock-Free Progress] What does "lock-free" guarantee when many threads repeatedly contend?
A: System-wide progress: some operation keeps completing.
Extra: An individual thread may starve; the property does not promise higher throughput.

---

Q: [Ch04 / Lock vs CAS] Preempted mutex holders stall a stack whose updates change only one pointer. Why might a CAS stack help?
A: A preempted thread holds no lock that prevents other threads from updating the stack.
Extra: Measure it; contention can replace blocking with costly retries.

---

Q: [Ch04 / CAS Diagnosis] Replacing a mutex removes off-CPU waits, but CPU use rises and throughput falls. What should be counted next?
A: Failed CAS attempts per completed operation.
Extra: A high ratio points to retry work and contention on the shared pointer.

---

Q: [Ch04 / CAS Boundary] Why is one pointer CAS insufficient when a separate size field must always agree with the stack head?
A: It cannot update both locations atomically.
Extra: Use a lock or encode the combined state behind one atomically replaced value.

---

Q: [Ch04 / ABA] The stack is `A → B → C`. T1 reads `top = A`, `next = B`; T2 pops A, pops B, then pushes A. What goes wrong if T1 now CASes A to B?
A: The CAS succeeds and restores removed node B to the stack.
Extra: B now has two owners, and the valid `A → C` link is lost from the stack.

---

Q: [Ch04 / CAS Meaning] What does a successful pointer CAS establish about the location's history?
A: Nothing about intermediate changes; only that its current bits matched the expected value.
Extra: `A → B → A` can satisfy the comparison.

---

Q: [Ch04 / Unlink vs Free] Why is successfully popping a node not sufficient permission to free it immediately?
A: Another thread may still hold and dereference its address.
Extra: Removing reachability for new readers does not remove references held by earlier readers.

---

Q: [Ch04 / Version Tag vs Reclamation] A version tag detects that `top` went from A to B and back to A. What safety problem remains?
A: A reader may still dereference A after it has been freed.
Extra: Tags address stale comparisons, subject to wraparound; they do not manage lifetime.

---

Q: [Ch04 / Hazard Pointer Protocol] After announcing a node as hazardous, why must a reader re-check the shared pointer before dereferencing it?
A: The node may have been removed and scanned before the announcement took effect.
Extra: The announce/re-check versus unlink/scan ordering typically uses `seq_cst` or suitable full fences; acquire/release alone is insufficient.

---

Q: [Ch04 / Reclamation and ABA] Why can delaying node reuse prevent ABA in a lock-free stack?
A: A node held by a reader cannot leave and return while that reader's CAS is pending.
Extra: Reinsertion must be deferred too, not just `free`.

---

Q: [Ch04 / Design Selection] Readers constantly use a configuration that is replaced only occasionally. Which design is the first candidate?
A: Immutable snapshots published through an atomic pointer, with deferred reclamation.
Extra: Pointer publication makes the new version visible; reclamation keeps the old one alive for existing readers.

---

Q: [Ch04 / Design Selection] Operations on different keys are independent. Which locking design removes unnecessary sharing without requiring a lock-free structure?
A: Per-shard locks.
Extra: A hot key or shard can remain a bottleneck.

---

Q: [Ch04 / Cross-Shard Invariant] An operation must update keys in two different shards together. What rule prevents opposing transfers from deadlocking?
A: Acquire the required shard locks in one global order.
Extra: If both keys map to one shard, lock it only once for a non-recursive mutex.

---

Q: [Ch04 / Conservation Testing] Why can a correct final item count fail to expose a broken concurrent queue?
A: One lost item and one duplicated item can cancel in the total.
Extra: Track unique item IDs and check that each is accounted for exactly once.

---

Q: [Ch04 / Test Sensitivity] Before trusting a repeatedly passing concurrency test, what should you demonstrate about the test?
A: That it detects a deliberately introduced bug of the relevant kind.
Extra: Passing runs add evidence but do not replace an ordering and ownership argument.

---

Q: [Ch04 / Benchmarking] Why should expensive correctness auditing be disabled during performance timing?
A: The measurement may reflect audit overhead and contention instead of the design.
Extra: Run correctness and timing modes separately on the same workload.

---

Q: [Ch04 / Serialized Ceiling] Every operation requires 50 ns of work that only one thread can execute at a time. What is the throughput ceiling?
A: 20 million operations per second.
Extra: `1 / 50 ns`; extra threads cannot overlap the serialized portion, and coherence costs can lower actual throughput.
