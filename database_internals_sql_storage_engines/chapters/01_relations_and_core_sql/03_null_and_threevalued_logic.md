## NULL and Three-Valued Logic

### Advance Organizer

In the last unit you learned that selection $\sigma$ keeps the rows of a relation for which a predicate is true, and projection $\pi$ chooses columns. In `SELECT … WHERE …`, the `WHERE` part is $\sigma$ and the `SELECT` list is $\pi$. Until now every predicate had exactly two possible answers: true or false.

Real tables have blanks. A student was absent from the exam. A phone number was never collected. SQL needs a way to say "there is no value here" without inventing a fake one like `0` or `-1`, which would silently corrupt later arithmetic and comparisons.

This unit introduces that mechanism and the third truth value it forces on us. Later units, and eventually the storage chapters, assume you can hand-evaluate predicates over rows with blanks.

**Default assumption:** you have a disposable PostgreSQL database named `scratch` that you can wipe and rebuild at will.

### Entry Prediction

Here is a tiny table. Cy's score cell is blank, meaning the exam has not been marked.

| student | score |
| --- | --- |
| Ana | 50 |
| Ben | 70 |
| Cy | *(blank)* |
| Dee | 30 |

> [!question] Entry Prediction  
> Without reading further, which students does `SELECT student FROM exam WHERE score <> 50;` return? (`<>` means "not equal".) Commit to a list: Ben and Dee, or Ben, Cy and Dee?

> [!check]- Answer & Why  
> Only **Ben and Dee**. Cy is silently missing, which surprises almost everyone. The reason is that `NULL <> 50` is neither true nor false, and `WHERE` keeps only rows whose predicate is true. The rest of this unit builds that machinery.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a paper gradebook

Look at Cy's blank cell and ask: "Is Cy's score equal to 50?" The honest answer is neither yes nor no. It is **"I can't tell, because there is no score yet."** Answering "no" would claim knowledge you lack. Answering "yes" would be absurd.

SQL encodes the blank cell as **NULL**: a marker meaning "the value is missing or unknown". It is not a number and not an empty string. NULL is not the same thing as zero either. A student who scored 0 took the exam, and one with NULL did not.

NULL spreads through arithmetic. `score + 10` is NULL for Cy, because an unknown plus 10 is still unknown.

#### Representational: three truth values

A comparison involving NULL gives the answer **UNKNOWN**, a third truth value next to TRUE and FALSE. (Technically PostgreSQL displays UNKNOWN as a NULL boolean, which is why psql prints a blank-looking cell for it.)

Here is how the connectives you already know (AND, OR, NOT) extend. Read "U" as UNKNOWN.

| `a` | `b` | `a AND b` | `a OR b` |
| --- | --- | --- | --- |
| T | U | **U** | **T** |
| F | U | **F** | **U** |
| U | U | **U** | **U** |

| `a` | `NOT a` |
| --- | --- |
| T | F |
| F | T |
| U | **U** |

#### Abstract: one rule and one memory device

**Rule:** `WHERE` evaluates the predicate on every row and keeps a row **only if the result is TRUE**. FALSE and UNKNOWN are both discarded.

**Memory device:** score the values F = 0, U = ½, T = 1. Then AND is the minimum, OR is the maximum, and NOT is $1 - x$:

$$
a \text{ AND } b = \min(a,b), \qquad a \text{ OR } b = \max(a,b), \qquad \text{NOT } a = 1 - a
$$

Check one cell: NOT U $= 1 - \tfrac12 = \tfrac12 =$ U ✓. This is a mnemonic for the tables, not how the engine computes them.

```mermaid
flowchart LR
  R["One row of the table"] --> P{"Evaluate the WHERE predicate"}
  P -->|TRUE| K["Row kept in the result"]
  P -->|FALSE| D["Row discarded"]
  P -->|UNKNOWN| D
```

#### Run it yourself

Save this as `nulls.sql` and run `psql -d scratch -f nulls.sql`. The `DROP` line makes it resettable, and `\pset null` makes NULL visible.

```sql
\pset null '(null)'
DROP TABLE IF EXISTS exam;
CREATE TABLE exam (student text PRIMARY KEY, score integer);
INSERT INTO exam VALUES
  ('Ana', 50), ('Ben', 70), ('Cy', NULL), ('Dee', 30), ('Eli', NULL);

SELECT student, score <> 50 AS differs FROM exam;
SELECT student FROM exam WHERE score <> 50;
SELECT NULL = NULL AS same, score + 10 AS bumped FROM exam;
```

(Eli is a second NULL row, which we will need shortly.)

### First-Principles Mechanism & Misconceptions

#### Worked example: tracing a compound predicate

Predicate: `score >= 40 AND student <> 'Ben'`. For each row, evaluate each side, then combine.

