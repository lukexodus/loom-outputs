## Crime Scene 1: The Double-Spend under READ COMMITTED

### Advance Organizer

**Where you are.** Chapter 1 collects "crime scenes": code that looks correct and works when one person uses it, yet loses or duplicates value. This is the first one.

**What you bring.**

- **Lost update (ch00.it06):** two sessions read the same value, each computes a new one from it, and the later write erases the earlier one.
- **The running case (ch01.it01):** one marketplace order moves value among several parties, so one wrong decision about money can leave someone supplied or paid wrongly.

**The problem.** A wallet holds 100.00. Two purchases of 80.00 arrive at almost the same moment, and the code checks the balance before each one. Can the buyer walk away with 160.00 of goods?

| New term | Plain meaning |
| --- | --- |
| **Check-then-act gap** | The stretch between looking at a fact and safely acting on it, during which someone else can make the fact untrue |
| **Double-spend** | The same money pays for two things |
| **Reproducible interleaving** | A fixed order of steps from two sessions, chosen by you, so the bug happens on every run |

Money here is stored as whole centavos, so PHP 100.00 is `10000`. The database is PostgreSQL, whose default isolation level is READ COMMITTED.

> [!question] Entry Prediction  
> Each purchase request runs this program inside its own transaction:
>
> 
>
```text
BEGIN
  seen = SELECT balance_minor of wallet 1
  if seen >= 8000:
      UPDATE wallet 1 SET balance_minor = (seen - 8000)
      INSERT a purchase row for 8000
COMMIT
```
>
> The wallet starts at 10000. The order is: A reads, B reads, A writes and commits, B writes and commits.
>
> Write down: (1) what B reads, (2) whether B is refused, (3) the final balance, (4) the total value of the purchases.

> [!check]- Answer & Why
>
> 1. B reads **10000**, because A has not changed anything yet.
> 2. B is **not refused**. B's `if` tests the number B read earlier, which now sits in a variable in B's program. Nothing tests it again.
> 3. The balance is **2000**. B writes `10000 - 8000`, the same number A wrote.
> 4. The purchases total **16000**.
>
> The transaction kept each request's own writes together. It did not keep B's earlier reading true.

### Concrete-to-Abstract Model

#### The scene

Picture two checkout counters. Each clerk holds a private photocopy of the same wallet card, and each copy reads 100.00. Each clerk checks their own copy, sees enough money, and hands over 80.00 of goods.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Two clerks at separate counters each hold a photocopy of a wallet card reading 100.00 and each hand over goods worth 80.00, while the single original card sits between them.](Attachments/ch01_it03_v1.jpg)
*Each clerk's check passes on a private copy, and together they hand over 160.00.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, the **wallet card** is the database row, each **clerk's copy** is the number a session read into its program, and each parcel of **goods** is an approved purchase.

The picture breaks down in one place. A session *can* look at the row again and, under READ COMMITTED, a new `SELECT` would show the latest committed value. The trouble is that this program does not look again, and a variable never refreshes itself.

#### The same scene as messages

```mermaid
sequenceDiagram
    participant A as Session A
    participant D as Database
    participant B as Session B
    A->>D: BEGIN, read balance
    D-->>A: 10000
    B->>D: BEGIN, read balance
    D-->>B: 10000
    Note over A,B: Both checks pass on 10000
    A->>D: set balance to 2000, insert purchase
    A->>D: COMMIT
    Note over D: Stored balance is 2000
    B->>D: set balance to 2000, insert purchase
    Note over B: Still acting on 10000
    B->>D: COMMIT
    Note over D: Balance 2000, goods sold 16000
```

#### Naming what you saw

B's **check-then-act gap** opened when B read `10000`. During the gap, A spent the money. B then acted as if nothing had happened. The result is a **double-spend**.

In this program, A's change stays invisible to B until A **commits**. So B is fooled even if B reads after A's `UPDATE`, as long as it is before A's `COMMIT`.

