## From Loop to Miss Pattern: Strides and Thrashing

### Advance Organizer

**Goal.** Given a nested loop, a matrix and a cache, you will predict the miss count by hand and, where possible, repair the loop.

**What you need from earlier units**

- **Trace table (ch00.it05):** one row per step, recording what changed.
- **Miss kinds (ch07.it05):** a *compulsory* miss is the first touch of a block. A *capacity* miss happens because the cache is too small to have kept it. A *conflict* miss happens because too many blocks competed for the same set.
- **Locality (ch07.it01):** *spatial* locality means using neighbors of recent data. *Temporal* locality means reusing the same data soon.
- **Memory as numbered bytes (ch00.it04):** memory is one long line of bytes, even when your data looks like a grid.

**Use this procedure when** loops walk through arrays in a regular pattern. **Miss rate** here means misses ÷ accesses.

---

> [!question] Entry Prediction  
> `M` is an 8×8 matrix of 4-byte integers. The cache holds **4 blocks of 16 bytes**, is fully associative, uses LRU (least-recently-used) replacement, and starts empty.
>
> 
>
```c
// Loop R                          // Loop C
for (i = 0; i < 8; i++)            for (j = 0; j < 8; j++)
  for (j = 0; j < 8; j++)            for (i = 0; i < 8; i++)
    sum += M[i][j];                    sum += M[i][j];
```
>
> Both do 64 additions on the same 64 elements. How many misses does each have?

> [!check]- Answer & Why  
> **Loop R: 16 misses (25%). Loop C: 64 misses (100%).** The arithmetic and data are identical, but the *order* differs. Loop R uses all four numbers in a block right after loading it. Loop C uses one number, moves on, and the block is thrown out before the loop comes back for its neighbor.

---

### Conceptual Why + Worked Example

#### Step 1: Flatten the grid

A matrix is two-dimensional, but memory is not. C uses **row-major layout**: all of row 0 is stored first, then all of row 1, and so on.

$$
\text{address} = \text{base} + (i \times \text{COLS} + j) \times \text{element size}
$$

Here base = 0, COLS = 8 and size = 4, so `M[i][j]` is at byte $(i \times 8 + j) \times 4$. Its block number is the address ÷ 16, dropping the remainder.

|  | columns 0–3 | columns 4–7 |
| --- | --- | --- |
| row 0 | block 0 | block 1 |
| row 1 | block 2 | block 3 |
| row 2 | block 4 | block 5 |
| … | … | … |
| row 7 | block 14 | block 15 |

The same blocks as they sit in memory, with the first jumps of a walk down column 0:

```mermaid
flowchart LR
    B0["Block 0<br/>row 0, cols 0-3"] --> B1["Block 1<br/>row 0, cols 4-7"]
    B1 --> B2["Block 2<br/>row 1, cols 0-3"]
    B2 --> B3["Block 3<br/>row 1, cols 4-7"]
    B3 --> B4["Block 4<br/>row 2, cols 0-3"]
    B0 -. "column walk: +32 bytes" .-> B2
    B2 -. "+32 bytes" .-> B4
```

#### Step 2: Find the stride

The **stride** is the distance in bytes between one access and the next, as the *inner* loop advances.

- Loop R: `j` grows by 1, so the stride is **4 bytes**.
- Loop C: `i` grows by 1, which skips a whole row, so the stride is $8 \times 4 =$ **32 bytes**.

For one pass over data not yet in the cache, with block size $B$ and stride $s$:

- If $s < B$, about $B/s$ accesses share each block, so the miss rate is about $s/B$. Loop R gets $4/16 = 25\%$.
- If $s \ge B$, every access lands in a new block, so that pass misses every time.

The second case does not yet mean *every* access in the whole loop misses. A block loaded in one pass might still be there for the next one.

#### Step 3: Trace both loops

The cache column lists block numbers from least recently used (left) to most recent (right).

**Loop R**

| access | address | block | result | cache after |
| --- | --- | --- | --- | --- |
| M[0][0] | 0 | 0 | miss | 0 |
| M[0][1] | 4 | 0 | hit | 0 |
| M[0][2] | 8 | 0 | hit | 0 |
| M[0][3] | 12 | 0 | hit | 0 |
| M[0][4] | 16 | 1 | miss | 0, 1 |

The pattern *miss, hit, hit, hit* repeats for all 16 blocks: **16 misses**.

**Loop C**

