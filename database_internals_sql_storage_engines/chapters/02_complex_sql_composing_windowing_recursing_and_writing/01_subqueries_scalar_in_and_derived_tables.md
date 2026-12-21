## Subqueries: Scalar, IN and Derived Tables

### Advance Organizer

**Goal.** Answer questions that need one query's result *inside* another, such as "which books cost more than average?"

A **subquery** is a `SELECT` written in parentheses inside another statement. The subquery is the **inner query**, and the statement around it is the **outer query**.

**Refreshers**

- **NULL and three-valued logic (ch01.it03):** a comparison with NULL gives UNKNOWN, and `WHERE` keeps only rows whose predicate is TRUE.
- **English to algebra to SQL (ch01.it09):** decide what one result row means, then build the filters, joins and grouping that produce it.

**When this applies.** Use a subquery when the outer query depends on something you must compute or collect first.

**The data used throughout** (a small bookshop)

`book`

| book_id | title | price |
| --- | --- | --- |
| 1 | Atlas | 500 |
| 2 | Botany | 300 |
| 3 | Chess | 200 |
| 4 | Drawing | 600 |

`sale` (sale 104 is a gift card, so it has no book)

| sale_id | book_id | qty |
| --- | --- | --- |
| 101 | 1 | 2 |
| 102 | 3 | 1 |
| 103 | 1 | 1 |
| 104 | NULL | 5 |

To run the examples, paste this setup into `psql`. Treat it as given; you do not need to study it. The tables are temporary and disappear when you quit.

```sql
CREATE TEMP TABLE book (book_id, title, price) AS
VALUES (1,'Atlas',500), (2,'Botany',300), (3,'Chess',200), (4,'Drawing',600);

CREATE TEMP TABLE sale (sale_id, book_id, qty) AS
VALUES (101,1,2), (102,3,1), (103,1,1), (104,NULL,5);
```

> [!question] Entry Prediction  
> Write down your answers before opening the key.
>
> 1. Which titles does this return?
>
> 
>
```sql
SELECT title FROM book
WHERE book_id NOT IN (SELECT book_id FROM sale);
```
>
> 2. Two books cost more than 400. What does this do?
>
> 
>
```sql
SELECT title FROM book
WHERE price = (SELECT price FROM book WHERE price > 400);
```

> [!check]- Answer & Why
>
> 1. **No rows at all**, although Botany and Drawing never sold. The inner list contains a NULL, so the database cannot prove that any `book_id` is absent from it.
> 2. **An error:** `more than one row returned by a subquery used as an expression`. `=` needs one value on its right, and PostgreSQL will not pick one of the two for you.

### Conceptual Why + Worked Example

A query always produces a table. What matters is the **shape** the outer query can accept at the spot where you put it.

```mermaid
flowchart TD
    Q["What does the outer query need at this spot?"]
    Q --> V["One value"]
    Q --> L["One column of values"]
    Q --> T["Rows and columns to query"]
    V --> V2["Scalar subquery: compare with it"]
    L --> L2["IN subquery: test membership"]
    T --> T2["Derived table: put it in FROM"]
```

**The procedure**

1. Decide the shape needed: value, list or table.
2. Write the inner query on its own.
3. Work out its result, checking the number of rows, the number of columns and any NULLs.
4. Plug that result into the outer query.
5. Compare the output with a hand-computed answer.

"Inner first" works here because every inner query in this unit is self-contained: you can run it alone. It describes what the query *means*. PostgreSQL may choose a different execution method that gives the same result.

#### Shape 1: scalar subquery (one value)

A **scalar** is a single value. A **scalar subquery** must return one column and at most one row.

*Question: which books cost more than the average price?*

```sql
SELECT title, price
FROM book
WHERE price > (SELECT AVG(price) FROM book)   -- inner: one number
ORDER BY title;
```

| Step | Result | Why |
| --- | --- | --- |
| Inner | (500+300+200+600)/4 = 400 | An aggregate with no `GROUP BY` returns exactly one row |
| Plug in | `WHERE price > 400` | The value behaves like a typed constant |
| Output | Atlas 500, Drawing 600 | Only these prices exceed 400 |

You cannot write `WHERE price > AVG(price)`. `WHERE` tests rows one at a time, before any aggregation. The subquery computes the average in a separate step.

#### Shape 2: IN subquery (a list)

`x IN (subquery)` asks whether `x` equals **any** value in a one-column result. This is a **membership** test.

*Question: which titles have sold at least once?*

