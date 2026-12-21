## Common Table Expressions

### Advance Organizer

**Goal.** Build a multi-part report as a series of small named results, and check each one before you use it.

**Refreshers.**

- A *subquery* (ch02.it01) is a query inside another query. A *derived table* is a subquery in `FROM` whose result you treat as a table.
- *Grouping* (ch01.it07) collapses the rows that share a grouping key into one row, so aggregates such as `SUM` and `COUNT` are computed per group.
- *Grain* means what one row of a result stands for, such as "one order" or "one customer".

**When the procedure applies.** Use it when a report combines facts at different grains, or when you would otherwise nest subqueries several levels deep.

**The new tool.** A **common table expression (CTE)** is a query result that you name at the top of a statement and then use like a table, inside that statement only. You write it with the word `WITH`.

### Setup: a tiny shop

Paste this into `psql` (the PostgreSQL terminal client), connected to your disposable database.

```sql
CREATE TEMP TABLE customers (customer_id, name) AS
  VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Cora');
CREATE TEMP TABLE orders (order_id, customer_id) AS
  VALUES (101, 1), (102, 1), (103, 2);
CREATE TEMP TABLE order_items (order_id, amount) AS
  VALUES (101, 30), (101, 20), (102, 50), (103, 40);
CREATE TEMP TABLE payments (order_id, amount) AS
  VALUES (101, 10), (101, 15), (103, 10);
```

`VALUES` lets you type rows directly into a query. A `TEMP` (temporary) table disappears when you quit that `psql` session.

The report we want has one row per customer, with the total **ordered**, the total **paid**, and the amount still **owed**.

> [!question] Entry Prediction  
> A first attempt joins everything and then groups:
>
> 
>
```sql
SELECT c.name, SUM(i.amount) AS ordered, SUM(p.amount) AS paid
FROM customers c
LEFT JOIN orders o      ON o.customer_id = c.customer_id
LEFT JOIN order_items i ON i.order_id = o.order_id
LEFT JOIN payments p    ON p.order_id = o.order_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```
>
> Ana ordered $30 + 20 + 50 = 100$ and paid $10 + 15 = 25$. What will the query report for her?

> [!check]- Answer & Why  
> It reports **ordered 150, paid 50**.
>
> Order 101 has 2 items and 2 payments. The join pairs every item with every payment of that order, giving $2 \times 2 = 4$ rows:
>
| order_id | item amount | payment amount |
| --- | --- | --- |
| 101 | 30 | 10 |
| 101 | 30 | 15 |
| 101 | 20 | 10 |
| 101 | 20 | 15 |
| 102 | 50 | NULL |
>
> Each item is counted twice and so is each payment. This is **join fan-out**. Ben has one item and one payment, so his row looks correct. A test using only Ben would miss the bug.

### Conceptual Why + Worked Example

**Why it goes wrong.** Items and payments are two separate lists that both hang off an order. Joining them directly multiplies one list by the other.

**The fix.** Shrink each list to **one row per order** first, then join. Each shrinking job gets its own name. This is **stepwise composition**: build a large query from small results, each using the ones before it.

```mermaid
flowchart TD
    OI["order_items<br/>grain: one item line<br/>4 rows"] -->|"group by order_id"| IT["item_totals<br/>grain: one order that has items<br/>3 rows"]
    PY["payments<br/>grain: one payment<br/>3 rows"] -->|"group by order_id"| PT["paid_totals<br/>grain: one order that has payments<br/>2 rows"]
    O["orders<br/>grain: one order<br/>3 rows"] -->|"preserved side"| OB["order_balance<br/>grain: one order<br/>3 rows"]
    IT -->|"left join on order_id"| OB
    PT -->|"left join on order_id"| OB
    C["customers<br/>grain: one customer<br/>3 rows"] -->|"preserved side"| F["final report<br/>grain: one customer<br/>3 rows"]
    OB -->|"left join, then group"| F
```

#### Step 1: name one small result and look at it

```sql
WITH item_totals AS (                       -- the name of the step
  SELECT order_id, SUM(amount) AS ordered   -- its definition
  FROM order_items
  GROUP BY order_id                         -- intended grain: one order
)
SELECT * FROM item_totals ORDER BY order_id; -- main query: inspect the step
```

```text
 order_id | ordered
----------+---------
      101 |      50
      102 |      50
      103 |      40
```

`WITH name AS ( query )` defines the step. The `SELECT` after the closing parenthesis is the **main query**. The whole thing is one statement, ending at one semicolon.

#### Step 2: run an intermediate grain check

An **intermediate grain check** tests a step before anything is built on it. Keep the `WITH` part and replace the main query with a test.

