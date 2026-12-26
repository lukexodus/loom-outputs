## Build a Tiny Partitioned Log

### Advance Organizer

**The incident.** A payments table holds 8 payments totalling **1,950**. Change data capture (CDC) sends each one into a log, and a consumer copies them into a revenue file. The consumer crashes and someone restarts it. The dashboard now says **2,350**. Nothing raised an error.

**Goal.** Build a log made of ordinary files, stop a consumer midway, restart it, and predict exactly which records repeat.

**What you already have**

- **A durable partitioned log:** records are kept on disk in several independent ordered lists (partitions), and each record has a numbered position (offset).
- **Deterministic identity:** the same source change always gets the same event ID, even when it is sent twice.
- **Running a script:** you can run a Python file from a terminal and pass it words after its name.

**When this procedure applies.** Use it whenever a program reads from a log, writes somewhere else, and must survive being stopped at any moment.

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| Append and read by offset | Add records only at the end, and read from any numbered position |
| Hash partitioning | A calculation on the key picks the partition |
| Committed consumer offset | A saved note saying "start here next time" |

> [!question] Entry Prediction  
> Partition `p0` holds, in order, payments 501, 503, 505, 506, 508. Partition `p1` holds 502, 504, 507.
>
> The consumer reads all of `p0`, then all of `p1`. It saves its progress after every **2** records. It dies immediately after writing its **3rd** record to the revenue file.
>
> After a restart, which payments get written a second time?

> [!check]- Answer & Why  
> **Only 505.** Progress was saved after 501 and 503. Payment 505 reached the revenue file, but the program died before recording that fact. On restart, the consumer only knows what was saved, so it reads 505 again.
>
> If you answered "none", you assumed that doing the work and recording it happen together. They are two separate writes.

### Conceptual Why: Four Rules

**1. Append only; the offset is the line number.** Each partition is a text file with one JSON record per line (the "JSON Lines" format). The first line is offset 0. Existing lines are never edited, so an offset keeps pointing at the same record.

**2. Hash the key to choose a partition.** Turn the key into a large number with a hash function, then take the remainder after dividing by the partition count $N$:

$$
\text{partition} = \text{hash(key)} \bmod N
$$

With the same key and the same $N$, you get the same partition, so changes to one order stay in order.

**3. The committed offset is the *next* record to read.** After finishing offsets 0 and 1, you save `2`. This is a convention, and Kafka uses the same one.

**4. Work first, then commit.** This is "persist, then acknowledge" again. A crash between the two steps causes a repeat. The opposite order would cause a loss.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant L as Partition p0
    participant S as Revenue file
    participant O as Offsets file
    C->>L: read from offset 0
    C->>S: write 501
    C->>S: write 503
    C->>O: commit p0 = 2
    C->>S: write 505
    Note over C: crash before the next commit
    C->>O: after restart, load p0
    O-->>C: 2
    C->>L: read from offset 2
    C->>S: write 505 again
```

### Worked Example: The Code

Save this as `tinylog.py`. The `produce` command **deletes and recreates** the `tinylog_data` folder, so each experiment starts clean.

```python
import hashlib, json, os, shutil, sys

ROOT = "tinylog_data"
OFFSETS = os.path.join(ROOT, "offsets.json")
SINK = os.path.join(ROOT, "sink.jsonl")
N_PARTITIONS = 2
COMMIT_EVERY = 2

# (log sequence number, order id, amount paid)
PAYMENTS = [(501, "order-103", 500), (502, "order-101", 200),
            (503, "order-105", 300), (504, "order-102", 150),
            (505, "order-107", 400), (506, "order-103", 50),
            (507, "order-104", 250), (508, "order-109", 100)]

def partition_for(key, n):
    digest = hashlib.sha256(key.encode("utf-8")).digest()
    return int.from_bytes(digest[:8], "big") % n   # bytes -> number -> remainder

def log_path(p):
    return os.path.join(ROOT, f"partition-{p}.jsonl")

def read_from(p, start):
    if not os.path.exists(log_path(p)):
        return
    with open(log_path(p), encoding="utf-8") as f:
        for offset, line in enumerate(f):          # line number = offset
            if not line.endswith("\n"):
                break                              # half-written: not a record
            if offset >= start:
                yield offset, json.loads(line)     # hand back one at a time

