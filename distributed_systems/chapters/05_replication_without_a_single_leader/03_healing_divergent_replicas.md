## Healing Divergent Replicas

### Advance Organizer

**Position:** Chapter 5, Replication Without a Single Leader (unit 36 of 67).

**Prerequisite refreshers:**

- **Hashing and modulo placement:** a stable hash turns a key into the same number every time, on every machine, and `mod n` maps that number into one of `n` slots.
- **Quorum reads and writes:** with $N$ replicas, a write waits for $W$ acknowledgements and a read asks $R$ replicas, and $W + R > N$ forces every read set to share at least one replica with every successful write set.

**Problem:** a write can succeed while some replica misses it. That replica is now **divergent**: it holds different data from the others. A quorum read can hide this, but it does not necessarily fix it.

| Term | Meaning in this unit |
| --- | --- |
| Coordinator | The process handling one client request by talking to the replicas |
| Converge | Divergent replicas end up holding the same data |
| Entry | One stored record: key, value, version number |
| Fingerprint (hash) | A short number computed from data; the same data always gives the same number |

**Assumption throughout:** every write to a key gets its own version number, and a higher number means a newer write.

> [!question] Entry Prediction  
> $N=3$, $W=2$, $R=2$. Replicas A, B, and C all hold `session:9 = "logged-in"` (version 1). A network partition cuts off C. The user logs out. A and B **erase the entry** and both acknowledge.
>
> The partition heals. A read asks B and C. If one of them lacks an entry that the other has, the coordinator copies it over.
>
> What does the client see, and what does B hold afterward?

> [!check]- Answer & Why  
> The client sees `"logged-in"`, and B stores it again. The logout has been undone.
>
> B replies "I have nothing" and C replies "I have version 1". "Nothing" carries no version number, so it cannot be newer than version 1. The quorum overlap worked as designed (B was in both sets), but B kept no evidence that a deletion happened.

### Concrete-to-Abstract Model

#### 1. Read repair: fix what a read touches

**Read repair** means that when a read finds replicas with different versions, the coordinator writes the newest one back to the replicas that are behind.

| Step | Event | A | B | C |
| --- | --- | --- | --- | --- |
| 0 | Start | price v1 | price v1 | price v1 |
| 1 | Write v2, message to C is lost, A and B acknowledge | v2 | v2 | v1 |
| 2 | Read asks A and C, receives v2 and v1 | v2 | v2 | v1 |
| 3 | Coordinator sends v2 to C | v2 | v2 | **v2** |

Each replica applies an incoming entry **only if its version is higher** than the one it holds. A delayed or duplicated repair message therefore does no harm.

The coordinator can repair at two moments:

- **Before answering the client:** slower, but with strict quorums (no stand-in nodes), once $W$ replicas hold v2, no later read can return only v1. This closes the new-then-old read inversion.
- **After answering:** faster, but that guarantee is lost.

**Limit:** read repair acts only on keys that somebody reads, and only on replicas that the read contacts.

#### 2. Anti-entropy: compare everything, even unread keys

**Anti-entropy** is a background process in which two replicas compare their data and copy newer entries in both directions.

The simple method sends every key and version across the network. With 1,000,000 keys at 40 bytes each, that is 40 MB, even if only one key differs.

A **Merkle tree** is a tree of fingerprints that avoids most of this transfer:

1. Split the keys into fixed groups. Each group is a **leaf**.
2. Fingerprint the entries in each leaf.
3. Fingerprint each pair of children to make their **parent**.
4. Repeat until one fingerprint remains, the **root**.

**Toy rules you can compute by hand:**

- Position of a key: stable hash `mod 100` (values are given below).
- Leaves cover positions 0–24, 25–49, 50–74, and 75–99.
- Entry fingerprint: $(\text{position} + 10 \times \text{version}) \bmod 100$
- Leaf: sum of its entry fingerprints, `mod 100`
- Parent: $(3 \times \text{left} + \text{right}) \bmod 100$

C has a stale `mango`:

