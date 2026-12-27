---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch02]
status: draft
---

Q: [Confounding / Fork] Ice-cream sales and drownings rise together. Why can this happen if neither affects the other?
A: Hot weather pushes both up (ice-cream sales ← heat → drownings).
Extra: A common cause creates a real pattern that would not respond to changing ice-cream sales.

---

Q: [Confounding / No-arrow assumption] If heat is the only shared cause of ice-cream sales and drownings, what should happen to their link among days of similar temperature?
A: It should largely disappear.
Extra: This supports having no arrow between them, but does not prove it, and broad temperature bands may leave some link.

---

Q: [Confounding / Boundary] A variable strongly affects the outcome but is equally distributed across the treatment groups. Does it confound their comparison?
A: No. It does not give either group a head start.
Extra: A confounder is tied to who gets X and also affects Y through a route other than X's effect.

---

Q: [Confounding / Reverse causation] Neighbourhoods with more police patrols have more crime. Besides a common cause or chance, what direction of causation should you consider?
A: Crime may bring more patrols (crime → police).
Extra: An association alone does not say which way the arrow points.

---

Q: [Sample size / Why] Why can't a much larger study repair a comparison between mismatched groups?
A: More data reduces chance wobble but leaves the built-in difference in place.
Extra: If the imbalance persists, you only estimate the biased gap more precisely.

---

Q: [Luck checks / Boundary] A health gap between coffee drinkers and non-drinkers has p < 0.05. What major causal question remains open?
A: Whether the two groups were comparable apart from coffee.
Extra: A small p-value addresses chance under a model, not confounding.

---

Q: [Direction of bias / Healthy users] Flu-shot users have fewer heart attacks, and health-conscious people are more likely to get the shot. If health-consciousness also lowers heart risk, which way is the shot's benefit biased?
A: It is overstated.
Extra: The healthy-user head start pushes in the same direction as the apparent benefit.

---

Q: [Direction of bias / Indication] Patients taking a heart drug die more often than non-users. Why might the drug still be helpful?
A: Doctors may give it to patients who were already at higher risk.
Extra: Confounding by indication can mask a benefit or make it look like harm.

---

Q: [Direction of bias / Frailty] Surgeons tend not to operate on frail patients, who are more likely to die anyway. Which way does this bias the comparison of surgery with no surgery?
A: It makes surgery look better than it is.
Extra: Frailty lowers the chance of treatment and raises the chance of the bad outcome.

---

Q: [Raw gap / Application] Treated patients have a bad-outcome rate 2 points higher than untreated patients. Without any treatment effect or difference, they would have been 5 points higher. What is the treatment effect?
A: It lowers bad outcomes by 3 points.
Extra: Raw gap (+2) = real effect (−3) + built-in gap (+5).

---

Q: [Several confounders / Boundary] One confounder inflates an apparent benefit and another masks it. Why can't arrows alone tell you the net bias?
A: Arrows show direction, not the size of each push.
Extra: The opposing biases may partly cancel, fully cancel or leave either one dominant.

---

Q: [Randomization / Boundary] A trial randomizes a pill, then compares people who actually took it with people who did not. Why is this comparison no longer protected by randomization?
A: People's choices about taking it now help form the groups.
Extra: Random assignment protects the comparison of the groups as assigned.

---

Q: [Stratification / Denominator] A treatment handled 100 cases, including 40 hard cases with 30 successes. What is its hard-case success rate?
A: 75% (30/40).
Extra: A rate within a stratum uses that group's case count in that stratum, not its overall total.

---

Q: [Stratification / Coarse slices] A study compares like with like using only "smoker" and "non-smoker." Why can confounding by smoking remain?
A: Each slice can still mix very different amounts and histories of smoking.
Extra: Groups may differ within a coarse stratum, leaving residual confounding.

---

Q: [Stratification / Vanished gap] A gap disappears after splitting by one confounder. Why does this not prove there is no causal effect?
A: Another uncontrolled confounder could be hiding an effect.
Extra: A sliced result is only as fair as the remaining differences within each slice allow.

---

Q: [Kidney stones / Why the flip] Why can one treatment succeed more often for both small and large stones yet less often overall?
A: It received a larger share of the harder, large-stone cases.
Extra: Unequal case mix weights each treatment's pooled rate differently, producing Simpson's paradox.

---

Q: [Simpson's paradox / Boundary] The pooled and sliced comparisons point the same way. Does that show the pooled gap is fair?
A: No. Case mix may still exaggerate or shrink the gap.
Extra: A reversal is only the most visible thing an imbalance can do.

---

Q: [Standardization / Application] A group succeeds in 90% of easy cases and 50% of hard cases. What is its overall rate under a common mix of 60% easy and 40% hard?
A: 74%.
Extra: 0.60 × 90% + 0.40 × 50% = 74%, and the comparison group must get the same weights.

---

Q: [Standardization / Weights] Why should the common weights come from case counts rather than success counts?
A: The weights should describe how common each kind of case is, independent of how it turned out.
Extra: Success-based weights would mix the outcome into the adjustment.

---

Q: [Standardization / Invariant] Treatment A has a higher success rate than B in every slice. Can a common case mix make B's standardized rate higher?
A: No. A remains higher.
Extra: With identical nonnegative weights over those slices, averaging larger rates gives a larger result.

---

Q: [Adjustment / Application] A headline says coffee drinkers have more lung disease "after adjusting for age and sex." What important missing factor should you raise?
A: Smoking.
Extra: If smoking is linked to coffee drinking, its effect on lungs can remain in the adjusted gap.

---

Q: [Arrows / Confounder vs mediator] What distinguishes a confounder Z from a mediator Z in a study of X's effect on Y?
A: A confounder influences X and Y; a mediator is changed by X and then affects Y.
Extra: Compare Z → X and Z → Y with X → Z → Y.

---

Q: [Over-adjustment / Application] Exercise lowers blood pressure, which lowers heart-attack risk. For exercise's whole effect, why not compare only people with the same post-exercise blood pressure?
A: It removes part of the effect you are trying to measure.
Extra: Blood pressure measured after exercise is a mediator on this causal path.

---

Q: [Arrows / Timing] Blood pressure affects who gets a drug, and the drug later changes blood pressure. For the drug's whole effect on stroke, which measurement should you split on: before or after treatment?
A: Before treatment.
Extra: The earlier value can confound, while the later value can carry the drug's effect.

---

Q: [Split or pool / Reversal] A pooled comparison favours a drug, but slicing by a symptom the drug changes reverses it. Assuming fair assignment, which answers the question about the drug's whole effect?
A: The pooled comparison.
Extra: The causal diagram, not the fact of a reversal, determines whether to split.
