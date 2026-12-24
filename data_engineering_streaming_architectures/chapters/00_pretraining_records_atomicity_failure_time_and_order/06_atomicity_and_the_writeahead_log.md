## Atomicity and the Write-Ahead Log

### Advance Organizer

In the last unit (ch00.it05) you saw that a **buffered write** can sit in memory and vanish in a crash, while **fsync** forces it onto disk. You also saw that **appending** to the end of a file differs from **updating in place**.

This unit uses those two facts to solve one problem: **some changes only make sense together.** Moving money means subtracting from one row *and* adding to another. A pipeline that loads data has the same need when it adds rows *and* records how far it got.

```plaintext
ch00.it05: bytes reach disk  →  THIS UNIT: several changes count together  →  next: more than one writer
```

The central idea, an append-only record of what changed, returns throughout this course in streaming systems and table formats.

**Scope for this unit:** one Postgres server, default settings, and only one program changing the data.

> [!question] Entry Prediction  
> Alice has 100 and Bob has 50. You run these two statements, each correct, to move 30:
>
> 
>
```sql
UPDATE accounts SET balance = balance - 30 WHERE name = 'alice';
UPDATE accounts SET balance = balance + 30 WHERE name = 'bob';
```
>
> The server loses power after the first statement finishes and before the second starts. After restart, what are the two balances? Write down your answer and one reason.

> [!check]- Answer & Why  
> **Alice 70, Bob 50.** Thirty has disappeared.
>
> Postgres treated each statement as a complete job of its own. The first job finished, so it was kept. Nothing told Postgres that a second statement belonged with it. The rest of this unit shows how to tell it, and how it keeps that promise through a crash.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one transfer, grouped

Set up a practice table:

```sql
CREATE TABLE accounts (name text PRIMARY KEY, balance integer NOT NULL);
INSERT INTO accounts VALUES ('alice', 100), ('bob', 50);
```

A **transaction** is a group of statements that the database treats as one unit. `BEGIN` opens it. Here is a session in `psql`, the Postgres terminal program. The `*` in the prompt means a transaction is open.

```plaintext
bank=#  BEGIN;
BEGIN
bank=*# UPDATE accounts SET balance = balance - 30 WHERE name = 'alice';
UPDATE 1
bank=*# UPDATE accounts SET balance = balance + 30 WHERE name = 'bob';
UPDATE 1
bank=*# COMMIT;
COMMIT
```

A transaction ends in one of two ways:

- **Commit** (`COMMIT`): keep *all* the changes made since `BEGIN`.
- **Rollback** (`ROLLBACK`): discard *all* the changes made since `BEGIN`.

Before you commit, a `SELECT` in this same session shows Alice at 70. That does not mean the 70 will survive. It is still provisional.

The all-or-nothing property is called **atomicity**. "Atomic" here means "cannot be left partly done."

#### Representational: three places data can be

To predict what survives a crash, you have to track where each change is.

| Place | What it holds | Survives a crash? |
| --- | --- | --- |
| Memory | Rows being changed, and notes about those changes | No |
| **Log file** on disk | Notes about changes, appended in order | Yes, once fsynced |
| **Table file** on disk | The rows themselves | Yes, once fsynced |

The log file is the **write-ahead log** (WAL). Each note in it is a **log record**. "Write-ahead" states the ordering rule: the log record reaches disk *ahead of* the matching change to the table file.

```mermaid
flowchart TD
    S["UPDATE statements"] -->|"change rows"| M["Memory: new rows<br/>(lost in a crash)"]
    S -->|"describe each change"| B["Memory: log records<br/>(lost in a crash)"]
    B -->|"at COMMIT: add commit record, then fsync"| L["Log file on disk<br/>(append only)"]
    L -->|"only then"| R["COMMIT reported to you"]
    M -->|"later, and never before the matching log records are on disk"| T["Table file on disk"]
    L -.->|"after a crash: replay the log"| T
```

One more Postgres detail makes the trace work. An `UPDATE` does not erase the old row. It writes a **new version** of the row and keeps the old one beside it. Which version counts depends on whether the transaction that wrote the new one committed.

#### Worked example: crash at every step

The database gives this transaction an ID number, say `T7`. Balances are written as (Alice, Bob).

