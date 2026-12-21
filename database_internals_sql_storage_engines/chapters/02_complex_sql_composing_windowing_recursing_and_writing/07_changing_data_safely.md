## Changing Data Safely

### Advance Organizer

**Goal:** add, change and remove rows, unaided, and catch a wrong change before it becomes permanent.

**When this applies:** any time a statement modifies stored data. Until now your queries only read tables, so a wrong query gave a wrong answer and left the data alone. A wrong write damages the data.

**Prerequisite refreshers**

- **Joins:** a join is a Cartesian product followed by a filter, so one row can appear once per matching partner.
- **Subqueries:** a derived table is a query in `FROM` whose result you use like a table.

**Your workbench.** `psql` (the client) sends statements to the PostgreSQL server, which changes the data. Save this as `setup.sql` and run it **only in your throwaway database**, because it drops (deletes) tables with these names. Rerun it before each example or problem to reset.

```sql
DROP TABLE IF EXISTS stock, delivery;
DROP SEQUENCE IF EXISTS ticket_no;

-- PRIMARY KEY asks the server to refuse a second row with the same sku
CREATE TABLE stock (sku text PRIMARY KEY, item text, qty integer, price integer);
CREATE TABLE delivery (sku text, units integer);

INSERT INTO stock (sku, item, qty, price) VALUES
  ('A1', 'notebook', 10,   40),
  ('B2', 'pencil',   0,     8),
  ('C3', 'eraser',   25,    5),
  ('D4', 'ruler',    NULL, 15);

INSERT INTO delivery (sku, units) VALUES ('A1', 5), ('A1', 7), ('C3', 10);

CREATE SEQUENCE ticket_no;   -- a numbered-ticket counter, used later
```

Here `sku` is a short stock code that identifies an item.

> [!question] Entry Prediction  
> Start fresh. Each statement below is run on its own.
>
> 1. What is A1's `qty` after this, and how many rows does `psql` report as updated?
>
> 
>
```sql
UPDATE stock SET qty = stock.qty + d.units
FROM delivery AS d
WHERE stock.sku = d.sku;
```
>
> 2. What does `DELETE FROM stock;` do? Will the server stop you because there is no `WHERE`?

> [!check]- Answer & Why
>
> 1. A1 becomes **15 or 17, not 22**, and `psql` reports `UPDATE 2` (A1 and C3). The join produces two candidate rows for A1, but each target row is updated only once, using one of them. Which one is not reliably predictable. No error or warning appears.
> 2. It **deletes all four rows** and reports `DELETE 4`. No `WHERE` means "every row qualifies". PostgreSQL does not ask for confirmation.

### Conceptual Why + Worked Example

#### The three write statements

| Statement | Shape | What it acts on | `psql` reports |
| --- | --- | --- | --- |
| `INSERT` | `INSERT INTO t (cols) VALUES (...)` | adds new rows | `INSERT 0 n` |
| `UPDATE` | `UPDATE t SET col = expr WHERE p` | changes rows where `p` is TRUE | `UPDATE n` |
| `DELETE` | `DELETE FROM t WHERE p` | removes whole rows where `p` is TRUE | `DELETE n` |

`n` is the number of rows affected. The `0` in `INSERT 0 n` is a leftover field that you can ignore.

Three details matter:

- In `INSERT`, a column you leave out gets its default value, which is `NULL` in our tables.
- In `UPDATE`, the right side of `=` reads the row's **old** values.
- `INSERT` can take a `SELECT` in place of `VALUES`, inserting that query's result.

Adding `RETURNING columns` to any of the three makes it show the affected rows. For `UPDATE` you see the new values by default, and for `DELETE` the removed ones.

#### The safety net

By default, every statement you type is made permanent as soon as it succeeds. This is called **autocommit**.

A **transaction** is a group of statements whose changes are kept together or discarded together:

- `BEGIN` opens it.
- `COMMIT` keeps the changes.
- `ROLLBACK` discards them.

```mermaid
flowchart TD
    A["1. Write the expected result by hand"] --> B["2. Preview target rows with SELECT"]
    B --> C["3. BEGIN"]
    C --> D["4. Write the change with RETURNING"]
    D --> E{"5. SELECT: does it match step 1?"}
    E -->|yes| F["COMMIT: change is kept"]
    E -->|no| G["ROLLBACK: row changes are discarded"]
```

#### Watch the net catch a disaster

```sql
BEGIN;                        -- nothing from here on is permanent yet
DELETE FROM stock;            -- DELETE 4
SELECT COUNT(*) FROM stock;   -- 0, your session sees its own change
ROLLBACK;                     -- discard it
SELECT COUNT(*) FROM stock;   -- 4
```

A **session** is one connection from `psql` to the server. On current versions, the default prompt shows `*` while a transaction is open.

#### Worked example 1: UPDATE and DELETE

**Task:** raise by 2 every price below 10, then remove items with quantity zero.

**Expected by hand:** B2 goes from 8 to 10, C3 from 5 to 7, and only B2 is removed.

