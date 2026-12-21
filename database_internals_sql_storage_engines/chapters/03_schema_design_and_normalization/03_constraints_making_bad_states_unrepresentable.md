## Constraints: Making Bad States Unrepresentable

### Advance Organizer

**Goal.** Starting from a blank file, you will write **DDL** (data definition language, the SQL statements such as `CREATE TABLE` that define tables) and predict which inserts and deletes it rejects.

**Prerequisites in one line each:**

- **From Diagram to Tables:** a foreign key column in one table holds the key of a row in another, and a many-to-many relationship gets its own junction table.
- **NULL and Three-Valued Logic:** a comparison with NULL gives UNKNOWN, which is neither TRUE nor FALSE.
- **Changing Data Safely:** `INSERT`, `UPDATE` and `DELETE` change rows, so experiment in a disposable database.

**When this applies:** whenever a rule must hold no matter which program or person writes the data.

A **constraint** is a rule stored with a table. The database checks it when data changes, and if the rule is broken it rejects the whole statement. A five-row `INSERT` with one bad row inserts nothing.

This unit adds three tools:

1. `NOT NULL` and `CHECK`
2. `UNIQUE` and `PRIMARY KEY`
3. Foreign key delete actions

> [!question] Entry Prediction
>
> 
>
```sql
CREATE TABLE pet (name text, age integer CHECK (age > 0));
INSERT INTO pet VALUES ('Rex', 3);
INSERT INTO pet VALUES ('Mo', -2);
INSERT INTO pet VALUES ('Uma', NULL);
```
>
> `CHECK (...)` states a test for each row. Which inserts succeed?

> [!check]- Answer & Why  
> **Rex and Uma** are stored. Mo is rejected.
>
> For Mo, `-2 > 0` is FALSE. For Uma, `NULL > 0` is UNKNOWN. A `CHECK` rejects a row **only when the test is FALSE**, so UNKNOWN passes.
>
> If you expected Uma to be rejected, you applied the `WHERE` rule to `CHECK`. To require an age, write `age integer NOT NULL CHECK (age > 0)`.

### Conceptual Why + Worked Example

#### Why put rules in the table?

Suppose a program enforces "no two tutors share an email" by first searching for the email and then inserting. Two copies of the program can both search, both find nothing, and both insert. That is a race condition.

A `UNIQUE` constraint is enforced by the database itself, for every writer, including someone typing into psql.

#### The toolbox

| Constraint | Rejects | What about NULL? |
| --- | --- | --- |
| `NOT NULL` | a missing value | This is the thing it rejects |
| `CHECK (test)` | a row where the test is FALSE | UNKNOWN passes |
| `UNIQUE (cols)` | a second row with equal values | NULLs do not count as equal, by default |
| `PRIMARY KEY (cols)` | duplicates and NULLs | Not allowed; one primary key per table |
| `REFERENCES parent (col)` | a value with no matching parent row | A NULL reference is not checked |

The **parent** is the table being referred to. The **child** is the table holding the foreign key.

A **delete action** says what happens when you try to delete a parent row that children refer to:

| Clause on the foreign key | Effect |
| --- | --- |
| nothing written (`NO ACTION`) | The delete is rejected |
| `ON DELETE RESTRICT` | The delete is rejected |
| `ON DELETE CASCADE` | The referring child rows are deleted too |
| `ON DELETE SET NULL` | The child rows stay, and their reference becomes NULL |

`NO ACTION` and `RESTRICT` differ only in finer points of *when* the check happens, which do not matter in this unit.

#### The procedure

1. **Write each rule** as one plain sentence.
2. **Classify it:** required value, test within one row, no duplicates, must exist elsewhere, or effect of a delete.
3. **Write the DDL**, creating parents before children.
4. **Attack it:** for each rule, try a statement that breaks it, and predict the result before running it.

#### Steps 1 and 2: a tutoring center

