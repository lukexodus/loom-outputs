## Rebuild a Table by Replaying Changes

### Advance Organizer

**The incident.** A finance dashboard reports total order revenue of 800. The source database says 350. Both the source table and the analytics copy hold exactly 2 rows, so the nightly row-count check passed. No job crashed and no error was logged. The copy was built from a list of changes, and something went wrong while applying that list.

**Goal.** Write a function that takes a known starting table and an ordered list of inserts, updates and deletes, and returns the current table. Then predict the damage when an entry is skipped or applied out of order.

**Refreshers.**

- **ch03.it01:** The write-ahead log is the file where the database records each change before updating its table files, and a log sequence number (LSN) marks an entry's position in that log.
- **ch00.it06:** A function takes inputs and returns a value, and `raise` stops it with an error when an input cannot be handled safely.
- **ch02.it06:** A version guard rejects an older value for a key, and a tombstone remembers a delete so that a late event cannot bring the row back.

**When this applies.** Use it when you have a complete, ordered record of committed changes and need to build or rebuild a copy of a table.

**Two new ideas.**

- **Log replay** means applying recorded changes one at a time, in order, to produce a **state** (what the table contains at one particular moment).
- **Table-stream duality** means a table can be built from its stream of changes, and recording each new change to a table extends that stream. A **stream** is a sequence of entries that can keep growing.

**Simplification used in this unit.** Our log is a tidy notebook. Each entry is one committed row change, each has its own LSN, and LSNs increase in the order the changes must be applied. Real database logs are lower-level and messier, including in how changes from simultaneous transactions are arranged.

> [!question] Entry Prediction  
> This table is known to be correct up to LSN 100:
>
> `{1: {"status": "new", "amount": 200}}`
>
> These entries follow it:
>
| LSN | Action | Key | Values |
| --- | --- | --- | --- |
| 101 | insert | 2 | status = new, amount = 500 |
| 104 | update | 1 | status = paid |
| 109 | update | 2 | amount = 50 |
| 112 | insert | 3 | status = new, amount = 300 |
| 117 | delete | 1 |  |
| 120 | update | 2 | status = paid |
>
> 1. A teammate says, "Only the latest entries matter." What happens if you apply just 117 and 120 to an empty table?
> 2. You start correctly but lose entry 109. What are the final row count and total amount?

> [!check]- Answer & Why
>
> 1. Both entries refer to rows that the empty table does not have. A strict program stops with an error. A careless one might ignore the delete and create order 2 with only `status = paid`. Order 3 is missing entirely, because its only entry was not applied.
> 2. You get **2 rows and a total of 800** (500 + 300). The correct result is 2 rows and a total of 350 (50 + 300). The row count matches while the money is wrong.

### Conceptual Why + Worked Example

#### Why replay works

A committed insert, update or delete changes a table in a definite way. If you begin with the same table and make the same changes in the same order, you finish with the same table.

That gives three requirements:

1. **A correct starting table**, labeled with the LSN it is correct up to.
2. **Every later entry**, with none missing.
3. **The correct order**, from lower LSN to higher.

Each action has one rule. An impossible action is evidence of a broken input, so the function stops.

| Action | Entry carries | Rule | Stop if |
| --- | --- | --- | --- |
| insert | key and full row | add the row | key already exists |
| update | key and new values of changed columns | overwrite those columns | key is missing |
| delete | key | remove the row | key is missing |

An update says "amount is now 50", not "subtract 450". It records an assignment, so the result does not depend on doing arithmetic exactly once.

This also connects to the ch01.it05 incident. Polling `updated_at` cannot find a hard-deleted row, because no row remains to be returned. A change log contains an explicit delete entry. The copy removes the row only if that entry is delivered and applied.

#### Trace it by hand

| After LSN | Order 1 (status, amount) | Order 2 | Order 3 | Why |
| --- | --- | --- | --- | --- |
| 100 | new, 200 | — | — | starting table |
| 101 | new, 200 | new, 500 | — | add order 2 |
| 104 | paid, 200 | new, 500 | — | change only status |
| 109 | paid, 200 | new, 50 | — | change only amount |
| 112 | paid, 200 | new, 50 | new, 300 | add order 3 |
| 117 | — | new, 50 | new, 300 | remove order 1 |
| 120 | — | paid, 50 | new, 300 | keep amount, change status |

