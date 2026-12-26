## Apply Changes Transactionally and Idempotently

### Advance Organizer

**Incident.** A wallet service copies its `accounts` table to an analytics database using change data capture (CDC). One morning, Finance reports that the total money across all wallets is wrong. The pipeline's row-count check is green. No money is missing in the source database.

The CDC reader did its job and saved every change. The fault is in the **apply step**, the code that turns saved changes into a current copy of the table.

**Goal.** Write an apply step that:

1. ends in the same state as the source, even when changes are replayed, and
2. never shows readers half of a source transaction.

**What you already have:**

- **CDC reader:** it saves decoded changes into a raw change table, and only then acknowledges them to the source.
- **Replay:** applying changes in log order rebuilds the source table's state.
- **Version guards and tombstones:** a write lands only if it is newer than what is stored, and a delete is kept as a marked row.

**When this procedure applies:** you have an ordered raw change table, and the target tables and your progress record live in **one** database that supports transactions.

**The input contract.** This unit assumes your reader behaves as follows. Check this before relying on the code.

| Raw column | Meaning |
| --- | --- |
| `commit_lsn` | Log position of the source transaction's **commit**. All its changes share it. |
| `seq` | Counter (1, 2, 3, …) the reader gives each change inside that transaction, in delivery order |
| `op` | `insert`, `update` or `delete` |
| `before_img`, `after_img` | Row images, stored as JSON text |

The reader saves all rows of one source transaction in a single commit, one transaction at a time, in delivered order. `(commit_lsn, seq)` is unique, so a redelivered change is not stored twice.

---

> [!question] Entry Prediction  
> The source starts with account 1 = 100 and account 2 = 200. Two transactions follow:
>
| commit_lsn | seq | change |
| --- | --- | --- |
| 200 | 1 | update account 1: balance becomes 70 |
| 200 | 2 | update account 2: balance becomes 230 |
| 300 | 1 | update account 2: its ID becomes 7 (balance 230) |
>
> A naive applier commits after every row and does "insert or update using the new row".
>
> 1. It crashes right after `(200, 1)`. What are the total balance and the row count?
> 2. It later restarts and processes everything. What is the total now?

> [!check]- Answer & Why
>
> 1. The total is **270** and the row count is **2**. The source never had this state, because the 30 left account 1 and arrived in account 2 in one atomic transaction. A row-count check cannot see it.
> 2. The total is **530**. The target holds accounts 1 (70), 2 (230) and 7 (230). "Insert or update the new row" creates account 7 but nothing tells it to remove account 2.
>
> Restarting fixes the first fault but not the second.

---

### Conceptual Why + Worked Example

Three ideas fix this.

#### 1. Source-transaction boundary

A **source-transaction boundary** marks where one source transaction ends and the next begins. All rows with the same `commit_lsn` must become visible together.

So the applier picks **whole transactions**, never "the next 500 rows". It may group several source transactions into one target commit, but it must never split one.

A tempting wrong idea is that each row change is a complete fact and can be published on its own. A row change is a true fact about one row, but the source only promised its rules (such as "transfers keep the total constant") at commit.

#### 2. Position-guarded apply

Each change has a **position**: the pair `(commit_lsn, seq)`. Pairs compare left to right, so `(200, 2) < (300, 1)`.

**Position-guarded apply** means each target row remembers the position that last wrote it. A change lands only if its position is strictly greater. This is your version guard, with the log supplying the version.

Why not order by other values?

| Candidate | What goes wrong |
| --- | --- |
| Commit timestamp | Two transactions can share a time, or carry times in the opposite order to their commits |
| The individual change's LSN | It records when the change was **written**, not when it was committed |
| `(commit_lsn, seq)` | Unique, and follows the order in which transactions are delivered |

**Timestamp example.** Transaction A commits at LSN 400 with time `09:00:00.000105`. Transaction B commits at LSN 410 with time `09:00:00.000101`, because the time is read slightly before the commit reaches the log. If you save A's time as progress and then ask for "later times", B is skipped forever. A server clock being set backwards causes the same kind of damage to a timestamp version guard.

**Change-LSN example.** T1 writes a change at LSN 150 but commits at 400. T2 writes at 180 and commits at 200. PostgreSQL's logical decoding delivers T2 first. If your progress says "done up to change 180", you skip T1's change at 150.

#### 3. Key change as delete plus insert

The target finds rows by primary key. If an update changes that key, treat it as **two actions at the same position**:

- write a tombstone for the old key, and
- write the row under the new key.

You need the old key to do this. With PostgreSQL's default replica identity (the primary key), an update carries the old key when the key has changed. When the key is unchanged, `before_img` may be empty.

