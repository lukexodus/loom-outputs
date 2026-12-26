## Incident: Yesterday's Sales Counted Today

A shop has two tills (the devices that ring up sales). On Saturday evening, **Till B loses its internet connection**. It keeps selling and stores each sale on the device. On Sunday at 08:05 the connection returns, and Till B uploads its stored sales into the shop's transactional (OLTP) database.

Your pipeline captures every committed change with log-based change data capture (CDC). Nothing is lost. On Sunday morning, the manager writes:

> "The tills' own end-of-day slips say Saturday was **130** (Till A 70, Till B 60). Your dashboard says something else. Which is wrong?"

Here are the sales, listed **in the order the pipeline received them**. All times are shop local time, and amounts are in dollars.

| sale_id | till | amount | `sold_at` (till recorded the sale) | `commit_ts` (database committed it) | `ingested_at` (pipeline stored it) |
| --- | --- | --- | --- | --- | --- |
| S1 | A | 40 | Sat 14 Mar 10:15 | Sat 10:15 | Sat 10:16 |
| S4 | A | 30 | Sat 14 Mar 23:58 | Sat 23:58 | **Sun 00:03** |
| S2 | B | 25 | Sat 14 Mar 21:40 | **Sun 08:05** | Sun 08:06 |
| S3 | B | 35 | Sat 14 Mar 22:10 | **Sun 08:05** | Sun 08:06 |
| S5 | A | 20 | Sun 15 Mar 09:00 | Sun 09:00 | Sun 09:01 |

### Advance Organizer

**Where you are:** Chapter 5 is about keeping totals true when records do not arrive neatly. You already have a pipeline that captures changes and applies them safely. This unit asks a different question: **which day does each record belong to?**

**Quick refreshers:**

- **Daily tumbling window (ch00.it09):** equal, non-overlapping day buckets, each `[00:00, next day 00:00)`, so midnight belongs to the new day.
- **Change event (ch03.it04):** a message describing one row change, with the row values plus source details such as log position and commit time.
- **Durable partitioned log (ch04.it02):** an append-only store split into partitions, where each record gets an offset and order is kept only within a partition.

**Problem solved:** A pipeline can deliver every record correctly and still report the wrong number for a day.

> [!question] Entry Prediction  
> The dashboard groups sales by the calendar date of `commit_ts`. Commit to an answer for each:
>
> 1. What does it report for Saturday?
> 2. A teammate says, "Group by `ingested_at` instead." Does Saturday move closer to 130 or further away?
> 3. Will a check comparing the two-day grand total in the source and the warehouse raise an alarm?

> [!check]- Answer & Why
>
> 1. **70** (S1 + S4). S2 and S3 were committed on Sunday, so they are counted as Sunday sales.
> 2. **Further: 40** (only S1). S4 reached the pipeline three minutes after midnight, so it moves to Sunday too.
> 3. **No.** Every method counts the same five sales, totalling 150. They only disagree about which day each sale goes in. A check on the grand total cannot see money that moved between days.

### Concrete-to-Abstract Model

#### The mailroom

Picture a mailroom. This morning's tray holds some letters postmarked today and some postmarked yesterday. One clerk files every letter **by the tray it arrived in**. Another files each letter **by its postmark**.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![A mailroom where a tray holds envelopes with two kinds of postmark. One clerk files the whole tray under a single day, while another separates the envelopes by postmark into two day slots.](Attachments/ch05_it01_v1.jpg)
*One tray, two filing rules: only the postmark rule puts yesterday's letter under yesterday.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

How the picture maps to the pipeline:

| In the mailroom | In the pipeline |
| --- | --- |
| **Old postmark** | `sold_at`: when the sale happened |
| **Front-desk log stamp** | `commit_ts`: when the database recorded it |
| **Today's arrival tray** | `ingested_at`: when the pipeline received it |
| **Files by tray** | Grouping by `ingested_at` |
| **Files by postmark** | Grouping by `sold_at` |

**Where the analogy breaks:**

- A post office applies a postmark when it accepts a letter, which may be after the letter was written. `sold_at` must be captured at the moment of sale, by the till.
- A till's clock can be wrong.
- One paper letter exists once. A message can be delivered twice, or replayed, and pick up a new arrival time.

#### Three clocks, named

