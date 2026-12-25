---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Rubric scope] A rubric reads "FAIL if the reply invents a policy or sounds rude." What test decides whether to split it?
A: Ask whether the two problems have different causes or different fixes. If they do, give each its own rubric and yes/no column.
Extra: A combined FAIL hides which problem occurred, so the label cannot direct a fix.

---

Q: [Ch05 / Rubric design] Why does a pass/fail rubric serve better than a 1-to-5 "quality" score for a named failure mode?
A: It forces a defined line between acceptable and unacceptable, while a score lets each reader draw that line privately.
Extra: Two people can both give a 3 and disagree about whether the reply should ship.

---

Q: [Ch05 / Rubric boundaries] While labeling, a reader says "it depends." What two things might the rubric be missing?
A: A borderline example that shows where the line falls, or a product decision that has not yet been made.
Extra: Wording can explain a decision, but it cannot replace one that nobody has taken.

---

Q: [Ch05 / Rubric isolation] In a rubric for unsupported refund claims, a reply states the policy correctly but curtly. What verdict does it get?
A: PASS. Tone is outside this rubric's failure mode.
Extra: If curtness matters, it needs its own rubric, or this column starts measuring two things.

---

Q: [Ch05 / Rubric examples] Why is a rubric with only obvious PASS and FAIL examples weak?
A: It never shows where the line falls on cases where a reader would hesitate.
Extra: Disagreement concentrates near the boundary, which is where examples carry the most information.

---

Q: [Ch05 / Blind vs independent] What is the difference between a blind labeler and independent labelers?
A: Blind means a labeler cannot see other answers, model verdicts or hints. Independent means labelers do not influence each other's answers.
Extra: Hiding a sheet does not give independence if the raters talked through the row beforehand.

---

Q: [Ch05 / Spoken rules] Two raters agree a rule aloud but never write it into the rubric. Why is this a problem for a later LLM judge?
A: The judge receives the written rubric and evidence, so it cannot apply a rule that exists only in the conversation.
Extra: The human labels then depend on information that the judge never had.

---

Q: [Ch05 / Contamination] You saw the model's verdict on a row before labeling it. Can you relabel that row blind tomorrow?
A: No. That row cannot become blind again for you.
Extra: Use a rater who has not seen the answer, or a fresh row.

---

Q: [Ch05 / Frozen sheets] After both raters freeze their sheets, they discuss a split and one changes their mind. What happens to the original label?
A: It stays unchanged. The adjudicated label is recorded separately with its reason.
Extra: Overwriting it would erase the evidence of how well the rubric worked before discussion.

---

Q: [Ch05 / Observed agreement] Why can two unrelated raters who each pass 90% of items still agree often?
A: Both use "pass" so often that their labels frequently coincide by chance, at an expected 82%.
Extra: $0.9 \times 0.9 + 0.1 \times 0.1 = 0.82$, so high raw agreement needs no careful reading.

---

Q: [Ch05 / Chance agreement] Rater A passes 80% of items and Rater B passes 70%. What is chance agreement $p_e$?
A: $0.8 \times 0.7 + 0.2 \times 0.3 = 0.62$
Extra: Both matching routes count, "both pass" and "both fail."

---

Q: [Ch05 / Rare failures] Failures are rare and observed agreement is high. Where do you look to see whether raters agree on failures?
A: At the fail cells of the 2x2 table: the rows both failed against the rows only one failed.
Extra: A few failure splits barely move $p_o$ when passes dominate.

---

Q: [Ch05 / Agreement vs truth] Two raters match on every row. Why does this not establish that the labels are correct?
A: Both can share the same mistake or follow the same flawed rule.
Extra: Agreement measures consistency between raters, not correctness against the evidence or the product's intent.

---

Q: [Ch05 / Kappa meaning] In $\kappa = (p_o - p_e)/(1 - p_e)$, what does the denominator represent?
A: The agreement available above chance, from $p_e$ up to 1.
Extra: Kappa is the share of that headroom achieved, not the percentage of matching items.

---

Q: [Ch05 / Kappa calculation] Over 100 items: 85 both pass, 5 both fail, and 5 splits in each direction. What is $\kappa$?
A: $p_o = 0.90$, $p_e = 0.82$, so $\kappa = 0.08/0.18 \approx 0.44$.
Extra: A 90% match looks strong, but 82% was already expected by chance.

---

Q: [Ch05 / Kappa and prevalence] Two 2x2 tables both have $p_o = 0.90$. Raters pass 90% in the first and 50% in the second. Which has the higher kappa?
A: The 50% table: $\kappa = 0.80$, against about $0.44$ for the 90% table.
Extra: When one label dominates, expected disagreement shrinks, so each actual split costs more kappa.

---

Q: [Ch05 / Kappa symmetry] If "fail" instead of "pass" is called the positive category, what happens to kappa?
A: Nothing. Kappa is unchanged.
Extra: Kappa counts matches and chance matches in both categories, unlike TPR and TNR, which swap.

