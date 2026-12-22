## Rebalancing and Consistent Hashing

### Advance Organizer

**Goal.** Write a ring lookup from a blank file, then count how many keys move when a node joins under three placement schemes: `mod N`, a hash ring, and a fixed partition count.

**Prerequisites**

- **Hash and modulo placement:** a stable hash turns a key into the same integer every time, and `h % N` picks one of `N` buckets.
- **Key ranges versus hashes:** range partitioning keeps neighbouring keys together, while hash partitioning scatters them to spread load.

**Terms used here**

| Term | Meaning |
| --- | --- |
| Node | One server that stores some of the data |
| Owner | The node currently responsible for a key |
| Rebalancing | Changing owners, and moving the data to match, when nodes join or leave |
| Moved key | A key whose owner after the change differs from its owner before |

**Key movement** is the number (or fraction) of moved keys. It matters because each moved key is data to copy over the network.

**When this applies:** a hash-partitioned store whose set of nodes changes.

> [!question] Entry Prediction  
> Three nodes place keys with `h % 3`. A fourth joins and the rule becomes `h % 4`. The new node's fair share is one quarter of the keys.
>
> 1. What fraction of keys changes owner?
> 2. Does any key move between two of the *old* nodes?

> [!check]- Answer & Why
>
> 1. About **three quarters**, three times the fair share.
> 2. **Yes.** Changing the divisor changes the remainder for most keys, including keys that have no reason to involve the new node. The worked example counts this exactly.

### Conceptual Why + Worked Example

**Setup.** There are 12 keys. To keep the arithmetic visible, each key is named by its toy hash value:

`8, 14, 22, 31, 37, 47, 52, 60, 77, 90, 93, 99`

Nodes A, B and C exist. Node D joins. The best any balanced scheme can do is move only D's fair share, about 3 of 12 keys.

#### Scheme 1: `mod N`

Nodes are numbered A=0, B=1, C=2, D=3.

| Key hash | 8 | 14 | 22 | 31 | 37 | 47 | 52 | 60 | 77 | 90 | 93 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Before, `h % 3` | C | C | B | B | B | C | B | A | C | A | A | A |
| After, `h % 4` | A | C | C | D | B | D | A | A | B | C | B | D |
| Moved? | ✔ |  | ✔ | ✔ |  | ✔ | ✔ |  | ✔ | ✔ | ✔ | ✔ |

**Result:** 9 of 12 keys move (75%). Only 3 of those go to D. The other **6 shuffle between old nodes**, which is pure waste.

**Why.** A key stays only if `h % 3 == h % 4`. The pair of remainders repeats every $3 \times 4 = 12$ hash values, and they agree only when `h % 12` is 0, 1 or 2. So 3/12 stay. For any change from $N$ to $N+1$ nodes with evenly spread hashes:

$$
\text{fraction moved} = \frac{N}{N+1}
$$

The bigger the cluster, the worse this gets. Going from 99 to 100 nodes moves 99% of the keys.

#### Scheme 2: Hash ring

**Idea.** Stop dividing by the number of nodes. Treat hash positions as a circle (here 0 to 99). Each node is placed at one or more points on it, found in real systems by hashing the node's name. Each point is a **token**.

**Ownership rule:** a key belongs to the first token **at or after** its position, going clockwise. Past the last token, wrap to the first.

So each token owns the **arc** (stretch of circle) from just after the previous token up to itself.

A node holding several tokens is said to have **virtual nodes**: one machine appears at several places on the ring.

