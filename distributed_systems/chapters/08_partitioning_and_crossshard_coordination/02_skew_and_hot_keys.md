## Skew and Hot Keys

### Advance Organizer

**Where this fits.** Partitioning splits data into shards so that several machines can share the work. In the last unit, key-range partitioning gave each shard a contiguous slice of sorted keys, while hash partitioning scattered keys by hashing them.

**The problem.** A placement can look perfectly balanced on paper while one machine drowns in requests and the others sit mostly idle.

**What you will be able to do.** Given a record of requests, find the overloaded shard, explain why it is overloaded, choose a fix, and state what that fix costs.

**Assumptions used throughout** (unless a case says otherwise):

- Every request costs the same amount of work.
- Each shard has one leader that serves its reads and writes.
- A shard's **capacity** is the most requests per second it can serve before requests pile up.

> [!question] Entry Prediction  
> A store uses hash partitioning over 4 shards. It holds 8 keys, exactly 2 per shard, all with values of the same size. Each shard can serve 400 requests/s. The whole system receives 1,000 requests/s.
>
> The average is 250 per shard. **Can you conclude that no shard is overloaded?** If one could be, would going to 8 shards surely fix it? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **No to both.** An average says nothing about how requests divide among keys. If one key receives 620 of the 1,000 requests, its shard receives at least 620, whether there are 4 shards or 8. All requests for one key go to the same place.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

A post goes viral. Here is one second of the **access log** (a record of the requests received), already counted by key. `likes:p42` is the like counter for the viral post.

| Key | Shard | Requests in 1 s |
| --- | --- | --- |
| `user:ana` | 0 | 60 |
| `user:ben` | 0 | 40 |
| `likes:p42` | 1 | 620 (600 writes, 20 reads) |
| `user:cho` | 1 | 50 |
| `user:dev` | 2 | 70 |
| `user:eli` | 2 | 45 |
| `user:fay` | 3 | 55 |
| `user:gus` | 3 | 60 |

You can run this script to do the sums. The `SHARD` table stands in for `stable_hash(key) % 4`, so that you can check every number by hand.

```python
SHARD = {"user:ana": 0, "user:ben": 0, "likes:p42": 1, "user:cho": 1,
         "user:dev": 2, "user:eli": 2, "user:fay": 3, "user:gus": 3}
REQS  = {"user:ana": 60, "user:ben": 40, "likes:p42": 620, "user:cho": 50,
         "user:dev": 70, "user:eli": 45, "user:fay": 55, "user:gus": 60}

load = {0: 0, 1: 0, 2: 0, 3: 0}
for key, n in REQS.items():
    load[SHARD[key]] += n          # every request follows its key

for shard, n in load.items():
    print(shard, n)
average = sum(load.values()) / len(load)
print("skew", max(load.values()) / average)
```

Output:

```plaintext
0 100
1 670
2 115
3 115
skew 2.68
```

Shard 1 receives 670 requests/s against a capacity of 400. The other three shards are far below it.

#### Step 2: Representation

```mermaid
flowchart LR
    H["likes:p42<br/>620 req/s"] --> S1["Shard 1<br/>670 req/s<br/>OVER capacity 400"]
    C["user:cho<br/>50 req/s"] --> S1
    A["2 other keys<br/>100 req/s"] --> S0["Shard 0<br/>100 req/s"]
    B["2 other keys<br/>115 req/s"] --> S2["Shard 2<br/>115 req/s"]
    D["2 other keys<br/>115 req/s"] --> S3["Shard 3<br/>115 req/s"]
```

#### Step 3: Name what you saw

- **Load skew** means requests are spread unevenly across shards. One way to measure it is busiest shard ÷ average shard. Here that is $670 / 250 = 2.68$, and $1.0$ would be perfectly even.
- A **hot key** is a single key that draws such a large share of requests that it dominates its shard's load. Here it is `likes:p42`.

#### Step 4: Abstract rule

Let $T$ be total requests per second, $S$ the number of shards, and $h$ the requests per second for the busiest single key. For **any** placement that keeps each key whole on one shard:

