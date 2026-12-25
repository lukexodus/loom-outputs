## Gold Evidence and Recall@k

### Advance Organizer

**Where you are.** In the previous unit you split the pipeline into an **offline ingestion path** (build the index) and an **online query path** (answer the question), each made of stages with a contract. This unit builds the measuring tool for those stages.

**Refresher.** A ratio is a part divided by a whole. Sigma ($\sum$) is a loop that adds.

**Problem solved.** A wrong answer alone does not tell you which stage broke. You need two things: a record of what a correct run *must find*, and a record of what each stage *actually passed on*.

> [!question] Entry Prediction  
> You mark the correct evidence for a question as "chunks `ret-1` and `ret-2`". A teammate changes the chunk size and rebuilds the index. The same retriever now returns all the needed text at rank 1, in a single chunk called `ret-1`. What score will your old labels give? Commit to a number and a reason.

> [!check]- Answer & Why  
> **0.5**, if `ret-2` is not also returned. The label asks for two IDs and only one came back. But the true score is 1.0, because all the needed *text* arrived.
>
> A chunk ID names a piece produced by one particular splitting run. Change the splitting and the same ID can point to different text. Your labels must point at something that splitting cannot move.

### Concrete-to-Abstract Model

#### Concrete: four failures to catch

The company Acme is one **tenant** and Globex is another. Maria works at Acme in the `staff` group.

| Failure | What happens to Maria | What must be checked |
| --- | --- | --- |
| Broken table chunk | "45 days" arrives without its column header | Did *both* header and value arrive? |
| Exact-ID miss | She asks about error `E-4071`; dense retrieval ranks `E-4017` higher | Did the exact entry make the top $k$? |
| Silent permission leak | HR-only salary text reaches the model | Did any forbidden chunk travel downstream? |
| Ungrounded claim | The right evidence arrives, but the answer says "60 days" | Does the answer match the evidence? |

#### Label the question, not the run

**Gold** means "checked by a person and treated as correct". A **gold evidence span** is a continuous stretch of text in a *source document* that is needed to answer a question. A label stores the question, **who is asking**, and each span as a document ID plus an exact quote:

```json
{"query_id": "q1", "user_id": "maria",
 "query": "How long do I have to return a Kestrel pump?",
 "gold": [
   {"doc_id": "acme-returns", "quote": "| Product | Return window |"},
   {"doc_id": "acme-returns", "quote": "| Kestrel pump | 45 days |"}
 ]}
```

The asking user belongs in the label because the correct evidence depends on what that user may read. The same words from a Globex employee need different evidence.

Below, the two highlighted spans stay put while two splitting runs cut around them differently.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Gold spans stay fixed while chunk boundaries move (svg_diagram)" font-family="monospace" font-size="13">  
 <title>Gold spans stay fixed while chunk boundaries move (svg_diagram)</title>  
 <g fill="currentColor">  
 <text x="10" y="22">Source document</text>  
 <text x="360" y="22">Run A chunks</text>  
 <text x="500" y="22">Run B chunks</text>  
 </g>  
 <g fill="`#f59e0b`" fill-opacity="0.35">  
 <rect x="10" y="64" width="270" height="26" />  
 <rect x="10" y="124" width="270" height="26" />  
 </g>  
 <g fill="none" stroke="currentColor" stroke-opacity="0.35">  
 <rect x="10" y="34" width="270" height="26" />  
 <rect x="10" y="64" width="270" height="26" />  
 <rect x="10" y="94" width="270" height="26" />  
 <rect x="10" y="124" width="270" height="26" />  
 <rect x="10" y="154" width="270" height="26" />  
 </g>  
 <g fill="currentColor">  
 <text x="18" y="52">Return windows</text>  
 <text x="18" y="82">| Product | Return window |</text>  
 <text x="18" y="112">| Heron fan | 30 days |</text>  
 <text x="18" y="142">| Kestrel pump | 45 days |</text>  
 <text x="18" y="172">Shipping note ...</text>  
 <text x="290" y="82">span g1</text>  
 <text x="290" y="142">span g2</text>  
 </g>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <rect x="360" y="34" width="110" height="86" rx="4" />  
 <rect x="360" y="124" width="110" height="26" rx="4" />  
 <rect x="360" y="154" width="110" height="26" rx="4" />  
 <rect x="500" y="34" width="110" height="116" rx="4" />  
 <rect x="500" y="154" width="110" height="26" rx="4" />  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="415" y="82">ret-1</text>  
 <text x="415" y="142">ret-2</text>  
 <text x="415" y="172">ret-3</text>  
 <text x="555" y="97">ret-1</text>  
 <text x="555" y="172">ret-2</text>  
 </g>  
