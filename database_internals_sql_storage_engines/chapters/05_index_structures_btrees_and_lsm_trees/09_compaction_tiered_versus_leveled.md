## Compaction: Tiered versus Leveled

### Advance Organizer

**Goal.** Merge sorted files by hand, then predict file count, entries rewritten and lookup cost under two merge policies.

**Refresher (ch05.it08).** A lookup checks the memtable, then SSTables from newest to oldest, stops at the first entry for the key (value or tombstone), and uses Bloom filters to skip files that definitely lack it.

**When this applies.** An LSM store keeps flushing new SSTables, which are never edited in place. Something has to combine them.

| Term | Plain meaning |
| --- | --- |
| **Compaction** | A background job that merges sorted files into new sorted files, then retires the old ones |
| **Run** | One sorted sequence of entries, stored as one file or as several files whose key ranges do not overlap |
| **Sequence number** | A counter stamped on every write. A larger number means a newer write |
| **Snapshot** `S` | A frozen view held by a reader, such as a long export. For each key it sees the newest entry numbered `S` or lower |
| **Live snapshot** | A snapshot whose reader has not finished |

> [!question] Entry Prediction  
> Three runs, listed from oldest to newest:
>
> - **A:** `plum=7`
> - **B:** `kiwi=1`, `plum=DEL` (a tombstone)
> - **C:** `date=4`
>
> You merge only **B and C**. Because `plum` is deleted, you throw its tombstone away.
>
> 1. What does `GET plum` return now?
> 2. Does the merge change how many files a lookup for a missing key may have to ask?

> [!check]- Answer & Why
>
> 1. It returns **7**. The tombstone was the only thing hiding the old value in A. Without it, the deleted row comes back.
> 2. **Yes.** It drops from 3 files to 2. Compaction changes read work, not only tidiness.

### Conceptual Why + Worked Example

#### Step 1: Compaction is a multiway merge

In ch00.it06 you merged two sorted lists with one **cursor** (position marker) on each. Compaction does the same with any number of lists:

1. Find the smallest key under any cursor.
2. Collect **every** entry for that key.
3. Keep the newest one (for now, assume no snapshots).
4. Advance **every** cursor that held that key.

This works because each input is already sorted. Once you move past a key, it cannot appear again. The job reads each file front to back (cheap sequential access) and needs only a small block buffer per input, so the files need not fit in memory.

**Inputs** (these are all the runs in the store):

| Run | Age | Entries |
| --- | --- | --- |
| R1 | oldest | `apple=5`, `fig=7`, `mango=2`, `pear=9` |
| R2 | middle | `banana=4`, `fig=8`, `pear=DEL` |
| R3 | newest | `apple=DEL`, `cherry=1`, `mango=6` |

**Trace:**

| Step | Cursor keys (R1, R2, R3) | Smallest | Output | Why |
| --- | --- | --- | --- | --- |
| 1 | apple, banana, apple | apple | nothing | R3's delete beats R1. No copy exists outside this merge |
| 2 | fig, banana, cherry | banana | `banana=4` | Only one version |
| 3 | fig, fig, cherry | cherry | `cherry=1` | Only one version |
| 4 | fig, fig, mango | fig | `fig=8` | R2 is newer than R1 |
| 5 | mango, pear, mango | mango | `mango=6` | R3 is newer than R1 |
| 6 | pear, pear, end | pear | nothing | R2's delete beats R1 |

Ten entries went in and four were written out.

#### Why this is not optional tidying

> [!warning] Misconception: "Compaction is housekeeping with no effect on reads"  
> Compare the same data before and after the merge above.
>
| Read | Before (3 runs) | After (1 run) |
| --- | --- | --- |
| `GET kiwi` (absent) | 3 Bloom filters to ask | 1 filter to ask |
| Scan `apple` through `pear` | merge 3 streams, step over 10 entries | read 1 stream of 4 entries |
>
> A range scan cannot use these per-key Bloom filters to skip files. Without compaction, 1,000 flushes leave 1,000 runs for a scan to merge.

#### Step 2: Two layouts

The merge is the same. The policies differ in **which files are merged, and when**. Both arrange data in stages, with a **size ratio** $T$ controlling how much each stage holds.

- **Tiered:** a tier collects several runs. When it has $T$ runs, merge them into **one** run in the next tier. Runs in a tier may overlap in key range.
- **Leveled:** each level holds **one** run, cut into non-overlapping files. When data arrives, merge it with what the level already holds. When a level exceeds its size limit, merge it into the next.

**Toy rules for the trace** ($T = 3$):

- Each flush produces 4 entries. All keys are different, and each flush's keys are scattered across the whole key range.
- In leveled, files hold 4 entries. Level L1 holds at most 12 and L2 at most 36.
- Each flush merges straight into L1. If L1 then exceeds 12, all of L1 merges into L2.
- Moving files into an empty level rewrites nothing.
- **Rewritten** counts entries written by compaction, not by the original flush.

