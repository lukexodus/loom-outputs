## Two Clocks: Event Time and Processing Time

### Advance Organizer

You can already store rows, total them with `GROUP BY`, and move records around with Python and JSON. This unit adds **time** to those rows.

The problem it solves is that one record has more than one "when". A sale happens at one moment, and your database may hear about it much later. If a report mixes up those two moments, it can put money on the wrong day without any error message.

This unit covers how to name both moments and measure the gap between them. The next unit covers exactly where one day ends and the next begins.

> [!question] Entry Prediction  
> A Manila food company has two sales kiosks, A and B, that send each sale to a central database.
>
> - Kiosk A sells 150 pesos on Monday at 19:55, and the sale is saved right away.
> - Kiosk A then loses its internet. It sells 200 pesos at 20:10 and 250 pesos at 20:40, and keeps both on the device.
> - Kiosk B sells 100 pesos on Tuesday at 06:50, and the sale is saved right away.
> - Kiosk A reconnects on Tuesday at 07:02 and sends its two stored sales.
>
> A report totals sales by **the date the database saved each row**. What does it show for Monday and for Tuesday? Has any money been lost? Write down your answer before opening the check.

> [!check]- Answer & Why  
> The report shows **Monday 150** and **Tuesday 550**. The stall actually sold **600 on Monday** and **100 on Tuesday**.
>
> Nothing was lost: both versions add up to 700 pesos across 4 rows. The money is on the wrong day because the report used the time the database *heard about* each sale, not the time the sale *happened*. A check that only counts rows would see nothing wrong.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the four sales

Each row below carries two timestamps. A **timestamp** is a written date and time. `T` separates the date from the time, and `+08:00` means "this clock is 8 hours ahead of the world reference clock", explained below.

| sale_id | kiosk | amount | sold_at | received_at |
| --- | --- | --- | --- | --- |
| S1 | A | 150 | 2026-12-14T19:55+08:00 | 2026-12-14T19:56+08:00 |
| S2 | A | 200 | 2026-12-14T20:10+08:00 | 2026-12-15T07:02+08:00 |
| S3 | A | 250 | 2026-12-14T20:40+08:00 | 2026-12-15T07:02+08:00 |
| S4 | B | 100 | 2026-12-15T06:50+08:00 | 2026-12-15T06:51+08:00 |

#### Representational: who heard what, and when

Read the diagram from top to bottom. It follows time as the database experiences it.

```mermaid
sequenceDiagram
    participant A as Kiosk A
    participant B as Kiosk B
    participant D as Central database
    A->>D: S1 sold Mon 19:55, saved Mon 19:56
    Note over A: Internet goes down
    Note over A: S2 sold Mon 20:10, held on device
    Note over A: S3 sold Mon 20:40, held on device
    B->>D: S4 sold Tue 06:50, saved Tue 06:51
    Note over A: Internet returns
    A->>D: S2 saved Tue 07:02
    A->>D: S3 saved Tue 07:02
```

S4 happened more than ten hours **after** S2, yet the database saw S4 **first**.

#### Abstract: three terms and one rule

**UTC instant and time zone.** An **instant** is one single point on the world's timeline. **UTC** (Coordinated Universal Time) is the shared reference clock used to name instants. A **time zone** is a region's rule for what its local clocks show. The **offset** is how far those local clocks are ahead of or behind UTC at that moment.

$$
\text{UTC} = \text{local reading} - \text{offset}
$$

So `2026-12-14T20:10+08:00` and `2026-12-14T12:10Z` are **the same instant**. The `Z` means UTC, an offset of zero.

**Event time** is the instant the thing happened in the world. Here that is `sold_at`.

**Processing time** is the instant your system saw or handled the record. Here that is `received_at`, when the central database saved the row. A system has many steps, so always say *which* step you mean.

The **delay** is the gap between the two:

$$
\text{delay} = \text{processing time} - \text{event time}
$$

For any record with both, you should be able to say: *"It happened at ___, we saw it at ___, so the delay was ___."*

#### Worked example: sale S2

