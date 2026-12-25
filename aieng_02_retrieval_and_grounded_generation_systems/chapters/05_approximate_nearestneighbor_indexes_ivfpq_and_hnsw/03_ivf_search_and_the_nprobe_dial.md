## IVF Search and the nprobe Dial

### Advance Organizer

**Goal.** By the end of this unit you can:

- implement IVF search in plain Python
- predict which true neighbors a shallow search will miss
- plot the quality you get against the work you pay for

**Where this fits.** *Flat search* compares the query with every stored vector. It is exact, but its work grows with the size of the collection. *Approximate nearest-neighbor (ANN)* search does less work and accepts that it may miss some results. You measure that loss with **index recall**: the fraction of the exact top-k (the k closest vectors) that the faster search also returns.

**Prerequisite refresher.** k-means picks a set of **centroids** (group averages). An **inverted file (IVF)** stores, for each centroid, the list of IDs of the vectors closest to it.

Three words you will use throughout:

| Term | Plain meaning |
| --- | --- |
| **Cell** | The region of space closer to one centroid than to any other |
| **nlist** | How many cells the index has |
| **nprobe** | How many of those cells a query searches |

**When to use this procedure.** It applies when flat search does too much work per query and your application can tolerate missing an occasional neighbor.

> [!question] Entry Prediction  
> An index has two centroids, A = (3, 3) and B = (11, 3). A query sits at q = (6, 4), closer to A. A naive search scans only A's list.
>
> Is the single closest stored vector to q guaranteed to be in that list? If not, where could it hide?

> [!check]- Answer & Why  
> **No.** Take a stored vector at (8, 4). It is closer to B than to A, so it is filed under B. Yet it is only 2 units from q.
>
> A vector's cell depends on **its own** distance to the centroids. The query plays no part in that decision. Two points can sit close together on opposite sides of a cell border.

### Conceptual Why + Worked Example

#### The picture

The index below has 16 vectors in 4 cells. Dashed lines are cell borders. Squares are centroids, dots are stored vectors, and the diamond is the query q = (6, 4). The circle reaches out to the third-closest vector.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 470" width="100%" style="max-width:480px" role="img">  
<title>Four IVF cells, a query near a border, and its three true neighbors (svg_diagram)</title>  
<rect x="40" y="230" width="210" height="210" fill="`#4c8dd6`" opacity="0.12" />  
<rect x="250" y="230" width="210" height="210" fill="`#e0903a`" opacity="0.14" />  
<rect x="40" y="20" width="210" height="210" fill="`#58a866`" opacity="0.12" />  
<rect x="250" y="20" width="210" height="210" fill="`#9a6cc4`" opacity="0.12" />  
<rect x="40" y="20" width="420" height="420" fill="none" stroke="currentColor" opacity="0.4" />  
<line x1="250" y1="20" x2="250" y2="440" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="40" y1="230" x2="460" y2="230" stroke="currentColor" stroke-dasharray="6 4" />  
<circle cx="220" cy="320" r="108" fill="none" stroke="`#d64545`" stroke-width="1.5" />  
<g fill="currentColor">  
<rect x="124" y="344" width="12" height="12" /><rect x="364" y="344" width="12" height="12" /><rect x="124" y="104" width="12" height="12" /><rect x="364" y="104" width="12" height="12" />  
<circle cx="100" cy="380" r="4" /><circle cx="70" cy="350" r="4" />  
<circle cx="400" cy="380" r="4" /><circle cx="400" cy="290" r="4" /><circle cx="400" cy="410" r="4" />  
<circle cx="190" cy="200" r="4" /><circle cx="70" cy="110" r="4" /><circle cx="100" cy="50" r="4" /><circle cx="160" cy="80" r="4" />  
<circle cx="340" cy="140" r="4" /><circle cx="400" cy="140" r="4" /><circle cx="340" cy="80" r="4" /><circle cx="400" cy="80" r="4" />  
</g>  
<g fill="`#d64545`">  
<circle cx="190" cy="260" r="6" /><circle cx="160" cy="410" r="6" /><circle cx="280" cy="320" r="6" />  
<path d="M220 311 L229 320 L220 329 L211 320 Z" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="200" y="256">a1</text><text x="138" y="414">a2</text><text x="290" y="316">b1</text><text x="200" y="196">c1</text><text x="208" y="308">q</text>  
<text x="46" y="434" font-weight="bold">Cell A</text><text x="408" y="434" font-weight="bold">Cell B</text><text x="46" y="36" font-weight="bold">Cell C</text><text x="408" y="36" font-weight="bold">Cell D</text>  
<text x="244" y="462">x = 7</text><text x="4" y="234">y = 7</text>  
</g>  
</svg>

The query is in cell A, but its circle of true neighbors crosses into cell B. That is where b1 lives.

#### The procedure and why each step works

