---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Folder vs Table] Every object `PUT` is atomic. Why can a reader still see half of a multi-file change?

A: Atomicity stops at one object. A change across $k$ keys lands in separate steps, exposing $k - 1$ in-between states.

Extra: If `LIST` defines the table, each completed `PUT` or `DELETE` changes it immediately.

---

Q: [Ch07 / Folder vs Table] A table is defined by its directory listing. A writer crashes after adding three of its five files. What do later readers see?

A: A partial change containing the three completed files.

Extra: No commit step separates "uploaded" from "part of the table".

---

Q: [Ch07 / Folder vs Table] Why is per-key compare-and-swap useless for publishing five data files directly into a listed folder, yet enough for a table format?

A: A table format funnels the whole change through one reference, so only one key has to be swapped.

Extra: Swapping five keys one by one still exposes intermediate states.

---

Q: [Ch07 / Iceberg Metadata] A failed job leaves a valid Parquet file in an Iceberg table's data folder. Why don't queries return its rows?

A: No manifest in the queried snapshot references it.

Extra: Table membership comes from metadata references, not from the file's location.

---

Q: [Ch07 / Iceberg Metadata] What lets a planner skip an entire manifest without opening it?

A: The partition summaries in the manifest list show that it cannot contain matching partitions.

Extra: Per-file statistics inside a manifest prune at the next level down, one data file at a time.

---

Q: [Ch07 / Iceberg Metadata] A file's bounds for `id` are 10 to 500. What can the planner conclude for `id = 200`?

A: Only that the file might contain it, so the file cannot be skipped.

Extra: Bounds can prove absence outside the range, never presence inside it.

---

Q: [Ch07 / Iceberg Metadata] Why can a new snapshot be created without copying the whole table?

A: It can reference unchanged immutable files that earlier snapshots also use.

Extra: Immutability makes sharing safe because no writer can alter those bytes in place.

---

Q: [Ch07 / Optimistic Concurrency] Writers A and B build on the same base, and A commits first. Why can't B's pointer swap silently erase A's commit?

A: B's swap expects the old base, so it fails once the pointer has moved.

Extra: B must check its change against A's version and rebuild on that new base.

---

Q: [Ch07 / Optimistic Concurrency] After losing a swap, when should a writer retry the commit and when should it recompute the operation?

A: Retry if the change is still valid on the current version. Abort and recompute if newer commits invalidate it.

Extra: A lost swap says the base is stale, not whether the work conflicts.

---

Q: [Ch07 / Optimistic Concurrency] A job overwrites a partition from data read earlier, while another writer appends to it. How can the overwrite "succeed" and still lose data?

A: If its conflict check does not look for newly added matching files, the rebuilt overwrite can remove the appended rows.

Extra: The isolation and validation settings must be as strict as the operation's intent.

---

Q: [Ch07 / Optimistic Concurrency] Two jobs each append a record of the same payment. Why does optimistic concurrency accept both?

A: Both appends are valid table changes. The commit protocol does not know they describe one business event.

Extra: Preventing this needs a business key or a load marker that is checked before writing.

---

Q: [Ch07 / Snapshot Reads] A writer commits midway through a long query. Why does the query's result stay consistent without a read lock?

A: The query is pinned to one snapshot made of immutable files.

Extra: This holds only while those files are kept. Expiry can break a long-running reader.

---

Q: [Ch07 / Row-Level Changes] A small update touches one row in each of 200 data files. Why is it expensive under copy-on-write?

A: All 200 affected files must be rewritten.

Extra: CoW cost follows the number and size of files touched more than the number of rows changed.

---

Q: [Ch07 / CoW vs MoR] Frequent small updates make CoW writes too slow. What cost do you take on by switching to MoR?

A: Readers must combine delete information with data files until maintenance cleans it up.

Extra: MoR defers work, so its value depends on write frequency, read load and compaction.

---

Q: [Ch07 / MERGE] A replayed source row has a NULL match key and the target already holds that record. Why can `MERGE` insert a duplicate?

A: `NULL = NULL` is not true under ordinary equality, so the row is treated as not matched.

Extra: Upserts need stable, non-NULL keys. An unstable key causes the same failure.

---

Q: [Ch07 / Deletion] A user's data must be physically erased. Why is a committed `DELETE` not enough?

A: It removes rows from the current view, while old data files can still hold the bytes.

Extra: Under MoR, rewrite the affected files first, then expire the snapshots that reference the old ones. Also check other retained copies.