| Node | Tokens |
| --- | --- |
| A | 10, 55 |
| B | 25, 80 |
| C | 40, 95 |
| D (joining) | 18, 68 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 420" width="100%" role="img" aria-label="Hash ring with node D joining (svg_diagram)">  
<title>Hash ring: node D takes two arcs from node B (svg_diagram)</title>  
<g fill="none" stroke="currentColor">  
<circle cx="260" cy="220" r="140" stroke-width="1.5" opacity="0.5" />  
<path d="M342.3 106.7 A140 140 0 0 1 386.7 160.4" stroke-width="8" />  
<path d="M216.7 353.1 A140 140 0 0 1 133.3 279.6" stroke-width="8" />  
<line x1="260" y1="73" x2="260" y2="87" stroke-width="2" />  
</g>  
<g fill="currentColor">  
<rect x="336.3" y="100.7" width="12" height="12" />  
<rect x="394" y="214" width="12" height="12" />  
<rect x="336.3" y="327.3" width="12" height="12" />  
<rect x="210.7" y="347.1" width="12" height="12" />  
<rect x="120.9" y="170.7" width="12" height="12" />  
<rect x="210.7" y="80.9" width="12" height="12" />  
<circle cx="327.4" cy="97.3" r="3.5" />  
<circle cx="367.9" cy="130.8" r="6" />  
<circle cx="397.5" cy="193.8" r="3.5" />  
<circle cx="390.2" cy="271.5" r="3.5" />  
<circle cx="362.1" cy="315.9" r="3.5" />  
<circle cx="286.2" cy="357.5" r="3.5" />  
<circle cx="242.5" cy="358.9" r="3.5" />  
<circle cx="177.7" cy="333.3" r="6" />  
<circle cx="121.1" cy="202.5" r="3.5" />  
<circle cx="177.7" cy="106.7" r="3.5" />  
<circle cx="200.4" cy="93.3" r="3.5" />  
<circle cx="251.2" cy="80.3" r="3.5" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="3 2">  
<rect x="379.7" y="153.4" width="14" height="14" />  
<rect x="126.3" y="272.6" width="14" height="14" />  
</g>  
<g fill="currentColor" font-size="14" font-weight="bold" text-anchor="middle">  
<text x="362" y="86">A@10</text>  
<text x="432" y="148">D@18 new</text>  
<text x="434" y="225">B@25</text>  
<text x="364" y="363">C@40</text>  
<text x="207" y="386">A@55</text>  
<text x="90" y="303">D@68 new</text>  
<text x="95" y="170">B@80</text>  
<text x="205" y="62">C@95</text>  
<text x="260" y="62">0</text>  
</g>  
<g fill="currentColor" font-size="11" text-anchor="middle">  
<text x="317" y="121">8</text>  
<text x="351" y="149">14</text>  
<text x="376" y="202">22</text>  
<text x="370" y="267">31</text>  
<text x="346" y="305">37</text>  
<text x="282" y="340">47</text>  
<text x="245" y="341">52</text>  
<text x="191" y="320">60</text>  
<text x="143" y="209">77</text>  
<text x="191" y="128">90</text>  
<text x="210" y="117">93</text>  
<text x="253" y="106">99</text>  
<text x="260" y="215" font-size="13">clockwise = increasing</text>  
<text x="260" y="233" font-size="13">thick arcs change owner</text>  
</g>  
</svg>

**Lookup code.** Build it from the rule: scan tokens in order, return the first one that is not behind the key, and otherwise wrap.

```python
def owner_ring(ring, pos):
    # ring: list of (position, node) pairs, SORTED by position
    for token_pos, node in ring:
        if token_pos >= pos:      # first token at or after the key
            return node
    return ring[0][1]             # past the last token: wrap around

old_ring = sorted([(10,"A"), (55,"A"), (25,"B"), (80,"B"), (40,"C"), (95,"C")])
new_ring = sorted(old_ring + [(18,"D"), (68,"D")])

keys = [8, 14, 22, 31, 37, 47, 52, 60, 77, 90, 93, 99]
moved = 0
for k in keys:
    if owner_ring(old_ring, k) != owner_ring(new_ring, k):
        moved += 1
print(moved)   # 2
```

**Trace**

| Key hash | 8 | 14 | 22 | 31 | 37 | 47 | 52 | 60 | 77 | 90 | 93 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Before | A | **B** | B | C | C | A | A | **B** | B | C | C | A (wrap) |
| After | A | **D** | B | C | C | A | A | **D** | B | C | C | A (wrap) |

**Result:** 2 of 12 keys move, both **to D**.

**Why.** A new token cuts one existing arc in two. Only the first piece changes owner, and it goes to the new node. Every other arc is untouched, so no key moves between old nodes.

**But look at the balance.** Before the join each node held 4 keys. Afterwards: A=4, B=2, C=4, D=2. Both of D's tokens landed in B's arcs, so A and C gave up nothing. With few tokens, arc lengths are lumpy (A 30%, B 19%, C 30%, D 21% of the circle). With many tokens per node, each node gets many small arcs, the lumps tend to average out, and a newcomer takes slivers from everyone.

#### Scheme 3: Fixed partition count

**Idea.** Choose a number of partitions `P` once, much larger than the number of nodes, and never change it. Placement now takes two steps.

```mermaid
flowchart LR
    K["key hash h"] -->|"h % P, never changes"| S["partition 0 to 11"]
    S -->|"owner[p], edited on rebalance"| N["node A, B, C or D"]
```

The `fixed partition count` keeps the divisor constant, so a key never changes partition. Rebalancing reassigns **whole partitions** between nodes.

