## Chapter 1 Synthesis: Estimators: One Sample, Many Possible Answers

The chapter in one sentence: **you see one answer, but you judge it by all the answers your method could have produced.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Question about a population"] --> P["Parameter: fixed but usually unknown"]
    Q --> D["How the data are collected"]
    D -->|"random draw"| S["Sample: varies from draw to draw"]
    D -->|"groups left out"| F["Bias that more draws do not remove"]
    MOD["Model of how data arise"] --> ML["Maximum likelihood: find the best-scoring value"]
    ML --> R["Estimator: a rule"]
    S --> R
    R --> SD["Sampling distribution: all the answers the rule could give"]
    F --> B
    SD --> B["Center compared with truth: bias"]
    SD --> V["Width: variance and standard error"]
    SD --> SH["Shape"]
    P --> B
    B --> MSE["MSE = bias squared + variance"]
    V --> MSE
    N["More independent draws"] -->|"for means: sigma / root n"| V
    N -->|"if CLT conditions hold"| SH
    W["Heavy tails or strong skew"] -->|"slow or break the bell"| SH
    DEP["Positive dependence"] -->|"smaller effective n"| V
    S --> S2["Sample spread s, using n - 1"]
    S2 --> EST["Estimated SE from one sample: s / root n"]
    V -.->|"is estimated by"| EST
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Parameter** vs **statistic** | Describing the whole population | Describing the sample you measured | You treat evidence as settled fact |
| **Estimator** vs **estimate** | Judging the rule across samples | Reporting the number from your sample | You call one number "unbiased" when bias belongs to the rule |
| **SD** vs **SE** | Asking how much individuals differ | Asking how much an estimate would change across samples | You overstate or understate uncertainty |
| **Bias** vs **variance** | Asking whether the center is off | Asking how scattered the answers are | You collect more data to fix a flaw in the collection method |
| **Divide by $n-1$** vs **by $n$** | Estimating $\sigma^2$ with $\mu$ unknown | Your list is the whole population, or $\mu$ is known (deviate from $\mu$) | Spread is biased low, or inflated |
| **Probability** vs **likelihood** | The parameter is fixed and data can vary | The data are fixed and you compare parameter values | You read $L(p)$ as the chance that $p$ is true |
| **Larger $n$** vs **more simulation repeats** | You want the estimator itself to vary less | You want a steadier picture of how much it varies | You expect extra computing to add information |
| **Law of large numbers** vs **CLT** | Asking where the mean settles | Asking about the shape of its misses | You assume settling alone tells you bell-curve probabilities |
| **Row count** vs **effective sample size** | Draws are independent, so the two match | Rows are copied or positively linked | Your SE is too small |

### Interleaved Practice Set

> [!question] Problem 1: The app survey  
> A clinic has 90,000 patients, of whom 40,000 use its app. It wants to know what share of **all** patients would book evening visits. It surveys a simple random sample of 100 **app users**, and 64 say yes.
>
> 1. What is the parameter, and what is the statistic?
> 2. Estimate the standard error.
> 3. A manager says, "Survey 400 and we will have the right answer." What improves and what does not?

> [!check]- Answer & Why
>
> 1. The parameter is the share of all 90,000 patients who would book evening visits. The statistic is $\hat p = 0.64$, the share among the 100 surveyed.
> 2. $\sqrt{0.64 \times 0.36 / 100} = 0.048$, or about 4.8 percentage points.
> 3. Four times the draws cuts the SE roughly in half, to about 0.024 if $\hat p$ stays similar. It does nothing about the 50,000 patients who were never eligible to be drawn. If they differ from app users, the estimates cluster more tightly around the app users' share, which is the wrong target.
>
> **Why it matters:** the SE formula describes variation from random drawing. It cannot detect who was left off the list.

> [!question] Problem 2: The copied spreadsheet  
> Five randomly chosen, independent wait times, in minutes, are 4, 6, 7, 9 and 14.
>
> 1. Find $\bar x$, $s^2$ and the estimated SE of the mean.
> 2. A colleague pastes the five rows four times, making 20 rows. The software now reports a much smaller SE. Is the estimate more precise?
> 3. Would you trust "mean ± 2 SE covers about 95%" here?

> [!check]- Answer & Why
>
> 1. $\bar x = 8$. The squared deviations are 16, 4, 1, 1 and 36, so $SS = 58$. Then $s^2 = 58/4 = 14.5$, $s \approx 3.81$, and $SE \approx 3.81/\sqrt5 \approx 1.70$.
> 2. No. The software gets $s^2 = 232/19 \approx 12.21$ and $SE \approx 0.78$. But copies are completely dependent on the originals and add no information. There are still only 5 independent readings.
> 3. Be cautious. With $n=5$ and a hint of a long right side, the bell approximation may be poor. Also, $s$ is itself a shaky estimate from so few values.

