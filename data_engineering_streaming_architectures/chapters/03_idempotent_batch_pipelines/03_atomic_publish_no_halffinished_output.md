## Atomic Publish: No Half-Finished Output

### Advance Organizer

You already know how to make a rerun safe: replace a whole slice, or upsert by key (ch03.it02). You also know **atomicity** (ch00.it06): a change happens completely or not at all.

This unit asks a different question:

> While the job is still running, what does someone reading the output see?

A job can finish with perfect output and still have shown wrong data to readers along the way. You need three new ideas:

| Term | Plain meaning |
| --- | --- |
| **Reader visibility** | Which data a reader can see at a given instant |
| **Staging area** | A place where output is built and where readers agree never to look |
| **Atomic swap** | One all-or-nothing step that changes which version readers see |

> [!question] Entry Prediction  
> A folder holds yesterday's sales in three files. Their totals are $100, $200 and $300, so **$600** in all.
>
> The amounts were wrong, so a job rewrites the files one by one, in place. The correct totals are $110, $220 and $330, so **$660** in all.
>
> A dashboard adds up the folder at the moment when file 1 is finished and file 2 contains only its first row ($90). What total does it show? Is it at least somewhere between $600 and $660?

> [!check]- Answer & Why  
> It shows $110 + 90 + 300 =$ **$500**, which is below both the old and the new total.
>
> Opening a file in write mode empties it first. File 2 has lost its old $200 and has regained only $90 so far. A half-finished rewrite is not a blend of two correct answers. It can be a number that was never true.

---

### Intuition to Formalism

#### Step 1: Concrete trace of direct writing

| Moment | File 1 | File 2 | File 3 | Reader sees |
| --- | --- | --- | --- | --- |
| Before the job | 100 | 200 | 300 | **600** (old, correct at the time) |
| File 1 just opened | 0 | 200 | 300 | **500** ✗ |
| File 1 done | 110 | 200 | 300 | **610** ✗ |
| File 2 half written | 110 | 90 | 300 | **500** ✗ |
| File 2 done | 110 | 220 | 300 | **630** ✗ |
| File 3 done | 110 | 220 | 330 | **660** (new, correct) |

If the job crashes at "File 2 half written", readers see $500 until someone repairs it.

#### Step 2: Representation of a staged publish

Instead, give every run its own folder. A tiny text file named `CURRENT` holds the name of the folder readers should use. Call it the **pointer**.

```mermaid
flowchart LR
    R["Reader"] -->|"1. reads the pointer once"| P["CURRENT"]
    R -->|"2. reads files in the named folder"| A["versions/run-A<br/>complete, total 600"]
    P -->|"names run-A before the swap"| A
    J["Job"] -->|"writes files"| B["versions/run-B<br/>staging: nothing points here yet"]
    P -.->|"names run-B after the swap"| B
```

The same job now looks like this to a reader:

| Moment | `CURRENT` says | State of `run-B` | Reader sees |
| --- | --- | --- | --- |
| Before the job | run-A | does not exist | **600** |
| Writing file 1 | run-A | partial | **600** |
| Writing file 2 | run-A | partial | **600** |
| All files written and checked | run-A | complete | **600** |
| **Swap** | run-B | complete | **660** |

`run-B` was a staging area until the pointer named it. No data moved at the swap. Only the answer to "which folder is live?" changed.

#### Step 3: The abstract rule

$$
\text{visible}(t) \in \{V_{\text{old}},\; V_{\text{new}}\} \quad \text{for every instant } t
$$

In words: at every instant, what readers can see is one **complete** version, either the old one or the new one. It is never partial and never a mix.

The recipe is **stage → validate → swap**. To *validate* means to check the staged output before anyone can see it.

---

### First-Principles Mechanism & Misconceptions

#### Why is the swap atomic?

On a local **filesystem** (the part of the operating system that organizes files on a disk), a folder works like a lookup table from names to stored files.

Python's `os.replace(tmp, "CURRENT")` renames the file `tmp` to `CURRENT`, replacing what was there. It changes one entry in that table and copies no data. The operating system guarantees that anyone looking up `CURRENT` finds either the old file or the new one.

