## From English to Algebra to SQL

### Advance Organizer

**Goal.** Given an English question and a schema you have never seen, you will do four things: state what one result row means, sketch the operator tree, write the SQL, and check it against rows you computed by hand. Along the way you will meet three new ideas: **result grain**, **join fan-out**, and the **hand-computed test case**.

**Quick refreshers.**

- *Set operations (ch01.it06):* UNION, INTERSECT and EXCEPT combine two result tables of the same shape, which shows that every result has a definite shape you can describe.
- *Logical order (ch01.it08):* the database runs FROM and JOIN first, then WHERE, GROUP BY, HAVING, SELECT, and finally ORDER BY and LIMIT, so joins build all their rows before grouping collapses them.

**When this applies.** Use it whenever a question mentions "for each ...", "how many ...", or "total ...", especially across more than one table. This is where queries most often return plausible wrong numbers.

**Practice data.** The tables below are the exact rows in this unit's disposable practice database. Load them with the setup script shipped with the unit (default name `ch01_it09_setup.sql`): `psql -f ch01_it09_setup.sql`. Money is stored as whole cents.

| customer_id | name | city |
| --- | --- | --- |
| 1 | Ana | Batac |
| 2 | Ben | Laoag |
| 3 | Cora | Batac |

`orders` (key `order_id`; `customer_id` references `customer`):

| order_id | customer_id | order_date | shipping_cents |
| --- | --- | --- | --- |
| 101 | 1 | 2026-01-05 | 5000 |
| 102 | 1 | 2026-01-09 | 5000 |
| 103 | 2 | 2026-01-10 | 3000 |

`order_item` (key `(order_id, line_no)`; `order_id` references `orders`; `product_id` references `product`):

| order_id | line_no | product_id | qty |
| --- | --- | --- | --- |
| 101 | 1 | 10 | 2 |
| 101 | 2 | 11 | 1 |
| 102 | 1 | 10 | 1 |
| 103 | 1 | 11 | 3 |
| 103 | 2 | 12 | 1 |

`product` (key `product_id`):

| product_id | name | price_cents |
| --- | --- | --- |
| 10 | Notebook | 2500 |
| 11 | Pen | 1000 |
| 12 | Folder | 500 |

> [!question] Entry Prediction  
> A teammate wants, in English: *"for each customer, how many orders they placed and how much shipping they paid in total."* They wrote this query, and it runs without any error:
>
> 
>
```sql
SELECT c.name,
       COUNT(*)              AS order_count,
       SUM(o.shipping_cents) AS shipping_cents
FROM customer AS c
JOIN orders AS o      ON o.customer_id = c.customer_id
JOIN order_item AS i  ON i.order_id = o.order_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```
>
> Using the tables above, predict every output row. Then say whether the output answers the English question.

> [!check]- Answer & Why  
> Output: Ana → `3 | 15000`, Ben → `2 | 6000`. Cora does not appear at all.
>
> The correct answer is Ana → `2 | 10000`, Ben → `1 | 3000`, Cora → `0 | 0`. Three things went wrong:
>
> 1. `COUNT(*)` counts joined rows, and a joined row here is an order *line*, not an order.
> 2. `SUM(o.shipping_cents)` adds each order's fee once per line of that order.
> 3. The inner joins discard Cora, who has no orders.
>
> No error was raised because the query is perfectly valid SQL. It just answers a different question than the one asked.

### Conceptual Why + Worked Example

#### Concept 1: result grain

The **grain** of a table or result is the sentence you can complete as *"one row means exactly one ___."* Naming the grain before writing any SQL gives you a target to check against.

| Table | Grain (one row = one ...) |
| --- | --- |
| `customer` | customer |
| `orders` | order |
| `order_item` | order line |
| `product` | product |

The wanted result has grain **one customer**. The bad query's rows after joining have grain **one order line**, because `order_item` is the finest table in the join. That mismatch is the root of all three bugs.

#### Concept 2: join fan-out

**Fan-out** happens when one row on one side of a join matches *k* rows on the other side. The row is repeated *k* times in the joined result, and so is every value in it. Here are the joined rows of the bad query before grouping:

