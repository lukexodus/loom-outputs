---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Commit order] A consumer polls offsets 100–199 with commit-first ordering. It durably writes 100–149, then crashes. What happens to 150–199?

A: They are skipped. The committed next offset is already 200.

Extra: Commit-first is at-most-once because saved progress can run ahead of completed work.

---

Q: [Ch05 / Commit order] A consumer polls offsets 100–199 with process-first ordering and an append-only sink. It durably writes 100–149, then crashes before committing. What does the sink contain after a successful restart?

A: Offsets 100–199, with 100–149 appearing twice.

Extra: The restart resumes at 100 because progress never advanced, and appending does not recognize repeats.

---

Q: [Ch05 / Commit interval] Why does committing less often enlarge the damage a crash can cause?

A: More records sit between completed work and saved progress, so more can be repeated (process-first) or lost (commit-first).

Extra: Commit frequency changes the size of the exposed window, while commit order decides whether it causes loss or repeats.

---

Q: [Ch05 / Auto-commit] A consumer with auto-commit hands records to a worker thread and keeps polling. Why can a worker crash lose records?

A: Their offsets can be committed before the worker finishes them.

Extra: Auto-commit follows the client library's progress rules and has no knowledge of your business success.

---

Q: [Ch05 / Idempotent writes] Under redelivery, why is "set order status to PAID" safer than "add 1 to the paid count"?

A: Setting the same value again leaves the same state, but incrementing changes it each time.

Extra: Replaying an older assignment after a newer one can still regress state, so ordering or version checks may matter.

---

Q: [Ch05 / Loss boundary] Why can't process-before-commit recover a record that expired before the consumer read it?

A: There is no retained input left to redeliver.

Extra: At-least-once depends on the input being durable and still available until processing succeeds.

---

Q: [Ch05 / Durable producing] With replication factor 3, `acks=all`, and `min.insync.replicas=1`, why can an acknowledged write exist on only one broker?

A: The ISR may have shrunk to just the leader, which then satisfies `acks=all`.

Extra: "All" means all current ISR members, not all assigned replicas.

---

Q: [Ch05 / Durable producing] With `acks=all`, replication factor 3, and `min.insync.replicas=2`, what happens to a write when only the leader remains in the ISR?

A: It is refused.

Extra: The partition gives up write availability rather than accept a write with too few in-sync copies.

---

Q: [Ch05 / Idempotent producer] An append succeeds but its acknowledgement is lost. Why doesn't the idempotent producer's internal retry append it again?

A: The retry keeps the same sequence identity, so the broker recognizes it and skips the append.

Extra: The identity is producer ID, partition, and sequence number.

---

Q: [Ch05 / Idempotent producer] After a delivery timeout, application code calls `send` again with the same payload. Why can this create a duplicate despite idempotence being enabled?

A: The new call gets a new sequence number, so the broker treats it as a new record.

Extra: Producer idempotence covers the library's internal retries, not matching business content.

---

Q: [Ch05 / Effectively-once sink] A consumer adds payment amounts to a Postgres total. Why must the total and the record of applied input commit in one transaction?

A: Otherwise a crash between them can leave money counted but unrecorded, or recorded but uncounted.

Extra: The first case causes double counting on replay, and the second can cause omission.

---

Q: [Ch05 / Effectively-once sink] A sink saves its input offset in Postgres with each result. On restart, why should it seek from that offset instead of the Kafka group offset?

A: The Postgres offset describes exactly what the committed results include.

Extra: A later Kafka commit is a separate step and can lag behind the database.

---

Q: [Ch05 / Deduplication boundary] When is a saved offset insufficient, requiring a processed-ID table?

A: When the same logical event can appear at more than one offset.

Extra: Offsets identify log positions, while a stable event ID identifies the business event across repeats.

---

Q: [Ch05 / External effects] A handler sends an email inside a database transaction, then rolls back. Why can redelivery send a second email?

A: `ROLLBACK` removes the database changes but cannot unsend the first email.

Extra: External actions need their own repeat protection, such as an idempotency key that the receiving service honors.

---

Q: [Ch05 / Kafka transactions] Why can consume-transform-produce commit output records and input progress atomically in Kafka?

A: Consumed offsets are also Kafka writes, so they can join the output transaction.

