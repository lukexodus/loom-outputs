## Read Committed versus Repeatable Read

### Advance Organizer

**Where you are.** You can already decide whether one row version is visible to one snapshot. This unit answers the next question: **when is that snapshot taken, and what happens when you try to write a row that has changed since?**

**Refreshers:**

- **Visibility test:** a snapshot records which transactions count as finished, and a row version is visible if its creator (`xmin`) had committed for that snapshot and its deleter (`xmax`) had not.
- **Isolation levels:** you choose one with `BEGIN ISOLATION LEVEL ...`, and PostgreSQL's default is Read Committed.
- **Row locks:** `UPDATE`, `DELETE` and `SELECT FOR UPDATE` lock the rows they target until their transaction ends.

**Two working terms.** A **session** is one open `psql` connection. **Autocommit** means that a statement typed without `BEGIN` is its own transaction and commits as soon as it finishes.

**The problem solved.** The same two-session script can give different values, waits and errors at the two levels. By the end you should be able to predict all three.

**Lab setup.** Use your disposable database, with two terminals each running `psql`. Run this again before each new script:

```sql
DROP TABLE IF EXISTS account;
CREATE TABLE account (id int PRIMARY KEY, owner text, balance int);
INSERT INTO account VALUES (1, 'Ana', 100), (2, 'Ben', 50);
```

### Entry Prediction

> [!question] Commit to two numbers  
> Run these from top to bottom. What do A's two `SELECT`s return?
>
| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |  |
| 2 |  | `UPDATE account SET balance = 70 WHERE id = 1;` |
| 3 | `SELECT balance FROM account WHERE id = 1;` |  |
| 4 |  | `UPDATE account SET balance = 40 WHERE id = 1;` |
| 5 | `SELECT balance FROM account WHERE id = 1;` |  |

> [!check]- Answer & Why  
> **70, then 70.**
>
> `BEGIN` does not take a snapshot. A's snapshot is taken at step 3, its first statement after `BEGIN`. B's first update had already committed, so it is included. B's second update committed after the snapshot, so it is not.
>
> If you predicted 100, you placed the snapshot at `BEGIN`.

### Concrete-to-Abstract Model

#### Concrete case: one writer, one reader

| Step | Session A | Session B | A sees at Read Committed | A sees at Repeatable Read |
| --- | --- | --- | --- | --- |
| 1 | `BEGIN` at the chosen level |  |  |  |
| 2 | `SELECT` Ana's balance |  | 100 | 100 |
| 3 |  | update to 70 (autocommit) |  |  |
| 4 | `SELECT` Ana's balance |  | **70** | **100** |
| 5 | `COMMIT` |  |  |  |
| 6 | `SELECT` Ana's balance |  | 70 | 70 |

The stored data is the same at both levels. After step 3 the row has two versions (the transaction ids are illustrative):

| Version | balance | xmin | xmax |
| --- | --- | --- | --- |
| old | 100 | 500 | 501 |
| new | 70 | 501 | 0 (none) |

At step 4, the only difference is **which snapshot A uses**:

- **Read Committed** takes a fresh snapshot for this statement. Transaction 501 has committed, so A sees the new version.
- **Repeatable Read** reuses the snapshot from step 2. For that snapshot, 501 has not finished. The new version is invisible, and 501's mark on the old version does not count yet.

#### Structural picture

```mermaid
sequenceDiagram
    participant A as Session A
    participant D as Ana's row
    participant B as Session B
    A->>D: BEGIN
    Note over A: No snapshot yet
    A->>D: SELECT balance
    Note over A: Both levels take snapshot S1
    D-->>A: 100
    B->>D: UPDATE to 70 and commit
    A->>D: SELECT balance
    Note over A: Read Committed takes S2, Repeatable Read keeps S1
    D-->>A: RC gets 70, RR gets 100
```

#### The rule in words

- A **per-statement snapshot** is taken anew at the start of each statement. This is Read Committed.
- A **per-transaction snapshot** is taken once, at the first statement after `BEGIN` (transaction-control commands such as `SET TRANSACTION` do not count), and is kept until the transaction ends. This is Repeatable Read.

**Invariant for a plain `SELECT`:** it returns what its current snapshot can see, plus the changes its own transaction has already made. It does not wait for row writers.

### Worked → Faded Practice + Misconception Repair

#### Worked example: two writers of the same row

Snapshots explain what you **read**. Writing needs one more rule, because an update cannot safely be built on an outdated version. Both sessions below use the same level.

