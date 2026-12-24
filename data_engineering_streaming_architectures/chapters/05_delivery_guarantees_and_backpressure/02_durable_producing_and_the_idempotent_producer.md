## Durable Producing and the Idempotent Producer

### Advance Organizer

You already know that a producer that retries after a lost acknowledgement gives **at-least-once** delivery: the record arrives, but it may arrive twice. This unit answers two separate questions about that write.

| Question | Problem | Tool |
| --- | --- | --- |
| When the broker says "got it", how many machines hold the record? | Loss | In-sync replica acknowledgement |
| When the producer resends, will the log hold a second copy? | Duplication | Producer sequence numbers |
| *Which* resends are caught? | False confidence | Deduplication scope |

Three refreshers:

- **Delivery guarantees:** at-most-once may lose a record, and at-least-once may repeat it.
- **Partitioned log:** a topic is split into partitions, and order is kept within each partition only.
- **Replication:** one replica (the leader) accepts writes, and followers copy them.

Two terms used throughout: a **broker** is one Kafka server, and a **batch** is a group of records for one partition sent in one go.

> [!question] Entry Prediction  
> A producer with duplicate protection turned on sends "pay $50". The broker stores it, but the acknowledgement is lost.
>
> 1. The producer library resends automatically. How many copies are in the log?
> 2. Later the program crashes, restarts, and sends "pay $50" again for the same payment. How many copies now?
>
> Write down two numbers before reading on.

> [!check]- Answer & Why  
> **One, then two.** The automatic resend carries the same identifying numbers as the original, so the broker recognizes it. The restarted program has a new identity, so the broker sees a new record. The broker never compares the text "pay $50".

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario, how many copies?

The topic `payments` has a **replication factor** of 3, meaning three copies in total. For partition 0, broker B1 is the leader, and B2 and B3 are followers.

The leader keeps a list of replicas that are currently keeping up with it. This list is the **in-sync replica set (ISR)**, and it includes the leader. A follower that stalls or falls too far behind for too long is removed, and it rejoins after catching up.

The producer setting `acks` says what the producer waits for:

| `acks` | Success is reported when | Risk |
| --- | --- | --- |
| `0` | The record is sent, with no reply awaited | Loss goes unnoticed |
| `1` | The leader has written it | Leader dies before followers copy it |
| `all` | Every replica **currently in the ISR** has it | Depends on how small the ISR is |

A second setting, `min.insync.replicas`, lives on the topic or broker. With `acks=all`, the leader **refuses the write** if the ISR is smaller than this number.

#### Step 2: Worked trace

Settings: replication factor 3, `acks=all`, `min.insync.replicas=2`.

| Step | What happens | ISR | Result | Why |
| --- | --- | --- | --- | --- |
| 1 | Send `pay-A` | B1, B2, B3 | Acknowledged, 3 copies | "All" means all three |
| 2 | B3 stalls and is removed, then send `pay-B` | B1, B2 | Acknowledged, 2 copies | 2 meets the minimum |
| 3 | B2 also stalls, then send `pay-C` | B1 | **Rejected** (`NotEnoughReplicas`) | 1 is below the minimum |
| 4 | B2 catches up, and the producer retries `pay-C` | B1, B2 | Acknowledged, 2 copies | The minimum is met again |

Step 3 is the point of the setting. The system chooses to **refuse a write** rather than accept one it cannot protect.

Now change only one setting to `min.insync.replicas=1`. At step 3, `pay-C` is acknowledged with one copy. If B1's disk then dies, `pay-C` is gone, even though the producer was told it succeeded.

#### Step 3: Worked trace, the lost acknowledgement

**Without sequence numbers:**

| Step | Producer | Leader's log |
| --- | --- | --- |
| 1 | Sends `pay-A` | Appends at offset 100 |
| 2 | Acknowledgement is lost, so it times out | `pay-A` |
| 3 | Resends `pay-A` | Appends again at offset 101 |
| Result | Sees one success | **Two copies** |

The leader had no way to tell a resend from a new payment of the same amount.

