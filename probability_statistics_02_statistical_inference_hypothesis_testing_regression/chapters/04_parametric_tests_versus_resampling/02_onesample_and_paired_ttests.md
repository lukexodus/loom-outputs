## One-Sample and Paired t-Tests

### Advance Organizer

**Goal.** By the end you can test whether an average equals a claimed value, and whether paired measurements changed. You can also say what the answer does and does not show.

**What you already have**

- **Proportions (ch04.it01):** you computed how far a result sits from the null value and then asked how often chance alone goes that far.
- **z to t intervals (ch02.it04):** when you estimate the spread from the sample, the multiplier comes from Student's t distribution and is larger than 1.96.
- **Label shuffling (ch03.it03):** if labels are interchangeable under the null, reshuffling them shows what chance alone produces.

**When this procedure applies.** You have numbers measured on a scale (grams, beats per minute), and your question is about their **mean**. There are two versions:

- **One-sample:** one list of numbers and one claimed value, such as "the average bag weighs 100 g".
- **Paired:** each number has one natural partner, such as the same person before and after. "Paired" means the two readings belong together.

Throughout, tests are two-sided with $\alpha = 0.05$. All data sets are invented so you can check them by hand.

> [!question] Entry Prediction  
> Eight people had their resting heart rate (beats per minute) measured before and after an exercise program.
>
| Person | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Before | 58 | 84 | 66 | 91 | 72 | 63 | 78 | 69 |
| After | 52 | 82 | 61 | 90 | 68 | 65 | 75 | 64 |
>
> The average fell by 3 beats. Analyst A treats these as two separate groups and shuffles the "before/after" labels across all 16 readings. Analyst B compares each person only with themselves. Which analyst sees stronger evidence of a change, and why?

> [!check]- Answer & Why  
> **Analyst B, by a wide margin.** A's shuffle gives $p \approx 0.63$. B's person-by-person version gives $p \approx 0.03$.
>
> People differ from each other a lot (58 to 91 beats). A's shuffle mixes those differences into "what chance does", so a 3-beat drop looks tiny. B subtracts each person from themselves, which removes each person's usual level. What remains is the change, and 7 of 8 people went down.

### Conceptual Why + Worked Example

#### Part 1: One sample, from z to t

A machine should fill bags with 100 g on average. Five bags weigh **102, 104, 101, 105, 103** g.

- **Null hypothesis** $H_0$: the true mean is $\mu = 100$.
- **Alternative** $H_1$: $\mu \ne 100$.

The sample mean is $\bar x = 103$, which is 3 g above the claim. To judge whether 3 g is a lot, compare it with how much sample means usually wobble, the standard error $\sigma/\sqrt{n}$. We do not know $\sigma$, so we use the sample standard deviation $s$ in its place.

