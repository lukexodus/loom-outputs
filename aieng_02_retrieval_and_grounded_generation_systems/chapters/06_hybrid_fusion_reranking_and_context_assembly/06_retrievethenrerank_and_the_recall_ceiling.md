## Retrieve-Then-Rerank and the Recall Ceiling

### Advance Organizer

**Goal.** Add a reranker to your hybrid retriever, choose how many chunks it reads by measuring quality and latency, and show which failures no reranker can fix.

**What you already have**

- **ch06.it03, the hybrid retriever:** BM25 (lexical search) and ANN (approximate nearest-neighbor search over dense vectors) run side by side, and rank fusion merges their results into one list.
- **ch06.it05, cross-encoders:** a model reads the query and one chunk *together* and returns a relevance score, so no work on the chunk side can be computed ahead of time.

**What you will reuse**

- **ch01.it06:** *gold evidence* is the source text that answers the query, and Recall@k is the share of it found in the top $k$. A **gold chunk** here means a chunk containing that text.
- **ch06.it04:** NDCG scores how close your ordering is to the ideal ordering, from 0 to 1.

**When this procedure applies.** You have a working first-stage retriever, a set of queries with gold chunks labeled, and the right chunk is often retrieved but placed too low to reach the prompt.

---

> [!question] Entry Prediction  
> A user asks: "What is the maximum inlet pressure for the PX-200 pump?" The gold chunk is at position 38 in the fused list. The reranker reads the top 20 and passes its best 5 to the language model.
>
> A teammate replaces the reranker with a far larger, more accurate model. What happens to this query? What would change if the reranker read the top 50?

> [!check]- Answer & Why  
> **With the top 20, nothing changes for the gold chunk.** The reranker receives 20 query-chunk pairs, and the gold chunk is in none of them. A model cannot score text it was never given.
>
> **With the top 50, the gold chunk gets a chance.** It is now read, but it still has to be scored into the best 5. Reading it makes success possible, not certain.

---

### Conceptual Why + Worked Example

#### The two-stage shape

The **first stage** (your hybrid retriever) is cheap per chunk and searches the whole corpus. The **second stage** (the cross-encoder) is expensive per chunk, so it reads only a short list. A chunk on that list is called a **candidate**.

```mermaid
flowchart LR
    Q["Query"] --> B["BM25 search"]
    Q --> A["ANN dense search"]
    B --> F["Rank fusion: one ordered list"]
    A --> F
    F -->|"positions 1 to N"| R["Cross-encoder scores N pairs"]
    F -.->|"positions after N"| X["Never read by the reranker"]
    R -->|"best k"| P["Prompt"]
    R -.->|"the other N minus k"| D["Dropped"]
```

Three new terms name the parts of this picture:

| Term | Plain meaning |
| --- | --- |
| **Candidate depth** $N$ | How many chunks the first stage hands to the reranker |
| **Final cutoff** $k$ | How many reranked chunks go into the prompt |
| **Recall ceiling** | The best Recall@k any reranker could reach with these $N$ candidates |

#### Why the ceiling exists

The reranker only reorders and cuts. Every chunk in its output was already in its input.

For one query, let $G$ be the set of gold chunks, $C_N$ the set of candidates, and $F_k$ the final $k$. Because $F_k$ is taken from inside $C_N$:

$$
\text{Recall@}k=\frac{|F_k\cap G|}{|G|}\;\le\;\frac{\min(|C_N\cap G|,\;k)}{|G|}
$$

Here $|\cdot|$ means "number of items" and $\cap$ is set intersection. The `min` is there because only $k$ slots exist. The right-hand side is the recall ceiling. The reranker's quality appears nowhere in it.

#### Worked example: the setup

The corpus is one customer's pump manuals. There are four queries, each with one gold chunk, and $k=5$. All numbers below are invented to illustrate the method.

| Query | What it stresses | Gold position in fused list |
| --- | --- | --- |
| Q1: "reset steps for fault E-4471" | Exact identifier | 3 |
| Q2: "pump shuts itself off when warm" | Paraphrase | 14 |
| Q3: "max inlet pressure PX-200" | Table lookup | 38 |
| Q4: "seal kit for PX-150" | Table row cut from its header | Not in the top 200 |

#### Step 1: Prove the ceiling with a perfect reranker

Before using any model, cheat on purpose. This fake reranker reads the answer key and puts gold chunks first. No real model can do better.

