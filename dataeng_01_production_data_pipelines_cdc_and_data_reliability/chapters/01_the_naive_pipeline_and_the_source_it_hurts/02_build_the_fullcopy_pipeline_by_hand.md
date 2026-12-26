## Build the Full-Copy Pipeline by Hand

### Advance Organizer

**Goal.** Write a Python script that copies a shop's `orders` table into a second database, so that anyone reading the copy sees **the whole old version or the whole new version**, never something in between. You will also estimate how long the script will take before you run it on a big table.

**What you already have**

- **One shop, many consumers:** the shop database serves checkout. Dashboards, machine-learning (ML) features and embedding retrieval should read from a separate copy (the **sink**) that a pipeline fills.
- **Python and databases:** `?` placeholders pass values separately from the SQL text, and `json.dumps` turns a dictionary into text.
- **Transactions:** changes made between `BEGIN` and `COMMIT` take effect together, and `ROLLBACK` discards them. Other connections don't see them before the commit.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Extract and load** | Read rows out of the source (extract), then write them into the sink (load). |
| **Full refresh** | Every run replaces the entire copy with a freshly read one. |
| **Atomic publish** | The new copy becomes visible to readers in one all-or-nothing step. |

**When this procedure applies.** Use it when a whole table can be recopied comfortably within the time between runs, and consumers can accept data that is somewhat old.

### Set Up the Lab

This lab uses SQLite through Python's built-in `sqlite3` module, so there is no database server to install. Assume nothing changes `shop.db` while a copy is running.

Save this as `make_lab.py` and run it. Run it again whenever you want a fresh start.

```python
import sqlite3

def build(path, n_orders):
    db = sqlite3.connect(path)
    # A SQLite setting: readers can keep reading while another connection writes
    db.execute("PRAGMA journal_mode=WAL")
    db.execute("DROP TABLE IF EXISTS orders")
    db.execute(
        "CREATE TABLE orders ("
        " order_id INTEGER PRIMARY KEY,"
        " customer_id INTEGER NOT NULL,"
        " total_cents INTEGER NOT NULL)"
    )
    # executemany runs the same statement once for each item in the list
    db.executemany(
        "INSERT INTO orders VALUES (?, ?, ?)",
        [(i, i % 500 + 1, 1000) for i in range(1, n_orders + 1)],
    )
    db.commit()
    db.close()

build("shop.db", 20_000)       # source: the shop right now
build("warehouse.db", 19_000)  # sink: yesterday's copy
```

Every order is worth $10. The old copy totals **$190,000** and a correct new copy totals **$200,000**.

To play the dashboard, save this as `watch.py` and leave it running in a second terminal. It prints a line each time it notices that the data has changed. Press Ctrl+C to stop it.

```python
import sqlite3
import time

db = sqlite3.connect("warehouse.db")
seen = None
while True:
    now = db.execute("SELECT COUNT(*), SUM(total_cents) FROM orders").fetchall()[0]
    if now != seen:
        print(now)
        seen = now
    time.sleep(0.001)
```

> [!question] Entry Prediction  
> A colleague writes this copy job. It empties the copy and refills it, a pattern often called **truncate-then-insert**. Here `isolation_level=None` means each statement commits immediately unless you type `BEGIN`.
>
> 
>
```python
import sqlite3

source = sqlite3.connect("shop.db")
sink = sqlite3.connect("warehouse.db", isolation_level=None)

rows = source.execute(
    "SELECT order_id, customer_id, total_cents FROM orders ORDER BY order_id"
).fetchall()

sink.execute("DELETE FROM orders")   # empty the copy
for row in rows:                     # refill it one row at a time
    sink.execute("INSERT INTO orders VALUES (?, ?, ?)", row)
```
>
> 1. What can the dashboard see while this runs?
> 2. If the script crashes when it reaches order 8,001, what does the dashboard show an hour later?

> [!check]- Answer & Why
>
> 1. It can see an empty table (count `0`, sum `NULL`, meaning "no value"), then a partial table that keeps growing. Each statement commits on its own, so every halfway state is real, published data.
> 2. It shows 8,000 orders and **$80,000**, which is 40% of the true total. The delete and the first 8,000 inserts are already committed. Nothing undoes them, and the damage lasts until a later run succeeds.
>
> To try it, add `if row[0] == 8001: raise RuntimeError("simulated crash")` as the first line inside the loop.

### The Incident on a Timeline

```mermaid
sequenceDiagram
    participant J as Copy job
    participant W as Copied orders table
    participant D as Dashboard
    J->>W: DELETE every row
    D->>W: What is total revenue?
    W-->>D: NULL, the table is empty
    J->>W: INSERT orders 1 to 8000
    Note over J: Job crashes
    D->>W: What is total revenue?
    W-->>D: 80,000 dollars instead of 200,000
```

