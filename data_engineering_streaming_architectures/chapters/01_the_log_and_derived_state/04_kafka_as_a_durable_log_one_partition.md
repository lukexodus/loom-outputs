## Kafka as a Durable Log (One Partition)

### Advance Organizer

**Where you are:** Chapter 1, The Log and Derived State. You have modeled a log on paper, and now you meet a real system that stores one.

**What you bring:**

- **ch01.it01:** An append-only log adds new records only at the end, and each record keeps a numbered position called its offset.
- **ch00.it08:** A timeout does not tell you whether the work happened, so retrying can produce a duplicate.

**Problem solved:** One program produces orders. Billing, shipping, and reporting all need them, each at its own speed, and any of them may crash. Kafka stores one shared log that each can read and re-read independently, for as long as the records are kept.

> [!question] Entry Prediction  
> A log holds five records, `A B C D E`, at offsets 0 to 4. A billing program reads all five and saves its progress. Nothing has expired. Predict:
>
> 1. A new shipping program asks to start from the oldest record. What does it get?
> 2. Billing restarts from its saved progress. What does it get?
> 3. How many of the five records are still stored?

> [!check]- Answer & Why
>
> 1. Shipping gets `A B C D E`.
> 2. Billing gets nothing until a new record arrives, because its saved progress is past `E`.
> 3. All five.
>
> Reading copies a record to the reader and leaves the log unchanged. What differs between programs is where each one starts.

---

### Concrete-to-Abstract Model

#### The grounded case

Picture a shop. Its checkout program sends each order to a Kafka server.

| Kafka word | Plain meaning | In the shop |
| --- | --- | --- |
| **Broker** | The Kafka server process that stores records | The machine holding the orders |
| **Topic** | A named log | `orders` |
| **Partition** | One append-only log inside a topic. A topic can have several; this unit uses **exactly one** | The single order list |
| **Producer** | A program that appends records | Checkout |
| **Consumer** | A program that reads records | Billing, shipping |
| **Consumer group** | The name under which a reader's progress is saved | `billing`, `shipping` |

#### Two numbers that look alike

- The **reader position** is the offset the running consumer will read next. It lives in the program's memory and is lost in a crash.
- The **committed offset** is a saved copy of a position, stored by Kafka under the group name. It survives a restart.

To **commit** an offset means to save it. The saved number is the **next offset to read**. After finishing offsets 0, 1, and 2, you commit **3**.

```mermaid
flowchart LR
    P["Producer: checkout"] -->|append at end| L
    subgraph BR["Broker"]
        L["Topic orders, one partition<br/>0:A  1:B  2:C  3:D  4:E"]
        S["Committed offsets<br/>billing = 3<br/>shipping = 5"]
    end
    L -->|reads from 3| B["Consumer: billing"]
    L -->|waits at 5| H["Consumer: shipping"]
    B -->|commit| S
    H -->|commit| S
```

Here billing has two records left (`D`, `E`). Shipping is caught up. Neither affects the other.

#### Where does a consumer start?

```mermaid
flowchart TD
    A["Consumer starts"] --> Q1{"Committed offset<br/>saved for this group?"}
    Q1 -->|yes| Q2{"Is that offset still<br/>within the stored log?"}
    Q1 -->|no| F["Use the fallback setting<br/>auto.offset.reset"]
    Q2 -->|yes| R["Resume at committed offset"]
    Q2 -->|no| F
    F -->|earliest| E["Start at oldest stored record"]
    F -->|latest, the default| N["Start at the end, new records only"]
    F -->|none| X["Stop with an error"]
```

**Invariant:** reading and committing never change the stored records. They only determine **where a consumer reads from**. Removing records is a separate job, covered under retention below.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: produce, read, rewind

You need Docker. The expected outputs below follow Kafka's documented behavior; they were not executed while writing this unit.

**Step 0. Start a broker.** Wait a few seconds after the first command.

```bash
docker run -d --name kafka apache/kafka:4.3.1
K=/opt/kafka/bin
BS=localhost:9092
```

`K` is the folder of Kafka's tools, and `BS` is the broker's address.

**Step 1. Create a one-partition topic.**

```bash
docker exec kafka $K/kafka-topics.sh --bootstrap-server $BS \
  --create --topic orders --partitions 1 --replication-factor 1
```

*Why:* one partition means one sequence of offsets, so you can predict the exact order. One replica means one copy, which is enough for practice.

**Step 2. Produce five records.**

```bash
printf 'A\nB\nC\nD\nE\n' | docker exec -i kafka $K/kafka-console-producer.sh \
  --bootstrap-server $BS --topic orders
```

*Why:* each line becomes one record. They land at offsets 0 to 4.

**Step 3. Billing reads three records.**

```bash
docker exec kafka $K/kafka-console-consumer.sh --bootstrap-server $BS \
  --topic orders --group billing --from-beginning --max-messages 3 \
  --formatter-property print.offset=true
```

```plaintext
Offset:0	A
Offset:1	B
Offset:2	C
```

