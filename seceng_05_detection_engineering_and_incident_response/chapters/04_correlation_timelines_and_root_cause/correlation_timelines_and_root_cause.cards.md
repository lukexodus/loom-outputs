---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / One Clock] A host clock is 40 s slow. It logs an event at 10:04:50, and an accurate cloud log records another at 10:05:00. Each time has ±2 s error. Which event happened first?
A: The cloud event. The corrected host time is about 10:05:30, 30 s later.
Extra: Offset is −40 s and `true ≈ reading − offset`; the 30 s gap exceeds the combined 4 s margin.

---

Q: [Ch04 / One Clock] Two events from different clocks are 3 s apart after correction, and each clock has ±2 s error. What can you claim about their order?
A: The order is Unknown.
Extra: Ordering requires `gap > error A + error B`, and 3 s does not exceed 4 s.

---

Q: [Ch04 / One Clock] Why can you trust the interval between two events on one host even when its clock is wrong?
A: Both readings carry the same offset, which cancels on subtraction.
Extra: This fails if the clock was stepped or otherwise changed between the events.

---

Q: [Ch04 / One Clock] Two sources both write timestamps in UTC. Why is that not enough to compare their order?
A: UTC is a way of writing time and does not show that either clock was accurate.
Extra: Normalize the format, correct each offset, then compare against the error margin.

---

Q: [Ch04 / One Clock] A live host is about to be collected. What clock observation must you capture, and why?
A: Its clock reading against a reference time, so the offset can be estimated.
Extra: Without this measurement, later cross-source ordering may have no defensible correction.

---

Q: [Ch04 / Shared Schema] A record has no field naming the user, but the context makes the user seem obvious. What goes in the normalized `user` field?
A: `null`.
Extra: Fields come from the record or documented collection details and format rules; guesses about what happened belong in analysis.

---

Q: [Ch04 / Shared Schema] In a flow record, why can the source address differ from the host that initiated the connection?
A: The source is the sender of the bytes in that record, which may be the reply direction.
Extra: Establishing the initiator needs evidence beyond the source column.

---

Q: [Ch04 / Shared Schema] An `execve` audit record says `success=yes`. What has been established?
A: The program started.
Extra: The result of the system call says nothing about whether the command achieved the attacker's goal.

---

Q: [Ch04 / Shared Schema] A source spreads one event across several lines. What must happen before mapping it to the shared schema?
A: Reassemble the lines into one event.
Extra: Mapping lines separately can inflate counts and split fields that only make sense together.

---

Q: [Ch04 / Shared Schema] Why must a parser count rejected input events instead of silently dropping them?
A: So every input is accounted for and a parsing gap is not mistaken for absent activity.
Extra: Invariant: every input event becomes a row or a counted reject, while the raw copy stays unchanged.

---

Q: [Ch04 / Shared Schema] All logs are now in one store. Why are they not yet correlated?
A: Shared storage does not give their fields shared meaning or link any events.
Extra: A common schema makes rows comparable; a justified pivot key is still needed to join them.

---

Q: [Ch04 / Pivot Keys] Several cloud instances leave through one NAT address. A suspicious API call shows that address and an issued access key ID. Which do you pivot on first?
A: The access key ID.
Extra: The NAT address is shared, while the key leads to a specific credential issuance.

---

Q: [Ch04 / Pivot Keys] A pivot strongly ties an API call to one instance's credential. Why might it not identify the responsible process?
A: Key strength applies to a specific claim, and the credential may be usable by many processes or copied elsewhere.
Extra: Grade each hop separately for exactly what it claims.

---

Q: [Ch04 / Pivot Keys] An attacker's known credential appears from a second, unfamiliar IP. Why should you keep that activity in scope?
A: Credentials can travel, so a different address does not imply a different actor.
Extra: Follow the key, and treat who controlled it as a separate claim.

---

Q: [Ch04 / Pivot Keys] Three connections fit an alert within its time uncertainty window. How should the join be handled?
A: Keep all three and report the candidate count.
Extra: Choosing the nearest timestamp treats clock and logging error as if it did not exist.

---

Q: [Ch04 / Pivot Keys] Exactly one process matches a network connection. Why is the match still not automatically proof?
A: The true process record may be missing, leaving a coincidental match as the only candidate.
Extra: Uniqueness within collected data depends on collection coverage.

---

Q: [Ch04 / Pivot Keys] Why should process connection telemetry include the source port?
A: It helps separate connections that otherwise share a source address and destination.
Extra: Ports can be reused or translated, so check time window and NAT boundaries too.

---

Q: [Ch04 / Timeline] Your anchor is an alert on a suspicious process. Which two relationships should you trace from it?
A: What it used and what it made.
Extra: "Used" leads back toward inputs and causes; "made" leads forward to effects.

---

