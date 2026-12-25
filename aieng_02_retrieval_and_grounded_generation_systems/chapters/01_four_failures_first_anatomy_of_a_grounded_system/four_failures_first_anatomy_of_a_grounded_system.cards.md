---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Confident Hallucination] A model states a true fact that the supplied text does not support. Is the claim grounded?
A: No. It is true but ungrounded.
Extra: Grounding asks whether a reader with only the supplied text could confirm the claim.

---

Q: [Ch1 / Confident Hallucination] Why can closed-book answering produce fluent but invented claims?
A: Next-token prediction has no required match to any source document.
Extra: Specific, confident wording is not evidence that a claim has a source.

---

Q: [Ch1 / Confident Hallucination] The correct passage is in the prompt, but the answer adds a deadline the passage never mentions. What failed?
A: Generation produced an ungrounded claim.
Extra: Supplying a passage makes a supported answer more likely but does not force it, so check each claim.

---

Q: [Ch1 / Confident Hallucination] How can an answer be fully grounded and still wrong because of the source itself?
A: It faithfully follows a passage that is outdated.
Extra: Grounding measures support by the supplied text, not whether that text is still true.

---

Q: [Ch1 / Table Cut in Half] Why can fixed-size token splitting make a table value unreadable?
A: It cuts by token count, ignoring layout, so a value can be separated from the header that names it.
Extra: A chunk is retrieved whole or not at all, so the missing header does not come with it automatically.

---

Q: [Ch1 / Table Cut in Half] A retrieved chunk has complete table rows but no column names. What should the model do if the meaning cannot be determined?
A: Say it cannot tell.
Extra: Identical header-less chunks can have different correct answers, so model capability cannot recover what is absent.

---

Q: [Ch1 / Table Cut in Half] A team adds chunk overlap to fix severed table headers. Why is this not a guarantee?
A: The overlapping text need not include the header.
Extra: Overlap repeats text near a cut, while the header may be much farther back.

---

Q: [Ch1 / Table Cut in Half] Why can increasing the fixed chunk size fail to protect a table that a smaller setting happened to damage?
A: Changing the size only moves the cut points; it still does not respect table boundaries.
Extra: A larger $N$ can create a new harmful cut elsewhere.

---

Q: [Ch1 / Table Cut in Half] How do you test whether a chunk preserves the meaning of its values?
A: Give a reader that chunk alone and ask whether they can say what each value means.
Extra: An intact row still fails this test if its column names are missing.

---

Q: [Ch1 / Exact-ID Miss] Why can dense retrieval rank a sibling ID's chunk above the requested one?
A: It ranks by vector closeness and applies no identifier equality test.
Extra: Look-alike text can be close in vector space while referring to a different item.

---

Q: [Ch1 / Exact-ID Miss] A user describes a procedure in wording that differs from the document. Which retrieval method may recover what term matching misses?
A: Dense retrieval.
Extra: Dense ranking uses vector closeness, while lexical retrieval depends on shared terms.

---

Q: [Ch1 / Exact-ID Miss] A keyword index breaks part codes into fragments shared by sibling parts. What should you fix to help separate them?
A: Tokenization, so each identifier is also kept whole as a term.
Extra: Keyword search is not automatically exact; spelling and term weighting also affect results.

---

Q: [Ch1 / Permission Leak] Why can filtering after top-k leave a user with too few results even when readable matches exist?
A: Unreadable documents have already occupied places in the top k.
Extra: Permitted documents ranked below the cutoff are never reconsidered by the filter.

---

Q: [Ch1 / Permission Leak] Restricted chunks are removed before display but after being logged. Has data leaked?
A: Yes. Restricted text reached a destination it should not have.
Extra: Logs, caches and models count as destinations, not only the user's screen.

---

Q: [Ch1 / Permission Leak] Why is fetching a much larger candidate set not a fix for post-filtering?
A: It reduces the chance of missing results but exposes more restricted text before the check.
Extra: Better completeness does not make the access boundary secure.

---

