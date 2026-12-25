---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Event Stream] A team runs its batch detection script every minute and calls it streaming. Each run starts with empty variables and reads only the newest records. What attack pattern can it miss?

A: A sequence whose steps fall in different runs.

Extra: Frequent reruns lower the delay but do not carry read position or rule memory from one run to the next.

---

Q: [Ch7 / Event Stream] A consumer restarts and resumes at its saved read offset. Why can it still miss a two-step attack?

A: The offset says where to read next, not that step one was already seen.

Extra: Step one sits behind the offset, so it is not reread unless state is restored or rebuilt.

---

Q: [Ch7 / State] A rule fires when a record's own `failures_last_hour` field exceeds 20. Is the rule stateful?

A: No. It judges the current record against a fixed setting.

Extra: The history still exists, but whatever produces that field has to remember it.

---

Q: [Ch7 / Validation] A record is valid, but its host has no match in the asset table. What should the pipeline do with it?

A: Pass it on with the host marked `unknown`.

Extra: A failed enrichment lookup does not make the event unreadable, and dropping it could hide activity on an untracked machine.

---

Q: [Ch7 / Dead-Letter Queue] Why should a dead-letter entry keep the raw record and not only the error message?

A: So the record can be inspected and replayed after the parser is fixed.

Extra: The reason and source pointer explain the failure, but they cannot reconstruct the lost evidence.

---

Q: [Ch7 / Accounting] The pipeline passes 99.9% of all records. Why must `read = passed + dead-lettered` and the dead-letter rate still be checked per source?

A: One small but important source could be losing every record while the total looks healthy.

Extra: The equation exposes unaccounted loss, while the per-source rate exposes records piling up in the dead-letter queue.

---

Q: [Ch7 / Error Handling] Why is `except: continue` especially dangerous in a detection parser?

A: Failed records vanish silently, so a blind spot looks like a quiet day.

Extra: Missing input produces no rule matches and therefore no alert to draw attention to it.

---

Q: [Ch7 / Dead-Letter Queue] One source's dead-letter count suddenly jumps. What should you do first?

A: Read samples, looking for schema drift or hostile input.

Extra: The count shows that handling changed, but only the raw records can suggest why.

---

Q: [Ch7 / Enrichment] An alert's IP address was enriched to a hostname, and you are about to isolate that host. What must you verify?

A: That the IP belonged to that host at the event time.

Extra: Address assignments change, so a current lookup can point to an innocent machine.

---

Q: [Ch7 / Windows] A rule meant to catch 10 failures within 60 seconds counts per clock minute. An attacker makes 5 failures at 12:00:55 and 5 at 12:01:05. What happens?

A: No alert, because each tumbling window counts only 5.

Extra: "Within 60 seconds" requires a sliding interval, not two events sharing a clock minute.

---

Q: [Ch7 / Tumbling Windows] A 15-second burst starts at a random point relative to 60-second tumbling windows. What is the probability that a boundary cuts it?

A: $15/60 = 25\%$.

Extra: The $d/W$ estimate assumes random alignment and $d<W$, which an attacker who times the boundary can violate.

---

Q: [Ch7 / Hopping Windows] With window length 60 s and step 10 s, what is the longest burst duration guaranteed to fit wholly in some window?

A: 50 seconds.

Extra: The limit is $W-S$ because a burst may begin almost one full step after a window starts.

---

Q: [Ch7 / Window Choice] An analyst wants to group "everything during one run of user activity," however long it lasts. Sliding or session window?

A: Session window.

Extra: A session ends after an inactivity gap, while a sliding window covers a fixed span.

---

Q: [Ch7 / Sliding Windows] What evasion remains after replacing tumbling counts with sliding counts?

A: Pacing events so slowly that too few fall within the window.

Extra: Sliding removes the boundary weakness but still has a finite time horizon.

---

Q: [Ch7 / Sliding Windows] Why must expired records be removed before judging a sliding count?

A: Otherwise old events can push the count over the threshold.

Extra: Simple add-and-expire logic also assumes event-time order, so out-of-order input needs extra handling.

---

Q: [Ch7 / Event Time] Why should window membership follow event time instead of arrival time?

A: The rule is about when actions happened, not when their records reached the collector.

Extra: Transport delays can otherwise separate related actions or group unrelated ones.

---

Q: [Ch7 / Watermark] With watermark delay $D=2$ min, what newest event time $M$ first allows judgment of a window ending at 12:10?

A: 12:12.

Extra: The watermark is $M-D$ and must reach the window end.

---

Q: [Ch7 / Allowed Lateness] A window ends at 12:10 and allowed lateness is $L=5$ min. What watermark makes its result final?

A: 12:15.

Extra: Between watermarks 12:10 and 12:15, the answer is provisional and may change.

---

Q: [Ch7 / Latency Tuning] You want later corrections accepted without delaying the first judgment. Increase $D$ or allowed lateness $L$?

A: Increase $L$.

Extra: First judgment depends on $D$, while finality depends on $D+L$.

---

Q: [Ch7 / Absence Rules] A rule reports "no approval preceded this action." Why wait for finality before alerting?

A: A late approval could still disprove the absence.

Extra: A provisional "no match" describes only the records received so far.

---

Q: [Ch7 / Clock Skew] How can one source with a fast clock make other sources' records late?

