## Incident: The Poller That Stalled Checkout

A small online shop keeps its orders in one PostgreSQL database, the same one checkout uses. An analytics dashboard needs the current list of pending orders, so someone writes a **poller**: a script that asks the database the same question on a timer, here every 60 seconds.

Then shoppers start seeing the "Add to my order" button spin for over half a minute. The database is up, the checkout code has not changed, and nothing has crashed.

| id (orders) | status | total_cents |
| --- | --- | --- |
| 101 | pending | 2500 |
| 102 | shipped | 4000 |
| 103 | pending | 1500 |
| 104 | shipped | 900 |

Here is the poller.

```python
cur = conn.cursor()
cur.execute(
    "SELECT id, status, total_cents FROM orders "
    "WHERE status = %s FOR SHARE",
    ("pending",),
)
rows = cur.fetchall()
send_to_analytics(rows)   # slow network call, about 40 s
conn.commit()
```

Two details matter:

- `FOR SHARE` means "read these rows, and stop anyone changing or deleting them until my transaction ends."
- With the usual Python PostgreSQL library (psycopg, default settings), the first query **opens a transaction**, and it stays open until `commit()`.

All timings in this unit are illustrative.

### Advance Organizer

You are studying a **source → pipeline → sink** system. This unit is about what the pipeline does to the **source**, the database that real customers are using.

**Refreshers**

- **ch00.it04:** changes inside a transaction are made permanent together by `COMMIT` or all undone by `ROLLBACK`.
- **ch01.it02:** your full-copy pipeline extracted the whole source table with a `SELECT`, loaded it, and published it atomically.

**Three new ideas**

| Idea | Question it answers |
| --- | --- |
| Row lock and blocked writer | Who has to wait? |
| Long-running transaction | For how long? |
| Index lookup versus full scan | How much work does each poll cost the source? |

> [!question] Entry Prediction  
> The poller starts at 12:00:00. Its query takes 1 s, the send takes 40 s, and it commits at 12:00:41. Meanwhile:
>
> - **A** (12:00:05): adds an item to order 101. In one transaction it reduces `stock` for product 7, then raises the total of order 101.
> - **B** (12:00:10): changes order 102 to `returned`.
> - **C** (12:00:12): inserts a new pending order, 105.
> - **D** (12:00:15): reads order 101 with a plain `SELECT`.
> - **E** (12:00:20): another shopper buys product 7, so it reduces that `stock` row.
>
> Which of A to E wait? Write your answer down before opening.

> [!check]- Answer & Why  
> **A and E wait. B, C and D do not.**
>
> A needs to change a row the poller has locked. E never touches a pending order, but it needs the stock row that A changed and still holds while A is stuck. B and C use rows the poller did not lock. D only reads, without asking for a lock.
>
> If you missed E, that is the most useful miss: waiting spreads.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the order ledger

Picture a shop with one paper order ledger. A slow stock-taker rests a hand on every "pending" line while phoning the figures through. A cashier who needs to **change** one of those lines must queue. Another cashier writes freely on a line nobody is holding.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A stock-taker on the phone holds a hand on two ledger lines while two cashiers queue to change them. A third cashier writes on a different line without waiting.](Attachments/ch01_it03_v1.jpg)
*A held line stops only those who need to change it, and it stays held until the stock-taker lets go.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

| In the picture | In the database |
| --- | --- |
| Order ledger | `orders` table |
| One line | One row |
| Hand on a line | Row lock |
| Slow stock-taker | The poller's open transaction |
| Waiting cashiers | Blocked writers |
| Lifting the hand | `COMMIT` or `ROLLBACK` |

**Where the picture breaks:**

- People can still **read** a held database row.
- A hand appears only because the poller asked for one with `FOR SHARE`.
- The picture does not show a second cost: even with no hands, a busy stock-taker can crowd the counter and slow everyone down.

#### Representational: the timeline

| Who | Needs to lock | Held by | Result | Wait |
| --- | --- | --- | --- | --- |
| A | stock row 7, then order 101 | order 101: poller | waits on order 101 | 36 s |
| B | order 102 | nobody | proceeds | none |
| C | its own new row 105 | nobody | proceeds | none |
| D | nothing (plain read) | not relevant | proceeds | none |
| E | stock row 7 | A | waits behind A | about 21 s |

