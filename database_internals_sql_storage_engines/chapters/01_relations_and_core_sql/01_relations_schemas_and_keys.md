## Relations, Schemas and Keys

### Advance Organizer

This course goes from **tables and SQL** (you are here) to storage on disk, then transactions, then query tuning. Before you can query data, you need to know what each table *promises* about its contents.

This unit answers three questions about any table:

1. Which columns pin down exactly one row?
2. Which values must already exist somewhere else?
3. Which new rows will the database refuse?

**Refreshers.**

- *Workbench:* the server holds the data, and `psql` is the client that sends it statements ending in `;`, using a throwaway database you can safely wipe.
- *Sets, bags and tuples:* a set has no duplicates, a bag may have them, neither has an inherent order, and a tuple is a group of values each labelled by an attribute name.

> [!question] Entry Prediction  
> A school states these rules:
>
> - Every student gets a `student_id` that is never given to anyone else.
> - No two students may share an `email`.
> - Two students **may** have the same `full_name`.
>
> Today the table looks like this:
>
| student_id | email | full_name |
| --- | --- | --- |
| 1 | [ana@uni.example](mailto:ana@uni.example) | Ana Cruz |
| 2 | [ben@uni.example](mailto:ben@uni.example) | Ben Reyes |
| 3 | [carla@uni.example](mailto:carla@uni.example) | Carla Santos |
>
> Which single columns can be relied on to pick out one student, both today and next year? Write your answer before opening the check.

> [!check]- Answer & Why  
> `student_id` and `email`. All three columns have no repeats **today**, but only those two are protected by a rule. A second Ana Cruz may enrol tomorrow, and then `full_name` would point at two people.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

The school records students, courses and sign-ups. Its rules are:

- **R1.** Each student has their own `student_id`.
- **R2.** No two students share an email.
- **R3.** Each course has its own code.
- **R4.** A student signs up for a given course **at most once per term**, but may retake it in a later term.
- **R5.** A sign-up must name a real student and a real course.

One row of each table:

| Table | Example row |
| --- | --- |
| `student` | (1, [ana@uni.example](mailto:ana@uni.example), Ana Cruz) |
| `course` | (DB101, Databases) |
| `enrollment` | (learner 1, DB101, term 2026-1, enrolled on 2026-01-12) |

#### Step 2: Name the parts

| Formal word | Everyday SQL word | Meaning |
| --- | --- | --- |
| **relation** | table | a set of tuples that all have the same attributes |
| tuple | row | one recorded fact |
| attribute | column | a named slot, with a type |
| **schema** (of a relation) | table definition | its name, columns, types and declared rules |

The schema is the *shape and rules*, and it changes rarely. The rows are the *current contents*, and they change all the time. A short way to write a schema is `student(student_id, email, full_name)`.

PostgreSQL also uses the word "schema" for a named folder of tables (the default one is called `public`). That is a different meaning from the one used here.

#### Step 3: Worked Example 1, finding a key

**Goal:** which columns identify a row of `enrollment(learner, course_code, term, enrolled_on)`?

**Method, the two-row test:** pick a set of columns. Try to invent two *different* rows that obey all the rules yet agree on those columns. If you can, the set does not identify rows.

| Columns tried | Two legal rows that agree on them | Identifies? |
| --- | --- | --- |
| `learner` | one student takes two courses | No |
| `course_code` | two students take one course | No |
| `learner, course_code` | a retake in another term (R4 allows it) | No |
| `learner, term` | two courses in one term | No |
| `course_code, term` | two classmates | No |
| `learner, course_code, term` | impossible, because R4 forbids it | **Yes** |

Why not use `enrolled_on`? No rule restricts it. A student could sign up on one day for the same course in two different terms, so `learner, course_code, enrolled_on` fails the test. Other sets that lack one of the three key columns fail in a similar way.

**Last step, look for spare columns.** Remove any one of `learner`, `course_code` or `term` and you get a pair that already failed. Nothing is spare.

So `{learner, course_code, term}` is a **candidate key**: a set of columns that identifies rows and has no spare column. A key using more than one column is called a **composite** key.

#### Step 4: Representational picture

Arrows mean "a value here must already exist there."

```mermaid
flowchart LR
    E["enrollment<br/>primary key: learner + course_code + term"]
    S["student<br/>primary key: student_id<br/>also unique: email"]
    C["course<br/>primary key: code"]
    E -- "learner must exist in student_id" --> S
    E -- "course_code must exist in code" --> C
```

Each arrow is a **foreign key**: columns in one table whose values must match a key of a row in the referenced table.

#### Step 5: Declare it in SQL

