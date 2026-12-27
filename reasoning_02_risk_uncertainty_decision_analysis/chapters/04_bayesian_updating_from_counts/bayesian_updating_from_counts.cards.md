---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch04]
status: draft
---

Q: [Counts / Base rate] A detector's detection and false-alarm rates stay the same, but the problem it screens for becomes rarer. Why is each alarm now less likely to be real?
A: There are fewer real problems to catch and more non-problems to trigger false alarms, so real alarms make up a smaller share.
Extra: The detector hasn't changed; the mix of cases feeding it has.

---

Q: [Counts / Transfer] A problem affects 1% of cases. A check flags 90% of problems and 5% of non-problems. About what share of alarms are real?
A: About 15%. Out of 10,000 cases, there are 90 real alarms and 495 false ones, so $90/585$.
Extra: Apply each rate only to its own group, then divide real alarms by all alarms.

---

Q: [Counts / Reversing the condition] "Share of frauds that get flagged" vs "share of flags that are fraud": what differs in the calculation?
A: The denominator. The first divides flagged frauds by all frauds; the second divides them by all flags.
Extra: The first is $P(\text{flag} \mid \text{fraud})$, the second $P(\text{fraud} \mid \text{flag})$.

---

Q: [Counts / Reference class] An analyst screens transfers already picked out as suspicious, but uses the fraud rate for all transfers as the base rate. What is wrong?
A: The base rate describes a different pile. It must come from transfers that were picked out the same way.
Extra: If pre-selection raised the fraud share, the answer is too low; detection and false-alarm rates may differ in that pile too.

---

Q: [Counts / Decision] An alarm is only 15% likely to be real. Checking costs 100 and prevents a loss of 5,000 if it is real. Should you check?
A: Yes. The break-even probability is $100/5000 = 2\%$, and 15% is above it.
Extra: "Probably false" and "worth ignoring" are different claims. This assumes the check fully prevents the loss.

---

Q: [Bayes' Rule / Derivation] What single fact links $P(H \mid E)$ to $P(E \mid H)$ and lets you derive Bayes' rule?
A: Both can be used to count the same overlap: $P(H \mid E)\,P(E) = P(E \mid H)\,P(H)$.
Extra: Divide by $P(E)$, which must be above zero.

---

Q: [Bayes' Rule / Memo test] "80% of failed projects missed an early milestone." Your project missed one. Why is its failure chance not necessarily 80%?
A: The figure is $P(\text{miss} \mid \text{failure})$; you need $P(\text{failure} \mid \text{miss})$.
Extra: Getting there also requires how common failure is and how often successful projects miss the milestone.

---

Q: [Bayes' Rule / Priors of 0] Why can no possible evidence raise a prior of exactly 0?
A: The numerator $P(E \mid H)\,P(H)$ is zero, so the posterior is zero.
Extra: A prior of exactly 1 is likewise stuck, so reserve 0 and 1 for what you would never revise.

---

Q: [Odds / Updating] Prior probability is 20%. A warning appears in 80% of true cases and 40% of false ones. What is the posterior?
A: About 33%. Prior odds 1:4, times an LR of 2, gives odds of 1:2.
Extra: Odds $o$ convert to probability as $o/(1+o)$.

---

Q: [Likelihood Ratio / Detection vs strength] A trait appears in 95% of successful firms and 95% of failed ones. What does seeing it tell you about success?
A: Nothing. The LR is 1, so the odds do not move.
Extra: A high detection rate alone says nothing about strength of evidence.

---

Q: [Likelihood Ratio / "Consistent with"] An observation is expected 30% of the time if a theory is true and 60% if it is false. It fits the theory, so does it support it?
A: No. The LR is 0.5, so it halves the odds on the theory.
Extra: Ask how often you would see it if the theory were false.

---

Q: [Likelihood Ratio / Auditing a forecast] A forecaster moves from 10% to 50% on one news item. How strong must that item be to justify the move?
A: LR of 9: the news must be nine times as expected if the claim is true as if it is false.
Extra: The odds went from 1:9 to 1:1.

---

Q: [Odds / Tiny prior] A claim has a prior of 1 in 10,000 and receives evidence with an LR of 100. Is it now likely?
A: No. It is about 1% likely.
Extra: Strong evidence multiplies the odds but may start from very little; a large enough loss can still justify action.

---

Q: [Evidence Chains / Echoes] Why should a report copied from one you have already counted leave your belief unchanged?
A: It rules out no additional cases beyond the original, so $LR_{2\mid 1} = 1$.
Extra: Counting it again raises confidence without raising accuracy.

---

Q: [Evidence Chains / Decision flip] Prior odds are 1:9 and you act only above 40%. Two reports each have an LR of 3 on their own, but the second merely copies the first. Should you act?
A: No. The odds are 1:3, or 25%.
Extra: Wrongly treating them as independent gives 1:1, or 50%, and flips the decision.

---

Q: [Evidence Chains / Agreement vs copying] Two reports agree closely. Why is that not enough to discard one as a copy?
A: Separate, honest observations of a real thing also agree.
Extra: Settle it by tracing who actually looked, and at what; different authors alone don't establish independence.

---

Q: [Short Record / Mechanism] Why does a run of clean trials shift belief toward lower failure rates?
A: Higher rates make a clean run less likely, $(1-r)^n$, so they lose more weight.
Extra: This assumes one shared failure rate and trials that don't affect one another.

---

Q: [Short Record / Transfer] A system passes 20 independent trials without failure. Does this effectively rule out a 10% failure rate?
A: No. A system with that rate would pass all 20 about 12% of the time, since $0.9^{20} \approx 0.12$.
Extra: "We have seen no failures" is much weaker than "it does not fail."

---

Q: [Short Record / Prediction] The only candidate failure rates are 0% and 10%, equally likely at the start. After 10 clean trials, what is the chance the next trial fails?
A: About 2.6%. The weight on 10% falls to about 26%, and $0.26 \times 10\% \approx 2.6\%$.
Extra: Average over the candidates by posterior weight instead of picking the most likely rate.

---

Q: [Short Record / Grid boundary] The true failure rate is not on your grid of candidates. Can enough data move belief onto it?
A: No. A rate left off the grid gets no weight, however much evidence arrives.
Extra: The grid is a modelling assumption that can change both the posterior and the decision.

---

Q: [Short Record / Reporting] After a clean record, why is "probability the failure rate is exactly 0%" a fragile figure to report?
A: It depends strongly on how much prior weight and which nearby rates the grid includes.
Extra: Report the weight above a meaningful limit and the chance the next trial fails.

---

Q: [Short Record / Test conditions] A component passed 500 bench tests at room temperature but will run in extreme heat. Why can't you carry the posterior across?
A: The record informs the failure rate under test conditions, which may differ from the rate in heat.
Extra: More trials under the wrong conditions don't close that gap.

<!-- Check: the source line "Odds means probability ." arrived with its math missing; it is restored here as p = o/(1+o). -->
