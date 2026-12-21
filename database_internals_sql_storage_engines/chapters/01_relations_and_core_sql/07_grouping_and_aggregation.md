## Grouping and Aggregation

### Advance Organizer

**Goal.** From a blank editor, write a query that splits rows into groups, computes one summary per group, and keeps only the groups that pass a test.

**Prerequisites.**

- **NULL and three-valued logic:** NULL marks a missing value, a comparison with it gives UNKNOWN, and `WHERE` keeps only TRUE.
- **Joins:** a join is a product followed by a filter, and a left join also keeps each unmatched preserved-side row, padded with NULLs.

**When this applies.** The question asks *how many*, *total*, *average*, *smallest* or *largest*, often "**per** something" or "**for each** something".

**New terms.**

| Term | Meaning |
| --- | --- |
| Grouping key | The column or columns whose values decide which group a row joins. Written after `GROUP BY`. |
| Aggregate function | A function that takes many rows and returns one value, such as `SUM`. |
| `HAVING` | A clause (a labelled part of a statement) that keeps or rejects whole groups. |

**Setup.** Save this as `agg.sql`. It drops and recreates its three tables, so it is safe to rerun in a disposable database.

```sql
DROP TABLE IF EXISTS sale, stall, loan;

CREATE TABLE stall (code TEXT PRIMARY KEY);

CREATE TABLE sale (
  sale_id INTEGER PRIMARY KEY,
  stall   TEXT REFERENCES stall (code),  -- NULL: stall not recorded
  item    TEXT NOT NULL,
  amount  INTEGER                        -- NULL: price not recorded
);

CREATE TABLE loan (
  loan_id   INTEGER PRIMARY KEY,
  member    TEXT NOT NULL,
  days_late INTEGER                      -- NULL: not yet returned
);

INSERT INTO stall VALUES ('A'), ('B'), ('C'), ('D');

INSERT INTO sale VALUES
  (1,'A','tea',30), (2,'A','bun',50), (3,'B','tea',40),
  (4,'B','tea',NULL), (5,'B','bun',80), (6,'C','bun',20),
  (7,NULL,'tea',60);

INSERT INTO loan VALUES
  (1,'ana',0), (2,'ana',5), (3,'ana',NULL),
  (4,'ben',NULL), (5,'ben',NULL),
  (6,'cruz',2), (7,'cruz',NULL),
  (8,'dee',1), (9,'dee',4);
```

Load it with `psql -d scratch -f agg.sql` (replace `scratch` with your database name). Then open `psql -d scratch` and type `\pset null 'NULL'` so missing values print visibly.

The `sale` table:

| sale_id | stall | item | amount |
| --- | --- | --- | --- |
| 1 | A | tea | 30 |
| 2 | A | bun | 50 |
| 3 | B | tea | 40 |
| 4 | B | tea | NULL |
| 5 | B | bun | 80 |
| 6 | C | bun | 20 |
| 7 | NULL | tea | 60 |

> [!question] Entry Prediction  
> Predict the result of each query before running it.
>
> 
>
```sql
-- Q1
SELECT COUNT(*), COUNT(amount) FROM sale;

-- Q2
SELECT stall, SUM(amount)
FROM sale
WHERE SUM(amount) > 100
GROUP BY stall;
```

> [!check]- Answer & Why  
> **Q1 returns `7` and `6`.** `COUNT(*)` counts rows. `COUNT(amount)` counts rows where `amount` is not NULL, so sale 4 is skipped.
>
> **Q2 fails:** `ERROR: aggregate functions are not allowed in WHERE`. `WHERE` tests one row at a time. A single row has no group total, because the total exists only after rows have been collected into groups. A test on a total belongs in `HAVING`.

### Conceptual Why + Worked Example

#### The question

> For each recorded stall with at least 2 sales, report the number of sales, the number with a recorded price, and the total recorded amount.

#### Bucket trace (concrete)

