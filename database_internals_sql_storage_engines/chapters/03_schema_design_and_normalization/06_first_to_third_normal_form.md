## First to Third Normal Form

### Advance Organizer

**Goal.** Given a table and its business rules, name the highest normal form it meets, then split it until it reaches third normal form (3NF). For every split, you name the dependency that forced it.

**Prerequisite refresher (ch03.it05).** A functional dependency `X → Y` means that rows agreeing on `X` must also agree on `Y`, and a candidate key is a smallest set of columns that determines every column in the table.

**Words used in this unit**

| Term | Plain meaning |
| --- | --- |
| Normal form | A named level of table design, with a pass or fail test |
| Decomposition | Splitting one table into several that share linking columns |
| Composite key | A key made of two or more columns |
| Non-key attribute | A column that is in **no** candidate key |
| Superkey | A set of columns that contains a candidate key, so it determines the whole row |

**The three new ideas.** The levels stack: each one requires the one before it.

| Level | The table passes when | What breaks it |
| --- | --- | --- |
| 1NF | Every cell holds one **atomic** value (one the application never has to take apart) | A list packed into a cell |
| 2NF | It is in 1NF and no non-key attribute depends on only part of a candidate key | **Partial dependency** |
| 3NF | It is in 2NF and no non-key attribute depends on a key indirectly, through columns that are not a superkey | **Transitive dependency** |

**When to use this.** Use it when you design a new schema, or when an existing table repeats facts and shows the update, insertion or deletion anomalies from ch03.it04.

> [!question] Entry Prediction  
> A bookshop keeps this table, `order_sheet`:
>
| order_id | order_date | cust_id | cust_name | items |
| --- | --- | --- | --- | --- |
| 501 | 2026-03-02 | C7 | Aiko | B1 Dune x2; B4 Emma x1 |
| 502 | 2026-03-02 | C9 | Ravi | B12 Ulysses x1 |
| 503 | 2026-03-05 | C7 | Aiko | B4 Emma x3 |
>
> To find orders containing book `B1`, someone runs:
>
> `SELECT order_id FROM order_sheet WHERE items LIKE '%B1%';`
>
> (`%` matches any run of characters.) Which orders come back, and is that right?

> [!check]- Answer & Why  
> It returns **501 and 502**. Order 502 is wrong, because the text `B12` contains `B1`.
>
> The database sees one string, not a list of books. A cleverer pattern might patch this query, but you still could not reliably sum quantities or declare a foreign key from each listed book to a books table. The cause is the table's shape, not the query.

### Conceptual Why + Worked Example

#### Why the steps work

A redundant fact is one stored more than once. It happens when a table holds facts about something other than what its key identifies. A customer's name is a fact about the **customer**, so storing it on every order line copies it.

Each split moves a fact into a table whose key is exactly the thing that fact describes.

**The procedure**

1. Write the dependencies from the business rules.
2. **1NF:** give each listed value its own row.
3. Find **all** candidate keys using attribute closure.
4. **2NF:** take the closure of each part of each composite key. Any non-key attribute found there is partially dependent.
5. **3NF:** in each table, test every dependency `X → A`, where `A` is not already in `X`. It passes if `X` is a superkey **or** `A` belongs to a candidate key.
6. Join the pieces back and compare with the original.

#### The business rules

- Each order has one date and one customer.
- Each customer ID has one name.
- Each book ID has one title.
- A book appears at most once on an order, with one quantity.

#### Step 1: reach 1NF

Give each book on an order its own row. Call the result `order_line_flat`.

| order_id | book_id | order_date | cust_id | cust_name | title | qty |
| --- | --- | --- | --- | --- | --- | --- |
| 501 | B1 | 2026-03-02 | C7 | Aiko | Dune | 2 |
| 501 | B4 | 2026-03-02 | C7 | Aiko | Emma | 1 |
| 502 | B12 | 2026-03-02 | C9 | Ravi | Ulysses | 1 |
| 503 | B4 | 2026-03-05 | C7 | Aiko | Emma | 3 |