The table shows run sizes after each flush and its compactions finish.

| Flush | Tiered T0 runs | Tiered T1 runs | Tiered total rewritten | Leveled L1 | Leveled L2 | Leveled total rewritten |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4 | none | 0 | 4 | 0 | 0 |
| 2 | 4, 4 | none | 0 | 8 | 0 | 8 |
| 3 | none | 12 | 12 | 12 | 0 | 20 |
| 4 | 4 | 12 | 12 | 0 | 16 | 36 |
| 5 | 4, 4 | 12 | 12 | 4 | 16 | 36 |
| 6 | none | 12, 12 | 24 | 8 | 16 | 44 |
| 7 | 4 | 12, 12 | 24 | 12 | 16 | 56 |
| 8 | 4, 4 | 12, 12 | 24 | 0 | 32 | 104 |

At flush 4, leveled writes 16 entries into L1, finds it too big, and moves it into the empty L2. At flush 8 it writes 16 into L1, then writes 32 while merging into L2.

The layouts after flush 7:

```mermaid
flowchart LR
  subgraph TIER["Tiered: 3 runs, 3 files"]
    Q1(["GET k"]) --> A["T0 run: 4 entries, a to z"]
    A --> B["newer T1 run: 12 entries, a to z"]
    B --> C["older T1 run: 12 entries, a to z"]
  end
  subgraph LEV["Leveled: 2 runs, 7 files"]
    Q2(["GET k"]) --> L1["L1, 3 files: a-h, i-p, q-z"]
    L1 --> L2["L2, 4 files: a-f, g-m, n-s, t-z"]
  end
```

In a leveled run, binary search over the file key ranges picks **at most one file** to check.

#### Reading the result after flush 8

| Measure | Tiered | Leveled |
| --- | --- | --- |
| Files | 4 | 8 |
| Runs (most places a missing key must be checked) | 4 | 1 |
| Entries rewritten | 24 | 104 |

**Why leveled rewrites more:** every arrival rewrites entries already sitting in the level. Flush 1's entries were rewritten four times (during flushes 2, 3, 4 and 8).

**Why tiered rewrites less:** an entry is rewritten only when it climbs to the next tier. Flush 1's entries were rewritten once. The price is more overlapping runs to check.

**File count is not lookup cost.** Leveled has more files here but fewer runs.

#### Step 3: When may a tombstone disappear?

A tombstone's job is to hide older values. It can be removed only when **both** tests pass:

1. **Older files:** no older file **outside this merge** may hold the key.
2. **Snapshots:** every live snapshot is at or after the tombstone's sequence number.

```mermaid
flowchart TD
  A["Tombstone for key k, sequence d"] --> B{"May an older file outside this merge hold k?"}
  B -- "yes" --> K1["KEEP: it still hides that value"]
  B -- "no" --> C{"Is any live snapshot older than d?"}
  C -- "yes" --> K2["KEEP: an older view is still open"]
  C -- "no" --> D["DROP it"]
```

Snapshots also protect **old values**. An older version must be kept if some live snapshot reads it: its number is at most `S`, and the next newer version's number is greater than `S`.

**Worked case.** The inputs hold every copy of `fig`: `fig=7` at sequence 3 and `fig=DEL` at sequence 9. A snapshot with `S = 6` is live.

| Entry | Question | Decision |
| --- | --- | --- |
| `DEL` @9 | Test 1: any older copy outside? No. Test 2: is 6 at or after 9? **No** | Keep |
| `7` @3 | Does `S = 6` read it? Yes, since 3 ≤ 6 < 9 | Keep |

The output holds two versions of `fig`, newest first. So a run holds one entry per key **unless snapshots force it to keep more**.

After the snapshot closes, a later compaction passes both tests for `DEL` @9. Nobody reads `7` @3, so both disappear. Closing the snapshot alone frees nothing: a compaction must still run over those files.

> [!warning] Misconception: "Any compaction that meets a tombstone can discard it"  
> Meeting a tombstone proves only that a delete happened. It does not prove that nothing still depends on it.

#### The whole procedure, runnable

Save this as `compact.py` and run `python3 compact.py`.

