## Chapter 6 Synthesis: Hybrid Fusion, Reranking, and Context Assembly

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    V["One index version<br/>built, tested, swapped once"] --> Q["Query"]
    Q --> B["BM25 search<br/>permission filter inside"]
    Q --> D["Dense search<br/>permission filter inside"]
    S["Scores on incompatible scales"] -.->|"motivates rank fusion"| F
    B -->|"ranked IDs"| F["RRF<br/>uses ranks, ignores scores"]
    D -->|"ranked IDs"| F
    F -->|"top N"| C["Candidate set<br/>sets the recall ceiling"]
    C --> X["Cross-encoder<br/>scores each query and chunk pair"]
    X -->|"reorder, cut to k"| A["Context assembly<br/>dedupe, fit whole, label, log"]
    A --> G["Generation"]
    G --> P["Support check<br/>must block"]
    P --> O["Answer"]
    L["Latency budgets and timeouts"] -->|"a skipped arm can lower the ceiling"| C
    L -->|"limit N or skip reranking"| X
    M["Recall@k, MRR, NDCG@k"] -.->|"measure"| C
    M -.->|"measure"| X
    M -.->|"measure"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Min-max fusion / **B:** RRF | Score gaps carry useful information and you have tested the normalization | Scales are incompatible and order is enough | Min-max magnifies tiny gaps; RRF discards large ones |
| **A:** RRF / **B:** cross-encoder | Combining ranked lists cheaply | Reordering a short candidate list by reading the text | Treating a high RRF score as evidence of relevance |
| **A:** Dense retriever with separate encodings / **B:** cross-encoder | Searching the whole corpus using precomputed chunk vectors | Judging a limited number of pairs at query time | Running the cross-encoder over the whole corpus blows the latency budget |
| **A:** RRF constant $k_{\text{RRF}}$ / **B:** candidate depth $N$ / **C:** final cutoff $k$ | **A:** changing how much top ranks dominate | **B:** changing what the reranker sees. **C:** changing how many results survive | Tuning the wrong parameter and seeing no gain |
| **A:** Recall@k / **B:** MRR | Asking how much of the gold evidence arrived | Asking how early the first relevant result appears | MRR can rise while evidence is lost |
| **A:** MRR / **B:** NDCG@k | One relevant hit is enough | Several pieces of evidence, or graded relevance, and order matters | MRR ignores everything after the first hit |
| **A:** Deepen $N$ / **B:** improve reranker | The recall ceiling is low | The ceiling is high but final Recall@k is low | A reranker cannot recover a missing chunk |
| **A:** Pair truncation / **B:** assembly drop | A candidate is scored on only part of its text | A ranked block is left out of the final context | Blaming the generator for text it never received |
| **A:** Skippable stage / **B:** must-block stage | Without it, the result is worse but still safe to send | Without it, forbidden or unchecked content could be sent | A timeout turns into a leak or an unsupported answer |
| **A:** Near-duplicate / **B:** conflicting blocks | The same claim is repeated | Wording is similar but numbers or negations differ | Deduplication silently picks one side of a conflict |

### Interleaved Practice Set

> [!question] Problem 1: The missing error code  
> A user searches for an exact error code. The only gold chunk is **E**. Permission filtering has already run.
>
| Rank | BM25 | Dense |
| --- | --- | --- |
| 1 | E | A |
| 2 | A | B |
| 3 | B | C |
| 4 | C | D |
>
> The pipeline uses RRF with $k_{\text{RRF}} = 60$, sends $N = 3$ candidates to the reranker, and keeps the top 2. A teammate proposes a stronger reranker.
>
> 1. Give the fused order.
> 2. Will the proposal help?
> 3. What is the smallest change in $N$ that could help?

> [!check]- Answer & Why  
> **1. Fused scores**
>
| Chunk | Calculation | Score |
| --- | --- | --- |
| A | $1/62 + 1/61$ | 0.03252 |
| B | $1/63 + 1/62$ | 0.03200 |
| C | $1/64 + 1/63$ | 0.03150 |
| E | $1/61$ | 0.01639 |
| D | $1/64$ | 0.01563 |
>
> Order: **A, B, C, E, D**.
>
> **2. No.** E is outside the three candidates, so the recall ceiling is 0. A reranker never adds a chunk.
>
> **3. Raise $N$ to 4.** The ceiling becomes 1.0. E still has to reach the reranker's top 2, so measure final Recall@2 and check latency.
>
> **Alternative lever:** a much smaller $k_{\text{RRF}}$ gives single-list top ranks more weight. At $k_{\text{RRF}} = 1$, E scores 0.500 and places third, behind A (0.833) and B (0.583). Change one setting at a time and compare by query type.

> [!question] Problem 2: A better-looking first result  
> A query has two equally relevant gold chunks, G1 and G2. X and Y are distractors.
>
> - Before reranking, top 3: **X, G1, G2**
> - After reranking, top 3: **G1, X, Y**
>
> The query is 70 tokens, G2 is 460 tokens, the pair needs 3 marker tokens, and the reranker's input limit is 512. G2's decisive sentence is at its end. Truncation removes the end of the chunk.
>
> Compute RR, Recall@3, and NDCG@3 before and after. Did reranking help, and what do you check?

