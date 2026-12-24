## Dense Retrieval with Embeddings

### Advance Organizer

**Where you are.** Chapter 9 is about answering questions from a collection of documents, and measuring how well that works. You can already split documents into pieces and find them by shared words.

**The problem.** A user types "money back please", but the right piece of text says "refunds are issued within five days". The two share no words, so a word-matching scorer gives that piece a score of zero. This unit builds a search that can match them.

**Three refreshers.**

- **Lexical retrieval:** you split documents into *chunks* (short passages), ranked them by shared terms with BM25, and scored rankings with recall@k (was the right chunk in the top $k$?) and mean reciprocal rank, or MRR (the average of $1/\text{rank of the right chunk}$).
- **Embeddings:** an embedding lookup table turns each token ID into a learned vector (a list of numbers).
- **Transformer block:** attention mixes information between token positions, and the feed-forward network then processes each position's features.

**Words used here.** A **dense** vector has mostly nonzero entries, typically hundreds of them. A word-count vector is **sparse**: it has one slot per vocabulary word and is mostly zeros. An **encoder** is a network that turns input text into vectors. A vector's **nearest neighbours** are the stored vectors that score as most similar to it.

> [!question] Entry Prediction  
> Your collection has three chunks:
>
> - A: "refunds are issued within five days"
> - B: "error E4107 means battery overheated"
> - C: "error E4170 means disk full"
>
> You will compare BM25 with a search that matches *meaning* using vectors. For the query "money back please", and then for "what is E4170", which method is more likely to rank the right chunk first? Write down a reason for each.

> [!check]- Answer & Why
>
> - **"money back please":** vector search. BM25 finds no shared term with A, while an encoder can learn to place "money back" near "refunds".
> - **"what is E4170":** BM25. The exact string `E4170` appears only in C. An encoder squeezes the whole text into a fixed-size vector, and two look-alike codes can end up very close together.
>
> Matching by meaning deliberately ignores some differences in wording. That helps with the first query and hurts with the second.

---

### Concrete-to-Abstract Model

#### 1. A grounded case: matching without shared words

Suppose each word has a hand-made vector with three slots: **(account, money, device)**.

| Text | Word vectors | Average of the vectors |
| --- | --- | --- |
| query: "money back please" | money = [0, 3, 0] | [0, 3, 0] |
| chunk A | refunds = [0, 3, 0], days = [0, 1, 0] | [0, 2, 0] |
| chunk B | error, E4107, battery, overheated (all device words) | [0, 0, 1.5] |

(Words not listed are ignored in this toy.)

The dot product of the query with A is $3 \times 2 = 6$. With B it is $0$. A wins although it shares no word with the query.

A real encoder works with hundreds of slots that it learns itself, and the slots usually have no readable names.

#### 2. Bidirectional text encoder with pooling

Your language model used **causal** self-attention: each position could look only at itself and earlier positions, because it was predicting the next token.

A retrieval encoder predicts no next token. It already has the whole text, so it **removes the causal mask**. Every real token can attend to every other real token, earlier or later. This is what **bidirectional** means. The padding mask stays, so that filler positions are still ignored.

This runnable check uses one attention step, with `x` serving as query, key, and value:

```python
import torch
torch.manual_seed(0)
x = torch.randn(3, 4)                 # 3 tokens, width 4
y = x.clone(); y[2] = torch.randn(4)  # change only the LAST token

def attend(x, causal):
    scores = x @ x.T / x.shape[-1] ** 0.5            # (T, T)
    if causal:
        T = x.shape[0]
        future = torch.triu(torch.ones(T, T, dtype=torch.bool), diagonal=1)
        scores = scores.masked_fill(future, float("-inf"))
    return scores.softmax(dim=-1) @ x                # (T, 4)

assert torch.allclose(attend(x, True)[0], attend(y, True)[0])        # first token cannot see the change
assert not torch.allclose(attend(x, False)[0], attend(y, False)[0])  # now it can
```

The encoder outputs one vector per token, a tensor `H` of shape `(B, T, C)`: batch, tokens, width. Search needs **one vector per text**. Collapsing the token axis is called **pooling**. A common choice is the **masked mean**, the average over real tokens only, where $m_t$ is 1 for a real token and 0 for padding:

$$
e = \frac{\sum_{t} m_t\, h_t}{\sum_t m_t}
$$

**Tiny case.** Token vectors [2, 0], [0, 2], and a padding position [7, 7]. The masked mean is [1, 1]. A plain mean would give [3, 3], so the filler would have changed the result.

Some encoders instead use the vector of a special first token. Use the pooling that the encoder was trained with.

