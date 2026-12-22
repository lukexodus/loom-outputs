## Key Ranges Versus Hashes

### Advance Organizer

So far, every **replica** (a copy of the data on its own machine) has held *all* the data. Followers receive the leader's log and apply it, so each one ends up with the same complete state.

That leaves a problem. What if the data no longer fits on one machine, or one leader cannot process all the writes? More copies do not help, because each copy still stores everything and applies every write.

The answer is to **cut the data into pieces**. This unit covers how to decide which piece a key belongs to, and what that choice does to your reads.

```mermaid
flowchart LR
    A[All data on one leader] --> B[Copy it: replication]
    A --> C[Cut it: partitioning]
    C --> D[Key-range rule]
    C --> E[Hash rule]
    D --> F[Which shards does a query touch?]
    E --> F
```

**Two refreshers**

- **Hashing and modulo placement (ch00.it11):** a stable hash function turns a key into a number that is the same every time and on every machine, and `number mod P` picks one of `P` buckets.
- **Log shipping (ch03.it01):** a leader appends each write to its log and sends the log entries to followers, which apply them in the same order.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Partition (shard)** | One piece of the data. Each key belongs to exactly one piece. |
| **Partition key** | The part of a record used to decide its shard |
| **Point query** | "Give me the record with this exact key" |
| **Range query (scan)** | "Give me every record with a key from `lo` up to `hi`" |
| `[lo, hi)` | Includes `lo`, stops just before `hi` |

⚠️ A **partition (shard)** is a deliberate slice of data. A **network partition** is a failure that stops machines from talking. They share a word and nothing else. This unit says **shard** for the slice.

---

> [!question] Entry Prediction  
> A directory of surnames is split across 3 shards. You can use one of two rules:
>
> - **Rule R:** shard by alphabet section (A–C, D–M, N–Z).
> - **Rule H:** shard by `hash(surname) mod 3`.
>
> For each rule, can one shard answer (a) "look up Garcia", and (b) "list all surnames from B up to D"? Write down four yes/no answers before going on.

> [!check]- Answer & Why
>
|  | Rule R | Rule H |
| --- | --- | --- |
| (a) look up Garcia | Yes | Yes |
| (b) surnames from B up to D | Yes | No, ask all 3 |
>
> Both rules let you compute where one *known* key lives. Only Rule R keeps *neighboring* keys together, so only Rule R knows where the unknown keys between B and D must be.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

Nine surnames, three shards named S0, S1 and S2. The hash values below are **toy numbers** standing in for the output of a real stable hash.

| Surname | Toy hash `h` | `h mod 3` |
| --- | --- | --- |
| Abad | 17 | 2 |
| Bautista | 42 | 0 |
| Cruz | 10 | 1 |
| Dizon | 27 | 0 |
| Garcia | 35 | 2 |
| Lopez | 58 | 1 |
| Reyes | 64 | 1 |
| Santos | 81 | 0 |
| Torres | 23 | 2 |

**Key-range partitioning:** keep keys in sorted order and give each shard one unbroken interval. The cut points are called **boundaries**. Here they are `"D"` and `"N"`.

**Hash partitioning:** hash the key first, then place it using the hash. Here that means `h(key) mod 3`.

#### Step 2: Representational

```mermaid
flowchart TB
    subgraph KR[Key-range: sorted neighbors stay together]
        R0["S0: start up to D<br/>Abad, Bautista, Cruz"]
        R1["S1: D up to N<br/>Dizon, Garcia, Lopez"]
        R2["S2: N to end<br/>Reyes, Santos, Torres"]
    end
    subgraph HP[Hash mod 3: sorted neighbors are scattered]
        H0["S0: remainder 0<br/>Bautista, Dizon, Santos"]
        H1["S1: remainder 1<br/>Cruz, Lopez, Reyes"]
        H2["S2: remainder 2<br/>Abad, Garcia, Torres"]
    end
```

#### Worked Example: three queries

**Query 1: `get("Garcia")`**

- *Key-range:* `"D" ≤ "Garcia" < "N"`, so ask **S1 only**. The boundaries tell you this.
- *Hash:* `35 mod 3 = 2`, so ask **S2 only**. The calculation tells you this.

