## Hash Joins and Merge Joins

### Advance Organizer

**Goal.** Trace a hash join and a merge join by hand, then predict which one fits, given input sizes, ordering and memory.

**Refreshers.**

- A **nested loop join** takes each outer row and finds its matches in the inner input, either by rescanning it or by an inner index lookup.
- **Hash buckets** let you jump to a small group of candidate keys, and **merging** walks two sorted lists forward together.

**Terms for this unit.**

- The **join key** is the column or expression being matched, such as `cust_id`.
- An **input** is one of the two row streams feeding a join operator.
- A **cursor** is a marker showing your current position in a list.
- The **planner** is the part of PostgreSQL that chooses the operator tree.

**When this applies.** In PostgreSQL, both joins need a suitable **equality** condition between the two inputs. A nested loop does not.

> [!question] Entry Prediction  
> An order has `total = 150`. A discount tier applies when `total >= 100 AND total < 200`. Someone says: "Hash lookups are fast, so put the tiers in buckets and look up the order." Use the toy hash "remainder after dividing by 3". What goes wrong?

> [!check]- Answer & Why  
> The boundaries 100 and 200 land in buckets 1 and 2. The total 150 lands in bucket 0. Looking in bucket 0 finds neither.
>
> Hashing sends **equal** values to the same bucket, but it does not keep **nearby or ordered** values together. It can answer "which keys equal 150?" but not "which ranges contain 150?"

### Conceptual Why + Worked Example

#### The shared data

| customers: `id` | name |  | orders: `oid` | `cust_id` |
| --- | --- | --- | --- | --- |
| 3 | Ana |  | 101 | 2 |
| 1 | Ben |  | 102 | 4 |
| 4 | Cho |  | 103 | 7 |
| 2 | Dee |  | 104 | 1 |
|  |  |  | 105 | 4 |
|  |  |  | 106 | NULL |

```sql
SELECT o.oid, c.name
FROM orders o JOIN customers c ON o.cust_id = c.id;
```

No foreign key is declared here, so order 103 may name a customer who does not exist.

#### Hash join: build and probe

A hash join has two phases.

1. **Build:** read one whole input and put its rows into an in-memory hash table, keyed by the join key.
2. **Probe:** read the other input one row at a time and look up each key in that table.

Build on the **smaller** input, because that is the one that must be held in memory. Here that is `customers`.

```mermaid
flowchart LR
    C["customers (build input)"] -->|"hash id, insert"| H["hash table in memory<br/>bucket 0: 3 Ana<br/>bucket 1: 1 Ben, 4 Cho<br/>bucket 2: 2 Dee"]
    O["orders (probe input)"] -->|"hash cust_id, look up"| H
    H -->|"keys really equal"| R["joined rows"]
```

**Build trace** (toy hash: `key mod 3`, meaning the remainder after dividing by 3):

| Row | Bucket | Why |
| --- | --- | --- |
| 3 Ana | 0 | 3 mod 3 = 0 |
| 1 Ben | 1 | 1 mod 3 = 1 |
| 4 Cho | 1 | 4 mod 3 = 1, so it shares a bucket with Ben (a **collision**) |
| 2 Dee | 2 | 2 mod 3 = 2 |

**Probe trace:**

| Order | Bucket | Comparisons | Output | Why |
| --- | --- | --- | --- | --- |
| 101 (key 2) | 2 | 2=2 ✓ | 101, Dee | Only one candidate |
| 102 (key 4) | 1 | 1 ✗, 4 ✓ | 102, Cho | Same bucket does not mean same key |
| 103 (key 7) | 1 | 1 ✗, 4 ✗ | none | 7 collides but matches nothing |
| 104 (key 1) | 1 | 1 ✓, 4 ✗ | 104, Ben | Check the whole bucket, since keys can repeat in general |
| 105 (key 4) | 1 | 1 ✗, 4 ✓ | 105, Cho | The table is reused |
| 106 (NULL) | none | none | none | `NULL = anything` is UNKNOWN |

That is 9 key comparisons. A nested loop with no index would check $6 \times 4 = 24$ pairs.

**Why the build must finish first:** if you probed early, a matching build row might not be in the table yet. So the build side is **blocking**, while the probe side is **streaming**.

In general, a hash join that fits in memory reads each input once, about $n_{build} + n_{probe}$ rows, plus the comparisons inside buckets.

#### Merge join on sorted inputs

A **merge join** requires both inputs to arrive sorted by the join key. It keeps one cursor on each:

- If the keys differ, advance the cursor with the **smaller** key.
- If they are equal, output the pair.
- Stop when a side runs out.

**Why skipping is safe:** suppose the left key is 3 and the right key is 4. The right side is sorted, so everything later is at least 4. The 3 can never find a partner.

Sorted `customers.id` is 1, 2, 3, 4. Sorted `orders.cust_id` is 1, 2, 4, 4, 7, NULL (PostgreSQL's default ascending order puts NULL last).

| Step | Customer key | Order key (oid) | Action | Why |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 (104) | output Ben; advance order | Customer ids are unique, but another order might use 1 |
| 2 | 1 | 2 (101) | advance customer | 1 < 2 |
| 3 | 2 | 2 (101) | output Dee; advance order | Match |
| 4 | 2 | 4 (102) | advance customer | 2 < 4 |
| 5 | 3 | 4 (102) | advance customer | Ana has no orders |
| 6 | 4 | 4 (102) | output Cho; advance order | Match |
| 7 | 4 | 4 (105) | output Cho; advance order | Same customer, second order |
| 8 | 4 | 7 (103) | advance customer | 4 < 7 |
| 9 | end | 7 (103) | stop | No partners remain |

**Duplicates on both sides** need one extra move. Say the left has `5a, 5b` and the right has `5x, 5y, 5z`:

1. Mark where the right-hand group of 5s begins.
2. Pair `5a` with `5x, 5y, 5z`.
3. Advance to `5b`. It has the same key, so **move the right cursor back to the mark**.
4. Pair `5b` with all three again, giving 6 rows in total.

This is the same forward walk used in LSM **compaction**, with a different goal. Compaction keeps the winning version of each key, whereas a join keeps **every matching pair**.

#### Where does sorted order come from?

| Source | Behavior | Trade-off |
| --- | --- | --- |
| A **Sort** node above a scan | Blocking: must take all its input before returning a row | Works without any index |
| A **B-tree index scan** on the join key | Streaming: follows linked leaves in key order | May cause many random heap fetches |
| A lower operator already producing that order | Order carries upward | Only if it is the order this join needs |

A Seq Scan reads an unordered heap, so never assume its rows are sorted.

#### When the build side does not fit: spill into batches

Suppose the build keys are 1 to 8, but the hash table has room for only **4 rows**. The probe keys are 2, 7, 4, 7, 1, 6.

The fix is to split **both** inputs into **batches** using the same hash-based rule. Here the toy rule is: even keys go to batch 0, odd keys to batch 1. Writing rows out to temporary disk files is called **spilling**.

```mermaid
flowchart TD
    B["build keys 1 to 8"] --> S{"same batch rule"}
    P["probe keys 2 7 4 7 1 6"] --> S
    S -->|"even: batch 0"| M["build 2 4 6 8 in memory<br/>probe 2 4 6 at once"]
    S -->|"odd: batch 1"| D["temp files<br/>build 1 3 5 7<br/>probe 7 7 1"]
    M -->|"batch 0 finished, free memory"| L["load build 1 3 5 7<br/>then probe 7 7 1"]
    D --> L
```

| Stage | Action | Why |
| --- | --- | --- |
| Read build | Keep 2, 4, 6, 8; write 1, 3, 5, 7 | Only one batch must fit at a time |
| Read probe | Probe 2, 4, 6; write 7, 7, 1 | Their partners for 7 and 1 are not in memory |
| Batch 1 | Reload 1, 3, 5, 7; probe with 7, 7, 1 | Equal keys always get the same batch number |

All 6 probe rows find a match. The price is 7 rows written to disk and 7 read back.

In `EXPLAIN ANALYZE`, look for `Batches:` under the `Hash` node. `1` means a single in-memory pass, and a larger value means the join was split and used temporary files. PostgreSQL uses a power of two and can increase it while running.

#### Which one fits?

| Situation | Likely good fit | Reason |
| --- | --- | --- |
| Few outer rows, index on the inner join key | Nested loop | Only a few lookups |
| Large unsorted inputs, smaller one fits in memory | Hash join | One pass over each |
| Both inputs already ordered by the key | Merge join | No build table and no sorting |
| Result wanted in join-key order | Merge join is attractive | Its order can satisfy `ORDER BY` |
| Large, unsorted, neither fits | Hash with batches, or Sort plus merge | Both may use disk; no size-only rule decides |
| No usable equality | Nested loop | The other two are not eligible |

These are predictions, not guarantees. The planner compares the alternatives for your actual tables.

#### Run it yourself

Use a **disposable database**. Tables this tiny may not get these plans naturally, so the `enable_...` settings are used to discourage the other choices. They are for experiments like this one.

```sql
DROP TABLE IF EXISTS orders, customers;
CREATE TABLE customers (id int PRIMARY KEY, name text);
CREATE TABLE orders (oid int PRIMARY KEY, cust_id int);
INSERT INTO customers VALUES (3,'Ana'),(1,'Ben'),(4,'Cho'),(2,'Dee');
INSERT INTO orders VALUES (101,2),(102,4),(103,7),(104,1),(105,4),(106,NULL);
CREATE INDEX orders_cust_idx ON orders (cust_id);

-- A: hash join
SET enable_nestloop = off;
SET enable_mergejoin = off;
EXPLAIN (COSTS OFF)
SELECT o.oid, c.name FROM orders o JOIN customers c ON o.cust_id = c.id;

-- B: merge join fed by indexes
SET enable_mergejoin = on;
SET enable_hashjoin = off;
SET enable_seqscan = off;
SET enable_sort = off;
EXPLAIN (COSTS OFF)
SELECT o.oid, c.name FROM orders o JOIN customers c ON o.cust_id = c.id;

-- C: no equality
RESET ALL;
SET enable_nestloop = off;
EXPLAIN (COSTS OFF)
SELECT o.oid, c.name FROM orders o JOIN customers c ON o.cust_id < c.id;
RESET ALL;
```

Expected shapes:

- **A:** `Hash Join` with a `Hash Cond`. The child under `Hash` is the build input, so check which table PostgreSQL chose.
- **B:** `Merge Join` with a `Merge Cond` over two index scans and **no Sort**.
- **C:** still a `Nested Loop`, possibly flagged as disabled. Switching it off cannot make the other two eligible.

### Faded Example

`authors.id` is 6, 2, 9, 5. The `books` rows, written as (bid, author_id), are (11,9), (12,2), (13,10), (14,9), (15,6).

**Part A: hash join.** Build on authors using `key mod 4`.

| Bucket | Contents |
| --- | --- |
| 1 | 9, 5 |
| 2 | 6, 2 |

| Book | Bucket | Comparisons | Output |
| --- | --- | --- | --- |
| 11 (key 9) | 1 | 9 ✓, 5 ✗ | (11, 9) |
| 12 (key 2) | ? | ? | ? |
| 13 (key 10) | ? | ? | ? |
| 14 (key 9) | ? | ? | ? |
| 15 (key 6) | ? | ? | ? |

**Part B: merge join.** Finish the trace.

| Step | Author | Book key (bid) | Action |
| --- | --- | --- | --- |
| 1 | 2 | 2 (12) | output; advance book |
| 2 | 2 | 6 (15) | advance author |
| 3 onward | ? | ? | ? |

> [!question] Faded Step  
> Fill in every `?`. How many key comparisons does the hash probe make in total? When does the merge stop?

> [!check]- Answer & Why  
> **Part A**
>
| Book | Bucket | Comparisons | Output |
| --- | --- | --- | --- |
| 12 | 2 | 6 ✗, 2 ✓ | (12, 2) |
| 13 | 2 | 6 ✗, 2 ✗ | none |
| 14 | 1 | 9 ✓, 5 ✗ | (14, 9) |
| 15 | 2 | 6 ✓, 2 ✗ | (15, 6) |
>
> Including book 11, there are **10** comparisons. Key 10 reaches a non-empty bucket, but only true equality produces output.
>
> **Part B**
>
| Step | Author | Book key (bid) | Action |
| --- | --- | --- | --- |
| 3 | 5 | 6 (15) | advance author |
| 4 | 6 | 6 (15) | output; advance book |
| 5 | 6 | 9 (11) | advance author |
| 6 | 9 | 9 (11) | output; advance book |
| 7 | 9 | 9 (14) | output; advance book |
| 8 | 9 | 10 (13) | advance author |
| 9 | end | 10 (13) | stop |
>
> Both methods return the same four pairs. The algorithm changes how matches are found, not what the query means.

### Boundary Conditions & Failure Modes

#### Misconception 1: "A hash join works for any join condition"

| Join condition | Hash or merge eligible? | Why |
| --- | --- | --- |
| `a.k = b.k` | Yes, for ordinary types such as integers and text | Equality on a key |
| `lower(a.email) = lower(b.email)` | Yes | Each side of `=` comes from one input |
| `a.k = b.k AND a.qty > b.minimum` | Yes | Equality finds candidates; the rest is checked as a `Join Filter` |
| `a.at >= b.starts AND a.at < b.ends` | No | No equality |
| `a.k <> b.k` | No | Matches are everything *except* equal keys |
| `a.x = b.x OR a.y = b.y` | No | A pair may match through `y` while its `x` values differ |

The last row shows that merely seeing an `=` sign is not enough. The equality must be **required for every match**.

The merge limit is also specific to **PostgreSQL**. Sorting can help with ranges, and some other database engines use sort-merge for certain inequalities.

A related consequence: PostgreSQL supports `FULL JOIN` only when the condition is hash-joinable or merge-joinable.

#### Misconception 2: "A merge join always needs explicit Sort nodes"

It needs sorted **inputs**, not Sort **operators**. Index scans can supply the order, as experiment B shows. One input may use an index while the other uses a Sort.

#### Other ways intuition breaks

- **One very frequent build key:** all its rows have the same hash, so more batches cannot separate them. That batch may remain too large.
- **Duplicates on both sides:** 1,000 left rows and 1,000 right rows with one key produce 1,000,000 pairs under either method. This is join fan-out.
- **Output order:** hash join output may look like probe order, especially with one batch, but it is not guaranteed. Write `ORDER BY` when order matters.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: trace it  
> An inner equality join has left keys `3, 4, 4, 8` and right keys `4, 4, 5, 8, 8`.
>
> 1. How many rows come out?
> 2. Build on the left using `key mod 4`. List the buckets and count the probe comparisons.
> 3. Trace the merge join far enough to show what happens with the duplicate 4s.
> 4. Now memory holds only 3 build rows. Split into even and odd batches, keeping even keys in memory. Which rows are written to disk?

> [!check]- Answer & Why
>
> 1. **6 rows.** Key 4 gives $2 \times 2 = 4$ pairs, and key 8 gives $1 \times 2 = 2$.
> 2. Bucket 0 holds 4, 4, 8 and bucket 3 holds 3. Each right 4 and 8 checks three entries, and 5 finds an empty bucket. That is $4 \times 3 = 12$ comparisons.
> 3. Left 3 is smaller than right 4, so advance left. Mark the first right 4. The first left 4 pairs with both right 4s. The second left 4 sends the right cursor back to the mark and pairs with both again. Then 8 is compared with 5, so the right advances, and the left 8 pairs with both right 8s.
> 4. Build row **3** and probe row **5** are written. Keys 4, 4, 8 fit in memory. Batches need not be equal in size. In batch 1, probe 5 finds no partner.

> [!question] Transfer: new situations  
> Say which join or joins fit, and why.
>
> **A.** Two 5-million-row tables join on `session_id`. Both have a B-tree index on it. The query ends with `ORDER BY session_id LIMIT 20`.
>
> **B.** Sensor readings join work shifts with `r.at >= s.starts AND r.at < s.ends`.
>
> **C.** You see this abridged plan. Which table is built, which is probed, what does `Batches: 4` tell you, and was a merge join ineligible?
>
> 
>
```
Hash Join
  Hash Cond: (p.order_id = o.id)
  ->  Seq Scan on payments p
  ->  Hash
        Batches: 4
        ->  Seq Scan on orders o
```

> [!check]- Answer & Why  
> **A.** A **merge join** over the two index scans is a strong candidate. Both inputs stream in the required order, no Sort is needed, and execution can stop after 20 output rows. A hash join would first read its whole build side, and its result would then need sorting.
>
> **B.** Only a **nested loop** of the three, because there is no equality. A hash loses range order, and PostgreSQL's merge join needs equality.
>
> **C.** `orders` is built and `payments` is probed. The work was split into 4 batches, so the join used temporary files. A merge join was **not** ruled out: the equality on `order_id` qualifies. The planner simply chose the hash join.

### Retention Anchors

**Decision triggers**

- No usable equality → nested loop.
- One side fits in memory, neither is usefully sorted, inputs are large → think hash.
- Both sides arrive in key order, or that order is wanted afterward → think merge.

**Invariants**

- Hash: equal keys share a hash value, but a shared bucket still requires an equality check.
- Merge: advance the smaller key, and rewind for duplicate groups.
- Batches: split both inputs by the same rule, so partners meet in the same batch.

**Error traps**

- "Fast lookup" does not mean a hash can search ranges.
- A missing Sort node does not mean the input is unsorted. Look at what produces it.
- A Seq Scan does not promise order.
- `Batches` above 1 means temporary files, not wrong results.
- NULL keys never match under `=`.
