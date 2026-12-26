## Python Meets the Database: Parameters and JSON

### Advance Organizer

**Goal.** You will write a script that reads rows inside a transaction, writes them to a file with one record per line, and loads them back with the same values.

**What you already have:**

- **Transactions (ch00.it04):** `COMMIT` keeps a group of changes, and `ROLLBACK` discards them as a group.
- **Scripts (ch00.it06):** you can write functions, catch errors with `try`/`except`, and run a file from a terminal.

**When to use this procedure:** whenever a program has to take rows out of a database, hand them over as a file, and put them into a database again.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Connection and cursor** | The connection is an open line from your script to the database. A cursor is the object you use on that line to send a command and collect its results. |
| **Parameterized query** | A command with blank slots, where the values travel separately from the command text. |
| **JSON serialization and parsing** | **JSON** is a plain-text way of writing data. *Serialization* turns a Python value into that text. *Parsing* turns the text back into a Python value. |

This unit uses **SQLite**, a small database kept in a single file. Python includes it, so there is nothing to install.

> [!question] Entry Prediction  
> A script looks up a customer's orders by gluing the name into the command. The `f"..."` form, called an *f-string*, drops the value of `name` into the text where `{name}` appears.
>
> 
>
```python
query = f"SELECT order_id FROM orders WHERE customer = '{name}'"
```
>
> The table holds three orders, one of them for `Liam O'Brien`. What happens when `name` is:
>
> 1. `Liam O'Brien`
> 2. `x' OR '1'='1`

> [!check]- Answer & Why
>
> 1. **The script crashes** with `near "Brien": syntax error`. The apostrophe in the name ends the quoted text early, so the database reads `Brien` as part of the command.
> 2. **All three orders come back.** The command becomes `... WHERE customer = 'x' OR '1'='1'`. Since `'1'='1'` is always true, every row matches.
>
> The database receives one string and cannot tell which characters you wrote and which arrived inside the data. This is called **SQL injection**.
>
> "It is only an internal tool" does not help. `O'Brien` is an ordinary customer, not an attacker.

### Conceptual Why + Worked Example

#### Why placeholders work

```python
cur.execute("SELECT order_id FROM orders WHERE customer = ?", (name,))
```

The `?` is a **placeholder**. The command text and the value are handed over separately, so the value is only ever treated as a value. An apostrophe is just a character in a name.

The `(name,)` part is a **tuple**, which is a fixed list written with round brackets. The trailing comma is what makes a one-item tuple.

#### Why a file format needs care

A file holds only text. JSON can write text, numbers, true/false, an empty value, lists, and dictionaries. It has **no type for an exact decimal and none for a date and time**.

Python's `Decimal` type does exact decimal arithmetic, which money needs. Its `datetime` type holds a date and clock time. Python's `json` module refuses both with a `TypeError`. You must choose how to write them as text, then reverse that choice when reading.

```mermaid
flowchart LR
    A[("shop.db")] -->|"cursor reads rows inside a transaction"| B["Python values: Decimal, datetime"]
    B -->|"serialize: exact values become strings"| C["orders.jsonl: one JSON object per line"]
    C -->|"parse, then convert strings back"| D["Python values: Decimal, datetime"]
    D -->|"parameterized INSERT, then COMMIT"| E[("copy.db")]
```

A file with one JSON object per line is called **JSON Lines** (`.jsonl`). Your script can read it one line at a time, and a damaged line can be located by its line number.

#### Step 0: make a small database

Save this as `make_shop.py`. An `import` line makes one of Python's built-in toolboxes available.

```python
import sqlite3

con = sqlite3.connect("shop.db", isolation_level=None)   # open the connection
cur = con.cursor()                                       # get a cursor

orders = [
    (101, "Ana Reyes", "19.99", "2026-03-01 09:15:00"),
    (102, "Liam O'Brien", "0.10", "2026-03-01 17:40:00"),
    (103, "Mei Tan", "0.20", "2026-03-02 08:05:00"),
]

cur.execute("BEGIN")                                     # start a transaction
cur.execute("DROP TABLE IF EXISTS orders")               # start clean on reruns
cur.execute("""CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer TEXT,
    amount TEXT,
    placed_at TEXT)""")
cur.executemany("INSERT INTO orders VALUES (?, ?, ?, ?)", orders)
cur.execute("COMMIT")
con.close()
print("shop.db ready")
```

