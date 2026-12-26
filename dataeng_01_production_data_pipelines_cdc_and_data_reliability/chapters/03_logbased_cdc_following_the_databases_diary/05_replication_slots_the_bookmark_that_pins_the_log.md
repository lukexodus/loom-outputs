## Replication Slots: The Bookmark That Pins the Log

### Advance Organizer

In *Incident: The Poller That Stalled Checkout*, a program that copied data out of a shop database got in the way of the shop itself. Log-based change data capture (CDC) removes those repeated table queries, because it reads the database's **write-ahead log** (WAL) instead.

CDC still leaves the source database exposed in one way. This unit answers two production questions:

1. What happens to the **source** when the program reading its changes stops?
2. When that program comes back, **which changes can it receive again**?

Two refreshers:

- **The log** (*The Write-Ahead Log in One Sitting*): the database records each change in the log before updating its table files. From time to time it runs a **checkpoint**, which brings the table files up to date. Old log that nothing else needs can then be removed or reused.
- **Logical decoding** (the previous logical decoding unit): the server turns log records back into row changes such as inserts, updates and deletes.

The examples use PostgreSQL. You will learn three ideas: the **replication slot**, its **confirmed position**, and **log retention pressure**.

> [!question] Entry Prediction  
> A pipeline uses a PostgreSQL replication slot to copy changes from a shop's `payments` table. The copying program crashes on Friday evening. Nobody notices until Monday.
>
> 1. What is the effect on the shop database? (a) None, since the program only reads. (b) Queries slow down because tables stay locked. (c) Disk use keeps rising.
> 2. After the program restarts, can it receive a change that it already received before?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **(c).** The server keeps the log that the program has not yet released, so that it can still send those changes later. Reading the log takes no lock that holds the tables hostage, but keeping the log takes disk.
> 2. **Yes.** The server resumes from what the program has *confirmed*, not from what the program happened to see.

---

### Intuition to Formalism

#### Step 1: the concrete picture

Picture a small archive room with one logbook. Clerks write every event on a new page. Normally, old pages are shredded once the archive has filed their contents.

One outside reader copies events from the logbook. The reader leaves a bookmark, and the rule is that **no page after the bookmark may be shredded**. Then the reader stops coming. The clerks keep writing, and the pages pile up toward the ceiling.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![An archive room where a clamped bookmark in a logbook, left by an absent reader, keeps later pages from being shredded, and stacks of pages rise toward the ceiling while a clerk keeps writing.](Attachments/ch03_it05_v1.jpg)
*The writers never pause, so an unmoved bookmark turns elapsed time into stacked pages.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

| In the archive room | In the database |
| --- | --- |
| Logbook | Write-ahead log |
| Bookmark | Replication slot |
| Page under the bookmark | Confirmed position |
| Absent reader | Stopped CDC consumer |
| Ceiling | Disk space available for the log |

**Where the analogy breaks:** a slot is a small record inside the server, not a physical clamp. The server may also need some pages *older* than the bookmark, as explained below. And a full disk does more than stop the pile: it can take the whole database offline.

#### Step 2: name the parts

A **replication slot** is a named record on the source server that tracks how far one change consumer has got. It outlives the consumer's connection. It has no knowledge of the consumer's condition, and it holds on to what it needs even when nobody is connected. [postgresql](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)

