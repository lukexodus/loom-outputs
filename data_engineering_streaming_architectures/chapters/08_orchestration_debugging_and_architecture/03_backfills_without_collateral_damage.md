## Backfills without Collateral Damage

### Advance Organizer

**Goal.** Write a plan that reprocesses a month of past data without duplicating output, starving today's work, or applying today's reference data to old events.

A **backfill** is running a pipeline again, or for the first time, over time periods that are already in the past. You use this procedure after fixing a bug, adding a column, or loading history into a new table.

**What you already know, in one line each:**

- **Retries and task boundaries (ch08.it02):** a task can run more than once, and an old "zombie" attempt may still be running, so each attempt must be safe to repeat and stale writers must be rejected.
- **As-of join (ch02.it03):** match each event to the version of a row that was valid at the event's time.
- **Idempotent writes (ch03.it02):** replace a whole slice, or upsert by key, so that a rerun does not add copies.
- **Backpressure and lag (ch05.it06):** when work arrives faster than it is processed, a backlog grows, and it drains only with spare capacity.

#### The running example

A marketplace charges each merchant a fee on paid orders. A daily job writes one row per merchant per day into `daily_fee`. All times are UTC.

`orders` (each row records the order's final outcome and never changes afterwards)

| order_id | merchant_id | order_time | amount | status |
| --- | --- | --- | --- | --- |
| o1 | M1 | 2026-11-10 09:00 | 100 | paid |
| o2 | M1 | 2026-11-10 14:00 | 50 | cancelled |
| o3 | M1 | 2026-11-20 11:00 | 200 | paid |

`fee_rates` (a versioned dimension)

| merchant_id | rate | valid_from | valid_to |
| --- | --- | --- | --- |
| M1 | 0.10 | 2026-01-01 | 2026-11-16 |
| M1 | 0.12 | 2026-11-16 | 9999-12-31 |

**The bug:** the job counted cancelled orders. So `daily_fee` for November 10 says $(100 + 50) \times 0.10 = 15$. The code is now fixed, and all of November must be redone.

> [!question] Entry Prediction  
> The daily job deletes its date's rows and inserts new ones in one transaction, so it is idempotent. It looks up each merchant's **current** rate (0.12 today). An engineer launches all 30 November dates at once on a system that can run 8 tasks at a time.
>
> 1. What will November 10 show?
> 2. Will running it a second time change anything?
> 3. What happens to today's scheduled job?

> [!check]- Answer & Why
>
> 1. It shows $100 \times 0.12 = 12$. The correct value is $100 \times 0.10 = 10$. The bug is fixed, but a new error has replaced it.
> 2. No. It shows 12 every time. Idempotent means "repeating gives the same result", **not** "the result is right".
> 3. The 30 backfill runs can occupy all 8 places. Today's job waits in line behind them.

### Conceptual Why + Worked Example

#### Why a backfill differs from a daily run

A backfill is many ordinary runs, each given an old data interval. The code may be the same, but the surroundings are not.

| In a normal daily run | In a backfill | Rule that follows |
| --- | --- | --- |
| Input is fresh | Input may have expired | Check inputs exist before writing |
| "Current" rate is usually the right rate | Rates may have changed since | Look up the rate by event time |
| Output slice is empty | Output already has rows | Replace the slice |
| One run at a time | Many runs compete | Cap how many run together |
| Previous day is already final | Previous day may also be changing | Respect dependency order |

Three new terms name the decisions:

- **Backfill range:** the exact set of data intervals to reprocess, written as a half-open interval.
- **Historically correct reference data:** *reference data* is the lookup information joined onto events (rates, prices, categories). It is historically correct when each event gets the value that applied at that event's time.
- **Concurrency limit:** the largest number of backfill runs allowed to be active at the same moment.

#### Worked example, step 1: fix the backfill range

The range is $[\text{2026-11-01}, \text{2026-12-01})$, which is 30 daily intervals. December 1 is excluded.

*Why:* "redo November" is vague about its endpoints. A half-open range names every date once, and it stays clear of dates that the live schedule is still writing.

#### Step 2: confirm the inputs still exist

For every date, check that the order records and the rate versions covering that date are still stored. Here, all of them are.

*Why:* a delete-and-insert that reads an expired date finds no orders. It deletes the old rows, inserts nothing, and commits successfully. Running it again is perfectly idempotent, and the data is still gone.

#### Step 3: look up reference data by event time

```sql
BEGIN;

DELETE FROM daily_fee
WHERE fee_date = :start;

INSERT INTO daily_fee (fee_date, merchant_id, fee)
SELECT :start, o.merchant_id, SUM(o.amount * r.rate)
FROM orders o
JOIN fee_rates r
  ON  r.merchant_id = o.merchant_id
  AND o.order_time >= r.valid_from   -- as-of join
  AND o.order_time <  r.valid_to     -- half-open
WHERE o.order_time >= :start
  AND o.order_time <  :end
  AND o.status = 'paid'              -- the bug fix
GROUP BY o.merchant_id;

COMMIT;
```

`:start` and `:end` are placeholders that the orchestrator fills with the run's data interval. The job must never ask the clock what "today" is.

*Why the as-of join:* for o1, only the 0.10 row satisfies the time condition. For o3, only the 0.12 row does. You want **new code** (the fix) with **old facts** (the rate of that day).

This join can silently go wrong in two ways. A gap in the rate history drops an order, and overlapping versions count it twice (join fan-out). This query must return no rows:

```sql
SELECT o.order_id, COUNT(r.merchant_id) AS matches
FROM orders o
LEFT JOIN fee_rates r
  ON  r.merchant_id = o.merchant_id
  AND o.order_time >= r.valid_from
  AND o.order_time <  r.valid_to
WHERE o.status = 'paid'
  AND o.order_time >= :start AND o.order_time < :end
GROUP BY o.order_id
HAVING COUNT(r.merchant_id) <> 1;
```

#### Step 4: replace, do not add

Trace November 10 under each design:

| Design | Rows for Nov 10, M1 | Total read by a report |
| --- | --- | --- |
| Before the backfill | 15 | 15 (bug) |
| Append the corrected row | 15 and 10 | 25 (duplicated) |
| Replace, using current rate | 12 | 12 (wrong rate) |
| Replace, using as-of rate | 10 | **10 (correct)** |

*Why delete-and-insert rather than upsert:* suppose a merchant's only order that day was cancelled. The correct output has **no row**. An upsert writes only the rows it produces, so the old buggy row would survive. Replacing the whole slice removes it.

#### Step 5: choose the order and the concurrency limit

**Order.** Each date's fee depends only on that date's orders and rates, so the dates are independent and may run in any order.

**Limit.** A **slot** is room to run one task. Measure what live work needs at its busiest, then see what is left of every shared resource.

| Shared resource | Capacity | Live peak | Spare | Each backfill run uses |
| --- | --- | --- | --- | --- |
| Worker slots | 8 | 5 | 3 | 1 |
| Database: heavy reads at once | 6 | 2 | 4 | 1 |

The tightest resource sets the maximum. The symbol $\lfloor x \rfloor$ means "round $x$ down".

$$
\text{maximum} = \min\left(\left\lfloor \tfrac{3}{1} \right\rfloor, \left\lfloor \tfrac{4}{1} \right\rfloor\right) = 3
$$

Choose a limit of **2**, leaving a slot free for a live retry. If one date takes 20 minutes, the backfill needs $(30 / 2) \times 20 = 300$ minutes, or 5 hours.

*Why not all 30 at once:* with a first-come, first-served queue, a live task arriving just after the launch would wait about an hour for a slot. The database would also receive more heavy reads than it can serve.

#### Step 6: pilot, verify, then continue

A **pilot** is one trial date run before the rest. Run November 10 alone, and then:

1. Run it twice and confirm the output is unchanged (run-twice test).
2. Confirm there is one row per `(fee_date, merchant_id)` (uniqueness at the grain).
3. Compare the fee with one recomputed from the source orders and rates (reconciliation). Expect 10.
4. Measure the run time and update the duration estimate.

Then run the other dates under the limit, repeating the checks. Record each finished date, so that a restart resumes where it stopped. Allow only one active writer per date, using a fencing token to reject a zombie attempt.

```mermaid
flowchart TD
    A["Fix range: Nov 1 up to, not including, Dec 1"] --> B{"Inputs and rate history<br/>exist for date d?"}
    B -- "No" --> C["Write nothing for d<br/>Keep old rows, report d as uncorrected"]
    B -- "Yes" --> D["Recompute d with as-of join<br/>(at most 2 dates at once)"]
    D --> E["Replace slice d in one transaction"]
    E --> F["Verify d, then record it as done"]
```

### Faded Example

The marketplace also keeps `balance`, a running total of all fees a merchant has ever been charged:

$$
\text{balance}(d) = \text{balance}(d-1) + \text{daily\_fee}(d)
$$

This is state as a fold over the log: each value carries everything before it. The fixed job has been live since December 1, so December's `daily_fee` rows are correct. Today is December 24, and the latest published date is December 23.

| Date | Old fee | Correct fee | Old balance |
| --- | --- | --- | --- |
| Oct 31 | (unaffected) | (unaffected) | 500 |
| Nov 1 | 30 | 20 | 530 |
| Nov 2 | 40 | 40 | 570 |

```mermaid
flowchart LR
    B0["balance Oct 31"] --> B1["balance Nov 1"]
    B1 --> B2["balance Nov 2"]
    B2 --> B3["balance Nov 3"]
    F1["fee Nov 1"] --> B1
    F2["fee Nov 2"] --> B2
    F3["fee Nov 3"] --> B3
```

**Resources:** 10 worker slots, live peak 6. Each fee backfill run uses 2 slots and takes 15 minutes. Each balance run uses 1 slot and takes 2 minutes. Other resources are plentiful.

**Given:**

- **Step 1, fee range:** $[\text{Nov 1}, \text{Dec 1})$.
- **Step 2, inputs:** all present, including the October 31 balance.
- **Step 3, write method:** replace each date's slice in one transaction.

> [!question] Fill in the missing steps
>
> - **A.** Balance runs for November 1 and November 2 start at the same moment, after both fees are fixed. What does November 2 show, and what should it show?
> - **B.** What is the backfill range for `balance`?
> - **C.** What concurrency limit applies to the balance runs?
> - **D.** What is the largest limit for the fee runs?
> - **E.** If all fee runs finish before balance runs begin, how long does the whole backfill take at those limits?

> [!check]- Answer & Why
>
> - **A.** November 2 reads the old November 1 balance: $530 + 40 = 570$. It should be $(500 + 20) + 40 = 560$. The run succeeds and raises no error.
> - **B.** $[\text{Nov 1}, \text{Dec 24})$, which is 53 dates. December's fees are correct, but December's balances are built on wrong November balances. The range for a dependent table can be longer than the range for the bug.
> - **C.** A limit of **1**, in date order. Each date needs the finished result of the date before it, so there is nothing to run side by side.
> - **D.** $\lfloor (10 - 6) / 2 \rfloor = 2$. This uses all the spare slots. A limit of 1 is the choice if you want room for live retries.
> - **E.** Fees take $(30 / 2) \times 15 = 225$ minutes. Balances take $53 \times 2 = 106$ minutes. The total is 331 minutes, about 5.5 hours.
>
> Also check the deadline: the next live balance run reads December 23. It must wait until the backfill has corrected that date, or it must be rerun afterwards.

**Misconception refuted:** "running every past date in parallel changes only the speed." With dependent dates it changes the **answer**. With shared resources it changes **what happens to live work**.

### Boundary Conditions & Failure Modes

#### When a full recompute is impossible

Suppose raw orders are kept for only 45 days. On December 24, the oldest date still stored is November 9, so November 1 to 8 cannot be recomputed. No scheduling choice brings back deleted input.

Your options are to restore those records from a longer-lived archive, if one exists, or to keep the old rows and state clearly that those dates still use the old logic.

#### Other places the procedure breaks

| Situation | Why it breaks | What to do |
| --- | --- | --- |
| Rate table overwritten in place, holding only current values | No as-of join is possible | Rebuild history from retained change records, or declare that it cannot be rebuilt |
| A past rate was later corrected | "Rate that applied" and "rate we believed then" now differ | State in the plan which one the output must reflect |
| Input is a current-state table that keeps changing | Old dates are recomputed from today's statuses | Use immutable event records; if none exist, exact reconstruction may be impossible |
| Job also sends emails or charges cards | Replacing table rows does not undo outside actions | Switch those actions off for backfill runs, and handle corrections separately |
| Many parallel commits to one Iceberg table | Writers compete for the same catalog pointer, causing conflicts and retries | Lower the limit, or commit several dates together |
| Other tables are derived from the rewritten one | They still hold old values | Add them to the plan, in dependency order |

**Misconception refuted:** "if the daily run is idempotent, any backfill is safe." Idempotency only protects against **repeating the same work**. It does not promise that inputs exist, that the rate is right, that dates are independent, or that live work has room.

### Exit Check (Unassisted Problem & Transfer)

Write your own answer before opening each key.

> [!question] Problem: shipping costs  
> A daily job computes shipping cost per seller from immutable `shipment` events. It writes with a plain `INSERT`. A distance bug affected all of November 2026.
>
> - Today is December 24. Events are kept 45 days, so November 9 is the oldest date still stored. Expiry runs at 00:00 UTC.
> - Price per kilometre is in a versioned table. It changed on November 12.
> - Worker slots: 12, live peak 7. Database heavy reads: 6, live peak 3. Each backfill run uses 1 of each and takes 30 minutes.
> - Team rule: keep room for one extra run free.
>
> Write the plan: range, write method, reference lookup, concurrency limit, duration, order, and what you report to users of the table.

> [!check]- Answer & Why
>
> - **Range:** recompute $[\text{Nov 9}, \text{Dec 1})$, which is 22 dates. November 1 to 8 cannot be recomputed unless an archive exists. Do not run delete-and-insert on them.
> - **Protect inputs:** copy the oldest slices (or all 22) into a staging area first. November 9 disappears at the next midnight, and a late retry would find nothing.
> - **Write method:** change `INSERT` to delete-and-insert for the date, in one transaction. A plain `INSERT` would leave the old and new rows side by side.
> - **Reference lookup:** as-of join on the shipment's event time, with `valid_from <= t AND t < valid_to`. November 9 to 11 get the old price, and November 12 onwards get the new one.
> - **Limit:** spare slots are 5 and spare reads are 3, so the maximum is 3. The team rule gives **2**.
> - **Duration:** $(22 / 2) \times 30 = 330$ minutes, or 5.5 hours.
> - **Order:** dates are independent. Run the oldest first. Pilot one date, verify it, then continue and record finished dates.
> - **Report:** November 1 to 8 still use the buggy distance logic, so a November total mixes old and new logic.

> [!question] Transfer: a streaming backfill  
> A streaming job reads click events from a Kafka topic (7-day retention) and writes hourly click counts per product category. It gets each product's category from a key-compacted topic. It has had a filtering bug for the last 3 days.
>
> Events arrive at 1,000 per second. The job can process 1,500 per second. A teammate says: "Deploy the fix and move the live consumer group's offsets back 3 days."
>
> 1. How long until the backlog is gone, and what do users see meanwhile?
> 2. What is wrong with the category lookup?
> 3. Propose a safer plan.

> [!check]- Answer & Why  
> **1.** The backlog is $1{,}000 \times 259{,}200 = 259{,}200{,}000$ events. Only $500$ per second is spare, so draining takes $518{,}400$ seconds, or **6 days**. Partitions are read in order, so current clicks wait behind old ones. At first, a new click waits about 2 days.
>
> **2.** Compaction keeps the latest value per key and may discard older ones. Old clicks can therefore receive **today's** category. You need a retained, versioned category history and an as-of lookup. Without one, historically correct output cannot be promised.
>
> **3.** A safer plan:
>
> - Deploy the fix to the live job from an hour boundary $T$, keeping its offsets. It owns hours from $T$ onwards.
> - Start a **separate** backfill job with its own consumer group, state, and compute. It owns $[T - 72\text{ h}, T)$. Select events by their event-time field, reading somewhat beyond the edges to catch out-of-order arrivals.
> - Cap its rate to protect shared systems such as the destination database. At 1,500 per second on its own workers, it takes 2 days, well before the oldest unread events expire.
> - For each hour that is final (past any allowed lateness), delete that hour's rows and insert the new ones in one transaction. An upsert alone could leave a row for a category that should now have no clicks.
> - Pilot one hour, verify it, then continue.
>
> The principle is the same as in batch: explicit range, existing inputs, historical lookup, replaced output, and bounded competition with live work.

### Retention Anchors

**Decision triggers**

- "Rerun last month" → write the half-open range and list every affected table.
- "The job joins a lookup table" → ask which version applies at each event's time.
- "Each day adds to the previous day" → run in date order, through the latest published date.
- "Go faster with more parallel runs" → find the tightest shared resource first.
- "The data is old" → check retention before anything deletes output.

**Invariants**

1. Each output slice has one correct version after any number of runs.
2. Each event is matched with reference data for its own time.
3. A run with missing input writes nothing.
4. Backfill use stays within what live work leaves spare.
5. A date runs only after the dates it depends on are final.

**Error traps**

| Trap | Reality |
| --- | --- |
| "It is idempotent, so it is safe." | It may repeat a wrong or empty result faithfully. |
| "Parallelism only affects speed." | It can affect correctness and live work. |
| "New code means new lookup values." | Fixed logic usually needs the old facts. |
| "Upsert is always enough." | It leaves behind rows that should disappear. |
| "We can always recompute." | Not after the required inputs have expired. |

**Six-word recall:** range, inputs, history, replace, limit, verify.