#### How the pieces fit

The progress row and the row guard do different jobs. **Progress** says where to resume. **The guard** protects rows when progress is wrong or deliberately moved back. Data and progress commit together, as in your earlier atomic data-and-cursor work.

```mermaid
flowchart TD
    R["Raw change table"] --> B["BEGIN target transaction"]
    B --> P["Read saved progress"]
    P --> S["Select next N WHOLE source transactions"]
    S --> G{"Change position newer than row position?"}
    G -->|yes| W["Write value or tombstone, plus position"]
    G -->|no| K["Skip as already applied"]
    W --> C["Advance progress to last commit_lsn"]
    K --> C
    C --> M["COMMIT: all of it becomes visible"]
    B -.->|"error or crash before COMMIT"| X["Rolled back: data and progress unchanged"]
```

#### Complete worked example

Save this as `apply.py` and run `python apply.py`. It uses SQLite, a small database included with Python.

```python
import json, sqlite3

db = sqlite3.connect(":memory:", isolation_level=None)  # we write BEGIN/COMMIT ourselves
db.executescript("""
CREATE TABLE raw_changes (
  commit_lsn INTEGER, seq INTEGER, op TEXT, before_img TEXT, after_img TEXT,
  PRIMARY KEY (commit_lsn, seq));
CREATE TABLE accounts_current (
  account_id INTEGER PRIMARY KEY, balance INTEGER, is_deleted INTEGER,
  commit_lsn INTEGER, seq INTEGER);              -- position of last write
CREATE TABLE apply_progress (pipeline TEXT PRIMARY KEY, commit_lsn INTEGER);
INSERT INTO apply_progress VALUES ('accounts', 0);
""")

def log(commit_lsn, seq, op, before=None, after=None):   # stands in for the reader
    db.execute("INSERT INTO raw_changes VALUES (?,?,?,?,?)",
               (commit_lsn, seq, op,
                json.dumps(before) if before else None,
                json.dumps(after) if after else None))

log(100, 1, "insert", after={"account_id": 1, "balance": 100})
log(100, 2, "insert", after={"account_id": 2, "balance": 200})
log(200, 1, "update", after={"account_id": 1, "balance": 70})
log(200, 2, "update", after={"account_id": 2, "balance": 230})
log(300, 1, "update", before={"account_id": 2},
    after={"account_id": 7, "balance": 230})

# Insert, or overwrite ONLY if the incoming position is newer.
GUARDED_UPSERT = """
INSERT INTO accounts_current (account_id, balance, is_deleted, commit_lsn, seq)
VALUES (?, ?, ?, ?, ?)
ON CONFLICT (account_id) DO UPDATE SET
  balance = excluded.balance, is_deleted = excluded.is_deleted,
  commit_lsn = excluded.commit_lsn, seq = excluded.seq
WHERE (excluded.commit_lsn, excluded.seq)
    > (accounts_current.commit_lsn, accounts_current.seq)
"""

def apply_change(commit_lsn, seq, op, before_img, after_img):
    before = json.loads(before_img) if before_img else None
    after = json.loads(after_img) if after_img else None
    if op == "delete":            # keep a tombstone, with its position
        db.execute(GUARDED_UPSERT,
                   (before["account_id"], None, 1, commit_lsn, seq))
    elif op in ("insert", "update"):
        if before and before["account_id"] != after["account_id"]:   # key change
            db.execute(GUARDED_UPSERT,
                       (before["account_id"], None, 1, commit_lsn, seq))
        db.execute(GUARDED_UPSERT,
                   (after["account_id"], after["balance"], 0, commit_lsn, seq))
    else:                         # never silently skip what you don't understand
        raise ValueError(f"unhandled operation: {op}")

def apply_batch(max_txns):
    db.execute("BEGIN IMMEDIATE")           # take the write lock before reading progress
    try:
        (done,) = db.execute(
            "SELECT commit_lsn FROM apply_progress "
            "WHERE pipeline = 'accounts'").fetchone()
        lsns = [row[0] for row in db.execute(       # LIMIT counts TRANSACTIONS
            "SELECT DISTINCT commit_lsn FROM raw_changes "
            "WHERE commit_lsn > ? ORDER BY commit_lsn LIMIT ?", (done, max_txns))]
        if lsns:
            changes = db.execute(
                "SELECT commit_lsn, seq, op, before_img, after_img FROM raw_changes "
                "WHERE commit_lsn > ? AND commit_lsn <= ? "
                "ORDER BY commit_lsn, seq", (done, lsns[-1])).fetchall()
            for change in changes:
                apply_change(*change)
            db.execute("UPDATE apply_progress SET commit_lsn = ? "
                       "WHERE pipeline = 'accounts'", (lsns[-1],))
        db.execute("COMMIT")                        # data and progress together
        return len(lsns)
    except Exception:
        db.execute("ROLLBACK")
        raise

def live():     # what consumers should see: tombstones filtered out
    return db.execute("SELECT account_id, balance FROM accounts_current "
                      "WHERE is_deleted = 0 ORDER BY account_id").fetchall()

print("first run")
while apply_batch(max_txns=1):
    print(" ", live())

db.execute("UPDATE apply_progress SET commit_lsn = 0")   # force a full replay
print("replay from 0")
while apply_batch(max_txns=1):
    print(" ", live())
```

