## Incremental Polling with a Cursor

### Advance Organizer

**Goal.** Write a poller that copies only changed rows, can stop and resume, and reads the source in short, small steps.

**Refresher.** In *Incident: The Poller That Stalled Checkout*, a polling job's heavy reading left the shop's checkout writes waiting.

**What you already have.** In *Build the Full-Copy Pipeline by Hand*, every run read every row. That is simple, but the cost grows with the table even when only one order changed.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Polling cursor on `updated_at`** | A saved bookmark: "I have copied everything up to here." *Polling* means asking the source again and again. This is not the database cursor object you use in Python to run queries. |
| **Keyset pagination with a tie-breaker** | Fetch the next group of rows by asking for those *after the last one you saw*. A second column (the tie-breaker) orders rows whose timestamps are equal. |
| **Small indexed batches** | Fetch a few rows at a time, using an index so the database can jump to the right place instead of scanning the table. |

**When to use this.** The source table has an `updated_at` column that every insert and update sets, it has a unique key, and you want changes without recopying the table.

> [!question] Entry Prediction  
> The source `orders` table is below. All times are 09:00 on the same day, so only the seconds are shown.
>
| id | 101 | 102 | 103 | 104 | 105 | 106 | 107 | 108 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| amount | 50 | 20 | 70 | 40 | 90 | 10 | 30 | 60 |
| updated_at | :01 | :03 | :05 | :05 | :05 | :05 | :08 | :09 |
>
> A poller reads 3 rows at a time and saves the last row's `updated_at`. `ORDER BY` sorts the rows and `LIMIT 3` keeps the first three. Assume equal times come out in `id` order.
>
> 
>
```sql
SELECT id, amount, updated_at FROM orders
WHERE updated_at > ?          -- the saved time
ORDER BY updated_at
LIMIT 3;
```
>
> 1. Which orders never reach the copy?
> 2. Does changing `>` to `>=` fix it?

> [!check]- Answer & Why
>
> 1. **104, 105 and 106 are never copied.** Batch 1 is 101, 102, 103, and the saved time is `:05`. The next query asks for times *strictly after* `:05`, so it jumps to 107 and 108. The copy has 5 rows totalling 230 instead of 8 rows totalling 370. No error is raised.
> 2. **No.** `>=` returns 103, 104, 105 and saves `:05` again. Every later query returns the same three rows. The poller is stuck, and 106, 107 and 108 never arrive.
>
> The cause is the same in both: a time alone cannot say *where among the `:05` rows* you stopped.

### Conceptual Why + Worked Example

#### Why the bookmark needs two parts

Sort by time first, then by `id`. Because `id` is a primary key, no two rows share the same `(updated_at, id)` pair, so every row has exactly one place in line. A bookmark holding both values points to exactly one place.

The comparison `(updated_at, id) > (t, i)` reads like dictionary order:

| Row compared with bookmark `(:05, 103)` | After the bookmark? | Reason |
| --- | --- | --- |
| `(:03, 102)` | No | Earlier time |
| `(:05, 103)` | No | It *is* the bookmark |
| `(:05, 104)` | Yes | Same time, larger `id` |
| `(:08, 50)` | Yes | Later time, so `id` does not matter |

