## Classifying Misses: Compulsory, Capacity, Conflict

### Advance Organizer

**Where you are.** You can already build a cache whose blocks are found by *index* (which set to look in) and *tag* (which block is stored there). In the last unit, ch07.it04, you gave each set several *ways* (slots), so two blocks that map to the same set can coexist, and *LRU* (least recently used) picks which block leaves when a set is full.

**The problem this unit solves.** A cache reports one number: misses. That number does not say what to change. More total storage, more ways per set, and larger blocks each fix some misses and do nothing for others. Buying the wrong fix wastes hardware.

**The tool.** Sort every miss into one of three named causes. Each cause points to a different fix.

**Reading convention.** To keep traces short, each reference below is already a **block number**: the address with the offset bits dropped. In a cache with $S$ sets, the index is `block number mod S`, which is the low bits of the block number. Every cache here holds 4 blocks in total unless stated.

> [!question] Entry Prediction  
> A 4-block **direct-mapped** cache (1 way per set, 4 sets) sees the block trace `0, 4, 0, 4`. Blocks 0 and 4 both have index $0 \bmod 4 = 4 \bmod 4 = 0$.
>
> 1. How many of the 4 references miss?
> 2. A **fully associative** 4-block LRU cache (one set, 4 ways) sees the same trace. How many references miss there?
> 3. Both caches hold 4 blocks. Which of the misses in part 1 are "the cache's fault" and which are unavoidable?

> [!check]- Answer & Why
>
> 1. All 4 miss. Block 0 and block 4 share set 0, which has one slot, so each reference evicts the other.
> 2. Only 2 miss (the first touch of 0 and of 4). The other two hit, because there is room for both blocks.
> 3. The first touch of each block is unavoidable. A block cannot be in the cache before anyone has asked for it, so those 2 misses happen in any cache. The other 2 misses (references 3 and 4) are caused by the *placement rule*: a more flexible cache of the same size would have avoided them. That difference is the core of this unit.

### Concrete-to-Abstract Model

**Concrete case: one trace, two cache shapes.**

- **Shape DM4:** direct-mapped, 4 sets × 1 way. Index = block mod 4.
- **Shape FA4:** fully associative, 1 set × 4 ways, LRU replacement. Any block can sit in any way.

Trace of 10 block references: `0, 4, 0, 4, 1, 2, 3, 5, 0, 4`.

The FA column lists the cache contents after each reference, from least recently used (left) to most recently used (right).

| Ref | Block | DM4 set | DM4 slot before → after | DM4 | FA4 contents after (LRU → MRU) | FA4 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | empty → 0 | miss | [0] | miss |
| 2 | 4 | 0 | 0 → 4 | miss | [0, 4] | miss |
| 3 | 0 | 0 | 4 → 0 | miss | [4, 0] | hit |
| 4 | 4 | 0 | 0 → 4 | miss | [0, 4] | hit |
| 5 | 1 | 1 | empty → 1 | miss | [0, 4, 1] | miss |
| 6 | 2 | 2 | empty → 2 | miss | [0, 4, 1, 2] | miss |
| 7 | 3 | 3 | empty → 3 | miss | [4, 1, 2, 3] (evict 0) | miss |
| 8 | 5 | 1 | 1 → 5 | miss | [1, 2, 3, 5] (evict 4) | miss |
| 9 | 0 | 0 | 4 → 0 | miss | [2, 3, 5, 0] (evict 1) | miss |
| 10 | 4 | 0 | 0 → 4 | miss | [3, 5, 0, 4] (evict 2) | miss |

DM4 misses all 10 references. FA4 misses 8 and hits 2. Same 4 blocks of storage, different outcomes.

**Representational model: the classification test.** Apply two questions, in this order, to every miss in the cache under study.

```mermaid
flowchart TD
  A["A reference misses in the cache under study"] --> B{"Is this the first time this block is ever referenced?"}
  B -- "yes" --> C["COMPULSORY<br/>fix: larger blocks or fetching before first use"]
  B -- "no" --> D{"Would a fully associative LRU cache with the same total number of blocks also miss?"}
  D -- "yes" --> E["CAPACITY<br/>fix: more total blocks"]
  D -- "no" --> F["CONFLICT<br/>fix: more ways per set"]
```

**Abstract statement.** The three names are:

- **Compulsory miss** (also called a cold miss): the first reference ever to that block. No cache of any size or shape can avoid it, because the block has never been loaded.
- **Capacity miss**: not a first reference, but even a fully associative LRU cache with the same total number of blocks would also miss. The cache is too small for the blocks the program keeps cycling through.
- **Conflict miss**: not a first reference, and the fully associative LRU cache would have hit, but this cache misses. Blocks crowded into one set while other sets had room.

