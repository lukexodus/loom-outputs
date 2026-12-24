## Migrations Without Breaking Running Code

### Advance Organizer

**Goal.** Rename a database column while the app stays usable, then write the files that do it.

**What you need from last unit.** Your data access functions send SQL with `$1` placeholders, check the rows that come back, and return DTOs (plain objects shaped for the rest of the app).

**When this applies.** You want to change the **schema** (the tables, columns and rules in the database), the database already holds real data, and the app must keep running.

| Term | Plain meaning |
| --- | --- |
| **Deploy** | Replacing the running version of your app with a new one |
| **Rolling deploy** | New copies of the app start before all old copies stop, so both run for a while |
| **Migration** | A file of SQL that moves the schema, or its data, one step forward |
| **Versioned migrations** | Numbered migration files, applied in order, with a record of which ones have run |
| **Backfill** | Filling a new column for rows that already exist |
| **Expand, migrate, contract** | Add the new shape, move data and code onto it, then remove the old shape |

---

> [!question] Entry Prediction  
> Your `users` table has a column called `name`. You want to call it `display_name`. In one release, you run this and then roll out new code that uses `display_name`:
>
> 
>
```sql
ALTER TABLE users RENAME COLUMN name TO display_name;
```
>
> The new code is correct and the SQL is correct. Does anything fail? When?

> [!check]- Answer & Why  
> **Yes. Every old copy of the app that is still running fails as soon as it touches `name`.**
>
> The database changes at one moment. The app copies change at other moments. Between those moments, old code asks for a column that no longer exists.
>
> Running the migration *after* the new code doesn't help. Then the new code asks for `display_name` before it exists.

---

### Conceptual Why + Worked Example

#### Code and schema do not change together

A tempting belief is that "deploying" swaps the code and the database at the same instant. It doesn't.

```mermaid
sequenceDiagram
    participant R as Release process
    participant O as Old app copy
    participant DB as Postgres
    participant N as New app copy
    R->>DB: rename name to display_name
    O->>DB: SELECT name
    DB-->>O: error, column does not exist
    R->>N: start new copy
    N->>DB: SELECT display_name
    DB-->>N: rows
    R->>O: stop old copy
```

This gives the one rule behind the whole procedure:

> **At every moment, every running version of the code must work with the current schema, and with the data the other running versions write.**

#### Set up the experiment

Use an empty **practice** database called `shop` in your Postgres container. In a new folder:

```bash
npm init -y
npm pkg set type=module
npm install pg
npm install --save-dev node-pg-migrate
export DATABASE_URL=postgres://postgres:dev@localhost:5432/shop
```

Change the password and port in that last line to match your container. These examples were run with node-pg-migrate 9.0.1, PostgreSQL 16 and Node 22. You need Node 22.18 or newer to run `.ts` files directly.

Create `migrations/001_create-users.sql`. It stands for the schema already live in production. Notice the rules from **Schemas That Enforce Rules**: `NOT NULL` and `CHECK`.

```sql
-- Up Migration
CREATE TABLE users (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text NOT NULL CHECK (name <> '')
);
INSERT INTO users (email, name)
VALUES ('ana@example.com', 'Ana'), ('ben@example.com', 'Ben');
```

Apply it:

```bash
npx node-pg-migrate up
```

The tool runs each file it has not run before, in order, and writes the file's **name** into a table called `pgmigrations`. The line `-- Up Migration` marks the forward step.

#### Misconception: "If I edit a migration, the database updates"

The record holds names, not contents. If you change the SQL inside `001_create-users.sql` and run `up` again, you get:

```text
No migrations to run!
```

Your existing database stays as it was. A brand-new database would run the edited file, so the two would now differ without any warning.

**Rule:** once a migration has been applied anywhere that matters, never edit it. Write a new file with the next number.

#### The plan: four releases

In each release, **run the migration first, then roll out the code**.

| Release | Migration | Code after release | Writes | Reads |
| --- | --- | --- | --- | --- |
| start | 001 | v1 | `name` | `name` |
| A (expand) | 002 add `display_name` | v2 | **both** | `name` |
| B (migrate) | 003 backfill, require new | v3 | **both** | `display_name` |
| C (stop using old) | 004 make `name` optional | v4 | `display_name` | `display_name` |
| D (contract) | 005 drop `name` | v4 | `display_name` | `display_name` |

Finish each release, with all old copies gone, before starting the next.

#### The app code: the DTO stays the same

The rest of your app sees `displayName` throughout. Only the SQL inside the data access layer changes. Here is the v1 read:

```ts
// data/users.ts
import "server-only";
import { z } from "zod";
import type { Client } from "pg";

const UserRow = z.object({ id: z.number(), shown: z.string() });
export type UserDTO = { id: number; displayName: string };

export async function getUser(db: Client, id: number): Promise<UserDTO | null> {
  const result = await db.query(
    "SELECT id, name AS shown FROM users WHERE id = $1", // v3 reads display_name
    [id],
  );
  if (result.rows.length === 0) return null;
  const row = UserRow.parse(result.rows[0]);
  return { id: row.id, displayName: row.shown };
}
```

`name AS shown` means "return the `name` column under the label `shown`."

#### A test that imitates the overlap

To test a rolling deploy, let one version write and the other read. Save the SQL of all four versions in `versions.ts`. `RETURNING id` makes an `INSERT` hand back the new row's id.

```ts
export type Version = {
  insert: string; // $1 = email, $2 = the person's name
  update: string; // $1 = id,    $2 = the new name
  select: string; // $1 = id;    returns a field called "shown"
};

export const versions: Record<string, Version> = {
  v1: {
    insert: "INSERT INTO users (email, name) VALUES ($1, $2) RETURNING id",
    update: "UPDATE users SET name = $2 WHERE id = $1",
    select: "SELECT name AS shown FROM users WHERE id = $1",
  },
  v2: {
    insert: "INSERT INTO users (email, name, display_name) VALUES ($1, $2, $2) RETURNING id",
    update: "UPDATE users SET name = $2, display_name = $2 WHERE id = $1",
    select: "SELECT name AS shown FROM users WHERE id = $1",
  },
  v3: {
    insert: "INSERT INTO users (email, name, display_name) VALUES ($1, $2, $2) RETURNING id",
    update: "UPDATE users SET name = $2, display_name = $2 WHERE id = $1",
    select: "SELECT display_name AS shown FROM users WHERE id = $1",
  },
  v4: {
    insert: "INSERT INTO users (email, display_name) VALUES ($1, $2) RETURNING id",
    update: "UPDATE users SET display_name = $2 WHERE id = $1",
    select: "SELECT display_name AS shown FROM users WHERE id = $1",
  },
};
```

Then `overlap.ts`. `process.argv.slice(2)` is the list of words you type after the file name.

```ts
import assert from "node:assert/strict";
import { Client } from "pg";
import { versions } from "./versions.ts";

const db = new Client({ connectionString: process.env.DATABASE_URL });
await db.connect();

async function check(writer: string, reader: string) {
  try {
    const email = `${crypto.randomUUID()}@test.local`;
    const created = await db.query(versions[writer].insert, [email, "Cy"]);
    const id = created.rows[0].id;
    const first = await db.query(versions[reader].select, [id]);
    assert.equal(first.rows[0].shown, "Cy", `after insert, reader saw ${first.rows[0].shown}`);
    await db.query(versions[writer].update, [id, "Cyrus"]);
    const second = await db.query(versions[reader].select, [id]);
    assert.equal(second.rows[0].shown, "Cyrus", `after update, reader saw ${second.rows[0].shown}`);
    console.log(`ok    ${writer} writes, ${reader} reads`);
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error);
    console.log(`FAIL  ${writer} writes, ${reader} reads: ${message}`);
  }
}

const [oldVersion, newVersion] = process.argv.slice(2);
await check(oldVersion, newVersion);
await check(newVersion, oldVersion);
await db.end();
```

#### Release A: expand

`migrations/002_add-display-name.sql`:

```sql
-- Up Migration
ALTER TABLE users ADD COLUMN display_name text CHECK (display_name <> '');
```

```bash
npx node-pg-migrate up
node overlap.ts v1 v2
```

```text
ok    v1 writes, v2 reads
ok    v2 writes, v1 reads
```

- **Why no `NOT NULL` yet?** v1 doesn't know the column exists. Its inserts would be rejected.
- **Why repeat the `CHECK`?** The new column needs the same protection as the old one. A `CHECK` like this still lets `NULL` through, so v1 is unaffected.
- **Why does v2 still read `name`?** It is the only column that *every* running version writes. Try `node overlap.ts v1 v3`: v3 reads `display_name` and reports `after insert, reader saw null`.

#### Release B: backfill, then switch reads

Wait until no v1 copy is running. Then add `migrations/003_backfill-display-name.sql`:

```sql
-- Up Migration
UPDATE users SET display_name = name
WHERE display_name IS DISTINCT FROM name;

ALTER TABLE users ALTER COLUMN display_name SET NOT NULL;
```

```bash
npx node-pg-migrate up
node overlap.ts v2 v3
```

```text
ok    v2 writes, v3 reads
ok    v3 writes, v2 reads
```

