## Schemas That Enforce Rules

### Advance Organizer

**Where you are.** This is the first unit on Postgres. A **database server** is a program that stores data and answers requests to read or change it, and Postgres is one such program.

**What you already have.** A table holds rows and columns, a primary key identifies one row, and a foreign key is a column that points at a row in another table. Your project folder with its `package.json` is where the app's source lives, and the database definition belongs there too.

**The problem.** A branded `Email` type with a smart constructor protects only the TypeScript code that goes through it. Types are erased at run time, and other things can write to your database: a one-off script, a teammate typing commands, a second service. A **constraint** is a rule stored *in the database* and checked on every write, whoever sends it.

| New word | Plain meaning |
| --- | --- |
| SQL | The language you use to talk to the database |
| Statement | One SQL command, ending in `;` |
| Schema | The definition of your tables and their rules |
| Image | A packaged program with everything it needs to run |
| Container | A running copy of an image, kept separate from the rest of your computer |

> [!question] Entry Prediction  
> Two signup requests for `ana@example.com` arrive at almost the same moment. Each one first asks "is this email taken?" and inserts a row only if the answer is no. Can you end up with two rows? Which would prevent it: (A) a branded `Email` type, (B) the `if` check, or (C) something inside the database?

> [!check]- Answer & Why  
> Yes, you can get two rows, and only **C** prevents it. A brand says the *string* was validated and nothing about what else is stored. The `if` check reports what was true when it ran, and the other request can insert before you act on that answer. The database sees every insert, so it can compare the new row with what is stored at the moment of writing.

---

### Concrete-to-Abstract Model

#### Step 1: Run Postgres locally in a container

Install Docker, the tool that runs containers (Docker Desktop on Windows or macOS, Docker Engine on Linux). Start it, then run this as one line:

```bash
docker run --name shop-db -e POSTGRES_PASSWORD=localdev -e POSTGRES_DB=shop -p 127.0.0.1:5432:5432 -v shop-data:/var/lib/postgresql -d postgres:18
```

| Part | What it does | Why |
| --- | --- | --- |
| `--name shop-db` | Names the container | So later commands can refer to it |
| `-e POSTGRES_PASSWORD=localdev` | Sets the admin password | The image requires one. This one is for local practice only |
| `-e POSTGRES_DB=shop` | Creates a database called `shop` | A place for your tables |
| `-p 127.0.0.1:5432:5432` | Connects a **port** (a numbered network door) on your computer to the one in the container | `127.0.0.1` means only your own computer can reach it |
| `-v shop-data:/var/lib/postgresql` | Stores data in a **volume**, storage that outlives the container | Removing the container keeps your data |
| `-d` | Runs in the background | Your terminal stays free |
| `postgres:18` | Image name and major version | A fixed version avoids surprise upgrades |

The volume path depends on the version. From version 18 the image's volume is `/var/lib/postgresql`, while 17 and older need `/var/lib/postgresql/data`. Many older tutorials show the second form. [hub.docker.com](https://hub.docker.com/_/postgres/)

Check that it is ready, then open `psql`, the Postgres command prompt:

```bash
docker exec shop-db pg_isready -h 127.0.0.1 -U postgres
docker exec -it shop-db psql -U postgres -d shop
```

`docker exec` runs a command inside the container. Wait for `accepting connections` before the second line. In `psql`, `\d customers` describes a table and `\q` quits.

Use `docker stop shop-db` and `docker start shop-db` between sessions. If port 5432 is already in use, use `-p 127.0.0.1:5433:5432` instead.

> [!question] Prediction: what survives?  
> You create a table, run `docker rm -f shop-db` (delete the container), then repeat the `docker run` command. Is the table still there?

> [!check]- Answer & Why  
> Yes. The table lives in the volume `shop-data`, not in the container, and the new container attaches the same volume. `docker volume rm shop-data` (after removing the container) is what destroys the data. The password and database-name settings apply only when the volume is empty, so changing them later has no effect on existing data.

#### Step 2: A table that accepts anything

Type these into `psql`:

```sql
CREATE TABLE customers_loose (id integer, email text);
INSERT INTO customers_loose VALUES (1, 'ana@example.com');
INSERT INTO customers_loose VALUES (1, 'ana@example.com');
INSERT INTO customers_loose VALUES (NULL, NULL);
```

All three inserts succeed. You now have two customers with the same id and email, and one with neither. `NULL` means "no value here". Your code would have to cope with these rows forever.

#### Step 3: Where a constraint sits

