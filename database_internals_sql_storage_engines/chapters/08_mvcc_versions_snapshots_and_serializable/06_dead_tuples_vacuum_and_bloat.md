## Dead Tuples, Vacuum and Bloat

### Advance Organizer

**Where you are.** You know that PostgreSQL keeps old row versions so that readers can see a consistent picture while writers make changes. This unit answers the next question: **when can those old versions be thrown away?**

**Two refreshers:**

- **Snapshots and visibility (ch08.it02):** each row version records `xmin` (the id of the transaction that created it) and `xmax` (the id of the one that deleted or replaced it), and a snapshot decides what a query sees by checking which of those transactions had committed when the snapshot was taken.
- **Heap files (ch04.it03):** a table is a file of 8 KiB pages, and a **free space map** records which pages have room for new rows.

**The problem solved.** A table holds a steady number of rows, yet its file keeps growing. You will learn to find out why, and which fix does what.

> [!question] Entry Prediction  
> A table with 100,000 rows fills 1,725 pages. You `DELETE` every even-numbered row and commit. Then you run `VACUUM` (PostgreSQL's cleanup command).
>
> How many pages does the table file have after the `DELETE`? How many after the `VACUUM`? Write down both numbers and one reason for each.

> [!check]- Answer & Why  
> **1,725 and 1,725.**
>
> `DELETE` only writes an `xmax` on each row version. The bytes stay where they are, because the transaction might roll back, or an older snapshot might still need the row.
>
> `VACUUM` then clears out the dead versions, but that leaves gaps *inside* the pages. Every page still holds some rows, so no page can be cut off the file.

---

### Concrete-to-Abstract Model

#### Step 1: Watch it happen

Use your disposable database. Here `generate_series(1, 100000)` produces one row for each number from 1 to 100,000, and `id % 2 = 0` means "id is even". We switch off automatic cleanup for this one table so that you control the timing.

```sql
DROP TABLE IF EXISTS item;
CREATE TABLE item (id int PRIMARY KEY, note text)
  WITH (autovacuum_enabled = false);
INSERT INTO item
  SELECT g, repeat('x', 100) FROM generate_series(1, 100000) AS g;
```

Run these two measurements after **each** step in the table below:

```sql
SELECT pg_relation_size('item') / 8192          AS heap_pages,
       pg_size_pretty(pg_indexes_size('item'))  AS index_size;

SELECT n_dead_tup FROM pg_stat_user_tables WHERE relname = 'item';
```

`n_dead_tup` is PostgreSQL's *estimate* of dead row versions. It can lag by a moment.

| Step | Command | Heap pages | Index size | Dead versions |
| --- | --- | --- | --- | --- |
| 1 | load (above) | 1,725 | about 2.2 MB | 0 |
| 2 | `DELETE FROM item WHERE id % 2 = 0;` | 1,725 | about 2.2 MB | about 50,000 |
| 3 | `VACUUM item;` | 1,725 | about 2.2 MB | 0 |
| 4 | `INSERT INTO item SELECT g, repeat('x',100) FROM generate_series(100001,150000) AS g;` | about 1,725 | **about 3.3 MB** | 0 |

[Inference] These values are worked out from the page layout rather than captured from a run, so your numbers may differ slightly. Run `VACUUM` on its own, because it refuses to run inside `BEGIN ... ROLLBACK`.

Step 4 is the interesting one. The 50,000 new rows fit into the gaps in the **table**, but the **index** grew. Keep that in mind for Step 4 of this model.

#### Step 2: Name what you saw

A **tuple** here means one stored row version. A **dead tuple** is a version that is obsolete for every *new* snapshot, for one of two reasons:

- its creator rolled back, or
- a transaction that deleted or replaced it has committed.

So every committed `DELETE` leaves a dead tuple, and so does every committed `UPDATE` (the old version).

Dead does not yet mean removable. An **older** snapshot, taken before the delete committed, may still need that version.

#### Step 3: The removal horizon

Each snapshot has a **low mark**: the oldest transaction id that it still treats as unfinished. If nothing was running when the snapshot was taken, the low mark is the next id to be handed out. (PostgreSQL calls this the snapshot's `xmin`. It is a different thing from a row's `xmin`.)

The **removal horizon**, $H$, is the oldest of:

- the low marks of all snapshots still in use, and
- the ids of all transactions still running.

If there are none, $H$ is simply the next unused id. Every transaction with an id below $H$ is finished from everyone's point of view.

```mermaid
flowchart TD
    V["One row version"] --> A{"Creator xmin?"}
    A -- "aborted" --> R["REMOVABLE"]
    A -- "still running" --> L["KEEP: not dead"]
    A -- "committed" --> B{"Deleter xmax?"}
    B -- "none, aborted or still running" --> L
    B -- "committed" --> C{"Is xmax below H?"}
    C -- "yes" --> R
    C -- "no" --> K["KEEP: dead but not yet removable"]
```

The **invariant** (the rule that always holds):

$$
\text{removable} \iff \text{creator aborted} \ \lor\ (\text{deleter committed} \land \text{xmax} < H)
$$

Here $\lor$ means "or" and $\land$ means "and".

#### Step 4: Bloat

**Bloat** is space that a table or index file occupies beyond what its live data reasonably needs. It comes from dead tuples not yet removed, and from gaps that are not being refilled. A little free space is normal and useful.

- **Table bloat:** a scan of the whole table must read every page, including pages that are mostly dead or empty.
- **Index bloat:** an index is sorted, so a gap in a leaf page can only take keys that belong in that key range.

That explains step 4 of the lab. New ids (100,001 and up) all belong at the right-hand end of the B-tree, so they could not use the gaps left by the even ids. The index split new pages instead.

This also links back to ch05.it03. The textbook B+tree borrows or merges when a page underflows, but PostgreSQL does not merge half-empty B-tree pages. It recycles an index page only after the page becomes completely empty.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: what may VACUUM remove?

**Setup.** Transaction 90 inserted rows A (balance 100) and B, and committed long ago. Session R then runs `BEGIN ISOLATION LEVEL REPEATABLE READ;` and a `SELECT`. The next unused id is 101 and nothing is running. R writes nothing and stays open.

Afterwards:

| Transaction | Action | Outcome |
| --- | --- | --- |
| 101 | update A to 70 | commit |
| 102 | update A to 50 | commit |
| 103 | delete B | commit |
| 104 | insert C | rollback |

**1. Find $H$.** R keeps one snapshot for its whole transaction, and its low mark is 101. So $H = 101$.

*Why:* R still treats transaction 101 and everything after it as "has not happened".

**2. Apply the rule to each version.**

| Slot | Version | `xmin` | `xmax` | Who can see it? | VACUUM while R is open | Reason |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A = 100 | 90 | 101 | R | keep | 101 is not below 101 |
| 2 | B | 90 | 103 | R | keep | 103 is not below 101 |
| 3 | A = 70 | 101 | 102 | **nobody** | keep | 102 is not below 101 |
| 4 | A = 50 | 102 | none | new snapshots | keep | live |
| 5 | C | 104 (aborted) | none | nobody | **remove** | creator aborted |

**3. Notice slot 3.** R cannot see `A = 70`, and neither can anyone else. VACUUM keeps it anyway.

*Why:* VACUUM compares one number, $H$, against `xmax`. It does not test every version against every snapshot. **One old snapshot therefore holds back every version that died after its low mark**, including versions created and destroyed entirely after it began.

**4. R commits.** With nothing else open, $H = 105$. Now 101, 102 and 103 are all below $H$, so slots 1, 2 and 3 become removable.

**5. What removal does.** VACUUM first removes the index entries pointing to the dead record ids, and only then frees their slots.

*Why that order:* if a slot were reused first, an old index entry would point to an unrelated row.

The live version keeps its record id (page, slot 4). Its bytes may move within the page, and the slot directory absorbs that change.

#### Which sessions hold the horizon back?

| Session state | Holds back $H$? | Why |
| --- | --- | --- |
| Read Committed, ran only `SELECT`s, now idle inside `BEGIN` | **No** | its snapshot ended with each statement |
| Read Committed, ran an `UPDATE`, now idle inside `BEGIN` | **Yes** | its transaction id is still running |
| Repeatable Read or Serializable, ran a query, now idle | **Yes** | it keeps its snapshot until it ends |
| Repeatable Read, ran `BEGIN` but no query yet | **No** | no snapshot exists yet |
| One very long `SELECT`, at any isolation level | **Yes**, while it runs | the statement is using a snapshot |

An old snapshot holds back cleanup of **every ordinary table in its database**, including tables it never read.

#### Run it with two terminals

Continue with the `item` table from the lab.

| Order | Terminal A | Terminal B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |  |
| 2 | `SELECT count(*) FROM item;` → 100000 |  |
| 3 |  | `DELETE FROM item WHERE id % 4 = 1;` |
| 4 |  | `VACUUM (VERBOSE) item;` |
| 5 | `SELECT count(*) FROM item;` → still 100000 |  |

At step 4, look for **dead but not yet removable** in the output (expected count: 37,500). Recent PostgreSQL versions also print a **removable cutoff**, which is $H$.

To find who is holding it, run this in terminal B:

```sql
SELECT pid, state, backend_xid, backend_xmin,
       now() - xact_start AS open_for, query
FROM pg_stat_activity
WHERE backend_xid IS NOT NULL OR backend_xmin IS NOT NULL
ORDER BY greatest(age(backend_xid), age(backend_xmin)) DESC;
```

- `pid` is the session's process number.
- `backend_xid` is its transaction id, if it has written something.
- `backend_xmin` is the low mark it is holding.
- `age(...)` says how many transaction ids ago that was, so the oldest holder sorts first. Your own monitoring query also appears in the list.

Now `COMMIT;` in terminal A and repeat step 4. The 37,500 versions are removed.

#### Faded practice

A stock table. Transaction 200 inserted rows P and Q long ago and committed. Three sessions are open:

- **S1:** Read Committed. It ran one `SELECT` inside `BEGIN` and is idle.
- **S2:** Repeatable Read, read-only. It took its snapshot when the next id was 305 and nothing was running.
- **S3:** Read Committed. It updated a *different* table as transaction 312 and is idle, not committed.

> [!question] Complete the trace  
> Find $H$, then fill in the blank decisions. Version v1 is done for you.
>
| Version | `xmin` | `xmax` | Decision now |
| --- | --- | --- | --- |
| v1: P = 5 | 200 (committed) | 303 (committed) | remove, because 303 is below $H$ |
| v2: P = 4 | 303 (committed) | 308 (committed) | ? |
| v3: P = 3 | 308 (committed) | 310 (aborted) | ? |
| v4: P = 2 | 310 (aborted) | none | ? |
| v5: Q | 200 (committed) | 305 (committed) | ? |
>
> Then S2 commits. Which further versions become removable?

> [!check]- Answer & Why  
> **$H = 305$.** S1 holds nothing. S2 holds 305. S3 holds 312. The oldest is 305.
>
> - **v2: keep.** Its deleter committed, but 308 is not below 305. It is dead but not yet removable.
> - **v3: keep.** Its deleter *aborted*, so the delete never happened. This is the live version of P, not a dead tuple.
> - **v4: remove.** Its creator aborted, so no snapshot can ever need it. $H$ does not matter.
> - **v5: keep.** This is the boundary case: 305 is not *below* 305. S2 took its snapshot before transaction 305 existed, so S2 still sees Q.
>
> **After S2 commits, $H = 312$** because S3 is still running. Now v2 (308) and v5 (305) are removable. v3 stays because it is live.

#### Misconception repair

**"`DELETE` frees disk space immediately."** It does not. `DELETE` marks versions, and your lab showed 1,725 pages both before and after. Freeing the bytes happens later, and only once the rule above allows it.

**"`VACUUM` always returns space to the operating system."** Plain `VACUUM` mostly makes space **reusable by the same table**, recording it in the free space map. It can shrink the file when there are empty pages at the very **end** and it can briefly get an exclusive lock to cut them off. It does not move rows forward to create such an empty tail, and small tails may be left in place.

To get the space back in general, the data must be rewritten:

| Command | What it does | Disk space | What it blocks |
| --- | --- | --- | --- |
| `VACUUM item;` | removes removable tuples and their index entries | mostly reused, file rarely shrinks | reads and writes continue |
| `VACUUM FULL item;` | writes a compact new copy of the table and its indexes | returns space, but needs extra room for the copy while running | **exclusive lock: even `SELECT` waits** |
| `REINDEX INDEX CONCURRENTLY item_pkey;` | builds a fresh copy of one index, then swaps it in | returns index space, needs extra room meanwhile | reads and writes mostly continue; it waits for older transactions |

`VACUUM FULL` obeys the same horizon. Dead tuples that are not yet removable get **copied into the new file**.

You do not normally type `VACUUM` yourself. A background service called **autovacuum** runs it when enough of a table is dead (by default, roughly 50 rows plus 20% of the table). It follows the same rule, so running it more often cannot get past an old snapshot.

---

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A session ran `BEGIN ISOLATION LEVEL REPEATABLE READ;`, then `SELECT * FROM settings;`, and was left open overnight. The `orders` table, which that session never read, is now much larger than usual, although its row count is unchanged.
>
> Explain the chain of causes from the open session to the file size.

> [!check]- Answer & Why
>
> 1. The session is Repeatable Read, so it keeps the snapshot from its first query.
> 2. That snapshot's low mark holds $H$ still while newer transaction ids keep being handed out.
> 3. Each `UPDATE` or `DELETE` on `orders` leaves a dead version whose `xmax` is not below $H$.
> 4. VACUUM and autovacuum must therefore keep those versions, even though the old session never read `orders`.
> 5. Their space cannot be reused, so new versions need new pages and the file grows. The indexes collect entries too.
>
> The key link is that the horizon does not depend on which tables a session has read.

> [!question] 2. Apply it to a new case  
> A `jobs` table used as a work queue holds about 1,000 live rows. Every second, 50 jobs are inserted and 50 finished jobs are deleted. A report on other tables has been running for 3 hours as one long `SELECT`.
>
> a) About how many dead, unremovable versions has `jobs` collected during those 3 hours?  
> b) A colleague wants to run `VACUUM FULL jobs;` right now. What happens?  
> c) The report finishes and plain `VACUUM` runs. Will the file shrink back?  
> d) Give your repair plan.

