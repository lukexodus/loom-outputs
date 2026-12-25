## The Approximation Bargain and Index Recall

### Advance Organizer

Your pipeline can already fail in several ways. A table row gets cut from its header, dense retrieval confuses one error code with another, post-filtering lets restricted text reach a later stage, or the model states something the evidence never said.

This unit adds one more possible failure. To make search faster, you may let it **skip some stored vectors**, and a vector it skips may be the one you needed.

```mermaid
flowchart LR
    A["Chunking: is the evidence intact?"] --> B["Encoder: does its vector land near the query?"]
    B --> C["Index: did search return the near vectors?"]
    C --> D["Prompt and generation: was the evidence used?"]
    style C stroke-width:4px
```

The thick box is today's subject. You need three earlier ideas:

- **Counting cost:** estimate time and memory by counting operations and bytes before building anything.
- **Gold evidence and Recall@k:** Recall@k is the fraction of the known correct evidence that appears in the top `k` results.
- **Exact nearest-neighbor search:** score the query vector against every stored vector and keep the best `k`.

Two new terms come first. A **neighbor** is a stored vector that scores as close to the query vector. An **approximate nearest-neighbor (ANN) index** is a data structure that finds most of the closest vectors without scoring all of them. Treat it as a sealed box for now. Later units open it.

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. A team says, "Our ANN index has 0.95 recall." A question has 20 relevant chunks. How many of them are in the results?
> 2. You have 20,000 chunk vectors of 768 numbers each, and search may take 50 milliseconds (ms). Do you need an ANN index?

> [!check]- Answer & Why
>
> 1. **You cannot tell.** "Index recall" compares the ANN results with what exact search would have returned. It says nothing about which chunks are relevant.
> 2. **Probably not.** At the speed assumed below, scoring all 20,000 takes about 15 ms. Exact search fits the budget and skips nothing.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a search that outgrows its time limit

You run document search for several client organizations (tenants). Each chunk has a vector of $d = 768$ numbers. The dense search step has a **latency budget**, meaning the longest time it is allowed to take, of 50 ms.

Exact search computes one dot product per chunk. Each dot product needs $d$ **multiply-adds** (multiply one pair of numbers, then add the result to a running total).

Assume one processor core does $10^9$ (one billion) multiply-adds per second. This is a round teaching figure, so measure your own machine. Each stored number takes 4 bytes.

#### Worked example 1: when does exact search break the budget?

| Chunks $N$ | Multiply-adds $N \times d$ | Compute time | Vector memory $N \times d \times 4$ | Within 50 ms? |
| --- | --- | --- | --- | --- |
| 20,000 | 15,360,000 | 15.4 ms | 61 MB | Yes |
| 200,000 | 153,600,000 | 154 ms | 614 MB | No |
| 2,000,000 | 1,536,000,000 | 1,536 ms | 6.1 GB | No |

- **Step 1, count the work.** Every chunk is scored, so work is $N \times d$. Ten times more chunks means ten times more work.
- **Step 2, convert to time.** Divide by the speed: $15{,}360{,}000 / 10^9 = 0.01536$ seconds.
- **Step 3, find the breaking point.** Solve $N \times 768 / 10^9 = 0.050$ for $N$. This gives $N \approx 65{,}000$.

This is **exhaustive-scan cost at scale**: the time grows in direct proportion to the number of vectors scanned. The estimate covers one query on an idle core. Sorting, other work and waiting in line add time, so confirm the result by measuring p95 latency (the time that 95% of requests finish within).

> [!question] Faded example: you finish it  
> $N = 500{,}000$, $d = 384$, the same speed, and a budget of 100 ms.
>
> 1. Multiply-adds per query?
> 2. Compute time?
> 3. Largest $N$ that fits the budget?

> [!check]- Answer & Why
>
> 1. $500{,}000 \times 384 = 192{,}000{,}000$.
> 2. $192{,}000{,}000 / 10^9 = 192$ ms, which breaks the budget.
> 3. $0.100 \times 10^9 / 384 \approx 260{,}000$.
>
> Halving $d$ halves the work per vector, so the limit depends on both $N$ and $d$. A fixed rule such as "use ANN above 100,000 vectors" ignores $d$, speed and budget.

#### Representational: two searches, side by side

Suppose you do add an ANN index. To learn what it skipped, run the same query through exact search and compare.

