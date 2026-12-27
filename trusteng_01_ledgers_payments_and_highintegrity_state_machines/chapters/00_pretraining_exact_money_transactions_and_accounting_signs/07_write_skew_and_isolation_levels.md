## Write Skew and Isolation Levels

### Advance Organizer

In the previous unit, two sessions read the same row, each computed a new value, and one write silently erased the other. That was the **lost update**.

This unit covers a quieter failure. Two sessions write **different** rows, nothing is overwritten, and a rule about those rows still ends up broken.

| Where you are | The problem it solves |
| --- | --- |
| Lost update (done) | Two writers, **one row** |
| **Write skew (this unit)** | Two writers, **different rows, one shared rule** |
| Next | What the stored amounts mean: what a business holds and whom it owes |

You will need one word throughout. An **anomaly** is a wrong result caused by transactions overlapping, one that could not happen if they ran one at a time.

All SQL here is for PostgreSQL. The outcomes shown for the two-pocket and team-seat examples were run on PostgreSQL 16.16.

> [!question] Entry Prediction  
> A seller, Mia, has two money pockets in two rows: `sales` holds 60.00 USD and `tips` holds 40.00 USD. One pocket may go below zero, but **the two together must not**.
>
> Two sessions each withdraw 80.00 at the same moment, one from `sales` and one from `tips`. Each first adds up both pockets and proceeds only if the total is at least 80.00.
>
> Both use a stricter database setting named `REPEATABLE READ`, under which repeated reads stay the same. What is Mia's final total? Write down your answer and your reason.

> [!check]- Answer & Why  
> The total is **-60.00**. Both sessions see 100.00, both decide 80.00 is fine, and both commit. Stable reads do not help, because each session is reading a stable but outdated picture. Neither writes a row the other wrote, so this setting finds nothing to reject.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

```sql
CREATE TABLE pockets (
  seller   text   NOT NULL,
  name     text   NOT NULL,
  cents    bigint NOT NULL,   -- minor units, as a whole number
  currency text   NOT NULL,
  PRIMARY KEY (seller, name)
);
INSERT INTO pockets VALUES ('mia','sales',6000,'USD'),
                           ('mia','tips', 4000,'USD');
```

| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` | same |
| 2 | `SELECT SUM(cents) FROM pockets WHERE seller='mia';` → 10000 |  |
| 3 |  | same query → 10000 |
| 4 | `UPDATE pockets SET cents = cents - 8000 WHERE seller='mia' AND name='sales';` |  |
| 5 |  | same update, but `name='tips'` |
| 6 | `COMMIT;` succeeds |  |
| 7 |  | `COMMIT;` succeeds |

The result is `sales = -2000` and `tips = -4000`, a total of **-6000 cents**.

A check constraint cannot save you here. `CHECK (cents >= 0)` judges only the row being written. It cannot add up Mia's other rows, and our rule allows one pocket to be negative anyway.

#### Step 2: New term, transaction snapshot

A **snapshot** is the set of committed data that a read can see, fixed at one moment. A transaction also sees its own changes.

The settings differ in *when* that moment is. Suppose A reads Mia's total, then B subtracts 1000 and commits, then A reads again inside the same transaction.

| A's setting | Snapshot is taken | A's first read | A's second read |
| --- | --- | --- | --- |
| `READ COMMITTED` | fresh for **each statement** | 10000 | 9000 |
| `REPEATABLE READ` | once, at the transaction's **first statement** | 10000 | 10000 |

Note that `BEGIN` alone does not take the snapshot. The first real statement does.

#### Step 3: The picture

```mermaid
sequenceDiagram
    participant A as Session A
    participant DB as Mia's rows
    participant B as Session B
    A->>DB: read sales and tips, total 10000
    B->>DB: read sales and tips, total 10000
    Note over A,B: Each decides that taking 8000 is allowed
    A->>DB: write sales only
    B->>DB: write tips only
    A->>DB: COMMIT accepted
    B->>DB: COMMIT accepted
    Note over DB: Total is now -6000