```mermaid
flowchart LR
    A["App request"] --> B["TypeScript parsing<br/>and smart constructors"]
    B --> D["SQL statement"]
    C["One-off script, psql,<br/>second service"] --> D
    D --> E{"Postgres:<br/>does every constraint pass?"}
    E -- "yes" --> F[("Change stored")]
    E -- "no" --> G["Error naming the rule<br/>Nothing changes"]
```

**The invariant** (a statement that is always true): *no stored row breaks a declared constraint.* A statement that would break one is rejected as a whole, so an insert of three rows with one bad row stores none of them.

| Constraint | Question it answers | What it compares against |
| --- | --- | --- |
| `NOT NULL` | Is there a value? | This one column |
| `CHECK (condition)` | Is this row acceptable? | Only the row being written |
| `UNIQUE` | Has this value been used? | Other rows in the table |
| `REFERENCES` (foreign key) | Does the target row exist? | Rows in the referenced table |
| `PRIMARY KEY` | `NOT NULL` and `UNIQUE` together | This table |

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: from business rules to schema

| Business rule | Translation |
| --- | --- |
| Every customer has an email | `NOT NULL` |
| No two customers share an email, whatever the capitals | `UNIQUE`, plus `CHECK` that it is lowercase |
| Every order belongs to a real customer | `NOT NULL` plus `REFERENCES` |
| An order total is never negative | `NOT NULL` plus `CHECK` |
| An order is pending, paid, or shipped | `NOT NULL` plus `CHECK` with a list |
| A customer with orders cannot be deleted | `ON DELETE RESTRICT` |

Save this as `schema.sql` in your project folder:

```sql
CREATE TABLE customers (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE CHECK (email = lower(email))
);

CREATE TABLE orders (
  id          integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id integer NOT NULL REFERENCES customers (id) ON DELETE RESTRICT,
  total_cents integer NOT NULL CHECK (total_cents >= 0),
  status      text    NOT NULL CHECK (status IN ('pending', 'paid', 'shipped'))
);
```

Why each choice:

1. `GENERATED ALWAYS AS IDENTITY` makes the database number the rows.
2. `UNIQUE` compares exact text, so `Ana@…` and `ana@…` count as different. `lower(email)` returns the lowercase form, and the `CHECK` refuses anything that is not already lowercase.
3. `customers` comes first because `orders` refers to it.
4. Money is stored as whole cents, which avoids rounding surprises with fractions.
5. `status IN (...)` is the database's version of the literal union `'pending' | 'paid' | 'shipped'`. You must keep the two lists matching yourself.

Copy the file into the container and run it:

```bash
docker cp schema.sql shop-db:/tmp/schema.sql
docker exec shop-db psql -U postgres -d shop -f /tmp/schema.sql
```

#### Predict, then run

Type these into `psql` one at a time, in order. Cover the last two columns and guess first.

| # | Statement | Result | Why |
| --- | --- | --- | --- |
| 1 | `INSERT INTO customers (email) VALUES ('ana@example.com');` | Accepted, id 1 | All rules pass |
| 2 | `INSERT INTO orders (customer_id, total_cents, status) VALUES (1, 2500, 'pending');` | Accepted, id 1 | Customer 1 exists |
| 3 | `INSERT INTO customers (email) VALUES (NULL);` | Rejected | `NOT NULL` |
| 4 | `INSERT INTO customers (email) VALUES ('ana@example.com');` | Rejected | `UNIQUE` |
| 5 | `INSERT INTO customers (email) VALUES ('Ana@Example.com');` | Rejected | Lowercase `CHECK` |
| 6 | `INSERT INTO orders (customer_id, total_cents, status) VALUES (999, 100, 'paid');` | Rejected | No customer 999 |
| 7 | `UPDATE orders SET total_cents = -1 WHERE id = 1;` | Rejected | Constraints apply to updates too |
| 8 | `DELETE FROM customers WHERE id = 1;` | Rejected | An order still points to this customer |

Read an error from its constraint name. Statement 4 gives:

```text
ERROR:  duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(ana@example.com) already exists.
```

The name is built from table, column, and kind (`_key` for unique, `_check`, `_fkey` for foreign key). A failed insert can still use up an id number, so gaps in ids are normal.

Each kind of failure also has a fixed code, which `psql` shows after you type `\set VERBOSITY verbose`:

| Code | Violation |
| --- | --- |
| `23502` | Not null |
| `23505` | Unique |
| `23514` | Check |
| `23503` | Foreign key |
| `23001` | `RESTRICT` (version 18 and later) |

A taken email is an *expected outcome*, so your app will later turn `23505` into a Result value rather than a crash.

#### Choosing what `ON DELETE` does

