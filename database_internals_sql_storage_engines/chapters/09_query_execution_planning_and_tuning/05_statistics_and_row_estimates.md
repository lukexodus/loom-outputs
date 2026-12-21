## Statistics and Row Estimates

### Advance Organizer

**Where you are.** In ch05.it06 you chose an *access path*, meaning the way PostgreSQL fetches rows (sequential scan, index scan or bitmap scan). The best choice depends on the fraction of rows that match. From ch01.it07, `GROUP BY` with `count(*)` tells you exactly how many rows hold each value.

**The problem.** PostgreSQL must choose an access path *before* it runs your query, so it has to guess how many rows will match. The part of PostgreSQL that makes this choice is called the **planner**. Its guess is the **row estimate**.

**What you will be able to do.** Reproduce that guess with multiplication, then build data that makes it wrong.

> [!question] Entry Prediction  
> A table holds 10,000 cars. 20% are make `Toyota`. 10% are model `Corolla`. Every Corolla is a Toyota.
>
> Before running `WHERE make = 'Toyota' AND model = 'Corolla'`, what row estimate do you think PostgreSQL prints: **1,000**, **200** or **10,000**? Write down your choice and your reason.

> [!check]- Answer & Why  
> **200.** The planner stores a separate fraction for each column and multiplies them: $10{,}000 \times 0.2 \times 0.1 = 200$. It does not know that Corolla implies Toyota. The true count is 1,000.

### Concrete-to-Abstract Model

#### Step 1: Build the case

Run this in your disposable database.

```sql
DROP TABLE IF EXISTS cars;
-- "off" stops automatic statistics refresh, so the experiment holds still
CREATE TABLE cars (id int, make text, model text)
  WITH (autovacuum_enabled = off);

-- generate_series makes one row per number g; % is the remainder
-- ARRAY[...][n] picks the n-th item, counting from 1
INSERT INTO cars
SELECT g,
  (ARRAY['Toyota','Honda','Ford','Kia','Mazda'])[(g % 10) / 2 + 1],
  (ARRAY['Corolla','Camry','Civic','Accord','Focus',
         'Ranger','Rio','Sportage','Mazda3','CX-5'])[g % 10 + 1]
FROM generate_series(1, 10000) AS g;

ANALYZE cars;
```

Each make gets 2,000 rows and two models. Each model gets 1,000 rows.

#### Step 2: See what `ANALYZE` saved

The `ANALYZE` command reads a **sample** (a random subset) of the table and saves a summary of it. This summary is called the table's **statistics**. It is not the same thing as `EXPLAIN ANALYZE`, which runs a query.

```sql
SELECT reltuples FROM pg_class WHERE relname = 'cars';

SELECT attname, null_frac, n_distinct, most_common_vals, most_common_freqs
FROM pg_stats
WHERE tablename = 'cars' AND attname IN ('make', 'model');
```

`pg_class` is PostgreSQL's list of tables, and `pg_stats` is a readable view of the column statistics. You should see `reltuples` = 10000 (the saved row count) and the following. The order of values inside the braces may differ.

| attname | null_frac | n_distinct | most_common_vals | most_common_freqs |
| --- | --- | --- | --- | --- |
| make | 0 | 5 | {Ford,Honda,Kia,Mazda,Toyota} | {0.2,0.2,0.2,0.2,0.2} |
| model | 0 | 10 | {Accord,Camry,…} | {0.1,0.1,…} |

- `null_frac` is the fraction of rows that are NULL.
- `n_distinct` is the estimated number of different values. A negative number means a ratio to the row count instead (`-1` means every row differs).
- `most_common_vals` and `most_common_freqs` pair each frequent value with its fraction of the rows.

Notice that every entry describes **one column**. Nothing here records which model goes with which make.

#### Step 3: Follow the flow

```mermaid
flowchart LR
  W["INSERT / UPDATE / DELETE"] --> T["Table pages: current rows"]
  T -- "ANALYZE reads a sample" --> S["Saved statistics: row count and per-column fractions"]
  Q["Your WHERE clause"] --> P["Planner multiplies fractions"]
  S --> P
  T -- "current number of pages" --> P
  P --> E["Row estimate"]
  E --> A["Access path choice"]
```

Writes change the table. There is no arrow from writes directly to the saved statistics.

#### Step 4: Name the rule