```

Look at the arrows. Both sessions **read both rows**, but each **writes only one**. The written rows never collide.

#### Step 4: The abstract rule

**Write skew** happens when all of these are true:

1. Two overlapping transactions each **read** data that a shared rule depends on.
2. Each **decides** from what it read that its change is allowed.
3. Each **writes different rows**.
4. The write of one changes what the other had read, so at least one decision was made on facts that no longer hold.

|  | Lost update | Write skew |
| --- | --- | --- |
| Rows written | the **same** row | **different** rows |
| What goes wrong | one change disappears | every change survives, but together they break a rule |
| Question to ask | "Did we write over each other?" | "Did you change what I based my decision on?" |

### First-Principles Mechanism & Misconceptions

#### New term: isolation levels

An **isolation level** is a per-transaction setting that controls what a transaction can see of others, and which kinds of interference the database will stop. You request it when the transaction starts, for example `BEGIN ISOLATION LEVEL SERIALIZABLE;`.

| PostgreSQL level | Lost update (read in code, then write the result) | Write skew |
| --- | --- | --- |
| `READ COMMITTED` (default) | happens | happens |
| `REPEATABLE READ` | **stopped** with an error | happens |
| `SERIALIZABLE` | **stopped** with an error | **stopped** with an error |

PostgreSQL also accepts `READ UNCOMMITTED`, but treats it as `READ COMMITTED`.

#### Why the levels behave this way

**`REPEATABLE READ` guards the rows you write.** If you try to update a row that someone else changed and committed after your snapshot, you get `could not serialize access due to concurrent update`. That catches the lost update. In write skew nobody else changed the row you are writing, so nothing triggers.

**`SERIALIZABLE` also tracks what you read.** It promises that the transactions which commit produce a result matching *some* one-at-a-time order. Test that on Mia:

- If A ran fully first, B would read a total of 2000 and refuse.
- If B ran fully first, A would read 2000 and refuse.
- "Both withdraw 8000" matches neither order.

So PostgreSQL rejects one transaction with `could not serialize access due to read/write dependencies among transactions`. Both errors carry the code `40001` (an **SQLSTATE**, the database's five-character error code).

#### Worked example: retrying correctly

`SERIALIZABLE` does not make the second session wait politely and then succeed. It can **abort** a transaction, and your code must run it again. This uses `psycopg`, a Python library for PostgreSQL.

```python
from psycopg import errors, IsolationLevel

# conn was opened with autocommit=True, so transaction() controls BEGIN and COMMIT
conn.isolation_level = IsolationLevel.SERIALIZABLE

def withdraw(conn, seller, pocket, amount):
    for attempt in range(1, 6):
        try:
            with conn.transaction():
                total = conn.execute(
                    "SELECT SUM(cents) FROM pockets WHERE seller = %s",
                    (seller,)).fetchone()[0]
                if total < amount:
                    return "refused"
                conn.execute(
                    "UPDATE pockets SET cents = cents - %s "
                    "WHERE seller = %s AND name = %s",
                    (amount, seller, pocket))
            return "paid"
        except errors.SerializationFailure:
            pass  # rolled back, so go round again
    raise RuntimeError("still conflicting after 5 attempts")
```

| Choice | Causal reason |
| --- | --- |
| The `SELECT` is **inside** the loop | The old total is the thing that was wrong, so it must be read again |
| The decision is inside the transaction | The database can only protect reads that belong to the transaction |
| `try` wraps the whole `with` block | The error can arrive at any statement or at `COMMIT` |
| Attempts are limited | Endless conflict should surface as a visible failure |

When B's withdrawal from `tips` overlapped A's from `sales` in a test run, B was paid. A hit error `40001`, retried, read a total of 2000 and was refused.

A rollback undoes database changes only. It cannot take back a message your code already sent elsewhere, so keep such actions out of the retried block.

#### Faded example: your turn

> [!question] Fill the three blanks  
> A team plan allows 5 seats. Each seat is one row in `seats(team, member)`.
>
> 
>
```python
conn.isolation_level = IsolationLevel.______        # blank 1