| Step | Work | Why |
| --- | --- | --- |
| 1. Event time | 14 Dec 20:10 − 8 h = **14 Dec 12:10 UTC** | Put the sale on the reference clock. |
| 2. Processing time | 15 Dec 07:02 − 8 h = **14 Dec 23:02 UTC** | Use the same reference. Going back 8 hours crosses midnight, so the date changes too. |
| 3. Delay | 23:02 − 12:10 = **10 h 52 min** | Subtraction is meaningful because both are now instants on one clock. |
| 4. Statement | Sold Monday 20:10 Manila time, seen Tuesday 07:02, delay 10 h 52 min | This keeps both facts. Neither replaces the other. |

Python can do the same work with its built-in `datetime` tool. `fromisoformat` turns timestamp text into a time value, including its offset.

```python
from datetime import datetime

sold = datetime.fromisoformat("2026-12-14T20:10:00+08:00")
received = datetime.fromisoformat("2026-12-14T23:02:00+00:00")
print(received - sold)   # 10:52:00
```

#### Faded example: your turn on the last step

> [!question] Finish the calculation  
> A new record arrives:
>
> `{"sale_id": "S6", "sold_at": "2026-12-16T00:20:00+08:00", "received_at": "2026-12-15T16:25:00Z"}`
>
> Step 1 is done for you: the event time is 15 December 16:20 UTC. Find the delay. Then explain why the two written dates look backwards.

> [!check]- Answer & Why  
> `received_at` ends in `Z`, so it is already in UTC: 15 December 16:25. The delay is 16:25 − 16:20 = **5 minutes**.
>
> The text shows "16th" for the sale and "15th" for the receipt only because the two are written with **different offsets**. In Manila time, the receipt was 16 December 00:25. Compare instants, not the date characters.

### First-Principles Mechanism & Misconceptions

#### Why two clocks exist

The event and the database's knowledge of it are separated by a journey: the device records the sale, holds it, sends it, and the database saves it. Every part of that journey takes time, and the time differs from record to record. A dead connection can stretch it from seconds to hours.

Because delays are **unequal**, a later sale can overtake an earlier one.

#### Misconception 1: "Records arrive in the order the events happened"

> [!question] Predict  
> You sort the four sales by `received_at`. Do you get the order in which they were sold?

> [!check]- Answer & Why  
> **No.** By `received_at` the order is S1, S4, then S2 and S3 together. By `sold_at` it is S1, S2, S3, S4.
>
> **Repair:** arrival order tells you about *delivery*. To ask what happened first, sort by event time. To ask what the database learned first, sort by processing time.

Using event time puts each sale on the correct day, but it **does not make missing rows appear**:

| When the report runs | Monday total by `sold_at` |
| --- | --- |
| Tuesday 06:00 | 150 (S2 and S3 are still on the kiosk) |
| Tuesday 08:00 | 600 |

The same correct query gives two different answers. A total is only as complete as the rows that have arrived, so record *when* a report was run.

#### Misconception 2: "A clock reading without a zone names one instant"

> [!question] Predict  
> A record says `2026-11-01 01:30`, written by a clock in New York. How many instants could that be?

> [!check]- Answer & Why  
> **Two.** On that night New York moved its clocks back one hour, from 02:00 to 01:00, so 01:30 happened twice:
>
> - First at offset −04:00, which is 05:30 UTC.
> - Again at offset −05:00, which is 06:30 UTC.
>
> Subtracting a negative offset adds hours, which is why both UTC values are later than 01:30.
>
> **Repair:** store the offset with the reading, or store UTC. A zone *name* such as `America/New_York` is not enough for this repeated hour.

Even without any clock change, `20:10` in Manila and `20:10` in London are different instants. Python will subtract two readings that have no offset and give no warning:

```python
a = datetime.fromisoformat("2026-12-14T20:10:00")  # written in Manila
b = datetime.fromisoformat("2026-12-14T12:12:00")  # written in UTC
print(b - a)   # -1 day, 16:02:00  (wrong: the real gap is 2 minutes)
```

#### Boundary: the clocks themselves can be wrong

Event time usually comes from the device's clock, and processing time from the database's clock. If the kiosk runs 30 minutes fast, a sale that arrives after 1 minute shows a delay of **−29 minutes**.

A negative delay is a warning that a clock or a time conversion is wrong. A positive delay does not prove that both clocks are right.

