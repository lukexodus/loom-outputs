## Build an Idempotent Daily Aggregator

### Advance Organizer

**The incident.** A shop's dashboard shows 16,000 cents of revenue for Monday. The orders database says 8,000. The program feeding the dashboard crashed, restarted and received two order events a second time. The nightly row-count check passed, because there was still exactly one row for Monday. The row count was right and the number inside it was wrong.

**Goal.** You will build a **daily aggregator**, a program that turns individual order changes into one total per day. Its final totals must stay the same when events arrive late, out of order or more than once. You will also test that claim by shuffling and repeating events.

**What you build on:**

| Earlier unit | One-sentence refresher |
| --- | --- |
| Aggregates Under Updates and Deletes (ch05.it06) | A changed or deleted row must lose its old contribution, by retract-and-add or by recomputing the window. |
| Watermarks Across Partitions (ch05.it03) | The overall watermark is the minimum of the active partitions' watermarks, so one slow partition holds it back. |
| Apply Changes Transactionally and Idempotently (ch03.it07) | Data changes and progress records must be committed safely, so that a redelivered change does no harm. |

**When this procedure applies.** Use it when you keep summaries per time window (here, one UTC calendar day) and the input rows can be inserted, updated, deleted, delayed or redelivered.

> [!question] Entry Prediction  
> This aggregator skips exact duplicates. It passed a test that sent different orders, once each, in order.
>
> 
>
```python
seen, totals = set(), {}

def handle(e):
    key = (e["order_id"], e["version"])
    if key in seen:
        return
    seen.add(key)
    totals[e["day"]] = totals.get(e["day"], 0) + e["amount_cents"]
```
>
> **(a)** Order A, version 1, is 5,000 cents on Monday. Version 2 corrects it to 7,000 cents on Tuesday. Both events are delivered twice. What does `totals` hold?
>
> **(b)** A different job correctly computes Monday's total of 8,000 and `INSERT`s it into a table with no unique constraint. An operator reruns the job. What does a dashboard that sums Monday's rows show?

> [!check]- Answer & Why  
> **(a)** Monday 5,000 and Tuesday 7,000. The source holds only the 7,000 on Tuesday. The `seen` set blocks exact repeats, but versions 1 and 2 are *different* events, and nothing removes version 1's contribution. `seen` also lives in memory, so a restart forgets it and replays get added again.
>
> **(b)** 16,000. The calculation was correct both times, but the *write* added a second row. Whether a rerun is safe depends on how the result is written.
>
> The test passed because it never sent the inputs that break the code.

---

### Conceptual Why + Worked Example

#### The idea: totals depend on *which* events arrived, not *how*

Build the pipeline as two dependent steps.

1. **Events to current state.** Keep one row per order. Accept an event only if its version is higher than the stored one, as in Version Guards and Tombstones (ch02.it06). The highest version among deliveries 1, 2, 2, 1 is 2, however you arrange them.
2. **Current state to totals.** Compute each day's total from the current rows only. Never compute it from the arriving event or from the old total.

If both steps hold, the final totals depend only on the *set* of events delivered. This assumes that every event arrives at least once, and that one `(order_id, version)` pair always carries the same content.

#### Two new tools

Recomputing every day after every event would be correct but wasteful.

- **Dirty-window tracking** means keeping a saved list of windows whose stored total might no longer match current state. "Dirty" means "needs recomputing". An order that changes day dirties both its **old** day and its **new** day.
- **Idempotent window overwrite** means replacing everything stored for one window with a result computed fresh from current state, in one commit. Running it once or ten times on the same state leaves the same result.

The invariant that ties them together is:

> **Every day whose stored total might disagree with current state is on the dirty list.**

```mermaid
flowchart TD
    E["Change event, possibly late or repeated"] --> G{"Version newer than stored?"}
    G -- "No" --> N["Change nothing"]
    G -- "Yes" --> S
    subgraph C1["Commit 1: apply the event"]
        S["Write the order's current row"] --> M["Mark old day and new day dirty"]
    end
    M -- "any time later" --> D
    subgraph C2["Commit 2: overwrite a dirty day"]
        D["Delete that day's total"] --> I["Insert total computed from current rows"]
        I --> K["Remove the dirty mark"]
    end
```