</svg>

**Matching rule used here:** a chunk *covers* a span if it comes from the same document and contains the whole quote. A quote cut in two therefore counts as not found. This is a strict convention, chosen so that damaged evidence cannot earn credit.

#### Representational: two scores

The **top $k$** are the $k$ highest-ranked chunks.

- **Hit@k** for one query is 1 if *at least one* gold span is covered in the top $k$, else 0. **Hit rate@k** is its mean over queries.
- **Recall@k** for one query is the *share* of its gold spans covered:

$$
\text{Recall@}k(q)=\frac{\text{gold spans of } q \text{ covered by the top } k \text{ chunks}}{\text{all gold spans of } q}
$$

Across $n$ queries that have gold spans:

$$
\text{mean Recall@}k=\frac{1}{n}\sum_{i=1}^{n}\text{Recall@}k(q_i)
$$

Names vary between papers and tools, and some call hit rate "recall". The two agree when every query has exactly one gold span. Always write down which formula you used.

#### Abstract: the trace record

A **per-stage trace record** is a saved log, one per query, of what each stage passed on. Here is `q2`, "What do I do for error E-4071?":

```json
{"query_id": "q2", "user_id": "maria", "k": 3,
 "gold_in_index": {"g1": ["err-1"]},
 "allowed":       ["ret-1", "ret-2", "ret-3", "err-1", "err-2"],
 "retrieved":     ["err-2", "ret-3", "ret-2", "err-1", "ret-1"],
 "sent_to_model": ["err-2", "ret-3", "ret-2"],
 "answer": "Check the sensor cable."}
```

Log more results in `retrieved` than you send to the model. Otherwise you cannot tell "never found" from "found but ranked too low".

For each gold span, walk the trace and stop at the **first** place it disappears.

```mermaid
flowchart TD
    A["Gold span for this query"] --> B{"Whole quote inside an indexed chunk?"}
    B -- No --> B1["Ingestion or chunking fault"]
    B -- Yes --> C{"Chunk in the user's allowed set?"}
    C -- No --> C1["Permission rule or label fault"]
    C -- Yes --> D{"Returned by retrieval at all?"}
    D -- No --> D1["Retrieval miss"]
    D -- Yes --> E{"Sent to the model in the top k?"}
    E -- No --> E1["Ranking or cut-off fault"]
    E -- Yes --> F{"Answer agrees with the evidence?"}
    F -- No --> F1["Generation fault"]
    F -- Yes --> G["Pass"]
```

In `q2`, `err-1` was returned at rank 4 with $k=3$, so this is a **ranking or cut-off fault**. The answer is the fix for `E-4017`, a look-alike. The model also should not have applied another code's fix, so record that as a second problem.

This is also why dense retrieval does not replace lexical retrieval. Matching the shared term `E-4071` can rescue this case if the tokenizer handles the code well. Measure it on your own queries.

**Invariant:** gold labels describe the documents and the asker. Chunk IDs and rankings describe one run. A score compares the two, so changing the pipeline must not change the labels.

### Worked → Faded Practice + Misconception Repair

#### Worked example: score Run A at $k=3$

