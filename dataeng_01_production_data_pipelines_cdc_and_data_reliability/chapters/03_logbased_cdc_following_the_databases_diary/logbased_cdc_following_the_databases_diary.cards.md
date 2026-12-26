---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / WAL] Why can a committed transaction survive a crash even if its table files were never updated on disk?
A: Its changes and commit record were already flushed to the WAL, so recovery can redo them.
Extra: The log reaches disk before the matching table-file changes, which makes it the basis of recovery.

---

Q: [Ch3 / WAL durability] With `synchronous_commit = off`, a client receives "success" and the server crashes immediately. What is at risk?
A: That recently acknowledged transaction can be lost.
Extra: Success no longer waits for the WAL flush; the risk is losing recent commits, not corrupting the database.

---

Q: [Ch3 / LSN] A consumer sees one LSN followed by a much larger one. Why is this not evidence of loss?
A: An LSN is a position in the log, not a consecutive event number.
Extra: Other records occupy log space between the changes you receive, so the gap alone proves nothing either way.

---

Q: [Ch3 / Commit order] T1 starts first, T2 starts second, and T2 commits first. Whose changes does logical decoding report first?
A: T2's.
Extra: Transactions are reported in commit order, not start order.

---

Q: [Ch3 / Polling vs log-based CDC] Why can log-based CDC remove a deleted row downstream when `updated_at` polling cannot?
A: The log records the delete itself; polling can only query rows that still exist.
Extra: Without a delete signal or a separate reconciliation, the copy keeps a ghost row.

---

Q: [Ch3 / Replay] You have a list of recent log entries and a table of unknown age. What must you establish before replaying?
A: The LSN up to which that table is correct.
Extra: Replay is valid only from a correct starting state through every later entry, in order.

---

Q: [Ch3 / Replay damage] One update is missed. Under what condition can the final row still end up correct?
A: A later change overwrites the affected columns or removes the row.
Extra: Intermediate states can still be wrong, and a column never written again stays silently stale.

---

Q: [Ch3 / Replay verification] Source and copy have equal row counts after a replay. What kind of missed change can this check easily hide?
A: A missed update.
Extra: It changes values without changing how many rows exist, so verify values as well as counts.

---

Q: [Ch3 / Logical decoding] One `UPDATE` statement modifies 500 rows in a published table. How many row changes should the consumer expect?
A: 500.
Extra: Logical decoding describes affected rows, not the SQL statement.

---

Q: [Ch3 / Logical decoding] The source runs `SET shipped_at = now()`. Why does the consumer not need to evaluate `now()` itself?
A: The decoded change carries the concrete value the source stored.
Extra: Consumers apply resulting row values; they do not re-execute source SQL.

---

Q: [Ch3 / Publication vs replica identity] Which setting determines the old values available for an updated or deleted row?
A: Replica identity.
Extra: A publication selects tables and statement kinds; replica identity selects what old values get logged.

---

Q: [Ch3 / Replica identity] Under the default identity, an update changes only `amount`, not the primary key. Can the consumer read the old amount from the event?
A: No.
Extra: By default, an update carries old key values only when the key changes.

---

Q: [Ch3 / Replica identity timing] You switch a table to `REPLICA IDENTITY FULL` today. Why can't yesterday's changes now be decoded with full old rows?
A: Old values are included according to the identity in force when each change was written.
Extra: A later setting cannot add information the log never recorded.

---

Q: [Ch3 / Missing replica identity] A table with no usable replica identity is in a publication that publishes deletes. What happens to a source `DELETE`?
A: The statement fails with an error.
Extra: A CDC configuration mistake can therefore break application writes, not only the pipeline.

---

Q: [Ch3 / Before image design] A consumer maintains totals per customer and receives a key-only delete. What does it need if the source identity stays unchanged?
A: Its own stored copy of the row's previous customer and amount.
Extra: The computation requires old values; they must come from the event or from consumer state.

---

Q: [Ch3 / Change event] Where does a consumer find the key of a deleted row in the change event?
A: In `before`.
Extra: `after` is `null` because a delete creates no new row version.

---

Q: [Ch3 / Not sent vs NULL] An update omits an unchanged large column value. What should the applier do with the target column?
A: Leave the existing value unchanged.
Extra: An omitted value means "not supplied"; writing `NULL` would destroy valid data.

---

Q: [Ch3 / `txid` vs source position] Why should a consumer use `txid` for grouping but not for ordering?
A: It identifies the transaction, but does not say when that transaction committed.
Extra: A transaction with an earlier ID can commit after one with a later ID.

---

Q: [Ch3 / Times] A change commits at 09:05 and reaches the consumer at 09:20; the business event happened at 09:00. How long after commit did it arrive?
A: 15 minutes.
Extra: Event, commit and arrival times answer different questions; using event time here would measure 20 minutes.

---

