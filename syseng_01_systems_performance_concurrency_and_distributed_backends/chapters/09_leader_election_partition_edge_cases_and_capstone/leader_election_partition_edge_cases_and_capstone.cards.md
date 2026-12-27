---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch09]
status: draft
---

[Ch09 / Terms as Fences]  
Q: A deposed leader is cut off from every node that knows the new term, and it still believes it leads. Why don't terms alone stop it from believing this?
A: A node learns it was replaced only when a message carrying the higher term reaches it.
Extra: Terms fence its requests at nodes that recorded the newer term. Stopping it from acknowledging writes or serving reads also needs majority checks.

---

[Ch09 / Terms as Fences]  
Q: An old leader sees a higher term and saves it, but does not step down. How can this destroy committed data?
A: It sends its stale log stamped with the current term, so followers accept it and may truncate committed entries.
Extra: Adopting a higher term and becoming a follower must happen as one transition.

---

[Ch09 / Terms as Fences]  
Q: A handler checks `msg.term`, releases the lock, then appends the entries. What can go wrong?
A: A higher term can be adopted in the gap, so the append from a now-stale leader still goes through.
Extra: The term check and the action it permits belong in one critical section.

---

[Ch09 / Terms vs Log Agreement]  
Q: A request carries the current term. Why must the follower still check the previous entry before appending?
A: The term shows that the sender's leadership is current, not that the two logs agree up to that point.
Extra: A follower can have gaps or a conflicting tail left by earlier terms.

---

[Ch09 / Timeouts]  
Q: A follower's election timer expires. What has it actually learned about the leader?
A: Only that nothing valid arrived in time, so the leader is suspected, not proven crashed.
Extra: A slow network or a paused leader looks the same, so safety must not depend on the suspicion being right.

---

[Ch09 / Randomized Timeouts]  
Q: Why draw a new random election deadline at every timer restart instead of once at startup?
A: Two nodes that happened to draw nearly equal values would otherwise collide election after election.
Extra: A wider range reduces split votes but delays the first election attempt somewhat.

---

[Ch09 / Event Loop and Elections]  
Q: A healthy leader keeps being replaced whenever it flushes a large file on its event loop. What is the mechanism?
A: The blocking flush delays heartbeats past the followers' deadlines, which triggers spurious elections.
Extra: Look at loop handler duration before lengthening the timeout.

---

[Ch09 / Heartbeats vs Progress]  
Q: A leader's disk hangs, but a separate thread keeps sending heartbeats. Why might the cluster stall indefinitely?
A: Followers keep restarting their timers, so nobody starts an election even though no write progresses.
Extra: A heartbeat proves only that the heartbeat path works.

---

[Ch09 / Durable Vote]  
Q: A voter persists `current_term` but keeps `voted_for` in memory. Which failure lets one term elect two leaders?
A: It votes, restarts, and then votes for a different candidate in the same term.
Extra: Majorities overlap, but that helps only if the overlapping voter remembers its choice.

---

[Ch09 / Vote Identity]  
Q: Why store the candidate's ID rather than a `has_voted` boolean?
A: With the ID, a voter can safely repeat its yes to the same candidate after a lost reply and still refuse all others.
Extra: A repeated yes counts once, because the candidate tallies distinct voters.

---

[Ch09 / Forgotten State]  
Q: A voter's disk is wiped and it rejoins under its old ID. Why is treating it as a fresh node unsafe?
A: It may already have voted or acknowledged entries, and it can now contradict those promises.
Extra: An empty disk can mean "new" or "forgot", and the protocol must tell them apart.

---

[Ch09 / Election Majority]  
Q: In a five-node cluster, a candidate can reach only one peer, and both vote yes. Is it the leader?
A: No. It has 2 votes and needs 3, a majority of the configured nodes.
Extra: Counting only reachable nodes would let each side of a partition elect its own leader.

---

[Ch09 / Up-to-Date Log]  
Q: Candidate A ends at (term 5, index 4) and voter B at (term 3, index 10). Does the log test let B vote for A?
A: Yes. The last term is compared first, and 5 beats 3 regardless of length.
Extra: Index breaks ties only between equal last terms, and the term and unused-vote conditions still apply.

---

[Ch09 / Electability]  
Q: Last (term, index) pairs are S1 (2,5), S2 (3,4), S3 (3,4), S4 (1,6), S5 (2,3). With all reachable, a new term and unused votes, can S1 win?
A: Yes. S1, S4 and S5 can all vote for it, which is 3 of 5.
Extra: A winner need not have the most up-to-date log. S1's victory can erase the term-3 tail only because that tail was never committed.

---

[Ch09 / Refusing a Vote]  
Q: A candidate has a newer term but a stale log. Why must the voter refuse without resetting its election timer?
A: A reset would let an unelectable candidate keep postponing elections by nodes that could win.
Extra: The voter still adopts and persists the newer term, but records no vote.

---

[Ch09 / Old-Term Commit Trap]  
Q: A term-4 leader finishes copying a term-2 entry to a majority. Why can that entry still be overwritten?
A: Copying does not change its term, so a rival whose last entry is from term 3 can still collect a majority.
Extra: Quorum overlap protects an entry only if the overlapping voter has grounds to refuse the rival.

