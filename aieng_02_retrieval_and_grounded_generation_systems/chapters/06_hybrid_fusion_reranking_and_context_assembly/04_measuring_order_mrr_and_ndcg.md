## Measuring Order: MRR and NDCG

### Advance Organizer

**Where you are.** You can run lexical (BM25) and dense retrieval side by side and fuse their lists with Reciprocal Rank Fusion (RRF). Now you need to judge whether the fused list is in a *good order*.

**What you bring:**

- **Recall@k** is the fraction of a query's gold evidence that appears in the top $k$ results.
- A **logarithm** counts repeated multiplications. $\log_2 8 = 3$ because three 2s multiply to 8. Values in between are fractional: $\log_2 3 \approx 1.585$.

**The problem.** Recall@k asks *whether* the evidence is in the top $k$. It never asks *where*. This unit adds three tools that do:

1. **Reciprocal rank**: how early is the first relevant chunk?
2. **Discounted cumulative gain (DCG)**: how much relevance is in the list, counting later positions for less?
3. **Normalization by the ideal ordering**: how close is that to the best list possible?

> [!question] Entry Prediction  
> A user asks: *"What is the restocking fee for an opened AX-4471?"* (AX-4471 is a product code.) Two chunks are needed:
>
> - **T7**: the fee-table row for AX-4471, with its column headers
> - **P2**: the paragraph saying the fee applies to opened boxes
>
> The chunks labeled D are distractors. D1 is the fee row for a *different* product, AX-4417.
>
| Rank | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Run A | T7 | P2 | D1 | D2 | D3 |
| Run B | D1 | D2 | D3 | T7 | P2 |
>
> Before reading on, commit to two answers. What is Recall@5 for each run? If you had to score Run B's *ordering* with Run A as 1.0, what number would you give it?

> [!check]- Answer & Why  
> Recall@5 is $2/2 = 1.0$ for **both** runs, because both gold chunks are somewhere in the top 5.
>
> There is no single correct ordering score until you decide how much a late position should cost. Below, reciprocal rank gives Run B **0.25** and NDCG gives it about **0.50**. Both say B is worse. They disagree on how much, because they penalize lateness differently.

### Concrete-to-Abstract Model

#### Tool 1: Reciprocal rank of the first hit

The **rank** is a result's position, starting at 1. The **reciprocal** of a number is 1 divided by it. So the **reciprocal rank (RR)** of a query is:

$$
\text{RR} = \frac{1}{\text{rank of the first relevant result}}
$$

If no relevant result appears in the top $k$, RR is 0.

- Run A: the first relevant chunk is at rank 1, so RR $= 1$.
- Run B: the first relevant chunk is at rank 4, so RR $= 1/4 = 0.25$.

**Mean reciprocal rank (MRR)** is the average RR over all your queries. Three queries with first hits at rank 1, at rank 4, and nowhere give:

$$
\text{MRR} = \frac{1 + 0.25 + 0}{3} \approx 0.417
$$

**The blind spot.** RR stops reading at the first hit. Compare Run A with Run C = `[T7, D1, D2, D3, P2]`. Both have RR $= 1$, although Run C buries the second piece of evidence at rank 5. When an answer needs several chunks, you need a measure that reads the whole list.

#### Tool 2: Discounted cumulative gain

Build it in two moves.

**Move 1: give each position a gain.** The **gain** is the credit a chunk earns for being relevant. With yes/no labels, a gold chunk earns 1 and anything else earns 0. Adding the gains gives 2 for Run A and 2 for Run C. Order is still invisible.

**Move 2: discount by position.** Multiply each gain by a weight that shrinks as the rank grows. The standard weight at rank $i$ is $1/\log_2(i+1)$:

| Rank $i$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $\log_2(i+1)$ | 1.000 | 1.585 | 2.000 | 2.322 | 2.585 |
| DCG weight | 1.000 | 0.631 | 0.500 | 0.431 | 0.387 |
| RR credit, $1/i$ | 1.000 | 0.500 | 0.333 | 0.250 | 0.200 |

- **Why $i+1$?** $\log_2 1 = 0$, so without the $+1$, rank 1 would divide by zero.
- **Why a logarithm?** It falls more gently than $1/i$, so later evidence still counts for something. This is a widely used convention, not a law about how readers or models behave.

Adding the discounted gains over the top $k$ gives:

$$
\text{DCG@}k = \sum_{i=1}^{k} \frac{g_i}{\log_2(i+1)}
$$

Here $g_i$ is the gain of the chunk at rank $i$. Run A scores $1 + 0.631 = 1.631$. Run C scores $1 + 0.387 = 1.387$. The difference in order now shows.

