## The Write-Ahead Rule

### Advance Organizer

In the previous unit (The Durability Path), you learned that `write` only places bytes in the kernel's page cache, while a successful `fsync` puts the file's data on storage that survives power loss, and a newly created file also needs its directory synced.

This unit answers the next question: **in what order** should a server record a change, sync it, make it take effect, and tell the client? The next unit covers how to lay out each record in the file.

Here is the kind of bug at stake. A wallet service replies `OK` to a deposit, loses power, restarts, and the money is gone. Every line of the handler was correct C. Only the order was wrong.

| Term | Plain meaning here |
| --- | --- |
| **Log** | A file that you only add to, at the end |
| **Apply** | Change the in-memory data that requests read |
| **Acknowledge (reply)** | Tell the client "OK, done" |
| **Durable** | On storage that survives power loss (`fsync` returned success) |
| **Recovery** | Startup code that rebuilds memory by reading the log |
| **Crash point** | The instant, between two steps, where the machine stops |

**Assumptions for this unit:**

- A crash means power loss.
- Data lives in memory and is rebuilt at each restart by reading the whole log from the start, beginning with the initial data.
- Each log record survives either whole or not at all. Real files do not promise this, and the next unit deals with it.
- The storage device honors `fsync`.

> [!question] Entry Prediction  
> Two handlers run the same four steps on every request.
>
> - **A:** apply → write log → fsync → reply
> - **B:** write log → fsync → apply → reply
>
> All four steps happen in both. Are A and B equivalent? Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> They are not equivalent. "All four steps happen" is true only if nothing interrupts them. In A, the new value can be read by other requests before any durable trace of it exists. A crash at that moment takes back something that someone has already seen.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a fast handler that loses money

Account 7 holds 100. A client deposits 30. Someone noticed that `fsync` is slow and moved it after the reply:

```c
pthread_mutex_lock(&m);
balance[id] += amt;              /* apply  */
pthread_mutex_unlock(&m);
send(fd, "OK\n", 3, 0);          /* reply  */
write(logfd, rec, len);          /* log    */
fsync(logfd);                    /* sync   */
```

(Error and partial-write handling are omitted to show the order.)

Without a crash, this passes every test. Now stop the machine right after `send`:

1. The client has been told `OK`.
2. Memory held 130, and memory is now erased.
3. The log holds nothing about the deposit.
4. Recovery rebuilds a balance of 100.

The server made a promise and kept no means of honoring it.

#### Representational: put a crash in every gap

The safe order is **log → sync → apply → reply**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server memory
    participant D as Stable storage
    C->>S: deposit 30
    Note over S,D: Crash here - nothing promised
    S->>D: write record (may sit in page cache)
    Note over S,D: Crash here - record may or may not survive
    S->>D: fsync
    D-->>S: success, record is durable
    Note over S,D: Crash from here on - recovery finds the record
    S->>S: apply, balance 100 to 130
    S-->>C: OK
