## The Write-Ahead Log in One Sitting

### Advance Organizer

A shop's database has two pipeline incidents on record:

- **The ghost order.** An order was hard-deleted at the source. Polling never saw it go, so the warehouse still counts its revenue.
- **The skipped order.** A transaction stamped `updated_at` early but committed late. The polling cursor had already moved past that time.

Polling also repeats queries against a busy database, and if those queries take row locks (for example `SELECT ... FOR UPDATE`), writers have to wait.

All three come from **asking the tables** what changed. This chapter takes another route, which is to **read what the database already wrote down while making the changes**.

```mermaid
flowchart LR
    DB[OLTP database] --> T[(Tables: current rows)]
    DB --> L[(Log: ordered history)]
    T -. polling asks .-> P[Pipeline]
    L -. log-based CDC reads .-> P
    P --> S[Dashboards, ML features, retrieval]
```

**What you need first, and why**

| You already know | Why it is needed here |
| --- | --- |
| `COMMIT` makes a transaction's changes take effect together, and `ROLLBACK` discards them (atomicity). | The log contains unfinished work, so you must know what counts. |
| A hard delete leaves no row for polling to find, which creates a ghost row. | The log is one way to see the delete. |
| A timestamp assigned before commit can become visible behind a polling cursor. | Commit order is the repair. |

**Four plain words used below**

- **Memory** is fast working space that is emptied when power fails.
- **Disk** is storage that keeps its contents without power.
- **Flush** means forcing written data all the way onto disk.
- **Crash** here means the server stops suddenly (for example, a power cut) and the disk survives.

The shop data, clock times and log numbers in this unit are invented for teaching. Statements about real products carry sources.

> [!question] Entry Prediction  
> Three transactions overlap:
>
| Time | Event |
| --- | --- |
| 10:00 | **A** starts and updates order 7 to `paid` |
| 10:01 | **B** starts and inserts order 9 |
| 10:02 | B commits |
| 10:03 | **C** starts and deletes order 8 |
| 10:04 | C rolls back |
| 10:05 | A commits |
>
> 1. A program reads the database's log. Whose changes does it report, and in what order?
> 2. Suppose instead the power fails at 10:03. Which changes by A and B still exist after restart?
>
> Write down your answers before going on.

> [!check]- Answer & Why
>
> 1. **B, then A.** C is never reported. Order follows when each transaction committed, and C did not commit.
> 2. **Only B's.** B had committed. A had not, so its change does not count, even though A started first. This assumes the default commit setting, explained below.

---

### Intuition to Formalism

#### Step 1: a ledger and a chalkboard

Picture a shop counter with two objects. A **bound ledger** only gains new numbered lines, and nobody edits an old one. A **chalkboard** shows the current value of each order, so old values are wiped and rewritten.

The rule of the counter is **write the ledger line first, then touch the chalkboard**. If someone bumps the chalkboard and smears it, the ledger still says what it should show.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![An open ledger receiving a new line beside a chalkboard where an old order value is wiped and rewritten, with an arrow from the new ledger line to the chalkboard.](Attachments/ch03_it01_v1.jpg)
*History is added to; current state is overwritten. The history line comes first.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

| Counter | Database |
| --- | --- |
| Ledger | **Write-ahead log** |
| One ledger line | One **log record** |
| Line number | **Log sequence number (LSN)** |
| Chalkboard | Table files holding current rows |

**Where the picture breaks:**

- A real log also holds lines from transactions that later roll back.
- LSNs jump instead of counting 1, 2, 3.
- Old log files are eventually removed or reused, so the log is not a permanent archive.
- The table files can lag behind the log for a while.

#### Step 2: the same story as a log

Here is the Entry Prediction written as log records.

| LSN | Transaction | Record |
| --- | --- | --- |
| 100 | A | update order 7 to `paid` |
| 140 | B | insert order 9 |
| 180 | B | **COMMIT** |
| 220 | C | delete order 8 |
| 260 | C | **ROLLBACK** |
| 300 | A | **COMMIT** |

Records from different transactions are **interleaved** (mixed together) in the order they were written. A program that reads the log for downstream use regroups them:

| Reported | Contents | Commit LSN |
| --- | --- | --- |
| 1st | B: insert order 9 | 180 |
| 2nd | A: update order 7 | 300 |
| never | C | none |

> [!question] Checkpoint 1  
> Change one thing: at 10:04, C **commits** instead of rolling back (LSN 260). List the report order.

> [!check]- Answer & Why  
> **B (180), C (260), A (300).** Sort by the LSN of each COMMIT record. C started last of the three but finished before A, so C is reported before A.

#### Step 3: the rules

1. **Write-ahead log:** the database's ordered record of its changes. In PostgreSQL, a change may reach the data files only after the log records describing it have been flushed to disk. [postgresql](https://www.postgresql.org/docs/18/wal-intro.html)
2. **LSN:** a record's position in the log. Later records have larger LSNs. In PostgreSQL it is a byte position, not a counter, so gaps are normal. [docs](https://docs.rs/crate/pgwire-replication/latest)
3. **Commit order:** committed transactions are reported in the order they committed. PostgreSQL's change reader does this for concurrent transactions, and rolled-back ones are never reported. [postgresql](https://www.postgresql.org/docs/13/logicaldecoding-output-plugin.html)
4. **Log-based change data capture (CDC):** capturing inserts, updates and deletes for other systems by reading the database's log instead of querying its tables.

---

### First-Principles Mechanism & Misconceptions

#### Why write the log first?

