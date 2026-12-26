## Recovery Watermarks: What Is Safe to Acknowledge?

### Advance Organizer

**The incident.** An online store copies order changes into a finance dashboard. Overnight, the change data capture (CDC) reader crashed and restarted cleanly. In the morning, order 8 is `refunded` in the store database but still `paid` on the dashboard. There are no errors, and the row counts match.

**Where you are.** You have the parts of a pipeline that survives restarts:

- **Partitioned log:** each partition keeps records in order, numbered by offset.
- **CDC reader:** it persists changes first and only then acknowledges them.
- **Commit together:** a sink saves its data and its progress in one transaction.

**The problem this unit solves.** When several pieces of work are unfinished at once, which position is safe to save? And after a crash, what arrives again?

Four terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Durable** | Saved so that it survives a crash |
| **In flight** | Started, but not yet confirmed as finished |
| **Acknowledge** | Tell the earlier stage, "I have this safely; you may move your bookmark past it" |
| **Replay** | Sending or reading something again |

> [!question] Entry Prediction  
> The reader receives four transactions in commit order: 100, 200, 300, 400. (These small numbers stand in for log sequence numbers, or LSNs.) It sends them to the log in parallel. Appends for **100, 200 and 400** are confirmed. **300 is still in flight.**
>
> What is the highest position the reader may safely acknowledge to the source? What happens to 300 if it acknowledges 400 and then crashes?

> [!check]- Answer & Why  
> **200.** Acknowledging a position says "everything up to here is safe," not "this one item is safe."
>
> If the reader acknowledges 400, the source treats 300 as handled. After the restart it sends only transactions after 400. If 300 never reached the log, no later stage can recover it. That is how order 8 lost its refund.

---

### Concrete-to-Abstract Model

#### The concrete case

| Commit position | Change | Partition | Append confirmed? |
| --- | --- | --- | --- |
| 100 | order 7 → `placed` | P0 | yes |
| 200 | order 8 → `paid` | P1 | yes |
| 300 | order 8 → `refunded` | P1 | **no, in flight** |
| 400 | order 7 → `shipped` | P0 | yes |

