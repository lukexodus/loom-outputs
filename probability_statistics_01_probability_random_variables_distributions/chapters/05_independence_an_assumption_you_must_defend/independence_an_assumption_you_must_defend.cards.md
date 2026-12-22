---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch05]
status: draft
---

Q: [Ch5 · Independence / Meaning] In terms of filtering, what does it mean for $A$ to be independent of $B$?

A: Restricting to $B$ leaves the share of $A$ unchanged: $P(A \mid B) = P(A)$.

Extra: This conditional form requires $P(B) > 0$.

---

Q: [Ch5 · Independence / Why the product test works] Why does "$B$ doesn't change $A$'s share" imply $P(A \text{ and } B) = P(A)P(B)$?

A: The overlap is $P(B) \times P(A \mid B)$, and independence replaces $P(A \mid B)$ with $P(A)$.

Extra: Without independence, keep the conditional factor $P(A \mid B)$.

---

Q: [Ch5 · Independence / Product test] $P(A)=0.4$, $P(B)=0.5$, $P(A \text{ and } B)=0.2$. Are $A$ and $B$ independent?

A: Yes, because $0.4 \times 0.5 = 0.2$.

Extra: The verdict comes from the numbers in the model, not from what the events are called.

---

Q: [Ch5 · Independence vs Exclusivity] $A$ and $B$ are mutually exclusive, with $P(A)=0.3$ and $P(B)=0.2$. What is $P(A \mid B)$, and what does that show?

A: It is $0$, not $0.3$, so the events are dependent.

Extra: Learning that $B$ happened rules out $A$, which is strong information about $A$.

---

Q: [Ch5 · Independence vs Exclusivity / Boundary] When can two mutually exclusive events also be independent?

A: Only when at least one of them has probability $0$.

Extra: Then both $P(A \text{ and } B)$ and $P(A)P(B)$ equal $0$.

---

Q: [Ch5 · Independence / Depends on the model] On a fair die, "even" and "1 or 2" are independent. Does this stay true if 6 gets probability $0.5$ and each other face $0.1$?

A: No. The overlap is $0.1$, but the product is $0.7 \times 0.2 = 0.14$.

Extra: Independence belongs to the events together with their probability weights.

---

Q: [Ch5 · Independence / Simulation evidence] A simulation gives $P(A \text{ and } B) \approx 0.061$ and $P(A)P(B) \approx 0.060$. What can you conclude?

A: The data are compatible with independence, but do not prove it.

Extra: Finite samples wobble, so judge the gap against the sample size.

---

Q: [Ch5 · Independence / Simulation assumptions] Your code draws two failures with separate random calls, and the output shows them as independent. Why is this no evidence about the real components?

A: The code assumed independence, so the output only reflects that assumption.

Extra: Evidence about real dependence has to come from the real system or a defended model of it.

---

Q: [Ch5 · At least one / Strategy] Why compute "at least one" through "none"?

A: "None" is a single pattern, while "at least one" covers many overlapping ways.

Extra: The two are complements, so their probabilities add to $1$.

---

Q: [Ch5 · At least one / Why not $np$] Why is $n \times p$ wrong for "at least one" in independent trials?

A: It counts outcomes with several occurrences more than once.

Extra: With $n=15$ and $p=0.1$ it gives $1.5$, which cannot be a probability.

---

Q: [Ch5 · At least one vs Not all] Three independent trials each have event probability $0.2$. How do "at least one event" and "not all are events" differ numerically?

A: At least one is $1-0.8^3 = 0.488$, while not all is $1-0.2^3 = 0.992$.

Extra: Take the complement of the right pattern: "none" versus "all".

---

Q: [Ch5 · At least one / Unequal rates] Two independent parts fail with probabilities $0.1$ and $0.2$. What is $P(\text{at least one fails})$?

A: $1 - (0.9)(0.8) = 0.28$.

Extra: Unequal rates rule out a single power, but independence still allows multiplying.

---

Q: [Ch5 · Sequences / Exact vs any order] With $p=0.1$ per independent trial, what is $P(\text{exactly one failure in 3 trials})$?

A: $3 \times 0.1 \times 0.9^2 = 0.243$.

Extra: One exact order has probability $0.081$, and there are three qualifying orders.

---