The rule being broken is a value-integrity invariant (a statement about money that must always stay true): **accepted purchases from a wallet never add up to more than the money in it.** With starting balance $b$ and prices $p_A$ and $p_B$, the danger is:

$$
p_A \le b, \qquad p_B \le b, \qquad p_A + p_B > b
$$

The first two conditions let each check pass on its own. The third means that passing both breaks the rule. Here each price is 8000, the balance is 10000, and the sum is 16000.

An **interleaving** is the order in which the steps of two sessions get mixed. On a live server, timing picks that order, so the bug appears only sometimes. In a **reproducible interleaving**, you pick the order.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: set the stage

This assumes a local PostgreSQL server where your user can create databases. Save this as `setup.sql`:

```sql
DROP TABLE IF EXISTS purchases;
DROP TABLE IF EXISTS wallets;

CREATE TABLE wallets (
  id            integer PRIMARY KEY,
  balance_minor bigint  NOT NULL CHECK (balance_minor >= 0),
  currency      char(3) NOT NULL
);

CREATE TABLE purchases (
  id           integer PRIMARY KEY,
  wallet_id    integer NOT NULL REFERENCES wallets (id),
  amount_minor bigint  NOT NULL CHECK (amount_minor > 0),
  currency     char(3) NOT NULL,
  item         text    NOT NULL
);

INSERT INTO wallets VALUES (1, 10000, 'PHP');
```

Then run:

```bash
createdb trusteng
psql -d trusteng -f setup.sql
```

The `CHECK (balance_minor >= 0)` line is a safety net a careful developer might add. Watch whether it helps.

#### Worked example 2: two terminals, by hand

`psql` is PostgreSQL's terminal program. Open two terminals and run `psql -d trusteng` in each. Each one is now a session. Type `SHOW transaction_isolation;` and confirm that it says `read committed`.

**You play the program:** you read the number, make the `if` decision in your head, and type the computed result.

| # | Session | You type | You see | Why |
| --- | --- | --- | --- | --- |
| 1 | A | `BEGIN;` | `BEGIN` | A's transaction starts |
| 2 | B | `BEGIN;` | `BEGIN` | B's transaction starts |
| 3 | A | `SELECT balance_minor FROM wallets WHERE id = 1;` | `10000` | Starting value |
| 4 | B | same as step 3 | `10000` | Nothing has changed |
| 5 | A | `UPDATE wallets SET balance_minor = 2000 WHERE id = 1;` | `UPDATE 1` | A decided 10000 is enough |
| 6 | A | `INSERT INTO purchases VALUES (101, 1, 8000, 'PHP', 'headphones');` | `INSERT 0 1` | Goods approved |
| 7 | A | `COMMIT;` | `COMMIT` | A's changes become visible |
| 8 | B | same as step 5 | `UPDATE 1` | B also decided 10000 is enough. `2000` passes the `CHECK` |
| 9 | B | `INSERT INTO purchases VALUES (102, 1, 8000, 'PHP', 'keyboard');` | `INSERT 0 1` | Goods approved again |
| 10 | B | `COMMIT;` | `COMMIT` | The damage is permanent |

Now look at what happened, from either terminal:

```sql
SELECT balance_minor FROM wallets WHERE id = 1;   -- 2000
SELECT wallet_id, currency, SUM(amount_minor)
FROM purchases
GROUP BY wallet_id, currency;                     -- 1 | PHP | 16000
```

No statement returned an error. The wallet claims 20.00 is left, and 160.00 of goods are gone.

**If B types step 8 before A commits** (after step 5), B's terminal pauses. The database makes a second writer of the same row wait for the first transaction to finish. After A commits, B's `UPDATE` goes through and still writes `2000`. The waiting orders the two writes, but it does not rerun B's `if`.

#### Worked example 3: one script that does it every time

Install the PostgreSQL library for Python in a virtual environment:

```bash
python -m venv .venv
.venv/bin/pip install "psycopg[binary]"
```

Save this as `double_spend.py`:

