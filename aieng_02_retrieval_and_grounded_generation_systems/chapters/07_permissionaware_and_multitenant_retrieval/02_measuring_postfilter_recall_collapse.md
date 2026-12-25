## Measuring Post-Filter Recall Collapse

### Advance Organizer

**Where you are.** This is Chapter 7, Permission-Aware and Multi-Tenant Retrieval. A *tenant* is one customer whose data is walled off from other customers, and many tenants often share one search index.

**What you already have:**

- **Ratios and Sigma:** a ratio is a part divided by a whole, and Sigma is a loop that adds.
- **Gold evidence and Recall@k:** Recall@k measures how much of the evidence you needed appears in the first k results.
- **Principals and authorization:** one predicate (a yes/no rule) decides whether a principal (a verified user plus their groups) may see a chunk, and the default is no.

**The problem this unit solves.** In *The Silent Permission Leak*, restricted text reached a stage it should never have reached. A common repair is to **post-filter**: take the top k search results, then delete the ones the user may not see. Here you will measure what that repair does to search quality, even when the permission rule itself is correct.

> [!question] Entry Prediction  
> A user may see 2% of all chunks. Your pipeline retrieves the top 10 from the whole index and then removes the forbidden ones. Assume permission has nothing to do with how similar a chunk is to the query.
>
> 1. On average, how many results are left?
> 2. If you fetch 30 instead of 10, is the problem solved?

> [!check]- Answer & Why
>
> 1. About **0.2 results**. Each of the 10 places has about a 2-in-100 chance of holding a permitted chunk, and $10 \times 0.02 = 0.2$.
> 2. No. $30 \times 0.02 = 0.6$, still less than one result. The search ranks chunks without knowing who is asking, so most places go to chunks this user cannot have.

---

### Concrete-to-Abstract Model

#### A grounded case

One shared index holds 1,000,000 chunks. Priya works at Acme and may see 20,000 of them. She asks, "How much notice must I give for parental leave?"

Many tenants have nearly identical HR handbooks. The pipeline ranks all chunks, and Acme's answer lands at rank 37.

1. The search returns ranks 1–10, all from other tenants.
2. The post-filter correctly removes all 10.
3. The language model receives no evidence.
4. It answers, "I couldn't find that."

Nothing crashed, and Priya saw nothing forbidden. But her answer exists, and she did not get it. From outside, this looks like a missing document or an overcautious model.

#### The picture: a cut through one ranked list

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img" aria-label="A ranked list of 100 chunks. Permitted chunks sit at ranks 37 and 81, beyond the cuts at 10 and 30.">  
<title>Post-filter cut depth on one ranked list (svg_diagram)</title>  
<text x="30" y="20" font-size="14" fill="currentColor">Ranked list, best match on the left (svg_diagram)</text>  
<line x1="30" y1="90" x2="604" y2="90" stroke="currentColor" stroke-width="6" opacity="0.25" />  
<line x1="85" y1="50" x2="85" y2="115" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="201" y1="50" x2="201" y2="115" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="610" y1="50" x2="610" y2="115" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<circle cx="239" cy="90" r="8" fill="currentColor" />  
<circle cx="494" cy="90" r="8" fill="currentColor" />  
<text x="85" y="44" font-size="12" text-anchor="middle" fill="currentColor">fetch 10</text>  
<text x="201" y="44" font-size="12" text-anchor="middle" fill="currentColor">fetch 30</text>  
<text x="610" y="44" font-size="12" text-anchor="end" fill="currentColor">fetch 100</text>  
<text x="85" y="132" font-size="12" text-anchor="middle" fill="currentColor">keeps 0</text>  
<text x="201" y="132" font-size="12" text-anchor="middle" fill="currentColor">keeps 0</text>  
<text x="610" y="132" font-size="12" text-anchor="end" fill="currentColor">keeps 2</text>  
<text x="239" y="112" font-size="12" text-anchor="middle" fill="currentColor">rank 37</text>  
<text x="494" y="112" font-size="12" text-anchor="middle" fill="currentColor">rank 81</text>  
<text x="30" y="158" font-size="12" fill="currentColor">Dots: chunks Priya may see. Faint line: chunks she may not.</text>  
</svg>

