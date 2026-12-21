## Snapshots and the Visibility Test

### Advance Organizer

**Goal.** Given a snapshot and the versions of a row, decide which version each reader sees, including a transaction reading its own writes.

**Prerequisite refresher.** An `UPDATE` writes a new row version whose `xmin` is the writer's transaction id and stamps that id into the old version's `xmax`, while a `DELETE` only stamps `xmax`.

**When this applies.** Use it when you need to explain what a PostgreSQL query returns while other transactions are changing the same table.

**Words used below.**

- **xid** is a transaction id. A transaction normally gets one when it first changes or locks data, not at `BEGIN`.
- **In progress** means a transaction has neither committed nor aborted (rolled back).

> [!question] Entry Prediction  
> A lamp costs 100. Transaction **61** changes the price to 150 and has not committed. Transaction **62** then reads the price.
>
> A naive rule says "I see every change made by a smaller xid than mine." What does that rule return, and what does PostgreSQL return?

> [!check]- Answer & Why  
> The naive rule returns 150, which is a dirty read. PostgreSQL returns **100**.
>
> An xid records the order in which ids were **handed out**, not the order in which transactions **finished**. Transaction 61 has the smaller id but is still in progress, so its change does not count for 62.

### Conceptual Why + Worked Example

#### Two questions, two sources

A reader that meets an xid in a version header needs two answers.

1. **Had that transaction finished when my view of the data was fixed?** The snapshot answers this.
2. **If it had finished, did it commit or abort?** The commit status lookup answers this.

A **snapshot** is a small record of which transactions were unfinished at one moment. It has three parts, written `xmin:xmax:xip`.

| Part | Meaning at the moment the snapshot was taken |
| --- | --- |
| `snap.xmin` | Lowest xid still in progress. Every lower xid had finished. |
| `snap.xmax` | One past the highest xid that had finished. This xid and all higher ones are treated as unfinished. |
| `snap.xip` | The xids from `xmin` up to, but not including, `xmax` that were in progress. The reader's own xid is left out. |

The names `xmin` and `xmax` are reused. **`v.xmin` is who created version `v`. `snap.xmin` is a boundary in a snapshot.** They answer different questions.

A snapshot holds **no rows**. It does not copy the database: its size depends on how many transactions are running, not on how large the tables are. The old and new versions are already in the table, and the snapshot is only used to choose among them.

The **commit status lookup** asks PostgreSQL's commit log (stored in the `pg_xact` directory) what happened to an xid. The log uses 2 bits per transaction, so a million transactions need 250,000 bytes, about 244 KiB.

#### The picture

