## Consumer Groups and Rebalancing

### Advance Organizer

In **Kafka as a Durable Log (One Partition)**, one consumer read one append-only log and saved a **committed offset**, its bookmark for where to resume. In **Partitioned Logs: Keys and Ordering**, a topic was split into several partitions, each with its own offsets and its own order.

That leaves three questions:

1. If several copies of your program read the topic, who reads which partition?
2. What happens when a copy starts or dies?
3. Does running more copies always make the work go faster?

The relevant refresher from **Partial Failure** is that silence is ambiguous: a machine that stops answering may be dead, slow, or cut off by the network.

This unit introduces three terms:

| Term | Plain meaning |
| --- | --- |
| **Consumer group** | Consumers that share the work of reading, identified by the same name (`group.id`) |
| **Partition assignment** | The current list of which consumer in the group reads which partition |
| **Rebalance** | The process of changing that list |

> [!question] Entry Prediction  
> Topic `orders` has 4 partitions. One consumer cannot keep up, so you start 8 consumers, all with `group.id = billing`.
>
> How many of the 8 receive records? Does each one receive every order, or only some?

> [!check]- Answer & Why  
> **At most 4 receive records, and each receives only some orders.** Within one group, each partition is given to a single consumer. There are only 4 partitions to hand out, so 4 consumers get nothing.
>
> If you predicted "all 8 help", you pictured consumers taking individual records from a shared pile. A consumer group hands out **whole partitions**.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: four trays of orders

Picture four trays of paper orders, numbered P0 to P3. Orders within a tray must be handled in sequence. A team of clerks shares the work under one rule: **a tray has only one clerk at a time**.

- One clerk takes all four trays.
- Two clerks take two each.
- A fifth clerk finds no tray left and waits.

A second team, say the analytics department, gets its own bookmarks in the same trays and reads every order independently. Nothing is removed by reading.

#### Representational: two groups, one topic

```mermaid
flowchart LR
    subgraph T["Topic: orders"]
        P0["P0"]
        P1["P1"]
        P2["P2"]
        P3["P3"]
    end
    subgraph G1["Group: billing"]
        A["Consumer A"]
        B["Consumer B"]
    end
    subgraph G2["Group: analytics"]
        X["Consumer X"]
    end
    P0 --> A
    P1 --> A
    P2 --> B
    P3 --> B
    P0 -.-> X
    P1 -.-> X
    P2 -.-> X
    P3 -.-> X
```

`billing` splits the four partitions between A and B. `analytics` has one member, so X reads all four.

Kafka stores a committed offset for each combination of **(group, topic, partition)**. So `billing` can be at offset 100 on P0 while `analytics` is at offset 7 on the same P0.

#### Worked example: who owns what as members change

To predict moves, you need a rule for choosing owners. Start with a **move-as-little-as-possible** rule:

1. Divide partitions as evenly as possible among the live consumers.
2. Let each consumer keep what it already has, up to its fair share.
3. Hand the remaining partitions to consumers that are below their share.

| Step | Event | A | B | C | Changed owner | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A starts | P0 P1 P2 P3 |  |  | all (first assignment) | A is the only member |
| 2 | B joins | P0 P1 | P2 P3 |  | **P2, P3** | Fair share is now 2 each |
| 3 | C joins | P0 P1 | P2 | P3 | **P3** | Shares are 2, 1, 1, so B gives up one |
| 4 | A crashes | gone | P0 P2 | P1 P3 | **P0, P1** | Only A's partitions lack an owner |

#### The same crash under a different rule

Another rule, called **range**, ignores previous owners. It lines up the consumers by name and cuts the partition list into consecutive blocks. After A crashes, B gets P0 P1 and C gets P2 P3.

| Partition | Before crash | After, move-as-little | After, range |
| --- | --- | --- | --- |
| P0 | A | B (moved) | B (moved) |
| P1 | A | C (moved) | B (moved) |
| P2 | B | B | **C (moved)** |
| P3 | C | C | C |

Both results are balanced. Range moved 3 partitions although only 2 had lost their owner.

#### Run it yourself

Save this as `assign.py` and run `python assign.py`. It implements the range rule for one topic. `divmod(4, 3)` returns the quotient and remainder, `(1, 1)`.

