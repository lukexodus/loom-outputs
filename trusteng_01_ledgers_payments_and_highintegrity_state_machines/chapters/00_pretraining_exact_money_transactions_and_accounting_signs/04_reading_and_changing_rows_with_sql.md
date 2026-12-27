## Reading and Changing Rows with SQL

### Advance Organizer

**Goal.** Turn a plain-English request into one database statement, and predict *before running it* which rows come back or how many rows change.

**Prerequisite refresher (ch00.it03).** A table holds rows, a primary key picks out exactly one row, a foreign key must point at a row that exists, and uniqueness and check constraints reject values that break a rule.

**When this applies.** Use it whenever you need to look at stored records, total them, add one or change one.

| Term | Meaning |
| --- | --- |
| SQL | The language used to give instructions to a database |
| Statement | One complete instruction, ending with `;` |
| `psql` | PostgreSQL's terminal program, where you type statements |
| Row count | The number the database reports, saying how many rows a statement returned, added or changed |

**Working assumptions.** You are using PostgreSQL through `psql`, you are the only person using the database, each change is saved when its statement finishes, and you already have permission to run these statements.

#### The data

Money is stored as a whole number of minor units beside its currency code. PHP 500.00 is `50000`, and JPY 3000 is `3000` because yen has no smaller unit.

**`wallet`**

| id | owner | status |
| --- | --- | --- |
| 1 | Ana | active |
| 2 | Ben | active |
| 3 | Shop | active |
| 4 | Dee | frozen |

**`movement`**: one row per amount added to a wallet (positive) or taken out (negative)

| id | wallet_id | currency | amount_minor | note |
| --- | --- | --- | --- | --- |
| 101 | 1 | PHP | 50000 | top-up |
| 102 | 1 | PHP | -12000 | purchase |
| 103 | 2 | PHP | 20000 | top-up |
| 104 | 3 | PHP | 12000 | sale |
| 105 | 1 | JPY | 3000 | top-up |

**`payment`**: requests handled by an outside payment company; `provider_ref` is that company's reference code

| id | provider_ref | wallet_id | currency | amount_minor | status |
| --- | --- | --- | --- | --- | --- |
| 1 | GW-A7 | 1 | PHP | 30000 | pending |
| 2 | GW-B2 | 2 | PHP | 15000 | pending |
| 3 | GW-C9 | 2 | PHP | 8000 | paid |

> [!note]- Setup script (run it again any time to reset the data)  
> `NOT NULL` means a cell cannot be left empty.
>
> 
>
```sql
DROP TABLE IF EXISTS movement, payment, wallet;

CREATE TABLE wallet (
  id      integer PRIMARY KEY,
  owner   text NOT NULL,
  status  text NOT NULL CHECK (status IN ('active', 'frozen'))
);

CREATE TABLE movement (
  id            integer PRIMARY KEY,
  wallet_id     integer NOT NULL REFERENCES wallet (id),
  currency      text    NOT NULL,
  amount_minor  bigint  NOT NULL CHECK (amount_minor <> 0),
  note          text    NOT NULL
);

CREATE TABLE payment (
  id            integer PRIMARY KEY,
  provider_ref  text    NOT NULL UNIQUE,
  wallet_id     integer NOT NULL REFERENCES wallet (id),
  currency      text    NOT NULL,
  amount_minor  bigint  NOT NULL CHECK (amount_minor > 0),
  status        text    NOT NULL
                CHECK (status IN ('pending', 'paid', 'failed'))
);

INSERT INTO wallet (id, owner, status) VALUES
  (1, 'Ana', 'active'), (2, 'Ben', 'active'),
  (3, 'Shop', 'active'), (4, 'Dee', 'frozen');

INSERT INTO movement (id, wallet_id, currency, amount_minor, note) VALUES
  (101, 1, 'PHP', 50000, 'top-up'), (102, 1, 'PHP', -12000, 'purchase'),
  (103, 2, 'PHP', 20000, 'top-up'), (104, 3, 'PHP', 12000, 'sale'),
  (105, 1, 'JPY', 3000, 'top-up');

INSERT INTO payment
  (id, provider_ref, wallet_id, currency, amount_minor, status) VALUES
  (1, 'GW-A7', 1, 'PHP', 30000, 'pending'),
  (2, 'GW-B2', 2, 'PHP', 15000, 'pending'),
  (3, 'GW-C9', 2, 'PHP', 8000, 'paid');
```

