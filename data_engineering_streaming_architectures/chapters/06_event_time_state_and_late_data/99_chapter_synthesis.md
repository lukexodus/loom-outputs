## Chapter 6 Synthesis: Event Time, State, and Late Data

### Cross-Unit Mental Model Map

The chapter follows one chain: **when** an event happened decides **where** it belongs, the watermark decides **when** to answer, state holds what you **remember** until then, and checkpoints and sinks decide whether the answer **survives failure**.

```mermaid
flowchart TD
    A["Event happens at source: event time"] --> B["Delayed, out-of-order arrival"]
    B --> C["Pipeline handles it: processing time"]
    A --> D["Window assignment: tumbling, sliding, session"]
    C --> E["Watermark from event times, minimum of active partitions"]
    E --> F["Window fires when W reaches window end"]
    D --> F
    F --> G{"Late event: is W below end plus allowed lateness?"}
    G -->|Yes| H["Accept and emit a revised result"]
    G -->|No| I["Drop or send to side output"]
    D --> J["Keyed state: windows, join buffers, lookup tables"]
    K["Stream joins and enrichment"] --> J
    E -->|"allows safe expiry"| J
    J --> L["Checkpoint: state plus input offsets"]
    L --> M["Recovery: restore and replay"]
    M --> N["Sink must tolerate repeated writes"]
    F --> N
    H --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean the first when | Use or mean the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| Event time vs. processing time | The answer is about when things happened | The answer is about when the pipeline acted | Delays and replays move events into other buckets |
| Tumbling vs. sliding | Each period is reported once, with no overlap | You need a rolling view that refreshes more often than its length | Summing overlapping windows double counts |
| Sliding vs. session | Edges follow a fixed schedule | Edges follow each key's activity and gaps | One visit gets cut apart, or a session is treated as fixed too early |
| Bound $B$ vs. allowed lateness $L$ | You will delay the **first** result to wait for disorder | You will **revise** a result after publishing it | Large $B$ makes results slow; $L$ breaks readers that can't accept changes |
| Watermark vs. checkpoint | Tracking progress in **event time** | Saving state and **input positions** for recovery | Expecting a watermark to restore state, or a checkpoint to close windows |
| Side output vs. drop | Too-late events must be audited or repaired | Losing them is acceptable and agreed | Silent loss that nobody can measure or fix |
| Upsert full total vs. append or increment | The sink holds the current value per business key | The sink can deduplicate or commit each change exactly once | Replay repeats the effect and inflates totals |
| Stream-stream join vs. stream-table join | Two events must occur near each other in time | An event needs reference data | Unbounded join state, or waiting for a "partner" that is really a table row |
| Latest-value vs. versioned lookup | You want what is true when processing | You want what was true when the event happened | Replaying old events gives different answers |

### Interleaved Practice Set

In these problems, windows include their start and exclude their end, and $W$ is the newest event time minus $B$, taking the minimum across active partitions.

> [!question] Problem 1: One event, two verdicts  
> A job uses 10-minute windows that slide every 5 minutes, aligned to the hour. $B = 2$ minutes and $L = 3$ minutes. There is one partition, and the newest event time seen is 12:17. An event stamped 12:06 now arrives. What happens to it?

> [!check]- Answer & Why  
> The watermark is $W$ = 12:17 − 2 = **12:15**. The event belongs to two windows.
>
| Window | Closes for good when $W$ reaches | Verdict at $W$ = 12:15 |
| --- | --- | --- |
| [12:00, 12:10) | 12:13 | Too late, not counted |
| [12:05, 12:15) | 12:18 | Accepted, emits a revised result |
>
> Lateness is judged **per window**, not just per event. The event is 11 minutes behind the newest one, which exceeds $B + L = 5$. That removes the guarantee of being counted, but it does not mean every window rejects it.
>
> Check your engine's side-output rule. Flink, for example, side-outputs an element only when it is too late for all its windows, so the miss in the first window would not appear there.

> [!question] Problem 2: Crash after writing  
> A checkpoint holds a window count of 7 and next offset 100. The job then processes offsets 100 to 104, all in that window, writes the results to the sink, and crashes before the next checkpoint.
>
> 1. What does the sink show after recovery if the job upserts full totals with a count-based version guard?
> 2. What if it appends a `+1` row per event and readers sum the rows?
> 3. What if the checkpoint had wrongly saved offset 105 with a count of 7?

> [!check]- Answer & Why
>
> 1. **12, which is correct.** The job restores 7, replays five events, and reaches 12 again. Replayed totals below 12 are rejected, and writing 12 again changes nothing.
> 2. **17, which is wrong.** The sink already holds rows summing to 12, and replay appends five more. Restoring a checkpoint does not undo output.
> 3. **The state is missing five events.** The job resumes at 105 and never reads offsets 100 to 104 again. The sink may still show 12, but the next event makes the job compute 8, which the guard rejects. The row is stuck until the job's count passes 12, and then it is still 5 short.

> [!question] Problem 3: The quiet partition  
> A job uses 5-minute tumbling windows with $B = 1$ minute. Partition A's newest event is 10:09. Partition B's newest is 10:03, and then B goes silent.
>
> 1. Has [10:00, 10:05) fired?
> 2. B is marked idle. What changes?
> 3. B returns with an event stamped 10:04. Compare $L = 0$ with $L = 5$ minutes.

> [!check]- Answer & Why
>
> 1. **No.** $W = \min(10{:}08, 10{:}02) = 10{:}02$, which is below 10:05.
> 2. B leaves the minimum, so $W$ advances to **10:08** and the window fires.
> 3. $W$ does not move backward when B returns.
>    - With $L = 0$, the window is closed. The event goes to the side output if there is one, and is otherwise dropped.
>    - With $L = 5$, the window stays correctable until $W$ reaches 10:10. The event is counted and a revised result is emitted.
>
> Idleness detection keeps results flowing, but it can make a returning partition's events late. Grouping by processing time would hide the problem by putting the event in whatever bucket is current, which answers a different question.

> [!question] Problem 4: The vanishing second visit  
> Sessions use a 15-minute gap and $L = 30$ minutes. User U has events at 9:00 and 9:20, stored as two rows keyed by `(user, session_start)`, each with count 1. With $W$ at 9:36, an event stamped 9:10 arrives. The job upserts the merged session. A dashboard sums U's rows. What does it show?

> [!check]- Answer & Why  
> The 9:10 event is within 15 minutes of both neighbors, so it bridges them into one session, **[9:00, 9:35)**, with count 3.
>
> The upsert replaces the row keyed 9:00 but leaves the row keyed 9:20. The dashboard shows **4** instead of 3.
>
> The sink must remove or retract the absorbed 9:20 row, ideally in the same transaction as the upsert. An upsert fixes repeated writes to one key, but it cannot clean up a key that should no longer exist.

### Novel Transfer Challenge

> [!question] Refrigerated trucks in the mountains  
> Trucks carry medicine and send a temperature reading every few seconds. Many trucks share each partition. Signal often drops for up to 40 minutes, after which a truck uploads its backlog and sometimes sends the same reading twice. Each load has its own temperature limit.
>
> The business asks for:
>
> 1. A count of too-warm readings per truck per 10 minutes, first shown about 2 minutes after each block ends.
> 2. Automatic correction for readings delayed up to 1 hour.
> 3. Each reading judged against the limit in force **when it was taken**.
> 4. Correct totals after crashes and duplicate sends.
> 5. An immediate alarm to the driver when cargo gets too warm.
>
> Design the job. Which requirement can it **not** meet by itself?

> [!check]- Answer & Why  
> **Time and windows.** Use the sensor's event time, and check that truck clocks are accurate. Key by truck and use 10-minute tumbling windows.
>
> **Waiting and correcting.** Set $B$ to about 2 minutes and $L$ to at least 58 minutes, so that $B + L \ge 60$. Here delay means how far a reading is behind the newest event time already seen. Send readings beyond the limit to a side output for reconciliation.
>
> **Enrichment.** Use a versioned lookup of each truck's temperature limit, selected by the reading's event time. Keep old versions long enough for late readings and replays. Make sure a limit change reaches the job before readings that depend on it are judged.
>
> **State.** Deduplicate by `(truck_id, reading_id)` before counting. Expire those IDs only after the longest possible resend delay. If resends can arrive later than that, the sink or reconciliation process needs its own protection.
>
> **Recovery and output.** Checkpoint window state, deduplication IDs, lookup state, and input offsets together. Upsert the full count by `(truck_id, window_start)`, with the count as a version guard. Readers must accept revised values.
>
> **The requirement it cannot meet is 5.** While a truck has no signal, its readings have not reached the job. No values of $B$ or $L$ can reveal data that has not arrived. The immediate alarm must run **on the truck**, while the streaming job handles fleet reporting.
>
> **A caveat on timing.** The 2-minute first result depends on newer readings continuing to advance the watermark in every active partition. A partial backlog can therefore be published first and revised later.