```sql
-- Preview with the exact WHERE you plan to use
SELECT sku, price FROM stock WHERE price < 10;   -- B2 8, C3 5

BEGIN;                                           -- open the net

UPDATE stock SET price = price + 2
WHERE price < 10
RETURNING sku, price;                            -- B2 10, C3 7 / UPDATE 2

SELECT sku, qty FROM stock WHERE qty = 0;        -- preview the delete: B2 0

DELETE FROM stock
WHERE qty = 0
RETURNING sku, item;                             -- B2 pencil / DELETE 1

SELECT * FROM stock ORDER BY sku;                -- verify the whole result
COMMIT;                                          -- it matches, so keep it
```

The final table is A1 (10, 40), C3 (25, 7) and D4 (`NULL`, 15), shown as (qty, price). D4 survives because `NULL = 0` is UNKNOWN, and only TRUE qualifies.

#### Worked example 2: insert or update (upsert)

Rerun `setup.sql`.

**Task:** 6 more notebooks arrived, plus 12 markers, a new item priced 20. You want "add to the row if it exists, otherwise create it". That is an **upsert**.

```sql
SELECT sku, qty FROM stock WHERE sku IN ('A1', 'E5');  -- only A1, qty 10

BEGIN;
INSERT INTO stock (sku, item, qty, price)
VALUES ('A1', 'notebook',  6, 40),
       ('E5', 'marker',   12, 20)
ON CONFLICT (sku)                          -- if this sku is already there...
DO UPDATE SET qty = stock.qty + EXCLUDED.qty
RETURNING sku, qty, price;
COMMIT;
```

| Name in `SET` | Which row it means | qty for A1 |
| --- | --- | --- |
| `stock.qty` | the row already stored | 10 |
| `EXCLUDED.qty` | the row you proposed, which was kept out | 6 |

The output is A1 (16, 40) and E5 (12, 20), with `INSERT 0 2`, a count that includes both the inserted and the updated row.

The `(sku)` part is the **conflict target**: the key whose clash you are handling. It works here because the server was told to enforce `sku` as the key.

#### Worked example 3: repairing the entry prediction

Rerun `setup.sql`. First preview the join behind the faulty update:

| sku | old qty | units |
| --- | --- | --- |
| A1 | 10 | 5 |
| A1 | 10 | 7 |
| C3 | 25 | 10 |

There are three rows for two target items. The **grain** (what one row means) is "one delivery", but an update needs **one source row per target row**. So add up the deliveries first.

```sql
BEGIN;
UPDATE stock AS s
SET qty = s.qty + d.total              -- no "s." on the left of =
FROM (SELECT sku, SUM(units) AS total
      FROM delivery
      GROUP BY sku) AS d               -- one row per sku
WHERE s.sku = d.sku                    -- join condition
RETURNING s.sku, s.qty;                -- A1 22, C3 35 / UPDATE 2
COMMIT;
```

### Faded Example

Rerun `setup.sql`. Two deliveries of a new code, E5, are recorded. Merge **all** deliveries into `stock`, creating any item that is missing.

> [!question] Fill in the blanks (a) to (e), then predict the output
>
> 
>
```sql
BEGIN;
INSERT INTO delivery (sku, units) VALUES ('E5', 4), ('E5', 3);

INSERT INTO stock (sku, qty)
SELECT sku, SUM(units)
FROM delivery
GROUP BY ___(a)___
ON CONFLICT (___(b)___)
DO UPDATE SET qty = ___(c)___ + ___(d)___
RETURNING sku, item, qty;

SELECT * FROM stock ORDER BY sku;
___(e)___;   -- you decide this was only a rehearsal
```

> [!check]- Answer & Why
>
> - (a) `sku`. The proposed rows must have one row per key.
> - (b) `sku`. That is the key that can clash.
> - (c) `stock.qty`, the quantity already stored.
> - (d) `EXCLUDED.qty`, the delivery total that was proposed.
> - (e) `ROLLBACK`. It discards both the merge and the two E5 delivery rows, because all were written after `BEGIN`.
>
> Output: A1 notebook 22, C3 eraser 35, E5 `NULL` 7, with `INSERT 0 3`. E5 has no `item` or `price` because the insert did not supply them.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| You forgot `BEGIN` | The write is already permanent. A later `ROLLBACK` only warns that no transaction is in progress. | Type `BEGIN` first. |
| You already ran `COMMIT` | `ROLLBACK` cannot reverse it. | Verify before committing. |
| A statement errors inside a transaction | Later commands are ignored, and even `COMMIT` ends in a rollback. | Type `ROLLBACK`, fix, restart. |
| `psql` disconnects before `COMMIT` | The server discards the changes. | Commit deliberately. |
| `WHERE` evaluates to UNKNOWN | The row is not updated or deleted. | Use `IS NULL` when you mean missing. |
| One upsert proposes the same key twice | The statement fails with an error saying it cannot affect a row a second time. | Group the source first. |
| `ON CONFLICT DO NOTHING` skips a row | The row is not counted and not returned. | Do not read an empty result as a failure. |

