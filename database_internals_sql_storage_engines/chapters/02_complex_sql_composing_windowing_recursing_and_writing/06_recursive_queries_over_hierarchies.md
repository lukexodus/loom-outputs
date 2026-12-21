## Recursive Queries over Hierarchies

### Advance Organizer

**Goal.** By the end you can trace a recursive query round by round, say exactly why it stops, and stop it from looping on bad data.

**Refreshers**

- **Common Table Expression (CTE), ch02.it03:** a `WITH name AS (...)` clause gives a query result a name that later parts of the statement can read.
- **Set operations, ch01.it06:** `UNION ALL` stacks two compatible results and keeps duplicates, while `UNION` removes them.
- **Graphs, ch00.it07:** a directed graph is a set of nodes joined by one-way arrows (edges), and a cycle is a path that returns to a node it already visited.

**When this procedure applies.** Use it when you must follow links **an unknown number of times**: course prerequisites, folders inside folders, or parts made of smaller parts. Such layered structures are often called **hierarchies**.

**The running example.** Each arrow below means "requires".

```mermaid
graph TD
  CS301 --> CS201
  CS301 --> CS210
  CS201 --> CS101
  CS210 --> CS101
  CS101 --> MATH100
  CS220 --> CS101
```

This is not a tree, because three arrows point into `CS101`. It is a directed graph with no cycle. In a table, we store one row per arrow: `prereq(course, needs)`.

> [!question] Entry Prediction  
> You want **everything** `CS301` requires, directly or indirectly. You join `prereq` to itself once, to get "the prerequisites of the prerequisites of CS301". Which required courses does this miss?

> [!check]- Answer & Why  
> One self-join reaches exactly two arrows away, so it returns only `CS101` (twice, once through each middle course). It misses `CS201` and `CS210` (one arrow away) and `MATH100` (three arrows away).
>
> Adding more joins does not fix the real problem: each join covers one fixed distance, and you do not know the longest distance in advance. You need a query that repeats **until there is nothing left to follow**.

### Conceptual Why + Worked Example

#### Step 1: Walk it by hand

1. Start: `CS301` directly requires `CS201` and `CS210`.
2. Look up only those two newest courses: each requires `CS101`.
3. Look up only the newest finds, `CS101`: it requires `MATH100`.
4. Look up `MATH100`: it requires nothing. Stop.

You never went back to re-read older finds. The database does the same thing.

#### Step 2: The same walk in SQL

Save this as `walk.sql` and run `psql -d scratch -f walk.sql`, replacing `scratch` with your disposable database. `VALUES` types literal rows straight into the query, so nothing is created or changed in the database.

```sql
WITH RECURSIVE
prereq(course, needs) AS (
  VALUES ('CS301','CS201'), ('CS301','CS210'),
         ('CS201','CS101'), ('CS210','CS101'),
         ('CS101','MATH100'), ('CS220','CS101')
),
chain(needs, via, depth) AS (
  -- anchor member: where the walk starts
  SELECT needs, course, 1
  FROM prereq
  WHERE course = 'CS301'

  UNION ALL

  -- recursive member: take one more arrow
  SELECT p.needs, p.course, c.depth + 1
  FROM chain AS c
  JOIN prereq AS p ON p.course = c.needs
)
SELECT needs, via, depth
FROM chain
ORDER BY depth, needs, via;
```

| Piece | What it does | Why it is needed |
| --- | --- | --- |
| `RECURSIVE` | Lets a CTE in this list refer to itself | PostgreSQL rejects the self-reference without it |
| **Anchor member** | The `SELECT` that does *not* mention `chain` | It supplies the first rows, so there is something to extend |
| **Recursive member** | The `SELECT` that *does* mention `chain` | It turns the latest rows into the next rows |
| `p.course = c.needs` | Matches the course just found to its own requirements | This is "follow the next arrow" |
| `c.depth + 1` | Counts arrows from the start | It records how far away each find is |

#### Step 3: The working table

The **working table** holds only the rows produced by the **latest** round. Each round is called an **iteration**, and we number the anchor as iteration 0.

```mermaid
graph TD
  A["Run anchor member once"] --> B["Put its rows in the result AND the working table"]
  B --> C{"Is the working table empty?"}
  C -->|No| D["Run recursive member, reading ONLY the working table"]
  D --> E["Append the new rows to the result"]
  E --> F["Replace the working table with just the new rows"]
  F --> C
  C -->|Yes| G["Stop. The outer query reads the whole result"]
```

