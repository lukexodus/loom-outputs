---
deck: Learning::ctf_04_digital_forensics
tags: [weave, ch09]
status: draft
---

[Ch09 / Independence and Corroboration]  
Q: Why do a LNK file and a Jump List entry for the same file open count as one witness, not two?
A: The shell recorder wrote both from the same event, so they fail together and are derived, not independent.
Extra: Independent means it can fail without the other; shared recorder plus shared event means shared failure.

---

[Ch09 / Independence and Corroboration]  
Q: Why do an MFT timestamp and a USN journal record for the same file change not corroborate each other?
A: NTFS produces both from one file-system event, so they are the same recorder speaking twice.
Extra: Corroboration needs a different writer, such as a network sensor or an application log, not another view of the same writer.

---

[Ch09 / Independence and Corroboration]  
Q: When you state how strongly a claim is supported, what do you count?
A: Independent recorders for that claim, not the number of artifacts.
Extra: Copies aren't witnesses, so artifact count inflates confidence without adding any.

---

[Ch09 / Independence and Corroboration]  
Q: Two sources disagree on an event time. When is that a real contradiction rather than expected noise?
A: Only when the gap exceeds E = zone offset + |δ| + ρ (clock skew and timestamp resolution included).
Extra: Compute the expected gap first; a gap inside E is explained, not contradictory.

---

[Ch09 / Independence and Corroboration]  
Q: A teammate says "these two sources disagree, so one of them is wrong." What is the flaw?
A: A disagreement within the expected gap E is normal, and even beyond E the cause may be a frame or zone error rather than a faulty source.
Extra: Check zone, skew and resolution before blaming either artifact.

---

[Ch09 / Independence and Corroboration]  
Q: After 60 minutes you hold only one recorder's artifacts for a claim. What do you do?
A: Stop parsing that source, downgrade the claim's status, and go find a second, causally independent recorder.
Extra: More parsing of the same recorder cannot raise independence, only a new writer can.

---

[Ch09 / Negative Evidence]  
Q: Contrast "not recorded" with "overwritten." What differs about the record's history?
A: Not recorded means the record was never created (feature or auditing off); overwritten means it existed but aged out.
Extra: Overwriting moves the coverage start past the event; never-recorded leaves the window intact but empty.

---

[Ch09 / Negative Evidence]  
Q: Contrast "not collected" with "not parsed." What failed in each?
A: Not collected: the source was never acquired. Not parsed: it was acquired, but a tool error, missing symbols or unreplayed logs prevented reading it.
Extra: The fix differs: go acquire it versus fix the tooling and re-run.

---

[Ch09 / Negative Evidence]  
Q: Why is "not present" the only absence class that supports non-occurrence?
A: It requires the source to have been collected, parsed, recording, and still retaining data over the event time.
Extra: Fail any one gate and the absence says something about your process, not about the event.

---

[Ch09 / Negative Evidence]  
Q: What does a coverage window statement give you, and why does it matter for absences?
A: It states the earliest and latest times the source can speak about, so an absence outside that window carries no weight.
Extra: A log that starts after the event cannot show the event didn't happen.

---

[Ch09 / Negative Evidence]  
Q: Why are absences found in a memory snapshot always window-bounded?
A: The snapshot holds no history before its capture time, so it can only speak to state near that instant.
Extra: "Not in RAM" never supports "never happened."

---

[Ch09 / Negative Evidence]  
Q: Your search of a source returned zero hits. What do you verify before calling it a negative result?
A: That the tool actually printed rows on that data, since a clean search over unread data is a failed search.
Extra: A known-positive control row proves the pipeline can see data at all.

---

[Ch09 / Negative Evidence]  
Q: You can't classify an absence within the timebox. How do you record it?
A: As "unclassified," not as a guessed class.
Extra: A guessed "not present" can silently become a non-occurrence claim later.

---

[Ch09 / Negative Evidence]  
Q: What turns a bare "nothing found" into a defensible result?
A: Scope: what was looked for, where, how, and over what window, plus the absence class and its strength.
Extra: Without scope, a reader cannot tell a real negative from an unsearched space.

---

[Ch09 / Cited Timeline]  
Q: Why must the evidence hash cover the data inside the image rather than the `.E01` file?
A: The container hash describes the wrapper (compression, metadata), not the disk content, so it can't pin down the evidence identity.
Extra: Hashing the `.E01` and calling it the evidence hash is a named trap in the header block.

---

[Ch09 / Cited Timeline]  
Q: Why convert times to UTC once and take the offset from the artifact?
A: One conversion avoids compounding errors, and an artifact-derived offset (such as the time-zone key) is evidence while an assumed one is a guess.
Extra: Keep the original local value beside the UTC value so a reviewer can audit the step.

---

[Ch09 / Cited Timeline]  
Q: Why write a row's falsifier before saving it to the timeline?
A: It forces you to name what observation would break the claim; if you can't, the row is a story fit, not a testable claim, and gets downgraded.
Extra: "It fits the story" is not admission criteria for the table.

---

[Ch09 / Cited Timeline]  
Q: Why must a citation include tool version and exact command, not just the artifact path?
A: Parser output can change across versions and options, so a reviewer needs all four fields (image hash, path or inode, tool and version, command) to reproduce the row.
Extra: A blank field makes the row unreproducible, so it fails the invariant.

---

[Ch09 / Cited Timeline]  
Q: Why can no single artifact type earn the status "exfiltrated"?
A: One artifact type reflects one recorder's view of local activity and says nothing about receipt elsewhere.
Extra: Exfiltration needs an independent writer, such as a network or remote-side record.

