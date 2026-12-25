---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Score Fusion] Why can adding raw BM25 and cosine scores let one retriever dominate the ranking?
A: The retriever with larger score gaps controls the sum.
Extra: The two scales have different ranges and spreads, which also vary by query, so no fixed weight corrects every case.

---

Q: [Ch6 / Min-Max] A dense list scores 8.02, 8.01 and 8.00. What does per-query min-max do to these tiny gaps?
A: It stretches them to 1.0, 0.5 and 0.0.
Extra: Min-max gives each list the same output width, however little its raw scores differ.

---

Q: [Ch6 / Min-Max] Why can a new lowest-scoring chunk change the fused order of two chunks whose raw scores did not change?
A: It changes the list minimum, which changes their normalized scores.
Extra: Each normalized value depends on the whole list, so the other retriever's contribution can now tip the order the other way.

---

Q: [Ch6 / Permissions] A restricted chunk enters the min-max statistics and is removed afterward. Why is this still a leak?
A: It can change the order or scores of the visible chunks.
Extra: Removing the row does not remove its influence on the minimum or maximum.

---

Q: [Ch6 / RRF vs Min-Max] What information does RRF give up to avoid the score-unit conflict?
A: The size of the margins between results.
Extra: RRF reads positions only, so a narrow 1st place and a decisive 1st place contribute equally.

---

Q: [Ch6 / RRF] With k = 60, chunk A is 1st in one list only and chunk B is 5th in two lists. Which leads after fusion?
A: B (2/65 ≈ 0.0308, against 1/61 ≈ 0.0164 for A).
Extra: Each appearance adds credit, while absence adds 0.

---

Q: [Ch6 / RRF k] A is 1st in one list only and B is 5th in two lists. What happens to the winner when k drops from 60 to 1?
A: It flips from B to A (A = 0.50, B ≈ 0.33).
Extra: A small k sharpens the top-rank advantage, while a large k favors appearing in several lists.

---

Q: [Ch6 / RRF Failure] BM25 ranks the correct exact-ID chunk 1st. How can fusion make this result worse?
A: Competitors that appear in several lists can pass it.
Extra: Fusion rewards combined placement, so it is not guaranteed to beat the best single retriever.

---

Q: [Ch6 / Hybrid Retrieval] Why keep BM25 when dense retrieval already handles paraphrases?
A: Dense retrieval can miss exact codes and identifiers that BM25 finds.
Extra: In the worked example, only BM25 retrieved the gold chunk.

---

Q: [Ch6 / Debugging] A hybrid RAG answer is wrong. In what direction should you trace the fault?
A: Forward through the pipeline: chunk, retriever lists, fused list, then generation.
Extra: A failure at an earlier stage limits everything after it.

---

Q: [Ch6 / Index Versioning] BM25 and dense indexes are both rebuilt nightly. Why is that not enough to keep a query consistent?
A: A query can still read different versions unless one complete, tested version is swapped in at once.
Extra: One chunk ID must resolve to one owner and one text for the whole query.

---

Q: [Ch6 / MRR vs NDCG] The first relevant chunk stays at rank 1 and a second one moves from rank 5 to rank 2. Which changes, RR or NDCG@5?
A: NDCG@5 rises and RR stays at 1.0.
Extra: RR stops at the first hit, while DCG weighs every gain by its rank.

---

Q: [Ch6 / NDCG] With two binary gold chunks at ranks 1 and 3, what is NDCG@3?
A: About 0.92 (DCG 1.5 divided by ideal DCG 1.63).
Extra: The ideal order places the two gold chunks at ranks 1 and 2.

---

Q: [Ch6 / NDCG vs Recall] A query has 8 gold chunks and all top 5 results are gold. What are NDCG@5 and Recall@5?
A: NDCG@5 = 1.0 and Recall@5 = 0.625.
Extra: NDCG compares against the best possible top 5, while recall counts all 8 gold chunks.

---

Q: [Ch6 / Chunker Evaluation] Why should gold evidence be defined as source-document spans when comparing chunkers?
A: Chunk IDs and boundaries change with the chunker, but the source evidence does not.
Extra: Map spans to chunks by the same rule for every chunker, or the scores are not comparable.

---