Where does "meaning" come from? A retrieval encoder is trained further on pairs of queries and matching passages, so that matched pairs score higher than mismatched ones.

#### 3. Cosine similarity

The **norm** of a vector is its length: $\|a\| = \sqrt{\sum_i a_i^2}$. **Cosine similarity** is the dot product after dividing out both lengths:

$$
\cos(a, b) = \frac{a \cdot b}{\|a\|\,\|b\|}
$$

It compares **direction** only. It is $1$ for the same direction, $0$ for perpendicular vectors, and $-1$ for opposite ones. It is undefined for an all-zero vector.

Take the query $q = [3, 4]$, whose norm is 5:

| Candidate | Dot product | Norm | Cosine |
| --- | --- | --- | --- |
| $a = [3, 4]$ | 25 | 5 | **1.000** |
| $b = [10, 5]$ | **50** | 11.18 | 0.894 |

The raw dot product prefers $b$ because $b$ is long. Cosine prefers $a$ because it points the same way as $q$. (Some encoders are trained for raw dot product, so follow the model's documentation.)

If you divide every vector by its norm once (**normalizing** to length 1), cosine becomes a plain dot product. All scores then come from one matrix product:

$$
S = Q D^{\top}, \qquad (M, d) \times (d, N) \rightarrow (M, N)
$$

Here $M$ is the number of queries, $N$ the number of chunks, and $d$ the vector width. In einsum notation this is `"md,nd->mn"`.

#### 4. The structure and its invariant

```mermaid
flowchart LR
  subgraph once["Done once, then stored"]
    C["N chunks"] --> E1["Encoder"] --> P1["Pool and normalize"] --> D["Index D: N x d"]
  end
  subgraph each["Done for each query"]
    Q["Query text"] --> E2["Same encoder"] --> P2["Same pooling and normalize"] --> V["q: d"]
  end
  D --> S["Scores D q: N numbers"]
  V --> S
  S --> K["Top-k chunk IDs"]
```

The **index** is the stored chunk vectors, plus any structure used to search them.

**Invariant:** query vectors and chunk vectors must come from the same tokenizer, encoder weights, pooling, and normalization. (Some encoders expect different text prefixes for queries and for passages. That is part of their one documented recipe.)

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: dense search versus BM25 on the same labelled queries

A **labelled query** comes with the ID of the chunk that a person marked as correct (`gold`). The encoder below is a transparent stand-in: hand-set word vectors and a masked mean, with **no attention and no training**. This lets you check every number by hand.

```python
import math, torch

chunks = [
    "reset your password in settings",           # 0
    "refunds are issued within five days",       # 1
    "error E4107 means battery overheated",      # 2
    "error E4170 means disk full",               # 3
    "password rules require twelve characters",  # 4
]
queries = ["forgot my login", "money back please",
           "what is E4107", "what is E4170"]
gold = [0, 1, 2, 3]

vec = {  # (account, money, device)
    "reset": [2,0,0], "password": [3,0,0], "settings": [1,0,1],
    "rules": [1,0,0], "characters": [1,0,0], "forgot": [1,0,0], "login": [3,0,0],
    "refunds": [0,3,0], "days": [0,1,0], "money": [0,3,0],
    "error": [0,0,1], "battery": [0,0,2], "overheated": [0,0,2],
    "disk": [1,0,2], "full": [0,0,1], "E4107": [0,0,1], "E4170": [0,0,1],
}

def encode(texts):
    words = [t.split() for t in texts]
    T = max(len(w) for w in words)
    H = torch.zeros(len(texts), T, 3)          # (B, T, C)
    m = torch.zeros(len(texts), T)             # (B, T)
    for i, row in enumerate(words):
        for j, w in enumerate(row):
            if w in vec:
                H[i, j] = torch.tensor(vec[w], dtype=torch.float32)
                m[i, j] = 1
    assert (m.sum(1) > 0).all()                # avoid dividing by zero
    e = (H * m[..., None]).sum(1) / m.sum(1, keepdim=True)   # (B, C)
    return e / e.norm(dim=-1, keepdim=True)

D, Q = encode(chunks), encode(queries)         # (5, 3), (4, 3)
S = Q @ D.T                                    # (4, 5): every query against every chunk
dense = S.sort(dim=1, descending=True, stable=True).indices.tolist()

# Lexical baseline: BM25
docs = [c.split() for c in chunks]
N = len(docs)
avgdl = sum(map(len, docs)) / N

def bm25(query, doc, k1=1.5, b=0.75):
    score = 0.0
    for term in set(query.split()):
        tf = doc.count(term)
        df = sum(term in d for d in docs)
        idf = math.log((N - df + 0.5) / (df + 0.5) + 1)
        score += idf * tf * (k1 + 1) / (tf + k1 * (1 - b + b * len(doc) / avgdl))
    return score

def lexical_rank(query):
    s = [bm25(query, d) for d in docs]
    hits = [i for i in range(N) if s[i] > 0]   # zero score means not retrieved
    return sorted(hits, key=lambda i: -s[i])

lexical = [lexical_rank(q) for q in queries]

def recall_at_k(ranks, k):
    return sum(g in r[:k] for r, g in zip(ranks, gold)) / len(gold)

def mrr(ranks):
    return sum(1 / (r.index(g) + 1) if g in r else 0
               for r, g in zip(ranks, gold)) / len(gold)

assert (recall_at_k(dense, 1), recall_at_k(dense, 2), mrr(dense)) == (0.5, 1.0, 0.75)
assert (recall_at_k(lexical, 1), recall_at_k(lexical, 2), mrr(lexical)) == (0.5, 0.5, 0.5)
```

**Step 1: encode the chunks once.** Pool, then normalize.

| Chunk | Pooled mean | Unit vector |
| --- | --- | --- |
| 0 reset password | [2, 0, 0.33] | [0.986, 0, 0.164] |
| 1 refunds | [0, 2, 0] | [0, 1, 0] |
| 2 E4107 | [0, 0, 1.5] | [0, 0, 1] |
| 3 E4170 | [0.25, 0, 1.25] | [0.196, 0, 0.981] |
| 4 password rules | [1.67, 0, 0] | [1, 0, 0] |

**Step 2: score every chunk for every query.** The correct chunk's score is in bold.

| Query | c0 | c1 | c2 | c3 | c4 | Rank of correct |
| --- | --- | --- | --- | --- | --- | --- |
| forgot my login | **.986** | 0 | 0 | .196 | 1.000 | 2 |
| money back please | 0 | **1.000** | 0 | 0 | 0 | 1 |
| what is E4107 | .164 | 0 | **1.000** | .981 | 0 | 1 |
| what is E4170 | .164 | 0 | 1.000 | **.981** | 0 | 2 |

**Step 3: compare on the same queries and labels.** Using identical inputs means that a difference in results comes from the search method.

| Method | recall@1 | recall@2 | MRR |
| --- | --- | --- | --- |
| BM25 | 0.50 | 0.50 | 0.50 |
| Dense | 0.50 | 1.00 | 0.75 |

**Step 4: slice by query type.** The equal recall@1 hides different behaviour.

| recall@1 on | BM25 | Dense |
| --- | --- | --- |
| paraphrases (first two queries) | 0.0 | 0.5 |
| identifiers (last two queries) | 1.0 | 0.5 |

The two E-code queries produce **the same query vector**, so dense search must give them the same ranking. It cannot put the correct chunk first for both. Real encoders rarely make two codes exactly identical, but they can make them close enough to confuse. The same risk applies to part numbers, function names, and rare surnames.

Four queries show *how* each method fails. They are far too few to say which method is better overall. For that, use a larger versioned evaluation set and put a confidence interval on the paired differences.

#### Misconception 1: "The most similar chunk necessarily contains the answer"

Look at "forgot my login". The top result is chunk 4, *password rules require twelve characters*, with a score of 1.000. It is on the right topic but says nothing about resetting a password. The chunk that does is second, at 0.986.

**Repair:** cosine measures closeness in the encoder's vector space. It does not check that a question has been answered, and a score of 1.000 is not a 100% probability of being correct. Judge retrieval against labels, and inspect more than the top result when measuring recall@k.

#### Misconception 2: "Embeddings from different models can share one index"

Imagine a model B that learns exactly the same content as model A, but stores it in a different slot order. Append this to the script:

```python
Q_b, D_b = Q.roll(1, dims=1), D.roll(1, dims=1)   # model B: same content, slots rotated
assert torch.allclose(Q_b @ D_b.T, S)             # B with B: identical scores
assert (Q_b @ D.T)[1].argmax().item() == 2        # B query on A index: wrong
```

"money back please" now retrieves the **battery error**, with a score of 1.000. No error is raised, because the shapes still match.

**Repair:** equal width does not mean equal meaning per slot. Independently trained models have no reason to line up their slots or directions. If the encoder changes, even through fine-tuning, re-embed **every** chunk and rebuild the index. Record the encoder version, pooling, and normalization in your run manifest.

#### Exact versus approximate nearest neighbors

What you built is **exact** (brute-force) search: it scores all $N$ chunks, so it always finds the true top $k$ under its score. With $N$ = 1,000,000 and $d$ = 384 in float32, the index takes $10^6 \times 384 \times 4$ bytes, about 1.5 GB. Each query costs about 384 million multiply-adds.

**Approximate nearest neighbor (ANN)** search uses an extra structure to score only some of the vectors. It is usually much faster on large collections, but it can miss true neighbours.

One method groups the vectors around centre points, then searches only the group whose centre is closest to the query. In the picture, every vector has length 1 and is named by its angle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" width="100%" style="max-width:440px" role="img" aria-label="Approximate search miss (svg_diagram)">  
<title>Approximate search miss (svg_diagram)</title>  
<path d="M 280 260 A 220 220 0 0 0 60 40" fill="none" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="260" x2="244" y2="76" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<line x1="60" y1="260" x2="280" y2="260" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="260" x2="60" y2="40" stroke="currentColor" stroke-width="1" />  
<rect x="275" y="255" width="10" height="10" fill="currentColor" />  
<rect x="55" y="35" width="10" height="10" fill="currentColor" />  
<circle cx="228" cy="119" r="6" fill="currentColor" />  
<circle cx="277" cy="222" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="207" cy="96" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="240" y="123">query q (40°)</text>  
<text x="196" y="94" text-anchor="end">y (48°): true nearest</text>  
<text x="289" y="222">x (10°): returned</text>  
<text x="280" y="282" text-anchor="middle">centre A (0°)</text>  
<text x="72" y="36">centre B (90°)</text>  
<text x="248" y="72">group boundary (45°)</text>  
<text x="100" y="240">group A side</text>  
<text x="70" y="110">group B side</text>  
</g>  
</svg>

The query (40°) is on A's side, so only group A is searched. It returns $x$, 30° away (cosine 0.866). The true neighbour $y$ is only 8° away (cosine 0.990), just across the boundary.

```python
def unit(degs):
    return torch.tensor([[math.cos(math.radians(a)), math.sin(math.radians(a))] for a in degs])

pts, centres, q = unit([10, 48]), unit([0, 90]), unit([40])
group = (pts @ centres.T).argmax(1)             # group of each stored vector: [0, 1]
probe = (q @ centres.T).argmax(1)               # group to search: 0
cand = (group == probe).nonzero().squeeze(1)    # only these get scored
approx = cand[(q @ pts[cand].T).argmax()]
exact = (q @ pts.T).argmax()
assert exact.item() == 1 and approx.item() == 0
```

Searching more groups recovers more true neighbours at higher cost. **ANN recall@k** is the fraction of the exact top $k$ that the approximate search also returned. This differs from your earlier recall@k, which compares results with **human labels**.

#### Faded practice

> [!question] Complete the last three steps  
> A query has token vectors [6, 2], [0, 6], and [9, -9], with mask [1, 1, 0]. Two chunk vectors are A = [8, 6] and B = [0, 20].
>
> **Step 1 (done for you):** the third position is padding, so only the first two rows enter the mean.
>
> **Your turn:**  
> 2. Compute the pooled vector and its unit vector.  
> 3. Compute the cosine with A and with B, and rank them.  
> 4. Fill in the code, where `H` is `(1, 3, 2)`, `m` is `(1, 3)`, and `D_raw` is `(2, 2)`.
>
> 
>
```python
e = (H * ____).sum(1) / ____
e = e / ____
D = D_raw / ____
scores = ____            # (1, 2)
```

> [!check]- Answer & Why  
> **Step 2:** the sum is [6, 8] over 2 real tokens, so the mean is [3, 4]. Its norm is 5, giving [0.6, 0.8].
>
> **Step 3:** A becomes [0.8, 0.6], so its cosine is 0.48 + 0.48 = **0.96**. B becomes [0, 1], so its cosine is **0.80**. A ranks first. The raw dot products (48 for A, 80 for B) would have put B first only because B is long.
>
> **Step 4:**
>
> 
>
```python
e = (H * m[..., None]).sum(1) / m.sum(1, keepdim=True)
e = e / e.norm(dim=-1, keepdim=True)
D = D_raw / D_raw.norm(dim=-1, keepdim=True)
scores = e @ D.T
```
>
> `m[..., None]` has shape `(1, 3, 1)`, so it broadcasts across the width. `keepdim=True` keeps the divisors in a shape that divides each row correctly.

#### Optional: swap in a trained encoder

This replaces the toy `encode` with a real bidirectional encoder. It needs the `transformers` package and a model download.

```python
from transformers import AutoModel, AutoTokenizer
name = "sentence-transformers/all-MiniLM-L6-v2"
tok = AutoTokenizer.from_pretrained(name)
model = AutoModel.from_pretrained(name).eval()

@torch.no_grad()
def encode(texts):
    batch = tok(texts, padding=True, truncation=True, return_tensors="pt")
    H = model(**batch).last_hidden_state                  # (B, T, 384)
    m = batch["attention_mask"][..., None].to(H.dtype)    # (B, T, 1)
    e = (H * m).sum(1) / m.sum(1)
    return e / e.norm(dim=-1, keepdim=True)
```

Rerun from `D, Q = ...` onward. The toy asserts need not hold, so remove them and record what you observe. Note that `truncation=True` silently cuts off text beyond the input limit, and the cut part is absent from the vector.

---

### Exit Check (Production & Transfer)

Attempt all three before opening any answer.

> [!question] 1. Explain the cause  
> Why can dense search match "money back" to "refunds" when BM25 cannot? Why can a related property make it confuse `E4107` with `E4170`?

> [!check]- Answer & Why  
> BM25 adds scores only for terms that the query and chunk share. A dense encoder maps text into a learned space where differently worded texts can point in similar directions.
>
> The price is compression: each text becomes one fixed-size vector, and nothing guarantees that a small but crucial difference in characters produces a large difference in direction. When it does not, the two identifiers receive nearly the same scores.

> [!question] 2. Apply it to a new system  
> You have 2,000,000 chunks and a 768-wide encoder using float32.
>
> - (a) How much memory do the raw vectors need?
> - (b) For one query, exact top-3 is [7, 4, 2], ANN top-3 is [7, 2, 9], and the labelled chunk is 4. Give ANN recall@3, then label recall@3 for each method.
> - (c) A colleague upgrades to a new 768-wide encoder and re-embeds only the queries. What happens, and what should be done?

> [!check]- Answer & Why  
> **(a)** $2{,}000{,}000 \times 768 \times 4 = 6{,}144{,}000{,}000$ bytes, about 6.1 GB, before any extra ANN structure.
>
> **(b)** ANN recall@3 is **2/3**, because it recovered 7 and 2 of the exact three. Label recall@3 is **1** for exact search and **0** for ANN. Here the single missed neighbour happened to be the one that mattered.
>
> **(c)** The code runs, but the scores compare vectors from unrelated spaces, so the rankings cannot be trusted. Re-embed all chunks with the new encoder, rebuild the index, record the change, and rerun the same labelled queries.

> [!question] 3. Produce it unaided  
> Write `search(q, d, k)` for raw vectors `q` of shape `(M, C)` and `d` of shape `(N, C)`. Return the top-k chunk indices and cosine scores. Then write one test that **fails if you forget to normalize**.

> [!check]- Answer & Why
>
> 
>
```python
def search(q, d, k):
    assert q.ndim == 2 and d.ndim == 2 and q.shape[1] == d.shape[1]
    q = q / q.norm(dim=1, keepdim=True)
    d = d / d.norm(dim=1, keepdim=True)
    scores, idx = (q @ d.T).topk(min(k, d.shape[0]), dim=1)
    return idx, scores

q = torch.tensor([[3., 4.]])
d = torch.tensor([[10., 5.], [3., 4.], [0., 20.]])
idx, scores = search(q, d, 2)
assert idx.tolist() == [[1, 0]]
assert torch.allclose(scores, torch.tensor([[1.0, 0.8944]]), atol=1e-4)
```
>
> The raw dot products are 50, 25, and 80, which would give the order [2, 0]. The test therefore separates cosine from dot product. A test where all vectors already had length 1 could not.

---

### Retention Anchors

**Core primitives**

- **Bidirectional encoder:** no causal mask, padding still masked, `(B, T, C)` output.
- **Masked mean pooling:** `(B, T, C)` becomes `(B, C)`.
- **Cosine similarity:** dot product of unit-length vectors.
- **Exact search:** score all $N$. **Approximate search:** score a subset.

**Causal edges**

- Matching in a learned vector space → paraphrases can be found without shared words.
- One compressed vector per text → exact identifiers and rare terms can be lost.
- Different encoder → different space → the whole index must be rebuilt.
- Skipping candidates → faster search, with possible missed neighbours.

**Boundary conditions**

- High similarity does not show that a chunk contains the answer.
- Keep BM25 as a baseline, and report identifier-heavy queries as their own slice.
- ANN recall (against exact search) and retrieval recall (against labels) answer different questions.
- Cosine needs nonzero vectors, and text cut off by the encoder cannot be matched.
