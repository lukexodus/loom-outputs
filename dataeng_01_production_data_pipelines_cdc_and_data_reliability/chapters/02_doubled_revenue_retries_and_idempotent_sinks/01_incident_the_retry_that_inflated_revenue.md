## Incident: The Retry That Inflated Revenue

A shop's nightly job copies yesterday's orders from the shop's database (the **source**) into an analytics table called `fact_orders` (the **sink**). The finance dashboard runs `SUM(amount)` on that table.

On the night of 26 December, the network drops partway through the load. The job stops with an error. An engineer runs it again, it finishes, and the log says success.

The next morning, finance reports that revenue is too high. No new orders were placed, no query was changed, and every row in `fact_orders` came from a real order.

### Advance Organizer

**Where you are.** In Chapter 1 you built a full-copy pipeline, which rebuilds the destination table from the source on each run. You also wrote **invariants**, which are statements that must always be true of the pipeline's output, such as "each order appears once."

**What changed.** Recopying all of history every night became too slow, so the team now adds only the new day's orders.

**What this unit solves.** You will trace a load that crashes and is rerun, then calculate exactly how much money is counted twice. You need `INSERT`, `COMMIT`, `ROLLBACK`, `SUM`, and Python's `try`/`except`.

> [!question] Entry Prediction  
> Yesterday had six orders worth **$260** in total:
>
| order_id | O101 | O102 | O103 | O104 | O105 | O106 |
| --- | --- | --- | --- | --- | --- | --- |
| amount ($) | 40 | 25 | 60 | 15 | 90 | 30 |
>
> The job inserts them in order and runs `COMMIT` after every **two** orders. It crashes just after inserting O105, before the next `COMMIT`. It is then rerun from O101 and succeeds.
>
> What total does the dashboard show: **$260**, **$400**, **$490**, or **$520**? Write down your choice and your reason.

> [!check]- Answer & Why  
> **$400.**
>
> - O101 to O104 were committed before the crash, so their $140 stayed.
> - O105 was inserted but not committed, so the database discarded it.
> - The rerun added all six orders, another $260.
>
> If you chose **$260**, you assumed the failed run left nothing behind. If you chose **$490**, you counted the uncommitted O105. If you chose **$520**, you assumed the first run had saved all six.

### Concrete-to-Abstract Model

#### Three terms for what happened

| Term | Plain meaning | In the incident |
| --- | --- | --- |
| **Append-only load** | A load that only adds rows with `INSERT`. It never changes or removes existing rows. | The nightly job |
| **Retry after partial failure** | Running a job again after an earlier run did *some* of its work and then stopped. | The engineer's rerun |
| **Duplicate delivery** | The same source record arriving at the sink more than once. | O101 to O104 arrived twice |

A retry can be started by a person or by a **scheduler**, a program that starts jobs at set times and can restart one that fails.

#### The timeline

```mermaid
sequenceDiagram
    participant J as Load job
    participant W as fact_orders table
    Note over J,W: Run 1
    J->>W: INSERT O101, O102 then COMMIT
    Note right of W: 2 rows saved, total 65
    J->>W: INSERT O103, O104 then COMMIT
    Note right of W: 4 rows saved, total 140
    J->>W: INSERT O105, no COMMIT yet
    Note over J: CRASH
    Note right of W: O105 rolled back, total stays 140
    Note over J,W: Run 2 starts again at O101
    J->>W: INSERT O101 to O106, COMMIT each pair
    Note right of W: 10 rows saved, total 400
```

The key boundary is the **last successful `COMMIT`**. Work before it survives the crash. Work after it is rolled back.

#### Why the table accepted O101 twice

To an append-only load, the second O101 is simply one more row to insert. This `fact_orders` table declares no primary key, so nothing rejects it. Some analytical databases also let you declare a primary key without enforcing it, so check how yours behaves.

#### The general rule

For this job, where each rerun starts from the beginning and the source has not changed:

$$
\text{reported total} = \text{true total} + \text{amounts saved by failed runs}
$$

Rearranged, the damage is:

$$
\text{extra revenue} = \text{reported total} - \text{true total}
$$

The invariant that broke is **uniqueness**: each source order must appear once in `fact_orders`.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trace the incident

**Step 1. List the input in load order and mark each commit.**  
`[O101, O102] | [O103, O104] | [O105, O106]`  
*Why:* each `|` or end of list is a point where work gets saved. A group saved together is called a **batch**.

