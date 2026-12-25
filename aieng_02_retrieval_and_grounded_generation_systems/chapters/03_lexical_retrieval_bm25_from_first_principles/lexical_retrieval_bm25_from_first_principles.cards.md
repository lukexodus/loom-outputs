---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch03]
status: draft
---

Q: [Analyzers / Over- vs Under-processing] Unrelated chunks keep matching a query for an error code. Is the analyzer more likely cutting too much or cleaning too little?
A: Cutting too much, because shared fragments of the code create matches between unrelated chunks.
Extra: Cleaning too little usually causes the opposite failure, where attached punctuation or different case produces misses.

---

Q: [Analyzers / camelCase] The index holds `getUserById` only as `getuserbyid`. Why does the query `get user by id` miss it, and what index-time change fixes this?
A: None of the query terms was stored. Keep the whole identifier and also index its camelCase pieces, splitting before lowercasing.
Extra: Lowercasing first erases the capital letters that mark where to split.

---

Q: [Analyzers / Index-Query Drift] Why can changing only the query analyzer cause misses that raise no error?
A: Queries may now look up terms that were never stored, which returns empty or incomplete postings as a normal result.
Extra: One analyzer must serve indexing and querying, so an analyzer change requires reindexing.

---

Q: [Analyzers / Stemming Boundary] How can aggressive stemming create false matches in technical text?
A: It can collapse two distinct names into one term, making them indistinguishable to the index.
Extra: Test normalization rules against your real identifiers, including library defaults.

---

Q: [Analyzers / Security Boundary] Why must a tenant ID such as `acme-eu` be compared exactly and never analyzed as search text?
A: Splitting it could let it match tenant `acme` and expose restricted text.
Extra: Access-control values decide identity, where partial similarity must never count.

---

Q: [Index Statistics / tf vs df] A term appears 5 times in one chunk, once in another, and nowhere else. What is its df?
A: 2
Extra: df counts chunks containing the term, while the 5 and the 1 are per-chunk tf values.

---

Q: [Index Statistics / Debugging] An index reports df = 14 for a corpus with N = 10 chunks. What construction bug should you suspect first?
A: A chunk ID is appended once per token occurrence, and the posting list length is treated as df.
Extra: The invariant is $1 \le \text{df} \le N$, but passing it does not replace hand-counted tests.

---

Q: [Index Statistics / Chunk Length] A chunk's tokens are `retry retry timeout`. What is its dl, and why is it not 2?
A: dl = 3, because length counts every token occurrence, not distinct terms.
Extra: The tf values in a chunk must add up to its dl.

---

Q: [Index Statistics / Updates] Why is updating only the edited chunk's postings insufficient after an edit?
A: Corpus statistics such as df and average length may also change and must stay consistent with the postings.
Extra: Stale statistics can alter scores even for chunks that were not edited.

---

Q: [IDF / Why Rarity Matters] Why does a term found in few chunks get more weight than one found in nearly all of them?
A: A match on the rare term narrows the candidate set much more.
Extra: A frequent term may still matter to the topic, but it does little to separate chunks.

---

Q: [IDF / Why the Logarithm] Under $\log(N/df)$, how does the IDF gain from narrowing df 1000 → 100 compare with 100 → 10?
A: The gains are equal, because both narrow the set by a factor of 10.
Extra: The logarithm turns equal ratios into equal additions, so rare terms do not swamp the scale.

---

Q: [IDF / Plain vs Smoothed] A term occurs in every chunk. How do $\log(N/df)$ and $\ln\frac{N+1}{df+0.5}$ differ?
A: Plain IDF is exactly 0, while smoothed IDF is slightly above 0.
Extra: Since $df \le N$, the smoothed ratio is always greater than 1.

---

Q: [IDF / Tenant Isolation] Results are filtered by tenant, but df and N come from all tenants. What still crosses the boundary?
A: Other tenants' text still influences this tenant's scores through the shared statistics.
Extra: This can distort rankings and leak information, so compute statistics from the tenant's own current chunks.

---

Q: [TF Saturation / Intuition] In $tf/(tf+k_1)$, what does $k_1$ mean in terms of term counts, for $k_1 > 0$?
A: It is the count at which the value reaches half its maximum.
Extra: A larger $k_1$ levels off more slowly, so repetition counts for more.

---

Q: [TF Saturation / Boundary] What happens to term-frequency information when $k_1 = 0$?
A: It reduces to presence or absence, since every tf > 0 gives the value 1.
Extra: The length correction also drops out, because it only acts by scaling $k_1$.

