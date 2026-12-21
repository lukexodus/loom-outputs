## Dirty Reads, Non-Repeatable Reads and Lost Updates

### Advance Organizer

**Where you are.** A **schedule** is the order in which the steps of several transactions actually run. In *Conflicts and the Precedence Graph*, you drew an arrow between two transactions when their steps conflict, and a cycle meant that no serial (one-at-a-time) order explains the schedule.

**The problem now.** Some bad interleavings happen so often that they have names. This unit covers three:

- dirty read
- non-repeatable read
- lost update

**You have met the last one before.** In *Two Workers, One Balance*, two workers read the same balance and one overwrote the other's result. Here the shared variable is a database row.

A **session** is one open connection to the database, such as one `psql` window. All examples use two sessions, A and B, competing for the last seat in a course.

### Entry Prediction

> [!question] Commit to an answer before reading on  
> A course has `seats = 1`. Ana (session A) and Ben (session B) both click Enrol. Each session runs `BEGIN`, reads `seats`, sees 1, computes `1 - 1 = 0`, writes `0`, records the enrolment, and runs `COMMIT`. Both reads happen before either write.
>
> At the end, what is `seats`, how many students are enrolled, and does the database report an error?

> [!check]- Answer & Why  
> `seats` is **0**, **two** students are enrolled, and there is **no error** at PostgreSQL's default settings.
>
> Both sessions based their write on the same old value. The second write stored `0` again, so one seat was handed out twice. `BEGIN` and `COMMIT` grouped each session's steps, but did not stop the other session from running between them.

### Concrete-to-Abstract Model

#### The setup

Run this in a disposable database.

```sql
DROP TABLE IF EXISTS enrolment, course;
CREATE TABLE course (id int PRIMARY KEY, seats int NOT NULL);
CREATE TABLE enrolment (
  course_id int REFERENCES course(id),
  student   text,
  PRIMARY KEY (course_id, student)
);
INSERT INTO course VALUES (101, 1);
```

Open two terminals, each running `psql` on that database. Run the steps in numbered order. Before each new experiment, reset the data:

```sql
DELETE FROM enrolment;
UPDATE course SET seats = 1 WHERE id = 101;
```

A statement typed outside `BEGIN` commits by itself as soon as it finishes.

#### Case 1: Dirty read

Imagine a database with no protection against this.

| Step | Session A | Session B | What B sees |
| --- | --- | --- | --- |
| 1 | `BEGIN;` |  |  |
| 2 | `UPDATE course SET seats = 0 WHERE id = 101;` |  |  |
| 3 |  | `SELECT seats FROM course WHERE id = 101;` | **0** (not committed) |
| 4 | `ROLLBACK;` (payment failed) |  |  |

B tells Ben "course full". But A's change was undone, so the seat was never taken. B acted on a value that was never committed.

A **dirty read** is reading a value written by another transaction that has not yet committed.

**Run it in PostgreSQL and step 3 returns 1, not 0.** PostgreSQL never shows a session another session's uncommitted changes, whatever the settings. It can do this using what you already know: it keeps the old row version and tracks whether the writer of the new one has committed.

#### Case 2: Non-repeatable read

This one you can reproduce in PostgreSQL at its default settings.

| Step | Session A | Session B | What A sees |
| --- | --- | --- | --- |
| 1 | `BEGIN;` |  |  |
| 2 | `SELECT seats FROM course WHERE id = 101;` |  | **1** |
| 3 |  | `UPDATE course SET seats = seats - 1 WHERE id = 101;` |  |
| 4 | `SELECT seats FROM course WHERE id = 101;` |  | **0** |
| 5 | `COMMIT;` |  |  |

Nothing A read was uncommitted. Still, one transaction asked the same question twice and got two answers. A report built by A could say "1 seat available" at the top and "full" at the bottom.

A **non-repeatable read** is reading the same row twice in one transaction and finding that another committed transaction changed or deleted it in between.

#### Case 3: Lost update

```mermaid
sequenceDiagram
    participant A as Session A (Ana)
    participant D as Course row 101
    participant B as Session B (Ben)
    Note over D: committed seats = 1
    A->>D: 1. read seats
    D-->>A: 1
    B->>D: 2. read seats
    D-->>B: 1
    A->>D: 3. write 0, enrol Ana, commit
    Note over D: committed seats = 0
    B->>D: 4. write 0 (from the old 1), enrol Ben, commit
    Note over D: seats = 0 but 2 students enrolled
```

A **lost update** happens when two transactions read the same value, each computes a new value from it, and the later write overwrites the earlier one as if it never happened.

#### From cases to patterns

