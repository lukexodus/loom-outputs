## Anatomy of Dense Misses: IDs, Numbers, Negation

### Advance Organizer

You can now build **dense retrieval**: an encoder turns each chunk into a vector, and search returns the chunks whose vectors are closest to the query vector.

Two refreshers:

- **Gold evidence and Recall@k:** gold evidence is the source span that answers the query, and Recall@k is the share of gold evidence that appears in the top `k` results.
- **Exact nearest-neighbor search:** a flat index scores every stored vector, so it returns the true top `k` by vector score.

The second point matters here. If exact search misses the gold chunk, no search shortcut is to blame. The cause lies earlier, in the text that was encoded or in the vectors the encoder produced.

This unit covers three places where those vectors often fail, and gives you a small test to catch each one before a user does.

> [!question] Entry Prediction  
> A dense encoder reads this sentence: **"The warranty covers water damage."**
>
> Which of these gets the higher cosine similarity to it?
>
> - **X:** "The warranty does not cover water damage."
> - **Y:** "If your device gets wet, we pay for the repair."
>
> Commit to X or Y, and write one sentence saying why.

> [!check]- Answer & Why  
> With many encoders, **X scores as high as Y or higher**, although X says the opposite and Y says nearly the same thing. This depends on the model, so treat it as an expectation to test.
>
> X shares the topic and almost all the wording. The single word "not" reverses the meaning but may move the vector very little. A similarity score is not a judgment that two sentences agree.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the wrong error code

A support knowledge base holds two chunks:

- **Chunk A:** "Error E-4012: the payment gateway timed out. Retry after 30 seconds."
- **Chunk B:** "Error E-4021: the payment gateway rejected the card. Do not retry."

A user asks, **"How do I fix E-4012?"** Exact search ranks B above A. With `k = 1`, the model receives only B and answers "do not retry."

The answer is faithfully grounded in the supplied evidence, but the evidence is wrong. This is a **retrieval failure**, so rewriting the generation prompt will not repair it.

With one look-alike chunk, a larger `k` might rescue A. With forty sibling error codes, A can fall outside the top `k` altogether.

#### Representational: three blind spots

A **minimal pair** is two texts that are identical except for one detail.

| Blind spot | Minimal pair (one detail differs) | Production queries at risk |
| --- | --- | --- |
| Identifier (an exact code) | "Error **E-4012**" / "Error **E-4021**" | Error codes, invoice numbers, product codes, ticket IDs, version strings |
| Rare entity (a seldom-seen name) | "Dr. **Marchetti**'s clinic" / "Dr. **Marchesi**'s clinic" | Lesser-known people and places, internal project names, new product names |
| Number | "refund within **14** days" / "refund within **40** days" | Limits, prices, dates, thresholds, "under X", "at least Y" |
| Negation | "**includes** phone support" / "**does not include** phone support" | "without", "not", "except", "excluding" |

The first two rows are **identifier and rare-entity blur**: the vector captures the kind of thing ("a payment error", "a doctor's clinic") better than *which one* it is.

The last two rows are **weak sensitivity to numbers and negation**: changing the value or flipping the claim may barely change the score.

"Weak" does not mean "none." The vectors usually differ. The problem is that the difference can be too small, or can point the wrong way.

#### Abstract: the invariant

For a query `q`, a correct passage (the **target**) `t`, and a one-detail-off passage (the **foil**) `f`, define the **margin**:

$$
m = \cos(q, t) - \cos(q, f)
$$

- If $m > 0$, the target ranks above the foil.
- If $m < 0$, the foil ranks above the target.
- If $m$ is barely above zero, the order is fragile: a small rewording of the query or passage might flip it.

The rule to keep: **a detail affects ranking only as much as the encoder lets it move the score.** How important the detail is to your user does not enter the calculation.

A **minimal-pair probe** is the test that measures this margin on text you write yourself.

---

### First-Principles Mechanism & Misconceptions

#### Why the detail gets lost

Four causes stack up.

1. **One vector must summarize the whole chunk.** Topic, wording, names, and values all share a fixed-length list of numbers. A code that occupies a few tokens has no reserved slot.
2. **Training decides what is worth separating.** Encoders learn by pulling matching pairs together and pushing others apart. If the "others" mostly differ in topic, the encoder can succeed without ever telling E-4012 from E-4021.
3. **Codes arrive as fragments.** A tokenizer may split `E-4012` into pieces such as `E`, `-`, `40`, `12` (the exact split varies). The encoder receives text pieces, with no guarantee that it treats them as one exact name or as a quantity.
4. **The chunk is encoded before the query exists.** In a bi-encoder, query and chunk are encoded separately. The chunk vector cannot know that someone will later care about one particular digit.