---

> [!question] Entry Prediction  
> The payment company reports that **GW-A7** was paid. Two people each try to record it, each starting from the original tables. `UPDATE` changes existing rows, and `SET` says what to change.
>
> Person 1:
>
> 
>
```sql
UPDATE payment SET status = 'paid';
```
>
> Person 2:
>
> 
>
```sql
UPDATE payment SET status = 'paid' WHERE provider_ref = 'gw-a7';
```
>
> For each, predict how many rows change and whether an error appears.

> [!check]- Answer & Why  
> **Person 1: `UPDATE 3`, with no error.** Nothing in the statement says *which* rows, so it applies to all of them. GW-B2 is now recorded as paid although nobody reported that. GW-C9 was already `paid`, and it is still counted because it was rewritten.
>
> **Person 2: `UPDATE 0`, with no error.** Text comparison is case-sensitive here, so `'gw-a7'` does not equal `'GW-A7'`. The statement ran correctly and found nothing to change. GW-A7 is still `pending`.
>
> Two beliefs to drop:
>
> - An `UPDATE` without `WHERE` does **not** change just one row. It changes every row.
> - An `UPDATE` that matches nothing does **not** raise an error. It reports a count of 0.

---

### Conceptual Why + Worked Example

#### The one idea: `WHERE` is a test applied to each row

You do not point at a row. You describe a test, and the statement acts on **every row that passes it**. The diagram shows the logic. The database may find the rows by a faster route, but the result is the same.

```mermaid
flowchart TD
    R["Take a row from the table"] --> T{"Does the row pass the WHERE test?<br/>With no WHERE, every row passes"}
    T -- "yes" --> A["Act on it<br/>SELECT returns it<br/>UPDATE changes it"]
    T -- "no" --> S["Leave it alone"]
    A --> C["Add 1 to the row count"]
    C --> M{"More rows?"}
    S --> M
    M -- "yes" --> R
    M -- "no" --> D["Report the result<br/>A count of 0 is a normal result"]
```

A test is built from comparisons: `=`, `<>` (not equal), `<`, `>`, `<=`, `>=`. Join them with `AND` (both must be true) or `OR` (at least one must be true). Put text in single quotes.

Your constraints help you predict. A test such as `id = 2` or `provider_ref = 'GW-A7'` uses a primary key or a unique column, so it can match **at most one row**: the count is 0 or 1. A test such as `wallet_id = 2` can match any number.

#### The procedure

| Step | Ask yourself | SQL part |
| --- | --- | --- |
| 1 | Which table holds this? | `FROM`, `INTO`, or the name after `UPDATE` |
| 2 | Which rows? | `WHERE` (an `INSERT` supplies new rows instead) |
| 3 | Show, total, add or change? | `SELECT`, `SUM`, `INSERT`, `UPDATE` |
| 4 | What result or count do I expect? | Write it down |
| 5 | Did the database agree? | If not, find out why before going on |

#### Example 1: `SELECT` with `WHERE`

**Request:** "Show Ana's peso movements."

```sql
SELECT id, amount_minor, note              -- the columns to show
FROM movement                              -- the table to read
WHERE wallet_id = 1 AND currency = 'PHP';  -- Ana is wallet 1; pesos only
```

**Prediction:** rows 101 and 102 pass both comparisons. Row 105 is Ana's but is in yen.

```text
 id  | amount_minor |   note
-----+--------------+----------
 101 |        50000 | top-up
 102 |       -12000 | purchase
(2 rows)
```

`SELECT` only reads. It changes nothing.

#### Example 2: `SUM` with `GROUP BY`

