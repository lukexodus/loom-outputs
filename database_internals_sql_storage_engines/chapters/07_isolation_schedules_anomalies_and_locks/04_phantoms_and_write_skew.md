## Phantoms and Write Skew

### Advance Organizer

**Where this fits.** In this chapter you have been collecting *anomalies*: ways an interleaving of transactions can produce a result no one-at-a-time (serial) execution could produce. So far each anomaly has been about **one row**:

- **Dirty read** (ch07.it03): reading another transaction's change before it commits, and that change is later rolled back.
- **Non-repeatable read** (ch07.it03): reading the same row twice and getting different values because another transaction committed in between.
- **Lost update** (ch07.it03): two transactions read the same row, both compute a new value from what they read, and one overwrites the other.

This unit moves from a single row to a **set of rows**. Many real rules are about a *group*: "at least one tutor on duty," "no two bookings for one room," "total of all accounts is non-negative." A transaction checks such a rule by *counting or listing a group* (the kind of thing ch01.it07's `COUNT` and `GROUP BY` do) and then acts on the answer. The new danger: **another transaction changes the group between your check and your action.**

**Problem this solves.** After this unit you can look at a schedule (an ordered list of operations from two transactions) and say: *which rule broke, which anomaly name fits, and why no row was written twice.*

**New terms (budget: three).**

| Term | Plain meaning |
| --- | --- |
| **Predicate read** | A read that asks for *every row matching a condition* (`WHERE on_duty = true`), rather than one named row. |
| **Phantom** | A row that *appears in or disappears from* the answer to a predicate read when the same read is repeated, because another transaction inserted, deleted, or changed a row so it now matches (or no longer matches). |
| **Write skew** | Two transactions each read an overlapping set, each decide "the rule still holds if I make my change," each write to *different* rows, and together they break the rule. |

---

### > Entry Prediction

> [!question] Entry Prediction  
> A tutoring center has a rule: **at least one tutor must be on duty at all times.** Two tutors, Ana and Ben, are both on duty. Each independently opens the scheduling app and runs this logic inside a transaction:
>
> 1. Count tutors currently on duty.
> 2. If the count is **2 or more**, set *my own* row to `on_duty = false` (go off duty).
> 3. Commit.
>
> Ana and Ben both start at the same moment and their steps interleave. Neither transaction ever writes the *other's* row. Predict: **can the center end up with zero tutors on duty?** Write your answer, and a guess at *why or why not*, before opening the answer.
>
> > [!check]- Answer & Why  
> > **Yes, it can.** If both transactions run step 1 before either runs step 2's write, both see a count of 2. Both pass the check. Ana sets *her* row to false; Ben sets *his* row to false. Zero tutors remain. No row was written twice, yet the rule is broken.
> >
> > The key: each transaction's *decision* was correct given what it *read*, but what it read was changed by the other before the decision took effect.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a story with real values)

The table `tutor`:

| name | on_duty |
| --- | --- |
| Ana | true |
| Ben | true |

The rule (invariant): *the number of rows with `on_duty = true` is at least 1.*

Here is the interleaving, one operation per line, time flowing downward. `T_A` is Ana's transaction and `T_B` is Ben's.

| Step | T_A (Ana) | T_B (Ben) | Effect |
| --- | --- | --- | --- |
| 1 | `BEGIN` |  |  |
| 2 |  | `BEGIN` |  |
| 3 | `SELECT count(*) FROM tutor WHERE on_duty` → **2** |  | T_A reads the *set* {Ana, Ben} |
| 4 |  | `SELECT count(*) FROM tutor WHERE on_duty` → **2** | T_B reads the same set |
| 5 | "2 ≥ 2, safe." `UPDATE tutor SET on_duty=false WHERE name='Ana'` |  | writes Ana's row |
| 6 |  | "2 ≥ 2, safe." `UPDATE tutor SET on_duty=false WHERE name='Ben'` | writes Ben's row |
| 7 | `COMMIT` |  |  |
| 8 |  | `COMMIT` |  |

**Final state:** both rows `false`. Count = 0. Invariant broken.

Trace each transaction *alone* against the starting state: T_A alone leaves {Ben on duty}; fine. T_B alone leaves {Ana on duty}; fine. Run one after the other (serially) and the second transaction would read count = **1**, fail its check, and *not* go off duty. The broken outcome is possible *only* because of the interleaving.

#### Stage 2: Representational (the same story as a picture)

The diagram below shows what each transaction *depended on* (read) and *changed* (wrote). The trouble is the crossing: each one's write lands inside the set the other one read.

```mermaid
flowchart LR
  subgraph SET["Set read by both: rows WHERE on_duty = true"]
    A["Ana row"]
    B["Ben row"]
  end
  TA["T_A reads the set, sees 2"] -->|"decides, then writes"| A
  TB["T_B reads the set, sees 2"] -->|"decides, then writes"| B
  A -.->|"changes what T_B's read would return"| TB
  B -.->|"changes what T_A's read would return"| TA
```

Read the dotted arrows as: *T_A's write would have changed the answer to T_B's read, if T_B had read after it* (and vice versa). Each transaction made a decision based on a set that the other then changed. In ch07.it02 terms (conflicting operation pairs and the precedence graph), these two dotted arrows form a **cycle**: T_A must come before T_B (T_A's read precedes T_B's write that changes the set), and T_B must come before T_A for the symmetric reason. A cycle means no serial order explains the outcome.

#### Stage 3: Abstract (the rule)

Define the pieces precisely.

- A **predicate read** is a read whose result is "all rows satisfying a predicate $P$" (you met *predicate* as a true/false condition on a row). Examples: `WHERE on_duty`, `WHERE room = 5 AND day = '2027-01-04'`, `WHERE balance < 0`.
- **Write skew** happens when:
  1. $T_1$ and $T_2$ each perform a predicate read over overlapping rows,
  2. each uses the result to decide that an invariant will still hold after its own write,
  3. $T_1$ and $T_2$ write to **different** rows (so no single row is written by both),
  4. the *combined* effect violates the invariant.
- A **phantom** is the specific effect where a *repeat of the same predicate read* returns a different set of rows because another transaction made a row start or stop matching $P$. The "phantom" is the row that appears (or vanishes) as if from nowhere.

> **Invariant rule.** A decision based on the result of a predicate read is only safe if *no other transaction can change which rows match that predicate* until the decision is committed.

That sentence is the whole unit. Everything below is practice applying it.

---

### First-Principles Mechanism & Misconceptions

#### Why single-row protections miss this

Recall the lost-update fix idea from it03: if two transactions touch the *same row*, a conflict is visible on that row. Something can notice "you both wrote row 7" and force one to wait or fail.

Write skew defeats that. Ana's transaction touches row "Ana." Ben's touches row "Ben." **There is no row both of them wrote**, so a mechanism watching for same-row write collisions sees nothing wrong. The *dependency* between them is not on a row at all. It is on a **set defined by a predicate**: "the rows where `on_duty` is true." Ana's write changes the membership of that set (she leaves it), and Ben's read depended on that membership.

#### The phantom: a set changes shape

Now the second idea. Consider a different story with a room-booking rule: *no two bookings may overlap for the same room.*

| Step | T_A | T_B |
| --- | --- | --- |
| 1 | `SELECT count(*) FROM booking WHERE room=5 AND slot='10:00'` → **0** |  |
| 2 |  | `SELECT count(*) FROM booking WHERE room=5 AND slot='10:00'` → **0** |
| 3 | `INSERT INTO booking(room, slot, who) VALUES (5,'10:00','Ana')` |  |
| 4 |  | `INSERT INTO booking(room, slot, who) VALUES (5,'10:00','Ben')` |
| 5 | `COMMIT` | `COMMIT` |

Both read "no matching rows." Both insert. Two bookings now exist for room 5 at 10:00. Notice there was **no existing row** for either transaction to have locked, read-checked, or collided with: the set was *empty*, and the conflict is the *new rows* that both created. If T_A re-ran step 1 after T_B committed, it would see a row that was not there before. That row is the **phantom**.

> [!note] Boundary on terms  
> "Phantom" names the *appearing or disappearing row in a repeated predicate read*. "Write skew" names the *whole pattern that ends in a broken invariant*. A phantom can be the *cause* of write skew (booking example), but write skew also happens with **no insert or delete at all** (the tutor example only updates existing rows: the "phantom" there is a row *leaving* the matching set).

#### Misconception 1: "Write skew needs both transactions to update the same row"

> [!question] Predict → Refute → Repair  
> **Predict.** A teammate says: "Two transactions can only corrupt data if they write the same row, because otherwise they never touch each other." Using the tutor schedule above, what single fact in the trace contradicts this?
>
> > [!check]- Answer & Why  
> > **Refute.** In steps 5 and 6, `T_A` writes the Ana row and `T_B` writes the Ben row. Different rows, yet the final count is 0. Zero rows were written twice.
> >
> > **Repair.** Replace "same row" with "same *set that a decision depended on*." Danger is created when a transaction's *read* (a set) is invalidated by another's *write* (to any member of, or newcomer to, that set), not only when two writes hit one row. Single-row write-collision detection cannot see this.

#### Misconception 2: "A phantom is just another name for a dirty read"

> [!question] Predict → Refute → Repair  
> **Predict.** In the booking story, T_B's insert was **committed** before T_A re-read. Was T_A's re-read a dirty read? Decide yes/no, and say what a dirty read requires.
>
> > [!check]- Answer & Why  
> > **No.** A dirty read means seeing another transaction's **uncommitted** change (one that might later be rolled back). A phantom can appear from a **fully committed** insert, delete, or update. The re-read shows a committed row that wasn't in the first read's answer.
> >
> > **Repair.** Separate the two questions: *Is the change committed?* (dirty read asks this.) *Is the thing that changed a set rather than a single row I already read?* (phantom asks this.) A phantom concerns **repeating a predicate read**, which is why it resembles a non-repeatable read, but it differs because the non-repeatable read is about one row's *value* changing, while the phantom is about a *row appearing or disappearing from the set*.

#### Boundary conditions: when this model applies and when it breaks

- **Applies** when a transaction (1) reads a *set* via a predicate, (2) makes a write whose correctness depends on that set's contents or size, and (3) another transaction can concurrently change the set's membership.
- **Does not apply** when the decision depends only on **one row that you also write.** That is the lost-update shape from it03.
- **Does not apply** when transactions run strictly one at a time. No interleaving, no anomaly.
- **This unit says nothing yet about how a database prevents it.** We name the problem here and leave the prevention mechanisms for later units. Do not assume any particular setting prevents it. [Inference: you may wonder if "just using transactions" is enough. The trace above used `BEGIN`/`COMMIT` on both sides and still broke the rule, so *merely wrapping steps in a transaction is not sufficient evidence of safety*.]

---

### Worked Example (full trace, with causal rationale)

**Scenario.** Table `account(owner, kind, balance)`. Rule: *for each owner, the sum of `balance` over their accounts must stay ≥ 0* (a "household" rule: one account may go negative if the other covers it).

Starting rows for owner `Mia`:

| owner | kind | balance |
| --- | --- | --- |
| Mia | checking | 60 |
| Mia | savings | 60 |

Sum = 120. Two withdrawals of 100 each are attempted concurrently, one from each account. Each transaction's logic:

1. `SELECT sum(balance) FROM account WHERE owner='Mia'` (predicate read).
2. If `sum - 100 >= 0`, subtract 100 from *its own* account.

| Step | T_1 (withdraw from checking) | T_2 (withdraw from savings) |
| --- | --- | --- |
| 1 | read sum → **120** |  |
| 2 |  | read sum → **120** |
| 3 | 120 − 100 = 20 ≥ 0 → ok. `UPDATE ... SET balance = balance - 100 WHERE kind='checking'` → checking = **−40** |  |
| 4 |  | 120 − 100 = 20 ≥ 0 → ok. `UPDATE ... SET balance = balance - 100 WHERE kind='savings'` → savings = **−40** |
| 5 | `COMMIT` | `COMMIT` |

**Final sum:** −40 + −40 = **−80**. Invariant (sum ≥ 0) violated.

**Causal rationale, step by step:**

- *Why did both checks pass?* Each saw sum = 120 because neither write had happened yet at the time of its read (steps 1 and 2 precede steps 3 and 4).
- *Why was each check "correct" in isolation?* Subtracting 100 from 120 gives 20. If T_1 were the only transaction, the result would be fine.
- *Why did the rows not collide?* T_1 wrote `checking`, T_2 wrote `savings`: distinct rows.
- *What was the real dependency?* The sum is a function of **both rows**. T_1 read both rows (via the sum) but wrote one. T_2 read both rows but wrote the other. Each write changed the input to the other's decision. That is the cycle: T_1 read what T_2 wrote, and T_2 read what T_1 wrote.
- *Serial check.* Serial T_1 then T_2: after T_1, sum = 20; T_2 reads 20, fails `20 − 100 ≥ 0`, and refuses. The invariant holds. So the broken result matches **no** serial order.

**Reusable procedure (three questions to ask of any schedule):**

1. What *set* did each transaction read, and what decision rests on it?
2. Does any *other* transaction's write change that set's membership or the values summed over it?
3. Do the two writes hit *different* rows (write skew) or does one transaction *add/remove* a row (phantom)?

---

### Faded Example (you fill the reasoning)

**Scenario.** Table `shift(nurse, ward, on_call)` with rule: *each ward must have at least 1 nurse with `on_call = true`.* Ward `W3` has nurses Kofi and Lea, both `on_call = true`. Each runs: count `on_call` nurses in `W3`; if the count is ≥ 2, set their own `on_call` to false; commit. The two interleave exactly as in the tutor example.

> [!question] Faded Step 1  
> What does each transaction read at its count step, and what value does it see?
>
> > [!check]- Answer & Why  
> > Each runs a predicate read for `WHERE ward='W3' AND on_call`. Both see **2**, because neither has written yet. They read the same set {Kofi, Lea}.

> [!question] Faded Step 2  
> Which row does each transaction write? Is any row written by both?
>
> > [!check]- Answer & Why  
> > Kofi's transaction writes Kofi's row; Lea's writes Lea's row. **No row is written by both.** That is the signature of write skew: different rows, shared read set.

> [!question] Faded Step 3  
> State the final count of on-call nurses in `W3` and say whether the invariant holds. Then name the pattern.
>
> > [!check]- Answer & Why  
> > Final count = **0**; the invariant (≥ 1) is broken. This is **write skew**: each decision was right given its read, but the other's write changed the read set. Serially, the second nurse would see count = 1 and refuse.

---

### Contrasting Cases

Study these side by side. The decisive question is always: *what is shared between the transactions: a row both write, or a set both read?*

| Case | What each transaction reads | What each writes | Same row written by both? | Final outcome | Name |
| --- | --- | --- | --- | --- | --- |
| **A. Counter lost update** (it03) | row `counter` (value 10) | `counter = 11` | **Yes** | one increment lost | Lost update |
| **B. Tutor off-duty** | *set* of on-duty tutors (count 2) | own row → `false` | **No** | 0 on duty | Write skew (updates only) |
| **C. Room double-booking** | *set* of bookings for room 5 at 10:00 (empty) | **inserts** a new row | **No** (two new rows) | 2 bookings, same slot | Phantom leading to write skew |
| **D. Non-example: independent rows** | `row 1` | `row 1` | n/a | fine | **Not an anomaly** |
| **E. Non-example: repeat read, no one else acts** | set `WHERE on_duty`, twice | nothing | n/a | same set both times | **Not an anomaly** |

**What to notice.**

- **A vs B:** A is a single-row collision; B has no row in common. The *remedy shape* will differ later; for now, only the *diagnosis* matters.
- **B vs C:** B changes an *existing* row so it leaves the set; C *adds a new row* to a set that was empty. Both change set membership. C is the classic phantom, since the "row that wasn't there" is exactly the new row.
- **C vs D:** In C, the set was *empty*, so there was no existing row to guard. This matters later: protecting only rows that already exist can never protect an empty set.
- **E (non-example):** Reading a predicate twice and seeing the same answer is not an anomaly. A phantom needs *another transaction to change membership in between*. No change, no phantom, no skew.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the tutor schedule breaks the rule even though no row is written by both transactions. Name the *thing* the two transactions actually share. (Do not use the words "same row.")
>
> > [!check]- Answer & Why  
> > They share a **read set**: the rows matching `on_duty = true`. Each transaction read that set (count = 2), decided it was safe to remove one member, and wrote a *different* member. Each write changed what the other's read would have returned, so the two decisions were jointly invalid. The dependency lives on the *set defined by a predicate*, not on any individual row, which is why no same-row collision appears.

> [!question] 2. Discrimination  
> Classify each as **dirty read, non-repeatable read, lost update, phantom, or write skew** (one best label), and justify in one line:
>
> - (a) T_1 reads `price` of item 4 as 20. T_2 changes it to 25 and commits. T_1 reads it again and gets 25.
> - (b) T_1 runs `SELECT * FROM order WHERE customer=9` and gets 3 rows. T_2 inserts a 4th order for customer 9 and commits. T_1 re-runs the query and gets 4 rows.
> - (c) Two clerks each read stock = 5 for an item, each subtract 1, each write 4. Final stock is 4 instead of 3.
> - (d) T_1 reads a balance that T_2 changed but has **not yet committed**, and T_2 later rolls back.
>
> > [!check]- Answer & Why
> >
> > - (a) **Non-repeatable read**: *one row's value* changed between two reads, with a committed change.
> > - (b) **Phantom**: a *repeated predicate read* returned a new row because another transaction's committed insert changed set membership.
> > - (c) **Lost update**: both wrote the *same row* from a stale read; one update vanished.
> > - (d) **Dirty read**: the change read was *uncommitted* and later rolled back.
> >
> > The discriminators: is the change committed (separates d from a/b), is it one row's value or set membership (separates a from b), and is the same row written by both from a stale read (c).

> [!question] 3. Novel transfer  
> A conference system has table `seat(event, seat_no, holder)`. Rule: *an event may have at most 3 holders.* Currently event `E1` has 2 holders. Two transactions each run: `SELECT count(*) FROM seat WHERE event='E1' AND holder IS NOT NULL`; if the count is < 3, `UPDATE seat SET holder = <me> WHERE event='E1' AND seat_no = <a different free seat each>`. They interleave with both reads before both writes.  
> (i) What does each read? (ii) Are the two written rows the same? (iii) What is the final holder count and does the rule hold? (iv) Which pattern is this, and is there a "phantom" in it? Explain.
>
> > [!check]- Answer & Why  
> > (i) Each runs a predicate read and sees **2** (below the limit of 3). (ii) **No**; each updates a different free seat. (iii) Final holders = 4, so the rule (at most 3) is **broken**. (iv) **Write skew**: shared read set, different written rows. There is a "phantom" in the sense that each transaction's write makes a row *start matching* `holder IS NOT NULL`, changing the set the other read, even though no row was inserted (an *update* moved a row into the set). The serial check confirms: after the first transaction the count would be 3, so the second would refuse.

> [!question] 4. Spiral link: constraints (ch03.it03)  
> In ch03.it03 you used `NOT NULL`, `CHECK`, `UNIQUE`, and `PRIMARY KEY` to make bad states unrepresentable. Choose which of the rules in this unit (tutor on duty ≥ 1; no two bookings for one room and slot; household sum ≥ 0) a plain row-local `CHECK` could enforce, and which it could not, and say *why* using what a `CHECK` can see.
>
> > [!check]- Answer & Why  
> > A row-local `CHECK` evaluates a condition over **the columns of the single row** being written (for example `balance >= 0` or `end > start`). It cannot see *other rows*, so it **cannot** enforce "at least one tutor on duty" (a count over a set) or "household sum ≥ 0" (a sum over several rows). "No two bookings for one room and slot" is different in shape: it is a *uniqueness* statement about a pair of columns across rows, which is what a `UNIQUE` constraint on `(room, slot)` expresses, and a declared uniqueness rule is checked against *all rows including concurrent inserts*, so it would reject the second booking in case C. [Inference: this is why declarative constraints are a stronger defense than application-level "read, check, then write" logic where they can express the rule; the set-based rules (count, sum) are exactly the ones a `CHECK` cannot express, and handling those safely is the subject of the coming units.]

---

### Retention Anchors

**Lean primitives**

- **Predicate read:** a read of *all rows matching a condition*, not one named row.
- **Phantom:** a row that appears in or vanishes from a repeated predicate read because another transaction changed set membership (committed or not is a separate question).
- **Write skew:** shared *read set*, *different written rows*, combined result violates a rule.

**Causal edges**

- Read a set → decide "my change is safe" → write a row.
- Another transaction's write changes that set → the decision is based on stale membership.
- Different rows written → no same-row collision is visible → the conflict hides in the *set*.
- Cycle in the precedence picture (each read precedes the other's set-changing write) → no serial order matches the outcome.

**Refuted misconceptions**

- ✗ "Write skew needs the same row updated twice." → ✓ The trace writes *different* rows and still breaks the rule.
- ✗ "A phantom is a dirty read." → ✓ A phantom can come from a *committed* change; it is about *set membership in a repeated predicate read*.

**Boundary to carry forward**

- The danger is a **decision based on a set that another transaction changes.** Wrapping steps in `BEGIN`/`COMMIT` does not by itself remove that danger.
