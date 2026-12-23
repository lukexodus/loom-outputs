## Two Groups: Welch Versus the Shuffle

### Advance Organizer

**Where you are:** Chapter 4 compares formula tests with resampling tests. This unit compares the means of **two separate groups**.

**What you bring:**

- **One-sample and paired t (ch04.it02):** divide an estimate's distance from the null value by its estimated standard error, then find the tail area under a t curve.
- **Label shuffling (ch03.it03):** mix the group labels many times and count how often the fake difference is at least as extreme as the real one.
- **1/√n (ch01.it06):** a mean's **standard error** (SE), its typical wobble from sample to sample, is $\sigma/\sqrt{n}$, estimated by $s/\sqrt{n}$.

**Problem solved:** Both group means wobble. How much does their *difference* wobble, and when do the formula and the shuffle tell different stories?

**New ideas:** standard error of a difference, Welch's t-test, Cohen's d.

### Entry Prediction

> [!question] Commit before reading on  
> Two **independent** groups (nothing in one group affects or pairs with anything in the other) have mean SEs of 3 ms and 4 ms. Is the SE of the difference between the means **7 ms**, **5 ms**, or **1 ms**? Write your choice and one reason.

> [!check]- Answer & Why  
> **5 ms.** Variances (squared SEs) add for independent quantities: $3^2 + 4^2 = 25$, and $\sqrt{25} = 5$.
>
> **7** would require both means to miss by their full amounts in opposite directions every time. Independent errors sometimes partly cancel.
>
> **1** comes from subtracting. Subtracting one noisy number from another does not remove noise, because an error in *either* one moves the result.

### Concrete-to-Abstract Model

**Grounded case.** Group 1's mean has SE 3 and Group 2's has SE 4.

| Quantity | Group 1 | Group 2 | Difference |
| --- | --- | --- | --- |
| SE | 3 | 4 | $\sqrt{25} = 5$ |
| Variance (SE²) | 9 | 16 | $9 + 16 = 25$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 190" width="360" role="img">  
<title>(svg_diagram) Independent standard errors combine like the sides of a right triangle</title>  
<path d="M60 150 L220 150 L220 30 Z" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M208 150 L208 138 L220 138" fill="none" stroke="currentColor" />  
<text x="140" y="172" text-anchor="middle" fill="currentColor" font-size="14">SE₂ = 4</text>  
<text x="230" y="95" fill="currentColor" font-size="14">SE₁ = 3</text>  
<text x="128" y="78" text-anchor="end" fill="currentColor" font-size="14">SE of difference = 5</text>  
<text x="180" y="18" text-anchor="middle" fill="currentColor" font-size="12">(svg_diagram) squares add, lengths do not</text>  
</svg>

This is the same arithmetic as the length of a vector with two perpendicular (orthogonal) parts.

**The invariant.** For two independent groups with means $\bar{x}_1, \bar{x}_2$, standard deviations $s_1, s_2$ and sizes $n_1, n_2$:

$$
SE_{\text{diff}} = \sqrt{\underbrace{\frac{s_1^2}{n_1}}_{a} + \underbrace{\frac{s_2^2}{n_2}}_{b}}
$$

**Welch's t-test** uses this SE, so each group keeps its own spread:

$$
t = \frac{\bar{x}_1 - \bar{x}_2}{SE_{\text{diff}}}, \qquad df = \frac{(a+b)^2}{\dfrac{a^2}{n_1-1} + \dfrac{b^2}{n_2-1}}
$$

Here $df$ (degrees of freedom) selects which t curve to use. Think of it as how much information you have for estimating the SE. When one noisy, small group dominates $a+b$, $df$ drops toward that group's $n-1$. It is usually not a whole number, which is fine.

```mermaid
flowchart TD
    G1["Group 1: mean, s1, n1"] --> A["a = s1² / n1"]
    G2["Group 2: mean, s2, n2"] --> B["b = s2² / n2"]
    A --> SE["SE = √(a + b)"]
    B --> SE
    G1 --> D["difference of means"]
    G2 --> D
    D --> T["t = difference / SE"]
    SE --> T
    A --> DF["Welch df"]
    B --> DF
    T --> P["p-value from t curve"]
    DF --> P
```

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: a small, noisy group