The **parent** is the row being pointed at (the customer). The **child** is the row doing the pointing (the order).

| Option | Deleting a parent that has children | Use when |
| --- | --- | --- |
| `NO ACTION` (default) | Refused | You did not need anything special |
| `RESTRICT` | Refused immediately | Children are records you must keep |
| `CASCADE` | Children are deleted too | Children are meaningless without the parent |
| `SET NULL` | Child's pointer becomes `NULL` | The child stands alone and the link is optional |

For statement 8 on version 18, the message says the delete violates the `RESTRICT` setting. Version 17 and earlier report it as an ordinary foreign key violation with code `23503`. [github](https://github.com/sequelize/sequelize/pull/18372)

*(The SQL behavior here was run on Postgres 16. The `RESTRICT` code and wording follow version 18.)*

#### Faded practice: order lines

Fill the blanks. Rules: each line belongs to a real order and disappears with it, a product code is required, quantity is at least 1, and a product appears at most once per order.

```sql
CREATE TABLE order_lines (
  order_id     integer ______ REFERENCES orders (id) ON DELETE ______,
  product_code text    ______,
  quantity     integer NOT NULL ______,
  ______ (order_id, product_code)
);
```

> [!question] Fill, then predict  
> After creating the table, what happens to each statement, run in order?
>
> 1. `INSERT INTO order_lines VALUES (1, 'MUG', 2);`
> 2. `INSERT INTO order_lines VALUES (1, 'MUG', 1);`
> 3. `INSERT INTO order_lines VALUES (1, 'PEN', 0);`
> 4. `DELETE FROM orders WHERE id = 1;`
> 5. `SELECT count(*) FROM order_lines;`

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE order_lines (
  order_id     integer NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
  product_code text    NOT NULL,
  quantity     integer NOT NULL CHECK (quantity > 0),
  UNIQUE (order_id, product_code)
);
```
>
> 1. Accepted.
> 2. Rejected. The **pair** `(1, 'MUG')` is taken. `MUG` could still appear on another order.
> 3. Rejected by the quantity `CHECK`.
> 4. Accepted. `CASCADE` removes the MUG line along with its order.
> 5. `0`.
>
> `UNIQUE` sits on its own line because it involves two columns. `PRIMARY KEY (order_id, product_code)` would also work.

#### Misconception repair 1: "My code checks first, so emails are unique"

```mermaid
sequenceDiagram
    participant A as Signup A
    participant DB as Postgres
    participant B as Signup B
    A->>DB: SELECT ana
    B->>DB: SELECT ana
    DB-->>A: no rows
    DB-->>B: no rows
    A->>DB: INSERT ana
    DB-->>A: stored
    B->>DB: INSERT ana
    alt without UNIQUE
        DB-->>B: stored, now a duplicate
    else with UNIQUE
        DB-->>B: error 23505
    end
```

Each `await` in your server code is a point where another request can run. You can replay that order yourself:

```sql
CREATE TABLE race_demo (email text NOT NULL);
SELECT count(*) FROM race_demo WHERE email = 'bo@example.com';  -- A sees 0
SELECT count(*) FROM race_demo WHERE email = 'bo@example.com';  -- B sees 0
INSERT INTO race_demo VALUES ('bo@example.com');                -- A
INSERT INTO race_demo VALUES ('bo@example.com');                -- B
SELECT count(*) FROM race_demo;                                 -- 2
```

A check in code can still give a friendly early message. The **guarantee** comes from `UNIQUE`. Declare it from the start, because Postgres refuses to add it while duplicates already exist.

#### Misconception repair 2: "`NULL = NULL` is true"

```sql
SELECT NULL = NULL AS equals, NULL IS NULL AS is_null;
```

`equals` comes back blank (`NULL`) and `is_null` comes back `t` (true). Read `NULL` in a comparison as "unknown": are two unknown values equal? Unknown. SQL logic therefore has three outcomes: true, false, and unknown.

| Where | What happens with `NULL` |
| --- | --- |
| `WHERE code = NULL` | Returns no rows. Write `code IS NULL` |
| `CHECK (price > 0)` | **Accepts** `NULL`, because a check rejects only *false* |
| `UNIQUE` | Accepts many `NULL`s by default |

So `CHECK` and `UNIQUE` do not make a value required. Add `NOT NULL` for that. Note also that an empty string `''` is a value, so `NOT NULL` accepts it. Use `CHECK (email <> '')` (`<>` means "not equal") to refuse it.

#### Boundaries: where constraints stop

- **`CHECK` sees one row.** "At most 20 bookings per event" depends on counting other rows, and Postgres refuses a `CHECK` containing a query.
- **Some many-row rules need other tools.** "No two bookings of a room overlap" needs an **exclusion constraint**, which rejects rows that conflict by a comparison such as overlapping. Limits on totals may need **locking** or **serializable transactions**, ways of controlling simultaneous writes that are covered later.
- **A foreign key proves existence, not permission.** A real `customer_id` can still belong to someone other than the person sending the request.
- **The database does not clean input.** Your smart constructor can *convert* `Ana@…` to lowercase. The constraint only *accepts or refuses*. Use both.

---

### Exit Check (Production & Transfer)

Work without looking back. Run your answer in `psql` afterwards.

> [!question] 1. Produce the schema  
> Write tables `students`, `courses`, and `enrolments` for these rules:
>
> 1. Every student has an email, stored in lowercase, shared with no one.
> 2. Every course has a unique code in uppercase (`upper()` is the counterpart of `lower()`).
> 3. Course capacity is required and at least 1.
> 4. An enrolment links a real student to a real course, once per pair.
> 5. Deleting a student removes their enrolments. A course with enrolments cannot be deleted.
> 6. A grade is optional. If present, it is 0 to 100 (`BETWEEN 0 AND 100` includes both ends).
> 7. A course never has more enrolments than its capacity.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE students (
  id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE CHECK (email = lower(email))
);
CREATE TABLE courses (
  id       integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code     text    NOT NULL UNIQUE CHECK (code = upper(code)),
  capacity integer NOT NULL CHECK (capacity >= 1)
);
CREATE TABLE enrolments (
  student_id integer NOT NULL REFERENCES students (id) ON DELETE CASCADE,
  course_id  integer NOT NULL REFERENCES courses (id)  ON DELETE RESTRICT,
  grade      integer CHECK (grade BETWEEN 0 AND 100),
  UNIQUE (student_id, course_id)
);
```
>
> `grade` has no `NOT NULL`, so "not graded yet" can be stored, and the `CHECK` lets `NULL` pass. **Rule 7 cannot be written with these constraints**, because it counts many rows. Noticing that is part of a correct answer.

> [!question] 2. Predict a new sequence  
> Start with student `mo@example.com` (id 1), course `DB101` with capacity 1 (id 1), and Mo enrolled in it. Predict each step, in order:
>
> - a. Enrol student 1 in course 1 again, with grade 90.
> - b. Insert a course `db101` with capacity 30.
> - c. Set Mo's grade to `NULL`.
> - d. Add student `kim@example.com` (id 2) and enrol her in course 1.
> - e. Delete course 1.
> - f. Delete student 1. How many enrolments remain?

> [!check]- Answer & Why
>
> - a. Rejected: `UNIQUE (student_id, course_id)`. A different grade does not make a different pair.
> - b. Rejected: the uppercase `CHECK`. `UNIQUE` alone would have allowed it, since `db101` and `DB101` are different text.
> - c. Accepted: `grade` is optional.
> - d. **Accepted**, even though capacity is 1. Nothing declared compares the enrolment count with the capacity.
> - e. Refused: `RESTRICT`, because enrolments point to it.
> - f. Accepted. Mo's enrolment cascades away, and **1** remains (Kim's).

