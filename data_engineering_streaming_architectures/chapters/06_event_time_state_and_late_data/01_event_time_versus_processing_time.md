## Event Time versus Processing Time

### Advance Organizer

You can already read records from a partitioned log, replay them, and write results idempotently. This chapter asks a new question: when you report a number "per hour" or "per day", **whose clock decides the hour?**

Three earlier ideas are needed first:

- **Instants and skew (ch00.it11):** a UTC instant names one moment everywhere, but two machines' clocks can disagree about what that moment is.
- **Bounded and unbounded reads (ch01.it06):** a bounded input has an end, while an unbounded input can always deliver more.
- **Partitioned logs (ch04.it03):** records with the same key go to the same partition, and a partition keeps them in the order they were appended.

Two plain terms are used throughout:

- A **time bucket** is a group of records whose times fall in one range. The "09:00 bucket" holds times from 09:00 up to, but not including, 10:00.
- To **handle** a record means that your pipeline step reads it and does its work on it.

> [!question] Entry Prediction  
> A café has two tills, A and B. Both send sales to the same partition. Till B loses its Wi-Fi for a while and sends its saved sales when it reconnects. This is invented data, with all times in UTC on 2 March.
>
| Offset | Sale | Till | Sale rung up | Pipeline handled it | Amount |
| --- | --- | --- | --- | --- | --- |
| 0 | e1 | A | 09:50 | 09:50 | 4 |
| 1 | e2 | A | 09:58 | 09:58 | 6 |
| 2 | e4 | A | 10:02 | 10:02 | 3 |
| 3 | e3 | B | 09:55 | 10:07 | 10 |
| 4 | e5 | B | 10:05 | 10:07 | 5 |
| 5 | e6 | A | 10:12 | 10:12 | 7 |
>
> Write down three things before reading on:
>
> 1. The 09:00 total if you bucket by when the sale was rung up.
> 2. The 09:00 total if you bucket by when the pipeline handled it.
> 3. Which of those totals stays the same if you rerun the job tomorrow.

> [!check]- Answer & Why
>
> 1. **20** (e1 + e2 + e3 = 4 + 6 + 10). Sale e3 happened before 10:00.
> 2. **10** (e1 + e2). Sale e3 was not handled until 10:07.
> 3. The **first** one. The sale time is written inside each record, so a rerun reads the same value. A job that asks its own clock "what time is it now?" gets a new answer tomorrow.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One sale, two times

Think of a paper receipt that reaches an accountant days after the purchase. The receipt has the purchase date printed on it. The accountant also knows the day it landed on the desk. Both dates are real, but they answer different questions.

Sale e3 has the same two times:

- **Event time** is the time at which the thing happened, as recorded by the source. The **source** is the device or program where it happened, here till B. For e3 it is 09:55. It travels **inside the record**.
- **Processing time** is the time on the clock of the machine handling the record, at the moment it handles it. For e3 in the first run it is 10:07. It belongs to **that run of the pipeline**.

In this unit, **arrival time** means the processing time at the first step that receives the record.

You have already seen an event-time field in a record. What is new is seeing how results change when you group by it.

> [!question] Quick check  
> A phone records a step at 23:58 UTC on Monday. A server handles it at 00:03 UTC on Tuesday. Which day gets the step under each kind of time?

> [!check]- Answer & Why  
> Event time gives **Monday**, because that is when the step was taken. Processing time gives **Tuesday**, because that is when the server handled it. A delay of five minutes is enough to change the day when midnight falls inside those five minutes.

#### Step 2: The picture

