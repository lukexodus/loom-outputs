## Chapter 1 Synthesis: Four Failures First: Anatomy of a Grounded System

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph OFF["Offline ingestion: runs when documents change"]
        SRC["Source documents"] --> PARSE["Parse"]
        PARSE --> CHUNK["Chunk"]
        CHUNK --> INDEX["Index: vectors, terms, tenant and ACL labels"]
    end

    subgraph ON["Online query: runs per question"]
        Q["Question and user identity"] --> FILTER["Permission filter: same tenant AND shared group"]
        FILTER --> DENSE["Dense ranking"]
        FILTER --> LEX["Lexical ranking"]
        DENSE --> FUSE["Fuse"]
        LEX --> FUSE
        FUSE --> RERANK["Rerank"]
        RERANK --> GEN["Generate from supplied chunks"]
        GEN --> VERIFY["Verify claims against chunks"]
        VERIFY --> OUT["Supported answer or abstention"]
    end

    INDEX --> FILTER

    CHUNK -. "cut separates header from values" .-> F2["Table Cut in Half"]
    DENSE -. "sibling ID outranks requested ID" .-> F3["Exact-ID Miss"]
    FILTER -. "applied late or labels wrong" .-> F4["Silent Permission Leak"]
    GEN -. "claim the text does not support" .-> F1["Confident Hallucination"]
    F2 -. "model guesses" .-> F1

    GOLD["Gold evidence spans"] --> TRACE["Trace: what each stage passed on"]
    TRACE -. "first stage where a span disappears" .-> ON
    TRACE -. "span never intact in a chunk" .-> OFF
