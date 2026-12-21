## Plan Trees and the Pull Model

### Advance Organizer

Here is where this unit sits in the course:

| Earlier question | Where you met it | What is added now |
| --- | --- | --- |
| What does a query **mean**? | Logical order of a query | How the server actually **runs** it |
| How is **one table** read? | Pages, access paths, first `EXPLAIN` | How that reading connects to sorting, limiting and combining |

Three refreshers:

- **Logical order:** a query's meaning is defined as `FROM`, then `WHERE`, grouping, `SELECT`, `ORDER BY` and finally `LIMIT`.
- **Tree:** one root at the top, each other node has one parent, and a node with no children is a leaf.
- **Access path:** the way a table is read, such as a Seq Scan (every page in turn) or an Index Scan (follow an index to the rows).

**The problem this unit solves:** two queries can both end in `LIMIT 2`, yet one looks at three rows and the other at the whole table. You will learn to tell which is which from the shape of the plan.

A **plan** is the method PostgreSQL chooses for answering one query. The part of the server that chooses it is called the **planner**.

---

This table is used throughout the unit. Assume a scan visits the rows in `id` order. That is a tracing assumption, not a promise SQL makes.

**`orders`**

| id | status | amount |
| --- | --- | --- |
| 1 | open | 40 |
| 2 | paid | 90 |
| 3 | paid | 15 |
| 4 | open | 70 |
| 5 | paid | 60 |
| 6 | paid | 85 |
| 7 | open | 20 |
| 8 | paid | 55 |

> [!question] Entry Prediction  
> With no indexes, how many of the 8 rows must the server examine for each query?
>
> 
>
```sql
-- Query A
SELECT id FROM orders WHERE status = 'paid' LIMIT 2;

-- Query C
SELECT id FROM orders WHERE status = 'paid' ORDER BY amount DESC LIMIT 2;
```
>
> Write down two numbers before reading on.

> [!check]- Answer & Why  
> **A examines 3 rows. C examines all 8.**
>
> A wants any two paid rows, and rows 2 and 3 supply them. C wants the two *largest* paid amounts, and the server cannot know which are largest until it has seen every paid row. Both say `LIMIT 2`, so `LIMIT` alone does not decide the work.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The plan is a tree of small workers

For Query A, PostgreSQL's plan looks like this:

```text
 Limit
   ->  Seq Scan on orders
         Filter: (status = 'paid'::text)
```

Read it as follows:

- The first line is the **root**.
- An indented `->` line is a **child** of the node above it.
- A line without `->`, such as `Filter:`, is a detail *of a node*, not a node itself.
- `::text` only states the data type of `'paid'`.

This structure is an **operator tree**. Each node is an **operator**: a small worker that does one job and passes rows to its parent.

#### Step 2: Workers act only when asked

Every operator answers one request: **"Give me your next row."** It replies with one row, or with "done". This is **row-at-a-time pull**: the parent pulls rows out of the child, one per request.

```mermaid
flowchart TD
    C["Client (psql)"]
    L["Limit 2 (root)"]
    S["Seq Scan on orders (leaf)<br/>Filter: status = 'paid'"]
    T[("orders table pages")]
    C -- "1. request" --> L
    L -- "2. next row?" --> S
    S -- "3. read" --> T
    T -- "4. stored rows" --> S
    S -- "5. one passing row" --> L
    L -- "6. one row" --> C
```

Requests travel **down** the tree. Rows travel **up**.

#### Worked Example 1: Query A, request by request

| Step | What happens | Why | Limit's count |
| --- | --- | --- | --- |
| 1 | Limit asks Seq Scan for a row | Limit has given 0 of 2 | 0 |
| 2 | Scan reads row 1 (open) and rejects it | The filter is not TRUE, so the scan keeps going | 0 |
| 3 | Scan reads row 2 (paid) and returns `id 2` | It found one passing row, so it **pauses here** | 1 |
| 4 | Limit asks again | Limit has given 1 of 2 | 1 |
| 5 | Scan resumes at row 3 (paid) and returns `id 3` | It remembers its position | 2 |
| 6 | Limit is asked again and replies "done" | It has given 2, so it **does not ask the scan** | 2 |