The filter does not move permitted chunks up the list. It only deletes entries from the part you already cut off.

#### The three ideas

**1. Filter selectivity** is the fraction of the searched chunks that this principal may see:

$$
s = \frac{M}{N} = \frac{\text{permitted chunks}}{\text{all chunks searched}}
$$

For Priya, $s = 20{,}000 / 1{,}000{,}000 = 0.02$. A *small* $s$ means a *strict* filter.

**2. Rough survivor estimate.** Let $k'$ be the number of results fetched before filtering. The average number that survive is

$$
\text{survivors} \approx k' \times s
$$

This is Sigma as a loop: for each of the $k'$ places, add $s$. It assumes permission is unrelated to similarity. You then keep at most $k$ of the survivors.

**3. Limits of over-fetching.** *Over-fetching* means choosing $k'$ larger than $k$. To average $k$ survivors, set $k' \times s = k$ and rearrange:

$$
k' = \frac{k}{s}
$$

The required depth depends on $s$, which differs between users and changes as the index grows.

#### The invariant

Suppose the search is exact (brute force, with a fixed tie-break). Then:

> The post-filtered result is the **beginning** of the correct permitted ranking. Its order is right, but it can be too short. A gold chunk survives only if its rank in the unfiltered list is at most $k'$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Priya's numbers

Here $N = 1{,}000{,}000$, $M = 20{,}000$, and you want $k = 10$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Selectivity | $20{,}000/1{,}000{,}000 = 0.02$ | It tells you what share of any unrelated shortlist is usable. |
| 2. Survivors at $k'=10$ | $10 \times 0.02 = 0.2$ | Across 100 queries, 1,000 places hold about 20 permitted chunks. |
| 3. Share of empty results | $0.98^{10} \approx 0.82$ | Each place is forbidden with chance 0.98, and all ten must be. This treats places as independent, a close approximation here. |
| 4. Depth to average 10 survivors | $10 / 0.02 = 500$ | This rearranges step 2 to find the depth. |
| 5. Index grows to 4,000,000; Acme does not | $s = 0.005$, so $500 \times 0.005 = 2.5$ | Other tenants' data lowered Priya's selectivity. |
| 6. New depth needed | $10 / 0.005 = 2{,}000$ | The old setting failed although no code changed. |

Steps 5 and 6 show why over-fetching **only delays the failure**. With Acme's $M$ fixed, $k' = kN/M$ grows in step with the whole index $N$.

#### Simulate it

This script uses random rankings to represent "permission is unrelated to similarity." It needs no search library.

```python
import random

N, K, S, QUERIES = 100_000, 10, 0.02, 2_000
random.seed(7)
ids = list(range(N))
permitted = set(random.sample(ids, int(N * S)))

for fetch in (10, 30, 100, 500, 1000):
    total = empty = short = 0
    for _ in range(QUERIES):
        ranked = random.sample(ids, fetch)  # a ranking blind to permission
        kept = [i for i in ranked if i in permitted][:K]
        total += len(kept)
        empty += len(kept) == 0
        short += len(kept) < K
    print(fetch, total / QUERIES, empty / QUERIES, short / QUERIES)
```

Theory predicts values close to these. Your run will differ slightly because it samples at random.

| Fetched $k'$ | Average kept (max 10) | Empty share | Fewer than 10 |
| --- | --- | --- | --- |
| 10 | 0.2 | 82% | ~100% |
| 30 | 0.6 | 55% | ~100% |
| 100 | 2.0 | 13% | ~100% |
| 500 | about 8.7 | ~0% | about 46% |
| 1,000 | about 10 | ~0% | under 1% |

Look at the row for 500. The formula said "average 10 survivors," yet almost half of queries are still short. Some queries get more than 10 and some fewer. Capping at 10 throws away the extras, which cannot be lent to the short queries.

