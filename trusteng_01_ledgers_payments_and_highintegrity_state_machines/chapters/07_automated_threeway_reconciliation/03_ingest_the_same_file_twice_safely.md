## Ingest the Same File Twice, Safely

### Advance Organizer

**Goal.** By the end, you can write a loader that you can rerun after a crash, a resent file or a corrected file, without storing any money movement twice or losing one.

**Words used here**

- **Ingest:** read a file from outside and record its contents in your database.
- **Rerun:** run that load again, on the same or a similar file.
- **Staging:** holding tables where outside data is kept *before* your system acts on it. Nothing in this unit posts to the ledger.

**What you already have**

- From ch04.it03: an idempotent server claims a key with a unique insert, and rejects the same key when it arrives with different content.
- From ch07.it02: parse amounts exactly into integer minor units, and check the file's control totals before trusting it.

**When this applies.** Use it whenever a batch of records can reach you more than once: settlement files, bank statements, payout reports or lists of granted entitlements.

The examples use a made-up provider, DemoPay, with Python, SQLite (a small database built into Python) and Philippine pesos.

### A Concrete Failure

On 1 December, DemoPay sends `settle_1201.csv`:

```text
txn_id,type,refund_id,amount,currency
T1001,SALE,,500.00,PHP
T1001,FEE,,-12.50,PHP
T1002,SALE,,250.00,PHP
T1002,REFUND,R-1,-50.00,PHP
TOTAL,4,687.50
```

The last row is the control total: 4 lines adding to ₱687.50. A teammate writes this loader:

```text
if filename is in loaded_files: stop
for each line:
    INSERT the line
    COMMIT
INSERT filename into loaded_files
COMMIT
```

> [!question] Entry Prediction  
> The loader crashes after committing line 2, and someone runs it again. What total is now stored? Later, DemoPay sends a corrected file under the same name. What happens?

> [!check]- Answer & Why  
> **The stored total is ₱1,175.00 instead of ₱687.50.** The first run left two committed lines (₱500.00 and −₱12.50) but no filename mark. The rerun saw no mark and inserted all four lines, so two are stored twice.
>
> **The corrected file is skipped entirely.** Its name is already marked, so the loader never looks inside. The correction is lost without any error.
>
> There are two separate defects. The lines and the mark were not committed together, and the loader trusted a name to tell it what a file contains.

#### "But the filename tells me which file it is"

It does not. A filename is a label that anyone can change.

| What arrives | Name | Content | A name check decides | Correct action |
| --- | --- | --- | --- | --- |
| Browser downloads it again | `settle_1201 (1).csv` | identical | "new file", loads twice | nothing |
| Provider fixes a fee | `settle_1201.csv` | changed | "seen it", skips | load the differences |

### Conceptual Why + Worked Example

#### Three tools, three jobs

**1. File fingerprint.** A file is a sequence of **bytes** (the raw numbers stored on disk). A fingerprint is a short value computed from all of them. We use SHA-256, a standard function available in Python's `hashlib`. The same bytes always give the same fingerprint, and for practical purposes different bytes give a different one. The name plays no part.

It answers: *"Have I fully loaded exactly these bytes before?"*

**2. Line-level natural key.** A **natural key** is built from values already in the data that identify one real thing, not from a number your database invents. Here each key must identify one money movement:

`(provider, txn_id, type, refund_id)`

It answers: *"Have I stored this money movement before, even if it came in another file?"*

| Candidate key | What goes wrong |
| --- | --- |
| `txn_id` alone | The sale and its fee share `T1001`, so the fee is dropped: **lost** |
| filename + line number | A resent or re-sorted file gets new keys: **duplicated** |
| key that includes `amount` | A corrected fee looks like a second fee: **duplicated** |
| `provider, txn_id, type, refund_id` | Stable across resends and corrections |

This key rests on an assumption you must confirm in the provider's documentation: a transaction has at most one SALE and one FEE, and each refund has its own `refund_id`.

