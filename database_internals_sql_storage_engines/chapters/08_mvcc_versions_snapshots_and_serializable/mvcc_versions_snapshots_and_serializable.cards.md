---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch08]
status: draft
---

[Ch8 MVCC / Row Versions]  
Q: Why does a PostgreSQL `UPDATE` leave the old row in the heap instead of overwriting it?
A: It stamps the old version's `xmax` and writes a new version, so concurrent snapshots can still read the old one.
Extra: Overwriting in place would break any reader whose snapshot predates the update.

---

[Ch8 MVCC / Row Versions]  
Q: What do `xmin` and `xmax` each answer about a row version?
A: `xmin` names the transaction that created this copy. `xmax` names the transaction that put a delete, replace or lock mark on it.
Extra: Neither stamp states an outcome; commit or abort status lives elsewhere.

---

[Ch8 MVCC / Row Versions]  
Q: A row shows `xmax != 0`. Why can't you conclude it was deleted?
A: The marking transaction may have aborted, or it may have only locked the row (e.g. `FOR UPDATE`).
Extra: A stamp alone never tells you the outcome.

---

[Ch8 MVCC / Row Versions]  
Q: A row shows `xmax = 0`. Why isn't that proof the row is good?
A: Its creator (`xmin`) may have aborted, so the version never became real.
Extra: Both stamps must be judged against commit status.

---

[Ch8 MVCC / Row Versions]  
Q: What does `ROLLBACK` physically do to the row versions the transaction wrote?
A: Nothing is erased; the transaction is recorded as aborted, and its versions are ignored by visibility checks and cleaned up later.
Extra: Rollback is cheap because it is a status change, not a data change.

---

[Ch8 MVCC / Row Versions]  
Q: Contrast how `DELETE`, `UPDATE` and `SELECT ... FOR UPDATE` use `xmax`.
A: `DELETE` stamps `xmax` only. `UPDATE` stamps `xmax` and adds a new linked version. `FOR UPDATE` stamps `xmax` as a lock-only mark.
Extra: Same field, three meanings, so you need the flags and commit status to tell them apart.

---

[Ch8 MVCC / Row Versions]  
Q: Why is `ctid` a poor identifier for "my row" across an update?
A: `ctid` is the physical location of one version, and an update creates a new version at a new location.
Extra: Use a primary key for row identity; `ctid` only chains versions.

---

[Ch8 MVCC / Row Versions]  
Q: You follow an update chain to its last link and treat that version as current. What could be wrong?
A: The last link may come from an aborted update, so the live version could be an earlier one.
Extra: Chain position never replaces a commit-status check.

---

[Ch8 MVCC / Snapshots]  
Q: What does a snapshot actually store?
A: Two boundaries (`xmin`, `xmax`) and a list of in-progress transaction ids, not any data.
Extra: This is why taking a snapshot is cheap compared with copying the database.

---

[Ch8 MVCC / Snapshots]  
Q: In what order does the visibility test check a transaction id, and why does order matter?
A: Own xid first, then the snapshot, then commit status.
Extra: Commit status is only meaningful for ids the snapshot already counts as finished before it was taken.

---

[Ch8 MVCC / Snapshots]  
Q: A writer committed after your snapshot was taken. Why can your query still not see its change?
A: The writer was unfinished when the snapshot was taken, and the snapshot never changes, so its commit doesn't count for you.
Extra: Visibility depends on "finished before my snapshot", not "committed now".

---

[Ch8 MVCC / Snapshots]  
Q: Why is "a lower xid is always visible" false?
A: A lower xid may have been unfinished in the snapshot's list, or may have aborted.
Extra: xid order reflects start order, not commit order.

---

[Ch8 MVCC / Snapshots]  
Q: For a transaction id `x`, which side of the boundary does `x = snap.xmax` fall on?
A: It is excluded: ids with `x >= snap.xmax` started too late to be seen.
Extra: `snap.xmax` is "first not-yet-assigned id", so it is an exclusive upper bound.

---

[Ch8 MVCC / Snapshots]  
Q: Contrast `v.xmin` with `snap.xmin`.
A: `v.xmin` names the creator of a row version. `snap.xmin` is a boundary below which every id is already finished.
Extra: They share a field name but live on different objects with different jobs.

---

[Ch8 MVCC / Snapshots]  
Q: Summarize the visibility rule for a row version in terms of creator and deleter.
A: The creator must count as visible, and the deleter must not.
Extra: A version is invisible if its creator is invisible, or if its deleter is visible.

---