```python
P = 12                                       # fixed for the life of the system
owner = {p: "ABC"[p % 3] for p in range(P)}  # partition number -> node name
new_owner = dict(owner)                      # a copy, to compare old with new
for p in [9, 10, 11]:                        # D takes one from each old node
    new_owner[p] = "D"
# owner of a key with hash h:  owner[h % P]  before,  new_owner[h % P]  after
```

| Node | Partitions before | Partitions after | Moved key |
| --- | --- | --- | --- |
| A | 0, 3, 6, 9 | 0, 3, 6 | 93 (partition 9) |
| B | 1, 4, 7, 10 | 1, 4, 7 | 22 (partition 10) |
| C | 2, 5, 8, 11 | 2, 5, 8 | 47 (partition 11) |
| D | none | 9, 10, 11 | receives all three |

**Result:** 3 of 12 keys move (25%), exactly the fair share, all to D.

**Why.** You choose *which* partitions move, so balance no longer depends on where random tokens happen to land. The price is that `P` must be chosen early. With `P = 12`, a 13th node would receive nothing. A very large `P` adds bookkeeping for every partition. Redis Cluster is a real example, with 16,384 fixed "hash slots".

#### Side by side

| Scheme (3 → 4 nodes) | Keys moved | Between old nodes | Balance afterwards |
| --- | --- | --- | --- |
| `mod N` | 9/12 | 6 | 3, 3, 3, 3 |
| Ring, 2 tokens per node | 2/12 | 0 | 4, 2, 4, 2 |
| Fixed, `P = 12` | 3/12 | 0 | 3, 3, 3, 3 |

The schemes place keys differently even *before* D joins, so compare movement and balance, not which node holds a given key.

#### Run it at scale

Save as `ring.py` and run `python3 ring.py`. `bisect_left` performs the same "first token at or after" search by repeatedly halving the sorted list, which is much faster than scanning. `% len(ring)` does the wrap.

```python
import hashlib
from bisect import bisect_left

def h(s):   # stable hash: same answer in every process
    return int.from_bytes(hashlib.sha256(s.encode()).digest()[:8], "big")

def build_ring(nodes, v):    # v tokens per node
    return sorted((h(f"{n}#{i}"), n) for n in nodes for i in range(v))

def ring_owners(keys, ring):
    positions = [p for p, _ in ring]
    return [ring[bisect_left(positions, k) % len(ring)][1] for k in keys]

def report(label, before, after):
    moved = sum(b != a for b, a in zip(before, after))   # True counts as 1
    load = {}
    for n in after:
        load[n] = load.get(n, 0) + 1
    worst = max(load.values()) / (len(after) / len(load))
    print(f"{label:<14} moved {moved/len(after):6.1%}   busiest/average {worst:.2f}")

keys = [h(f"user:{i}") for i in range(100_000)]
old, new = ["A", "B", "C"], ["A", "B", "C", "D"]

report("mod N", [old[k % 3] for k in keys], [new[k % 4] for k in keys])
for v in (1, 10, 100, 1000):
    report(f"ring V={v}", ring_owners(keys, build_ring(old, v)),
                          ring_owners(keys, build_ring(new, v)))

P = 1024
owner = {p: old[p % 3] for p in range(P)}
before = [owner[k % P] for k in keys]
for _ in range(P // 4):   # D takes partitions from whoever holds the most
    held = {n: [p for p in owner if owner[p] == n] for n in old}
    donor = max(old, key=lambda n: len(held[n]))
    owner[held[donor][-1]] = "D"
report(f"fixed P={P}", before, [owner[k % P] for k in keys])
```

Output:

```text
mod N          moved  75.1%   busiest/average 1.01
ring V=1       moved   7.2%   busiest/average 1.82
ring V=10      moved  19.1%   busiest/average 1.43
ring V=100     moved  23.8%   busiest/average 1.10
ring V=1000    moved  25.1%   busiest/average 1.03
fixed P=1024   moved  24.9%   busiest/average 1.01
```

`V=1` moves very little only because D received a tiny arc. **Low movement without balance is not success.**

#### Misconception 1: "Consistent hashing balances load perfectly"

The ring (**consistent hashing**) limits movement. It does not guarantee balance.

- **Arcs are uneven.** In this run, even 100 tokens per node leaves the busiest node 10% above average.
- **Keys are not equally popular.** This is the hot-key problem from the skew unit. With 10 nodes, suppose one key gets 30% of requests and the rest spread evenly. Its owner serves $30 + 70/10 = 37\%$, which is 3.7 times the average. One key has one position, so no number of tokens divides it. Key splitting can, at the cost of combining the pieces on reads.

#### Misconception 2: "Rebalancing is free once the new assignment is computed"