```

| Crash point (safe order) | Client heard | Balance after restart | Promise broken? |
| --- | --- | --- | --- |
| Before write | nothing | 100 | No |
| After write, before fsync | nothing | 100 or 130 | No |
| After fsync, before apply | nothing | 130 | No |
| After apply, before reply | nothing | 130 | No |
| After reply | OK | 130 | No |

Look at rows 3 and 4. The deposit survives even though the client heard nothing. The promise runs in one direction: **`OK` means the change is there. Silence means the client does not know.**

#### Abstract: the rule

Three ideas make up the rule.

- A **redo record** is a log entry that describes one change completely enough for recovery to perform it again, such as `deposit account=7 amount=30`.
- The **write-ahead invariant** (an invariant is a statement that must hold at every instant) says that a change has no effect anyone can rely on until its redo record is durable.
- **Acknowledge after durable** means sending success only after the `fsync` covering that record has returned success.

For every change $c$:

$$
\text{visible}(c) \Rightarrow \text{durable}(c) \qquad\qquad \text{acknowledged}(c) \Rightarrow \text{durable}(c)
$$

Read $\Rightarrow$ as "only if the right side is already true". **Visible** means another request can read the change or act on it.

#### The procedure for judging any ordering

1. List the steps in the order they execute, including lock and unlock.
2. Place a crash in every gap.
3. At each gap, ask two questions: what has anyone outside learned, and what is certainly on stable storage?
4. If someone learned of a change that might not be on stable storage, the ordering is broken.

#### Worked example: "I wrote it to the log first, so I'm safe"

Proposed order: **write → apply → reply → fsync**.

| Step of analysis | Reasoning |
| --- | --- |
| Crash after write | Nobody has learned anything, so either outcome is acceptable. |
| Crash after apply | No lock is mentioned, so assume other requests can read 130. The record may still be only in the page cache. A reader could have seen a value that disappears. **Broken.** |
| Crash after reply | The client heard `OK`. The page cache is erased by power loss, so the record may be gone. **Broken.** |
| Crash after fsync | The record is durable, so this gap is safe. |
| Verdict | `write` established the order inside the file but not survival. Move `fsync` to directly after `write`. |

Notice the word **may**. The kernel might have flushed the page on its own before the crash. An ordering is broken if *any* possible outcome breaks the promise, even if most crashes happen to turn out fine.

#### Faded example: your turn on the second half

A developer shortens the lock hold time:

`lock → write → apply → unlock → fsync → reply`

> [!question] Find the breaking crash point  
> The first gap analysis is done for you: a crash between `write` and `apply` is safe, because nobody has learned anything.
>
> Name the gap that breaks, say who learned what, and say whether the depositing client's promise is the one violated.

> [!check]- Answer & Why  
> The break is between `unlock` and `fsync` returning. Another thread takes the lock, reads 130, and reports it to a second client. Power then fails, the unsynced record is lost, and recovery shows 100.
>
> The depositor's promise is intact, since no `OK` was sent to them. The **reader** was told about money that no longer exists. This violates $\text{visible}(c) \Rightarrow \text{durable}(c)$. Checking only the writer's reply is not enough.

### First-Principles Mechanism & Misconceptions

#### Why order matters

A crash treats each kind of effect differently:

| Effect of a step | What a power loss does to it |
| --- | --- |
| Change in memory | Erased |
| Bytes written but not synced | May survive or vanish |
| Bytes synced successfully | Kept |
| Reply already delivered, or value already read by a client | Cannot be recalled |

The danger lies between the last row and the first two: knowledge that has left the server cannot be undone, while the server's own copy can be. Recovery cannot repair this, because its only input is what reached stable storage. So the durable copy must exist **before** the knowledge leaves.

#### Misconception: "Update then log is equivalent, because both happen"

**Predict.** Under this belief, `apply → log → fsync → reply` should be safe, since the reply still comes last.

**Refute.** Put a concert service with one seat left through it, with the apply step under a lock and the logging after unlock. Thread 1 applies "seat sold to Ana". Thread 2 reads the map and tells Ben "sold out". Power fails before Thread 1 logs. After restart the seat is free, yet Ben was turned away because of a sale that never durably happened.

A second failure needs no crash at the machine level: if the log `write` fails because the disk is full, memory already holds a change that the log does not.

**Repair.** A crash does not reorder your steps. It **cuts the list short**. Two orderings with the same steps leave different things behind when cut, so judge an ordering by every place it can be cut, not by its final result.

#### Boundary conditions

- **Killing the process is a weaker test.** After `kill -9`, the kernel and its page cache are still running, so unsynced writes are not lost. A missing `fsync` stays hidden.
- **If `fsync` fails,** do not apply and do not reply `OK`. Stop the process, as in the previous unit.
- **Decide before you log.** Check that the request is valid (for example, enough funds for a withdrawal) before writing its record. Otherwise recovery may perform a change you rejected.
- **Log decisions, not wishes.** If the server picks a random token or an expiry time, store the chosen value. Re-running the choice during recovery gives a different answer.
- **TCP is not your acknowledgment.** TCP's internal acknowledgment says the receiving kernel accepted the bytes. It says nothing about whether your program read, logged, or applied them. Only your reply, sent after `fsync`, can say that.

#### Spiral link: the critical section

In the critical-section unit (ch03.it03), you moved work out from under a lock while protecting an invariant. The invariant now spans memory **and** the log: the order of records must match the order in which changes are applied, and no reader may see an unsynced change.

A simple correct version:

```c
/* parse the request and build rec BEFORE locking */
pthread_mutex_lock(&m);
if (!account_exists(id)) {                 /* decide first */
    pthread_mutex_unlock(&m);
    send_all(fd, "ERR\n", 4);
    return;
}
if (append_all(logfd, rec, len) != 0 ||    /* log: loops on partial writes */
    fsync(logfd) != 0)                     /* sync */
    abort();