---

[Ch09 / Current-Term Commit Rule]  
Q: Why does a current-term entry stored on a majority also make the older entries beneath it permanent?
A: Voters holding it refuse candidates with older logs, so any winner has that entry and its whole prefix.
Extra: Log matching ties the entry to everything before it.

---

[Ch09 / No-op Entry]  
Q: A new leader inherits uncommitted entries and receives no client writes. Why append a no-op?
A: Only a current-term entry may be committed by counting copies, and committing it commits the prior log too.
Extra: Without one, the commit index stays stalled.

---

[Ch09 / Linearizable Reads]  
Q: Why can't a majority of heartbeat replies received before a read arrived authorize that read?
A: They show leadership only at an earlier moment, and a newer leader may have acknowledged writes since then.
Extra: The confirming probe must be sent after the read arrives and be answered in the leader's term.

---

[Ch09 / Read Index]  
Q: A leader has confirmed its leadership for a read, but `last_applied < read_index`. Why must it wait?
A: Its state machine does not yet reflect writes that the read is required to see.
Extra: Confirmation settles who leads, while applying settles what state is visible.

---

[Ch09 / Unknown Outcome]  
Q: A client's write times out. Why must the retry reuse the same request identifier?
A: The first attempt may already have committed, and the identifier lets apply suppress the duplicate.
Extra: A timeout means the outcome is unknown, not that the write failed.

---

[Ch09 / Point of No Return]  
Q: An entry has been appended and sent to followers when the request deadline expires. Why must the server not report it as rejected?
A: The entry may still commit later, so a definite failure would be a false claim.
Extra: Definite refusal, such as for a full queue, has to happen before the append.

---

[Ch09 / Linearizable vs Current]  
Q: A linearizable read shows one seat left. Why is "read, then book" still unsafe?
A: Another write can change the value after the reply, so booking needs one atomic expected-value write.
Extra: Linearizability orders each operation. It does not join two operations into a transaction.

---

[Ch09 / Deterministic Testing]  
Q: Thousands of seeds pass. What experiment shows that the checker can detect the failure you care about?
A: Plant that bug on purpose and confirm that the suite catches it.
Extra: Also inspect event counters, since a run that never partitioned or crashed proves little about either.

---

[Ch09 / Replay]  
Q: The same seed produces two different histories. What does this tell you?
A: Some input, such as the real clock, thread timing or unseeded randomness, bypasses the simulator.
Extra: Fix replay before debugging the protocol, or you cannot tell whether a change had any effect.

---

[Ch09 / Regression Schedules]  
Q: After a protocol fix, the failing seed now passes. Why also rerun the scripted failure schedule?
A: The fix can change which random draws and messages occur, so the seed may no longer reach the dangerous interleaving.
Extra: A script that forces the key events tests the bug itself.

---

[Ch09 / Checker Independence]  
Q: Why is it dangerous for the checker to decide what is committed by reading the leader's `commit_index`?
A: A bug in that bookkeeping also corrupts the checker's expectation, so the violation can pass.
Extra: Judge from independent evidence, such as client-visible replies and what each disk durably holds.

---

[Ch09 / Durability Testing]  
Q: A service survives repeated `kill -9` with no lost writes. Why is power-loss durability still unproven?
A: Killing a process leaves the OS page cache intact, so unsynced data can still reach disk.
Extra: Test with a loss model that discards unsynced data, and check the sync calls before each reply.

---

[Ch09 / Follower Durability]  
Q: A follower acknowledges entries before syncing them. How can a committed write disappear?
A: The leader counts it toward the majority, then the follower crashes and forgets it, leaving too few holders to protect the entry.
Extra: TCP delivery is weaker still, as it does not even show that the application processed the data.

---

[Ch09 / Deterministic Apply]  
Q: Each replica checks a hold's expiry with its own clock during apply. Why can their states diverge?
A: The same log entry can succeed on one replica and fail on another.
Extra: Put the deciding time or decision into the log entry, so apply depends only on state and entry.

---

[Ch09 / Diagnosis]  
Q: Throughput is flat while only a few cores are busy, and someone proposes adding threads. What evidence do you gather first?
A: An off-CPU profile and a thread-count sweep, to see what threads wait on and whether more of them help.
Extra: A serial section or a slow dependency sets a ceiling that extra threads cannot lift.

---

[Ch09 / Profiles vs Tail Latency]  
Q: One function fills 40% of a CPU flame graph. Why might optimizing it leave p99 unchanged?
A: Width shows share of CPU samples, while slow requests may spend their time waiting off CPU.
Extra: Write the predicted p99 change before measuring.

---

[Ch09 / Bounded Queues]  
Q: Memory rises steadily under load. Why does a larger queue only postpone failure if arrivals keep outpacing service?
A: The backlog still grows at the difference between the two rates until it hits whatever limit exists.
Extra: Choose a bound and a defined full action, such as rejecting before the work is accepted.

---

[Ch09 / Finishing a Speedup]  
Q: Batching replies raised throughput and the benchmark passes. What is still required before calling it done?
A: The same partition, crash and unsynced-loss attacks must still pass.
Extra: A faster path can gain speed by claiming success before the data behind the claim is safe.
