## The Logical Order of a Query

### Advance Organizer

You can already filter rows (`WHERE`), join tables (`JOIN ... ON`), group and aggregate (`GROUP BY`), and filter groups (`HAVING`). This unit shows how those parts **fit together in one query**.

It solves two everyday problems:

- "Why does the database say my column does not exist, when I just named it?"
- "Why did my top 3 query return different rows today?"

**Two refreshers:**

- **Outer joins:** a condition in `ON` decides which rows match, while a condition in `WHERE` filters the joined result and can remove NULL-padded rows.
- **Grouping:** `GROUP BY` collects rows with the same key into groups, aggregates such as `SUM` compute one value per group, and `HAVING` filters those groups.

**Words used in this unit:**

- A **clause** is one part of a query that begins with a keyword, such as the `WHERE` clause.
- An **alias** is a new name you give something, usually with `AS`.
- An **intermediate table** is the temporary table you imagine passing from one clause to the next.

After this unit comes turning English questions into algebra and then SQL.

### Entry Prediction

Here is the table used throughout the unit. Each row records one sale. A `void` sale was cancelled.

| id | seller | item | qty | status |
| --- | --- | --- | --- | --- |
| 1 | Ana | mug | 2 | paid |
| 2 | Ana | mug | 1 | paid |
| 3 | Ana | pen | 3 | paid |
| 4 | Ben | pen | 5 | paid |
| 5 | Ben | mug | 4 | void |
| 6 | Ben | mug | 1 | paid |
| 7 | Cai | pen | 1 | paid |
| 8 | Cai | pen | 1 | paid |
| 9 | Cai | mug | 6 | paid |

To run the examples, save this as `sales.sql` and run it with `psql` against your disposable database.

```sql
DROP TABLE IF EXISTS sales;
CREATE TABLE sales (
  id     integer PRIMARY KEY,
  seller text    NOT NULL,
  item   text    NOT NULL,
  qty    integer NOT NULL,
  status text    NOT NULL
);
INSERT INTO sales VALUES
  (1,'Ana','mug',2,'paid'), (2,'Ana','mug',1,'paid'), (3,'Ana','pen',3,'paid'),
  (4,'Ben','pen',5,'paid'), (5,'Ben','mug',4,'void'), (6,'Ben','mug',1,'paid'),
  (7,'Cai','pen',1,'paid'), (8,'Cai','pen',1,'paid'), (9,'Cai','mug',6,'paid');
```

> [!question] Commit before reading on  
> `ORDER BY` sorts the result, and `DESC` means largest first. What happens here: a sorted result, or an error? If an error, which line causes it?
>
> 
>
```sql
SELECT seller, qty * 10 AS points
FROM sales
WHERE points >= 50
ORDER BY points DESC;
```

> [!check]- Answer & Why  
> PostgreSQL reports `column "points" does not exist`, pointing at the `WHERE` line.
>
> The name `points` is created by `SELECT`. Although `SELECT` is *written* first, `WHERE` is *defined to happen* before it, so `WHERE` has never heard of `points`. `ORDER BY` comes after `SELECT`, so its use of `points` is fine.
>
> Repair: `WHERE qty * 10 >= 50`. The result is then Cai 60, Ben 50.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one question, one query

A shop owner asks: *"Looking at paid sales only, where did a seller move at least 2 units of one item? Show the seller and the unit count, with each identical line once. Give me the 3 largest."*

```sql
SELECT DISTINCT seller, SUM(qty) AS units
FROM sales
WHERE status = 'paid'
GROUP BY seller, item
HAVING SUM(qty) >= 2
ORDER BY units DESC, seller
LIMIT 3;
```

Three new pieces appear here:

- `DISTINCT` removes duplicate **output rows**.
- `ORDER BY units DESC, seller` sorts by `units` from largest to smallest. Rows with equal `units` are then sorted by `seller` from A to Z.
- `LIMIT 3` keeps at most the first 3 rows.

#### Worked Example: trace every intermediate table

**Step 1, `FROM sales`: choose the source rows.** All 9 rows enter. This comes first because every later clause needs rows and column names to work on. If there were joins, the whole `JOIN ... ON` work, including NULL padding, would happen in this step.

**Step 2, `WHERE status = 'paid'`: filter individual rows.** Row 5 is removed, leaving 8 rows. This must happen before grouping, so that the cancelled 4 mugs never enter Ben's sum.

**Step 3, `GROUP BY seller, item`: make groups.** The 8 rows form 6 groups.

| group (seller, item) | member ids | SUM(qty) |
| --- | --- | --- |
| Ana, mug | 1, 2 | 3 |
| Ana, pen | 3 | 3 |
| Ben, pen | 4 | 5 |
| Ben, mug | 6 | 1 |
| Cai, pen | 7, 8 | 2 |
| Cai, mug | 9 | 6 |