Now strip away the course. Write `r1(x)` for "transaction 1 reads item x", `w1(x)` for a write, `c1` for commit and `a1` for abort (rollback).

| Anomaly | Pattern | The broken assumption |
| --- | --- | --- |
| Dirty read | `w1(x) r2(x) a1` | "What I read is committed." |
| Non-repeatable read | `r1(x) w2(x) c2 r1(x)` | "What I read stays the same while I use it." |
| Lost update | `r1(x) r2(x) w1(x) c1 w2(x) c2` | "Nothing changed between my read and my write." |

An **anomaly** is a result that running the transactions correctly, one at a time, would not produce.

**Invariant to protect:** when a transaction acts on a value, that value should be committed (or its own) and still current.

**Link to the precedence graph.** In the lost update, `r1(x)` comes before `w2(x)`, giving T1 → T2. `r2(x)` comes before `w1(x)`, giving T2 → T1. That is a cycle. The non-repeatable read also forms a cycle.

The dirty-read pattern above is different. The graph is normally drawn over committed transactions only, so the aborted T1 drops out. The cycle test alone does not flag that T2 used a value that was later withdrawn.

### Worked → Faded Practice + Misconception Repair

#### Worked example, part 1: trigger the lost update

Reset the data first. The application's arithmetic happens outside the database, so you type its result (`0`) as a fixed number.

| Step | Session | Statement | Why it matters |
| --- | --- | --- | --- |
| 1 | A | `BEGIN;` | Starts A's all-or-nothing group. |
| 2 | A | `SELECT seats FROM course WHERE id = 101;` → 1 | A's program remembers 1. |
| 3 | B | `BEGIN;` | Starts B's group. |
| 4 | B | `SELECT seats FROM course WHERE id = 101;` → 1 | B remembers 1 too. The damage is now set up. |
| 5 | A | `UPDATE course SET seats = 0 WHERE id = 101;` | A stores 1 − 1. |
| 6 | A | `INSERT INTO enrolment VALUES (101, 'Ana'); COMMIT;` | Ana has the seat. |
| 7 | B | `UPDATE course SET seats = 0 WHERE id = 101;` | B's 0 comes from the stale 1. |
| 8 | B | `INSERT INTO enrolment VALUES (101, 'Ben'); COMMIT;` | Ben gets the same seat. |

Check the damage:

```sql
SELECT seats FROM course WHERE id = 101;   -- 0
SELECT count(*) FROM enrolment;            -- 2
```

The seat count looks reasonable on its own. Only comparing it with the enrolments reveals the fault.

If B sends step 7 *before* A commits, PostgreSQL makes B wait. Only one transaction at a time may change a given row (mutual exclusion). After A commits, B still writes its fixed `0`, so the result is the same.

#### Worked example, part 2: one conditional UPDATE

Now let the database do the check and the arithmetic in one statement:

```sql
UPDATE course SET seats = seats - 1
WHERE id = 101 AND seats > 0
RETURNING seats;
```

| Step | Session | Action | Why |
| --- | --- | --- | --- |
| 1 | A | `BEGIN;` then the UPDATE → returns 0 | A has changed the row but not committed. |
| 2 | B | `BEGIN;` then the same UPDATE → **waits** | B cannot change the row while A's change is pending. |
| 3 | A | Insert Ana, `COMMIT;` | The new value, 0, is now committed. |
| 4 | B | Wakes and rechecks `seats > 0` against 0 → **no row updated** | B tests the newest committed row, not the old 1. |
| 5 | B | `ROLLBACK;` without inserting | No row returned means no seat was obtained. |

If A had rolled back at step 3, B would have found `seats = 1` and taken it.

Your program **must** check whether a row came back. Updating zero rows is not an error, so a program that ignores this would enrol Ben anyway.

#### Boundary: what `seats = seats - 1` alone does

| Form | Final `seats` | Students enrolled | Verdict |
| --- | --- | --- | --- |
| Read, then write a fixed number | 0 | 2 | Lost update |
| `SET seats = seats - 1`, no seat condition | −1 | 2 | Both subtractions count, but the course is oversold |
| Same, plus `AND seats > 0`, result checked | 0 | 1 | Correct |

So a single `UPDATE` preserves both changes, but it enforces your business rule only if you state the rule in it.

Two limits apply:

- The arithmetic must use the column of the row being updated, as in `seats - 1`. A value fetched separately, even by a subquery inside the same statement, can be stale.
- This fix works when the decision and the new value can be expressed in the `UPDATE` itself. If your program must read, think, and write later, you need other protection, covered later in this chapter.

#### Faded example: you finish it