Each line below joins a sale's event time (top) to its processing time (bottom). A slanted line means the sale was delayed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" width="100%" role="img">  
<title>Event time and processing time for six sales (svg_diagram)</title>  
<text x="10" y="18" font-size="14" font-weight="bold" fill="currentColor">Two clocks, six sales (svg_diagram)</text>  
<text x="334" y="42" text-anchor="end" font-size="12" fill="currentColor">09:00 bucket</text>  
<text x="350" y="42" font-size="12" fill="currentColor">10:00 bucket</text>  
<line x1="342" y1="48" x2="342" y2="248" stroke="currentColor" stroke-dasharray="5 5" />  
<text x="342" y="264" text-anchor="middle" font-size="12" fill="currentColor">10:00</text>  
<text x="10" y="64" font-size="12" fill="currentColor">Event time (happened)</text>  
<line x1="90" y1="90" x2="640" y2="90" stroke="currentColor" />  
<line x1="90" y1="200" x2="640" y2="200" stroke="currentColor" />  
<text x="10" y="244" font-size="12" fill="currentColor">Processing time (handled)</text>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="132" y1="90" x2="132" y2="200" />  
<line x1="300" y1="90" x2="300" y2="200" />  
<line x1="384" y1="90" x2="384" y2="200" />  
<line x1="447" y1="90" x2="498" y2="200" />  
<line x1="594" y1="90" x2="594" y2="200" />  
</g>  
<line x1="237" y1="90" x2="482" y2="200" stroke="`#e8590c`" stroke-width="3" />  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="132" y="80">e1</text>  
<text x="237" y="80">e3</text>  
<text x="300" y="80">e2</text>  
<text x="384" y="80">e4</text>  
<text x="447" y="80">e5</text>  
<text x="594" y="80">e6</text>  
<text x="132" y="218">e1</text>  
<text x="300" y="218">e2</text>  
<text x="384" y="218">e4</text>  
<text x="482" y="218">e3</text>  
<text x="500" y="218">e5</text>  
<text x="594" y="218">e6</text>  
</g>  
</svg>

Look at the orange line for e3:

- It **crosses the dashed 10:00 line**, so e3 is in a different bucket under each kind of time.
- It **crosses the lines for e2 and e4**, so e3 was handled after sales that happened later than it did.

That second effect is **out-of-order arrival**: a record arrives after another record that has a later event time.

#### Step 3: Worked example

**1. Fix the bucket edges.** Use 09:00 up to 10:00, then 10:00 up to 11:00. *Why:* a sale at exactly 10:00 must belong to one bucket only.

**2. Bucket each sale twice.** *Why:* the records stay the same, and only the time used for grouping changes.

| Bucket | By event time | By processing time |
| --- | --- | --- |
| 09:00 | e1, e2, e3 = **20** | e1, e2 = **10** |
| 10:00 | e4, e5, e6 = **15** | e4, e3, e5, e6 = **25** |
| All | **35** | **35** |

**3. Compare.** The grand totals match, but each bucket differs by 10, which is e3's amount. *Why:* no sale was lost or added. One sale moved. A correct grand total therefore cannot show that your hourly figures are correct.

**4. Find out-of-order records.** For each record, ask whether any record handled before it has a later event time.

**5. Keep three questions separate.** *Why:* they are easy to confuse.

| Sale | Delayed? | Out of order? | Changes bucket? |
| --- | --- | --- | --- |
| e3 (09:55, handled 10:07) | Yes, 12 min | Yes, follows e2 (09:58) and e4 (10:02) | Yes |
| e5 (10:05, handled 10:07) | Yes, 2 min | No | No |

The other four sales have no delay, are in order, and keep their bucket.

#### Step 4: Replay the same log

On 3 March at 14:00 you fix an unrelated bug and replay offsets 0 to 5. Suppose each run computes hourly totals from scratch and **upserts** them (inserts the row, or overwrites it if the key exists), using the hour as the key.

| Job groups by | Rows after first run | Rows after replay | Sum of the table |
| --- | --- | --- | --- |
| Event time | 2 Mar 09:00 = 20, 10:00 = 15 | Same two rows, overwritten with the same values | 35 |
| Processing time | 2 Mar 09:00 = 10, 10:00 = 25 | Old rows remain, plus 3 Mar 14:00 = 35 | **70** |

