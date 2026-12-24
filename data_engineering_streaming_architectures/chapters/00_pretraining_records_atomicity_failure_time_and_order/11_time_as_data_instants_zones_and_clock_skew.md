## Time as Data: Instants, Zones, and Clock Skew

### Advance Organizer

**Where you are:** Chapter 0 (pre-training), unit 11 of 59. Data pipelines constantly ask *when* something happened.

**Refresher:** A record is a dictionary of named fields, and an accumulator loop walks through records while building up a result, such as a count.

**The problem this unit solves:** Two questions look easy and are not.

1. "How many orders did we get on March 5?"
2. "Which of these two orders came first?"

The first depends on *whose* March 5 you mean. The second depends on *whose clock* wrote the time down.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| UTC instant | One exact moment, written against a shared world reference |
| Local time zone | A place's rules for what its clocks show at each moment |
| Clock skew | The disagreement between two clocks read at the same moment |

---

### Entry Prediction

> [!question] Entry Prediction  
> Commit to an answer for both before opening the block.
>
> **A.** An order is placed on March 5, 2026 at 15:30 UTC (the world reference time). Tokyo clocks are 9 hours ahead of UTC. New York clocks are 5 hours behind it on that date. Under which calendar date does each city count the order?
>
> **B.** Server A stamps order 1 with `10:00:00.120`. Server B stamps order 2 with `10:00:00.020`. Both stamps are in UTC. Which order happened first?

> [!check]- Answer & Why  
> **A.** Tokyo counts it on **March 6** (00:30). New York counts it on **March 5** (10:30). It is one moment, but the two cities' clocks show different digits, and in Tokyo those digits have passed midnight.
>
> **B.** **You cannot tell from this information.** Order 2 has the smaller stamp, but each stamp came from a different clock. If the clocks disagree by more than the 0.100 s between the stamps, the recorded order can be backwards.

---

### Concrete-to-Abstract Model

#### Case 1: one order, three calendars

Take the order placed at 15:30 UTC on March 5, 2026.

| Zone name | Difference from UTC that day | Clock in that zone shows | Counted on |
| --- | --- | --- | --- |
| `Asia/Tokyo` | +9 hours | 2026-03-06 00:30 | March 6 |
| `Europe/London` | +0 hours | 2026-03-05 15:30 | March 5 |
| `America/New_York` | −5 hours | 2026-03-05 10:30 | March 5 |

```mermaid
flowchart TD
    I["ONE instant<br/>2026-03-05T15:30:00Z"]
    I -->|"Tokyo rules: +09:00"| T["2026-03-06 00:30<br/>Tokyo day: March 6"]
    I -->|"London rules: +00:00"| L["2026-03-05 15:30<br/>London day: March 5"]
    I -->|"New York rules: -05:00"| N["2026-03-05 10:30<br/>New York day: March 5"]
```

Now the names for what you just saw:

- A **UTC instant** is one exact point in time, written using Coordinated Universal Time (UTC). In `2026-03-05T15:30:00Z`, the `T` separates date from time and the `Z` means "this is UTC".
- A **local time zone** is a named set of rules, such as `Asia/Tokyo`, that says how far local clocks are from UTC at any given instant.
- That difference is the **UTC offset**, written like `+09:00` or `-05:00`.

**The invariant** (what stays true every time): changing zones changes the *label* on a moment, never the moment itself.

$$
\text{local reading} = \text{UTC} + \text{UTC offset}
$$

Rearranged to go the other way:

$$
\text{UTC} = \text{local reading} - \text{UTC offset}
$$

For New York's 10:30 with offset −5 hours: 10:30 − (−5 h) = 15:30 UTC.

**Which day does an order belong to?** Convert the instant to the reporting zone first, then take the date.

#### Case 2: a day is a window, and its length can change

A local day runs from one local midnight up to, but not including, the next. Many places use **daylight saving time**, which moves clocks forward for part of the year and back again later. New York does this.

