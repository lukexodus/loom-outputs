## Cross-Encoders: Reading Query and Chunk Together

### Advance Organizer

Your pipeline now chunks documents, searches them two ways (BM25 for shared terms, dense vectors for closeness of meaning), and merges the two ranked lists by rank. This unit adds a second, closer reading of that merged list:

**chunk → BM25 + dense search → rank fusion → [cross-encoder: you are here] → prompt assembly → generation**

The problem it solves is that the right chunk is often *in* the list but sits *below* a look-alike.

Two refreshers:

- **Dense misses:** one vector per text can blur identifiers, numbers, and negation ("can" versus "cannot").
- **Measuring order:** reciprocal rank and NDCG reward you for placing relevant chunks near the top.

A **cross-encoder** is a model that takes a query and one chunk *together* as a single input and outputs one relevance score. Using it to reorder a list that was already retrieved is called **reranking**.

> [!question] Entry Prediction  
> A user asks: **"Can I update firmware on the RX-4100 without rebooting?"**
>
> - **A:** "RX-4100 firmware updates require a reboot. Schedule a maintenance window."
> - **B:** "RX-4100 configuration changes can be applied without rebooting."
> - **C:** "RX-4010 supports firmware updates without rebooting."
>
> 1. Which chunks might a vector comparison wrongly rank above A, and why?
> 2. Suppose a model that reads query and chunk together tells them apart better. Could you run it overnight on every chunk and store the results?

> [!check]- Answer & Why
>
> 1. **B and C.** Both share much of the query's wording and topic. C has the wrong product ID, and B is about configuration, not firmware. A single vector per text can blur exactly these differences.
> 2. **No.** The model's input includes the query, and tomorrow's query does not exist yet. Overnight there is nothing to pair each chunk with.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the failure

Here is a trace for that query. All scores are **invented for illustration**.

| Chunk | What is true about it | Dense cosine | Dense rank | Cross-encoder score | New rank |
| --- | --- | --- | --- | --- | --- |
| A | Right product, right action | 0.79 | 3 | 0.94 | **1** |
| B | Right product, wrong action | 0.84 | 2 | 0.31 | 2 |
| C | Wrong product | 0.86 | 1 | 0.12 | 3 |

Only A is relevant. Under the dense order its reciprocal rank is $1/3$ and NDCG@3 is $0.5$. After reordering, both are $1.0$. Recall@3 is $1.0$ either way, because the same three chunks are present. Only their order changed.

Notice that A answers "no" and is still the most relevant chunk. **Relevance means "helps answer the question", not "agrees with the question".**

#### Representational: where each text gets read

```mermaid
flowchart TB
  subgraph BI["Bi-encoder: two separate reads"]
    C1["Chunk text"] -->|"at ingestion"| E1["Encoder"]
    E1 --> V1["Stored chunk vector"]
    Q1["Query text"] -->|"at query time"| E2["Encoder"]
    E2 --> V2["Query vector"]
    V1 --> D["Dot product"]
    V2 --> D
    D --> S1["Score"]
  end
  subgraph CE["Cross-encoder: one joint read"]
    Q2["Query text"] --> P["One input: query + chunk"]
    C2["Chunk text"] --> P
    P -->|"at query time only"| M["Model"]
    M --> S2["Score"]
  end
```

In the top path, the two texts first meet at the dot product, after each has been squeezed into a vector. In the bottom path, they meet before the model starts reading.

#### Abstract: the rule

With $E$ as the encoder and $F$ as the cross-encoder model, $q$ the query and $c$ the chunk:

$$
s_{\text{bi}}(q,c) = E(q)\cdot E(c) \qquad\qquad s_{\text{cross}}(q,c) = F(q,c)
$$

In the left formula, $E(c)$ depends on the chunk alone, so you can compute it once and store it. The right formula has no such piece.

> **Invariant:** work that depends only on the chunk can be done before the query arrives. Work that depends on the pair cannot.