Output:

```text
first run
  [(1, 100), (2, 200)]
  [(1, 70), (2, 230)]
  [(1, 70), (7, 230)]
replay from 0
  [(1, 70), (7, 230)]
  [(1, 70), (7, 230)]
  [(1, 70), (7, 230)]
```

#### Why each step is there

| Step | Reason | If you remove it |
| --- | --- | --- |
| Select transactions, then their rows | Keeps boundaries intact | A row limit can cut a transfer in half |
| `ORDER BY commit_lsn, seq` | Replays source order | An older value can overwrite a newer one |
| Guard in the `WHERE` | Makes old changes harmless | Replay moves rows back in time |
| Tombstone, not `DELETE` | Keeps the position of a delete | Old inserts bring rows back |
| Progress in the same commit | A crash leaves both or neither | Progress can run ahead of the data |

Replacing the tombstone with a real `DELETE` shows why it matters. During replay, the first batch prints `[(1, 70), (2, 200), (7, 230)]`. Account 2 has returned, and the total is 500.

Delivery here can still be at-least-once. The result is **effectively once** because the sink (the place being written to) is idempotent. Redelivery alone never guarantees that.

---

### Faded Example

Apply the same method to a `subscriptions` table. `upsert(...)` is a helper that writes with a position. Fill blanks **A to F**.

> [!question] Complete the applier
>
> 
>
```python
# inside upsert(), the SQL ends with:
#   WHERE (excluded.commit_lsn, excluded.seq) ___A___ (subs.commit_lsn, subs.seq)

db.execute("BEGIN IMMEDIATE")
try:
    done = read_progress(db, "subs")
    lsns = [r[0] for r in db.execute(
        "SELECT ___B___ FROM raw_changes "
        "WHERE commit_lsn > ? ORDER BY commit_lsn LIMIT ?", (done, max_txns))]
    if lsns:
        # changes with done < commit_lsn <= lsns[-1], ORDER BY ___C___
        for c in read_changes(db, done, lsns[-1]):
            pos = (c.commit_lsn, c.seq)
            if c.op == "delete":
                ___D___
            else:
                if c.before and c.before["sub_id"] != c.after["sub_id"]:
                    ___E___
                upsert(c.after["sub_id"], c.after["plan"], deleted=0, pos=pos)
        set_progress(db, "subs", ___F___)
    db.execute("COMMIT")
except Exception:
    db.execute("ROLLBACK")
    raise
```

> [!check]- Answer & Why
>
> - **A:** `>`. Only a strictly newer change may overwrite.
> - **B:** `DISTINCT commit_lsn`. The limit must count transactions, not rows.
> - **C:** `commit_lsn, seq`. This orders transactions, then changes inside each one.
> - **D:** `upsert(c.before["sub_id"], None, deleted=1, pos=pos)`. The tombstone keeps the delete's position.
> - **E:** `upsert(c.before["sub_id"], None, deleted=1, pos=pos)`. The old key must disappear. It can share a position with the new row because they are different keys.
> - **F:** `lsns[-1]`. This is the last **whole** transaction applied, and it is saved before `COMMIT`.

---

### Boundary Conditions & Failure Modes

#### Where correctness can break

| Situation | What happens | What to do |
| --- | --- | --- |
| LSN stored as text such as `0/9000000` | Text order puts it after `0/10000000` | Store as an integer or PostgreSQL's `pg_lsn` type |
| Two readers, or uncoordinated appliers | A lower `commit_lsn` can appear after progress passed it, or boundaries split | Use one reader and one applier per group of related tables |
| Source restored or replaced by another server | Old and new LSNs may not be comparable | Stop; do not reuse stored positions blindly |
| Captured table set changes, then old transactions are redelivered | `seq` numbering may shift | Keep the set stable across redelivery |
| Reader receives large transactions **before** they commit (streaming mode) | Changes may later be aborted | Hold them until commit; this code expects committed transactions only |
| `TRUNCATE` (empty the whole table) | Not handled here | Raise an error and handle it deliberately |

