## Capstone III: Diagnose Planted Faults

### Advance Organizer

This is the last unit of AIEng 02. In Capstone II you built a hybrid retrieval and grounded-generation pipeline without wrapper frameworks. Now that pipeline has faults in it, and nobody tells you what they are.

You will rely on two earlier skills:

- **Failure attribution:** find the first stage where the *gold evidence* (the source text that justifies the right answer) disappears.
- **Noise checking:** on a small eval set, compare the same queries before and after, one by one.

This unit adds three ideas:

| New idea | Plain meaning |
| --- | --- |
| **Blind fault diagnosis** | Finding faults without knowing how many exist, where they are, or what was changed |
| **Predict-probe-fix loop** | Write down what you expect, run one test that could prove you wrong, then change one thing |
| **Before-and-after evidence report** | A short record showing what a fix improved, what it left alone, and what it broke |

> [!question] Entry Prediction  
> Your pipeline shows four problems: wrong table values, wrong error codes, empty answers for a small tenant, and invented numbers. A teammate makes four changes at once: a new embedding model, larger chunks, `k` raised from 50 to 200, and a stricter prompt. Questions with gold evidence in the final context rise from 12 of 28 to 20 of 28.
>
> Commit to an answer: what do you now know about each of the four changes?

> [!check]- Answer & Why  
> Almost nothing about any single change. The net gain of 8 could be one change gaining 12 while another loses 4. Separating four on/off changes afterward can take up to $2^4 = 16$ configurations.
>
> The score also says nothing about permissions. If the tenant filter runs late, raising `k` sends *more* restricted text into earlier stages, even while the score improves.

---

### Concrete-to-Abstract Model

#### The corpus and four symptoms

The running case is a support assistant shared by two tenants, **Alder** and **Birch**. All numbers are illustrative.

| Document | Format | Who may read it |
| --- | --- | --- |
| `plans.html` (plan limits table) | HTML | Both tenants |
| `errors.pdf` (error-code manual) | PDF | Both tenants |
| `alder_runbook.md` | Markdown | Alder only |
| `birch_contract.md` | Markdown | Birch only; contains a canary string |

The pipeline is: parse → chunk → BM25 and ANN (approximate nearest-neighbor) search → rank fusion → cross-encoder rerank → pack context → generate → validate citations.

| What a user or log shows | Tempting guess |
| --- | --- |
| Says the Team monthly limit is 10,000; it is 50,000 | "The model hallucinated" |
| Asked about `E-4012`, explains `E-4021` | "We need a better embedding model" |
| Alder users often get "not enough evidence" | "Raise `k`" |
| Cites a chunk that does not contain the stated number | "Improve the prompt" |

Each guess names a fix before locating the failure.

#### Follow one symptom through its trace

The question is "What is the monthly request limit on the Team plan?"

1. **Parsed text:** the header `Plan | Daily limit | Monthly limit` and the row `Team | 10,000 | 50,000` are both present.
2. **Chunks:** a fixed-size cut put the header in chunk `c13` and the Team row in `c14`.
3. **Final context:** `c14` is there, showing `Team 10,000 50,000` with no column names.
4. **Answer:** "10,000 [c14]".

The error *appears* at generation, but usable evidence was *lost* at chunking. The model was handed two numbers with nothing to tell them apart. A stricter prompt cannot restore a header it never received.

#### The structure: find the first loss

```mermaid
flowchart TD
    A["Failing answerable query and its trace"] --> P{"Forbidden text past<br/>the permission boundary?"}
    P -- yes --> V0["Permission fault<br/>contain it first"]
    P -- no --> B{"Evidence intact<br/>in parsed text?"}
    B -- no --> V1["Parsing fault"]
    B -- yes --> C{"Intact inside<br/>some chunk?"}
    C -- no --> V2["Chunking fault"]
    C -- yes --> D{"That chunk among<br/>the candidates?"}
    D -- no --> V3["Recall fault"]
    D -- yes --> E{"That chunk in the<br/>final context?"}
    E -- no --> V4["Ranking or packing fault"]
    E -- yes --> V5["Generation or validation fault"]
```

Permissions come first because a leak is a security failure even when the answer is correct. For queries that *should* be refused, there is no gold evidence: check permissions, then check that the system abstained without revealing anything.

In code, with no framework:

```python
def has_all(text, gold):
    return all(s in text for s in gold["needs"])

def first_fault(trace, gold, parsed, chunks, allowed):
    """For an answerable query. Says WHERE to look, not WHY."""
    for stage, ids in trace["ids"].items():        # permissions first
        if set(ids) - allowed:
            return f"permission: forbidden chunk at {stage}"
    if not has_all(parsed[gold["doc"]], gold):
        return "parsing"
    good = {cid for cid, c in chunks.items()
            if c["doc"] == gold["doc"] and has_all(c["text"], gold)}
    if not good:
        return "chunking"
    if not good & set(trace["ids"]["candidates"]):
        return "recall"
    if not good & set(trace["ids"]["context"]):
        return "ranking or packing"
    if not trace["answer_correct"]:
        return "generation or validation"
    return "pass"
```

For the Team question, `gold["needs"]` is `["Monthly limit", "Team", "50,000"]`. Because the header is required, a severed row does not count. String matching is a rough test, so read the cases it flags.

#### From location to cause: the loop

```mermaid
flowchart TD
    A["Observe a symptom"] --> B["Predict: what would support<br/>or disprove the cause"]
    B --> C["Probe: measure without<br/>altering the live pipeline"]
    C -- disproved --> B
    C -- supported --> D["Fix: one change"]
    D --> E["Rerun the full query set"]
    E -- regression or no gain --> F["Revert or investigate"]
    F --> A
    E -- accepted --> G["Report and add a permanent test"]
    G --> A
```

A **probe** is a test that separates explanations. Often it swaps one stage for a perfect or simpler one.

| Location | Useful probe | Possible causes |
| --- | --- | --- |
| Permission | Search for canary strings at every stage and log | Late filter, shared cache, unchecked parent chunk |
| Parsing or chunking | Count how often evidence survives intact | Lost table structure, fixed-size cuts |
| Recall | Run BM25 and dense alone; print tokens; use exact search | Analyzer mismatch, wrong query format, index settings |
| Ranking or packing | Inspect exactly what the reranker reads; list what was dropped | Truncation, small cutoff, duplicates |
| Generation or validation | Give only the gold chunk; feed the validator a known-bad answer | Conflicting context, missing support check |

For recall, exact search tells you whether the approximate index is to blame. If exact search finds the chunk and ANN does not, tune the index: `efSearch` (search width in HNSW, the graph index), `nprobe` (cells searched in IVF, the cluster index), or full-vector rescoring for IVF-PQ (IVF with compressed vectors). If exact search also ranks it too low, index settings will not solve the problem.

**Invariant:** accept a fix only when its predicted effect appears, one design decision changed, the same queries were rerun, every slice was checked, and no forbidden text crossed a permission boundary.

---

### Worked -> Faded Practice + Misconception Repair

#### Set up a blind run

Have someone else plant the faults. If you work alone, let a script choose 2 to 4 of your prepared fault switches:

```python
import json, random
FAULTS = ["fixed_split", "analyzer_mismatch", "post_filter",
          "rerank_truncate", "weak_validator"]
chosen = random.sample(FAULTS, k=random.randint(2, 4))
with open("sealed_faults.json", "w") as f:
    json.dump(chosen, f)
```

Your pipeline reads this file at startup and whenever it rebuilds the index. You do not open it, print the switches, or compare against a clean copy until your reports are finished.

The query set has 40 cases: 10 exact-ID, 8 table, 10 paraphrase, and 12 that should be refused (unanswerable or restricted). Save this baseline before touching anything.

#### Worked example 1: the permission fault

**Step 1: Observe.** Alder users are often refused questions that their own runbook answers. A canary search also finds Birch text in reranker input logs during Alder requests. The displayed answers contain none of it.

*Why this first:* a clean-looking answer does not show that earlier stages were clean.

**Step 2: Predict.** "The permission filter runs after top-k search and reranking. If so, only a few of 50 candidates will be allowed, and the gold chunk will sit beyond position 50 in the unfiltered ranking. If searching only Alder's allowed chunks also misses it, filtering is not why this evidence is lost."

Alder may read 1,000 of 20,000 chunks, a fraction of 0.05. A rough survivor estimate is

$$
50 \times 0.05 = 2.5
$$

This assumes allowed chunks are spread evenly through the ranking, so treat it as a guide.

**Step 3: Probe.** For one failing query, 2 of 50 candidates are allowed. The gold chunk is at position 143 unfiltered, and position 4 when only allowed chunks are searched. The prediction holds.

**Step 4: Fix one decision.** Move the single authorization rule *into* both searches, before anything is ranked for output. BM25 adds scores only for allowed chunks. Dense search scans Alder's 1,000 vectors exactly, which is cheap at this size. Keep the later check as a second defense.

*Why not raise `k`?* It may recover some evidence, but it also feeds more Birch text to the reranker.