$$
\text{busiest shard load} \ge \max\left(h,\ \frac{T}{S}\right)
$$

The busiest shard cannot be below the average $T/S$, and the shard holding the heaviest key cannot be below $h$. Here $\max(620, 250) = 620 > 400$. **No choice of hash function can save this system** while the key stays whole and one shard serves it.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

A stable hash gives the same output for the same input every time. So `stable_hash("likes:p42") % 4` names the same shard for the first request and for the millionth.

Hashing spreads **different keys** across shards. It does not spread **requests for one key**. Placement is decided per key, but load arrives per request.

> [!question] Misconception 1: Predict  
> A teammate says: "Our range-partitioned store has hot spots. If we switch to hash partitioning, hot spots are gone." Which hot spots does the switch remove, and which survive?

> [!check]- Answer & Why  
> **Refute:** hashing removes hot spots caused by *many neighbouring keys* being busy together, because it scatters those neighbours. It does nothing for *one busy key*, as `likes:p42` shows: that store already used hashing.
>
> **Repair:** first ask whether the heat comes from many keys or from one. Only the first kind is cured by changing where whole keys go.

> [!question] Misconception 2: Predict  
> "Each shard holds 2 keys of equal size, so each shard does equal work." Which column of the log tests this claim?

> [!check]- Answer & Why  
> **Refute:** the request count does. Data is equal on all four shards, yet loads are 100, 670, 115 and 115.
>
> **Repair:** data size tells you how much disk a shard uses. Request rate, weighted by the cost of each request, tells you how busy it is. Measure both.

#### The fix for a write-hot key: key splitting

**Key splitting** stores one logical key as $N$ separate **sub-keys**:

- `likes:p42` becomes `likes:p42#0` through `likes:p42#3`.
- Each **write** picks one sub-key (say, at random) and increments only that one.
- Each **read** fetches all $N$ sub-keys and adds them up.

You have seen this shape in the grow-only counter, where each replica owns one slot and the value is the sum of the slots. Here the purpose is to spread load.

#### Worked example, step by step

The hot key has $W = 600$ writes/s and $R = 20$ reads/s. Choose $N = 4$.

1. **Divide the writes.** Each sub-key gets $600/4 = 150$, because each write touches only one.
2. **Do not divide the reads.** Each sub-key gets all 20, because every read needs every sub-key.
3. **Load per sub-key** is $150 + 20 = 170$.
4. **Place the sub-keys.** For this example, we checked that their hashes put one on each shard. Hashing does not promise that.
5. **Add the other traffic.**

| Shard | Other keys | Sub-key | New load |
| --- | --- | --- | --- |
| 0 | 100 | 170 | 270 |
| 1 | 50 | 170 | 220 |
| 2 | 115 | 170 | 285 |
| 3 | 115 | 170 | 285 |

Every shard is now under 400. The total rose from 1,000 to 1,060 because each of the 20 reads now costs 4 requests instead of 1.

In general, for one split key:

$$
\text{load per sub-key} = \frac{W}{N} + R \qquad \text{total work} = W + N \cdot R
$$

**Boundary condition: 4 sub-keys are not automatically 4 shards.** If each sub-key lands on a shard independently and uniformly, the chance that all four differ is $\frac{4}{4}\cdot\frac{3}{4}\cdot\frac{2}{4}\cdot\frac{1}{4} \approx 0.09$. Check where your sub-keys actually land.

#### Faded example

A video's view counter `views:v9` has $W = 900$ and $R = 30$. There are 3 shards with capacity 500 each. Other traffic on shards 0, 1 and 2 is 100, 80 and 120. The counter lives on shard 1.

**Step 1 (done for you):** shard 1 carries $80 + 930 = 1010$, so it is overloaded.

> [!question] Steps 2 and 3: your turn  
> 2. Does $N = 2$ work, with the two sub-keys on any two different shards?  
> 3. Try $N = 3$, one sub-key per shard. Give each shard's load and the extra total work.

