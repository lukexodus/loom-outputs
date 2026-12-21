## BCNF and Lossless Decomposition

### Advance Organizer

**Goal.** Given a table and its rules, you will split it safely, prove that the split invents no rows, and say which rules the database can still enforce with keys.

**What you already have**

- **ch03.it06 (1NF to 3NF):** 3NF removes the partial and transitive dependencies you studied, so that facts about non-key columns are not stored repeatedly.
- **ch01.it04 (joins):** a join is a Cartesian product followed by a filter that keeps the matching pairs.

**When this procedure applies.** Use it when a column set determines other columns but does not identify a whole row, so the same fact gets stored again and again.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Superkey | Any column set that identifies a row (a candidate key, possibly with extra columns) |
| Prime column | A column that belongs to at least one candidate key |
| Trivial dependency | One that is automatically true, such as $\{a, b\} \to a$ |
| Decomposition | Replacing one table with smaller projections of it |
| Natural join | A join that matches the shared columns and keeps one copy of each |

**The table for this unit:** `Teaching(student, course, instructor)`

| student | course | instructor |
| --- | --- | --- |
| Ana | Databases | Ito |
| Ben | Databases | Cruz |
| Cara | Databases | Ito |
| Ana | Networks | Reyes |

It obeys two rules:

1. A student has one instructor per course: $\{student, course\} \to instructor$.
2. An instructor teaches only one course: $instructor \to course$.

> [!question] Entry Prediction  
> Someone splits the table into `(student, course)` and `(course, instructor)`, then joins them on `course`. How many rows come back: fewer than 4, exactly 4, or more than 4?

> [!check]- Answer & Why  
> **More than 4: you get 7.** Each Databases student matches *both* Databases instructors. The join has no way to know which instructor belonged to which student, because that pairing was not stored in either piece.

### Conceptual Why + Worked Example

#### Step 1: Find the keys

- $\{student, course\}^+$ contains all three columns (rule 1).
- $\{student, instructor\}^+$ also contains all three (rule 2 supplies `course`).
- Neither set can drop a column, so both are candidate keys.

Every column is therefore prime, so the table **passes 3NF**.

Yet "Ito teaches Databases" appears twice (Ana's row and Cara's row). If only one copy is updated, rule 2 is broken.

#### Step 2: Apply the stricter rule

**Boyce–Codd normal form (BCNF):** for every nontrivial dependency $X \to Y$ that holds in a table, $X$ is a superkey of that table.

In $instructor \to course$, the closure $instructor^+ = \{instructor, course\}$ lacks `student`. So `instructor` is not a superkey, and the table **fails BCNF**.

| Question about a nontrivial $X \to A$ | 3NF | BCNF |
| --- | --- | --- |
| Allowed if $X$ is a superkey? | Yes | Yes |
| Allowed if $A$ is merely prime? | **Yes** | **No** |
| Does `Teaching` pass? | Yes | No |

So 3NF and BCNF are not two names for one rule. BCNF drops the "prime column" exception.

#### Step 3: Split on the offending dependency

To split table $R$ on a violating $X \to Y$:

- $R_1 = X^+$ (limited to the columns of $R$): the fact gets its own table.
- $R_2 = X \cup (R - X^+)$: everything else, keeping $X$ as the link.

Here $X = instructor$:

```mermaid
flowchart TD
  R["Teaching: student, course, instructor"]
  R --> T["Teaches: instructor, course<br/>key: instructor"]
  R --> U["Tutors: student, instructor<br/>key: student + instructor"]
  T --> J["Shared column: instructor<br/>It is a key of Teaches"]
  U --> J
  J --> L["Join is lossless"]
  R -.-> D["Rule: student + course determines instructor<br/>No single new table holds all three columns"]
```

`Teaches` holds (Ito, Databases), (Cruz, Databases), (Reyes, Networks). `Tutors` holds (Ana, Ito), (Ben, Cruz), (Cara, Ito), (Ana, Reyes). Both pieces are in BCNF.

#### Step 4: Run the lossless-join test

A split is **lossless** if, for every set of rows obeying the rules, joining the pieces returns exactly the original rows.

**Lossless-join test** for a split of $R$ into two pieces $R_1$ and $R_2$ that together contain all its columns: with $S = R_1 \cap R_2$ (the shared columns), the split is lossless exactly when

$$
S^+ \supseteq R_1 \quad \text{or} \quad S^+ \supseteq R_2
$$

(This assumes the rules are all functional dependencies.) In words, the shared columns must be a superkey of at least one piece. Then each row on the other side finds at most one partner, so the join cannot fan out.

