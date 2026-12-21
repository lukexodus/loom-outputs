## Outer Joins and the ON versus WHERE Trap

### Advance Organizer

**Goal.** You will write a query that keeps students who have no enrolments, and predict what changes when a condition moves from `ON` to `WHERE`.

**Refreshers.**

- **NULL and three-valued logic:** `NULL` marks a missing value, comparing with it using `=` or `<>` gives `UNKNOWN`, and `WHERE` keeps a row only when its condition is `TRUE`.
- **Joins:** an inner join can be pictured as forming every pair of rows from two tables, then keeping the pairs whose join condition is `TRUE`.

**When this applies.** Use an outer join when rows from one table must appear **even if they have no partner** in the other, as in "every student, with their courses if any".

**Setup.** Save this as `setup.sql`. It deletes and recreates two tables, so use a disposable database.

```sql
DROP TABLE IF EXISTS enrolments, students;

CREATE TABLE students (
  student_id int PRIMARY KEY,
  name       text NOT NULL
);
CREATE TABLE enrolments (
  student_id int REFERENCES students,
  course     text,
  grade      int,               -- NULL means "not graded yet"
  PRIMARY KEY (student_id, course)
);

INSERT INTO students VALUES (1,'Ana'), (2,'Ben'), (3,'Cai'), (4,'Dee');
INSERT INTO enrolments VALUES
  (1,'DB',90), (1,'OS',70), (2,'DB',NULL), (3,'OS',85);
```

Start `psql` on that database, then type `\i setup.sql` to run the file. Next, type `\pset null '(null)'` so that missing values are printed visibly.

> [!question] Entry Prediction  
> `LEFT JOIN` keeps students even when they have no match. These two queries differ by one word. How many rows does each return?
>
> 
>
```sql
-- Query A
SELECT s.name, e.course
FROM students AS s
LEFT JOIN enrolments AS e
  ON e.student_id = s.student_id AND e.course = 'DB';

-- Query B
SELECT s.name, e.course
FROM students AS s
LEFT JOIN enrolments AS e
  ON e.student_id = s.student_id WHERE e.course = 'DB';
```

> [!check]- Answer & Why  
> **A returns 4 rows** (Ana, Ben, Cai, Dee). **B returns 2 rows** (Ana, Ben).
>
> In A, the course test only decides which enrolments count as matches. In B, it runs after the join and removes finished rows, including those for students with no match. Steps 3 and 4 below trace both.

### Conceptual Why + Worked Example

#### Step 1: See what an inner join loses

```sql
SELECT s.name, e.course, e.grade
FROM students AS s
JOIN enrolments AS e ON e.student_id = s.student_id
ORDER BY s.name, e.course;
```

| name | course | grade |
| --- | --- | --- |
| Ana | DB | 90 |
| Ana | OS | 70 |
| Ben | DB | (null) |
| Cai | OS | 85 |

Dee is absent. No pair containing Dee passes the `ON` test, so nothing carries her name into the result.

#### Step 2: Preserve the left table

Change `JOIN` to `LEFT JOIN` (the long spelling is `LEFT OUTER JOIN`):

```sql
SELECT s.name, e.course, e.grade
FROM students AS s
LEFT JOIN enrolments AS e ON e.student_id = s.student_id
ORDER BY s.name, e.course;
```

| name | course | grade |
| --- | --- | --- |
| Ana | DB | 90 |
| Ana | OS | 70 |
| Ben | DB | (null) |
| Cai | OS | 85 |
| **Dee** | **(null)** | **(null)** |

Two new terms explain the last row:

- The **preserved side** is the table whose every row is guaranteed to come out of the join. For `LEFT JOIN`, it is the table written to the left of those words.
- **NULL padding** is what happens to a preserved row with no match: it is output once, with `NULL` in every column from the other table.

**Misconception refuted: "A LEFT JOIN returns exactly as many rows as the left table."** There are 4 students but 5 rows. Ana has two matches, so she appears twice. Before any `WHERE`, a left join returns **at least** as many rows as the left table.

#### The model

```mermaid
flowchart TD
    A["Take one left row"] --> B["Test it against every right row using ON"]
    B --> C{"Any pair TRUE?"}
    C -- "Yes" --> D["Output every TRUE pair"]
    C -- "No" --> E["Output left row once, right columns NULL"]
    D --> F{"WHERE condition TRUE for this row?"}
    E --> F
    F -- "Yes" --> G["Keep in result"]
    F -- "FALSE or UNKNOWN" --> H["Discard"]
```

