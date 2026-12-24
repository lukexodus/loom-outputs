## Chunking, Lexical Retrieval, and Retrieval Metrics

### Advance Organizer

**Goal.** By the end you can cut a document into pieces, score the pieces against a question by hand, and measure whether the right piece was found.

**Where this fits.** **Retrieval-augmented generation (RAG)** means searching a text collection first, then giving the found text to a language model. This unit covers the search step and how to grade it.

**Refreshers**

- **Metrics and scorers (ch09.it02):** a metric is a fixed rule that turns logged outputs into a number, and recall is the fraction of the things you should have found that you did find.
- **Tokenization (ch06.it01):** text must be split into units before a program can count it, and here the units are lowercase words split at spaces, not byte-pair tokens.
- **Logarithms (ch00.it04):** $\ln x$ is the power to which $e$ must be raised to give $x$, so $\ln 1 = 0$ and $\ln x$ grows slowly as $x$ grows.

**New words**

| Word | Meaning |
| --- | --- |
| **Query** | The search text |
| **Chunk** | One piece of a document, returned as a single search result |
| **Corpus** | The whole collection of chunks being searched |
| **Term** | One word unit used for matching |
| **Lexical retrieval** | Search that matches the terms themselves |
| **Gold label** | A human-checked record of which text answers a query |

**When this applies.** Use it when queries and documents share wording, such as error codes, names, function names, and legal or product terms.

```mermaid
flowchart LR
    D["Documents"] -->|"size and overlap"| C["Chunks"]
    C -->|"count terms"| S["Score each chunk"]
    Q["Query"] --> S
    S --> R["Ranked top k"]
    G["Gold answer spans"] --> M["recall@k and MRR"]
    R --> M
```

> [!question] Entry Prediction  
> Query: `pump error e42`
>
> - **c1:** `error e42 means the intake is blocked`
> - **c2:** `pump care clean the pump filter check the pump seal and pump hose`
> - **c3:** `the error log lists every pump restart`
>
> If you score each chunk by counting how many of its words appear in the query, which chunk wins? Is it the one you want?

> [!check]- Answer & Why  
> **c2 wins with 4 matches** (`pump` four times). c1 and c3 get 2 each. You want c1, the only chunk that explains E42.
>
> Counting fails for two reasons. It treats a common word (`pump`) as being as informative as a rare one (`e42`), and it rewards repetition without limit.

---

### Conceptual Why + Worked Example

#### Step 1: Count what you need

- $\text{tf}(t,d)$, **term frequency**: how many times term $t$ occurs in chunk $d$.
- $\text{df}(t)$, **document frequency**: how many chunks contain $t$ at least once.
- $N$: the number of chunks. Here $N=3$.

| Query term | tf in c1 | tf in c2 | tf in c3 | df |
| --- | --- | --- | --- | --- |
| pump | 0 | 4 | 1 | 2 |
| error | 1 | 0 | 1 | 2 |
| e42 | 1 | 0 | 0 | 1 |
| **chunk length (all words)** | **7** | **13** | **7** |  |

#### Step 2: TF-IDF, which gives rare terms more weight

A term found in every chunk cannot help you choose between chunks. **Inverse document frequency (IDF)** expresses this:

$$
\text{idf}(t)=\ln\frac{N}{\text{df}(t)}, \qquad \text{score}(d)=\sum_{t\in\text{query}}\text{tf}(t,d)\cdot\text{idf}(t)
$$

If $\text{df}=N$, then $\ln 1=0$ and the term counts for nothing. Here $\text{idf(pump)}=\text{idf(error)}=\ln 1.5=0.405$ and $\text{idf(e42)}=\ln 3=1.099$.

| Chunk | Calculation | TF-IDF |
| --- | --- | --- |
| c1 | 0.405 + 1.099 | **1.504** |
| c2 | 4 × 0.405 | **1.622** |
| c3 | 0.405 + 0.405 | **0.811** |