**3. Immutable raw staging.** **Immutable** means rows are inserted and never updated or deleted. **Raw** means you keep the bytes exactly as they arrived. If your parser has a bug, or the provider later disputes what it sent, you still have the original.

#### How the pieces fit

```mermaid
flowchart TD
    A["File bytes arrive"] --> B["Compute file fingerprint"]
    B --> C["Transaction 1: keep raw bytes"]
    C --> D{"Fingerprint marked loaded?"}
    D -- "yes" --> E["Stop: nothing to do"]
    D -- "no" --> F{"Whole file passes checks?"}
    F -- "no" --> G["Reject: raw bytes kept, no mark"]
    F -- "yes" --> H{"Line key already stored?"}
    H -- "no" --> I["Insert the line"]
    H -- "yes, same content" --> J["Skip"]
    H -- "yes, different content" --> K["Record conflict for escalation"]
    I --> L["Mark loaded, commit Transaction 2"]
    J --> L
    K --> L
```

This is the webhook inbox from ch04.it05 applied to files: **store first, apply once**. The line-key branch is your idempotent server from ch04.it03.

| Idempotent server | File loader |
| --- | --- |
| New key: do the work | New line key: insert |
| Same key, same request: replay the answer | Same key, same content: skip |
| Same key, different request: reject | Same key, different content: conflict |

#### Step 1: the tables

```python
import csv, hashlib, io, sqlite3
from decimal import Decimal

PROVIDER = "demopay"
HEADER = ["txn_id", "type", "refund_id", "amount", "currency"]

SCHEMA = """
CREATE TABLE raw_file(              -- the bytes, exactly as received
  fingerprint TEXT NOT NULL PRIMARY KEY,
  filename    TEXT NOT NULL,        -- a note for humans, never a key
  content     BLOB NOT NULL);       -- BLOB = raw bytes
CREATE TABLE file_loaded(           -- the "processed" mark
  fingerprint TEXT NOT NULL PRIMARY KEY REFERENCES raw_file);
CREATE TABLE statement_line(        -- one row per money movement
  provider TEXT NOT NULL, txn_id TEXT NOT NULL,
  line_type TEXT NOT NULL, refund_id TEXT NOT NULL,
  amount_minor INTEGER NOT NULL, currency TEXT NOT NULL,
  fingerprint TEXT NOT NULL REFERENCES raw_file, line_no INTEGER NOT NULL,
  PRIMARY KEY (provider, txn_id, line_type, refund_id));
CREATE TABLE line_conflict(         -- same key, different content
  fingerprint TEXT NOT NULL REFERENCES raw_file, line_no INTEGER NOT NULL,
  provider TEXT NOT NULL, txn_id TEXT NOT NULL,
  line_type TEXT NOT NULL, refund_id TEXT NOT NULL,
  amount_minor INTEGER NOT NULL, currency TEXT NOT NULL,
  PRIMARY KEY (fingerprint, line_no));
"""

def open_db(path=":memory:"):       # sets up a fresh database
    db = sqlite3.connect(path, isolation_level=None)  # we write BEGIN/COMMIT
    db.execute("PRAGMA foreign_keys = ON")
    db.executescript(SCHEMA)
    for table in ("raw_file", "file_loaded", "statement_line", "line_conflict"):
        for op in ("UPDATE", "DELETE"):               # fixed names, not user input
            db.execute(f"CREATE TRIGGER {table}_no_{op} BEFORE {op} ON {table} "
                       "BEGIN SELECT RAISE(ABORT, 'append-only'); END")
    return db
```

A **trigger** is a rule the database runs automatically. These ones refuse every update and delete. That is why the "loaded" mark is its own table: marking a file is an insert, not an edit to `raw_file`.

#### Step 2: check the whole file before loading any of it

