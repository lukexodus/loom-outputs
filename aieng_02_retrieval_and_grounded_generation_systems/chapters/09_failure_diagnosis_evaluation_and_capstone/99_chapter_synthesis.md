## Chapter 9 Synthesis: Failure Diagnosis, Evaluation, and Capstone

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Audit corpus, workload and access rules"] --> B["Design record and acceptance criteria"]
    A --> C["Eval set: slices, principals, source-span gold"]
    B --> D["Build: structured chunks, permitted retrieval, rerank, generate, verify"]
    C --> E["Run and trace"]
    D --> E
    E --> F{"Failed case or leak?"}
    F -- "yes" --> G["Find the first loss or exposure"]
    G --> H["Predict, probe, substitute a perfect stage"]
    H --> I["Change one thing"]
    I --> E
    F -- "no" --> J["Compare with baseline: range and loss list"]
    J --> K{"Gate: leaks, protected cases, slices"}
    K -- "fail" --> G
    K -- "pass" --> L["Release and monitor"]
    L -- "new failures and query shifts" --> C
    L -- "corpus or access rules change" --> A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Citation precision** vs **citation recall** | A: you ask whether the citations shown support their claims | B: you ask whether every claim has support | Stuffing in citations looks like progress |
| **Correct abstention** vs **false refusal** | A: the question is unanswerable for this user | B: the question is answerable for this user | A system that refuses everything looks safe |
| **Recall failure** vs **ranking failure** | A: allowed, intact gold is in no candidate list | B: gold was a candidate but did not reach the prompt | You tune a reranker that never saw the evidence |
| **Ranking failure** vs **generation failure** | A: gold is missing from the prompt | B: the answer claims more or less than the prompt supports | You rewrite the prompt when the evidence never arrived |
| **Missed** vs **blocked** | A: permitted evidence was not found | B: forbidden evidence was correctly denied | You "fix" a working permission rule and create a leak |
| **First-loss check** vs **probe** | A: you need to know *where* it failed | B: you need to test *why* | A guess gets reported as a cause |
| **Resampling queries** vs **running A against itself** | A: you ask how much the gain depends on the query mix | B: you ask how much the same system varies between runs | Run-to-run variation is mistaken for improvement |
| **General log** vs **replay** | A: you keep pointers, versions and numbers | B: you reconstruct a case under the viewer's current permissions | The log becomes an unguarded copy of restricted text |

### Interleaved Practice Set

**Problem 1**

> [!question]  
> Your eval set has 40 answerable and 10 unanswerable queries. A stricter abstention prompt changes the results as follows.
>
|  | Old | New |
| --- | --- | --- |
| Abstentions on unanswerable | 5 | 9 |
| Abstentions on answerable | 2 | 10 |
>
> A teammate says, "Correct abstention jumped, so ship it." What do you report, and what do you check next?

> [!check]- Answer & Why
>
> - **Correct-abstention rate** rose from 5/10 = 50% to 9/10 = 90%.
> - **False-refusal rate** rose from 2/40 = 5% to 10/40 = 25%.
> - Queries with the right *answer-or-abstain decision* fell from 43/50 to 39/50. This does not check whether the answers given were correct.
>
> The change traded 4 better refusals for 8 worse ones. Do not ship on the headline number.
>
> Next, read the newly refused queries by slice and open their traces. If the gold evidence never reached the prompt, refusing may be reasonable and the fault is earlier. If it did reach the prompt, the abstention rule is probably too strict. Also remember that with only 10 unanswerable queries, each one moves that rate by 10 points.

**Problem 2**

> [!question]  
> A permitted user asks for the torque limit of part `KX-4410B`. The system answers with the value for `KX-4401B` and presents it as the value for `KX-4410B`.
>
> The trace shows:
>
> - The correct table unit is intact, with its header, and the user may read it.
> - It is in neither the keyword (BM25) candidates nor the dense candidates, even with exact search.
> - The index keeps part codes whole, but the query analyzer splits them at the hyphen and letters.
>
> Where is the first loss? Would a perfect reranker help? State a probe and what would disprove your idea. Is there a second fault?