c2 *still* wins. IDF fixed the rarity problem, but four copies of `pump` still count four times.

#### Step 3: BM25, which limits repetition and adjusts for length

**BM25** is a refined version of TF-IDF. We use this common form:

$$
\text{score}(d)=\sum_{t\in\text{query}}\text{idf}(t)\cdot\frac{\text{tf}\,(k_1+1)}{\text{tf}+K_d},\qquad K_d=k_1\left(1-b+b\,\frac{|d|}{\text{avgdl}}\right)
$$

$$
\text{idf}(t)=\ln\left(1+\frac{N-\text{df}+0.5}{\text{df}+0.5}\right)
$$

- $|d|$ is the chunk length in words, and $\text{avgdl}$ is the average chunk length.
- $k_1$ (we use 1.2) controls how quickly repeated occurrences stop mattering.
- $b$ (we use 0.75) controls length adjustment: $0$ means none, $1$ means full.
- This IDF still favors rare terms and never goes negative.

**Why repetition saturates (levels off).** For an average-length chunk, $K_d=1.2$:

| tf | 1 | 2 | 4 | 20 | very large |
| --- | --- | --- | --- | --- | --- |
| repetition factor | 1.000 | 1.375 | 1.692 | 2.075 | approaches 2.2 |

The second occurrence adds much less than the first. **Why length matters:** a long chunk has more chances to contain any word, so a larger $K_d$ shrinks its factor.

#### Step 4: Compute

$\text{avgdl}=(7+13+7)/3=9$.

- **IDF:** pump and error give $\ln(1+1.5/2.5)=\ln 1.6=0.470$. e42 gives $\ln(1+2.5/1.5)=0.981$.
- **c1 and c3:** $K=1.2\,(0.25+0.75\cdot 7/9)=1.0$, so a term with tf = 1 has factor $2.2/2=1.1$.
- **c2:** $K=1.2\,(0.25+0.75\cdot 13/9)=1.6$, so tf = 4 has factor $8.8/5.6=1.571$.

| Chunk | Calculation | BM25 | Rank |
| --- | --- | --- | --- |
| c1 | 1.1 × (0.470 + 0.981) | **1.596** | 1 |
| c3 | 1.1 × (0.470 + 0.470) | **1.034** | 2 |
| c2 | 1.571 × 0.470 | **0.739** | 3 |

The chunk that explains E42 is now first. This shows how BM25 works on this example; it does not guarantee a correct top result in general.

#### Step 5: Grade the ranking with recall@k and MRR

- **recall@k:** of the relevant chunks, the fraction that appear in the top $k$. Average it over queries.
- **Reciprocal rank (RR):** $1/\text{rank}$ of the *first* relevant result, or 0 if none is returned.
- **Mean reciprocal rank (MRR):** the average RR over queries.

Three separate queries over a three-chunk corpus, with rankings chosen for illustration:

| Query | Relevant | Ranking | recall@1 | recall@2 | RR |
| --- | --- | --- | --- | --- | --- |
| q1 | {c1} | c1, c3, c2 | 1 | 1 | 1 |
| q2 | {c2} | c3, c2, c1 | 0 | 1 | 1/2 |
| q3 | {c1, c3} | c2, c1, c3 | 0 | 1/2 | 1/2 |
| **Mean** |  |  | **0.333** | **0.833** | **MRR = 0.667** |

The two metrics answer different questions. recall@k asks how much of the needed evidence arrived. MRR asks how near the top the first useful result was.

#### Step 6: Chunking, which decides what can be found

**Document chunking** cuts a document into windows of `size` words. Neighbors share `overlap` words, so each window starts `size − overlap` words after the previous one (the **stride**, as in convolution).

Take this 14-word document:

`error e42 means the intake is blocked flush the intake pipe with clean water`

The answer to "what is error e42?" is the **span** (unbroken run of words) from word 2 to word 7: `e42 means the intake is blocked`.