Extra: This guarantee covers Kafka writes and offsets, not Postgres updates or emails.

---

Q: [Ch05 / Transaction abort] A process aborts a Kafka transaction but keeps polling without restarting or calling `seek`. How can the input batch be lost?

A: Its reader position has already passed the batch, and a later successful transaction can commit beyond it.

Extra: Abort leaves the committed offset unchanged but does not rewind the consumer's position.

---

Q: [Ch05 / Read isolation] Why can a `read_committed` consumer be blocked from a non-transactional record in the same partition?

A: The record follows an earlier transaction that is still open.

Extra: Reading stops at the first open transaction until it commits or aborts, including through timeout.

---

Q: [Ch05 / Client defaults] After moving from the Java consumer to a `librdkafka`-based consumer using defaults, why might aborted records disappear from view?

A: The default changes from `read_uncommitted` to `read_committed`.

Extra: Aborted records remain in the log, and isolation level controls whether the consumer receives them.

---

Q: [Ch05 / Dual writes] Why does publishing before the database commit fail to solve the dual-write problem?

A: The publish can succeed while the database commit fails, announcing a change that never happened.

Extra: Reversing the order exchanges this false event for the risk of a lost event.

---

Q: [Ch05 / Transactional outbox] A service crashes just after committing an order but before publishing. Why can an outbox still recover the event?

A: The event row committed with the order, so the relay can find it after restart.

Extra: The publish intent is durable data rather than something held only in process memory.

---

Q: [Ch05 / Relay semantics] An outbox relay publishes an event, then crashes before saving its progress. What must the consumer use to avoid a second effect?

A: Deduplication by stable event ID, or an equivalently idempotent write.

Extra: A restarted relay cannot tell from unsaved progress that the publish already succeeded.

---

Q: [Ch05 / Outbox polling] Why can polling for IDs greater than the last seen ID permanently skip an outbox row?

A: ID 8 can commit and be read before ID 7 commits, moving the cursor past 7.

Extra: ID assignment order need not match commit order, so filter for unpublished rows instead.

---

Q: [Ch05 / Outbox cleanup] With log-based CDC, why can an outbox row be deleted in the same transaction that inserts it?

A: The committed insert remains recorded in the WAL for CDC to read.

Extra: This does not work for a table-polling relay, and CDC must still retain the needed WAL.

---

Q: [Ch05 / Relay ordering] Why can parallel outbox relays publish two updates for one key out of order, even when both target the same Kafka partition?

A: A relay holding the newer update can publish before the relay holding the older one.

Extra: Kafka preserves append order within a partition, not the source's intended order.

---

Q: [Ch05 / Downstream freshness] A CDC pipeline loses no events. Why can a search index still show an old value immediately after the database commit?

A: The index is updated asynchronously and may not have applied the change yet.

Extra: Reliable eventual delivery does not provide immediate read-after-write consistency downstream.

---

Q: [Ch05 / Backlog drain] A backlog holds 1,800,000 records, arrivals are 2,000/s, and consumption capacity is 5,000/s. How long does it take to drain?

A: 600 seconds, or 10 minutes.

Extra: Drain time is $L/(C-A)$ because new arrivals use part of the capacity, assuming both rates stay constant.

---

Q: [Ch05 / Lag versus age] After a burst, why can record-count lag fall while the age of the oldest unread record rises?

A: The consumer outpaces current arrivals but advances through the dense burst backlog more slowly than that backlog originally arrived.

Extra: Monitor age against retention, because a shrinking record count alone does not establish safety.

---

Q: [Ch05 / Overload response] A full bounded buffer receives payment events that must not be discarded. Should the stage apply backpressure or load shedding?

A: Backpressure.

Extra: Waiting preserves records only while the upstream source can safely hold or slow them.

---

Q: [Ch05 / Kafka backpressure] Why doesn't a slowing Kafka consumer automatically slow its producers?

A: The log decouples them, so producers can keep appending while consumer lag grows.

Extra: Any consumer-to-producer throttling must be designed, although producers can block for their own broker-side or buffer limits.

---

Q: [Ch05 / Buffer sizing] Why can't a larger buffer fix a sustained arrival rate above processing capacity?

A: The backlog still grows at $A-C$, so the buffer only fills later.

Extra: A larger buffer can absorb a finite burst, but sustained overload needs more capacity or less input.
