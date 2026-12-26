## Closing the Check-Then-Write Gap

### Advance Organizer

**Goal.** Run two copies of a write tool line by line, produce a duplicate on purpose, and then change the code and table so that the database refuses the second write.

**Refresher (ch04.it04).** An idempotency key is a label for one intended write that stays the same across retries, and the tool stores a key-to-result record so that a repeat returns the old result.

**When this applies.** Use this procedure whenever code checks stored data and then writes based on what it saw, and more than one request can reach that code at once.

**The failure.** An agent's harness calls a refund tool. A *worker* is one running copy of the tool's code handling one request.

```text
step 4  call    issue_refund(key="refund:A-17:case-88", order="A-17", cents=2500)   -> worker A
step 4  error   no reply after 10 s, class=transient        (worker A is STILL RUNNING)
step 4  retry   issue_refund(same key, same arguments)                              -> worker B
step 4  result  ok
later   audit   order A-17 shows 5000 cents refunded, expected 2500
```

The retry reused the key, as it should, and money was still recorded twice. In Failure Trace 3 (ch01.it05, the silent duplicate write), the first write had finished and only its reply was lost. Here worker A has not finished, so its record may not exist yet when worker B looks for it.

**Three new terms**, each explained where you first need it: *race between two workers*, *database transaction*, and *unique constraint*.

> [!question] Entry Prediction  
> This handler looks idempotent:
>
> 
>
```python
def issue_refund(db, key, order_id, cents):
    if lookup(db, key) is None:            # line 1: was this done already?
        record(db, key, order_id, cents)   # line 2: no, so do it
```
>
> Workers A and B use the same key. Their lines run in this order: A1, B1, A2, B2. Predict how many refunds are recorded, and which line raises an error.

> [!check]- Answer & Why  
> **Two refunds are recorded, and no line raises an error.**
>
> At B1, worker A has checked but has not written. The table is still empty, so B also sees "absent". Each worker then acts on its own answer. A check reports how the data looked at the moment of the check. It does not reserve anything.

### Conceptual Why + Worked Example

#### Step 1: Reproduce the race

A **race between two workers** is a situation where the result depends on the order in which their lines happen to run. Waiting for a race to appear by luck is unreliable, so you write the bad order down yourself.

The script below uses `sqlite3`, a small database built into Python. It splits the handler into `check` and `write`, so you can place worker B's check between worker A's two lines. Each `?` is filled, in order, from the values that follow the query.

```python
import sqlite3

def fresh_db(key_rule):
    db = sqlite3.connect(":memory:")          # a throwaway database
    db.execute(f"CREATE TABLE refunds (idem_key TEXT {key_rule}, order_id TEXT, cents INTEGER)")
    db.execute("CREATE TABLE orders (order_id TEXT PRIMARY KEY, refunded_cents INTEGER)")
    db.execute("INSERT INTO orders VALUES ('A-17', 0)")
    db.commit()                               # save the setup
    return db

def check(db, key):
    sql = "SELECT 1 FROM refunds WHERE idem_key = ?"
    return db.execute(sql, (key,)).fetchone()  # None means "absent"

def write(db, key, order_id, cents):
    with db:                                   # saves both writes (see Step 2)
        db.execute("INSERT INTO refunds VALUES (?, ?, ?)", (key, order_id, cents))
        db.execute("UPDATE orders SET refunded_cents = refunded_cents + ? WHERE order_id = ?",
                   (cents, order_id))

db = fresh_db("")                    # no rule on the key column
seen_a = check(db, "k1")             # worker A, line 1
seen_b = check(db, "k1")             # worker B, line 1
if seen_a is None:
    write(db, "k1", "A-17", 2500)    # worker A, line 2
if seen_b is None:
    write(db, "k1", "A-17", 2500)    # worker B, line 2

print(db.execute("SELECT COUNT(*) FROM refunds").fetchone()[0])        # 2 (counts rows)
print(db.execute("SELECT refunded_cents FROM orders").fetchone()[0])   # 5000
```

