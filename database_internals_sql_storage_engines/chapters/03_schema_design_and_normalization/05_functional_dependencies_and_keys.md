## Functional Dependencies and Keys

### Advance Organizer

In the last unit you saw that storing one fact in many rows causes update, insertion and deletion anomalies. This unit gives you a precise way to say **which facts repeat, and which columns identify a row**. The next unit uses both to judge table designs.

```text
redundancy and anomalies  →  [dependencies and keys]  →  rules for good table design
      (the symptom)              (the measuring tool)             (the repair)
```

Three refreshers:

- **Redundancy (ch03.it04):** a redundant fact is stored more than once, so the copies can disagree.
- **For-every questions (ch00.it03):** one counterexample disproves a "for every" claim, but a few agreeing examples do not prove it.
- **Keys (ch01.it01):** a candidate key is a smallest-possible set of columns (nothing in it can be removed) that identifies each row, and the primary key is the candidate key you choose.

Two pieces of notation:

- A **business rule** is a statement from the people who run the system about what is allowed, such as "each course code has one title".
- Curly braces mean a set of columns: `{student_id, course_id}` is those two columns together, in no particular order.

> [!question] Entry Prediction  
> A table holds these three rows.
>
| student_id | student_name | course_id | course_title | grade |
| --- | --- | --- | --- | --- |
| 1 | Ana | DB | Databases | 90 |
| 1 | Ana | OS | Operating Systems | 85 |
| 2 | Ben | DB | Databases | 78 |
>
> No grade repeats, so each grade picks out exactly one row. **Is `grade` a key?** Commit to yes or no, and write down one sentence of reasoning.

> [!check]- Answer & Why  
> **No.** Nothing stops another student from scoring 90 tomorrow. A key is a promise about **every row that could ever be legally stored**, not a description of the rows stored today. To find keys you must ask what the rules allow.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete rules

The registrar gives you three rules about the table above:

- **R1:** A student ID belongs to one student, who has one name. Two students may share a name.
- **R2:** A course code has one title. Two courses may share a title.
- **R3:** A student has at most one recorded grade per course.

Rephrase each rule as a test on **any two rows**:

| Rule | If two rows agree on... | ...they must agree on | Short form |
| --- | --- | --- | --- |
| R1 | `student_id` | `student_name` | student_id → student_name |
| R2 | `course_id` | `course_title` | course_id → course_title |
| R3 | `student_id` **and** `course_id` | `grade` | {student_id, course_id} → grade |

#### Step 2: A picture

```mermaid
flowchart LR
    S["student_id"] -->|R1| N["student_name"]
    C["course_id"] -->|R2| T["course_title"]
    S --> B(("both"))
    C --> B
    B -->|R3| G["grade"]
```

Read an arrow as "fixes the value of". The **both** node matters: R3 applies only when you know the student *and* the course.

#### Step 3: The abstract definition

A **functional dependency** $X \to Y$ (say "X determines Y") is a rule about two sets of columns, $X$ and $Y$:

$$
\forall\, t_1, t_2:\quad t_1[X] = t_2[X] \;\Rightarrow\; t_1[Y] = t_2[Y]
$$

In words: for every pair of rows $t_1$ and $t_2$ in any legal table, **if** they have the same values in $X$, **then** they have the same values in $Y$. "Legal" means the table obeys all the business rules.

Two consequences:

- A right side can be split. $X \to \{a, b\}$ says the same as $X \to a$ and $X \to b$.
- A left side **cannot** be split. $\{student\_id, course\_id\} \to grade$ does not give you $student\_id \to grade$, because one student has different grades in different courses.

#### Step 4: Run it. What can data tell you?

To search for a counterexample to $X \to Y$, group by $X$ and look for a group containing more than one $Y$. Run this in your disposable database with `psql`.

```sql
BEGIN;
CREATE TEMP TABLE enrolment (   -- TEMP: visible only to this session
  student_id int, student_name text,
  course_id text, course_title text, grade int
);
INSERT INTO enrolment VALUES
  (1, 'Ana', 'DB', 'Databases', 90),
  (1, 'Ana', 'OS', 'Operating Systems', 85),
  (2, 'Ben', 'DB', 'Databases', 78);

-- Query Q: any counterexample to student_name → student_id?
SELECT student_name FROM enrolment
GROUP BY student_name
HAVING COUNT(DISTINCT student_id) > 1;   -- counts different IDs per name

INSERT INTO enrolment VALUES (3, 'Ana', 'DB', 'Databases', 90);

-- Run query Q again
SELECT student_name FROM enrolment
GROUP BY student_name
HAVING COUNT(DISTINCT student_id) > 1;
ROLLBACK;
```

