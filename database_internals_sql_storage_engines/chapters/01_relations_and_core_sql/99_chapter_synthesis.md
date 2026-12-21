## Chapter 1 Synthesis: Relations and Core SQL

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    K["Keys and constraints: rules that refuse bad rows"]
    B["Relation is a set, SQL result is a bag"]
    SP["Selection and projection: WHERE picks rows, SELECT list picks columns"]
    N["NULL and three-valued logic: only TRUE passes a filter"]
    J["Join: product, then filter"]
    O["Outer join: preserved rows, padded with NULL"]
    S["Set operations: whole-row sameness"]
    G["GROUP BY and aggregates: one row per group"]
    L["Logical order: FROM, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT"]
    E["English to grain to SQL"]

    K -->|"no key lets duplicates in"| B
    B -->|"DISTINCT turns bag into set"| SP
    SP -->|"UNKNOWN is dropped like FALSE"| N
    N -->|"= with NULL is UNKNOWN, pair dropped"| J
    K -->|"key on one side caps matches at one"| J
    J -->|"keep unmatched rows"| O
    N -->|"padding NULL looks like stored NULL"| O
    B -->|"compare entire rows"| S
    N -->|"set operations treat NULLs as equal"| S
    J -->|"repeated matches multiply rows"| G
    O -->|"COUNT of column skips padding"| G
    L -->|"ON vs WHERE position"| O
    L -->|"WHERE before groups, HAVING after"| G
    L -->|"aliases exist only after SELECT"| SP
    G --> E
    S --> E
    O --> E
    L --> E
```

### Side-by-Side Discrimination Table

| Pair | Use the first when… | Use the second when… | Failure mode of mixing them up |
| --- | --- | --- | --- |
| **Key** vs **"unique today"** | A real-world rule says no two rows may agree on these columns | You only see no repeats in the current data | Duplicates enter later, and the table behaves as a bag |
| **σ / `WHERE`** vs **π / `SELECT` list** | You are choosing rows | You are choosing columns | Filtering on a column after projecting it away |
| **`WHERE`** vs **`HAVING`** | The condition is about one row | The condition is about a count, total or other summary | An aggregate in `WHERE` is an error; a row test in `HAVING` is confusing and misplaced |
| **`= NULL` / `<>`** vs **`IS NULL`** | (never for NULL) | You want to test for missing values | `NULL = NULL` is UNKNOWN, so the rows vanish |
| **Inner join** vs **`LEFT JOIN`** | Only pairs that match matter | Every row of the left table must appear | Rows with no partner silently disappear |
| **Condition in `ON`** vs **in `WHERE`** (outer join) | It defines which partners count | It defines which result rows stay | A `WHERE` test on the right table removes padded rows and turns the outer join into an inner join |
| **`COUNT(*)`** vs **`COUNT(col)`** | You want the number of rows | You want the number of non-NULL values | After a left join, `COUNT(*)` counts padded rows as matches |
| **`UNION`** vs **`UNION ALL`** | Duplicate rows should collapse | Every copy matters | Totals and counts are silently too low |
| **`INTERSECT` / `EXCEPT`** vs **`AND` / `<>`** | The question says "both" or "has X but not Y" across two row sets | The condition is about a single row | `dept='CS' AND dept='MATH'` can never be true; `<>` finds other rows, not missing ones |
| **`DISTINCT`** vs **a key** | You want to collapse identical output rows | You need to tell entities apart | Two different people with the same name merge into one |

### Interleaved Practice Set

> [!question] Problem 1: The vanishing member  
> A library has `members(member_id PK, name)` and `loans(loan_id PK, member_id FK, book, returned_on)`, where `returned_on` is NULL while the book is still out.
>
> `members`: (1, Ann), (2, Bo), (3, Cy)  
> `loans`: (101, 1, Dune, 2026-01-10), (102, 1, Emma, NULL), (103, 2, Dune, 2026-02-01)
>
> The report must list **every** member with the number of books they still have out. A student writes:
>
> 
>
```sql
SELECT m.name, COUNT(l.loan_id) AS out_now
FROM members m
LEFT JOIN loans l ON l.member_id = m.member_id
WHERE l.returned_on IS NULL
GROUP BY m.name;
```
>
> (a) What does it return? (b) Why is Bo missing? (c) Rewrite it correctly and give the correct output.

> [!check]- Answer & Why  
> **(a)** Before `WHERE`, the joined rows are Ann–102, Ann–101, Bo–103 and Cy padded with NULLs. `WHERE l.returned_on IS NULL` keeps Ann–102 (a stored NULL) and Cy's padded row (a padding NULL). Result: **(Ann, 1), (Cy, 0)**.
>
> **(b)** Bo's only row is a real match with a non-NULL `returned_on`. `WHERE` removes it, and since Bo has no padded row, Bo disappears. Cy survives only by accident, because padding NULL looks like "not returned".
>
> **(c)**
>
> 
>
```sql
SELECT m.name, COUNT(l.loan_id) AS out_now
FROM members m
LEFT JOIN loans l
  ON l.member_id = m.member_id AND l.returned_on IS NULL
