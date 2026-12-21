## PostgreSQL Row and Table Locks

### Advance Organizer

**Goal.** Given statements from three sessions, predict who runs, who waits, and whom each waiter waits for. Then confirm it on the server.

**What you already have**

- **Shared, exclusive and two-phase locking:** conflicting locks make one transaction wait, and under strict two-phase locking the important locks are kept until the transaction ends.
- **Isolation levels:** PostgreSQL defaults to Read Committed, which every trace here uses.
- **Changing data safely:** `BEGIN` opens a transaction, and `COMMIT` or `ROLLBACK` ends it.

**When to use this procedure:** a statement hangs, you are about to change a table that is in use, or your code reads a row and then updates it.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Row lock** (`SELECT ... FOR UPDATE`) | "I am about to change these rows. Other would-be changers must wait." |
| **Table lock mode** | A lock on the whole table. Its *mode* (kind) decides which other modes can be held at the same time. |
| **Lock wait queue** | The waiting line for a lock. A newcomer can be stuck behind someone who is still waiting. |

Two modes **conflict** when two different transactions cannot hold them on the same object at once.

---

> [!question] Entry Prediction  
> Table `accounts` holds Ana (id 1, balance 100).
>
> 1. Session A runs `BEGIN;` and `SELECT * FROM accounts WHERE id = 1 FOR UPDATE;`. Session B then runs a plain `SELECT` of the same row. Does B wait?
> 2. Fresh start. A runs `BEGIN;` and a plain `SELECT`, then does nothing. B runs `ALTER TABLE accounts ADD COLUMN note text;`. Then C runs a plain `SELECT`. Which of B and C wait?

> [!check]- Answer & Why
>
> 1. **B does not wait.** It reads the last committed version of the row. A row lock stops others from locking or changing the row, not from reading it.
> 2. **Both wait.** B needs the table to itself, and A still holds a lock from its `SELECT`. C would get along with A, but not with B, and B is ahead of C in line.

---

### Conceptual Why + Worked Example

#### Why there are two levels of locks

A plain `SELECT` does not need a row to stop changing, because PostgreSQL can give it the last committed version. It does need the **table** to keep existing, with a stable set of columns, while it reads. So it takes a weak table lock and no row lock.

| Statement | Table lock mode | Row locks |
| --- | --- | --- |
| `SELECT` | `ACCESS SHARE` | none |
| `SELECT ... FOR UPDATE` | `ROW SHARE` | each row returned |
| `UPDATE`, `DELETE` | `ROW EXCLUSIVE` | each row changed |
| `INSERT` | `ROW EXCLUSIVE` | no existing row |
| `CREATE INDEX` | `SHARE` | none |
| `ALTER TABLE ... ADD COLUMN`, `DROP TABLE`, `TRUNCATE` | `ACCESS EXCLUSIVE` | none |

`ROW SHARE` and `ROW EXCLUSIVE` are **table** locks, despite the word "ROW" in their names.

**Conflict matrix** (✗ means the second transaction must wait):

| Requested ↓ / Held → | ACCESS SHARE | ROW SHARE | ROW EXCL. | SHARE | ACCESS EXCL. |
| --- | --- | --- | --- | --- | --- |
| **ACCESS SHARE** | ✓ | ✓ | ✓ | ✓ | ✗ |
| **ROW SHARE** | ✓ | ✓ | ✓ | ✓ | ✗ |
| **ROW EXCLUSIVE** | ✓ | ✓ | ✓ | ✗ | ✗ |
| **SHARE** | ✓ | ✓ | ✗ | ✓ | ✗ |
| **ACCESS EXCLUSIVE** | ✗ | ✗ | ✗ | ✗ | ✗ |

Two writers are compatible at the table level, because they may be changing different rows. The row locks settle collisions on the same row.

#### The procedure

```mermaid
flowchart TD
  S["Statement arrives"] --> T{"Table mode conflicts with one held by another transaction, or queued ahead?"}
  T -- yes --> W1["Wait for table lock"]
  W1 -- "blockers gone" --> R
  T -- no --> R{"Does it lock rows?"}
  R -- no --> D["Run"]
  R -- yes --> Q{"Row locked by another transaction, or someone in line for it?"}
  Q -- yes --> W2["Wait for row lock"]
  W2 -- "blockers gone" --> D
  Q -- no --> D
  D --> H["Keep locks until the transaction ends"]
```

1. **Label** each statement with its table mode and the rows it locks.
2. **Check the table lock** against locks others hold *and* requests already waiting.
3. **Check the row locks**, if the statement takes any.
4. **Keep** every lock until `COMMIT` or `ROLLBACK`. Outside `BEGIN`, each statement is its own transaction and commits when it finishes (**autocommit**).
5. **After each transaction ends**, look at the waiters again, in line order.

#### Set up the workbench

