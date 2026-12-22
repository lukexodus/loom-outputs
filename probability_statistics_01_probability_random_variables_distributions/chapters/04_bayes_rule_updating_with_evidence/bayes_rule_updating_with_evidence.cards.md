---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch04]
status: draft
---

Q: [Ch04 Bayes' Rule / Reference whole] In a condition test, how do the reference groups of $P(+\mid D)$ and $P(D\mid +)$ differ?
A: $P(+\mid D)$ is a share of people **with** the condition. $P(D\mid +)$ is a share of people who **tested positive**.
Extra: The group after the bar is the denominator, so reversing the condition changes the whole you divide by.

---

Q: [Ch04 Bayes' Rule / Base rates] Why can a test with 99% sensitivity and a 1% false-positive rate give only a 9% posterior at a 0.1% prior?
A: The unaffected group is so large that its 1% false positives far outnumber the real positives.
Extra: Per 100,000 people there are 99 true positives and 999 false positives.

---

Q: [Ch04 Bayes' Rule / Natural frequencies] Prior 2%, sensitivity 90%, false-positive rate 5%. About what share of positives have the condition?
A: About 27% $(180/670)$.
Extra: Per 10,000 people, 200 have it (180 positives) and 9,800 do not (490 positives).

---

Q: [Ch04 Bayes' Rule / Prior shift] The same test is moved to a group where the condition is more common. Why does the posterior after a positive rise?
A: There are more real positives and fewer false positives.
Extra: This holds with sensitivity and false-positive rate unchanged, and a nonzero false-positive rate.

---

Q: [Ch04 Bayes' Rule / False positives] With prior and sensitivity fixed, what does a higher false-positive rate do to the posterior, and why?
A: It lowers it, because false positives make up more of the positive group.
Extra: The number of real positives does not change.

---

Q: [Ch04 Bayes' Rule / Sensitivity] With prior and false-positive rate fixed, why does higher sensitivity raise the posterior?
A: It adds real positives while leaving the number of false positives unchanged.
Extra: This assumes a prior strictly between 0 and 1 and a nonzero false-positive rate.

---

Q: [Ch04 Bayes' Rule / Flag everyone] A test flags every person, and the prior is 1%. What is the posterior after a positive?
A: 1%, the same as the prior.
Extra: Sensitivity and false-positive rate are both 100%, so a positive does not separate the two groups.

---

Q: [Ch04 Bayes' Rule / Decision trigger] A filter knows how often a word appears in spam and in non-spam. What extra quantity does it need to find $P(\text{spam}\mid\text{word})$?
A: The prior share of mail that is spam, $P(\text{spam})$.
Extra: The likelihoods say how readily each class produces the word, not how common each class is.

---

Q: [Ch04 Bayes' Rule / Spam update] 20% of mail is spam. A word appears in 60% of spam and 5% of non-spam. What is $P(\text{spam}\mid\text{word})$?
A: 75%.
Extra: $0.12/(0.12+0.04)$, where the denominator counts both routes to seeing the word.

---

Q: [Ch04 Bayes' Rule / Largest likelihood] Machines A, B and C make 60%, 30% and 10% of parts, with defect rates 2%, 3% and 5%. Which most likely made a defective part?
A: A, with probability $6/13$ (about 46%).
Extra: A's high share outweighs its low defect rate: the prior-times-likelihood products are 0.012, 0.009 and 0.005.

---

Q: [Ch04 Bayes' Rule / Rise or fall] For $0<P(H)<1$, what comparison tells you that evidence $E$ raises the probability of $H$?
A: $P(E\mid H)>P(E)$.
Extra: If $P(E\mid H)<P(E)$, the probability of $H$ falls; if they are equal, it stays the same.

---

Q: [Ch04 Bayes' Rule / Likelihoods vs posteriors] Across a complete set of non-overlapping hypotheses, why must posteriors total 1 but likelihoods need not?
A: Posteriors split one evidence case among hypotheses. Each likelihood is conditioned on a different hypothesis.
Extra: Likelihoods of 0.9, 0.8 and 0.7 for the same evidence are perfectly valid.

---

Q: [Ch04 Bayes' Rule / Missing hypothesis] Your posteriors total 1. Why does this not show that your hypothesis list is complete?
A: Dividing by the sum of the listed products forces a total of 1, even if a cause is missing.
Extra: Check completeness before calculating, since the final total cannot detect an omission.

---

Q: [Ch04 Monty Hall / Knowing host] You pick door 1. The host knows the car's location, always opens an unpicked goat door and chooses randomly between two. He opens door 3. Why is door 2 now favored over door 1?
A: Opening door 3 is certain if the car is at 2, but has probability $1/2$ if it is at 1.
Extra: With equal priors, the 1 to $1/2$ likelihoods give door 2 a probability of $2/3$ and door 1 a probability of $1/3$.

---

Q: [Ch04 Monty Hall / Random host] You pick door 1. A host who does not know the car's location randomly opens door 2 or 3. He opens 3 and shows a goat. What is $P(\text{car at }2)$?
A: $1/2$.
Extra: A goat at door 3 is equally readily produced with the car at 1 or at 2, unlike under a knowing host.

---

Q: [Ch04 Monty Hall / Host preference] You pick door 1. A knowing host opens an unpicked goat door and always chooses door 3 when both are goats. He opens 3. What is $P(\text{car at }2)$?
A: $1/2$.
Extra: He opens door 3 with certainty whether the car is at 1 or at 2, so their equal priors stay balanced.

---

Q: [Ch04 Monty Hall / Reversed condition] A host must open door 3 if the car is at door 2. Why does seeing door 3 open not prove the car is at 2?
A: He may also open door 3 when the car is elsewhere.
Extra: $P(\text{opens }3\mid\text{car at }2)=1$ does not imply $P(\text{car at }2\mid\text{opens }3)=1$.

---

Q: [Ch04 Monty Hall / Missing protocol] You are told only that a host opened a goat door. Why is there no single posterior for switching?
A: Without the host's rule, the likelihoods of that opening are not determined.
Extra: The same visible reveal can come from rules that lead to different posteriors.

---

Q: [Ch04 Bayes' Rule / Two meanings of sensitivity] How does a test's sensitivity differ from a sensitivity check on a Bayes calculation?
A: Test sensitivity is $P(+\mid D)$. A sensitivity check changes an assumption and recomputes the answer.
Extra: Varying the prior or host rule shows how strongly the conclusion depends on it.