The second job used an upsert and still double-counted. An upsert protects you only when a rerun produces **the same key**. A key read from the current clock changes between runs.

You can run this experiment in Python. The `handled` field stands in for reading the clock.

```python
log = [  # listed in offset order, all times UTC
    {"amount": 4,  "event_time": "2026-03-02 09:50", "handled": "2026-03-02 09:50"},
    {"amount": 6,  "event_time": "2026-03-02 09:58", "handled": "2026-03-02 09:58"},
    {"amount": 3,  "event_time": "2026-03-02 10:02", "handled": "2026-03-02 10:02"},
    {"amount": 10, "event_time": "2026-03-02 09:55", "handled": "2026-03-02 10:07"},
    {"amount": 5,  "event_time": "2026-03-02 10:05", "handled": "2026-03-02 10:07"},
    {"amount": 7,  "event_time": "2026-03-02 10:12", "handled": "2026-03-02 10:12"},
]

def hour_totals(records, time_field):
    totals = {}
    for r in records:
        hour = r[time_field][:13] + ":00"   # keep the date and the hour
        totals[hour] = totals.get(hour, 0) + r["amount"]
    return totals

# A copy of each record, with only "handled" changed
replay = [{**r, "handled": "2026-03-03 14:00"} for r in log]

for records in (log, replay):
    print(hour_totals(records, "event_time"))
    print(hour_totals(records, "handled"))
```

Expected output, traced by hand from the code:

```text
{'2026-03-02 09:00': 20, '2026-03-02 10:00': 15}
{'2026-03-02 09:00': 10, '2026-03-02 10:00': 25}
{'2026-03-02 09:00': 20, '2026-03-02 10:00': 15}
{'2026-03-03 14:00': 35}
```

#### Step 5: The rule

For a record $r$, write $t_E$ for its event time and $t_P$ for its processing time.

$$
\text{event-time bucket} = \text{hour}(t_E(r))
$$

$$
\text{processing-time bucket} = \text{hour}(t_P(r, \text{run}))
$$

The first depends only on the record. The second also depends on **which run** handled it, and when.

So, with the same records and the same deterministic code, event-time totals repeat. Processing-time totals that read the clock need not repeat.

#### Faded example: your turn

> [!question] Parcel scans  
> These records are listed in the order they were handled.
>
| Scan | Event time | Processing time | Parcels |
| --- | --- | --- | --- |
| p1 | 13:46 | 13:46 | 2 |
| p2 | 13:59 | 14:01 | 5 |
| p3 | 14:03 | 14:03 | 1 |
| p4 | 13:52 | 14:09 | 4 |
| p5 | 14:08 | 14:09 | 3 |
>
> Step 1 is done: the buckets are 13:00 up to 14:00, and 14:00 up to 15:00. Now complete the rest:  
> 2. Total both buckets by event time, then by processing time.  
> 3. Name every out-of-order scan.  
> 4. Find a scan that changes bucket but is **not** out of order.

> [!check]- Answer & Why  
> 2. By event time: 13:00 = 2 + 5 + 4 = **11**, and 14:00 = 1 + 3 = **4**. By processing time: 13:00 = **2**, and 14:00 = 5 + 1 + 4 + 3 = **13**. Both add to 15.  
> 3. Only **p4**. It was handled after p2 (13:59) and p3 (14:03), which both happened later than 13:52.  
> 4. **p2**. Its two-minute delay carries it past 14:00, yet nothing handled before it happened later. Changing bucket and arriving out of order are separate effects.

### First-Principles Mechanism & Misconceptions

#### Why the two times differ

A record cannot be handled at the instant it happens. It may wait in several places:

- on a device that is offline
- in a producer's buffer, or between retries after a timeout
- on the network
- in the log, while the consumer has a backlog

The **delay** is $t_P - t_E$, assuming the two clocks agree. A record changes hourly bucket when an hour boundary falls after its event time and at or before its processing time.