---

### First-Principles Mechanism & Misconceptions

#### Why joint reading catches details

A bi-encoder must compress chunk A into one vector **before knowing what will be asked**. That fixed-size summary has to serve every possible question. A small detail such as one digit in a product ID may barely move it.

A cross-encoder reads the pair as one token sequence. Inside the model, each token's internal numbers are repeatedly updated using the other tokens in that input, a mixing step called **attention**. So the model *can*:

- compare "RX-4100" in the query with "RX-4010" in the chunk;
- check whether "without rebooting" is attached to "firmware updates" or to "configuration changes";
- notice that "require a reboot" directly addresses "without rebooting".

This is **joint query-chunk relevance scoring**.

"Can" is not "will". The model learned from example query-passage pairs labeled for relevance. Distinctions that training never rewarded may still be missed, so test your model on your own identifiers and negations.

The score is often an unbounded raw number (called a **logit**) that may be negative. Use it to order chunks *for one query*. Do not read it as a probability of being correct, and do not add it to BM25 or cosine scores, which are on different scales.

#### No precomputed document side

Because nothing reusable exists per chunk, **every pair needs its own model run at query time**. With $P$ pairs at $t$ seconds each, processed one after another:

$$
\text{time} \approx P \times t
$$

**Worked example.** Assume 2,000,000 chunks and 1 ms per pair (the real figure depends on model, hardware, and chunk length).

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Count pairs | one query × 2,000,000 chunks = 2,000,000 | Each chunk must be read with this query |
| 2. Total time | 2,000,000 × 0.001 s = 2,000 s | No run can be skipped or reused |
| 3. Convert | 2,000 ÷ 60 ≈ 33 minutes | Far too slow for one question |
| 4. Compare a short list of 50 | 50 × 0.001 s = 0.05 s | The same model is practical on few pairs |

Running pairs in **batches** (several at once on the same hardware) lowers the time per pair, but the number of pairs to process stays the same.

HNSW and IVF-PQ cannot rescue this. They organize **stored vectors** into graphs or cells so that most can be skipped. A cross-encoder supplies no chunk vector to organize.

**Boundary condition:** if the exact same query repeats, you may cache its scores. Key them by query, chunk content hash, and model version. A new wording is a new pair.

#### Misconception: "A cross-encoder can replace first-stage retrieval"

**First-stage retrieval** means the cheap searches (BM25, dense) that pick a short list out of the whole corpus.

> [!question] Predict  
> A teammate says: "The cross-encoder is our most accurate scorer. Delete both indexes and let it score every chunk. We can buy 100 GPUs." Using the numbers above, what happens?

> [!check]- Answer & Why  
> **Refute:** even if the work split perfectly across 100 GPUs, $2{,}000 / 100 = 20$ seconds per query, with all 100 busy on that one query. Doubling the corpus doubles the work.
>
> **Repair:** let the indexes, which did their chunk-side work at ingestion, pick a short list. Let the cross-encoder reorder only that list. BM25 stays useful for exact identifiers, and dense search for paraphrases. The next unit studies this two-step design in detail.

#### Truncation of the query-chunk pair

Every model has a maximum input length in tokens. For a cross-encoder, the limit applies to the **pair**, including a few **marker tokens** that show where the input starts and where each text ends.

With limit $L$, query length $n_q$, and $n_s$ marker tokens:

$$
\text{room for chunk} = L - n_q - n_s
$$

Tokens that do not fit are cut, often with no error. This is **truncation of the query-chunk pair**.