| Key (position) | Leaf | A version → fingerprint | C version → fingerprint |
| --- | --- | --- | --- |
| apple (12) | L0 | v1 → 22 | v1 → 22 |
| mango (30) | L1 | **v2 → 50** | **v1 → 40** |
| kiwi (41) | L1 | v1 → 51 | v1 → 51 |
| plum (63) | L2 | v1 → 73 | v1 → 73 |
| fig (88) | L3 | v1 → 98 | v1 → 98 |

```mermaid
flowchart TD
  R["Root: A=18, C=88<br/>differ, so descend"]
  P0["P0 (0-49): A=67, C=57<br/>differ, so descend"]
  P1["P1 (50-99): A=17, C=17<br/>match, so skip"]
  L0["L0: A=22, C=22<br/>apple<br/>match, so skip"]
  L1["L1: A=1, C=91<br/>mango, kiwi<br/>differ, so exchange entries"]
  L2["L2: A=73, C=73<br/>plum<br/>never requested"]
  L3["L3: A=98, C=98<br/>fig<br/>never requested"]
  R --> P0
  R --> P1
  P0 --> L0
  P0 --> L1
  P1 -.-> L2
  P1 -.-> L3
```

The replicas compare from the top down. Only the two entries in L1 are exchanged, and A's `mango` v2 replaces C's v1.

**The general rule:**

- **Different fingerprints** prove the data below differs, because identical data always gives identical fingerprints.
- **Equal fingerprints** are *treated* as identical data. This can be wrong if two different inputs happen to produce the same number (a **collision**). Real systems use much stronger hashes to make that very unlikely.

**Cost:** with $2^d$ leaves and one differing leaf, you compare $1 + 2d$ fingerprints. For 1,024 leaves ($d = 10$) that is 21 fingerprints. At 32 bytes each, plus one leaf of about 977 entries, the transfer is about 40 KB instead of 40 MB.

#### Run it

Save as `merkle.py` and run `python3 merkle.py`.

```python
POS = {"apple": 12, "mango": 30, "kiwi": 41, "plum": 63, "fig": 88}

def tree(replica):                       # replica maps key -> version
    leaves = [0, 0, 0, 0]
    for key, ver in replica.items():
        i = POS[key] // 25               # which quarter of 0..99
        leaves[i] = (leaves[i] + POS[key] + 10 * ver) % 100
    mid = [(3 * leaves[0] + leaves[1]) % 100,
           (3 * leaves[2] + leaves[3]) % 100]
    root = (3 * mid[0] + mid[1]) % 100
    return [[root], mid, leaves]

def diff(a, b, level=0, i=0):
    if a[level][i] == b[level][i]:
        return []                        # match: skip everything below
    if level == 2:
        return [i]                       # a differing leaf
    return (diff(a, b, level + 1, 2 * i) +      # left child
            diff(a, b, level + 1, 2 * i + 1))   # right child

A = {"apple": 1, "mango": 2, "kiwi": 1, "plum": 1, "fig": 1}
C = {**A, "mango": 1}                    # copy of A with a stale mango
print(diff(tree(A), tree(C)))            # [1]
```

#### 3. Tombstone: make deletion a write

A **tombstone** is a stored entry that says "this key was deleted", with its own version number. It replicates, counts toward $W$, and gets repaired like any other write.

Replay the logout:

| Step | A | B | C |
| --- | --- | --- | --- |
| Start | v1 "logged-in" | v1 | v1 |
| Logout while C is cut off | **v2 tombstone** | **v2 tombstone** | v1 |
| Read asks B and C | v2 tombstone | returns "not found" | receives v2 tombstone |

Version 2 beats version 1, so the deletion spreads instead of the old value.

**The catch:** tombstones take up space. Systems **purge** (permanently discard) them after a **grace period**. Apache Cassandra's `gc_grace_seconds`, for example, defaults to 10 days.

```mermaid
sequenceDiagram
  participant A
  participant B
  participant C
  Note over A,C: all hold k version 1
  Note over C: cut off by a partition
  Note over A,B: delete k by storing tombstone version 2
  Note over A,B: grace period ends and tombstone is purged
  Note over C: partition heals, C still holds version 1
  C->>A: anti-entropy copies k version 1
  C->>B: anti-entropy copies k version 1
  Note over A,C: the deleted key is back everywhere
```