- `isolation_level=None` tells Python not to start transactions on its own. You write `BEGIN` and `COMMIT` yourself, so you can see where each transaction starts and ends.
- `executemany` runs the same command once for each tuple in the list.
- Triple quotes `"""` let a string span several lines.
- SQLite has no exact decimal column type, so `amount` is stored as `TEXT`. Dates and times are stored as text here too.

#### Step 1: read and write out

Save this as `export_orders.py`.

```python
import json
import sqlite3
from datetime import datetime
from decimal import Decimal

def to_record(row):
    order_id, customer, amount_text, placed_text = row    # unpack the four columns
    amount = Decimal(amount_text)                         # stops on a bad amount
    placed_at = datetime.fromisoformat(placed_text)       # stops on a bad date
    return {
        "order_id": order_id,
        "customer": customer,
        "amount": str(amount),                            # exact digits, as text
        "placed_at": placed_at.isoformat(),               # standard date-time text
    }

con = sqlite3.connect("shop.db", isolation_level=None)
cur = con.cursor()
try:
    cur.execute("BEGIN")
    cur.execute("SELECT COUNT(*) FROM orders WHERE placed_at >= ?",
                ("2026-03-01",))
    expected = cur.fetchone()[0]                          # first column of one row
    cur.execute("""SELECT order_id, customer, amount, placed_at
                   FROM orders WHERE placed_at >= ?
                   ORDER BY order_id""", ("2026-03-01",))
    rows = cur.fetchall()                                 # list of tuples
    cur.execute("COMMIT")                                 # reading is finished
except sqlite3.Error:
    if con.in_transaction:
        cur.execute("ROLLBACK")
    raise                                                 # still report the error
finally:
    con.close()                                           # runs either way

with open("orders.jsonl", "w", encoding="utf-8") as f:
    for row in rows:
        f.write(json.dumps(to_record(row)) + "\n")

print(f"expected {expected}, wrote {len(rows)}")
```

**Why it is built this way:**

- **Two reads, one transaction.** The count and the rows describe the same state of the database, even if another program is trying to change it.
- **Commit before writing the file.** The rows are already in Python's memory, so the transaction can stay short. This suits small results; a very large result would need reading in batches.
- **`json.dumps`** turns one dictionary into one string. `"\n"` adds the line break.
- **`open(..., "w")`** creates the file or replaces its old contents. The `with` block closes it for you.

#### Step 2: load it back

Save this as `load_orders.py`.

```python
import json
import sqlite3
from datetime import datetime
from decimal import Decimal

records = []
with open("orders.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        record = json.loads(line)                         # text -> dictionary
        record["amount"] = Decimal(record["amount"])      # text -> exact decimal
        record["placed_at"] = datetime.fromisoformat(record["placed_at"])
        records.append(record)

con = sqlite3.connect("copy.db", isolation_level=None)
cur = con.cursor()
try:
    cur.execute("BEGIN")
    cur.execute("""CREATE TABLE IF NOT EXISTS orders (
        order_id INTEGER PRIMARY KEY,
        customer TEXT,
        amount TEXT,
        placed_at TEXT)""")
    for r in records:
        cur.execute("INSERT INTO orders VALUES (?, ?, ?, ?)",
                    (r["order_id"], r["customer"], str(r["amount"]),
                     r["placed_at"].isoformat(sep=" ")))
    cur.execute("COMMIT")
    print(f"loaded {len(records)}")
except sqlite3.IntegrityError as error:                   # a rule was broken
    cur.execute("ROLLBACK")
    print(f"load refused: {error}")

cur.execute("SELECT amount FROM orders")
total = sum(Decimal(row[0]) for row in cur.fetchall())    # add every amount
cur.execute("SELECT COUNT(*) FROM orders")
print(f"rows {cur.fetchone()[0]}, total {total}")
con.close()
```

The whole file is read and converted **before** the database is touched. A broken line therefore stops the script before anything is inserted.

#### Run it, then run the load again

Run these in your terminal (some computers use `python3` instead of `python`):

```text
python make_shop.py
python export_orders.py
python load_orders.py
python load_orders.py
```

The output:

```text
shop.db ready
expected 3, wrote 3
loaded 3
rows 3, total 20.29
load refused: UNIQUE constraint failed: orders.order_id
rows 3, total 20.29
```

