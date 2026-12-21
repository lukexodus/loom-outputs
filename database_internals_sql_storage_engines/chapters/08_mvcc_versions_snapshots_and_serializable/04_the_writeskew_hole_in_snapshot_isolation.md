## The Write-Skew Hole in Snapshot Isolation

### Advance Organizer

You can already draw a precedence graph, recognize write skew, and explain how PostgreSQL uses row versions to build snapshots. This unit joins those three ideas to answer one question: **if every transaction reads a perfectly consistent picture of the database, how can the final result still be wrong?**

Three one-sentence refreshers:

- **Read Committed vs Repeatable Read:** Read Committed takes a new snapshot for each statement, while PostgreSQL's Repeatable Read takes one at the transaction's first query or data change and keeps it.
- **Write skew and phantoms:** In write skew, two transactions read overlapping data, write different rows, and together break a rule, and a phantom is a row that enters or leaves a query's result because of another transaction.
- **Precedence graph:** Each node is a committed transaction, an edge $T_i \to T_j$ means $T_i$ must come before $T_j$ in any equivalent serial order, and a cycle means no such order exists.

Two words used throughout:

- An **invariant** is a rule that must stay true whenever transactions finish.
- Two transactions are **concurrent** if neither had committed when the other took its snapshot.

> [!question] Entry Prediction  
> A hospital's invariant is **at least one doctor is on call**. Alice and Bob are both on call. Each asks to go off call, and the program allows it only if it counts at least 2 doctors on call.
>
| Step | Session A (Alice) | Session B (Bob) |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |  |
| 2 | count on-call doctors → 2 |  |
| 3 |  | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |
| 4 |  | count on-call doctors → 2 |
| 5 | set Alice off call |  |
| 6 |  | set Bob off call |
| 7 | `COMMIT;` |  |
| 8 |  | `COMMIT;` |
>
> Does step 6 wait? Does step 8 fail? How many doctors are on call afterward? Write down all three answers.

> [!check]- Answer & Why  
> Step 6 does **not** wait, step 8 does **not** fail, and **0** doctors are on call.
>
> A wrote Alice's row and B wrote Bob's row. No row was written by both, so PostgreSQL found nothing to block or reject.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run it

Use a disposable database and open two terminals, each running `psql` against it. Run this setup once:

```sql
DROP TABLE IF EXISTS doctor;
CREATE TABLE doctor (
  name    text PRIMARY KEY,
  on_call boolean NOT NULL
);
INSERT INTO doctor VALUES ('alice', true), ('bob', true);
```

Then follow the eight steps above, using these statements:

```sql
-- both sessions
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM doctor WHERE on_call;

-- session A only
UPDATE doctor SET on_call = false WHERE name = 'alice';

-- session B only
UPDATE doctor SET on_call = false WHERE name = 'bob';

-- each session, A first
COMMIT;
```

Try one extra step: just before committing, run the count again in each session. **Each session sees 1.** It sees its own change but not the other's, so the invariant appears to hold from inside both transactions.

#### Representational: which version did each one read?

Say the setup ran as transaction 100, A is 101, and B is 102.

| Version | Row | `on_call` | `xmin` (creator) | `xmax` (replacer) | A's count reads | B's count reads |
| --- | --- | --- | --- | --- | --- | --- |
| a1 | alice | true | 100 | 101 | yes | **yes** |
| a2 | alice | false | 101 | none | no | no |
| b1 | bob | true | 100 | 102 | **yes** | yes |
| b2 | bob | false | 102 | none | no | no |

The table shows the counts at steps 2 and 4. Look at the two bold cells:

1. A read **b1**, and B later replaced it with b2. A did not see B's change. In a one-at-a-time order that produces what A saw, **A must run before B**.
2. B read **a1**, and A replaced it with a2. B did not see A's change. By the same reasoning, **B must run before A**.

A cannot be both before and after B.

#### Representational: draw the missing edges