So the name `chain` means two different things:

- **Inside** the recursive member, it is the working table (latest rows only).
- **Outside**, in the final `SELECT`, it is the complete result.

#### Step 4: Trace every iteration

Rows are written as `(needs, via, depth)`.

| Iteration | Working table going in | New rows produced | Result size afterward |
| --- | --- | --- | --- |
| 0 (anchor) | none | `(CS201,CS301,1)`, `(CS210,CS301,1)` | 2 |
| 1 | the two depth-1 rows | `(CS101,CS201,2)`, `(CS101,CS210,2)` | 4 |
| 2 | the two depth-2 rows | `(MATH100,CS101,3)`, `(MATH100,CS101,3)` | 6 |
| 3 | the two depth-3 rows | none | 6, then stop |

`CS220` never appears. It requires `CS101`, but the walk only follows arrows **forward** from what it has found.

**Grain check.** The result has 6 rows but only 4 different courses. One row means **one path** from `CS301`, not one course. `MATH100` appears twice because there are two routes to it. For one row per course, replace the final `SELECT` with:

```sql
SELECT needs, min(depth) AS nearest
FROM chain
GROUP BY needs
ORDER BY nearest, needs;
```

This returns `CS201 1`, `CS210 1`, `CS101 2`, `MATH100 3`.

#### Misconception 1: "The recursive member sees every row produced so far"

It does not. Suppose it did. At iteration 2 it would read the depth-1 rows again and produce the `CS101` rows again. Every later round would do the same, so the query would never run out of new rows, even on this cycle-free graph. It does stop, after iteration 3, because older rows have left the working table.

#### Step 5: A cycle, and a guard against it

Now take bad data: `A` requires `B`, `B` requires `C`, and `C` requires `A`. Without protection, the working table holds `B`, then `C`, then `A`, then `B` again, and is never empty.

A **cycle guard** is a rule that refuses to revisit a node already on the current path. To apply it, each row carries its own history in an **array**, which is an ordered list held in a single column value.

```sql
WITH RECURSIVE
prereq(course, needs) AS (
  VALUES ('A','B'), ('B','C'), ('C','A')
),
chain(needs, depth, path) AS (
  SELECT needs, 1, ARRAY[course, needs]   -- history starts as {A,B}
  FROM prereq
  WHERE course = 'A'

  UNION ALL

  SELECT p.needs, c.depth + 1,
         c.path || p.needs                -- || appends to the list
  FROM chain AS c
  JOIN prereq AS p ON p.course = c.needs
  WHERE p.needs <> ALL (c.path)           -- the guard
)
SELECT needs, depth, path FROM chain ORDER BY depth;
```

`p.needs <> ALL (c.path)` is true only if the next course differs from **every** course in the list.

| Iteration | Candidate | Already on path? | Row kept |
| --- | --- | --- | --- |
| 0 | `B` | anchor | `B, 1, {A,B}` |
| 1 | `C` | no | `C, 2, {A,B,C}` |
| 2 | `A` | **yes** | none |

Iteration 2 produces nothing, so the walk stops with two rows.

#### Step 6: The built-in `CYCLE` clause

PostgreSQL 14 and newer can keep the history for you. Keep the same `prereq` rows, remove the manual `path` and guard, and add one line after the CTE's closing parenthesis:

```sql
WITH RECURSIVE
prereq(course, needs) AS (
  VALUES ('A','B'), ('B','C'), ('C','A')
),
chain(needs, depth) AS (
  SELECT needs, 1 FROM prereq WHERE course = 'A'
  UNION ALL
  SELECT p.needs, c.depth + 1
  FROM chain AS c
  JOIN prereq AS p ON p.course = c.needs
)
CYCLE needs SET is_cycle USING path
SELECT needs, depth, is_cycle, path FROM chain ORDER BY depth;
```

Read the new line as: watch `needs`, flag repeats in a column named `is_cycle`, and keep the history in a column named `path`.

| needs | depth | is_cycle | path |
| --- | --- | --- | --- |
| B | 1 | f | {(B)} |
| C | 2 | f | {(B),(C)} |
| A | 3 | f | {(B),(C),(A)} |
| B | 4 | **t** | {(B),(C),(A),(B)} |