| size, overlap | Chunks (word numbers) | Whole span in one chunk? |
| --- | --- | --- |
| 4, 0 | 1–4, 5–8, 9–12, 13–14 | No |
| 4, 2 | 1–4, 3–6, 5–8, 7–10, 9–12, 11–14 | No |
| 6, 0 | 1–6, 7–12, 13–14 | No, `blocked` is cut off |
| 7, 0 | 1–7, 8–14 | Yes |
| 14, 0 | 1–14 | Yes, but there is nothing to choose between |

With size 4 and overlap 0, the query `error e42` finds words 1–4 and ranks them first. That chunk never says `blocked`. A label such as "any chunk mentioning e42" would record a false success.

**Rule:** label the *answer span in the source document*. Count a hit only if a retrieved chunk contains the whole span. These labels stay valid when you change chunk size.

**Guarantee:** a span of $m$ words is certain to fit inside some chunk, wherever it starts, when $m \le \text{overlap}+1$ (with overlap smaller than size). Longer spans may fit by lucky alignment, as with size 7 above.

#### Step 7: Run it

```python
import math
from collections import Counter

def terms(text):
    return text.lower().split()

def chunk(words, size, overlap):
    assert 0 <= overlap < size
    out = []
    for start in range(0, len(words), size - overlap):
        out.append(words[start:start + size])
        if start + size >= len(words):      # reached the end
            break
    return out

def bm25_scores(query, chunks, k1=1.2, b=0.75):
    docs = [Counter(terms(c)) for c in chunks]
    lengths = [sum(d.values()) for d in docs]
    N = len(docs)
    avgdl = sum(lengths) / N
    scores = [0.0] * N
    for t in dict.fromkeys(terms(query)):   # unique terms, fixed order
        df = sum(t in d for d in docs)
        idf = math.log(1 + (N - df + 0.5) / (df + 0.5))
        for i, d in enumerate(docs):
            K = k1 * (1 - b + b * lengths[i] / avgdl)
            scores[i] += idf * d[t] * (k1 + 1) / (d[t] + K)
    return scores

def rank(query, chunks):
    s = bm25_scores(query, chunks)
    order = sorted(range(len(chunks)), key=lambda i: (-s[i], i))  # fixed tie rule
    return [i for i in order if s[i] > 0]   # no match means not retrieved

def recall_at_k(ranked, relevant, k):
    return len(set(ranked[:k]) & set(relevant)) / len(relevant)

def reciprocal_rank(ranked, relevant):
    for position, item in enumerate(ranked, start=1):
        if item in relevant:
            return 1 / position
    return 0.0

C = ["error e42 means the intake is blocked",
     "pump care clean the pump filter check the pump seal and pump hose",
     "the error log lists every pump restart"]
assert rank("pump error e42", C) == [0, 2, 1]
assert abs(bm25_scores("pump error e42", C)[0] - 1.596) < 1e-3
assert recall_at_k([2, 1, 0], {1}, 2) == 1.0
assert reciprocal_rank([2, 1, 0], {1}) == 0.5
words = terms("error e42 means the intake is blocked flush the intake pipe with clean water")
assert len(chunk(words, 4, 0)) == 4 and len(chunk(words, 4, 2)) == 6
```

(Python indexes from 0, so c1 is index 0.)

The same scoring as tensor operations, with $N$ chunks and $Q$ query terms:

```python
import torch
tf = torch.tensor([[0,1,1],[4,0,0],[1,1,0]], dtype=torch.float64)  # (N, Q)
dl = torch.tensor([7,13,7], dtype=torch.float64)                   # (N,)
df = (tf > 0).sum(dim=0).to(tf.dtype)                              # (Q,)
idf = torch.log1p((tf.shape[0] - df + 0.5) / (df + 0.5))           # (Q,)
K = 1.2 * (0.25 + 0.75 * dl / dl.mean())                           # (N,)
scores = (idf * tf * 2.2 / (tf + K[:, None])).sum(dim=1)           # (N,)
expected = torch.tensor([1.5959, 0.7386, 1.0340], dtype=torch.float64)
assert torch.allclose(scores, expected, atol=1e-4)
```