> [!check]- Answer & Why
>
> $$
> \text{IDCG@3} = 1 + \frac{1}{\log_2 3} \approx 1.631
> $$
>
| Measure | Before | After |
| --- | --- | --- |
| RR | 0.50 | 1.00 |
| Recall@3 | 1.00 | 0.50 |
| NDCG@3 | $1.131 / 1.631 \approx 0.693$ | $1 / 1.631 \approx 0.613$ |
>
> The first hit improved, but the evidence set got worse. RR cannot see that G2 was lost.
>
> **Check truncation:** $70 + 460 + 3 = 533$, which is 21 tokens over the limit. The end of G2, including the decisive sentence, is cut. Shorten or split the chunk, or use a reranker with a larger limit, then re-measure. Truncation is a demonstrated input fault; whether it fully explains G2's drop needs that rerun.

> [!question] Problem 3: A slow afternoon  
> One request runs as follows:
>
| Stage | Cap | Time this request would need |
| --- | --- | --- |
| BM25 (parallel) | 150 ms | 40 ms |
| Dense (parallel) | 150 ms | 900 ms |
| Fusion | none | 5 ms |
| Reranker | 200 ms | 260 ms |
| Assembly | none | 10 ms |
>
> Each timed-out stage has a fallback: a retrieval arm is skipped, and a skipped reranker passes on the fused order.
>
> 1. How long until generation can start?
> 2. What quality risks did this request take on?
> 3. Later, the support check times out. Should the answer be sent?

> [!check]- Answer & Why  
> **1.** $\max(40, 150) + 5 + 200 + 10 = 365$ ms. Parallel arms overlap; serial stages add. Timed-out stages cost their cap.
>
> **2.** Two risks:
>
> - Losing dense results can lower the recall ceiling, especially for paraphrased queries.
> - Skipping the reranker can leave a gold candidate below the final cutoff.
>
> Log both fallbacks so this request can be separated from full-pipeline results.
>
> **3. No.** The support check is must-block. Send a predetermined safe response, such as a refusal or a retry message, not the unchecked answer. Skipping is acceptable for a quality stage only when the fallback is still safe.

> [!question] Problem 4: Six hundred tokens  
> The context budget is 600 tokens. Each block also costs 10 tokens for its label. All candidates are permitted and are listed in rank order.
>
| Block | Body tokens | Content |
| --- | --- | --- |
| P1 | 250 | Refunds are allowed within **30** days |
| P2 | 240 | Nearly identical wording, but within **14** days |
| P3 | 200 | Refund method (the only source for this fact) |
| P4 | 80 | Required receipt |
>
> What goes in? The user also asked how the refund is paid. If the answer leaves this out, where did the failure happen?

> [!check]- Answer & Why
>
| Block | Cost | Running total | Decision |
| --- | --- | --- | --- |
| P1 | 260 | 260 | Keep, flag conflict |
| P2 | 250 | 510 | Keep, flag conflict |
| P3 | 210 | 510 | Drop: would reach 720 |
| P4 | 90 | 600 | Keep |
>
> - P1 and P2 are not safe duplicates: the number differs. Keep both, with each label mapped to its chunk ID and version.
> - Log P3 with the reason "over budget". Do not slice it to fill space.
> - The omitted payment method is an **assembly** loss. Retrieval found it. Possible fixes include a tested larger budget, tighter chunks, or resolving the obsolete policy version at indexing so it stops consuming space.
> - The correct generator behavior here is to report the refund-period conflict (unless version metadata settles it) and say the payment method is not in the supplied context.

### Novel Transfer Challenge

> [!question] The aircraft maintenance assistant  
> Technicians ask an assistant both exact part-number questions and descriptions such as "shudder during gear retraction". A release report says mean NDCG@5 rose from 0.62 to 0.91. Technicians say torque values are now often missing or wrong.
>
> You find:
>
> - The evaluator builds each ideal ordering from the retrieved candidates only.
> - The release also changed the chunker, while gold labels still use old chunk IDs.
> - The keyword index updates nightly; the vector index updates weekly. Both reuse chunk IDs.
> - Offline evaluation has no timeouts. In production, the reranker times out on 30% of requests.
> - One sample query has 4 gold chunks. The top 5 contains only one, at rank 1.
>
> 1. What does the evaluator report for the sample query, and what are the true NDCG@5 and Recall@5?
> 2. Can you conclude that the release improved retrieval?
> 3. Give a repair and investigation order.

> [!check]- Answer & Why  
> **1. Sample query** (binary gains)
>
> The candidate-only ideal contains one gold chunk, so the evaluator reports **1.0**.
>
> $$
> \text{IDCG@5} = 1 + \frac{1}{\log_2 3} + \frac{1}{\log_2 4} + \frac{1}{\log_2 5} \approx 2.562
> $$
>
> True NDCG@5 is $1 / 2.562 \approx 0.390$. True Recall@5 is $1/4 = 0.25$.
>
> **2. No.** The ideal ordering hides missed evidence, the old IDs no longer reliably identify gold text, and offline runs do not reproduce production fallbacks. The reported change from 0.62 to 0.91 supports neither improvement nor regression.
>
> **3. Order of work**
>
> 1. **Make the index consistent.** Build both indexes as one version, test, and swap once. Reused IDs across different versions can attach one retriever's rank to another revision's text, which can produce wrong torque values.
> 2. **Repair the evaluation.** Define gold evidence as source-document spans, map it to each chunker's chunks the same way, and compute the ideal from all labeled evidence. Report NDCG@5 with Recall@5.
> 3. **Trace failed queries** in this order: chunk, BM25 and dense lists, fused list and candidates, reranked list, assembled context, generation. Check that each torque value stays with its part number and that superseded revisions are identified.
> 4. **Measure production behavior.** Compare quality with and without the reranker fallback, and measure whole-request p95. Then choose $N$, the reranker, and the timeout together.
>
> **Transfer principle:** establish that the data and the measurement are trustworthy before tuning the models.