You time a server under two builds, using separate, independent requests. The data are invented for teaching.

| Build | Requests $n$ | Mean (ms) | SD $s$ (ms) |
| --- | --- | --- | --- |
| New | 8 | 218 | 30 |
| Old | 32 | 200 | 10 |

The **null hypothesis** is that the two true means are equal. The alternative is that they differ (two-sided).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Raw difference | $218 - 200 = 18$ ms | This is the quantity you care about, in real units. |
| 2. Each variance of a mean | $a = 900/8 = 112.5$, $b = 100/32 = 3.125$ | Spread and size both matter. |
| 3. Combine | $\sqrt{115.625} = 10.75$ ms | Independent variances add. |
| 4. Test statistic | $t = 18/10.75 = 1.67$ | The gap is 1.67 SEs. |
| 5. Welch df | $115.625^2 / (112.5^2/7 + 3.125^2/31) = 7.4$ | Almost all the uncertainty comes from 8 requests. |
| 6. p-value and 95% interval | $p = 0.136$; $18 \pm 2.34 \times 10.75 = (-7.2,\ 43.2)$ ms | 2.34 is the critical t value for df = 7.4. |

**Conclusion:** we fail to reject equal means. This does **not** show the builds are equally fast. The interval allows a new build that is slightly faster or about 43 ms slower (ch03.it04: silence is not evidence of no effect).

#### Cohen's d: the gap measured in standard deviations

**Cohen's d** is a unit-free effect size. It divides the difference by a typical within-group SD, called the **pooled SD**, which is a size-weighted average of the two variances, then square-rooted:

$$
s_p = \sqrt{\frac{(n_1-1)s_1^2 + (n_2-1)s_2^2}{n_1+n_2-2}}, \qquad d = \frac{\bar{x}_1 - \bar{x}_2}{s_p}
$$

Here $s_p = \sqrt{(7 \times 900 + 31 \times 100)/38} = 15.7$ ms, so $d = 18/15.7 = 1.14$.

By Cohen's rough conventions (0.2 small, 0.5 medium, 0.8 large), this is large. Those labels cannot tell you whether 18 ms matters to your users. Also, d is an **estimate** from noisy data, and large does not mean certain.

**Report both:** "New build averaged 18 ms slower (218 vs 200 ms; Welch 95% interval −7 to 43 ms; p = 0.14; d = 1.14, pooled SD 15.7 ms, group SDs 30 and 10)."

#### Misconception 1: "The two standard errors add directly"

> [!question] Diagnose it  
> In the worked example, the two SEs are $30/\sqrt{8} = 10.61$ and $10/\sqrt{32} = 1.77$. A classmate reports $SE_{\text{diff}} = 12.38$. What went wrong, and which way does it push $t$?

> [!check]- Answer & Why  
> They added lengths instead of squared lengths. The correct value is $\sqrt{10.61^2 + 1.77^2} = 10.75$. Their SE is too big, so $t$ is too small (1.45 instead of 1.67). The error is largest when the two SEs are similar, as in 3 and 4.

#### Misconception 2: "The equal-variance t-test is the safe default"

The **equal-variance** (or **pooled**) t-test assumes both groups have the same true spread. It uses $s_p$ for both:

$$
SE_{\text{pooled}} = s_p\sqrt{\tfrac{1}{n_1} + \tfrac{1}{n_2}}, \qquad df = n_1 + n_2 - 2
$$

On the worked data, $SE_{\text{pooled}} = 6.22$, $t = 2.90$, $df = 38$, $p = 0.006$, and the 95% interval is $(5.4,\ 30.6)$.

The data are the same, yet the conclusion flips. The 32 quiet requests dominate $s_p$, so the formula treats the 8 noisy requests as if they were quiet too. A coverage experiment below shows that this interval is far too narrow.

