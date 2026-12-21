## Reading EXPLAIN (ANALYZE, BUFFERS)

### Advance Organizer

**Goal.** Take a plan printed by `EXPLAIN (ANALYZE, BUFFERS)` and answer "where did the time go?" with arithmetic instead of a glance. You will annotate the plan **bottom-up**, **multiply per-loop numbers by loops**, **subtract children** to get each node's own time, and **name the dominant node** with evidence.

**Four new ideas (everything else is review):**

1. **Estimated versus actual rows**: the planner's guess next to what the executor counted.
2. **Per-loop time and rows**: the printed numbers are averages for one start of the node.
3. **Per-node buffers**: pages touched, printed on every node.
4. **Self time by subtraction**: a node's own time is its total minus its children's totals.

**Vocabulary pre-training.**

- `EXPLAIN` prints the plan the planner chose without running the statement.
- Adding the `ANALYZE` option runs the statement and appends measurements. This is not the `ANALYZE` command that collects statistics, although both exist.
- `BUFFERS` adds page counts.
- A **node** is one operator in the plan tree, shown as one line (plus its detail lines).
- **ms** means milliseconds, thousandths of a second. To compute $0.120 \times 300$, use whole numbers: $120 \times 300 = 36{,}000$ thousandths, which is $36.0$ ms.

**Prerequisites, one line each.**

- *Nested Loop Joins (ch09.it02):* the inner input restarts once per outer row, so it may run many times.
- *Sorts, Aggregates and work_mem (ch09.it04):* each sort or hash gets its own memory budget, and its cost depends on how much it must process.
- *The Cost Model (ch09.it06):* `cost=` numbers are the planner's guesses in cost units, not time.

**Spiral links.** In ch04.it05 you ran plain `EXPLAIN` and counted pages. Today the same plan also gets measurements. In ch02.it07 you learned the `BEGIN` / `ROLLBACK` safety net, which returns in the boundary section.

**When it applies.** You hold an `EXPLAIN (ANALYZE, BUFFERS)` plan and need to know which node deserves attention. It does not apply to plain `EXPLAIN`, which has no measurements.

> [!question] Entry Prediction  
> The plan below is illustrative and hand-built, with internally consistent numbers (yours will differ). I removed lines that today's four ideas don't need.
>
> 
>
```text
Nested Loop  (cost=0.42..989.00 rows=400 width=40) (actual time=0.060..48.200 rows=1200 loops=1)
  Buffers: shared hit=3558 read=202
  ->  Seq Scan on customers c  (cost=0.00..140.00 rows=100 width=36) (actual time=0.020..2.500 rows=300 loops=1)
        Filter: (region = 'north'::text)
        Buffers: shared hit=38 read=2
  ->  Index Scan using orders_customer_id_idx on orders o  (cost=0.42..8.45 rows=4 width=12) (actual time=0.040..0.120 rows=4 loops=300)
        Index Cond: (customer_id = c.id)
        Buffers: shared hit=3520 read=200
Planning Time: 0.310 ms
Execution Time: 48.350 ms
```
>
> A teammate says: "The Nested Loop prints 48.2 ms, the biggest time, so it's the culprit. The Index Scan prints only 0.120 ms, so it's fine." **Before reading on, decide whether you agree, and which node you would blame.**

> [!check]- Answer & Why  
> Don't agree with either half.
>
> - The root prints the biggest number almost by construction. Its stopwatch runs while it waits for its children, so its time contains theirs. The Nested Loop's *own* work is only about 9.7 ms.
> - The Index Scan's 0.120 ms is the time for **one** start. It started 300 times (`loops=300`), so it cost about $0.120 \times 300 = 36.0$ ms. That is roughly 75% of the whole execution.
>
> Printed numbers cannot be compared directly. They have to be converted to totals and then subtracted. The rest of the unit shows how.

### Conceptual Why + Worked Example

#### Why the procedure works

