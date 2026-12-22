## Secondary Indexes Across Shards

### Advance Organizer

You can already split data into shards and route a request to the right one. That works when the request names the **partition key**, the field that decides which shard holds a record.

**Refreshers**

- **Key ranges versus hashes (ch08.it01):** ranges keep neighboring keys together, which helps range queries, while hashing spreads keys to even out load.
- **Weaker contracts (ch04.it03):** causal consistency preserves cause-before-effect order, while eventual consistency promises only that replicas converge once writes stop and updates get delivered.

**Words used in this unit**

- A **secondary index** is an extra lookup structure that finds records by a field other than the partition key, such as `color → [car IDs]`.
- The **fan-out** of a request is the number of shards it causes work on.
- **Staleness** means a read reflects an older state than the latest acknowledged write (one whose writer was told "OK").

**The problem:** cars are sharded by `car_id`, but a buyer asks for all red cars. The key `red` says nothing about which shard to visit. You must put the index somewhere, and where you put it decides whether **reads** or **writes** pay.

> [!question] Entry Prediction  
> Cars are spread over three shards by `car_id`. A teammate proposes: "Keep one color index, split across shards *by color*. A search for red then visits one shard, and nothing else changes."
>
> Car 2 is repainted from red to blue. Predict: (a) how many shards might this write touch, and (b) can a search made right after the "OK" miss car 2 under blue?

> [!check]- Answer & Why  
> (a) Up to **three**: the shard holding car 2, the shard holding the `red` list, and the shard holding the `blue` list.
>
> (b) **Yes**, if the index lists are updated after the "OK". The record and the index entries live on different machines, so there is no single local write that changes all of them. The cheap search was bought with a more expensive write and a new way to be stale.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: six cars, three shards

| Shard | Car records it holds |
| --- | --- |
| A | car 1 red, car 4 blue |
| B | car 2 red, car 5 green |
| C | car 3 blue, car 6 red |

There are two places to put the color index.

**Design 1: each shard indexes only its own cars.** This is a **document-partitioned local index** ("document" just means a record).

| Shard | Its local index |
| --- | --- |
| A | red → [1], blue → [4] |
| B | red → [2], green → [5] |
| C | blue → [3], red → [6] |

**Design 2: one index covers all cars, and the index itself is sharded by color.** This is a **term-partitioned global index**. A **term** is a searchable value such as `color=red`. It has nothing to do with a Raft term number.

| Shard | Its slice of the global index |
| --- | --- |
| A | blue → [3, 4] |
| B | green → [5] |
| C | red → [1, 2, 6] |

"Global" describes what the index **covers** (all cars). It does not mean the index sits on one machine.

#### Representational: follow one write and one query

The write repaints car 2 from red to blue. The query asks for red cars.

**Local index:**

```mermaid
flowchart LR
    W["Write: car 2 red to blue"] --> B["Shard B: record and own index"]
    Q["Query: red cars"] --> A["Shard A: own index"]
    Q --> B
    Q --> C["Shard C: own index"]
```

**Global index:**

```mermaid
flowchart LR
    W["Write: car 2 red to blue"] --> B["Shard B: record of car 2"]
    B -->|remove 2| C["Shard C: red list"]
    B -->|add 2| A["Shard A: blue list"]
    Q["Query: red cars"] --> C
```

In the local design, the query is a **scatter-gather read**: the router *scatters* the query to every shard, each shard answers from its own index, and the router *gathers* and combines the answers: `[1] + [2] + [6]`.

#### Abstract: the rule

For $N$ shards, one indexed field, and a write that changes that field:

|  | Local index | Global index |
| --- | --- | --- |
| Write fan-out | 1 | up to 3 (record, old term, new term) |
| Query by indexed value | $N$ | 1 to find the IDs |
| Index agrees with records? | Yes, within each shard copy, if both change in one local transaction | Only if extra work makes it so |