As in your first workbench unit, use a throwaway database on the server, reached through the `psql` client.

```bash
createdb lockslab
psql -d lockslab     # run this in four separate terminal windows
```

Name three windows by running `SET application_name = 'A';` (then `'B'` and `'C'`). The fourth window is the **monitor**. Never type `BEGIN` in it.

Create the table from any window. Rerun this script to reset, after ending every open transaction.

```sql
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (
  id      int PRIMARY KEY,
  owner   text NOT NULL,
  balance int  NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1, 'Ana', 100), (2, 'Ben', 50);
```

#### The two monitor queries

The server offers two live, read-only system tables. `pg_stat_activity` has one row per connected session, and `pg_locks` lists lock entries. Each session has a **pid**, a number identifying its server process. The function `pg_blocking_pids(pid)` returns the pids that a session is waiting on.

**Query 1: who waits for whom?**

```sql
SELECT a.application_name AS session, a.state,
       a.wait_event_type, a.wait_event,
       ARRAY(SELECT b.application_name FROM pg_stat_activity b
             WHERE b.pid = ANY(pg_blocking_pids(a.pid))
             ORDER BY 1) AS blocked_by
FROM pg_stat_activity a
WHERE a.application_name IN ('A', 'B', 'C')
ORDER BY 1;
```

**Query 2: which table locks are held or requested?**

```sql
SELECT a.application_name AS session, l.mode, l.granted
FROM pg_locks l
JOIN pg_stat_activity a ON a.pid = l.pid
WHERE a.application_name IN ('A', 'B', 'C')
  AND l.locktype = 'relation'
  AND l.relation = 'accounts'::regclass   -- turns the name into the table's internal number
ORDER BY 1, 2;
```

`granted = t` (true) means the session holds the lock. `f` (false) means it is still waiting. Mode names appear in joined form, so `ACCESS SHARE` shows as `AccessShareLock`.

#### Worked Example 1: row locks

| Step | Session | Statement | Result | Why |
| --- | --- | --- | --- | --- |
| 1 | A | `BEGIN;` `SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;` | 100 | A takes `ROW SHARE` on the table and locks row 1. |
| 2 | B | `BEGIN;` `SELECT balance FROM accounts WHERE id = 1;` | 100, at once | A plain read asks for no row lock. |
| 3 | B | `SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;` | **waits** | Now B asks for the row lock that A holds. |
| 4 | C | `UPDATE accounts SET balance = balance + 5 WHERE id = 2;` | `UPDATE 1` | Row 2 is free. C autocommits. |
| 5 | C | `UPDATE accounts SET balance = balance + 5 WHERE id = 1;` | **waits** | Row 1 is held by A, and B is already in line. |

Run query 1 in the monitor. Expected output:

| session | state | wait_event_type | wait_event | blocked_by |
| --- | --- | --- | --- | --- |
| A | idle in transaction | Client | ClientRead | {} |
| B | active | Lock | transactionid | {A} |
| C | active | Lock | tuple | {B} |

- A is **idle in transaction**: it is doing nothing but still holds its locks. `Client / ClientRead` means the server is waiting for you to type.
- `wait_event_type = Lock` marks a real lock wait.
- Read `transactionid` as "waiting for another transaction to end". Read `tuple` as "waiting in line for a row".
- `blocked_by` gives the chain: C → B → A.

Query 2 shows something surprising:

| session | mode | granted |
| --- | --- | --- |
| A | RowShareLock | t |
| B | AccessShareLock | t |
| B | RowShareLock | t |
| C | RowExclusiveLock | t |

Every **table** lock is granted, yet B and C are stuck, because their problem is a **row**. PostgreSQL records a held row lock in the row's header on its page. `pg_locks` therefore does not list the rows A has locked. Query 1 is the reliable way to see row waits.

Now release the chain.

| Step | Session | Statement | Result | Why |
| --- | --- | --- | --- | --- |
| 6 | A | `UPDATE accounts SET balance = balance - 30 WHERE id = 1;` | `UPDATE 1` | A already holds the row. |
| 7 | monitor | `SELECT balance FROM accounts WHERE id = 1;` | **100** | The row is locked *and* changed, but plain reads still get the committed value. |
| 8 | A | `COMMIT;` | B returns **70** | Under Read Committed, B locks and returns the newest committed row. C still waits, now for B. |
| 9 | B | `COMMIT;` | C shows `UPDATE 1` | Row 1 becomes 75. |

**Misconception refuted:** "`FOR UPDATE` blocks other sessions' plain `SELECT`s." Steps 2 and 7 show that it does not.

#### Worked Example 2: the queue behind `ALTER TABLE`

Reset the table first.

