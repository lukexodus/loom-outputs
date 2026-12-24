## Bytes on Disk: Serialization, Appends, and Durability

**Refresher (ch00.it01):** a record can be a Python dictionary, and a loop with an accumulator can build a result from many records one at a time.

### Advance Organizer

The records you have looped over so far lived in **memory** (RAM), which is fast but erased when the power goes off. A data pipeline needs records that outlive the program, so it puts them in a **file**, a named sequence of bytes kept on a **disk** (a hard drive or SSD), which keeps data without power.

A **byte** is a number from 0 to 255, and it is all a file can hold.

This matters throughout data engineering. Kafka, a system for moving streams of records, stores them by adding to the end of files. Apache Iceberg, a way of organising data files into tables, adds new files instead of editing old data files.

This unit answers one question: **given a short file writer and a crash point, which records can you read afterwards?**

Assumptions unless stated otherwise:

- Linux and Python 3.
- The file already exists, is empty, and its name is safely on disk.
- The records are tiny.

> [!question] Entry Prediction
>
> 
>
```python
f = open("orders.jsonl", "ab")   # "a" = add at the end, "b" = we hand it bytes
f.write(b'{"id": 1, "amount": 40}\n')
# f.write has returned. The program carries on with other work.
# One second later, someone pulls the power cable.
```
>
> When the machine restarts, is order 1 in the file?
>
> **A.** Yes, because `write` returned. **B.** No. **C.** It could be either.
>
> Choose one and give your reason before opening the answer.

> [!check]- Answer & Why  
> **B.** The record is tiny and nothing has pushed it onward, so it was still sitting in your program's own memory. Cutting the power erased it. `write` returning means "I have taken your bytes", not "they are on disk". The rest of this unit shows where they went.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Turn a record into bytes

A dictionary is a structure in memory. A file cannot hold it directly. **Serialization** is converting a value into a sequence of bytes that can be stored and later read back.

```python
import json
record = {"id": 1, "amount": 40}
text = json.dumps(record) + "\n"   # dictionary -> text, plus a newline
data = text.encode("utf-8")        # text -> bytes
```

- **JSON** is a common text format for records.
- **UTF-8** is a rule for turning text characters into bytes.
- `\n` is the **newline** character. It marks where a record ends.

`data` is 24 bytes long. One JSON record per line is called **JSON Lines** (`.jsonl`). Reading it back (**deserialization**) reverses the steps.

#### Step 2: Change an amount

Order 1's amount must change from 40 to 100. An **offset** is a byte's position, counted from 0. Here are the last bytes of the line:

| Offset | 20 | 21 | 22 | 23 |
| --- | --- | --- | --- | --- |
| Before | `4` | `0` | `}` | `\n` |
| Overwrite `100` at offset 20 | `1` | `0` | `0` | `\n` |

The longer value destroyed the closing `}`. The line is now broken. In a longer file, a longer overwrite can run into the next record.

Even a same-length change is risky. Suppose a program changes `40` to `95` one byte at a time and dies between the two writes. The file now says `90`, a value that was never true, and it still looks valid.

- **In-place update:** overwrite bytes that already exist.
- **Sequential append:** add new bytes after the current end, leaving existing bytes alone.

With append, you record the change as a new line and let the reader keep the latest one per `id`:

```text
{"id": 1, "amount": 40}
{"id": 1, "amount": 100}     <- added later; this one wins
```

An unfinished append can only spoil the new material at the end. The price is that the file keeps growing and readers must work out which line is current.

#### Step 3: Follow the bytes to the disk

Your bytes pass through three places.

```mermaid
flowchart LR
    R["Record<br/>(dictionary)"] -->|"serialize"| B["Bytes<br/>(one line)"]
    B -->|"f.write"| P["1. Program buffer<br/>memory owned by your program"]
    P -->|"f.flush"| O["2. OS cache<br/>memory owned by the operating system"]
    O -->|"os.fsync"| D["3. Disk<br/>survives without power"]
```

A **buffer** or **cache** is a holding area in memory. The **operating system** (OS), such as Linux, is the software that runs the machine and talks to the disk.

- A **buffered write** (`f.write`) puts bytes in place 1.
- `f.flush()` hands them from place 1 to place 2.
- `os.fsync(...)` asks the OS to force that file's cached data to disk, and waits until this is done.

Two kinds of crash erase different places:

| Where the bytes are | **Program crash** (your program dies, the computer stays on) | **Power cut** (all memory is erased) |
| --- | --- | --- |
| 1. Program buffer | Lost | Lost |
| 2. OS cache | Survives, because the OS is still running | **Not guaranteed** |
| 3. Disk, after `fsync` succeeded | Survives | Survives |

"Not guaranteed" means exactly that. The OS writes its cache to disk on its own schedule, so after a power cut the data may be there, partly there, or missing.

#### Worked Example: crash a writer on purpose

Save this as `crash_demo.py` in an empty folder. `os._exit(1)` kills the program on the spot, without the usual tidying up, so it imitates a program crash.

```python
import json, os

def line(order_id, amount):
    record = {"id": order_id, "amount": amount}
    return (json.dumps(record) + "\n").encode("utf-8")

f = open("orders.jsonl", "ab")

f.write(line(1, 40))
f.flush()
os.fsync(f.fileno())    # fileno() is the OS's number for this open file

f.write(line(2, 25))
f.flush()

f.write(line(3, 90))

os._exit(1)             # crash point
```

**Trace it before running it.** Ask of each record: what is the furthest place it reached?

| Record | Calls after its `write` | Furthest place | Program crash here | Power cut here instead |
| --- | --- | --- | --- | --- |
| Order 1 | `flush`, `fsync` | Disk | Readable | **Guaranteed** readable |
| Order 2 | `flush` | OS cache | Readable | Not guaranteed |
| Order 3 | none | Program buffer | **Lost** | **Lost** |

Now run it:

```bash
python3 crash_demo.py
cat orders.jsonl
```

```text
{"id": 1, "amount": 40}
{"id": 2, "amount": 25}
```

Order 3 is gone, as traced. Order 2 is visible, but that does **not** show it is on disk. `cat` asks the OS for the file, and the OS can answer from its cache. This experiment cannot test a power cut.

#### The torn final line

A **torn line** is a record that was only partly written. You can create one deliberately by writing just the first 20 bytes of a line. Save as `torn_demo.py`:

```python
import json, os
f = open("orders.jsonl", "ab")
whole = (json.dumps({"id": 4, "amount": 1250}) + "\n").encode("utf-8")
f.write(whole[:20])     # only the first 20 bytes
f.flush()
os._exit(1)
```

A careful reader accepts a line only if its newline arrived. Save as `read.py`:

```python
import json

records = []
with open("orders.jsonl", "rb") as f:      # "r" = read, "b" = as bytes
    for raw in f:                          # one line at a time
        if not raw.endswith(b"\n"):        # the ending never arrived
            print("torn line, ignored:", raw)
            break
        records.append(json.loads(raw))    # bytes -> dictionary
print(records)
```

Run `python3 torn_demo.py`, then `python3 read.py`:

```text
torn line, ignored: b'{"id": 4, "amount": '
[{'id': 1, 'amount': 40}, {'id': 2, 'amount': 25}]
```

In this unit, **readable** means the whole line, newline included, is in the file.

#### Faded Example

> [!question] Complete the trace  
> `line` is the function from the worked example.
>
> 
>
```python
f.write(line(7, 10))
f.write(line(8, 20))
f.flush()
f.write(line(9, 30))
f.flush()
os.fsync(f.fileno())
f.write(line(10, 50))
f.flush()
# crash point
```
>
> Fill in the blanks.
>
| Order | Furthest place | Program crash | Power cut |
| --- | --- | --- | --- |
| 7 | Disk | Readable | Guaranteed |
| 8 | ___ | ___ | ___ |
| 9 | ___ | ___ | ___ |
| 10 | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Order | Furthest place | Program crash | Power cut |
| --- | --- | --- | --- |
| 8 | Disk | Readable | Guaranteed |
| 9 | Disk | Readable | Guaranteed |
| 10 | OS cache | Readable | Not guaranteed |
>
> One `fsync` covers everything that had already reached the OS cache for this file, so it protects 7, 8 and 9 together. It cannot protect 10, which was written after it.

#### The abstract rule

For a file that is only appended to:

$$
\text{power-cut safe} = \text{complete line written} \rightarrow \text{flushed} \rightarrow \text{fsync succeeded}
$$

The order matters, and all of it must happen **before** the cut.

For a program crash with the computer still running, the requirement is weaker: the complete line only has to have left the program buffer.

### First-Principles Mechanism & Misconceptions

#### Why are there buffers at all?

Handing data to the OS and waiting for a disk both take time. Buffers collect many small writes into fewer large ones. The benefit is speed, and the cost is a window in which data exists only in memory.

