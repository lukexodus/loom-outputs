## Window Frames and Neighboring Rows

### Advance Organizer

**Goal.** For each row, choose exactly which nearby rows feed a window calculation, and read the row just before or after it. That covers running totals, moving averages, and day-over-day changes.

**Prerequisite refresher.** In ch02.it04 you used `OVER (PARTITION BY ... ORDER BY ...)` to compute a value for every row without collapsing rows, as `ROW_NUMBER`, `RANK`, and `DENSE_RANK` do.

**When this applies.** Use this procedure whenever a result row needs a number built from its neighbors: "total so far", "average of the last 3", "change since the previous row".

**Three new ideas** (we introduce only these):

- **Window frame:** the set of rows, inside the current row's partition, that an aggregate such as `SUM` or `AVG` is allowed to see *for that one row*.
- **`ROWS` versus `RANGE`, and peers:** `ROWS` counts physical positions in the window order. `RANGE` also pulls in **peers**, rows that tie with the current row on the window `ORDER BY` value.
- **`LAG` and `LEAD`:** read a value from the row before (`LAG`) or after (`LEAD`) the current row in window order.

**Spiral link (ch00.it02).** A table is a *bag* of tuples with no built-in order. Order exists only as an explicit extra property, and here the window's `ORDER BY` supplies it. A frame is a sub-bag of the partition chosen for each row. Peers are distinct tuples that happen to tie, which a bag allows.

> [!question] Entry Prediction  
> Take five rows with `amount` values 10, 20, 20, 30, 40, listed in that order. A colleague writes:  
> `SUM(amount) OVER (ORDER BY amount) AS total`  
> Predict the five `total` values, assuming the running total adds one row at a time.
>
> > [!check]- Answer & Why  
> > The naive prediction is 10, 30, 50, 80, 120. The real output is **10, 50, 50, 80, 120**. With `ORDER BY` and no frame written, the frame is "everything up to the current row *and all its tied peers*". Both rows with amount 20 are peers, so each sees both 20s. The "one row at a time" idea fails exactly at ties.

### Conceptual Why + Worked Example

A plain aggregate like `SUM(amount)` returns one number for a whole group. A window aggregate returns one number *per row*, so it needs a rule for which rows to add for each row. That rule is the frame. The reliable method is **mark the rows first, then write the frame**.

#### The data

We build a tiny table inline with `WITH` and `UNION ALL`, so nothing needs to be stored:

```sql
WITH sales AS (
  SELECT 1 AS day, 10 AS amount
  UNION ALL SELECT 2, 20
  UNION ALL SELECT 3, 20
  UNION ALL SELECT 4, 30
  UNION ALL SELECT 5, 40
)
SELECT day, amount,
  SUM(amount) OVER (ORDER BY day
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
  AVG(amount) OVER (ORDER BY day
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)         AS avg_3,
  LAG(amount)  OVER (ORDER BY day) AS prev_amount,
  LEAD(amount) OVER (ORDER BY day) AS next_amount
FROM sales
ORDER BY day;
```

Save it as `frames.sql` and run `psql -f frames.sql` against your disposable database.

#### Step 1: Running total (mark, then write)

For `day = 4`, which rows should be added? Days 1, 2, 3, and 4: everything from the start through the current row. Marked on the table:

| day | amount | feeds day 4's total? |
| --- | --- | --- |
| 1 | 10 | yes |
| 2 | 20 | yes |
| 3 | 20 | yes |
| 4 | 30 | yes (current row) |
| 5 | 40 | no |

Now write that rule: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. *Unbounded preceding* means "from the first row of the partition". *Current row* means "up to and including me". Day 4's total is $10+20+20+30=80$.

#### Step 2: Moving average over 3 rows

For `day = 4` we want the current row and the two rows before it: days 2, 3, 4. The frame is `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`, and the result is $\frac{20+20+30}{3}\approx 23.33$.

At `day = 1` only one row exists, so the frame is just that row and the average is 10. Frames are *clipped* at partition edges, not padded with zeros. At `day = 3` the value is $\frac{10+20+20}{3}\approx 16.67$.

#### Step 3: The frame as a picture