#### "It's harmless because the job is quick"

Suppose the refill takes only 2 seconds, runs every 5 minutes, and dashboards send 1 query per second.

- Each run exposes about $2 \times 1 = 2$ queries to empty or partial data.
- There are $24 \times 60 / 5 = 288$ runs per day.
- That gives about $288 \times 2 = 576$ wrong answers per day.

Speed makes each bad period shorter, but it does not remove it. A crash can also stretch a 2-second problem into hours, and a growing table makes the refill slower every month.

### Conceptual Why + Worked Example

#### Why the safe version works

Build the new copy somewhere readers are **not looking**. Check it. Then switch over inside one transaction.

A **staging table** is that private workspace. Here it is called `orders_staging`, while readers only query `orders`.

```mermaid
flowchart TD
    S[("Source: shop orders")] -->|"Step 1: extract"| M["Rows in Python memory"]
    M -->|"Step 2: load"| G["orders_staging, hidden from readers"]
    G --> C{"Step 3: does staging match source?"}
    S --> C
    C -->|"No"| F["Raise an error, old orders stays"]
    C -->|"Yes"| P["Step 4: swap tables in one COMMIT"]
    P --> N["Readers see the whole new orders"]
```

#### The complete script

Save this as `copy_orders.py`.

```python
import json
import sqlite3
import time

start = time.perf_counter()  # a stopwatch reading, in seconds

source = sqlite3.connect("shop.db")
# None: Python will not open transactions for us. We type BEGIN and COMMIT.
sink = sqlite3.connect("warehouse.db", isolation_level=None)
sink.execute("PRAGMA journal_mode=WAL")

try:
    # STEP 1: EXTRACT. Name the columns so their order is under your control.
    rows = source.execute(
        "SELECT order_id, customer_id, total_cents FROM orders"
    ).fetchall()
    # Ask the source separately what a correct copy should add up to.
    # COALESCE turns the NULL sum of an empty table into 0.
    expected = source.execute(
        "SELECT COUNT(*), COALESCE(SUM(total_cents), 0) FROM orders"
    ).fetchone()

    # STEP 2: LOAD into staging. Readers never query this table.
    sink.execute("BEGIN")
    sink.execute("DROP TABLE IF EXISTS orders_staging")  # clear old leftovers
    sink.execute(
        "CREATE TABLE orders_staging ("
        " order_id INTEGER PRIMARY KEY,"
        " customer_id INTEGER NOT NULL,"
        " total_cents INTEGER NOT NULL)"
    )
    sink.executemany("INSERT INTO orders_staging VALUES (?, ?, ?)", rows)
    sink.execute("COMMIT")  # one commit, not one per row

    # STEP 3: CHECK before any reader can see the new data.
    actual = sink.execute(
        "SELECT COUNT(*), COALESCE(SUM(total_cents), 0) FROM orders_staging"
    ).fetchone()
    if actual != expected:
        raise RuntimeError(f"staging {actual} does not match source {expected}")

    # STEP 4: ATOMIC PUBLISH. Both changes appear together, or neither does.
    sink.execute("BEGIN")
    sink.execute("DROP TABLE IF EXISTS orders")
    sink.execute("ALTER TABLE orders_staging RENAME TO orders")
    sink.execute("COMMIT")
except Exception:
    if sink.in_transaction:     # True if a BEGIN is still open
        sink.execute("ROLLBACK")
    raise                       # let the failure be seen
finally:
    source.close()
    sink.close()

# STEP 5: REPORT, reached only if nothing above failed.
seconds = time.perf_counter() - start
print(json.dumps({
    "table": "orders",
    "rows": len(rows),
    "seconds": round(seconds, 3),
    "rows_per_second": round(len(rows) / seconds),
}))
```

Reset the lab, start `watch.py`, then run the script. The watcher should print only two states:

```text
(19000, 19000000)
(20000, 20000000)
```

The amounts are in cents. You see the whole old copy, then the whole new one.

> [!question] Crash test  
> You add `raise RuntimeError("crash")` between the `DROP TABLE IF EXISTS orders` line and the `ALTER TABLE` line. The old table has just been dropped. What do readers see?

> [!check]- Answer & Why  
> They still see the complete old table. The drop was never committed, so other connections never saw it, and `ROLLBACK` cancels it. The script then ends with an error. If the whole process were killed instead, SQLite would also discard the uncommitted transaction.

#### "It finished without an error, so the copy is correct"

When a program ends, it hands the terminal a number called its **exit code**. An exit code of `0` usually means only that no unhandled error stopped it.