```mermaid
flowchart TD
    Q["Same query vector"] --> E["Exact search: scores every permitted vector"]
    Q --> A["ANN search: scores only part of them"]
    E --> ER["Exact top-k: the answer key"]
    A --> AR["ANN top-k"]
    ER --> IR["Index recall: share of the answer key that ANN returned"]
    AR --> IR
    AR --> RR["Relevance recall: share of gold evidence that ANN returned"]
    G["Gold evidence labelled by a person"] --> RR
```

#### Worked example 2: one query, three numbers

The question is "Can a contractor carry unused leave into next year?" The evidence is in two chunks, `c7` and `c90`. Here $k = 5$.

| Rank | Exact top-5 | ANN top-5 |
| --- | --- | --- |
| 1 | c12 | c12 |
| 2 | c40 | c40 |
| 3 | **c7 (gold)** | c88 |
| 4 | c88 | c3 |
| 5 | c3 | c51 |

The other gold chunk, `c90`, sits at rank 37 in exact search.

- **Index recall:** ANN returned `c12, c40, c88, c3`, which is 4 of the 5 exact results, so $4/5 = 0.8$. Gold labels play no part.
- **Exact relevance recall:** exact search found `c7` but not `c90`, so $1/2 = 0.5$. The missing half is the **encoder's** loss, because its vectors did not put `c90` near enough.
- **ANN relevance recall:** neither gold chunk was returned, so $0/2 = 0$. The drop from 0.5 to 0 is the **index's** loss.

One skipped neighbor out of five removed all the evidence this query had found.

#### Abstract: the invariant rule

Let $E_k$ be the exact top-`k`, $A_k$ the ANN top-`k`, and $G$ the set of gold chunks. The bars $|\cdot|$ mean "count the items", and $\cap$ means "items in both sets".

$$
\text{index recall@}k = \frac{|A_k \cap E_k|}{|E_k|} \qquad \text{relevance recall@}k = \frac{|A_k \cap G|}{|G|}
$$

This is **index recall versus relevance recall**. The first asks, "Did the shortcut copy the full search?" The second asks, "Did the user's evidence arrive?" Both exact and ANN search must use the same vectors, the same score, the same permission filter and the same `k`.

### First-Principles Mechanism & Misconceptions

#### Why there is a bargain at all

Exact search can guarantee the best `k` because it checks every candidate. An ANN index saves time by **not checking some**. It chooses which ones to skip without knowing their exact scores, since computing those scores is the work it is trying to avoid. So it can skip a true neighbor.

