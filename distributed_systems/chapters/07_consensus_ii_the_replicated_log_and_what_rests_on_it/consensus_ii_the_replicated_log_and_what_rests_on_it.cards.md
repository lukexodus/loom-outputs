---
deck: Learning::distributed_systems
tags: [weave, ch07]
status: draft
---

<!-- Draft review: [Unverified] The Changing Membership anchor breaks off at "Message delay affects whether a change", so no card was built from the rest of that sentence. -->

Q: [Ch07 / Log Matching] Why does checking only the entry before new entries protect the whole earlier prefix?
A: A matching index and term there already implies identical logs through that point.
Extra: This is induction: empty logs match, and each accepted append extends a matching prefix.

---

Q: [Ch07 / AppendEntries] A delayed, current-term message carries only entries the follower already has. The follower also has later entries. What happens to the later ones?
A: They stay. Matching entries are skipped and nothing is truncated.
Extra: Deletion begins only at a real conflict: same index, different term.

---

Q: [Ch07 / Log Matching] Two logs hold the same command at index 7, with terms 2 and 3. Does Log Matching say their histories agree through 7?
A: No. The guarantee needs the same index and the same term.
Extra: Equal commands or equal lengths do not identify a shared history.

---

Q: [Ch07 / Durability] Why must a follower persist entries before replying success?
A: The leader may count that reply toward commitment.
Extra: If a crash erases the entry, the counted majority no longer holds it.

---

Q: [Ch07 / Election Restriction] A voter's log ends at (term 3, index 5); a candidate's ends at (term 2, index 9). Is the candidate's log acceptable?
A: No. Its last term is older.
Extra: Compare last term first and use length only to break a term tie.

---

Q: [Ch07 / Election Restriction] Five logs end at (3,4), (3,4), (3,3), (2,7), (2,2), written as (term, index). Can the (3,3) server win?
A: Yes. It can get three votes: its own and those of the last two servers.
Extra: A winner need only be up to date enough for a majority, assuming they can still vote for it in that term.

---

Q: [Ch07 / Current Term vs Last Term] A candidate has a higher current term than a voter. Does that make its log newer?
A: No. Log comparison uses the term of the last entry, not the server's current term.
Extra: A server can raise its term through failed elections without gaining any entries.

---

Q: [Ch07 / Commit Rule] Why is a majority copy of an old-term entry not enough to declare it committed?
A: A server with a newer last term may still win and overwrite it.
Extra: The leader counts copies only for entries from its own term.

---

Q: [Ch07 / Commit Rule] A term-4 leader has a term-2 entry at index 2 on 3 of 5 servers, but its term-4 entry at index 3 is on only 2. May it commit index 2?
A: Not yet.
Extra: It needs a current-term entry on a majority before the older prefix becomes committed.

---

Q: [Ch07 / Indirect Commitment] A leader commits its own-term entry at index 9. What is the status of indices 1–8 in its log?
A: They are all committed.
Extra: Any later leader that holds entry 9 also holds its matching prefix.

---

Q: [Ch07 / Commit Rule Boundary] Does the current-term commit rule stop every log overwrite?
A: No. It stops false commits; uncommitted entries can still be overwritten.
Extra: Presence in a log is not the same as permanence.

---

Q: [Ch07 / Safety Proof] Why does the proof pick the first later term whose leader lacks a committed entry?
A: So every leader between the commit and that term is known to have had it.
Extra: That rules out an intermediate leader having removed it from the shared voter.

---

Q: [Ch07 / Safety Proof] Why must the shared voter have stored the old-term entry before voting for the later candidate?
A: After moving to the newer term, it would reject the older leader's append.
Extra: Quorum overlap helps only when the order of storing and voting is also established.

---

Q: [Ch07 / Safety Proof] The bad candidate's last term is newer than the shared voter's. Why must its log still contain the committed entry?
A: The leader that created the candidate's last entry had it, and Log Matching gives the candidate that prefix.
Extra: That creator is an earlier leader than the first bad one.

---

Q: [Ch07 / Safety vs Liveness] Messages are always slower than the election timeout. Which guarantee is at risk?
A: Progress (liveness), not safety.
Extra: Elections may keep restarting, but delay alone cannot justify conflicting commits.

---

Q: [Ch07 / Exactly-Once Effects] Why must the client ID and sequence number travel inside the log entry?
A: So every replica, including a future leader, can recognize the same request.
Extra: Deduplication state kept only at one leader is lost on leader change.

---

Q: [Ch07 / Deduplication] One transfer request is committed at indices 8 and 11. What should happen at 11?
A: Change no balance and return the saved result.
Extra: Raft can log a retry twice; the state machine prevents a second effect.

---

Q: [Ch07 / Saved Replies] A transfer is refused for insufficient funds, money later arrives, and the same request is retried. What should the client receive?
A: The original refusal.
Extra: A request has one outcome; a new attempt needs a new sequence number.

---

Q: [Ch07 / Client Sessions] A session stores only the latest sequence number. Why can sending requests 1 and 2 concurrently lose request 1?
A: If 2 applies first, 1 looks old and is not executed.
Extra: This design requires one outstanding request per session.

---

