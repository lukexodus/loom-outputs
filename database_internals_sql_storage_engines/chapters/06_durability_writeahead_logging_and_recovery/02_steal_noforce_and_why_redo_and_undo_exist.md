## Steal, No-Force and Why Redo and Undo Exist

### Advance Organizer

You are in the durability chapter. This unit explains why a database needs repair work after a crash, and exactly what that work must do.

Two ideas you already have now collide:

- **Transactions:** a transaction's changes take effect all or nothing, and once it has committed they are kept. An abort discards them.
- **Buffer pool:** the database changes copies of pages in memory frames, and writes a changed (**dirty**) page back to disk later.

Memory is lost in a crash, while disk survives. So after a crash, the data files hold whichever pages happened to be written.

Some words used below:

- **Engine:** the database server program that manages the data.
- **Crash:** the server stops suddenly and everything in memory is gone.
- **Recovery:** repair work done at restart, before new queries are accepted.
- **On disk:** written *and* made durable with `fsync`. A write still sitting in the operating system's page cache does not count.

This unit makes two simplifying assumptions. Each page write happens completely or not at all. After a restart, recovery can tell which transactions committed.

> [!question] Entry Prediction  
> Transaction T1 changes account A from 100 to 70. The engine tells the client "committed". One millisecond later the power fails. What value of A is in the data file: 70, 100, or can't tell? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Can't tell**, unless you know the engine's page-writing policy. "Committed" is a promise about what you will see after recovery. It does not by itself say which data pages have been written. This unit names the policies that decide it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one crash, three pages

Page P1 holds account A, page P2 holds account B, and page P3 holds account C. T1 moves 30 from A to B. T2 lowers C by 50 and has not committed when the crash happens.

| # | Event | Memory A / B / C | Disk A / B / C |
| --- | --- | --- | --- |
| 0 | Start | 100 / 50 / 200 | 100 / 50 / 200 |
| 1 | T1 sets A = 70 | 70 / 50 / 200 | 100 / 50 / 200 |
| 2 | T1 sets B = 80 | 70 / 80 / 200 | 100 / 50 / 200 |
| 3 | T2 sets C = 150 | 70 / 80 / 150 | 100 / 50 / 200 |
| 4 | Pool needs a frame and writes P3 | 70 / 80 / (evicted) | 100 / 50 / **150** |
| 5 | T1 commits and the client is told | 70 / 80 / (evicted) | 100 / 50 / 150 |
| 6 | Pool writes P1 | 70 / 80 / (evicted) | **70** / 50 / 150 |
| 7 | **Crash** | lost | 70 / 50 / 150 |

The disk is now wrong in two ways. A + B is 120 instead of 150, so 30 has vanished. C shows a change that was never committed.

Repair it one change at a time, asking two questions of each.

| Change | Committed? | New value on disk? | Action | Why |
| --- | --- | --- | --- | --- |
| A → 70 | yes | yes | nothing | Disk already keeps the promise |
| B → 80 | yes | no | **redo**: put 80 on P2 | T1 was promised its changes are kept |
| C → 150 | no | yes | **undo**: put 200 back on P3 | T2 never committed, so it must leave no effect |

After repair the values are A = 70, B = 80, C = 200. The transfer is complete and T2 has no effect.

#### Representational: the two questions

```mermaid
flowchart TD
    S["One change found at crash time"] --> Q{"Did its transaction commit?"}
    Q -->|yes| R{"Is the new value on disk?"}
    Q -->|no| U{"Is the new value on disk?"}
    R -->|yes| N1["Do nothing"]
    R -->|no| REDO["REDO: apply the new value"]
    U -->|yes| UNDO["UNDO: restore the old value"]
    U -->|no| N2["Do nothing"]
```

#### Abstract: the rule and the policies

**The invariant** (what must be true after recovery): the data reflects every change of committed transactions and no change of uncommitted ones.

- A **redo obligation** is the duty to reapply a committed change that is missing from disk.
- An **undo obligation** is the duty to remove an uncommitted change that reached disk.

A **policy** is a rule the engine sets for itself about when pages may or must be written. There are two independent choices.

| Question | Policy | Meaning | After a crash |
| --- | --- | --- | --- |
| **Must** all of T's changed pages be on disk before T counts as committed? | **force** | Yes | No redo needed |
|  | **no-force** | No | Redo may be needed |
| **May** a page with an uncommitted change be written to disk? | **steal** | Yes | Undo may be needed |
|  | **no-steal** | No | No undo needed |

The name "steal" means the buffer pool may take a frame away from an unfinished transaction, writing its page out first.

Note the wording. Steal *permits* an early write but does not require one. No-force *does not require* a write at commit but does not forbid one. With both, any mix of old and new pages can be on disk.

|  | **force** | **no-force** |
| --- | --- | --- |
| **no-steal** | neither (see the boundary below) | redo only |
| **steal** | undo only | **redo and undo** |

#### Faded example: your turn

