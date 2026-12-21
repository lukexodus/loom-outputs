## From Diagram to Tables

### Advance Organizer

**Goal.** Turn an ER sketch (a drawing of things and how they connect) into tables and keys, and be able to say why each column sits where it does.

**Refresher (ch03.it01).** An *entity* is a kind of thing you store, a *relationship* links entities, and *cardinality* says how many partners one item can have (1:1, 1:N or M:N).

**When to use this procedure.** Use it when you know the entities and relationships but do not yet have tables.

**The route:**

1. Make one table per entity.
2. Choose a key for each table.
3. Place each relationship, using a column or a new table.
4. Test the design with a few real rows.

> [!question] Entry Prediction  
> One publisher publishes many books, and each book has one publisher. Someone designs:
>
> `publisher(publisher_id, name, book_id)`
>
> `publisher_id` is meant to be the primary key. North Press (id 1) publishes books 10 and 11. Write the rows. What goes wrong?

> [!check]- Answer & Why  
> The first row `(1, 'North Press', 10)` works. Book 11 has nowhere to go.
>
> - If you add a second row `(1, 'North Press', 11)`, the value `publisher_id = 1` now appears twice. It no longer identifies one row, so it is not a key. You also had to type the name again.
> - If you put `'10,11'` into one cell, you have a piece of text that only looks like two references.
>
> The column is on the wrong side. A publisher has *many* books, but one cell is being asked to name *one*.

---

### Conceptual Why + Worked Example

#### The one idea behind placement

A **foreign key** is a column whose value matches a key in another table. **Foreign key placement** means choosing which table gets that column.

One row has one cell per column. So ask which side has **at most one partner**. That side can hold the reference.

#### The sketch

A bookshop catalogue records these facts:

- A publisher publishes many books. Each book has exactly one publisher.
- A book can have many authors, and an author can write many books. The order of names on each cover matters.
- A book may have at most one display copy, kept on a shelf. Each display copy is of exactly one book.

```mermaid
flowchart LR
    P[PUBLISHER] ---|"1 to N: publishes"| B[BOOK]
    B ---|"M to N: written by, with cover order"| A[AUTHOR]
    B ---|"1 to 0 or 1: has"| D[DISPLAY COPY]
```

#### Step 1: One table per entity

This gives `publisher`, `book`, `author` and `display_copy`. Each property of a thing becomes a column.

*Why:* each row then stands for one thing of one kind.

#### Step 2: Choose a key for each table

There are two sorts of key:

- A **natural key** is an identifier that already exists in the world, such as a book's ISBN (the number printed by its barcode) or a currency code like `USD`.
- A **surrogate key** is an identifier you invent for the database, such as `book_id = 10`. It has no meaning outside the database.

We use surrogate keys here and keep the ISBN as an ordinary column.

*Why:* two authors can share a name, a name can change, and an ISBN can be mistyped and later corrected. If other tables refer to `book_id`, correcting an ISBN changes one cell and breaks no links.

#### Step 3: Place the 1:N relationship

Ask the question in both directions:

| Question | Answer | Can this side hold the reference? |
| --- | --- | --- |
| How many publishers can one book have? | exactly one | yes |
| How many books can one publisher have? | many | no |

So `book` gets `publisher_id`. In a 1:N relationship, **the foreign key goes on the "many" side**, because each of those many rows points to just one partner.

If a book were allowed to have no publisher, that cell would be `NULL`. An inner join to `publisher` would then drop the book.

#### Step 4: Place the M:N relationship

Neither side has at most one partner. A `book.author_id` column allows only one author, and an `author.book_id` column allows only one book.

The answer is a **junction table**: a third table in which **one row means one pairing**.

`book_author(book_id, author_id, author_order)`

- `book_id` and `author_id` are foreign keys.
- Together they form the primary key (a *composite key*, meaning a key of more than one column). This assumes an author is listed once per book.
- `author_order` belongs here because it describes the pairing. The same person can be second on one book and first on another.

One M:N relationship has become two 1:N relationships.