Suppose you replace `.fetchall()` with `.fetchmany(1000)` and call it once. That is valid Python which returns at most 1,000 rows. Without Step 3, the script would publish 1,000 orders and exit with code `0`. With Step 3, it sees 1,000 against an expected 20,000 and refuses to publish.

The check has limits too:

| Problem | Count check | Count and sum check |
| --- | --- | --- |
| Rows missing | Catches it | Catches it |
| One amount changed from 1000 to 100 | Misses it | Catches it |
| Every order assigned to customer 1 | Misses it | **Misses it** |

A passing check tells you only that the things you compared agree.

### How Long Will It Take?

Start with what a rate means, then rearrange it:

$$
\text{rows per second} = \frac{\text{rows}}{\text{seconds}} \quad\Longrightarrow\quad \text{seconds} = \frac{\text{rows}}{\text{rows per second}}
$$

**Worked numbers (illustrative).** Your report says 20,000 rows took 0.5 s.

1. Rate: $20{,}000 / 0.5 = 40{,}000$ rows per second.
2. For 12,000,000 rows: $12{,}000{,}000 / 40{,}000 = 300$ s, or 5 minutes.

Treat this as an estimate. The rate can change with table size, row width, hardware and other activity, so measure again with a larger sample.

**How old can the data be?** Run the 5-minute job every 15 minutes:

| Time | Event | Readers see data read at about |
| --- | --- | --- |
| 09:00 | Run A starts reading | An earlier run |
| 09:05 | Run A publishes | 09:00 |
| 09:15 | Run B starts reading | 09:00 |
| Just before 09:20 | Run B is about to publish | 09:00, now almost 20 minutes old |

With successful, steady runs, the oldest visible data is about **time between starts + run time**. Atomic publish prevents half-built copies, but it does not make data fresh.

### Faded Example

Now copy a `products` table. First, create the source data:

```python
import sqlite3

db = sqlite3.connect("shop.db")
db.execute("DROP TABLE IF EXISTS products")
db.execute("CREATE TABLE products (product_id INTEGER PRIMARY KEY,"
           " name TEXT NOT NULL, price_cents INTEGER NOT NULL)")
db.execute("INSERT INTO products VALUES (1, 'mug', 900), (2, 'shirt', 2500)")
db.commit()
db.close()
```

> [!question] Fill blanks 1 to 7
>
> 
>
```python
import sqlite3

source = sqlite3.connect("shop.db")
sink = sqlite3.connect("warehouse.db", isolation_level=None)

rows = source.execute(
    "SELECT product_id, name, price_cents FROM products").fetchall()
expected = source.execute(
    "SELECT COUNT(*), COALESCE(SUM(price_cents), 0) FROM products").fetchone()

try:
    sink.execute("BEGIN")
    sink.execute("DROP TABLE IF EXISTS ____")                          # (1)
    sink.execute("CREATE TABLE products_staging (product_id INTEGER"
                 " PRIMARY KEY, name TEXT NOT NULL,"
                 " price_cents INTEGER NOT NULL)")
    sink.executemany("INSERT INTO products_staging VALUES (____)", rows)  # (2)
    sink.execute("COMMIT")

    actual = sink.execute(____).fetchone()                             # (3)
    if ____:                                                           # (4)
        raise RuntimeError("copy does not match source")

    ____                                                   # (5) four statements
except Exception:
    if sink.in_transaction:
        ____                                                           # (6)
    ____                                                               # (7)
```

> [!check]- Answer & Why
>
> 1. `products_staging`. Clear the private workspace only. Writing `products` here would destroy the live copy before the new one is ready.
> 2. `?, ?, ?`. There is one placeholder per column.
> 3. `"SELECT COUNT(*), COALESCE(SUM(price_cents), 0) FROM products_staging"`. Measure staging the same way you measured the source.
> 4. `actual != expected`. A mismatch must stop the run before publishing.
> 5. These four statements, so the drop and rename become visible together:
>
>    
>
   ```python
   sink.execute("BEGIN")
   sink.execute("DROP TABLE IF EXISTS products")
   sink.execute("ALTER TABLE products_staging RENAME TO products")
   sink.execute("COMMIT")
   ```
> 6. `sink.execute("ROLLBACK")`. This discards the unfinished changes.
> 7. `raise`. Without it, the script would swallow the error and could exit with code `0`.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Run time is longer than the schedule gap | A second run starts while the first is working, and both use the same staging table | Allow only one run at a time, and schedule less often |
| Rows do not fit in memory | `fetchall()` can exhaust memory | Call `fetchmany(1000)` in a loop **until it returns an empty list**, loading each group |
| Source is unexpectedly empty | `0` matches `0`, so an empty table is published | If empty is never valid for this table, raise an error on zero rows |
| Source changes during the run | The rows and the check totals may describe different moments | The check may reject a good copy. This simple script relies on a quiet source |
| Dashboard sends two separate queries | A publish can happen between them, mixing old and new answers | Get both answers in one query |
| Two related tables publish separately | New orders may sit beside old customers | Publish both tables in the same transaction |
| A view (a saved query) depends on the table | The drop or rename can fail | Keep the table. In one transaction, delete its rows and insert from staging |