| Step | What happens | Log records on disk | Table file on disk | Crash here, then restart |
| --- | --- | --- | --- | --- |
| 0 | Starting state | none | (100, 50) | **(100, 50)** |
| 1 | `BEGIN` | none | (100, 50) | **(100, 50)** |
| 2 | Alice updated in memory | none | (100, 50) | **(100, 50)** |
| 3 | Bob updated in memory | none | (100, 50) | **(100, 50)** |
| 4 | `COMMIT` typed; commit record created in memory | none | (100, 50) | **(100, 50)** |
| 5 | Log fsynced | Alice, Bob, commit | (100, 50) | **(70, 80)** |
| 6 | `COMMIT` printed on screen | Alice, Bob, commit | (100, 50) | **(70, 80)** |
| 7 | Later: new row versions written to table file | Alice, Bob, commit | adds (70, 80) | **(70, 80)** |

Why each region behaves this way:

- **Steps 1 to 4:** no commit record is on disk. After restart there is no proof that `T7` finished, so none of its changes count.
- **Step 5:** this is the dividing line. The disk now holds what changed *and* the fact that `T7` committed. The table file is still old, but it can be brought up to date from the log.
- **Step 6:** the message on screen changes nothing on disk. A crash just before it gives the same balances as a crash just after it.
- **Step 7:** this is housekeeping. The outcome was already decided at step 5.

No row of the last column shows (70, 50) or (100, 80).

What if the power fails *during* the fsync at step 5? The commit record either arrived whole or it did not. Each log record carries a **checksum**, a number computed from its bytes that exposes a half-written record. A damaged commit record counts as missing. You get (100, 50) or (70, 80), never a mixture.

#### Abstract: the invariant

An **invariant** is a rule that stays true at every moment.

1. **Log first.** A change may reach the table file only after its log record is on disk.
2. **One deciding point.** A transaction is committed if its commit record is on disk, and `COMMIT` is reported only after that.
3. **Recovery obeys the log.** Changes from committed transactions count. Changes from all others do not.

$$
\text{state of T's changes after restart} = \begin{cases} \text{all present} & \text{if T's commit record is on disk} \\ \text{all absent} & \text{otherwise} \end{cases}
$$

### First-Principles Mechanism & Misconceptions

#### Crash recovery: what happens at restart

**Crash recovery** is the work a database does at startup, after stopping without a clean shutdown, to make its files agree with its log.

Postgres reads the log forward from a point where the table files were known to be up to date. It reapplies any logged change that is missing from them. This is called **replay**. Row versions written by a transaction with no commit record are left unused. Later cleanup removes them.

Log records describe the resulting data, not an instruction such as "subtract 30." Postgres also tracks which records a part of the table file already reflects. So if the server crashes *during* recovery, running recovery again does not subtract Alice's 30 twice.

Here is a toy model you can run. It is much simpler than Postgres: it assumes the table file received nothing before commit.

```python
table_file = {"alice": 100, "bob": 50}

log = [                              # each entry is a fixed group of values
    ("change", "T7", "alice", 70),
    ("change", "T7", "bob", 80),
    ("commit", "T7"),
]

def recover(table, log_on_disk):
    committed = set()                # a set: a collection of distinct items
    for record in log_on_disk:       # pass 1: who committed?
        if record[0] == "commit":
            committed.add(record[1])
    result = dict(table)             # a copy of the table
    for record in log_on_disk:       # pass 2: apply committed changes only
        if record[0] == "change" and record[1] in committed:
            result[record[2]] = record[3]
    return result

for n in range(len(log) + 1):        # n = how many records reached disk
    print(n, recover(table_file, log[:n]))   # log[:n] = the first n records
```

```plaintext
0 {'alice': 100, 'bob': 50}
1 {'alice': 100, 'bob': 50}
2 {'alice': 100, 'bob': 50}
3 {'alice': 70, 'bob': 80}
```

Two of the three transfer records on disk (`n = 2`) still give the old balances. Only the third record, the commit, flips the result.

#### Optional experiment: crash a real server

Use only a throwaway local server that you started yourself.

1. In terminal A, run `BEGIN;` and both `UPDATE` statements. Do **not** commit.
2. In terminal B, stop the server abruptly and start it again:

   

   ```bash
   pg_ctl -D "$PGDATA" stop -m immediate
   pg_ctl -D "$PGDATA" start
   ```
3. Run `psql bank -c "SELECT * FROM accounts;"`. Predict before you look. The setup values should give Alice 100 and Bob 50.

The server's own message log should report that automatic recovery ran. This test kills the database but not the operating system, so it does not imitate a power cut completely.

#### Misconception 1: "Two correct UPDATEs are safe without a transaction"

> [!question] Predict  
> Without `BEGIN`, how many commits do your two `UPDATE` statements produce? Where can a crash leave the data?

