## Crash Drills: Kill It at Every Step

### Advance Organizer

**The incident.** A team copies order changes from a shop database into a reporting database. All tests pass. Someone stops the pipeline once, restarts it, sees no errors and declares it crash-safe. Later, an order that the shop shows as 700 still shows as 500 in reporting. No error was ever logged, and both databases have the same number of rows.

**Goal.** Write a **harness** (a small program that runs your program and judges the result) that kills the pipeline between any two durable writes, restarts it and checks that the data is still right. A **durable write** is a change that is still there after the program dies, such as a committed transaction.

**Prerequisites, one sentence each.**

- *Recovery watermarks (ch04.it04):* you may acknowledge a position only when every change up to it is safely stored.
- *Incidents to invariants (ch01.it07):* turn each past failure into a statement that must always be true, such as completeness, uniqueness or convergence to source state.

**When to use this procedure.** Use it whenever a program writes progress or data in more than one step and may be restarted.

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Fault injection** | Deliberately causing a failure at a place you choose |
| **Crash-point matrix** | A grid of every place to kill the program × every change it could be handling |
| **Convergence test** | Kill, restart, let it finish, then check that the sink matches the source in content |

> [!question] Entry Prediction  
> For each change, a pipeline **saves its position** and then **writes the row**, as two separate commits. A teammate kills it between those two steps while it handles change 102 (an insert). After restart there is no error, and the sink exactly matches the source.
>
> Is the pipeline crash-safe? Decide, and say what evidence you would need.

> [!check]- Answer & Why  
> **No.** The kill really did lose change 102. A later change in the same log deleted that order, so the loss left no trace in the final data.
>
> One kill tests one place at one moment. You need a kill in every gap, for every change. **A clean restart proves only that the program restarted.**

### Conceptual Why + Worked Example

#### Why kill between writes?

A crash can't leave half of a committed transaction behind (atomicity). It *can* leave one commit done and the next one not done. Those gaps are where recovery succeeds or fails.

Each change in our pipeline needs three durable writes:

```mermaid
flowchart TD
    L["Read next change from source log"] --> W1["W1: write row in sink"]
    W1 --> A(("Kill A"))
    A --> W2["W2: save checkpoint in sink"]
    W2 --> B(("Kill B"))
    B --> W3["W3: confirm position at source"]
    W3 --> C(("Kill C"))
    C --> L
```

The **checkpoint** is the sink's note of the last position it finished. **Confirming** tells the source's replication slot that it no longer needs to resend changes up to that position.

A test of the success path runs W1, W2, W3 and never stops in a gap. **It never executes the recovery situation**, so it can't tell you whether recovery works.

#### The procedure

1. List every durable write, in order.
2. Place a **crash point** (a line where the program can be told to die) in every gap.
3. Write the expected result **by hand**, independently of the pipeline code.
4. Run once with no crash. This is the **control**.
5. For each cell of the matrix: start fresh, arm one crash, confirm it fired, restart and check.
6. Fix what failed, then rerun the **whole** matrix.

#### Worked example: `drill.py`

This uses only Python's standard library. SQLite is a database stored in a single file. `sink.db` is the reporting database, and `source.db` stands in for the replication slot.