#### Step 5: Place the 1:1 relationship

Each side has at most one partner, so either side *could* hold the column. Prefer the side that *always* has a partner.

Every display copy has a book, but most books have no display copy. So use `display_copy.book_id`. The other choice, `book.display_copy_id`, would be `NULL` in most rows.

#### The finished design

| Table | Primary key | Other columns | Foreign keys | One row means |
| --- | --- | --- | --- | --- |
| `publisher` | `publisher_id` | `name` | none | one publisher |
| `book` | `book_id` | `isbn`, `title` | `publisher_id` | one catalogued book |
| `author` | `author_id` | `name` | none | one author |
| `book_author` | (`book_id`, `author_id`) | `author_order` | both key columns | one author on one book |
| `display_copy` | `display_copy_id` | `shelf` | `book_id` | one display copy |

In this diagram, each arrow points **from the table holding the foreign key** to the table it refers to.

```mermaid
flowchart LR
    B[book] -->|publisher_id| P[publisher]
    BA[book_author] -->|book_id| B
    BA -->|author_id| A[author]
    D[display_copy] -->|book_id| B
```

#### Step 6: Test with real rows

`CREATE TABLE` makes an empty table from a list of column names and types (`int` is a whole number, `text` is a string). Save this as `schema.sql`. Run it against your disposable database with `psql -d scratch -f schema.sql`, replacing `scratch` with your database's name. The ISBN values are made-up placeholders.

```sql
BEGIN;
CREATE TABLE publisher    (publisher_id int, name text);
CREATE TABLE book         (book_id int, isbn text, title text, publisher_id int);
CREATE TABLE author       (author_id int, name text);
CREATE TABLE book_author  (book_id int, author_id int, author_order int);
CREATE TABLE display_copy (display_copy_id int, shelf text, book_id int);

INSERT INTO publisher VALUES (1, 'North Press'), (2, 'Reef Books');
INSERT INTO book VALUES
  (10, 'ISBN-A', 'Tide Tables', 1),
  (11, 'ISBN-B', 'Salt Roads', 1),
  (12, 'ISBN-C', 'Night Ferry', 2);
INSERT INTO author VALUES (1, 'Ana Reyes'), (2, 'Ben Okafor'), (12, 'Ana Reyes');
INSERT INTO book_author VALUES (10, 1, 1), (10, 2, 2), (11, 2, 1), (12, 12, 1);
INSERT INTO display_copy VALUES (100, 'window', 11);

SELECT b.title, a.author_id, a.name, ba.author_order
FROM book AS b
JOIN book_author AS ba ON ba.book_id = b.book_id
JOIN author AS a ON a.author_id = ba.author_id
ORDER BY b.book_id, ba.author_order;
ROLLBACK;
```

| title | author_id | name | author_order |
| --- | --- | --- | --- |
| Tide Tables | 1 | Ana Reyes | 1 |
| Tide Tables | 2 | Ben Okafor | 2 |
| Salt Roads | 2 | Ben Okafor | 1 |
| Night Ferry | 12 | Ana Reyes | 1 |

**Connect to ch01.it04 (product, then filter).** The first join conceptually forms $3 \times 4 = 12$ pairs of rows, and `ON` keeps 4. The second forms $4 \times 3 = 12$ pairs, and again keeps 4. The result has one row per author per book, so Tide Tables appearing twice is correct.

Notice the two people called Ana Reyes. Their ids keep them apart.

#### Why not store a list of authors in one column?

It is tempting to skip the junction table and write `'1,2'` in a column of `book`. Test that idea. `LIKE '%1%'` means "the text contains the character 1 anywhere".

```sql
BEGIN;
CREATE TABLE book_list (book_id int, author_ids text);
INSERT INTO book_list VALUES (10, '1,2'), (11, '2'), (12, '12');
SELECT book_id FROM book_list WHERE author_ids LIKE '%1%' ORDER BY book_id;
ROLLBACK;
```

> [!question] Predict before running  
> You want the books by author 1. Which `book_id` values come back?