```python
def range_assign(partitions, consumers):
    base, extra = divmod(len(partitions), len(consumers))
    result, start = {}, 0
    for i, name in enumerate(sorted(consumers)):
        size = base + (1 if i < extra else 0)
        result[name] = partitions[start:start + size]
        start += size
    return result

for members in ["A", "AB", "ABC", "BC", "ABCDE"]:
    print(members, range_assign([0, 1, 2, 3], list(members)))
```

```text
A {'A': [0, 1, 2, 3]}
AB {'A': [0, 1], 'B': [2, 3]}
ABC {'A': [0, 1], 'B': [2], 'C': [3]}
BC {'B': [0, 1], 'C': [2, 3]}
ABCDE {'A': [0], 'B': [1], 'C': [2], 'D': [3], 'E': []}
```

#### Faded example

> [!question] Complete the trace  
> Topic `payments` has 6 partitions. Current assignment: X has P0 P1, Y has P2 P3, Z has P4 P5. **Z crashes.**
>
> Step 1 (done for you): 6 partitions across 2 survivors gives a fair share of 3 each.
>
> 2. Under move-as-little, what does each survivor keep?
> 3. Where do the unowned partitions go, and which partitions changed owner?
> 4. Under range, which partitions change owner?

> [!check]- Answer & Why  
> 2. X keeps P0 P1 and Y keeps P2 P3, because both are below the new share of 3.  
> 3. P4 and P5 go one to each survivor, for example X: P0 P1 P4 and Y: P2 P3 P5. **Only P4 and P5 moved.** The opposite pairing is equally valid.  
> 4. Range gives X: P0 P1 P2 and Y: P3 P4 P5. **P2, P4 and P5 moved.** P2 moves from Y to X even though Y is healthy, because range recalculates the blocks from scratch.

#### Abstract: the invariant

> **In a settled consumer group, each subscribed partition has exactly one owner. A consumer may own zero, one, or many partitions. Each group tracks its own offsets.**

It follows that, for one topic:

$$
\text{busy consumers in a group} \le \text{number of partitions}
$$

"Settled" matters. During a rebalance, a partition may briefly have no owner.

---

### First-Principles Mechanism & Misconceptions

#### Why one owner per partition?

A committed offset is a **single number** that means "everything before this is done; resume here." One owner reading in order can maintain that number safely.

If two consumers in the group shared a partition, B might finish offset 101 while A was still working on 100. Committing 102 would claim that 100 was done. If A then crashed, record 100 would be skipped. Processing order within the partition would also be lost.

#### What triggers a rebalance?

One Kafka server, the **group coordinator**, keeps track of who is in the group. Consumers send it **heartbeats**, small "I am alive" messages.

| Trigger | How it is noticed |
| --- | --- |
| A consumer joins | It asks to join |
| A consumer shuts down cleanly | It says it is leaving |
| A consumer crashes or is cut off | No heartbeat within the session timeout (45 s by default) |
| A consumer is stuck on its work | Too long between `poll()` calls, the request for the next records (5 min by default) |
| A subscribed topic gains partitions | There are new partitions to assign |

A crash is therefore **not noticed instantly**. The dead consumer's partitions wait until the timeout expires. A shorter timeout detects failures sooner but is more likely to remove a consumer that was only paused.

#### What a new owner does

Assume the consumer commits **after** processing, and that a committed offset names the **next** record to read.

```mermaid
sequenceDiagram
    participant A as Consumer A
    participant K as Group coordinator
    participant B as Consumer B
    A->>K: commit P0 offset 100
    Note over A: processes records 100 to 149, then crashes before committing
    B->>K: heartbeat
    Note over K: A is silent past the session timeout
    K->>B: you now own P0
    B->>K: where is this group on P0?
    K->>B: offset 100
    Note over B: processes records 100 to 149 again
```

The diagram is simplified to show one partition. The causal chain is:

1. The new owner cannot see A's memory.
2. It can only see the last committed offset, 100.
3. It starts there, so 50 records are processed a second time.

This is why the processing should be an **idempotent operation**, for example an upsert keyed on a stable order ID. A blind append of an invoice row would create duplicates.

A consumer that was removed may still be running after a long pause. Kafka rejects its outdated offset commits, but that does not stop it from writing to your database. Idempotent writes protect you here too.

#### How much stops during a rebalance?

