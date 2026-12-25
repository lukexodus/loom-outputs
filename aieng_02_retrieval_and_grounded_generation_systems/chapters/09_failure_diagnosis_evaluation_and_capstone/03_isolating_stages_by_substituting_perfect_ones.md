## Isolating Stages by Substituting Perfect Ones

### Advance Organizer

Your pipeline gave a wrong answer. It has many stages, and the answer alone does not say which one failed.

This unit gives you one experimental method: **replace one stage with a perfect or exhaustive version, hold everything else fixed, and see what changes.** It is your one-variable-at-a-time comparison, aimed at a single failure.

Four ideas you will reuse:

- **Index recall:** approximate nearest neighbor (ANN) search trades exactness for speed, and index recall measures how many of the exact top results it still returns.
- **Recall ceiling:** a reranker can only reorder the candidates the first stage hands it.
- **Enforcement loop:** citations are validated before display, repair is bounded, and failure falls back to abstention.
- **Trustworthy eval set:** each query has a labeled *gold evidence span* (the source text that justifies the right answer) and belongs to a workload slice.

#### Four failures from one support desk

A pump maker runs one assistant for several dealers. Each dealer is a tenant. In all four cases below, **the needed fact is in the corpus.**

| Case | Query | What the user sees | Where the fact lives |
| --- | --- | --- | --- |
| A | "Max operating temperature of TX-40B?" | "12 °C" | A row in a specification table |
| B | "What does error E-4471 mean?" | The meaning of E-4417 | A list of error codes |
| C | Dealer Borealis: "What is our TX-40B discount?" | "I can't find that." | A Borealis-only memo |
| D | "Return window for an opened pump?" | "30 days [P1]" (correct: 14) | The returns policy |

> [!question] Entry Prediction  
> Take case D. Which stage do you think is broken? Name **one experiment** that could prove you wrong. Write both down before continuing.

> [!check]- Answer & Why  
> The answer alone cannot tell you. The policy may never have reached the model, or it may have arrived and been misread. A good first experiment is to hand the generator the correct policy text directly and run it. If it now says 14, look upstream. If it still says 30, the generation side fails even with the right evidence. If you predicted "retrieval" without a test, hold on to that guess. The misconception section returns to it.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: check the evidence, then swap

Think of testing a string of holiday lights. You put a known-good bulb in one socket. If the string lights up, the old bulb was a problem. If it stays dark, either that bulb was fine or something else is *also* broken.

A pipeline works the same way, with one addition: you can follow the gold evidence through it and see where it gets dropped.

```mermaid
flowchart TD
    D["Source documents"] --> C["Offline: parse and chunk"]
    C --> I["Offline: build BM25 and vector indexes"]
    Q["Online: query and principal"] --> F["Allowed-ID set"]
    F --> B["BM25 search"]
    F --> A["ANN search"]
    I --> B
    I --> A
    B --> R["Rank fusion and depth cut"]
    A --> R
    R --> K["Rerank and final cutoff"]
    K --> P["Pack context"]
    P --> G["Generate and enforce citations"]
    S1["SWAP: hand-made correct chunk"] -.-> C
    S2["SWAP: exact search"] -.-> A
    S3["SWAP: perfect reranker"] -.-> K
    S4["SWAP: gold context"] -.-> G
```

#### Representational: each swap asks one question

| Swap | What you replace | What you put there | Question it answers |
| --- | --- | --- | --- |
| Correct chunk | Parsing and chunking of one document | A hand-made intact chunk, indexed among all the others | Did damaged text cause this? |
| **Exact search in place of ANN** | The approximate index | A score for every allowed full vector | Did the approximation lose it? |
| Perfect reranker | The reranker | Code that puts the gold chunk first among the *same* candidates | Did the ordering cause it? |
| **Gold-context generation test** | Everything before generation | The gold evidence itself | Can the generator succeed with the right evidence? |

The two bold swaps need careful definitions.

