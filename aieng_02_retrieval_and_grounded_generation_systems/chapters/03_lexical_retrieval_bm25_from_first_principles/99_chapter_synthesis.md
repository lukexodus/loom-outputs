## Chapter 3 Synthesis: Lexical Retrieval: BM25 from First Principles

[Unverified] This applies to the whole sheet: I built it from your unit anchors and my knowledge of BM25, without checking outside sources or running code. [Inference] The links drawn between units are my synthesis, and the practice scenarios and data are invented.

### Cross-Unit Mental Model Map

**Words you need first**

- A **chunk** is a small piece of a document, and a **term** is one unit of text that the search can match.
- A **posting list** records which chunks contain a term. **Top-k** means the k highest-scoring results.
- A **tenant** is one customer whose data must stay separate. A **gold chunk** is the chunk that should be found.

**Start with one example.** For the query `E-4012 payment`, turn the query into terms, find the chunks holding those terms, give rare terms more weight, adjust for repetition and length, then add up.

```mermaid
flowchart TD
    C["Tenant's current chunks"] --> A["One shared analyzer"]
    Q["Query"] --> A
    A -->|"chunk terms"| I["Index: postings and statistics"]
    A -->|"query terms"| L["Look up each distinct query term"]
    I --> L
    L -->|"no shared term"| M["No score: vocabulary or analyzer miss"]
    L -->|"shared term"| P["Keep only permitted chunks"]
    I -->|"N and df"| IDF["IDF: rarity weight"]
    I -->|"tf"| S["Saturation: repeats add less"]
    I -->|"dl and avgdl"| H["Half-way count, set by k1 and b"]
    H --> S
    P --> X["Per term: IDF times saturation"]
    IDF --> X
    S --> X
    X --> SUM["Add contributions per chunk"]
    SUM --> K["Sort and cut to top-k"]
```

The formula used in this chapter, built from those pieces, is:

$$
\text{score} = \sum_{\text{distinct query terms}} \ln\frac{N+1}{df+0.5} \times \frac{tf}{tf + k_1(1-b+b\cdot dl/avgdl)}
$$

Here $N$ is the number of chunks, $df$ the number containing the term, $tf$ the term's count in this chunk, $dl$ the chunk's length and $avgdl$ the average length. $k_1$ and $b$ are settings you choose.

### Side-by-Side Discrimination Table

| Confusable pair | Use or ask A when | Use or ask B when | Failure if mixed up |
| --- | --- | --- | --- |
| **A: tf** vs **B: df** | How often is the term in *this* chunk? | How *many chunks* contain it? | Counting total occurrences as df gives the wrong rarity weight. |
| **A: dl** vs **B: distinct-term count** | You need chunk length, repeats included. | You are only listing which terms appear. | Using B as length distorts length correction. |
| **A: IDF** vs **B: saturation** | Weighing how rare a term is across chunks. | Weighing repeats inside one chunk. | Common words or repetition get the wrong influence. |
| **A: $k_1$** vs **B: $b$** | Changing how fast repeats level off. | Changing how strongly length matters. | You tune a setting that does not target your problem. |
| **A: keep identifier whole** vs **B: also index its pieces** | Exact codes matter. | People also search by parts of a code. | Without the whole code, you get false matches. Without pieces, partial queries miss. |
| **A: analyzer miss** vs **B: vocabulary mismatch** | The same word was turned into different terms. | Different words express the same meaning. | Changing analyzer rules will not, in general, connect true paraphrases. |
| **A: permission filter** vs **B: tenant-scoped statistics** | Controlling which chunks can be returned. | Controlling which chunks shape the scores. | A alone still lets other tenants' text affect ranking. You need both. |

### Interleaved Practice Set

Try each one on paper before opening its answer.

