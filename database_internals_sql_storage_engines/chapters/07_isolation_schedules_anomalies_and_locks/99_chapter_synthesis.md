## Chapter 7 Synthesis: Isolation: Schedules, Anomalies and Locks

[Inference] Everything below is built from the unit anchors, not from running experiments. PostgreSQL behaviors are predictions from those anchors, and I cannot verify them without the experiments. Other database products are outside what I can verify.

**Reading order:** the map shows how the units connect, the table helps you tell look-alike ideas apart, and the practice problems deliberately mix units so you must decide which idea applies.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    OV["Overlapping transactions: less idle waiting"] --> RISK["Risk: an outcome no serial order could produce"]
    RISK --> GOAL["Goal: serializable. Same reads and same final state as some serial order"]
    GOAL --> TEST["Test: precedence graph. Arrow only for same item, different transactions, at least one write"]
    TEST -->|"cycle"| NOTCS["Not conflict-serializable"]
    TEST -->|"no cycle"| CS["Conflict-serializable, so equivalent to a serial order"]

    NOTCS --> SHAPES

    subgraph SHAPES["Recurring anomaly shapes"]
        direction TB
        DR["Dirty read: read uncommitted data"]
        NR["Non-repeatable read: same row, two answers"]
        LU["Lost update: write from a stale read"]
        PH["Phantom: set membership changes between predicate reads"]
        WS["Write skew: shared read set, different rows written"]
    end

    SHAPES --> LEVELS

    subgraph LEVELS["PostgreSQL isolation levels (per transaction)"]
        direction TB
        RC["Read Committed: fresh view per statement"]
        RR["Repeatable Read: fixed view per transaction"]
        SER["Serializable: matches some one-at-a-time order"]
    end

    RC -->|"blocks"| DR
    RR -->|"blocks"| NR
    RR -->|"blocks"| PH
    RR -->|"turns into an error"| LU
    SER -->|"only level that catches"| WS
    SER -->|"price: SQLSTATE 40001"| RETRY["Rerun the whole transaction"]

    LEVELS -.->|"machinery behind some behaviors"| LOCKS

    subgraph LOCKS["Locking machinery"]
        direction TB
        SX["S is compatible only with S. X is compatible with nothing"]
        TPL["2PL: acquire, then release, never back"]
        STRICT["Strict 2PL: X locks held to commit or abort"]
        PGL["PostgreSQL: FOR UPDATE row locks, table modes, locks last to end of transaction"]
        SX --> TPL --> STRICT
        SX --> PGL
    end

    LOCKS -->|"two transactions each hold one lock and want the other"| DL["Deadlock: cycle of waiters. SQLSTATE 40P01"]
    DL --> RETRY

    PH --> ABSENT["Rows that do not exist yet: row locks cannot cover them"]
    WS --> ABSENT
    ABSENT --> DEF["Defenses: constraint, parent-row lock, created row or table lock"]
