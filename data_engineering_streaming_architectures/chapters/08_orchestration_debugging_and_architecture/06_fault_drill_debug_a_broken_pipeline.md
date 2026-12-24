## Fault Drill: Debug a Broken Pipeline

### Advance Organizer

**Goal.** Given a broken pipeline, you will find the fault, reproduce it, fix its cause, repair the damaged data, and prove the repair worked. The drill covers four planted faults: duplicates, loss, a hot partition and a stalled watermark.

**Prerequisite refreshers**

- **Observability and debugging (ch08.it05):** compare counts stage by stage, then test one hypothesis at a time to narrow down where the numbers first go wrong.
- **Skew and hot keys (ch04.it05):** records with the same key go to the same partition, so one very busy key can overload one partition.
- **Dual writes and outbox (ch05.it05):** writing to a database and then publishing separately can leave one done and the other not, while an outbox records both in one transaction.
- **Late data (ch06.it04):** an event arriving after its window closed can be dropped, diverted to a side output, or used to correct the result.
- **Streaming into a lakehouse (ch07.it07):** saving the input position inside the same table commit as the data prevents a rerun from adding that data twice.

**Three new terms**

| Term | Plain meaning | Everyday comparison |
| --- | --- | --- |
| **Failure signature** | The pattern of evidence a fault leaves behind | A leak's water stain |
| **Minimal reproduction** | The smallest input and code that produce the same wrong result on demand | Making the pipe drip on a test bench |
| **Repair by replay** | Running retained input through corrected code to replace bad output | Redoing a ledger page from the saved receipts |

**When this procedure applies.** Use it when output is wrong, missing or delayed. Replay repair needs two things: the input is still kept somewhere, and running it again will not repeat actions such as sending money or messages.

> [!question] Entry Prediction  
> A table of payments holds these rows. Event `e2` was delivered twice.
>
| event_id | amount |
| --- | --- |
| e1 | 100 |
| e2 | 50 |
| e2 | 50 |
| e3 | 70 |
>
> The dashboard shows 270. A teammate changes the dashboard query to count each `event_id` once, and it now shows the correct 220. Is the incident closed? Name what is still broken.

> [!check]- Answer & Why  
> **No.** Removing duplicates in the final report hides the symptom in one place.
>
> - The table still holds the extra row, so a payout job or finance export reading it still gets 270.
> - The code that wrote the row twice is unchanged, so the next crash can create more.
> - Any totals already computed and stored from this table stay wrong.
>
> A careless version is worse: removing repeats by `amount` instead of `event_id` would merge two real purchases of 50. Fix the step that **creates** the duplicate, then repair what it already created.

### Conceptual Why + Worked Example

#### The pipeline and the six moves

A food delivery company records payments. A **sink** is wherever a pipeline writes its results; here the sinks are two Postgres tables.

```mermaid
flowchart LR
  S["Checkout database<br/>source of truth<br/>check 1"] --> T["Kafka topic: payments<br/>3 partitions, key = shop_id<br/>check 2"]
  T --> C["Consumer"]
  C --> R["payments_raw<br/>one row per payment<br/>check 3"]
  T --> W["Window job<br/>1-minute totals"]
  W --> M["shop_minute_totals<br/>check 4"]
```

The table `payments_raw` has the columns `event_id`, `shop_id`, `event_time`, `amount`, `src_partition` and `src_offset`. The last two record where in Kafka each row came from.

Every fault gets the same moves, in this order:

| Move | Question | Why it comes here |
| --- | --- | --- |
| 1. Signature | What pattern do I see? | It shortens the suspect list. |
| 2. Locate | At which stage do the numbers first go wrong? | You should only change the guilty step. |
| 3. Reproduce | Can I make it happen with tiny input? | It turns a guess into a tested cause. |
| 4. Fix cause | What change stops new damage? | Repairing first lets damage return. |
| 5. Repair data | What is already wrong or delayed? | New code does not edit old rows. |
| 6. Verify | Does the original check now pass? | "The job ran" is not evidence of correct data. |