> [!check]- Answer & Why  
> **a)** $50 \times 3 \times 3600 = 540{,}000$. Every job deleted since the report took its snapshot is retained, including jobs that were created after the report started.
>
> **b)** It locks `jobs`, so all queue work stops. The report never touched `jobs`, so it does not prevent that lock. But the report still holds $H$ back, so the unremovable versions are copied into the new file. You pay for an outage and get little or no space back.
>
> **c)** Mostly no. The space becomes reusable. Since nothing could be reused for 3 hours, new jobs kept going into new pages, so live rows are likely near the end of the file and block it from being cut off.
>
> **d)** First let the report finish, or stop it with `SELECT pg_terminate_backend(pid);` using its `pid` (this closes that session and rolls back its work). Then run plain `VACUUM jobs;` so the space can be reused. If the file or indexes must be smaller, schedule `VACUUM FULL` for a time when the queue can pause, or use `REINDEX ... CONCURRENTLY` if only the indexes are the problem. To prevent a repeat, keep reporting transactions short.

---

### Retention Anchors

**Core primitives**

- **Dead tuple:** a version no new snapshot will see.
- **Removal horizon $H$:** the oldest snapshot low mark or running transaction id.
- **Bloat:** file space well beyond what the live data needs, in a table or an index.

**Causal chain**

old snapshot or old writing transaction → $H$ stops advancing → dead tuples cannot be removed → space is not reused → tables and indexes grow → more pages to read

**Boundary conditions**

- Removable means: creator aborted, or deleter committed **and** `xmax` below $H$.
- An idle Read Committed transaction that has only read holds nothing. An open transaction is not automatically a culprit.
- Plain `VACUUM` mainly enables reuse. It can trim empty pages at the end of the file.
- `VACUUM FULL` rewrites under an exclusive lock and still cannot discard what $H$ protects.
- Ending the old transaction stops the cause, but it does not by itself shrink a file that has already grown.
- Sessions are not the only things that can hold $H$ back. Some replication and two-step commit features can too, so an empty session list does not rule out every cause.
