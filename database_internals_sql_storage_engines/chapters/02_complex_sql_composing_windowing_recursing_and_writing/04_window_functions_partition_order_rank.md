## Window Functions: Partition, Order, Rank

### Advance Organizer

**Goal.** Put a group-level value (an average, a place) beside each row while keeping every row, then write "top two scores per course" from a blank file.

**What you already have**

- **Logical query order:** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT` describes what each clause can see.
- **Common table expression (CTE):** `WITH name AS (query)` names a query's result so a later step can read it.

**When to use this.** Your question sounds like "each row, *next to* something about its group" or "the best few rows *within each* group".

**The data.** Run this in `psql` on your disposable database. `VALUES` writes rows out literally, and `TEMP` makes PostgreSQL delete the table when you quit `psql`.

```sql
CREATE TEMP TABLE scores (student, course, score) AS
VALUES ('Ana','db',92), ('Ben','db',92), ('Cal','db',85), ('Dee','db',78),
       ('Eli','os',88), ('Fay','os',81), ('Gus','os',81), ('Hal','os',70);
```

One row means one student's score in one course. Two rows with the same score in the same course are a **tie**.

> [!question] Entry Prediction  
> You want the top two scores in *each* course. What does each attempt return?
>
> 
>
```sql
-- A
SELECT student, course, score FROM scores ORDER BY score DESC LIMIT 2;
-- B
SELECT course, MAX(score) FROM scores GROUP BY course;
```

> [!check]- Answer & Why  
> **A** returns Ana and Ben, both from `db`. `LIMIT` cuts the whole result, not each course, so `os` disappears.
>
> **B** returns two rows: `db 92` and `os 88`. Grouping collapses each course into one row, so there is no second score and no individual student to show.
>
> You need a tool that works course by course **without** collapsing the rows.

### Conceptual Why + Worked Example

#### Step 1: Add a group value and keep every row

A **window function** computes a value for each row by looking at a set of related rows. The word `OVER` marks it. `PARTITION BY course` says which rows are related: those with the same course. Each such set is called a **partition**.

```sql
SELECT student, course, score,
       ROUND(AVG(score) OVER (PARTITION BY course), 2) AS course_avg
       -- AVG(...) OVER: average over this row's partition
       -- ROUND(..., 2): keep two decimals
FROM scores
ORDER BY course, score DESC, student;
```

| student | course | score | course_avg |
| --- | --- | --- | --- |
| Ana | db | 92 | 86.75 |
| Ben | db | 92 | 86.75 |
| Cal | db | 85 | 86.75 |
| Dee | db | 78 | 86.75 |
| Eli | os | 88 | 80.00 |
| Fay | os | 81 | 80.00 |
| Gus | os | 81 | 80.00 |
| Hal | os | 70 | 80.00 |

**Misconception to drop: "a window function collapses rows like `GROUP BY`."** Eight rows went in and eight came out.

```mermaid
flowchart LR
    I["8 input rows"] --> G["GROUP BY course"]
    G --> G2["2 output rows: one per course"]
    I --> W["OVER (PARTITION BY course)"]
    W --> W2["8 output rows: each gains its course's value"]
```

You could get the same table with last chapter's tools: `GROUP BY course` in a CTE, then join the averages back to `scores`. The two agree as long as no `course` is `NULL`. The window version does it in one step.

> [!question] Quick check  
> What value does `COUNT(*) OVER ()`, with empty parentheses, put on each row?

> [!check]- Answer & Why  
> **8 on every row.** With no `PARTITION BY`, all rows that reach the window function form one partition. The rows still do not collapse.

#### Step 2: Order the rows inside each partition

An `ORDER BY` **inside** `OVER` sets the order used for numbering, separately in each partition. The `ORDER BY` at the end of the query only sets the order of the displayed result.

Three functions turn that order into numbers:

```sql
SELECT course, student, score,
       -- student is a tie-breaker: it decides who comes first among equal scores
       ROW_NUMBER() OVER (PARTITION BY course ORDER BY score DESC, student) AS rn,
       -- no tie-breaker here: equal scores must stay tied
       RANK()       OVER (PARTITION BY course ORDER BY score DESC) AS rnk,
       DENSE_RANK() OVER (PARTITION BY course ORDER BY score DESC) AS drnk
