## Filtered Vector Search

### Advance Organizer

You are in Chapter 7, Permission-Aware and Multi-Tenant Retrieval. A **tenant** is one customer's walled-off data, and each search may return only chunks the current user is allowed to read.

**A concrete failure.** A help-desk corpus holds 100,000 chunks. A user at tenant Birch may read 100 of them. She asks, "How do I clear ERR-4012?"

1. Dense search returns the top 10 chunks from the whole corpus.
2. The permission filter runs afterwards. If Birch's chunks are scattered at random, the expected number of survivors is $10 \times 0.001 = 0.01$, so the list is almost always empty.
3. The language model receives no evidence, answers from memory, and invents reset steps. That is an ungrounded claim.

Filtering later, at the prompt, is worse, because restricted text has already reached the reranker, logs and traces. So the filter must act **inside** the search. This unit asks what that does to each index.

```mermaid
flowchart LR
    U["Verified user and groups"] --> P["One authorization rule"]
    P --> A["Allowed-ID set A"]
    Q["Query"] --> B["BM25: filter while adding scores"]
    Q --> D["Dense: filtered vector search (this unit)"]
    A --> B
    A --> D
    B --> F["Rank fusion"]
    D --> F
    F --> R["Rerank and pack"]
    R --> G["Grounded answer or abstain"]
```

**Refreshers**

- **Exact search (ch04.it03):** score every vector and keep the best k.
- **IVF (ch05.it03):** vectors are grouped into `nlist` cells around centroids, and a query scans only the `nprobe` nearest cells.
- **HNSW (ch05.it07):** a layered neighbor graph in which `M` controls links per node and `ef` controls how many candidates the search keeps.
- **One authorization rule (ch07.it01):** a single predicate (a yes/no test) decides what a principal (verified user plus groups) may read, and the default is no.

**Symbols.** $N$ is the corpus size. $A$ is the allowed set and $|A|$ is its count. **Selectivity** is $s = |A|/N$. A *very selective* filter has a very small $s$.

> [!question] Entry Prediction  
> A graph index over 20,000 vectors has recall@10 of 1.00 with `ef = 100`. A filter now allows only 200 of them (1%).
>
> 1. If the search **never steps onto** a blocked vector, is recall@10 closer to 1.00, 0.70 or 0.00?
> 2. If the search **may walk through** blocked vectors but never returns them, will it compare the query with fewer or more than 200 vectors?

> [!check]- Answer & Why
>
> 1. In the experiment below it was **0.00**. The allowed vectors are too thinly spread to be linked to one another, so the walk cannot reach them.
> 2. Far **more**: about 18,800 on average. Recall was 1.00, but simply checking all 200 allowed vectors would have taken 200 comparisons.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A seven-node graph

The query sits at position 10 on a line. Each node's distance $d$ is its gap from 10. Only **B, F and G** are allowed. You want `k = 2` results with `ef = 2`, starting at B.

```mermaid
graph LR
    A["A: d=9, blocked"] --- B["B: d=8, ALLOWED"]
    B --- C["C: d=7, blocked"]
    C --- D["D: d=5, blocked"]
    D --- E["E: d=4, blocked"]
    E --- F["F: d=2, ALLOWED"]
    F --- G["G: d=1, ALLOWED"]
    A --- C
    C --- E
    E --- G
    classDef ok stroke-width:4px
    class B,F,G ok
```

The correct answer is G then F.

Greedy and beam search (ch05.it06) keep two lists:

- **To-expand:** nodes whose neighbors you have not looked at yet.
- **Results:** the best `ef` nodes found so far.

The search stops when the results list is full and the closest node waiting to be expanded is farther than the worst result.

**Filtering during index traversal** means applying the permission test while the walk is running. (*Traversal* just means walking the graph link by link.) There are two ways to do it.

| Variant | Blocked node can be walked through? | Blocked node can be a result? |
| --- | --- | --- |
| **Prune** | No | No |
| **Pass-through** | Yes | No |

