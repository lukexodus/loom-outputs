## Aggregates Under Updates and Deletes

### Advance Organizer

**The incident.** A shop's daily revenue dashboard is fed by change data capture (CDC). For each event, the handler runs one line:

```python
totals[day] = totals.get(day, 0) + event["after"]["cents"]
```

It passes testing, where orders are only created. In production, staff discount orders, fix wrong order dates and delete test orders, and a consumer restart redelivers some events. The dashboard then reports far more revenue than the source database holds, and nothing crashes.

**Goal.** Keep a stored total true when source rows are inserted, updated, deleted or delivered twice. You will derive the rule and code it two ways.

**When this applies.** Use it whenever a stored number (a sum, count, average or maximum) is built from rows that can change after you first counted them.

**Refreshers**

- **Late events:** an event arriving after its window was finalized can be dropped, diverted or used to correct the result. This unit is about making corrections.
- **Change events:** each carries an operation type, row images from before and after the change, and a source position.
- **Effectively-once:** delivery may repeat, but the final result must look as if each change applied once.

**Two words used throughout.** A row's **contribution** is what that row adds to a total. To **retract** a contribution is to take it back out.

> [!question] Entry Prediction  
> Both totals start empty. Events arrive top to bottom. `c` means create, `u` update, `d` delete, and `pos` is the source position.
>
| pos | op | order | before (day, cents) | after (day, cents) |
| --- | --- | --- | --- | --- |
| 10 | c | 1 | none | Mar 1, 500 |
| 20 | c | 2 | none | Mar 1, 300 |
| 30 | u | 1 | Mar 1, 500 | Mar 1, 450 |
| 40 | u | 2 | Mar 1, 300 | Mar 2, 300 |
| 50 | d | 1 | Mar 1, 450 | none |
| 30 (again) | u | 1 | Mar 1, 500 | Mar 1, 450 |
>
> 1. What is the true revenue for each day?
> 2. What does the add-only line above report? (It skips deletes, which have no `after`.)
> 3. A colleague's fix is "subtract `before`, then add `after`". What does it report for Mar 1?

> [!check]- Answer & Why
>
> 1. **Mar 1: 0. Mar 2: 300.** Order 1 was deleted, and order 2 now belongs to Mar 2.
> 2. **Mar 1: 1700. Mar 2: 300.** Mar 1 received 500 + 300 + 450 + 450. Nothing was ever taken out.
> 3. **Mar 1: -50.** It is correct through position 50, where Mar 1 reaches 0. The repeated update then subtracts 500 and adds 450 a second time.
>
> Question 2 shows that **adding new rows is not enough**. Question 3 shows that **retraction alone is not safe under duplicate delivery**.

### Conceptual Why + Worked Example

#### Step 1: Derive the rule

A total is the sum of every row's contribution. Pick one row that contributes $a$, and call the sum of all the other rows $R$:

$$
T_{old} = R + a
$$

That row changes and now contributes $b$. The others did not change:

$$
T_{new} = R + b
$$

The first equation gives $R = T_{old} - a$. Substitute it into the second:

$$
T_{new} = T_{old} - a + b
$$

In words: **new total = old total − old value + new value**. You retract the old contribution and add the new one. Every kind of change fits this one shape:

| Change | Retract $a$ | Add $b$ |
| --- | --- | --- |
| Insert | nothing | new value |
| Update, same day | old value from that day | new value to that day |
| Update, day moves | old value from **old** day | new value to **new** day |
| Delete | old value from its day | nothing |

A row count follows the same rule, with each contribution equal to 1.

#### Step 2: See a row move between days

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" style="width:100%;max-width:640px;color:inherit" font-family="sans-serif" font-size="14">  
<title>Order 2 moves between days (svg_diagram)</title>  
<rect x="20" y="40" width="220" height="140" rx="8" fill="none" stroke="currentColor" stroke-width="1.5" />  
<rect x="400" y="40" width="220" height="140" rx="8" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="130" y="28" text-anchor="middle" fill="currentColor">Mar 1 bucket</text>  
<text x="510" y="28" text-anchor="middle" fill="currentColor">Mar 2 bucket</text>  
<text x="130" y="72" text-anchor="middle" fill="currentColor">order 1: 450</text>  
<rect x="60" y="90" width="140" height="34" rx="5" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="130" y="112" text-anchor="middle" fill="currentColor">order 2 left</text>  
<rect x="440" y="90" width="140" height="34" rx="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="510" y="112" text-anchor="middle" fill="currentColor">order 2: 300</text>  
<path d="M205,107 L434,107" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr)" />  
<text x="320" y="95" text-anchor="middle" fill="currentColor">position 40</text>  
<text x="130" y="162" text-anchor="middle" fill="currentColor">750 − 300 = 450</text>  
<text x="510" y="162" text-anchor="middle" fill="currentColor">0 + 300 = 300</text>  
<text x="320" y="200" text-anchor="middle" fill="currentColor">one event, two totals, one transaction</text>  
</svg>