> [!check]- Answer & Why  
> **N = 2 fails.** Each sub-key carries $450 + 30 = 480$. Even the least busy shard would reach $80 + 480 = 560 > 500$.
>
> **N = 3 works.** Each sub-key carries $300 + 30 = 330$, giving loads of **430, 410 and 450**. Total work goes from 1,230 to 1,290. The extra 60 is $(3-1) \times 30$: two added requests per read.

#### What splitting costs: ordering

Before splitting, one shard put every write to the key into one order. After splitting, there are $N$ separate logs and no single order across them.

A fundraiser total is split into sub-keys `c0` and `c1`. Donation A adds 5. Donation B adds 3 and starts only **after** A has finished.

```mermaid
sequenceDiagram
    participant R as Reader
    participant C0 as Shard of c0
    participant C1 as Shard of c1
    participant D as Donors
    R->>C0: read c0
    C0-->>R: 0
    D->>C0: A adds 5
    C0-->>D: ok, A finished
    D->>C1: B adds 3
    C1-->>D: ok, B finished
    R->>C1: read c1
    C1-->>R: 3
    Note over R: reports 0 + 3 = 3
```

> [!question] Predict  
> The reader reports 3. Was the fundraiser total ever 3? Would the same problem arise if every write added exactly 1?

> [!check]- Answer & Why  
> **It was never 3.** The true total went 0, then 5, then 8. The reader saw the later donation but missed the earlier one, so the read has no linearization point (no single instant at which its answer was true).
>
> **With only +1 writes, this cannot happen**, provided each sub-key read is itself linearizable. The sum lies between the total when the read began and the total when it ended. The total climbs one step at a time, so it equalled that sum at some instant in between. Unequal amounts let the total jump over values, and decreases break the argument too.

Splitting also removes the single place to run a rule over the **whole** value. One atomic compare-and-set on one sub-key cannot check "add only if the overall total is below the goal."

---

### Contrasting Cases

| Case | What the log shows | Fitting remedy | Added cost |
| --- | --- | --- | --- |
| Viral like counter | One key, mostly writes | Split the key | Reads touch $N$ sub-keys, and cross-write order is lost |
| Celebrity profile | One key, mostly reads | Add replicas and read from them | Reads may be stale, and every replica still applies every write |
| Keys starting with the current time, under range partitioning | Many different keys, all in the last range | Hash the keys | A time-range query must now ask every shard |
| **Non-example:** old photos on one shard | Much more data, ordinary request rate | No load fix needed (watch disk space) | None |

**Read-hot worked case.** A profile gets 4,000 reads/s and 10 writes/s, and each machine can serve 1,000 requests/s. With $C$ copies, each copy handles $4000/C + 10$. Four copies give 1,010, which is too many. Five give 810. The price is that a follower lagging behind the leader can return the old profile, even to the user who just edited it, unless you protect read-your-writes.

**Why splitting is wrong for read-hot keys.** Reverse the faded example to $W = 30$ and $R = 900$ with $N = 3$. Each sub-key carries $10 + 900 = 910$. The shard loads become 1,010, 990 and 1,030. The busiest shard is now **worse** than the original 1,010.

#### A diagnosis procedure

```mermaid
flowchart TD
    L["Count reads and writes per key"] --> P["Sum load per shard"]
    P --> Q{"Any shard over capacity?"}
    Q -- No --> N["No load fix needed yet"]
    Q -- Yes --> K{"One dominant key?"}
    K -- "No, many keys" --> M["Spread whole keys differently"]
    K -- Yes --> W{"Mostly reads or writes?"}
    W -- Reads --> RR["Replicas: accept or control staleness"]
    W -- Writes --> SP["Split: check reads and ordering needs"]
```

**Where this model breaks.** Counting requests misleads when costs differ, for example when one key's value is a thousand times larger than the others. Weigh each request by its cost. A log also describes only its own time window: today's hot key may be cold tomorrow, while a split key keeps its extra read cost.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening each explanation.

