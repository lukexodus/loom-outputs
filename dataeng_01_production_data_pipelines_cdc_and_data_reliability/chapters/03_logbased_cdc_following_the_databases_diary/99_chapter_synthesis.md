## Chapter 3 Synthesis: Log-Based CDC: Following the Database's Diary

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Source transaction changes rows"] --> B["Write-ahead log:<br/>change records and commit record"]
    RI["Replica identity:<br/>which old values get logged"] --> B
    B -->|"commit record flushed"| C["Transaction is durable"]
    C --> D["Logical decoding:<br/>row changes in commit order"]
    P["Publication:<br/>which tables and operations"] --> D
    D --> E["Change event:<br/>op, images, key, txid, position, time"]
    E --> F["Reader stores original event<br/>in an append-only raw table"]
    F --> G["Reader commits"]
    G --> H["Reader confirms position"]
    H --> S["Replication slot advances"]
    S --> R["Source may release old log"]
    G --> I["Apply whole transactions,<br/>moving each row only forward"]
    I --> J["Current table and progress<br/>saved in one commit"]
    H -. "no confirmation" .-> X["Log accumulates:<br/>disk fills or slot is invalidated"]
    G -. "crash before confirmation" .-> Y["Changes are sent again"]
    Y -. "position guard" .-> I
