---
deck: Learning::distributed_systems
tags: [weave, ch04]
status: draft
---

Q: [Ch04 Histories / Real-time order] A write of `x=1` is invoked at t=0 and gets its response at t=10. A read of `x` (initially 0) is invoked at t=5. Must a linearizable register return 1?
A: No. The operations overlap, so the read may return 0 or 1.
Extra: Real time forces "A before B" only when $\text{res}(A) < \text{inv}(B)$; sending first is not enough.

---

Q: [Ch04 Histories / Timeouts] Why should a timed-out write stay pending in a history instead of being recorded as failed?
A: The client cannot tell whether it has taken effect, never will, or will take effect later.
Extra: Deleting it can make a later, legal read of its value look like it came from nowhere.

---

Q: [Ch04 Histories / Evidence] A server log shows a write applied before a read began. Why is this not enough to say the client's history required the read to see it?
A: Applying a write at a server is different from the client receiving its response before invoking the read.
Extra: Verdicts rest on client-visible invocations and responses, and the response may have arrived late or never.

---

Q: [Ch04 Histories / Clock uncertainty] Two machines each have clocks within $\varepsilon$ of true time. How far apart must their timestamps be to prove which event came first?
A: More than $2\varepsilon$.
Extra: The two clocks can be wrong in opposite directions, so their errors add.

---

Q: [Ch04 Histories / Real time vs happens-before] Operation A finishes before B starts on a global timeline. Why does this not show that A happens-before B?
A: Happens-before needs a chain of process order and messages from A to B; elapsed time alone creates none.
Extra: Unrelated clients can act minutes apart and still be causally concurrent.

---

Q: [Ch04 Histories / Sequential register rule] In a history with no overlapping or pending operations, what value must a register read return?
A: The value of the latest write before it, or the initial value if there is none.
Extra: With no overlap, real time leaves no ordering choices.

---

Q: [Ch04 Linearizability / Linearization points] Why can two overlapping operations be ordered either way?
A: Each may take effect at any instant inside its own window, and overlapping windows allow either instant to come first.
Extra: The chosen order must still give every read a legal result.

---

Q: [Ch04 Linearizability / New-old inversion] A write of `x=1` (initially 0) is still pending. Read R1 returns 1; read R2, invoked after R1's response, returns 0. No other writes occur. Is this linearizable?
A: No. R1 places the write before itself, and R2 must come after R1, so R2 must see 1.
Extra: Overlap with a write gives freedom only until the chosen order constrains later operations.

---

Q: [Ch04 Linearizability / Visibility boundary] Can a system be linearizable while its replicas temporarily hold different values?
A: Yes, if no client can observe a result that a single copy could not have produced.
Extra: The contract judges client-visible histories, not internal replica equality.

---

Q: [Ch04 Linearizability / Transactions] A transfer is two separate linearizable writes: debit, then credit. Why can another client still see the money missing?
A: Each write is atomic on its own, but linearizability does not group the two.
Extra: Multi-operation atomicity and isolation need a transaction guarantee.

---

Q: [Ch04 Linearizability / Safety] Does a register that never answers any request violate linearizability?
A: No. Linearizability restricts the answers given; it does not require any.
Extra: A requirement to respond is a separate liveness property, which CAP availability supplies.

---

Q: [Ch04 Linearizability / Design review] A leader acknowledges writes before replicating them, and followers serve reads. What client history exposes the problem?
A: A write receives its response, then a read invoked afterwards at a lagging follower returns the old value.
Extra: Ask whether a later read can be answered by someone who has not heard of the completed write.

---

Q: [Ch04 Weaker Contracts / Sequential vs linearizable] A write of `x=1` completes, then another client reads the initial value 0. With no other operations, why is this sequentially consistent?
A: The single legal line may put the read before the write.
Extra: Sequential consistency keeps each client's order but ignores real time between clients.

---