```sql
SELECT title
FROM book
WHERE book_id IN (SELECT book_id FROM sale)   -- inner: (1, 3, 1, NULL)
ORDER BY title;
```

| Book | Test | Truth value | Kept? |
| --- | --- | --- | --- |
| Atlas (1) | 1 is in the list | TRUE | yes |
| Botany (2) | no match, and one comparison is with NULL | UNKNOWN | no |
| Chess (3) | 3 is in the list | TRUE | yes |
| Drawing (4) | no match, and one comparison is with NULL | UNKNOWN | no |

Atlas appears **once**, even though it has two sales. `IN` only filters book rows, so the grain stays "one row per book". An inner join to `sale` would list Atlas twice (join fan-out).

#### Shape 3: derived table (a table)

A **derived table** is a subquery in `FROM`. The outer query reads it like any other table. Give it an **alias**, a temporary name (required in PostgreSQL 15 and older).

*Question: among books that sold, what is the average number of copies per book?*

This takes two aggregations: a sum per book, then an average of those sums. PostgreSQL rejects `AVG(SUM(qty))` because aggregate calls cannot be nested.

```sql
SELECT AVG(copies)
FROM (
    SELECT book_id, SUM(qty) AS copies   -- one row per sold book
    FROM sale
    WHERE book_id IS NOT NULL            -- the gift card is not a book
    GROUP BY book_id
) AS per_book;
```

Inner result, named `per_book`:

| book_id | copies |
| --- | --- |
| 1 | 3 |
| 3 | 1 |

The outer query computes (3 + 1) / 2 = **2** (PostgreSQL prints extra decimal places).

The grain changed from "one row per sale" to "one row per book". Averaging `qty` directly over the three book sales gives 4/3, which answers a different question: copies per *sale*.

### Faded Example

Fill in each blank before opening the key.

**A.** *List the books priced below the average price of books that have sold.*

```sql
SELECT title, price
FROM book
WHERE price ____ (
    SELECT ____
    FROM book
    WHERE book_id ____ (SELECT book_id FROM sale)
)
ORDER BY title;
```

Trace it from the innermost query outward: list = ____, middle value = ____, output rows = ____.

**B.** *Show each title with at least 2 copies sold, and its copy count.*

```sql
SELECT b.title, p.copies
FROM (
    SELECT book_id, SUM(qty) AS copies
    FROM sale
    ____ book_id
) AS ____
JOIN book AS b ON b.book_id = p.book_id
WHERE p.____ >= 2;
```

> [!question] Complete A and B  
> Also explain this: in B, the gift card group has 5 copies. Why is it missing from the output?

> [!check]- Answer & Why  
> **A.** The blanks are `<`, `AVG(price)` and `IN`.
>
> - The list is (1, 3, 1, NULL).
> - The books matching it are Atlas (500) and Chess (200), so the average is 350. Atlas counts once because `IN` does not duplicate rows.
> - The outer query returns Botany 300 and Chess 200.
>
> **B.** The blanks are `GROUP BY`, `p` and `copies`. The output is Atlas, 3.
>
> - The derived table holds (1, 3), (3, 1) and (NULL, 5). `GROUP BY` collects NULL keys into their own group.
> - `(NULL, 5)` would pass `copies >= 2`, but the inner join condition `b.book_id = NULL` is UNKNOWN, so the join drops it.
> - `WHERE` can use `copies` here because the inner query has already produced it as a column.

### Boundary Conditions & Failure Modes

#### Misconception 1: "NOT IN is always the safe opposite of IN"

`2 NOT IN (1, 3, 1, NULL)` expands to:

`2<>1 AND 2<>3 AND 2<>1 AND 2<>NULL`

This is `TRUE AND TRUE AND TRUE AND UNKNOWN`, which is **UNKNOWN**. For Atlas, `1<>1` is FALSE, so the whole test is FALSE. No row can reach TRUE.

The fix is to remove NULLs **inside** the subquery:

```sql
SELECT title FROM book
WHERE book_id NOT IN (
    SELECT book_id FROM sale WHERE book_id IS NOT NULL
)
ORDER BY title;          -- Botany, Drawing
```

#### Misconception 2: "A scalar subquery just takes the first row"

It never does. The number of rows decides what happens:

| Inner result | What happens |
| --- | --- |
| 1 row | Its value is used |
| 0 rows | The value is NULL, so a comparison is UNKNOWN and filters the row out, with **no error** |
| 2 or more rows | Runtime error, even if the values are equal |