`fsync` closes that window but is slow compared with writing to memory, often taking milliseconds, depending on the disk. So a writer chooses how often to call it:

| Policy | Speed | Records at risk in a power cut |
| --- | --- | --- |
| `fsync` after every record | Slowest | The one being written |
| `fsync` after every 1,000 records | Much faster | Up to 1,000, including the one being written |
| Never `fsync` | Fastest | Any the OS has not yet written on its own |

#### Misconception 1: "Once `write()` returns, the data survives a power cut"

**Predict:** you already did, in the Entry Prediction.

**Refute:** `f.write` only places bytes in the program buffer. Even `f.flush()`, which passes them to the OS through a lower-level request also named `write`, leaves them in memory. Neither one reaches the disk for certain.

**Repair:** when you read a writer, find the last successful `flush` followed by `fsync`. Only what came before that pair is promised.

#### Misconception 2: "A JSON round trip preserves types"

A **round trip** means serializing and then deserializing.

> [!question] Predict
>
> 
>
```python
from datetime import datetime
record = {"id": 1, "paid_at": datetime(2026, 12, 24, 9, 30)}
text = json.dumps(record, default=str)   # default=str: "if stuck, use str()"
back = json.loads(text)
```
>
> What type is `back["paid_at"]`?

> [!check]- Answer & Why  
> It is `str`, the text `'2026-12-24 09:30:00'`. JSON has no date type. Without `default=str`, `json.dumps` raises `TypeError: Object of type datetime is not JSON serializable`. With it, the error disappears, but the type information is lost: nothing in the file says this text was ever a `datetime`.

**Repair:** convert explicitly in both directions. The writer and reader must agree on which fields are dates.

```python
text = json.dumps({"id": 1, "paid_at": record["paid_at"].isoformat()})
back = json.loads(text)
back["paid_at"] = datetime.fromisoformat(back["paid_at"])   # a datetime again
```

`isoformat()` produces a standard date-and-time text that `fromisoformat` can read.

#### Boundary conditions: where the model breaks

- **The disk is destroyed, or the file is deleted.** `fsync` protects against crashes and power loss only. Surviving the loss of a disk needs a copy somewhere else.
- **The file is brand new.** On Linux, `fsync` on a file does not necessarily save its *name* in the folder. A new file also needs an `fsync` on the folder.
- **macOS.** `os.fsync` alone may leave data in the drive's own internal cache. A stronger request, `fcntl.F_FULLFSYNC`, exists for this.
- **Hardware that misreports.** A drive that says data is saved when it is not breaks the promise, as can a drive that damages old bytes while writing new ones beside them.
- **`fsync` raises an error.** Then you have no promise for that data.
- **Larger output.** A full program buffer empties itself, possibly in the middle of a line. A program crash can then leave a torn line even though you never called `flush`.
- **Damage in the unsynced part.** After a power cut, it may not be a neat cut-off. There can be gaps or junk bytes. The reader above handles a missing ending, not every kind of damage.
- **Appending after a torn line.** A later writer's first record would be glued onto the fragment, making one broken line. The writers here do not handle that.

### Contrasting Cases

#### Four writers, crashing right after the last line shown

`a` is one complete line of bytes.

| Writer | Code | Program crash | Power cut |
| --- | --- | --- | --- |
| A | `write(a)`, `flush()`, `fsync` | Readable | Guaranteed |
| B | `write(a)`, `flush()` | Readable | Not guaranteed |
| C (**non-example**) | `write(a)`, `fsync` | Lost | Lost |
| D | `with open(...) as f: f.write(a)`, block has ended | Readable | Not guaranteed |

C calls `fsync` but skips `flush`. The OS cannot save bytes it has never received. D shows that closing a file flushes it but does **not** `fsync` it.

#### Loud damage versus silent damage

| Intended line | What survived | What parsing does |
| --- | --- | --- |
| `{"id": 4, "amount": 1250}\n` | `{"id": 4, "amount":` | Raises an error (loud) |
| `1250\n` (a bare number) | `12` | Returns `12` (silent and wrong) |

This is why the reader checks for the newline instead of relying only on whether parsing succeeds.

#### What a JSON round trip does to types

| You write | You read back | Same? |
| --- | --- | --- |
| `40.0` | `40.0` | Yes |
| `None` | `None` (stored as `null`) | Yes |
| `(2, 3)`, a tuple | `[2, 3]`, a list | **No** |
| `{7: "a"}`, a number as key | `{"7": "a"}`, text as key | **No** |
| a `datetime` | error, or text if you force it | **No** |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name the three places bytes pass through, the call that moves them between each pair, and which places a power cut erases.

