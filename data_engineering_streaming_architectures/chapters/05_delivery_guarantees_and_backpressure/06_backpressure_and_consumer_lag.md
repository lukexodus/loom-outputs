## Backpressure and Consumer Lag

### Advance Organizer

You can now make a pipeline **correct** when things crash, using retries, deduplication and transactions. This unit asks what happens when nothing crashes but **records arrive faster than you can handle them**. The extra records have to go somewhere, and you decide where.

Three ideas you already have:

- **Rates and drain time:** backlog grows at (arrival rate − processing rate), and drains at your spare capacity.
- **Kafka as a durable log:** consuming a record does not delete it, but retention eventually does.
- **Consumer groups:** each partition is read by one consumer in the group at a time, and a rebalance moves partitions between consumers.

This unit adds four terms: **consumer lag**, **bounded buffer**, **backpressure** and **load shedding**.

> [!question] Entry Prediction  
> Producers normally send 600 orders/s to Kafka. A consumer writes them to Postgres at up to 1,000/s. For one hour, a sale pushes arrivals to 1,500/s, then traffic returns to 600/s.
>
> Commit to three answers:
>
> 1. Do the producers slow down?
> 2. How many records are waiting when the sale ends?
> 3. How many minutes after the sale does the consumer catch up?

> [!check]- Answer & Why
>
> 1. **No.** Producers append to Kafka, and Kafka accepts the records whether or not anyone has read them.
> 2. **1,800,000.** The shortfall is $1500 - 1000 = 500$ per second, for 3,600 seconds.
> 3. **75 minutes.** Spare capacity is only $1000 - 600 = 400$ per second, so $1{,}800{,}000 / 400 = 4{,}500$ seconds.
>
> A common guess is "60 minutes, the same as the sale". Recovery depends on **spare** capacity, not on how long the overload lasted.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: See the waiting records

**Consumer lag** is the number of records in a partition that the group has not yet committed as done:

$$
\text{lag} = \text{log end offset} - \text{committed offset}
$$

The **log end offset** is the position where the next new record will be written. Here is illustrative output at the end of the sale, for a topic with two partitions (columns trimmed):

```text
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group orders-writer

TOPIC   PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
orders  0          1800000         2700000         900000
orders  1          1800000         2700000         900000
```

`CURRENT-OFFSET` is the committed offset. Total lag is 1,800,000.

Lag counts offsets. It can differ slightly from the true record count, because log compaction and transaction markers leave gaps in offsets.

#### Step 2: Trace the sale, counting records **and** age

Retention deletes records by **age**, so lag alone is not enough. You also need the **age of the oldest unread record**: how long ago it was appended.

| Minutes since sale began | Arrivals/s | Lag | Age of oldest unread |
| --- | --- | --- | --- |
| 0 | 1,500 | 0 | 0 |
| 30 | 1,500 | 900,000 | 10 min |
| 60 (sale ends) | 600 | 1,800,000 | 20 min |
| 75 | 600 | 1,440,000 | 25 min |
| 90 | 600 | 1,080,000 | **30 min (peak)** |
| 135 | 600 | 0 | about 0 |

Look at minutes 60 to 90. **Lag is falling while age is still rising.**

Why? Records are read in order, so the consumer is still working through sale records. They arrived at 1,500/s and are being read at only 1,000/s. Each second of work covers less than one second of arrivals, so the consumer drifts further back in time. Age starts to fall only after the last sale record is read, at minute 90.

With 6-hour retention, a peak age of 30 minutes is safe.

#### Step 3: Where do the records wait?

Inside the consumer program, one part fetches records from Kafka and another writes them to Postgres. Between them sits a **buffer**, a waiting line held in memory.

A **bounded buffer** has a fixed maximum size. When it is full, the sender must either wait or discard something. An *unbounded* buffer keeps growing until the program runs out of memory.

**Backpressure** is a slow stage making the stage before it slow down.

```mermaid
flowchart LR
    P["Producers<br/>1,500/s"] -->|append| K[("Kafka log on disk<br/>limited by retention")]
    K -->|pull| F["Fetch loop"]
    F --> Q["Bounded buffer<br/>max 5,000 records"]
    Q --> W["Writer"]
    W -->|"1,000/s"| DB[("Postgres")]
    DB -.->|slow writes| W
    W -.->|buffer fills| Q
    Q -.->|pause fetching| F
    F -.->|records stay put| K
    K -.-x|no automatic signal| P
```

