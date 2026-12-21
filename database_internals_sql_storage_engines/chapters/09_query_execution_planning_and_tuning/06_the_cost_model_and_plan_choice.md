## The Cost Model and Plan Choice

### Advance Organizer

**Where you are.** You can count the pages a sequential scan reads, and you know the other access paths and join methods. This unit shows how PostgreSQL picks among them.

**The problem.** One query can be run in many ways. The **planner** is the part of PostgreSQL that chooses one before the query runs. A **plan** is its chosen tree of operators, and each box in that tree is a **plan node**. To choose, the planner gives each candidate a score called its **cost**, and the lowest score wins.

**Three refreshers**

- **Row estimates:** `ANALYZE` samples a table, and the planner uses those statistics to estimate how many rows pass a predicate (selectivity × table rows).
- **Hash and merge joins:** a hash join builds a hash table from one input and probes it with the other, while a merge join walks two sorted inputs together.
- **Rearranging:** if $4m = 2000$, divide both sides by 4 to get $m = 500$.

**Three new ideas:** cost units per page and tuple, startup versus total cost, and join order search.

> [!question] Entry Prediction  
> Table `orders` has 1,000 pages and 100,000 rows. A Seq Scan with no filter has cost 2,000. You add `WHERE status = 'refunded'`, which 500 rows pass.
>
> 1. Does the Seq Scan's cost go down, stay the same or go up?
> 2. How many milliseconds is a cost of 2,000?

> [!check]- Answer & Why
>
> 1. **It goes up**, to 2,250. The scan still reads every page and row, and now it also tests the condition on every row. Returning fewer rows does not mean reading fewer rows.
> 2. **There is no conversion.** Cost is a score for comparing plans. It is not a measure of time.

---

### Concrete-to-Abstract Model

#### Step 1: Count the work in one scan

```sql
EXPLAIN SELECT * FROM orders WHERE status = 'refunded';
```

`EXPLAIN` shows the chosen plan **without running the query**. For our table, with no useful index, the relevant line would look like this:

```text
Seq Scan on orders  (cost=0.00..2250.00 rows=500 width=40)
```

Here `rows` is the estimated number of rows **returned**, and `width` is the estimated bytes per returned row.

The number 2250 is a weighted count of three kinds of work:

```mermaid
flowchart LR
  P["Read pages: 1,000 x 1.0 = 1,000"] --> T["Total cost: 2,250"]
  R["Process rows: 100,000 x 0.01 = 1,000"] --> T
  F["Test condition: 100,000 x 0.0025 = 250"] --> T
```

#### Step 2: Name the weights

A **cost constant** is the price the planner charges for one unit of one kind of work. These are the PostgreSQL 19 defaults. CPU means the processor's own work, as opposed to fetching pages. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

| Setting | Charged for each | Default |
| --- | --- | --- |
| `seq_page_cost` | page read in sequence | 1.0 |
| `random_page_cost` | page fetched out of sequence | 4.0 |
| `cpu_tuple_cost` | row processed | 0.01 |
| `cpu_index_tuple_cost` | index entry processed | 0.005 |
| `cpu_operator_cost` | operator or function run, such as one `=` | 0.0025 |

The scale is arbitrary, and only the relative values matter. By convention, one sequential page read is 1.0 and everything else is priced against it. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

**General form** for a simple Seq Scan with $P$ pages, $N$ rows and $k$ simple conditions:

$$
\text{cost} = P \times 1.0 + N \times 0.01 + N \times k \times 0.0025
$$

#### Step 3: Startup cost and total cost

`cost=0.00..2250.00` holds two numbers:

- **Startup cost** (left): the estimated work before the node can return its **first** row.
- **Total cost** (right): the estimated work to return **all** its rows.

A streaming node such as a Seq Scan can start at once. A blocking node such as a Sort must consume its whole input first, so its startup cost is close to its total. A parent node's cost includes the cost of its children.

This matters with `LIMIT`, which stops early. The planner charges roughly:

$$
\text{limited cost} \approx \text{startup} + (\text{total} - \text{startup}) \times \frac{\text{rows wanted}}{\text{rows available}}
$$

**Invariant:** among the candidates it considers, the planner picks the lowest estimated cost **for the amount of output needed**.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Where does an index stop winning?

We compare the Seq Scan (2,250) with an index scan that returns $m$ matching rows.

