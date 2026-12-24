## Kafka Transactions: Atomic Consume-Transform-Produce

### Advance Organizer

A **consume-transform-produce** processor reads records from one Kafka topic, computes something, and writes the results to other topics. Examples include turning orders into invoices and shipping requests.

Two refreshers:

- **Durable, idempotent producing:** replicated acknowledgements protect a written record, and producer sequence numbers stop a network retry from appending it twice.
- **Effectively-once sinks:** if results and "how far I've read" commit together, a crash cannot save one without the other.

The open problem is that a processor writes **several records to several partitions** and then records its progress. A crash between any two of these writes leaves half the work done, and redoing it duplicates that half. The idempotent producer does not help, because a restarted program redoing its work is not a network retry.

**This unit's tool** is a Kafka transaction, which makes the output records and the input progress succeed or fail as one.

> [!question] Entry Prediction  
> A processor reads 2 orders and appends 2 invoices inside a Kafka transaction. It crashes before committing. It restarts, redoes both orders, and commits.
>
> A downstream **Java consumer with default settings** reads the invoice topic. How many invoice records does it receive: 0, 2, or 4? Write down your answer and your reason.

> [!check]- Answer & Why  
> **4.** The first two invoices were already appended to the log, and aborting does not erase them. The Java consumer's default setting returns them anyway.
>
> A consumer set to `read_committed` receives 2. If you predicted 2 for the default consumer, this unit repairs exactly that model.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one batch, four places to write

The processor reads offsets 40 and 41 (orders A and B) from partition 0 of `orders`. It is a member of consumer group `fulfil`. It must change:

1. `invoices` partition 0: append two invoices.
2. `shipments` partition 1: append two shipping requests.
3. The group's committed offset for `orders-0`: move from 40 to **42**, the next record to read.

Item 3 is also a Kafka write. <br>Kafka stores committed offsets as records in an internal topic called `__consumer_offsets`. Saving progress is therefore **one more append to one more partition**, so it can join the same transaction.

A **broker** is a Kafka server. One broker acts as the **transaction coordinator**: it keeps track of which partitions a transaction has touched and records whether it committed or aborted.

#### Worked Example 1: the commit path

Call this transaction T1.

| Step | `invoices-0` | `shipments-1` | Group offset | Default Java reader sees | `read_committed` reader sees | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 0. Start | empty from 7 | empty from 3 | 40 | nothing | nothing | No work yet |
| 1. Begin, write outputs | A@7, B@8 | A@3, B@4 | 40 | 4 records | nothing | Records are in the log, but no decision exists |
| 2. Send offset 42 | same | same | 40 (42 pending) | 4 records | nothing | Progress is tied to T1's fate |
| 3. Commit | marker@9 | marker@5 | **42** | 4 records | **4 records** | One decision releases everything |

`A@7` means "the record for order A, at offset 7". A **marker** is a small control record saying COMMIT or ABORT. It takes up an offset but is never handed to your code.

#### Worked Example 2: crash, abort, redo

Now the processor crashes after step 2. When it restarts, Kafka aborts T1. The redo runs as T2.

| Step | `invoices-0` | Group offset | Default Java reader has seen | `read_committed` reader has seen |
| --- | --- | --- | --- | --- |
| T1 writes, then crash | A@7, B@8 | 40 | A, B | nothing |
| T1 aborted | ABORT@9 | 40 (pending 42 discarded) | A, B | nothing |
| T2 writes | A@10, B@11 | 40 (42 pending) | A, B, A, B | nothing |
| T2 commits | COMMIT@12 | **42** | A, B, A, B | **A, B** |

The same pattern happens in `shipments-1`. The group offset stayed at 40 after the abort, which is **why** the restarted processor redid the batch. Aborted output stayed hidden from `read_committed` readers, which is **why** the redo caused no visible duplicate for them.

#### Representational: who talks to whom