Delays also vary between records. If every record waited exactly five minutes, their order would not change. A record can fall behind one that happened later only if it **waited longer** than that record did.

#### Misconception 1: "A partition keeps my events in time order"

> [!question] Predict  
> Both tills use the shop ID as the key, so every sale goes to the same partition. Must the event times increase as the offsets increase?

> [!check]- Answer & Why  
> **No.** **Refute:** offset 2 holds a 10:02 sale, and offset 3 holds a 09:55 sale.
>
> **Repair:** a partition records **append order**, the order in which the log added the records. It does not sort them by any field inside them. Even a single device can produce disorder if it sends newer sales before older saved ones.

A related trap concerns Kafka's own record timestamp. By default, the producer sets it to the time the record is handed to the producer library, unless your code supplies a time. A topic can also be configured to have the broker (the Kafka server) overwrite it with the append time.

If till B hands e3 to the library only after reconnecting, the default timestamp says 10:07. To keep 09:55, the till must save that time when the sale happens and send it with the record.

#### Misconception 2: "Grouping by arrival time gives reproducible results"

> [!question] Predict  
> Your database stamps each sale with `received_at` as it is inserted. You later empty the table and reload the same sales from the tills. Will hourly totals by `received_at` match the old ones?

> [!check]- Answer & Why  
> **Not in general.** **Refute:** the reload creates new stamps, so sales move to the hours of the reload.
>
> **Repair:** a stored arrival time is repeatable only while you reread **that stored copy**. It is created by your pipeline, not by the sale.

| Time used for grouping | Rerun over the same stored records | Fresh reload from the source |
| --- | --- | --- |
| Clock read during the job | Can change | Can change |
| Arrival time, stamped once and saved | Same | Can change |
| Event time sent by the source | Same | Same, if the source resends the same values |

The Postgres table below holds both kinds of stored time. `timestamptz` is the type for an instant, and `now()` gives the time at which the current transaction started.

```sql
CREATE TABLE sales (
  event_id    text PRIMARY KEY,
  amount      int         NOT NULL,
  event_time  timestamptz NOT NULL,               -- sent by the till
  received_at timestamptz NOT NULL DEFAULT now()  -- stamped on insert
);

-- date_trunc cuts a time down to the start of its hour, here in UTC
SELECT date_trunc('hour', event_time, 'UTC') AS sale_hour, sum(amount)
FROM sales
GROUP BY sale_hour
ORDER BY sale_hour;
```

Replacing `event_time` with `received_at` in the query answers a different question: "How much did the database receive in each hour?"

#### Boundary conditions: where event time breaks

**Event time is only as accurate as the source's clock.** Suppose the receiving server's clock is correct:

| True sale time | Till clock | Recorded event time | Received | Can these two times expose it? |
| --- | --- | --- | --- | --- |
| 09:55 | 1 hour fast | 10:55 | 09:55 | Yes: it claims to happen after it was received |
| 09:55 | 1 hour slow | 08:55 | 09:55 | No: it looks like a one-hour delay |

Small errors matter near bucket edges too. A clock two seconds fast turns a 09:59:59 sale into a 10:00:01 sale.

Event time also has these limits:

- **It does not remove duplicates.** A repeated sale lands in the same bucket twice unless you deduplicate by event ID.
- **It needs the same records.** If retention has deleted some, a replay cannot rebuild the old totals.
- **A total can still grow.** At 10:01 the 09:00 event-time total is 10. At 10:07, e3 arrives and it becomes 20. The hour ending does not prove that all its records have arrived. This is the latency-completeness trade-off again.

### Contrasting Cases

| Case | Useful time | Why |
| --- | --- | --- |
| A fitness app records a run at 07:00 and syncs at 19:00. "When do people run?" | Event time | The question is about the runners |
| "How many records did my job handle each minute?" | Processing time | The question is about the job itself |
| A consumer stops, then catches up. "When were customers busy?" | Event time | Processing time would show a gap and then a false spike |

