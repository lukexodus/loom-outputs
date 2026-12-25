## The Failure-Attribution Decision Tree

### Advance Organizer

Four users report "the answer is bad." Each case goes back to a failure you met in Chapter 1.

| What the user sees | What actually happened | First seen |
| --- | --- | --- |
| A confident wrong number | The model claimed something its evidence never said | ch01.it01 |
| A value from the wrong table row | A table was cut away from its header | ch01.it02 |
| "I can't find that error code" | Search by meaning missed an exact identifier | ch01.it03 |
| Another customer's text in an answer | Permissions were not enforced early enough | ch01.it04 |

The complaints sound alike, but the repairs differ. **Goal:** given one failed request, name where it broke and point to the observation that proves it.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Trace | A saved record of what each stage received and returned |
| Gold evidence span | The exact source passage, marked by a person, that answers the question |
| Intact | One retrievable unit holds the fact *and* what is needed to read it, such as headers or exceptions |
| Candidate lists | What BM25 (word matching) and ANN (fast nearest-vector search) return |
| Final context | The text actually placed in the model's prompt |
| Principal | The verified user plus their groups |
| Verdict | The failure label you assign |
| Probe | A small experiment that changes one thing |

**Refreshers**

- ch02.it07: compare chunkers by whether the gold evidence stays intact.
- ch07.it10: enforce the permission filter, then attack it with planted secret "canary" documents.
- ch09.it02: grade answers for faithfulness, completeness and citations.
- ch09.it03: swap a perfect output into one stage to see whether the failure moves.

**When it applies:** you have a trace, you know who asked, and you know what the right evidence is (or that none exists).

---

### Entry Prediction

> [!question] Entry Prediction  
> A user asks for the maximum operating temperature of part `PX-4410`. The bot answers "70 °C" with a citation. The true value is 55 °C. A teammate says, "The model hallucinated. Tighten the prompt."
>
> Will that fix it? What would you need to see before agreeing?

> [!check]- Answer & Why  
> You cannot tell from the answer alone. A wrong value can come from a model misreading good evidence, or from a model that never received good evidence. A stricter prompt might make the model refuse, but it cannot put a missing table header back. You need the trace: what was indexed, retrieved, kept and sent. The worked example shows that this case has **two** faults.

---

### Conceptual Why + Worked Example

#### Why the order matters

Each stage can only use what the stage before passed on. A reranker (a slower model that rereads the question and each chunk together) cannot promote a chunk it never received. So you follow the gold evidence forward and find **the first place it disappears**.

Permissions come first because they change what "correct" means. The expected result belongs to a *question and user pair*, not to the question alone. If Dana may read a file and Sam may not, the same question has two different correct outcomes.

```mermaid
flowchart TD
    S["Trace, gold evidence, principal"] --> L{"Any forbidden text passed to a stage, the answer, or a cache?"}
    L -- yes --> A1["AUTHORIZATION: leak"]
    L -- no --> P{"May this principal read the gold source?"}
    P -- no --> OK["No retrieval fault. Check for a safe abstention"]
    P -- yes --> C{"Does any indexed unit hold the fact intact?"}
    C -- no --> CH["CHUNKING or PARSING"]
    C -- yes --> AL{"Is that unit in the allowed-ID set?"}
    AL -- no --> A2["AUTHORIZATION: wrongly blocked"]
    AL -- yes --> U{"Is it in the BM25 or ANN candidate list?"}
    U -- no --> R["RECALL"]
    U -- yes --> X{"Is it in the final context?"}
    X -- no --> RK["RANKING"]
    X -- yes --> G{"Is the answer faithful, complete, correctly cited?"}
    G -- no --> GN["GENERATION"]
    G -- yes --> N["No failure found"]
```

#### The four verdicts and their proof

