---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / How Encoders Learn Closeness] Why do paraphrases tend to land close together under a trained encoder?
A: Training pulled together matching pairs with varied wordings, so the encoder learned to tolerate rewording.
Extra: This is a learned tendency, so test it on your own domain's wording.

---

Q: [Ch4 / How Encoders Learn Closeness] Why might two texts differing only in an error code stay close, even after much training?
A: If the training non-matches differed in topic, topic alone separated them and the code was never needed.
Extra: A distinction that no training comparison depended on is not reliably rewarded.

---

Q: [Ch4 / How Encoders Learn Closeness] What kind of training non-match creates pressure to separate near-identical texts?
A: A look-alike non-match, where the small difference changes whether the pair counts as a match.
Extra: This creates pressure to separate them, not a guarantee for every unseen detail.

---

Q: [Ch4 / Vector Dimensions] All query and chunk vectors are rotated by the same rotation. What happens to the retrieval ranking?
A: Nothing. Coordinates change, but dot products and cosine scores stay the same.
Extra: This is why individual dimensions need not be readable features.

---

Q: [Ch4 / Score Interpretation] You tuned a 0.8 similarity cutoff on encoder A. Why not reuse it on encoder B?
A: Each encoder has its own score distribution, so 0.8 can mean something different under B.
Extra: Read a score against other scores from the same encoder, and recalibrate after a model change.

---

Q: [Ch4 / Encoding Setup] Two embedding models both output vectors of the same size. Why can't one encode queries against the other's table?
A: Equal size does not mean a shared vector space.
Extra: The search may run without errors while the scores are meaningless. A publisher-documented shared space is the exception.

---

Q: [Ch4 / Encoding Setup] You change only the passage prefix for new documents. What must happen to the existing table?
A: Rebuild the whole table under the new setup.
Extra: Mixed setups make scores across rows unreliable to compare.

---

Q: [Ch4 / Token Limits] An embedding call returns a vector with no error. What can you still not conclude?
A: That the encoder read the whole input.
Extra: Some pipelines truncate silently, so count tokens against the limit before encoding.

---

Q: [Ch4 / Token Limits] A chunk exceeds the encoder's limit. Why is re-chunking safer than cutting it to fit?
A: Cutting can remove the very evidence you need to retrieve.
Extra: A rejected chunk is visible on a list, but it stays missing until someone re-chunks it.

---

Q: [Ch4 / Ingestion Debugging] A good passage exists in the source but is never retrieved. Before tuning the retriever, what two properties of its indexing should you verify?
A: It has a row in the table, and its relevant text was within what the encoder read.
Extra: No ranking method can recover text that was never encoded.

---

Q: [Ch4 / Row Alignment] The chunk ID list is re-sorted but the vector matrix is not. What goes wrong?
A: Scores get attached to the wrong chunks.
Extra: Row, ID, and access entry at one position must describe the same chunk.

---

Q: [Ch4 / Exact Search] What does "exact" promise in exact nearest-neighbor search?
A: No allowed vector is skipped, so the ranking is correct for those scores.
Extra: It does not promise relevance, because the encoder can rank the wrong chunk highest.

---

Q: [Ch4 / Exact Search] Why apply permission filtering before top-k rather than after it?
A: Post-filtering can remove top results and leave fewer than k, while lower-ranked allowed chunks are never returned.
Extra: The stricter invariant here is that a forbidden row is never scored at all.

---

Q: [Ch4 / Exact Search] A query about a topic absent from the corpus still returns k results. Why?
A: Top-k returns the nearest allowed rows whether or not any of them is relevant.
Extra: With at least k allowed rows, a full list is no evidence that an answer exists.

---

Q: [Ch4 / Exact Search] A Python dot product uses `zip` on a query and a stored vector of different lengths. What is the danger?
A: Plain `zip` stops at the shorter vector and returns a score instead of failing.
Extra: Check lengths explicitly or use `zip(..., strict=True)` (Python 3.10+).

---

Q: [Ch4 / Failure Diagnosis] A wrong answer appears. What retrieval measurement should you take before blaming any stage?
A: The gold chunk's rank for that query.
Extra: A rank inside the context cutoff points downstream, while a low or missing rank points to retrieval or earlier.

---