#### Fault A: duplicates

**1 and 2. Signature and location.** For Monday 21 December 2026 (UTC), you count at three stages:

| Stage | Rows | Distinct `event_id` |
| --- | --- | --- |
| Checkout database | 10,000 | 10,000 |
| Topic | 10,000 | 10,000 |
| `payments_raw` | **10,040** | 10,000 |

The signature is **more rows than distinct IDs**. The topic is clean and the table is not, so the extra rows appear between them. All 40 repeated rows share a block of consecutive offsets, written just before and just after a consumer restart.

**3. Minimal reproduction.** Hypothesis: the consumer writes, crashes before saving its offset, then reads the same record again. Three events and one crash are enough to test it.

```python
log = [("e1", 100), ("e2", 50), ("e3", 70)]   # (event_id, amount)

def run(sink, start, crash_at=None):
    committed = start
    for offset in range(start, len(log)):
        sink.append(log[offset])              # step 1: write (blind append)
        if offset == crash_at:
            return committed                  # dies before step 2
        committed = offset + 1                # step 2: save offset
    return committed

sink = []
saved = run(sink, 0, crash_at=1)              # first run crashes
run(sink, saved)                              # restart
print(len(sink), sum(a for _, a in sink))     # prints: 4 270
```

The reproduction gives 270 instead of 220, the same kind of error. Remove the crash and it disappears, so the crash is a necessary ingredient.

**4. Fix the cause.** Redelivery is expected under at-least-once delivery. The defect is that writing the same event twice changes the result. Make the write **idempotent** (repeating it changes nothing):

```python
sink = {}                        # keyed by event_id
# inside run(), replacing the append:
event_id, amount = log[offset]
sink[event_id] = amount          # same key is overwritten, never added again
# total is now sum(sink.values()); output: 3 220
```

In Postgres this is a unique constraint on `event_id` plus `INSERT ... ON CONFLICT (event_id) DO NOTHING`.

> [!question] Predict before repairing  
> You deploy only the corrected consumer. Will Monday's 10,040 rows become 10,000 by tomorrow?

> [!check]- Answer & Why  
> **No.** Code changes what happens to records it processes from now on. The extra 40 rows are stored data, and nothing rereads or deletes them.
>
> In Postgres the deployment would not even work yet. `ON CONFLICT (event_id)` requires a unique constraint, and Postgres refuses to create one while duplicates exist. Repair comes before the constraint.

**5. Repair by replay.** Build a clean copy of Monday beside the live table, check it, then exchange the bad slice for the good one in one transaction.

```mermaid
flowchart TD
  A["Stop the live consumer"] --> B["Confirm Monday's records<br/>are still in the topic"]
  B --> C["Replay them into a staging table<br/>using a separate consumer group"]
  C --> D{"Staging matches<br/>the source?"}
  D -- "no" --> E["Keep live data unchanged<br/>and investigate"]
  D -- "yes" --> F["One transaction:<br/>delete Monday, insert staging"]
  F --> G["Add unique constraint,<br/>start corrected consumer"]
  G --> H["Rebuild totals made from Monday"]
```

The separate consumer group has its own saved offsets, so replaying does not move the live consumer's position. Replay a slightly wider offset range than Monday, because late events can sit after midnight, then filter on `event_time`.

```sql
CREATE TABLE payments_stage (LIKE payments_raw);
ALTER TABLE payments_stage ADD PRIMARY KEY (event_id);
-- the repair consumer now fills payments_stage, ignoring conflicts

-- audit: expect 10,000 rows and the same sum as the checkout database
SELECT count(*), sum(amount) FROM payments_stage
WHERE event_time >= '2026-12-21 00:00+00'
  AND event_time <  '2026-12-22 00:00+00';

BEGIN;                          -- readers never see a half-empty Monday
DELETE FROM payments_raw
WHERE event_time >= '2026-12-21 00:00+00'
  AND event_time <  '2026-12-22 00:00+00';
INSERT INTO payments_raw
SELECT * FROM payments_stage
WHERE event_time >= '2026-12-21 00:00+00'
  AND event_time <  '2026-12-22 00:00+00';
COMMIT;

ALTER TABLE payments_raw ADD UNIQUE (event_id);
```

