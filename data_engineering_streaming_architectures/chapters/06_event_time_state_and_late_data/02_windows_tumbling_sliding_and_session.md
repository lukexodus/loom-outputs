## Windows: Tumbling, Sliding, and Session

### Advance Organizer

**Goal.** Given event timestamps, you will place each one into the correct window by hand, then write the code that does it.

**Two refreshers.**

- **Event time and processing time:** event time is when something happened (stored in the record), and processing time is when your system handles it.
- **Filtering and aggregating:** `WHERE` chooses rows, and `GROUP BY` with a function such as `COUNT(*)` produces one result per group.

**Why windows exist.** A stream of clicks is unbounded, so "total clicks" never has a final answer. A **window** is a limited range of event time whose events you aggregate together, as in "clicks between 12:00 and 12:05".

Windows here are **half-open**, written `[12:00, 12:05)`. The start is included and the end is excluded. This is the same rule you used for validity intervals in versioned dimensions, and it puts a 12:05 event in exactly one of two neighbouring ranges.

**When this procedure applies.** Use it when you need a count, sum, or other aggregate over event time, on a live stream or on a stored batch.

> [!question] Entry Prediction  
> One user's clicks **arrive** in this order, labelled by event time: `12:01`, `12:03`, `12:11`, `12:07`.
>
> 1. A "visit" ends after 5 quiet minutes. How many visits do you see after the first three clicks arrive? How many after the fourth?
> 2. A report covers the last 10 minutes and is produced for every 5-minute step. How many reports include the 12:07 click?

> [!check]- Answer & Why
>
> 1. **Two visits, then one.** At first, 12:03 and 12:11 are 8 minutes apart. The 12:07 click is 4 minutes from each, so it connects them.
> 2. **Two reports:** `[12:00, 12:10)` and `[12:05, 12:15)`. The reports overlap, so one click can be counted in both.

### Conceptual Why + Worked Example

All three window types below use those same four clicks. To keep the arithmetic easy, write each time as **minutes after 12:00**. So 12:07 is `7`, and 11:55 is `-5`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 300" role="img" font-family="sans-serif" font-size="12">  
<title>Tumbling, sliding, and session windows over the same four clicks (svg_diagram)</title>  
<text x="5" y="16" fill="currentColor" font-weight="bold">Same clicks, three window types (svg_diagram)</text>  
<g stroke="currentColor" fill="none"><path d="M80 52H680" /><path d="M80 47V57M200 47V57M320 47V57M440 47V57M560 47V57M680 47V57" /></g>  
<g stroke="currentColor" stroke-dasharray="3 4" opacity="0.35"><path d="M224 52V290M272 52V290M368 52V290M464 52V290" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="80" y="40">11:55</text><text x="200" y="40">12:00</text><text x="320" y="40">12:05</text><text x="440" y="40">12:10</text><text x="560" y="40">12:15</text><text x="680" y="40">12:20</text><circle cx="224" cy="52" r="5" /><circle cx="272" cy="52" r="5" /><circle cx="368" cy="52" r="5" /><circle cx="464" cy="52" r="5" /><text x="224" y="72">:01</text><text x="272" y="72">:03</text><text x="368" y="72">:07</text><text x="464" y="72">:11</text></g>  
<g fill="currentColor" fill-opacity="0.08" stroke="currentColor"><rect x="200" y="84" width="120" height="22" /><rect x="320" y="84" width="120" height="22" /><rect x="440" y="84" width="120" height="22" /><rect x="80" y="118" width="240" height="20" /><rect x="200" y="142" width="240" height="20" /><rect x="320" y="166" width="240" height="20" /><rect x="440" y="190" width="240" height="20" /><rect x="224" y="226" width="168" height="22" /><rect x="464" y="226" width="120" height="22" /><rect x="224" y="264" width="360" height="22" /></g>  
<g fill="currentColor"><text x="5" y="99">Tumbling</text><text x="5" y="166">Sliding</text><text x="5" y="235">Session</text><text x="5" y="249">before :07</text><text x="5" y="273">Session</text><text x="5" y="287">after :07</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="260" y="99">2</text><text x="380" y="99">1</text><text x="500" y="99">1</text><text x="200" y="132">2</text><text x="320" y="156">3</text><text x="440" y="180">2</text><text x="560" y="204">1</text><text x="308" y="241">2 clicks</text><text x="524" y="241">1 click</text><text x="404" y="279">4 clicks</text></g>  
</svg>

