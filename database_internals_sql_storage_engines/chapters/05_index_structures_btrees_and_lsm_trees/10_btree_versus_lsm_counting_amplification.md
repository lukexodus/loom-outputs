## B+Tree versus LSM: Counting Amplification

### Advance Organizer

You can already trace how a B+tree and an LSM (log-structured merge) tree store and find a row. This unit answers the next question: **which one should you use for a given job?**

You answer it by counting three costs:

- how many bytes get written
- how many pages get read
- how much space gets held

**Two quick refreshers:**

- **Index bloat (ch05.it03):** after splits and deletions, B+tree pages are often only partly full, so the tree takes more space than its rows need.
- **Compaction (ch05.it09):** *leveled* compaction keeps one sorted run per level (below level 0) by merging often. *Tiered* compaction lets several runs pile up before merging them. A **sorted run** is a set of entries in key order with no repeated key, held in one or more files.

> [!question] Entry Prediction  
> An application changes random 128-byte rows. Pages are 8 KiB (8,192 bytes). Which writes more bytes to storage for each change, a B+tree or a leveled LSM tree? Guess the rough factor between them and write it down.

> [!check]- Answer & Why  
> In the model below, the **B+tree** writes about **twice** as much (65 bytes against about 32 bytes per byte changed). The reason is that it rewrites a whole page to change one small row. The LSM also rewrites data, again and again, during compaction. If your guess was "the LSM writes far less", note that the gap is modest here, and later in this unit it reverses.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete store

A device registry holds **8,192,000 rows of 128 bytes**, which is exactly 1,000 MiB of **live data** (the current version of every row that has not been deleted).

The application updates rows picked at random from the whole table. Both engines also append each change to a **write log** used for recovery.

This is a simplified model. It ignores record headers, and the B+tree keeps whole rows in its leaves.

| Setting | B+tree | Leveled LSM |
| --- | --- | --- |
| Page or block size | 8 KiB | 8 KiB |
| How full | leaves 75% full (48 rows) | blocks packed full (64 rows) |
| Shape | 3 levels: root, internal, leaf | memtable 1 MiB, then L1 10 MiB, L2 100 MiB, L3 1,000 MiB |
| Held in memory | upper tree levels (about 3 MiB) | block indexes and Bloom filters |

The memtable is deliberately tiny so the levels grow by a clean factor of 10. A flushed memtable file sits in level 0 (L0) until it is merged down.

#### Worked trace 1: bytes written per change

**B+tree**

1. Append the change to the write log: 128 bytes.
2. Find the leaf and change the row in the cached page. The page is now dirty.
3. Later, write the page back. Storage takes whole pages, so this costs 8,192 bytes even though only 128 changed.
4. Updates are scattered over about 170,000 leaves, so assume no second change reaches this page before it is written.

Total: $128 + 8192 = 8320$ bytes, and $8320 / 128 = 65$.

**Leveled LSM**

1. Append to the write log: 1 byte written per byte changed.
2. Insert into the memtable. This is memory only.
3. Flush the memtable to an SSTable (a sorted, never-edited file): 1 more.
4. Merge L0 into L1. L1 is 10 times bigger, so 1 MiB coming down overlaps about 10 MiB that must be rewritten: about 10 more.
5. Merge L1 into L2: about 10 more.
6. Merge L2 into L3: about 10 more.

Total: $1 + 1 + 10 + 10 + 10 = 32$ bytes written per byte changed.

```mermaid
flowchart TB
  C["Change one 128-byte row"]
  subgraph BT["B+tree: 65x in total"]
    B1["Write log: 1x"]
    B2["Rewrite whole 8 KiB leaf: 64x"]
  end
  subgraph LS["Leveled LSM: about 32x in total"]
    W["Write log: 1x"]
    M["Memtable: memory only"]
    F["Flush to L0: 1x"]
    A["Merge into L1: about 10x"]
    B["Merge into L2: about 10x"]
    D["Merge into L3: about 10x"]
  end
  C --> B1
  C --> B2
  C --> W
  C --> M --> F --> A --> B --> D
```

The B+tree pays **once, in one big page**. The LSM pays **in several instalments, spread over time**.

#### Worked trace 2: pages read per lookup