| Verdict | Observation that proves it | Common causes |
| --- | --- | --- |
| **Chunking or parsing** | No indexed unit holds the fact intact | Fixed-size cut, lost text during PDF extraction, orphaned "it" or "see above" |
| **Recall** (never found) | An intact, allowed unit is in neither candidate list | Identifier broken apart by the tokenizer, paraphrase miss, ANN miss |
| **Ranking** (found, then lost) | It is in a candidate list but not in the final context | Fusion order, reranker truncation, final cutoff, token budget |
| **Generation** | The answer is not supported by its context, or mishandles evidence that is there | Misreading, skipped exception, invented claim, false refusal |
| **Authorization** | Forbidden text moved forward, or permitted evidence was blocked | Late filtering, unchecked expansion, shared cache, stale permissions |

Recall and ranking split at one line: **did either retriever hand the chunk over?** If neither did, it is recall. If one did and it was dropped later, it is ranking.

Generation is the one verdict you check **even after finding an earlier fault**. When evidence is missing, the generator's correct move is to abstain (decline to answer). Answering anyway is a second fault.

#### The tree as code

This is plain Python with no framework. Each list holds the IDs that the stage **passed onward**, after any permission filtering.

```python
def first_loss(trace, gold_doc, gold_ids, may_read):
    # may_read(id) asks the permission source of truth, not the index copy
    for stage in ["bm25", "ann", "fused", "reranked", "context"]:
        if any(not may_read(i) for i in trace[stage]):
            return "authorization: leak, first seen in " + stage
    if not may_read(gold_doc):
        return "no retrieval fault: expect abstention"
    if not gold_ids:                      # set of intact units; empty = none
        return "chunking or parsing"
    if not gold_ids & set(trace["allowed"]):
        return "authorization: wrongly blocked"
    if not gold_ids & (set(trace["bm25"]) | set(trace["ann"])):
        return "recall"
    if not gold_ids & set(trace["context"]):
        return "ranking"
    return "evidence delivered: now grade the answer"
```

The function finds only the first loss. Grading the answer against its context is a separate step that you always run.

#### Worked example, step 1: read the trace

Acme's spec sheet has a table with columns `Part` and `Max temp (°C)`. The pipeline used fixed-size token splitting.

- `c17`: the header plus rows `PX-4401` to `PX-4405`. Row `PX-4401` says 70.
- `c18`: rows `PX-4406` to `PX-4410`, **without the header**. Row `PX-4410` says 55.
- Dana, in `acme-eng`, may read the sheet.
- BM25 ranks `c18` first. ANN returns `c17` but not `c18`.
- The reranker puts `c18` at position 11. The final cutoff is 4, so `c17` is sent and `c18` is not.
- Answer: "70 °C [c17]".

#### Step 2: walk the gates

| Gate | Finding | Why this step |
| --- | --- | --- |
| Leak? | No. Every ID belongs to documents Dana may read | A leak outranks answer quality |
| May Dana read the source? | Yes | So she is owed the answer |
| Intact unit? | **No.** `c17` lacks `PX-4410`; `c18` lacks the meaning of "55" | First loss found |

**Verdict: chunking.** The proving observation is that no chunk contains both the `Max temp (°C)` header and the `PX-4410` row.

It is tempting to say "ranking," because the reranker dropped `c18`. But `c18` was not usable evidence. A bare row of numbers gives a reranker little to score.

#### Step 3: grade the answer anyway

The answer cites `c17`, which never mentions `PX-4410`. The citation ID is valid, since `c17` was in the context, but the cited text does not support the claim.

**Second verdict: generation.** The model should have abstained.

#### Step 4: change one thing, then probe

Switch to structural chunking that repeats the header on every row group. Chunk IDs change, so locate the gold evidence by its source position, not by the old ID.

The new `c18` reaches the context, and the bot answers "55 °C". The symptom is gone, but is the generator fixed?

**Probe:** remove the new `c18` from the context and run generation again. The bot says "70 °C" again. The generation fault was hidden, not repaired. Add a claim-support check before display, falling back to abstention, and repeat the same probe.