If you only update the day named in `after`, Mar 1 keeps the 300 forever and the money is counted twice.

#### Step 3: Decide where the old value comes from

The tempting source is the event's `before` image. Two problems rule it out as your foundation:

- **It may be missing.** The replica identity setting decides what the log records. In PostgreSQL's default setting, an update carries no old values unless a key column changed, and a delete carries only the old key.
- **It describes the source, not your total.** You need to retract what *you actually added*. On a duplicate, `before` still says 500 although you already replaced it with 450.

So the sink keeps its own memory, a table called `contributions`, with one row per order:

| Column | Meaning |
| --- | --- |
| `order_id` | which order |
| `day`, `cents` | what this order currently adds; empty (NULL) if nothing |
| `pos` | position of the last change applied to this order |

A deleted order keeps its row with `day` and `cents` empty. This is a **tombstone**: it remembers the position, so an old event cannot bring the order back.

#### Step 4: Make "twice" equal "once"

`total = total + 450` is an increment, so running it twice changes the answer. The transport cannot save you: a crash between doing the work and acknowledging it causes redelivery. An "exactly-once" label on a queue does not make your sink's increment idempotent.

Two protections are needed together:

1. **Position guard:** if the event's `pos` is not greater than the stored `pos` for that order, do nothing.
2. **One transaction:** the `contributions` row and the daily total commit together or not at all. Otherwise a crash between them either loses the adjustment or repeats it.

```mermaid
flowchart TD
    E[Change event] --> R[Read my stored contribution]
    R --> G{Event pos greater than stored pos?}
    G -- No --> S[Skip: duplicate or older]
    G -- Yes --> W[Save new contribution and pos]
    W --> C{Which method?}
    C -- Incremental --> I[Subtract old, add new]
    C -- Recompute --> A[Re-sum each affected day]
    I --> K[COMMIT all writes together]
    A --> K
```

#### Step 5: The shared code

This runs as written using Python's built-in SQLite. Money is stored as whole cents, so no rounding error builds up.

```python
import sqlite3
from datetime import datetime, timezone

def setup():
    db = sqlite3.connect(":memory:")
    db.executescript("""
    CREATE TABLE contributions (
        order_id TEXT PRIMARY KEY, day TEXT, cents INTEGER, pos INTEGER NOT NULL);
    CREATE INDEX contributions_day ON contributions (day);
    CREATE TABLE daily_revenue (
        day TEXT PRIMARY KEY, cents INTEGER NOT NULL, orders INTEGER NOT NULL);
    """)
    return db

def day_of(ordered_at):          # business time -> UTC calendar day
    return datetime.fromisoformat(ordered_at).astimezone(timezone.utc).date().isoformat()

def contribution(ev):            # what should this order count as AFTER the event?
    if ev["op"] == "d":
        return None              # a deleted order counts as nothing
    return (day_of(ev["after"]["ordered_at"]), ev["after"]["cents"])

def save(cur, order_id, new, pos):
    day, cents = new if new else (None, None)
    # "excluded" means the row we just tried to insert
    cur.execute("""
        INSERT INTO contributions (order_id, day, cents, pos) VALUES (?, ?, ?, ?)
        ON CONFLICT (order_id) DO UPDATE SET
            day = excluded.day, cents = excluded.cents, pos = excluded.pos
    """, (order_id, day, cents, pos))

def swap_contribution(cur, ev, new):
    cur.execute("SELECT day, cents, pos FROM contributions WHERE order_id = ?",
                (ev["order_id"],))
    row = cur.fetchone()
    if row is not None and ev["pos"] <= row[2]:
        return False, None       # stale: already applied, or older than what we have
    old = None
    if row is not None and row[0] is not None:
        old = (row[0], row[1])   # exactly what we added last time
    save(cur, ev["order_id"], new, ev["pos"])
    return True, old
```