```python
import psycopg

DSN = "dbname=trusteng"
PRICE = 8000  # PHP 80.00

def read_balance(conn):
    row = conn.execute(
        "SELECT balance_minor FROM wallets WHERE id = %s", (1,)
    ).fetchone()
    return row[0]

def buy(conn, purchase_id, item, seen):
    if seen < PRICE:                       # the check
        print(item, "refused")
        conn.rollback()
        return
    cur = conn.execute(                    # the act
        "UPDATE wallets SET balance_minor = %s WHERE id = %s",
        (seen - PRICE, 1),
    )
    print(item, "rows updated:", cur.rowcount)
    conn.execute(
        "INSERT INTO purchases VALUES (%s, %s, %s, %s, %s)",
        (purchase_id, 1, PRICE, "PHP", item),
    )
    conn.commit()

with psycopg.connect(DSN) as a, psycopg.connect(DSN) as b:
    seen_a = read_balance(a)               # A reads
    seen_b = read_balance(b)               # B reads
    print("A saw", seen_a, "| B saw", seen_b)
    buy(a, 101, "headphones", seen_a)      # A writes and commits
    buy(b, 102, "keyboard", seen_b)        # B writes from an old number

with psycopg.connect(DSN) as c:
    print("balance:", read_balance(c))
    total = c.execute("SELECT SUM(amount_minor) FROM purchases").fetchone()[0]
    print("sold:", total)
```

Reset with `psql -d trusteng -f setup.sql`, then run `.venv/bin/python double_spend.py`:

```text
A saw 10000 | B saw 10000
headphones rows updated: 1
keyboard rows updated: 1
balance: 2000
sold: 16000
```

The line order *is* the interleaving. A commits before B writes for a reason: the script runs one line at a time. If B's `UPDATE` had to wait for A's commit, the script could never reach the line that commits A, and it would hang.

#### Faded step 1: unequal prices

> [!question] Fill in the blanks  
> Rerun `setup.sql`, then run `UPDATE wallets SET balance_minor = 15000 WHERE id = 1;`. A buys for 9000 and B buys for 7000, in the same order as before.
>
| Step | Value |
| --- | --- |
| A reads | ____ |
| B reads | ____ |
| A writes balance | ____ |
| B writes balance | ____ |
| Final balance | ____ |
| Total sold | ____ |

> [!check]- Answer & Why  
> A reads **15000** and B reads **15000**. A writes **6000**. B writes **8000**. The final balance is **8000** and total sold is **16000**.
>
> B's number wins because B wrote last, and B never knew about A's purchase. The wallet now shows PHP 80.00 still available after selling PHP 160.00 from PHP 150.00.

#### Faded step 2: change only the write

> [!question] Predict, then run  
> In the script, replace the `UPDATE` call with one that subtracts from whatever the row holds *now*:
>
> 
>
```python
"UPDATE wallets SET balance_minor = balance_minor - %s WHERE id = %s",
(PRICE, 1),
```
>
> Predict both reads and B's write (a) with the `CHECK` in place and (b) with `CHECK (balance_minor >= 0)` removed from `setup.sql`. Rerun `setup.sql` before each run.

> [!check]- Answer & Why  
> Both sessions still read **10000** and both `if` tests still pass.
>
> **(a)** B's `UPDATE` tries `2000 - 8000 = -6000`. The `CHECK` rejects it, and the script stops with a `CheckViolation` error. A's purchase remains: balance 2000, sold 8000.
>
> **(b)** B's `UPDATE` succeeds: balance **-6000**, sold 16000. No write was lost, yet the money was still spent twice.
>
> The `CHECK` stopped a bad *stored number*. It did not make B's earlier check correct. If B's program had already told the buyer "approved" between the check and the write, the error could not take that message back. It also did nothing for the original version, where the bad write was a legal-looking `2000`.

#### Misconception repair

**"The check and the write are in one transaction, so it is safe."** Your trace had `BEGIN` and `COMMIT` around both, and it still double-spent.