GROUP BY m.name;
```
>
> The condition defines which partners count, so it belongs in `ON`. Output: **(Ann, 1), (Bo, 0), (Cy, 0)**. `COUNT(l.loan_id)` skips padded rows. `COUNT(*)` would give Bo and Cy a wrong 1.

> [!question] Problem 2: Cities in common  
> `customers.city` holds the values Manila, NULL, Batac, Manila (4 rows). `suppliers.city` holds Batac, NULL, Cebu (3 rows). Let A be `SELECT city FROM customers` and B be `SELECT city FROM suppliers`.
>
> (a) Give the rows (or row count) of `A UNION B`, `A UNION ALL B`, `A INTERSECT B` and `A EXCEPT B`.  
> (b) What does `SELECT DISTINCT c.city FROM customers c JOIN suppliers s ON c.city = s.city` return? Why does it differ from `A INTERSECT B`?

> [!check]- Answer & Why  
> **(a)**
>
> - `UNION`: Manila, Batac, NULL, Cebu, so **4 rows**. Set operations treat NULLs as duplicates of each other.
> - `UNION ALL`: **7 rows** (4 + 3), nothing removed.
> - `INTERSECT`: Batac and NULL, so **2 rows**.
> - `EXCEPT`: Manila only, so **1 row**. Batac and NULL both appear in B and are removed, and both Manila copies collapse into one.
>
> **(b)** It returns just **Batac**. The join predicate is an `=` test, and `NULL = NULL` is UNKNOWN, so the NULL–NULL pair is dropped. Set operations compare whole rows with NULLs counted as equal. Joins and set operations therefore disagree about NULL.

> [!question] Problem 3: Totals that look "a bit high"  
> `orders(order_id PK)`, `order_items(item_id PK, order_id FK, qty)`, `payments(payment_id PK, order_id FK, amount)`.
>
> Data: order 1 has 2 items and 1 payment of 100. Order 2 has 1 item and 1 payment of 50.
>
> 
>
```sql
SELECT o.order_id, SUM(p.amount) AS paid
FROM orders o
JOIN order_items i ON i.order_id = o.order_id
JOIN payments p    ON p.order_id = o.order_id
GROUP BY o.order_id
HAVING SUM(p.amount) > 120;
```
>
> (a) What does this return? (b) What *should* "orders paid more than 120" return? (c) Name the cause and the fix.

> [!check]- Answer & Why  
> **(a)** Order 1 produces 2 items × 1 payment = 2 joined rows, each carrying the 100, so `SUM` = 200. Order 2 gives 50. `HAVING` keeps groups whose total exceeds 120, so the result is **order 1 with 200**.
>
> **(b)** Order 1's true total is 100, and order 2's is 50. Neither exceeds 120, so the correct result is **empty**.
>
> **(c)** Fan-out: a join multiplies rows when matching values repeat, and the aggregate then sums the repeated amounts. The query aggregates payments but joins `order_items`, a table it never uses. State the grain first: one row per payment, grouped by order. Dropping the `order_items` join fixes it. `DISTINCT` would not fix it reliably, because it removes repeated values, not repeated entities.

> [!question] Problem 4: One query, three surprises  
> `scores(student_id PK, name, score)` with rows (1, Ana, 90), (2, Ben, NULL), (3, Cai, 50), (4, Dee, 90), (5, Eli, 70).
>
> 
>
```sql
SELECT name, score AS pts
FROM scores
WHERE NOT (score = 50)
ORDER BY pts DESC
LIMIT 1;
```
>
> (a) Which rows survive `WHERE`, and why do Ben and Cai each disappear? (b) Is `pts` legal in `ORDER BY`? In `WHERE`? (c) Is the result guaranteed? (d) How would you make Ben pass the filter?

> [!check]- Answer & Why  
> **(a)** Ana, Dee and Eli survive. Cai gives `NOT (50 = 50)`, which is FALSE. Ben gives `NOT (NULL = 50)`, which is `NOT UNKNOWN`, still UNKNOWN. `WHERE` keeps only TRUE, so FALSE and UNKNOWN rows both disappear.
>
> **(b)** Legal in `ORDER BY`: `SELECT` creates the alias before sorting. Not legal in `WHERE` in PostgreSQL, because `WHERE` runs before `SELECT`.
>
> **(c)** No. After sorting descending, Ana and Dee tie at 90, so `LIMIT 1` may return either. Add a unique tiebreaker: `ORDER BY pts DESC, student_id`, which gives Ana.
>
> **(d)** `WHERE score <> 50 OR score IS NULL`. In PostgreSQL, NULL sorts as larger than any value, so with `DESC` Ben would then come first unless you add `NULLS LAST`.

### Novel Transfer Challenge

> [!question] The course sign-up report  
> A school has `students(student_id PK, name)`, `courses(course_id PK, dept)` and `enrollments(student_id, course_id)`.
>
> `students`: (1, Ira), (2, Jo), (3, Kai), (4, Lee)  
> `courses`: (C1, CS), (C2, CS), (M1, MATH)  
> `enrollments`: (1, C1), (1, C2), (1, M1), (2, M1), (3, C1)
>
> (a) What key should `enrollments` declare, and what foreign keys? Apply the "two legal rows" test.  
> (b) Write a query listing **every student** with the number of CS courses they take (including 0), and give the expected output.  
> (c) Write a query for students enrolled in **both** a CS and a MATH course, and give the expected output.  
> (d) A teammate proposes `WHERE c.dept = 'CS' AND c.dept = 'MATH'` for (c). Why can it never work?

> [!check]- Answer & Why  
> **(a)** Primary key **(student_id, course_id)**: no two legal rows should agree on both columns, since signing up twice for the same course is a mistake. `student_id` is a foreign key to `students`, and `course_id` is a foreign key to `courses`. Each requires at least one match, and the referenced key allows at most one, so each enrollment points to exactly one student and one course. Without the key, the table would behave as a bag and a student could appear twice.
>
> **(b)**
>
> 
>
```sql
SELECT s.student_id, s.name, COUNT(c.course_id) AS cs_courses
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id
LEFT JOIN courses c
  ON c.course_id = e.course_id AND c.dept = 'CS'
