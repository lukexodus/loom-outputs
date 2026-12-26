---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Snapshot handoff] Why create the replication slot before the initial copy's view is taken?
A: The slot makes the source retain the log, so changes made during the copy can still be streamed.
Extra: If capture starts after the view, changes committed in between belong to neither the copy nor the stream.

---

Q: [Ch4 / Snapshot handoff] Capture starts at position $r$ and the copy reflects position $s$. What goes wrong if $r > s$?
A: Changes between $s$ and $r$ are never seen, leaving stale, missing or ghost rows.
Extra: $r \le s$ is required, and none of this need raise an error.

---

Q: [Ch4 / Gap vs overlap] Why is an overlap between snapshot and stream recoverable when a gap is not?
A: An overlap delivers a change twice, which a safe apply absorbs. A gap never delivers it.
Extra: Convergence needs keyed, ordered, assigning writes. Incrementing a total twice would still be wrong.

---

Q: [Ch4 / Exported snapshot] The initial load borrows the slot's exported snapshot and crashes halfway. Can a new session resume the copy from that same view?
A: No. Begin the initial load again.
Extra: A borrowed view does not survive for later recovery, even though it gives an exact seam while it lasts.

---

Q: [Ch4 / Partition order] Customer A's event arrives before customer B's, but they land in different partitions. Must a consumer process A first?
A: No. Order holds only within a partition.
Extra: Separate partitions progress independently, so many interleavings are valid.

---

Q: [Ch4 / Log vs queue] Consumer X reads an entry from a durable log. Why can consumer Y still read it?
A: Reading moves only X's bookmark. The entry remains.
Extra: Each consumer keeps its own progress for each partition, while retention rules govern removal.

---

Q: [Ch4 / Offset vs event ID] Why can't an offset serve as the identity of a change?
A: It identifies a place in one partition. A resent change can occupy a different place.
Extra: Deduplicate on an event ID that stays the same across resends.

---

Q: [Ch4 / Event identity] A sink uses `order_id` as the event ID and drops repeats. What happens to a later update of the same order?
A: It is wrongly discarded as a duplicate.
Extra: A business key identifies the thing that changed, not the individual change.

---

Q: [Ch4 / Committed offset] A consumer has finished offset 41 in a partition. What offset should it commit?
A: 42, the next record to read.
Extra: Saving 41 and treating it as "next" repeats a record on every restart.

---

Q: [Ch4 / Partition hashing] Why is Python's built-in `hash()` unsafe for routing string keys?
A: Its result for strings can differ between processes, so one key can move to another partition after a restart.
Extra: Use a stable hash. Routing also depends on an unchanged partition count and rule.

---

Q: [Ch4 / Repartitioning] A team wants to add partitions to a topic that relies on per-key order. What must they check first?
A: Which keys would move, and how old and new events for those keys stay ordered.
Extra: An old event may still be waiting in one partition while a newer one is processed from another.

---

Q: [Ch4 / Exactly-once claim] "We commit offsets, so our external database writes happen exactly once." Where does this fail?
A: A crash after the sink write but before the offset commit causes the record to be processed again.
Extra: Work then commit, and make the sink tolerate repeats.

---

Q: [Ch4 / Recovery watermark] Workers have finished positions 101, 102, 104 and 105, but not 103. Which is the last position of the completed prefix?
A: 102.
Extra: In a log that commits the next offset, save 103. Saving past the hole can lose it.

---

Q: [Ch4 / Watermark errors] Why is a watermark that is too low safer than one that is too high?
A: Too low causes replay. Too high skips unfinished changes and loses them.
Extra: "Safer" holds only with an idempotent sink and the needed log still retained.

---

Q: [Ch4 / Stuck watermark] One item keeps failing while all later items succeed. Why can source disk usage still grow?
A: The watermark cannot pass the failed item, so the source must retain log.
Extra: Finishing later work does not extend the contiguous completed prefix.

---

Q: [Ch4 / Source acknowledgement] Once the source is acknowledged for changes now held in the pipeline's log, how long must that log keep them?
A: At least until the sink has durably moved past them.
Extra: The source may no longer be able to supply them again.

---