The `WHERE` comparison and the `ORDER BY` must use the same columns in the same order. Otherwise "the last row I saw" does not mark how far you got.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" role="img" aria-label="Eight orders sorted by time then id, split into three batches, with the cursor after orders 103, 106 and 108">  
<title>Cursor positions across three batches (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="190" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
<text x="144" y="24">Batch 1</text><text x="399" y="24">Batch 2</text><text x="611" y="24">Batch 3</text>  
<path d="M20 42 V34 H268 V42 M275 42 V34 H523 V42 M530 42 V34 H693 V42" fill="none" stroke="`#444444`" stroke-width="2" />  
<g fill="`#e8f0fe`" stroke="`#1a56db`" stroke-width="1.5">  
<rect x="20" y="52" width="78" height="54" /><rect x="105" y="52" width="78" height="54" /><rect x="190" y="52" width="78" height="54" />  
<rect x="530" y="52" width="78" height="54" /><rect x="615" y="52" width="78" height="54" />  
</g>  
<g fill="`#fff1d6`" stroke="`#b45309`" stroke-width="1.5">  
<rect x="275" y="52" width="78" height="54" /><rect x="360" y="52" width="78" height="54" /><rect x="445" y="52" width="78" height="54" />  
</g>  
<text x="59" y="75">101</text><text x="59" y="96">:01</text>  
<text x="144" y="75">102</text><text x="144" y="96">:03</text>  
<text x="229" y="75">103</text><text x="229" y="96">:05</text>  
<text x="314" y="75">104</text><text x="314" y="96">:05</text>  
<text x="399" y="75">105</text><text x="399" y="96">:05</text>  
<text x="484" y="75">106</text><text x="484" y="96">:05</text>  
<text x="569" y="75">107</text><text x="569" y="96">:08</text>  
<text x="654" y="75">108</text><text x="654" y="96">:09</text>  
<path d="M271.5 110 V138 M526.5 110 V138 M696 110 V138" stroke="`#b91c1c`" stroke-width="3" />  
<text x="271" y="158">cursor (:05, 103)</text><text x="526" y="158">cursor (:05, 106)</text><text x="650" y="158">cursor (:09, 108)</text>  
<text x="360" y="182">sorted by (updated_at, id) →</text>  
</g>  
</svg>

The first cursor sits *inside* the group of `:05` rows. A timestamp alone cannot express that position.

#### Why not count rows with OFFSET?

`OFFSET 3` means "skip the first 3 rows of the sorted result". It counts positions, and positions move when rows change.

Here the copy holds yesterday's six orders at 10 each. All six changed today, so the poller must re-read them.

| Step | Source order (oldest change first) | Query returns |
| --- | --- | --- |
| Batch 1, `OFFSET 0` | 201, 202, 203, 204, 205, 206 | 201, 202, 203 |
| Checkout updates 201 | 202, 203, 204, 205, 206, 201 | (no query) |
| Batch 2, `OFFSET 3` | 202, 203, 204, 205, 206, 201 | 205, 206, 201 |

Order 201 moved to the end, so everything behind it shifted forward one place. **Order 204 slid into an already-skipped position and was missed.**

Today's source amounts are 21, 12, 13, 100, 15 and 16. The source has 6 rows totalling 177. The copy has 6 rows totalling 87, because 204 still shows 10. A row count would report that all is well.

A keyset cursor saves *values from a row*, not a position, so rows leaving the front of the line do not shift it.

#### The loop

```mermaid
flowchart TD
    A["Read saved cursor from destination"] --> B["Read one small batch from source, after the cursor"]
    B --> C{"Any rows?"}
    C -- "No" --> D["Stop until the next run"]
    C -- "Yes" --> E["One destination transaction: write rows and new cursor"]
    E --> B
```

#### Worked example

`setup.py` creates a practice source and destination. Run it once.

```python
import sqlite3

source = sqlite3.connect("source.db")
source.executescript("""
DROP TABLE IF EXISTS orders;
CREATE TABLE orders (id INTEGER PRIMARY KEY, amount INTEGER NOT NULL,
                     updated_at TEXT NOT NULL);
CREATE INDEX orders_poll_idx ON orders (updated_at, id);
""")
rows = [(101, 50, "01"), (102, 20, "03"), (103, 70, "05"), (104, 40, "05"),
        (105, 90, "05"), (106, 10, "05"), (107, 30, "08"), (108, 60, "09")]
with source:
    source.executemany("INSERT INTO orders VALUES (?, ?, ?)",
                       [(i, a, f"2026-12-26T09:00:{s}Z") for i, a, s in rows])

dest = sqlite3.connect("warehouse.db")
dest.executescript("""
DROP TABLE IF EXISTS orders_copy;
DROP TABLE IF EXISTS poll_cursor;
CREATE TABLE orders_copy (id INTEGER PRIMARY KEY, amount INTEGER NOT NULL,
                          updated_at TEXT NOT NULL);
CREATE TABLE poll_cursor (source_table TEXT PRIMARY KEY,
                          last_updated_at TEXT NOT NULL,
                          last_id INTEGER NOT NULL);
""")
```

`poll.py` is the poller.

```python
import sqlite3

BATCH_SIZE = 3
START = ("1970-01-01T00:00:00Z", 0)   # sorts before every real row

def read_cursor(dest):
    row = dest.execute(
        "SELECT last_updated_at, last_id FROM poll_cursor "
        "WHERE source_table = 'orders'").fetchone()
    return row if row else START      # first run has no bookmark

def read_batch(source, cursor):
    return source.execute(
        "SELECT id, amount, updated_at FROM orders "
        "WHERE (updated_at, id) > (?, ?) "   # strictly after the bookmark
        "ORDER BY updated_at, id "           # same columns, same order
        "LIMIT ?",                           # small batch
        (cursor[0], cursor[1], BATCH_SIZE)).fetchall()

def write_batch(dest, rows):
    last_id, _, last_updated_at = rows[-1]   # bookmark = last row received
    with dest:   # one transaction: commit both writes, or neither
        dest.executemany(
            "INSERT OR REPLACE INTO orders_copy VALUES (?, ?, ?)", rows)
        dest.execute(
            "INSERT OR REPLACE INTO poll_cursor VALUES ('orders', ?, ?)",
            (last_updated_at, last_id))
    return (last_updated_at, last_id)

def poll(source, dest):
    cursor = read_cursor(dest)
    while True:
        rows = read_batch(source, cursor)
        if not rows:
            break
        cursor = write_batch(dest, rows)
        print([r[0] for r in rows], "-> cursor", cursor)

poll(sqlite3.connect("source.db"), sqlite3.connect("warehouse.db"))
```

#### The reason behind each choice

- **`INSERT OR REPLACE`** adds a new row, or replaces the row with the same primary key. A changed order therefore updates its copy.
- **Rows and cursor share one transaction.** If the cursor were committed first and the script crashed, the next run would start after rows you never stored. Atomicity rules that out.
- **The cursor lives in the destination** so that it can share that transaction.
- **`fetchall()` finishes each read before the write starts.** With Python's `sqlite3` defaults, these `SELECT`s leave no transaction open between batches.
- **The index on `(updated_at, id)`** matches the query. The database can seek to the bookmark and read forward. Putting `EXPLAIN QUERY PLAN` before the query should report a `SEARCH` using `orders_poll_idx`, not a scan of the whole table.

#### Trace the cursor

First run:

| Batch | Cursor before | Rows returned | Cursor after |
| --- | --- | --- | --- |
| 1 | start | 101, 102, 103 | `(:05, 103)` |
| 2 | `(:05, 103)` | 104, 105, 106 | `(:05, 106)` |
| 3 | `(:05, 106)` | 107, 108 | `(:09, 108)` |
| 4 | `(:09, 108)` | none | loop stops |

The copy now has 8 rows totalling 370. You can check this with `SELECT COUNT(*), SUM(amount) FROM orders_copy`.

Run `poll.py` again and it prints nothing, because it resumed from the saved bookmark. Now run this as `change.py`, then poll once more:

```python
import sqlite3

source = sqlite3.connect("source.db")
with source:
    source.execute("UPDATE orders SET amount = 25, "
                   "updated_at = '2026-12-26T09:00:12Z' WHERE id = 102")
```

The poller reads only order 102 and moves to `(:12, 102)`. The copy still has 8 rows, now totalling 375.

### Faded Example

A `shipments` table needs the same treatment. Times are 10:00 on one day.

| id | 7 | 3 | 9 | 12 | 5 |
| --- | --- | --- | --- | --- | --- |
| status | packed | shipped | packed | shipped | delivered |
| updated_at | :00 | :02 | :02 | :02 | :04 |

The saved cursor is `(:00, 7)` and the batch size is **2**.

> [!question] Fill the gaps
>
> 
>
```python
def read_batch(source, cursor):
    return source.execute(
        "SELECT id, status, updated_at FROM shipments "
        "WHERE ______ "        # (A)
        "ORDER BY ______ "     # (B)
        "LIMIT 2",
        (cursor[0], cursor[1])).fetchall()

def write_batch(dest, rows):
    new_cursor = ______        # (C) a (time, id) pair
    ______:                    # (D) one transaction
        dest.executemany(
            "INSERT OR REPLACE INTO shipments_copy VALUES (?, ?, ?)", rows)
        dest.execute(
            "INSERT OR REPLACE INTO poll_cursor VALUES ('shipments', ?, ?)",
            new_cursor)
    return new_cursor
```
>
> (E) List the rows and the cursor for every batch.

> [!check]- Answer & Why
>
> - **(A)** `(updated_at, id) > (?, ?)`. It is strictly greater, so the bookmarked row is not fetched again, while its same-time neighbours with larger ids are kept.
> - **(B)** `updated_at, id`. The order must match the comparison.
> - **(C)** `(rows[-1][2], rows[-1][0])`. Columns come back as `id, status, updated_at`, but the cursor is `(time, id)`.
> - **(D)** `with dest`. The rows and the bookmark commit together or not at all.
> - **(E)**
>
| Batch | Rows | Cursor after |
| --- | --- | --- |
| 1 | 3, 9 | `(:02, 9)` |
| 2 | 12, 5 | `(:04, 5)` |
| 3 | none | unchanged |
>
> Shipment 5 has a smaller id than 12 but comes later, because time is compared first. A common slip is to save the largest id in the batch (12) with the latest time (`:04`). Both cursor values must come from the **same row**, the last one.

### Boundary Conditions & Failure Modes

This poller is correct only under certain conditions.

| Condition that breaks it | What happens | What to do |
| --- | --- | --- |
| Some code changes a row without setting `updated_at` | The change is invisible | Enforce it in the database, for example with a *trigger* (code the database runs automatically on a change) |
| `updated_at` can be null | The comparison is never true, so the row is never returned | Declare it required (`NOT NULL`) |
| Text times use mixed formats or time zones | Text sorting no longer matches time order | Store one fixed UTC format, or a real timestamp type |
| The tie-breaker is not unique | Rows sharing the whole cursor value can be skipped | Use the full primary key |
| A new change sorts at or before the cursor | The poller does not see it. With whole-second times, this includes a second change to an already-read row in the cursor's current second, when its id is not above the saved id | Use finer times. This unit assumes new changes sort *after* the cursor, and later units test that assumption |
| A row is removed with `DELETE` | No query returns it, so the copy keeps it | This poller cannot detect it. The next unit is an incident about this |

**Keeping the source safe**

- **No suitable index:** each batch may scan and sort the whole table. A small `LIMIT` limits the rows returned, not necessarily the rows examined.
- **Adding the index to a busy table:** this has its own cost. In PostgreSQL, plain `CREATE INDEX` blocks writes while it builds, and `CREATE INDEX CONCURRENTLY` avoids that.
- **Transactions left open:** some drivers, including `psycopg` for PostgreSQL, open a transaction at your first `SELECT` unless autocommit is on. End it after each batch.
- **Batch size:** 3 is for tracing by hand. Real jobs often start in the hundreds or thousands, then adjust after measuring query time and effect on writers. A short pause between batches gives the source more room.

**Portability.** Not every database accepts `(a, b) > (?, ?)`; SQL Server does not. The expanded form means the same thing, with parameters `(time, time, id)`:

```sql
WHERE updated_at > ? OR (updated_at = ? AND id > ?)
```

Check the query plan, because a database may use the index less well with this form.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] Problem 1: Support tickets  
> The table is `tickets(ticket_no INTEGER PRIMARY KEY, status TEXT NOT NULL, last_modified TEXT NOT NULL)`. Times are 08:00 on one day.
>
| ticket_no | 41 | 44 | 47 | 52 | 58 |
| --- | --- | --- | --- | --- | --- |
| last_modified | :10 | :07 | :10 | :10 | :12 |
>
> The saved cursor is `(:07, 44)` and the batch size is 2.
>
> 1. Write the index and the batch query.
> 2. Trace the rows and cursor until the loop stops.
> 3. Ticket 41 then changes at `:15`. What does the next run read?
> 4. What would a time-only cursor with `>` have lost in step 2?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```sql
CREATE INDEX tickets_poll_idx ON tickets (last_modified, ticket_no);

SELECT ticket_no, status, last_modified FROM tickets
WHERE (last_modified, ticket_no) > (?, ?)
ORDER BY last_modified, ticket_no
LIMIT 2;
```
>
> The index, comparison and sort all use the same two columns in the same order.
>
> **2.**
>
| Batch | Rows | Cursor after |
| --- | --- | --- |
| 1 | 41, 47 | `(:10, 47)` |
| 2 | 52, 58 | `(:12, 58)` |
| 3 | none | unchanged |
>
> Ticket 44 is not read because it *is* the bookmarked row.
>
> **3.** Only ticket 41, and the cursor becomes `(:15, 41)`. Its new time sorts after the bookmark even though its number is small.
>
> **4.** Ticket 52. The time-only cursor would save `:10` after batch 1, and `> :10` would jump to 58.