```python
DEL = "DEL"  # stands for a tombstone

def compact(runs, snapshots=(), older_keys=()):
    pos = [0] * len(runs)                  # one cursor per input
    out = []
    while True:
        heads = [r[p][0] for r, p in zip(runs, pos) if p < len(r)]
        if not heads:
            return out
        key = min(heads)                   # keeps output sorted
        versions = []
        for i, run in enumerate(runs):
            while pos[i] < len(run) and run[pos[i]][0] == key:
                versions.append(run[pos[i]][1:])
                pos[i] += 1                # advance EVERY matching cursor
        versions.sort(reverse=True)        # newest first
        newer = None
        for seq, value in versions:
            needed = newer is None or any(seq <= s < newer for s in snapshots)
            newer = seq
            if not needed:
                continue                   # hidden from every reader
            if (value == DEL and key not in older_keys      # test 1
                    and all(s >= seq for s in snapshots)):  # test 2
                continue
            out.append((key, seq, value))

R1 = [("apple", 1, 5), ("fig", 2, 7), ("mango", 3, 2), ("pear", 4, 9)]
R2 = [("banana", 5, 4), ("fig", 6, 8), ("pear", 7, DEL)]
R3 = [("apple", 8, DEL), ("cherry", 9, 1), ("mango", 10, 6)]

print(compact([R1, R2, R3]))
print(compact([R2, R3], older_keys={"apple", "fig", "mango", "pear"}))
```

The first line printed has 4 entries. The second has 6, because `apple` and `pear` keep their tombstones while R1 is left out.

### Faded Example

> [!question] Part A: Finish the layout trace  
> Now $T = 4$ and each flush has 10 entries. L1 holds at most 40 and L2 at most 160. The other toy rules are unchanged.
>
| Flush | Tiered T0 | Tiered T1 | Tiered total | L1 | L2 | Leveled total |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 10 | none | 0 | 10 | 0 | 0 |
| 2 | 10, 10 | none | 0 | 20 | 0 | 20 |
| 3 | 10, 10, 10 | none | 0 | 30 | 0 | 50 |
| 4 | none | 40 | 40 | 40 | 0 | 90 |
| 5 | ? | ? | ? | ? | ? | ? |
| 6 | ? | ? | ? | ? | ? | ? |
>
> After flush 6, give the file count and run count for each policy.

> [!check]- Answer & Why
>
| Flush | Tiered T0 | Tiered T1 | Tiered total | L1 | L2 | Leveled total |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 10 | 40 | 40 | 0 | 50 | 140 |
| 6 | 10, 10 | 40 | 40 | 10 | 50 | 140 |
>
> - **Flush 5:** leveled writes 50 into L1. That exceeds 40, so it moves into the empty L2 at no extra cost.
> - **Flush 6:** L1 is empty, so the new file just moves in.
> - **Tiered:** 3 files and 3 runs.
> - **Leveled:** 6 files of 10 entries (1 in L1, 5 in L2) and 2 runs.

> [!question] Part B: Delete under a snapshot  
> All copies of `lime` are in the merge:
>
> - oldest run: `lime=30` @5
> - middle run: `lime=35` @12
> - newest run: `lime=DEL` @20
>
> One snapshot is live, with `S = 15`. Fill in the blanks.
>
| Entry | Reasoning | Keep or drop |
| --- | --- | --- |
| `DEL` @20 | Newest. Test 1 passes. Test 2: ___ | ___ |
| `35` @12 | Does `S` read it? ___ | ___ |
| `30` @5 | Does `S` read it? ___ | ___ |
>
> What remains if the snapshot closes and this output is compacted again?

> [!check]- Answer & Why
>
| Entry | Reasoning | Keep or drop |
| --- | --- | --- |
| `DEL` @20 | Test 2 fails, because 15 is older than 20 | Keep |
| `35` @12 | Yes: 12 ≤ 15 < 20 | Keep |
| `30` @5 | No: 15 is not below 12 | Drop |
>
> After the snapshot closes, **nothing remains**. The tombstone now passes both tests, and no reader needs `35`.

### Boundary Conditions & Failure Modes

| Situation | What changes |
| --- | --- |
| Real leveled engines | Several overlapping flushed files usually collect in a first level, **L0**. Compaction then moves selected files downward, not always a whole level. A lookup may check every L0 file plus one file per deeper level |
| Short traces | "Leveled rewrites more" is a long-run tendency. With $T = 2$ and four 10-entry flushes under the toy rules, tiered rewrites 80 entries and leveled only 50 |
| Ever-increasing keys, such as timestamps | Files may not overlap, so an engine can move them down without rewriting them. The trace assumed overlap |
| Many overwrites or deletes | Merge outputs can be much smaller than their inputs, so levels fill more slowly |
| Choosing tiered inputs | Merge runs that are neighbors in age. Merging the oldest and newest while skipping the middle breaks newest-to-oldest lookup order |
| Compaction falls behind | Runs pile up and reads slow. Engines may slow or pause writes to catch up |
| Large merges | Inputs and output exist on disk at the same time, so free space is needed to finish |
| Copies on several machines | An extra waiting rule is needed so that a copy that missed a delete cannot restore the value. The two tests here cover one store only |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Partial merge with a snapshot  
> Runs, from oldest to newest:
>
> - **X:** `oak=1` @2, `yew=5` @4
> - **Y:** `elm=3` @11, `fig=4` @12, `oak=DEL` @14, `yew=8` @16
> - **Z:** `ash=9` @31, `elm=DEL` @33, `fig=6` @22, `yew=DEL` @35
>
> Merge **only Y and Z**. A snapshot with `S = 25` is live.
>
> 1. Write the output run.
> 2. What do the latest `GET oak`, the latest `GET yew`, and `GET yew` at `S = 25` return?
> 3. The snapshot closes, then that output is merged with X. What survives?