[Ch8 MVCC / Snapshots]  
Q: You can see a row whose `xmax` is nonzero. Name three explanations.
A: The deleter is unfinished for your snapshot, the deleter aborted, or `xmax` is only a lock.
Extra: Each leaves the version visible because the deleter doesn't count for you.

---

[Ch8 MVCC / Isolation Levels]  
Q: Contrast when Read Committed and Repeatable Read take snapshots.
A: Read Committed takes one per statement. Repeatable Read takes one per transaction, at its first statement after `BEGIN`.
Extra: A new snapshot is what makes newly committed changes visible.

---

[Ch8 MVCC / Isolation Levels]  
Q: Two Read Committed transactions update the same row and the first commits. What does the second do?
A: It waits for the first to finish, then rechecks the newest version of the row and proceeds if it still qualifies.
Extra: Rechecking against the newest version is what a fresh per-statement snapshot allows.

---

[Ch8 MVCC / Isolation Levels]  
Q: Same scenario under Repeatable Read: the first writer commits. What happens to the second?
A: It fails with a serialization error (SQLSTATE 40001).
Extra: Its snapshot can't see the committed change, and writing over an invisible version would be a lost update.

---

[Ch8 MVCC / Isolation Levels]  
Q: A Repeatable Read transaction waits on another writer, and that writer rolls back. What happens?
A: The waiting transaction proceeds, because there is no committed change outside its snapshot.
Extra: The error is triggered by a committed conflicting change, not by waiting.

---

[Ch8 MVCC / Isolation Levels]  
Q: A Repeatable Read write meets a change that committed after its snapshot but before it began waiting. Does it wait first?
A: No. It errors immediately, since there is nothing left to wait for.
Extra: Waiting only happens while the other writer is still running.

---

[Ch8 MVCC / Isolation Levels]  
Q: Transfer: a report in Read Committed runs two `SELECT`s and the totals disagree. What explains it, and what changes would fix it?
A: Each statement got its own snapshot, so a commit landed between them. Run the report in one Repeatable Read transaction.
Extra: One snapshot per transaction gives both statements the same view.

---

[Ch8 MVCC / Write Skew]  
Q: What does snapshot isolation guarantee, and what does it not?
A: It guarantees stable reads and no concurrent committed writes to the same row. It doesn't guarantee serializable results.
Extra: Its conflict check is per row, so conflicts across different rows go unnoticed.

---

[Ch8 MVCC / Write Skew]  
Q: Two transactions each read both rows, then each updates a different row, and both commit. Why is no error raised?
A: They wrote different rows, so the same-row conflict check never fires, even though each missed the other's change.
Extra: This is write skew: each decision was valid for its snapshot but not for the combined result.

---

[Ch8 MVCC / Write Skew]  
Q: What does $T_i \xrightarrow{rw} T_j$ mean?
A: $T_i$ read data that $T_j$ changed without $T_i$ seeing the change, so $T_i$ must be ordered before $T_j$.
Extra: A cycle of such edges means no serial order exists.

---

[Ch8 MVCC / Write Skew]  
Q: Why can't row locks stop a phantom-style write skew, such as booking a slot after checking "no booking exists"?
A: The read was a predicate, and the conflicting row doesn't exist yet, so there is nothing to lock.
Extra: Detecting it requires tracking what ranges were read, not just which rows.

---

[Ch8 MVCC / Write Skew]  
Q: Refute: "PostgreSQL Repeatable Read prevents write skew because the snapshot is consistent."
A: A consistent snapshot freezes what you see, not what others can change, so write skew can still commit.
Extra: Consistent view and serializable outcome are different properties.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: What is an SIRead predicate lock, and how does it differ from a normal lock?
A: It is a non-blocking note of where a transaction read, used only to detect rw dependencies.
Extra: Nobody waits on it, so Serializable aborts afterwards rather than blocking.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: What is the "dangerous structure" SSI looks for?
A: `T1 →rw T2 →rw T3` among overlapping transactions, where T3 commits first (T1 may equal T3).
Extra: Two consecutive rw edges are a necessary pattern for a cycle, so aborting one of them guarantees safety.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: Why does SSI sometimes abort transactions that would actually have been serializable?
A: It checks for a conservative pattern and tracks reads at coarse granularity, so false positives occur.
Extra: Coarser read notes (page or relation instead of tuple) mean more false positives.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: How should application code treat SQLSTATE 40001 under `SERIALIZABLE`?
A: As the signal to rerun the whole transaction, not as a bug.
Extra: The retry takes a new snapshot, so it may read different data and make a different decision.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: Contrast SSI with strict two-phase locking.
A: Strict 2PL blocks readers and writers up front. SSI lets them proceed and aborts a transaction afterwards if a dangerous structure appears.
Extra: SSI trades blocking for retries.

