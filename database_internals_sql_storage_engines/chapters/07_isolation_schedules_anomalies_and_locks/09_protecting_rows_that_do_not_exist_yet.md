## Protecting Rows That Do Not Exist Yet

### Advance Organizer

**Where you are:** Chapter 7, Isolation: Schedules, Anomalies and Locks (unit 65 of 84).

**What you bring:**

- **Phantoms and write skew:** a new row can change the answer to an earlier query, and two transactions can each pass a check and together break a rule.
- **PostgreSQL row and table locks:** `FOR UPDATE` locks the rows a query returns, and table locks have modes that may or may not conflict.
- **Constraints:** the database itself can reject a bad state.
- **B+tree search:** index keys are kept in sorted order in linked leaves.

**The problem:** you can lock a row that exists. A double booking is caused by a row that *does not exist yet*. This unit gives you three defenses and shows what each one blocks.

**Two words used throughout:**

- A **writer** is anything that changes data: your application, a script, or a person typing in psql.
- An **invariant** is a rule that must always be true, such as "no room has two bookings at the same time".

---

> [!question] Entry Prediction  
> Room 7 has no booking from 10:00 to 11:00. Transactions T1 and T2 run at Read Committed. Each one:
>
> 1. selects the bookings for room 7 that overlap 10 to 11, using `FOR UPDATE`,
> 2. sees zero rows,
> 3. inserts its own booking and commits.
>
> T1 does step 1 first. Does T2 ever wait? How many bookings exist at the end? Write down your answer and your reason.

> [!check]- Answer & Why  
> **T2 never waits, and two overlapping bookings exist.** A row lock is attached to a row. The query returned no rows, so it locked no rows. T2 found nothing in its way, and the two inserts create two different new rows that do not collide with each other.

---

### Concrete-to-Abstract Model

#### The grounded case

Run this in your disposable database. `int4range(10, 11)` means "from hour 10 up to, but not including, hour 11". The operator `&&` means "these two ranges overlap". `GENERATED ALWAYS AS IDENTITY` means the database numbers the rows itself.

```sql
DROP TABLE IF EXISTS booking, room;
CREATE TABLE room (room_id int PRIMARY KEY, name text NOT NULL);
CREATE TABLE booking (
  booking_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id    int NOT NULL REFERENCES room,
  hours      int4range NOT NULL CHECK (NOT isempty(hours)),
  who        text NOT NULL
);
INSERT INTO room VALUES (7, 'Blue'), (8, 'Red');
INSERT INTO booking (room_id, hours, who) VALUES (7, int4range(8, 9), 'Ana');
```

Now open two psql terminals and type the steps in this order.

| Step | Terminal A (T1, for Ben) | Terminal B (T2, for Cai) |
| --- | --- | --- |
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | check with `FOR UPDATE`: **0 rows** |  |
| 3 |  | same check: **0 rows**, no wait |
| 4 | insert Ben, 10 to 11 |  |
| 5 |  | insert Cai, 10 to 11, no wait |
| 6 | `COMMIT;` | `COMMIT;` |

The check and the insert look like this (change the name in terminal B):

```sql
SELECT * FROM booking
WHERE room_id = 7 AND hours && int4range(10, 11)
FOR UPDATE;

INSERT INTO booking (room_id, hours, who) VALUES (7, int4range(10, 11), 'Ben');
```

This is write skew built on a phantom. T2 inserted a row that changes what T1 read, so there is an edge T1 → T2. T1 did the same to T2, so there is an edge T2 → T1. The precedence graph has a cycle, so no serial order explains the result.

#### The picture

