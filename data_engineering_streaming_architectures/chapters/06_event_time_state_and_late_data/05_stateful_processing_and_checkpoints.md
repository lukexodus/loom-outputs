## Stateful Processing and Checkpoints

### Advance Organizer

**Where this fits.** You know how to assign records to event-time windows and decide when a window is done. Those decisions need memory: counts, totals, and how far event time has progressed. This unit is about keeping that memory correct when the process holding it crashes.

**Prerequisite refreshers**

- **State is a fold over the log:** the current answer is what you get by applying an update function to every record in order, like an accumulator loop.
- **Watermarks:** a watermark is the pipeline's working claim that event time has progressed to $W$, so records older than $W$ are no longer expected.
- **Effectively-once sinks:** replay does no harm if results and input progress commit together, or if writing a result twice has the same effect as once.
- **Kafka transactions:** output records and input offsets can become visible together or not at all to a read-committed consumer.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Worker | A running process that reads records and computes |
| State | What the worker must remember between records |
| Durable | Still there after the process crashes |
| Next offset | The position of the first record not yet included |
| Sink | The place where results are written |

> [!question] Entry Prediction  
> A worker reads this one-partition log and keeps a running total per shop.
>
| Offset | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Shop | A | B | A | C | B | A | C | B |
| Amount | 10 | 5 | 20 | 7 | 15 | 1 | 3 | 2 |
>
> After offset 2 it saved **only the totals**: `{A: 30, B: 5}`. It crashed after processing offset 4. On restart it loads those totals.
>
> Predict the final totals if it resumes at (a) offset 0, (b) offset 5, (c) offset 3. Which is correct, and how would the worker know to choose it?

> [!check]- Answer & Why
>
| Resume at | A | B | C | What went wrong |
| --- | --- | --- | --- | --- |
| 0 | 61 | 27 | 10 | Offsets 0–2 counted twice |
| 5 | 31 | 7 | 3 | Offsets 3–4 lost |
| **3** | **31** | **22** | **10** | Correct |
>
> The saved totals already include offsets 0–2 and nothing later, so only offset 3 matches them. The totals alone do not say this. **The position has to be saved with the state.**

### Intuition to Formalism (Concreteness Fading)

#### Concrete: each key has its own memory

The shop totals form a dictionary. A record for shop `B` reads and changes only the entry for `B`. This is **keyed state**: state divided by a key, where each record touches only the entry for its own key.

With several workers, all records for one key must reach the same worker (key-to-partition routing, or a shuffle by key). Otherwise two workers would each hold a partial total for `B`.

```mermaid
flowchart LR
    L["Input records"] -->|"route by key"| W1["Worker 1<br/>state: A, C"]
    L -->|"route by key"| W2["Worker 2<br/>state: B"]
```

#### Concrete: save the totals and the position together

A **checkpoint** is a durable saved copy of the state **plus the input offsets that state reflects**, recorded as one unit.

The worker below checkpoints after every 3 records and crashes after processing offset 6.

#### Worked Example

| Step | Totals in memory | Latest checkpoint (totals, next offset) | Why |
| --- | --- | --- | --- |
| Process 0, 1, 2 | A30 B5 | A30 B5, **3** | Totals cover offsets below 3 |
| Process 3, 4, 5 | A31 B20 C7 | A31 B20 C7, **6** | Both parts advance together |
| Process 6 | A31 B20 **C10** | unchanged | Memory is now ahead of durable storage |
| Crash | lost | A31 B20 C7, **6** | Only the checkpoint survives |
| Restore | A31 B20 C7 | same | Load totals **and** seek to offset 6 |
| Replay 6 | A31 B20 C10 | same | Offset 6 was not in the restored totals |
| Process 7 | A31 **B22** C10 | same | Normal processing resumes |

One record (offset 6) is processed twice, but it is counted **once in the final state**. The first effect on C was discarded with the lost memory.

#### Run it

This script imitates durable storage with a returned tuple. It demonstrates the recovery logic, not disk safety.

