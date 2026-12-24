## The Append-Only Log and Offsets

### Advance Organizer

**Where this fits.** This opens Chapter 1. In Chapter 0 you added bytes to the end of a file and made them durable. Here you give each added record a number, so that several programs can read the same history, each at its own speed.

**The problem.** A shop records its sales. An accounting program reads them once an hour, and a dashboard reads them every second. Neither should take records away from the other.

**What you need first:**

- **Accumulator loop:** you start a variable before a loop and update it on each pass.
- **Appending and durability:** you turn a record into bytes (serialization), add them at the end of a file, and call `fsync` to ask the operating system to put them on durable storage.

**New ideas (three):** append-only log, offset, reader position. A **reader** is any program that reads the log.

---

> [!question] Entry Prediction  
> A notebook has three numbered lines of sales. Asha reads all three. Then Ben, who has read nothing yet, opens the same notebook. What can Ben read? If Asha looks again and nothing new was written, what is new for her?
>
> Commit to both answers before opening.

> [!check]- Answer & Why  
> Ben can read all three lines, because Asha's reading did not erase anything. Nothing is new for Asha, because she remembers that she already read three lines.
>
> So there are two separate things: **what is written** (the notebook) and **how far each person has read** (their own bookmark). This unit is built on keeping them apart.

---

### Intuition to Formalism

#### Step 1: Concrete

The shop writes each sale in ink on the next empty line. The lines are numbered from 0.

| Line number | What is written |
| --- | --- |
| 0 | tea, 3 |
| 1 | cake, 5 |
| 2 | coffee, 4 |

Asha has read all three, so her bookmark says **3**: "the next line I need is line 3." Ben has read only line 0, so his bookmark says **1**.

#### Step 2: Representation

```mermaid
flowchart LR
    subgraph LOG["Log: grows only at the right"]
        direction LR
        R0["offset 0<br/>tea 3"] --> R1["offset 1<br/>cake 5"] --> R2["offset 2<br/>coffee 4"] --> N["offset 3<br/>empty: next append"]
    end
    A["Reader A<br/>position 3"] -.-> N
    B["Reader B<br/>position 1"] -.-> R1
```

#### Step 3: The names and the rules

- An **append-only log** is an ordered sequence of records where the only write is "add at the end."
- A record's **offset** is its number in that order. In our version, it equals the number of records appended before it, so the first offset is 0.
- A **reader position** is the offset of the **next** record that reader will read. It belongs to the reader, not to the log.

Three rules stay true after every operation (such rules are called **invariants**):

1. New records go only at the end.
2. Once a record has an offset, that offset keeps meaning that record.
3. Reading changes nothing in the log. Only the reader's own position moves.

In our version, if the log holds $n$ records, the next append gets offset $n$. A reader at position $p$ (where $p \le n$) has this many unread records, which is its backlog:

$$
\text{backlog} = n - p
$$

> [!question] Checkpoint  
> A log holds 7 records. A reader is at position 5. Which offsets are unread? What offset will the next append get?

> [!check]- Answer & Why  
> Offsets 5 and 6 are unread, so the backlog is $7 - 5 = 2$. The next append gets offset 7, because offsets 0 to 6 are taken. If you answered "6 and 7", remember that counting starts at 0.

---

### Worked Example: A Log in a File

#### Python tools you will read

| Code | Meaning |
| --- | --- |
| `open(path, "r")` / `open(path, "a")` | Open a file to **r**ead, or to **a**ppend at the end |
| `with ... as f:` | Use the open file as `f`, then close it automatically |
| `json.dumps(record)` / `json.loads(line)` | Dictionary to text / text back to dictionary (JSON is a text format) |
| `"\n"` | End of line |
| `f.flush()` then `os.fsync(f.fileno())` | Hand Python's buffer to the operating system, then ask it to store the data durably |
| `results.append(x)` | Python's built-in "add to the end of a list" (not our `append` function) |
| `(offset, record)` | A pair of two values, called a tuple |
| `len(results)` | How many items the list holds |

#### The code

Each line of the file holds one record.

```python
import json
import os

def append(path, record):
    offset = 0
    if os.path.exists(path):
        with open(path, "r") as f:
            for line in f:                # count existing records
                offset = offset + 1
    with open(path, "a") as f:            # add at the end only
        f.write(json.dumps(record) + "\n")
        f.flush()
        os.fsync(f.fileno())
    return offset                         # the new record's offset

def read_from(path, position):
    results = []
    offset = 0
    with open(path, "r") as f:            # read mode: cannot change the file
        for line in f:
            if offset >= position:        # at or after the reader's position
                results.append((offset, json.loads(line)))
            offset = offset + 1
    return results
```

**Why each choice:**

1. `append` counts first, because the number of existing records is the new offset.
2. It opens with `"a"`, so the write goes after what is already there.
3. It returns only after `fsync`, so returning works as an acknowledgement: "your record is stored."
4. `read_from` receives the position as an input. The file stores nothing about readers.
5. `read_from` expects the file to exist already.

#### Trace with two readers

Start with no file. Each reader updates its own position with `position = position + len(batch)`, where `batch` is what `read_from` just returned.