#### Faded step: your turn

> [!question] Complete the calculation  
> A shared index has $N = 400{,}000$ chunks. A Northwind user may see $M = 20{,}000$. You want $k = 10$ and fetch $k' = 40$.
>
> 1. $s = $ ____
> 2. Average survivors $= $ ____
> 3. Share of queries with no results $\approx$ ____ (write it as a power first)
> 4. Depth needed to average 10 survivors $= $ ____

> [!check]- Answer & Why
>
> 1. $s = 20{,}000/400{,}000 = 0.05$.
> 2. $40 \times 0.05 = 2$. Fetching four times $k$ still fills only about a fifth of the 10 places.
> 3. $0.95^{40} \approx 0.13$. All 40 places must be forbidden for the result to be empty.
> 4. $10/0.05 = 200$, which is 20 times $k$. The multiplier comes from $1/s$, not from a habit such as "fetch three times more."

#### Misconception repair

**Claim:** "Post-filtering preserves recall if I fetch a few times more than k."

**Why it sounds right:** when a user can see 80% of the index, a small margin usually is enough, since $20 \times 0.8 = 16$ survivors.

**Why it fails:** the margin you need is $1/s$.

| Selectivity $s$ | Fetch needed to *average* 10 | Multiple of $k$ |
| --- | --- | --- |
| 50% | 20 | 2× |
| 10% | 100 | 10× |
| 2% | 500 | 50× |
| 0.1% | 10,000 | 1,000× |

Deeper fetching also has limits:

- **It costs time and memory.** In a graph index, the search beam `ef` must be at least $k'$ to supply $k'$ candidates, and a wider beam visits more nodes.
- **It only targets an average.** Individual queries still come up short.
- **It cannot exceed what exists.** A user with only 6 permitted chunks can never receive 10.
- **Real permissions are related to content.** If other tenants hold many look-alike chunks that outscore yours, survivors fall *below* $k' \times s$. If your own documents match your questions unusually well, survivors rise above it.

**Hybrid search does not remove the problem.** Suppose BM25 and dense search each return 50 chunks, you merge them with rank fusion, and then you filter. The merged list has 50–100 distinct chunks, so at $s = 0.02$ you should expect only about 1–2 survivors. Neither fusion nor a reranker can recover a chunk that neither search returned.

**Security is a separate question.** A good recall score would not show that post-filtering is safe. Over-fetching sends more restricted candidates toward the permission check, and the next unit examines how post-filtering leaks.

#### Measure it on your own corpus

The `k × s` estimate is a warning light. Measurement tells you what actually happens. For each query, build two lists:

- **Reference:** the exact ranking of permitted chunks only, cut to $k$. You use this offline, for grading.
- **Returned:** the exact ranking of all chunks, cut to $k'$, then filtered, then cut to $k$.

Exact search removes approximate-index error, so any difference between the lists comes from the post-filter.

```python
def dot(a, b):
    total = 0.0
    for x, y in zip(a, b):
        total += x * y
    return total

def grade(query, chunks, allowed, fetch, k=10):
    ranked = sorted(chunks, key=lambda c: (-dot(query["vec"], c["vec"]), c["id"]))
    who = query["principal"]
    reference = [c["id"] for c in ranked if allowed(who, c)][:k]
    returned = [c["id"] for c in ranked[:fetch] if allowed(who, c)][:k]
    ids = [c["id"] for c in ranked]
    gold = query["gold_id"]
    return {
        "query_id": query["id"],
        "kept": len(returned),
        "recall_vs_permitted": (len(set(returned) & set(reference)) / len(reference)
                                if reference else None),
        "gold_hit": gold in returned,
        "gold_unfiltered_rank": ids.index(gold) + 1 if gold in ids else None,
    }
```

Here `allowed` is your single authorization predicate. Report the average `kept`, the empty share, the short share, and both recall measures.

**Keep the two recall measures separate.** *Recall against the permitted reference* asks how much of the correct list survived. *Gold hit* asks whether the answer survived. A gold chunk that is the best match overall survives even a strict filter, so gold hit rate can be much higher than $s$.