A local index keeps each index entry **next to its record**. A global index keeps all entries for one term **next to each other**. When the partition key and the indexed field differ, you generally cannot have both with one copy of the index.

### First-Principles Mechanism & Misconceptions

#### Why the local write is easy

Shard B holds both car 2 and B's index. It can put "record changed" and "index changed" under one commit record in its write-ahead log. After a crash, replay restores both or neither.

If shard B is replicated through a log, each replica applies the same commands and builds the same index. A lagging follower can still be stale, but its records and its index are stale *together*.

#### Why scatter-gather gets expensive

The router needs an answer from **all** $N$ shards, so the query is as slow as the slowest one. Suppose each shard independently answers quickly with probability 0.99. The chance that all of them do is $0.99^N$:

| $N$ | Chance the whole query is quick |
| --- | --- |
| 3 | about 97% |
| 20 | about 82% |
| 100 | about 37% |

If one shard is unreachable, the router must either fail the query or return **incomplete results**. If shards share a failure domain, they are not independent and this calculation no longer holds.

#### Misconception: "A global index stays consistent with the data at no extra cost"

**Predict.** Shard B commits the repaint, replies "OK", and sends the index updates afterwards (asynchronously). What can a search see in between?

**Refute** with this trace:

```mermaid
sequenceDiagram
    participant U as Client
    participant B as Shard B (car 2)
    participant A as Shard A (blue list)
    participant C as Shard C (red list)
    U->>B: repaint car 2 blue
    B-->>U: OK
    U->>A: which cars are blue?
    A-->>U: 3, 4 (car 2 is missing)
    U->>C: which cars are red?
    C-->>U: 1, 2, 6 (car 2 is wrongly listed)
    B->>A: add car 2 to blue
    B->>C: remove car 2 from red
```

The two updates travel separately. If only the "add" has arrived, car 2 appears under **both** colors. If only the "remove" has arrived, it appears under **neither**.

**Repair.** You must choose what to pay.

| Choice | What you pay | What you still lack |
| --- | --- | --- |
| Update the index asynchronously | A staleness window, plus machinery to deliver every update | A search that reflects every acknowledged write |
| Reply "OK" only after both index shards apply | Slower writes, and writes stall or fail when an index shard is unreachable | Waiting alone does not stop readers seeing a half-finished update |
| Change record and index all-or-nothing, hidden until complete | An extra protocol across shards, with its own delays and failure cases (next unit) | Low-cost, independent writes |

As a real example, Amazon DynamoDB's global secondary indexes offer only eventually consistent reads.

#### What "eventually" requires

Asynchronous does not automatically mean eventually correct.

1. **A crash can lose the update.** If B commits and dies before sending, the index stays wrong forever. B must record the pending index updates durably, in the same transaction as the repaint, and resend them until acknowledged.
2. **Resending creates duplicates.** Applying an update twice must have the same effect as applying it once.
3. **Messages can be reordered.** Car 2 goes red → blue (version 2) → green (version 3). If shard A gets "remove from blue (v3)" *before* "add to blue (v2)", car 2 can stay under blue forever.

Run this to see the third problem and its fix:

```python
def apply(index, msg, check_version):
    color, car, version, present = msg
    old_version, _ = index.get((color, car), (0, False))
    if check_version and version <= old_version:
        return                      # old or duplicate: ignore
    index[(color, car)] = (version, present)

def members(index, color):
    return [car for (c, car), (_, present) in index.items()
            if c == color and present]

add_v2    = ("blue", 2, 2, True)    # red  -> blue
remove_v3 = ("blue", 2, 3, False)   # blue -> green

for check in (False, True):
    index = {}
    for msg in [remove_v3, add_v2]: # delivered out of order
        apply(index, msg, check)
    print(check, members(index, "blue"))
```

It prints `False [2]` (wrong), then `True []` (right). The removal is kept as a **tombstone** with a version, so the late, older "add" cannot bring the entry back.