**Request:** "How much does each wallet hold, in each currency?"

```sql
SELECT wallet_id, currency, SUM(amount_minor) AS total_minor  -- AS names the column
FROM movement
GROUP BY wallet_id, currency;                                 -- one pile per pair
```

`GROUP BY` sorts the rows into piles that share the listed values. `SUM` adds up each pile. You get **one result row per pile**.

| Pile (`wallet_id`, `currency`) | Rows in it | `total_minor` |
| --- | --- | --- |
| 1, PHP | 50000, -12000 | 38000 |
| 1, JPY | 3000 | 3000 |
| 2, PHP | 20000 | 20000 |
| 3, PHP | 12000 | 12000 |

**Why `currency` must define the piles:** with `GROUP BY wallet_id` alone, wallet 1 would total `41000`, which adds centavos to yen. The database raises no error, and the number means nothing. An amount travels with its currency, including inside a total.

A `WHERE` clause runs *before* the piling, so it controls which rows get added.

#### Why total the rows instead of editing a `balance` column?

Suppose a wallet had one `balance` cell that you overwrote after each purchase. An `UPDATE` replaces the old value. After a wrong `WHERE` or a repeated change, the cell shows a number with no record of how it got there. With one row per movement, you can list every contribution and add them again. A lone editable balance is therefore not a safe record of money. Movement rows can still be wrong, but you can inspect them one by one.

#### Example 3: `INSERT`

**Request:** "Ben buys something for PHP 45.00."

```sql
INSERT INTO movement (id, wallet_id, currency, amount_minor, note)  -- columns
VALUES (106, 2, 'PHP', -4500, 'purchase');  -- values in the same order; money out
```

```text
INSERT 0 1
```

Read the **last** number: 1 row was added. The `0` is a leftover field that you can ignore. Ben's peso total is now 20000 − 4500 = `15500`. You added a fact without erasing any earlier one.

#### Example 4: `UPDATE` and the row count

**Request:** "Mark GW-A7 paid, but only if it is still waiting."

First, look with the same test you plan to use:

```sql
SELECT id, provider_ref, status FROM payment
WHERE provider_ref = 'GW-A7' AND status = 'pending';  -- expect 1 row
```

Then change:

```sql
UPDATE payment
SET status = 'paid'            -- the new value
WHERE provider_ref = 'GW-A7'   -- which payment (unique, so at most 1)
  AND status = 'pending';      -- only if not already handled
```

```text
UPDATE 1
```

**Now the company sends the same notice again.** Run the same statement and you get `UPDATE 0`: the row no longer passes `status = 'pending'`. That is the correct outcome. Without the status test you would get `UPDATE 1` every time, and the count could not tell a first notice from a repeat.

| Count when you expect one row | What it tells you | Next action |
| --- | --- | --- |
| 1 | This statement made the change | Continue |
| 0 | No row passed: already handled, wrong reference, or a different status | `SELECT` by reference to find out which |
| 2 or more | Your test is too wide | Stop and inspect the changed rows |

The preview shows what was there when you looked. The count from the `UPDATE` tells you what actually happened.

---

### Faded Example

Reset to the original tables. Fill each blank (`____`), then predict the result.

> [!question] Step 1: Filter  
> "Show the pending payments for wallet 2."
>
> 
>
```sql
SELECT id, provider_ref, amount_minor
FROM payment
WHERE wallet_id = 2 AND ____;
```
>
> Which rows come back?

> [!check]- Answer & Why  
> The blank is `status = 'pending'`. **One row:** `2, GW-B2, 15000`. Payment 3 belongs to wallet 2 but is `paid`, so it fails the second comparison. `AND` needs both to be true.

> [!question] Step 2: Total by group  
> "Total the peso payment amounts for each status."
>
> 
>
```sql
SELECT status, ____ AS total_minor
FROM payment
WHERE currency = 'PHP'
____;
```
>
> How many result rows, and what totals?

