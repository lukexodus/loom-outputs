## Predicates and For-Every Questions

### Advance Organizer

**Goal.** By the end you can do three things by hand:

1. Decide whether a condition with AND, OR and NOT is true for each tuple in a collection.
2. Answer "does *every* one…?" and "is there *any* one…?" questions.
3. State the exact opposite of such a claim.

**Refresher (ch00.it02).** A *tuple* is a record with named attributes, such as `(name: 'Ana', score: 82)`. A *set* holds each item once, a *bag* may hold repeats, and neither has a built-in order.

**When this applies.** Use it whenever you make a claim about data, such as "every account balance is non-negative" or "some order is unpaid and late". Database queries are built from conditions like these, so a logic slip here gives wrong results even when the query runs without any error.

---

> [!question] Entry Prediction  
> The pass mark is 50. Ben scored 45 and attended 95% of classes.
>
> 1. "Ben passed **and** attended well" is false. Does it follow that Ben failed **and** attended badly?
> 2. "Every student passed" turns out to be false. Which **must** be true: (a) no student passed, (b) at least one student did not pass, or (c) most students did not pass?

> [!check]- Answer & Why
>
> 1. **No.** Ben failed, but his attendance was good. An "and" statement becomes false as soon as *one* part is false. It does not tell you that both are.
> 2. **(b).** "Every" promises something about all members, so a single exception breaks the promise. Options (a) and (c) claim more than you know.

---

### Conceptual Why + Worked Example

#### Step 1: A predicate is a true-or-false question with a blank

Here is a set of four student tuples, written as a table with one tuple per row.

| name | score | attendance (%) |
| --- | --- | --- |
| Ana | 82 | 90 |
| Ben | 45 | 95 |
| Cai | 67 | 60 |
| Dee | 38 | 50 |

"`s` scored at least 50" is neither true nor false until you say who `s` is. Fill the blank with Ana and it is true. Fill it with Ben and it is false.

A **predicate** is a statement with a blank that becomes true or false once you fill it with a particular tuple. We will use two:

- `P(s)`, "passed": `s.score >= 50`
- `Q(s)`, "attended well": `s.attendance >= 75`

Here `s.score` means "the score attribute of tuple `s`", and `>=` means "at least", so exactly 50 passes.

| name | P (passed) | Q (attended well) |
| --- | --- | --- |
| Ana | true | true |
| Ben | false | true |
| Cai | true | false |
| Dee | false | false |

#### Step 2: AND, OR, NOT build bigger predicates

A **compound predicate** is made by joining or flipping smaller ones. A **truth table** lists every possible input and the result for each.

| P | Q | P AND Q | P OR Q | NOT P |
| --- | --- | --- | --- | --- |
| true | true | true | true | false |
| true | false | false | true | false |
| false | true | false | true | true |
| false | false | false | false | true |

- **AND** is true only when both parts are true.
- **OR** is true when at least one part is true, *including when both are*. Everyday "soup or salad" usually means only one, but logic and SQL do not.
- **NOT** flips true and false.

#### Step 3: Worked Example A, negating an AND

To **negate** a statement means to write one that is true exactly when the original is false. Which of two candidates negates `P AND Q`? Evaluate both, one row at a time.

| name | NOT (P AND Q) | (NOT P) AND (NOT Q) | (NOT P) OR (NOT Q) |
| --- | --- | --- | --- |
| Ana | false | false | false |
| Ben | **true** | **false** | **true** |
| Cai | **true** | **false** | **true** |
| Dee | true | true | true |

*Why this settles it:* our four students happen to cover all four true/false combinations of `P` and `Q`. A column that matches on all four rows matches always.

- `(NOT P) AND (NOT Q)` is **wrong**. It disagrees on Ben and Cai, who each fail only one condition.
- `(NOT P) OR (NOT Q)` is **right**. To break "both", it is enough to break either one.

The same method gives the mirror rule. Together they are called **De Morgan's laws**:

$$
\text{NOT (P AND Q)} = \text{(NOT P) OR (NOT Q)}
$$

$$
\text{NOT (P OR Q)} = \text{(NOT P) AND (NOT Q)}
$$

In words: push NOT onto each part, **and swap AND with OR**.

**Optional check in your disposable database.** Save this as `predicates.sql`. It uses Cai's values: `P` is true and `Q` is false.