balance[id] += amt;                        /* apply */
pthread_mutex_unlock(&m);
send_all(fd, "OK\n", 3);                   /* reply */
```

Parsing, building the record, and replying sit outside the lock. The `fsync` stays inside, and that is costly. If `fsync` takes 2 ms (an assumed figure), one lock allows at most $1 / 0.002 = 500$ writes per second, no matter how many threads you add. Readers of the balances also wait during the sync. This version is correct but slow. Making it faster must preserve both halves of the invariant.

### Contrasting Cases

| Case | Order or design | Verdict | What decides it |
| --- | --- | --- | --- |
| Key-value `PUT` | log `set k=v` → fsync → apply → reply | Safe | Durable before visible and before acknowledged |
| Login session | log `create session` → fsync → generate token → apply → reply | **Broken** | The record lacks the token, so recovery cannot recreate the session the client holds |
| Login session, repaired | generate token → log token and expiry → fsync → apply → reply | Safe | The record captures the decision |
| Database that keeps data in disk pages | log → fsync → reply, changed page written to disk later | Safe, given recovery redoes from the log | The record is durable before the page is overwritten on disk |
| **Non-example:** access log | reply → append `"deposit request from 10.0.0.4"` | Not a write-ahead log | Nothing is rebuilt from it, and it promises nothing about state |

The access log and the write-ahead log are both append-only files. The difference is the job: recovery **depends** on a write-ahead log to reconstruct what the server promised.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the write-ahead invariant and explain why a reply must wait for `fsync` and not just for `write`.

> [!check]- Answer & Why  
> No change may be visible or acknowledged until its redo record is durable. `write` leaves the bytes in the page cache, which power loss erases. A reply cannot be recalled, so if it goes out before `fsync` succeeds, the client can hold a promise that recovery has no record to honor.

> [!question] 2. Discrimination  
> Which of these break under a crash? Judge each one.
>
> - **P:** fsync → write → apply → reply
> - **Q:** lock → write → apply → fsync → unlock → reply (all readers use the same lock, and a failed fsync aborts)
> - **R:** write → fsync → reply → apply

> [!check]- Answer & Why  
> **P breaks.** The sync runs before the record exists in the file, so it does not cover that record. A crash after the reply can lose it. The presence of `fsync` proves nothing without its position.
>
> **Q is safe.** Apply comes before sync, but no other thread can observe the change until the lock is released, and by then the record is durable. A crash earlier erases the memory change along with everything else. The rule is about observable effects, not the order of source lines. This reasoning would fail if the data were on disk or readable without the lock.
>
> **R is crash-safe but still wrong.** The record is durable before the reply, so recovery keeps the change. In the running server, however, a client can receive `OK`, read immediately, and see the old value. That is a visibility bug, not a durability bug.

> [!question] 3. Novel transfer  
> An ingest service reads an event from a TCP socket, pushes it onto a bounded queue, and replies `accepted`. A writer thread pops events, writes them to a log, and calls `fsync`. The producer deletes its copy when it sees `accepted`. The queue never overflows. Find the failing crash point and repair the design.

> [!check]- Answer & Why  
> Crash after `accepted` but before the writer's `fsync` returns. The event is in the queue (memory) or the page cache, both lost, and the producer has deleted its copy. A bounded queue protects memory use and provides backpressure, but it gives no durability.
>
> Repair: send `accepted` only after the `fsync` covering that event has succeeded. For example, the queued item can carry the connection to answer, and the writer replies after syncing. Anything that reads or processes events must also see only synced ones.

> [!question] 4. Spiral link  
> To shorten lock hold time, a developer uses one lock for the append, releases it, syncs, and takes a second lock to apply. Two threads run `set x=1` and `set x=2`. Every reply follows `fsync`. Construct an interleaving in which a restart changes the value of `x`.

> [!check]- Answer & Why  
> Thread A appends `x=1`. Thread B appends `x=2`. Both sync. B takes the apply lock first and sets `x=2`. A then sets `x=1`. The running server shows 1, and clients can read it. After a restart, recovery follows log order and ends with `x=2`.
>
> Both records were durable before anyone saw them, so sync timing is not the problem. Log order and apply order diverged because the critical section was split across an invariant that needed both steps to happen in one order.

### Retention Anchors

**Primitives**

- **Redo record:** enough information to perform the change again.
- **Write-ahead invariant:** durable before visible.
- **Acknowledge after durable:** `fsync` succeeds, then `OK`.

**Causal edges**

- A reply or a read cannot be recalled → the durable record must come first.
- A crash cuts the step list short → test every gap.
- `write` without `fsync` → survival is uncertain → promise nothing yet.
- Log order differs from apply order → recovered state differs from the state clients saw.
- `fsync` under a lock → correct ordering, but hold time caps throughput.

**Refuted**

- "Update then log is the same because both happen." A crash can separate them.
- "It's in the log once `write` returns." It may only be in the page cache.
- "TCP acknowledged it, so it was processed." TCP does not know what your program did.
- "`OK` was not received, so nothing changed." The change may be durable already.
