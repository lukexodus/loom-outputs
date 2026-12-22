---
deck: Learning::distributed_systems
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Log Shipping] Why does a follower accept only the entry at `position + 1`?
A: It prevents gaps and double application, so its log stays a prefix of the leader's.
Extra: The check covers only the index, so it relies on the leader never putting a different entry at a used index.

---

Q: [Ch3 / Log Shipping] A leader sends entry 8 before storing it, crashes, restarts, and gives index 8 to a different command. What goes wrong at a follower that received the first one?
A: It keeps the old entry 8 and will not accept the new one, so the two histories silently differ.
Extra: Storing durably before sending protects the rule that an index never changes meaning.

---

Q: [Ch3 / Log Shipping] A write sets `expires_at = now() + 1h`. What should the leader put in the replication log?
A: The concrete expiry value it chose, not the instruction to call `now()`.
Extra: The same commands in the same order give the same state only if the commands are deterministic.

---

Q: [Ch3 / Log Shipping] A bad `DELETE` hits the leader. Why can't a healthy, faithful follower be your recovery copy?
A: It copies and applies the delete too.
Extra: Replication preserves the leader's history, mistakes included; recovering earlier state needs a backup.

---

Q: [Ch3 / Acknowledgement] Synchronous vs asynchronous acknowledgement: what decides which one a write used?
A: Whether the leader waited for a follower's report before saying OK.
Extra: Followers may receive the log in both cases; the difference is what OK depends on.

---

Q: [Ch3 / Acknowledgement] The leader waits for follower F1 before OK. F1 has the write, F2 does not, and the leader dies. When is the confirmed write still lost?
A: When you continue from F2.
Extra: The data-loss window is measured against the copy you continue from, not against any copy that happens to exist.

---

Q: [Ch3 / Acknowledgement] Why can requiring every follower before OK be worse than requiring fewer?
A: One dead required follower can stop all new confirmations.
Extra: Each added requirement buys another protected copy at the price of another thing that can stall writes.

---

Q: [Ch3 / Acknowledgement] A client's write times out with no OK. How should it retry safely?
A: Resend it with the same request ID.
Extra: No OK means the outcome is unknown, not that the write failed; the ID lets the system recognize a duplicate.

---

Q: [Ch3 / Read-Your-Writes] A write is at log position $w$. What must be true of replica R before it serves the writer's next read?
A: $a_R \ge w$, where $a_R$ is the position R has **applied**.
Extra: An entry that is stored but not yet applied is still invisible to reads.

---

Q: [Ch3 / Read-Your-Writes] "For 5 seconds after a write, read from the leader; then use any follower." Why is this not a guarantee?
A: Asynchronous replication puts no upper limit on lag, so a follower can still be behind after 5 seconds.
Extra: If followers apply more slowly than writes arrive, the backlog grows past any fixed window.

---

Q: [Ch3 / Read-Your-Writes] A user posts on a phone, then reads on a laptop, and the position check passes on a stale follower. What was missing?
A: The write's position was never carried to the router for the laptop's read.
Extra: The check can only be as good as the required position it is given; lost client storage causes the same failure.

---

Q: [Ch3 / Monotonic Reads] A user sees a comment, refreshes, and it is gone, though nobody deleted it. What replication cause fits?
A: The second read went to a follower that lags further than the first one.
Extra: Each follower can be a valid prefix while switching between them moves the user's view backward.

---

Q: [Ch3 / Read Guarantees] Read-your-writes vs monotonic reads: which one covers another user's comment vanishing on your refresh?
A: Monotonic reads.
Extra: Read-your-writes protects only your own writes; monotonic reads keeps whatever you have seen from disappearing.

---

Q: [Ch3 / Consistent Prefix] Every follower applies one log in order. How can a page still show a reply without its question?
A: The page reads the question from a lagging replica, then the reply from a fresher one.
Extra: In-order application preserves cause before effect only within one snapshot of one log.

---

Q: [Ch3 / Failover] A follower's timeout on the leader expires. What has it actually learned?
A: Only that it has not heard from the leader in time; death is a suspicion, not a fact.
Extra: Promoting on a false suspicion can leave two nodes acting as leader.

---

Q: [Ch3 / Failover] What is the trade-off in lengthening the failure-detection timeout?
A: Fewer false suspicions, but a longer wait without a leader after a real failure.
Extra: A timeout tunes how often you guess wrong; it cannot make the guess certain.

---

Q: [Ch3 / Failover] Lag vs divergence: how do you tell them apart between two logs?
A: A lagging log is a shorter prefix; diverged logs hold different entries at the same position.
Extra: Lag is repaired by sending the missing entries; divergence cannot be fixed by appending alone.

---

Q: [Ch3 / Epochs] A new leader holds epoch 8. A storage node never heard of epoch 8 and gets a write from the old epoch-7 leader. Does the epoch scheme stop it?
A: No, not if 7 is still the highest epoch that node has recorded.
Extra: An epoch protects only where it is received, remembered, and compared.

---

Q: [Ch3 / Failover] Why can a majority of promises protect a write that a majority had saved before OK?
A: Any two majorities of the same group share at least one node, so some promiser has the write.
Extra: Survival also needs durable epochs and choosing the right log; overlap alone does not select it.

---

Q: [Ch3 / Failover] Why can "longest log wins" discard an acknowledged write after repeated failovers?
A: An old leader's log can be longer with never-acknowledged entries than a newer log holding the acknowledged write.
Extra: The rule was justified only for a first failover; length says nothing about which leadership period wrote the entries.

---

Q: [Ch3 / Leases] A worker confirms its lease is valid, then writes. Why is that check insufficient?
A: It can pause between check and write, and resume after the lease has passed to someone else.
Extra: The client cannot close this gap alone; the resource must reject outdated requests.

---

Q: [Ch3 / Fencing] Why must the token comparison and the data write be one atomic step at the resource?
A: Otherwise a newer token can be admitted between the old request's check and its write.
Extra: A separate check recreates the check-then-act gap inside the resource.

---

Q: [Ch3 / Fencing] A storage service restarts and forgets the highest token it admitted. What becomes possible?
A: A stale holder with a lower token can be admitted again.
Extra: The highest token must be as durable as the protection it provides.

---

Q: [Ch3 / Fencing] Holder 34 reads a record without sending its token, then stale holder 33 writes it before 34 writes. Why is 33 accepted?
A: The resource has not yet seen token 34, so 33 is not lower than anything admitted.
Extra: Token-check the reads that writes depend on; otherwise 34 can overwrite from an outdated read.

---

Q: [Ch3 / Fencing] A worker's write is rejected for an old token. Why is resending the same data under a new lease unsafe?
A: The data may have changed, so the worker must read again and redo its work.
Extra: Rejection protects the resource; it does not complete the rejected job.

---

Q: [Ch3 / Outside Effects] A lease holder charges cards through an external API that cannot check fencing tokens. What do you ask of that API?
A: What duplicate or condition check it offers, such as a key that identifies the same charge across holders.
Extra: Without a check at the resource, do not call the operation "fenced".

---

Q: [Ch3 / Leases vs Fencing] What does the lease decide, and what does it leave to the resource?
A: The lease decides who should go next; the resource decides whose request still counts.
Extra: A lease expiring does not stop the old holder from sending requests.