```python
log = [("A",10),("B",5),("A",20),("C",7),("B",15),("A",1),("C",3),("B",2)]

def run(state, start, crash_after=None):
    checkpoint = None
    for offset in range(start, len(log)):
        key, amount = log[offset]
        state[key] = state.get(key, 0) + amount
        if (offset + 1) % 3 == 0:
            checkpoint = (dict(state), offset + 1)  # copy of state + position
        if offset == crash_after:
            return checkpoint                       # memory is lost here
    return state

saved = run({}, 0, crash_after=6)
print(saved)        # ({'A': 31, 'B': 20, 'C': 7}, 6)
totals, next_offset = saved
print(run(dict(totals), next_offset))  # {'A': 31, 'B': 22, 'C': 10}
```

#### Faded Example

> [!question] Complete the trace  
> Use the same log. Now checkpoint after every **4** records, and crash after processing offset 5.
>
> 1. What does the latest checkpoint contain?
> 2. How many records are processed a second time?
> 3. What are the final totals after offset 7?

> [!check]- Answer & Why
>
> 1. `{A: 30, B: 5, C: 7}` with next offset **4**, taken after offsets 0–3.
> 2. **Two:** offsets 4 and 5. Memory had reached next offset 6, and $6 - 4 = 2$.
> 3. `{A: 31, B: 22, C: 10}`. A longer interval means more replay, but the same final state.

#### Abstract: the invariant

Let $f$ be the update function, $S_0$ the empty state, and $e_i$ the record at offset $i$. A checkpoint is a pair $(S_n, n)$ that must satisfy:

$$
S_n = \text{fold}(f,\ S_0,\ [e_0, \dots, e_{n-1}])
$$

Recovery continues the same fold from $(S_n, n)$. This is the log-fold idea with a saved intermediate answer, so you do not restart from offset 0.

With several partitions, the checkpoint holds **one next offset per input partition**, such as `{p0: 120, p1: 95}`.

If $p$ is the next offset in memory at the crash, a partition replays $p - n$ records.

### First-Principles Mechanism & Misconceptions

#### When recovery gives the right state

| Condition | Why it is needed | What breaks without it |
| --- | --- | --- |
| State and offsets are saved atomically | They describe the same prefix of the log | Records are lost or counted twice |
| The log still holds offset $n$ onward | Replay needs the records | Retention has removed part of the input |
| Processing is deterministic | Replay must make the same decisions | Recovered state can differ |
| State follows its key | A restored key must receive its later records | Totals split across workers |
| All decision-making memory is saved | The next decision depends on it | Behavior changes after restart |

The last row includes dictionaries, open windows, seen event IDs, and watermark information such as the maximum event time seen.

Determinism has a practical limit. With several partitions, replay may interleave them differently. Sums are unaffected, but watermark progress can differ, so a borderline record may be on time in one run and late in another. Rules based on the wall clock have the same problem.

#### Misconception 1: "Saving the state is enough"

A weaker version says, "I save both, just separately."

> [!question] Predict  
> The durable data is at totals `{A:30, B:5}` and next offset 3. The worker reaches offset 5 and starts saving. It writes one item, crashes, and has not written the other. What happens if the totals were written first? If the offset was written first?

> [!check]- Answer & Why  
> **Refute** by running both orders through offset 7.
>
| What survived | A | B | C | Result |
| --- | --- | --- | --- | --- |
| New totals, old offset 3 | 32 | 37 | 17 | Offsets 3–5 counted twice |
| Old totals, new offset 6 | 30 | 7 | 3 | Offsets 3–5 lost |
| Both new, offset 6 | 31 | 22 | 10 | Correct |
>
> **Repair:** neither ordering is safe. Both must commit as one unit.

In Postgres, one transaction does this:

```sql
BEGIN;
INSERT INTO shop_total (shop, total)
VALUES ('A', 31), ('B', 20), ('C', 7)
ON CONFLICT (shop) DO UPDATE SET total = EXCLUDED.total;

INSERT INTO stream_position (partition_id, next_offset)
VALUES (0, 6)
ON CONFLICT (partition_id) DO UPDATE SET next_offset = EXCLUDED.next_offset;
COMMIT;
```

On restart, read `stream_position` and seek there. Do not rely on a separately committed consumer offset.

