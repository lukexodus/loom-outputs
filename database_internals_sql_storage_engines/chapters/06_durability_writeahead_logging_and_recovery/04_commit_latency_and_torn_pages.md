## Commit Latency and Torn Pages

### Advance Organizer

**Where you are.** In *The Write-Ahead Rule* you saw that a change's log record must reach durable storage before the changed data page does, and that a normal commit is reported only after its commit record is flushed.

**The two problems this unit solves.**

1. **Waiting is slow.** Every commit that waits for a flush pays for that flush. Can commits share the cost, or skip the wait?
2. **Page writes can stop halfway.** A power cut during a page write can leave a page that is part old and part new.

**Terms used throughout:**

| Term | Plain meaning |
| --- | --- |
| WAL (write-ahead log) | The append-only log of changes |
| WAL buffer | The database server's own memory, where new log records wait first |
| Flush | Force data onto durable storage (`fsync` or a similar call) |
| Commit latency | Time from sending `COMMIT` to receiving the reply |
| Process crash | The database server dies, but the operating system (OS) keeps running |
| Power cut | Everything held only in memory vanishes, including the OS page cache |

This unit assumes one server with no replicas (extra copies on other machines).

---

> [!question] Entry Prediction  
> A server runs with `synchronous_commit = off`. Transactions T1, T2 and T3 commit in that order, each moving money between two accounts. All three clients receive `COMMIT`. A few milliseconds later the power fails.
>
> Which outcomes are possible after restart?
>
> - (a) All three transfers are present.
> - (b) T1 and T2 are present, T3 is completely gone.
> - (c) T1 is gone, but T3 is present.
> - (d) T3 took money from one account but never added it to the other.
>
> Write down your choices and one reason.

> [!check]- Answer & Why  
> **(a) and (b) are possible. (c) and (d) are not.**
>
> The log is flushed front to back, so what survives is the log up to some point. T3 can be beyond that point (b), or the flush may have just caught up (a). T1 cannot be missing while the later T3 survives. A transfer cannot be half present, because a transaction without a durable commit record is treated as not committed, and its changes are removed or never applied.

---

### Concrete-to-Abstract Model

#### 1. The three places a commit record can be

Recall from *write(), the Page Cache, fsync and What a Crash Erases*: `write()` copies bytes into the OS page cache, which is still memory. `fsync` is what makes them durable.

```mermaid
flowchart LR
    T["Transaction adds<br/>its commit record"] --> B["1. WAL buffer<br/>server memory"]
    B -->|"write()"| C["2. OS page cache<br/>kernel memory"]
    C -->|"fsync"| D["3. Durable storage"]
    B -.->|"synchronous_commit = off<br/>reply here"| R1["Client hears COMMIT"]
    D -.->|"synchronous_commit = on<br/>reply here"| R2["Client hears COMMIT"]
```

A process crash destroys place 1. A power cut destroys places 1 and 2. Only place 3 survives both.

#### 2. Group commit: many commits, one flush

Suppose one flush takes 4 ms (an illustrative figure; real drives vary widely). If every commit needs its own flush, one after another, the server can finish at most $1 / 0.004 = 250$ commits per second.

But a flush makes durable **everything in the log up to a position**, not just one record. So transactions that are waiting at the same time can share it. This is **group commit**: one flush completes many commits. Each client still waits until its own record is durable, so **no safety is given up**.

If 20 commits share each 4 ms flush, the limit becomes $20 / 0.004 = 5000$ commits per second.

PostgreSQL does this automatically. The settings `commit_delay` (default 0) and `commit_siblings` can add a short deliberate pause so that more commits join a flush, but you do not need them to get group commit.

#### 3. Asynchronous commit: reply before the flush

With **asynchronous commit** (`synchronous_commit = off`), the server replies as soon as the commit record is in the WAL buffer. A background process, the *WAL writer*, flushes it shortly afterwards.

- **Gain:** the client does not wait for a flush.
- **Price:** a crash or power cut can erase commits the client was already told about.
- **Size of the risk window:** PostgreSQL documents at most $3 \times$ `wal_writer_delay`. At the default 200 ms, that is 600 ms.

The write-ahead rule **stays in force**. A changed data page still cannot reach disk before its log records do. So the disk never holds a change that the durable log knows nothing about.

#### Try it (disposable database, in psql)