```mermaid
sequenceDiagram
    participant A as Worker A
    participant D as Database
    participant B as Worker B
    A->>D: check key k1
    D-->>A: absent
    Note over A: slow, so the harness times out and retries
    B->>D: check key k1
    D-->>B: absent (this is the gap)
    A->>D: insert refund k1
    D-->>A: ok
    B->>D: insert refund k1
    D-->>B: ok
    Note over D: two refunds, no error
```

The **gap** is the time between the check and the write. A slow line inside it makes the race more likely, but any gap, however short, permits it.

#### Step 2: See why a transaction alone is not enough

A **database transaction** is a group of reads and writes that the database treats as one unit. Either all its writes are kept (*commit*), or none are (*roll back*). In Python's `sqlite3`, `with db:` commits the writes if the block finishes and rolls them back if the block raises an exception.

> [!question] Predict before reading on  
> Suppose each worker puts its check **and** its writes inside one transaction. The database is PostgreSQL at its default settings. Is the duplicate gone?

> [!check]- Answer & Why  
> **No.** At these settings (called *Read Committed*), a read does not see another transaction's uncommitted writes, and reading "no row" does not stop anyone else from adding one.
>
| Time | Worker A | Worker B |
| --- | --- | --- |
| 1 | begin, check: absent |  |
| 2 |  | begin, check: absent |
| 3 | insert, update, commit |  |
| 4 |  | insert, update, commit |
>
> "All or nothing" is a different promise from "one worker at a time". The transaction keeps each worker's two writes together, so you get two complete refunds.

#### Step 3: Put the rule in the table

A **unique constraint** is a rule in the table definition saying that no two rows may hold the same value in the named column. It can also cover a group of columns, as in `UNIQUE (student_id, course_id)`, which forbids repeating the same *pair*.

The database checks this rule as part of the write itself, for every program that writes to the table. Your code has no gap to manage.

Change one thing in the script and keep the same bad order:

```python
db = fresh_db("NOT NULL UNIQUE")
```

The script now stops at worker B's `write`:

```text
sqlite3.IntegrityError: UNIQUE constraint failed: refunds.idem_key
```

Worker B still holds the outdated answer "absent", and it no longer matters. The table has one refund row and the order shows 2500 cents.

`NOT NULL` is required too. A unique constraint in SQLite or PostgreSQL normally allows many rows with an empty (`NULL`) value, so a missing key would slip through.

#### Step 4: Turn the refusal into a useful reply

A crash is a poor tool result. The retry should learn that the refund is already recorded. So the handler drops the early check, tries the write, and handles refusal.

```python
def issue_refund(db, key, order_id, cents):
    try:
        with db:   # one transaction: both writes or neither
            # Insert first: a duplicate is refused before the order total is touched.
            db.execute("INSERT INTO refunds (idem_key, order_id, cents) VALUES (?, ?, ?)",
                       (key, order_id, cents))
            db.execute("UPDATE orders SET refunded_cents = refunded_cents + ? WHERE order_id = ?",
                       (cents, order_id))
    except sqlite3.IntegrityError:
        # The transaction has already rolled back when we arrive here.
        old = db.execute("SELECT order_id, cents FROM refunds WHERE idem_key = ?",
                         (key,)).fetchone()
        if old is None:
            raise   # some other rule refused the write; do not hide it
        if old != (order_id, cents):
            return {"status": "error", "error_class": "caller_fixable",
                    "message": "This key already records a different refund. "
                               "Check the order and amount."}
        return {"status": "ok", "replayed": True, "order_id": order_id, "cents": cents}
    return {"status": "ok", "replayed": False, "order_id": order_id, "cents": cents}
```

Why each choice matters:

| Choice | Causal reason |
| --- | --- |
| No check before the insert | The insert is the check, so nothing can run between them |
| Both writes in one transaction | A refund row can never be saved without its order total, or the reverse |
| Read the old row only after refusal | The refusal shows that a row already blocks this write |
| Compare the arguments | The same key with different arguments is a caller error, not a repeat |
| Return `replayed` | The execution trace shows that a duplicate arrived and was absorbed |

#### Step 5: Understand the timing with real workers