Solid arrows carry data. Dotted arrows show the slowdown travelling **backward**.

The signal stops at Kafka. The consumer pulls less, so lag grows on disk, but producers carry on at full speed.

#### Step 4: Run it

This simulation steps one second at a time. `limit` is the buffer size. `held` counts records the source keeps because the buffer refused them.

```python
def run(arrive, capacity, limit, when_full, seconds):
    queue = done = held = dropped = 0
    for _ in range(seconds):
        queue += arrive + held        # new records plus resent ones
        held = 0
        worked = min(queue, capacity)
        queue -= worked
        done += worked
        excess = max(0, queue - limit)
        queue -= excess
        if when_full == "push_back":
            held = excess             # source keeps them
        else:
            dropped += excess         # gone for good
    return done, queue, held, dropped

print(run(1500, 1000, 2000, "push_back", 10))  # (10000, 2000, 3000, 0)
print(run(1500, 1000, 2000, "shed", 10))       # (10000, 2000, 0, 3000)
```

Both runs finish 10,000 records and leave 3,000 that do not fit. Only the **destination** differs. In the first run they wait at the source. In the second they are discarded.

That discarding is **load shedding**: deliberately dropping some records so the system can keep up with the rest.

#### Step 5: The abstract rules

Every record that arrives is in exactly one place:

$$
\text{arrived} = \text{done} + \text{waiting} + \text{held at source} + \text{dropped}
$$

Let $A$ be the arrival rate, $C$ the capacity (the most you can process per second), $B$ the buffer size, $L$ the lag and $R$ the retention period.

| Question | Rule | Applies when |
| --- | --- | --- |
| How fast does lag grow? | $A - C$ per second | $A > C$ |
| When is an empty buffer full? | $B / (A - C)$ | $A > C$ |
| How long to drain? | $L / (C - A)$ | $C > A$ |
| When can unread data first expire? | $R \times A / (A - C)$ | $A > C$, starting from zero lag, constant rates |

**Deriving the last rule.** After $t$ seconds the consumer has finished $C t$ records. The next one arrived at second $C t / A$, so its age is $t(1 - C/A)$. Setting that age equal to $R$ gives the rule.

If the sale **never ended**, with $R = 6$ hours: $6 \times 1500 / 500 = 18$ hours until data can expire. It is longer than 6 hours because the consumer is still making progress.

#### Faded Example

Capacity is 500/s. Normal arrivals are 200/s. A spike of 900/s lasts 20 minutes. Retention is 15 minutes. Lag starts at zero.

**Step 1 (done for you):** lag at the end of the spike is $(900 - 500) \times 1200 = 480{,}000$.

> [!question] Complete Steps 2 to 4  
> 2. How long after the spike does the lag reach zero?  
> 3. How old is the oldest unread record when the consumer reads the **last spike record**?  
> 4. Is the data safe?

> [!check]- Answer & Why  
> **Step 2:** $480{,}000 / (500 - 200) = 1{,}600$ s, about 26 min 40 s.
>
> **Step 3:** The spike produced $900 \times 1200 = 1{,}080{,}000$ records. The consumer finishes them at $1{,}080{,}000 / 500 = 2{,}160$ s. The last one arrived at second 1,200, so its age is $960$ s, or **16 minutes**.
>
> **Step 4:** **No.** 16 minutes exceeds the 15-minute retention, so unread records can be deleted. At the end of the spike the age was only about 9 minutes, so a check made then would have looked safe.

### First-Principles Mechanism & Misconceptions

#### Why overload cannot be hidden

While $A > C$, the difference must pile up, be held back, or be thrown away. That gives you four responses:

| Response | What it does | What it requires | Where it breaks |
| --- | --- | --- | --- |
| **Buffer** | Stores the excess | A temporary overload and spare capacity afterward | Sustained overload |
| **Scale** | Raises $C$ | Work that can be split | More consumers than partitions sit idle; a shared database may be the real limit |
| **Throttle** | Lowers the rate the source sends | A source that can slow down or hold unsent data | Live sources with nowhere to keep records |
| **Shed** | Removes records from the work | Data you can afford to lose | Payments, orders, audit records |

Adding **partitions** is not a quick rescue. Existing backlog stays in the old partitions, and new key-to-partition routing can disturb per-key ordering.

The following is a default order of questions, not a law.