| Step | Action | Result | Offsets in log | A position | B position |
| --- | --- | --- | --- | --- | --- |
| 1 | append tea 3 | returns 0 | 0 | 0 | 0 |
| 2 | append cake 5 | returns 1 | 0–1 | 0 | 0 |
| 3 | append coffee 4 | returns 2 | 0–2 | 0 | 0 |
| 4 | A reads | gets 0, 1, 2 | 0–2 | **3** | 0 |
| 5 | append a correction | returns 3 | 0–3 | 3 | 0 |
| 6 | B reads | gets 0, 1, 2, 3 | 0–3 | 3 | **4** |
| 7 | A reads | gets 3 only | 0–3 | **4** | 4 |

Step 6 shows that A's earlier read took nothing from B. Step 7 shows that A receives only what it has not seen.

If a read returns nothing, `len(batch)` is 0 and the position stays put. That is what "next record to read" should do.

---

### Faded Example: A Slow Reader

This reader accepts at most `limit` records per call. Fill the two blanks.

> [!question] Fill the blanks, then trace
>
> 
>
```python
def read_some(path, position, limit):
    results = []
    offset = 0
    with open(path, "r") as f:
        for line in f:
            if offset >= ______ and len(results) < ______:
                results.append((offset, json.loads(line)))
            offset = offset + 1
    return results
```
>
> The log has offsets 0 to 3. A reader starts at position 0 and calls this three times with `limit` set to 2, updating its position after each call. What does each call return, and where is the position?

> [!check]- Answer & Why  
> The blanks are `position` and `limit`. The first skips records already read. The second stops collecting when the batch is full.
>
| Call | Offsets returned | New position |
| --- | --- | --- |
| 1 | 0, 1 | 2 |
| 2 | 2, 3 | 4 |
| 3 | none | 4 |
>
> A slow reader loses nothing here. Its position stays behind until it catches up, and the log does not need to know how fast it is.

---

### First-Principles Mechanism & Misconceptions

#### Why it works

- **Offsets stay put** because appending adds lines only *after* existing ones. The number of lines before any record never changes.
- **Readers stay independent** because each position is a separate variable, and reading writes nothing.

#### Misconception 1: "Reading a record removes it"

> [!question] Predict  
> A log file has 3 lines. A reader calls `read_from(path, 0)`. How many lines does the file have afterwards?

> [!check]- Refute & Repair  
> **Still 3.** The function opens the file in read mode and only builds a list in memory.
>
> The idea of removal fits a **queue**, a structure where taking an item out deletes it:
>
> 
>
```python
from collections import deque
q = deque(["tea", "cake"])
q.popleft()      # returns "tea"; q now holds only "cake"
```
>
> **Repair:** in a log, reading moves the *reader*, not the *data*.

#### Misconception 2: "To fix a mistake, edit the old record"

The cake at offset 1 should have cost 4, not 5. Reader A has already read offsets 0 to 2 and added them up with an accumulator loop: 12.

> [!question] Predict  
> Someone edits line 1 to say 4. A then reads from position 3. B reads from position 0 and adds up. What total does each have?

> [!check]- Refute & Repair  
> A gets nothing new and keeps **12**. B computes $3 + 4 + 4 = 11$. The two readers now disagree, and A has no signal that anything changed.
>
> **Repair:** append a new record that states the correction:
>
> 
>
```python
append(path, {"item": "cake", "amount": -1, "corrects": 1})
```
>
> A reads it at offset 3 and gets $12 - 1 = 11$. B gets $3 + 5 + 4 - 1 = 11$. The history also shows that a mistake was made and fixed.
>
> **Condition:** every reader's code must understand what a correction record means.

Editing in place also causes a storage problem from Chapter 0. If the new text has a different length from the old, the bytes after it must shift or be rewritten.

#### Where this model breaks

| Situation | What goes wrong |
| --- | --- |
| **Two writers at once** | Both count 3 lines, then both write. Both are told "offset 3", but one record is really at offset 4. This has the shape of a lost update. Our code assumes **one writer at a time**. |
| **Crash in the middle of a write** | The file may end in half a line, which `json.loads` rejects. `append` is not atomic, and this code has no recovery step. |
| **Caller retries after a timeout** | If the first attempt had succeeded, the log now holds the record twice, at two offsets. The log does not detect repeats. |
| **Old records removed to save space** | A reader can only reach back as far as records are still stored. |
| **Failover to a follower that is behind** | If the new leader lacks the last records, it can give their offset numbers to different records. Rule 2 then fails. |
| **Very large file** | Both functions walk the file from the start, so each call takes longer as the log grows. |

---

### Contrasting Cases

#### Log versus non-logs

|  | Append-only log | Queue (`popleft`) | Table row changed with `UPDATE` |
| --- | --- | --- | --- |
| Does reading remove data? | No | Yes, taking an item removes it | No |
| Are old values kept in that structure? | Yes, while stored | Not after removal | No, the row shows the new value |
| How does a reader continue? | From its own position | Takes whatever is at the front | Looks at the row as it is now |

#### Two ways to number positions

An offset does not have to count records. It can count **bytes**. These are the first three sales as our code writes them:

| Record | Record-number offset | Byte offset (where the line starts) |
| --- | --- | --- |
| tea | 0 | 0 |
| cake | 1 | 29 |
| coffee | 2 | 59 |
| *next append* | 3 | 91 |

#### In real systems

- **PostgreSQL's write-ahead log** names a location with a log sequence number (LSN), which is a byte position in the write-ahead log stream. This is the byte style. [postgresql](https://www.postgresql.org/docs/16/datatype-pg-lsn.html)
- **Apache Kafka**, a widely used log server, keeps many separate logs. In each one, it maintains a numerical offset for each record, and a reader's position means the next record that will be given out. [kafka.apache.org](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- Kafka offsets can have gaps, so "offset equals number of earlier records" and "advance by `len(batch)`" are properties of our small version. The safer general rule is: next position = last offset read + 1. [kafka.apache.org](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- After Kafka deletes old data, readers cannot read records that Kafka has already deleted. [algomaster](https://algomaster.io/learn/kafka/offsets-and-log-position)

---

### Exit Check (Unassisted Production)

Close the code above before you start.

> [!question] 1. Produce the mechanism  
> In a blank file, write `append(path, record)`, which returns the new offset, and `read_from(path, position)`, which returns (offset, record) pairs. Then test them with two readers.

> [!check]- Answer & Why  
> Compare with the worked example. Your version should meet each of these:
>
> - The first append to a missing file returns 0.
> - Writing uses append mode, with one record per line.
> - `flush` and `fsync` happen before `append` returns.
> - `read_from` includes the record **at** `position` (`>=`, not `>`).
> - Reading never writes to the file.
>
> If `>=` versus `>` caught you, return to the definition: position is the **next** record to read.

> [!question] 2. Discriminate  
> Which of these is an append-only log?
>
> - (a) A list where each reader calls `pop(0)`, which removes the first item.
> - (b) A file where new lines go at the end, and wrong lines are overwritten.
> - (c) A file where lines are only added at the end, and each reader keeps its own number.

> [!check]- Answer & Why  
> Only **(c)**. In (a), reading destroys data. In (b), an offset can mean one value today and another tomorrow. Adding at the end is not enough; old records must also stay unchanged.

> [!question] 3. Transfer: a door-badge log  
> A new log already holds badges K1 and K2. Readers X and Y both start at position 0.
>
> 1. X calls `read_from`.
> 2. K3 is appended.
> 3. Y calls `read_some` with `limit` 1.
> 4. K4 is appended.
> 5. X calls `read_from`.
>
> What does step 5 return? What are both positions and backlogs at the end?

> [!check]- Answer & Why  
> Step 5 returns K3 at offset 2 and K4 at offset 3. X is at position 4 with backlog $4 - 4 = 0$. Y read only K1, so it is at position 1 with backlog $4 - 1 = 3$. X's two reads had no effect on what Y can see.

> [!question] 4. Transfer: trimmed history  
> A file holds records with offsets 0 to 3. To save space, someone deletes the first two lines. A reader is at position 3. What does our `read_from` return? What does the next `append` return? How would you fix this?

> [!check]- Answer & Why  
> `read_from` returns an **empty list**, so the reader silently misses the record at offset 3. `append` returns **2**, a number that was already used.
>
> The cause is that our code treats *line number* as *offset*. They match only while nothing is removed from the front.
>
> **Fix:** store the offset of the first remaining line (here 2), and start both counters there instead of at 0. Records 0 and 1 are still gone. The fix protects the numbering but cannot bring back deleted data.

> [!question] 5. Spiral link: Bytes on Disk  
> Remove the `fsync` line. The log has offsets 0 to 2. A fourth record is appended, and a reader on another machine receives it and moves to position 4. Then the log's machine loses power before the record reaches disk. What can happen next?

> [!check]- Answer & Why  
> After restart, the file may hold only offsets 0 to 2. The next append is given offset 3 again, for a **different** record. The reader asks from position 4 and never sees it.
>
> A buffered write can be visible to readers before it is durable. Note that `fsync` narrows this problem but our code does not fully close it: after `flush` and before `fsync` finishes, another program can already read the line.
>
> The half-written line in the failure table is the related problem from **Atomicity and the Write-Ahead Log**: a record should count as fully written or not at all.

---

### Retention Anchors

**Primitives**

- **Append-only log:** ordered records, added only at the end.
- **Offset:** a record's address in that order.
- **Reader position:** the next offset this reader wants.

**Causal edges**

- Writes only at the end → earlier offsets stay stable.
- Reading writes nothing → readers do not disturb each other.
- Each reader owns its position → readers can move at different speeds.
- Old records deleted → earlier history is out of reach.

**Refuted misconceptions**

- "Reading removes the record." → Reading moves only the reader's position.
- "Fix mistakes by editing." → Append a correction that readers understand.

**Next:** *State Is a Fold over the Log* builds on your running total to work out current values from a log.

*The `append` and `read_from` code, the slow reader, the traces, the byte offsets and the trimmed-file case were run in Python. The failure cases involving crashes, failover and simultaneous writers are reasoned from the model and were not run.*
