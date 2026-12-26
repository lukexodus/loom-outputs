## Chapter 5 Synthesis: Late and Out-of-Order Events: Aggregates That Stay True

This chapter asks one question: **how can a total stay true when its input arrives late, twice, or changes afterwards?** Choose the right clock, decide how long to wait, say what happens to stragglers, and make every correction safe to repeat.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Question being asked"] --> T["Choose the clock, such as business time"]
    T --> O["Events arrive late or out of order"]
    O --> L["Measure lateness in each partition"]
    L --> D["Choose delay bound D"]
    D --> PW["Partition watermark: newest event time minus D"]
    PW --> CW["Combined watermark: minimum of non-idle partitions"]
    I["Idle partition is excluded"] --> CW
    CW -->|"W reaches window end"| P["Publish provisional total"]
    P --> S{"Straggler for that window"}
    S -->|"W is before end + A"| ACC["Accept it"]
    S -->|"W is at or past end + A"| X["Divert or drop"]
    X -->|"diverted, then corrected"| G
    ACC --> G["Guard against repeats and old versions"]
    U["Update, delete or redelivery"] --> G
    G --> DW["Store the change and mark affected windows dirty"]
    DW --> RC["Retract and add, or recompute"]
    RC --> RS["Restate the published total"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Business time **B:** Commit or ingestion time | You ask when the real event happened | You ask about the database or pipeline | Sales land on the wrong day |
| **A:** Out of order **B:** Late | It arrived after a later event | It arrived after its period's result was calculated | You treat every reordering as a wrong result |
| **A:** Delay bound $D$ **B:** Allowed lateness $A$ | You decide how long to wait before the first answer | You decide how long that answer can still change in the stream | Results are needlessly slow, or close too soon |
| **A:** Watermark **B:** Recovery position | You track progress in event time | You track where to resume reading the log | Restart skips or repeats data, or windows close wrongly |
| **A:** Idle partition **B:** Lagging partition | It is silent past the timeout with nothing unread | It still has unread messages | Excluding a lagging partition closes windows without its data |
| **A:** Divert **B:** Drop | The missing value matters and may need correction | The loss is measured and explicitly accepted | Totals are biased with no way to repair them |
| **A:** Retract and add **B:** Recompute | A sum or count, with the old contribution stored | A maximum, minimum or distinct count, or a small window | The old value's effect stays in the result |
| **A:** Deduplication or position guard **B:** Overwriting a window | You must ignore a repeated or older event | You must make a rerun of the calculation safe | A repeat undoes a newer change, or a rerun adds twice |

### Interleaved Practice Set

> [!question] Problem 1: The order that moved  
> Daily totals are grouped by sale date. Before these events, 25 Dec is ₱1,000 and 26 Dec is ₱2,000. The sink stores each order's day, amount and log position. Events arrive in this order:
>
> 1. Position 100: insert order 17, dated 26 Dec, ₱500
> 2. Position 140: amount changes to ₱450
> 3. Position 170: sale date is corrected to 25 Dec
> 4. Position 140 is delivered again
>
> Give both totals and the dirty days after each step. What happens if there is no position guard?

> [!check]- Answer & Why
>
| Step | 25 Dec | 26 Dec | Marked dirty by this step |
| --- | --- | --- | --- |
| 1 | ₱1,000 | ₱2,500 | 26 |
| 2 | ₱1,000 | ₱2,450 | 26 |
| 3 | ₱1,450 | ₱2,000 | 25 and 26 |
| 4 | ₱1,450 | ₱2,000 | none |
>
> Step 4 changes nothing because position 140 is at or below the stored position 170.
>
> Without the guard, the old event moves order 17 back to 26 Dec, giving ₱1,000 and ₱2,450. The grand total is ₱3,450 either way, so a grand-total check would miss the error.

> [!question] Problem 2: One very slow event  
> Ten lateness values from one partition, in seconds: `2, 0, 600, 1, 0, 40, 3, 0, 5, 2`.
>
> The team wants at most 10% of measured events to have lateness above `D`. Allowed lateness is 15 minutes, and no partition is ever excluded as idle.
>
> 1. What are the average and the chosen `D`?
> 2. Is the 600-second event lost from its total?
> 3. A colleague suggests `D = 600`. What is the trade-off?

> [!check]- Answer & Why
>
> 1. Sorted: `0, 0, 0, 1, 2, 2, 3, 5, 40, 600`. The average is 65.3 seconds. The 90th percentile is at rank $\lceil 90 \times 10 / 100 \rceil = 9$, so `D = 40` seconds. The average alone does not tell you what share of events lies above it.
> 2. No. It is behind the watermark, so it might miss the first publication. When it arrives, the watermark for event time `t` is `t + 600 − 40 = t + 560`. The window stops accepting it only at `end + 900`, and `end` is after `t`. It is therefore still counted, possibly as a restatement.
> 3. The watermark would trail 560 seconds further behind, delaying **every** window's first result. A sample of ten also does not promise that future events stay within 600 seconds.
>
> The key idea: being behind the watermark is not the same as being discarded.

> [!question] Problem 3: The quiet partition  
> Windows are one hour, `D` is 5 minutes and `A` is 30 minutes. The newest event time is 11:40 in P0 and 11:02 in P1.
>
> 1. Is `[10:00, 11:00)` published?
> 2. P1 has delivered nothing for longer than the idle timeout, but has 300 unread messages. Can you exclude it?
> 3. Suppose instead it has nothing unread and is excluded. What happens to the window?
> 4. P1 then sends a sale timed 10:59 for ₱200, delivered twice. What should happen?

> [!check]- Answer & Why
>
> 1. No. The partition watermarks are 11:35 and 10:57. The combined watermark is the minimum, 10:57, which has not reached 11:00.
> 2. No. It is lagging, not idle. Keep it in the minimum.
> 3. The combined watermark advances to 11:35. The window is published, and it is also already past `end + A = 11:30`.
> 4. The combined watermark does not move backwards when P1 returns, so the sale is too late for the stream. Divert it. A correction step must use its event ID to add ₱200 **once**, then restate the total.
>
> The sale was only 3 minutes behind P1's newest event, within `D`. It missed because idle exclusion removed the protection that P1's own watermark gave it.

> [!question] Problem 4: Everything matches, but the days are wrong  
> A consumer stopped from 23:00 on 26 Dec until 01:00 on 27 Dec. The job groups by ingestion time.
>
| Day | Source, by sale time | Job output |
| --- | --- | --- |
| 26 Dec | ₱8,000 | ₱6,800 |
| 27 Dec | ₱500 | ₱1,700 |
>
> Row counts and grand totals match. A teammate proposes switching to sale time and rerunning the job, which runs `total = total + SUM(rows)`. What is wrong, and how do you repair it?

> [!check]- Answer & Why  
> **Cause:** ₱1,200 of sales from 26 Dec were ingested on 27 Dec and counted there. They moved between days without disappearing, so row counts and the grand total still match.
>
> **Problem with the rerun:** it adds onto the wrong totals. For 26 Dec it would give ₱6,800 + ₱8,000 = ₱14,800.
>
> **Repair:** group by sale time, mark both days dirty, recompute each from current state and overwrite the old result. Commit each overwrite together with removal of its dirty mark.
>
> Then check totals **per day** against the source. Correct day assignment still does not prove that no sales are waiting to arrive.

### Novel Transfer Challenge

> [!question] The cold room that looked safe, then unsafe, then what?  
> A warehouse publishes each cold room's **hourly maximum temperature**. The safe limit is 8.0 °C. Each room's gateway writes to its own partition and sends one reading per minute. `D` is 2 minutes, `A` is 10 minutes and the idle timeout is 5 minutes.
>
> - Room B's gateway sends readings for 14:00 through 14:20, then loses its connection. It stores later readings locally.
> - The 14:10 reading is 30.0 °C, caused by a sensor fault. The other readings received so far are at most 5.0 °C.
> - Other rooms keep sending.
> - At 15:30 Room B reconnects and uploads 14:21 through 14:59. The highest is 9.5 °C at 14:35.
> - At 15:40 a technician deletes the faulty 30.0 °C reading.
>
> 1. What is first published for Room B's `[14:00, 15:00)` window, and why?
> 2. What happens to the uploaded readings?
> 3. How do you reach the correct maximum, and what is it?
> 4. What would stop the dashboard from giving false reassurance?

> [!check]- Answer & Why
>
> 1. **30.0 °C, from only 21 of 60 expected readings.** Room B has nothing unread at the broker and passes the idle timeout, so it is excluded. Other rooms move the watermark past 15:00. The broker cannot see readings still stored on the gateway.
> 2. By 15:30 the watermark is well past `end + A = 15:10`. The readings go to the late-event side output, assuming the system was designed to divert them.
> 3. **9.5 °C.** A maximum cannot be fixed by subtracting the deleted reading, so recompute it:
>    - Merge the diverted readings into stored state once each, identified by sensor and reading time or a reading ID.
>    - Apply the delete with a position guard, and remember that position so an old copy cannot restore the reading.
>    - Commit state changes with the dirty mark for Room B's 14:00 window.
>    - Recompute, overwrite the result and mark it restated.
>
>    If you process the delete but forget the diverted readings, the dashboard shows 5.0 °C. That looks safe and is wrong.
> 4. Show the window as **incomplete** when readings are missing, alert when a gateway goes silent, and check diverted readings against the limit as soon as they arrive. A larger `A` helps with shorter outages but cannot cover an outage of unlimited length.
>
> **Chapter takeaway:** a published number is only as trustworthy as your answers to four questions: which clock, how complete, what about stragglers, and can a correction run twice safely?
