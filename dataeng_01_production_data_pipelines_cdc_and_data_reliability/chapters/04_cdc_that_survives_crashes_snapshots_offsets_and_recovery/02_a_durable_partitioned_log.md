## A Durable Partitioned Log

### Advance Organizer

In ch03.it06 you built a change data capture (CDC) reader, which turns database changes into a stream of events. This unit covers where those events go when several programs need them.

**Prerequisite refreshers**

- **ch03.it06, Build a CDC Reader:** the reader takes each change from the database, stores or sends it, and only then confirms its source position (persist, then acknowledge).
- **ch02.it02, Why the Sender Can Never Be Sure:** when no acknowledgement arrives, the sender cannot tell whether the request or only the reply was lost, so a retry may create a duplicate.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Event | One record saying that something happened, such as "order 42 is now paid" |
| Log | A list to which new entries are added only at the end |
| Producer | A program that writes events into the log (here, your CDC reader) |
| Consumer | A program that reads events (dashboard, ML feature job, embedding indexer) |
| Durable | Written to storage so that a program restart does not erase it; the strength of this promise depends on how the log is configured |

#### The broken incident

A shop's CDC reader sends order changes to two separate lists so that consumers can work faster. It puts each change into whichever list is less busy. The database committed these changes, numbered here by source position:

| Source position | Change |
| --- | --- |
| 101 | order 42 → placed |
| 102 | order 77 → placed |
| 103 | order 42 → paid |
| 104 | order 42 → cancelled |
| 105 | order 77 → paid |

The result was:

- **List 0:** 101, 103, 105
- **List 1:** 102, 104

The dashboard read all of List 1 first and then all of List 0, overwriting each order's status as it went. For order 42 it applied `cancelled`, then `placed`, then `paid`.

**The dashboard counted a cancelled order as paid revenue.** All five changes arrived and both orders had rows, so a row-count check passed. The values were wrong because the order of changes was lost.

> [!question] Entry Prediction  
> The team changes the rule so that all changes for one order go to the same list:
>
> - **List 0 (order 42):** 101, 103, 104
> - **List 1 (order 77):** 102, 105
>
> A consumer reads both lists, each from front to back. Which sequences could it see?
>
> A. 101, 102, 103, 104, 105  
> B. 102, 105, 101, 103, 104  
> C. 101, 103, 102, 104, 105  
> D. 101, 104, 102, 103, 105

> [!check]- Answer & Why  
> **A, B and C are possible. D is not.** Each of A, B and C keeps 101 → 103 → 104 and also 102 → 105. D shows 104 before 103, although both sit in List 0 with 103 first. A happens to match the database's order, but nothing guarantees that the consumer will see it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: checkout lanes

Picture a store with several checkout lanes and a rule that each household always joins the same lane. Within a lane, whoever joined first is reached first. One lane may race ahead while another crawls, so you cannot tell from the lanes who will be served first across the whole store.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Three checkout lanes moving at different speeds. People in matching shirts, representing one household, stand in the same lane in sequence.](Attachments/ch04_it02_v1.jpg)
*Each lane keeps its own order; no order is promised between lanes.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

**How the picture maps:** the store is a **topic**, a lane is a **partition**, a household is a **key**, and place in a lane is the **offset**.

**Where the analogy breaks:** a shopper leaves after being served, but a log entry **stays** after being read. Every consumer walks past the same entries at its own pace. Positions also never shift forward the way a queue does.

#### Representational: the log and its readers

- A **topic** is a named log, such as `orders`.
- A topic is split into **partitions**, which are separate append-only lists.
- An **offset** is an entry's position number within one partition. A full address is therefore (topic, partition, offset).
- A **partition key** is a value in each event, such as `order_id`, that a fixed rule uses to choose the partition.

```mermaid
flowchart LR
    R[CDC reader as producer] -->|key: order 42| P0
    R -->|key: order 77| P1
    subgraph T[Topic: orders]
        P0["Partition 0<br/>offset 0: placed<br/>offset 1: paid<br/>offset 2: cancelled"]
        P1["Partition 1<br/>offset 0: placed<br/>offset 1: paid"]
    end
    P0 --> D[Dashboard: own bookmarks]
    P1 --> D
    P0 --> F[ML feature job: own bookmarks]
    P1 --> F
    P0 --> E[Embedding indexer: own bookmarks]
    P1 --> E
```

Offset 0 exists in **both** partitions and refers to different entries. Comparing offsets across partitions tells you nothing about which change happened first.

**Independent consumers** each keep their own bookmark, one per partition. Here each bookmark records the next offset to read.

| Consumer | Partition 0 bookmark | Partition 1 bookmark | What this means |
| --- | --- | --- | --- |
| Dashboard | 3 | 2 | Has read everything shown |
| Feature job | 1 | 2 | Still has two entries to read in Partition 0 |
| New indexer | 0 | 0 | Has read nothing yet; the entries are still there |

In this unit, "consumer" means one whole application. Dividing one application's work among several processes is a separate matter.

#### Abstract: the invariant

