---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Partial failure] A peer misses your reply timeout. What has this established about the peer?
A: Only that it is unreachable from where you are, within your timeout. It may be crashed, slow, partitioned or working normally.
Extra: Silence has several causes, and the sender cannot tell them apart from the silence alone.

---

Q: [Ch8 / Split-brain] A new primary has been appointed during a partition. Why must safety not depend on the old primary knowing this?
A: The news may never reach it, so it can keep accepting writes.
Extra: The partition that caused the replacement can also block the notice of it.

---

Q: [Ch8 / Split-brain] Two sides acknowledged different bookings of the same seat. Why can no merge rule fully repair this?
A: Both clients were promised the seat, and only one promise can be kept.
Extra: Repair can make replicas agree, but it cannot take back an OK already sent.

---

Q: [Ch8 / Majority] A 5-node cluster splits 3 and 2. Why must the side with 2 refuse to acknowledge writes?
A: It cannot reach the majority of 3 needed to commit.
Extra: Any two majorities of the same membership intersect, so two disjoint sides cannot both have one.

---

Q: [Ch8 / Majority] A 4-node cluster splits 2 and 2. Which side can commit?
A: Neither. A majority of 4 is 3.
Extra: Four nodes tolerate only one unavailable node, the same as three.

---

Q: [Ch8 / Durability vs consistency] Every node has fsynced its log. Why can the cluster still be inconsistent?
A: Different nodes may have durably stored conflicting records at the same position.
Extra: Durability says a record survives; it says nothing about agreement.

---

Q: [Ch8 / Prefix test] Side A has acknowledged `[x, y]` and side B has acknowledged `[x, z]`. What does the prefix test conclude?
A: Acknowledged histories have diverged, because neither log is a prefix of the other.
Extra: A lagging log such as `[x]` would still be a prefix, so lag alone is not divergence.

---

Q: [Ch8 / Transport vs application ACK] TCP has acknowledged your request bytes. What has been proven about processing?
A: Nothing. The receiving kernel has the bytes, but the program may not have read or applied them.
Extra: The kernel acknowledges independently of the program, which can crash afterwards.

---

Q: [Ch8 / Ambiguous outcome] A client sends an addition and gets a timeout. Which outcome should it record?
A: `UNKNOWN`, not failed.
Extra: The addition may have happened, may never happen, or may happen later.

---

Q: [Ch8 / Request ID] Should a retry of the same command get a new request identifier?
A: No. Use one identifier per intended command, unchanged across all retries.
Extra: A fresh ID per attempt makes each duplicate look like a new command.

---

Q: [Ch8 / Deduplication atomicity] Why must the request ID and its state change be in the same log record?
A: So that after a crash both survive or neither does.
Extra: A surviving change without its ID runs twice; a surviving ID without its change falsely suppresses the retry.

---

Q: [Ch8 / Deduplication before sync] A duplicate arrives while the original's table entry is visible but its log record is not yet synced. What should the server do?
A: Wait until that LSN is durable, then send the saved reply.
Extra: Replying from an unsynced entry promises a result that a power loss could erase.

---

Q: [Ch8 / Deduplication and snapshots] You truncate the log after taking a snapshot. Why must the snapshot include the deduplication table?
A: The truncated records can no longer rebuild it after a restart.
Extra: Restoring balances without request IDs lets an old retry apply again.

---

Q: [Ch8 / Deduplication expiry] A client retries after the server has expired its request ID. Is exactly one execution still guaranteed?
A: No. The command can run again.
Extra: The duplicate protection lasts only as long as the retained entry.

---

Q: [Ch8 / External effects] A command sends a text message. Why is your durable deduplication table insufficient to prevent a second message?
A: The send is outside the state your log record protects. The receiving service also needs to recognize the ID.
Extra: A crash can fall between sending the message and recording that it was sent.

---

Q: [Ch8 / Saved rejections] A withdrawal is rejected for insufficient funds, then money arrives and the same request is retried. What should a server that returns rejections as results do?
A: Return the saved rejection.
Extra: One request ID must always get one answer; a new attempt needs a new ID.

