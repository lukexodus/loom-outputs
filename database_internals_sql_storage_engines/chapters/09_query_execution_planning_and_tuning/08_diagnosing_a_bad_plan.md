## Diagnosing a Bad Plan

### Advance Organizer

**Goal.** From a plan's evidence alone, state a **testable hypothesis** for why a query is slow. A hypothesis is testable when some observation could prove it wrong. Fixing the query comes in the next unit.

**When to use this.** You have a slow query and its `EXPLAIN (ANALYZE, BUFFERS)` output.

**Two refreshers.**

- **Reading a plan (ch09.it07):** a plan is a tree of operators, where children feed rows to parents and each node reports estimates, measurements and page accesses.
- **Special indexes (ch05.it05):** covering indexes carry extra columns, partial indexes hold only rows matching a condition, and expression indexes store a computed value such as `lower(email)`.

**Words you will use.**

| Term | Plain meaning |
| --- | --- |
| Node | One operator in the plan |
| Leaf | A node with no children, usually one that reads a table or index |
| `rows=` (first) | The planner's guess, made before running |
| `rows=` (after `actual`) | What happened, **averaged per loop** |
| `loops` | How many times the node ran |
| `cost` | The planner's score in arbitrary units, not milliseconds |
| Self time | A node's `time × loops` minus the same figure for each child |

**Three new ideas.**

