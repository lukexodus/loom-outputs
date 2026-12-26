## Joins and the Row-Multiplication Trap

### Advance Organizer

**The incident.** A shop copies its sales data into a second database used only for reports. Someone adds payment details to the revenue report. The query runs without any error, and the revenue figure is now wrong. Nobody edited a single order.

The cause is a **join**, a query step that places rows from two tables side by side wherever a rule you write says they belong together.

**Goal.** By the end of this unit you can:

- predict how many rows a join will return **before you run it**
- spot a `SUM` that has been inflated because rows were repeated
- repair the query and check the repair

**What you already have.**

- From *Tables, Rows and Keys*: a **primary key** identifies exactly one row, and a **foreign key** is a column that points to a key in another table.
- From *Asking Questions in SQL*: `WHERE` filters rows, `GROUP BY` collects rows into groups, and `COUNT`, `SUM` and `MAX` turn many rows into one number.

**When this applies.** Use this procedure whenever a query reads from two or more tables, especially if it then counts or adds something.

**Two terms before you start.**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Grain** | What one row of a table stands for | "one row per order" |
| **Match** | A pair of rows, one from each table, for which the join rule is true | order 101 with a payment for order 101 |

---

> [!question] Entry Prediction  
> **orders** (one row per order)
>
| order_id | customer | amount |
| --- | --- | --- |
| 101 | Ana | 50 |
| 102 | Ben | 50 |
| 103 | Cara | 80 |
>
> **payments** (one row per payment)
>
| payment_id | order_id | paid |
| --- | --- | --- |
| P1 | 101 | 30 |
| P2 | 101 | 20 |
| P3 | 102 | 50 |
>
> True order revenue is 50 + 50 + 80 = **180**. A query pairs each order with its payments and keeps only the orders that have a payment. It then adds up `amount`.
>
> Write down two numbers before opening the answer: **how many rows** are paired up, and **what total** comes out?

> [!check]- Answer & Why  
> **3 rows, total 150.**
>
| order_id | amount | payment_id |
| --- | --- | --- |
| 101 | 50 | P1 |
| 101 | 50 | P2 |
| 102 | 50 | P3 |
>
> Order 101 has two payments, so its row, **including its amount of 50**, appears twice. Order 103 has no payment, so it disappears.
>
> The two errors are +50 (101 counted again) and −80 (103 lost): 180 + 50 − 80 = 150.
>
> Notice the trap: 3 orders went in and 3 rows came out. A check that only compares row counts would pass this broken result.

---

### Conceptual Why + Worked Example

#### Why rows multiply

A join builds its result **one match at a time**. Each match becomes one output row, and that row carries a full copy of the columns from both sides.

```mermaid
flowchart LR
    subgraph L["orders: one row per order"]
        O1["101, amount 50"]
        O2["102, amount 50"]
        O3["103, amount 80"]
    end
    subgraph R["payments: one row per payment"]
        P1["P1, order 101, paid 30"]
        P2["P2, order 101, paid 20"]
        P3["P3, order 102, paid 50"]
    end
    O1 --> P1
    O1 --> P2
    O2 --> P3
    O3 -. "no match" .-> N["empty partner"]
```

Count the solid arrows: each one is an output row. Two arrows leave order 101, so order 101 appears twice.

This is **one-to-many fan-out**: one row on one side matches many rows on the other, so the single row is repeated once per match.

#### Inner join and left join

The two joins differ only in what happens to a row with no partner.

| Join | Matched rows | A left-table row with no match |
| --- | --- | --- |
| `INNER JOIN` (or just `JOIN`) | one output row per match | dropped |
| `LEFT JOIN` | one output row per match | kept once, with the right-side columns empty |

The **left** table is the one written before the word `JOIN`. SQL marks an empty value as `NULL`, meaning "there is no value here". It is not the number zero.

#### Worked example: report each order with what has been paid

The SQL here is standard and runs in common databases such as PostgreSQL and SQLite. Row order in results may differ from the tables shown.

**Step 1: State the grain of each table.**

`orders` is one row per order. `payments` is one row per payment.

*Why:* the two grains differ. That is your first warning that rows may repeat.

**Step 2: Count the rows per key on the side you are joining to.**

