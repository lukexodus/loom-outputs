## Tables, Keys, and Queries

### Advance Organizer

**Goal.** By the end, you can work out by hand what a filter and a join return, then write the statements that create, read, change and delete stored data.

**When this applies.** Your app needs to keep data whose parts are related, such as users and the tasks they own.

**Refreshers**

- **Objects, arrays and references (ch00.it04):** an array holds items in positions, an object holds named properties, and two variables can refer to the same object.
- **Modules and project setup (ch00.it06):** `import` brings code from another module into your file.
- **Boolean logic:** `A AND B` is true only when both are true.

**New words**

| Word | Plain meaning |
| --- | --- |
| Database | A program or library that stores data and answers requests about it |
| SQL | The language used to make those requests |
| Statement | One SQL instruction |
| Query | A statement that asks for data |
| SQLite | A small database that runs inside your own program |
| Throwaway database | One kept only in memory, so it disappears when the program ends |

**Setup.** Use Node.js 22.13 or newer. SQLite is built in as `node:sqlite`, which no longer needs a special flag as of 22.13.0 and is marked a release candidate from 24.15.0. Node 22 may print an `ExperimentalWarning`. That warning does not mean your script failed. [nodejs](https://nodejs.org/download/release/v24.22.3/docs/api/sqlite.json)[nodejs](https://nodejs.org/download/release/v24.23.0/docs/api/sqlite.json)

> [!question] Entry Prediction  
> A new, empty `tasks` table receives rows with ids **12, then 10, then 11**. Each row has a number in its `id` column, and `done` starts at 0.
>
> 1. `SELECT id FROM tasks` asks for every id. In what order do they come back?
> 2. `UPDATE tasks SET done = 1` runs next. How many rows change?

> [!check]- Answer & Why  
> In the SQLite setup used here, the ids come back as **10, 11, 12**, and **all 3 rows** change.
>
> 1. A table is not an array that remembers your insertion order. Without a sorting instruction, the database chooses how to read it. Do not rely on 10, 11, 12 either.
> 2. The statement never says *which* rows, so it applies to every row.

### Conceptual Why + Worked Example

#### Step 1: One table has rows, columns and a primary key

Here is a `tasks` table, listed in the order the rows were added.

| id | owner_id | title | done |
| --- | --- | --- | --- |
| 12 | 1 | Buy milk | 0 |
| 10 | 1 | Write report | 1 |
| 11 | 2 | Fix login | 0 |

- A **row** is one record, here one task.
- A **column** is one named field that every row has, such as `title`.
- A **primary key** is the column (or set of columns) that identifies each row. No two rows may share its value. Here it is `id`.
- In `done`, 1 means yes and 0 means no.

A row resembles an object, and a column name resembles a property name. The difference is how you find one. In an array you might write `tasks[0]`, meaning "whatever is in the first position". In a table you ask for `id = 12`, meaning "this particular task, wherever it is".

A title would make a poor key, because two tasks can both be called "Buy milk".

#### Step 2: A foreign key links two tables

You could write the owner's name into every task. Renaming Ana would then mean editing many rows, and missing one would leave your data disagreeing with itself. Instead, store each user once:

| id | name |
| --- | --- |
| 1 | Ana |
| 2 | Ben |

Each task stores only `owner_id`. This is a **foreign key**: a column whose value must match a key in another table.

```mermaid
erDiagram
    USERS ||--o{ TASKS : "tasks.owner_id matches users.id"
    USERS {
        integer id PK
        text name
    }
    TASKS {
        integer id PK
        integer owner_id FK
        text title
        integer done
    }
```

Read the line as "one user can have zero or more tasks, and each task has exactly one owner". `PK` means primary key and `FK` means foreign key.

Unlike a JavaScript object reference, `owner_id` is an ordinary stored number. The link works by matching values, and the database can refuse a number that matches no user.

#### Step 3: Filter by hand with `WHERE`

**Question:** which of user 1's tasks are still open?

Test the condition `owner_id = 1 AND done = 0` on one row at a time.

| task id | `owner_id = 1`? | `done = 0`? | Both? | Result |
| --- | --- | --- | --- | --- |
| 12 | true | true | true | keep |
| 10 | true | false | false | drop |
| 11 | false | true | false | drop |

In SQL:

```sql
SELECT id, title          -- which columns to show
FROM tasks                -- which table to read
WHERE owner_id = 1        -- which rows to keep
  AND done = 0
ORDER BY id;              -- how to sort the result
```

In SQL, a single `=` inside `WHERE` **compares**. In JavaScript, a single `=` assigns.

#### Step 4: Join by hand

**Question:** what are all the open tasks, with each owner's *name*?

The names are in one table and the tasks in another. A **join** combines rows from both. Picture every possible task and user pair, then keep the pairs where `tasks.owner_id = users.id`.

| Task (owner_id, done) | with Ana (id 1) | with Ben (id 2) |
| --- | --- | --- |
| 12 Buy milk (1, 0) | ✅ 1 = 1 | ❌ 1 ≠ 2 |
| 10 Write report (1, 1) | ✅ 1 = 1 | ❌ 1 ≠ 2 |
| 11 Fix login (2, 0) | ❌ 2 ≠ 1 | ✅ 2 = 2 |

Six pairs become three matches. `WHERE done = 0` then drops task 10. Sorting by task id gives:

| name | title |
| --- | --- |
| Ben | Fix login |
| Ana | Buy milk |

```mermaid
flowchart LR
    A["FROM + JOIN: form pairs"] --> B["ON: keep matching keys"]
    B --> C["WHERE: filter rows"]
    C --> D["SELECT: pick columns"]
    D --> E["ORDER BY: sort"]
```

This is a model for working out *what* the result is. A real database may use a faster route that gives the same rows.

#### Step 5: Run the whole thing

Save this as `lesson.mjs` and run `node lesson.mjs`.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:'); // throwaway: nothing to clean up

// Create parents before children: tasks points at users.
// NOT NULL means "this column must be filled in".
db.exec(`
  CREATE TABLE users (
    id   INTEGER PRIMARY KEY,
    name TEXT NOT NULL
  );
  CREATE TABLE tasks (
    id       INTEGER PRIMARY KEY,
    owner_id INTEGER NOT NULL REFERENCES users(id), -- the foreign key
    title    TEXT NOT NULL,
    done     INTEGER NOT NULL
  );
`);

// Users go in first, so every owner_id has something to match.
db.exec(`
  INSERT INTO users (id, name) VALUES (1, 'Ana'), (2, 'Ben');
  INSERT INTO tasks (id, owner_id, title, done) VALUES
    (12, 1, 'Buy milk', 0),
    (10, 1, 'Write report', 1),
    (11, 2, 'Fix login', 0);
`);

// all() returns the result rows as an array of objects.
const show = (sql) => console.log(JSON.stringify(db.prepare(sql).all()));
// run() performs a change and reports how many rows it affected.
const change = (sql) => console.log('changed:', db.prepare(sql).run().changes);

show(`SELECT id, title FROM tasks
      WHERE owner_id = 1 AND done = 0 ORDER BY id`);

show(`SELECT users.name, tasks.title
      FROM tasks
      JOIN users ON tasks.owner_id = users.id
      WHERE tasks.done = 0
      ORDER BY tasks.id`);

change(`INSERT INTO tasks (id, owner_id, title, done)
        VALUES (13, 2, 'Pay rent', 0)`);
change(`UPDATE tasks SET done = 1 WHERE id = 12`);
change(`DELETE FROM tasks WHERE id = 11`);

show(`SELECT id, owner_id, title, done FROM tasks ORDER BY id`);

// Result rows are copies in your program, not the stored data.
const rows = db.prepare('SELECT id, title FROM tasks ORDER BY id').all();
rows[0].title = 'CHANGED IN JS';
show(`SELECT title FROM tasks WHERE id = 10`);
```

Output (apart from any warning):

```text
[{"id":12,"title":"Buy milk"}]
[{"name":"Ben","title":"Fix login"},{"name":"Ana","title":"Buy milk"}]
changed: 1
changed: 1
changed: 1
[{"id":10,"owner_id":1,"title":"Write report","done":1},{"id":12,"owner_id":1,"title":"Buy milk","done":1},{"id":13,"owner_id":2,"title":"Pay rent","done":0}]
[{"title":"Write report"}]
```

#### Why each writing statement works

| Statement | What you must say | Why |
| --- | --- | --- |
| `INSERT INTO ... VALUES` | Table, columns, values | Values match columns by their listed order |
| `UPDATE ... SET ... WHERE` | New value and target rows | `SET` says *what*, `WHERE` says *which* |
| `DELETE FROM ... WHERE` | Target rows | It removes whole rows, not single columns |

The last output line shows the database still says "Write report". Editing a returned object does not save anything. Only a statement such as `UPDATE` changes the stored row.

### Faded Example

Add this to the end of `lesson.mjs` and replace each `____`. The goal is to add Cy, give Cy a task, finish it, then remove both.

```js
change(`INSERT INTO users (id, name) VALUES (____)`);
change(`INSERT INTO tasks (id, owner_id, title, done)
        VALUES (14, ____, 'Book room', 0)`);

show(`SELECT users.name, tasks.title
      FROM tasks
      JOIN users ON ____ = ____
      WHERE users.name = 'Cy' AND ____     -- only open tasks
      ORDER BY tasks.id`);

change(`UPDATE tasks SET ____ WHERE ____`); // finish task 14

change(`DELETE FROM ____ WHERE ____`);      // first removal
change(`DELETE FROM ____ WHERE ____`);      // second removal
```

> [!question] Fill the blanks  
> Which row has to be deleted first, and why?

> [!check]- Answer & Why
>
> 
>
```js
change(`INSERT INTO users (id, name) VALUES (3, 'Cy')`);
change(`INSERT INTO tasks (id, owner_id, title, done)
        VALUES (14, 3, 'Book room', 0)`);

show(`SELECT users.name, tasks.title
      FROM tasks
      JOIN users ON tasks.owner_id = users.id
      WHERE users.name = 'Cy' AND tasks.done = 0
      ORDER BY tasks.id`);

change(`UPDATE tasks SET done = 1 WHERE id = 14`);

change(`DELETE FROM tasks WHERE id = 14`);
change(`DELETE FROM users WHERE id = 3`);
```
>
> The query prints `[{"name":"Cy","title":"Book room"}]`, and each change reports 1.
>
> - **User before task on the way in:** `owner_id = 3` must point at an existing user.
> - **Task before user on the way out:** deleting Cy first would leave task 14 pointing at nobody, so the database refuses.
> - **Join condition:** match the foreign key to the primary key. Matching `tasks.id = users.id` compares two unrelated numbers.

### Boundary Conditions & Failure Modes

#### Row order is not a promise

Save this as `order.mjs`. The `PRAGMA` line is a SQLite-specific setting that reverses the order of many unsorted queries, to expose code that depends on luck.

```js
import { DatabaseSync } from 'node:sqlite';
const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE tasks (id INTEGER PRIMARY KEY, title TEXT NOT NULL);
  INSERT INTO tasks (id, title)
  VALUES (12, 'Buy milk'), (10, 'Write report'), (11, 'Fix login');
`);
const ids = (sql) =>
  console.log(db.prepare(sql).all().map((row) => row.id).join(', '));

ids('SELECT id FROM tasks');
db.exec('PRAGMA reverse_unordered_selects = ON');
ids('SELECT id FROM tasks');
ids('SELECT id FROM tasks ORDER BY id');
```

> [!question] Predict the three lines  
> The data never changes between queries. Will the output?

> [!check]- Answer & Why
>
> 
>
```text
10, 11, 12
12, 11, 10
10, 11, 12
```
>
> The same data gave two orders without `ORDER BY`. Only the third query *asks* for an order. Other databases, including PostgreSQL, also guarantee no order without it.

If two rows tie on the sort column, their order relative to each other is still open. Add a unique column as a tie-breaker, as in `ORDER BY done, id`.

#### A missing `WHERE` means every row

| Statement, on a 3-row table | Rows changed |
| --- | --- |
| `UPDATE tasks SET title = 'x'` | 3 |
| `UPDATE tasks SET title = 'y' WHERE id = 999` | 0, with no error |
| `DELETE FROM tasks` | 3 |

Having a `WHERE` does not guarantee one row either: `WHERE owner_id = 1` can match many. Testing a primary key for equality, as in `WHERE id = 12`, matches **at most one**.

Before a risky change, run a `SELECT` with the same `WHERE` and look at what it returns.

#### The database can refuse a statement

On these tables, each mistake below throws an error that `try`/`catch` can handle.

| Mistake | Message contains |
| --- | --- |
| Insert a second task with `id = 10` | `UNIQUE constraint failed` |
| Insert a task with `owner_id = 99` | `FOREIGN KEY constraint failed` |
| Delete a user who still has tasks | `FOREIGN KEY constraint failed` |

A **constraint** is a rule the database enforces. Plain SQLite has foreign-key checking off unless you run `PRAGMA foreign_keys = ON`. `node:sqlite` turns it on by default.

#### Other limits

- **Unmatched rows disappear from this join.** A user with no tasks appears in no matching pair. Keeping such users needs a different kind of join.
- **Request data is untrusted.** Never build SQL by gluing text from a browser request into the statement. A later unit must supply the safe method before you connect these queries to real input.
- **This database is for practice.** `:memory:` data vanishes when the program ends. PostgreSQL shares these core ideas but differs in setup and some details.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Unassisted: a tiny blog  
> **authors**
>
| id | name |
| --- | --- |
| 1 | Dia |
| 2 | Eli |
| 3 | Fe |
>
> **posts** (insert in this order)
>
| id | author_id | title | published | views |
| --- | --- | --- | --- | --- |
| 103 | 2 | Caching | 1 | 40 |
| 101 | 1 | Forms | 1 | 5 |
| 104 | 1 | Cookies | 0 | 0 |
| 102 | 1 | Promises | 1 | 90 |
>
> 1. By hand, find the title and author name of published posts with more than 10 views (`>`), ordered by post id.
> 2. Write `exit.mjs` from a blank file: create both tables with their keys, insert the rows and run your query.
> 3. Publish post 104 and delete post 101. **Predict** whether the query result changes, then run it again.
> 4. Check both results with `assert.strictEqual` on `JSON.stringify(rows)`, and check that each change affected 1 row.

> [!check]- Answer & Why
>
> 
>
```js
import assert from 'node:assert/strict';
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
  CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    author_id INTEGER NOT NULL REFERENCES authors(id),
    title TEXT NOT NULL,
    published INTEGER NOT NULL,
    views INTEGER NOT NULL
  );
  INSERT INTO authors (id, name) VALUES (1, 'Dia'), (2, 'Eli'), (3, 'Fe');
  INSERT INTO posts (id, author_id, title, published, views) VALUES
    (103, 2, 'Caching', 1, 40),
    (101, 1, 'Forms', 1, 5),
    (104, 1, 'Cookies', 0, 0),
    (102, 1, 'Promises', 1, 90);
`);

