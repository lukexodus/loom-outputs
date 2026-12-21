## Covering, Partial and Expression Indexes

### Advance Organizer

**Where you are.** In Composite Indexes and Key Order, you saw that an index on `(a, b)` is sorted by `a`, then by `b` within equal `a`, so a search needs a leading part of that order to narrow its range.

**The problem now.** A correctly ordered index can still be a poor fit for a query:

| Symptom | Index shape that addresses it |
| --- | --- |
| The index finds the rows, but PostgreSQL still visits the table to read one more column. | **Covering** index |
| Queries only ever ask about a small group of rows, but the index holds every row. | **Partial** index |
| The query searches a computed value, such as `lower(email)`, but the index is sorted by the raw column. | **Expression** index |

**Words used throughout**

- The **heap** is the table's own unordered storage, made of pages.
- A **record id** `(page, slot)` says where one row sits in the heap.
- The **planner** is the part of PostgreSQL that chooses how to run a query.
- `EXPLAIN` shows the chosen plan. `EXPLAIN ANALYZE` also **runs** the query and reports what happened.

> [!question] Entry Prediction  
> A table `users` has a unique index on `email`. You run:
>
> `SELECT id FROM users WHERE lower(email) = 'ann@x.io';`
>
> Which happens, and why?
>
> - **A.** PostgreSQL searches the email index, lowercasing as it goes.
> - **B.** PostgreSQL cannot search that index for this condition.
> - **C.** PostgreSQL refuses to run the query.

> [!check]- Answer & Why  
> **B.** The index is sorted by the stored `email` values, not by their lowercase forms. `ann@x.io`, `Ann@x.io` and `ANN@x.io` can sit far apart in that order, so there is no single place to search. The query still runs, typically by reading the whole table (a Seq Scan).

---

### Concrete-to-Abstract Model

#### Start with six rows

This is a teaching-sized `orders` table spread over three heap pages.

| Record id | id | customer_id | status | total |
| --- | --- | --- | --- | --- |
| (0,1) | 101 | 7 | shipped | 40 |
| (0,2) | 102 | 3 | shipped | 15 |
| (1,1) | 103 | 7 | shipped | 25 |
| (1,2) | 104 | 9 | pending | 60 |
| (2,1) | 105 | 3 | shipped | 10 |
| (2,2) | 106 | 7 | pending | 30 |

A plain index on `customer_id` stores sorted **key → record id** entries in its leaves:

`3→(0,2)`, `3→(2,1)`, `7→(0,1)`, `7→(1,1)`, `7→(2,2)`, `9→(1,2)`

Now trace `SELECT total FROM orders WHERE customer_id = 7;`

1. Walk down the tree to the first entry with key `7`.
2. Read the three entries for `7`.
3. Visit heap pages 0, 1 and 2, because `total` is only in the heap.

A plan that walks an index and then fetches rows from the heap this way is called an **Index Scan**.

#### Shape 1: carry the extra column (covering index)

```sql
CREATE INDEX ON orders (customer_id) INCLUDE (total);
```

The leaf entries now carry a copy of `total`:

| Key (sorted) | Carried along | Record id |
| --- | --- | --- |
| 7 | 40 | (0,1) |
| 7 | 25 | (1,1) |
| 7 | 30 | (2,2) |

The query's answer is already in the leaf. A **covering index** holds every column a particular query needs. A plan that answers from the index this way is an **Index Only Scan**.

`INCLUDE` columns ride along in the leaves. They are not used to sort or search. A column in the key, as in `(customer_id, total)`, can also cover this query, but it takes part in the sort order.

"Covering" describes an index **together with a query**. This index covers `SELECT total ...` but not `SELECT id, total ...`, because `id` is not in it. A PostgreSQL index does not automatically carry the primary key.

#### The catch: is that row version visible to you?

An `UPDATE` or `DELETE` does not immediately erase the old row. The old version stays in the heap for a while, because another session may still need to see it. The information that decides who can see a version is stored with the row in the heap, **not in the index**.

To avoid checking the heap every time, PostgreSQL keeps a small **visibility map**, with a flag for each heap page. The flag we care about means "every row version on this page is visible to everyone."

- Changing a page clears its flag.
- `VACUUM`, PostgreSQL's housekeeping process, can set it again. It also runs automatically in the background (**autovacuum**).

```mermaid
flowchart TD
    A["Index leaf entry: key, carried values, record id"] --> B{"Is that heap page flagged all-visible?"}
    B -->|"Yes"| C["Return values from the index"]
    B -->|"No"| D["Fetch the row from the heap to check it (a Heap Fetch)"]
    D -->|"Visible to this query"| C
    D -->|"Not visible"| E["Skip this entry"]
```

So in the trace, if page 2 was just changed, the entry for `(2,2)` needs a heap visit and the other two do not.