```python
import math

def recall_at_k(ranked, gold, k):
    return len(set(ranked[:k]) & gold) / len(gold)

def perfect_rerank(candidates, gold):
    # False sorts before True, so gold IDs come first
    return sorted(candidates, key=lambda cid: (cid not in gold, cid))

fused = ["a", "b", "c", "d", "e", "f", "g", "h"]
gold = {"g"}                       # gold sits at position 7
for depth in [3, 5, 7, 8]:
    ranked = perfect_rerank(fused[:depth], gold)
    print(depth, recall_at_k(ranked, gold, k=2))
```

Output:

```text
3 0.0
5 0.0
7 1.0
8 1.0
```

**Why this step matters:** even a flawless ordering scores 0 until the depth reaches position 7. This refutes the belief that a strong reranker makes up for poor recall. Strength affects what happens *inside* the candidate list and nothing outside it.

#### Step 2: Add the real reranker

```python
def rerank(query, candidates, chunk_text, score_pairs):
    if not candidates:
        return []
    pairs = [(query, chunk_text[cid]) for cid in candidates]
    scores = score_pairs(pairs)          # one score per pair
    order = sorted(zip(candidates, scores),
                   key=lambda item: (-item[1], item[0]))  # ties: by ID
    return [cid for cid, _ in order]
```

`score_pairs` is passed in so you can swap models or test with a fake. With the `sentence-transformers` model library it is:

```python
from sentence_transformers import CrossEncoder
model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2")
score_pairs = model.predict
```

#### Step 3: Sweep the candidate depth

A **sweep** runs the same queries once for each setting. Change only $N$.

```python
import time

def ndcg_at_k(ranked, gold, k):
    dcg = sum(1 / math.log2(pos + 1)
              for pos, cid in enumerate(ranked[:k], start=1) if cid in gold)
    # ideal ordering uses ALL gold chunks, including ones never retrieved
    ideal = sum(1 / math.log2(pos + 1)
                for pos in range(1, min(len(gold), k) + 1))
    return dcg / ideal

def percentile(values, p):
    ordered = sorted(values)
    return ordered[math.ceil(p * len(ordered) / 100) - 1]

def mean(values):
    return sum(values) / len(values)

def sweep(queries, first_stage, chunk_text, score_pairs, depths, k=5):
    rows = []
    for depth in depths:
        ceilings, recalls, ndcgs, times, counts = [], [], [], [], []
        for q in queries:
            gold = set(q["gold"])
            start = time.perf_counter()
            candidates = first_stage(q["text"])[:depth]
            ranked = rerank(q["text"], candidates, chunk_text, score_pairs)
            times.append((time.perf_counter() - start) * 1000)
            found = len(set(candidates) & gold)
            ceilings.append(min(found, k) / len(gold))
            recalls.append(recall_at_k(ranked, gold, k))
            ndcgs.append(ndcg_at_k(ranked, gold, k))
            counts.append(len(candidates))
        rows.append({"depth": depth, "min_candidates": min(counts),
                     "ceiling": mean(ceilings), "recall": mean(recalls),
                     "ndcg": mean(ndcgs), "p50_ms": percentile(times, 50),
                     "p95_ms": percentile(times, 95)})
    return rows
```

Four details and their reasons:

- **Fix each retriever's own depth** (for example, 200 each) and slice the fused list. Then the top 20 is always contained in the top 50, so only $N$ changes.
- **Record `min_candidates`.** If it is below `depth`, you did not test the depth you think you tested.
- **Run one throwaway query before timing**, so model loading and first-call setup do not count.
- **Access control:** this code assumes all queries come from one tenant and that `first_stage` returns only chunk IDs that tenant may read.

#### Step 4: Read the table

| Setting | Gold position after (Q1, Q2, Q3, Q4) | Ceiling | Recall@5 | NDCG@5 | p95 (ms) |
| --- | --- | --- | --- | --- | --- |
| No reranker | 3, out, out, out | n/a | 0.25 | 0.125 | 30 |
| $N=5$ | 1, out, out, out | 0.25 | 0.25 | 0.250 | 45 |
| $N=10$ | 1, out, out, out | 0.25 | 0.25 | 0.250 | 60 |
| $N=20$ | 1, 2, out, out | 0.50 | 0.50 | 0.408 | 90 |
| $N=50$ | 1, 2, 3, out | 0.75 | 0.75 | 0.533 | 180 |
| $N=100$ | **2**, 2, 3, out | 0.75 | 0.75 | **0.440** | 330 |