Recall the **row-at-a-time pull** model. A parent node asks a child for one row, and the child (possibly asking its own children) produces it. A parent's stopwatch is therefore running while its children work, so **printed time accumulates upward**: parent ≥ children. To isolate one node's own work, subtract what its children spent.

A plan prints **one line per node**, but a node on the inner side of a nested loop may start many times. The executor keeps the totals and prints **averages per start** for time and rows, plus the count of starts, `loops`. Total time is therefore the printed end time multiplied by `loops`.

#### Reading one node line (Representational step)

| Piece | Reads as | Guess or measurement |
| --- | --- | --- |
| `cost=0.42..989.00` | startup..total cost units | planner's guess |
| `rows=400` | estimated rows out, **per start** | planner's guess |
| `width=40` | estimated bytes per row | planner's guess |
| `actual time=0.060..48.200` | ms to first row..last row, **per-start average** | measured |
| `rows=1200` | actual rows out, **per-start average** | measured |
| `loops=1` | how many times the node was started | measured |
| `Buffers: shared hit=3558 read=202` | pages touched, **total over all loops, children included** | measured |

`hit` means the page was already in shared buffers, the database's own page cache. `read` means it was not, so PostgreSQL asked the operating system, which may serve it from its cache or the disk. Versions [Unverified]: newer releases may print `rows=4.00` where older ones print `rows=4`. The meaning is the same.

#### The procedure

1. List nodes by indentation. Start at the **leaves**.
2. For each node, **total** $T = (\text{printed end time}) \times \text{loops}$.
3. **Self time** $S(n) = T(n) - \sum_{c \in \text{children}(n)} T(c)$.
4. Rank the self times, and name the largest as **dominant**.
5. Check rows (estimated versus actual) and buffers for corroboration.

#### Worked example, step by step

**Step 1: leaves.** The tree has three nodes. The Nested Loop is the parent of the Seq Scan on `customers` and the Index Scan on `orders`. Both scans are leaves, so we measure them first.

**Step 2: totals.**

- Seq Scan: $2.500 \times 1 = 2.5$ ms.
- Index Scan: $0.120 \times 300 = 36.0$ ms. Check by whole numbers: $120 \times 300 = 36{,}000$ thousandths.

Why the Index Scan is multiplied: the Nested Loop starts it once per outer row, and the outer scan produced 300 rows.

**Step 3: subtract.** Nested Loop total is $48.2 \times 1 = 48.2$ ms, so $S = 48.2 - (2.5 + 36.0) = 9.7$ ms. This is the join's own bookkeeping, plus some timer overhead, discussed later.

**Step 4: rank and check.** The self times are 36.0, 9.7 and 2.5. They sum to $48.2$, the root's total. This sum check is the quickest arithmetic error detector.