> [!question] An administrator adds 5 seats while Ben enrols  
> Start with `seats = 1`.
>
> 1. Admin (A) reads `seats` → 1.
> 2. Ben (B) reads `seats` → 1.
> 3. B writes 0, records the enrolment, commits.
> 4. A writes ______ and commits.
>
> Fill in the blank. State the correct final value, then write A's replacement statement.

> [!check]- Answer & Why  
> A writes **6** (the old 1 plus 5). The correct value is $1 - 1 + 5 = 5$. Ben's subtraction has been erased, leaving one seat that does not exist.
>
> 
>
```sql
UPDATE course SET seats = seats + 5 WHERE id = 101;
```
>
> This adds 5 to whatever value is current when the row is changed. Ben's side needs the conditional `seats - 1` form too. Fixing only A is not enough: if A commits first and B then writes its fixed `0`, the 5 new seats vanish.

#### Misconception repair

**"`BEGIN` and `COMMIT` alone prevent lost updates."**  
The worked trace had both, and still sold one seat twice. They give you **atomicity**: your changes all take effect or none do. They do not by themselves keep other sessions out between your statements, at PostgreSQL's default settings.

**"Read-then-write in application code is as safe as one `UPDATE`."**  
The two look alike when you test with one user. With read-then-write, there is a gap in which another session can commit, and the value you send was fixed before the database could correct it. With `seats = seats - 1`, you send the *operation*, so PostgreSQL can apply it to the newest committed value.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> In both designs, B's `UPDATE` may have to wait for A. Why does waiting give a correct result with `seats = seats - 1 ... AND seats > 0`, but not with `seats = 0`?

> [!check]- Answer & Why  
> Waiting only delays B's write. It does not repair a decision B already made.
>
> With `seats = 0`, both the check and the arithmetic happened in B's program using the old value, so B writes the same number after waiting. With the conditional update, the check and the arithmetic run on the row inside the database. After A commits, B tests `seats > 0` against 0 and updates nothing.

> [!question] 2. Name each schedule  
> Each uses one item, `x`. Name the anomaly, or say there is none.
>
> a. `r2(x) w1(x) c1 r2(x) c2`  
> b. `w2(x) c2 r1(x) r1(x) c1`  
> c. `w2(x) r1(x) a2 c1`

> [!check]- Answer & Why  
> **a. Non-repeatable read.** T2 reads, T1 changes and commits, then T2 reads again. The numbers are swapped compared with the table, so go by the roles, not the labels.
>
> **b. None.** T2 committed before T1 read anything. Both of T1's reads see the same committed value, matching the serial order T2 then T1.
>
> **c. Dirty read.** T1 read T2's uncommitted write, and T2 then aborted.

> [!question] 3. New setting: a gift card  
> Card 7 has a balance of 60. Two shop tills each try to charge 40. The table is `card(id, balance)`.
>
> (a) Write a two-session timeline that lets both charges succeed. (b) Write a single statement that prevents this. (c) Say what each till receives and what the till's program must do.

> [!check]- Answer & Why  
> **(a)**
>
| Step | Till A | Till B |
| --- | --- | --- |
| 1 | `BEGIN;` and read balance → 60 |  |
| 2 |  | `BEGIN;` and read balance → 60 |
| 3 | write 20, `COMMIT;` |  |
| 4 |  | write 20, `COMMIT;` |
>
> Goods worth 80 are released, but the card drops by only 40. This is a lost update.
>
> **(b)**
>
> 
>
```sql
UPDATE card SET balance = balance - 40
WHERE id = 7 AND balance >= 40
RETURNING balance;
```
>
> **(c)** The till that updates first gets 20. The other waits if the first has not committed, then finds $20 \ge 40$ false and gets no row. Its program must decline the sale. The condition is `>= 40`, because `> 0` would allow the balance to fall to −20.

### Retention Anchors

**Core primitives**

| Name | One line | Spot it by asking |
| --- | --- | --- |
| Dirty read | Read uncommitted data | Could the value I read still be rolled back? |
| Non-repeatable read | Same row, two reads, different answers | Did someone commit a change between my reads? |
| Lost update | A write from a stale read erases another write | Did the row change between my read and my write? |

**Causal edges**

- Read, then decide in program code, then write → a gap → possible stale decision.
- Write the operation (`seats - 1`) → applied to the current row → both changes count.
- Put the rule in `WHERE` (`seats > 0`) → rechecked after waiting → no overselling.
- Zero rows updated → the action was refused → your program must stop.

**Boundary conditions**

- PostgreSQL does not allow dirty reads. It does allow non-repeatable reads and read-then-write lost updates at its default settings.
- `BEGIN`/`COMMIT` provides atomicity, which by itself does not prevent either of those two.
- The single-statement fix covers a decision and calculation made on the row being updated. Do not assume it covers more than that.
