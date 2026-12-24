---
deck: Learning::deep_learning_pytorch_modern_llm_systems
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Harness: Traceability] A reported score looks suspicious. Which two artifacts must accompany the number so it can be audited?
A: Its run manifest and its per-example log.
Extra: The manifest says what setup ran, and the log shows what each example ID produced.

---

Q: [Ch9 / Harness: Dataset Versioning] You fix a typo in one evaluation question. Why must the set get a new version name and fingerprint?
A: It is now a different test input, so old and new scores are not automatically comparable.
Extra: The fingerprint is computed from content, so even a small edit changes it.

---

Q: [Ch9 / Harness: Sampling Seeds] Why is "we set a seed" weaker than recording the seed rule?
A: The same seed value can be applied in different ways, giving examples different random draws.
Extra: For instance, one generator seeded per run behaves differently from a seed derived per example ID.

---

Q: [Ch9 / Harness: Repeatability] Two runs use the same model at temperature zero but disagree. What do you compare first?
A: Their manifests, then their outputs matched by example ID.
Extra: Neither "same model" nor "temperature zero" guarantees the same software, hardware or settings.

---

Q: [Ch9 / Metrics: NEM vs F1] The reference is "blue whale" and the output is "it is blue whale". With no words removed in cleaning, what are NEM and token F1?
A: NEM = 0 and F1 = 2/3.
Extra: Precision is 2/4 and recall is 2/2, so F1 gives partial credit where exact match gives none.

---

Q: [Ch9 / Metrics: Ranking Flips] Why can two scorers rank the same two models in opposite order?
A: Each scorer keeps and discards different information about the outputs.
Extra: A wordy but correct model can lose under NEM and win under F1.

---

Q: [Ch9 / Metrics: Judge Baseline] Human labels pass 90% of outputs and a judge agrees with humans 91% of the time. Why is this weak evidence for the judge?
A: An always-pass judge would already agree 90% of the time.
Extra: Compare agreement against a trivial baseline, using blind human labels.

---

Q: [Ch9 / Metrics: Judge Bias] Which is more dangerous for an A-vs-B comparison: judge errors spread equally across both, or errors that favor A's style?
A: Errors that favor A's style.
Extra: Model-dependent error distorts the difference itself, although evenly spread errors can still shrink or blur it.

---

Q: [Ch9 / Bootstrap: Pairing] Systems A and B answer the same examples and the metric is a mean. What quantity do you resample?
A: The per-example differences `d = score_B - score_A`.
Extra: Subtracting first keeps shared example difficulty from adding noise to the comparison.

---

Q: [Ch9 / Bootstrap: Non-Average Metrics] For a corpus-level metric that is not a mean of per-example scores, how do you bootstrap the A–B difference?
A: Resample row indices, then recompute the metric for both systems on those same rows.
Extra: Using different indices for A and B breaks the pairing.

---

Q: [Ch9 / Bootstrap: Shapes] `d[idx]` has shape `(B_boot, n)`. Which dimension do you average over?
A: `dim=1`, giving `(B_boot,)`.
Extra: Each row is one resampled evaluation set, so each row needs one mean.

---

Q: [Ch9 / Bootstrap: Grouped Data] You have 200 questions drawn from 20 documents, with related questions per document. What is the resampling unit?
A: The document.
Extra: Treating related questions as independent usually makes the interval too narrow.

---

Q: [Ch9 / Bootstrap: B_boot vs n] What can narrow a confidence interval in a systematic, legitimate way: more bootstrap draws or more independent examples?
A: More independent examples.
Extra: More draws only steady the endpoints, while 4× the examples roughly halves the width.

---

Q: [Ch9 / Bootstrap: Duplicated Rows] Why is the narrower interval from copying every evaluation row four times invalid?
A: The copies add no independent information.
Extra: The bootstrap treats them as new evidence, so it overstates precision.

---

Q: [Ch9 / Bootstrap: Representativeness] An interval is very narrow, but all questions come from one easy topic. What remains unknown?
A: How the system performs beyond the kind of data sampled.
Extra: The interval measures sampling noise, not whether the sample represents your real use.

---