**Step 4, `HAVING SUM(qty) >= 2`: filter whole groups.** The Ben, mug group (sum 1) is removed, leaving 5 groups. This must follow grouping, because a group's sum does not exist until the group does.

**Step 5, `SELECT seller, SUM(qty) AS units`: build the output columns.** Each surviving group becomes one row. The name `units` is created **here**.

| seller | units |
| --- | --- |
| Ana | 3 |
| Ana | 3 |
| Ben | 5 |
| Cai | 2 |
| Cai | 6 |

**Step 6, `DISTINCT`: remove duplicate output rows.** The two `(Ana, 3)` rows become one, leaving 4 rows. They came from different items, but `item` is not in the output, so the rows are identical. This must follow `SELECT`, because duplicates are judged on the output columns.

**Step 7, `ORDER BY units DESC, seller`: put the rows in sequence.** The result is `(Cai, 6)`, `(Ben, 5)`, `(Ana, 3)`, `(Cai, 2)`. Sorting can use `units` because that name now exists.

**Step 8, `LIMIT 3`: cut the sequence.** The final answer is:

| seller | units |
| --- | --- |
| Cai | 6 |
| Ben | 5 |
| Ana | 3 |

#### Representational: the pipeline

```mermaid
flowchart TD
    A["1. FROM and JOIN ON: build source rows"] -->|"9 rows"| B["2. WHERE: filter rows"]
    B -->|"8 rows"| C["3. GROUP BY: form groups"]
    C -->|"6 groups"| D["4. HAVING: filter groups"]
    D -->|"5 groups"| E["5. SELECT: compute columns, create aliases"]
    E -->|"5 rows"| F["6. DISTINCT: remove duplicate rows"]
    F -->|"4 rows"| G["7. ORDER BY: create a sequence"]
    G -->|"4 ordered rows"| H["8. LIMIT: keep a prefix"]
    H -->|"3 ordered rows"| R["Result"]
```

#### Abstract: the invariant

> **Logical clause order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`.
>
> Each step takes the previous step's intermediate table as input. A step can rely only on what already exists. A missing clause is simply skipped.

It is called **logical** because it defines *which result is correct*. It does not describe the machine's actual work, as the boundary conditions below explain.

#### Faded Example: you finish the trace

> [!question] Complete steps 4 to 8  
> `ORDER BY` sorts smallest first unless you write `DESC`.
>
> 
>
```sql
SELECT seller, SUM(qty) AS units
FROM sales
WHERE status = 'paid'
GROUP BY seller
HAVING COUNT(*) >= 3
ORDER BY units, seller
LIMIT 1;
```
>
> **Done for you:**
>
> 1. `FROM`: 9 rows.
> 2. `WHERE`: 8 rows (row 5 removed).
> 3. `GROUP BY`: Ana {1, 2, 3}, Ben {4, 6}, Cai {7, 8, 9}.
>
> **Your turn:** write the intermediate table after `HAVING`, `SELECT`, `ORDER BY` and `LIMIT`. What happens at the `DISTINCT` step?

> [!check]- Answer & Why  
> 4. `HAVING`: Ana (3 rows) and Cai (3 rows) stay. Ben has only 2 rows and is removed.  
> 5. `SELECT`: `(Ana, 6)`, `(Cai, 8)`.  
> 6. `DISTINCT`: skipped, because the query does not ask for it.  
> 7. `ORDER BY units, seller`: `(Ana, 6)`, `(Cai, 8)`.  
> 8. `LIMIT 1`: `(Ana, 6)`.
>
> Ben also sold 6 units, but he was removed at step 4. `ORDER BY` and `LIMIT` can only work with rows that survived the earlier steps.

### First-Principles Mechanism & Misconceptions

#### Why alias visibility follows the order

**Alias visibility** means which clauses are allowed to use a name. A name cannot be used before the step that creates it.

- A **table alias** (`FROM sales AS s`) is created in step 1, so the other clauses can use `s.qty`. In PostgreSQL, the alias also hides the original name, so `sales.qty` then raises an error.
- An **output alias** (`SUM(qty) AS units`) is created in step 5.

| clause | can use an output alias in PostgreSQL? | can use an aggregate? |
| --- | --- | --- |
| `WHERE` | no | no, groups do not exist yet |
| `GROUP BY` | yes, as a bare name (special convenience) | no |
| `HAVING` | no | yes |
| `SELECT` | no, not even one from the same list | yes |
| `ORDER BY` | yes, as a bare name | yes, in a grouped query |

A **bare name** means the alias by itself. `ORDER BY units` works, but `ORDER BY units * 2` fails. Write `ORDER BY SUM(qty) * 2` instead.

PostgreSQL checks names before it reads any rows. An alias error therefore appears even if the table is empty.

#### Misconception 1: "Clauses execute in the order they are written"

> [!question] Predict  
> A classmate says: "`SELECT` is first in the text, so `units` is defined first, so `HAVING units >= 2` must work." Do you agree for PostgreSQL?

> [!check]- Answer & Why  
> **Refute:** it fails with `column "units" does not exist`. `HAVING` is step 4 and the alias is created at step 5. Text position does not decide visibility.
>
> **Repair:** write `HAVING SUM(qty) >= 2`. Read a query starting at `FROM`, then follow the logical order.

#### `ORDER BY` with `LIMIT`

A table is a bag of rows: duplicates are possible and no order is promised. `ORDER BY` adds order as an explicit property. `LIMIT n` keeps the first `n` rows *of whatever sequence it receives*. Without `ORDER BY`, no particular sequence has been requested.

#### Misconception 2: "`LIMIT` without `ORDER BY` returns the earliest inserted rows"

> [!question] Predict  
> What do the three `SELECT` statements return?
>
> 
>
```sql
DROP TABLE IF EXISTS queue;
CREATE TABLE queue (id integer PRIMARY KEY, label text);
INSERT INTO queue VALUES (1,'first'), (2,'second'), (3,'third');