*Why:* the application searches by book and adds up quantities, so each book and quantity must be its own value. `order_id` alone no longer identifies a row, so the key grows.

#### Step 2: dependencies and key

- `order_id → order_date, cust_id`
- `cust_id → cust_name`
- `book_id → title`
- `(order_id, book_id) → qty`

The closure of `{order_id, book_id}` is every column. Neither column appears on the right of any arrow, so every key must contain both. That makes `(order_id, book_id)` the only candidate key.

```mermaid
flowchart LR
  subgraph K["Candidate key"]
    O["order_id"]
    B["book_id"]
  end
  K -->|"needs both: fine"| Q["qty"]
  O -->|"partial"| D["order_date"]
  O -->|"partial"| C["cust_id"]
  B -->|"partial"| T["title"]
  C -->|"second hop: transitive"| N["cust_name"]
```

#### Step 3: test 2NF

Take each **part** of the key on its own.

| Part of key | Its closure | Non-key attributes caught |
| --- | --- | --- |
| `order_id` | order_id, order_date, cust_id, cust_name | order_date, cust_id, cust_name |
| `book_id` | book_id, title | title |

`order_line_flat` fails 2NF, so its highest form is **1NF**. The damage is visible:

- Renaming book B4 means editing two rows (update anomaly).
- A new, unordered book cannot be recorded, because `order_id` is part of the primary key and cannot be NULL (insertion anomaly).
- Deleting order 502 erases the only record of Ravi and of *Ulysses* (deletion anomaly).

#### Step 4: split for 2NF

Each part of the key becomes the key of its own table, and takes everything its closure caught.

- `orders(order_id, order_date, cust_id, cust_name)`, because `order_id` determines the other three.
- `books(book_id, title)`, because `book_id → title`.
- `order_lines(order_id, book_id, qty)`, because `qty` needs the whole key.

*Why keep `order_id` and `book_id` in `order_lines`?* They are the links that let you join the facts back together.

#### Step 5: test and split for 3NF

`books` and `order_lines` pass. `orders` still stores Aiko's name twice (orders 501 and 503).

The chain is `order_id → cust_id → cust_name`. Here `cust_id` is not a superkey of `orders`, and `cust_name` is a non-key attribute. That is a **transitive dependency**, so `orders` is only in 2NF.

Split on the middle link:

- `customers(cust_id, cust_name)`
- `orders(order_id, order_date, cust_id)`, where `cust_id` is now a foreign key

The final schema has four tables, all in 3NF:

```mermaid
erDiagram
  CUSTOMERS ||--o{ ORDERS : places
  ORDERS ||--o{ ORDER_LINES : contains
  BOOKS ||--o{ ORDER_LINES : "appears on"
```

#### Step 6: run the check yourself

Save this as `normalize.sql` and run it with `psql -f normalize.sql` against your disposable database. `DISTINCT` keeps one copy of identical result rows.

```sql
BEGIN;
CREATE TABLE order_line_flat (
  order_id int, book_id text, order_date date,
  cust_id text, cust_name text, title text, qty int,
  PRIMARY KEY (order_id, book_id));
INSERT INTO order_line_flat VALUES
  (501,'B1', '2026-03-02','C7','Aiko','Dune',2),
  (501,'B4', '2026-03-02','C7','Aiko','Emma',1),
  (502,'B12','2026-03-02','C9','Ravi','Ulysses',1),
  (503,'B4', '2026-03-05','C7','Aiko','Emma',3);

CREATE TABLE customers (cust_id text PRIMARY KEY, cust_name text NOT NULL);
CREATE TABLE books (book_id text PRIMARY KEY, title text NOT NULL);
CREATE TABLE orders (order_id int PRIMARY KEY, order_date date NOT NULL,
  cust_id text NOT NULL REFERENCES customers);
CREATE TABLE order_lines (order_id int REFERENCES orders,
  book_id text REFERENCES books, qty int NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, book_id));

INSERT INTO customers SELECT DISTINCT cust_id, cust_name FROM order_line_flat;
INSERT INTO books SELECT DISTINCT book_id, title FROM order_line_flat;
INSERT INTO orders SELECT DISTINCT order_id, order_date, cust_id FROM order_line_flat;
INSERT INTO order_lines SELECT order_id, book_id, qty FROM order_line_flat;

WITH rebuilt AS (
  SELECT ol.order_id, ol.book_id, o.order_date, c.cust_id,
         c.cust_name, b.title, ol.qty
  FROM order_lines ol
  JOIN orders o    ON o.order_id = ol.order_id
  JOIN customers c ON c.cust_id  = o.cust_id
  JOIN books b     ON b.book_id  = ol.book_id
)
(SELECT * FROM order_line_flat EXCEPT SELECT * FROM rebuilt)
UNION ALL
(SELECT * FROM rebuilt EXCEPT SELECT * FROM order_line_flat);
ROLLBACK;
```