**Query 2: `scan("B", "D")`**, meaning every surname in `[B, D)`

- *Key-range:* the whole interval lies before `"D"`, so ask **S0 only**. It returns Bautista and Cruz.
- *Hash:* Bautista is on S0 and Cruz is on S1. More importantly, the client **does not know which surnames exist** between B and D, so it cannot work out which hashes to compute. It must ask **S0, S1 and S2**.

**Query 3: `scan("C", "H")`**

- *Key-range:* the interval crosses the boundary `"D"`, so ask **S0 and S1**. It never reaches `"N"`, so S2 is skipped.
- *Hash:* ask **all three**.

#### Step 3: Abstract

**The placement invariant** (a safety property):

$$
\text{for every key } k, \text{ exactly one shard owns } k
$$

|  | Point query for `k` | Range query `[lo, hi)` |
| --- | --- | --- |
| **Key-range**, shard owns `[a, b)` | The one shard with $a \le k < b$ | Every shard with $lo < b$ **and** $a < hi$: one, some or all |
| **Hash** | Shard $h(k) \bmod P$ | In general, all `P` shards |

Here `P` is the number of shards.

---

### First-Principles Mechanism & Misconceptions

#### Why the two rules behave differently

A range query is a question about **order**: which keys sit between these two?

- Key-range placement **preserves order**. Keys close in sorted order are usually in the same shard, and the boundaries say which shards cover any interval.
- A hash function **discards order on purpose**. Knowing `Bautista < Cruz` tells you nothing about `h(Bautista)` and `h(Cruz)`.

What hashing gives in return is that you never have to choose boundaries. You pick `P`, and the calculation places every key, including keys you have never seen.

#### Misconception: "We can partition *or* replicate"

**Predict.**

> [!question] Commit first  
> You split the directory into 3 shards, one machine each, with no copies. The machine holding S1 dies. Which surnames can you still read? Did partitioning protect Dizon, Garcia and Lopez?

> [!check]- Answer & Why  
> You can read S0 and S2. Dizon, Garcia and Lopez are **unavailable** until that machine recovers, and lost if its disk is destroyed. Each of them existed in exactly one place. Partitioning limited *how much* one crash took away, but protected none of it.

**Refute.** The two techniques answer different questions:

- **Partitioning:** *which subset* of keys does this group of machines hold?
- **Replication:** *how many copies* of that subset exist?

You normally use both. **Each shard is replicated**, with its own leader, followers and log.

**Repair.**

```mermaid
flowchart LR
    subgraph S0[Shard S0: own Raft group]
        L0[Leader on node 1] --> F0a[Follower on node 2]
        L0 --> F0b[Follower on node 3]
    end
    subgraph S1[Shard S1: own Raft group]
        L1[Leader on node 2] --> F1a[Follower on node 1]
        L1 --> F1b[Follower on node 3]
    end
    subgraph S2[Shard S2: own Raft group]
        L2[Leader on node 3] --> F2a[Follower on node 1]
        L2 --> F2b[Follower on node 2]
    end
```

#### Failure trace: node 2 crashes

| Time | S0 (leader node 1) | S1 (leader node 2) | S2 (leader node 3) |
| --- | --- | --- | --- |
| t0 | term 7, serving | term 4, serving | term 5, serving |
| t1 | loses one follower, 2 of 3 alive | **leader dies** | loses one follower, 2 of 3 alive |
| t2 | still commits | followers time out; `put(Garcia)` waits | still commits |
| t3 | term 7 | node 3 wins election, **term 5** | term 5 |
| t4 | still commits | commits with nodes 1 and 3 | still commits |

(This trace uses key-range placement, so Garcia is on S1.)

Only S1 holds an election. Terms, logs and commit indexes belong to **a shard's replica group**, not to the whole database.

If node 2 is instead cut off by a network partition, its old S1 leader may still *believe* it leads. It cannot commit, because it lacks a majority. It could serve a **stale read** unless reads use ReadIndex or a valid lease. The protection comes from S1's consensus rules, not from sharding.

#### Boundary conditions: where the simple prediction breaks

**1. The rule only helps queries on the partition key.** If the directory is sharded by surname and you ask "who has phone number 555?", neither rule tells you where to look. With the tools so far, you check every shard.

