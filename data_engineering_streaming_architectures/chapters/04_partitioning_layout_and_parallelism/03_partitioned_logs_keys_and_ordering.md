## Partitioned Logs: Keys and Ordering

### Advance Organizer

You already know Kafka as a durable log with one partition. A producer appends records, each record gets an offset, and a consumer keeps its own reading position.

Two other ideas return here:

- **Hashing and modulo:** `hash(key) mod N` turns a key into a repeatable bucket number from `0` to `N-1`.
- **Event design:** each event has an identity, an event time, and a grain (what one record stands for).

**The problem.** Suppose producers send 25,000 records per second and one reader can process 10,000 per second. The backlog grows by 15,000 records every second. Splitting the data into three logs, each with its own reader, raises capacity to 30,000 per second, provided the records spread fairly evenly.

**The price** is that you no longer have one line of records in one order. This unit is about exactly which order survives.

Three terms are new:

- A **topic partition** is one of several separate append-only logs that together make up a topic. Each has its own offsets, starting at 0.
- A **key** is a label the producer attaches to a record, such as `order-7`. Unlike a primary key, many records may share it.
- **Key-to-partition routing** is the rule that turns a key into a partition number.

A **broker**, used below, is a Kafka server that stores these logs.

> [!question] Entry Prediction  
> A topic is split into 3 partitions. One producer sends, in this order:
>
> - **A:** key `order-7`, "created"
> - **B:** key `order-5`, "created"
> - **C:** key `order-7`, "paid"
>
> 1. Must every reader see A before B?
> 2. Must every reader see A before C?
> 3. If you later add a fourth partition, will new `order-7` records still go to the same place?
>
> Write down yes or no, with one reason each.

> [!check]- Answer & Why
>
> 1. **No.** The two keys can land in different logs, and nothing orders one log against another.
> 2. **Yes**, if the partition count stays fixed and producer retries cannot reorder writes. Both conditions are explained below.
> 3. **Not necessarily.** The partition number depends on the count of partitions, so changing the count can change the answer.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a worked trace

A food-delivery app writes order events to a topic with 3 partitions. To trace it by hand, use a **teaching hash**: the hash of `order-N` is just `N`. Real Kafka clients use a scrambling hash, which you will run later.

For each record, do three things:

1. Hash the key, so that equal keys produce equal numbers.
2. Take the result `mod 3`, so the number names one of partitions 0, 1, or 2.
3. Append to the end of that partition, which gives the record that log's next offset.

| Send order | Record | Hash | `mod 3` | Lands at |
| --- | --- | --- | --- | --- |
| e1 | order-7 created | 7 | 1 | P1, offset 0 |
| e2 | order-5 created | 5 | 2 | P2, offset 0 |
| e3 | order-4 created | 4 | 1 | P1, offset 1 |
| e4 | order-7 paid | 7 | 1 | P1, offset 2 |
| e5 | order-9 created | 9 | 0 | P0, offset 0 |
| e6 | order-5 cancelled | 5 | 2 | P2, offset 1 |

#### Representational: the same trace as a picture

```mermaid
flowchart LR
    P["Producer sends<br/>e1 to e6 in order"] --> R{"hash(key) mod 3"}
    R -->|"order-9"| P0["Partition 0<br/>offset 0: e5"]
    R -->|"order-7 and order-4"| P1["Partition 1<br/>offset 0: e1<br/>offset 1: e3<br/>offset 2: e4"]
    R -->|"order-5"| P2["Partition 2<br/>offset 0: e2<br/>offset 1: e6"]
```

Now ask which pairs every reader must see in send order.

| Pair | Same partition? | Guaranteed? | Why |
| --- | --- | --- | --- |
| e1, e4 | Yes (P1) | Yes | Same key, so same log |
| e1, e3 | Yes (P1) | Yes | Different keys that happen to **collide** |
| e1, e2 | No | No | Two separate logs |
| e5, e6 | No | No | Two separate logs, even though e5 was sent first |

The e1/e3 row matters. The order is real, but it comes from a coincidence of placement. Do not build business logic on two different keys sharing a partition.

#### Faded: you finish the trace

> [!question] Faded Example  
> A parcel topic has 3 partitions. The teaching hash of `parcel-N` is `N`. One producer sends:
>
> - f1: parcel-10 picked up
> - f2: parcel-11 picked up
> - f3: parcel-14 picked up
> - f4: parcel-10 delivered
> - f5: parcel-12 picked up
> - f6: parcel-11 delivered
>
> Partition 1 is done for you: `[f1, f4]`, because `10 mod 3 = 1`.
>
> 1. Write the contents of partitions 0 and 2, in offset order.
> 2. Which of these pairs have a guaranteed order: (f2, f3), (f1, f2), (f3, f6), (f1, f5)?

