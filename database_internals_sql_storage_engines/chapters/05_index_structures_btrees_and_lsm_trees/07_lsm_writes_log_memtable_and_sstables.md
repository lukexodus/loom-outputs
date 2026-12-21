## LSM Writes: Log, Memtable and SSTables

### Advance Organizer

**Goal.** By the end you can trace a series of puts, updates and deletes through a storage engine's memory and files, and say what a crash can erase at each point.

**The setting.** A **key-value store** behaves like a table with two columns: a **key** (what you look things up by) and a **value**. A client sends it two kinds of write:

- `put(key, value)` sets the value for a key, whether or not the key already exists.
- `delete(key)` makes the key not exist.

When the store replies "OK", it has **acknowledged** the write.

**Prerequisite refreshers**

- **ch00.it05:** `write()` normally places bytes in the operating system's page cache (in volatile memory), and `fsync` waits until a file's data is on stable storage.
- **ch00.it06:** data kept in key order can be searched with binary search.

**Link to ch05.it01.** A B+tree changes a key inside the particular leaf page where that key belongs, so writes to random keys tend to change pages scattered across the file.

**When this procedure applies.** It applies to the write path of engines built as **log-structured merge trees (LSM trees)**, such as LevelDB, RocksDB and Apache Cassandra. An LSM tree avoids changing data files where they are. It adds new information at the end of a log and, later, in new files. It does not describe how PostgreSQL stores its ordinary tables.

> [!question] Entry Prediction  
> A store has a file on disk containing `apple=3`. It also keeps recent changes in its own memory.
>
> 1. A client calls `put("kiwi", 5)` and gets "OK". One millisecond later the power fails. Is `kiwi` certain to be there after restart?
> 2. A client calls `delete("apple")`. The store looks in its memory, finds no `apple` there, and does nothing else. Is `apple` deleted?

> [!check]- Answer & Why
>
> 1. **It depends.** "OK" is only a message. `kiwi` is certain to survive only if its bytes were on stable storage (via `fsync`) before the reply was sent.
> 2. **No.** The file still says `apple=3`, and nothing anywhere records that a delete happened. A delete has to *write something down*.

---

### Conceptual Why + Worked Example

#### Three places a write can be

| Where the bytes are | Survives the store's process being killed? | Survives power loss? |
| --- | --- | --- |
| The process's own memory | No | No |
| OS page cache (after `write()`) | Yes | Not guaranteed |
| Stable storage (after a successful `fsync`) | Yes | Yes |

Every crash question in this unit comes down to finding the row.

#### Part 1: the memtable

The **memtable** is a sorted map of recent writes, held in the process's memory. "Sorted map" means it stores key-value pairs and keeps them in key order.

It is fast to change, because changing it touches no disk. It is also in the first row of the table, so any crash erases it.

#### Part 2: the write log

The **write log** is a file to which the store appends one entry for every put or delete, in the order they arrive. Its job is **recovery**, meaning rebuilding the memtable after a crash. To do that, the store **replays** the log: it reads the entries from the start and applies each one again.

Appending at the end of one file is sequential access, which is cheap compared with writing to scattered places. Waiting for `fsync` still takes time, and that cost drives the choices we examine below.

#### Part 3: flush to an SSTable

Memory is limited. When the memtable reaches a size limit, the store **flushes** it: it writes all its entries, in key order, to a new file called an **SSTable** (Sorted String Table).

An SSTable is **immutable**: once written, it is never modified. Because it is sorted, it can be searched without reading every entry. Because it is never edited, a later write cannot damage what is already in it.

Once the SSTable is safely on stable storage, the matching log is no longer needed and can be deleted.

#### Part 4: the tombstone

Since old files are never edited, a delete cannot erase anything from them. Instead, the store writes a **tombstone**, an entry that means "this key is deleted". It goes into the log and the memtable like any other write, and it is flushed into an SSTable like any other entry. We write it as `key=DEL`.

#### Worked trace

**Setup.** The store is empty. To keep things small, the memtable is full at **3 keys** (real limits are measured in MiB). The log is `fsync`ed **before every "OK"**.

