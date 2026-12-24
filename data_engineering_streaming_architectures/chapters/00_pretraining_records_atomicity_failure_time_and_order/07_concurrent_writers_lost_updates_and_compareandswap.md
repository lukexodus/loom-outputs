## Concurrent Writers: Lost Updates and Compare-and-Swap

### Advance Organizer

**Refresher (ch00.it06):** atomicity, supported by the write-ahead log, means a transaction's changes are kept entirely or not at all, even across a crash.

That handles **one writer that fails partway**. This unit handles a different problem: **two writers that both succeed and still produce a wrong answer**. A *writer* is any program that changes stored data.

| Question | What protects you | Where |
| --- | --- | --- |
| Did half of my change survive a crash? | Atomicity and the write-ahead log | ch00.it06 |
| Did another writer's change disappear under mine? | Atomic or conditional `UPDATE` | **This unit** |

Pipelines often run several workers at once. If they share a counter, a status or a "current version" value, they need the protection described here.

> [!question] Entry Prediction  
> A table records that 5 files have been loaded. Workers A and B each finish one more file. Each worker runs this logic:
>
> 1. `BEGIN`
> 2. Read the count with `SELECT`
> 3. Add 1 in Python
> 4. Write the result with `UPDATE`
> 5. `COMMIT`
>
> Both read before either writes. Both commit successfully. What is the final count, and does Postgres report an error? Assume default settings.

> [!check]- Answer & Why  
> The final count is **6**, not 7, and there is **no error**. Each worker read 5, so each calculated 6. The second write stored 6 on top of 6. The transaction made each worker's changes all-or-nothing, but it did not force the workers to take turns from read to write.

### Intuition to Formalism (Concreteness Fading)

#### Two terms before the trace

- **Concurrent** writers are writers whose work overlaps: one starts before the other finishes.
- **Interleaved execution** means the steps of concurrent writers are mixed into one order. Each writer's own steps stay in sequence, but another writer's steps can fall between them.

#### Concrete: one bad interleaving

| Step | Worker A | Worker B | Stored `files_loaded` |
| --- | --- | --- | --- |
| 1 | reads 5 |  | 5 |
| 2 |  | reads 5 | 5 |
| 3 | computes 5 + 1 = 6 |  | 5 |
| 4 |  | computes 5 + 1 = 6 | 5 |
| 5 | writes 6 |  | 6 |
| 6 |  | writes 6 | **6** |

Two files were loaded, but the count rose by one. This is a **lost update**: one writer's change is erased because another writer computed its result from an older value.

#### Representational: where the gap is

```mermaid
sequenceDiagram
    participant A as Worker A
    participant R as Stored row
    participant B as Worker B
    A->>R: read files_loaded
    R-->>A: 5
    B->>R: read files_loaded
    R-->>B: 5
    Note over A,B: Each computes 5 + 1 = 6
    A->>R: write 6
    B->>R: write 6
    Note over R: Stored 6, correct answer 7
```

The danger is the gap between **reading** a value and **writing** a result based on it.

#### All possible orders

Each worker has two steps: read, then write. In the string `ABAB`, each letter is one turn: a worker's first letter is its read, and its second is its write. There are six possible orders. This short program runs all of them without a database:

```python
def run(order):
    row = {"files_loaded": 5}
    seen = {}                      # what each worker read
    for who in order:
        if who not in seen:        # first turn: read
            seen[who] = row["files_loaded"]
        else:                      # second turn: write
            row["files_loaded"] = seen[who] + 1
    return row["files_loaded"]

for order in ["AABB", "BBAA", "ABAB", "ABBA", "BAAB", "BABA"]:
    print(order, run(order))
```

Output:

```text
AABB 7
BBAA 7
ABAB 6
ABBA 6
BAAB 6
BABA 6
```

Only the two orders where one worker finishes before the other starts give 7.

#### Abstract: the invariant

An *invariant* is a rule that must stay true for the result to be correct:

> **If a new value is calculated from an old value, that old value must still be current when the new value is written.**

$$
v_{\text{new}} = f(v_{\text{current at the moment of writing}})
$$

Here $v$ is the stored value and $f$ is your calculation, such as "add 1". You can satisfy this rule in two ways:

1. Let the database **calculate and write in one protected step**.
2. **Check at write time** that the value you read has not changed.

### First-Principles Mechanism & Misconceptions

#### Why Postgres allows the loss

An **isolation level** is a setting for how much a transaction is shielded from others running at the same time. The Postgres default is **Read Committed**: each statement sees data that was committed before that statement began.

A plain `SELECT` does not reserve the row. While A's change to a row is uncommitted, another writer of **that row** must wait. This hold is called a **row lock**. It makes writes take turns, but it does not recalculate a number your Python program has already computed.

#### Worked Example 1: reproduce the loss

Create the table once. The `version` column is used later.

```sql
CREATE TABLE load_stats (
  table_name   text    PRIMARY KEY,
  files_loaded integer NOT NULL,
  version      integer NOT NULL
);
INSERT INTO load_stats VALUES ('orders', 5, 1);
```

Open two terminals, run `psql` in each, and type these in the order shown. Both use:

```sql
SELECT files_loaded FROM load_stats WHERE table_name = 'orders';
UPDATE load_stats SET files_loaded = 6 WHERE table_name = 'orders';
```

| Step | Terminal A | Terminal B | Why |
| --- | --- | --- | --- |
| 1 | `BEGIN;` | `BEGIN;` | Both transactions are open |
| 2 | `SELECT` shows 5 |  | A remembers 5 |
| 3 |  | `SELECT` shows 5 | B remembers 5 |
| 4 | `UPDATE` to 6 |  | A now holds the row lock |
| 5 |  | `UPDATE` to 6, **waits** | B wants the same row |
| 6 | `COMMIT;` | prints `UPDATE 1` | B is released and writes its fixed 6 |
| 7 |  | `COMMIT;` | Final value is 6 |

B waited and **still** lost A's update. The number 6 was chosen before the wait.

#### Worked Example 2: repair with an atomic UPDATE

Reset the row, then repeat without the `SELECT`:

```sql
UPDATE load_stats SET files_loaded = 5, version = 1 WHERE table_name = 'orders';
```

```sql
UPDATE load_stats
SET files_loaded = files_loaded + 1
WHERE table_name = 'orders';
```

| Step | What happens | Why |
| --- | --- | --- |
| 1 | A and B each `BEGIN` | Same setup as before |
| 2 | A runs the increment | A's uncommitted value is 6 |
| 3 | B runs the increment and waits | Same row |
| 4 | A commits | 6 becomes the committed value |
| 5 | B resumes using the new row | It calculates 6 + 1 |
| 6 | B commits | Final value is **7** |

Here **atomic** means that other writers of this row cannot slip between the statement's use of the old value and its write. This is a stronger statement about concurrency than the crash-related "all or nothing" from ch00.it06.

#### Worked Example 3: repair with compare-and-swap

Sometimes Python must calculate the new value, so you cannot express the whole change as `column + 1`. Use **compare-and-swap**: replace a value only if it still matches what you expected, and report whether the replacement happened.

In SQL, the comparison goes in `WHERE`. Here the compared value is `version`, a number that **every writer increases on every change**. Reset the row to `(5, 1)` first.

| Step | Worker | Action | Result and reason |
| --- | --- | --- | --- |
| 1 | A, then B | Read the row | Both get `files_loaded=5, version=1` |
| 2 | A | Set 6, version 2, **where version = 1** | `UPDATE 1`: the version matched |
| 3 | B | Set 6, version 2, **where version = 1** | `UPDATE 0`: the version is now 2 |
| 4 | B | Read again | Gets `6, 2` |
| 5 | B | Set 7, version 3, where version = 2 | `UPDATE 1`: final value is 7 |

Each step here commits on its own, which is `psql`'s behavior without `BEGIN`. The statement for step 2 is:

```sql
UPDATE load_stats
SET files_loaded = 6, version = 2
WHERE table_name = 'orders' AND version = 1;
```

**`UPDATE 0` is not an error.** Your program must check the changed-row count. The loser must read again, recalculate and retry:

```python
while True:
    files, version = read_row()                 # fresh read on each attempt
    new_files = files + 1                       # recalculate from that read
    changed = write_if_version(new_files, version)  # returns 1 or 0
    if changed == 1:
        break
```

