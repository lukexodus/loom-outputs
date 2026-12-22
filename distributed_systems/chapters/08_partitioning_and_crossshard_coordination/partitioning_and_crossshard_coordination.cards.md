---
deck: Learning::distributed_systems
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Key Ranges vs Hashes] Why can a range query skip some shards under key-range partitioning, but generally not under hash partitioning?

A: Key ranges preserve sort order, so the boundaries show which shards overlap the query. Hashing scatters neighboring keys.

Extra: "Skip some" does not mean "hit one", because a wide range can overlap many shards.

---

Q: [Ch08 / Partitioning vs Replication] A table is split into shards. Why can one shard elect a new leader while the others keep theirs?

A: Each shard has its own replica group, with its own leader, term and log.

Extra: Partitioning divides the data, while replication copies each division.

---

Q: [Ch08 / Cross-Shard Reads] Every shard replicates correctly. Why can a read across two shards still see a combination that never existed at one instant?

A: Their logs are separate, so nothing automatically picks one shared snapshot point.

Extra: A cross-shard snapshot needs an additional coordination or timestamp mechanism.

---

Q: [Ch08 / Skew] Keys are partitioned by increasing timestamp ranges, and all new events use the current time. Where do the writes go?

A: Mostly to the one shard that owns the newest range.

Extra: Stored data can look balanced across older ranges while current load is badly skewed.

---

Q: [Ch08 / Hot Keys] Why does hash partitioning spread many busy keys but not one extremely busy key?

A: Every request for that key has the same hash and therefore reaches the same shard.

Extra: Hashing distributes distinct keys, not the requests belonging to one key.

---

Q: [Ch08 / Key Splitting] A counter receives 12,000 increments/s and 300 full reads/s. It is split evenly into 6 sub-keys. What load does each sub-key receive?

A: 2,000 writes/s and 300 reads/s.

Extra: Writes are divided, but every full read visits every sub-key; placement on different shards is needed to spread shard load.

---

Q: [Ch08 / Key Splitting] Why is key splitting risky for a balance that must never go below zero?

A: Separate sub-keys provide no atomic check over the whole balance, so concurrent debits can jointly overdraw it.

Extra: Preserving the invariant requires coordination or a scheme that safely allocates a separate budget to each sub-key.

---

Q: [Ch08 / Hot Keys] For a single hot key, what kind of load can read replicas relieve that they cannot spread for writes under leader-based replication?

A: Read load.

Extra: Followers add read capacity at a risk of staleness, while writes still go through one leader and must reach replicas.

---

Q: [Ch08 / Rebalancing] A uniform hash uses `h(key) mod N`, and the cluster grows from 10 to 11 nodes. About what fraction of keys changes owner?

A: About 10/11, or 91%.

Extra: Many moves are between old nodes; a balanced ring or fixed partitions would move about 1/11.

---

Q: [Ch08 / Consistent Hashing] A ring has tokens at 20, 50 and 80. Which token owns a key hashed to 90?

A: The token at 20.

Extra: Ownership goes to the first token at or after the key, wrapping at the end of the ring.

---

Q: [Ch08 / Consistent Hashing] Why is "adding a node moves few keys" insufficient evidence that a ring is well balanced?

A: Movement measures how much ownership changes, not how evenly data or requests are distributed afterward.

Extra: Token placement can cause uneven ranges, and hot keys can skew load even when key counts match.

---

Q: [Ch08 / Fixed Partitions] A system has 64 fixed partitions, each with one owner. What limits the benefit of growing to 100 nodes?

A: At most 64 nodes can be partition owners.

Extra: Fixed partitions change owners without remapping keys, so `P` should be chosen with future cluster size in mind.

---

Q: [Ch08 / Migration Cost] Moving 600 GB at a sustained 100 MB/s takes roughly how long?

A: 6,000 seconds, or 100 minutes (decimal units).

Extra: The migration must also preserve every write acknowledged during that interval.

---

Q: [Ch08 / Ownership Epochs] A router with a stale partition map sends a write to the former owner. What must make this safe?

A: The shard checks the request's ownership epoch against its durable ownership state and rejects the stale request.

Extra: The router then refreshes; safety cannot depend on when it receives the new map.

---

Q: [Ch08 / Shard Handoff] Why must the old owner be fenced before the new owner performs its final catch-up?

A: It prevents writes from being accepted behind the catch-up point and then lost at activation.

Extra: The safe order is fence, finish catch-up, then activate.

---

Q: [Ch08 / Fencing] Why must a shard's fence use the same lock as its write path?

A: Otherwise a write can pass the ownership check, race with the fence, and commit after handoff has passed it.

Extra: The ownership check and write must be protected from an intervening change of owner.