#### Why the write style matters

| How the total is written | What a rerun does | What happens when a day loses its last order | Safe? |
| --- | --- | --- | --- |
| Append a new row (no unique constraint) | Adds a duplicate row | Old row remains | No |
| `total = total + amount`, unguarded | Adds again | Nothing subtracts the old amount | No |
| Upsert the output of `GROUP BY day` | Writes the same value | `GROUP BY` returns no row, so the old total remains | No |
| Delete the day, insert the fresh result, one commit | Writes the same value | Row is removed | **Yes** |

The upsert you built in Build an Upsert Sink (ch02.it05) handles rows that *exist*. It cannot remove a group that has disappeared.

Retract-and-add can also be correct when it commits together with a version-guarded state change. This unit recomputes because a recompute also erases earlier errors in that day's total, and it handles `MAX`, which cannot be "subtracted".

#### Worked example

This uses SQLite, a small database that ships with Python and needs no server. Save the code as `aggregator.py`. Money is stored as whole cents.

```python
import random
import sqlite3
from datetime import datetime, timezone

SCHEMA = """
CREATE TABLE IF NOT EXISTS orders_current (
    order_id     TEXT PRIMARY KEY,
    version      INTEGER NOT NULL,
    is_deleted   INTEGER NOT NULL,
    order_day    TEXT,
    amount_cents INTEGER
);
CREATE INDEX IF NOT EXISTS orders_by_day ON orders_current (order_day);
CREATE TABLE IF NOT EXISTS dirty_days (day TEXT PRIMARY KEY);
CREATE TABLE IF NOT EXISTS daily_totals (
    day         TEXT PRIMARY KEY,
    total_cents INTEGER NOT NULL,
    order_count INTEGER NOT NULL
);
"""

def open_db(path=":memory:"):
    # isolation_level=None: we write BEGIN and COMMIT ourselves
    db = sqlite3.connect(path, isolation_level=None)
    db.executescript(SCHEMA)
    return db

def utc_day(timestamp):
    moment = datetime.fromisoformat(timestamp)
    return moment.astimezone(timezone.utc).date().isoformat()

def apply_event(db, e):
    deleted = e["op"] == "delete"
    new_day = None if deleted else utc_day(e["ordered_at"])   # business time
    amount = None if deleted else e["amount_cents"]

    db.execute("BEGIN IMMEDIATE")          # take the write lock now
    try:
        old = db.execute(
            "SELECT version, order_day FROM orders_current WHERE order_id = ?",
            (e["order_id"],)).fetchone()

        if old is None or e["version"] > old[0]:              # version guard
            db.execute(
                """INSERT INTO orders_current VALUES (?, ?, ?, ?, ?)
                   ON CONFLICT (order_id) DO UPDATE SET
                       version      = excluded.version,
                       is_deleted   = excluded.is_deleted,
                       order_day    = excluded.order_day,
                       amount_cents = excluded.amount_cents""",
                (e["order_id"], e["version"], int(deleted), new_day, amount))

            old_day = old[1] if old else None
            for day in (old_day, new_day):                    # mark BOTH
                if day is not None:
                    db.execute(
                        "INSERT INTO dirty_days VALUES (?) "
                        "ON CONFLICT (day) DO NOTHING", (day,))
        db.execute("COMMIT")               # state and marks succeed together
    except Exception:
        db.execute("ROLLBACK")
        raise

def refresh_dirty_days(db):
    db.execute("BEGIN IMMEDIATE")
    try:
        days = [row[0] for row in db.execute("SELECT day FROM dirty_days")]
        for day in days:
            db.execute("DELETE FROM daily_totals WHERE day = ?", (day,))
            db.execute(
                """INSERT INTO daily_totals (day, total_cents, order_count)
                   SELECT order_day, SUM(amount_cents), COUNT(*)
                   FROM orders_current
                   WHERE order_day = ? AND is_deleted = 0
                   GROUP BY order_day""", (day,))
            db.execute("DELETE FROM dirty_days WHERE day = ?", (day,))
        db.execute("COMMIT")
    except Exception:
        db.execute("ROLLBACK")
        raise
```

