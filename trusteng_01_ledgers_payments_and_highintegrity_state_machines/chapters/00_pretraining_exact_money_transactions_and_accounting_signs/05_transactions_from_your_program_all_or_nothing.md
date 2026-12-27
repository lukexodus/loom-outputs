## Transactions from Your Program: All or Nothing

### Advance Organizer

**Goal.** You will write a function that makes two database writes as one unit. You will also predict what is stored if an error or crash happens on any line.

**What you already have.** From *Reading and Changing Rows with SQL*, you can `INSERT`, `UPDATE`, and read the **rows-affected count** (how many rows a statement changed). You can also write a function in a programming language. This unit uses Python 3.12 or newer and its built-in SQLite database library, `sqlite3`.

**When this procedure applies.** Use it whenever one action needs two or more writes, and saving only some of them would be wrong:

- Moving money: lower one balance and raise another.
- Selling a ticket: create the ticket and take the payment from a stored balance.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| **Connection** | The object your program uses to talk to the database |
| **Transaction** | A group of statements that the database keeps or discards as one unit |
| **Commit** | "Keep all the changes in this transaction" |
| **Rollback** | "Discard all the changes in this transaction" |
| **Atomicity** | All of the transaction's changes are saved, or none are |
| **Durability** | Once a commit has succeeded, its changes survive a later crash |
| **Exception** | Python's error signal: normal lines stop and control jumps to an `except` block, if there is one |
| **Crash** | The program stops dead, and none of its remaining lines run |

---

> [!question] Entry Prediction  
> Ana has 10000 cents and Ben has 2000 cents. This function moves 500 cents. The program crashes at the marked line. `os._exit(1)` kills Python immediately.
>
> 
>
```python
def transfer_naive(conn):
    conn.execute("UPDATE accounts SET balance_minor = balance_minor - 500 WHERE id = 'ana'")
    os._exit(1)   # crash here
    conn.execute("UPDATE accounts SET balance_minor = balance_minor + 500 WHERE id = 'ben'")
```
>
> The connection was opened with `autocommit=True` and no transaction was started. What is stored when you reopen the database? Write down both balances before opening the answer.

> [!check]- Answer & Why  
> **Ana has 9500 and Ben has 2000.** 500 cents have disappeared from the records.
>
> With no transaction started, each statement is its own tiny transaction and is committed as soon as it finishes. The first `UPDATE` was already saved when the crash happened.
>
> Putting two statements in one function does **not** join them. A function is a grouping in your program, and the database never sees it. It only sees statements arriving one at a time.

---

### Conceptual Why + Worked Example

#### Why a transaction fixes this

You tell the database where the unit starts (`BEGIN`) and where it ends (`COMMIT`). Changes made in between are **pending**: your connection can see them, but they are not yet permanently kept.

(svg_diagram) is not needed here; the flow below shows the possible endings.

```mermaid
flowchart TD
    A["No open transaction"] -->|BEGIN| B["Open: changes are pending"]
    B -->|another write| B
    B -->|COMMIT succeeds| C["Saved: all changes kept"]
    B -->|ROLLBACK| D["Discarded: old values remain"]
    B -->|crash before COMMIT| D
    B -->|COMMIT reports an error| E["Not saved: may still be open"]
    E -->|ROLLBACK| D
```

There are two different ways to reach "Discarded":

- **Error:** your program is still running, so **your code** must send `ROLLBACK`.
- **Crash:** your code cannot run, so **the database** ignores or undoes the unfinished changes, at the latest when the file is next opened.

#### Sending values safely: parameterized statements

A **parameterized statement** has `?` placeholders in the SQL text, and the values are passed separately.

```python
# UNSAFE: the value is glued into the SQL text
conn.execute("UPDATE accounts SET balance_minor = 0 WHERE id = '" + account_id + "'")

# SAFE: the value travels separately from the SQL text
conn.execute("UPDATE accounts SET balance_minor = 0 WHERE id = ?", (account_id,))
```

If `account_id` is the text `x' OR '1'='1`, the unsafe line matches **every** row and empties every account. This attack is called **SQL injection**. The safe line looks for an account literally named that, and finds none.

A transaction does not protect you here: it would faithfully commit the damage. Note that `(account_id,)` needs its comma, which makes it a one-item list of values (a Python *tuple*). Placeholders stand for values only, not table or column names.