| Step | Calculation | Why |
| --- | --- | --- |
| Deviations from 103 | $-1, 1, -2, 2, 0$ | Spread is measured around the sample mean |
| Sample variance | $s^2 = (1+1+4+4+0)/4 = 2.5$ | Divide by $n-1$ (Bessel's correction) |
| Sample SD | $s = 1.581$ | Back to grams |
| Estimated SE | $s/\sqrt{5} = 0.707$ | Typical wobble of a 5-bag mean |
| Compare | $(103-100)/0.707 = 4.24$ | Distance from the claim, counted in SEs |

That last number is the **t statistic**:

$$
t = \frac{\bar x - \mu_0}{s/\sqrt{n}}
$$

Here $\mu_0$ is the value the null hypothesis claims. In words: the sample mean is 4.24 estimated standard errors above 100.

#### Part 2: What does t do when the null is true?

The **t null distribution** is the spread of t values you get when $H_0$ really is true. Build it by simulation: make a world where the mean is exactly 100, draw 5 bags, compute t, and repeat 100,000 times. This assumes bag weights follow a normal curve.

```python
import random, statistics, math

def t_stat(sample, mu0):
    n = len(sample)
    xbar = statistics.mean(sample)
    s = statistics.stdev(sample)          # divides by n - 1
    return (xbar - mu0) / (s / math.sqrt(n))

def null_shares(sigma, trials=100_000, seed=1):
    random.seed(seed)
    cuts = [1.96, 2.776, 4.243]
    hits = [0, 0, 0]
    for _ in range(trials):
        sample = []
        for _ in range(5):
            sample.append(random.gauss(100, sigma))   # the null is TRUE
        t = t_stat(sample, 100)
        for i in range(3):
            if abs(t) >= cuts[i]:
                hits[i] += 1
    for i in range(3):
        print("sigma", sigma, "cut", cuts[i], "share", round(hits[i] / trials, 4))

null_shares(2)
null_shares(50)
```

Printed output:

```text
sigma 2 cut 1.96 share 0.1228
sigma 2 cut 2.776 share 0.0505
sigma 2 cut 4.243 share 0.0139
sigma 50 cut 1.96 share 0.1228
sigma 50 cut 2.776 share 0.0505
sigma 50 cut 4.243 share 0.0139
```

Read it line by line:

1. **The spread $\sigma$ does not matter.** Both worlds give the same shares, because $s$ grows and shrinks along with the data. So one table of cutoffs works for any units.
2. **1.96 is the wrong cutoff here.** About 12% of null samples go beyond it, not 5%. Sometimes $s$ comes out too small by luck, which makes t large.
3. **2.776 gives 5%.** This is the t table value for $n - 1 = 4$ degrees of freedom.
4. **The p-value for the bags** is the share at least as extreme as 4.24. The simulation says 0.0139 and the exact t distribution says 0.013. The small gap is Monte Carlo error.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" style="max-width:100%;height:auto">  
<title>t null distribution with 4 degrees of freedom versus the normal curve (svg_diagram)</title>  
<polygon points="30,200 30,199 44,199 58,198 71,198 85,197 99,197 113,196 127,195 140,194 154,192 168,189 168,200" fill="currentColor" fill-opacity="0.35" />  
<polygon points="512,200 512,189 526,192 540,194 553,195 567,196 581,197 595,197 609,198 622,198 636,199 650,199 650,200" fill="currentColor" fill-opacity="0.35" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="30,199 46,199 61,198 76,198 92,197 108,196 123,195 138,194 154,192 170,189 185,185 200,180 216,172 232,162 247,148 262,131 278,110 294,87 309,65 324,48 340,42 356,48 371,65 386,87 402,110 418,131 433,148 448,162 464,172 480,180 495,185 510,189 526,192 542,194 557,195 572,196 588,197 604,198 619,198 634,199 650,199" />  
<polyline fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" points="30,200 46,200 61,200 76,200 92,200 108,200 123,200 138,199 154,198 170,196 185,193 200,187 216,177 232,164 247,146 262,123 278,98 294,74 309,52 324,38 340,32 356,38 371,52 386,74 402,98 418,123 433,146 448,164 464,177 480,187 495,193 510,196 526,198 542,199 557,200 572,200 588,200 604,200 619,200 634,200 650,200" />  
<line x1="30" y1="200" x2="650" y2="200" stroke="currentColor" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="168" y="218">−2.776</text><text x="340" y="218">0</text><text x="512" y="218">2.776</text>  
<text x="100" y="175">2.5% of area</text><text x="580" y="175">2.5% of area</text>  
<text x="340" y="240">solid: t with 4 df (heavier tails) · dashed: normal</text>  
</g>  
</svg>

**Conclusion.** Since $4.24 > 2.776$, reject $H_0$. The matching 95% interval is $103 \pm 2.776 \times 0.707 = [101.0,\ 105.0]$ g. It leaves out 100, which agrees with the test (test inversion: the interval holds the values you would not reject).

#### Part 3: Pairs become one list of differences

Back to heart rates. **Paired differences** are one number per pair: $d = \text{after} - \text{before}$. After subtracting, you have a single list and a claimed value of 0 ("no average change"). That is a one-sample t-test again.

| Person | Before | After | $d$ | $d - \bar d$ | Squared |
| --- | --- | --- | --- | --- | --- |
| 1 | 58 | 52 | −6 | −3 | 9 |
| 2 | 84 | 82 | −2 | 1 | 1 |
| 3 | 66 | 61 | −5 | −2 | 4 |
| 4 | 91 | 90 | −1 | 2 | 4 |
| 5 | 72 | 68 | −4 | −1 | 1 |
| 6 | 63 | 65 | 2 | 5 | 25 |
| 7 | 78 | 75 | −3 | 0 | 0 |
| 8 | 69 | 64 | −5 | −2 | 4 |

- **Mean difference:** $\bar d = -24/8 = -3$.
- **SD of differences:** $s_d = \sqrt{48/7} = 2.619$.
- **Estimated SE of $\bar d$:** $2.619/\sqrt{8} = 0.926$.
- **t statistic:** $t = (-3 - 0)/0.926 = -3.24$.
- **Degrees of freedom:** $8 - 1 = 7$, because there are 8 differences (not 16 readings). The cutoff is 2.365.
- **Result:** $|t| = 3.24 > 2.365$, $p \approx 0.014$, and the 95% interval is $[-5.19,\ -0.81]$ beats.

The picture below shows why this works. The raw readings are widely spread, while the differences on the same scale are tightly packed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" style="max-width:100%;height:auto">  
<title>Widely spread paired readings collapse into tightly packed differences (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.5">  
<line x1="164" y1="55" x2="86" y2="95" /><line x1="502" y1="55" x2="476" y2="95" /><line x1="268" y1="55" x2="203" y2="95" /><line x1="593" y1="55" x2="580" y2="95" /><line x1="346" y1="55" x2="294" y2="95" /><line x1="229" y1="55" x2="255" y2="95" /><line x1="424" y1="55" x2="385" y2="95" /><line x1="307" y1="55" x2="242" y2="95" />  
</g>  
<g fill="currentColor">  
<circle cx="164" cy="55" r="5" /><circle cx="502" cy="55" r="5" /><circle cx="268" cy="55" r="5" /><circle cx="593" cy="55" r="5" /><circle cx="346" cy="55" r="5" /><circle cx="229" cy="55" r="5" /><circle cx="424" cy="55" r="5" /><circle cx="307" cy="55" r="5" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="86" cy="95" r="5" /><circle cx="476" cy="95" r="5" /><circle cx="203" cy="95" r="5" /><circle cx="580" cy="95" r="5" /><circle cx="294" cy="95" r="5" /><circle cx="255" cy="95" r="5" /><circle cx="385" cy="95" r="5" /><circle cx="242" cy="95" r="5" />  
</g>  
<line x1="60" y1="175" x2="620" y2="175" stroke="currentColor" />  
<line x1="340" y1="150" x2="340" y2="190" stroke="currentColor" stroke-dasharray="4 3" />  
<g fill="currentColor">  
<circle cx="262" cy="175" r="5" /><circle cx="314" cy="175" r="5" /><circle cx="275" cy="175" r="5" /><circle cx="327" cy="175" r="5" /><circle cx="288" cy="175" r="5" /><circle cx="366" cy="175" r="5" /><circle cx="301" cy="175" r="5" /><circle cx="275" cy="163" r="5" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="340" y="25">Raw readings, 52 to 91: filled = before, hollow = after, line = same person</text>  
<text x="340" y="140">Differences d, −6 to +2, drawn at the same scale</text>  
<text x="340" y="207">0 (no change)</text><text x="262" y="207">−6</text><text x="366" y="207">+2</text>  
</g>  
</svg>

> **Misconception: "Before and after readings are two independent groups."** They are not. Person 4 is high both times and person 1 is low both times, so knowing one reading tells you a lot about the other. Shuffling all 16 labels ignores this and gives $p \approx 0.63$ for the same data.

#### Part 4: The same question by sign flipping

If the program does nothing, a person's two readings could just as easily have carried swapped labels. Swapping them turns $d = -6$ into $d = +6$. So the **sign-flip test** is label shuffling done *inside each pair*: keep the sizes of the differences, try every pattern of plus and minus signs, and see how often the result is as extreme as the real one.

1. There are $2^8 = 256$ sign patterns.
2. The sizes are 6, 2, 5, 1, 4, 2, 3, 5, totalling 28. The observed sum is $-24$.
3. "As extreme" means a sum of $-24$ or lower, or $+24$ or higher.
4. To reach $-24$ or lower, the sizes given a plus sign can total at most 2, because $28 - 2 \times 2 = 24$.
5. Only four choices do that: no plus signs, plus on the 1, plus on the first 2, or plus on the second 2.
6. The high side mirrors this with four more, so $p = 8/256 = 0.031$.

Every pattern was counted, so no add-one correction is needed. With *random* flips you would use $(\text{hits}+1)/(\text{flips}+1)$.

**The assumption.** The sign-flip test requires that, under the null, the differences are **symmetric** about 0: a difference of $+6$ is as likely as $-6$, and likewise for every size. It does not require a normal curve.

The t-test ($p = 0.014$) and the sign-flip test ($p = 0.031$) agree on rejecting at 0.05. Their p-values differ because they build "what chance does" from different assumptions.

```mermaid
flowchart TD
    A["Numbers and a question about a mean"] --> B{"Does each reading have one real partner?"}
    B -- "Yes: same person or item" --> C["Subtract within pairs<br/>claimed value = 0"]
    B -- "No: a single list" --> D["Keep the list<br/>claimed value = mu0"]
    B -- "No: two unrelated groups" --> E["Do not pair them<br/>shuffle group labels"]
    C --> F["One list of n numbers"]
    D --> F
    F --> G["t-test<br/>df = n - 1<br/>exact if data are normal"]
    F --> H["Sign-flip test on value minus claim<br/>needs symmetry under the null"]
```

### Faded Example

Seven people's typing speed (words per minute) was measured before and after a week of practice. Fill in each blank before opening the key.

| Person | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Before | 38 | 52 | 45 | 61 | 33 | 70 | 48 |
| After | 43 | 56 | 44 | 67 | 36 | 77 | 52 |

> [!question] Fill the missing steps
>
> 1. Null hypothesis: the mean difference (after − before) is ____.
> 2. Differences: 5, 4, ____, ____, ____, ____, ____.
> 3. $\bar d = $ ____.
> 4. The squared deviations total 40, so $s_d = $ ____.
> 5. SE $= $ ____ and $t = $ ____.
> 6. df $= $ ____. The cutoff for this df is 2.447, so you ____.
> 7. Sign-flip: the sizes total 30 minus ____. Count the patterns at least as extreme and give $p$.

> [!check]- Answer & Why
>
> 1. **0.** "Practice changed nothing on average."
> 2. 5, 4, **−1, 6, 3, 7, 4**. Keep the minus sign, because direction carries the information.
> 3. $28/7 = $ **4**.
> 4. $\sqrt{40/6} = $ **2.582**. Divide by $n-1 = 6$.
> 5. SE $= 2.582/\sqrt{7} = $ **0.976**, and $t = 4/0.976 = $ **4.10**.
> 6. df $= $ **6** (seven pairs, minus one). $4.10 > 2.447$, so **reject** $H_0$ ($p \approx 0.006$).
> 7. The sizes are 5, 4, 1, 6, 3, 7, 4, which total **30** (nothing to subtract). The observed sum is 28. To be that extreme on the high side, the sizes given a minus sign can total at most 1: either none, or just the 1. That is 2 patterns, plus 2 mirror images, so $p = 4/128 = $ **0.031**.
>
> **What you may say:** average speed was higher after the week, with a 95% interval of $4 \pm 2.447 \times 0.976 = [1.6,\ 6.4]$ words per minute. **What you may not say:** that the practice caused it. The test detects a change and is silent about its source.

### Boundary Conditions & Failure Modes

#### "t-tests cannot be used on small samples" is false

William Gosset, publishing as "Student" in 1908, developed the t distribution for small samples. The bag example used 5 observations, and the simulation showed that 5% of null samples fell beyond the cutoff, as intended. Small samples pay through a higher cutoff (2.776 at $n=5$), which makes intervals wider. What small samples *do* make important is the shape of the data.

#### Strong skew with few observations

The t distribution is exact for independent draws from a normal population and only approximate otherwise. Repeating the simulation with a strongly right-skewed population, with the null still true:

| $n$ | Share beyond the cutoff (target 0.05) | Low side | High side |
| --- | --- | --- | --- |
| 5 | 0.118 | 0.113 | 0.004 |
| 50 | 0.064 | 0.055 | 0.009 |

At $n=5$ the advertised 5% is really about 12%. More data helps, but slowly.

#### One wild value

| Differences | $t$ | t-test $p$ | Sign-flip $p$ |
| --- | --- | --- | --- |
| 2, 3, 2, 3, 2 | 9.80 | 0.0006 | 0.0625 |
| 2, 3, 2, 3, 2, 40 | 1.38 | 0.23 | 0.031 |

Adding a large *positive* value made the t-test weaker, because it inflated $s$ by more than it raised the mean. Check whether the 40 is a recording error. Do not delete it just because it is inconvenient.

#### Other limits

- **Sign-flip has a floor.** With $n$ nonzero differences, the smallest two-sided p is $2/2^n$. At $n=5$ that is 0.0625, so it can never reach 0.05. The bag data hit this floor (all five above 100), while the t-test gave 0.013 by leaning on the normal assumption.
- **Symmetry can fail.** Suppose differences are $+1$ with probability 0.9 and $-9$ with probability 0.1. The mean is 0, but the shape is lopsided, so flipping signs does not imitate this null world.
- **The observations or pairs must be independent.** Eight readings from one person are not eight people. Repeats that resemble each other shrink the effective sample size.
- **A p-value is not the chance that $H_0$ is true.** It is computed *assuming* $H_0$.
- **Failing to reject does not show "no change".** Read the interval to see which values remain plausible.
- **A small p does not mean a large or useful change.** Report $\bar d$ and its interval in real units.

### Exit Check (Unassisted Problem & Transfer)

Cutoffs you may need: df 5 → 2.571, df 8 → 2.306.

> [!question] Problem 1: the waiting room  
> A clinic says its average wait is 20 minutes. Nine visits give $\bar x = 23$ and $s = 4.5$. Test the claim, give a 95% interval, and write a one-sentence conclusion. Then say what would happen if you used 1.96 as the cutoff.

> [!check]- Answer & Why
>
> - SE $= 4.5/\sqrt{9} = 1.5$, and $t = (23-20)/1.5 = 2.00$ with 8 df.
> - $2.00 < 2.306$, so **fail to reject** ($p \approx 0.081$).
> - Interval: $23 \pm 2.306 \times 1.5 = [19.5,\ 26.5]$ minutes.
> - **Conclusion:** these visits do not rule out a 20-minute average, but they are also compatible with an average above 26 minutes.
> - With 1.96 you would wrongly reject. That cutoff treats $s$ as if it were the known $\sigma$ and ignores the extra uncertainty from estimating it with 9 values.

> [!question] Problem 2: reaction times  
> Six people's reaction times in milliseconds, before and after a new warm-up:
>
| Person | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Before | 251 | 230 | 268 | 245 | 290 | 238 |
| After | 242 | 233 | 261 | 246 | 279 | 237 |
>
> (a) Run the t-test and give the interval. (b) A script made 9,999 random sign flips, and 2,223 had a mean at least as far from 0 as the real one. Give the p-value. (c) State what the evidence supports.

> [!check]- Answer & Why  
> **(a)** $d = -9, 3, -7, 1, -11, -1$ and $\bar d = -4$. The squared deviations total 166, so $s_d = \sqrt{166/5} = 5.76$. SE $= 5.76/\sqrt{6} = 2.35$ and $t = -1.70$ with 5 df. Since $1.70 < 2.571$, fail to reject ($p \approx 0.15$). The interval is $[-10.0,\ 2.0]$ ms.
>
> **(b)** $p = (2223+1)/(9999+1) = 0.222$. Adding one counts the real arrangement and prevents a reported p of zero.
>
> **(c)** The data do not establish a change. They fit anything from about 10 ms faster to 2 ms slower, so "the warm-up does nothing" is not supported either. The two p-values differ, but both methods fail to reject.

> [!question] Transfer: pair or not?  
> **Case A.** Twelve runners each wear sole type X on one shoe and type Y on the other. Wear is measured on both shoes.
>
> **Case B.** An analyst has test scores from 10 students in one class and 10 different students in another. She sorts both lists by name, subtracts row by row, and runs a paired t-test.
>
> For each, is pairing right? Say what you would do.

> [!check]- Answer & Why  
> **Case A: pair.** Nothing is "before" or "after", but both shoes share one runner's weight, stride and distance. Compute $d = X - Y$ for each runner and test against 0 with 11 df, or flip signs.
>
> **Case B: do not pair.** Row 1 of one class has no real link to row 1 of the other. A different sort order would give different differences and possibly a different conclusion. With unrelated groups, shuffle the class labels across all 20 scores.
>
> **The rule:** pairing comes from how the data were collected, not from two lists having equal length.

### Retention Anchors

**Decision triggers**

- One list and a claimed mean → one-sample t.
- "Same person, item or matched set, measured twice" → subtract first, then one-sample t on $d$ against 0.
- Small n and doubts about the normal shape, but symmetry is believable → sign-flip.

**Invariants**

- $t = (\text{mean} - \text{claimed value}) / (s/\sqrt{n})$
- $n$ counts observations or **pairs**, and df $= n-1$.
- The null distribution describes a world where $H_0$ is true.

**Error traps**

| Trap | Correction |
| --- | --- |
| Treating paired readings as two groups | Difference them first |
| Using 1.96 with an estimated $s$ and small $n$ | Use the t cutoff |
| "Too small a sample for a t-test" | Size is allowed; check what you know about shape |
| "Sign-flip assumes nothing" | It assumes symmetry and independent pairs |
| "$p = 0.014$, so 1.4% chance of no effect" | p is computed assuming no effect |
| "Significant, so the program caused it" | The test shows a difference, not its cause |
