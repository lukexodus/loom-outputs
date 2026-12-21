## Chapter 0 Synthesis: Pre-training: The Ground a Database Stands On

This chapter gave you eight small tools. They fit together as one story: data lives on a server, in storage, in blocks. Getting it back quickly takes smart layout. Keeping it safe means checking every crash state and every interleaving, not just the lucky one.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SRV["Server holds the data<br/>client only asks"]
    REC["Scripts are the recipe<br/>throwaway DB is rebuildable"]
    TUP["Tuples, sets, bags, lists<br/>what a pile of rows is"]
    PRED["Predicates: all vs any<br/>negate by flipping"]
    BLK["Bytes and blocks<br/>whole-block trips cost time"]
    FIND["Finding things<br/>binary search, merge, hash"]
    WR["write copies into page cache<br/>fsync is the barrier"]
    CR["Crash keeps durable base<br/>plus any subset of dirty blocks"]
    GR["Trees and directed graphs<br/>a cycle means no valid order"]
    RACE["Two workers, one balance<br/>interleavings and locks"]
    SAFE["Safe = invariant holds for EVERY<br/>crash state and EVERY interleaving"]

    SRV -->|"keeps rows as"| TUP
    SRV -->|"rebuildable from"| REC
    SRV -->|"persists data in storage as"| BLK
    SRV -->|"many clients, one shared value"| RACE
    TUP -->|"predicates choose rows"| PRED
    TUP -->|"keys identify rows"| FIND
    BLK -->|"fewer blocks means less time"| FIND
    BLK -->|"writing moves whole blocks too"| WR
    WR -->|"RAM copy, no durability promise"| CR
    CR -->|"needed order is an edge, fsync enforces it"| GR
    FIND -->|"halving walks down a tree"| GR
    PRED -->|"for-every means hunt a counterexample"| SAFE
    CR -->|"check every crash state"| SAFE
    RACE -->|"check every interleaving"| SAFE
    GR -->|"cycle means no safe order exists"| SAFE
```

**How to read it**

- **Left to middle (where data lives, and what it costs):** the server holds rows, storage moves them in blocks, and block counts drive the choice of search method.
- **Middle to right (what can go wrong):** writes are only RAM copies until `fsync`. Crashes and races both come from order not being controlled.
- **Bottom (the shared test):** "safe" is a for-every statement. Predicates teach you to hunt for one counterexample, and graphs tell you whether a safe order can exist at all.

### Side-by-Side Discrimination Table

| Confusable pair | Pick the first when… | Pick the second when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Client vs server** | Backslash command (`\r`, `\q`): `psql` handles it | SQL statement: the server runs it | Believing "I closed `psql`, so my data is gone"; typing SQL text but never ending it with `;` |
| **Set vs bag vs list** | Set: only presence matters | Bag: presence and counts. List: presence, counts and positions | Dropping duplicates changes counts, totals and percentages; assuming rows have a "first" one |
| **Bag difference vs set difference** | Bag: subtract counts, $\max(m-n, 0)$ | Set: one appearance in $B$ removes the tuple entirely | Leftover copies survive a bag difference but vanish in a set difference |
| **"Every" vs "some"** | Every: hunt for one counterexample | Some: hunt for one witness | Negating "all passed" as "none passed"; trusting an "all clear" over an empty collection |
| **Sequential vs random access** | Sequential: continue to the next block | Random: jump to a different block | Counting the same cost for both; fetching a few scattered blocks when reading extra in order is cheaper |
| **`write()` vs `fsync`** | `write()`: copy to volatile page cache, then return | `fsync`: wait until dirty pages are durable, and act as a barrier | Treating "write returned" as "on disk"; assuming writes land in issue order |
| **Crash failure vs race failure** | Crash: durable base plus any subset of dirty blocks. Fix with an fsync barrier | Race: a bad interleaving of two workers' steps. Fix with mutual exclusion | Adding `fsync` to cure a race, or a lock to cure a crash |
| **Hash buckets vs sorted data plus binary search vs merge** | Hash: one exact key, no ordering needs | Sorted plus binary search: a range, a sorted result or "next larger key". Merge: two sorted lists into one | Hash for a range query; binary search on unsorted data; a bucket match taken as proof the key is present |
| **Tree vs directed graph with a cycle** | Tree: exactly one path from the root to each node, so top-down or bottom-up works | Cycle: a path that returns to its start, so no valid ordering | Reading "connected" as "cyclic"; ignoring arrow direction |
| **"Tests passed" vs "safe"** | Tests: sample some interleavings or crash points | Safe: the invariant holds for all of them | Rare failures reach real volume; a sequential test never exercises the bad orders |

### Interleaved Practice Set

> [!question] Problem 1: A million records and a range query  
> A file holds 1,000,000 fixed-size records of 128 bytes each. Blocks are 4 KiB (4,096 bytes), and records cannot cross blocks. The file is sorted by key. For this problem, assume a random block read costs 100 µs and a sequential block read costs 10 µs.
>
> a) How many records fit in a block? How many blocks does the file need? Which block, and which byte offset inside it, holds record number 100,050 (counting from 0)?  
> b) At most how many probes does binary search over the blocks need? Compare its cost with scanning every block in order.  
> c) A query wants every record in a key range covering about 3,200 consecutive records. Sketch the plan and its rough cost. Would a hash table help?  
> d) 10,000 new records arrive already sorted. How do you combine them with the file, and what bounds the work?

> [!check]- Answer & Why  
> **a)**
>
> - 4,096 ÷ 128 = **32 records per block**.
> - 1,000,000 ÷ 32 = **31,250 blocks**.
> - Record 100,050 starts at offset 100,050 × 128 = 12,806,400 bytes.
> - 12,806,400 ÷ 4,096 gives **block 3,126**, with remainder **2,304** bytes into that block (3,126 × 4,096 = 12,804,096).
>
> **b)**
>
> - 2¹⁴ = 16,384 and 2¹⁵ = 32,768, so 31,250 blocks need at most **15 probes**. This is the "doubling adds one probe" rule.
> - Binary search costs 15 × 100 µs = **1,500 µs**.
> - A full scan costs 31,250 × 10 µs = **312,500 µs**, about 208 times more.
> - The invariant is "if the target exists, it lies between `low` and `high`". It only holds because the file is **sorted**. On unsorted data, the discard step silently loses the target.
>
> **c)**
>
> - Binary search to the first key in the range (about 15 random reads, 1,500 µs).
> - Then read forward in order: 3,200 ÷ 32 = about 100 blocks × 10 µs ≈ 1,000 µs.
> - The total is **roughly 2,500 µs**.
> - A hash table does not help. Hashing scatters neighbouring keys across buckets, so it cannot return a range or sorted order.
>
> **d)**
>
> - **Merge** the two sorted lists. Compare fronts, output the smaller (use ≤, and keep duplicates), and advance.
> - Each entry is output exactly once, so work ≤ 1,000,000 + 10,000 = **1,010,000** entries.
> - Merging is sequential, so it avoids slow random jumps.

> [!question] Problem 2: A stuck prompt, two bags and a claim  
> You reload your practice database from a script. The `orders` bag of customer ids is `A, A, B, C, C, C`. The `refunds` bag is `A, C, C, E`.
>
> a) You type `SELECT * FROM orders` and press Enter. Nothing is returned and the prompt now ends in `-#`. What happened, and what are your two options?  
> b) Compute `orders − refunds` as bags, then as sets.  
> c) Claim: "Every refunded customer has at least one order." True or false? Give the evidence and the correct negation.  
> d) A colleague removes duplicates from `orders` before computing "the share of orders from C". Does that change the answer? Can you trust that the first row returned is the oldest order?