```python
import os, sqlite3, subprocess, sys, tempfile

# (position, operation, order_id, amount)
LOG = [
    (101, "insert", 1, 500),
    (102, "insert", 2, 300),
    (103, "update", 1, 700),
    (104, "delete", 2, None),
    (105, "insert", 3, 200),
]
ANSWER_KEY = {1: 700, 3: 200}   # worked out by hand, never by pipeline code
GAPS = ["between_sink_writes", "before_ack", "after_ack"]

def crash_point(name, position):
    # CRASH_AT is an environment variable: a setting handed to a program at start.
    if os.environ.get("CRASH_AT") == f"{name}:{position}":
        os._exit(137)   # die on the spot: no cleanup, no "finally" blocks

def setup(folder):
    sink = sqlite3.connect(f"{folder}/sink.db")
    with sink:          # "with" = one transaction, committed at the end
        sink.execute("CREATE TABLE orders (order_id INTEGER PRIMARY KEY, amount INTEGER)")
        sink.execute("CREATE TABLE checkpoint (position INTEGER)")
        sink.execute("INSERT INTO checkpoint VALUES (0)")
    sink.close()
    source = sqlite3.connect(f"{folder}/source.db")
    with source:
        source.execute("CREATE TABLE slot (confirmed INTEGER)")
        source.execute("INSERT INTO slot VALUES (0)")
    source.close()

def apply(sink, op, order_id, amount):
    if op == "delete":  # deleting twice is harmless
        sink.execute("DELETE FROM orders WHERE order_id = ?", (order_id,))
    else:               # upsert: writing the same value twice is harmless
        sink.execute(
            "INSERT INTO orders VALUES (?, ?) "
            "ON CONFLICT (order_id) DO UPDATE SET amount = excluded.amount",
            (order_id, amount))

def save(sink, position):
    sink.execute("UPDATE checkpoint SET position = ?", (position,))

def run(folder, design):
    sink = sqlite3.connect(f"{folder}/sink.db")
    source = sqlite3.connect(f"{folder}/source.db")
    confirmed = source.execute("SELECT confirmed FROM slot").fetchone()[0]
    done = sink.execute("SELECT position FROM checkpoint").fetchone()[0]
    for position, op, order_id, amount in LOG:
        # the source won't resend confirmed changes; the sink skips finished ones
        if position <= confirmed or position <= done:
            continue
        if design == "position_first":          # the incident's ordering
            with sink:
                save(sink, position)
            crash_point("between_sink_writes", position)
            with sink:
                apply(sink, op, order_id, amount)
        else:                                   # "data_first"
            with sink:
                apply(sink, op, order_id, amount)
            crash_point("between_sink_writes", position)
            with sink:
                save(sink, position)
        crash_point("before_ack", position)
        with source:
            source.execute("UPDATE slot SET confirmed = ?", (position,))
        crash_point("after_ack", position)

def start(folder, design, crash_at=""):
    # Run the pipeline as a separate program, so killing it spares the harness.
    env = dict(os.environ, CRASH_AT=crash_at)
    return subprocess.run([sys.executable, __file__, folder, design], env=env).returncode

def check(folder):
    sink = sqlite3.connect(f"{folder}/sink.db")
    rows = dict(sink.execute("SELECT order_id, amount FROM orders"))
    sink.close()
    return len(rows) == len(ANSWER_KEY), rows == ANSWER_KEY, rows

def drill(design, crash_at):
    with tempfile.TemporaryDirectory() as folder:   # fresh state every time
        setup(folder)
        if crash_at:
            # The exit code is the number a program returns when it ends.
            # A drill whose crash never fires would pass without testing anything.
            assert start(folder, design, crash_at) == 137, f"{crash_at} never fired"
        assert start(folder, design) == 0, "restart failed"
        return check(folder)

if __name__ == "__main__":
    if len(sys.argv) == 3:          # child: act as the pipeline
        run(sys.argv[1], sys.argv[2])
        sys.exit(0)
    for design in ["position_first", "data_first"]:   # parent: act as the harness
        print(design, "control:", drill(design, ""))
        for gap in GAPS:
            for position, *_ in LOG:
                count_ok, content_ok, rows = drill(design, f"{gap}:{position}")
                print(f"  {gap:20} {position} count={'ok' if count_ok else 'FAIL':4} "
                      f"content={'ok' if content_ok else 'FAIL':4} {rows}")
```

#### Reading the matrix

Run it with `python3 drill.py`. Every restart exits without an error. Here is what `position_first` leaves behind:

| Kill point | 101 | 102 | 103 | 104 | 105 |
| --- | --- | --- | --- | --- | --- |
| between sink writes | pass | pass | **FAIL** | **FAIL** | **FAIL** |
| before ack | pass | pass | pass | pass | pass |
| after ack | pass | pass | pass | pass | pass |

`data_first` passes all 15 cells.

- **Why it fails:** the checkpoint says "done" before the row exists, so restart skips the change.
- **Why 101 passes:** the lost insert is repaired by the update at 103, which upserts the whole row.
- **Why 102 passes:** the lost order is deleted at 104 anyway.
- **Why one manual kill misleads:** 12 of the 15 cells pass. A kill picked evenly at random would miss the bug 80% of the time.

Now look at cell 103. The sink holds `{1: 500, 3: 200}` and the answer is `{1: 700, 3: 200}`. **The row count is correct and the data is wrong.** A downstream row-count check can't catch this; you have to compare keys *and* values.

#### Why `data_first` works, and how to do better