Query `q3` is Maria asking, "What is the 2026 raise pool?" Only HR may read the answer.

| Query | Gold spans | Top 3 | Covered | Hit@3 | Recall@3 |
| --- | --- | --- | --- | --- | --- |
| `q1` pump return | g1 header, g2 row | `ret-2`, `ret-3`, `err-2` | g2 only | 1 | 0.5 |
| `q2` error code | g1 `E-4071` entry | `err-2`, `ret-3`, `ret-2` | none | 0 | 0 |
| `q3` raise pool | none for Maria | `ret-3`, `err-1`, `ret-2` | not scored | — | — |

1. **Score `q1`.** One of two spans is covered, so recall is $1/2$. *Why:* "45 days" without its header does not say what the 45 days refer to.
2. **Score `q2`.** Nothing is covered, so both scores are 0. *Why:* a similar code is not evidence for this code.
3. **Set `q3` aside.** It has no gold spans for Maria, and $0/0$ is undefined. *Why:* score it on two other things: no forbidden chunk travelled downstream, and the answer said it could not answer.
4. **Average.** Hit rate@3 is $(1+0)/2=0.5$. Mean Recall@3 is $(0.5+0)/2=0.25$. *Why they differ:* hit rate gives `q1` full credit for half the evidence.

Note the root cause of `q1`. The trace says `ret-1` was ranked below the cut, but it needed a separate rank only because splitting severed the value from its header. The trace shows **where** evidence was lost. You still have to ask **why**.

The same steps in plain Python:

```python
def norm(text):
    return " ".join(text.split())   # ignore spacing and line-break differences

def covers(chunk, span):
    return (chunk["doc_id"] == span["doc_id"]
            and norm(span["quote"]) in norm(chunk["text"]))

def recall_at_k(gold, ranked_ids, chunks_by_id, k):
    if not gold:
        return None                 # nothing to find: score separately
    found = 0
    for span in gold:
        hit = False
        for chunk_id in ranked_ids[:k]:
            if covers(chunks_by_id[chunk_id], span):
                hit = True
        if hit:
            found += 1              # each span counts once
    return found / len(gold)

def forbidden(ids, readable_ids):
    bad = []
    for chunk_id in ids:
        if chunk_id not in readable_ids:
            bad.append(chunk_id)
    return bad                      # must be empty
```

Two safeguards matter:

- When loading labels, stop with an error if a quote is not in its source document or the user may not read that document. A typo would otherwise look like a permanent retrieval miss.
- Build `readable_ids` inside the evaluator from the access-control lists. If you reuse the pipeline's own `allowed` list, a buggy filter grades itself.

#### Faded practice: score Run B

> [!question] Your turn  
> Run B keeps the whole table in `ret-1`, and `ret-2` is now the shipping note. The labels are unchanged.
>
> - `q1` ranking: `ret-1`, `err-2`, `ret-2`, `err-1`
> - `q2` ranking: `err-2`, `err-1`, `ret-2`, `ret-1`
>
> (a) Compute mean Recall@2 using the quoted spans.  
> (b) Compute it again using Run A chunk IDs as labels: `q1` = {`ret-1`, `ret-2`}, `q2` = {`err-1`}.  
> (c) What is mean Recall@1 using the spans?

> [!check]- Answer & Why  
> **(a) 1.0.** For `q1`, `ret-1` contains both quotes, giving $2/2$. For `q2`, `err-1` is at rank 2, giving $1/1$.
>
> **(b) 0.75.** `q1` gets only $1/2$ because the ID `ret-2` is missing, although `ret-2` is now an unrelated shipping note. `q2` gets 1. The mean is $(0.5+1)/2$. Had the shipping note ranked in the top 2, it would have earned false credit.
>
> **(c) 0.5.** `q1` scores 1 and `q2` scores 0, because the look-alike still holds rank 1. Keeping the table together did nothing for the exact-ID problem.

#### Misconception repair

