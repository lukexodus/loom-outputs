---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch07]
status: draft
---

Q: [Caches / Speed Gap] Why does a large processor–memory speed gap hurt a pipeline that has no cache?

A: Each load must wait on main memory, so the pipeline stalls.

Extra: A cache helps only to the extent that accesses can be served from its small, fast copies.

---

Q: [Caches / Locality] In `for (i...) sum += a[i];`, which kind of locality do the successive reads of `a[i]` show?

A: Spatial locality.

Extra: Neighboring elements have neighboring addresses, so one fetched block can serve several reads.

---

Q: [Caches / Locality] A program reads random bytes from an array vastly larger than the cache. Why does the cache give almost no gain?

A: It rarely reuses a location or touches a neighbor of a recent one.

Extra: Keeping copies rewards reuse and copying blocks rewards adjacency, and this pattern offers almost neither.

---

Q: [Caches / Hardware Role] What must a programmer add to an ordinary load so that its data gets placed in the cache?

A: Nothing. Hardware fills the cache during the memory access.

Extra: The cache holds copies of bytes identified by address, not named variables or files.

---

Q: [Caches / Address Fields] A direct-mapped cache has 4-byte blocks and 8 lines. Which line does address `0x0B6` use?

A: Line 5.

Extra: `0x0B6` = `0000101 | 101 | 10` as Tag | Index | Offset, and the field boundaries do not follow hex digits.

---

Q: [Caches / Address Fields] With 16-bit addresses, 16-byte blocks and 64 direct-mapped lines, how wide is the tag?

A: 6 bits.

Extra: Tag is what remains: 16 − 6 index bits − 4 offset bits.

---

Q: [Caches / Address Fields] Why is the index taken from just above the offset instead of from the top address bits?

A: So that consecutive blocks map to different lines.

Extra: With a top-bit index, a whole contiguous region would compete for one line.

---

Q: [Caches / Blocks] With 4-byte blocks, a miss on `0x25` has just filled a line. With no access in between, does `0x27` hit?

A: Yes. Both are in the block `0x24`–`0x27`.

Extra: The whole aligned block moves on a miss, so `0x28` would belong to a different block.

---

Q: [Caches / Tracing] The indexed line is valid, but its stored tag differs from the address tag. What happens on a load in a direct-mapped cache?

A: A miss: the old block is evicted and the requested block is filled.

Extra: A matching index only says where to look, and the tag says which block is there.

---

Q: [Caches / Tracing] Why can a tag comparison alone not establish a hit?

A: The line may be invalid, so its stored tag means nothing.

Extra: HIT = valid AND (stored tag equals address tag).

---

Q: [Caches / Tracing] A direct-mapped cache has four 4-byte lines. Starting empty, how many hits occur in `0x00, 0x10, 0x00, 0x10`?

A: Zero.

Extra: Both blocks index line 0 and keep evicting each other, even though the other three lines stay empty.

---

Q: [Caches / Associativity] How many index bits does an 8 KiB, 4-way cache with 64-byte blocks need?

A: 5 bits.

Extra: 8192 ÷ 64 ÷ 4 = 32 sets, and the index selects a set, not a way.

---

Q: [Caches / Associativity] At fixed capacity and block size, what happens to the tag width when associativity doubles?

A: It grows by 1 bit.

Extra: Half as many sets means one less index bit, while the offset is unchanged.

---

Q: [Caches / LRU] An empty 2-way set sees blocks A, B, A, C, all mapping to it. Which block does LRU evict for C?

A: B.

Extra: The hit on A refreshed its last use, whereas evicting by arrival order would have removed A.

---

Q: [Caches / Associativity] Each cache holds 2 blocks. On block sequence `0,1,2,0,1,2`, which gets more hits: direct-mapped or fully associative LRU?

A: Direct-mapped (1 hit versus 0).

Extra: LRU evicts each block just before its reuse on this cycle, so more ways do not guarantee more hits.

---

Q: [Caches / Compulsory Misses] Why does adding capacity not remove a compulsory miss?

A: The block has never been referenced, so ordinary demand fetching has not loaded it.

Extra: Larger blocks or early fetching can reduce these misses by bringing data in before its first use.

---

Q: [Caches / Miss Classification] A non-first reference misses in your cache. What result from a same-size fully associative LRU cache makes it a conflict miss rather than a capacity miss?

A: A hit.

Extra: If the yardstick also misses, placement restrictions are not blamed and the miss counts as capacity.

---

Q: [Caches / Miss Classification] An empty 4-block direct-mapped cache sees blocks `0, 4, 0`. What type is the final miss?

A: Conflict.

Extra: A 4-block fully associative LRU cache would still hold block 0.

---

Q: [Caches / Miss Classification] An empty 4-block cache sees blocks `0,1,2,3,4,0`. What type is the final miss?

A: Capacity.

Extra: Four distinct other blocks came between the uses, so even fully associative LRU would have evicted block 0.

---

