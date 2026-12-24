## Tables, Keys, and Row Changes in Postgres

### Advance Organizer

**Where you are.** This is the second pre-training unit. A *data pipeline* is a chain of programs that moves records from one place to another, and many pipelines read from or write to *tables*.

**What you bring.** From ch00.it01 you can treat a record as a dictionary and loop over a list of records. You can also run a terminal command and read what it prints.

**The problem.** Python will accept almost any record you put in a list:

```python
products = [
    {"id": 1, "name": "mug",  "stock": 5},
    {"id": 1, "name": "lamp", "stock": "lots"},   # same id, and a word as a quantity
    {"name": None},                               # no id, no real name
]
```

A **database** is a program that stores data and can enforce rules about it. **Postgres** is one such database, and **SQL** is the language you use to give it instructions. In this unit you declare the rules once, and Postgres refuses every row that breaks them.

**By the end**, you should be able to write a table and its row changes from a blank page, and predict which statements Postgres rejects.

> [!question] Entry Prediction  
> A *statement* is one complete SQL instruction, ending in `;`. The first one below creates an empty table with two columns. Each of the other four tries to add one row.
>
> 
>
```sql
CREATE TABLE contacts (id integer, email text UNIQUE);
INSERT INTO contacts VALUES (1, 'a@x.com');
INSERT INTO contacts VALUES (1, 'b@x.com');
INSERT INTO contacts VALUES (2, NULL);
INSERT INTO contacts VALUES (3, NULL);
```
>
> `UNIQUE` means "no repeats" and `NULL` means "no value here". Which `INSERT` statements are rejected? Write down your answer and your reason.

> [!check]- Answer & Why  
> **None are rejected.**
>
> - The repeated `1` is allowed because no rule was declared on `id`. Its name does nothing.
> - The two `NULL` emails are allowed because Postgres does not treat one unknown value as equal to another, unless you ask it to.
>
> If you predicted a rejection, note which of these two ideas led you there. Both are repaired below.

### Concrete-to-Abstract Model

#### Start a practice database

This unit assumes Postgres 15 or newer is already installed and running. `psql` is the terminal program for typing SQL into Postgres. Run these in your terminal:

```bash
createdb practice     # make an empty scratch database
psql practice         # open it
```

Then, inside `psql`:

```sql
SELECT version();     -- shows which Postgres version you have
\pset null 'NULL'
```

The second line is a `psql` setting, not SQL. It prints the word `NULL` for missing values, which would otherwise look blank.

#### A table has typed columns

A **table** is a named collection of records. Each record is a **row**, and each named field is a **column**. Unlike a list of dictionaries, every row has the same columns, and every column has a **type**: the kind of value it can hold.

| Type | Holds | Example |
| --- | --- | --- |
| `integer` | whole numbers (within a range of about ±2.1 billion) | `5` |
| `text` | strings of characters | `'mug'` |
| `numeric(10,2)` | exact decimals: up to 10 digits, 2 after the point | `19.99` |

Text values take **single** quotes. Double quotes mean "this is the name of something", so `"mug"` makes Postgres look for a column called `mug` and report an error.

#### Grounded case: a shop's products

The shop states four facts, and each becomes part of one line:

| Shop's fact | Column line | Why |
| --- | --- | --- |
| Every product has its own number | `id integer PRIMARY KEY` | must be present and never repeated |
| A shelf code is optional, but two products never share one | `sku text UNIQUE` | no repeats among known codes |
| Every product has a name | `name text NOT NULL` | must be present, may repeat |
| Stock may not have been checked yet | `stock integer` | may be unknown |

