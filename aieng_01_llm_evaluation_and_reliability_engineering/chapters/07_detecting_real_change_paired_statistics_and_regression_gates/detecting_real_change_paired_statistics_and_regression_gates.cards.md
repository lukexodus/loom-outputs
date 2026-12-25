---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Score variation] You rerun an unchanged system on the same inputs and the total score moves. Why can borderline cases cause this?

A: Their verdicts can flip between generation or judging runs, and the flips move the total.

Extra: Temperature zero or a calibrated judge does not guarantee an exact score.

---

Q: [Ch7 / Sources of variation] What extra source of score movement appears when you draw a new set of cases, compared with rerunning the same set?

A: Case-sampling variation: the new draw contains a different mix of hard inputs.

Extra: Rerunning one fixed set cannot show how much another set would have differed.

---

Q: [Ch7 / A/A comparison] An A/B gap will come from single runs with a fresh judge call for each version. How should the A/A comparison be run?

A: Run one version against itself with the same cases, one run per side and fresh judge calls.

Extra: An A/A run that reuses outputs or verdicts leaves out noise that the real comparison will contain.

---

Q: [Ch7 / Noise floor] A candidate's score gap is no larger than typical A/A gaps. Why can't you conclude the change is harmless?

A: Noise can hide a real effect.

Extra: "Not distinguishable from noise" reports weak evidence, not equivalence.

---

Q: [Ch7 / Paired design] Version A scored on one case set and version B on another. Why is subtracting the two scores a poor test of the change?

A: The gap mixes the version effect with the difference in case difficulty.

Extra: Run both versions on the same cases with the same evaluator.

---

Q: [Ch7 / Paired arithmetic] Across 80 paired cases, a candidate fixes 9 and breaks 5. What is the change in pass rate?

A: $(9 - 5)/80 = +5$ percentage points.

Extra: The 14 flips show more movement than the net figure, and not every flip is necessarily caused by your edit.

---

Q: [Ch7 / Pass rate vs flips] The pass rate is identical before and after a change. What should you count before saying nothing changed?

A: The fixed cases and the broken cases.

Extra: Equal numbers of each cancel in the total while behaviour has changed.

---

Q: [Ch7 / Pairing] Why should before-and-after results be joined on `case_id` and not on row position?

A: Reordering or a missing row can pair results from different cases.

Extra: Report unpaired cases; never drop them silently.

---

Q: [Ch7 / Missing results] A candidate run times out on a case. How should the paired quality comparison treat it?

A: As a missing result, reported as unpaired, not as a quality failure.

Extra: If the case is required, the gate can be no better than inconclusive.

---

Q: [Ch7 / Paired bootstrap] What does one draw select when bootstrapping a comparison of two versions on the same cases?

A: One case together with both of its results, or equivalently its difference $d$.

Extra: Resampling each version separately discards the pairing and usually widens the interval.

---

Q: [Ch7 / Repeated trials] You run 50 cases with 3 trials each. What is $n$ for the paired bootstrap, assuming the cases are independent?

A: 50. Average the trials within each case first.

Extra: Trials are repeated looks at one case, not new cases.

---

Q: [Ch7 / Related cases] Several test cases are paraphrases of the same source question. What should the bootstrap resample?

A: The whole related group, as one unit.

Extra: Treating related rows as independent overstates how much evidence you have.

---

Q: [Ch7 / Overlap trap] The separate intervals for versions A and B overlap. Which interval should you inspect to judge the change on paired cases?

A: The interval for the per-case difference.

Extra: Overlapping separate intervals can coexist with a difference interval that excludes zero.

---

Q: [Ch7 / Narrow interval] What kind of error can remain large even when a bootstrap interval is very narrow?

A: Bias, such as systematic judge error or an unrepresentative sample.

Extra: The interval describes sampling variation in the measured data, not whether the measurement is right.

---

Q: [Ch7 / Non-inferiority margin] What should determine the margin $\delta$?

A: The specification and the costs of errors: how large a drop you can tolerate.

Extra: Set it before seeing candidate results; loosening it afterwards is fitting the rule to the outcome.

---

Q: [Ch7 / Excludes zero] The margin is 5 points and the change interval is $[-3, -1]$ points. What is the non-inferiority verdict?

A: Pass, because the lower end is above $-5$.

Extra: The interval indicates a drop, but not an intolerably large one; other gate rules can still block.

---

Q: [Ch7 / Includes zero] The margin is 5 points and the change interval is $[-8, +6]$ points. What is the verdict?

A: Inconclusive, because the interval straddles $-5$.

Extra: Including zero does not show the versions are equal; more evidence is needed.

---

Q: [Ch7 / Fail vs inconclusive] With margin $\delta$, what separates a shown intolerable drop from an unresolved one?

A: A fail needs the whole interval below $-\delta$; an interval touching or straddling $-\delta$ is inconclusive.

Extra: The upper end decides whether the failure has been shown.

---

Q: [Ch7 / Zero failures] A system has zero failures in 150 independent, representative cases with correct verdicts. What rough 95% ceiling does this put on its failure rate?

A: About $3/150 = 2\%$.

Extra: This is an upper limit, not an estimate that the failure rate is 2%.