Computing new owners takes milliseconds. **Moving the data does not.** Take 3 nodes with 600 GB each (1,800 GB), add a fourth, and cap copy traffic at 100 MB/s in total:

| Scheme | Data to copy | Time |
| --- | --- | --- |
| `mod N` | 3/4 × 1,800 = 1,350 GB | 13,500 s = 225 min |
| Ring (well balanced) or fixed | 1/4 × 1,800 = 450 GB | 4,500 s = 75 min |

Clients keep writing during that time. This is the failure when ownership switches too early:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Node A, old owner
    participant D as Node D, new owner
    Note over A: partition 9 holds x = 1
    A->>D: copy of partition 9 with x = 1
    C->>A: write x = 2
    A-->>C: ok
    Note over A,D: ownership switches to D
    C->>D: read x
    D-->>C: x = 1, acknowledged write is missing
```

**Safety property:** every acknowledged write is still visible after the move. A safer order:

1. Note A's current log position, then copy the data as of that position.
2. D replays A's later log entries until it has nearly caught up.
3. A stops accepting writes for partition 9 (a brief pause).
4. D replays the remaining entries and makes them durable.
5. Switch ownership to D.
6. Only then delete A's copy.

Step 2 finishes only if D applies entries faster than new writes arrive. Step 3 assumes A hears and obeys "stop". A paused or cut-off A may not, which is the problem the next unit takes up.

### Faded Example

The cluster now has A, B, C and D. **Node B is retired.** Fill in each gap before opening the key. Each scheme starts from its own "after D joined" state.

> [!question] Step 1: Repair the ring lookup and predict the movement
>
> 
>
```python
def owner_ring(ring, pos):
    for token_pos, node in ring:
        if ______________:
            return node
    return ______________
```
>
> The ring before is `10A, 18D, 25B, 40C, 55A, 68D, 80B, 95C`.  
> Write the ring after B leaves. Which keys move, to which node, and what does each node hold afterwards?

> [!check]- Answer & Why  
> Blanks: `token_pos >= pos` and `ring[0][1]`.
>
> Ring after: `10A, 18D, 40C, 55A, 68D, 95C`.
>
> Keys **22 and 77** move, **both to C**, because C holds the next token after both of B's old tokens. Holdings: A=4, C=6, D=2.
>
> Only the departed node's keys move, which is optimal movement. The balance is poor because with two tokens per node, B had only two "next neighbours", and both were C.

> [!question] Step 2: Fixed partitions  
> B owns partitions 1, 4 and 7. A, C and D own three each.
>
> 
>
```python
for p, node in [(1, ___), (4, ___), (7, ___)]:
    new_owner[p] = node
```
>
> How many of the 12 keys move?

> [!check]- Answer & Why  
> One valid fill is `"A"`, `"C"`, `"D"`. Any order that gives each survivor exactly one partition works.
>
> **3 keys** move (37, 52 and 31), and each survivor ends with 4 partitions. Nothing else changes, because no other dictionary entry was edited.

> [!question] Step 3: `mod N`  
> The survivors are renumbered `"ACD"`, so the rule goes from `"ABCD"[h % 4]` to `"ACD"[h % 3]`. How many keys move, and how many of those *had* to move?

> [!check]- Answer & Why
>
| Key hash | 8 | 14 | 22 | 31 | 37 | 47 | 52 | 60 | 77 | 90 | 93 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Before | A | C | C | D | B | D | A | A | B | C | B | D |
| After | D | D | C | C | C | D | C | A | D | A | A | A |
>
> **9 keys move.** Only **3** had to (37, 77 and 93, which were on B). The other 6 moved because both the divisor and the numbering changed.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| Hash is not stable. Python's built-in `hash()` of a string normally differs between runs | A restart silently changes owners, so stored data appears missing | Use a fixed hash function such as SHA-256 |
| Two processes hold different node or token lists | They disagree on the owner, and both may accept writes for one key | Require agreement on ownership (next unit) |
| Wrap-around omitted | Keys past the last token get no owner | Return the first token's node |
| Data is partitioned by key range | These schemes hash away key order | Split or move ranges instead |
| Too few tokens | Lumpy arcs, and a few neighbours absorb all the change | More tokens, at the cost of a longer list |
| Equal partition counts | Partitions can differ in bytes and traffic, and some may be empty | Measure load, not just counts |
| Rebalancing starts automatically on a missed heartbeat | A slow node is falsely suspected, copying adds load, and more nodes look slow | Require a longer confirmation or human approval |
| Writes arrive faster than the new node applies them | Catch-up never finishes | Throttle writes or give the copy more capacity |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: From a blank file  
> Nodes X and Y exist and Z joins. Key hashes: `5, 17, 26, 33, 48, 64, 71, 89`.  
> Write `owner_ring` and a movement count **without looking above**. Then count moved keys, and moves between old nodes, for:
>
> 1. `mod N`, numbering X=0, Y=1, Z=2.
> 2. A ring of 0 to 99: X at 20 and 70, Y at 45 and 90, Z joining at 8 and 58.
> 3. Fixed `P = 8`: X owns the even partitions, Y the odd ones, and Z takes partitions 6 and 7.
>
> Then explain why the result in case 3 differs from "one quarter of the keys".

> [!check]- Answer & Why
>
> 
>
```python
def owner_ring(ring, pos):
    for token_pos, node in ring:
        if token_pos >= pos:
            return node
    return ring[0][1]