| New York local date | Starts (UTC) | Ends before (UTC) | Real length |
| --- | --- | --- | --- |
| March 5, 2026 (ordinary) | Mar 5, 05:00 | Mar 6, 05:00 | 24 hours |
| March 8, 2026 (clocks go forward) | Mar 8, 05:00 | Mar 9, **04:00** | **23 hours** |
| November 1, 2026 (clocks go back) | Nov 1, 04:00 | Nov 2, **05:00** | **25 hours** |

The clock changes also create two odd cases:

- On March 8, clocks jump from 02:00 straight to 03:00, so **02:30 never happens**.
- On November 1, clocks fall from 02:00 back to 01:00, so **01:30 happens twice**: once at 05:30 UTC and again at 06:30 UTC.

A local reading during the repeated hour therefore does not identify one instant unless you also record the UTC offset.

**Rule:** find both local midnights using the zone's rules and convert each to UTC. Do not compute the end as "start plus 24 hours".

#### Case 3: two servers, two clocks

Every computer keeps time with its own imperfect clock. Return to prediction B and suppose we could see the true times, which the servers cannot.

- Server A's clock runs **0.120 s fast**.
- Server B's clock runs **0.030 s slow**.

| Order | Server | True time | Stamp written |
| --- | --- | --- | --- |
| 1 | A | 10:00:00.000 | 10:00:00.120 |
| 2 | B | 10:00:00.050 | 10:00:00.020 |

```mermaid
flowchart TD
    subgraph truth["What really happened"]
        direction LR
        T1["Order 1"] -->|"then, 50 ms later"| T2["Order 2"]
    end
    subgraph stamps["What the stamps claim"]
        direction LR
        S2["Order 2"] -->|"then, 100 ms later"| S1["Order 1"]
    end
    truth -->|"two clocks disagree by 150 ms"| stamps
```

**Clock skew** is the difference between two clocks' readings at the same true moment. Here it is 0.120 − (−0.030) = 0.150 s, or 150 ms (milliseconds, thousandths of a second). That is larger than the 50 ms true gap, so the order flipped.

#### When can you trust the order?

Call the two true times $t_1, t_2$, the two stamps $r_1, r_2$, and each clock's error $e_1, e_2$:

$$
r_2 - r_1 = \underbrace{(t_2 - t_1)}_{\text{true gap}} + \underbrace{(e_2 - e_1)}_{\text{skew between the clocks}}
$$

Let $S$ be the **largest skew the two clocks can have**. If the stamps are more than $S$ apart, skew cannot have produced the whole gap, so the recorded order is real. Otherwise the order is **unknown** from the stamps.

If each clock is guaranteed to be within $E$ of the true time, one can be $E$ fast while the other is $E$ slow, so $S = 2E$.

Machines usually correct their clocks over the network using the Network Time Protocol (NTP). This shrinks the error but does not make it zero. A correction can also move a clock backwards, so even two stamps from one machine can appear out of order.

Writing both stamps in UTC fixes the *zone* problem. It does nothing for a *wrong clock*.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: count orders per Tokyo day

Three orders are stored as UTC instants:

| order_id | placed_at |
| --- | --- |
| 101 | 2026-03-05T14:59:00Z |
| 102 | 2026-03-05T15:00:00Z |
| 103 | 2026-03-05T23:40:00Z |

| Step | Action | Why this step is needed |
| --- | --- | --- |
| 1 | Confirm the stored values are UTC (`Z`) | Digits with no zone or offset could mean many different instants |
| 2 | Choose the reporting zone: `Asia/Tokyo` | This is a business decision that the timestamp cannot make for you |
| 3 | Add +9 h: Mar 5 23:59, Mar 6 00:00, Mar 6 08:40 | The date may roll over, so convert *before* taking the date |
| 4 | Take each local date: Mar 5, Mar 6, Mar 6 | Midnight exactly (order 102) starts the new day |
| 5 | Count per date: March 5 → 1, March 6 → 2 | Grouping now matches what a Tokyo shop means by "a day" |