---

Q: [Ch08 / Epochs vs Request IDs] A retried request reaches the correct new owner. Which protects against applying its effect twice: the epoch or the request ID?

A: The request ID.

Extra: The epoch rejects stale ownership; deduplication state for request IDs must survive the handoff.

---

Q: [Ch08 / Local vs Global Indexes] Users frequently search by email, while records are partitioned by user ID. What write cost buys a targeted email lookup?

A: A global email index may require updating a different shard from the record's shard.

Extra: That update can be asynchronous and lag, or synchronous with more waiting and coordination.

---

Q: [Ch08 / Scatter-Gather] A search needs all 50 shards, and each independently has a 1% chance of being slow. About how likely is the search to encounter a slow shard?

A: About 40%, from $1 - 0.99^{50}$.

Extra: Waiting for every shard amplifies individually rare delays.

---

Q: [Ch08 / Index Consistency] Why can local indexes stay aligned with their records yet return an inconsistent search result across shards?

A: Local alignment does not establish one common snapshot across all shards.

Extra: Index-to-record consistency and cross-shard consistency are separate guarantees.

---

Q: [Ch08 / 2PC Voting] Why must a participant durably record `PREPARED` before sending YES?

A: After a crash, it must still remember its promise and be able to carry out a commit.

Extra: Sending first could let the coordinator commit using a promise the participant later forgets.

---

Q: [Ch08 / 2PC In-Doubt] A participant has voted YES but times out waiting for the decision. Why can't it abort?

A: The coordinator may already have decided COMMIT, and another participant may have applied it.

Extra: A timeout reveals silence, not the transaction's outcome.

---

Q: [Ch08 / 2PC Recovery] An in-doubt participant finds a peer that has not voted. How can the transaction be finished safely?

A: The peer durably aborts and refuses to vote YES later; the in-doubt participant can then abort.

Extra: Without every participant's YES, the coordinator cannot validly have decided COMMIT.

---

Q: [Ch08 / 2PC Blocking] The coordinator is unreachable, and every reachable participant is only `PREPARED`. Why does querying them not resolve the transaction?

A: None knows whether the coordinator recorded COMMIT or ABORT.

Extra: Progress waits for the decision to become recoverable and communicable.

---

Q: [Ch08 / Atomicity vs Isolation] A system uses 2PC but no concurrency control. Which property is still missing: all-or-nothing outcome or isolation?

A: Isolation.

Extra: 2PC agrees on commit or abort; locking or another mechanism controls interaction with other transactions.

---

Q: [Ch08 / Replicated Commit] What failure does replicating the 2PC coordinator with consensus help it survive?

A: Failure of a minority of its replicas, including its leader.

Extra: If a majority is unavailable or the group is unreachable, prepared participants can still block while holding locks.

---

Q: [Ch08 / 2PC vs Sagas] Why can another user act on a half-finished saga, unlike data protected by a lock-based 2PC transaction?

A: A saga commits each local step and releases its transaction locks before the whole workflow finishes.

Extra: The cross-shard invariant may be visibly false between steps.

---

Q: [Ch08 / Compensation] A saga credits an account, the recipient spends the money, and a later step fails. Why is a compensating debit not equivalent to rollback?

A: It adds a new action and cannot undo decisions or effects based on the earlier credit.

Extra: Compensation may repair business state, but it does not provide isolation.

---

Q: [Ch08 / Saga Timeouts] A payment request times out. Why should the saga resolve its status or safely retry it before compensating?

A: The payment may have failed, succeeded with its reply lost, or still be in progress.

Extra: Reuse the same operation ID so retries do not create another payment.

---

Q: [Ch08 / Bounded Clocks] After choosing commit timestamp $s$ as the interval's latest value, why wait until the earliest possible time exceeds $s$ before exposing the result?

A: To ensure true time has passed $s$, so later transactions receive larger timestamps.

Extra: This relies on every clock interval actually containing true time.

---

Q: [Ch08 / Clock Uncertainty] Why can increasing $\varepsilon$ reduce throughput for conflicting transactions?

A: Commit wait grows to about $2\varepsilon$, which lengthens lock holding.

Extra: Better clocks shrink the wait but cannot make uncertainty zero.

---

Q: [Ch08 / Broken Clock Bounds] Claimed $\varepsilon=4$ ms. T2 starts 3 ms after T1 becomes visible. T1's clock is 9 ms fast and T2's is 3 ms slow. Are their timestamps ordered correctly?

A: No. The 12 ms relative error exceeds $2\varepsilon+g=11$ ms, so T2 gets the smaller timestamp.

Extra: Here $g$ is the real-time gap; commits can succeed without any error revealing the violated bound.