**Non-example of out-of-order arrival:** every record is delayed by exactly five minutes, and handled in the order it happened. The records are delayed, and some near 10:00 change bucket. None is out of order.

### Exit Check (Unassisted Production)

Answer without scrolling up, and write each answer before opening it.

> [!question] 1. Mechanism recall  
> Explain why a replay can change processing-time totals but leaves event-time totals alone. State what must stay the same for the second claim to hold.

> [!check]- Answer & Why  
> Processing time is read from the clock during the run, so a new run produces new values. Event time is stored in the record, so every run reads the same value. The claim holds when the replay has the **same records** (none missing or duplicated) and the job uses the same deterministic logic, including bucket edges and time zone.

> [!question] 2. Discrimination  
> Records are handled in this order, shown as (event time → processing time): X (08:58 → 09:01), Y (08:59 → 09:02), Z (09:00 → 09:03). Which are out of order? Which change hourly bucket?

> [!check]- Answer & Why  
> **None** is out of order, because event times only increase. **X and Y** change from the 08:00 bucket to the 09:00 bucket. Z does not. Equal delays preserve order but can still carry records across an edge.

> [!question] 3. Novel transfer  
> A sensor sends one reading each minute. Normally each is handled immediately. The consumer is down from 10:00 to 11:00, then clears the backlog by 11:02. Count readings in the 09:00, 10:00 and 11:00 buckets both ways. Assume the job is running again from 11:00, and no readings are lost.

> [!check]- Answer & Why
>
| Bucket | Event time | Processing time |
| --- | --- | --- |
| 09:00 | 60 | 60 |
| 10:00 | 60 | 0 |
| 11:00 | 60 | 120 |
>
> The sensor's behaviour never changed. The gap and spike describe the consumer's outage. In a SQL `GROUP BY`, the empty 10:00 bucket would produce no row at all.

> [!question] 4. Debugging a source clock  
> A trusted server receives two records at 14:21. Record M has event time 15:20. Record N has event time 13:21. What can you conclude about each source clock?

> [!check]- Answer & Why  
> **M is wrong somewhere:** it cannot have happened 59 minutes after it was received, given that the server clock is correct. A fast source clock or a time zone conversion error could cause this. **N cannot be judged** from these two times. It may be an hour late, or its clock may be an hour slow. You would need other evidence.

> [!question] 5. Spiral link: partitions and time zones  
> Till C is at UTC+8 and till D is at UTC+9. C makes a sale at 09:30 UTC, and D makes one at 09:40 UTC. Each stores its **local** time without a zone. Both use the same partition key. What goes wrong with hourly totals, and does sharing a partition fix it?

> [!check]- Answer & Why  
> C stores 17:30 and D stores 18:40, so sales ten minutes apart land in different hours, although both belong to the 09:00 UTC hour. Sharing a partition does **not** help, because it preserves append order and never converts or sorts times. The fix is to record an unambiguous instant at the source, such as UTC, and convert to local time only when a report requires it.

You are ready for the next unit when you can answer 1, 3 and 4 unaided and explain your reasons. If 2 was hard, return to the delayed, out-of-order and changed-bucket table in Step 3. The next unit builds other shapes of time bucket on this foundation.

### Retention Anchors

**Primitives**

- **Event time:** when it happened, according to the source.
- **Processing time:** when a pipeline step handled it, according to that machine.
- **Out-of-order arrival:** a record arrives after one with a later event time.

**Causal edges**

- Delay crosses a bucket edge → the two groupings differ.
- One record waits sufficiently longer than another → their order flips.
- A grouping key comes from the current clock → replay can create new keys, even with upserts.
- The source clock is wrong → the event time is wrong.

**Refuted misconceptions**

- ~~A partition keeps events in the order they happened.~~ It keeps the order in which they were appended.
- ~~Arrival time is reproducible.~~ A saved copy is repeatable, but reading the clock again or reloading can change it.
