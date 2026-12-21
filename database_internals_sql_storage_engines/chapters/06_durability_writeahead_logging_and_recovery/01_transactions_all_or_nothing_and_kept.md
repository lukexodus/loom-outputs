## Transactions: All or Nothing, and Kept

### Advance Organizer

In *Changing Data Safely* you used `BEGIN` and `ROLLBACK` as a safety net: make a change, inspect it, throw it away. This unit asks what that net guarantees when the computer itself fails partway through.

One fact from earlier matters here. `write()` puts data in the **page cache** (memory held by the operating system), which a power cut erases, while a successful `fsync` asks for the data to be on durable storage before it returns.

| Term | Plain meaning |
| --- | --- |
| **Transaction** | A group of statements that the database treats as one unit |
| **Commit** | End the transaction and **keep** all its changes |
| **Abort** | End the transaction and keep **none** of its changes (`ROLLBACK` is the command that asks for this) |
| **Crash** | A sudden stop with no chance to tidy up; here, assume a power cut unless stated otherwise |

This chapter is about surviving crashes. This unit states the **promise**; the units that follow explain how it is kept.

### Entry Prediction

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 1;  -- Ana, starts at 500
UPDATE account SET balance = balance + 100 WHERE id = 2;  -- Ben, starts at 300
COMMIT;
```

> [!question] Commit to an answer before reading on
>
> 1. The first `UPDATE` replies `UPDATE 1` (one row changed). Power fails before the second is sent. After restart, what are the two balances?
> 2. In another run, `COMMIT` replies successfully, and power fails one millisecond later. The changed table pages may still be only in memory. What are the balances?

> [!check]- Answer & Why
>
> 1. **Ana 500, Ben 300.** `UPDATE 1` reports that the statement ran *inside an unfinished transaction*. The transaction never committed, so none of it is kept.
> 2. **Ana 400, Ben 400.** A successful reply to `COMMIT` is a promise that the changes survive a crash. The server has to secure what it needs on storage *before* sending that reply.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: set up the accounts

Save this as `setup.sql` and run it with `psql -f setup.sql` against your disposable database.

```sql
DROP TABLE IF EXISTS account;
CREATE TABLE account (
  id      integer PRIMARY KEY,
  owner   text    NOT NULL,
  balance integer NOT NULL CHECK (balance >= 0)
);
INSERT INTO account VALUES (1, 'Ana', 500), (2, 'Ben', 300);
```

The transfer has exactly two acceptable outcomes:

- **Before** = (Ana 500, Ben 300), total 800
- **After** = (Ana 400, Ben 400), total 800

The half-done state (400, 300) has a total of 700. A transfer should never leave that behind.

#### Worked example: crash it after every step

Assume nobody else is changing these two rows.

| Crash happens... | Legal states after restart | Why |
| --- | --- | --- |
| after `BEGIN` | Before | Nothing has changed yet. |
| after the first `UPDATE` | Before | The transaction is unfinished, so the debit is discarded. |
| after the second `UPDATE` | Before | Both statements ran, but nobody committed. |
| after `COMMIT` is sent, before the reply arrives | **Before or After** | The server may or may not have finished committing. The client cannot tell. |
| after the success reply arrives | After | The server promised to keep the changes. |

Look closely at the fourth row. Inside the server there is one decisive instant when the outcome changes from "will be discarded" to "will be kept". The client cannot watch that instant. It only receives a reply afterwards, and a crash can fall between the two.

Even then, only two states are possible. You may not know **which** one you got, but you know it is not half of each.

#### Representational: the life of a transaction

```mermaid
stateDiagram-v2
    [*] --> Open : BEGIN
    Open --> Committed : COMMIT succeeds
    Open --> Aborted : ROLLBACK, failed COMMIT, crash or lost connection
    Open --> Failed : a statement raises an error
    Failed --> Aborted : ROLLBACK or COMMIT, crash or lost connection
    Committed --> [*]
    Aborted --> [*]
