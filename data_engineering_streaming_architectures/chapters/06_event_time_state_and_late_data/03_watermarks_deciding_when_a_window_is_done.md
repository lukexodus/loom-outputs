## Watermarks: Deciding When a Window Is Done

### Advance Organizer

A **window** is a slice of event time whose events are aggregated together. **Event time** is when something happened, and **processing time** is when your program handles it. This unit answers the question windows leave open: **when may the program publish a window's result?**

The input is unbounded and events arrive out of order, so the program can never observe that "nothing else is coming for 12:00." It has to decide.

| Refresher | One sentence |
| --- | --- |
| Windows | A tumbling window is a fixed-size, non-overlapping slice such as `[0, 60)`, which includes 0 and excludes 60. |
| Percentiles | The p-th percentile by rank is the value at position $\lceil p/100 \times n \rceil$ in a sorted sample of $n$ values. |
| Partitioned logs | A Kafka-style topic keeps order within each partition, not across partitions. |

**Convention:** all event times below are seconds after 12:00:00, so `75` means 12:01:15.

> [!question] Entry Prediction  
> A turnstile sends tap events. You count taps in the window `[0, 60)`. Their event times reach you in this order: `5, 20, 62, 48, 75, 55`.
>
> After which arrival would you publish the count? Write down your rule before reading on.

> [!check]- Answer & Why  
> No choice is provably safe; each one trades waiting time against completeness.
>
> - Publish at `62` (the first event past the window): count = 2, missing `48` and `55`.
> - Publish at `75` (an event at least 10 s past the end): count = 3, missing `55`.
> - Wait longer: you might get all 4, but the result comes later, and you still cannot prove that nothing else is coming.
>
> A watermark turns your choice into an explicit, repeatable rule.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one rule of thumb

Suppose you decide: *"Events may be jumbled, but I will assume none shows up more than 10 seconds behind the newest one I have already seen."*

That sentence contains all the moving parts:

- **Out-of-orderness** of an event: how far its event time is behind the newest event time seen before it. It is zero if the event is the newest so far.
- **Out-of-orderness bound** $B$: the amount of disorder you choose to wait for. Here $B = 10$.
- **Watermark** $W$: the program's current statement, "I treat event time as complete up to here." With one partition, $W = \text{newest event time seen} - B$.
- **Window trigger**: the rule for when a window's result is emitted. This unit's trigger is *fire once when $W \ge$ window end*. To **fire** is to emit the result.
- **Late event**: an event that arrives after its window has already fired.

#### Worked Example 1: one partition, B = 10, 60-second windows

For each arrival, do three things in order: (1) check whether its window already fired, (2) if not, count it, (3) advance $W$ and fire any window that $W$ has reached.

| # | Event time | Its window | Verdict | Newest | $W$ after | Fires | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 5 | [0,60) | counted | 5 | −5 |  | $5-10$ |
| 2 | 20 | [0,60) | counted | 20 | 10 |  |  |
| 3 | 62 | [60,120) | counted | 62 | 52 |  | $52 < 60$, so `[0,60)` stays open |
| 4 | 48 | [0,60) | **counted** | 62 | 52 |  | Older than $W$, but its window is still open |
| 5 | 75 | [60,120) | counted | 75 | 65 | **[0,60) = 3** | $65 \ge 60$ |
| 6 | 55 | [0,60) | **late** | 75 | 65 |  | Window already fired |
| 7 | 112 | [60,120) | counted | 112 | 102 |  |  |
| 8 | 131 | [120,180) | counted | 131 | 121 | **[60,120) = 3** | $121 \ge 120$ |
| 9 | 118 | [60,120) | **late** | 131 | 121 |  | Window already fired |

Compare rows 4 and 6. Lateness is decided by **whether the window has fired**, not only by whether the event is older than $W$.