> [!check]- Answer & Why  
> **Contents:** P0 = `[f5]` (`12 mod 3 = 0`). P2 = `[f2, f3, f6]`, since `11 mod 3 = 2` and `14 mod 3 = 2`.
>
> **Guaranteed:** (f2, f3) and (f3, f6). Each pair shares partition 2, although the keys differ.
>
> **Not guaranteed:** (f1, f2) and (f1, f5). Each pair is split across two logs. Being sent earlier does not help.

#### Abstract: the invariant

For a key $k$, hash function $h$, and $N$ partitions:

$$
\text{partition}(k) = h(k) \bmod N
$$

Ordering then has two levels:

1. **In the log:** two records in the same partition have a fixed order, given by their offsets. A consumer receives that partition's records in offset order. Records in different partitions have no order defined by Kafka.
2. **Compared with your send order:** offsets match the order you sent if one producer sent both records and its retries cannot reorder them.

This is **per-partition ordering**. Per-key ordering follows from it only while every record with that key goes to the same partition.

---

### First-Principles Mechanism & Misconceptions

#### Why the order stops at the partition edge

Each partition is its own append-only log. Appending to partition 1 does not wait for partition 2, which is what lets them work in parallel. No shared counter numbers records across the topic. A consumer reading several partitions keeps one position for each, and may receive their records mixed in different ways.

> [!question] Predict: misconception 1  
> "Kafka preserves order across a whole topic." Using the first trace, could a consumer receive e6 (order-5 cancelled) **before** e1 (order-7 created)?

> [!check]- Answer & Why  
> **Refuted: yes, it could.** Both of these are legal receive sequences:
>
> - `e1, e2, e3, e4, e5, e6`
> - `e5, e2, e6, e1, e3, e4`
>
> In both, P1 appears as `e1, e3, e4` and P2 as `e2, e6`. Only the mixing differs.
>
> **Repair:** replace "the topic is ordered" with "each partition is ordered". If two events must stay in order, give them the same key. If *all* events must be in one order, use one partition and accept the throughput limit of one log and one reader.

#### Why adding partitions can move keys

The hash of a key stays the same, but the divisor in `mod N` changes. Here is growth from 3 to 4 partitions.

> [!question] Predict: misconception 2  
> "Adding partitions leaves every existing key's routing unchanged." With the teaching hash, where does a new `order-7 shipped` record go when `N = 4`? Where are the older `order-7` records?

> [!check]- Answer & Why  
> **Refuted.** `7 mod 4 = 3`, so the new record goes to partition 3. The "created" and "paid" records stay in partition 1. Kafka's documentation says that adding partitions can change where hashed data goes, and that Kafka will not attempt to automatically redistribute data. [kafka.apache.org](https://kafka.apache.org/25/operations/basic-kafka-operations/)

| Key | Hash | `mod 3` | `mod 4` | Moved? |
| --- | --- | --- | --- | --- |
| order-4 | 4 | 1 | 0 | Yes |
| order-5 | 5 | 2 | 1 | Yes |
| order-7 | 7 | 1 | 3 | Yes |
| order-9 | 9 | 0 | 1 | Yes |
| order-12 | 12 | 0 | 0 | No |

So some keys move and some do not. The harm appears when partition 1 has a backlog of 10,000 records and the new partition 3 is empty. A reader can process "shipped" at once, before it reaches "paid".

**Repair options:**

- Choose the partition count with room for growth when you create the topic.
- For live readers only: pause producers, let readers finish all existing records, add partitions, then resume. A later replay from the start still sees each moved key split across two logs.
- To keep replay correct too: pause producers, copy the old topic into a new, larger one (each old partition in offset order, keeping keys), then switch producers to the new topic. This works if the old topic's count never changed.

#### Why retries can reorder writes

A producer sends records in bundles called **batches**. To go faster, it can send the next batch before the previous one is acknowledged. Such unanswered batches are **in flight**.

```mermaid
sequenceDiagram
    participant Pr as Producer with idempotence off
    participant B as Broker holding partition 1
    Pr->>B: Batch A, order-7 paid
    Pr->>B: Batch B, order-7 shipped
    Note over B: A fails to be written
    Note over B: B is appended at offset 40
    B-->>Pr: Error for A
    Pr->>B: Retry A
    Note over B: A is appended at offset 41
```

The partition is still perfectly ordered by offset. It simply records "shipped" before "paid".

