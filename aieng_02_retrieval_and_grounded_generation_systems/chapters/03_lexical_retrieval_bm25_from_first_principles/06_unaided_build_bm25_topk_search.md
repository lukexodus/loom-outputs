## Unaided Build: BM25 Top-k Search

### Advance Organizer

**Goal.** Starting from a blank file, write a BM25 search function and show that it matches scores you computed by hand for three chunks.

**What you bring:**

- **Top-k by ID:** keep scores in a dictionary keyed by chunk ID, sort with a tie-break, and keep the first $k$.
- **IDF:** a term found in fewer chunks gets a larger weight.
- **Length normalization:** the parameter $b$ sets how strongly the relative length $dl/avgdl$ affects a chunk's score.

**Where it fits.** Earlier, a posting list mapped each term to the IDs of documents containing it. Now each entry also stores the term frequency. In your walking-skeleton pipeline, this function can serve as a retrieval stage: a query goes in, and ranked chunk IDs come out.

**When to use it.** Use BM25 when matching the written tokens matters, such as for error codes, part numbers, and names. Dense retrieval can confuse look-alike identifiers, so it does not make lexical search unnecessary.

**Defaults for this unit:** $k_1=1.2$, $b=0.75$, natural logarithm, no stemming, each distinct query term counted once, and $N$ counting chunks.

> [!question] Entry Prediction  
> The query is `pump error E-4012`.
>
| ID | Chunk text |
| --- | --- |
| c1 | `Error E-4012: pump seal` |
| c2 | `Pump guide: prime the pump daily` |
| c3 | `Error E-4021: valve stuck. Reset valve, then pump.` |
>
> A naive scorer counts every occurrence of a query term. Does c2, which says "pump" twice, deserve to tie with c3?

> [!check]- Answer & Why  
> Raw counting gives c1 = 3, c2 = 2, and c3 = 2. BM25 ranks them **c1, c3, c2**.
>
> c2 repeats one word that appears in every chunk, so that word says little about which chunk you want. c3 matches both `pump` and the rarer term `error`. Raw counting treats all occurrences as equally informative, and that is where it fails.

### Conceptual Why + Worked Example

#### Step 1: One score is a sum of small scores

A **contribution** is the number of points one query term gives to one chunk. A chunk's BM25 score is the **sum of its per-term contributions**.

Each contribution multiplies two things you already know:

$$
\text{score}(q,d)=\sum_{t\in q}\underbrace{\ln\!\left(1+\frac{N-df_t+0.5}{df_t+0.5}\right)}_{\text{how informative the term is}}\times\underbrace{\frac{tf_{t,d}}{tf_{t,d}+k_1\left(1-b+b\cdot\frac{dl_d}{avgdl}\right)}}_{\text{how strongly this chunk uses it}}
$$

Here $q$ is the set of query terms and $d$ is one chunk. $tf$ is the term's count in that chunk, and $df$ is the number of chunks containing the term. $dl$ is the chunk's length in tokens, and $avgdl$ is the average length.

We add because each matching term is treated as a separate piece of evidence. BM25 ignores word order and does not check whether the terms appear near each other.

Some textbooks also multiply by $(k_1+1)$. That scales every score by the same amount, so the ranking is unchanged. Your hand calculation and your code must use the same version.

#### Step 2: Visit only the matching postings

If a chunk lacks a term, then $tf=0$ and the contribution is $0$. Skipping that chunk therefore cannot change its score.

This gives **score accumulation over matching postings only**: start with an empty dictionary, open the posting list for each query term, and add each contribution to that chunk's running total. A chunk that appears in none of those lists is never touched.

```mermaid
flowchart LR
    Q["Query tokens"] --> P1["e-4012 → c1 (tf 1)"]
    Q --> P2["error → c1 (tf 1), c3 (tf 1)"]
    Q --> P3["pump → c1 (tf 1), c2 (tf 2), c3 (tf 1)"]
    P1 -->|add| A["Running total per chunk ID"]
    P2 -->|add| A
    P3 -->|add| A
    A --> S["Sort: score descending, then ID"]
    S --> K["Keep top k"]
```