#### Worked example: a transfer

First, the setup. Amounts are whole **minor units** (cents) paired with a currency code, never floating-point numbers.

```python
import sqlite3

def setup(path="wallets.db"):
    # autocommit=True: transactions start only when we say BEGIN
    conn = sqlite3.connect(path, autocommit=True)
    conn.execute("DROP TABLE IF EXISTS accounts")
    # STRICT makes SQLite refuse wrong types, such as 2.5 in an INTEGER column
    conn.execute("""CREATE TABLE accounts (
        id TEXT PRIMARY KEY,
        currency TEXT NOT NULL,
        balance_minor INTEGER NOT NULL CHECK (balance_minor >= 0)
    ) STRICT""")
    conn.execute("INSERT INTO accounts VALUES (?, ?, ?)", ("ana", "USD", 10000))
    conn.execute("INSERT INTO accounts VALUES (?, ?, ?)", ("ben", "USD", 2000))
    return conn
```

A changeable balance column is used here only because it is the smallest two-write example. It is **not** a sufficient design for real money, and later chapters replace it.

Now the function. The letters mark lines we will analyze.

```python
def transfer(conn, from_id, to_id, amount_minor, currency):
    # 1. Reject bad input before touching the database.
    #    A negative amount would move money backwards.
    if type(amount_minor) is not int or amount_minor <= 0:
        raise ValueError("amount must be a positive whole number")

    conn.execute("BEGIN")                                       # A
    try:
        out = conn.execute(                                     # B
            "UPDATE accounts SET balance_minor = balance_minor - ? "
            "WHERE id = ? AND currency = ?",
            (amount_minor, from_id, currency))
        if out.rowcount != 1:                                   # C
            raise ValueError("sender not found in this currency")

        into = conn.execute(                                    # D
            "UPDATE accounts SET balance_minor = balance_minor + ? "
            "WHERE id = ? AND currency = ?",
            (amount_minor, to_id, currency))
        if into.rowcount != 1:                                  # E
            raise ValueError("receiver not found in this currency")

        conn.execute("COMMIT")                                  # F
    except BaseException:                 # any exception, including Ctrl+C
        if conn.in_transaction:           # is a transaction still open?
            conn.execute("ROLLBACK")
        raise                             # pass the same error to the caller
```

**Why each step is there**

| Step | Reason |
| --- | --- |
| `BEGIN` before the first write | Both writes must belong to the same unit |
| Check `rowcount` | An `UPDATE` matching zero rows is **not** a database error |
| `COMMIT` inside `try` | A failing commit must be handled too |
| `in_transaction` | Some serious errors make SQLite roll back by itself, and a second `ROLLBACK` would raise a new error that distracts from the first |
| `raise` | The caller must not believe the transfer worked |

#### Predicting the stored state

For `transfer(conn, "ana", "ben", 500, "USD")`:

| Failure happens | Stored (Ana, Ben) | Why |
| --- | --- | --- |
| Before A | 10000, 2000 | Nothing has been written |
| Between A and F, as an exception | 10000, 2000 | Your `except` block rolls back |
| Between A and F, as a crash | 10000, 2000 | The database discards unfinished work |
| F raises an error, and your handler runs | 10000, 2000 | The commit did not happen; the handler cleans up |
| Crash **during** F | 10000, 2000 **or** 9500, 2500 | Read the database to learn which; never a half result |
| After F returns successfully | 9500, 2500 | Durability: a later failure does not undo it |

Two refused requests are worth tracing:

- **Too much money** (20000 cents): line B breaks the `CHECK` rule and raises an exception. Nothing changes.
- **Typo** (`"bne"` as receiver): B succeeds and D changes zero rows without complaint. Line E raises, so B is undone. Without E, the commit would lose the money.

**Try the crash yourself.** Temporarily add `import os; os._exit(1)` just before line D, then run `transfer`. In a **separate** script, read the file:

```python
import sqlite3
conn = sqlite3.connect("wallets.db", autocommit=True)
print(conn.execute("SELECT id, balance_minor FROM accounts ORDER BY id").fetchall())
# [('ana', 10000), ('ben', 2000)]
```

---

### Faded Example

Now sell a ticket. The function must create a ticket row **and** take the price from the buyer. The extra table is:

```sql
CREATE TABLE tickets (id TEXT PRIMARY KEY, owner_id TEXT NOT NULL) STRICT
```