---

Q: [Ch05 / Blank labels] One rater left several items blank. Why should code not silently count them as fails?
A: It invents judgments, which changes the table and therefore kappa.
Extra: Report how missing labels were handled and how many rows were affected.

---

Q: [Ch05 / Undefined kappa] When is Cohen's kappa undefined for two raters?
A: When $p_e = 1$, meaning both raters put every item in the same single category.
Extra: The denominator $1 - p_e$ is zero, so perfect raw agreement gives no kappa here.

---

Q: [Ch05 / Bootstrap unit] When bootstrapping a kappa interval, what should be resampled?
A: Whole rows, keeping both raters' labels for an item together.
Extra: Resampling each rater separately destroys the pairing that agreement measures; also count undefined replicates.

---

Q: [Ch05 / Zero-width interval] A bootstrap interval for kappa has zero width. Why is that not certainty?
A: The sample may lack the variety needed for resamples to differ, for example when it contains no splits.
Extra: The bootstrap can only reuse observed rows, so it cannot produce disagreements it never saw.

---

Q: [Ch05 / Kappa cutoffs] A team says any rubric with kappa above a fixed cutoff is certified. What is the flaw?
A: A cutoff is a convention that needs a reason tied to the use, not a universal certification.
Extra: Read it with the table, $n$, observed agreement and interval.

---

Q: [Ch05 / Adjudication: slip] In adjudication a rater says "I missed that sentence in the evidence." What is the fix?
A: Correct that label and record the reason.
Extra: A slip is a reading error, so it does not by itself call for a rubric change.

---

Q: [Ch05 / Adjudication: unclear rule] A rater says "I would fail it too, but the rubric does not say so." What is the fix?
A: Add a sentence and an example to the rubric, linked to the disagreement that prompted them.
Extra: The raters share the judgment; the written rule failed to carry it.

---

Q: [Ch05 / Adjudication: value conflict] A rater understands the rule but thinks the product should behave differently. Who resolves it?
A: The person who owns that product decision.
Extra: Clearer wording cannot settle a dispute about what the behavior ought to be.

---

Q: [Ch05 / Majority vote] Why is a majority vote insufficient for resolving a rubric disagreement?
A: It settles that row's label but leaves the rule that caused the split unrepaired.
Extra: The same ambiguity will return on new rows.

---

Q: [Ch05 / Rubric revision] After editing a rubric from disagreements, why test it blind on fresh items?
A: The discussed rows are contaminated: raters already know their intended answers.
Extra: Agreement on those rows may reflect memory, not clearer wording.

---

Q: [Ch05 / Rule change] A rubric rule changes. Why re-check rows where the raters originally agreed?
A: Both may have applied the old rule, so their shared label can now be wrong.
Extra: Reviewing only splits misses errors created by the edit.

---

Q: [Ch05 / Slices] Overall agreement rises after a rubric revision. What should you check before accepting it?
A: Agreement and failures within important slices.
Extra: A gain on a large group can hide a smaller group getting worse.

---

Q: [Ch05 / TPR vs TNR] When judging pass/fail output against human labels, which rows determine TNR?
A: Only the rows humans labeled FAIL; TNR is the share of them the judge also fails.
Extra: Adding more human-pass rows cannot improve the evidence about catching failures.

---

Q: [Ch05 / Small-sample TNR] A judge scores TNR = 1.00 on 3 human-labeled fails. How much does this show?
A: Very little. The next step is to report the count and collect more real failures.
Extra: Even assuming random independent fails, the one-sided 95% lower bound for 3 of 3 is only about 0.37.

---

Q: [Ch05 / Enrichment] You have too few fails, so you sample more from complaints. Why can this help measure TNR but distort the pass rate?
A: It supplies more real failures for TNR, while overrepresenting failures relative to normal traffic.
Extra: The new failures must still resemble the kinds the judge will face, or TNR may not transfer.

---

Q: [Ch05 / Reweighting] Flagged rows are 10% of traffic with 40% passing; unflagged rows are 90% with 90% passing. What is the estimated overall pass rate?
A: $0.10 \times 0.40 + 0.90 \times 0.90 = 0.85$
Extra: This assumes rows were sampled randomly within each group, however many you took from each.

---

Q: [Ch05 / Synthetic failures] Why can obviously broken, artificial replies give a misleading TNR?
A: They are a different and easier kind of failure than the subtle ones real outputs contain.
Extra: Changing the class ratio is one thing; changing what the failures look like changes what TNR measures.

---

Q: [Ch05 / Ground-truth order] Should inter-rater agreement be measured before or after adjudication?
A: Before, on the frozen independent labels.
Extra: After adjudication the labels have been reconciled, so agreement no longer tests the rubric.

---

Q: [Ch05 / Judge vs ground truth] An LLM judge has scored every row. Why are its verdicts not yet ground truth?
A: They are the thing to be validated against qualified people's labels from evidence and a written rubric.
Extra: Using the judge as its own reference cannot reveal its errors.
