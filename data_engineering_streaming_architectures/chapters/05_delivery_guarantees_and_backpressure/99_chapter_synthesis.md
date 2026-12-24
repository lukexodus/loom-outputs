## Chapter 5 Synthesis: Delivery Guarantees and Backpressure

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DB["Service database"] -->|"business row + event row, one transaction"| OB["Outbox or CDC relay"]
    OB -->|"at-least-once publish"| PR["Producer"]
    PR -->|"acks=all + min.insync.replicas"| LOG["Kafka log"]
    PR -->|"library retry"| IDEM["Idempotent producer skips repeat"]
    IDEM --> LOG
    PR -->|"new send call or restart"| DUP["Possible duplicate at a new offset"]
    DUP --> LOG

    LOG --> ORD{"Commit and process order?"}
    ORD -->|"commit first"| LOSS["Loss"]
    ORD -->|"process first"| RE["Redelivery"]

    RE --> OUT{"Output destination?"}
    OUT -->|"Postgres"| SINK["One DB transaction: result + offset or event ID"]
    OUT -->|"Kafka"| TXN["Kafka transaction: outputs + offsets"]
    TXN -->|"abort without seek or restart"| LOSS
    TXN --> RC["read_committed readers see committed output"]

    LOG --> RATE{"Arrival rate above capacity?"}
    RATE -->|"yes"| LAG["Lag grows"]
    LAG --> FIX["Add capacity, slow the source, or shed"]
    LAG -->|"unread age exceeds retention"| LOSS
    FIX -->|"shed"| LOSS
