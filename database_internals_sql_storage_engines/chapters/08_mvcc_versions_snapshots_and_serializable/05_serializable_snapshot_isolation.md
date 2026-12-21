## Serializable Snapshot Isolation

### Advance Organizer

Snapshot isolation gives each transaction a frozen, private view of the database. It leaves one hole, **write skew**. This unit closes that hole.

| Way to stop write skew | How it works | What you pay |
| --- | --- | --- |
| Lock a parent row, or use `SELECT FOR UPDATE` | The second transaction waits | You must know what to lock |
| Strict two-phase locking with range locks | Readers and writers block each other | Waiting and deadlocks |
| **Serializable Snapshot Isolation (SSI)** | Everyone proceeds, reads are noted, a risky transaction is aborted | You must retry |

PostgreSQL uses SSI when you ask for the `SERIALIZABLE` isolation level.

**Refreshers**

- **Write skew:** two transactions read the same facts, then change *different* rows, and together break a rule that each one checked.
- **Deadlocks and retries:** when the database kills one transaction to resolve a deadlock, the application re-runs that whole transaction.
- **Rows that do not exist yet:** a row lock cannot protect a row that has not been inserted, so you need a range lock, a parent-row lock or a constraint.
- **Read-write antidependency**, written `R →rw W`: R read an old version of something that an overlapping transaction W changed, so in any one-at-a-time order R must come *before* W.

Two transactions **overlap** (are concurrent) when neither committed before the other took its snapshot.

> [!question] Entry Prediction  
> A rule says at least one doctor must be on call. Alice and Bob are both on call. In two overlapping `SERIALIZABLE` transactions, each counts the on-call doctors, sees 2, and takes one doctor off call (T1 removes Alice, T2 removes Bob). What happens?
>
> A. T2's `SELECT` waits for T1.  
> B. T2's `UPDATE` waits for T1.  
> C. Nothing waits, but one transaction later gets an error.  
> D. Both commit and nobody is on call.

> [!check]- Answer & Why  
> **C.** Reads under SSI never make anyone wait. The two updates touch different rows, so no row lock collides either. The database records who read what, notices that no one-at-a-time order can explain the result, and makes one transaction fail. D is what happens under Repeatable Read.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (Worked Example 1, the two doctors)

Run this once in a disposable database, then open two `psql` sessions.

```sql
DROP TABLE IF EXISTS doctors;
CREATE TABLE doctors (name text PRIMARY KEY, on_call boolean NOT NULL);
INSERT INTO doctors VALUES ('alice', true), ('bob', true);
```

The traces in this unit were run on PostgreSQL 16. Message wording can vary, so rely on the error code.

| Step | T1 (session 1) | T2 (session 2) | What the database notes |
| --- | --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL SERIALIZABLE;` | same |  |
| 2 | `SELECT count(*) FROM doctors WHERE on_call;` → 2 |  | T1 read `doctors` |
| 3 |  | same query → 2 | T2 read `doctors` |
| 4 | `UPDATE doctors SET on_call = false WHERE name = 'alice';` |  | `T2 →rw T1` |
| 5 |  | same, for `'bob'` | `T1 →rw T2` |
| 6 | `COMMIT;` succeeds |  | T1 committed first |
| 7 |  | `COMMIT;` **fails** | T2 is rolled back |

Session 2 shows:

```text
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
```

**Why each step behaves this way**

- Steps 2 and 3 take no blocking lock. The database only writes down that each transaction read the table.
- At step 4, the writer looks for notes left by others. T2 read what T1 is changing, so T2 must come before T1.
- Step 5 is the mirror image, so T1 must come before T2.
- "Before" in both directions is a cycle. One of the two has to go.
- If T2 now runs again, its count returns **1**, so correct code leaves Bob on call.

**Same story, different moment.** If T1 commits *before* T2 runs its `UPDATE`, the error appears at T2's `UPDATE` (`during write`). T2 must then issue `ROLLBACK;`. A serialization failure can arrive at any statement, not only at `COMMIT`.

#### Step 2: Representational

```mermaid
flowchart LR
    T1["T1: removes Alice"] -->|"rw: T1 read Bob's row, T2 changed it"| T2["T2: removes Bob"]
    T2 -->|"rw: T2 read Alice's row, T1 changed it"| T1