Q: [Ch6 / Cross-Encoder] Why can a cross-encoder's document side not be indexed in advance?
A: Its score comes from reading the query and chunk together.
Extra: The query is unknown at indexing time, so cost grows with the number of pairs scored.

---

Q: [Ch6 / Pair Truncation] The input limit is 512 tokens, the query uses 60, the markers use 3 and the chunk has 480. What is at risk?
A: 31 tokens of input must be cut, possibly the evidence at the end of the chunk.
Extra: [Inference] This assumes the reranker truncates the end of the chunk, so check its truncation setting.

---

Q: [Ch6 / Recall Ceiling] A query has 4 gold chunks and 3 are among the N candidates. What is the highest recall reranking can reach?
A: 0.75, assuming k is at least 3.
Extra: A reranker reorders and cuts but never adds a chunk.

---

Q: [Ch6 / Recall Ceiling] Why can reranking never change Recall@k when N = k?
A: Every candidate survives the cutoff, so only the order changes.
Extra: Order-sensitive measures such as NDCG can still change.

---

Q: [Ch6 / Deeper N] With nested candidate lists and independent pair scoring, why can a larger N lower Recall@k without lowering the ceiling?
A: Added distractors can outscore a gold chunk and push it below rank k.
Extra: The gold chunk is still in the candidate set, so the ceiling is unaffected.

---

Q: [Ch6 / Diagnosis] The recall ceiling is high but Recall@k is low after reranking. Where should you look?
A: At the reranker, including pair truncation.
Extra: The evidence reached the candidates but did not survive the reordering and cut.

---

Q: [Ch6 / Diagnosis] Raising the requested N leaves the recall ceiling flat. What should you check first?
A: How many candidates were actually received.
Extra: If the count did rise, inspect the missing chunks next.

---

Q: [Ch6 / NDCG Trap] Why is it wrong to build the ideal ordering from the reranker's candidates only?
A: Gold chunks missed by retrieval vanish from the denominator, which inflates NDCG.
Extra: The ideal ordering must use all labeled evidence for the query.

---

Q: [Ch6 / Latency] BM25 takes 40 ms and dense search 120 ms in parallel, then reranking takes 200 ms. What is the total for this request?
A: About 320 ms, ignoring overhead.
Extra: Parallel arms cost the slower time (120 ms), while serial stages add.

---

Q: [Ch6 / Tail Latency] Why should you measure p95 on whole requests instead of adding the stage p95s?
A: The stage p95s do not generally sum to the pipeline p95.
Extra: [Inference] Different requests can be the slow ones at different stages.

---

Q: [Ch6 / Degraded Modes] What decides whether a slow stage may be skipped or must block?
A: What the user could receive without it.
Extra: A skipped reranker may cost quality, but content behind an unfinished permission or support check must not be sent.

---

Q: [Ch6 / Degraded Modes] Why can skipping a retrieval arm do more damage than a later reranker can repair?
A: It can lower the recall ceiling.
Extra: A reranker cannot recover a chunk that only the skipped arm would have found.

---

Q: [Ch6 / Near-Duplicates] Two chunks overlap heavily, but one says "must" and the other "must not". What should assembly do?
A: Keep both and flag the conflict.
Extra: Similar wording does not establish the same meaning.

---

Q: [Ch6 / Token Budget] The next-ranked block does not fit, but a smaller one below it might. What should assembly do?
A: Log the rejected block with its reason and try the next one.
Extra: Blocks go in whole, so cutting text at the limit can destroy the evidence.

---

Q: [Ch6 / Token Budget] Block bodies total exactly the context budget. Why can the rendered context still overflow?
A: Headings and labels also use tokens.
Extra: The budget applies to what is actually rendered.

---

Q: [Ch6 / Token Budget] Space remains but the remaining candidates are weak. Why leave it empty?
A: Filling space is not the goal, adding evidence is.
Extra: The token budget is a ceiling, not a quota.

---

Q: [Ch6 / Citation Labels] A claim carries a valid source label. What has this not yet established?
A: That the labeled chunk supports the claim.
Extra: A label only maps to a stored chunk ID and version, so support needs its own check.

---

Q: [Ch6 / Diagnosis] A gold chunk survives reranking but the answer lacks its fact. What should you check before blaming generation?
A: Whether context assembly dropped it.
Extra: The assembly log should show each candidate as kept or rejected with a reason.
