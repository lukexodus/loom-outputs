---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Schemas] An app checks that an email is unused and then inserts it. Why can duplicates still appear?
A: Another request can insert the same email between the check and the insert. Declare `UNIQUE`.
Extra: The database enforces the rule as part of the write, so no gap depends on app timing.

---

Q: [Ch05 / Schemas] A column has `CHECK (price > 0)`. Why can a row with a `NULL` price still be inserted?
A: `NULL > 0` is unknown, and `CHECK` rejects only false. Add `NOT NULL`.
Extra: `CHECK` judges a value's condition, while `NOT NULL` requires the value to exist.

---

Q: [Ch05 / Schemas] TypeScript already types `quantity`, but an app and an import script both write it. Where should "never negative" be enforced?
A: In the database, with a `CHECK` constraint (plus `NOT NULL` if required).
Extra: Types are erased at runtime and do not constrain other writers.

---

Q: [Ch05 / Schemas] `email` is `text UNIQUE`. How do you also stop `Ana@x.com` and `ana@x.com` from both existing?
A: Add a unique index on `lower(email)`, or normalize the value and enforce that form in the schema.
Extra: Plain `UNIQUE` on ordinary text treats different capitals as different values.

---

Q: [Ch05 / Schemas] Why can't a simple `CHECK` enforce "at most 5 projects per user"?
A: The rule counts many rows, but `CHECK` is meant to judge the row being written.
Extra: One option is to lock the user row, then count and insert, with every writer following that protocol.

---

Q: [Ch05 / Schemas] A request supplies a `project_id` that satisfies its foreign key. What has NOT been proven?
A: That this user is allowed to access that project.
Extra: `REFERENCES` checks that the target exists, while authorization checks who may use it.

---

Q: [Ch05 / Schemas] Comments must survive when their author is deleted. Which `ON DELETE` behavior fits, and what must the column allow?
A: `SET NULL`, on a nullable author column.
Extra: `CASCADE` would delete the comments, and `SET NULL` cannot succeed on a `NOT NULL` column.

---

Q: [Ch05 / Local Postgres] You want to replace the Postgres container without losing rows. What must hold the data?
A: A persistent volume mounted at Postgres's data directory.
Extra: The container is replaceable, but removing the volume removes the stored database.

---

Q: [Ch05 / Parameterized Queries] Why does a `$1` placeholder stop an input value from changing the meaning of a query?
A: The SQL text and the value travel separately, so the value is treated as data, never parsed as SQL.
Extra: This holds only if outside input is not also concatenated into the SQL text.

---

Q: [Ch05 / Parameterized Queries] An input passed validation. May you now concatenate it into SQL?
A: No. Send it through the values array.
Extra: Validation judges whether a value is acceptable, while parameterization keeps it from becoming code.

---

Q: [Ch05 / Parameterized Queries] A user chooses which column to sort by. How do you put that choice into SQL safely?
A: Map the input through an allow-list to a column name written in your source code.
Extra: Placeholders carry values, not identifiers or keywords.

---

Q: [Ch05 / Parameterized Queries] `ORDER BY $1` receives `'name'` and raises no error. Why are the rows still not sorted by name?
A: It orders by the same constant string for every row, not by the `name` column.
Extra: A query that runs successfully can still ignore what you meant.

---

Q: [Ch05 / Data Access Layer] What is missing when code trusts a row because it called `query<User>`?
A: A runtime check: treat the row as `unknown` and parse it.
Extra: The generic is a claim to the compiler and inspects nothing returned by the database.

---

Q: [Ch05 / DTOs] A function typed to return `ProfileDTO` returns the whole user row object. Why can secrets still leak?
A: The type does not remove properties. Build a new object with only the chosen fields.
Extra: Selecting only needed columns also keeps secrets from entering the app in the first place.

---

Q: [Ch05 / Migrations] Why can renaming a live column in one step break a deployment?
A: Running code that still uses the old name fails with "column does not exist".
Extra: Use expand, migrate, contract so every running version works with the current schema.

---

Q: [Ch05 / Migrations] Old and new app versions are both running during a column change. Which column is safe to read?
A: The column that every running version writes.
Extra: Switching reads too early returns missing or stale values.

---

Q: [Ch05 / Migrations] Why must old-column-only writers stop before the final backfill?
A: They can write after the backfill passes, leaving the new column missing or stale.
Extra: A backfill repairs past data, not future writes by old code.

---

Q: [Ch05 / Migrations] New code is about to stop writing an old `NOT NULL` column that has no default. What must happen first?
A: Relax the constraint with a migration.
Extra: Otherwise inserts from the new code violate `NOT NULL`.

---

Q: [Ch05 / Migrations] Before adding `NOT NULL` to a live column, what must be true beyond fixing existing rows?
A: Every running version must already supply a non-null value on its writes.
Extra: On a large or busy table, also check what the change locks and for how long.

---

Q: [Ch05 / Migrations] You edit an already-applied migration file and see `No migrations to run!`. How should you make the change?
A: Add a new migration file.
Extra: An applied migration is history, and the runner does not rerun it just because its contents changed.