In a real server, each worker has its own connection, and B's insert may arrive *before* A has committed. PostgreSQL then makes B wait. If A commits, B is refused (error code `23505`, `unique_violation`). If A rolls back, B's insert goes ahead.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant D as Database with unique key
    participant B as Worker B
    A->>D: begin and insert k1
    D-->>A: ok, not yet committed
    B->>D: begin and insert k1
    Note over D,B: B waits for A to finish
    A->>D: update order and commit
    D-->>B: unique violation
    B->>D: roll back, then read k1
    D-->>B: the refund recorded by A
```

### Faded Example

> [!question] Fill the five blanks  
> A tool opens one support ticket per request key and increases the customer's open-ticket count. Assume `sqlite3` is imported and a `customers` table exists. `cur.lastrowid` is the id the database gave the new row. `old[1:]` means every item of `old` except the first.
>
> 
>
```python
db.execute("""CREATE TABLE tickets (
    id INTEGER PRIMARY KEY,
    request_key TEXT ___1___,
    customer TEXT,
    subject TEXT)""")

def open_ticket(db, key, customer, subject):
    try:
        with ___2___:
            cur = db.execute(
                "INSERT INTO tickets (request_key, customer, subject) VALUES (?, ?, ?)",
                (key, customer, subject))
            db.execute(
                "UPDATE customers SET open_count = open_count + 1 WHERE name = ?",
                (customer,))
        return {"status": "ok", "replayed": False, "ticket_id": cur.lastrowid}
    except ___3___:
        old = db.execute(
            "SELECT id, customer, subject FROM tickets WHERE request_key = ?",
            (key,)).fetchone()
        if old is None:
            raise
        if ___4___:
            return {"status": "error", "error_class": "caller_fixable",
                    "message": "This key already opened a different ticket."}
        return ___5___
```

> [!check]- Answer & Why
>
> 1. `NOT NULL UNIQUE`. The database now refuses a second row with this key, and a missing key is refused too.
> 2. `db`. The insert and the count update are kept or discarded together.
> 3. `sqlite3.IntegrityError`. Catch the refusal by its type. A broad `except Exception` would also treat unrelated faults as possible duplicates.
> 4. `old[1:] != (customer, subject)`. The stored id is not an argument, so leave it out of the comparison.
> 5. `{"status": "ok", "replayed": True, "ticket_id": old[0]}`. Return the **original** ticket's id. The retry needs the same result the first call produced.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| The key includes a timestamp or random value made on each attempt | Every retry looks new, so the constraint never fires | Derive the key from the intent |
| The constraint is too broad, such as `UNIQUE (order_id)` | A real second partial refund is refused | Make the constraint match what "the same write" means |
| The guard is a Python set or variable inside one program | A second copy of the program cannot see it | Put the rule in the shared database |
| The write is an email or another company's API call | A rollback cannot take it back, and the constraint covers only your rows | Do not treat this unit's fix as enough; the next unit covers partial failure |
| The rule is about a total, such as "refunds must not exceed the order price" | Two different keys can both pass a separate check | Make the database enforce that rule during the write |
| SQLite stays busy too long with another writer | You get `OperationalError: database is locked` | Classify it as transient and retry within budget, with the same key |

For the total rule, one method is to place the condition inside the update, as in `... WHERE order_id = ? AND refunded_cents + ? <= price_cents` (with a `price_cents` column). Then check `cursor.rowcount`, the number of rows changed. Zero means the update did not apply, and the transaction must be rolled back.

PostgreSQL also has a stricter setting, *Serializable*, which can stop the naive version by cancelling one transaction with an error that you must catch and retry. For "one row per intent", a unique constraint states the rule more directly.

Asking the model "did you already issue this refund?" does not close the gap either. The model has no control over what runs between your check and your write.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the coupon that pays twice  
> Each user may redeem each coupon once, for 500 cents of credit. This code runs on PostgreSQL at default settings (shown in Python style):
>
> 
>
```python
def redeem_coupon(db, user_id, coupon):
    with db:
        used = db.execute("SELECT 1 FROM redemptions WHERE user_id = ? AND coupon = ?",
                          (user_id, coupon)).fetchone()
        if used:
            return {"status": "ok", "replayed": True}
        db.execute("INSERT INTO redemptions (user_id, coupon) VALUES (?, ?)",
                   (user_id, coupon))
        db.execute("UPDATE users SET credit_cents = credit_cents + 500 WHERE user_id = ?",
                   (user_id,))
    return {"status": "ok", "replayed": False}