| Step | Session A | Session B | Read Committed | Repeatable Read |
| --- | --- | --- | --- | --- |
| 1 | `BEGIN` | `BEGIN` |  |  |
| 2 | read Ana |  | A gets 100 | A gets 100 |
| 3 |  | `SET balance = balance - 30` | B: `UPDATE 1` | B: `UPDATE 1` |
| 4 | read Ana |  | A gets 100 | A gets 100 |
| 5 | `SET balance = balance - 20` |  | **A waits** | **A waits** |
| 6 |  | `COMMIT` | A: `UPDATE 1` | A: **ERROR** |
| 7 | read Ana |  | A gets 50 | A: ERROR, transaction aborted |
| 8 | `COMMIT` |  | `COMMIT` | replies `ROLLBACK` |
| Final |  |  | **50** | **70** |

Each `SET` above stands for `UPDATE account SET ... WHERE id = 1;`.

**Why each step happens:**

- **Step 3:** B creates a new version and holds the row lock.
- **Step 4:** B has not committed, so neither level shows 70. There is no dirty read.
- **Step 5:** A wants to write the row B has locked. A must wait to learn whether B's version will count.
- **Step 6, Read Committed:** A moves to the newest committed version (70), checks `WHERE` again, and computes $70 - 20 = 50$.
- **Step 6, Repeatable Read:** the newest version is not in A's snapshot. PostgreSQL refuses to write over a change A cannot see.

The Repeatable Read message is the **concurrent-update serialization error**:

```plaintext
ERROR:  could not serialize access due to concurrent update
```

"Serialization" refers to serial execution: PostgreSQL will not continue a transaction whose write collides with a change outside its snapshot. A's whole transaction is now aborted. To try again, `ROLLBACK` and rerun it **from the start**, which gives it a new snapshot.

If B had rolled back at step 6, A's update would have succeeded at **both** levels, leaving 80 after A commits.

#### The write rule as a diagram

```mermaid
flowchart TD
    S["UPDATE picks a target row using its snapshot"] --> Q{"Did another transaction change this row outside that snapshot?"}
    Q -->|No| OK["Lock the row and apply"]
    Q -->|"Yes, still running"| W["Wait"]
    W -->|"It rolls back"| OK
    W -->|"It commits"| L{"My isolation level?"}
    Q -->|"Yes, already committed"| L
    L -->|"Read Committed"| R{"Does the newest version still match WHERE?"}
    R -->|Yes| AP["Apply to the newest version"]
    R -->|"No, or row was deleted"| SK["Skip the row"]
    L -->|"Repeatable Read"| E["Serialization error"]
```

For a concurrently deleted row, the Repeatable Read message ends in `concurrent delete`. `DELETE` and `SELECT FOR UPDATE` follow the same pattern of waiting, then rechecking or failing.

#### Misconception repair

**"Under MVCC, two writers of the same row never block."** False. Step 5 blocks. Old versions let a **reader** and a writer proceed together (step 4). Two writers of one row still queue on its row lock. Writers of different rows do not queue on each other's row locks.

**"Repeatable Read freezes its view at `BEGIN`."** False, as your entry prediction showed. If you need the view fixed early, run a query such as `SELECT 1;` immediately after `BEGIN`.

#### Faded example 1: the lost update returns

Earlier you saw a lost update: two transactions read a value, and one write erases the other. Here A does the subtraction in application code and sends back a fixed number.

> [!question] Fill in the Repeatable Read column
>
| Step | Action | Read Committed | Repeatable Read |
| --- | --- | --- | --- |
| 1 | A: `BEGIN`, then reads Ana | 100 | 100 |
| 2 | B (autocommit): `balance = balance - 30` | commits, 70 | commits, 70 |
| 3 | A: `SET balance = 80` (computed as $100 - 20$) | no wait, `UPDATE 1` | ? |
| 4 | A: `COMMIT` | `COMMIT` | ? |
| Final |  | 80, B's change is lost | ? |

> [!check]- Answer & Why
>
> - **Step 3:** no wait, and an **immediate serialization error**. B holds no lock any more, but its change is outside A's snapshot.
> - **Step 4:** the reply is `ROLLBACK`.
> - **Final:** 70.
>
> The error does not require waiting. At Read Committed, step 3's `UPDATE` takes a new snapshot that includes 70, then obediently writes the stale number 80. The database cannot know that 80 came from an earlier read.

#### Faded example 2: the recheck

