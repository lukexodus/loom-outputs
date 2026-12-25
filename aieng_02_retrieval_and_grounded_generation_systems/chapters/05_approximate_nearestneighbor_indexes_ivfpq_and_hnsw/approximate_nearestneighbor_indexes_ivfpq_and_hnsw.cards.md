---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Exact-Scan Work] A shared index holds 10M vectors of 768 dimensions, but a tenant filter applied first leaves 20,000. How many multiply-adds does one exact scan of the allowed vectors need?
A: 20,000 × 768 = 15.36M.
Extra: N counts the vectors the query must score, so a narrow filter can make exact search affordable if the allowed IDs are cheap to gather.

---

Q: [Ch05 / Index vs Relevance Recall] Index recall and relevance recall both count what was returned. How do their reference sets differ?
A: Index recall is measured against the exact-search top-k. Relevance recall is measured against the gold evidence.
Extra: An index can match exact search perfectly while exact search itself misses the evidence.

---

Q: [Ch05 / Index Recall] A report says "ANN recall@10 = 0.95." Why does this not guarantee that every query gets at least 9 of its exact top 10?
A: It is an average across queries, so some queries can do much worse.
Extra: Inspect per-query recall when the worst cases matter.

---

Q: [Ch05 / When to Approximate] Exact search already meets the latency and memory budgets. Should you add ANN?
A: No. Keep exact search.
Extra: ANN trades possible lost neighbors for less work, which buys nothing you need here.

---

Q: [Ch05 / Filtering] Allowed documents are 1% of a corpus and are spread independently of query similarity. You take the top 10, then apply the filter. About how many results survive on average?
A: About 0.1, so most queries get nothing.
Extra: Apply tenant and ACL limits before or during candidate selection so forbidden vectors do not use up places.

---

Q: [Ch05 / k-Means] Why should the total squared distance never rise from one k-means step to the next?
A: Reassigning picks the nearest centroid for each vector, and moving a centroid to the mean minimizes squared distance within its list.
Extra: A rise beyond rounding error points to a bug.

---

Q: [Ch05 / k-Means] k-means has stopped changing, but the clustering is poor. What should you try?
A: Run it from more starting centroids and keep the run with the lowest total squared distance.
Extra: Stability shows only a local optimum, not the best possible partition.

---

Q: [Ch05 / Cosine k-Means] When clustering by cosine, why normalize the centroids again after averaging unit vectors?
A: Their mean usually has length below 1.
Extra: With unnormalized centroids, distance or dot-product comparisons also depend on centroid length, not only direction.

---

Q: [Ch05 / IVF Persistence] An IVF keyed by integer cell IDs works in memory but cannot find list 3 after a JSON reload. Why?
A: JSON object keys are strings, so the key came back as "3".
Extra: Convert the keys back to integers when loading.

---

Q: [Ch05 / Cell-Boundary Miss] Why can IVF with nprobe = 1 miss a query's true nearest vector even when it probes the nearest centroid?
A: That vector may be filed under a neighboring centroid, just across the cell boundary.
Extra: The nearest centroid does not necessarily own the nearest vector.

---

Q: [Ch05 / IVF Cost] An IVF has 1M vectors, nlist = 1,000 and evenly filled lists. How many comparisons does a query with nprobe = 10 make?
A: 1,000 centroid comparisons + 10 × 1,000 vectors = 11,000.
Extra: Uneven or heavily probed lists raise the real cost.

---

Q: [Ch05 / nprobe Boundary] Raising nprobe never lowers index recall with exact scoring. Why is that not guaranteed with PQ scoring alone?
A: Newly probed vectors with flattering approximate scores can push a true neighbor out of the top-k.
Extra: A larger candidate pool helps only if the scoring keeps the true neighbors ranked high enough.

---

Q: [Ch05 / PQ Codes] What does one byte in a product-quantization code represent?
A: The ID of the nearest codebook entry for that slice.
Extra: It is a lookup label, not a measured value or a retained dimension.

---

Q: [Ch05 / PQ Codebooks] Why can PQ describe a huge number of different vectors while storing few codebook entries?
A: Each slice chooses its entry independently, so the choices multiply across slices.
Extra: With 96 slices of 256 entries, 96 × 256 stored entries allow 256^96 combinations.

---

Q: [Ch05 / PQ Memory] A 1,024-dimensional float32 vector becomes 64 one-byte codes. What is the per-vector compression ratio?
A: 4,096 bytes / 64 bytes = 64×.
Extra: This excludes codebooks, IDs and any full vectors kept for rescoring.

---

Q: [Ch05 / PQ Scoring] Why can PQ add per-slice table entries for squared distance but not for plain distance?
A: Squared distance is a sum over coordinates, so it splits into slice sums. The square root does not split that way.
Extra: Ranking by squared distance gives the same order as ranking by distance.

---

Q: [Ch05 / Residual IVF-PQ] With residual codes and L2 distance, why can't one cell's lookup table score another cell's codes?
A: The table is built from q − c, and each cell has a different centroid c.
Extra: The stored codes describe offsets from their own cell's centroid.

