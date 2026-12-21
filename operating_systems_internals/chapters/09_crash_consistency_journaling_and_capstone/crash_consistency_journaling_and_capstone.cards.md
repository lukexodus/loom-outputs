---
deck: Learning::operating_systems_internals
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Crash States] Three block writes are issued to a volatile write cache with no flushes. How does the set of possible crash states differ from what program order suggests?
A: Any subset may have landed, giving $2^3 = 8$ states, not just the 4 prefixes.
Extra: The cache may persist writes out of order; this count assumes each block write is all-or-nothing.

---

Q: [Ch9 / Crash States] An append updates the inode, bitmap, and data block. Only the inode lands. Which kind of damage results?
A: A pointer to a block still marked free, which risks double ownership.
Extra: This breaks R1; a later allocation can hand the same block to another file.

---

Q: [Ch9 / Crash States] An append updates the inode, bitmap, and data block. Only the bitmap lands. Which kind of damage results?
A: A leaked block: marked used but owned by nothing.
Extra: This breaks R2; space is lost, but no file points to the wrong data.

---

Q: [Ch9 / Crash States] An append leaves the new inode and bitmap on disk but not the data. Why can every metadata invariant still pass?
A: The pointer and allocation record agree; neither says what the data block should contain.
Extra: The file can expose junk or stale bytes while being structurally consistent.

---

Q: [Ch9 / Crash States] Why can't a mutex make a multi-block disk update crash-atomic?
A: A lock only coordinates running threads and vanishes in a crash, while the partial disk state remains.
Extra: Mutual exclusion and crash atomicity solve different problems.

---

Q: [Ch9 / fsck] Why can `fsck` repair an allocation bitmap but generally not judge a data block's contents?
A: The bitmap can be checked against pointers, but the data has no second record to compare it with.
Extra: Detection needs some redundancy or a rule that the damaged state violates.

---

Q: [Ch9 / fsck] After repair, `fsck` reports a clean filesystem. Why might the result match neither the old nor the new version?
A: It edits records until they agree, without knowing what operation was intended.
Extra: Structural repair is not rollback to a pre-crash state.

---

Q: [Ch9 / Journaling] Why must journal copies be durable before an unchecksummed commit record is written?
A: Otherwise the commit record could survive while some journal copies are missing.
Extra: Recovery would treat an incomplete transaction as complete and replay invalid contents.

---

Q: [Ch9 / Journaling] What lets a commit-record checksum replace the flush between journal copies and commit?
A: Recovery can detect that the journal contents do not match the commit and discard the transaction.
Extra: Detection is highly probable, not certain.

---

Q: [Ch9 / Journaling] Why must the commit record be durable before checkpointing starts?
A: A partial checkpoint without a durable commit could not be completed by replay.
Extra: Home locations would be partly new while recovery discards the transaction.

---

Q: [Ch9 / Journaling] Why must checkpoint writes be durable before their journal space is freed?
A: Until then, the journal may hold the only complete durable copy of the update.
Extra: Reusing that space early removes the ability to replay.

---

Q: [Ch9 / Journaling] Power fails halfway through checkpointing a durably committed transaction that has not been freed. What should recovery do?
A: Replay the whole transaction.
Extra: It need not know which home writes landed, assuming the journal is intact.

---

Q: [Ch9 / Journaling] Why is logging "set counter to 8" safe to replay when logging "add 1 to counter" is not?
A: Setting the value is idempotent; adding changes the result on every replay.
Extra: Recovery itself can crash and run again.

---

Q: [Ch9 / Journaling Modes] Ordered and writeback modes both journal only metadata. What protection does ordered mode add for newly allocated blocks?
A: Their data reaches home before the metadata that exposes them commits.
Extra: Writeback allows a committed pointer to reveal stale bytes.

---

Q: [Ch9 / Journaling Modes] Why can ordered mode still leave mixed old and new contents after an in-place overwrite?
A: Data is written directly to home locations and is not part of an atomic transaction.
Extra: Some blocks may be overwritten before the crash, with no journaled old or new copy to restore consistency of contents.

---

Q: [Ch9 / Journaling Modes] What extra cost does data journaling pay to make journaled file contents replayable?
A: File data is written twice: to the journal and then home.
Extra: Replay covers committed transactions, not an application's whole multi-step update automatically.

---

Q: [Ch9 / App Updates] In a temp-file replacement, why `fsync` the temp file before renaming it?
A: To keep the real name from referring to contents that are not yet durable.
Extra: `close` alone does not force data to storage.

---

Q: [Ch9 / App Updates] After an atomic `rename`, why must you still `fsync` the directory before acknowledging success?
A: To make the name change durable.
Extra: Atomic means old name binding or new one; it does not mean the new one survives power loss.

---

Q: [Ch9 / App Updates] `fsync` on your temp file returns an error. Why is retrying just `fsync` unsafe?
A: A later success may not mean the earlier failed data reached storage.
Extra: Linux can mark pages clean after writeback fails; abandon the attempt and rewrite from your own buffer.

---

Q: [Ch9 / App Updates] A config and its matching index must change together. Why is replacing each file safely still insufficient?
A: A crash between the two replacements can leave a new file paired with an old one.
Extra: Publish both through one shared commit point, such as a single manifest naming the versioned pair.

---

Q: [Ch9 / Diagnosis] In a jbd2 trace, transaction N has `jbd2_start_commit` but no `jbd2_end_commit` before the crash. What can you conclude about its durability?
A: The trace does not establish that N became durable; check the recovery evidence.
Extra: A missing event may also reflect lost trace records, so it does not prove the commit failed.

---

Q: [Ch9 / Diagnosis] An application writes a temp file and renames it without `fsync`. Why can a power loss leave the final name with missing data?
A: The publishing metadata can become durable before the file data.
Extra: Even ext4 `data=ordered` can allow this with delayed allocation; the exact symptom depends on filesystem and mount settings.

---

Q: [Ch9 / Diagnosis] Why should crash-investigation traces be stored somewhere that survives the failing machine?
A: Buffered local traces can be lost, and recovery changes or hides the crash state.
Extra: Post-reboot evidence alone may not reveal the order of events.

---

Q: [Ch9 / Capstone] Why can a major fault in one thread stall other threads that never fault?
A: They may be waiting for a lock held by the faulting thread.
Extra: Follow each wait to its dependency instead of stopping at the slow request.

---

Q: [Ch9 / Capstone] A hypothesis says waiting threads were directly starved of CPU, but traces show them in `S` on a futex. What should you investigate next?
A: Who holds the lock and why that holder has not released it.
Extra: CPU starvation predicts runnable `R` threads not running; the holder may still be starved.

---

Q: [Ch9 / Capstone] You blame page faults for a 2 s stall, but independent tracing shows only 30 ms of fault delay on the blocking path. What follows?
A: The mechanism does not account for the stall; look for additional or different delays.
Extra: Matching timestamps do not establish a sufficient cause.

---

Q: [Ch9 / Capstone] How can reproduction test whether truncate-before-rewrite is necessary for observed file damage?
A: Reproduce the damage, change only that step, rerun under the same trigger, then restore it and confirm failure returns.
Extra: For intermittent failures, compare repeated trials; necessity in this setup does not make it the only root cause.

---

Q: [Ch9 / Capstone] An update survives repeated process kills. Why does this not show it survives power loss?
A: A process kill leaves the kernel page cache alive, but power loss erases it.
Extra: Test the durability boundary separately from process-interruption safety.