> [!question] Fill blanks ① to ⑤
>
> 
>
```python
def buy_ticket(conn, ticket_id, buyer_id, price_minor, currency):
    if type(price_minor) is not int or price_minor <= 0:
        raise ValueError("bad price")
    ________①________
    try:
        conn.execute("INSERT INTO tickets (id, owner_id) VALUES (?, ?)",
                     ________②________)
        paid = conn.execute(
            "UPDATE accounts SET balance_minor = balance_minor - ? "
            "WHERE id = ? AND currency = ?",
            (price_minor, buyer_id, currency))
        if ________③________:
            raise ValueError("buyer not found in this currency")
        ________④________
    except BaseException:
        if conn.in_transaction:
            ________⑤________
        raise
```
>
> Then predict: the buyer has 300 cents and the price is 500 cents. Is there a ticket afterwards?

> [!check]- Answer & Why
>
> 1. `conn.execute("BEGIN")`: it must come before the **first** write, or the ticket is saved on its own.
> 2. `(ticket_id, buyer_id)`: the values travel separately, in the same order as the placeholders.
> 3. `paid.rowcount != 1`: a missing buyer changes zero rows silently, which would give away a free ticket.
> 4. `conn.execute("COMMIT")`: only now are both changes kept.
> 5. `conn.execute("ROLLBACK")`: discards the pending ticket.
>
> **With 300 cents, there is no ticket.** The `INSERT` succeeds and is pending. The `UPDATE` then breaks `CHECK (balance_minor >= 0)`, the handler rolls back, and the pending ticket is discarded. The balance stays at 300.

---

### Boundary Conditions & Failure Modes

#### An error does not necessarily end the transaction

In SQLite, a broken `CHECK` or duplicate key normally undoes **only the failing statement**. Earlier writes stay pending and the transaction stays open. If you catch the error and then commit, you save half the work.

Other databases behave differently. PostgreSQL, for example, refuses further work in a transaction after an error until you roll back. The safe habit is the same: **after any error, roll back.**

#### COMMIT can fail

A commit is a request, and the database can refuse or fail to complete it, for example when the disk is full.

You can trigger a refusal on purpose. A *foreign key* normally gets checked at each statement. A **deferred** foreign key is checked at commit time instead.

```python
import sqlite3
conn = sqlite3.connect(":memory:", autocommit=True)   # temporary database
conn.execute("PRAGMA foreign_keys = ON")              # SQLite setting: enforce foreign keys
conn.execute("CREATE TABLE users (id TEXT PRIMARY KEY)")
conn.execute("""CREATE TABLE notes (
    id TEXT PRIMARY KEY,
    user_id TEXT REFERENCES users(id) DEFERRABLE INITIALLY DEFERRED)""")

conn.execute("BEGIN")
conn.execute("INSERT INTO notes VALUES (?, ?)", ("n1", "nobody"))  # accepted for now
try:
    conn.execute("COMMIT")
except sqlite3.IntegrityError as error:
    print("commit failed:", error)
    print("still open?", conn.in_transaction)          # True
    conn.execute("ROLLBACK")
```

So never report success until `COMMIT` has returned without an error.

#### Other places the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A helper function commits halfway through | You now have two transactions, and a crash can fall between them | Let one function own `BEGIN` and `COMMIT` |
| Using `with conn:` in place of `BEGIN` | It does not start a transaction; with `autocommit=True` it does nothing | Write `BEGIN` explicitly, as above |
| Sending an email inside the transaction | `ROLLBACK` cannot unsend it; it only reaches the database | Do not treat outside actions as part of the unit |
| The connection to a database server drops during `COMMIT` | No reply does **not** prove failure; it may have succeeded | Check the stored data before retrying |
| The disk is destroyed | Durability cannot survive loss of the only copy | Keep backups |

Durability also depends on database settings and on storage hardware really saving what it says it saved. It is strong protection, but not unconditional.

Atomicity does not make wrong writes correct. If your function adds the wrong amount and commits, the wrong amount is saved completely and durably.