| Step | Session | Statement | Result | Why |
| --- | --- | --- | --- | --- |
| 1 | A | `BEGIN;` `SELECT count(*) FROM accounts;` | 2 | A keeps `ACCESS SHARE` until its transaction ends. |
| 2 | B | `ALTER TABLE accounts ADD COLUMN note text;` | **waits** | `ACCESS EXCLUSIVE` conflicts with A's lock. |
| 3 | C | `SELECT count(*) FROM accounts;` | **waits** | C conflicts with B's *queued* request. |

```mermaid
flowchart RL
  C["C: SELECT, wants ACCESS SHARE"] -- "waits behind" --> B["B: ALTER TABLE, wants ACCESS EXCLUSIVE"]
  B -- "waits for" --> A["A: idle in transaction, holds ACCESS SHARE"]
  C -. "no conflict" .- A
```

Expected output from query 1:

| session | state | wait_event_type | wait_event | blocked_by |
| --- | --- | --- | --- | --- |
| A | idle in transaction | Client | ClientRead | {} |
| B | active | Lock | relation | {A} |
| C | active | Lock | relation | {B} |

Expected output from query 2:

| session | mode | granted |
| --- | --- | --- |
| A | AccessShareLock | t |
| B | AccessExclusiveLock | **f** |
| C | AccessShareLock | **f** |

Here `relation` means "waiting for a table lock". Type `COMMIT;` in A. B alters the table and autocommits, then C returns 2.

**Why have a queue at all?** Without it, a steady stream of new readers could always be holding `ACCESS SHARE`, and `ALTER TABLE` might wait forever.

**Misconception refuted:** "A waiting `ALTER TABLE` cannot delay queries that arrive after it." It holds no table lock yet, but its place in line stops C.

---

### Faded Example

Reset the table. Fill in every `?`. Steps run in order, and a statement that waits stays waiting.

| Step | Session | Statement | Table mode | Row lock | Runs or waits? | blocked_by |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A | `BEGIN;` `UPDATE accounts SET balance = balance + 1 WHERE id = 2;` | ROW EXCLUSIVE | row 2 | runs | {} |
| 2 | B | `CREATE INDEX accounts_owner_idx ON accounts (owner);` | SHARE | none | ? | ? |
| 3 | C | `SELECT * FROM accounts WHERE id = 1;` | ? | ? | ? | ? |
| 4 | C | `SELECT * FROM accounts WHERE id = 1 FOR UPDATE;` | ? | ? | ? | ? |
| 5 | C | `UPDATE accounts SET balance = 0 WHERE id = 1;` | ? | ? | ? | ? |

> [!question] Complete steps 2–5. Then say what happens, in order, when A commits.

> [!check]- Answer & Why
>
| Step | Table mode | Row lock | Outcome | blocked_by | Why |
| --- | --- | --- | --- | --- | --- |
| 2 | SHARE | none | waits | {A} | `SHARE` conflicts with A's `ROW EXCLUSIVE`. |
| 3 | ACCESS SHARE | none | runs | {} | It conflicts with neither A's lock nor B's request. |
| 4 | ROW SHARE | row 1 | runs | {} | Compatible with both, and row 1 is free. C autocommits, releasing it. |
| 5 | ROW EXCLUSIVE | row 1 | waits | {B} | It conflicts with B's queued `SHARE`, so it stops at the table check. |
>
> When A commits, B gets `SHARE`, builds the index and commits. Then C's update runs.
>
> The key point: a waiter does not block *everyone* behind it. It blocks those whose requested mode **conflicts** with its own. In step 5, A is not C's blocker, because two `ROW EXCLUSIVE` locks are compatible and the rows differ.

---

### Boundary Conditions & Failure Modes

**Plain reads are not immune to everything.** They ignore row locks, but they conflict with `ACCESS EXCLUSIVE` table locks, both held and queued ahead.

**`FOR UPDATE` locks only rows it returns.** An empty result locks no row. It also does not stop another session from inserting a new matching row, which is a phantom.

**`FOR UPDATE` protects a read-then-write only if the writers cooperate.** Suppose session X reads 100 with a plain `SELECT` and later runs `SET balance = 80`. If Y holds the row, X's update waits, then writes 80 anyway, possibly erasing Y's change. Every code path that computes a new value from an old one should read with `FOR UPDATE`, inside the same transaction as the write.

**Queue order has exceptions.** A transaction that already holds a mode gets the same mode again without waiting. In Worked Example 2, a second `SELECT` by A would run despite B's queued `ALTER`. PostgreSQL can also move a request forward when the requester already holds other locks on that table.

**A waiting schema change can stall an application.** Limit how long it may stand in line:

```sql
SET lock_timeout = '2s';
ALTER TABLE accounts ADD COLUMN note text;
```

If the lock is not obtained within 2 seconds, the statement fails with `canceling statement due to lock timeout`. It leaves the queue, and you can run it again at a quieter time. Later queries can still stall for up to those 2 seconds.