#### Shape 2: index only some rows (partial index)

Suppose a screen only ever looks up **pending** orders.

```sql
CREATE INDEX ON orders (customer_id) WHERE status = 'pending';
```

| Key | Record id |
| --- | --- |
| 7 | (2,2) |
| 9 | (1,2) |

A **partial index** holds entries only for rows that pass its `WHERE` condition, called the **index predicate**. Here that is two entries instead of six. Changes to rows that stay outside the predicate add nothing to this index.

The price is that shipped orders are **absent**. A query that might need them cannot use this index.

#### Shape 3: sort by a computed value (expression index)

Take four stored emails. The plain order below is byte order, where capital letters sort before small ones.

| Position | Index on `email` | Index on `lower(email)` |
| --- | --- | --- |
| 1 | `BOB@x.io` | `ann@x.io` |
| 2 | `Zed@x.io` | `bob@x.io` (from `BOB@x.io`) |
| 3 | `ann@x.io` | `bob@x.io` (from `bob@x.io`) |
| 4 | `bob@x.io` | `zed@x.io` |

On the left, the two spellings of Bob are at opposite ends. On the right, they are neighbors, so one search finds both.

```sql
CREATE INDEX ON users (lower(email));
```

An **expression index** computes a value from each row and sorts by the result. The heap still holds the original spelling.

#### The invariant

An index is a **sorted structure built from chosen rows, keyed on chosen values, optionally carrying extra values**.

```mermaid
flowchart TD
    A{"Partial index: does the query's WHERE guarantee the index predicate?"}
    A -->|"No"| X["Cannot use this index"]
    A -->|"Yes, or index is not partial"| B{"Does the query search what the index is sorted by?"}
    B -->|"No"| Y["No search range from this index"]
    B -->|"Yes"| C{"Are all needed columns available from the index?"}
    C -->|"No"| D["Index Scan is possible: visit the heap"]
    C -->|"Yes"| E["Index Only Scan is possible: heap visited only for visibility"]
```

"Possible" matters. The planner still compares plans by estimated cost, and on a tiny table it may simply read the whole table.

---

### Worked -> Faded Practice + Misconception Repair

#### Lab setup

Use a disposable database. Create it with `createdb index_lab`, then open it with `psql -d index_lab` and paste each block in turn. You need PostgreSQL 11 or later for `INCLUDE`.

`generate_series(1, 100000)` produces one row for each number from 1 to 100,000.

```sql
DROP TABLE IF EXISTS orders, users;

CREATE TABLE orders (
  id          integer PRIMARY KEY,
  customer_id integer NOT NULL,
  status      text    NOT NULL CHECK (status IN ('pending', 'shipped')),
  total       integer NOT NULL
);

INSERT INTO orders
SELECT g,
       (g - 1) % 5000 + 1,                                  -- 5,000 customers
       CASE WHEN g > 99000 THEN 'pending' ELSE 'shipped' END,
       g % 100
FROM generate_series(1, 100000) AS g;

CREATE TABLE users (
  id    integer PRIMARY KEY,
  email text NOT NULL UNIQUE
);

INSERT INTO users
SELECT g, 'User' || g || '@Example.com'
FROM generate_series(1, 100000) AS g;

VACUUM (ANALYZE) orders;
VACUUM (ANALYZE) users;
```

`ANALYZE` refreshes the planner's summary of what the data looks like.

The plans shown below are trimmed to the lines that matter. Costs, timings and page counts are omitted because they vary between machines.

#### Worked example: design one index for one query

**The query:** show the total of customer 4242's pending order.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT total FROM orders
WHERE customer_id = 4242 AND status = 'pending';
```

`BUFFERS` reports how many pages the query touched. The starting plan is:

```text
Seq Scan on orders
  Filter: ((customer_id = 4242) AND (status = 'pending'::text))
```

A **Filter** is a test applied to rows after they are read. Here every row is read, and almost all are thrown away.

**Step 1: choose the search key.** Use `customer_id`. *Why:* its value changes from request to request, and an equality test on it gives the tree a narrow place to go.

**Step 2: choose which rows go in.** Add `WHERE status = 'pending'`. *Why:* this query always writes that fixed condition. Only 1,000 of the 100,000 rows satisfy it.

**Step 3: choose what rides along.** Add `INCLUDE (total)`. *Why:* the query returns `total` but never searches or sorts by it.

**Step 4: ask whether this is also a rule about the data.** Suppose the business says a customer may have at most one pending order. Make the index `UNIQUE`. *Why:* this extends your work on constraints. An ordinary `UNIQUE (customer_id)` constraint would wrongly forbid a customer's many shipped orders. A partial unique index applies the rule only to pending ones.

```sql
CREATE UNIQUE INDEX orders_one_pending
    ON orders (customer_id)
    INCLUDE (total)
    WHERE status = 'pending';