```mermaid
flowchart TD
    A{"Temporary, and drains before<br/>retention and freshness limits?"} -->|yes| B["Buffer"]
    A -->|no| C{"Can capacity be raised<br/>at the real bottleneck?"}
    C -->|yes| S["Scale"]
    C -->|no| D{"Can the source slow down<br/>or hold data?"}
    D -->|yes| T["Throttle"]
    D -->|no| E{"Is some data expendable?"}
    E -->|yes| H["Shed, and count the drops"]
    E -->|no| X["Redesign: these requirements<br/>cannot all be met"]
```

#### Backpressure without breaking the consumer group

A Kafka consumer asks for records by calling `poll()`. If your code stops calling it while waiting on a full buffer, then after `max.poll.interval.ms` (default 5 minutes) the consumer leaves the group. Its partitions move to another consumer, which may be just as slow. Uncommitted records get processed again.

The safe pattern:

1. When the buffer is nearly full, call `pause()` on the partitions.
2. **Keep calling** `poll()`. Paused partitions return no records.
3. When the buffer has drained enough, call `resume()`.

Also commit an offset only **after** its record has been written to Postgres. Committing when the record merely enters the buffer loses it if the program crashes.

Producers have their own bounded buffer. If the **brokers** cannot keep up, `send()` eventually blocks and then fails. That is backpressure from Kafka to producers. A slow **consumer** does not trigger it.

#### Misconception 1: "Kafka is in front, so overload is handled"

> [!question] Predict  
> Postgres is down for 8 hours. Producers keep sending 600/s. Retention is 6 hours. The consumer's `auto.offset.reset` setting is left at its default, `latest`. What happens?

> [!check]- Answer & Why  
> **Refute:** Producers notice nothing. After about 6 hours, the oldest unread records start to be deleted. By hour 8, about $600 \times 7200 = 4{,}320{,}000$ are gone.
>
> It can get worse. When the consumer resumes at an offset that no longer exists, `latest` jumps it to the **end** of the log. It then also skips the 6 hours of records that Kafka still has.
>
> **Repair:** Kafka is a large buffer on disk **with a deadline**. Alert on the age of unread data relative to retention. Choose the reset setting deliberately: `earliest` resumes at the oldest surviving record, and `none` raises an error so that a person decides.
>
> Kafka deletes whole log files, called **segments**, so records often survive somewhat longer than $R$. Do not rely on that. A size limit on retention can also delete them sooner.

#### Misconception 2: "A bigger buffer fixes it"

> [!question] Predict  
> Run the simulation for 100 seconds with shedding, once with `limit=2000` and once with `limit=4000`. How many records does doubling the buffer save?

> [!check]- Answer & Why  
> **Refute:** Only **2,000**. The drops are 48,000 and 46,000. The small buffer fills after 4 seconds and the large one after 8. After that, both lose 500 records every second.
>
> **Repair:** Buffer size changes **when** trouble starts, not **how fast** it grows. A buffer solves a burst only if the whole excess fits and spare capacity later removes it. Bigger buffers also mean longer waits and, in memory, more records to fetch again after a crash.

#### Boundary conditions

- **Throttling needs a cooperative source.** A file reader can pause. A live sensor with no storage cannot, so "slowing it down" just loses readings.
- **Capacity is not always constant.** Catching up may read older data from disk or put extra load on the database. Measure $C$ while there is a backlog.
- **Total capacity can mislead.** Each partition has its own rates and its own lag.

### Contrasting Cases

**Case A: short burst.** $C = 1000$. Arrivals jump from 600/s to 3,000/s for 2 seconds. The excess is 4,000 records, which fits a 5,000-record buffer and drains in $4000 / 400 = 10$ s. **Buffering is enough.**

**Case B: sustained overload.** $C = 1000$, and arrivals stay at 1,500/s. Lag grows by 43,200,000 records per day. **No finite buffer is enough.** Scale, throttle or shed.

To shed here, you must drop at least 500 of every 1,500 records. If 40% are disposable mouse-movement events, dropping them leaves 900/s, which fits.

**Case C: one hot partition.**

```text
PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
0          84000           84050           50
1          61000           241000          180000
2          79500           79540           40
```

Partition 1 is in trouble, probably from **data skew** (one very busy key). Adding consumers cannot split one partition within a group. Look at the key. Salting can spread it, at the cost of per-key ordering.

**Non-example: large lag, no overload.** A job runs once each night and reads the day's records. Its lag climbs to millions, then returns to zero. This is healthy **if** every run finishes on time and retention comfortably exceeds the gap between runs, including a missed run.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why does a slow consumer not slow a Kafka producer? What two things should you watch to know whether data is about to be lost?