This depends on configuration, and defaults change between versions. In the Kafka 4.x line:

- The original "classic" protocol is still the default in Kafka 4.4, and its default settings result in the range rule. [conduktor](https://www.conduktor.io/glossary/kafka-partitioning-strategies-and-best-practices)
- Under that default, every consumer releases its partitions before the new assignment takes effect, so the whole group pauses. [howtodoinjava](https://howtodoinjava.com/kafka/multiple-consumers-example/)
- With the newer protocol (`group.protocol=consumer`) or the `CooperativeStickyAssignor` setting, remaining consumers keep reading the partitions that are not moving. [howtodoinjava](https://howtodoinjava.com/kafka/multiple-consumers-example/)

So "which partitions change owner" and "which partitions pause" are **different questions**.

#### Misconception 1: "Adding consumers always adds throughput"

> [!question] Predict  
> `orders` has 4 partitions. Records arrive at 1,000 per second, spread evenly (250 per partition). Each consumer can process 300 per second.
>
> With 3 consumers the capacity adds up to 900 per second. How many records per second are actually processed, starting with no backlog? What about 5 consumers?

> [!check]- Answer & Why  
> **Refute:** 3 consumers process 800 per second, not 900. Five process 1,000, the same as four.
>
| Consumers | Partitions each | Processed per second | Backlog growth per second |
| --- | --- | --- | --- |
| 1 | 4 | 300 | 700 |
| 2 | 2, 2 | 300 + 300 = 600 | 400 |
| 3 | 2, 1, 1 | 300 + 250 + 250 = 800 | 200 |
| 4 | 1, 1, 1, 1 | 4 × 250 = 1,000 | 0 |
| 5 | 1, 1, 1, 1, 0 | 1,000 | 0 |
>
> With 3 consumers, one receives 500 per second but can handle only 300. The other two have spare capacity but **cannot take part of its partition**.
>
> **Repair:** More consumers help only while they reduce the load on the busiest owner. Beyond one consumer per partition, extras sit idle. An idle consumer can still take over after a failure, so it is a standby, not extra throughput.

#### Misconception 2: "Every consumer in a group receives every message"

> [!question] Predict  
> A developer wants both billing and email sending to see every order. They run one billing consumer and one email consumer, both with `group.id = orders-app`. What happens?

> [!check]- Answer & Why  
> **Refute:** The partitions are split between them. With 4 partitions, billing might get P0 P1 and email P2 P3. Some orders are billed but never emailed, and others are emailed but never billed.
>
> **Repair:** Use **one group per job that needs the full stream** (`billing`, `email`). Use **several consumers in one group** to split a single job.

#### Boundary conditions: where the model changes

- **Share groups have no partition ceiling.** This is a different, queue-style kind of group, production-ready in Apache Kafka 4.2. In a share group, consumers can outnumber partitions and each record is acknowledged individually. Several consumers can work on one partition, so do not rely on records being processed in partition order. [kafka.apache.org +2](https://kafka.apache.org/42/getting-started/upgrade/)
- **Several topics need care.** Range divides each topic separately. Two topics with 4 partitions each and 8 consumers can still leave 4 consumers idle. Other rules can use all 8.
- **The ceiling is not a speed guarantee.** If all consumers write to one slow database, reaching one consumer per partition may not help.

---

### Contrasting Cases

All cases use one topic with 4 partitions.

| Case | Setup | Records seen | Effect |
| --- | --- | --- | --- |
| **Split the work** | 2 consumers, both in `billing` | Each sees 2 partitions | Work is shared |
| **Independent readers** | 1 consumer in `billing`, 1 in `fraud` | Each sees all 4 | Two separate jobs run |
| **Over-provisioned** | 5 consumers in `billing` | 4 see 1 partition each, 1 sees none | One standby |
| **Non-example of scaling** | 2 billing copies, each with a randomly generated `group.id` | Each sees all 4 | Every order is billed twice unless writes are idempotent across both |

The last case looks like scaling because two copies are running. It is not, because they are two separate groups and share nothing.

---

### Exit Check (Unassisted Production)

Answer from memory, writing or drawing before you open each key.

> [!question] 1. Mechanism recall  
> A consumer crashes. List the steps from the crash until another consumer processes its partition. Where does the new owner start, and why can records repeat?

> [!check]- Answer & Why  
> Heartbeats stop. The session timeout expires. The coordinator removes the member and a rebalance assigns its partition to a survivor. The survivor reads the group's committed offset and starts there.
>
> Records repeat if they were processed after the last commit. The committed offset is the only progress record the new owner has, so it cannot know that the later work happened.

> [!question] 2. Discrimination  
> Which need separate groups, and which need one shared group?
>
> (a) Three identical copies of a thumbnail generator.  
> (b) A search indexer and an audit archiver that both need every event.  
> (c) Two copies of the search indexer from (b).

> [!check]- Answer & Why  
> (a) **One group**, because it is one job split across copies.  
> (b) **Two groups**, because each job needs the full stream and its own progress.  
> (c) **The same group as each other** (the indexer's group), because they share one job. The archiver stays in its own group.

> [!question] 3. Draw the moves  
> A topic has 5 partitions. A owns P0 P1 P2 and B owns P3 P4. First C joins. Then A crashes.
>
> Mark the partitions that change owner at each event, first with move-as-little, then with range.

> [!check]- Answer & Why  
> **Move-as-little**
>
> - C joins: shares become 2, 2, 1. A gives up one, for example P2. Result: A {P0 P1}, B {P3 P4}, C {P2}. **One move.**
> - A crashes: only P0 and P1 need owners. One valid result is B {P3 P4 P1}, C {P2 P0}. **Two moves.**
>
> **Range**
>
> - C joins: A {P0 P1}, B {P2 P3}, C {P4}. **P2 and P4 move.**
> - A crashes: B {P0 P1 P2}, C {P3 P4}. **P0, P1 and P3 move.**
>
> Range moves more because it draws new consecutive blocks without regard to previous owners.

> [!question] 4. Novel transfer  
> A sensor topic has 3 partitions and 3 consumers. Each consumer handles 300 records per second. Records arrive at 1,200 per second, evenly spread.
>
> (a) A teammate adds 3 more consumers. What changes?  
> (b) After 10 minutes at this rate, you instead grow the topic to 6 partitions with 6 consumers, and new records spread evenly over all 6. How long does the old backlog take to drain?

> [!check]- Answer & Why  
> (a) **Throughput does not change.** Three partitions allow three busy consumers, so capacity stays at 900 per second and the backlog grows by 300 per second.
>
> (b) The backlog is $300 \times 600 = 180{,}000$ records, or 60,000 in each **old** partition. Existing records do not move to new partitions.
>
> Each old partition now receives 200 per second and its owner processes 300, leaving 100 per second to drain:
>
> $$
> \frac{60{,}000}{100} = 600 \text{ seconds} = 10 \text{ minutes}
> $$
>
> Dividing 180,000 by the group's total spare rate of 600 would give 5 minutes. That is wrong because owners of the new partitions cannot help with the old ones.
>
> Adding partitions can also change which partition a key maps to, so per-key ordering may break across the change.

> [!question] 5. Spiral link: the durable log  
> `billing` has been reading `orders` for days, and records are retained for 7 days. Today you start a new group, `audit`, configured with `auto.offset.reset=earliest`, which means "with no bookmark, start at the oldest retained record."
>
> What does `audit` read, and what happens to `billing`?

> [!check]- Answer & Why  
> `audit` reads everything still retained, then continues with new records. `billing` is unaffected, because reading does not remove records and each group has its own offsets.
>
> The setting matters: the default is `latest`, which would start a new group at the end and skip the existing history.

---

### Retention Anchors

**Primitives**

- **Consumer group:** consumers sharing one job and one set of committed offsets.
- **Partition assignment:** each partition has one owner per group.
- **Rebalance:** ownership changes because membership or partition count changed.

**Causal edges**

- One offset per partition → one owner per group → busy consumers cannot exceed partitions.
- Missed heartbeats → timeout → rebalance → new owner resumes at the committed offset.
- Work done after the last commit → repeated by the new owner → processing needs to be idempotent.
- Assignment rule → how many partitions move.

**Refuted**

- "More consumers always means more throughput." Extras beyond the partition count are idle.
- "Every group member gets every message." Members split the partitions, while separate groups each get the full stream.

**Boundary:** the partition ceiling applies to consumer groups, not share groups.