#### Worked example: prune

1. Start at B. Results are {B}.
2. B's neighbors are A and C. Both are blocked, so both are ignored.
3. Nothing is left to expand, so the search stops.

It returns **only B**, the worst allowed node. Recall@2 is 0/2. F and G are allowed, but every route to them crosses a blocked node.

#### Worked example: pass-through

| Step | Expand | What happens, and why | Results |
| --- | --- | --- | --- |
| 0 | start | B is allowed, so it enters results | B(8) |
| 1 | B | A(9) and C(7) are queued. There is room in results, but they are blocked | B(8) |
| 2 | C | D(5) and E(4) are queued as blocked stepping stones | B(8) |
| 3 | E | F(2) enters results. G(1) enters and pushes out B | G(1), F(2) |
| 4 | G, then F | No unseen neighbors | G(1), F(2) |
| 5 | stop | Next is D(5), farther than the worst result (2) | **G, F** |

The answer is right, but the search computed **7 distances**, which is every node. Checking B, F and G directly takes **3**.

> [!question] Faded example  
> Now allow only **A, D and G**, and start at A. Use `k = 2`, `ef = 2`.
>
> - What does **prune** return?
> - For **pass-through**, the first step is done: results are {A(9)}, and expanding A queues B(8) and C(7). Finish the trace from "expand C". How many distances are computed?

> [!check]- Answer & Why  
> **Prune returns only A.** Its neighbors B and C are blocked. Recall@2 is 0/2.
>
> **Pass-through:**
>
> 1. Expand C. D(5) enters results, giving {D, A}. E(4) is queued but blocked.
> 2. Expand E. F(2) is queued but blocked. G(1) enters results and pushes out A, giving {G, D}.
> 3. Expand G, F and D. No unseen neighbors remain.
> 4. The next node is B(8), farther than the worst result D(5), so stop.
>
> It returns **G, D** after **7 distance computations**. Blocked nodes were necessary as routes even though they could never be answers.

#### Step 2: The same effect at 20,000 vectors

**Graph fragmentation under selective filters** means that when you keep only the allowed nodes and the links between them, the graph breaks into disconnected islands.

A quick warning sign: if a node has about $\deg$ links and a random fraction $s$ of nodes is allowed, it has about $\deg \times s$ allowed neighbors. Well below 1, most allowed nodes have nowhere to go.

I ran both variants on a small graph built for this unit. It used 20,000 random 16-dimensional unit vectors, one graph layer, 19.2 links per node on average, one fixed entry point, `ef = 100`, `k = 10` and random allowed sets. Figures are averages over 100 queries. It is a teaching model, not a library benchmark.

| Allowed | Allowed neighbors (19.2 × s) | Prune recall | Prune distances | Pass-through recall | Pass-through distances | Exact distances |
| --- | --- | --- | --- | --- | --- | --- |
| 20,000 (100%) | 19.2 | 1.00 | 1,320 | 1.00 | 1,320 | 20,000 |
| 10,000 (50%) | 9.6 | 0.98 | 713 | 1.00 | 2,215 | 10,000 |
| 2,000 (10%) | 1.9 | 0.37 | 187 | 1.00 | 6,752 | 2,000 |
| 200 (1%) | 0.19 | 0.00 | 1 | 1.00 | 18,812 | 200 |
| 20 (0.1%) | 0.02 | 0.00 | 1 | 1.00 | 20,000 | 20 |

Read three things from it:

- **Prune looks fast because it is failing.** One distance computation means every neighbor of the entry node was blocked.
- **Pass-through keeps recall and pays in work.** At 0.1% it visits the whole graph.
- **The warning sign works in one direction only.** At 10% there are 1.9 allowed neighbors, above 1, yet prune recall is only 0.37.

#### Step 3: Flat and IVF under the same filter