Numbers carry a second problem. A query such as "refund window under 30 days" asks for a **comparison**. Cosine similarity measures the direction of two vectors. It never executes the check `14 < 30`.

#### When the blur actually hurts

A query is at real risk when all three of these hold:

1. The correct answer **depends on** the detail.
2. The corpus contains **near-twins** that differ in that detail.
3. A probe shows a **negative or thin margin**.

If your corpus documents only one error code, topic alone will find it, and the blur does no harm. Adding sibling documents can turn a passing system into a failing one with no code change.

**Permissions boundary:** near-twins can belong to different tenants, such as two customers' similar invoice numbers. The encoder knows nothing about who may read what. Apply tenant and access-control filters **before** taking the top `k`. In a flat index, that means skipping disallowed rows while scoring.

#### Locate the failure before blaming the encoder

```mermaid
flowchart TD
    A["Wrong answer"] --> B{"Gold span intact in a chunk this user may read?"}
    B -- "No" --> C["Check extraction, chunking, permissions"]
    B -- "Yes" --> D{"Deciding detail within the encoder input limit?"}
    D -- "No" --> E["Silent truncation"]
    D -- "Yes" --> F{"Gold chunk in exact-search top k?"}
    F -- "Yes" --> G["Check the ranking order and generation"]
    F -- "No" --> H["Dense miss: run a minimal-pair probe"]
    H --> I{"Margin negative or thin?"}
    I -- "Yes" --> J["Likely encoder blind spot"]
    I -- "No" --> K["Inspect other competing chunks and query format"]
```

A gold chunk inside the top `k` is not automatically safe. If its near-twin sits beside it in the prompt, the generator may use the wrong one.

#### Misconception: "A bigger or newer embedding model removes the need for lexical search"

> [!question] Predict  
> Your team replaces the encoder with a newer one whose vectors are eight times longer. Will the E-4012 problem be gone for good? What about a code created next month?

> [!check]- Answer & Why  
> **No guarantee in either case.** The new model may widen the margin on some codes and fail on others. A longer vector offers more room, but training still decides what that room records. A code created next month cannot have appeared in the training data.