A: Its future timestamps raise the newest event time and push the watermark ahead.

Extra: The guarantee that delay up to $D+L$ avoids the late path assumes no clock runs ahead.

---

Q: [Ch7 / Late Events] Why is average delivery delay a poor basis for setting allowed lateness?

A: It hides the slow tail, which is where late records come from.

Extra: Measure each source's delay distribution and keep counting whatever still arrives too late.

---

Q: [Ch7 / State Size] A rule retains 500 records/s for 600 s at 200 bytes each. Approximately how much payload state is that?

A: 60 MB.

Extra: $500 \times 600 \times 200$ bytes excludes indexes and runtime overhead.

---

Q: [Ch7 / Slow Attackers] A rule needs 5 events in a 60-minute sliding window. What even spacing evades it?

A: Any gap greater than 15 minutes.

Extra: Five events span four gaps, so evasion begins when $g>T/(n-1)$.

---

Q: [Ch7 / State Expiry] Why can idle-time expiry fail to bound the state for one constantly active key?

A: Each new record arrives before the timeout and keeps the entry alive.

Extra: Bounding it also requires trimming, summarizing or a size cap, each with a possible detection trade-off.

---

Q: [Ch7 / State Selectivity] What is the detection risk of storing only a narrowly defined step A to save memory?

A: An attack that begins through an excluded variant never enters the chain.

Extra: Higher selectivity reduces state but can also reduce coverage.

---

Q: [Ch7 / Recovery] A consumer checkpoints its offset before sending an alert, then crashes. What failure can result?

A: The alert vanishes.

Extra: Replay starts after the triggering records unless the unsent alert was saved durably.

---

Q: [Ch7 / Recovery] A consumer sends an alert, then crashes before checkpointing past the triggering record. What happens on recovery?

A: It replays the record and may send the alert again.

Extra: This is the repetition cost of at-least-once processing.

---

Q: [Ch7 / Recovery] Why can restoring counter state that is newer than the read offset create a false alert?

A: Replayed records are counted a second time.

Extra: The checkpointed state and offset must describe the same point in the input.

---

Q: [Ch7 / Alert Keys] Why does putting processing time in an alert key defeat replay deduplication?

A: The replayed alert gets a different key.

Extra: Derive identity from stable evidence such as the rule, entity and triggering event identifiers.

---

Q: [Ch7 / Alert Keys] What goes wrong if an alert key contains only the rule name and user?

A: Separate real incidents for that user collapse into one.

Extra: A key needs enough evidence to distinguish occurrences while staying stable across replay.

---

Q: [Ch7 / Deduplication] Why does alert deduplication not make crash recovery correct by itself?

A: It removes repeats but cannot restore lost state or fix corrupted counts.

Extra: Recovery also needs a position consistent with durable state and pending alerts.

---

Q: [Ch7 / Correlation] Step A happens before step B, but B may arrive first. What must the detector store?

A: Unmatched records from both sides.

Extra: Arrival order affects when the match is found, while event time decides whether A preceded B.

---

Q: [Ch7 / State Expiry] B must occur within 10 minutes after A, and records are accepted until the watermark is more than $L$ past their event time. When can stored A be deleted?

A: When the watermark is past $t_A + 10\text{ min} + L$.

Extra: Deleting earlier could discard A while a qualifying B is still acceptable.

---

Q: [Ch7 / Replay Testing] You replay the same input shuffled and with duplicates, with no record becoming late. What should happen to the set of alert keys?

A: It should remain unchanged.

Extra: A difference points to hidden dependence on arrival order or on how many times a record was delivered.

---

Q: [Ch7 / Detection Latency] The later attack step B occurs at 10:00:00 and arrives at 10:00:05. Step A happened earlier but arrives at 10:00:40. What is the emit-on-match latency, ignoring processing time?

A: 40 seconds.

Extra: Measure from the completing action to the arrival of the last record needed, even if that record is A.

---

Q: [Ch7 / Silence Detection] Why can't per-record code detect that a source has stopped sending?

A: With no record, that code never runs.

Extra: Silence detection needs an independent timer and a list of expected sources.

---

Q: [Ch7 / Source Inventory] Why shouldn't the expected-source list consist only of sources recently seen?

A: A dead or never-connected source would be absent from the list and raise no concern.

Extra: Use an inventory, and make removing a source a reviewed change.

---

Q: [Ch7 / Health Checks] A source's heartbeat passes but its rule canary fails. Where should you investigate?

A: Where the canary's path differs from the heartbeat's.

Extra: Hearing from a source does not prove that its records can still trigger the rule.

---

Q: [Ch7 / Canaries] A test event is injected after parsing and produces its alert. Why might the live detector still be deaf after a source renames a field?

A: The canary bypassed the parser and the source's new format.

Extra: A check proves only the path and input shape it exercises.

---

Q: [Ch7 / Pipeline Lag] Records arrive at 1,200/s and are processed at 1,000/s for 10 minutes. With first-in, first-out processing and no initial backlog, about how long will a newly arriving record now wait?

A: 120 seconds.

Extra: The 200/s excess creates 120,000 queued records, which take 120 s to process at 1,000/s.

---

Q: [Ch7 / Watching the Watcher] Why should the pipeline health checker be monitored by an independent service?

A: A failed checker cannot reliably report its own silence.

Extra: Independent failure paths make quiet more credible, though never certain.