| Step | Operation | Current log | Memtable afterwards | SSTables |
| --- | --- | --- | --- | --- |
| 1 | `put(cat,4)` | log-1: `put cat 4` | cat=4 | none |
| 2 | `put(ant,7)` | log-1 adds `put ant 7` | ant=7, cat=4 | none |
| 3 | `put(cat,9)` | log-1 adds `put cat 9` | ant=7, **cat=9** | none |
| 4 | `put(dog,2)` | log-1 adds `put dog 2` | ant=7, cat=9, dog=2 (full) | none |
| Flush A |  | log-1 deleted, log-2 empty | empty | **S1:** ant=7, cat=9, dog=2 |
| 5 | `delete(ant)` | log-2: `del ant` | **ant=DEL** | S1 |
| 6 | `put(cat,5)` | log-2 adds `put cat 5` | ant=DEL, cat=5 | S1 |
| 7 | `put(eel,1)` | log-2 adds `put eel 1` | ant=DEL, cat=5, eel=1 (full) | S1 |
| Flush B |  | log-2 deleted, log-3 empty | empty | S1, **S2:** ant=DEL, cat=5, eel=1 |
| 8 | `put(dog,8)` | log-3: `put dog 8` | dog=8 | S1, S2 |

**Why each interesting step happens**

- **Step 3:** the memtable replaces `cat=4` with `cat=9` in memory. The log keeps both entries, because appending never goes back.
- **Flush A:** the file is written in key order (ant, cat, dog), not in arrival order.
- **Step 5:** `ant` is not in the memtable, and the store does not go looking for it. It records `ant=DEL`.
- **Step 6:** `cat=9` in S1 is left alone. The new value goes to the log and memtable.
- **Flush B:** the tombstone is written to S2. Dropping it here would forget the delete while S1 still says `ant=7`.

*A simplification:* our memtable keeps one entry per key. Some real engines, including RocksDB by default, keep older versions in memory for a while too.

#### Two misconceptions, tested against the trace

> [!warning] "An update edits the existing SSTable in place"  
> After step 8, S1 still contains `cat=9` and S2 contains `cat=5`. The current value of `cat` is 5 because that was the most recent operation on it, but **both records exist on disk**. S1 did not change by a single byte. How a read picks the right record is the next unit.

> [!warning] "A delete removes the old value immediately"  
> After step 5, `ant=7` is still in S1, and after Flush B it is still there. The delete **added** a record. In this unit nothing removes the old value, so "deleted" does not mean "gone from the disk".

#### The general picture

```mermaid
flowchart TD
    C["Client: put or delete"] -->|"1. append entry"| L["Write log (file)"]
    L -->|"2. fsync if the policy requires it"| M["Memtable (sorted, in process memory)"]
    M -->|"3. reply OK"| C
    M -->|"4. when full: write in key order"| S["New SSTable (never edited)"]
    S -->|"5. only after the SSTable is synced"| D["Delete the old log"]
    L -.->|"after a crash: replay"| M
```

The same procedure as pseudocode:

```text
write(key, entry):                  # entry is a value, or DEL for a delete
    append (key, entry) to the log using write()
    if policy is "sync before OK":
        fsync(log)                  # if this fails, report an error, not OK
    memtable[key] = entry           # a delete STORES DEL; it removes nothing
    reply OK
    if memtable is full: flush()

flush():
    freeze this memtable; start a new memtable and a new log
    write the frozen entries in key order to a new SSTable   # DEL entries too
    fsync the SSTable and its directory
    record the SSTable as finished, and sync that record
    delete the old log; drop the frozen memtable

recover():
    discard any unfinished SSTable
    replay the surviving logs, oldest log first
```

The directory needs its own `fsync` because a new file's **name** is stored in the directory, separately from the file's contents. The same applies when a new log is created.

#### Crash analysis: when is the log synced?

Cut the power just after the "OK" for **step 6**. The memtable is gone. S1 is safe, because Flush A synced it.

- **With sync before "OK":** log-2 holds `del ant` and `put cat 5` on stable storage. Replay rebuilds `ant=DEL, cat=5`. Nothing acknowledged is lost.
- **With `write()` only:** neither log entry is guaranteed. If both are lost, all that remains is S1. The deleted `ant` **comes back** as 7, and `cat` reverts to 9.