We use a **simplified teaching model**: each match costs one random heap page, one index entry and one row. We ignore the cost of walking the index pages and testing the condition.

**Step 1. Price one match.** A match causes all three kinds of work, so add them:

$$
4.0 + 0.005 + 0.01 = 4.015
$$

**Step 2. Set the two costs equal.** The crossover is the point where neither plan is cheaper:

$$
4.015 \times m = 2250
$$

**Step 3. Solve.** Divide both sides by 4.015:

$$
m \approx 560.4
$$

**Step 4. Interpret.** Up to 560 rows (about 0.56% of the table), the index is cheaper. From 561 rows, the Seq Scan is cheaper.

**Figure: cost crossover (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img">  
<title>Sequential scan versus index cost crossover (svg_diagram)</title>  
<line x1="80" y1="300" x2="610" y2="300" stroke="currentColor" stroke-width="1" />  
<line x1="80" y1="300" x2="80" y2="30" stroke="currentColor" stroke-width="1" />  
<line x1="80" y1="183" x2="600" y2="183" stroke="`#2563eb`" stroke-width="3" />  
<line x1="80" y1="300" x2="600" y2="49.5" stroke="`#d97706`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="323" y1="183" x2="323" y2="300" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />  
<circle cx="323" cy="183" r="5" fill="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="72" y="304" text-anchor="end">0</text>  
<text x="72" y="187" text-anchor="end">2,250</text>  
<text x="72" y="44" text-anchor="end">5,000</text>  
<text x="80" y="318" text-anchor="middle">0</text>  
<text x="323" y="318" text-anchor="middle">560</text>  
<text x="600" y="318" text-anchor="middle">1,200</text>  
<text x="340" y="345" text-anchor="middle">matching rows (m)</text>  
<text x="80" y="20" text-anchor="middle">total cost</text>  
<text x="600" y="173" text-anchor="end">Seq Scan (solid): 2,250</text>  
<text x="510" y="56" text-anchor="end">Index model (dashed): 4.015 × m</text>  
<text x="100" y="120">below 560: index cheaper</text>  
<text x="390" y="250">above 560: Seq Scan cheaper</text>  
</g>  
</svg>

#### Worked Example 2: Explain why a plan lost

Suppose 2,000 rows match. The model prices the index path at $2000 \times 4.015 = 8030$, against 2,250 for the Seq Scan.

A complete explanation names both totals and the term that made the difference:

> The index plan lost (8,030 versus 2,250) mainly because 2,000 random page fetches cost 8,000. Reading all 1,000 pages in sequence costs only 1,000.

> [!question] Faded Practice A  
> A table has 4,000 pages and 200,000 rows. The query has two simple conditions joined by `AND`.  
> Fill the blanks: Seq Scan cost = ___ (pages) + ___ (rows) + ___ (conditions) = ___.  
> Then solve $4.015 \times m = $ ___ for the crossover.

> [!check]- Answer & Why  
> $4000 + 2000 + 1000 = 7000$.
>
> - Pages: $4000 \times 1.0$.
> - Rows: $200000 \times 0.01$.
> - Conditions: $200000 \times 2 \times 0.0025$, because both operators are charged per row in this simple formula.
>
> $m = 7000 / 4.015 \approx 1743.5$, so the index wins up to 1,743 matching rows (about 0.87%).

> [!question] Faded Practice B  
> Return to `orders`. Someone sets `random_page_cost = 1.1`. Which of the two costs changes, and where is the new crossover?

> [!check]- Answer & Why  
> Only the index cost changes, because the Seq Scan formula has no random page term. One match now costs $1.1 + 0.005 + 0.01 = 1.115$, so $m = 2250 / 1.115 \approx 2017.9$. The index wins up to 2,017 rows. Cheaper random reads make the planner more willing to use indexes. The setting changes the planner's **prices**, not the speed of your storage.

#### Worked Example 3: `LIMIT` can reverse the winner

For an `ORDER BY ... LIMIT 10` query with 100,000 available rows, take these two candidates. The numbers are invented to show the arithmetic.

| Plan | Startup | Total (all rows) | Cost for 10 rows |
| --- | --- | --- | --- |
| Seq Scan, then Sort | 10,300 | 10,550 | $10300 + 250 \times 0.0001 \approx 10300.03$ |
| Index Scan already in order | 0.42 | 14,000 | $0.42 + 13999.58 \times 0.0001 \approx 1.82$ |

For all rows, the Sort plan wins. For 10 rows, the index plan wins, because it does not have to finish a sort before returning anything.

#### Join order search

Now take three tables and this query:

```sql
SELECT count(*)
FROM order_items i
JOIN orders o    ON i.order_id = o.id
JOIN customers c ON o.customer_id = c.id
WHERE c.city = 'Cebu';
```

There are 1,000 customers, 100,000 orders and 300,000 items. Ten customers are in Cebu, each customer has 100 orders, and each order has 3 items.

```mermaid
flowchart BT
  subgraph A["Order A: items with orders first"]
    O1["orders: 100,000"] --> J1["join result: 300,000"]
    I1["items: 300,000"] --> J1
    J1 --> J2["final: 3,000"]
    C1["Cebu customers: 10"] --> J2
  end
  subgraph B["Order B: Cebu customers first"]
    C2["Cebu customers: 10"] --> K1["join result: 1,000"]
    O2["orders: 100,000"] --> K1
    K1 --> K2["final: 3,000"]
    I2["items: 300,000"] --> K2
  end
```

Both give the same answer, but A carries 300,000 rows into its second join and B carries only 1,000.

**Join order search** means the planner builds candidates from small groups upward, remembering good ones:

1. Find the best way to read each single table.
2. Find the best way to join each sensible pair, trying different join methods.
3. Extend those pairs with the next table, and keep the cheapest full plan.

This reuse of solved smaller pieces is called **dynamic programming**. It also keeps some candidates that are not cheapest but have a useful property, such as sorted output or low startup cost. It normally avoids pairs with no join predicate, such as customers with items here, which would form a Cartesian product.

The number of possible orders grows quickly. Three tables allow 6 left-to-right sequences, and ten allow 3,628,800. From 12 `FROM` items (the default `geqo_threshold`), PostgreSQL switches to a **heuristic** search, one that samples promising orders and may miss the best. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

#### Misconception Repair

**Misconception 1: "Cost 2,250 means 2,250 milliseconds."**

Multiply all five constants in the table by 10. The Seq Scan now reports 22,500 and every rival is also ten times larger, so the winner is unchanged. Your hardware and data did not change, yet the number grew tenfold. It therefore cannot be a time.

The estimate also does not track what happens to be cached right now. The planner does not assume data stays cached from one query to the next. The default random price of 4.0 already assumes that most random reads are served from cache. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

**Misconception 2: "PostgreSQL joins tables in the order I write them in `FROM`."**

The query above is written in order A. For inner joins, any order gives the same result, so the planner is free to choose B. SQL states **what** result you want, and the plan states **how** to get it.

**Where writing order can matter:**

- Outer joins restrict reordering, because moving them can change which rows are preserved.
- Long explicit join lists are not fully reordered. The default `join_collapse_limit` is eight items. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)
- Setting `join_collapse_limit = 1` stops explicit `JOIN`s from being reordered. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