An ANN index usually has a setting that controls how much it examines. Examining more tends to raise index recall and also latency. This is the **recall-latency trade-off**. The points below are invented for practice, using the 2,000,000-chunk collection.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 285" width="100%" role="img" aria-label="Index recall rises with p95 latency, with a 50 ms budget line (svg_diagram)">  
<title>Recall-latency trade-off (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M60 20 V230 H550" />  
<path d="M87 210 L122 100 L211 50 L471 35" />  
<path d="M403 20 V230" stroke-dasharray="6 4" />  
</g>  
<g fill="currentColor">  
<circle cx="87" cy="210" r="4" />  
<circle cx="122" cy="100" r="4" />  
<circle cx="211" cy="50" r="4" />  
<circle cx="471" cy="35" r="4" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="97" y="214">0.82 at 4 ms</text>  
<text x="132" y="108">0.93 at 9 ms</text>  
<text x="215" y="68">0.98 at 22 ms</text>  
<text x="452" y="55">0.995 at 60 ms</text>  
<text x="410" y="200">50 ms budget</text>  
<text x="25" y="34">1.00</text>  
<text x="25" y="234">0.80</text>  
<text x="55" y="248">0</text>  
<text x="540" y="248">70</text>  
<text x="240" y="270">p95 latency (ms)</text>  
<text x="66" y="16">index recall</text>  
</g>  
</svg>

With a 50 ms budget, choose 0.98 at 22 ms from these four. The 0.995 setting is too slow. If your requirement were instead "recall of at least 0.90", you would choose the fastest setting that meets it, 0.93 at 9 ms. State the requirement first, then pick the point.

#### Misconception 1: "0.95 recall means we find 95% of relevant documents"

**Predict.** A user searches for error code `ERR-4012`. The index recall for this query is 1.0. Is the right chunk in the results?

**Refute.** Not necessarily. Dense vectors can blur look-alike identifiers. If exact search ranks the `ERR-4012` chunk 40th and returns chunks about `ERR-4021` instead, a perfect ANN index faithfully copies that mistake. Index recall is 1.0 and relevance recall is 0.

**Repair.** Index recall measures **agreement with exact dense search**. For identifiers, keep lexical BM25 search beside dense search, because it matches the term itself. Dense retrieval does not replace it.

Two more limits apply to the figure 0.95:

- **It is usually an average.** Nineteen queries at 1.0 and one query at 0.0 average 0.95, yet one user got none of the exact neighbors. Report the worst queries and each query-type slice too.
- **It ignores rank.** Losing the first neighbor lowers it exactly as much as losing the tenth.

#### Misconception 2: "Every vector search needs an ANN index"

**Predict.** Your collection holds 2,000,000 chunks. Each query may only search one tenant, and the largest tenant has 30,000 chunks. Do you need ANN?

**Refute.** If you can select that tenant's vectors **before** scoring, the work is $30{,}000 \times 768 \approx 23{,}000{,}000$ multiply-adds, or about 23 ms. Exact search fits the 50 ms budget.

**Repair.** Count the vectors **each query must score**, not the vectors you store. Add an ANN index only when estimated and measured exact search misses the budget.

#### Boundary conditions: permissions and freshness

**Filter first.** Suppose you search all tenants, take the global top 10, then remove forbidden chunks. If one tenant owns 2% of the chunks and relevance were spread evenly, only about $10 \times 0.02 = 0.2$ permitted chunks would survive per query. Real data is not even, but results can still run short, and restricted text has already entered the search stage.

An approximation may miss a permitted chunk. It must **never** return a forbidden one. Measure index recall per tenant, because filtering can change how well an index performs.

**Compare the same snapshot.** An index is a derived copy. If documents changed after it was built, a gap against exact search may come from staleness rather than approximation.

#### Build the answer key

This code assumes all vectors have length 1, so dot product ranks them the same way as cosine.

```python
def dot(a, b):
    total = 0.0
    for x, y in zip(a, b):
        total += x * y
    return total

def exact_top_k(query_vec, chunks, tenant, user_groups, k):
    scored = []
    for chunk in chunks:
        if chunk["tenant"] != tenant:            # tenant wall first
            continue
        if not set(chunk["acl"]) & user_groups:  # then the ACL
            continue
        scored.append((-dot(query_vec, chunk["vec"]), chunk["id"]))
    scored.sort()                                # best first, ties by ID
    return [chunk_id for _, chunk_id in scored[:k]]

def index_recall(exact_ids, approx_ids):
    if not exact_ids:
        return None                              # nothing to find
    return len(set(exact_ids) & set(approx_ids)) / len(exact_ids)
```

Run it offline on a sample of real queries, where slowness is acceptable. Plain Python like this runs far slower than the assumed speed, so do not use its timing to judge an optimized search engine.

> [!question] Faded example: read a trace  
> $k = 4$. Exact: `d2, d9, d14, d30`. ANN: `d2, d14, d55, d61`. Gold: `d9, d55`.  
> Compute index recall, exact relevance recall and ANN relevance recall. What could mislead you here?

> [!check]- Answer & Why
>
> - Index recall: `d2, d14` are shared, so $2/4 = 0.5$.
> - Exact relevance recall: only `d9`, so $1/2 = 0.5$.
> - ANN relevance recall: only `d55`, so $1/2 = 0.5$.
>
> The equal relevance scores suggest the index cost nothing, but it lost `d9` and half of the exact neighbors. It happened to return `d55`, a gold chunk that exact search ranked below 4th. Relevance recall alone can hide index loss.

### Contrasting Cases

| Case | Observation | Decision | Why |
| --- | --- | --- | --- |
| Handbook search: 8,000 chunks, $d = 384$ | About 3 ms of compute | Exact search | Nothing to gain that matters against a 50 ms budget |
| Shared public archive: 5,000,000 chunks, $d = 768$, all searchable | About 3.8 s of compute | Test an ANN index | Every query must cover the whole collection |
| Large total, small tenants: 30,000 chunks per query at most | About 23 ms | Exact search within the tenant | Filtering shrinks the work |
| **Non-example:** error-code queries fail on 30,000 chunks | Exact dense search also misses them | Add or repair BM25 and fusion | ANN is a speed tool, so it does not fix this relevance failure |

#### Locate the loss

For one gold chunk that the user is allowed to see, ask these questions in order.

```mermaid
flowchart TD
    A{"Is the evidence intact in a chunk?"} -->|No| C["Chunking failure"]
    A -->|Yes| B{"Is it in the ANN top-k?"}
    B -->|Yes| D{"Did the answer use it correctly?"}
    D -->|No| F["Check prompt assembly, then generation"]
    D -->|Yes| OK["No failure for this chunk"]
    B -->|No| E{"Is it in the exact top-k?"}
    E -->|Yes| I["Index loss: raise search effort or change index"]
    E -->|No| R["Encoder ranking loss: check encoder, query format, BM25"]
```

This chart covers dense retrieval. In a hybrid pipeline, also check whether BM25 found the chunk and whether it survived the merging of the two result lists.

### Exit Check (Unassisted Production)

Answer from memory, without scrolling up.

> [!question] 1. Mechanism recall  
> Why does exact search slow down as the collection grows, and what does an ANN index give up to avoid this?

> [!check]- Answer & Why  
> Exact search scores every searchable vector, so work grows as $N \times d$. An ANN index skips some vectors to save time, giving up the guarantee that the true top-`k` is returned. It cannot know a skipped vector's exact score without doing the work it skipped.

> [!question] 2. Discrimination  
> Where is the main loss in each system?
>
> - System X: index recall 1.00, relevance recall 0.40.
> - System Y: index recall 0.70, exact relevance recall 0.90, ANN relevance recall 0.65.

> [!check]- Answer & Why  
> **X:** the loss is upstream of the index. ANN already matches exact search, so more search effort cannot help. Inspect chunk integrity, the encoder, query format and lexical search. These numbers alone do not say which.
>
> **Y:** most of the loss comes from the index. Exact search reaches 0.90 and ANN only 0.65, a gap of 0.25. Raise search effort if latency allows. The remaining 0.10 gap below 1.0 exists even with exact search.

> [!question] 3. Novel transfer  
> A hospital group's largest tenant has 120,000 searchable chunks, $d = 1024$. The machine does $2 \times 10^9$ multiply-adds per second and the budget is 80 ms. Do you need ANN now? What if the tenant doubles? What would you check before shipping?

> [!check]- Answer & Why  
> **Now:** $120{,}000 \times 1024 / (2 \times 10^9) \approx 61$ ms. Exact search fits on compute time, though the margin is modest. Measure p95 under realistic load.
>
> **Doubled:** about 123 ms, which breaks the budget. The limit is $0.080 \times 2 \times 10^9 / 1024 = 156{,}250$ chunks. Test an ANN index or another way to reduce the work.
>
> **Before shipping ANN:** compare it with exact search on a sample of real queries, per tenant and per query type. Check p95 latency, check gold-evidence recall separately, and verify that no forbidden chunk is ever returned.

> [!question] 4. Spiral link: cost and gold evidence  
> Which of index recall and relevance recall can you measure without any human labels? Why does that not make it enough on its own? What does it cost to measure?

> [!check]- Answer & Why  
> **Index recall** needs no labels, because exact search produces the answer key. It only shows whether ANN agrees with exact search, so both can agree on the wrong chunks. Relevance recall needs gold evidence marked in the source documents.
>
> The cost is one exact scan per sampled query. For 1,000 queries at 1.536 s each, that is about 1,536 s, or 26 minutes on one core at the assumed speed. That can be acceptable offline, though it is far too slow for a 50 ms live request.

### Retention Anchors

**Primitives**

- Exact-scan work: $N \times d$ multiply-adds, where $N$ is the number of vectors each query must score.
- Index recall: the share of exact top-`k` results that ANN returned.
- Relevance recall: the share of gold evidence that was returned.

**Causal edges**

- More searchable vectors or dimensions → more exact-scan work → higher latency.
- Skipping vectors → less work → possible lost neighbors.
- More search effort → usually higher index recall and higher latency.
- Lost gold neighbor → lower relevance recall → the model may lack its evidence.

**Refuted beliefs**

- "0.95 ANN recall means 95% of relevant documents." It means average agreement with exact search.
- "Vector search needs ANN." Exact search is the better choice when it meets the budget.
- "Filter after top-`k`." Apply tenant and ACL limits before or during candidate selection.

**Next:** the following unit starts opening the sealed box, asking how vectors can be organized so that a query has a good reason to skip most of them.