| student | `score >= 40` | `student <> 'Ben'` | AND | kept? |
| --- | --- | --- | --- | --- |
| Ana | T | T | T | yes |
| Ben | T | F | F | no |
| Cy | U (NULL ≥ 40) | T | U | no |
| Dee | F | T | F | no |
| Eli | U | T | U | no |

**Why Cy is dropped:** the AND needs both sides true. One side is unknown, so we cannot promise it is true. The row is not provably a match, so it does not appear. Result: **Ana**.

#### Faded example 1

Predicate: `score >= 40 OR student = 'Dee'`. The `score >= 40` column is the same as above. Fill in the rest yourself.

> [!question] Faded Step  
> For each of Ana, Ben, Cy, Dee, Eli: give `student = 'Dee'`, the OR value, and whether the row is kept. Which rows come back?

> [!check]- Answer & Why  
> `student = 'Dee'` is F, F, F, T, F. The OR values are Ana T, Ben T, Cy **U** (U OR F), Dee **T** (F OR T), Eli **U**. Kept: **Ana, Ben, Dee**. Dee is kept because OR needs only one true side, so Dee's definite TRUE decides the row. Cy and Eli have no definite TRUE and stay unknown.

#### Faded example 2: UNKNOWN does not always survive

> [!question] Faded Step  
> Evaluate `NOT (score > 40 AND student = 'Cy')` for Cy and for Eli. Do both rows come back?

> [!check]- Answer & Why  
> Cy: `score > 40` is U and `student = 'Cy'` is T, so U AND T = U, and NOT U = U. Cy is **dropped**.  
> Eli: `score > 40` is U and `student = 'Cy'` is F, so U AND F = **F**, and NOT F = T. Eli is **kept**.  
> Eli's NULL is irrelevant because the other side is definitely false, and AND with a definite FALSE is FALSE whatever the unknown side turns out to be. The whole result is Ana, Ben, Dee, Eli.

#### Misconception 1: `NULL = NULL` is true

> [!question] Predict  
> Cy and Eli both have NULL scores. What does `WHERE score = score` return?

> [!check]- Answer & Why (Refute)  
> It returns **Ana, Ben, Dee**, not Cy or Eli. `NULL = NULL` asks "is this unknown value equal to that unknown value?", and the honest answer is UNKNOWN. Two missing values might be equal or might not. Even a cell compared with *itself* is unknown.

**Repair:** to ask "is the value missing?", use the dedicated test `score IS NULL`. It is never UNKNOWN: it returns TRUE or FALSE for every row. Its opposite is `score IS NOT NULL`. So `WHERE score IS NULL` returns **Cy and Eli**. Writing `score = NULL` is a trap that always yields UNKNOWN and therefore an empty result.

#### Misconception 2: `WHERE score <> 50` returns the NULL rows

> [!question] Predict  
> A teacher says: "`score <> 50` means everyone who didn't score 50, so it must include students with no score." Using the tables above, is she right?

> [!check]- Answer & Why (Refute)  
> No. Cy and Eli give `NULL <> 50` = UNKNOWN, so they are dropped. Both `score <> 50` and `NOT (score = 50)` return only Ben and Dee. Negating UNKNOWN gives UNKNOWN again, so there is no way to turn it into TRUE by flipping the predicate.

**Repair:** decide explicitly what you want for the blanks.

- Include them with `score <> 50 OR score IS NULL`, which returns Ben, Cy, Dee and Eli. The `IS NULL` side is a definite TRUE for blank rows, so OR rescues them.
- Or substitute a fallback with **`COALESCE`**: `COALESCE(x, y)` returns the first of its arguments that is not NULL. So `COALESCE(score, 0) <> 50` treats a missing score as 0 and returns the same four rows.

Be careful with `COALESCE`. Replacing blanks with 0 is a **modeling decision**: `COALESCE(score, 0) >= 40` now treats "not yet marked" the same as "scored zero".

#### Boundary conditions: when this model stops applying

The tables above govern **comparisons and `WHERE`**. A different question is "are these two rows duplicates of each other?", which cannot have an UNKNOWN answer, so SQL answers it with a separate "not distinct" comparison. Try:

```sql
SELECT DISTINCT score FROM exam;
```

`DISTINCT` removes duplicate rows from the result (the set-versus-bag idea from earlier). It returns four rows: 50, 70, 30 and **one** NULL. Cy's and Eli's NULLs count as duplicates of each other, even though `NULL = NULL` is not true. Without `ORDER BY` the row order is unspecified.

Later units will show that `GROUP BY` and the set operations behave the same way. They follow the same "treat NULLs as duplicates" convention. Only comparisons in predicates produce UNKNOWN.

### Contrasting Cases

Data: Ana 50, Ben 70, Cy NULL, Dee 30, Eli NULL.