Notice that the code never reads `before`, and treats create and update the same way. The stored row says what was counted.

#### Step 6a: Retract the old contribution and add the new

This **incremental** version adjusts the stored total by the difference.

```python
def add(cur, day, cents, orders):     # negative numbers retract
    cur.execute("""
        INSERT INTO daily_revenue (day, cents, orders) VALUES (?, ?, ?)
        ON CONFLICT (day) DO UPDATE SET
            cents  = daily_revenue.cents  + excluded.cents,
            orders = daily_revenue.orders + excluded.orders
    """, (day, cents, orders))

def apply_incremental(db, ev):
    with db:   # commits if the block finishes; rolls back if an exception escapes
        cur = db.cursor()
        new = contribution(ev)
        fresh, old = swap_contribution(cur, ev, new)
        if not fresh:
            return
        if old:
            add(cur, old[0], -old[1], -1)   # retract from the OLD day
        if new:
            add(cur, new[0], new[1], 1)     # add to the NEW day
```

#### Step 6b: Recompute the affected window

Here the **window** is one day. The **affected** windows are the old day and the new day: one for most events, two for a move. Instead of adjusting their totals, sum each one again from the stored contributions.

```python
def recompute(cur, day):
    # COALESCE(x, 0) means: use 0 if x is empty (a day with no orders left)
    cur.execute("SELECT COALESCE(SUM(cents), 0), COUNT(*) FROM contributions WHERE day = ?",
                (day,))
    cents, orders = cur.fetchone()
    cur.execute("""
        INSERT INTO daily_revenue (day, cents, orders) VALUES (?, ?, ?)
        ON CONFLICT (day) DO UPDATE SET cents = excluded.cents, orders = excluded.orders
    """, (day, cents, orders))              # assignment, not increment

def apply_recompute(db, ev):
    with db:
        cur = db.cursor()
        new = contribution(ev)
        fresh, old = swap_contribution(cur, ev, new)
        if not fresh:
            return
        days = set()                        # a set keeps each day only once
        for item in (old, new):
            if item:
                days.add(item[0])
        for day in days:
            recompute(cur, day)
```

#### Step 7: Replay the incident

```python
def change(op, pos, order_id, date=None, cents=None):
    after = None
    if op != "d":
        after = {"ordered_at": date + "T09:00:00+00:00", "cents": cents}
    return {"op": op, "pos": pos, "order_id": order_id, "after": after}

update_30 = change("u", 30, "1", "2026-03-01", 450)
stream = [
    change("c", 10, "1", "2026-03-01", 500),
    change("c", 20, "2", "2026-03-01", 300),
    update_30,
    change("u", 40, "2", "2026-03-02", 300),
    change("d", 50, "1"),
    update_30,                              # redelivered
]

for apply in (apply_incremental, apply_recompute):
    db = setup()
    for ev in stream:
        apply(db, ev)
    print(db.execute("SELECT * FROM daily_revenue ORDER BY day").fetchall())
```

Both lines print `[('2026-03-01', 0, 0), ('2026-03-02', 300, 1)]`. Here is why, event by event (totals shown as cents / orders):

| pos | Retracted | Added | Mar 1 | Mar 2 |
| --- | --- | --- | --- | --- |
| 10 | nothing | Mar 1, 500 | 500 / 1 | no row |
| 20 | nothing | Mar 1, 300 | 800 / 2 | no row |
| 30 | Mar 1, 500 | Mar 1, 450 | 750 / 2 | no row |
| 40 | Mar 1, 300 | Mar 2, 300 | 450 / 1 | 300 / 1 |
| 50 | Mar 1, 450 | nothing | 0 / 0 | 300 / 1 |
| 30 again | skipped: 30 ≤ 50 | skipped | 0 / 0 | 300 / 1 |

#### Which version should you use?

| Question | Incremental | Recompute |
| --- | --- | --- |
| Work per event | a few small writes | reads every row in the affected day |
| Duplicate protection for the total | depends entirely on the guard | re-summing gives the same answer |
| A total that is already wrong | stays wrong by that amount | repaired when the day is next recomputed |
| Works for maximum or minimum | no | yes |

