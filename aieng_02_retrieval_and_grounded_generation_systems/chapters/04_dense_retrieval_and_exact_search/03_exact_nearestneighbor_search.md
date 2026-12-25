## Exact Nearest-Neighbor Search

### Advance Organizer

**Goal.** Write a search from scratch that compares a question with every chunk the user may see and returns the $k$ closest. Then use that list as the **reference** for what your encoder ranks nearest.

**Refreshers.**

- **Dictionaries, JSON records, and top-k (ch00.it02):** top-k means sorting by score, breaking ties by a fixed rule, and keeping the first $k$.
- **Unit vectors (ch00.it06):** when every vector has length 1, dot product, cosine and distance produce the same ranking, so the dot product is enough.
- **Encoding correctly (ch04.it02):** chunks and queries need the same model version, the format that model expects for each, and inputs within its length limit.

**When this applies.** Use it when you have a vector for every chunk and need to know exactly which ones score highest. Your naive baseline (ch01.it07) already did brute-force retrieval. Here you harden it so that you can trust it while diagnosing failures.

> [!question] Entry Prediction  
> An employee of the company Acme asks: **"How many vacation days does a new hire get?"** The corpus holds these chunks:
>
| ID | Company | Text |
| --- | --- | --- |
| c1 | Acme | New hires book vacation days in the HR portal two weeks ahead. |
| c2 | Acme | First-year employees accrue 12 days of paid annual leave. |
| c3 | Acme | Unused vacation days expire on 31 March. |
| c4 | Globex | New hires receive 20 vacation days. |
| c5 | Acme | Laptops are issued to new hires on day one. |
| c6 | Acme | The cafeteria opens at 7 a.m. |
>
> Your search code has no bugs and compares the question with every Acme chunk. Is c2, which holds the answer, guaranteed to come first?

> [!check]- Answer & Why  
> **No.** The search orders chunks by how close their vectors are to the question's vector. It never checks whether a chunk *answers* the question. c1 shares the topic and much of the situation (new hires, vacation days) but gives no number. An encoder may well place it closer than c2.
>
> Note c4 too. It looks like a perfect answer, but it belongs to another company and must never be used.

### Conceptual Why + Worked Example

#### Three new ideas

**1. Flat (exhaustive) index.** A stored collection of all chunk vectors with no shortcut structure. Every query is compared with every eligible vector. "Flat" means nothing is grouped or skipped to save work.

**2. Matrix of vectors.** A **matrix** is a table of numbers. Here each row is one chunk's vector. With $N$ chunks and $d$ numbers per vector, its shape is $N \times d$. A list of chunk IDs runs alongside it, so that row $i$ belongs to ID $i$. The score of row $i$ is one dot product with the query $q$:

$$
s_i = \sum_{j=1}^{d} q_j \, M_{ij}
$$

Read it as: go along row $i$, multiply each number by the matching query number, and add.

**3. Nearest versus relevant.**

| Term | Meaning | Who decides |
| --- | --- | --- |
| **Nearest** | Highest score under this encoder | Arithmetic |
| **Relevant** | Holds evidence that answers the question | A person, who marks the gold evidence |

#### See the matrix being scored

