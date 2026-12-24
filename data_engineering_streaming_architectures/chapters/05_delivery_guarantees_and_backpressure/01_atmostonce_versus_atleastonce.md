## At-Most-Once versus At-Least-Once

### Advance Organizer

**Where this fits:** Kafka log → consumer groups → **what happens to a record when a consumer dies** → safe producing (next unit).

**The problem:** a consumer has two jobs for every record. It must **do the work** and **record that the work is done**. These are two separate writes, often to two separate systems, and the process can die between them.

**Refreshers**

- A Kafka **partition** is an append-only log, and reading a record does not delete it.
- In a **consumer group**, a rebalance hands a partition to another member, which resumes from the committed offset.
- After a **timeout**, you cannot tell whether the requested work happened.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| **Sink** | Where results go. Here, a Postgres table |
| **Process** a record | Write its result to the sink, durably |
| **Position** | The next offset to read, held in the consumer's memory. Lost in a crash |
| **Committed offset** | The next offset to read, stored by Kafka. Survives a crash |
| **Poll** | The call that fetches the next records |

"Commit" now has two meanings. A **database commit** makes rows permanent. An **offset commit** tells Kafka "resume from here". Neither one triggers the other.

> [!question] Entry Prediction  
> A consumer reads order `C` at offset 2. It inserts `C` into a Postgres ledger, and the database commits. The consumer is killed **before** it commits offset 3.
>
> 1. After restart, how many copies of `C` are in the ledger?
> 2. Now swap the order: it commits offset 3 first and is killed before the insert. How many copies?

> [!check]- Answer & Why
>
> 1. **Two.** Kafka still says "resume at 2", so `C` is read and inserted again. Postgres kept the first copy.
> 2. **Zero.** Kafka says "resume at 3", so nobody reads `C` again for this group.
>
> Kafka only knows the number you committed. It does not inspect your database.

---

### Intuition to Formalism

#### Step 1: Concrete trace

The partition holds four orders. The consumer adds each one to a ledger with a plain `INSERT` into a table that has no unique key.

| Offset | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Order | A, $10 | B, $25 | C, $40 | D, $5 |

The correct total is $80. `A` and `B` are finished, so the committed offset is 2. The consumer dies once, while handling `C`.

| Moment | Commit first: committed / ledger | Process first: committed / ledger |
| --- | --- | --- |
| Before `C` | 2 / A B | 2 / A B |
| First step done | 3 / A B | 2 / A B C |
| **Crash** | memory gone | memory gone |
| Restart reads at | offset 3 | offset 2 |
| End state | 4 / A B D | 4 / A B C C D |
| Total | **$40** (C lost) | **$120** (C repeated) |

#### Step 2: The same crash as a picture

```mermaid
sequenceDiagram
    participant K as Kafka
    participant C as Consumer
    participant P as Postgres ledger
    Note over K: committed offset = 2
    K->>C: order C at offset 2
    C->>P: INSERT C and database commit
    P-->>C: done
    Note over C: CRASH before offset commit
    Note over K: committed offset is still 2
    Note over C: restart
    K->>C: order C at offset 2 again
    C->>P: INSERT C and database commit
    C->>K: commit offset 3
```

#### Step 3: The two names

- **At-most-once:** each log record takes effect zero or one times. It is never repeated, but it can be lost. You get this by **committing first, then processing**.
- **At-least-once:** each log record takes effect one or more times. It is not lost, but it can be repeated. You get this by **processing first, then committing**. The conditions for "not lost" are listed under Boundary Conditions.

#### Step 4: The crash-point matrix

A **crash-point matrix** is a table with one row per ordering and one column per place a crash can land. You fill in what the restart does. With two steps there are three places.

| Order | Crash before both steps | Crash **between** steps | Crash after both steps |
| --- | --- | --- | --- |
| Commit → Process | once ✅ | **lost** ❌ | once ✅ |
| Process → Commit | once ✅ | **repeated** ⚠️ | once ✅ |

Why are there no "during a step" columns? Each step here is **atomic**: it either happened or it did not. A crash during a step therefore lands in one of the neighboring columns.

#### Step 5: The invariant

Let $c$ be the committed offset. Let $s$ be the **sink position**: one past the last offset whose result is durably in the sink. At the moment of a crash:

$$
\text{lost} = \max(0,\; c - s) \qquad \text{repeated} = \max(0,\; s - c)
$$

Here $\max(0, x)$ means "$x$, or zero if $x$ is negative".

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" font-family="sans-serif" font-size="14" style="max-width:100%">  
<title>Committed offset c versus sink position s (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="150" y="50" width="70" height="40" /><rect x="220" y="50" width="70" height="40" /><rect x="290" y="50" width="70" height="40" stroke-width="3" stroke-dasharray="6 3" /><rect x="360" y="50" width="70" height="40" />  
<rect x="150" y="170" width="70" height="40" /><rect x="220" y="170" width="70" height="40" /><rect x="290" y="170" width="70" height="40" stroke-width="3" stroke-dasharray="6 3" /><rect x="360" y="170" width="70" height="40" />  
<path d="M360 28 L360 48 M355 40 L360 48 L365 40" /><path d="M290 112 L290 92 M285 100 L290 92 L295 100" />  
<path d="M290 148 L290 168 M285 160 L290 168 L295 160" /><path d="M360 232 L360 212 M355 220 L360 212 L365 220" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="185" y="75">0: A</text><text x="255" y="75">1: B</text><text x="325" y="75">2: C</text><text x="395" y="75">3: D</text>  
<text x="185" y="195">0: A</text><text x="255" y="195">1: B</text><text x="325" y="195">2: C</text><text x="395" y="195">3: D</text>  
<text x="360" y="22">c = 3</text><text x="290" y="128">s = 2</text>  
<text x="290" y="142">c = 2</text><text x="360" y="247">s = 3</text>  
</g>  
<g fill="currentColor">  
<text x="10" y="75">Commit first</text><text x="10" y="195">Process first</text>  
<text x="450" y="75">c &gt; s: C is lost</text><text x="450" y="195">s &gt; c: C repeats</text>  
</g>  
</svg>

**The rule:** commit-first keeps $c \ge s$, so a crash can only leave a gap that gets skipped. Process-first keeps $c \le s$, so a crash can only leave an overlap that gets redone.

---

### Faded Example: Batches

**Worked half.** One poll returns offsets 10 to 14. The consumer processes all five, then commits 15 once. It crashes after finishing offsets 10, 11 and 12.

1. Kafka's stored value is $c = 10$, because the batch commit never ran.
2. The sink holds results through offset 12, so $s = 13$.
3. Repeated $= s - c = 3$. Offsets 10, 11 and 12 run twice.
4. Offsets 13 and 14 run for the first time after restart.

> [!question] Your half  
> Use the same batch and the same crash (after three records are processed).
>
> 1. The consumer commits 15 **before** processing. Find $c$, $s$, and the number lost or repeated.
> 2. Back to process-first: what is the **largest** number of repeats a single crash can cause here, and where must it land?

> [!check]- Answer & Why
>
> 1. $c = 15$, $s = 13$, so $15 - 13 = 2$ records are lost (offsets 13 and 14). The restart begins at 15 and never looks back.
> 2. **Five.** The crash lands after offset 14 is in the sink but before the offset commit: $s = 15$, $c = 10$. A bigger batch between commits means a bigger possible redo.

---

### First-Principles Mechanism and Misconceptions

#### Why no ordering closes the gap here

The offset lives in Kafka and the ledger lives in Postgres. In this design, no single atomic step covers both. There is always an instant when one has changed and the other has not. Reordering the steps does not remove that instant. It only chooses **which error** a crash there produces.

#### Run it yourself

This simulation crashes once, between the two steps, at a chosen offset.

```python
LOG = ["A", "B", "C", "D"]

def run(order, crash_offset):
    kafka = {"committed": 0}      # survives a crash
    sink = []                     # survives a crash
    offset = 0                    # memory only
    crash_pending = True

    def do(step):
        if step == "commit":
            kafka["committed"] = offset + 1
        else:
            sink.append(LOG[offset])

    while offset < len(LOG):
        do(order[0])
        if crash_pending and offset == crash_offset:
            crash_pending = False
            offset = kafka["committed"]   # restart here
            continue
        do(order[1])
        offset += 1
    return sink

print(run(["commit", "process"], 2))
print(run(["process", "commit"], 2))
```

> [!question] Predict both lines before running

> [!check]- Answer & Why  
> `['A', 'B', 'D']` then `['A', 'B', 'C', 'C', 'D']`.
>
> The only difference is which value `kafka["committed"]` holds when memory is wiped.

#### Misconception 1: "Auto-commit guarantees every message is processed"

**Auto-commit** is a client setting that commits offsets for you on a schedule.

> [!question] Predict  
> A Python consumer uses `confluent-kafka` with default commit settings. A database write takes 30 seconds, and the process dies at second 20. Is the record read again?

> [!check]- Answer & Why  
> **Possibly not.** The default commit interval is a few seconds, so an offset commit has very likely already covered this unfinished record.

**Refute.** Auto-commit does not know whether your work succeeded, and its exact behavior depends on the client library.

- `confluent-kafka` is built on a library called librdkafka. By default it marks the offset as ready to commit just before handing the message to your code. The next timed commit sends it, finished or not. [github](https://github.com/confluentinc/librdkafka/wiki/Consumer-offset-management)
- The Java client can give at-least-once with auto-commit, but only if you finish everything from one poll before polling again or closing. Handing records to a background thread and polling on can break this. [kafka.apache.org](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

**Repair.** Turn auto-commit off and commit after the durable write.

```python
consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "ledger-writer",
    "enable.auto.commit": False,
})
consumer.subscribe(["orders"])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        raise RuntimeError(msg.error())
    write_to_postgres(msg)   # returns only after database commit
    consumer.commit(message=msg, asynchronous=False)
```

`write_to_postgres` stands for your own function. A committed offset means "**everything** before this is done". If you catch a failed write, carry on, and commit a later record, the failed one is skipped.

#### Misconception 2: "Duplicates are rare enough to ignore"

> [!question] Predict  
> A consumer commits once per 500 records. It is killed abruptly 4 times a day, at a random point in a batch. Roughly how many repeats in 30 days?

> [!check]- Answer & Why  
> A random crash point repeats about half a batch, or 250 records.
>
> $$
> 250 \times 4 \times 30 = 30{,}000
> $$
>
> This assumes crashes are spread evenly across the batch.

**Refute.** Crashes are not the only trigger. A rebalance moves a partition to a member that starts at the committed offset. A consumer that goes too long between polls is removed from the group so another can take over. The slow consumer may still finish its write, and the new owner writes it again. [kafka.apache.org](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

**Repair.** Keep at-least-once and make the write **idempotent**, using a unique key on a stable event ID.

```sql
-- ledger has PRIMARY KEY (order_id)
INSERT INTO ledger (order_id, amount)
VALUES ('C', 40)
ON CONFLICT (order_id) DO NOTHING;
```

The second delivery of `C` now changes nothing, so the total stays $80. This repair does not work for commit-first: a unique key can reject an extra copy, but it cannot create a record that never arrives.

#### Boundary conditions

At-least-once means "not lost" **only if all of these hold**:

| Condition | How it breaks |
| --- | --- |
| The record was **durably written** by the producer | It never safely reached the log, so there is nothing to redeliver. The next unit covers this |
| The record is **still retained** when you return | Retention deleted it during a long outage. The client then follows its reset setting, and librdkafka's default jumps to the newest records |
| The sink write is **durable before** the offset commit | "Processed" only meant "held in memory" |
| You **never commit past** unfinished work | A skipped failure or an early background commit [docs](https://docs.rs/crate/ruststream-rdkafka/0.5.0/source/src/topic.rs) |

The matrix also assumes that processing is one atomic write. If it is two separate database commits, add a crash point between them.

At-most-once limits only the **consumer's** repeats. If a producer retry put the same order into the log twice, those are two records, and both can take effect.

---

### Contrasting Cases

| Case | Design | Verdict | Why |
| --- | --- | --- | --- |
| Live "visitors right now" gauge | Commit, then update | **At-most-once**, a reasonable choice | A missed reading is soon replaced, while old readings replayed could mislead |
| Payment ledger | Write with unique key, then commit | **At-least-once**, correct table | Loss is unacceptable and repeats are harmless |
| **Non-example:** looks like process-first | Append to a Python list, commit, write the list to Postgres later | **Not at-least-once** | The list is memory. $c$ runs ahead of $s$ |

The non-example is the trap to watch for. Source code can show "handle, then commit" while the durable work happens afterwards. The Kafka Java documentation describes this batching risk: commit only after the database insert. [kafka.apache.org](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

---

### Exit Check (Unassisted Production)

Close the material above and write your answers first.

> [!question] 1. Mechanism recall  
> Draw the crash-point matrix from memory. Then explain in two sentences why process-then-commit does not lose records.

> [!check]- Answer & Why
>
| Order | Before both | Between | After both |
| --- | --- | --- | --- |
| Commit → Process | once | lost | once |
| Process → Commit | once | repeated | once |
>
> The offset moves forward only after the result is durable, so $c \le s$ at every instant. A restart from $c$ therefore covers everything not yet in the sink, provided the records are still retained and were durably produced.

> [!question] 2. Discrimination  
> For each consumer, can a crash or error **lose** a record, **repeat** it, both, or neither?
>
> - **W:** `confluent-kafka` defaults, one thread, slow database write.
> - **X:** Java auto-commit, one thread, finishes each poll's records durably before the next poll.
> - **Y:** Manual commit. A failed write is logged, then the offset is committed anyway.
> - **Z:** Appends to a list, commits each record, writes to the database every 500 records.

> [!check]- Answer & Why
>
> - **W: both.** A timed commit during the write causes loss. A crash after the write but before the next timed commit causes a repeat.
> - **X: repeat only.** The commit trails the finished work, so this is at-least-once.
> - **Y: both.** A failed write is lost because its offset is committed. A crash after a successful write but before the commit still repeats it.
> - **Z: loss only.** Up to 500 committed records can exist only in memory. The database write always comes after their commits.
>
> The question to ask is never "is auto-commit on?" alone. Ask "can $c$ get ahead of $s$, or fall behind it?"

> [!question] 3. Novel transfer  
> A nightly script loads numbered sales files into Postgres. A small bookmark file stores the next file number. The script saves bookmark 9, then starts loading file 8 in one transaction, and the machine dies mid-load.
>
> What happens to file 8? Redesign the job so that it is neither lost nor duplicated in the table.

> [!check]- Answer & Why  
> The unfinished transaction rolls back, but the bookmark says 9, so file 8 is **silently lost**. Here $c = 9$ and $s = 8$.
>
> Redesign: load first, then durably save the bookmark. That can reload file 8, so make the load idempotent. In one transaction, delete the rows belonging to file 8 and insert them again (or upsert on a business key). The bookmark plays the role of the committed offset, with no Kafka involved.

> [!question] 4. Boundary  
> A process-first consumer is down for 30 hours. Retention is 24 hours, and 100 records arrive per second. It had processed and committed everything before going down. At least how many records does it miss, assuming deletion happens exactly at the age limit?

> [!check]- Answer & Why  
> Records from the first $30 - 24 = 6$ hours of the outage have expired.
>
> $$
> 6 \times 3600 \times 100 = 2{,}160{,}000
> $$
>
> Commit order cannot help, because the input no longer exists in the log. Real Kafka deletes in chunks of the log, so some records may survive longer, but you cannot rely on that.

> [!question] 5. Spiral link: timeouts and the log  
> A process-first consumer writes `C` to the ledger, sends "commit offset 3", and gets a timeout. What might Kafka hold? Is the guarantee broken? Why is re-reading `C` even possible?

> [!check]- Answer & Why  
> Kafka holds **either 2 or 3**, and the timeout does not say which. If it holds 3, a restart skips `C`, which is already in the ledger. If it holds 2, a restart repeats `C`. Both are allowed under at-least-once, so the guarantee holds.
>
> Re-reading is possible because the log is append-only and consuming does not delete records. An offset is just a bookmark, usable as long as the record is retained.

---

### Retention Anchors

**Primitives**

- **At-most-once:** commit, then process. Can lose.
- **At-least-once:** process durably, then commit. Can repeat.
- **Crash-point matrix:** orderings × crash locations → what the restart does.

**Causal edges**

- $c > s$ at a crash → records skipped.
- $s > c$ at a crash → records redone.
- More records between commits → more possible repeats (process-first) or losses (commit-first).
- At-least-once + idempotent write → correct table despite redelivery.
- Expired or never-durable input → loss under either order.

**Refuted**

- ~~Auto-commit guarantees processing.~~ It commits on the client library's rules, not on your work's success.
- ~~Duplicates are too rare to matter.~~ Crashes, rebalances and slow consumers all cause them, so design the sink for repeats.