| # | Rule | Tool |
| --- | --- | --- |
| R1 | Tutors, students and lessons each have an identifying number | `PRIMARY KEY` |
| R2 | Every tutor has an email, and no two share one | `NOT NULL UNIQUE` |
| R3 | An hourly rate may be not yet agreed; if known, it is above 0 | `CHECK`, nullable |
| R4 | Duty status is always recorded; every student has a name | `NOT NULL` |
| R5 | Every lesson has exactly one existing tutor | `NOT NULL` + `REFERENCES` |
| R6 | A tutor who has lessons cannot be removed | `ON DELETE RESTRICT` |
| R7 | A lesson ends after it starts | `CHECK` on two columns |
| R8 | A tutor cannot have two lessons with the same day and start hour | `UNIQUE` on three columns |
| R9 | A student books a given lesson at most once | composite `PRIMARY KEY` |
| R10 | Removing a lesson or a student removes its bookings | `ON DELETE CASCADE` |
| R11 | A rating is optional; if given, it is from 1 to 5 | `CHECK`, nullable |

#### Step 3: the DDL

A `boolean` column holds true or false (or NULL, if allowed). Save this as `constraints.sql`.

```sql
DROP TABLE IF EXISTS booking, lesson, student, tutor;

CREATE TABLE tutor (
  tutor_id    integer PRIMARY KEY,                    -- R1
  email       text    NOT NULL UNIQUE,                -- R2: both are needed
  hourly_rate integer CHECK (hourly_rate > 0),        -- R3: NULL = not agreed
  on_duty     boolean NOT NULL                        -- R4
);

CREATE TABLE student (
  student_id integer PRIMARY KEY,
  name       text    NOT NULL
);

CREATE TABLE lesson (
  lesson_id  integer PRIMARY KEY,
  tutor_id   integer NOT NULL                         -- R5: mandatory
             REFERENCES tutor (tutor_id)              -- R5: must exist
             ON DELETE RESTRICT,                      -- R6
  day_no     integer NOT NULL,
  start_hour integer NOT NULL,
  end_hour   integer NOT NULL,                        -- NOT NULL, so R7 is never UNKNOWN
  room       text,                                    -- may be undecided
  CONSTRAINT lesson_hours_in_order CHECK (end_hour > start_hour),  -- R7
  UNIQUE (tutor_id, day_no, start_hour)               -- R8
);

CREATE TABLE booking (
  student_id integer REFERENCES student (student_id) ON DELETE CASCADE,
  lesson_id  integer REFERENCES lesson (lesson_id)   ON DELETE CASCADE,
  rating     integer CHECK (rating >= 1 AND rating <= 5),          -- R11
  PRIMARY KEY (student_id, lesson_id)                 -- R9; also NOT NULL on both
);

INSERT INTO tutor   VALUES (1, 'ana@x.org', 500, true), (2, 'ben@x.org', NULL, true);
INSERT INTO student VALUES (10, 'Caro'), (11, 'Dev');
INSERT INTO lesson  VALUES (100, 1, 1, 9, 10, 'A'), (101, 1, 1, 10, 11, NULL);
INSERT INTO booking VALUES (10, 100, NULL), (11, 100, 4), (10, 101, NULL);
```

`CONSTRAINT some_name` is optional. It gives the rule a readable name that appears in error messages.

The diagram shows how the effect of a delete travels from parent to child.

```mermaid
flowchart TD
  T["tutor (parent of lesson)"] -->|"delete tutor: RESTRICT, blocked while lessons refer to it"| L["lesson"]
  L -->|"delete lesson: CASCADE, its bookings go too"| B["booking"]
  S["student"] -->|"delete student: CASCADE, their bookings go too"| B
```

#### Step 4: attack it

Add the statements below to the end of the file and run `psql -d scratch -f constraints.sql`, where `scratch` is your disposable database.

Run this **without** `BEGIN`. Each statement then stands alone, and psql carries on after an expected error. Inside a `BEGIN` block, PostgreSQL refuses further statements after the first error until you `ROLLBACK`.

```sql
INSERT INTO tutor VALUES (3, NULL, 400, true);          -- T1
INSERT INTO tutor VALUES (3, 'ana@x.org', 400, true);   -- T2
INSERT INTO tutor VALUES (3, 'cy@x.org', 0, true);      -- T3
INSERT INTO tutor VALUES (3, 'cy@x.org', NULL, true);   -- T4
INSERT INTO lesson VALUES (102, 9, 2, 9, 10, 'B');      -- T5
INSERT INTO lesson VALUES (102, NULL, 2, 9, 10, 'B');   -- T6
INSERT INTO lesson VALUES (102, 1, 1, 9, 12, 'B');      -- T7
INSERT INTO booking VALUES (10, 100, 5);                -- T8
DELETE FROM tutor   WHERE tutor_id = 1;                 -- T9
DELETE FROM lesson  WHERE lesson_id = 100;              -- T10
DELETE FROM student WHERE student_id = 10;              -- T11
```