The final query should return **zero rows**: nothing was lost and nothing was invented. If the data contradicted a rule, such as two titles for `B4`, the primary key on `books` would reject the second one.

### Faded Example

A music school stores `lesson(student_id, instrument, student_name, teacher_id, teacher_name, weekly_minutes)`.

Rules:

- A student has one name, and a teacher ID has one name.
- For each instrument a student takes, there is one teacher and one weekly duration.
- A teacher may teach several instruments.

**Given to you:** every cell holds one value the application uses whole, so the table is in 1NF. The only candidate key is `(student_id, instrument)`.

> [!question] Fill in the missing steps
>
> 1. Partial dependency: `______ → ______`
> 2. Tables after the 2NF split: `______`
> 3. Remaining transitive chain: `______ → ______ → ______`
> 4. Final 3NF tables, with keys: `______`
> 5. Highest normal form of the **original** table: `______`

> [!check]- Answer & Why
>
> 1. `student_id → student_name`. The determinant is only part of the key.
> 2. `students(student_id, student_name)` and `lessons(student_id, instrument, teacher_id, teacher_name, weekly_minutes)`.
> 3. `(student_id, instrument) → teacher_id → teacher_name`. This is not partial, because `teacher_id` is not part of the key.
> 4. The keys are:
>    - `students`: key `student_id`
>    - `teachers(teacher_id, teacher_name)`: key `teacher_id`
>    - `lessons(student_id, instrument, teacher_id, weekly_minutes)`: key `(student_id, instrument)`, with foreign keys to `students` and `teachers`
> 5. **1NF.** It fails 2NF. The transitive problem also exists, but the levels stack, so the first failed test sets the answer.

### Boundary Conditions & Failure Modes

#### "Atomic" depends on the queries

| Stored value | How the application uses it | Atomic here? |
| --- | --- | --- |
| `"12 Oak St, Leeds LS1 4AB"` | Prints it on a label | Yes |
| The same string | Filters customers by city | No, store the city separately |
| A date | Compares and sorts whole dates | Yes, although it has a day, month and year inside |

Columns such as `item1, item2, item3` are usually taught as a 1NF failure too. Strictly, each cell holds one value, but it is the same list spread sideways and causes similar trouble.

#### Dependencies come from rules, not from today's rows

Data can **disprove** a dependency but never prove one. This query finds books that break `book_id → title`:

```sql
SELECT book_id FROM order_line_flat
GROUP BY book_id HAVING COUNT(DISTINCT title) > 1;
```

An empty result only means no violation exists yet.

Similar-looking columns can also have different determinants. A current `list_price` depends on `book_id`. The `price_paid` on an old order depends on `(order_id, book_id)`. Moving `price_paid` into `books` would destroy history.

#### Misconception: "An auto-increment ID puts the table in 3NF"

Add `line_id` as the primary key of `order_line_flat`, and keep `(order_id, book_id)` unique.

Now there are **two** candidate keys. `order_id → order_date` is still a partial dependency on the second one, so the table is still only in 1NF. No repeated fact has moved. A surrogate key adds a way to identify rows and removes no dependency.

