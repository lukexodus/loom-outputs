## Tumbling Windows and Daily Buckets

### Advance Organizer

**Where you are.** Chapter 0, unit 9. In the last unit you separated two clocks. Now you will use them to sort events into time buckets such as "9 March".

**What you need:**

- **Python values, collections and loops:** you can hold events as a list of dictionaries and add up their amounts in a loop.
- **Two clocks:** **event time** is when something happened, and **processing time** is when your program handled it.
- **Rearranging an equation:** if $a = b + r$, then $b = a - r$.

**The problem.** A shop's daily revenue report is broken. The days add up to more money than the shop took. All times below are stored in UTC.

| order | amount | event time | processing time |
| --- | --- | --- | --- |
| A | 100 | 03-09 15:00:00 | 03-09 15:00:02 |
| B | 250 | 03-10 00:00:00 | 03-10 00:00:01 |
| C | 40 | 03-09 23:59:50 | 03-10 00:00:20 |
| D | 60 | 03-10 09:30:00 | 03-10 09:30:01 |

(All dates are in 2026.) The report runs this query for 9 March, then the same query shifted one day for 10 March:

```sql
SELECT SUM(amount)
FROM orders
WHERE event_time >= '2026-03-09 00:00:00'
  AND event_time <= '2026-03-10 00:00:00';
```

> [!question] Entry Prediction  
> The four orders total 450. What will "9 March total + 10 March total" come to, and which row causes any difference?

> [!check]- Answer & Why  
> **700.** The 9 March query returns A + C + B = 390. The 10 March query returns B + D = 310.
>
> Order B happened exactly at midnight. It passes `<= 03-10 00:00:00` in the first query and `>= 03-10 00:00:00` in the second, so its 250 is counted twice. Nothing is wrong with the stored rows. The **rule that assigns rows to days** is wrong.

### Concrete-to-Abstract Model

#### Start small: 10-minute buckets

Forget dates for a moment. Count minutes from 0 and cut the timeline into blocks of 10: minutes 0 to 10, 10 to 20, 20 to 30.

These blocks are **tumbling windows**: time windows that all have the same size, sit back to back, never overlap and leave no gaps.

One question remains: who owns the shared edge, minute 10? The convention is the **half-open interval** `[start, end)`. The square bracket means `start` is included. The round bracket means `end` is excluded. In code:

$$
start \le t < end
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" role="img" aria-label="Three adjacent half-open windows; an event at minute 10 belongs to the second window" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Half-open tumbling windows (svg_diagram)</title>  
<line x1="40" y1="100" x2="620" y2="100" stroke="currentColor" stroke-width="1.5" />  
<line x1="240" y1="44" x2="240" y2="100" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="420" y1="44" x2="420" y2="100" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="60" y1="70" x2="234" y2="70" stroke="`#4a7bd0`" stroke-width="4" />  
<circle cx="60" cy="70" r="6" fill="`#4a7bd0`" />  
<circle cx="240" cy="70" r="5" fill="none" stroke="`#4a7bd0`" stroke-width="2" />  
<line x1="240" y1="44" x2="414" y2="44" stroke="`#3a9d6e`" stroke-width="4" />  
<circle cx="240" cy="44" r="6" fill="`#3a9d6e`" />  
<circle cx="420" cy="44" r="5" fill="none" stroke="`#3a9d6e`" stroke-width="2" />  
<line x1="420" y1="70" x2="594" y2="70" stroke="`#4a7bd0`" stroke-width="4" />  
<circle cx="420" cy="70" r="6" fill="`#4a7bd0`" />  
<circle cx="600" cy="70" r="5" fill="none" stroke="`#4a7bd0`" stroke-width="2" />  
<text x="150" y="60" text-anchor="middle" fill="currentColor">[0, 10)</text>  
<text x="330" y="34" text-anchor="middle" fill="currentColor">[10, 20)</text>  
<text x="510" y="60" text-anchor="middle" fill="currentColor">[20, 30)</text>  
<text x="60" y="118" text-anchor="middle" fill="currentColor">0</text>  
<text x="240" y="118" text-anchor="middle" fill="currentColor">10</text>  
<text x="420" y="118" text-anchor="middle" fill="currentColor">20</text>  
<text x="600" y="118" text-anchor="middle" fill="currentColor">30</text>  
<circle cx="186" cy="100" r="5" fill="`#d9822b`" />  
<circle cx="240" cy="100" r="5" fill="`#d9822b`" />  
<circle cx="546" cy="100" r="5" fill="`#d9822b`" />  
<text x="186" y="140" text-anchor="middle" fill="currentColor">t = 7</text>  
<text x="264" y="140" text-anchor="middle" fill="currentColor">t = 10</text>  
<text x="546" y="140" text-anchor="middle" fill="currentColor">t = 27</text>  
<text x="320" y="170" text-anchor="middle" fill="currentColor">filled dot = included, hollow dot = excluded</text>  
</svg>