Q: [Ch04 Weaker Contracts / Causal vs sequential] Two causally unrelated writes set `x=1` and `x=2`. One client reads 1 then 2; another reads 2 then 1. Which model permits this: causal or sequential?
A: Causal only.
Extra: Causal gives each client its own line for concurrent writes; sequential needs one line shared by all.

---

Q: [Ch04 Weaker Contracts / Causal transfer] Bob reads Alice's post and replies. Carol sees the reply, then finds the post missing (it was never deleted). Which guarantee has been violated: causal or only linearizable-level freshness?
A: Causal consistency, because Carol saw an effect without its cause.
Extra: A replica preserves this by holding back the reply until its causes are applied.

---

Q: [Ch04 Weaker Contracts / Eventual] A replica is still stale an hour after the last write. Why does this finite observation not disprove eventual consistency?
A: Eventual consistency sets no deadline, so agreement may still come later.
Extra: A freshness limit must be promised separately, such as a bounded-staleness guarantee.

---

Q: [Ch04 Weaker Contracts / Causal vs convergence] Why can a plain causally consistent store leave replicas disagreeing forever?
A: Concurrent writes may be applied in different orders, and nothing requires them to be reconciled.
Extra: Causal order covers only causally related writes; adding convergence gives "causal+".

---

Q: [Ch04 Weaker Contracts / Convergence] Every replica eventually receives every update. Why might they still not converge?
A: They may combine concurrent updates differently, for example by keeping whichever arrived last.
Extra: Convergence also needs a rule that gives the same result from the same set of updates.

---

Q: [Ch04 Weaker Contracts / Shared log] Writes go through one shared log, and each client reads from a sticky replica that has caught up with that client's past. Why is this not necessarily linearizable?
A: The replica may lag behind a write that another client has already completed.
Extra: The log and sticky, caught-up reads give sequential consistency, not real-time freshness across clients.

---

Q: [Ch04 CAP / Consistency] A causally consistent store answers at every replica during a partition. Why does this not disprove CAP?
A: CAP's "C" means linearizability, which causal consistency does not provide.
Extra: CAP's impossibility result says nothing by itself against weaker models.

---

Q: [Ch04 CAP / Availability] A non-crashed node cut off by a partition quickly returns "unavailable, retry later". Is it available in the CAP sense?
A: No. CAP availability requires a real response to the request, not a refusal.
Extra: A fast error is good failure handling but does not complete the operation.

---

Q: [Ch04 CAP / Majority quorum] A majority-quorum system keeps serving on the majority side of a partition. Why is it still not CAP-available?
A: Non-crashed nodes on the minority side cannot complete requests.
Extra: CAP availability covers every non-crashed node, not most nodes or most users.

---

Q: [Ch04 CAP / Proof intuition] Why can't both sides of a total partition answer every request and stay linearizable?
A: A write can complete on one side, and a later read on the other has no way to learn of it.
Extra: That read starts after the write's response, so returning the old value breaks real-time order.

---

Q: [Ch04 CAP / Partitions] Why is "we choose consistency and availability, and opt out of partitions" not a valid design choice?
A: Partitions are network behaviour the design cannot forbid; it can only decide how to respond.
Extra: Better networking makes partitions rarer, not impossible.

---

Q: [Ch04 PACELC / Else branch] With a healthy but slow inter-region link, why can linearizability still cost latency?
A: An operation may have to wait for cross-region coordination, because answering before news arrives risks staleness.
Extra: PACELC: during a Partition choose Availability or Consistency; Else choose Latency or Consistency.

---

Q: [Ch04 CAP / Timeouts] A replica waits 200 ms for its peer, then answers alone. What has this policy traded away?
A: The linearizability guarantee, in exchange for getting an answer.
Extra: The replica cannot tell a delayed message from a partition; a longer timeout only postpones the choice.

---

Q: [Ch04 CAP / Neither CP nor AP] A single-leader store serves reads from asynchronous followers and accepts writes only at the leader. Why is it neither CP nor AP during a partition?
A: Follower reads can be stale, and nodes cut off from the leader cannot complete writes.
Extra: Giving up one property does not automatically provide the other.