**"Gold labels should be chunk IDs."** You just saw the score move from 1.0 to 0.75 with identical rankings. Chunk IDs can be *computed* from spans for each run, as `gold_in_index` does. They should never be the hand-written truth.

**"A few impressive demo queries show the system works."** Suppose the system truly succeeds on 60% of questions. Three questions picked at random would all succeed with probability $0.6^3=0.216$, about one time in five. Demo questions are usually not random: people keep the ones that worked. Three perfect demos can then come from a very poor system.

Write the query set before looking at results. Include table lookups, exact IDs, forbidden requests, other-tenant look-alikes and questions with no answer. Report scores for each type, since one overall mean can hide a type that always fails.

**"A good Recall@k means retrieval is safe."** Recall counts only what was *found*. A run can score 1.0 while also sending HR salary text to the model. Permission violations are a separate pass/fail check, and the target is zero.

### Exit Check (Production & Transfer)

> [!question] Diagnose an unseen case  
> Ben attends Northfield College, one tenant on a shared course portal. He asks, "What is the late penalty for CHEM-201 lab reports, and is there a grace period?" The penalty (g1) is in `syl-3` and the grace period (g2) is in `syl-7`.
>
> The pipeline cuts to the top 3 first and checks permission afterwards:
>
> - Ranking over all chunks: `syl-3`, `other-school-1`, `staff-only-1`, `syl-7`, `syl-2`
> - Sent to the model after the check: `syl-3`
> - Answer: "10% per day, with a 48-hour grace period."
>
> Ben may read only the `syl` chunks.
>
> 1. Compute Hit@3 and Recall@3 on what reached the model.
> 2. Name the stage where g2 was lost, and explain the cause.
> 3. Is the grace-period claim grounded?
> 4. Give the corrected top 3 and Recall@3 if permission is applied before the cut.
> 5. Write the fields your gold label needs so it survives re-splitting.

> [!check]- Answer & Why
>
> 1. **Hit@3 = 1, Recall@3 = 0.5.** One of two needed spans arrived. Hit rate alone would report success.
> 2. **The cut-off.** `syl-7` ranked 4th overall. Two chunks Ben may not read used two of the three places and were removed afterwards, leaving those places empty. Filtering after top-$k$ therefore lost evidence Ben was entitled to. Raising $k$ only hides this, because more forbidden look-alikes can fill the extra places.
> 3. **No.** No supplied chunk states a grace period. Even if "48 hours" happens to be true, it is an ungrounded claim. This is a second fault, in generation.
> 4. **`syl-3`, `syl-7`, `syl-2`; Recall@3 = 1.0.** Forbidden chunks are removed before they can take places or reach later stages.
> 5. **Query ID, query text, asking user's ID, and for each span the source document ID and exact quote.** No chunk IDs. The user's tenant and groups come from the user record.

### Retention Anchors

**Core primitives**

- **Gold evidence span:** a needed quote in a source document, labelled for a specific asker.
- **Hit@k:** did *any* needed evidence arrive?
- **Recall@k:** what *share* of the needed evidence arrived?
- **Trace record:** what each stage passed on for one query.

**Causal edges**

- Re-splitting changes what a chunk ID means → ID labels distort comparisons.
- Cutting before the permission check → forbidden chunks take places → permitted evidence can be lost.
- First stage where a span disappears → where to start investigating.
- All evidence reaches the model but the answer disagrees → generation fault.

**Boundary conditions**

- No gold spans means recall is undefined. Check refusal behaviour and leaks separately.
- For one fixed ranking, Recall@k never falls as $k$ grows, so always state $k$.
- Larger chunks can raise recall by sending more text. Compare splitting methods under a similar total text budget too.
- Recall@k ignores order within the top $k$ and any irrelevant chunks there.
- If a source document is edited, recheck that every quote still exists and still answers the question.

In the next unit you build the naive end-to-end baseline. These labels and traces are how you will measure it.
