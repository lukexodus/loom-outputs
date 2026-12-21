## Deadlocks and Retries

### Advance Organizer

**Goal:** Given transactions that lock rows, you will draw who is waiting for whom, reorder the statements so the waiting cannot form a circle, and state what the program must run again after an error.

**Prerequisite refreshers:**

- **Row locks:** In PostgreSQL, `UPDATE` and `SELECT ... FOR UPDATE` lock the rows they touch, and a second writer of such a row waits until the first transaction commits or rolls back.
- **Cycles:** In a directed graph, a cycle is a path that follows the arrows and returns to its starting node.

**When this procedure applies:** Use it when a transaction can **hold one lock while asking for another**, and other transactions can do the same.

All examples assume Read Committed, PostgreSQL's default isolation level. A **session** means one open `psql` connection.

> [!question] Entry Prediction  
> Run this setup in a disposable database:
>
> 
>
```sql
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (id int PRIMARY KEY, balance int NOT NULL);
INSERT INTO accounts VALUES (1, 100), (2, 100), (3, 100);
```
>
> Session A moves 10 from account 1 to account 2. Session B moves 30 from account 2 to account 1. You type the steps in this order, a few seconds apart.
>
| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `UPDATE accounts SET balance = balance - 10 WHERE id = 1;` |  |
| 3 |  | `UPDATE accounts SET balance = balance - 30 WHERE id = 2;` |
| 4 | `UPDATE accounts SET balance = balance + 10 WHERE id = 2;` |  |
| 5 |  | `UPDATE accounts SET balance = balance + 30 WHERE id = 1;` |
>
> What happens after step 5? Do both sessions wait forever?

> [!check]- Answer & Why  
> Neither waits forever. Step 4 pauses because B holds row 2. Step 5 would pause because A holds row 1, so each session needs the other to finish first.
>
> After about one second PostgreSQL notices this and raises an error in one session (in this hand-typed run, usually B). The other session's paused `UPDATE` then completes.

### Conceptual Why + Worked Example

#### 1. Draw who waits for whom

A **wait-for graph** has one node for each transaction. An arrow $X \to Y$ means "**X is waiting for Y** to release something."

| After step | A holds | B holds | New arrow | Why |
| --- | --- | --- | --- | --- |
| 2 | row 1 | nothing | none | Row 1 was free. |
| 3 | row 1 | row 2 | none | Row 2 was free. |
| 4 | row 1 | row 2 | $A \to B$ | A wants row 2. |
| 5 | row 1 | row 2 | $B \to A$ | B wants row 1. |

```mermaid
flowchart LR
    A(("A<br/>holds row 1")) -->|"wants row 2"| B(("B<br/>holds row 2"))
    B -->|"wants row 1"| A
```

The cycle $A \to B \to A$ is a **deadlock**: a circle of transactions in which each waits for the next. A lock is released when its holder ends, but no member of the circle can get far enough to commit.

#### 2. How PostgreSQL breaks the circle

When a session has waited on a lock for `deadlock_timeout` (a setting, 1 second by default), PostgreSQL checks for a cycle. If it finds one, it aborts one transaction in it, called the **deadlock victim**. The setting says when to check, not how long anyone is allowed to wait.

Session B sees something like this (detail lines shortened):

```text
ERROR:  deadlock detected
DETAIL:  Process 5102 waits for [a lock]; blocked by process 5101.
         Process 5101 waits for [a lock]; blocked by process 5102.
```

The error's five-character code, called its **SQLSTATE**, is `40P01`. Programs should test this code rather than the message text.

Aborting the victim undoes its changes and releases its locks. That is why A's step 4 now completes. Do not rely on *which* transaction is chosen; any program in the cycle must be ready to be the victim.

> **Misconception: "A deadlocked database hangs until restarted."** PostgreSQL detects a cycle among its own locks and aborts one member. During that second, a third session updating row 3 carries on normally.

#### 3. Why retrying one statement is wrong

In Session B, try another statement before ending the transaction:

```text
ERROR:  current transaction is aborted, commands ignored until end of transaction block
```

B's **whole transaction** failed, including the debit of 30 at step 3. (This describes an ordinary `BEGIN ... COMMIT` block, the only kind used here.)

Now finish: A runs `COMMIT;` and B runs `ROLLBACK;`. Balances are 90 and 110.

| What B's program does next | Account 1 | Account 2 | Account 3 | Total |
| --- | --- | --- | --- | --- |
| Runs only the failed `+30` on its own | 120 | 110 | 100 | **330** |
| Runs the whole transfer again | 120 | 80 | 100 | **300** |

The first choice creates 30 out of nothing, because the matching debit was undone.

