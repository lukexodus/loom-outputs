## Chapter 1 Synthesis: The Log and Derived State

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Action with a stable event ID"] -->|"append"| L["Append-only log"]
    A -->|"lost reply, then retry"| DUP["Same action appended twice"]
    DUP --> L
    L -->|"stable order"| O["Offsets"]
    O --> P["Reader position"]
    P -->|"saved by a group"| C["Committed offset"]
    C -->|"restart or rewind"| R["Replay"]
    L --> F["Fold: deterministic rule"]
    R -->|"may repeat work"| F
    F --> S["Derived state"]
    I["Remembered event IDs"] -->|"skip repeats"| F
    L -->|"age or size retention"| X["Old history unreachable"]
    L -->|"key-based compaction"| K["Current value per key survives"]
    K -->|"tombstone expires"| M["Lagging reader may miss a delete"]
    F -->|"stop at a fixed end"| B["Bounded: batch result"]
    F -->|"keep waiting"| U["Unbounded: streaming result"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean the first when | Use or mean the second when | How mixing them up fails |
| --- | --- | --- | --- |
| **Offset** vs **event ID** | Locating a record in the log | Identifying the action behind a record | A retry gets a new offset, so offset-based deduplication misses it |
| **Reader position** vs **committed offset** | Tracking what to read next right now | Saving where to resume after a restart | Assuming memory survives a crash leads to unexpected repeats |
| **Commit after work** vs **commit before work** | Repeats are safer than losses | Losses are safer than repeats | After: effects applied twice. Before: work skipped |
| **Idempotent operation** vs **deduplication** | The operation is naturally repeatable ("set to 5") | A repeat must be detected ("add 5") | Retried additions inflate totals |
| **Delta event** vs **keyed changelog value** | You need each movement ("+5") | You need the latest value ("now 12") | Compacting deltas destroys totals |
| **Retention by age or size** vs **compaction** | You want a window of history | You want to rebuild current values by key | Retention can drop a quiet key's only record. Compaction drops history |
| **Full recompute** vs **incremental** | Rebuilding, or correcting a faulty rule | Extending trusted saved state | Recompute fails if history is gone. Incremental carries old mistakes forward |
| **Bounded** vs **unbounded read** | The job must finish at a cutoff | Results must keep updating | Treating a bounded result as complete ignores later records |

### Interleaved Practice Set

> [!question] 1. The double-counted points  
> A service adds loyalty points from this log into a database. It has no deduplication.
>
| Offset | Event ID | Change |
| --- | --- | --- |
| 0 | a1 | Ana +50 |
| 1 | b1 | Ben +20 |
| 2 | a2 | Ana −30 |
| 3 | a1 | Ana +50 |
>
> Offset 3 is a producer retry. The service processes all four records, but its last committed offset is **2**. It crashes and restarts.
>
> What is Ana's balance, what should it be, and what change fixes it?

> [!check]- Answer & Why  
> **Ana has 90. She should have 20.**
>
> - First pass: 50 − 30 + 50 = 70.
> - Restart at offset 2: 70 − 30 + 50 = 90.
>
> There are two separate sources of repeats. The **producer retry** put a1 in the log twice. The **consumer restart** processed offsets 2 and 3 again.
>
> The fix is to remember applied event IDs, and to save each ID **in the same transaction** as its balance change. Committing offsets more often narrows the replay window but does not close it, and it does nothing about the producer's duplicate.

> [!question] 2. One topic, two customers  
> A warehouse topic holds stock movements keyed by product: `widget +10`, `widget −3`, `widget +5`. A dashboard needs current stock. An auditor needs every movement. A teammate says, "Turn on compaction so the dashboard rebuilds faster."
>
> What breaks, and what would you do instead?

> [!check]- Answer & Why  
> **Both customers are harmed.** The true stock is 10 − 3 + 5 = 12. If compaction removes the two older records, a rebuild gets 5, and the auditor has lost two movements. Because cleanup is lazy, the dashboard might look correct for a while and fail later.
>
> Instead, keep two topics:
>
> - **Movement events**, not compacted, retained (or archived) for as long as the auditor needs.
> - **A compacted changelog** derived from them, holding absolute values such as `widget → 12`.

> [!question] 3. The long weekend  
> An incremental job keeps running totals and a saved offset. Its topic has 3-day retention. The job is down for 5 days, and the record at its saved offset has been deleted. It is configured with `auto.offset.reset=earliest`.
>
> What happens on restart? Should you wipe the totals and recompute from the log?

> [!check]- Answer & Why  
> The saved offset is out of range, so the job **jumps to the oldest record still stored** and carries on. The deleted records it never read are missing from the totals, possibly with no obvious error.
>
> **Do not wipe the totals.** They may be your only remaining record of what older events contributed. A recompute from this log would lose all of that too.
>
> Recover the gap from an archive or the original source if one exists. If not, mark the totals as incomplete. For a job like this, `auto.offset.reset=none` is often safer because it fails loudly. `latest` would skip even more.

> [!question] 4. The totals that disagree  
> Sales are recorded in USD. A rule converts each one to EUR using **the current rate from a lookup table**.
>
> An incremental job processed a 100 USD sale when the rate was 0.90 and a 200 USD sale when it was 0.95. A full recompute runs when the rate is 0.92.
>
> Give both totals. Is incremental processing "approximate"?

> [!check]- Answer & Why
>
> - Incremental: (100 × 0.90) + (200 × 0.95) = **280 EUR**
> - Full recompute: 300 × 0.92 = **276 EUR**
>
> Incremental processing is not the problem. The rule reads a **hidden, changeable input**, so it is not deterministic over state and event alone.
>
> Record the applicable rate in each event. With rates of 0.90 and 0.95 stored there, both methods give 280 EUR.

### Novel Transfer Challenge

> [!question] The door that was unplugged  
> A co-working space publishes door permissions to a compacted, one-partition topic:
>
> - The key is the member ID.
> - The value is that member's **complete** list of allowed doors.
> - A tombstone revokes all access.
> - Tombstones are kept for about 1 day.
>
> Each door controller keeps a local permission table and a saved next offset. One controller has been unplugged for 10 days. A teammate says, "Plug it in and let it resume from its offset."
>
> 1. What is the risk?
> 2. How would you recover it?
> 3. Is receiving a record twice a problem?
> 4. When should it start trusting its table?

> [!check]- Answer & Why  
> **1. A revoked member may still get in.** Suppose someone was revoked on day 2. By day 10, compaction may have removed both their older values and the tombstone. The resuming controller sees nothing about them and keeps their old entry.
>
> **2. Rebuild from empty.** Clear the local table and saved offset together. Note the topic's current end offset, say 5000, and read from the beginning until the position reaches 5000. This is a **bounded read**. It should finish well within the tombstone window, or it could miss a delete during the rebuild itself.
>
> **3. No.** "Set this member's doors to X" and "remove this member" are both idempotent. Order still matters, and one partition preserves it. This does not make arbitrary reordering or replaying only an old record safe.
>
> **4. After the bounded read finishes.** Partway through, the table may hold permissions that a later record removes. Until then, use a safe fallback such as staffed entry, while keeping emergency exit possible. Then continue from offset 5000 as an **unbounded read** with the same logic.
>
> Even then, the table is only as current as the last record processed, so monitor the controller's lag.