```

There are two final outcomes and no "partly committed" one. In PostgreSQL, a transaction in the `Failed` state can only end in abort: even typing `COMMIT` there gets the reply `ROLLBACK`.

#### Abstract: the rule

Let $B$ be the data before the transaction and $A$ the data with **all** of its changes applied. After a crash and restart:

$$
\text{legal states} =
\begin{cases}
\{B\} & \text{if COMMIT was never sent} \\
\{A, B\} & \text{if COMMIT was sent but no reply arrived} \\
\{A\} & \text{if success was reported}
\end{cases}
$$

The two properties behind this rule are:

- **Atomicity:** all of a transaction's changes take effect, or none do. ("Atomic" means "cannot be split".)
- **Durability:** once a commit has been reported as successful, its changes survive later crashes.

Atomicity rules out mixtures of $A$ and $B$. Durability rules out going back to $B$ after success was reported.

#### Faded example: a transfer with a fee

Ana has 500, Ben 300, and the Bank account 0. One transaction debits Ana 105, credits Ben 100, then credits the Bank 5.

> [!question] Fill in the missing states, written as (Ana, Ben, Bank)
>
| Crash happens... | Legal states |
| --- | --- |
| after the debit | (500, 300, 0), because the transaction is unfinished |
| after both credits, before `COMMIT` is sent | ______ |
| after `COMMIT` is sent, no reply | ______ |
| after the success reply | ______ |

> [!check]- Answer & Why
>
> - After both credits: **(500, 300, 0)**. Having run every statement is not the same as having committed.
> - `COMMIT` sent, no reply: **(500, 300, 0) or (395, 400, 5)**. The decisive instant may or may not have passed.
> - After success: **(395, 400, 5)**. Durability removes the old state from the list.
>
> The number of statements does not change the reasoning. Three changes still give only two possible states.

### First-Principles Mechanism & Misconceptions

#### Why the database has to do extra work

Storage hardware does not offer an operation that means "change both of these rows together". In a large table, Ana's and Ben's rows can sit on different pages. Those are separate writes, and a crash can leave one done and the other not, or leave a write only partly done.

A plain `write()` also only reaches the page cache. So before reporting a successful commit, the server must use `fsync` (or an equivalent call) to store enough information to reconstruct the committed changes.

Atomicity and durability are therefore guarantees that the database **builds in software** on top of less reliable operations.

This raises a puzzle. A dirty page (changed in memory, not yet written back) can reach storage at various times, possibly before its transaction commits or long after. How can the rule above still hold? That is the next unit's subject.

#### Misconception 1: "Each statement inside `BEGIN` is permanent once it succeeds"

> [!question] Predict  
> You run `BEGIN;`, then the debit, which replies `UPDATE 1`. A `SELECT` in the same session shows Ana at 400. You then type `ROLLBACK;`. What is Ana's balance?

> [!check]- Answer & Why  
> **500.** Your session could see its own unfinished change, which is why 400 looked real. `ROLLBACK` aborted the transaction, and the change was not kept.

**Refute it yourself** by ending the session in the middle of a transaction. Type these one at a time in interactive `psql`:

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 1;
SELECT pg_terminate_backend(pg_backend_pid());  -- ends your own server process
SELECT id, balance FROM account ORDER BY id;    -- run after psql reconnects
```

You will see that the connection was lost, then balances of 500 and 300. This tests a dead session, not a full server crash.

**Repair:** inside a transaction block, "the statement succeeded" means "this change is ready to be kept **if** the transaction commits".

#### Misconception 2: "ACID consistency means replicas show the same data"

**ACID** is a shorthand for four transaction properties: **A**tomicity, **C**onsistency, **I**solation (how concurrent transactions affect each other, covered later) and **D**urability. A **replica** is another server holding a copy of the data.

> [!question] Predict  
> You have one server and no replicas. Ben is credited 600 first, then Ana (balance 500) is debited 600. What happens to Ben's successful credit?

> [!check]- Answer & Why  
> **It is discarded.** The debit would make Ana's balance -100, which breaks `CHECK (balance >= 0)`. The error puts the transaction in the `Failed` state, so it can only abort, taking Ben's credit with it.

Run it:

```sql
BEGIN;
UPDATE account SET balance = balance + 600 WHERE id = 2;  -- UPDATE 1
UPDATE account SET balance = balance - 600 WHERE id = 1;  -- ERROR: check constraint
COMMIT;                                                   -- replies ROLLBACK
SELECT id, balance FROM account ORDER BY id;              -- 500, 300
```