```sql
SELECT order_id, COUNT(*) AS payment_rows
FROM payments
GROUP BY order_id;
```

| order_id | payment_rows |
| --- | --- |
| 101 | 2 |
| 102 | 1 |

*Why:* any count above 1 means fan-out will happen. Order 103 is absent, so it has zero matches.

**Step 3: Predict the row count.**

Let $m$ be the number of matches for one left-table row. Add this up over every left row:

- **Inner join:** add each $m$ as it is: $2 + 1 + 0 = 3$ rows.
- **Left join:** count every 0 as 1: $2 + 1 + 1 = 4$ rows.

*Why:* an inner join produces exactly one row per match. A left join also keeps one row for each unmatched left row.

**Step 4: Run the plain left join and compare with your prediction.**

```sql
SELECT o.order_id, o.amount, p.payment_id, p.paid
FROM orders AS o
LEFT JOIN payments AS p
  ON o.order_id = p.order_id;
```

`AS o` gives `orders` the short nickname `o`, so `o.amount` means "the `amount` column from `orders`". The `ON` line is the matching rule.

| order_id | amount | payment_id | paid |
| --- | --- | --- | --- |
| 101 | 50 | P1 | 30 |
| 101 | 50 | P2 | 20 |
| 102 | 50 | P3 | 50 |
| 103 | 80 | NULL | NULL |

Four rows, as predicted. Now look at what each total would be:

| Expression on this result | Value | Correct? |
| --- | --- | --- |
| `SUM(p.paid)` | 100 | Yes: each payment appears once |
| `SUM(o.amount)` | 230 | **No:** 101 is counted twice (true value 180) |
| `COUNT(*)` | 4 | Counts joined rows, not orders |
| `COUNT(p.payment_id)` | 3 | Counts payments, because `COUNT(column)` skips `NULL` |

*Why:* a value is safe to add only if each real-world thing it describes appears **once**.

**Step 5: Shrink the "many" side to one row per key, then join.**

A query in parentheses can be used as a temporary table. Here it first turns many payments into one total per order.

```sql
SELECT o.order_id, o.amount, p.total_paid
FROM orders AS o
LEFT JOIN (
    SELECT order_id, SUM(paid) AS total_paid
    FROM payments
    GROUP BY order_id
) AS p
  ON o.order_id = p.order_id;
```

| order_id | amount | total_paid |
| --- | --- | --- |
| 101 | 50 | 50 |
| 102 | 50 | 50 |
| 103 | 80 | NULL |

*Why:* after grouping, the temporary table has at most one row per `order_id`. Each order can find at most one partner, so no order can be repeated.

**Step 6: Reconcile**, which means checking the result against the source.

- Rows: 3 in `orders`, 3 in the result.
- `amount`: 180 in `orders`, 180 in the result.
- `paid`: 100 in `payments`, 100 in the result.

*Why:* checking rows **and** totals catches errors that either check alone can miss.

#### Why `DISTINCT` does not rescue the broken total

`DISTINCT` throws away repeats. It is tempting to write `SUM(DISTINCT o.amount)` on the four-row result.

That keeps each different **number** once: 50 + 80 = **130**. Orders 101 and 102 are separate sales that happen to share a price, and one of them vanishes. `DISTINCT` compares values. It does not know which real order a value came from.

---

### Faded Example

A new incident. The network dropped while a copying job was sending customers to the report database. The job sent the rows again, and one customer arrived twice.

How can that happen if `customer_id` is a primary key? Several widely used analytical databases, including BigQuery and Snowflake's standard tables, let you declare a primary key but do not enforce it. Never assume a copy is unique without checking.

> [!question] Fill the missing steps  
> **customers** (meant to be one row per customer)
>
| customer_id | name | city |
| --- | --- | --- |
| 1 | Ana | Cebu |
| 2 | Ben | Davao |
| 2 | Ben | Davao |
>
> **orders** (one row per order; customer 9 has not been copied over yet)
>
| order_id | customer_id | amount |
| --- | --- | --- |
| 201 | 1 | 100 |
| 202 | 2 | 40 |
| 203 | 2 | 60 |
| 204 | 9 | 25 |
>
> The report runs `orders LEFT JOIN customers` on `customer_id`.
>
> 1. **Grain check (done for you).** Grouping `customers` by `customer_id` shows that customer 1 has 1 row and customer 2 has **2** rows.
> 2. **Matches per order:** 201 → ___, 202 → ___, 203 → ___, 204 → ___
> 3. **Predicted rows:** left join = ___, inner join = ___
> 4. **`SUM(o.amount)` after the left join:** ___ (true value: 225)
> 5. **Repair:** fill the blank.
>
> 
>
```sql
SELECT o.order_id, o.amount, c.name, c.city
FROM orders AS o
LEFT JOIN (
    SELECT ________ customer_id, name, city
    FROM customers
) AS c
  ON o.customer_id = c.customer_id;
```