| c.name | o.order_id | o.shipping_cents | i.line_no |
| --- | --- | --- | --- |
| Ana | 101 | 5000 | 1 |
| Ana | 101 | 5000 | 2 |
| Ana | 102 | 5000 | 1 |
| Ben | 103 | 3000 | 1 |
| Ben | 103 | 3000 | 2 |

Order 101's fee appears twice (fan-out factor 2), so `SUM` adds it twice. **Rule of thumb:** aggregating a column is safe only if the column lives in a table whose grain equals the grain of the joined rows. Otherwise its values are multiplied by the fan-out.

#### The translation: English → algebra → SQL

| English phrase | Operator | SQL piece |
| --- | --- | --- |
| "for each customer, including those with none" | preserve every customer, pad with NULL | `customer LEFT JOIN orders` |
| "how many orders" | count a non-NULL order key per group | `COUNT(o.order_id)` |
| "total shipping" | sum, with 0 when nothing was joined | `COALESCE(SUM(o.shipping_cents), 0)` |
| "for each customer" (grain) | one group per customer key | `GROUP BY c.customer_id, c.name` |

The operator tree below has no `order_item` in it. The question's grain is customer and order, so we join only the tables whose rows we must count or sum at that level.

```mermaid
flowchart BT
  C["customer AS c<br/>grain: customer"] --> J["LEFT JOIN<br/>ON o.customer_id = c.customer_id"]
  O["orders AS o<br/>grain: order"] --> J
  J --> G["GROUP BY c.customer_id, c.name<br/>COUNT(o.order_id), COALESCE(SUM(o.shipping_cents), 0)<br/>result grain: customer"]
  G --> S["ORDER BY c.customer_id"]
```

#### Worked example, steps 1 to 4

1. **Grain sentence:** one result row means one customer, with their order count and shipping total.
2. **Table grains:** customer = customer, orders = order. Each order has one customer, so the fan-out from `customer` to `orders` is "one customer, many orders". That is fine because every aggregated column (`order_id`, `shipping_cents`) lives in `orders`, whose grain is the grain of the joined rows.
3. **Tree:** as drawn above.
4. **SQL:**

```sql
SELECT c.customer_id,
       c.name,
       COUNT(o.order_id)                     AS order_count,
       COALESCE(SUM(o.shipping_cents), 0)    AS shipping_cents
FROM customer AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

`COUNT(o.order_id)` counts only non-NULL values, so Cora's NULL-padded row contributes 0.

#### Concept 3: the hand-computed test case

A **hand-computed test case** is a tiny input plus the exact expected output, worked out on paper *before* you run the query. A good one is small enough to compute in minutes, includes **edge rows** that could expose a wrong query, and has its expected output written down first so the real result cannot bias you.

Our data already has edge rows: Cora has no orders, order 101 has two lines, and orders 101 and 102 have equal fees.

5. **Hand-compute.** The left join produces these rows before grouping: `(1, Ana, 101, 5000)`, `(1, Ana, 102, 5000)`, `(2, Ben, 103, 3000)`, `(3, Cora, NULL, NULL)`. Grouping gives:

| customer_id | name | order_count | shipping_cents |
| --- | --- | --- | --- |
| 1 | Ana | 2 | 10000 |
| 2 | Ben | 1 | 3000 |
| 3 | Cora | 0 | 0 |

(`SUM` of only NULLs is NULL, and `COALESCE` turns it into 0.)

6. **Run and compare.** If the real output differs from the table, fix the *tree* (grain, join choice) and not the symptom.

#### Refuting the DISTINCT repair

A common reaction to inflated numbers is "add DISTINCT." Try it on the bad query from the Entry Prediction:

- `COUNT(DISTINCT o.order_id)` gives Ana 2, Ben 1, which is correct here.
- `SUM(DISTINCT o.shipping_cents)` gives Ana **5000** (wrong; true value 10000) and Ben 3000 (correct).

`DISTINCT` removes duplicate *values*, not duplicate *orders*. Orders 101 and 102 share a fee of 5000, so one collapses into the other. The repair also leaves Cora missing. It sometimes works only because of how the values happen to fall, so it patches the symptom while the grain mismatch stays.

### Faded Example

**Question:** *"For each customer, including those with no orders, the total item revenue in cents."* A line's revenue is `qty × price_cents`.

Steps 1 and 2 are done for you:

- **Grain:** one row per customer.
- **Table grains:** customer, order, order line, product. Each line has exactly one product.

Fill in the rest.

**Step 3.** Which join type should each of the three joins use?

**Step 4.** Complete the SQL:

```sql
SELECT c.customer_id, c.name,
       COALESCE(SUM(____ * ____), 0) AS revenue_cents
