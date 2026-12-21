## Nested Loop Joins

### Advance Organizer

**Goal.** Count the page visits of a nested loop join, with and without an index, and read the `loops` number in a PostgreSQL plan.

**Two refreshers**

- **Plan Trees and the Pull Model (ch09.it01):** a query plan is a tree of operator steps, called *nodes*, in which a parent asks its child for one row at a time.
- **Joins: Product, Then Filter (ch01.it04):** a join gives the same result as forming every pair of rows and keeping the pairs that pass the join predicate.

**When this applies:** whenever a plan contains a node named `Nested Loop`.

| Term | Plain meaning |
| --- | --- |
| **Outer input** | The child that drives the loop. In this unit it is read once. |
| **Inner input** | The child that is run again for each outer row. |
| **Inner index lookup** | An inner run that uses the current outer row's value to search an index. |
| **Loops multiplier** | The number of times a node ran (`loops=`), used to turn per-run figures into totals. |
| Page visit | One request for one page, whether it is already in shared buffers (hit) or must be fetched (read). |

> [!question] Entry Prediction  
> Table `orders` has 200 pages. Table `order_items` has 1,000 pages. A filter keeps **4** orders, and you join them to their items.
>
> 1. With no index on `order_items.order_id`, how many page visits does a nested loop make?
> 2. Must a nested loop be the slow choice here?

> [!check]- Answer & Why
>
> 1. **4,200**, from 200 + 4 × 1,000. A common guess is 1,200 (each table once), but the inner table is read again for **each** outer row.
> 2. **No.** With an index on `order_items.order_id`, the same loop needs about 228 visits. The algorithm is the same; the cost of each inner run changed.

---

### Conceptual Why + Worked Example

#### Step A: Trace it by hand

`orders` holds (1, Ana) and (2, Ben). `order_items` holds (order 2, pen), (order 1, ink) and (order 2, pad).

| Outer row pulled | Inner rows checked, in order | Rows produced |
| --- | --- | --- |
| (1, Ana) | pen: no, ink: **yes**, pad: no | Ana–ink |
| (2, Ben) | pen: **yes**, ink: no, pad: **yes** | Ben–pen, Ben–pad |

There are 2 × 3 = 6 checks. The inner input **starts again from the beginning** for Ben.

```text
for each row o from OUTER:
    restart INNER from the beginning
    for each row i from INNER:
        if i.order_id = o.order_id:
            output (o, i)
```

**Why this is correct:** the two loops visit every pair in the Cartesian product and apply the join predicate immediately. The product never has to be stored.

```mermaid
flowchart TD
    NL["Nested Loop node"]
    O["OUTER input: orders<br/>runs once"]
    I["INNER input: order_items<br/>runs once per outer row"]
    NL -->|"1. pull next outer row"| O
    NL -->|"2. restart with that row's order_id"| I
    I -->|"3. return matches until finished"| NL
    NL -->|"4. repeat from step 1"| NL
```

#### Step B: Count pages without an inner index

Our **paper model** (round numbers chosen for counting):

- `orders`: 20,000 rows in 200 pages
- `order_items`: 100,000 rows in 1,000 pages, 5 items per order
- The filter keeps 4 orders, and the filtered column has no index

| Step | Page visits | Why |
| --- | --- | --- |
| Read the outer input | 200 | Without an index, every page must be checked to find the 4 orders. |
| Run the inner input 4 times | 4 × 1,000 = 4,000 | Matches could be on any page, so each run scans the whole table. |
| **Total** | **4,200** |  |

$$
V = P_{outer} + N \times P_{inner}
$$

Here $V$ is total visits, $P_{outer}$ and $P_{inner}$ are the pages read by one outer and one inner run, and $N$ is **the number of rows the outer input returns**. $N$ is 4, not the 20,000 rows stored in the table.

#### Step C: Count pages with an inner index

Now add a B+tree on `order_items.order_id`. Each inner run becomes an inner index lookup:

1. **Walk from root to leaf.** As you saw in B+Tree Search and Fan-Out (ch05.it01), high fan-out keeps the tree short. Here that is 2 pages: root and leaf.
2. **Follow the record ids into the heap.** There are 5 matches. In the worst case each is on a different page, giving 5 visits.

So one lookup costs 2 + 5 = 7 visits.

$$
V = P_{outer} + N \times (h + m) = 200 + 4 \times (2 + 5) = 228
$$

Here $h$ is the number of index pages walked and $m$ is the number of matching rows per outer row, each assumed to need its own heap visit.

#### Step D: Change N and watch

For comparison, the last column shows reading each table just once (200 + 1,000). The next unit covers join methods that can do that.