The work here is six posting visits, the total length of the three lists.

#### Step 3: Compute the answer before writing code

A **hand-computed golden test** is a small input whose correct output you work out yourself, then require the code to reproduce. If you copy the expected numbers from your program's output, the test only shows that the program agrees with itself.

First, tokenize and count lengths. The identifier `E-4012` stays as one token, `e-4012`.

| Chunk | $dl$ | $dl/avgdl$, with $avgdl=6$ | $k_1(1-b+b\cdot dl/avgdl)$ |
| --- | --- | --- | --- |
| c1 | 4 | 2/3 | 0.9 |
| c2 | 6 | 1 | 1.2 |
| c3 | 8 | 4/3 | 1.5 |

Next, compute IDF with $N=3$:

| Term | $df$ | IDF |
| --- | --- | --- |
| `e-4012` | 1 | $\ln(8/3)=0.980829$ |
| `error` | 2 | $\ln(1.6)=0.470004$ |
| `pump` | 3 | $\ln(8/7)=0.133531$ |

Now accumulate one term at a time. A dash means the chunk has no dictionary entry yet.

| After adding | c1 | c2 | c3 |
| --- | --- | --- | --- |
| `e-4012` | $0.980829 \times \frac{1}{1.9}$ = 0.516226 | — | — |
| `error` | 0.763596 | — | $0.470004 \times \frac{1}{2.5}$ = 0.188001 |
| `pump` | **0.833876** | $0.133531 \times \frac{2}{3.2}$ = **0.083457** | **0.241414** |

The ranking is c1, c3, c2. Note that `E-4021` in c3 earns nothing for `E-4012`, because they are different tokens.

#### Step 4: Turn the calculation into code

Save this as `bm25.py` and run it.

```python
import math
import re

# Keeps hyphenated identifiers such as e-4012 whole.
TOKEN = re.compile(r"[a-z0-9]+(?:-[a-z0-9]+)*")

def tokenize(text):
    # One function for both indexing and querying, so the tokens agree.
    return TOKEN.findall(text.lower())

def build_index(chunks):
    """chunks: {chunk_id: text}"""
    postings = {}   # term -> {chunk_id: tf}
    lengths = {}    # chunk_id -> token count
    for chunk_id, text in chunks.items():
        tokens = tokenize(text)
        lengths[chunk_id] = len(tokens)
        for term in tokens:
            row = postings.setdefault(term, {})
            row[chunk_id] = row.get(chunk_id, 0) + 1
    avgdl = sum(lengths.values()) / len(lengths) if lengths else 0.0
    return postings, lengths, avgdl

def search(query, index, allowed, k=10, k1=1.2, b=0.75):
    """allowed: set of chunk IDs this user may read. It is required."""
    postings, lengths, avgdl = index
    n = len(lengths)
    scores = {}
    # set: count each term once. sorted: same addition order every run.
    for term in sorted(set(tokenize(query))):
        row = postings.get(term)
        if row is None:          # term is not in the index
            continue
        df = len(row)
        idf = math.log(1 + (n - df + 0.5) / (df + 0.5))
        for chunk_id, tf in row.items():
            if chunk_id not in allowed:   # filter BEFORE top-k
                continue
            norm = k1 * (1 - b + b * lengths[chunk_id] / avgdl)
            scores[chunk_id] = scores.get(chunk_id, 0.0) + idf * tf / (tf + norm)
    # Highest score first; equal scores are ordered by ID.
    ranked = sorted(scores.items(), key=lambda item: (-item[1], item[0]))
    return ranked[:k]

CHUNKS = {
    "c1": "Error E-4012: pump seal",
    "c2": "Pump guide: prime the pump daily",
    "c3": "Error E-4021: valve stuck. Reset valve, then pump.",
}
got = search("pump error E-4012", build_index(CHUNKS), allowed=set(CHUNKS), k=3)
expected = [("c1", 0.833876), ("c3", 0.241414), ("c2", 0.083457)]

assert [cid for cid, _ in got] == [cid for cid, _ in expected], got
for (cid, score), (_, want) in zip(got, expected):
    assert math.isclose(score, want, abs_tol=1e-5), (cid, score, want)
print("golden test passed")
```

