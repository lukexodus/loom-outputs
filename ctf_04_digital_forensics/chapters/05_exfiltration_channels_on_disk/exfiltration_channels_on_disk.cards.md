---
deck: Learning::ctf_04_digital_forensics
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Browser SQLite] Why does copying only `History` miss recent browsing, and what is the fix?
A: Committed changes sit in `History-wal` until a checkpoint merges them, so the db-only copy lacks the newest frames. Copy the db together with its sidecars.
Extra: Commit → WAL frame → (checkpoint) → main file, so the newest evidence is the part most likely to be unmerged.

---

Q: [Ch05 / Browser SQLite] Why hash the database and sidecars first and analyze only a copy?
A: Opening a database that has a WAL can change it, for example through a checkpoint, so you would alter the evidence.
Extra: Hash first so you can later show the working copy started identical to the original.

---

Q: [Ch05 / Browser SQLite] Contrast: what does `-wal` hold versus the freelist?
A: `-wal` holds the newest committed changes not yet merged into the main file. The freelist holds released pages that may still contain old bytes.
Extra: WAL is recent data you must include. The freelist is deleted data you may recover by searching free space.

---

Q: [Ch05 / Browser SQLite] After a DELETE, why might old row content still be recoverable?
A: DELETE releases the cell or page without necessarily zeroing it.
Extra: Whether remnants survive depends on the writer's `secure_delete` setting, which is not stored in the database file [Inference], so you can't assume it from the file alone.

---

Q: [Ch05 / Browser SQLite] Chrome `last_visit_time` values decode to the year ~2384. What is the most likely mistake?
A: You treated the WebKit timestamp (µs since 1601) as Unix microseconds.
Extra: Divide by 1,000,000, then subtract 11644473600. Impossible dates mean re-triage the epoch, not report the date.

---

Q: [Ch05 / Browser SQLite] Chrome and Firefox timestamps: what is the epoch difference?
A: Chrome uses WebKit microseconds since 1601. Firefox uses Unix microseconds since 1970.
Extra: Identify the browser before choosing the decoder.

---

Q: [Ch05 / Browser SQLite] What does a row in Chrome's `downloads` table show, and what direction of transfer is it?
A: A file the browser downloaded, so inbound only.
Extra: It says nothing about files leaving the machine. Upload evidence must come from other artifacts.

---

Q: [Ch05 / Browser SQLite] A `visits` row shows a user loaded a cloud-storage upload page. What can you conclude about exfiltration?
A: Only that the page loaded. A file being sent is inferred, not observed.
Extra: History proves a page loaded, never that a file was sent. Corroborate with sync, email, or journal artifacts.

---

Q: [Ch05 / Browser SQLite] You find no trace of a URL in the browser data. What must your absence statement name?
A: The sidecars included, the free space searched, and the browsers not covered.
Extra: Without that scope, an absence claim can't be tested or defended.

---

Q: [Ch05 / Browser SQLite] Why list the profile directory before choosing what to copy?
A: Older Chrome (2015-era) may use `History-journal` instead of `-wal` [Inference], so you need to see which sidecars actually exist.
Extra: Assuming `-wal` would silently drop the rollback journal.

---

Q: [Ch05 / Email and Sync] Contrast: what does a message in Sent Items prove versus delivery?
A: It proves submission by the client, not delivery to the recipient.
Extra: Sending writes a local copy, so you need server or recipient evidence to claim delivery.

---

Q: [Ch05 / Email and Sync] A file is copied into a cloud-sync folder. What does that alone create, and what is still unproven?
A: It creates a local record (e.g. a `local_entry`). Upload is a later, separately recorded step that remains unproven.
Extra: Look for the `local_entry` / `mapping` / `cloud_entry` chain to support an upload claim.

---

Q: [Ch05 / Email and Sync] Why compare a case file's MD5 with a sync database's checksum column?
A: A match ties that specific file content to a particular sync record, which is stronger than a filename match.
Extra: It still reflects client-side rows, not server state. Treat the claim as inferred.

---

Q: [Ch05 / Email and Sync] Why can client database rows never prove what the server holds?
A: They record what the client believed or logged, and a deletion or later sync can change or remove them.
Extra: Absence of a row proves nothing without a stated scope.

---

Q: [Ch05 / Email and Sync] Folder or file-open artifacts appear near the time of a suspected copy. What do they corroborate?
A: User involvement with the files, not transfer.
Extra: Combine them with sync or email artifacts to support a transfer claim.

---

Q: [Ch05 / Email and Sync] In an exercise, why is the scenario script never cited as evidence?
A: It is ground truth for the exercise, not an artifact you recovered.
Extra: Your conclusions must rest on observed artifacts, each labeled observed / inferred / unsupported.

---