| access | address | block | result | cache after |
| --- | --- | --- | --- | --- |
| M[0][0] | 0 | 0 | miss | 0 |
| M[1][0] | 32 | 2 | miss | 0, 2 |
| M[2][0] | 64 | 4 | miss | 0, 2, 4 |
| M[3][0] | 96 | 6 | miss | 0, 2, 4, 6 |
| M[4][0] | 128 | 8 | miss, evicts 0 | 2, 4, 6, 8 |
| … | … | … | … | … |
| M[7][0] | 224 | 14 | miss, evicts 6 | 8, 10, 12, 14 |
| M[0][1] | 4 | 0 | **miss again**, evicts 8 | 10, 12, 14, 0 |

Block 0 was needed again, but it had already been evicted. This repeats to the end: **64 misses** (16 compulsory, 48 capacity).

#### Step 4: Compare the working set with the cache

A loop's **working set** is the group of blocks it needs to keep in the cache so that its upcoming reuses will hit.

- Loop R needs **1** block at a time. It finishes with a block before moving on.
- Loop C needs **8** blocks: all those touched going down one column, because the next column wants them again. The cache holds 4.

**Thrashing** is what happens next: blocks are repeatedly evicted shortly before they are needed again, so the cache keeps loading data and gets little or no reuse from it.

#### Step 5: Repair by reordering

Swap the two `for` lines in Loop C, which gives Loop R. Misses fall from 64 to 16. The swap is safe here because an integer sum (without overflow) is the same in any order.

> [!warning] Two tempting beliefs, refuted by this trace  
> **"Identical arithmetic means identical speed."** Both loops do 64 additions, but one waits on memory 16 times and the other 64 times. A miss is much slower than a hit.
>
> **"Miss rate depends only on how much data is touched."** Both loops touch the same 16 blocks. Order alone changed the miss rate from 25% to 100%.

---

### Faded Example

`M` is now **16×16**, holding **8-byte** numbers. The cache has **8 blocks of 64 bytes**, fully associative, LRU, initially empty. `M` starts at address 0.

```c
for (j = 0; j < 16; j++)
  for (i = 0; i < 16; i++)
    total += M[i][j];
```

> [!question] Fill in the missing steps
>
> 1. Address of `M[i][j]` = $(i \times 16 + j) \times 8$ *(given)*
> 2. Inner-loop stride = ______ bytes
> 3. In one inner pass, accesses that share a block = ______
> 4. Distinct blocks touched in one inner pass = ______
> 5. Cache holds 8 blocks, so the verdict is ______
> 6. Total misses = ______ out of 256, a rate of ______
> 7. After swapping the loops, misses = ______
> 8. Keeping the *original* order, the smallest number of cache blocks that stops the thrashing = ______

> [!check]- Answer & Why  
> 2. **128.** Advancing `i` skips one row of 16 × 8 bytes.  
> 3. **1.** The stride exceeds the 64-byte block, so each access lands in a different block.  
> 4. **16.** There are 16 rows, and each contributes a different block.  
> 5. **Thrashing.** The working set of 16 blocks exceeds 8. With LRU and the same repeating order, each block is evicted before its turn comes again.  
> 6. **256, or 100%.**  
> 7. **32, or 12.5%.** The stride becomes 8, so each block gives 1 miss and 7 hits. The matrix is $256 \times 8 / 64 = 32$ blocks.  
> 8. **16 blocks.** Columns 0–7 then share 16 loaded blocks, and columns 8–15 share another 16. That is 32 misses in total.

---

### Boundary Conditions & Failure Modes

#### "It fits" may still thrash

Return to the 8×8 integer matrix. Use a **direct-mapped** cache (one possible slot per block) with 8 slots of 16 bytes. Capacity now equals Loop C's working set of 8 blocks.

The slot is `block mod 8` (the remainder after dividing by 8). Column 0 uses blocks 0, 2, 4, …, 14, which map to slots 0, 2, 4, 6, 0, 2, 4, 6. Blocks 8–14 evict blocks 0–6 immediately, and the odd-numbered slots sit unused.

Result: **64 misses**. A fully associative cache of the same size would have only 16, so the extra 48 are **conflict** misses. Always check the sets as well as the total capacity.

#### A big working set is not automatically fatal

A row-by-row walk over a huge matrix still hits on neighbors, because it uses them before eviction. It loses reuse *between* passes, but keeps reuse *within* a block.

#### When the recipe needs adjusting

| Situation | What changes |
| --- | --- |
| Later steps use results from earlier steps | Swapping loops may change the answer. Check dependences first. |
| Decimal (floating-point) sums | A new order can change rounding slightly. |
| Column-major languages (Fortran, MATLAB, Julia) | Columns are stored together, so the fast order flips. |
| Array does not start on a block boundary | Block groupings shift, so recount from real addresses. |