In psql, a statement run outside `BEGIN` is its own transaction and commits immediately.

```sql
CREATE TABLE ping (n int);
\timing on
SHOW synchronous_commit;
INSERT INTO ping VALUES (1);
SET synchronous_commit = off;
INSERT INTO ping VALUES (2);
RESET synchronous_commit;
```

The second insert is usually faster. The gap depends on how long your storage takes to flush, and on some laptops or virtual machines it is tiny or noisy. Repeat each insert several times before comparing.

#### 4. Torn pages: 8 KiB is not one indivisible write

A PostgreSQL page is 8 KiB. The layers underneath may move it in smaller pieces, such as 4 KiB blocks or 512-byte sectors (a *sector* is a small unit the drive reads and writes). A power cut can land between pieces. The result is a **torn page**: some pieces new, others old.

Here is a simplified page with two 4 KiB halves. A tidy-up moves live row B into the space of dead row A. To stay small, the log record says only *"copy the row at offset 3000 to offset 6000, then wipe 3000"*. It does **not** contain B's bytes.

| Page state | Half 1 (bytes 0–4095) | Half 2 (bytes 4096–8191) |
| --- | --- | --- |
| Before | offset 3000: **row B** | offset 6000: dead row A |
| Intended | offset 3000: wiped | offset 6000: **row B** |
| Torn by power cut | offset 3000: wiped (new) | offset 6000: dead row A (old) |

Now replay the record on the torn page. It copies offset 3000, which is already wiped, over offset 6000. **Row B is destroyed.** A short change record assumes it starts from an intact page.

#### 5. Full-page image: log a complete copy to repair from

A **full-page image** is a copy of the whole page, stored inside the log. Recovery does not read the damaged page at all. It overwrites it with the image, then replays later records on top.

PostgreSQL does not do this for every change. It logs the image on the **first change to a page after each checkpoint**. A *checkpoint* is a periodic point at which the server makes sure earlier changed pages are safely on disk (the subject of the next unit). The setting is `full_page_writes`, on by default. The unused free space in the middle of a page is left out of the image.

```mermaid
sequenceDiagram
    participant L as WAL on durable storage
    participant P as Page 7 on disk
    Note over L: 1. Full image of page 7 (with the change) is flushed
    Note over P: 2. Only then may the 8 KiB page write start
    Note over P: 3. Power cut leaves page 7 torn
    L->>P: 4. Restart: overwrite all of page 7 with the image
```

Step 2 is the write-ahead rule. **Whenever a page is at risk of tearing, its repair copy is already durable.**

#### See the image appear (disposable database)

`CHECKPOINT` needs a superuser or the `pg_checkpoint` role. `generate_series(1, 100)` produces the numbers 1 to 100, which gives us 100 rows on one page.

```sql
DROP TABLE IF EXISTS tp;
CREATE TABLE tp (id int, v int);
INSERT INTO tp SELECT g, 0 FROM generate_series(1, 100) AS g;
CHECKPOINT;
EXPLAIN (ANALYZE, WAL, COSTS OFF) UPDATE tp SET v = v + 1 WHERE id = 1;
EXPLAIN (ANALYZE, WAL, COSTS OFF) UPDATE tp SET v = v + 1 WHERE id = 1;
```

Read the `WAL:` line in each output. With default settings, expect the first to show `fpi=1` (one full-page image) and a few thousand bytes. The second should show no `fpi=` entry and far fewer bytes. Note that `EXPLAIN ANALYZE` really runs the update.

#### The three invariants

An *invariant* is a statement that stays true if the system is set up as described.

1. **Acknowledged means durable** (`synchronous_commit = on`): if the client heard `COMMIT`, the commit survives.
2. **Survivors form a prefix** (on or off): the commits that survive are those whose records lie within the durable part of the log. A later one never survives while an earlier one is lost.
3. **Torn pages are repairable** (`full_page_writes = on`): a durable full image exists before the page write that could tear.

All three depend on `fsync = on` and on storage that tells the truth when it says a flush has finished.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: tracing group commit

**Setup:** one flush takes 4 ms. **Rule:** a flush covers only the records already in the log when it *starts*. Commit records arrive at 0, 1, 2, 3 and 5 ms.