```sql
SELECT NOT (TRUE AND FALSE)       AS not_of_both,
       (NOT TRUE) AND (NOT FALSE) AS both_negated,
       (NOT TRUE) OR (NOT FALSE)  AS either_negated;
```

Run `psql -d scratch -f predicates.sql`, replacing `scratch` with your database's name. Here `SELECT` asks the server to work out each expression and show it under the name after `AS`. The output uses `t` for true and `f` for false:

```plaintext
 not_of_both | both_negated | either_negated
-------------+--------------+----------------
 t           | f            | t
(1 row)
```

#### Step 4: For-every and there-exists

A predicate asks about *one* tuple. These two forms ask about a *whole collection*, and each gives a single true or false.

| Form | It is true when… | What settles it early |
| --- | --- | --- |
| **For every** `s`, `P(s)` | no member makes `P` false | one failing member (a **counterexample**) makes it false |
| **There exists** an `s` with `P(s)` | at least one member makes `P` true | one passing member (a **witness**) makes it true |

```python
def for_every(students, P):
    for s in students:
        if not P(s):
            return False   # counterexample found
    return True            # nothing broke the claim

def there_exists(students, P):
    for s in students:
        if P(s):
            return True    # witness found
    return False           # nothing satisfied it
```

The loop visits members in some order, but the final answer is the same in any order. Repeated members in a bag do not change it either: a second copy of Ben adds no new way to pass or fail.

```mermaid
flowchart TD
    A["Claim: for every s, P(s)"] --> B{"Any unchecked member left?"}
    B -- "No" --> T["TRUE: nothing broke the claim"]
    B -- "Yes, take one and call it s" --> C{"Is P(s) true?"}
    C -- "Yes" --> B
    C -- "No" --> F["FALSE: s is a counterexample"]
```

#### Step 5: Negating for-every and there-exists

$$
\text{NOT (for every s, P(s))} = \text{there exists an s with NOT P(s)}
$$

$$
\text{NOT (there exists an s with P(s))} = \text{for every s, NOT P(s)}
$$

*Why:* "not everyone passed" means the search for a counterexample succeeded. "Nobody is a witness" means every member fails the test.

Compare three claims about our students:

| Claim | Value | Reason |
| --- | --- | --- |
| Every student passed | false | Ben did not |
| No student passed | false | Ana did |
| At least one student did not pass | true | Ben |

A claim and its negation can never have the same value. "Every student passed" and "no student passed" are **both false** here, so they are not opposites. The true opposite is the third line.

#### Worked Example B: the full procedure

**Claim:** "Every student passed or attended well."

| Step | Action | Why |
| --- | --- | --- |
| 1. Translate | for every `s`, `P(s) OR Q(s)` | Separates the *how many* ("every") from the *test* |
| 2. Evaluate rows | Ana true, Ben true, Cai true, Dee **false** | OR needs only one true part |
| 3. Decide | **False**, counterexample Dee | One failure breaks "every" |
| 4. Negate the outside | there exists an `s` with `NOT (P(s) OR Q(s))` | "Every" becomes "there exists" |
| 5. Push NOT inward | there exists an `s` with `(NOT P(s)) AND (NOT Q(s))` | De Morgan swaps OR to AND |
| 6. Read it aloud | "Some student scored below 50 and attended below 75%." | A readable sentence exposes mistakes |
| 7. Cross-check | Dee: 38 and 50%, so the negation is **true** | Claim false and negation true, as required |

---

### Faded Example

> [!question] Finish the library-loan check  
> **Claim:** "Every loan has been out for at most 21 days or has been renewed."
>
> `W(x)`: `x.days_out <= 21` (at most 21). `R(x)`: `x.renewed` is true.
>
| loan | days_out | renewed | W | R | W OR R |
| --- | --- | --- | --- | --- | --- |
| L1 | 10 | false | true | false | true |
| L2 | 30 | true | false | true | true |
| L3 | 21 | false | ___ | ___ | ___ |
| L4 | 35 | false | ___ | ___ | ___ |
>
> 1. Fill in the blanks.
> 2. The claim is ___ because ___.
> 3. Negation: there ___ a loan with `days_out` ___ 21 ___ `renewed` is ___.

> [!check]- Answer & Why
>
> 1. L3: W **true**, R false, result **true**. "At most 21" includes 21 itself. L4: W **false**, R **false**, result **false**.
> 2. The claim is **false** because **L4 is a counterexample**. It fails both parts, which is the only way an OR fails.
> 3. There **exists** a loan with `days_out` **>** 21 **AND** `renewed` is **false**.
>
> The opposite of `<= 21` is `> 21`, not `>= 21`. Using `>=` would put day 21 on both sides, and a statement and its negation can never both hold.