---

Q: [Ch8 / Determinism] Why is it wrong for each replica to read its own clock inside apply?
A: Replicas apply at different moments, so the same command can produce different state.
Extra: Perfect clock synchronization does not help; capture the value once and store it in the command before appending.

---

Q: [Ch8 / Race-free vs deterministic] Two apply threads update shared state under a correct lock. Why can replicas still diverge?
A: The scheduler may choose a different lock order on each replica.
Extra: A lock prevents unsafe overlap but does not fix an order.

---

Q: [Ch8 / Deterministic ordering] Apply evicts the oldest item, but two items have equal logged timestamps. What is required?
A: A unique tie-breaker taken from logged or stored values, such as item ID.
Extra: Iteration order and memory addresses can differ between replicas.

---

Q: [Ch8 / Snapshot completeness] What is the test for whether a value must be included in a state-machine snapshot?
A: Include it if a later apply reads it to decide state or a reply.
Extra: Omitting it lets a recovered replica diverge despite an identical log suffix.

---

Q: [Ch8 / Previous-entry check] Follower and leader both have an entry at `prev_index`. Why is that not enough to append?
A: The entries may differ. Their terms must also match.
Extra: An index names a position, not the history that filled it.

---

Q: [Ch8 / Log matching] Why does matching the previous entry on each append let equal `(index, term)` imply equal earlier logs?
A: By induction: each entry is accepted only onto a predecessor that already matched.
Extra: This relies on every append following the same rules, including a unique entry per index and term.

---

Q: [Ch8 / Previous term] A leader in term 4 sends an entry whose predecessor was created in term 2. What is `prev_term`?
A: 2, read from the previous log slot.
Extra: `prev_term` describes the stored predecessor, not the sender's current term.

---

Q: [Ch8 / Redelivery] An append arrives again and every entry already matches. What changes in the follower's log?
A: Nothing.
Extra: The handler must be idempotent, since a lost reply causes retransmission.

---

Q: [Ch8 / Rejected probe] The previous-entry check fails during repair. What happens on each side?
A: The follower changes nothing; the leader moves `next_index` back.
Extra: One failed probe does not show where the two histories last agree.

---

Q: [Ch8 / Conflict point] The check passes at index 3. Incoming terms for 4–6 are `[2, 3, 3]`; the follower's terms for 4–7 are `[2, 2, 2, 2]`. Where does it cut?
A: From index 5 to the end.
Extra: Index 4 matches and is kept; index 5 is the first conflict.

---

Q: [Ch8 / Delayed append] Why is "always truncate after `prev_index`" unsafe even when the previous-entry check passes?
A: A delayed, shorter request can erase later entries the follower already acknowledged.
Extra: A request not mentioning an entry is not evidence that the entry conflicts.

---

Q: [Ch8 / Truncation ordering] When replacing a conflicting suffix, why sync the cut before appending the new entries?
A: So a crash cannot leave new records mixed with a resurfaced old suffix.
Extra: The required order is cut, sync, append, sync, reply.

---

Q: [Ch8 / Integrity vs history] A log entry passes its CRC. Why might it still need to be removed?
A: It can be intact yet belong to a conflicting history.
Extra: A CRC detects corrupted bytes, not disagreement with the leader.

---

Q: [Ch8 / next_index vs match_index] Why may commit calculations use `match_index` but not `next_index`?
A: `match_index` is proven by a follower's reply; `next_index` is the leader's guess about where to send.
Extra: Under one leader, a late reply must never lower `match_index`.

---

Q: [Ch8 / Verified position] A follower's log ends at 10. It accepts a request with `prev_index=5` and two matching entries. What position does this reply prove?
A: 7.
Extra: Entries 8–10 were not checked by this message.

---

Q: [Ch8 / Follower commit] A follower's log ends at 10. It accepts `prev_index=5`, two entries and `leader_commit=9`. How far may this message advance its commit index?
A: To 7, which is `min(9, 5 + 2)`.
Extra: The unverified tail may conflict; a higher existing commit index is never lowered.

---