| Outer rows $N$ | Loop, no index | Loop, with index | Each table once |
| --- | --- | --- | --- |
| 1 | 1,200 | 207 | 1,200 |
| 4 | 4,200 | **228** | 1,200 |
| 143 | 143,200 | 1,201 | 1,200 |
| 4,000 | 4,000,200 | 28,200 | 1,200 |

**Misconception 1: "A nested loop is always the slow join."** At $N = 4$, the indexed loop visits about one fifth as many pages as reading each table once. It loses that advantage as $N$ grows.

#### Step E: Run it and read `loops`

Use your **disposable** database (PostgreSQL 14 or newer). `generate_series(1, 20000)` produces the numbers 1 to 20,000 as rows, `%` gives a remainder, and dividing two integers drops the fraction.

```sql
DROP TABLE IF EXISTS order_items, orders;

CREATE TABLE orders (
  order_id int PRIMARY KEY,
  batch    int NOT NULL,
  note     text NOT NULL
);
CREATE TABLE order_items (
  item_id  int PRIMARY KEY,
  order_id int NOT NULL REFERENCES orders,
  note     text NOT NULL
);

INSERT INTO orders
SELECT g, (g - 1) / 4, repeat('x', 40)
FROM generate_series(1, 20000) AS g;

INSERT INTO order_items
SELECT g, ((g - 1) % 20000) + 1, repeat('x', 40)
FROM generate_series(1, 100000) AS g;

-- Lab switches, this session only: they keep the plan a plain loop
SET enable_hashjoin = off;
SET enable_mergejoin = off;
SET enable_material = off;
SET enable_memoize = off;
SET enable_bitmapscan = off;
SET max_parallel_workers_per_gather = 0;
SET jit = off;
```

Now run this query. `EXPLAIN ANALYZE` executes it and reports what happened; the other options hide details you do not need yet.

```sql
EXPLAIN (ANALYZE, COSTS OFF, BUFFERS OFF, SUMMARY OFF)
SELECT o.order_id, i.item_id
FROM orders AS o
LEFT JOIN order_items AS i ON i.order_id = o.order_id
WHERE o.batch = 0;
```

`LEFT JOIN` makes `orders`, the preserved side, the outer input in this loop. Every order has items, so the result equals an inner join.

Trimmed output (**times are illustrative**; yours will differ):

```text
Nested Loop Left Join (actual time=1.900..27.000 rows=20 loops=1)
  ->  Seq Scan on orders o (actual time=0.010..1.800 rows=4 loops=1)
  ->  Seq Scan on order_items i (actual time=0.004..6.000 rows=100000 loops=4)
```

Then add the index and run the same `EXPLAIN` again:

```sql
CREATE INDEX order_items_order_idx ON order_items (order_id);
```

```text
Nested Loop Left Join (actual time=0.040..2.000 rows=20 loops=1)
  ->  Seq Scan on orders o (actual time=0.010..1.800 rows=4 loops=1)
  ->  Index Scan using order_items_order_idx on order_items i
        (actual time=0.010..0.015 rows=5 loops=4)
        Index Cond: (order_id = o.order_id)
```

#### The loops multiplier

In `actual time=a..b`, use the second number, `b`: the milliseconds until one run finished. (You do not need the first here.) Both `b` and `rows` are **averages for one run**.

| Inner node | Printed per run | × loops | Total |
| --- | --- | --- | --- |
| Seq Scan, time | 6.000 ms | 4 | about 24 ms |
| Seq Scan, rows | 100,000 | 4 | 400,000 rows |
| Index Scan, time | 0.015 ms | 4 | about 0.06 ms |
| Index Scan, rows | 5 | 4 | 20 rows |

**Misconception 2: "The inner node's time is already totalled."** It is not. A 6 ms line with `loops=4` accounts for about 24 ms. With `loops=40000`, a tiny 0.015 ms line would account for about 600 ms.

PostgreSQL 18 and later print row counts with decimals, such as `rows=5.00`. To compare the paper model with your real table sizes, run `SELECT pg_relation_size('order_items') / 8192;` and do the same for `orders`. With 8 KiB pages, expect numbers near 1,000 and 200.

---

### Faded Example

`customers` has 50 pages, and a filter on an unindexed column keeps **30** customers. `orders` has 5,000 pages. Each customer has 8 orders, each on a different page. The index on `orders.customer_id` takes 3 page visits from root to leaf.

> [!question] Fill in the blanks
>
> 1. Outer input: ______ . Inner input: ______ .
> 2. No index: 50 + ______ × ______ = ______ visits.
> 3. One index lookup: ______ + ______ = ______ visits.
> 4. Indexed total: ______ visits.
> 5. The inner line reads `(actual time=0.020..0.050 rows=8 loops=30)`. Total rows: ______ . Total time: about ______ ms.