#### Second misconception: "Local indexes make searches consistent"

**Predict.** Each shard is linearizable on its own. Is a scatter-gather search therefore linearizable?

**Refute.** A search for red cars is in flight:

1. Shard A answers.
2. A new red car 7 is saved on A, and "OK" is returned.
3. *After that*, a new red car 8 is saved on C, and "OK" is returned.
4. The delayed search reaches C, which answers.

The result contains car 8 but not car 7. A single instant for the search would have to be after car 8's write (it saw car 8) and before car 7's write (it missed car 7). Car 7's write finished before car 8's began, so no such instant exists.

**Repair.** "Index matches records" is a promise **per shard**. A scatter-gather read samples different shards at different moments. It is not automatically one snapshot of the whole system. If the writer saved car 8 *because* car 7 was saved, the result even shows an effect without its cause.

### Contrasting Cases

#### Worked example: which design for this query mix?

Assume $N = 20$, the index entry holds everything the search page displays, and we count only **shard requests per second**. Let $w$ be color-changing writes per second and $q$ be color searches per second.

- Local cost: $w \cdot 1 + q \cdot N$, because each write visits one shard and each search visits all.
- Global cost: $w \cdot 3 + q \cdot 1$, because each write visits three and each search visits one.

| Mix | Local | Global | Cheaper |
| --- | --- | --- | --- |
| $w=5000$, $q=100$ | $5000 + 2000 = 7000$ | $15000 + 100 = 15100$ | Local |
| $w=100$, $q=5000$ | $100 + 100000 = 100100$ | $300 + 5000 = 5300$ | Global |

Setting the two costs equal gives the break-even point:

$$
w + qN = 3w + q \quad\Rightarrow\quad \frac{q}{w} = \frac{2}{N-1}
$$

Above this ratio, the global index does less work. This counts work only. It says nothing about delay, staleness, or uneven load.

#### Faded example: your turn

> [!question] Complete the calculation  
> Take $N=10$, $w=2000$, $q=500$.
>
> 1. With index entries that hold everything displayed, compute both costs and pick a design.
> 2. Now the index holds **only car IDs**. Each search matches 50 cars spread over all 10 shards, whose records must then be fetched. Recompute. In the local design, each shard returns its matching records in its one reply.

> [!check]- Answer & Why
>
> 1. Local: $2000 + 500 \times 10 = 7000$. Global: $2000 \times 3 + 500 = 6500$. **Global**, narrowly, since $q/w = 0.25$ exceeds $2/9 \approx 0.22$.
> 2. A global search now costs 1 index request plus 10 record fetches, or 11. Global: $6000 + 500 \times 11 = 11500$. Local stays at $7000$. **Local** wins.
>
> Why it flips: the global index gathers the *IDs* in one place, but the *records* remain scattered. Its read advantage survives when matches are few, or when the index stores copies of the needed fields. Those copies cost extra: changing a copied field now also requires an index update.

#### Side by side

| Case | Behavior | Lesson |
| --- | --- | --- |
| **Example 1:** search by `color`, data sharded by `car_id`, local index | Visits all shards | Classic scatter-gather |
| **Example 2:** search by price range, global index split by price **ranges** | Visits only the index shards covering the range | Splitting by hash of price would scatter the range query |
| **Example 3:** global color index where most traffic is `red` | The shard holding `red` overloads | One popular term is a hot key, so you may need to split it, and reads then visit every piece |
| **Non-example:** data sharded by `seller_id`, query "this seller's red cars" with a local index | Visits **one** shard | The query names the partition key, so no scatter is needed |

**Boundary to remember:** a local index alone cannot enforce a value that must be unique across all shards, such as a license plate. Two shards can each see no duplicate and both accept it.

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Explain *why* a local index gives cheap writes and expensive searches, while a global index reverses this. Name the extra hazard the global design introduces.