GROUP BY s.student_id, s.name;
```
>
> Grain: one row per student. Both joins are `LEFT JOIN`, so Jo (MATH only) and Lee (no enrollments) are preserved. The `dept` test sits in `ON` because it decides which partners count. `COUNT(c.course_id)` ignores padded rows. Output: **Ira 2, Jo 0, Kai 1, Lee 0**. An inner join to `courses`, or `WHERE c.dept = 'CS'`, would drop Jo and Lee. `COUNT(*)` would wrongly give Jo and Lee a 1.
>
> **(c)**
>
> 
>
```sql
SELECT e.student_id
FROM enrollments e JOIN courses c ON c.course_id = e.course_id
WHERE c.dept = 'CS'
INTERSECT
SELECT e.student_id
FROM enrollments e JOIN courses c ON c.course_id = e.course_id
WHERE c.dept = 'MATH';
```
>
> The CS students are {1, 3} and the MATH students are {1, 2}, so the result is **student_id 1 (Ira)**. Intersecting on `student_id` rather than `name` avoids merging two different students who share a name.
>
> **(d)** `WHERE` tests each row alone, and one row of the joined data carries one `dept`, which cannot equal both values, so the predicate is FALSE for every row. "Both" means a student appears in two different row sets, so it needs `INTERSECT` of two results.
