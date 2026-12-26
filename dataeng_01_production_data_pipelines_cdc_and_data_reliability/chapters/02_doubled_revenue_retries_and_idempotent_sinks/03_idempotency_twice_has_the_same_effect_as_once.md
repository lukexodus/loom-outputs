## Idempotency: Twice Has the Same Effect as Once

### Advance Organizer

In the revenue incident, a load was retried and the same sales were counted again. The previous unit showed why retries happen: **a sender that gets no reply cannot tell a lost request from a lost confirmation**, so a careful sender sends again.

If repeats will arrive, the fix has to include the **sink**, the place the pipeline writes to.

| Part of the pipeline | What it can do about repeats |
| --- | --- |
| Source and sender | Resend until a confirmation arrives |
| Network | Lose a request or a reply |
| **Sink write (this unit)** | **Make a second application change nothing** |

By the end, you should be able to take any write, apply it twice by hand, say whether the final state changed, and rewrite it if it did.

Here, **state** means the data stored right now: every row and every value. Examples use SQL, with SQLite for the Python script.

> [!question] Entry Prediction  
> Each write below succeeds, its confirmation is lost, and it is sent again a minute later. Which ones leave the same state as running once?
>
> - **A.** `UPDATE orders SET status = 'shipped' WHERE order_id = 501`
> - **B.** `UPDATE products SET stock = stock - 1 WHERE product_id = 7`
> - **C.** `DELETE FROM orders WHERE order_id = 501`
> - **D.** `UPDATE orders SET updated_at = CURRENT_TIMESTAMP WHERE order_id = 501`

> [!check]- Answer & Why  
> **A and C** leave the same state. A says what the status should be, and it already is that. C says order 501 should be gone, and it already is.
>
> **B** removes another item from stock. **D** stores the time of the *second* run, which is a minute later than the first. D looks like a simple "set this value" write, but the value it sets is different on each attempt.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two kinds of button

Press an elevator call button three times while you wait. One elevator is still called. Now press a vending machine button three times, paying each time. You get three cans.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Side-by-side drawing: three presses of an elevator call button bring one elevator, while three paid presses of a vending button produce three cans.](Attachments/ch02_it03_v1.jpg)
*Repeating a call keeps one result; repeating a purchase piles up results.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

The mapping is this:

- A **press** is one delivery of a write.
- The **call button** is a write that asks for a particular condition: "an elevator is wanted here."
- The **vending button** is a write that asks for a change: "one more can."

The analogy has a limit. After the elevator arrives and leaves, another press calls it again. A repeat is harmless only if you also think about **what happened between the two presses**. We return to this under replay safety.

#### Representational: the same retry, two writes

A day's revenue total is 500. An order for 40 arrives, the write succeeds, the confirmation is lost, and the sender retries.

```mermaid
flowchart LR
  subgraph INC["Increment: add 40"]
    A1["total 500"] -->|"first try"| A2["total 540"]
    A2 -->|"retry"| A3["total 580, wrong"]
  end
  subgraph ASG["Assignment: set to 540"]
    B1["total 500"] -->|"first try"| B2["total 540"]
    B2 -->|"retry"| B2
  end
```

In the lower path, the retry arrow leads **back to the same state**. That loop is the picture to remember.

Notice also that the wrong path added no rows. A check that only counts rows would pass while the revenue is wrong.

#### Abstract: the rule

Call the current state $s$ and the write $w$. Then $w(s)$ means "the state after applying $w$ to $s$."

An **idempotent operation** is one where applying it twice gives the same state as applying it once, from every starting state:

$$
w(w(s)) = w(s)
$$

The two common shapes behave differently:

| Shape | Meaning | One application | Two applications |
| --- | --- | --- | --- |
| **Assignment** | "Make the value $c$" | $c$ | $c$ |
| **Increment** | "Add $k$ to whatever is there" | $x + k$ | $x + 2k$ |

Here $x$ is the old value. Whenever $k$ is not zero, $x + 2k$ differs from $x + k$.

"Increment" covers any change **relative to the old state**: subtracting stock, raising a price by 10%, or appending another copy of a row.