---

Q: [Ch05 / Rescoring] A true neighbor was PQ-scored but ranked below the shortlist size R. Why can't exact rescoring recover it?
A: Rescoring sees only the shortlisted candidates.
Extra: Raise R or refine the code. Rescoring can reorder or cut the list, never enlarge it.

---

Q: [Ch05 / Rescoring] Why can't exact rescoring improve recall@k when R = k?
A: It reorders the same k results without bringing in new ones.
Extra: Set R above k to give rescoring candidates to promote.

---

Q: [Ch05 / Miss Diagnosis] In IVF-PQ, a true neighbor's cell was never probed. Do you raise R or nprobe?
A: Raise nprobe.
Extra: R widens the shortlist only among vectors that were actually scored.

---

Q: [Ch05 / Miss Diagnosis] Exact flat search also misses the gold chunk. Where should you investigate?
A: Outside the ANN index: chunking, the embedding, lexical retrieval, and whether the chunk was ingested and permitted.
Extra: Tuning ef or nprobe only moves ANN closer to exact dense search.

---

Q: [Ch05 / Graph Search] Why might beam search need to expand a node that is farther from the query than the current best?
A: It may be the only route to a closer node.
Extra: Greedy movement that accepts only improvements can stop at a local dead end.

---

Q: [Ch05 / Beam Trimming] When new neighbors are found, why add and sort them before trimming the beam to ef?
A: Trimming first could discard a newcomer that is closer than nodes already in the beam.
Extra: The order is score, add, sort, trim.

---

Q: [Ch05 / Beam Stopping] When does beam search on a neighbor graph stop?
A: When every node currently in the beam has been expanded.
Extra: Unvisited nodes may still exist, so stopping does not prove the result is exact.

---

Q: [Ch05 / Graph Diagnosis] Flat search finds a neighbor, and raising ef many times never makes graph search find it. What should you suspect?
A: A missing or unreachable path, though ef may still be too small.
Extra: Check links, the entry point and filtering.

---

Q: [Ch05 / HNSW Layers] Why do HNSW's sparse upper layers speed up navigation?
A: Their nodes are farther apart, so links can make longer jumps toward the query's region.
Extra: The bottom layer holds all nodes and does the fine-grained search.

---

Q: [Ch05 / efConstruction vs efSearch] You need better recall now and cannot rebuild the HNSW index. Which do you raise, efConstruction or efSearch?
A: efSearch.
Extra: efSearch widens each query's search. efConstruction affects how links are chosen during building.

---

Q: [Ch05 / HNSW M] What is the main cost trade-off of raising M when building an HNSW index?
A: More memory for links, in exchange for usually better recall.
Extra: efSearch, by contrast, trades query latency for recall.

---

Q: [Ch05 / Tombstones] A deleted document's vector has been tombstoned. Why is that not enough to claim the data is erased?
A: It is only marked dead and remains stored until cleanup.
Extra: Each index and copy may reach cleanup at a different time.

---

Q: [Ch05 / Permission Changes] Why can a content-hash sync miss the revocation of a user's access to a document?
A: The content is unchanged, so the hash is unchanged.
Extra: Propagate permission changes separately and check the source of truth at query time, since indexes can lag.

---

Q: [Ch05 / Compaction vs Rebuild] After the data drifts, why might compaction fail to restore IVF-PQ recall?
A: Compaction removes dead entries but keeps the old centroids and codebooks.
Extra: A rebuild relearns those structures from live data.

---

Q: [Ch05 / Graph Deletes] Why can physically erasing HNSW nodes without link repair hurt retrieval of live documents?
A: Some live nodes may have been reachable only through the erased ones.
Extra: A stored vector is useless to graph search if no path leads to it.

---

Q: [Ch05 / Recall Plateau] IVF-PQ recall stops improving as nprobe rises toward nlist. What is the likely cause?
A: PQ code error is misranking candidates.
Extra: Try rescoring a larger shortlist with full vectors or using more code bytes.

---

Q: [Ch05 / Narrow Filters] Why can a narrow tenant filter lower recall on a shared HNSW graph even when forbidden results are excluded during search?
A: The search encounters few permitted candidates before it stops.
Extra: Widen the search, or use flat search over the allowed IDs.

---

Q: [Ch05 / Choosing a Setting] The floor is recall 0.95 and the p95 limit is 20 ms. A sweep gives nprobe 4: 0.91 at 5 ms; nprobe 8: 0.96 at 9 ms; nprobe 32: 0.99 at 31 ms. Which setting passes?
A: nprobe = 8.
Extra: It is the only tested setting that meets both limits, assuming it also fits the memory budget.

---

Q: [Ch05 / Re-Sweeping] You switch to a new encoder but keep the same corpus and hardware. Why must you sweep the index settings again?
A: The vectors' geometry changes, so earlier recall and latency results may no longer hold.
Extra: Also sweep again after material changes in corpus, filters or churn.
