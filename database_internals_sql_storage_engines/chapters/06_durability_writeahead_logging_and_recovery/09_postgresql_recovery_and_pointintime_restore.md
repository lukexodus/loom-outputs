## PostgreSQL Recovery and Point-in-Time Restore

### Advance Organizer

This unit closes the durability chapter. It covers two different disasters:

| Disaster | Example | What you want back | Tool |
| --- | --- | --- | --- |
| **Crash** | Power fails mid-transaction | Every committed change, nothing unfinished | Crash recovery |
| **Committed mistake** | Someone runs `DELETE` without a `WHERE`, and it commits | The database *before* the mistake | Point-in-time restore |

Crash recovery cannot fix the second one. The bad `DELETE` committed, so crash recovery faithfully preserves it.

**Refreshers**

- **ARIES undo (ch06.it08):** after redo, ARIES reverses unfinished ("loser") transactions and logs each reversal as a compensation log record (CLR), so a second crash is safe.
- **Torn pages (ch06.it04):** a crash can leave a page half-written, so the WAL (write-ahead log) keeps a full image of a page the first time it changes after a checkpoint.

**Words you need first**

- **XID (transaction ID):** a number PostgreSQL gives a transaction that changes data.
- **Row version:** one stored copy of a row. A logical row can have several.
- **`xmin` / `xmax`:** labels on each row version. `xmin` is the XID that created it. `xmax` is the XID that deleted or replaced it (`0` means none).
- **`pg_xact`:** PostgreSQL's small on-disk record of which XIDs committed or aborted.

> [!question] Entry Prediction  
> Account 1 has balance 100. A transaction runs `UPDATE ... SET bal = 0` and does **not** commit. A checkpoint writes the changed page to disk. Then the server crashes. PostgreSQL's recovery has **no undo pass**.
>
> After restart, what does a query show, and what is on the disk page?
>
> - A. Balance 0; the page holds 0.
> - B. Balance 100; the page holds only 100.
> - C. Balance 100; the page holds both 100 and 0.

> [!check]- Answer & Why  
> **C.** PostgreSQL's `UPDATE` does not overwrite the old row. It adds a new version and stamps the old one's `xmax`. The new version reaches disk, but its creator never committed, so no query accepts it.
>
> A would be true only if readers ignored commit status. B would require something to physically remove the new version, which is undo.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. A page after a crash

This is real output from the experiment in the lab below (PostgreSQL 16), with the balances added as a column. XID 731 inserted the two accounts. XID 733 ran the update and was still open at the crash.

| Slot | Row | `xmin` | `xmax` | Creator's status | Shown to a query? |
| --- | --- | --- | --- | --- | --- |
| 1 | id 1, bal **100** | 731 | 733 | committed | **Yes.** Its deleter never committed |
| 2 | id 2, bal 50 | 731 | 0 | committed | **Yes** |
| 3 | id 1, bal **0** | 733 | 0 | aborted | **No.** Its creator never committed |

#### Step 2: Representational. Follow the labels

```mermaid
flowchart LR
  subgraph PAGE["Heap page after restart"]
    V1["Slot 1: id 1, bal 100<br/>xmin 731, xmax 733"]
    V2["Slot 2: id 2, bal 50<br/>xmin 731, xmax 0"]
    V3["Slot 3: id 1, bal 0<br/>xmin 733, xmax 0"]
  end
  subgraph STATUS["Commit status"]
    A["731: committed"]
    B["733: not committed"]
  end
  V1 -->|creator counts| A
  V1 -.->|deleter ignored| B
  V2 -->|creator counts| A
  V3 -.->|creator fails, so hidden| B
```

#### Step 3: Abstract. The rule

Let $C(x)$ be true when transaction $x$ committed, with $C(0)$ false. For a row version $v$:

$$
\text{visible}(v) = C(v.\text{xmin}) \;\land\; \lnot\, C(v.\text{xmax})
$$

A transaction cut off by a crash has no commit, so $C(x)$ stays false. Everything it created is hidden, and every deletion it marked is ignored.

**Boundary:** this simplified rule applies when no other transaction is still running, such as just after a restart. With concurrent transactions, *when* the reader looks also matters. A later chapter adds that.

**Spiral link (ch06.it02):** PostgreSQL is **steal** (uncommitted changes may reach disk) and **no-force** (commit does not wait for data pages). No-force still requires redo. Steal still creates an obligation: unfinished work must have no visible effect. PostgreSQL meets that obligation by *ignoring* versions, not by rewriting pages.

---

### First-Principles Mechanism & Misconceptions

#### Redo-only crash recovery

