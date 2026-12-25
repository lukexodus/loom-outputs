## IVF-PQ Scoring and Exact Rescoring

### Advance Organizer

**A failure to start from.** A support-search index stores compressed copies of its chunk vectors. For one query, the chunk that exact search ranks first comes back second, behind a similar chunk. If only the top result goes into the prompt, the model answers from the wrong evidence. Nothing crashes and no error is logged.

**Goal.** You will score compressed vectors quickly, then repair some of the ordering mistakes that compression causes.

**What you already have (refreshers):**

- **IVF search and `nprobe`:** vectors are grouped into *cells*, each with a *centroid* (the group average), and a query scans only the `nprobe` cells with the closest centroids.
- **Product quantization (PQ):** a vector is cut into slices, and each slice is replaced by the ID of its closest *codeword* (an entry in that slice's list, called a *codebook*).

**When this procedure applies.** Your index combines IVF with PQ codes (IVF-PQ), ranks by squared distance, and can still reach the full vectors for a few candidates.

> [!question] Entry Prediction
>
> 1. A vector has two slices. The query is at distance 3 from the stored vector in slice 1 and distance 4 in slice 2. Is the full distance 7?
> 2. You fetch full vectors for the best 100 compressed results and re-sort them. The true closest chunk was at compressed position 340. What happens?

> [!check]- Answer & Why
>
> 1. No. It is 5. **Squared** distances add across slices ($9 + 16 = 25$), and then $\sqrt{25} = 5$. Plain distances do not add.
> 2. It stays missing. Re-sorting changes the order of the 100 items you fetched. It cannot add item 340.

### Conceptual Why + Worked Example

#### Why one distance splits into a sum over slices

PQ lets you rebuild an approximate vector $\hat{x}$ by gluing the chosen codewords together. You want the squared distance from the query $q$ to $\hat{x}$.

Squared distance is a sum with one term per coordinate. Addition can be grouped in any way, so group the terms by slice. With $d$ coordinates and $m$ slices:

$$
\lVert q-\hat{x}\rVert^2=\sum_{t=1}^{d}(q_t-\hat{x}_t)^2=\sum_{j=1}^{m}\Big[\sum_{t\,\in\,\text{slice } j}(q_t-\hat{x}_t)^2\Big]
$$

Each bracket depends only on the query's slice $j$ and **one codeword**. A codebook has a limited number of codewords (usually 256, so one ID fits in one byte). You can therefore compute every possible bracket once, store the results in a **lookup table**, and score each chunk by reading one entry per slice and adding.

The query stays at full precision and only the stored vector is rounded. This is why the method is called *asymmetric distance computation*.

Ranking needs no square root, because a smaller squared distance always means a smaller distance.

#### Why PQ encodes residuals

A **residual** is a vector minus its cell's centroid: $r = x - c$. It says where the vector sits *within* its cell.

Vectors in one cell are near each other, so their residuals are usually much smaller and less spread out than the vectors themselves. The same number of codewords then covers a smaller region, which typically gives less rounding error.

The stored approximation is $\hat{x} = c + \hat{r}$, where $\hat{r}$ is the rebuilt residual. Therefore:

$$
q-\hat{x}=(q-c)-\hat{r}
$$

So the table is built from the **query's residual** $q - c$. That residual changes with the centroid, so conceptually **each probed cell gets its own table**. Libraries may share parts of this arithmetic, but the scores mean the same thing.

#### Why a second pass helps

Table scores are exact distances to the *rounded* vectors, not to the originals. Two close candidates can swap places.

**Rescoring** means keeping the best $R$ candidates by table score (the *shortlist*), fetching their full vectors, and sorting them again by exact distance. Choose $R$ larger than the number of results $k$ that you want to return.

```mermaid
flowchart TD
    Q["Query vector q at full precision"] --> P["Pick the nprobe closest centroids"]
    P --> R["For one probed cell: query residual = q minus centroid"]
    R --> T["Build table: every slice against every codeword"]
    T --> S["For each permitted chunk in the cell: add one table entry per slice"]
    S -->|"next probed cell"| R
    S --> L["Keep the R lowest scores across all probed cells"]
    L --> F["Fetch full vectors for those R IDs only"]
    F --> E["Compute exact distances, sort, keep k"]
```

#### Worked example: setup

The numbers are tiny so you can check them by hand: 4 coordinates, 2 slices, 4 codewords per slice, and `nprobe` = 1.

The query is $q = (12, 11, 21, 24)$. The probed cell has centroid $c = (10, 10, 20, 20)$.

| Codeword ID | Slice 1 codebook | Slice 2 codebook |
| --- | --- | --- |
| 0 | (−2, −2) | (−2, 0) |
| 1 | (2, 0) | (0, 4) |
| 2 | (0, 2) | (2, 2) |
| 3 | (3, 2) | (0, −2) |

#### Step 1: encode the chunks (done offline, during ingestion)

Subtract the centroid, then pick the closest codeword for each slice. This happens before any query arrives, which is why it uses no query information.

| Chunk | Full vector | Residual, by slice | Code |
| --- | --- | --- | --- |
| D1 | (13, 11, 20, 24) | (3, 1) and (0, 4) | (3, 1) |
| D2 | (12, 10, 20, 23) | (2, 0) and (0, 3) | (1, 1) |
| D3 | (10, 12, 23, 22) | (0, 2) and (3, 2) | (2, 2) |
| D4 | (8, 9, 18, 21) | (−2, −1) and (−2, 1) | (0, 0) |

#### Step 2: form the query residual

$q - c = (2, 1, 1, 4)$, so slice 1 is $(2, 1)$ and slice 2 is $(1, 4)$. This puts the query in the same "measured from the centroid" frame as the codes.

#### Step 3: build the table

Each entry is the squared distance from a query slice to a codeword. For example, slice 1 against codeword 3 is $(2-3)^2 + (1-2)^2 = 2$.

| Codeword ID | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Slice 1, query (2, 1) | 25 | 1 | 5 | 2 |
| Slice 2, query (1, 4) | 25 | 1 | 5 | 37 |

#### Step 4: score the codes by lookup

No chunk vector is rebuilt or read. Each code picks one entry from each row.

| Chunk | Code | Table score | Exact distance (for checking) |
| --- | --- | --- | --- |
| D2 | (1, 1) | 1 + 1 = **2** | 3 |
| D1 | (3, 1) | 2 + 1 = **3** | 2 |
| D3 | (2, 2) | 5 + 5 = **10** | 13 |
| D4 | (0, 0) | 25 + 25 = **50** | 38 |

Here is the failure from the start of the unit. Compression puts D2 first, but D1 is truly closer.

#### Steps 5 and 6: shortlist, then rescore

With $R = 2$, the shortlist is D2 and D1. Their exact distances are 3 and 2, so the final top result is **D1**.

In *index recall* terms (the share of exact top-$k$ results that the index returns), recall@1 rose from 0 to 1.

#### The same procedure in plain Python

```python
def sq_dist(a, b):
    total = 0
    for x, y in zip(a, b):
        total += (x - y) ** 2
    return total

def build_table(residual, codebooks):
    w = len(residual) // len(codebooks)      # width of one slice
    return [[sq_dist(residual[j*w:(j+1)*w], word) for word in book]
            for j, book in enumerate(codebooks)]

def search(q, probed, centroids, cells, codebooks, codes, full, allowed, R, k):
    scored = []
    for cell in probed:
        residual = [a - b for a, b in zip(q, centroids[cell])]
        table = build_table(residual, codebooks)   # new table for each cell
        for doc in cells[cell]:
            if doc not in allowed:                 # filter BEFORE the shortlist
                continue
            score = 0
            for j, code in enumerate(codes[doc]):
                score += table[j][code]
            scored.append((score, doc))
    shortlist = sorted(scored)[:R]                 # ties break by ID
    exact = [(sq_dist(q, full[doc]), doc) for _, doc in shortlist]
    return sorted(exact)[:k]

codebooks = [[(-2,-2), (2,0), (0,2), (3,2)],
             [(-2,0), (0,4), (2,2), (0,-2)]]
centroids = {"c1": (10,10,20,20)}
cells = {"c1": ["D1", "D2", "D3", "D4"]}
codes = {"D1": (3,1), "D2": (1,1), "D3": (2,2), "D4": (0,0)}
full = {"D1": (13,11,20,24), "D2": (12,10,20,23),
        "D3": (10,12,23,22), "D4": (8,9,18,21)}

print(search((12,11,21,24), ["c1"], centroids, cells, codebooks,
             codes, full, set(full), R=2, k=1))   # [(2, 'D1')]
```

#### Why this is worth it at realistic size

Take 768 coordinates, 96 slices of 8 coordinates, and 256 codewords per slice. A code takes 96 bytes, while a full vector at 4 bytes per number takes 3,072 bytes.

Now probe 16 cells of 1,000 chunks each, with $R = 100$. Count one lookup or one squared difference as one operation:

| Work | Operations |
| --- | --- |
| Build 16 tables: 16 × 96 × 256 × 8 | 3,145,728 |
| Score codes: 16,000 × 96 | 1,536,000 |
| Rescore: 100 × 768 | 76,800 |
| **Total** | **4,758,528** |
| Exact scan of the same 16,000 chunks | 12,288,000 |

The table is a fixed cost per cell, and the saving comes from reusing it across many chunks. Real speed also depends on memory layout and hardware.

### Faded Example

Continue the worked example with `nprobe` = 2 and $R = 3$. The second probed cell has centroid $c_2 = (14, 13, 20, 26)$. The query and codebooks are unchanged.

| Chunk in cell 2 | Code | Full vector |
| --- | --- | --- |
| E1 | (0, 3) | (11, 10, 20, 23) |
| E2 | (0, 0) | (12, 10, 18, 26) |

> [!question] Fill in the missing steps
>
> 1. Query residual for cell 2: ______
> 2. Table row for slice 1: ______ and for slice 2: ______
> 3. Table scores for E1 and E2: ______
> 4. The shortlist of 3 across **both** cells: ______
> 5. Exact distances and final order: ______
> 6. What would E1 score if you wrongly reused cell 1's table?

> [!check]- Answer & Why
>
> 1. $q - c_2 = (-2, -2, 1, -2)$. The residual depends on the centroid, so it differs from cell 1.
> 2. Slice 1: 0, 20, 20, 41. Slice 2: 13, 37, 17, 1.
> 3. E1 = 0 + 1 = 1. E2 = 0 + 13 = 13.
> 4. E1 (1), D2 (2), D1 (3). There is **one** shortlist for all probed cells. Scores are comparable because each estimates the distance from the same query to a stored vector.
> 5. E1 = 4, D2 = 3, D1 = 2, so the order is D1, D2, E1. The compressed winner drops to third.
> 6. $25 + 37 = 62$. E1 would fall out of the shortlist, because its code means "offset from $c_2$" and the table measured offsets from $c_1$.

### Boundary Conditions & Failure Modes

#### Rescoring cannot recover what never reached the shortlist

In the worked example, set $R = 1$. The shortlist holds only D2, so rescoring returns D2. D1 is never examined.

A true neighbor can be lost at two separate gates:

| What the trace shows for the missed chunk | Cause | What to change |
| --- | --- | --- |
| Its cell was not probed | Cell-boundary miss | Raise `nprobe` (raising $R$ does nothing) |
| Its cell was probed, but its table rank is beyond $R$ | Compression error | Raise $R$, or use a finer code (more slices) |

Find the missed chunks by comparing against brute-force results, and change one setting at a time. Raising `nprobe` also adds competitors for the same $R$ places, so check $R$ again afterwards.

#### Permissions: filter before the shortlist

Suppose a tenant owns 2% of the chunks and $R = 50$. If you filter **after** shortlisting and matches are spread evenly, only about 1 of the 50 belongs to that tenant. Rescoring cannot fill the other places, and other tenants' data has entered a later stage.

Skip forbidden IDs during the code scan, as the Python does, using permissions from the authenticated user. If the probed cells hold too few permitted chunks, you may need a higher `nprobe`.

#### "Exact" means exact for the embedding only

Rescoring removes compression error from the shortlist's order. It does not make the nearest vector the most relevant one.

- If the embedding blurs error codes `E-4012` and `E-4021`, the full vectors carry the same blur. Dense retrieval does not replace BM25 for identifiers.
- If chunking cut table values away from their headers, a more precise distance cannot restore the headers.

#### Other limits

- **Unit vectors:** for two length-1 vectors, squared distance equals $2 - 2\cos$, so exact rankings by distance and cosine agree. A rebuilt $\hat{x}$ generally does not have length 1, so converting table scores to cosine is only approximate.
- **Small cells:** in the 768-coordinate setup, building a table pays off only when $196{,}608 + 96n < 768n$, which means $n \ge 293$ chunks per cell (by operation count).
- **Storage:** rescoring needs the full vectors to be kept. Holding them all in memory gives up the memory saving. They can sit on disk, at the price of $R$ reads per query.
- **Consistency:** codes and full vectors must come from the same embedding model version and the same chunk version.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Query $q = (6, 8, 4, 5)$. One probed cell with centroid $c = (5, 5, 5, 5)$.
>
> Slice 1 codewords: 0 = (0, 0), 1 = (0, 3), 2 = (2, 2).  
> Slice 2 codewords: 0 = (0, 0), 1 = (−2, 1), 2 = (0, 2).
>
| Chunk | Code | Full vector |
| --- | --- | --- |
| F | (1, 0) | (5, 9, 5, 4) |
| G | (2, 0) | (8, 7, 4, 5) |
| H | (2, 1) | (7, 8, 3, 5) |
>
> With $R = 2$ and $k = 1$, what is returned? Is it the true closest chunk? What is the smallest $R$ that fixes it?

> [!check]- Answer & Why  
> The query residual is $(1, 3, -1, 0)$. The table rows are 10, 1, 2 for slice 1 and 1, 2, 5 for slice 2.
>
> Table scores are F = 2, G = 3, H = 4. The shortlist is F and G. Their exact distances are 4 and 5, so **F** is returned.
>
> It is not the true closest. H has exact distance 2. Its rebuilt vector $(7, 7, 3, 6)$ is at distance 4 from the query, so rounding pushed it down to third. $R = 3$ is the smallest value that includes it. Rescoring F and G perfectly could never reveal H.

> [!question] Transfer: diagnose four misses  
> A multi-tenant search uses `nprobe` = 8, $R = 100$, $k = 10$, and applies the permission filter **after** rescoring. Four chunks that the user is allowed to read were expected but are absent. Name the cause and fix for each.
>
> - **A:** its cell was not probed.
> - **B:** its cell was probed. Its table rank is 340, and it would be rank 320 among permitted chunks.
> - **C:** exact search over permitted chunks ranks it 57th.
> - **D:** its cell was probed. Its table rank is 180, and 170 of the chunks above it belong to other tenants.

> [!check]- Answer & Why
>
> - **A:** cell-boundary miss. Raise `nprobe`. No value of $R$ helps, because the chunk is never scored.
> - **B:** compression error. Moving the filter alone is not enough, since 320 is still beyond 100. Also raise $R$ to at least 320, or use a finer code.
> - **C:** not an index failure, because exact search also leaves it out of the top 10. Examine the chunk text, the embedding, and whether lexical search finds it.
> - **D:** filtering too late. Among permitted chunks it is rank $179 - 170 + 1 = 10$. Filtering during the scan puts it well inside the shortlist.
>
> All four look identical in the final answer. The per-stage trace is what separates them.

### Retention Anchors

**Decision triggers**

- Right chunks are shortlisted but in the wrong order: rescore with full vectors.
- A true neighbor's cell was skipped: raise `nprobe`.
- A true neighbor was scored but ranked beyond $R$: raise $R$ or refine the code.
- Exact search also misses it: look outside the index, at chunking, the embedding, or lexical retrieval.

**Invariants**

- Squared distance adds across slices. Plain distance does not.
- With residual codes, the table is built from $q - c$ for the probed cell.
- Permission filtering happens before shortlisting.
- Rescoring can reorder or cut the shortlist, never enlarge it.

**Common error traps**

- Reusing one cell's table on another cell's codes.
- Treating a table score as the exact distance to the original vector.
- Setting $R = k$: rescoring then reorders the same results, so recall@$k$ cannot improve.
- Reading "exact rescoring" as "correct retrieval".