> [!check]- Answer & Why
>
> 1. Outer is `customers` and inner is `orders`. The 30 customers drive the repeated runs.
> 2. 50 + **30 × 5,000** = **150,050**. Each customer triggers a full inner scan.
> 3. **3 + 8 = 11**. You pay for the tree walk and then the heap visits.
> 4. 50 + 30 × 11 = **380**.
> 5. 8 × 30 = **240 rows**, and 0.050 × 30 = **1.5 ms**. Printed values are per run.

---

### Boundary Conditions & Failure Modes

| Situation | What happens |
| --- | --- |
| **Far more outer rows than expected** | PostgreSQL's *planner*, the part that chooses the plan, decides using a guess of $N$. If it expects 4 and gets 4,000, a loop that looked like 228 visits costs 28,200. How the guess is made comes later. |
| No useful inner index | Every outer row pays for a full inner scan. |
| Many matches per outer row | $m$ dominates, so an index saves less. |
| Matches packed on the same pages | Fewer than $m$ heap visits are needed. Our formula is then too high. |
| A covering index allows an index-only scan | Heap visits can be mostly or wholly avoided. |
| Zero outer rows | The inner input does not run, and the plan says `(never executed)`. |
| Join condition such as `<` instead of `=` | A nested loop still works. Whether an index helps depends on whether it can narrow the search, and how many rows match. |

**Visits are not time.** A repeated scan may find its pages in memory, but it still spends CPU checking rows. Index lookups may cause random reads, so the point where the index stops paying off can arrive well before the page counts are equal.

**Real plans may differ from the plain loop.** With the lab switches on their defaults, PostgreSQL can choose another join method, or temporarily hold inner rows or lookup results for reuse.

**SQL writing order does not fix the roles.** For an ordinary inner `JOIN`, the planner can make either table the outer input. Read the plan: the first child under `Nested Loop` is the outer one.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before answering.

> [!question] Problem: sensors and readings  
> `sensors` has 20 pages, and an unindexed filter keeps **6** sensors. `readings` has 8,000 pages. Each sensor has 40 readings, each on a different page. An index on `readings.sensor_id` takes 3 visits from root to leaf.
>
> 1. Count the visits with and without the index.
> 2. The inner index line shows `(actual time=0.030..0.900 rows=40 loops=6)`. Find its total rows and time.
> 3. What is the smallest $N$ at which the lookups **alone** visit more pages than one full pass of `readings`?
> 4. The planner expected 6 sensors, but 600 arrive. Recount the indexed loop.

> [!check]- Answer & Why
>
> 1. Without the index: 20 + 6 × 8,000 = **48,020**. With it: 20 + 6 × (3 + 40) = **278**.
> 2. 40 × 6 = **240 rows**, and 0.900 × 6 = **5.4 ms**, because both printed figures are per run.
> 3. We need 43N > 8,000. Since 43 × 186 = 7,998 and 43 × 187 = 8,041, the answer is **187**.
> 4. 20 + 600 × 43 = **25,820**. That exceeds reading each table once (8,020). The index still beats an unindexed loop, but a nested loop may no longer be the best method.

> [!question] Transfer: a loop in application code  
> A program (the client) runs one query that returns 400 orders. Then, for **each** order, it sends `SELECT * FROM order_items WHERE order_id = ...` to the server. The index exists. Each request takes 1 ms of network round trip plus 0.05 ms of server work.
>
> Identify the outer input, inner input and loop count. How long do the repeated requests take, and what can the index not fix?

> [!check]- Answer & Why  
> The first query's 400 rows are the **outer input**, the item query is the **inner input**, and it runs **400 times**. This is a nested loop written in application code.
>
> The repeated requests take 400 × (1 + 0.05) = **420 ms**, of which 400 ms is network waiting. The index makes each lookup cheap but cannot remove round trips. One SQL join sends a single request and lets the server do the matching. Its total time also includes server work and transferring the results.
>
> No plan line would show `loops=400`: the server sees 400 separate queries.

---

### Retention Anchors

**Decision triggers**

- See `Nested Loop`: identify outer (first child), then inner (second child).
- See `loops` greater than 1: multiply the per-run time and rows.
- See a repeated inner `Seq Scan`: check whether an index on the join column would help.
- See a small expected outer count: ask what happens if it is 100 or 1,000 times larger.

**Invariants**

$$
\text{No index: } P_{outer} + N \times P_{inner} \qquad \text{Indexed: } P_{outer} + N \times (h + m)
$$

$$
\text{Node total} \approx \text{per-run figure} \times \text{loops}
$$

**Error traps**

- Using the table's total row count for $N$ instead of the rows the outer input returns.
- Forgetting the heap visits after the index walk.
- Treating "Nested Loop" as proof of a problem.
- Reading a small inner time as small total work without checking `loops`.
