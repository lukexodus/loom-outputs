## Set Operations

### Advance Organizer

**Goal.** Compute `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` by hand, then choose the right one for an "either", "both" or "but not" question.

**Prerequisite refreshers**

- **Sets and bags:** a set holds each row at most once, while a bag (multiset) can hold several copies of the same row.
- **Selection and projection:** `WHERE` keeps rows (σ) and the `SELECT` list keeps columns (π).

**When this applies.** You have two query results with the same column layout and want to combine or compare their **rows**. A join places columns side by side. A set operation works down the page, on whole rows.

**Setup.** Save this script as `setops.sql`. The default scratch database name used here is `scratch`. Start `psql -d scratch`, then type `\i setops.sql`. Temporary (`TEMP`) tables disappear when you quit that session.

```sql
CREATE TEMP TABLE friday    (student_id integer, name text);
CREATE TEMP TABLE saturday  (student_id integer, name text);
CREATE TEMP TABLE student   (student_id integer PRIMARY KEY, name text);
CREATE TEMP TABLE enrolment (student_id integer, course text,
                             PRIMARY KEY (student_id, course));

INSERT INTO friday   VALUES (1,'Ana'), (2,'Ben'), (2,'Ben'), (3,'Carla');
INSERT INTO saturday VALUES (2,'Ben'), (3,'Carla'), (3,'Carla'), (4,'Dan');
INSERT INTO student  VALUES (1,'Ana'), (2,'Ben'), (3,'Carla'), (4,'Ana');
INSERT INTO enrolment VALUES
  (1,'DB'), (1,'OS'), (2,'DB'), (3,'OS'), (3,'NET'), (4,'DB'), (4,'NET');
```

> [!question] Entry Prediction  
> Using `enrolment`, someone writes these two queries. Predict the rows each returns **before running them**.
>
> 
>
```sql
-- Intended: students taking BOTH DB and OS
SELECT student_id FROM enrolment WHERE course = 'DB' AND course = 'OS';

-- Intended: students who do NOT take OS
SELECT student_id FROM enrolment WHERE course <> 'OS';
```

> [!check]- Answer & Why  
> **First query: no rows.** `WHERE` tests one row at a time, and one row has one `course` value. It cannot equal `'DB'` and `'OS'` at once.
>
> **Second query: 1, 2, 3, 4, 4** (in any order). Students 1 and 3 take OS, but each also has a non-OS row that passes the test. The condition means "this **row** is not OS", not "this **student** has no OS row".
>
> Both questions compare two **collections of students**. Build each collection first, then compare them.

---

### Conceptual Why + Worked Example

#### Why these operators exist

For any candidate row, ask two yes/no questions: is it in result A, and is it in result B? Each operator is a logic rule over those answers.

| In A? | In B? | `A UNION B` (A OR B) | `A INTERSECT B` (A AND B) | `A EXCEPT B` (A AND NOT B) |
| --- | --- | --- | --- | --- |
| yes | yes | keep | keep | drop |
| yes | no | keep | drop | keep |
| no | yes | keep | drop | drop |
| no | no | drop | drop | drop |

In relational algebra these are $A \cup B$, $A \cap B$ and $A - B$. Algebra works on sets, so all three SQL forms above **remove duplicate rows from the result**, including duplicates that came from a single input.

`UNION ALL` is different: it appends B's rows to A's rows and keeps every copy.

#### Union compatibility: the entry condition

Two results are **union compatible** when:

1. They have the **same number of columns**.
2. Each pair of columns **in the same position** has compatible types, meaning PostgreSQL can settle on one type for both (for example, `integer` and `numeric`).

Column **names play no part in matching**. The output takes its names from the first query. The rule applies to all of these operators, including `INTERSECT` and `EXCEPT`.

#### Worked example: two workshop sign-up sheets

`friday` and `saturday` both have `(integer, text)`, so they are compatible.

**Step 1: count copies of each whole row.** Why: every result depends only on how many copies each side has. Call these $m$ (Friday) and $n$ (Saturday).