| Policy before replying "OK" | Process killed | Power loss |
| --- | --- | --- |
| Entry still buffered in the process (no `write()` yet) | Can lose acknowledged writes | Can lose acknowledged writes |
| `write()`, no `fsync` | Keeps them | Can lose recent ones |
| `write()` and then `fsync` | Keeps them | Keeps them |

This is a real configuration choice. LevelDB and RocksDB by default do not `fsync` the log on each write. Cassandra's shipped configuration syncs its log on a timer (every 10 seconds). Check the settings of the version you run.

---

### Faded Example

**Setup.** An SSTable **S1: bo=1, di=4** is already on stable storage. The memtable and log-A are empty. The memtable is full at 3 keys. The log is written with `write()` before each "OK", but it is **not** synced per write. A background timer happens to `fsync` the log **once, just after step 2**. Flushes follow the pseudocode above.

> [!question] Fill in every `?`
>
| Step | Operation | Current log | Memtable afterwards | SSTables |
| --- | --- | --- | --- | --- |
| 1 | `put(al,6)` | log-A: `put al 6` | al=6 | S1 |
| 2 | `delete(di)` | log-A adds `?` | ? | S1 |
| (timer) | `fsync(log-A)` |  |  |  |
| 3 | `put(al,2)` | log-A adds `put al 2` | ? | S1 |
| 4 | `put(cy,3)` | log-A adds `put cy 3` | ? (full) | S1 |
| Flush |  | ? | ? | S1, S2: ? |
| 5 | `put(bo,9)` | ? | ? | ? |
>
> **(a)** Power fails just after the "OK" for step 3, before step 4. What is guaranteed after restart, and what is in doubt?
>
> **(b)** Instead, power fails just after the "OK" for step 5. What is guaranteed, and what is in doubt?

> [!check]- Answer & Why
>
| Step | Current log | Memtable afterwards | SSTables |
| --- | --- | --- | --- |
| 2 | log-A adds `del di` | al=6, di=DEL | S1 |
| 3 | log-A has 3 entries | al=2, di=DEL | S1 |
| 4 | log-A has 4 entries | al=2, cy=3, di=DEL | S1 |
| Flush | log-A deleted, log-B empty | empty | S1, S2: al=2, cy=3, di=DEL |
| 5 | log-B: `put bo 9` | bo=9 | S1, S2 |
>
> **(a)** Guaranteed: S1, plus the two log entries synced by the timer, so `al=6` and `di` deleted. In doubt: `al=2`. It was acknowledged, but written after the last sync. "In doubt" means it may survive, because the OS can write cached data out on its own.
>
> **(b)** Guaranteed: S1 and S2, because the flush synced S2. So `al=2`, `cy=3` and `di` deleted are safe. In doubt: `bo=9`, which exists only in the unsynced log-B and in memory. If it is lost, the remaining record for `bo` is `bo=1` in S1.
>
> Note that the flush made earlier writes safe even though the timer never synced them in the log.

---

### Boundary Conditions & Failure Modes

#### Crashing in the middle of a flush

| Crash point | What recovery finds | Result |
| --- | --- | --- |
| While writing the SSTable, or before its `fsync` | A possibly incomplete file, and the old log | Discard the file and replay the log |
| After the SSTable is synced and recorded, before the log is deleted | A complete SSTable and the old log | Safe: replay repeats the same changes in the same order, giving the same values |
| After the log is deleted | The complete SSTable | Safe |

**The order is essential.** If the store deletes the log before the SSTable is synced, power loss can destroy both copies, including writes that had been synced in the log.

#### Where "synced means safe" needs care

