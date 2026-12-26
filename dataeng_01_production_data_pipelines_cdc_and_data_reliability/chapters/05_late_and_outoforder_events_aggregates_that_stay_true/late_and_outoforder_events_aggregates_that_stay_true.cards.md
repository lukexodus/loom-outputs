---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Event Clocks] A store terminal records a sale Monday at 23:50, but it is offline and the database commits it Tuesday. Which clock should a "sales per day" report group by?
A: Business time, so the sale counts on Monday.
Extra: Choose the clock from the question; a retry or offline device can push commit time into another day.

---

Q: [Ch05 / Event Clocks] When is commit time, rather than business time, the correct grouping clock?
A: When the question is about the database, such as how many changes it accepted during an hour.
Extra: Commit time is not inherently wrong; it answers a different question.

---

Q: [Ch05 / Late vs Out of Order] An event arrives after one that happened later, but its window has not been calculated yet. Is it late, out of order, or both?
A: Out of order only.
Extra: "Late" is relative to a calculated result; "out of order" is relative to other events.

---

Q: [Ch05 / Ordering] Why can't increasing partition offsets be treated as increasing business time?
A: Offsets record order in the partition's log, and delayed or retried events can be appended after newer ones.
Extra: Log order and real-world order are separate, even within one partition.

---

Q: [Ch05 / Reconciliation] A pipeline's row count and grand total both match the source. Why can its daily totals still be wrong?
A: Sales assigned to the wrong day move money between days without changing either figure.
Extra: Reconcile at the grain of the published result, such as amount per day.

---

Q: [Ch05 / Completeness] Every received event is assigned to the correct business day. Why might that day's total still be wrong?
A: Some of the day's events may not have arrived yet.
Extra: Correct placement and completeness are separate properties.

---

Q: [Ch05 / Watermarks] With D = 5 min and newest event time M = 12:20, is the window [12:00, 12:15) sealed (no allowed lateness)?
A: Yes. W = 12:15, and a window is sealed when W ≥ e.
Extra: The end is exclusive, so equality is enough to close the window.

---

Q: [Ch05 / Watermarks] Input stops entirely. Why does an open window stay open even as the server clock advances?
A: An event-time watermark advances only when newer event time raises M.
Extra: Wall-clock time passing says nothing about event-time progress in this model.

---

Q: [Ch05 / Watermarks vs Recovery] What does an event-time watermark track that a consumer's recovery position does not?
A: Progress in business time; the recovery position tracks how far processing has reached in the log.
Extra: Neither value can be derived reliably from the other.

---

Q: [Ch05 / Watermark State] After a restart, the watermark state is lost and only old stragglers are replayed. How can this corrupt an already final total?
A: The window is rebuilt from the stragglers alone and overwrites the complete result.
Extra: Recovery must preserve which windows are final, along with the log position.

---

Q: [Ch05 / Arrival Order] Why can two runs over the same events produce different final totals under the same watermark rule?
A: A different arrival order changes whether an event arrives before or after its window closes.
Extra: A larger D reduces this sensitivity but does not remove it without a bound on actual lateness.

---

Q: [Ch05 / Combined Watermark] With D = 5 min, partition P0's newest event is 10:30 and P1's is 10:12. Neither is idle. What is the combined watermark, assuming it was not already higher?
A: 10:07.
Extra: Take the minimum of the per-partition watermarks, so the slower partition is not overtaken.

---

Q: [Ch05 / Combined Watermark] Why is it dangerous to let the fastest partition drive the watermark?
A: Windows close early, and slower partitions' events are lost from the totals.
Extra: The minimum trades faster results for protection of the slowest counted partition.

---

Q: [Ch05 / Idle Partitions] All later windows have stopped closing although most partitions are busy. What partition condition would explain this under a minimum watermark?
A: A silent partition that is still counted and is holding the minimum back.
Extra: An idle timeout restores progress by excluding it.

---

Q: [Ch05 / Idle Partitions] A partition has delivered nothing past the idle timeout, but still has unread records. Why must it not be marked idle?
A: The silence is on the consumer's side, and advancing without those records could make them late.
Extra: Idle means both silent past a processing-time timeout and fully read.

---

Q: [Ch05 / Idle Partitions] Why is excluding an idle partition a risk rather than proof that its data is complete?
A: Silence cannot distinguish "nothing happened" from a producer that cannot send.
Extra: If delayed events arrive after exclusion, they may be late.

---

Q: [Ch05 / Observed Lateness] The largest event time seen earlier in a partition is 14:10, and the next event is stamped 14:03. With D = 5 min, why might this event still be counted?
A: It is behind the watermark (14:05), but its window may not have closed, for example [14:00, 14:15).
Extra: Its lateness is 7 min; exceeding D creates the possibility of a miss, not a certainty.

---

Q: [Ch05 / Choosing D] You can afford to leave at most 1% of measured events behind the watermark. Which lateness statistic gives a suitable D?
A: The 99th percentile of observed lateness.
Extra: This describes the measured sample, not a guarantee about future traffic.

---