```mermaid
flowchart LR
  A["T_A: takes Alice off call"] -->|"rw: A read b1, B replaced it"| B["T_B: takes Bob off call"]
  B -->|"rw: B read a1, A replaced it"| A
```

That loop is a cycle, so this history is **not serializable**. Checking both serial orders confirms it: whoever runs second counts only 1 and is refused, so either order leaves 1 doctor on call. The real run left 0.

#### Abstract: name the edge

A **read-write antidependency**, written $T_i \xrightarrow{rw} T_j$, exists when:

1. $T_i$ read a row version, or a query result, and
2. $T_j$ wrote a change that replaces that version or alters that result, and
3. $T_i$ did not see $T_j$'s change.

It means **the reader must be ordered before the writer**. An ordinary dependency says "I saw your write, so I come after you." An antidependency says "I did *not* see your write, so I come before you."

"Alters that result" matters: inserting a new row that matches $T_i$'s `WHERE` condition counts, even though $T_i$ never read that row.

### First-Principles Mechanism & Misconceptions

#### What snapshot isolation actually promises

The **snapshot isolation guarantee** has two parts:

1. **Stable reads.** A transaction sees what had committed when its snapshot was taken, plus its own changes.
2. **No concurrent writes to one row.** Two concurrent transactions cannot both commit a change to the same row.

PostgreSQL's `REPEATABLE READ` implements snapshot isolation. It enforces part 2 by making the second writer wait if the first is still running. If the first commits, the second gets `ERROR: could not serialize access due to concurrent update`.

Neither part says that **what you read is still true when you commit**.

#### Why only rw edges slip through

Consider the three kinds of edge between two *concurrent* transactions:

| Edge | Meaning for $T_i \to T_j$ | Under snapshot isolation |
| --- | --- | --- |
| wr | $T_j$ read what $T_i$ wrote | Cannot happen: the write is invisible to $T_j$'s snapshot |
| ww | $T_j$ overwrote what $T_i$ wrote | Cannot commit: one writer gets an error |
| **rw** | $T_i$ read what $T_j$ replaced | **Allowed and not checked** |

The difference comes from what gets recorded. An `UPDATE` marks the old version's `xmax` with the writer's id, so a second writer runs into that mark. A plain `SELECT` leaves no mark saying who read the row. At step 6, B's update of Bob's row finds no trace that A's decision depended on it.

#### Boundary: when the hole opens

For the two-transaction case, all of these must hold:

- The transactions are concurrent.
- Each reads something the other changes, giving an rw edge in each direction.
- They write **different** rows, so the same-row check never fires.
- A decision or written value depends on what was read, and that is how a broken invariant results.

Remove the concurrency and the second transaction sees the first one's commit. Make both write the same row and one fails. Keep only one rw edge, with no other path back, and there is no cycle.

#### Misconception 1: "Consistent snapshots guarantee serializable results"

> [!question] Predict  
> A claims: "My two counts always agree and I never see half of another transaction. So the outcome must match some serial order." Which step of this argument fails?

> [!check]- Answer & Why  
> **Refute:** The doctor run satisfies every part of the premise and still ends in a state no serial order can produce.
>
> **Why it is tempting:** A serial execution also gives each transaction a consistent view, so the two can feel like the same property.
>
> **Repair:** Consistency describes **one transaction's view**. Serializability describes **all committed transactions together**: their graph must have no cycle. Two views can each be consistent and both be out of date with respect to each other.

#### Misconception 2: "PostgreSQL Repeatable Read prevents write skew"

> [!question] Predict  
> PostgreSQL's `REPEATABLE READ` hides phantoms: rerunning a query does not reveal rows newly committed by others. Does that stop another transaction from inserting a row that breaks your decision?

> [!check]- Answer & Why  
> **Refute:** No. The row is inserted and committed. Your snapshot only stops **you from seeing it**.
>
> **Why it is tempting:** "Repeatable Read" sounds as if the data you read is held still.
>
> **Repair:** Your **view** is held still, while the data keeps changing. Plain reads take no row locks and block no writers. Write skew remains possible at this level.