---

[Ch09 / Cited Timeline]  
Q: A sync-client log shows a `CREATE` event. Why is that not proof of an upload?
A: It records local file detection or queueing, not transfer completion or remote receipt.
Extra: The same logic applies to USB: a device record shows attachment, not that data was copied.

---

[Ch09 / Cited Timeline]  
Q: The same message appears in two logs. Does that make it corroborated?
A: No, it's duplication; independence requires different writers.
Extra: Check who wrote each copy before counting them as two sources.

---

[Ch09 / Cited Timeline]  
Q: Why does the cannot-support section always exist, even when short?
A: It tells the reader which claims the evidence does not reach, which prevents silent overreach and makes the report defensible.
Extra: An empty section is itself a claim that nothing is unsupported, which is rarely true.

---

[Ch09 / Capstone I: Disk-Only]  
Q: Given a "what, when, how" exfiltration question on one disk image, what's the first analytic move?
A: Decompose it into exfiltration channels and probe them cheapest-first.
Extra: Cheap probes reach a first supported claim fast, instead of running every parser.

---

[Ch09 / Capstone I: Disk-Only]  
Q: You have no supported claim at 45 minutes. Do you parse more artifacts?
A: No, re-triage: revisit channel decomposition and pick different probes.
Extra: Parsing more of the same ground rarely creates a claim; the stuck point is the plan.

---

[Ch09 / Capstone I: Disk-Only]  
Q: A USB device's first-attach time is 14:02. Why can't you publish it as the file copy time?
A: Attach time marks the device connecting, and a copy could have occurred at any later time, or never.
Extra: A copy claim needs file-level evidence, such as shell artifacts or a timestamp on the copied data.

---

[Ch09 / Capstone I: Disk-Only]  
Q: A mail client shows a message in the Sent folder with an attachment. What status does the claim "recipient received it" get?
A: Unsupported (the record shows local queue or send, not delivery).
Extra: Receipt needs a recipient-side or server-side recorder.

---

[Ch09 / Capstone I: Disk-Only]  
Q: Why is "matching the published key" the wrong goal in an unaided capstone?
A: The deliverable is rows you can defend with evidence, falsifiers and status, not a copy of an answer.
Extra: A correct claim with no citation or falsifier is still an indefensible row.

---

[Ch09 / Capstone I: Disk-Only]  
Q: The scenario text says the insider "obviously" copied the files. How does that enter the report?
A: It doesn't as evidence; anything not backed by an artifact goes in the cannot-support section.
Extra: Filling gaps from scenario narrative is a named error trap.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Two sources differ by exactly 5 hours plus a few seconds. What do you check first?
A: Time zone and frame (UTC vs local) before suspecting clock error.
Extra: A whole-hour offset is zone-shaped; the leftover seconds are the skew.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Two artifacts agree on a time but share a clock. How many corroborating sources do you have?
A: One source family, since a shared clock makes them dependent.
Extra: Agreement is only informative when it comes from separate clocks or writers.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Netscan shows an ESTABLISHED connection but the pcap has no matching open flow. What do you record, and what do you test?
A: Record a contradiction, then test three suspects: a stale memory entry, a wrong time frame, or a sensor gap.
Extra: Don't pick a winner until the three suspects are ruled in or out.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Why is the pcap a safe reference clock while a printed offset in another report is not?
A: Capture formats store timestamps in UTC; an offset printed elsewhere is only a claim until an artifact such as the time-zone key confirms it.
Extra: Treat every unconfirmed offset as a hypothesis.

---

[Ch09 / Capstone II: Multi-Source]  
Q: You derived a skew bound for DC01. Can you apply it to the Desktop?
A: No, each host is its own recorder and needs its own bound.
Extra: Skew is an interval from event pairs on that host, never a number copied from another host or report.

---

[Ch09 / Capstone II: Multi-Source]  
Q: How do you establish a skew bound between two hosts?
A: Use event pairs observed on both sources and derive an interval from the differences.
Extra: No pair at 60 minutes means use a fallback anchor, or declare "no common anchor" and mark cross-source order as unordered.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Network, disk and memory each show something about one intrusion. Why can't one substitute for another?
A: Network shows movement, disk shows persistence, and memory shows state at one instant, so each answers a different question.
Extra: Absence in one layer says nothing about the others.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Why is reading a sorted merged timeline as "history" an error?
A: Sorting mixes clocks with different skew and frames, so the apparent order can be an artifact of the merge.
Extra: Where skew bounds overlap, order is unordered, not sequential.

---

[Ch09 / Capstone II: Multi-Source]  
Q: A last-access time on a file is updated and a zip appears in the USN journal. Do these prove the data was transferred?
A: No, access time shows a read and the zip shows creation; neither shows data leaving the host.
Extra: Transfer needs a movement-layer recorder, such as the pcap or a remote log.

---

[Ch09 / Capstone II: Multi-Source]  
Q: Why can't you assume a memory-resident image hashes like its disk copy?
A: Loaded images are modified in memory (relocations, patched or unpaged regions), so the bytes differ from the on-disk file.
Extra: Compare with the proper normalization, or treat the mismatch as expected rather than as tampering.

---

[Ch09 / Capstone II: Multi-Source]  
Q: A write-up gives you a timestamp for the key event. Can you cite it as evidence?
A: No, re-derive it from your own artifacts and cite those.
Extra: A secondary timestamp has no recorder you can verify or falsify.