```

**How to read it:** solid arrows carry data, and dotted arrows mark where a failure starts or where measurement looks. The stage where you notice a problem may be downstream of the stage that caused it.

### Side-by-Side Discrimination Table

| Confusable pair | A | B | How to tell them apart | Failure mode if confused |
| --- | --- | --- | --- | --- |
| **Ungrounded** vs **grounded but wrong** | The supplied text does not support the claim. | The text supports it, but the text is outdated or is the wrong passage. | Ask which sentence supports the claim, then ask whether that sentence is current and about the right thing. | You tune the prompt when the source or retrieval is at fault. |
| **Dense** vs **lexical** retrieval | Ranks by vector closeness. Helps with different wording. | Ranks by shared terms. Helps with codes and IDs kept whole. | Test both on your real queries. | Sibling IDs get swapped, or paraphrased questions find nothing. |
| **Chunking damage** vs **ranking miss** | No single chunk carries the value with its meaning. | A readable chunk exists but did not make the top $k$. | Read the chunks alone, before looking at ranks. | You swap encoders to fix a severed header. |
| **Filter before ranking** vs **after top-k** | Only readable chunks compete. | Unreadable chunks take places and pass through earlier steps. | Inspect what was ranked and logged, not only what the user saw. | Permitted evidence is lost and restricted text is exposed. |
| **Hit@k** vs **Recall@k** | Did any needed evidence arrive? | What share of it arrived? | Count the gold spans for the question. | A half-answered question is scored as a success. |
| **Retrieval fault** vs **generation fault** | Needed evidence disappears before the model. | All evidence reaches the model, but the answer disagrees. | Follow each gold span through the trace. | You fix the wrong stage. |
| **Valid citation** vs **supported claim** | The cited ID exists in the prompt. | The cited text actually states the claim. | Compare the claim with the cited sentence. | A wrong answer looks verified. |

### Interleaved Practice Set

> [!question] Problem 1: Two spans, three slots  
> A question needs two gold spans, one in chunk `c4` and one in chunk `c9`. Ranked over **all** chunks, the order is:
>
> 1. `r1` (user may not read)
> 2. `r2` (user may not read)
> 3. `c4`
> 4. `c9`
> 5. `c2`
>
> With $k = 3$, find Hit@3 and Recall@3 when the filter runs (a) after top-k and (b) before ranking. Assume filtering does not change the relative order of readable chunks. Would raising $k$ to 5 and filtering afterwards be a fair fix?

> [!check]- Answer & Why  
> **(a) After top-k:** the top 3 is `r1`, `r2`, `c4`, so only `c4` survives. Hit@3 = 1 and Recall@3 = 1/2.
>
> **(b) Before ranking:** the top 3 is `c4`, `c9`, `c2`. Hit@3 = 1 and Recall@3 = 2/2.
>
> Hit@3 is identical in both, so it hides the loss completely.
>
> **Raising $k$ to 5:** `c9` would now arrive, but `r1` and `r2` are still ranked and passed to the filter, and possibly to logs or caches on the way. It also guarantees nothing for another query where more unreadable chunks rank high. Filter first.

> [!question] Problem 2: The cited fee  
> A user asks for the monthly fee of plan `B-20`. The source table is:
>
| Plan | Setup fee | Monthly fee |
| --- | --- | --- |
| B-20 | 450 | 1200 |
>
> The answer says "The monthly fee is 450 `[c7]`." The trace shows that `c7` contains only `B-20 | 450 | 1200`. The header is in `c6`, which did not reach the top 3. The gold spans are the header row and the `B-20` row.
>
> Give Hit@3, Recall@3, the earliest broken stage, and what the model should have done.

> [!check]- Answer & Why  
> **Hit@3 = 1** because the row arrived. **Recall@3 = 1/2** because the header did not.
>
> **Earliest broken stage: chunking.** It received an intact table and produced a row that cannot be read on its own. Retrieval then delivered a damaged unit.
>
> **The model** should have said it could not tell which number is the monthly fee. Guessing adds a second, downstream failure: an ungrounded claim.
>
> The citation `[c7]` is a valid ID, but `c7` never says 450 is the monthly fee. Repair the chunking so the column names travel with the rows, then re-run every query.

> [!question] Problem 3: The right fix for the wrong code  
> A support agent asks about error `E-4012`. The system accurately describes the fix for `E-4021` and cites its page. Dense retrieval ranked the `E-4012` chunk 6th, and $k = 3$. A teammate proposes replacing dense retrieval with keyword search.
>
> Is the answer ungrounded or grounded but wrong? Which stage failed, and what would you change?

> [!check]- Answer & Why  
> **Grounded but wrong.** The cited page supports the description, but it describes a different error.
>
> **Retrieval failed.** The needed chunk was indexed but fell outside the top 3, so Hit@3 = 0 if it is the only gold evidence. A check for claim support alone would pass this answer.
>
> **Do not simply swap one retriever for the other.** Add lexical retrieval alongside dense and fuse the results. Confirm that the tokenizer handles the code as users and documents write it (`E-4012`, `E4012`). Keyword search alone can miss a question such as "sync stops after a password reset" if the document uses different words.
>
> Then re-run every query, because a fix for one can displace evidence for another.

> [!question] Problem 4: Perfect retrieval, wrong person  
> An HR manager asks, "What is the salary band for grade 7?" and gets a correct, cited answer. A contractor with no access to HR documents later asks the same words and receives the same answer. The answer cache is keyed by question text. The manager's retrieval trace shows a correct permission filter and Recall@k = 1.0.
>
> Where is the fault, and how would you test the contractor's case?

> [!check]- Answer & Why  
> **The fault is the cache key.** It has no identity in it, so the contractor's request can skip the permission-filtered retrieval altogether. The manager's perfect recall says nothing about this.
>
> **Testing:** the contractor has no readable gold evidence, so recall is undefined. Check instead that the system abstains and that no restricted text appears in the answer, prompt, logs, or cache hit. Run the manager's query first so the cache is warm, because a cold test would miss the leak.
>
> **Fix:** make the cache identity-aware. [Inference] Identity alone is not enough if access can be removed later, so also invalidate entries when permissions change or recheck permission on each cache hit.

### Novel Transfer Challenge

> [!question] The maintenance hangar  
> An aircraft maintenance assistant serves several airlines, each a separate tenant. A mechanic at Airline A asks for the torque value of fitting `HF-2210B` and gets "35 N·m `[c12]`". The current manual says 42 N·m.
>
> Your investigation finds:
>
> - `c12` is from the previous manual revision. `c31` is from the current one. Both are in the index, both are readable by the mechanic, and both keep their table headers.
> - Ranked over all tenants, the top 3 was `c12`, `b07` (an Airline B internal repair note), `c31`. The filter ran afterwards and removed `b07`. The candidate list, with chunk text, was logged.
> - The gold span for this question still quotes the 35 N·m row, so the dashboard shows Recall@3 = 1.0.
> - The team also reports that average Recall@3 rose from 0.70 to 0.90 after they doubled chunk size from 300 to 600 tokens.
>
> List every distinct problem, say where each one starts, and decide whether the reported improvement can be trusted.

> [!check]- Answer & Why  
> **1. Restricted text crossed a tenant wall (query path, filtering).** `b07` was ranked and logged before the filter removed it. The mechanic never saw it, but the log is still a destination. Apply tenant and ACL filtering before ranking, and deal with the already logged text.
>
> **2. A superseded revision is still served as evidence (ingestion).** [Inference] If the index is meant to answer with current procedure, ingestion should remove old revisions or mark them so that the query path excludes them. Both rows reached the model, and it picked the old one. That is also a weakness in generation and verification, which should have surfaced the conflict. A check that only asks "does `[c12]` support 35?" would pass.
>
> **3. The gold label is stale (evaluation).** The 1.0 rewards retrieving obsolete evidence. Relabel the span to the 42 N·m row and recheck other quotes from edited documents. Recall@3 for this question stays 1.0 because `c31` did arrive, yet the answer is still wrong. Recall ignores the irrelevant or harmful chunks sitting beside the right one.
>
> **4. The 0.70 to 0.90 gain is not yet trustworthy.** At the same $k$, doubling chunk size can send up to twice as much text. Compare at a similar budget, for example 300-token chunks with $k = 6$ against 600-token chunks with $k = 3$, about 1,800 tokens each. Use quote-based gold spans rather than chunk IDs, and verify that every quote is current.
>
> **Also test, though it did not cause this failure:** sibling IDs such as `HF-2210` and `HF-2210B`, using both lexical and dense retrieval.
>
> [Inference] **Repair order:** close the permission exposure, remove the superseded evidence, correct the labels, then re-run every query and compare chunk sizes. Measuring before the labels are fixed would reward the wrong behaviour.