> [!check]- Answer & Why  
> **a)**
>
> - The statement has no closing `;`, so the server has not received a finished statement and has not run it.
> - The `-#` prompt means "still building a statement".
> - Either type `;` to finish and run it, or type `\r` to discard it. `\r` is a `psql` command, not SQL.
> - Look at the prompt, not at whether you pressed Enter.
>
> **b)**
>
> - **Bag difference** uses $\max(m-n, 0)$. A: max(2−1, 0) = 1. B: 1. C: max(3−2, 0) = 1. E: max(0−1, 0) = 0. The result is **A, B, C**.
> - **Set difference** works on {A, B, C} − {A, C, E}. One appearance in the second set removes the tuple altogether, so only **{B}** remains.
>
> **c)**
>
> - **False.** The counterexample is **E**: it is in `refunds` but has no order.
> - The negation is "there exists a refunded customer with no order". It is true, so the claim and its negation have opposite values.
> - "No refunded customer has an order" is the wrong negation. It is also false, because A has orders.
>
> **d)**
>
> - Yes, it changes the answer. In the bag, C's share is 3 of 6 orders = 50%. With duplicates removed it is 1 of 3 distinct customers ≈ 33%.
> - No, you cannot trust "first row". Position requires an explicit sort, and ties (A appears twice) must be settled by a second sort key.

> [!question] Problem 3: Data block, index block, and a crash  
> A program must save a data block `D` and an index block `I` that points at `D`. The invariant is: **after any crash, if `I` is durable then `D` is durable.** The code is `write(D); write(I);` with no `fsync`.
>
> a) List every possible post-crash state of `{D, I}`. Which violate the invariant?  
> b) Add `fsync` calls so the invariant is safe. List the possible post-crash states again.  
> c) A teammate adds a second rule: "`D` must never be durable without `I`." Draw the "must be durable before" edges and say what the graph tells you.  
> d) Why is it not enough to say "I ran it 1,000 times and never saw a bad file"?