Q: [Ch07 / Session Expiry] Why must replicas not expire client sessions using their own local clocks?
A: They could make different deduplication decisions for the same log entry.
Extra: Expiry must be driven deterministically through the log.

---

Q: [Ch07 / External Effects] Why is making an external payment call inside `apply` unsafe?
A: It can run once per replica and again during replay.
Extra: Exactly-once state changes in Raft do not automatically extend to outside systems.

---

Q: [Ch07 / Fresh Reads] Why can a server that believes it is leader return stale data from memory?
A: A newer leader may have completed writes without its knowledge.
Extra: A memory-only read performs no term check with other servers.

---

Q: [Ch07 / Term-Start No-op] Why does a new leader commit a no-op before serving ReadIndex reads?
A: To establish how far the log is committed.
Extra: Holding every committed entry does not mean knowing which entries are committed.

---

Q: [Ch07 / ReadIndex] Why must the majority confirmation be sent after the read arrives?
A: An earlier response cannot rule out a newer leader that took over before the read began.
Extra: The fresh quorum must overlap any majority that elected such a leader.

---

Q: [Ch07 / ReadIndex vs Lease Read] What timing assumption does a lease read add?
A: Clock drift is bounded.
Extra: Wall clocks need not be synchronized, but the vote promise and safety margin must hold.

---

Q: [Ch07 / Lease Read] Why count the leader's lease from when the heartbeat was sent, not when replies arrived?
A: Followers may have started their promise timers soon after the send.
Extra: Counting from reply arrival could extend the lease past those promises.

---

Q: [Ch07 / Membership] Why is switching directly from {A,B,C} to {A,B,C,D,E} dangerous?
A: {A,B} under the old list and {C,D,E} under the new list are disjoint majorities.
Extra: Servers may use different lists during the transition.

---

Q: [Ch07 / Membership Boundary] Is changing one server at a time necessary for majority overlap?
A: No. It is sufficient; some larger changes, such as 4 → 6 by addition, also overlap.
Extra: Majorities of 3 and 4 drawn from six servers must intersect.

---

Q: [Ch07 / Server Catch-up] Why add an empty server as a non-voter first?
A: So progress does not depend on it before it has caught up.
Extra: In 3 → 4, the majority rises to three, so one old-server crash could make the empty server essential.

---

Q: [Ch07 / Single-Server Change] Why must a new leader commit an entry from its own term before changing membership?
A: To ensure abandoned configurations can no longer win elections.
Extra: Otherwise competing changes from different terms can produce disjoint majorities.

---

Q: [Ch07 / Joint vs Single-Server Change] What quorum requirement distinguishes the joint stage of joint consensus?
A: It needs separate majorities of both the old and new lists.
Extra: Single-server change relies on overlap between neighboring lists instead.

---

Q: [Ch07 / Self-Removal] When should a leader that is removing itself step down?
A: After the new configuration is committed.
Extra: Until then it still has to replicate the change to the new membership.

---

Q: [Ch07 / Removed Servers] How can members resist elections started by a removed server that no longer hears heartbeats?
A: Ignore or refuse vote requests received soon after hearing from the current leader.
Extra: A removed server can otherwise keep raising terms and disrupting progress.

---

Q: [Ch07 / Fault Testing] Thousands of random runs pass. What should you check about the generator before trusting that result?
A: Whether it can produce the dangerous event order, and how often.
Extra: Passing runs say nothing about schedules the generator never explores.

---

Q: [Ch07 / Fault Testing] After removing one rule causes a violation, why replay the same schedule with the rule restored?
A: As a control showing that the missing rule caused the failure.
Extra: Change one rule at a time and inspect the first failed invariant.

---

Q: [Ch07 / Persistence Testing] Which injected fault exposes a server that replies before saving?
A: A crash after the reply is sent but before the state reaches durable storage.
Extra: The `crash_before_save` test must exercise this window.

---

Q: [Ch07 / Fencing] A paused lock holder wakes after its lease was regranted. Why is its original grant not enough to authorize a write?
A: The grant may be stale; the resource must compare fencing tokens.
Extra: The lock service grants authority, while the protected resource enforces it.

---

Q: [Ch07 / Fencing Boundary] Token 34 has been granted, but storage has only seen 33. Will a write carrying 33 be rejected by the token check?
A: No.
Extra: Fencing blocks 33 once 34 reaches the resource, so the new holder presents 34 before relying on data.

---

Q: [Ch07 / Fencing vs Deduplication] Does a fencing token stop the current holder's retried write from taking effect twice?
A: No.
Extra: Fencing rejects older holders; request IDs are needed to remove duplicates.

---

Q: [Ch07 / Coordination Availability] An abandoned lock's lease expires, but no majority is connected. Can the service grant it again?
A: No.
Extra: A new grant is a new decision and must commit through a majority.

---

Q: [Ch07 / Cluster Size] Does growing one Raft group from 3 to 4 voters increase the number of crashes it can tolerate?
A: No. Both sizes tolerate one.
Extra: Correction [Verified]: the unit's "more members tolerate more crashes" is too broad, since tolerance is ⌊(n−1)/2⌋.

---

Q: [Ch07 / Write Capacity] Why does adding voters to one Raft group not add write capacity?
A: Every write still goes through one leader and one log that all members replicate.
Extra: Scaling writes requires splitting the data across groups.