---

### Boundary Conditions & Failure Modes

#### The empty collection

Suppose the set of students is empty.

- "Every student passed" is **true**. There is no counterexample, and `for_every` goes straight to `return True`. This is called being **vacuously true**: true because there was nothing to check.
- "There exists a student who passed" is **false**. There is no witness.
- "Every student failed" is *also* **true**, for the same reason as the first line.

If you mean "there are students, and all of them passed", you must say both parts:

`(there exists a student) AND (for every student, passed)`

#### Missing parentheses

Without parentheses, NOT is applied first, then AND, then OR. So `A OR B AND C` means `A OR (B AND C)`.

| With A = true, B = false, C = false | Result |
| --- | --- |
| `A OR (B AND C)` | true |
| `(A OR B) AND C` | false |

Write the parentheses whenever you mix AND with OR.

#### Where these rules need more care

- **Missing values.** This unit assumes every attribute has a value. SQL can mark a value as missing (`NULL`), which adds a third outcome, "unknown". The two-valued tables above do not cover that case.
- **Changing data.** A for-every answer describes the collection you checked. Adding one tuple can turn it from true to false.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either answer.

> [!question] Problem: parcel dispatch  
> **Claim:** "Every parcel is paid for, and it either weighs at most 10 kg or is sent express."
>
| parcel | weight_kg | paid | express |
| --- | --- | --- | --- |
| P1 | 2 | true | false |
| P2 | 12 | true | true |
| P3 | 5 | false | false |
| P4 | 10 | true | false |
| P5 | 14 | true | false |
>
> 1. Evaluate the test for each parcel.
> 2. Is the claim true? Name **all** counterexamples.
> 3. Write the negation with NOT pushed as far inward as possible.

> [!check]- Answer & Why  
> The test is `paid AND (weight_kg <= 10 OR express)`.
>
| parcel | paid | weight_kg <= 10 OR express | whole test |
| --- | --- | --- | --- |
| P1 | true | true | true |
| P2 | true | true (express) | true |
| P3 | false | true | **false** |
| P4 | true | true (10 is allowed) | true |
| P5 | true | false | **false** |
>
> 2. **False.** The counterexamples are P3 (unpaid) and P5 (heavy and not express).
> 3. There exists a parcel with **`(NOT paid) OR (weight_kg > 10 AND NOT express)`**.
>
> Both De Morgan laws are used. The outer AND becomes OR, and the inner OR becomes AND. P3 satisfies the left side of the negation and P5 the right side.

> [!question] Transfer: the green dashboard  
> A nightly report shows OK when "every backup made last night was verified". Last night the backup program crashed and made **no backups**. The report shows OK.
>
> 1. Is the report's condition true? Why?
> 2. Rewrite the condition so this night is not OK.
> 3. State when your new condition is false, in plain words.
> 4. A colleague says the opposite of "every backup was verified" is "no backup was verified". Give a small collection that proves this wrong.

> [!check]- Answer & Why
>
> 1. **Yes, vacuously.** With no backups, there is no unverified backup to act as a counterexample. The logic is correct, but the condition asks the wrong question.
> 2. `(there exists a backup from last night) AND (every backup from last night was verified)`
> 3. It is false when **there is no backup, OR at least one backup is unverified**. De Morgan turns the AND into OR, and the negated "every" becomes "there exists… not".
> 4. Take two backups, one verified and one not. "Every backup was verified" is false, and "no backup was verified" is **also** false. Opposites cannot share a value.

---

### Retention Anchors

| When you see… | Do this |
| --- | --- |
| "all", "every", "each" | Hunt for one counterexample |
| "any", "some", "at least one" | Hunt for one witness |
| NOT in front of AND or OR | Negate each part and swap AND with OR |
| NOT in front of "every" | "There exists one that does **not**" |
| NOT in front of "there exists" | "Every one does **not**" |
| A surprising "all clear" | Check whether the collection is empty |

**Invariant.** A statement and its negation always have opposite values. If both come out true, or both false, the negation is wrong.

**Error traps**

- `NOT (A AND B)` is **not** `(NOT A) AND (NOT B)`.
- The opposite of "all passed" is **not** "none passed".
- The opposite of `>= 50` is `< 50`, and the opposite of `<= 21` is `> 21`.