Then delete and recompute Monday's rows in `shop_minute_totals` from the repaired table, also in one transaction. Data computed from bad data is also bad.

**6. Verify.** Rerun the three-stage count: 10,000 everywhere. Compare sums too. Then run the repair again on a test copy; the numbers must not change.

#### Fault B: loss

**Signature and location.** On Tuesday the checkout database and topic each have 10,000 IDs, but `payments_raw` has **9,988**. The 12 missing records are consecutive: partition 1, offsets 5200 to 5211, next to a restart. A newly released consumer version had swapped the order of its two steps.

**Reproduction.** The log is the same as before; only the order changes.

```python
def run(sink, start, crash_at=None):
    committed = start
    for offset in range(start, len(log)):
        committed = offset + 1                # step 1: save offset
        if offset == crash_at:
            return committed                  # dies before step 2
        event_id, amount = log[offset]
        sink[event_id] = amount               # step 2: write
    return committed

sink = {}
saved = run(sink, 0, crash_at=1)
run(sink, saved)
print(len(sink), sum(sink.values()))          # prints: 2 170
```

**Fix.** Write first, save the offset second, and keep the keyed write. A crash now causes a repeat, which the sink ignores, instead of a gap.

**Repair.** The saved offset is already past the missing records, so the consumer will never return to them by itself. First confirm they still exist, since Kafka deletes records older than its retention limit:

```bash
kafka-get-offsets.sh --bootstrap-server localhost:9092 \
  --topic payments --time earliest
# relevant output line:  payments:1:1200
```

The oldest retained offset, 1200, is below 5200, so the records are available. With the consumer stopped, move its position back:

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group payments-sink --topic payments:1 \
  --reset-offsets --to-offset 5200 --execute
```

Restart the corrected consumer. It rereads everything from 5200 onward. Replaying directly into the live table is safe here **only because** the write is now idempotent and this consumer sends nothing to the outside world. Recompute the affected totals and verify 10,000 IDs.

#### Fault C: hot partition

**Signature.** **Consumer lag** (records written but not yet processed) climbs on one partition while the others stay near zero. A flash sale has made the shop `mega` very busy. Each partition's consumer handles 400 records per second.

| Partition | Arriving per second | Lag change per second |
| --- | --- | --- |
| 0 (includes `mega`) | 920 | $920 - 400 = +520$ |
| 1 | 40 | none, stays at 0 |
| 2 | 40 | none, stays at 0 |

After 10 minutes, partition 0 has $520 \times 600 = 312{,}000$ unprocessed records. A fourth consumer would sit idle, because there are only three partitions to hand out.

**Reproduction.** One second of traffic shows both the fault and the proposed fix.

```python
from collections import Counter
events = ["mega"]*880 + ["a"]*40 + ["b"]*40 + ["c"]*40
home = {"mega": 0, "a": 0, "b": 1, "c": 2}    # partition for each key

def load(salted):
    counts = Counter()
    for n, shop in enumerate(events):         # n stands for a stable event number
        p = n % 3 if (salted and shop == "mega") else home[shop]
        counts[p] += 1
    return [counts[p] for p in range(3)]