The key fact is the **order of the two tests**. `ON` acts before padding, so it decides what counts as a match. `WHERE` acts after padding, so it can delete padded rows. Choosing between them is **ON versus WHERE filtering**.

(This diagram describes what the result means. The database may compute it a faster way.)

#### Step 3: Put the course condition in ON

```sql
SELECT s.name, e.course, e.grade
FROM students AS s
LEFT JOIN enrolments AS e
  ON e.student_id = s.student_id AND e.course = 'DB'
ORDER BY s.name;
```

| Student | Enrolments passing the whole `ON` | Output |
| --- | --- | --- |
| Ana | DB (her OS row gives `FALSE`) | Ana, DB, 90 |
| Ben | DB | Ben, DB, (null) |
| Cai | none | Cai, (null), (null) |
| Dee | none | Dee, (null), (null) |

All four students survive. This query answers: **"Show every student, and their DB enrolment if they have one."**

#### Step 4: Move the condition to WHERE

```sql
SELECT s.name, e.course, e.grade
FROM students AS s
LEFT JOIN enrolments AS e ON e.student_id = s.student_id
WHERE e.course = 'DB'
ORDER BY s.name;
```

Start from the 5 rows of Step 2, then test each one:

| Joined row | `e.course = 'DB'` | Kept? |
| --- | --- | --- |
| Ana, DB | `TRUE` | yes |
| Ana, OS | `FALSE` | no |
| Ben, DB | `TRUE` | yes |
| Cai, OS | `FALSE` | no |
| Dee, (null) | `UNKNOWN` | no |

The result is just Ana and Ben. Padding happened, and then `WHERE` threw the padded row away. Here the result equals that of an inner join.

**Misconception refuted: "A LEFT JOIN condition can move to WHERE without changing results."** Moving it changed 4 rows into 2.

#### Step 5: Find only the students with no enrolments

Here you **want** to test after padding:

```sql
SELECT s.name
FROM students AS s
LEFT JOIN enrolments AS e ON e.student_id = s.student_id
WHERE e.student_id IS NULL;
```

This returns only Dee. A real match can never have a `NULL` in `e.student_id`, because `e.student_id = s.student_id` had to be `TRUE`. A `NULL` there therefore proves the row was padded.

### Faded Example

**Task.** List every student except Ben, with their OS enrolment if they have one. Fill in the three blanks, then predict the rows.

```sql
SELECT s.name, e.course, e.grade
FROM students AS s
___(1)___ enrolments AS e
  ON e.student_id = s.student_id
  ___(2)___ e.course = 'OS'
___(3)___ s.name <> 'Ben'      -- <> means "not equal"
ORDER BY s.name;
```

> [!question] Fill the blanks and predict  
> What goes in (1), (2) and (3), and which rows come out?

> [!check]- Answer & Why  
> (1) `LEFT JOIN`, (2) `AND`, (3) `WHERE`.
>
| name | course | grade |
| --- | --- | --- |
| Ana | OS | 70 |
| Cai | OS | 85 |
| Dee | (null) | (null) |
>
> - The OS test belongs in `ON`, because students without OS must still appear.
> - The Ben test belongs in `WHERE`, because Ben must be removed from the result.
> - If the Ben test were in `ON` (using `AND`), no enrolment could match Ben, so he would be **padded and still listed**.

### Boundary Conditions & Failure Modes

#### Inner joins: placement does not change the result

For an inner join, a pair must pass `ON` and then pass `WHERE`, with no padding in between. Either way, both conditions must be `TRUE`:

$$
\sigma_q(\sigma_p(R \times S)) = \sigma_{p \land q}(R \times S)
$$

Read $R \times S$ as all pairs, $\sigma$ as "keep the rows passing this test", and $\land$ as `AND`. The difference in this unit comes from padding.

#### ON cannot remove a preserved row

`ON e.student_id = s.student_id AND s.name <> 'Ana'` still outputs Ana, padded. To remove a left-table row, use `WHERE`.

#### OR ... IS NULL does not imitate ON

```sql
SELECT s.name, e.course
FROM students AS s
LEFT JOIN enrolments AS e ON e.student_id = s.student_id
WHERE e.course = 'DB' OR e.course IS NULL;
```

This returns Ana, Ben and Dee. **Cai is missing.** He had a match (OS), so he was never padded, and `WHERE` then rejected his only row. The `ON` version keeps him.

#### Stored NULL is not the same as padding