**With sequence numbers**, the producer gets a **producer ID** from the cluster when it starts. It then numbers its records 0, 1, 2, and so on, **separately for each partition**. A resend reuses the original number.

```mermaid
sequenceDiagram
    participant P as Producer ID 42
    participant L as Leader of partition 0
    P->>L: pay-A with seq 0
    Note over L: Append at offset 100 and remember ID 42, seq 0
    L--xP: Acknowledgement lost
    Note over P: Timeout, outcome unknown
    P->>L: Resend pay-A with seq 0
    Note over L: ID 42, seq 0 already stored, so do not append
    L-->>P: Acknowledge offset 100
```

The timeout is just as ambiguous to the producer as before. What changed is that resending has become **safe**.

#### Step 4: The abstract rules

> **Copy rule:** with `acks=all`, an acknowledged write was held by every current ISR member, and there were at least `min.insync.replicas` of them.
>
> **Sequence rule:** for each pair of (producer ID, partition), the leader appends the next expected number, acknowledges a recently seen number without appending, and rejects a gap.

---

### First-Principles Mechanism & Misconceptions

#### Why the sequence check works

The broker turns "append this record" into an **idempotent operation**: doing it twice leaves the same log as doing it once. It needs a stable ID for each attempt to do this, and (producer ID, sequence number) is that ID.