```mermaid
flowchart TD
    Q["Query vector q"] --> R["1. Compare q with all nlist centroids"]
    R --> P["2. Keep the nprobe closest cells"]
    P --> S["3. Score every vector in those cells' lists"]
    S --> K["4. Sort by distance, then ID; return top k"]
```

1. **Rank the centroids.** A centroid summarizes where its group sits, so a nearby centroid suggests nearby vectors. It is a clue, not a guarantee.
2. **Probe the nearest cells.** *Probing* a cell means opening its list and examining what is inside. Probing several cells covers neighbors just across a border.
3. **Score the actual vectors.** Centroids only choose where to look. The final ranking uses real query-to-vector distances.
4. **Sort with a tie-break.** Equal distances then give the same order every run.

We use **squared distance** (smaller is closer), which ranks points in the same order as ordinary distance.

#### The code

```python
def sq_dist(a, b):
    total = 0
    for x, y in zip(a, b):
        total += (x - y) ** 2
    return total

def rank_cells(point, centroids):
    # closest centroid first; the cell name breaks ties
    return sorted(centroids, key=lambda c: (sq_dist(point, centroids[c]), c))

def build_lists(vectors, centroids):
    lists = {c: [] for c in centroids}
    for vid, v in vectors.items():
        lists[rank_cells(v, centroids)[0]].append(vid)   # one vector, one cell
    return lists

def top_k(query, ids, vectors, k):
    scored = sorted((sq_dist(query, vectors[vid]), vid) for vid in ids)
    return [vid for _, vid in scored[:k]]

def flat_search(query, vectors, k):
    return top_k(query, vectors, vectors, k)             # the exact answer

def ivf_search(query, centroids, lists, vectors, k, nprobe):
    probed = rank_cells(query, centroids)[:nprobe]       # steps 1 and 2
    ids = [vid for c in probed for vid in lists[c]]      # candidates
    return top_k(query, ids, vectors, k), len(ids), probed   # steps 3 and 4

def index_recall(found, exact):
    return len(set(found) & set(exact)) / len(exact)

centroids = {"A": (3, 3), "B": (11, 3), "C": (3, 11), "D": (11, 11)}
vectors = {
    "a1": (5, 6),   "a2": (4, 1),   "a3": (2, 2),   "a4": (1, 3),
    "b1": (8, 4),   "b2": (12, 2),  "b3": (12, 5),  "b4": (12, 1),
    "c1": (5, 8),   "c2": (1, 11),  "c3": (2, 13),  "c4": (4, 12),
    "d1": (10, 10), "d2": (12, 10), "d3": (10, 12), "d4": (12, 12),
}
lists = build_lists(vectors, centroids)
```

#### The trace for q = (6, 4), k = 3

**Rank the cells.** The squared distances to the centroids are A = 10, B = 26, C = 58, D = 74.

**Find the exact answer** (flat search): b1 (4), a1 (5), a2 (13). The number in brackets is the squared distance.

**Turn the dial:**

| nprobe | Cells probed | Vectors scanned | Returned top-3 | Index recall |
| --- | --- | --- | --- | --- |
| 1 | A | 4 | a1, a2, a3 | 2/3 |
| 2 | A, B | 8 | **b1**, a1, a2 | 3/3 |
| 3 | A, B, C | 12 | b1, a1, a2 | 3/3 |
| 4 | all | 16 | b1, a1, a2 | 3/3 |

At nprobe = 1 the search misses **the single nearest vector**. It still returns three plausible results and raises no error.

> **Misconception refuted:** "The true nearest neighbor always lies in the cell of the nearest centroid." Here the nearest centroid is A, and the nearest neighbor is in B.

This is a **cell-boundary miss**: a true neighbor is lost because it was filed in a cell the query did not probe.

#### Predicting a miss before you run it

A true top-k vector has fewer than k vectors ahead of it in the whole collection. So it also has fewer than k ahead of it among any set of candidates. With exact scoring and the same tie-break, this gives a simple rule:

> **A true neighbor is returned exactly when its cell is probed.**

To predict recall, write down the *cell rank* of each true neighbor (1 = nearest centroid). Here b1 has rank 2, while a1 and a2 have rank 1. Any neighbor whose cell rank exceeds nprobe is missed.

#### The nprobe trade-off

$$
\text{comparisons per query} = \text{nlist} + \sum_{c\,\in\,\text{probed cells}} (\text{number of IDs in list } c)
$$

Raising nprobe scans more vectors, so it costs more work. In return, recall for a given query can rise or stay the same, but never fall. This is the **nprobe trade-off**, a concrete form of the approximation bargain from the index recall unit.

At larger scale, take 1,000,000 vectors in 1,000 equal-sized cells with nprobe = 10. That is $1{,}000 + 10 \times 1{,}000 = 11{,}000$ comparisons, or 1.1% of a flat scan. The arithmetic says nothing about recall, which you must measure.

