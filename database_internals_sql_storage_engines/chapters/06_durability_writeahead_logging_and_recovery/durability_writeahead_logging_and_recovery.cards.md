---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Transactions] Your connection drops after you send `COMMIT` and before any reply. What may you conclude about the transaction?
A: Its outcome is unknown: either all of its changes were kept or none were.
Extra: The server may have made the commit durable before the reply was lost, so check the database state before retrying.

---

Q: [Ch6 / Transactions] A transfer runs its debit and credit under autocommit with no `BEGIN`. The server crashes between them. Why can the debit survive alone?
A: Each statement is its own transaction, so the debit had already committed.
Extra: Atomicity covers only what is inside one transaction boundary.

---

Q: [Ch6 / Transactions, PostgreSQL] A statement fails inside a `BEGIN` block, and you then send `COMMIT`. What happens to the earlier successful statements?
A: They are rolled back with the rest of the block.
Extra: A successful statement waits for the transaction's outcome; rolling back to a savepoint set before the error is the way to keep earlier work.

---

Q: [Ch6 / Transactions] How does ACID consistency differ from replica consistency?
A: ACID consistency concerns moving between valid database states; replica consistency concerns what different copies show.
Extra: ACID consistency applies even to a single server with no replicas.

---

Q: [Ch6 / Steal and Force] What different question does each policy answer: force versus steal?
A: Force asks whether data pages *must* reach disk before commit; steal asks whether uncommitted changes *may* reach disk.
Extra: The first creates or removes the need for redo, the second for undo.

---

Q: [Ch6 / Steal and Force] Why does no-force create a need for redo?
A: A transaction can be committed while its changed pages on disk are still old.
Extra: Recovery must restore those committed changes from the log.

---

Q: [Ch6 / Steal and Force] Why does steal create a need for undo when pages are overwritten in place?
A: A page holding an uncommitted change can reach disk before a crash.
Extra: Keeping old row versions is another design: unfinished work is hidden instead of overwritten.

---

Q: [Ch6 / Steal and Force] An in-place engine uses steal and force. Which crash repair does this policy pair still require, redo or undo?
A: Undo.
Extra: Force puts committed changes on disk before commit, while steal lets uncommitted ones get there too.

---

Q: [Ch6 / Write-Ahead Rule] Page P has page LSN 120, and the flushed LSN is 100. What must happen before P is written?
A: The log must be durably flushed through at least LSN 120.
Extra: The invariant is page LSN ≤ flushed LSN, whether or not the transaction has committed.

---

Q: [Ch6 / Write-Ahead Rule] Why must a change's before image be durable before the changed page is written?
A: If the transaction does not commit, recovery needs that image to reverse what reached disk.
Extra: Writing the page first could leave an uncommitted value with no record of the old one.

---

Q: [Ch6 / Write-Ahead Rule] A commit record is at LSN 500, and the flushed LSN is 480. Why can't the server report success?
A: A crash could lose the commit record, and recovery would treat the transaction as unfinished.
Extra: Success requires commit record LSN ≤ flushed LSN; the data pages themselves may still be old.

---

Q: [Ch6 / Write-Ahead Rule] A log record was handed to `write()` successfully. Why is that not enough for crash durability?
A: It may still be only in the OS page cache, which a power cut erases.
Extra: It counts as flushed only after a successful `fsync` or equivalent, on storage that honors it.

---

Q: [Ch6 / Commit Latency] How does group commit differ from asynchronous commit in when success is reported?
A: Group commit replies after a shared flush; asynchronous commit replies before the flush.
Extra: Only asynchronous commit puts a short tail of acknowledged commits at risk.

---

Q: [Ch6 / Commit Latency] Why does group commit do little for a single client that commits one transaction at a time?
A: No other commits are waiting to share the flush.
Extra: One flush covers a log prefix, so the gain comes from commits that overlap.

---

Q: [Ch6 / Commit Latency] Under asynchronous commit, T1's commit record precedes T2's in the log. After a crash T2 survived. What do you know about T1's commit?
A: It survived too.
Extra: The log is flushed in order, so the surviving commits form a prefix.

---

Q: [Ch6 / PostgreSQL Settings] What failure does `synchronous_commit = off` risk, compared with `fsync = off`?
A: `synchronous_commit = off` risks losing recent commits; `fsync = off` risks corrupting the database after a power cut or OS crash.
Extra: The first delays the flush but keeps write ordering; the second removes the guarantee that ordering depends on.

---

Q: [Ch6 / Torn Pages] Why can't ordinary change records reliably repair a torn page?
A: They assume an intact starting page, and a torn page mixes old and new parts.
Extra: A full-page image in the log supplies a whole page to rebuild from.

---

Q: [Ch6 / Torn Pages] With `full_page_writes` on, a page is changed twice after a checkpoint. Which change logs the full-page image?
A: The first.
Extra: That image plus the later log records can rebuild the page until the next checkpoint starts the cycle again.

---

Q: [Ch6 / Checkpoints] Why doesn't completing a fuzzy checkpoint mean all earlier changes are on disk?
A: It records which pages may still be behind, without flushing all of them while stopping work.
Extra: Those pages' recLSNs can point well before the checkpoint.

---

Q: [Ch6 / Checkpoints] A checkpoint begins at LSN 900, the smallest recLSN is 700, and the oldest open transaction began logging at LSN 650. Once it completes, crash recovery needs the log from which LSN?
A: 650.
Extra: Take the minimum of all three; archiving or replication may require keeping even older log.

---