**Point lookup (one key).**

- The B+tree has its upper levels cached, so it reads **1** leaf page.
- The LSM has four runs to consider: L0, L1, L2 and L3. Suppose the key is in L3. Each run has a **Bloom filter**, a small in-memory test that answers "definitely absent" or "maybe present". Let it wrongly say "maybe" 1% of the time (a **false positive**). The average is $1 + 3 \times 0.01 = 1.03$ block reads.

**Short range (10 neighbouring keys).**

- The B+tree reads **1** leaf (2 if the range straddles a boundary), because neighbours sit together.
- The LSM reads about **4** blocks, one from each run. Any run may hold a newer version of a key in the range, and an ordinary Bloom filter only answers questions about single keys.

#### Worked trace 3: space held

- **B+tree:** leaves are 75% full, so $1000 / 0.75 \approx 1333$ MiB. Internal pages add under 1%.
- **Leveled LSM:** $10 + 100 + 1000 = 1110$ MiB. If L1 and L2 hold only newer versions of keys also in L3, then just 1,000 MiB of it is live.

#### The abstract rule

Each count is now a named ratio.

**Write amplification (WA)** is the number of bytes written per byte the application changed:

$$
\text{WA} = \frac{\text{bytes written to storage}}{\text{bytes of data changed}}
$$

**Read amplification (RA)** is the read work per lookup. Here it means **pages or blocks read from storage per query**:

$$
\text{RA} = \frac{\text{pages read from storage}}{\text{number of queries}}
$$

**Space amplification (SA)** is the storage held per byte of live data:

$$
\text{SA} = \frac{\text{bytes held on storage}}{\text{bytes of live data}}
$$

Some sources count RA in files checked or in bytes. Always state your unit.

Now add a **tiered** LSM. It rewrites each byte only about once per tier, so WA is about $1 (\text{log}) + 1 (\text{flush}) + 3 = 5$. The price is that runs pile up. Suppose that right now it holds **12 runs totalling 2,500 MiB**.

| Cost | B+tree | Leveled LSM | Tiered LSM |
| --- | --- | --- | --- |
| WA, scattered updates | 65 | about 32 | about 5 |
| RA, point lookup (key in oldest run) | 1 | 1.03 | 1.11 |
| RA, 10-key range | 1 | about 4 | about 12 |
| SA | 1.33 | 1.11 | 2.5 |

**The rule:** an engine choice is a trade among WA, RA and SA *for a stated workload*. In this table each design is best at something and worst at something.

---

### First-Principles Mechanism & Misconceptions

#### Why the costs trade against each other

- **Editing in place** keeps one copy of each row in a predictable spot. Reads are cheap, but a small change rewrites a whole page, and free room inside pages costs space.
- **Never editing files** makes each write an append or a merge. Old versions remain until compaction removes them.
- **Merging often** (leveled) removes old versions and reduces the number of runs. Reads and space improve, and writes get more expensive.
- **Merging rarely** (tiered) does the opposite.

#### Misconception 1: "LSM trees are simply faster than B+trees"

**Predict:** for 10-key range reads that must come from storage, which engine reads least?

**Refute:** the B+tree reads about 1 page, the leveled LSM about 4, the tiered LSM about 12.

**Repair:** say *which operation* is faster. LSM designs tend to help write-heavy work. Short ranges tend to favour a B+tree. Point lookups can be nearly tied when Bloom filters are in memory. Those filters cost memory: at about 10 bits per key, 8,192,000 keys need about 10 MiB.

#### Misconception 2: "Sequential writes mean an LSM writes less total data"

**Predict:** now changes arrive in groups of 8 neighbouring keys, and the groups are scattered randomly. All 8 reach a B+tree page before it is written back. Who writes fewer bytes?

**Refute:**

- B+tree: $(8192 + 8 \times 128) / (8 \times 128) = 9$.
- Leveled LSM: still about 32, because each flushed file spans the whole key range and overlaps just as much.

The LSM writes about **3.5 times more bytes**, all of them sequentially.

**Repair:** *sequential* describes **where** bytes go. WA describes **how many** bytes go. Sequential writes are often cheaper per byte, but they are still bytes: they use bandwidth and wear flash storage.