- **Why reject gaps?** Suppose seq 1 arrives but seq 0 failed. Accepting seq 1 would put records out of order. The broker rejects it, and the producer resends both in order.
- **Why at most 5 unacknowledged requests?** A request that is sent but not yet acknowledged is called **in flight**. The broker keeps only 5 batches per producer to check against, so idempotence requires that limit to be 5 or less. [kafka.apache.org](https://kafka.apache.org/40/configuration/producer-configs/)
- **Why does it survive failover?** The producer ID and sequence number are stored in the log with each batch. Followers copy them, so a new leader can rebuild the table of what it has seen. This table is derived state.

#### Boundary on "copies"

A replica "having" a record means it wrote the record to its log. By default Kafka does not wait for `fsync` before acknowledging. Protection comes mainly from having copies on **different machines**, so a power failure that hits all of them at once can still lose data.

#### Run it yourself

This toy broker models one partition. It is simplified: it remembers only the last number and treats every older one as a duplicate. Save it as `idem.py` and run `python3 idem.py`.

```python
def append(broker, producer_id, seq, value, check):
    last = broker["last_seq"].get(producer_id, -1)   # -1 means never seen
    if check and seq <= last:
        return "ack, duplicate skipped"
    if check and seq != last + 1:
        return "error, gap"
    broker["log"].append(value)
    broker["last_seq"][producer_id] = seq
    return "ack"

for check in (False, True):
    broker = {"log": [], "last_seq": {}}
    append(broker, 7, 0, "pay-A", check)   # this ack gets lost
    append(broker, 7, 0, "pay-A", check)   # library retry
    append(broker, 8, 0, "pay-A", check)   # restarted program resends
    print(check, broker["log"])
```

> [!question] Predict the two output lines before running it.

> [!check]- Answer & Why
>
> 
>
```
False ['pay-A', 'pay-A', 'pay-A']
True ['pay-A', 'pay-A']
```
>
> With checking on, the library retry (same ID 7, same seq 0) is skipped. The restarted program uses ID 8, which the broker has never seen, so seq 0 is new.

#### Misconception 1: "`acks=all` guarantees at least two copies"

> [!question] Predict  
> Replication factor 3, `acks=all`, all other settings default. Both followers have dropped out of the ISR. Is a new write rejected or acknowledged?

> [!check]- Answer & Why  
> **Acknowledged, with one copy.**
>
> **Refute:** "all" means all *current ISR members*, and here that is only the leader. The default `min.insync.replicas` is 1.  
> [netdata](https://www.netdata.cloud/guides/kafka/kafka-not-enough-replicas-exception/)  
> **Repair:** set `min.insync.replicas=2` with replication factor 3. `acks=all` chooses *whom to wait for*, and the minimum sets *how few is too few*.

Two boundaries apply. First, the minimum is not the number waited for: with three replicas in the ISR, `acks=all` waits for all three, even if the minimum is 2. Second, a minimum cannot create copies, because Kafka caps the effective value at the replica count. A topic with one replica has one copy. [mail-archive](https://mail-archive.com/jira@kafka.apache.org/msg257651.html)

Why not set the minimum to 3? Then losing any one replica stops all `acks=all` writes to that partition. With 3 replicas and a minimum of 2, you can lose one and keep writing with two copies.

#### Misconception 2: "The idempotent producer gives end-to-end exactly-once"

**End-to-end** means from the real-world action (one payment) to the final result (the customer charged once).

> [!question] Predict  
> Your program calls `send("pay-A")`. After a while the library reports a delivery failure. Your code catches the error and calls `send("pay-A")` again. Can the log hold two copies?

> [!check]- Answer & Why  
> **Yes.**
>
> **Refute:** a failure report does not prove that the record is absent. It may have been stored with only the acknowledgement lost. Your second `send` call is a *new record* to the library, so it gets a new sequence number.
>
> **Repair:** let the library do the retrying, within its time limit `delivery.timeout.ms` (2 minutes by default in the Java client). If your code must resend after that, carry a **stable event ID** such as `payment_id` in the record, so that later steps can deduplicate. [kafka.apache.org](https://kafka.apache.org/40/configuration/producer-configs/)

#### Deduplication scope

The **deduplication scope** is the boundary inside which a repeat is recognized. Here it is **one producer instance writing to one partition, repeating through the library's own retries**.

```mermaid
flowchart TD
    A["The same payment is sent again"] --> B{"Who repeated it?"}
    B -->|"Library retry, same producer"| C["Same ID and same seq: not appended"]
    B -->|"Your code calls send again"| D["Same ID but new seq: appended again"]
    B -->|"Restarted or second producer"| E["New ID: appended again"]
```

This unit covers the plain idempotent producer only. After a restart, it does not recognize anything your application resends.

#### Turning it on, and checking that it stays on

In the Apache Kafka 4.0 Java producer, idempotence is on by default and `acks` defaults to `all`. But if you set something incompatible, such as `acks=1`, without explicitly enabling idempotence, it is switched off. If you enable it explicitly, the conflict raises an error. [kafka.apache.org](https://kafka.apache.org/40/configuration/producer-configs/)

Python's `confluent-kafka` is built on a different library, librdkafka, where idempotence is off by default. State it explicitly in every client: [conduktor](https://www.conduktor.io/blog/librdkafka-vs-java-client.md)

```python
conf = {
    "bootstrap.servers": "localhost:9092",
    "enable.idempotence": True,
    "acks": "all",
}
```

The copy minimum is set on the topic, not in the producer. This command needs a cluster with at least 3 brokers:

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --create --topic payments \
  --partitions 3 --replication-factor 3 --config min.insync.replicas=2
```

#### Faded example

Settings: replication factor 3, `acks=all`, minimum 2, ISR = B1, B2, B3. The producer has ID 42.

| Step | Event | Outcome |
| --- | --- | --- |
| 1 | Send `pay-E` with seq 5 | B1 appends, B2 and B3 copy (given) |
| 2 | B1 crashes before the acknowledgement arrives | B2 becomes leader, ISR = B2, B3 (given) |
| 3 | B2 needs to know about seq 5 | **(a)** How does it know? |
| 4 | The library resends seq 5 to B2 | **(b)** What does B2 do? |
| 5 | Your own 1-second timer had also fired, and your code called `send("pay-E")` again | **(c)** What number, and what result? |

> [!question] Fill in (a), (b), and (c).

> [!check]- Answer & Why  
> **(a)** The producer ID and sequence number were stored in the batch, and B2 copied them along with the record.
>
> **(b)** B2 acknowledges without appending, because it already holds (42, seq 5). The ISR of 2 still meets the minimum.
>
> **(c)** It gets seq 6 and is appended, so the log holds `pay-E` twice. The broker did its job. The duplicate was created above the library, outside the scope.

---

### Contrasting Cases

All cases start with idempotence on.

| Case | Same ID and seq? | Outcome | Lesson |
| --- | --- | --- | --- |
| Acknowledgement lost, library retries | Yes | One copy in the log | Inside the scope |
| Code calls `send` again after an error | No, new seq | Possibly two copies | A new call is a new record |
| Program restarts and resends its input | No, new ID | Duplicates | A restart ends the scope |
| Two real $50 payments from one customer | No | Two copies, **correctly** | Equal content is not a duplicate |
| Consumer processes a record, then crashes before committing its offset | Not involved | One copy in the log, **processed twice** | Producer protection does not reach consumers |

**Non-example:** a producer with `acks=1` that retries is *not* idempotent, even if someone assumed the default was in effect. A lost acknowledgement can produce a duplicate, and a leader failure can lose an acknowledged record.

---

### Exit Check (Unassisted Production)

Answer from memory and write your reasoning before opening each key.

> [!question] 1. Mechanism recall  
> Trace a lost acknowledgement with and without sequence numbers. What does the broker compare, and why does it not compare record contents?

> [!check]- Answer & Why  
> Without numbers: append, acknowledgement lost, resend, second append. With numbers: append, acknowledgement lost, resend with the same (producer ID, sequence number) for that partition, recognized, acknowledged, not appended.
>
> Contents are not compared because two identical records can be two real events. The numbers identify a *send attempt's record*, not its business meaning.

> [!question] 2. Discrimination and debugging  
> A producer with `acks=all` receives `NotEnoughReplicas`. You run `kafka-topics.sh --describe` and see this (shortened):
>
> 
>
```
Partition: 0  Leader: 1  Replicas: 1,2,3  Isr: 1
```
>
> The topic minimum is 2. What is happening? A teammate proposes setting the minimum to 1. What would that trade away?

> [!check]- Answer & Why  
> Brokers 2 and 3 are replicas but are no longer in sync, so the ISR size of 1 is below the minimum of 2. The refusal is the safety setting working.
>
> Lowering the minimum restores writes by accepting acknowledgements backed by one copy. If broker 1's disk then fails, acknowledged records are lost. The better fix is to find out why brokers 2 and 3 fell out, for example a stopped process, a full disk, or a network problem.

> [!question] 3. Novel transfer  
> A nightly task reads a fixed file of 10,000 meter readings and produces them with idempotence on. It crashes after 6,000 are acknowledged. The orchestrator reruns the task from the start, and it succeeds. At least how many records are in the topic, and how would you let later steps cope?

> [!check]- Answer & Why  
> **At least 16,000**, including 6,000 or more duplicates. Any records that were stored but not yet acknowledged at the crash add to that. The rerun is a new producer with a new ID, so it is outside the deduplication scope.
>
> Give each reading a stable event ID derived from the input, such as meter ID plus reading timestamp. Later steps can then deduplicate, or upsert on that business key. A random ID generated during the run would fail, because the rerun would generate different ones. This setup does not pass a run-twice test at the topic itself.

> [!question] 4. Spiral link: partial failure and replication  
> After `delivery.timeout.ms` expires, what do you know about whether the record is in the log? And why would sequence protection fail after failover if only the leader held the sequence information?

> [!check]- Answer & Why  
> You **do not know**. It may be stored or absent. Idempotence makes the library's retries safe, but it does not remove timeout ambiguity once the library gives up.
>
> If only the old leader held the sequence information, the new leader would treat a resend as new and could append it twice. The information must travel with the replicated records.

---

### Retention Anchors

**Primitives**

- **ISR:** the replicas currently keeping up, including the leader.
- **`acks=all`:** wait for every current ISR member.
- **`min.insync.replicas`:** refuse `acks=all` writes when the ISR is smaller than this.
- **Sequence identity:** producer ID, partition, and sequence number.

**Causal edges**

- ISR shrinks below the minimum → write refused → availability is given up to protect copies.
- Acknowledgement lost → library resends the same number → broker skips the append.
- Restart or a new `send` call → new identity or number → possible duplicate.

**Refuted**

- "`acks=all` means at least two copies." It does so only with a minimum of at least 2 (and enough replicas).
- "Idempotent producer means exactly-once end to end." It covers one producer's internal retries, per partition, and nothing after that boundary.