Recompute still needs the guard, because an old event must not overwrite a newer row in `contributions`.

**Verify the invariant.** For every day, the stored total must equal a fresh sum of the contributions:

```sql
SELECT day, SUM(cents), COUNT(*) FROM contributions
WHERE day IS NOT NULL GROUP BY day;
```

A day missing from this result should read 0 / 0 in `daily_revenue`. This check tests the total against the sink's rows. You still need reconciliation to test those rows against the source.

### Faded Example

New rule: **only orders with status `paid` count.** Fill the four blanks. This reuses `day_of`, `save` and `add`.

> [!question] Fill the blanks, then trace
>
> 
>
```python
def contribution(ev):                      # paid orders only
    if ev["op"] == "d" or ________:        # Blank 1
        return None
    return (day_of(ev["after"]["ordered_at"]), ev["after"]["cents"])

def apply_paid(db, ev):
    with db:
        cur = db.cursor()
        cur.execute("SELECT day, cents, pos FROM contributions WHERE order_id = ?",
                    (ev["order_id"],))
        row = cur.fetchone()
        if row is not None and ________:   # Blank 2
            return
        old = None
        if row is not None and row[0] is not None:
            old = (row[0], row[1])
        new = contribution(ev)
        save(cur, ev["order_id"], new, ev["pos"])
        if old:
            add(cur, ________)             # Blank 3
        if new:
            add(cur, ________)             # Blank 4
```
>
> Order 7 is dated Apr 5. Give the Apr 5 total after each event:  
> pos 100 create (pending, 200) → pos 110 update (paid, 200) → pos 120 update (paid, 260) → pos 110 again → pos 130 update (refunded, 260).
>
> Also: why save a row at position 100, when a pending order counts as nothing?

> [!check]- Answer & Why
>
> 1. `ev["after"]["status"] != "paid"`. An unpaid order is treated like a deleted one for this total. The delete test comes first, so `after` is never read when it is empty.
> 2. `ev["pos"] <= row[2]`. Equal means duplicate and smaller means older. Both must be skipped.
> 3. `old[0], -old[1], -1`. Retract the stored value from the stored day.
> 4. `new[0], new[1], 1`.
>
| Event | Apr 5 (cents / orders) | Why |
| --- | --- | --- |
| 100 | no row | nothing counted yet |
| 110 | 200 / 1 | became paid, so it is added |
| 120 | 260 / 1 | retract 200, add 260 |
| 110 again | 260 / 1 | skipped: 110 ≤ 120 |
| 130 | 0 / 0 | retract 260, add nothing |
>
> The row saved at 100 records the position. Without it, the guard has nothing to compare against for older events.

### Boundary Conditions & Failure Modes

#### Some aggregates cannot be retracted

A day holds 500 and 300, so the maximum is 500. Delete the 500. Nothing in "maximum = 500" tells you the next largest value is 300. Recompute from the rows. Minimums and counts of distinct values have the same problem. Sums and counts retract cleanly, and an average can be kept as a sum and a count.

#### Recompute can lose a change when workers run together

In PostgreSQL's default isolation (`READ COMMITTED`, where a query sees only data committed before it began):

| Step | Worker A | Worker B |
| --- | --- | --- |
| 1 | changes order 1 | changes order 2, same day |
| 2 | sums the day, not seeing B's change | sums the day, not seeing A's change |
| 3 |  | writes its total and commits |
| 4 | overwrites with its own sum, losing B's change |  |

Fix it by using one writer per day, or by locking the day's total row (creating it first if needed) *before* summing. For two-day moves, lock in date order so two workers cannot each wait on the other.

The incremental `cents = cents + x` is applied by the database under a row lock, so it does not have this problem. Both methods also need one worker per order, which partitioning by `order_id` provides.

#### Other ways it breaks

| Failure | What happens | Defence |
| --- | --- | --- |
| Positions do not increase per order (new source server, reset numbering) | valid changes are skipped as stale | use comparable positions; rebuild from a new snapshot when numbering resets |
| Snapshot rows carry no position | the guard cannot order them against the log | stamp them with the handoff position |
| Tombstones purged too early | an old redelivery brings a deleted order back | keep them longer than any possible replay |
| Order ID changes, only the new key is applied | the old contribution stays forever | treat it as delete of old key plus insert of new |
| Timestamps without a zone, or a different day rule in one code path | rows land in the wrong day | require offsets; define "day" once (UTC here) |
| Correction hits a finalized day | a published number changes | mark it restated, or divert it under your lateness policy |

