## Chapter 8 Synthesis: Safe Backfills and the Unaided Build

A **backfill** reprocesses a past period. It is safe when you know what it reads, can repeat it without changing the result, and can explain every difference before anyone sees it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Capture design: identity, order, delete rule"] --> B["Raw history that is durable and retained"]
    B --> C["Pin the range, code and as-of reference data"]
    H["Hidden inputs: clock, current lookups, ties"] --> X["Differences nobody can explain"]
    C -->|"removes"| H
    C --> D["Decode each record by its writer version"]
    D -->|"cannot convert"| Q["Quarantine with a reason"]
    D -->|"converted"| E["Keep one record per identity"]
    E --> F["Overwrite each chunk, then checkpoint"]
    F --> G["Shadow table"]
    L["Live changes keep arriving"] --> M["Fence chunk reads, let live changes win, catch up"]
    M --> G
    G --> V["Validate at a fixed position"]
    V -->|"unexplained or missing difference"| R["Find the cause, fix, rebuild"]
    R --> C
    V -->|"passes"| S["Swap in one transaction, keep a way back"]
    T["Chaos test"] -->|"combines faults against"| S
    T --> U["Runbook: contain, triage, recover, prevent"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on A when | Use or rely on B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Deterministic calculation **B:** Idempotent write | You need the same inputs to give the same answer | You need a repeated write to leave the same stored result | A rerun stores one copy of a *different* answer, or two copies of the same one |
| **A:** Chunk overwrite **B:** Checkpoint | Redoing a chunk must be harmless | You want to know which chunks can be skipped | A checkpoint alone does not protect a chunk that was written but not marked |
| **A:** One per event ID **B:** Latest per business key | Each event is a permanent fact, such as a payment | Each record is a new state of the same thing, such as an order | Totals include old states, or real facts are thrown away |
| **A:** Upsert **B:** Partition or chunk overwrite | You change named keys and handle deletes explicitly | The output for a whole slice should be replaced | Upsert leaves behind rows that should disappear |
| **A:** As-of lookup **B:** Current lookup | You are reconstructing what applied at the business time | The requirement really asks for today's value | Today's facts get attached to old events |
| **A:** Writer-version decoding **B:** Schema compatibility check | You read stored history with several versions | You check whether a schema change can be read | Data decodes cleanly but means the wrong thing |
| **A:** Markers, live change wins **B:** Version guard with tombstones | Chunk rows and changes share one log order | A separate or slow writer can arrive late | An old read overwrites a newer value or revives a deleted row |
| **A:** In-place edit **B:** Shadow build and swap | The change is tightly bounded, safe to repeat and easy to undo | Published values are wrong and need a rebuild you can validate | Readers see a half-fixed table, or a rerun changes values twice |
| **A:** Source-to-sink comparison **B:** Independent check | You ask whether data was copied faithfully | You ask whether the values are correct | Both sides agree on the same wrong number |

### Interleaved Practice Set

In these problems, *bronze* means raw records as received, *silver* means cleaned current rows, and *gold* means summaries built from silver.

> [!question] Problem 1: Three totals for one day  
> Bronze holds these records for one day. `lsn` is the position in the source log.
>
| event_id | order_id | lsn | amount |
| --- | --- | --- | --- |
| e1 | A | 10 | 100 |
| e1 | A | 10 | 100 |
| e2 | B | 11 | 50 |
| e3 | B | 15 | 70 |
>
> Event e3 is a correction to order B. Gold already holds one row for this day with total 170. A backfill runs `SUM(amount)` over bronze and appends the result.
>
> What does the backfill append? What would it append if it only removed duplicate event IDs? What should it do?

> [!check]- Answer & Why
>
> - **As written:** it appends 100 + 100 + 50 + 70 = **320**. Gold now has two rows for the day, adding to 490.
> - **Removing duplicate event IDs only:** it appends 100 + 50 + 70 = **220**. Order B is still counted in both its old and new state.
> - **Correct:** keep the latest record per `order_id` by source position, giving 100 + 70 = **170**. Then *replace* the day's row or partition in one transaction.
>
> **Why:** the question to ask is "one row per what?" Here it is one per order. Even a correct 170 would be wrong if appended, because the day would then total 340.

> [!question] Problem 2: The tempting one-line fix  
> Version 1 messages store `amount_cents`. Version 2 stores `amount` in whole currency units. The pipeline read version 1 cents as whole units, so some published amounts are 100 times too large. A teammate proposes:
>
> `UPDATE orders SET amount = amount / 100 WHERE order_date < '2026-03-01';`
>
> 1. Give two reasons to reject this.
> 2. You build a shadow table instead. For 300 rows, the latest record is version 1. The comparison shows 297 of those rows divided by 100, and no other differences. Can you swap?

> [!check]- Answer & Why
>
> 1. Running the statement twice divides twice. Also, a date is not a schema version: an old producer may have kept sending version 1 after that date, and some earlier rows may be version 2.
> 2. **Not yet.** You expected 300 rows to change and only 297 did. Inspect the other 3. If their amount is zero, the difference is explained, because 0 / 100 is still 0. Otherwise your conversion missed records.
>
> Before swapping, also check a sample against evidence outside both tables, such as source records or payment reports. Fix the live writer too, or it will keep producing the error. Swap the names in one transaction, and keep the old table, old code and a replayable offset.
>
> **Why:** validation needs both conditions. Every difference is explained, *and* every expected difference happened.

> [!question] Problem 3: The window  
> A backfill reads keys 1, 2 and 3 as one chunk. The log shows, in order:
>
> `low marker` → `update key 2` → `delete key 3` → `high marker`
>
> The chunk buffer holds rows for all three keys.
>
> 1. Which buffered rows may be written?
> 2. After the backfill, 90,000 changes are waiting. Changes arrive at 500 per second and you apply 800 per second. How long does catch-up take at these steady rates? What if you applied only 500 per second?

> [!check]- Answer & Why
>
> 1. **Only key 1.** Keys 2 and 3 changed inside the window, so remove them from the buffer and let the log supply the update and the delete. You cannot tell exactly when the chunk read happened, so trust the log.
> 2. The backlog shrinks by 800 − 500 = 300 per second, so 90,000 / 300 = **300 seconds**, or 5 minutes. At 500 per second the backlog never shrinks, so you never reach the cutover point.
>
> **Why:** writing the buffered key 3 after its delete would revive the row. This recipe also assumes the chunk read includes everything logged before the low marker, and that markers and changes appear in one log order.

> [!question] Problem 4: The order that came back  
> Last week someone removed the stored delete versions (*tombstones*), then replayed an older range that ended before order 812 was deleted. Today the gold total for 3 December is 500 too high, and silver contains order 812 for 500. The source says it was deleted. A teammate wants to subtract 500 from gold.
>
> What do you do instead?

> [!check]- Answer & Why
>
> 1. **Contain:** pause the affected publishing and tell consumers the number is wrong.
> 2. **Triage:** the broken promise is "a deleted source row stays deleted". Gold is only a symptom, and silver is the first layer shown to be wrong.
> 3. **Check recoverability:** confirm that bronze still holds the delete. If not, you need a new snapshot plus removal of *ghost rows*, which exist downstream but not at the source.
> 4. **Fix:** keep tombstones at least as long as any replay or backfill can reintroduce old records.
> 5. **Backfill and verify:** rebuild in a shadow table through the delete position, compare *all* keys, recompute the affected gold groups, then swap.
> 6. **Prevent:** add a test that replays old records after a delete, and a recurring check for ghost rows.
>
> **Why:** subtracting from gold leaves the bad row in silver, so the next recompute restores the error. Running the subtraction twice also creates a new one.

### Novel Transfer Challenge

> [!question] The parcel locker fee repair  
> A parcel locker company charges storage fees. The first 2 days are free, then a daily rate applies. The rule is to use the rate in force on the **drop-off date**. The rate rose from 20 to 30 on 1 December.
>
> On 15 December, a job recalculated all fees for parcels dropped since 1 November, using the current price table. For example, a parcel dropped on 10 November and collected 4 days later now shows 60.
>
> You also know:
>
> - The price table is updated in place. Finance keeps signed, dated price notices.
> - The source change log keeps 14 days. Bronze keeps raw events for 90 days.
> - Older drop-off events have no `insured` field, which the output table displays but the fee does not use.
> - Some November parcels are still in lockers, and pickups keep arriving.
> - Customers have already received text messages with the wrong fees.
>
> Plan the repair. Cover the correct example fee, the inputs, the missing field, live changes, validation and what a backfill cannot fix.

> [!check]- Answer & Why  
> **Correct example:** 4 days − 2 free = 2 chargeable days, and 2 × 20 = **40**, not 60.
>
> **Inputs**
>
> - Read events from bronze, because a 14-day log cannot reach back to November. First confirm that bronze is complete for the range.
> - Build an unchanging, dated rate table from the signed notices.
> - Pin the event range and code version.
> - For parcels not yet collected, pass in a recorded cutoff time. Do not read the clock.
>
> **Missing field:** mark `insured` as unknown unless a documented fact proves a value. Do not default it to `false`.
>
> **Build and live changes**
>
> - Deduplicate events, then build a shadow table with one current row per parcel.
> - Write chunks by overwrite and checkpoint them.
> - Fence chunk reads with markers or protect writes with versions, so an older read cannot undo a pickup.
> - Correct the live fee job as well, then catch up to a fixed position.
>
> **Validation at that position**
>
> - Every parcel key is present once, or is in quarantine with a reason.
> - Every November parcel with chargeable days changes by 10 per chargeable day.
> - Parcels with no chargeable days stay at zero.
> - Parcels dropped from 1 December show no fee difference from this fix.
> - A sample is calculated by hand from scan records and the signed notices, independently of your code.
>
> Then swap in one transaction and keep the old table and a rollback path.
>
> **What the backfill cannot fix:** it cannot recall the text messages or return money already collected. Those need a correction notice and, where customers overpaid, refunds, with an owner for each.
>
> **Why this transfers:** the domain is new, but the questions are the same. What does the code read, can it change, what history survives, and what evidence shows the result is right? Choosing records by date is correct here because the *business rule* depends on the date. In Problem 2 it was wrong because the fault depended on schema version.
