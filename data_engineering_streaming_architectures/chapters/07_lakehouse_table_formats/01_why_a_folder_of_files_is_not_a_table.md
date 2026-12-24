## Why a Folder of Files Is Not a Table

### Advance Organizer

In ch04.it02 you split a table into folders by a column's value, so that readers skip irrelevant data, and you saw that splitting too finely creates many tiny files. This chapter is about **lakehouse table formats**. A *lakehouse* builds database-like tables out of ordinary files in cheap shared storage, and a *table format* is the set of rules that says which files make up a table.

This unit answers one question: **what breaks if the rule is simply "every file in the folder"?**

One refresher from ch03.it03: atomic publish means preparing output where readers do not look, then exposing all of it in one indivisible step.

#### Words you need

The concrete storage used here is an Amazon S3 general purpose bucket.

| Term | Plain meaning |
| --- | --- |
| Object store | A network service that keeps named blobs of bytes |
| Object | One blob, here one data file |
| Key | The object's full name, such as `orders/day=01/part-a.parquet` (not a primary key) |
| Prefix | The beginning of a key, such as `orders/day=01/` |
| `PUT` / `GET` | Write one whole object / read an object |
| `LIST` | Ask which keys start with a given prefix |
| `DELETE` | Remove one object |
| Parquet | A columnar data file format |

> [!question] Entry Prediction  
> A folder holds two files. Their amounts total **600**. A correction job replaces them with two new files that total **630**. It uploads both new files, then deletes both old ones.
>
> Every `PUT` and `DELETE` is atomic, and every `LIST` reflects all completed writes. A report runs during the job. Which results are possible?
>
> A. Only 600 or 630  
> B. 600, 630, or an error  
> C. Other numbers too
>
> Commit to one, and write down why.

> [!check]- Answer & Why  
> **C.** The report can return 920, 1230, or 930, and in some timings it fails with an error. Each request is atomic, but the correction is **four requests**. The report may run between any two of them.

### Intuition to Formalism

#### Concrete: what is really in the "folder"

```text
orders/day=01/part-a.parquet    order 1 = 100, order 2 = 200
orders/day=01/part-b.parquet    order 3 = 300
```

These are two objects with long names. In this kind of bucket, `day=01/` is not a container that holds them. It is just text that both keys start with. What looks like a folder is the answer to a search: "which keys begin like this?"

**Immutable object.** An object is written as a whole. You cannot reach inside it and change order 2 from 200 to 210. You upload a complete replacement, either under a new key or over the old one. "Immutable" means *no editing in place*. The key can still be overwritten or deleted.

**Directory listing as table state.** In a plain Parquet folder, the table's contents are *whatever rows are in the files that `LIST` returns when you ask*. Nothing else records which files belong.

#### Worked example: trace the correction

The job writes `part-c` (order 1 = 110, order 2 = 210) and `part-d` (order 3 = 310).

| Step | Keys listed afterwards | Reader's total | Why |
| --- | --- | --- | --- |
| Start | a, b | 300 + 300 = **600** ✅ | Old version |
| W1: `PUT` c | a, b, c | 600 + 320 = **920** ❌ | Orders 1 and 2 appear twice |
| W2: `PUT` d | a, b, c, d | 920 + 310 = **1230** ❌ | All three orders appear twice |
| W3: `DELETE` a | b, c, d | 1230 − 300 = **930** ❌ | Order 3 still appears twice |
| W4: `DELETE` b | c, d | 320 + 310 = **630** ✅ | New version |

Each row assumes the reader does its `LIST` and all its `GET`s before the writer's next step. No file is corrupt. The **combination** of files is wrong.

#### Representational: one bad interleaving

```mermaid
sequenceDiagram
    participant W as Correction job
    participant S as Object store
    participant R as Report
    Note over S: a, b (total 600)
    W->>S: PUT part-c
    S-->>W: success
    R->>S: LIST day=01/
    S-->>R: a, b, c
    R->>S: GET a, b, c
    S-->>R: 300 + 300 + 320
    Note over R: reports 920 with no error
    W->>S: PUT part-d
    W->>S: DELETE part-a
    W->>S: DELETE part-b
    Note over S: c, d (total 630)
```

#### Runnable: watch the states appear

A Python dictionary stands in for the store. Each assignment or `del` plays the role of one atomic request.

```python
store = {
    "day=01/part-a": {1: 100, 2: 200},
    "day=01/part-b": {3: 300},
}
writer = [
    ("put", "day=01/part-c", {1: 110, 2: 210}),
    ("put", "day=01/part-d", {3: 310}),
    ("delete", "day=01/part-a", None),
    ("delete", "day=01/part-b", None),
]

def read_total():
    keys = [k for k in store if k.startswith("day=01/")]   # LIST
    return sum(sum(store[k].values()) for k in keys)       # GET each

print("start", read_total())
for number, (action, key, rows) in enumerate(writer, start=1):
    if action == "put":
        store[key] = rows
    else:
        del store[key]
    print("after W" + str(number), read_total())
```