`K[:, None]` has shape `(N, 1)`, so it broadcasts across the query terms.

---

### Faded Example

> [!question] Complete the blanks  
> Use c1, c2, c3 from the Entry Prediction with the query `pump seal`. The gold chunk is c2.
>
> 1. df(pump) = 2, so idf(pump) = 0.470. df(seal) = ___, so idf(seal) = ___.
> 2. c2 has $K=1.6$. The pump factor (tf = 4) is 1.571. The seal factor (tf = 1) is ___.
> 3. score(c2) = ___
> 4. score(c3) = ___ and score(c1) = ___
> 5. Returned ranking: ___. RR = ___.

> [!check]- Answer & Why
>
> 1. df(seal) = 1, so idf = $\ln(1+2.5/1.5)=0.981$. A rarer term gets a larger weight.
> 2. $2.2/(1+1.6)=0.846$. It is below 1 because c2 is longer than average.
> 3. $1.571(0.470)+0.846(0.981)=0.739+0.830=1.569$. One `seal` contributes more than four copies of `pump`.
> 4. c3 = $1.1\times0.470=0.517$. c1 = 0, since it has neither term.
> 5. c2, then c3. c1 is not returned. RR = 1 because the gold chunk is first.

---

### Boundary Conditions & Failure Modes

#### Paraphrase: the main limit

A **paraphrase** says the same thing in different words. For the query `pump clogged`, no chunk contains `clogged`. Only `pump` matches, so the result is c2 (0.739), then c3 (0.517). c1, which says the intake is `blocked`, scores **zero**. No setting of $k_1$ or $b$ can fix this, because there is no shared term to weigh.

The same happens with surface differences: `errors` does not match `error`, and `E-42` or `e42.` does not match `e42` under space splitting. Cleaning punctuation or trimming word endings (**stemming**) helps with these, but not with true synonyms. Apply the same processing to queries and chunks.

#### Misconception: "Keyword search is obsolete once embeddings exist"

**False.** Embedding-based search (next unit) represents text as learned lists of numbers and can connect different wordings. It does not replace exact matching:

- When a user needs `e42` and not `e43`, exact term matching separates them by construction. [Inference] A learned representation may treat such near-identical codes as similar.
- The BEIR benchmark study (Thakur et al., 2021) found BM25 a strong baseline that many learned retrievers of that time did not beat on unfamiliar domains.

Newer models may do better, so measure both on your own queries. BM25 needs no training and each score can be traced by hand.

#### Misconception: "Larger chunks are always better"

**False.** Larger chunks reduce split answers, but they have costs:

- **Mixed topics.** More unrelated chunks come to contain each query term, so IDF separates them less well.
- **Dilution.** A chunk much longer than average is penalized. At four times the average length, a single match has factor $2.2/4.9=0.45$, compared with $1.0$ at average length.
- **More irrelevant text** is passed on with every hit.
- **Degenerate end point.** With one chunk ($N=1$), any match gives recall@1 = 1, which says nothing about search quality.

The length penalty is *relative*. If every chunk grows equally, $\text{avgdl}$ grows too, so that penalty alone does not punish them. Choose chunk size by experiment.

#### Measurement traps

| Trap | Why it misleads | Guard |
| --- | --- | --- |
| Comparing recall@5 across chunk sizes | Bigger chunks deliver more words | Also compare at similar retrieved word counts |
| Missing gold labels | A correct but unlabeled chunk counts as a miss | Inspect per-query misses |
| Ties | Order can change RR | Fix and record a tie rule |
| Zero-score results filling top k | File order can create fake hits | Drop non-matches |
| MRR alone | Ignores everything after the first relevant result | Report recall@k too |