> [!question] Problem 1: Score it by hand  
> A tenant has three chunks:
>
> - c1: `Error E-4012: payment gateway timeout.`
> - c2: `Retry the payment. Payment retries are safe.`
> - c3: `Gateway setup guide.`
>
> The analyzer lowercases, removes surrounding punctuation, keeps `e-4012` whole and does no stemming (cutting words down to a shared root). The query is `E-4012 payment`, with $k_1 = 1.2$ and $b = 0.75$. All chunks are permitted.
>
> Which chunks get a score, what are the scores, and in what order?

> [!check]- Answer & Why  
> **1. Count.** The lengths are 5, 7 and 3, so $N = 3$ and $avgdl = 15/3 = 5$.
>
> **2. Rarity.** `e-4012` is in one chunk, and `payment` is in two (c2's repeat does not raise df).
>
> - IDF(`e-4012`) $= \ln(4/1.5) \approx 0.981$
> - IDF(`payment`) $= \ln(4/2.5) \approx 0.470$
>
> **3. c1.** Its length is average, so the half-way count is 1.2. Each term has $tf = 1$.  
> Score $= (0.981 + 0.470) \times 1/2.2 \approx 0.659$
>
> **4. c2.** $dl/avgdl = 1.4$, so the half-way count is $1.2 \times (0.25 + 0.75 \times 1.4) = 1.56$. Here $tf = 2$ for `payment`.  
> Score $= 0.470 \times 2/3.56 \approx 0.264$
>
> **5. c3** has neither query term, so it gets no score.
>
> **Order:** c1, then c2. c1 matches the rare code, and c2's repetition cannot make up for lacking it.

> [!question] Problem 2: Three misses, which cause?  
> For each case, say why it happens and whether changing $k_1$ or $b$ could make the gold chunk findable.
>
> - **A.** Query `cancel my membership`. Gold: `To end your subscription, visit Billing.`
> - **B.** Query `ERR-77`. The index stored `err-77` whole, but a new release splits queries into `err` and `77`. No chunk stored either piece.
> - **C.** Query `get user by id`. Gold mentions only `getUserById`, which was indexed as `getuserbyid`.

> [!check]- Answer & Why  
> In all three, the query and gold chunk share **no term after analysis**. The gold chunk gets no score, so $k_1$ and $b$ cannot help.
>
> - **A is vocabulary mismatch.** The meanings are close but the words differ. It needs a different remedy, such as a synonym list or a retriever that compares meaning.
> - **B is analyzer drift.** The index and query rules differ. Restore one shared analyzer, and rebuild the index if its rules change.
> - **C is an identifier-splitting gap.** Split at capital letters *before* lowercasing, keep the whole identifier, and add the pieces at index time. Then rebuild.
>
> A useful habit is to print the analyzed query terms and gold-chunk terms side by side.

> [!question] Problem 3: Who wins?  
> A one-word query matches two chunks. $avgdl = 100$ and $k_1 = 1.2$.
>
> - X: $tf = 1$, $dl = 50$
> - Y: $tf = 3$, $dl = 200$
>
> Which ranks first at $b = 0$, at $b = 0.75$ and at $b = 1$? Why can you ignore IDF?

> [!check]- Answer & Why  
> Both chunks get the same positive IDF for the same term, so it cannot change their order. Compare only the saturation values.
>
| $b$ | X | Y | Winner |
| --- | --- | --- | --- |
| 0 | $1/2.2 \approx 0.455$ | $3/4.2 \approx 0.714$ | Y |
| 0.75 | $1/1.75 \approx 0.571$ | $3/5.1 \approx 0.588$ | Y, narrowly |
| 1 | $1/1.6 = 0.625$ | $3/5.4 \approx 0.556$ | X |
>
> A larger $b$ rewards the short chunk and penalizes the long one. The table shows what the formula does, not which chunk is truly more relevant. To choose $b$, test on queries with known gold chunks.

> [!question] Problem 4: Find the bugs  
> Here `postings[term]` is a dictionary of `{chunk_id: tf}`, and all statistics are already limited to one tenant. Find four ranking or permission bugs.
>
> 
>
```python
scores = {}
for term in analyze(query):
    plist = postings.get(term, {})
    df = sum(plist.values())
    idf = math.log((N + 1) / (df + 0.5))
    for chunk_id, tf in plist.items():
        half = k1 * (1 - b + b * dl[chunk_id] / avgdl)
        scores[chunk_id] = idf * tf / (tf + half)
ranked = sorted(scores, key=scores.get, reverse=True)[:k]
return [c for c in ranked if c in allowed]
```

> [!check]- Answer & Why
>
> 1. **Repeated query terms are processed again.** Use `set(analyze(query))`. With `=` this is hidden, but after fixing bug 3 a repeated term would count twice.
> 2. **df is total occurrences.** Use `len(plist)`. The wrong value can even make IDF negative.
> 3. **`=` overwrites earlier terms.** Add to the running total.
> 4. **Permission filtering happens after the cut.** Forbidden chunks can take up top-k places, leaving too few results.
>
> 
>
```python
scores = {}
for term in set(analyze(query)):
    plist = postings.get(term, {})
    df = len(plist)
    idf = math.log((N + 1) / (df + 0.5))
    for chunk_id, tf in plist.items():
        if chunk_id not in allowed:
            continue
        half = k1 * (1 - b + b * dl[chunk_id] / avgdl)
        part = idf * tf / (tf + half)
        scores[chunk_id] = scores.get(chunk_id, 0.0) + part
return sorted(scores, key=scores.get, reverse=True)[:k]
```

### Novel Transfer Challenge

One new term: **Recall@k** is the share of gold chunks that appear in the top k results. A **query-type slice** measures it separately for one kind of query.

> [!question] The factory maintenance search  
> Two factories, A and B, share one search index. Results are filtered by factory before top-k. Technicians report four things:
>
> 1. Factory A's scores changed after factory B uploaded many pump manuals.
> 2. A search for `PUMP-7B` also returns notes about `PUMP-7A`. The analyzer splits at hyphens and keeps only the pieces.
> 3. After new documents were added using much larger chunks, some old, unchanged notes now score differently.
> 4. A search for `PUMP-7B leaking` never finds the note `Unit seven-bee has a dripping seal.`
>
> For each, name the cause and say whether it is a defect. Then decide what to fix first and how you would check the fixes.

> [!check]- Answer & Why  
> **1. Shared statistics: a defect.** B's text changes counts such as $N$, $df$ and $avgdl$ that are used to score A's chunks. Filtering results does not stop this. Keep statistics separate for each factory.
>
> **2. Identifier splitting: a defect.** Both codes produce the term `pump`, so 7A notes can match. Keep `pump-7b` whole, optionally index its pieces too, use the same analyzer rules for queries, and rebuild. If you index pieces but query only the whole code, 7A will not match on `pump-7b`.
>
> **3. Changed average length: expected BM25 behavior.** Larger new chunks raise $avgdl$, which changes the length adjustment of old chunks. A changed $N$ or $df$ can also move scores. Check ranking quality, not whether raw scores stayed the same.
>
> **4. Vocabulary mismatch: a limit of lexical (word-matching) search.** After analysis, the note shares no term with the query. Changing $k_1$, $b$ or $k$ will not give it a score. A maintained list of equipment nicknames and synonyms, or meaning-based retrieval, could help.
>
> **What first:** [Inference] I would fix item 1 first because it crosses a tenant boundary, then item 2 because wrong-equipment notes could mislead a repair, then item 4.
>
> **How to check:**
>
> - Add chunks to B only, and confirm A's scores stay exactly the same.
> - Calculate a tiny example by hand, and compare both the scores and the order with your code.
> - Confirm that a `PUMP-7B` query gives a 7A-only note no match on the code.
> - Measure Recall@k separately for exact-code queries and nickname or paraphrase queries, so a gain in one cannot hide a loss in the other.

**Ready to move on?** Explain aloud why a rare term, a repeated term and a long chunk each change a score. Then apply that explanation to one new pair of chunks of your own.
