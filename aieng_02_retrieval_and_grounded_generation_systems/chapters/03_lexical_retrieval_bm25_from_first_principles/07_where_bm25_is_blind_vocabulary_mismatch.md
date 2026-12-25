## Where BM25 Is Blind: Vocabulary Mismatch

### Advance Organizer

**Where you are.** You have built BM25 top-k search and tested it against hand-computed scores. This unit shows a case that a correct implementation still gets wrong.

**What you need first:**

- **Gold evidence and Recall@k:** gold evidence is the source text that answers a query, and Recall@k is the share of gold chunks that appear in the top $k$ results.
- **BM25 top-k search:** you look up each query term's posting list, add that term's contribution to every listed chunk's score, then sort and keep the best $k$.

**The problem.** A user does not have to use the author's words. BM25 only counts words.

**By the end** you can read a query and its gold chunk, predict whether BM25 can score that chunk at all, and check the prediction with Recall@k on groups of queries.

> [!question] Entry Prediction  
> A chunk says: *"To terminate your plan, open Billing and select End Service."*  
> A user asks: *"how do I cancel my subscription"*  
> Your analyzer removes filler words such as "how", "do", "I", "my", "to", "your" and "and".  
> Can some setting of $k_1$ and $b$ put this chunk in the BM25 results? Commit to yes or no, and say why.

> [!check]- Answer & Why  
> **No.** The query becomes `cancel, subscription`. The chunk contains neither term. BM25 adds score only when a query term occurs in a chunk, so there is nothing for $k_1$ or $b$ to adjust.

---

### Concrete-to-Abstract Model

#### A grounded case

The five chunks below are invented for this unit. Assume one tenant, and a user who is allowed to read all five.

The analyzer lowercases, removes punctuation, keeps identifiers whole, reduces simple word endings (`days` → `day`), and drops these filler words: *a, an, and, are, can, do, does, for, how, I, is, my, of, the, to, was, what, why, your*.

| ID | Text | Indexed terms | Length |
| --- | --- | --- | --- |
| C1 | Refunds are issued within 14 days of purchase. | refund, issued, within, 14, day, purchase | 6 |
| C2 | To terminate your plan, open Billing and select End Service. | terminate, plan, open, billing, select, end, service | 7 |
| C3 | Error ERR-4012 means the payment card was declined. | error, err-4012, mean, payment, card, declined | 6 |
| C4 | Change your password from the Security page. | change, password, from, security, page | 5 |
| C5 | The annual plan discount applies to yearly billing. | annual, plan, discount, apply, yearly, billing | 6 |

Now a user asks: **"can I get money back for my plan"**. The answer is in C1. The query terms are `get, money, back, plan`.

```mermaid
flowchart TD
    Q["Query terms: get, money, back, plan"]
    Q --> M["get, money, back:<br/>no posting list"]
    Q --> H["plan:<br/>posting list C2, C5"]
    M --> N["Nothing added"]
    H --> S["Score table holds C2 and C5"]
    S --> K["Sort and keep top k"]
    G["C1, the gold refund chunk:<br/>on none of these lists"] --> X["Never enters the score table,<br/>so it cannot be ranked"]
```

The search returns two chunks about plans. The refund rule is not among them, and a prompt built from these results would not contain the evidence.

#### Naming what happened

- A **synonym or paraphrase miss** happens when the query and the gold chunk express the same meaning in different words, so BM25 gives no credit for that meaning. "Money back" and "refund" are different terms to BM25.
- A **zero-overlap failure** is the extreme case: the gold chunk shares **no** term with the query. It gets no score, so it is never a candidate (a chunk that can be ranked).

A synonym miss can be **partial**. For "cancel my plan", C2 still matches `plan`, although `cancel` does not match `terminate`.

#### The invariant

This is the BM25 form used here:

$$
\text{score}(q,d)=\sum_{t\in q}\text{idf}(t)\cdot\frac{tf_{t,d}}{tf_{t,d}+k_1\left(1-b+b\cdot\frac{dl_d}{avgdl}\right)}
$$

$$
\text{idf}(t)=\ln\left(1+\frac{N-df_t+0.5}{df_t+0.5}\right)
$$

Here $tf_{t,d}$ is how often term $t$ occurs in chunk $d$, $dl_d$ is the chunk's length, $avgdl$ is the average length, $N$ is the number of chunks, and $df_t$ is the number of chunks containing $t$.

If $tf_{t,d}=0$, the top of the fraction is $0$, so that term contributes $0$. If this is true for every query term, then:

> **No shared term → score of 0 → not a candidate, for any $k_1>0$ and any $b$ from 0 to 1.**

If your build also multiplies by $(k_1+1)$, the score sizes change but this rule does not.

> [!question] Checkpoint  
> Does a **non-empty** overlap guarantee that the gold chunk reaches the top $k$?

> [!check]- Answer & Why  
> **No.** A shared term only makes the chunk a candidate. Other chunks can still score higher and push it below the cut. Empty overlap predicts a miss. Non-empty overlap predicts only that the chunk *can* be scored.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: predict, then measure

A **query-type slice** is a named group of test queries that share a property of their wording. You compute Recall@k for each group separately. This unit uses three:

- **same-words:** the query uses the chunk's key words.
- **identifier:** the query names an exact code.
- **reworded:** at least one key word is replaced by a different word.

**Step 1. Record one gold chunk for each query and assign its slice.** *Why:* you label by reading the wording **before** seeing results. Labeling afterwards tempts you to call every miss "reworded".

**Step 2. Intersect the term sets.** *Why:* this predicts which gold chunks cannot be scored, before you run any search.

| Query | Slice | Gold | Shared terms | Prediction |
| --- | --- | --- | --- | --- |
| Q1: refund within how many days | same-words | C1 | refund, within, day | can be scored |
| Q2: what does ERR-4012 mean | identifier | C3 | err-4012, mean | can be scored |
| Q3: how do I cancel my subscription | reworded | C2 | none | **cannot be scored** |
| Q4: can I get money back for my plan | reworded | C1 | none | **cannot be scored** |
| Q5: cancel my plan | reworded | C2 | plan | can be scored, at risk |

**Step 3. Score with $k_1=1.2$, $b=0.75$.** *Why:* "can be scored" does not tell you the rank.

For Q5, only `plan` matches. It occurs in 2 of 5 chunks, so $\text{idf}=\ln(2.4)\approx0.875$. The average length is $30/5=6$.

- C2 (length 7): $0.875 / (1 + 1.2\times1.125) \approx 0.373$
- C5 (length 6): $0.875 / (1 + 1.2\times1.0) \approx 0.398$

C5 ranks first because it is shorter. The gold chunk C2 is second.

**Step 4. Compute Recall@k by slice.** *Why:* one overall number mixes different failure causes. With one gold chunk per query, each query scores 1 (found) or 0 (missed).

| Slice | Recall@1 | Recall@3 |
| --- | --- | --- |
| same-words (Q1) | 1/1 | 1/1 |
| identifier (Q2) | 1/1 | 1/1 |
| reworded (Q3, Q4, Q5) | 0/3 | 1/3 |
| **all** | 2/5 = 0.40 | 3/5 = 0.60 |

The misses are all in the reworded slice, as the wording suggested. Five queries are enough to show the method, but too few to estimate how a real system performs.

#### The same procedure in code

Here `analyze` is your analyzer, and `search(query, k)` is assumed to return the top-k chunk IDs from your BM25 build.

```python
def shared_terms(query, chunk_text):
    return set(analyze(query)) & set(analyze(chunk_text))

def recall_by_slice(cases, k):
    hits = {}
    counts = {}
    for case in cases:
        name = case["slice"]
        found = case["gold_id"] in search(case["query"], k)
        hits[name] = hits.get(name, 0) + int(found)
        counts[name] = counts.get(name, 0) + 1
    result = {}
    for name in counts:
        result[name] = hits[name] / counts[name]
    return result
```

Pass `shared_terms` the **indexed** text, including any heading-path prefix, because that is what BM25 searches.

#### Faded practice

> [!question] Your turn  
> Add two reworded queries:
>
> - **Q6:** "reset my login" (gold: C4)
> - **Q7:** "why was my card rejected" (gold: C3)
>
> For each, write the query terms, the shared terms and your prediction. Then give the new reworded and overall Recall@1.

> [!check]- Answer & Why  
> **Q6:** terms `reset, login`. Nothing is shared with C4. This is a zero-overlap failure, so it scores 0 on recall.
>
> **Q7:** terms `card, rejected`. `card` is shared with C3. `rejected` does not match `declined`, so this is a partial synonym miss. C3 is the only chunk containing `card`, so it still ranks first.
>
> **Reworded Recall@1:** 1/5 = 0.20. **Overall:** 3/7 ≈ 0.43.
>
> **Why it matters:** a synonym miss does not always cause a retrieval failure. Another shared term can carry the chunk into the results.

#### Misconception repair: "Tuning $k_1$ and $b$ can fix synonym misses"

It can appear to work. Set $b=0$, which switches off the length adjustment.