| Step | What happens | Why |
| --- | --- | --- |
| 0 ms | Flush A starts for T1 | Nothing else is waiting |
| 1–3 ms | T2, T3, T4 add records and wait | Flush A started too early to cover them |
| 4 ms | A finishes; flush B starts for T2, T3, T4 | One flush covers all three |
| 5 ms | T5 adds its record and waits | B has already started |
| 8 ms | B finishes; flush C starts for T5 | T5 is the only one waiting |
| 12 ms | C finishes |  |

Latency is finish time minus arrival time:

|  | T1 | T2 | T3 | T4 | T5 | Average | Flushes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Group commit | 4 | 7 | 6 | 5 | 7 | **5.8 ms** | **3** |
| One flush each | 4 | 7 | 10 | 13 | 15 | **9.8 ms** | **5** |

Notice that a commit can wait **longer than one flush**: the rest of the current flush plus all of the next.

> [!question] Faded Practice A  
> Now one flush takes 5 ms. Commit records arrive at 0 (T1), 2 (T2), 4 (T3), 6 (T4) and 9 ms (T5). Flush A runs from 0 to 5 ms and covers T1. Complete the trace: which commits do the later flushes cover, what is each latency, and how many flushes are there?

> [!check]- Answer & Why
>
> - **Flush B, 5–10 ms:** T2 and T3. T4 arrives at 6 ms, after B has started.
> - **Flush C, 10–15 ms:** T4 and T5. Both arrived while B was running.
> - **Latencies:** T1 = 5, T2 = 8, T3 = 6, T4 = 9, T5 = 6 ms. The average is 6.8 ms.
> - **Flushes:** 3 for 5 commits.
>
> The deciding question for each commit is "which is the first flush that *starts* after my record is in the log?"

#### Worked example B: a power cut under asynchronous commit

**Setup:** `synchronous_commit = off`, `fsync = on`. An LSN is a position in the log. All three clients heard `COMMIT`.

| Transaction | Commit record LSN |
| --- | --- |
| T1 | 100 |
| T2 | 200 |
| T3 | 300 |

At the power cut, the log is durable up to LSN 250.

1. **Compare each commit record with 250.** T1 (100) and T2 (200) are within it. T3 (300) is not.
2. **T1 and T2 survive.** Recovery redoes any of their changes missing from data pages.
3. **T3 is lost as a whole.** It has no durable commit record, so it counts as uncommitted.
4. **Check for leftovers on disk.** The write-ahead rule ensures any T3 change that reached a data page has a durable log record, so recovery can undo it.

**Result:** the database is consistent but slightly out of date. The client was still told T3 succeeded, so anything done outside the database because of it (such as sending a receipt) is now wrong.

> [!question] Faded Practice B  
> Same settings. Commit records: T1 at LSN 510, T2 at 560, T3 at 640. T2 read a row that T1 had written. The log is durable up to 600.
>
> 1. Which transactions survive?
> 2. Could the cut have left T2 present but T1 missing?

> [!check]- Answer & Why
>
> 1. **T1 and T2 survive; T3 is lost.** Their positions 510 and 560 are within 600, while 640 is beyond it.
> 2. **No.** T1's commit record comes earlier in the log than T2's. Any flush that reaches 560 has already covered 510. So a surviving transaction never depends on a committed result that vanished.

#### Misconception repair 1: "Turning off `synchronous_commit` can corrupt the database"

**It cannot, by itself.** It changes only *when the client gets the reply*. It does not change the *order* in which log and data pages reach storage.

`fsync = off` is very different. The server stops forcing anything to storage, so the OS may save a data page **before** the log record that describes it. After a power cut there may be a half-finished change on disk with no log to redo or undo it. That is corruption.

| Setting changed from safe default | Process crash | Power cut |
| --- | --- | --- |
| None (all `on`) | No acknowledged commit lost; no damage | Same |
| `synchronous_commit = off` | Recent commits may be lost; consistent | Same |
| `fsync = off` | No damage, because the OS cache survives | Lost commits and **possible corruption** |
| `full_page_writes = off` | No torn-page damage | A torn page may be **unrepairable** |

Each row changes one setting and leaves the others on. `synchronous_commit` can be set for a single session or transaction. `fsync` and `full_page_writes` apply to the whole server.

#### Misconception repair 2: "Writing an 8 KiB page is atomic"