1. **Find the redo point** of the last completed checkpoint. A PostgreSQL checkpoint is not complete until every page that was dirty when it began has been written, although work continues meanwhile. So recovery needs no dirty page table to decide where to start.
2. **Replay forward every record**, committed or not. This repeats history.
3. **Protect each page.** If a record carries a full-page image, restore the page from it, which repairs a torn page. Otherwise apply the record only if the page LSN is older than the record's LSN.
4. **Replay commit records** by marking those XIDs committed in `pg_xact`.
5. **Stop at the end of the WAL.** There is no step 6.

#### Worked example

The last checkpoint's redo point is LSN 100. Page P on disk has page LSN 90. Then these records reach durable WAL, and the server crashes before P is written.

| LSN | Record | Recovery does | Why |
| --- | --- | --- | --- |
| 110 | T901 updates account 1 from 100 to 0 (on P) | Restores P from the full-page image | First change to P since the checkpoint. The image includes the change |
| 120 | T902 inserts account 3 (on P) | Applies it | Page LSN 110 is older than 120 |
| 130 | T902 COMMIT | Marks 902 committed | The commit record is the durable proof |
| end | none | Finishes | T901 has no commit, so its work stays hidden |

A query now shows account 1 with **100**, plus accounts 2 and 3. ARIES would next undo LSN 110 and write a CLR. PostgreSQL does neither.

#### PostgreSQL versus ARIES

| Question | ARIES | PostgreSQL |
| --- | --- | --- |
| Write-ahead rule and page LSN test? | Yes | Yes |
| Replays uncommitted changes during redo? | Yes | Yes |
| Analysis pass to rebuild transaction and dirty page tables? | Yes | No separate pass |
| Undo pass and CLRs? | Yes | **No** |
| Where is the "before" value? | In log records, used to reverse the page | In the old row version on the heap |
| Cost of aborting a huge transaction | Undo every change | Record the abort; row data is untouched |

**What you pay:** dead versions occupy space until a background cleanup called **VACUUM** makes it reusable. This contributes to the bloat you met with B-trees and fill factor.

#### Misconception 1: "PostgreSQL implements ARIES, undo pass included"

> [!question] Predict  
> A transaction has updated 1,000,000 rows when the server crashes. How many row changes must recovery reverse?

> [!check]- Answer & Why  
> **Zero.**
>
> **Refute:** in the page above, slot 3 is *still there* after recovery finished. An undo pass would have reversed it.
>
> **Repair:** PostgreSQL shares several ideas with ARIES (write-ahead rule, page LSNs, repeating history), but it replaces undo with old row versions plus commit status. Redo time still depends on how much WAL follows the checkpoint.

#### Point-in-time restore: going back on purpose

Crash recovery starts from the *current* data files, which already contain the bad `DELETE`. To go back, you need two other things:

- A **base backup**: a file copy of the whole **cluster** (PostgreSQL's word for one server's entire data directory), taken while the server runs, usually with `pg_basebackup`.
- An **archive**: saved copies of the WAL. The WAL is stored as fixed-size files called **segments** (16 MB by default). A setting named `archive_command` copies each finished segment somewhere safe.

The files in a base backup are copied while they are changing, so they can disagree with each other. Replaying the WAL written during the copy makes them consistent. Continuing the replay moves the copy forward in time.

$$
\text{database at time } t = \text{base backup} + \text{redo of WAL up to } t
$$