#### Real machines must be measured

Hand predictions ignore two things. **Hardware prefetching** is the processor guessing which block comes next and loading it early. **Compiler transformations** are rewrites of your code by the compiler, which can include swapping your loops.

If you have a C compiler, this experiment is optional. You only need to read the code. Build it with `cc -O1`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N 4096

int main(void) {
    int *a = malloc((size_t)N * N * sizeof *a);
    if (!a) return 1;
    for (int k = 0; k < N * N; k++) a[k] = 1;

    long long sum = 0;
    clock_t t0 = clock();
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) sum += a[i * N + j];
    clock_t t1 = clock();
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++) sum += a[i * N + j];
    clock_t t2 = clock();

    printf("row %.3f s, column %.3f s, sum %lld\n",
           (double)(t1 - t0) / CLOCKS_PER_SEC,
           (double)(t2 - t1) / CLOCKS_PER_SEC, sum);
    free(a);
    return 0;
}
```

Expect the column walk to be slower, but do not expect the time ratio to match a hand-counted miss ratio.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> `G` has **32 rows and 64 columns** of 4-byte numbers, row-major, starting at address **4096**. The cache has **16 blocks of 64 bytes**, fully associative, LRU, initially empty. Only accesses to `G` use it.
>
> 
>
```c
for (c = 0; c < 64; c++)
  for (r = 0; r < 32; r++)
    total += G[r][c];
```
>
> 1. What are the address and block number of `G[3][5]`?
> 2. What is the inner-loop stride?
> 3. How many misses are there, and what is the miss rate?
> 4. Repair the loop and recount.
> 5. If `G` had only **16 rows**, how would the *original* order behave?

> [!check]- Answer & Why
>
> 1. Address $= 4096 + (3 \times 64 + 5) \times 4 = 4884$. Block $= 4884 \div 64$, dropping the remainder, $= 76$.
> 2. $64 \times 4 = 256$ bytes, which is one full row.
> 3. One inner pass touches 32 different blocks, and the cache holds 16. It thrashes: **2048 misses, 100%**.
> 4. Put `r` outside and `c` inside. The stride becomes 4, and 16 elements share each block: $2048 / 16 =$ **128 misses, 6.25%**.
> 5. The working set is now 16 blocks, which exactly fits. There are 1024 accesses and **64 misses (6.25%)**. The loop order is unchanged, but the working set shrank enough to preserve reuse.

> [!question] Transfer: two matrices at once  
> This loop copies `A` into `B` with rows and columns swapped. Both are 8×8 matrices of 4-byte integers, stored separately, each starting on a block boundary.
>
> 
>
```c
for (i = 0; i < 8; i++)
  for (j = 0; j < 8; j++)
    B[j][i] = A[i][j];    // read A, then write B
```
>
> The cache has 4 blocks of 16 bytes, fully associative, LRU, initially empty. A write miss loads the block (write-allocate).
>
> Predict the misses for `A`, for `B`, and in total. Does swapping the two loops help?

> [!check]- Answer & Why  
> **As written: A has 16 misses, B has 64, for 80 of 128 (62.5%).**
>
> - `A` is read along its rows (stride 4). Its current block is reused often enough to stay recent, giving 1 miss per 4 accesses.
> - `B` is written down its columns (stride 32). It touches 8 different blocks before returning to any of them, so each is already gone.
>
> **Swapped: A has 64 misses, B has 16, and the total is still 80.** The problem has only moved from `B` to `A`. Element `(i, j)` of one matrix pairs with `(j, i)` of the other, so a short stride for one forces a long stride for the other. Loop swapping is a useful repair, but not a universal one.

---

### Retention Anchors

**Decision triggers**

- When you see nested loops over a matrix, ask which index changes fastest and how many bytes it jumps.
- When the inner stride is at least one block, count the blocks in a full inner pass and ask whether they survive until reused.
- When two arrays want opposite orders, expect swapping to fall short.

**Invariants**

- Flatten first: row-major index = $i \times \text{COLS} + j$.
- Stride decides how much you get from each loaded block.
- Working set, compared against capacity **and** sets, decides whether blocks survive for reuse.

**Error traps**

- Reading the stride from the outer loop instead of the inner one.
- Forgetting to multiply by the element size.
- Saying "stride ≥ block, so everything misses" without checking for reuse on the next pass.
- Saying "it fits in the cache" without checking the sets.
- Treating a hand count as a measured running time.

**Next:** you can now count misses. The next unit turns hits and misses into an average time per access, and adds more than one level of cache.