#### Representational: the watermark is a staircase

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" font-family="sans-serif" font-size="12" width="100%">  
<title>Watermark staircase over an out-of-order trace (svg_diagram)</title>  
<text x="50" y="16" fill="currentColor" font-weight="bold">Watermark over arrivals, B = 10 (svg_diagram)</text>  
<circle cx="370" cy="12" r="5" fill="`#16a34a`" /><text x="380" y="16" fill="currentColor">counted</text>  
<circle cx="450" cy="12" r="5" fill="none" stroke="`#dc2626`" stroke-width="2.5" /><text x="460" y="16" fill="currentColor">late</text>  
<line x1="510" y1="12" x2="535" y2="12" stroke="`#2563eb`" stroke-width="3" /><text x="541" y="16" fill="currentColor">watermark</text>  
<line x1="50" y1="325" x2="620" y2="325" stroke="currentColor" />  
<line x1="50" y1="30" x2="50" y2="325" stroke="currentColor" />  
<line x1="50" y1="190" x2="620" y2="190" stroke="#888" stroke-dasharray="6 4" /><text x="56" y="184" fill="currentColor">window end 60</text>  
<line x1="50" y1="70" x2="620" y2="70" stroke="#888" stroke-dasharray="6 4" /><text x="56" y="64" fill="currentColor">window end 120</text>  
<path d="M70 320 H135 V290 H200 V206 H330 V180 H460 V106 H525 V68 H590" fill="none" stroke="`#2563eb`" stroke-width="2.5" />  
<g fill="`#16a34a`"><circle cx="70" cy="300" r="5" /><circle cx="135" cy="270" r="5" /><circle cx="200" cy="186" r="5" /><circle cx="265" cy="214" r="5" /><circle cx="330" cy="160" r="5" /><circle cx="460" cy="86" r="5" /><circle cx="525" cy="48" r="5" /></g>  
<g fill="none" stroke="`#dc2626`" stroke-width="2.5"><circle cx="395" cy="200" r="6" /><circle cx="590" cy="74" r="6" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="290">5</text><text x="135" y="260">20</text><text x="200" y="175">62</text><text x="265" y="233">48</text><text x="330" y="149">75</text><text x="395" y="220">55</text><text x="478" y="90">112</text><text x="525" y="37">131</text><text x="590" y="94">118</text><text x="330" y="255">▲ fires [0,60)</text><text x="525" y="140">▲ fires [60,120)</text><text x="70" y="341">1</text><text x="135" y="341">2</text><text x="200" y="341">3</text><text x="265" y="341">4</text><text x="330" y="341">5</text><text x="395" y="341">6</text><text x="460" y="341">7</text><text x="525" y="341">8</text><text x="590" y="341">9</text><text x="335" y="362">arrival order (vertical axis: event time)</text></g>  
</svg>

The blue line only moves up. Each time it crosses a dashed window end, that window fires.

#### Faded Example: you finish the trace

> [!question] Complete rows 4–7 (B = 5, 30-second windows)
>
| # | Event time | Verdict | Newest | $W$ after | Fires |
| --- | --- | --- | --- | --- | --- |
| 1 | 8 | counted | 8 | 3 |  |
| 2 | 27 | counted | 27 | 22 |  |
| 3 | 33 | counted | 33 | 28 |  |
| 4 | 22 | ? | ? | ? | ? |
| 5 | 36 | ? | ? | ? | ? |
| 6 | 29 | ? | ? | ? | ? |
| 7 | 66 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Event time | Verdict | Newest | $W$ after | Fires |
| --- | --- | --- | --- | --- | --- |
| 4 | 22 | counted | 33 | 28 |  |
| 5 | 36 | counted | 36 | 31 | `[0,30)` = 3 |
| 6 | 29 | **late** | 36 | 31 |  |
| 7 | 66 | counted | 66 | 61 | `[30,60)` = 2 |
>
> - Row 4: `[0,30)` ends at 30 and $W = 28$, so it is still open.
> - Row 5: $W = 31$ reaches 30, so the window fires with `8, 27, 22`.
> - Row 6: `29` belongs to a window that has fired.
> - Row 7: $W = 61$ passes 60, firing `33, 36`. The event `66` sits in `[60,90)`.

#### Abstract: the invariant, including several partitions

A consumer reading several partitions receives an interleaving of them. One partition may be far ahead of another, so each partition $p$ tracks its own newest event time $M_p$. The combined watermark is the **minimum across partitions**, because the slowest partition may still be holding old events.

$$
W = \max\Big(W_{\text{previous}},\ \min_{p\,\in\,\text{active}} (M_p - B)\Big)
$$

- **Fire** a window when $W \ge \text{end}$.
- An arriving event is **late** if its window's end is $\le W$.
- **Active** means not marked idle (covered below). A partition that has sent nothing yet holds $W$ at $-\infty$, meaning "no watermark."
- The outer $\max$ stops $W$ from moving backward, since an emitted result has already left the operator.