> [!check]- Answer & Why  
> Program buffer → (`flush`) → OS cache → (`fsync`) → disk. A power cut erases the first two because both are memory. The OS may already have written some cached data to disk by itself, but you cannot count on it.

> [!question] 2. Discrimination
>
> 
>
```python
f.write(a)
os.fsync(f.fileno())
f.flush()
# power cut
```
>
> Both `flush` and `fsync` were called. Is `a` guaranteed to survive? What if it were a program crash instead?

> [!check]- Answer & Why  
> **Power cut: not guaranteed.** When `fsync` ran, `a` was still in the program buffer, so there was nothing of it to save. `flush` then moved it only as far as the OS cache.
>
> **Program crash: readable,** because `a` had left the program buffer.

> [!question] 3. Novel transfer
>
> 
>
```python
pending = 0
for reading in [11, 12, 13, 14, 15, 16, 17]:
    f.write((json.dumps({"temp": reading}) + "\n").encode("utf-8"))
    pending = pending + 1
    if pending == 3:
        f.flush()
        os.fsync(f.fileno())
        pending = 0
```
>
> (a) The power is cut just after the loop ends, before the file is closed. Which readings are guaranteed, and what happens to the rest?
>
> (b) Instead, the power is cut after the `flush` for reading 16 but before its `fsync` finishes. What can you say now?

> [!check]- Answer & Why  
> **(a)** Readings 11 to 16 are guaranteed, because the second `fsync` covered them. Reading 17 is lost: `pending` is only 1, so it never left the program buffer.
>
> **(b)** Only 11 to 13 are guaranteed. Readings 14 to 16 reached the OS cache, but the `fsync` had not finished. Any of them may be present, missing, or damaged. Reading 17 had not been written yet.

> [!question] 4. Spiral link: accumulate over what is readable  
> A file contains these bytes, and the last line has **no** newline:
>
> 
>
```text
{"id": 1, "amount": 40}
{"id": 2, "amount": 25}
{"id": 1, "amount": 95}
{"id": 3, "amount": 7
```
>
> Each later line for an `id` replaces the earlier one. What is the total current amount? Describe the loop that computes it.

> [!check]- Answer & Why  
> **120.** Skip the torn line. Loop over the other records, setting `latest[r["id"]] = r["amount"]`, which leaves `{1: 95, 2: 25}`. Then add those values with an accumulator: $95 + 25 = 120$.
>
> Adding every complete line gives 160, which counts order 1 twice. Appending keeps history, so the reader must decide what is current.

> [!question] 5. Find the danger  
> A file holds 500 balances safely on disk. To change one, a script runs:
>
> 
>
```python
f = open("balances.jsonl", "wb")   # "w" empties the file as it opens it
# the program crashes here, before writing anything
```
>
> What is readable now? How would appending differ?

> [!check]- Answer & Why  
> **Nothing: the file is empty.** Opening with `"wb"` removed the old contents before any replacement existed. After a program crash, the emptied file is what you see. (After a power cut, what remains is not guaranteed.)
>
> Appending would have left the 500 existing lines untouched, putting only the new change at risk.

> [!question] 6. Boundary and types  
> A teammate says: "We `fsync` every record, so we can never lose data, and JSON gives us back exactly what we saved." Give one counterexample to each claim.

> [!check]- Answer & Why  
> **First claim:** the disk fails or the file is deleted. `fsync` puts data on *this* disk and does nothing to protect that disk.
>
> **Second claim:** a tuple returns as a list, a number used as a key returns as text, and a `datetime` cannot be written without conversion.

### Retention Anchors

**Primitives**

- **Serialization:** value → bytes. Deserialization reverses it.
- **Append** adds after the end. **In-place update** overwrites existing bytes.
- `write` → program buffer. `flush` → OS cache. `fsync` → disk.

**Causal edges**

- Program crash → program buffer erased.
- Power cut → program buffer and OS cache erased.
- `flush`, then a successful `fsync` → power-cut safe on this disk.
- Unfinished append → possible torn final line → accept only complete lines.
- Overwriting or emptying a file → old data can be destroyed before new data is safe.

**Refuted misconceptions**

- ✗ "`write` returned, so it is saved." → It may still be only in memory.
- ✗ "`fsync` alone is enough." → Flush first.
- ✗ "I can see it with `cat`, so it is on disk." → It may be in the OS cache.
- ✗ "JSON gives back the same types." → Convert and restore them explicitly.