**Raw `pg_locks` output can mislead.** Without the `locktype = 'relation'` filter, row waits add `tuple` entries. A `tuple` entry with mode `AccessExclusiveLock` is about one row's waiting line, not a lock on the whole table.

**What this model leaves out.** PostgreSQL has more table modes and row-lock strengths than shown here. The procedure assumes Read Committed and tables without foreign keys. It also does not model waits between uncommitted inserts of the same unique key.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Answer on paper first, then verify in `lockslab`.

> [!question] Problem 1: three sessions  
> Start from a reset table: Ana (id 1) has 100 and Ben (id 2) has 50.
>
| Step | Session | Statement |
| --- | --- | --- |
| 1 | A | `BEGIN;` `UPDATE accounts SET balance = balance - 10 WHERE id = 2;` |
| 2 | B | `BEGIN;` `SELECT * FROM accounts WHERE id = 1 FOR UPDATE;` |
| 3 | B | `SELECT balance FROM accounts WHERE id = 2;` |
| 4 | C | `UPDATE accounts SET balance = balance + 1 WHERE id = 1;` |
| 5 | B | `UPDATE accounts SET balance = balance + 5 WHERE id = 2;` |
| 6 | A | `COMMIT;` |
| 7 | B | `COMMIT;` |
>
> (a) For steps 1–5, which statements run and which wait? What does step 3 return?  
> (b) After step 5, what is each session's `blocked_by`? Does any relation lock show `granted = f`?  
> (c) What happens at steps 6 and 7, and what are the final balances?

> [!check]- Answer & Why  
> **(a)** Steps 1, 2 and 3 run. Step 3 returns **50**, because A's change is not committed and a plain read takes no row lock. Step 4 waits, since B holds row 1. Step 5 waits, since A holds row 2.
>
> **(b)** A: `{}`. B: `{A}`. C: `{B}`. **No relation lock is ungranted.** All the table modes in use (`ROW SHARE`, `ACCESS SHARE`, `ROW EXCLUSIVE`) are compatible, so both waits are row waits. Both B and C show `transactionid`, as each is first in line for its row.
>
> **(c)** At step 6, B's update runs on the newest committed value: 40 + 5 = 45. C **still waits**, because B remains open and holds row 1. At step 7, C runs. Final balances: **Ana 101, Ben 45**.

> [!question] Problem 2: transfer to an incident  
> A website freezes. Its pages run plain `SELECT`s on `orders`. A reporting script ran one `SELECT` on `orders` 40 minutes ago inside a transaction it never ended. A deployment then started `ALTER TABLE orders ADD COLUMN coupon text;`.
>
| session | state | wait_event | blocked_by |
| --- | --- | --- | --- |
| report | idle in transaction | ClientRead | {} |
| migrate | active | relation | {report} |
| web-1 | active | relation | {migrate} |
| web-2 | active | relation | {migrate} |
>
> (a) Why are the web sessions waiting, when reads do not conflict with the report's read?  
> (b) Give two different single actions that unfreeze the website, and the cost of each.  
> (c) Would cancelling the report's *current statement* help?

> [!check]- Answer & Why  
> **(a)** They conflict with the migration's queued `ACCESS EXCLUSIVE` request, which is ahead of them. The report is the root of the chain, but the migration is their direct blocker.
>
> **(b)**
>
> - **Cancel the migration's statement** with `pg_cancel_backend(pid)`, using migrate's pid. The web reads run at once, because nothing they conflict with is left. The cost: the column is not added yet.
> - **End the report's session** with `pg_terminate_backend(pid)`, using report's pid. The migration gets its lock and runs, then the web reads run. The cost: the report's transaction is rolled back.
>
> **(c)** **No.** The report has no statement running. It is idle, and its lock belongs to the still-open transaction. Cancelling a statement does not end that transaction.
>
> To prevent a repeat, end reporting transactions promptly and set `lock_timeout` before the `ALTER TABLE`.

When you finish, end all transactions, quit the four windows, and run `dropdb lockslab`.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A statement hangs | Run query 1 and follow `blocked_by` until you reach `{}`. |
| Code reads a row, computes, then writes | `BEGIN`, `SELECT ... FOR UPDATE`, `UPDATE`, `COMMIT`. |
| A schema change on a busy table | Set `lock_timeout` and look for old open transactions. |

**Invariants**

- Plain `SELECT`: no row locks, but always an `ACCESS SHARE` table lock.
- Locks last until the transaction ends, not until the statement ends.
- A new request is checked against **held** locks and **queued** requests.

**Error traps**

- "Locked row, so nobody can read it." Plain reads can.
- "It is only waiting, so it blocks nothing." A queued request can block later ones.
- "`ROW EXCLUSIVE` locks a row." It is a table mode.
- "`pg_locks` shows no ungranted table lock, so nothing is waiting." Row waits look different, so check query 1.
