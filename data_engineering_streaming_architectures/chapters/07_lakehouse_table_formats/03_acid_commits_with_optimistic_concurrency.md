## ACID Commits with Optimistic Concurrency

**Prerequisite refresher**

- **Iceberg metadata tree (ch07.it02):** a table metadata file points to snapshots, each snapshot has a manifest list, the list points to manifests, and manifests list the data files.
- **Atomicity and the WAL (ch00.it06):** a change happens entirely or not at all, and one durable step decides which.
- **Compare-and-swap (ch00.it07):** "change this value to the new one only if it still equals what I last read."

**Scope:** one Iceberg table (the format version 1–3 tree you just learned), with a catalog that can do a conditional update.

---

### Advance Organizer

The metadata tree describes what one version of a table contains. This unit answers the next question: **how does a table move from one version to the next when several jobs write at once?**

For example, a streaming job appends new events while a repair job fixes old ones. You need both results to survive, and no reader should see half of either.

A new term: a **catalog** is a small service or database that records, for each table name, which metadata file is current. That record is the **current pointer**.

**ACID** is four promises about a transaction:

| Letter | Plain meaning | What provides it here |
| --- | --- | --- |
| Atomicity | All of a commit appears, or none | One pointer change |
| Consistency | The table moves from one valid version to another | Each version is a complete tree. Unlike Postgres, Iceberg does **not** enforce unique keys for you |
| Isolation | Concurrent work does not expose half-done states | Readers stay on one snapshot, and writers are checked at commit |
| Durability | A committed change survives crashes | Files and pointer are stored durably before success is reported |

> [!question] Entry Prediction  
> Table `events` is at snapshot S7 with 100 rows. Writer A wants to append 10 rows and Writer B wants to append 5. Both read S7. A commits first. A reader started before A committed and finishes after B commits.
>
> Predict: (1) What happens when B tries to commit? (2) How many rows does the table end with? (3) How many rows does the reader see?

> [!check]- Answer & Why
>
> 1. B's first attempt is **refused**, because the table is no longer at S7. B rebuilds its metadata on top of A's version and tries again, and this succeeds.
> 2. **115 rows.** Both appends survive, because adding B's rows does not invalidate adding A's.
> 3. **100 rows.** The reader chose S7 when it started and keeps reading S7.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a card on a noticeboard)

A noticeboard holds one card: "The current table is described in `v7.json`." Binders on a shelf hold the actual descriptions.

- A **reader** looks at the card once, takes that binder, and works only from it.
- A **writer** prepares a new binder at their desk. Nobody else is looking at it yet.
- To publish, the writer asks the clerk: "Replace the card with my binder, **but only if the card still says `v7.json`**."

The clerk handles one request at a time. Preparing a binder can take an hour, while swapping the card takes an instant.

#### Step 2: The same clerk, written in Postgres

If the catalog is a Postgres table, the clerk is one `UPDATE`:

```sql
UPDATE catalog_tables
SET    metadata_location = 'v8-A.json'       -- my new version
WHERE  table_name        = 'events'
  AND  metadata_location = 'v7.json';        -- the version I built on
-- UPDATE 1  -> the swap happened: committed
-- UPDATE 0  -> someone moved the pointer first: not committed
```

Real file names are longer and unique, so two writers never overwrite each other's metadata files.

#### Step 3: Worked Example, two appends

| Time | Writer A | Writer B | Pointer after step | Why |
| --- | --- | --- | --- | --- |
| t1 | Reads v7 |  | v7 | A records its **base**, the version it builds on |
| t2 |  | Reads v7 | v7 | Reading blocks nobody |
| t3 | Writes data file `fA`, then `v8-A` | Writes data file `fB`, then `v8-B` | v7 | New files are invisible because nothing current points to them |
| t4 | Swaps v7 → `v8-A`: **OK** |  | `v8-A` | The base still matched. A is committed (110 rows) |
| t5 |  | Swaps v7 → `v8-B`: **refused** | `v8-A` | B's base is stale. `v8-B` does not include `fA` |
| t6 |  | Reloads `v8-A` and checks for conflict | `v8-A` | Is appending `fB` still correct? Yes |
| t7 |  | Builds `v9-B` = `v8-A` + `fB` | `v8-A` | B reuses the data file `fB` and rewrites only the metadata that depends on the base |
| t8 |  | Swaps `v8-A` → `v9-B`: **OK** | `v9-B` | 115 rows |