The **confirmed position** is the log sequence number (LSN) up to which the consumer has told the server it has received the data. PostgreSQL shows it as `confirmed_flush_lsn`. Confirming releases the server from its duty: transactions committed before that point are no longer available from the slot. [postgresql](https://www.postgresql.org/docs/19/view-pg-replication-slots.html)

Receiving a change and confirming it are two separate acts.

#### Step 3: watch the positions

The positions here are simplified to small whole numbers, with one change per transaction.

| Moment | Newest log position | Confirmed position | Changes not yet released |
| --- | --- | --- | --- |
| Consumer is up to date | 1030 | 1030 | none |
| Receives 1040, 1050, 1060 and confirms only 1040 | 1060 | 1040 | 1050, 1060 |
| Consumer crashes, shop keeps writing | 5000 | **1040** | everything after 1040 |
| Next day | 90000 | **1040** | everything after 1040 |

The newest position moves because applications keep writing. The confirmed position moves only when a consumer confirms.

When the consumer reconnects, the server can carry on from the confirmed position:

```mermaid
sequenceDiagram
    participant S as Source server and slot
    participant C as CDC consumer
    S->>C: Changes 1040, 1050, 1060
    C->>S: Confirm 1040
    Note over S: Confirmed position is 1040
    Note over C: Consumer crashes
    C->>S: Reconnect
    S->>C: Changes 1050 and 1060 again
```

#### Step 4: the abstract rules

> **Retention rule.** While a slot is usable, the server keeps all log from the oldest point that slot still needs up to the present.
>
> **Resend rule.** After a reconnect or restart, the server may send again any change committed after the confirmed position *that the server currently holds*.

**Log retention pressure** is the disk demand created by the first rule. For a consumer that has stopped:

$$
\text{extra log on disk} \approx r \times t
$$

Here $r$ is how much log the server writes per unit of time, and $t$ is how long the consumer has been stopped. If $F$ is the free space on the disk that holds the log, then rearranging gives the time you have:

$$
t_{\text{full}} \approx \frac{F}{r}
$$

Both formulas assume a steady write rate and nothing else filling that disk. Treat the results as estimates.

#### Worked example: the weekend outage

**Given:** the server writes 2 MB of log per second. The disk has 200 GB free. The consumer stops Friday at 18:00 and is noticed Monday at 09:00. No size limit is set on the slot. Use 1 GB = 1000 MB.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Match the units | $2 \times 3600 = 7200$ MB per hour $= 7.2$ GB per hour | The outage is measured in hours |
| 2. Find $t$ | $6 + 48 + 9 = 63$ hours | Nights and weekends count, since retention never pauses |
| 3. Find the demand | $7.2 \times 63 = 453.6$ GB | This is what the slot would need kept |
| 4. Compare with $F$ | $453.6 > 200$ | The disk cannot hold it |
| 5. Find when it fills | $200 / 7.2 \approx 27.8$ hours | This gives the real deadline |

**Conclusion:** the disk fills on Saturday at about 21:47, long before Monday. When the disk holding PostgreSQL's log fills, the server shuts itself down. Committed data is not lost, but checkout stays offline until space is freed.

#### Faded example: your turn

A server writes 0.5 MB of log per second and has 90 GB free. The consumer stops Saturday at 08:00 and returns Sunday at midnight (the end of Sunday).

> [!question] Complete the missing steps
>
> 1. Matching units (done for you): $0.5 \times 3600 = 1800$ MB per hour $= 1.8$ GB per hour.
> 2. Outage length: ______
> 3. Extra log: ______
> 4. Does the disk survive? After how many hours would it fill? ______

> [!check]- Answer & Why  
> 2. $16 + 24 = 40$ hours.  
> 3. $1.8 \times 40 = 72$ GB.  
> 4. It survives, with about $90 - 72 = 18$ GB to spare. It would fill at $90 / 1.8 = 50$ hours.
>
> The margin is only 10 more hours. "It survived" describes this outage, not a safe design.

---

### First-Principles Mechanism & Misconceptions

#### Why the server cannot just discard the log

Logical decoding builds row changes **from the log**. Once the needed log is gone, the slot cannot produce those changes. The server also cannot tell whether a silent consumer will return in five seconds or never. So the slot keeps its claim until someone confirms further, drops the slot, or a configured limit invalidates it.

#### Misconception 1: "A stopped consumer has no effect on the source"

> [!question] Predict  
> Your consumer captures only `payments`, which causes 1% of the server's log writes. It is stopped. Does the retained log grow at 1% of the server's rate, or at the full rate?

> [!check]- Answer & Why  
> **At the full rate.** The captured table set filters what is *sent*. It does not cut unrelated records out of the log files. The log is shared by every table, and by every database on that server, so $r$ is the server's **total** log rate.

**Refute:** a stopped consumer consumes source disk, even if its own tables are quiet.

**Repair:** treat every slot as a claim on the source's disk. Give it an owner, monitor it, and drop it when its pipeline is retired.

This query shows the claim:

```sql
SELECT slot_name,
       active,                 -- is a consumer streaming from it now?
       confirmed_flush_lsn,    -- confirmed position
       restart_lsn,            -- oldest log this slot still needs
       wal_status,
       pg_size_pretty(
         pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)
       ) AS retained_log
FROM pg_replication_slots;
```

Measure retention from `restart_lsn`, the oldest log the slot's consumer might still require. It can be older than the confirmed position. For example, to decode a **long-running transaction** that is still open, the server needs log going back toward its start. So retention can grow while your consumer is healthy. [postgresql](https://www.postgresql.org/docs/17/view-pg-replication-slots.html)

To estimate $r$, run `SELECT pg_current_wal_lsn();` twice, ten minutes apart, and subtract:

```sql
SELECT pg_size_pretty(pg_wal_lsn_diff('0/5A000000', '0/12000000'));
-- 1152 MB in 600 seconds, or about 2 MB per second
```

The two addresses are sample values. Use your own readings, and sample during busy jobs too.

#### Boundary condition: putting a ceiling on the claim

The setting `max_slot_wal_keep_size` limits how far a slot can hold the log. Its default of -1 means no limit. If a slot falls too far behind a set limit, the server can remove log that the slot needs. A slot marked `lost` in `wal_status` can no longer be used. The limit is applied around checkpoints, so it is not exact to the byte. [postgresql](https://postgresql.org/message-id/attachment/109417/v21-0001-Add-WAL-relief-vent-for-replication-slots.patch)[postgresql](https://www.postgresql.org/docs/15/view-pg-replication-slots.html)

| Choice | Source disk | Pipeline after a long outage |
| --- | --- | --- |
| No limit | Can fill, taking the source offline | Can resume if the source survives |
| Limit set | Protected from unlimited slot growth | Slot is lost, so you need a new slot and a full refresh |

A full refresh restores current rows. It cannot recreate the lost sequence of intermediate changes.

In the faded example, a 36 GB limit would be crossed after about $36 / 1.8 = 20$ hours. The source would be safer, but the consumer could not resume at hour 40. Newer versions can also invalidate a slot for staying inactive past a set timeout (`idle_replication_slot_timeout`). [postgresql](https://postgresql.org/docs/current/view-pg-replication-slots.html)

#### Misconception 2: "The server never resends a change after a restart"

Here is a broken pipeline. The consumer **appends** every received payment to an analytics table. It receives payment P7 ($120) at position 1040 and P8 ($80) at 1050, loads both, and confirms 1050.

The source server then crashes. A slot's position is saved to disk only at checkpoints, so after a crash it can fall back to an older LSN and send recent changes again. [postgresql](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)

> [!question] Predict  
> The last saved confirmed position was 1030. What can `SUM(amount)` over P7 and P8 show after recovery?

> [!check]- Answer & Why  
> **$400 instead of $200.** The server may resend 1040 and 1050, and an append-only load stores both again. Nothing raises an error, so the dashboard simply reports inflated revenue.

**Refute:** having confirmed a change does not guarantee that you will never see it again.

**Repair:** the slot gives you no exactly-once guarantee. The consumer is responsible for handling a repeated change without harm. Use your idempotent tools: a unique key on `payment_id` with an upsert, deletes that are safe to repeat, or a deduplication ledger. Effectively-once results come from the **destination** design. [postgresql](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)

There are therefore two routes to a resend:

| What failed | Where the server resumes | What can repeat |
| --- | --- | --- |
| Consumer or connection | The confirmed position it holds | Changes received but never confirmed |
| Source server crashed | Possibly an older saved position | Changes you had already confirmed |

#### Optional lab: reading is not confirming

Use a **practice database only**. Logical decoding needs `wal_level` set to `logical`; changing it requires a server restart. PostgreSQL 19 can also switch decoding on automatically from the `replica` level when the first logical slot is created. The `test_decoding` plugin prints changes as readable text. [postgresql](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)

```sql
CREATE TABLE lab_orders (order_id int PRIMARY KEY, total int);
SELECT pg_create_logical_replication_slot('lab_slot', 'test_decoding');
INSERT INTO lab_orders VALUES (1, 500);
SELECT * FROM pg_logical_slot_peek_changes('lab_slot', NULL, NULL);
```

> [!question] Predict before running  
> What appears if you (1) run `peek` again, (2) run `pg_logical_slot_get_changes` with the same three arguments, then (3) run `peek` once more?

> [!check]- Answer & Why
>
> 1. The same insert appears, because peeking does not advance the slot.
> 2. The insert appears, and this call **consumes** it, which advances the confirmed position.
> 3. The insert is gone, because the slot has released it.

Finish by removing the slot, or it will keep retaining log:

```sql
SELECT pg_drop_replication_slot('lab_slot');
DROP TABLE lab_orders;
```

---

### Contrasting Cases

| Case | Log held for this consumer | Risk |
| --- | --- | --- |
| **A.** Slot consumer is stopped | Grows with the server's writes | Source disk fills |
| **B.** Consumer is running and reading but never confirms | Also grows | Same as A, even though the process looks alive |
| **C.** Consumer is running and confirming | Usually stays bounded | Resends are still possible after failures |
| **D.** Slot is dropped | None | Position is gone, so the pipeline cannot resume from it |
| **Non-example:** an `updated_at` poller is stopped | None, because it has no slot | No slot pressure, but hard-deleted rows vanish without any change for it to read |

Case B shows that "is the process running?" is the wrong health check. Watch **retained log size** and whether the confirmed position is advancing.

The non-example is not a safer form of CDC. It asks less of the source's disk because the source promises it no history.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain the chain that leads from "consumer stopped" to "checkout offline". Then name two ways a consumer can receive a change twice.

> [!check]- Answer & Why  
> The consumer stops confirming, so the slot's position stops advancing. Applications keep writing log. The server keeps what the slot needs, so disk use grows at about the server's total log rate. If no limit intervenes, the disk fills and the server shuts down.
>
> Repeats happen when (a) the consumer received changes that it had not confirmed, or (b) the source crashed and the slot returned to an older saved position.

> [!question] 2. Discrimination  
> A consumer has received changes 510, 520, 530 and 540. It has confirmed 520. The slot's last saved copy on disk says 500. Which changes may arrive again if:  
> (a) only the consumer crashes;  
> (b) the source server crashes and recovers?

> [!check]- Answer & Why  
> (a) **530 and 540.** The running server still holds 520.  
> (b) **As far back as 510**, so 510 to 540 may arrive. The server may have only the saved value of 500. "May" matters: the destination must be correct whether or not the repeats occur.

> [!question] 3. Transfer: backfill during an outage  
> A feature pipeline's consumer stops at 22:00. The server normally writes 2 GB of log per hour and has 100 GB free. From 00:00 to 06:00, a backfill (a job rewriting historical data) updates a table that the pipeline **does not capture**, raising the total to 20 GB per hour. No slot limit is set. When does the disk fill?

> [!check]- Answer & Why  
> From 22:00 to 00:00: $2 \times 2 = 4$ GB, leaving 96 GB.  
> During the backfill: $96 / 20 = 4.8$ hours.  
> **The disk fills at about 04:48.** At the normal rate it would have lasted 50 hours. The uncaptured table counts because its updates still write to the shared log. Before a large backfill, check that every slot is advancing and that there is enough headroom.

> [!question] 4. Transfer: catching up  
> A restarted consumer is 30 GB of log behind. It can process 10 GB of log per hour while the source writes 4 GB per hour. How long until it catches up?

> [!check]- Answer & Why  
> The gap shrinks by $10 - 4 = 6$ GB per hour, so $30 / 6 = 5$ **hours**. If processing were 4 GB per hour or less, the gap would never close. Disk space may also be freed later than the progress, because old log is cleared at checkpoints.

> [!question] 5. Spiral link  
> The Chapter 1 poller stalled checkout, and an abandoned slot can also stop checkout. How do the causes differ, and what would you monitor for each? Which idea from *The Write-Ahead Log in One Sitting* explains the second?

> [!check]- Answer & Why  
> The poller's harm came from **query work and contention** on the live tables while it was running. The abandoned slot's harm comes from **stored history** while its consumer is absent.
>
> For polling, monitor query duration and blocked writes. For slots, monitor retained log, free disk space, `wal_status` and progress of the confirmed position.
>
> The log idea: old log can be discarded only when nothing still needs it. A slot adds a reader whose needs the server must respect.

---

### Retention Anchors

**Primitives**

- **Replication slot:** the source server's lasting record of one consumer's progress.
- **Confirmed position:** what the consumer has released, which can lag behind what it has received.
- **Log retention pressure:** extra log $\approx r \times t$, where $r$ is the whole server's log rate.

**Causal edges**

- No confirmation → the slot stays put → log accumulates → the disk fills or a limit invalidates the slot.
- Failure before confirmation, or a source crash before the slot is saved → changes can repeat.
- Repeats into a non-idempotent destination → wrong totals.

**Refuted**

- ~~A stopped consumer cannot affect the source.~~ Its slot can fill the source's disk.
- ~~A restarted server never resends.~~ A slot can fall back after a crash.
- ~~A slot gives exactly-once results.~~ The destination must tolerate repeats.
- ~~A running consumer is a healthy consumer.~~ Its confirmed position must advance.