### First-Principles Mechanism & Misconceptions

#### The hand test

1. Write down a small starting state.
2. Apply the write once. Record state 1.
3. Apply the **same write with the same inputs** to state 1. Record state 2.
4. Compare every row and value. A difference means the write is not idempotent.

One difference is enough to prove a write is not idempotent. One match does not prove that it is, because you may have picked a lucky starting state or lucky timing. So also ask **why** it matches: can anything the write uses change between attempts?

For example, SQLite's `CURRENT_TIMESTAMP` records whole seconds. Two runs of write D within the same second would look identical, while a later retry would not.

#### Worked example: rewriting an increment

The original write is:

```sql
UPDATE daily_revenue SET total = total + 40 WHERE day = '2026-12-26';
```

**Step 1: test it.** Start at 500. The first run gives 540 and the second gives 580. It fails.

**Step 2: find the cause.** The new `total` is built from the old `total`, which the first attempt already changed.

**Step 3: find a source for the value that the retry does not push forward.** Keep one row per order in a `sales` table, then calculate the total from those rows.

```sql
BEGIN;
DELETE FROM sales WHERE order_id = 501;
INSERT INTO sales (order_id, day, amount) VALUES (501, '2026-12-26', 40);
UPDATE daily_revenue
SET total = (SELECT SUM(amount) FROM sales WHERE day = '2026-12-26')
WHERE day = '2026-12-26';
COMMIT;
```

| Line | Why it is there |
| --- | --- |
| `DELETE` | Removes whatever an earlier attempt left for order 501 |
| `INSERT` | Puts exactly one row for order 501 back |
| `UPDATE` | **Assigns** a freshly calculated total |
| `BEGIN` ... `COMMIT` | Keeps the three changes all-or-nothing |

**Step 4: test again.** Before: the day's sales add up to 500. First run: 540. Second run: order 501 is removed, reinserted, and the total is again 540. It passes.

This rewrite relies on two facts: `order_id` is the same on every attempt and means one sale, and `sales` holds all of that day's orders.

#### Misconception 1: "Idempotent means the code runs only once"

> [!question] Predict  
> A sink uses an idempotent write. The confirmation is lost twice. How many times can the sink execute the write?

> [!check]- Answer & Why  
> **Three times**: the original and two retries.
>
> **Refute:** idempotency does not stop execution or delivery. It is a property of what execution does to the state.
>
> **Repair:** say "it may run many times, and the state ends as if it ran once." The rule extends past two: if the second run changes nothing, the third starts from the same state and also changes nothing.

This matters when a system is advertised as handling each message "exactly once." Resending can give at-least-once delivery, but it cannot by itself stop repeats. For a correct result, the sink still has to make those repeats harmless.

#### Misconception 2: "Every UPDATE is idempotent"

> [!question] Predict  
> This Python function ends in an assignment. Is retrying the function safe?
>
> 
>
```python
def add_sale(cur, day, amount):
    cur.execute("SELECT total FROM daily_revenue WHERE day = ?", (day,))
    old_total = cur.fetchone()[0]
    new_total = old_total + amount
    cur.execute("UPDATE daily_revenue SET total = ? WHERE day = ?",
                (new_total, day))
```

> [!check]- Answer & Why  
> **No.** The first call reads 500 and writes 540. The retry reads 540 and writes 580.
>
> **Refute:** the final `UPDATE` looks like an assignment, but the function as a whole is an increment.
>
> **Repair:** test **the whole thing that gets retried**. If the retry repeats the read, the calculation and the write, test all three together.

#### From one write to replay safety

A **replay** is running earlier work again. **Replay safety** means that the replays your system can actually produce leave the sink correct. Ask three questions:

| Question | Danger it finds |
| --- | --- |
| What if it replays right after succeeding? | Increments and appended duplicates |
| What if it replays after stopping halfway? | Finished steps being applied again |
| What if it replays after **newer** writes? | An old value overwriting a new one |

The third question goes beyond idempotency. Suppose write A sets an order to `paid`, and write B later sets it to `shipped`. Both are idempotent. But the sequence A, B, then A again ends at `paid`, which is stale. Replaying A and then B, in order, would end at `shipped`.