Grouping is a **partition**: every surviving row goes into exactly one bucket, chosen by its key value.

1. **Reject rows.** Sale 7 has no recorded stall, which the question excludes.
2. **Bucket by stall.** A gets sales 1 and 2. B gets 3, 4 and 5. C gets 6.
3. **Summarize each bucket.**

| Bucket | Amounts | Rows | Priced rows | Total |
| --- | --- | --- | --- | --- |
| A | 30, 50 | 2 | 2 | 80 |
| B | 40, NULL, 80 | 3 | 2 | 120 |
| C | 20 | 1 | 1 | 20 |

4. **Reject buckets.** C has only 1 sale, so it is removed.

#### Data flow (representational)

```mermaid
flowchart LR
  R["sale: 7 rows"] --> W{"WHERE: test each row<br/>stall IS NOT NULL"}
  W -->|"sale 7 fails"| X1["discarded"]
  W -->|"sales 1-6 pass"| G["GROUP BY stall"]
  G --> A["bucket A<br/>sales 1, 2"]
  G --> B["bucket B<br/>sales 3, 4, 5"]
  G --> C["bucket C<br/>sale 6"]
  A --> HA{"HAVING<br/>COUNT(*) >= 2"}
  B --> HB{"HAVING<br/>COUNT(*) >= 2"}
  C --> HC{"HAVING<br/>COUNT(*) >= 2"}
  HA -->|TRUE| OA["A, 2, 2, 80"]
  HB -->|TRUE| OB["B, 3, 2, 120"]
  HC -->|FALSE| X2["discarded"]
```

#### The SQL

```sql
SELECT stall,                   -- the key: one value per bucket
       COUNT(*)      AS sales,  -- rows in the bucket
       COUNT(amount) AS priced, -- non-NULL amounts in the bucket
       SUM(amount)   AS total   -- sum of the non-NULL amounts
FROM sale
WHERE stall IS NOT NULL         -- row test: what enters the buckets
GROUP BY stall                  -- grouping key
HAVING COUNT(*) >= 2;           -- group test: which buckets survive
```

`AS` names an output column.

| stall | sales | priced | total |
| --- | --- | --- | --- |
| A | 2 | 2 | 80 |
| B | 3 | 2 | 120 |

The result is still a bag of rows. `GROUP BY` promises no particular row order.

#### The aggregate functions (abstract)

| Expression | Returns | NULL inputs |
| --- | --- | --- |
| `COUNT(*)` | Number of rows | Rows counted whatever they contain |
| `COUNT(col)` | Number of non-NULL values of `col` | Skipped |
| `SUM(col)` | Total | Skipped |
| `AVG(col)` | Mean | Skipped |
| `MIN(col)`, `MAX(col)` | Smallest, largest | Skipped |

When there is at least one non-NULL value:

$$
\text{AVG(col)} = \frac{\text{SUM(col)}}{\text{COUNT(col)}}
$$

For stall B this is $120 / 2 = 60$, not $120 / 3 = 40$. `AVG(COALESCE(amount, 0))` gives 40, but it answers a different question by treating an unknown price as a price of zero.

#### Why every selected column must be a key or an aggregate

Each group produces **one** output row, so each output column needs **one** value for the group.

```sql
SELECT stall, item, COUNT(*) FROM sale GROUP BY stall;
-- ERROR: column "sale.item" must appear in the GROUP BY clause
--        or be used in an aggregate function
```

Bucket A holds both `tea` and `bun`, so there is no single `item` to print. You can aggregate the column or add it to the key. `GROUP BY stall, item` makes one group per distinct **pair**, which answers a finer question: (A, tea), (A, bun), (B, tea), (B, bun), (C, bun) and (NULL, tea).

#### Writing a grouped query from blank

| Step | Ask | Write |
| --- | --- | --- |
| 1 | Which table or join supplies the rows? | `FROM` |
| 2 | Which individual rows count? | `WHERE` |
| 3 | "Per what?" | `GROUP BY` |
| 4 | Which whole groups count? | `HAVING` |
| 5 | What is reported for each group? | `SELECT`: keys and aggregates |