```

The note left at steps 2 and 3 is called a **SIRead predicate lock**:

- **SIRead** means "a read made under snapshot isolation".
- **Predicate** means it covers *where the query looked*, including places where a matching row could later appear.
- **Lock** is a misleading word here. It is a bookmark that never makes anyone wait.

You can see these notes in the system view `pg_locks`, with `mode = 'SIReadLock'`. In the trace above, each session holds one on the whole `doctors` table, because the query used a Seq Scan.

#### Step 3: Abstract

A **dangerous structure** is two antidependencies in a row between overlapping transactions.

```mermaid
flowchart LR
    A["T1"] -->|"rw, T1 and T2 overlap"| B["T2: the pivot (middle)"]
    B -->|"rw, T2 and T3 overlap"| C["T3: commits first"]
    C -.->|"a path back may or may not exist"| A
```

**The rule.** PostgreSQL aborts a participant when it finds `T1 →rw T2 →rw T3` and T3 is the first of the three to commit.

- T1 and T3 **may be the same transaction**. That is the two-doctor case: `T2 →rw T1 →rw T2`, where T1 is T3 and T2 is the pivot.
- The victim is usually the pivot, but do not build code that depends on who it is.
- One refinement: if T1 writes nothing (is *read-only*), the danger exists only when T3 committed before T1 took its snapshot.
- The dotted arrow is **not checked**. PostgreSQL does not search for a complete cycle.

#### Worked Example 2: three transactions

A shop files receipts into the current batch. Closing a batch means advancing the batch number. A report totals the closed batch.

```sql
DROP TABLE IF EXISTS ctl, receipts;
CREATE TABLE ctl (batch int);
INSERT INTO ctl VALUES (1);
CREATE TABLE receipts (batch int, amount int);
```

All three transactions are `SERIALIZABLE`.

| Step | RECEIPT | CLOSE | REPORT |
| --- | --- | --- | --- |
| 1 | reads `batch` → 1 |  |  |
| 2 | inserts `(1, 50)`, not yet committed |  |  |
| 3 |  | sets `batch = 2`, **commits** |  |
| 4 |  |  | reads `batch` → 2, so batch 1 is closed |
| 5 |  |  | totals batch 1 → 0 |
| 6 | `COMMIT` → **error 40001** |  |  |
| 7 |  |  | `COMMIT` succeeds |

**Step-by-step diagnosis**

1. RECEIPT read batch 1, which CLOSE then changed: `RECEIPT →rw CLOSE`.
2. REPORT did not see the receipt that RECEIPT inserted: `REPORT →rw RECEIPT`.
3. Line them up: `REPORT →rw RECEIPT →rw CLOSE`. There are two in a row, RECEIPT is the pivot, and CLOSE committed first, before REPORT's snapshot.
4. Is the danger real? REPORT saw CLOSE's new batch number, so CLOSE comes before REPORT. That closes the cycle: REPORT → RECEIPT → CLOSE → REPORT.

Had RECEIPT committed, the report would have said "batch 1 totals 0" while batch 1 ended up holding 50.

#### Faded Example: booking a free room

This is the "row that does not exist yet" problem again.

```sql
DROP TABLE IF EXISTS bookings;
CREATE TABLE bookings (room int, slot int, who text);
CREATE INDEX ON bookings (room, slot);
INSERT INTO bookings SELECT g, 9, 'filler' FROM generate_series(1, 2000) g;
```

In both sessions, run `SET enable_seqscan = off;` so this demo uses the index. Then both begin `SERIALIZABLE` transactions.

> [!question] Fill in the blanks
>
> 1. T1 and T2 each run `SELECT count(*) FROM bookings WHERE room = 5 AND slot = 10;` → 0. No matching row exists, so the SIRead lock is placed on ______.
> 2. T1 inserts `(5, 10, 'ann')`. The new edge is ______ →rw ______.
> 3. T2 inserts `(5, 10, 'ben')`. The new edge is ______ →rw ______.
> 4. T1 commits, then T2 commits. The results are ______.
> 5. T2 retries. Its count returns ______, so it ______.

> [!check]- Answer & Why
>
> 1. **The index leaf page** where key (5, 10) belongs. Each session holds one. Marking the page covers the gap, so a later insert into that gap is noticed.
> 2. **T2 →rw T1.** T2 looked in that spot and did not see Ann's row.
> 3. **T1 →rw T2**, by the same reasoning.
> 4. **T1 succeeds. T2 fails with 40001.** This is `T1 →rw T2 →rw T1` with T1 committing first.
> 5. **1**, so it **reports that the room is taken**. A blocking range lock would have made the inserts wait. SSI lets both inserts run and settles the matter afterwards.

---

### First-Principles Mechanism & Misconceptions

#### How an edge gets noticed

Either side can arrive first, so there are two detectors.

| Order of events | Who detects `R →rw W` |
| --- | --- |
| R reads, then W writes | W finds R's SIRead lock while writing |
| W writes, then R reads | R's visibility test meets a version by an overlapping W that R must not see |

Step 4 of the doctor trace is the first kind. Step 5 of the receipt trace is the second.

SIRead locks must **outlive their owner's commit**. In the doctor trace, T1 committed at step 6, but its read still matters while an overlapping transaction can write. PostgreSQL keeps the note until no such overlap remains.

#### Why two edges in a row are enough to watch

A result has no serial order exactly when the precedence graph has a cycle. Take any cycle under snapshot isolation, and call the member that **committed first** T3. Let T2 point to T3, and T1 point to T2.

1. Between transactions that do *not* overlap, every edge points from the earlier one to the later one. The later one sees everything the earlier one committed.
2. The edge `T2 → T3` points at the first committer, so it goes "backwards" in time. By point 1, T2 and T3 overlap. An edge where T2 read T3's data, or overwrote it, would require T3 to commit before T2 could do so under its snapshot and T2 to build on it, which means they would not overlap. So the edge is `rw`.
3. Now `T1 → T2`. If T1 had committed before T2's snapshot, T1 would have committed before T3 did, since T2 and T3 overlap. That contradicts "T3 was first". So T1 and T2 overlap, and by the same reasoning as point 2 this edge is `rw` too. (When T1 *is* T3, the overlap is already given.)

So **every such cycle contains a dangerous structure**. Aborting whenever one appears therefore prevents every such cycle.

#### The price: false positives

The reverse does not hold. A **false positive** is an abort where nothing would actually have gone wrong. Not every dangerous structure is part of a cycle. [drkp](https://drkp.net/papers/ssi-vldb12.pdf)

Coarse SIRead locks add more. A Seq Scan marks the whole table. When one transaction collects many row marks, PostgreSQL merges them into a page mark, then a table mark, to save memory. A coarse mark can report a conflict between rows that have nothing to do with each other.

#### Misconception 1: "Serializable blocks like strict two-phase locking"

> [!question] Predict  
> T1 has read Bob's row. T2 now updates it. Neither has committed. Does T2's `UPDATE` wait?

> [!check]- Answer & Why  
> **Refute:** it returns `UPDATE 1` immediately, as in step 5 of the trace. Under strict two-phase locking, T1's shared lock would have made T2 wait, and the doctor example would have ended in a deadlock.
>
> **Repair:** think of `SERIALIZABLE` as *snapshot isolation + notes about reads + an abort rule*. SIRead locks cause no waiting and no deadlocks. Writers of the **same row** still wait for each other through ordinary row locks, so deadlocks remain possible from those.

#### Misconception 2: "A serialization failure is a bug"

> [!question] Predict  
> Your logs show a few 40001 errors a day from the doctor transaction. Which line of the transaction's SQL do you fix?

> [!check]- Answer & Why  
> **Refute:** none. Each transaction is correct when run alone. The error is the database declining to produce a result that no serial order allows.
>
> **Repair:** 40001 is a signal to run the transaction again, much like being chosen as a deadlock victim. A *high* rate is a performance problem worth tuning, but it is not wrong data.

#### The abort-and-retry contract

This is a two-sided deal:

- **The database promises** that the committed `SERIALIZABLE` transactions behave as if run one at a time, in some order.
- **The application promises** to re-run any transaction that fails.

Every serialization failure carries the SQLSTATE code 40001 (SQLSTATE is a five-character error code). Deadlock is `40P01`. You must retry the complete transaction, including all logic that chooses statements or values, and PostgreSQL will not do this for you. [postgresql](https://www.postgresql.org/docs/15/mvcc-serialization-failure-handling.html)

**Worked pseudocode**

```text
function run_serializable(work, max_attempts = 5):
    for attempt in 1..max_attempts:
        try:
            BEGIN ISOLATION LEVEL SERIALIZABLE
            result = work()          # every read and every decision
            COMMIT                   # this can fail too
            return result
        catch error:
            ROLLBACK
            if error.sqlstate not in ["40001", "40P01"]: raise
            if attempt == max_attempts: raise
            sleep(short random delay, longer each attempt)