print(load(False))    # [920, 40, 40]
print(load(True))     # [334, 333, 333]
```

**Fix.** Split `mega` into three sub-keys (**salting**) and send salt 0, 1 and 2 to partitions 0, 1 and 2. Choosing partitions directly avoids two salts colliding on one. The salt comes from a stable event number, so a retried event goes to the same place.

Totals now need two stages. Each partition produces a partial sum keyed by `(shop_id, salt, window_start)`, and a second step adds the three. Without `salt` in that key, the three partial results would overwrite one another, creating a new loss bug.

**Repair.** Nothing stored is wrong; results are delayed. Salting also does not move records already in partition 0. Its spare capacity is $400 - 334 = 66$ per second, so the backlog drains in $312{,}000 / 66 \approx 4{,}727$ seconds, about 79 minutes. Check that retention will not delete unread records before then. Verify that lag returns to zero and totals reconcile.

Salting gives up one processing order for all of `mega`'s events. A sum does not care about order; an "apply these status changes in sequence" job would.

#### Fault D: stalled watermark

**Signature.** New window results stop, yet lag is about zero and no error appears. Open windows pile up in memory.

A **watermark** is the job's statement that it has probably seen everything up to a certain event time. Here it is the smallest of each partition's newest event time, minus a 10-second allowance. A window fires when the watermark reaches its end.

Shop `c` closed at 12:00:20, and partition 2 has received nothing since. Partitions 0 and 1 are already past 12:01:30.

```python
def watermark(latest, idle=frozenset(), bound=10):
    return min(t for p, t in latest.items() if p not in idle) - bound

latest = {0: 95, 1: 92, 2: 20}       # seconds after 12:00:00
print(watermark(latest))             # 10  -> window [0, 60) stays open
print(watermark(latest, idle={2}))   # 82  -> window [0, 60) can fire
```

**Fix.** After a chosen quiet period on the processing clock, say 30 seconds, mark the partition **idle** and leave it out of the minimum. It rejoins when data returns. If every partition is idle, hold the watermark where it is.

**Repair.** The waiting windows are still held in state, so they fire once the watermark moves. No replay is needed if that state is intact.

A quiet partition might only be delayed, for example by a network outage. Its events would then arrive late. Send them to a side output, recompute their windows from the retained events, and replace the old totals by `(shop_id, window_start)`.

#### The general pattern

| Failure signature | First suspect | Test that separates it | Cause fix | Data repair |
| --- | --- | --- | --- | --- |
| Rows exceed distinct IDs | Repeat plus blind write | First stage with repeats | Keyed, idempotent write | Rebuild affected slice |
| Source IDs missing in sink | Offset saved before write | Are the IDs in the topic? | Write, then save offset | Rewind and replay |
| One partition's lag climbs | Hot key | Count records per key | Salt, then two-stage totals | Drain the backlog |
| Lag near zero, watermark frozen | Quiet partition | Newest event time per partition | Exclude idle partitions | Fire or recompute windows |

A signature names a **suspect**, not a proven cause. The reconciliation and the reproduction provide the proof.

### Faded Example

A different sink: a **micro-batch** job (one that processes small groups of records) appends to an Iceberg table. It reads one partition. The code below is simplified Python, not a real library's interface.

> [!question] Complete the missing steps
>
> 
>
```python
table.append(batch.rows)            # commit 1: the data
save_progress(batch.end_offset)     # commit 2: progress, stored elsewhere
```
>
> Three batches of 100 records each should give offsets 0 to 299. The job crashed between the two commits of the third batch, restarted, and finished. The table has 400 rows and 300 distinct IDs. `end_offset` means the next offset to read, so it is 300 after the third batch.
>
> 1. **Signature and cause:** ______
> 2. **Fix.** Fill the blank:
>
> 
>
```python
last = table.current_summary().get("end_offset", 0)
if batch.end_offset > last:
    table.append(batch.rows, summary={"end_offset": ______})