#### Why each step is there

| Step | Failure it prevents |
| --- | --- |
| Day comes from `ordered_at` | A replay next week must not move revenue to next week. |
| `BEGIN IMMEDIATE` before reading | No other writer can change the row between the version check and the write. |
| Version guard | An old or repeated event cannot overwrite newer state. |
| A delete is stored as a tombstone | A late, older insert cannot bring the order back. |
| `old_day` read *before* the write | After the write, the old day is no longer recorded. |
| State and marks share a commit | A crash cannot save the change but lose the reminder to recompute. |
| Delete, then insert | An emptied day disappears instead of keeping a stale total. |
| Mark removed in the same commit as the overwrite | A crash leaves the mark in place, so the work is retried. |

If events come from a log, acknowledge the event only *after* `apply_event` returns (persist, then acknowledge). Delivery is then at-least-once, and the idempotent sink makes the result effectively-once. The delivery itself never becomes exactly-once.

#### Trace a hostile arrival order

| Delivered or run | Guard result | Effect | Dirty days afterwards |
| --- | --- | --- | --- |
| A v1 (Mar 2, 5000) | accept, new order | store A | Mar 2 |
| B v1 (Mar 2, 3000) | accept, new order | store B | Mar 2 |
| refresh |  | Mar 2 = 8000, 2 orders | none |
| A v2 (Mar 3, 7000) | accept, 2 > 1 | A moves day | Mar 2, Mar 3 |
| B v2 delete | accept, 2 > 1 | B becomes a tombstone | Mar 2, Mar 3 |
| A v1 again | reject, 1 < 2 | nothing | Mar 2, Mar 3 |
| refresh |  | Mar 2 removed; Mar 3 = 7000, 1 order | none |
| C v1 (Mar 3, 2000) | accept, new order | store C | Mar 3 |
| refresh |  | **Mar 3 = 9000, 2 orders** | none |

#### Verify it: shuffle and repeat

Add this below the functions and run `python aggregator.py`.

```python
def upsert(order_id, version, ordered_at, cents):
    return {"order_id": order_id, "version": version, "op": "upsert",
            "ordered_at": ordered_at, "amount_cents": cents}

EVENTS = [
    upsert("A", 1, "2026-03-02T23:50:00+00:00", 5000),
    upsert("B", 1, "2026-03-02T09:00:00+00:00", 3000),
    upsert("C", 1, "2026-03-03T08:00:00+00:00", 2000),
    upsert("A", 2, "2026-03-03T00:10:00+00:00", 7000),
    {"order_id": "B", "version": 2, "op": "delete"},
]
EXPECTED = [("2026-03-03", 9000, 2)]      # worked out by hand from source truth

def run(events, seed):
    rng = random.Random(seed)             # same seed, same run
    stream = events + rng.choices(events, k=rng.randint(0, len(events)))
    rng.shuffle(stream)
    db = open_db()
    for e in stream:
        apply_event(db, e)
        if rng.random() < 0.3:            # refresh at unpredictable moments
            refresh_dirty_days(db)
    refresh_dirty_days(db)
    return db.execute("SELECT * FROM daily_totals ORDER BY day").fetchall()

for seed in range(1000):
    result = run(EVENTS, seed)
    assert result == EXPECTED, f"seed {seed}: {result}"
print("1000 shuffled and replayed runs match")
```

Two details make this a real test:

- It compares against an **independently worked-out** answer. Runs that merely agree with each other could all be wrong.
- You should **see it fail once**. Change `(old_day, new_day)` to `(new_day,)` and run it again. Some seeds now leave a stale March 2 total. Then restore the line.

---

### Faded Example

The new requirement is totals per **store and day**, including the largest order. The window key is now the pair `(store_id, day)`.

The tables `orders_current`, `dirty` and `store_totals` now include `store_id`. Order Q moves from store S1 to store S2 on March 5.