Stream engines apply the same rule with their own storage. Spark Structured Streaming and Flink checkpoint state along with source positions. Kafka Streams records state changes in a changelog topic, and with exactly-once processing enabled it commits those changes, outputs, and input offsets in one transaction.

#### Boundary: restoring state does not unsend output

Suppose the worker writes to a sink after each record. It sent `C = 10` for offset 6, then crashed. Replay sends a result for offset 6 again.

| Sink behavior | Effect of replaying offset 6 | C in sink |
| --- | --- | --- |
| Append a row `(C, 10)` | A second identical row | Listed twice |
| Add 3 to the stored total | Increment applied again | **13, wrong** |
| Upsert `total = 10` by shop | Same value written again | 10, correct |
| Transaction with the checkpoint | The first attempt never committed | 10, correct |

A checkpoint protects the **engine's state**. The sink still needs to be idempotent or transactional.

Two costs remain. An upsert sink can briefly show an older value while replay catches up. A sink that commits only with each checkpoint delays visible output by up to about one checkpoint interval, plus commit time.

#### State expiry: deciding what to forget

Window state is keyed by **(key, window)**. Every new window creates new entries.

**State expiry** is a rule for removing an entry from state. For event-time windows, a safe rule under your lateness policy is to remove it when:

$$
W \ge \text{window end} + \text{allowed lateness}
$$

Trace: 10-minute tumbling windows, out-of-orderness bound of 2 minutes, allowed lateness of 5 minutes, one partition. Window `[10:00, 10:10)` expires at $W = 10{:}15$.

| Arrives (shop, event time) | Watermark after | Action on window 10:00 | State held afterward |
| --- | --- | --- | --- |
| A, 10:03 | 10:01 | count A | A@10:00=1 |
| B, 10:08 | 10:06 | count B | A@10:00=1, B@10:00=1 |
| A, 10:12 | 10:10 | emit A=1, B=1 | both, plus A@10:10=1 |
| B, 10:09 | 10:10 | late but allowed: emit revised B=2 | A@10:00=1, B@10:00=2, A@10:10=1 |
| A, 10:17 | 10:15 | **expire window 10:00** | A@10:10=2 |
| B, 10:04 | 10:15 | too late: side output | A@10:10=2 |

Now suppose a checkpoint after the fifth record omits the maximum event time. After restart, `B, 10:04` sets the watermark to 10:02. It looks on time, creates a new `B@10:00 = 1`, and could later overwrite the correct result of 2. **The watermark is part of the state.**

#### Misconception 2: "State can grow without bound at no cost"

> [!question] Predict  
> A pipeline keeps one 100-byte entry per session ID and never removes any. It sees 1,000,000 new sessions per day. Each checkpoint writes the full state at 100 MB/s. What happens after one day and after one year?

> [!check]- Answer & Why  
> **Refute** with arithmetic (decimal units, ignoring storage overhead).
>
| Age | State size | Time to write it once |
| --- | --- | --- |
| 1 day | 100 MB | 1 second |
| 365 days | 36.5 GB | 365 seconds, about 6 minutes |
>
> Memory or disk use grows, checkpoints slow down, and restoring takes longer. A 60-second checkpoint interval can no longer be met with this design.
>
> **Repair:** define when an entry stops mattering and expire it. Some engines save only changes since the last checkpoint, which reduces writing but does not stop the state from growing.

Expiry can change results. If you expire a session after 30 idle minutes, an event arriving later starts a fresh entry. That is a business rule you must state, not just a memory setting. Some state, such as a lifetime balance per account, must not be expired merely because it is idle.

### Contrasting Cases

| Pipeline | Keyed state | Checkpoint needs | Expiry |
| --- | --- | --- | --- |
| Keep only payments above 100 (**non-example**) | None | Input offsets | Nothing to expire |
| Lifetime total per shop | shop → total | Totals and offsets | Not while the shop may return |
| Count per shop per 10 minutes | (shop, window) → count | Counts, event-time progress, offsets | After end plus allowed lateness |
| Remove duplicate events | event ID → seen | Seen IDs and offsets | After a chosen duplicate horizon |