```mermaid
sequenceDiagram
    participant R as Reader
    participant A as Writer A
    participant C as Catalog
    participant B as Writer B
    A->>C: read pointer
    C-->>A: v7
    B->>C: read pointer
    C-->>B: v7
    R->>C: read pointer
    C-->>R: v7
    Note over A,B: Both prepare new files with no table lock
    A->>C: swap v7 to v8-A
    C-->>A: OK
    B->>C: swap v7 to v8-B
    C-->>B: refused, pointer is v8-A
    Note over B: Reload, check, rebuild on v8-A
    B->>C: swap v8-A to v9-B
    C-->>B: OK
    Note over R: Still reading v7 with 100 rows
```

#### Step 4: Name the four ideas

| Name | Meaning | In the trace |
| --- | --- | --- |
| **Atomic catalog pointer swap** | A compare-and-swap on the current pointer | t4, t5, t8 |
| **Optimistic concurrency** | Do the work without locking, then verify at commit time that nobody got in the way | t1–t5 |
| **Conflict check and retry** | After a refusal, test whether the change is still valid on the new version, then rebuild and swap again, or abort | t6–t8 |
| **Snapshot isolation** (reader view) | A reader sees one complete committed snapshot for its whole read | Reader R stays on S7 |

Database courses also use "snapshot isolation" for a full transaction level with rules for writers. Here it describes what readers see.

#### Step 5: Abstract invariant

$$
\text{swap}(M_{base} \to M_{new}) \text{ succeeds only if } \text{current} = M_{base}
$$

> **Read the base → write new files aside → swap if the base is still current → otherwise reload, check, rebuild, and swap again (or abort).**

Iceberg's specification says this atomic swap of metadata files is the basis for serializable isolation. **Serializable** means the committed result matches what some one-at-a-time order of the writers would produce. The conflict check has to be strict enough for that, as the contrasting cases show. [iceberg.apache.org](https://iceberg.apache.org/spec/?h=changing)

---

### First-Principles Mechanism & Misconceptions

#### Why the rebuild is essential

Suppose B handled the refusal by changing only the expected value: "swap `v8-A` → `v8-B`." The swap would succeed. But `v8-B` was built from v7 and does not list `fA`, so A's 10 rows would vanish. This is the **lost update** from ch00.it07.

The compare-and-swap only protects you if the new version was **built from the value you compare against**.

#### Why readers stay safe

Data and metadata files are immutable. B adds files and never edits the ones S7 lists. A reader on S7 therefore needs no lock, provided nothing deletes S7's files (nothing in this unit does).

#### Crash points

| Writer crashes... | Table state | Leftovers |
| --- | --- | --- |
| While writing data or metadata files | Old version, intact | Unreferenced files, invisible to readers |
| Just before the swap | Old version, intact | Same |
| Just after the swap | New version, committed | None from this commit |

The swap plays the role of the commit record in a WAL: it is the single step that decides.

#### Runnable experiment

Save this as `commit.py` and run `python commit.py`. Writer A replaces file `f1`, B appends, and C also tries to replace `f1`.

```python
files = {"v7": {"f0", "f1"}}          # version -> data files it lists
catalog = {"events": "v7"}            # the current pointer

def swap(expected, new):              # the compare-and-swap
    if catalog["events"] != expected:
        return False
    catalog["events"] = new
    return True

def commit(writer, base, add, remove=set()):
    attempt = 1
    while True:
        if not remove <= files[base]:  # are all files to remove still listed?
            return "ABORT"
        new = f"{writer}{attempt}"
        files[new] = (files[base] - remove) | add   # rebuild on this base
        if swap(base, new):
            return "OK"
        base = catalog["events"]       # reload, then try again
        attempt += 1

start = catalog["events"]              # all three writers read v7
print(commit("A", start, add={"f1a"}, remove={"f1"}))
print(commit("B", start, add={"fB"}))
print(commit("C", start, add={"f1c"}, remove={"f1"}))
print(sorted(files[catalog["events"]]))
```