| At READ COMMITTED, you get | You do not get |
| --- | --- |
| Your writes commit together or not at all | A promise that what you read stays true |
| You never see another session's uncommitted changes | A block on others changing a row you only read with a plain `SELECT` |

Every read B made was legal. The mistake was treating an old reading as a current fact.

**"The timing window is too small to matter."** Three reasons it does matter:

- **Volume.** As a made-up illustration, if 1 checkout in 10,000 overlaps badly and there are 50,000 checkouts a day, that averages 5 bad overlaps a day.
- **The window can stretch.** A slow server, or an HTTP API request placed between the check and the write, can widen it to seconds.
- **People can aim.** Someone who wants free goods can send many requests at once on purpose.

**"Exact number types protect the money."** Every number in this crime was an exact integer. Integers prevent representation error (floating-point types are not safe for currency math), but they do nothing about timing.

**"A `balance` column that code overwrites is fine for money."** In the first script, the column ended at `2000` without any sign that 16000 had been sold. Do not treat this design as safe. It is on display here so you can see how it fails.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "We use `BEGIN` and `COMMIT`, and the database has `CHECK (balance_minor >= 0)`. Double-spend is impossible." Using a 100.00 wallet and two 80.00 purchases, explain why this is wrong.

> [!check]- Answer & Why  
> Both sessions read 10000 before either commits, so both pass the `if`. Each then writes the value it computed itself, `2000`. The `CHECK` sees a non-negative number and accepts it both times. The transactions commit, and 16000 of goods are sold.
>
> A full answer names the cause: **the decision rests on a read that can be out of date by the time the write takes effect.** A transaction groups writes, and this `CHECK` inspects the value being stored. Neither one reruns the decision.

> [!question] 2. A new workflow  
> Staff have a meal allowance of PHP 300.00. The table `claims(id, staff_id, amount_minor)` already holds PHP 100.00 of claims for staff member 7. To file a claim, the program runs `SELECT SUM(amount_minor) ... WHERE staff_id = 7`, checks that the sum plus the new amount is at most 30000, then inserts a row. It never runs `UPDATE`.
>
> Two claims of PHP 150.00 arrive. Write a two-session order that breaks the allowance and predict every read and write. Would the second session wait?

> [!check]- Answer & Why
>
| # | Session | Step | Result |
| --- | --- | --- | --- |
| 1 | A | `BEGIN`, read the sum | 10000 |
| 2 | B | `BEGIN`, read the sum | 10000 |
| 3 | A | 10000 + 15000 = 25000, insert claim | 1 row |
| 4 | B | 10000 + 15000 = 25000, insert claim | 1 row, no waiting |
| 5 | A | `COMMIT` | succeeds |
| 6 | B | `COMMIT` | succeeds |
>
> The claims now total **40000**, above the 30000 limit.
>
> B does not wait because the two sessions insert *different rows*. This is **write skew**: both read the same set of rows, then each adds a change that is acceptable only if the other does not happen. A crime scene does not need an overwritten balance. It needs a decision that can go out of date.

### Retention Anchors

**Core primitives**

- **Check-then-act gap:** a fact is checked, can change, and is then relied on anyway.
- **Double-spend:** the same value authorises two spends.
- **Reproducible interleaving:** you fix the order of two sessions' steps so the failure repeats.

**Causal edges**

- Plain `SELECT` at READ COMMITTED → others can still change what you read.
- Both read before either commits → both checks pass on the same money.
- Write a computed value (`SET balance = 2000`) → one update is lost *and* the money is double-spent.
- Write a relative change (`SET balance = balance - 8000`) → both subtractions apply, unless something such as a `CHECK` rejects the second.

**Boundary conditions**

- If B reads *after* A commits, B sees 2000 and is refused. The bug depends on overlap.
- The traces here are for READ COMMITTED. At PostgreSQL's REPEATABLE READ, B's `UPDATE` in the wallet case would fail with an error. The meal allowance would still break, because write skew is allowed at that level.
- When reviewing code, ask: *what did this decision read, and what keeps it true until the write is committed?*