The LSNs jump from 101 to 104 to 109. LSNs promise **order**, not consecutive counting, so a jump does not show that an entry is missing.

#### Turn the rules into code

Save this as `replay.py` and run it with `python replay.py`.

```python
def replay(start_table, start_lsn, log):
    """Return (new_table, last_applied_lsn)."""
    # Copy every row, so the starting table is never changed.
    table = {}
    for key in start_table:
        table[key] = dict(start_table[key])

    last_lsn = start_lsn
    for entry in log:
        lsn = entry["lsn"]
        if lsn <= start_lsn:
            continue  # already included in the starting table
        if lsn <= last_lsn:
            # f"...{lsn}" places the variable's value inside the text
            raise ValueError(f"repeated or out of order at LSN {lsn}")

        key = entry["key"]
        action = entry["action"]

        if action == "insert":
            if key in table:
                raise ValueError(f"LSN {lsn}: key {key} already exists")
            table[key] = dict(entry["values"])
        elif action == "update":
            if key not in table:
                raise ValueError(f"LSN {lsn}: key {key} is missing")
            table[key].update(entry["values"])  # overwrite named columns only
        elif action == "delete":
            if key not in table:
                raise ValueError(f"LSN {lsn}: key {key} is missing")
            del table[key]
        else:
            raise ValueError(f"LSN {lsn}: unknown action {action}")

        last_lsn = lsn

    return table, last_lsn

start = {1: {"status": "new", "amount": 200}}
log = [
    {"lsn": 101, "action": "insert", "key": 2,
     "values": {"status": "new", "amount": 500}},
    {"lsn": 104, "action": "update", "key": 1, "values": {"status": "paid"}},
    {"lsn": 109, "action": "update", "key": 2, "values": {"amount": 50}},
    {"lsn": 112, "action": "insert", "key": 3,
     "values": {"status": "new", "amount": 300}},
    {"lsn": 117, "action": "delete", "key": 1},
    {"lsn": 120, "action": "update", "key": 2, "values": {"status": "paid"}},
]

table, last_lsn = replay(start, 100, log)
print(table, last_lsn)
```

**Output**

```text
{2: {'status': 'paid', 'amount': 50}, 3: {'status': 'new', 'amount': 300}} 120
```

Because the function works on a copy, calling it again with the same inputs gives the same answer. A failure halfway through leaves `start` untouched.

#### Table-stream duality

```mermaid
flowchart LR
    S["Starting table<br/>correct up to LSN 100"] --> R["Replay in LSN order"]
    L["Stream of changes<br/>101, 104, 109, ..."] --> R
    R --> T["Table as of LSN 120"]
    T -->|"record each later change"| L
```

The two directions do not mean the two forms hold the same information. The final table cannot tell you that order 1 once existed, or that order 2 once had amount 500. Those intermediate states have collapsed. Keep the change history if a consumer, such as an ML feature counting status changes, needs it.

#### Predict damage: follow the key

To predict the effect of a skipped entry, look for **later entries with the same key**.

| Skipped entry | What happens later | Result |
| --- | --- | --- |
| 101, insert 2 | 109 updates a missing row | **loud:** error |
| 104, update 1 | 117 deletes order 1 anyway | final table unaffected |
| 109, amount of 2 | amount is never written again | **silent:** wrong amount |
| 112, insert 3 | nothing touches order 3 | **silent:** missing row |
| 117, delete 1 | nothing touches order 1 | **silent:** ghost row |
| 120, status of 2 | status is never written again | **silent:** wrong status |

Of the four silent failures, only the missing row and the ghost row change the row count. **A row count cannot establish that values are correct.** Compare keys and column values, or meaningful totals, against the source at the same LSN. A matching total alone can also hide errors that cancel out.

### Faded Example