For snapshot `101:103:101`:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" width="100%" role="img" aria-label="Snapshot number line (svg_diagram)">  
<title>Snapshot number line (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="340" y="16" font-size="13">Snapshot 101:103:101 on the xid line (svg_diagram)</text>  
<line x1="20" y1="100" x2="660" y2="100" stroke="currentColor" stroke-width="1.5" />  
<path d="M660 100 l-9 -5 v10 z" />  
<line x1="255" y1="38" x2="255" y2="145" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="465" y1="38" x2="465" y2="145" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="130" y="48">finished: ask commit status</text>  
<text x="360" y="48">finished unless listed in xip</text>  
<text x="570" y="48">treated as unfinished</text>  
<text x="255" y="160">snap.xmin = 101</text>  
<text x="465" y="160">snap.xmax = 103</text>  
<circle cx="60" cy="100" r="7" />  
<circle cx="130" cy="100" r="7" />  
<circle cx="200" cy="100" r="7" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="310" cy="100" r="7" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="400" cy="100" r="7" />  
<circle cx="560" cy="100" r="7" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="60" y="82">90</text>  
<text x="130" y="82">95</text>  
<text x="200" y="82">98</text>  
<text x="310" y="82">101</text>  
<text x="400" y="82">102</text>  
<text x="560" y="82">104</text>  
<text x="60" y="124">committed</text>  
<text x="130" y="124">committed</text>  
<text x="200" y="124">aborted</text>  
<text x="310" y="124">in xip</text>  
<text x="400" y="124">committed</text>  
<text x="560" y="124">too new</text>  
<text x="340" y="182">filled = counts for this snapshot, hollow = does not count</text>  
</g>  
</svg>

#### The procedure

First decide whether an xid **counts**, meaning the reader should treat its change as having happened.

```mermaid
flowchart TD
    A["xid x from a version header"] --> B{"Is x my own xid?"}
    B -- yes --> Y["x counts"]
    B -- no --> C{"x >= snap.xmax, or x in snap.xip?"}
    C -- yes --> N["x does not count"]
    C -- no --> D{"Commit status of x"}
    D -- committed --> Y
    D -- "aborted or never committed" --> N
```

Then apply it twice to each version. This is the **visibility test**:

$$
\text{visible}(v) \iff \text{counts}(v.\text{xmin}) \;\land\; \lnot\,\text{counts}(v.\text{xmax})
$$

In words, **the creator counts and the deleter does not**. An `xmax` of 0 means there is no deleter.

Why the order of the checks matters:

- **Own xid first.** Your transaction is still in progress, yet it must be able to read what its earlier statements wrote.
- **Snapshot before commit status.** The commit log says what is true *now*. The reader needs what was true *when the snapshot was taken*. Otherwise a query adding two account balances could read one before a transfer committed and the other after, and report a wrong total.
- **Commit status last.** "Finished" includes aborted, and the snapshot does not record which happened.

#### Worked example: one row, four versions

The history of the lamp's price:

1. Transaction 90 inserted 100 and committed.
2. Transaction 95 changed it to 120 and committed.
3. Transaction 98 changed it to 999 and **aborted**.
4. Transaction 101 changed it to 150 and was still running.
5. Unrelated transaction 102 committed.
6. Reader R, which has no xid, took snapshot S = `101:103:101`.
7. Transaction 101 then committed, while R was still reading.

| ctid | price | xmin | xmax |
| --- | --- | --- | --- |
| (0,1) | 100 | 90 | 95 |
| (0,2) | 120 | 95 | 101 |
| (0,3) | 999 | 98 | 0 |
| (0,4) | 150 | 101 | 0 |

Version (0,2) once had `xmax = 98`. Because 98 aborted, transaction 101 could replace that mark with its own.

R tests every version independently:

| ctid | Does `v.xmin` count? | Does `v.xmax` count? | Result and reason |
| --- | --- | --- | --- |
| (0,1) | 90: yes, finished and committed | 95: yes, finished and committed | **Hidden.** It was replaced before S. |
| (0,2) | 95: yes | 101: **no**, listed in `xip` | **Visible, 120.** The replacement had not finished at S. |
| (0,3) | 98: no, finished but aborted | not needed | **Hidden.** It never legitimately existed. |
| (0,4) | 101: **no**, listed in `xip` | not needed | **Hidden.** Its later commit does not change S. |

R reads **120**.

**The writer's own view.** Before committing, transaction 101 reads with snapshot `101:103:`. The list is empty because its own xid is left out.

- (0,2) has `xmax = 101`, which is its own, so the old version is hidden.
- (0,4) has `xmin = 101`, which is its own, and no deleter, so it is visible.

Transaction 101 reads **150**. It also counts 102's committed changes, so a lower xid can see a higher one.

#### Run it

Open two `psql` terminals on your disposable database. Your xids will differ from the ones shown.

```sql
-- Terminal A: setup (the INSERT is xid 800 here)
DROP TABLE IF EXISTS product;
CREATE TABLE product (name text PRIMARY KEY, price int);
INSERT INTO product VALUES ('lamp', 100);

-- Terminal B: writer, left open
BEGIN;
UPDATE product SET price = 150 WHERE name = 'lamp';
SELECT pg_current_xact_id();                      -- 801
SELECT xmin, xmax, ctid, price FROM product;      -- 801 | 0   | (0,2) | 150

-- Terminal A: reader
SELECT pg_current_xact_id();                      -- 802, commits at once
SELECT pg_current_snapshot();                     -- 801:803:801
SELECT xmin, xmax, ctid, price FROM product;      -- 800 | 801 | (0,1) | 100
SELECT pg_xact_status('801');                     -- in progress

-- Terminal B
ROLLBACK;

-- Terminal A
SELECT xmin, xmax, ctid, price FROM product;      -- 800 | 801 | (0,1) | 100
SELECT pg_xact_status('801');                     -- aborted
```

Terminal A's first `pg_current_xact_id()` makes a higher xid finish, which pushes `snap.xmax` past 801 and puts 801 into the list. The last result shows that **a nonzero `xmax` does not prove that a version is deleted**.

### Faded Example

Reader **transaction 205** holds snapshot `203:208:203`.

Commit status at the time of reading: 200 committed, 203 committed (after the snapshot), 205 in progress, 206 aborted, 209 committed.

| ctid | item | qty | xmin | xmax |
| --- | --- | --- | --- | --- |
| (0,1) | apple | 5 | 200 | 203 |
| (0,2) | pear | 7 | 200 | 205 |
| (0,3) | fig | 9 | 200 | 206 |
| (0,4) | apple | 4 | 203 | 0 |
| (0,5) | pear | 6 | 205 | 0 |
| (0,6) | plum | 3 | 209 | 0 |

> [!question] Fill the blanks, then list the rows that transaction 205 sees
>
| ctid | `xmin` counts? | `xmax` counts? | Visible? |
| --- | --- | --- | --- |
| (0,1) | yes, committed | no, 203 is listed | yes |
| (0,4) | no, 203 is listed | not needed | no |
| (0,2) | yes, committed | ____ | ____ |
| (0,5) | ____ | no deleter | ____ |
| (0,3) | yes, committed | ____ | ____ |
| (0,6) | ____ | no deleter | ____ |

> [!check]- Answer & Why
>
| ctid | `xmin` counts? | `xmax` counts? | Visible? |
| --- | --- | --- | --- |
| (0,2) | yes | **yes**, 205 is the reader itself | **no** |
| (0,5) | **yes**, own xid | no deleter | **yes** |
| (0,3) | yes | **no**, 206 aborted | **yes** |
| (0,6) | **no**, 209 >= 208 | no deleter | **no** |
>
> Transaction 205 sees **apple 5, pear 6, fig 9**.
>
> Apple shows the old value because 203 was unfinished at the snapshot. Pear shows the new value because the reader wrote it. Fig survives because its delete aborted. Plum is too new, even though 209 has committed.

### Boundary Conditions & Failure Modes

| Situation | Where the simple rule breaks | What to do |
| --- | --- | --- |
| `SELECT ... FOR UPDATE` | It can write an xid into `xmax` without deleting anything. | A lock-only `xmax` never hides a version. PostgreSQL records that it is lock-only in the version header. |
| Several transactions lock one row | `xmax` may hold a group id, not an ordinary xid. | Do not look that number up as a transaction. |
| A statement reading while it writes | "My own xid counts" is too coarse. | A statement sees your earlier statements' changes, but its scan does not see the changes it is making itself. |
| Savepoints (named partial-rollback points) | Parts of your transaction get their own sub-ids. | A rolled-back part does not count, even though it was yours. |
| Unique and foreign key checks | They do not rely only on your snapshot. | An `INSERT` can wait on, or fail on, a key that your `SELECT` cannot see. |

The test answers only "what do I read?" It does not decide what happens when you try to change a row that another transaction has changed. It also takes the snapshot as given; *when* PostgreSQL takes one comes next.

A snapshot is **not a backup**. It cannot restore anything. Point-in-time restore needs a base backup plus WAL replay.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem
>
| ctid | value | xmin | xmax |
| --- | --- | --- | --- |
| (0,1) | A | 300 | 313 |
| (0,2) | B | 313 | 316 |
| (0,3) | C | 316 | 0 |
| (0,4) | X | 300 | 310 |
| (0,5) | Y | 310 | 0 |
| (0,6) | Z | 312 | 0 |
>
> Eventual outcomes: 300, 310, 313 and 316 committed; 312 aborted.
>
> 1. What does a reader with no xid see using `310:315:310,312`?
> 2. What does transaction 310, still in progress, see using `310:315:312`?
> 3. A different version has committed `xmin = 300` and `xmax = 313`, but 313 only ran `SELECT ... FOR UPDATE` on it and committed. Is it visible to the reader in question 1?

> [!check]- Answer & Why
>
> 1. **B and X.**
>    - A is hidden because 313 counts as its deleter.
>    - B is visible because 316 >= 315, so its replacement does not count. For the same reason C is hidden.
>    - X is visible and Y hidden because 310 is listed.
>    - Z is hidden because 312 is listed.
> 2. **B and Y.** Transaction 310's own change counts, which hides X and shows Y. Nothing else differs.
> 3. **Yes.** The creator counts, and a lock is not a deletion, whether or not the locker has committed.

> [!question] Transfer: a crash, then a restore  
> A price is 80. Transaction 500 updates it to 95. The WAL record of that change reaches durable storage, but the server crashes before 500 commits.
>
> 1. After redo-only recovery, can the 95 version be on the page? What do new readers see, and why is no undo pass needed?
> 2. Now suppose instead that 500 committed at 10:05, and you restore from a base backup to a target time of 10:00, after the update was logged. What is visible?

> [!check]- Answer & Why
>
> 1. **Yes, the 95 version can be there**, because redo repeats the logged page change. New readers see **80**. Transaction 500 is no longer running, but it has no commit, so its xid does not count. That hides the 95 version and also cancels its `xmax` mark on the 80 version. The visibility test ignores the unfinished work without physically reversing it.
> 2. **80 is visible.** Replay stops before 500's commit, so in the restored server 500 never committed. The same test that handles a crash handles point-in-time restore.

### Retention Anchors

**Decision triggers**

- "Why does this query still show the old value?" Check whether the writer's xid was unfinished in the reader's snapshot.
- "Why is `xmax` nonzero on a row I can see?" The deleter may be unfinished for you, may have aborted, or may only have locked the row.

**Invariants**

- The creator must count and the deleter must not.
- Check in this order: **own xid, then snapshot, then commit status**.
- A snapshot never changes after it is taken, even when transactions listed in it commit.
- A snapshot records transaction ids, not data.

**Error traps**

| Trap | Correction |
| --- | --- |
| "A lower xid is always visible." | It may be unfinished in the snapshot, or aborted. |
| "It has committed, so I see it." | It must also have finished before your snapshot, unless it is your own transaction. |
| "`x = snap.xmax` is included." | It is excluded: the test is `x >= snap.xmax`. |
| "`v.xmin` and `snap.xmin` mean the same thing." | One names a creator, the other marks a boundary. |
| "A snapshot copies the database." | It stores two boundaries and a list of xids. |
