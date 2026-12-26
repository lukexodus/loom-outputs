## Chapter 4 Synthesis: CDC That Survives Crashes: Snapshots, Offsets and Recovery

The chapter comes down to one question: **after any crash, is every source change still represented, and does its effect count only once?**

Change data capture (CDC) copies changes from a **source** database to a destination, called the **sink**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Create replication slot: source retains its log"] --> B["Snapshot that matches the slot start"]
    B --> C["Stream changes from the handoff position"]
    C --> D["Partitioned log: order within each partition only"]
    D --> E["Consumer does the work at the sink"]
    E --> F["Save watermark or offset: contiguous completed prefix only"]
    F --> G["Acknowledge progress so retained data can be released"]

    E -->|"crash before saving"| H["Replay: repeats"]
    H --> I["Idempotent sink: keys, position guards, tombstones"]
    I --> E

    F -->|"saved too far"| J["Skipped changes: loss"]
    A -->|"slot lost or recreated"| K["Gap: replay cannot repair"]
    K --> L["Re-snapshot, sweep missing keys, publish atomically"]
    L --> C

    M["Crash drills: kill in every gap, compare content"] -.->|"tests"| E
    M -.->|"tests"| F
    N["Source heartbeat"] --> C
    E --> O["Staleness check: is the pipeline moving?"]
    P["Reconciliation: do source and sink match?"] -.->|"checks"| E