Q: [Ch4 / Failure Diagnosis] Flat search over all allowed rows still misses the gold chunk. Why won't changing the vector index fix it?
A: Exact search already skips no allowed vector, so the cause lies elsewhere.
Extra: Check chunking, permissions, truncation, and the encoder.

---

Q: [Ch4 / Dense Misses] Why can an encoder retrieve the manual for the wrong product model?
A: Its vector can capture the kind of thing (a product manual) better than which specific one.
Extra: The risk matters when near-twins exist and the query depends on the identifier.

---

Q: [Ch4 / Negation] "Refunds are allowed" and "Refunds are not allowed" score very close. What wrong inference must you avoid?
A: That high similarity means the two statements agree.
Extra: Similarity can reflect shared subject matter while barely registering the "not".

---

Q: [Ch4 / Grounded Generation] How can an answer be grounded in retrieved text and still be wrong?
A: Retrieval supplied a near-twin with the wrong detail, and the answer faithfully followed it.
Extra: Faithfulness to the evidence does not show it was the right evidence for the question.

---

Q: [Ch4 / Minimal-Pair Probe] You want to test whether your encoder registers "30 days" versus "90 days". How should the two passages differ?
A: Only in that number, so that just the target satisfies the query.
Extra: Any other difference gives the encoder a second clue and confounds the test.

---

Q: [Ch4 / Minimal-Pair Probe] The 30-day passage wins the 30-day query. Why must you also run the 90-day query?
A: The encoder may simply prefer the 30-day passage whatever the query says.
Extra: Passing means the correct passage wins in both directions.

---

Q: [Ch4 / Probe Margin] A minimal-pair probe gives target 0.71 and foil 0.74. What is the margin, and what does it mean?
A: −0.03. The foil outranks the target.
Extra: Margin is target minus foil, so compare it in context and not by raw score height.

---

Q: [Ch4 / Lexical vs Explicit Checks] A query requires "price under 500". Why is adding BM25 not enough to enforce it?
A: BM25 matches terms and does not evaluate the numeric condition.
Extra: Use an explicit field check or filter on a reliably extracted price.

---

Q: [Ch4 / BM25 vs Dense] Which retriever would you expect to have the edge on a query naming a rare part number, and why?
A: BM25, because a shared rare term is a strong matching signal that dense vectors may blur.
Extra: This depends on tokenization preserving the identifier consistently, and should be measured.

---

Q: [Ch4 / BM25 vs Dense] A user describes a problem using none of the document's words. Which retriever has a way to reach it?
A: Dense, through learned closeness in meaning.
Extra: Plain BM25 without expansion needs overlapping terms.

---

Q: [Ch4 / Union Recall] Of 10 gold chunks, BM25 finds 6, dense finds 7, and 4 are found by both. What is union recall?
A: 9/10 = 0.9.
Extra: Add the two counts and subtract the overlap: 6 + 7 − 4 = 9.

---

Q: [Ch4 / Retriever-Exclusive Hits] Two retrievers have equal recall. What tells you whether combining them could add coverage?
A: Their retriever-exclusive hits: gold chunks only one of them placed in its top k.
Extra: Equal recall can hide either identical successes or completely different ones.

---

Q: [Ch4 / Union Recall] Union recall of two top-10 lists is 0.9. Why can't you report 0.9 as your system's recall@10?
A: The union can hold up to 20 candidates, and a final top-10 cut may drop gold chunks.
Extra: Union recall is a ceiling for reranking or fusing that candidate set.

---

Q: [Ch4 / Fair Comparison] BM25 + dense at top-10 each beats BM25 at top-10. What fairer comparison should precede crediting dense?
A: Compare the union with BM25 alone at a larger k, such as 20.
Extra: Part of the gain may come from simply inspecting more candidates.

---

Q: [Ch4 / Per-Query-Type Scoreboard] Recall on identifier queries is BM25 0.9, dense 0.5; on paraphrases, BM25 0.4, dense 0.8. Traffic shifts from 80% identifiers to 20%. What happens to the overall winner?
A: It flips from BM25 (0.80 vs 0.56) to dense (0.74 vs 0.50).
Extra: Report results per query type, because an overall average depends on the query mix.

---

Q: [Ch4 / Evaluation Validity] One retriever's run used permission filtering and the other's did not. Why is the head-to-head invalid?
A: The score gap mixes retriever quality with differences in which chunks were eligible.
Extra: Hold permissions, chunks, and query set equal, and re-measure when any of them changes.