#### Two checks that give false comfort

- **Row counts.** If the update at position 30 were lost, source and sink would still hold two orders each. Mar 1 would read 800 instead of 750. Counting rows cannot detect a wrong value, so compare sums per day as well.
- **Polling `updated_at`.** A hard-deleted row is no longer there to be returned by the query. The sink never learns that it must retract.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace without help  
> Start empty. Events arrive in this order, and A and B are different orders.
>
> 1. pos 1: create A, Jun 10, 100
> 2. pos 2: create B, Jun 10, 70
> 3. pos 4: update A to Jun 11, 130
> 4. pos 3: update B to Jun 10, 90
> 5. pos 4: update A (redelivered)
> 6. pos 5: delete A
> 7. pos 4: update A (redelivered)
>
> (a) Give the final totals and the contents of `contributions`.  
> (b) What would the add-only handler report?  
> (c) A teammate guards with one global "highest position seen" in place of one per order. What goes wrong?

> [!check]- Answer & Why  
> **(a)** Jun 10: 90 cents, 1 order. Jun 11: 0, 0. Stored rows: A is (empty, empty, pos 5), and B is (Jun 10, 90, pos 3).
>
> Position 4 moves A, retracting 100 from Jun 10 and adding 130 to Jun 11. Position 3 is still new *for B*. The first redelivery is skipped (4 ≤ 4), the delete retracts 130, and the last redelivery is skipped (4 ≤ 5).
>
> **(b)** Jun 10: 100 + 70 + 90 = 260. Jun 11: 130 × 3 = 390.
>
> **(c)** B's update at position 3 arrives after position 4 and is wrongly dropped, leaving Jun 10 at 70. Order is only guaranteed per key, such as within one partition, so the guard must be per key.

> [!question] Problem 2: Transfer to a new case  
> A recommendation model uses two features per product: **average rating** and **highest rating**. Reviews live in a transactional database. Users edit and delete them. Staff also merge duplicate product listings, which changes a review's `product_id`. The source uses PostgreSQL's default replica identity.
>
> (a) What does the sink store per review?  
> (b) Write the `contribution` function (`after` has `product_id` and `stars`).  
> (c) Which method computes each feature, and which products are affected by an event?  
> (d) Product P has reviews of 5 and 3 stars. The 5-star review moves to product Q, which has none. What are P's and Q's features?

> [!check]- Answer & Why  
> **(a)** `review_id` (primary key), `product_id`, `stars`, `pos`. The stored row replaces the old values that the source does not send.
>
> **(b)**
>
> 
>
```python
def contribution(ev):
    if ev["op"] == "d":
        return None
    return (ev["after"]["product_id"], ev["after"]["stars"])
```
>
> **(c)** Highest rating needs recompute. Average can be incremental (keep sum and count), but recomputing both with `SUM`, `COUNT` and `MAX` in one query is a simple, sound choice. The affected products are the one in the stored row and the one in the new contribution. Index `product_id`, apply the per-review guard, and commit everything together.
>
> **(d)** P: average 3, highest 3. Q: average 5, highest 5. A merge is the same move as changing days, with `product_id` as the group.
>
> If a product loses its last review, store both features as empty, not 0. A model would read 0 as a terrible rating, when the truth is that there is no rating.

### Retention Anchors

**Decision triggers**

- A counted row can be updated or deleted → plan retraction.
- The grouping column can change (day, product, region) → update both the old and new group.
- The aggregate is a maximum, minimum or distinct count → recompute.
- Affected windows are small and correctness matters more than per-event cost → prefer recompute.

**Invariants**

- New total = old total − old contribution + new contribution.
- Retract what you *added*, as recorded by your sink.
- An event at or below a key's stored position changes nothing.
- The stored contribution and the total commit together.
- Each total equals a fresh aggregate of the stored contributions.

**Error traps**

- "Only new rows matter." Updates and deletes change old totals.
- "I subtract before I add, so duplicates are fine." Without a guard, a repeat applies the difference again.
- "Exactly-once transport handles it." Your sink's effect must still be idempotent.
- "Row counts match, so the data is right." Values can still be wrong.
