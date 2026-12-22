---
deck: Learning::distributed_systems
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Guarantees] A product brief says bookings must be "consistent." What should you ask for before choosing a mechanism?
A: The trace that must never happen.
Extra: A forbidden trace can be tested against a design, but the word "consistent" cannot.

---

Q: [Ch9 / Guarantees] Why is a safety property alone an inadequate promise for a booking operation?
A: A system that refuses every request satisfies it.
Extra: A liveness property is needed to require progress under stated conditions.

---

Q: [Ch9 / Safety vs Liveness] Is "every request gets a reply within 2 seconds" safety or liveness?
A: Safety.
Extra: A finite trace shows the violation once the deadline passes; meeting it relies on stated timing assumptions.

---

Q: [Ch9 / Safety vs Liveness] Why can't "replicas eventually converge" serve as a promise against stale reads?
A: It is a liveness property, so a stale read in a finite trace does not violate it.
Extra: Convergence can always still happen later.

---

Q: [Ch9 / Timeouts] A booking request times out. How should the client retry it?
A: With the same request ID, because the outcome is unknown.
Extra: The booking may have committed and only the reply been lost, so the server must deduplicate by that ID.

---

Q: [Ch9 / Cross-Item Invariants] A user may hold at most 4 seats. Each seat record is linearizable, and the user holds 3. How can they end up with 5?
A: Two concurrent bookings for different seats each check the count, see 3, and commit.
Extra: Per-item protection does not order operations that share an invariant across items.

---

Q: [Ch9 / Commit Latency] Five replicas, including the leader, finish a durable write at 2, 4, 9, 40 and 45 ms, measured from the leader. When can a majority commit?
A: At 9 ms.
Extra: Commit waits for the third finish, not the fastest or slowest; add the client round trip for client-side latency.

---

Q: [Ch9 / Degraded Latency] Replica finish times are 2, 4, 9, 40 and 45 ms. What is majority commit latency after the 4 ms replica is lost?
A: 40 ms.
Extra: The quorum is still 3 of the original 5, so a slower replica must complete it.

---

Q: [Ch9 / Placement] With 5 replicas and majority quorum, what is the most one failure domain may hold if commits must survive its loss?
A: 2 replicas.
Extra: The limit is $N - Q$, because $Q$ replicas must remain outside the failed domain.

---

Q: [Ch9 / Availability Floor] Three of 5 replicas share a zone that is down with probability 0.001. What does this imply for majority-write unavailability?
A: It is at least 0.001.
Extra: Losing that zone removes the majority, however reliable the individual machines are.

---

Q: [Ch9 / Quorum Size] Why does going from 3 to 4 majority-voting replicas not increase the number of failures tolerated?
A: The quorum rises from 2 to 3, so only one failure is still tolerated.
Extra: With equal, independent failure probabilities, the extra machine slightly worsens quorum availability.

---

Q: [Ch9 / Independence] Why is the independent-failure estimate $U_3$ invalid when two of three replicas share a rack?
A: One rack failure can remove both together, and with them the majority.
Extra: Model the shared domain case first, then count independent machine failures among survivors.

---

Q: [Ch9 / Planes] A component decides which replica group owns each section but does not serve bookings. Is it data plane or control plane?
A: Control plane.
Extra: It arranges how requests are served, while the data plane serves them.

---

Q: [Ch9 / Boundary Guarantee] Routers cache which group owns a section. Why must the group still check ownership when committing?
A: A stale router could otherwise get the old group to accept while the new group also accepts, causing a double sale.
Extra: Cached ownership is information that has left its enforcer, so it can be out of date.

---

Q: [Ch9 / Handover] Why put the handover seal in the old group's log instead of relying only on a routing update?
A: The log orders every old-group booking either before or after the seal.
Extra: Bookings ordered after the seal must be rejected; routers need not all update at once.

---

Q: [Ch9 / Derived State] Why derive a second store's update from the first store's durable log rather than issue two independent writes?
A: A crash between independent writes can leave a permanent mismatch, while a log consumer can resume.
Extra: Replayed updates must be safe to apply more than once.

---

