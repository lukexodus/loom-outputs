---
deck: Learning::ctf_04_digital_forensics
tags: [weave, ch00]
status: draft
---

[Ch00 / Evidence Integrity]  
Q: Why is mounting a dirty ext4 image with `-o ro` alone not safe?
A: Mounting can replay the journal, and replay is a write to the image.
Extra: `ro,noload` skips replay, and `losetup -r` blocks the write at the device layer regardless of mount options.

---

[Ch00 / Evidence Integrity]  
Q: Why attach the image read-only with `losetup -r` instead of relying on mount flags?
A: Protection at the lowest layer blocks writes from every layer above it.
Extra: Mount flags only constrain the filesystem driver, so a replay or a tool bug can still write if the block device is writable.

---

[Ch00 / Evidence Integrity]  
Q: You see a journal or dirty flag on a filesystem in your evidence image. What is your first handling move?
A: Attach read-only, mount with `ro,noload`, and hash before and after.
Extra: The before/after hashes prove the mount did not alter the evidence.

---

[Ch00 / Evidence Integrity]  
Q: What is the correct order of operations when you receive an evidence file?
A: Hash it, copy it, then work only on the copy.
Extra: The original hash is your reference for every later check, and the untouched original is your fallback.

---

[Ch00 / Evidence Integrity]  
Q: Your hash of the downloaded image differs from the published hash. What do you do?
A: Stop and re-download, then re-verify.
Extra: Working on a possibly corrupted copy poisons every later finding, and a re-download is cheaper than redoing the analysis.

---

[Ch00 / Evidence Integrity]  
Q: Where should the "published" hash you verify against come from?
A: The original publisher's page, not a secondary page or write-up.
Extra: A secondary page may be stale or copied wrongly, so a match against it proves little.

---

[Ch00 / Evidence Integrity]  
Q: The hash of your copy matches the published hash. What does that establish, and what does it not?
A: It establishes the file is unchanged since hashing. It does not establish authenticity.
Extra: A hash detects change after the hash was taken, not whether the content was genuine to begin with.

---

[Ch00 / Evidence Integrity]  
Q: What mix-up is possible between an E01 file hash and a content hash?
A: The E01 file hash covers the container file, while the content hash covers the acquired disk data, so citing one for the other is wrong.
Extra: Always say which hash you mean, because the two values differ for the same evidence.

---

[Ch00 / Evidence Integrity]  
Q: A file listing and the full image disagree, and deleted data appears only in the image. What does this tell you?
A: The image holds bytes that a file-level copy loses.
Extra: File copies carry only allocated files, while an image also keeps unallocated space and slack.

---

[Ch00 / Time as Data]  
Q: What three components make up a stored timestamp's meaning?
A: Unit, epoch, and zone rule.
Extra: Missing any one of the three means the raw number cannot be turned into a trustworthy time.

---

[Ch00 / Time as Data]  
Q: What is the gap between the FILETIME epoch (1601-01-01) and the Unix epoch (1970-01-01), and why does it matter?
A: 11,644,473,600 seconds. It is the offset needed when converting between the two formats.
Extra: FILETIME counts 100 ns ticks while Unix counts seconds, so you must fix both the unit and the epoch.

---

[Ch00 / Time as Data]  
Q: How do NTFS and FAT differ in how they store timestamps?
A: NTFS stores UTC. FAT stores local clock readings with no zone and 2-second resolution.
Extra: FAT carries no zone information, so any zone for it is an assumption you must state.

---

[Ch00 / Time as Data]  
Q: Which timestamp error is more dangerous: a wrong epoch or a wrong zone label?
A: A wrong zone label.
Extra: A wrong epoch gives absurd years that you notice, while a wrong zone gives a plausible but wrong time that passes unnoticed.

---

[Ch00 / Time as Data]  
Q: Why normalise all timestamps to UTC at ingest rather than at analysis time?
A: Mixed zones in one table silently corrupt event ordering.
Extra: Converting once at ingest means every later sort and comparison uses one consistent reference.

---

[Ch00 / Time as Data]  
Q: What is clock skew, and how should it be reported?
A: Skew is the machine clock minus a trusted reference, reported with an uncertainty.
Extra: A timestamp is a machine's clock reading, so claims about true time require a skew estimate.

---

[Ch00 / Time as Data]  
Q: When does a constant-skew correction fail?
A: When the clock drifted, so the offset was not the same over the whole period.
Extra: A single offset fits only a clock that was off by a fixed amount, so drift needs a per-period estimate.

---

[Ch00 / Time as Data]  
Q: A decoded timestamp lands in 1601 or 1970, or after 2004-09-20 for this case. What is the response?
A: Stop and re-check epoch and byte order.
Extra: Such dates are typical decoding errors (wrong epoch, unit, or byte order), not real events.