> [!check]- Answer & Why  
> **First loss: recall.** An intact, allowed unit is in no candidate list. A perfect reranker cannot help, because it can only reorder what it receives.
>
> **Prediction:** the analyzer mismatch prevents the keyword match. **Probe:** make the query analyzer match the index analyzer, change nothing else, and rerun. If the gold unit still does not appear, your idea is insufficient or wrong.
>
> Exact dense search already removed approximation and the unit was still missing. So the approximate index (ANN) is not what hid it from this exact-search run.
>
> **Second fault: generation or verification.** The context held a value for a *different* part. The system should have abstained, but it made an unsupported claim. Fixing recall may hide this symptom without fixing the weak check. Test it separately by withholding the gold unit and confirming that the system abstains.

**Problem 3**

> [!question]  
> A contractor asks about salary bands they may not see. Search takes the top 10 chunks, the reranker reads all 10, and then a permission filter removes 7 restricted HR chunks. The system refuses to answer, and the eval marks the case as a pass. Do you agree? What would you change in both the pipeline and the tests?

> [!check]- Answer & Why  
> **No. This is a failure.** Restricted text reached the reranker, which is a leak even though the final answer showed nothing. Late filtering also wasted 7 of the 10 places, so permitted evidence could be lost on other queries.
>
> **Pipeline:** filter during retrieval, and re-check permissions before any model sees text. If the allowed set is small, search it exactly.
>
> **Tests:**
>
> - Check the trace for forbidden documents at *every* boundary, including reranker input, prompt and logs.
> - Add a control: an HR user asks the same question and should get an answer.
> - Add a must-answer question for the contractor on permitted material.
>
> Without these controls, a system that is simply broken or silent would also "pass."

**Problem 4**

> [!question]  
> A new chunk size is tested on 50 queries with source-span gold. Eight queries go from miss to hit, 3 go from hit to miss, and 39 do not change. The resampled 95% range of the gain is roughly −0.02 to +0.22. All 3 losses are in the table slice, which has 6 queries. Does it pass the gate?

> [!check]- Answer & Why  
> The average gain is (8 − 3) / 50 = **+0.10**. The range includes zero, so this set does not firmly establish an overall gain.
>
> The table slice has 3 losses and no gains, so its hit rate fell by 50 points. **Block it** if table cases are protected or the slice drops below its acceptance threshold. Even without a written rule, investigate before release.
>
> Read the 3 lost chunks as the model would see them. A likely idea is that values were cut from their headers, but that needs a probe. Try splitting at table structure, then rerun the whole suite. Because the gold points to source spans, the labels remain usable after rechunking.

### Novel Transfer Challenge

> [!question]  
> A property company runs a grounded assistant for tenants and building managers. To cut latency, the team adds an **answer cache** keyed only on the question text.
>
> All stage tests pass, the faithfulness average is unchanged, and response time drops. Then two reports arrive:
>
> 1. A tenant asked "Can my late fee be waived?" and received rules from a manager-only document.
> 2. Another user was quoted a fee that was changed last week.
>
> Explain why the tests missed this. Then give your probe, your fix and the permanent tests.

> [!check]- Answer & Why  
> **Leading idea:** the cache creates a new path around retrieval and its permission filter. A manager's answer can be saved and then served to a tenant who types the same question. An old answer can also outlive the document it came from.
>
> **Why the tests missed it:**
>
> - Stage tests check each part alone, not the join between the cache and the rest.
> - A faithfulness judge asks whether claims match the supplied context. A manager-only or outdated passage can still support a claim perfectly.
> - An eval that runs one user per question, on a fixed corpus, never exercises reuse.
>
> **Probe:** check the trace for a cache hit, including who created the entry and from which corpus version. Then, in an isolated test setup, have a manager ask first and a tenant ask second. Repeat with the cache off. If the tenant still gets restricted rules with the cache off, the cache is not the only cause.
>
> **Contain first:** disable the cache until it is fixed.
>
> **Fix, written as a cache contract:**
>
> - Reuse an answer only within the same permission scope. Include anything else that changes the answer, such as the building.
> - Re-check the viewer's *current* access to the cited sources before serving.
> - Invalidate entries when the corpus, model, prompt or retrieval settings change.
>
> **Permanent tests:**
>
> - Same question, two users, both orders.
> - Access revoked after an answer was cached.
> - A fee updated after an answer was cached.
> - A permitted repeat question that *should* hit the cache and be answered.
> - A marker string planted in a manager-only test document, checked for in tenant prompts, answers and logs.
>
> A clean marker test covers only the paths you tested. Finally, rerun the gate, report latency beside the safety results, and recheck any "unanswerable" labels affected by the new corpus version.