With one gold chunk per query, each query's NDCG@5 is $1/\log_2(\text{position}+1)$, or 0 if the chunk is outside the top 5. At $N=50$:

$$
\frac{1+0.631+0.5+0}{4}=0.533
$$

What the rows show:

1. **$N=k=5$:** NDCG rises but recall cannot move, because the same five chunks are only reordered.
2. **$N=20$ and $N=50$:** deeper lists raise the ceiling, and recall follows.
3. **$N=100$:** NDCG falls. A look-alike chunk about fault E-4417 entered the list and was scored above the E-4471 gold chunk. A deeper ceiling never drops, but measured quality can.
4. **Latency** grows roughly in proportion to $N$, since each candidate is one more pair to read. Batching and hardware change the rate, so measure it.
5. **Q4** never appears. Depth is not its fix.

#### Step 5: Choose

Suppose the whole query path must keep p95 under 250 ms. Choose $N=50$: it has the best recall and NDCG within the limit. Four queries are far too few for a real decision, so use many more and report each query type separately.

---

### Faded Example

Now $k=3$. Complete the missing parts.

| Query | Gold chunks and fused positions | Positions after rerank, $N=10$ | Positions after rerank, $N=30$ |
| --- | --- | --- | --- |
| A | a1 at 2, a2 at 27 | a1 at 1 | a1 at 1, a2 at 3 |
| B | b1 at 12 | absent | b1 at 4 |
| C | c1 at 80 | absent | absent |

> [!question] Fill the blanks  
> **1. Code**
>
> 
>
```python
found = len(______ & gold)
ceiling = min(found, ______) / ______
```
>
> **2.** For $N=10$ and $N=30$, compute the mean ceiling, mean Recall@3 and mean NDCG@3.
>
> **3.** At $N=30$, label the failure for B and for C.

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
found = len(set(candidates) & gold)
ceiling = min(found, k) / len(gold)
```
>
> Use `candidates`, not the reranked top $k$, because the ceiling describes what the reranker was *given*. Divide by all gold chunks, so the missing ones count against you.
>
> **2.** The ideal DCG for A (two gold chunks) is $1+0.631=1.631$.
>
| $N$ | Ceiling (A, B, C) | Recall@3 (A, B, C) | NDCG@3 (A, B, C) |
| --- | --- | --- | --- |
| 10 | 0.5, 0, 0 → **0.167** | 0.5, 0, 0 → **0.167** | 0.613, 0, 0 → **0.204** |
| 30 | 1, 1, 0 → **0.667** | 1, 0, 0 → **0.333** | 0.920, 0, 0 → **0.307** |
>
> A at $N=30$: $(1+0.5)/1.631=0.920$, since position 3 contributes $1/\log_2 4=0.5$.
>
> **3.** **B is a ranking failure:** the gold chunk was a candidate but landed below the cutoff. **C is a recall failure:** it was never a candidate. Only B can be fixed by a better reranker.

---

### Boundary Conditions & Failure Modes

#### Locate the failure before changing anything

Work from the top. Each question assumes the ones above it passed.

```mermaid
flowchart TD
    S["Wrong or missing answer"] --> A{"Is the evidence intact and readable in some chunk?"}
    A -->|"No"| C["Chunking or extraction failure"]
    A -->|"Yes"| B{"Is that chunk among the N candidates?"}
    B -->|"No"| R["Recall failure: fix first stage or depth"]
    B -->|"Yes"| D{"Is it in the final k?"}
    D -->|"No"| K["Ranking failure: fix reranker or its input"]
    D -->|"Yes"| G["Generation failure"]