| Node | Self (ms) | Share of 48.2 |
| --- | --- | --- |
| Index Scan on orders | 36.0 | $\approx 75\%$ |
| Nested Loop | 9.7 | $\approx 20\%$ |
| Seq Scan on customers | 2.5 | $\approx 5\%$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 420" role="img" aria-labelledby="plan-title plan-desc" font-family="sans-serif" font-size="14">  
 <title id="plan-title">Annotated plan tree: totals and self times, bottom-up (svg_diagram)</title>  
 <desc id="plan-desc">A Nested Loop parent with two leaf children. Numbers show printed end time times loops, total, self time by subtraction, and buffers. The Index Scan child is outlined thickly as the dominant node.</desc>  
 <rect x="230" y="20" width="300" height="130" rx="6" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="245" y="44" fill="currentColor" font-weight="bold">③ Nested Loop</text>  
 <text x="245" y="68" fill="currentColor">printed end: 48.200 ms × loops 1</text>  
 <text x="245" y="90" fill="currentColor">total = 48.2 ms</text>  
 <text x="245" y="112" fill="currentColor">self = 48.2 − 2.5 − 36.0 = 9.7 ms</text>  
 <text x="245" y="134" fill="currentColor">Buffers 3,760 = 40 + 3,720 + 0 own</text>  
 <line x1="195" y1="240" x2="300" y2="152" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <line x1="565" y1="240" x2="460" y2="152" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
 <text x="380" y="215" text-anchor="middle" fill="currentColor">parent's clock includes both children</text>  
 <rect x="30" y="240" width="330" height="140" rx="6" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="45" y="266" fill="currentColor" font-weight="bold">① Seq Scan on customers</text>  
 <text x="45" y="290" fill="currentColor">printed end: 2.500 ms × loops 1</text>  
 <text x="45" y="312" fill="currentColor">total = 2.5 ms</text>  
 <text x="45" y="334" fill="currentColor">self = 2.5 ms (leaf)</text>  
 <text x="45" y="356" fill="currentColor">Buffers 40 pages (own)</text>  
 <rect x="400" y="240" width="330" height="140" rx="6" fill="none" stroke="currentColor" stroke-width="3.5" />  
 <text x="415" y="266" fill="currentColor" font-weight="bold">② Index Scan on orders</text>  
 <text x="415" y="290" fill="currentColor">printed end: 0.120 ms × loops 300</text>  
 <text x="415" y="312" fill="currentColor">total = 0.120 × 300 = 36.0 ms</text>  
 <text x="415" y="334" fill="currentColor">self = 36.0 ms (leaf) ≈ 75% of 48.2</text>  
 <text x="415" y="356" fill="currentColor">Buffers 3,720 pages: a total, not per loop</text>  
 <text x="565" y="402" text-anchor="middle" fill="currentColor">dominant by self time</text>  
</svg>

**Step 5: rows, estimated versus actual.** Compare per-start with per-start, and totals with totals. Never mix them.

| Node | Estimated rows (per start) | Actual rows (per start) | Loops | Actual total rows | Actual ÷ estimate |
| --- | --- | --- | --- | --- | --- |
| Seq Scan | 100 | 300 | 1 | 300 | 3× |
| Index Scan | 4 | 4 | 300 | $4 \times 300 = 1200$ | 1× |
| Nested Loop | 400 | 1200 | 1 | 1200 | 3× |

The rows add up: the inner scan returned $4 \times 300 = 1200$ rows in total, which equals the join's output. Today you only **record** these ratios. Deciding which gap matters is the next unit's job (ch09.it08).

**Step 6: buffers.** Convert each node's printed pages to $\text{hit} + \text{read}$, then subtract the children.

| Node | Printed pages | Children | Own |
| --- | --- | --- | --- |
| Seq Scan | $38 + 2 = 40$ | none | 40 |
| Index Scan | $3520 + 200 = 3720$ | none | 3720 |
| Nested Loop | $3558 + 202 = 3760$ | $40 + 3720 = 3760$ | 0 |

The join touches no pages itself, so its figure is purely its children's. The Index Scan's 3,720 pages over 300 starts is about $12.4$ pages per lookup. In total it touched about $3720 \div 40 = 93$ times as many pages as one pass over the whole outer table (the 40 pages you would count as in ch04.it05).

**Step 7: the finding.** *Dominant node: Index Scan on orders, 36.0 of 48.2 ms (about 75%). Each start is cheap (0.120 ms) but there are 300 of them, touching 3,720 pages in total.* Fixing it is a separate decision, and today ends at naming the dominant node with evidence.

### Faded Example

Same procedure, new plan. The first two leaves are done for you. You complete the rest.