A waits from 12:00:05 to 12:00:41. E waits from 12:00:20 until A finishes, just after 12:00:41.

```mermaid
sequenceDiagram
    participant P as Poller
    participant DB as Database
    participant A as Checkout A
    participant E as Checkout E
    P->>DB: SELECT pending orders FOR SHARE
    DB-->>P: rows 101 and 103, now locked
    Note over P: sending for 40 s, transaction still open
    A->>DB: UPDATE stock for product 7
    DB-->>A: done, stock row 7 now locked by A
    A->>DB: UPDATE order 101
    Note over DB,A: A waits for the poller
    E->>DB: UPDATE stock for product 7
    Note over DB,E: E waits for A
    P->>DB: COMMIT
    DB-->>A: order 101 updated
    A->>DB: COMMIT
    DB-->>E: stock updated
```

#### Abstract: four rules

1. **Lock rule.** `UPDATE` and `DELETE` lock the rows they change. A plain `SELECT` takes no row lock. A locking read (`SELECT ... FOR SHARE`) does.
2. **Wait rule.** A write waits when it needs a row on which another open transaction holds a conflicting lock.
3. **Release rule.** Row locks are released when the transaction ends, not when the query finishes.
4. **Chain rule.** A blocked transaction keeps the locks it already has, so others can queue behind it.

For a writer that arrives while the lock is held:

$$
w = t_{\text{release}} - t_{\text{arrive}}
$$

Here $w$ is the waiting time. For A, that is 12:00:41 minus 12:00:05, or 36 s.

### First-Principles Mechanism & Misconceptions

#### Row lock and blocked writer

A **row lock** is the database's note that a particular row is claimed by a particular transaction. A **blocked writer** is a transaction paused because it needs a claimed row. It usually raises no error. It just waits, which is why the logs looked clean.

The lock exists so that changes to one row take turns. Without turns, two transactions could change the same row on top of each other's unfinished work.

`FOR SHARE` is "shared" among readers: two transactions can both hold it on row 101. Neither allows anyone else to update or delete that row.

Why can D still read row 101? PostgreSQL keeps the last committed version of a row readable while changes are in progress. A plain reader gets that version and does not need to queue.

#### Long-running transaction

A **long-running transaction** is one that stays open long compared with how long others can afford to wait. Its length runs from its first statement to `COMMIT`, **including time when the database is doing nothing for it**.

Here the query takes 1 s, but the transaction lasts 41 s. The poller repeats every 60 s, so pending orders are locked for about $41/60 \approx 68\%$ of the time.

#### Index lookup versus full scan

Assume production has 1,000,000 orders, of which 200 are pending.

- A **full scan** reads every row and tests whether it matches.
- An **index** is a sorted lookup structure the database maintains, like the index at the back of a book. An **index lookup** uses it to go to the matching rows.

| Per day, polling every 60 s (1,440 polls) | Rows visited per poll | Rows visited per day |
| --- | --- | --- |
| Full scan | 1,000,000 | 1,440,000,000 |
| Index lookup on `status` | about 200 | about 288,000 |

The index is a large saving in **work**. It does not change **which rows** get locked here, or **when** they are released.

#### Misconception 1: "Reading data can never slow down writes"

> [!question] Predict  
> The team removes `FOR SHARE` and commits right after reading. There is still no index. Can the poller still slow checkout?

> [!check]- Answer & Why  
> **Yes.** **Refute:** checkout no longer queues for the poller's row locks, but the poller still reads 1,000,000 rows every minute, using CPU, disk reads and memory that checkout also needs.
>
> **Repair:** a read can affect a write in two ways.
>
> - **Queue:** a locking read makes writers wait.
> - **Crowd:** any expensive read competes for the machine, so writes may run slower.
>
> Removing the lock fixes the queue only. Whether the crowding is noticeable depends on the table size and spare capacity, so measure it.

#### Misconception 2: "Adding an index removes all the cost of polling"

> [!question] Predict  
> Keep `FOR SHARE` and the 40 s send. Add an index so the query takes 0.01 s instead of 1 s. What is the longest a writer to order 101 can now wait?

