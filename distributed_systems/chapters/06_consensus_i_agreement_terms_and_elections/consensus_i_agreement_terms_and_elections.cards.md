---
deck: Learning::distributed_systems
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Consensus Properties] A cluster runs forever and no node ever decides. Which of agreement, validity and termination is violated?
A: Only termination.
Extra: With no decisions, nothing can conflict or be invented, so both safety properties hold.

---

Q: [Ch06 / Validity] A protocol makes every node decide `abort`, although every node proposed `commit`. Why is this not consensus despite perfect agreement?
A: It violates validity: the decision did not come from any proposal.
Extra: Validity rules out trivial protocols that agree by ignoring their inputs.

---

Q: [Ch06 / Reply Majorities] Five nodes vote A, A, B, B, B, and each decides the majority value of the first three votes it hears. How can two correct nodes disagree?
A: One hears A, A, B and decides A, while another hears B, B, A and decides B.
Extra: A majority of *replies* depends on delivery order, unlike a majority of all members.

---

Q: [Ch06 / Vote Consistency] In a three-node vote, nodes 1 and 2 vote A and B. Why is agreement lost if node 3 tells node 1 "A" but tells node 2 "B"?
A: Node 1 sees a majority for A and node 2 sees a majority for B.
Extra: Majority overlap protects agreement only if the shared node tells everyone the same vote.

---

Q: [Ch06 / One-Shot Voting] Five nodes hold one majority vote: two choose A, two choose B, and one crashes before voting. What goes wrong?
A: No value reaches three votes, so the protocol is stuck and termination fails.
Extra: Changing votes or lowering the threshold without further safeguards can break agreement.

---

Q: [Ch06 / FLP Scope] What specific guarantee does FLP rule out for a deterministic protocol in an asynchronous system where one process may crash?
A: Guaranteed termination while also preserving agreement and validity.
Extra: It does not say consensus usually fails to finish in practice, or that safety must be violated.

---

Q: [Ch06 / FLP Mechanism] Why does tolerating one crash give an asynchronous scheduler a way to delay a decision?
A: The protocol must proceed without any one process, so the scheduler can make a pivotal live process look crashed and keep the outcome open.
Extra: In an asynchronous system, slow and crashed cannot be told apart by waiting.

---

Q: [Ch06 / Bivalence] What makes a protocol state "open" (bivalent) rather than already settled?
A: Both decision values are still reachable from it.
Extra: A state can be settled in fact before any node knows which value it is settled on.

---

Q: [Ch06 / Partial Synchrony] Under partial synchrony, what is gained once delays become bounded after GST?
A: Live processes can hear each other in time, so the protocol can make progress.
Extra: GST is unknown to the protocol, so safety must hold both before and after it.

---

Q: [Ch06 / Randomization vs FLP] Why does a randomized protocol that terminates with probability 1 not contradict FLP?
A: FLP concerns guaranteed termination by deterministic protocols; coin flips give only a probabilistic guarantee.
Extra: Non-terminating runs may still exist, but they have total probability zero.

---

Q: [Ch06 / Timeout Design] A design says: "After 500 ms of silence the leader is dead, so a replacement may safely act alone." What is the flaw?
A: Safety depends on timing: a merely slow leader may still be acting.
Extra: A timeout should start an election attempt; voting rules must supply safety.

---

Q: [Ch06 / Raft Terms] Nodes A and C both believe they are leader at the same moment in a correct Raft cluster. What must be true of their terms?
A: Their terms are different.
Extra: "At most one leader per term" does not mean at most one self-believed leader at a time.

---

Q: [Ch06 / Stale Leader] A term-3 leader is partitioned away while the majority elects a term-4 leader. In basic Raft, what makes the old leader step down?
A: Receiving a message that carries a higher term.
Extra: A new election elsewhere changes nothing on the old leader until that news reaches it.

---