The last load is a **retry**: the same file sent twice, as happens when someone is unsure the first attempt worked. The primary key rejects the repeated `order_id`, and `ROLLBACK` discards that whole attempt.

Without the primary key, the retry would succeed, leaving 6 rows and a total of `40.58`: revenue doubled. A file does not remember that it was already loaded. The destination must have a rule that catches repeats.

### Faded Example

Fill the five blanks. The goal is to copy one customer's orders to a file, read them back, and double each amount exactly.

```python
import json
import sqlite3
from decimal import Decimal

con = sqlite3.connect("shop.db", isolation_level=None)
cur = con.cursor()
name = "Liam O'Brien"

cur.execute("BEGIN")
cur.execute("SELECT order_id, amount FROM orders WHERE customer = __(1)__", __(2)__)
rows = cur.fetchall()
cur.execute(__(3)__)
con.close()

with open("one_customer.jsonl", "w", encoding="utf-8") as f:
    for order_id, amount in rows:
        record = {"order_id": order_id, "amount": amount}
        f.write(__(4)__ + "\n")

with open("one_customer.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        record = __(5)__
        print(record["order_id"], Decimal(record["amount"]) * 2)
```

> [!question] Complete the script  
> What goes in blanks 1 to 5, and what does the script print?

> [!check]- Answer & Why
>
> 1. `?` marks the slot for the value. Put no quotes around it.
> 2. `(name,)` supplies the values as a tuple. Writing just `name` fails, because Python treats each character of the string as a separate value.
> 3. `"COMMIT"` ends the transaction once the rows are collected.
> 4. `json.dumps(record)` turns the dictionary into text. `amount` is already a string here, because the column is `TEXT`.
> 5. `json.loads(line)` turns one line back into a dictionary.
>
> It prints `102 0.20`. The `Decimal(...)` conversion matters: multiplying the string `"0.10"` by 2 would give `"0.100.10"`.

### Boundary Conditions & Failure Modes

#### The check that passed while money vanished

Someone meets the `TypeError` for decimals and "fixes" it by writing the amount as an ordinary number. The receiving script then converts it to whole cents:

```python
amount = json.loads(line)["amount"]    # 19.99, now a float
cents = int(amount * 100)
```

A **float** is Python's ordinary decimal-point number. It stores most decimal fractions only approximately.

> [!question] What does the row-count check report?  
> Three orders go in and three come out. Is `19.99` now `1999` cents?

> [!check]- Answer & Why  
> The count check passes, 3 = 3, but `19.99` becomes **1998** cents. The multiplication gives a value slightly below 1999, and `int` chops off the fraction. No error appears.
>
> A row count tells you how many records arrived, not whether their contents are right. Compare the values themselves. For money, keep the digits as a string in JSON and convert to `Decimal`.

#### What a round trip through JSON changes

| You write | You read back | What to do |
| --- | --- | --- |
| `Decimal`, `datetime` | `TypeError` when writing | Convert to strings yourself, convert back after parsing |
| A float | A float, still approximate | Do not use floats for money |
| A tuple | A list | Convert back if it matters |
| A dictionary with key `1` | A dictionary with key `"1"` | Expect text keys |

JSON does not record that a string used to be a decimal or a date. The program reading the file has to know.

#### Other places the procedure stops protecting you

- **Table and column names cannot be placeholders.** `SELECT * FROM ?` is a syntax error. If a name must vary, pick it from a short list written in your own code.
- **`ROLLBACK` does not undo file writing.** A crash halfway through can leave a partial `orders.jsonl`. Treat a file from a failed run as unfinished and run the export again.
- **The file is a picture of one moment.** If an order is deleted afterwards, the old file still contains it. A new file simply leaves it out, with no line saying "deleted". Adding these files into an existing copy would not remove the order there.
- **A primary key catches repeated IDs only.** On a retry, this script refuses the whole file, including any new rows in it. It also does not update rows that changed.
- **The meaning of a field can change.** A missing field name raises an error. A changed meaning, such as cents where there used to be whole currency units, can load without complaint.

### Exit Check (Unassisted Problem & Transfer)

First create the practice database by running this as `make_pay.py`:

```python
import sqlite3

con = sqlite3.connect("pay.db", isolation_level=None)
cur = con.cursor()
cur.execute("BEGIN")
cur.execute("DROP TABLE IF EXISTS payments")
cur.execute("""CREATE TABLE payments (
    payment_id INTEGER PRIMARY KEY, order_id INTEGER,
    amount TEXT, paid_at TEXT)""")
cur.executemany("INSERT INTO payments VALUES (?, ?, ?, ?)", [
    (1, 101, "10.00", "2026-03-01 09:20:00"),
    (2, 101, "9.99", "2026-03-03 11:00:00"),
    (3, 102, "0.10", "2026-03-01 17:45:00")])
cur.execute("COMMIT")
con.close()
```

> [!question] Unassisted problem  
> Without copying the earlier scripts, write one script that:
>
> 1. Reads all payments for order `101` inside a transaction, using a placeholder.
> 2. Writes them to `payments.jsonl`, one object per line.
> 3. Loads them into `backup.db`, so that running the script twice cannot create duplicates.
> 4. Checks that the **values** in the copy match the original.

> [!check]- Answer & Why
>
> 
>
```python
import json
import sqlite3
from datetime import datetime
from decimal import Decimal

wanted = 101
query = """SELECT payment_id, order_id, amount, paid_at
           FROM payments WHERE order_id = ? ORDER BY payment_id"""

con = sqlite3.connect("pay.db", isolation_level=None)
cur = con.cursor()
cur.execute("BEGIN")
cur.execute(query, (wanted,))
original = cur.fetchall()
cur.execute("COMMIT")
con.close()

with open("payments.jsonl", "w", encoding="utf-8") as f:
    for payment_id, order_id, amount, paid_at in original:
        record = {
            "payment_id": payment_id,
            "order_id": order_id,
            "amount": str(Decimal(amount)),
            "paid_at": datetime.fromisoformat(paid_at).isoformat(),
        }
        f.write(json.dumps(record) + "\n")

rows = []
with open("payments.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        r = json.loads(line)
        paid_at = datetime.fromisoformat(r["paid_at"])
        rows.append((r["payment_id"], r["order_id"],
                     str(Decimal(r["amount"])), paid_at.isoformat(sep=" ")))

con = sqlite3.connect("backup.db", isolation_level=None)
cur = con.cursor()
try:
    cur.execute("BEGIN")
    cur.execute("""CREATE TABLE IF NOT EXISTS payments (
        payment_id INTEGER PRIMARY KEY, order_id INTEGER,
        amount TEXT, paid_at TEXT)""")
    cur.executemany("INSERT INTO payments VALUES (?, ?, ?, ?)", rows)
    cur.execute("COMMIT")
except sqlite3.IntegrityError as error:
    cur.execute("ROLLBACK")
    print("load refused:", error)

cur.execute(query, (wanted,))
if cur.fetchall() == original:
    print("values match")
else:
    print("MISMATCH")
con.close()
```
>
> The first run prints `values match`. The second prints `load refused: ...` and then `values match`.
>
> **Why it passes:** the placeholder keeps the value out of the command text, the primary key stops repeats, and the final comparison checks every column of every selected row. A count of 2 would not do that.

> [!question] Transfer: a new situation  
> A colleague changes the program that writes `payments.jsonl`. It now writes `"amount": "999"`, meaning 999 cents, where it used to write `"9.99"`. Your loading code is unchanged, and `backup.db` starts empty.
>
> Does the load fail? Does a row count notice? How would you catch the problem?

> [!check]- Answer & Why  
> The load **succeeds**, because `"999"` is a valid decimal. The row count also **matches**. The copy now says 999 currency units, 100 times too much.
>
> To catch it, compare amounts with the original database, record by record or at least by total. The writer and reader of a file must also agree on what each field means. Naming the field `amount_cents` would make the change visible: the old reader would stop on the missing `amount` field instead of accepting a wrong number.

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| A value about to be glued into a command | Use `?` and pass a tuple |
| Several reads that must agree | `BEGIN`, read, `COMMIT` |
| Money going into JSON | Write a string, read it into `Decimal` |
| A date and time going into JSON | Write with `isoformat()`, read with `fromisoformat()` |
| A file that might be loaded twice | Give the destination a primary key |

**Invariants** (things that should always be true)

- Command text is written by you; values travel separately.
- Each line of the file is one complete JSON object.
- What you convert on the way out, you convert back on the way in.
- A matching row count does not prove matching values.

**Common error traps**

- `(name)` is not a tuple; `(name,)` is.
- JSON keeps the text of a date or decimal, not its Python type.
- A transaction covers database changes, not the files your script writes.