The last remedy is also an atomic publish. Deleting and refilling is safe **when both happen before a single commit**.

**Other databases differ.** In MySQL, `DROP TABLE` normally commits on its own, so the four-statement swap above is not atomic there. Check how your database treats table changes inside transactions.

**The source pays too.** A full refresh reads every row on every run, even if only one order changed. The next unit examines how reading from a shop database can hurt the shop.

### Exit Check (Unassisted Problem & Transfer)

Try these without looking back.

> [!question] 1. Plan a new copy  
> A test run copied 90,000 rows in 3 seconds. Your `order_lines` table has 5,400,000 rows, and the job starts every 10 minutes.
>
> a. Estimate the run time.  
> b. If a delete-then-refill job took that long and committed row by row, for what fraction of each cycle would readers see incomplete data?  
> c. With atomic publish, about how old can the visible data become?  
> d. Write your safe procedure in order, including what happens on failure.

> [!check]- Answer & Why  
> a. The rate is $90{,}000 / 3 = 30{,}000$ rows per second, so the time is $5{,}400{,}000 / 30{,}000 = 180$ s, or 3 minutes. Committing row by row would probably be slower than a test that used one commit, so measure the method you will really run.
>
> b. About $3 / 10 = 30\%$, taking the refill as the full 3 minutes.
>
> c. About $10 + 3 = 13$ minutes.
>
> d. Extract the rows, load them into `order_lines_staging`, check them against the source, then swap inside one transaction. On any error, roll back what is open and re-raise, leaving the old `order_lines` readable. A table this large should be read and loaded in groups.

> [!question] 2. Two green runs, two bad results  
> a. A job runs `BEGIN`, drops `orders`, renames staging, and closes the connection. Someone forgot `COMMIT`. There is no error. What do readers see?
>
> b. The shop software starts storing whole dollars in `total_cents`, although consumers still expect cents. Will your Step 3 check stop it?

> [!check]- Answer & Why  
> a. They keep seeing the **old copy**. Closing the connection discards the uncommitted publish, and Step 3 had already passed. Every later run can repeat this with exit code `0`. Always commit explicitly, and test by reading through a separate connection after the run.
>
> b. No. Source and staging contain the same wrong-unit values, so count and sum agree. The check compares the copy with the source. It cannot tell whether the source still means what consumers expect, and `total_cents INTEGER` accepts both meanings.

> [!question] 3. Transfer: a file instead of a table  
> A nightly job writes features for an ML service:
>
> 
>
```python
with open("features.json", "w") as f:
    json.dump(features, f)
```
>
> The service sometimes reports invalid JSON at night. Explain why, then apply atomic publish.

> [!check]- Answer & Why  
> Opening with `"w"` empties the existing file immediately. A reader can then get an empty or half-written file, and a crash can leave it that way. This is truncate-then-insert without a database.
>
> Write a private file first, check it, then switch names:
>
> 
>
```python
import json
import os

with open("features.json.tmp", "w") as f:
    json.dump(features, f)

with open("features.json.tmp") as f:
    if json.load(f) != features:   # assumes text keys and ordinary JSON values
        raise RuntimeError("feature file does not match")

os.replace("features.json.tmp", "features.json")
```
>
> Keep both files in the same folder. On Linux and macOS with a local disk, `os.replace` switches the name atomically, so a reader opening the file gets the old one or the new one. On Windows the replacement can fail while a reader has the file open, and network file systems may behave differently, so test those setups.

### Retention Anchors

**Decision triggers**

- Small enough table and some delay is acceptable: consider a full refresh.
- Readers can query during the run: you need an atomic publish.
- The table is growing: recompute $\text{seconds} = \text{rows} / \text{rows per second}$.

**Rules that must always hold**

- **Build privately, check, then publish.**
- Readers see the whole old copy or the whole new one.
- A failure before the publish commit leaves the old copy in place.
- Failures end loudly, with a nonzero exit code.

**Error traps**

- "It only takes two seconds." Readers can arrive during those two seconds, and a crash can make the damage last.
- "It exited cleanly." It may have copied too little or never committed.
- "The row counts match." The values or their meaning can still be wrong.
- "Publish was atomic, so data is current." It can still be as old as the schedule gap plus the run time.