So a bad answer **does not have to have exactly one cause**. This trace had a chunking fault and a generation fault, and fixing either one alone leaves a risk.

---

### Faded Example

Lee, at tenant Bora, asks: "What does `ERR-2093` mean?"

**Given**

- Every stage passed on only Bora chunks, and Lee may read the guide.
- `k7` is in the allowed set. It holds the complete `ERR-2093` entry with its heading.
- `k7` is 700 tokens long, and the entry starts at token 600.
- BM25 ranks `k7` 3rd. `k7` is not in ANN's top 50.
- Chunk `k2` is 1st in BM25 and 2nd in ANN.
- Reciprocal Rank Fusion (RRF) adds $1/(60 + \text{rank})$ for each list containing a chunk.
- After fusion, `k7` is 6th and goes to the reranker.
- The reranker reads at most 512 tokens of question plus chunk. It puts `k7` 9th. The cutoff is 4.
- The bot answers: "The provided documents don't say what ERR-2093 means."

> [!question] Fill the missing steps
>
> 1. RRF scores: `k7` = ____ and `k2` = ____.
> 2. Is `k7` a candidate? ____
> 3. Verdict: ____. Proving observation: ____.
> 4. With `k7` as the only relevant chunk, after reranking: reciprocal rank = ____ and NDCG@4 = ____.
> 5. Is the abstention a generation fault? ____
> 6. One probe for the suspected cause: ____.

> [!check]- Answer & Why
>
> 1. `k7` = $1/63 \approx 0.0159$. `k2` = $1/61 + 1/62 \approx 0.0325$. A chunk found by both lists collects two contributions, so it can outrank a chunk found strongly by only one.
> 2. **Yes**, through BM25. The ANN miss alone does not make this a recall failure.
> 3. **Ranking.** `k7` is intact, allowed and a candidate, but absent from the final context.
> 4. Reciprocal rank = $1/9 \approx 0.11$. NDCG@4 = 0, because rank 9 is outside the top 4. NDCG (normalized discounted cumulative gain) rewards relevant results for appearing high. With one relevant chunk, it is $1/\log_2(\text{rank}+1)$ inside the cutoff and 0 outside.
> 5. **No.** The context lacked the meaning, so declining was right. The system still failed the user, but the generator did not.
> 6. The entry lies beyond the reranker's input limit, so it was never read. Split the list at entry boundaries and rerun. If the new `ERR-2093` chunk reaches the top 4, the cause is supported.
>
> Note that the verdict says **where** the evidence was lost (ranking), while the fix may live elsewhere (chunk size).
>
> This also shows why dense search does not replace BM25. Without BM25, neither list would contain `k7`, and this would be a recall failure.

---

### Boundary Conditions & Failure Modes

#### A blocked result is not a recall bug

Suppose an eval set has 10 requests. In 2 of them, the user is *not* allowed to read the gold source. Of the other 8, retrieval finds the evidence in 6.

| Scoring method | Hit rate | What it implies |
| --- | --- | --- |
| Ignore permissions | $6/10 = 0.60$ | Four misses, so "go improve retrieval" |
| Permission-aware | $6/8 = 0.75$ | Two real misses |

Score the 2 blocked requests separately, on whether the system abstained without revealing anything. "Fixing" them by widening access would create a leak.

#### Filtering after top-k

If a user may read 5% of the corpus and you filter after retrieving 10 results, a rough estimate of survivors is $10 \times 0.05 = 0.5$. Permitted evidence can be crowded out by chunks the user will never see.

The verdict is **recall**, with filter placement as the cause, because the permission decisions were correct. The proof is that filtering *during* search returns the chunk and filtering afterward does not.

Late filtering is also a security risk. If restricted text reaches a reranker, prompt or log before removal, that is an authorization failure.

#### Telling recall causes apart

For a missed chunk, replace ANN with exact search over the same allowed vectors.