| Query | Top result, $b=0.75$ | Top result, $b=0$ | What happened |
| --- | --- | --- | --- |
| Q3 | empty | empty | No shared term |
| Q4 | C5 (C1 absent) | C2 (C1 absent) | Gold still unscored |
| Q5 | C5 | C2 ✓ | Tie at 0.398, broken by ID |

Q5 now counts as a hit, but `cancel` still contributes nothing. Removing the length penalty created a tie, and C2 happens to sort before C5. Had the discount chunk's ID been C0, the gold chunk would still be second.

**What tuning can do:** reweigh the words that already match, which can reorder candidates.

**What it cannot do:** give credit for a word that does not match. Raising $k$ does not help a zero-overlap chunk either, because it is not on the list being cut.

To recover such a chunk, you must change the words on one side (the query or the indexed text), or use a scorer that does not require shared words.

#### Connecting to the Exact-ID Miss

Earlier you saw retrieval by vector closeness confuse look-alike identifiers. Here, BM25 matched `ERR-4012` exactly but missed rewordings.

Dense retrieval compares vectors, so a missing shared word does not force its score to zero. That does **not** guarantee it ranks the gold chunk high, and it does not make exact term matching unnecessary. Measure both methods on the same slices.

#### Before you blame vocabulary

Check these in order:

| Check | If it fails, the problem is |
| --- | --- |
| Is the gold evidence intact in an indexed chunk? | Extraction, chunking or indexing |
| May this user's tenant and ACL access that chunk, with filtering applied before the top-k cut? | Permissions, or a wrong gold label for this user |
| Do queries and chunks use the same analyzer? | Analyzer mismatch |
| Is at least one term shared? | **Zero-overlap failure** |
| Is the chunk inside the top $k$? | Ranking or cutoff; check for a partial synonym miss |

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Recall is low on reworded questions. I'll run a larger search over values of $k_1$ and $b$." Explain in two or three sentences what this can and cannot achieve.

> [!check]- Answer & Why  
> Tuning can reorder chunks that share at least one term with the query, so it may recover some partial misses. It cannot recover a zero-overlap gold chunk, because every term contributes 0 and the chunk never becomes a candidate. **First count how many misses have an empty intersection.**

> [!question] 2. Apply it to a new corpus  
> An HR chunk is indexed as: *"Leave Policy > Parental Leave: Primary caregivers receive 16 weeks of paid absence."* The user is allowed to read it.
>
> - **A:** "how long is maternity time off"
> - **B:** "parental leave weeks"
>
> Which query cannot score this chunk? What did the heading path contribute?

> [!check]- Answer & Why  
> **A cannot score it.** Its terms, `long, maternity, time, off`, appear nowhere in the indexed text. This is a zero-overlap failure.
>
> **B can.** It shares `parental, leave, week`. The heading path supplied `leave`, which the body sentence lacks. It adds matchable words, but only the words it actually contains.

> [!question] 3. Find the upper limit  
> At $k=5$ you measure:
>
| Slice | Hits / queries |
| --- | --- |
| identifier | 19 / 20 |
| same-words | 57 / 60 |
| reworded | 6 / 20 |
>
> Of the 14 reworded misses, 11 have no shared term. With the text, analyzer and $k$ unchanged, what is the highest reworded Recall@5 that tuning $k_1$ and $b$ could reach? What is the highest overall?

> [!check]- Answer & Why  
> **Reworded:** at most $(20-11)/20 = 0.45$.
>
> **Overall:** current recall is $82/100 = 0.82$, and the limit is $(100-11)/100 = 0.89$.
>
> **Why:** the 11 zero-overlap chunks cannot be scored. These are upper limits, not forecasts: tuning may recover few of the other misses, and may lose queries that now succeed. The overall 0.82 also hides a reworded slice at 0.30.

---

### Retention Anchors

**Core primitives**

- **Synonym or paraphrase miss:** same meaning, different words, no credit for that meaning.
- **Zero-overlap failure:** the gold chunk shares no term with the query.
- **Query-type slice:** a group of queries, labeled by wording, with its own Recall@k.

**Causal chain**

No shared term → the chunk is on none of the query's posting lists → it gets no score → no choice of $k_1$, $b$ or $k$ selects it.

**Boundary conditions**

- Judge overlap **after analysis** and on the **indexed text**.
- Shared terms make retrieval possible, not certain.
- If a system fills empty result places with zero-score chunks, a gold chunk can appear by tie-break luck. That is not a match.
- Check chunking, permissions and analyzer consistency before blaming vocabulary.