**Producer idempotence** is a setting that lets the broker recognise a producer's own retries. A resend does not add a second copy, and a later batch is not accepted ahead of an earlier missing one.

- Without it, more than one in-flight request risks reordering when retries are enabled. Limiting in-flight requests to one also preserves order, at a cost in speed. [kafka-options-explorer.conduktor.io](https://kafka-options-explorer.conduktor.io/config/max-in-flight-requests-per-connection/)
- With it, the Java client preserves order with up to 5 in-flight requests. [kafka-options-explorer.conduktor.io](https://kafka-options-explorer.conduktor.io/config/max-in-flight-requests-per-connection/)
- The Java client has had it on by default since Kafka 3.0, but conflicting settings turn it off unless you enabled it explicitly. [kafka-options-explorer.conduktor.io](https://kafka-options-explorer.conduktor.io/config/enable-idempotence/)[kafka.apache.org](https://kafka.apache.org/36/configuration/producer-configs)
- Clients built on the `librdkafka` library, including Python's `confluent-kafka`, leave it off by default.

Set `enable.idempotence=true` yourself. The protection covers the client's automatic retries. If your application code calls send again, that is a new write, appended at the end.

#### The hash function is part of the contract

"Same key, same partition" needs the same key **bytes**, the same **hash function**, and the same **N**. Client libraries can differ: the Java client uses a hash called Murmur2, while librdkafka by default uses CRC32. A Java service and a Python service can therefore send `order-7` to different partitions. Configure them to match (in `librdkafka`, `partitioner=murmur2_random` matches Java). [hackernoon](https://hackernoon.com/a-critical-detail-about-kafka-partitioners)

> [!question] Predict, then run  
> This script uses CRC32, a real hash. Before running it: which results from the hand trace must still hold at 3 partitions, and which may differ?
>
> 
>
```python
import zlib

events = [
    ("order-7", "created"), ("order-5", "created"),
    ("order-4", "created"), ("order-7", "paid"),
    ("order-9", "created"), ("order-5", "cancelled"),
]

for n in (3, 4):
    logs = [[] for _ in range(n)]
    for key, what in events:
        logs[zlib.crc32(key.encode()) % n].append(f"{key}:{what}")
    print(f"--- {n} partitions ---")
    for p, log in enumerate(logs):
        print(p, log)
```

> [!check]- Answer & Why
>
> 
>
```text
--- 3 partitions ---
0 ['order-9:created']
1 ['order-5:created', 'order-5:cancelled']
2 ['order-7:created', 'order-4:created', 'order-7:paid']
--- 4 partitions ---
0 ['order-4:created']
1 ['order-9:created']
2 ['order-7:created', 'order-5:created', 'order-7:paid', 'order-5:cancelled']
3 []
```
>
> **Still holds:** all records for one key share a partition and keep their send order.
>
> **Differs:** the partition numbers, and which keys collide. At 4 partitions, `order-7` stays put while the other three keys move. Partition 3 is empty, so hashing does not promise an even spread.
>
> The 4-partition output shows routing everything with `N = 4` from the start. Growing a live topic would leave old records where they were.

#### Optional: try it on a local broker

These commands assume Kafka 4.2 or later at `localhost:9092`.

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3

# Type lines such as  order-7:created  then press Ctrl+D
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders \
  --reader-property parse.key=true --reader-property key.separator=:

# Press Ctrl+C to stop
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders \
  --from-beginning --formatter-property print.partition=true \
  --formatter-property print.offset=true --formatter-property print.key=true
```

Older releases use `--property` in place of these two newer flag names. Predict that equal keys share a partition. Do not expect the CRC32 numbers, because this tool uses the Java client. [kafka.apache.org](https://kafka.apache.org/42/getting-started/upgrade)

---

### Contrasting Cases

The same order events, keyed in different ways:

| Design | Key | Guaranteed order | Not guaranteed | When it fits |
| --- | --- | --- | --- | --- |
| A | `order_id` | Events of one order | Across orders | Tracking each order's status |
| B | `customer_id` | Events of one customer, across orders | Across customers | A rule spans orders, such as a spending limit |
| C (**non-example**) | unique `event_id` | No per-order guarantee | "created" versus "paid" | Order does not matter |
| D | no key | No per-order guarantee | Related events may split | Independent records, such as isolated page views |
| E | any key, 1 partition | The whole log | Nothing within the log | Low volume that needs one total order |

Design C is the trap: every record has a key, yet the key groups nothing. **Choose the key that names the smallest thing whose events must stay in order.**

**One more contrast: append order is not event-time order.** A payment service records "paid" at 10:00:00, and a warehouse service records "shipped" at 10:00:01. Both use key `order-7`. If the payment request is delayed on the network, the partition can hold "shipped" first. The log orders appends, not the moments events happened. Producer idempotence does not coordinate two separate producers.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain the chain from "these two events share a key" to "readers receive them in the order I sent them". Name what can break each link.

> [!check]- Answer & Why
>
> 1. **Same key leads to the same partition** because routing is `hash(key bytes) mod N`. It breaks if `N` changes, the key bytes differ, or producers use different hash functions.
> 2. **Same partition, sent in order, leads to matching offsets.** It breaks with unsafe retries, an application resend, or separate producers racing each other.
> 3. **Offsets set the receive order** within a partition. Your application can still lose that order if it hands those records to parallel workers that finish at different times.

> [!question] 2. Discrimination  
> A topic has 2 partitions. The teaching hash of `sensor-N` is `N`. One idempotent producer sends: g1 (sensor-1), g2 (sensor-2), g3 (sensor-3), g4 (sensor-4), g5 (sensor-1).
>
> Write each partition's contents. Then say which are guaranteed: g1 before g5; g2 before g3; g3 before g5; g4 before g5.

> [!check]- Answer & Why  
> P0 = `[g2, g4]` and P1 = `[g1, g3, g5]`.
>
> - g1 before g5: **guaranteed**, same key.
> - g2 before g3: **not guaranteed**, different partitions.
> - g3 before g5: **guaranteed**, because the two keys share partition 1. Changing `N` could remove this.
> - g4 before g5: **not guaranteed**, different partitions.

> [!question] 3. Debugging  
> In one partition you find `order-7 shipped` at offset 41 and `order-7 paid` at offset 42. The business never ships before payment. Give three possible causes and say what you would check for each.

> [!check]- Answer & Why
>
> - **Automatic retry reordering:** one producer sent both, idempotence was off, and several requests were in flight. Check its settings and error logs.
> - **Two producers racing:** different services wrote the two events. Check which service sent each, and compare their event times, allowing for clock skew.
> - **Application resend:** your code saw a failure or timeout for "paid" and sent it again later. Check application logs, and look for an earlier copy with the same stable event ID.
>
> Adding partitions does not explain this by itself, because it never rearranges records within a partition.

> [!question] 4. Novel transfer  
> A compacted topic `user-settings` has 3 partitions. Key `user-7` (teaching hash 7) was last written as `theme=light`. The topic grows to 4 partitions, and `theme=dark` is written. Compaction runs. A new service rebuilds its table by reading from the beginning. What theme can it end with, and why?

> [!check]- Answer & Why  
> **Either one.** `light` sits in partition 1 (`7 mod 3`), and `dark` sits in partition 3 (`7 mod 4`).
>
> Compaction works separately on each partition, so `light` is still the newest value for `user-7` *in partition 1* and survives. The rebuild may read partition 3 first and partition 1 second, leaving the stale `light`.
>
> Fixes include rebuilding a new topic from the authoritative database, or storing a per-user version number and ignoring older versions when applying records. The version check must be in place in the reader, since Kafka will not compare partitions for you.

> [!question] 5. Spiral link  
> (a) A key hashes to 29. Which partition does it use with 5 partitions, and with 6? (b) Is the record at offset 5 in partition 0 older than the record at offset 9 in partition 1? (c) To resume after a crash, what reading positions must a consumer of a 3-partition topic have saved?

> [!check]- Answer & Why  
> (a) `29 mod 5 = 4` and `29 mod 6 = 5`. The hash is unchanged, but the divisor is not.
>
> (b) **You cannot tell from offsets.** Each partition counts separately, so offsets from different logs are not comparable.
>
> (c) Three positions, one per partition, because each log advances independently.

---

### Retention Anchors

**Primitives**

- **Topic partition:** an independent append-only log with its own offsets.
- **Routing:** `hash(key) mod N`.
- **Per-partition ordering:** order is defined inside one log, not across logs.

**Causal edges**

- Same key bytes + same hash + same `N` → same partition.
- Same partition + one producer + retry-safe settings → offsets follow send order.
- Changed `N` → some keys move, old records stay → one key's history splits.
- Unsafe retry → a later batch can be appended ahead of an earlier one.

**Refuted misconceptions**

- ~~Kafka orders a whole topic.~~ It orders each partition.
- ~~Adding partitions leaves routing unchanged.~~ Existing keys can move.

**One question to ask of any pipeline:** *Which events must be seen in order, and are they guaranteed to share a partition for as long as their history matters?*
