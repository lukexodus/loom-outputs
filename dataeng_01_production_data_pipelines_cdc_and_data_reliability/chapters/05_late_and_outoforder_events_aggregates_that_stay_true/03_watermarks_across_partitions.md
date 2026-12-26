## Watermarks Across Partitions

### Advance Organizer

**Where you are:** Chapter 5, unit 3. You are building aggregates (totals over time windows) that stay correct when events arrive late or out of order.

**Refreshers**

- **Event-time watermark (ch05.it02):** a marker computed as *newest event time seen minus a delay bound*, meaning "I no longer expect events older than this."
- **Durable partitioned log (ch04.it02):** a stored, replayable stream split into **partitions** (independent lanes), each keeping its own order and addressed by **offset** (position number).

**The problem:** a real log has several partitions, read at different speeds. "Newest event time seen" now has several answers, and choosing the wrong one silently deletes money from a report.

**New terms**

| Term | Plain meaning |
| --- | --- |
| **Per-partition watermark** | A separate watermark for each partition |
| **Minimum combination** | The overall watermark is the *smallest* of them |
| **Idle partition** | A partition that has gone silent long enough to be treated as temporarily absent |

**Conventions used throughout:** a window $[\text{start}, \text{end})$ is **finalized** (its total is published and closed) when the watermark reaches or passes $\text{end}$. An event is harmfully **late** when it arrives after its window was finalized.

> [!question] Entry Prediction  
> Three branches send sales into three partitions. The newest sale times read so far are **10:09**, **10:04** and **10:02**. The delay bound is 2 minutes. May the total for $[10{:}00, 10{:}05)$ be published now? Commit to yes or no, and name the number you used.

> [!check]- Answer & Why  
> **No.** The partition that has reached only 10:02 gives a watermark of 10:00, which is before the window end of 10:05. It may still deliver sales stamped 10:03 or 10:04. Using 10:09 would give 10:07 and publish too early, because progress in one partition says nothing about another.

---

### Concrete-to-Abstract Model

#### The broken pipeline

A shop chain has three branches: North, Central and South. Each sale is captured from the branch database changes and written to a log, with one partition per branch. (Real hashing may put several branches in one partition; the watermark arithmetic stays the same.)

The first version of the pipeline kept **one** watermark: the newest sale time seen anywhere, minus 2 minutes. Rows are in the order the consumer read them.

| # | Partition | Sale time | Amount | Single watermark | Effect on 10:00–10:05 |
| --- | --- | --- | --- | --- | --- |
| 1 | North | 10:01 | ₱100 | 09:59 | added |
| 2 | Central | 10:02 | ₱200 | 10:00 | added |
| 3 | South | 10:02 | ₱50 | 10:00 | added |
| 4 | North | 10:06 | ₱80 | 10:04 | next window |
| 5 | Central | 10:04 | ₱120 | 10:04 | added |
| 6 | North | 10:09 | ₱60 | **10:07** | **published: ₱470** |
| 7 | South | 10:03 | ₱400 | 10:07 | **late, missing** |
| 8 | Central | 10:08 | ₱90 | 10:07 | next window |
| 9 | South | 10:04 | ₱300 | 10:07 | **late, missing** |
| 10 | South | 10:07 | ₱70 | 10:07 | next window |

The true total is **₱1,170**. The dashboard shows **₱470**. No error was raised, and a check such as "the 10:00 window has a result" passes.

Look at South alone: 10:02, 10:03, 10:04, 10:07. It was **perfectly in order**. It was only *behind*.

#### The repair

A partition keeps order only within itself. So track progress within each partition, then let the slowest one decide.

```mermaid
flowchart LR
    N["North partition<br/>newest 10:09"] --> WN["watermark 10:07"]
    C["Central partition<br/>newest 10:08"] --> WC["watermark 10:06"]
    S["South partition<br/>newest 10:03"] --> WS["watermark 10:01"]
    WN --> M{"take the minimum"}
    WC --> M
    WS --> M
    M --> W["combined watermark 10:01"]
    W --> Q{"10:01 reached 10:05?"}
    Q -- no --> O["window 10:00 to 10:05 stays open"]
```