A product table is correct up to LSN 500:

`{"A": {"price": 40, "stock": 10}}`

| LSN | Action | Key | Values |
| --- | --- | --- | --- |
| 503 | insert | B | price = 15, stock = 0 |
| 507 | update | A | price = 45 |
| 511 | update | B | stock = 25 |
| 514 | delete | A |  |
| 520 | insert | A | price = 60, stock = 5 |
| 526 | update | B | price = 12 |

> [!question] Part 1: Complete the trace
>
| After LSN | A (price, stock) | B (price, stock) |
| --- | --- | --- |
| 500 | 40, 10 | — |
| 503 | 40, 10 | 15, 0 |
| 507 | 45, 10 | 15, 0 |
| 511 | ? | ? |
| 514 | ? | ? |
| 520 | ? | ? |
| 526 | ? | ? |

> [!check]- Answer & Why
>
| After LSN | A | B | Why |
| --- | --- | --- | --- |
| 511 | 45, 10 | 15, 25 | only B's stock changes |
| 514 | — | 15, 25 | A is removed |
| 520 | 60, 5 | 15, 25 | A is added as a new row |
| 526 | 60, 5 | 12, 25 | B keeps its stock |

> [!question] Part 2: Fill the five blanks
>
> 
>
```python
def apply_entry(table, entry):
    key = entry["key"]
    if entry["action"] == "insert":
        if ____1____:
            raise ValueError("key already exists")
        table[key] = ____2____
    elif entry["action"] == "update":
        if key not in table:
            raise ValueError("key is missing")
        ____3____
    elif entry["action"] == "delete":
        if key not in table:
            raise ValueError("key is missing")
        ____4____
    else:
        ____5____
```

> [!check]- Answer & Why
>
> 1. `key in table`: inserting over a row would hide a broken history.
> 2. `dict(entry["values"])`: a copy prevents later updates from altering the log entry.
> 3. `table[key].update(entry["values"])`: replacing the whole row would erase unchanged columns.
> 4. `del table[key]`: the row must no longer exist.
> 5. `raise ValueError("unknown action")`: silently ignoring an entry is another way to skip it.

> [!question] Part 3: Predict the damage  
> Using the strict replay function, what happens if you skip only (a) 514, (b) 507, or (c) 511?

> [!check]- Answer & Why
>
> - **(a)** LSN 520 raises an error, because it inserts A while A still exists.
> - **(b)** The final table is correct. The later delete and insert replace A completely. The table was still wrong from LSN 507 until the delete.
> - **(c)** B finishes with stock 0 instead of 25. Entry 526 writes only price, so it does not repair stock. The row count still matches.

### Boundary Conditions & Failure Modes

#### Wrong starting point

Replay cannot begin at an arbitrary place with an arbitrary table. If the table's label is **later** than what the table really contains, the function skips entries that were never applied. Store a table and its LSN together.

"Keep only the last entry for each key" also fails here. The last entry for order 2 is only `status = paid`, which does not contain its amount. Rows that did not change recently still have to come from the starting table.

#### Wrong order

Two updates to the same column, applied backwards, leave the older value. A delete and a later insert, applied backwards by a forgiving program, can remove the new row.

Do not sort by `updated_at`. That timestamp may be assigned before commit, so it need not match commit visibility order. For daily reporting, apply changes in log order, then group rows by the business event time (for example, when the order was placed).

A version guard from ch02.it06 can reject an older value that arrives late. It cannot reconstruct an entry that never arrived.

#### Crashes and duplicate delivery

A production sink must save the resulting table changes and `last_applied_lsn` in **one atomic transaction**. On restart, it resumes after that saved LSN.

- If the commit succeeded, resent entries at or before the saved LSN are skipped.
- If the commit failed, both the data and the saved position remain old, so the work can be retried.

Delivery may still happen more than once. The sink's replay-safe behavior is what gives an effectively-once result. Our function stops on a repeat **within one list**, because it does not verify whether the repeated entry is harmless or the list is scrambled.

#### Schema drift