Rows 4 to 8 are never examined. The scan examined 3 rows, returned 2 and removed 1.

The same behavior in pseudocode:

```text
Limit.next():
    if given == 2: return DONE          # child is not asked
    row = child.next()
    if row is DONE: return DONE
    given = given + 1
    return row

SeqScan.next():
    while an unread row exists:
        row = read the next row
        if filter(row) is TRUE:         # FALSE and UNKNOWN are both rejected
            return the wanted columns
    return DONE
```

#### Worked Example 2: Query C, where one node must collect everything

```text
 Limit
   ->  Sort
         Sort Key: amount DESC
         ->  Seq Scan on orders
               Filter: (status = 'paid'::text)
```

```mermaid
sequenceDiagram
    participant L as Limit
    participant O as Sort
    participant S as Seq Scan
    L->>O: next row?
    loop until Seq Scan reports done
        O->>S: next row?
        S-->>O: one paid row, or done
    end
    Note over O: put collected rows in order
    O-->>L: id 2
    L->>O: next row?
    O-->>L: id 6
    Note over L: 2 rows given, stop asking
```

1. Limit asks Sort for its first row.
2. Sort cannot answer yet, because a row it has not seen might have a larger amount.
3. So Sort pulls from the scan until "done". It receives ids 2 (90), 3 (15), 5 (60), 6 (85) and 8 (55).
4. Sort orders them: 90, 85, 60, 55, 15.
5. It returns `id 2`, then `id 6`. Limit then stops.

The scan examined all 8 rows. Sort took in 5 rows and handed up only 2.

#### Step 3: The general rule

- A **streaming** operator can return a row before its child has run out. It reads only as far as that row requires. `Seq Scan` and `Limit` behave this way.
- A **blocking** operator must read its child's *entire* input before returning its first row. A full `Sort` behaves this way.

The invariant to remember:

> **No request, no work.** When a parent stops asking, everything beneath it stops where it is. A blocking operator has already drained its own input by then, so that work cannot be saved.

#### Step 4: Matching SQL to a plan tree

| SQL piece | What you usually see in the plan |
| --- | --- |
| A table in `FROM` | A scan node, at a leaf |
| `WHERE` on that table | A `Filter:` or `Index Cond:` line **inside** the scan node |
| `SELECT` column list | No node of its own |
| `ORDER BY` | A `Sort` node, unless a child already delivers that order |
| `count(*)` without `GROUP BY` | An `Aggregate` node |
| `UNION ALL` | An `Append` node with one child per branch |
| `LIMIT` | A `Limit` node at or near the root |

#### Faded Example

> [!question] Faded 1: finish the trace  
> `SELECT id FROM orders WHERE amount > 50 LIMIT 3;`
>
| Request | Rows examined | Returned |
| --- | --- | --- |
| 1st | row 1 (40) rejected, row 2 (90) passes | `id 2` |
| 2nd | ______ | ______ |
| 3rd | ______ | ______ |
>
> How many rows are examined in total, and how many are removed by the filter?

> [!check]- Answer & Why
>
> - 2nd request: row 3 (15) is rejected and row 4 (70) passes, so `id 4` is returned.
> - 3rd request: row 5 (60) passes, so `id 5` is returned.
>
> The scan examines **5 rows** and removes **2**. The Limit node now has its 3 rows, so it never asks for row 6. Each request resumes where the previous one paused; the scan does not restart.