> [!question] Predict before running  
> What does query Q return the first time and the second time? Which other apparent pattern does the new row destroy?

> [!check]- Answer & Why  
> First time: **zero rows**. Second time: **one row, `Ana`**, because that name now has IDs 1 and 3. The new row also breaks `grade → student_id`, since grade 90 now belongs to two students.
>
> Zero rows meant only "no counterexample **yet**". One legal insert was enough to change the answer.

**The invariant:** sample data can **refute** a dependency but can never **establish** it. Dependencies come from business rules.

---

### First-Principles Mechanism & Misconceptions

#### Attribute closure: what follows from what you know

Suppose you know a row's `student_id` and nothing else. R1 fixes the name. No rule fixes anything more.

The **attribute closure** of a set of columns $X$, written $X^+$, is every column whose value is fixed by $X$ under the rules. (An *attribute* is a column.)

```text
closure(X, rules):
    known = X
    repeat:
        for each rule L → R:
            if every column of L is in known:
                add every column of R to known
    until a whole pass adds nothing
    return known
```

It always stops, because `known` only grows and the table has finitely many columns.

**Worked trace.** Use S = student_id, N = student_name, C = course_id, T = course_title, G = grade. Compute $\{S, C\}^+$.

| Action | Why it is allowed | `known` afterwards |
| --- | --- | --- |
| Start | You are given S and C | {S, C} |
| Apply R1: S → N | S is known | {S, C, N} |
| Apply R2: C → T | C is known | {S, C, N, T} |
| Apply R3: {S, C} → G | **Both** S and C are known | {S, C, N, T, G} |
| Another pass | Nothing new, so stop | all five columns |

#### Why closure gives exactly the right answer

**Everything it adds is truly forced.** Take two rows that agree on $X$. Each rule that fires makes them agree on more columns.

**Everything it leaves out is truly not forced.** Here $\{S\}^+ = \{S, N\}$. Build two rows that are equal inside the closure and different outside it (0 and 1 are stand-in values):

|  | S | N | C | T | G |
| --- | --- | --- | --- | --- | --- |
| row 1 | 0 | 0 | 0 | 0 | 0 |
| row 2 | 0 | 0 | 1 | 1 | 1 |

All rules hold. R1 is satisfied because the rows agree on S and N. R2 and R3 do not apply because the rows differ on C. So this table is legal, yet the rows share S and differ on C, T and G. Therefore S determines none of those three.

The same construction works for any rules: a rule whose left side lies inside the closure has already had its right side added.

#### Keys from dependencies

- A **superkey** is a set of columns whose closure is **all** the columns.
- A **candidate key** is a superkey from which no column can be removed without losing that property. It is called *minimal*.

Checking one removal at a time is enough. Adding columns never shrinks a closure, so if any smaller subset worked, some "remove just one" set containing it would work too.

To find **all** candidate keys:

1. **Sort the columns.** A column on no rule's right side **must** be in every key, because no rule can produce it. A column that appears on right sides but never on a left side is in **no** candidate key: other columns produce it, and nothing needs it as input. The rest are **maybe**.
2. **Compute the closure of the must columns.** If it is everything, that set is the only candidate key.
3. **Otherwise add maybe columns,** one at a time, then two, and so on. Skip any set that already contains a key you found. Finish when there is nothing left to test.

#### Worked Example 1: one composite key

For enrolment, S and C are on no right side, so both are **must** columns. N, T and G are only on right sides, so they are in no key. We showed $\{S, C\}^+$ is everything. The only candidate key is **{S, C}**. ("Composite" means more than one column.)

#### Worked Example 2: two keys

Table `staff(emp_id E, email M, name N, dept D, floor F)` has these rules:

- **R1:** D → F (each department is on one floor)
- **R2:** E → {M, N, D} (each employee number has one email, name and department)
- **R3:** M → E (no two employees share an email)

**Sort:** every column is on some right side, so there are no must columns. N and F are never on a left side, so they are out. The maybe columns are E, M and D.

**Test single columns:**

| Set | Pass 1 | Pass 2 | Pass 3 | Verdict |
| --- | --- | --- | --- | --- |
| {E} | R1 waits (no D yet). R2 adds M, N, D | R1 adds F | nothing new | all columns, so **key** |
| {M} | R3 adds E | R2 adds N, D | R1 adds F (a further pass adds nothing) | all columns, so **key** |
| {D} | R1 adds F | nothing new | not needed | only {D, F}, not a key |