(`sku` is the usual short name for a shop's product code.)

```sql
CREATE TABLE products (
    id    integer PRIMARY KEY,
    sku   text    UNIQUE,
    name  text    NOT NULL,
    stock integer
);
```

Postgres replies `CREATE TABLE`.

#### Keys and NULL

A **constraint** is a rule that Postgres enforces on a table. You just wrote three kinds:

| Constraint | Repeated value? | `NULL`? | How many per table |
| --- | --- | --- | --- |
| `PRIMARY KEY` | rejected | rejected | at most one |
| `UNIQUE` | rejected | **allowed, several times** | any number |
| `NOT NULL` | allowed | rejected | any number |

A **key** is a column (or set of columns) whose values are not allowed to repeat. The **primary key** is the one you choose as each row's official identity.

**`NULL` means the value is unknown or missing.** It is not zero, and it is not the empty string `''`. If two people's phone numbers are both unknown, are the numbers the same? You cannot tell, and SQL answers the same way:

```sql
SELECT 5 = 5;          -- t     (true)
SELECT 5 = 7;          -- f     (false)
SELECT NULL = NULL;    -- NULL  (unknown)
SELECT 10 + NULL;      -- NULL  (ten plus an unknown is unknown)
SELECT NULL IS NULL;   -- t
```

Here `SELECT` simply prints the result of an expression. To ask "is this missing?", use `IS NULL`, never `= NULL`.

#### The structure: gates a row must pass

```mermaid
flowchart TD
    A["New row from INSERT, or changed row from UPDATE"] --> B{"Can every value be converted to its column type?"}
    B -- No --> X["Statement rejected: table stays as it was"]
    B -- Yes --> C{"NULL in a NOT NULL or PRIMARY KEY column?"}
    C -- Yes --> X
    C -- No --> D{"Known key value already held by another row?"}
    D -- Yes --> X
    D -- No --> E["Row passes and is stored"]
```

**The invariant** (a rule that stays true after every statement): *every stored row satisfies every declared constraint.* A statement that would break one is rejected as a whole. Postgres enforces what you declared, not what you meant.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: INSERT

**`INSERT`** adds rows. You name the table, the columns, then the values in matching order. A column you leave out of this table's `INSERT` becomes `NULL`. Type these one at a time.

```sql
-- 1
INSERT INTO products (id, sku, name, stock) VALUES (1, 'MUG-01', 'mug', 5);
-- 2
INSERT INTO products (id, name) VALUES (2, 'lamp');
-- 3
INSERT INTO products (id, sku, name) VALUES (3, NULL, 'pen');
-- 4
INSERT INTO products (id, sku, name, stock) VALUES (1, 'CUP-01', 'cup', 2);
-- 5
INSERT INTO products (id, sku, name) VALUES (4, 'MUG-01', 'big mug');
-- 6
INSERT INTO products (id, sku) VALUES (4, 'TEA-01');
-- 7
INSERT INTO products (id, name, stock) VALUES (4, 'tea', 'lots');
```

| # | Result | Causal reason |
| --- | --- | --- |
| 1 | `INSERT 0 1` | All rules pass. The last number is the rows added. |
| 2 | `INSERT 0 1` | `sku` and `stock` become `NULL`, which both allow. |
| 3 | `INSERT 0 1` | A second `NULL` in `sku` does not collide with the first. |
| 4 | `duplicate key ... "products_pkey"` | `id` 1 is taken. `pkey` means primary key. |
| 5 | `duplicate key ... "products_sku_key"` | `'MUG-01'` is taken. |
| 6 | `null value in column "name" ... violates not-null constraint` | The omitted `name` would be `NULL`. |
| 7 | `invalid input syntax for type integer: "lots"` | `'lots'` cannot be read as a whole number. |

Now look at the table. `SELECT * FROM products;` means "show every column of every row". The order of the printed rows is not guaranteed.

```plaintext
 id |  sku   | name | stock
----+--------+------+-------
  1 | MUG-01 | mug  |     5
  2 | NULL   | lamp |  NULL
  3 | NULL   | pen  |  NULL
```

#### Worked example, part 2: UPDATE and DELETE

**`UPDATE`** changes values in existing rows. **`DELETE`** removes rows. In the forms shown here, both act on **every row in the table**. Picking particular rows comes in the next unit, so practise only on your scratch database.

```sql
UPDATE products SET stock = stock + 10;
```

Think of your loop from ch00.it01:

```python
for row in products:
    row["stock"] = row["stock"] + 10
```

The reply is `UPDATE 3`. The mug's stock becomes `15`. The other two stay `NULL`, because unknown plus 10 is still unknown. (The Python loop would instead stop with an error on `None + 10`.)

```sql
UPDATE products SET id = 9;
```

This is **rejected**. Three rows cannot all have `id` 9. No row changes, not even the first one.

```sql
DELETE FROM products;
INSERT INTO products (id, name) VALUES (1, 'mug');
```

The replies are `DELETE 3` and then `INSERT 0 1`. `DELETE` removed the rows but kept the table and its rules. `id` 1 is free again because no current row holds it.

#### Faded example: library readers

The rules: every reader has a card number that never repeats. Email is optional but never shared. A name is required. The number of books on loan may be unknown.

> [!question] Fill the blanks, then predict
>
> 
>
```sql
CREATE TABLE readers (
    card_no integer ________,
    email   text    ________,
    name    text    ________,
    loans   integer
);
INSERT INTO readers (card_no, name, loans) VALUES (10, 'Ana', 0);
INSERT INTO readers (card_no, name) VALUES (11, 'Ben');
-- add 1 to everyone's loans
________ readers ____ loans = ________;
INSERT INTO readers (card_no, name) VALUES (10, 'Cai');
```
>
> What are Ana's and Ben's `loans` at the end? Is Cai added?

> [!check]- Answer & Why  
> The blanks are `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, and then:
>
> 
>
```sql
UPDATE readers SET loans = loans + 1;
```
>
> - Ana has `1`, because `0` is a known number.
> - Ben has `NULL`, because unknown plus 1 is unknown.
> - Cai is **rejected**: card number 10 belongs to Ana.
> - Ana and Ben both have a `NULL` email, which `UNIQUE` allows.

#### Misconception repair 1: "A column called `id` is automatically unique"

Test it:

```sql
CREATE TABLE visits (id integer, page text);
INSERT INTO visits VALUES (1, 'home');
INSERT INTO visits VALUES (1, 'home');
```

Both succeed, leaving two identical rows. (With no column list, values fill the columns in the order you defined them.)

**Repair:** a column's name is only a label. The check exists only if you write `PRIMARY KEY` or `UNIQUE`. In `readers`, the column `card_no` was protected because of its constraint.

#### Misconception repair 2: "`NULL = NULL` is true"

The habit is reasonable, since `None == None` is `True` in Python. In SQL, `NULL = NULL` gives `NULL`: neither true nor false.

This explains the `UNIQUE` behavior. By default, `UNIQUE` treats `NULL` values as distinct from one another, so they never count as repeats.

#### Boundary conditions

| You might assume | What actually happens |
| --- | --- |
| `UNIQUE` allows only one `NULL` | By default it allows many. `UNIQUE NULLS NOT DISTINCT` (Postgres 15+) allows only one. |
| Typed columns reject every mismatch | Postgres converts some values. `'7'` is stored as `7` in an `integer` column, and the unquoted number `2.7` is rounded to `3`. |
| `UNIQUE` catches look-alikes | With default settings, `'a@x.com'` and `'A@x.com'` are different values. |
| A primary key prevents recording one thing twice | It only prevents a repeated key. The same mug can be entered as `id` 1 and again as `id` 2. |

### Exit Check (Production & Transfer)

Close the sections above and work from a blank page.

> [!question] 1. Write it  
> A home system tracks devices:
>
> - A whole-number device number identifies each device.
> - A text serial code is required and never repeats.
> - A text nickname is optional and never repeats when given.
> - A whole-number battery level may be unknown.
>
> Write the table named `devices`. Then add two devices with no nickname, set every battery to 100, and remove every row.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE devices (
    device_no integer PRIMARY KEY,
    serial    text    NOT NULL UNIQUE,
    nickname  text    UNIQUE,
    battery   integer
);
INSERT INTO devices (device_no, serial) VALUES (1, 'SN-1');
INSERT INTO devices (device_no, serial) VALUES (2, 'SN-2');
UPDATE devices SET battery = 100;
DELETE FROM devices;
```
>
> `serial` needs **both** constraints. `UNIQUE` alone would allow many missing serials, and `NOT NULL` alone would allow repeated ones. `device_no` needs only `PRIMARY KEY`, which covers both rules.

> [!question] 2. Predict it  
> Your `devices` table is now empty. For each statement, say accepted or rejected, and why. Then give the final nicknames and battery levels.
>
> 
>
```sql
INSERT INTO devices (device_no, serial, nickname) VALUES (1, 'SN-A', 'porch'); -- a
INSERT INTO devices (device_no, serial, nickname) VALUES (2, 'SN-B', NULL);    -- b
INSERT INTO devices (device_no, serial, nickname) VALUES (3, 'SN-C', NULL);    -- c
INSERT INTO devices (device_no, serial, nickname) VALUES (4, 'SN-D', 'porch'); -- d
INSERT INTO devices (device_no, serial, nickname) VALUES (5, NULL, 'attic');   -- e
INSERT INTO devices (device_no, serial, nickname) VALUES (6, 'SN-F', 'Porch'); -- f
UPDATE devices SET battery = battery - 1;                                     -- g
UPDATE devices SET nickname = 'hall';                                         -- h
```

> [!check]- Answer & Why
>
| Statement | Outcome | Why |
| --- | --- | --- |
| a, b, c | accepted | Two `NULL` nicknames do not collide. |
| d | rejected | `'porch'` is already held. |
| e | rejected | `serial` cannot be `NULL`. |
| f | accepted | `'Porch'` differs from `'porch'` by case. |
| g | accepted, `UPDATE 4` | Each battery was `NULL` and stays `NULL`. |
| h | rejected | Four rows would share one nickname. |
>
> The final nicknames are `porch`, `NULL`, `NULL`, `Porch`. All four batteries are `NULL`. An `UPDATE` reply counts the rows it updated, even if their values look the same afterward.

> [!question] 3. Explain and transfer  
> (i) Explain why a `UNIQUE` column accepts two `NULL` values but rejects two `'porch'` values.
>
> (ii) A teammate's table has `code text UNIQUE`. The new rule says that **at most one** row may lack a code, and rows may lack it. What one change to the column definition meets the rule, and why would `NOT NULL` be wrong?

> [!check]- Answer & Why  
> (i) The two `'porch'` values are known to be equal, so they are a repeat. Two `NULL` values are unknowns, and by default Postgres treats them as distinct.
>
> (ii) Write `code text UNIQUE NULLS NOT DISTINCT`. It makes `NULL` count as a repeat for this constraint, so a second missing code is rejected. `NOT NULL` would reject even the first one. This does **not** change the comparison `NULL = NULL`, which still gives `NULL`.

### Retention Anchors

**Core primitives**

- A table has rows and typed columns.
- `PRIMARY KEY` means no repeats and no `NULL`. A table has at most one.
- `UNIQUE` means no repeated known values.
- `NOT NULL` means a value must be present.
- `INSERT` adds rows, `UPDATE` changes them, and `DELETE` removes them.

**Causal edges**

- Rule declared → Postgres checks it on each new or changed row.
- Rule broken → the whole statement is rejected and the table stays as it was.
- Unknown input to `=` or `+` → unknown result.
- `NULL` values distinct by default → `UNIQUE` allows several.

**Boundaries**

- A name such as `id` enforces nothing.
- `UNIQUE NULLS NOT DISTINCT` allows only one `NULL`.
- `UPDATE` and `DELETE` as written here touch every row.
- Constraints check the declared rules, not whether the data is true.

**One blank-page drill for tomorrow:** rewrite the `products` table from the shop's four facts, then write one statement that each of its three constraints rejects.