SELECT * FROM queue LIMIT 1;
UPDATE queue SET label = 'first, edited' WHERE id = 1;
SELECT * FROM queue LIMIT 1;
SELECT * FROM queue ORDER BY id LIMIT 1;
```

> [!check]- Answer & Why  
> On a fresh PostgreSQL table you will typically see id **1**, then id **2**, then id **1**. Only the third answer is guaranteed.
>
> **Refute:** row 1 is still the earliest inserted, yet the second query usually skips it. PostgreSQL stores an updated row as a new copy, often at a different position. A simple read that goes through the table's storage then meets row 2 first.
>
> **Repair:** state the order you mean with `ORDER BY`. If you mean "earliest inserted", the table needs a column that records it, and you must sort by that column. Here we assume `id` was assigned in insertion order.

#### Ties and NULLs

A **tie** is two rows with equal sort values. Their relative order is unspecified. `ORDER BY seller LIMIT 1` must return an Ana row, but Ana has three, and any of them is a correct answer. Add a **tiebreaker**, a further sort column that separates the tied rows: `ORDER BY seller, id`. A primary key works well because it is unique.

NULL needs care too. PostgreSQL places NULLs last in ascending order and **first** in descending order. So `ORDER BY score DESC LIMIT 1` can return a row whose score is NULL. Write `ORDER BY score DESC NULLS LAST` if you want the largest known score.

#### Boundary conditions

- **Logical order is not the physical plan.** The **physical plan** is the sequence of operations the database really performs. It may filter rows while reading them, or stop early if the rows are already stored in a useful sorted structure. It must still give a result that the logical order allows.
- **Unspecified stays unspecified.** With ties, or with no `ORDER BY`, different plans may return different valid rows.
- **`GROUP BY` aliases bend the model.** PostgreSQL permits them as a convenience. If a name is both an input column and an output alias, `GROUP BY` uses the input column, while `ORDER BY` uses the output alias.
- **`ORDER BY` can reach an unselected column.** `SELECT seller FROM sales ORDER BY qty` is legal. With `DISTINCT` it is rejected: one output row may stand for several input rows with different `qty` values, so there is no single value to sort by.
- **Other databases differ.** Alias rules and NULL placement vary between products. The table above describes PostgreSQL.
- **Set operations.** This pipeline describes one `SELECT`. With `UNION` and its relatives, a final `ORDER BY` and `LIMIT` apply to the combined result.

### Contrasting Cases

#### Filter rows or filter groups?

Both queries group by `seller, item` and look for the number 3.

|  | `WHERE status = 'paid' AND qty >= 3` | `WHERE status = 'paid'` with `HAVING SUM(qty) >= 3` |
| --- | --- | --- |
| what is tested | each sale | each group total |
| Ana, mug (sales of 2 and 1) | absent, both rows are too small | present, total 3 |
| groups returned | 3 | 4 |

#### Is the result determined?

| query ending | determined? | reason |
| --- | --- | --- |
| `ORDER BY qty DESC LIMIT 2` | yes, for this data | the top two values, 6 and 5, are each unique |
| `LIMIT 2` | no | any 2 of the 9 rows are allowed |
| `ORDER BY seller LIMIT 2` (non-example) | no | it has `ORDER BY`, but three Ana rows tie for two places |
| `ORDER BY seller, id LIMIT 2` | yes | the unique `id` breaks every tie |

The third row is the important one. Having an `ORDER BY` is not enough. The order must settle which rows cross the `LIMIT` cut and in what sequence.

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Write the eight logical steps from memory. Then explain why `ORDER BY` can use an output alias but `WHERE` cannot.

> [!check]- Answer & Why  
> `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`.
>
> Output aliases are created at `SELECT`. `ORDER BY` comes later, so the name exists. `WHERE` comes earlier, so it does not.

> [!question] 2. Discrimination  
> For PostgreSQL, label each query **error**, **determined** or **not determined**, and say why.
>
> - (a) `SELECT seller, qty AS n FROM sales WHERE n > 2;`
> - (b) `SELECT id, qty AS n FROM sales ORDER BY n DESC, id LIMIT 3;`
> - (c) `SELECT id FROM sales WHERE status = 'paid' LIMIT 3;`
> - (d) `SELECT DISTINCT seller FROM sales ORDER BY id;`

> [!check]- Answer & Why
>
> - (a) **Error.** `WHERE` runs before the alias `n` exists. Use `qty > 2`.
> - (b) **Determined.** The alias is legal in `ORDER BY`, and `id` breaks ties. The rows are ids 9, 4, 5.
> - (c) **Not determined.** `WHERE` chooses which rows qualify but promises no order among them.
> - (d) **Error.** After `DISTINCT`, one `Ana` row stands for ids 1, 2 and 3, so there is no single `id` to sort by.

> [!question] 3. Write it yourself  
> Write a query returning the two sellers with the most paid units. The answer must be fully determined. Then give its result.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT seller, SUM(qty) AS units
FROM sales
WHERE status = 'paid'
GROUP BY seller
ORDER BY units DESC, seller
LIMIT 2;
```
>
> Result: `(Cai, 8)`, `(Ana, 6)`.
>
> Ana and Ben tie at 6. The tiebreaker `seller` chooses Ana alphabetically. That is a rule you picked, not a sign that Ana sold more. Without it, either Ana or Ben could appear.

