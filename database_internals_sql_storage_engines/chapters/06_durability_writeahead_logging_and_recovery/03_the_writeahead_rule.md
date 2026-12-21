## The Write-Ahead Rule

### Advance Organizer

**Where you are.** You know that a database may write a changed page to storage before its transaction commits (**steal**), and may report a commit before writing the changed pages (**no-force**). This unit supplies the ordering rules that make both safe.

**Refreshers.**

- **Steal and no-force:** steal creates a duty to **undo** unfinished changes after a crash, and no-force creates a duty to **redo** committed changes.
- **`write()` and `fsync`:** `write()` may only place bytes in the operating system's page cache (memory), while a successful `fsync` is what makes them survive a power cut.

**The problem.** A power cut can strike between any two steps. Which order of steps always leaves enough on storage to repair the data?

**Assumptions for this unit.** "Crash" means a power cut. Each page write and each log entry that reaches storage arrives whole (the next unit revisits this). No two transactions change the same row at the same time.

> [!question] Entry Prediction  
> A database keeps a **log**, a file it only adds to at the end. An uncommitted transaction changes a balance from 100 to 70. The database then does this:
>
> 1. `write()` a note "balance was 100, now 70" to the log file.
> 2. `write()` the changed data page to the data file.
> 3. The power fails.
>
> The note was written first. Can the database **always** restore 100 after restart? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Neither `write()` was followed by `fsync`, so both may have been sitting in memory. The operating system can send cached data to storage on its own, in either order. It may have saved the data page (70) and lost the note (100). Then nothing records the old value.
>
> Calling `write()` in the right order does not make the bytes **arrive** in that order.

---

### Concrete-to-Abstract Model

#### A grounded case

Transaction T1 moves 30 from account A to account B.

| Account | Lives on | Before | After |
| --- | --- | --- | --- |
| A | page 7 | 100 | 70 |
| B | page 9 | 50 | 80 |

The two pages may reach storage at different times. A crash in between could leave A = 70 and B = 50, so 30 disappears. The database therefore describes each change in the log.

#### Primitive 1: the log record

A **log record** is one entry in the log. For a change, it holds:

- which transaction made it,
- where the change is (page and slot),
- the **before image**: the old value, used to **undo**,
- the **after image**: the new value, used to **redo**.

| LSN | Transaction | Where | Before image | After image |
| --- | --- | --- | --- | --- |
| 101 | T1 | page 7, A | 100 | 70 |
| 102 | T1 | page 9, B | 50 | 80 |
| 103 | T1 | COMMIT | none | none |

The last entry is a **commit record**. It contains no balance. It states that T1 committed.

Real systems differ in what their records contain. This before-and-after design is the general model, and PostgreSQL does not follow it exactly.

#### Primitive 2: LSN and page LSN

The **LSN** (log sequence number) is a record's position in the log. Later records have larger LSNs. Here they are small counting numbers. Real systems often use a byte position in the log.

Each data page also stores a **page LSN**: the LSN of the latest record that changed that page. After record 101, page 7 has page LSN 101. It answers one question: *how much of the log must be safe before this page may leave memory?*

The database also tracks the **flushed LSN**: every record up to this number is known to be durable. To **flush the log through 101** means to `write()` all records up to 101, call `fsync`, and wait for success. The durable log is treated as an unbroken run from the beginning, so one number describes it.

#### Primitive 3: the write-ahead rule

> **Before the database calls `write()` on a changed data page, the log must be durable through that page's page LSN.**

$$
\text{pageLSN}(P) \le \text{flushedLSN} \quad \text{before write() of page } P
$$

This protects **undo**. If an uncommitted value can be on storage, its before image is already there.

Notice the two pessimistic assumptions:

| Item | After `write()` but before `fsync`, assume... | Because |
| --- | --- | --- |
| Log record | it may be **lost** | you cannot rely on it |
| Data page | it may **already be on storage** | the operating system can save it at any moment |

So the log flush must **finish** before the page's `write()` even starts.

#### Primitive 4: the commit record flush

> **Before the database tells the client "committed", the log must be durable through that transaction's commit record.**

$$
\text{commitLSN}(T) \le \text{flushedLSN} \quad \text{before reporting that } T \text{ committed}
$$

Here $\text{commitLSN}(T)$ means the LSN of T's commit record. This protects **redo**. The after images and the fact of the commit are safe, even if no data page has been written.

#### The structure

Each arrow means "must happen before".

```mermaid
flowchart TD
    A["Record 101 appended in memory<br/>page 7 changed, page LSN = 101"] --> F1["Log durable through 101"]
    F1 -->|write-ahead rule| W7["write() page 7"]
    A --> B["Record 102 appended in memory<br/>page 9 changed, page LSN = 102"]
    B --> F2["Log durable through 102"]
    F2 -->|write-ahead rule| W9["write() page 9"]
    B --> C["Commit record 103 appended in memory"]
    C --> F3["Log durable through 103"]
    F3 -->|commit record flush| ACK["Tell client: T1 committed"]
```