> [!question] Faded 2: fill in the tree  
> `SELECT id FROM orders WHERE amount > 50 ORDER BY amount LIMIT 3;`
>
> 
>
```text
 ________
   ->  ________
         Sort Key: amount
         ->  Seq Scan on orders
               Filter: (amount > 50)
```
>
> Name the two missing nodes. Then give the rows examined and the ids returned.

> [!check]- Answer & Why  
> The root is `Limit` and its child is `Sort`. **All 8 rows** are examined. The ids returned are **8, 5, 4** (amounts 55, 60, 70).
>
> Sort is blocking, so it pulls the scan dry. The smallest passing amount sits in the last row, which shows why stopping early would give a wrong answer.

---

### First-Principles Mechanism & Misconceptions

#### Why pull one row at a time?

Suppose instead that each node produced its whole output before its parent began. The server would have to hold every in-between result, and the scan would already have finished before `LIMIT` could say "enough".

With pull, a streaming node needs to hold only the row it is working on and its current position. Stopping early needs no special shortcut: the parent simply makes no further request.

A blocking node exists because of **what the answer requires**. The last input row could be the one that belongs first in sorted order, or could change a `count(*)`.

#### Misconception 1: "Each node finishes before its parent starts"

**Predict:** under this belief, how far has the scan in Query A got when Limit receives its first row?

**Refute:** the belief says row 8. The trace says row 2. The Limit node started *first*, and its request is what caused the scan to run.

**Repair:** a parent and child take turns. Execution starts with a request at the root, while the first row starts at a leaf. Only a blocking node makes its parent wait for all of its input.

A blocking node also does not turn the nodes below it into blocking ones. In Query C, the scan still hands rows to Sort one at a time.

#### Misconception 2: "LIMIT always makes a query cheap"

**Predict:** how many rows are examined by `SELECT id FROM orders WHERE status = 'refunded' LIMIT 2;`?

**Refute:** all **8**. The plan is fully streaming, but no row passes. The scan keeps searching until it runs out. Query C also examines all 8, for a different reason: its Sort is blocking.

**Repair:** ask two questions.

1. Is there a blocking node between `Limit` and the data? If so, its input is read in full.
2. If not, how far must the scan travel to find enough passing rows?

#### See it run

Run this in your disposable database with `psql`. `generate_series(1, 1000)` produces the numbers 1 to 1000 as rows, and `%` gives a remainder. The `SET LOCAL` line turns off parallel helpers so that one process does all the work.

```sql
BEGIN;
SET LOCAL max_parallel_workers_per_gather = 0;
CREATE TABLE demo (id int, amount int);
INSERT INTO demo
SELECT g, (g * 37) % 100 FROM generate_series(1, 1000) AS g;

-- Run A
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT id FROM demo WHERE id % 10 = 0 LIMIT 3;

-- Run B
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT id FROM demo WHERE id % 10 = 0 ORDER BY amount DESC, id LIMIT 3;

-- Run C
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT id FROM demo WHERE id = 5000 LIMIT 3;

ROLLBACK;
```

`ANALYZE` here means "really run the query and report what happened". In the output, `actual rows` is the number of rows a node **returned to its parent**. Ignore `loops=`, which is 1 throughout this unit.

> [!question] Predict before running  
> For each run, how many rows does the Seq Scan **examine**? For Run B, what `actual rows` will the Sort node show?

> [!check]- Answer & Why  
> Newer PostgreSQL versions may print `rows=3.00` instead of `rows=3`.
>
> **Run A** examines 30 rows (3 returned + 27 removed):
>
> 
>
```text
 Limit (actual rows=3 loops=1)
   ->  Seq Scan on demo (actual rows=3 loops=1)
         Filter: ((id % 10) = 0)
         Rows Removed by Filter: 27
```
>
> **Run B** examines 1000 rows (100 returned + 900 removed):
>
> 
>
```text
 Limit (actual rows=3 loops=1)
   ->  Sort (actual rows=3 loops=1)
         Sort Key: amount DESC, id
         Sort Method: top-N heapsort  Memory: ...
         ->  Seq Scan on demo (actual rows=100 loops=1)
               Filter: ((id % 10) = 0)
               Rows Removed by Filter: 900
```
>
> Sort shows 3 because only 3 rows were pulled **from** it, although it read 100. `top-N heapsort` means it kept only the best few while reading. That saves memory, but it still reads every input row.
>
> **Run C** examines 1000 rows and returns 0:
>
> 
>
```text
 Limit (actual rows=0 loops=1)
   ->  Seq Scan on demo (actual rows=0 loops=1)
         Filter: (id = 5000)
         Rows Removed by Filter: 1000
```
>
> Nothing matches, so `LIMIT` never gets a reason to stop.