`WHERE e.grade IS NULL` returns both Ben (enrolled, not graded) and Dee (not enrolled). To detect padding, test a right-table column that cannot be `NULL` in a real match.

#### A later inner join can undo the preservation

Suppose a third table, `courses`, has a column `code`. Writing `JOIN courses AS c ON c.code = e.course` after the left join drops Dee: her `e.course` is `NULL`, so the test is `UNKNOWN`. Use `LEFT JOIN courses` to keep her.

#### Other preserved sides

| Join | Preserved side |
| --- | --- |
| `LEFT JOIN` | left table |
| `RIGHT JOIN` | right table |
| `FULL JOIN` | both tables |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Using the student tables, list students with `student_id` of 3 or less. Beside each, show any enrolment with a grade of at least 80. Students with no such enrolment must still appear.
>
> 1. Write the query and its result.
> 2. Predict the result if the grade condition moves to `WHERE`.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT s.name, e.course, e.grade
FROM students AS s
LEFT JOIN enrolments AS e
  ON e.student_id = s.student_id AND e.grade >= 80
WHERE s.student_id <= 3
ORDER BY s.name;
```
>
| name | course | grade |
| --- | --- | --- |
| Ana | DB | 90 |
| Ben | (null) | (null) |
| Cai | OS | 85 |
>
> Ben's stored grade is `NULL`, so `NULL >= 80` is `UNKNOWN`. His enrolment does not count as a match, and he is padded. Dee is removed by the `WHERE` test on the preserved table.
>
> With the grade test in `WHERE`, only Ana (DB, 90) and Cai (OS, 85) remain. Ben's row is discarded.

**Transfer case.** Add these library tables:

```sql
DROP TABLE IF EXISTS loans, books;
CREATE TABLE books (book_id int PRIMARY KEY, title text NOT NULL);
CREATE TABLE loans (
  loan_id     int PRIMARY KEY,
  book_id     int REFERENCES books,
  borrower    text NOT NULL,
  returned_on date               -- NULL means "still out"
);
INSERT INTO books VALUES (1,'Atlas'), (2,'Bones'), (3,'Clay');
INSERT INTO loans VALUES
  (10,1,'Mia','2026-11-02'),
  (11,1,'Raj',NULL),
  (12,2,'Lee','2026-12-01');
```

> [!question] Novel case  
> The requirement is "every book, with its current borrower if it is out". A colleague wrote:
>
> 
>
```sql
SELECT b.title, l.borrower
FROM books AS b
LEFT JOIN loans AS l ON l.book_id = b.book_id
WHERE l.returned_on IS NULL
ORDER BY b.title;
```
>
> 1. What does it return, and what is wrong?
> 2. Fix it.
> 3. Change your fix to list only books that are **not** out.

> [!check]- Answer & Why  
> **1.** It returns (Atlas, Raj) and (Clay, null). **Bones is missing.** Bones matched a returned loan, so it was not padded, and `WHERE` rejected that row. Clay survives only because it was never borrowed.
>
> **2.** "Current" defines which loans count as matches, so it belongs in `ON`:
>
> 
>
```sql
SELECT b.title, l.borrower
FROM books AS b
LEFT JOIN loans AS l
  ON l.book_id = b.book_id AND l.returned_on IS NULL
ORDER BY b.title;
```
>
> The result is (Atlas, Raj), (Bones, null), (Clay, null).
>
> **3.** Add `WHERE l.loan_id IS NULL` before `ORDER BY`. This gives Bones and Clay. `loan_id` is a primary key, so it is `NULL` here only through padding. Note that the two `IS NULL` tests do different jobs: the one in `ON` selects open loans, and the one in `WHERE` selects books that have none.

### Retention Anchors

**Decision triggers**

| Question to ask | Action |
| --- | --- |
| Must every row of one table have a chance to appear? | Put it on the preserved side |
| Does this condition define **which partners count**? | `ON` |
| Does this condition define **which result rows stay**? | `WHERE` |
| Do I want only rows with no partner? | `WHERE <right key> IS NULL` |

**Invariant.** Before `WHERE`, every preserved row appears at least once: once per match, or once padded.

**Error traps**

- A `WHERE` test such as `right_column = value` silently removes all padded rows.
- A preserved-table test in `ON` removes no preserved rows.
- A `NULL` in the output may be stored data or padding.

**Next Steps:** continue to Set Operations in Relations and Core SQL. Before moving on, rerun Steps 3 and 4 from memory and explain why Cai and Dee disappear.