One transaction may change rows stored in many different places on disk. Forcing all of them to disk at every commit is slow. The log is written in one sequence, so flushing the log alone is enough to guarantee a commit, and one flush can cover many small concurrent transactions. [postgresql](https://www.postgresql.org/docs/18/wal-intro.html)

If a crash leaves the table files behind, the database redoes the missing changes from the log records. [postgresql](https://www.postgresql.org/docs/8.2/wal-intro.html)

#### What survives a crash?

By default, the server waits for the transaction's log records to reach permanent storage before reporting success. [postgresql](https://www.postgresql.org/docs/9/wal-async-commit.html)

```mermaid
flowchart TD
    A[Row changed in memory and described in a log record] --> B[COMMIT adds a commit record]
    B -->|crash here: transaction lost| C[Log flushed to disk through the commit record]
    C -->|crash here: kept, but app not told| D[App receives success]
    D -->|crash here: kept, table files repaired from log| E[Table files fully up to date]
```

The table files may be written at other moments too. The fixed rule is only that the log gets there first.

The middle crash point is your **request-acknowledgement ambiguity** again. Silence after `COMMIT` does not prove failure.

> [!question] Checkpoint 2  
> A transaction's update record is on disk. The power fails before its commit record gets there. Does the update survive?

> [!check]- Answer & Why  
> **No.** A change record alone does not make a transaction committed. Atomicity requires the whole transaction to count or none of it, and the commit record is what settles that.

#### Why commit order?

While a transaction is still open, nobody knows whether it will commit. The reader receives pieces in the order they were written and reassembles them into whole transactions. In the basic mode, it hands them on only at commit, and discards them on abort. [doxygen.postgresql.org](https://doxygen.postgresql.org/reorderbuffer_8c_source.html)[postgresql](https://postgresql.org/docs/19/logicaldecoding-streaming.html)

This matches **commit visibility order**: a change becomes visible to other transactions when it commits, so that is when it joins the reported history.

#### Misconception 1: "The log is an optional debugging trace"

- **Predict:** if the log is only for debugging, a commit should not need to wait for it.
- **Refute:** by default the commit does wait for it, and crash recovery depends on it.
- **Repair:** the log is usually the **first durable record** of a change. The text file of error messages that people read while debugging is a different thing that also happens to be called a log.

#### Misconception 2: "Changes are reported in start order"

- **Predict:** A started before B, so A should come first.
- **Refute:** B (commit LSN 180) is reported before A (commit LSN 300).
- **Repair:** ignore start times. Compare **commit** positions.

Notice a trap. The reported change records have LSNs 140 and then 100, so they go **backwards**. This is expected: change-record LSNs need not rise from one transaction to the next. Commit LSNs do rise. [docs](https://docs.rs/crate/pgwire-replication/latest)

#### Boundary conditions

- **Asynchronous commit.** If `synchronous_commit` is turned off, success can be reported before the log reaches disk, and the most recent transactions may be lost in a crash. "The app was told success" then no longer guarantees survival. [postgresql](https://www.postgresql.org/docs/19/wal-async-commit.html)
- **Very large transactions.** PostgreSQL can optionally send their pieces before commit, but they are still applied in commit order. [postgresql](https://postgresql.org/docs/19/logicaldecoding-streaming.html)
- **Setup.** PostgreSQL has to be configured before CDC tools can use its log this way, including `wal_level = logical`. [docs.hazelcast.com](https://docs.hazelcast.com/hazelcast/5.4/pipelines/cdc-database-setup)
- **Delivery.** Reading the log does **not** give you exactly-once results. If a reader writes to the sink and crashes before recording that it did, avoiding loss means sending again. Your sink still needs an idempotent write, such as an upsert guarded by a per-key version.

---

### Contrasting Cases

#### Worked example: read a crashed log

Assume default commit settings, and that every record below reached disk before the power failed.

| LSN | Transaction | Record |
| --- | --- | --- |
| 500 | T1 | update order 21 to `paid` |
| 540 | T2 | insert order 22 |
| 580 | T3 | delete order 20 |
| 620 | T3 | COMMIT |
| 660 | T1 | COMMIT |
| 700 | T2 | update order 22 to `paid` |

| Step | Action | Why |
| --- | --- | --- |
| 1 | Find the commit records: T3 at 620, T1 at 660. | Only these settle that work counts. |
| 2 | Discard all of T2, both records. | It has no commit record, and atomicity forbids keeping half. |
| 3 | Order the survivors: T3, then T1. | 620 comes before 660. T1 started writing first, which is irrelevant. |
| 4 | Report: delete order 20, then order 21 `paid`. | The delete is in the history, so the warehouse can remove the ghost order. |

> [!question] Faded example: your turn  
> Step 1 is done for you: **Y** commits at 920, **X** commits at 1040, and **Z** rolls back.
>
| LSN | Transaction | Record |
| --- | --- | --- |
| 800 | X | insert order 31 |
| 840 | Y | update order 30 |
| 880 | Z | update order 29 |
| 920 | Y | COMMIT |
| 960 | Z | ROLLBACK |
| 1000 | X | update order 31 |
| 1040 | X | COMMIT |
>
> 2. Which changes count?
> 3. In what order are they reported, including X's two changes?
> 4. What differs if the crash happens after record 1000 reaches disk but before record 1040 does?

> [!check]- Answer & Why  
> 2. X's two changes and Y's one. Z's update is discarded because Z rolled back.  
> 3. **Y** (update 30), then **X** (insert 31, then update 31). Transactions follow commit order. Inside one transaction, changes keep the order in which they were made.  
> 4. Only Y survives. Both of X's records are on disk, but its commit record is not.

#### Same word or same goal, different mechanism

| Question | PostgreSQL log reader (**example**) | MySQL log reader (**example**) | Polling `updated_at` (**non-example**) | Server error log (**non-example**) |
| --- | --- | --- | --- | --- |
| What is read? | Write-ahead log | Binary log | Current table rows | Messages for humans |
| Sees hard deletes? | Yes | Yes | No | Not a row history |
| Order comes from | Commit order | Commit order | A column's timestamp | Time messages were written |
| Log-based CDC? | Yes | Yes | No | No |

MySQL's binary log records operations in commit order. The file's name and role vary between databases, so for an unfamiliar one, find out which log it offers for CDC. [docs.redhat.com](https://docs.redhat.com/de/documentation/red_hat_integration/2020-q3/html/debezium_user_guide/debezium-connector-for-mysql)

Compared with polling, a log-based tool such as Debezium needs no "last updated" column and can capture deletes. It also avoids the load of frequent polling. [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_build_of_debezium/2.1.4/html/debezium_user_guide/high-level-overview-of-debezium)[docs.redhat.com](https://docs.redhat.com/it/documentation/red_hat_integration/2023.q4/html/debezium_user_guide/high-level-overview-of-debezium)

---

### Exit Check (Unassisted Production)

Answer each one without scrolling up.

> [!question] 1. Mechanism recall  
> The app was told "success". One second later the power fails, while the table file on disk still shows the old status. Explain why the change is not lost, and name the setting assumption you are making.

> [!check]- Answer & Why  
> With synchronous commit (the default), success is reported only after the log, including the commit record, is on disk. On restart, the database uses the log to redo what the table file is missing. If your answer relied on the table file already being updated, revisit the crash diagram.

> [!question] 2. Discrimination  
> Which of these is log-based CDC? Explain each rejection.
>
> - (a) A job queries for new `updated_at` values every five seconds, using keyset pagination.
> - (b) A program reads the database's binary log and forwards committed row changes.
> - (c) The application writes a line to its own file after each successful `COMMIT`.
> - (d) A nightly job does a full refresh.

> [!check]- Answer & Why  
> **Only (b).**
>
> - (a) reads tables. Running it more often does not make hard-deleted rows reappear.
> - (c) is a file the application keeps, not the database's log. A crash between `COMMIT` and the write loses the line, and changes made outside the application never appear.
> - (d) copies current state. A missing row reveals a delete only by comparison, and the changes in between are lost.

> [!question] 3. Novel transfer  
> A clinic database feeds a dashboard and ML features. It uses default commit settings.
>
| LSN | Time | Event |
| --- | --- | --- |
| 1200 | 09:00 | **P** updates appointment 5 |
| 1240 | 09:01 | **Q** deletes appointment 6 |
| 1280 | 09:02 | Q's commit record is flushed; Q's app is told success |
| 1320 | 09:03 | **R** inserts appointment 7 |
| 1360 | 09:04 | P's commit record is flushed |
>
> The power fails before P's app gets a reply. R never committed.
>
> (i) What survives? (ii) What is reported, in what order? (iii) Should P's app assume failure? (iv) What would `updated_at` polling miss?

> [!check]- Answer & Why  
> (i) P's update and Q's delete survive. R's insert does not, because R has no commit record.
>
> (ii) **Q, then P**, by commit LSNs 1280 and 1360. P wrote first but committed second.
>
> (iii) **No.** P committed, and only the reply was lost. The app should check the current state, or retry only with an idempotent operation.
>
> (iv) The deletion of appointment 6, because no row is left to match the query. Features built from that data would still count it.

> [!question] 4. Spiral link: the late commit  
> Explain why commit-order reporting avoids the "commit landed behind the cursor" incident. Then say what goes wrong if a consumer skips every change whose **record** LSN is lower than the largest one it has seen.

> [!check]- Answer & Why  
> A polling cursor moved by a timestamp chosen **before** commit, so a late committer could appear behind it. In commit-order reporting, a transaction takes its place when it commits, so a late committer arrives later in the history.
>
> Skipping by record LSN brings the bug back. After reading B's record at 140, the consumer would throw away A's record at 100, although A committed later and had never been processed. Progress must follow **commit** order.

If questions 3 and 4 came easily without looking back, you are ready for the next unit, which rebuilds a table from these changes. If not, redo the faded example first: find commit records, discard the rest, then sort.

---

### Retention Anchors

**Primitives**

- **Write-ahead log:** ordered change records, on disk before the matching table-file changes.
- **LSN:** a position in the log. It rises but has gaps.
- **Log-based CDC:** learn about changes by reading the log.

**Causal edges**

- Commit record flushed → the transaction survives a crash.
- No commit record on disk → none of the transaction survives.
- Default commit setting → "success" comes after the flush.
- Commit order → report order.
- Delete recorded in the log → downstream can remove the ghost row.

**Refuted**

- ~~The log is an optional debugging trace.~~ Commits and crash recovery depend on it.
- ~~Changes are reported in start order.~~ They follow commit order.
- ~~Polling `updated_at` captures deletes.~~ A deleted row cannot be found by a query.
- ~~Log-based CDC means exactly-once.~~ The sink still has to handle repeats.