A **constraint** is a rule written into the schema, which the server checks when data changes. Here `int` is a whole number, `text` is a string of characters and `date` is a calendar date. `NOT NULL` means every row must supply a value for that column (`PRIMARY KEY` columns get this automatically).

```sql
CREATE TABLE student (
  student_id int  PRIMARY KEY,
  email      text NOT NULL UNIQUE,
  full_name  text NOT NULL
);

CREATE TABLE course (
  code  text PRIMARY KEY,
  title text NOT NULL
);

CREATE TABLE enrollment (
  learner     int  NOT NULL REFERENCES student (student_id),
  course_code text NOT NULL REFERENCES course (code),
  term        text NOT NULL,
  enrolled_on date NOT NULL,
  PRIMARY KEY (learner, course_code, term)
);
```

`student` has two candidate keys. The **primary key** is the one you choose as the official identifier, and a table can declare at most one. Declare each other candidate key with `UNIQUE` (plus `NOT NULL`).

Referenced tables are created first, so that `REFERENCES` has something to point at.

#### Step 6: Worked Example 2, which changes are refused?

Save the three `CREATE TABLE` statements above, followed by this, as `keys.sql`:

```sql
INSERT INTO student VALUES (1, 'ana@uni.example', 'Ana Cruz');
INSERT INTO student VALUES (2, 'ben@uni.example', 'Ben Reyes');
INSERT INTO course  VALUES ('DB101', 'Databases');
INSERT INTO enrollment VALUES (1, 'DB101', '2026-1', '2026-01-12');

-- Attempt A
INSERT INTO student VALUES (3, 'ana.c@uni.example', 'Ana Cruz');
-- Attempt B
INSERT INTO student VALUES (4, 'ana@uni.example', 'Dana Lim');
-- Attempt C
INSERT INTO enrollment VALUES (1, 'DB101', '2026-2', '2026-06-08');
-- Attempt D
INSERT INTO enrollment VALUES (1, 'DB101', '2026-2', '2026-06-09');
-- Attempt E
INSERT INTO enrollment VALUES (9, 'DB101', '2026-1', '2026-01-12');
-- Attempt F: remove every student
DELETE FROM student;
```

`INSERT` adds one row, with values listed in column order. Lines starting with `--` are comments. Run the file in an empty throwaway database (here named `scratch`):

```bash
psql -d scratch -f keys.sql
```

By default, `psql` carries on after a statement fails, so you see every result.

| Attempt | Result | Causal reason |
| --- | --- | --- |
| A | accepted | No rule protects `full_name`. |
| B | refused (`student_email_key`) | That email already belongs to a row. |
| C | accepted | The term differs, so the key value is new. |
| D | refused (`enrollment_pkey`) | Same learner, course and term. A different date does not help, because the date is not in the key. |
| E | refused (`enrollment_learner_fkey`) | No student row has `student_id` 9. |
| F | refused (`enrollment_learner_fkey`) | Enrollment rows still point at student 1. The whole statement fails, so no student is removed. |

The names in brackets are constraint names that PostgreSQL generates, and they appear in its error messages.

#### Step 7: Faded Example, your turn

A new table is `room_booking(room, on_date, slot, booked_by)`. A `slot` is a numbered hour of the day. The rules are:

- A room has at most one booking for a given date and slot.
- A student has at most one booking for a given date and slot.
- `booked_by` must be a real student.

**Done for you:** no single column identifies a booking. A room is booked many times, a date has many bookings, a slot repeats daily, and a student books repeatedly.

**Done for you:** `{room, on_date}` fails, since the same room can be booked in slot 1 and slot 2.

> [!question] Faded step 1: Find **every** candidate key.

> [!check]- Answer & Why  
> There are two: `{room, on_date, slot}` and `{booked_by, on_date, slot}`. Each is backed by its own rule. Dropping any column breaks it: without `slot`, two hours collide; without `on_date`, two days collide; without `room` (or `booked_by`), two different bookings in the same hour collide.

> [!question] Faded step 2: Fill in the three blanks.
>
> 
>
```sql
CREATE TABLE room_booking (
  room      text NOT NULL,
  on_date   date NOT NULL,
  slot      int  NOT NULL,
  booked_by int  NOT NULL ______________,
  PRIMARY KEY (______________),
  ______________
);
```

> [!check]- Answer & Why
>
> 
>
```sql
  booked_by int  NOT NULL REFERENCES student (student_id),
  PRIMARY KEY (room, on_date, slot),
  UNIQUE (booked_by, on_date, slot)
```
>
> Both rules need their own constraint. With only the primary key, one student could book two rooms for the same hour. Swapping which key is `PRIMARY KEY` and which is `UNIQUE` would also enforce both rules.

---

### First-Principles Mechanism & Misconceptions