> [!check]- Answer & Why  
> Producers append to the log, and consumers pull from it separately. The log absorbs the difference, so no signal reaches the producer automatically.
>
> Watch the **age of the oldest unread data** against **retention**, for each partition. Lag and its trend help explain the problem, but lag can fall while age rises.

> [!question] 2. Discrimination  
> Pick buffer, scale, throttle or shed, and give the deciding fact.
>
> - **a.** A script copying old files into Kafka is overwhelming the consumer.
> - **b.** A 30-second burst happens once an hour, and spare capacity clears it in under 3 minutes. That delay is acceptable.
> - **c.** Debug logs arrive at twice capacity all day. No more hardware is available, and the source cannot wait.
> - **d.** 2,000/s arrive evenly over 6 partitions. 3 consumers each handle 400/s, limited by their own CPU.

> [!check]- Answer & Why
>
> - **a. Throttle.** The files hold the unsent data safely.
> - **b. Buffer.** The overload is temporary and drains within the acceptable delay.
> - **c. Shed.** The overload is sustained, the other options are ruled out, and the data is expendable. Record how much you drop.
> - **d. Scale** to 6 consumers on their own CPUs, giving 2,400/s. There are enough partitions and the work splits. Spare capacity of 400/s then drains the backlog.

> [!question] 3. Debugging  
> A consumer's only thread calls `poll()`, then waits 6 minutes for a stalled database before polling again. The group keeps rebalancing and rows are being written twice. Explain and fix.

> [!check]- Answer & Why  
> The gap exceeds the 5-minute default `max.poll.interval.ms`, so the consumer is removed and its partitions are reassigned. The new owner starts at the committed offset and repeats uncommitted work.
>
> **Fix:** move database writes behind a bounded buffer, `pause()` when it fills, and keep polling. Keep the writes idempotent (for example, upsert on a business key), because reprocessing can still happen.

> [!question] 4. Novel transfer  
> Change data capture reads Postgres's WAL through a **replication slot**, a bookmark that makes Postgres keep the WAL the reader has not yet confirmed. The application generates 5 MB/s of WAL. The connector handles 3 MB/s. There are 72 GB free and no limit on retained WAL.
>
> When does the disk fill? Does the connector's slowness slow the application's writes?

> [!check]- Answer & Why  
> The shortfall is 2 MB/s, so $72{,}000 \text{ MB} / 2 = 36{,}000$ s, or **10 hours**.
>
> The application is **not** slowed. The WAL is a buffer between it and the connector, just as Kafka is between producer and consumer. When the disk fills, the database itself stops working.
>
> Postgres can cap retained WAL with `max_slot_wal_keep_size`. The cap protects the database, but exceeding it can invalidate the slot, so the connector loses its place and needs a fresh copy of the data. You are choosing **which failure** you can tolerate.

> [!question] 5. Spiral link: replay  
> After fixing a bug, you move a group's offsets back by 24 hours. Arrivals are 600/s, capacity is 1,000/s and retention is 7 days. What is the initial lag, how long does catch-up take, and is this dangerous for retention?

> [!check]- Answer & Why  
> Initial lag is $600 \times 86{,}400 = 51{,}840{,}000$. Catch-up takes $51{,}840{,}000 / 400 = 129{,}600$ s, or **36 hours**.
>
> Retention is not a danger. The oldest unread data starts about 1 day old, gets younger because $C > A$, and the limit is 7 days. Replay is possible because consuming does not delete records. Readers of the output may still see stale or repeated results, so the writes must be idempotent.

### Retention Anchors

**Primitives**

- **Consumer lag:** log end offset minus committed offset, per partition.
- **Bounded buffer:** a waiting line with a maximum size.
- **Backpressure:** a slow stage slows the stage before it.
- **Load shedding:** deliberately dropping records to keep up.

**Causal edges**

- $A > C$ → backlog grows at $A - C$.
- $C > A$ → backlog drains in $L / (C - A)$.
- Age of unread data exceeds retention → data can be lost.
- Full bounded buffer → wait (backpressure) or discard (shed).
- Kafka consumer slows → lag grows; producers are not automatically slowed.

**Refuted**

- "Kafka removes overload." It moves the excess to disk and gives you a deadline.
- "A bigger buffer fixes overload." It only delays a sustained one.
- "Falling lag means safe." The age of unread data may still be rising.