*Atomic* means all or nothing. A successful `write()` call does not promise that. It only places bytes in the page cache. Even `fsync` promises that data is durable **once it returns**, not that a power cut *during* the flush leaves all of it or none of it.

Two boundary conditions:

- A **checksum** (a small number computed from the page's bytes to reveal damage) can **detect** a torn page. It cannot rebuild the missing content.
- The **log's own tail** can also be torn. Log records carry checksums, and recovery stops at the first incomplete one. A commit whose flush never finished was never acknowledged under synchronous commit.

Turning `full_page_writes` off is justified only if the whole storage stack guarantees that 8 KiB page writes cannot tear. Do not assume it does.

---

### Exit Check (Production & Transfer)

Answer from memory, in writing, before opening each key.

> [!question] Exit 1: explain the cause  
> Both `synchronous_commit = off` and `fsync = off` make commits faster. Explain why, after a power cut, one can only lose recent transfers while the other can leave the database damaged.

> [!check]- Answer & Why  
> With `synchronous_commit = off`, only the client's wait is removed. The log is still flushed in order, and data pages still wait for their log records. The durable state is therefore a slightly older but complete history: missing transactions have no surviving effect.
>
> With `fsync = off`, nothing forces the log to storage before the data pages. A data page can survive while its log record vanishes. Recovery then has no way to know about or repair that change.
>
> A complete answer names **ordering** as the difference, not just "one is riskier".

> [!question] Exit 2: a new situation  
> A single script, on one connection, inserts 10,000 rows, each in its own transaction. Each commit flush takes 4 ms.
>
> 1. About how long does the script spend waiting for flushes?
> 2. A colleague says, "Group commit will take care of it." Are they right?
> 3. Give two fixes that keep `fsync = on`, and what each one gives up.

> [!check]- Answer & Why
>
> 1. $10{,}000 \times 4\text{ ms} = 40{,}000\text{ ms} = 40$ seconds.
> 2. **No.** The script sends the next transaction only after the previous commit returns, so there is never a second commit to share the flush. Group commit needs **concurrency** (several transactions in progress at once).
> 3. Either of these:
>    - **Put the inserts in one transaction.** There is one commit flush instead of 10,000. The cost is that a failure before commit loses the whole batch, not just the last row.
>    - **Use `SET synchronous_commit = off` for this session.** The script stops waiting for flushes. The cost is that a crash may erase recently acknowledged rows, so the script must be able to find and resend them.

> [!question] Exit 3: judge an incident  
> A server has `synchronous_commit = on`, `fsync = on` and `full_page_writes = off`. Power fails.
>
> 1. An operator says, "Every commit was flushed, so the data is safe." What is wrong with this?
> 2. Separately, one client sent `COMMIT` for a payment and the power failed before any reply arrived. Should the application assume the payment was lost?

> [!check]- Answer & Why
>
> 1. A durable log is not enough if recovery cannot apply it to a damaged page. A data page being written during the cut may be torn, and without a full-page image there may be no intact starting copy. Even previously committed rows on that page could be damaged. Synchronous commit protects the **log**; full-page images protect against **torn data pages**.
> 2. **No. The outcome is unknown.** The commit record may have become durable just before the reply could be sent. The application must look up the payment (for example, by a unique payment ID) before retrying. "Heard `COMMIT`" implies "survives", but "heard nothing" does not imply "lost".

---

### Retention Anchors

**Core primitives**

- **Group commit:** waiting commits share one flush. It is safe, and it helps only when commits overlap.
- **Asynchronous commit:** reply first, flush soon after. A short tail of acknowledged commits is at risk.
- **Torn page:** a page write that landed only partly.
- **Full-page image:** a whole-page copy in the log, taken on the first change after a checkpoint.

**Causal edges**

- A flush covers a log prefix → many commits can share it.
- The log is flushed in order → surviving commits are a prefix.
- Change records need an intact page → torn pages need a full image.
- The image is flushed before the page write → the repair copy exists when tearing is possible.

**Boundaries**

- `synchronous_commit = off` risks **recent commits**, not consistency.
- `fsync = off` risks **corruption** after a power cut or OS crash.
- `full_page_writes = off` risks **unrepairable torn pages**.
- No setting can make up for storage that reports a flush as finished when it is not.

**One-line test for any scenario:** ask *what was durable, in what order, and was there an intact page to start from?*