```

**How to read it:** overlap creates risk, serializability is the goal, and the precedence graph is the test. The anomalies are recurring shapes of failure, isolation levels are promises about which shapes you won't see, locks are one mechanism behind those promises, and deadlocks and absent rows are the two places where locks run out of road.

### Side-by-Side Discrimination Table

| Confusable pair | Pick / spot **A** when… | Pick / spot **B** when… | Failure mode if confused |
| --- | --- | --- | --- |
| **Dirty read** vs **non-repeatable read** vs **phantom** | **Dirty:** the value you read could still be rolled back. | **Non-repeatable:** the *same row* gives two answers because someone *committed* between your reads. **Phantom:** a repeated *condition-based* read finds rows appearing or vanishing. | Fixing the wrong one. A fixed view stops the second and third but is irrelevant to dirty reads, which PostgreSQL never allows. |
| **Lost update** vs **write skew** | **Lost update:** two transactions write the *same row*, one from a stale read. | **Write skew:** they write *different rows* after reading a shared set. | Looking for a same-row collision in a write-skew trace, finding none, and declaring it safe. |
| **Serializable** vs **conflict-serializable** vs **strict serializable** | **Serializable:** same reads and same final state as *some* serial order (the definition). | **Conflict-serializable:** precedence graph has no cycle (a checkable test). **Strict:** also respects real-time order. | Saying "wrong outcome" for any cycle. A cycle means "not conflict-serializable", which is not necessarily a corrupted result. |
| **2PL** vs **strict 2PL** | **2PL:** acquire, then release, never acquire again after releasing. | **Strict 2PL:** X locks are held until commit or abort. | Releasing an X lock early lets others see uncommitted data. Believing either one prevents deadlocks or all anomalies is also wrong. |
| **S lock** vs **X lock** | **S:** you only read. Compatible only with other S. | **X:** you write. Compatible with no other transaction's lock. | Asking for S then X later, which can create a deadlock. Ask for the needed strength first. |
| **Row lock** vs **table lock** (PostgreSQL) | **Row lock** (`SELECT ... FOR UPDATE`): protects an existing row from competing writers. | **Table mode** (e.g. `ROW EXCLUSIVE`, plain-`SELECT` `ACCESS SHARE`): a table-level mode, whatever its name suggests. | Believing "`ROW EXCLUSIVE` locks a row", or that a locked row cannot be read at all (plain reads can). |
| **Waiting** vs **deadlock** | **Waiting:** a chain of arrows that ends at a transaction that is not waiting. | **Deadlock:** the waiter→blocker arrows form a cycle. | Treating a long wait as a deadlock, or assuming 2PL means deadlocks cannot occur. |
| **Read Committed** vs **Repeatable Read** vs **Serializable** | **RC:** fresh committed view per *statement*. | **RR:** fixed view per *transaction*. **Serializable:** results match some serial order. | Assuming RR stops write skew. A fixed view does not help when the writes land on different rows. |
| **Single-statement fix** vs **`FOR UPDATE`** | `SET x = x - 1 WHERE x > 0`: the decision and calculation live on the row being updated. | `SELECT ... FOR UPDATE`, then compute, then write: the decision depends on code or on more than that one row. | Using `FOR UPDATE` where one statement suffices (extra locking), or assuming a single statement covers a rule spanning several rows. |
| **Constraint** vs **parent-row lock** vs **created row / table lock** | **Constraint** (`UNIQUE` / `EXCLUDE`): the rule is "no two rows may clash". | **Parent-row lock:** the rule is a count or total and all writers share an existing row. **Created row / table lock:** no shared row exists. | Using `FOR UPDATE` on an empty result (it locks nothing), or relying on a lock convention that not every writer follows. |

### Interleaved Practice Set

> [!question] **Problem 1: Draw it, name it, fix it**  
> Two transactions run this schedule. Items are `A` and `B`; `R`/`W` mean read/write.  
> `R1(A) R1(B) R2(A) R2(B) W1(A) W2(B)`  
> (a) Which pairs of operations produce arrows, and what does the graph look like?  
> (b) Which anomaly shape from this chapter is this?  
> (c) What would you do in PostgreSQL to make sure this cannot commit as-is, and what must your application do when it fails?

> [!check]- Answer & Why  
> **(a)** Skip reads against reads, and skip pairs from the same transaction. That leaves two conflicting pairs:
>
> - Item `A`: `R2(A)` comes before `W1(A)`, so **T2 → T1**.
> - Item `B`: `R1(B)` comes before `W2(B)`, so **T1 → T2**.
>
> T1 → T2 → T1 is a **cycle**, so the schedule is **not conflict-serializable**. No serial order, T1 then T2 or T2 then T1, can match it. Say "not conflict-serializable", not "wrong outcome". The test is sufficient, not necessary, and the actual values were never given.
>
> **(b)** **Write skew.** Both transactions read the same set (`A`, `B`), but each writes a *different* item.
>
> **(c)** [Inference] Run these transactions at **Serializable**. A fixed view (Repeatable Read) does not help, because the writes land on different rows. At Serializable, one transaction may fail with SQLSTATE `40001`. The application must roll back and **rerun the whole transaction**, including its reads and decisions, not just the failed statement.
>
> *Units mixed: schedules, precedence graph, write skew, isolation levels.*

> [!question] **Problem 2: The ticket counter that overshoots**  
> A show has `seats = 5`. Code at the default level does: `SELECT seats` → decides in code → `UPDATE shows SET seats = <computed value>`. Two buyers run it at the same moment.  
> (a) What can go wrong, and what is it called?  
> (b) Give the smallest fix and the check your program must make afterwards.  
> (c) A "bundle" purchase locks show X's row, then show Y's row, with `SELECT ... FOR UPDATE`. Another bundle path locks Y, then X. What can happen, and what do you change?

> [!check]- Answer & Why  
> **(a)** [Inference] Both read `5`, both compute `4`, and both write `4`. Two tickets were sold but the counter dropped once: a **lost update**. The cause is the gap between the read and the write, with the decision made in program code. `BEGIN`/`COMMIT` gives atomicity, which does not by itself close that gap.
>
> **(b)** Put the operation and the rule in one statement: `UPDATE shows SET seats = seats - 1 WHERE id = ... AND seats > 0`. The operation applies to the current row, so both changes count. The `WHERE` rule is rechecked after any wait, so there is no overselling. Then **check how many rows were updated**: zero means the purchase was refused, and your program must stop. This works because the decision and calculation concern the row being updated.
>
> **(c)** Each transaction holds one lock and waits for the other's: waiter → blocker arrows form a **cycle**, which is a **deadlock**. Waiting alone would not be one. [Inference] PostgreSQL should abort one participant with `40P01`. Prevent it by locking in **one agreed order on every path** (e.g. by show id), at the needed strength the first time. On `40P01`, roll back and rerun the **whole transaction**. Send any confirmation email only **after `COMMIT` succeeds**.
>
> *Units mixed: lost updates, row locks, deadlocks and retries.*

> [!question] **Problem 3: The double-booked room**  
> Rule 1: no two bookings in the same room may overlap in time. Rule 2: a room may have at most 3 bookings per day. Each booking runs `SELECT` existing bookings → if OK, `INSERT`.  
> (a) Why can two concurrent bookings both pass the check, even at Repeatable Read?  
> (b) Why does `SELECT ... FOR UPDATE` on the existing bookings not rescue it?  
> (c) Which defense fits Rule 1, and which fits Rule 2?

> [!check]- Answer & Why  
> **(a)** The check is a **predicate read** of "all bookings in this room/time", and each transaction inserts a *different new row*. Another transaction's insert changes the set's membership (a **phantom** problem) and the decision was based on a set that changed. The two writes touch different rows, so no same-row collision is visible. [Inference] This is the write skew shape, so a fixed view alone would not catch it.
>
> **(b)** If the result is empty (no existing overlap), **no row locks are taken**, so concurrent inserts proceed. PostgreSQL row locks cannot cover rows that do not exist yet.
>
> **(c)** Use the decision flowchart. **Rule 1** is "no two rows may clash" (overlap), so use a **guard constraint** (`EXCLUDE`; `UNIQUE` for equal keys). The conflicting insert waits, and errors if the first writer commits. **Rule 2** is a count, so ask whether all writers share an existing row. If every booking path can lock the **room's parent row** first, do that, then check. If no shared row exists, create one to lock, or lock the table. A locking convention works only if **every** writer follows it. A constraint binds every writer, but only for the rule it can express.
>
> *Units mixed: phantoms, write skew, row locks, protecting absent rows.*

> [!question] **Problem 4: The statement that hangs**  
> A migration script runs a schema change on a busy table and just sits there. Soon, ordinary `SELECT`s on that table also start hanging. An engineer says: "A `SELECT` takes no locks, and `pg_locks` shows no ungranted table lock, so nothing is waiting."  
> (a) Find two errors in that reasoning.  
> (b) What should the engineer do first, and how do you make the migration safer next time?

> [!check]- Answer & Why  
> **(a)**
>
> - A plain `SELECT` takes no *row* locks but always an `ACCESS SHARE` **table** lock, and locks last until the **transaction ends**, not the statement. An old, still-open transaction that once ran a `SELECT` can still be holding it.
> - "No ungranted table lock" does not rule out waiting: row waits look different, so run the blocking query and follow `blocked_by` until you reach `{}`.
>
> There is also an effect on the new `SELECT`s. A new request is checked against **held** locks *and* **queued** requests, so a queued request can block later ones. [Inference] The migration's queued request is likely why ordinary reads pile up behind it.
>
> **(b)** Run query 1 and follow the `blocked_by` chain to its end, which identifies the old open transaction. For next time, set **`lock_timeout`** so the migration gives up instead of stalling everyone, and look for old open transactions before starting.
>
> *Units mixed: PostgreSQL row/table locks, locks held to transaction end (strict 2PL idea), waiting vs deadlock.*

### Novel Transfer Challenge

> [!question] **The coupon campaign**  
> A shop runs a promotion. Rules:
>
> 1. Each customer may redeem a given coupon code **once**.
> 2. The campaign has a **budget of 100 redemptions in total**.
> 3. A "combo" checkout redeems coupons from **two campaigns** in one transaction.
> 4. A nightly report runs `SELECT count(*)` on redemptions twice in the same transaction and finance complains the two numbers differ.
>
> Using only ideas from this chapter, say for each rule what can go wrong, which defense you would choose, and what the application must do on failure. [Inference] Label any PostgreSQL behavior you predict.

> [!check]- Answer & Why  
> **Rule 1 (once per customer per code):** this is "no two rows may clash" on an equal key. Use a **`UNIQUE` constraint** on (customer, code). A "check, then insert" would risk phantoms and write skew because the rows do not exist yet, and `FOR UPDATE` on an empty result locks nothing. The constraint binds every writer. On a unique-violation error the redemption is refused.
>
> **Rule 2 (budget of 100):** this is a count or total, not a clash. Two sub-options, based on the "shared existing row" question:
>
> - If the campaign has a counter column, the single-statement form `UPDATE campaigns SET used = used + 1 WHERE id = ... AND used < 100` puts the rule in the `WHERE` so it is rechecked after waiting. Check for **zero rows updated** and stop if so. This works because the decision and calculation concern the row being updated.
> - If you instead count redemption rows, make all writers lock the **campaign's parent row** first, then check. That works only if **every** writer follows the convention.
>
> **Rule 3 (combo across two campaigns):** two campaign rows are locked in sequence, so two combos in opposite orders can form a **cycle: a deadlock**. Lock in **one agreed order** (e.g. by campaign id) at the needed strength the first time. On `40P01`, [Inference] PostgreSQL should abort one participant; roll back and **rerun the whole transaction**, not just the failed statement. Send any "coupon applied" message only **after `COMMIT` succeeds**.
>
> **Rule 4 (report numbers differ):** at Read Committed each *statement* gets a fresh committed view, so the second `count(*)` can include rows committed between them. That is a **non-repeatable / phantom-style** difference on a predicate read. Run the report at **Repeatable Read** (fixed view per transaction) so both counts agree. [Inference] A read-only report should not need the cost of Serializable, but I cannot verify this without testing, and a level name is not portable to other products.
>
> **Why it ties together:** rules 1 and 2 are the absent-rows and shared-row defenses, rule 3 is lock ordering plus retries, and rule 4 is isolation-level choice. Notice that no single tool covers all four.