> [!check]- Answer & Why  
> **About 40 s**, down from about 41 s.
>
> **Refute:** the index shortened the search, but the lock lasts until `COMMIT`, and the send dominates that time.
>
> **Repair:** costs that remain with an index:
>
> - Matching rows are read on every poll, even if nothing changed.
> - More matches mean more work. If most rows match, the database may choose a full scan anyway.
> - Inserts and status changes must also maintain the index, so checkout pays a little on those writes.
> - Locking and transaction length are separate problems, and they are still there.

#### Worked Example: repairing the poller

**Step 1: find the blocker.** During a stall, run this query:

```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by,
       state, now() - xact_start AS txn_age
FROM pg_stat_activity
WHERE datname = current_database();
```

A `pid` is the database's ID number for a connection's server process. Blocked connections list their blockers in `blocked_by`. The poller would show `idle in transaction`: its transaction is open, but it is running no query. That is the 40 s send.

**Step 2: ask whether the lock buys anything.** The author wanted a stable list. A single plain `SELECT` already returns committed data as of the moment it starts, and `fetchall()` puts that result in your script's memory. Remove `FOR SHARE`.

**Step 3: end the transaction before slow outside work.** The database is not needed during the send, so commit first.

```python
cur.execute(
    "SELECT id, status, total_cents FROM orders WHERE status = %s",
    ("pending",),
)
rows = cur.fetchall()
conn.commit()             # transaction ends here
send_to_analytics(rows)   # holds nothing in the database
```

**Step 4: reduce the search work.** Check the plan by putting `EXPLAIN` in front of the query. `Seq Scan` means full scan. If an index is worthwhile:

```sql
CREATE INDEX CONCURRENTLY orders_status_idx ON orders (status);
```

`CONCURRENTLY` lets writes continue while the index is built. A plain `CREATE INDEX` blocks writes to the table during the build. Run the concurrent form outside a transaction block.

**Step 5: state what remains.** Every minute the source still finds, reads and sends all pending rows. The dashboard can be up to about one polling interval, plus processing time, behind.

#### Faded Example

A second poller reads `WHERE status = 'shipped' FOR SHARE` at 09:00:00 and commits at 09:00:30. Use the four-row table above.

**Step 1 (done for you):** the locked set is rows 102 and 104, the rows that matched.

> [!question] Step 2: you complete it  
> At 09:00:10 one writer updates order 102, and another updates order 101. What does each do?

> [!check]- Answer & Why  
> The update to 102 **waits 20 s** (09:00:30 minus 09:00:10), because 102 is locked. The update to 101 **proceeds**, because a pending row is not in the locked set.

> [!question] Step 3: all yours  
> At 09:00:15 checkout inserts a new order that is already `shipped`. Does it wait? Then give the two code changes that remove the row waits.

> [!check]- Answer & Why  
> **It does not wait** in PostgreSQL: the locking read locked the rows it returned, and this row did not exist then. A matching `WHERE` condition does not reserve future rows.
>
> Changes: remove `FOR SHARE`, and move `commit()` before the send. The first removes the row locks. The second keeps the transaction short.

#### Boundary conditions

- **`FOR UPDATE` is stronger.** It also makes inserting a row that has a foreign key to a locked order wait, such as a new item line for order 101. `FOR SHARE` allows that insert.
- **Other databases differ.** MySQL's InnoDB engine can lock every index record a locking read scans, and at its default settings can block inserts into scanned ranges. Do not carry these predictions across unchecked.
- **"No row lock" is not "no lock".** A plain read holds a light table-level lock until its transaction ends. Ordinary writes pass it, but a table change such as `ALTER TABLE` can wait for it, and later queries can then queue behind that change.
- **A safety net is not a repair.** PostgreSQL's `idle_in_transaction_session_timeout` setting can disconnect a session that sits in an open transaction too long. Still fix the code.

### Contrasting Cases

|  | Case 1: the incident | Case 2: short locking read | Non-example: plain full scan |
| --- | --- | --- | --- |
| Query | `FOR SHARE` | `FOR SHARE` | plain `SELECT` |
| Commit | after 40 s send | right after fetch | right after fetch |
| Writer to order 101 | waits up to about 41 s | waits up to about 1 s | no row-lock wait |
| Writer to order 102 (shipped) | no row-lock wait | no row-lock wait | no row-lock wait |
| Source work per poll | full scan | full scan | full scan |
| Diagnosis | blocked, long transaction | blocked, briefly | possibly slow, **not blocked by it** |