> [!question] Fill in the last three rows  
> T3 has committed. T4 has not. Old values are D = 10, E = 20, F = 30, G = 40.
>
| Change | Committed? | On disk at crash | Action |
| --- | --- | --- | --- |
| T3: D → 11 | yes | 10 | redo to 11 |
| T3: E → 21 | yes | 21 | ? |
| T4: F → 31 | no | 31 | ? |
| T4: G → 41 | no | 40 | ? |

> [!check]- Answer & Why
>
> - **E: nothing.** It is committed and already on disk.
> - **F: undo to 30.** An uncommitted value reached disk.
> - **G: nothing.** The change existed only in memory, so the crash already discarded it.
>
> The recovered values are D = 11, E = 21, F = 30, G = 40.

### First-Principles Mechanism & Misconceptions

#### Why accept both obligations?

Many relational engines, PostgreSQL among them, use **steal + no-force**. It creates the most recovery work, in exchange for freedom during normal running.

**Why steal?** A 128 MiB buffer pool with 8 KiB pages has $128 \times 1024 / 8 = 16{,}384$ frames. Suppose one `UPDATE` changes 20,000 pages. Under no-steal, none of them may be written before commit, so the transaction needs at least $20{,}000 - 16{,}384 = 3{,}616$ frames more than exist. Steal lets the pool write some out and reuse their frames.

**Why no-force?** Suppose a transaction changes 500 scattered pages and each random write takes 5 ms (an illustrative figure). Writing them one after another before replying takes $500 \times 5 = 2{,}500$ ms. Also, if 100 transactions each update the same page and commit, force writes it 100 times. No-force can write it once, later.

#### Misconception 1: "COMMIT writes every changed data page to disk"

> [!question] Predict  
> If this belief were true, which of the two obligations could never arise?

> [!check]- Answer & Why  
> **Redo** could never arise. That belief describes a force engine.
>
> **Refute:** under no-force, step 5 of the trace is legal. T1 was told "committed" while neither P1 nor P2 had been written.
>
> **Repair:** COMMIT guarantees that the changes will survive. Writing the data pages at that moment is only one possible way to achieve this, and a no-force engine uses another.

#### Misconception 2: "Uncommitted changes can never reach the data files"

> [!question] Predict  
> A transaction updates a row and then sits idle without committing. Can the changed page be written to the data file?

> [!check]- Answer & Why  
> **Yes, under steal.**
>
> **Refute:** step 4 of the trace wrote T2's C = 150 to disk.
>
> **Repair:** "uncommitted" controls what counts as true, not where the bytes may be. A steal engine needs a way to cancel such bytes, both after a crash and after an ordinary `ROLLBACK`.

#### Watch both happen in PostgreSQL

Use your disposable database, connected as a superuser. Two tools are needed:

- `pg_buffercache` is an extension that lists what is in each buffer frame. `isdirty = t` means the page was changed in memory and not yet written.
- `CHECKPOINT` is a command that makes PostgreSQL write all dirty pages to disk now.

Setup:

```sql
CREATE EXTENSION IF NOT EXISTS pg_buffercache;
DROP TABLE IF EXISTS acct;
CREATE TABLE acct (id int PRIMARY KEY, balance int);
INSERT INTO acct VALUES (1, 100);
CHECKPOINT;
```

Save this query as `probe.sql`. Run it with `\i probe.sql`.

```sql
SELECT relblocknumber AS page, isdirty
FROM pg_buffercache
WHERE relfilenode = pg_relation_filenode('acct')
  AND reldatabase = (SELECT oid FROM pg_database
                     WHERE datname = current_database())
  AND relforknumber = 0;   -- the table's main data file
```

Run in this order, using two `psql` terminals:

```sql
-- Terminal 1, experiment A
BEGIN;
UPDATE acct SET balance = 150 WHERE id = 1;
COMMIT;
\i probe.sql          -- probe 1

-- Terminal 1, experiment B
CHECKPOINT;
BEGIN;
UPDATE acct SET balance = 999 WHERE id = 1;
\i probe.sql          -- probe 2 (leave the transaction open)

-- Terminal 2
CHECKPOINT;
\i probe.sql          -- probe 3
SELECT balance FROM acct;

-- Terminal 1
ROLLBACK;
SELECT balance FROM acct;
```

> [!question] Predict all three probes and both final balances  
> Write down `t` or `f` for each probe, then the value returned by each `SELECT balance`.

> [!check]- Answer & Why  
> These results come from a run on PostgreSQL 16.16.
>
| Point | Result | What it shows |
| --- | --- | --- |
| Probe 1, after COMMIT | `t` | Committed, but the data page was **not yet written** (no-force) |
| Probe 2, open transaction | `t` | Changed in memory only |
| Probe 3, after terminal 2's CHECKPOINT | `f` | The page was written **while the transaction was uncommitted** (steal) |
| Terminal 2 balance | 150 | Others do not see the uncommitted 999 |
| Balance after ROLLBACK | 150 | The 999 does not count, although its page reached disk |
>
> If probe 1 shows `f`, something else wrote the page in between. Run experiment A again.