Q: [Ch05 / Nearest Rank] For 15 sorted lateness values, which position is the 90th percentile by nearest rank?
A: Position 14.
Extra: Use ⌈p × n / 100⌉, so 13.5 rounds up.

---

Q: [Ch05 / Choosing D] Why is average lateness a poor basis for choosing D?
A: It does not tell you what fraction of events exceeds a given delay.
Extra: D is a tail decision, so use the distribution and a tolerated miss share.

---

Q: [Ch05 / Delay vs Lateness] Every event takes exactly 10 minutes in transit and arrives in event-time order. Are they late under the watermark?
A: No. Their relative lateness is zero, although results are 10 minutes older.
Extra: Lateness is measured against newer events already seen, not against the wall clock.

---

Q: [Ch05 / D vs A] Both D and allowed lateness A admit more stragglers. How does their effect on first publication differ?
A: A larger D delays the first result; a larger A leaves that timing unchanged and extends the period of corrections.
Extra: First publication occurs at W ≥ end; corrections remain possible while W < end + A.

---

Q: [Ch05 / Restatement] Window [10:00, 11:00) has A = 15 min. A 10:50 event arrives when W = 11:08. What happens to it?
A: It is counted, and the window's total is restated.
Extra: At W ≥ 11:15 it would instead be diverted or dropped.

---

Q: [Ch05 / Late Events] Why can a "rare" dropped-event rate still be unacceptable for revenue?
A: Losses may concentrate in particular stores, devices or periods, badly distorting those totals.
Extra: With positive sale amounts, drops only bias revenue downward; a durable side output allows repair.

---

Q: [Ch05 / Publishing Results] A window total is published again after a correction. Why should the consumer assign the new total rather than add it?
A: Assignment replaces the earlier value, while addition counts the window's existing events again.
Extra: Assignment handles repeated publications; duplicate source events still need deduplication.

---

Q: [Ch05 / Retraction] A day's total is 500, including 80 from one order. The order is updated to 65 on the same day. What is the new total?
A: 485.
Extra: New total = old total − old contribution + new contribution.

---

Q: [Ch05 / Retraction] Why should the old value to retract come from the sink's stored contribution?
A: It records what was actually added to the total, which can differ from what the source previously held.
Extra: A missed or filtered event makes the source's before-value an unsafe substitute.

---

Q: [Ch05 / Duplicate Updates] A consumer applies `total += after - before`. Why is redelivery of one update unsafe even though the formula subtracts the old value?
A: The same difference is applied a second time.
Extra: Exactly-once transport does not by itself make an external sink's effect idempotent.

---

Q: [Ch05 / Position Guard] A sink already stores each row's contribution. Why does it still need a per-key source position?
A: To stop a replayed older version from replacing a newer contribution.
Extra: Ignore events at or below the stored position, using positions that are comparable for that key.

---

Q: [Ch05 / Atomicity] A crash commits the sink's stored contribution but not the total. Why can a replay fail to repair it?
A: The replay sees the change as already applied and leaves the total wrong.
Extra: Commit the contribution, its position and the total in one transaction.

---

Q: [Ch05 / Non-Invertible Aggregates] The order holding today's maximum value is deleted. Why is retracting its value insufficient?
A: The maximum alone does not tell you the next-largest value, so it must be recomputed.
Extra: The same issue affects minimum; distinct count also needs recomputation or extra per-value state.

---

Q: [Ch05 / Dirty Windows] An order moves from Monday to Tuesday. Why must both windows be marked dirty?
A: Monday must lose the contribution and Tuesday must gain it.
Extra: Derive dirty windows from both the old and new grouping values.

---

Q: [Ch05 / Dirty Windows] Why must a state change and its dirty mark commit together?
A: Otherwise a crash can leave changed data whose outdated total is never scheduled for recomputation.
Extra: The invariant is that every window that might be wrong is on the dirty list.

---

Q: [Ch05 / Dirty Windows] Why is it unsafe to remove a dirty mark before committing the window's new total?
A: A crash between the two leaves a wrong total with no record that it needs work.
Extra: Commit the overwrite and mark removal together.

---

Q: [Ch05 / Recompute] Why does computing a window from current state make a rerun safe, unlike adding to its previous total?
A: The same state yields the same total, which replaces the old result.
Extra: Safety requires both recomputation from state and an overwrite.

---

Q: [Ch05 / Empty Windows] A day's last order is deleted. Why can an upsert of fresh grouped results leave the old total behind?
A: The query returns no row for that day, so nothing overwrites the old one.
Extra: Delete the window's result and then insert, within one transaction.

---

Q: [Ch05 / Dedup vs Retraction] A pipeline drops exact duplicate events. Why can it still double-count an updated order?
A: The new version is a different event, and deduplication does not remove the old version's contribution.
Extra: Replace or retract the prior contribution for the same business key.

---

Q: [Ch05 / Testing] An aggregator passes with ordered, unique input. What test change checks its behaviour under reordering and replay?
A: Shuffle and repeat the input, then compare amounts for each window with a known answer.
Extra: Include updates and deletes; matching row counts do not verify values.