So **idempotent is necessary protection against immediate repeats, but it does not make every replay safe**. Guarding against old messages arriving late needs an extra comparison, which this unit does not cover.

#### Replay-safe loading in code

A **backfill** is a rerun that loads or repairs data for a past period. One replay-safe pattern is to replace that period as a whole. This script compares it with appending:

```python
import sqlite3

con = sqlite3.connect(":memory:")  # temporary practice database
con.execute("CREATE TABLE sales (order_id INTEGER, day TEXT, amount INTEGER)")

def load_append(rows):
    cur = con.cursor()
    for row in rows:
        cur.execute("INSERT INTO sales VALUES (?, ?, ?)", row)
    con.commit()

def load_replace_day(day, rows):
    cur = con.cursor()
    try:
        cur.execute("DELETE FROM sales WHERE day = ?", (day,))
        for row in rows:
            if row[1] != day:
                raise ValueError("row is outside the day being replaced")
            cur.execute("INSERT INTO sales VALUES (?, ?, ?)", row)
        con.commit()
    except Exception:
        con.rollback()
        raise

def total():
    return con.execute("SELECT SUM(amount) FROM sales").fetchone()[0]

batch = [(501, "2026-12-26", 40), (502, "2026-12-26", 60)]

load_append(batch)
load_append(batch)                     # retry
print(total())                         # 200: doubled

load_replace_day("2026-12-26", batch)
print(total())                         # 100: repaired
load_replace_day("2026-12-26", batch)  # retry
print(total())                         # 100: unchanged
```

Two boundaries matter:

- **The batch must be the complete day.** If it holds only some of the day's orders, the delete removes the others and they are not restored.
- **Every inserted row must fall inside what was deleted.** A row from another day would survive the next delete and be inserted again, hence the `ValueError` check.

### Contrasting Cases

| Write | Second run | Idempotent? | What decides it |
| --- | --- | --- | --- |
| `SET status = 'shipped' WHERE order_id = 501` | Sets the same value | Yes | Fixed assignment |
| `SET price = price * 1.1` | Raises the price again | No | Depends on old price |
| `DELETE FROM orders WHERE order_id = 501` | Finds nothing | Yes | Fixed target |
| `DELETE FROM orders WHERE order_id = (SELECT MIN(order_id) FROM orders)` | Deletes the next-oldest ID | **No** | Target moves |
| `INSERT` into a table that accepts duplicates | Adds another row | No | Appends |
| `SET loaded_at = CURRENT_TIMESTAMP` | Records a later time | No | Input changes |
| `SET amount = amount + 5, fee_added = 1 WHERE order_id = 501 AND fee_added = 0` | Matches no row | **Yes** | First run switches off its own condition |

The last row shows that spotting `+` is only a warning. **The state comparison gives the verdict.**

Two further points:

- A `DELETE` may report one affected row the first time and zero the second. The reports differ, but the state does not.
- If a primary key makes a repeated `INSERT` fail, the data does not change. The retrying program must still recognize and handle that error, and must not treat every error as a harmless duplicate.

#### Faded example: complete the rewrite

A shipment message currently runs `on_hand = on_hand - units`. The `stock` table also stores `received`, the complete count of units ever received for that product. The `shipments` table stores every shipment out.

> [!question] Fill the two blanks, then explain why a retry is harmless
>
> 
>
```sql
BEGIN;
DELETE FROM shipments WHERE ______;
INSERT INTO shipments (shipment_id, product_id, units) VALUES (88, 7, 3);
UPDATE stock SET on_hand = ______ WHERE product_id = 7;
COMMIT;
```

> [!check]- Answer & Why
>
> 
>
```sql
DELETE FROM shipments WHERE shipment_id = 88;
-- and, in the UPDATE:
SET on_hand = received - (SELECT SUM(units) FROM shipments WHERE product_id = 7)
```
>
> The retry leaves one row for shipment 88, so the sum is unchanged. `on_hand` is then assigned from values that the retry has not pushed forward. This assumes `shipment_id` stays the same across attempts.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain how a sender that retries can inflate revenue, and what an idempotent sink write changes.