For entries $a$ and $b$:

- **Same partition:** if $\text{offset}(a) < \text{offset}(b)$, a consumer reading forward meets $a$ before $b$.
- **Different partitions:** the log promises no order between them.
- **Same key:** the entries share a partition, as long as the key-to-partition rule stays unchanged.
- **Reading:** it moves that consumer's bookmark and leaves the entry in place.

#### Worked example: order and repetition together

**Step 1: choose the key.** Use `order_id`, because the status changes of one order must stay in sequence. The fixed rule here sends order 42 to Partition 0 and order 77 to Partition 1.

**Step 2: write the entries.** The reader sends changes in source order and waits for each to be accepted before sending the next. Waiting prevents a retried earlier change from landing behind a later one during normal sending.

**Step 3: crash the reader.** It has sent all five changes but has confirmed only position 102 to the database. After restarting, it receives 103, 104 and 105 again and resends them.

| Partition | Offset: source position and status |
| --- | --- |
| 0 | 0: 101 placed · 1: 103 paid · 2: 104 cancelled · **3: 103 paid · 4: 104 cancelled** |
| 1 | 0: 102 placed · 1: 105 paid · **2: 105 paid** |

The log kept the order in which entries **arrived**. It did not recognize that offset 3 repeats an older change. A consumer can therefore see `paid` again after `cancelled`, even within one partition.

**Step 4: make the sink safe.** A sink is where the consumer writes results. Use position-guarded apply: store the source position with each order, and apply an entry only if its position is greater.

| Partition 0 offset | Incoming | Stored before | Action | Stored after |
| --- | --- | --- | --- | --- |
| 0 | 101 placed | nothing | apply | 101 placed |
| 1 | 103 paid | 101 placed | apply | 103 paid |
| 2 | 104 cancelled | 103 paid | apply | 104 cancelled |
| 3 | 103 paid | 104 cancelled | skip, since 103 < 104 | 104 cancelled |
| 4 | 104 cancelled | 104 cancelled | skip, since 104 is not greater | 104 cancelled |

The order stays cancelled throughout the repeats. The check and the write must happen atomically (both as one indivisible step).

#### Faded example: your turn

An inventory topic uses `item_id` as the key. Item A goes to Partition 0 and item B to Partition 1. The source changes are:

- 201: A has 10 units
- 202: B has 5 units
- 203: A has 7 units
- 204: B has 0 units

The reader sends all four, crashes after confirming only 202, then restarts and resends what follows.

> [!question] Faded step 1  
> Write the contents of both partitions with their offsets.

> [!check]- Answer & Why
>
> - **Partition 0:** offset 0: 201, offset 1: 203, offset 2: 203
> - **Partition 1:** offset 0: 202, offset 1: 204, offset 2: 204
>
> The resent 203 and 204 keep their keys, so each returns to its item's partition. They receive new offsets because they are new log entries, although they describe old source changes.

> [!question] Faded step 2  
> Consumer X stores each item's latest quantity with position-guarded apply. Consumer Y adds 1 to a "sold out" counter for every entry showing 0 units. Which result is wrong, and how would you repair it?

> [!check]- Answer & Why  
> X is correct: A = 7 and B = 0, because the repeats are skipped. Y counts **2** sell-outs instead of 1. Adding 1 is not idempotent. Give each source change a deterministic event ID, then record that ID in a deduplication ledger and increase the counter **in one transaction**. A repeated ID changes nothing.

### First-Principles Mechanism & Misconceptions

#### Why order stops at the partition boundary

Each partition accepts entries one after another and numbers them as they arrive. Partitions do this separately, so they have no shared counter. That separation lets writing and reading proceed in parallel. The price is that no sequence links one partition to another.

Source positions in CDC events do not remove this limit by themselves. A consumer can sort the entries it already holds, but the other partition may still deliver a smaller position later.

#### Why reading does not remove anything

Reading changes the consumer's bookmark, not the partition. Entries are removed or compacted according to the log's own cleanup settings, such as age, size, or keeping newer entries per key. A consumer that falls too far behind can lose access to old entries before reading them.

#### Why a consumer can see repeats

| Cause | What happens | New log entry? |
| --- | --- | --- |
| Producer retries or restarts | The same source change is written again | Yes |
| Consumer does the work, then crashes before saving its bookmark | It reads the same entry again | No |
| Someone deliberately moves a bookmark back | The consumer replays earlier entries | No |

If a consumer instead saves its bookmark **before** doing the work, a crash can cause it to skip that work. That is at-most-once behavior.

#### Misconception 1: one global order

> [!question] Predict  
> Partition 0 received an entry at 10:00 and Partition 1 received one at 10:05. Must every consumer process the 10:00 entry first?

> [!check]- Refute and Repair  
> **No.** A consumer may be busy or stopped on Partition 0 while it continues through Partition 1. **Repair:** rely on order only within a partition, and give changes that must stay in sequence the same stable key.

#### Misconception 2: reading makes a message disappear

> [!question] Predict  
> The dashboard reads offset 1. An hour later the feature job reaches offset 1. Is the entry gone?