```python
def to_minor(text):                       # PHP has 2 decimal places
    scaled = Decimal(text) * 100          # exact: no float anywhere
    if scaled != int(scaled):
        raise ValueError(f"too many decimal places: {text}")
    return int(scaled)

def parse(content):
    rows = list(csv.reader(io.StringIO(content.decode("utf-8"), newline="")))
    if len(rows) < 2 or rows[0] != HEADER or rows[-1][0] != "TOTAL":
        raise ValueError("header or trailer missing")
    lines = []
    for line_no, (txn, kind, refund, amount, currency) in enumerate(rows[1:-1], start=2):
        if currency != "PHP":
            raise ValueError(f"unexpected currency on line {line_no}")
        key = (PROVIDER, txn, kind, refund)
        lines.append((line_no, key, to_minor(amount), currency))
    _, count, total = rows[-1]
    if int(count) != len(lines) or to_minor(total) != sum(l[2] for l in lines):
        raise ValueError("control totals do not match")
    if len({l[1] for l in lines}) != len(lines):
        raise ValueError("same key twice in one file")
    return lines
```

The last check matters. If two lines in **one** file share a key, either your key is missing a field or the file is wrong. Skipping the second line as "already seen" could silently lose money, so the file is rejected.

#### Step 3: load it

```python
def ingest(db, filename, content, crash_after=None):
    fp = hashlib.sha256(content).hexdigest()

    # Transaction 1: keep the evidence. It commits on its own.
    db.execute("INSERT INTO raw_file VALUES (?,?,?) ON CONFLICT DO NOTHING",
               (fp, filename, content))

    # Transaction 2: all the lines AND the mark, or none of them.
    db.execute("BEGIN IMMEDIATE")   # take SQLite's write lock now
    try:
        if db.execute("SELECT 1 FROM file_loaded WHERE fingerprint=?", (fp,)).fetchone():
            db.execute("COMMIT")
            return "already loaded"
        new = seen = conflict = 0
        for done, (line_no, key, amount, currency) in enumerate(parse(content), 1):
            cur = db.execute(
                "INSERT INTO statement_line VALUES (?,?,?,?,?,?,?,?) ON CONFLICT DO NOTHING",
                (*key, amount, currency, fp, line_no))
            if cur.rowcount == 1:            # the database decided: new
                new += 1
            else:                            # key exists: compare content
                stored = db.execute(
                    "SELECT amount_minor, currency FROM statement_line "
                    "WHERE provider=? AND txn_id=? AND line_type=? AND refund_id=?",
                    key).fetchone()
                if stored == (amount, currency):
                    seen += 1
                else:
                    db.execute("INSERT INTO line_conflict VALUES (?,?,?,?,?,?,?,?) "
                               "ON CONFLICT DO NOTHING",
                               (fp, line_no, *key, amount, currency))
                    conflict += 1
            if done == crash_after:          # test hook
                raise RuntimeError("injected crash")
        db.execute("INSERT INTO file_loaded VALUES (?)", (fp,))
        db.execute("COMMIT")
    except BaseException:
        db.execute("ROLLBACK")
        raise
    return f"new={new} seen={seen} conflict={conflict}"
```

`ON CONFLICT DO NOTHING` means "insert, unless a row with this unique key exists". There is no separate "look, then insert" step, so there is no check-then-act gap for new lines.

#### Step 4: prove it with five runs

The corrected file changes the fee from −₱12.50 to −₱15.00, adds a ₱100.00 sale `T1003`, and has the control total `TOTAL,5,785.00`.

| Run | What arrives | Result | Lines stored | Stored total | Conflicts |
| --- | --- | --- | --- | --- | --- |
| 1 | Original, crash after 2 lines | rolled back | 0 | ₱0.00 | 0 |
| 2 | Original again | new=4 | 4 | ₱687.50 | 0 |
| 3 | Same bytes, renamed | already loaded | 4 | ₱687.50 | 0 |
| 4 | Corrected, **same name** | new=1 seen=3 conflict=1 | 5 | ₱787.50 | 1 |
| 5 | Corrected again | already loaded | 5 | ₱787.50 | 1 |

After run 4, the stored total is ₱787.50 while DemoPay now says ₱785.00. The −₱2.50 difference is not lost: it sits in `line_conflict`. The loader does not choose which fee is right. It sends the conflict to your escalation queue, where a documented rule or a person decides.

