---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Event Time vs Processing Time] An event happens at 11:59 and a pipeline step handles it at 12:02. Which 5-minute bucket does event-time grouping use?
A: 11:55–12:00.
Extra: Processing-time grouping would use 12:00–12:05, because the delay crossed a bucket edge.

---

Q: [Ch6 / Ordering] Why can a partition hold an event from 10:05 ahead of one from 10:01?
A: A partition preserves append order, not the order in which events happened.
Extra: If the earlier event is delayed long enough before appending, the two flip.

---

Q: [Ch6 / Replay Safety] A job upserts rows keyed by the current clock's hour. Why can a replay still create duplicates?
A: The replay reads a different time, so it produces new keys that don't match the old rows.
Extra: An upsert protects only when the same input yields the same key.

---

Q: [Ch6 / Timestamps] A device clock is one hour fast. Does grouping by event time correct the error?
A: No. The event time itself is wrong.
Extra: Event time means when it happened *according to the source*.

---

Q: [Ch6 / Window Boundaries] With 5-minute tumbling windows aligned to the hour, which window gets an event at exactly 12:05:00?
A: [12:05, 12:10).
Extra: Windows include their start and exclude their end.

---

Q: [Ch6 / Sliding Windows] With size 10 minutes, slide 5 minutes, and hour-aligned origin, which windows contain an event at 12:07?
A: [12:00, 12:10) and [12:05, 12:15).
Extra: When the slide is smaller than the size, one event belongs to several windows.

---

Q: [Ch6 / Window Choice] A report needs activity totals "per visit," where visits have no fixed length. Which window type fits?
A: A session window.
Extra: You still have to choose the inactivity gap that separates visits.

---

Q: [Ch6 / Sliding Windows] Why is it wrong to get a grand total by adding the counts of all overlapping sliding windows?
A: The same event appears in more than one window, so it gets counted repeatedly.
Extra: Overlap is intentional for each window's result, but the windows don't partition the data.

---

Q: [Ch6 / Fixed vs Session Windows] How does what determines a window's edges differ between a fixed window and a session window?
A: Fixed edges come from the event time, settings, and origin. Session edges also depend on the user's other events.
Extra: A newly arrived event can therefore extend or merge sessions.

---

Q: [Ch6 / Session Merging] With a 30-minute gap, one user has events at 10:00 and 10:40. An accepted late event arrives for 10:20. What happens to the two sessions?
A: They merge into one session.
Extra: The new event is within the gap of both, so earlier session edges were provisional.

---

Q: [Ch6 / Session Sink] Two emitted sessions merge. Why is upserting only the merged session insufficient?
A: A row for an absorbed session can remain under its old key and must be removed.
Extra: An upsert replaces matching keys but doesn't delete other keys.

---

Q: [Ch6 / Session Determinism] When are final sessions guaranteed to match across different arrival orders?
A: When each run includes the same complete set of events.
Extra: If lateness handling excludes an event in one run, the sessions can differ.

---

Q: [Ch6 / Watermarks] Two active partitions have newest event times 12:20 and 12:09, with $B = 2$ minutes. What is the watermark?
A: 12:07.
Extra: The slower active partition limits progress: 12:09 minus 2 minutes.

---

Q: [Ch6 / Watermark Meaning] Why can an event older than the watermark still arrive?
A: The watermark is an estimate of completeness, not a guarantee about what the source can still send.
Extra: $B$ is the disorder you choose to wait for, not a proven maximum.

---

Q: [Ch6 / Late vs Old] $W$ is 12:07 and an event timestamped 12:06 arrives for window [12:05, 12:10). Is it too late for that window?
A: No. The window hasn't fired, because $W$ is still before 12:10.
Extra: Being older than $W$ doesn't by itself make an event late for its window.

---

Q: [Ch6 / Idle Partitions] Why can one silent partition keep every window from firing, even while others are busy?
A: If it's still considered active, its stale event time holds down the minimum that sets $W$.
Extra: The clock can be used to detect idleness, while $W$ itself comes from event times.

---

Q: [Ch6 / Idle Partitions] What is the risk of marking a silent partition idle so the watermark can advance?
A: When it returns, its events may be late.
Extra: Idleness handling trades completeness for progress.