Q: [Ch9 / Read Your Writes] A user books, then an asynchronous index omits the booking. How can the next read include it without making indexing synchronous?
A: Pass the commit's log position with the user and serve the read only from an index that has reached it.
Extra: A lagging index must wait or route elsewhere, trading latency or availability for the guarantee.

---

Q: [Ch9 / Gray Failure] A leader's heartbeats arrive on time but its disk makes writes very slow. Why might no election occur?
A: The detector checks the healthy heartbeat path, not the slow work path.
Extra: Health verdicts depend on who observes and what they test.

---

Q: [Ch9 / Asymmetric Partition] In Raft without PreVote, how can a follower that can send but not receive disrupt a healthy leader?
A: It repeatedly times out and sends higher-term vote requests, forcing the leader to step down.
Extra: PreVote stops the term increases because this follower cannot hear a majority's approval.

---

Q: [Ch9 / Asymmetric Partition] Why can writes stall without an election when a leader can send to followers but cannot hear them?
A: Followers still receive heartbeats, while the leader receives no acknowledgements.
Extra: A CheckQuorum rule makes the leader step down, allowing the others to elect a replacement.

---

Q: [Ch9 / Retry Storm] Capacity is 1,000 attempts/s and new demand is 400 requests/s. During timeouts, does a limit of 2 or 3 total attempts ensure backlog can drain after the trigger?
A: A limit of 2.
Extra: Worst-case load is 800/s with 2 attempts and 1,200/s with 3; this assumes capacity has recovered to 1,000/s.

---

Q: [Ch9 / Backoff] What does a retry limit control that jitter alone does not?
A: The total number of attempts per request.
Extra: Jitter spreads retries to reduce spikes but does not cap their number.

---

Q: [Ch9 / Deduplication] Why can idempotent, deduplicated retries still prevent recovery from overload?
A: Each duplicate still consumes capacity, even if its effect is applied once.
Extra: Deduplication protects correctness, while retry limits and backoff control demand.

---

Q: [Ch9 / Attack] A design promotes a standby when heartbeats stop. What pause-based trace should you try first?
A: Pause the old leader, promote the standby, then wake the old leader and let it write.
Extra: Missing heartbeats do not prove death; the resource must reject the old leader, for example by checking fencing tokens.

---

Q: [Ch9 / Attack] A consumer applies an effect and then records the message ID. Where should you inject a crash?
A: Between the effect and the record, then redeliver the message.
Extra: Unless the two are atomic or the effect is idempotent, redelivery can apply it twice.

---

Q: [Ch9 / Attack] A store resolves conflicting writes by newest wall-clock timestamp. What fault targets this rule?
A: Make one writer's clock fast.
Extra: A causally earlier write can then beat a later one.

---

Q: [Ch9 / Audit Verdicts] You tried many faults and found no violating trace, but cannot name rules that block all attempts. What is the verdict?
A: OPEN.
Extra: ARGUED requires a blocking argument; failed searches alone do not provide one.

---

Q: [Ch9 / Counterexamples] How does a liveness counterexample differ in shape from a safety counterexample?
A: Liveness needs a waiting pattern that can continue forever; safety needs only a finite bad trace.
Extra: Any finite wait could still be followed by progress.

---

Q: [Ch9 / Load-Bearing Mechanism] How can an experiment show that a rule is actually needed for a claim?
A: Remove the rule and reproduce a violation under the stated fault budget.
Extra: Passing tests with the rule present do not show that the rule caused them to pass.

---

Q: [Ch9 / Hostile Review] A reviewer asks what happens if a replica lies, but your design assumes crash, omission and partition faults. How do you answer?
A: Concede that Byzantine behavior is outside the design's fault model.
Extra: The existing mechanisms make no promise against arbitrary false messages.

---

Q: [Ch9 / Concede and Repair] After proposing a fix for a conceded flaw, what must happen before you claim the other guarantees still hold?
A: Recompute the audit for the repaired design.
Extra: A repair changes the design and can weaken another guarantee.

---

Q: [Ch9 / Mechanisms] Why is naming a database insufficient to defend a durability claim?
A: Its guarantee depends on configuration, so you must name the rule that enforces durability.
Extra: The same product can acknowledge writes before or after they reach the required durable copies.

<!-- Source note: the last anchor was cut off at "illustrativ"; no cards were drawn from any missing text. -->