**Invariant:** every miss gets exactly one label, and the order of the two questions matters. Ask "first time ever?" before consulting the fully associative cache, because the fully associative cache also misses on first touches.

**Shortcut for the fully associative question.** A fully associative LRU cache with $N$ blocks hits on a reuse exactly when **fewer than $N$ distinct other blocks** were referenced since this block's last use. If $N$ or more distinct others intervened, LRU has pushed the block out.

### Worked → Faded Practice + Misconception Repair

**Worked example: classify DM4's misses on the trace above.**

*Ref 1 (block 0).* Step 1: has block 0 been referenced before? No. **Compulsory.** *Why:* the cache cannot hold something never requested. Refs 2 (block 4) is the same.

*Ref 3 (block 0).* Step 1: block 0 appeared at ref 1, so it is not compulsory. Step 2: what did FA4 do at ref 3? **Hit.** Check with the shortcut: since ref 1, only 1 distinct other block (block 4) intervened, and $1 < 4$. DM4 missed anyway, because block 4 took over set 0's only slot. **Conflict.** *Why:* the data would have fit; the placement rule threw it out. Ref 4 is the same by the same reasoning.

*Ref 9 (block 0).* Step 1: not first. Step 2: FA4 **missed** at ref 9 (block 0 was evicted at ref 7). Shortcut check: since the last use of block 0 at ref 3, the distinct other blocks are 4, 1, 2, 3, 5, which is 5 blocks, and $5 \ge 4$. **Capacity.** *Why:* no placement rule could have helped, because a 4-block cache cannot keep block 0 alive across 5 other blocks under LRU.

> [!question] Faded Step  
> Classify refs 5–8 and 10, then tally DM4's misses as (compulsory, conflict, capacity).
>
> - Ref 8 (block 5): DM4 evicted block 1 from set 1. Is that eviction evidence of a conflict miss?
> - Ref 10 (block 4): apply the shortcut starting from the last use of block 4.

> [!check]- Answer & Why
>
> - Refs 5, 6, 7 (blocks 1, 2, 3) and ref 8 (block 5) are **compulsory**: each block appears for the first time. Ref 8 evicting block 1 does not make it a conflict miss. The label depends on whether the block was seen before, and block 5 never was.
> - Ref 10 (block 4): last used at ref 4. Distinct others since: 0 (ref 9 counts), 1, 2, 3, 5, which is 5 blocks, and $5 \ge 4$. FA4 misses too, so **capacity**.
> - Tally: compulsory = refs 1, 2, 5, 6, 7, 8 → **6**. Conflict = refs 3, 4 → **2**. Capacity = refs 9, 10 → **2**. Total $6 + 2 + 2 = 10$, matching DM4's 10 misses.

**Does the label predict the fix?** Re-run the same trace on three redesigned caches. Each is a *prediction check* on the table of causes.

| Cache | Total blocks | Misses | Compulsory | Conflict | Capacity |
| --- | --- | --- | --- | --- | --- |
| DM4 (original) | 4 | 10 | 6 | 2 | 2 |
| 2-way, 2 sets (index = block mod 2) | 4 | 8 | 6 | 0 | 2 |
| FA4, LRU | 4 | 8 | 6 | 0 | 2 |
| DM8 (index = block mod 8) | 8 | 6 | 6 | 0 | 0 |

- Adding ways (2-way) removed exactly the 2 conflict misses and left capacity untouched.
- Doubling total blocks (DM8) removed the capacity misses. Blocks 0, 1, 2, 3, 4, 5 all get different indexes mod 8, so nothing collides either.
- Neither change touched the 6 compulsory misses.

**Misconception 1: "Any miss on a block that was cached before is a conflict miss."**  
Refs 9 and 10 are misses on blocks that *were* in DM4 earlier. Yet they are capacity misses, because FA4 missed them too. "It was here before" only rules out compulsory. The fully associative comparison is what separates conflict from capacity. If you relabelled refs 9 and 10 as conflicts, you would buy more ways, and the table shows that 2-way and FA4 still miss both.

**Misconception 2: "A bigger cache with the same block size removes compulsory misses."**  
DM8 has twice the storage of DM4, yet still misses 6 times, exactly the 6 first touches. A block that has never been loaded misses no matter how much empty space exists. Compulsory misses shrink only if one miss loads more useful data (larger blocks, which exploit spatial locality: a later reference to a neighbor lands in the same block) or if the block is fetched before it is first requested.

**Boundary condition: the convention can behave oddly under LRU.**

