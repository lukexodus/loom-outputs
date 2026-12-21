## Chapter 8 Synthesis: MVCC: Versions, Snapshots and Serializable

The chapter in one sentence: PostgreSQL keeps **several versions of a row** so that each reader can use the one its **snapshot** allows, and you pay for this with **conflict handling** and **cleanup**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Write: UPDATE adds a version, DELETE only stamps xmax"] --> V["Row versions: xmin, xmax, ctid"]
    L["Isolation level"] -->|"sets when taken"| S["Snapshot: low mark, high mark, unfinished xids"]
    V --> T{"Visibility test"}
    S --> T
    C["Commit or abort status"] --> T
    T --> R["Consistent reads that do not block writers"]

    R --> Q{"Concurrent writes?"}
    Q -->|"same row"| SR["Read Committed rechecks, Repeatable Read errors"]
    Q -->|"different rows"| WS["Write skew: cycle of rw edges"]
    WS --> SSI["Serializable: SIRead locks detect dangerous structure"]
    SR -->|"error 40001"| RT["Retry whole transaction"]
    SSI -->|"error 40001"| RT
    RT -->|"new snapshot"| S

    V --> D["Dead tuples"]
    S -->|"oldest one can hold back"| H["Removal horizon H"]
    H -->|"limits"| VAC["VACUUM"]
    D --> VAC
    D -->|"cannot be removed or reused in time"| B["Bloat"]
    VAC --> VM["Visibility map bits"]
    VAC --> FR["Freezing: avoids XID wraparound"]
    VM --> IOS["Index-only scans can skip heap visits"]
    W -->|"indexed values unchanged and page has room"| HOT["HOT update: no new entry in ordinary indexes"]
    HOT -->|"less index bloat"| B