```mermaid
flowchart TD
    E["Arriving event: partition and event time"] --> Q{"Is its window end at or below W?"}
    Q -- "yes" --> L["Late: not counted"]
    Q -- "no" --> C["Count it in its window"]
    L --> M["Update that partition's newest event time"]
    C --> M
    M --> W["W = minimum of newest minus B over active partitions, never decreasing"]
    W --> T{"Has W reached a window end?"}
    T -- "yes" --> F["Fire that window"]
    T -- "no" --> O["Keep windows open"]
```

#### Worked Example 2: two partitions, B = 10

| # | Partition, time | $M_0$ | $M_1$ | $W$ after | Fires | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | P0, 30 | 30 | none | none |  | P1 is unknown |
| 2 | P1, 25 | 30 | 25 | 15 |  | $\min(20, 15)$ |
| 3 | P0, 80 | 80 | 25 | 15 |  | P1 holds it back |
| 4 | P0, 95 | 95 | 25 | 15 |  |  |
| 5 | P1, 40 | 95 | 40 | 30 |  | `40` is counted |
| 6 | P1, 72 | 95 | 72 | 62 | **[0,60) = 3** | $\min(85, 62)$ |

Had the program used the newest time across *all* partitions, $W$ would have been 70 at step 3. The window would have fired with only 2 events, and `40` would have been late, even though P1 delivered it in perfect order.

### First-Principles Mechanism & Misconceptions

#### Why it is built this way

- **Why derive $W$ from event times?** They measure how far the *data* has progressed, whatever speed you read it at.
- **Why subtract $B$?** The newest event shows how far the source has reached, not that everything before it has arrived.
- **Why take the minimum?** Completeness is a claim about every input, so the least advanced input limits it.

This gives a useful conditional invariant. If every event is at most $B$ behind the newest earlier event **in its own partition**, then no event is ever late, however the partitions interleave. This assumes that all partitions are known from the start and none is marked idle.

The reason: such an event has $t \ge M_p - B \ge W$, and its window end is greater than $t$, so that window cannot have fired.

#### Misconception 1: "A watermark guarantees no older event will arrive"

> [!question] Predict  
> $W = 65$. Can an event with event time 55 still arrive?

> [!check]- Answer & Why  
> **Yes.** Worked Example 1, row 6, is exactly this case.
>
> **Refute:** $W$ is computed from what has *already* arrived plus your chosen $B$. Nothing in that calculation can stop a producer retrying, or a phone reconnecting, with old events.
>
> **Repair:** a watermark is usually an **estimate** of completeness, not a promise about the source. It becomes a guarantee only if something actually enforces the disorder bound and the conditions above hold.

#### Misconception 2: "The watermark is the wall clock minus the allowed delay"

> [!question] Predict  
> Your consumer is stopped for 5 minutes, then drains the backlog. At wall-clock 300, it reads events with times `5, 20, 62`. Compare $W = \text{clock} - 10$ with $W = \text{newest event time} - 10$.

> [!check]- Answer & Why  
> **Refute:** the clock rule gives $W = 290$ immediately. The windows `[0,60)` and `[60,120)` count as finished before their events are read, so all three events are late. The event-time rule gives $W = -5, 10, 52$, exactly as in a live run.
>
> **Repair:** the watermark advances because **events carry it forward**. This is what lets a replay follow event time instead of the clock on the day you rerun it.
>
> The same idea explains a second case: if every event arrives exactly one hour late but **in order**, then $B = 0$ produces no late events. $B$ covers disorder, not total transit delay.

#### Boundary: an idle partition stalls the watermark

Continue Worked Example 2, where P1 now goes silent:

| # | Input | $W$ | Result |
| --- | --- | --- | --- |
| 7 | P0, 140 | 62 | Nothing fires |
| 8 | P0, 200 | 62 | Still nothing; open windows pile up in memory |
| 9 | P1 marked idle | 190 | `[60,120)` = 3 and `[120,180)` = 1 fire |
| 10 | P1 wakes with 90 | 190 | **Late**; $W$ does not move back |

**Marking idle** means excluding a partition from the minimum after it has sent nothing for a set period of *processing* time. The wall clock is used here to detect silence, not to set event time.

The trade-off: if P1 was only stalled, not truly quiet, excluding it can make its backlog late.