Grouping by UTC date instead would report all three on March 5.

The same steps in Python, for you to read and run:

```python
from datetime import datetime
from zoneinfo import ZoneInfo

orders = [
    {"order_id": 101, "placed_at": "2026-03-05T14:59:00+00:00"},
    {"order_id": 102, "placed_at": "2026-03-05T15:00:00+00:00"},
    {"order_id": 103, "placed_at": "2026-03-05T23:40:00+00:00"},
]

zone = ZoneInfo("Asia/Tokyo")
counts = {}
for order in orders:
    instant = datetime.fromisoformat(order["placed_at"])   # +00:00 means UTC
    day = instant.astimezone(zone).date().isoformat()      # convert, THEN take date
    counts[day] = counts.get(day, 0) + 1                   # accumulate

print(counts)   # {'2026-03-05': 1, '2026-03-06': 2}
```

On Windows, you may need to run `pip install tzdata` first to get the zone rules.

#### The same report in Postgres

In Postgres, the column type `timestamptz` stores an instant. It does **not** remember which zone the value came from, so store the zone name in a separate column if you need it later.

```sql
SELECT (placed_at AT TIME ZONE 'Asia/Tokyo')::date AS tokyo_day,
       COUNT(*) AS order_count
FROM orders            -- placed_at is timestamptz
GROUP BY tokyo_day;
```

`AT TIME ZONE` produces the Tokyo clock reading, and `::date` keeps only its date.

#### Faded step 1: New York, near midnight

> [!question] Complete the second row  
> New York is at −05:00 before `2026-03-08T07:00Z`, and at −04:00 from that instant onward.
>
| order_id | placed_at (UTC) | UTC offset | New York reading | New York day |
| --- | --- | --- | --- | --- |
| 201 | 2026-03-08T04:30Z | −05:00 | Mar 7, 23:30 | March 7 |
| 202 | 2026-03-09T04:30Z | ? | ? | ? |

> [!check]- Answer & Why  
> Order 202: offset **−04:00**, reading **Mar 9, 00:30**, day **March 9**.
>
> The instant falls after the clock change, so the new offset applies. Both orders have the UTC time 04:30, yet one lands before local midnight and the other after it. Reusing −05:00 would give March 8 at 23:30, which puts the order in the wrong day.

#### Faded step 2: can you order these?

> [!question] Decide for each pair  
> Server A and server B can differ by at most 150 ms.
>
| Pair | Server A stamp | Server B stamp |
| --- | --- | --- |
| X | 10:00:05.000 | 10:00:05.400 |
| Y | 10:00:07.300 | 10:00:07.210 |

> [!check]- Answer & Why  
> **X: A's order came first.** The stamps are 400 ms apart, more than the 150 ms that skew could explain.
>
> **Y: unknown.** The stamps are 90 ms apart, within the possible skew. B's smaller stamp does not prove that B was first. Unknown also does not mean the two happened at the same moment.

#### Misconception repair

**Misconception 1: "Timestamps from two servers give the true order of events."**

- *Why it is tempting:* the numbers have millisecond detail and sort neatly.
- *Counterexample:* in Case 3, the stamps reversed the real order.
- *Replacement:* detail is not accuracy. Trust the order only when the stamps differ by more than the maximum skew.

If two programs update the **same record** and the order matters, keep a version number on that record and update it with compare-and-swap. The database then settles which update applied first. This orders the *writes*, which may differ from the order of the real-world actions that caused them.

**Misconception 2: "Every local calendar day has 24 hours."**

- *Why it is tempting:* most days do, and in zones such as `Asia/Tokyo` every day currently does.
- *Counterexample:* New York has a 23-hour day and a 25-hour day in 2026.
- *Replacement:* a day's length comes from the zone's rules.

Python has a trap here. Run this:

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

ny = ZoneInfo("America/New_York")
start = datetime(2026, 3, 8, tzinfo=ny)   # local midnight
end = datetime(2026, 3, 9, tzinfo=ny)     # next local midnight