---

Q: [Ch7 / Zero-width interval] Every paired difference you observed is 0. Why is the bootstrap interval exactly 0 to 0?

A: Every resample contains only zeros.

Extra: It means no change was observed, not that no change is possible.

---

Q: [Ch7 / Detection threshold] With 50 paired cases, 3 broken and 0 fixed, why does a 95% percentile bootstrap interval still reach zero?

A: About 4.5% of resamples contain none of the broken cases, which is more than the 2.5% upper tail.

Extra: In this no-fixes setup, 4 broken cases are enough for the interval to sit wholly below zero.

---

Q: [Ch7 / Power and churn] Candidate X breaks 5 cases and fixes 0. Candidate Y breaks 15 and fixes 10. Both use the same 100 cases. Why is Y's drop harder to detect?

A: Its per-case differences are noisier, so the interval is wider around the same net drop of 5 points.

Extra: Detection power depends on how many cases flip each way, not only on the net change.

---

Q: [Ch7 / Smallest detectable drop] Before quoting a "smallest detectable drop", which performance target must you choose?

A: The detection power, meaning the share of evaluations that should catch that drop.

Extra: The result also depends on case count, flip pattern, interval level and what counts as "caught".

---

Q: [Ch7 / Many comparisons] You run 10 independent slice checks, each with a 5% false-alarm chance, on an unchanged system. What is the chance of at least one alarm?

A: $1 - 0.95^{10} \approx 40\%$.

Extra: Correlated checks need not follow this formula.

---

Q: [Ch7 / Strictness trade-off] You make every slice check stricter about raising an alarm. What do you pay for the fewer false alarms?

A: More real drops are missed.

Extra: More independent cases can improve this trade-off; a threshold change alone only moves along it.

---

Q: [Ch7 / Critical slice] Why must a blocking critical slice be declared before results are seen?

A: A slice picked because it looks bad has an ordinary interval that overstates the strength of the evidence.

Extra: Choose critical slices by the severity of failure; treat surprises found later as leads to test on fresh cases.

---

Q: [Ch7 / Judge shrink factor] A judge has TPR 0.9 and TNR 0.8, the same for both versions. A true drop of 10 points appears on average as what judged drop?

A: $(0.9 + 0.8 - 1) \times 10 = 7$ points.

Extra: A smaller shrink factor weakens the signal and makes real drops harder to detect.

---

Q: [Ch7 / Margin units] Your tolerable true drop is 5 points and the judge's matched shrink factor is 0.7. What margin applies to the judged change?

A: $0.7 \times 5 = 3.5$ points.

Extra: Applying the 5-point true margin to judged scores would be too lenient; uncertainty in the judge's rates also matters.

---

Q: [Ch7 / Shared judge] Why doesn't using the same judge for both versions guarantee that its errors cancel?

A: A version can change output style and therefore the judge's TPR or TNR.

Extra: Unmatched rates can manufacture or hide a change.

---

Q: [Ch7 / Judge audit] Why should blind human labelling include a random sample of non-flipped cases as well as the flips?

A: An unchanged judge verdict can hide a real fix or break.

Extra: Blinding keeps knowledge of the version or judge verdict from steering the human label.

---

Q: [Ch7 / Hard rule vs margin] When should a behaviour get a zero-tolerance check instead of a margin and paired interval?

A: When a single occurrence is unacceptable.

Extra: A better average cannot offset a forbidden act.

---

Q: [Ch7 / Trials in the gate] A forbidden act appears in 1 of 3 trials of one case. Why can't you average the trials before applying the zero-tolerance rule?

A: The rule judges every raw row and trial, so one occurrence blocks.

Extra: Averaging within a case serves statistical estimation, not zero-tolerance checks.

---

Q: [Ch7 / Clean retry] A candidate violates a critical rule, then passes on a rerun. What is the gate decision for that candidate's original evaluation?

A: It remains blocked.

Extra: A clean retry shows the violation is not certain to recur, not that it cannot.

---

Q: [Ch7 / Gate layering] The overall statistical check passes but a pre-declared critical slice is inconclusive. Does the candidate ship?

A: No. The worst verdict wins, and only PASS ships.

Extra: A later or broader pass cannot cancel an earlier block.

---

Q: [Ch7 / False alarms] How do you measure whether a gate blocks too often?

A: Run it repeatedly on unchanged reruns and count the blocks.

Extra: Declare beforehand what counts as blocked, including whether inconclusive does.

---

Q: [Ch7 / Planted fault] A planted fault is blocked, but by a different rule from the one designed to catch it. Why is the intended rule still unproven?

A: The block does not show that the intended rule can fire.

Extra: Credit each catch to the rule responsible for it.

---

Q: [Ch7 / Gate error rates] Why is a 0% miss rate insufficient evidence that a gate is good?

A: A gate that blocks nearly everything also misses nothing.

Extra: Report false-alarm and miss rates together, using runs where the right answer is known.

---

Q: [Ch7 / Revalidation] You replace the judge but keep the same rules and margins. What must you do before relying on the gate's old error rates?

A: Measure both its false-alarm rate and its miss rate again.

Extra: Changes to rules, margins or cases also invalidate the old measurements.