```

**How to read it:** the path down the middle is normal operation. A crash that causes *repeats* can be absorbed by the sink. A fault that causes *missing changes* needs detection and a new copy of the data.

### Side-by-Side Discrimination Table

| Confusable pair | Use or meaning of A | Use or meaning of B | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A: Overlap** vs **B: Gap** | A change is seen twice. Acceptable with a safe sink. | A change is seen zero times. Never acceptable. | Starting the stream after the snapshot's view gives stale, missing or ghost rows. |
| **A: Offset** vs **B: Event ID** | A *place* in one log partition. Use it to resume reading. | The identity of a *change*. Use it to recognize repeats. | A resent change gets a new offset and is applied again. |
| **A: Source position** vs **B: Log offset** | Where the source stream has reached. | Where a consumer is in one partition. | You resume from a number that means something else. |
| **A: Highest finished** vs **B: Contiguous completed prefix** | The furthest item that happens to be done. Unsafe to save. | Everything up to the first hole. Safe to save. | A crash skips the unfinished item. |
| **A: Work, then commit** vs **B: Commit, then work** | A crash causes repeats. | A crash causes loss. | "We commit offsets" is mistaken for "exactly once". |
| **A: Replay** vs **B: Re-snapshot** | The needed changes are still retained. | The changes are gone, or the history can't be trusted. | Restarting the stream hides the gap without repairing it. |
| **A: Tombstone** vs **B: Sweep** | Remembers a delete you *received*. | Finds deletes you *never received*. | Old events revive rows, or ghost rows stay forever. |
| **A: End-to-end lag** vs **B: Staleness** | How long one applied change took. | How old the newest applied change is now. | A stuck pipeline still displays its last low lag. |
| **A: Freshness** vs **B: Correctness** | Data is arriving recently. Test with heartbeats. | Sink content matches source content. Test with reconciliation. | A green dashboard sits over wrong data. |

### Interleaved Practice Set

Decide on your answer before opening each solution.

> [!question] 1. The impatient commit  
> A consumer processes records in parallel. In partition 0, offsets 10, 11, 13 and 14 are finished, but 12 is still running. In partition 1, offsets 40, 41 and 42 are all finished. The process crashes.
>
> What committed offset is safe for each partition? What happens after restart, and what must the sink do?

> [!check]- Answer & Why
>
> - **Partition 0: commit 12.** The committed offset is the *next record to read*, and 12 is the first hole.
> - **Partition 1: commit 43.** Each partition has its own bookmark.
>
> After restart, records 12, 13 and 14 are read again from partition 0. Records 13 and 14 were already applied, so the sink must be **idempotent**: applying them again must leave the same result.
>
> Committing 15 would skip record 12 for good. This answer assumes the commits above reached durable storage. If an older offset was saved, you get more repeats, but no loss.

> [!question] 2. The counts match  
> A team takes a snapshot that sees the database as of position 100. Their stream starts at position 130. At position 105, customer 7 is deleted. At 120, customer 3 is updated. At 125, customer 9 is inserted. The source and sink row counts match.
>
> 1. What is wrong in the sink?
> 2. They move the stream start to position 90. Their apply logic is `balance = balance + change`. Is it safe now?

> [!check]- Answer & Why  
> **1.** Changes after 100 and up to 130 were never delivered:
>
> - Customer 7 is a **ghost row**.
> - Customer 3 is **stale**.
> - Customer 9 is **missing**.
>
> One ghost and one missing row cancel out, so the counts match anyway.
>
> **2. No.** Starting at 90 satisfies $r \le s$ (stream start at or before snapshot position), so there is no gap. But changes between 90 and 100 are now seen twice. If the snapshot balance of 50 already includes a +20, adding it again gives 70.
>
> Deliver the **resulting value** (`balance = 50`) and apply it by key, in order. Position guards and tombstones can also reject old events. The cleanest handoff is a new slot with a matching exported snapshot, so that $r = s$.

> [!question] 3. A quiet night, or a dead pipeline?  
> A connector writes straight to the sink and saves watermark W with the data. A heartbeat is written at the source every 60 seconds, and normal lag is 5 seconds. The dashboard shows "last lag: 2 seconds", but staleness is 3 hours. The slot's status is `lost`.
>
> A colleague says: "Create a new slot and restart streaming." What do you do?

> [!check]- Answer & Why  
> **The pipeline is stuck.** Healthy staleness should stay below about $60 + 5 = 65$ seconds. The 2-second lag only describes the last change that arrived.
>
> **Don't just restart streaming.** The new slot can't deliver the lost changes. Once W advances past the gap, the gap check may pass while the data is still wrong.
>
> Instead:
>
> 1. Keep the old W unchanged.
> 2. Create a new slot with handoff position H and take a complete snapshot that matches it.
> 3. Check that the schema is still compatible, then load the snapshot.
> 4. **Sweep:** tombstone live, in-scope, older keys that the snapshot lacks.
> 5. Set W = H **inside the publish transaction**.
> 6. Stream from H, then check freshness and reconcile content.
>
> Watch disk space and slot status during the copy. Intermediate states from the gap can't be recovered.

> [!question] 4. One more partition  
> A topic grows from 2 to 3 partitions. The partition is chosen by `key hash mod partition count`. Account 8 has a key hash of 8. An update at source position 500 is still waiting in its old partition. A delete at source position 600 goes to its new partition and is applied first.
>
> What can go wrong, how does the sink prevent it, and what changes in monitoring?

> [!check]- Answer & Why  
> The key moves from partition 0 (`8 mod 2`) to partition 2 (`8 mod 3`). Order between partitions is **not guaranteed**, so the old update can arrive after the delete and bring the account back.
>
> The sink should keep a **tombstone** recording position 600. It then rejects position 500 because it is older. Compare *source* positions here, since offsets from different partitions can't be compared. If one transaction can change a key twice, compare (commit position, change number).
>
> Another protection is to drain the old partitions before writing with the new partition count.
>
> Monitoring must now check the heartbeat path through **partition 2** as well. Then run a crash drill during the change and compare content.

### Novel Transfer Challenge

> [!question] The apartment listings that went back in time  
> A rental site sends database changes through a log to two consumers:
>
> - a **search index**, which rejects any change older than the source position it has stored for that listing
> - an **alert service**, which emails users about price drops and skips event IDs it has already handled. Event IDs are built from source positions.
>
> After a bad migration, the database is restored from an older backup. New writes reuse position numbers that the pipeline has already seen.
>
> Soon, some price changes never appear in search. Some listings that no longer exist still do. The heartbeat inserts a new row each time, and the freshness dashboard is green.
>
> Explain each symptom and design the recovery.

> [!check]- Answer & Why  
> **Why it happens**
>
> - The restore created a **different database history**, so old and new positions can't be compared.
> - A real new price at position 8,100 is rejected if the index stored 8,700 for that listing.
> - Listings created after the backup no longer exist in the source, and no delete event was produced. They are ghosts.
> - A new heartbeat row has no stored position, so it passes. **Fresh does not mean correct.**
> - The alert service may skip a new event because its position-based ID matches an old one.
>
> **Recovery**
>
> 1. Treat it as a gap. Stop applying changes from the old stream.
> 2. Create a new slot and a matching complete snapshot with handoff position H.
> 3. Check the schema, since the restore may have undone a migration.
> 4. Build a **fresh index** with no old guards. Store its watermark with it, so that both go live together.
> 5. Stream from H through a new topic or another clear separation from old records.
> 6. Reconcile values and keys, then switch search to the new index atomically.
>
> **Alerts**
>
> - Don't treat snapshot rows as new price drops.
> - Tell downstream consumers which listings disappeared, because an index swap alone doesn't notify them.
> - Include a database history identifier in event IDs.
> - Expect a gap between sending an email and recording it. Use the email provider's duplicate protection if it has any. Otherwise, a repeat email remains possible.
> - Emails already sent can't be undone, so decide whether affected users need a correction.
>
> **Prove it:** rehearse this restore, kill the process between each pair of durable writes, restart, and compare content. Add reconciliation alongside the freshness check.

**One line to carry forward:** replay repairs repeatable work, a new snapshot repairs lost history, and only comparing content shows that the repair worked.