#### "Just delete and reload"

A common rerun strategy is to delete the file's lines and insert them again. It is not safe.

| Situation | What delete-and-reload does |
| --- | --- |
| Delete commits, then a crash | Lines are **gone** until someone notices |
| Resent under a new name, delete matches by name | Deletes nothing, then **duplicates** |
| Replacement file is cut off or missing lines | Good lines vanish |
| Another row refers to a line | The delete fails, or the reference points to nothing |
| Later question: "what did they send first?" | The answer has been destroyed |

Putting both steps in one transaction fixes only the first row. It is still a destructive update.

### Faded Example

A supplier sells you software licence seats and sends a file of seat grants and removals.

> [!question] Fill blanks A to D  
> Columns: `export_time,row_no,order_id,action,revocation_no,seats`
>
> Supplier documentation: `order_id` identifies a purchase. A purchase has one GRANT row and may have several REVOKE rows, each with its own `revocation_no` (empty for GRANT). `export_time` changes on every download. `row_no` restarts at 1 in every file.
>
> 
>
```python
def load(db, supplier, content):
    fp = ____(A)____
    with transaction(db):       # commits at the end, rolls back on error
        save_raw_if_new(db, fp, content)
    with transaction(db):
        if is_marked(db, fp):
            return
        for row in parse(content):      # parse() checks the whole file first
            key = ____(B)____
            added = insert_if_new(db, key, row.seats, fp, row.row_no)
            if not added and ____(C)____:
                record_conflict(db, key, row.seats, fp, row.row_no)
        ____(D)____
```
>
> Also answer: if you download the same data twice, which protection stops duplicates?

> [!check]- Answer & Why  
> **A:** `hashlib.sha256(content).hexdigest()`. It is computed from the bytes, not the name.
>
> **B:** `(supplier, row.order_id, row.action, row.revocation_no)`. `export_time` and `row_no` describe this *copy* of the file, not the grant. `seats` is content, so a corrected count must land on the same key.
>
> **C:** `stored_seats(db, key) != row.seats`. The same key with the same seats is a harmless repeat.
>
> **D:** `mark_loaded(db, fp)`, inside the second transaction. Marked earlier and committed separately, a crash could leave a file "done" with rows missing.
>
> **Two downloads:** only the **line key**. `export_time` differs, so the bytes and fingerprint differ. The fingerprint is a shortcut for identical bytes. The line key is what protects the entitlements.

### Boundary Conditions & Failure Modes

#### When the key is weak

- **No unique ID per movement.** Two real ₱50.00 refunds on one transaction can look identical. Ask the provider for an ID. A fallback is to number identical lines (1st, 2nd), but that breaks when they are split across files or one is corrected. Send uncertain cases to the escalation queue.
- **Reused IDs.** If the provider restarts numbering each day, add a field that belongs to the transaction and survives resends, such as its business date. The download date does not qualify.
- **`NULL` in the key.** `NULL` means "no value", and by default unique constraints treat two NULLs as different. A nullable `refund_id` would let duplicate fees in. Use `NOT NULL` with an empty string.

#### When a correction is unusual

- **A corrected file omits a line.** Key-based inserting cannot notice an absence, and the stored line stays. Do not infer a cancellation unless the provider's format says omission means that.
- **Versioned corrections.** If the provider numbers its versions, you can append each version as a new row, keyed by line key plus version, and read the highest. Without version numbers, do not assume the latest arrival is the latest truth, because an old file can arrive late.
- **A line was already posted to the ledger.** Fix it with a reversing entry and a new entry, never an edit. Use the line key in the original posting's unique business reference so reruns cannot post it twice.

#### When the system grows