```

A **generation failure** means the evidence reached the prompt and the model still answered wrongly or made an ungrounded claim. Neither a deeper $N$ nor a better reranker addresses it.

#### Where the procedure breaks

**Broken table chunk.** Fixed-size splitting can leave a chunk reading only `PX-200 | 8.5 | 40`, with the column headers in another chunk. The first stage may miss it, and a reranker that does see it cannot tell which number is pressure. Fixed-size chunking is not a safe default here. Repeat headers across row groups, then re-measure.

**Exact identifier missed by dense search.** A dense-only first stage can blur E-4471 with E-4417. Dense retrieval does not replace BM25. Adding lexical search with identifier-preserving tokenization is often a better fix than a very large $N$.

**The depth is silently capped.** The fused list cannot be longer than what the retrievers return. HNSW libraries also generally expect `efSearch` to be at least the number of results requested. IVF can return too few if the probed cells hold too few vectors. Check the candidate count.

**Truncation.** If the query-chunk pair exceeds the model's input limit, the gold sentence may be cut off. The chunk is a candidate, yet ranks low.

**Misleading NDCG.** If you compute the ideal ordering from candidates only, missing gold chunks vanish from the score. A query with one of two gold chunks retrieved can then show a perfect 1.0.

**Parent expansion.** If you match a child and then read its parent, text is added *after* ranking. A sibling's parent can contain gold text that was never a candidate. The ceiling holds for the units you ranked, so measure it on those units and check the final context separately.

#### Permissions: post-filtering lowers the ceiling and can leak

Suppose you take the fused top 50 from an index shared by all tenants, then remove chunks the requester may not read. If 46 belong to other tenants, the reranker gets 4 candidates, not 50. Your ceiling is now set by those 4, and nothing raises an error.

It is worse if you filter *after* reranking: other tenants' text has already reached a later stage. Filtering just before the reranker stops that particular exposure but leaves the list short. The restriction needs to apply during first-stage retrieval, which a later chapter covers. Until then, do not treat post-filtering as preserving either recall or security.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> $k=4$, $N=40$, and each query has one gold chunk.
>
| Query | Fused position | Position after rerank |
| --- | --- | --- |
| q1 | 1 | 1 |
| q2 | 9 | 6 |
| q3 | 35 | 2 |
| q4 | 65 | not a candidate |
| q5 | not in top 500 (value cut from its table header) | not a candidate |
>
> 1. What are the recall ceiling and Recall@4?
> 2. What is the highest Recall@4 possible at $N=100$?
> 3. Which queries could a better reranker fix at $N=40$?
> 4. Name the failure type for q2, q4 and q5.

> [!check]- Answer & Why
>
> 1. **Ceiling 0.6** (q1, q2, q3 are candidates). **Recall@4 is 0.4** (only q1 and q3 are in the top 4).
> 2. **0.8.** Depth 100 admits q4, and a perfect reranker would place q1 to q4. q5 stays outside.
> 3. **Only q2.** It is the one gold chunk that was read but ranked too low.
> 4. **q2:** ranking. **q4:** recall at this depth, so try a larger $N$ or improve the first stage. **q5:** chunking. Repair the header first, because retrieving the bare row would not make it readable.

> [!question] Transfer: a different two-stage search  
> A vector index uses IVF-PQ. It probes 4 of 1,000 cells, keeps the best 10 by byte-code distance, rescores those 10 with full vectors and returns 5. Index recall@5 against exact search is 0.60.
>
> A teammate says: "Rescoring is exact, so the missing neighbors must be the embedding model's fault." Are they right? What would you check?

> [!check]- Answer & Why  
> **They are wrong.** This is the same two-stage shape: the shortlist is the candidate list, and rescoring is the reranker. Exact rescoring orders only the 10 vectors it receives.
>
> A true neighbor is lost if its cell was not probed, or if its byte-code distance placed it below 10th. For each missed neighbor, check which of the two happened. Raise `nprobe` for the first and the shortlist size for the second, then re-measure latency.
>
> The embedding model cannot explain this gap. Index recall compares the index with exact search over the **same vectors**. The model affects relevance recall, which is a separate measurement.

---

### Retention Anchors

**Invariants**

- A reranker reorders and cuts. It never adds a chunk.
- Recall@k after reranking cannot exceed the ceiling set by the $N$ candidates.
- At $N=k$, reranking cannot change Recall@k.
- With nested candidate lists and independent pair scoring, a deeper $N$ never lowers the ceiling. It can still push a gold chunk down.

**Decision triggers**

| What you see | What to do |
| --- | --- |
| Ceiling is low | Fix chunking or the first stage, or deepen $N$ |
| Ceiling is high, Recall@k is low | Improve the reranker or check truncation |
| Ceiling stays flat as $N$ grows | Check the actual candidate count, then inspect the missing chunks |
| Recall@k is high, answers are wrong | Investigate generation |
| p95 exceeds its limit | Choose a smaller $N$ or a cheaper reranker, then re-measure quality |

**Common traps**

- Buying a stronger reranker for a chunk that was never retrieved.
- Tuning $N$ on NDCG alone and ignoring p95.
- Computing the ideal ordering from candidates only.
- Counting the requested $N$ instead of the candidates actually received.