**Link to RRF.** RRF also gives credit by rank, using $1/(k + \text{rank})$. It has a different job: RRF **builds** a combined list and needs no gold labels, while DCG **grades** a finished list and requires them. The damping constant $k$ in RRF is also unrelated to the cutoff $k$ in DCG@k. With damping $k = 60$, rank 5 still gets 94% of rank 1's credit. In DCG it gets 39%.

#### Tool 3: Normalization by the ideal ordering

Raw DCG cannot be compared across queries. A perfect list scores 1.000 for a query with one gold chunk, but 2.131 for a query with three $(1 + 0.631 + 0.5)$. An average of raw DCG values would mix "how well did we order?" with "how much evidence did this query have?"

The fix is to divide by the best DCG this query could have achieved:

1. Take **all** gold labels for the query, including chunks the system failed to retrieve.
2. Sort their gains from high to low and keep the first $k$.
3. Compute DCG on that ideal list. This is **IDCG@k** (ideal DCG).

$$
\text{NDCG@}k = \frac{\text{DCG@}k}{\text{IDCG@}k}
$$

```mermaid
flowchart LR
    R["Retrieved list, in order"] --> G["Gain at each rank"]
    L["All gold labels for this query and user"] --> G
    L --> I["Ideal list: gold gains sorted high to low"]
    G --> D["DCG@k: discount by rank, then add"]
    I --> ID["IDCG@k: discount by rank, then add"]
    D --> N["NDCG@k = DCG@k / IDCG@k"]
    ID --> N
```

The denominator comes from the **labels**, never from the retrieved list.

For the opening case, IDCG@5 $= 1.631$. Run A scores $1.631 / 1.631 = 1.000$. Run B scores $(0.431 + 0.387)/1.631 \approx 0.501$.

**Invariant.** With non-negative gains and no repeated chunks, NDCG stays between 0 and 1. Moving a higher-gain chunk above a lower-gain one never lowers it, because the larger gain moves to the larger weight.

### Worked → Faded Practice + Misconception Repair

#### Worked example: graded labels

Not all evidence matters equally. **Graded labels** allow gains above 1. Here T7 (states the fee) gets 2, and P2 (states the condition) gets 1.

The system returns `[D1, P2, D2, T7, D3]`, and $k = 5$.

| Step | What you do | Result | Why |
| --- | --- | --- | --- |
| 1 | Look up each chunk's gain | 0, 1, 0, 2, 0 | Unlabeled chunks earn nothing |
| 2 | Discount and add | $1(0.631) + 2(0.431) = 1.492$ | The best chunk is late, so it loses over half its value |
| 3 | Sort the gold gains | 2, 1 | This is the best possible top of the list |
| 4 | Discount and add the ideal | $2(1) + 1(0.631) = 2.631$ | Same rule as step 2 |
| 5 | Divide | $1.492 / 2.631 \approx 0.567$ | Puts the query on a 0 to 1 scale |

For the same list, RR $= 0.5$ and Recall@5 $= 1.0$.

**State your gain formula.** Some tools use $2^{\text{grade}} - 1$ as the gain, which makes top grades count for more. Here T7's gain becomes 3 and NDCG drops to about 0.530. With 0/1 labels the two formulas agree. This unit uses the grade itself.

#### The same thing in code

```python
from math import log2

def dcg(gains):
    total = 0.0
    for rank, gain in enumerate(gains, start=1):
        total += gain / log2(rank + 1)
    return total

def ndcg_at_k(ranked_ids, grades, k):
    # grades: {chunk_id: grade} for EVERY gold chunk of this query
    # ranked_ids: already deduplicated by chunk ID
    gains = [grades.get(cid, 0) for cid in ranked_ids[:k]]
    ideal = sorted(grades.values(), reverse=True)[:k]
    best = dcg(ideal)
    if best == 0:
        return None  # no gold evidence: leave out of the mean
    return dcg(gains) / best
```

A query whose answer is not in the corpus has IDCG $= 0$, and dividing by it is undefined. Exclude such queries from the NDCG mean and test separately that the system declines to answer them.

#### Faded practice

> [!question] Your turn  
> Same labels (T7 = 2, P2 = 1). The system returns `[P2, D1, T7, D2, D3]`.
>
> The gains are 1, 0, 2, 0, 0 and IDCG@5 is 2.631. Compute **DCG@5**, **NDCG@5**, and **RR**. Then say what RR fails to tell you here.

> [!check]- Answer & Why  
> DCG@5 $= 1(1.000) + 2(0.500) = 2.000$.
>
> NDCG@5 $= 2.000 / 2.631 \approx 0.760$.
>
> RR $= 1.0$, because P2 is relevant and sits at rank 1.
>
> RR reports a perfect result although T7, the chunk that holds the actual fee, is at rank 3. RR treats every relevant chunk as equally good and ignores everything after the first. NDCG sees both the grades and the later positions.