#### Where this model applies, and where it needs care

- It describes PostgreSQL's ordinary query execution. Some other database engines pass rows in groups or drive them upward from the leaves.
- With parallel helpers on, several processes each run part of the tree, so the exact stopping point is harder to predict.
- "Streaming" describes *when* rows can come out, not whether the query is fast.
- Some operators fall in between. PostgreSQL's `Incremental Sort` releases rows group by group when its input already arrives partly ordered.
- `psql` normally displays a result after receiving all of it, so you will not watch rows appear one by one.

---

### Contrasting Cases

All cases use the 8-row `orders` table.

| Case | Query ending | Plan, root first | Rows examined | Reason |
| --- | --- | --- | --- | --- |
| A | `WHERE status='paid' LIMIT 2` | Limit → Seq Scan | 3 | Streaming, early matches |
| B | `WHERE status='refunded' LIMIT 2` | Limit → Seq Scan | 8 | Streaming, no matches |
| C | `WHERE status='paid' ORDER BY amount DESC LIMIT 2` | Limit → Sort → Seq Scan | 8 | Sort blocks |
| D | Same SQL as C, using an index on `amount` | Limit → Index Scan Backward | 2 | Index already gives the order |
| E | `SELECT count(*) FROM orders LIMIT 2` | Limit → Aggregate → Seq Scan | 8 | A count needs every row |

**C versus D** is the key contrast. The SQL is identical. In D, the scan walks the index from the largest amount downward, finds 90 (paid) and 85 (paid), and is never asked again. No Sort is needed. On a table this small the planner would probably not choose the index, so treat D as an assumed plan.

#### A tree with two branches: `UNION ALL`

```sql
SELECT id FROM orders WHERE status = 'open'
UNION ALL
SELECT id FROM orders WHERE status = 'paid'
LIMIT 2;
```

```text
 Limit
   ->  Append
         ->  Seq Scan on orders
               Filter: (status = 'open'::text)
         ->  Seq Scan on orders orders_1
               Filter: (status = 'paid'::text)
```

`Append` streams its first child, then its second. The first branch yields ids 1 and 4, so the second branch **never runs**. (`orders_1` is just a label that tells the two scans apart.)

#### One branch blocks, the other streams

Suppose each order also has a `customer_id` pointing to a 3-row `customers` table. One possible plan for joining them with `LIMIT 2` is:

```text
 Limit
   ->  Hash Join
         Hash Cond: (o.customer_id = c.id)
         ->  Seq Scan on orders o
         ->  Hash
               ->  Seq Scan on customers c
```

The `Hash` node places **all** customer rows into a hash table (buckets chosen by a hash of `id`) before any joined row can come out. The `orders` scan is pulled only as far as needed. If every order has a matching customer, the server reads 3 customers and 2 orders.

#### Non-example

The line `Filter: (status = 'paid'::text)` is **not** a child operator. It receives no requests of its own. It is a test the scan applies before returning a row. Likewise, the written order of SQL clauses is not the shape of the tree.

---

### Exit Check (Unassisted Production)

Answer each one without looking back.

> [!question] 1. Mechanism recall  
> Explain in your own words how `LIMIT` stops a scan early, and why a full `Sort` between them prevents it.