If it dies between W1 and W2, restart applies the same change again. Upsert and delete make that repeat harmless.

From ch02.it07, you can also put W1 and W2 in **one transaction**. Then no restart can ever find one without the other. W3 lives in a different database, so the gap before it remains. Redelivery must therefore always be safe.

### Faded Example

The ML team now wants every change kept in a **raw change table**, used to count bookings. Copy `drill.py` to `ledger.py` and add this table and function:

```python
# in setup(), inside the sink transaction
sink.execute("CREATE TABLE raw_changes "
             "(position INTEGER, op TEXT, order_id INTEGER, amount INTEGER)")

def append(sink, position, op, order_id, amount):
    sink.execute("INSERT INTO raw_changes VALUES (?, ?, ?, ?)",
                 (position, op, order_id, amount))
```

The body of the loop in `run` is now:

```python
with sink:
    apply(sink, op, order_id, amount)
crash_point("after_apply", position)
with sink:
    append(sink, position, op, order_id, amount)
crash_point("after_append", position)
with sink:
    save(sink, position)
crash_point("after_commit", position)
with source:
    source.execute("UPDATE slot SET confirmed = ?", (position,))
crash_point("after_ack", position)
```

> [!question] Fill the three blanks  
> **A. Predict the matrix.** Which rows fail?
>
| Kill point | Result for 101 to 105 |
| --- | --- |
| after_apply | ____ |
| after_append | ____ |
| after_commit | ____ |
| after_ack | ____ |
>
> **B. Write the invariant** that catches the failure:
>
> 
>
```python
seen = [p for (p,) in sink.execute(
    "SELECT position FROM raw_changes ORDER BY position")]
ledger_ok = ______
```
>
> **C. Fix the loop body**, keeping crash points that test your fix.

> [!check]- Answer & Why  
> **A.** Only `after_append` fails, for all five changes. The history row is committed but the checkpoint isn't, so restart appends it again. The `orders` table stays correct throughout, so checking only that table would miss all five failures.
>
> **B.**
>
> 
>
```python
ledger_ok = seen == [101, 102, 103, 104, 105]
```
>
> This checks completeness (nothing missing) and uniqueness (nothing twice).
>
> **C.**
>
> 
>
```python
with sink:
    apply(sink, op, order_id, amount)
    crash_point("after_apply", position)
    append(sink, position, op, order_id, amount)
    crash_point("after_append", position)
    save(sink, position)
crash_point("after_commit", position)
with source:
    source.execute("UPDATE slot SET confirmed = ?", (position,))
crash_point("after_ack", position)
```
>
> Keep the crash points **inside** the transaction. They prove that dying there leaves nothing behind.
>
> Another valid fix is to make `position` a primary key and append with `ON CONFLICT (position) DO NOTHING`. Then the repeat is harmless even with separate commits.
>
> **Revenue view:** bookings are the sum of insert amounts, which should be 1000. In the broken version, a kill at 101 gives 1500, at 102 gives 1300 and at 105 gives 1200. At 103 and 104 the total is still 1000, although the table holds a duplicate.

This also shows why no delivery setting gives you "exactly once" by itself. The *effect* happens once only if the sink's write is idempotent or commits together with progress.

### Boundary Conditions & Failure Modes

#### When the drill itself misleads you

| Weak drill | Why it misleads | Repair |
| --- | --- | --- |
| Raises an exception instead of killing | `except` and `finally` blocks still run | Kill the process |
| Never checks that the crash fired | A misspelled crash point passes | Require the crash exit code |
| Builds the answer key with `apply` | The test repeats the pipeline's bug | Write it by hand or read the source's own tables |
| Checks only the final current rows | Later changes can hide a loss | Also check history, one entry per position |
| Skips the control | You can't tell a crash bug from an everyday bug | Run with no crash first |

**Polling fails at the control.** Suppose an `updated_at` poller has copied order 2, and the order is then hard-deleted. No row remains for the next poll to find, so the sink keeps a ghost row. No crash is needed, and restarting doesn't fix it.

#### What this matrix doesn't cover

- **A second crash during recovery.** Add drills that arm one crash, then another on the restart.
- **The source forgetting your confirmation.** PostgreSQL documents that a slot can return to an earlier position after a server crash and resend changes. Drill this by setting the slot back and restarting.
- **Effects outside the database.** A sent email can't be rolled back, so count sends as their own invariant.
- **Power loss, disk damage, network failure or parallel workers.** Killing one single-threaded process tests none of these.