#### The abstract rules

Let $K$ be a set of columns, and let $t[K]$ mean "the values row $t$ holds in those columns". A **legal state** $r$ is any table contents allowed by the real-world rules, now or in the future. The symbol $\exists$ means "there exists", $\forall$ means "for every", and $\in$ means "is a row of".

$K$ **identifies** rows when, in every legal state $r$:

$$
\text{NOT } \exists\, t_1, t_2 \in r:\; t_1 \neq t_2 \ \text{AND}\ t_1[K] = t_2[K]
$$

A **candidate key** is an identifying set where removing any column destroys that property. (Textbooks call any identifying set, spare columns or not, a *superkey*.)

A **foreign key** from `enrollment.learner` to `student.student_id` requires:

$$
\forall t \in \text{enrollment},\ \exists u \in \text{student}:\; u[\text{student\_id}] = t[\text{learner}]
$$

#### Why it works this way

- **A key is about all legal states, while your data is just one.** Current rows can *disprove* a key, by showing two rows that agree. They can never *prove* one. The proof has to come from a rule about the world.
- **A foreign key must point at a key.** The foreign key guarantees *at least one* matching row. The target key guarantees *at most one*. Together, each reference means *exactly one* row. PostgreSQL therefore requires the target columns to be declared unique, normally by `PRIMARY KEY` or `UNIQUE`.
- **The server enforces what you declare, not what you meant.** A true rule you never declare goes unchecked. A false rule you do declare turns away legitimate rows.

#### Misconception 1: "No repeats today means it is a key"

> [!question] Predict  
> A table of 10,000 students has no repeated `full_name`. You add `UNIQUE (full_name)`, and PostgreSQL accepts it. Have you confirmed that names identify students?

> [!check]- Answer & Why  
> **No.** Acceptance shows only that the *existing* rows comply.
>
> **Refutation:** the next legitimate student who shares a name is refused. Your constraint has invented a school policy that does not exist.
>
> **Repair:** ask "What rule stops two rows from ever agreeing here?" If you cannot state one, do not declare the key.

#### Misconception 2: "A foreign key must share the target's column name"

> [!question] Predict  
> Table X has `learner int REFERENCES student (student_id)`. Table Y has `student_id int` with no `REFERENCES`. Which one refuses the value 9999 when no such student exists?

> [!check]- Answer & Why  
> **Only X.** The names differ, yet the reference is enforced.
>
> **Refutation:** Y has a matching name and accepts 9999, because spelling creates no link.
>
> **Repair:** the link comes from the `REFERENCES` declaration. It states which column points at which key. The types must also be compatible. Matching names can help human readers, but the server does not infer anything from them.

#### Boundary conditions

**1. A table without a key is not a mathematical relation.**

```sql
CREATE TABLE visit (student_id int NOT NULL, place text NOT NULL);
INSERT INTO visit VALUES (1, 'library');
INSERT INTO visit VALUES (1, 'library');
TABLE visit;
```

`TABLE visit;` prints all its rows:

```text
 student_id |  place
------------+---------
          1 | library
          1 | library
(2 rows)
```

A relation is a set, so it cannot hold the same tuple twice. This SQL table is behaving as a bag.

**2. A made-up ID does not replace a real rule.** Suppose `student_id` is just a counter and you forget `UNIQUE` on `email`. The same email can then be registered under IDs 1 and 2. The rows differ, but rule R2 is broken.

**3. Keys compare stored values, not real-world identity.** With PostgreSQL's default text comparison, `Ana@uni.example` and `ana@uni.example` are different values, so `UNIQUE` accepts both.

**4. Scope of this unit.** Every column here requires a value. Columns that may be left without one change how `UNIQUE` and foreign keys behave, so do not extend these rules to them yet.

---

### Contrasting Cases

| Case | Declaration or claim | Verdict | Deciding feature |
| --- | --- | --- | --- |
| Single-column key | `UNIQUE (email)`, with `NOT NULL` | candidate key | R2 protects it |
| Composite key | `(learner, course_code, term)` | candidate key | only the combination is protected |
| **Non-example:** spare column | `{student_id, full_name}` | identifies, but not a candidate key | `full_name` can be removed |
| **Non-example:** lucky data | `full_name` | not a key | no rule forbids repeats |
| **Non-example:** lookalike | a `student_id` column without `REFERENCES` | not a foreign key | nothing is checked |

**Adding a column weakens a uniqueness rule.** `UNIQUE (email)` forbids two rows with one email. `UNIQUE (email, full_name)` forbids only the same *pair*, so one email can appear under two names. PostgreSQL does not check that your declared key is free of spare columns.

#### One combined reference versus two separate ones

A grade appeal must concern a sign-up that actually happened.