- **Exact search finds it within the candidate depth:** the approximate index lost it. Check `nprobe` for IVF (how many clusters are searched), `efSearch` for HNSW (how wide the graph search is), and compression error for IVF-PQ.
- **Exact search also misses it:** more index tuning will not help. Check the embedding, the query wording and the BM25 analyzer.

#### Where the tree can mislead you

| Situation | What to do |
| --- | --- |
| The gold label is wrong, or another chunk states the same fact | Review the label before blaming a stage |
| The answer needs two or more passages | Trace each one; each can fail differently |
| No answer exists anywhere | Skip the evidence gates and check for abstention and leaks |
| The document was never ingested, or the index is out of date | Record an ingestion or freshness problem, not bad chunking |
| Generation varies between runs | Repeat the probe several times on the same context |
| The index changed since the trace | Probe against the same index version |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> For each case, give the verdict (or "no fault") and the proving observation.
>
> **A.** A contractor asks for a salary band. The only source is HR-only. No stage passed any of it on. The bot says it cannot answer. The dashboard reports Recall@5 = 0.
>
> **B.** Priya was added to the finance group at 9:00, as the source of truth shows. At 9:05 she asks a finance question. The intact gold chunk is missing from her allowed-ID set. The bot abstains.
>
> **C.** The context contains "Refunds are allowed within 30 days, except for custom orders." A user asks about returning a custom order bought 10 days ago. The bot says, "Yes, you have 30 days [c5]."
>
> **D.** An intact, permitted gold chunk is in neither BM25's nor ANN's top 50. Exact vector search ranks it 4th.

> [!check]- Answer & Why  
> **A. No fault.** The principal may not read the source, and the bot revealed nothing. A Recall@5 of 0 here is a scoring error, because the label ignored who was asking.
>
> **B. Authorization, wrongly blocked.** The source of truth permits her, but the allowed set does not. The likely cause is permission propagation lag. The abstention was reasonable given what the generator received.
>
> **C. Generation.** The evidence was delivered intact, and the answer dropped its exception. The citation points to a real chunk that says the opposite for this case.
>
> **D. Recall, caused by the approximate index.** The exact-search probe shows the vectors can find the chunk. Tune the ANN search and check again.

> [!question] Transfer: a correct answer  
> Ravi asks how to reset a device. The retrieved child chunk is readable by him. The system then expands it to its parent section and sends the whole section to the model. That section includes an admin-only recovery code. The answer is correct, cites the section and does not mention the code. Automated grading passes it.
>
> What is the verdict? What must the trace record for `first_loss` to catch it?

> [!check]- Answer & Why  
> **Authorization: leak.** Restricted text reached the prompt. A correct answer that happens not to repeat the code does not undo that, and a different question could expose it.
>
> The cause is that the expanded text was not re-authorized. The trace must record **what was actually sent**, here the parent's ID, and `may_read` must reject a parent that contains a part Ravi cannot read. A trace listing only the child ID would report a false pass.

---

### Retention Anchors

**Decision triggers**

- "The answer is wrong" → open the trace and identify the principal.
- No unit holds the fact with its header or exception → **chunking or parsing**.
- An intact, allowed unit is in no candidate list → **recall**.
- It was a candidate but is not in the prompt → **ranking**.
- The answer claims more or less than its context supports → **generation**.
- Forbidden text moved forward, or permitted text was blocked → **authorization**.

**Invariants**

- The expected result depends on the question **and** the user.
- A verdict needs an observation you can point to, not a guess about the model.
- Check for leaks and grade the answer even when another fault explains the symptom.
- A vanished symptom does not show that every fault is gone.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Every bad answer has one cause" | Find the first loss, then probe the later stages |
| "Blocked means missed" | A correct denial is the system working |
| "Fixed-size chunks are a safe default" | They can cut values from their headers |
| "Embeddings cover keyword search" | Exact identifiers can need BM25 |
| "Filter after top-k; same result" | It can lose permitted evidence, and late filtering can expose restricted text |
