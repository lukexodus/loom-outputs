# Course Blueprint: Probability & Statistics 02 — Statistical Inference, Hypothesis Testing & Regression

- **Expertise Level:** `novice`
- **Learning Goal:** Design, run, and interpret estimators, confidence intervals, hypothesis tests, and linear regression from scratch (simulation before formalism) and defend what the evidence can and cannot support — unaided.
- **Assumed Prerequisites:** Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots, Rearranging a single equation to solve for one unknown, Reading and tracing short code (auditing, not writing), Running a provided script and reading its printed output
- **Detected Pre-Training Gaps:** Writing short simulation programs unaided (lists, loops, conditionals, functions), Pseudo-random draws, seeds and Monte Carlo relative frequency, Summation notation, mean, median, variance and standard deviation, Histograms, proportions as areas and quantiles, Probability 01 core: events, conditional probability, independence, random variables, expectation, Bernoulli and binomial models, Exponents and logarithms, Linear Algebra core: lines, vectors, dot product, length, orthogonality and projection

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Probability & Statistics | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Write a Simulation Loop Unaided"]
    ch00_it02["ch00.it02: Randomness You Can Replay"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Center: Mean, Median and Summation Notation"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Spread: Variance and Standard Deviation"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Histograms, Area and Quantiles"]
    ch00_it02 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Events, Conditioning and Independence"]
    ch00_it02 --> ch00_it06
    ch00_it07["ch00.it07: Random Variables, Expectation and the Binomial"]
    ch00_it04 --> ch00_it07
    ch00_it05 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Exponents and Logarithms"]
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Lines, Vectors and the Dot Product"]
    ch00_it01 --> ch00_it09
    ch00_it10["ch00.it10: Projection: the Closest Multiple"]
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: Population, Sample, Parameter, Statistic"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: The Sampling Distribution by Brute Force"]
    ch01_it01 --> ch01_it02
    ch00_it04 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Judging Estimators: Bias, Variance and MSE"]
    ch01_it02 --> ch01_it03
    ch00_it07 --> ch01_it03
    ch01_it04["ch01.it04: Why Divide by n − 1"]
    ch01_it03 --> ch01_it04
    ch00_it04 --> ch01_it04
    ch01_it05["ch01.it05: Maximum Likelihood by Grid Search"]
    ch01_it03 --> ch01_it05
    ch00_it07 --> ch01_it05
    ch00_it08 --> ch01_it05
    ch01_it06["ch01.it06: Why Spread Shrinks Like 1/√n"]
    ch01_it02 --> ch01_it06
    ch00_it06 --> ch01_it06
    ch00_it07 --> ch01_it06
    ch01_it07["ch01.it07: The Bell Curve Emerges: Central Limit Theorem"]
    ch01_it06 --> ch01_it07
    ch00_it05 --> ch01_it07
    ch01_it08["ch01.it08: When the Bell Curve Fails"]
    ch01_it07 --> ch01_it08
    ch01_it09["ch01.it09: Standard Error from One Sample"]
    ch01_it04 --> ch01_it09
    ch01_it07 --> ch01_it09
    ch02_it01["ch02.it01: The Bootstrap: Resample Your Sample"]
    ch01_it02 --> ch02_it01
    ch01_it09 --> ch02_it01
    ch02_it02["ch02.it02: Percentile Bootstrap Intervals"]
    ch02_it01 --> ch02_it02
    ch00_it05 --> ch02_it02
    ch02_it03["ch02.it03: What 95% Means: the Coverage Experiment"]
    ch02_it02 --> ch02_it03
    ch01_it09 --> ch02_it03
    ch02_it04["ch02.it04: Formula Intervals: from z to t"]
    ch02_it03 --> ch02_it04
    ch01_it07 --> ch02_it04
    ch01_it04 --> ch02_it04
    ch02_it05["ch02.it05: Intervals for a Proportion"]
    ch02_it03 --> ch02_it05
    ch01_it09 --> ch02_it05
    ch02_it06["ch02.it06: Where Resampling and Formulas Break"]
    ch02_it04 --> ch02_it06
    ch01_it08 --> ch02_it06
    ch03_it01["ch03.it01: Build the Null World"]
    ch01_it02 --> ch03_it01
    ch00_it07 --> ch03_it01
    ch03_it02["ch03.it02: The p-Value as a Tail Proportion"]
    ch03_it01 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch03_it03["ch03.it03: Permutation Tests: Shuffle the Labels"]
    ch03_it02 --> ch03_it03
    ch00_it02 --> ch03_it03
    ch03_it04["ch03.it04: Evidence, Effect Size and Silence"]
    ch03_it03 --> ch03_it04
    ch02_it02 --> ch03_it04
    ch03_it05["ch03.it05: Tests and Intervals: One Idea, Two Views"]
    ch03_it04 --> ch03_it05
    ch02_it04 --> ch03_it05
    ch04_it01["ch04.it01: Proportions: Exact, z and Simulated"]
    ch03_it02 --> ch04_it01
    ch01_it07 --> ch04_it01
    ch01_it09 --> ch04_it01
    ch04_it02["ch04.it02: One-Sample and Paired t-Tests"]
    ch04_it01 --> ch04_it02
    ch02_it04 --> ch04_it02
    ch03_it03 --> ch04_it02
    ch04_it03["ch04.it03: Two Groups: Welch Versus the Shuffle"]
    ch04_it02 --> ch04_it03
    ch03_it03 --> ch04_it03
    ch01_it06 --> ch04_it03
    ch04_it04["ch04.it04: Tables of Counts: Chi-Square"]
    ch03_it03 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch04_it05["ch04.it05: Choose a Test and Defend It"]
    ch04_it02 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch01_it08 --> ch04_it05
    ch05_it01["ch05.it01: Two Ways to Be Wrong"]
    ch03_it02 --> ch05_it01
    ch05_it02["ch05.it02: Power and Sample Size by Simulation"]
    ch05_it01 --> ch05_it02
    ch04_it03 --> ch05_it02
    ch01_it06 --> ch05_it02
    ch05_it03["ch05.it03: Who Was Sampled, Who Was Assigned"]
    ch01_it01 --> ch05_it03
    ch03_it03 --> ch05_it03
    ch00_it06 --> ch05_it03
    ch05_it04["ch05.it04: Cutting Noise: Blocking and Pairing"]
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch04_it02 --> ch05_it04
    ch05_it05["ch05.it05: Simpson's Paradox and Selection Effects"]
    ch05_it03 --> ch05_it05
    ch05_it06["ch05.it06: Write the Analysis Plan First"]
    ch05_it02 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch04_it05 --> ch05_it06
    ch06_it01["ch06.it01: What a Significant Result Is Worth"]
    ch05_it02 --> ch06_it01
    ch00_it06 --> ch06_it01
    ch06_it02["ch06.it02: Many Tests and Family-Wise Error"]
    ch06_it01 --> ch06_it02
    ch03_it03 --> ch06_it02
    ch06_it03["ch06.it03: False Discovery Rate"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Peeking and Optional Stopping"]
    ch06_it02 --> ch06_it04
    ch05_it06 --> ch06_it04
    ch06_it05["ch06.it05: Forking Paths and the Winner's Curse"]
    ch06_it02 --> ch06_it05
    ch05_it06 --> ch06_it05
    ch07_it01["ch07.it01: Scatterplots and Correlation"]
    ch00_it04 --> ch07_it01
    ch00_it09 --> ch07_it01
    ch01_it07 --> ch07_it01
    ch07_it02["ch07.it02: Fit a Line by Search"]
    ch07_it01 --> ch07_it02
    ch00_it01 --> ch07_it02
    ch00_it09 --> ch07_it02
    ch07_it03["ch07.it03: Least Squares as Projection"]
    ch07_it02 --> ch07_it03
    ch00_it10 --> ch07_it03
    ch07_it04["ch07.it04: Reading Slope, Intercept and R²"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Regression to the Mean"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Several Predictors: Holding Others Fixed"]
    ch07_it04 --> ch07_it06
    ch05_it05 --> ch07_it06
    ch08_it01["ch08.it01: How Much Would the Slope Wobble?"]
    ch07_it03 --> ch08_it01
    ch01_it02 --> ch08_it01
    ch01_it07 --> ch08_it01
    ch08_it02["ch08.it02: Resampling a Regression"]
    ch08_it01 --> ch08_it02
    ch02_it02 --> ch08_it02
    ch03_it03 --> ch08_it02
    ch08_it03["ch08.it03: Decoding the Regression Table"]
    ch08_it02 --> ch08_it03
    ch04_it02 --> ch08_it03
    ch08_it04["ch08.it04: Mean Line Versus New Point"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Residual Diagnostics"]
    ch08_it03 --> ch08_it05
    ch01_it08 --> ch08_it05
    ch02_it06 --> ch08_it05
    ch08_it06["ch08.it06: Searching for Predictors Without Fooling Yourself"]
    ch08_it03 --> ch08_it06
    ch07_it06 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Design, Analyze and Defend"]
    ch05_it06 --> ch08_it07
    ch06_it05 --> ch08_it07
    ch08_it04 --> ch08_it07
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Pre-Training: Code, Data, Chance and Vectors from Scratch *(Pre-Training)*

Every later inference is a small program that draws, summarizes and compares numbers, so those moves are secured first.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Write a Simulation Loop Unaided | `procedural` | Lists and indexing, Loop with a condition and an accumulator, Function with inputs and a return value | Reading and tracing short code (auditing, not writing), Running a provided script and reading its printed output | Being able to follow code means being able to write it; Resetting the accumulator inside the loop does not change the result |
| `ch00.it02` | Randomness You Can Replay | `mixed` | Pseudo-random draw, Random seed, Relative frequency as a Monte Carlo estimate | ch00.it01, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots | After a run of heads, tails is due; Fixing the seed makes the estimate more accurate |
| `ch00.it03` | Center: Mean, Median and Summation Notation | `mixed` | Summation notation as a loop, Sample mean, Median | ch00.it01, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots | Half the data always lie below the mean; The mean is always a typical value |
| `ch00.it04` | Spread: Variance and Standard Deviation | `procedural` | Deviation from the mean, Variance as average squared deviation, Standard deviation in original units | ch00.it03, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots | Averaging raw deviations measures spread; Adding a constant to every value increases the spread |
| `ch00.it05` | Histograms, Area and Quantiles | `conceptual` | Histogram, Proportion as area, Quantile | ch00.it02, ch00.it03 | The 95th percentile is 95% of the maximum; Bar height is a probability regardless of bin width |
| `ch00.it06` | Events, Conditioning and Independence | `conceptual` | Event probability, Conditional probability from a frequency table, Independence | ch00.it02, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots | P(A|B) equals P(B|A); Mutually exclusive events are independent |
| `ch00.it07` | Random Variables, Expectation and the Binomial | `mixed` | Random variable and its distribution, Expected value and variance of a distribution, Bernoulli and binomial models | ch00.it04, ch00.it05, ch00.it06 | The expected value is the most likely outcome; Any count of successes is binomial |
| `ch00.it08` | Exponents and Logarithms | `mixed` | Exponent as repeated multiplication, Logarithm as the inverse of exponentiation, Logs turn products into sums | ch00.it06, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots | log(a + b) equals log a + log b; Taking logs can change which candidate is largest |
| `ch00.it09` | Lines, Vectors and the Dot Product | `mixed` | Slope and intercept, Vector as an ordered list, Dot product and length | ch00.it01, Arithmetic with fractions, decimals, percentages, negative numbers, squares and square roots, Rearranging a single equation to solve for one unknown | The dot product of two vectors is a vector; The slope is the line's angle in degrees |
| `ch00.it10` | Projection: the Closest Multiple | `conceptual` | Projection onto a vector, Residual vector, Orthogonality at the closest point | ch00.it09, Rearranging a single equation to solve for one unknown | The multiplier must lie between 0 and 1; The closest point is found by moving straight down in the drawing |

## Chapter 1: Estimators: One Sample, Many Possible Answers

An estimate is one draw from a procedure's sampling distribution, so judge the procedure by simulating it many times.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Population, Sample, Parameter, Statistic | `conceptual` | Population and sample, Parameter versus statistic, Simple random sample | ch00.it02, ch00.it03 | The sample mean is the population mean; The parameter changes with each new sample |
| `ch01.it02` | The Sampling Distribution by Brute Force | `conceptual` | Estimator as a rule, Sampling distribution, Standard error | ch01.it01, ch00.it04, ch00.it05 | Standard error and the SD of the data are the same thing; A histogram of one sample is the sampling distribution |
| `ch01.it03` | Judging Estimators: Bias, Variance and MSE | `mixed` | Bias, Variance of an estimator, Mean squared error | ch01.it02, ch00.it07 | An unbiased estimator is always best; More data removes bias caused by how the data were collected |
| `ch01.it04` | Why Divide by n − 1 | `mixed` | Downward bias of the divide-by-n variance, Bessel's correction, Degrees of freedom | ch01.it03, ch00.it04 | n − 1 is an arbitrary convention; If s² is unbiased then s is too |
| `ch01.it05` | Maximum Likelihood by Grid Search | `procedural` | Likelihood as a function of the parameter, Maximization over a grid, Log-likelihood | ch01.it03, ch00.it07, ch00.it08 | The likelihood of p is the probability that p is true; Likelihoods across all candidate values of p must sum to 1 |
| `ch01.it06` | Why Spread Shrinks Like 1/√n | `conceptual` | Variances add for independent draws, Standard error of the mean σ/√n, Law of large numbers | ch01.it02, ch00.it06, ch00.it07 | Doubling the sample halves the uncertainty; Averages settle because later draws compensate for earlier ones |
| `ch01.it07` | The Bell Curve Emerges: Central Limit Theorem | `conceptual` | Normal curve as area, z-score, Central limit theorem | ch01.it06, ch00.it05 | Large samples make the raw data normal; n = 30 is always enough |
| `ch01.it08` | When the Bell Curve Fails | `conceptual` | Slow convergence under strong skew, Heavy tails with no mean, Effective sample size under dependence | ch01.it07 | Enough data rescues the normal approximation for any source; 10,000 dependent readings are as informative as 10,000 independent ones |
| `ch01.it09` | Standard Error from One Sample | `procedural` | Plug-in principle, Estimated standard error s/√n, Standard error of a proportion | ch01.it04, ch01.it07 | The computed standard error is the true one; A standard error of zero means certainty |

## Chapter 2: Confidence Intervals: Resample First, Formulas Second

An interval is a procedure with a long-run hit rate that you can build by resampling and audit against known truths.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The Bootstrap: Resample Your Sample | `mixed` | Resampling with replacement, Bootstrap distribution, Bootstrap standard error | ch01.it02, ch01.it09 | The bootstrap creates new data; The bootstrap distribution is centered on the true parameter |
| `ch02.it02` | Percentile Bootstrap Intervals | `procedural` | Percentile interval, Confidence level, Interval width | ch02.it01, ch00.it05 | A 95% interval for the mean holds 95% of the data; Higher confidence gives a narrower interval |
| `ch02.it03` | What 95% Means: the Coverage Experiment | `conceptual` | Coverage, Repeated-sampling interpretation, Monte Carlo error | ch02.it02, ch01.it09 | This computed interval has a 95% probability of holding the true value; 95% of future sample means will land in this interval |
| `ch02.it04` | Formula Intervals: from z to t | `mixed` | Margin of error from a critical value, Student's t distribution, Degrees of freedom for one mean | ch02.it03, ch01.it07, ch01.it04 | 1.96 is right for every 95% interval; The t interval is exact for any data shape |
| `ch02.it05` | Intervals for a Proportion | `procedural` | Wald interval, Coverage failure near 0 and 1, Agresti–Coull adjustment | ch02.it03, ch01.it09 | Zero observed failures means the failure rate is zero; A 95% formula always delivers 95% coverage |
| `ch02.it06` | Where Resampling and Formulas Break | `conceptual` | Parametric bootstrap, Cluster resampling, Bootstrap failure for extremes | ch02.it04, ch01.it08 | The bootstrap is assumption-free; Agreement between bootstrap and formula proves both are right |

## Chapter 3: Hypothesis Tests: Simulate the Null World

A test asks how often a specified no-effect world would produce data at least as extreme as yours.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Build the Null World | `conceptual` | Null and alternative hypotheses, Test statistic, Null distribution | ch01.it02, ch00.it07 | Hypotheses are statements about the sample; The null hypothesis is what the researcher believes |
| `ch03.it02` | The p-Value as a Tail Proportion | `mixed` | p-value, One-sided versus two-sided tests, Significance level α | ch03.it01, ch00.it06 | The p-value is the probability that the null is true; The side can be chosen after seeing the data |
| `ch03.it03` | Permutation Tests: Shuffle the Labels | `procedural` | Exchangeability under the null, Label shuffling, Add-one Monte Carlo p-value | ch03.it02, ch00.it02 | Shuffling and bootstrapping answer the same question; A permutation test has no assumptions |
| `ch03.it04` | Evidence, Effect Size and Silence | `conceptual` | Failing to reject, Effect size, Practical versus statistical significance | ch03.it03, ch02.it02 | Non-significant means no effect; A smaller p-value means a bigger effect |
| `ch03.it05` | Tests and Intervals: One Idea, Two Views | `conceptual` | Test inversion, Interval as the set of non-rejected values | ch03.it04, ch02.it04 | Overlapping 95% intervals imply no significant difference; Any test and any interval must agree |

## Chapter 4: Parametric Tests Versus Resampling

Classical tests are formula shortcuts to null distributions, valid only as far as their assumptions hold.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Proportions: Exact, z and Simulated | `mixed` | Exact binomial test, z statistic for a proportion, Normal approximation to a count | ch03.it02, ch01.it07, ch01.it09 | The normal shortcut is equally good for rare events; All three methods must give identical p-values |
| `ch04.it02` | One-Sample and Paired t-Tests | `procedural` | t statistic, t null distribution, Paired differences | ch04.it01, ch02.it04, ch03.it03 | Before and after readings are two independent groups; t-tests cannot be used on small samples |
| `ch04.it03` | Two Groups: Welch Versus the Shuffle | `mixed` | Standard error of a difference, Welch's t-test, Cohen's d | ch04.it02, ch03.it03, ch01.it06 | The standard errors of two groups add directly; The equal-variance t-test is the safe default |
| `ch04.it04` | Tables of Counts: Chi-Square | `procedural` | Expected counts under independence, Chi-square statistic, Chi-square reference curve | ch03.it03, ch00.it06 | Expected counts are what the researcher hopes to see; A large chi-square value means a strong association |
| `ch04.it05` | Choose a Test and Defend It | `mixed` | Matching a test to the design, Assumption checks with plots, Second-method sensitivity check | ch04.it02, ch04.it03, ch04.it04, ch01.it08 | Passing a normality test proves the t-test is safe; Trying tests until one is significant is legitimate |

## Chapter 5: Study Design: Errors, Power and Causation

What a study can support is largely fixed before data arrive by who is sampled, who is assigned, how many, and what plan.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Two Ways to Be Wrong | `conceptual` | Type I error, Type II error, Long-run error rate of a rule | ch03.it02 | α is the chance that this significant result is wrong; Lowering α at fixed n reduces both errors |
| `ch05.it02` | Power and Sample Size by Simulation | `procedural` | Statistical power, Smallest effect worth detecting, Sample size from a power curve | ch05.it01, ch04.it03, ch01.it06 | Power computed from the observed effect explains a null result; Significance in a tiny study is especially convincing |
| `ch05.it03` | Who Was Sampled, Who Was Assigned | `conceptual` | Random sampling and generalization, Random assignment and causation, Confounding, Selection bias | ch01.it01, ch03.it03, ch00.it06 | A huge observational dataset proves causation; Random sampling and random assignment are the same thing |
| `ch05.it04` | Cutting Noise: Blocking and Pairing | `mixed` | Blocking, Matched-pairs design, Analysis that mirrors the design | ch05.it02, ch05.it03, ch04.it02 | Pairing always increases power; A paired design can be analyzed as two independent groups |
| `ch05.it05` | Simpson's Paradox and Selection Effects | `conceptual` | Stratification, Simpson's paradox, Collider bias | ch05.it03 | Adjusting for more variables always removes bias; The subgroup answer is always the right one |
| `ch05.it06` | Write the Analysis Plan First | `procedural` | Primary outcome, Stopping rule, Exploratory versus confirmatory analysis | ch05.it02, ch05.it04, ch04.it05 | Changing the plan after peeking is fine if the change seems reasonable; Exploratory analysis is illegitimate |

## Chapter 6: The p-Value and Multiple-Testing Traps

Error rates belong to the whole search, so every extra look, test and analysis choice must be counted.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | What a Significant Result Is Worth | `conceptual` | Prior share of true effects, False share among significant results, Effect of power on that share | ch05.it02, ch00.it06 | p = 0.04 means a 4% chance the finding is false; α = 0.05 means 5% of significant findings are false |
| `ch06.it02` | Many Tests and Family-Wise Error | `mixed` | Family-wise error rate, Uniform p-values under a true null, Bonferroni and Holm corrections | ch06.it01, ch03.it03 | Testing each hypothesis at 0.05 keeps the study at 0.05; Under a true null, p-values cluster near 1 |
| `ch06.it03` | False Discovery Rate | `procedural` | False discovery rate, Benjamini–Hochberg procedure, FDR versus family-wise control | ch06.it02 | Each discovery at FDR 10% has a 10% chance of being false; No single study can exceed 10% false discoveries at FDR 10% |
| `ch06.it04` | Peeking and Optional Stopping | `conceptual` | Optional stopping, Error inflation from repeated looks, Pre-planned sequential thresholds | ch06.it02, ch05.it06 | Stopping once p < 0.05 is harmless efficiency; Peeking is safe if the data are never edited |
| `ch06.it05` | Forking Paths and the Winner's Curse | `conceptual` | Researcher degrees of freedom, Selective reporting, Winner's curse | ch06.it02, ch05.it06 | Multiplicity counts only the tests that are reported; A significant estimate is an unbiased estimate |

## Chapter 7: Linear Regression from Scratch: The Fit

A least-squares fit is found first by search and then explained as projecting the data onto what the predictors can express.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Scatterplots and Correlation | `conceptual` | Scatterplot pattern, Covariance, Correlation coefficient | ch00.it04, ch00.it09, ch01.it07 | r = 0 means no relationship; r is the slope of the line |
| `ch07.it02` | Fit a Line by Search | `procedural` | Residual, Sum of squared errors, Grid search over slope and intercept | ch07.it01, ch00.it01, ch00.it09 | Residuals are measured perpendicular to the line; The best line passes through the most points |
| `ch07.it03` | Least Squares as Projection | `conceptual` | Column space of ones and x, Centering makes the columns orthogonal, Residuals orthogonal to every column | ch07.it02, ch00.it10 | Residuals summing to zero shows the line fits well; The projection picture and the scatterplot are the same space |
| `ch07.it04` | Reading Slope, Intercept and R² | `mixed` | Slope as a predicted difference, Extrapolation, Coefficient of determination R² | ch07.it03 | The slope says what y will do if x is changed; A high R² proves the model is right |
| `ch07.it05` | Regression to the Mean | `conceptual` | Regression to the mean, Predictions shrink when |r| < 1 | ch07.it04 | A drop after an extreme score shows something changed; Every individual moves toward the average |
| `ch07.it06` | Several Predictors: Holding Others Fixed | `conceptual` | Multiple regression, Adjusted coefficient, Collinearity | ch07.it04, ch05.it05 | Controlling for variables makes a coefficient causal; Each coefficient equals its one-predictor slope |

## Chapter 8: Regression Inference, Diagnostics and the Limits of Evidence

Coefficients are uncertain estimates, and every claim built on them must survive both a model check and a design check.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | How Much Would the Slope Wobble? | `conceptual` | Signal-plus-noise model, Sampling distribution of a slope, Drivers of slope precision | ch07.it03, ch01.it02, ch01.it07 | The fitted line is the true line; Bunching x values together makes the slope more precise |
| `ch08.it02` | Resampling a Regression | `procedural` | Pairs bootstrap, Residual bootstrap, Permutation test of no association | ch08.it01, ch02.it02, ch03.it03 | A slope is bootstrapped by resampling x and y separately; Rejecting a zero slope shows a strong or causal relationship |
| `ch08.it03` | Decoding the Regression Table | `mixed` | Residual standard error, Standard error of a coefficient, Coefficient t-test and interval | ch08.it02, ch04.it02 | Significance stars mark the important predictors; A coefficient's p-value measures predictive accuracy |
| `ch08.it04` | Mean Line Versus New Point | `conceptual` | Interval for the mean response, Prediction interval, Widening away from the center of x | ch08.it03 | The confidence band should contain most data points; Enough data shrinks prediction intervals to zero |
| `ch08.it05` | Residual Diagnostics | `procedural` | Curvature and unequal spread in residual plots, Leverage and influence, Dependent errors | ch08.it03, ch01.it08, ch02.it06 | x and y themselves must be normally distributed; Every high-leverage point strongly changes the line |
| `ch08.it06` | Searching for Predictors Without Fooling Yourself | `mixed` | Overfitting, Holdout evaluation, Post-selection inference | ch08.it03, ch07.it06, ch06.it05 | A higher R² means a better model; p-values from the finally chosen model can be read as usual |
| `ch08.it07` | Capstone: Design, Analyze and Defend | `mixed` | Claim ladder: description, association, causation, Limitations statement | ch05.it06, ch06.it05, ch08.it04, ch08.it05, ch08.it06 | A correct computation guarantees a correct conclusion; Stating limitations weakens an analysis |