One flush through 103 also satisfies "through 101" and "through 102".

The **missing** arrows matter too. Nothing connects "write page 9" with "tell client". Either may happen first.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: T1, step by step

Start: flushed LSN = 100. Storage holds A = 100 and B = 50.

| Step | Action | Flushed LSN after | Why |
| --- | --- | --- | --- |
| 1 | Append 101. Set A = 70 in memory. Page 7 LSN = 101. | 100 | Only memory changed, so no rule applies yet. |
| 2 | Page 7 is chosen for eviction. Test: is 101 ≤ 100? **No.** | 100 | Writing now could save 70 without saving 100. |
| 3 | Flush log through 101. | 101 | The before image is now safe. |
| 4 | `write()` page 7. | 101 | 101 ≤ 101. T1 is uncommitted, which steal permits. |
| 5 | Append 102. Set B = 80 in memory. Page 9 LSN = 102. | 101 | Only memory changed. |
| 6 | Append commit record 103. | 101 | The record is only in memory, so T1 is **not yet** committed. |
| 7 | Flush log through 103. | 103 | T1 is now durably committed. |
| 8 | Tell the client "committed". | 103 | 103 ≤ 103. |
| 9 | Later, `write()` page 9. | 103 | 102 ≤ 103. No-force permits the delay. |

Now cut the power at different points.

| Power cut after | Durable log ends at | A, B on storage | Recovery must |
| --- | --- | --- | --- |
| step 1 | 100 | 100, 50 | do nothing for T1 |
| step 4 | 101 | 100 **or** 70, and 50 | undo: set A = 100 |
| step 6 | 101 | 100 or 70, and 50 | undo: set A = 100 |
| step 8 | 103 | 100 or 70, and 50 | redo: set A = 70, B = 80 |

You do not need to know whether page 7 arrived. Setting a balance to a stated value gives the right result either way.

If the power fails **during** step 7, record 103 may or may not survive. The client has heard nothing, and either a complete commit or a complete undo is correct. If 103 does survive, T1 is committed even though the client never got the reply.

#### Faded example: you fill the gaps

T2 records a sale. Stock on page 4 goes from 10 to 8. An order count on page 6 goes from 3 to 4. Flushed LSN starts at 204.

> [!question] Complete blanks (a) to (e)
>
> 1. Append 205 (stock 10 → 8). Page 4 LSN = **(a)**.
> 2. Append 206 (count 3 → 4). Page 6 LSN = 206.
> 3. Page 6 must be evicted. First flush the log through at least **(b)**.
> 4. `write()` page 6.
> 5. Append commit record 207.
> 6. Before telling the client, flush through at least **(c)**.
>
> If the power fails right after step 4, the durable log includes new records **(d)**, and recovery must **(e)**.

> [!check]- Answer & Why
>
> - **(a) 205.** The page LSN is the latest record that changed this page.
> - **(b) 206.** Page 6's page LSN is 206. Flushing through 206 also makes 205 durable.
> - **(c) 207.** The commit record itself must be durable.
> - **(d) 205 and 206.**
> - **(e) Undo both changes:** set stock to 10 and count to 3. No commit record survived. Page 4 was never written, so setting it to 10 is harmless. Page 6 may hold 4, so its before image is essential.

#### Misconception 1: "The log is a diagnostic text file, so it is safe to delete"

Take T1 just after step 8. The client has been told "committed". Delete the log, then cut the power. Storage may hold **A = 70 and B = 50**. The total is 120 instead of 150, and the after image B = 80 is gone.

The write-ahead log is **part of the database's data**. It is different from the server's text file of status and error messages, which people also call a "log".

In PostgreSQL, the write-ahead log lives in the `pg_wal` directory in a binary format. Never delete files there by hand. PostgreSQL removes or reuses old files itself once it no longer needs them.

#### Misconception 2: "Logging must make commits slower than forcing the data pages"

Suppose a transaction changes rows on 3 scattered pages. These costs are **invented for the arithmetic**: 4 ms per random page write, 0.1 ms to append a few small records in sequence, and 2 ms per `fsync`. Writes happen one after another.

| Commit method | What the client waits for | Time |
| --- | --- | --- |
| Force the pages | 3 × 4 ms + 2 ms | **14 ms** |
| Flush the log | 0.1 ms + 2 ms | **2.1 ms** |

Forcing writes 3 × 8 KiB = 24 KiB to scattered places. The log adds perhaps a few hundred bytes at one end.

Forcing also fails to give atomicity on its own. A crash after page 1 of 3 leaves a partial change, so you would still need information to undo it.

**Where the advantage shrinks:** the pages still have to be written eventually, so logging does add total bytes. For a huge change that rewrites many neighboring pages, the log is large too and the gap can narrow or disappear.