**Refute.** Published tests show that these gaps are real. [Sciavolino et al. (2021)](https://arxiv.org/abs/2109.08535) found that a dense retriever trailed BM25 badly on simple questions about named entities, especially rare ones. The NevIR study ([Weller et al.](https://arxiv.org/abs/2305.07614)) found that many neural retrieval models handled negation no better than random ordering, or worse. Both tested models of their time, so they do not tell you how *your* model behaves. A probe does.

**Repair.** Keep a lexical path for exact-term queries. BM25 with identifier-preserving tokenization treats `E-4012` as one term: a chunk containing it earns score for that term, and a chunk containing only `E-4021` earns nothing for it. A rare term also gets a large IDF weight.

Know the limit of this repair. BM25 matches words, not logic. A search for "laptops **without** a touchscreen" can still favor chunks that advertise a touchscreen. For strict conditions, store the property as a field (for example, `has_touchscreen: false`) and check it in code.

---

### Contrasting Cases

#### Worked Example: probing an identifier

**Step 1. Name the deciding detail.** It is the error code.  
*Why:* the probe should test what the query depends on.

**Step 2. Write two passages that differ only there.**

- **A:** "Error E-4012: the payment gateway failed. See the recovery steps."
- **B:** "Error E-4021: the payment gateway failed. See the recovery steps."
- **Unrelated:** "The office is closed on public holidays."

*Why:* the original chunks also differed in "timed out" versus "rejected." Those words could rescue or sink a score and hide what the code itself does.

**Step 3. Encode with your model's query and passage formats,** using one model version.  
*Why:* a formatting mistake would look like a blind spot.

**Step 4. Score the query "How do I fix E-4012?"** The numbers below are invented for teaching, not measured from a real model.

| A (target) | B (foil) | Unrelated |
| --- | --- | --- |
| 0.83 | 0.84 | 0.21 |

**Step 5. Compute the margin and give it a scale.**

$$
m = 0.83 - 0.84 = -0.01
$$

The **topic gap** is the target score minus the unrelated score: $0.83 - 0.21 = 0.62$. The margin is $-0.01 / 0.62 \approx -1.6\%$ of that gap.

*Why:* raw score ranges differ between models, so comparing with an unrelated text gives a rough sense of size. This ratio is a teaching yardstick, not a standard metric with a pass threshold.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" width="100%" role="img" aria-label="Score line showing a large gap between unrelated and relevant passages, and a tiny gap between target and foil" font-family="sans-serif" font-size="13">  
 <text x="40" y="20" fill="currentColor">Scores for "How do I fix E-4012?" (svg_diagram)</text>  
 <line x1="40" y1="110" x2="640" y2="110" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="104" x2="40" y2="116" stroke="currentColor" />  
 <line x1="340" y1="104" x2="340" y2="116" stroke="currentColor" />  
 <line x1="640" y1="104" x2="640" y2="116" stroke="currentColor" />  
 <text x="40" y="132" text-anchor="middle" fill="currentColor">0.0</text>  
 <text x="340" y="132" text-anchor="middle" fill="currentColor">0.5</text>  
 <text x="640" y="132" text-anchor="middle" fill="currentColor">1.0</text>  
 <circle cx="166" cy="110" r="5" fill="currentColor" />  
 <text x="166" y="90" text-anchor="middle" fill="currentColor">unrelated 0.21</text>  
 <circle cx="538" cy="110" r="5" fill="currentColor" />  
 <text x="500" y="60" text-anchor="end" fill="currentColor">target E-4012: 0.83</text>  
 <line x1="490" y1="66" x2="536" y2="104" stroke="currentColor" />  
 <circle cx="545" cy="110" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="550" y="60" fill="currentColor">foil E-4021: 0.84</text>  
 <line x1="580" y1="66" x2="547" y2="104" stroke="currentColor" />  
 <path d="M166 142 V150 H538 V142" fill="none" stroke="currentColor" />  
 <text x="352" y="170" text-anchor="middle" fill="currentColor">topic gap 0.62</text>  
 <text x="565" y="172" fill="currentColor">margin -0.01</text>  
 <line x1="578" y1="158" x2="544" y2="118" stroke="currentColor" />  
</svg>

**Step 6. Reverse it.** Ask "How do I fix E-4021?", so that B is now the target. Suppose A scores 0.82 and B scores 0.85. The margin is $+0.03$.

*Why:* this direction passes, but B won **both** queries. The encoder leans toward B's text whichever code you ask for. Testing only the second direction would have given you false confidence.

**Step 7. Give the verdict.** **Fail**, because a pass requires a positive margin in both directions. Lookups by error code are at risk wherever sibling codes exist.

Here is the probe as plain code. You supply the two encoding functions.

```python
import math

def dot(u, v):
    total = 0.0
    for a, b in zip(u, v):   # walk both vectors together
        total += a * b
    return total

def cosine(u, v):
    return dot(u, v) / (math.sqrt(dot(u, u)) * math.sqrt(dot(v, v)))

def probe(encode_query, encode_passage, query, target, foil, unrelated):
    q = encode_query(query)
    target_score = cosine(q, encode_passage(target))
    foil_score = cosine(q, encode_passage(foil))
    unrelated_score = cosine(q, encode_passage(unrelated))
    margin = target_score - foil_score
    topic_gap = target_score - unrelated_score
    share = margin / topic_gap if topic_gap > 0 else None
    return margin, share

def both_directions(encode_query, encode_passage,
                    query_a, text_a, query_b, text_b, unrelated):
    first = probe(encode_query, encode_passage,
                  query_a, text_a, text_b, unrelated)
    second = probe(encode_query, encode_passage,
                   query_b, text_b, text_a, unrelated)
    passed = first[0] > 0 and second[0] > 0
    return first, second, passed
```

A margin of zero (up to rounding) is a special clue. Check whether the differing detail was cut off by the input limit, which would make both passages identical to the encoder.

#### Faded Example: probing a number

Steps 1 to 4 are done for you.

- **A:** "This adapter is rated for 40 volts."
- **B:** "This adapter is rated for 14 volts."

| Query | Score of A | Score of B | Unrelated |
| --- | --- | --- | --- |
| "adapter rated for 40 volts" | 0.78 | 0.76 | 0.18 |
| "adapter rated for 14 volts" | 0.77 | 0.75 | 0.18 |

> [!question] Complete steps 5 to 7  
> Compute both margins and their shares of the topic gap. Does the encoder pass? Which queries are at risk?

> [!check]- Answer & Why  
> **First direction (target A):** margin $= 0.78 - 0.76 = +0.02$. Topic gap $= 0.60$. Share $\approx +3.3\%$.
>
> **Second direction (target B):** margin $= 0.75 - 0.77 = -0.02$. Topic gap $= 0.57$. Share $\approx -3.5\%$.
>
> **Verdict: fail.** A wins both queries, so the positive first margin does not show that the encoder read the number. Queries that select equipment by a rating are at risk, which matters for safety when a corpus lists many similar parts.

#### Good probes and non-probes

| Case | Query | Passages | Valid test? |
| --- | --- | --- | --- |
| Negation, good | "plans that do **not** include phone support" | "Basic includes phone support." / "Basic does not include phone support." | **Yes.** Only one passage satisfies the query. |
| Rare entity, good | "Dr. Marchetti's clinic hours" | Same hours sentence, naming Marchetti / Marchesi | **Yes.** Only the name differs. |
| Non-example: yes/no question | "Does Basic include phone support?" | The same two Basic passages | **No.** Both passages address the question, one answering yes and one no. Neither is simply off target. |
| Non-example: too many changes | "How do I fix E-4012?" | The original chunks A and B | **No** as a probe. It shows a failure but cannot say which difference caused it. |

Do not confuse these blind spots with the **paraphrase miss** of lexical search. "Money back" failing to match "reimbursement" is a problem of different words with the same meaning. Here you have nearly the same words with a different meaning or referent.

---

### Exit Check (Unassisted Production)

Answer each question before opening its block.

> [!question] 1. Mechanism recall  
> Exact search scores every vector. Why can it still put the wrong product code first? Give two causes.

> [!check]- Answer & Why  
> Exact search guarantees the correct ordering **of the vector scores**, not of relevance. If the encoder places the foil's vector closer to the query, exact search reports that faithfully.
>
> Any two of these causes count: one fixed-length vector must summarize everything; training may never have rewarded separating the two codes; codes arrive as token fragments; the chunk was encoded without knowing the query.

> [!question] 2. Discrimination  
> Classify each failure as identifier blur, number or negation weakness, or something else.
>
> - (a) A search for part `88-A17` returns the page for `88-A71`.
> - (b) A price of "450" was split from its column header, so nobody can tell its currency.
> - (c) "Contracts with no automatic renewal" returns contracts that renew automatically.
> - (d) The deciding sentence sits past the encoder's input limit.

> [!check]- Answer & Why
>
> - **(a) Identifier blur.** The two codes are look-alikes.
> - **(b) Something else: chunking.** The meaning was lost before encoding, so changing encoders will not restore the header.
> - **(c) Negation weakness.** The topic matches, but the required property is reversed.
> - **(d) Something else: silent truncation.** The encoder never read the sentence. A blind spot concerns text the encoder *did* read.

> [!question] 3. Novel transfer  
> A software company indexes release notes for versions `3.1` and `3.10`. Users ask what broke in a given version.
>
> Write a two-direction minimal-pair probe, name the queries at risk, and propose one protection.

> [!check]- Answer & Why  
> **Passages (only the version differs):**
>
> - A: "Version 3.1 removes the old login method."
> - B: "Version 3.10 removes the old login method."
>
> **Queries:** "What broke in version 3.1?" (target A) and "What broke in version 3.10?" (target B). Add one unrelated passage for scale. Both margins must be positive.
>
> **At risk:** any question tied to a specific version where notes for similar version strings exist.
>
> **Protection:** store `version` as a metadata field and restrict candidates to the requested version before top `k`. A lexical path also helps if the tokenizer keeps `3.1` and `3.10` as distinct whole terms, so check that it does. Treating them as decimal numbers would wrongly make `3.1` equal to `3.10`.

> [!question] 4. Spiral link  
> A teammate says: "The exact-ID miss we saw in Chapter 1 was because our model was small. Upgrade it and delete BM25." Using what you know about how encoders learn closeness, reply in three sentences.

> [!check]- Answer & Why  
> A strong reply: "An encoder separates the distinctions its training rewarded, and a larger size does not guarantee that our particular IDs are among them. We should run two-direction probes on our own codes with both models before believing the upgrade helps. Even if it does, BM25 should stay for exact terms, especially codes created after the model was trained."
>
> **Why it works:** it ties the Chapter 1 symptom to a cause (training rewards), asks for a measurement, and keeps a method that matches exact terms by design. Note also that switching models requires re-encoding the whole corpus, since vectors from different model versions cannot be mixed.

---

### Retention Anchors

**Primitives**

- **Identifier and rare-entity blur:** the vector records the kind of thing better than which one.
- **Weak sensitivity to numbers and negation:** a changed value or a "not" may barely move the score.
- **Minimal-pair probe:** target and foil differ in one detail, only the target satisfies the query, and you test both directions.
- **Margin:** target score minus foil score.

**Causal edges**

- One vector per chunk, plus training that never rewarded a distinction → near-twins get similar scores.
- Near-twins in the corpus plus a detail-dependent query → the wrong evidence can be retrieved.
- Wrong evidence → an answer that is grounded but still wrong.
- Exact search still misses → look upstream of the index: chunking, permissions, truncation, or encoder.

**Refuted misconceptions**

- ✗ "A bigger or newer model makes lexical search unnecessary." → Probe your own details, and keep a lexical path for exact terms.
- ✗ "High cosine similarity means the texts agree." → Opposite claims can score very close.
- ✗ "One passing direction proves the encoder sees the detail." → It may simply prefer one passage.
- ✗ "BM25 fixes everything dense search misses." → Negation and numeric conditions may need an explicit field check.