print(end - start)   # 1 day, 0:00:00
print(end.astimezone(timezone.utc) - start.astimezone(timezone.utc))   # 23:00:00
```

When both values use the same zone, Python subtracts the clock-face digits and ignores the offset change. Convert to UTC before measuring elapsed time.

---

### Exit Check (Production & Transfer)

Answer all three without looking back. Write your reasoning, not just the result.

> [!question] 1. Explain the cause  
> A teammate says, "We store every timestamp in UTC, so our time problems are solved." Give two problems that remain, and explain why each happens.

> [!check]- Answer & Why  
> **Day assignment:** a UTC instant does not say which zone a report should use. Grouping by UTC date can put near-midnight orders on a different day from the one the business means. Convert to the reporting zone before taking the date.
>
> **Ordering:** UTC is a way of writing time, and it does not correct an inaccurate clock. Two servers can both write UTC and still be skewed, so close stamps may be in the wrong order.

> [!question] 2. Transfer: a driver's daily bonus  
> A ride company pays a bonus based on rides in the **London** calendar day October 25, 2026. London is at +01:00 until `2026-10-25T01:00Z`, then +00:00.
>
> Rides: R1 at `2026-10-24T23:30Z` and R2 at `2026-10-25T23:30Z`.
>
> a) Give the UTC start, UTC end and length of that London day.  
> b) Does each ride count?  
> c) A program uses "start + 24 elapsed hours" as the end. What goes wrong?

> [!check]- Answer & Why  
> **a)** Start: local midnight at +01:00 is **Oct 24, 23:00 UTC**. End: the next local midnight at +00:00 is **Oct 26, 00:00 UTC**. Length: **25 hours**, because clocks go back during the day.
>
> **b)** **Both count.** R1 reads Oct 25, 00:30 in London. R2 reads Oct 25, 23:30. The UTC date on R1 says October 24, which would mislead a UTC-date report.
>
> **c)** The program ends the day at Oct 25, 23:00 UTC and **misses R2**, so the driver's count is one ride short. The fixed 24-hour length ignores the extra hour.

> [!question] 3. Transfer: warehouse scanner  
> A scanner and a server each have a clock guaranteed to be within 40 ms of true time. The scanner stamps a stock removal `12:00:00.500`. The server stamps a restock `12:00:00.560`.
>
> Can you say which happened first? What is the smallest stamp difference beyond which you could?

> [!check]- Answer & Why  
> **No.** Each clock can be off by 40 ms in opposite directions, so the maximum skew is **80 ms**. The stamps differ by only 60 ms.
>
> The difference must be **more than 80 ms**. A common slip is to compare against 40 ms, which accounts for the error of only one of the two clocks.

---

### Retention Anchors

**Core primitives**

| Primitive | Remember it as |
| --- | --- |
| UTC instant | The moment itself, on a shared reference |
| Local time zone | Rules that turn an instant into local clock digits |
| UTC offset | The difference in force at that instant; a zone's offset can change |
| Clock skew | Disagreement between two clocks |

**Cause → effect**

- Different zone → different clock digits → possibly a different date.
- Daylight saving change → a local day can be shorter or longer than 24 hours.
- Skew at least as large as the true gap → stamps can tie or reverse the order.

**Boundary conditions: where these rules apply and where they break**

- Conversion needs the instant, or a local reading with enough information to identify it. A bare `01:30` during a repeated hour is ambiguous.
- Zone rules are set by governments and can change, so keep your zone data updated.
- Storing UTC suits things that **already happened**. For a future appointment such as "9:00 in New York next year", store the local date, time and zone name, because a rule change would alter the matching UTC instant.
- The skew test works only if you have a trustworthy maximum. With no bound on clock error, stamps from two machines give no guaranteed order.
- UTC has occasionally included an extra "leap second", which many computer time libraries do not represent. Very fine-grained duration work needs separate care.

**One-line summary:** convert to the right zone before naming the day, and check the skew before trusting the order.