- The **filter** is stateless: each decision uses only the current record. It can still send duplicate output on replay.
- The **lifetime total** grows with the number of distinct shops, not the number of payments.
- The **windowed count** keeps creating keys as time passes, even with the same shops.
- **Deduplication** has a real trade-off: once an ID is forgotten, a later copy looks new.

#### The checkpoint interval trade-off

A shorter interval means less replay but more frequent saving work. A longer interval means the reverse. Changing the interval does not fix a mismatched state and offset.

### Exit Check (Unassisted Production)

Write your answer before opening each key.

> [!question] 1. Mechanism recall  
> From memory, state what a checkpoint contains, the recovery steps, and one thing recovery does **not** guarantee.

> [!check]- Answer & Why  
> It contains the state and the next offset for every input partition, saved as one unit. Recovery loads the latest complete checkpoint, seeks to those offsets, and replays. It does not remove output already sent. The state and offsets must match because replay adds exactly the records that the restored state lacks.

> [!question] 2. Discrimination  
> Which design recovers correct totals?
>
> - **X:** save totals to a file every 100 records; Kafka auto-commits offsets every 5 seconds.
> - **Y:** save totals and offsets in one Postgres transaction every 100 records; restart from those offsets.
> - **Z:** commit offsets to Kafka, then save totals.

> [!check]- Answer & Why  
> **Y**, given retained input and deterministic processing.
>
> X saves on two unrelated schedules, so it can lose records or count them twice. Z has a crash gap: offsets advance while totals stay old, so records are lost.

> [!question] 3. Novel transfer  
> A job counts logins per user from two partitions.
>
> - p0: `[ana, ana, cy, ana]`
> - p1: `[ben, ben, dee, ben]`
>
> The checkpoint has next offsets `{p0: 2, p1: 3}`. The job processed all eight records, then crashed. Its sink ran `n = n + 1` for each record, separately from the checkpoint.
>
> Give the restored state, the number of replayed records, the final engine state, and the final sink values. Then propose a fix.

> [!check]- Answer & Why
>
> - **Restored:** ana 2, ben 2, dee 1.
> - **Replayed:** $(4-2) + (4-3) = 3$ records: `cy`, `ana`, `ben`.
> - **Final engine state:** ana 3, ben 3, cy 1, dee 1.
> - **Sink:** ana **4**, ben **4**, cy **2**, dee 1.
>
> The engine state rolled back, but the sink did not. Either upsert the absolute count from engine state, or commit the increments and offsets in the same sink transaction.

> [!question] 4. State expiry  
> A pipeline forgets event IDs 1 hour after first seeing them. A producer resends a payment 3 hours later with the same stable ID. What happens? Would a checkpoint prevent it?

> [!check]- Answer & Why  
> The payment is accepted again because its ID has expired. A checkpoint would not help: it faithfully restores a state in which the ID is absent. Use a longer expiry that covers the possible resend delay, or enforce uniqueness in a durable sink keyed by event ID. Either choice costs storage.

> [!question] 5. Spiral link  
> Explain how a checkpoint relates to "state is a fold over the log" and to committing sink results with progress.

> [!check]- Answer & Why  
> A checkpoint is a partial result of the fold, labelled with where the fold stopped. Recovery resumes it instead of starting over. Committing sink results with progress applies the same atomicity rule to externally visible results: the recorded position must describe exactly what has taken effect.

### Retention Anchors

**Primitives**

- **Keyed state:** memory divided by key; each record updates its key's entry.
- **Checkpoint:** state plus the matching next offset for every input partition.
- **State expiry:** the rule for when an entry can be forgotten.

**Causal edges**

- Matching state and offsets → replay rebuilds the lost part of the fold.
- State saved ahead of offsets → double counting.
- Offsets saved ahead of state → lost records.
- Replay + increment or blind append → repeated output effects.
- New keys without expiry → larger state → slower checkpoints and restores.
- Expiry that is too early → late or duplicate records can change results.

**Refuted misconceptions**

- "Saving state is enough." You also need the input positions it reflects.
- "State can grow for free." It costs storage and recovery time.
- "Restoring a checkpoint undoes output." It restores the engine's state only.

**One-line model:** load the pair, seek to its offsets, replay the rest, and check separately what the sink already received.