**Gold-context generation test.** Skip retrieval. Build the context from the gold span in the *source document*, including whatever is needed to read it, such as a table header. Keep the same prompt layout, ID labels, model, settings, and enforcement loop.

**Exact search in place of ANN.** Keep the same chunks, embedding model, query format, access filter, and `k`. Only the search method changes: score every allowed vector (your flat index) instead of using HNSW or IVF-PQ.

#### Abstract: the invariant

Write the pipeline as a chain of stages:

$$
a = f_n(f_{n-1}(\cdots f_1(x)))
$$

Replace exactly one stage $f_i$ with a perfect version $f_i^*$. Let $P$ be 1 for a passing answer and 0 for a failing one.

$$
\Delta_i = P(\text{with } f_i^*) - P(\text{real pipeline})
$$

| Result | What you may infer |
| --- | --- |
| $\Delta_i = 1$ (fail → pass) | Stage $i$'s behavior was needed to produce this failure. |
| $\Delta_i = 0$ (still fails) | Fixing stage $i$ alone is not enough. It may be innocent, **or a second fault remains**. |
| $\Delta_i = -1$ (pass → fail) | Check your harness and your "perfect" stage. Exact search can also do this legitimately: ANN sometimes skips closer chunks and lets the gold chunk in by luck. |

The second tool is the **first stage where gold evidence disappears**. If $g$ is the gold evidence and $O_j$ is the output of stage $j$:

$$
\text{first loss} = \min\{\, i : g \notin O_j \text{ for every } j \ge i \,\}
$$

In words, it is the first point after which the evidence is gone **for good**. "For good" matters for two reasons:

- BM25 and dense search run side by side, so a miss in one branch is not a loss if the other branch has the chunk.
- Parent expansion can bring back text that a small child chunk lacked.

---

### First-Principles Mechanism & Misconceptions

#### Why substitution works

Each stage has a contract: input, output, invariant. A later stage can only work with what it receives. When you replace a stage with one that *cannot* make that stage's kind of mistake, any change in the result comes from removing the mistake.

That reasoning holds only if nothing else moved. Keep the query, principal, index version, prompt, and model fixed. Language model output can vary between runs, so set sampling randomness (temperature) to its lowest setting, run the generation several times, and record how many runs pass.

"Perfect" also has a narrow meaning:

- **Exact search is perfect only about nearness.** It returns the true closest vectors. Those may still be irrelevant.
- **A perfect reranker is limited by its candidates.** It cannot add a chunk it never received.
- **Gold context is only as good as the label.** If the test fails, check for a wrong label or an outdated source.

#### The harness, without a wrapper framework

Make every stage a plain function held in a dictionary. A swap then changes one entry.

```python
def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def rrf(lists, k=60):                      # Reciprocal Rank Fusion
    scores = {}
    for ranked in lists:
        for rank, cid in enumerate(ranked, start=1):
            scores[cid] = scores.get(cid, 0.0) + 1 / (k + rank)
    return sorted(scores, key=lambda c: (-scores[c], c))

def run(query, principal, s):
    allowed = s["allowed_ids"](principal)          # chunk IDs this user may read
    lex = s["bm25"](query, allowed, 20)            # filters while scoring
    vec = s["dense"](query, allowed, 20)           # filters during traversal
    fused = s["fuse"]([lex, vec])
    top = s["rerank"](query, fused[:s["depth"]])[:s["n"]]
    context = s["pack"](top, allowed)              # re-authorizes expanded text
    trace = {"allowed": allowed, "bm25": lex, "dense": vec,
             "fused": fused, "reranked": top, "context": context}
    return s["generate"](query, context), trace    # includes enforcement
```

Here are the three substitutes:

```python
def make_exact_dense(embed_query, vectors):   # vectors: ID -> full unit vector
    def search(query, allowed, k):
        q = embed_query(query)                # same model and query format
        return sorted(allowed, key=lambda c: (-dot(q, vectors[c]), c))[:k]
    return search

def make_perfect_rerank(gold_ids):
    def rerank(query, candidates):            # gold first; others keep their order
        return sorted(candidates, key=lambda c: c not in gold_ids)
    return rerank

def gold_context_test(query, principal, gold_blocks, s, can_read):
    assert all(can_read(principal, b["doc_id"]) for b in gold_blocks)
    return s["generate"](query, gold_blocks)

# One swap: copy the real stages and change one entry.
# exact = dict(real, dense=make_exact_dense(embed_query, vectors))
```

Notice the `assert`. A perfect stage must still obey access control. If the user may not read the gold document, the perfect context is *empty* and the correct behavior is to abstain.

#### Finding the first loss

```python
def first_loss(required, intact_ids, trace, depth):
    """required: strings the evidence needs. intact_ids: set of chunks holding all."""
    text = " ".join(b["text"] for b in trace["context"])
    if all(r in text for r in required):
        return None                                  # evidence reached the generator
    if not intact_ids:
        return "parsing or chunking"
    checkpoints = [
        ("access filter", trace["allowed"]),
        ("search (both branches)", trace["bm25"] + trace["dense"]),
        ("fusion and depth cut", trace["fused"][:depth]),
        ("rerank and final cutoff", trace["reranked"]),
    ]
    for name, ids in checkpoints:
        if intact_ids.isdisjoint(ids):
            return name
    return "packing"
```

The result is a **location**, not yet a cause. A chunk dropped at reranking might be there because it lost its heading much earlier. Use the location to choose which swap to run.

#### Worked example: case B, the look-alike error code

Settings are deliberately small: candidate depth 5, final cutoff 3.

**Step 1. Run the gold-context test.** The answer correctly explains E-4471.  
*Why first:* one run cuts away every upstream stage at once. The generator can succeed, so look upstream.

**Step 2. Walk the trace.**

| Checkpoint | Gold chunk present? |
| --- | --- |
| Intact chunk exists | ✓ |
| In the allowed set | ✓ |
| BM25 top 20 | ✓ rank 1 |
| ANN top 20 | ✗ |
| Fused, top 5 | ✗ **(rank 8), first loss** |
| Reranked, top 3 | ✗ |
| Context | ✗ |

**Step 3. Explain the drop.** With $k = 60$, a chunk found only by BM25 at rank 1 scores $1/61 \approx 0.0164$. A chunk found in *both* top-20 lists scores at least $2/80 = 0.025$. Seven look-alike error chunks appeared in both lists, so all seven outrank the gold chunk.

**Step 4. Swap in a perfect reranker.** Nothing changes. *Why:* the gold chunk is not among its five candidates. This is the recall ceiling.

**Step 5. Make the cut less restrictive, changing only depth from 5 to 20.** The gold chunk now reaches the real reranker, lands in the top 3, and the answer passes. The depth cut is confirmed as a cause.

**Step 6. Test the index separately.** Swap exact search for ANN. Dense search *still* misses the chunk (its exact rank is 34). *Why this matters:* the ANN index is innocent. The embedding itself blurs E-4471 with E-4417.

> **Refuted: "Dense embeddings make BM25 unnecessary."** Even a flawless dense search missed this identifier. BM25 was the only branch that found it.

#### Misconception: "The fact is in the corpus, so a wrong answer is a retrieval problem"

**Predict.** In case D, many people say retrieval failed, because the right number is in the documents and the wrong one came out.

**Refute.** The trace shows the policy chunk at rank 1 and in the context. It reads:

> Unopened items may be returned within 30 days. Opened pumps may be returned within 14 days.

The gold-context test, with only this text, answers "30 days" in 5 of 5 runs. Retrieval was handed to the model perfectly, and the failure remained.

The quote-and-number check also passed, because "30" really does appear in the cited block. A citation proves where to look. It does not prove the claim follows from that text.

**Repair.** "In the corpus" is only the first of several separate conditions:

**in the corpus → intact in a chunk → allowed for this user → retrieved → ranked high enough → packed → used correctly**

A wrong answer can come from any arrow. The reverse also needs care: gold-only context is *easier* than real context because it has no distractors.

| Gold only | Gold plus the real retrieved chunks | Inference |
| --- | --- | --- |
| Fails | (not needed yet) | Generation side fails even with clean evidence |
| Passes | Fails | Other content misleads the generator, for example an outdated policy |
| Passes | Passes | The real context differs: check whether the gold evidence reached it intact |

---

### Contrasting Cases

#### Faded example 1: case A, the split table

Fixed-size token splitting produced these two chunks:

- Chunk 1 ends with the header `Model | Max temp (°C) | Weight (kg)`
- Chunk 2 begins with `TX-40B | 65 | 12`

The gold-context test, given header plus row, answers "65 °C" with a valid citation.

> [!question] Complete the diagnosis
>
> 1. What does `first_loss` report?
> 2. Would exact search help?
> 3. Describe the one swap that would confirm the cause.

> [!check]- Answer & Why
>
> 1. **Parsing or chunking.** No single chunk holds both the header and the row, so the evidence never existed as a retrievable unit.
> 2. **No.** Exact search finds the closest of the existing chunks. It cannot rejoin a severed header.
> 3. Hand-make a chunk with the header repeated above the row. Give it the same tenant and ACL, embed it, index it for both BM25 and dense search among all other chunks, and run the unchanged pipeline. Its content hash, and so its ID, will differ. A passing answer confirms the cause. If the chunk is now intact but gets dropped later, you have found a second fault.
>
> This is why fixed-token chunking is **not a safe default**: the split ignored the table's structure.

#### Faded example 2: case C, the filtered tenant

This older code path searches the whole index for the top 10, then removes chunks the user may not read. Borealis owns 5% of the chunks.

> [!question] Predict the swaps  
> Roughly how many of the 10 results survive? Will replacing ANN with exact search, while keeping the post-filter, fix the answer? What will?

> [!check]- Answer & Why  
> The rough estimate is $10 \times 0.05 = 0.5$ survivors, assuming Borealis chunks are spread evenly through the ranking. Exact search does not fix it: the gold memo sits at rank 14 overall, so it is still cut before the filter runs. **Filtering during scoring** (and during index traversal for dense search) does fix it, because the top 10 is then chosen only from allowed chunks.
>
> **Post-filtering does not preserve recall.** It also does not ensure security: any step placed between search and filter can see other tenants' text, including a reranker or a log. A *correct* answer can coexist with a leak, so answer-based swaps cannot detect one. Use canary documents and leak assertions at every stage boundary.

#### Five failures side by side

| Failure | Gold-context test | First loss | Swap or change that flips it | One that does nothing |
| --- | --- | --- | --- | --- |
| A: split table | Passes | Chunking | Correct chunk | Exact search |
| B: error code | Passes | Depth cut after fusion | Deeper candidate list | Exact search |
| C: tenant memo | Passes | Search then post-filter | Filter during scoring | Exact search with post-filter |
| D: return window | **Fails** | None | No upstream swap | Perfect reranker |
| E: IVF cell-boundary miss | Passes | Search (BM25 also missed) | **Exact search** | Perfect reranker |

Case E is where the index *is* at fault. The gold chunk sits in an IVF cell that was not probed, and exact search finds it at rank 2. Tune `nprobe` (IVF) or `efSearch` (HNSW) accordingly.

#### Measure the swapped stage, then a whole slice

Look at the stage's output as well as the final answer. Suppose the gold chunk is reranked to position 6 with a cutoff of 5. NDCG@5 is 0. NDCG@10 is $1/\log_2 7 \approx 0.36$. A perfect reranker raises both to 1.0.