**Report by selectivity group.** Suppose 90 queries have recall 1.00 (users who see everything) and 10 have recall 0.02. The overall average is about 0.90. It looks healthy while one group of users is badly served.

#### Locate the failure

```mermaid
flowchart TD
    A["Wrong answer or abstention"] --> P{"May this user see the gold chunk?"}
    P -- No --> Q["Withholding it is correct"]
    P -- Yes --> B{"Gold evidence intact in a chunk?"}
    B -- No --> C["Chunking failure"]
    B -- Yes --> D{"Gold in permitted reference top k?"}
    D -- No --> E["Retrieval or ranking failure"]
    D -- Yes --> F{"Gold unfiltered rank within fetch depth?"}
    F -- No --> G["Post-filter loss"]
    F -- Yes --> H{"Gold in the final prompt?"}
    H -- No --> I["Lost in ANN, fusion, rerank, or packing"]
    H -- Yes --> J["Generation failure"]
```

In your per-stage trace, record the candidate count **before and after** the filter. A drop from 10 to 0 identifies a problem that changing the prompt cannot fix.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "We fetch 5× more than we need, so post-filtering is covered." Explain in two or three sentences why this can be true today and false next year.

> [!check]- Answer & Why  
> A 5× fetch averages $k$ survivors only when $s \ge 0.2$, because the average is $5k \times s$. A tenant's $s = M/N$ falls when other tenants add chunks, even if that tenant changes nothing. Also, meeting the target on average still leaves some individual queries short.

> [!question] 2. Apply it to a new case  
> A law firm's shared index holds 600,000 chunks. A contractor may see 3,000. The pipeline fetches 200, post-filters, and keeps 10. Assume permission is unrelated to similarity.
>
> 1. Find $s$, the average survivors, and the approximate empty share.
> 2. What depth would average 10 survivors? What if the index doubles and the contractor's access stays the same?
> 3. For one failed query, the gold chunk is intact, ranks 1st in the permitted reference, and ranks 340th in the unfiltered list. Which stage failed?

> [!check]- Answer & Why
>
> 1. $s = 3{,}000/600{,}000 = 0.005$. Average survivors are $200 \times 0.005 = 1$. The empty share is $0.995^{200} \approx 0.37$. Even a fetch of 20 times $k$ leaves over a third of queries with nothing.
> 2. $10/0.005 = 2{,}000$. After doubling, $s = 0.0025$ and the depth is 4,000. The depth doubles because the index doubled around an unchanged permitted set.
> 3. The post-filter arrangement failed: $340 > 200$, so the gold chunk was cut before the permission check could keep it. Chunking is fine because the evidence is intact, and generation never received it.

> [!question] 3. Interpret a surprise  
> The estimate predicts 1 survivor on average, but you measure 7.8. Is the formula's arithmetic wrong? What should you check?

> [!check]- Answer & Why  
> The arithmetic is fine, but its assumption probably does not hold. The user's permitted documents likely rank higher for their questions than a random set would, such as a legal team asking mostly about legal files. Check results by query type and user group, because questions outside that subject may do far worse than the 7.8 average suggests.

---

### Retention Anchors

**Core primitives**

- Selectivity: $s = M/N$, the permitted share of what is searched.
- Average survivors: about $k' \times s$, before capping at $k$.
- Depth to *average* $k$ survivors: $k' = k/s$.

**Causal edges**

- The search ignores permissions → forbidden chunks take places in the top $k'$ → filtering leaves a short list → the model may abstain although the evidence exists.
- The index grows while a tenant does not → $s$ falls → a previously adequate fetch depth stops working.

**Boundary conditions**

- $k' \times s$ assumes permission is unrelated to similarity. Measure real queries to check.
- An average of $k$ does not mean every query gets $k$.
- With exact search, post-filtering preserves order but shortens the list.
- When $s$ is near 1, the recall loss is small and modest over-fetching may be enough. This says nothing about security.