The deciding test between steps 2 and 4: **can the condition be judged by looking at one row?** If yes, use `WHERE`. If it needs the whole group, use `HAVING`.

### Faded Example

> [!question] Fill the blanks  
> **Question:** considering tea sales only, report each stall's number of tea sales and total recorded tea amount. Keep only groups whose total is more than 35. Sales with an unrecorded stall stay in.
>
> First list the buckets and their totals. Then fill in the query.
>
> 
>
```sql
SELECT ______, COUNT(*) AS teas, ______ AS total
FROM sale
WHERE ______
GROUP BY ______
HAVING ______;
```

> [!check]- Answer & Why
>
| Bucket | Tea sales | Amounts | Total | Total > 35 |
| --- | --- | --- | --- | --- |
| A | 1 | 30 | 30 | FALSE |
| B | 2 | 40, NULL | 40 | TRUE |
| NULL | 1 | 60 | 60 | TRUE |
>
> 
>
```sql
SELECT stall, COUNT(*) AS teas, SUM(amount) AS total
FROM sale
WHERE item = 'tea'
GROUP BY stall
HAVING SUM(amount) > 35;
```
>
> The result is (B, 2, 40) and (NULL, 1, 60).
>
> - `item = 'tea'` can be judged from one row, so it goes in `WHERE`. In `HAVING` it would be an error here, because `item` is neither a key nor inside an aggregate.
> - The total needs the whole bucket, so its test goes in `HAVING`.
> - Unrecorded stalls form their own bucket. No `IS NOT NULL` filter was requested.

### Boundary Conditions & Failure Modes

#### Zero input rows

No stall is called `Z`.

```sql
SELECT COUNT(*), COUNT(amount), SUM(amount)
FROM sale WHERE stall = 'Z';
-- one row: 0, 0, NULL

SELECT stall, COUNT(*), SUM(amount)
FROM sale WHERE stall = 'Z'
GROUP BY stall;
-- zero rows
```

| Query shape | Groups when no rows survive `WHERE` | Result |
| --- | --- | --- |
| Aggregate, no `GROUP BY` | One empty group | One row. `COUNT` is 0; `SUM`, `AVG`, `MIN`, `MAX` are NULL |
| With `GROUP BY` | None, since no row created a key | No rows |

A count of nothing is 0. A sum of nothing is NULL in SQL, even though ordinary arithmetic would suggest 0. `COALESCE(SUM(amount), 0)` returns 0 instead. Use it only when 0 is a truthful answer, because it also turns a group whose prices are all unknown into 0.

#### NULL behavior

- **NULL keys share one group.** `NULL = NULL` is UNKNOWN in a predicate, but `GROUP BY` deliberately puts all NULL keys together.
- **An all-NULL group still exists.** If every `amount` in a group is NULL, then `COUNT(*)` is positive, `COUNT(amount)` is 0 and `SUM(amount)` is NULL.
- **`HAVING` keeps only TRUE.** A group with a NULL total fails both `SUM(amount) > 35` and `SUM(amount) <= 35`.

#### Other limits

- **`HAVING` without `GROUP BY`** treats all surviving rows as one group, so the query returns one row or none.
- **Primary key exception:** if a table's primary key is in `GROUP BY`, PostgreSQL also lets you select that table's other columns. Each key value identifies one row of that table, so those columns have one value per group.
- **Absent values get no group.** Grouping `sale` by `stall` can never report stall D, because no sale row mentions it.

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Write each answer before opening its key.

#### Unassisted problem

| loan_id | member | days_late |
| --- | --- | --- |
| 1 | ana | 0 |
| 2 | ana | 5 |
| 3 | ana | NULL |
| 4 | ben | NULL |
| 5 | ben | NULL |
| 6 | cruz | 2 |
| 7 | cruz | NULL |
| 8 | dee | 1 |
| 9 | dee | 4 |