1. **First large misestimate:** the lowest node whose row guess is badly wrong while its children's guesses are about right (or it has no children). This is where the error *starts*.
2. **Index-unusable predicate:** a condition written so that an index's sorted order cannot be used to jump to the matching entries.
3. **Wasted work:** effort that does not end up in the result, such as rows read and then thrown away, or a **spill** (temporary data written to disk because it exceeded the operation's memory budget).

> [!question] Entry Prediction  
> This plan is shortened. The query takes about 450 ms.
>
> 
>
```text
Sort          (rows=800) (actual time=445..450 rows=40000 loops=1)
  Nested Loop (rows=800) (actual time=0.06..425 rows=40000 loops=1)
    Seq Scan on customers (rows=40) (actual time=0.02..18 rows=2000 loops=1)
    Index Scan on orders  (rows=20) (actual time=0.015..0.2 rows=20 loops=2000)
```
>
> The `Sort` shows the largest time, 450 ms. Is that where the problem starts? Would an index on `customers` fix it? Commit to an answer before opening.

> [!check]- Answer & Why  
> **No to both, on this evidence.**
>
> - A parent's time **includes** its children's time. The `Sort` itself used only about $450 - 425 = 25$ ms.
> - The inner `Index Scan` used $0.2 \times 2000 = 400$ ms. It already uses an index.
> - The row guess first goes wrong at the `customers` scan: 40 guessed, 2,000 actual. That scan takes only 18 ms, so making it faster could save at most about 18 ms if the rest of the plan stayed the same.
>
> The node where time is **spent** and the node where the error **starts** can be different.

---

### Conceptual Why + Worked Example

#### Why work from the bottom up

The planner chooses a plan **before** it sees any real rows. It guesses how many rows each node will produce, then picks the cheapest operators for those guesses.

Each parent's guess is built from its children's guesses. One wrong number near the bottom therefore travels upward and can lead to a poor operator choice higher up. Correcting your attention to the top node treats the symptom.

#### The procedure

| Step | Question | Why this step |
| --- | --- | --- |
| 1. Time | Which nodes have the most self time? | Shows what is worth explaining |
| 2. Origin | Going leaves to root, where do guess and actual first separate badly? | Separates the source from inherited errors |
| 3. Waste | Any large removed-row counts, spills, or unusable predicates? | Some slow plans have accurate guesses |
| 4. Stake | Did the finding change a plan choice or resource use? | A wrong number can be harmless |
| 5. Hypothesis | What cause explains the evidence, and what would disprove it? | Turns a hunch into something checkable |

To size an error, divide the larger row count by the smaller (treat 0 as 1):

$$
\text{error factor}=\frac{\max(\text{estimated},\text{actual})}{\min(\text{estimated},\text{actual})}
$$

As a rule of thumb, look closely at factors of 10 or more. This is a reading habit, not a PostgreSQL setting.

#### Build the case yourself

Run this in a **disposable** database. It drops any existing `orders` and `customers` tables.

`generate_series(1, n)` produces the integers 1 to n. `g % 50` is the remainder after dividing `g` by 50. `CASE` picks a value depending on a condition.

```sql
DROP TABLE IF EXISTS orders, customers;

CREATE TABLE customers (
  id      bigint PRIMARY KEY,
  name    text NOT NULL,
  city    text NOT NULL,
  country text NOT NULL
);
INSERT INTO customers
SELECT g, 'customer-' || g,
       CASE WHEN g % 50 = 0 THEN 'Singapore' ELSE 'Elsewhere' END,
       CASE WHEN g % 50 = 0 THEN 'SG' ELSE 'XX' END
FROM generate_series(1, 100000) AS g;

CREATE TABLE orders (
  id          bigint PRIMARY KEY,
  customer_id bigint NOT NULL REFERENCES customers,
  total       numeric(10,2) NOT NULL,
  created_at  timestamp NOT NULL
);
INSERT INTO orders
SELECT g, 1 + (g % 100000), (g % 5000) / 10.0,
       timestamp '2026-01-01' + (g % 350) * interval '1 day'
FROM generate_series(1, 2000000) AS g;

CREATE INDEX ON orders (customer_id);
CREATE INDEX ON orders (created_at);
ANALYZE;  -- collect the sample statistics the planner guesses from

SET max_parallel_workers_per_gather = 0;  -- one process, easier to read

EXPLAIN (ANALYZE, BUFFERS)
SELECT c.name, o.id, o.total
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.city = 'Singapore' AND c.country = 'SG'
ORDER BY o.total DESC;
```

The plan below is **constructed for teaching**, with rounded numbers. Your timings, page counts and possibly some operators will differ. Diagnose what your own output shows.

```text
Sort  (cost=5826.57..5828.57 rows=800 width=30) (actual time=445.000..450.000 rows=40000 loops=1)
  Sort Key: o.total DESC
  Sort Method: quicksort  Memory: 3712kB
  Buffers: shared hit=13000 read=34000
  ->  Nested Loop  (cost=0.43..5788.00 rows=800 width=30) (actual time=0.060..425.000 rows=40000 loops=1)
        Buffers: shared hit=13000 read=34000
        ->  Seq Scan on customers c  (cost=0.00..2500.00 rows=40 width=22) (actual time=0.020..18.000 rows=2000 loops=1)
              Filter: ((city = 'Singapore'::text) AND (country = 'SG'::text))
              Rows Removed by Filter: 98000
              Buffers: shared hit=1000
        ->  Index Scan using orders_customer_id_idx on orders o  (cost=0.43..82.00 rows=20 width=24) (actual time=0.015..0.200 rows=20 loops=2000)
              Index Cond: (customer_id = c.id)
              Buffers: shared hit=12000 read=34000
Execution Time: 452.000 ms
```

#### Step 1: find the time

| Node | Calculation | Self time |
| --- | --- | --- |
| Seq Scan on `customers` | $18 \times 1$ | 18 ms |
| Index Scan on `orders` | $0.2 \times 2000$ | **400 ms** |
| Nested Loop | $425 - 18 - 400$ | 7 ms |
| Sort | $450 - 425$ | 25 ms |

*Why:* about 88% of the 452 ms is in the repeated inner lookup. Your explanation must account for that.

#### Step 2: find where the guess first fails

- `customers` scan: 40 guessed, 2,000 actual. **Factor 50.**
- `orders` index scan: 20 guessed, 20 actual per loop. Accurate.
- Nested Loop and Sort: 800 guessed, 40,000 actual. Factor 50, **inherited**.

```mermaid
flowchart BT
    A["Seq Scan on customers<br/>guess 40, actual 2,000<br/>ORIGIN of the error"] -->|"2,000 rows, not 40"| C["Nested Loop<br/>guess 800, actual 40,000<br/>inherited error"]
    B["Index Scan on orders<br/>guess 20, actual 20 per loop<br/>runs 2,000 times"] -->|"20 rows per loop"| C
    C -->|"40,000 rows, not 800"| D["Sort<br/>guess 800, actual 40,000<br/>inherited error"]
```

#### Step 3: look for waste

The scan discarded 98,000 of 100,000 rows. That is real waste, but it sits inside an 18 ms node. There is no spill (`quicksort Memory`), and the join condition appears as `Index Cond`, so the index is being used.

> **Misconception: "Adding an index fixes every slow query."** The node with 400 ms of self time already uses an index. An index on `city` could reduce the 18 ms scan, but nothing in this plan shows that it would correct the belief that only 40 customers match.

#### Step 4: did the error matter?

Very likely. A nested loop with an inner index lookup is cheap for 40 outer rows. It was run 2,000 times instead. With an accurate count, the planner might well have preferred another join, such as a hash join. The plan alone cannot show that another join would be **faster**, so keep that part tentative.

#### Step 5: state the hypothesis

Why 40? The planner treats the two conditions as independent. Each matches 2% of customers:

$$
100000 \times 0.02 \times 0.02 = 40
$$

But every Singapore city row is also an `SG` country row, so the second condition removes nothing.

> **Claim:** the planner multiplies the fractions for `city` and `country` as if unrelated, so it expects 40 customers instead of 2,000 and picks a nested loop that repeats the order lookup far more often than expected.  
> **Evidence:** 40 vs 2,000 at the leaf; `loops=2000`; 400 of 452 ms in the inner scan.  
> **Test:** count each condition alone and both together.

```sql
SELECT count(*) FROM customers WHERE city = 'Singapore';
SELECT count(*) FROM customers WHERE country = 'SG';
SELECT count(*) FROM customers WHERE city = 'Singapore' AND country = 'SG';
```

All three should return 2,000. The claim would be **wrong** if the combined count were close to $100000 \times$ (first fraction) $\times$ (second fraction), because the conditions would then behave independently and something else, such as out-of-date statistics, would need to explain the 40.

---

### Faded Example

A different query on the same data:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total FROM orders
WHERE date(created_at) = DATE '2026-12-01'
ORDER BY total DESC;
```

`date(...)` cuts a timestamp down to its calendar day. The constructed plan:

```text
Sort  (cost=45364..45389 rows=10000 width=14) (actual time=212.000..212.600 rows=5714 loops=1)
  Sort Key: total DESC
  Sort Method: quicksort  Memory: 460kB
  ->  Seq Scan on orders  (cost=0.00..44700.00 rows=10000 width=14) (actual time=0.030..210.000 rows=5714 loops=1)
        Filter: (date(created_at) = '2026-12-01'::date)
        Rows Removed by Filter: 1994286
        Buffers: shared hit=200 read=14500
Execution Time: 213.000 ms
```

> [!question] Fill the missing steps  
> **Step 1 (done for you).** Self time: Seq Scan 210 ms, Sort 2.6 ms. Explain the scan.
>
> **Step 2.** Error factor at the leaf: ______. Is it large by our rule of thumb?
>
> **Step 3.** Fraction of rows read and then discarded: ______.
>
> **Step 4.** There is an index on `created_at`. Why can it not serve this filter?
>
> **Step 5.** Write a claim, its evidence, and a test that could disprove it.

> [!check]- Answer & Why  
> **Step 2.** $10000 / 5714 \approx 1.75$. Not large. A plan can be slow with a reasonable guess. (With no statistics for this computed value, the planner falls back on a default fraction of 0.5%, giving 10,000.)
>
> **Step 3.** $1994286 / 2000000 \approx 99.7\%$.
>
> **Step 4.** The index is sorted by the stored value of `created_at`. The filter asks about `date(created_at)`, a computed value that this index does not store. PostgreSQL does not work backwards from the function to a range of timestamps here, so it computes the function for every row.
>
> **Step 5.**
>
> - **Claim:** wrapping the column in `date()` makes the predicate unusable by the `created_at` index, forcing a read of all 2,000,000 rows to keep about 0.3%.
> - **Evidence:** the condition is under `Filter`, not `Index Cond`; 1,994,286 rows removed; nearly all time is in this scan.
> - **Test:** list the indexes with `\d orders` in psql. The claim would be wrong if an expression index on `date(created_at)` existed and was valid for this filter, because the predicate would then be usable and the cause would lie elsewhere.
>
> Adding **another** plain index on `created_at` would repeat the one that already exists.

#### Recognising unusable predicates

| Filter | Index on | Why the index order does not help |
| --- | --- | --- |
| `date(created_at) = …` | `created_at` | Function applied to the column |
| `total * 1.12 > 1000` | `total` | Arithmetic applied to the column |
| `name LIKE '%son'` | `name` | No known starting characters |
| `status = 'open'` | partial index `WHERE status = 'closed'` | Needed rows are not in the index |
| `city = 'Lyon'` | `(country, city)` | Leading column is missing, so there is no single narrow range |

The last row has an exception: PostgreSQL 18 and later can sometimes "skip" through such an index, mainly when the leading column has few different values.

**Usable does not mean chosen (ch05.it06).** If a condition matches most of a table, a sequential scan can be cheaper than many random heap fetches. A `Filter` line on a `Seq Scan` therefore does **not** prove the predicate is unusable. Check how the condition is written, which indexes exist, and what fraction matches.

---

### Boundary Conditions & Failure Modes

**When a row gap is not a problem**

- **Early stopping.** `Limit`, `EXISTS` and some merge joins can stop before a child has produced all its rows. A low actual count then says nothing bad about the guess.
- **Harmless error.** Guessing 2 rows and getting 30 is a factor of 15, but if the node runs once and feeds a cheap step, little changes. A misestimate matters when it changes **plan choice or resource use**.
- **Never run.** A node marked `(never executed)` has no actual count to compare.

**Where the arithmetic misleads**

- **Loops.** Compare guess to actual **per loop**, but multiply by `loops` for totals. `Rows Removed by Filter` is also a per-loop average.
- **Rounding and versions.** Older versions round per-loop rows to whole numbers. PostgreSQL 18 and later show decimals such as `rows=20.00`.
- **Parallel plans.** `loops` then counts worker executions, so simple subtraction can mislead. This unit's traces have parallelism off.
- **Cache state.** `read` means the page was not in PostgreSQL's buffers, though it may have come from the operating system's page cache. A second run can be much faster.

**Reading spills**

| Plan line | Meaning |
| --- | --- |
| `Sort Method: external merge Disk: …` | The sort used temporary files |
| `Batches:` greater than 1 on a `Hash` node | The hash join was split into batches |
| `Disk Usage:` on a `HashAggregate` | Grouping exceeded its memory budget |
| `temp read=… written=…` | Temporary pages were transferred |

A spill can happen even when row guesses are perfect. The data may simply exceed the budget.

**Safety.** `EXPLAIN ANALYZE` **really runs** the statement. Wrap `INSERT`, `UPDATE` or `DELETE` in `BEGIN` … `ROLLBACK`, on a database you can afford to reset.

---

### Exit Check (Unassisted Problem & Transfer)

Attempt both without looking back. Cost fields are omitted to save space.

> [!question] Unassisted problem: the support queue
>
> 
>
```text
Sort  (rows=1500) (actual time=1700.000..1900.000 rows=150000 loops=1)
  Sort Key: m.sent_at
  Sort Method: external merge  Disk: 42000kB
  ->  Nested Loop  (rows=1500) (actual time=0.100..1340.000 rows=150000 loops=1)
        ->  Seq Scan on tickets t  (rows=50) (actual time=0.020..60.000 rows=5000 loops=1)
              Filter: ((status = 'escalated'::text) AND (priority = 'urgent'::text))
              Rows Removed by Filter: 495000
        ->  Index Scan using messages_ticket_id_idx on messages m  (rows=30) (actual time=0.010..0.250 rows=30 loops=5000)
              Index Cond: (ticket_id = t.id)
Execution Time: 1912.000 ms
```
>
> 1. Compute each node's self time.
> 2. Name the origin of the misestimate and its error factor.
> 3. List the wasted work.
> 4. A teammate says, "The Sort shows 1900 ms, so it is the root cause." Reply.
> 5. Write a claim, evidence and test.

> [!check]- Answer & Why  
> **1.** Seq Scan 60 ms. Index Scan $0.25 \times 5000 = 1250$ ms. Nested Loop $1340 - 60 - 1250 = 30$ ms. Sort $1900 - 1340 = 560$ ms.
>
> **2.** The `tickets` scan: 50 guessed, 5,000 actual, factor **100**. The inner scan's per-loop guess is exact, and the join and sort inherit the error.
>
> **3.** 495,000 rows removed (99% of the table, but only 60 ms). A spill of 42,000 kB, written out and read back.
>
> **4.** 1900 ms includes everything below the `Sort`. Its own share is 560 ms, which is worth noting, but the largest share is 1250 ms in the repeated lookup, and the row error starts at the bottom. The spill is a **second finding**. This evidence does not show that the misestimate caused it: 150,000 rows need the same sorting whatever was guessed.
>
> **5.**
>
> - **Claim:** `status` and `priority` are related but treated as independent, so the planner expects 50 tickets, gets 5,000, and chooses a nested loop that runs the message lookup 100 times more often than expected.
> - **Evidence:** 50 vs 5,000; `loops=5000`; 1250 of 1912 ms in the inner scan.
> - **Test:** count `status` alone, `priority` alone, then both. Independence predicts $500000 \times f_{status} \times f_{priority}$, where each $f$ is a matching fraction. The claim is supported if this is near 50 while the combined count is near 5,000. It is rejected if the product is near 5,000, which would point instead to the planner's statistics not matching the current data.

> [!question] Transfer: two alarms, are they real?  
> **Case A.** `sales` has an index on `sold_on`. A teammate says the planner is broken because it ignores it.
>
> 
>
```text
HashAggregate  (rows=12) (actual time=880.000..880.004 rows=12 loops=1)
  Group Key: branch_id
  Batches: 1  Memory Usage: 24kB
  ->  Seq Scan on sales  (rows=2970000) (actual time=0.020..420.000 rows=2976000 loops=1)
        Filter: (sold_on >= '2026-01-01'::date)
        Rows Removed by Filter: 24000
```
>
> **Case B.** A teammate reports an 80,000-fold misestimate.
>
> 
>
```text
Limit  (rows=10) (actual time=0.030..0.060 rows=10 loops=1)
  ->  Index Scan using posts_created_at_idx on posts  (rows=800000) (actual time=0.028..0.055 rows=10 loops=1)
```
>
> For each case, give a verdict and the evidence for it.

> [!check]- Answer & Why  
> **Case A: the alarm is not supported.** The guess is accurate. The filter compares the plain column, so it is usable in form. But 2,976,000 of 3,000,000 rows match (99.2%), so fetching nearly everything through the index is unlikely to beat reading the table in order. Waste is under 1%, and there is no spill. The hypothesis is that the time comes from the amount of data the query asks for: about 420 ms reading and 460 ms grouping. Counting the matching rows tests this. A small match fraction would disprove it.
>
> **Case B: not a misestimate that matters, and probably not one at all.** `Limit` asked for 10 rows and then stopped pulling. The child's 800,000 is its guess for running to completion, while its actual 10 reflects the early stop. The query finished in well under 1 ms.

**Pass standard:** you separated total time from self time, found where each error starts, kept spills and misestimates as separate findings, and gave every claim a way to be wrong.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| Large time on a parent | What is left after subtracting the children? |
| Guess far from actual | Do the children already show the same error? |
| Large `loops` | How many loops did the planner expect from the outer side? |
| Many rows removed | How is the condition written, and what indexes exist? |
| External merge or several batches | How much was written to disk, and is this a separate problem? |

**Invariants**

- Start reasoning at the leaves. Errors travel upward.
- Compare rows per loop, and total the time across loops.
- A hypothesis names a **cause**, its **evidence**, and a **test that could fail**.

**Common traps**

- Blaming the top node because it shows the biggest number.
- Proposing an index before finding where the time and the error are.
- Treating every `Seq Scan` or every row gap as a fault.

**One sentence to keep:** find where the time goes, find where the belief first went wrong, and check whether the two are connected.