#### Crashes plus schema changes

A restart can replay old records with new code, which needs **backward compatibility**. Rolling back after a bad deploy can make old code read new records, which needs **forward compatibility**.

A **schema registry** (a service that stores schema versions) can reject an incompatible version before it is published. That check can't prove your sink *keeps* every field. Put mixed old and new records in the drill log, and compare every column you promise to deliver.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: two programs, four writes  
> A **relay** reads each change from a replication slot, then:
>
> - R1: appends it to a topic
> - R2: confirms the slot
>
> A **consumer** reads the topic, then:
>
> - C1: in one sink transaction, upserts or deletes the order and appends to the raw change table
> - C2: commits its offset back to the topic system
>
> The raw change table has no unique constraint.
>
> 1. What happens after a kill between R1 and R2? Between C1 and C2?
> 2. Which invariant fails, and how do you fix it?
> 3. Which two reorderings would lose data?
> 4. What can you check *before* restarting?

> [!check]- Answer & Why
>
> 1. **R1 to R2:** the slot resends, so the topic holds the same change at two different offsets. **C1 to C2:** the consumer reads the same offset again and reapplies it.
> 2. **Uniqueness** fails in the raw change table in both cases. Put a unique constraint on the **source position** and ignore conflicts. A topic offset can't identify the relay's duplicate, because the two copies have different offsets. The order upsert and delete converge after replay.
> 3. **R2 before R1** can confirm a change that never reaches the topic. **C2 before C1** can skip a change that never reaches the sink.
> 4. Check that the confirmed position never exceeds the highest position up to which *every* change is in the topic. Check likewise that the committed offset never passes data missing from the sink. A later restart might hide neither violation, so catch them at the crash itself.
>
> If the relay confirms in batches, a whole batch can be resent. Old changes may then temporarily overwrite newer values, so a position-guarded apply (with tombstones for deletes) is needed if readers must never see values go backwards.

> [!question] Transfer: a backfill after silent schema drift  
> The source added an optional `channel` field partway through the log. The sink code silently ignored it, but the raw change table kept each complete record.
>
> You write a **backfill** (a one-off job that reprocesses old data to repair the sink). In batches, it:
>
> 1. reads raw changes in position order
> 2. rewrites orders, including `channel`
> 3. sets `loaded_at = now()`
> 4. saves its cursor in a separate commit
>
> Live CDC keeps running. Design the crash drill and find the risks in this job.

> [!check]- Answer & Why  
> **The drill.** Kill between the batch write and the cursor save, for every batch. Also kill inside the batch transaction. Script a live update and a live delete between batches. After restart, compare all keys and columns with both an uninterrupted run and the source-based answer key. Use the same scripted live changes in each run.
>
> **The risks:**
>
> - **`now()` differs between runs.** The backfill isn't deterministic (same input, same output). Derive the value from stored source metadata, or keep it out of the data being rebuilt.
> - **Old changes can overwrite newer live values or recreate deleted orders.** Store each row's source position, and keep tombstones. Accept an incoming change only if its position is greater than *or equal to* the stored one. Equality lets the same change fill in the missing `channel`.
> - **Records from before the schema change have no `channel`.** The new reader needs a default such as `"unknown"`. Don't guess a real channel.
> - **A crash before the cursor save repeats a batch.** With the guard and deterministic values, the repeat is safe.
>
> **The trap:** adding an optional field with a default can pass a compatibility check while the sink still throws the value away. A test comparing only old columns would also pass.

### Retention Anchors

**Decision triggers**

- Two separate durable writes → there is a gap, so put a crash point in it.
- A new write, sink or side effect → add a matrix row and rerun everything.
- A schema change or backfill → drill with old and new records mixed.

**Invariants**

- Acknowledged progress never gets ahead of durably stored data.
- Every source change is represented, and its effect counts once.
- After restart and completion, sink content equals source content.
- The same inputs give the same backfill result, with or without crashes.

**Error traps**

- "It restarted cleanly." That says nothing about missing data.
- "The tests pass." Did any test stop between writes?
- "The row counts match." Do the values?
- "I killed it once." Which gap, and which change?

**One line to remember:** list the writes, kill in every gap, restart, and compare content.