| Predicate | Cy's value | Rows returned | Verdict |
| --- | --- | --- | --- |
| `score = 50` | U | Ana | Case: ordinary equality |
| `score <> 50` | U | Ben, Dee | Case: blanks vanish |
| `NOT (score = 50)` | U | Ben, Dee | Case: negation does not rescue them |
| `score IS NULL` | T | Cy, Eli | Case: the correct blank test |
| `score <> 50 OR score IS NULL` | T | Ben, Cy, Dee, Eli | Case: blanks included on purpose |
| `COALESCE(score, 0) <> 50` | T | Ben, Cy, Dee, Eli | Case: fallback value substituted |
| `score = NULL` | **U for every row** | *(nothing)* | **Non-example:** looks like a blank test but never matches |

What the cases share: a row survives only when its predicate is TRUE. What differs: `IS NULL` and `COALESCE` are the only ways to turn a missing value into a definite answer. The non-example fails because `=` is a comparison, and comparisons with NULL are always UNKNOWN.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the three truth values, say which ones `WHERE` keeps, and say what `NULL = NULL` evaluates to. How do you correctly ask whether a value is missing?

> [!check]- Answer & Why  
> TRUE, FALSE and UNKNOWN. `WHERE` keeps only TRUE. `NULL = NULL` is UNKNOWN, because two unknown values may or may not be equal. Use `IS NULL` (or `IS NOT NULL`), which always returns TRUE or FALSE.

> [!question] 2. Discrimination  
> Which of these return Cy? (a) `score = NULL` (b) `score IS NULL` (c) `score <> 50` (d) `COALESCE(score, 50) = 50`

> [!check]- Answer & Why  
> **(b) and (d).** (a) is always UNKNOWN. (c) gives UNKNOWN for Cy. (b) is TRUE for Cy. In (d), `COALESCE(NULL, 50)` is 50, so the comparison is TRUE. It also returns Ana (50) and Eli.

> [!question] 3. Novel transfer  
> Hand-evaluate `WHERE NOT (score >= 40 OR student = 'Eli')` over all five rows. Which rows are returned?

> [!check]- Answer & Why  
> Ana: T OR F = T, NOT → F, dropped. Ben: same, dropped. Cy: U OR F = U, NOT U = U, dropped. Dee: F OR F = F, NOT → **T**, kept. Eli: U OR T = **T** (a definite TRUE decides OR), NOT → F, dropped. Result: **Dee** only.

> [!question] 4. Novel transfer (repair a query)  
> A report is meant to list everyone who did *not* pass, where passing means `score >= 40`. It uses `WHERE score < 40` and the manager complains that unmarked students are missing. Write a fix that includes them, and say how the fix changes if instead unmarked students should count as 0.

> [!check]- Answer & Why  
> `WHERE score < 40 OR score IS NULL` returns Dee, Cy and Eli. The `IS NULL` side gives a definite TRUE to blank rows, so OR keeps them. The alternative is `WHERE COALESCE(score, 0) < 40`, which gives the same rows. The difference is intent: the first states that blank is a separate case, and the second pretends blank is a zero score.

> [!question] 5. Spiral link (predicates and for-every questions)  
> "Does every student score at least 40?" is a for-every question, and it behaves like an AND over all rows' values of `score >= 40`. Over Ana T, Ben T, Cy U, Dee F, Eli U, what is the answer? What if Dee's row did not exist? Say what the second answer means in plain language.

> [!check]- Answer & Why  
> With Dee: T AND T AND U AND F AND U = **F**, because one definite failure settles a for-every question no matter what the unknown rows hold. Without Dee: T, T, U, U gives **UNKNOWN**. Nobody has failed yet, but two missing scores might still fail, so the data cannot confirm "everyone passed". (The matching there-exists question is an OR, and one definite TRUE settles it.)

### Retention Anchors

- **Primitives:** NULL means "missing or unknown value", not zero and not empty text. UNKNOWN is the third truth value. `IS NULL` is a test that is always TRUE or FALSE. `COALESCE(x, y)` returns the first non-NULL argument.
- **Causal edges:** NULL in a comparison gives UNKNOWN. UNKNOWN passes through NOT unchanged. AND is FALSE if either side is FALSE, and OR is TRUE if either side is TRUE. `WHERE` keeps only TRUE, so FALSE and UNKNOWN rows both disappear.
- **Memory device:** F = 0, U = ½, T = 1, with AND = min, OR = max, NOT = $1-x$.
- **Refuted:** `NULL = NULL` is not true; it is UNKNOWN. `score <> 50` does not return rows whose score is NULL, and `NOT (score = 50)` does not either.
- **Boundary:** `DISTINCT` treats NULLs as duplicates of each other (and later `GROUP BY` and set operations do too), even though `NULL = NULL` is not true. Replacing NULL by 0 with `COALESCE` is a modeling choice, not a neutral fix.