`read_row` and `write_if_version` stand for the SQL read and conditional update above.

#### Faded Example

> [!question] Complete the trace  
> A row holds `rows_loaded=100, version=7`. A must add 40 and B must add 25. Both read before either writes.
>
> 1. A writes `rows_loaded=140, version=8` where `version=7`. Result: `UPDATE 1`.
> 2. B writes `rows_loaded=125, version=8` where `version=7`. Result: **____**
> 3. B reads: **____**
> 4. B writes `rows_loaded=____, version=____` where `version=____`.

> [!check]- Answer & Why  
> 2. `UPDATE 0`, because A changed the version to 8.  
> 3. `rows_loaded=140, version=8`.  
> 4. Write `rows_loaded=165, version=9` where `version=8`.
>
> B must add 25 to the **new** total. Updating only the expected version and resending 125 would pass the check and erase A's 40.

#### Misconception 1: "A transaction prevents lost updates"

> [!question] Predict  
> A teammate says, "The `SELECT` and `UPDATE` are between `BEGIN` and `COMMIT`, so they are safe." What does this guarantee, and what does it leave open at Read Committed?

> [!check]- Answer & Why  
> **Refute:** it guarantees that the transaction's changes commit or roll back together. It does not stop another writer from changing a row between your plain `SELECT` and your later `UPDATE`. Worked Example 1 loses an update inside transactions.
>
> **Repair:** use `files_loaded = files_loaded + 1`, or use compare-and-swap and handle zero changed rows.

The claim depends on the isolation level. At the stricter **Repeatable Read** and **Serializable** levels, Postgres rejects the second writer in this example with a "could not serialize access" error. Your program must then roll back and rerun the whole transaction, including the read.

Another repair is `SELECT ... FOR UPDATE`, which takes the row lock at read time and holds it until the transaction ends.

#### Misconception 2: "Tests will reveal any race"

A **race condition** is a bug where correctness depends on how concurrent steps happen to interleave.

> [!question] Predict  
> A test runs two workers 100 times and gets the right answer every time. Does this show that the code is safe?

> [!check]- Answer & Why  
> **Refute:** no. The tests may never have produced a bad order. Suppose, for illustration, that each run independently has a 1 in 1,000 chance of a bad order. The chance that all 100 tests miss it is
>
> $$
> 0.999^{100} \approx 0.905
> $$
>
> That is about a 90% chance of a fully passing test run despite the bug. Over 10,000 real runs, you would expect about $10000 \times 0.001 = 10$ bad results.
>
> **Repair:** reason about the gap between read and write, and **force** the bad order in a test, as the two-terminal experiment does.

The six orders listed earlier need not be equally likely. Four bad orders out of six does **not** mean that a real system fails four times in six.

#### Boundary conditions

| Condition | Why it matters |
| --- | --- |
| Compare-and-swap protects the value you compare | A change to some other row goes unnoticed |
| Every writer must follow the version rule | A writer that changes data without increasing `version` can slip past the check |
| A compared value can return to an earlier value | A status going `idle → busy → idle` looks unchanged, so use an increasing version |
| The loser must read again | The old calculation is out of date |
| Zero changed rows has more than one possible cause | The version may have changed, or the row may not exist |
| The `UPDATE 0` behavior above assumes Read Committed | Stricter levels can raise an error that requires restarting the transaction |

### Contrasting Cases

| Case | What the writer does | Lost update possible? | Why |
| --- | --- | --- | --- |
| A | `SET files_loaded = files_loaded + 1` | No, if all writers update safely | Uses the latest row when it writes |
| B | Reads 5 in Python, later runs `SET files_loaded = 6` | **Yes** | Writes a result that may be out of date |
| C | Writes with `WHERE ... AND version = 1`, increases version, retries on zero | No | Detects the change and recalculates |
| D | One `UPDATE` that gets the old count from a subquery | **Yes** | One statement is not automatically safe |
| E (non-example) | Each worker inserts its own row into a load log | Not this kind | No shared value is being overwritten |

Case D looks like this:

```sql
UPDATE load_stats
SET files_loaded = (SELECT files_loaded FROM load_stats
                    WHERE table_name = 'orders') + 1
WHERE table_name = 'orders';
```

At Read Committed, the inner `SELECT` keeps using what was committed when the statement began, even if the outer `UPDATE` has to wait.

Case E connects to sequential append: you can record one row per loaded file and calculate the total with `COUNT(*)`.

#### A rule across two rows

Rows `eu` and `us` each show 4 pending files. The combined total must not exceed 9.

| Step | Worker A | Worker B |
| --- | --- | --- |
| 1 | Reads total 8 | Reads total 8 |
| 2 | Changes `eu` to 5 using its version |  |
| 3 |  | Changes `us` to 5 using its version |

Both compare-and-swaps succeed, but the total is **10**. Neither row lost an update; the rule covering both rows broke. One repair is to keep the guarded total in one row and have every writer conditionally update that row.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A count starts at 10. A must add 3 and B must add 5. Write an interleaving that loses one addition. Then write one `UPDATE` form that each worker can safely use on `load_stats`.

> [!check]- Answer & Why  
> One bad order: A reads 10, B reads 10, A writes 13, B writes 15. The final value is 15 and A's 3 is lost. If A writes last, the value is 13 and B's 5 is lost. The correct value is 18.
>
> 
>
```sql
UPDATE load_stats
SET files_loaded = files_loaded + 3
WHERE table_name = 'orders';
```
>
> B uses `+ 5`. Each calculation then uses the row as it stands when that writer gets its turn.

> [!question] 2. Discrimination  
> A count only ever increases. At Read Committed, which approaches prevent a lost increment?
>
> - (a) Inside one transaction, read 7 with `SELECT`, then set the count to 8.
> - (b) Set the count to 8 where the count is still 7. On zero changed rows, read again and retry.
> - (c) Set the count to 8 where the count is still 7. Ignore the changed-row result.

> [!check]- Answer & Why  
> Only **(b)** completes every increment.
>
> - (a) can overwrite another writer's result.
> - (b) is compare-and-swap on the count itself. This works here because the count never returns to an earlier value.
> - (c) does not overwrite the newer count, but the losing worker's increment is never applied.

> [!question] 3. Novel transfer  
> A row says the current file list for a table is `list_12`. Jobs A and B each read it and build a new list containing the old files plus their own new file. How should they publish without dropping a file? What must the loser do?

> [!check]- Answer & Why  
> Use compare-and-swap on the current-list name:
>
> 
>
```sql
UPDATE table_pointer
SET current_list = 'list_13a'
WHERE table_name = 'sales' AND current_list = 'list_12';
```
>
> B tries the same condition with its own new name. If A wins, B changes zero rows. B must read `list_13a`, build a **new list** from it plus B's file, and compare against `list_13a`. Retrying with B's old list would omit A's file. This assumes list names are never reused.
>
> Apache Iceberg, a table format you will study later, relies on the same idea when it commits a new table state.

> [!question] 4. Spiral link  
> A transaction inserts a log row saying "file counted", then attempts a compare-and-swap on the total. The result is `UPDATE 0`, but the program commits anyway. What is stored? Does atomicity fix this?

> [!check]- Answer & Why  
> The log row is stored, but this transaction did not increase the total. The log and total now disagree. `UPDATE 0` is not an error, so it does not automatically cancel the transaction.
>
> Atomicity keeps together the changes the transaction **actually made**. It does not know that you intended the update to change one row. Check the count before committing; on zero, either read again and retry the update, or roll back and rerun the transaction.

### Retention Anchors

**Primitives**

- **Interleaved execution:** steps from concurrent writers are mixed into one order.
- **Lost update:** a write based on an old value erases another writer's change.
- **Compare-and-swap:** write only if the expected value is still there.

**Cause and effect**

- Read, then another writer changes the value, then you write an old calculation → an update is lost.
- Calculate from the row inside the `UPDATE` itself → the increment uses the latest row.
- Compare fails → read again, recalculate, retry.
- A rule spans several rows → checking one row's version is not enough.

**Refuted**

- "Any transaction prevents lost updates." A plain read followed by a write can lose data at Read Committed.
- "Tests will find the race." Passing tests may never have run the bad order.