`allowed` has no default on purpose. A caller who forgets it gets an error, not everyone's chunks.

#### Step 5: Read a failing test

Check scores as well as order, because some bugs leave the order intact.

| c1 score you see | Likely cause | Does the order change here? |
| --- | --- | --- |
| 0.720166 | Length ignored ($b=0$) | No |
| 1.834527 | Extra $(k_1+1)$ factor | No |
| 0.362148 | Base-10 logarithm | No |
| −1.024156 | Missing the `1 +` inside the IDF logarithm | Yes |

### Faded Example

> [!question] Part A: Accumulate by hand  
> Use the same three chunks with the query `valve pump`. Fill in the blanks.
>
| Quantity | Value |
| --- | --- |
| IDF of `valve` | ____ |
| `valve` contribution to c3 | ____ |
| `pump` contribution to c3 | ____ |
| c3 total | ____ |
| Full ranking | ____ |
>
> Then suppose this user may read only c1 and c2, and $k=1$. What does correct filtering return? What happens if you instead take the top 1 first and filter afterward?

> [!check]- Answer & Why
>
| Quantity | Value |
| --- | --- |
| IDF of `valve` | $\ln(8/3)=0.980829$, because only c3 contains it |
| `valve` contribution to c3 | $0.980829 \times \frac{2}{2+1.5}=0.560474$ |
| `pump` contribution to c3 | $0.133531 \times \frac{1}{2.5}=0.053413$ |
| c3 total | $0.613887$ |
| Full ranking | c3 (0.613887), c2 (0.083457), c1 (0.070280) |
>
> **Correct filtering returns c2.** Post-filtering first takes c3, then removes it, and returns nothing, although two readable chunks match. That loses recall. It also lets a restricted chunk ID into an intermediate result, where logging or a later change could expose it or its text.

> [!question] Part B: Rebuild the inner loop  
> Fill the three blanks without scrolling up.
>
> 
>
```python
for chunk_id, tf in row.items():
    if ____________:
        continue
    norm = k1 * (____________)
    scores[chunk_id] = ____________
```

> [!check]- Answer & Why
>
> 
>
```python
for chunk_id, tf in row.items():
    if chunk_id not in allowed:
        continue
    norm = k1 * (1 - b + b * lengths[chunk_id] / avgdl)
    scores[chunk_id] = scores.get(chunk_id, 0.0) + idf * tf / (tf + norm)
```
>
> - The permission check comes first, so a forbidden chunk never gets a score.
> - `norm` uses this chunk's length, so it belongs inside the inner loop.
> - `scores.get(chunk_id, 0.0) +` keeps earlier terms' points. With plain `=`, each new term would overwrite the running total.

### Boundary Conditions & Failure Modes

#### BM25 scores are not probabilities

A tempting rule is "0.83 means 83% relevant" or "refuse to answer below 0.5". Both are wrong.

- The query `error E-4012 seal` gives c1 a score of **1.279822**, which no probability can be.
- The query `pump` gives its best chunk, c2, only **0.083457**. That is still a correct first place for that query.
- Adding chunks changes $N$, $df$, and $avgdl$, so the same query and chunk can receive a different score.

Use scores to **order chunks for one query against one version of the index**. Do not compare them across queries, and do not treat one fixed threshold as an abstention rule.

#### Where the scorer or its inputs break

| Situation | What happens | What to do |
| --- | --- | --- |
| Fewer than $k$ readable chunks match | You get a shorter list, possibly empty | Treat an empty list as "no evidence supplied" downstream |
| Query and index use different tokenizers | Expected matches disappear | Use one `tokenize` function and rebuild the index after changing it |
| Fixed-size splitting cuts a table | A row can match `4012` while its column headers are elsewhere | Repeat headers across row groups; BM25 cannot restore them |
| A source document changes or is deleted | The index is a stale copy | Update or rebuild postings, lengths, and `avgdl` |
| A user's access is revoked | A cached `allowed` set may still permit access | Derive it from the source of truth for each query |