Case 2 shows that a short transaction **limits** the wait without removing it. The non-example shows that "checkout is slow" does not prove a lock problem. Look for a blocker before blaming one.

The full-copy pipeline from ch01.it02 resembles the non-example. Atomic publish protects readers of the **destination** from half-loaded data. It does nothing to reduce the extract's work on the **source**.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> The poller's query finished after 1 s. Why is a writer still waiting 30 s later?

> [!check]- Answer & Why  
> The query was a locking read, and row locks last until the **transaction** ends, not the statement. The transaction is still open while the script does its slow send.

> [!question] 2. Discrimination  
> Which of these writes wait for a row lock?
>
> 1. A plain read sits in a transaction open for 5 minutes, then someone updates a row it read.
> 2. A `FOR SHARE` transaction is open, and someone deletes a row it returned.
> 3. A `FOR SHARE` transaction is open, and someone inserts an item line referencing a returned order.
> 4. The same insert as in 3, but the read used `FOR UPDATE`.

> [!check]- Answer & Why  
> **2 and 4 wait.**
>
> 1. No row lock was taken, however long the transaction is.
> 2. Deleting conflicts with the shared lock.
> 3. `FOR SHARE` allows the foreign-key check.
> 4. `FOR UPDATE` conflicts with it.

> [!question] 3. Novel transfer  
> A cinema report runs `SELECT * FROM seats WHERE show_id = 9 FOR SHARE`, spends 90 s building a PDF, then commits. `show_id` is indexed. A customer tries to book a seat for show 9 (an `UPDATE`) 20 s after the lock is taken.
>
> Predict the wait. Then write, in order, the four steps of a repaired script, and name one cost that remains.

> [!check]- Answer & Why  
> **Wait: 70 s** (90 minus 20). The index makes the search cheaper but releases nothing early.
>
> Repaired order:
>
> 1. Execute the plain `SELECT` (no `FOR SHARE`).
> 2. Fetch all rows.
> 3. Commit.
> 4. Build the PDF.
>
> Remaining cost: the source still reads every seat row for show 9 on each run (and booking writes maintain the index). The PDF shows seats as of the query, so some may be booked by the time it is read.

> [!question] 4. Source cost  
> A table has 500,000 rows, 1,000 of which match. A poller runs every 5 minutes. How many rows are visited per day with a full scan, and with an ideal index lookup?

> [!check]- Answer & Why  
> There are 288 polls per day.
>
> - Full scan: 500,000 × 288 = **144,000,000**.
> - Index lookup: 1,000 × 288 = **288,000**.
>
> The second figure is far smaller but not zero, and it grows with the number of matches and how often you poll.

> [!question] 5. Spiral link (ch00.it04)  
> While A waits on order 101, the shopper's request is cancelled and A rolls back. What happens to A's stock change, and to E?

> [!check]- Answer & Why  
> Atomicity undoes A's **whole** transaction, including the stock reduction. Ending the transaction also releases A's lock on stock row 7, so E can proceed without waiting for the poller.

### Retention Anchors

**Primitives**

- **Row lock:** a transaction's claim on a row.
- **Blocked writer:** a write paused behind a conflicting claim.
- **Long-running transaction:** open long enough to hurt others, idle time included.
- **Full scan:** read every row. **Index lookup:** go to the matching ones.

**Causal edges**

- Locking read → rows locked until transaction end → writers to those rows wait.
- Blocked writer keeps its own locks → others queue behind it.
- Slow work before `COMMIT` → longer waits.
- Index → less search work, plus index upkeep on writes.
- Frequent polls × rows read per poll → load on the source, even with no row locks.

**Refuted**

- ~~Reading can never slow writes.~~ Reads can make writers **queue** (locking reads) or **crowd** them (shared resources).
- ~~An index removes the cost of polling.~~ It reduces search work only.

**The two questions to ask of any poller:** what does it hold, and for how long? What does it read, and how often?