The same five rows, with the second row (the first tied 20) as the current row. The two brackets show what `ROWS` and `RANGE` each include:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="(svg_diagram) ROWS versus RANGE frame for the first tied row" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
 <title>(svg_diagram) ROWS versus RANGE frame for the first tied row</title>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <rect x="40" y="40" width="90" height="44" />  
 <rect x="150" y="40" width="90" height="44" stroke-width="4" />  
 <rect x="260" y="40" width="90" height="44" />  
 <rect x="370" y="40" width="90" height="44" />  
 <rect x="480" y="40" width="90" height="44" />  
 <path d="M40 118 H240 M40 112 V124 M240 112 V124" />  
 <path d="M40 170 H350 M40 164 V176 M350 164 V176" stroke-dasharray="6 4" />  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="85" y="68">10</text>  
 <text x="195" y="68">20</text>  
 <text x="305" y="68">20</text>  
 <text x="415" y="68">30</text>  
 <text x="525" y="68">40</text>  
 <text x="85" y="30">row 1</text>  
 <text x="195" y="30">row 2 (current)</text>  
 <text x="305" y="30">row 3 (peer)</text>  
 <text x="415" y="30">row 4</text>  
 <text x="525" y="30">row 5</text>  
 <text x="140" y="142">ROWS frame: rows 1-2, total 30</text>  
 <text x="195" y="198">RANGE frame: rows 1-3 (tied peer pulled in), total 50</text>  
 </g>  
</svg>

The bold box is the current row. `ROWS` stops at the current row's *position*. `RANGE` stops after the last row that ties with it.

#### Step 4: `LAG` and `LEAD`

`LAG(amount)` returns `amount` from the previous row **in the window's `ORDER BY` order**. `LEAD(amount)` returns it from the next row. Our result columns:

| day | amount | running_total | avg_3 (rounded) | prev_amount | next_amount |
| --- | --- | --- | --- | --- | --- |
| 1 | 10 | 10 | 10.00 | NULL | 20 |
| 2 | 20 | 30 | 15.00 | 10 | 20 |
| 3 | 20 | 50 | 16.67 | 20 | 30 |
| 4 | 30 | 80 | 23.33 | 20 | 40 |
| 5 | 40 | 120 | 30.00 | 30 | NULL |

There is no previous row for day 1 and no next row for day 5, so you get `NULL`. This is the missing-value `NULL` you already know, and `COALESCE(LAG(amount) OVER (ORDER BY day), 0)` replaces it with 0. An optional second argument sets the distance: `LAG(amount, 2)` reads two rows back.

### Misconceptions, Refuted with Traces

**Misconception 1: "A running `SUM` always advances one row at a time."** Run this on the same data:

```sql
SELECT day, amount,
  SUM(amount) OVER (ORDER BY amount) AS default_total,
  SUM(amount) OVER (ORDER BY amount, day
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rows_total
FROM sales ORDER BY amount, day;
```

| day | amount | default_total | rows_total |
| --- | --- | --- | --- |
| 1 | 10 | 10 | 10 |
| 2 | 20 | **50** | 30 |
| 3 | 20 | **50** | 50 |
| 4 | 30 | 80 | 80 |
| 5 | 40 | 120 | 120 |