The two methods give different row counts. `CYCLE` records only values of `needs` from rows in `chain`, so the starting course `A` is not in the history at first. It notices the loop when `B` repeats. It also **outputs** that repeating row, flagged `t`, and then does not extend it. Add `WHERE NOT is_cycle` to the final `SELECT` to hide flagged rows.

### Faded Example

> [!question] Part A: Walk the other direction  
> Using the six-arrow course graph, find every course that **depends on** `CS101`, directly or indirectly. Fill blanks A to D, then list the rows added at each iteration. Assume the same `prereq` CTE as Step 2.
>
> 
>
```sql
unlocks(course, depth) AS (
  SELECT course, 1
  FROM prereq
  WHERE ___A___ = 'CS101'
  UNION ALL
  SELECT ___B___, u.depth + ___C___
  FROM unlocks AS u
  JOIN prereq AS p ON ___D___ = u.course
)
SELECT course, depth FROM unlocks ORDER BY depth, course;
```

> [!check]- Answer & Why  
> **A** = `needs`, **B** = `p.course`, **C** = `1`, **D** = `p.needs`.
>
> To walk against the arrows, match the course you found to the `needs` end of an arrow and output the `course` end.
>
| Iteration | New rows |
| --- | --- |
| 0 | `(CS201,1)`, `(CS210,1)`, `(CS220,1)` |
| 1 | `(CS301,2)` from `CS201`, `(CS301,2)` from `CS210` |
| 2 | none, so stop |
>
> There are 5 rows and 4 different courses. `CS220` contributes nothing at iteration 1 because no course requires it.

> [!question] Part B: Supply the guard  
> The arrows are `X → Y`, `Y → X`, and `Y → Z`. Starting at `X`, fill blanks E and F, then give the final rows.
>
> 
>
```sql
walk(node, path) AS (
  SELECT needs, ARRAY[course, needs]
  FROM prereq
  WHERE course = 'X'
  UNION ALL
  SELECT p.needs, ___E___
  FROM walk AS w
  JOIN prereq AS p ON p.course = w.node
  WHERE ___F___
)
```

> [!check]- Answer & Why  
> **E** = `w.path || p.needs`. **F** = `p.needs <> ALL (w.path)`.
>
> The anchor gives `(Y, {X,Y})`. At iteration 1, `Y` has two arrows. The one to `X` is rejected because `X` is on the path. The one to `Z` gives `(Z, {X,Y,Z})`. At iteration 2, `Z` has no arrows, so the walk stops.
>
> The final rows are `Y` and `Z`. The guard removes only the step that closes the loop, not the other branches.

### Boundary Conditions & Failure Modes

#### Misconception 2: "`UNION ALL` recursion always terminates by itself"

It stops only when an iteration produces **zero rows**. On a cycle, that may never happen. You can see this safely with a time limit. `statement_timeout` tells the server to cancel any statement in your session that runs longer than the limit.

```sql
SET statement_timeout = '1s';

WITH RECURSIVE
prereq(course, needs) AS (
  VALUES ('A','B'), ('B','C'), ('C','A')
),
chain(needs, depth) AS (
  SELECT needs, 1 FROM prereq WHERE course = 'A'
  UNION ALL
  SELECT p.needs, c.depth + 1
  FROM chain AS c
  JOIN prereq AS p ON p.course = c.needs
)
SELECT count(*) FROM chain;

RESET statement_timeout;
```

Expected: `ERROR: canceling statement due to statement timeout`.

#### Does `UNION` save you?

In a recursive CTE, `UNION` discards any new row identical to one **already in the result**. Whether that stops a cycle depends on the columns you carry.

| Columns in the CTE | Rows on the `A → B → C → A` cycle | Stops? |
| --- | --- | --- |
| `needs` | `B`, `C`, `A`, then `B` again, which is discarded | Yes |
| `needs, depth` | `(B,1)`, `(C,2)`, `(A,3)`, `(B,4)`, and so on | **No** |

A counter or a growing path makes every row new, so `UNION` then removes nothing on a cycle.

#### Other limits

- **A depth cap is not a cycle guard.** `WHERE c.depth < 10` forces a stop, but it repeats loop rows up to the cap and silently drops real results deeper than 10.
- **A guard does not limit the number of paths.** Its history belongs to one path, so two routes to a course still give two rows. With $k$ diamond shapes chained end to end there are $2^k$ routes, which is 1,024 routes for $k = 10$. If you need only *which* nodes are reachable, carry just the node and use `UNION`.
- **A reversed join raises no error.** It answers the opposite question, so test against a case you computed by hand.
- **Aggregates do not go in the recursive member.** PostgreSQL rejects them there. Aggregate in the outer query.
- **Order is not promised.** Iteration order is how you reason about the query. Use `ORDER BY` in the outer query when output order matters.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers or running anything.