#### Faded Example: swap which group is noisy

| Build | $n$ | Mean | SD |
| --- | --- | --- | --- |
| New | 8 | 218 | **10** |
| Old | 32 | 200 | **30** |

> [!question] Fill in the blanks
>
> 1. $a = \_\_\_$, $b = \_\_\_$
> 2. $SE_{\text{diff}} = \_\_\_$
> 3. $t = \_\_\_$
> 4. Predict: will the pooled test give a **smaller** or **larger** p than Welch? Why?

> [!check]- Answer & Why
>
> 1. $a = 100/8 = 12.5$, $b = 900/32 = 28.125$.
> 2. $\sqrt{40.625} = 6.37$ ms.
> 3. $t = 18/6.37 = 2.82$ (Welch df = 34.5, p = 0.008, interval 5.1 to 30.9 ms).
> 4. **Larger.** The big noisy group dominates $s_p$, so the pooled formula treats the small quiet group as noisy. Its SE is 10.84 instead of 6.37, giving $t = 1.66$ and $p = 0.105$.
>
> Also, $s_p = 27.4$ here, so $d = 0.66$. The raw gap is still 18 ms, but d changed from 1.14 because the "ruler" changed. This is why d never replaces the raw difference.

#### Runnable experiment: where does the shuffle land?

Case C uses equal group sizes (20 and 20) with SDs 30 and 10. Each list has the stated mean and SD (to rounding).

```python
import random
from statistics import mean, variance
from math import sqrt
from scipy.stats import t as t_curve   # used only for areas under t curves

quiet32 = [178,184,185,188,188,191,192,193,193,196,196,196,197,198,199,200,
           200,202,202,203,204,204,205,206,207,207,210,211,212,214,217,222]
noisy32 = [135,150,157,163,167,171,175,179,180,185,187,189,192,194,196,199,
           201,204,206,208,211,213,217,218,222,225,229,233,236,243,250,265]
noisy8  = [172,190,204,213,223,233,243,266]
quiet8  = [203,208,214,216,219,225,225,234]
noisy20 = [159,175,183,189,195,200,204,208,213,216,
           220,224,228,232,236,241,246,253,261,277]
quiet20 = [180,186,188,191,192,194,195,197,199,200,
           200,202,203,205,206,207,209,212,214,220]

def welch(x, y):
    a, b = variance(x)/len(x), variance(y)/len(y)
    t = (mean(x) - mean(y)) / sqrt(a + b)
    df = (a + b)**2 / (a*a/(len(x)-1) + b*b/(len(y)-1))
    return t, df, 2*t_curve.sf(abs(t), df)

def pooled(x, y):
    n, m = len(x), len(y)
    sp2 = ((n-1)*variance(x) + (m-1)*variance(y)) / (n+m-2)
    t = (mean(x) - mean(y)) / sqrt(sp2 * (1/n + 1/m))
    return t, n+m-2, 2*t_curve.sf(abs(t), n+m-2)

def shuffle_p(x, y, reps=20000, seed=7):
    rng = random.Random(seed)
    seen = abs(mean(x) - mean(y))
    pool, n, hits = x + y, len(x), 0
    for _ in range(reps):
        rng.shuffle(pool)
        fake = sum(pool[:n])/n - sum(pool[n:])/(len(pool)-n)
        hits += abs(fake) >= seen - 1e-9
    return (hits + 1) / (reps + 1)          # add-one Monte Carlo p

cases = [("A small group noisy", noisy8, quiet32),
         ("B large group noisy", quiet8, noisy32),
         ("C equal sizes      ", noisy20, quiet20)]
for name, new, old in cases:
    w, p, s = welch(new, old), pooled(new, old), shuffle_p(new, old)
    print(f"{name} | Welch t={w[0]:.2f} df={w[1]:.1f} p={w[2]:.3f}"
          f" | pooled t={p[0]:.2f} df={p[1]} p={p[2]:.3f} | shuffle p={s:.3f}")
```