Q: [Ch1 / Permission Leak] A user belongs to the document's tenant but shares none of its ACL groups. May they retrieve it?
A: No. Access requires the same tenant and at least one shared group.
Extra: The tenant separates customers; the ACL restricts readers within that boundary.

---

Q: [Ch1 / Permission Leak] Retrieval filters correctly, yet one user receives another user's cached results. What is the likely flaw?
A: The cache key omits identity.
Extra: A correct first lookup does not authorize reuse of its results for someone else.

---

Q: [Ch1 / Permission Leak] A user removed from a group can still retrieve its documents. What should you suspect in the retrieval system?
A: A stale copy of permissions.
Extra: Filtering before ranking is only as correct as the permission data used by the filter.

---

Q: [Ch1 / Pipeline Anatomy] A wrong answer appears at generation, but the supplied chunk had already lost its table header. Which stage should you fix first?
A: Chunking, in the offline ingestion path.
Extra: Where a failure is noticed is not necessarily where it began.

---

Q: [Ch1 / Pipeline Anatomy] When several pipeline stages show bad output, how do you locate where to begin?
A: Find the earliest stage with good input and broken output.
Extra: Later stages may only be carrying forward damaged evidence.

---

Q: [Ch1 / Pipeline Anatomy] Needed evidence is missing from the prompt. What behavior prevents this from becoming a confident unsupported answer?
A: Abstention.
Extra: Abstaining contains the failure but does not repair why the evidence is missing.

---

Q: [Ch1 / Recall@k] A query needs three evidence spans, but only one arrives in the top k. What are Hit@k and Recall@k?
A: Hit@k = 1; Recall@k = 1/3.
Extra: Hit asks whether any needed evidence arrived; recall asks what share arrived.

---

Q: [Ch1 / Gold Evidence] Why label gold evidence as source quotes rather than chunk IDs when comparing splitting methods?
A: Re-splitting changes which text a chunk ID refers to.
Extra: After a source edit, recheck that each quote still exists and still answers the question.

---

Q: [Ch1 / Recall@k] Larger chunks improve Recall@k. What must you control before concluding that the splitting method is better?
A: The total amount of text sent, keeping the budgets similar.
Extra: Larger chunks can raise recall simply by supplying more text.

---

Q: [Ch1 / Recall@k] Two rankings place the same evidence within the top k, but one places it first and the other last. Can Recall@k distinguish them?
A: No. Their Recall@k is the same.
Extra: Recall@k also ignores irrelevant chunks within the top k.

---

Q: [Ch1 / Gold Evidence] How should you evaluate a query that has no gold evidence spans?
A: Check refusal behavior and leaks separately.
Extra: Recall is undefined when there is no needed evidence to count.

---

Q: [Ch1 / Trace Diagnosis] All needed evidence reaches the model, but the answer contradicts it. Is this a retrieval or generation fault?
A: A generation fault.
Extra: The trace shows that the needed evidence survived every stage before generation.

---

Q: [Ch1 / Baseline] A needed quote exists intact in one chunk but never appears in the prompt. After checking source and chunking, what do you inspect next?
A: Ranking, including whether the chunk made the top k.
Extra: Changing the generator cannot supply evidence it never received.

---

Q: [Ch1 / Baseline] Why measure retrieval without running the generator?
A: To isolate whether the needed evidence was retrieved.
Extra: A plausible answer can hide a retrieval miss.

---

Q: [Ch1 / Baseline] Why build and measure a naive end-to-end system before adding components?
A: It provides a baseline for judging whether each addition helps.
Extra: Keeping traces also shows which stage a change affected.

---

Q: [Ch1 / Baseline] You change the encoder to fix one missed query. Why is rerunning only that query insufficient?
A: The change can alter results for other queries, so every query must be rerun.
Extra: The same rule applies after changing the splitting method or $k$.

---

Q: [Ch1 / Baseline] An answer cites a valid ID for a chunk the user may read. Does that establish that the claim is correct?
A: No. A valid citation ID can sit beside a wrong claim.
Extra: Check that the cited text supports the claim, and remember that the source itself may be outdated.