def invite(conn, team, member):
    for attempt in range(1, 6):
        try:
            with conn.transaction():
                used = conn.execute(
                    "SELECT count(*) FROM seats WHERE team = %s",
                    (team,)).fetchone()[0]
                if used >= 5:
                    return "full"
                conn.execute(______, (team, member))  # blank 2
            return "invited"
        except errors.______:                         # blank 3
            pass
    raise RuntimeError("still conflicting")
```

> [!check]- Answer & Why
>
> 1. `SERIALIZABLE`. The two inviters insert different rows, so `REPEATABLE READ` would let both through.
> 2. `"INSERT INTO seats (team, member) VALUES (%s, %s)"`. The insert changes the count that the other transaction read.
> 3. `SerializationFailure`. This is error `40001`, and the right response is to count again from the start.

#### Three boundary conditions

- **Every transaction that can affect the rule must be `SERIALIZABLE`.** With A at `SERIALIZABLE` and B at `READ COMMITTED`, both withdrawals committed in testing and the total reached -6000.
- **The database does not know your rule.** Your code must still check the total. The level only ensures the check is not undermined by overlap.
- **Aborts can be cautious.** PostgreSQL may occasionally reject a transaction that would have been harmless. Retrying handles this too.

#### Misconception 1: "`REPEATABLE READ` rules out every anomaly"

> [!question] Predict  
> You remove the gap between reading and writing by putting the check inside the update, and run both sessions at `REPEATABLE READ`:
>
> 
>
```sql
UPDATE pockets SET cents = cents - 8000
WHERE seller = 'mia' AND name = 'sales'          -- B uses 'tips'
  AND (SELECT SUM(cents) FROM pockets
       WHERE seller = 'mia') >= 8000;