#### The curve for this query

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 250" width="100%" style="max-width:460px" role="img">  
<title>Index recall at 3 against vectors scanned for one query (svg_diagram)</title>  
<path d="M60 30 L60 200 L440 200" fill="none" stroke="currentColor" />  
<polyline points="150,93 240,40 330,40 420,40" fill="none" stroke="`#4c8dd6`" stroke-width="2.5" />  
<g fill="`#4c8dd6`"><circle cx="150" cy="93" r="5" /><circle cx="240" cy="40" r="5" /><circle cx="330" cy="40" r="5" /><circle cx="420" cy="40" r="5" /></g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="34" y="44">1.0</text><text x="34" y="124">0.5</text><text x="46" y="204">0</text>  
<text x="146" y="216">4</text><text x="236" y="216">8</text><text x="324" y="216">12</text><text x="414" y="216">16</text>  
<text x="160" y="108">nprobe 1</text><text x="216" y="60">nprobe 2</text><text x="306" y="60">nprobe 3</text><text x="390" y="60">nprobe 4</text>  
<text x="200" y="240">Vectors scanned</text><text x="64" y="22">Index recall@3</text>  
</g>  
</svg>

One query gives a jagged, unreliable curve. A real curve averages many queries, which you do next.

### Faded Example

Use the same index with a second query, **q2 = (6, 9)**, and k = 3. Its exact top-3 is c1 (2), a1 (10), c4 (13).

> [!question] Fill in the missing steps  
> **Step 1.** Compute q2's squared distance to all four centroids and rank the cells.
>
> **Step 2.** *Before listing any results*, use the cell-rank rule to predict recall at nprobe = 1, 2, 3, 4.
>
> **Step 3.** Complete the code that builds the curve, averaged over both queries:
>
> 
>
```python
queries = [(6, 4), (6, 9)]
curve = []
for nprobe in range(1, len(centroids) + 1):
    recalls, scanned = [], []
    for q in queries:
        exact = ________
        found, n, _ = ________
        recalls.append(________)
        scanned.append(n)
    curve.append((________, ________))   # (x, y) for the plot
```
>
> **Step 4.** Write down the four (vectors scanned, mean recall) points.

> [!check]- Answer & Why  
> **Step 1.** C = 13, D = 29, A = 45, B = 61. The order is C, D, A, B.
>
> **Step 2.** c1 and c4 are in C (cell rank 1). a1 is in A (cell rank **3**).
>
| nprobe | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Recall@3 | 2/3 | 2/3 | 3/3 | 3/3 |
>
> The second probe adds 4 vectors of work and **no recall**, because D holds none of the true top-3. The returned list still changes (d1 enters it), but a different list is not necessarily a better one.
>
> **Step 3.**
>
> 
>
```python
        exact = flat_search(q, vectors, 3)
        found, n, _ = ivf_search(q, centroids, lists, vectors, 3, nprobe)
        recalls.append(index_recall(found, exact))
        scanned.append(n)
    curve.append((sum(scanned) / len(scanned), sum(recalls) / len(recalls)))
```
>
> Recall compares against **flat search on the same vectors**, because that is the answer the index is trying to reproduce.
>
> **Step 4.** (4, 0.67), (8, 0.83), (12, 1.0), (16, 1.0).
>
> To draw it:
>
> 
>
```python
import matplotlib.pyplot as plt
xs, ys = zip(*curve)
plt.plot(xs, ys, marker="o")
plt.xlabel("Vectors scanned")
plt.ylabel("Mean index recall@3")
plt.show()
```

### Boundary Conditions & Failure Modes

#### Where the procedure bends

- **Uneven cells.** nprobe counts cells, not vectors. One crowded list can cost more than several sparse ones, so plot against *vectors scanned*.
- **Short result lists.** If the probed cells hold fewer than k vectors, you get fewer than k results. Recall still divides by the size of the exact answer.
- **Full probing.** nprobe = nlist matches flat search but *adds* nlist centroid comparisons. In the toy index, that is 20 comparisons instead of 16. Even nprobe = 3 costs 4 + 12 = 16, which saves nothing.
- **Mismatched measures.** Assign vectors to cells and rank cells for queries with the same measure. Centroids of length-1 vectors are usually shorter than 1, so dot product and distance can rank *centroids* differently.
- **Many dimensions.** A flat drawing shows only a few borders. With hundreds of dimensions there are many more directions in which neighbors can be split apart, so measure recall on your real embeddings.

#### Permissions: filter while gathering candidates

Suppose a tenant may see only b1 and c1, and asks q = (6, 4). Check permission **before** a vector is scored:

```python
ids = [vid for c in probed for vid in lists[c] if vid in allowed]
```