---

Q: [Ch05 / Migrations] Why is it dangerous to ship the expand and contract migration files in one commit and run all pending migrations?
A: The old column can be dropped while running code still needs it.
Extra: The phases must be separated by deployments, not only by filenames.

---

Q: [Ch05 / Pooling] Why share one pool per process instead of opening a connection for every request?
A: Connections are costly to open and limited by the server, so reuse them.
Extra: A pool also queues excess work when all its connections are busy.

---

Q: [Ch05 / Pooling] Four app processes each have one pool with `max: 10`. How many connections can they demand in total?
A: Up to 40.
Extra: `max` is per pool, so scaling processes multiplies demand on the server.

---

Q: [Ch05 / Pooling] A pool wait timeout vs error `53300`: what limit does each point to?
A: A pool wait timeout points to your pool's queue; `53300` means the server refused another connection.
Extra: Raising pool `max` may ease the first but can cause the second.

---

Q: [Ch05 / Pooling] A pool has 10 connections. Query holding time rises from 50 ms to 500 ms. What happens to its maximum throughput?
A: It falls from about 200 to about 20 queries per second.
Extra: The ceiling is roughly pool size divided by holding time.

---

Q: [Ch05 / Pooling] Why keep the pool on `globalThis` when development reloads re-run modules?
A: So the new module run reuses the existing pool instead of creating another.
Extra: Each extra pool can hold its own set of connections.

---

Q: [Ch05 / Transactions] Why is sending `BEGIN`, the writes, and `COMMIT` through separate `pool.query` calls unsafe?
A: They may run on different connections. Check out one client and use it throughout.
Extra: A transaction belongs to a connection, so roll back on failure and release the client afterward.

---

Q: [Ch05 / Concurrency] Two Read Committed transactions read a balance, calculate in the app, and write it. Why can one update be lost?
A: Both can calculate from the same old value, and the later write overwrites the earlier one.
Extra: A transaction gives all-or-nothing behavior but does not by itself make read-calculate-write safe.

---

Q: [Ch05 / Concurrency] Atomic `UPDATE` vs `SELECT ... FOR UPDATE`: when do you need the explicit lock?
A: When the app must read and make a decision that cannot be expressed safely in one `UPDATE`.
Extra: Take the lock before deciding and keep it in the same transaction through the write.

---

Q: [Ch05 / Concurrency] `SET stock = stock - $1 WHERE id = $2 AND stock >= $1` changes zero rows. What must the app do?
A: Treat the operation as refused, not successful (the row is missing or stock is insufficient).
Extra: An `UPDATE` matching no rows is not a SQL error.

---

Q: [Ch05 / Concurrency] One transaction holds `FOR UPDATE` on a row. Can another session's plain `SELECT` rely on that lock to make it wait?
A: No. Plain reads are not blocked by row locks.
Extra: A read that must participate in the locking protocol needs a suitable locking clause.

---

Q: [Ch05 / Concurrency] One transaction locks account A then B, while another locks B then A. What design change prevents this deadlock?
A: Lock the rows in one consistent order everywhere.
Extra: Each transaction can otherwise hold the lock the other is waiting for.

---

Q: [Ch05 / Serializable] Postgres aborts your transaction with a serialization failure. What should your code retry?
A: The whole transaction, including its reads and decisions.
Extra: Retrying only the failed statement would reuse an invalid view of the data, so bound the retries too.

---

Q: [Ch05 / Indexes] `orders.user_id REFERENCES users(id)` is often filtered. Does the foreign key give it an index?
A: No. Create one if the query and data justify it.
Extra: Primary keys and `UNIQUE` constraints create indexes, but referencing columns are not indexed automatically.

---

Q: [Ch05 / Query Plans] Why might Postgres ignore an index and scan a small table sequentially?
A: Reading the table directly can cost less than going through the index.
Extra: The same can happen when a condition matches much of a large table.

---

Q: [Ch05 / Indexes] Why not index every column just in case some query needs it?
A: Each index adds storage and can add work to writes.
Extra: Choose indexes from real query patterns and verify their plans.

---

Q: [Ch05 / Query Plans] You want `EXPLAIN ANALYZE` measurements for a `DELETE` without keeping the deletion. What do you do?
A: Run it between `BEGIN` and `ROLLBACK` on one connection, away from production.
Extra: `EXPLAIN ANALYZE` really executes the statement, including taking its locks.

---

Q: [Ch05 / N+1] You wrap 100 per-item queries in `Promise.all`. What improves, and what stays unchanged?
A: Waiting can overlap, but there are still 100 item queries.
Extra: Concurrency is limited by the pool and does not remove the N+1 pattern.

---

Q: [Ch05 / N+1] A list page renders a child component per post, and each child queries its author. How do you fix the query growth?
A: Load the authors with a join or one `= ANY` batch, then pass the data to the children.
Extra: N+1 can hide across components even when no query appears inside an explicit loop.