> [!question] Problem 3: Two rules for a click rate  
> Ten independent visitors see a button, and 3 click. Each clicks with the same probability $p$.
>
> 1. On the grid $p = 0.1, 0.3, 0.5$, which value has the highest likelihood?
> 2. Rule A is $X/10$. Rule B is $(X+1)/12$, where $X$ is the number of clicks. **Suppose** the true $p$ is 0.3. Which rule has the lower MSE?
> 3. Does that make it the better rule for every $p$? Test $p = 0.05$.

> [!check]- Answer & Why
>
> 1. Score each value with $p^3(1-p)^7$:
>
| $p$ | Score |
| --- | --- |
| 0.1 | 0.00048 |
| **0.3** | **0.00222** |
| 0.5 | 0.00098 |
>
> So 0.3 wins among the values tried. This does not mean "$p$ is probably 0.3."
>
> 2. and 3. Use $\text{MSE} = \text{bias}^2 + \text{variance}$:
>
| True $p$ | Rule A MSE | Rule B MSE | Winner |
| --- | --- | --- | --- |
| 0.30 | 0.0210 | 0.0011 + 0.0146 = 0.0157 | B |
| 0.05 | 0.0048 | 0.0056 + 0.0033 = 0.0089 | A |
>
> Rule B pulls answers toward 0.5. That reduces variance but adds bias, and whether the trade pays off depends on the true $p$, which you do not know in a real study.

> [!question] Problem 4: What is one dot?  
> A skewed population has mean 50 and SD 20. A student draws 100 independent values, records their mean, and repeats this 1,000 times. Assume the normal approximation is adequate for these means.
>
> 1. What is one dot in a histogram of the results, and how wide is the pile (its SD)?
> 2. About what share of dots exceed 54? Does the same share of **individuals** exceed 54?
> 3. What changes with 100,000 repeats? What changes with $n = 400$?

> [!check]- Answer & Why
>
> 1. One dot is the mean of one sample of 100. The SE is $20/\sqrt{100} = 2$.
> 2. Since $z = (54-50)/2 = 2$, about 2.5% of the means exceed 54. The share of individuals cannot be found from the mean and SD alone, because the population is skewed, not normal.
> 3. More repeats give a smoother picture with the SE still near 2. Raising $n$ to 400 makes the SE 1, so 54 is now 4 SEs above the center and such means become very rare.

### Novel Transfer Challenge

> [!question] Counting scooters you cannot see  
> A company numbers its scooters $1, 2, \dots, N$. You want to know $N$. You see 3 different scooters, numbered **14, 47 and 30**. Assume every set of 3 scooters was equally likely to be seen.
>
> 1. Identify the parameter and a useful statistic.
> 2. Under this model, any particular set of 3 has probability $1/\binom{N}{3}$ if all its numbers are at most $N$, and 0 otherwise. Which $N$ is the maximum likelihood estimate? Check 40, 47, 60 and 100.
> 3. Test that rule on a tiny world with $N=5$ and samples of 2. List all 10 samples. Compare **Rule A** (the largest number seen) with **Rule B** ($1.5 \times \text{largest} - 1$) on bias, variance and MSE.
> 4. Can you use $s/\sqrt{n}$ and a bell curve to describe the uncertainty of Rule A?
> 5. Newer scooters have higher numbers and are mostly parked away from your street. Would watching your street longer fix the problem?

> [!check]- Answer & Why  
> **1.** The parameter is $N$, the total number of scooters. A useful statistic is the largest number seen, 47.
>
> **2.** The estimate is **47**.
>
| $N$ | Likelihood |
| --- | --- |
| 40 | 0, because scooter 47 could not exist |
| **47** | **1 / 16,215** |
| 60 | 1 / 34,220 |
| 100 | 1 / 161,700 |
>
> Any $N$ above 47 makes this exact set less probable.
>
> **3.** The 10 samples are 12, 13, 14, 15, 23, 24, 25, 34, 35 and 45 (each pair of digits is two scooters). The largest number is 2 once, 3 twice, 4 three times and 5 four times.
>
| Rule | Average answer | Bias | Variance | MSE |
| --- | --- | --- | --- | --- |
| A: largest | 4 | −1 | 1 | **2** |
| B: 1.5 × largest − 1 | 5 | 0 | 2.25 | 2.25 |
>
> Rule A is biased low: the largest number seen can never exceed $N$, and often falls short. Rule B removes that bias but stretches the variation. In this case, **the biased rule has the lower MSE**. That ranking applies to this $N$, sample size and score, not to every case. For your sighting, Rule B gives about 61.7.
>
> **4.** No. Rule A is a maximum, not a mean, so neither $s/\sqrt n$ nor the CLT for means describes it. You could instead simulate its sampling distribution for several candidate values of $N$.
>
> **5.** Not necessarily. If some scooters never come to your street, more watching cannot reveal them. The equal-chance model is wrong, so both rules can stay too low. Repeat sightings of the same scooters also add no new numbers.
>
> **The chapter in action:** state the population and model, write down the rule, imagine every sample it could receive, score its errors, and then question how the data reached you.