Writing new text directly into `CURRENT` would not give you this. A reader could catch it empty or half written.

#### Worked Example: stage, validate, swap

Read this Linux code from the bottom function, `publish`, using the letters A to F.

```python
import os
from pathlib import Path

def write_durably(path, text):
    with open(path, "w") as f:
        f.write(text)
        f.flush()              # Python's buffer -> operating system
        os.fsync(f.fileno())   # operating system -> disk

def sync_folder(path):         # make a folder's list of names durable
    fd = os.open(path, os.O_RDONLY)
    os.fsync(fd)
    os.close(fd)

def check(folder, files):
    for name, text in files.items():
        written = (folder / name).read_text()
        if written != text:
            raise ValueError("bad file: " + name)
        for line in written.splitlines():
            int(line.split(",")[1])          # every amount must be a number

def publish(root, run_id, files):
    root = Path(root)
    new = root / "versions" / run_id
    new.mkdir(parents=True)                  # A: fresh staging folder
    for name, text in files.items():         # B: build the output
        write_durably(new / name, text)
    sync_folder(new)
    sync_folder(new.parent)
    check(new, files)                        # C: validate
    tmp = root / f"CURRENT.{run_id}.tmp"
    write_durably(tmp, run_id)               # D: prepare the new pointer
    os.replace(tmp, root / "CURRENT")        # E: atomic swap
    sync_folder(root)                        # F: make the swap durable
```

The reader has a rule too. It looks up the pointer **once**, then reads everything from that one folder.

```python
def read_total(root):
    root = Path(root)
    run_id = (root / "CURRENT").read_text()      # look up ONCE
    total = 0
    for path in (root / "versions" / run_id).glob("*.csv"):  # all .csv files
        for line in path.read_text().splitlines():
            total += int(line.split(",")[1])
    return total
```

Run it with the numbers from the trace:

```python
old = {"part-1.csv": "o1,100\n", "part-2.csv": "o2,80\no3,120\n", "part-3.csv": "o4,300\n"}
new = {"part-1.csv": "o1,110\n", "part-2.csv": "o2,90\no3,130\n", "part-3.csv": "o4,330\n"}

publish("sales/2026-12-23", "run-A", old)
print(read_total("sales/2026-12-23"))    # 600
publish("sales/2026-12-23", "run-B", new)
print(read_total("sales/2026-12-23"))    # 660
```

Why each step is where it is:

| Step | Reason | If the job crashes just after it |
| --- | --- | --- |
| A | A new folder cannot disturb the live one | Readers see old data. An empty folder is left over. |
| B | Slow, failure-prone work happens out of sight | Readers see old data. |
| C | Bad output must be stopped *before* it is visible | Readers see old data. |
| D | The new pointer is fully written before it takes the real name | Readers see old data. A `.tmp` file is left over. |
| E | The single moment of change | Readers see new data. A power cut may still revert to old. |
| F | Forces the rename onto disk | Readers see new data, and it survives a power cut. |

A rerun uses a **new** `run_id`, builds again and swaps again. The visible result is the same replaced slice, so the publish is idempotent in what readers see. Leftover folders are invisible and can be cleaned up later.

#### Faded Example

> [!question] Fill the blanks  
> `stock/CURRENT` says `run-7`, whose total is 40 units. A new run will total 55.
>
| Step | Action | Reader sees |
| --- | --- | --- |
| 1 | Write `a.csv` into `______` | ___ |
| 2 | Write `b.csv` into the same folder | ___ |
| 3 | ______ the staged files | ___ |
| 4 | Write the text `______` into `CURRENT.run-8.tmp` | ___ |
| 5 | `______(CURRENT.run-8.tmp, CURRENT)` | ___ |

> [!check]- Answer & Why
>
> 1. `stock/versions/run-8/`, and the reader sees 40.
> 2. The reader sees 40.
> 3. **Validate**, and the reader sees 40.
> 4. `run-8`, and the reader sees 40, because the temporary file is not named `CURRENT`.
> 5. `os.replace`, and the reader sees 55.
>
> Only step 5 changes visibility. If you can point to exactly one such step, you have a single publish moment.