> [!check]- Answer & Why  
> The sink commits, the confirmation is lost, and the sender cannot know that the write succeeded, so it resends. An increment or append then applies the effect again. An idempotent write still receives and runs the repeat, but the repeat leaves the state unchanged.

> [!question] 2. Discrimination  
> Which are idempotent?
>
> - **A.** `UPDATE users SET opted_in = 0 WHERE user_id = 9`
> - **B.** `UPDATE users SET login_count = login_count + 1 WHERE user_id = 9`
> - **C.** `UPDATE users SET tier = 'gold' WHERE total_spend > 1000`
> - **D.** Read `score` in Python, add 5, then write `SET score = ?`

> [!check]- Answer & Why  
> **A: yes.** It assigns a fixed value.
>
> **B: no.** Each run adds one.
>
> **C: yes.** A second run assigns `gold` to the same rows, because the write does not change `total_spend`.
>
> **D: no.** The retried unit reads the already increased score and adds 5 again.
>
> For A and C, a much later replay could still overwrite or contradict newer changes. That is the separate replay-safety question.

> [!question] 3. Novel transfer  
> A job prepares purchase counts used by a machine learning model. On 2026-12-27 it rolls over to a new week:
>
> 
>
```sql
UPDATE features SET previous_week = current_week WHERE user_id = 9;
UPDATE features SET current_week = 0 WHERE user_id = 9;
```
>
> Start with `previous_week = 2` and `current_week = 6`. Run the **pair** twice. Then rewrite it using a `purchases(user_id, day)` table that holds one row per purchase.

> [!check]- Answer & Why
>
| Point in time | previous_week | current_week |
| --- | --- | --- |
| Start | 2 | 6 |
| After first pair | 6 | 0 |
| After second pair | **0** | 0 |
>
> Each statement is idempotent when repeated on its own, but **the pair is not**. The first statement, replayed after the second, copies the new zero. Putting both in one transaction would not fix this.
>
> Assign both values from the purchases, using fixed date ranges that include the start and exclude the end:
>
> 
>
```sql
UPDATE features
SET previous_week = (SELECT COUNT(*) FROM purchases
                     WHERE user_id = 9
                       AND day >= '2026-12-20' AND day < '2026-12-27'),
    current_week  = (SELECT COUNT(*) FROM purchases
                     WHERE user_id = 9
                       AND day >= '2026-12-27' AND day < '2027-01-03')
WHERE user_id = 9;
```
>
> With unchanged purchases, every run gives the same result. If new purchases have arrived before a rerun, the counts include them and do not reset them to zero. The dates are fixed inputs, so a retry after midnight still refers to the same weeks.

> [!question] 4. Spiral link: transactions and the incident  
> A revenue load appends rows between `BEGIN` and `COMMIT`. It commits, the confirmation is lost, and the load is retried. Does atomicity prevent doubled revenue?

> [!check]- Answer & Why  
> **No.** Atomicity makes each attempt all-or-nothing. Here there are two complete, successful attempts, so both sets of rows are stored.
>
> Atomicity answers "can one attempt be left half done?" Idempotency answers "does another attempt change the result?" A delete-and-insert replacement benefits from both.

### Retention Anchors

**Primitives**

- **Idempotent operation:** applying it twice leaves the same state as applying it once.
- **Assignment versus increment:** "make it this" versus "change what is there."
- **Replay safety:** the replays that can happen in the system still leave correct data.

**Causal edges**

- Missing confirmation → resend → repeated write.
- Repeated increment or duplicate-accepting append → accumulated effect.
- Stable inputs + calculated assignment → the retry reaches the same state.
- Idempotent old write + newer intervening write → possible stale result.

**Refuted beliefs**

- "Idempotent code runs once." It may run many times.
- "Every `UPDATE` is idempotent." The new value or target may change between attempts.
- "A transaction makes retries safe." It protects each attempt from being half applied.

**Carry forward:** the rewrites depended on an identifier that stays the same across attempts. The next unit examines how rows and events get such an identity.