> **Misconception: "Retrying only the failed statement is enough."** Roll back, then repeat everything from `BEGIN`, including any reads and the decisions based on them. Other transactions may have changed those values.

#### 4. Prevent the cycle with one lock order

**Consistent lock order** means every transaction asks for locks in the same agreed sequence. For this table, the rule is **lower account id first**.

A already follows it (1, then 2). B must change to credit row 1 before debiting row 2. Reset the table by rerunning the setup, then trace it:

| Step | Action | Result |
| --- | --- | --- |
| 1 | A and B both `BEGIN` | No locks yet. |
| 2 | A: `-10` on row 1 | A holds row 1. |
| 3 | B: `+30` on row 1 | B waits, holding no row: $B \to A$. |
| 4 | A: `+10` on row 2 | Succeeds because row 2 is free. |
| 5 | A: `COMMIT` | B's paused update completes. |
| 6 | B: `-30` on row 2, then `COMMIT` | Balances: 120, 80, 100. |

B still waits, but it now waits **before taking anything A needs**.

**Why this works in general:** Number each lock by its place in the agreed order, and assume each row is locked at full strength the first time. A transaction waiting in a cycle already holds a lock that the previous member wants, and it is asking for a later one. Going around the circle, the numbers would have to keep rising and still return to the start:

$$
r_1 < r_2 < \dots < r_n < r_1
$$

No number is smaller than itself, so the cycle cannot exist.

#### 5. Connect to the precedence graph

In the precedence graph, an arrow points from the transaction that must come **first** to the one that must come later. A waiter comes after the lock holder, so each wait here implies a precedence arrow in the reverse direction.

| Graph | $A \to B$ means | What it describes | What a cycle means |
| --- | --- | --- | --- |
| Precedence | A must be ordered before B | Conflicts in a schedule | No equivalent serial order exists. |
| Wait-for | A is waiting for B | Waits happening right now | Nobody in the cycle can proceed. |

In the original run, row 1 requires "A before B" and row 2 requires "B before A". Locks stop the second half of each conflict from executing, so the contradiction appears as a circle of waits.

#### 6. The complete procedure

1. List what each transaction **holds** and what it **wants**.
2. Draw an arrow from each waiter to whoever blocks it, then look for a cycle.
3. Choose one order, such as table `accounts` by ascending `id`.
4. Make **every** code path lock in that order.
5. Redraw the graph using the same timing.
6. Keep a retry for `40P01` in the program.

When a transaction must read balances before deciding what to change, lock all the rows first, in order. Here is the pattern with its retry, in Python-style pseudocode:

```python
for attempt in range(1, 4):                 # at most 3 tries
    try:
        run("BEGIN")
        rows = run("""SELECT id, balance FROM accounts
                      WHERE id IN (1, 2) ORDER BY id FOR UPDATE""")
        if balance_of(rows, 2) < 30:        # decide from fresh values
            run("ROLLBACK")
            raise NotEnoughMoney
        run("UPDATE accounts SET balance = balance - 30 WHERE id = 2")
        run("UPDATE accounts SET balance = balance + 30 WHERE id = 1")
        run("COMMIT")
        break
    except DatabaseError as error:
        run("ROLLBACK")
        if error.sqlstate != "40P01" or attempt == 3:
            raise
        sleep(short_random_pause())         # avoid colliding in step again

send_receipt()                              # only after a successful COMMIT
```

The updates may now run in either order because both rows are already locked. The receipt stays outside the loop because a database rollback cannot unsend it.

### Faded Example

Three transfers each debit one account and then credit another. All three run their first statement before any runs its second.

| Transaction | First statement locks | Second statement wants |
| --- | --- | --- |
| T1 (1 to 2) | row 1 | row 2 |
| T2 (2 to 3) | row 2 | row 3 |
| T3 (3 to 1) | row 3 | row 1 |

> [!question] Fill in the missing steps
>
> 1. Arrows: $T1 \to T2$, then $T2 \to$ ____, then $T3 \to$ ____.
> 2. Is there a deadlock? How do you know?
> 3. Which transaction breaks "lower id first", and what should its statement order be?
> 4. With that change and the same timing, what are the arrows, and who can finish first?
> 5. In the original version, T2 is chosen as the victim. What must its program run again?