> [!question] Boundary Check  
> Trace: `0, 1, 2, 3, 4, 0, 1, 2, 3, 4` (5 distinct blocks, repeated). Which has **fewer** misses on it, DM4 or FA4 with LRU? Then say what the convention's "conflict = DM misses minus FA misses" gives.

> [!check]- Answer & Why
>
> - **FA4:** refs 1–4 miss. Ref 5 (block 4) evicts block 0. Then block 0 misses and evicts 1, block 1 misses and evicts 2, and so on. LRU always evicts the block needed soonest. All **10** miss.
> - **DM4:** blocks 1, 2, 3 sit in sets 1, 2, 3 and are never disturbed; only blocks 0 and 4 fight over set 0. Misses are refs 1, 2, 3, 4, 5 (block 4), 6 (block 0), and 10 (block 4), which is **7**. Refs 7, 8, 9 hit.
> - Conflict = $7 - 10 = -3$. A negative conflict count is meaningless as a count of "avoidable" misses. The fully associative LRU cache is a *reference yardstick*, not a perfect cache, and cyclic patterns slightly bigger than the cache can make it worse than a simple one. Treat the three labels as a **diagnostic convention**, not a law about every access pattern.
>
> Also, when several processors each have their own cache and share data, a block can disappear from one cache because another processor changed it. Those misses fit none of the three labels.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> In your own words, explain why a miss on a block that was previously in the cache is *not automatically* a conflict miss, and say which single extra question decides between capacity and conflict.

> [!check]- Answer & Why  
> Being previously cached only proves the block is not a first touch (so not compulsory). A block can leave a cache for two different reasons: the whole cache was too small to hold everything in use (capacity), or the placement rule forced it out even though other slots were free (conflict). The deciding question: "Would a fully associative LRU cache with the same total number of blocks also miss here?" If yes, size was the limit, so capacity. If no, placement was the limit, so conflict. Because the two causes have different fixes (more blocks vs. more ways), mixing them up means buying the wrong hardware.

> [!question] Exit Check 2: Novel Application  
> A 4-block direct-mapped cache (index = block mod 4) runs the trace `2, 6, 10, 2, 6, 10`. Compare against a 4-block fully associative LRU cache.
>
> 1. Classify all 6 references.
> 2. A colleague proposes switching to a 2-way cache with 2 sets (index = block mod 2), same 4 blocks. Predict its miss count on this trace, and say whether it fixes the problem.

> [!check]- Answer & Why
>
> 1. In DM4, $2 \bmod 4 = 6 \bmod 4 = 10 \bmod 4 = 2$, so all three blocks fight over set 2 and all 6 references miss. FA4 misses refs 1–3 (first touches) and then hits refs 4–6, since only 2 distinct other blocks intervened ($2 < 4$). Refs 1–3 are **compulsory**; refs 4–6 are **conflict**; capacity = 0.
> 2. Blocks 2, 6, 10 are all even, so with index = block mod 2 they all land in set 0, which has only 2 ways. Three blocks cycling through a 2-way LRU set evict each other every time, giving **6 misses**. The change does *not* fix the problem. Removing a conflict requires enough ways in the crowded set to hold every block that collides there (here, at least 3, which the 4-way/fully associative shape provides). The label "conflict" says more flexibility would help, but the fix must add enough of it.

### Retention Anchors

**Core primitives**

- **Compulsory miss:** the first-ever reference to a block; unavoidable in any cache.
- **Capacity miss:** non-first reference that a same-size fully associative LRU cache also misses.
- **Conflict miss:** non-first reference that a same-size fully associative LRU cache would hit, but this cache misses.

**Causal edges**

- First touch → compulsory → fix by loading more per miss (larger blocks) or fetching early; more total blocks does not help.
- Too many distinct blocks in use for the total size → capacity → fix by adding total blocks.
- Placement crowds blocks into one set while other slots are free → conflict → fix by adding ways to the crowded set.
- Test order: first-ever? Then ask what a fully associative LRU cache of equal size would do.
- Shortcut: a reuse hits in fully associative LRU with $N$ blocks only if fewer than $N$ distinct other blocks came between the two uses.

**Boundary conditions**

- The fully associative LRU cache is a yardstick, not an optimum; on cyclic patterns slightly larger than the cache it can miss more than a direct-mapped cache, giving a negative "conflict" count.
- Misses caused by other processors' changes to shared blocks fall outside these three labels.
- Conflict fixes must add enough ways in the crowded set; a 2-way set still thrashes on 3 colliding blocks.

**Next:** ch07.it06 asks what a cache does when the processor changes the contents of a block, not just reads it.