```sql
-- Test A: does any order_id appear more than once? Expect 0 rows.
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
)
SELECT order_id, COUNT(*) FROM item_totals
GROUP BY order_id HAVING COUNT(*) > 1;

-- Test B: did any money appear or vanish? Expect two equal numbers.
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
)
SELECT (SELECT SUM(ordered) FROM item_totals) AS step_total,
       (SELECT SUM(amount)  FROM order_items) AS base_total;
```

Test A returns no rows, and Test B returns `140` and `140`.

Here `GROUP BY order_id` already guarantees Test A. The test matters more after a join, where rows can multiply without you noticing.

#### Step 3: add the other steps

Several CTEs share **one** `WITH`, separated by commas. A later step may read an earlier one.

```sql
WITH item_totals AS (                   -- grain: one order with items
  SELECT order_id, SUM(amount) AS ordered
  FROM order_items
  GROUP BY order_id
),
paid_totals AS (                        -- grain: one order with payments
  SELECT order_id, SUM(amount) AS paid
  FROM payments
  GROUP BY order_id
),
order_balance AS (                      -- grain: one order
  SELECT o.order_id, o.customer_id,
         COALESCE(i.ordered, 0) AS ordered,
         COALESCE(p.paid, 0)    AS paid
  FROM orders o                         -- keep every order
  LEFT JOIN item_totals i ON i.order_id = o.order_id
  LEFT JOIN paid_totals p ON p.order_id = o.order_id
)
SELECT * FROM order_balance ORDER BY order_id;
```

```text
 order_id | customer_id | ordered | paid
----------+-------------+---------+------
      101 |           1 |      50 |   25
      102 |           1 |      50 |    0
      103 |           2 |      40 |   10
```

**Check before continuing.**

- There are 3 rows, matching the 3 orders, and no `order_id` repeats.
- `ordered` adds to 140, matching `order_items`.
- `paid` adds to 35, matching `payments` ($10 + 15 + 10$).

`LEFT JOIN` keeps order 102, which has no payment. `COALESCE` turns its missing total into 0.

#### Step 4: compose the report

Keep the three steps and replace the main query:

```sql
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
),
paid_totals AS (
  SELECT order_id, SUM(amount) AS paid FROM payments GROUP BY order_id
),
order_balance AS (
  SELECT o.order_id, o.customer_id,
         COALESCE(i.ordered, 0) AS ordered,
         COALESCE(p.paid, 0)    AS paid
  FROM orders o
  LEFT JOIN item_totals i ON i.order_id = o.order_id
  LEFT JOIN paid_totals p ON p.order_id = o.order_id
)
SELECT c.name,
       COALESCE(SUM(b.ordered), 0)          AS ordered,
       COALESCE(SUM(b.paid), 0)             AS paid,
       COALESCE(SUM(b.ordered - b.paid), 0) AS owed
FROM customers c                            -- keep Cora, who has no orders
LEFT JOIN order_balance b ON b.customer_id = c.customer_id
GROUP BY c.customer_id, c.name              -- grain: one customer
ORDER BY c.customer_id;
```

```text
 name | ordered | paid | owed
------+---------+------+------
 Ana  |     100 |   25 |   75
 Ben  |      40 |   10 |   30
 Cora |       0 |    0 |    0
```

#### The general procedure

1. State the grain of the final report in words.
2. List the facts it needs and the grain of each source table.
3. Give each change of grain or meaning its own named step.
4. Check each step: its rows, repeated keys, and totals against the source.
5. Compose the final query from the checked steps.

**Link to ch01.it09 (English → algebra → SQL).** Each CTE is a name for an intermediate relation, as you might write on paper:

- `item_totals ←` group `order_items` by order, summing amounts
- `order_balance ← orders` left-joined to `item_totals`, then to `paid_totals`

The SQL now reads in the same order as your reasoning.

### Faded Example

New report: for each customer, the **number of items** bought and the **number of payments** made. Fill in blanks A, B and C on paper, then predict the rows.

> [!question] Complete the steps
>
> 
>
```sql
WITH item_counts AS (          -- given: one row per order with items
  SELECT order_id, COUNT(*) AS n_items FROM order_items GROUP BY order_id
),
payment_counts AS (
  ___A___                      -- one row per order with payments
),
per_order AS (                 -- one row per order, including 102
  SELECT o.order_id, o.customer_id,
         COALESCE(i.n_items, 0) AS n_items,
         ___B___ AS n_payments
  FROM orders o
  LEFT JOIN item_counts i ON i.order_id = o.order_id
  ___B___ payment_counts p ON p.order_id = o.order_id
)
SELECT c.name,
       COALESCE(SUM(x.n_items), 0)    AS items,
       COALESCE(SUM(x.n_payments), 0) AS payments
FROM customers c
LEFT JOIN per_order x ON x.customer_id = c.customer_id
___C___
ORDER BY c.customer_id;
```