> [!check]- Answer & Why
>
> 1. $T2 \to T3$ because T3 holds row 3. $T3 \to T1$ because T1 holds row 1.
> 2. Yes. $T1 \to T2 \to T3 \to T1$ is a cycle. A deadlock can involve more than two transactions, even when no pair is waiting on each other directly.
> 3. Only T3. It must credit row 1 first and debit row 3 second. T1 and T2 already take rows in ascending order.
> 4. T3 first waits for row 1 ($T3 \to T1$) and holds nothing. T1 then waits for row 2 ($T1 \to T2$). T2 gets row 3 because it is free, so T2 can finish first, followed by T1 and then T3. The arrows form a chain, not a cycle.
> 5. T2's whole transaction, from `BEGIN` through `COMMIT`: both the debit of row 2 and the credit of row 3.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **One code path ignores the order**, such as a nightly script | The cycle can form again, and a correctly written transaction may be the victim. | Apply the rule to every path, including scripts and manual repairs. |
| **One statement updates many rows** | `UPDATE ... WHERE id IN (1, 2)` does not promise a locking order. | First run `SELECT ... ORDER BY id FOR UPDATE`. |
| **A lock is strengthened later** | A and B both take `FOR SHARE` on row 1, then both try to update it. Each is blocked by the other's shared lock. One row is enough for a cycle. | If you intend to update, take `FOR UPDATE` at the start. |
| **A long wait with no cycle** | A holder sits idle inside an open transaction. This is not a deadlock, so the detector aborts nobody. | Keep transactions short. The `lock_timeout` setting can limit how long a statement waits. |
| **Table locks or queued requests** | A waiter can also be blocked by a conflicting request ahead of it in the queue. | Include that arrow in the graph, not only arrows to current holders. |
| **Retries keep failing** | Endless retrying adds load and hides the faulty lock order. | Cap the attempts, report the final error, and inspect the statements involved. |

Lock ordering prevents a cycle **only when every participant follows it**. Keep the retry even after fixing the known paths, since another path may be added or missed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A shop has two code paths.
>
> 
>
```sql
-- checkout
BEGIN;
UPDATE stock SET qty = qty - 1 WHERE sku = 7;
UPDATE customers SET points = points + 5 WHERE id = 42;
COMMIT;

-- refund
BEGIN;
UPDATE customers SET points = points - 5 WHERE id = 42;
UPDATE stock SET qty = qty + 1 WHERE sku = 7;
COMMIT;
-- the program then emails the customer
```
>
> Both run their first `UPDATE` before either runs its second.
>
> 1. Draw the wait-for graph.
> 2. State a lock order and rewrite whatever breaks it.
> 3. In the original version, refund receives `40P01`. What should its program do?
> 4. A third script runs one transaction that updates only the stock row for `sku = 7`. Can it be part of a cycle with the fixed paths?

> [!check]- Answer & Why
>
> 1. $\text{checkout} \to \text{refund}$ (wants customer 42) and $\text{refund} \to \text{checkout}$ (wants stock 7). This is a cycle. Locks on different tables can deadlock just like locks on one table.
> 2. One valid rule is "`stock` before `customers`". Refund then updates `stock` first and `customers` second. The opposite rule also works if you rewrite checkout instead. What matters is that all paths agree.
> 3. Roll back, pause briefly, and rerun the refund from `BEGIN` through `COMMIT`, with a limit on attempts. Send the email once, only after `COMMIT` succeeds. Rerunning only the stock update would add stock without removing the points.
> 4. No. While it waits for its one row it holds nothing the other two need, and once it gets the row it has no further lock to wait for.

> [!question] Transfer: a wait the database cannot see  
> A program has two threads and one in-memory mutex called `cache_lock`.
>
> - Thread 1 updates account row 1 in an open transaction, then asks for `cache_lock`.
> - Meanwhile, Thread 2 takes `cache_lock`, then tries to update account row 1.
>
> Will PostgreSQL report a deadlock? Draw the full graph and propose a fix.

> [!check]- Answer & Why  
> The full graph has a cycle: Thread 2 waits for Thread 1's row lock, and Thread 1 waits for Thread 2's mutex.
>
> PostgreSQL sees only the first arrow. The mutex lives inside your program, so from the database's side Thread 1 is merely idle in a transaction. No `40P01` is raised, and both threads can remain stuck until a timeout or outside intervention.
>
> The best fix is to hold no program mutex during database work and to request none while a transaction is open. A single order, such as "mutex before any row lock" in every thread, also prevents this cycle.
>
> `lock_timeout` is a safety net: it would make Thread 2's statement fail with a different error. Thread 2 must then both roll back and release `cache_lock`, or Thread 1 stays blocked.

### Retention Anchors

- **Arrow direction:** waiter $\to$ blocker.
- **Invariant:** waiting alone is not deadlock. A deadlock needs a cycle.
- **Decision trigger:** "I hold one lock and will ask for another" means check the order across all paths.
- **Prevention:** lock in one agreed order, at the needed strength the first time.
- **Recovery:** on `40P01`, roll back and rerun the **whole transaction**, including its reads and decisions.
- **Error trap:** perform outside actions such as emails only after `COMMIT` succeeds.
- **Limit:** PostgreSQL can detect only the waits it can see.