> [!question] Problem 2 (transfer): A two-column key  
> `order_lines` has the primary key `(order_id, line_no)`. A bulk change gave these rows the same `updated_at`: `(900,1)`, `(900,2)`, `(900,3)`, `(901,1)`. A colleague uses the cursor `(updated_at, order_id)` with batch size 2. What goes wrong, and how do you fix it?

> [!check]- Answer & Why  
> Batch 1 returns `(900,1)` and `(900,2)`, saving `(time, 900)`. The next query asks for pairs after `(time, 900)`, so it returns only `(901,1)`. **Line `(900,3)` is skipped**, because `order_id` alone is not unique and cannot break every tie.
>
> Use the whole primary key:
>
> 
>
```sql
SELECT order_id, line_no, updated_at FROM order_lines
WHERE (updated_at, order_id, line_no) > (?, ?, ?)
ORDER BY updated_at, order_id, line_no
LIMIT 2;
```
>
> Also index those three columns, save all three in the cursor table, and give the copy the primary key `(order_id, line_no)`. The idea carries over unchanged: **the cursor must identify one exact row in the sort order.**

### Retention Anchors

**Decision triggers**

| When you see | Think |
| --- | --- |
| "Copy only what changed" | A cursor on the update time, if every write sets it |
| "Many rows can share a timestamp" | Add the unique key as tie-breaker |
| "Page through data that is changing" | Keyset, not `OFFSET` |
| "The source is a live OLTP database" | Matching index, small batches, short transactions |

**Rules that must always hold**

1. `WHERE`, `ORDER BY`, the index and the saved cursor use the same columns in the same order.
2. The last of those columns makes each position unique.
3. The cursor values come from the last row of the batch.
4. Rows and cursor are committed together.

**Error traps**

- `>` on time alone skips tied rows.
- `>=` on time alone can loop forever.
- `OFFSET` can skip rows when earlier rows move.
- A matching row count does not show that the values are right.
- A working poller is not proof that it sees every kind of change. Removed rows are the next incident.