- **A half-written last entry.** A crash can leave only part of an entry in the log. Stores attach a **checksum** (a check value computed from the entry's bytes) to detect this, and typically stop replaying at the first damaged entry.
- **No "OK" does not mean no write.** The power can fail after the `fsync` but before the reply leaves. The client saw no "OK", yet the write reappears on replay.
- **A failed `fsync`.** The store must not reply "OK" as though the sync had worked.
- **Hardware that misreports.** If a drive says data is stable while it is still in a volatile cache, the guarantee is broken.
- **A destroyed disk.** `fsync` protects against losing power, not against losing the device.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: trace from scratch  
> The store is empty. The memtable is full at **2 keys**. The log is `fsync`ed before every "OK".
>
> Operations: `put(x,1)`, `delete(y)`, `put(x,5)`, `put(x,8)`, `put(z,3)`, `delete(x)`.
>
> Note that `y` has never been written.
>
> - **(a)** Give the final contents of every SSTable, the current log and the memtable.
> - **(b)** Does the value 5 appear in any SSTable?
> - **(c)** How many records about `x` are on disk at the end?
> - **(d)** Power fails after the last "OK". How is the memtable rebuilt?

> [!check]- Answer & Why  
> **(a)**
>
> - After `put(x,1)` and `delete(y)`, the memtable holds 2 keys and is flushed. **S1: x=1, y=DEL**. The store does not check whether `y` exists; it records the tombstone.
> - `put(x,5)` then `put(x,8)` change the same key, so the memtable still holds 1 key.
> - `put(z,3)` fills it. **S2: x=8, z=3**.
> - `delete(x)` goes to the **current log: `del x`** and the **memtable: x=DEL**.
>
> **(b)** No. The 5 was replaced by 8 in the memtable before the flush. It was in the second log, which was deleted after S2 was synced.
>
> **(c)** Three: `x=1` in S1, `x=8` in S2 and `del x` in the current log. Files are not edited, so the older records remain.
>
> **(d)** S1 and S2 are already safe. Replaying the current log puts `x=DEL` back into the memtable. `x` stays deleted.

> [!question] Problem 2: transfer to a bug report  
> A shopping-cart service uses an LSM store. An old, synced SSTable contains `lamp=1`. The log is written with `write()` before each "OK", and a timer runs `fsync` on it at t = 0, 5 and 10 seconds. The memtable starts empty.
>
| Time | Event |
| --- | --- |
| t = 3 | `put(rug,1)`, "OK" |
| t = 5 | timer syncs the log |
| t = 6 | `delete(lamp)`, "OK" |
| t = 7 | `put(desk,1)`, "OK" |
| t = 8 | crash |
>
> - **(a)** What can be lost if the crash is a killed process? If it is a power cut?
> - **(b)** A colleague's flush code runs at t = 7.5. It `write()`s the new SSTable, **deletes the log**, and plans to `fsync` the SSTable a few seconds later. How do your answers change?
> - **(c)** State the fixes needed so that every "OK" survives a power cut.

> [!check]- Answer & Why  
> **(a)** Killed process: nothing is lost. All three entries are at least in the page cache, so replay recovers them. Power cut: `rug=1` is guaranteed by the t = 5 sync. The delete and `desk=1` are in doubt. If the delete is lost, `lamp` **reappears**, because the old SSTable still holds `lamp=1`.
>
> **(b)** Killed process: still nothing lost, assuming all the SSTable's `write()` calls had completed, since the page cache survives. Power cut: all three writes are now in doubt, **including `rug`**. Its synced copy was in the log, which was deleted before the replacement copy was safe.
>
> **(c)** Two separate fixes. First, `fsync` the log before each "OK", accepting a wait on every write. Second, in the flush, sync the SSTable and its directory, record it as finished and sync that record, and only **then** delete the log. Fixing only one still leaves a way to lose acknowledged writes.

---

### Retention Anchors

**Invariants**

- Every put and delete is appended to the log and applied to the memtable.
- An SSTable is written once and never edited.
- A delete is a write: it stores a tombstone, which is flushed like any entry.
- An old log is deleted only after its contents are safe in a synced SSTable.

**Decision triggers**

| When you are asked... | Do this |
| --- | --- |
| "What happens on an update or delete?" | Add a record to the log and memtable; leave old files unchanged |
| "What does this crash lose?" | Locate each write: process memory, page cache or stable storage |
| "Is an acknowledged write safe?" | Ask when the log is synced relative to the "OK" |
| "Is this flush order correct?" | Check that a safe copy exists at every instant |

**Error traps**

- Treating "OK" as proof the data is on stable storage.
- Treating a process crash and a power cut as the same event.
- Removing a key from the memtable instead of storing a tombstone.
- Dropping tombstones during a flush.
- Assuming unsynced data is *certainly* lost. It is only *not guaranteed*.

**Next:** one key can now have records in the memtable and in several SSTables. The next unit shows how a read finds the right one.