The error depends on the data. A query can pass today's test and fail after one new row arrives.

#### Other limits

| Situation | Behaviour |
| --- | --- |
| Scalar subquery selects two columns | Error: it must return one column |
| `IN` subquery selects two columns for one left-hand value | Error: too many columns |
| `IN` over an **empty** result | FALSE |
| `NOT IN` over an **empty** result | TRUE |
| Left-hand value is NULL and the list is not empty | `IN` and `NOT IN` are both UNKNOWN |
| Derived table has `SUM(qty)` with no `AS` | PostgreSQL names it `sum`; choose a clear alias instead |

### Exit Check (Unassisted Problem & Transfer)

Use this new clinic data. Work by hand first, then run your queries if you wish.

```sql
CREATE TEMP TABLE doctor (doctor_id, name) AS
VALUES (1,'Reyes'), (2,'Santos'), (3,'Cruz');

CREATE TEMP TABLE appointment (appt_id, doctor_id, fee) AS
VALUES (11,1,400), (12,1,600), (13,2,500), (14,NULL,300);
```

Appointment 14 is a walk-in slot with no doctor assigned.

> [!question] Unassisted problem  
> Write one query for each, using a subquery.
>
> 1. Names of doctors with no appointments.
> 2. ID and fee of each appointment whose fee is above the average of all appointment fees.
> 3. The average total fees per doctor, counting only doctors who have appointments.

> [!check]- Answer & Why  
> **1. Result: Cruz**
>
> 
>
```sql
SELECT name FROM doctor
WHERE doctor_id NOT IN (
    SELECT doctor_id FROM appointment WHERE doctor_id IS NOT NULL
);
```
>
> Without the `IS NOT NULL` filter, the walk-in's NULL would make the result empty.
>
> **2. Result: (12, 600) and (13, 500)**
>
> 
>
```sql
SELECT appt_id, fee FROM appointment
WHERE fee > (SELECT AVG(fee) FROM appointment)
ORDER BY appt_id;
```
>
> The average is 1800/4 = 450. The walk-in counts because the question says *all* appointments.
>
> **3. Result: 750**
>
> 
>
```sql
SELECT AVG(total)
FROM (
    SELECT doctor_id, SUM(fee) AS total
    FROM appointment
    WHERE doctor_id IS NOT NULL
    GROUP BY doctor_id
) AS per_doctor;
```
>
> The totals are 1000 and 500. Leaving in the NULL group would add 300 as a third "doctor" and give 600.

> [!question] Transfer: the report that works today  
> A colleague's query currently returns `Reyes`:
>
> 
>
```sql
SELECT name FROM doctor
WHERE doctor_id = (SELECT doctor_id FROM appointment WHERE fee = 600);
```
>
> What happens (a) if a second 600 appointment appears, for Santos, and (b) if no appointment has a fee of 600? Is adding `LIMIT 1` a good fix? What would you write?

> [!check]- Answer & Why  
> **(a)** The inner query returns two rows, so the outer query raises an error.
>
> **(b)** The scalar value is NULL. Every `doctor_id = NULL` test is UNKNOWN, so the report is silently empty.
>
> **`LIMIT 1` is a bad fix.** It hides the error by dropping a valid doctor, and without `ORDER BY` you cannot rely on which row is chosen.
>
> The question really asks for membership in a list:
>
> 
>
```sql
SELECT name FROM doctor
WHERE doctor_id IN (SELECT doctor_id FROM appointment WHERE fee = 600);
```
>
> This returns every matching doctor once. An empty result now correctly means that no doctor has such an appointment.

### Retention Anchors

**Decision triggers**

| The question sounds like | Use |
| --- | --- |
| "more than the average / maximum / total" | Scalar subquery |
| "whose ID appears among..." | `IN` |
| "whose ID never appears among..." | `NOT IN`, with NULLs removed inside |
| "average of totals", "filter a computed result, then join it" | Derived table |

**Invariants**

- Scalar subquery: one column and at most one row.
- `IN` filters outer rows and never duplicates them.
- A derived table has its own grain. Say what one of its rows means before querying it.

**Error traps**

- Before writing `NOT IN`, ask: **can the inner column be NULL?**
- Before writing `= (SELECT ...)`, ask: **what guarantees at most one row?** An aggregate without `GROUP BY` does. A filter on a primary or candidate key equal to one value does too. "The data happens to have one" does not.
- When a result is unexpectedly empty, run the inner query alone and look for NULLs or zero rows.