#### Closing the hole

| Fix | How it works | Limit |
| --- | --- | --- |
| Run these transactions at `SERIALIZABLE` | PostgreSQL rejects one with a serialization error, and you rerun it | Every transaction that must be protected has to use this level |
| `SELECT ... FOR UPDATE` on the rows you counted | The second transaction waits on rows the first has locked | Cannot lock a row that does not exist yet |
| Both transactions **update** one shared parent row | The missed conflict becomes a same-row write (materialized conflict) | Every code path must remember to do it |
| A constraint such as `UNIQUE` | The database checks the rule itself | Only some invariants can be expressed; a `CHECK` cannot count other rows |

For the doctors, `SELECT name FROM doctor WHERE on_call FOR UPDATE;` works. Under Repeatable Read, B waits, then gets an error because A changed Alice's locked row.

### Contrasting Cases

All cases run at `REPEATABLE READ` with concurrent transactions.

| Case | What happens | Edges among committed transactions | Result |
| --- | --- | --- | --- |
| **Write skew** | A and B each count, then update different doctors | A → B and B → A (both rw) | Both commit; **anomaly** |
| **Same row** (caught) | A and B each count, then both set *Alice* off call | B never commits, so it is not in the graph | B gets an error |
| **Late read, old snapshot** | B takes its snapshot, A updates and commits, *then* B counts and updates Bob | Still A → B and B → A | Both commit; **anomaly** |
| **Non-example: report** | A only counts doctors while B takes Bob off and commits | Only A → B | Serializable as A, then B |

The third row is the trap. B's count runs *after* A's commit by the clock, yet returns the old version because B's snapshot is older. **With row versions, direct the edge by which version was read, not by which statement ran first.**

The fourth row shows the other limit. A's report may be out of date, but it is exactly what A would have produced by running first. **One antidependency alone is not an anomaly.**

#### Faded example: the double-booked room

The invariant is one booking per room per hour. No constraint enforces it.

```sql
CREATE TABLE booking (room int, hour int, who text);
```

A and B both run `BEGIN ISOLATION LEVEL REPEATABLE READ;`, then both run `SELECT count(*) FROM booking WHERE room = 1 AND hour = 10;` and get 0. A inserts `(1, 10, 'chen')`, B inserts `(1, 10, 'dana')`, and both commit.

> [!question] Complete the trace
>
> 1. A read: the empty result of "room 1 at hour 10". *(given)*
> 2. $T_A \xrightarrow{rw} T_B$ because ______.
> 3. $T_B \xrightarrow{rw} T_A$ because ______.
> 4. The same-row check does not fire because ______.
> 5. `FOR UPDATE` on the `SELECT` would not help because ______.
> 6. A guard that would work here is ______.

> [!check]- Answer & Why  
> 2. B inserted a row that changes A's query result, and A did not see it. This is a phantom seen from the graph's point of view.  
> 3. A inserted a row that changes B's query result, and B did not see it.  
> 4. Two inserts create two different rows.  
> 5. The query matches no rows, so there is nothing to lock. (PostgreSQL also rejects `FOR UPDATE` combined with `count(*)`, so you would have to select the rows themselves.)  
> 6. `UNIQUE (room, hour)`. The second insert of the same pair waits for the first, then fails with a duplicate-key error. A shared room row that both transactions **update** would also work.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> State the two parts of the snapshot isolation guarantee. Then explain why the only edges between two concurrent committed transactions are rw edges.

> [!check]- Answer & Why  
> The guarantee is stable snapshot reads, and no two concurrent transactions both committing changes to one row.
>
> A wr edge is impossible because a concurrent transaction's write is invisible. A ww edge is impossible because one of the two writers fails. What remains is rw, which plain reads leave no mark for the engine to check.