**Contrast to remember:** duplicate source keys make an upsert with `DO UPDATE` fail loudly, but make `UPDATE ... FROM` pick one silently.

#### ROLLBACK does not rewind everything

A **sequence** is a server-side counter that hands out the next number each time you call `nextval`. A number, once handed out, stays used.

```sql
BEGIN;
SELECT nextval('ticket_no');   -- 1 (right after setup)
ROLLBACK;
SELECT nextval('ticket_no');   -- 2, not 1
```

So gaps in sequence-generated numbers are normal. A failed or conflicting insert can use up a number too, if the insert draws one from a sequence.

#### The preview is not a reservation

The preview assumes nobody changes those rows between your `SELECT` and your write. Another session could do so, which is an interleaving problem. Always check the `RETURNING` output too. Also finish transactions promptly, since another session trying to change the same rows may have to wait for you.

### Exit Check (Unassisted Problem & Transfer)

Write your SQL from a blank file before opening either answer.

> [!question] Problem: stocktake  
> Rerun `setup.sql`. A physical count says:
>
> - C3 actually has **22** units. This replaces the old number. Its price is 5.
> - F6, `glue`, is new, with 9 units at price 25.
>
> Apply both in **one statement**. Then remove every item whose quantity is zero **or unknown**. Preview, protect, verify, and predict each row count.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT * FROM stock WHERE sku IN ('C3', 'F6');          -- only C3
SELECT * FROM stock WHERE qty = 0 OR qty IS NULL;       -- B2, D4

BEGIN;
INSERT INTO stock (sku, item, qty, price)
VALUES ('C3', 'eraser', 22, 5), ('F6', 'glue', 9, 25)
ON CONFLICT (sku) DO UPDATE SET qty = EXCLUDED.qty
RETURNING *;                                            -- INSERT 0 2

DELETE FROM stock
WHERE qty = 0 OR qty IS NULL
RETURNING *;                                            -- DELETE 2

SELECT * FROM stock ORDER BY sku;
COMMIT;
```
>
> Final rows are A1 (10, 40), C3 (22, 5) and F6 (9, 25).
>
> **Why:** a count replaces, so the new value is `EXCLUDED.qty` alone. Adding `stock.qty` would give 47. `IS NULL` is required because `qty = 0` never catches D4.

> [!question] Transfer: a library's fines  
> Run this setup:
>
> 
>
```sql
DROP TABLE IF EXISTS member, payment;
DROP SEQUENCE IF EXISTS receipt_no;
CREATE TABLE member (code text PRIMARY KEY, fines integer);
CREATE TABLE payment (code text, amount integer);
INSERT INTO member VALUES ('M1', 100), ('M2', 50), ('M3', NULL);
INSERT INTO payment VALUES ('M1', 30), ('M1', 20), ('M2', 50);
CREATE SEQUENCE receipt_no;
```
>
> A colleague then runs:
>
> 
>
```sql
BEGIN;
UPDATE member AS m SET fines = m.fines - p.amount
FROM payment AS p
WHERE m.code = p.code;
SELECT nextval('receipt_no');
ROLLBACK;
```
>
> 1. Inside the transaction, what could M1's fines be, and what is the row count?
> 2. After `ROLLBACK`, what are the fines, and what will the next `nextval` return?
> 3. Write a correct update and predict the result.

> [!check]- Answer & Why
>
> 1. M1 is **70 or 80**, depending on which payment row was used. The count is `UPDATE 2`.
> 2. The fines are back to 100, 50 and `NULL`. The next `nextval` returns **2**, because `ROLLBACK` does not give sequence numbers back.
> 3. Group the payments so each member has one source row:
>
> 
>
```sql
BEGIN;
UPDATE member AS m SET fines = m.fines - p.total
FROM (SELECT code, SUM(amount) AS total
      FROM payment GROUP BY code) AS p
WHERE m.code = p.code
RETURNING m.code, m.fines;    -- M1 50, M2 0 / UPDATE 2
COMMIT;
```
>
> M3 is untouched because it has no matching payment row.

### Retention Anchors

**Decision triggers**

- About to write? Predict, preview, `BEGIN`, write, verify, then `COMMIT` or `ROLLBACK`.
- "Change it if present, else add it": use `ON CONFLICT ... DO UPDATE`.
- "Update from another table": first ensure one source row per target row.
- "Which rows did I just touch?": add `RETURNING`.

**Invariants**

- Without `BEGIN`, each successful statement commits by itself.
- `UPDATE` and `DELETE` act only where `WHERE` is TRUE. With no `WHERE`, they act on every row.
- `ROLLBACK` discards the transaction's row changes, but not consumed sequence numbers.

**Error traps**

- "The server will block a `DELETE` with no `WHERE`." It will not.
- "`UPDATE ... FROM` applies every match in turn." Each target row is updated once.
- "A column left out of `SET` gets replaced by the proposed value." It keeps its stored value.
- "No error means the change is right." Check the row count and the rows.