```mermaid
sequenceDiagram
    participant P as Processor
    participant C as Transaction coordinator
    participant O as Output partitions
    participant G as Group offsets partition
    participant R as read_committed reader
    P->>C: init_transactions with transactional.id
    P->>O: append invoices and shipments
    O->>C: these partitions are in the transaction
    P->>G: append next offset 42 as pending
    Note over O,R: Reader is held before the open records
    P->>C: commit_transaction
    C->>C: record the COMMIT decision in the transaction log
    C->>O: write COMMIT markers
    C->>G: write COMMIT marker
    Note over O,R: Records are released to the reader
```

#### Abstract: the invariant

> For one Kafka transaction, all of its output records **and** its input offsets are committed, or none of them count. A `read_committed` reader returns a transactional record only after its transaction has committed.

Three ideas make up this rule:

- **Multi-partition transaction:** one commit-or-abort decision covering writes to many partitions.
- **Offsets inside the transaction:** input progress is one of those writes.
- **Read-committed consumer:** a reader that respects the decision.

### First-Principles Mechanism & Misconceptions

#### Why one decision can cover many partitions

Kafka cannot append to several partitions at the same instant. It separates **writing data** from **deciding whether the data counts**.

1. Data is appended first, tagged with the producer's identity.
2. The coordinator records one decision in its replicated transaction log. This is the point of no return.
3. It then writes markers into every participating partition. If the coordinator fails partway, its replacement reads the decision and finishes the job.

You have seen this before. In a write-ahead log, changes are logged first and a commit record decides whether recovery keeps them.

#### The code

This uses the Python client `confluent-kafka`. `make_invoice` and `make_shipment` stand for your transformation functions.

```python
from confluent_kafka import Consumer, Producer

producer = Producer({
    "bootstrap.servers": "localhost:9092",
    "transactional.id": "fulfil-worker-1",   # stable name for this worker
})
consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "fulfil",
    "enable.auto.commit": False,             # progress goes in the transaction
    "isolation.level": "read_committed",
    "auto.offset.reset": "earliest",         # start point for a brand-new group
})
consumer.subscribe(["orders"])
producer.init_transactions()                 # resolves this name's old work

while True:
    batch = consumer.consume(num_messages=100, timeout=1.0)
    if not batch:
        continue
    producer.begin_transaction()
    try:
        for msg in batch:
            if msg.error():
                raise RuntimeError(msg.error())
            producer.produce("invoices", key=msg.key(), value=make_invoice(msg.value()))
            producer.produce("shipments", key=msg.key(), value=make_shipment(msg.value()))
        producer.send_offsets_to_transaction(
            consumer.position(consumer.assignment()),   # next offsets to read
            consumer.consumer_group_metadata(),         # proves group membership
        )
        producer.commit_transaction()
    except Exception:
        producer.abort_transaction()
        raise   # exit; a restarted worker resumes from committed offsets
```

The `raise` matters. Your consumer's in-memory **reader position** has already moved past the batch, even though the **committed offset** has not.

#### Crashes, timeouts, and old copies