For a slice of 40 queries, suppose Recall@10 is $28/40 = 0.70$ with ANN and $30/40 = 0.75$ with exact search. Swapping out the index gains only 0.05 net. The other 0.25 of missing recall remains even with a perfect index. High or low **index recall** and high or low **relevance recall** are different facts.

#### Non-examples

| What someone does | Why it is not a diagnosis |
| --- | --- |
| Changes chunk size, embedding model, and `k` together, and the answer turns correct | Three variables moved, so no cause is isolated. |
| Runs a "gold-context" test with the pipeline's damaged chunk | The input is not perfect. |
| Runs "exact search" with a newer embedding model | Both the index and the vector space changed. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In the exact-search swap, what stays fixed and what changes? If the gold chunk is still missing, what have you learned and what have you not?

> [!check]- Answer & Why  
> Fixed: chunks, embedding model, query format, access filter, and `k`. Changed: the search method only, to scoring every allowed full vector. A continued miss shows that approximation did not cause it. It does not show *which* other thing did: chunk text, the embedding, or the query wording could all be responsible.

> [!question] 2. Discrimination  
> The gold-context test passes. The gold chunk is intact and allowed. BM25 rank: 3. ANN top 20: absent. Fused rank: 4, with depth 20. Reranked position: 9, with cutoff 5. Where is the first loss, and which swap tests it?

> [!check]- Answer & Why  
> The first loss is at **rerank and final cutoff**. The ANN miss is not a loss, because BM25 kept the chunk in play. Swap in a perfect reranker over the same candidates. If the answer passes, the ordering was needed for the failure. Then ask why the real reranker scored it low, for example a truncated query-chunk pair or a missing heading.

> [!question] 3. Novel transfer  
> A hospital's policy search uses IVF-PQ. A failing query's gold chunk is missed even with `nprobe` set to all cells. Flat search over the full vectors ranks it first. What is the cause, and what is a targeted fix?

> [!check]- Answer & Why  
> Probing every cell removes cell-boundary misses, but the scores still come from compressed codes. The remaining approximation is **product quantization error**. A targeted fix is to retrieve a longer shortlist and rescore it with full vectors, or to use more code bytes per vector. The flat search must still apply the same access filter.

> [!question] 4. Two faults  
> Replacing ANN with exact search brings the gold chunk into the context, but the answer is still wrong. Is the index innocent?

> [!check]- Answer & Why  
> **No.** The stage output changed from missing to present, so the index did lose the evidence. $\Delta = 0$ on the final answer means another fault also remains. Run the gold-context test and the gold-plus-distractors variant to examine it.

> [!question] 5. Spiral link: build the index, answer the query  
> Which of the four swaps requires changing the offline path, and why does that make it cost more?

> [!check]- Answer & Why  
> The **correct-chunk** swap. Chunking happens offline, so the new chunk must be embedded and added to both indexes. Do this in a separate test snapshot so live data is untouched. A perfect reranker and a gold-context test act only on the online query path. Exact search also runs online, reading the full vectors already stored offline.

---

### Retention Anchors

**Primitives**

- **Gold-context generation test:** give the generator the right evidence and see if it succeeds.
- **Exact search in place of ANN:** remove approximation and nothing else.
- **First stage where gold evidence disappears:** where it is lost for good, which tells you where to probe.

**Causal edges**

- One swap turns fail into pass → that stage's behavior was needed for the failure.
- A swap changes nothing → that fix alone is insufficient; check the stage output for a second fault.
- Gold missing from candidates → a perfect reranker cannot recover it.
- Perfect stage skips access control → the test is invalid and may leak data.

**Refuted misconceptions**

- "The fact is in the corpus, so it is a retrieval problem." The generator can fail with perfect evidence.
- "Dense search replaces BM25." Exact dense search can still miss an identifier.
- "Fixed-size chunks are a safe default." They can sever a value from its header.
- "Filtering after top-k is fine." It loses recall and exposes restricted data to risk.

**Next:** ch09.it04 arranges these probes into the Failure-Attribution Decision Tree.