VACUUM (ANALYZE) orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT total FROM orders
WHERE customer_id = 4242 AND status = 'pending';
```

```text
Index Only Scan using orders_one_pending on orders
  Index Cond: (customer_id = 4242)
  Heap Fetches: 0
```

**Step 5: read the evidence.**

- `Index Cond` is the condition used to search the tree.
- There is no `status` filter, because every entry in this index is already pending.
- `Heap Fetches: 0` means no row had to be looked up in the heap. If you see a higher number, another session with an open transaction may be preventing `VACUUM` from setting the flag.

Test the rule. This statement **should fail**:

```sql
INSERT INTO orders VALUES (100001, 4242, 'pending', 5);
-- ERROR: duplicate key value violates unique constraint "orders_one_pending"
```

Only the key, `customer_id`, must be unique. The included `total` plays no part in the rule.

#### Watch the visibility boundary happen

```sql
UPDATE orders SET total = total + 1
WHERE customer_id = 4242 AND status = 'pending';

EXPLAIN (ANALYZE, BUFFERS)
SELECT total FROM orders
WHERE customer_id = 4242 AND status = 'pending';
```

The node is still `Index Only Scan`, but `Heap Fetches` is now greater than 0. The update cleared a page flag.

Run `VACUUM orders;` and repeat the `EXPLAIN`. With no other open transactions, the count returns to 0.

> [!question] Quick check  
> You change the query to `SELECT id, total`, keeping the same `WHERE`. What changes in the plan?

> [!check]- Answer & Why  
> It can no longer be an Index Only Scan, because `id` is not in the index. You should see an **Index Scan** using `orders_one_pending`. The index still locates the row, and the heap supplies `id`. To cover this query, you would use `INCLUDE (id, total)`.

#### Faded example: complete the login index

The login query is below. The business also says that two accounts must not differ only by letter case.

```sql
EXPLAIN SELECT id FROM users
WHERE lower(email) = 'user42@example.com';
```

Run it and note the plan. Then fill in both blanks and run the `EXPLAIN` again.

```sql
CREATE ______ INDEX users_email_lower ON users (______);
ANALYZE users;
```

> [!question] Complete the step  
> What goes in the blanks, and what plan do you expect before and after?

> [!check]- Answer & Why
>
> 
>
```sql
CREATE UNIQUE INDEX users_email_lower ON users (lower(email));
ANALYZE users;
```
>
> **Before:** `Seq Scan on users`, with a `Filter` on `lower(email)`.
>
> **After:** `Index Scan using users_email_lower on users`.
>
> `lower(email)` makes the sort order match what the query searches. `UNIQUE` rejects two rows whose lowercase results are equal. Inserting `(100001, 'user42@example.com')` now fails, although the older `UNIQUE (email)` constraint alone would accept it next to `User42@Example.com`.

#### Misconception 1: "A plain index on `email` serves `lower(email) = ...`"

**Why it is tempting:** both mention `email`.

**Repair:** matching the column name is not enough. The searched expression must match what was sorted. The planner does not work out how the raw order relates to the lowercase order.

The reverse also holds. An index on `lower(email)` is not an index for `WHERE email = 'User42@Example.com'`. Here the `UNIQUE (email)` index does that job.

Functions used in an index must be **immutable**: the same input must always give the same result. `lower(email)` qualifies. A predicate based on `now()` does not, so PostgreSQL rejects `WHERE created_at > now() - interval '7 days'` in an index definition.

#### Misconception 2: "A partial index helps whatever the query's `WHERE` says"

> [!question] Predict before running  
> Which of these can use `orders_one_pending`?
>
> 1. `WHERE customer_id = 4242`
> 2. `WHERE status = 'pending' AND customer_id = 4242`
> 3. `WHERE customer_id = 4242 AND status = 'shipped'`
> 4. `WHERE customer_id = 4242 AND status <> 'shipped'`

> [!check]- Answer & Why  
> **Only query 2.**
>
> 1. Shipped rows might be wanted, and they are absent from the index.
> 2. The order of conditions joined by `AND` does not matter. The predicate is guaranteed.
> 3. Every wanted row is absent from the index.
> 4. This is subtle. The `CHECK` constraint makes it mean the same as "pending," but the planner does not use that constraint to prove a partial index predicate. Write `status = 'pending'`.

The query must **imply** the predicate: every row the query could want must satisfy it. PostgreSQL can prove only simple implications. For example, `total > 500` implies `total > 100`, while `total > 50` does not.

The same issue affects placeholders. In `status = $1`, `$1` stands for a value supplied later. A reusable plan built without knowing that value cannot rely on it being `'pending'`.

#### Boundary: where does a `LIKE` search start?

In `LIKE`, `%` means "any run of characters."

| Pattern | What sorted order can do |
| --- | --- |
| `'user42%'` | The fixed beginning `user42` can give a search range. |
| `'%42@example.com'` | The beginning is unknown, so there is **no search range**. |

A leading wildcard does not forbid PostgreSQL from reading through a whole index. It only prevents this B-tree from jumping to a narrow starting point.

There is a PostgreSQL condition on the first row of the table. Many databases sort text by language rules. In those, prefix `LIKE` needs an index declared with `text_pattern_ops`, which sorts character by character:

```sql
CREATE INDEX users_email_prefix ON users (lower(email) text_pattern_ops);
```

It serves conditions such as `lower(email) LIKE 'user42%'`. Databases using the `C` text ordering do not need this extra setting.

#### What each shape costs

Every index takes space and must be maintained as data changes.

Carried columns make entries wider. As a teaching example, suppose a leaf page holds 400 narrow entries but only 100 wide ones. One million entries then need 2,500 leaf pages in the first case and 10,000 in the second.

So include what an important query needs, not every column.

---

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] 1. Explain the cause  
> A colleague says, "The plan says Index Only Scan, so it never reads the table." The plan also says `Heap Fetches: 1500`, and the table changes constantly. Explain what is happening and what might help.

> [!check]- Answer & Why  
> The index holds values but not the information needed to decide whether a row version is visible to this query. When a heap page is not flagged all-visible, PostgreSQL must check the heap. Frequent changes keep clearing flags.
>
> `VACUUM` can set them again, so checking whether autovacuum is keeping up is a sensible step. A long-open transaction can also hold this back. On pages that change constantly, the benefit of an Index Only Scan may stay small.
>
> `Heap Fetches` counts row lookups, not distinct pages.

> [!question] 2. Design from scratch  
> A support screen runs this very often:
>
> 
>
```sql
SELECT id, title
FROM tickets
WHERE assignee_id = 7 AND closed_at IS NULL
ORDER BY opened_at
LIMIT 20;
```
>
> Most tickets are closed. Write an index, justify each part, and say whether it serves the same query with `closed_at IS NULL` removed.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE INDEX tickets_open_by_assignee
    ON tickets (assignee_id, opened_at)
    INCLUDE (id, title)
    WHERE closed_at IS NULL;
```
>
> - `assignee_id` comes first because it is the equality search.
> - `opened_at` comes next, so one assignee's entries are already in the requested order. PostgreSQL can stop after 20 results.
> - The predicate leaves closed tickets out.
> - `id` and `title` make an Index Only Scan possible.
>
> Without `closed_at IS NULL`, the query may need closed tickets, so it **cannot use this index**.
>
> The trade-off is that a long `title` makes entries wider. Leaving it out is also defensible if 20 heap lookups are acceptable.