**Output:**

```text
A small group noisy | Welch t=1.67 df=7.4 p=0.136 | pooled t=2.90 df=38 p=0.006 | shuffle p=0.008
B large group noisy | Welch t=2.82 df=34.5 p=0.008 | pooled t=1.66 df=38 p=0.105 | shuffle p=0.106
C equal sizes       | Welch t=2.55 df=23.2 p=0.018 | pooled t=2.55 df=38 p=0.015 | shuffle p=0.014
```

**Why the shuffle sides with pooled.** Shuffling deals all the values from one pot. Every fake group gets a similar mix of noisy and quiet values, so the shuffled world has **equal spreads**. In Case A, the shuffled differences have SD about 6.8 ms, while Welch estimates 10.75 ms for the real wobble. The shuffle makes 18 ms look more surprising than it should as evidence about **means**.

The shuffle's null is **exchangeability**: the labels do not matter at all, including for spread. That is a stronger claim than "the means are equal."

**Why Case C agrees.** When $n_1 = n_2 = n$, both formulas reduce to $\sqrt{(s_1^2+s_2^2)/n}$. The two t values are identical, and only the df differs.

#### Coverage check: which interval keeps its promise?

This simulation knows the true difference (zero) and counts how often each 95% interval contains it.

```python
import numpy as np
from scipy.stats import t as tc
rng = np.random.default_rng(2026); R = 100000
for n1,s1,n2,s2 in [(8,30,32,10),(8,10,32,30),(20,30,20,10),(8,20,32,20)]:
    x = rng.normal(0,s1,(R,n1)); y = rng.normal(0,s2,(R,n2))   # one row = one study
    d = x.mean(1) - y.mean(1)
    v1 = x.var(1,ddof=1); v2 = y.var(1,ddof=1)
    a, b = v1/n1, v2/n2
    df = (a+b)**2 / (a*a/(n1-1) + b*b/(n2-1))
    cw = np.mean(np.abs(d) <= tc.ppf(.975,df)*np.sqrt(a+b))
    sp = ((n1-1)*v1 + (n2-1)*v2) / (n1+n2-2)
    cp = np.mean(np.abs(d) <= tc.ppf(.975,n1+n2-2)*np.sqrt(sp*(1/n1+1/n2)))
    print(f"n={n1},{n2} sd={s1},{s2} | Welch {cw:.3f} | pooled {cp:.3f}")
```

**Output:**

```text
n=8,32 sd=30,10 | Welch 0.949 | pooled 0.740
n=8,32 sd=10,30 | Welch 0.949 | pooled 0.998
n=20,20 sd=30,10 | Welch 0.949 | pooled 0.944
n=8,32 sd=20,20 | Welch 0.948 | pooled 0.950
```

The pooled "95%" interval can cover only 74% of the time (too narrow), or 99.8% (needlessly wide). Welch stays near 95% in all four setups. When spreads really are equal, choosing Welch costs very little. **Use Welch by default for comparing two independent means.**

#### Map of agreement

| True spreads | Group sizes | Pooled and raw shuffle, compared with Welch |
| --- | --- | --- |
| Equal | Any | Close agreement |
| Unequal | Equal | Close agreement |
| Unequal | **Smaller** group is noisier | p tends to be **too small** |
| Unequal | **Larger** group is noisier | p tends to be **too large** |

#### A repair for the shuffle, and a p-value trap

You can shuffle the **Welch t** instead of the raw difference, so each fake result is divided by its own SE. Add this to the first script:

```python
def welch_t(x, y):
    return (mean(x)-mean(y)) / sqrt(variance(x)/len(x) + variance(y)/len(y))

def shuffle_t_p(x, y, reps=20000, seed=7):
    rng = random.Random(seed)
    seen = abs(welch_t(x, y))
    pool, n, hits = x + y, len(x), 0
    for _ in range(reps):
        rng.shuffle(pool)
        hits += abs(welch_t(pool[:n], pool[n:])) >= seen - 1e-9
    return (hits + 1) / (reps + 1)

for name, new, old in cases:
    print(name, "shuffle of Welch t:", round(shuffle_t_p(new, old), 3))
```