**Flat** search has no links to break. Test the ID first, then score only allowed vectors. Recall against exact results is 1.00, and the cost is $|A|$ distances, so a stricter filter makes it **cheaper**.

**IVF** has no links either, but its cells get thin. A useful estimate is that your k-th best *allowed* vector sits near position $k/s$ in the ranking of the *whole* corpus, assuming allowed vectors are scattered at random. The probed cells need to cover roughly that many vectors.

*Worked example:* $N = 100{,}000$, `nlist = 316`, `nprobe = 8`, $s = 0.001$, $k = 10$.

1. Each cell holds about $100{,}000 / 316 \approx 316$ vectors.
2. Eight cells hold about 2,530 vectors.
3. Of those, about $2{,}530 \times 0.001 \approx 2.5$ are allowed. You asked for 10.
4. You need about $k/s = 10{,}000$ vectors, which is about 32 cells.

In IVF-PQ (IVF storing short byte codes), the same thinning happens. The distances are also approximate, so rescore the shortlist with full vectors.

#### Step 4: The abstract rule

**Exact-search fallback for small allowed sets:** when $A$ is small, skip the index and score every vector in $A$.

```mermaid
flowchart TD
    S["Build allowed set A from the one authorization rule"] --> Z{"Is A empty?"}
    Z -- yes --> E["Return nothing, then abstain"]
    Z -- no --> T{"Size of A at or below threshold T?"}
    T -- yes --> X["Exact search over A"]
    T -- no --> H["Filtered ANN search over A"]
    H --> C{"Got min(k, size of A) results?"}
    C -- yes --> O["Return results"]
    C -- no --> X
    X --> O
```

**Where to put $T$.** Exact search costs $|A|$. A pass-through walk must see at least about $ef/s = ef \times N / |A|$ nodes to collect `ef` allowed ones. Exact search is therefore no more expensive whenever

$$
|A| \le \sqrt{ef \times N}
$$

`[Inference]` This is a conservative starting value that assumes random scatter. In the run above, $\sqrt{100 \times 20{,}000} \approx 1{,}414$, but the measured costs cross somewhere between 2,000 and 10,000 allowed. Raise $T$ by measuring p95 latency on your own data.

```python
def filtered_dense_search(q, allowed_ids, vectors, ann_search, k, exact_limit):
    k = min(k, len(allowed_ids))
    if k == 0:
        return []                        # nothing readable: abstain, never widen

    def exact():
        scored = [(-dot(q, vectors[i]), i) for i in allowed_ids]
        return [i for _, i in sorted(scored)[:k]]   # ties broken by ID

    if len(allowed_ids) <= exact_limit:
        return exact()
    hits = ann_search(q, k, allowed_ids.__contains__)
    return hits if len(hits) == k else exact()
```

`dot` is your dot product, and vectors are L2-normalized. `ann_search` is a small adapter you write around your index library. The final check catches **short** result lists. It cannot catch a full list of wrong neighbors, so you still have to measure recall.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

The graph's links were chosen at build time, using all $N$ vectors. The filter is chosen at query time and keeps an arbitrary subset. Nothing guaranteed that the subset would stay connected.

Pass-through restores the routes, but its stop rule still needs `ef` **allowed** results. The rarer allowed nodes are, the longer the walk. Tombstoned (deleted but still linked) entries behave similarly: they can be crossed but not returned.

#### Misconception: "Adding a filter to HNSW is free and preserves recall"

> [!question] Predict  
> A teammate says: "Unfiltered recall is 0.98. I'll pass a filter to the index, and it will stay 0.98, only faster because fewer vectors qualify." What two measurements would test this for a 1% tenant?

> [!check]- Answer & Why  
> Measure **filtered recall@k** and **work or p95 latency** for that tenant.
>
> **Refute:** in the run above at 1%, prune recall fell to 0.00. Pass-through kept 1.00 but did about 14 times the unfiltered work (18,812 against 1,320).
>
> **Repair:** a filter changes the search problem. Find out which variant your library uses, route small allowed sets to exact search, and report recall by selectivity band. One average over all users can hide a tenant whose results are empty.