> [!question] 1. Mechanism recall  
> Explain why neither a better hash function nor more shards can push a whole hot key's load below its own request rate.

> [!check]- Answer & Why  
> A stable hash maps the same key to the same value every time, so every request for that key reaches the same shard. A different hash or more shards can change *which* shard that is, or move other keys away from it. The key's own $h$ requests/s stay together. This assumes one shard serves the whole key, with no extra read copies and no splitting.

> [!question] 2. Discrimination  
> Choose a remedy and name its cost.
>
> - (a) One key: 8,000 reads/s, 2 writes/s.
> - (b) One key: 8,000 "+1" writes/s, 2 reads/s.
> - (c) Range partitioning by order time: 5,000 new orders/s, each a different key, all on the last shard.

> [!check]- Answer & Why
>
> - **(a) Replicas.** Reads can be served by several copies. The cost is possible stale reads. Splitting would send all 8,000 reads to every sub-key.
> - **(b) Splitting.** Writes divide by $N$. The cost is $N$ requests per read, which is small at 2 reads/s. Replicas would not help, since each one applies every write.
> - **(c) Hash partitioning.** The heat comes from many adjacent keys. The cost is that queries over a time range must ask every shard.

> [!question] 3. Novel transfer: find the bug  
> A split counter sends each "+1" to a **random** sub-key. Each shard durably remembers the request IDs it has applied and ignores repeats. Clients retry after a timeout using the same ID. Produce a trace that counts one like twice, then repair the design.

> [!check]- Answer & Why  
> **Trace:** the client sends request `r7` to sub-key 2. That shard applies it and records `r7`. The reply is lost and the client times out. The retry picks sub-key 0, whose shard has never seen `r7`, so it applies the increment again.
>
> **Why:** deduplication was correct only within one shard, and splitting let a retry change shards.
>
> **Repair:** pick the sub-key as `stable_hash(request_id) % N`. A retry then returns to the same sub-key, while different request IDs still spread out. This assumes $N$ does not change between the first attempt and the retry.

> [!question] 4. Defend against a reviewer  
> You split 100 concert seats into 4 sub-keys of 25. Each sale atomically checks and decrements one sub-key, never going below 0. A reviewer says, "This will oversell." Respond, and concede anything you must.

> [!check]- Answer & Why  
> **It cannot oversell** through these sales: each sub-key permits at most 25, so all four permit at most 100. The invariant "sold ≤ 100" follows from four local invariants.
>
> **Concede:** a buyer sent to an empty sub-key can be told "sold out" while other sub-keys still have seats. Trying the others fixes many such cases but adds requests, mostly near sell-out when traffic may be heaviest. The design also gives no single sale order across sub-keys.

> [!question] 5. Spiral link: hashing and modulo placement  
> Four sub-keys have stable hash values 12, 17, 22 and 29. There are 4 shards, numbered by `hash % 4`, with other traffic of 100, 50, 115 and 115. Each sub-key carries 170 requests/s. Find every shard's load.

> [!check]- Answer & Why  
> The remainders are **0, 1, 2 and 1**. Loads are **270, 390, 285 and 115**.
>
> Two sub-keys collide on shard 1 and shard 3 receives none. The system is still under a capacity of 400, but only just. "Split 4 ways" does not guarantee "spread over 4 machines."

---

### Retention Anchors

**Primitives**

- **Load skew:** uneven requests across shards.
- **Hot key:** one key that dominates its shard's load.
- **Key splitting:** one logical key stored as $N$ sub-keys, written one at a time and read all together.

**Causal edges**

- Same key → same hash → same shard → one key's requests stay together.
- Splitting → writes per sub-key fall to $W/N$, but each sub-key still receives all $R$ reads.
- Separate sub-keys → no single order or whole-value atomic check.
- Replicas → more read capacity, with a risk of staleness and no spreading of writes.

**Refuted misconceptions**

- "Hashing eliminates hot spots." It spreads different keys, not requests for one key.
- "Equal data means equal load." Load follows requests and their cost.
