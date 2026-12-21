## Correlated Subqueries, EXISTS and For-Every Questions

### Advance Organizer

**Where you are.** Chapter 2 is about composing harder queries. This unit adds subqueries that ask a fresh question about each row.

**What you already have.**

- **Subqueries (ch02.it01):** a *subquery* is a `SELECT` written inside another query, used as a single value (scalar), as a list for `IN`, or as a table in `FROM`.
- **For-every questions (ch00.it03):** "there exists" is true if at least one item satisfies a predicate, while "for every" is true only if no item breaks it.

**The problem.** "Which students passed *at least one* required course?" is easy to write. "Which students passed *every* required course?" looks almost the same but needs a different query shape.

**Running data.** Run this in `psql` on your disposable database. `CREATE TEMP TABLE ... AS VALUES` builds a throwaway table from a list of rows, and the table vanishes when your session ends.

```sql
CREATE TEMP TABLE student (student_id, name) AS
VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Chi'), (4, 'Dee');

CREATE TEMP TABLE required (course_id) AS
VALUES ('DB'), ('OS');

CREATE TEMP TABLE passed (student_id, course_id) AS
VALUES (1, 'DB'), (1, 'OS'),
       (2, 'DB'), (2, 'ML'),
       (3, 'ML');
```

A row in `passed` means "this student passed this course". Dee has passed nothing. Assume `student_id` identifies one student and no value is `NULL`.

> [!question] Entry Prediction  
> Someone writes this to find students who passed **every** required course. Before running it, write down the names you expect it to return.
>
> 
>
```sql
SELECT s.name
FROM student s
WHERE s.student_id IN (
    SELECT p.student_id
    FROM passed p
    WHERE p.course_id IN (SELECT r.course_id FROM required r)
)
ORDER BY s.student_id;
```

> [!check]- Answer & Why  
> It returns **Ana and Ben**. Ben never passed OS.
>
> The inner query collects the ID from *any* passed row whose course is required. Ben's single row `(2, 'DB')` is enough to put ID 2 in the list. The query answers "passed at least one required course". Nothing in it checks that each required course is covered.

### Concrete-to-Abstract Model

#### 1. Correlation: the inner query reads the current outer row

Start with a smaller question: how many courses has each student passed?

```sql
SELECT s.name,
       (SELECT COUNT(*)
        FROM passed p
        WHERE p.student_id = s.student_id) AS n_passed
FROM student s
ORDER BY s.student_id;
```

The **outer query** is the one reading `student`. The **inner query** is the one in parentheses. The inner query mentions `s.student_id`, a column belonging to the outer row. A subquery that does this is **correlated**.

Read it like a loop:

```text
for each row s in student:
    put s's values into the inner query
    run the inner query
    use its answer for row s
```

| Current outer row `s` | Inner condition becomes | Inner answer |
| --- | --- | --- |
| (1, Ana) | `p.student_id = 1` | 2 |
| (2, Ben) | `p.student_id = 2` | 2 |
| (3, Chi) | `p.student_id = 3` | 1 |
| (4, Dee) | `p.student_id = 4` | 0 |

Dee stays in the result with 0, because the outer query never removed her row.

**How to recognize correlation:** copy the inner query and try to run it alone. A correlated one fails, because `s` is not defined there. Names are visible from the outside in: the inner query can use `s`, but the outer query cannot use `p`.

**Always prefix column names.** A bare `student_id` inside the subquery means the *inner* table's column when that table has one. You can lose the correlation without any error message.

#### 2. EXISTS and NOT EXISTS: only ask whether a row is there

`EXISTS (subquery)` is `TRUE` if the subquery returns at least one row and `FALSE` if it returns none. It is never `UNKNOWN`.

```sql
SELECT s.name
FROM student s
WHERE EXISTS (SELECT 1
              FROM passed p
              WHERE p.student_id = s.student_id)
ORDER BY s.student_id;
```

This returns Ana, Ben and Chi. The `1` is a placeholder, since `SELECT` needs something after it.

| Form | Name | Keeps an outer row when | Result here |
| --- | --- | --- | --- |
| `EXISTS` | **semi-join** | at least one match exists | Ana, Ben, Chi |
| `NOT EXISTS` | **anti-join** | no match exists | Dee |

"Semi" means half: the other table decides *which* outer rows survive, but adds no columns and no extra copies. An inner join would list Ana twice, once per passed course (join fan-out). `EXISTS` lists her once.

You met the anti-join idea with outer joins. This also returns Dee:

```sql
SELECT s.name
FROM student s
LEFT JOIN passed p ON p.student_id = s.student_id
WHERE p.student_id IS NULL;
```

The ON-versus-WHERE lesson carries over. Conditions that define *what counts as a match* go in `ON` for the outer join, and inside the subquery for `NOT EXISTS`.

> [!question] Quick trace  
> Add `AND p.course_id IN (SELECT r.course_id FROM required r)` inside the subquery of the `NOT EXISTS` version. Who is returned?

