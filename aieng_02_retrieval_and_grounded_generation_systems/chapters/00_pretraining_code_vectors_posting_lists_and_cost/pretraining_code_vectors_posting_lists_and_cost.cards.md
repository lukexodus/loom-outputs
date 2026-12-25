---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Accumulators] A `largest` function starts its accumulator at `0`. What kind of input exposes the bug?
A: A nonempty list of only negative numbers, because it wrongly returns `0`.
Extra: Start from the first item so the candidate always comes from the data. An empty list then needs separate handling.

---

Q: [Ch00 / Loop Invariants] Halfway through a correct summing loop, what should the accumulator equal?
A: The sum of exactly the items processed so far.
Extra: If this holds after every pass, the value is the full total when the loop finishes.

---

Q: [Ch00 / Return Placement] A counting function returns at most `1`, even with many matches. The `return` sits inside the `if` inside the loop. Why?
A: The first match reaches `return`, which ends the function before later items are checked.
Extra: To count every match, place `return` after the loop.

---

Q: [Ch00 / Print vs Return] A function displays the right total, but `assert total_words(docs) == 12` fails. What is a likely cause?
A: It uses `print` where it needs `return`, so the caller receives `None`.
Extra: Seeing a value on screen does not hand it to the program.

---

Q: [Ch00 / Records by ID] Why can loading two records with the same ID into a dictionary lose data without any error?
A: Assigning to an existing key replaces its value.
Extra: Check `id in records` before assigning if IDs must be unique.

---

Q: [Ch00 / Score Accumulation] Why use `scores.get(doc_id, 0) + points` instead of `scores[doc_id] + points`?
A: A document's first contribution has no existing key, so `.get` supplies a starting value of `0`.
Extra: It is the running-total pattern, with one total per document.

---

Q: [Ch00 / Permission Order] A search takes the top 3 and then removes forbidden documents. Why can the user receive fewer than 3 results even when enough permitted ones exist?
A: Forbidden documents used up top-3 places, and the permitted documents below them were already cut.
Extra: Filter by permission before scoring and ranking, which also limits where restricted records travel.

---

Q: [Ch00 / Deterministic Top-k] Two documents tie on score, and reordering the input file changes which one is returned. What should the sort key add?
A: A unique, stable tie-breaker such as the document ID: `(-score, doc_id)`.
Extra: Python's sort keeps tied items in their input order.

---

Q: [Ch00 / Sigma vs Range] Which `range` call visits the same values of $i$ as $\sum_{i=1}^{4}$?
A: `range(1, 5)`
Extra: Sigma includes its top number, while `range` excludes its end.

---

Q: [Ch00 / Logarithms] What is $\log_{10}(N/n)$ when every one of the $N$ items is among the $n$ counted, and why?
A: `0`, because $N/n = 1$ and $10^0 = 1$.
Extra: With $0 < n < N$, the ratio exceeds 1 and the log is positive.

---

Q: [Ch00 / Log Growth] A number is multiplied by 1,000. Why does its base-10 log increase by exactly 3?
A: $1000 = 10^3$, so three is added to the exponent.
Extra: The increase depends on the base. In base 2 it is about 9.97.

---

Q: [Ch00 / Dot vs Cosine] For query $[1,0]$, compare documents $A=[10,10]$ and $B=[2,0]$. Which wins by dot product, and which by cosine?
A: $A$ wins by dot product (10 vs 2), and $B$ wins by cosine (1 vs about 0.71).
Extra: A larger dot product can come from greater length rather than a smaller angle.

---

Q: [Ch00 / Zero Vector] A zero vector has dot product `0` with a query. Why does this not mean they are at 90°?
A: The zero vector has no direction, so there is no angle between them.
Extra: Its cosine is undefined because the formula would divide by zero.

---

Q: [Ch00 / Cosine Scaling] A document vector is multiplied by 5. What happens to its dot product and cosine with the same nonzero query?
A: The dot product is multiplied by 5, and the cosine is unchanged.
Extra: Cosine divides out positive scale. A negative multiplier would flip its sign.

---

Q: [Ch00 / Cosine Boundary] Two vectors have cosine `1`. Does that show they came from the same text?
A: No. It shows only that the vectors point in the same direction.
Extra: They may differ in length, and cosine compares numbers without reading any text.

---

Q: [Ch00 / Unit Vectors] Why do larger dot products mean smaller distances when all vectors have length 1?
A: $\lVert a-b\rVert^2 = 2 - 2(a \cdot b)$, so distance falls as the dot product rises.
Extra: The dot product also equals cosine here, so all three give the same ranking.

---

Q: [Ch00 / Normalization Risk] When can L2-normalizing document vectors damage a ranking?
A: When the vectors were built so that their length should affect the score.
Extra: Normalization discards length, which can change the winner.