#### Run it yourself

Save this as `cost_lab.sql` and run `psql -d your_disposable_db -f cost_lab.sql`. `generate_series` produces the numbers 1 to 100,000, and `pg_class` is PostgreSQL's own table of facts about tables.

```sql
DROP TABLE IF EXISTS cost_lab;
CREATE TABLE cost_lab AS
SELECT g AS id, g % 200 AS status, repeat('x', 40) AS note
FROM generate_series(1, 100000) AS g;
ANALYZE cost_lab;
SET max_parallel_workers_per_gather = 0;  -- keep the plans single-process

SELECT relpages, reltuples FROM pg_class WHERE relname = 'cost_lab';
EXPLAIN SELECT * FROM cost_lab WHERE status = 7;

CREATE INDEX cost_lab_status_idx ON cost_lab (status);
EXPLAIN SELECT * FROM cost_lab WHERE status = 7;   -- chosen plan
SET enable_bitmapscan = off;
EXPLAIN SELECT * FROM cost_lab WHERE status = 7;   -- a rejected plan
SET enable_indexscan = off;
EXPLAIN SELECT * FROM cost_lab WHERE status = 7;   -- another one
RESET enable_bitmapscan;
RESET enable_indexscan;
```

**What to check**

- The first total should match `relpages × 1.0 + reltuples × 0.0125`.
- With the index, expect a Bitmap Heap Scan to win, since it visits each needed page once, in page order.
- The `enable_...` switches discourage a plan type so you can see what a rival costs. Use them to investigate, then reset them.
- The index totals will not match $4.015 \times m$. PostgreSQL's real model also considers repeated pages, the physical order of rows, cache size and index pages.