This gives **0.122** (A), **0.014** (B) and **0.014** (C), much closer to Welch. It is an approximation for testing equal means with unequal spreads, more trustworthy with larger groups, and not exact for small ones.

**Trap:** do not run all these tests and report the smallest p. In Case A that would mean picking 0.006 because it looks best. Choose the method before seeing the results. A p-value is also **not** the probability that the means are equal.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without formulas, explain to a teammate why the raw shuffle and Welch disagree in Case A but nearly agree in Case C.

> [!check]- Answer & Why  
> Shuffling spreads the noisy values across both groups. In Case A the real noisy values are concentrated in the group of 8, whose mean is already the least stable. The shuffled world loses that feature and shows too little wobble.
>
> In Case C the groups are the same size, so each contributes with equal weight to the uncertainty. Mixing their spreads gives about the same total wobble. A good answer mentions **both** unequal spread and unequal size.

> [!question] 2. New data: produce the whole analysis  
> Build times come from independent runs on two machines.
>
| Runner | $n$ | Mean (s) | SD (s) |
| --- | --- | --- | --- |
| X | 9 | 52 | 12 |
| Y | 36 | 46 | 6 |
>
> (a) Compute the difference, its SE, and Welch's t.  
> (b) With df ≈ 9, the critical value is 2.26. Give the 95% interval.  
> (c) Compute d.  
> (d) Predict whether the pooled p will be smaller or larger than Welch's.  
> (e) Write a two-sentence conclusion.

> [!check]- Answer & Why  
> (a) Difference = 6 s. $a = 144/9 = 16$ and $b = 36/36 = 1$, so $SE = \sqrt{17} = 4.12$ s and $t = 1.46$ (p ≈ 0.18).
>
> (b) $6 \pm 2.26 \times 4.12 = (-3.3,\ 15.3)$ s.
>
> (c) $s_p = \sqrt{(8 \times 144 + 35 \times 36)/43} = 7.49$ s, so $d = 0.80$.
>
> (d) **Smaller**, because the smaller group is noisier. Pooled p is about 0.037, which understates the uncertainty.
>
> (e) "Runner X averaged 6 s slower than Y (Welch 95% interval −3.3 to 15.3 s, p ≈ 0.18, d = 0.80 with group SDs of 12 and 6). The data do not settle whether the true means differ, and they remain compatible with no gap or a sizeable slowdown."

> [!question] 3. Transfer: where does the method stop?  
> Suppose instead that the **same 9 build jobs** had each been run once on X and once on Y. Should you still use $\sqrt{a+b}$?

> [!check]- Answer & Why  
> **No.** The two measurements of one job are linked (a big job is slow on both), so the groups are not independent. Take each job's X − Y difference and apply the paired t-test from ch04.it02. The simple "variances add" step relies on independence.

### Retention Anchors

**Core primitives**

- SE of a difference: $\sqrt{s_1^2/n_1 + s_2^2/n_2}$.
- Welch's t: difference divided by that SE, with Welch df.
- Cohen's d: difference divided by the pooled SD. Always report it with the raw difference.

**Causal edges**

- Independent errors → variances add, not SEs.
- Pooling unequal spreads with unequal sizes → the wrong SE.
- Shuffling labels → a world with equal spreads.
- Small noisy group → pooled and raw shuffle tend to overstate the evidence. Large noisy group → they tend to understate it.

**Boundary conditions**

- Observations must be independent, both within and between groups.
- Welch is approximate. It relies on the means behaving roughly like normal curves, so small samples with strong skew or extreme values can mislead. With heavy tails that have no mean, comparing means makes no sense.
- Welch handles unequal spreads. It does not repair dependent or badly collected data.

**Next Steps:** ch04.it04 moves from comparing two means to working with tables of counts, again setting a formula beside resampling.