#### The break-even point

If $k$ changes reach a leaf before it is written back, then in this model:

$$
\text{WA}_{\text{B+tree}} = \frac{64}{k} + 1
$$

Setting $64/k + 1 = 32$ gives $k = 64/31 \approx 2.1$. Above about 2.1 changes per page write, this B+tree writes fewer bytes than this leveled LSM.

#### Boundary conditions

| What changes | Effect on the verdict |
| --- | --- |
| Compaction policy | Moves the LSM along the trade: tiered saves writes, leveled saves reads and space |
| Caching | Cached pages cost no storage reads; delayed write-back raises $k$ |
| Key pattern | Clustered or increasing keys help the B+tree; some LSM engines can also skip rewriting files that do not overlap |
| Row and page size | Small rows in large pages raise B+tree WA for scattered updates |
| Deletes | LSM tombstones take space until they can be safely removed |
| Compaction in progress | Old and new files coexist, so peak space exceeds the steady figure |
| Table layout | PostgreSQL keeps rows in a heap with separate B+tree indexes, so these exact numbers do not transfer to it |

---

### Contrasting Cases

#### Worked Example: choosing an engine

**Workload:** 10,000 scattered updates per second and 100 point lookups per second.

**Hard limits:** at most 20 MiB/s of writes and 3,000 MiB of space.

**Step 1: find the logical write rate.** $10000 \times 128$ bytes is about 1.22 MiB/s. *Why:* WA multiplies this number.

**Step 2: apply WA.** *Why:* the device must absorb physical bytes.

**Step 3: count reads and space.** *Why:* a design that saves writes may break another limit.

| Engine | Writes | Page reads per second | Space | Verdict |
| --- | --- | --- | --- | --- |
| B+tree | about 79 MiB/s | 100 | 1,333 MiB | breaks write limit |
| Leveled LSM | about 39 MiB/s | 103 | 1,110 MiB | breaks write limit |
| Tiered LSM | about 6.1 MiB/s | 111 | 2,500 MiB | passes |

**Step 4: eliminate, then defend.** Choose **tiered**. It alone meets the write limit, and it pays with space that is still within budget.

**Step 5: say what would flip it.** A space limit of 2,000 MiB would rule out tiered too. Then *no* option passes, and a limit, the hardware or the settings must change.

#### Faded Example: a product catalogue

**Workload:** 200 scattered updates per second and 5,000 reads of 10-key ranges per second, all from storage.

**Hard limit:** 1,500 MiB of space.

> [!question] Complete steps 3 to 5  
> Step 1 is done: the logical write rate is $200 \times 128 = 25600$ bytes per second.
>
> Step 2 is done: B+tree writes are about 1.59 MiB/s (WA 65), and leveled LSM writes are about 0.78 MiB/s (WA 32).
>
> Step 3: find the page reads per second for B+tree, leveled and tiered.
>
> Step 4: find which engines meet the space limit.
>
> Step 5: choose, give the price you pay, and name one thing that could change your choice.

> [!check]- Answer & Why  
> **Reads:** B+tree $5000 \times 1 = 5000$; leveled $5000 \times 4 = 20000$; tiered $5000 \times 12 = 60000$ pages per second.
>
> **Space:** B+tree 1,333 MiB passes, leveled 1,110 MiB passes, tiered 2,500 MiB fails.
>
> **Choice:** B+tree. It does a quarter of the leveled LSM's reads, and pays about 0.8 MiB/s of extra writes and about 220 MiB of extra space. Reads dominate this workload, so that is a good trade.
>
> **What could change it:** if the data being read were all cached, storage reads would nearly vanish for both, and the leveled LSM's lower writes and space could decide it.

#### Side by side, including a non-example

| Case | What you see | Correct reading |
| --- | --- | --- |
| Scattered updates | one change per page write | B+tree WA 65 against leveled 32 |
| Grouped updates | eight changes per page write | B+tree WA 9 against leveled 32: the order flips |
| Same 1,000 rows updated constantly | changes pile up on cached data | many B+tree changes share one page write; an LSM can discard old versions before they reach the levels. Both can fall far below the figures above |
| **Non-example** | "The files grew from 1,000 to 1,333 MiB, so SA rose" | Not established. If live data grew from 750 to 1,000 MiB, SA stayed at 1.33 |