**2. Small, listable ranges under hashing.** If keys are whole numbers, `[101, 103)` can only contain 101 and 102. You may hash both and ask only their shards. This stops helping when the range is huge or the keys cannot be listed, such as surnames.

**3. "Sorted order" means the store's order.** As text, `"10"` sorts before `"9"`. In Python's default string order, `"de Leon"` sorts after `"Torres"` because lowercase letters come after uppercase ones.

**4. The hash must be stable.** Python's built-in `hash()` for strings normally changes between program runs. Using it for placement could write a key to one shard and later look for it on another.

**5. Boundaries must have no gaps or overlaps** (see the non-example below).

**6. Two shards means two independent logs.** Under key-range placement:

| Step | Event |
| --- | --- |
| 1 | A reader scanning everything reads S0. It has no "Aquino". |
| 2 | A client writes "Aquino" to S0. The write completes. |
| 3 | The same client then writes "Uy" to S2. The write completes. |
| 4 | The reader reads S2 and sees "Uy". |

The result contains the **later** write but not the **earlier** one, a combination that never existed in the database. Each shard can be linearizable while a read spanning shards is still not one snapshot. Hash placement has the same problem.

#### Run it yourself

```python
H = {"Abad": 17, "Bautista": 42, "Cruz": 10, "Dizon": 27, "Garcia": 35,
     "Lopez": 58, "Reyes": 64, "Santos": 81, "Torres": 23}
RANGES = [("", "D"), ("D", "N"), ("N", "\uffff")]   # [low, high) per shard
P = 3

def range_point(k):
    return [s for s, (a, b) in enumerate(RANGES) if a <= k < b]

def range_scan(lo, hi):
    return [s for s, (a, b) in enumerate(RANGES) if lo < b and a < hi]

def hash_point(k):
    return [H[k] % P]

def hash_scan(lo, hi):
    return list(range(P))   # unknown keys could be on any shard

print("get Garcia", range_point("Garcia"), hash_point("Garcia"))
for lo, hi in [("B", "D"), ("C", "H")]:
    print("scan", lo, hi, range_scan(lo, hi), hash_scan(lo, hi))
```

Expected output (key-range shards first, then hash shards):

```text
get Garcia [1] [2]
scan B D [0] [0, 1, 2]
scan C H [0, 1] [0, 1, 2]
```

---

### Contrasting Cases

| Case | What you do | Better fit | Why |
| --- | --- | --- | --- |
| **A.** Directory with "show surnames starting with M" | Range query | Key-range | Matching keys are adjacent, so few shards are asked |
| **B.** Login sessions fetched by random session ID | Point queries only | Hash works well | No one asks for "sessions between X and Y", so order has no value |
| **C.** Library books fetched by call number, plus "browse this shelf section" | Both | Key-range | Point queries cost one shard either way; browsing benefits from order |

**Non-examples**

| Design | Why it is not a correct partitioning |
| --- | --- |
| 3 machines, each storing all 9 surnames | This is **replication only**. Nothing was cut. |
| Shards `[start, "E")` and `["D", end)` | "Dizon" has **two owners**. Writes could go into two independent logs and disagree. |
| Shards `[start, "D")` and `["E", end)` | "Dizon" has **no owner**. |

One storage detail a hostile reviewer may raise: in the 3-node diagram above, every node holds a replica of every shard, so each still stores all 9 keys. With 3 copies of 3 shards spread over **9** nodes, each node stores only 3 keys. Sharding reduces per-node storage only when there are more nodes than copies.

#### Faded Example

Keys 101–106, three shards.

- Key-range: S0 `[start, 103)`, S1 `[103, 105)`, S2 `[105, end)`
- Hash values: 101→14, 102→21, 103→8, 104→31, 105→45, 106→52

**Done for you:** key-range placement is S0 = {101, 102}, S1 = {103, 104}, S2 = {105, 106}.

> [!question] Your turn
>
> 1. Place all six keys using `h mod 3`.
> 2. Which shards does `get(103)` touch under each rule?
> 3. Which shards does `scan(101, 103)` touch under each rule?
> 4. Which shards does `scan(102, 106)` touch under key-range?