This unit also assumes that only your program is using the database. The next unit removes that assumption, and you will see that `BEGIN` and `COMMIT` alone do not answer every question.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem 1: write and predict  
> Tables:
>
> - `users(id TEXT PRIMARY KEY, points INTEGER NOT NULL CHECK (points >= 0))`
> - `gifts(id TEXT PRIMARY KEY, sender_id TEXT NOT NULL)`
>
> Write `send_gift(conn, gift_id, sender_id, cost)`. It must record the gift and subtract the points, as one unit. The connection uses `autocommit=True`.
>
> Then state what is stored in each case:
>
> - (a) The program crashes after both writes but before `COMMIT`.
> - (b) It crashes just after `COMMIT` returns, before printing "Sent!".
> - (c) `sender_id` does not exist.

> [!check]- Answer & Why
>
> 
>
```python
def send_gift(conn, gift_id, sender_id, cost):
    if type(cost) is not int or cost <= 0:
        raise ValueError("bad cost")
    conn.execute("BEGIN")
    try:
        conn.execute("INSERT INTO gifts (id, sender_id) VALUES (?, ?)",
                     (gift_id, sender_id))
        changed = conn.execute(
            "UPDATE users SET points = points - ? WHERE id = ?",
            (cost, sender_id))
        if changed.rowcount != 1:
            raise ValueError("unknown sender")
        conn.execute("COMMIT")
    except BaseException:
        if conn.in_transaction:
            conn.execute("ROLLBACK")
        raise
```
>
> The two writes may be in either order, provided both are between `BEGIN` and `COMMIT`.
>
> - **(a)** No gift, and points are unchanged. Running the statements is not the same as committing them.
> - **(b)** The gift exists and the points are subtracted. The user saw no message, but the commit had succeeded. A missing message does not mean missing data.
> - **(c)** No gift, and no points change. The `UPDATE` matches zero rows, your check raises, and the pending gift is rolled back.

> [!question] Problem 2: a new case to diagnose  
> A room-booking program has `rooms(id, free)` with `CHECK (free >= 0)`, and `bookings(id PRIMARY KEY, room_id)`. It has no foreign keys.
>
> 
>
```python
conn.execute("BEGIN")
try:
    conn.execute("UPDATE rooms SET free = free - 1 WHERE id = ?", (room_id,))
    conn.execute("INSERT INTO bookings (id, room_id) VALUES (?, ?)",
                 (booking_id, room_id))
except sqlite3.IntegrityError:
    print("booking problem")
conn.execute("COMMIT")
```
>
> The room exists with 3 free places. What is stored if `booking_id` is already used? Find one other input that also stores something wrong, then fix both.

> [!check]- Answer & Why  
> **Duplicate `booking_id`:** `free` becomes 2, but no new booking exists. The failed `INSERT` is undone, the earlier `UPDATE` stays pending, and the final `COMMIT` keeps it. A `BEGIN` and a `try` are not enough if the error path commits.
>
> **Unknown `room_id`:** the `UPDATE` changes zero rows without an error, then the `INSERT` saves a booking for a room that does not exist.
>
> **Fix:**
>
> 
>
```python
conn.execute("BEGIN")
try:
    changed = conn.execute(
        "UPDATE rooms SET free = free - 1 WHERE id = ?", (room_id,))
    if changed.rowcount != 1:
        raise ValueError("unknown room")
    conn.execute("INSERT INTO bookings (id, room_id) VALUES (?, ?)",
                 (booking_id, room_id))
    conn.execute("COMMIT")
except BaseException:
    if conn.in_transaction:
        conn.execute("ROLLBACK")
    raise
```
>
> `COMMIT` is now reachable only when every step succeeded.

---

### Retention Anchors

**Decision trigger.** Ask: "If the program stopped between these two writes, would the stored data be wrong?" If yes, put them in one transaction.

**The shape to remember**

> check input → `BEGIN` → write → check row count → write → check row count → `COMMIT`; on any error, `ROLLBACK` and re-raise

**Rules that always hold**

- Before a successful commit, a crash leaves none of the transaction's changes.
- After a successful commit, later failures in your program do not undo it.
- Values go in through `?` placeholders.

**Common traps**

| Tempting belief | Correction |
| --- | --- |
| "These lines are in one function, so they happen together" | Only an explicit transaction joins them here |
| "An error rolls everything back for me" | It may undo just one statement, so roll back yourself |
| "`COMMIT` is a formality" | It can fail, and its result must be handled |
| "No error means the row was changed" | Zero rows changed is not an error, so check the count |
| "`ROLLBACK` undoes everything my function did" | It undoes pending database changes only |