> [!question] 2. Discrimination  
> For each history under Repeatable Read, with A and B concurrent, say whether both commit and whether the result is serializable. `x`, `y`, and `z` are different rows.
>
> - H1: A reads `x`, writes `x`. B reads `x`, writes `x`.
> - H2: A reads `x`, writes `y`. B reads `z`, writes `x`.
> - H3: A reads `x` and `y`, writes `x`. B reads `x` and `y`, writes `y`.

> [!check]- Answer & Why
>
> - **H1:** Both do not commit. They write the same row, so one gets an error. What does commit is serializable.
> - **H2:** Both commit, serializably. The only edge is A → B, since A read the old `x`. B never read `y`, so nothing points back.
> - **H3:** Both commit, not serializably. A read the old `y` (A → B) and B read the old `x` (B → A). The written rows differ, so nothing is caught.

> [!question] 3. Novel transfer  
> Three concurrent Repeatable Read transactions run. T1 reads `x`, writes `y`. T2 reads `y`, writes `z`. T3 reads `z`, writes `x`. All reads see the original versions. Draw the graph. Do all three commit? What would you conclude by checking only T1 and T2?

> [!check]- Answer & Why  
> Each reader points to the writer of what it read:
>
> - T1 read `x`, which T3 replaced: T1 → T3.
> - T2 read `y`, which T1 replaced: T2 → T1.
> - T3 read `z`, which T2 replaced: T3 → T2.
>
> The cycle is T1 → T3 → T2 → T1. All three commit because they write different rows.
>
> T1 and T2 alone have just one edge, which looks harmless. The anomaly exists only in the whole graph, so checking pairs is not enough.

> [!question] 4. Repair a broken fix (links to phantoms and write skew)  
> A teammate adds a one-row table `ward`. Each Repeatable Read transaction *begins its work* with `SELECT * FROM ward WHERE id = 1 FOR UPDATE;`, then counts doctors and updates its own row. B's `SELECT` waits for A to commit. Can the invariant still break? Give one fix.

> [!check]- Answer & Why  
> **Yes, it can.** B's snapshot is taken when its `SELECT ... FOR UPDATE` statement begins, *before* the lock wait ends. A only locked `ward` and never changed it, so B gets the lock without an error. B's count then uses the old snapshot and returns 2.
>
> **Fix A:** Make both transactions change the ward row, for example `UPDATE ward SET id = id WHERE id = 1;`. Even with the same values, this creates a new row version, so B fails with a concurrent-update error and can be rerun.
>
> **Fix B:** Keep `FOR UPDATE` but use Read Committed. B's count is a new statement, so it takes a new snapshot after the wait, sees 1, and refuses.
>
> A lock controls **when you proceed**. A snapshot controls **what you see**.

> [!question] 5. Spiral link to precedence graphs  
> A writes row `r` and commits. Afterward, by the clock, B reads `r` using a snapshot taken before that commit. Which way does the edge point, and why?

> [!check]- Answer & Why  
> $T_B \xrightarrow{rw} T_A$. B received the version from before A's write, so in an equivalent serial order B comes before A. In a single-version history, the later read would have returned A's value and the edge would be A → B. With multiple versions, the version returned decides the direction.

### Retention Anchors

**Primitives**

- **Snapshot isolation guarantee:** stable reads, plus no concurrent committed writes to the same row.
- **Read-write antidependency:** $T_i \xrightarrow{rw} T_j$ means $T_i$ missed $T_j$'s change, so $T_i$ must be ordered first.

**Causal edges**

- Old snapshot → concurrent changes are invisible → rw edges can arise.
- Same row written → the second writer runs into the first → error.
- Different rows written → no same-row check → a cycle of rw edges can commit.
- Predicate read plus matching insert → rw edge with no existing row to lock.

**Refuted misconceptions**

- "Consistent snapshots mean serializable results." A consistent view can still miss a concurrent change.
- "PostgreSQL Repeatable Read prevents write skew." It freezes what you see, not what others may change.

**Next:** Serializable Snapshot Isolation, which shows how PostgreSQL's `SERIALIZABLE` level watches for these read-write relationships.
