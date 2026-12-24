## Indexes, Query Plans, and N+1

### Advance Organizer

**Where you are:** Your constraints keep data *correct*. This unit is about keeping reads *fast* as that data grows.

**Refresher (ch05.it02):** A data access function sends SQL with placeholders such as `$1`, passes the values separately, checks the returned rows, and returns a **DTO** (a plain object containing only what the caller needs).

**The problem:** A page that feels instant with 50 rows on your laptop can crawl with 200,000 rows. Two common causes are:

1. Postgres reads far more rows than it returns.
2. Your code sends far more queries than it needs.

| New idea | Plain meaning |
| --- | --- |
| **B-tree index** | A sorted lookup structure that points to table rows |
| **`EXPLAIN ANALYZE`** | A command that runs a query and reports how it ran |
| **N+1 pattern** | 1 query for a list, then 1 more for each of its N items |

### Build the practice database

Save this as `seed.sql` and run it against an **empty practice database** in your Postgres container with `psql "$DATABASE_URL" -f seed.sql`. Here `psql` is Postgres's terminal client.

```sql
CREATE TABLE customers (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text NOT NULL
);
CREATE TABLE orders (
  id          integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id integer NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  total_cents integer NOT NULL CHECK (total_cents >= 0),
  status      text    NOT NULL CHECK (status IN ('paid','refunded'))
);
-- generate_series(1, N) produces the numbers 1..N, one per row
INSERT INTO customers (email, name)
SELECT 'c' || n || '@example.com', 'Customer ' || n
FROM generate_series(1, 10000) AS n;
INSERT INTO orders (customer_id, total_cents, status)
SELECT 1 + (n % 10000), 100 + (n % 5000),
       CASE WHEN n % 100 = 0 THEN 'refunded' ELSE 'paid' END
FROM generate_series(1, 200000) AS n;
ANALYZE;  -- collect statistics about the data
```

You now have 10,000 customers with 20 orders each. 1% of orders are refunded.

---

> [!question] Entry Prediction  
> `orders.customer_id` is a foreign key. You run:
>
> 
>
```sql
SELECT id, total_cents FROM orders WHERE customer_id = 42;
```
>
> Does Postgres jump straight to the 20 matching rows, or check all 200,000? Commit to an answer and a reason.

> [!check]- Answer & Why  
> It checks **all 200,000**. A foreign key enforces that the referenced customer exists. It does **not** create an index on `orders.customer_id`, so Postgres has no shortcut to customer 42's orders.

---

### Concrete-to-Abstract Model

#### Concrete case: read the plan

Before running a query, Postgres's **planner** chooses a strategy, called a **query plan**. Put `EXPLAIN ANALYZE` in front of a query to see it.

```sql
EXPLAIN ANALYZE SELECT id, total_cents FROM orders WHERE customer_id = 42;
```

This output is from Postgres 16. Your timings will differ.

```text
Seq Scan on orders  (cost=0.00..3774.00 rows=20 width=8)
                    (actual time=0.009..8.596 rows=20 loops=1)
  Filter: (customer_id = 42)
  Rows Removed by Filter: 199980
Execution Time: 8.628 ms
```

| Part | How to read it |
| --- | --- |
| `Seq Scan` | **Sequential scan**: read the whole table, row by row |
| `cost=0.00..3774.00` | The planner's estimate in its own units, **not milliseconds** (startup..total) |
| first `rows=20` | Estimated rows |
| `actual time`, second `rows` | Measured values, averaged per loop |
| `loops` | How many times this step ran |
| `Filter` | Condition tested **after** a row is read |
| `Rows Removed by Filter` | Work that was thrown away |

Postgres read 200,000 rows to keep 20.

