## Isolation Levels in PostgreSQL

> [!note] Status of claims  
> Claims marked with citations come from PostgreSQL documentation pages I retrieved (versions 9.2, 15, 16 and some older pages). [Inference] Every trace outcome below (the sums, balances and errors in the tables) is deduced by me from those documented rules. I have not executed the traces; the experiment in the model section lets you check each one. I cannot verify how any other database product behaves, so this unit makes no claims about them.

### Advance Organizer

**Where we are.** Chapter 7, unit 61 of 84. Last unit (ch07.it04) covered two subtle anomalies. A **phantom** is when re-running the same filtered query finds a different set of rows. **Write skew** is when two transactions read overlapping rows, each writes a *different* row, and together they break a rule that either alone would respect.

**Prerequisite check.** We need the anomaly names first, because an isolation level is only a promise about which of them you will not see.

| Anomaly | One-line meaning |
| --- | --- |
| Dirty read | You read another transaction's change before it commits |
| Non-repeatable read | You re-read a row and find a changed value, because another transaction committed in between |
| Lost update | Two transactions read a value, compute a new one, and write it back; one write erases the other |
| Phantom | You re-run a filter and the set of matching rows differs |
| Write skew | Disjoint writes based on overlapping reads break a shared rule |

**The problem solved.** Preventing every anomaly all the time has a price: some transactions end in an error and the application must rerun them. So PostgreSQL lets each transaction choose. An **isolation level** is a per-transaction setting that names which anomalies the database promises not to show that transaction. This unit teaches three levels: **Read Committed**, **Repeatable Read** and **Serializable**.