const query = `
  SELECT posts.title, authors.name
  FROM posts
  JOIN authors ON posts.author_id = authors.id
  WHERE posts.published = 1 AND posts.views > 10
  ORDER BY posts.id`;
const result = () => JSON.stringify(db.prepare(query).all());
const expected =
  '[{"title":"Promises","name":"Dia"},{"title":"Caching","name":"Eli"}]';

assert.strictEqual(result(), expected);
assert.strictEqual(
  db.prepare('UPDATE posts SET published = 1 WHERE id = 104').run().changes, 1);
assert.strictEqual(
  db.prepare('DELETE FROM posts WHERE id = 101').run().changes, 1);
assert.strictEqual(result(), expected);
```
>
> **The result does not change.** Post 104 is now published but has 0 views, so it fails the other half of the `AND`. Post 101 had 5 views, so it was never in the result. Fe has no posts, so no pair includes Fe.
>
> Comparing JSON text avoids a trap: `node:sqlite` rows are built slightly differently from `{}` objects, so a strict deep comparison can fail even when all values match.

> [!question] Transfer: deleting through a web request
>
| id | author_id | body |
| --- | --- | --- |
| 7 | 1 | Nice post |
| 8 | 2 | Thanks |
| 9 | 2 | Agreed |
>
> The server knows the signed-in user is **2**. A request asks to delete comment **7**. Users may delete only their own comments.
>
> How many rows would each statement delete, if run on this original table?
>
> - A: `DELETE FROM comments`
> - B: `DELETE FROM comments WHERE author_id = 2`
> - C: `DELETE FROM comments WHERE id = 7`
>
> Write a correct statement. What should the server conclude from its change count?

> [!check]- Answer & Why  
> A deletes 3, B deletes 2 and C deletes 1. All are wrong. C targets one row, but that row belongs to someone else.
>
> 
>
```sql
DELETE FROM comments WHERE id = 7 AND author_id = 2;
```
>
> This deletes **0** rows. The `id` picks the comment, and `author_id` enforces ownership. The server must not report success.
>
> The `7` comes from the request, so it is untrusted. The `2` must come from the server's own knowledge of who is signed in. If the browser could choose it, a user could claim to be someone else.

### Retention Anchors

| When you notice... | Do this |
| --- | --- |
| You need one particular row | Filter by its primary key |
| The same fact is copied into many rows | Store it once and refer to it by key |
| You need columns from two tables | Join them, matching foreign key to primary key |
| The order matters | Write `ORDER BY`, with a tie-breaker |
| You are about to `UPDATE` or `DELETE` | Check the `WHERE` with a `SELECT` first |
| A change should affect one row | Check that `changes` is 1 |

**Invariants**

- A primary key identifies at most one row.
- A foreign key that is filled in must match an existing row, when enforcement is on.
- `WHERE` chooses rows and `SELECT` chooses columns.

**Error traps**

- "Rows come back the way I inserted them."
- "`UPDATE` or `DELETE` changes one row by default."
- "No error means something changed."
- "Editing the returned object saves it."