R1 is listed first on purpose. It could not fire until a later rule supplied D, which is why the algorithm **repeats passes**.

**Test pairs:** every pair from {E, M, D} contains E or M, so all are skipped. The candidate keys are **{E}** and **{M}**.

Notice also that D → F has a left side that is **not** a key. Twenty Sales employees would mean the Sales floor is stored twenty times, which is the redundancy from last unit.

#### Faded Example: you finish it

Table `tutoring(student S, subject J, tutor T)`:

| student | subject | tutor |
| --- | --- | --- |
| Ana | Math | Cruz |
| Ana | Physics | Diaz |
| Ben | Math | Cruz |

- **A:** {S, J} → T (a student has one tutor per subject)
- **B:** T → J (each tutor teaches only one subject)

Step 1 is done for you: S is a **must** column. J and T are **maybe** columns.

> [!question] Faded step 2  
> Compute $\{S\}^+$. Are you finished?

> [!check]- Answer & Why  
> $\{S\}^+ = \{S\}$. Rule A needs J as well as S, and rule B needs T. S alone is not a superkey, so you must go to step 3.

> [!question] Faded step 3  
> Add one maybe column at a time. Show each closure, then list all candidate keys.

> [!check]- Answer & Why
>
> - $\{S, J\}^+$: A adds T, giving {S, J, T}. This is a key.
> - $\{S, T\}^+$: B adds J, giving {S, T, J}. This is also a key.
>
> Removing a column from either one leaves a non-superkey: $\{S\}^+ = \{S\}$, $\{J\}^+ = \{J\}$, $\{T\}^+ = \{T, J\}$. The candidate keys are **{student, subject}** and **{student, tutor}**. They overlap in `student`, which is allowed.

#### Misconception 1: "If A determines B, then B determines A"

> [!question] Predict  
> R1 says `student_id → student_name`. Does it follow that `student_name → student_id`?

> [!check]- Answer & Why  
> **Refute:** rows `(1, 'Ana')` and `(3, 'Ana')` obey R1, agree on the name and differ on the ID. That is a legal counterexample.
>
> **Repair:** an arrow is one-way. The reverse direction needs its own business rule.

This connects to the relationship counts (cardinality) you already know:

| Relationship between A and B | Dependencies guaranteed |
| --- | --- |
| 1:1 (employee number and email) | A → B and B → A |
| N:1 (many students, one name each) | A → B only |
| M:N (students and courses) | neither |

#### Misconception 2: "A table has exactly one candidate key"

> [!question] Predict  
> `staff` declares `emp_id` as its primary key. Does that mean `email` is not a key?

> [!check]- Answer & Why  
> **Refute:** $\{M\}^+$ is every column and nothing can be removed from {M}. So `email` is a candidate key too.
>
> **Repair:** a table can have **several** candidate keys and has at most one declared **primary** key. Declare the others too, or PostgreSQL will happily accept duplicate emails:
>
> 
>
```sql
CREATE TEMP TABLE staff (
  emp_id int  PRIMARY KEY,
  email  text NOT NULL UNIQUE,
  name   text NOT NULL,
  dept   text NOT NULL,
  floor  int  NOT NULL
);
```

#### Boundary conditions

| Situation | What happens to the model |
| --- | --- |
| A business rule changes (say, names must now be unique) | Dependencies and keys change. Recompute them. |
| You forgot to write down a rule | Closures come out too small, so you may report keys that are too large or miss some keys. |
| The rule holds only "at a time" | If you start keeping name history, `student_id → student_name` stops holding in that history table. |
| Columns can be NULL | The definition above assumes no missing values. By default PostgreSQL `UNIQUE` allows several rows with NULL, so declare key columns `NOT NULL`. |
| The rule is not an "agree, then agree" rule | "A student takes at most five courses" and "grade is 0 to 100" cannot be written as functional dependencies. |

---

### Contrasting Cases

| Case | Rules in brief | Candidate keys | What to notice |
| --- | --- | --- | --- |
| Enrolment | S → N, C → T, {S,C} → G | {S, C} | One key, made of two columns |
| Staff | E ↔ M (both directions), E → N, D; D → F | {E}, {M} | Two separate one-column keys |
| Tutoring | {S,J} → T, T → J | {S,J}, {S,T} | Two keys that share a column |
| **Non-example:** `{emp_id, name}` | $\{E, N\}^+$ is everything | none | A superkey but **not** a candidate key, because `name` can be removed |
| **Non-example:** `grade` in three sample rows | No rule with G on the left | none | Unique today by coincidence |