Q: [Ch06 / Lower Term] A follower at term 5 receives a heartbeat from a term-3 leader. Why reply with a refusal instead of silently accepting it?
A: The refusal carries term 5, telling the stale leader to step down.
Extra: Accepting it would recognize authority from an expired leadership era.

---

Q: [Ch06 / Partitions] A five-node cluster splits into connected groups of 2, 2 and 1. What can happen to leadership and terms?
A: No new leader can be elected, although terms may keep rising.
Extra: A leader from before the split may still believe it leads, but no group can form a new majority.

---

Q: [Ch06 / PreVote] What problem with an isolated node does PreVote address?
A: It stops the node from repeatedly raising its term when it cannot win an election.
Extra: Otherwise its inflated term can force a healthy leader to step down after reconnection.

---

Q: [Ch06 / Byzantine Boundary] Why can a lying node disrupt basic Raft just by announcing a huge term?
A: Other nodes trust the term, adopt it and step down.
Extra: Basic Raft assumes nodes follow the protocol; it is not Byzantine fault tolerant.

---

Q: [Ch06 / Election Safety] Why can two candidates not both win the same term, even if messages are badly delayed?
A: Their majorities would share a voter, and each node votes for at most one candidate per term.
Extra: This relies on a fixed membership and on voters remembering their votes.

---

Q: [Ch06 / Randomized Timeouts] If all Raft election timeouts are made identical, is safety or progress put at risk?
A: Progress, because candidates may repeatedly split the vote.
Extra: The voting rules still allow at most one leader per term.

---

Q: [Ch06 / Fixed Majority] In a five-node cluster with two nodes dead, a candidate has its own vote and one other. Does it become leader?
A: No. It still needs three votes.
Extra: Crashes reduce the available voters, not the cluster size used to count a majority.

---

Q: [Ch06 / Vote Order] A and B time out before hearing each other in a five-node cluster. C and D receive A's request first, while E receives B's first. All have free votes and share the same term. Who wins?
A: A, with votes from A, C and D.
Extra: Timing out first is irrelevant by itself; the candidate must collect a majority.

---

Q: [Ch06 / Repeated Request] A node voted for B in term 4, then receives B's term-4 vote request again. Should it grant it?
A: Yes, because its vote already belongs to B.
Extra: Repeating the same grant adds no second voter; a different candidate in term 4 must be refused.

---

Q: [Ch06 / Higher-Term Request] A node that voted for A in term 4 receives B's vote request for term 5. What happens to the old vote before B's request is judged?
A: It is cleared when the node adopts term 5 and becomes a follower.
Extra: Only a higher term frees a vote; in full Raft, B must also pass the log up-to-date check.

---

Q: [Ch06 / Persistence Order] A node has decided to grant a vote. What is the safe order of its next actions?
A: Save the term and vote durably, then send the reply.
Extra: A crash after sending but before saving can erase a promise another node already counts on.

---

Q: [Ch06 / Durability] A node calls `write()` for its vote, skips `fsync`, and replies. Why is this unsafe?
A: Power loss can erase the vote even though `write()` returned.
Extra: A successful write call alone does not guarantee that data has reached durable storage.

---

Q: [Ch06 / Candidate's Own Vote] Why must a candidate persist its self-vote before requesting votes from others?
A: Otherwise it could restart, forget the self-vote and vote again in the same term.
Extra: A self-vote counts toward a majority exactly like any other vote.

---

Q: [Ch06 / Atomic State] Disk holds `(term 3, vote A)`. Moving to vote for B in term 4, a node saves `vote=B` first and crashes before saving `term=4`. What safety hazard follows?
A: It restarts believing it voted for B in term 3, so a delayed term-3 request from B could get a second vote.
Extra: Term and vote need an atomic update so that a crash cannot mix old and new state.

---

Q: [Ch06 / Replication vs Persistence] Why do other replicas not make it safe for one node to forget its vote?
A: The restarted node can vote again and help a second candidate form a majority in the same term.
Extra: Replicas cover for a silent node, not for one that returns and contradicts its earlier promise.
