---
deck: Learning::epidemiology_clinical_evidence_health_systems
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Label shuffling] Why does re-dealing the group labels, with outcomes held fixed, show what luck alone can do?

A: If the treatment did nothing, each person's outcome would be the same in either group, so any gap after re-dealing comes from the deal.

Extra: The shuffles build the no-effect world against which the observed gap is judged.

---

Q: [Ch4 / p-value] In 1,000 label shuffles, 30 give a gap at least as large as the observed one. What is the estimated p-value?

A: About 0.03.

Extra: It is the share of no-effect deals that match or beat the real gap.

---

Q: [Ch4 / p-value] A colleague says, "p = 0.04, so there is only a 4% chance this is a fluke." What is wrong?

A: The p-value assumes no effect and asks how often such a gap would arise. It does not give the probability that there is no effect.

Extra: The chance that a finding is a fluke also depends on how plausible a true effect was beforehand.

---

Q: [Ch4 / Small numbers] Why is "four times the risk," based on 4 events versus 1 in two groups of 20, weak evidence?

A: With so few events, luck alone easily produces a large ratio.

Extra: Check the head counts before being impressed by a ratio.

---

Q: [Ch4 / Many tested ideas] Lab A tests long shots and Lab B tests plausible ideas, with the same threshold and power. Whose "significant" results contain a larger share of flukes?

A: Lab A's.

Extra: When true effects are rare, false alarms make up more of the positive results.

---

Q: [Ch4 / Uncertainty] A risk ratio is 0.70, with a 95% interval of 0.45 to 1.10. Why is "it does nothing" unjustified?

A: The data are compatible with no effect, but also with a large reduction in risk.

Extra: The interval runs from 55% lower risk to 10% higher, so the study cannot settle which.

---

Q: [Ch4 / Precision vs size] What is the difference between a narrow interval and a large effect?

A: Narrow means the size is well pinned down. Large describes the size itself.

Extra: A very large study can estimate a trivial effect very precisely.

---

Q: [Ch4 / Worthwhile effects] A drug must lower a pain score by at least 10 points to be worth taking. The 95% interval for its benefit is 1 to 3 points. What do you conclude?

A: The benefit is distinguishable from zero but too small to be worthwhile.

Extra: Judge both ends against the smallest worthwhile effect, not only against zero.

---

Q: [Ch4 / Headline risks] A treatment "halves the risk" from a baseline of 2 in 1,000. What is the absolute benefit?

A: 1 fewer case per 1,000 people.

Extra: The same relative reduction means much more when the baseline risk is high.

---

Q: [Ch4 / Third variables] People who carry lighters get more lung cancer. What role does smoking play?

A: It is a confounder: it leads to carrying a lighter and independently raises cancer risk.

Extra: Taking away the lighter would not be expected to change the cancer risk.

---

Q: [Ch4 / Confounder boundary] Exercise lowers blood pressure, which lowers heart attack risk. Why is blood pressure not a confounder of exercise and heart attacks?

A: It is a step on the causal path from exercise to heart attack.

Extra: Adjusting for a mediator can hide part of the effect you are trying to measure.

---

Q: [Ch4 / Adjustment] A study "adjusted for smoking" using only smoker versus non-smoker. Why can confounding by smoking remain?

A: Smokers differ in how much and how long they have smoked, and the yes/no measure misses this.

Extra: Adjustment handles only what was measured, in the detail it was measured.

---

Q: [Ch4 / Direction] A one-time survey finds that people who exercise less have more knee pain. Besides inactivity causing pain, what causal direction must you consider?

A: Knee pain causing people to exercise less.

Extra: A single snapshot does not show which came first.

---

Q: [Ch4 / Who got counted] Members who have stayed at a gym for five years are very fit. Why might this overstate what joining does?

A: Survivorship bias: those who quit are missing from the group.

Extra: If staying is connected to the result, the survivors misrepresent everyone who started.

---

Q: [Ch4 / Who got counted] People who attend screening die less often from many causes. Why is this not proof that screening saves lives?

A: Attenders may already be healthier or more health-conscious than non-attenders.

Extra: This healthy-user effect lets the screening borrow credit for differences that came before it.

---