- **Business time:** when the thing your question is about actually happened in the real world. For "How much did we sell?", it is the sale moment. This is the **event time** you met in ch00.it08, chosen to match the business question.
- **Commit time:** when the database made the change permanent and visible.
- **Ingestion time:** when your pipeline received and stored the record. It is one kind of processing time.

Follow sale S2:

```mermaid
flowchart LR
  A["Till B rings up S2<br/>sold_at = Sat 21:40<br/>BUSINESS TIME"] -->|"till offline overnight"| B["Database commits S2<br/>commit_ts = Sun 08:05<br/>COMMIT TIME"]
  B -->|"write-ahead log, CDC, durable log"| C["Pipeline stores S2<br/>ingested_at = Sun 08:06<br/>INGESTION TIME"]
```

The long delay happened **before the database**. CDC reads the database's log, so even perfect CDC can only tell you what happened from the commit onward.

| Clock | Who sets it | Same if the log is replayed? | A question it can answer |
| --- | --- | --- | --- |
| Business time | The till | Yes, it travels inside the record | How much did customers buy on Saturday? |
| Commit time | The database | Yes, if the original change event is replayed | What had the database accepted by midnight? |
| Ingestion time | The pipeline | No, if it is stamped again on each run | How much did the pipeline receive overnight? |

One caution: an initial snapshot or re-snapshot copies current rows. Do not expect those snapshot events to carry each row's original commit time. A `sold_at` column is part of the row, so it is copied with it.

#### Late and out-of-order

These are two different problems.

- An **out-of-order** event arrives after another event that has a **later** business time.
- A **late** event arrives after a result covering its business time has **already been calculated**.

Suppose a report for Saturday runs at exactly Sunday 00:00.

|  | Arrives in order | Arrives out of order |
| --- | --- | --- |
| **Not late** | S1 | A 14:00 sale arriving just after a 14:05 sale, on the same afternoon (made-up case) |
| **Late** | S4: misses the report, but nothing sold after it arrived before it | S2, S3: miss the report and arrive after S4, which was sold later |

#### The invariant

A **pipeline invariant** is a statement that must always hold. Here it is:

> A sale's business day depends only on its business timestamp, read in the shop's time zone. It never depends on when, or how many times, the record travelled.

In symbols, where $U$ is the set of **unique sales received so far**:

$$
T(d) = \sum_{e \in U,\ \text{day}(\text{sold\_at}_e) = d} \text{amount}_e
$$

In words: the total for day $d$ is the sum of the amounts of all known sales that were sold on day $d$, counting each sale once.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Saturday's true total

The publisher retried after a lost acknowledgement, so S2 was appended to the log a second time and reached the pipeline again at Sun 09:02. This is at-least-once delivery.

| Step | Action | Why |
| --- | --- | --- |
| 1. State the question | "How much did customers **buy** on Saturday 14 March?" | The wording decides the clock. |
| 2. Name the moment | The purchase | Uploading and storing are not buying. |
| 3. Find the field | `sold_at`, sent by the till | Check that the till really sets it. |
| 4. Remove duplicates | Keep one row per `sale_id` | No choice of clock fixes double counting. |
| 5. Apply the window | `[14 Mar 00:00, 15 Mar 00:00)` | Every sale lands in exactly one day. |
| 6. Add | 40 + 30 + 25 + 35 = **130** | These are S1, S4, S2, S3. |
| 7. Compare with an independent source | Till slips: 70 + 60 = 130 | This tests the meaning, not only the record count. |

Without step 4, Saturday would be 155.

This script computes the total under all three clocks. Save it as `clocks.py` and run `python clocks.py`.

```python
events = [  # in arrival order: id, amount, sold_at, commit_ts, ingested_at
    ("S1", 40, "2026-03-14 10:15", "2026-03-14 10:15", "2026-03-14 10:16"),
    ("S4", 30, "2026-03-14 23:58", "2026-03-14 23:58", "2026-03-15 00:03"),
    ("S2", 25, "2026-03-14 21:40", "2026-03-15 08:05", "2026-03-15 08:06"),
    ("S3", 35, "2026-03-14 22:10", "2026-03-15 08:05", "2026-03-15 08:06"),
    ("S5", 20, "2026-03-15 09:00", "2026-03-15 09:00", "2026-03-15 09:01"),
    ("S2", 25, "2026-03-14 21:40", "2026-03-15 08:05", "2026-03-15 09:02"),  # duplicate
]

# Keep the first copy of each sale. Sales here are never edited after insert.
sales = {}
for sale_id, amount, sold_at, commit_ts, ingested_at in events:
    if sale_id not in sales:
        sales[sale_id] = {"amount": amount, "sold_at": sold_at,
                          "commit_ts": commit_ts, "ingested_at": ingested_at}

for clock in ["sold_at", "commit_ts", "ingested_at"]:
    totals = {}
    for sale in sales.values():
        day = sale[clock][:10]  # first 10 characters are the date
        totals[day] = totals.get(day, 0) + sale["amount"]  # start at 0 for a new day
    print(clock, totals)
```

