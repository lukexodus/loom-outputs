---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch04]
status: draft
---

Q: [Base Rates / Positive test] A condition is rare in the tested group. Why can an accurate-sounding test still produce mostly false positives?
A: The unaffected group is so much larger that even a small false-alarm rate can yield more flags than the real cases do.
Extra: This depends on how the base rate compares with the error rates, so rarity alone doesn't settle it.

---

Q: [Base Rates / Detection vs false alarm] Detection rate and false-alarm rate are each a "share flagged". What separates them?
A: The denominator. Detection rate is measured among real cases, false-alarm rate among non-cases.
Extra: Both condition on the truth, so neither alone says how trustworthy a flag is.

---

Q: [Base Rates / Detection vs trustworthiness] A test catches 90% of real cases. What different question must you answer to interpret one positive result?
A: Of everyone flagged, what share really has the condition?
Extra: This reverses the condition from "flagged, given real" to "real, given flagged".

---

Q: [Base Rates / Overall accuracy] A condition affects 1% of a group. Why is 99% overall accuracy no proof that a test is useful?
A: A test that flags nobody also scores 99%.
Extra: The many correct negatives can hide a total failure to detect cases.

---

Q: [Base Rates / Frequency tree] In a tree of 1,000 people, what should the first split be, the true condition or the test result?
A: The true condition.
Extra: The base rate sizes those two branches, and the detection and false-alarm rates then apply within them.

---

Q: [Base Rates / Frequency tree] 1,000 people, 1% base rate, 90% detection, 9% false alarms. What share of positives are real?
A: About 9% (9 real out of roughly 98 positives).
Extra: The 990 unaffected people produce about 89 false alarms.

---

Q: [Base Rates / Transfer] A test has 90% detection and 9% false alarms. You move it from a group with a 1% base rate to one with 10%. What happens to the share of positives that are real, and why?
A: It rises from about 9% to about 53%, because real cases become more numerous and non-cases fewer.
Extra: A test's trustworthiness when positive isn't portable across groups, even if its two error rates stay fixed.

---

Q: [Base Rates / Crowd size] Why does testing ten times as many people from the same group leave the share of real positives unchanged?
A: True and false positives both grow tenfold, so their ratio stays put.
Extra: Testing a group with a different base rate is another matter and does change the share.

---

Q: [Base Rates / Frequency tree] A friend finds the false positives by applying the false-alarm rate to all 1,000 people. What is wrong?
A: The rate applies only to the people who don't have the condition.
Extra: People who have it and test positive are true positives.

---

Q: [Base Rates / Transfer] A fraud filter is advertised as "98% accurate", and fraud is rare. Besides the base rate, what do you ask for?
A: The detection rate and the false-alarm rate, stated separately.
Extra: A single accuracy figure blends two kinds of error in proportions set by the case mix.

---

Q: [Base Rates / Prosecutor's fallacy] How does $P(\text{match}\mid\text{innocent})$ differ from $P(\text{innocent}\mid\text{match})$?
A: The first is the share of innocent people who match. The second is the share of matching people who are innocent.
Extra: They count the same innocent matches but divide by different groups.

---

Q: [Base Rates / Coincidental matches] A one-in-a-million profile is searched against 10 million innocent people plus the true source, who matches. With no other evidence, what is the chance a given match is innocent?
A: About 10 in 11, or 91%.
Extra: About 10 coincidental matches are expected alongside the 1 true match.

---

Q: [Base Rates / Search size] Why does trawling a larger database weaken what a lone "match" tells you, before other evidence?
A: More innocent people searched means more chances for a coincidental match.
Extra: This assumes the wider search isn't also much more likely to contain the true source.

---

Q: [Base Rates / Independent evidence] Why can the same DNA match be far more persuasive for a suspect already identified by independent evidence?
A: That evidence narrows the plausible group, leaving far fewer innocent people who could match by chance.
Extra: The evidence must be independent of the match, or it gets counted twice.

---

Q: [Base Rates / Strength vs proof] A match alone leaves innocence quite possible. Does that make the match weak evidence?
A: No. It can raise the odds enormously while still falling short of proof.
Extra: Where you end up depends on both the strength of the evidence and where you started.

---

Q: [Base Rates / Relative vs absolute] "Doubles your risk" is reported for two outcomes with baselines of 2 and 200 per 1,000. Why do the stakes differ?
A: The added cases are 2 per 1,000 in one and 200 per 1,000 in the other.
Extra: The same relative change produces a larger absolute gap on a larger baseline.

---

Q: [Base Rates / NNH] An exposure causally doubles risk from 2 to 4 per 1,000. What is the number needed to harm?
A: 500 (1,000 ÷ 2).
Extra: It holds for the population, outcome and time span behind those risks.

---

Q: [Base Rates / Missing baseline] A headline says a food "doubles your risk" and gives nothing else. What is your first reply?
A: "Doubles from what?"
Extra: A ratio alone can't tell you how many extra cases there are.

---

Q: [Base Rates / Causal support] You have a baseline and a risk among the exposed from observational data. Why isn't dividing 1,000 by the gap enough to claim a number needed to harm?
A: The gap may reflect confounding rather than the effect of the exposure.
Extra: NNH reads as "exposures per extra harm", which is a causal claim.

---

Q: [Base Rates / Trial caveat] Treatment was assigned by coin flip. How can dropout still spoil the comparison behind an NNT?
A: If who leaves depends on the treatment and on their likely outcome, the remaining groups are no longer comparable.
Extra: Randomisation balances groups at assignment, not necessarily at analysis.

---

Q: [Base Rates / Natural experiment] An outside event decided who was exposed. What must be true of the two groups for the gap to count as causal?
A: Their outcomes would have matched had the exposure not differed.
Extra: Even then, the effect may not carry over to people unlike those the event affected.

---

Q: [Base Rates / Regression caveat] Why can adding a mediator to a regression mislead you about an exposure's total effect?
A: Holding it fixed blocks the part of the effect that travels through it.
Extra: Unmeasured confounders are a separate problem that this adjustment doesn't solve.