> [!question] 4. Novel transfer  
> A library has these tables.
>
> `members`: (1, Dee), (2, Eli), (3, Fay), with columns `id, name`.
>
> `loans`: (10, 1, returned), (11, 1, returned), (12, 2, lost), with columns `id, member_id, state`.
>
> 
>
```sql
SELECT m.name, COUNT(l.id) AS returned
FROM members AS m
LEFT JOIN loans AS l
  ON l.member_id = m.id AND l.state = 'returned'
GROUP BY m.id, m.name
ORDER BY returned, m.name
LIMIT 2;
```
>
> (a) What is the result? (b) What changes if `l.state = 'returned'` moves to a `WHERE` clause?

> [!check]- Answer & Why  
> (a) `(Eli, 0)`, `(Fay, 0)`. The `FROM` step keeps every member. Eli and Fay have no matching returned loan, so they are NULL-padded, and `COUNT(l.id)` ignores the NULL. Ascending order puts the zeros first.
>
> (b) Only `(Dee, 2)` remains. With just `l.member_id = m.id` in `ON`, `FROM` produces Dee twice, Eli once with a lost loan, and Fay NULL-padded. `WHERE` then removes Eli's row (FALSE) and Fay's row (UNKNOWN). Their groups never form. `LIMIT 2` cannot restore them.

> [!question] 5. Spiral link: sets, bags and sequences  
> In the worked example, where is the intermediate result a bag with duplicates, where is it duplicate-free, and where does it become a sequence?

> [!check]- Answer & Why  
> After `SELECT` it is a bag, with `(Ana, 3)` twice. After `DISTINCT` it is duplicate-free, like a set. After `ORDER BY` it is a sequence, because order has been added as an explicit property. `LIMIT` keeps a prefix, meaning the first part of that sequence.
>
> Removing duplicates does not sort anything. `DISTINCT` and `ORDER BY` do separate jobs.

### Retention Anchors

**Primitives**

- **Logical order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`.
- **Alias visibility:** a name can be used only once it exists.
- **`ORDER BY` with `LIMIT`:** sort first, then cut.

**Causal edges**

- `SELECT` creates output aliases, so `WHERE` and `HAVING` cannot see them in PostgreSQL.
- `WHERE` runs before grouping, so it changes what goes into each aggregate.
- `DISTINCT` compares output rows, so it follows `SELECT`.
- Ties at the `LIMIT` cut make the result unspecified, so add a unique tiebreaker.

**Refuted misconceptions**

- ~~Clauses execute in written order.~~ Start reading at `FROM`.
- ~~`LIMIT` alone returns the earliest inserted rows.~~ It promises no particular rows.

**Boundary:** this order defines what result is allowed. The database may do the physical work in a different order.