Output:

```text
sold_at {'2026-03-14': 130, '2026-03-15': 20}
commit_ts {'2026-03-14': 70, '2026-03-15': 80}
ingested_at {'2026-03-14': 40, '2026-03-15': 110}
```

If sales could be edited, you would use your position-guarded apply to keep the newest version, not the first copy.

The dashboard fix, assuming `sales_current` holds one row per sale and `sold_at_local` is already in shop time:

```sql
SELECT CAST(sold_at_local AS DATE) AS business_day,  -- keep only the date
       SUM(amount) AS total
FROM sales_current
GROUP BY CAST(sold_at_local AS DATE);
```

Real systems usually store UTC instants. Convert to the business time zone **before** taking the date, or sales near midnight can land on the wrong day. In PostgreSQL, for a `timestamptz` column, that looks like `(sold_at AT TIME ZONE 'Europe/Madrid')::date`, using your shop's zone.

#### The right clock still gives a changing answer

Here is Saturday's total, grouped correctly by `sold_at`, at three moments:

| When you look | Sales received | Saturday total |
| --- | --- | --- |
| Sun 00:00 | S1 | 40 |
| Sun 00:05 | S1, S4 | 70 |
| Sun 08:10 | S1, S4, S2, S3 | 130 |

Business time puts each sale in the **right day**. It does not tell you **whether all of that day's sales have arrived**. That second problem comes next in this chapter.

#### Faded practice: Friday at the same shop

On Friday 20 March, the log has two partitions, one per till. The consumer for Till B's partition stopped on Friday at 19:00 and restarted on Saturday at 07:00. Separately, Till A's upload of R2 failed at first and was retried after R3.

| Arrival | sale_id | partition, offset | amount | `sold_at` | `commit_ts` | `ingested_at` |
| --- | --- | --- | --- | --- | --- | --- |
| 1st | R1 | A, 0 | 15 | Fri 18:00 | Fri 18:00 | Fri 18:01 |
| 2nd | R3 | A, 1 | 10 | Sat 00:05 | Sat 00:05 | Sat 00:06 |
| 3rd | R2 | A, 2 | 45 | Fri 23:50 | Sat 00:10 | Sat 00:11 |
| 4th | R4 | B, 0 | 20 | Fri 19:30 | Fri 19:30 | Sat 07:00 |

Steps 1 and 2 are done: the question is "How much did customers buy on Friday?", and the moment is the purchase.

> [!question] Complete the remaining steps  
> 3. Which field do you use?  
> 4. Write the half-open window.  
> 5. Calculate Friday's total.  
> 6. What would grouping by `commit_ts` and by `ingested_at` report for Friday?  
> 7. A Friday report ran at exactly Saturday 00:00. Which records are late? Which are out of order?

> [!check]- Answer & Why  
> 3. `sold_at`, because the question asks when customers bought.  
> 4. `[20 Mar 00:00, 21 Mar 00:00)`.  
> 5. R1 + R2 + R4 = 15 + 45 + 20 = **80**. R3 was sold on Saturday.  
> 6. Commit time: R1 + R4 = **35**. R2 was committed after midnight. Ingestion time: R1 only = **15**.  
> 7. **Late:** R2 and R4. They are Friday sales that the 00:00 report did not have. R3 is not late for Friday because it is a Saturday sale.  
>  **Out of order:** R2 arrives after R3, which was sold later. R4 arrives after R3 and R2, which were both sold later than 19:30.

#### Misconception repair

**Misconception 1: "Commit time is when the business event happened."**

S2 was sold Saturday at 21:40 and committed Sunday at 08:05. Commit time records when the **database** accepted the sale.

Two related traps:

- A column defined as `DEFAULT now()` is not the sale time either. In PostgreSQL, `now()` gives the start of the database transaction. For S2, that is during Sunday's upload. The till must send `sold_at`.
- `updated_at` changes when a row is edited. If someone corrected S1's description on Monday, grouping by `updated_at` would move that sale to Monday. Polling on `updated_at` also still misses hard deletes.

**Misconception 2: "A partition keeps order, so events arrive in event-time order."**

Suppose all of the first incident's records used the shop ID as their partition key, so they share **one** partition:

| Offset | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| sale_id | S1 | S4 | S2 | S3 | S5 | S2 again |
| `sold_at` | Sat 10:15 | **Sat 23:58** | **Sat 21:40** | Sat 22:10 | Sun 09:00 | Sat 21:40 |

Offsets only increase, but `sold_at` jumps backwards at offsets 2 and 5. A partition preserves **append order**: the order in which records were written to it. It does not sort them by any field inside them. Splitting by till would not guarantee business-time order either, as the retried R2 showed.

**Misconception 3: "If the row counts match, the data is right."**

All three clocks give five unique sales and a grand total of 150. A data-quality check must test the **meaning**: compare totals **per business day** with an independent source, such as the till slips. Also flag a missing `sold_at`, or a `sold_at` noticeably later than `commit_ts`, which suggests a wrong till clock. These checks catch some errors, not all of them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A CDC pipeline loses nothing, creates no duplicates and preserves commit order. Explain how its Saturday sales total can still be wrong.

> [!check]- Answer & Why  
> Those guarantees describe how faithfully changes travel **from the database onward**. A sale can happen long before it is committed, for example while a till is offline. If the total groups by commit or ingestion time, it answers when the data moved, not when customers bought. Group by a business timestamp captured when the sale happens.

> [!question] 2. Transfer: scooter rides and a backfill  
> A scooter company's app records `ride_ended_at`.
>
| ride_id | fare | `ride_ended_at` | original `commit_ts` |
| --- | --- | --- | --- |
| K1 | 6 | 31 Mar 23:40 | 1 Apr 00:15 |
| K2 | 9 | 31 Mar 12:00 | 31 Mar 12:00 |
| K3 | 4 | 1 Apr 00:05 | 1 Apr 00:05 |
>
> On 10 April you do a **backfill** (re-process past data) by replaying these change events. K2 is delivered twice. Each delivery gets a new `ingested_at`.
>
> a. Finance asks for revenue from rides that ended in March. Which clock, and what total?  
> b. What would March show if grouped by original commit time? By the new ingestion time?  
> c. An engineer asks, "Is the pipeline falling behind?" Is `ride_ended_at` enough to answer?  
> d. What makes the backfill give the same finance result every time it runs?

> [!check]- Answer & Why  
> a. **Business time**, `ride_ended_at`: K1 + K2 = **15**. April has K3 = 4.
>
> b. Commit time: March = K2 = **9**, because K1 was committed in April. Ingestion time: March = **0**, because everything arrived on 10 April. April would show 19, or 28 if K2 were counted twice.
>
> c. **No.** It mixes pipeline delay with delay before the database, such as a phone being offline. Use ingestion and processing measurements, such as `ingested_at - commit_ts` for live traffic, along with your heartbeat events. During a deliberate replay, that difference mostly shows the age of the data.
>
> d. Group by the stored `ride_ended_at`, use the same explicit time zone each run, and keep one row per `ride_id` with an idempotent sink. The inputs must also be the same, with the same rule for choosing among any edited versions. The run date then has no effect on which month a ride belongs to.

### Retention Anchors

**Core primitives**

- **Business time:** when the real-world thing happened.
- **Commit time:** when the database accepted the change.
- **Ingestion time:** when the pipeline received it.
- **Late:** arrived after a result for its period was calculated.
- **Out of order:** arrived after something that happened later.

**Causal edges**

- Offline device or retry → delayed commit → wrong day if grouped by commit time.
- Stopped consumer → delayed ingestion → wrong day if grouped by ingestion time.
- Duplicate delivery → inflated total unless the sink is idempotent.
- Late record → a past day's correct total changes.

**Boundary conditions**

- Choose the clock from the **question**. Commit and ingestion time are correct for questions about the database and the pipeline.
- Partition offsets give order within a partition, not business-time order.
- Business time is only as trustworthy as the clock and code that record it.
- Matching row counts and grand totals do not prove that daily totals are right.
- Correct day assignment does not prove that the day is complete.