before = sorted([(20,"X"), (70,"X"), (45,"Y"), (90,"Y")])
after = sorted(before + [(8,"Z"), (58,"Z")])
moved = 0
for k in [5, 17, 26, 33, 48, 64, 71, 89]:
    if owner_ring(before, k) != owner_ring(after, k):
        moved += 1
print(moved)
```
>
| Scheme | Moved keys | Count | Between old nodes |
| --- | --- | --- | --- |
| `mod N` | 5, 17, 26, 33, 64, 71, 89 | 7/8 | 2 (33 and 64) |
| Ring | 5, 48 (X → Z) | 2/8 | 0 |
| Fixed | 71 (Y → Z) | 1/8 | 0 |
>
> **Case 3:** Z took 2 of 8 partitions (25%), but no key hashes to partition 6, and only key 71 hashes to partition 7. Equal shares of partitions do not imply equal shares of keys, especially with few keys or few partitions.
>
> **Ring:** Y gave nothing to Z, so movement was low but uneven.

> [!question] Problem 2: Defend or reject this plan  
> A photo store has 5 nodes with 800 GB each and places albums with `h(album_id) % 5`. One album receives 30% of all reads. Copy traffic is capped at 200 MB/s in total. A colleague proposes:
>
> "Switch to `% 6` at peak hour. The new assignment computes in milliseconds, and hashing is uniform, so load will be balanced."
>
> Refute it with numbers and give a better plan. Can you move to fixed partitions **without copying anything** first?

> [!check]- Answer & Why  
> **Cost.** `% 5` to `% 6` moves 5/6 of 4,000 GB, about 3,333 GB. At 200 MB/s that is about 16,700 s, or **4.6 hours**, competing with peak traffic. Computing the assignment is not moving the data.
>
> **Balance.** With 6 nodes, the hot album's owner serves $30 + 70/6 \approx 41.7\%$ of reads against an average of 16.7%, or **2.5 times**. Uniform hashing spreads keys, not popularity.
>
> **Safety.** An immediate rule change sends reads to nodes that do not yet have the data, and processes still using `% 5` disagree with those using `% 6`.
>
> **Better plan:**
>
> 1. Adopt `P = 1200` partitions with `owner[p] = p % 5`. Because 5 divides 1200, `(h % 1200) % 5 == h % 5`, so **no data moves**.
> 2. Add node 6 by reassigning 200 partitions, 40 from each old node. About 667 GB moves, taking about **56 minutes**.
> 3. Copy, replay, pause writes briefly, switch, then delete, preferably off-peak.
> 4. Treat the hot album separately by splitting its key across several partitions. Expansion alone does not fix it.
>
> A ring also limits movement, but changing from `% 5` to a ring is itself a large one-time move.

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| `% number_of_nodes` | What happens when that number changes? |
| "We use consistent hashing" | How many tokens, what measured imbalance, and which keys are hot? |
| "Rebalancing is quick" | How many bytes, at what rate, and what happens to writes meanwhile? |
| A fixed `P` | What is the largest cluster it must support? |

**Invariants**

- Everyone deciding ownership uses the same hash and the same assignment.
- Ring: a key belongs to the first token at or after it, with wrap-around.
- Fixed partitions: a key's partition never changes. Only the partition's owner does.
- Every acknowledged write survives the move.

**Numbers to reconstruct**

- `mod N`, adding one node: moves $N/(N+1)$.
- Balanced ring or fixed partitions: moves about $1/(N+1)$.

**Error traps**

- Forgetting to sort the ring or to wrap.
- Counting only keys that reach the new node, and missing moves between old nodes.
- Treating low movement as proof of good balance.
- Treating equal key counts as equal load.
- Switching ownership before the new owner has caught up.