Suppose the source renames `amount` to `amount_cents`, and an update carries `{"amount_cents": 7500}`. Our function accepts it, adds a new column and leaves the old `amount` unchanged. A dashboard can keep reading stale money without any error.

Add a data contract that checks column names, types, required values and units before applying each entry. Stop on an unapproved change. An added optional column needs a documented reader default, and that default must be truthful for older rows. A rename needs an explicit compatibility plan.

For a repeatable backfill, keep the starting table, entries, stopping LSN, transformation code and schema defaults fixed. Build into a separate table, validate it, then publish atomically.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Starting table, correct up to LSN 40: `{7: {"tier": "basic", "credit": 100}}`
>
| LSN | Action | Key | Values |
| --- | --- | --- | --- |
| 42 | update | 7 | credit = 80 |
| 45 | insert | 8 | tier = basic, credit = 50 |
| 49 | update | 7 | tier = gold |
| 53 | update | 8 | credit = 90 |
| 58 | update | 7 | credit = 200 |
| 61 | delete | 8 |  |
>
> 1. What is the final table?
> 2. What is the effect of skipping only 42?
> 3. What is the effect of skipping only 58?
> 4. Entries 53 and 58 swap places. What is the final table in a program without an order check, and what does `replay` do?
> 5. Entry 61 is applied before 53 by a program whose update creates a row when the key is missing. What goes wrong?

> [!check]- Answer & Why
>
> 1. `{7: {"tier": "gold", "credit": 200}}`.
> 2. The final table is correct, because 58 overwrites credit. Intermediate states from 42 until 58 are wrong.
> 3. Customer 7 ends with credit 80. The row count is correct, but the value is not.
> 4. Without an order check, the final table is unchanged, because the two updates affect different keys. `replay` raises an error at 53, since 53 comes after 58 in the list. It enforces the source order even when a particular swap would be harmless to the final result.
> 5. The delete removes customer 8, then the late update recreates it as `{8: {"credit": 90}}`. This is a ghost row with no tier. Total credit becomes 290 instead of 200.

> [!question] Transfer: rebuild Monday's report  
> A ticket system's current-state copy has moved on to Thursday. You must reconstruct the table as it stood at the end of Monday. You have a correct Sunday table labeled LSN 900, the complete log after it, and know that Monday's final change is LSN 1450.
>
> How would you do this without disturbing the current table? Why is replaying only Monday's last few entries insufficient?

> [!check]- Answer & Why  
> Start from the Sunday table, apply each entry after 900 in order, and stop before any LSN greater than 1450. In `replay`, add this immediately after reading `lsn`:
>
> 
>
```python
if lsn > stop_lsn:
    break  # safe because the input log is in LSN order
```
>
> Add `stop_lsn` to the function's inputs. Write the result to a separate historical table, validate it, and publish it for the report.
>
> The last few entries lack unchanged rows and columns, along with earlier deletes. Replay from a known base preserves their effects. Working backwards from Thursday is not possible with these entries alone, because they record new values and do not record what was overwritten or deleted.

### Retention Anchors

**Key Points**

- **Core invariant:** correct starting table + every later entry + correct order = correct state at the stopping LSN.
- **To predict damage:** follow the key. Check whether a later entry overwrites the same columns, removes the row or raises an error.
- **LSN jumps are normal.** They do not reveal by themselves whether something was skipped.
- **A successful job and a matching row count do not prove correct data.**
- **Save data and position together** so that retries resume safely.

**Common error traps**

| If you hear | Ask |
| --- | --- |
| "Just replay the recent entries." | Onto which table, correct up to which LSN? |
| "No errors, so nothing was skipped." | Could the missing change have been silent? |
| "Sort by timestamp." | Does that match commit order? |
| "Delivery is exactly once." | What happens at the sink if an entry arrives again? |

**Next Steps**

Type and run `replay.py`. Remove one entry at a time, predict the result before running it, and then compare. Revisit ch01.it05 for deleted-row drift and ch02.it06 for version guards. The next unit, ch03.it03, shows how a real database's log records become readable row changes like the notebook entries used here.

<append_marker_placeholder/>