*Minimal* does not mean "fewest columns in the table's keys". A table could have a one-column key and a two-column key, and both are candidate keys if neither has a removable column.

---

### Exit Check (Unassisted Production)

Write your answers before opening any key.

> [!question] 1. Mechanism recall  
> From memory, write the closure procedure. Then explain why a column outside $X^+$ is **not** determined by $X$.

> [!check]- Answer & Why  
> Start with `known = X`. Whenever a rule's whole left side is in `known`, add its right side. Repeat until a full pass adds nothing.
>
> For a column outside $X^+$, build two rows that agree on exactly the columns in $X^+$ and differ everywhere else. Every rule holds, since a rule whose left side is inside $X^+$ has its right side inside too. The rows agree on $X$ and differ on that column, so this is a legal counterexample.

> [!question] 2. Discrimination  
> `reading(sensor_id, room, reading_time, temp)`
>
| sensor_id | room | reading_time | temp |
| --- | --- | --- | --- |
| 7 | Lab | 09:00 | 21 |
| 8 | Lab | 09:00 | 22 |
| 7 | Lab | 10:00 | 21 |
>
> Mark each as **refuted** or **not refuted**: (a) sensor_id → room, (b) room → sensor_id, (c) sensor_id → temp, (d) temp → sensor_id. Which are **established**?

> [!check]- Answer & Why
>
> - (a) **Not refuted.** Both rows for sensor 7 say Lab.
> - (b) **Refuted.** Lab goes with sensors 7 and 8.
> - (c) **Not refuted**, though you should doubt it, because temperatures change.
> - (d) **Not refuted**, though it is surely accidental.
>
> **None is established.** You would need to ask, for example, "Can a sensor ever be moved to another room?"

> [!question] 3. Novel transfer  
> `talk(talk_id, title, speaker, room, time_slot)` stores a one-day conference with fixed time slots.
>
> - Each talk has one title, one speaker, one room and one time slot.
> - A room holds at most one talk per time slot.
> - A speaker gives at most one talk per time slot.
> - Titles may repeat.
>
> Write the dependencies, find **all** candidate keys showing your closures, and write the SQL constraints that declare them.

> [!check]- Answer & Why  
> Use K = talk_id, H = title, P = speaker, R = room, L = time_slot.
>
> **Dependencies:** K → {H, P, R, L}, {R, L} → K, {P, L} → K.
>
> **Sort:** there are no must columns. H is never on a left side, so it is out. K, P, R and L are maybe columns.
>
> **Singles:** $\{K\}^+$ is everything, so {K} is a key. {P}, {R} and {L} each determine only themselves.
>
> **Pairs without K:** $\{R, L\}^+$ reaches K and then everything, so it is a key. $\{P, L\}^+$ does the same. $\{P, R\}^+ = \{P, R\}$, so it is not.
>
> **Larger sets:** {P, R, L} already contains a key. You are done.
>
> **Three candidate keys:** {talk_id}, {room, time_slot}, {speaker, time_slot}.
>
> 
>
```sql
PRIMARY KEY (talk_id),
UNIQUE (room, time_slot),
UNIQUE (speaker, time_slot)
-- and declare every column NOT NULL
```
>
> Boundary: this works because slots are fixed labels. If talks had arbitrary start and end times, "no overlap" would not be a functional dependency.

> [!question] 4. Spiral link to keys (ch01) and anomalies (ch03.it04)  
> The `enrolment` table declares `PRIMARY KEY (student_id, course_id)`. Does this enforce `student_id → student_name`? Give two rows to justify your answer, and name the problem that can result.

> [!check]- Answer & Why  
> **No.** The rows `(1, 'Ana', 'DB', 'Databases', 90)` and `(1, 'Anna', 'OS', 'Operating Systems', 85)` have different key pairs, so PostgreSQL accepts both. One student now has two names.
>
> The key enforces only that no two rows share the **pair**. Because `student_id` alone is not a key, the name is repeated across rows, and changing only some copies is an **update anomaly**.

---

### Retention Anchors

**Primitives**

- $X \to Y$: rows that agree on X must agree on Y.
- $X^+$: everything fixed by X.
- Superkey: $X^+$ is all columns. Candidate key: a superkey with nothing removable.

**Causal chain**

- Business rules → dependencies → closures → all candidate keys → `PRIMARY KEY` and `UNIQUE` declarations.
- Rule with a non-key left side → the same fact in many rows → possible anomalies.

**Refuted**

- "A → B gives B → A." Arrows are one-way.
- "Each table has one candidate key." There can be several, including overlapping ones.
- "The data shows it, so it is a rule." Data can only refute.