| Row | $m$ | $n$ |
| --- | --- | --- |
| (1, Ana) | 1 | 0 |
| (2, Ben) | 2 | 1 |
| (3, Carla) | 1 | 2 |
| (4, Dan) | 0 | 1 |

**Step 2: place each distinct row by membership.** Why: for the duplicate-removing forms, only "zero copies" versus "at least one" matters.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 265" width="100%" role="img" aria-label="Membership of friday and saturday rows (svg_diagram)">  
<title>Membership of friday and saturday rows (svg_diagram)</title>  
<circle cx="200" cy="128" r="100" fill="currentColor" fill-opacity="0.07" stroke="currentColor" />  
<circle cx="320" cy="128" r="100" fill="currentColor" fill-opacity="0.07" stroke="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="130" y="20">friday</text>  
<text x="390" y="20">saturday</text>  
<text x="155" y="133">Ana</text>  
<text x="260" y="122">Ben</text>  
<text x="260" y="144">Carla</text>  
<text x="365" y="133">Dan</text>  
<text x="100" y="255" font-size="12">friday EXCEPT saturday</text>  
<text x="260" y="255" font-size="12">INTERSECT</text>  
<text x="420" y="255" font-size="12">saturday EXCEPT friday</text>  
</g>  
</svg>

**Step 3: read off each result.**

```sql
SELECT student_id, name FROM friday
UNION                      -- all three regions, once each
SELECT student_id, name FROM saturday;
-- Ana, Ben, Carla, Dan                     (4 rows)

SELECT student_id, name FROM friday
UNION ALL                  -- m + n copies: nothing removed
SELECT student_id, name FROM saturday;
-- Ana, Ben, Ben, Ben, Carla, Carla, Carla, Dan   (8 rows)

SELECT student_id, name FROM friday
INTERSECT                  -- overlap only
SELECT student_id, name FROM saturday;
-- Ben, Carla                               (2 rows)

SELECT student_id, name FROM friday
EXCEPT                     -- left region only
SELECT student_id, name FROM saturday;
-- Ana                                      (1 row)

SELECT student_id, name FROM saturday
EXCEPT                     -- operands swapped
SELECT student_id, name FROM friday;
-- Dan                                      (1 row)
```

The comments list rows in a readable order. SQL promises **no** order for these results.

#### Two misconceptions to discard

- **"`UNION` and `UNION ALL` differ only in speed."** False: here they return 4 and 8 rows. `UNION` also does extra work, because it must bring equal rows together (by sorting or hashing) to remove copies. Choose by the required result first.
- **"`A EXCEPT B` equals `B EXCEPT A`."** False: one gives Ana and the other gives Dan. Like subtraction, `EXCEPT` has a direction.

#### Keeping copies: `INTERSECT ALL` and `EXCEPT ALL`

Adding `ALL` makes these two operators count copies too.

| Operator | Copies of a row in the result | Friday/Saturday result |
| --- | --- | --- |
| `UNION ALL` | $m + n$ | 8 rows |
| `UNION` | 1 if $m + n > 0$, else 0 | 4 rows |
| `INTERSECT ALL` | the smaller of $m$ and $n$ | Ben, Carla |
| `INTERSECT` | 1 if $m > 0$ and $n > 0$, else 0 | Ben, Carla |
| `EXCEPT ALL` | $m - n$, but never below 0 | Ana, Ben |
| `EXCEPT` | 1 if $m > 0$ and $n = 0$, else 0 | Ana |

Ben separates the last two: two Friday copies minus one Saturday copy leaves one under `EXCEPT ALL`. Plain `EXCEPT` removes Ben entirely because Ben appears on Saturday.

---

### Faded Example

**Question:** Which students take DB **but not** OS? Show their ID and name. `student` contains two different people named Ana (IDs 1 and 4).

Fill in ①, ② and ③, predict ④, then answer ⑤.

```sql
SELECT ①
FROM enrolment JOIN student ON enrolment.student_id = student.student_id
WHERE enrolment.course = ③
②
SELECT ①
FROM enrolment JOIN student ON enrolment.student_id = student.student_id
WHERE enrolment.course = 'OS';
```