| nprobe | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Results | none | b1 | b1, c1 |

This keeps restricted IDs from leaving the search. It does **not** guarantee k results, because permitted vectors may sit in unprobed cells. Post-filtering after top-k is worse: forbidden vectors occupy result slots and then vanish, and it is easy for their text to reach a later stage first.

For a tenant with very few vectors, skip the cells and run flat search over just the allowed IDs. It is exact and cheap. Measure recall for filtered queries against flat search **with the same filter**.

#### What nprobe cannot fix

IVF only imitates flat dense search. It does not repair severed table headers, blurred identifiers, or an ungrounded answer. Diagnose in this order:

| Observation | Likely stage | Next action |
| --- | --- | --- |
| Gold chunk in flat top-k, absent from IVF | Index | Check its cell rank; raise nprobe |
| Gold chunk absent from flat top-k too | Chunking or retrieval method | Inspect the chunk; try lexical (BM25) retrieval for exact terms |
| Gold chunk retrieved, answer still wrong | Later stage | Check the assembled prompt and the generation |

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Predict the curve  
> An index has 100 vectors in 5 cells. For one query, the cells in centroid order are:
>
| Cell rank | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Cell | Q | T | P | S | R |
| Vectors in list | 10 | 15 | 40 | 5 | 30 |
| True top-5 members inside | 2 | 1 | 0 | 1 | 1 |
>
> Give (vectors scanned, recall@5) for each nprobe. What is the smallest nprobe with recall of at least 0.8? What does nprobe = 5 cost in total comparisons?

> [!check]- Answer & Why
>
| nprobe | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Vectors scanned | 10 | 25 | 65 | 70 | 100 |
| Recall@5 | 0.4 | 0.6 | 0.6 | 0.8 | 1.0 |
>
> The smallest is **nprobe = 4**. Cell P costs 40 vectors and contributes nothing, but IVF cannot know that in advance: it probes in centroid order.
>
> nprobe = 5 costs 100 + 5 = **105** comparisons, more than flat search.

> [!question] 2. Implement it  
> Without looking above, write `ivf_search`. Then write `needed_nprobe(query, centroids, lists, vectors, k)`, which returns the smallest nprobe that reaches recall 1.0.

> [!check]- Answer & Why  
> Compare `ivf_search` with the worked code: rank centroids, take nprobe cells, gather IDs, score real vectors, sort by (distance, ID), cut to k.
>
> 
>
```python
def needed_nprobe(query, centroids, lists, vectors, k):
    exact = flat_search(query, vectors, k)
    cell_rank = {}
    for rank, c in enumerate(rank_cells(query, centroids), start=1):
        for vid in lists[c]:
            cell_rank[vid] = rank
    return max(cell_rank[vid] for vid in exact)
```
>
> It takes the **maximum** rank because every true neighbor's cell must be probed. It needs the exact answer, so it is an evaluation tool, not a shortcut for live queries.

> [!question] 3. Transfer: three support tickets  
> A multi-tenant help-desk search uses IVF with nprobe = 10. Diagnose each case and choose an action.
>
> - **A.** The gold chunk is rank 2 in flat search and missing from IVF results.
> - **B.** A query for "error E-4012" returns text about E-4021. The E-4012 chunk is rank 57 in flat search, and k = 5.
> - **C.** A tenant owns 30 of 1,000,000 chunks. Permission is checked during candidate gathering, yet the search often returns nothing.

> [!check]- Answer & Why  
> **A. Cell-boundary miss.** Flat search proves the embedding ranks the chunk well, so the index lost it. Raise nprobe and re-measure both recall and vectors scanned across many queries.
>
> **B. Not an index failure.** IVF tries to copy flat search, and flat search already ranks the chunk far below k. A larger nprobe is the wrong fix. This is look-alike identifier confusion, so add lexical (BM25) retrieval with identifier-preserving tokenization. Also confirm the chunk is intact.
>
> **C. The tenant's vectors are in unprobed cells.** Run flat search over the tenant's 30 allowed chunks: 30 comparisons with exact results. Do not remove the permission check or move it after top-k.

### Retention Anchors

**Decision triggers**

- Flat search finds it and IVF does not → suspect the **cell-boundary miss**.
- Flat search misses it too → look **upstream of the index**.
- A heavily restricted tenant gets short results → consider **flat search over the allowed IDs**.

**Invariants**

- With exact scoring and a consistent tie-break, a true neighbor is returned exactly when its cell is probed (and the filter allows it).
- For a fixed query and index, raising nprobe never lowers index recall.
- Total comparisons = nlist + vectors scanned in the probed lists.

**Error traps**

- "The nearest centroid's cell holds the nearest vector." It may not.
- "Higher nprobe always improves recall." It may only add work.
- "Index recall of 1.0 means the results are relevant." It means only that they match flat search.