> [!question] Faded Example: fill in the missing steps
>
> 
>
```text
Nested Loop  (cost=0.85..1520.00 rows=500 width=60) (actual time=0.050..40.000 rows=600 loops=1)
  Buffers: shared hit=2200 read=100
  ->  Nested Loop  (cost=0.42..600.00 rows=100 width=40) (actual time=0.030..9.000 rows=200 loops=1)
        Buffers: shared hit=500 read=40
        ->  Seq Scan on stores s  (cost=0.00..20.00 rows=50 width=20) (actual time=0.010..1.000 rows=50 loops=1)
              Buffers: shared hit=10
        ->  Index Scan using orders_store_idx on orders o  (cost=0.42..11.50 rows=2 width=20) (actual time=0.020..0.150 rows=4 loops=50)
              Index Cond: (store_id = s.id)
              Buffers: shared hit=490 read=40
  ->  Index Scan using items_order_idx on order_items i  (cost=0.42..1.80 rows=5 width=20) (actual time=0.030..0.140 rows=3 loops=200)
        Index Cond: (order_id = o.id)
        Buffers: shared hit=1700 read=60
```
>
| Node | printed end × loops | total (ms) | children total | self (ms) |
| --- | --- | --- | --- | --- |
| Seq Scan on stores | 1.000 × 1 | 1.0 | none | 1.0 |
| Index Scan on orders | 0.150 × 50 | 7.5 | none | 7.5 |
| inner Nested Loop | 9.000 × 1 | 9.0 | 1.0 + 7.5 = 8.5 | 0.5 |
| Index Scan on order_items | ? | **(a)** | none | ? |
| root Nested Loop | 40.000 × 1 | 40.0 | ? | **(b)** |
>
> **(c)** Do all five self times add up to the root total? **(d)** Name the dominant node and its share. **(e)** Show that the root's 2,300 printed pages equal the sum of its children, so its own pages are 0. **(f)** For each Index Scan, compare actual rows per start with estimated rows per start (say "above by N×" or "below, at P% of the estimate").

> [!check]- Answer & Why
>
> - **(a)** $0.140 \times 200 = 28.0$ ms. Check by whole numbers: $140 \times 200 = 28{,}000$ thousandths. The inner Nested Loop produced 200 rows, so `order_items` was started 200 times.
> - **(b)** The root's children are the inner Nested Loop (9.0 ms total) and the `order_items` scan (28.0 ms total). Self time is $40.0 - (9.0 + 28.0) = 3.0$ ms. Subtract the *inner Nested Loop's total* (9.0), not its self time (0.5). A child's whole total is what sits inside the parent's clock.
> - **(c)** $1.0 + 7.5 + 0.5 + 28.0 + 3.0 = 40.0$. Yes, it matches the root total, so the arithmetic is consistent.
> - **(d)** Dominant node is the Index Scan on `order_items`: $28.0 \div 40.0 = 7/10 = 70\%$. Its per-start time (0.140) looks almost identical to the `orders` scan's (0.150), but 200 starts versus 50 makes it nearly four times larger in total.
> - **(e)** Inner Nested Loop: $500 + 40 = 540$ pages. `order_items` scan: $1700 + 60 = 1760$ pages. $540 + 1760 = 2300 = 2200 + 100$, so the root's own pages are 0.
> - **(f)** `orders`: estimated 2, actual 4 per start, so above by 2×. `order_items`: estimated 5, actual 3 per start, so below, at 60% of the estimate. The comparison is per start against per start. Comparing 2 with the total of $4 \times 50 = 200$ would be a unit mismatch.
>
> Row-count sanity check (also useful): $4 \times 50 = 200$ matches the inner join's rows, and $3 \times 200 = 600$ matches the root's rows.

### Boundary Conditions & Failure Modes

#### Boundary 1: `ANALYZE` really executes the statement

The second misconception to refute is that `EXPLAIN ANALYZE UPDATE` is a harmless peek. Run this in a **disposable, resettable database only**.

```sql
-- 0. Setup (ANALYZE here is the statistics command, not the EXPLAIN option)
DROP TABLE IF EXISTS orders_lab;
CREATE TABLE orders_lab AS
SELECT g AS id, 1 + (g % 8000) AS customer_id, (g % 500)::numeric AS total
FROM generate_series(1, 32000) AS g;
ANALYZE orders_lab;

-- 1. Before
SELECT count(*) FROM orders_lab WHERE total = 0;      -- 64 rows

-- 2. The "peek"
EXPLAIN (ANALYZE, BUFFERS) UPDATE orders_lab SET total = 1 WHERE total = 0;

-- 3. After
SELECT count(*) FROM orders_lab WHERE total = 0;
```