*Why:* `billing` has no saved offset yet, so `--from-beginning` selects the oldest record. On exit, the tool commits **3**. (Kafka 4.2 deprecated the older `--property` flag for these formatter settings in favor of `--formatter-property`.) [kafka.apache.org](https://kafka.apache.org/42/getting-started/upgrade/)

**Step 4. Inspect the saved progress.**

```bash
docker exec kafka $K/kafka-consumer-groups.sh --bootstrap-server $BS \
  --describe --group billing
```

The key columns:

```plaintext
CURRENT-OFFSET  LOG-END-OFFSET  LAG
3               5               2
```

`CURRENT-OFFSET` is the committed offset. `LOG-END-OFFSET` is the offset the next new record will get. `LAG` is your familiar backlog: $5 - 3 = 2$.

**Step 5. Run billing again.** Predict first: does `--from-beginning` bring back `A`?

```bash
docker exec kafka $K/kafka-console-consumer.sh --bootstrap-server $BS \
  --topic orders --group billing --from-beginning --timeout-ms 10000 \
  --formatter-property print.offset=true
```

```plaintext
Offset:3	D
Offset:4	E
```

*Why:* **no.** `--from-beginning` applies only when the group has no saved offset. The tool exits after 10 idle seconds and may print a timeout error on the way out. Billing's committed offset is now 5.

**Step 6. A new group reads.**

```bash
docker exec kafka $K/kafka-console-consumer.sh --bootstrap-server $BS \
  --topic orders --group shipping --from-beginning --max-messages 5
```

It prints `A B C D E`. *Why:* billing's reading removed nothing, and shipping has its own saved offset.

**Step 7. Rewind billing to offset 1.** Stop any running billing consumer first.

```bash
docker exec kafka $K/kafka-consumer-groups.sh --bootstrap-server $BS \
  --group billing --topic orders --reset-offsets --to-offset 1 --execute
```

Run the Step 5 command again. You get `B C D E`.

*Why:* rewinding edits only the saved number. This is **replay**. If billing only rebuilds derived state with deterministic, idempotent steps, replay is safe. If it sends an email per record, the emails go out again.

#### Faded practice: crash between work and commit

Billing adds each order's amount to a running total. The log holds offsets 0 to 7, and the committed offset is **4**.

The consumer adds offsets 4, 5, and 6 to the total. The total is saved to a database. The consumer then crashes **before committing**.

> [!question] Fill the blanks
>
> 1. After the crash, the committed offset is ____.
> 2. The restarted consumer first reads offset ____.
> 3. Offsets ____ are added to the total twice.
> 4. Now reverse the order. The consumer commits **7** first, adds only offset 4, then crashes. Offsets ____ are never added.
> 5. Which tool from earlier units repairs case 3?

> [!check]- Answer & Why
>
> 1. **4.** The new position existed only in memory.
> 2. **4.** A restart trusts the saved offset, not what the program had done.
> 3. **4, 5, 6.** The database kept their effect, but Kafka has no record that they were finished.
> 4. **5 and 6.** The saved offset claims they are done.
> 5. **Deduplication by stable event ID.** Save the processed ID and the new total in one database transaction. Atomicity then keeps them in agreement, and a repeated record is recognized and skipped.
>
> Committing **after** the work risks repeats. Committing **before** the work risks skips. Kafka's consumer commits automatically on a timer by default, so a real pipeline should control *when* it commits.

#### Retention: how records actually leave

**Retention** is the rule that removes old records from a topic, by age or by size. This unit assumes the default cleanup policy, `delete`.

Kafka stores a partition as several files called **segments**. It deletes whole segments, not individual messages. The one currently being written is the **active** segment. [developers.redhat.com](https://developers.redhat.com/articles/2026/09/16/why-your-kafka-topic-ignores-retentionms-and-how-fix-it)

| Setting | Meaning | Default |
| --- | --- | --- |
| `retention.ms` | Age limit | 7 days |
| `retention.bytes` | Size limit for the partition | -1, unlimited |
| `segment.bytes` | Size at which a new segment starts | 1 GiB |
| `segment.ms` | Age at which a new segment starts | 7 days [developers.redhat.com](https://developers.redhat.com/articles/2026/09/16/why-your-kafka-topic-ignores-retentionms-and-how-fix-it) |

For the age limit, a segment qualifies only when its newest record is older than `retention.ms`. A record can therefore stay **longer** than the limit. Deletion also happens in a periodic background check, not at the exact second. [developers.redhat.com](https://developers.redhat.com/articles/2026/09/16/why-your-kafka-topic-ignores-retentionms-and-how-fix-it)

**Worked trace.** `retention.ms` is 48 hours, and it is now Wednesday 12:00.

| Segment | Offsets | Newest record written | Age of newest | Result |
| --- | --- | --- | --- | --- |
| S0 | 0–2 | Mon 10:00 | 50 h | Deleted |
| S1 | 3–5 | Tue 09:00 | 27 h | Kept |
| S2 (active) | 6–7 | Wed 11:00 | 1 h | Kept |

```plaintext
before:  [0 1 2] [3 4 5] [6 7]     next new offset: 8
after:           [3 4 5] [6 7]     next new offset: 8
                  ^ log start offset is now 3
```

The **log start offset** is the oldest offset still stored. Surviving records are **not renumbered**. Offset 3 stays 3, even if it is itself older than 48 hours, because a newer record shares its segment.

> [!question] Fill the blanks: the slow consumer  
> Billing's committed offset was **1** when S0 was deleted. It now restarts.
>
> 1. With `auto.offset.reset=earliest`, it reads next from offset ____, and permanently misses offsets ____.
> 2. With `latest`, it reads next from offset ____, and skips offsets ____.
> 3. With `none`, it ____.

> [!check]- Answer & Why
>
> 1. From **3**, missing **1 and 2**. Those records no longer exist.
> 2. From **8**, skipping **1 to 7**. Offsets 1 and 2 are deleted. Offsets 3 to 7 still exist but are jumped over.
> 3. **Stops with an error.**
>
> Offset 1 is below the log start offset, so the saved bookmark points to nothing and the fallback rule applies. `latest` is the default, so this loss can easily go unnoticed. For a pipeline that must not lose data, `none` makes the problem visible.

#### Misconception repair

> [!warning] "The broker deletes a message once someone reads it."  
> **False.** In Step 6, shipping read all five records after billing had read them. A read changes the reader's position, and a commit saves it. Neither removes anything.

> [!warning] "Retention waits until every consumer has caught up."  
> **False.** In the trace above, S0 was deleted while billing still needed offsets 1 and 2. The age and size rules do not consult committed offsets.

#### Boundary conditions

- **One partition only.** The single ordered run of offsets used here is a property of one partition.
- **"Durable" has limits.** An acknowledged record is not necessarily fsynced to disk yet. With your single practice broker, a power failure could lose it. Production setups rely on copies on several brokers.
- **Saved offsets can expire too.** By default, Kafka discards a group's committed offsets after the group has been empty for 7 days. The next start then uses the fallback rule.

To clean up the practice broker: `docker rm -f kafka`

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Causal explanation  
> A teammate says: "Billing is two days behind, but that's fine. Kafka holds everything until billing has read it, and if billing restarts with `--from-beginning`, it starts over at the first order."
>
> Find both errors and explain the mechanism behind each.

> [!check]- Answer & Why  
> **Error 1:** Retention removes segments by age or size, whatever billing has read. If billing's next offset falls below the log start offset, those records are gone.
>
> **Error 2:** A group with a valid committed offset resumes there. `--from-beginning` is only a fallback for a group with no saved offset. To start over deliberately, reset the group's offset. Even then, you get only the oldest record **still stored**.

> [!question] 2. Novel application  
> A sensor topic keeps data for **6 hours**. Readings arrive at **100 per second**. The consumer handles **60 per second** and is fully caught up at hour 0.
>
> 1. How large is the backlog after 1 hour?
> 2. After how many hours can unread records first become old enough to delete?
> 3. A teammate raises retention to 24 hours. Is the problem fixed?
> 4. At hour 10 (retention still 6 hours), you raise processing to 150 per second. How long does draining the backlog take?

> [!check]- Answer & Why  
> **1.** The backlog grows by $100 - 60 = 40$ per second, so $40 \times 3600 = 144{,}000$ records.
>
> **2.** By time $t$, the consumer has processed $60t$ readings. At 100 arrivals per second, the reading it has now reached arrived at time $0.6t$. Its age is therefore $t - 0.6t = 0.4t$. Setting $0.4t = 6$ gives $t = 15$ **hours**. Beyond that, unread data is eligible for deletion. Actual removal may come later because of segments, but you must not rely on that delay.
>
> **3.** No. $0.4t = 24$ gives $t = 60$ hours. More retention only buys time while processing is slower than arrival.
>
> **4.** The backlog at hour 10 is $40 \times 36{,}000 = 1{,}440{,}000$. Spare capacity is $150 - 100 = 50$ per second. Drain time is $1{,}440{,}000 / 50 = 28{,}800$ seconds, or **8 hours**. No data is lost: the oldest unread reading is 4 hours old at hour 10, and it only gets younger once you process faster than readings arrive.

---

### Retention Anchors

**Core primitives**

- **Topic:** a named log. Producers append to it, and consumers read from it.
- **Committed offset:** a group's saved "read this next" number.
- **Retention:** removal of old segments by age or size.

**Causal edges**

- Read → position moves; the log is unchanged.
- Restart → resume from the committed offset, not from memory.
- Rewind the offset → replay the stored records.
- Commit after work → possible repeats. Commit before work → possible skips.
- Consumer slower than producer → backlog grows → unread records age → retention can delete them.

**Boundary conditions**

- You can replay only what is still stored.
- A missing or out-of-range offset triggers `auto.offset.reset`.
- `retention.ms` is neither an exact deletion time nor a promise to wait for readers.

**One-line model:** the log holds the records, each group holds a bookmark, and retention trims the old end without looking at the bookmarks.