> [!check]- Answer & Why  
> **Two commits.** By default, Postgres wraps each lone statement in its own transaction and commits it when it succeeds. This is called **autocommit**.
>
> **Refute:** each statement is atomic by itself, but the *pair* is not. A crash between the two commits leaves (70, 50). Both statements being correct does not help, because one of them never ran.
>
> **Repair:** put one `BEGIN` before the pair and one `COMMIT` after it. Now there is a single commit record, so a single deciding point.

#### Misconception 2: "The database rewrites table files first and logs the change afterwards"

> [!question] Predict  
> Imagine a database that did work that way, overwriting rows in place. It writes Alice's 70 over her 100 in the table file, then crashes before writing Bob's row or any log. What can it work out at restart?

> [!check]- Answer & Why  
> **Nothing useful.** The table file says (70, 50). No record says a transfer was in progress, that Alice used to have 100, or that Bob was due 30.
>
> **Refute:** logging afterwards leaves a gap in which the data has changed and nothing explains the change.
>
> **Repair:** Postgres uses the opposite order. The log record is on disk before the changed data may reach the table file. The table file is usually updated *after* `COMMIT` has been reported.
>
> Note what "write-ahead" does not mean: rows may change in **memory** before the log is fsynced. The rule governs the order in which things reach **disk**.

The order also saves time. A commit needs the log's new end to be fsynced, which is one sequential append. It does not have to wait for in-place writes at scattered positions in several table files.

#### When the promise weakens or stops

- **`fsync = off`** (a Postgres setting): after a power cut or operating system crash, the data can be corrupted.
- **`synchronous_commit = off`** (another setting): `COMMIT` can be reported before the log is on disk. A crash can lose very recent transactions. Each one is still wholly present or wholly absent.
- **Destroyed disk:** the log cannot restore anything if the disk holding it is gone.
- **Wrong statements:** atomicity keeps your changes together. It does not check that they make sense.
- **A second system:** a Postgres transaction covers only work inside that database. The contrasting cases below show this.

#### Faded example

A shop has 10 mugs in stock. Transaction `T9` records an order and reduces the stock:

```sql
BEGIN;
INSERT INTO orders VALUES (501, 'mug', 4);
UPDATE stock SET qty = qty - 4 WHERE item = 'mug';
COMMIT;
```

> [!question] Complete the table
>
| Crash happens when | Order 501 exists? | Mug quantity |
| --- | --- | --- |
| Only the `INSERT` has run; nothing is on disk | No | 10 |
| Both change records are on disk; `COMMIT` not yet typed | ? | ? |
| Commit record is in memory only | ? | ? |
| Commit record is on disk; table files are still old | ? | ? |
>
> For each row, name the fact on disk that decides it.

> [!check]- Answer & Why
>
| Crash happens when | Order 501 | Mugs | Deciding fact |
| --- | --- | --- | --- |
| Both change records on disk, no `COMMIT` | No | 10 | No commit record |
| Commit record in memory only | No | 10 | Memory is lost, so no commit record |
| Commit record on disk | Yes | 6 | Commit record exists; replay supplies the changes |
>
> The second row is the important one. **Being in the log is not the same as being committed.** The log can hold changes from a transaction that never finished.

### Contrasting Cases

All cases start at (100, 50) and try to move 30.

#### Case A: crash inside a transaction

`BEGIN`, debit Alice, crash. Result: **(100, 50)**. No commit record exists.

#### Case B: same crash point, no transaction

Debit Alice with autocommit, crash. Result: **(70, 50)**. The debit had its own commit record.

#### Case C: an error, then rollback

```plaintext
bank=#  BEGIN;
BEGIN
bank=*# UPDATE accounts SET balance = balance - 30 WHERE name = 'alice';
UPDATE 1
bank=*# UPDATE acounts SET balance = balance + 30 WHERE name = 'bob';
ERROR:  relation "acounts" does not exist
bank=!# COMMIT;
ROLLBACK
```

The table name is misspelled ("relation" means table here). The `!` shows that the transaction has failed. Postgres answers your `COMMIT` with `ROLLBACK`. Result: **(100, 50)**.

#### Case D (non-example): a mistake that is not an error

```plaintext
bank=#  BEGIN;
BEGIN
bank=*# UPDATE accounts SET balance = balance - 30 WHERE name = 'alice';
UPDATE 1
bank=*# UPDATE accounts SET balance = balance + 30 WHERE name = 'bbo';
UPDATE 0
bank=*# COMMIT;
COMMIT
```

Result: **(70, 50)**, committed and permanent. A `WHERE` filter that matches no rows is valid SQL. Atomicity did its job: it kept exactly what you asked for. Your code must check the row counts and roll back if one is wrong.