- **Restart:** `init_transactions()` with the same `transactional.id` resolves the earlier transaction. An undecided one is aborted. A decided one is finished.
- **No restart:** the coordinator aborts an open transaction after `transaction.timeout.ms`, 60 seconds by default. [axonops](https://axonops.com/docs/data-platforms/kafka/architecture/transactions/)
- **An old copy wakes up:** suppose a frozen worker resumes after its replacement has started. Each `init_transactions()` raises a generation number for that name, so Kafka rejects the old worker. This rejection is called **fencing**. Two live workers must not share a name.

#### What `read_committed` does while a transaction is open

In each partition, the reader stops at the first record belonging to a still-open transaction. This stopping point is called the Last Stable Offset (LSO). Everything after it waits, even records that were not written in any transaction. Once the transaction is decided, the reader moves on and filters out the aborted records. [kafka.apache.org](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

So a crashed processor can stall downstream readers until restart or timeout. Offsets your code receives will also have gaps, because markers and aborted records occupy offsets. [kafka.apache.org](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

#### Faded Example: the crash-point matrix

> [!question] Complete rows 3 to 5  
> Same batch, invoices only. In each case the worker restarts and finishes all work. For rows 2 to 5, assume both invoices reached the log before the crash.
>
| Crash point | Old transaction | Offset after recovery | Batch redone? | Copies of each invoice: `read_uncommitted` / `read_committed` |
| --- | --- | --- | --- | --- |
| 1. Before `begin_transaction` | none | 40 | yes | 1 / 1 |
| 2. Before sending offsets | aborted | 40 | yes | 2 / 1 |
| 3. Offsets sent, before commit call | ? | ? | ? | ? |
| 4. Coordinator recorded COMMIT, call not yet returned | ? | ? | ? | ? |
| 5. After commit returned | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Row | Old transaction | Offset | Redone? | Copies |
| --- | --- | --- | --- | --- |
| 3 | aborted | 40 | yes | 2 / 1 |
| 4 | committed | 42 | no | 1 / 1 |
| 5 | committed | 42 | no | 1 / 1 |
>
> **Row 3:** sending offsets does not commit them. No decision was recorded, so they are discarded along with the outputs.
>
> **Row 4:** the program never heard the answer (timeout ambiguity), but the decision exists, so Kafka finishes writing the markers. The restarted worker does not need to guess: it reads offset 42 and moves on.

#### Misconception 1: "Consumers hide aborted records by default"

**Predict:** you run these two commands on the Worked Example 2 topic. Do they print the same number of invoices?

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic invoices --from-beginning

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic invoices --from-beginning --isolation-level read_committed
```

**Refute:** no. The model predicts 4 from the first and 2 from the second.

**Repair:** the default **depends on the client library**.

- The Apache Kafka Java consumer defaults to `read_uncommitted`, which returns open and aborted records. [docs.streamnative.io](https://docs.streamnative.io/docs/optimize-kafka-durability)
- Clients built on `librdkafka`, a C library that includes the Python client above, default to `read_committed`. [docs.streamnative.io](https://docs.streamnative.io/docs/optimize-kafka-durability)

Set `isolation.level` explicitly on every consumer of transactional data. Then the behavior does not depend on which library someone chose. In this unit, "default consumer" means the Java one.

#### Misconception 2: "Kafka transactions make my Postgres write exactly-once"

**Predict:** inside the Kafka transaction, your loop also runs `INSERT INTO invoices ...` in Postgres and commits it. The worker crashes before `commit_transaction()`. How many Postgres rows exist after the redo?

**Refute:** **two per order**, assuming nothing in the table prevents it. Kafka aborts its own records and keeps the offset at 40. It cannot undo a Postgres commit. The redo inserts again.

```mermaid
flowchart LR
    subgraph K[Covered by the Kafka transaction]
        O[Output topic records]
        F[Consumed offsets]
    end
    subgraph X[Outside the transaction]
        D[(Postgres rows)]
        A[Remote service calls]
    end
    P[Processor] --> O
    P --> F
    P -->|commits on its own| D
    P -->|happens immediately| A
```

**Repair:** protect the outside effect with its own mechanism. For Postgres, use an upsert on a business key, a processed-ID table, or offsets stored in the same Postgres transaction. For a remote service, send a stable event ID, if the service supports deduplicating by it.

#### Where the guarantee stops

- **One Kafka cluster.** A transaction cannot span two separate clusters.
- **Not one visible instant.** Markers reach partitions at slightly different moments. A reader may see an invoice before its matching shipment appears.
- **Not business deduplication.** If `orders` holds order A at two different offsets, both are processed, each exactly once.
- **Not free.** Each transaction adds coordinator requests and markers. Batching spreads that cost over more records, but long-open transactions make `read_committed` readers wait longer.
- **Durability still depends on replication settings.** Atomicity does not replace in-sync replica acknowledgement.

### Contrasting Cases

| Situation | Is a Kafka transaction enough? | Reason |
| --- | --- | --- |
| **Fits:** `orders` → `invoices` and `shipments`, readers use `read_committed` | Yes | Inputs, outputs, and progress are all in Kafka |
| **Fits:** `clicks` → running totals written to a Kafka changelog topic | Yes, for the written records and offsets | The changelog is a topic. After a failure, in-memory totals must also be rebuilt from committed data |
| **Partly fits:** `orders` → Kafka audit topic plus a confirmation email | Only for the audit record | A sent email cannot be aborted |
| **Does not fit:** `orders` → Postgres table only | No | Use the Postgres transaction to commit results and offsets |
| **Non-example:** idempotent producer, separate offset commit, no transaction | No | A crash after output but before the offset commit causes a redo that appends again |

### Exit Check (Unassisted Production)

Answer each question before opening its key.

> [!question] 1. Mechanism recall  
> From memory: what commits or aborts together in a consume-transform-produce transaction? What physically happens to output records on abort?

> [!check]- Answer & Why  
> The output records in all participating partitions and the consumed offsets share one decision.
>
> On abort, the records **stay in the log**, and ABORT markers are added. The pending offsets never become the group's committed offsets. Kafka's log is append-only, so abort changes how records are interpreted and does not delete them.

> [!question] 2. Discrimination  
> One partition contains:
>
| Offset | Content |
| --- | --- |
| 0 | `a`, written by transaction T1 (still open) |
| 1 | `b`, not transactional |
| 2 | `c`, written by transaction T2 |
| 3 | ABORT marker for T2 |
| 4 | `d`, not transactional |
>
> (i) What does each isolation level return now? (ii) What does each return in total after T1 commits?

> [!check]- Answer & Why  
> **(i)** `read_uncommitted`: `a, b, c, d`. `read_committed`: **nothing**. The open transaction starts at offset 0, so that is the LSO, and it holds back even `b` and `d`.
>
> **(ii)** A COMMIT marker for T1 lands at offset 5. `read_uncommitted` has returned `a, b, c, d`. `read_committed` returns `a, b, d`. It drops `c` because T2 aborted, and neither reader returns the markers.

> [!question] 3. Novel transfer  
> A colleague's sensor-conversion worker replaces `raise` with `continue` after `abort_transaction()`. One batch (offsets 100 to 149) fails. The next batch (150 to 199) succeeds. What appears in the output for `read_committed` readers, and how would you fix it?

> [!check]- Answer & Why  
> Results for offsets 100 to 149 are **missing**.
>
> The abort discarded the outputs and pending offsets, but did not move the consumer's reader position back. The consumer continued at 150. The next successful transaction committed offset 200, which tells Kafka that everything before 200 is done.
>
> **Fix:** exit and restart, or `seek` (move the reader position) each assigned partition back to its committed offset before continuing. The transaction keeps outputs and offsets consistent, but your code must still choose what to read next.

> [!question] 4. Spiral link  
> A pipeline reads Kafka and writes balances to Postgres by **adding** each payment amount. A teammate proposes a Kafka transaction to stop double-adding.
>
> (i) Explain why it fails. (ii) Give a design that works. (iii) What plays the role of the write-ahead log's commit record in Kafka and in your design?

> [!check]- Answer & Why  
> **(i)** The Postgres commit is independent of the Kafka decision. A crash between them leaves the balance changed while Kafka's offset has not advanced. The redo adds again, and addition is not idempotent.
>
> **(ii)** In one Postgres transaction, update the balance and store the next offset for that topic partition. On restart or partition assignment, seek to the stored offset. Alternatively, insert each stable payment ID into a processed-ID table in that same transaction, and add the amount only if the ID is new.
>
> **(iii)** In Kafka, it is the coordinator's recorded COMMIT decision, later reflected by markers. In the Postgres design, it is the commit record in Postgres's write-ahead log. In both, one durable decision must cover the result and the progress, so both must live where that decision has authority.

### Retention Anchors

**Primitives**

- A multi-partition transaction has one decision for many appends.
- Consumed offsets are Kafka writes, so they can join the transaction.
- `read_committed` returns committed and non-transactional records, up to the first open transaction in each partition.

**Causal edges**

- Abort → offsets stay put → batch must be reread → aborted copies remain in the log.
- Crash mid-transaction → restart or timeout resolves it → `read_committed` readers can move again.
- Abort without restart or `seek` → reader position skips the batch → data loss.

**Refuted misconceptions**

- "Aborted records are hidden by default." This depends on the client. The Java default shows them, and `librdkafka`-based defaults hide them.
- "Kafka transactions cover my database or email." They cover Kafka writes and Kafka offsets only.