> [!check]- Answer & Why  
> The blanks are `SUM(amount_minor)` and `GROUP BY status`. **Two rows:** `pending, 45000` and `paid, 8000`. "For each status" means one pile per status. There is no `failed` row, because a pile exists only if at least one row belongs to it.

> [!question] Step 3: Guarded change  
> "The company says GW-B2 failed." Write the whole `SET` and `WHERE`.
>
> 
>
```sql
UPDATE payment
SET ____
WHERE ____;
```
>
> Predict the count for the first run and for a second run. What would the same kind of statement report for GW-C9?

> [!check]- Answer & Why
>
> 
>
```sql
UPDATE payment SET status = 'failed'
WHERE provider_ref = 'GW-B2' AND status = 'pending';
```
>
> **First run `UPDATE 1`, second run `UPDATE 0`.** After the first run the row is no longer `pending`.
>
> For GW-C9 the count is **`UPDATE 0`**, because it is already `paid`. The status test stops a late "failed" message from overwriting a paid record. The count tells you that something needs looking into.

---

### Boundary Conditions & Failure Modes

#### Wrong but silent, or rejected loudly?

| Situation | What happens | Error? |
| --- | --- | --- |
| `UPDATE` with no `WHERE` | Every row changes | No |
| `WHERE` matches nothing | `UPDATE 0` | No |
| `SET status = 'done'` on a matching payment | Check constraint rejects it; nothing changes | Yes |
| `INSERT` reuses a `provider_ref` | Unique constraint rejects it; nothing is added | Yes |
| `INSERT` movement with `wallet_id = 99` | Foreign key rejects it; nothing is added | Yes |
| One `INSERT` lists three rows and one is invalid | None of the three is added | Yes |

Constraints catch values that break a declared rule. They cannot know which rows you *meant*.

#### `AND` is applied before `OR`

"Show wallet 1's payments that are pending or paid." This version is wrong:

```sql
SELECT * FROM payment              -- * means all columns
WHERE status = 'pending' OR status = 'paid' AND wallet_id = 1;
```

The database reads it as `pending OR (paid AND wallet_id = 1)`. It returns GW-A7 **and Ben's GW-B2**. Use parentheses:

```sql
WHERE (status = 'pending' OR status = 'paid') AND wallet_id = 1;  -- 1 row
```

#### Totals of nothing

Dee has no movements.

- `SELECT SUM(amount_minor) FROM movement WHERE wallet_id = 4;` returns **one row holding `NULL`**, the database's marker for "no value". It is not `0`.
- Adding `GROUP BY wallet_id` returns **zero rows**, because there is no pile to report.

#### Other traps

- **Relative changes repeat.** `SET amount_minor = amount_minor - 500 WHERE id = 102` subtracts again on every run, reporting `UPDATE 1` each time. It also rewrites history. To record a new charge, `INSERT` a new movement.
- **Every plain column beside `SUM` belongs in `GROUP BY`.** Selecting `currency` while grouping only by `wallet_id` raises an error.
- **Row order is not promised.** Predict *which* rows come back, not the order.
- **Counts differ between database products.** PostgreSQL counts every row the `UPDATE` rewrote, even if the value stayed the same. MySQL by default reports only rows whose values changed.
- **Keep money in exact types.** Summing binary floating-point amounts accumulates representation error, so never store currency that way.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Start from the original tables. Write each statement, and predict its rows or count. Run them **in order**.
>
> - **A.** Freeze Ben's wallet, only if it is currently active.
> - **B.** Show wallet 1's total in each currency.
> - **C.** Record a PHP 250.00 sale for Shop, using movement id `106`.
> - **D.** Run statement A again.
> - **E.** Set the note to `'checked'` on all peso movements.
> - **F.** Run statement C again.