An amplification is always a **ratio against what was logically needed**. A raw size or byte count is not one.

---

### Exit Check (Unassisted Production)

Answer each one before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why scattered updates gave WA 65 for the B+tree and about 32 for the leveled LSM.

> [!check]- Answer & Why  
> **B+tree:** it logs the 128-byte change (1×) and then writes a whole 8,192-byte page for that one change (64×).
>
> **Leveled LSM:** it logs (1×), flushes (1×), and then rewrites data at each of three merges, about 10× each, because each level is 10 times larger than the one above.
>
> The causes differ: **page size over row size** for the B+tree, and **level ratio times number of merges** for the LSM.

> [!question] 2. Discrimination  
> Name the amplification and its value, or say that none can be computed.
>
> (a) The application changed 2 MiB and storage received 48 MiB.
>
> (b) 200 queries caused 800 block reads.
>
> (c) A store holds 3,000 MiB, of which 1,200 MiB is live.
>
> (d) Storage received 500 MiB today and 300 MiB yesterday.

> [!check]- Answer & Why  
> (a) WA = 48 / 2 = **24**.
>
> (b) RA = 800 / 200 = **4 blocks per query**.
>
> (c) SA = 3000 / 1200 = **2.5**.
>
> (d) **None.** Without the logical bytes changed there is no ratio. More bytes may just mean more work was done.

> [!question] 3. Novel transfer  
> A session store has 2,000 MiB of live data in 512-byte rows, with 1,000 updates per second. Limits: 2,400 MiB of space and 20 MiB/s of writes.
>
> **B+tree:** 16 KiB pages, leaves 80% full, 4 changes per page write, plus the write log.
>
> **Leveled LSM:** log, flush, then three merges costing about 8× each. Its level sizes, largest first, are in the proportion $1 : 1/8 : 1/64$.
>
> Compute WA, write rate and space for both, then choose.

> [!check]- Answer & Why  
> **B+tree:** WA = $16384 / (4 \times 512) + 1 = 9$. Writes are $1000 \times 512 \times 9$ bytes, about **4.4 MiB/s**. Space is $2000 / 0.8 = 2500$ MiB.
>
> **Leveled LSM:** WA = $1 + 1 + 3 \times 8 = 26$. Writes are about **12.7 MiB/s**. Space is $2000 \times (1 + 1/8 + 1/64) \approx 2281$ MiB.
>
> **Choose the leveled LSM.** The B+tree writes far less but breaks the space limit. Check hard limits before ranking the survivors. A fuller B+tree (above about 83%) would fit and reopen the decision, but you would have to show it can *stay* that full.

> [!question] 4. Spiral link  
> (a) Leveled writes 39 MiB/s mostly sequentially. The B+tree writes 79 MiB/s as scattered pages. Why might the difference in *time* be larger than 2 to 1?
>
> (b) Suppose the 10-key range instead used a secondary index pointing into an unordered heap. What happens to the B+tree's "1 page" figure?

> [!check]- Answer & Why  
> (a) Random transfers often cost more per byte than sequential ones (ch00.it04). The byte ratio measures volume, not time. The size of the time gap depends on the device, so measure it.
>
> (b) It no longer holds. You read the index page and then up to 10 separate heap pages, so up to 11 reads. This is the random heap fetch cost from choosing an access path (ch05.it06). The "1 page" figure depended on the rows living together in the leaves.

---

### Retention Anchors

**Primitives**

- **WA:** bytes written ÷ bytes changed.
- **RA:** pages read per query.
- **SA:** bytes held ÷ live bytes.

**Causal edges**

- Small change in a large page → high B+tree WA.
- More changes per page write → lower B+tree WA.
- More frequent merging → higher WA, fewer runs, less old data.
- More runs → more blocks per range read.
- Partly empty pages or old versions → higher SA.

**Refuted**

- ~~"LSM is simply faster."~~ Faster at what, with which cache and which compaction policy?
- ~~"Sequential means less data."~~ Order and volume are separate measurements.

**Decision routine:** state the workload → count writes, reads and space → remove what breaks a hard limit → defend a survivor → say what would flip it.