**Compare the two splits** as product, then filter:

|  | Split on `course` | Split on `instructor` |
| --- | --- | --- |
| Pieces | 4 rows and 3 rows | 4 rows and 3 rows |
| Product | 12 pairs | 12 pairs |
| After the filter | 7 rows | 4 rows |
| $S^+$ | $\{course\}$ | $\{instructor, course\}$ |
| Verdict | **Lossy** | **Lossless** |

The 3 extra rows are **spurious tuples**: (Ana, Databases, Cruz), (Ben, Databases, Ito) and (Cara, Databases, Cruz). "Lossy" means you lost *information* about which rows were true, even though the row count went up.

#### Step 5: Check dependency preservation

A split has **dependency preservation** when the rules that can be checked inside individual pieces together imply all the original rules.

To test one rule $X \to Y$:

1. Start with $Z = X$.
2. For each piece $R_i$, add $(Z \cap R_i)^+ \cap R_i$ to $Z$.
3. Repeat until $Z$ stops growing. The rule is preserved exactly when $Y \subseteq Z$.

| Rule | Start | What the pieces add | Preserved? |
| --- | --- | --- | --- |
| $instructor \to course$ | {instructor} | `Teaches` adds course | Yes |
| $\{student, course\} \to instructor$ | {student, course} | Nothing | **No** |

#### Step 6: See the lost rule fail

Save this as `bcnf.sql` and run `psql -d your_disposable_db -f bcnf.sql`:

```sql
BEGIN;
CREATE TABLE teaches (
  instructor text PRIMARY KEY,          -- enforces instructor -> course
  course     text NOT NULL
);
CREATE TABLE tutors (
  student    text,
  instructor text REFERENCES teaches,
  PRIMARY KEY (student, instructor)     -- cannot see the course
);
INSERT INTO teaches VALUES
  ('Ito','Databases'), ('Cruz','Databases'), ('Reyes','Networks');
INSERT INTO tutors VALUES
  ('Ana','Ito'), ('Ben','Cruz'), ('Cara','Ito'), ('Ana','Reyes');

INSERT INTO tutors VALUES ('Ana','Cruz');   -- accepted!

SELECT student, course, count(*) AS n
FROM tutors JOIN teaches USING (instructor)
GROUP BY student, course
HAVING count(*) > 1;
ROLLBACK;                                   -- leaves nothing behind
```

**Output** (the final query):

```
 student |  course   | n
---------+-----------+---
 Ana     | Databases | 2
(1 row)
```

Ana now has two Databases instructors. Each table satisfies its own constraints, but the combined data breaks rule 1.

### Faded Example

`Delivery(parcel, driver, van)` has these rules: $parcel \to driver$ and $driver \to van$.

| parcel | driver | van |
| --- | --- | --- |
| P1 | Dee | V7 |
| P2 | Dee | V7 |
| P3 | Eli | V9 |

> [!question] Fill in the blanks
>
> 1. $parcel^+ =$ ____, so the candidate key is ____.
> 2. The BCNF violation is ____ because ____.
> 3. The pieces are $R_1 =$ ____ and $R_2 =$ ____.
> 4. The shared column is ____. The split is lossless because ____.
> 5. Is each rule preserved? ____
> 6. A different split, `(parcel, van)` and `(driver, van)`, returns exactly 3 rows when joined on this data. Is it lossless? Test by adding the legal row (P4, Fay, V7). ____

> [!check]- Answer & Why
>
> 1. {parcel, driver, van}, so the key is `parcel`. It reaches `van` through `driver`.
> 2. $driver \to van$, because `driver` is not a superkey. `van` is also not prime, so this table fails 3NF too.
> 3. $R_1 = (driver, van)$ and $R_2 = (parcel, driver)$.
> 4. `driver`. It is a key of $R_1$, so each parcel row matches at most one van.
> 5. Both are preserved: each rule fits inside one piece. **A BCNF split can lose a rule, but it does not always.**
> 6. **No.** With P4 added, the join returns 7 rows instead of 4. P1, P2 and P4 each match both Dee and Fay. The shared column `van` determines neither piece. The 3-row sample passed only because no two drivers happened to share a van.

### Boundary Conditions & Failure Modes

**BCNF versus local enforcement.** A table can always be decomposed losslessly into BCNF, but sometimes no BCNF decomposition preserves every dependency. A 3NF decomposition can always be chosen to be both lossless and dependency-preserving. Not every careless 3NF split has those properties, so still run both tests.

