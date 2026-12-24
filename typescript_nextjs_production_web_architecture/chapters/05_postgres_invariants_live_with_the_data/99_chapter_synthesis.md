## Chapter 5 Synthesis: Postgres: Invariants Live with the Data

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Types are erased and writers vary"] --> S["Schema enforces shared rules:<br/>NOT NULL, CHECK, UNIQUE, REFERENCES"]
    M["Migrations:<br/>expand, migrate, contract"] -->|change the schema safely| S

    R["Request with untrusted input"] --> P["Borrow a pooled connection"]
    P --> Q["Parameterized SQL:<br/>text is code, array is data"]
    Q --> S
    S --> U["Returned rows are unknown"]
    U --> D["Parse, then build a DTO"]

    C["Concurrent requests"] --> T["Another request acts<br/>between your steps"]
    T -->|duplicate rows| S
    T -->|lost updates| X["Atomic UPDATE, row lock,<br/>or Serializable with retry"]
    X --> Q

    S -->|PRIMARY KEY and UNIQUE create| I["Indexes"]
    I -->|can reduce| H["Time each connection is held"]
    N["N+1 queries"] -->|increase| H
    X -->|lock waits can increase| H
    M -->|table locks can increase| H
    H -->|too high for the demand| W["Pool queue grows, then timeouts"]
```

**Read the map as two questions.** Is the data still *correct* when many writers act at once? Does each connection finish *quickly* enough for others to get a turn?

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** `CHECK` **B:** `UNIQUE` | One row's values must be legal | Rows must not repeat a value | Duplicates get through, because `CHECK` cannot compare rows |
| **A:** Placeholder (`$1`) **B:** Allow-list | Input is a **value** | Input chooses a **name or keyword** | `ORDER BY $1` silently fails to sort, or concatenation allows injection |
| **A:** `query<User>` **B:** Runtime parse | You want editor hints only | You need proof of the row's shape | Wrong data passes as a `User` |
| **A:** `pool.query` **B:** `pool.connect` | One independent statement | Several statements in one transaction | `BEGIN` and `COMMIT` may run on different connections |
| **A:** Conditional `UPDATE` **B:** `SELECT ... FOR UPDATE` | The rule fits in one write | You must read, decide in code, then write | Stale values overwrite newer ones |
| **A:** Row lock **B:** Serializable | You know which existing rows to protect | The rule depends on a set of rows that may gain new ones | New rows slip past the lock, or serialization errors go unretried |
| **A:** Pool `max` **B:** Server connection limit | Limiting **one** pool | Budgeting **all** pools together | More instances cause `53300` refusals |
| **A:** Index **B:** Join or batch | One query reads too much to find a few rows | Too many queries run | N fast queries remain N round trips |
| **A:** `EXPLAIN` **B:** `EXPLAIN ANALYZE` | You want the estimated plan | You want measurements and can safely execute the query | Analyzing a `DELETE` really deletes rows |
| **A:** One-step change **B:** Expand, migrate, contract | No running code depends on the old shape | Old and new code overlap | Running requests fail during deployment |

### Interleaved Practice Set

Decide what goes wrong **before** opening each answer.

> [!question] Problem 1: The signup that works in the demo  
> The `users.email` column has no constraint beyond `NOT NULL`. Find at least three separate problems.
>
> 
>
```ts
const found = await pool.query(
  `SELECT id FROM users WHERE email = '${email}'`
);
if (found.rowCount === 0) {
  const result = await pool.query<User>(
    `INSERT INTO users (email, password_hash)
     VALUES ($1, $2) RETURNING *`,
    [email, passwordHash]
  );
  return Response.json(result.rows[0], { status: 201 });
}
return new Response("Email taken", { status: 409 });
```

> [!check]- Answer & Why
>
> 1. **SQL injection.** `email` is pasted into the SQL text. The safe `INSERT` below it does not protect the `SELECT`.
> 2. **Race.** Two requests can both find no row and both insert. The database must enforce uniqueness.
> 3. **Capital letters.** `Ana@x.com` and `ana@x.com` count as different values.
> 4. **Leak.** `RETURNING *` sends `password_hash` to the browser.
> 5. **False trust.** `query<User>` checks nothing at runtime.
>
> First, add a rule that covers every writer. Existing duplicates must be resolved before this can succeed.
>
> 
>
```sql
CREATE UNIQUE INDEX users_email_lower_key ON users (lower(email));
```
>
> Then insert directly and handle the refusal:
>
> 
>
```ts
const PublicUser = z.object({ id: z.number().int(), email: z.string() });