> [!check]- Answer & Why  
> **Chi and Dee.** A match now means "a passed row for this student *and* for a required course". Chi has a passed row, but only for ML, so she has no match. Dee has no rows at all. The query reads "students who passed no required course".

#### 3. "Every" is two negations

Turn the sentence around in two steps:

1. Ana passed **every** required course.
2. There is **no** required course that Ana has **not** passed.

The two sentences always have the same truth value. With $R$ as the set of required courses:

$$
\forall c \in R:\ \text{passed}(s,c) \quad\equiv\quad \neg\,\exists c \in R:\ \neg\,\text{passed}(s,c)
$$

Here $\forall$ reads "for every", $\exists$ reads "there exists", and $\neg$ reads "not". SQL has `EXISTS` but no `FOR EVERY` test over a subquery, so we write the second form. In words: **keep a student if you cannot find a missing requirement.**

```mermaid
flowchart TD
    A["Take the next student s"] --> B{"Another required course r to check?"}
    B -- "yes" --> C{"Is there a passed row for this s and this r?"}
    C -- "yes, r is not missing" --> B
    C -- "no, r is missing" --> D["Reject s"]
    B -- "no, nothing was missing" --> E["Keep s"]
    D --> A
    E --> A
```

**Invariant (the rule that always holds):** a student is rejected exactly when at least one required course has no matching passed row for that student.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build the query from the inside out

**Step 1. "Did student `s` pass course `r`?"** This needs both values to match on the *same* row.

```sql
SELECT 1
FROM passed p
WHERE p.student_id = s.student_id
  AND p.course_id  = r.course_id
```

*Why:* matching only the student would accept any course, and matching only the course would accept anyone's pass.

**Step 2. "Which required courses is `s` missing?"** Keep each requirement for which step 1 finds nothing. To test this step alone, put Ben's ID in place of `s.student_id`:

```sql
SELECT r.course_id
FROM required r
WHERE NOT EXISTS (
    SELECT 1
    FROM passed p
    WHERE p.student_id = 2
      AND p.course_id  = r.course_id
);
```

It returns `OS`. *Why start from `required`:* a missing course has no row in `passed`, so you can only discover it by walking the list of what *should* be there.

**Step 3. "Keep students whose missing list is empty."**

```sql
SELECT s.name
FROM student s
WHERE NOT EXISTS (              -- no required course ...
    SELECT 1
    FROM required r
    WHERE NOT EXISTS (          -- ... lacks a pass by this student
        SELECT 1
        FROM passed p
        WHERE p.student_id = s.student_id
          AND p.course_id  = r.course_id
    )
)
ORDER BY s.student_id;
```

The innermost query is correlated with two levels: `s` from the outermost query and `r` from the middle one.

**Step 4. Check by hand.**

| Student | DB passed? | OS passed? | Missing list | Kept? |
| --- | --- | --- | --- | --- |
| Ana | yes | yes | empty | **yes** |
| Ben | yes | no | OS | no |
| Chi | no | no | DB, OS | no |
| Dee | no | no | DB, OS | no |

The result is **Ana** only.

#### Faded example: you fill the joints

> [!question] Which warehouses stock every wanted item?
>
> - `warehouse(wh_id, city)`: (1, North), (2, South), (3, East)
> - `wanted(item)`: cable, mouse
> - `stock(wh_id, item)`: (1, cable), (1, mouse), (1, screen), (2, cable), (2, screen)
>
> Fill the four blanks, then predict the result.
>
> 
>
```sql
SELECT w.city
FROM warehouse w
WHERE ________ (
    SELECT 1
    FROM wanted x
    WHERE ________ (
        SELECT 1
        FROM stock k
        WHERE k.wh_id = ________
          AND k.item  = ________
    )
);
```

> [!check]- Answer & Why  
> The blanks are `NOT EXISTS`, `NOT EXISTS`, `w.wh_id`, `x.item`. The result is **North**.
>
> The middle query lists the wanted items this warehouse lacks. North lacks nothing. South lacks mouse, even though it holds two items. East lacks both. The outer `NOT EXISTS` keeps only the warehouse with an empty missing list.

#### Misconception repair 1: "IN (required courses) means the student has all of them"

`IN` tests **one value at a time** against a list: "is this course one of the required ones?" One row of `passed` holds one course, so one qualifying row can never show that two requirements were met.

Ben is the counterexample. He passed two courses, the same *number* as the requirements, and one of them is required. He still lacks OS. "For every" must start from the list of requirements and hunt for a gap.

#### Misconception repair 2: "The columns selected inside EXISTS change its answer"

`EXISTS` ignores the values and looks only at **whether a row came back**. Run this:

```sql
SELECT s.name,
  EXISTS (SELECT 1 FROM passed p
          WHERE p.student_id = s.student_id) AS sel_one,
  EXISTS (SELECT NULL FROM passed p
          WHERE p.student_id = s.student_id) AS sel_null,
  EXISTS (SELECT COUNT(*) FROM passed p
          WHERE p.student_id = s.student_id) AS sel_count
FROM student s
ORDER BY s.student_id;
```

`psql` shows `t` for true and `f` for false.