> [!check]- Answer & Why  
> **a)**
>
> - `write()` only copies into the volatile page cache. After a crash, the durable state is the base plus **any subset** of dirtied blocks.
> - The possible states are **{}, {D}, {I}, {D, I}**.
> - **{I}** violates the invariant: the index points at missing data. The OS may flush in position order, so landing order can differ from issue order.
>
> **b)**
>
> - Use `write(D); fsync; write(I); fsync`.
> - When the first `fsync` returns, `D` is durable. `I` is not even issued until then, so it cannot land first.
> - The possible states are **{}, {D}, {D, I}**. The bad state {I} is gone for every crash point.
> - This works only as far as the filesystem and device honour `fsync`.
>
> **c)**
>
> - The edges are D → I (rule 1) and I → D (rule 2), which is a **cycle**.
> - A cycle means some node would have to precede itself, so **no valid ordering exists**.
> - You must relax a rule, for example tolerate harmless orphan data that can be ignored or cleaned up.
>
> **d)**
>
> - Testing samples some crash outcomes. "Safe" means the invariant holds for **every** crash point and **every** state.
> - A single counterexample such as {I} disproves safety. Not seeing one proves nothing.

> [!question] Problem 4: Two windows, one balance  
> Two `psql` windows are connected to the same server. A balance is 100. Worker 1 adds 10 and worker 2 adds 20. Each does `read balance`, then `write balance = value read + amount`.
>
> a) Does closing a window erase the balance? Why can both windows interfere with each other?  
> b) List all valid interleavings and the final balance for each. How many are correct?  
> c) Claim: "The final balance is 130 for every interleaving." Refute or confirm it, and say what a lock held across the read and the write changes.  
> d) A test that runs worker 1 then worker 2 passes. A bug occurs once in 100,000 transfers and the system does 2,000,000 transfers a day. Why are neither reassuring?

> [!check]- Answer & Why  
> **a)**
>
> - No. The **server holds the data**, and a client only sends requests and shows replies.
> - Both windows talk to the same server and the same balance, so their steps can interleave.
>
> **b)** There are C(4, 2) = 6 orders that keep each worker's own order:
>
| Order | Final balance |
| --- | --- |
| R1 W1 R2 W2 | 130 |
| R2 W2 R1 W1 | 130 |
| R1 R2 W1 W2 | 120 (update 1 lost) |
| R2 R1 W1 W2 | 120 (update 1 lost) |
| R1 R2 W2 W1 | 110 (update 2 lost) |
| R2 R1 W2 W1 | 110 (update 2 lost) |
>
> Only **2 of 6** are correct.
>
> **c)**
>
> - The claim is **false**, and R1 R2 W1 W2 is a counterexample.
> - A lock held across the whole gap between reading and writing allows only the two orders where one worker finishes before the other starts. Then the result is always 130.
>
> **d)**
>
> - A sequential test exercises only the two good orders. Tests sample some orders, while safety is about all of them.
> - "Rare" accumulates: 2,000,000 ÷ 100,000 = **20 expected lost updates per day**.

### Novel Transfer Challenge

> [!question] A tiny package installer  
> An installer manages a catalog of **50,000 package names**. Dependencies: `app` needs `web` and `db`. `web` needs `net`. `db` needs `net`. `net` needs nothing. After installing a package, the installer records progress by writing the package's files, then writing a marker line into a progress file. Two installer workers may run at once, each also updating a shared `installed_count` file (currently 3) by reading it and writing back the value plus 1.
>
> a) Is the plan `web, net, db, app` valid? Give a valid plan. What happens if someone adds "`net` needs `app`"?  
> b) Users look up one exact package name, and also ask for "every name starting with `lib`". What structure serves each? Roughly how many probes does the sorted approach need, and how large is an average hash bucket if you use 10,000 buckets?  
> c) The installer crashes. Which post-crash state would be wrong, and how do you order the writes so it cannot happen?  
> d) Two workers install `web` and `db` at the same moment. What final `installed_count` could you see, and how do you prevent a wrong one?

> [!check]- Answer & Why  
> **a)**
>
> - The edges "must be installed first" are net → web, net → db, web → app, db → app. This is a directed graph with **no cycle**. Work bottom-up, because a parent needs its children's results.
> - `web, net, db, app` is **invalid**: `web` comes before `net`.
> - Valid plans: `net, web, db, app` or `net, db, web, app`.
> - Adding app → net gives net → web → app → net, a **cycle**. Some package would have to precede itself, so **no valid ordering exists**.
>
> **b)**
>
> - **Exact name:** hash buckets. Compute the bucket, then scan the short bucket and compare inside it, because collisions mean a bucket match alone proves nothing. The average bucket holds 50,000 ÷ 10,000 = **5** names.
> - **Names starting with `lib`:** keep the catalog **sorted**. Binary search to the first name ≥ `lib`, then read forward. 2¹⁵ = 32,768 ≤ 50,000 < 65,536, so it takes at most **16 probes**. Hashing cannot return a range.
>
> **c)**
>
> - The wrong state is the **marker durable but the files missing**: "installed" is recorded for a package that is not there. A plain `write()` only reaches the page cache, and blocks can land in any subset or order.
> - Fix: `write(files); fsync; write(marker); fsync`. The first `fsync` is a barrier, so the marker cannot land before the files.
>
> **d)**
>
> - Both workers read 3 and both write 4. The final count is **4 instead of 5**, a lost update.
> - Hold the same lock across the whole read-then-write on `installed_count`, so only one worker is inside it at a time.
> - `fsync` does not help here: this is a race about interleaving, not a crash about durability.