> [!check]- Answer & Why  
> **A:** `SELECT order_id, COUNT(*) AS n_payments FROM payments GROUP BY order_id`. It shrinks payments to one row per order before any join, so they cannot multiply the items.
>
> **B:** `COALESCE(p.n_payments, 0)` and `LEFT JOIN`. An inner join would drop order 102, and Ana would lose an item.
>
> **C:** `GROUP BY c.customer_id, c.name`. The final grain is one customer, and the key keeps two customers with the same name apart.
>
| name | items | payments |
| --- | --- | --- |
| Ana | 3 | 2 |
| Ben | 1 | 1 |
| Cora | 0 | 0 |
>
> Note that the outer step uses `SUM`, not `COUNT`. You are adding up counts that are already stored in `per_order`. `COUNT(x.n_items)` would count Ana's orders (2) instead of her items (3).

### Boundary Conditions & Failure Modes

#### 1. A CTE lives for one statement

A tempting belief is that once you have defined `item_totals`, you can query it again later. Run these two statements:

```sql
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
)
SELECT COUNT(*) FROM item_totals;   -- returns 3

SELECT * FROM item_totals;          -- a new statement
```

```text
ERROR:  relation "item_totals" does not exist
```

The name ended at the first semicolon. Compare the lifetimes: a CTE lasts for one statement, while the `TEMP` tables from the setup last for your whole session.

#### 2. A CTE is not always computed once and stored first

A CTE describes **which rows you mean**. PostgreSQL chooses **how** to get them. Two terms:

- **Inline** (or *fold*): merge the CTE's definition into the main query, so there is no separate intermediate result.
- **Materialize**: compute the CTE's result separately and hold it, so the main query reads from it.

You can see the choice. `EXPLAIN` prints PostgreSQL's *plan*, its intended list of operations, without running the query. For now, look only for the words **`CTE Scan`**, which mean "read from a separately computed CTE".

```sql
EXPLAIN (COSTS OFF)        -- hides the cost estimates
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
)
SELECT * FROM item_totals WHERE order_id = 101;
```

On PostgreSQL 16:

```text
 GroupAggregate
   ->  Seq Scan on order_items
         Filter: (order_id = 101)
```