#### Optional experiment: watch the log grow

Run this in `psql` on your disposable database. `\gset` saves a query result into a `psql` variable.

```sql
CREATE TABLE wal_demo (id int PRIMARY KEY, balance int);
INSERT INTO wal_demo VALUES (1, 100);
SELECT pg_current_wal_insert_lsn() AS start_lsn \gset
UPDATE wal_demo SET balance = 70 WHERE id = 1;
SELECT pg_wal_lsn_diff(pg_current_wal_insert_lsn(), :'start_lsn') AS log_bytes;
DROP TABLE wal_demo;
```

Expect a number above zero: the log position moved forward. The exact size varies, and other activity on the server counts too. This shows that LSNs advance. It does not test crash safety.

---

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] 1. Explain the cause  
> A classmate says, "The write-ahead rule already flushes log records before pages, so a commit needs no flush of its own." Explain the error using a crash.

> [!check]- Answer & Why  
> The write-ahead rule only forces a flush **when a page is about to be written**. Under no-force, a transaction can commit before any of its pages is written, so that rule may never have triggered.
>
> Its change records and commit record could all be in memory when the client hears "committed". A power cut then erases them, and the committed change is lost.
>
> The write-ahead rule protects the ability to **undo**. The commit record flush protects the promise to **redo**.

> [!question] 2. Find and repair the unsafe steps  
> Flushed LSN starts at 300. T3 and T4 change different rows.
>
> 1. Append 301: T3 changes page 2, stock 40 → 35.
> 2. Append 302: T4 changes page 5, price 9 → 12.
> 3. `write()` records 301 and 302 to the log file.
> 4. `write()` page 2.
> 5. `fsync` the log file.
> 6. Append 303: T4 changes page 2, quantity 7 → 6.
> 7. Append 304: T4 COMMIT.
> 8. Tell T4's client "committed".
> 9. Flush the log through 304.
> 10. `write()` page 2.
> 11. `write()` page 5.
>
> Reject each unsafe step, give the crash that exposes it, and state a corrected order.

> [!check]- Answer & Why  
> **Step 4 is unsafe.** Page 2 has page LSN 301, but flushed LSN is still 300. A power cut after step 4 could keep stock = 35 and lose record 301. T3 is uncommitted, and nothing says the old stock was 40. **Repair:** do step 5 before step 4.
>
> **Step 8 is unsafe.** Commit record 304 is not durable. A power cut after step 8 loses 303 and 304. Record 302 survives without a commit record, so recovery restores price 9, although the client was told the change committed. **Repair:** do step 9 before step 8.
>
> **Corrected order:** 1, 2, 3, 5, 4, 6, 7, 9, 8, 10, 11.
>
> **Step 10 is safe.** Page LSN 303 ≤ 304. T3 is still uncommitted, but its before image is durable.
>
> **Step 11 is safe.** Page LSN 302 ≤ 304.

> [!question] 3. Transfer to an LSM engine  
> An LSM engine appends each insert to its log with `write()`, adds it to the memtable, and reports success without `fsync`.
>
> (a) Only the engine's process crashes, and the operating system keeps running. Is the insert necessarily lost?  
> (b) What changes if the power fails?  
> (c) When can the engine safely discard that log?

> [!check]- Answer & Why  
> **(a) No.** The memtable is gone, but the log bytes accepted by `write()` are still in the operating system's page cache. A restarted engine can read them.
>
> **(b) The insert may be lost.** A power cut erases the page cache. Success was reported without a durability barrier.
>
> **(c) After the data it covers is durably stored in an SSTable.** Until then, the log may be the only durable copy, assuming it was flushed. Building the memtable or merely calling `write()` on the SSTable is not enough.

---

### Retention Anchors

**Core primitives**

| Term | Meaning |
| --- | --- |
| Log record | Who changed what, with before and after images |
| LSN | A record's position in the log |
| Page LSN | LSN of the latest change to that page |
| Flushed LSN | The log is durable up to here |
| Commit record | The log entry stating that a transaction committed |

**Causal edges**

- Steal → uncommitted values may reach storage → the **before image must be durable first**.
- No-force → committed values may be missing from data pages → **after images and the commit record must be durable before success is reported**.
- Before writing a page: page LSN ≤ flushed LSN.
- Before reporting a commit: commit record's LSN ≤ flushed LSN.

**Boundary conditions**

- `write()` alone does not protect against a power cut. A failed `fsync` does not count as a flush.
- The rules depend on storage honoring `fsync`. A device that reports success too early breaks the guarantee.
- The log cannot help if the storage holding the only copy of it is destroyed.
- These rules provide information for crash repair. They do not control how concurrent transactions see each other's changes.

**Spiral links.** The page cache explains why "written" differs from "durable". The LSM write log uses the same principle: make a durable description of a change before relying on it.

**One sentence to keep:** *Log before page, and commit record before "committed", where "before" means already durable.*