| Test | Result | Cause |
| --- | --- | --- |
| T1 | rejected | `email` is NOT NULL |
| T2 | rejected | `email` is UNIQUE |
| T3 | rejected | `0 > 0` is FALSE |
| T4 | **accepted** | `NULL > 0` is UNKNOWN. T1 to T3 stored nothing, so id 3 is free |
| T5 | rejected | Foreign key: there is no tutor 9 |
| T6 | rejected | `NOT NULL`. The foreign key alone would have allowed NULL |
| T7 | rejected | Tutor 1 already has a lesson on day 1 at hour 9 |
| T8 | rejected | The pair (10, 100) already exists |
| T9 | rejected | Lessons 100 and 101 refer to tutor 1 |
| T10 | **accepted** | Also removes bookings (10, 100) and (11, 100) |
| T11 | **accepted** | Also removes booking (10, 101) |

For T10, psql prints `DELETE 1`. That count does **not** include the two cascaded bookings, so check the child table if you need to know what disappeared.

#### A second trap: does a foreign key create an index?

An **index** is a separate lookup structure, kept sorted by chosen columns, that lets the database find matching rows without reading the whole table.

PostgreSQL creates one automatically for `PRIMARY KEY` and `UNIQUE`. It does **not** create one just because you wrote `REFERENCES`. Check it:

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'booking';
```

You will see only `booking_pkey`, on `(student_id, lesson_id)`. It is sorted by student first, like a phone book sorted by surname, so it helps find a student's bookings. It is generally a poor route to all bookings for one lesson.

That search happens every time a lesson is deleted, because the cascade must find its bookings. On a large table, you would usually add:

```sql
CREATE INDEX booking_lesson_id_idx ON booking (lesson_id);
```

`lesson.tutor_id` already has a usable index only because the `UNIQUE` constraint happens to start with `tutor_id`. The foreign key did not cause it.

### Faded Example

> [!question] Fill the seven blanks  
> A club lends equipment. The rules:
>
> - A member's phone may be missing, but two members cannot share a number.
> - Every item has a tag that no other item has.
> - Every item has a daily fee, which may be zero but never negative.
> - An item may have a keeper. If that member is deleted, the item stays, with no keeper.
> - Every loan is for an item. Deleting the item deletes its loans.
> - A member with loans cannot be deleted.
> - An item cannot be lent twice on the same day.
>
> 
>
```sql
CREATE TABLE member (
  member_no integer PRIMARY KEY,
  phone     text    ___(1)___
);
CREATE TABLE item (
  item_id   integer PRIMARY KEY,
  tag       text    ___(2)___,
  daily_fee integer ___(3)___,
  keeper_no integer REFERENCES member (member_no) ___(4)___
);
CREATE TABLE loan (
  item_id   integer ___(5)___ REFERENCES item (item_id) ___(6)___,
  member_no integer NOT NULL REFERENCES member (member_no),
  day_out   integer NOT NULL,
  ___(7)___
);
```
>
> **Then predict.** Members 1 and 2 exist. Item 7 has keeper 1. Member 2 has item 7 on loan. What happens, in order, to: (a) delete member 1, (b) delete member 2, (c) delete item 7, (d) delete member 2 again?

> [!check]- Answer & Why
>
> 1. `UNIQUE`. Leaving out `NOT NULL` keeps the phone optional.
> 2. `NOT NULL UNIQUE`. `UNIQUE` alone would allow many items with no tag.
> 3. `NOT NULL CHECK (daily_fee >= 0)`. `>=` permits zero, and `NOT NULL` closes the UNKNOWN gap.
> 4. `ON DELETE SET NULL`. The column must be nullable for this to work.
> 5. `NOT NULL`. A loan of no item is meaningless.
> 6. `ON DELETE CASCADE`.
> 7. `PRIMARY KEY (item_id, day_out)`. The *pair* is unique; an item can still have loans on many days.
>
> **Predictions:**
>
> - (a) Succeeds. Item 7's `keeper_no` becomes NULL.
> - (b) Rejected. The loan refers to member 2, and no action was written, so `NO ACTION` applies.
> - (c) Succeeds. The loan is cascaded away.
> - (d) Succeeds. Nothing refers to member 2 any more.

### Boundary Conditions & Failure Modes

#### Gaps you can close

| Surprise | Why | Fix |
| --- | --- | --- |
| NULL passes a `CHECK` | UNKNOWN is not FALSE | Add `NOT NULL` |
| Many NULLs in a `UNIQUE` column | NULLs are not treated as equal | `NOT NULL`, or `UNIQUE NULLS NOT DISTINCT` (PostgreSQL 15+) |
| A child row refers to nothing | A NULL foreign key is not checked | Add `NOT NULL` |
| An empty name `''` is stored | An empty string is a value, not NULL | `CHECK (name <> '')` |
| `SET NULL` makes a delete fail | The column is also `NOT NULL` | Choose which rule you really mean |

#### Rules that span rows

A `CHECK` tests only the row being inserted or updated. PostgreSQL does not allow a subquery inside it. Hiding a query inside a function is unsupported and can leave the rule violated.

So "**at least one tutor is on duty**" cannot be a `CHECK`. Writing `CHECK (on_duty)` says something different: *every* tutor is on duty.

Counting in application code can fail too. Start with exactly Ana and Ben on duty:

| Step | Ana's program | Ben's program |
| --- | --- | --- |
| 1 | Counts 2 on duty |  |
| 2 |  | Counts 2 on duty |
| 3 | Sets Ana off duty |  |
| 4 |  | Sets Ben off duty |

Nobody is on duty. Each program acted on a count that was about to become false. Wrapping each in `BEGIN ... COMMIT` does not by itself fix this under PostgreSQL's default settings. It needs other machinery, which belongs to the transaction chapters.

R8 has a similar limit. `UNIQUE` compares for equality, so it rejects two lessons *starting* at hour 9 but accepts a lesson from 8 to 12 that overlaps one from 9 to 10. PostgreSQL has specialized constraints for overlaps, outside this unit.

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening either key.

> [!question] Problem A: write the DDL from blank  
> Create tables `author`, `post` and `reply`:
>
> - Each has an integer identifier as its first column.
> - An author has a handle (required, no duplicates), then an optional birth year that must be at least 1900 if given.
> - A post has an author column, then a required title. Posts survive deletion of their author and become anonymous.
> - A reply has a post column, an author column, then a vote count. All are required, and votes cannot be negative.
> - Deleting a post deletes its replies. An author who has replies cannot be deleted.

> [!check]- Answer & Why
>
> 
>
```sql
CREATE TABLE author (
  author_id  integer PRIMARY KEY,
  handle     text    NOT NULL UNIQUE,
  birth_year integer CHECK (birth_year >= 1900)
);
CREATE TABLE post (
  post_id   integer PRIMARY KEY,
  author_id integer REFERENCES author (author_id) ON DELETE SET NULL,
  title     text    NOT NULL
);
CREATE TABLE reply (
  reply_id  integer PRIMARY KEY,
  post_id   integer NOT NULL REFERENCES post (post_id) ON DELETE CASCADE,
  author_id integer NOT NULL REFERENCES author (author_id),
  votes     integer NOT NULL CHECK (votes >= 0)
);
```
>
> - `post.author_id` must stay nullable, or `SET NULL` could never succeed.
> - `birth_year` is nullable on purpose, so UNKNOWN passing is what you want.
> - `votes` needs `NOT NULL` as well as `CHECK`.
> - `RESTRICT` is also correct for `reply.author_id`.

> [!question] Problem B: predict against your schema  
> Starting data:
>
> 
>
```sql
INSERT INTO author VALUES (1, 'kim', 1990), (2, 'lee', NULL);
INSERT INTO post   VALUES (10, 1, 'Hello'), (11, 2, 'Indexes');
INSERT INTO reply  VALUES (100, 10, 2, 0);
```
>
> Give the result of each, in order, and the final rows:
>
> 
>
```sql
INSERT INTO author VALUES (3, 'kim', NULL);      -- S1
INSERT INTO author VALUES (3, 'max', NULL);      -- S2
INSERT INTO post   VALUES (12, NULL, 'Anon');    -- S3
INSERT INTO reply  VALUES (101, 99, 3, 0);       -- S4
DELETE FROM author WHERE author_id = 2;          -- S5
DELETE FROM author WHERE author_id = 1;          -- S6
DELETE FROM post   WHERE post_id = 10;           -- S7
DELETE FROM author WHERE author_id = 2;          -- S8
```
>
> Finally, which foreign key columns have no index?

> [!check]- Answer & Why
>
| Step | Result | Why |
| --- | --- | --- |
| S1 | rejected | Duplicate handle |
| S2 | accepted | A NULL birth year passes the `CHECK` |
| S3 | accepted | A NULL reference is not checked |
| S4 | rejected | There is no post 99 |
| S5 | rejected | Reply 100 refers to author 2. The whole statement fails, so post 11 **keeps** author 2 |
| S6 | accepted | Post 10 becomes anonymous; reply 100 belongs to author 2 and stays |
| S7 | accepted | Reply 100 is cascaded away |
| S8 | accepted | No replies block it now; post 11 becomes anonymous |
>
> **Final rows:** author 3 only; posts 11 and 12, both with NULL author; no replies.
>
> **No index:** `post.author_id`, `reply.post_id` and `reply.author_id`. The only automatic indexes come from the three primary keys and the unique handle.

> [!question] Transfer: find the holes  
> A parking garage uses this table. A NULL `left_at` means the car is still parked.
>
> 
>
```sql
CREATE TABLE stay (
  stay_id    integer PRIMARY KEY,
  plate      text    NOT NULL,
  entered_at integer NOT NULL,
  left_at    integer,
  fee_paid   integer,
  CHECK (fee_paid >= 0 AND left_at > entered_at),
  UNIQUE (plate, left_at)   -- intended: one open stay per car
);
```
>
> 1. `(1, 'ABC', 8, NULL, NULL)` is stored. Is `(2, 'ABC', 9, NULL, NULL)` accepted?
> 2. Is `(3, 'XYZ', 8, NULL, -5)` accepted?
> 3. Change one clause so the intended rule holds.
> 4. Can these constraints enforce "at most 50 cars parked at once"?

> [!check]- Answer & Why
>
> 1. **Accepted**, which is a bug. The two NULL `left_at` values are not treated as equal, so the pairs are not duplicates.
> 2. **Rejected.** `fee_paid >= 0` is FALSE and `left_at > entered_at` is UNKNOWN. FALSE AND UNKNOWN is **FALSE**. A NULL somewhere in a test does not guarantee that the row passes.
> 3. `UNIQUE NULLS NOT DISTINCT (plate, left_at)` (PostgreSQL 15+). Now two `('ABC', NULL)` pairs count as duplicates.
> 4. **No.** The rule depends on how many rows exist, and these constraints do not count rows. It needs other machinery.

### Retention Anchors

**Decision triggers**

| When the rule says... | Reach for |
| --- | --- |
| "must have" | `NOT NULL` |
| "must be greater than, between, before" within one row | `CHECK` |
| "no two" | `UNIQUE` or `PRIMARY KEY` |
| "must be an existing" | `REFERENCES`, plus `NOT NULL` if mandatory |
| "when the parent is removed" | Block, `CASCADE` or `SET NULL` |
| "at least / at most N rows" | Not solvable with the tools in this unit |

**Invariants**

- `WHERE` keeps only TRUE. `CHECK` rejects only FALSE.
- `PRIMARY KEY` means unique and not null.
- A rejected statement changes nothing.

**Error traps**

- "`CHECK (age > 0)` rejects NULL." It does not.
- "My foreign key is indexed." Look for a primary key, unique constraint or explicit index that *starts with* that column.
- "`DELETE 1` means one row disappeared." Cascades are not counted.

**Next:** *Redundancy and the Three Anomalies* looks at problems that can remain in a table design even when every row passes its constraints.