NULL means the loan has not been returned.

> [!question] Problem 1  
> For each member with **at least 2 returned loans**, report the member, the total number of loans, the number returned, and the largest lateness. Write the query and its result rows.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT member,
       COUNT(*)         AS loans,
       COUNT(days_late) AS returned,
       MAX(days_late)   AS worst
FROM loan
GROUP BY member
HAVING COUNT(days_late) >= 2;
```
>
| member | loans | returned | worst |
| --- | --- | --- | --- |
| ana | 3 | 2 | 5 |
| dee | 2 | 2 | 4 |
>
> - `HAVING COUNT(*) >= 2` would wrongly keep ben (0 returned) and cruz (1 returned).
> - `WHERE days_late IS NOT NULL` would remove unreturned loans before counting, so ana's total would read 2 instead of 3.

#### Transfer 1: groups with nothing in them

> [!question] Problem 2  
> Using `stall` and `sale`, report **every** stall with its number of sales and total recorded amount, showing 0 for a stall with no sales. Then say what `COUNT(*)` would report for stall D.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT st.code,
       COUNT(s.sale_id)           AS sales,
       COALESCE(SUM(s.amount), 0) AS total
FROM stall AS st
LEFT JOIN sale AS s ON s.stall = st.code
GROUP BY st.code;
```
>
| code | sales | total |
| --- | --- | --- |
| A | 2 | 80 |
| B | 3 | 120 |
| C | 1 | 20 |
| D | 0 | 0 |
>
> - The left join gives D one row in which every `sale` column is NULL.
> - `COUNT(*)` would report **1** for D, because that padded row is still a row. `COUNT(s.sale_id)` reports 0, because a primary key is NULL here only through padding.
> - The key must be `st.code`. Grouping by `s.stall` would put D under NULL.
> - Sale 7 is absent because it matches no stall and `sale` is not the preserved side.

#### Transfer 2: a test on an empty group

> [!question] Problem 3  
> No member is called `zed`. How many rows does each query return, and what is in them?
>
> 
>
```sql
-- Q1
SELECT COUNT(*), SUM(days_late) FROM loan
WHERE member = 'zed' HAVING COUNT(*) = 0;

-- Q2
SELECT COUNT(*), SUM(days_late) FROM loan
WHERE member = 'zed' HAVING SUM(days_late) = 0;
```

> [!check]- Answer & Why  
> **Q1 returns one row: `0, NULL`.** With no `GROUP BY`, the empty group exists, and `0 = 0` is TRUE.
>
> **Q2 returns no rows.** `SUM` over zero rows is NULL, so `NULL = 0` is UNKNOWN and `HAVING` rejects the group.

### Retention Anchors

**Decision triggers**

| Wording or need | Use |
| --- | --- |
| "per X", "for each X" | `GROUP BY X` |
| Condition on one row | `WHERE` |
| Condition on a count, total or other summary | `HAVING` |
| "how many rows" | `COUNT(*)` |
| "how many have a value" | `COUNT(col)` |
| "include those with none" | Left join from the complete list, then `COUNT` the other table's primary key |

**Invariants**

- Each surviving row belongs to exactly one group.
- Each surviving group produces exactly one output row.
- Without `HAVING`, the groups' `COUNT(*)` values add up to the number of rows that passed `WHERE`.
- No `GROUP BY` means one group, even over zero rows. With `GROUP BY`, zero rows means zero groups.

**Error traps**

| Trap | Correction |
| --- | --- |
| "`COUNT(col)` counts every row" | It skips NULLs; `COUNT(*)` counts rows |
| "`WHERE` can test a total" | Aggregate tests go in `HAVING` |
| "`SUM` of nothing is 0" | It is NULL; `COUNT` of nothing is 0 |
| "`AVG` divides by the row count" | It divides by the non-NULL count |
| "Any column can be selected" | Select keys and aggregates, apart from the primary key exception |