> [!check]- Answer & Why
>
> 1. Output:
>
| Entry | Why it stays |
| --- | --- |
| `ash=9` @31 | Newest version |
| `elm=DEL` @33 | The snapshot is older than the delete |
| `elm=3` @11 | The snapshot reads it |
| `fig=6` @22 | Newest version |
| `oak=DEL` @14 | X is outside the merge and holds `oak` |
| `yew=DEL` @35 | Newest version, and both tests fail |
| `yew=8` @16 | The snapshot reads it |
>
> Only `fig=4` @12 is dropped, since no reader can see it. A compaction can do real work and remove very little.
>
> 2. Latest `oak`: **not found**. Latest `yew`: **not found**. `yew` at `S = 25`: **8**.
> 3. Only `ash=9` and `fig=6`. All older files are now included and no snapshot is live, so every tombstone and hidden value can go.

> [!question] Problem 2: Predict both policies  
> $T = 3$, 100 entries per flush, 6 flushes, different scattered keys. L1 holds at most 300 and L2 at most 900. Use the toy rules.
>
> For each policy, give files, runs, total entries rewritten, and the most runs a missing key must be checked against.

> [!check]- Answer & Why
>
| Policy | Files | Runs | Rewritten | Missing-key checks |
| --- | --- | --- | --- | --- |
| Tiered | 2 (300 each) | 2 | 600 | 2 |
| Leveled | 6 (100 each) | 2 | 1,100 | 2 |
>
> - **Tiered:** one 300-entry merge at flush 3 and another at flush 6.
> - **Leveled:** 200 at flush 2, 300 at flush 3, 400 at flush 4 (then moved to L2), and 200 at flush 6.
>
> Lookup cost **ties** at this moment. Compare policies over the whole history, not one instant.

> [!question] Problem 3: Write it from a blank file  
> Write `tiered(flushes, T, size)`. It returns the list of tiers (each a list of run sizes) and the total entries rewritten. Assume different keys. Do not look back at the trace rules.
>
> Test: `tiered(8, 3, 4)` must return `([[4, 4], [12, 12]], 24)`.

> [!check]- Answer & Why
>
> 
>
```python
def tiered(flushes, T, size):
    tiers = [[]]
    rewritten = 0
    for _ in range(flushes):
        tiers[0].append(size)
        i = 0
        while len(tiers[i]) == T:        # a merge can trigger another
            merged = sum(tiers[i])
            tiers[i] = []
            if i + 1 == len(tiers):
                tiers.append([])
            tiers[i + 1].append(merged)
            rewritten += merged
            i += 1
    return tiers, rewritten
```
>
> The `while` matters. An `if` would miss a merge that fills the next tier and sets off another one.

> [!question] Transfer: The disk that will not shrink  
> A report holds one snapshot open for 10 hours. Meanwhile an application deletes most of its rows. Compaction runs repeatedly, yet disk use stays high and range scans slow down.
>
> Explain why. Would switching from tiered to leveled fix it?

> [!check]- Answer & Why  
> The snapshot is older than the deletes. Compaction must keep the values the report can still see, **and** the tombstones that hide them from newer readers. Scans have to step over both.
>
> Switching policies **does not fix it**, because both follow the same visibility rule. Finish or shorten the report, then let compaction process the affected files. Space returns as the rewrites happen, not the instant the snapshot closes.

### Retention Anchors

| When you see | Think |
| --- | --- |
| Several sorted inputs | One cursor each, take the smallest key, advance **all** matches |
| A tombstone in a merge | Check older files outside the merge, then live snapshots |
| An old version of a key | Does any live snapshot read it? |
| "How expensive is a missing-key lookup?" | Count runs (plus overlapping L0 files), not all files |
| Need to rewrite less | Tiered is the usual direction, at the cost of more runs |
| Need fewer places to read | Leveled is the usual direction, at the cost of more rewriting |

**Invariants**

- Output stays sorted by key.
- Compaction must not change what any current reader or live snapshot sees.
- A leveled run has at most one candidate file for a given key.

**Error traps**

- Advancing only the winning cursor, which lets an old version reappear in the output.
- Dropping a tombstone during a partial merge.
- Assuming that closing a snapshot frees disk space immediately.