Q: [Caches / Conflict Fixes] Why does 2-way associativity fail to stop thrashing when three blocks in one set are accessed cyclically under LRU?

A: The set is one way short, so LRU evicts the block needed next.

Extra: A conflict fix must give the crowded set enough ways for all its busy blocks.

---

Q: [Caches / Miss Classification] Why can the computed number of conflict misses be negative?

A: The fully associative LRU yardstick can miss more than the real cache.

Extra: Fully associative LRU is a reference for classification, not an optimal cache.

---

Q: [Caches / Write Policies] After a store hit, how do write-through and write-back differ in the state of main memory?

A: Write-through has updated it, while write-back leaves it stale.

Extra: Write-back defers the memory update until the dirty line is evicted.

---

Q: [Caches / Dirty Bit] Why can a write-back cache discard a clean line without writing it to memory?

A: Memory already has the same data.

Extra: A dirty line is the only up-to-date copy, so it must be saved on eviction.

---

Q: [Caches / Write Traffic] A resident block takes 100 store hits and is then evicted. How many block writes does write-back send to memory?

A: One.

Extra: The dirty bit merges the stores, while write-through would have performed 100 memory write operations.

---

Q: [Caches / Write Traffic] One 4-byte store hits a clean 64-byte line, which is later evicted untouched. Which policy sends fewer bytes to memory?

A: Write-through (4 bytes versus 64).

Extra: Write-back saves traffic only when the merged stores outweigh the cost of writing a whole block.

---

Q: [Caches / Store Misses] What is the key difference between write-allocate and no-write-allocate on a store miss?

A: Write-allocate brings the block into the cache, while no-write-allocate only writes memory.

Extra: Allocating spends a block read in the hope that later accesses will hit.

---

Q: [Caches / Coherence Boundary] A CPU uses a write-back cache. Why might a device reading main memory directly see an old value?

A: The new value may exist only in a dirty cache line.

Extra: The CPU reading through its own cache still sees the new value.

---

Q: [Caches / Strides] For row-major `int a[64][64]` with 4-byte `int`, what is the byte stride when the inner loop changes `i` in `a[i][j]`?

A: 256 bytes.

Extra: Each step in `i` skips one full row of 64 elements.

---

Q: [Caches / Strides] A cold pass reads consecutive 4-byte integers with 16-byte blocks. The array starts on a block boundary and fills whole blocks. What is the miss rate?

A: 25%.

Extra: Each block causes one miss and then supplies three hits.

---

Q: [Caches / Reuse] Every access in an inner pass touches a new block, 8 in all. The next pass reuses them in a 16-block fully associative LRU cache with no other accesses. Do those reuses hit?

A: Yes.

Extra: A stride of at least one block removes reuse within the pass, not necessarily across passes.

---

Q: [Caches / Thrashing] Why can 8 repeatedly cycled blocks thrash a 2-way LRU cache that holds 64 blocks, if all 8 map to one set?

A: That set can keep only 2 of them.

Extra: A working set must fit the available sets as well as the total capacity.

---

Q: [Caches / Loop Order] In `b[j][i] = a[i][j]` on large row-major matrices, why does swapping the loops fall short?

A: It only moves the large stride from one array to the other.

Extra: The two arrays want opposite traversal orders.

---

Q: [Caches / AMAT] Hit time is 2 cycles, miss rate 10% and miss penalty 50 cycles. What is AMAT?

A: 7 cycles.

Extra: 2 + 0.10 × 50, since every access pays the hit time and only misses pay the penalty.

---

Q: [Caches / Miss Penalty] A hit takes 1 cycle and a miss takes 101 cycles in total. What value is the miss penalty in the AMAT formula?

A: 100 cycles.

Extra: The penalty is only the extra time, because the hit time is already counted for every access.

---

Q: [Caches / Multi-Level] L1 has a 5% miss rate and L2 has a 40% local miss rate. What is the L2 global miss rate?

A: 2%.

Extra: Local divides by accesses reaching L2, while global divides by all processor accesses.

---

Q: [Caches / Multi-Level] L1 hit time is 1 cycle with a 4% miss rate, L2 takes 12 cycles with a 25% local miss rate, and memory adds 200. What is AMAT?

A: 3.48 cycles.

Extra: 1 + 0.04 × (12 + 0.25 × 200), where each level is checked only after the one above misses.

---

Q: [Caches / CPI] Base CPI is 1, with 0.3 data accesses per instruction, a 5% data miss rate and a 100-cycle penalty. What is the effective CPI?

A: 2.5.

Extra: This assumes full stalls and counts no other miss sources: 1 + 0.3 × 0.05 × 100.

---

Q: [Caches / Performance] Design A has CPI 2.0 at a 1.0 ns period, and design B has CPI 1.7 at 1.25 ns. For the same instruction count, which is faster?

A: A (2.0 ns versus 2.125 ns per instruction).

Extra: A lower miss rate or CPI does not pay off if the longer clock period costs more.