```python
# Inside apply_event's transaction
old = db.execute(
    "SELECT version, store_id, order_day FROM orders_current WHERE order_id = ?",
    (e["order_id"],)).fetchone()
if old is None or e["version"] > old[0]:
    write_state(db, e)                     # the same upsert, plus store_id
    old_window = (old[1], old[2]) if old else (None, None)
    new_window = (new_store, new_day)      # (None, None) for a delete
    # BLANK 1: record what needs recomputing

# Inside refresh
for store_id, day in dirty_windows:
    pass  # BLANK 2: overwrite this window
          # BLANK 3: clear its mark
# BLANK 4: which statements must share a commit?
```

> [!question] Fill the four blanks  
> Write the statements. Then say what `store_totals` would show for S1 if Q had been its only order that day.

> [!check]- Answer & Why  
> **Blank 1: mark both pairs.**
>
> 
>
```python
for store_id, day in (old_window, new_window):
    if day is not None:
        db.execute("INSERT INTO dirty (store_id, day) VALUES (?, ?) "
                   "ON CONFLICT DO NOTHING", (store_id, day))
```
>
> S1 lost an order and S2 gained one, so both stored totals are now suspect.
>
> **Blanks 2 and 3:**
>
> 
>
```python
db.execute("DELETE FROM store_totals WHERE store_id = ? AND day = ?",
           (store_id, day))
db.execute("""INSERT INTO store_totals
                  (store_id, day, total_cents, order_count, max_cents)
              SELECT store_id, order_day, SUM(amount_cents),
                     COUNT(*), MAX(amount_cents)
              FROM orders_current
              WHERE store_id = ? AND order_day = ? AND is_deleted = 0
              GROUP BY store_id, order_day""", (store_id, day))
db.execute("DELETE FROM dirty WHERE store_id = ? AND day = ?",
           (store_id, day))
```
>
> `MAX` needs no special handling, because it is recomputed from the orders that remain.
>
> **Blank 4:** For any one window, the delete, the insert and the mark removal share a commit. Separately, the state write and the marks share the apply commit.
>
> **S1:** It has no row. The delete removes the old total and the `GROUP BY` produces nothing to insert.

---

### Boundary Conditions & Failure Modes

> [!question] Predict the crash  
> A "cleanup" commits the order row first, then marks dirty days in a second commit. The program crashes between them. The log redelivers the event. Does the total recover?

> [!check]- Answer & Why  
> No. The stored version already equals the event's version, so the guard rejects the redelivery and marks nothing. The day stays wrong until some other change happens to mark it. The guard that makes replay safe also prevents replay from repairing a half-finished apply. State and marks must share one commit.

Note the asymmetry: marking an *extra* day only wastes work, while *missing* a day leaves a wrong number.

#### Where the guarantee stops

| Condition | What goes wrong | What to do |
| --- | --- | --- |
| Version is arrival time, or two contents share a version | "Newest" depends on delivery order | Use a per-key version assigned by the source that follows change order. An `updated_at` assigned before commit may not. |
| Money stored as floating-point numbers | `0.1+0.2+0.3` and `0.3+0.2+0.1` differ in the last digit | Store integer cents. |
| Old order rows pruned to save space | Recomputing an old day uses only the rows left, so the total collapses | Keep rows for as long as you accept changes. Send older changes to a late-event side output for a deliberate repair. |
| Tombstones removed too early | A replayed insert revives a deleted order | Keep tombstones as long as older events can be replayed. |
| Many days are dirty, for example during a backfill | One long transaction blocks writers | Commit one day at a time. Readers may briefly see a moved order in both days or in neither. |
| Several writers on a server database | An event can arrive during a recompute and its mark can be cleared unprocessed | The code above assumes one writer at a time, which SQLite's write lock enforces. Elsewhere, add explicit locking and test it. |

#### Where watermarks fit

A watermark does not make these totals correct. It decides what **label** a result gets: provisional, or final once the watermark passes the end of the day plus the allowed lateness. A change accepted after that still dirties the day and produces a restated result. Any interleaving of partitions is just another arrival order.

#### What the shuffle test does not prove

