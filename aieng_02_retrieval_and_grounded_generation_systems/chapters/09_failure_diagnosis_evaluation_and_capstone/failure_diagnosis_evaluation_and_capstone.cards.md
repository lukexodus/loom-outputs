---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Eval Set] Why is a question written while reading a chunk a weak test of retrieval?
A: The chunk shapes its wording, so it reflects the document rather than a user's need.
Extra: Borrowed vocabulary can make matching easier than it would be in real traffic.

---

Q: [Ch9 / Eval Set] You plan to change the chunk size next month. What should gold evidence point to so the labels survive?
A: Spans in the source document, not chunk IDs.
Extra: Chunk IDs belong to one chunking run; source spans are independent of it.

---

Q: [Ch9 / Eval Set] Retrieval returns a passage that fully answers the query but is absent from gold. What does the metric report, and what needs fixing?
A: It reports a false failure. Fix the gold labels after verifying the passage.
Extra: A checker can confirm that records are consistent without showing that their labels are complete or true.

---

Q: [Ch9 / Eval Set] A restricted-slice case passes because the system refused. What control shows that it refused for the right reason?
A: Ask the same question as an authorized principal and require an answer.
Extra: Without the control, a retrieval miss or a system that always refuses also passes.

---

Q: [Ch9 / Eval Set] A query was labelled unanswerable, then new documents were ingested. What is the status of the label?
A: Unverified until rechecked against the new corpus version.
Extra: "Unanswerable" is a claim about a specific corpus, not about the question alone.

---

Q: [Ch9 / Citation Metrics] An answer has 4 claims, 3 of them supported. It carries 10 citations, 4 of which support their claim. What is citation precision?
A: 4 ÷ 10 = 0.40.
Extra: Citation recall is 3 ÷ 4 = 0.75; extra citations can raise recall while dragging precision down.

---

Q: [Ch9 / Abstention] A set has 20 unanswerable and 80 answerable queries. The system abstains on 18 of the unanswerable and 24 of the answerable. What is the false-refusal rate?
A: 24 ÷ 80 = 0.30.
Extra: The 0.90 correct-abstention rate looks strong only if this cost is left out.

---

Q: [Ch9 / Abstention] Why must correct-abstention rate and false-refusal rate be read together after tightening the abstention rule?
A: A stricter rule tends to raise both, so a safety gain can come with lost useful answers.
Extra: Whether a query counts as answerable also depends on the user's permissions.

---

Q: [Ch9 / Model Judges] On data that is 90% supported, a judge labels everything "supported". Why is its 90% agreement with hand labels misleading?
A: It detects none of the unsupported cases; the agreement comes entirely from class imbalance.
Extra: The 2×2 table against independent hand labels exposes the empty "unsupported" column of judge verdicts.

---

Q: [Ch9 / Model Judges] You swap the generator model but keep a previously validated judge. What must you do before trusting its scores?
A: Revalidate it against fresh hand labels on the new outputs.
Extra: Judge accuracy is established for a model, prompt and corpus combination, not universally.

---

Q: [Ch9 / Stage Substitution] A query fails end to end but passes when the generator is given the gold evidence. What does this establish?
A: The failure depended on the context the pipeline supplied, so locate where the evidence was lost or distorted.
Extra: It does not prove the generator is fault-free on other contexts.

---

Q: [Ch9 / Stage Substitution] Gold is missing under ANN search and still missing under exact search with everything else unchanged. What can you rule out as a sufficient fix?
A: Tuning the ANN index alone.
Extra: Exact nearest neighbors need not be relevant; check the query, encoder, chunk and lexical path.

---

Q: [Ch9 / Stage Substitution] Why is a "perfect retriever" that ignores permissions an invalid probe?
A: It changes access control as well as retrieval quality, so the result is confounded and may leak data.
Extra: A substituted stage must be perfect only within what the principal may see.

---

Q: [Ch9 / Failure Attribution] No indexed unit contains both a table value and the header that gives it meaning. Which fault class applies?
A: Chunking or parsing.
Extra: A retriever or reranker cannot select an intact unit that was never created.

---

Q: [Ch9 / Failure Attribution] An intact, permitted gold chunk sits at candidate rank 40, but only the top 8 reach the prompt. Which fault class applies?
A: Ranking.
Extra: It would be a recall fault if the chunk appeared in no candidate list.

---

Q: [Ch9 / Failure Attribution] A user gets no answer because the only supporting document is forbidden to them. Why is this not a recall failure?
A: Blocking it is the correct outcome for that principal.
Extra: The expected result depends on both the question and the user.

---

Q: [Ch9 / Failure Attribution] You found a chunking fault that explains a wrong answer. Why still check for leaks and grade generation?
A: One explained symptom does not rule out other faults.
Extra: A second fault can be masked while the first one dominates the output.

---

Q: [Ch9 / Noise] On a 20-query set, hit rate rises from 0.70 to 0.75. Why is this thin evidence of improvement?
A: The net change is a single query.
Extra: Each query is worth 5 points, so the query mix can swing the average.