> [!question] Prediction  
> What does step 3 print? And what would it print if step 2 were plain `EXPLAIN UPDATE orders_lab SET total = 1 WHERE total = 0;` with no `ANALYZE`?

> [!check]- Answer & Why  
> Step 3 prints **0**. With `ANALYZE`, PostgreSQL runs the update and, in autocommit mode, commits it. The plan shows it too: the scan under the `Update` node reports `rows=64`, and the `Update` node itself typically prints `rows=0` because it returns nothing without `RETURNING`. Plain `EXPLAIN` only plans and never executes, so step 3 would still print **64**.

**The safe pattern** (ch02.it07's safety net):

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE orders_lab SET total = 1 WHERE total = 0;
ROLLBACK;
```

Rollback undoes the row changes. It does **not** undo the time and I/O already spent, and it does not return sequence values already consumed. Locks stay held until the rollback, so on a busy server you block other sessions in the meantime. Any outside effect a trigger or function has is not undone either [Inference: this depends on what the function does]. Even a `SELECT` runs for its full duration.

#### Boundary 2: more ways the procedure bends

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Timing overhead** | Per-node timing reads a clock roughly once per row handed up. Nodes with huge row counts or loops get inflated, and the whole run can be slower than the plain statement. | Treat times as approximate. `EXPLAIN (ANALYZE, TIMING OFF)` keeps row counts and buffers but drops per-node times. PostgreSQL ships `pg_test_timing` to measure your clock's cost. |
| **Parallel plans** | Under a `Gather` node, `loops` typically counts the participating processes, and each process runs at the same moment. Multiplying gives combined process time, not the time you waited, so subtraction can go negative. | Compare wall-clock numbers: use the per-start end time against the parent's end time, not $\times$ loops. See the transfer problem below. |
| **`(never executed)`** | A node that was never started prints `loops=0` and contributes nothing. | Treat its total as 0. |
| **Rounding noise** | Self time may come out slightly negative, like $-0.1$ ms. | Read it as roughly zero. |
| **Averages hide spread** | 300 starts averaging 0.120 ms could be 299 fast ones and one slow one. One line cannot show that. | State findings as averages and totals, not as "each start took...". |
| **Warm versus cold cache** | Re-running turns earlier `read`s into `hit`s, because the page cache is volatile and warms up. The total hit + read is far more stable than the split. | Compare total pages across runs, and note which run you read. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> No table is provided this time. Build your own.
>
> 
>
```text
Aggregate  (cost=2000.00..2000.01 rows=1 width=8) (actual time=95.000..95.000 rows=1 loops=1)
  Buffers: shared hit=15000 read=4000
  ->  Nested Loop  (cost=0.42..1950.00 rows=16000 width=0) (actual time=0.050..94.000 rows=24000 loops=1)
        Buffers: shared hit=15000 read=4000
        ->  Seq Scan on events e  (cost=0.00..400.00 rows=2000 width=4) (actual time=0.020..70.000 rows=3000 loops=1)
              Filter: (kind = 'click'::text)
              Buffers: shared hit=1000 read=3000
        ->  Index Scan using sessions_event_idx on sessions s  (cost=0.42..0.60 rows=8 width=4) (actual time=0.003..0.006 rows=8 loops=3000)
              Index Cond: (event_id = e.id)
              Buffers: shared hit=14000 read=1000
```
>
> 1. Compute total and self time for all four nodes, and verify the sum.
> 2. Name the dominant node and its percentage of the root.
> 3. Which node touches the most pages? Is it the dominant node, and what does that say about using page counts alone?
> 4. Record the actual ÷ estimated row ratio for the Seq Scan and for the Nested Loop.

> [!check]- Answer & Why
>
> 1. Totals and self times:
>    - Seq Scan: $0.020$ start, end $70.000$, so $T = 70.0$ and $S = 70.0$.
>    - Index Scan: $0.006 \times 3000 = 18.0$ ms ($6 \times 3000 = 18{,}000$ thousandths), so $S = 18.0$.
>    - Nested Loop: $T = 94.0$, so $S = 94.0 - (70.0 + 18.0) = 6.0$.
>    - Aggregate: $T = 95.0$, so $S = 95.0 - 94.0 = 1.0$.
>    - The sum $70.0 + 18.0 + 6.0 + 1.0 = 95.0$ matches the root. The Aggregate waits for all its input before emitting its single row, which is why its start and end times are both 95.000.
> 2. Dominant node is the **Seq Scan on events**: $70 \div 95 \approx 74\%$. It runs once but takes the longest. The loops multiplier does not automatically make the inner side the culprit. The procedure follows the arithmetic, not a pattern.
> 3. Pages: Seq Scan $1000 + 3000 = 4000$. Index Scan $14000 + 1000 = 15000$, about $5$ pages per start. The Index Scan touches the most pages but is not dominant. Page count alone does not equal time. Of the two, the Seq Scan has more `read`s (3000 versus 1000), which fits the time ordering [Inference: reads from outside shared buffers tend to cost more than hits].
> 4. Seq Scan: $3000 \div 2000 = 1.5\times$ more than estimated. Nested Loop: $24000 \div 16000 = 1.5\times$. Both are recorded, not diagnosed.

> [!question] Transfer: a parallel plan  
> A colleague pastes a fragment from a parallel plan:
>
> 
>
```text
Gather  (cost=1000.00..9000.00 rows=300000 width=8) (actual time=0.500..45.000 rows=300000 loops=1)
  Workers Planned: 2
  Workers Launched: 2
  ->  Parallel Seq Scan on big_table  (cost=0.00..7000.00 rows=125000 width=8) (actual time=0.020..40.000 rows=100000 loops=3)
```
>
> They multiply $40.000 \times 3 = 120$ ms and say: "The scan took 120 ms but the Gather only took 45 ms, which is impossible, so the plan output must be wrong." Is it wrong? What is the self time of the Gather, and which node dominates?

> [!check]- Answer & Why  
> The output is fine. The multiplication is the problem.
>
> - The three processes (two workers plus the leader) scanned at the same time. Each averaged about 40 ms of wall-clock time per start. $120$ ms is **combined process time**, not elapsed time.
> - Rows check out: $100000 \times 3 = 300000$ equals the Gather's output rows.
> - Subtracting totals would give $45 - 120 = -75$ ms, which is meaningless. Compare wall-clock instead: Gather's own wait and coordination is about $45 - 40 = 5$ ms [Inference: treating each process's average per-start time as the time the Gather waited].
> - The Parallel Seq Scan dominates, at about 40 of 45 ms elapsed, roughly 89%.
>
> The takeaway: below a `Gather`, switch from multiply-by-loops to comparing per-start wall-clock times, and use the totals only to understand total effort.

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| "Where did the time go?" with an `ANALYZE` plan | Build the per-node table: end × loops, subtract children, rank. |
| `loops` greater than 1 | Multiply time by loops, and compare rows per start with per start. |
| A `Gather` node above `loops` equal to process count | Compare wall-clock per-start numbers, and don't subtract multiplied totals. |
| Any `ANALYZE` on `INSERT`, `UPDATE` or `DELETE` | Wrap it in `BEGIN` / `ROLLBACK`, in a disposable database first. |

**Invariants**

- Printed **time and Buffers accumulate upward** (parent includes children).
- Printed **time and rows are per-start averages**. **Buffers are totals** over all starts.
- Self times add back to the root's total. If they don't, recheck.
- The root almost always has the largest printed time. That alone says nothing about its own work.

**Error traps**

- Blaming the largest printed time (it's usually the root).
- Dismissing a small per-start time without looking at `loops`.
- Assuming "inner side of a loop" always means "dominant" (the exit check refutes this).
- Mixing a per-start estimate with a total actual, or the reverse.
- Believing `EXPLAIN ANALYZE UPDATE` changes nothing.