#### 1. Tumbling windows: fixed size, no overlap

A **tumbling window** cuts time into equal blocks that sit edge to edge. With size 5, the blocks are `[0,5)`, `[5,10)`, `[10,15)`, and so on.

To find an event's block, ask how far it is past the last boundary, then step back that far. The `%` operator gives that remainder, the same operator you used for modulo bucketing.

| Event `t` | `t % 5` (distance past boundary) | Start `t - (t % 5)` | Window |
| --- | --- | --- | --- |
| 1 | 1 | 0 | `[0,5)` |
| 3 | 3 | 0 | `[0,5)` |
| 11 | 1 | 10 | `[10,15)` |
| 7 | 2 | 5 | `[5,10)` |

$$
\text{start} = t - (t \bmod \text{size})
$$

The window depends only on the event's own time and the size. Arrival order cannot change it, so a replay assigns the event to the same window.

The same idea in PostgreSQL (version 14 or later) uses `date_bin`, which rounds a timestamp down to a block boundary. The last argument is the **origin**, the instant from which blocks are measured.

```sql
SELECT date_bin('5 minutes', event_time,
                TIMESTAMPTZ '2026-01-01 00:00:00+00') AS window_start,
       COUNT(*) AS clicks
FROM clicks
GROUP BY window_start;
```

#### 2. Sliding windows: fixed size, a new one every step

A **sliding window** has two settings:

- **size:** how much time each window covers
- **slide:** how far apart the window starts are

With size 10 and slide 5, a new 10-minute window starts every 5 minutes, so neighbouring windows overlap.

**Why the method works.** A window contains `t` when `start ≤ t < start + size`. Rearranging gives `t - size < start ≤ t`. So you:

1. Find the latest start at or before `t`, which is `t - (t % slide)`.
2. Step backwards by `slide` while the start is still greater than `t - size`.

**Trace for `t = 7`, size 10, slide 5.** The lower limit is `7 - 10 = -3`.

| Candidate start | Greater than -3? | Action |
| --- | --- | --- |
| 5 | yes | keep `[5,15)` |
| 0 | yes | keep `[0,10)` |
| -5 | no | stop |

```python
def windows_for_7():
    t, size, slide = 7, 10, 5
    start = t - (t % slide)          # latest window that has begun: 5
    found = []                       # accumulator, starts empty
    while start > t - size:          # repeat while this window still reaches t
        found.append((start, start + size))   # keep the pair (start, end)
        start = start - slide        # move to the previous window
    return found                     # [(5, 15), (0, 10)]
```

This refutes a common belief: **"every event belongs to exactly one window."** Here each click belongs to two, so the four window counts are `2 + 3 + 2 + 1 = 8` for only 4 clicks.

| Relationship | Windows containing one event |
| --- | --- |
| slide = size | exactly 1 (this is a tumbling window) |
| slide < size, size a multiple of slide | exactly `size / slide` |
| slide < size, not a multiple | varies by event (size 10, slide 4: `t=0` is in 3, `t=3` is in 2) |
| slide > size | 0 or 1, because there are holes between windows |

#### 3. Session windows: the data sets the edges

A **session window** groups events that happen close together. Its one setting is the **gap**, the amount of quiet time that separates two sessions.

Treat each event as claiming the range `[t, t + gap)`. Claims that overlap merge into one session. A session therefore runs from its first event to its last event **plus the gap**. In this unit, two events exactly one gap apart do *not* merge.

**Trace with gap 5, in arrival order:**

| Arrives | Its own claim | Overlaps | Sessions afterwards |
| --- | --- | --- | --- |
| 1 | `[1,6)` | nothing | `[1,6)` |
| 3 | `[3,8)` | `[1,6)` | `[1,8)` |
| 11 | `[11,16)` | nothing | `[1,8)`, `[11,16)` |
| 7 | `[7,12)` | **both** | `[1,16)` |

```python
def add_event(sessions, t, gap):
    start, end = t, t + gap                  # the new event's claim
    kept = []                                # sessions left untouched
    for s_start, s_end in sessions:
        if s_start < end and start < s_end:  # each begins before the other ends
            start = min(start, s_start)      # absorb: widen to cover both
            end = max(end, s_end)
        else:
            kept.append((s_start, s_end))
    kept.append((start, end))
    return sorted(kept)                      # put in time order
```