---

Q: [Ch07 / Compaction] You compact many small files and storage goes up. Why?

A: The new files are added while older snapshots still reference the originals.

Extra: Space is reclaimed only once no kept snapshot uses the old files and they are deleted.

---

Q: [Ch07 / Compaction Boundary] How does lakehouse compaction differ from Kafka log compaction in its effect on records?

A: Lakehouse compaction keeps the same rows. Kafka log compaction discards older values for a key.

Extra: Table compaction is a physical rewrite, not deduplication.

---

Q: [Ch07 / Cleanup Boundary] How do the deletion candidates of orphan cleanup differ from those of snapshot expiry?

A: Orphan cleanup targets files no table metadata references. Expiry targets files referenced only by the snapshots being removed.

Extra: Run orphan cleanup as a dry run first, with an age longer than any write can take.

---

Q: [Ch07 / Expiry] You must reproduce the table as it stood 5 days ago. Why can a cutoff of exactly "now minus 5 days" remove that state?

A: The snapshot current at that instant was committed earlier, so it falls before the cutoff.

Extra: Set the cutoff no later than that snapshot's commit time, or protect the snapshot with a tag.

---

Q: [Ch07 / Rollback] You roll back a bad streaming commit. Why might the affected input records still be missing afterward?

A: Rollback changes the table's current snapshot but does not necessarily rewind the stream's offsets.

Extra: Also check for later good commits that the rollback removed from the current view.

---

Q: [Ch07 / Schema Evolution] A column is dropped and then re-added under the same name. Why don't its old values reappear?

A: The re-added column gets a new column ID.

Extra: Columns are matched by identity, so a shared name does not connect them to the old data.

---

Q: [Ch07 / Partition Evolution] A table changes from monthly to daily partitioning. Why does a one-day query on old data still prune only by month?

A: Old files keep the monthly partition spec. Only new writes use the daily one.

Extra: Rewriting the old data can regroup it. File statistics may still prune some old files.

---

Q: [Ch07 / Partition Evolution] A job dynamically overwrites partitions and outputs one hour of data. What new risk appears if the table changes from hourly to daily partitioning?

A: The job can replace the whole day with only that hour's rows.

Extra: Overwrite scope follows the partition spec, so audit these jobs before changing it.

---

Q: [Ch07 / Streaming Commits] The reply to a table commit is lost. Why should the writer inspect the table before appending again?

A: The commit may already have succeeded, so a blind retry could append the batch twice.

Extra: A lost reply means the outcome is unknown, not that the commit failed.

---

Q: [Ch07 / Exactly-Once Loading] Why must the progress marker be committed in the same snapshot as the batch's data?

A: It leaves no crash window where one exists without the other.

Extra: Marker first risks skipping unloaded data. Data first risks loading it again.

---

Q: [Ch07 / Exactly-Once Boundary] Kafka holds the same business event at two different offsets. Why does a batch marker load both?

A: The marker recognizes replayed batches, not duplicate events within the input.

Extra: Event-level deduplication needs a business key.

---

Q: [Ch07 / Replay Stability] Batch 7 committed, but its retry reads a wider offset range under the same batch ID. What goes wrong if the marker causes a skip?

A: The extra records are never loaded if the stream then advances past them.

Extra: A batch ID is a safe retry key only if it always names the same input range.

---

Q: [Ch07 / Writer Identity] Why is it unsafe for two live streaming jobs to share one writer identity for progress markers?

A: One job can mistake the other's progress for its own and skip data it never loaded.

Extra: They can also race between check and commit. Use one live writer per marker identity.

---

Q: [Ch07 / Freshness Budget] Data must be visible within 5 minutes, and processing plus commit takes up to 1 minute. What is the longest safe trigger interval $T$, ignoring other delays?

A: 4 minutes.

Extra: A record can wait almost $T$ and then needs the processing time, so $T + 1 \le 5$ with no backlog.

---

Q: [Ch07 / Freshness vs File Size] Why does shortening the trigger interval to improve freshness increase table maintenance?

A: It creates more commits with smaller files.

Extra: Compaction can enlarge the files later, but frequent commits can also raise contention.

---

Q: [Ch07 / Backlog] Micro-batches start arriving faster than they can be committed. Why does freshness keep getting worse instead of settling at a fixed delay?

A: Unprocessed work accumulates, so each new record waits behind a longer queue.

Extra: A longer $T$ helps if fixed commit overhead dominates. Otherwise throughput must rise or input must fall.