Q: [Ch4 / Measurement] In a case-control study, parents of ill children report more past exposures than parents of healthy children. What bias should you suspect?

A: Recall bias.

Extra: If one group searches its memory harder, a difference can appear without any difference in exposure.

---

Q: [Ch4 / Sample size] What does a much larger sample improve, and what does it leave untouched in a tilted comparison?

A: It improves precision and leaves the bias in place.

Extra: A huge biased study can give a very narrow interval around the wrong value.

---

Q: [Ch4 / Change over time] Why would patients enrolled on their worst days tend to improve even with a useless treatment?

A: Regression to the mean: an extreme reading partly reflects temporary bad luck that is unlikely to repeat as strongly.

Extra: The more extreme the entry rule, the more of this drift to expect.

---

Q: [Ch4 / Change over time] Symptom scores fall 15 points with treatment and 12 points in a comparable concurrent control group. What is the estimated treatment effect?

A: 3 points of extra improvement.

Extra: The control change estimates what would have happened without the tested treatment.

---

Q: [Ch4 / Placebo] Why can't the whole improvement in a placebo group be called a placebo effect?

A: It also includes natural recovery and regression to the mean.

Extra: Separating out the expectation response needs a comparable untreated group.

---

Q: [Ch4 / Policy evaluation] A city adds cameras at last year's worst junctions, and crashes there fall. What comparison do you ask for?

A: Similarly bad junctions over the same period that got no cameras.

Extra: Sites picked for being extreme are likely to look better next time anyway.

---

Q: [Ch4 / Study designs] Researchers recruit 200 people with a disease and 200 without, then ask about past exposure. Which design is this?

A: Case-control.

Extra: People are sorted by outcome first, whereas a cohort starts from exposure.

---

Q: [Ch4 / Case-control] Why can't a case-control study tell you what proportion of exposed people get the disease?

A: The researcher chooses the ratio of cases to controls, which sets that proportion artificially.

Extra: The odds ratio is used because it does not depend on that chosen ratio.

---

Q: [Ch4 / Odds ratio] An odds ratio is 3 for a disease with a baseline risk of 1 in 10,000. If the link is causal, roughly how many extra cases occur per 10,000 exposed?

A: About 2.

Extra: For rare outcomes the odds ratio approximates the risk ratio, so exposed risk is about 3 in 10,000.

---

Q: [Ch4 / Group data] Countries that eat more of a food have more of a disease. Why might the people eating it not be the ones getting ill?

A: Country totals do not link each person's intake to that person's outcome.

Extra: Inferring the individual pattern from the group pattern is the ecological fallacy.

---

Q: [Ch4 / Randomization] Why can random allocation balance a confounder that nobody has thought of?

A: Chance assigns the groups, so no trait, known or unknown, can steer who goes where.

Extra: The balance holds on average; a single trial, especially a small one, can still be uneven.

---

Q: [Ch4 / Two kinds of random] How does random assignment differ from random sampling?

A: Assignment decides which group a participant joins. Sampling decides who gets into the study from a wider population.

Extra: Randomized volunteers give a fair comparison but may not represent the public.

---

Q: [Ch4 / Trial safeguards] How does allocation concealment differ from blinding?

A: Concealment hides the next assignment before enrolment. Blinding hides the assigned group afterward.

Extra: Concealment prevents steering who gets in; blinding limits unequal care, behavior or judging.

---

Q: [Ch4 / Trial analysis] Why can excluding participants who stopped their assigned treatment create a false benefit?

A: Those who carry on may differ in prognosis from those who stop, so self-selection returns.

Extra: Intention-to-treat keeps the randomized comparison and estimates the effect of being assigned.

---

Q: [Ch4 / Luck vs bias] A large self-selected cohort finds a difference with p < 0.001. What major doubt remains?

A: Whether confounding or other bias, not the exposure, produced the difference.

Extra: A small p-value makes luck alone a poor explanation but does not show causation.

---

Q: [Ch4 / Appraising a claim] App users who choose to log meals daily lose more weight than occasional loggers. What design would best test whether daily logging causes the loss?

A: A trial randomly assigning people to daily or occasional logging, analyzed as assigned.

Extra: Randomizing removes the motivation gap that self-chosen logging builds into the groups.