```
>
> Is Mia safe now?

> [!check]- Answer & Why  
> **Refuted:** no. In the test, each update changed 1 row, both committed, and the total reached -6000. The inner `SELECT` still reads from the transaction's snapshot, which cannot see the other session's uncommitted or later-committed change. The same happens at `READ COMMITTED`.
>
> **Repair:** one statement is enough only when the rule lives entirely in the row being updated. A rule spread over several rows needs `SERIALIZABLE` plus retry.

#### Misconception 2: "Level names mean the same in every database"

> [!question] Predict  
> Your lost-update-safe code relies on PostgreSQL's `REPEATABLE READ` raising an error. You move it to MySQL, which also has `REPEATABLE READ`. Is it still safe?

> [!check]- Answer & Why  
> **Refuted:** no. MySQL's standard storage engine, InnoDB, does not raise that error when you write back a value computed from an earlier ordinary `SELECT`. The update can overwrite the other session's committed change.
>
> **Repair:** read the documentation for your database and version, then test the overlap yourself. A level name is not a guarantee you can carry across products.

| Database | What differs |
| --- | --- |
| PostgreSQL | Default is `READ COMMITTED`. `SERIALIZABLE` stops write skew. |
| MySQL (InnoDB) | Default is `REPEATABLE READ`. In `SERIALIZABLE`, with autocommit off, plain reads also lock rows for sharing. [Inference] Write skew like Mia's would then end in a deadlock (each waiting for the other), with one transaction rolled back. |
| Oracle | A published test (2016) showed write skew getting through its `SERIALIZABLE` level. |

The SQL standard partly explains this: it describes the levels mainly by a short list of read oddities, which leaves products room to differ.

### Contrasting Cases

|  | Case A: one counter | Case B: two pockets | Case C: team seats | Non-example: two sellers |
| --- | --- | --- | --- | --- |
| Situation | Two sessions read a voucher count of 10, each writes 9 | Mia's two withdrawals | 4 of 5 seats used, two invites | Mia and Noah each withdraw from their own pockets, rules are per seller |
| Rows written | same row | different existing rows | different **new** rows | different rows |
| Shared rule? | one value | total at least 0 | at most 5 seats | **none between them** |
| Name | lost update | write skew | write skew | no anomaly |
| Lowest PostgreSQL level that stops it | `REPEATABLE READ` | `SERIALIZABLE` | `SERIALIZABLE` | nothing to stop |

Case C matters for entitlements (what a customer is allowed to use). The conflicting rows **did not exist** when the counts were read. In testing, `REPEATABLE READ` ended with 6 seats, while `SERIALIZABLE` rejected one invite and ended with 5.

The non-example shows that "different rows" alone is not enough. Write skew needs a rule that connects them.

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Why does PostgreSQL's `REPEATABLE READ` stop a lost update but allow write skew?

> [!check]- Answer & Why  
> It refuses to let you modify a row that another transaction changed and committed after your snapshot. A lost update writes that same row, so it is caught. Write skew writes a different row and only *reads* the one that changed, and this level does not reject on the basis of reads. `SERIALIZABLE` tracks those read relationships.

> [!question] 2. Discrimination  
> Name each problem and the lowest PostgreSQL level that stops it.
>
> 1. Two sessions read one campaign's `spent` column, add their grant in code, and write the result back.
> 2. Two sessions each `SUM` all grant rows, see room in the budget, and insert a new grant row.
> 3. Two sessions each record a grant for two unrelated campaigns, with separate budgets.

> [!check]- Answer & Why
>
> 1. **Lost update**, `REPEATABLE READ`. Both write the same row.
> 2. **Write skew**, `SERIALIZABLE`. The new rows differ, but each changes the sum the other relied on.
> 3. **No anomaly.** No rule connects the two writes.
>
> Cases 1 and 2 enforce the same budget. How the data is stored changes which anomaly you face.

> [!question] 3. Novel transfer  
> Payouts require **at least one approver on duty**. Ana and Ben are both on duty. At the same moment, each runs a transaction that counts approvers on duty, sees 2, and sets their own row to off duty.
>
> (a) What is this? (b) What do you change? (c) An admin script also updates this table at the default level and can take approvers off duty. Does your fix still hold?

> [!check]- Answer & Why  
> (a) Write skew: two different rows are written under one shared rule, and both can commit, leaving nobody on duty.
>
> (b) Run the count and the update in one `SERIALIZABLE` transaction, and retry the whole thing on `40001`. The retry counts 1 and must refuse.
>
> (c) No. The guarantee covers transactions that are themselves `SERIALIZABLE`. The script must use it too, and must perform the same check.

> [!question] 4. Spiral link to The Lost Update  
> Take last unit's read, compute, write code and run it at `REPEATABLE READ`. What happens to the second writer, and what must your code do?

> [!check]- Answer & Why  
> Its `UPDATE` waits if the first writer has not yet committed. Once that commit happens, or if it already has, the update fails with `could not serialize access due to concurrent update`. Your code must roll back and rerun from the **read**, because retrying only the write would reuse the outdated value.
>
> A single `SET cents = cents - 1000` also avoids the lost update at `READ COMMITTED`, since the database does the arithmetic on the current row. As Mia showed, that trick does not extend to a rule across rows.

### Retention Anchors

**Primitives**

- **Snapshot:** what committed data a read can see, fixed at a moment.
- **Isolation level:** how much overlap between transactions the database hides or rejects.
- **Write skew:** different rows written, one shared rule broken.

**Causal edges**

- Fresh snapshot per statement → values can change between your reads.
- Same row written from an old snapshot → `REPEATABLE READ` raises an error.
- Decision rests on rows someone else changes → needs `SERIALIZABLE`.
- `SERIALIZABLE` aborts → retry the **whole** transaction, including read and decision.
- Any participant at a weaker level → the guarantee for your rule is gone.

**Refuted**

- ~~`REPEATABLE READ` stops every anomaly.~~ It allows write skew.
- ~~Level names behave identically everywhere.~~ Check and test each database.
- ~~Putting the check inside the `UPDATE` always fixes it.~~ Not when the rule spans rows.

**Sources:**

- [PostgreSQL documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [MySQL Reference Manual: InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/en/innodb-transaction-isolation-levels.html)
- [Franck Pachot: Oracle serializable is not serializable](https://franckpachot.github.io/pages/2013-2018/oracle-serializable-is-not-serializable/index.html)