FROM customer AS c
____ JOIN orders AS o     ON o.customer_id = c.customer_id
____ JOIN order_item AS i ON i.order_id = o.order_id
____ JOIN product AS p    ON p.product_id = i.product_id
GROUP BY ____
ORDER BY c.customer_id;
```

**Step 5.** Compute the expected output by hand for all three customers.

**Step 6.** Does fan-out inflate any aggregated value? Explain why or why not.

> [!question] Faded Example: complete steps 3 to 6  
> Write your join types, the blanks, the expected rows, and your fan-out verdict before opening the answer.

> [!check]- Answer & Why  
> **Step 3:** all three joins are `LEFT`. If any later join were an inner join, Cora's NULL-padded row would be dropped, because `ON i.order_id = o.order_id` with a NULL `o.order_id` evaluates to UNKNOWN and fails.
>
> **Step 4:**
>
> 
>
```sql
SELECT c.customer_id, c.name,
       COALESCE(SUM(i.qty * p.price_cents), 0) AS revenue_cents
FROM customer AS c
LEFT JOIN orders AS o     ON o.customer_id = c.customer_id
LEFT JOIN order_item AS i ON i.order_id = o.order_id
LEFT JOIN product AS p    ON p.product_id = i.product_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```
>
> **Step 5:** line revenues are 101-1: 2×2500 = 5000; 101-2: 1×1000 = 1000; 102-1: 1×2500 = 2500; 103-1: 3×1000 = 3000; 103-2: 1×500 = 500.
>
| customer_id | name | revenue_cents |
| --- | --- | --- |
| 1 | Ana | 8500 |
| 2 | Ben | 3500 |
| 3 | Cora | 0 |
>
> **Step 6:** fan-out happens (customer → orders → lines), but it is harmless here. The joined rows have grain *order line*, and the aggregated expression `qty * price_cents` is computed per line. Each line contributes exactly once. The product price repeats across lines of the same product, which is correct because each line should use it. Fan-out only hurts when you aggregate a column from a coarser table, as `shipping_cents` was in the Entry Prediction.

### Boundary Conditions & Failure Modes

- **Sample data can expose a wrong query but cannot prove a right one.** Suppose order 102's fee were 4000. Then `SUM(DISTINCT o.shipping_cents)` on the bad join would give Ana 9000, which is correct, and your test would pass. In production, two orders with the same fee would silently break it. A passing test case only means "not caught by these rows," so design rows that try to break the query.
- **Grouping by a non-key.** `GROUP BY c.name` alone would merge two different customers who share a name. Our data has no such pair. Always group by the key (and add the descriptive columns beside it).
- **Two measures at different grains.** "Orders per customer *and* items per customer in one query" cannot be done safely with a single flat join, because one measure will be multiplied by the other's fan-out. The fix needs a tool introduced in the next unit. Until then, answer such questions with two separate queries.
- **Succeeding "by luck."** A fan-out factor of 1 hides the bug (see the Compilers row in the Exit Check).
- **A query that runs proves nothing.** Valid syntax and a plausible-looking table say nothing about whether the grain matches the question.

### Exit Check (Unassisted Problem & Transfer)

**Schema** (keys: `course_id`, `section_id`, `(section_id, student_id)`):

`course`

| course_id | title |
| --- | --- |
| 1 | Databases |
| 2 | Compilers |
| 3 | Robotics |

`section`

| section_id | course_id | capacity |
| --- | --- | --- |
| 11 | 1 | 30 |
| 12 | 1 | 20 |
| 21 | 2 | 25 |

`enrollment`

| section_id | student_id |
| --- | --- |
| 11 | 901 |
| 11 | 902 |
| 11 | 903 |
| 12 | 901 |
| 21 | 904 |

> [!question] Exit Problem (unassisted)  
> English: *"For each course, including courses with no sections, how many enrollments does it have?"* (An enrollment is one student in one section, so student 901 counts twice for Databases.)
>
> Write, without looking back: (a) the grain sentence, (b) the operator tree as a short list, (c) the SQL, and (d) the expected output computed by hand.

> [!check]- Answer & Why  
> **(a)** One row per course, with its enrollment count.
>
> **(b)** `course` LEFT JOIN `section` LEFT JOIN `enrollment`, then group by course key, then count the non-NULL enrollment keys, then order by `course_id`.
>
> **(c)**
>
> 
>
```sql
SELECT c.course_id, c.title, COUNT(e.student_id) AS enrolled
FROM course AS c
LEFT JOIN section AS s    ON s.course_id = c.course_id
LEFT JOIN enrollment AS e ON e.section_id = s.section_id
GROUP BY c.course_id, c.title
ORDER BY c.course_id;
```
>
> **(d)**
>
| course_id | title | enrolled |
| --- | --- | --- |
| 1 | Databases | 4 |
| 2 | Compilers | 1 |
| 3 | Robotics | 0 |
>
> Why it is correct: the joined rows have grain *enrollment* (or a NULL-padded row where none exists), and we count the enrollment key, so each enrollment is counted once. `COUNT(*)` would wrongly report 1 for Robotics, because its NULL-padded row still counts as a row. Counting a column from the many side fixes that.

> [!question] Transfer: a teammate's extension  
> The teammate adds `SUM(s.capacity) AS total_capacity` to the query above, wanting each course's total seat capacity. Predict the `total_capacity` value for each of the three courses, state the true values, and explain why one of the three looks right. Then describe how to get the correct capacity numbers with what you know so far.

> [!check]- Answer & Why  
> **Predicted:** Databases **110** (section 11 has 3 enrollments, so 3×30 = 90, plus section 12: 1×20 = 20), Compilers **25**, Robotics **NULL**.
>
> **True:** Databases **50**, Compilers **25**, Robotics **0**.
>
> Why: `capacity` lives in `section` (grain: section), but the joined rows have grain *enrollment*. Section 11's capacity is repeated once per enrollment (fan-out factor 3). Compilers looks right only because its single section has a single enrollment (factor 1), a coincidence that a test with only that row would never catch. Robotics gives NULL because no row was joined.
>
> **Repair with current tools:** run a separate query at section grain: `course LEFT JOIN section`, `SUM(s.capacity)` wrapped in `COALESCE(..., 0)`, grouped by the course key. This yields 50, 25 and 0. Delivering both measures in one result requires a technique from the next unit, so for now they are two queries.

### Retention Anchors

**Decision triggers**

- Question says "for each X": write the grain sentence *first*.
- A join touches a table you don't aggregate from: drop it.
- Question says "including those with none": preserve that side with `LEFT JOIN` all the way down.
- Numbers look "a bit high": suspect fan-out before suspecting data.

**Invariants**

- Before running, you can say what one result row means.
- Aggregated columns live in a table whose grain matches the joined rows.
- Expected output exists on paper before the query runs.

**Error traps**

| Trap | Why it fails |
| --- | --- |
| "It ran, so it's right" | Valid syntax says nothing about meaning |
| `DISTINCT` to fix duplicates | Dedupes values, not entities; works only by coincidence |
| Test data with unique, tidy values | Cannot expose fan-out or collisions |
| `COUNT(*)` after a left join | Counts NULL-padded rows as real matches |
| Inner join after a left join | Silently discards the preserved rows |

**Spiral links:** joins as product-then-filter (ch01.it04) explain why fan-out occurs, and grouping and aggregation (ch01.it07) explain why it corrupts totals.