Q: [Ch9 / Tests: Paired Null] Under the paired null hypothesis, why may you flip the sign of each example's difference?
A: The labels A and B are assumed swappable within each example.
Extra: Swapping the labels turns `B - A` into its negative.

---

Q: [Ch9 / Tests: p-value Floor] With n = 5 paired examples, all favoring B, can a two-sided exact sign-flip test on the mean reach p < 0.05?
A: No. The smallest possible p is 2/32 = 0.0625.
Extra: Too few examples limit the evidence no matter how consistent the direction is.

---

Q: [Ch9 / Tests: p-value Meaning] What condition is assumed when a p-value is calculated?
A: That the null hypothesis is true.
Extra: So p is not the probability that the two models are equal.

---

Q: [Ch9 / Tests: Multiple Comparisons] You try 10 prompt variants against a baseline at a family-wide α = 0.05. What Bonferroni cutoff applies to each test?
A: 0.005.
Extra: Ten tries give ten chances for luck, so each must clear α/10.

---

Q: [Ch9 / Tests: Statistical vs Practical] The gain is 0.004 with interval [0.002, 0.006], but the smallest worthwhile gain is 0.02. What is the decision?
A: Do not adopt it for this gain; it is detectable but too small to matter.
Extra: A large sample can make a trivial effect statistically significant.

---

Q: [Ch9 / Tests: Inconclusive Result] The gain interval is [-0.01, 0.06] and the worthwhile gain is 0.02. Why can't you say the systems are equal?
A: The interval still includes both no gain and worthwhile gains.
Extra: "Not shown" reflects thin evidence, not proof of no difference.

---

Q: [Ch9 / Validity: Prompt Tuning] You tune only the prompt on test questions and change no weights. Why is the test score compromised?
A: The system was still fitted to those questions through your choices.
Extra: Once test results change a decision, that set has become dev data.

---

Q: [Ch9 / Validity: Selection Effect] Why is the dev score of the best of many variants likely to be optimistic?
A: Selecting the top score also selects favorable luck.
Extra: Freeze the choice, then measure it on untouched test data.

---

Q: [Ch9 / Validity: Related Items] Paraphrases of the same question appear in both train and test. What can a high test score be mistaken for?
A: Generalization, when it may be recall of near-copies.
Extra: Split related items as a group, not one row at a time.

---

Q: [Ch9 / Validity: Hidden Slice] A 5% slice falls from 0.8 to 0.4 while the other 95% rises from 0.70 to 0.74. Does the overall average rise?
A: Yes, from 0.705 to 0.723.
Extra: A small slice has little weight, so report slice scores with their sizes.

---

Q: [Ch9 / Validity: Audit Limits] A contamination audit finds no overlap, but the pretraining data is undisclosed. What can you claim?
A: No contamination was found in what you checked.
Extra: An audit can reveal contamination but cannot certify its absence.

---

Q: [Ch9 / BM25: Document Frequency] A term appears 30 times, all inside one chunk. What is its df?
A: 1.
Extra: df counts chunks containing the term, not total occurrences.

---

Q: [Ch9 / BM25: Saturation] With k1 = 1.2, why can't repeating one query term endlessly raise a chunk's score without limit?
A: Its repetition factor saturates below k1 + 1 = 2.2.
Extra: Each extra occurrence adds less than the one before.

---

Q: [Ch9 / Retrieval: Chunk Boundaries] Answers from the right document look cut off. What should you check first?
A: Whether any single chunk contains the whole answer span.
Extra: If none does, adjust chunk size or overlap, since ranking cannot return text that no chunk holds.

---

Q: [Ch9 / Retrieval Metrics: recall@k vs MRR] Two rankings both have recall@10 = 1, but one puts the relevant chunk first and the other tenth. Which metric separates them?
A: MRR.
Extra: recall@k ignores order inside the top k.

---

Q: [Ch9 / Dense Retrieval: Masked Pooling] In masked mean pooling over `(B, T, C)`, what do you divide each row's masked sum by?
A: That row's count of real tokens, not `T`.
Extra: Dividing by `T` shrinks shorter texts' vectors according to how much padding they have.

---