- **Why wait for v1 to stop?** A v1 write after the backfill would change `name` and leave `display_name` empty or out of date.
- **Why `IS DISTINCT FROM`?** It means "is different from, counting `NULL` as a value." It catches empty copies *and* stale ones, such as a row v2 wrote and v1 later renamed.
- **Why `SET NOT NULL` now?** Every row is filled and every running version writes the column. The database now guarantees what v3 expects.

#### Release C: stop writing the old column

v4 will not supply `name`, but `name` is still `NOT NULL`. Run `node overlap.ts v3 v4` **before** migration 004 and the v4 insert fails:

```text
null value in column "name" of relation "users" violates not-null constraint
```

So relax the old rule first, in `migrations/004_make-name-optional.sql`:

```sql
-- Up Migration
ALTER TABLE users ALTER COLUMN name DROP NOT NULL;
```

After `up`, both directions of `node overlap.ts v3 v4` print `ok`.

#### Release D: contract

Once no v3 copy is running, add `migrations/005_drop-name.sql`:

```sql
-- Up Migration
ALTER TABLE users DROP COLUMN name;
```

Run `up`, then `node overlap.ts v4 v4`.

**Add each migration file only in its own release.** `up` applies *every* pending file. If all five are already in the folder, one command runs the drop right away, and your careful plan becomes a single step.

---

### Faded Example

A table `orders` has `addr text NOT NULL`. Rename it to `shipping_address`. Fill blanks **A** to **E**.

```sql
-- 002 (release A)
ALTER TABLE orders ________;                      -- A
```

```ts
// v2: $1 = id, $2 = new address
const update = "UPDATE orders SET ________ WHERE id = $1";      // B
const select = "SELECT ________ AS shown FROM orders WHERE id = $1"; // C
```

```sql
-- 003 (release B)
UPDATE orders SET shipping_address = addr
WHERE ________;                                   -- D

ALTER TABLE orders ALTER COLUMN shipping_address SET NOT NULL;
```

**E:** In which release do you run `ALTER TABLE orders ALTER COLUMN addr DROP NOT NULL`, and why then?

> [!question] Fill A to E before opening the key  
> For each blank, name which other running version you are protecting.

> [!check]- Answer & Why  
> **A:** `ADD COLUMN shipping_address text`. It must allow `NULL`, because v1 inserts don't mention it.
>
> **B:** `addr = $2, shipping_address = $2`. Old copies read `addr`, and the next version will read `shipping_address`.
>
> **C:** `addr`. v1 is still writing only `addr`, so it is the only column that is always current.
>
> **D:** `shipping_address IS DISTINCT FROM addr`. Using `IS NULL` would miss stale copies. If v2 wrote "1 Oak St" to both and v1 then changed `addr` to "9 Elm St", the new column is filled but wrong.
>
> **E:** Release C, **before** rolling out v4. v4 stops supplying `addr`, so the rule requiring it must already be gone.

---

### Boundary Conditions & Failure Modes

#### Some schema changes make queries wait

