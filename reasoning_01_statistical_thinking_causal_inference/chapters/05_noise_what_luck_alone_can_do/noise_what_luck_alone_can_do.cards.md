---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Estimate vs true value] A random sample of 200 students shows 62% commute. What is the 62%, relative to the whole student body?

A: An estimate of the true value, not the true value itself.

Extra: A different draw from the same students could give a different number.

---

Q: [Ch5 / Sampling variability] Two random samples from an unchanged population give 46% and 53%. Why is this not evidence that the population changed?

A: Different cases were drawn, so luck alone can move the estimate.

Extra: The source can stay fixed while the sample results vary.

---

Q: [Ch5 / Deal-again test] A class using a new study method averages 3 points higher than another class. What should you ask about luck before crediting the method?

A: If nothing had changed and we dealt again, could we see a gap like this?

Extra: Even a gap too large for luck may still come from confounding, selection, or reverse causation.

---

Q: [Ch5 / Noise vs confounding] Both luck and a confounder can create a gap between groups. How do they tend to differ when the same study design is repeated?

A: A luck gap varies in size and direction; a confounder's gap tends to return in the same direction.

Extra: This assumes the confounder stays linked to both group membership and outcome.

---

Q: [Ch5 / Reverse causation] Districts with more police patrols record more crime. Besides luck and a shared cause, what causal explanation must you check before saying patrols create crime?

A: Reverse causation: high crime may be why more patrols were sent.

Extra: An association alone does not show which way the influence runs.

---

Q: [Ch5 / Square-root noise] In a fair coin-step walk, why does the typical heads-minus-tails gap grow like $\sqrt{n}$ instead of $n$?

A: Each flip adds 1, on average, to the squared gap, so the typical gap is the square root of $n$.

Extra: A new step is equally likely to widen or narrow an existing gap, so steps partly cancel.

---

Q: [Ch5 / Count gap vs share] You go from 100 to 10,000 fair flips. How can the typical heads-minus-tails gap grow while the results look less noisy?

A: The gap grows about 10 times, but the flips grow 100 times, so the gap as a fraction of flips shrinks.

Extra: The typical gap moves from about 10 in 100 to about 100 in 10,000.

---

Q: [Ch5 / No compensation] A fair coin is 10 heads ahead. Why can its share of heads approach one half without extra tails being "due"?

A: The existing lead becomes a smaller fraction of a growing total.

Extra: Independent flips do not remember or repay earlier results.

---

Q: [Ch5 / Margin scaling] A random poll of 100 has a rough luck margin of 10 points. About what sample size gives a 5-point margin?

A: About 400.

Extra: Since the margin follows $1/\sqrt{n}$, halving it takes four times the sample.

---

Q: [Ch5 / Margin boundary] A voluntary web poll gets 50,000 responses. Why can't $1/\sqrt{n}$ certify that its result is within half a point of the truth?

A: The rule covers luck in random, independent draws, not self-selection bias.

Extra: Many responses can give a stable estimate of the wrong population.

---

Q: [Ch5 / Small-group extremes] Schools share the same underlying pass rate. Why would small schools still tend to fill both ends of the ranking?

A: With fewer students, luck produces wider swings in pass rates.

Extra: Each student changes a small school's percentage more.

---

Q: [Ch5 / One-ended rankings] A report finds that most top-ranked schools are small and concludes that smallness helps. What part of the ranking should you inspect next?

A: The bottom, to see whether small schools crowd it too.

Extra: Comparing pooled results for small and large schools also helps test the claim.

---

Q: [Ch5 / Rank vs surprise] The overall pass rate is 60%. School A has 80% of 20 students; School B has 65% of 2,000. Which is more surprising under luck alone?

A: School B.

Extra: A's 20-point gap is within its rough 22-point margin; B's 5-point gap exceeds its rough 2-point margin.

---

Q: [Ch5 / Funnel boundary] A hospital's rate falls outside the funnel. What conclusion does this justify?

A: Its result is worth investigating for a cause beyond ordinary luck.

Extra: It does not prove better or worse quality, since case mix or recording methods may differ.

---

Q: [Ch5 / Regression mechanism] Why would stores picked for the worst scores this month tend to improve next month without help?

A: Selection favored stores with bad luck this month, and that luck does not carry forward.

Extra: In the score = usual level + luck model, their usual levels remain unchanged.

---

Q: [Ch5 / Regression comparison] The lowest-scoring stores improve after coaching. What comparison best separates the coaching effect from regression to the mean?

A: Similarly low-scoring stores that received no coaching.

Extra: Randomly assigning coaching among the low scorers also guards against choosing the more promising stores.

---

Q: [Ch5 / Regression vs "due" luck] After a store has an unusually unlucky month, should the score-plus-luck model predict compensating good luck next month?

A: No. It predicts fresh luck that averages zero.

Extra: The score tends to rise because bad luck is not expected to repeat, not because it is repaid.

---

Q: [Ch5 / Regression and group size] You select an equally extreme fraction from a much larger set of stores. Why does the larger selected group not eliminate regression to the mean?

A: Every store was still selected partly for luck leaning in the same direction.

Extra: A larger group makes the average drift steadier, not zero.

---

Q: [Ch5 / Precision vs accuracy] A scale repeatedly reads about 70.2 kg for an object whose true mass is 68 kg. How would you classify its performance?

A: Precise but inaccurate.

Extra: Readings cluster tightly, but a systematic tilt keeps them away from the truth.

---

Q: [Ch5 / Bias limit] A survey keeps using the same leaky filter while its sample grows. What part of its miss remains after scatter becomes very small?

A: The tilt, or bias.

Extra: Reducing it requires better collection or adjustment with suitable information, not just more of the same data.

---

Q: [Ch5 / Precision vs causation] A million records show that people carrying lighters have more lung disease, with a very narrow margin. Why does this not show that lighters cause disease?

A: Smoking can confound the association by affecting both lighter carrying and disease.

Extra: A large sample measures the association precisely but does not make the comparison causally fair.