**Repair:** the C in ACID means that a committed transaction takes the data from one **valid** state to another, where "valid" means obeying the rules (constraints, keys, and the application's own intentions). It applies with a single server. Whether replicas agree is a different question that unfortunately also uses the word "consistency".

The database enforces only rules it has been told about. The rest is the responsibility of whoever writes the transaction.

### Contrasting Cases

Each case starts from (500, 300).

| Case | What runs | What can be left behind | Lesson |
| --- | --- | --- | --- |
| **A. One transaction** | `BEGIN`, debit, credit, `COMMIT` | (500, 300) or (400, 400) | Both changes share one outcome. |
| **B. No `BEGIN`** | Debit, then credit | Also **(400, 300)** | By default each statement is its own transaction and commits on its own (**autocommit**). |
| **C. Wrong recipient** | `BEGIN`, debit, credit to `id = 3`, `COMMIT` | **(400, 300)**, committed | A missing row gives `UPDATE 0`, which is not an error. Atomic does not mean correct. |

In case C, the application should check that each `UPDATE` changed exactly one row and issue `ROLLBACK` if not.

#### Non-examples: where the guarantees stop

| Event | What happens | What you need instead |
| --- | --- | --- |
| The disk is destroyed | Committed data on it is lost. | A replica or a **backup** (a separately saved copy). A replica may lag, depending on its setup, and a plain backup lacks later commits. |
| You commit a mistaken `DELETE` | The deletion is faithfully kept. | Care before committing, or recovery from a backup |
| The app sends an email, then the transaction aborts | The email stays sent. | Do outside actions only after commit succeeds. |
| A transaction that drew an automatic ID number aborts | The number may be skipped, leaving a gap. | Do not rely on such IDs being gap-free. |

Durability also assumes that the storage device honours `fsync` and that the server is set to wait for storage before reporting success, which is PostgreSQL's default.

#### Optional experiment: crash the whole server

Use only a throwaway server that you started with `pg_ctl`. Run `setup.sql`, commit one 100 transfer, then type `BEGIN;` and a second debit, leaving it open. Find the data folder beforehand with `SHOW data_directory;` (this may require administrator rights). In another terminal, replace `DATA_DIR` with that path:

```bash
pg_ctl -D "DATA_DIR" stop -m immediate   # stop without a clean shutdown
pg_ctl -D "DATA_DIR" -l restart.log start
```

> [!question] What balances will you see after reconnecting?

> [!check]- Answer & Why  
> **400 and 400.** The committed transfer remains (durability). The open debit is absent (atomicity).
>
> **Limit of this test:** only the server software stopped. The operating system kept running, so its page cache survived. It does not show that data would survive a power cut.

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each key.

> [!question] 1. Produce the legal states  
> Start with North = 20, South = 5, and no movement record 41.
>
> 
>
```sql
BEGIN;
UPDATE stock SET qty = qty - 7 WHERE site = 'North';
UPDATE stock SET qty = qty + 7 WHERE site = 'South';
INSERT INTO movement (id, qty) VALUES (41, 7);
COMMIT;
```
>
> List the legal states for a crash (a) after the `INSERT`, before `COMMIT` is sent; (b) with `COMMIT` sent and no reply; (c) after success. Then remove `BEGIN` and `COMMIT` and list every state a crash could leave.

> [!check]- Answer & Why  
> Written as (North, South, record 41):
>
> - (a) (20, 5, absent). Nothing was committed.
> - (b) (20, 5, absent) or (13, 12, present). The outcome is unknown but still all or nothing.
> - (c) (13, 12, present). Durability.
>
> Without the block, each statement commits separately: (20, 5, absent), (13, 5, absent), (13, 12, absent) or (13, 12, present). The second loses 7 units from the records, and the third moves stock with no history of it.

> [!question] 2. Explain the mechanism  
> Why is it not enough for a server to call `write()` on the changed pages and then report success?

> [!check]- Answer & Why  
> `write()` normally leaves data in the page cache, which a power cut erases, so durability needs an `fsync` or equivalent before the reply. Atomicity needs more than that: several page writes are separate operations, so the database needs its own way to make them share one outcome.

> [!question] 3. Which guarantee, if any?
>
> 1. Power fails after a success reply, and the new values are present after restart.
> 2. Power fails between two updates in a transaction, and neither is present.
> 3. A committed transfer credits the wrong, but existing, person.
> 4. A fire destroys the only disk.

> [!check]- Answer & Why
>
> 1. **Durability:** a reported commit survived.
> 2. **Atomicity:** an unfinished transaction left no partial effect.
> 3. **Neither is violated.** The database kept exactly what was requested. The request was wrong.
> 4. **Outside crash durability.** The storage itself is gone, so another copy is needed.

> [!question] 4. Transfer to a new situation  
> One transaction inserts an order with a `PRIMARY KEY` value chosen by the app, then reduces stock. The app sends `COMMIT`, and the connection drops before any reply. What can the database contain? How can the app safely try again?

> [!check]- Answer & Why  
> It contains **both** the order and the stock reduction, or **neither**.
>
> The app can reconnect and look for that order ID. If it is there, atomicity tells you the stock reduction committed too. If it is absent, rerun the whole transaction **with the same ID**. Should the first attempt turn out to have committed after your check, the duplicate key raises an error and the retry aborts entirely, so stock is not reduced twice.
>
> Generating a new ID for the retry would remove that protection. Any confirmation email should wait until the outcome is known to be committed.

> [!question] 5. Link back to *Changing Data Safely*  
> You intend to type `BEGIN;`, run a `DELETE`, check it, then `ROLLBACK;`. You forget the `BEGIN`. What happens?

> [!check]- Answer & Why  
> With autocommit on (the `psql` default), the `DELETE` is its own transaction and commits when it succeeds. The later `ROLLBACK` only warns that no transaction is in progress. The safety net works because the change is still **uncommitted** when you abort it.

### Retention Anchors

**Primitives**

- **Commit:** keep all of the transaction's changes.
- **Abort:** keep none of them.
- **Atomicity:** no partial outcome.
- **Durability:** reported success survives a crash.

**Causal edges**

- No commit before a crash → the transaction's changes are discarded.
- `COMMIT` sent but no reply → outcome unknown, either all or nothing.
- Success reported → the changes must survive a restart.
- An error inside a PostgreSQL transaction block → the whole block ends in abort (in the cases covered here).
- No `BEGIN` under autocommit → each statement has its own outcome.

**Refuted misconceptions**

- ~~A successful statement inside `BEGIN` is permanent.~~ It waits for `COMMIT`.
- ~~ACID consistency means replicas match.~~ It concerns valid states, even on one server.

**Boundary:** crash durability does not protect against a destroyed disk. That takes replicas or backups.