**Safety condition for purging:** discard a tombstone at version $d$ only when no replica, stored hint, or delayed message can still deliver a version of that key older than $d$.

A grace period does not *check* this condition. It **assumes** that everything stale is repaired or gone within that time. Delete safety therefore rests on a timing assumption.

### Worked → Faded Practice + Misconception Repair

#### Worked example: syncing a deletion

A holds a `kiwi` tombstone at v2. C missed the delete. All other entries match: apple v1, mango v2, plum v1, fig v1.

| Step | Work | Why |
| --- | --- | --- |
| 1. Fingerprint the change | A: kiwi $41 + 20 = 61$. C: kiwi $41 + 10 = 51$ | A tombstone is an entry, so it is hashed |
| 2. Build L1 | A: $(50+61) \bmod 100 = 11$. C: $(50+51) \bmod 100 = 1$ | mango and kiwi share this leaf |
| 3. Build P0 | A: $(66+11) \bmod 100 = 77$. C: $(66+1) \bmod 100 = 67$ | L0 is 22 on both |
| 4. Build root | A: $(231+17) \bmod 100 = 48$. C: $(201+17) \bmod 100 = 18$ | P1 is 17 on both |
| 5. Descend | Root differs, P0 differs, P1 matches, L0 matches, L1 differs | Matching branches are skipped |
| 6. Exchange L1 | mango v2 = v2, so no change. kiwi tombstone v2 > v1, so send it to C | The higher version wins |
| 7. Verify | C now has L1 = 11, P0 = 77, root = 48 | The roots match |

#### Faded step: repairs in two directions

> [!question] Complete the sync  
> Start from the converged state above (L0 = 22, L1 = 11, P0 = 77 on both). Then:
>
> - A receives `plum` v2, and C misses it.
> - C receives a `fig` tombstone v2, and A misses it.
>
> Compute L2, L3, P1, and the root for both replicas. Which nodes differ, what moves in which direction, and what is the final root?

> [!check]- Answer & Why
>
| Node | A | C |
| --- | --- | --- |
| L2 (plum) | 83 | 73 |
| L3 (fig) | 98 | 8 |
| P1 | $(249+98) \bmod 100 = 47$ | $(219+8) \bmod 100 = 27$ |
| Root | $(231+47) \bmod 100 = 78$ | $(231+27) \bmod 100 = 58$ |
>
> The root, P1, L2, and L3 differ. P0 matches, so nothing below it is visited.
>
> `plum` v2 moves A → C. The `fig` tombstone moves C → A. Neither replica is "the correct one": the version is decided **per key**.
>
> Both finish with L2 = 83, L3 = 8, P1 = 57, and root = **88**.

#### Misconception 1: "Erasing a key from reachable replicas deletes it"

A repair process sees only what the two replicas hold now. Compare two histories:

| History | B holds | C holds | Correct action |
| --- | --- | --- | --- |
| k was deleted, and C missed the delete | nothing | v1 | Remove from C |
| k was just created, A and C acknowledged, B missed it | nothing | v1 | Copy to B |

The inputs are identical but the required actions are opposite, so **no repair rule based on these states can get both right**. A tombstone makes the states distinguishable.

#### Misconception 2: "Read repair alone eventually fixes every replica"

Two counterexamples, each of which can continue forever:

- C misses a write to `stock`, and nobody reads `stock` again.
- Reads always pick the two fastest replicas, A and B, so slow C is never contacted.

The stale copy also weakens fault tolerance. Suppose the write reached only A and B, then A's disk is replaced with an empty one. A read of A and C now returns old data. The overlap rule assumed that replicas do not forget acknowledged writes.

#### Predicting whether a deleted key returns

A stale replica still holds v1 and reconnects:

| What the other replicas hold | Outcome |
| --- | --- |
| Nothing, because the key was erased without a tombstone | It returns |
| Tombstone v2 | It stays deleted |
| Some have purged, at least one still has the tombstone | It can reappear temporarily, until repair brings the tombstone to every copy |
| All have purged | It returns, and repair will not remove it |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "Your quorums already satisfy $W + R > N$. Tombstones are wasted disk space." Refute this in terms of what a read can observe.