---

### Exit Check (Production & Transfer)

Answer on paper before opening each key.

> [!question] 1. Explain  
> A colleague says: "Plan X costs 500 and plan Y costs 5,000, so X takes half a second and is exactly ten times faster." Correct both claims.

> [!check]- Answer & Why  
> Cost is in relative units, so 500 is not half a second. The ratio says the planner **estimates** Y as ten times more expensive under its prices and row estimates. It does not guarantee a tenfold difference in run time. The prices are averages, and the row counts are estimates from sampled statistics.

> [!question] 2. Compute and justify  
> `events` has 5,000 pages and 400,000 rows. A query has one simple condition that 6,000 rows pass. Using default constants and the teaching model, find the Seq Scan cost, the crossover, and why one plan loses.

> [!check]- Answer & Why  
> Seq Scan: $5000 + 4000 + 1000 = 10000$.  
> Crossover: $10000 / 4.015 \approx 2490.7$, so the index wins up to 2,490 rows.  
> At 6,000 rows, the index costs $6000 \times 4.015 = 24090$. It loses mainly because of $6000 \times 4.0 = 24000$ in random page fetches, against 5,000 for reading every page in sequence.

> [!question] 3. Transfer: find the tipping `LIMIT`  
> A query can return 40,000 rows. Plan P has startup 8,000 and total 8,200. Plan Q has startup 0.4 and total 20,000.4. Which wins for `LIMIT 20`? At about what `LIMIT` value $k$ do they tie?

> [!check]- Answer & Why  
> For 20 rows, the fraction is 0.0005. P costs $8000 + 200 \times 0.0005 = 8000.1$, and Q costs $0.4 + 20000 \times 0.0005 = 10.4$. **Q wins.**
>
> Tie: $8000 + 0.005k = 0.4 + 0.5k$, so $7999.6 = 0.495k$ and $k \approx 16161$. Below that, Q's low startup cost pays off. Above it, P's cheaper per-row cost makes up for its high startup.

> [!question] 4. Transfer: join order  
> You write `FROM students s JOIN enrollments e ON ... JOIN courses c ON ... WHERE c.code = 'DB101'`. There are 5,000 students, 40,000 enrollments and 200 courses, and DB101 has 200 enrollments. Every enrollment has one student and one course. Must PostgreSQL join students to enrollments first? Which order looks better, and why?

> [!check]- Answer & Why  
> **No.** These are inner joins and only three items, so with default settings the planner may reorder them.
>
> Students with enrollments first gives 40,000 intermediate rows. The filtered course with enrollments first gives 200. Adding students then still gives 200 final rows. The second order carries far less work into the next join, so it is the likely winner. The planner's actual choice depends on the full cost, including scans and join methods.

---

### Retention Anchors

**Core primitives**

- Cost is a sum of (amount of work × price per unit).
- Default prices: sequential page 1, random page 4, row 0.01, index entry 0.005, operator 0.0025.
- `cost=startup..total` means work before the first row, then work for all rows.

**Causal edges**

- More pages, rows or conditions → higher Seq Scan cost.
- More matching rows → more heap fetches → an index path eventually loses.
- Small `LIMIT` → startup cost weighs more.
- Smaller intermediate results → usually cheaper later joins.

**Boundary conditions**

- Compare costs for the same query under the same settings. Never read them as milliseconds.
- A cost is only as good as its row estimates and prices.
- The $4.015 \times m$ formula is for learning the reasoning, not for predicting PostgreSQL's exact numbers.
- Written join order can matter with outer joins, long join lists or restrictive settings.
- Do not retune cost constants from a few experiments. The documentation warns this is very risky. [postgresql](https://www.postgresql.org/docs/current/interactive/runtime-config-query.html)

**Next:** reading `EXPLAIN (ANALYZE, BUFFERS)`, which runs the query and reports what happened.

Sources: [PostgreSQL 19 documentation: Query Planning](https://www.postgresql.org/docs/current/runtime-config-query.html)