A **selectivity estimate** is the planner's guess of the fraction of rows that pass a condition. To combine two conditions joined by `AND`, PostgreSQL by default uses the **independence assumption**: passing one condition tells you nothing about passing the other. So it multiplies:

$$
\text{estimated rows} = N \times s_1 \times s_2
$$

Here $N$ is the estimated table size, and $s_1$ and $s_2$ are the selectivity estimates.

**Independence model vs. reality (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 250" width="100%" role="img" aria-label="Independence model versus real data (svg_diagram)">  
<title>Independence model versus real data (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="30" y="24">Planner: conditions are unrelated</text>  
<rect x="30" y="40" width="32" height="160" fill="`#4c6ef5`" fill-opacity="0.35" />  
<rect x="30" y="40" width="160" height="16" fill="`#f59f00`" fill-opacity="0.35" />  
<rect x="30" y="40" width="32" height="16" fill="`#e8590c`" />  
<rect x="30" y="40" width="160" height="160" fill="none" stroke="currentColor" />  
<text x="196" y="53">Corolla 10%</text>  
<text x="30" y="217">Toyota 20%</text>  
<text x="30" y="238">overlap: 20% × 10% = 2% = 200 rows</text>  
<text x="320" y="24">Real data: Corolla is inside Toyota</text>  
<rect x="320" y="40" width="32" height="160" fill="`#4c6ef5`" fill-opacity="0.35" />  
<rect x="320" y="40" width="32" height="80" fill="`#e8590c`" />  
<rect x="320" y="40" width="160" height="160" fill="none" stroke="currentColor" />  
<text x="360" y="85">Corolla</text>  
<text x="360" y="165">Camry</text>  
<text x="320" y="217">Toyota 20%</text>  
<text x="320" y="238">half the strip = 10% = 1,000 rows</text>  
</g>  
</svg>

**Invariant:** the estimate is calculated from a saved summary (plus the table's current size in pages). The planner does not count your matching rows.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `Toyota` AND `Corolla`

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Get $N$ | 10,000 | Fractions need a total to become rows. |
| 2 | Look up `Toyota` | $s_1 = 0.2$ | It is in the common-values list. |
| 3 | Look up `Corolla` | $s_2 = 0.1$ | Same method, other column. |
| 4 | Multiply | $10{,}000 \times 0.2 \times 0.1 = 200$ | Independence assumption. |

Now check it. `EXPLAIN` shows the chosen plan **without running the query**. Read only `rows=` for now.

```sql
EXPLAIN SELECT * FROM cars WHERE make = 'Toyota' AND model = 'Corolla';
-- Seq Scan on cars  (… rows=200 …)

SELECT count(*) FROM cars WHERE make = 'Toyota' AND model = 'Corolla';
-- 1000
```

The estimate is 5 times too low. All Corollas pass the Toyota test, so the true fraction is $0.1 \times 1 = 0.1$, not $0.1 \times 0.2$.

As a control, filter on `make = 'Toyota'` alone. The estimate is 2,000, which is correct. The error comes from **combining** the columns.

Why it matters: an index path that looks good for 200 rows can require many more random heap fetches when 1,000 rows arrive.

> [!question] Faded step 1: you finish it  
> For `make = 'Honda' AND model = 'Corolla'`, fill in: $s_1 =$ ___, $s_2 =$ ___, estimated rows = ___, true count = ___.

> [!check]- Answer & Why  
> $s_1 = 0.2$, $s_2 = 0.1$, estimate **200**, true count **0**. The planner sees the same two fractions as for Toyota, so it produces the same number. It has no saved fact saying that this pair never occurs.

#### One more rule: a value that is not in the list

For an equality test on a value missing from the common list, PostgreSQL shares the leftover fraction among the unlisted values:

$$
s = \frac{1 - \text{null\_frac} - \text{sum of listed fractions}}{\text{n\_distinct} - \text{number of listed values}}
$$

The result is also capped at the smallest listed fraction. If the list covers everything, the leftover is 0. A scan's row estimate never goes below **1**.

> [!question] Faded step 2: predict, then run  
> You add 10,000 cars of a new make and do **not** run `ANALYZE`:
>
> 
>
```sql
INSERT INTO cars
SELECT g, 'Tesla', 'Model 3' FROM generate_series(10001, 20000) AS g;
EXPLAIN SELECT * FROM cars WHERE make = 'Tesla';
```
>
> What is `rows=`? What will it be after `ANALYZE cars;`?

> [!check]- Answer & Why  
> Before: **rows=1**, although 10,000 rows match. The saved list has five makes whose fractions add to 1, so nothing is left for `Tesla`.
>
> After: **rows=10000**. The new statistics give `Tesla` a fraction of 0.5 out of 20,000 rows. The result is exact here because `ANALYZE` can read the whole of a table this small.
>
> A subtlety: before `ANALYZE`, the planner does notice that the table has more pages, so it scales up $N$ to about 20,000. The *fractions* stay old. A `Toyota` estimate would be about 4,000, although only 2,000 Toyotas exist.

#### Misconception repair

**"The planner counts matching rows before choosing a plan."** It does not. Faded step 1 estimated 200 rows for a combination with zero rows. Counting matches would mean doing much of the query's work before deciding how to do it.

**"Statistics update instantly after each write."** They do not. They are refreshed by `ANALYZE`, run either by you or by **autovacuum**, PostgreSQL's background maintenance service. With default settings, autovacuum analyzes a table after changes exceed about 50 rows plus 10% of the table, and only when it next gets to that table. We switched it off for `cars` only to make the delay visible.

#### Boundary: the sample

With default settings, `ANALYZE` samples about 30,000 rows. Smaller tables are read completely. In a 10-million-row table, a value held by 20 rows would appear in the sample only $30{,}000 \times 20 / 10{,}000{,}000 = 0.06$ times on average, so it is usually missed. Fractions from large tables are approximations and can shift between `ANALYZE` runs.

### Exit Check (Production & Transfer)

> [!question] 1. Build a broken estimate  
> Without copying the car script, create 10,000 rows with two columns so that a two-condition filter is estimated **10 times too low**. State the estimate and true count before running it, and explain the cause.

> [!check]- Answer & Why  
> One solution is two identical columns with 10 equally common values:
>
> 
>
```sql
CREATE TABLE twins (a int, b int);
INSERT INTO twins
SELECT g % 10, g % 10 FROM generate_series(1, 10000) AS g;
ANALYZE twins;
EXPLAIN SELECT * FROM twins WHERE a = 3 AND b = 3;  -- rows=100
SELECT count(*) FROM twins WHERE a = 3 AND b = 3;   -- 1000
```
>
> The planner computes $10{,}000 \times 0.1 \times 0.1 = 100$. But every row with `a = 3` also has `b = 3`, so the second condition removes nothing. Any design with a true-to-estimated ratio of 10 is valid.

> [!question] 2. Which problem does `ANALYZE` fix?  
> **Case X:** a bulk load has just added a new `status` value to many rows. Autovacuum has not visited yet, and the estimate for that status is 1.
>
> **Case Y:** `shipments` has 20,000 rows and was just analyzed. `region = 'North'` covers 0.25 of rows and `depot = 'N-7'` covers 0.04. Every `N-7` shipment is in `North`.
>
> Calculate Y's estimate and true count for both conditions together. Then say which case `ANALYZE` fixes, and why.

> [!check]- Answer & Why  
> Y's estimate is $20{,}000 \times 0.25 \times 0.04 = 200$. Its true count is $20{,}000 \times 0.04 = 800$, so it is 4 times too low.
>
> `ANALYZE` fixes **X** because the cause is an old summary that lacks the new value. It does **not** fix **Y**. The column fractions there are already correct. The error is in multiplying them, and running a plain `ANALYZE` again only refreshes the same per-column facts.

### Retention Anchors

**Core primitives**

- **`ANALYZE` sample statistics:** a saved summary of row count and per-column value patterns.
- **Selectivity estimate:** the guessed fraction of rows passing a condition.
- **Independence assumption:** combine `AND` conditions by multiplying their fractions.

**Causal edges**

- Sample → statistics → row estimate → access path choice.
- Writes without a fresh `ANALYZE` → old fractions → possibly wrong estimates.
- Related columns + multiplication → estimates that are too low (`Toyota`, `Corolla`) or too high (`Honda`, `Corolla`).

**Boundary conditions**

- The multiplication here describes separate columns in one table with default statistics.
- The lookup rules here are for equality. Range conditions such as `price < 500` also use saved value boundaries, called a **histogram**.
- Fresh statistics can still be wrong, because of sampling or related columns.
- The `correlation` column in `pg_stats` compares a column's order with the physical row order. It does **not** measure how two columns relate.