---

[Ch00 / Time as Data]  
Q: A FAT timestamp reads 14:00 and an NTFS timestamp for the same event reads 06:00 UTC. How do you proceed?
A: State your assumed FAT zone explicitly, convert it to UTC, and only then compare.
Extra: The 8-hour gap fits a UTC+8 reading, but that is an assumption to label, not a fact the format provides.

---

[Ch00 / Time as Data]  
Q: Your only evidence for a timestamp's zone is somebody's write-up. What does the stop rule say?
A: Stop and find evidence in the artifacts themselves.
Extra: A write-up's zone claim is secondhand and cannot stand in for something you can show in the data.

---

[Ch00 / Time as Data]  
Q: Your timestamp conversions disagree between two sessions. Why does read-only handling plus a matching image hash help?
A: It rules out a changed image as the cause.
Extra: That leaves the conversion method (epoch, byte order, zone) as the likely culprit.

---

[Ch00 / CTF Mechanics]  
Q: What makes a first triage step the right one?
A: It is the cheapest discriminating step: low cost, and its result changes the plan.
Extra: A cheap step whose result changes nothing, or a powerful one that costs too much, is the wrong first move.

---

[Ch00 / CTF Mechanics]  
Q: You get a hit on the flag prefix in a search. What is its status?
A: A candidate, not an answer.
Extra: The prefix is a search key, so a hit still needs the supporting artifact before you rely on it.

---

[Ch00 / CTF Mechanics]  
Q: What triggers re-triage in the timebox rule?
A: Elapsed time reaching T_re = 0.25 T with no supported claim.
Extra: A fixed trigger prevents sunk-cost drift on a path that has produced nothing.

---

[Ch00 / CTF Mechanics]  
Q: Why is "it's a gzip file" not progress toward a supported claim?
A: It is setup, not a claim: it describes the container and does not answer the question.
Extra: A claim is a statement about the case that evidence can support or falsify.

---

[Ch00 / CTF Mechanics]  
Q: What is the safe handling of a downloaded challenge file?
A: Hash the download, keep the original, and remove write permission.
Extra: This preserves a verified reference copy that your analysis can never alter.

---

[Ch00 / CTF Mechanics]  
Q: How does a flag differ from a defensible answer?
A: A flag is a string that scores, while a defensible answer is a claim you can support with an artifact.
Extra: Chasing the flag alone invites guessing, and the supported claim is what the flag should confirm.

---

[Ch00 / CTF Mechanics]  
Q: Why does "the flag is in the first file I open" fail as a plan?
A: The clock and an empty log expose it: no supported claim by the re-triage point means the path should be dropped.
Extra: Re-triage is not giving up, it is picking the next cheapest discriminating step.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: You are about to write the verb "copied" in a finding. What artifact must you find?
A: An artifact that shows copying itself, not one for a neighbouring verb like opened or deleted.
Extra: Each verb needs support specific to it, or the claim outruns the evidence.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: Why must the falsifier be named before the search?
A: Naming it afterwards lets you bend it to fit what you found.
Extra: A pre-registered falsifier makes the search able to prove you wrong.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: You cannot name a falsifier for a claim within 5 minutes. What do you do?
A: Split the claim into narrower ones or re-triage.
Extra: A claim with no testable falsifier is probably too vague to support.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: How strong can a ledger row's status be relative to its evidence chain?
A: No stronger than the weakest link in the chain.
Extra: One unverified step, such as an assumed zone, caps the whole conclusion.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: What does an "unsupported" status mean?
A: The claim was not shown by your artifacts, not that the event did not happen.
Extra: Absence of evidence in what you examined is not evidence of absence.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: Why is raw tool output not a finding?
A: A finding links a claim to an artifact and a falsifier, and the output is only data until interpreted.
Extra: Pasting output skips the interpretation step where errors like wrong zones or epochs creep in.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: Why is an answer key not a valid artifact in the ledger?
A: It is an assertion of the result, not evidence located in the image.
Extra: Support must be bytes you can locate and re-check in the evidence.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: You have two timestamps from different artifacts. What must you do before comparing them?
A: Label the zone of each.
Extra: Different artifacts may use different zone rules (e.g., NTFS UTC vs FAT local), so unlabeled values can mislead.

---

[Ch00 / Claim–Support–Falsifier Ledger]  
Q: A real artifact supports a neighbouring fact but not your conclusion. What is the trap?
A: Letting it stand in for the conclusion.
Extra: A genuine artifact supports only what it actually shows, so record the gap instead of rounding it up.