A second limit: with the rule used here, if **all** partitions go silent, no new event raises $W$, and the last window stays open. Marking them idle does not supply a newer event time.

#### Runnable experiment

Save as `watermark.py` and run `python3 watermark.py`.

```python
B, SIZE = 10, 60

def run(events, partitions):
    newest = {p: float("-inf") for p in partitions}
    idle, windows, wm = set(), {}, float("-inf")

    for p, t in events:
        if t == "idle":                      # stands in for an idle timeout
            idle.add(p)
        else:
            idle.discard(p)
            start = t // SIZE * SIZE
            if start + SIZE <= wm:
                print(f"LATE {p} t={t} (wm={wm})")
            else:
                windows[start] = windows.get(start, 0) + 1
            newest[p] = max(newest[p], t)

        active = [newest[q] for q in partitions if q not in idle]
        if active:
            wm = max(wm, min(active) - B)
        for s in sorted(windows):
            if s + SIZE <= wm:
                print(f"FIRE [{s},{s + SIZE}) count={windows.pop(s)} (wm={wm})")

run([("P0", 30), ("P1", 25), ("P0", 80), ("P0", 95), ("P1", 40), ("P1", 72),
     ("P0", 140), ("P0", 200), ("P1", "idle"), ("P1", 90)], ["P0", "P1"])
```

Expected output:

```text
FIRE [0,60) count=3 (wm=62)
FIRE [60,120) count=3 (wm=190)
FIRE [120,180) count=1 (wm=190)
LATE P1 t=90 (wm=190)
```

> [!question] Predict before editing  
> Change `min(active)` to `max(active)`. Which output changes?

> [!check]- Answer & Why
>
> 
>
```text
FIRE [0,60) count=2 (wm=70)
LATE P1 t=40 (wm=85)
FIRE [60,120) count=3 (wm=130)
FIRE [120,180) count=1 (wm=190)
LATE P1 t=90 (wm=190)
```
>
> The fast partition now drags $W$ forward. The first window loses `40`, although P1 was never out of order.

### Contrasting Cases

#### Same arrivals, different bounds

Input from Worked Example 1: `5, 20, 62, 48, 75, 55, 112, 131, 118`.

| $B$ | `[0,60)` fires at arrival | Its count | `[60,120)` within this trace | Late events |
| --- | --- | --- | --- | --- |
| 0 | #3 | 2 | fires at #8 with 3 | 3 (`48, 55, 118`) |
| 10 | #5 | 3 | fires at #8 with 3 | 2 (`55, 118`) |
| 30 | #7 | 4 | **has not fired** ($W = 101$) | 0 |

A larger $B$ buys completeness with delay. It does not change which window an event belongs to.

#### Is it a watermark?

| Case | Watermark? | Reasoning |
| --- | --- | --- |
| Server logs with sub-second disorder, $B = 2$ s | Yes | A small bound matches small observed disorder. |
| Field sensors that upload in bursts after reconnecting | Yes, but fragile | Large disorder pushes $B$ up, and quiet partitions need an idle rule. |
| **Non-example:** "publish every 60 s of wall clock" | No | This is a trigger, but it makes no claim about event-time completeness. |
| **Non-example:** a Polars batch job over one closed file | Not needed | The input is bounded, so end of file says when to publish. It says nothing about records that never reached the file. |

#### Engines differ

| Engine | How the watermark behaves |
| --- | --- |
| Apache Flink | With watermarking applied at the Kafka source, it tracks each partition and combines by minimum. `forBoundedOutOfOrderness` sets $B$, and `withIdleness` sets the idle timeout. |
| Spark Structured Streaming | For one input stream, it uses the largest event time seen minus the threshold, updated between micro-batches (small groups of records processed together). It does **not** take a per-partition minimum, so a fast partition can pull it ahead. |

Flink also emits watermarks periodically rather than after every event. For events that break the bound, the verdict can therefore depend on timing and differ between a live run and a replay. The hand traces here assume an update after every event.

#### Choosing B from data

For each event, measure $\max(0,\ M_p - t)$ **before** updating $M_p$. Suppose 20 measurements, sorted, are:

`0,0,0,0,0,0,0,0,1,1,2,2,3,3,4,5,7,9,14,95`

| Percentile | Rank | Candidate $B$ | Events in sample exceeding $B$ |
| --- | --- | --- | --- |
| p90 | 18 | 9 s | 2 of 20 |
| p95 | 19 | 14 s | 1 of 20 |
| p100 | 20 | 95 s | 0 of 20 |