> [!check]- Answer & Why  
> A local index is grouped with the **records**. A write finds the record and its index entry on the same shard, but matches for one value may be anywhere, so a search asks every shard.
>
> A global index is grouped by **term**. All matches for a value are listed together, but a record and its old and new terms may sit on three different shards. The extra hazard is disagreement between index and records: missing entries, wrong entries, or both.

> [!question] 2. Discrimination  
> Shard C is cut off from the router and the other shards.
>
> - System P: repaints of cars on A and B succeed. Every color search is incomplete or fails.
> - System Q: repaints of cars on A and B succeed, including ones to red. Blue searches still answer. Red searches fail.
>
> Which index design is each? What must Q do after C returns?

> [!check]- Answer & Why  
> **P is local.** Every color search needs C, because C may hold matches of any color. Writes to A and B are self-contained.
>
> **Q is global with asynchronous updates.** Blue's list is on A, red's list is on C. Writes can succeed because they do not wait for C. Afterwards, Q must deliver every pending red-list update, safely handling duplicates and reordering. Until then, red results may be stale.

> [!question] 3. Novel transfer  
> Orders are sharded by `customer_id` across 40 shards. Workload:
>
> - Very frequent: "this customer's pending orders". Order status changes often.
> - 50 per second: "find the order with tracking number T", needing the full record.
> - 200 per second: a tracking number is assigned to an order, once per order.
>
> Choose an index design for each search. Justify with fan-out and state one staleness consequence.

> [!check]- Answer & Why  
> **Pending orders: local index on status.** The query names `customer_id`, so it visits one shard. Frequent status changes stay local, with no staleness between record and index.
>
> **Tracking number: global index split by hash of tracking number.** For this part of the workload:
>
> - Local: $200 + 50 \times 40 = 2200$ shard requests per second.
> - Global: $200 \times 2 + 50 \times 2 = 500$. An assignment writes the record and one index entry (there is no old term). A lookup reads the index, then one record.
>
> **Staleness:** if updated asynchronously, a just-assigned number may return "not found". The application should treat that as "possibly not indexed yet" and retry, or fall back to a scatter-gather search when certainty matters. That fallback needs a local tracking-number index on each shard, or a scan.
>
> One system can reasonably use both designs, because the choice depends on the query.

> [!question] 4. Spiral link (ch03.it03 and ch04.it03)  
> A seller adds a red car, gets "OK", searches red, and does not see it. The index is global and asynchronous. Which guarantee failed? Would reading from the **leader** of the red index shard fix it? Under what conditions is the index eventually consistent?

> [!check]- Answer & Why  
> **Read-your-writes** failed.
>
> Reading the index shard's leader **does not necessarily help**. The delay is between the data shard and the index shard, so even that leader may not have received the update. One fix: the write returns its data shard's log position, and the search waits until the red index has applied that shard's updates up to that position. The cost is waiting.
>
> The index converges if, once writes stop, every committed change is durably remembered, eventually delivered, and applied so that duplicates and old messages do no harm. Convergence alone gives no time limit and no read-your-writes guarantee.

### Retention Anchors

**Primitives**

- **Local index:** each shard indexes its own records.
- **Global index:** covers all records and is sharded by term.
- **Scatter-gather read:** ask every shard, then combine.

**Causal edges**

- Entries beside records → one-shard writes → searches must scatter.
- Entries grouped by term → targeted searches → writes cross shards.
- Writes cross shards → asynchronous lag, or waiting and extra coordination.
- More shards in a search → more chances to hit a slow or unreachable one.

**Refuted misconceptions**

- ~~A global index is consistent for free.~~ You pay with staleness or with slower, more failure-prone writes.
- ~~Local indexes make searches consistent.~~ They align index and records per shard, not one snapshot across shards.
- ~~A global index always makes reads cheap.~~ Fetching scattered records or hitting a hot term can erase the gain.

**Reviewer-proof question to ask of any design:** *For each frequent query and write, how many shards does it touch, and what can a reader see between the first change and the last?*
