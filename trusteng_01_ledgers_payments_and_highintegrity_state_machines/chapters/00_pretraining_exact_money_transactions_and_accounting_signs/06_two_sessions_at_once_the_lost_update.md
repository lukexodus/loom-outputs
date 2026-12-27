## Two Sessions at Once: The Lost Update

### Advance Organizer

You can already store money exactly (whole centavos plus a currency code) and group statements into a transaction. **Refresher (ch00.it05):** statements between `BEGIN` and `COMMIT` either all take effect or, after a `ROLLBACK`, none do.

This unit covers a problem that both of those leave open. Two correct programs can each run a complete transaction, receive no error, and still leave the wrong amount of money stored.

Three terms come first:

- A **session** is one open connection to the database, such as one terminal running `psql` (PostgreSQL's command-line client) or one connection held by your program.
- Sessions are **interleaved** when their statements take turns in time. Each session keeps its own order, but the other can slip in between any two of its steps.
- **READ COMMITTED** is PostgreSQL's default rule for what your statements can see. You will learn it by stepping through it.

The running example is Maria's school wallet, which holds ₱1,000.00, stored as `100000` centavos. At nearly the same moment:

- **Session A** (the canteen) takes away ₱300.00, or `30000`.
- **Session B** (the top-up counter) adds ₱500.00, or `50000`.

The only correct final value is `120000`.

Both programs run this Python function, using a positive `change` to add and a negative one to take away:

```python
def change_balance(conn, wallet_id, change):
    with conn.transaction():                  # BEGIN ... COMMIT
        old = conn.execute(
            "SELECT balance_minor FROM wallet WHERE wallet_id = %s",
            (wallet_id,),
        ).fetchone()[0]                       # 1. read
        new = old + change                    # 2. compute
        conn.execute(
            "UPDATE wallet SET balance_minor = %s WHERE wallet_id = %s",
            (new, wallet_id),
        )                                     # 3. write
```

> [!question] Entry Prediction  
> The steps happen in this order: A reads, B reads, A writes, B writes, A commits, B commits. (B's write cannot finish until A commits, but it does finish.)
>
> What is stored at the end: `120000`, `150000`, `70000`, or does one session get an error?
>
> Write down your answer and one reason before going on.

> [!check]- Answer & Why  
> **`150000`, with no error.** B computed `100000 + 50000` before A had committed anything. B then stored that finished number over A's result. Maria keeps the ₱300.00 she spent, and the canteen's charge has vanished from the balance.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what each session holds

There are two kinds of places a number can live:

- The **committed value** is what the database has permanently accepted and will show to other sessions.
- A **program variable** such as `old` or `new` is a private copy inside one program. The database does not update it when the row changes.

| Step | Session A (canteen) | Session B (top-up) | Committed value afterwards |
| --- | --- | --- | --- |
| 1 | reads, `old = 100000` |  | 100000 |
| 2 |  | reads, `old = 100000` | 100000 |
| 3 | computes `new = 70000` |  | 100000 |
| 4 |  | computes `new = 150000` | 100000 |
| 5 | writes `70000` (not yet committed) |  | 100000 |
| 6 |  | tries to write `150000`, **waits** | 100000 |
| 7 | commits | B's waiting write now goes through | 70000 |
| 8 |  | commits | **150000** |

#### Representational: the same story as a diagram

```mermaid
sequenceDiagram
    participant A as Session A (canteen)
    participant DB as PostgreSQL row
    participant B as Session B (top-up)
    A->>DB: SELECT balance
    DB-->>A: 100000
    B->>DB: SELECT balance
    DB-->>B: 100000
    Note over A: computes 70000
    Note over B: computes 150000
    A->>DB: UPDATE to 70000
    B->>DB: UPDATE to 150000
    Note over B,DB: B waits because A has an unfinished write on this row
    A->>DB: COMMIT
    DB-->>B: UPDATE 1
    B->>DB: COMMIT
    Note over DB: committed value is 150000
```

#### Abstract: four rules for stepping any order

| When a session does this | Apply this rule |
| --- | --- |
| `SELECT` | It gets the latest **committed** value at the moment that statement starts. It also sees its own uncommitted writes, but never another session's. |
| Compute | Only that program's variable changes. |
| `UPDATE` | If another session has an unfinished write on the same row, **wait** until it commits or rolls back. Then write. |
| `COMMIT` | That session's write becomes the committed value. |

The first rule is **READ COMMITTED visibility**. "Visibility" simply means which values a statement is able to see.

A **lost update** happens when one committed change is overwritten by a value that was computed without it.

---

### First-Principles Mechanism & Misconceptions

#### Why the database does not stop it

A plain `SELECT` hands you a copy and reserves nothing. Later, your `UPDATE` says only "store `150000`". It carries no record that `150000` was calculated from `100000`, so PostgreSQL cannot tell that the starting point is out of date.

The waiting at step 6 comes too late. B pauses at the write, but B's number was already calculated at step 4. After the pause, B stores that same number.

The usual warning signs are also absent. Both updates report `UPDATE 1` (one row affected), both commits succeed, and both amounts are exact integers. Exact types protect the arithmetic, but they cannot make its input current.

The table is silent too. An overwritten `balance_minor` column holds only the latest number. Nothing in this row shows that a ₱300.00 charge disappeared, which is why a balance that programs overwrite is unsafe as the only record of money.

#### Worked Example: B reads after A has written

**Order:** A reads, A writes, B reads, A commits, B writes, B commits.

| Step | Action | Why | Committed |
| --- | --- | --- | --- |
| 1 | A reads `100000` | It is the committed value. | 100000 |
| 2 | A writes `70000` | No one else has an unfinished write. | 100000 |
| 3 | B reads `100000` | A has not committed, so B cannot see `70000`. | 100000 |
| 4 | A commits | A's write becomes official. | 70000 |
| 5 | B writes `150000` | B's program still holds `old = 100000`. | 70000 |
| 6 | B commits | B's value replaces A's. | **150000** |

The `UPDATE` in step 2 had already run, yet B still read the old value. What matters is whether A had **committed**.

#### Faded Example 1: you fill in the values

> [!question] Step through this order  
> B reads, A reads, B writes, A writes, B commits, A commits.
>
> 1. What value does A read?
> 2. Which session has to wait, and at which step?
> 3. What is the final committed value, and whose change was lost?

> [!check]- Answer & Why
>
> 1. A reads `100000`. B has written but not committed.
> 2. **A waits** at its write, until B commits.
> 3. **`70000`**. B commits `150000`, then A stores its already computed `70000`. The **top-up** is lost, so Maria is short ₱500.00.
>
> The same code can lose money in either direction. The later writer decides which change survives.

#### Faded Example 2: one small change of order

> [!question] Step through this order  
> A reads, A writes, A commits, B reads, B writes, B commits. What does B read, and what is stored at the end?

> [!check]- Answer & Why  
> B reads `70000`, because A committed before B's `SELECT` started. B computes `70000 + 50000` and stores **`120000`**. Nothing is lost.

#### The invariant behind every order

An **invariant** is a statement that stays true in every case it covers. Here it covers two sessions that each read, compute, write and commit on the same row.

> **The update is lost exactly when the later writer read before the earlier writer committed.**

Let $V$ be the starting value. If the later writer's change is $c_{later}$ and the earlier writer's is $c_{earlier}$, then a lost update stores

$$
V + c_{later}
$$

instead of

$$
V + c_{earlier} + c_{later}
$$

To predict any order: find who writes first, then check whether the other session read before that first writer's commit.

#### Misconception 1: "My transaction protects what I have read"

> [!question] Predict  
> A runs `BEGIN` and selects the balance, getting `100000`. B then adds `50000` and commits. A, still inside the **same** transaction, selects again. What does A get?

> [!check]- Answer & Why  
> **Refute:** A gets **`150000`**. The value changed while A's transaction was open.
>
> **Repair:** A transaction makes *your writes* take effect together or not at all. It does not freeze the rows you have read. Under READ COMMITTED, each new statement sees what is committed when that statement starts, so the time of your `BEGIN` does not settle what you will read.

#### Misconception 2: "This needs thousands of users"

> [!question] Predict  
> What is the smallest number of people and computers needed to cause a lost update?

> [!check]- Answer & Why  
> **Refute:** One person with two terminals is enough.
>
> **Repair:** The cause is an *order of steps*, and two sessions can produce that order. More traffic makes the bad order happen more often, but it is not what makes it possible.

Try it in your ch00.it05 database. First create the row:

```sql
CREATE TABLE wallet (
    wallet_id     integer PRIMARY KEY,
    currency      char(3) NOT NULL,
    balance_minor bigint  NOT NULL CHECK (balance_minor >= 0)
);
INSERT INTO wallet VALUES (1, 'PHP', 100000);
```

Open two `psql` windows and type these in the numbered order. You are doing the compute step yourself.

| # | Window A | Window B |
| --- | --- | --- |
| 1 | `BEGIN;` |  |
| 2 |  | `BEGIN;` |
| 3 | `SELECT balance_minor FROM wallet WHERE wallet_id = 1;` |  |
| 4 |  | `SELECT balance_minor FROM wallet WHERE wallet_id = 1;` |
| 5 | `UPDATE wallet SET balance_minor = 70000 WHERE wallet_id = 1;` |  |
| 6 |  | `UPDATE wallet SET balance_minor = 150000 WHERE wallet_id = 1;` |
| 7 | `COMMIT;` |  |
| 8 |  | `COMMIT;` |

At step 6, window B should appear to hang. It should print `UPDATE 1` only after step 7. A final `SELECT` should show `150000`.

---

### Contrasting Cases

#### Example 1: meal vouchers (lost)

A student has `5` vouchers. Two counters each read `5`, compute `4`, and write `4`. Two meals were served, but only one voucher was used up. Both writes are identical, so the final value looks especially believable.

#### Example 2: the wallet (lost)

This is the case above: one addition and one subtraction, both starting from `100000`.

#### Non-example: let the `UPDATE` do the arithmetic

```sql
UPDATE wallet
SET balance_minor = balance_minor - 30000
WHERE wallet_id = 1;
```

If B is also using this form (`+ 50000`) and must wait for A, PostgreSQL applies B's arithmetic to the **newly committed** row: `70000 + 50000 = 120000`.

| Question | Program computes, then writes | `UPDATE` computes |
| --- | --- | --- |
| What is sent? | "store `150000`" | "add `50000`" |
| Which starting value is used? | The earlier `SELECT` result | The row's latest committed value at write time |
| After waiting for another writer | Stores the old answer | Calculates from the new value |
| Result for Maria | Can be wrong | `120000` |

This repairs the lost update for a single-row addition or subtraction. It does not by itself make every rule about a balance safe.

---

### Exit Check (Unassisted Production)

Close the sections above and write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain why B's waiting at its `UPDATE` does not save A's change.

> [!check]- Answer & Why  
> B had already read the old value and calculated its result before the wait. The wait delays only the storing of that result. PostgreSQL is given a finished number, so it has nothing to recalculate.

> [!question] 2. Discrimination  
> The table has `CHECK (balance_minor >= 0)`, and both transactions are atomic. Does either fact prevent the lost update?

> [!check]- Answer & Why  
> **Neither does.** The check constraint tests whether the value being stored is allowed, and `150000` and `70000` are both non-negative. It does not test how the value was derived. Atomicity means each transaction is all-or-nothing, and here both took effect completely.

> [!question] 3. Predict a new order  
> B reads, A reads, A writes, A **rolls back**, B writes, B commits. What is stored, and was anything lost?

> [!check]- Answer & Why  
> **`150000`, and nothing was lost.** A's subtraction never took effect, so the only real change is B's top-up. A lost update requires a *committed* change to disappear.

> [!question] 4. Novel transfer: produce it  
> An employee has `10` leave days stored in `leave_balance(employee_id, days_left)`. HR adds `2` days while the employee files `3` days. Both programs read, compute in Python, then write.
>
> 1. Write an order of steps that ends with `12`.
> 2. State the correct result.
> 3. Write a Python function `change_days(conn, employee_id, change)` that cannot lose either change, and that fails loudly if the employee does not exist.

> [!check]- Answer & Why
>
> 1. One valid order: filing reads `10`, HR reads `10`, filing writes `7`, filing commits, HR writes `12`, HR commits. HR must be the later writer and must have read before the filing commit.
> 2. `10 + 2 - 3 = 9`.
> 3. One solution:
>
> 
>
```python
def change_days(conn, employee_id, change):
    with conn.transaction():
        cur = conn.execute(
            "UPDATE leave_balance SET days_left = days_left + %s "
            "WHERE employee_id = %s",
            (change, employee_id),
        )
        if cur.rowcount != 1:
            raise LookupError("no leave balance for this employee")
```
>
> The arithmetic happens inside the `UPDATE`, so a waiting writer uses the newly committed value. The row count catches a missing employee. It would **not** have caught a lost update, which also reports one row.

> [!question] 5. Spiral link (ch00.it05)  
> Finish both sentences: "A transaction guarantees that ___. It does not, under READ COMMITTED, guarantee that ___."

> [!check]- Answer & Why  
> "A transaction guarantees that **its own changes all take effect or none do**. It does not guarantee that **a value it read earlier is still the committed value when it writes**."

---

### Retention Anchors

**Primitives**

- **Interleaved sessions:** separate connections whose steps take turns.
- **READ COMMITTED visibility:** each statement sees others' committed data as of when it starts, plus its own transaction's writes.
- **Lost update:** a committed change is overwritten by a value computed without it.

**Causal edges**

- Read into a variable → the copy can go out of date → writing a result computed from it can erase a change.
- Unfinished write on a row → a second writer waits → waiting does not recalculate a number the program already computed.
- Arithmetic inside the `UPDATE` → a waiting writer calculates from the new committed value → both additions and subtractions survive.

**Refuted misconceptions**

- "My transaction stops others changing what I read." A plain `SELECT` reserves nothing.
- "Only heavy traffic causes this." Two sessions are enough.
- "No error and `UPDATE 1` mean the result is right." A lost update produces both.