> [!check]- Answer & Why  
> **Matches:** 201 → 1, 202 → 2, 203 → 2, 204 → 0.
>
> **Rows:** left = 1 + 2 + 2 + 1 = **6**. Inner = 1 + 2 + 2 + 0 = **5**.
>
> **Inflated total:** 100 + (40 × 2) + (60 × 2) + 25 = **325**.
>
> **Blank:** `DISTINCT`. The repaired query returns 4 rows and a total of 225.
>
> **Why the fan-out happened:** the side that was supposed to be the "one" side held two rows for one key. Every order belonging to Ben was doubled.
>
> **Why `DISTINCT` is valid here:** the two Ben rows are identical in every selected column, and it removes them **before** the join. It never touches order amounts. If one copy said `Davao` and the other said `Manila`, both would survive and the fan-out would remain. You would then need a business rule for which row is correct.
>
> This repairs what the report reads. The duplicate is still stored in the table, and the copying job can still create more.

---

### Boundary Conditions & Failure Modes

#### 1. Two "many" sides multiply each other

Suppose order 101 has 2 payments and also 3 item rows. Joining `orders` to both gives $2 \times 3 = 6$ rows for that one order. `SUM(paid)` becomes 150 instead of 50.

**Repair:** group each "many" table to one row per order **separately**, then join the two summaries.

#### 2. `WHERE` can silently undo a left join

```sql
SELECT o.order_id, p.paid
FROM orders AS o
LEFT JOIN payments AS p
  ON o.order_id = p.order_id
WHERE p.paid > 25;
```

This returns only orders 101 and 102. For order 103, `paid` is `NULL`, and `NULL > 25` is not true, so `WHERE` removes the row.

If you want every order, with only the large payments attached, move the condition into the matching rule:

```sql
ON o.order_id = p.order_id AND p.paid > 25
```

This version returns all three orders.

#### 3. A weak matching rule

- If the rule is true for **every** pair, 3 orders and 3 payments give 3 × 3 = 9 rows.
- If you match on a column that repeats on **both** sides, such as a customer's name, rows multiply in both directions.
- A `NULL` key matches nothing, not even another `NULL`.

#### 4. Checks that pass on wrong data

| Check | Catches | Can miss |
| --- | --- | --- |
| Result rows = source rows | a net gain or loss of rows | a gain and a loss that cancel, as in the entry prediction |
| Result total = source total | most repeated or lost amounts | amounts attached to the wrong customer |
| One row per key | repeated keys | missing keys and wrong values |

No single check proves a result is correct. Use the checks together, and also trace a few individual rows back to their source.

#### 5. Checking a large table

You cannot read a million groups by eye. Filter the grouped result so only repeated keys remain:

```sql
SELECT *
FROM (
    SELECT order_id, COUNT(*) AS n
    FROM payments
    GROUP BY order_id
) AS counts
WHERE n > 1;
```

For `payments`, repeats can be legitimate (two part-payments). For a table meant to have one row per key, any row returned here is a defect.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **invoices**
>
| invoice_id | amount |
| --- | --- |
| 1 | 200 |
| 2 | 200 |
| 3 | 50 |
| 4 | 90 |
>
> **refunds**
>
| refund_id | invoice_id | refunded |
| --- | --- | --- |
| R1 | 1 | 20 |
| R2 | 1 | 10 |
| R3 | 1 | 5 |
| R4 | 3 | 50 |
>
> 1. How many rows do the inner join and the left join (from `invoices`) return?
> 2. What is `SUM(amount)` after each?
> 3. What does `SUM(DISTINCT amount)` give after the left join?
> 4. Write a query that returns one row per invoice with its total refunded.