function bob_goes_off_call():
    n = SELECT count(*) FROM doctors WHERE on_call
    if n < 2: return "refused"
    UPDATE doctors SET on_call = false WHERE name = 'bob'
    return "done"

outcome = run_serializable(bob_goes_off_call)
if outcome == "done": send_email()   # only after COMMIT succeeded
```

The random delay makes it less likely that the same transactions collide again. The attempt limit stops an endless loop, and a retry is not guaranteed to succeed.

> [!question] Faded: find four faults
>
> 
>
```text
BEGIN ISOLATION LEVEL SERIALIZABLE
n = SELECT count(*) FROM doctors WHERE on_call
for attempt in 1..3:
    try:
        if n >= 2:
            UPDATE doctors SET on_call = false WHERE name = 'bob'
            send_email()
        COMMIT
        break
    catch serialization_failure:
        ROLLBACK
```

> [!check]- Answer & Why
>
> 1. **`BEGIN` is outside the loop.** After `ROLLBACK`, the next attempt is not inside a `SERIALIZABLE` transaction.
> 2. **The read is outside the loop.** The retry reuses the stale value `n = 2` and can recreate the very error SSI prevented.
> 3. **The email is sent before `COMMIT`.** A rollback cannot unsend it, and a retry may send it again.
> 4. **Running out of attempts is silent.** The caller never learns that nothing happened.

#### Boundary conditions: when the model applies and breaks

- **Every participating transaction must be `SERIALIZABLE`.** With T1 `SERIALIZABLE` and T2 `REPEATABLE READ`, both doctor transactions commit and nobody is on call, with no error. The documented freedom from explicit locks applies if all transactions are run at the SERIALIZABLE level. [wiki.postgresql.org](https://wiki.postgresql.org/wiki/Serializable)
- **Reads are provisional.** Do not act outside the database on values from a transaction until it commits.
- **The serial order need not match commit order.** The promise is only that *some* order explains the results.
- **Aborts can be false positives.** Indexes that narrow what is read, and short transactions, reduce them without eliminating them. Declaring `READ ONLY` on transactions that write nothing also helps.
- **A duplicate-key error (23505) can hide the same race.** Retry it only when you know a second attempt can choose differently.
- **Read-only copies of a server** (hot standby replicas) do not offer `SERIALIZABLE` in PostgreSQL.

---

### Contrasting Cases

| Case | What happens | Why |
| --- | --- | --- |
| Two doctors | One gets 40001 | `rw` both ways, a real cycle |
| Receipt, close, report | RECEIPT gets 40001 | Three transactions, a real cycle |
| Two *different wards*, small table, each keeping its own ward staffed | One gets 40001 | **False positive:** each Seq Scan marked the whole table |
| Both update the **same row**, T1 commits first | T2 gets 40001, `due to concurrent update` | A different check, already present in Repeatable Read. Retry it the same way |
| **Non-example:** T1 reads a row, T2 changes it, nothing else | Both commit | One edge only. The order T1, then T2, explains everything |
| **Non-example:** doctors with mixed levels | Both commit, rule broken | T2 opted out, so the guarantee is gone |

---

### Exit Check (Unassisted Production)

Answer each from memory before opening the key.

> [!question] 1. Mechanism recall  
> What does a SIRead predicate lock record, whom does it block, and why can it outlive its transaction?

> [!check]- Answer & Why  
> It records **where a transaction looked**: rows, index or table pages, or a whole table, including gaps where matches could appear. It blocks **nobody**. It can outlive the commit because a still-running overlapping transaction may yet write there, creating an `rw` edge that must be counted.

> [!question] 2. Discrimination  
> All transactions are `SERIALIZABLE`. For each, say whether anyone aborts and whether a real anomaly was at stake.
>
> **A.** Only `T1 →rw T2`.  
> **B.** `T1 →rw T2 →rw T3`. T2 commits, then T3, then T1. No other edges.  
> **C.** `T1 →rw T2 →rw T3`. T3 commits first. T1 also inserts into an unrelated table. No other edges.

> [!check]- Answer & Why  
> **A: no abort, no anomaly.** There are not two edges in a row.  
> **B: no abort, no anomaly.** The structure exists, but T3 did not commit first.  
> **C: an abort (typically the pivot, T2), yet no real anomaly.** The order T1, T2, T3 explains all reads, and nothing points back to T1. This is a false positive caused by not checking for the full cycle.

> [!question] 3. Novel transfer  
> Team `red` has a spending cap of 1000 and has spent 900, stored as rows in `expenses(team, amount)`. Two overlapping `SERIALIZABLE` transactions each want to add 80.
>
> (a) Name the edges and the outcome. (b) Write the transaction and its retry handling in pseudocode. (c) What does the retry do?

> [!check]- Answer & Why  
> **(a)** Each sums the team's rows and sees 900, then inserts a row the other's sum missed. So `T1 →rw T2` and `T2 →rw T1`. The first to commit wins, and the other fails with 40001.
>
> **(b)**
>
> 
>
```text
loop up to N attempts:
    try:
        BEGIN ISOLATION LEVEL SERIALIZABLE
        total = SELECT sum(amount) FROM expenses WHERE team = 'red'
        if total + 80 <= 1000:
            INSERT INTO expenses VALUES ('red', 80); r = "added"
        else: r = "refused"
        COMMIT
        return r
    catch 40001 or 40P01:
        ROLLBACK; wait a short random time
    catch other error:
        ROLLBACK; raise