Q: [Ch3 / Replication slot] How can a stopped consumer take down an otherwise healthy source database?
A: Its slot keeps required WAL from being removed until the disk fills.
Extra: A configured retention limit can protect the disk by invalidating the slot instead.

---

Q: [Ch3 / Log retention] The whole server writes 2 GB of WAL per hour, and a slot's consumer is down for 12 hours. About how much extra log accumulates?
A: About 24 GB.
Extra: Use the server-wide log rate, not only the published tables' rate; this assumes no retention limit intervenes.

---

Q: [Ch3 / Slot limit] What is lost when a retention limit saves the disk by invalidating a slot?
A: The consumer's ability to resume from that slot.
Extra: Recovery needs a new starting state or another source of the missing changes, not just a restart.

---

Q: [Ch3 / Consumer health] A CDC process is running and receiving messages, but its confirmed position is frozen while the source keeps writing. Is it healthy?
A: No.
Extra: Process liveness does not show that data is being durably handled or that WAL can be released.

---

Q: [Ch3 / Slot recovery] Why can a source restart cause already processed changes to arrive again?
A: A crash can leave the saved slot position behind the latest confirmation.
Extra: A slot supports resumption, but the destination must tolerate repeats.

---

Q: [Ch3 / Acknowledgement] A reader acknowledges an LSN before committing the event, then crashes. Why is this worse than crashing after commit but before acknowledging?
A: The first can permanently lose the event; the second only causes a resend.
Extra: Acknowledgement permits the server to forget, so durable storage must come first.

---

Q: [Ch3 / Failed change] Change 101 fails to persist, but change 102 succeeds. Why must the reader not confirm through 102?
A: That confirmation also releases 101.
Extra: Confirmed progress is a position covering everything before it, not an individual message receipt.

---

Q: [Ch3 / Event ID] Why is a random UUID generated on receipt a poor deduplication key?
A: A redelivery of the same change gets a different ID.
Extra: Derive identity from stable source position, such as `(commit_lsn, seq)` within one source stream.

---

Q: [Ch3 / Raw events] Why store the original message before applying cleaning logic?
A: A bug or rule change can then be fixed by reprocessing the original data.
Extra: If only cleaned output survives, discarded meaning may be unrecoverable after the source releases its log.

---

Q: [Ch3 / Delivery vs effect] A change is delivered twice, but the destination state is the same as after one delivery. What guarantee has been achieved?
A: An effectively-once result.
Extra: It comes from at-least-once delivery plus an idempotent sink, not from exactly-once delivery.

---

Q: [Ch3 / Batching] Why can "commit every 1,000 change rows" expose a state that never existed at the source?
A: The batch boundary can split a source transaction.
Extra: Bound batches by whole transactions, identified by `commit_lsn`.

---

Q: [Ch3 / Ordering] Why is `(commit_lsn, seq)` safer than "latest timestamp wins"?
A: It follows source commit order and orders changes within a transaction.
Extra: Timestamps can tie or disagree with commit order.

---

Q: [Ch3 / Version guard] A target row is at position `(500, 2)` and an event at `(500, 1)` arrives. What should happen to the row?
A: Nothing; reject the older event.
Extra: Compare `commit_lsn` first, then `seq`; a row's position must never move backward.

---

Q: [Ch3 / Tombstones] Why is physically removing a row and forgetting its delete position unsafe during replay?
A: An older insert or update can recreate the deleted row.
Extra: A tombstone preserves the position against which older events are rejected.

---

Q: [Ch3 / Key change] A source update changes a primary key from 7 to 9. What must happen to target key 7 when key 9 is written?
A: Mark key 7 with a tombstone at the change's position, in the same target commit.
Extra: Upserting only key 9 leaves a ghost under the old key.

---

Q: [Ch3 / Cross-table atomicity] One source transaction moves money between rows stored in two target tables. Where should the target commit boundary be?
A: Around both target changes together.
Extra: Separate commits can expose missing or duplicated money even if the final state is correct.

---

Q: [Ch3 / Progress] Saved progress advances in one commit, then the process crashes before committing the corresponding data. What failure results on resume?
A: The unapplied changes are skipped.
Extra: Commit data and progress together so progress cannot get ahead.

---

Q: [Ch3 / Logic rebuild] Why can replaying old events through new transformation logic into the existing guarded table fail to repair rows?
A: Their positions are not newer, so the version guard rejects them.
Extra: Rebuild into a new table, then publish it atomically.

---

Q: [Ch3 / Intermediate states] An unguarded replay eventually reaches the correct values. Why can it still be unsafe for a live table?
A: Readers can see older or otherwise invalid states while it runs.
Extra: A correct final state does not prove correct behavior during replay.

---

Q: [Ch3 / External effects] A target transaction commits and the applier sends an email. Why does the atomic commit not prevent duplicate emails after a retry?
A: The email is outside the database transaction.
Extra: External effects need their own idempotency or delivery-tracking design.