The same state on a time line:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" width="100%" role="img" aria-label="Three partition watermarks on a time line; the combined watermark sits at the leftmost one, South at 10:01, before the window end at 10:05">  
<title>Minimum combination of partition watermarks (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="250" fill="`#ffffff`" />  
<text x="10" y="22" font-size="15" font-weight="bold" fill="`#111111`">Partition watermarks (svg_diagram)</text>  
<g font-size="13" fill="`#111111`">  
<text x="10" y="74">North</text>  
<text x="10" y="114">Central</text>  
<text x="10" y="154">South</text>  
</g>  
<g stroke="`#4a78b5`" stroke-width="10">  
<line x1="110" y1="70" x2="600" y2="70" />  
<line x1="110" y1="110" x2="530" y2="110" />  
<line x1="110" y1="150" x2="180" y2="150" />  
</g>  
<g fill="`#1f4e8c`">  
<circle cx="600" cy="70" r="8" />  
<circle cx="530" cy="110" r="8" />  
<circle cx="180" cy="150" r="8" />  
</g>  
<g font-size="12" fill="`#111111`">  
<text x="614" y="74">10:07</text>  
<text x="544" y="114">10:06</text>  
<text x="194" y="154">10:01</text>  
</g>  
<line x1="180" y1="45" x2="180" y2="190" stroke="`#c0392b`" stroke-width="3" />  
<text x="188" y="47" font-size="13" fill="`#c0392b`">combined = minimum = 10:01</text>  
<line x1="460" y1="45" x2="460" y2="190" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="468" y="47" font-size="13" fill="`#111111`">window end 10:05</text>  
<line x1="110" y1="190" x2="670" y2="190" stroke="`#111111`" stroke-width="1" />  
<g font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="110" y="208">10:00</text>  
<text x="180" y="208">10:01</text>  
<text x="250" y="208">10:02</text>  
<text x="320" y="208">10:03</text>  
<text x="390" y="208">10:04</text>  
<text x="460" y="208">10:05</text>  
<text x="530" y="208">10:06</text>  
<text x="600" y="208">10:07</text>  
<text x="670" y="208">10:08</text>  
</g>  
<text x="10" y="236" font-size="12" fill="`#111111`">The window may close only when the red line reaches the dashed line.</text>  
</svg>

#### The rule

For each partition $p$, with delay bound $D$:

$$
W_p = (\text{newest event time read from } p) - D
$$

For the whole consumer:

$$
W = \max\Big(W_{\text{previous}},\ \min_{p \text{ not idle}} W_p\Big)
$$

- The **min** stops a fast partition from closing windows on behalf of a slow one.
- The **max** with the previous value means the combined watermark never moves backwards. A closed window stays closed.
- A partition that is active but has sent nothing yet has no watermark, so $W$ cannot advance.
- If every partition is idle, $W$ holds its previous value.

**What this guarantees:** if no partition has been excluded as idle, an event no more than $D$ behind the newest event already read *from its own partition* is never late, however fast or slow the other partitions are.

Apache Flink, a widely used stream processor, applies the same minimum rule across its parallel inputs.

#### Idle partitions: why silence freezes everything

Suppose South sends nothing after row 3. North and Central keep going until 10:30. South's watermark stays at 10:00, so the minimum stays at **10:00**.

Every window ending after 10:00 stays open: 10:05, 10:10, 10:15 and all later ones. Open totals pile up in the consumer, and the dashboard stops changing.

This connects to lag and freshness (ch04.it07). The consumer may have read every record in every partition, so its **offset lag is zero**, while its published results grow steadily staler. Monitor the gap between the current clock time and the combined watermark as well as offset lag.

To unfreeze, a consumer can declare a partition **idle** after a timeout measured in **processing time** (the consumer's own clock).

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Idle : silent past timeout and nothing unread
    Idle --> Active : a record arrives
    Active : Active, counted in the minimum
    Idle : Idle, left out of the minimum
```

"Nothing unread" matters. If records are waiting in a partition and your consumer has not fetched them, the partition is not quiet. Your consumer is behind.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the same ten events, minimum rule

$D = 2$ minutes, all partitions active. A dash means no watermark yet.

| # | Read | North | Central | South | Combined | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | North 10:01 | 09:59 | — | — | — | Two partitions unknown |
| 2 | Central 10:02 | 09:59 | 10:00 | — | — | South still unknown |
| 3 | South 10:02 | 09:59 | 10:00 | 10:00 | 09:59 | North is smallest |
| 4 | North 10:06 | 10:04 | 10:00 | 10:00 | 10:00 | North no longer limits |
| 5 | Central 10:04 | 10:04 | 10:02 | 10:00 | 10:00 | South limits |
| 6 | North 10:09 | **10:07** | 10:02 | 10:00 | **10:00** | A fast partition cannot close the window |
| 7 | South 10:03 | 10:07 | 10:02 | 10:01 | 10:01 | ₱400 counted |
| 8 | Central 10:08 | 10:07 | 10:06 | 10:01 | 10:01 | South limits |
| 9 | South 10:04 | 10:07 | 10:06 | 10:02 | 10:02 | ₱300 counted |
| 10 | South 10:07 | 10:07 | 10:06 | 10:05 | **10:05** | Finalize |

Published: $100 + 200 + 50 + 120 + 400 + 300 = 1170$. Correct.

The cost is visible too: the result was published at row 10 instead of row 6. The pipeline waited for South.

#### Faded example

Now $D = 3$ minutes and the window is $[14{:}00, 14{:}10)$. All partitions are active.

**Step 1 (done for you).** The newest times are A = 14:19, B = 14:15, C = 14:11. The watermarks are 14:16, 14:12 and 14:08. The minimum is 14:08, which is before 14:10, so the window stays open.

> [!question] Faded Steps 2 and 3  
> **Step 2:** C delivers an event stamped 14:14. Give C's watermark, the combined watermark, and whether the window finalizes.  
> **Step 3:** Next, C delivers an event stamped 14:09. Is it counted? Why?

> [!check]- Answer & Why  
> **Step 2:** C's watermark is $14{:}14 - 3 = 14{:}11$. The combined value is $\min(14{:}16, 14{:}12, 14{:}11) = 14{:}11$. It has passed 14:10, so the window **finalizes**.  
> **Step 3:** **Not counted.** Its window is already closed. It is 5 minutes behind C's own newest event, which exceeds $D = 3$, so the guarantee never covered it. The minimum rule handles differences *between* partitions; it cannot absorb unlimited disorder *within* one.

#### Worked example: idle exclusion and its risk

Return to the shop. After row 3, South's internet connection drops. Its till keeps selling and queues sales locally. The idle timeout is 10 minutes.

1. **10:02 processing time:** South's last record arrives.
2. **Shortly after 10:12:** South has been silent for more than 10 minutes with nothing unread. It is marked idle. *Reason: the consumer sees only silence.*
3. **Same moment:** North and Central have watermarks 10:07 and 10:06. The combined value becomes 10:06. *Reason: South is left out of the minimum.*
4. **Window finalizes at ₱470.** *Reason: 10:06 has passed 10:05.*
5. **10:20:** the till reconnects and uploads 10:03 (₱400) and 10:04 (₱300). Both are **late**.

The published figure is ₱700 short, the same error as the single watermark. The timeout restored progress by *assuming* South had nothing left to send, and the assumption was false.

#### Telling "quiet" apart from "cut off"

A **heartbeat** (ch04.it07) can help if the branch itself emits it into its partition, *after* sending any queued sales, saying "I have sent everything up to 10:09."

| South's situation | What arrives | Result |
| --- | --- | --- |
| Open, no customers | Heartbeats | South's watermark advances; no freeze |
| Connection down | Nothing | South holds the combined watermark back |

A heartbeat produced by the consumer, the broker or a central connector does not prove the till has sent its queue. Heartbeats must also be excluded from sales totals and counts.

**Default for money reports:** use branch heartbeats, hold the window when a branch is cut off, and alert a person. A visibly delayed total is easier to handle than a wrong total that looks finished. Exclude idle partitions automatically only where missing some of their data is acceptable.

#### Misconception repair

**"The fastest partition should drive the watermark."**  
It feels right because the newest timestamp looks like "how far time has got." But a watermark is a claim about what is **still to come**, and that claim must hold for every partition. In the trace, the fast rule lost ₱700 even though no partition was internally out of order.

**"Excluding an idle partition is risk-free, since it is not sending anything."**  
"Not sending" and "has nothing to send" are different. The exclusion is a guess. When the guess is wrong, the returning records are behind the combined watermark, and any whose windows have closed are lost from those totals. The watermark does not move back to make room.

#### A code version

```python
from datetime import timedelta

DELAY = timedelta(minutes=2)
IDLE_AFTER = timedelta(minutes=10)

def combined_watermark(partitions, previous, now):
    # each state: max_event (None until first record),
    # last_arrival (set to start time at startup), has_unread
    candidates = []
    for state in partitions.values():
        silent = now - state["last_arrival"] > IDLE_AFTER
        if silent and not state["has_unread"]:
            continue                      # idle: leave out
        if state["max_event"] is None:
            return previous               # unknown progress: hold
        candidates.append(state["max_event"] - DELAY)

    if not candidates:
        return previous                   # all idle: hold
    lowest = min(candidates)
    if previous is None:
        return lowest
    return max(previous, lowest)          # never move backwards
```

#### Restarts and backfills

Do not confuse this with the **recovery watermark** from change-data-capture recovery. That one is a *position* (how far the pipeline has safely progressed). This one is a *time*.

**After a restart:**

- Restore each partition's newest event time, the combined watermark, the open totals and the offsets, all committed together.
- Reset the idle timers to the restart time. Otherwise the outage itself makes partitions look silent.

**During a backfill** (reprocessing stored history):

- Partitions may be read in a different order and at a different speed from the live run. The minimum rule still protects events within $D$ of their own partition's newest.
- Events further behind than $D$ may be counted in one run and dropped in another.
- A clock-based idle timeout can behave differently on each run. For a repeatable result, turn it off. Remove a partition from the minimum only when it reaches the fixed end offset chosen for the backfill.
- When all partitions reach their end offsets, finalize the windows that the chosen range fully covers.

#### What a correct watermark does not fix

| Failure | Why the watermark misses it | What you still need |
| --- | --- | --- |
| A retry delivers the ₱200 sale twice | The repeat does not raise the newest time, yet can still be added again | An idempotent sink: deterministic event ID with a deduplication ledger or upsert. "Exactly-once" effects do not happen without it |
| A deleted order stays in revenue after polling `updated_at` | A hard-deleted row is no longer there to be polled | Log-based CDC that carries the delete, and a sink that applies it |
| A branch writes Manila time but labels it UTC | The value is still a valid timestamp, so shape-only compatibility checks and row counts can pass | A check on meaning, such as rejecting event times far ahead of arrival time |

In the last row, the sales land in windows 8 hours ahead, and that partition's watermark jumps forward with them.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Explain the cause  
> North and Central deliver thousands of events per minute. South delivers none. Explain why **no** later window finalizes under the minimum rule, and why offset lag may not reveal it.

> [!check]- Answer & Why  
> The combined watermark is the smallest partition watermark. A watermark advances only when its partition shows a newer event time, so South's stays fixed. The minimum therefore stays fixed, however far the others move, and no window ending after it can close. Offset lag measures unread records. South has none, and the others are being read normally, so lag can be zero while results are stale.

> [!question] Exit Check 2: Apply it to a delivery service  
> Window $[08{:}00, 08{:}15)$, $D = 1$ minute, idle timeout 10 minutes, previous combined watermark 08:11, current processing time **08:24**.
>
| Partition | Newest event | Last arrival | Unread records? |
| --- | --- | --- | --- |
| P0 | 08:23 | 08:24 | no |
| P1 | 08:20 | 08:23 | no |
| P2 | 08:12 | 08:13 | no |
| P3 | 08:13 | 08:13 | yes |
>
> (a) Which partitions are idle? (b) What is the combined watermark, and does the window finalize? (c) A teammate wants P3 excluded too. What happens? (d) After your calculation in (b), P2 sends an event stamped 08:10. Is it counted?

> [!check]- Answer & Why  
> **(a)** Only **P2**. It has been silent for 11 minutes with nothing unread. P3 has also been silent for 11 minutes, but records are waiting, so the consumer is behind on it.  
> **(b)** $\min(08{:}22, 08{:}19, 08{:}12) = 08{:}12$, and $\max(08{:}11, 08{:}12) = 08{:}12$. The window stays **open**.  
> **(c)** The minimum becomes 08:19 and the window finalizes. P3's unread records belonging to this window would then be late.  
> **(d)** **Yes.** The event time is older than the watermark, but its window has not been finalized. P2 becomes active again with watermark 08:11, and the combined value stays at 08:12 because it never moves backwards.

> [!question] Exit Check 3: Transfer to a backfill  
> A backfill reads the same stored log as the live run, yet one day's revenue differs. Deduplication is verified and the code is unchanged. Name two watermark-related causes and a test or fix for each.

> [!check]- Answer & Why
>
> 1. **Clock-based idle exclusion fired differently.** Replay speed and pauses differ from live operation. Turn it off for the backfill and use fixed end offsets to decide when a partition is finished.
> 2. **Some events are more than $D$ behind their own partition's newest.** Whether their window is still open then depends on how partitions were interleaved. To test, scan each partition in offset order, keep the newest time so far, and count records more than $D$ behind it. A non-zero count means the minimum rule alone does not make the result repeatable.

---

### Retention Anchors

**Core primitives**

- Per-partition watermark: newest event time in that partition minus $D$.
- Combined watermark: minimum over non-idle partitions, never moving backwards.
- Idle partition: silent past a processing-time timeout, with nothing unread.

**Causal edges**

- Fast partition drives the watermark → windows close early → slower partitions' events are lost from totals.
- One silent, counted partition → minimum stops → every later window stays open.
- Silent partition excluded → progress resumes → its delayed events may be late.

**Boundary conditions**

- The guarantee covers events within $D$ of their own partition's newest, with no idle exclusion.
- Silence alone cannot distinguish "nothing happened" from "cannot send."
- Watermarks handle time progress. They do not deduplicate, capture deletes or validate meaning.

**Next (ch05.it04):** how to choose the value of $D$ from the delays you actually observe.