```sql
CREATE TABLE grade_appeal (
  appeal_no   int  PRIMARY KEY,
  learner     int  NOT NULL,
  course_code text NOT NULL,
  term        text NOT NULL,
  FOREIGN KEY (learner, course_code, term)
    REFERENCES enrollment (learner, course_code, term)
);
```

In the data from `keys.sql`, Ben (student 2) never signed up for DB101.

| Design | Appeal by Ben for DB101 | Why |
| --- | --- | --- |
| Combined foreign key (above) | refused | no enrollment row has that combination |
| Separate references to `student` and `course` | accepted | Ben exists and DB101 exists, which is all that is checked |

---

### Exit Check (Unassisted Production)

Answer without scrolling up. Write each answer before opening its check.

> [!question] 1. Mechanism recall  
> Define a candidate key. Then explain why a foreign key needs its target to be a key.

> [!check]- Answer & Why  
> A candidate key is a set of columns on which no two different rows can agree in any legal state, with no spare column. A foreign key ensures a matching row *exists*. The target being a key ensures there is *only one*, so the reference is unambiguous.

> [!question] 2. Discrimination  
> In `product(sku, barcode, name, price)`, the rules say each `sku` is unique and each `barcode` is unique. Names and prices may repeat. Today no two rows share both name and price.  
> Classify `{sku}`, `{barcode, name}` and `{name, price}`.

> [!check]- Answer & Why
>
> - `{sku}` is a candidate key, because a rule protects it and it has no spare column.
> - `{barcode, name}` identifies rows but is not a candidate key, because `name` is spare.
> - `{name, price}` is not a key. Its current uniqueness is an accident of today's data.

> [!question] 3. Novel transfer  
> A parcel-locker company has these tables and rules:
>
> - `renter(renter_id, phone, full_name)`: IDs are unique, phones are unique, names may repeat.
> - `locker(site, locker_no, size)`: locker numbers restart at 1 at each site.
> - `rental(site, locker_no, month, tenant)`: a locker has at most one renter per month, and one renter may take several lockers. A rental must name a real locker and a real renter.
>
> **(a)** Give all candidate keys for each table.  
> **(b)** Write the foreign key clauses for `rental`.  
> **(c)** Renters 5 and 6 exist. Lockers (NORTH, 7), (SOUTH, 7) and (SOUTH, 8) exist. One rental exists: (NORTH, 7, 2026-12, 5). Accept or refuse each new rental, and say why.  
> i. (SOUTH, 7, 2026-12, 5)  
> ii. (NORTH, 7, 2026-12, 6)  
> iii. (NORTH, 8, 2026-12, 6)

> [!check]- Answer & Why  
> **(a)** `renter`: `{renter_id}` and `{phone}`. `locker`: `{site, locker_no}`. `rental`: `{site, locker_no, month}`. `tenant` is not in the rental key: adding it would be a spare column and would let two renters share a locker in one month.
>
> **(b)**
>
> 
>
```sql
FOREIGN KEY (site, locker_no) REFERENCES locker (site, locker_no),
FOREIGN KEY (tenant) REFERENCES renter (renter_id)
```
>
> The locker reference must be combined, because neither column identifies a locker alone.
>
> **(c)**
>
> - i is accepted. (SOUTH, 7) is a different locker from (NORTH, 7), and one renter may hold several.
> - ii is refused by the rental key, because that locker is already taken for that month.
> - iii is refused by the locker foreign key. NORTH appears in one locker and 8 in another, but no locker is (NORTH, 8).

> [!question] 4. Spiral link to sets and bags  
> A table has no constraint that makes rows unique and contains one row twice. Is it behaving as a set or a bag? What declaration would have prevented this, and could row order have told the two copies apart?

> [!check]- Answer & Why  
> It is behaving as a **bag**. Declaring a primary key, or a `UNIQUE` constraint on columns that require values, would have refused the second copy. Row order cannot serve as identity, because a table has no inherent order.

---

### Retention Anchors

**Primitives**

- **Relation:** a set of tuples with the same attributes. **Schema:** its shape and rules.
- **Candidate key:** identifies rows, with no spare column. **Primary key:** the chosen candidate key.
- **Foreign key:** values that must match a key in a referenced row.

**Causal edges**

- Real-world rule → key → declared constraint → bad rows refused.
- Foreign key (at least one match) + target key (at most one) → exactly one row.
- No key → duplicates can enter → the table behaves as a bag.

**Refuted**

- "Unique today, so it is a key." Data can disprove a key but never prove it.
- "Foreign key names must match." The declaration makes the link, not the spelling.

**One test to carry forward:** *Can I write two legal rows that agree on these columns?* If yes, they are not a key.