Q: [Ch9 / Dense vs BM25] Queries containing exact error codes fail under dense retrieval. Why is BM25 a useful comparison?
A: It matches the literal code, which a single compressed vector may blur or lose.
Extra: Report identifier-heavy queries as their own slice.

---

Q: [Ch9 / Dense Retrieval: Encoder Swap] You replace the embedding encoder but keep the corpus. Why must every chunk be re-embedded?
A: Vectors from different encoders are not in the same learned space.
Extra: This holds even when the two encoders output the same dimension.

---

Q: [Ch9 / Dense Retrieval: ANN vs Retrieval Recall] ANN recall against exact search is 1.0, yet labeled retrieval recall is low. Is the approximate index the cause?
A: No. It matches exact search on these queries, so look at the encoder, chunking or other earlier choices.
Extra: ANN recall measures agreement with exact search, not agreement with relevance labels.

---

Q: [Ch9 / RAG: Token Budget] The window is 4096, the reply reserve 512, fixed text 200 and the question 100, with no history. How many tokens remain for evidence?
A: 3284.
Extra: Count tokens, not words, so that prompt + reply reserve never exceeds the window.

---

Q: [Ch9 / RAG: Abstention] No chunk gets packed into the prompt. What should the pipeline do?
A: Abstain without calling the model.
Extra: A grounded answer is impossible without supplied evidence.

---

Q: [Ch9 / RAG: Citation Check] The model cites a chunk that was retrieved but dropped during packing. Why reject the citation?
A: The model never saw that chunk.
Extra: An accepted citation must name a packed chunk, and its claim still needs a support check.

---

Q: [Ch9 / RAG: Threshold] Why must the abstention threshold τ be chosen again after changing the encoder?
A: The new encoder can produce a different distribution of similarity scores.
Extra: Choose τ on dev data, since a changed retriever or corpus has the same effect.

---

Q: [Ch9 / RAG Eval: Correct vs Faithful] An answer accurately repeats a wrong statement from the supplied context. How does it score on faithfulness and correctness?
A: Faithful but incorrect.
Extra: Faithfulness compares with the context, while correctness compares with the reference.

---

Q: [Ch9 / RAG Eval: No-Context Run] Why run the question with no context when normal RAG already answers it correctly?
A: To test whether the model can answer without the evidence.
Extra: A correct RAG answer alone does not show that the retrieved text was used.

---

Q: [Ch9 / RAG Eval: Retrieval Fault] With a sound reference and source, gold is missing from the context and the oracle run succeeds. Where is the fault?
A: In getting the gold into the context: retrieval, as counted here.
Extra: Check whether the chunk was never retrieved or was retrieved and then dropped in packing.

---

Q: [Ch9 / RAG Eval: Generation Fault] With a sound reference and source, gold is in the context but the answer is wrong. Where is the fault?
A: In generation.
Extra: The needed evidence reached the model, but it did not produce the right answer from it.

---

Q: [Ch9 / RAG Eval: Double Fault] Gold was missing from the context and the oracle run also fails. What does this indicate, given a sound reference and source?
A: Both a retrieval fault and a generation fault.
Extra: Fixing retrieval alone would not be enough, though the diagnosis depends on good gold labels.

---

Q: [Ch9 / Capstone: Planned Metric] After seeing test results, you find a metric that favors your system more. How may you report it?
A: As exploratory, alongside the planned result.
Extra: The decision rule must be fixed before looking at the test data.

---

Q: [Ch9 / Capstone: Failed Runs] 8 of 100 planned questions crash. Why can't you report accuracy on only the other 92 without saying so?
A: Dropping failures silently changes which questions the score describes.
Extra: Follow the planned failure rule and report the crash count.

---

Q: [Ch9 / Capstone: Fair Comparison] Variant B beats A but was given twice the context budget. Why can't the gain be credited to B's method alone?
A: Method and budget changed together.
Extra: Match budgets and precision, or state the comparison as one of whole configurations.

---

Q: [Ch9 / Capstone: Rerun Scope] An identical rerun reproduces your score exactly. What does this leave untested?
A: Whether the result is correct or generalizes to other data, models or configurations.
Extra: Repeatability is a claim about the setup on which it was checked.