> [!question] Problem 1: Trace a parts list  
> A table `contains(assembly, part)` has these rows: `(bike, wheel)`, `(bike, frame)`, `(wheel, spoke)`, `(wheel, hub)`, `(hub, bearing)`, `(frame, bearing)`.
>
> A `UNION ALL` recursive CTE starts with the direct parts of `bike` at depth 1 and expands each part.
>
> 1. List the new rows at each iteration.
> 2. How many result rows are there, and how many different parts?
> 3. What is the nearest depth of `bearing`?

> [!check]- Answer & Why
>
| Iteration | New rows |
| --- | --- |
| 0 | `(wheel,1)`, `(frame,1)` |
| 1 | `(spoke,2)`, `(hub,2)`, `(bearing,2)` |
| 2 | `(bearing,3)` |
| 3 | none, so stop |
>
> There are **6 rows** and **5 different parts**. The nearest depth of `bearing` is **2**, through `frame`.
>
> `bearing` appears twice because a row represents a path. At iteration 2, only the depth-2 rows are read, and of those only `hub` has parts of its own.

> [!question] Problem 2: Transfer to flight routes  
> These invented one-way routes are `flight(origin, dest)`: `(MNL,CEB)`, `(CEB,DVO)`, `(DVO,MNL)`, `(MNL,DVO)`, `(DVO,GES)`.
>
> 1. Write a query listing each airport reachable from `MNL`, excluding `MNL` itself, with the fewest flights needed.
> 2. A classmate deletes your guard, switches to `UNION`, and keeps the flight counter. Does the query stop? Why?

> [!check]- Answer & Why
>
> 
>
```sql
WITH RECURSIVE
flight(origin, dest) AS (
  VALUES ('MNL','CEB'), ('CEB','DVO'), ('DVO','MNL'),
         ('MNL','DVO'), ('DVO','GES')
),
trip(airport, legs, path) AS (
  SELECT dest, 1, ARRAY[origin, dest]
  FROM flight
  WHERE origin = 'MNL'
  UNION ALL
  SELECT f.dest, t.legs + 1, t.path || f.dest
  FROM trip AS t
  JOIN flight AS f ON f.origin = t.airport
  WHERE f.dest <> ALL (t.path)
)
SELECT airport, min(legs) AS fewest_legs
FROM trip
GROUP BY airport
ORDER BY fewest_legs, airport;
```
>
> Result: `CEB 1`, `DVO 1`, `GES 2`.
>
| Iteration | New rows (airport, legs) |
| --- | --- |
| 0 | `(CEB,1)`, `(DVO,1)` |
| 1 | `(DVO,2)`, `(GES,2)` |
| 2 | `(GES,3)` |
| 3 | none, so stop |
>
> The guard blocks every return to `MNL`, which also keeps `MNL` out of the answer. `min(legs)` is needed because `DVO` and `GES` are each reached by more than one path.
>
> **Part 2:** it does not stop. The loop `MNL → DVO → MNL` produces the same airports with ever larger `legs` values. Those rows are not identical to earlier ones, so `UNION` keeps them.

### Retention Anchors

**Decision triggers**

- "All ancestors", "everything reachable", or "any depth" calls for a recursive CTE.
- A fixed, known number of steps can be handled with ordinary joins.
- Data that might loop needs a path guard or `CYCLE`.

**Invariants (always true)**

- The anchor member runs once.
- The recursive member reads only the previous iteration's rows.
- The walk stops when an iteration contributes no new rows.
- With `UNION ALL`, one row per path is the usual grain when the anchor and each step follow one arrow.

**Error traps**

| Trap | Check |
| --- | --- |
| "It sees all earlier rows" | Trace the working table separately from the result |
| "`UNION ALL` will stop eventually" | Ask whether the data can contain a cycle |
| "`UNION` fixes cycles" | Look for a counter or path column that changes each lap |
| Wrong direction | Say the join aloud: "from the node I found, to the next node" |
| Duplicate nodes in the answer | State what one row means, then aggregate if needed |

**Self-test sentence:** *start once, extend only the newest rows, stop when nothing new comes out, and guard anything that can loop.*