---

Q: [TF Saturation / Application] With $k_1 = 1.2$ and no length correction, is 20 occurrences closer to 2 times or 20 times the value of one occurrence?
A: About 2 times (roughly 2.1).
Extra: The values are $20/21.2$ and $1/2.2$, and both sit below a ceiling of 1.

---

Q: [TF Saturation / Shrinking Gains vs Ceiling] Why is "each extra occurrence adds less" not enough to prove that a curve is bounded?
A: Gains can shrink while the total still grows without limit, as with a logarithm.
Extra: $tf/(tf+k_1)$ is bounded because it approaches 1.

---

Q: [Length Normalization / Why] Two chunks have the same tf for a term. Why should the much longer one usually score lower when $b > 0$?
A: More text gives more chances to contain the term, so the same count is weaker evidence.
Extra: The formula does this by raising the longer chunk's half-way count.

---

Q: [Length Normalization / Application] With $k_1 = 1.2$, $b = 0.75$, and a chunk twice the average length, what tf earns half the maximum?
A: 2.1
Extra: $1.2 \times (0.25 + 0.75 \times 2) = 2.1$, compared with 1.2 for an average-length chunk.

---

Q: [Length Normalization / b Boundary] What changes between $b = 0$ and $b = 1$?
A: $b = 0$ ignores chunk length, while $b = 1$ scales the half-way count fully by $dl/avgdl$.
Extra: A higher $b$ penalizes long chunks and also favors short ones more strongly.

---

Q: [Length Normalization / Ranking] For one term, chunk A has tf = 3 and chunk B has tf = 5. Can A score higher?
A: Yes, if $b > 0$ and A is sufficiently shorter than B. At equal length it cannot.
Extra: Saturation alone shrinks B's lead but never reverses it.

---

Q: [Length Normalization / Re-chunking] Why can re-chunking other documents change the score of an untouched chunk?
A: It can change avgdl, which changes the untouched chunk's relative length.
Extra: N and df may shift too, so compare retrieval results again after changing the chunker.

---

Q: [BM25 Build / Debugging] A multi-term query gives each chunk only the contribution of its last matching term. What is the likely bug?
A: The score is assigned with `=` where it should be accumulated with `+=`.
Extra: A BM25 score is the sum of contributions from distinct matching query terms.

---

Q: [BM25 Build / Testing] Why is a test that checks only result order too weak for a BM25 implementation?
A: A wrong formula can still produce the expected order.
Extra: Also assert score values calculated by hand, not values produced by the code under test.

---

Q: [BM25 Build / Permissions] Why must permission filtering happen before the top-k cut?
A: Forbidden chunks could otherwise occupy top-k places and push out permitted results.
Extra: In this design, a forbidden chunk never even enters the score table.

---

Q: [BM25 Build / Score Interpretation] Why can't one fixed BM25 score threshold reliably mean "relevant" across different queries?
A: Score scale depends on the query's terms and the index statistics.
Extra: Compare scores only within the same query and the same index.

---

Q: [Vocabulary Mismatch / Parameter Boundary] A gold chunk shares no analyzed term with the query. Why can't tuning $k_1$, $b$, or $k$ make BM25 match it?
A: It is on none of the query's posting lists, so it receives no term contribution.
Extra: It may still appear if empty result slots are filled with zero-score chunks, but that is tie-break luck.

---

Q: [Vocabulary Mismatch / Diagnosis] A gold chunk is missed even though its wording looks different from the query. What must you inspect before declaring zero overlap?
A: The analyzed query terms against the analyzed terms of the indexed text.
Extra: Also rule out chunking, permission, and analyzer-consistency faults before blaming vocabulary.

---

Q: [Vocabulary Mismatch / Overlap Boundary] A gold chunk shares one term with the query. Why might it still miss the top k?
A: Shared terms only make it scorable, and other chunks can score higher.
Extra: Zero overlap and low ranking are different failures that need different fixes.

---

Q: [Evaluation / Query-Type Slices] Why can good overall Recall@k hide a serious vocabulary-mismatch problem?
A: Strong results on exact-wording queries can average away poor results on paraphrased ones.
Extra: Label queries by wording type and report Recall@k for each slice.

---

Q: [Lexical Retrieval / Transfer] Users search a support corpus for exact codes such as `E-4012`. Why keep lexical search even if another retriever handles paraphrases?
A: Lexical search can match the exact code as a distinctive term.
Extra: This depends on an analyzer that keeps the whole identifier intact.