FROM scores
ORDER BY course, rn;
```

| course | student | score | rn | rnk | drnk |
| --- | --- | --- | --- | --- | --- |
| db | Ana | 92 | 1 | 1 | 1 |
| db | Ben | 92 | 2 | 1 | 1 |
| db | Cal | 85 | 3 | 3 | 2 |
| db | Dee | 78 | 4 | 4 | 3 |
| os | Eli | 88 | 1 | 1 | 1 |
| os | Fay | 81 | 2 | 2 | 2 |
| os | Gus | 81 | 3 | 2 | 2 |
| os | Hal | 70 | 4 | 4 | 3 |

Each column follows one counting rule, applied within the partition:

| Function | Rule | Cal's row |
| --- | --- | --- |
| `ROW_NUMBER` | position in the sorted list | third row → 3 |
| `RANK` | 1 + number of **rows** ahead | Ana and Ben are ahead → 3 |
| `DENSE_RANK` | 1 + number of **different scores** ahead | only 92 is ahead → 2 |

Here "ahead" means a higher score.

**Misconception to drop: "`ROW_NUMBER` and `RANK` agree when values tie."** Ties are exactly where they differ: Ben has `rn = 2` but `rnk = 1`. All three functions agree when a partition has no ties.

#### Step 3: Filter on the place, one level up

Now find each course's top scorer or scorers. The obvious attempt fails:

```sql
SELECT student, course,
       RANK() OVER (PARTITION BY course ORDER BY score DESC) AS place
FROM scores
WHERE place = 1;
-- ERROR:  column "place" does not exist
```

`WHERE` runs before window functions are computed, so at that moment there is no `place`. Writing `RANK() OVER (...)` directly in `WHERE` fails too, with `window functions are not allowed in WHERE`.

The fix is two query levels: compute the place in a CTE, then filter the CTE's result.

```mermaid
flowchart TD
    subgraph inner["Inner level: the CTE named placed"]
        A["FROM scores"] --> B["WHERE, GROUP BY, HAVING (if present)"]
        B --> C["Window function adds the place column"]
    end
    subgraph outer["Outer level: the main query"]
        D["FROM placed"] --> E["WHERE place = 1"]
        E --> F["ORDER BY"]
    end
    C --> D
```

```sql
WITH placed AS (
  SELECT student, course, score,
         RANK() OVER (PARTITION BY course   -- restart in each course
                      ORDER BY score DESC)  -- highest score is place 1
           AS place
  FROM scores
)
SELECT course, student, score
FROM placed
WHERE place = 1                             -- place is now an ordinary column
ORDER BY course, student;
```

| course | student | score |
| --- | --- | --- |
| db | Ana | 92 |
| db | Ben | 92 |
| os | Eli | 88 |

One row now means "a student who holds the top score in a course", so `db` correctly has two rows.

> [!question] Quick check  
> Replace `RANK()` with `ROW_NUMBER()` and leave everything else unchanged. What changes?

> [!check]- Answer & Why  
> You get two rows: Eli, plus **either Ana or Ben**. `ROW_NUMBER` must give the tied rows different numbers, and with no tie-breaker nothing determines which one gets 1. One top scorer silently vanishes.

### Faded Example

**Rule:** award places 1 and 2 in each course, sports style. If two students tie for first, there is no second place.

Fill the five blanks, then predict the output rows before running the query.

> [!question] Complete the query
>
> 
>
```sql
WITH placed AS (
  SELECT student, course, score,
         __(1)__ OVER (__(2)__ course
                       __(3)__) AS place
  FROM scores
)
SELECT course, student, score, place
FROM __(4)__
WHERE __(5)__
ORDER BY course, place, student;
```

> [!check]- Answer & Why
>
> 1. `RANK()`: it skips place 2 after a tie for first, as the rule requires.
> 2. `PARTITION BY`: places restart in each course.
> 3. `ORDER BY score DESC`: the highest score comes first. No tie-breaker, so ties survive.
> 4. `placed`: the filter has to read the level where `place` already exists.
> 5. `place <= 2`
>
| course | student | score | place |
| --- | --- | --- | --- |
| db | Ana | 92 | 1 |
| db | Ben | 92 | 1 |
| os | Eli | 88 | 1 |
| os | Fay | 81 | 2 |
| os | Gus | 81 | 2 |
>
> Cal is excluded because two rows are ahead, which makes Cal third.

> [!question] Break it on purpose  
> Change blank 3 to `ORDER BY score DESC, student`. Which rows remain?

> [!check]- Answer & Why  
> Ana, Ben, Eli and Fay. **Gus disappears.** The tie is now judged on score *and* name, and no two rows match on both, so `RANK` behaves like `ROW_NUMBER`. Add a tie-breaker only when you want ties broken.

### Boundary Conditions & Failure Modes

**The same level cannot filter on a window result.** In PostgreSQL, window functions may appear in the `SELECT` list and the final `ORDER BY`, but not in `WHERE`, `GROUP BY` or `HAVING`. Use a CTE or a derived table.

**`WHERE` changes what the window sees.** It removes rows first. Adding `WHERE student <> 'Dee'` to Step 1 changes the `db` average from 86.75 to 89.67. To average everyone but *display* only some students, compute in the inner level and filter in the outer one.

**`NULL` scores sort first under `DESC`.** By default, PostgreSQL would give an ungraded `NULL` score place 1. If ungraded rows should not compete, add `WHERE score IS NOT NULL` in the inner level.

**Ties make `ROW_NUMBER` unpredictable.** If the choice among tied rows matters, list enough columns in the window `ORDER BY` to separate every row.

**`NULL` in the partition column still forms a partition.** All rows with a `NULL` course are placed together.

**Keep window `ORDER BY` out of averages and counts for now.** It changes which rows they read: adding `ORDER BY score DESC` to Step 1's `OVER` would show 92.00 on Ana's row instead of 86.75. The next unit explains why.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Create this new table:

```sql
CREATE TEMP TABLE results (student, course, score) AS
VALUES ('Ivy','math',95), ('Jon','math',90), ('Kim','math',90), ('Lou','math',84),
       ('Mia','bio',77),  ('Ned','bio',77),  ('Oto','bio',77),  ('Pia','bio',60),
       ('Quin','art',89), ('Ria','art',NULL), ('Sol','art',72);
