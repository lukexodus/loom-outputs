---
deck: Learning::distributed_systems
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Three Disasters] Replica A confirms Mia's deposit. The copy to replica B is only delayed, and she then reads from B. Can she get a stale read without any partition?
A: Yes. Delay alone is enough if the read reaches the lagging replica.
Extra: The read is stale because the write was confirmed before the read began, yet the reply omits it.

---

Q: [Ch1 / Partition vs Crash] A backup takes over as writer when it cannot reach the primary. Why is this riskier under a partition than after a real crash?
A: The primary may still be running and accepting writes, which produces split-brain.
Extra: From the backup's side of the cut, silence alone does not show which case it is in.

---

Q: [Ch1 / Forked Writes] Both sides of a partition confirm a different write to the same item. After healing, the merge keeps only one value. What anomaly results?
A: A lost update: a confirmed write disappears.
Extra: The damage comes from forked writes combined with a merge rule that discards one of them.

---

Q: [Ch1 / Replication] Why can adding a second copy make a system less correct?
A: The copies can disagree, which is a failure a single copy could not have.
Extra: Whether replication helps depends on the rules for reads, writes, and takeover.

---

Q: [Ch1 / Timeouts] A sends "charge $20" to B and times out. What may A conclude about whether the charge happened?
A: Nothing. The outcome is unknown.
Extra: It may be done, never going to be done, or not done yet.

---

Q: [Ch1 / Indistinguishability] In one run B's reply is lost, and in another B never got the request. A observes the same thing in both. Why can't a smarter rule at A treat them differently?
A: A's decision depends only on what A observes, so the same view gives the same decision.
Extra: Telling the runs apart requires new information, such as a later answer from B or from a durable record.

---

Q: [Ch1 / Failure Detectors] You shorten a heartbeat timeout from 10 s to 1 s. What do you pay for faster crash detection?
A: More false suspicions of nodes that have not crashed.
Extra: Lengthening the timeout reverses the trade.

---

Q: [Ch1 / Failure Detectors] With no upper limit on delay, why can't a large enough timeout eliminate false suspicion?
A: For any finite T, a healthy node's heartbeat can take longer than T.
Extra: A guarantee against false suspicion needs a promised timing limit, not just a generous constant.

---

Q: [Ch1 / Deduplication] A server saves a charge, then saves the request ID as a separate write. It crashes between them. What does a retry do?
A: It charges again, because no record says the request was handled.
Extra: The effect and the ID must be saved in one atomic write before the reply.

---

Q: [Ch1 / Deduplication] A server saves the request ID, then saves the charge as a separate write. It crashes between them. What does a retry do?
A: It skips the charge as a duplicate, so the charge never happens.
Extra: Reordering separate writes changes the failure but does not close the gap.

---

Q: [Ch1 / Concurrent Retries] Two copies of one request run at once, and both find its ID unsaved. What property was missing?
A: Checking the ID and recording it with the effect must be one atomic step.
Extra: A uniqueness constraint inside the same transaction can let only one copy commit.

---

Q: [Ch1 / Request IDs] A client generates a fresh request ID on every retry. Why does server-side deduplication fail?
A: The server sees each retry as a new intention.
Extra: The ID names what the user meant to do once, not the individual message.

---

Q: [Ch1 / Late Copies] "Set address to X" is safe to apply twice in a row. Why can a late retry of it still be harmful?
A: It can overwrite a newer address set in the meantime.
Extra: Repeating a set is harmless only if no newer write can fall between the copies, or if old writes are rejected.

---

Q: [Ch1 / External Effects] A handler sends an email, then atomically saves the request ID and database change. Where can a retry still duplicate work?
A: A crash after the send but before the commit causes the email to be sent again.
Extra: An effect outside the atomic write needs its own protection, such as deduplication at the receiver.

---

Q: [Ch1 / Timing Models] How does an asynchronous system differ from a merely slow one with a known delay limit?
A: The asynchronous model gives no limit to rely on.
Extra: A slow system with a known, reliable limit can still be synchronous.

---

Q: [Ch1 / Timing Models] What does partial synchrony promise that asynchrony does not?
A: Timing limits exist, although the protocol does not know their value or when they start to hold.
Extra: The two standard forms are an unknown limit, or a known limit that holds only after an unknown time.

---

Q: [Ch1 / System Models] Under crash-stop faults and no message loss, what additional assumption lets silence prove a crash?
A: A known time limit that always holds.
Extra: If a long pause can exceed the limit, a running node can be declared dead.

---

Q: [Ch1 / Crash-Recovery] A node votes, keeps the vote only in memory, restarts, and votes again. What can this break?
A: Two groups can choose different values.
Extra: A vote must be durable before it is announced if recovery is in the fault model.

---

Q: [Ch1 / Byzantine Faults] Two majorities share only one node, and that node lies. Why does majority intersection no longer protect agreement?
A: It can tell each majority something different.
Extra: Intersection helps only if the shared node carries information faithfully.

---

Q: [Ch1 / Design Review] A design is proven correct for crash faults. A node starts sending corrupted votes. What does the proof guarantee now?
A: Nothing from that proof applies, because its fault assumption is violated.
Extra: "Fault-tolerant" always needs the question "tolerant of which faults, and how many?"

---

Q: [Ch1 / Safety vs Liveness] Why can a finite execution prove a safety violation but not a liveness violation?
A: The bad event has already happened, while the awaited good event could still happen later.
Extra: A liveness counterexample is an endless run, often drawn as a lasso.

---

Q: [Ch1 / Deadlines] Is "every request is answered within 2 seconds" a safety or a liveness property?
A: Safety.
Extra: Once 2 seconds pass without a reply, no future event can repair the violation.

---

Q: [Ch1 / Safety and Liveness] A payment service rejects every request and so never double-charges. Why is "never double-charge" an incomplete specification?
A: A safety property can be met by doing nothing useful, so a liveness goal is also needed.
Extra: The goal must demand success under stated conditions, since "eventually reply" would accept a rejection.

---

Q: [Ch1 / Liveness Assumptions] Why must "every payment eventually completes" state assumptions about the network?
A: A network that blocks communication forever can prevent all progress.
Extra: A typical assumption is that a failed link eventually recovers and stays usable long enough.

---

Q: [Ch1 / Two Generals] In a shortest successful protocol run, the last message is lost. Why must its intended receiver still act as before?
A: The sender cannot detect the loss, so it acts as before, and agreement forces the receiver to match it.
Extra: That message was therefore unnecessary, which contradicts the protocol being shortest.

---

Q: [Ch1 / Two Generals] Why does adding one more acknowledgment fail to create certainty?
A: The new acknowledgment becomes the last message, and its sender cannot know it arrived.
Extra: More acknowledgments move the uncertainty without removing it.

---

Q: [Ch1 / Two Generals] A link loses only one message in a billion. Why is certain agreement still not guaranteed?
A: The critical last message can still be the one that is lost.
Extra: Low probability of failure is a different promise from guaranteed delivery.

---

Q: [Ch1 / Weakened Guarantees] With retries, durable records, and request IDs, both parties can eventually act. What must you assume about the link?
A: It recovers enough for the retried messages to get through.
Extra: The design gives up any fixed deadline, and both parties may not act at the same time.
