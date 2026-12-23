---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / False share] Why can far more than 5% of significant findings be false when $\alpha = 0.05$?
A: $\alpha$ is a rate among no-effect ideas. The false share is measured among all significant hits.
Extra: The denominators differ, so the prior share of real ideas and the power both affect the false share.

---

Q: [Ch06 / False share] Of 1,000 ideas, 100 are real. With power 0.8 and $\alpha = 0.05$, what share of significant findings is expected to be false?
A: $45/(80+45) = 36\%$.
Extra: The 900 no-effect ideas yield 45 false hits, while the 100 real ideas yield 80 true hits.

---

Q: [Ch06 / False share] With $\alpha$ and the prior share fixed, why does lower power raise the false share of significant findings?
A: True hits shrink while expected false hits stay the same, so false hits make up more of the total.
Extra: False share $= \alpha(1-r)/[\alpha(1-r) + Wr]$, where $r$ is the prior share and $W$ is power.

---

Q: [Ch06 / Meaning of p] A colleague says "$p = 0.04$, so there is a 4% chance this finding is false." What is the core error?
A: The p-value is calculated assuming there is no effect, so it cannot be the probability of that assumption given the data.
Extra: Getting the probability that a finding is false also requires information such as the prior share and power.

---

Q: [Ch06 / Stricter alpha] You tighten $\alpha$ but want to keep the same power against the same effect. What must you pay?
A: More data.
Extra: A stricter bar removes false alarms but also raises the evidence a real effect needs to pass.

---

Q: [Ch06 / FWER] What event does the family-wise error rate give the probability of?
A: At least one false rejection anywhere in the family of tests.
Extra: One false rejection and ten false rejections both count as the same family-wise error.

---

Q: [Ch06 / FWER] You run 20 independent tests of true nulls, each at exactly 0.05. What is the chance of at least one false alarm?
A: $1 - 0.95^{20} \approx 64\%$.
Extra: With 20 identical copies of one test it would stay 5%, so the independence condition matters.

---

Q: [Ch06 / Null p-values] For an exact null and a continuous test statistic, what is $P(p \le 0.20)$?
A: 0.20.
Extra: Null p-values are uniform in this case; discrete statistics move in jumps and need not give exact equality.

---

Q: [Ch06 / Holm] With $m = 4$ and $\alpha = 0.05$, the sorted p-values are 0.001, 0.020, 0.021, 0.030. Which does Holm reject?
A: Only 0.001.
Extra: 0.020 fails its bar of $0.05/3$, so Holm stops even though 0.021 is below the next bar.

---

Q: [Ch06 / Holm vs Bonferroni] How does Holm's bar differ from Bonferroni's after the smallest p-value has been rejected?
A: Holm relaxes the next bar to $\alpha/(m-1)$, while Bonferroni stays at $\alpha/m$.
Extra: Holm controls FWER under any dependence with valid p-values and rejects everything Bonferroni does.

---

Q: [Ch06 / Simulated p-values] You test 100 hypotheses with Bonferroni at 0.05, using 999 simulations each and $p = (k+1)/(B+1)$. Why can nothing be rejected?
A: The smallest possible p-value is 0.001, which is above the bar of 0.0005.
Extra: Increase the number of simulations until the smallest possible p-value can reach the corrected threshold.

---

Q: [Ch06 / FDP vs FDR] What distinguishes the false discovery proportion (FDP) from the false discovery rate (FDR)?
A: FDP is the false fraction of discoveries in one study; FDR is its expected value over repeated studies.
Extra: Controlling FDR at $q$ does not cap the FDP of your particular study at $q$.

---

Q: [Ch06 / Choosing a control] A screen produces leads for follow-up, and a few false leads are tolerable. Should you target FWER or FDR?
A: FDR.
Extra: If even one false discovery is unacceptable, control FWER instead, for example with Holm.

---

Q: [Ch06 / Benjamini-Hochberg] With $m = 4$ and $q = 0.05$, the sorted p-values are 0.020, 0.021, 0.030, 0.045. How many does BH reject?
A: All four.
Extra: The last rank passes ($0.045 \le 0.05$), so earlier failures do not stop the procedure.

---

Q: [Ch06 / BH dependence] Your tests have unknown dependence and you want guaranteed FDR control. Which adjustment fits?
A: Benjamini-Yekutieli.
Extra: Plain BH's guarantee relies on independence or suitable positive dependence; BY pays for generality with stricter bars.

---

Q: [Ch06 / FDR vs FWER] When every null hypothesis is true, why does FDR equal FWER?
A: Every discovery is false, so FDP is 1 if anything is rejected and 0 otherwise.
Extra: The average of that 0/1 quantity is the chance of at least one false rejection.

---

Q: [Ch06 / Optional stopping] An A/B test is checked repeatedly and stopped at the first $p < 0.05$. Why does this inflate false alarms when the data are honest?
A: Noise gets several chances to cross the same bar, and the data seen so far decide when to stop.
Extra: In the chapter's five-look setup, the false-alarm rate rose from 5% to 14.5%.

---

Q: [Ch06 / Repeated looks] Why does peeking at accumulating data inflate error more slowly than running the same number of independent tests?
A: Each look reuses earlier data, so the results of different looks are correlated.
Extra: Dependence slows the inflation but does not remove it.

---

Q: [Ch06 / Sequential testing] You want the option to stop an experiment early while keeping the overall false-alarm rate at $\alpha$. What must you do before collecting data?
A: Fix a sequential plan with stricter thresholds for the planned looks.
Extra: The price is some loss of power compared with a single-look test of the same maximum size.

---

Q: [Ch06 / Forking paths] An analyst reports only one test but chose the outcome measure after seeing the data. Why can the p-value still mislead?
A: The data steered which test was run, giving noise extra routes to significance.
Extra: Every choice the data could have influenced matters, including analyses that were never actually run.

---

Q: [Ch06 / Winner's curse] Why do estimates selected for being significant overstate effect sizes on average?
A: The significance filter preferentially keeps estimates that noise pushed far from zero.
Extra: An estimator can be unbiased before selection and biased among the results that survive it.

---

Q: [Ch06 / Winner's curse] Why is effect-size inflation worse in a low-powered study?
A: The significance bar is high relative to the true effect, so only unusually extreme estimates clear it.
Extra: At very low power, a significant estimate can even have the wrong sign.

---

Q: [Ch06 / Exploratory findings] You notice a promising subgroup effect after looking at the results. What is the strongest next step before treating it as confirmed?
A: Test that specific hypothesis, with a fixed analysis plan, on fresh data.
Extra: Label the original finding exploratory, because the same noise that suggested it cannot independently confirm it.

---

Q: [Ch06 / Diagnosing the trap] A team fixes its sample size and one outcome in advance, then tests 30 variants and highlights the single $p < 0.05$. What is the main problem?
A: Uncorrected multiple testing across the 30 variants.
Extra: A fixed sample size rules out optional stopping, but it does not protect against selecting among many tests.
