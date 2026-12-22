## Logs, Replay, and Atomicity

### Advance Organizer

**Where you are:** Chapter 0, unit 5 of 67. Later units on copying data between machines build on the log introduced here.

**Refreshers**

- **State and handlers:** a program keeps its current facts in variables, such as a dictionary, and a handler function changes them when a request arrives.
- **What a crash erases:** memory is lost in a crash, and only data that `fsync` has forced to durable storage can be relied on after power loss.

**The problem:** saving your data to disk is not enough if one action needs *two* changes.

A program holds two balances, `ana: 100` and `ben: 50`. Ana sends Ben 30.

| Step | Saved table afterwards |
| --- | --- |
| Start | ana 100, ben 50 (total 150) |
| Save `ana = 70` | ana 70, ben 50 (total 120) |
| **Crash** | ana 70, ben 50 |
| Save `ben = 80` | never happens |

Both saved values survived, but 30 has vanished. We need the transfer to happen **completely or not at all**. This property is called **atomicity**, and a group of changes that must behave this way is a **transaction**.

> [!question] Entry Prediction  
> Before changing the table, the program writes its plan into a separate file, one line at a time. After a crash you find:
>
> 
>
```
BEGIN t1
SET t1 ana 70
SET t1 ben 80
```
>
> The table still says `ana 100, ben 50`. The program meant to write one more line, `COMMIT t1`, but died first. What should the balances be after restart, and why?  
> (a) ana 70, ben 80 (b) ana 100, ben 50 (c) ana 70, ben 50

> [!check]- Answer & Why  
> **(b).** Both `SET` lines are there, but nothing in the file says the list is *finished*. The same three lines could be the start of a transaction with a third change, such as a fee. Without the final line, recovery cannot tell a complete list from a partial one, so it applies none of it.

### Concrete-to-Abstract Model

#### Three ideas

1. **Append-only write-ahead log (the log):** a file on durable storage that you only add to at the end. "Write-ahead" means a change is recorded there *before* the table is changed. Each line is a **record**.
2. **Commit record:** the record `COMMIT t1`. It means "all of t1's changes are listed above, and they now count."
3. **Replay:** rebuilding the table after a restart by reading the log from the beginning and applying the committed changes in order.