> [!check]- Answer & Why  
> Rows are produced only on request. Once Limit has its quota, it stops requesting, so the scan stays paused and never reads further. A Sort cannot return its first row until it knows no unseen row belongs before it. It therefore requests rows until the scan says "done", before Limit receives anything.

> [!question] 2. Discrimination  
> Each plan sits under a `Limit`. Which children can let the server stop before reading all the data?
>
> 1. `Seq Scan` with a filter that many early rows pass
> 2. `Sort` over a `Seq Scan`
> 3. `Index Scan Backward`
> 4. `Aggregate` (a plain `count(*)`) over a `Seq Scan`

> [!check]- Answer & Why  
> **1 and 3.** Both can return rows before running out of input. Plans 2 and 4 have a blocking node that must read everything first. For plan 4, the single output row is only correct after the last input row has been counted.

> [!question] 3. Draw and trace  
> For `SELECT id FROM orders WHERE status = 'open' ORDER BY amount DESC LIMIT 2;`, draw the tree and count the rows examined in two situations: (a) no index, (b) the plan walks an index on `amount` backward.

> [!check]- Answer & Why  
> **(a)** Limit → Sort → Seq Scan (filter on status). It examines **8** rows and returns ids 4, 1.
>
> **(b)** Limit → Index Scan Backward (filter on status). In amount order the rows are 90 ✗, 85 ✗, 70 ✓, 60 ✗, 55 ✗, 40 ✓. It examines **6** rows.
>
> The index removes the Sort, but it does not index `status`, so rejected rows still have to be visited.

> [!question] 4. Novel transfer  
> `events` has 1,000,000 rows, 100 per page, scanned in order with no index. How many **pages** does `SELECT * FROM events WHERE kind = 'error' LIMIT 10;` read if:
>
> - (a) every 1,000th row is an error?
> - (b) the only errors are the last 500 rows?

> [!check]- Answer & Why  
> **(a) 100 pages.** The 10th error is row 10,000, which is the last row on page 100.
>
> **(b) 9,996 pages** out of 10,000. The first error is row 999,501, so the 10th is row 999,510. Dividing by 100 and rounding up gives page 9,996.
>
> Both cases return 10 rows from the same streaming plan. The **position of the matches** sets the cost.

> [!question] 5. Spiral link  
> The logical order of a query puts `LIMIT` last. How can a Seq Scan stop early without contradicting that? What does it mean for your first `EXPLAIN` lesson, where a Seq Scan read every page?

> [!check]- Answer & Why  
> The logical order defines **which result is correct**, not when each piece of work happens. The server may mix the steps as long as the result fits that definition. With no `ORDER BY`, any 2 passing rows are a valid answer, so it can stop once it has them. With `ORDER BY`, the order must be established before rows are taken, either by a Sort or by an index.
>
> A Seq Scan reads every page **when it is pulled until "done"**. A parent that stops asking can leave later pages unread.

---

### Retention Anchors

**Primitives**

- **Operator tree:** the plan, as nodes that pass rows from child to parent.
- **Row-at-a-time pull:** a parent asks for one row, and the child replies with a row or "done".
- **Streaming:** can return rows before its input is used up.
- **Blocking:** must use up its input before returning the first row.

**Causal edges**

- No request → no work.
- `Limit` satisfied → stops asking → the streaming nodes below pause for good.
- Blocking node → reads its whole input → `LIMIT` above cannot save that reading.
- Index supplies the order → no Sort needed → early stopping becomes possible.
- Few or late matches → a streaming scan still travels far.

**Refuted misconceptions**

- ✗ "Each node finishes before its parent starts." Streaming parents and children take turns.
- ✗ "`LIMIT` always makes a query cheap." Check for blocking nodes, then ask where the matches are.

**Next:** Nested Loop Joins looks inside one kind of two-child node and follows how it pulls rows from both children.