> [!check]- Answer & Why  
> Books **10 and 12**. Book 12 is wrong: its author is number 12, and the text `'12'` contains the character `1`.
>
> The database sees one string, not a set of references. A more careful pattern could fix this one search, but you still could not join on a plain equality, count authors by counting rows, or store a separate `author_order` or other detail for each pairing without more text parsing. A junction row gives each pairing its own row, so ordinary joins and grouping work.

---

### Faded Example

A gym gives you this sketch:

- A trainer leads many classes. Each class has exactly one trainer.
- A member can enrol in many classes, and a class has many members. Record the date of enrolment. A member enrols in a given class at most once.
- A member rents at most one locker, and a locker is rented by at most one member. There are 500 members and 40 lockers. Lockers exist even when nobody rents them.
- Each member gives an email address.

Some steps are done for you. Fill in the rest.

| Table | Columns so far | Your task |
| --- | --- | --- |
| `trainer` | `trainer_id`, `name` | complete |
| `class` | `class_id`, `title`, `weekday` | add any reference |
| `member` | `member_id`, `name`, `email` | add any reference |
| `locker` | `locker_id`, `locker_number` | add any reference |
| ? | ? | name any extra table, its columns and key |

> [!question] Fill the gaps
>
> 1. Which column carries the trainer–class link, and where?
> 2. What table carries enrolment? What is its key?
> 3. Which table carries the locker link? Count the `NULL`s each choice would produce if all 40 lockers are rented.
> 4. Why might `email` be a poor primary key?

> [!check]- Answer & Why
>
> 1. **`class.trainer_id`.** A class has one trainer, while a trainer has many classes. The reference goes on the "many" side.
> 2. **`enrolment(member_id, class_id, enrolled_on)`** with primary key (`member_id`, `class_id`). The relationship is M:N, so one row records one pairing. The date describes the pairing, not the member or the class alone.
> 3. **`locker.member_id`.** With all lockers rented, this column has 0 `NULL`s. The other choice, `member.locker_id`, has $500 - 40 = 460$ `NULL`s. Even with no lockers rented, `locker.member_id` has at most 40.
> 4. A member can change email address, and a family might share one. A changed primary key forces every reference to change too. Use `member_id` and keep `email` as a column.

---

### Boundary Conditions & Failure Modes

#### A surrogate id does not detect real-world duplicates

Suppose someone catalogues Tide Tables a second time under a new id. Add these lines to `schema.sql` just above `ROLLBACK;`:

```sql
INSERT INTO book VALUES (13, 'ISBN-A', 'Tide Tables', 1);

SELECT isbn, COUNT(*) AS rows_found
FROM book
WHERE isbn IS NOT NULL
GROUP BY isbn
HAVING COUNT(*) > 1;
```

> [!question] Predict  
> `book_id` values 10 and 13 are different. Is anything wrong?

> [!check]- Answer & Why  
> Yes. The query returns `ISBN-A | 2`. The two ids identify two **rows** perfectly well, but both rows describe the same real book. Sales or authors could now be split between id 10 and id 13.
>
> A surrogate key answers "which row is this?" It does not answer "have we already recorded this thing?" For that you need a real-world identifier and a rule that the database enforces.

#### Choosing between the two kinds of key

| Question | Surrogate | Natural |
| --- | --- | --- |
| Stays the same when real details change? | yes | not necessarily |
| Always available? | yes, you create it | some items may lack one |
| Helps recognise the same real item? | no | yes, if the value is reliable and entered consistently |
| Reasonable choice when | real identifiers change or are missing | the value is stable, always present and distinct, such as a currency code |

#### Other places the method stops