Q: [Ch04 / Timeline] After tracing an alert back to a malicious uploaded file, why trace forward from that file?
A: The same cause may have produced other effects that never alerted.
Extra: A backward chain explains the alert but does not establish the scope.

---

Q: [Ch04 / Timeline] A scheduler launched a malicious process. What should you investigate next?
A: The job definition or script that told the scheduler to run it, and what changed that file.
Extra: A service manager being the parent does not make it the origin of the instruction.

---

Q: [Ch04 / Timeline] A shared, long-running web server spawns a malicious shell. Why not mark all the server's later activity as malicious?
A: A shared service handles many unrelated inputs, so ancestry alone would spread suspicion too far.
Extra: Find which input reached it and follow the effects linked to that input.

---

Q: [Ch04 / Evidence Grades] A login and a new admin account appear close together. You link them using the assumption that one session did both. What grade is the link?
A: Inferred.
Extra: It becomes Observed only if a record's field states that relationship.

---

Q: [Ch04 / Evidence Grades] What makes a rival explanation a useful competing hypothesis?
A: It fits the current records and predicts something findable that differs from your explanation.
Extra: A rival with no distinguishing prediction cannot be tested by another query.

---

Q: [Ch04 / Evidence Grades] Why write a disconfirming query's "killing result" before running it?
A: It stops you from reinterpreting the result to save your preferred explanation.
Extra: The query must be able to count against the hypothesis.

---

Q: [Ch04 / Evidence Grades] A disconfirming search returns nothing, but logging coverage was never checked. What does it tell you?
A: Nothing about whether the activity occurred.
Extra: With verified coverage, the hypothesis would survive that test, though it still would not be proven.

---

Q: [Ch04 / Drill] You query for network activity shortly after an incident and get no records. The sensor records and retains such traffic. What coverage question remains?
A: Have the records for that window been delivered yet?
Extra: Recorded, retained and delivered must all hold before saying "no sign of."

---

Q: [Ch04 / Root Cause] An attacker exploits an upload flaw to get in. Contrast the initial access with the underlying weakness.
A: Initial access is the event of exploiting the upload; the weakness is the flawed condition that let it succeed.
Extra: The event answers how they got in; the changeable condition answers why it worked.

---

Q: [Ch04 / Root Cause] How do you test whether a proposed weakness was a cause of an attack step?
A: Ask whether that step would have failed if the condition were different.
Extra: An incident can have several causes, including conditions that permit entry and others that widen reach.

---

Q: [Ch04 / Root Cause] A compromised role could read ten buckets, but logs show it reading one. Why does blast radius include all ten?
A: Blast radius is what the attacker could reach, not only what was seen used.
Extra: Keep "reachable" separate from "accessed"; unlogged access to the others is Unknown.

---

Q: [Ch04 / Root Cause] You terminate a compromised host after its temporary credentials were copied elsewhere. Why is containment incomplete?
A: The copied credentials can still work without the host.
Extra: Revoke or deny the credentials as well, and trace anything they created.

---

Q: [Ch04 / Root Cause] The first alert fired on a persistence job. Why is that job not automatically the root cause?
A: It marks where the activity was noticed, while entry and the enabling weakness may be earlier.
Extra: The earliest supported record is also limited by what was logged, searched and retained.

---

Q: [Ch04 / TTPs] You swap the attacker's tool but the behavior keeps the same name. Are you naming a technique or a procedure?
A: A technique.
Extra: Details that change with the tool or environment belong to the procedure.

---

Q: [Ch04 / TTPs] Contrast what a tactic and a technique say about an attacker's behavior.
A: A tactic says why it was done; a technique says how.
Extra: One technique can serve several tactics, so context decides which label fits.

---

Q: [Ch04 / TTPs] A flow record shows a large outbound transfer. Why should the exact exfiltration procedure remain Unknown?
A: The flow record shows communication details, not which commands or method produced the transfer.
Extra: Even calling it exfiltration is an analytic label that needs a grade.

---

Q: [Ch04 / TTPs] A coverage matrix marks a technique green. What must still be verified beyond data collection?
A: That the detection matches the relevant behavior with useful precision.
Extra: Collected, matching and precise are separate checks; a colored cell proves none by itself.

---

Q: [Ch04 / TTPs] Why does labeling an intrusion `T1190` not identify its root cause?
A: It names exploitation of a public-facing application as the method, not the flaw that made it work.
Extra: Remediation needs the specific changeable condition, such as a missing input check.

---

Q: [Ch04 / Drill] Your corrected timeline still shows an effect before its supposed cause. What should you check before replacing the theory?
A: Whether the clock offsets and error margins were applied correctly.
Extra: If the order survives verification beyond the margin, the causal theory must change.

---

Q: [Ch04 / Drill] Why is a time-sorted merge of three log sources not yet an incident timeline?
A: Sorting supplies neither justified links between records nor evidence grades.
Extra: Each row needs a grade and pointer, and each join needs a named pivot key.