Expected output:

```text
start 600
after W1 920
after W2 1230
after W3 930
after W4 630
```

#### Abstract: the invariant

A safe reader must see **exactly the old files or exactly the new files**:

$$
\text{files read} = \text{Old} \quad \text{or} \quad \text{files read} = \text{New}
$$

Suppose Old and New differ in $k$ keys, and each request changes one of them. After $j$ requests, where $0 < j < k$:

- the folder differs from Old in $j$ keys, so it is not Old
- it differs from New in $k - j$ keys, so it is not New

So there are $k - 1$ in-between states. Above, $k = 4$, giving three: 920, 1230, 930.

**Multi-file atomicity gap:** when a change spans two or more objects, and each object commits separately, readers can observe part of the change.

### First-Principles Mechanism & Misconceptions

#### Why the gap exists

The store's promise stops at the single key. AWS documents that updates to one key are atomic, so a concurrent reader gets old or new data, never a partial object. It also states that updates are key-based, with no way to make atomic updates across keys. [aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

A table change is a statement about a **group** of keys. The store has no request that says "apply these four changes together."

S3 also has strong consistency for listings, so a listing made after a write reflects it. That does not help here. It guarantees that you see completed writes, **including the completed first half of your job**. [aws.amazon.com](https://aws.amazon.com/ko/s3/consistency/)

#### The reader takes several steps too

| Time | Actor | Action |
| --- | --- | --- |
| 1 | Report | `LIST` returns a, b |
| 2 | Job | W1, W2, W3 (`part-a` is now deleted) |
| 3 | Report | `GET part-a` fails: no such key |

A listing is only a list of names. It does not reserve those files. Large tables make this worse: one S3 `LIST` request returns at most 1,000 keys, so a long listing takes several requests, and writes can land between them.

#### A crash freezes the gap open

If the job dies after W2, the total stays at **1230** until someone repairs the folder. The write-ahead log and rollback you studied gave a database a way to recover an unfinished transaction. A plain folder keeps no record that these four requests belonged together.

#### Misconception 1: "An object store behaves like my local filesystem"

> [!question] Predict  
> You write the new files under `staging/day=01/`, then "rename the folder" to `orders/day=01/`. Is that one atomic step in our bucket?

> [!check]- Answer & Why  
> **Refute:** No. A general purpose bucket has no folder rename. A tool that offers one must copy each object to its new key and delete the original, one request at a time. That creates more in-between states, not fewer.
>
> **Repair:** Treat a "folder" as the result of a prefix search, not as a thing you can move. Before relying on any filesystem habit, check which single requests your storage actually makes atomic.

#### Misconception 2: "Each file write is atomic, so the table update is atomic"

> [!question] Faded Example  
> Now the job overwrites the **same keys**, so the listing never changes. Fill in the blanks.
>
| Step | Rows in `part-a` sum to | Rows in `part-b` sum to | Total |
| --- | --- | --- | --- |
| Start | 300 | 300 | 600 |
| W1: `PUT part-a` (new) | ___ | ___ | ___ |
| W2: `PUT part-b` (new) | ___ | ___ | ___ |
>
> Then: a report gets `part-a` **before W1** and `part-b` **after W2**. What does it total?

> [!check]- Answer & Why
>
| Step | `part-a` | `part-b` | Total |
| --- | --- | --- | --- |
| After W1 | 320 | 300 | **620** |
| After W2 | 320 | 310 | **630** |
>
> The straddling report gets 300 + 310 = **610**.
>
> The total 610 never existed in the store at any instant. The reader built it by fetching two files at two different times. The two listed names looked identical throughout.
>
> **Repair:** Atomicity has a *scope*. Always ask "atomic over what?" Here the answer is one object per request.

#### Boundary: conditional writes

In ch00.it07, compare-and-swap meant "write only if the value is still what I read." S3 supports this for one object. It can check that a key does not exist before creating it, or check that an object is unchanged before overwriting it, using a version fingerprint called an ETag. [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes)[aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-s3-functionality-conditional-writes)

This stops one writer from silently overwriting another's change to **that key**. It does not group keys:

1. Your conditional `PUT part-a` succeeds. Readers can see it immediately.
2. Another writer changes `part-b`.
3. Your conditional `PUT part-b` is rejected.
4. `part-a` stays changed. Nothing rolls it back.

#### When the model applies, and when it does not

| Situation | Half-updated table possible? |
| --- | --- |
| Plain folder, readers discover files by `LIST`, change spans 2+ objects | **Yes** |
| The whole change is one `PUT` of one new file | No, readers see all of it or none |
| All readers are truly stopped, and the job finishes before they resume | Not observed. A failed job still leaves the gap |
| Storage with atomic directory rename, publishing a **brand-new** directory | Not for that one publish. Replacing an existing, non-empty directory needs separate care |

Some storage products do offer atomic directory rename, such as Azure Data Lake Storage with its hierarchical namespace option. This is a property to verify, never to assume.

One caution about overwriting even a single file: Parquet readers often fetch one file with several partial `GET`s. An overwrite between them can mix bytes from two versions. Atomicity per request is not consistency across requests.

### Contrasting Cases

| Case | What the job does | What a reader can see |
| --- | --- | --- |
| **Correction** | Adds new files, deletes old ones | Duplicated or missing rows |
| **Streaming output** | Adds three new files when a time window closes, deletes nothing | One or two of the three files, so a low total |
| **Small-file cleanup** | Merges many files into one, then deletes the originals | Duplicates, although no business value changed |
| **Non-example** | Adds one complete file with one `PUT` | The table without it, or with it |

The second case shows that deletion is not required. The third shows that "only reorganizing files" is still a multi-file change.

> [!question] Would deleting first be safer?  
> Reorder the correction: delete a, delete b, put c, put d. What totals appear after each step?

> [!check]- Answer & Why  
> **300, 0, 320, 630.** The duplicates are gone, but now rows are missing. Old and New still differ in four keys, so there are still three in-between states. Reordering chooses *which* wrong answers are visible. It cannot remove them.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why atomic `PUT`s plus an up-to-date `LIST` do not give an atomic table update.

> [!check]- Answer & Why  
> Atomicity covers one object per request. The table is defined by a group of objects, which changes through several requests. An up-to-date `LIST` faithfully shows whatever has completed so far, including a partial group. The reader's own separate `LIST` and `GET`s can also straddle writes.

> [!question] 2. Discrimination  
> Each reader fetches each object with a single `GET`. Which jobs can make a reader **return a result** that mixes old and new?
>
> A. `PUT` one new file  
> B. `PUT` one new file in `day=01/` and one in `day=02/`, for a reader of both days  
> C. `DELETE` one file  
> D. Overwrite one file using compare-and-swap

> [!check]- Answer & Why  
> **Only B.** It is two commits, so a reader can see one day's change without the other's.
>
> A, C, and D each change one object. In C, a reader that listed before the deletion may get an error, which is a failure and not a mixed result. In D, compare-and-swap protects against competing writers, but the single object was already atomic for readers.

> [!question] 3. Novel transfer: build the interleaving  
> A `stock` folder has `s1` (5 units), `s2` (7), and `s3` (8). A cleanup job does: W1 `PUT merged` (all 20 units), W2 `DELETE s1`, W3 `DELETE s2`, W4 `DELETE s3`.
>
> Using the labels W1 to W4, `R-LIST`, and `R-GET`, write:  
> (a) a schedule where the reader returns **35**  
> (b) a schedule where the reader gets an **error**

> [!check]- Answer & Why  
> **(a)** W1, W2, `R-LIST` (merged, s2, s3), `R-GET` all three, W3, W4.  
> Total: 20 + 7 + 8 = **35**. Units in `s2` and `s3` are counted twice.
>
> **(b)** `R-LIST` (s1, s2, s3), W1, W2, `R-GET s1`.  
> The listed file no longer exists.
>
> Other schedules are valid if (a) reads exactly after W2 and before W3, and (b) deletes a listed file before the reader fetches it.

> [!question] 4. Spiral link  
> A teammate says: "Use compare-and-swap on every file, and we have atomic publish." What does compare-and-swap fix, and what is still missing?

> [!check]- Answer & Why  
> It fixes the **lost update** on a single key: a writer with an outdated view is rejected instead of overwriting.
>
> Atomic publish needs **one indivisible step** that exposes the whole new result. Using compare-and-swap on $N$ files is still $N$ steps. Readers can run between them, and a failure partway leaves earlier writes in place.

### Retention Anchors

**Primitives**

- **Immutable object:** replaced whole, never edited in place.
- **Directory listing as table state:** the table is whatever files `LIST` finds.
- **Multi-file atomicity gap:** separate commits expose partial changes.

**Causal edges**

- Table defined by listing → every completed `PUT` or `DELETE` changes the table immediately.
- One change spread over $k$ keys → $k - 1$ in-between states.
- Reader uses several requests → it can combine different moments, or hit a missing file.
- Writer crashes partway → the partial state remains.

**Refuted**

- ~~An object store is just a local disk.~~ A folder here is a shared key prefix.
- ~~Atomic files make an atomic table.~~ Atomicity stops at one object.
- ~~Compare-and-swap closes the gap.~~ It guards one key at a time.

**Carry forward:** what single step could change *which files count* all at once?