For filtered recall, the ground truth is **exact search over the allowed set**, with `min(k, |A|)` as the denominator. Comparing against an unfiltered top-k marks correct results as misses.

#### Boundary conditions

- **Where allowed vectors sit matters.** If they cluster near the query, they stay linked and are found quickly. If they cluster far away, the random-scatter estimates are too optimistic.
- **Post-filtering is not a substitute.** As ch07.it02 showed, it loses allowed results. It also lets restricted candidates travel to whatever runs before the filter.
- **Blocked vectors are still read in pass-through.** Their IDs must not leave the index or appear in traces. Response time can also vary with $|A|$, which is a possible side channel.
- **Hybrid search does not excuse the dense side.** BM25 filtering during score accumulation is exact over allowed postings and catches identifiers such as `ERR-4012`, which embeddings can blur. It does not catch paraphrases with no shared words. If filtered dense search returns nothing, rank fusion merges what remains without raising an error, so log each retriever's result count.

#### What real tools do

- **hnswlib:** the current source code uses pass-through. Its Python `knn_query` accepts a `filter` function, and its README recommends `num_threads=1` when filtering. It can raise an error when it cannot fill all k results, so handle that in your adapter.
- **Qdrant, fallback:** when few points match, it scores the matches directly and returns exact results. The default cut-off is 10,000 KB of vector data, about 2,500 vectors at 1024 dimensions. [qdrant](https://qdrant.tech/documentation/search-design/vector-search-filtering/index.md)
- **Qdrant, repairs:** it can add extra links between points that share an indexed metadata value. An option called ACORN also looks at a blocked neighbor's own neighbors. [qdrant](https://qdrant.tech/documentation/search-design/vector-search-filtering/index.md)
- **Qdrant's benchmark:** on a plain graph, recall@10 was 20.6% with a 10% filter and 0.1% with a 1% filter, but 88.4% with a correlated 10% filter. This shows that selectivity alone does not determine recall. [qdrant](https://qdrant.tech/articles/filtered-vector-search-acorn/index.md)

#### Is it retrieval or generation?

Check in this order and stop at the first "no".

| Check for the gold evidence | If "no", the fault is in |
| --- | --- |
| 1. Is its chunk in $A$? | Access labels, or a correct denial that should lead to abstention |
| 2. Is it in exact top-k over $A$? | Chunking or representation, such as a table row severed from its header |
| 3. Is it in filtered ANN top-k? | **Filtered index recall (this unit)** |
| 4. Is it in the final packed evidence? | Fusion, reranking or cutoff (inspect with recall@k and nDCG) |
| 5. Is the answer correct and supported by it? | Generation |

For a hybrid pipeline, apply checks 2 and 3 to each retriever. Either one may supply the gold chunk.

---

### Contrasting Cases

All cases use $N = 100{,}000$ and `ef = 100`, so the starting threshold is $\sqrt{10^7} \approx 3{,}162$.

| Case | Situation | Prediction | Action |
| --- | --- | --- | --- |
| A. Tiny tenant | 100 allowed | A graph walk fragments (prune) or visits a huge area (pass-through) | Exact search: 100 distances |
| B. Broad access | 60,000 allowed | Most links survive, and results fill quickly | Filtered HNSW, with recall measured |
| C. IVF, tiny tenant | 100 allowed, `nlist = 316`, `nprobe = 8` | About 2.5 allowed vectors are scanned | Exact search |
| D. Clustered access | 10,000 allowed, all on a topic far from the query | Above the threshold, but the random-scatter estimate may mislead | Test this case separately |
| **Non-example** | Fetch the top 1,000, then filter | This is **post-filtering with over-fetch**, not filtering during traversal | Do not treat it as equivalent: the expected survivors in case A are only 1 |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the two traversal variants and explain what each one loses under a very selective filter.

> [!check]- Answer & Why  
> **Prune** never crosses blocked nodes. It loses **recall**, because allowed nodes become disconnected islands.
>
> **Pass-through** crosses blocked nodes without returning them. It loses **speed**, because the walk must travel far to collect `ef` allowed results.

> [!question] 2. Discrimination  
> Match each symptom to a cause.
>
> - (i) 1 of 10 results, with very low latency.
> - (ii) 10 correct results, with latency 15 times higher for one tenant.
> - (iii) The gold chunk is allowed and ranks 1st in exact search over $A$, but is absent from the ANN results.
> - (iv) The gold chunk is in the prompt, and the answer contradicts it.

> [!check]- Answer & Why
>
> - (i) Most consistent with **prune on a fragmented graph**: the walk ran out of places to go. Thin IVF cells can also give short lists, so check the index type.
> - (ii) **Pass-through** under a selective filter.
> - (iii) A **filtered index recall failure**. The representation is fine, since exact search ranked it first.
> - (iv) A **generation failure**. Retrieval delivered the evidence.

> [!question] 3. Code audit  
> What is wrong here?
>
> 
>
```python
hits = ann_search(q, k, allowed_ids.__contains__)
if len(hits) < k:
    hits = exact_search(q, range(len(vectors)), k)
```

> [!check]- Answer & Why  
> The fallback searches the **whole corpus**, so it can return forbidden chunks. It is exactly the "one forgotten code path". Exact search must receive `allowed_ids`.
>
> Also, if fewer than k chunks are allowed, a short list is correct. Compare against `min(k, len(allowed_ids))`.

> [!question] 4. Novel transfer  
> $N = 1{,}000{,}000$, $k = 10$. Tenant X may read 100 chunks, and tenant Y may read 400,000.
>
> - With IVF (`nlist = 1000`, `nprobe = 20`) and no fallback, about how many results would X get?
> - With HNSW at `ef = 200`, which strategy would you start with for each tenant?

> [!check]- Answer & Why  
> **IVF:** 20 cells hold about 20,000 vectors, and $s = 0.0001$, so only about **2** are allowed. Covering $k/s = 100{,}000$ vectors would take about 100 cells.
>
> **Routing:** $T$ starts near $\sqrt{200 \times 10^6} \approx 14{,}142$. X uses **exact search** (100 distances). Y uses **filtered HNSW**. Then verify both with measured recall and p95.

> [!question] 5. Spiral link (ch05.it06 and ch07.it02)  
> Why does raising `ef` not repair prune on the seven-node graph? How does pass-through differ from post-filtering when both "see" blocked vectors?

> [!check]- Answer & Why  
> A wider beam keeps more candidates, but prune **never queues** a blocked node. With B's only neighbors blocked, there is nothing extra to keep, at any `ef`.
>
> Post-filtering fills the result slots with blocked vectors and removes them **after** the search has ended, so the list comes up short. Pass-through never gives them a result slot, so the search **keeps going** until it has enough allowed results or runs out of nodes to explore.

---

### Retention Anchors

**Primitives**

- Allowed set $A$, with selectivity $s = |A|/N$.
- Filtering during traversal: prune or pass-through.
- Fragmentation: allowed nodes lose their routes to one another.
- Fallback: exact search over $A$.

**Causal edges**

- Smaller $s$ with prune leads to islands, then silent recall loss.
- Smaller $s$ with pass-through leads to longer walks, then higher latency.
- Smaller $s$ with IVF leads to fewer allowed vectors per probed cell, then short or poor lists.
- Smaller $|A|$ with exact search leads to less work and exact results.

**Refuted**

- "A filter on HNSW is free and preserves recall."
- "Post-filtering is good enough."
- "Fast filtered queries mean healthy queries."

**One-line rule:** know $|A|$ before you choose how to search, and let every path, including the fallback, search only inside $A$.

**Next:** ch07.it06, Tenant Isolation Designs.