**Step 2. Locate the crash relative to the commits.**  
It happens inside batch 3, so batches 1 and 2 are saved.  
*Why:* atomicity (all or nothing) protects each **transaction**, meaning each batch here. It does not protect the whole job run.

**Step 3. Add what run 1 left behind.**  
$40 + 25 + 60 + 15 = 140$  
*Why:* only committed rows count.

**Step 4. Add what run 2 appends.**  
$40 + 25 + 60 + 15 + 90 + 30 = 260$  
*Why:* this job keeps no record of where it stopped, so it starts again at O101.

**Step 5. Compare with the source.**  
The table holds $140 + 260 = 400$. The source holds $260$. The extra is $400 - 260 = 140$, so revenue is overstated by $140 / 260 \approx 53.8\%$.  
*Why:* the source is the reference for what was actually sold.

#### Run it yourself

Save this as `retry.py` and run `python retry.py` (on some computers, `python3 retry.py`). It uses SQLite, a small database included with standard Python installations.

```python
import sqlite3

ORDERS = [("O101", 40), ("O102", 25), ("O103", 60),
          ("O104", 15), ("O105", 90), ("O106", 30)]
BATCH_SIZE = 2

def load(conn, crash_on=None):
    cur = conn.cursor()
    for start in range(0, len(ORDERS), BATCH_SIZE):
        # take the next two orders from the list
        for order_id, amount in ORDERS[start:start + BATCH_SIZE]:
            cur.execute(
                "INSERT INTO fact_orders (order_id, amount) VALUES (?, ?)",
                (order_id, amount),
            )
            if order_id == crash_on:
                raise RuntimeError("network dropped")
        conn.commit()

def report(conn, label):
    row = conn.execute(
        "SELECT COUNT(*), COUNT(DISTINCT order_id), SUM(amount) "
        "FROM fact_orders"
    ).fetchone()
    print(label, row)

# ":memory:" is a temporary database that vanishes when the script ends
conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE fact_orders (order_id TEXT, amount INTEGER)")

try:
    load(conn, crash_on="O105")
except RuntimeError as error:
    conn.rollback()  # stands in for the database discarding unsaved work
    print("run 1 failed:", error)
report(conn, "after run 1:")

load(conn)
report(conn, "after run 2:")
```

Expected output:

```text
run 1 failed: network dropped
after run 1: (4, 4, 140)
after run 2: (10, 6, 400)
```

Each result reads as (stored rows, different order IDs, revenue). `COUNT(DISTINCT order_id)` counts each different ID once. Ten rows for six orders means the uniqueness invariant is broken.

#### Faded practice A: you finish the trace

Eight orders are loaded with a commit after every **three**, and a final commit for the leftovers. Run 1 crashes just after inserting A8, before the final commit. Run 2 starts from A1 and succeeds.

| order | A1 | A2 | A3 | A4 | A5 | A6 | A7 | A8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| amount ($) | 12 | 30 | 18 | 45 | 5 | 50 | 22 | 18 |

- Step 1 (done): `[A1, A2, A3] | [A4, A5, A6] | [A7, A8]`
- Step 2 (done): the crash is inside batch 3.

> [!question] Complete steps 3 to 5  
> Find the amount run 1 left behind, the final table total, the final row count, and the extra revenue.

> [!check]- Answer & Why
>
> - **Saved by run 1:** $(12+30+18) + (45+5+50) = 160$. A7 and A8 were inserted but never committed.
> - **True total:** $160 + 22 + 18 = 200$.
> - **Table total:** $160 + 200 = 360$.
> - **Row count:** $6 + 8 = 14$, for only 8 different orders.
> - **Extra revenue:** $360 - 200 = 160$, or 80% too high.
>
> The crash came very late in run 1, so a lot had already been saved. The retry then delivered all of it again.

#### Faded practice B: two failures

> [!question] No steps given  
> Use the same eight orders. Run 1 crashes just after inserting A5. Run 2 crashes just after inserting A8, before its final commit. Run 3 succeeds. Every run starts at A1. What are the final total and the extra revenue?

> [!check]- Answer & Why
>
> - Run 1 saved batch 1: **$60**.
> - Run 2 saved batches 1 and 2: **$160**.
> - Run 3 saved everything: **$200**.
>
> The final total is $420, so the extra is **$220**. Every failed run adds whatever it committed. More retries can mean more copies, even though only the last run reports success.

#### Misconception 1: "A failed job wrote nothing"