> [!check]- Answer & Why  
> Overlap guarantees that a read reaches at least one replica that took part in the delete. It does not guarantee that the replica has anything to **say** about it.
>
> If deletion erases the entry, that replica answers "nothing", which has no version and loses to any stale value. A tombstone gives the overlapping replica a higher-versioned fact to report. Quorum overlap delivers the evidence, and the tombstone *is* the evidence.

> [!question] 2. Apply it to a new case  
> A store of feature flags (on/off settings) has $N=3$, $W=2$, $R=2$, a 3-day grace period, and anti-entropy every 7 days.
>
| Day | Event |
| --- | --- |
| 0 | Anti-entropy runs, then C goes offline |
| 1 | `flag:beta` is deleted, acknowledged by A and B |
| 5 | C returns with its old data |
>
> (a) What can a day-5 read of A and C return? (b) A colleague proposes running anti-entropy daily. Does that fix it? (c) Give a fix and its cost.

> [!check]- Answer & Why  
> **(a)** A and B purged the tombstone around day 4. A has nothing and C has the old flag, so the read returns the **deleted flag**, and read repair copies it back to A. The flag has been resurrected.
>
> **(b)** No. C is unreachable until day 5, after the purge. More frequent repair cannot reach an offline replica.
>
> **(c)** Any one of these:
>
| Fix | Cost |
| --- | --- |
| Make the grace period longer than the longest outage plus repair interval plus repair duration | Tombstones use space longer, and an even longer outage still breaks it |
| Wipe C and rebuild it from healthy replicas if it was away too long | Large data transfer and reduced redundancy meanwhile |
| Purge only after all replicas confirm the tombstone | One dead replica blocks purging until it returns or is removed |
>
> The first two depend on timing limits being respected. The third also needs old hints and delayed writes to be ruled out, and it trades space reclamation for safety.

> [!question] 3. Attack the Merkle tree  
> (a) Replica X has `mango` v1 and `kiwi` v2. Replica Y has `mango` v2 and `kiwi` v1. What does the toy tree report for leaf L1?
>
> (b) 1,000 keys differ, spread randomly over 1,024 leaves. Is the transfer still tiny?

> [!check]- Answer & Why  
> **(a)** It reports no difference. X gives $(40+61) \bmod 100 = 1$ and Y gives $(50+51) \bmod 100 = 1$. This collision hides two stale keys, and repeating the same comparison will not find them. Real systems fingerprint key, version, and contents with a strong hash.
>
> **(b)** No. The chance that a given leaf receives none of the differences is $(1 - 1/1024)^{1000} \approx 0.38$. About 62% of leaves differ, so about 62% of the entries are exchanged. Merkle trees help most when differences are **few or clustered**.
>
> They also do not remove local work: each replica must still read and hash its data to build or update the tree.

### Retention Anchors

| Primitive | What it does | What it cannot do |
| --- | --- | --- |
| Read repair | Fixes stale replicas that a read contacts | Reach unread keys or uncontacted replicas |
| Anti-entropy with Merkle trees | Finds and repairs differing groups of keys in the background | Repair an unreachable replica |
| Tombstone | Records a deletion as a versioned write | Protect against stale data after being purged too early |

**Causal edges:**

- Missed write → divergence → repaired by a read or by anti-entropy.
- Erased entry → no evidence of deletion → a stale value wins.
- Early purge → evidence destroyed → the deleted key can return.

**Boundary conditions:**

- **Convergence** requires that writes eventually pause, replicas eventually communicate, and anti-entropy keeps running over pairs that connect all replicas.
- **Comparable trees** require the same hash function, leaf boundaries, and entry order. Changing the number of modulo slots regroups keys, as in placement.
- **Concurrent writes** during a comparison can cause extra differences or be missed until the next round.
- **Version numbers from wall clocks** are risky. A lagging clock can give a tombstone a lower version than the value it should delete, silently losing an acknowledged delete.
- **Sloppy quorums** can acknowledge a delete on stand-in nodes, so a later read may miss it until handoff or repair completes.