---

[Ch8 MVCC / Serializable Snapshot Isolation]  
Q: Transfer: you set only your booking transaction to `SERIALIZABLE`, while a batch job uses Read Committed. Are you protected from write skew?
A: No. All participating transactions must be Serializable, or the unseen side's reads and writes aren't tracked.
Extra: SSI can only detect dependencies among transactions it watches.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: When can a dead tuple be removed?
A: When its creator aborted, or its deleter committed and `xmax` is below the removal horizon $H$.
Extra: Below $H$ means no existing or future snapshot could still need the version.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: What is the removal horizon $H$ and what holds it back?
A: It is the oldest snapshot low mark or running transaction id. A long-running snapshot or old writing transaction stops it advancing.
Extra: Once $H$ is stuck, vacuum cannot reclaim anything newer than it.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: Causal chain: why does one forgotten long transaction make tables and indexes grow?
A: $H$ stops advancing, dead tuples can't be removed, space isn't reused, and files grow.
Extra: Growth then costs more pages per scan, so queries slow down as well.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: Is every idle open transaction a bloat culprit?
A: No. An idle Read Committed transaction that has only read holds no snapshot between statements and doesn't hold $H$ back.
Extra: Repeatable Read or Serializable transactions, and old writers, do hold it.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: Contrast plain `VACUUM` with `VACUUM FULL`.
A: Plain `VACUUM` mainly frees space for reuse and can trim empty pages at the file's end. `VACUUM FULL` rewrites the table under an exclusive lock.
Extra: Neither can discard versions that $H$ still protects.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: You end the old transaction that held $H$ back. Does the bloated file shrink?
A: Not by itself; the cause stops, but vacuum only makes space reusable and the file stays large.
Extra: Shrinking needs a rewrite or trimmed trailing pages.

---

[Ch8 MVCC / Vacuum and Bloat]  
Q: The session list shows no old transactions, yet bloat persists. What else can hold $H$ back?
A: Some replication features and prepared (two-step commit) transactions.
Extra: An empty session list doesn't rule out every cause.

---

[Ch8 MVCC / HOT Updates]  
Q: What two conditions make an update HOT?
A: No indexed column changes, and the new version fits on the same page.
Extra: Then no new entry is needed in non-summarizing indexes, so there are fewer index writes.

---

[Ch8 MVCC / HOT Updates]  
Q: You update an unindexed column but the update isn't HOT. Why?
A: The page may be full, so the new version lands elsewhere and needs index entries.
Extra: "Unindexed column" is necessary, not sufficient.

---

[Ch8 MVCC / HOT Updates]  
Q: Which columns count as "indexed" when judging HOT eligibility?
A: Plain indexed columns, `INCLUDE` columns, columns used in expression indexes, and columns used in partial-index predicates.
Extra: Changing any of them requires index maintenance, so the update can't be HOT.

---

[Ch8 MVCC / Visibility Map]  
Q: What does the visibility map store per heap page?
A: Two bits: all-visible and all-frozen.
Extra: They let vacuum and index-only scans skip pages.

---

[Ch8 MVCC / Visibility Map]  
Q: Why does a HOT update still hurt index-only scans on that page?
A: Any change to a page clears its all-visible bit, so scans must visit the heap until vacuum sets it again.
Extra: HOT saves index writes, not the visibility bit.

---

[Ch8 MVCC / Visibility Map]  
Q: A plan shows "Index Only Scan". Does that mean zero table reads?
A: No. Check `Heap Fetches`, which counts pages visited because they weren't all-visible.
Extra: Vacuum setting the bit again brings `Heap Fetches` down.

---

[Ch8 MVCC / Freezing]  
Q: What does freezing a row version do, and why is it needed?
A: It marks an old version as visible without comparing XIDs, because XIDs are finite and wrap around.
Extra: Without freezing, XIDs age toward half the circle and old rows would seem to be in the future.

---

[Ch8 MVCC / Freezing]  
Q: What happens if freezing falls too far behind?
A: XIDs approach the wraparound limit and PostgreSQL eventually refuses new writes.
Extra: Refusing writes protects against rows suddenly turning invisible.

---

[Ch8 MVCC / Freezing]  
Q: Transfer: dead tuples, stale visibility-map bits and unfrozen rows all pile up. What common root cause should you check first?
A: An old snapshot or old transaction holding back the horizon, which blocks cleanup, map bits and freezing alike.
Extra: Fixing the oldest holder often fixes all three symptoms.