The vectors below are **invented by hand** so that you can check the arithmetic. A real encoder produces many more numbers per vector, and individual positions have no readable meaning.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" aria-label="A query vector is dotted with each row of a chunk matrix to give one score per row. Row c4 is skipped because it belongs to another company. Row c2 is the gold evidence but has only the third highest score.">  
<title>One dot product per matrix row (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#1a1a1a`">  
<text x="20" y="22" font-weight="bold">One dot product per matrix row (svg_diagram)</text>  
<text x="20" y="58">Query q</text>  
<rect x="110" y="40" width="240" height="28" fill="`#fff3c4`" stroke="`#8a6d00`" />  
<text x="140" y="59">0.60</text><text x="215" y="59">0.80</text><text x="295" y="59">0.00</text>  
<text x="20" y="94" font-weight="bold">Row ID</text><text x="110" y="94" font-weight="bold">Matrix M (one vector per row)</text><text x="400" y="94" font-weight="bold">Score = q · row</text>  
<rect x="110" y="104" width="240" height="180" fill="none" stroke="`#444444`" />  
<rect x="111" y="135" width="238" height="29" fill="`#d9f2d9`" />  
<rect x="111" y="195" width="238" height="29" fill="`#e6e6e6`" />  
<text x="20" y="124">c1</text><text x="140" y="124">0.80</text><text x="215" y="124">0.60</text><text x="295" y="124">0.00</text><text x="400" y="124">0.960</text>  
<text x="20" y="154">c2</text><text x="140" y="154">0.48</text><text x="215" y="154">0.64</text><text x="295" y="154">0.60</text><text x="400" y="154">0.800 ← gold evidence</text>  
<text x="20" y="184">c3</text><text x="140" y="184">0.28</text><text x="215" y="184">0.96</text><text x="295" y="184">0.00</text><text x="400" y="184">0.936</text>  
<text x="20" y="214">c4</text><text x="140" y="214">0.60</text><text x="215" y="214">0.80</text><text x="295" y="214">0.00</text><text x="400" y="214">skipped: Globex</text>  
<text x="20" y="244">c5</text><text x="140" y="244">0.80</text><text x="215" y="244">0.00</text><text x="295" y="244">0.60</text><text x="400" y="244">0.480</text>  
<text x="20" y="274">c6</text><text x="140" y="274">0.00</text><text x="215" y="274">0.00</text><text x="295" y="274">1.00</text><text x="400" y="274">0.000</text>  
</g>  
</svg>

#### The procedure and why each step is there

```mermaid
flowchart TD
  Q["Query text"] --> E["Encode with the same model as the chunks"]
  E --> N["Normalize to length 1"]
  M[("Flat index: IDs, matrix, access data")] --> F{"May this user see the row?"}
  F -- No --> X["Skip, never score"]
  F -- Yes --> S["Dot product: one score per row"]
  N --> S
  S --> O["Sort by score, then by ID"]
  O --> K["Keep the first k"]
```

1. **Check the model.** Scores between vectors from different models are meaningless.
2. **Normalize** rows and query, so that vector length cannot favor any chunk.
3. **Filter before scoring.** A forbidden row then cannot take a result slot or reach a later stage.
4. **Score every allowed row.** Because none is skipped, no allowed chunk with a higher score can be missed. That is the whole meaning of "exact".
5. **Sort with a tie-break**, so that the same input gives the same order every run.
6. **Keep $k$.**

#### Complete worked example

This runs with plain Python and no libraries beyond the standard one.

```python
from math import sqrt

def dot(a, b):
    if len(a) != len(b):          # zip would silently drop extra numbers
        raise ValueError("vectors have different lengths")
    total = 0.0
    for x, y in zip(a, b):
        total += x * y
    return total

def normalize(v):
    length = sqrt(dot(v, v))
    if length == 0:               # no direction, and we cannot divide by 0
        raise ValueError("zero vector")
    return [x / length for x in v]

def build_flat_index(chunks, model_id):
    index = {"model": model_id, "ids": [], "matrix": [], "access": []}
    for c in chunks:              # one pass keeps the three lists aligned
        index["ids"].append(c["id"])
        index["matrix"].append(normalize(c["vector"]))
        index["access"].append((c["tenant"], set(c["acl"])))
    return index

def search(index, query_vector, model_id, tenant, groups, k):
    if model_id != index["model"]:
        raise ValueError("query and chunks use different models")
    q = normalize(query_vector)
    scored = []
    rows = zip(index["ids"], index["matrix"], index["access"])
    for chunk_id, row, (row_tenant, row_acl) in rows:
        if row_tenant != tenant or not (row_acl & groups):
            continue              # forbidden rows are never scored
        scored.append((dot(q, row), chunk_id))
    # minus sign: high scores first; chunk_id settles ties
    scored.sort(key=lambda pair: (-pair[0], pair[1]))
    return scored[:k]

def make(cid, tenant, vector):
    return {"id": cid, "tenant": tenant, "acl": ["staff"], "vector": vector}

chunks = [
    make("c1", "acme",   [0.80, 0.60, 0.00]),
    make("c2", "acme",   [0.48, 0.64, 0.60]),
    make("c3", "acme",   [0.28, 0.96, 0.00]),
    make("c4", "globex", [0.60, 0.80, 0.00]),
    make("c5", "acme",   [0.80, 0.00, 0.60]),
    make("c6", "acme",   [0.00, 0.00, 1.00]),
]
index = build_flat_index(chunks, "toy-v1")

for score, cid in search(index, [0.6, 0.8, 0.0], "toy-v1",
                         "acme", {"staff"}, k=3):
    print(cid, round(score, 3))
```

Output:

```text
c1 0.96
c3 0.936
c2 0.8
```

#### Read the result

The search is correct: these are the three nearest allowed chunks. The gold chunk c2 is only **third**. With $k = 2$, Hit@2 is 0. With $k = 3$, Recall@3 is 1. Nothing is broken in the search code. The encoder (here, our invented numbers) ranks two on-topic chunks above the one with the answer.

**Cost (link to ch00.it08).** Five allowed rows times 3 numbers gives 15 multiplications for scoring, and in general $N \times d$. Stored as 32-bit floating-point numbers (4 bytes each), all six rows take $6 \times 3 \times 4 = 72$ bytes. Python lists use more memory than this packed figure. For a real workload, time each query and report p50 and p95 latency.

#### Use the list to locate a failure

| What you observe | Where to look |
| --- | --- |
| No chunk holds the whole gold evidence | Chunking or text extraction |
| Gold chunk was filtered out | Access data, or the user truly lacks permission |
| Gold chunk was scored but ranks below $k$ | Encoder ranking, including how text was prepared for it |
| Gold chunk is in the top $k$, answer is still wrong | Prompt assembly or generation |

If other search code claims to return the nearest chunks for the same vectors and permissions, compare it with this list.

### Faded Example

> [!question] Fill the gaps  
> Same index, same Acme user. New question: **"When does a new hire get a laptop?"** Its invented query vector is `[0.8, 0.0, 0.6]`.
>
> **Part A.** Fill in the missing scores, then give the top 3.
>
| Row | c1 | c2 | c3 | c5 | c6 |
| --- | --- | --- | --- | --- | --- |
| Score | 0.640 | ? | 0.224 | 1.000 | ? |
>
> **Part B.** Fill the three blanks without looking back.
>
> 
>
```python
for chunk_id, row, (row_tenant, row_acl) in rows:
    if ____________________:        # blank 1
        continue
    scored.append((__________, chunk_id))   # blank 2
scored.sort(key=__________________)  # blank 3
return scored[:k]
```
>
> **Part C.** How many of your top 3 chunks actually answer the question?

> [!check]- Answer & Why  
> **Part A.** c2: $0.8(0.48) + 0(0.64) + 0.6(0.6) = 0.384 + 0.36 = 0.744$. c6: $0.8(0) + 0(0) + 0.6(1) = 0.600$. Top 3: **c5 (1.000), c2 (0.744), c1 (0.640)**. c4 is never scored.
>
> **Part B.**
>
> 1. `row_tenant != tenant or not (row_acl & groups)`. Either the wrong company or no shared group is enough to reject the row.
> 2. `dot(q, row)`. One row gives one score.
> 3. `lambda pair: (-pair[0], pair[1])`. Highest score first, then lowest ID.
>
> **Part C.** Only **one** (c5). c2 and c1 fill the remaining slots because you asked for three. A returned chunk is not thereby relevant.

### Boundary Conditions & Failure Modes

#### Filtering after top-k

Suppose you score all six rows, take the top 2, and only then remove other companies' rows.

| Approach | Top 2 before removal | What the user's pipeline gets |
| --- | --- | --- |
| Filter after | c4, c1 | c1 only |
| Filter before | not applicable | c1, c3 |

Filtering after loses a result slot. It also lets Globex text reach a later stage, where a log line, a reranking step or a bug could expose it. Filter **inside the search, before scoring**.

#### Questions with no answer in the corpus

Ask about parental leave, which none of these chunks covers, and the search still returns $k$ rows. "Nearest" always exists whenever at least one row is allowed. The generation stage still needs abstention, meaning a refusal to answer when the evidence is missing. A score cutoff chosen for one model should not be assumed to work for another.

#### Errors that exact search cannot repair

| Problem | Why comparing every row does not help | Guard |
| --- | --- | --- |
| Chunk was cut off at the encoder's input limit | The vector never saw the lost text | Count tokens before encoding |
| Wrong query or passage format | All scores come from badly prepared inputs | Keep formats with the model version |
| IDs and rows out of step | A correct score gets the wrong label | Build and update the lists together |
| Index is stale | Deleted text or revoked permissions remain | Refresh from the source of truth and track the staleness window |

Scores are floating-point numbers. Two values that are equal on paper can differ in a far decimal place, in which case the score decides and the ID tie-break is not reached.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A user belongs to tenant `north` and group `staff`. The query vector is `[3, 4]`.
>
| ID | Tenant | ACL | Vector |
| --- | --- | --- | --- |
| d1 | north | staff | [10, 0] |
| d2 | north | staff | [6, 8] |
| d3 | north | finance | [3, 4] |
| d4 | south | staff | [3, 4] |
| d5 | north | staff | [4, 3] |
| d6 | north | staff | [0, 5] |
>
> 1. Normalize, filter, score, and give the top 2.
> 2. The gold chunk is d6. What are Hit@2 and Hit@3?
> 3. What top 2 would you get if you skipped normalization?
> 4. How many multiplications does the scoring step need, not counting normalization?
> 5. The user also joins `finance`. What is the new top 2, and why in that order?

> [!check]- Answer & Why
>
> 1. The query becomes $(0.6, 0.8)$. d3 fails the group check and d4 fails the tenant check. Scores: d1 = 0.60, d2 = 1.00, d5 = 0.96, d6 = 0.80. Top 2: **d2, d5**.
> 2. **Hit@2 = 0, Hit@3 = 1.** d6 is third.
> 3. Raw dot products are d1 = 30, d2 = 50, d5 = 24, d6 = 20, giving **d2, d1**. d1 rises only because its vector is long, although its direction is the furthest from the query's.
> 4. Four allowed rows times 2 numbers = **8**.
> 5. **d2, d3.** Both score 1.00 because they point the same way as the query. The tie-break puts the lower ID first.

> [!question] Transfer: a support assistant  
> A teammate says: "We use exact search now, so retrieval is correct. Every wrong answer is the language model's fault." You inspect three traces, all with $k = 3$ and correct permissions.
>
> - **Trace A:** "What is the refund window for annual plans?" The gold chunk is intact but ranks 11th. The top 3 discuss monthly refunds.
> - **Trace B:** The gold chunk ranks 1st. The answer states a different number from the one in that chunk.
> - **Trace C:** The gold evidence is a table row. The indexed chunk holds the row's values, but its column headers are in another chunk.
>
> For each, name the failing stage and your next step. What is wrong with the teammate's claim?

> [!check]- Answer & Why
>
> - **A: ranking by the encoder.** The evidence exists and was scored, but sits below the cutoff. Check that model version, query format, passage format and input length are right. Then examine how the chunk's text presents "annual", for example whether a heading-path prefix is missing. Change one thing at a time and record the new rank.
> - **B: generation or prompt assembly.** Read the trace to confirm that the full chunk reached the prompt. If it did, the model's answer is not grounded in it.
> - **C: chunking.** The values are severed from their headers. Repeat the header with each row group, or serialize each row as a sentence, then encode again.
>
> **The flaw in the claim:** exact search guarantees the *nearest* allowed chunks under this encoder. It does not guarantee that they are *relevant*, or that the chunks were well formed in the first place.

### Retention Anchors

**Decision triggers**

- "What does my encoder really rank highest?" Run the flat search.
- "A wrong answer appeared." Find the gold chunk's rank before blaming any stage.

**Invariants**

- Row $i$, ID $i$ and access entry $i$ describe the same chunk.
- Query and chunks share one model version, and all vectors have length 1.
- A forbidden row is never scored.
- Every allowed row is scored.

**Error traps**

- Reading "exact" as "correct answer". It means no allowed vector was skipped.
- Filtering permissions after top-k.
- Treating a full list of $k$ results as proof that an answer exists.
- Letting `zip` hide a vector-length mismatch.

**One sentence to keep:** exact search tells you what is *nearest*, and only the evidence tells you what is *relevant*.