```

The chapter rests on two promises. The **source** promises to keep what you have not confirmed, within its disk space and configured limits. **You** promise to confirm only what you have safely stored.

### Side-by-Side Discrimination Table

| Confusable pair | First idea: what it is for | Second idea: what it is for | Failure if you mix them up |
| --- | --- | --- | --- |
| **Polling `updated_at`** vs **log-based CDC** | Polling finds rows that exist now and look recently changed | The log records inserts, updates and deletes | Deleted rows linger downstream as ghost rows |
| **Commit order** vs **start order, `txid` or timestamp** | Commit position decides which transaction's result comes later | `txid` groups changes; timestamps describe *when* | An older value overwrites a newer one |
| **Publication** vs **replica identity** | Chooses which tables and operations are sent | Chooses which old values are logged | Missing deletes, or missing old values |
| **Not sent** vs **`NULL`** | Not sent: the event gives you no new value, so keep what you have | `NULL`: the value really is empty | Good data is erased |
| **Received position** vs **confirmed position** | Received: the data has reached your program | Confirmed: you permit the source to forget it | Confirming too early loses data on a crash |
| **Replication slot** vs **apply progress** | The slot tracks what the reader has released at the source | Apply progress tracks what the target table contains | You expect the source to resend what only your raw table still has |
| **Raw change table** vs **current-state table** | Keeps what happened, for audit and rebuilding | Answers what is true now | Overwriting history removes your way to repair |
| **At-least-once** vs **effectively-once** | A change may arrive again | Repeats arrive but do not alter the result | Totals are counted twice |
| **Catch up** vs **rebuild** | Apply later changes to a table that is already correct | Make a new table when the logic or the old table is wrong | New changes pile onto bad data |
| **Tombstone** vs **removing all trace** | A tombstone records the deletion and its position | Physical removal forgets the position | A late repeat can bring a deleted row back |

### Interleaved Practice Set

Write down your answer before opening each check.

> [!question] 1. Three consumers, one redelivery  
> At the start, account 7 holds 100 and account 9 holds 10.
>
> 1. T1 (`txid` 900) begins and sets account 9 to 40, the first half of a transfer of 30.
> 2. T2 (`txid` 901) sets account 7 to 80 and commits at `0/500`.
> 3. T1 sets account 7 to 50 and commits at `0/620`.
>
> The stream delivers T2, then T1. The consumer crashes before confirming, so both arrive again. Each transaction is applied atomically.
>
> - **A** overwrites rows in arrival order.
> - **B** collects the transactions, sorts them by `txid`, then overwrites.
> - **C** overwrites only when the incoming `(commit_lsn, seq)` is greater than the row's stored position.
>
> What does each consumer end with, and does any of them show a wrong state along the way?

> [!check]- Answer & Why  
> The correct result is account 7 = **50** and account 9 = **40**, a total of 90.
>
> - **A** ends correctly, but the repeat of T2 briefly sets account 7 back to 80. Readers can see a total of 120 until T1 is applied again.
> - **B** applies T1 before T2 and ends with account 7 = **80** and account 9 = 40. The total is wrong, although both rows exist and no error appears.
> - **C** ends correctly and never goes backwards. Both repeats are at or below the stored positions, so they are skipped.
>
> `txid` 900 was assigned first, but T1 committed last. Use `txid` to group changes and the commit position to order transactions.

> [!question] 2. The reader that is "up"  
> A reader parses and cleans each event **before** storing it. One unexpected value makes parsing fail, and the reader restarts and fails on the same event for 18 hours. Its process monitor shows "running".
>
> The whole server writes 2 GB of log per hour. The disk had 50 GB free when the confirmed position stopped moving, and no log size limit is set on the slot.
>
> 1. Roughly how long remains before the disk fills?
> 2. A teammate says, "Confirm the newest position and the problem goes away." What happens?
> 3. What is the safer fix?

> [!check]- Answer & Why
>
> 1. Extra log is about $2 \times 18 = 36$ GB. That leaves 14 GB, or about **7 hours**, assuming the rate stays steady and nothing else uses the disk.
> 2. The disk pressure eases, but the source may now discard the failed change and everything after it up to that position. Those changes were never stored, so this can lose them permanently.
> 3. Change the reader to store the **original message** in the raw table, commit, and then confirm. Parse and clean in a later step. The slot can then advance safely while you fix the parsing bug.
>
> Monitor whether the confirmed position advances and how much log the slot holds. "Process running" tells you neither.

> [!question] 3. Revenue from partial events  
> A target keeps a copy of `orders` and computes revenue per customer. The source table uses the default replica identity, its primary key. It currently holds:
>
| id | customer | total | notes |
| --- | --- | --- | --- |
| 5 | C1 | 40 | (a very long text) |
| 6 | C1 | 30 | leave at door |
>
> Three events arrive in order:
>
> 1. Update: `after` = id 5, C1, total 70, `notes` **not sent**. No old values.
> 2. Update: `before` = id 6; `after` = id 60, C1, total 30, leave at door.
> 3. Delete: `before` = id 5; `after` = `null`.
>
> What is C1's revenue after each event, and what must happen to the rows?

> [!check]- Answer & Why  
> Revenue starts at 70.
>
> 1. Set order 5's total to 70 and **keep its notes**. Revenue is **100**. The old total of 40 comes from your stored copy, not from the event.
> 2. The key changed, so tombstone id 6 and write id 60 in the same commit. Revenue stays **100**. Keeping both rows would give 130.
> 3. Tombstone id 5 with the delete's position. Revenue is **30**. The customer and amount to remove also come from your stored copy.
>
> Setting replica identity to `FULL` would put old values into **future** log records. It would not add them to changes already written.

> [!question] 4. The tidy batch limit  
> An apply job runs these steps:
>
> 1. Read events where `commit_lsn > saved_position`, ordered by `(commit_lsn, seq)`, with `LIMIT 1000`.
> 2. Apply them and commit.
> 3. In a second commit, save the last `commit_lsn` as `saved_position`.
>
> The next source transaction has 2,500 changes. What goes wrong, and how would you fix it?

> [!check]- Answer & Why
>
> - **Partial transaction:** the first commit exposes 1,000 of the 2,500 changes. The target shows a state the source never committed.
> - **Silent loss:** the saved position is that transaction's `commit_lsn`. The next query asks for values *greater than* it, so the other 1,500 changes are skipped.
> - **Split progress:** a crash between the two commits repeats work. That is harmless only if applying is idempotent.
>
> **Fix:** choose batches by whole `commit_lsn` values, even if one transaction exceeds 1,000 changes. Apply the rows and save the position in **one target commit**.
>
> To repair the damage, replay from before the split transaction using the raw table. Position guards must allow the missing rows to be applied while skipping those already there. If you cannot trust the table, rebuild into a new one and publish it atomically.

### Novel Transfer Challenge

> [!question] The door that still opens  
> A source table, `access_grants(grant_id, badge_id, door_id)`, has `grant_id` as its primary key. A central reader stores CDC events in an append-only raw table. Each door controller applies those events to its own local database, saving data and progress together.
>
> Two things have happened:
>
> - A grant was deleted on Monday, but the badge still opens the door. There were no errors. The publication was configured to send only inserts and updates.
> - One controller was restored this morning from Friday's backup. A technician says, "The replication slot will resend everything since Friday."
>
> 1. Why does the badge still work?
> 2. Does adding deletes to the publication repair it?
> 3. Is the technician right about the restored controller?
> 4. What is your repair plan?

> [!check]- Answer & Why
>
> 1. **The delete was never sent.** The source removed the row and logged it, but the publication filtered out that operation. The controller kept a ghost grant.
> 2. **No.** It fixes capture from that change onward. It does not send the deletes already filtered out.
> 3. **No.** The slot belongs to the central reader and has advanced as the reader confirmed positions. The source need not keep or resend that log. However, the controller's saved progress rolled back with its data, so it can replay from the **raw table**, provided the events since Friday are still there. This restores what was captured, *including the ghost grants*.
> 4. Repair in this order:
>    - Block the revoked badge at the door **now**, without waiting for the pipeline.
>    - Add deletes to the publication.
>    - Take a source snapshot tied to an exact log position. In PostgreSQL, creating a new logical replication slot through the replication protocol can provide one.
>    - Load the snapshot into new tables, apply every later change in commit order, then switch each controller over atomically.
>    - Retire the old slot once the new one has taken over, so that it does not hold log.
>    - Compare grants by key and value between source and controllers, allowing for replication delay.
>
> Replaying the raw table alone cannot fix Monday's problem, because it never received the delete. **A history can only rebuild what it captured.** Opening a door is also an outside effect: correcting the table later cannot undo an entry that already happened.