> [!question] Predict the four printed lines before running it.

> [!check]- Answer & Why  
> `OK`, `OK`, `ABORT`, `['f0', 'f1a', 'fB']`.
>
> - A's base is current, so it commits at once.
> - B's first swap fails. Its append is still valid on A's version, so its second attempt succeeds.
> - C's first swap fails. After reloading, `f1` is no longer listed, so C's replacement was computed from outdated input. C aborts.

This model runs one step at a time. A real catalog must make the compare and the write **one atomic operation**, which this Python function would not guarantee across threads. It also loops without limit. Iceberg caps commit retries, with a default of 4. [aws.amazon.com](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/handling-write-concurrency.md)

#### Misconception 1: "A writer locks the whole table in order to commit"

- **Predict:** Writer A spends 40 minutes producing files. Can B commit a small append during that time?
- **Refute:** Yes. A holds no table lock while working. B swaps the pointer, and A finds out only when it tries to commit.
- **Repair:** The work runs in parallel, and only the **pointer swap** is serialized. A catalog may use a very brief internal lock to make that swap atomic, but it does not cover the 40 minutes of work.

The cost of optimism is that a writer may discover **late** that its work is no longer usable.

#### Misconception 2: "If two writes overlap in time, one must fail for good"

- **Predict:** A and B both append. Does B's job have to fail?
- **Refute:** No. B's first swap is refused, then its retry succeeds without recomputing its rows.
- **Repair:** Separate three outcomes:

| Outcome | What it means | What happens next |
| --- | --- | --- |
| Refused swap | The base is stale | Run the conflict check |
| Check passes | The change is still valid | Rebuild metadata and swap again |
| Check fails | The change depends on state that no longer holds | Abort this attempt. The job can reread the new snapshot, recompute, and submit a new commit |

---

### Contrasting Cases

In each case both writers start from the same version and A commits first.

| Case | A does | B does | B's outcome | Reason |
| --- | --- | --- | --- | --- |
| 1 | Appends rows | Appends rows | Retry, then commit | Neither depends on the other |
| 2 | Replaces file `f1` | Appends a new file | Retry, then commit | B never relied on `f1` |
| 3 | Replaces `f1` with a price fix | Replaces `f1` with a currency fix | **Abort** | B's output lacks A's price fix |

In case 3, B can rerun its currency fix on A's new file. Then both fixes survive.

#### Case 4: success that still loses data

Writer B overwrites all of June 23 with recomputed results. While B computes, A appends late rows for June 23.