```

### Side-by-Side Discrimination Table

**The three isolation levels**

| Level | Snapshot taken | Target row changed by a concurrent commit | Write skew | Your code must |
| --- | --- | --- | --- | --- |
| Read Committed | Each statement | Rechecks the newest version | Possible | Put conditions in the write, or lock the rows you rely on |
| Repeatable Read | First statement of the transaction | Serialization error | Possible | Retry the whole transaction |
| Serializable | First statement of the transaction | Serialization error | Prevented, if all participants are Serializable | Retry the whole transaction |

**Confusable pairs**

| Pair | A means / use A when | B means / use B when | Failure if confused |
| --- | --- | --- | --- |
| A: row `xmin`, B: snapshot `xmin` | The xid that created one version | The boundary below which all xids had finished | Wrong visibility result |
| A: `ctid`, B: primary key | Where one version sits now | Which logical row you mean | A saved `ctid` goes stale |
| A: same-row conflict, B: write skew | Two writers hit one row | Each reads shared facts, then writes a different row | Expecting Repeatable Read to catch both |
| A: `FOR UPDATE`, B: Serializable | You can name the existing rows to protect | The rule depends on a search, including rows that do not exist yet | Locking zero rows and feeling safe |
| A: row lock, B: SIRead lock | Makes conflicting writers wait | Records a read and blocks nobody | Expecting Serializable to queue transactions |
| A: plain `VACUUM`, B: `VACUUM FULL` | Routine reuse of space | Shrinking a badly bloated table when an exclusive lock is acceptable | An outage, or expecting plain `VACUUM` to shrink the file |
| A: HOT update, B: index-only scan | Saves index work on writes | Saves heap visits on reads | Assuming HOT keeps the all-visible bit set |
| A: all-visible, B: all-frozen | Everyone can see all versions on the page | All tuples on the page are also frozen | Treating visibility as wraparound protection |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: One row, three versions  
> A row in `stock` has these versions. Transaction 90 committed long ago.
>
| Version | xmin | xmax | qty |
| --- | --- | --- | --- |
| v1 | 90 | 105 | 10 |
| v2 | 105 | 112 | 8 |
| v3 | 112 | 0 | 5 |
>
> Your first query takes a snapshot with `xmin = 105`, `xmax = 112`, unfinished list `{105}`. Transactions 105 and 112 then both commit.
>
> 1. Which `qty` does that snapshot see?
> 2. You now run a second `SELECT`, then `UPDATE stock SET qty = qty - 1` on this row. What happens under Read Committed, and under Repeatable Read?

> [!check]- Answer & Why  
> **1. It sees `qty = 10` (v1).**
>
> - v1: creator 90 counts. Deleter 105 is in the unfinished list, so the delete does not count. **Visible.**
> - v2: creator 105 is in the unfinished list. Invisible.
> - v3: creator 112 satisfies `112 >= snap.xmax`. Invisible.
>
> Later commits do not change an existing snapshot.
>
> **2. Read Committed:** the second `SELECT` takes a new snapshot and sees 5. The `UPDATE` produces 4.
>
> **Repeatable Read:** the second `SELECT` still sees 10. The `UPDATE` fails at once with a serialization error, because a committed change to the row lies outside your snapshot. There is no running writer to wait for.

> [!question] Problem 2: The update that was rolled back  
> `items` has 1,000,000 rows. Someone runs `BEGIN; UPDATE items SET price = price * 2; ROLLBACK;`. Meanwhile an older Repeatable Read transaction is still open.
>
> 1. What prices do new queries see, and can `xmax` on those rows be nonzero?
> 2. Did the rollback leave any garbage behind? Can `VACUUM` remove it despite the old transaction?

> [!check]- Answer & Why  
> **1.** New queries see the old prices. `xmax` can still hold the aborted xid, because rollback does not erase stamps. The visibility test finds that the deleter aborted, so the delete does not count.
>
> **2.** Yes. The 1,000,000 new versions are dead tuples, since their creator aborted. `VACUUM` can remove them even with the old transaction open: **no snapshot can ever see an aborted creator's versions**, so the horizon does not protect them.
>
> The space becomes reusable. The file shrinks only if plain `VACUUM` can trim empty pages at its end, which is not guaranteed.

> [!question] Problem 3: Two withdrawals  
> Alice has 60 in checking and 60 in savings, stored as two rows. The rule is that the **total** must not go below 0. T1 and T2 each read both balances, see 120, and withdraw 100.
>
> 1. Both run at Repeatable Read. T1 updates checking and T2 updates savings. What is the outcome?
> 2. Same level, but both update checking. What changes?
> 3. Back to different rows, now both Serializable. Name the edges and the result.

> [!check]- Answer & Why  
> **1.** Both commit, and the total becomes **-80**. The rows differ, so the same-row check never fires. This is write skew.
>
> **2.** The second writer waits if the first is still running. If the first commits, the second gets a serialization error. If the first rolls back, the second proceeds.
>
> **3.** T1 read savings, which T2 changed: `T1 →rw T2`. T2 read checking, which T1 changed: `T2 →rw T1`. This is a dangerous structure with T1 = T3, so one transaction gets error 40001. On retry it reads a total of 20 and should refuse the withdrawal.
>
> A Read Committed alternative is to lock **both** rows with `SELECT ... FOR UPDATE`, then check the total from the rows returned. Every withdrawal path must do the same.

> [!question] Problem 4: The quiet reporting session  
> A session ran `BEGIN ISOLATION LEVEL REPEATABLE READ;` and one `SELECT` this morning, then went idle. An application keeps updating an unindexed `last_seen` column. By afternoon the table and its indexes have grown, and an Index Only Scan shows many `Heap Fetches`.
>
> Explain the chain of causes. Why did "unindexed column" not guarantee HOT?

> [!check]- Answer & Why
>
> 1. The idle session keeps its snapshot, so the horizon `H` stops advancing.
> 2. Old versions that it might still need, and later ones above `H`, cannot be removed.
> 3. Pages fill up. A HOT update needs **room on the same page**, so more new versions go to other pages and need new index entries.
> 4. Updates clear all-visible bits, and vacuum cannot set them again while some versions are not visible to everyone. The Index Only Scan must visit the heap.
>
> **Fix:** end the transaction, then let vacuum run. This stops the growth and allows reuse, but it may not shrink the files.

### Novel Transfer Challenge

> [!question] The double-booked meeting room  
> An app books rooms like this:
>
> 1. Search `bookings` for a row that overlaps the requested room and time.
> 2. If none exists, `INSERT` the booking and send a confirmation email.
>
> It also updates an **indexed** `status` column many times per booking. A separate export holds one Repeatable Read transaction open for three hours.
>
> 1. Two users get the same room at the same time. Why would neither Repeatable Read nor adding `FOR UPDATE` to the search prevent this?
> 2. Design a fix using this chapter. What must be true of an admin script that also inserts bookings?
> 3. Where does the email belong?
> 4. Why might disk use jump during the export?

> [!check]- Answer & Why  
> **1.** Each transaction searches, finds nothing, and inserts a **different new row**. Repeatable Read has no same-row conflict to detect. `FOR UPDATE` locks only rows that the search returns, and it returns none.
>
> **2.** Run the search and insert in one **Serializable** transaction, and retry the **whole** transaction on error 40001. SIRead predicate locks record where each one searched, so each insert into the other's search area creates an `rw` edge.
>
> - The admin script must also be Serializable, or the guarantee does not cover its interaction with the app.
> - A suitable index can make the read notes finer. Coarse notes, such as from a sequential scan of the whole table, cause more false positives.
>
> Outside this chapter, PostgreSQL also offers an *exclusion constraint*, which makes the database itself reject overlapping bookings.
>
> **3.** Send it **after a successful commit**. A rollback cannot unsend an email, and an attempt that will be aborted must not send one.
>
> **4.** Two effects combine. The export's snapshot holds back `H`, so dead versions pile up. Changing an indexed `status` value also rules out HOT (for an ordinary B-tree index), so updates add index entries. Both the table and its indexes can bloat.
>
> Shortening the export, or splitting it into shorter transactions if it does not need one consistent view, reduces how long `H` is held back.

**Final self-check:** for any MVCC puzzle, ask four questions in order. Which versions exist? Which snapshot is looking? Who else is writing, and to which rows? What is stopping cleanup?