There is no `CTE Scan`. The outer `WHERE` moved inside, so rows are filtered while `order_items` is read, before grouping. (`Seq Scan` means reading the table's rows one after another.)

Now change the first line of the CTE to `WITH item_totals AS MATERIALIZED (`:

```text
 CTE Scan on item_totals
   Filter: (order_id = 101)
   CTE item_totals
     ->  HashAggregate
           Group Key: order_items.order_id
           ->  Seq Scan on order_items
```

This time all orders are totalled first, and the filter is applied afterwards. Both queries return the same row. Plan details can differ between versions and data.

#### The default rules

These apply to the read-only CTEs in this unit, in PostgreSQL 12 and later. A **volatile** function is one that can return a different value on each call, such as `random()`.

| Situation | What PostgreSQL does |
| --- | --- |
| Used once, no volatile function | Inlines it by default |
| Used two or more times | Computes it once by default |
| Contains a volatile function | Keeps it separate |
| You write `MATERIALIZED` | Computes it separately |
| You write `NOT MATERIALIZED` (no volatile function) | Inlines it, even if that repeats work |

Before version 12, PostgreSQL always materialized, which is one source of the old belief. So do not assume that rewriting a query with `WITH` makes it faster or slower. Check the plan.

#### 3. Other ways it breaks

| Failure | What happens | What to do |
| --- | --- | --- |
| A step reads a CTE defined **after** it | `ERROR: relation "..." does not exist` | Define steps before they are used |
| A CTE has the same name as a table, such as `orders` | Within that statement, the name means the CTE | Use a distinct name such as `order_balance` |
| A step uses an inner join where rows must be kept | No error, but rows silently vanish | Compare row counts and totals with the source |
| A step still joins two child lists directly | Fan-out remains; naming it fixes nothing | Group each list to the parent key first |

A repeated-key test alone cannot detect **missing** rows. Pair it with a count or a total.

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening the keys.

> [!question] Problem 1: above-average orders  
> Using the shop tables, list the customer name, order ID and order total for every order whose total is **above the average order total**. Then:
>
> 1. State the grain of your CTE.
> 2. Say whether PostgreSQL, by default, inlines it or computes it once, and why.

> [!check]- Answer & Why
>
> 
>
```sql
WITH item_totals AS (
  SELECT order_id, SUM(amount) AS ordered FROM order_items GROUP BY order_id
)
SELECT c.name, t.order_id, t.ordered
FROM item_totals t
JOIN orders o    ON o.order_id = t.order_id
JOIN customers c ON c.customer_id = o.customer_id
WHERE t.ordered > (SELECT AVG(ordered) FROM item_totals)
ORDER BY t.order_id;
```
>
> The average is $140 / 3 \approx 46.67$, so the result is Ana 101 (50) and Ana 102 (50).
>
> **Grain:** one order that has items. You must total per order first, because `AVG(amount)` on `order_items` would give the average *item line* (35), which answers a different question.
>
> **Execution:** `item_totals` is used twice (in `FROM` and in the scalar subquery), so by default it is computed once.
>
> **Boundary:** an order with no items would not appear in `item_totals`, so it would not count in the average. If it should count as 0, start from `orders`, left join, and use `COALESCE`.

> [!question] Problem 2: transfer to a school timetable
>
| courses | enrollments (course_id, student) | sessions (course_id, minutes) |
| --- | --- | --- |
| 1 Databases | (1, Li), (1, Mia), (1, Noor) | (1, 90), (1, 60) |
| 2 Networks | none | (2, 45) |
>
> A colleague needs students and teaching minutes per course. They write this:
>
> 
>
```sql
WITH combined AS (
  SELECT c.course_id, c.title, e.student, s.minutes
  FROM courses c
  LEFT JOIN enrollments e ON e.course_id = c.course_id
  LEFT JOIN sessions s    ON s.course_id = c.course_id
)
SELECT title, COUNT(student) AS students, SUM(minutes) AS minutes
FROM combined
GROUP BY course_id, title;
```
>
> They say, "It is in a CTE, so it is computed once and stored. There can be no double counting, and I can run `SELECT * FROM combined` afterwards."
>
> 1. Predict their numbers.
> 2. Write a correct query.
> 3. Respond to both claims.

> [!check]- Answer & Why  
> **1. Their result**
>
| title | students | minutes |
| --- | --- | --- |
| Databases | 6 | 450 |
| Networks | 0 | 45 |
>
> Databases has $3 \times 2 = 6$ joined rows. Each student appears twice, and the 150 minutes appear three times.
>
> **2. Correct query**
>
> 
>
```sql
WITH student_counts AS (
  SELECT course_id, COUNT(*) AS students FROM enrollments GROUP BY course_id
),
minute_totals AS (
  SELECT course_id, SUM(minutes) AS minutes FROM sessions GROUP BY course_id
)
SELECT c.title,
       COALESCE(s.students, 0) AS students,
       COALESCE(m.minutes, 0)  AS minutes
FROM courses c
LEFT JOIN student_counts s ON s.course_id = c.course_id
LEFT JOIN minute_totals m  ON m.course_id = c.course_id
ORDER BY c.course_id;
```
>
> The result is Databases 3 and 150, Networks 0 and 45. No final grouping is needed, because each CTE already has at most one row per course.
>
> **3. The claims**
>
> - Computing a result once does not change its grain. `combined` still has 6 rows for Databases. Also, a CTE used once, with no volatile function, is inlined by default, so it need not be stored at all.
> - `SELECT * FROM combined` as a separate statement fails with `relation "combined" does not exist`.

### Retention Anchors

**Decision triggers**

- Two child lists under one parent (items and payments): group **each** to the parent key, then join.
- A nested query you cannot explain in one sentence per level: name the levels with `WITH`.
- A surprising total: make each CTE the main query's `FROM` in turn until you find the wrong step.

**Invariants**

- Every step has a grain that you can say in words.
- Joining to a step with at most one row per join key does not multiply rows.
- A CTE's name ends with its statement.

**Error traps**

- "It is in a CTE, so it is computed once and stored." Not necessarily: PostgreSQL may inline it.
- "I defined it a moment ago." A new statement cannot see it.
- "No error, so the numbers are right." Fan-out and dropped rows raise no error.

**Next:** ch02.it04 introduces window functions, which compute values across related rows while keeping those rows separate.

**Sources:** [PostgreSQL documentation, 7.8 WITH Queries](https://www.postgresql.org/docs/current/queries-with.html) · [PostgreSQL commit note on the version 12 materialization change](https://www.postgresql.org/message-id/E1gv7F7-0003kE-Jb@gemulon.postgresql.org). Query results and plans shown above were produced on PostgreSQL 16.15.