A **lock** is a temporary claim on a table that makes some other queries wait. In Postgres, `ALTER TABLE` takes the strongest one, `ACCESS EXCLUSIVE`, unless the documentation says otherwise for that form. It blocks even reads. Whether you notice depends on how long it is held, which depends on table size and traffic. [postgresql](https://postgresql.org/docs/18/sql-altertable.html)

| Change | What to expect on a large, busy table |
| --- | --- |
| Add a column with no default and no rule | Brief, because existing rows are not rewritten |
| Add a column with a `CHECK` (our 002) | Existing rows are checked while the lock is held |
| `SET NOT NULL` (our 003) | Reads the whole table, unless a validated `CHECK` already proves there are no `NULL`s |
| Drop a column | Usually brief, but the data is gone [postgresql](https://postgresql.org/docs/18/sql-altertable.html) |

Even a brief change can stall the app. It may have to wait for a slow query to finish, and newer queries then line up behind it. Putting this at the top of a migration makes it give up instead:

```sql
SET lock_timeout = '2s';
```

A failed run is something you can retry later.

#### The safer `NOT NULL` for large tables

1. `ALTER TABLE users ADD CONSTRAINT dn_present CHECK (display_name IS NOT NULL) NOT VALID;` enforces the rule on new writes without checking old rows.
2. `ALTER TABLE users VALIDATE CONSTRAINT dn_present;` checks old rows, and lets reads and writes continue meanwhile. [neon](https://neon.com/postgresql/18/not-null-as-not-valid)
3. `SET NOT NULL` can then skip its full read.

Run steps 1 and 2 in **separate** `up` runs. By default the tool treats all pending files as one group, so a lock taken by the first file is held until the last one finishes. PostgreSQL 18 can also add a `NOT NULL` rule itself as `NOT VALID`. [neon](https://neon.com/postgresql/18/not-null-as-not-valid)

#### Large backfills go in batches

One `UPDATE` over millions of rows runs for a long time and can make other writes wait. Instead, after release A, copy in small chunks with a script. `LIMIT $1` caps how many rows are picked.

```ts
// backfill.ts
import { Client } from "pg";

const db = new Client({ connectionString: process.env.DATABASE_URL });
await db.connect();

let changed: number;
do {
  const result = await db.query(
    `UPDATE users SET display_name = name
     WHERE id IN (
       SELECT id FROM users
       WHERE display_name IS DISTINCT FROM name
       LIMIT $1
     )`,
    [1000],
  );
  changed = result.rowCount ?? 0;
  console.log(`copied ${changed}`);
} while (changed > 0);
await db.end();
```

Each batch is saved as it finishes. If the script stops, run it again and it continues with the rows that still differ.

#### Other ways the plan breaks

- **Hidden old code.** Reports, scheduled scripts and other services that use `name` count as old versions. Find them before release D.
- **Rolling back too far.** Going back one release of code is safe in this plan. After release B, going back to v1 is not, because its inserts omit the required `display_name`.
- **Expecting "undo" to restore data.** Re-adding a dropped column gives you an empty column. Recovering the values needs a backup.
- **When you can skip all this.** If you can stop every user of the database during the change, or nothing uses the column yet, a one-step rename is reasonable.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A live table is `posts (id, headline text NOT NULL CHECK (headline <> ''))`. Rename `headline` to `title` with no broken requests. Without looking back, write:
>
> 1. What each release does, including what the code writes and reads.
> 2. All the migration SQL.
> 3. The one point where you must wait before running the backfill, and why.

> [!check]- Answer & Why
>
| Release | Migration | Code writes | Code reads |
| --- | --- | --- | --- |
| A | 002 | both | `headline` |
| B | 003 | both | `title` |
| C | 004 | `title` | `title` |
| D | 005 | `title` | `title` |
>
> 
>
```sql
-- 002
ALTER TABLE posts ADD COLUMN title text CHECK (title <> '');
-- 003
UPDATE posts SET title = headline WHERE title IS DISTINCT FROM headline;
ALTER TABLE posts ALTER COLUMN title SET NOT NULL;
-- 004
ALTER TABLE posts ALTER COLUMN headline DROP NOT NULL;
-- 005
ALTER TABLE posts DROP COLUMN headline;
```
>
> Each block is its own file, shipped in its own release.
>
> **Wait** until every copy of the original code has stopped. It writes only `headline`, so any write after the backfill would leave `title` empty or stale.

> [!question] Transfer: the meaning changes too  
> `products.price_dollars numeric(10,2) NOT NULL` (an exact number with two decimal places) must become `price_cents integer`. So `19.99` becomes `1999`. Old code works in dollars. New code works in cents.
>
> What do v2 writes and reads look like, and what is the backfill?

> [!check]- Answer & Why  
> The releases are the same. What changes is that **copying now means converting**, in both the backfill and the v2 SQL. `::integer` means "turn this into a whole number."
>
> 
>
```sql
-- v2 update: $1 = id, $2 = price in cents
UPDATE products
SET price_dollars = $2::integer / 100.0, price_cents = $2
WHERE id = $1;

-- v2 read: still from the old column, converted
SELECT round(price_dollars * 100)::integer AS cents
FROM products WHERE id = $1;

-- backfill, after all v1 copies stop
UPDATE products
SET price_cents = round(price_dollars * 100)::integer
WHERE price_cents IS DISTINCT FROM round(price_dollars * 100)::integer;
```
>
> v2 inserts must fill both columns the same way. The rest follows the rename: require `price_cents`, make `price_dollars` optional, then drop it. If the old column had a rule such as `price_dollars >= 0`, give `price_cents` the matching one.
>
> **Why not change the column's type in place?** Old code would send dollars into a column that now means cents. `19.99` could be stored as `20`, meaning 20 cents. That is wrong data with no error, which is worse than a crash.

---

### Retention Anchors

**Decision triggers**

- About to rename, remove or change the meaning of a column in a live database? Use expand, migrate, contract.
- About to add a rule such as `NOT NULL`? Ask whether every running version already satisfies it.
- Large or busy table? Check what the change locks and for how long.

**Invariants**

- Every running version works with the current schema and with the others' writes.
- Read the column that every running version writes.
- Backfill only after every writer of just the old column has stopped.
- An applied migration is history. Add a new file.

**Error traps**

| Trap | What you see |
| --- | --- |
| Rename in one step | `column "name" does not exist` |
| Switch reads too early | Missing or stale values |
| Stop writing before relaxing the old rule | `violates not-null constraint` |
| Edit an applied file | `No migrations to run!` |
| Commit all migration files at once | The old column is dropped while old code still needs it |