> [!question] 3. Transfer to a new search  
> Users need all addresses ending in `@acme.test`, ignoring case. `lower(email) LIKE '%@acme.test'` gets no search range. Can you use what you know to turn this **suffix** search into a **prefix** search? `reverse('abc')` returns `'cba'`.

> [!check]- Answer & Why  
> Index the reversed lowercase email, and write the query with the same expression:
>
> 
>
```sql
CREATE INDEX users_email_reversed
    ON users (reverse(lower(email)) text_pattern_ops);

SELECT id FROM users
WHERE reverse(lower(email)) LIKE reverse('%@acme.test');
```
>
> The reversed pattern is `'tset.emca@%'`. The known text is now at the beginning, so the sorted index has a search range.
>
> The original query would not automatically use this index, because its expression differs. This method handles a fixed suffix, not a search for text anywhere in the middle.

**Gate to pass:** you can write the index for question 2 without help, and explain why each of its parts would or would not apply to a changed query.

---

### Retention Anchors

**Core primitives**

| Question to ask | Tool | Meaning |
| --- | --- | --- |
| What else must the query read? | `INCLUDE` | Carry values in leaf entries |
| Which rows are ever wanted? | `WHERE` on the index | Store only those entries |
| What value is searched? | Expression key | Sort by the computed result |

**Causal edges**

- Needed values are in the index → the heap may be unnecessary for data.
- A heap page is not flagged all-visible → the heap must be checked.
- The query implies the predicate → the partial index contains every candidate row.
- The query searches the indexed expression → the sorted order can narrow the search.
- A unique index on a subset or expression → a data rule limited to that subset or computed value.

**Boundary conditions**

- **Index Only Scan** does not guarantee zero heap visits.
- A partial index is unusable when the planner cannot prove that the query stays inside it.
- A plain `email` index is not sorted by `lower(email)`.
- A leading `%` gives a B-tree no search range.
- A usable index is an option for the planner, not an order to use it.