Q: [Ch5 · Sequences / Patterns] For five fair flips, why is HHHHH exactly as likely as HTTHT?

A: Each specifies one outcome per position, so each has probability $(1/2)^5$.

Extra: "Five heads" is rarer than "two heads in any order" because fewer sequences qualify.

---

Q: [Ch5 · Dependence / Same rates, different answer] Two parts each fail with probability $0.1$. Why is that not enough to find $P(\text{at least one fails})$?

A: It also depends on how often they fail together.

Extra: The answer is $0.19$ if independent but only $0.1$ if they always fail together.

---

Q: [Ch5 · Shared causes / Mechanism] Two parts are independent once temperature is known. Why can A's failure still raise the chance of B's failure when temperature is unknown?

A: A's failure makes high temperature more likely, which makes B's failure more likely.

Extra: This assumes high temperature raises both failure chances.

---

Q: [Ch5 · Shared causes / Conditional vs overall] What is the difference between "independent given $C$" and "independent overall"?

A: The first applies the product rule within a known condition, the second across all conditions pooled.

Extra: Neither one automatically implies the other.

---

Q: [Ch5 · Shared causes / Calculation] Hot days occur with probability $0.1$. Each part fails with probability $0.5$ if hot and $0.01$ otherwise, independently given temperature. What is $P(\text{both fail})$?

A: $0.1(0.5^2) + 0.9(0.01^2) = 0.02509$.

Extra: Multiply inside each condition first, then average by the condition's share.

---

Q: [Ch5 · Shared causes / Redundancy trap] Each part's overall failure rate is $0.059$, but $P(\text{both fail}) = 0.02509$. Why is $0.059^2$ a dangerous estimate?

A: It is about $0.0035$, roughly seven times too small, because it ignores the shared cause.

Extra: Redundancy helps less when the backup can fail for the same reason.

---

Q: [Ch5 · Shared causes / Defending independence] Two backup servers share a power supply, and you have conditioned on the power state. What must you still check before multiplying?

A: Whether anything else links their failures, such as shared firmware or cooling.

Extra: Conditioning on one common cause does not remove the others.

---

Q: [Ch5 · Updating / Sequential logic] When a second piece of evidence arrives on the same question, what serves as the starting probability?

A: The posterior from the first piece of evidence.

Extra: The second likelihoods must be conditional on the first result if the two are linked.

---

Q: [Ch5 · Updating / Chaining] Prior odds are $1:99$. Two results, independent given the truth, have likelihood ratios $9$ and $11$. What is the posterior probability?

A: Odds are $99:99 = 1:1$, so the probability is $0.5$.

Extra: Ratios multiply only if the results stay independent both when the hypothesis is true and when it is false.

---

Q: [Ch5 · Updating / Odds vs probability] Posterior odds are $8:11$. What is the posterior probability?

A: $8/19$.

Extra: Odds compare for with against, while probability compares for with the total.

---

Q: [Ch5 · Updating / Ratio vs posterior] A result has likelihood ratio $20$, and prior odds are $1:1000$. Is the hypothesis now likely?

A: No. Posterior odds are $1:50$, a probability of $1/51$.

Extra: The ratio measures how far the evidence moves the odds, not where they end up.

---

Q: [Ch5 · Updating / Direction of conditioning] How do $P(E \mid H)$ and $P(H \mid E)$ differ in a test setting?

A: The first is how often $H$ cases produce the result, the second how often cases with that result are $H$.

Extra: Moving from one to the other requires the prior and the rate of $E$ when $H$ is false.

---

Q: [Ch5 · Updating / Repeated evidence] Why might rerunning a contaminated tube add almost no evidence?

A: The same contamination can produce the second result, whatever the truth is.

Extra: If the rerun is certain to match in both cases, its likelihood ratio is $1$.

---

Q: [Ch5 · Updating / Linked results] After a first positive, a second is positive with probability $0.99$ if the condition is present and $0.90$ if absent. What ratio should the second result get?

A: $0.99 / 0.90 = 1.1$.

Extra: Use the second result's rates given the first, not its rates as a standalone test.

---

Q: [Ch5 · Updating / Consistency check] A count table and an odds calculation give different posteriors for the same problem. What does this tell you?

A: There is an arithmetic error, or the two used different assumptions.

Extra: Check the prior, the rates, and whether both treated the results' dependence the same way.