> [!question] Entry Prediction  
> The table `accounts` has three rows with balances 100, 100, 100. You change no settings. A statement typed outside `BEGIN` is its own tiny transaction that commits immediately (*autocommit*, psql's normal behavior).
>
> 1. Session A: `BEGIN; SELECT SUM(balance) FROM accounts;` returns 300.
> 2. Session B (autocommit): `INSERT INTO accounts VALUES (4,'dave',50);`
> 3. Session A: `SELECT SUM(balance) FROM accounts;` again.
>
> (a) What does A's second query return? (b) Which of the four standard level names does PostgreSQL use when you set nothing?
>
> > [!check]- Answer & Why  
> > (a) 350. (b) Read Committed. Under Read Committed, every statement begins with a fresh view that includes everything committed up to that instant, so A's second query sees Dave's row. PostgreSQL uses Read Committed unless you request another level. If A had started with `BEGIN ISOLATION LEVEL REPEATABLE READ`, the answer to (a) would be 300. [postgresql](https://www.postgresql.org/docs/9/transaction-iso.html)[postgresql](https://www.postgresql.org/docs/16/transaction-iso.html)

### Concrete-to-Abstract Model

**Three rules about "what does a query see?"**

- **Read Committed:** each statement sees data committed before *that statement* began, plus the transaction's own uncommitted changes.
- **Repeatable Read:** a query sees the database as of the start of the transaction, so successive SELECTs in one transaction see the same data. [postgresql](https://www.postgresql.org/docs/9.2/transaction-iso.html)
- **Serializable:** the strictest level, which emulates running transactions one after another. It does this partly by failing some transactions, as the traces show. [postgresql](https://www.postgresql.org/docs/9/transaction-iso.html)

```mermaid
flowchart TD
    RU["Read Uncommitted (you can request it)"] -->|"PostgreSQL runs it as"| RC
    RC["Read Committed (default): fresh view of committed data at every statement"] -->|"freeze the view for the whole transaction"| RR["Repeatable Read: no non-repeatable reads, no phantoms, lost updates become errors"]
    RR -->|"add protection against write skew"| SER["Serializable: acts as if transactions ran one after another"]
    SER -.->|"price: some transactions end in an error"| COST["Application reruns the whole transaction"]
```

**Trace 1: the same schedule at two levels.** The table is `accounts` with balances 100, 100, 100.

| Step | Session A | Session B | A's result at Read Committed | A's result at Repeatable Read |
| --- | --- | --- | --- | --- |
| 1 | `BEGIN` (RR: `BEGIN ISOLATION LEVEL REPEATABLE READ`) |  |  |  |
| 2 | `SELECT SUM(balance)` |  | 300 | 300 |
| 3 |  | `INSERT` dave, 50 (autocommit) |  |  |
| 4 | `SELECT SUM(balance)` |  | **350** | **300** |
| 5 | `COMMIT` |  |  |  |

At Read Committed, A suffered a non-repeatable read (the sum changed), and Dave's row is a phantom. PostgreSQL's Repeatable Read blocks it. That is stricter than the SQL standard, which permits phantoms at this level, because PostgreSQL's version does not allow them. [postgresql](https://www.postgresql.org/docs/15/transaction-iso.html)

**Trace 2: a lost update.** A's application reads the balance, adds 20 itself, and writes the constant 120 back.

| Step | Session A | Session B | Read Committed | Repeatable Read |
| --- | --- | --- | --- | --- |
| 1 | `BEGIN; SELECT balance … WHERE id=1` |  | 100 | 100 |
| 2 |  | `UPDATE … SET balance = balance + 30 WHERE id=1` (autocommit) | row is now 130 | row is now 130 |
| 3 | `UPDATE … SET balance = 120 WHERE id=1` |  | succeeds | **ERROR: could not serialize access due to concurrent update** |
| 4 |  |  | A commits; final 120, B's +30 **lost** | A runs `ROLLBACK`, reruns: reads 130, writes 150 |

The error is documented: a Repeatable Read transaction is rolled back with this message if it tries to modify a row that another transaction changed and committed after it began. [Inference] Serializable behaves the same in this trace. [postgresql](https://www.postgresql.org/docs/9.2/transaction-iso.html)

Read Committed does *not* lose updates when the arithmetic happens inside the statement. If A had run `SET balance = balance + 20`, the statement would pick up the newly committed row version, and this causes no inconsistency because it affects one predetermined row. [Inference] The final balance would be 150. Lost updates at Read Committed need the new value computed *outside* the database from an earlier read. [postgresql](https://www.postgresql.org/docs/9/transaction-iso.html)

**Trace 3: write skew.** The rule is that `balance(1) + balance(2) ≥ 0`. Both start at 100. Each session checks that the sum covers a 150 withdrawal, then withdraws 150 from its own account.

| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL …; SELECT SUM(balance) … id IN (1,2)` → 200 | `BEGIN ISOLATION LEVEL …; SELECT SUM(balance) … id IN (1,2)` → 200 |
| 2 | `UPDATE … SET balance = balance - 150 WHERE id=1` | `UPDATE … SET balance = balance - 150 WHERE id=2` |
| 3 | `COMMIT` | `COMMIT` |

- **Repeatable Read:** the updates touch different rows, so [Inference] no concurrent-update error occurs. Both commit and the sum is −100.
- **Serializable:** the documentation's table lists no serialization anomaly as possible at this level. [Inference] One of the two transactions must therefore fail with SQLSTATE 40001 (a five-character error code meaning "serialization failure"). Which one, and whether the error appears at a statement or at `COMMIT`, is PostgreSQL's choice, so don't write code that depends on it. The application should abort and rerun the whole transaction from the beginning. [postgresql](https://www.postgresql.org/docs/15/transaction-iso.html)[postgresql](https://www.postgresql.org/docs/9/transaction-iso.html)

**The filled-in model.**

| Anomaly | Read Committed | Repeatable Read | Serializable |
| --- | --- | --- | --- |
| Dirty read | No | No | No |
| Non-repeatable read | **Yes** | No | No |
| Phantom | **Yes** | No | No |
| Lost update (value computed outside the statement) | **Yes** | No (error) | No (error) |
| Write skew | **Yes** | **Yes** | No (error) |

The first, second, third and fifth rows follow the documentation's table. The lost-update row is [Inference] from Trace 2.

> [!tip] Invariant  
> Moving up a level hides more anomalies from you. The cost is more transactions ending in an error that your application must handle by rerunning the whole transaction. The SQL standard only sets minimum protections per level, so a database may give more than the name promises. [postgresql](https://www.postgresql.org/docs/16/transaction-iso.html)

**Check it yourself** (a disposable database; assumes `createdb` and `psql` are installed locally):

```bash
createdb isolation_lab
psql isolation_lab     # terminal 1 = Session A
psql isolation_lab     # terminal 2 = Session B
```

```sql
-- In Session A:
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (id int PRIMARY KEY, owner text, balance int);
INSERT INTO accounts VALUES (1,'alice',100),(2,'bob',100),(3,'carol',100);
SHOW default_transaction_isolation;
```

Then replay Trace 1 once with plain `BEGIN;` and once with `BEGIN ISOLATION LEVEL REPEATABLE READ;`. Between runs, reset with `DELETE FROM accounts WHERE id = 4;`. After an error inside a transaction, type `ROLLBACK;`. When finished: `dropdb isolation_lab`.

### Worked → Faded Practice + Misconception Repair

**Worked example: pick the cheapest level for a stated invariant.**

*Invariant:* a nightly report runs `SELECT SUM(balance)` and then `SELECT COUNT(*)` to compute an average. Both numbers must describe the same moment.

1. **Name the anomaly that would break it.** If a row commits between the two queries, the sum includes it but the count does not. That is a phantom (and a changed aggregate).
2. **Check which levels permit it.** The model table shows phantoms are possible only at Read Committed.
3. **Choose the cheapest level that forbids it.** That is Repeatable Read, since Serializable adds protection this report doesn't need.
4. **Check the cost.** The report only reads. The concurrent-update error in Trace 2 arises when a transaction *modifies* a row someone else changed, so this transaction has nothing to trip on.

*Decision:* `BEGIN ISOLATION LEVEL REPEATABLE READ;` for the report.

> [!question] Faded step: your turn  
> *Invariant:* a room may have at most one booking per time slot. Table `bookings(room, slot, who)`. Each of two users' transactions runs:
>
> 1. `SELECT COUNT(*) FROM bookings WHERE room = 1 AND slot = '10:00'` (both get 0)
> 2. `INSERT INTO bookings VALUES (1, '10:00', <me>)`, then `COMMIT`.
>
> Step 1 (given): the predicate read in step 1 and the inserts in step 2 are the pieces. Complete the rest: (3) Which anomaly can produce two bookings? (4) Is Repeatable Read enough? (5) Which level do you choose, and what must the application do on error?
>
> > [!check]- Answer & Why  
> > (3) Write skew. Each transaction's view shows 0 bookings, and each inserts a *different new row*, so they do not collide on any single row. (4) No. A fixed view for the whole transaction guarantees each one keeps seeing 0, which is exactly what lets both proceed. Repeatable Read still permits write skew. (5) Serializable, because it is the level whose documented guarantee excludes every serialization anomaly. The application must rerun the whole transaction when it receives SQLSTATE 40001. On the rerun, the loser sees 1 booking and declines.

> [!question] Misconception repair 1  
> A teammate says: "PostgreSQL is Serializable by default, so we never see anomalies." Is this true? How would you check in one command?
>
> > [!check]- Answer & Why  
> > False. The default is Read Committed, which allows non-repeatable reads, phantoms, lost updates and write skew (see the model table). Check with `SHOW default_transaction_isolation;`. The false belief likely comes from assuming a database ships with its safest setting. Safer levels cost reruns, so the default is the cheaper one.

> [!question] Misconception repair 2  
> Session A: `BEGIN; UPDATE accounts SET balance = 0 WHERE id = 3;` (uncommitted). Session B: `BEGIN ISOLATION LEVEL READ UNCOMMITTED; SELECT balance FROM accounts WHERE id = 3;`. A reader hopes to "peek at in-flight changes". What does B get?
>
> > [!check]- Answer & Why  
> > 100, the committed value. PostgreSQL accepts the name Read Uncommitted but runs it as Read Committed, so dirty reads never happen. The standard *allows* dirty reads at that level, but allowing is not requiring. Run `ROLLBACK;` in A afterwards. [postgresql](https://www.postgresql.org/docs/15/transaction-iso.html)

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In Trace 2, why does Repeatable Read raise an error instead of letting A's `SET balance = 120` succeed? Explain using what A's view contains.
>
> > [!check]- Answer & Why  
> > A's whole transaction works from a view in which the balance is 100. Its computed 120 is only correct if the row is still 100. B has since committed a change to 130 that A never saw. Writing 120 would silently erase that change, which is a lost update. Failing is the only way to keep A's frozen view consistent with what it writes. The error tells the application to start over, so the rerun reads 130 and computes 150.

> [!question] Novel application  
> Two buyers each run `SELECT stock FROM items WHERE id = 7` (stock is 1), and the app sees "1 left, OK". Each then runs `UPDATE items SET stock = stock - 1 WHERE id = 7`. Which of the three levels let *both* purchases succeed, and what is the final stock there?
>
> > [!check]- Answer & Why  
> > Only Read Committed. Buyer B's update affects the row after A commits; at this level the statement re-evaluates `stock - 1` on the newly committed row, giving 0 − 1 = **−1**. The "is stock available?" check lived in the app, using a read that had gone stale. [Inference] At Repeatable Read and Serializable, B's update fails with the concurrent-update error; on the rerun, B reads 0 and declines. The point: an atomic expression protects the *arithmetic* but not a *decision* made from an earlier read.

> [!question] Boundary  
> A colleague says: "We ran at REPEATABLE READ on our old database, so it's the same here." What do you tell them?
>
> > [!check]- Answer & Why  
> > The name is a label for a guarantee, and guarantees differ. The standard defines only minimums, so a product may exceed them. PostgreSQL's Repeatable Read is stricter than the standard's (no phantoms) yet still allows write skew. Even within PostgreSQL, older documentation said that requesting Repeatable Read actually gave Serializable, while later versions implement three distinct levels. I cannot verify other products here, so check each product's documentation and test your invariants. [stuff.mit.edu](https://stuff.mit.edu/afs/sipb/project/postgres-8.2/OldFiles/doc/html/transaction-iso.html)[postgresql](https://www.postgresql.org/docs/9.2/transaction-iso.html)

### Retention Anchors

**Core primitives**

- An isolation level is a per-transaction promise about which anomalies you won't see.
- Read Committed (default): fresh committed view per *statement*. Repeatable Read: fixed view per *transaction*. Serializable: results match some one-at-a-time order.
- Read Uncommitted is accepted but behaves as Read Committed, so dirty reads never occur.

**Causal edges**

- A fixed view blocks non-repeatable reads and phantoms. It forces an error when you try to overwrite a row that changed after your view was fixed, which turns lost updates into errors.
- Write skew survives a fixed view, because the writes land on different rows. Only Serializable catches it.
- More protection means more rerun-the-whole-transaction errors (SQLSTATE 40001).

**Boundary conditions**

- The lost-update risk at Read Committed applies to *computed outside, written back* values, not to `SET x = x + n`.
- Traces here are [Inference] from the documentation, so verify them with the experiment.
- A level name is not portable. PostgreSQL's differs from the standard's and from its own older versions. I cannot verify other products.

**Next:** ch07.it06 begins explaining the machinery behind some of these behaviors, starting with how transactions take turns on data through locking.