Q: [Ch4 / Version guard] One transaction updates the same key twice. Why is commit position alone an inadequate version?
A: Both changes share it. Compare (commit position, change number).
Extra: The change number preserves order within the transaction.

---

Q: [Ch4 / Delete tombstone] A row is deleted and its version record is discarded too. What can an old replayed insert do?
A: Bring the deleted row back.
Extra: A tombstone keeps the delete's position so the guard can reject older changes.

---

Q: [Ch4 / Replay determinism] A transform assigns a sale's business date from the current clock. Why can a backfill change the result?
A: The output depends on when the event is processed, not on what it contains.
Extra: Derive the date from a timestamp carried in the event, under a fixed time-zone rule.

---

Q: [Ch4 / Crash points] A step writes data, then separately saves progress. Where is the essential crash test?
A: Between the two durable writes.
Extra: Restart, let it finish, and compare sink content with source content.

---

Q: [Ch4 / Drill evidence] A pipeline is killed, restarts cleanly and matches the source row count. Why is recovery still unproven?
A: Keys or values can be wrong while the process is healthy and the counts agree.
Extra: Compare content, and repeat the kill in every gap between writes.

---

Q: [Ch4 / Lost slot] Why can't replaying the pipeline's log repair changes missed because the source slot was lost?
A: Those changes never reached the pipeline's log.
Extra: Recovery needs a new slot, a complete snapshot and streaming from its handoff position.

---

Q: [Ch4 / Gap check] The slot exists and is not `lost`, but its confirmed position is greater than the sink watermark $W$. Is resuming safe?
A: No. Treat it as a gap.
Extra: The source may not resend changes between $W$ and the confirmed position.

---

Q: [Ch4 / Check ordering] Why must the gap check happen before streaming resumes?
A: New changes can advance $W$ past the gap, hiding it from the check.
Extra: The missing data remains missing even though the positions then look healthy.

---

Q: [Ch4 / Re-snapshot sweep] A row was deleted during the gap. Why does loading the new snapshot alone leave it live in the sink?
A: There is neither a delete event nor a snapshot row for it.
Extra: Tombstone live, in-scope keys older than the handoff that the snapshot lacks.

---

Q: [Ch4 / Resync publish] Why set $W = H$, the new handoff position, only inside the snapshot's publish transaction?
A: So $W$ cannot claim the resync finished unless its data was published.
Extra: A crash before commit leaves the gap detectable, so the resync runs again.

---

Q: [Ch4 / History boundary] After a source database restore, why can old sink versions make correct new data fail the guards?
A: Positions from different database histories are not comparable.
Extra: Treat it as a gap, build a fresh sink table and publish it atomically.

---

Q: [Ch4 / Recovered state vs history] A re-snapshot restores the current rows. Can it rebuild an audit trail of every change during the gap?
A: No. Intermediate states and deletion times are gone.
Extra: A snapshot records state, not the sequence of changes that produced it.

---

Q: [Ch4 / Lag vs staleness] The pipeline stops delivering. Why does staleness reveal this when a last-observed lag value may look healthy?
A: Lag is measured only when changes are applied, while staleness keeps rising with the clock.
Extra: Lag is apply time minus commit time. Staleness is now minus the newest applied source timestamp.

---

Q: [Ch4 / Heartbeats] Why write the heartbeat at the source instead of generating it inside the consumer?
A: It must travel the whole pipeline to show that the path from source to sink works.
Extra: One heartbeat covers only its own path, so each relevant partition needs checking.

---

Q: [Ch4 / Heartbeat threshold] Heartbeats run every 60 s and normal lag is 5 s. Why would a 30 s staleness alert be wrong?
A: Healthy staleness can reach about 65 s, so it would fire during normal operation.
Extra: Set the threshold above $H + L_{\text{normal}}$, allowing for clock skew and variation.

---

Q: [Ch4 / Fresh vs correct] A heartbeat arrives on time. Why might the sink still disagree with the source?
A: It proves recent progress on its path, not the correctness of other rows.
Extra: Use reconciliation to test convergence.

---

Q: [Ch4 / Monitor failure] The freshness checker stops producing results. Should the absence of failed checks count as healthy?
A: No. Missing check results must raise an alert.
Extra: The monitor is another component that can fail silently.