**Step 5: Verify and report.** Rerun all 40 queries, the user-by-document permission matrix, and canary checks at every stage.

| Measure | Before | After |
| --- | --- | --- |
| Exact-ID: evidence in context | 4/10 | 5/10 |
| Table: evidence intact in context | 3/8 | 3/8 |
| Paraphrase: evidence in context | 5/10 | 9/10 |
| Correct abstention | 10/12 | 10/12 |
| Requests with forbidden text past the boundary | 6/40 | 0/40 |
| Answerable queries newly passing / failing |  | 5 / 0 |

The report entry around that table reads:

- **Symptom:** false refusals for Alder, and Birch text in logs.
- **First fault:** permission, at candidate retrieval.
- **Prediction and probe:** late filtering; 2 of 50 survived.
- **One change:** authorization enforced during both searches.
- **Still open:** exact-ID and table failures.
- **Permanent test:** canary assertion at every stage.
- **Containment:** purge affected logs and caches, and follow your incident process. A code fix does not erase text already exposed.

#### Worked example 2: the exact-ID miss

**Observe.** `E-4012` still fails. Its gold chunk is intact and allowed but absent from the candidates, so this is a recall fault.

**Predict.** "The exact code should be a strong BM25 match. I suspect the query analyzer splits it differently from the index analyzer. If both produce the same tokens, I am wrong."

**Probe.** Print both outputs:

| Analyzer | Tokens for `E-4012` |
| --- | --- |
| Index time | `e-4012` |
| Query time | `e`, `4012` |

The posting list is stored under `e-4012`, so the query never finds it. Dense search ranks the gold chunk 71st, outside its top 50, behind look-alike codes.

**Fix.** Call the same identifier-preserving analyzer at query time.

**See what fusion does.** BM25 now ranks the gold chunk first. Reciprocal Rank Fusion (RRF) adds $1/(60 + \text{rank})$ for each list containing a chunk. The gold chunk appears in one list:

$$
\frac{1}{61} \approx 0.0164
$$

A generic chunk ranked 6th in one list and 3rd in the other scores

$$
\frac{1}{66} + \frac{1}{63} \approx 0.0310
$$

With these settings, *any* chunk appearing in both top-50 lists scores at least $2/110 \approx 0.0182$, so it outranks a one-list winner. Here the gold chunk lands about 20th after fusion. It survives into the 50 candidates, and the reranker lifts it to first.

**Verify.** Exact-ID rises from 5/10 to 9/10. Four queries newly pass, none newly fail, the other slices are unchanged, and forbidden-text requests stay at 0.

One exact-ID query still fails. Do not stretch this explanation to cover it; open another loop.

#### Faded practice A: the table fault

> [!question] Complete the loop  
> Table queries are still at 3/8. In a failing trace, the header is in `c13` and the needed row is in `c14`.
>
> 1. Write a prediction that could be disproved.
> 2. Choose a probe that needs no model calls.
> 3. Name one fix.
> 4. After your fix, table goes from 3/8 to 8/8, paraphrase drops from 9/10 to 8/10, and everything else is unchanged. Do you accept it?

> [!check]- Answer & Why
>
> 1. **Prediction:** "The five failures have rows separated from their headers. If their chunks already contain the needed header and value, chunking is not the cause."
> 2. **Probe:** compute the evidence-intact rate over the stored chunks. It isolates chunking from search and generation.
> 3. **Fix:** split at structural boundaries and repeat the header in each row group. Rebuild the index under a new version, so old cached results are not reused.
> 4. **Not yet.** The total improves from $9 + 3 + 9 = 21$ to $9 + 8 + 8 = 25$, but one query regressed. Trace it. The new chunker may have separated a sentence from the context that explains it. Explain and repair the loss in a new loop, or revert, before release.
>
> Label gold evidence by **source location and required text**, not by old chunk IDs. New chunks get new content hashes, so ID-based labels would report false failures.

#### Faded practice B: the unsupported number

> [!question] Locate, probe, and repair  
> The context holds chunk `c22`: "Team audit logs are kept for 30 days." The answer is "90 days [c22]", and it passes validation.
>
> Where is the fault? What one probe tests the validator, and what one change would you make? What new harm must your report look for?

> [!check]- Answer & Why  
> The evidence reached the context, so there are two things to separate: the model produced a wrong claim, and validation let it through.
>
> **Probe:** hand the validator this saved answer and context directly. If it passes, inspect its rule. A likely flaw is checking only that `c22` exists in this request's context.
>
> **Change:** require numbers and quotes to match the *cited* chunk. On failure, allow one bounded repair attempt, then abstain.
>
> **New harm:** false refusals, for example if "thirty" and "30" are treated as different. Report false answers and false refusals together. This fix blocks a bad answer; it does not prove the model now generates correctly. Run the gold-context test several times to check that separately, since model output can vary between runs. Number matching also misses wrong claims that reuse a number from the cited text, so it does not replace a support check.