> [!question] Complete the query
>
> - ① Which columns identify a student and satisfy the output request?
> - ② Which operator means "but not"?
> - ③ Which course belongs on the left?
> - ④ Which rows come back?
> - ⑤ What changes if ① is only `student.name`?

> [!check]- Answer & Why
>
> - ① `student.student_id, student.name`. The primary key keeps the two Anas distinct.
> - ② `EXCEPT`. It keeps left rows that are absent from the right.
> - ③ `'DB'`. The wanted collection starts as DB students, then OS students are removed.
> - ④ `(2, Ben)` and `(4, Ana)`. The left side is {(1, Ana), (2, Ben), (4, Ana)} and the right side is {(1, Ana), (3, Carla)}.
> - ⑤ Only `Ben` comes back. The left names collapse to {Ana, Ben} and the right names are {Ana, Carla}. Ana 1's OS enrolment wrongly removes Ana 4.
>
> **Rule:** the selected columns define what "the same row" means. Compare identifying keys.

---

### Boundary Conditions & Failure Modes

#### Errors PostgreSQL catches

| Mistake | Example operands | Error |
| --- | --- | --- |
| Different column count | `SELECT student_id, name` and `SELECT student_id` | `each UNION query must have the same number of columns` |
| Incompatible types by position | `SELECT student_id, name` and `SELECT name, student_id` | `UNION types integer and text cannot be matched` |

#### Errors it cannot catch

If both positions have the same type, swapped meanings are accepted:

```sql
SELECT student_id, course FROM enrolment WHERE course = 'DB'
UNION
SELECT student_id, name FROM student;   -- runs, but mixes courses and names
```

The second output column is still headed `course`, yet it now contains `Ana`, `Ben` and `Carla`. Compatibility checks **shape and type**, not meaning.

#### The whole row is compared

`SELECT student_id, course ...` for DB intersected with the same columns for OS returns **nothing**: `(1, DB)` and `(1, OS)` differ. Select only `student_id` to ask which students are in both.

#### `NULL` behaves differently here

`NULL` marks a missing value. In a `WHERE` test, `NULL = NULL` is UNKNOWN. When set operations compare rows, two `NULL`s in the same position count as **duplicates**.

```sql
-- A SELECT without FROM makes one row; CAST states the NULL's type.
SELECT CAST(NULL AS text)
INTERSECT
SELECT CAST(NULL AS text);   -- returns 1 row containing NULL
```

This does not prove the two missing real-world values are equal. It is the duplicate-matching rule.

#### `INTERSECT` binds first

In PostgreSQL, `INTERSECT` is evaluated before `UNION` and `EXCEPT`, much as multiplication comes before addition. `UNION` and `EXCEPT` share one level and run left to right. Parentheses override this.

With DB = {1, 2, 4}, OS = {1, 3} and NET = {3, 4}:

| Expression | Meaning | Result |
| --- | --- | --- |
| `DB UNION OS INTERSECT NET` | DB ∪ (OS ∩ NET) | {1, 2, 3, 4} |
| `(DB UNION OS) INTERSECT NET` | (DB ∪ OS) ∩ NET | {3, 4} |

Here `DB` abbreviates `SELECT student_id FROM enrolment WHERE course = 'DB'`, and likewise for the others. Parenthesize mixed expressions. Precedence differs between database products; this unit states PostgreSQL behaviour.

---

### Exit Check (Unassisted Problem & Transfer)

Attempt both on paper before opening either key.

> [!question] Unassisted problem  
> Column `item` in `morning` holds: pen, pen, pen, pad, ink, ink.  
> Column `item` in `afternoon` holds: pen, ink, ink, ink, clip.
>
> **A.** With `morning` on the left, give the rows for `UNION ALL`, `UNION`, `INTERSECT`, `INTERSECT ALL`, `EXCEPT` and `EXCEPT ALL`.
>
> **B.** Give `afternoon EXCEPT morning`.
>
> **C.** Using `enrolment`, write a query for students taking **exactly one** of DB and NET. Give its result.