An error message tells you the job **did not finish**. It does not tell you how much was saved. You have to find out which commits happened.

**Would one big transaction fix it?** It helps in one case: a crash *before* the single `COMMIT` leaves no rows. Now suppose all six orders commit, and then the job crashes while writing its "finished" note to a file. The scheduler sees a failed job and reruns it. The table now shows $520. The job partly failed, although its database step fully succeeded.

The full-copy pipeline from Chapter 1 behaves differently. A rerun builds a replacement table and publishes it in one atomic step, so it replaces the old rows instead of adding to them. The price is recopying the data each time.

#### Misconception 2: "Duplicates are rare enough to clean up by hand"

**A rare crash can create many duplicates.** Take a load of 1,000,000 rows, committed 1,000 at a time. If it crashes during batch 801, then 800 batches are saved. One retry produces **800,000 extra rows**.

**Rare per run is not rare per month.** Suppose, for illustration, that an hourly job fails 1% of the time. Over $24 \times 30 = 720$ runs, you would expect about 7 failures.

**Cleanup is late and risky.** Dashboards and machine-learning inputs may already have used the inflated numbers. A hasty `DELETE` can also remove every copy of an order, or remove real orders that merely look alike.

**The damage spreads through joins.** In Chapter 0, a one-to-many join multiplied rows while a query ran. Here the extra rows are *stored*. If O101 has 3 item rows and is stored twice, joining the two tables returns 6 rows for it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "`COMMIT` and `ROLLBACK` give us atomicity, so a crashed load cannot leave partial data." Explain the error in two or three sentences.

> [!check]- Answer & Why  
> Atomicity applies to one transaction, not to a whole job run. A job that commits each batch has many transactions. A crash rolls back the unfinished one and leaves all earlier committed batches in place, so an append-only rerun inserts them again.

> [!question] 2. Work backwards in a new setting  
> A ride service loads 400 payments of $20 each, committing every 50 rows. One run crashes, and one rerun from the start succeeds. The dashboard shows $11,000. How many batches did the failed run save, and where did it crash?

> [!check]- Answer & Why
>
> - True total: $400 \times 20 = 8{,}000$.
> - Extra: $11{,}000 - 8{,}000 = 3{,}000$.
> - Duplicated rows: $3{,}000 / 20 = 150$.
> - Saved batches: $150 / 50 = 3$.
>
> The crash came after the third commit and before the fourth. The totals cannot tell you which row in that gap was being handled, because all uncommitted rows leave the same result: nothing.

> [!question] 3. The check that passes anyway  
> After the six-order incident, you compare the **set** of order IDs in the source with the set in `fact_orders`. None are missing and none are unexpected. Why does this pass, and what would catch the problem?

> [!check]- Answer & Why  
> A set records *whether* an ID is present, not *how many times*. Key-set reconciliation can therefore show that no orders are missing while four are stored twice.
>
> Add a uniqueness check: compare `COUNT(*)` with `COUNT(DISTINCT order_id)` (10 against 6), or group by `order_id` and look for counts above 1. A check that only asks for "at least 6 rows" would also pass here.

> [!question] 4. The source changes between runs  
> Return to the six-order incident. Before the rerun, O102 is corrected from $25 to $20. What does `fact_orders` total, and why might "delete rows that match in every column" fail to repair it?

> [!check]- Answer & Why  
> Run 1 left $140, including O102 at $25. Run 2 appends the corrected six orders, worth $255. The table totals **$395**, which is **$140** above the current true total.
>
> The two O102 rows have different amounts, so they do not match in every column. Both survive that cleanup. Duplicate delivery can leave **conflicting versions** of one order, not only identical copies.

### Retention Anchors

**Core terms**

- **Append-only load:** adds rows and never replaces them.
- **Retry after partial failure:** runs again after some work was already done.
- **Duplicate delivery:** one source record reaches the sink more than once.

**Cause and effect**

Commit some batches → crash → rerun from the start → saved batches arrive again → `SUM` is inflated.

**Tracing method**

Mark the commits → find the last one before the crash → total the saved rows → add the rerun → subtract the true total.

**Boundary conditions**

- Uncommitted rows do not count.
- A single transaction does not protect against rerunning after it has committed.
- Several failed runs can each add copies.
- If source values change between runs, compare the table with the current source and expect conflicting copies.

**Next:** *Why the Sender Can Never Be Sure* looks more closely at what a job can know about its own writes after something goes wrong.
