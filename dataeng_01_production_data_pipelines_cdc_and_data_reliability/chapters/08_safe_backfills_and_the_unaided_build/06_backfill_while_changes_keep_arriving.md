## Backfill While Changes Keep Arriving

### Advance Organizer

In the previous unit you built a **shadow table**: a second copy that you fill, validate and then swap in. That plan has one hard part. Filling it takes a while, and the application keeps inserting, updating and deleting rows the whole time.

You need three earlier ideas:

- **Reading existing rows:** a change stream only reports rows that *change*, so untouched rows must be read from the table itself (the missing-customers incident).
- **Version guard:** the target stores the log position behind each key's value and rejects anything that is not newer.
- **Tombstone:** a delete leaves a "deleted at position N" record, so older data cannot bring the row back.

**The problem solved here:** copy history in small pieces while live changes flow, without overwriting a newer value or reviving a deleted row.

This unit assumes a PostgreSQL-like source, change events that carry the whole new row, and one program that both reads chunks and reads the log.

> [!question] Entry Prediction  
> A backfill reads customers 101–104 into memory. Before it writes them to the shadow table, the live change reader applies two newer changes there: customer 102 moves from `free` to `pro`, and customer 103 is deleted. The backfill then writes its four rows with a plain upsert (insert, or overwrite if the key exists).
>
> What does the shadow table hold for 102 and 103? Must you stop application writes to prevent this?

> [!check]- Answer & Why  
> Customer 102 is back to `free`, and customer 103 exists again. The backfill's copy was taken earlier but written later, so **write order disagreed with source order**.
>
> Stopping application writes would avoid the race, but it causes an outage and is unnecessary. You only need to control how the *pipeline* combines the two inputs.

### Concrete-to-Abstract Model

#### The broken run

| Step | What happens | Shadow 102 | Shadow 103 |
| --- | --- | --- | --- |
| 1 | Backfill reads the chunk into memory | — | — |
| 2 | Live reader applies `102 → pro` | `pro` | — |
| 3 | Live reader applies `delete 103` | `pro` | deleted |
| 4 | Backfill upserts its old copy | **`free`** | **`pro`, revived** |

A **chunk** is a small batch of rows read in primary-key order, using the keyset pagination you already know.

The source changes for 102 and 103 have already been consumed. Unless those rows change again, the shadow table stays wrong.

#### Fence the read with two markers

The backfill cannot tell exactly when, relative to other commits, its `SELECT` saw each row. It can, however, put a fence on each side of the read.

1. Write a **low marker**: update a one-row table in the source with a unique token, then commit.
2. Read the chunk into a memory buffer.
3. Write a **high marker** the same way.
4. Read the change log in order until the high marker appears.

The markers are ordinary database writes, so they appear in the write-ahead log in commit order, among the application's changes. (They are often called *low and high watermarks*. They have nothing to do with event-time watermarks, which concern late events.)

While the reader is between the two markers, it follows one rule: **the live change wins over the chunk read**. Apply the change, and remove that key from the buffer. When the high marker arrives, write whatever remains.

```mermaid
sequenceDiagram
    participant R as Backfill and log reader
    participant S as Source database
    participant L as Change log
    participant T as Shadow table
    R->>S: Commit low marker
    S->>L: pos 500 low marker
    R->>S: SELECT customers 101 to 104
    S-->>R: Buffer all four rows
    Note over S,L: Application keeps writing
    S->>L: pos 510 update 102 to pro
    S->>L: pos 520 delete 103
    R->>S: Commit high marker
    S->>L: pos 530 high marker
    L-->>R: 500 opens the window
    L-->>R: 510 update 102
    R->>T: Apply pro, drop 102 from buffer
    L-->>R: 520 delete 103
    R->>T: Tombstone 103, drop 103 from buffer
    L-->>R: 530 closes the window
    R->>T: Write surviving rows 101 and 104
```

#### Why this is correct

| Where the change sits in the log | Did the chunk read see it? | What protects the result |
| --- | --- | --- |
| Before the low marker | Yes | The chunk row is at least that new |
| Between the markers | Unknown | Drop the chunk row and use the log |
| After the high marker | Unknown or no | The log applies it *after* the chunk row is written |

**Invariant:** once the surviving rows are written at the high marker, every key in that chunk's range matches the source **as of the high marker**. Later log events keep it matching.

This depends on one precondition: a read that starts after the low marker commits must see every change that precedes that marker in the log. A lagging read replica breaks this. Some setups can also log a commit slightly before new reads see it (for example, PostgreSQL waiting on a synchronous standby), so check your engine's guarantee.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one chunk in code

The setup:

- `backfill_marker` already contains one row with `id = 1`, and the table is in the captured publication.
- The shadow pipeline has its own log position, separate from the live pipeline's.
- `apply_guarded` writes only when the incoming position is newer than the stored one. `after=None` means delete and leaves a tombstone.
- `stream`, `is_marker` and `save_checkpoint` stand for code you built in earlier units.

```python
import uuid

def write_marker(source):
    token = str(uuid.uuid4())
    with source.cursor() as cur:
        cur.execute("UPDATE backfill_marker SET token = %s WHERE id = 1", (token,))
    source.commit()                  # the marker enters the log here
    return token

def read_chunk(source, last_id, size):
    with source.cursor() as cur:
        cur.execute(
            "SELECT id, plan FROM customers WHERE id > %s ORDER BY id LIMIT %s",
            (last_id, size))
        rows = cur.fetchall()
    source.commit()                  # keep the read transaction short
    return rows

def backfill_chunk(source, stream, shadow, last_id, size=5000):
    low = write_marker(source)
    rows = read_chunk(source, last_id, size)
    if not rows:
        return None                  # no chunks left
    high = write_marker(source)

    buffer = dict(rows)              # {id: plan}
    low_pos = None
    for event in stream:             # one stream, in commit order
        if is_marker(event, low):
            low_pos = event.position
        elif is_marker(event, high):
            break
        elif event.table == "customers":
            apply_guarded(shadow, event.key, event.after, event.position)
            if low_pos is not None:
                buffer.pop(event.key, None)      # live change wins

    assert low_pos is not None, "never saw the low marker"
    with shadow.transaction():       # rows and checkpoint commit together
        for key, plan in buffer.items():
            apply_guarded(shadow, key, {"plan": plan}, low_pos)
        save_checkpoint(shadow, rows[-1][0], event.position)
    stream.acknowledge(event.position)           # only after the commit
    return rows[-1][0]
```

The shadow connection here is in autocommit mode, so each live event is saved as it is applied.

Why each choice matters:

- **Markers are committed separately, around the read.** An uncommitted marker is not yet a fence.
- **Events before the low marker are applied but do not filter the buffer.** The read already includes them.
- **Chunk rows carry the low marker's position.** Any change inside or after the window is newer, so the guard prefers it.
- **Acknowledgement comes last.** This is your recovery watermark rule: never confirm log progress before the data is durable.

**After a crash:** resume from the last acknowledged position and last completed key, then redo the unfinished chunk with *new* markers. Replayed events and repeated rows are harmless because the sink is idempotent. Duplicate delivery still happens; it just has no extra effect.

#### Faded step: your turn

The next chunk reads ids 105–108, all `free` at first. The `SELECT` runs right after the low marker, before position 610.

| Position | Log entry |
| --- | --- |
| 590 | 105 → `team` |
| 600 | **low marker** |
| 610 | 106 → `pro` |
| 620 | delete 107 |
| 630 | **high marker** |
| 640 | 108 → `team` |

> [!question] Complete the trace  
> Step 1 (done): the buffer is `{105: team, 106: free, 107: free, 108: free}`.  
> Step 2 (done): event 590 comes before the window, so it is applied and the buffer is unchanged.  
> Step 3 (yours): which keys remain in the buffer at position 630?  
> Step 4 (yours): after position 640, what does the shadow table hold for 105–108?

> [!check]- Answer & Why  
> **Step 3:** `{105: team, 108: free}`. Keys 106 and 107 changed inside the window, so their chunk copies are discarded.
>
> **Step 4:** 105 is `team`, 106 is `pro`, 107 is deleted, and 108 is `team`.
>
> Writing `108: free` is safe even though it soon becomes outdated. Event 640 is applied *after* it and has a newer position than 600. At position 630, `free` was correct.

To prove your own build, inject a fault: pause after `read_chunk`, update one buffered row and delete another from a second session, then resume. Run a convergence test comparing keys and values.

#### Catch up, then cut over

Finishing the last chunk does not mean the shadow table is current. **Catch-up before cutover** means the shadow has applied every change up to a chosen log position before consumers switch to it.

The source never stops changing, so "wait for zero backlog" may never happen. Choose a fixed finishing line instead:

```mermaid
flowchart TD
    A[Start the shadow log position] --> B[Copy chunks while applying live changes]
    B --> C[Commit a cutover marker]
    C --> D[Old and shadow appliers both stop at it]
    D --> E{Checks pass at that position}
    E -->|Yes| F[Atomic swap, then resume new applier]
    E -->|No| G[Keep old table and investigate]
```

Only the **appliers** pause. Application writes continue and collect in the log. Consumers see slightly older data during the check, so it must fit your freshness objective.

**Worked catch-up estimate.** The shadow is 900,000 events behind. It applies 4,000 events/s while 1,000 new events/s arrive:

$$
\text{catch-up time}=\frac{\text{backlog}}{\text{apply rate}-\text{arrival rate}}=\frac{900{,}000}{4{,}000-1{,}000}=300\text{ s}
$$

That is 5 minutes. If the apply rate is not higher than the arrival rate, the shadow never catches up.

For rollback, keep the old table *and* a way to bring it current: keep its applier running, or retain the log from its stopping position.

#### Misconception repair

| Tempting belief | Why it fails | Correct rule |
| --- | --- | --- |
| "Stop source writes to backfill safely." | The race is in how the pipeline combines inputs. | Fence each chunk and keep the application running. |
| "The chunk can overwrite what live processing wrote." | An older read can land after a newer change. | Live changes win, and writes are version-guarded. |
| "Matching row counts prove it worked." | Reverting 102 to `free` leaves the count unchanged. | Compare keys *and* values at one source position. |
| "Polling `updated_at` can find changes made during the chunk." | Hard-deleted 103 returns no row to poll. | Use log events, including deletes. |
| "Exactly-once delivery makes retries safe without an idempotent sink." | A crash between writing and acknowledging causes redelivery. | Make the sink idempotent. |

#### Production boundaries

- **One ordered stream.** Markers and row changes must be compared in log order. If they are split across topic partitions first, that order is lost, so merge chunks before splitting.
- **Schema changes.** A column change (DDL) does not arrive as a row event. Check table metadata around each chunk and halt on unexpected changes. Version-aware decoding must handle every record shape the run can meet.
- **Fixed logic.** Pin the transformation code and reference data for the whole run. If either changes, rebuild the shadow table.
- **Partial events.** PostgreSQL can omit an unchanged large value from an update event. Dropping the chunk row could then lose that value, so merge the missing field from the buffer or source design before discarding it.
- **Log retention.** Slow chunks delay log acknowledgement and make the source keep more log. Use small chunks and monitor it.

This marker technique was published by Netflix as **DBLog**, and Debezium's incremental snapshots are based on the same idea.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "A chunk row inside the window might actually be newer than the log event. Why throw it away?" Answer in terms of what you know and what you lose.

> [!check]- Answer & Why  
> You cannot tell from the chunk row whether it was read before or after that change. Keeping it risks restoring old data. Discarding it loses nothing: every later change is in the log, and the log carries the full row or delete. The reader will reach the newest state by applying those events in order.

> [!question] 2. Transfer to a retrieval index  
> You re-embed 200,000 support articles into a shadow search index. Embedding a chunk takes 40 seconds, so after the high marker a teammate hands the surviving rows to a separate worker, while the log reader continues.
>
> Article 7 survives the window. It is then deleted, and the reader applies that delete to the shadow index before the worker finishes. What can go wrong, and how would you prevent it?

> [!check]- Answer & Why  
> The worker can write article 7 after its deletion, reviving it in search results. The marker filter covered changes *up to* the high marker, and this design broke the rule that chunk rows are written before the reader moves past it.
>
> Either of these fixes it:
>
> - Hold the reader at the high marker until the chunk is written. This is simple, but freshness suffers and log retention grows.
> - Stamp the worker's rows with the low marker's position and use a version guard with tombstones. The newer delete then rejects the old write. If the index cannot do a conditional write atomically, you need a component that serializes and guards all writes to it, or the first fix.
>
> A check-then-write in two unprotected steps is not enough, because the delete can occur between them.

> [!question] 3. Plan the cutover  
> After the last chunk, the shadow is 1,200,000 events behind. It applies 3,000 events/s and 2,500 events/s arrive. How long will catch-up take at these rates, and what must happen before the swap?

> [!check]- Answer & Why
>
> $$
> \frac{1{,}200{,}000}{3{,}000-2{,}500}=2{,}400\text{ s}=40\text{ minutes}
> $$
>
> Then commit a cutover marker, have both appliers apply through it and stop, validate at that position, and swap atomically. The estimate alone is not permission to swap, because real rates change. The observed log position is the evidence.

### Retention Anchors

**Core primitives**

- **Low and high markers:** committed log entries that fence one chunk read.
- **Live change wins:** a key changed inside the window is removed from the chunk buffer.
- **Catch-up before cutover:** reach a fixed log position, validate there, then swap.

**Causal edges**

- Older read written later → stale value or revived row.
- Unknown read timing inside the window → trust the log.
- Slow or separate chunk writer → a version guard and tombstones are needed.
- Apply rate at or below arrival rate → no catch-up.

**Boundary conditions**

- The chunk read must include everything logged before the low marker.
- Markers and changes must be seen in one log order.
- This recipe rebuilds current state by key. Sums and counts that add each event need their own safe recomputation, such as overwriting pinned partitions from deduplicated input.