The loop checks **every** existing session because one new event can touch two of them.

This refutes a second belief: **"a session's bounds are known when its first event arrives."** The first click suggested `[1,6)`, and the final answer was `[1,16)`. An earlier event could also move the start backwards. Session edges stay **provisional** (subject to change) while more events can arrive.

**In Spark**, the three types are `window("event_time", "5 minutes")`, `window("event_time", "10 minutes", "5 minutes")`, and `session_window("event_time", "5 minutes")`. Names differ between tools: Kafka Streams calls the sliding window defined here a *hopping* window, and uses "sliding" for something else. Check the definition, not the name.

### Faded Example

A sensor records times in **seconds**. Fill in the blanks before opening each key.

> [!question] Part A: fixed windows
>
> 1. Tumbling, size 15, `t = 44`: `44 % 15 = ____`, so the window is `[____, ____)`.
> 2. Sliding, size 30, slide 10, `t = 44`: the latest start is `____`, the lower limit is `____`, and the windows are `____`.
> 3. Complete the function:
>
> 
>
```python
def sliding_starts(t, size, slide):
    start = t - (t % ______)
    starts = []
    while start > ______:
        starts.append(start)
        start = start - slide
    return starts
```

> [!check]- Answer & Why
>
> 1. `44 % 15 = 14`, so the window is `[30, 45)`. The event is 14 seconds past the boundary at 30.
> 2. The latest start is `40` and the lower limit is `44 - 30 = 14`. The windows are `[40,70)`, `[30,60)`, `[20,50)`. There are three because `30 / 10 = 3`.
> 3. The blanks are `slide` and `t - size`. Starts are spaced by **slide**, so rounding uses slide. **Size** decides how far back a window can start and still reach `t`.

> [!question] Part B: sessions with gap 10  
> Readings arrive in the order `20, 44, 27, 35`. Finish the last two rows.
>
| Arrives | Sessions afterwards |
| --- | --- |
| 20 | `[20,30)` |
| 44 | `[20,30)`, `[44,54)` |
| 27 | ____ |
| 35 | ____ |

> [!check]- Answer & Why
>
> - **After 27:** `[20,37)`, `[44,54)`. The claim `[27,37)` overlaps only the first session.
> - **After 35:** `[20,54)`. The claim `[35,45)` begins before 37 and ends after 44, so it overlaps both sessions and joins them.

### Boundary Conditions & Failure Modes

**Edges and alignment**

- **Exact boundaries:** `t = 5` belongs to `[5,10)`, not `[0,5)`. For sessions, engines can differ on a distance exactly equal to the gap, so test yours.
- **Alignment:** fixed windows are measured from an origin, not from your first event. A first click at 12:03 still falls in `[12:00, 12:05)`.
- **Local days:** a UTC day is usually not a shop's local day. Where clocks change for daylight saving, a local day can last 23 or 25 hours, so "size = 24 hours" is wrong.
- **Other languages:** Python's `%` with a positive divisor never returns a negative number. Some languages and databases do, which breaks the start formula for negative times.

**Data problems**

- **Wrong clock:** windowing by processing time puts delayed events in the wrong window, and a replay can give different answers.
- **Duplicates:** a retried event is counted twice. Deduplicate by stable event ID before counting.
- **Mixed users:** build sessions separately for each user. Otherwise one person's click can bridge another person's quiet gap.

**Design limits**

- **Sliding cost:** size 1 hour with slide 1 second puts every event into 3,600 windows.
- **Endless sessions:** an automated client that clicks every 4 minutes never leaves a 5-minute gap.
- **Empty windows:** grouping event rows produces no row for a window with no events. A missing row is not automatically a stored zero.

**Provisional results.** Tumbling and sliding window **edges** are fixed, but their **counts** can still rise when an out-of-order event arrives. For sessions, the edges, the counts, and even the **number of sessions** can change. Waiting longer gives more complete answers but later ones. The next unit takes up how to decide when to stop waiting.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. You may use these Python pieces:

| Piece | Meaning |
| --- | --- |
| `for t in sorted(times):` | visit the times from smallest to largest |
| `while condition:` | repeat while the condition is true |
| `if result and ...:` | true only if the list is not empty and the rest holds |
| `result[-1]` | the last item in a list |
| `pair[0]`, `pair[1]` | first and second value of a pair |
| `result.append((a, b))` | add a pair to the end |

