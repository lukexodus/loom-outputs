---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch06]
status: draft
---

Q: [Fat Tails / Bell Formation] When a result adds many small independent pushes, why do most results land near the middle?
A: Many more combinations of pushes produce a middle total than an edge total.
Extra: An edge result needs nearly all pushes to agree, and few combinations do that.

---

Q: [Fat Tails / Bell Recipe] A project's delay is mostly set by one large supplier problem plus hundreds of tiny slips. Which bell condition is broken?
A: "Small": one push is large enough to dominate the total.
Extra: A large number of pushes does not help if one of them outweighs the rest.

---

Q: [Fat Tails / Bell Recipe] Will collecting many more records of a skewed or fat-tailed quantity eventually turn its distribution into a bell?
A: No. More records reveal the underlying shape more clearly.
Extra: A bell comes from how each result is built, not from how many results you observe.

---

Q: [Fat Tails / Middle vs Extremes] A histogram fits a bell closely around its centre. What does this establish about the far tail?
A: Very little. The extremes need separate evidence or a justified mechanism.
Extra: Common-cause branches can be rare enough to leave the middle looking normal while controlling the tail.

---

Q: [Sigma Claims / SD vs Bell Rule] You can compute a standard deviation for a list of claims. What more do you need before using the 68–95–99.7 rule?
A: Grounds that the distribution is approximately bell-shaped.
Extra: A standard deviation measures spread; it does not supply a shape or tail probabilities.

---

Q: [Sigma Claims / Spread Error] A danger line is 100 units above the mean of a bell. If $\sigma$ is really 25 rather than the estimated 20, what happens to the chance of crossing it?
A: The distance falls from $5\sigma$ to $4\sigma$, and the one-sided chance rises about 110 times.
Extra: Far out in a bell, a modest error in spread causes a very large error in probability.

---

Q: [Sigma Claims / Repeated Exposure] A loss has an independent 1-in-10,000 chance each day. Why is it not negligible over 10 years (3,650 days)?
A: $1-(0.9999)^{3650}$ is about 31%.
Extra: A small chance per exposure compounds across many exposures; the figure depends on independence.

---

Q: [Sigma Claims / Missing Branch] Normal days cross a limit with a one-in-a-billion chance. A crisis state occurs on 0.1% of days and crosses it half the time. What is the overall daily chance?
A: About 0.05%, or 1 in 2,000, almost all from the crisis branch.
Extra: Precise modelling of normal days cannot repair a missing branch that carries most of the extreme risk.

---

Q: [Power Laws / Doubling Rule] Above $1M, each doubling of claim size is 4 times rarer. If 80 claims a year exceed $1M, how many are expected to exceed $4M?
A: 5 per year, because two doublings give $80 / 4^2$.
Extra: The rule applies only above the starting size where the power law holds.

---

Q: [Power Laws / Buffer Sizing] Claim sizes follow a power law in which twice as large is $k$ times rarer. What does doubling a buffer buy, within that range?
A: It divides the chance that a claim exceeds the buffer by $k$, and no more.
Extra: Each further doubling costs twice as much in size but buys the same factor of protection.

---

Q: [Fat Tails vs Bell] How does the effect of repeatedly doubling a distance from zero differ between a zero-centred bell and a power-law tail?
A: In a bell each doubling becomes drastically rarer; in a power law each costs the same factor.
Extra: This is why a case twice the recorded maximum can be remote under one shape and plausible under the other.

---

Q: [Fat Tails / Dominance vs Proof] A raffle pays one prize vastly larger than every other payout, but the prize is capped. Why is this not evidence of a fat tail?
A: A fat tail concerns how chances thin as sizes grow, and nothing can exceed the fixed cap.
Extra: One dominant case is a warning to inspect the shape, not a proof of it.

---

Q: [Running Average / One New Draw] The average of 99 losses is 10. The 100th loss is 1,010. What is the new average?
A: 20, because the average moves by $(1010-10)/100$.
Extra: One rare large case can double an average built from many calm draws.

---

Q: [Running Average / Missing Extreme] Losses have a finite mean driven partly by rare huge cases. If none has occurred in the record, which way is the running average likely to err?
A: It reads too low.
Extra: If a rare huge case had appeared early instead, the average could read too high for a long time.

---