#### From picture to arithmetic

Where does the window containing $t = 27$ start? Divide 27 by 10: you get 2 whole windows with 7 left over. The leftover is how far you are *into* the current window, so step back by it: $27 - 7 = 20$.

The leftover is called the **remainder**, written `t mod size` in math and `t % size` in Python. In general, with $q$ whole windows and remainder $r$:

$$
t = q \times size + r, \qquad 0 \le r < size
$$

The window starts at $q \times size$. Rearranging gives that value without needing $q$:

$$
window\_start = t - (t \bmod size)
$$

This is **window-assignment arithmetic**: computing an event's window directly from its timestamp.

**Why every event gets exactly one window.** Because $r \ge 0$, the start is not after $t$. Because $r < size$, the end (`start + size`) is after $t$. So $t$ is inside that window. Windows do not overlap, so it is inside no other.

#### Turning dates into numbers

The formula needs $t$ as a number. **Epoch seconds** are the number of seconds since 1970-01-01 00:00:00 UTC. This count treats every UTC day as exactly 86,400 seconds (it ignores leap seconds). So for UTC days, `size = 86400`, and every window starts at a UTC midnight.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: which day gets order C?

| step | by event time | by processing time | why |
| --- | --- | --- | --- |
| 1. Pick the clock | 03-09 23:59:50 | 03-10 00:00:20 | It decides what "daily" means |
| 2. Convert to $t$ | 1,773,100,790 | 1,773,100,820 | Arithmetic needs a number |
| 3. $r = t \bmod 86400$ | 86,390 | 20 | Seconds elapsed in that day |
| 4. $t - r$ | 1,773,014,400 | 1,773,100,800 | Step back to the day's start |
| 5. Read the window | [03-09, 03-10) | [03-10, 03-11) | Check `start <= t < start + 86400` |

The formula is the same in both columns. Only the input differs.

```mermaid
flowchart TD
    E["Order C<br/>event time 03-09 23:59:50<br/>processing time 03-10 00:00:20"] --> Q{"Which clock does<br/>the report use?"}
    Q -->|event time| A["start = t - (t mod 86400)"]
    Q -->|processing time| B["start = t - (t mod 86400)"]
    A --> W9["Bucket 9 March"]
    B --> W10["Bucket 10 March"]
```

Here is the whole report in Python. `import` loads the standard date tools, and `+00:00` marks each time as UTC.

```python
from datetime import datetime, timezone

DAY = 86400

def window_start(t, size):
    return t - (t % size)

def to_epoch(text):
    return int(datetime.fromisoformat(text).timestamp())

def to_date(seconds):
    return datetime.fromtimestamp(seconds, tz=timezone.utc).date().isoformat()

# (id, amount, event time, processing time)
raw = [
    ("A", 100, "2026-03-09T15:00:00+00:00", "2026-03-09T15:00:02+00:00"),
    ("B", 250, "2026-03-10T00:00:00+00:00", "2026-03-10T00:00:01+00:00"),
    ("C",  40, "2026-03-09T23:59:50+00:00", "2026-03-10T00:00:20+00:00"),
    ("D",  60, "2026-03-10T09:30:00+00:00", "2026-03-10T09:30:01+00:00"),
]
orders = [{"id": i, "amount": a, "event_time": e, "processing_time": p}
          for i, a, e, p in raw]

def daily_totals(rows, clock):
    totals = {}
    for row in rows:
        day = to_date(window_start(to_epoch(row[clock]), DAY))
        totals[day] = totals.get(day, 0) + row["amount"]
    return totals

print(daily_totals(orders, "event_time"))
# {'2026-03-09': 140, '2026-03-10': 310}
print(daily_totals(orders, "processing_time"))
# {'2026-03-09': 100, '2026-03-10': 350}
```

The same half-open rule in SQL changes one symbol in the broken query, `<=` to `<`:

```sql
WHERE event_time >= '2026-03-09 00:00:00'
  AND event_time <  '2026-03-10 00:00:00'
```

#### When the business day is not the UTC day

Suppose the shop's local clock is UTC+8, so its day starts at 16:00 UTC the previous date. Shift onto the local clock, find the remainder there, then step back from the original $t$:

$$
window\_start = t - ((t + offset) \bmod size)
$$

Here `offset = 8 × 3600 = 28800`. The result is still a UTC instant: the moment of local midnight.

> [!question] Faded step: finish the assignment  
> Order E has event time **03-09 18:30:00 UTC**. Which **local** (UTC+8) day gets it?
>
> 1. $t = 1{,}773{,}081{,}000$
> 2. $t + offset = 1{,}773{,}109{,}800$
> 3. $r = (t + offset) \bmod 86400 = \ ?$ (Hint: 10 March 00:00 as a number is 1,773,100,800.)
> 4. $window\_start = \ ?$
> 5. Local date $= \ ?$