> [!question] 3. Explain the cause  
> A teammate says: "We validate with Zod and check for existing rows in server code, so database constraints are redundant." Answer in three or four sentences.

> [!check]- Answer & Why  
> A strong answer covers three causes. Zod checks the shape and content of one input, but cannot know what other requests are writing at the same time. A look-then-insert check can be interleaved, so two requests both pass it. Code checks protect only the paths that run them, while a constraint is checked on every write from every source. The layers complement each other: code gives early, helpful messages, and the database gives the guarantee.

---

### Retention Anchors

**Core primitives**

- A container runs Postgres, and a volume keeps its data.
- `NOT NULL` requires a value, `CHECK` judges one row, `UNIQUE` compares rows, and `REFERENCES` requires a target.
- `ON DELETE` decides what happens to children: refuse, cascade, or set `NULL`.

**Causal edges**

- Check and insert are separate steps → another request can act between them → declare `UNIQUE`.
- `NULL` comparisons give unknown → `CHECK` does not reject them → add `NOT NULL` when a value is required.
- Types are erased and writers vary → shared rules belong with the data.

**Boundary conditions**

- Rules that count or compare many rows go beyond `CHECK`.
- `UNIQUE` is exact about capitals.
- A valid reference is not authorization.

**Next:** how your TypeScript code sends values to these tables safely and reads them back.