> [!check]- Answer & Why  
> **A: `UPDATE 1`**
>
> 
>
```sql
UPDATE wallet SET status = 'frozen'
WHERE id = 2 AND status = 'active';
```
>
> **B: two rows, `PHP 38000` and `JPY 3000`**
>
> 
>
```sql
SELECT currency, SUM(amount_minor) AS total_minor
FROM movement
WHERE wallet_id = 1
GROUP BY currency;
```
>
> **C: `INSERT 0 1`**
>
> 
>
```sql
INSERT INTO movement (id, wallet_id, currency, amount_minor, note)
VALUES (106, 3, 'PHP', 25000, 'sale');
```
>
> **D: `UPDATE 0`, no error.** Ben's wallet is already frozen, so it fails the status test.
>
> **E: `UPDATE 5`**
>
> 
>
```sql
UPDATE movement SET note = 'checked' WHERE currency = 'PHP';
```
>
> Rows 101, 102, 103, 104 and the new 106 are in pesos. Row 105 is in yen.
>
> **F: an error, and no row is added.** Id `106` already exists, so the primary key rejects it. Compare this with D: matching nothing is normal, while breaking a constraint is an error.

> [!question] Transfer: meal vouchers  
> An office issues meal vouchers. No payment company is involved, but each voucher must be used only once.
>
> 
>
```sql
CREATE TABLE voucher (
  id           integer PRIMARY KEY,
  employee_id  integer NOT NULL,
  currency     text    NOT NULL,
  value_minor  bigint  NOT NULL CHECK (value_minor > 0),
  status       text    NOT NULL
               CHECK (status IN ('issued', 'redeemed', 'void'))
);
```
>
| id | employee_id | currency | value_minor | status |
| --- | --- | --- | --- | --- |
| 1 | 7 | PHP | 10000 | redeemed |
| 2 | 7 | PHP | 10000 | issued |
| 3 | 8 | PHP | 10000 | issued |
| 4 | 8 | PHP | 15000 | issued |
| 5 | 9 | PHP | 10000 | void |
>
> 1. The canteen scanner reads voucher 2 twice. Write one statement that is safe to run for each read, and predict both counts.
> 2. Next, show the unused value each employee still holds, per currency.
> 3. The scanner reads voucher 5. Predict the count, then write a statement that explains it.

> [!check]- Answer & Why  
> **1. `UPDATE 1`, then `UPDATE 0`.**
>
> 
>
```sql
UPDATE voucher SET status = 'redeemed'
WHERE id = 2 AND status = 'issued';
```
>
> `id` limits the change to one voucher, and `status = 'issued'` allows it only while unused. The canteen should serve a meal only when the count is 1.
>
> **2. One row: `8, PHP, 25000`.**
>
> 
>
```sql
SELECT employee_id, currency, SUM(value_minor) AS unused_minor
FROM voucher
WHERE status = 'issued'
GROUP BY employee_id, currency;
```
>
> Employees 7 and 9 have no rows left after `WHERE`, so they form no pile. They do not appear with `0`.
>
> **3. `UPDATE 0`**, using the statement from part 1 with `id = 5`.
>
> 
>
```sql
SELECT status FROM voucher WHERE id = 5;   -- void
```
>
> The count says nothing changed. The `SELECT` says why.

---

### Retention Anchors

#### Decision triggers

| When the request says | Reach for |
| --- | --- |
| "show", "list", "which" | `SELECT ... WHERE` |
| "total", "how much" | `SUM` |
| "for each", "per" | `GROUP BY` |
| "record that something happened" | `INSERT` |
| "mark", "change", "set" | `UPDATE ... SET ... WHERE` |
| "only if it is still ..." | Add the current status to `WHERE` |

#### Invariants

- A statement acts on every row that passes `WHERE`. With no `WHERE`, that is every row.
- A count of 0 is a successful statement that matched nothing.
- A test on a primary key or unique column matches at most one row.
- Money totals are grouped or filtered by currency.

#### Error traps

- "No error" does not mean "it did what I meant". Check the count.
- Mixing `AND` with `OR` needs parentheses.
- `SUM` over no rows is not `0`.
- Overwriting a value loses the old one. Adding a row keeps the history.

**Looking ahead:** marking a payment paid and adding its movement row are two separate statements. The next unit, ch00.it05, asks what happens when only one of them runs.