> [!check]- Answer & Why  
> Matches per invoice are 3, 0, 1, 0.
>
> 1. Inner: 3 + 0 + 1 + 0 = **4 rows**. Left: 3 + 1 + 1 + 1 = **6 rows**.
> 2. Inner: (200 × 3) + 50 = **650**. Left: (200 × 3) + 200 + 50 + 90 = **940**. The true value is **540**.
> 3. 200 + 50 + 90 = **340**. Invoices 1 and 2 share a value, so one real invoice is lost.
> 4. Group the refunds first:
>
> 
>
```sql
SELECT i.invoice_id, i.amount, r.total_refunded
FROM invoices AS i
LEFT JOIN (
    SELECT invoice_id, SUM(refunded) AS total_refunded
    FROM refunds
    GROUP BY invoice_id
) AS r
  ON i.invoice_id = r.invoice_id;
```
>
> **Why it works:** there is at most one summary row per invoice, so the result has 4 rows and `amount` totals 540. Refunds total 85. Invoices 2 and 4 show `NULL` because they have no refunds.

> [!question] Transfer: inputs for a machine-learning model  
> A team trains a model (a program that learns patterns from example rows). It needs one row per customer, with two input numbers: **login count** and **support message count**.
>
> Customer A has 3 logins and 2 messages. Customer B has 4 logins and no messages.
>
> 
>
```sql
SELECT c.customer_id,
       COUNT(l.login_id)   AS login_count,
       COUNT(m.message_id) AS message_count
FROM customers AS c
LEFT JOIN logins AS l
  ON c.customer_id = l.customer_id
LEFT JOIN messages AS m
  ON c.customer_id = m.customer_id
GROUP BY c.customer_id;
```
>
> The second join applies to the result of the first. The output has exactly one row per customer, so the team's row-count check passes.
>
> What numbers does the model receive? How would you fix the query?

> [!check]- Answer & Why
>
| Customer | Rows before grouping | login_count | message_count |
| --- | --- | --- | --- |
| A | 3 × 2 = 6 | **6** (true: 3) | **6** (true: 2) |
| B | 4 × 1 = 4 | 4 (correct) | 0 (correct) |
>
> Customer A's numbers are inflated while B's are right. The model would learn from false differences between customers, and no error message appears. `GROUP BY` restored one row per customer but did not undo the repeated counting.
>
> **Fix:** summarize each "many" table before joining.
>
> 
>
```sql
SELECT c.customer_id, l.login_count, m.message_count
FROM customers AS c
LEFT JOIN (
    SELECT customer_id, COUNT(*) AS login_count
    FROM logins
    GROUP BY customer_id
) AS l
  ON c.customer_id = l.customer_id
LEFT JOIN (
    SELECT customer_id, COUNT(*) AS message_count
    FROM messages
    GROUP BY customer_id
) AS m
  ON c.customer_id = m.customer_id;
```
>
> A gets 3 and 2. B gets 4 and `NULL`, which here means "no matching messages". The team must decide explicitly that the model should read this as zero.
>
> `COUNT(DISTINCT l.login_id)` would also give correct counts if each login has a unique ID. It would not repair a `SUM` of amounts, so summarizing first is the more general method.

---

### Retention Anchors

**Decision triggers**

- About to write `JOIN`? Say the grain of both tables out loud.
- About to `SUM` or `COUNT` after a join? Ask: "Can the thing I am adding appear more than once?"
- Need to keep rows with no partner? Use `LEFT JOIN`, then inspect every `WHERE` condition on the right table.

**Invariants** (statements that must stay true)

- Inner join rows = the total number of matches.
- Left join rows = inner join rows + unmatched left rows.
- If the right side has at most one row per join key, a left join keeps exactly the left table's row count.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "A join does not change the number of rows." | It can add rows, remove rows, or both at once. |
| "`DISTINCT` fixes inflated totals." | It removes equal values or identical rows, which may not be the accidental copies. |
| "The row count matches, so the data is right." | Gains and losses can cancel, and values can be wrong inside correctly counted rows. |
| "It is a primary key, so it cannot repeat." | True only where the database enforces it. Check copied data. |

**The routine:** grain → matches per key → predicted rows → run → reconcile rows and totals.