Q: [Ch8 / Quorum position] In a 5-node cluster, durable positions including the leader's are `9, 8, 5, 7, 3`. What is the candidate commit index?
A: 7, the third-largest position.
Extra: At least three replicas hold everything through 7; the term-tag guard must still pass.

---

Q: [Ch8 / Term-tag guard] A leader finds an older-term entry on a majority. Why not commit it by replica count alone?
A: With leader changes, a later leader could still overwrite it. Commit it by first committing a current-term entry above it.
Extra: This guard matters when terms change; a single fixed term satisfies it automatically.

---

Q: [Ch8 / Reply identities] In a 5-node cluster, one follower's success reply arrives twice. Do the leader plus these replies form a majority?
A: No. They show only two replicas, and three are needed.
Extra: Quorums count distinct identities, not messages.

---

Q: [Ch8 / Commit vs apply] A write is committed but the leader's apply pointer has not passed it. Why should the client wait?
A: Its reply comes from applying the command in log order.
Extra: The sequence is majority durability, commit, apply, answer.

---

Q: [Ch8 / All vs majority] Why not wait for every replica before committing?
A: One dead or unreachable follower would stop all writes.
Extra: A majority permits progress while preserving quorum overlap.

---

Q: [Ch8 / Backpressure] Why reject an excess write before appending it rather than after?
A: Before the append, rejection is definite; afterwards the entry may still commit.
Extra: A bound on uncommitted writes also limits backlog growth while followers lag.

---

Q: [Ch8 / Phantom copy] A follower reports success before fsync, then loses power. Why can this lose a client-acknowledged write?
A: The leader may have counted a copy that no longer exists and committed without a real durable majority.
Extra: An early reply turns a pending copy into false quorum evidence.

---

Q: [Ch8 / Leader sync] A static leader sends an entry before syncing it, then loses power. How can replicas diverge?
A: The leader restarts without the entry and reuses its index for a different command.
Extra: Followers can still hold the old entry under the same index and static-leader tag.

---

Q: [Ch8 / Crash testing] Why can `kill -9` tests pass when a replica replies before fsync?
A: Killing the process leaves the kernel's page cache intact, so written data can still reach disk.
Extra: Power loss can discard unsynced data, which is a different failure model.

---

Q: [Ch8 / Volatile apply pointer] The state machine becomes durable. Why can the apply pointer no longer be purely volatile?
A: Recovery must know which entries the saved state already includes, so persist the two consistently.
Extra: Replaying an addition onto state that includes it applies it twice.

---

Q: [Ch8 / Static-leader boundary] You add leader elections. Can you keep the static-leader list of persistent state unchanged?
A: No. Election state, such as Raft's current term and vote, must also survive restarts.
Extra: Forgetting a vote can let one node vote twice in the same term.

---

Q: [Ch8 / Batching] A sequential replication cycle takes 10 ms. What does a batch of 50 entries improve over a batch of 1, if the cycle time stays unchanged?
A: Capacity rises from 100 to 5,000 entries per second; the 10 ms cycle latency remains.
Extra: Entries share syncs and a round trip, but each still waits for them.

---

Q: [Ch8 / Follower restart] Why must a restarted follower not apply its entire stored log immediately?
A: Its tail may be uncommitted and later removed.
Extra: Stored on one disk does not mean committed by a majority.

---

Q: [Ch8 / Reconnect] A replication connection dies with requests in flight. What should happen to its connection-specific state?
A: Reset it, then find the last agreeing `(index, tag)` on the new connection.
Extra: Proven durable positions belong to the replica and are not lowered by a reconnect.

---

Q: [Ch8 / Convergence testing] A rejoined follower has an extra uncommitted tail beyond the leader's log. Why should a convergence test issue one more write?
A: The new entry creates the conflict that makes the follower cut its stale tail.
Extra: A matching prefix alone does not authorize truncation.

---

Q: [Ch8 / Independent checker] Why should a log checker not reuse the implementation's repair step?
A: The same bug can alter or excuse the very difference the checker should detect.
Extra: A test oracle must judge the invariants independently of the code under test.