> [!check]- Answer & Why  
> Copy counts $(m, n)$: pen (3, 1), pad (1, 0), ink (2, 3), clip (0, 1).
>
> **A.**
>
| Operator | Result | Why |
| --- | --- | --- |
| `UNION ALL` | 4 pen, 1 pad, 5 ink, 1 clip (11 rows) | add copies |
| `UNION` | pen, pad, ink, clip | each present row once |
| `INTERSECT` | pen, ink | present on both sides |
| `INTERSECT ALL` | pen, ink, ink | smaller counts: 1 and 2 |
| `EXCEPT` | pad | present only on the left |
| `EXCEPT ALL` | pen, pen, pad | subtract counts, floor at 0 |
>
> **B.** clip. Reversing the operands changes which side is protected and which is removed.
>
> **C.**
>
> 
>
```sql
(SELECT student_id FROM enrolment WHERE course = 'DB'
 EXCEPT
 SELECT student_id FROM enrolment WHERE course = 'NET')
UNION
(SELECT student_id FROM enrolment WHERE course = 'NET'
 EXCEPT
 SELECT student_id FROM enrolment WHERE course = 'DB');
```
>
> Result: {1, 2, 3}. DB only is {1, 2} and NET only is {3}. Without parentheses, left-to-right evaluation gives only {3}. Another valid form is (DB ∪ NET) − (DB ∩ NET).

> [!question] Transfer: auditing a backup  
> A server and its backup each list files as `(path, size_bytes)`. Each path appears once per list.
>
| live | backup |
| --- | --- |
| (a.pdf, 120) | (a.pdf, 120) |
| (b.pdf, 300) | (b.pdf, 280) |
| (c.pdf, 50) | (d.pdf, 10) |
| (d.pdf, 10) | (e.pdf, 75) |
>
> State the operator, operand order, selected columns and result for each:
>
> 1. Paths missing from the backup.
> 2. Live entries that need copying because they are missing or their size differs.
> 3. Paths found only in the backup.
> 4. Entries matching on both path and size. Does this prove the file contents match?

> [!check]- Answer & Why
>
| Task | Operation | Result |
| --- | --- | --- |
| 1 | live `path` `EXCEPT` backup `path` | c.pdf |
| 2 | live `(path, size_bytes)` `EXCEPT` backup `(path, size_bytes)` | (b.pdf, 300), (c.pdf, 50) |
| 3 | backup `path` `EXCEPT` live `path` | e.pdf |
| 4 | live `(path, size_bytes)` `INTERSECT` backup `(path, size_bytes)` | (a.pdf, 120), (d.pdf, 10) |
>
> Tasks 1 and 2 use the same operator but different identities. Including size makes a changed file count as a different row.
>
> Task 4 does **not** prove matching contents. Two files can have the same size and different bytes; the query compares only the columns selected.

---

### Retention Anchors

**Decision triggers**

```mermaid
flowchart TD
    S["Two union-compatible results"] --> Q{"Which rows are wanted?"}
    Q -->|"in either"| U{"Must every copy survive?"}
    U -->|"yes"| UA["A UNION ALL B"]
    U -->|"no"| UD["A UNION B"]
    Q -->|"in both"| I["A INTERSECT B"]
    Q -->|"in A but not B"| E["A EXCEPT B"]
```

**Invariants**

- Columns match by **position and type**, never by name.
- Output column names come from the first query.
- Without `ALL`, the result has no duplicate rows.
- Sameness is judged on **every selected column**.
- No set operator promises row order; order remains an explicit extra property.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Both" written as two conditions on one column joined by `AND` | `INTERSECT` two results |
| "Does not have" written as `<>` | `EXCEPT` from the starting collection |
| Comparing names that can repeat | Include the key and drop name-only identity |
| Reversing `EXCEPT` | Put the collection you start from on the left |
| `UNION` used where repeated records matter | `UNION ALL` |
| Mixed operators without parentheses | State the grouping explicitly |