If your container runs version 18 or later, expect extra `Buffers:` lines (how many storage blocks were touched), because that release reports them without being asked. [postgresql](https://www.postgresql.org/about/press/presskit18)

#### Add an index

```sql
CREATE INDEX orders_customer_id_idx ON orders (customer_id);
```

Run the same `EXPLAIN ANALYZE` again:

```text
Bitmap Heap Scan on orders  (actual time=0.032..0.131 rows=20 loops=1)
  Recheck Cond: (customer_id = 42)
  Heap Blocks: exact=20
  ->  Bitmap Index Scan on orders_customer_id_idx  (actual ... rows=20 loops=1)
        Index Cond: (customer_id = 42)
Execution Time: 0.163 ms
```

Read the indented child step first:

1. **Bitmap Index Scan:** use the index to collect the locations of matching rows.
2. **Bitmap Heap Scan:** visit only the table blocks holding them. The **heap** is the table's main storage, divided into fixed-size blocks called **pages**.

The key change is from `Filter` (read, then reject) to `Index Cond` (go only to matches). `Recheck Cond` is the condition Postgres would re-test if it had to track whole pages instead of exact rows.

#### Structural picture: why a B-tree is fast

A **B-tree** is a shallow tree of sorted values. Each level rules out most of what remains. The bottom entries (**leaves**) hold the values and the locations of their rows. The ranges below are illustrative.

```mermaid
flowchart TD
    Q["Find customer_id = 42"] --> R["Root page: below 5000, or 5000 and up?"]
    R -->|"below 5000"| B["Branch page: below 100, or 100 and up?"]
    R -.->|"skipped"| X["Half the index never read"]
    B -->|"below 100"| L["Leaf page, sorted: 41, 42, 43 ..."]
    L -->|"row locations for 42"| H["Only the table pages holding those rows"]
```

Because leaves are kept in order, a B-tree serves `=`, `<`, `>`, ranges, and often sorting (`ORDER BY column`, which returns rows sorted by that column).

#### The invariant

> An index is an extra sorted structure that Postgres must keep in step with the table. It helps a read only when the query can use its sort order **and** doing so is cheaper than reading the table.

Which declarations give you an index automatically?

| Declaration | Index created? |
| --- | --- |
| `PRIMARY KEY` | Yes |
| `UNIQUE` | Yes |
| `REFERENCES` (foreign key) | **No**, not on the referencing column |
| `NOT NULL`, `CHECK` | No |

To predict a plan, ask in order:

1. Is there an index on the column in my `WHERE` or join condition?
2. Does the condition keep only a small share of rows?
3. Is the table big enough for a shortcut to matter?

Then **confirm** with `EXPLAIN ANALYZE`.

---

### Worked -> Faded Practice + Misconception Repair

#### Misconception 1: "Foreign keys are indexed for me"

List the indexes that existed **before** you created one:

```sql
SELECT tablename, indexname FROM pg_indexes WHERE schemaname = 'public';
```

The result has `customers_pkey`, `customers_email_key` and `orders_pkey`. Nothing covers `orders.customer_id`.

This also slows **deletes**. With `ON DELETE CASCADE`, deleting a customer makes Postgres find that customer's orders.

```sql
BEGIN;
EXPLAIN ANALYZE DELETE FROM customers WHERE id = 42;
ROLLBACK;  -- EXPLAIN ANALYZE really executes the DELETE, so undo it
```

| State | Time in the `orders_customer_id_fkey` trigger |
| --- | --- |
| Without the index | 8.612 ms |
| With the index | 0.350 ms |

(A **trigger** is work the database runs automatically in response to a change.) Finding the customer used the primary key both times. Finding the *orders* was the slow part.

#### Misconception 2: "Indexes only make things faster"

**Cost on writes.** Each inserted row also needs an entry in every index. In a test inserting 200,000 rows into copies of `orders`:

| Table copy | Insert time (two runs) |
| --- | --- |
| No indexes | 86–92 ms |
| Three indexes | 530–594 ms |

Those three indexes took about 5 MB, beside 10 MB of table. Exact figures depend on the machine; the direction of the trade does not.

**No guaranteed benefit on reads.** Add an index on `status`:

```sql
CREATE INDEX orders_status_idx ON orders (status);
ANALYZE orders;
EXPLAIN ANALYZE SELECT id FROM orders WHERE status = 'paid';
EXPLAIN ANALYZE SELECT id FROM orders WHERE status = 'refunded';
```

| Value | Share of rows | Plan chosen |
| --- | --- | --- |
| `'paid'` | 99% | `Seq Scan` (index ignored) |
| `'refunded'` | 1% | `Index Scan using orders_status_idx` |

Same column and same index, but a different plan. To fetch nearly every row, reading the table straight through is cheaper than bouncing between index and table. The share of rows a condition keeps is called its **selectivity**.

#### Boundary conditions

- **Small tables:** with 50 rows and an index on `customer_id`, my test still chose `Seq Scan`. The whole table fits in one page, so a detour through an index saves nothing. **A plan on tiny development data does not predict the production plan.**
- **Wrapped columns:** `WHERE email = '...'` used the `UNIQUE` index, but `WHERE lower(email) = '...'` did a `Seq Scan`. The index is sorted by `email`, not by `lower(email)`. An index on the expression `(lower(email))` would address this.
- **Stale statistics:** the planner estimates from statistics. If estimated and actual `rows` differ hugely, run `ANALYZE tablename;`. This is different from `EXPLAIN ANALYZE`.
- **Production builds:** plain `CREATE INDEX` blocks writes to the table while it builds. `CREATE INDEX CONCURRENTLY` allows writes, but cannot run inside a transaction, so check how your migration tool runs it.

#### Faded step 1: an index over two columns

A **composite index** on `(a, b)` sorts by `a`, then by `b` within each `a`, like a phone book sorted by surname and then first name. It is most useful when the query fixes the first column.

> [!question] Complete the index  
> This query wants customer 42's five newest orders. `ORDER BY id DESC` sorts from highest `id` down, and `LIMIT 5` stops after five rows.
>
> 
>
```sql
SELECT id, total_cents FROM orders
WHERE customer_id = 42 ORDER BY id DESC LIMIT 5;
```
>
> With only the `customer_id` index, the plan fetches 20 rows and then has a `Sort` step. Fill in the blanks so the sort disappears:
>
> 
>
```sql
CREATE INDEX ON orders (__________, __________);
```

> [!check]- Answer & Why  
> `(customer_id, id)`. All of customer 42's entries sit together, already ordered by `id`. Postgres reads that group from its high end and stops after five. The plan shows `Index Scan Backward` and no `Sort`.
>
> `(id, customer_id)` would be a poor fit: customer 42's entries would be scattered across the whole `id` order.
>
> Version note: Postgres 18 relaxes the first-column rule somewhat with "skip scan", which can use a multicolumn index even without an equality test on an earlier column. Still design with the column you filter on first, and check the plan. [postgresql](https://postgresql.org/about/news/postgresql-18-released-3142/)

#### Worked example: remove an N+1

**Task:** show the 50 newest orders, each with its customer's name.

**Step 1: the version that looks reasonable.** A **join** is not used; each name is fetched inside a loop.

```ts
// n1.ts  (needs: npm i pg zod, and "type": "module" in package.json)
import { Pool } from "pg";
import { z } from "zod";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
let queries = 0;
async function run(sql: string, params: unknown[] = []): Promise<unknown[]> {
  queries += 1;
  const result = await pool.query(sql, params);
  return result.rows;
}

const Order = z.object({ id: z.number(), customer_id: z.number(), total_cents: z.number() });
const Customer = z.object({ name: z.string() });

async function listNPlusOne() {
  const orders = z.array(Order).parse(
    await run("SELECT id, customer_id, total_cents FROM orders ORDER BY id DESC LIMIT $1", [50]),
  );                                                   // 1 query
  const out = [];
  for (const o of orders) {
    const rows = await run("SELECT name FROM customers WHERE id = $1", [o.customer_id]);
    const customer = Customer.parse(rows[0]);          // +1 query per order
    out.push({ id: o.id, totalCents: o.total_cents, customerName: customer.name });
  }
  return out;
}
```

**Step 2: see the shape.**

```mermaid
sequenceDiagram
    participant App
    participant DB as Postgres
    App->>DB: give me 50 orders
    DB-->>App: 50 rows
    loop once per order, 50 times
        App->>DB: name of this customer?
        DB-->>App: 1 row
    end
```

Every query here is fast and uses `customers_pkey`. The waste is the **number of round trips** (send a query, wait for the answer). Each `await` suspends the function until its answer arrives, so the waits add up:

$$
T \approx (1 + N) \times t_{\text{round trip}}
$$

With an assumed 2 ms round trip, 51 queries take about 102 ms, against 2 ms for one query.

**Step 3: ask for everything at once.** The join lets Postgres match orders to customers.

```ts
const Joined = z.object({ id: z.number(), total_cents: z.number(), customer_name: z.string() });

async function listJoined() {
  const rows = await run(
    `SELECT o.id, o.total_cents, c.name AS customer_name   -- AS renames a column
       FROM orders AS o                                    -- o, c are short table names
       JOIN customers AS c ON c.id = o.customer_id
      ORDER BY o.id DESC
      LIMIT $1`,
    [50],
  );
  return z.array(Joined).parse(rows).map((r) => ({
    id: r.id, totalCents: r.total_cents, customerName: r.customer_name,
  }));
}
```

**Step 4: measure.** Append this and run `node n1.ts` with `DATABASE_URL` set (Node 22.18 or later runs this TypeScript directly).

```ts
await pool.query("SELECT 1"); // open a connection before timing
for (const fn of [listNPlusOne, listJoined]) {
  queries = 0;
  const start = performance.now();
  const out = await fn();
  console.log(fn.name, out.length, "rows", queries, "queries",
    (performance.now() - start).toFixed(1), "ms");
}
await pool.end();
```

On a same-machine database, I measured 51 queries at about 8–11 ms and 1 query at about 1–1.5 ms. Both returned identical data. A real network widens the gap.

**Why not `Promise.all`?** It makes the 50 lookups overlap, but they are still 50 queries. With a pool of 10 connections, only 10 can run at once and the rest wait, possibly delaying other users' requests too.

**The hidden Next.js form:** a Server Component renders 50 `<OrderRow>` components, and each one `await`s its own customer lookup. No `for` loop is visible, but it is the same N+1. Load the joined data once in the parent and pass it down as props. In your app, keep these functions in a module that imports `server-only`.

#### Faded step 2: batch a one-to-many

**Task:** for three customers, attach **all** their orders. A join would repeat each customer's details on all 20 of their rows, so here you fetch the orders in one batch. `= ANY(array)` means "equals any element of this array".

> [!question] Fill the blanks, then count the queries
>
> 
>
```ts
// customers: { id: number; name: string }[]  (already fetched)
const ids = customers.map((c) => c.id);
const orders = z.array(Order).parse(
  await run(
    "SELECT id, customer_id, total_cents FROM orders WHERE customer_id ______($1::int[])",
    [______],
  ),
);
const result = customers.map((c) => ({
  name: c.name,
  orders: orders.filter((o) => o.______ === c.______),
}));
```

> [!check]- Answer & Why  
> The blanks are `= ANY`, `ids`, `customer_id` and `id`.
>
> - `$1::int[]` says "treat this parameter as an array of integers". The IDs still travel separately from the SQL text.
> - There are **2 queries in total**: one for customers and one for all their orders. The count stays at 2 for 3 customers or 300.
> - Grouping happens in memory with `filter`, which costs no round trips. It rescans `orders` once per customer, which is fine at this size.
> - A customer with no orders still appears, with an empty array.

---

### Exit Check (Production & Transfer)

Answer both without scrolling up.

> [!question] 1. Explain the cause  
> A teammate says: "I indexed `status`, but my query for paid orders is no faster, and imports got slower. Postgres must be broken." Explain both observations, and state how you would check.

> [!check]- Answer & Why
>
> - **No faster:** 99% of rows are paid. Using the index would still mean visiting nearly the whole table, plus the index, so the planner chooses `Seq Scan`.
> - **Slower imports:** every inserted row must also be added to the new index.
> - **Check:** run `EXPLAIN ANALYZE` on the real query with production-like data. If no important query uses the index, remove it through a migration. If refunded-order lookups matter, it may be worth keeping.

> [!question] 2. Apply it to a new system  
> A post page is slow in production but instant on your laptop, which has 40 comments. Production has 3,000,000.
>
> 
>
```sql
CREATE TABLE users (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
CREATE TABLE posts (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL);
CREATE TABLE comments (
  id        integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  post_id   integer NOT NULL REFERENCES posts(id),
  author_id integer NOT NULL REFERENCES users(id),
  body      text NOT NULL
);
```
>
> The code selects a post's comments (`WHERE post_id = $1`), then loops over them to fetch each author's name. A post has 30 comments.
>
> 1. How many queries does the loop version send?
> 2. Predict the plan for the comments query.
> 3. Write the fix: one index and one query.
> 4. Why did your laptop hide the problem?

> [!check]- Answer & Why
>
> 1. **31 queries:** 1 for the comments and 30 for authors.
> 2. A **sequential scan** of `comments` (large tables may show `Parallel Seq Scan`, where several processes share the reading). `post_id` is a foreign key, so it was not indexed automatically.
> 3. 
>
   ```sql
   CREATE INDEX comments_post_id_idx ON comments (post_id);

   SELECT c.id, c.body, u.name AS author_name
     FROM comments AS c
     JOIN users AS u ON u.id = c.author_id
    WHERE c.post_id = $1
    ORDER BY c.id;
   ```
>
>    The index finds the 30 comments. Each author is found through the `users` primary key, so this query needs no index on `comments.author_id`. In my test with 3,000,000 comments, execution fell from about 73 ms to 0.23 ms.
> 4. A sequential scan of 40 rows costs almost nothing, and a local database has very short round trips. Both problems were present but too small to notice.
>
> Note the **two separate defects**. The index fixes rows read per query. The join fixes the number of queries. Neither fix does the other's job.

---

### Retention Anchors

**Core primitives**

- **B-tree index:** sorted values that point to rows.
- **`EXPLAIN ANALYZE`:** the plan plus measurements from actually running the query.
- **N+1:** one list query followed by one query per item.

**Causal edges**

- No usable index → read everything → discard most of it.
- Selective condition on a large table → index is likely to win.
- More indexes → more work on writes and more storage.
- Query inside a loop or repeated child component → round trips grow with N.
- Join or `= ANY` batch → query count stops growing with N.

**Boundaries**

- Primary keys and `UNIQUE` create indexes; foreign keys do not.
- Small tables or unselective conditions often favor a sequential scan.
- Plans change as data changes. Predict, then verify.
- `EXPLAIN ANALYZE` executes writes. Wrap them in `BEGIN` / `ROLLBACK`, and practice away from production.

**Look back:** keys and joins (ch00.it11) tell you *what* to match; indexes affect *how fast* it is found. Async interleaving (ch00.it08) explains why `Promise.all` overlaps waiting without reducing the query count.