---

Q: [Ch00 / Inverted Index] Why can an index answer an exact-word query without rereading every document?
A: It already maps each term to the IDs of the documents containing it.
Extra: The tokenizing work is done when the index is built, so it pays off across many searches.

---

Q: [Ch00 / Tokenizer Consistency] The index was built with lowercased tokens, but queries are not lowercased. What happens to a search for `Python`?
A: It misses the indexed term `python`.
Extra: Documents and queries must go through the same tokenization rules.

---

Q: [Ch00 / Posting-List Merge] During an AND merge, the two current IDs are `7` and `12`. Which pointer advances, and why is that safe?
A: The pointer at `7`, because the other sorted list has already passed `7` and cannot contain it later.
Extra: This relies on both lists being sorted.

---

Q: [Ch00 / AND vs OR] One posting list runs out during a merge. Why do AND and OR treat the other list's remaining IDs differently?
A: AND can stop because no further ID can be in both, while OR must include the leftovers.
Extra: A document needs only one of the terms to satisfy OR.

---

Q: [Ch00 / Empty Results] An exact-word search returns nothing. Why does that not show the collection lacks relevant documents?
A: A relevant document may use different words from the query.
Extra: The result reports token matches, not meaning.

---

Q: [Ch00 / Search Cost] You compare a query with every vector. Both the vector count $N$ and dimension $d$ double. How does the multiply-add count change?
A: It becomes 4 times as large.
Extra: Work is $N \times d$, so the two growth factors multiply.

---

Q: [Ch00 / Vector Memory] Estimate the raw memory for 100,000 float32 vectors of 768 dimensions.
A: About 307 MB ($100{,}000 \times 768 \times 4$ bytes).
Extra: This counts only the values. Python lists of floats can take about 8 times as much.

---

Q: [Ch00 / Top-k Cost] Why does lowering `k` from 10 to 3 leave the scoring work of a compare-everything search unchanged?
A: Every vector must still be scored to find which 3 are best.
Extra: `k` changes what is kept, not what is compared.

---

Q: [Ch00 / Mean vs p50] Nine requests take 10 ms and one takes 1,000 ms. Why is the mean (109 ms) misleading as a typical latency compared with p50 (10 ms)?
A: One slow request pulls the mean far above what nearly every request experienced.
Extra: p50 hides the slow request's size, so also check a high percentile or the maximum.

---

Q: [Ch00 / Percentiles] With 10 latency samples, why is nearest-rank p95 equal to the maximum?
A: The position is $0.95 \times 10 = 9.5$, which rounds up to 10.
Extra: In larger samples, many requests can be far slower than p95.

---

Q: [Ch00 / Staleness Chain] An index rebuilds from the source every 10 minutes, and a cache keeps index results for 5 minutes. Ignoring processing time, how old can a served value's change be before it is guaranteed visible?
A: Up to 15 minutes.
Extra: The cache can save an old result just before the rebuild, so the delays add.

---

Q: [Ch00 / Timeouts] A request to add 5 to a balance times out. Why is resending it immediately unsafe?
A: The first request may have succeeded or still be running, so the balance could increase twice.
Extra: A timeout leaves the outcome unknown. Make repeats safe, for example with a request ID the server deduplicates.

---

Q: [Ch00 / Source vs Copy] You corrected a fact in the source file, but the system still answers with the old one. What should you trace?
A: Which derived copy the request read, and when that copy was made.
Extra: Indexes, caches, and stored embeddings do not change just because the source did.

---

Q: [Ch00 / Context Window] A model's shared window is 8,000 tokens and your prompt uses 7,500. What is the most output that fits?
A: 500 tokens.
Extra: A separate output limit may make the usable amount smaller.

---

Q: [Ch00 / Model Access] Your program has read a file into a variable. Why can the generator still not use its contents?
A: The model receives only what is included in the request sent to it.
Extra: Putting the text in the prompt makes it available but does not guarantee correct use.

---

Q: [Ch00 / Generator vs Encoder] You need numbers for comparing documents, not new text. Which black box do you call, and what comes back?
A: An encoder, which returns a fixed-length vector.
Extra: A generator instead produces text by repeatedly predicting next-token probabilities.

---

Q: [Ch00 / Silent Truncation] Why might a fact near the end of a long document have no influence on its embedding, even though the call succeeded?
A: The encoder may have silently cut off text beyond its input limit.
Extra: Check token counts and split long text before encoding.

---

Q: [Ch00 / Embedding Privacy] Why should embeddings of private documents be protected like sensitive data?
A: They can reveal a great deal about the source text.
Extra: An embedding is not encryption, even though it may not preserve every character.