For a reproducible run, record the text processing, chunk size, overlap, BM25 formula, $k_1$, $b$, $k$ and tie rule in the run manifest. Libraries use different BM25 variants, so their raw scores may not match yours.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: score and grade by hand  
> Use BM25 with $k_1=1.2$, $b=0.75$, exact word matching, and ties going to the lower chunk number.
>
> - **d1:** `valve v7 leaks oil`
> - **d2:** `valve valve service guide and valve care for every valve`
> - **d3:** `oil drain plug torque`
>
> The gold chunk is d1 for all three queries: (a) `valve v7`, (b) `oil leak`, (c) `dripping fluid`.
>
> 1. Score and rank each query.
> 2. Compute mean recall@1 and MRR.
> 3. Which result depends on an arbitrary choice, and what text processing would remove that dependence?

> [!check]- Answer & Why  
> Lengths are 4, 10, 4, so avgdl = 6. $K$ = 0.9 for d1 and d3, and 1.8 for d2.
>
> **(a)** idf(valve) = 0.470, idf(v7) = 0.981.
>
> - d1: $(2.2/1.9)(0.470+0.981)=1.680$
> - d2: $(8.8/5.8)(0.470)=0.713$
> - d3: 0
>
> Ranking is d1, d2. RR = 1. Saturation and length adjustment stop d2's repetition from winning.
>
> **(b)** `leak` does not match `leaks`. Only `oil` counts: d1 = d3 = $(2.2/1.9)(0.470)=0.544$. The tie rule gives d1, d3. RR = 1.
>
> **(c)** No term matches, so nothing is returned. RR = 0. This is the paraphrase limit.
>
> **Metrics:** recall@1 = $(1+1+0)/3=0.667$ and MRR = 0.667.
>
> **Fragile result:** query (b). Reversing the tie rule drops recall@1 to 0.333 and MRR to 0.5. Trimming `leaks` to `leak` gives d1 a second match and a clear win.

> [!question] Transfer: review a team's claim  
> A team searches contracts. With 100-word chunks, recall@5 = 0.60. With 400-word chunks, recall@5 = 0.85. They conclude that larger chunks retrieve better. Their answer spans are at most 30 words, and there is no overlap.
>
> 1. Why is the conclusion not yet supported?
> 2. What comparison would you run?
> 3. What overlap guarantees that every span fits in some 100-word chunk? How many chunks does a 1,000-word document then produce?

> [!check]- Answer & Why
>
> 1. The two runs deliver up to 500 and 2,000 words. The gain may come from handing over more text or from fewer split spans, and this result cannot separate those causes.
> 2. Compare 100-word chunks at $k=20$ with 400-word chunks at $k=5$, so both deliver up to 2,000 words. Use the same queries and span-based gold labels. Log each query, then compute paired differences with a bootstrap confidence interval. With overlap, also count *distinct* words, since neighbors repeat text.
> 3. Overlap ≥ 29. The stride is 71, giving $\lceil(1000-100)/71\rceil+1=14$ chunks, compared with 10 without overlap. The cost of the guarantee is more chunks and duplicated text.

---

### Retention Anchors

**Decision triggers**

- Exact codes, names or identifiers → include BM25 as a baseline.
- Correct text exists but shares no words with the query → suspect paraphrase.
- Answers look cut off → check span containment, then size and overlap.
- Changing chunk size → keep span-based labels and report retrieved word counts.

**Invariants**

- With the other quantities fixed, a rarer term has a larger IDF.
- With $k_1=1.2$, one term's repetition factor stays below 2.2.
- recall@k never decreases as $k$ grows, for a fixed ranking.
- $0 \le \text{MRR} \le 1$.

**Common error traps**

- Using total occurrences instead of *number of chunks containing the term* for df.
- Forgetting that $N$, df and avgdl all change after re-chunking.
- Counting a chunk as correct because it shares a keyword, although it lacks the answer.
- Reading a high recall@k on a tiny corpus as evidence of good search.

**Say it from memory:** *Chunking decides what can be found, BM25 decides the order, and recall@k and MRR tell you whether both worked.*