> [!check]- Refute and Repair  
> **Not because the dashboard read it.** The dashboard moved only its own bookmark. The feature job reads the same entry if the cleanup settings have not removed it. **Repair:** think "many bookmarks over one list".

#### Misconception 3: the log makes effects happen exactly once

> [!question] Predict  
> Your log is durable and ordered within each partition. Can your external database sink safely add each payment to a total without any duplicate protection?

> [!check]- Refute and Repair  
> **No.** The log can hold a resent change, and a consumer can reread an entry after a crash. Some log products offer features that suppress certain repeats, but these do not by themselves make writes to your external database happen once. **Repair:** make the sink idempotent, or commit its data and bookmark atomically to cover rereading, and also deduplicate by event ID to cover producer resends.

#### Boundary conditions

- **Changing the partition count** can send a key to a different partition. Order between its old and new entries is then not guaranteed.
- **Changing a key value**, handled as delete plus insert, can place the two events in different partitions. A consumer may see the insert first.
- **One source transaction with several keys** may span partitions. A consumer can temporarily see only part of it.
- **Deletes** need a tombstone holding the source position, so that an older repeated event cannot recreate the row.

### Contrasting Cases

| Design | Order you can rely on | Order you cannot rely on | Verdict |
| --- | --- | --- | --- |
| Key = `order_id` | Arrival order of one order's events | Between orders in different partitions | Suits independent order statuses |
| Key = `customer_id`, where an order never changes customer | Arrival order across one customer's orders | Between customers in different partitions | Suits per-customer features; one very busy customer can load one partition heavily |
| **Non-example:** key = `status` | Only events sharing a status partition | One order's progression from placed to paid | The key changes, so the order can switch partitions |
| **Non-example:** choose the least busy list | No useful per-order promise | One order's progression | This caused the incident |

**Log versus work queue:** in a work queue that deletes a message once a worker acknowledges it, a second application cannot later read that message from the same queue. A partitioned log keeps the entry, so another application can read it with its own bookmarks.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain why two partitions give no global order, and why one partition can still show an older source value after a newer one.

> [!check]- Answer & Why  
> Each partition orders its own arrivals independently, and consumers can progress through partitions at different rates. Within one partition, a producer restart can resend an old source change, which is appended after newer ones. Partition order is **arrival order**, so the sink still needs a position guard.

> [!question] 2. Discrimination  
> Partition 0 holds `a, b`. Partition 1 holds `x, y`. Classify each observed sequence:
>
> 1. `x, y, a, b`
> 2. `a, x, b, y`
> 3. `b, x, a, y`
> 4. `a, b, x, y, a, b`

> [!check]- Answer & Why
>
> 1. **Possible:** both partition orders are preserved.
> 2. **Possible:** interleaving is allowed.
> 3. **Impossible** for one forward read from the start: `b` comes before `a`.
> 4. **Possible with a replay:** the consumer moved its Partition 0 bookmark back and read `a, b` again.

> [!question] 3. Novel transfer  
> A bank database moves money from account A to account B in one transaction. CDC events are keyed by `account_id`, and A and B are in different partitions. A fraud model consumes the events. A search indexer is added next month.
>
> 1. What inconsistent state can the fraud model see?
> 2. Would keying by account guarantee a fix?
> 3. Can the new indexer read today's events?

> [!check]- Answer & Why
>
> 1. It can see the debit without the credit, or the credit without the debit, because the partitions progress separately.
> 2. **No.** It preserves each account's sequence, not the transaction across accounts. A consumer that needs both sides must use source transaction metadata to wait until the transaction is complete before acting. Giving all accounts one constant key would put them in one partition, but would give up parallelism.
> 3. **Only those still retained.** Its new bookmarks cannot recover entries already removed.

> [!question] 4. Spiral link: ch02.it02 and ch03.it06  
> Your CDC reader sends change 301 and receives no acknowledgement. What should it do before confirming 301 to the database, and what must the sink tolerate?

> [!check]- Answer & Why  
> It should retry and confirm 301 only after the log acknowledges it. The first attempt may already have succeeded, so the partition may now hold two copies. The sink must produce the same result with either one or two. Confirming early would risk losing the change if the log never received it.

### Retention Anchors

**Primitives**

- Topic: a named log made of partitions.
- Offset: a position within **one** partition.
- Partition key: the value that decides where related events go.
- Bookmark: each consumer's own progress, one per partition.

**Causal edges**

- Same stable key and unchanged rule → same partition → preserved arrival order.
- Separate partitions → separate progress → many possible interleavings.
- Lost acknowledgement or crash → resend or reread → sink must tolerate repeats.
- Reading → bookmark moves → entry remains.

**Refuted misconceptions**

- A partitioned log does **not** provide one global order.
- Reading does **not** delete an entry for other consumers.
- A durable log does **not** make external effects happen exactly once.

**Next Steps:** In ch04.it03, Build a Tiny Partitioned Log, you will build these behaviors yourself. Before starting, sketch two partitions and two consumers with different bookmarks.