**Where can a lock attach? (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" aria-label="Room 7 timeline: an existing booking can be locked, the empty hour cannot">  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="12" y="119">room 7</text>  
 <rect x="80" y="90" width="90" height="46" fill="rgba(80,140,220,0.30)" stroke="currentColor" />  
 <text x="125" y="110" text-anchor="middle">Ana</text>  
 <text x="125" y="127" text-anchor="middle" font-size="11">lockable row</text>  
 <rect x="260" y="90" width="90" height="46" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
 <text x="305" y="110" text-anchor="middle">no row</text>  
 <text x="305" y="127" text-anchor="middle" font-size="11">nothing to lock</text>  
 <text x="305" y="22" text-anchor="middle">T1 inserts Ben</text>  
 <line x1="305" y1="30" x2="305" y2="80" stroke="currentColor" />  
 <polygon points="300,78 310,78 305,88" />  
 <text x="305" y="220" text-anchor="middle">T2 inserts Cai</text>  
 <line x1="305" y1="205" x2="305" y2="174" stroke="currentColor" />  
 <polygon points="300,176 310,176 305,166" />  
 <line x1="80" y1="146" x2="620" y2="146" stroke="currentColor" />  
 <text x="80" y="162" text-anchor="middle">8</text>  
 <text x="170" y="162" text-anchor="middle">9</text>  
 <text x="260" y="162" text-anchor="middle">10</text>  
 <text x="350" y="162" text-anchor="middle">11</text>  
 <text x="440" y="162" text-anchor="middle">12</text>  
 <text x="530" y="162" text-anchor="middle">13</text>  
 <text x="620" y="162" text-anchor="middle">14</text>  
 </g>  
</svg>

To protect the dashed box, the two transactions must be forced to **meet at something**. There are three choices for what that something is.

#### Defense 1: predicate or range lock

A **predicate lock** locks a *condition* instead of particular rows: "every row, present or future, where the room is 7 and the hours overlap 10 to 11". An insert that satisfies the condition must wait.

A **range lock** is the practical version. It locks a stretch of an index's sorted keys, *including the empty gaps between them*, so nothing new can be placed there.

- **MySQL's InnoDB engine** does this with **gap locks**. At its Repeatable Read level (its default), a locking read such as `FOR UPDATE` over an index range locks gaps even when it returns zero rows.
- **PostgreSQL** gives you no command to lock a range of keys. Its closest tool is a table lock, which is like a predicate lock whose condition is "everything":

```sql
BEGIN;
LOCK TABLE booking IN SHARE ROW EXCLUSIVE MODE;
-- now check, then insert
COMMIT;
```

This mode conflicts with itself and with the lock every `INSERT`, `UPDATE` and `DELETE` takes. Plain `SELECT` still runs. The price is that bookings for *all* rooms now wait in one line.

> [!question] Quick check: InnoDB  
> In InnoDB at Repeatable Read, T1 and T2 both lock the same empty gap, then both try to insert into it. Gap locks do not conflict with *each other*, but they do block inserts by others. What happens?

> [!check]- Answer & Why  
> T1's insert waits for T2's gap lock, and T2's insert waits for T1's gap lock. That is a cycle in the wait-for graph, so it is a **deadlock**. InnoDB rolls back a victim, and the other insert proceeds. There is no double booking, but the losing writer must retry and check again.

#### Defense 2: parent-row lock

The booking does not exist yet, but **room 7 does**. A **parent row** is the existing row that the new rows belong to. Agree that anyone booking a room must first lock that room's row. This is called **materializing the conflict**: a clash over something absent becomes a clash over a real row.

| Step | T1 (Ben) | T2 (Cai) |
| --- | --- | --- |
| 1 | `BEGIN;` lock room 7 |  |
| 2 |  | `BEGIN;` lock room 7: **waits** |
| 3 | check: 0 rows; insert; `COMMIT;` | still waiting |
| 4 |  | lock granted; check: **1 row** (Ben); `ROLLBACK;` |

```sql
BEGIN;
SELECT room_id FROM room WHERE room_id = 7 FOR UPDATE;          -- 1. queue here
SELECT * FROM booking
WHERE room_id = 7 AND hours && int4range(10, 11);               -- 2. check
-- 3. INSERT only if step 2 returned no rows
COMMIT;
```

It works for three reasons, and all three are required:

1. Every booking writer locks the **same** row.
2. The check is a **new statement after** the lock is granted. At Read Committed, it sees what was committed before it started, including Ben's row.
3. Nobody inserts without doing steps 1 and 2.

Use this pattern at Read Committed. At Repeatable Read, T2's check can miss the row that was committed while T2 waited. Chapter 8 explains why.

#### Defense 3: constraint as a guard

Instead of asking every writer to behave, declare the rule on the table. In chapter 3, constraints rejected bad rows. A **guard constraint** can also reject a bad *pair* of rows, even when two transactions create them at once.

For overlaps, PostgreSQL has the **exclusion constraint**: "no two rows may satisfy all of these comparisons together". It is backed by a **GiST** index, an index type that can answer "what overlaps this?". The `btree_gist` add-on lets that index also compare plain integers with `=`.

```sql
DELETE FROM booking WHERE who <> 'Ana';   -- remove earlier experiment rows
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE booking ADD CONSTRAINT booking_no_overlap
  EXCLUDE USING gist (room_id WITH =, hours WITH &&);
```

Read it as: reject two rows with the **same room** and **overlapping hours**.

| Step | T1 (Ben) | T2 (Cai) |
| --- | --- | --- |
| 1 | `BEGIN;` insert 10 to 11 |  |
| 2 |  | `BEGIN;` insert 10 to 11: **waits** |
| 3 | `COMMIT;` |  |
| 4 |  | `ERROR: conflicting key value violates exclusion constraint "booking_no_overlap"` |

T2 waits because T1 might still roll back, in which case Cai's row would be fine. If both inserts land at nearly the same instant, the loser may be reported as a deadlock victim instead. Either way, both rows cannot commit.

When the clash is plain equality, such as fixed numbered time slots, an ordinary `UNIQUE (room_id, slot_no)` is the guard.

#### The invariant behind all three

> A rule about future rows is safe only if two transactions that could jointly break it must meet: at a locked range, at an agreed existing row, or at an index that enforces the rule.

| Defense | What it stops | What still gets through |
| --- | --- | --- |
| `FOR UPDATE` on matching rows | Others locking or changing **those rows** | Every new row |
| InnoDB gap lock | Inserts into the gap **while held** | A later writer that never checks |
| Table lock, then check | Other writes to the table **while held** | A later writer that never checks |
| Parent-row lock, then check | Other writers **following the same convention** | Any writer that skips the check |
| Constraint | **Any writer's** row that would break the declared rule | Rules the constraint cannot express |

A lock **delays** a writer. A constraint **rejects** a bad row.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a class with limited seats

**Rule:** course 1 holds at most 2 students. One seat is already taken.

```sql
CREATE TABLE course (course_id int PRIMARY KEY, capacity int NOT NULL);
CREATE TABLE enrollment (
  course_id int NOT NULL REFERENCES course,
  student   text NOT NULL,
  PRIMARY KEY (course_id, student)
);
INSERT INTO course VALUES (1, 2);
INSERT INTO enrollment VALUES (1, 'Dee');
```

**Step 1: find the break.** T1 and T2 both count 1, both see room for one more, and insert Eli and Fay. The course now has 3 students.  
*Why:* you cannot judge a defense until you can name the schedule it must stop.

**Step 2: test the constraints.** The primary key does not help, because Eli and Fay are different students. A `CHECK` looks at one row and cannot count other rows. An exclusion constraint compares pairs, and no single pair here is wrong.  
*Why:* a constraint is the strongest choice, so rule it in or out first.

**Step 3: find the shared row.** Every enrollment for course 1 belongs to the `course` row with id 1.  
*Why:* this row exists even when the course has no students.

**Step 4: lock, then count, then insert.**

```sql
BEGIN;
SELECT capacity FROM course WHERE course_id = 1 FOR UPDATE;   -- queue
SELECT count(*) FROM enrollment WHERE course_id = 1;          -- fresh count
INSERT INTO enrollment VALUES (1, 'Eli');                     -- only if count < capacity
COMMIT;
```

*Why two queries:* the first creates the queue and the second reads the current facts. PostgreSQL also refuses `FOR UPDATE` on a `count(*)` query.

**Step 5: replay the race.** T2 waits at the first query. After T1 commits, T2 counts 2 and rolls back.

**Step 6: attack it.** A script that only runs `INSERT` can still overfill the course.  
*Why:* the rule lives in the writers' behavior, not in the table.

**A variation:** keep a `taken` column on `course`, add `CHECK (taken <= capacity)`, and run `UPDATE course SET taken = taken + 1` in the same transaction as each enrollment. The update locks the parent row, and the check rejects overflow. A writer that forgets to update `taken` still bypasses it.

#### Faded example: appointments that can be cancelled

**Rule:** a doctor may not have two overlapping appointments. Cancelled appointments do not count. The table is `appointment(doctor_id, hours, status)`, all `NOT NULL`, where `status` is `'active'` or `'cancelled'`.

> [!question] Fill the four blanks
>
> 
>
```sql
ALTER TABLE appointment ADD CONSTRAINT appt_no_overlap
  EXCLUDE USING ______ (doctor_id WITH ____, hours WITH ____)
  WHERE (______________);
```
>
> Then predict: an active appointment exists from 10 to 11. Can you insert another for the same doctor from 11 to 12?

> [!check]- Answer & Why
>
> 
>
```sql
ALTER TABLE appointment ADD CONSTRAINT appt_no_overlap
  EXCLUDE USING gist (doctor_id WITH =, hours WITH &&)
  WHERE (status = 'active');
```
>
> - `gist` can search for overlaps (`btree_gist` must be installed for the integer `=`).
> - `=` and `&&` together mean "same doctor and overlapping time".
> - The `WHERE` clause works like a partial index: cancelled rows are not guarded.
> - **The 11 to 12 insert succeeds.** Each range excludes its end hour, so the two only touch.
>
> `NOT NULL` matters too. A comparison with NULL is UNKNOWN, so a NULL would not count as a clash.

#### Misconception repair 1

**"`FOR UPDATE` on an empty result stops matching inserts."**

In PostgreSQL it does not. Your first experiment is the counterexample: zero rows returned, zero rows locked, two bookings committed. The `WHERE` clause chooses which existing rows to lock; it is not remembered as a barrier.

**Boundary:** InnoDB gap locks at Repeatable Read *can* stop those inserts. At InnoDB's Read Committed level, gap locking is mostly turned off. Do not move this assumption between databases or levels.

#### Misconception repair 2

**"My application checks first, so the value is unique."**

```text
server 1: is 'a@x.com' taken?   -> no
server 2: is 'a@x.com' taken?   -> no
server 1: insert 'a@x.com'
server 2: insert 'a@x.com'      -> duplicate
```

The gap between check and insert is a race window. Faster code makes it smaller but does not close it. At Read Committed, wrapping both statements in a transaction does not close it either, and neither does `INSERT ... WHERE NOT EXISTS (...)`: neither one can see the other's uncommitted row.

Put the guard in the table and let the insert itself be the check:

```sql
CREATE TABLE account (
  account_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email      text NOT NULL UNIQUE
);
INSERT INTO account (email) VALUES ('a@x.com')
ON CONFLICT (email) DO NOTHING
RETURNING account_id;            -- zero rows means the email is taken
```

An application check is still useful for showing a friendly message early. It is not the enforcement.

---

### Exit Check (Production & Transfer)

Answer without looking back.

#### Gate 1: explain the cause

> [!question]  
> A booking service uses the parent-row lock with `FOR UPDATE` on `room`. A nightly import script runs only `INSERT INTO booking ...`. Assume the exclusion constraint has **not** been added.
>
> 1. Why does locking the `room` row protect the service against itself, when locking matching `booking` rows did not?
> 2. The script inserts while the service holds the lock on room 7. It pauses, then continues. Is the data now safe?
> 3. What change protects against the script?

> [!check]- Answer & Why
>
> 1. The `room` row exists, so both transactions have something to collide on. The second one waits, then runs a new check that sees the first booking. Matching `booking` rows may not exist, so locking them may lock nothing.
> 2. **No.** The script pauses because checking its foreign key needs a light lock on the parent room row, and that conflicts with `FOR UPDATE`. When the service commits, the script's insert goes ahead without ever looking for overlaps. Waiting is not checking.
> 3. Add the exclusion constraint. It applies to the service, the script and manual psql inserts alike.

#### Gate 2: design for a new case

> [!question]  
> A library has `member(member_id)` and `loan(loan_id, copy_id, member_id, returned_at)`. A NULL `returned_at` means the book is still out. Enforce both rules:
>
> - **A.** One physical copy can be out on only one loan at a time.
> - **B.** A member can have at most 3 books out.
>
> For each rule, write the SQL, state what it blocks, and state what could get around it.

> [!check]- Answer & Why  
> **Rule A: a constraint-style guard**, using a partial unique index.
>
> 
>
```sql
CREATE UNIQUE INDEX one_open_loan_per_copy
  ON loan (copy_id) WHERE returned_at IS NULL;
```
>
> It blocks any writer from creating a second open loan for a copy. Returned loans are ignored, so a copy can be borrowed again. It depends on writers recording returns truthfully.
>
> **Rule B: a parent-row lock**, because this is a count, not a clash between two rows.
>
> 
>
```sql
BEGIN;
SELECT member_id FROM member WHERE member_id = 42 FOR UPDATE;
SELECT count(*) FROM loan WHERE member_id = 42 AND returned_at IS NULL;
-- INSERT the loan only if the count is below 3
COMMIT;
```
>
> It blocks two cooperating checkouts from both using the last free slot. It does not stop a writer that skips the lock or the count. Every path that opens a loan, including undoing a return or moving a loan to another member, must follow it, at Read Committed.
>
> A counter column on `member` with `CHECK (books_out <= 3)` is also valid, provided every such path keeps the counter correct.

---

### Retention Anchors

**Which defense should you use?**

```mermaid
flowchart TD
    A["Rule involves rows that may not exist yet"] --> B{"Is it 'no two rows may clash'?"}
    B -- "Yes: equal key or overlap" --> C["Constraint: UNIQUE or EXCLUDE"]
    B -- "No: count or total" --> D{"Do all writers share an existing row?"}
    D -- "Yes" --> E["Lock parent row, then check"]
    D -- "No" --> F["Create a row to lock, or lock the table"]
```

**Core primitives**

- **Predicate or range lock:** locks a condition or a stretch of keys, gaps included.
- **Parent-row lock:** turns a clash over absent rows into a wait on an existing row.
- **Guard constraint:** the database rejects the violating write itself.

**Causal edges**

- Empty result → no row locks → concurrent inserts proceed.
- Shared parent lock → one writer waits → its later check sees the committed row.
- Exclusion or unique rule → the conflicting insert waits → error if the first writer commits.

**Boundary conditions**

- PostgreSQL row locks cannot cover absent rows. InnoDB gap locks can, depending on isolation level and the index searched.
- A locking convention works only if **every** writer follows it.
- A constraint binds every writer, but only for the rule it can express.