#### Misconception repair: "High Recall@k means the ranking is good"

**This is false.** Recall@k is a set intersection divided by a count, and a set has no order. Shuffle the top $k$ however you like and Recall@k cannot change. Runs A and B both scored 1.0, yet Run B put another product's fee first.

Order matters when a later step uses only part of the list. If your prompt has room for just three chunks, Run B supplies no gold evidence at all.

A high NDCG is not proof of a good answer either. It grades the retrieved list, not what the model writes. Published experiments on long prompts also found that models can use evidence at the start and end better than evidence in the middle. Check answer quality separately.

#### Locating a failure

Read your per-stage trace from top to bottom:

| What you observe | Where to look first |
| --- | --- |
| No chunk holds the evidence intact, such as a table value cut from its header | Chunking |
| Evidence is intact in the index but Recall@k is low | Retrieval: lexical, dense, or approximate-index misses |
| Recall@k is high but NDCG@k is low | Ordering, including how the lists were fused |
| The needed evidence is in the prompt but the answer is wrong | Generation |
| Any chunk the user may not see appears after retrieval | Permission enforcement, whatever the scores say |

Compare BM25 alone, dense alone, and fused on the same queries, broken down by query type. An overall mean can hide that one retriever fails on product codes while another fails on paraphrases.

### Exit Check (Production & Transfer)

> [!question] 1. Construct it  
> A query has two gold chunks, G and H, each with gain 1. Build two top-3 lists with the **same Recall@3 and the same RR** but **different NDCG@3**. Explain what causes the difference.

> [!check]- Answer & Why  
> One solution uses X for a distractor:
>
| List | Recall@3 | RR | NDCG@3 |
| --- | --- | --- | --- |
| `[G, H, X]` | 1.0 | 1.0 | $1.631/1.631 = 1.000$ |
| `[G, X, H]` | 1.0 | 1.0 | $1.500/1.631 \approx 0.920$ |
>
> Both contain the same gold set, so recall matches. Both have a hit at rank 1, so RR matches. Only H's position differs: its weight falls from 0.631 at rank 2 to 0.500 at rank 3.

> [!question] 2. Find the bug  
> A query has three gold chunks. The system retrieves only one of them, at rank 1, within its top 5. A teammate's script reports NDCG@5 $= 1.0$. What did the script probably do, and what is the correct value?

> [!check]- Answer & Why  
> It probably built the ideal list from the **retrieved** chunks only. The ideal then holds one gold chunk, and the system matches it perfectly.
>
> The ideal must come from all three gold labels: IDCG@5 $= 2.131$, so NDCG@5 $= 1/2.131 \approx 0.469$. The denominator records what *should* have been possible. If it shrinks when retrieval misses something, the metric forgives the miss.

> [!question] 3. Transfer  
> A help-desk search serves two customers (tenants) from one index. Someone removes the tenant filter, and mean NDCG@5 **goes up**. How can that happen, and what two things would you fix?

> [!check]- Answer & Why  
> One likely cause is that the gold labels were created without checking permissions, so some "gold" chunks belong to the other tenant. Removing the filter lets the system retrieve them and earn credit for a data leak.
>
> 1. **Restore the filter**, so restricted chunks are excluded before they can reach a later stage.
> 2. **Rebuild the labels per asking user**, so both the gains and the ideal list contain only chunks that user's access-control list permits.
>
> Also add a separate test that counts forbidden chunks returned and fails on any count above zero. NDCG measures relevance order against your labels. It is not a security test.

### Retention Anchors

**Core primitives**

- **RR** $= 1/\text{rank}$ of the first relevant result, or 0 if there is none in the top $k$. **MRR** is its mean over queries.
- **DCG@k** adds each gain divided by $\log_2(\text{rank}+1)$.
- **NDCG@k** $=$ DCG@k divided by the DCG@k of the ideal ordering.

**Causal edges**

- Recall@k ignores order, so two lists can tie on recall and differ widely on NDCG.
- RR stops at the first hit, so changes to later evidence leave it unmoved.
- Later ranks have smaller weights, so moving better evidence up raises DCG.
- Queries have different amounts of evidence, so DCG must be normalized before averaging.

**Boundary conditions**

- NDCG@k can be 1.0 while Recall@k is below 1.0, when there are more gold chunks than $k$ slots. Report both.
- NDCG is undefined when a query has no gold evidence.
- Compare scores only when $k$, the gain formula, and the labels match.
- Changing the chunker changes which chunk IDs are gold. Define evidence as source-document spans, then map it to chunks the same way for every chunker.
- Missing labels make relevant chunks look like distractors.

The next unit introduces cross-encoders, which read the query and a chunk together. The measures here let you test whether using one actually improves your ordering.