def append_line(path, value):
    with open(path, "a", encoding="utf-8") as f:   # "a" = add at the end
        f.write(json.dumps(value) + "\n")
        f.flush()                                  # Python -> operating system
        os.fsync(f.fileno())                       # operating system -> disk

def append(event):
    p = partition_for(event["key"], N_PARTITIONS)
    offset = sum(1 for _ in read_from(p, 0))       # count existing records
    append_line(log_path(p), event)
    return p, offset

def load_json(path):
    if not os.path.exists(path):
        return {}
    with open(path, encoding="utf-8") as f:
        return json.load(f)

def save_json(path, value):
    with open(path + ".tmp", "w", encoding="utf-8") as f:
        json.dump(value, f)
        f.flush()
        os.fsync(f.fileno())
    os.replace(path + ".tmp", path)                # atomic publish

def write_sink(event):
    append_line(SINK, {"event_id": event["event_id"], "amount": event["amount"]})

def revenue():
    with open(SINK, encoding="utf-8") as f:
        return sum(json.loads(line)["amount"] for line in f)

def produce():
    shutil.rmtree(ROOT, ignore_errors=True)
    os.makedirs(ROOT)
    for lsn, key, amount in PAYMENTS:
        event = {"event_id": f"orders-db:{lsn}", "key": key, "amount": amount}
        p, offset = append(event)
        print(f"{event['event_id']} {key} -> p{p} offset {offset}")

def consume(crash_after=None):
    committed = load_json(OFFSETS)
    handled = 0
    for p in range(N_PARTITIONS):
        next_offset = committed.get(str(p), 0)     # JSON keys are strings
        uncommitted = 0
        for offset, event in read_from(p, next_offset):
            write_sink(event)                      # 1. do the work
            print(f"p{p} offset {offset} {event['event_id']}", flush=True)
            handled += 1
            if handled == crash_after:
                os._exit(1)                        # stop dead: no cleanup
            next_offset = offset + 1
            uncommitted += 1
            if uncommitted == COMMIT_EVERY:
                committed[str(p)] = next_offset    # 2. then record progress
                save_json(OFFSETS, committed)
                uncommitted = 0
        committed[str(p)] = next_offset            # end of this partition
        save_json(OFFSETS, committed)
    print("committed =", committed, "revenue =", revenue())

if __name__ == "__main__":
    if sys.argv[1] == "produce":
        produce()
    else:
        consume(int(sys.argv[2]) if len(sys.argv) > 2 else None)
```

### Worked Example: Why Each Choice

| Line | Reason |
| --- | --- |
| `hashlib.sha256` | Python's built-in `hash()` of a string normally changes between runs, so a key could move after a restart |
| `flush` then `fsync` | Asks for the record to reach disk before the program moves on |
| `os.replace` | A reader sees the old offsets file or the new one, never half of each |
| `os._exit(1)` | Ends the program at once, standing in for a crash |
| `event_id` from the log sequence number | The identity comes from the source change, so it survives a resend |

### Worked Example: Run It

```plaintext
python3 tinylog.py produce
python3 tinylog.py consume 3     (dies after the 3rd write)
python3 tinylog.py consume       (restart)
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="100%" role="img" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>(svg_diagram) Two partitions at the moment of the crash</title>  
<text x="10" y="20" font-weight="bold">(svg_diagram) State at the crash, after the 3rd write</text>  
<text x="10" y="77">p0</text>  
<text x="10" y="177">p1</text>  
<rect x="50" y="50" width="92" height="44" rx="6" fill="`#2e9e5b`" fill-opacity="0.35" stroke="currentColor" />  
<text x="96" y="77" text-anchor="middle">0: 501</text>  
<rect x="150" y="50" width="92" height="44" rx="6" fill="`#2e9e5b`" fill-opacity="0.35" stroke="currentColor" />  
<text x="196" y="77" text-anchor="middle">1: 503</text>  
<rect x="250" y="50" width="92" height="44" rx="6" fill="`#e08a00`" fill-opacity="0.45" stroke="currentColor" />  
<text x="296" y="77" text-anchor="middle">2: 505</text>  
<rect x="350" y="50" width="92" height="44" rx="6" fill="none" stroke="currentColor" />  
<text x="396" y="77" text-anchor="middle">3: 506</text>  
<rect x="450" y="50" width="92" height="44" rx="6" fill="none" stroke="currentColor" />  
<text x="496" y="77" text-anchor="middle">4: 508</text>  
<rect x="50" y="150" width="92" height="44" rx="6" fill="none" stroke="currentColor" />  
<text x="96" y="177" text-anchor="middle">0: 502</text>  
<rect x="150" y="150" width="92" height="44" rx="6" fill="none" stroke="currentColor" />  
<text x="196" y="177" text-anchor="middle">1: 504</text>  
<rect x="250" y="150" width="92" height="44" rx="6" fill="none" stroke="currentColor" />  
<text x="296" y="177" text-anchor="middle">2: 507</text>  
<line x1="246" y1="40" x2="246" y2="106" stroke="currentColor" stroke-width="3" stroke-dasharray="5 3" />  
<text x="246" y="122" text-anchor="middle">committed p0 = 2</text>  
<line x1="46" y1="140" x2="46" y2="206" stroke="currentColor" stroke-width="3" stroke-dasharray="5 3" />  
<text x="40" y="222">no commit for p1, so it starts at 0</text>  
<text x="10" y="244" font-size="12">green: written and committed · orange: written, not committed · blank: not yet read</text>  
</svg>