```

> [!question] Problem: top two scores per course  
> For each course, return every student who holds one of the **two highest different scores**. A `NULL` score means "not graded" and must not compete.
>
> Show `course`, `student`, `score` and `behind_best` (points below that course's best score). Sort by course, then score from high to low, then student.
>
> Work out the expected rows by hand first, then write the query from a blank file.

> [!check]- Answer & Why
>
> 
>
```sql
WITH ranked AS (
  SELECT course, student, score,
         MAX(score) OVER (PARTITION BY course) - score AS behind_best,
         DENSE_RANK() OVER (PARTITION BY course ORDER BY score DESC) AS place
  FROM results
  WHERE score IS NOT NULL
)
SELECT course, student, score, behind_best
FROM ranked
WHERE place <= 2
ORDER BY course, score DESC, student;
```
>
| course | student | score | behind_best |
| --- | --- | --- | --- |
| art | Quin | 89 | 0 |
| art | Sol | 72 | 17 |
| bio | Mia | 77 | 0 |
| bio | Ned | 77 | 0 |
| bio | Oto | 77 | 0 |
| bio | Pia | 60 | 17 |
| math | Ivy | 95 | 0 |
| math | Jon | 90 | 5 |
| math | Kim | 90 | 5 |
>
> **Why `DENSE_RANK`:** the request counts different *scores*. `RANK` would drop Pia, who has three rows ahead and so ranks fourth. `ROW_NUMBER` would keep only two rows per course.
>
> **Why filter `NULL` inside:** otherwise Ria takes place 1 in `art` and pushes Sol out of the top two.
>
> **Why two levels:** `place` does not exist yet when the inner `WHERE` runs.

> [!question] Transfer: rank the courses themselves  
> Return **one row per course** from `results`, with its average score and its place (highest average is 1). Before writing it, decide which rows the window function will see.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT course,
       ROUND(AVG(score), 2) AS average,
       RANK() OVER (ORDER BY AVG(score) DESC) AS place
FROM results
GROUP BY course
ORDER BY place, course;
```
>
| course | average | place |
| --- | --- | --- |
| math | 89.75 | 1 |
| art | 80.50 | 2 |
| bio | 72.75 | 3 |
>
> Window functions run **after** grouping, so this one sees three group rows, not eleven student rows. `GROUP BY` does the collapsing and `RANK` only numbers what is left. No `PARTITION BY` is needed because all courses compete together. `AVG` ignores Ria's `NULL`.

### Retention Anchors

**Decision triggers**

| The request says | Reach for |
| --- | --- |
| "each row beside its group's total or average" | aggregate with `OVER (PARTITION BY ...)` |
| "exactly N rows per group" (or fewer, if the group is small) | `ROW_NUMBER` with a tie-breaker |
| "top N places, ties share a place and later places are skipped" | `RANK` |
| "top N different values" | `DENSE_RANK` |
| "one row per group" | `GROUP BY` |

**Invariants**

- A window function adds a column and never changes the number of rows at its level.
- `PARTITION BY` chooses who is compared, and window `ORDER BY` chooses who is ahead.
- On the same partition and score order, `DENSE_RANK ≤ RANK ≤ ROW_NUMBER`.

**Error traps**

- Filtering a place in the same level's `WHERE`: move the filter one level out.
- Using `LIMIT` for a per-group top list: it cuts the whole result.
- Adding a tie-breaker to `RANK` or `DENSE_RANK`: it can destroy the ties you meant to keep.
- Forgetting `NULL` under `DESC`: ungraded rows come first.
- Ranking the output of a join without checking its grain: rows duplicated by fan-out get ranked too.