Moving from 14 to 95 adds 81 seconds of event-time waiting to **every** window to cover one observed event. An event exceeding $B$ is *at risk* of being late, not certainly late: its window may still be open. A past sample also does not limit future disorder.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> State how $W$ is computed with several partitions, when a window fires, and when an event is late. Why the minimum?

> [!check]- Answer & Why
>
> - $W$ is the minimum of $(M_p - B)$ over active partitions, never allowed to decrease.
> - A window fires when $W \ge$ its end.
> - An event is late if its window has already fired.
>
> The minimum is used because a slow partition may still hold events for a window that faster partitions have moved past.

> [!question] 2. Discrimination  
> The window is `[0,60)`. Which events are late?
>
> - (a) $W = 55$, event time 50 arrives.
> - (b) $W = 61$, event time 59 arrives.
> - (c) $W = 40$, event time 45 arrives one hour of wall-clock time after it happened.

> [!check]- Answer & Why  
> Only **(b)**.
>
> - (a) is behind the watermark, but `[0,60)` has not fired.
> - (b) belongs to a window that fired when $W$ reached 60.
> - (c) has a large transit delay, but the window is still open. Wall-clock age is not the test.

> [!question] 3. Novel transfer  
> Use $B = 20$, 100-second windows, and partitions A and B. The arrivals are:
>
> `A90, B110, A130, B95, A175, B150, B99, A260`
>
> List what fires and what is late. Then say what changes if B is marked idle after `A260`.

> [!check]- Answer & Why
>
| Arrival | $W$ after | Outcome |
| --- | --- | --- |
| A90 | none | counted |
| B110 | 70 | counted |
| A130 | 90 | counted |
| B95 | 90 | counted; `[0,100)` still open |
| A175 | 90 | counted |
| B150 | 130 | `[0,100)` fires with 2 |
| B99 | 130 | **late** |
| A260 | 130 | nothing fires, since B holds $W$ back |
>
> Marking B idle gives $W = 260 - 20 = 240$. `[100,200)` fires with 4 (`110, 130, 175, 150`). `[200,300)` remains open.

> [!question] 4. Debugging, linked to partitioned logs  
> A topic has 12 partitions and is keyed by store ID. There are 8 stores. Events are flowing, consumer lag is near zero, there are no errors, and **no window has ever fired**. The watermark combines partitions by minimum. Diagnose and fix.

> [!check]- Answer & Why  
> Eight distinct keys can occupy at most 8 partitions, so at least 4 partitions never receive data. Each remains at $-\infty$, which keeps the minimum at $-\infty$.
>
> Fix it with an idle timeout. Changing the key or partition layout can also help, but check the effect on per-key ordering, and note that hashing does not guarantee every partition gets a key.
>
> Low lag only shows that available records are being read. It does not show that event time is advancing.

> [!question] 5. Spiral link: percentiles  
> Ten out-of-orderness values are `0,0,1,1,2,3,4,6,12,40` seconds. Choose the p90 bound. Why would arrival delay (processing time minus event time) be the wrong sample?

> [!check]- Answer & Why  
> The rank is $\lceil 0.9 \times 10 \rceil = 9$, so $B = 12$ s. One sampled value, 40, exceeds it.
>
> Arrival delay includes delay shared by all events, such as a slow link or a paused consumer. The watermark already follows event times, so $B$ only needs to cover **relative disorder**.

### Retention Anchors

**Primitives**

- **Out-of-orderness bound $B$:** the disorder you choose to wait for.
- **Watermark $W$:** an event-time completeness estimate that never moves backward.
- **Minimum across partitions:** the slowest active input sets $W$.
- **Window trigger:** here, fire when $W \ge$ window end.

**Causal edges**

- Newer events → higher $M_p$ → higher $W$, if that partition was limiting the minimum → windows fire.
- Larger $B$ → fewer at-risk events → later results.
- Silent active partition → $W$ stalls → windows stay open.
- Marking it idle → $W$ can advance → its returning events may be late.

**Refuted**

- "Nothing older than $W$ can arrive." Older events can arrive.
- "$W$ is the clock minus a delay." In this design, $W$ comes from event times; the clock only detects idleness.
- "Older than $W$ means late." For windows, check whether the window has already fired.