- It does not crash the program inside a transaction. Use your crash-point matrix and fault injection for that.
- It does not run two writers at once.
- It cannot detect an event that never arrives. Compare per-day sums and counts against the source. Counting rows in `daily_totals` cannot reveal a wrong amount.

---

### Exit Check (Unassisted Problem & Transfer)

Work without scrolling back to the code.

> [!question] Problem 1: trace it  
> The tables start empty. Events arrive in this order, with one refresh at the end.
>
> 1. X v2, May 11, 400
> 2. X v1, May 10, 400
> 3. Y v1, May 10, 100
> 4. X v3, delete
> 5. X v2, May 11, 400 (again)
> 6. Y v2, May 11, 150
>
> Which events are accepted? Which days does each one mark? What does `daily_totals` hold after the refresh?

> [!check]- Answer & Why
>
| Event | Result | Days marked | Why |
| --- | --- | --- | --- |
| 1 | accept | May 11 | New order |
| 2 | reject | none | 1 < 2 |
| 3 | accept | May 10 | New order |
| 4 | accept | May 11 | 3 > 2, so the old day is affected |
| 5 | reject | none | 2 < 3, the tombstone holds |
| 6 | accept | May 10 and May 11 | Y leaves one day and joins the other |
>
> Final table: **May 11 = 150, 1 order**. There is no May 10 row. May 10 was marked, deleted, and nothing qualified for reinsertion.

> [!question] Problem 2: a new situation  
> A fraud model needs `failed_logins` per user per UTC day. Login-failure events never change or get deleted. Each has a deterministic `event_id`, a `user_id` and an `occurred_at` time. They arrive late and are sometimes duplicated.
>
> Design the tables, the apply step and the refresh step. State which part of the order aggregator you no longer need, and why.

> [!check]- Answer & Why  
> **Tables:** `failures(event_id PRIMARY KEY, user_id, day)`, `dirty(user_id, day)` with a composite primary key, and `features(user_id, day, failed_logins)` with the same kind of key.
>
> **Apply, in one commit:**
>
> 
>
```python
cur = db.execute(
    "INSERT INTO failures VALUES (?, ?, ?) ON CONFLICT (event_id) DO NOTHING",
    (e["event_id"], e["user_id"], utc_day(e["occurred_at"])))
if cur.rowcount == 1:          # 1 means a new row was really inserted
    db.execute("INSERT INTO dirty VALUES (?, ?) ON CONFLICT DO NOTHING",
               (e["user_id"], utc_day(e["occurred_at"])))
```
>
> **Refresh, in one commit per window:**
>
> 
>
```python
db.execute("DELETE FROM features WHERE user_id = ? AND day = ?",
           (user_id, day))
db.execute("""INSERT INTO features
              SELECT user_id, day, COUNT(*) FROM failures
              WHERE user_id = ? AND day = ?
              GROUP BY user_id, day""", (user_id, day))
db.execute("DELETE FROM dirty WHERE user_id = ? AND day = ?",
           (user_id, day))
```
>
> **Not needed:** the version guard, tombstones and old-day marking. An immutable fact has one version and never moves, so a unique `event_id` is enough to absorb duplicates.
>
> **Still needed:** event-time bucketing, the shared apply commit and the window overwrite. A late event changes an earlier day's feature, so consumers should expect restated values.
>
> If the source ever starts correcting or deleting these events, this simplification stops being valid.

---

### Retention Anchors

**Decision triggers**

- "This total can be affected by late or changed rows" → track dirty windows.
- "This job might run twice" → overwrite the window from current state.
- "A row can move between windows" → mark the old and the new window.
- "A day can become empty" → delete, then insert.

**Invariants**

- A window that might be wrong is on the dirty list.
- State changes and their dirty marks commit together.
- A window's overwrite and its mark removal commit together.
- Totals are computed from current state, never from the previous total.

**Common traps**

- *"Rerunning is safe."* Only if the write replaces the previous result.
- *"It passed the test."* Ordered, unique input tests neither lateness nor replay. Shuffle, repeat, and compare with a known answer.
- *"I deduplicate, so I'm covered."* Deduplication does not retract an older version.
- *"The row count matches."* A matching row count says nothing about the amounts inside the rows.