Q: [Ch6 / Checkpoints] A crash occurs while a checkpoint is only partly logged. Which checkpoint does recovery use?
A: The previous complete one.
Extra: An incomplete checkpoint cannot be trusted to hold both tables in full.

---

Q: [Ch6 / ARIES Analysis] What does the dirty page table track that the transaction table does not?
A: Which pages might be stale on disk, as opposed to which transactions are unfinished.
Extra: A committed transaction can leave the transaction table while its pages stay dirty.

---

Q: [Ch6 / ARIES Analysis] Page P is listed with recLSN 40, and analysis reads a change to P at LSN 75. Why does recLSN stay 40?
A: recLSN marks the earliest change that might be missing from disk.
Extra: Raising it to 75 could make redo skip the change at 40.

---

Q: [Ch6 / ARIES Analysis] Analysis reads END for transaction T. Why must T's pages stay in the dirty page table?
A: END says the transaction is finished, not that its pages reached disk.
Extra: Under no-force, committed changes may still need redo.

---

Q: [Ch6 / ARIES Analysis] The checkpoint lists T7 as open, and the later log contains nothing from T7. How is T7 classified?
A: As a loser.
Extra: Silence after the checkpoint is not completion; only the durable log can show a commit.

---

Q: [Ch6 / ARIES Redo] The checkpoint is at LSN 900, and analysis ends with recLSNs 950, 720 and 870. Where does redo start?
A: At LSN 720.
Extra: The smallest recLSN is the earliest change that might be missing, even if it predates the checkpoint.

---

Q: [Ch6 / ARIES Redo] A record at LSN 40 changes page P, whose recLSN is 60. Must redo read P to decide?
A: No, it skips the record without reading the page.
Extra: A record older than recLSN is already known to need no replay.

---

Q: [Ch6 / ARIES Redo] A record passes the dirty page table checks, and its LSN equals the page LSN. Apply or skip?
A: Skip.
Extra: A page LSN of L means all logged changes to that page through L are present.

---

Q: [Ch6 / ARIES Redo] Why does redo replay a loser's changes that are about to be undone?
A: It first recreates the state at the crash, which undo then reverses from a known starting point.
Extra: This is repeating history: redo treats winners and losers alike.

---

Q: [Ch6 / ARIES Undo] Updates at LSNs 30 and 50 belong to one loser. What is the undoNext of the CLR that reverses the update at 50?
A: 30, the prevLSN of the update at 50.
Extra: It points to the next work left, not back to the update just reversed.

---

Q: [Ch6 / ARIES Undo] A loser updated at LSNs 10, 30 and 50. Recovery durably logs CLR 60 for update 50, then crashes. Which update is undone next after restart?
A: The update at 30.
Extra: Undo starts at lastLSN 60 and follows the CLR's undoNext, so update 50 is not reversed again.

---

Q: [Ch6 / ARIES Undo] How do redo and undo differ in their treatment of a CLR?
A: Redo can replay it; undo never reverses it and only follows its undoNext.
Extra: This keeps repeated crashes from creating compensation for compensation.

---

Q: [Ch6 / ARIES Undo] Two losers have pending undo at LSNs 80 and 95. Which record is handled first?
A: LSN 95.
Extra: Always taking the largest pending LSN walks the log backward across all losers.

---

Q: [Ch6 / ARIES Undo] Why does undo reverse an individual change instead of restoring the whole old page?
A: Restoring the page could erase other transactions' changes made to it since.
Extra: Full-page images repair torn writes; they are not a way to roll back one transaction.

---

Q: [Ch6 / ARIES Recovery] A transaction has a durable commit record but no END at the crash. Winner or loser?
A: Winner.
Extra: The commit record decides the outcome; END only marks that the bookkeeping is finished.

---

Q: [Ch6 / PostgreSQL Recovery] Why does PostgreSQL crash recovery need no ARIES-style undo pass?
A: Old row versions are kept, and commit status lets readers ignore unfinished transactions' effects.
Extra: It redoes from WAL but does not reverse the losers' changes.

---

Q: [Ch6 / PostgreSQL Recovery] After a crash, a row version's `xmax` names a transaction that never committed. Does that `xmax` delete the row?
A: No.
Extra: `xmax` records an attempt to end the version, and it counts only according to that transaction's status.

---

Q: [Ch6 / PostgreSQL Recovery] What cost follows from making aborts cheap by leaving row versions in place?
A: Dead versions accumulate and VACUUM must clean them up.
Extra: The work of rollback is traded for later space reclamation.

---

Q: [Ch6 / Point-in-Time Restore] Why can't archived WAL alone restore a database to yesterday?
A: WAL records changes and needs a base backup to apply them to.
Extra: The archive must also be unbroken from the backup up to the target.

---

Q: [Ch6 / Point-in-Time Restore] A bad `DELETE` committed at 14:00. Why is a base backup that finished at 14:30 unusable for restoring to 13:59?
A: Recovery only moves forward from a backup, so the backup must finish before the target.
Extra: Use an earlier base backup and replay WAL, stopping before the bad commit.

---

Q: [Ch6 / Point-in-Time Restore] Replay applies a bad `DELETE`'s row changes but stops before its commit. Why do the rows reappear?
A: The deleting transaction is not committed in the restored database, so its delete marks do not count.
Extra: Valid transactions that committed after the stopping point are absent too.

---

Q: [Ch6 / Durability Boundary] Every commit was flushed correctly, then the only disk is destroyed. Why can't WAL recovery help?
A: The data and the log needed to repair it are both gone.
Extra: Crash durability is not media durability; that takes replicas or backups stored elsewhere.