### Contrasting Cases

| Case | Event time | Processing time | What to notice |
| --- | --- | --- | --- |
| Online sale S4 | Tue 06:50 | Tue 06:51 | A small delay is still a delay. |
| Offline sale S2 | Mon 20:10 | Tue 07:02 | A large delay changes the processing *date*. |
| Paper receipt from Monday, typed in on Thursday | Monday, as written on the receipt | Thursday, when saved | Entering old data late does not move the sale to Thursday. |
| **Non-example:** `20:10+08:00` and `12:10Z` | — | — | One instant written two ways, not two moments and not a delay. |
| **Non-example:** column `created_at`, filled by the database when it saves the row | Not this | This | The name suggests when the sale was made, but it records when the row was made. |

Judge a column by **who writes it and at what moment**, not by its name.

### Exit Check (Unassisted Production)

Answer each one from memory before opening its check.

> [!question] 1. Mechanism  
> Explain why records can arrive out of event order. Define delay in your answer.

> [!check]- Answer & Why  
> Each record takes its own journey from the event to the system. Delay is processing time minus event time. Because delays differ, a record with a later event time but a short delay can arrive before an earlier one with a long delay.

> [!question] 2. Discrimination  
> An orders table has these columns. Classify each as event time, processing time, or neither, for the event "customer paid".
>
> - `paid_at`, written by the card machine at payment
> - `saved_at`, filled by the database when the row is inserted
> - `delivery_due`, a date the customer chose

> [!check]- Answer & Why
>
> - `paid_at` is **event time**, because it records when the payment happened.
> - `saved_at` is **processing time**, because it records when the system saw it.
> - `delivery_due` is **neither**. It is a planned future date and records neither the payment nor its arrival.

> [!question] 3. Novel transfer  
> A courier in Tokyo (UTC+9) scans a parcel at local time `2026-12-20 00:30`. The server saves the scan at `2026-12-19T15:45Z`. A Manila office (UTC+8) reports by Manila date.
>
> State the event instant in UTC, the delay, and the Manila date of the scan.

> [!check]- Answer & Why
>
> - **Event instant:** 00:30 − 9 h = **19 December 15:30 UTC**.
> - **Delay:** 15:45 − 15:30 = **15 minutes**.
> - **Manila date:** 15:30 + 8 h = 23:30, so **19 December**.
>
> The courier's calendar says the 20th and Manila's says the 19th. Both describe one instant, so a report must state which zone defines its days.

> [!question] 4. Spiral link: filtering and grouping  
> Using the four-sale table, named `sales`, write:
>
> (a) a query totalling `amount` by the date sold, and  
> (b) a query listing sales whose sold date differs from their received date.
>
> All timestamps there use `+08:00`. `SUBSTR(x, 1, 10)` takes the first 10 characters of text `x`, which is the date.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT SUBSTR(sold_at, 1, 10) AS sold_date, SUM(amount)
FROM sales
GROUP BY SUBSTR(sold_at, 1, 10);

SELECT sale_id
FROM sales
WHERE SUBSTR(sold_at, 1, 10) <> SUBSTR(received_at, 1, 10);
```
>
> (a) gives 14 December = 600 and 15 December = 100. (b) returns S2 and S3 (`<>` means "not equal").
>
> Cutting out the date this way works **only because every row is written in the same format with the same offset**, the one the report uses for its days. With mixed offsets, you would have to convert the instants first.

### Retention Anchors

**Primitives**

- **Instant:** one point on the world's timeline, written with `Z` or an offset.
- **Time zone:** a region's rule for its local clocks.
- **Event time:** when it happened.
- **Processing time:** when a named step of the system saw it.

**Causal edges**

- Unequal delays → arrival order can differ from event order.
- Grouping by processing time → late records count on the day they were seen.
- Grouping by event time → records count on the day they happened, but the total can still change as late rows arrive.
- Missing offset → the instant is unknown or ambiguous.

**Refuted**

- ~~Records arrive in the order events happened.~~
- ~~A local clock reading with no zone or offset identifies one instant.~~

**One sentence to reuse:** *"It happened at ___, we saw it at ___, so the delay was ___."*