For `Teaching` you have a real choice:

| Design | Gain | Cost |
| --- | --- | --- |
| Keep the 3NF table, key `(student, course)` | A key enforces rule 1 | Rule 2 is not enforced by a key; its fact repeats |
| Use the BCNF pair | A key enforces rule 2; no repetition from it | Rule 1 needs a check spanning both tables, which a key or `CHECK` cannot express |

**Other ways the procedure goes wrong**

- **Trusting sample rows.** One spurious tuple from legal data proves a split lossy. A clean sample proves nothing. Use the closure test.
- **Inventing rules from data.** Dependencies come from what the data *means*. If instructors may later teach two courses, rule 2 is false and the lossless argument collapses.
- **Checking only the listed rules.** With $a \to b$ and $b \to c$, a piece `(a, c)` still obeys $a \to c$. Compute closures under the original rules, then keep the columns in the piece.
- **Assuming preservation needs one table per rule.** A rule is also preserved if other checkable rules imply it. Run the algorithm in Step 5.
- **NULL in a shared column.** The theory above assumes no missing values. A NULL never satisfies an equality join, so rows disappear. Declare linking columns `NOT NULL`.
- **Splitting once and stopping.** Test each piece again, and split until every piece is in BCNF.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem  
> `Work(emp, dept, floor, project)` has $emp \to dept$ and $dept \to floor$. An employee may work on many projects.
>
> (a) Find the candidate key. (b) Decompose into BCNF. (c) Justify each split as lossless. (d) State whether both rules are preserved.

> [!check]- Answer & Why  
> **(a)** $\{emp, project\}$. Its closure covers all columns, and neither column alone does.
>
> **(b)** $emp^+ = \{emp, dept, floor\}$, and `emp` is not a superkey of `Work`. Split into `(emp, dept, floor)` and `(emp, project)`. The first piece still violates BCNF through $dept \to floor$, so split it into `(dept, floor)` and `(emp, dept)`.
>
> **Result:** `(dept, floor)`, `(emp, dept)`, `(emp, project)`.
>
> **(c)** First split: the shared column `emp` determines all of `(emp, dept, floor)`. Second split: the shared column `dept` determines all of `(dept, floor)`.
>
> **(d)** Yes. Each rule sits inside one piece, so a key can enforce it.

> [!question] Transfer: the court booking  
> `Booking(court, start_time, rate)` has $\{court, start\_time\} \to rate$ (no double booking) and $rate \to court$ (each rate belongs to one court).
>
> A teammate says: "Split into `(rate, court)` and `(rate, start_time)`. The join restores everything, so nothing is lost." Evaluate the claim, give concrete rows if it fails, and recommend a design when preventing double booking matters most.

> [!check]- Answer & Why  
> **Half right.** The split is lossless, because the shared column `rate` determines `court`. It does **not** preserve $\{court, start\_time\} \to rate$: neither piece holds all three columns, and the closure algorithm adds nothing.
>
> **Counterexample.** Store (Saver, Court 1) and (Standard, Court 1). Then insert (Saver, 09:00) and (Standard, 09:00). A key on `(rate, start_time)` accepts both, yet the join shows Court 1 booked twice at 09:00.
>
> **Recommendation.** Keep the single table with `PRIMARY KEY (court, start_time)`. It is in 3NF, since every column is prime, and the key blocks double booking. State the price: $rate \to court$ is stored repeatedly and no key on this table enforces it.
>
> **Why:** "Can I rebuild the rows?" and "Can I still reject bad rows?" are separate tests.

### Retention Anchors

**Decision triggers**

- A determinant that is not a superkey means BCNF is violated.
- Before accepting any split, ask: "What do the shared columns determine?"
- After a lossless split, ask: "Which table's key now enforces each rule?"

**Invariants**

- **Lossless:** the shared columns are a superkey of one side (two-way split, dependency rules).
- **Preserved:** the checks possible within the pieces imply every original rule.
- **BCNF:** every nontrivial determinant is a superkey.

**Error traps**

| Trap | Correction |
| --- | --- |
| "A join restores any split" | A bad split returns extra, false rows |
| "3NF is the same as BCNF" | 3NF permits a non-superkey determinant when the target is prime |
| "Lossless means all rules survive" | Lossless and dependency preservation are tested separately |
| "My sample joined correctly" | Samples can disprove a split, never prove it |

**Next Steps:** carry both tests into the chapter's design capstone (ch03.it08). For every split you propose, write down the shared columns, their closure, and where each rule is enforced.