#### Multi-tenant statistics

The `allowed` filter controls which chunks are returned. It does not stop other chunks from affecting $N$, $df$, and $avgdl$. In a shared index, one tenant's uploads can change another tenant's scores and reveal something about that data.

For this design, build **one index per tenant**, then use `allowed` for user permissions within it. If restricted chunks must not influence scores even within a tenant, compute the statistics from the permitted set alone.

#### Locate a failure

For a query with a known gold evidence span, record each term's contribution in your trace.

- If no chunk contains the whole span, inspect chunking.
- If the gold chunk is readable but has no score, compare its tokens with the query's tokens.
- If it has a score but falls below the top $k$, inspect the contributions that put other chunks ahead.
- If it reaches the prompt and the answer is still wrong, inspect prompt assembly and generation.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted build  
> Close this unit and open a blank file.
>
> 1. Write `tokenize`, `build_index`, and `search` with permission filtering.
> 2. Before running anything, compute all three scores **by hand** for the query `late invoice INV-77`.
>
| ID | Chunk text |
| --- | --- |
| d1 | `Invoice INV-77 overdue` |
| d2 | `Refund policy for late invoice` |
| d3 | `Late fee: late invoices accrue a fee` |
>
> 3. Turn your numbers into a golden test and run it.

> [!check]- Answer & Why  
> Lengths are 3, 5, and 7, so $avgdl=5$. The length terms are 0.84, 1.2, and 1.56.
>
| Term | $df$ | IDF |
| --- | --- | --- |
| `inv-77` | 1 | 0.980829 |
| `invoice` | 2 | 0.470004 |
| `late` | 2 | 0.470004 |
>
| Rank | Chunk | Calculation | Score |
| --- | --- | --- | --- |
| 1 | d1 | $(0.980829+0.470004)/1.84$ | 0.788496 |
| 2 | d2 | $(0.470004+0.470004)/2.2$ | 0.427276 |
| 3 | d3 | $0.470004 \times 2/3.56$ | 0.264047 |
>
> The trap is d3: `invoices` is a different token from `invoice` because stemming is off. If you counted it, both the $df$ of `invoice` and d3's score are wrong.
>
> This test does not cover everything. Add three small ones: repeating a query word leaves scores unchanged, two identical chunks come back in ID order, and a forbidden chunk never appears.

> [!question] Transfer: the answer that vanished  
> A team keeps one index for two tenants. It takes the global top 5, removes the other tenant's chunks, then abstains if the best remaining score is below 0.5. After Tenant B uploads thousands of invoice documents, Tenant A's unchanged query starts returning "no answer". Give the possible causes and a fix.

> [!check]- Answer & Why  
> There are two problems with a shared cause, plus a threshold that makes things worse.
>
> - **Post-filtering:** Tenant B's chunks can fill the global top 5, leaving few or no chunks for Tenant A.
> - **Shared statistics:** the uploads make `invoice` more common, lowering its IDF, and can also move $avgdl$. Tenant A's scores change although its documents did not.
> - **Fixed threshold:** a relevant chunk can fall below 0.5 because of that change. The threshold never measured the probability of relevance.
>
> **Fix:** give each tenant its own index, apply user permissions during accumulation, and remove the fixed-score abstention rule. Decide abstention from whether the retrieved evidence supports the answer. To confirm which cause operated, compare the traces from before and after the upload.

### Retention Anchors

**Decision triggers**

- Exact codes or names matter: include lexical search.
- A score looks "low": compare it only with other scores for the same query and index.
- Permissions exist: filter before the top-k cut.

**Invariants**

- A score is the sum of contributions from distinct query terms.
- A chunk without a term gets nothing from that term.
- Indexing and querying use the same tokenizer.
- A forbidden chunk never enters `scores`.
- Expected test values come from hand calculation.

**Error traps**

- Writing `=` where the running total needs addition.
- Taking $df$ to mean total occurrences instead of the number of chunks.
- Testing only the order, which can hide a wrong formula.
- Splitting `e-4012` into separate pieces.