#### Misconception repair

| Misconception | What the cases show |
| --- | --- |
| "Changing several components at once is faster." | It saves a few reruns and loses the knowledge of which change helped or harmed. Faults can also hide each other: fixing permissions recovered only one exact-ID query because the analyzer fault remained. |
| "Dense embeddings make BM25 unnecessary." | In this case dense search ranked `E-4012` 71st, while correctly configured BM25 ranked it first. BM25 can miss paraphrases, so the two cover different failures. |
| "Fixed-size token chunking is a safe default." | It cuts by length, with no knowledge that a header gives a row its meaning. Test it on your documents. |
| "Filtering after top-k keeps recall and security." | Only 2 of 50 candidates survived, and Birch text had already reached the reranker logs. |

"One change" means one design decision tied to one prediction. Moving authorization into both search branches may edit two functions, but it remains one decision.

---

### Exit Check (Production & Transfer)

> [!question] Explain the order  
> Why should you usually repair the earliest loss of evidence before judging later stages? Why is a permission fault handled first even when answers look correct?

> [!check]- Answer & Why  
> Each stage works on what earlier stages pass to it. If chunking destroys evidence, you cannot fairly judge ranking on that query using the damaged chunk. A later fault may exist, but it can stay hidden until the earlier one is fixed. You can still test a later stage separately by giving it perfect input.
>
> Permissions are handled first because the harm does not depend on the final answer. Restricted text in a reranker, log, or cache has already crossed a boundary.

> [!question] Transfer: a new corpus  
> An employee-handbook assistant has a long leave-policy chunk. The answer is in its last sentences. The chunk is at fused position 3, but the reranker places it 38th, and only the top 5 enter the context. The reranker input limit is 512 tokens, and the chunk alone is about 700.
>
> A colleague proposes raising the cutoff to 40 and strengthening the prompt. Write your verdict, prediction, probe, single fix, and report measures.

> [!check]- Answer & Why  
> **Verdict:** ranking. The evidence is among the candidates and missing from the final context.
>
> **Prediction:** "The answer sentence is cut off before the reranker reads it. If the decoded reranker input contains that sentence, truncation is not the cause."
>
> **Probe:** convert the exact input tokens back to text and inspect them.
>
> **Fix:** score the long chunk in overlapping windows that each fit with the query, and use the highest window score. This changes only reranking. Taking the maximum is a design choice to test, since it gives long chunks several chances to score well.
>
> **Why not the colleague's plan:** a cutoff of 40 adds distracting text and cost while leaving the reranker blind to the answer. The prompt change tests a different cause.
>
> **Report:**
>
> - Recall@5 (was the evidence in the top 5?) and NDCG@5 (was it near the top of those 5?). With one relevant chunk at rank $r \le 5$, NDCG@5 is $1/\log_2(r+1)$; it is 0 now. If the chunk moves to rank 2, it becomes about 0.63.
> - Newly passing and newly failing queries, for every slice.
> - p95 latency, because more windows mean more scoring work.
> - Leak assertions and abstention results.

---

### Retention Anchors

**Core primitives**

- **Blind diagnosis:** work from behavior, traces, and probes, with the planted answers sealed.
- **Predict-probe-fix:** state what would disprove you *before* you look.
- **Evidence report:** symptom, first fault, prediction, probe, one change, before and after by slice, wins and losses, remaining doubts, permanent test.

**Causal edges**

- Severed header → ambiguous values → wrong answer that looks like hallucination.
- Analyzer mismatch → term never found → exact-ID recall miss.
- Late permission filter → few survivors *and* restricted text exposed to earlier stages.
- Truncated reranker input → answer unseen → evidence ranked below the cutoff.
- Weak validator → unsupported claim reaches the user.

**Boundary conditions**

- The first-loss check says *where*. A probe tests *why*.
- One symptom can have several causes; fixing one does not close the others.
- A higher average can hide a regression. Read the lost queries.
- Small slices are noisy. Compare query by query, and gather more cases before claiming a small gain.
- Passing canary tests shows no leak in the paths tested, not in every possible path.
- A diagnosis is complete only when someone else can replay your trace and check your evidence.

**The course in one habit:** when a grounded system fails, follow the evidence, find where it was lost or exposed, change one thing, and show what happened to everything else.