---

Q: [Ch6 / $B$ vs $L$] You want to accept more late events without delaying the first result. Should you raise $B$ or $L$?
A: Raise $L$, the allowed lateness.
Extra: The cost is a longer revision period. Raising $B$ would delay the first result.

---

Q: [Ch6 / Lateness Timeline] For window [12:00, 12:05) with allowed lateness $L = 5$ minutes, until what watermark can it still be revised?
A: Until $W$ reaches 12:10.
Extra: It first fires at $W \ge$ 12:05. Both points are measured in watermark progress, not wall-clock time.

---

Q: [Ch6 / Lateness Guarantee] With $B = 2$ and $L = 5$ minutes, is an event 9 minutes behind the newest event time seen certain to be excluded?
A: No. It's only outside the guarantee and may still be counted if the watermark lags.
Extra: $d \le B + L$ guarantees inclusion; $d > B + L$ doesn't guarantee exclusion.

---

Q: [Ch6 / Correct vs Divert] A downstream consumer can't accept changes to published values. What should happen to too-late events instead of in-place correction?
A: Divert them to a side output.
Extra: This keeps them for separate handling or reconciliation, unlike dropping them.

---

Q: [Ch6 / Revised Results] A window total is revised from 10 to 12. Why is appending both rows dangerous if readers sum the rows?
A: They'd read 22 instead of 12.
Extra: A revised result replaces the value under the same key; it isn't a delta.

---

Q: [Ch6 / Version Guard] A sink upserts full totals by business key. Why also guard on version?
A: So an older replayed result can't overwrite a newer one.
Extra: The key targets the right row; the guard controls which value wins.

---

Q: [Ch6 / Version Guard] Why can using the event count as the version fail if events can be retracted?
A: A newer, correct result can have a lower count and be rejected.
Extra: This guard assumes events are only added and each is counted once.

---

Q: [Ch6 / Checkpoints] Why is saved keyed state alone not enough for recovery?
A: You also need the next input offsets that match that state.
Extra: Without them, the job can't know where to resume replay.

---

Q: [Ch6 / Checkpoint Mismatch] Recovery loads state that is *ahead* of the saved offsets. What goes wrong with a running count?
A: Records already in the count are replayed and counted again.
Extra: State and offsets must describe the same point in the input.

---

Q: [Ch6 / Checkpoint Mismatch] Recovery loads offsets that are *ahead* of the saved state. What goes wrong?
A: The records in the gap are skipped, so their effects are lost.
Extra: Replay starts after input the restored state never absorbed.

---

Q: [Ch6 / Checkpoint vs Sink] State and offsets are restored consistently. Why can an external table still be double-incremented?
A: Restoring the engine doesn't undo writes already made, and replay can apply the increments again.
Extra: Check the sink's replay behaviour separately from the engine's recovery.

---

Q: [Ch6 / State Expiry] A deduplication job expires IDs after 1 hour, and a copy arrives 2 hours after the original was processed. What happens?
A: It's treated as new and counted again.
Extra: Expiry limits state growth but also limits how long duplicates are recognised.

---

Q: [Ch6 / Join Eviction] A payment may follow its order by at most 15 minutes. For an order at 12:00 with no extra lateness, when can the join safely forget it?
A: Once the watermark passes 12:15.
Extra: No on-time matching payment can remain; a late one isn't guaranteed to join.

---

Q: [Ch6 / Join State] One input of a time-bounded stream-stream join stalls while remaining active. Why does the other side's state grow?
A: The minimum watermark stalls, so entries can't be proven safe to evict.
Extra: The time rule bounds state only while watermarks make progress.

---

Q: [Ch6 / Enrichment] A replayed order must get the price in effect when it was placed. Latest-value or versioned lookup?
A: Versioned lookup, selected by the order's event time.
Extra: It works only if the table history for that time is still available.

---

Q: [Ch6 / Reproducibility] Why can replaying identical events through a latest-value enrichment give different output?
A: The lookup table may have changed since the first run.
Extra: Lookup data is an input to the result, just as the events are.