| Run | Records written | Offsets file afterwards |
| --- | --- | --- |
| First (dies) | 501, 503, **505** | `{"0": 2}` |
| Restart | **505**, 506, 508, 502, 504, 507 | `{"0": 5, "1": 3}` |

Payment 505 (400) appears twice, so revenue is $1950 + 400 = 2350$. That is the incident.

**Prediction rule:** for each partition, the repeats run from the committed offset up to the last record whose work finished.

Notice also that 506 was written before 502. Order is kept **within** a partition, not across partitions.

### Faded Example

**Part A.** Run `produce` again, then `consume 7`, then `consume`. Before running, predict:

1. The offsets file after the crash
2. The records that repeat
3. The final revenue

> [!question] Faded step 1: trace the crash  
> Count the writes through `p0` first, and remember the commit at the end of each partition.

> [!check]- Answer & Why
>
> 1. `{"0": 5}`. All five `p0` records were written and committed, including the end-of-partition commit. Nothing was committed for `p1`.
> 2. **502 and 504.** They were the 6th and 7th writes. The crash came just before the commit that would have covered them.
> 3. $1950 + 200 + 150 = 2300$.
>
> `p0` does not repeat because each partition has its own committed offset.

**Part B.** Now make the sink idempotent, so that writing the same event twice has the same effect as writing it once. Fill the blanks and replace `write_sink` and `revenue` with your versions.

```python
SINK_TABLE = os.path.join(ROOT, "sink_table.json")

def write_sink(event):
    table = load_json(SINK_TABLE)
    table[__________] = __________
    save_json(SINK_TABLE, table)

def revenue():
    return sum(__________)
```

> [!question] Faded step 2: choose the key and the value  
> Which value stays the same when a record is delivered again?

> [!check]- Answer & Why
>
> 
>
```python
table[event["event_id"]] = event["amount"]
# and in revenue():
return sum(load_json(SINK_TABLE).values())
```
>
> This is **assignment, not increment**. A repeat overwrites an entry with the same value. Revenue stays 1,950 wherever the crash happens between writes 1 and 8.
>
> The order ID would be the wrong key: order-103 has two real payments (500 and 50), and one would overwrite the other.
>
> The records are still **delivered** twice. Only the **result** is counted once. At-least-once delivery plus an idempotent sink gives effectively-once processing.

### Committing Offsets Is Not Exactly-Once

A committed offset is only a bookmark. It cannot know whether the work after the last bookmark happened.

Saving more often shrinks the repeat window but does not close it. With `COMMIT_EVERY = 1`, a crash between the write and the commit still repeats one record.

You have two sound options:

| Option | How it works |
| --- | --- |
| Idempotent sink | Repeats arrive and change nothing (Part B) |
| Atomic data-and-cursor commit | Result and offset are saved in **one** transaction, so both happen or neither does |

For a database sink, the second option means storing the offsets in a table in that same database, updating both before one `COMMIT`, and reading the offsets from there on restart.

### Boundary Conditions & Failure Modes

#### Changing the partition count moves keys

It is tempting to think that old keys stay where they were after you add a partition. Here is what this code's hash gives:

| Key | $N = 2$ | $N = 3$ |
| --- | --- | --- |
| order-101 | p1 | p0 |
| order-103 | p0 | p2 |
| order-104 | p1 | p2 |
| order-107 | p0 | p0 |

Records **already written do not move**. **New** records use the new $N$. So order-103 can have its old payments in `p0` and its next one in `p2`, and nothing guarantees which the consumer handles first. Kafka behaves the same way when partitions are added: existing data is not redistributed.

For a latest-state table, a position-guarded apply still rejects an older change that arrives after a newer one. Plan the partition count early, or finish consuming the old records before new ones are produced under the new count.

#### Other ways it breaks

| Situation | What happens |
| --- | --- |
| Commit before the work | A crash skips records: at-most-once, silent loss |
| Sink sends an email | A repeat sends it again; a table keyed by event ID does not undo an email |
| Producer retries an append | One `event_id` gets **two offsets**, so deduplicate by event ID, not offset |
| Producer renames `amount` | The consumer fails at that record on every restart, and may rewrite earlier uncommitted records each time |
| Crash during an append | The reader skips the half line, but the next append would join onto it |
| Two programs append at once | Both may report the same offset; this toy allows one writer only |

Production logs handle damaged writes and concurrent producers for you. They do not make your sink idempotent just because you commit offsets.

**Row counts are weak evidence.** One duplicated payment plus one missing payment still gives 8 rows. Compare sets of event IDs, then amounts.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> There are 3 partitions. The consumer reads `p0`, then `p1`, then `p2`. It commits every **3** records and at the end of each partition. The original append-only sink is used.
>
| Partition | Records in offset order, as ID (amount) |
| --- | --- |
| p0 | 601 (100), 604 (400), 606 (600), 608 (800) |
| p1 | 602 (200), 605 (500) |
| p2 | 603 (300), 607 (700) |
>
> It dies immediately after the **6th** write and is restarted once. Give: (a) the offsets file after the crash, (b) the repeated records, (c) the final revenue, (d) the revenue with the idempotent sink.

> [!check]- Answer & Why  
> **(a)** `{"0": 4}`. `p0` commits 3 after its third record, then 4 at the end. `p1` has committed nothing.
>
> **(b)** **602 and 605.** They are the 5th and 6th writes. The crash happens before the end-of-partition commit for `p1`.
>
> **(c)** The true total is 3,600. The repeats add $200 + 500 = 700$, giving **4,300**.
>
> **(d)** **3,600.** Each repeat assigns the same amount to the same event ID.

> [!question] Transfer: an ML feature pipeline  
> A model uses the feature "lifetime spend per customer". A teammate proposes:
>
> 1. Read 100 records, commit the offset, then process them.
> 2. For each record, run `spend[customer] += amount` in the feature store.
> 3. Skip duplicates by remembering each (partition, offset) pair.
> 4. When traffic grows, go from 2 partitions to 4 while everything keeps running.
>
> Find the flaw in each step and propose a repair.

> [!check]- Answer & Why
>
> 1. **Loss.** A crash after the commit skips the unprocessed records. Commit after the results are saved.
> 2. **Not replay safe.** Once you commit afterwards, a repeat adds the amount again. In one transaction, insert the `event_id` into a deduplication ledger with a unique constraint, and increase `spend` only if that insert added a row.
> 3. **Misses producer retries.** The same event at two offsets looks like two events. Use the deterministic event ID.
> 4. **Splits a key's history.** A customer's later records may go to a different partition from earlier ones. Addition gives the same total in either order, but a feature such as "latest address" could be overwritten by an older value. Guard by source position, or finish the old records first.

### Retention Anchors

**Decision triggers**

- "The consumer restarted" → ask what was committed, partition by partition.
- "We commit offsets, so it is exactly-once" → ask what happens between the sink write and the commit.
- "Let's add partitions" → ask which keys move and whether their order matters.

**Invariants**

- An offset identifies a **place** in one partition. An event ID identifies a **change**.
- Committed offset = next record to read.
- Same key and same partition count → same partition.
- Work, then commit. The gap means repeats, so the sink must tolerate them.

**Common traps**

- Saving the last processed offset but treating it as the next one, which repeats a record on every restart.
- Using Python's built-in `hash()` on string keys.
- Using a business key as the event identity.