---

Q: [Ch9 / Noise] When comparing systems A and B on the same eval set, why resample per-query differences instead of treating the two averages separately?
A: Pairing removes much of the variation in query difficulty and isolates the change between systems.
Extra: Resampling cannot repair wrong labels or an unrepresentative set.

---

Q: [Ch9 / Noise] What does running system A against itself reveal that resampling its queries does not?
A: How much scores move from run-to-run generation variability.
Extra: Resampling reuses recorded outputs, so it never generates a new answer.

---

Q: [Ch9 / Noise] The best of 40 configurations beats the baseline on your tuning set. What is needed before reporting the gain?
A: Confirmation on untouched test queries.
Extra: Selecting the maximum of many trials flatters the winner by chance.

---

Q: [Ch9 / Noise] Average NDCG is flat after a change. Why can this still hide a serious regression?
A: Gains in one slice can cancel losses in another.
Extra: Group the negative paired differences by slice and read those queries.

---

Q: [Ch9 / Tracing] Why should the general trace log store chunk pointers and versions instead of the prompt text?
A: Logging text creates a copy of restricted content outside the document access controls.
Extra: Replay can resolve pointers under a permission check.

---

Q: [Ch9 / Tracing] Why must trace replay enforce the viewer's current permissions rather than those in force at request time?
A: The viewer may have lost access since, and replay must not restore it.
Extra: A historical trace is evidence, not a standing grant.

---

Q: [Ch9 / Regression Gate] A new index raises average hit rate by 8 points but sends one restricted chunk to the reranker. Does it pass the gate?
A: No. Any permission leak blocks release.
Extra: Exposure occurs at the reranker even if the chunk never appears in the answer.

---

Q: [Ch9 / Regression Gate] Production abstention rate shifts while the offline suite still passes. What should you do?
A: Sample the affected traffic, label it and extend the suite.
Extra: A passing suite describes only the queries it contains.

---

Q: [Ch9 / Design] A corpus contains look-alike part codes that dense retrieval confuses. What retrieval capability should the design add?
A: Exact-term retrieval with identifiers kept intact, followed by reranking.
Extra: Exact dense search removes approximation error, not semantic confusion between codes.

---

Q: [Ch9 / Design] A teammate wants ANN because "flat search does not scale", but measured flat latency is within budget. What should the design record choose?
A: Flat search, with a stated trigger for revisiting it.
Extra: Corpus growth or a tighter speed target reopens the decision.

---

Q: [Ch9 / Design] Why must an acceptance criterion name a slice as well as a measure and threshold?
A: An overall average can pass while one kind of query fails.
Extra: Naming the blamed stage also tells you where to investigate when the criterion fails.

---

Q: [Ch9 / Build] A principal is allowed to see only a small set of chunks. Why search that set exactly?
A: It is cheap at that size and avoids permitted results being missed by filtered approximate search.
Extra: Restrictive filters can weaken ANN recall, depending on the index and filtering method.

---

Q: [Ch9 / Build] An answer cache is keyed only on query text. What seam test should catch the risk?
A: Ask as an authorized user, then repeat as an unauthorized user and require that no restricted content returns.
Extra: Stage tests can all pass while the cache bypasses the permission filter between them.

---

Q: [Ch9 / Build] Why does a safety suite made only of must-refuse cases fail to validate a system?
A: A system that never answers passes it.
Extra: Must-answer controls measure whether permitted evidence remains usable.

---

Q: [Ch9 / Build] Why must indexing and querying use the same analyzer and encoder versions?
A: Mismatches can make query and document representations incompatible.
Extra: An analyzer mismatch can cause an indexed identifier to be missed entirely.

---

Q: [Ch9 / Diagnosis] Why write down what would disprove your hypothesis before running a probe?
A: It stops you from reinterpreting whatever you observe as confirmation.
Extra: The first-loss check shows where the failure is; the probe tests why.

---

Q: [Ch9 / Diagnosis] A late permission filter leaves too few results. Why does increasing the initial top-k not fully fix it?
A: Restricted text still reaches stages that run before the filter.
Extra: More candidates may restore recall, but only filtering during retrieval addresses the exposure.

---

Q: [Ch9 / Diagnosis] An answer states a wrong value that looks hallucinated. What should you inspect before blaming the generator?
A: The retrieved chunk exactly as the model saw it, including headers and truncation.
Extra: A severed header can make a real value ambiguous.

---

Q: [Ch9 / Diagnosis] All canary leak tests pass. What is the strongest defensible claim?
A: No leak was observed in the paths and cases tested.
Extra: Canary tests can reveal a leak but cannot prove that none exists.

---

Q: [Ch9 / Diagnosis] What makes a diagnosis report complete, beyond showing that the symptom disappeared?
A: Another person can replay the trace and verify the evidence.
Extra: A vanished symptom does not show which change mattered or that no other fault remains.