- **Very large files.** You may commit in chunks, because line and conflict keys make repeated chunks harmless. Check the whole file first, insert the mark only after the last chunk, and do not let readers treat an unmarked file as complete.
- **Two workers in PostgreSQL.** The unique constraints still prevent duplicate lines. At READ COMMITTED, one worker can fail when inserting the mark, and its transaction rolls back. Overlapping files can also deadlock, so retry the whole transaction.
- **Append-only enforcement.** In PostgreSQL, also withhold UPDATE and DELETE privileges from the loader's account.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace the loader  
> Start with an empty database. Use `ingest` from the worked example.
>
> - File **M** has `S-1` SALE ₱100.00, `S-2` SALE ₱200.00, and a correct trailer.
> - File **C** corrects M: `S-1` ₱100.00, `S-2` ₱180.00, `S-3` ₱50.00, trailer total ₱330.00.
>
> Runs, in order:
>
> 1. `M.csv`, cut off during download: only the header and `S-1`
> 2. `M.csv` complete, crash after the first line
> 3. `M.csv` complete
> 4. C, saved as `M.csv`
> 5. M's exact bytes, saved as `M_copy.csv`
>
> Give the final stored lines and total, the number of conflicts, and the row counts of `raw_file` and `file_loaded`.

> [!check]- Answer & Why
>
| Run | Outcome | Why |
| --- | --- | --- |
| 1 | Rejected | No trailer. Raw bytes kept, nothing loaded, no mark |
| 2 | Rolled back | Lines and mark share one transaction; raw bytes were already committed |
| 3 | new=2 | Never marked, so it loads |
| 4 | new=1 seen=1 conflict=1 | `S-3` is new, `S-1` repeats, `S-2` differs |
| 5 | already loaded | Same bytes, so the name is irrelevant |
>
> **Final:** `S-1` ₱100.00, `S-2` ₱200.00, `S-3` ₱50.00, total **₱350.00**. **1 conflict** (`S-2` at ₱180.00). `raw_file` has **3** rows (cut-off file, M, C). `file_loaded` has **2** (M, C).
>
> Check: ₱350.00 + (₱180.00 − ₱200.00) = ₱330.00, the corrected total.

> [!question] Problem 2: transfer to bus fare validators  
> A bus fare reader saves taps and uploads them in batches. After a weak signal it may upload again, with some old taps plus new ones. Each tap has `device_id`, `tap_no`, `card_id`, `fare` and `tapped_at`. `tap_no` restarts at 1 after a device reset. The device also reports a `reset_count` that goes up at each reset and never goes back.
>
> Design the staging protection: what you fingerprint, what the line key is, and what happens when a key arrives with a different fare. Why not use `(card_id, fare)`?

> [!check]- Answer & Why  
> **Fingerprint** the raw bytes of each upload, store them append-only, and mark the upload as processed in the same transaction as its taps.
>
> **Line key:** `(device_id, reset_count, tap_no)`. It identifies one tap event across overlapping uploads. Without `reset_count`, a real tap after a reset collides with an old one and is **lost** or wrongly reported as a conflict.
>
> **Different fare under the same key:** keep the accepted row, record a conflict and escalate. Both versions remain visible.
>
> **Why not `(card_id, fare)`:** a passenger who rides twice at the same fare has two real taps. That key drops the second one. Matching values do not mean the same event.
>
> The fingerprint alone would fail here, because an overlapping batch has different bytes.

### Retention Anchors

**Decision triggers**

- "Can this arrive again?" If yes, you need a line key.
- "Are these the exact same bytes?" Use the file fingerprint.
- "Same key, different content?" Record it and escalate. Do not overwrite or ignore.
- "Am I marking a file done?" Do it in the same transaction as the work, or after all of it.

**Invariants** (statements that must always be true)

- Each real money movement has at most one accepted row.
- A file marked loaded has every line stored, already present, or recorded as a conflict.
- Received bytes are never changed or deleted.

**Common error traps**

- Treating the filename as the file's identity.
- Relying on the fingerprint alone, so a corrected file duplicates its unchanged lines.
- Putting the amount, line number or download time in the key.
- Deleting and reloading to "start clean".
- Committing the mark separately from the lines it vouches for.