#### Where the model changes or breaks

**Old row versions.** PostgreSQL's `UPDATE` adds a new version of the row and keeps the old one. It therefore need not overwrite 999 to undo it. The unfinished version can stay in the file and simply never be shown. A transaction that was in progress at a crash is treated as aborted, so the same hiding applies, and the dead version is cleaned up later. The invariant still holds, but it is met by *hiding* and not by *restoring in place*. Redo is still needed, because probe 1 showed no-force. The traces in this unit assume an engine that overwrites values in place.

**"Force + no-steal needs neither" is fragile.** It holds only if all of a commit's page writes happen as one indivisible step. Suppose the engine is forcing T1's pages, writes P1, and crashes before writing P2. T1 has not committed, yet A = 70 is on disk. Something must undo it.

**The disk must survive.** Redo and undo repair a crash. They cannot recover data files on a destroyed disk.

**Where do the values come from?** In the first trace, recovery needs B's new value 80 and C's old value 200. Neither is in any data page on disk. They must have been durably saved somewhere else. What to save, and when it must reach disk, is the next unit.

### Contrasting Cases

| Case | At crash | Disk compared with the truth | Action |
| --- | --- | --- | --- |
| Late data write | Committed, page still old | behind | redo |
| Early data write | Uncommitted, new value written | ahead | undo |
| **Non-example** | Uncommitted, change only in memory | already correct | none |
| **Non-example** | Committed, page written | already correct | none |

Now put two changes on **one page**. P7 holds X and Y. T5 changes X from 1 to 2 and commits. T6 changes Y from 5 to 6 and does not commit.

| Was P7 written after both changes? | Disk X, Y | Action on X | Action on Y |
| --- | --- | --- | --- |
| Yes | 2, 6 | nothing | undo to 5 |
| No | 1, 5 | redo to 2 | nothing |

The page is the unit of *writing*, but each change carries its own *obligation*. One page can hold both finished and unfinished work.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, say which policy creates the redo obligation and which creates the undo obligation. Explain the cause of each.

> [!check]- Answer & Why  
> **No-force creates redo:** a transaction can commit while its new values exist only in memory, and a crash erases them.
>
> **Steal creates undo:** an uncommitted value can be written to disk, and a crash leaves it there.

> [!question] 2. Discrimination  
> An engine writes all of a transaction's changed pages and calls `fsync` before replying "committed". Its buffer pool may also evict any dirty page at any time. Name both policies and the obligations after a crash.

> [!check]- Answer & Why  
> It is **force + steal**, so it needs **undo only**. Committed changes are already on disk. Uncommitted values may be there too, either from eviction or from a crash partway through the commit-time writes. The `fsync` calls belong to force and say nothing about stealing.

> [!question] 3. Novel transfer  
> The engine overwrites in place and uses steal + no-force. Start values are K = 40, L = 12 (both on page P8), M = 0 (P9) and N = 5 (P10).
>
> 1. T7 sets K = 35.
> 2. T8 sets L = 0.
> 3. The pool writes P8 to disk.
> 4. T7 sets K = 33.
> 5. T7 sets M = 7.
> 6. T7 commits.
> 7. T8 sets N = 4.
> 8. Crash. No other page was written.
>
> Give the disk values, the action for each item, and the recovered values.

> [!check]- Answer & Why
>
| Item | On disk | Action | Recovered | Why |
| --- | --- | --- | --- | --- |
| K | 35 | redo | 33 | T7 committed. Disk holds an intermediate value |
| L | 0 | undo | 12 | T8 is uncommitted and was written along with P8 |
| M | 0 | redo | 7 | T7 committed, P9 was never written |
| N | 5 | none | 5 | T8's change never left memory |
>
> The trap is K. A page that was written once may still be behind, so compare the disk value with the *latest committed* value.

> [!question] 4. Spiral link: the buffer pool  
> Clock-sweep selects an unpinned, dirty frame whose page holds an uncommitted change. What may the pool do under steal, and under no-steal? Is pinning the same thing as no-steal?

> [!check]- Answer & Why  
> Under **steal**, it writes the page and reuses the frame. Under **no-steal**, it must skip that frame and keep looking.
>
> They are **not the same**. A pin protects a frame only while code is actively using the page. No-steal would have to protect it until the transaction commits or aborts, even while it is unpinned.

### Retention Anchors

**Primitives**

- **Force / no-force:** *must* data pages be on disk before commit?
- **Steal / no-steal:** *may* uncommitted changes be written to disk?
- **Redo:** restore a missing committed change.
- **Undo:** cancel an uncommitted change that reached disk.

**Causal edges**

- No-force → disk can be behind → redo.
- Steal → disk can be ahead → undo.
- Steal + no-force → both, with more freedom in choosing when to write.
- Old row versions → unfinished work can be hidden instead of overwritten.

**Refuted beliefs**

- ~~COMMIT writes every changed data page.~~
- ~~Uncommitted changes can never reach the data files.~~