Whether B is stopped depends on **what check B asked for**. For Spark DataFrame overwrites, the `isolation-level` option defaults to null, which performs no checks. The serializable setting looks for concurrent inserts or deletes in the target partitions, while the snapshot setting looks for concurrent deletes. [iceberg.apache.org](https://iceberg.apache.org/docs/1.5.1/spark-configuration/)

So with `serializable`, B aborts and must recompute. With the other two settings, A's insert is not flagged, and B's overwrite can remove A's rows even though both jobs report success.

**Boundary:** an atomic swap guarantees a complete version. It does not guarantee that your conflict check matches your business intent.

#### Non-example: an unconditional pointer

Each writer simply writes `current.txt` with its own version name. A writes `v8-A`, then B writes `v8-B`. Every reader sees a complete version, yet A's rows are gone. Atomic publish (ch03.it03) prevents half-finished output, but it does **not** by itself prevent lost updates. You also need the condition.

#### Boundary: two tables

A job commits `orders`, then `order_items`. Each swap is atomic, but a reader between them can see new orders without their items. Committing both together needs extra catalog support for multi-table transactions.

---

### Exit Check (Unassisted Production)

Answer on paper before opening each key.

> [!question] 1. Mechanism recall  
> From memory, list the steps of a commit, including what happens after a refusal. Then explain why resending the same new metadata with an updated "expected" value is wrong.

> [!check]- Answer & Why  
> Read the current pointer (the base), write new data and metadata files aside, and swap if the pointer still equals the base. On refusal, reload, run the conflict check, then either rebuild on the new version and swap again, or abort.
>
> Resending the old metadata passes the comparison but omits the other writer's changes, because it was built from the old base. That is a lost update.

> [!question] 2. Discrimination  
> All writers start at S20, and they try to commit in this order:
>
> - W1 appends file `g`.
> - W2 replaces file `f3`.
> - W3 replaces file `f3`.
> - W4 appends file `h`.
>
> For each, say: commits first time, commits after retry, or aborts. What can a reader that started at S20 see?

> [!check]- Answer & Why
>
> - W1 commits first time, because its base is current.
> - W2 commits after retry. W1's append did not touch `f3`.
> - W3 aborts. W2 already removed `f3`, so W3's replacement is based on outdated content.
> - W4 commits after retry. An append does not depend on `f3`.
>
> The reader sees exactly S20, with the original `f3` and without `g` or `h`.

> [!question] 3. Novel transfer  
> A script appends a day's payments. It sends the swap, then the network times out with no response. Someone immediately reruns the whole script. What can go wrong? Does optimistic concurrency prevent it? What should happen first?

> [!check]- Answer & Why  
> The first swap may have succeeded with only the response lost (**timeout ambiguity**). A rerun writes new files and appends them as a new change, so every payment can appear twice.
>
> Optimistic concurrency does not prevent this. Both appends are valid, non-conflicting commits. Retrying the **swap inside one commit** differs from **rerunning the job**.
>
> First find out whether the original commit landed, for example by looking for its files or its payment IDs in the current table. A design that is idempotent, such as replacing exactly that day's data with a suitable conflict check, is another defense.

> [!question] 4. Boundary  
> A teammate says: "We use Iceberg, so debiting the `accounts` table and writing the `ledger` table is one atomic transaction." Give a concrete bad read that disproves this.

> [!check]- Answer & Why  
> The job commits `accounts` and has not yet committed `ledger`. A reader now sees the reduced balance with no ledger entry explaining it. A crash at that point leaves the mismatch in place. The basic commit covers one table. Both together need multi-table catalog support.

> [!question] 5. Spiral link  
> Match each idea to its role in an Iceberg commit: lost update (ch00.it07), compare-and-swap (ch00.it07), WAL commit record (ch00.it06), atomic publish (ch03.it03).

> [!check]- Answer & Why
>
> - **Lost update** is the failure that a stale writer would cause by overwriting the pointer blindly.
> - **Compare-and-swap** is the conditional pointer change that detects the stale base.
> - **The WAL commit record** corresponds to the successful swap, the one point that separates "did not happen" from "happened."
> - **Atomic publish** is preparing files out of sight and making them visible in one step.

---

### Retention Anchors

**Primitives**

- **Base:** the version a writer built on.
- **Pointer swap:** compare-and-swap from the base to the new metadata.
- **Conflict check:** is my change still valid on the current version?
- **Pinned snapshot:** what a reader sees from start to finish.

**Causal edges**

- Immutable files → readers can stay on an old snapshot without locks.
- Conditional swap → a stale writer is detected.
- Rebuild on the new base → earlier commits are preserved.
- Change still valid → retry succeeds. Change invalid → abort and recompute.
- Check weaker than your intent → a "successful" commit can still destroy data.

**Refuted**

- ❌ "Writers lock the table while they work." Only the swap is serialized.
- ❌ "Overlapping writes mean one fails permanently." Compatible changes retry, and aborted jobs can recompute.
- ❌ "Optimistic concurrency stops duplicate appends." It does not know that two valid appends mean the same business event.

**Next:** ch07.it04 looks at how individual rows are changed when data files are immutable.