Recovery only moves **forward**. So the stop point must be later than the moment the base backup finished. [postgresql](https://www.postgresql.org/docs/16/continuous-archiving.html)

#### Worked trace: stop just before a bad `DELETE`

| Step | Original server | Restore does | Reason |
| --- | --- | --- | --- |
| 1 | T731 inserts rows 1, 2, 3; commits | Gets them from the base backup | They existed when the copy was made |
| 2 | **Base backup** | Starts replay here | The copy needs WAL to become consistent |
| 3 | T732 inserts row 4; commits | Replays it | Committed before the target |
| 4 | *You note the target time* |  |  |
| 5 | T733 deletes all rows, writing `xmax` = 733 | **Replays it** | Recovery has not yet met a commit later than the target |
| 6 | T733 COMMIT | **Stops before it** | This commit is later than the target |
| 7 | T734 inserts row 5; commits | Never sees it | It comes after the stop |

```mermaid
flowchart LR
  subgraph BK["In the base backup"]
    A["T731: rows 1, 2, 3"]
  end
  subgraph RE["Replayed from WAL"]
    C["T732: row 4, committed"] --> D["T733: delete marks on rows 1 to 4"]
  end
  subgraph NO["Not replayed"]
    E["T733: COMMIT"] --> F["T734: row 5"]
  end
  A --> C
  D -->|stop here| E
```

The restored table contains rows 1 to 4, and each still carries `xmax = 733`. The deletion marks are on the page, but 733 never committed *in this restored history*. The crash visibility rule handles it, with no undo.

#### The settings that control a restore

| Setting or file | Job |
| --- | --- |
| `restore_command` | How to fetch a segment from the archive |
| `recovery.signal` | An empty file meaning "recover from the archive" |
| `recovery_target_time` | Stop at this time, judged by commit and abort records |
| `recovery_target_xid` | Alternative: stop at a given transaction. Add `recovery_target_inclusive = off` to stop *before* its commit |
| `recovery_target_action` | `pause` (default) lets you inspect read-only; `promote` ends recovery and accepts writes |

When the restore ends, PostgreSQL starts a new **timeline**, a number in the WAL file names. This keeps the restored server's new history from overwriting the old one.

#### Handling a real incident

1. Keep the damaged server's files, especially `pg_wal/`, which may hold WAL not yet archived.
2. Pick the newest base backup that **finished before** the target.
3. Restore a copy of it into a **separate** directory or server.
4. Set `restore_command` and the target, create `recovery.signal`, and start with `pause`.
5. Inspect. If correct, run `SELECT pg_wal_replay_resume();` to finish. If you stopped too early, set a later target and restart. If too late, begin again from the backup.
6. Copy the missing rows back into the original.

Step 6 matters because this method restores a whole cluster, not a chosen part of it. Rewinding the live server would also discard every later commit, such as row 5. [postgresql](https://www.postgresql.org/docs/16/continuous-archiving.html)

#### Misconception 2: "Archived WAL is a complete backup"

> [!question] Predict  
> You have the archive but no base backup. You create a new empty cluster and tell it to recover from that archive. What happens?

> [!check]- Answer & Why  
> **The server refuses to start.** Running this on the lab's archive produced:
>
> 
>
```text
LOG:    WAL file is from different database system: ...
PANIC:  could not locate a valid checkpoint record
```
>
> **Refute:** WAL belongs to one particular cluster. Its records are mostly *changes to existing pages*, such as "mark slot 1 deleted by 733". They assume the right starting pages are already there.
>
> **Repair:** a restore needs a base backup **and** an unbroken run of archived WAL reaching back to at least the backup's start. PostgreSQL offers no supported way to rebuild a cluster from WAL alone. [postgresql](https://www.postgresql.org/docs/16/continuous-archiving.html)

#### Run it yourself (disposable lab)

Run as a normal (non-root) user on Linux or WSL. Set `PGBIN` to your PostgreSQL program folder. Both scripts were tested on PostgreSQL 16. Your XIDs and times may differ.

**Experiment 1, `crash.sh`:** run with `bash crash.sh`.

```bash
PGBIN=/usr/lib/postgresql/16/bin      # folder that holds pg_ctl
LAB=/tmp/redo-lab                     # throwaway: erased on every run
rm -rf "$LAB"; mkdir -p "$LAB"
"$PGBIN/initdb" -D "$LAB/data" -A trust >/dev/null   # trust: no password, lab only
start() { "$PGBIN/pg_ctl" -D "$LAB/data" -o "-p 5441 -k $LAB -c autovacuum=off" -l "$LAB/server.log" -w start >/dev/null; }
q() { "$PGBIN/psql" -X -h "$LAB" -p 5441 -d postgres "$@"; }

start
q -c "CREATE TABLE acct(id int PRIMARY KEY, bal int)" \
  -c "INSERT INTO acct VALUES (1,100),(2,50)" \
  -c "CREATE EXTENSION pageinspect"       # add-on that shows raw page contents

# Background session: update a row, then stall without committing
q -c "BEGIN" -c "UPDATE acct SET bal = 0 WHERE id = 1" -c "SELECT pg_sleep(60)" >/dev/null 2>&1 &
sleep 2
q -c "CHECKPOINT"                         # pushes the uncommitted change to disk
"$PGBIN/pg_ctl" -D "$LAB/data" -m immediate stop >/dev/null   # simulated crash
start                                     # crash recovery runs here

q -c "SELECT xmin, xmax, * FROM acct ORDER BY id"
q -c "SELECT lp, t_xmin, t_xmax, pg_xact_status(t_xmin::text::xid8) AS creator
      FROM heap_page_items(get_raw_page('acct', 0))"
grep -E 'not properly|redo starts|redo done' "$LAB/server.log"
"$PGBIN/pg_ctl" -D "$LAB/data" stop >/dev/null
```

Look for two visible rows, three stored versions, and "redo" log messages with no undo stage. Here the checkpoint came *after* the update, so recovery did not even replay it. The hidden version simply stays on disk.

**Experiment 2, `pitr.sh`:** run with `bash pitr.sh`.

```bash
PGBIN=/usr/lib/postgresql/16/bin
LAB=/tmp/pitr-lab                         # throwaway: erased on every run
rm -rf "$LAB"; mkdir -p "$LAB/archive"
"$PGBIN/initdb" -D "$LAB/data" -A trust >/dev/null

# 1. Turn on archiving BEFORE the backup
cat >> "$LAB/data/postgresql.conf" <<CONF
port = 5442
unix_socket_directories = '$LAB'
autovacuum = off
archive_mode = on
archive_command = 'test ! -f $LAB/archive/%f && cp %p $LAB/archive/%f'
CONF
"$PGBIN/pg_ctl" -D "$LAB/data" -l "$LAB/data.log" -w start >/dev/null
q() { "$PGBIN/psql" -X -h "$LAB" -p 5442 -d postgres "$@"; }

# 2. Data, base backup, more data
q -c "CREATE TABLE orders(id int)" -c "INSERT INTO orders VALUES (1),(2),(3)"
"$PGBIN/pg_basebackup" -h "$LAB" -p 5442 -D "$LAB/base" --checkpoint=fast
q -c "INSERT INTO orders VALUES (4)"

# 3. Note the time, make the mistake, keep working
T=$(q -Atc "SELECT clock_timestamp()"); echo "target = $T"
sleep 1
q -c "DELETE FROM orders"
q -c "INSERT INTO orders VALUES (5)"
q -c "SELECT pg_switch_wal()"             # close the current segment so it is archived
sleep 3
"$PGBIN/pg_ctl" -D "$LAB/data" stop >/dev/null

# 4. Restore a COPY of the backup up to the target
cp -a "$LAB/base" "$LAB/restore"
cat >> "$LAB/restore/postgresql.conf" <<CONF
port = 5443
archive_mode = off
restore_command = 'cp $LAB/archive/%f %p'
recovery_target_time = '$T'
recovery_target_action = 'promote'
CONF
touch "$LAB/restore/recovery.signal"
"$PGBIN/pg_ctl" -D "$LAB/restore" -l "$LAB/restore.log" -w start >/dev/null
sleep 2
"$PGBIN/psql" -X -h "$LAB" -p 5443 -d postgres -c "SELECT xmin, xmax, id FROM orders ORDER BY id"
grep -E 'recovery stopping|timeline ID:' "$LAB/restore.log"
"$PGBIN/pg_ctl" -D "$LAB/restore" stop >/dev/null
```

Look for rows 1 to 4 with a nonzero `xmax`, and a log line saying recovery stopped **before commit** of that same XID.

`pg_switch_wal()` matters: only finished segments are archived. If the archive ends before your target is reached, recovery reports an error instead of claiming success.

#### Faded example: now you trace it

> [!question] Complete the restore  
> The base backup finished with row A (qty 5) created by committed transaction 800. Afterwards:
>
| Time | Event |
| --- | --- |
| 10:00 | T810 changes A to 4 and commits |
| 10:02 | T811 changes A to 0 (the mistake) |
| 10:03 | T812 inserts row B (qty 9) |
| 10:04 | T812 commits |
| 10:05 | T811 commits |
| 10:06 | T813 inserts row C and commits |
>
> Target: **10:04:30**. The first step is done: replay stops just before the first commit later than the target, which is **T811's**.
>
> Now fill in the blanks.
>
| Version | `xmin` | `xmax` | Visible? |
| --- | --- | --- | --- |
| A, qty 5 | 800 | 810 | ___ |
| A, qty 4 | 810 | 811 | ___ |
| A, qty 0 | 811 | 0 | ___ |
| B, qty 9 | 812 | 0 | ___ |
>
> What happens to row C?

> [!check]- Answer & Why
>
| Version | Visible? | Why |
| --- | --- | --- |
| A, qty 5 | No | Its deleter, 810, committed |
| A, qty 4 | **Yes** | Creator 810 committed; deleter 811 did not |
| A, qty 0 | No | Creator 811 did not commit |
| B, qty 9 | **Yes** | 812 committed before the target |
>
> Row C is **never replayed**, so no version of it exists. Note that T812 started *after* the mistake began but is kept: **commit time** decides, not start time.

---

### Contrasting Cases

| Case | What to do | Outcome | Deciding feature |
| --- | --- | --- | --- |
| Crash during an uncommitted `UPDATE` | Restart | Old value shown; new version hidden | Never committed |
| `DELETE`, then `ROLLBACK` | Nothing more | Rows stay visible | The abort means the delete does not count |
| Committed bad `DELETE` | Point-in-time restore | Rows present in the restored copy | Replay stops before the commit |
| **Non-example:** restart after a committed bad `DELETE` | Does not help | Rows stay deleted | Crash recovery preserves commits |
| **Non-example:** a second server continuously replaying your WAL | Does not help once it catches up | It deletes the rows too | It copies the same history |
| **Non-example:** last night's `pg_dump` (rows exported as SQL or an archive file) | Can reload last night's data | Cannot roll forward | Such dumps are not file-level backups and WAL replay cannot use them [postgresql](https://www.postgresql.org/docs/16/continuous-archiving.html) |

`pg_basebackup` by default also includes the WAL written during the copy. So a base backup can be restored on its own, but only to the point where that backup finished.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> Explain why PostgreSQL needs no undo pass. Name what is kept on the page and what a reader checks.

> [!check]- Answer & Why  
> Updates and deletes keep the old row version on the heap, labelled with `xmax`. Readers check whether `xmin` and `xmax` committed. A transaction cut off by a crash has no commit, so its new versions are hidden and its deletion marks are ignored. Nothing has to be physically reversed.
>
> An answer of "it never writes uncommitted data to disk" is wrong: PostgreSQL does steal.

> [!question] 2. Discrimination  
> Label each as **ARIES only**, **PostgreSQL only**, or **both**.
>
> - (a) Redo replays a loser's changes.
> - (b) A reversal writes a CLR.
> - (c) The old row version on the heap supplies the earlier value.
> - (d) The page LSN prevents applying a change twice.

> [!check]- Answer & Why
>
> - (a) **Both.** Each repeats history.
> - (b) **ARIES only.** CLRs record undo progress, and PostgreSQL has no undo pass.
> - (c) **PostgreSQL only**, within this comparison. ARIES reverses changes using log information.
> - (d) **Both.** PostgreSQL's full-page images overwrite the page outright; other records use the LSN test.

> [!question] 3. Novel transfer  
> XID 901 was open at a crash, and some of its row versions are on disk. Why must the restarted server never give 901 to a new transaction? How can it learn that 901 was already used?

> [!check]- Answer & Why  
> If a new transaction reused 901 and committed, $C(901)$ would become true. The dead transaction's versions would suddenly appear, and its deletion marks would take effect.
>
> A checkpoint records the next XID to hand out. During redo, PostgreSQL advances it past any higher XID found in the WAL. The write-ahead rule guarantees that a page change cannot reach disk before its log record, so disk cannot hold a trace of 901 that the durable WAL knows nothing about.

> [!question] 4. Novel transfer  
> Base backups finished Sunday 02:00 and Wednesday 02:00. The archive is unbroken. A bad `DELETE` committed Tuesday 14:00 and was noticed Thursday. Which backup do you use, what target do you set, and how do you keep Wednesday's legitimate orders?

> [!check]- Answer & Why  
> Use **Sunday's** backup. Wednesday's finished after the mistake, and recovery cannot move backward.
>
> Set a target just before Tuesday's 14:00 commit, and restore into a **separate** server. Then copy the deleted rows back into the live database. The live database keeps Wednesday's orders. The restored copy does not have them.

> [!question] 5. Spiral link (ch06.it02)  
> Steal normally creates an undo obligation and no-force a redo obligation. How does PostgreSQL meet each?

> [!check]- Answer & Why  
> **Redo:** replay WAL from the checkpoint's redo point, because committed changes may be missing from data pages.
>
> **Undo obligation:** the old version remains on the heap, and commit status hides unfinished work. The obligation is met when rows are read, not by a recovery pass.

---

### Retention Anchors

**Primitives**

- Row version: `xmin` created it; `xmax` ended or tried to end it.
- Commit status decides whether those labels count.
- Restore = base backup + archived WAL replay.

**Causal edges**

- Old versions are kept → unfinished work can be ignored → no undo pass.
- No undo pass → aborts are cheap → dead versions need VACUUM.
- Replay stops before the bad commit → its delete marks do not count → rows reappear.
- Recovery moves only forward → the backup must finish before the target.

**Refuted**

- ✗ "PostgreSQL is ARIES with all three passes." It redoes, and does not undo.
- ✗ "Archived WAL alone is a backup." It needs a base backup to apply to.