> [!check]- Answer & Why  
> 3. $r = 1{,}773{,}109{,}800 - 1{,}773{,}100{,}800 = 9{,}000$, which is 2 h 30 min after local midnight.  
> 4. $window\_start = 1{,}773{,}081{,}000 - 9{,}000 = 1{,}773{,}072{,}000$, which is 03-09 16:00 UTC.  
> 5. **10 March** local time.
>
> **Why:** 18:30 UTC is 02:30 the next morning at UTC+8. A report grouped by UTC date would put this order on 9 March. Every daily number needs a stated time zone.

#### Misconception 1: "An event at midnight belongs to both days"

It belongs only to the **new** day. At midnight the remainder is 0, so `window_start = t`: the event is the first instant of its window.

A tempting repair is `<= '23:59:59'`. That removes the double count but opens a gap: an order at 23:59:59.500 now belongs to **neither** day. Using `>= start AND < next_start` has no overlap and no gap, however precise the timestamps are.

#### Misconception 2: "Daily totals are the same whichever clock is used"

| check | by event time | by processing time |
| --- | --- | --- |
| Rows counted | 4 | 4 |
| Grand total | 450 | 450 |
| 9 March | **140** | **100** |
| 10 March | **310** | **350** |

The row count and grand total agree, so checking either one would not reveal that order C moved to another day. The clocks give identical days only when no event's two times fall on opposite sides of a boundary.

Order C also arrived **out of order**: it happened before B but was processed after it. Under event time this does not affect its bucket, because the formula reads only that event's own timestamp.

This matters when you rerun old data. Recorded event times stay fixed, so the buckets repeat. If the rerun stamps rows with new processing times, processing-time buckets move to the day of the rerun.

A late event can still change a total you have already reported. Deciding how long to wait and how to correct a report is a later problem. Window assignment only decides **where** the event belongs.

### Exit Check (Production & Transfer)

An app counts clicks in **5-minute** windows (`size = 300`). Times are in seconds.

| click | event time | processing time |
| --- | --- | --- |
| w | 150 | 910 |
| x | 299 | 302 |
| y | 300 | 301 |
| z | 599.5 | 600 |

> [!question] 1. Assign and explain  
> (a) Count clicks per window under each clock.  
> (b) A colleague filters with `t >= start AND t <= start + 299`. Which click disappears, and why?  
> (c) Why does `t - (t % 300)` never put a click in two windows?

> [!check]- Answer & Why  
> **(a)**
>
| window | by event time | by processing time |
| --- | --- | --- |
| [0, 300) | 2 (w, x) | 0 |
| [300, 600) | 2 (y, z) | 2 (x, y) |
| [600, 900) | 0 | 1 (z) |
| [900, 1200) | 0 | 1 (w) |
>
> Both columns total 4, yet the distribution differs.
>
> **(b)** Click **z**. 599.5 is greater than 599 and less than 600, so it falls in the gap between two windows. Use `t < start + 300`.
>
> **(c)** The formula returns a single value: the one multiple of 300 satisfying `start <= t < start + 300`. Half-open neighbors share an edge value, but only the later window includes it.

> [!question] 2. Transfer: weekly buckets  
> You use `size = 604800` (7 days) with `t - (t % size)`. Every "week" starts on a **Thursday**. Why? How would you make UTC weeks start on Monday?

> [!check]- Answer & Why  
> Windows are counted from the zero point, and 1970-01-01 was a Thursday.
>
> Monday is 3 days before Thursday, so shift by 3 days (259,200 seconds):
>
> `week_start = t - ((t + 259200) % 604800)`
>
> Check with $t = 0$ (a Thursday): the result is −259,200, which is three days earlier, a Monday. This is the same shifting idea as the time-zone offset: change **where the boundaries fall** without changing the window size.

### Retention Anchors

**Core primitives**

- **Tumbling window:** fixed size, no overlap, no gaps.
- **Half-open interval:** `start <= t < end`.
- **Assignment:** `window_start = t - (t % size)`.
- **Shifted boundaries:** `t - ((t + offset) % size)`.

**Causal edges**

- Inclusive on both ends → boundary events counted twice.
- "End minus one second" → fractional-second events lost.
- Changing the clock → events can change buckets while the grand total stays the same.
- Bucketing on recorded event time → the same buckets on every rerun.

**Boundary conditions**

- Do not round timestamps before bucketing. Rounding can push 23:59:59.6 into the next day.
- A time written without an offset is read by Python's `.timestamp()` as your computer's local time.
- A fixed offset does not handle daylight saving changes, where a local day can last 23 or 25 hours. Months vary in length too. Both need calendar-aware tools.
- For negative $t$ (before 1970), `%` in Python works with this formula, but `%` in many SQL databases can return a negative remainder and give the wrong window.
- Bucketing does not remove duplicates. A row stored twice is counted twice in its window.