#### Where the data can be incomplete

- **Large unchanged values.** PostgreSQL stores large values separately (called TOAST). Unless replica identity settings provide them, an update may not resend an unchanged one. Do not overwrite it with empty. On a key change, carry it over from the old row.
- **Schema drift.** A renamed `balance` column raises `KeyError`, so the batch rolls back and progress stays put. An **added** column is silently ignored by this code. If your target must mirror the source, check the set of columns and fail on unknown ones.

#### What atomicity does not cover

- A consumer running **two separate queries** may read before and after your commit. Use one query, or a read transaction that keeps one consistent view (in PostgreSQL, `REPEATABLE READ`).
- Emails, API calls and writes to another system are **not** undone by rollback.
- A huge source transaction still needs one publish. You may read its rows in chunks, but do not commit between chunks.

Consumers must filter out tombstones, for example through a view. Purge a tombstone only when no replay can start before its position.

---

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem: replay with a redelivery window  
> The target shows progress = 500:
>
| sub_id | plan | is_deleted | position |
| --- | --- | --- | --- |
| 10 | free | 0 | (400, 1) |
| 11 | pro | 0 | (500, 1) |
>
> Raw changes after LSN 400:
>
| position | change |
| --- | --- |
| (450, 1) | update 11: plan = basic |
| (500, 1) | update 11: plan = pro |
| (600, 1) | update: ID 10 becomes 12, plan = free |
| (600, 2) | update 12: plan = pro |
| (700, 1) | delete 11 |
>
> An operator sets progress back to 400 and runs with `max_txns = 2`.
>
> 1. Which changes does the guard reject?
> 2. What can a reader see between the two batch commits?
> 3. What are the final rows, including tombstones, and the final progress?

> [!check]- Answer & Why
>
> 1. `(450, 1)` and `(500, 1)`. Row 11 is already at `(500, 1)`: the first is older and the second is equal.
> 2. The same data as at the start. Batch one (transactions 450 and 500) changes no rows. Batch two publishes transactions 600 and 700 together.
> 3. Progress is **700**.
>
| sub_id | plan | is_deleted | position |
| --- | --- | --- | --- |
| 10 | empty | 1 | (600, 1) |
| 11 | empty | 1 | (700, 1) |
| 12 | pro | 0 | (600, 2) |
>
> Without the guard, the first batch would still end at `pro`, but only because both replayed changes sit in one commit. With `max_txns = 1`, readers would see row 11 go back to `basic`.

> [!question] Transfer 1: two tidy appliers  
> One source transaction inserts an order and its 3 items. A team runs one applier for `orders` and another for `order_items`. Each has its own progress and uses a guard and atomic commits. A machine-learning (ML) job reads "items per order" every minute and saves it as a feature. What can go wrong, and what is the fix?

> [!check]- Answer & Why  
> Each table eventually matches the source, but the **source transaction is split** across two target commits. The job can see an order with zero items and save that wrong feature. The target tables heal later; the saved feature may not. Final row counts would also match.
>
> Fix: one applier selects whole transactions across **both** tables, then writes both tables and one progress record in one commit. The job should read them in one query.

> [!question] Transfer 2: backfill after a logic bug  
> Your applier has been storing a wrong derived value in a column. You fix the code, set progress to 0 and replay. The raw table still holds the complete history. What happens, and what would you do instead?

> [!check]- Answer & Why  
> Rows do not get repaired. Every replayed position is older than or **equal to** the stored one, so the guard rejects it. The guard cannot tell that your code changed.
>
> Instead, build a **new** target table with its own progress record from the raw history using the fixed code. Check its business rules (totals, keys, values), then publish it atomically in place of the old one. The same raw changes and the same code give the same result on every rebuild. If the raw history is incomplete, this rebuild cannot be done from it.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A batch limit on change rows | Limit by `commit_lsn` instead |
| "Latest timestamp wins" | Use `(commit_lsn, seq)` |
| A delete event | Write a tombstone with its position |
| An update whose old key differs | Tombstone the old key and write the new one |
| Related tables filled by one source transaction | Apply them in one target commit |
| Changed transformation logic | Rebuild into a new table, then publish atomically |

**Invariants** (statements that must always be true)

- A target commit contains only whole source transactions.
- A row's position never goes backwards.
- Saved progress never gets ahead of the committed data.
- Replaying already-applied changes changes nothing.

**Error traps**

- Matching row counts do not show that balances or other values are right.
- A replay that ends correctly can still show wrong states along the way.
- An atomic commit does not make emails or other outside effects atomic.

**Say it in one line:** *apply whole transactions, move each row only forward, and commit progress with the data.*