- **Repeating pairs.** If a member can borrow the same book in March and again in June, (`member_id`, `book_id`) is not a key. Each loan is an event, so give `loan` its own key, such as `loan_id`, and record the date.
- **Nothing is enforced yet.** The tables above would accept `publisher_id = 99`, two identical pairings, or two display copies of one book. Your design *states* the rules, but these bare tables do not check them. The next unit, on constraints, addresses this.
- **"At least one" is harder.** A junction table permits a book with zero authors. Column placement alone cannot require one.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Unassisted problem: recipe app
>
> - A cook writes many recipes. Each recipe has one cook.
> - A recipe uses many ingredients, and an ingredient appears in many recipes. Each use has a quantity and a unit. An ingredient is listed once per recipe.
> - A recipe may have at most one nutrition label. Each label belongs to exactly one recipe.
>
> (a) List the tables, primary keys and foreign keys.  
> (b) Write rows saying that recipe 5 uses 200 g of flour and 2 eggs.  
> (c) Write a query returning the ingredient names, quantities and units for recipe 5.

> [!check]- Answer & Why  
> **(a)**
>
| Table | Primary key | Other columns | Foreign keys |
| --- | --- | --- | --- |
| `cook` | `cook_id` | `name` | none |
| `recipe` | `recipe_id` | `title` | `cook_id` |
| `ingredient` | `ingredient_id` | `name` | none |
| `recipe_ingredient` | (`recipe_id`, `ingredient_id`) | `quantity`, `unit` | both key columns |
| `nutrition_label` | `label_id` | `kcal` | `recipe_id` |
>
> `cook_id` sits on the "many" side. The M:N link needs a junction table. The label carries `recipe_id` because every label has a recipe, but not every recipe has a label.
>
> **(b)** If flour is ingredient 1 and egg is ingredient 2, then `ingredient` holds `(1, 'flour')` and `(2, 'egg')`. `recipe_ingredient`, in the order (`recipe_id`, `ingredient_id`, `quantity`, `unit`), holds `(5, 1, 200, 'g')` and `(5, 2, 2, 'piece')`.
>
> **(c)**
>
> 
>
```sql
SELECT i.name, ri.quantity, ri.unit
FROM recipe_ingredient AS ri
JOIN ingredient AS i ON i.ingredient_id = ri.ingredient_id
WHERE ri.recipe_id = 5;
```
>
> Each result row means one ingredient used in recipe 5.

> [!question] Transfer: clinic records  
> A colleague proposes:
>
> - `patient`, with the national ID number as primary key
> - `doctor`, with `doctor_id` as primary key
> - `visit(national_id, doctor_id, visited_on)`, with primary key (`national_id`, `doctor_id`)
>
> Some patients, such as newborns and tourists, have no national ID. Patients often see the same doctor again.
>
> Find both design failures and repair them. Then say what your repair still does **not** prevent.

> [!check]- Answer & Why  
> **Failure 1:** the natural key is not always available. A patient without a national ID cannot be identified or referred to. Use `patient_id` as a surrogate key and keep `national_id` as a column that may be `NULL`.
>
> **Failure 2:** the pair repeats. A second visit to the same doctor has the same key as the first. Treat a visit as its own thing: `visit(visit_id, patient_id, doctor_id, visited_on)`. Adding the date to the key would still fail if two visits could happen on one day.
>
> **Still not prevented:** one person can be registered twice, as `patient_id` 7 and 31, splitting their history. A shared national ID would reveal this, provided it was entered correctly. Without an ID, matching names and birth dates can only *suggest* a duplicate, so a person has to check.

---

### Retention Anchors

**Decision triggers**

| What you see | What you do |
| --- | --- |
| 1:N | foreign key on the "many" side |
| M:N | junction table, one row per pairing |
| 1:1 | foreign key on the side that always has a partner; if neither or both do, compare which choice is simpler and leaves fewer `NULL`s |
| A detail describing a pairing | column in the junction table |
| The same pair can happen again | give the event its own key |

**Invariants**

- A reference goes in a row that has **at most one** partner for that relationship.
- Say what one row means before choosing the key.
- A surrogate id identifies a row. It does not prove the real thing is recorded only once.

**Error traps**

- Putting the foreign key on the "one" side.
- Storing a comma-separated list of ids.
- Assuming a name, email or ID number is always present, fixed and distinct.
- Believing that drawing a rule in a design makes the database enforce it.