Q: [Ch05 / USN and Event Logs] Why does a full USN journal limit what you can claim about early activity?
A: Oldest history is discarded when it fills, so the first record's time is the earliest time the journal can speak about.
Extra: Anything before that point is uncovered, not absent.

---

Q: [Ch05 / USN and Event Logs] A USN record shows an MFT entry number matching your file, but the sequence number differs. What does that mean?
A: The MFT slot was reused, so the record belongs to a different file.
Extra: File identity is MFT entry plus sequence number, so check both.

---

Q: [Ch05 / USN and Event Logs] A file copy to removable media produces no USN record. Why can't you infer it didn't happen?
A: The journal records changes on its own volume only, and it has no record of copies out to removable media.
Extra: It also never records reads, so it can't show a file was merely opened or viewed.

---

Q: [Ch05 / USN and Event Logs] An expected EVTX event is missing. What may the absence describe?
A: The audit policy, not the action. Many event IDs exist only if the policy was on.
Extra: Audit policy off → no event written, so a missing event is not proof of no action.

---

Q: [Ch05 / USN and Event Logs] A suspect says an action happened at 3 PM local time. How do you compare that with the journal?
A: Convert to UTC using a measured clock offset, and state its error bound.
Extra: The journal records UTC, so an unmeasured offset can make a story look consistent or inconsistent by mistake.

---

Q: [Ch05 / USN and Event Logs] How does a file rename appear in the USN journal?
A: As an OLD-name / NEW-name pair of records for the same file identity.
Extra: Match both records through MFT entry plus sequence to follow the file across names.

---

Q: [Ch05 / USN and Event Logs] The USN record major version isn't 2. What should you do?
A: Stop and re-triage, because a different record version needs a different decoder.
Extra: Windows 7 writes V2, so assuming V2 on other versions can corrupt your parse.

---

Q: [Ch05 / Anti-Forensics] Contrast: event 1102 versus event 104 as clear markers.
A: 1102 marks the Security log being cleared. 104 marks clearing of other logs (e.g. System).
Extra: Both record the clearing account, which is the identity lead.

---

Q: [Ch05 / Anti-Forensics] A user cleared the Security log. Why does evidence still exist elsewhere?
A: A clear acts on one log file, so artifacts from other components survive, such as the USN journal, Prefetch, and registry.
Extra: Triangulate across components instead of concluding the evidence is gone.

---

Q: [Ch05 / Anti-Forensics] Why does wiping a file leave its own evidence?
A: Wiping creates rename, overwrite, and delete records in the journal and MFT.
Extra: Deleting that residue creates new residue (USN delete), so cleanup itself leaves a trail.

---

Q: [Ch05 / Anti-Forensics] Name four residue sources for a wiper tool.
A: Prefetch `.pf`, USN rename/delete records, deleted MFT entries, and registry keys (with last-write time) or the tool's saved configuration.
Extra: Each comes from a different component, so a wiper must defeat all of them to disappear.

---

Q: [Ch05 / Anti-Forensics] There is no Prefetch entry for a suspected wiper. Can you say it never ran?
A: Not without scope. Prefetch can be disabled, so the absence is only scoped.
Extra: Record why you believe Prefetch was or was not enabled before relying on it.

---

Q: [Ch05 / Anti-Forensics] Why replay a registry hive's transaction log before trusting a registry absence?
A: A dirty hive's newest changes may live only in the transaction log, so the missing key could be sitting in unreplayed data.
Extra: Same logic as the browser WAL: unmerged sidecar data is part of the evidence.

---

Q: [Ch05 / Anti-Forensics] The USN window is shorter than the event-log window. How should you scope a conclusion?
A: Check both and state the narrower window as the limit for any claim that relies on both.
Extra: Each source's first record sets its left edge, and the claim can't reach past the shortest edge.

---

Q: [Ch05 / Anti-Forensics] After a timeboxed residue search finds nothing, what do you report?
A: That the window is uncovered, and uncovered is a finding.
Extra: Report it with the coverage statement: source, span, event types it would record, known holes, and what its silence means.

---

Q: [Ch05 / Ledger] Write the five fields of a claim-support-falsifier ledger row.
A: Claim (one sentence) | Supporting artifact | Falsifying artifact | Status (observed / inferred / unsupported) | Search scope.
Extra: The falsifier and scope columns keep you from claiming more than the artifacts support.

---

Q: [Ch05 / Transfer] A sync DB shows a `cloud_entry` for the target file, and the USN journal shows a copy into the sync folder a minute earlier. What status do you assign "file uploaded to the cloud"?
A: Inferred. The client chain and journal support it, but there is no server-side confirmation.
Extra: Client rows never prove server state, so name the falsifier you would need (e.g. server logs or a missing `cloud_entry`) and the scope searched.