Partition P0 can answer quickly while P1 is slow, so work **finishes out of order** even though it was **received in order**.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" width="100%" role="img" aria-label="Safe watermark stops before the first unfinished item (svg_diagram)">  
<title>Safe watermark stops before the first unfinished item (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="190" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
<rect x="40" y="55" width="120" height="60" rx="6" fill="`#d7f0d7`" stroke="`#2e7d32`" />  
<rect x="180" y="55" width="120" height="60" rx="6" fill="`#d7f0d7`" stroke="`#2e7d32`" />  
<rect x="320" y="55" width="120" height="60" rx="6" fill="`#ffe8c2`" stroke="`#b45f00`" stroke-dasharray="6 4" />  
<rect x="460" y="55" width="120" height="60" rx="6" fill="`#d7f0d7`" stroke="`#2e7d32`" />  
<text x="100" y="80">100</text><text x="100" y="100">done</text>  
<text x="240" y="80">200</text><text x="240" y="100">done</text>  
<text x="380" y="80">300</text><text x="380" y="100">in flight</text>  
<text x="520" y="80">400</text><text x="520" y="100">done</text>  
<line x1="310" y1="32" x2="310" y2="145" stroke="`#c62828`" stroke-width="3" />  
<text x="310" y="22" fill="`#c62828`">safe watermark = 200</text>  
<path d="M40 128 v10 H300 v-10" fill="none" stroke="`#111111`" stroke-width="2" />  
<text x="170" y="162">contiguous completed prefix</text>  
<text x="520" y="140">done, but beyond a hole</text>  
</g>  
</svg>

#### The three new ideas

1. **Contiguous completed prefix.** Start just after your last saved position. Walk forward in order and stop at the first unfinished item. The unbroken run you walked over is the prefix. Here it is 100 and 200.
2. **Recovery watermark.** This is the saved position marking the end of that prefix, like a high-water line. It promises that everything at or before it is durably handled by the next stage.
3. **Restart position.** This is where a stage begins again after a crash, worked out from the saved watermark.

The invariant (a rule that must always hold):

$$
\text{saved watermark} \le \text{end of the contiguous completed prefix}
$$

The two ways of being wrong are very different:

| Saved position is | Result after a crash | Can the sink repair it? |
| --- | --- | --- |
| **Too low** | Some work is replayed | Yes, if applying is idempotent |
| **Too high** | Some work is skipped | No, the sink never receives it |

When unsure, stay low.

#### The rule as code

```python
def advance(watermark, received, done):
    # received: positions after the watermark, in source order
    for pos in received:
        if not done.get(pos, False):
            break              # first hole: stop here
        watermark = pos
    return watermark

done = {100: True, 200: True, 400: True}
print(advance(0, [100, 200, 300, 400], done))   # 200

done[300] = True
print(advance(200, [300, 400], done))           # 400
```

Once 300 finishes, the watermark jumps straight to 400 because the earlier success was remembered. If one transaction holds several changes, mark it done only when **all** of them are durably appended.

#### Each hand-off has its own position

```mermaid
flowchart LR
  S["Source database<br/>keeps: confirmed position"] -->|changes in commit order| R["CDC reader"]
  R -->|append| L["Partitioned log<br/>keeps: records at offsets"]
  L -->|read| K["Sink consumer"]
  K -->|one transaction| D["Analytics database<br/>keeps: rows + next offset per partition"]
  L -.->|append confirmed| R
  R -.->|acknowledge position| S
  D -.->|commit succeeded| K
  K -.->|report offset, a copy only| L
```

| Hand-off | Where it is saved | What it counts | Move it when | On restart |
| --- | --- | --- | --- | --- |
| Source to log | Replication slot | One commit position: the **last** one done | All earlier changes are durably in the log | Source sends transactions **after** it |
| Log to sink | Sink database | One offset per partition: the **next** one to read | All earlier offsets are committed in the sink | Sink reads **starting at** it |

Watch the difference between "last done" and "next to read." Mixing them up skips or repeats one record.

PostgreSQL also has a slot column named `restart_lsn`. It tracks how far back the server must keep its write-ahead log for decoding. It is not the same as your reader's restart position; look at `confirmed_flush_lsn` for the acknowledged position.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: recover the whole pipeline

The reader and sink crash. The source database and the log survive. Here is what was durable:

| Place | Durable state before the crash |
| --- | --- |
| Source slot | Confirmed position = 200 |
| Log P0 | offset 0 = change 100; offset 1 = change 400 |
| Log P1 | offset 0 = change 200 (change 300 never landed) |
| Sink rows | order 7: `shipped`, from 400; order 8: `paid`, from 200 |
| Sink cursors | P0 next = 2; P1 next = 1 |
| Log's copy of sink offsets | P0 = 1 (it lagged behind); P1 = 1 |

Each sink row stores the **source position** that produced it, and the sink applies a change only if it is newer:

```sql
INSERT INTO orders (order_id, status, source_pos)
VALUES (%s, %s, %s)
ON CONFLICT (order_id) DO UPDATE
SET status = excluded.status, source_pos = excluded.source_pos
WHERE excluded.source_pos > orders.source_pos;

UPDATE sink_cursor SET next_offset = %s WHERE partition_id = %s;
COMMIT;  -- row and cursor become durable together
```

**Step 1: Restart the reader.** The source sends everything after 200, which is 300 and 400.  
*Why:* the reader had finished 400, but it could not acknowledge past the hole at 300.

**Step 2: Update the log.** The reader appends 300 to P1 at offset 1, and 400 to P0 at offset 2.  
*Why:* the log now holds change 400 twice. An offset names a slot in the log, not a unique source change.

**Step 3: Restart the sink.** Read P0 from 2 and P1 from 1.  
*Why:* the sink trusts the cursors committed with its rows. The log's copy was reported later and may be behind.

**Step 4: Apply with the guard.**

| Record | Test | Result | New cursor |
| --- | --- | --- | --- |
| P0 offset 2, change 400 | 400 > 400 is false | row unchanged | P0 = 3 |
| P1 offset 1, change 300 | 300 > 200 is true | order 8 → `refunded` | P1 = 2 |

*Why the cursor still moves for a skipped record:* skipping it is finishing it.

**Step 5: Acknowledge 400** once both appends are confirmed.

The final state matches the source. If 300 *had* landed before the crash but its confirmation was lost, the log would hold two copies of it, and the same guard would skip the second.

#### Misconception 1: "Acknowledge the highest finished position"

Run the same crash with 400 acknowledged. The source sends nothing at or before 400, so change 300 is gone. The dashboard still has two orders, so a row-count check passes while revenue includes a refunded order. Counts check how many rows exist, not whether their values are right.

#### Misconception 2: "One saved position is enough"

Suppose the sink saves only "highest source position applied = 400." It applied change 400 from P0 while change 300 had not yet reached P1. Resuming "after 400" would skip the refund.

The positions also measure different things. The source position counts along the database's log, while each offset counts along one partition. Offset 2 on P0 and offset 2 on P1 are unrelated.

The per-row `source_pos` is a third kind of bookkeeping. It is a **guard** against old changes, not a place to resume from.

**Watermarks alone do not give exactly-once results.** A correct watermark prevents loss and permits duplicates. The idempotent sink turns those duplicates into effectively-once results.

#### Faded practice: your turn

| Commit position | Change | Partition | Append confirmed? |
| --- | --- | --- | --- |
| 510 | item X stock = 9 | P0 | yes |
| 520 | item Y stock = 4 | P1 | yes |
| 530 | item X stock = 8 | P0 | yes |
| 540 | item Y stock = 3 | P1 | **no** (it landed; the reply was lost) |
| 550 | item X stock = 7 | P0 | yes |

The log holds P0 = [510, 530, 550] and P1 = [520, 540]. The sink has committed cursors P0 next = 2 and P1 next = 1. Then the reader and sink crash.

> [!question] Fill in the blanks
>
> 1. The confirmed source position is **530**, because 540 is the first hole. *(worked for you)*
> 2. The source sends again: ______
> 3. After replay, P0 = [______] and P1 = [______]
> 4. The sink reads from P0 offset ___ and P1 offset ___
> 5. Which records change a row, which are skipped, and what are the final stock values?

> [!check]- Answer & Why  
> 2. **540 and 550.** Both come after 530. Change 550 is sent again even though its append had succeeded.  
> 3. **P0 = [510, 530, 550, 550]** and **P1 = [520, 540, 540]**. A lost reply does not undo an append, so 540 is now stored twice.  
> 4. **P0 offset 2** and **P1 offset 1**, the sink's own saved next offsets.  
> 5. The first 550 changes X (550 > 530), and the second is skipped. The first 540 changes Y (540 > 520), and the second is skipped. Final values are **X = 7, Y = 3**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Holding the watermark at 200 when 400 is finished is wasteful." Explain why you accept that waste, and name one operational cost you must watch.

> [!check]- Answer & Why  
> A low watermark causes replay, which an idempotent sink absorbs. A high watermark can permanently skip the unfinished change.
>
> The cost: if 300 stays stuck, the watermark stops moving. The replication slot keeps holding write-ahead log, and the source's disk can fill. Alert on a watermark that stops advancing. Fix the stuck item, or deliberately record it somewhere durable where someone will resolve it. Do not silently jump over it.

> [!question] 2. Apply it somewhere new  
> A consumer builds a machine-learning feature, `purchase_count`, from one partition. Four workers process records in parallel. The saved next offset is 40. Offsets **40, 41, 42, 44, 45 and 47** have committed their updates; 43 and 46 have not. The process crashes.
>
> (a) What is the highest next offset it could safely have saved? (b) Which offsets are read again from there? (c) Each update is `purchase_count = purchase_count + 1`. What goes wrong, and how do you fix it?

> [!check]- Answer & Why  
> (a) **43.** Offsets 40 to 42 form the contiguous prefix, and 43 is the next one to read.
>
> (b) **43 through 47.**
>
> (c) Offsets 44, 45 and 47 were already applied, so their purchases are counted twice. Incrementing is not idempotent. In one transaction, insert the event's ID into a deduplication ledger and increment only if that insert is new. Build the ID from the **source position plus the change's number within its transaction**. Do not use the log offset, because a replay by the reader gives the same change a new offset.

> [!question] 3. Replay meets schema change  
> Before restarting the sink, you deploy a new version that expects a `currency` field. The replayed records were written without it. What must be true for recovery to work?

> [!check]- Answer & Why  
> The new **reader schema** must be backward compatible with the old **writer schema**: it needs a suitable default for `currency`, or must treat the field as optional. Otherwise the sink fails on the first old record, the cursor stops there, and everything behind it waits.
>
> Choose the default for its meaning as well as its type. Filling in `USD` for orders that were really in pesos would pass type and row-count checks while corrupting revenue.

---

### Retention Anchors

**Core primitives**

- **Recovery watermark:** the saved position up to which a hand-off is durably complete.
- **Contiguous completed prefix:** the finished run that ends before the first hole.
- **Restart position:** "after the last done" at the source, and "at the next offset" in the log.

**Causal edges**

- Parallel work → out-of-order completion → the highest finished position can hide a hole.
- Watermark too high → skipped changes → loss.
- Watermark low → replay → duplicates → the sink must be idempotent.
- Stuck item → stuck watermark → retained log grows.

**Boundary conditions**

- Source and log positions are separate, and each partition has its own cursor.
- The log must keep every record until the sink has moved past it, because the source may already have been acknowledged.
- PostgreSQL can resend recently acknowledged changes after a database server crash, so duplicate handling is always required.
- If one transaction changes the same key twice, compare the pair (commit position, change number), not the commit position alone.
- A guard must remember deletes with a tombstone, or an old replayed insert could bring a deleted row back.
- Replay gives the same result only if the output depends on the event's contents, not on when it happens to be processed.

**One-line test:** *Is everything before the position I am about to save durably finished?*
