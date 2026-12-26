## Choosing the Delay from Observed Lateness

### Advance Organizer

**Where you are.** The previous unit gave you the watermark rule and treated the delay bound `D` as given. This unit shows where `D` comes from: you measure it from records.

**Refreshers.**

- **Event-time watermark:** a marker saying "I now treat event times earlier than `W` as complete", computed here as `W = M − D`, where `M` is the largest event time seen so far.
- **Filter and aggregate:** `WHERE` keeps the rows that match a condition, and `COUNT`, `SUM` and `MAX` summarize them.

**The broken pipeline.** A shop's tills send one event per order, and a pipeline counts orders in one-minute tumbling windows. The dashboard reports **2 orders** for the minute starting 12:01. The source database holds **3**. Nothing crashed. The third order happened at 12:01:20 but reached the pipeline after that minute's count had been finalized.

**Convention used throughout.**

- A window `[start, end)` is finalized when `W ≥ end`.
- Each arriving event is judged against the watermark as it stood just before that event arrived.
- All events in the first example come from one partition.

> [!question] Entry Prediction  
> Across 20 events, the average lateness is 30 seconds (lateness here means how far an event's time is behind the newest event time already seen). A teammate says: "Set `D = 30 s` and we will catch nearly everything."
>
> What share of the 20 events will arrive behind the watermark?  
> **A.** Almost none **B.** About half **C.** The average alone cannot tell you
>
> Commit to a letter and a reason before opening.

> [!check]- Answer & Why  
> **C.** The average combines all the lateness values into one number. It does not say how many values lie above any cut-off. In the data below, `D = 30 s` leaves 3 of 20 events (15%) behind the watermark. A different set of values with the same average could give a very different share.

### Concrete-to-Abstract Model

#### Step 1: Measure lateness for each event

**Lateness** of an event is how many seconds its event time falls behind the largest event time seen before it arrived. An event that is the newest so far has lateness 0.

The table lists events **in arrival order**.

| # | Event time | Largest seen before | Lateness (s) |
| --- | --- | --- | --- |
| 1 | 12:00:10 | none | 0 |
| 2 | 12:00:50 | 12:00:10 | 0 |
| 3 | 12:00:48 | 12:00:50 | 2 |
| 4 | 12:01:40 | 12:00:50 | 0 |
| 5 | 12:01:30 | 12:01:40 | 10 |
| 6 | 12:02:30 | 12:01:40 | 0 |
| 7 | 12:02:27 | 12:02:30 | 3 |
| 8 | 12:03:30 | 12:02:30 | 0 |
| 9 | 12:02:45 | 12:03:30 | 45 |
| 10 | 12:04:10 | 12:03:30 | 0 |
| 11 | 12:04:05 | 12:04:10 | 5 |
| 12 | 12:05:10 | 12:04:10 | 0 |
| 13 | 12:04:50 | 12:05:10 | 20 |
| 14 | 12:05:00 | 12:05:10 | 10 |
| 15 | 12:06:10 | 12:05:10 | 0 |
| 16 | 12:04:40 | 12:06:10 | 90 |
| 17 | 12:07:00 | 12:06:10 | 0 |
| 18 | 12:06:45 | 12:07:00 | 15 |
| 19 | 12:08:00 | 12:07:00 | 0 |
| 20 | 12:01:20 | 12:08:00 | **400** |

Row 20 is the missing order. It is a **straggler**: an event that shows up far behind the others.

#### Why not "arrival time minus event time"?

That quantity is the gap between your two clocks, processing time and event time. It measures **total delay**, which is not the same as disorder.

Suppose every event takes exactly 10 minutes to arrive, in perfect order. Total delay is 600 s for each one, but lateness is 0. The watermark follows event times, so even `D = 0` leaves nothing behind it. Results are 10 minutes old, but none are missed.

#### Step 2: Sort and count

```text
position:  1 … 10 | 11  12  13  14  15  16  17  18  19   20
lateness:  0 … 0  |  2   3   5  10  10  15  20  45  90  400
```

The **p-th percentile** is a value that at least p% of the measurements are less than or equal to. To find it by the **nearest-rank** method:

1. Sort the `n` values from smallest to largest.
2. Compute the position $k = \lceil p \times n / 100 \rceil$, where $\lceil\ \rceil$ means "round up to a whole number".
3. Read the value at position `k`.

For the 90th percentile (p90): $k = \lceil 90 \times 20 / 100 \rceil = 18$, and the value at position 18 is **45 s**. Only 90 and 400 are larger, so 2 of 20 events (10%) exceed it.

Some tools estimate a value *between* two neighbouring measurements instead, so their percentiles can differ slightly from this method. PostgreSQL's `percentile_disc` picks an actual value as nearest rank does, while `percentile_cont` interpolates (estimates in between).

#### Step 3: See what each choice costs

A window ending at `E` is finalized only once some event arrives with event time at least `E + D`. A larger `D` therefore catches more stragglers and makes every result wait longer. This is the **completeness-latency trade-off**: completeness is how much of the data a result includes, and latency is how long you wait for it.

| `D` (s) | Behind the watermark | Actually missed their 1-minute window | Extra event time waited after window end |
| --- | --- | --- | --- |
| 0 | 50% | 25% | 0 s |
| 15 | 20% | 15% | 15 s |
| 30 | 15% | 15% | 30 s |
| 45 | 10% | 10% | 45 s |
| 90 | 5% | 5% | 90 s |
| 400 | 0% | 0% | 400 s |

```mermaid
flowchart LR
    A["Events in arrival order"] --> B["Track largest event time M"]
    B --> C["Lateness = max(0, M - event time)"]
    C --> D["Sort and count"]
    D --> E["Choose delay bound D"]
    E -->|"larger D"| F["Fewer events left behind"]
    E -->|"larger D"| G["Results finalize later"]
```

#### The invariant

For an event with event time $t$, arriving when the largest time seen is $M$:

$$
\text{lateness} = \max(0,\ M - t)
$$

$$
\text{behind the watermark} \iff t < M - D \iff \text{lateness} > D
$$

An event **misses its window** only if the window has already been finalized. That requires it to be behind the watermark, but being behind is not always enough. So, for the same events:

$$
\text{fraction missed} \le \text{fraction with lateness} > D
$$

The right-hand side is the **worst case**. It does not depend on window size, which makes it a safe number to quote.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Requirement:** at most 10% of events behind the watermark, and no more than 60 s of extra event-time waiting.

1. **Measure lateness in arrival order.** Sorting by event time first would erase the disorder you are trying to measure.
2. **Turn the requirement into a percentile.** At most 10% above `D` means p90.
3. **Find the position.** $k = 18$, so `D = 45 s`.
4. **Verify by counting.** Lateness above 45 occurs in rows 16 and 20, which is 2/20. Always count, because tied values can make the real share differ from the one you targeted.
5. **Check the waiting budget.** 45 s is within 60 s.
6. **State the result with its evidence.** "On these 20 events, `D = 45 s` leaves 10% behind the watermark, so it misses at most 10%."

**Behind is not the same as missed.** Take row 13 with `D = 15 s`. Its lateness is 20 s, so it is behind: `W = 12:05:10 − 15 s = 12:04:55`, and the event time is 12:04:50. But its window ends at 12:05:00, which `W` has not reached. The window is still open, so the order is counted.

The same count in SQL, with one row per event in `lateness_log`:

```sql
SELECT COUNT(*) FROM lateness_log WHERE lateness_s > 45;  -- 2
SELECT COUNT(*) FROM lateness_log;                        -- 20
```

#### The same method as code

```python
import math

def lateness_values(events):
    """events: (event_id, partition, event_time_s) tuples in arrival order."""
    largest = {}   # partition -> largest event time seen
    seen = {}      # event_id -> True
    values = []
    for event_id, partition, t in events:
        if event_id in seen:          # redelivered copy, not a new event
            continue
        seen[event_id] = True
        m = largest.get(partition, t)
        values.append(max(0, m - t))
        largest[partition] = max(m, t)
    return values

def pick_delay(values, percent):      # percent from 1 to 100
    ordered = sorted(values)
    k = math.ceil(percent * len(ordered) / 100)
    return ordered[k - 1]

def fraction_behind(values, d):
    return sum(1 for x in values if x > d) / len(values)
```

Two lines protect the measurement:

- **Skipping repeated event IDs.** Under at-least-once delivery, a copy resent an hour later would otherwise look like an hour-late event.
- **Keeping `largest` per partition.** Watermarks are formed per partition and then combined by taking the minimum, which already absorbs one partition running behind another. An idle partition that was excluded and later returns is a separate risk that these numbers do not cover.

#### Faded practice

> [!question] Complete the analysis  
> Event times are seconds after 09:00, listed in arrival order, from one partition:
>
> `20, 35, 30, 70, 40, 90, 88, 150, 60, 160`
>
> The first five lateness values are `0, 0, 5, 0, 30`.
>
> 1. Fill in the other five.
> 2. Find `D` so that at most 20% of events are behind the watermark.
> 3. Count the share behind.
> 4. With windows `[0,60)`, `[60,120)`, `[120,180)`, which events actually miss their window?

> [!check]- Answer & Why
>
> 1. The other five are `0, 2, 0, 90, 0`. Each is the largest earlier event time minus this event time, floored at 0.
> 2. Sorted: `0,0,0,0,0,0,2,5,30,90`. At most 20% behind means p80, so $k = 8$ and `D = 5 s`.
> 3. The values 30 and 90 exceed 5, so 2/10 = 20%.
> 4. Both miss. The event at time 40 arrives when `W = 70 − 5 = 65`, past its window end of 60. The event at time 60 arrives when `W = 150 − 5 = 145`, past its window end of 120. Here the worst case and the actual result coincide, which you can only know by checking the window ends.

#### Misconception repair

**"The average delay is a safe bound."** It is not. The average lateness here is 600 / 20 = 30 s, and `D = 30 s` leaves 15% behind.

The average also reacts to *how late* the stragglers are, not only to *how many* there are. Change the 400 to 4000 and the average jumps to 210 s, while p90 stays at 45 s. The number of events above 45 s has not changed. Choose `D` from the share you can afford to miss.

**"A large enough finite delay guarantees completeness."** It does not. `D = 400 s` misses 0% of *this sample* only because 400 s is the largest value in it. Tomorrow a till could lose its network for two hours. For any finite `D`, an event later than `D` can occur unless something upstream prevents it.

If an upstream system rejects events older than some limit, the guarantee covers only the **accepted** events. The rejected orders are still absent from the result. A percentile describes what you measured, not what must happen next.

#### Before trusting a measured number

| Trap | Effect | Response |
| --- | --- | --- |
| Sample is very recent | Stragglers still on their way are absent, so `D` looks too small | Measure a period old enough for them to have arrived |
| Sample covers only calm days | Outages are missing | Include known bad periods and measure again over time |
| Sample is tiny | With 20 values, p99 is just the maximum | Collect far more before quoting high percentiles |
| One till's clock runs an hour ahead | `M` jumps forward and normal events look about an hour late | Inspect future-dated event times before measuring |

`D` controls only how long to wait for disordered events. It does not make duplicate delivery safe (that needs an idempotent sink), reveal hard deletes (log-based CDC does that), or show that values are correct. It is also separate from the **recovery watermark**, which determines where a pipeline restarts.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Source A delivers every event exactly 5 minutes after it happens, in order. Source B delivers most events within 1 second, but 8% arrive up to 200 s behind newer events. You want at most 1% behind the watermark. Which source forces a larger `D`, and why?

> [!check]- Answer & Why  
> **Source B.** The watermark is built from event times, so what matters is disorder relative to the newest event seen. A has lateness 0 throughout and needs no delay bound for disorder, although its results are still about 5 minutes old because of transit. B has 8% of events out of order, well above the 1% allowance. Its exact `D` depends on how those lateness values are distributed, so measure them. A value of 200 s would cover all those observed.

> [!question] 2. Apply it to a new system  
> A clinic queue system records lateness for 1,000 events:
>
| Lateness | Events |
| --- | --- |
| 0 s | 900 |
| 1–10 s | 60 |
| 11–60 s | 25 |
| 61–300 s | 10 |
| over 300 s (largest: 3 hours) | 5 |
>
> The requirements are at most 2% behind the watermark and at most 120 s of extra waiting. Choose `D` from 10, 60 or 300 s, and state the worst-case miss share. Then say what happens if the owner now demands that no event ever be missed.

> [!check]- Answer & Why  
> **`D = 60 s`, with at most 1.5% missed on this sample.**
>
> - `D = 10 s` leaves 25 + 10 + 5 = 40 events behind (4%), which breaks the 2% limit.
> - `D = 60 s` leaves 10 + 5 = 15 behind (1.5%), which meets both limits.
> - `D = 300 s` leaves 0.5% behind but breaks the waiting limit.
>
> The exact p98 is at position 980, somewhere in the 11–60 s group. You need the individual values to find a value smaller than 60 s.
>
> A "never miss" demand cannot be met by choosing `D`. Even the observed 3 hours (10,800 s) breaks the waiting budget, and a later event could exceed it. The owner must accept a miss rate, or the pipeline needs a separate way of handling events that arrive too late, which is the next unit's subject.

### Retention Anchors

**Core primitives**

- **Lateness:** `max(0, largest event time seen before − this event time)`, per partition.
- **Nearest-rank percentile:** sort, take position $\lceil p \times n / 100 \rceil$.
- **Delay bound `D`:** chosen from the share of events you can afford to leave behind.

**Causal edges**

- Larger `D` → watermark trails further → fewer events left behind.
- Larger `D` → windows finalize later → staler results.
- Lateness above `D` → event is behind the watermark → it *may* miss its window.

**Boundary conditions**

- The fraction with lateness above `D` is the worst-case miss share for the measured events, not a forecast.
- The average cannot tell you that fraction.
- No finite `D` alone guarantees completeness.
- Uniform transit delay makes results old without making events late.