Q: [Running Average / Slow vs Failed Convergence] What separates a slowly converging average from one that fails to converge because the mean is infinite?
A: Slow convergence has a finite target; with an infinite mean there is no finite target to reach.
Extra: A short record can look similar in both cases, so a flat stretch of the line proves neither.

---

Q: [Running Average / Calm Evidence] Two risk models both predict that almost every year is calm but disagree about rare disasters. How much does a calm decade help choose between them?
A: Very little, because both models expected to see it.
Extra: Evidence separates claims only to the extent that they assign it different probabilities.

---

Q: [Tail Mechanisms / Correlated Failure] Two backups each fail with a 1% annual chance. A shared power fault knocks out both with a 0.5% annual chance. Why is "0.01% both fail" badly wrong?
A: The shared fault alone puts the joint chance at 0.5% or more, at least 50 times higher.
Extra: Individual failure rates do not determine the joint failure rate.

---

Q: [Tail Mechanisms / Cascade vs Common Cause] How does a cascade differ from a common-cause failure?
A: In a cascade one failure raises the chance of the next; a common cause strikes several parts through a shared source.
Extra: Cascades call for spare capacity or isolation; common causes call for removing or separating shared dependencies.

---

Q: [Tail Mechanisms / Load Shifting] One of five nearly full servers fails and its traffic moves to the other four. Why is independent-failure arithmetic no longer safe?
A: The first failure raises each survivor's load and so its chance of failing.
Extra: A cascade can continue for as long as shifted load pushes survivors past their limits.

---

Q: [Tail Mechanisms / Feedback] Why does it matter whether a feedback loop reinforces or dampens a disturbance?
A: Reinforcing feedback enlarges it and can fatten the tail; dampening feedback pushes against it.
Extra: The presence of a loop alone does not tell you which way extremes will move.

---

Q: [Multiplicative Growth / Mean vs Typical] All your wealth either gains 50% or loses 40% with equal chance each round. Why can you expect to fall behind although the expected value rises 5% per round?
A: A typical win–loss pair multiplies wealth by $1.5 \times 0.6 = 0.9$.
Extra: A few very large winning paths raise the average above what most players experience.

---

Q: [Tail Summaries / Return Period] A "1-in-100-year" flood happened last year. Under independent years and an unchanged risk, what is this year's chance?
A: Still 1%.
Extra: A return period is an average spacing, not a countdown.

---

Q: [Tail Summaries / Return Period] What is the chance of at least one "1-in-100-year" flood during a 30-year loan, assuming independent years and unchanged risk?
A: $1-0.99^{30}$, about 26%.
Extra: Name the period first, convert to a per-period probability, then combine the exposures.

---

Q: [Tail Summaries / Linked Sites] Fifty sites each have a 1% annual flood chance. If they always flood together rather than independently, what happens to "at least one" and "all at once"?
A: "At least one" falls from about 39% to 1%, while "all at once" rises from practically zero to 1%.
Extra: Linkage leaves the expected number of floods unchanged but concentrates them into the same years.

---

Q: [Tail Summaries / Percentile vs Tail Average] Two portfolios have the same 99th-percentile loss. What can a tail average reveal that the percentile cannot?
A: How large losses are, on average, once that percentile is exceeded.
Extra: A percentile marks where the tail starts, not how far it extends.

---

Q: [Tail Summaries / Ruin Limit] A report gives a portfolio's average loss beyond the 99th percentile. Why should you still ask for the chance of crossing the ruin limit?
A: An average does not say how often losses are large enough to ruin you.
Extra: Different tails can share an average and have very different chances of passing the limit.

---

Q: [Tail Summaries / Thin Evidence] A 99% tail average is calculated from 1,000 independent observations. Why might it be unstable?
A: It rests on only about 10 cases, and one of them may dominate.
Extra: The size of the whole dataset overstates how much evidence describes the tail.

---

Q: [Extreme Events / Expected Value vs Survival] Why can a bet with a favourable expected value still be unacceptable to take repeatedly?
A: One path can hit ruin before the favourable average does that decision-maker any good.
Extra: Averaging across many players is different from surviving a sequence of bets yourself.

---

Q: [Extreme Events / Model Confidence] A model says a loss limit holds 99% of the time and its arithmetic checks out. Why is this not enough to trust the 99%?
A: The assumed shape, spread, independence and included branches may be wrong.
Extra: Correct calculation verifies the result of the assumptions, not the assumptions themselves.