The default frame (written out, `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) jumps over both tied rows at once. The `ROWS` version steps one row at a time because adding `day` to the `ORDER BY` breaks the tie, which makes the order deterministic.

**Misconception 2: "`LAG` reads the previously stored row of the table."** A table is a bag with no order, so there is no "stored previous row" to read. Change only the window order:

```sql
SELECT day, amount,
  LAG(amount) OVER (ORDER BY day DESC) AS prev_in_window
FROM sales ORDER BY day;
```

Results for days 1 to 5: `20, 20, 30, 40, NULL`. In a descending window, the "previous" row for day 4 is day 5, so `prev_in_window` is 40. The outer `ORDER BY day` only sorts the output and has no effect on `LAG`.

### Faded Example

Two shops, each with its own partition. Fill in the two blanks, then compute all twelve output cells.

```sql
WITH sales AS (
  SELECT 'A' AS shop, 1 AS day, 10 AS amount
  UNION ALL SELECT 'A', 2, 30
  UNION ALL SELECT 'A', 3, 20
  UNION ALL SELECT 'B', 1, 5
  UNION ALL SELECT 'B', 2, 5
  UNION ALL SELECT 'B', 3, 15
)
SELECT shop, day, amount,
  SUM(amount) OVER (PARTITION BY shop ORDER BY day
        ROWS BETWEEN ___ AND CURRENT ROW) AS two_day_sum,
  amount - LAG(amount) OVER (PARTITION BY ___ ORDER BY day) AS change
FROM sales ORDER BY shop, day;
```

`two_day_sum` should add the current row and the one before it. `change` should compare each row to the previous day *within the same shop*.

> [!question] Fill the blanks and the table
>
> 1. What goes in each blank?
> 2. What are `two_day_sum` and `change` for each of the six rows?
>
> > [!check]- Answer & Why  
> > **Blanks:** `1 PRECEDING` and `shop`.
> >
> > | shop | day | two_day_sum | change |
> > | --- | --- | --- | --- |
> > | A | 1 | 10 | NULL |
> > | A | 2 | 40 | 20 |
> > | A | 3 | 50 | -10 |
> > | B | 1 | 5 | NULL |
> > | B | 2 | 10 | 0 |
> > | B | 3 | 20 | 10 |
> >
> > The first row of each shop has no earlier row in its partition. Its frame is clipped to itself (10 and 5), and `LAG` gives `NULL`, so `amount - NULL` is `NULL`. Shop B's day 1 does not see shop A's day 3 because `PARTITION BY shop` walls the partitions off from each other. If the second blank were left out, `LAG` would treat all six rows as one sequence, and B's day 1 would wrongly compare to A's day 3.

### Boundary Conditions & Failure Modes

| Situation | What happens | Fix |
| --- | --- | --- |
| `ORDER BY` present, no frame written | Default is `RANGE` up to the current row, **including peers** | Write `ROWS BETWEEN ...` for strict row-by-row stepping |
| `ROWS` frame with ties in the order key | Which tied row comes first is not guaranteed, so totals on tied rows can vary between runs | Add a tie-breaker column to the window `ORDER BY` |
| No `ORDER BY` in the window | Every row is a peer of every other row, so the default frame is the **whole partition** | Add `ORDER BY` for a running total |
| `ROWS 2 PRECEDING` when dates are missing | Counts rows, not days, so a "3-day average" can span 5 calendar days | Make sure there is one row per day first |
| Frame near partition edges | Clipped: fewer rows are averaged, not padded with zeros | Decide whether partial windows are acceptable |
| A frame clause on `LAG`/`LEAD` | `LAG` and `LEAD` ignore the frame; they count positions in the partition's window order | Choose the offset instead: `LAG(x, 2)` |
| `LAG` across partitions | Never crosses `PARTITION BY` boundaries | Remove the partition if you want a global previous row |

### Exit Check (Unassisted Problem & Transfer)

Use this table, `readings(minute, kb)`, built with the same `WITH ... UNION ALL` pattern:

| minute | kb |
| --- | --- |
| 1 | 4 |
| 2 | 6 |
| 2 | 10 |
| 3 | 8 |

> [!question] Unassisted problem
>
> 1. A colleague writes `SUM(kb) OVER (ORDER BY minute)`. Compute its four outputs, in the table's row order.
> 2. Rewrite the window so each row's total counts only rows up to itself, with ties broken by smaller `kb` first. Write the full `OVER (...)` clause and compute the four outputs.
>
> > [!check]- Answer & Why
> >
> > 1. **4, 20, 20, 28.** The two minute-2 rows are peers, so each sees both: $4+6+10=20$. Minute 3 adds 8 for 28.
> > 2. `SUM(kb) OVER (ORDER BY minute, kb ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` gives **4, 10, 20, 28**. The tie-breaker `kb` makes the order deterministic, and `ROWS` stops at the current position, so the 6-row sees only $4+6=10$ while the 10-row sees $4+6+10=20$.

> [!question] Transfer  
> On the same four rows, ordered by `minute, kb`:
>
> 1. Write a centered 3-row average: each row with the row before and the row after it. Give the four values (to 2 decimals).
> 2. Write `LEAD(kb) - kb` for the same order and give the four values.
>
> > [!check]- Answer & Why
> >
> > 1. `AVG(kb) OVER (ORDER BY minute, kb ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)` gives **5.00, 6.67, 8.00, 9.00**. The edge rows are clipped to two rows: $\frac{4+6}{2}=5$ and $\frac{10+8}{2}=9$. The middle rows see three: $\frac{4+6+10}{3}\approx 6.67$ and $\frac{6+10+8}{3}=8$. A frame can reach *forward* with `FOLLOWING`, not just backward.
> > 2. `LEAD(kb) OVER (ORDER BY minute, kb) - kb` gives **2, 4, -2, NULL**: $6-4$, $10-6$, $8-10$, and no next row for the last one. `LEAD` follows the window order, which here has ties broken by `kb`.

### Retention Anchors

**Decision triggers**

- "Total so far" means `SUM(...) OVER (ORDER BY ...)`. If ties are possible, write `ROWS` and add a tie-breaker.
- "Average of the last N" means `ROWS BETWEEN N-1 PRECEDING AND CURRENT ROW`.
- "Compare to the previous or next row" means `LAG` or `LEAD`.
- A comparison per group means `PARTITION BY`.

**Invariants**

- Window functions never remove rows; a frame is a sub-bag chosen *per row*.
- Frame and `LAG`/`LEAD` positions are all defined by the window's `ORDER BY`, never by storage order.
- Default frame with `ORDER BY`: `RANGE` from the start through the current row's peers. Without `ORDER BY`: the whole partition.

**Common error traps**

- Reading a tied running total as a bug when it is the default `RANGE` behavior.
- Forgetting that `ROWS 2 PRECEDING` counts rows, not days.
- Forgetting `PARTITION BY` on `LAG`, which silently compares across groups.
- Expecting `LAG` to follow the outer `ORDER BY` instead of the window's `ORDER BY`.