```

### Side-by-Side Discrimination Table

| Contrast (A / B) | Use A when | Use B when | Failure mode if confused |
| --- | --- | --- | --- |
| **At-most-once** / **At-least-once** | Losing a record is acceptable and repeating it is not | Losing a record is unacceptable and repeats can be handled | Commit-first silently skips work; process-first double-counts in a non-idempotent sink |
| **Idempotent producer** / **Processed-ID table** | Stopping duplicates from the library's own retries | The same event can arrive at different offsets | Application resends pass the producer's check and are applied twice |
| **Saved offset** / **Processed-ID table** | The only repeats are rereads of the same log record | The source can publish one event more than once | An offset check accepts the second copy because its offset is new |
| **DB transaction** / **Kafka transaction** | Results and progress both live in Postgres | Outputs and consumed offsets both live in Kafka | Expecting either one to cover the other system |
| **`read_committed`** / **`read_uncommitted`** | Consumers must not act on aborted output | Seeing open or aborted records is acceptable | Aborted copies are processed as real events |
| **`acks=all` alone** / **with `min.insync.replicas=2`** (3 replicas) | Accepting writes matters more than keeping two copies | An acknowledged write must be on at least two replicas | With the ISR down to the leader, `acks=all` succeeds with one copy |
| **Polling outbox relay** / **CDC relay** | A simple query loop is enough | You want changes read from the WAL and can operate a connector | A "last position" poll skips late commits; a stalled CDC replication slot retains WAL and can fill the disk |
| **Backpressure** / **Load shedding** | Every record matters and the upstream stage can wait | Fresh results matter more than complete ones | Waiting makes results stale; shedding loses required data |
| **Bigger buffer** / **More capacity** | A burst is short and will drain afterward | Arrival rate stays above processing rate | A larger buffer only postpones overflow |

### Interleaved Practice Set

> [!question] 1. The twice-sent deposit  
> A balance is 1000. A producer's `send` of deposit event `E` (+500) times out, and the application calls `send` again. `E` lands at offsets 40 and 41.
>
> The consumer updates the balance and saves `next_offset` in one Postgres transaction. It crashes after processing offset 40, before committing to Kafka. On restart it reads progress from Postgres.
>
> What is the final balance, and what should change?

> [!check]- Answer & Why  
> **Final balance: 2000. Correct balance: 1500.**
>
> - The restart reads `next_offset = 41`, so offset 40 is correctly not reapplied.
> - Offset 41 is new to the log position check, but it carries the same business event.
> - The idempotent producer does not help: the second `send` call gets a new sequence number.
>
> **Fix:** give `E` a stable event ID. In one transaction, insert the ID into a table with a unique constraint, and add 500 only if the insert succeeds.

> [!question] 2. Falling lag, rising danger  
> One partition receives 1,000 records/s for 600 s, then 100 records/s. The consumer handles a steady 400 records/s, starting with no backlog. Retention is 10 minutes.
>
> Is the pipeline safe once lag starts falling? Would committing before processing help?

> [!check]- Answer & Why  
> **No to both.**
>
> At $t = 600$ s:
>
> - Lag is $(1000 - 400) \times 600 = 360{,}000$ records.
> - The consumer has reached records produced at $t = 240$ s, so the oldest unread record is **360 s** old.
>
> After the burst:
>
> - Lag falls at $400 - 100 = 300$ records/s.
> - The consumer is still reading burst records, covering only $400 / 1000 = 0.4$ s of production time per second. Unread age therefore **rises** by 0.6 s per second.
> - Age reaches 600 s at $t = 1000$ s, while lag is 240,000 and falling.
> - Without deletion, age would peak at 900 s at $t = 1500$ s.
>
> From $t = 1000$ s, records can be deleted before they are read. Actual deletion happens by log segment, so it may come later, but you cannot rely on that.
>
> Committing first does not recover expired input. Add capacity or extend retention before the deadline. More consumers help only if there are partitions for them to take, and this topic has one.

> [!question] 3. The abort that "did nothing"  
> A consume-transform-produce job reads offsets 100–149, writes outputs in a Kafka transaction, hits an error and aborts. It catches the exception and keeps polling. The next batch, 150–199, commits successfully.
>
> What happened to 100–149? What does a downstream reader see?

> [!check]- Answer & Why  
> **Offsets 100–149 are skipped.**
>
> - The abort discards the offset commit, but it does not rewind the consumer's in-memory position, which is already 150.
> - The next successful transaction commits offset 200, moving group progress past the failed batch.
> - A `read_committed` reader never receives the aborted outputs. A `read_uncommitted` reader does, so it sees partial results for a batch that never completed.
>
> **Fix:** after an abort, `seek` back to the last committed offsets or restart the consumer before polling again.

> [!question] 4. The cluster says no  
> An order service commits each order and its outbox row together. The relay publishes with `acks=all` to a topic with 3 replicas and `min.insync.replicas=2`. Two replica brokers for a partition fail.
>
> Can customers still place orders? Where does the backlog go? Can duplicates appear after recovery?

> [!check]- Answer & Why  
> **Orders still succeed** if the database is healthy, because placing one does not wait for Kafka.
>
> - The ISR is below 2, so writes to that partition are refused.
> - Unpublished rows accumulate in the outbox. The backlog is now in Postgres, so monitor row age and disk space.
> - The relay must not mark a row published without a successful acknowledgement.
> - To preserve per-key order, it must not publish later events for a key while an earlier one is still failing.
>
> **Duplicates remain possible:** the relay may publish, then crash before marking the row. Its restart sends the event again. Consumers need the stable event ID.

### Novel Transfer Challenge

> [!question] Vaccine refrigerators  
> 1,200 refrigerator sensors each send one reading every 10 s through clinic gateways into a single-partition Kafka topic with 6-hour retention. After a network outage, a gateway may re-upload readings it already sent.
>
> One consumer works sequentially with auto-commit enabled. For each reading it:
>
> 1. Adds 10 s to a Postgres excursion total if the temperature is out of range (database work: 5 ms per reading).
> 2. Sends an SMS for each out-of-range reading (a synchronous 2 s call).
>
> Normally 1% of readings are out of range. Totals must be exact and alerts must not be lost.
>
> Find the failures and redesign the pipeline.

> [!check]- Answer & Why  
> **Overload**
>
> - Arrival rate is $1200 / 10 = 120$ readings/s.
> - Average time per reading is $0.005 + 0.01 \times 2 = 0.025$ s, so capacity is 40 readings/s.
> - Lag grows by 80 readings/s.
> - Unread age grows at $1 - 40/120 = 2/3$ s per second, reaching 6 hours after **9 hours**. A higher excursion rate brings this much sooner.
>
> **Correctness**
>
> - Auto-commit is not tied to your transaction, so progress can get ahead of completed work.
> - Re-uploads put the same reading at new offsets and inflate totals.
> - SMS cannot be rolled back with Postgres.
>
> **Redesign**
>
> 1. Gateways publish with `acks=all` (3 replicas, `min.insync.replicas=2`) and discard local readings only after acknowledgement.
> 2. Use `(sensor_id, measured_at)` as the event ID, assuming the sensor produces one reading per timestamp and preserves both on re-upload.
> 3. In **one Postgres transaction**: insert the ID, and only if it is new, update the total and insert any alert into an outbox.
> 4. Disable auto-commit. Commit the Kafka offset after the database commit.
> 5. Send SMS from the outbox in separate workers, marking a row sent after the provider accepts it.
> 6. Keep processed IDs longer than the longest possible gateway re-upload or topic replay. The 6-hour topic retention alone does not set this limit.
>
> **Check capacity again**
>
> - The consumer can now handle about $1 / 0.005 = 200$ readings/s, above 120.
> - Alerts arrive at 1.2/s, but one SMS worker sends only 0.5/s. At least **3 concurrent workers** are needed (1.5/s), if the provider permits that rate.
> - In a widespread power failure, alerts could approach 120/s. One alert per excursion episode would reduce this greatly, but it changes the alerting rule and needs agreement from its owners.
>
> **Remaining limit:** a worker can crash after the provider accepts an SMS but before marking it sent. Use a provider idempotency key if available; otherwise accept a possible duplicate alert rather than risk losing one. Provider acceptance also does not prove the message reached a phone.
>
> A Kafka transaction would not solve this, because it covers neither the Postgres totals nor the SMS.