#### Misconception 1: "Writing straight into the output folder is fine if the job eventually succeeds"

> [!question] Predict  
> A direct-write job starts at 02:00 and succeeds at 02:01. At 02:00:30, a finance job reads the folder and saves the total into its own report. Is anything wrong at 02:02?

> [!check]- Answer & Why  
> **Refute:** Yes. The source folder now says $660, but the finance report may permanently say $500. Success at the end does not undo what readers did in the middle. The finance report is derived state built from a version that never should have existed.
>
> **Repair:** Build in staging and swap once. Also remember that the job might *not* succeed, which leaves the broken state visible for hours.

#### Misconception 2: "Renaming a folder is atomic on any storage system"

An **object store** (such as Amazon S3) is a network service that saves whole files, called *objects*, under text names. In its basic form there are no real folders. `reports/latest/part-1.csv` is one long name, and the "folder" is only a shared beginning.

> [!question] Predict  
> A tool offers to "rename" `reports/staging/` to `reports/latest/`, which holds 1,000 objects, on a basic object store. What might a reader see midway?

> [!check]- Answer & Why  
> **Refute:** A mix, or a partial set. The "rename" is a loop that copies and deletes objects one at a time. A crash at object 400 leaves 400 moved and 600 not moved.
>
> **Repair:** Never move the files. Write them under new unique names, then upload **one** small object, a *manifest*, that lists the live files. Replacing a single object is all-or-nothing, so it plays the role of `CURRENT`.

Support varies between products, so check the exact guarantee:

- In Google Cloud Storage, a bucket without hierarchical namespace only simulates folders, so renaming one means copying and deleting every object. With that real-folder option enabled, a folder rename is a single atomic action. [cloud.google.com](https://docs.cloud.google.com/storage/docs/rename-hns-folders?authuser=2)
- Azure Data Lake Storage Gen2 likewise documents atomic rename and move operations for accounts with hierarchical namespace enabled. [learn.microsoft.com](https://learn.microsoft.com/pl-pl/previous-versions/python/api/overview/azure/storage-file-datalake-readme?view=azure-python-archive-previous)
- Amazon S3 has a `RenameObject` operation that atomically renames one existing object, only in the S3 Express One Zone storage class. It is not a folder rename. [aws.amazon.com](https://docs.aws.amazon.com/en_en/AmazonS3/latest/userguide/directory-buckets-objects-rename.html)

#### Boundary conditions: where the model breaks

| Condition | What goes wrong | Rule |
| --- | --- | --- |
| Staging is on a different filesystem, such as another disk | `os.replace` raises an error. The terminal command `mv` instead copies and deletes, which is not atomic. | Keep the temporary pointer beside `CURRENT`. |
| A reader ignores the pointer and scans all of `versions/` | It sees old, new and partial files | Every reader must go through the pointer. |
| A reader looks up the pointer again before each file | It can read file 1 from run-A and file 2 from run-B | Look it up once per complete read. |
| Old version deleted right after the swap | A reader still using it finds files missing | Retain old versions longer than the longest read. |
| Swap without `fsync` | A power cut can lose files or undo the swap | Atomic is not the same as durable. |
| Two jobs publish at once | The later swap silently overwrites the earlier one (lost update) | Allow one publisher, or use compare-and-swap. |
| Staged data is wrong but passes the check | Wrong data is published atomically | Atomic is not the same as correct. |

For shared network filesystems, do not assume local-disk behavior. Check what that system promises.

---

### Contrasting Cases

All of these update a day of sales. Look for the **single moment** when readers switch.

| Design | Moment readers switch | Atomic publish? |
| --- | --- | --- |
| Postgres: `BEGIN; DELETE; INSERT; COMMIT` | `COMMIT` | ✓ Uncommitted rows are hidden from other sessions |
| Local files: new folder, then `os.replace` on `CURRENT` | The replace | ✓ |
| Object store: new objects, then replace one manifest | The manifest upload | ✓ if readers use the manifest |
| Apache Iceberg (a *table format*, which records which files make up a table) | The catalog, a small registry of tables, switches its pointer to new table metadata | ✓ |
| Postgres: `DELETE; COMMIT; INSERT; COMMIT` | Two moments | ✗ Readers can see an empty day |
| Rename live folder away, then rename staging into its place | Two moments | ✗ Between them the folder is missing |

The last row is tempting because each rename is atomic on its own. **Two atomic steps do not make one atomic step.** You also cannot skip the first rename, because the operating system refuses to rename a folder onto a non-empty folder.

One nuance for Postgres: with its default settings, each query sees what was committed when that query began. Two separate queries can therefore straddle a `COMMIT`. This is the same issue as looking up the pointer twice.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why can a reader never see a half-built version under the pointer design? State what the writer must do and what the reader must do.

> [!check]- Answer & Why  
> **Writer:** finish and validate everything in a folder nothing points to, never edit a published folder, and switch with one atomic replace.
>
> **Reader:** find data only through the pointer, and look it up once per read.
>
> The atomic replace protects only the pointer. The completeness of the data comes from the ordering, which is that the folder is finished *before* it is named.

> [!question] 2. Discrimination  
> Which of these is an atomic publish?
>
> - (a) Write to `report.tmp` in the same folder, then `os.replace` it onto `report.csv`.
> - (b) Delete `report.csv`, then write a new one.
> - (c) Write to a RAM-based temporary disk, then `mv` the file to the data disk.
> - (d) Append the corrected rows to the end of `report.csv`.

> [!check]- Answer & Why  
> Only **(a)**.
>
> - (b) exposes a missing file and then a partial one.
> - (c) crosses filesystems, so `mv` copies the bytes gradually under the final name.
> - (d) exposes partial appends, and it keeps the wrong rows. A retry also adds duplicates.

> [!question] 3. Novel transfer  
> A nightly job produces `model.bin` and `labels.json`, which must match each other. A web server reloads them while running. The job currently overwrites both files in place. Redesign it.

> [!check]- Answer & Why
>
> 1. Write both files into a new `versions/<run_id>/` folder.
> 2. Validate them together, for example by loading both and scoring a sample input.
> 3. Replace the pointer atomically.
> 4. Make the server read the pointer once per reload and load **both** files from that folder.
> 5. Keep the previous folder while any reload may still use it. It also gives you a quick way back.
>
> Replacing each file atomically on its own would be **wrong**. Between the two replaces, the server could pair a new model with old labels. The unit of publishing is everything that must agree.

> [!question] 4. Spiral link (ch00.it05 and ch00.it06)  
> (a) How does the swap resemble a commit record in a write-ahead log?  
> (b) `os.replace` has returned, but the folder was not yet synced, and the power fails. What may you find after restart?

> [!check]- Answer & Why  
> (a) In both, preparatory work can exist on disk without counting. One small final step decides that it counts. Before that step, recovery or readers treat the change as not having happened.
>
> (b) `CURRENT` may name either the old or the new run. A successful return means running programs see the change, not that it is on durable storage. Because the code synced the new files first, either choice leads to a complete version. A job that must *know* the publish survived should report success only after syncing the folder.

---

### Retention Anchors

**Primitives**

- **Reader visibility:** what can be seen *now*, not what will be there when the job ends.
- **Staging area:** where unfinished output lives, out of every reader's path.
- **Atomic swap:** one all-or-nothing step from old version to new.

**Causal edges**

- Write in place → readers see intermediate states → wrong results can spread downstream.
- Stage, validate, swap → one switching moment → readers get old or new.
- Fresh run folder plus pointer swap → a rerun replaces the visible slice without adding duplicates.
- Reader looks up the pointer twice → versions can mix.
- `fsync` before and after the swap → the publish survives power loss.

**Refuted misconceptions**

- ✗ "Eventual success makes direct writing safe." Readers act on what they see midway.
- ✗ "Folder rename is atomic everywhere." It depends on the storage system, and basic object stores copy and delete object by object.

**One question to ask of any pipeline:** *At which single step do readers switch versions?* If you cannot name one, the publish is not atomic.