try {
  const result = await pool.query(
    `INSERT INTO users (email, password_hash)
     VALUES ($1, $2) RETURNING id, email`,
    [email, passwordHash]
  );
  return Response.json(PublicUser.parse(result.rows[0]), { status: 201 });
} catch (error) {
  if (error instanceof Error && "code" in error && error.code === "23505") {
    return new Response("Email taken", { status: 409 });
  }
  throw error;
}
```
>
> The earlier `SELECT` is no longer needed. The index both enforces the rule and closes the race. Code that looks users up by email should compare `lower(email) = lower($1)`.

> [!question] Problem 2: The flash sale  
> `products.stock` has `CHECK (stock >= 0)`. The pool has `max: 10`. Stock is 5, and two people each buy 1 at the same moment. What can go wrong?
>
> 
>
```ts
await pool.query("BEGIN");
const r = await pool.query(
  "SELECT stock FROM products WHERE id = $1", [id]
);
const { stock } = StockRow.parse(r.rows[0]);
if (stock >= qty) {
  await chargeCard(userId, total); // about 2 seconds
  await pool.query(
    "UPDATE products SET stock = $1 WHERE id = $2", [stock - qty, id]
  );
}
await pool.query("COMMIT");
```

> [!check]- Answer & Why
>
> - **No reliable transaction.** Each `pool.query` may use a different connection. A connection can also return to the pool with a transaction still open.
> - **Lost update.** Both requests read 5 and write 4. Two items sold, but stock dropped by one. `CHECK` accepts 4 because it is a legal value.
> - **Slow holding time, after a naive fix.** Moving everything to one client but keeping the charge inside the transaction holds each connection for at least 2 seconds. Ten connections then allow at most about 5 checkouts per second.
>
> Reserve the stock in a short transaction:
>
> 
>
```ts
const client = await pool.connect();
try {
  await client.query("BEGIN");
  const r = await client.query(
    `UPDATE products SET stock = stock - $1
     WHERE id = $2 AND stock >= $1`,
    [qty, id]
  );
  if (r.rowCount === 0) {
    await client.query("ROLLBACK");
    return { ok: false };
  }
  await client.query(
    `INSERT INTO orders (user_id, product_id, quantity, status)
     VALUES ($1, $2, $3, 'pending')`,
    [userId, id, qty]
  );
  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
// Charge here, after the connection is released.
```
>
> Validate that `qty` is a positive integer first, since a negative value would *add* stock. After charging, mark the order paid, or cancel it and restore the stock. A real system also needs a way to recover orders left `pending` by a crash.

> [!question] Problem 3: The slow dashboard  
> The page below times out under load. Each query takes about 20 ms. There is no index on `tasks.project_id`. A teammate proposes raising pool `max` from 10 to 100. There are 5 app instances, and the server allows 100 connections.
>
> 
>
```ts
const projects = await pool.query(
  `SELECT id, name FROM projects
   WHERE owner_id = $1 ORDER BY name LIMIT 50`,
  [userId]
);
await Promise.all(
  projects.rows.map((p) =>
    pool.query("SELECT count(*) FROM tasks WHERE project_id = $1", [p.id])
  )
);
```
>
> How much connection time does one page load use, with 50 projects? What would you change?

> [!check]- Answer & Why  
> **Cost:** 1 + 50 = 51 queries, or about 1.02 connection-seconds. One pool of 10 can serve at most about 10 page loads per second. `Promise.all` overlaps the waiting but removes no queries.
>
> **Why not `max: 100`:** five instances could then ask for 500 connections against a limit of 100. That invites `53300` refusals and adds no database capacity.
>
> **Fix:** ask once.
>
> 
>
```sql
SELECT p.id, p.name, count(t.id)::int AS task_count
FROM projects p
LEFT JOIN tasks t ON t.project_id = p.id
WHERE p.owner_id = $1
GROUP BY p.id
ORDER BY p.name
LIMIT 50;
```
>
> `LEFT JOIN` keeps projects with no tasks, and `count(t.id)` gives them 0.
>
> **Then consider the index:** `CREATE INDEX ON tasks (project_id);`. A foreign key does not create it. Check the plan with `EXPLAIN ANALYZE` on realistic data. If this owner's projects hold most of the tasks, a sequential scan may still win.

> [!question] Problem 4: The one-line migration  
> `posts` already has rows, and the app is deployed with no downtime. Every post now needs a unique `slug`. What happens with this migration, and what is your plan?
>
> 
>
```sql
ALTER TABLE posts ADD COLUMN slug text NOT NULL UNIQUE;
```

> [!check]- Answer & Why  
> **It fails** on a non-empty table, because existing rows would have `NULL` in the new column. Even with an empty table, old code that inserts without `slug` would then be rejected.
>
> **Plan:**
>
> 1. **Expand:** add `slug text`, nullable, with a unique index. Several `NULL` values do not conflict by default.
> 2. **Deploy writers:** all new posts get a slug. Reads still accept `NULL`, so the row schema uses `z.string().nullable()`.
> 3. **Wait** until every old writer has stopped.
> 4. **Backfill** existing rows, in batches if the table is large. Handle titles that would produce the same slug.
> 5. **Tighten:** add `NOT NULL`, then change the row schema to `z.string()`.
>
> On a busy table, check the locks for both the index and the `NOT NULL` step. `CREATE UNIQUE INDEX CONCURRENTLY` allows writes while building, but it cannot run inside a transaction block, so your migration tool must be configured for that.

### Novel Transfer Challenge

> [!question] The lunch card that got paid twice  
> A school uses a payment provider. When a parent tops up a lunch card, the provider sends your app a message:
>
> `{ "id": "evt_81", "cardId": 7, "amountCents": 50000 }`
>
> The provider may send the **same message more than once**, sometimes at the same moment to two different app instances. Assume the sender's signature has already been verified.
>
> Design the tables and the handler so that each top-up is credited **exactly once**, even if the app crashes partway. Also decide what your app should answer when it receives a duplicate.

> [!check]- Answer & Why  
> **Key insight:** "Have I handled this event?" is a uniqueness rule. Record the event and add the money in **one transaction**.
>
> 
>
```sql
CREATE TABLE lunch_cards (
  id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  balance_cents integer NOT NULL DEFAULT 0 CHECK (balance_cents >= 0)
);

CREATE TABLE topups (
  event_id text PRIMARY KEY,
  card_id integer NOT NULL REFERENCES lunch_cards (id) ON DELETE RESTRICT,
  amount_cents integer NOT NULL CHECK (amount_cents > 0),
  received_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX ON topups (card_id); -- for card history pages
```
>
> 
>
```ts
const TopUp = z.object({
  id: z.string().min(1),
  cardId: z.number().int().positive(),
  amountCents: z.number().int().positive(),
});

export async function recordTopUp(payload: unknown) {
  const event = TopUp.parse(payload);
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const inserted = await client.query(
      `INSERT INTO topups (event_id, card_id, amount_cents)
       VALUES ($1, $2, $3)
       ON CONFLICT (event_id) DO NOTHING`,
      [event.id, event.cardId, event.amountCents]
    );
    if (inserted.rowCount === 1) {
      await client.query(
        `UPDATE lunch_cards SET balance_cents = balance_cents + $1
         WHERE id = $2`,
        [event.amountCents, event.cardId]
      );
    }
    await client.query("COMMIT");
  } catch (error) {
    await client.query("ROLLBACK");
    throw error;
  } finally {
    client.release();
  }
}
```
>
> **Why it holds:**
>
> - **Simultaneous duplicates:** the second insert waits for the first transaction. If the first commits, the second does nothing. If the first rolls back, the second can proceed.
> - **Crash before commit:** neither the event nor the money is saved, so a retry works.
> - **Crash after commit, before replying:** the retry finds the event and adds nothing.
> - **Different top-ups for one card:** `balance_cents + $1` avoids lost updates.
> - **Unknown card:** `REFERENCES` rejects the insert, and the transaction rolls back.
>
> **Reply:** answer a duplicate with success (`2xx`), because the work is already done. If saving fails, answer with an error so the provider can retry according to its retry rules.
>
> **What would fail:** `SELECT` for the event, then `INSERT` if it is missing. Both instances can pass the check. A JavaScript `Set` of seen IDs also fails, since each instance has its own memory and loses it on restart.