```
>
> Without looking back:
>
> 1. Write an order of operations that credits 1000 cents.
> 2. Write the table definition and a corrected handler.
> 3. Explain why calling the function twice in a row would not reveal the bug.

> [!check]- Answer & Why  
> **1.** A checks (absent), B checks (absent), A inserts, updates and commits, then B inserts, updates and commits. The transaction does not make B wait at the check.
>
> **2.**
>
> 
>
```python
db.execute("""CREATE TABLE redemptions (
    user_id TEXT NOT NULL,
    coupon  TEXT NOT NULL,
    UNIQUE (user_id, coupon))""")

def redeem_coupon(db, user_id, coupon):
    try:
        with db:
            db.execute("INSERT INTO redemptions (user_id, coupon) VALUES (?, ?)",
                       (user_id, coupon))
            db.execute("UPDATE users SET credit_cents = credit_cents + 500 WHERE user_id = ?",
                       (user_id,))
    except sqlite3.IntegrityError:
        old = db.execute("SELECT 1 FROM redemptions WHERE user_id = ? AND coupon = ?",
                         (user_id, coupon)).fetchone()
        if old is None:
            raise
        return {"status": "ok", "replayed": True}
    return {"status": "ok", "replayed": False}
```
>
> The pair `(user_id, coupon)` *is* the business rule, so it works even if a caller sends a new request key. There are no further arguments to compare. With a PostgreSQL library, you would catch that library's unique-violation exception instead.
>
> **3.** In a sequential test, the first call commits before the second one checks. The gap is never occupied, so broken and correct code both pass. A useful test forces both checks to happen before either write, or runs workers at the same time on separate connections.

> [!question] Transfer: two branches, one task  
> An agent runs two parallel branches. Each runs this code, and `send_report` emails a customer:
>
> 
>
```python
row = db.execute("SELECT status FROM tasks WHERE id = ?", (task_id,)).fetchone()
if row[0] == "pending":
    db.execute("UPDATE tasks SET status = 'claimed' WHERE id = ?", (task_id,))
    db.commit()
    send_report(task_id)
```
>
> No new row is inserted. How can the database let only one branch send? What does your fix still not guarantee?

> [!check]- Answer & Why  
> Either of two designs works, because each makes the deciding test part of a write.
>
> **Conditional update:**
>
> 
>
```python
cur = db.execute(
    "UPDATE tasks SET status = 'claimed' WHERE id = ? AND status = 'pending'",
    (task_id,))
db.commit()
if cur.rowcount == 1:      # only the branch that changed the row
    send_report(task_id)
```
>
> In PostgreSQL, the second update waits for the first, tests the condition again, and changes zero rows.
>
> **Claim row:** insert into a `claims` table where `task_id` is `NOT NULL UNIQUE`. Only the branch whose insert succeeds and commits may send.
>
> **Still not guaranteed:** that the email is actually sent. The fix ensures that only one branch gets permission to send. The email is outside the database transaction.

### Retention Anchors

**Decision triggers.** Stop and look for a gap when you see:

- "If it does not exist, create it."
- "If the status is X, change it and then act."
- "If there is enough left, subtract it."
- A write tool that can be retried after a timeout or called by parallel branches.

**Invariants.**

- A rule that must hold across workers is enforced by the database during the write.
- One intent has one stable key and at most one recorded row.
- Writes that must agree belong in one transaction.

**Error traps.**

| Tempting belief | Correction |
| --- | --- |
| "I checked that it was absent, so I cannot create a duplicate" | Another worker can write after your check |
| "It is inside a transaction, so it is safe" | All-or-nothing is not one-at-a-time |
| "The retry uses the same key, so it is safe" | The key needs a unique constraint behind it |
| "My test called it twice and got one row" | Sequential calls never exercise the gap |

**One-line recall:** a check reports what *was* true, while a constraint controls what is *allowed to become* true.