#### Case E (non-example): a second system

A **message broker** is a separate program that receives messages from some programs and passes them to others. Kafka is one example. Suppose your script must move the money *and* send the message "transfer done" to Kafka.

| Order of work | Crash between the two steps leaves |
| --- | --- |
| `COMMIT`, then send | Money moved, no message |
| Send, then `COMMIT` | Message sent, money not moved |

Neither order is safe. The Postgres commit record says nothing about what Kafka stored, and `ROLLBACK` cannot take a sent message back. Later units address this problem.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> Postgres reports `COMMIT` while the table file still holds the old balances. Explain why a crash one instant later does not lose the transfer. Use the terms *log record*, *commit record*, *fsync*, and *replay*.

> [!check]- Answer & Why  
> Before reporting `COMMIT`, Postgres fsyncs the log, including the change log records and the commit record. All of them are therefore on disk. At restart, recovery finds the commit record and replays any change missing from the table file.
>
> The table file is allowed to lag because the log already holds enough to bring it up to date.

> [!question] 2. Discrimination  
> Each case starts at (100, 50). Give the balances after restart.
>
> - **a.** Autocommit; crash after the first `UPDATE` reports success.
> - **b.** `BEGIN`, both updates, crash before `COMMIT` is typed.
> - **c.** Changes and commit record are on disk; table file is old; crash before the screen shows `COMMIT`.
> - **d.** `BEGIN`, both updates, `ROLLBACK`, then crash.
> - **e.** Alice's new row version has reached the table file, but `T7` has no commit record.

> [!check]- Answer & Why
>
> - **a. (70, 50).** The first statement committed on its own.
> - **b. (100, 50).** No commit record.
> - **c. (70, 80).** The commit record on disk decides, not the screen.
> - **d. (100, 50).** Rolled-back changes never count, before or after a crash.
> - **e. (100, 50).** Alice's old version is still there, and the new one belongs to an uncommitted transaction. A change can be in the table file and still not count.

> [!question] 3. Novel transfer  
> A pipeline loads the file `orders_07.csv` into an `orders` table. It must also set `last_file` in a `load_progress` table so that it records what has been loaded.
>
> - **a.** Write the statement structure that keeps the rows and the progress record in agreement through any crash. Placeholders for the values are fine.
> - **b.** A colleague keeps the progress in a text file beside the script instead. Does your guarantee still hold? Show why.

> [!check]- Answer & Why  
> **a.**
>
> 
>
```sql
BEGIN;
INSERT INTO orders VALUES (...), (...), (...);
UPDATE load_progress SET last_file = 'orders_07.csv' WHERE job = 'orders';
COMMIT;
```
>
> One commit record covers both, so after restart you have the new rows *and* the new progress value, or neither. Also check that the `UPDATE` reports 1 row, as Case D showed.
>
> **b. No.** The text file is outside the database transaction. If you commit and then write the file, a crash between them leaves new rows with old progress. If you write the file and then commit, a crash between them leaves progress claiming rows that are not there. This has the same shape as the Kafka case: two systems, two separate deciding points.

> [!question] 4. Spiral link to ch00.it05  
> Suppose Postgres used a buffered write for the log, skipped fsync, and then reported `COMMIT`. What could a power cut do? And why is appending to one log a cheaper thing to wait for than updating all the table files in place?

> [!check]- Answer & Why  
> The commit record could still be in the operating system's memory. The power cut would erase it, and restart would show the old balances even though you were told the transfer committed.
>
> Appending writes new bytes in sequence at the end of one file. Updating tables in place means writing to scattered positions, possibly in several files, and waiting for all of them. The log gives a durable record with less waiting at commit time.

### Retention Anchors

**Primitives**

- **Commit / rollback:** keep all of a transaction's changes, or discard all of them.
- **Atomicity:** no partly done transaction survives.
- **Write-ahead log:** an append-only record of changes that reaches disk before the table files do.
- **Crash recovery:** at restart, replay the log and count only committed work.

**Causal edges**

- Log fsynced with commit record → transaction survives a crash.
- No commit record on disk → none of its changes count.
- No `BEGIN` → each statement commits on its own → a crash can split a transfer.
- Work in a second system → outside this transaction → can disagree with the database.

**Refuted misconceptions**

- ~~Two correct `UPDATE`s are safe on their own.~~ They are two transactions.
- ~~Table files are rewritten first and logged afterwards.~~ The log reaches disk first.
- ~~In the log means committed.~~ Only the commit record decides.

**One question to ask of any pipeline:** *"Which single step decides that all of this counts, and what sits outside it?"*