```
>
> 3. Why is putting progress in the summary safer than a separate file? ______
> 4. **Repair:** what happens to the extra 100 rows, and what must your repair commit preserve? ______

> [!check]- Answer & Why
>
> 1. **Duplicates.** The data became visible but progress did not, so the restart appended the third batch again.
> 2. **`batch.end_offset`.** The data and the record of how far it reaches now travel together.
> 3. An Iceberg commit publishes one new snapshot atomically. Data and progress either both appear or both do not, leaving no crash point between them.
> 4. The new check **does not remove them**. Stop the writer, build the corrected rows for the affected range (rows 200 to 299, once each), audit them, and replace the bad range in one commit. That commit must **carry `end_offset = 300`**. If the current summary has no progress value, this code reads 0 and appends old batches again. Any maintenance commit, such as compaction, raises the same concern.
>
> **Verify:** 300 rows, 300 distinct IDs, progress 300, and rerunning batch three changes nothing.
>
> **Limit of this fix:** it assumes a rerun produces the same batch boundaries. If a rerun could return offsets 200 to 349, the check would pass and repeat 200 to 299. You would also need to filter out rows with offsets below `last`. With several partitions, store a position for each.

### Boundary Conditions & Failure Modes

Replay reproduces correct output only if the conditions around it hold.

| Condition that breaks repair | Why it breaks | What to do |
| --- | --- | --- |
| Input has expired | You cannot replay deleted records. | Use another retained copy, such as raw files or the source database. If none exists, record the gap. |
| Topic is compacted | Older values for a key may be gone, so history cannot be rebuilt. | Use a full event history. |
| Record never reached the topic | Replaying the topic cannot create it. | Recover from the source; fix the publishing step. |
| Processing has outside effects | Replay can send emails or payments again. | Disable them during replay, or have the receiver reject a repeated stable ID. |
| Logic uses "now" or today's prices | Old events get new answers. | Take time from the event and join to the version valid then. |
| New code cannot read old records | Replay fails or misreads fields. | Test old record formats and supply field defaults. |
| Live writer runs during the swap | It can add or overwrite rows mid-repair. | Stop it, or enforce an ownership check such as a fencing token. |
| Replay competes with live traffic | Lag grows while you repair. | Limit how much replay runs at once. |

Two signatures also need a second look:

- **Duplicates:** if they already exist in the topic, look at the producer. If stored rows are clean but a report's numbers are inflated, look for join fan-out (one row matching several rows).
- **Frozen watermark:** a quiet partition with zero lag differs from a stuck consumer with growing lag. Marking the second one idle would turn its waiting records into late data.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: four faults in a transit pipeline  
> Fare taps go to topic `taps` (4 partitions, key = `station_id`), then to a Postgres table and to 5-minute station totals. The source database is correct, and all needed records are retained.
>
> For each incident, state the **signature and cause**, the **cause fix**, the **data repair** and **one verification**. Calculate where asked.
>
> **I.** The source and topic have 50,000 IDs. The table has 50,060 rows and 50,000 IDs. Partition 1, offsets 8000 to 8059, appears twice around a restart. The consumer does:
>
> 
>
```python
db.insert(batch)
consumer.commit()
```
>
> **II.** On another day, the source and topic have 61,000 IDs and the table has 60,975. Partition 3, offsets 12400 to 12424, is absent. That day's consumer did:
>
> 
>
```python
consumer.commit()
db.upsert(batch)
```
>
> **III.** During a concert, only partition 2 falls behind. Each partition consumer handles 500 per second. One station sends 700 per second, and other stations add 100 per second to **each** partition. How large is the lag after 10 minutes? If you split the busy station four ways, one per partition, how long does the backlog take to drain at the same traffic?
>
> **IV.** At 01:20, no new totals are appearing and lag is zero. Newest event times are P0 = 00:31:40, P1 = 01:20:05, P2 = 01:20:00, P3 = 01:20:10. The allowance is 30 seconds. What is the watermark now, and after excluding P0? Which is the latest window that can then fire?

> [!check]- Answer & Why  
> **I. Duplicates.** The crash fell after the insert and before the offset save, and a repeated insert adds a row. **Fix:** write keyed by `tap_id`, keeping write-then-commit. **Repair:** stop the consumer, replay the affected slice into a keyed staging table, audit it, swap it in one transaction, add the unique constraint, then start the new consumer and rebuild affected totals. Adding the constraint first fails because of the existing repeats. **Verify:** 50,000 rows and IDs, with sums matching the source.
>
> **II. Loss.** The offset was saved before the data, so a crash left a gap the consumer skips. **Fix:** upsert first, commit second. **Repair:** stop the consumer, reset partition 3 to offset 12400, replay, and rebuild affected totals. The keyed sink makes rereading later records harmless. **Verify:** all 61,000 IDs present.
>
> **III. Hot partition.** Partition 2 receives $700 + 100 = 800$ per second, so lag grows $800 - 500 = 300$ per second, reaching $300 \times 600 = 180{,}000$. **Fix:** four salts, partial totals keyed with the salt, then a combining step. Each partition receives $700/4 + 100 = 275$. **Repair:** drain at $500 - 275 = 225$ per second, taking $180{,}000 / 225 = 800$ seconds, about 13 minutes. Old records stay in partition 2. **Verify:** lag reaches zero and combined totals match the source.
>
> **IV. Stalled watermark.** Now: $00{:}31{:}40 - 30\text{ s} = 00{:}31{:}10$. P0 is quiet and holds back the minimum. Without it, the minimum is P2's 01:20:00, giving **01:19:30**. The window [01:10, 01:15) can fire; [01:15, 01:20) cannot until the watermark reaches 01:20:00. **Fix:** idle-partition exclusion. **Repair:** let held windows fire; recompute any window that later receives late P0 data. **Verify:** expected windows appear and their totals reconcile.

> [!question] Transfer: loyalty points  
> An app saves an order to its database and then publishes it to a topic. A consumer runs `balance = balance + points` and sends a phone notification.
>
> Today you find that (a) some saved orders never reached the topic and (b) some balances were credited twice. The bug has existed for 10 days. The topic keeps 7 days. The order database keeps all history.
>
> Explain both causes, the fixes, and a safe repair. Why is "rewind the consumer and replay" wrong here?

> [!check]- Answer & Why  
> **Causes.** (a) is a dual write: the app can fail after saving and before publishing. (b) is a repeated delivery meeting an additive update, which gives a different result each time it runs.
>
> **Fixes.** Save the order and an outbox row in one transaction, and publish from that record. In the consumer, insert the order ID into a processed-ID table and update the balance **in the same transaction**; skip the update if the ID already exists.
>
> **Why rewinding fails.** The topic lacks the never-published orders and the oldest 3 days of the bug period. Under the old logic it adds points again, and it resends notifications. Even with a new, empty processed-ID table, already credited orders would look unprocessed.
>
> **Safe repair.**
>
> 1. Stop the consumer and record the order-database cutoff you are rebuilding to.
> 2. Recompute balances from the full order and points-spending history into staging, using the points rule valid at each order's time. This assumes spending and adjustments are also retained; orders alone cannot give a current balance.
> 3. Audit, then swap the balances **and** fill the processed-ID table with every order counted, in one transaction.
> 4. Send no notifications from the rebuild.
> 5. Resume. A later delivery of a counted order is now ignored; orders after the cutoff are processed once.
>
> Verify balances against the source history, and replay a test event twice. Notifications already sent cannot be unsent, and points already spent may need a business correction.

### Retention Anchors

**Decision triggers**

- Rows exceed IDs → find the first stage with repeats.
- IDs are missing → check whether they reached the log, then check the order of write and offset save.
- One partition lags → count by key before adding consumers.
- Output stops with no lag → inspect each partition's newest event time.

**Invariants (statements that must stay true)**

- Save an offset only after its effect is safely stored, or save both atomically.
- Processing the same event again must not change the stored result.
- A repair is complete only when the bad data **and everything derived from it** pass the original check.
- Before replaying, confirm retained input, controlled side effects and a single controlled writer.

**Common traps**

| Trap | Correction |
| --- | --- |
| "The report removes duplicates, so it is fixed." | Fix where the repeat takes effect, then repair stored data. |
| "The code is fixed, so the data is fixed." | Old output changes only when you repair it. |
| "Every fault needs replay." | A backlog may only need draining; held windows may only need to fire. |
| "More consumers will solve lag." | They do not split one partition's work within a consumer group. |
| "Replay is harmless." | It depends on idempotent writes and blocked outside effects. |

**One line to remember:** *signature, locate, reproduce, fix, repair, verify.*