The write-ahead rule is used in real databases. PostgreSQL's documentation states that data files may be changed only after the log records describing those changes have been flushed to permanent storage. In SQLite's write-ahead mode, a commit happens when a special record marking it is appended to the log. [postgresql](https://www.postgresql.org/docs/19/wal-intro.html)[www2.sqlite.org](https://www2.sqlite.org/wal.html)

#### The order of work

This is a space-time diagram: time runs downward.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Program
    participant L as Log (disk)
    participant T as Table (disk)
    C->>P: transfer 30 from ana to ben
    P->>L: append BEGIN t1
    P->>L: append SET t1 ana 70
    P->>L: append SET t1 ben 80
    P->>L: append COMMIT t1
    P->>L: fsync
    Note over L: t1 is now safely committed
    P->>C: OK
    P->>T: write ana = 70
    P->>T: write ben = 80
```

The order carries the safety:

- The `fsync` comes **before** "OK", so the client is never told about a commit that power loss could erase.
- The table changes come **after** the commit is durable, so the table never holds a change from an unfinished transaction.

#### Where the crash lands

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="100%" role="img" aria-label="Five crash cut points in a log (svg_diagram)" font-family="sans-serif" font-size="14">  
 <title>Five places a crash can cut the log (svg_diagram)</title>  
 <rect x="0" y="0" width="560" height="280" fill="`#ffffff`" />  
 <text x="20" y="22" fill="`#111111`" font-weight="bold">Log (svg_diagram)</text>  
 <text x="300" y="22" fill="`#111111`" font-weight="bold">If only the lines above survive</text>  
 <g fill="`#eef2f7`" stroke="`#334155`">  
 <rect x="20" y="52" width="200" height="34" />  
 <rect x="20" y="102" width="200" height="34" />  
 <rect x="20" y="152" width="200" height="34" />  
 <rect x="20" y="202" width="200" height="34" fill="`#dcfce7`" />  
 </g>  
 <g fill="`#111111`" font-family="monospace">  
 <text x="34" y="74">BEGIN t1</text>  
 <text x="34" y="124">SET t1 ana 70</text>  
 <text x="34" y="174">SET t1 ben 80</text>  
 <text x="34" y="224">COMMIT t1</text>  
 </g>  
 <g stroke="`#b91c1c`" stroke-width="2" stroke-dasharray="6 4">  
 <line x1="20" y1="44" x2="290" y2="44" />  
 <line x1="20" y1="94" x2="290" y2="94" />  
 <line x1="20" y1="144" x2="290" y2="144" />  
 <line x1="20" y1="194" x2="290" y2="194" />  
 </g>  
 <line x1="20" y1="244" x2="290" y2="244" stroke="`#15803d`" stroke-width="3" />  
 <g fill="`#111111`">  
 <text x="300" y="49">cut A: ana 100, ben 50</text>  
 <text x="300" y="99">cut B: ana 100, ben 50</text>  
 <text x="300" y="149">cut C: ana 100, ben 50</text>  
 <text x="300" y="199">cut D: ana 100, ben 50</text>  
 <text x="300" y="249" font-weight="bold">cut E: ana 70, ben 80</text>  
 </g>  
</svg>

There are five cut points but only two outcomes. The result switches in one place: when the commit record is durably in the log.

**The recovery rule:** the recovered table is the starting table plus every change from transactions whose commit record is in the log, applied in log order. Nothing else is applied.

The **starting table** is a saved copy from before the first log record. This unit also assumes the program finishes one transaction before beginning the next.

### Worked → Faded Practice + Misconception Repair

#### A runnable replay

Save this as `replay.py` and run `python3 replay.py`.

```python
START = {"ana": 100, "ben": 50}

LOG = [
    ("BEGIN", "t1"),
    ("SET", "t1", "ana", 70),
    ("SET", "t1", "ben", 80),
    ("COMMIT", "t1"),
    ("BEGIN", "t2"),
    ("SET", "t2", "ben", 60),
    ("SET", "t2", "ana", 90),
    ("COMMIT", "t2"),
]

def replay(start, log):
    table = dict(start)        # a fresh copy of the starting values
    pending = {}               # changes waiting for their COMMIT
    for record in log:
        kind = record[0]
        if kind == "BEGIN":
            pending = {}
        elif kind == "SET":
            _, _, key, value = record   # "_" marks a part we ignore
            pending[key] = value
        elif kind == "COMMIT":
            table.update(pending)   # copy all waiting changes into the table
            pending = {}
    return table

for cut in range(len(LOG) + 1):
    print(cut, replay(START, LOG[:cut]))   # keep only the first `cut` records
```

The output changes only at cuts 4 and 8, just after each commit record:

```
0 to 3  {'ana': 100, 'ben': 50}
4 to 7  {'ana': 70, 'ben': 80}
8       {'ana': 90, 'ben': 60}
```

(The script prints one line per cut; they are grouped here.)

#### Worked example: cut after 7 records

| Record | `pending` | `table` | Why |
| --- | --- | --- | --- |
| (start) | {} | ana 100, ben 50 | Begin from the saved copy |
| `BEGIN t1` | {} | ana 100, ben 50 | Open an empty waiting area |
| `SET t1 ana 70` | ana 70 | ana 100, ben 50 | Hold it; t1 may never finish |
| `SET t1 ben 80` | ana 70, ben 80 | ana 100, ben 50 | Still waiting |
| `COMMIT t1` | {} | **ana 70, ben 80** | Apply both together |
| `BEGIN t2` | {} | ana 70, ben 80 | New waiting area |
| `SET t2 ben 60` | ben 60 | ana 70, ben 80 | Hold |
| `SET t2 ana 90` | ben 60, ana 90 | ana 70, ben 80 | Hold |
| (log ends) | discarded | **ana 70, ben 80** | No `COMMIT t2` |

A crash can also stop halfway through writing a line. Real logs store a check value (a **checksum**, computed from the record's bytes) with each record. A half-written record fails that check, so recovery treats it as if it were not there. A half-written commit record therefore commits nothing. [cs.utexas.edu](https://www.cs.utexas.edu/~witchel/378AC/lectures/040_wal_internals-slides.pdf)

#### Faded step: you finish the trace

Starting table: `shelf 10, cart 0`. The surviving log is:

```
BEGIN t1
SET t1 shelf 8
SET t1 cart 2
COMMIT t1
BEGIN t2
SET t2 shelf 5
SET t2 cart 5
```

> [!question] Fill in the blanks
>
| After record | `pending` | `table` |
| --- | --- | --- |
| `SET t1 cart 2` | shelf 8, cart 2 | ① |
| `COMMIT t1` | ② | ③ |
| `SET t2 cart 5` | ④ | ⑤ |
| Recovery ends | discarded | ⑥ |

> [!check]- Answer & Why
>
> - ① `shelf 10, cart 0`: changes wait until the commit record.
> - ② empty, and ③ `shelf 8, cart 2`: the commit moves both changes at once.
> - ④ `shelf 5, cart 5`, and ⑤ `shelf 8, cart 2`: t2 is only waiting.
> - ⑥ `shelf 8, cart 2`: t2 has no commit record, so it is dropped as a whole.

#### Misconception 1: "The table is the truth; the log is only for debugging"

Crash just after "OK", partway through updating the table:

| Source | ana | ben |
| --- | --- | --- |
| Table on disk | 70 | 50 |
| Log (has `COMMIT t1`) | 70 | 80 |

The table is wrong, and it cannot tell you so. In this design **the log decides what happened**, and the table is a convenient copy of the result that can lag behind or be rebuilt.

Replaying onto this half-updated table is also safe, because each record states a **new value**. Writing `ana = 70` over 70 changes nothing. A record saying "subtract 30 from ana" would turn 70 into 40, charging Ana twice.

#### Misconception 2: "It was logged before the crash, so it takes effect"

`SET t1 ana 70` may be perfectly durable and still be ignored. A `SET` record says what t1 *intends* to change. Only `COMMIT t1` says the intention became final. Applying durable but uncommitted lines would recreate the vanished 30.

#### Where this model stops

| Condition | What changes |
| --- | --- |
| "OK" is sent before the commit record is `fsync`ed | Power loss can erase a transaction the client believes happened |
| The disk holding the log is destroyed | Replay has nothing to read; you need a copy elsewhere |
| Records say "add" or "subtract" | Replaying onto an already updated table can apply a change twice |
| Transactions overlap in time | This unit's single `pending` area is not enough |
| The log grows very long | Replay gets slow; real systems periodically save a newer starting copy |

Real engines also differ in mechanism. PostgreSQL replays every log record, including those of uncommitted transactions, and uses a separate record of transaction status to keep uncommitted changes invisible. Our "hold, then apply" replay is a teaching design. What it shares with PostgreSQL is the visible promise that an uncommitted change does not count. [postgresql](https://www.postgresql.org/message-id/ee1118fcd30c4e0c7b4dd21681a14a46a669d7be.camel%40cybertec.at)

### Exit Check (Production & Transfer)

Answer all three in writing before opening any key. You pass if both your results **and your reasons** match.

> [!question] 1. Explain the cause  
> Why does the commit record, and not the last `SET` record, decide whether a transaction happened?

> [!check]- Answer & Why  
> Recovery sees only what survived in the log. A `SET` record cannot say whether more changes were meant to follow, so "the last `SET`" cannot be recognized from a cut-off log. The commit record is an explicit statement that the list is complete. It is one record, which recovery either finds whole or treats as absent, so all the changes switch on together.

> [!question] 2. Recover a new system  
> A game starts with `gold 100, potions 0, keys 1`. Power fails. The log reads:
>
> 
>
```
BEGIN t1
SET t1 gold 80
SET t1 potions 2
COMMIT t1
BEGIN t2
SET t2 gold 30
SET t2 keys 2
COMMIT t2
BEGIN t3
SET t3 potions 1
SET t3 keys 3
COMM        <- half-written
```
>
> The table on disk reads `gold 30, potions 2, keys 1`. What is the recovered state? What should the player who requested t3 be assumed to have received?

> [!check]- Answer & Why  
> **`gold 30, potions 2, keys 2`.**
>
> - t1 and t2 have commit records, so both apply in order.
> - t3's commit record is incomplete, so all of t3 is discarded.
> - `keys 1` on disk is an old value: the table write had not reached durable storage when power failed. The log repairs it.
>
> The player received **no "OK"** for t3, because this program sends "OK" only after the commit record is durable. Silence alone would not prove that: a client that times out cannot tell an uncommitted transaction from a committed one whose reply was lost.
>
> If you got `potions 1, keys 3`, you applied uncommitted records. If you got `keys 1`, you trusted the table.

> [!question] 3. Face a hostile reviewer  
> A teammate says: "Send 'OK' right after appending `COMMIT`, and `fsync` later. It is faster, and I killed the process 1,000 times without losing a transaction." Is the design safe? Give a failure sequence.

> [!check]- Answer & Why  
> **Not safe if "OK" promises that the transfer survives power loss.**
>
> 1. The program appends `COMMIT t1`, which may still be only in the operating system's memory.
> 2. It sends "OK".
> 3. Power fails before `fsync`.
> 4. After restart, the commit record may be missing, so replay discards t1.
>
> The test killed only the **process**. The operating system kept running and could still write the buffered data to disk. It never tested power loss. The repair is to `fsync` the log, and confirm it succeeded, before replying.

### Retention Anchors

**Core primitives**

- **Log:** durable, append-only, written ahead of the table.
- **Commit record:** the single point where a transaction starts to count.
- **Replay:** starting table plus committed changes, in log order.

**Causal edges**

- Log before table → an interrupted table update can be repaired.
- No commit record → the whole transaction is discarded.
- `fsync` before "OK" → an acknowledged commit survives power loss, provided the storage keeps its promise.

**Boundaries**

- A log on one destroyed disk recovers nothing.
- A timeout does not tell the client whether the commit happened.
- This replay assumes one transaction at a time. The next unit, **Interleavings and the Lost Update**, examines what goes wrong when that stops being true.