> [!question] Problem 1: by hand  
> Events in seconds arrive in this order: `8, 21, 45, 60, 33`.
>
> 1. Tumbling, size 20: give the count in each window.
> 2. Sliding, size 30, slide 15: list the windows containing `60` and those containing `33`.
> 3. Sessions, gap 15: give the sessions before and after `33` arrives.

> [!check]- Answer & Why
>
> 1. `[0,20)`: 1; `[20,40)`: 2; `[40,60)`: 1; `[60,80)`: 1. The counts total 5 because tumbling windows do not overlap. The value 60 starts a new window since ends are excluded.
> 2. For 60: `[60,90)` and `[45,75)`. For 33: `[30,60)` and `[15,45)`. Each event is in `30 / 15 = 2` windows.
> 3. Before: `[8,36)`, `[45,60)`, `[60,75)`. After: `[8,60)`, `[60,75)`. The event 33 is within 15 of both 21 and 45. The events 45 and 60 are exactly one gap apart, so they stay separate.

> [!question] Problem 2: write both functions
>
> 1. Write `windows_for(t, size, slide)`, returning every `(start, end)` window that contains `t`.
> 2. Write `sessions(times, gap)` for a **complete** list of one user's times, in any order. Return `(start, end)` pairs. Sort first, then use an accumulator loop.

> [!check]- Answer & Why
>
> 
>
```python
def windows_for(t, size, slide):
    start = t - (t % slide)
    result = []
    while start > t - size:
        result.append((start, start + size))
        start = start - slide
    return result

def sessions(times, gap):
    result = []
    for t in sorted(times):
        if result and t < result[-1][1]:
            result[-1] = (result[-1][0], t + gap)   # extend the last session
        else:
            result.append((t, t + gap))             # open a new one
    return result
```
>
> **Why only the last session is checked:** after sorting, a new time can only extend the most recent session. This shortcut is unsafe for unsorted arrivals, which need the merge loop in `add_event`.
>
> **Test yourself:**
>
> - `windows_for(7, 5, 5)` gives `[(5, 10)]`.
> - `windows_for(7, 5, 10)` gives `[]`, because 7 falls in a hole.
> - `sessions([8, 21, 45, 60, 33], 15)` gives `[(8, 60), (60, 75)]`, matching your hand trace.

> [!question] Problem 3: transfer to a new case  
> A job stores sessions in a table whose primary key is `(user_id, session_start)`, and writes each result with an upsert. After clicks `1, 3, 11` it has written two rows. Click `7` then arrives and the job upserts the merged session.
>
> 1. What is in the table, and what is wrong with it?
> 2. How would you fix the write?
> 3. A teammate totals all the 10-minute, 5-minute-slide counts to get "clicks today". What happens?

> [!check]- Answer & Why
>
> 1. The table holds `(start 1, end 16, 4 clicks)` **and** the old `(start 11, end 16, 1 click)`. It reports 2 sessions and 5 clicks instead of 1 and 4. The upsert updated the row with start 1, but nothing removed the absorbed row. Repeating the upsert leaves the same table, so it is idempotent and still wrong.
> 2. In **one transaction**, delete that user's rows that overlap the merged range, then insert the merged row. Readers then never see a half-replaced result. This assumes one writer per user at a time.
>
>    
>
   ```sql
   BEGIN;
   DELETE FROM user_sessions
   WHERE user_id = 'ana' AND session_start < 16 AND session_end > 1;
   INSERT INTO user_sessions (user_id, session_start, session_end, clicks)
   VALUES ('ana', 1, 16, 4);
   COMMIT;
   ```
> 3. Each click is counted twice, because it belongs to two windows. Counts from overlapping windows cannot be added together. Use tumbling windows or the raw events for a daily total.

### Retention Anchors

**Decision cues**

| The requirement says | Use | You must choose |
| --- | --- | --- |
| "per 5 minutes" | Tumbling | size |
| "the last 10 minutes, every 5 minutes" | Sliding | size and slide |
| "per visit" or "per burst of activity" | Session | gap |

**Invariants**

- Windows here include the start and exclude the end.
- A fixed window's edges depend only on the event time, the settings, and the origin.
- A session's edges depend on the other events for the same user.
- Given the same complete set of events, the final sessions are the same in any arrival order.

**Error traps**

- Assuming one event means one window.
- Treating a session's first edges as final.
- Adding up counts from overlapping windows.
- Upserting merged sessions without removing the rows they absorbed.