#### Misconception: "2NF can fail when every candidate key is one column"

It cannot, in ordinary designs. A single column has no smaller non-empty part for anything to depend on. So a 1NF table whose candidate keys are **all** single columns is already in 2NF, though it may still fail 3NF.

Check **all** candidate keys, not just the primary key, as the `line_id` case shows. (One technical edge case: a rule forcing a column to hold the same value in every row counts as depending on the empty part of a key.)

#### Key columns are exempt from the 3NF test

If the right side `A` belongs to some candidate key, `X → A` does not break 3NF. The 2NF and 3NF rules here protect **non-key** attributes.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the keys.

> [!question] Problem: gym bookings  
> `booking(booking_id, member_id, member_email, class_code, class_title, room, room_capacity, booked_on)`
>
> Rules:
>
> - `booking_id` identifies a booking.
> - A member books a given class at most once.
> - Each member has one email, but family members may share an address.
> - Each class code has one title and one room.
> - Each room has one capacity.
>
> Find the candidate keys and the highest normal form. Decompose to 3NF and name the dependency behind each split.

> [!check]- Answer & Why  
> **Candidate keys:** `booking_id` and `(member_id, class_code)`.
>
> **Highest form: 1NF**, assuming each value is used whole. A single-column primary key does not save it, because the second candidate key is composite.
>
| Split off | Dependency | Type in the original |
| --- | --- | --- |
| `members(member_id, member_email)` | `member_id → member_email` | Partial |
| `classes(class_code, class_title, room)` | `class_code → class_title, room` | Partial (`room_capacity` travels with it at first) |
| `rooms(room, room_capacity)` | `room → room_capacity` | Transitive, via `class_code → room` |
>
> What remains is `bookings(booking_id, member_id, class_code, booked_on)`, with primary key `booking_id` and `UNIQUE (member_id, class_code)`. Keeping that constraint preserves the booking rule. `classes.room` references `rooms`, and `bookings` references `members` and `classes`.

> [!question] Transfer: the requirement changes  
> `sensor(serial_no, mac_address, model, manufacturer, location)`
>
> - `serial_no` and `mac_address` are each unique per sensor.
> - Each model has one manufacturer.
> - `location` is text such as `"North-3-12"`, meaning building, floor and room. Room numbers repeat across floors and buildings.
>
> At first the application only displays `location`. Later, staff need to list every sensor on floor 3 of a building. What is the highest normal form before and after this change? What is the 3NF design afterwards?

> [!check]- Answer & Why  
> **Before: 2NF.** `location` is atomic because it is used whole. Both candidate keys are single columns, so there is no partial dependency. `model → manufacturer` is transitive, so 3NF fails.
>
> **After: not even 1NF.** The application must now take `location` apart. No stored byte changed, but the meaning of "atomic" for this application did.
>
> **3NF design:**
>
> - `models(model, manufacturer)`, split because of `model → manufacturer`
> - `sensors(serial_no, mac_address, model, building, floor, room)`, with primary key `serial_no`, `mac_address` declared `UNIQUE NOT NULL`, and `model` referencing `models`
>
> No rule says that any one of building, floor or room determines another, so they stay in `sensors`.

### Retention Anchors

**Decision triggers**

| You notice | Ask |
| --- | --- |
| Commas, semicolons or numbered columns | Does the application need the individual values? (1NF) |
| A composite candidate key | Does any non-key column need only part of it? (2NF) |
| A non-key column determining another | Is the determinant a superkey? (3NF) |
| A new `id` column | Which dependencies actually changed? (None) |

**Invariant.** In the usual memory phrase, a non-key column depends on the key, the whole key, and nothing but the key. "The key" means **every** candidate key.

**Error traps**

- Reading dependencies off sample rows instead of business rules.
- Checking only the primary key.
- Calling a table 2NF or 3NF before it passes 1NF.
- Splitting columns apart without keeping a linking column.

**Three-line recall.** 1NF removes packed values. 2NF removes partial dependencies. 3NF removes transitive dependencies.