> [!question] Predict both levels
>
> 1. B: `BEGIN`, then subtracts 30 from Ana. It does not commit yet.
> 2. A: `BEGIN` at the chosen level, then runs  
>    `UPDATE account SET balance = balance - 80 WHERE id = 1 AND balance >= 80;`
> 3. B: `COMMIT`.
>
> Does A wait? What does A's `UPDATE` report? What changes if step 3 is `ROLLBACK`?

> [!check]- Answer & Why  
> A **waits** at both levels, because its snapshot shows 100, which matches, and B holds the lock.
>
> After B **commits**:
>
> - **Read Committed:** `UPDATE 0`. The recheck asks whether $70 \ge 80$, which is false. The balance stays 70.
> - **Repeatable Read:** serialization error. The balance stays 70.
>
> After B **rolls back**, both levels report `UPDATE 1`, and the balance is 20 once A commits. B's version never counted.

#### Where each level applies

| Situation (PostgreSQL) | Read Committed | Repeatable Read |
| --- | --- | --- |
| Dirty read | prevented | prevented |
| Non-repeatable read | possible | prevented |
| Phantom when a query is repeated | possible | prevented |
| Lost update from read, compute, write | possible | second writer gets an error |
| Write skew | possible | **still possible** |

**Boundaries of this model:**

- One Read Committed statement uses one snapshot for its reading. A single `SELECT sum(balance)` will not mix earlier and later committed states. Two separate `SELECT`s can.
- The Read Committed recheck is an exception for rows being written or locked: it looks at a version newer than the statement's snapshot.
- These rules describe PostgreSQL. Other database systems may use the same level names with different behavior.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> At Read Committed, why can two identical `SELECT`s in one transaction disagree, while `SET balance = balance - 20` still preserves another session's committed subtraction?

> [!check]- Answer & Why  
> Each `SELECT` gets its own snapshot, so a commit between them becomes visible to the second.
>
> The `UPDATE` computes from the row version it actually writes. If that row changed concurrently, it waits if necessary, moves to the newest committed version, rechecks `WHERE` and then subtracts. The protection does **not** extend to a number your application calculated from an earlier `SELECT`.

> [!question] 2. Transfer to a new script  
> A table `task(id, priority)` holds `(1, 1)` and `(2, 2)`.
>
> 1. A: `BEGIN; UPDATE task SET priority = priority + 1;`
> 2. B: `BEGIN` at the chosen level, then `DELETE FROM task WHERE priority = 2;`
> 3. A: `COMMIT;`
>
> What happens to B at each level?

> [!check]- Answer & Why  
> B **waits** at both levels. Its snapshot shows row 2 with priority 2, and A has locked that row.
>
> - **Read Committed:** `DELETE 0`. Row 2 now has priority 3 and fails the recheck. Row 1 now has priority 2, but it did not match in B's snapshot, so it was never a target. The recheck does not search again for newly matching rows.
> - **Repeatable Read:** `could not serialize access due to concurrent update`. Nothing is deleted.
>
> So at Read Committed, nothing is deleted even though a priority-2 row exists both before and after A's commit.

> [!question] 3. Produce a script  
> Reset `account`. Write a script in which Repeatable Read session A gets the serialization error **without waiting**, on a row that A **never read**.

> [!check]- Answer & Why
>
| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |  |
| 2 | `SELECT balance FROM account WHERE id = 1;` |  |
| 3 |  | `UPDATE account SET balance = 60 WHERE id = 2;` |
| 4 | `UPDATE account SET balance = balance + 5 WHERE id = 2;` |  |
>
> Step 4 fails at once. Step 2 fixed one snapshot for the **whole transaction**, not only for the row it read. B's change to row 2 came later and has already committed, so there is nothing to wait for.
>
> Without step 2, A's first statement would be the `UPDATE`. Its snapshot would include 60, and it would succeed.

### Retention Anchors

**Core primitives**

- **Read Committed:** one snapshot per statement.
- **Repeatable Read:** one snapshot per transaction, taken at the first statement after `BEGIN`.
- **Serialization error:** a Repeatable Read write or row lock meets a committed change outside its snapshot.

**Causal edges**

- New snapshot → newly committed changes become visible.
- Same row, two writers → the second waits for the first to finish.
- First writer commits → Read Committed rechecks the newest version, while Repeatable Read errors.
- First writer rolls back → the second writer proceeds.
- Change already committed but outside the Repeatable Read snapshot → immediate error, no wait.

**Replay checklist** (ask at every step)

1. Which snapshot is in force?
2. Is this a plain read, or a write or row lock?
3. Is someone else's change to this row still running, committed or rolled back?

**Next:** write skew, where two transactions write *different* rows, so the same-row check in this unit never fires.