**Worked example.** Assume both models have $L = 512$. The bi-encoder adds 2 markers and the cross-encoder adds 3. A chunk has a 20-token heading-path prefix and a 480-token body. The query is 30 tokens. The answer sentence sits at body tokens 465–480.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check the bi-encoder | 20 + 480 + 2 = 502 ≤ 512 | The chunk was fully embedded |
| 2. Check the pair | 30 + 20 + 480 + 3 = 533 > 512 | The query now takes up room too |
| 3. Room for body | 512 − 30 − 3 − 20 = 459 | Subtract everything that is not body |
| 4. Find the loss | 480 − 459 = 21 tokens cut | Cut from the end of the chunk |
| 5. Locate the answer | 465 > 459 | The model never saw the answer sentence |

So a chunk that fit at ingestion can fail at reranking. The stored chunk is unchanged; only the scorer's view of it was shortened.

> [!question] Faded Example  
> Same cross-encoder ($L = 512$, 3 markers). The user pastes an error message, making the query 70 tokens. The prefix is 15 tokens and the body is 450.
>
> 1. Room for the body: 512 − ___ − ___ − ___ = ___
> 2. Body tokens cut: ___
> 3. Where must the answer sentence end to be fully read?

> [!check]- Answer & Why
>
> 1. $512 - 70 - 3 - 15 = 424$. The query, markers, and prefix all use space before the body does.
> 2. $450 - 424 = 26$.
> 3. At or before body token 424. The same chunk might fit completely for a shorter query, so truncation depends on the **pair**, not the chunk alone.

**Repairs**, each with its price:

- Make chunks smaller at ingestion, leaving room for long queries. Very small chunks risk fragmentation.
- Split an oversized chunk into overlapping windows at query time and keep the highest window score. Each window is an extra model run.
- Choose a model with a longer limit. Longer inputs take more time.

#### In code, without a wrapper framework

This uses the model library directly. It records truncation so your trace can show it.

```python
import torch
from transformers import AutoModelForSequenceClassification, AutoTokenizer

NAME = "cross-encoder/ms-marco-MiniLM-L-6-v2"
tokenizer = AutoTokenizer.from_pretrained(NAME)
model = AutoModelForSequenceClassification.from_pretrained(NAME)
model.eval()  # use the model, do not train it

def score_pairs(query, chunks, limit=512):
    # chunks: list of dicts with "id" and "text"
    texts = [c["text"] for c in chunks]
    # Measure each full pair BEFORE cutting
    lengths = [len(tokenizer(query, t)["input_ids"]) for t in texts]
    batch = tokenizer(
        [query] * len(texts), texts,   # each row is a (query, chunk) pair
        truncation="only_second",      # cut the chunk, not the query
        max_length=limit,
        padding=True,                  # make rows the same length
        return_tensors="pt",
    )
    with torch.no_grad():              # skip training bookkeeping
        scores = model(**batch).logits[:, 0].tolist()
    rows = [
        {"id": c["id"], "score": s, "truncated": n > limit}
        for c, s, n in zip(chunks, scores, lengths)
    ]
    return sorted(rows, key=lambda r: (-r["score"], r["id"]))
```

Cap very long queries separately: `"only_second"` cannot help if the query alone nearly fills the limit. Passing the two texts as a pair lets the tokenizer place the markers in the format this model expects.

---

### Contrasting Cases

| Case | What happens | Does joint reading help? | Why |
| --- | --- | --- | --- |
| **Negation or scope:** "Which plans do *not* include support?" | Chunks about included support look similar as vectors | Often | Query words can be checked against how the chunk uses them |
| **Look-alike ID:** error E-4012 versus E-4021 | Both chunks discuss similar faults | Often, not guaranteed | Both IDs are visible together, but the model is not an exact-match rule. BM25 with identifier-preserving tokenization remains a strong signal |
| **Broken table chunk:** a row reading "Pro, 90, 5" with no header | Nothing says whether 90 means days, users, or gigabytes | **No** | The information is absent from the input. Fix the chunking, for example by repeating headers |

Now compare an example with a non-example:

| Setup | Cross-encoder? | Deciding feature |
| --- | --- | --- |
| Feed (query, chunk) into one model, get one score | **Yes** | The pair is read jointly |
| Embed query and chunk separately, then take their dot product | **No** (bi-encoder) | The texts meet only after each is compressed, even though they are "compared" |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences (a) why a cross-encoder can catch a detail that separate vectors miss, and (b) why its scores cannot be prepared at ingestion.

> [!check]- Answer & Why  
> (a) It reads both texts in one input, so the specific words of this query can be compared with the specific words of the chunk. A bi-encoder compresses the chunk before the question is known.
>
> (b) The score depends on the pair. No query exists at ingestion, and there is no chunk-only output to store. A good answer names **both** the benefit and the cost, which come from the same design choice.

> [!question] 2. Discrimination: where is the failure?  
> In each case the answer was wrong. Name the cause: chunking, truncation in the reranker, reranker judgment, or generation.
>
> - **P:** The gold chunk was ranked first, but the answer states the opposite of it.
> - **Q:** The gold chunk scored low. Its pair is 610 tokens, the limit is 512, and the evidence is at the end.
> - **R:** The gold chunk was fully read, yet a chunk about a different product ID ranked above it.
> - **S:** The evidence is a table row indexed without its column names.

> [!check]- Answer & Why
>
> - **P: generation.** The evidence was ranked correctly. Check that it reached the prompt, then examine how the model used it.
> - **Q: truncation.** The scorer never read the evidence, so this says nothing yet about its judgment.
> - **R: reranker judgment.** It saw everything and still ordered the pair wrongly.
> - **S: chunking.** No scorer can recover column names that are not in the text.

> [!question] 3. Novel transfer  
> A legal-contract search uses a cross-encoder with a 256-token limit and 3 markers. A query is 24 tokens. A clause chunk is 300 tokens, and its "except where..." condition is at tokens 260–290. What does the reranker read, what risk follows, and what would you change?

> [!check]- Answer & Why  
> Room for the chunk is $256 - 24 - 3 = 229$, so 71 tokens are cut, including the whole exception. The reranker judges the rule **without its exception**, so its score may be badly wrong in either direction. If your pipeline then puts the full stored chunk into the prompt, the generator receives text the reranker never read.
>
> Reasonable repairs are splitting the clause so the rule and exception stay together within the limit, scoring overlapping windows, or using a longer-limit model. A window holding only the exception may lose its connection to the rule, so check the evidence-intact rate as well as ranking.

> [!question] 4. Spiral link: probe before you trust  
> Earlier you used minimal pairs to expose dense misses, and saw that encoders have silent input limits and model-specific formats. Design a short test for a new cross-encoder that covers both ideas.

> [!check]- Answer & Why
>
> - **Minimal pairs:** one query with two chunks differing in a single detail, such as "requires" versus "does not require", or RX-4100 versus RX-4010. The right chunk should score higher.
> - **Position test:** place the same evidence sentence at the start, then the end, of a long chunk. A sharp score drop, together with a pair length over the limit, points to truncation.
> - **Format:** pass query and chunk through this model's own tokenizer as a pair. Do not reuse the query or passage prefixes your bi-encoder needs unless the reranker's documentation asks for them.
>
> Change one thing at a time, so that a score difference has one explanation.

---

### Retention Anchors

**Primitives**

- **Cross-encoder:** (query, chunk) in, one relevance score out.
- **No precomputed document side:** one model run per pair, at query time.
- **Pair truncation:** query, chunk, and markers share one input limit.

**Causal edges**

- Joint reading → details can be compared directly → better ordering is possible.
- Score depends on the pair → nothing to index → cost grows with the number of pairs.
- Longer query → less room for the chunk → evidence at the end may be cut.

**Refuted misconceptions**

- ✗ "It can replace first-stage retrieval." Scoring the whole corpus per query costs too much.
- ✗ "If the chunk fit the encoder, it fits the reranker." The query also takes up room.
- ✗ "Joint reading fixes anything." It cannot read text that was cut off or never put in the chunk.