| name | sel_one | sel_null | sel_count |
| --- | --- | --- | --- |
| Ana | t | t | t |
| Ben | t | t | t |
| Chi | t | t | t |
| Dee | f | f | **t** |

`SELECT NULL` still produces a *row* when there is a match, so it behaves like `SELECT 1`. `COUNT(*)` differs for another reason: an aggregate without `GROUP BY` returns one row even when there is nothing to count. For Dee that row contains 0, and the row exists. The **number of rows** changed, which is the only thing `EXISTS` looks at.

#### Where the model needs care

**Meaning is not execution.** "Run the inner query once per outer row" defines *which answer is correct*. PostgreSQL may compute that answer another way, for example by processing `EXISTS` as a single semi-join over both tables. Do not conclude that a query is slow just because it is correlated. You will check actual execution when you study query plans.

**No requirements means everyone qualifies.** If `required` is empty, no student can be missing anything, so all four are returned, including Dee. This is the correct logical result for "for every" over an empty set. If your real question also demands that some requirement exists, add it explicitly:

```sql
AND EXISTS (SELECT 1 FROM required)
```

Place this in the outermost `WHERE`, after the closing parenthesis of the `NOT EXISTS`.

**NULLs change matches.** A `NULL` in `required.course_id` can never equal any passed course, so it counts as missing for everyone and nobody qualifies. Declaring the column as a primary key prevents this. Relatedly, `NOT IN` returns no rows at all if its list contains a `NULL` and no value matches outright. `NOT EXISTS` avoids that surprise because it only counts rows that actually match.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> The `required` table is empty. Trace what the double `NOT EXISTS` does for Dee, who has passed nothing, and say why she is returned.

> [!check]- Answer & Why  
> The middle query reads `required`, which has no rows, so it returns no rows. The innermost query is never needed. "No missing course was found" makes the outer `NOT EXISTS` true, so Dee is kept.
>
> Dee's empty record does not matter, because she is only rejected by finding a specific requirement she lacks. There is none to find.

> [!question] 2. Find the bug  
> This is meant to list students who have passed nothing. It returns no rows, not even Dee. Why, and what is the fix?
>
> 
>
```sql
SELECT s.name
FROM student s
WHERE NOT EXISTS (SELECT 1
                  FROM passed p
                  WHERE student_id = student_id);
```

> [!check]- Answer & Why  
> Both bare names refer to `p.student_id`, the inner table. The condition compares each passed row with itself, which is true for every row here. The subquery no longer depends on `s`. Since `passed` is not empty, `EXISTS` is true for every student and `NOT EXISTS` is false for all of them.
>
> Fix: `WHERE p.student_id = s.student_id`.

> [!question] 3. New problem, written from scratch  
> Tables:
>
> - `nurse(nurse_id, name)`: (10, Ira), (11, Jo), (12, Kim)
> - `training(training_id, mandatory)`: (fire, true), (hygiene, true), (art, false)
> - `completion(nurse_id, training_id, expired)`: (10, fire, false), (10, hygiene, false), (11, fire, false), (11, hygiene, true), (12, fire, false), (12, art, false)
>
> Write a query for the names of nurses who hold an unexpired completion of **every mandatory** training. Predict the result. Then say what breaks if the `mandatory` condition is moved into the innermost query.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT n.name
FROM nurse n
WHERE NOT EXISTS (
    SELECT 1
    FROM training t
    WHERE t.mandatory
      AND NOT EXISTS (
          SELECT 1
          FROM completion c
          WHERE c.nurse_id    = n.nurse_id
            AND c.training_id = t.training_id
            AND NOT c.expired
      )
);
```
>
> The result is **Ira**. Jo's hygiene completion has expired, and Kim never completed hygiene.
>
> Each condition has its own job. `t.mandatory` defines **what must be checked**, so it belongs in the middle query. `NOT c.expired` defines **what counts as done**, so it belongs in the innermost one.
>
> If `t.mandatory` moves inward, the middle query checks all trainings, including art. For art the innermost query can never find a match, because `t.mandatory` is false. Art therefore counts as missing for everyone, and the query returns no rows.

### Retention Anchors

**Core primitives**

- **Correlated subquery:** an inner query that reads a value from the current outer row.
- **`EXISTS` (semi-join):** keep the outer row if at least one match exists, without duplicating it.
- **`NOT EXISTS` (anti-join):** keep the outer row if no match exists.
- **Every:** there is no required item that lacks a match.

**Causal edges**

- Outer row changes → inner condition changes → inner answer can change.
- One required item lacks a match → the middle query returns a row → the outer `NOT EXISTS` rejects the candidate.
- Aggregate without `GROUP BY` inside `EXISTS` → always one row → always true.
- Unprefixed column name → may bind to the inner table → correlation silently lost.

**Boundary conditions**

- Per-row evaluation describes the result, not necessarily how the database computes it.
- An empty requirement set means every candidate qualifies.
- `NULL` never matches through `=`, so check whether your matching columns can contain it.

**One-line recipe:** *candidates → NOT EXISTS (requirement → NOT EXISTS (evidence for this candidate and this requirement)).*