> [!check]- Answer & Why
>
> 1. S0 = {102, 105}, S1 = {104, 106}, S2 = {101, 103}. The remainders for 101 to 106 are 2, 0, 2, 1, 0, 1.
> 2. Key-range: **S1**, because `103 ≤ 103 < 105`. Hash: **S2**, because `8 mod 3 = 2`.
> 3. Key-range: **S0 only**. S1 starts at 103, and the query stops before 103. Hash: **all three** by the general rule. Since these are whole numbers, you could instead hash 101 and 102 and ask only S2 and S0.
> 4. **All three.** Key-range does not promise that a range query stays on one shard. It promises that only shards overlapping the range are asked.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Under hash partitioning, only two existing keys match a range query. Why might the client still have to ask every shard?

> [!check]- Answer & Why  
> Hashing destroys key order, so matching keys can be on any shard. The client also does not know beforehand which keys exist in the range, so it cannot compute their hashes. A small result does not mean few shards.

> [!question] 2. Discrimination  
> Classify each design as partitioning, replication or both. Then say what becomes unavailable when one machine crashes.
>
> - (i) 3 machines, each holds all keys, with Raft
> - (ii) 3 machines, each holds a different third, no copies
> - (iii) 9 machines, three Raft groups of three, one third of the keys per group

> [!check]- Answer & Why
>
> - (i) **Replication only.** No data becomes unavailable for long, since 2 of 3 form a majority. There is a pause if the leader was the one that died.
> - (ii) **Partitioning only.** That machine's third is unavailable.
> - (iii) **Both.** At most one group loses one member and keeps a majority. If it lost its leader, only that shard pauses for an election.
>
> Replication decides whether a shard survives a crash. Partitioning decides how the keys are divided.

> [!question] 3. Novel transfer: defend a design  
> A chat system stores messages with the key `(room, time)`. It picks the shard by hashing **only the room**, and each shard keeps its messages sorted by `(room, time)`. How many shards does each query touch?
>
> - (a) one message, given room and time
> - (b) room 7, from 09:00 up to 10:00
> - (c) every room, from 09:00 up to 10:00
> - (d) everything user Ana wrote
>
> A reviewer says, "You use hashing, so your range queries must hit every shard." Reply in two sentences.

> [!check]- Answer & Why
>
> - (a) **One**: the room is known, so hash it.
> - (b) **One**: every message of room 7 is on one shard, and within it they are sorted by time.
> - (c) **All**: the rooms are spread by their hashes.
> - (d) **All**: the author is not part of the partition key.
>
> A sample defense: "Order is lost only for the part of the key that is hashed, and we hash the room but not the time. A time range within one room therefore goes to one shard, though time ranges across rooms and searches by author do ask every shard."
>
> A strong defense concedes (c) and (d). It should also make clear that this design does nothing to replicate data, so each shard still needs copies.

> [!question] 4. Spiral link: log shipping  
> Each shard has one leader and followers with **asynchronous** acknowledgement, and no consensus protocol. S1's leader confirms `put(Lopez)` to the client, then dies before shipping that entry. A follower is promoted. What is lost, and would hashing instead of key ranges have prevented it?

> [!check]- Answer & Why  
> The acknowledged write to Lopez is missing from the new leader's history. This is the asynchronous data-loss window. Changing the placement rule would only change *which shard* holds Lopez. The fix belongs to replication, for example acknowledging only after the entry is committed by a majority under a consensus protocol.

---

### Retention Anchors

**Primitives**

- **Shard:** one slice of the data; each key has exactly one owning shard.
- **Key-range:** contiguous slices of sorted keys, separated by boundaries.
- **Hash:** `h(partition key) mod P` picks the shard.

**Causal edges**

- Order preserved → a range query asks only the overlapping shards.
- Order discarded → a range query over unknown keys asks every shard.
- Known partition key → a point query asks one shard under either rule.
- Each shard has its own replica group → its own leader, term and log.
- Separate logs → a read across shards is not automatically one snapshot.

**Refuted**

- ✗ "Partitioning and replication are alternatives." They are independent, and are usually combined.
- ✗ "Key-range means a range query hits one shard." It hits every shard the range overlaps.

**Next:** ch08.it02, Skew and Hot Keys.