report failure
```
>
> **(c)** It reads 980, finds 1060 over the cap, and refuses. The key points are that the read and the decision are *inside* the loop, and that both transactions use `SERIALIZABLE`.

> [!question] 4. Spiral link: schedules and unseen rows  
> (a) In case 2B the commit order is T2, T3, T1. Give an equivalent serial order and explain why it differs.  
> (b) For the room booking, contrast a blocking range lock with a SIRead lock. Which other guard could enforce "one booking per room and slot" at any isolation level?

> [!check]- Answer & Why  
> **(a)** **T1, T2, T3.** An `rw` edge puts the reader first in the serial order, even when the reader commits last. Precedence edges decide the order, not commit times.  
> **(b)** A range lock **prevents** the conflicting insert by making it wait. A SIRead lock **detects** it and leads to an abort. A `UNIQUE (room, slot)` constraint also guards this rule at any level, because it is enforced on the data itself. It works for exact slots, but not for rules like the doctor count.

---

### Retention Anchors

**Primitives**

- **SIRead predicate lock:** a non-blocking note of where a transaction read.
- **Dangerous structure:** `T1 →rw T2 →rw T3` between overlapping pairs, where T1 may equal T3 and T3 commits first.
- **Abort-and-retry contract:** serial behaviour in exchange for re-running failed transactions in full.

**Causal edges**

- Read noted + overlapping write → `rw` edge.
- Two `rw` edges in a row → possible cycle → error 40001.
- Retry → new snapshot → new reads → possibly a different decision.
- Coarser notes → more false positives.

**Refuted**

- ~~Serializable blocks readers and writers like strict two-phase locking.~~ It lets them proceed and aborts afterwards.
- ~~A serialization failure is a bug.~~ It is the signal to retry.
- ~~Making one transaction Serializable protects it.~~ All participants must be Serializable.
