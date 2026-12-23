## Proportions: Exact, z and Simulated

### Advance Organizer

**Where this sits.** You can already state a null hypothesis and read a p-value. This unit applies that to one of the most common kinds of data, a **yes/no count**.

**Three refreshers**

- **p-value:** the share of the null distribution (the results expected if the null hypothesis is true) that is at least as extreme as what you observed.
- **Central limit theorem:** totals and averages of many independent draws tend toward a bell shape, but slowly when the draws are strongly lopsided.
- **Standard error from one sample:** for a proportion, the *estimated* standard error is $\sqrt{\hat p(1-\hat p)/n}$, built from your own data.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| Success | The outcome you are counting. It need not be good news. |
| $n$, $x$ | Number of trials, and number of successes |
| $\hat p = x/n$ | Observed proportion |
| $p_0$ | The proportion the null hypothesis claims |
| Expected successes, failures | $np_0$ and $n(1-p_0)$ |
| Parametric | Gets probabilities from a named formula model with an adjustable number, here $p$ |

**Problem solved.** You have a count, and a claimed rate. Is the count surprising if the claim is true?

**The case.** A town office has had 30% of permit applications returned for correction. After a new checklist, 8 of the next 50 are returned (16%). The scenario is invented for practice.

> [!question] Entry Prediction  
> A **z shortcut** replaces the bars of a count distribution with a smooth bell curve. Compare two cases.
>
> - Case A: $n=50$, $p_0=0.30$, $x=8$
> - Case B: $n=50$, $p_0=0.02$, $x=3$
>
> In which case will the shortcut's p-value be further from the true one, as a proportion of its size? Will the shortcut come out too small or too large? Write down your choice and one reason.

> [!check]- Answer & Why  
> Case B. The shortcut gives 0.043 and the direct calculation gives 0.078, so the shortcut is too small. In case A the values are 0.031 and 0.043.
>
> **Why:** case A expects 15 successes, so its bars form a near-bell. Case B expects only 1, so its bars are piled against zero and a symmetric curve cannot match them. Both cases have the same $n$, so sample size alone does not settle it.

### Concrete-to-Abstract Model

#### 1. Concrete: build the null world

Fix the rules before looking for an answer:

- $H_0$: the return probability is still 0.30.
- $H_1$: it is not 0.30 (two-sided).
- Significance level $\alpha = 0.05$.
- "At least as extreme" means **at least as far from the expected count** as yours. You expect 15 and saw 8, a gap of 7. So counts of 8 or fewer, or 22 or more, qualify.

Now simulate. Make 50 pretend applications, each returned with probability 0.30, and count the returns. Repeat 100,000 times. In the run below, 4,351 repeats were at least 7 away from 15.

$$
p_{\text{sim}} = \frac{4351+1}{100000+1} = 0.0435
$$

#### 2. Representational: bars and curve

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 450" width="100%" role="img" aria-label="Binomial bars with normal curves">  
<title>Bars versus curve (svg_diagram)</title>  
<rect width="640" height="450" fill="#fff" />  
<text x="20" y="16" font-size="14" font-weight="bold" fill="#111">A: n = 50, p₀ = 0.30, expected 15 (curve fits the bars)</text>  
<rect x="84.2" y="179.3" width="19.4" height="0.7" fill="`#d9480f`" />  
<rect x="105.7" y="177.8" width="19.4" height="2.2" fill="`#d9480f`" />  
<rect x="127.2" y="174.2" width="19.4" height="5.8" fill="`#d9480f`" />  
<rect x="148.8" y="166.6" width="19.4" height="13.4" fill="`#d9480f`" />  
<rect x="170.3" y="153.2" width="19.4" height="26.8" fill="`#a5b4c4`" />  
<rect x="191.8" y="132.9" width="19.4" height="47.1" fill="`#a5b4c4`" />  
<rect x="213.4" y="106.7" width="19.4" height="73.3" fill="`#a5b4c4`" />  
<rect x="234.9" y="77.9" width="19.4" height="102.1" fill="`#a5b4c4`" />  
<rect x="256.5" y="52.1" width="19.4" height="127.9" fill="`#a5b4c4`" />  
<rect x="278.0" y="35.1" width="19.4" height="144.9" fill="`#a5b4c4`" />  
<rect x="299.5" y="30.9" width="19.4" height="149.1" fill="`#a5b4c4`" />  
<rect x="321.1" y="40.3" width="19.4" height="139.7" fill="`#a5b4c4`" />  
<rect x="342.6" y="60.2" width="19.4" height="119.8" fill="`#a5b4c4`" />  
<rect x="364.2" y="85.9" width="19.4" height="94.1" fill="`#a5b4c4`" />  
<rect x="385.7" y="112.1" width="19.4" height="67.9" fill="`#a5b4c4`" />  
<rect x="407.2" y="134.9" width="19.4" height="45.1" fill="`#a5b4c4`" />  
<rect x="428.8" y="152.4" width="19.4" height="27.6" fill="`#a5b4c4`" />  
<rect x="450.3" y="164.4" width="19.4" height="15.6" fill="`#d9480f`" />  
<rect x="471.8" y="171.9" width="19.4" height="8.1" fill="`#d9480f`" />  
<rect x="493.4" y="176.1" width="19.4" height="3.9" fill="`#d9480f`" />  
<rect x="514.9" y="178.2" width="19.4" height="1.8" fill="`#d9480f`" />  
<rect x="536.5" y="179.3" width="19.4" height="0.7" fill="`#d9480f`" />  
<polyline points="40,180 50,180 60,180 70,180 80,179 90,179 100,178 110,177 120,176 130,174 140,172 150,169 160,165 170,159 180,153 190,145 200,136 210,125 220,114 230,101 240,88 250,75 260,63 270,52 280,43 290,36 300,31 310,30 320,32 330,36 340,44 350,54 360,65 370,77 380,90 390,103 400,116 410,127 420,137 430,146 440,154 450,160 460,165 470,169 480,172 490,175 500,176 510,178 520,178 530,179 540,179 550,180 560,180 570,180 580,180 590,180 600,180" fill="none" stroke="`#1c4e80`" stroke-width="2" />  
<line x1="40" y1="180" x2="600" y2="180" stroke="#111" />  
<text x="93.8" y="195" font-size="11" text-anchor="middle" fill="#111">5</text>  
<text x="201.5" y="195" font-size="11" text-anchor="middle" fill="#111">10</text>  
<text x="309.2" y="195" font-size="11" text-anchor="middle" fill="#111">15</text>  
<text x="416.9" y="195" font-size="11" text-anchor="middle" fill="#111">20</text>  
<text x="524.6" y="195" font-size="11" text-anchor="middle" fill="#111">25</text>  
<line x1="158.5" y1="44" x2="158.5" y2="180" stroke="#111" stroke-dasharray="4 3" />  
<text x="158.5" y="38" font-size="11" text-anchor="middle" fill="#111">observed 8</text>  
<text x="20" y="231" font-size="14" font-weight="bold" fill="#111">B: n = 50, p₀ = 0.02, expected 1 (curve misses the shape)</text>  
<rect x="195.3" y="259.5" width="45.8" height="135.5" fill="`#a5b4c4`" />  
<rect x="246.2" y="256.7" width="45.8" height="138.3" fill="`#a5b4c4`" />  
<rect x="297.1" y="325.8" width="45.8" height="69.2" fill="`#a5b4c4`" />  
<rect x="348.0" y="372.4" width="45.8" height="22.6" fill="`#d9480f`" />  
<rect x="398.9" y="389.6" width="45.8" height="5.4" fill="`#d9480f`" />  
<rect x="449.8" y="394.0" width="45.8" height="1.0" fill="`#d9480f`" />  
<polyline points="40,395 50,395 60,395 70,395 80,395 90,395 100,394 110,394 120,393 130,392 140,389 150,386 160,381 170,373 180,364 190,351 200,336 210,320 220,302 230,284 240,268 250,255 260,247 270,245 280,248 290,257 300,271 310,287 320,305 330,323 340,339 350,354 360,366 370,375 380,382 390,387 400,390 410,392 420,393 430,394 440,395 450,395 460,395 470,395 480,395 490,395 500,395 510,395 520,395 530,395 540,395 550,395 560,395 570,395 580,395 590,395 600,395" fill="none" stroke="`#1c4e80`" stroke-width="2" />  
<line x1="40" y1="395" x2="600" y2="395" stroke="#111" />  
<text x="65.5" y="410" font-size="11" text-anchor="middle" fill="#111">-3</text>  
<text x="116.4" y="410" font-size="11" text-anchor="middle" fill="#111">-2</text>  
<text x="167.3" y="410" font-size="11" text-anchor="middle" fill="#111">-1</text>  
<text x="218.2" y="410" font-size="11" text-anchor="middle" fill="#111">0</text>  
<text x="269.1" y="410" font-size="11" text-anchor="middle" fill="#111">1</text>  
<text x="320.0" y="410" font-size="11" text-anchor="middle" fill="#111">2</text>  
<text x="370.9" y="410" font-size="11" text-anchor="middle" fill="#111">3</text>  
<text x="421.8" y="410" font-size="11" text-anchor="middle" fill="#111">4</text>  
<text x="472.7" y="410" font-size="11" text-anchor="middle" fill="#111">5</text>  
<text x="523.6" y="410" font-size="11" text-anchor="middle" fill="#111">6</text>  
<text x="574.5" y="410" font-size="11" text-anchor="middle" fill="#111">7</text>  
<line x1="370.9" y1="259" x2="370.9" y2="395" stroke="#111" stroke-dasharray="4 3" />  
<text x="370.9" y="253" font-size="11" text-anchor="middle" fill="#111">observed 3</text>  
<line x1="192.7" y1="245" x2="192.7" y2="395" stroke="#c00" />  
<text x="188.7" y="249" font-size="11" text-anchor="end" fill="#c00">impossible counts</text>  
<text x="20" y="440" font-size="12" fill="#111">Orange bars: counts the exact test adds up. Blue line: normal curve used by the z shortcut.</text>  
</svg>

#### 3. Abstract: one question, three routes

```mermaid
flowchart TD
    H["Null world: n independent trials, each with probability p0"] --> R["Extremeness rule: count at least as far from n·p0 as observed"]
    R --> E["Exact: add the binomial bars"]
    R --> S["Simulated: draw many counts, take the share"]
    R --> Z["z: take the tail area under a bell curve"]
    E --> T["The tail probability itself"]
    S --> M["Estimate of it, with Monte Carlo error"]
    Z --> A["Approximation of it, with approximation error"]
```

**Invariant:** one null model and one extremeness rule define one tail probability. The three methods differ only in how they compute it.

**Exact binomial test.** Add the binomial probability of every qualifying count. Here $\binom{n}{k}$ is the number of ways to choose which $k$ of the $n$ trials succeed.

$$
p_{\text{exact}} = \sum_{|k-np_0|\,\ge\,|x-np_0|} \binom{n}{k}\,p_0^{k}\,(1-p_0)^{n-k}
$$

**Normal approximation to a count.** Pretend the count $X$ follows a normal curve with the same mean and spread as the binomial: mean $np_0$, standard deviation $\sqrt{np_0(1-p_0)}$.

**z statistic for a proportion.** Count how many null standard errors separate $\hat p$ from $p_0$:

$$
z = \frac{\hat p - p_0}{\sqrt{p_0(1-p_0)/n}}
$$

The two-sided p-value is the area under the standard normal curve beyond $-|z|$ and $+|z|$.

**Why $p_0$ and not $\hat p$?** A p-value asks what happens *in the null world*. In that world the rate is known to be $p_0$, so its spread needs no estimating.

#### 4. Run all three

You only need to audit this code. `as_far` is the extremeness rule, and all the simulation and exact lines share it. The `1e-9` stops tiny decimal rounding from excluding a tie.

```python
from math import comb, sqrt, erf
import random

def normal_area_left(z):
    return 0.5 * (1 + erf(z / sqrt(2)))

def three_ways(x, n, p0, runs=100_000, seed=31):
    gap = abs(x - n * p0)

    def as_far(k):
        return abs(k - n * p0) >= gap - 1e-9

    exact = sum(comb(n, k) * p0**k * (1 - p0)**(n - k)
                for k in range(n + 1) if as_far(k))

    z = (x / n - p0) / sqrt(p0 * (1 - p0) / n)
    z_p = 2 * (1 - normal_area_left(abs(z)))

    rng = random.Random(seed)
    hits = 0
    for _ in range(runs):
        k = sum(rng.random() < p0 for _ in range(n))
        if as_far(k):
            hits += 1
    sim_p = (hits + 1) / (runs + 1)

    print(f"x={x} n={n} p0={p0}: exact={exact:.4f} z={z:.2f} "
          f"z_p={z_p:.4f} sim={sim_p:.4f}")

three_ways(8, 50, 0.30)
three_ways(3, 50, 0.02)
```

Output (Python 3.12.3):

```plaintext
x=8 n=50 p0=0.3: exact=0.0433 z=-2.16 z_p=0.0308 sim=0.0435
x=3 n=50 p0=0.02: exact=0.0784 z=2.02 z_p=0.0434 sim=0.0803
```

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: the permit office

| Step | Work | Why this step |
| --- | --- | --- |
| 1. State | $H_0: p=0.30$, $H_1: p\ne0.30$, $\alpha=0.05$, exact method | Choosing first stops the result from choosing for you. |
| 2. Describe | $\hat p = 8/50 = 0.16$ | This is the size of what happened. |
| 3. Check counts | $np_0=15$, $n(1-p_0)=35$ | This tells you whether the shortcut is plausible. |
| 4. Exact | $P(X\le8)+P(X\ge22)=0.0183+0.0251=0.0433$ | Both directions count in a two-sided test. |
| 5. z | $\text{SE}_0=\sqrt{0.30\times0.70/50}=0.0648$, $z=-0.14/0.0648=-2.16$, p = 0.031 | Same question, answered with the curve |
| 6. Simulate | p = 0.0435 | This checks the exact sum by a different route. |

**Conclusion.** If the rate were still 0.30 and applications were independent, a count at least 7 away from 15 would occur with probability about 0.043. That is below 0.05, so reject $H_0$. The observed rate is 14 percentage points lower.

**What it cannot support.** The test does not say *why* the rate differs, or that the checklist did it. Nor does it say the new rate is exactly 16%.

**Why is z smaller here?** Look at bar 8 in picture A. The curve's tail is cut through the *middle* of that bar, while the exact sum takes the whole bar. The same happens at 22. The slight lopsidedness of the bars adds to the mismatch.

#### Worked Example B: the rare event

Same $n=50$, but the claimed rate is 0.02 and you see 3 successes.

1. Expected successes are $50\times0.02=1$. This is a warning before any arithmetic.
2. z route: $\text{SE}_0=\sqrt{0.02\times0.98/50}=0.0198$ and $z=(0.06-0.02)/0.0198=2.02$, giving p = 0.043.
3. Exact route: counts at least 2 away from 1 are 3 or more, since counts below zero cannot occur. So $p = 1-(0.364+0.372+0.186)=0.078$.
4. Decision: the shortcut says reject at 0.05. The exact test says **fail to reject**.

In picture B the curve puts about 16% of its area below zero, on counts that cannot happen.

> [!question] Faded Step  
> A form is claimed to be completed correctly with $p_0=0.95$. In 40 forms, 35 are correct. The exact two-sided p-value is 0.048.
>
> 1. Expected successes = ____ and expected failures = ____
> 2. $\hat p$ = ____ and $\text{SE}_0$ = ____
> 3. $z$ = ____
> 4. z p-value = ____
> 5. Is the shortcut trustworthy here? Why?
>
| $\lvert z\rvert$ | 1.50 | 2.00 | 2.18 | 2.50 |
| --- | --- | --- | --- | --- |
| Two-sided normal area | 0.134 | 0.046 | 0.029 | 0.012 |

> [!check]- Answer & Why
>
> 1. 38 successes and **2 failures**.
> 2. $\hat p=0.875$ and $\text{SE}_0=\sqrt{0.95\times0.05/40}=0.0345$.
> 3. $z=(0.875-0.95)/0.0345=-2.18$.
> 4. About 0.03.
> 5. No. The shortcut gives 0.03 against an exact 0.048.
>
> **Why:** 38 expected successes looks comfortable, but the *smaller* of the two expected counts is what limits the approximation. The bars are squeezed against the ceiling of 40, just as case B's were squeezed against zero. Both methods fall below 0.05 here, but the exact result only barely does.

#### Misconception repair

**"The normal shortcut is equally good for rare events."** It is not. A large $n$ does not rescue it if $p_0$ is tiny, because what matters is $np_0$ and $n(1-p_0)$.

A common screen asks for both to reach a minimum. Penn State's STAT 200 notes require both to be at least 10 ([source](https://online.stat.psu.edu/stat200/lesson/8/8.1/8.1.2/8.1.2.1)), while its STAT 500 notes use 5 ([source](https://online.stat.psu.edu/stat500/book/export/html/557)). The cutoff is a convention. Passing it does not make the shortcut exact. [stat.psu.edu](https://online.stat.psu.edu/stat200/lesson/8/8.1/8.1.2/8.1.2.1)[stat.psu.edu](https://online.stat.psu.edu/stat500/book/export/html/557)

The error also has no guaranteed direction. For a one-sided lower tail with $n=20$, $p_0=0.30$, $x=0$, the exact probability is 0.0008 and the z value is 0.0017, which is *too large*.

**"All three methods must give identical p-values."** They should not.

| Method | Why it can differ | What shrinks the gap |
| --- | --- | --- |
| Exact | It is the reference for this model and rule | Not applicable |
| Simulated | Random draws. The Monte Carlo standard error is about $\sqrt{p(1-p)/\text{runs}}$ | More runs |
| z | A smooth curve stands in for bars | Larger $np_0$ and $n(1-p_0)$, **not** more simulation |

In case B, seed 31 gives 0.0803 against an exact 0.0784. That is a little over two Monte Carlo standard errors, which is on the large side but possible. Seeds 1 to 5 gave values from 0.0774 to 0.0793.

**A software trap.** "Exact two-sided" can use a different extremeness rule. SciPy's `binomtest` adds outcomes that are no more probable than the observed one, within a small rounding tolerance ([source, v1.11.1](https://github.com/scipy/scipy/blob/v1.11.1/scipy/stats/_binomtest.py)). For case A it returns 0.0305, not 0.0433. Its closeness to the z value is no evidence that either rule is the right one. Name your rule when you report. [github](https://github.com/scipy/scipy/blob/v1.11.1/scipy/stats/_binomtest.py)

#### Three p-value traps

- **p = 0.043 is not a 4.3% chance that $H_0$ is true.** It was calculated by *assuming* $H_0$ is true.
- **Do not shop among methods.** Picking z in case B because 0.043 clears 0.05, after seeing 0.078, tilts the report toward a "finding".
- **Do not shop among tests.** If you test many offices and report only the one with a small p-value, say how many you tested. Search long enough among unchanged offices and chance alone can hand you one.

#### Where the resampling methods fit

| Method | Draws from | Answers |
| --- | --- | --- |
| Null simulation (this unit) | A model with $p$ set to $p_0$ | How surprising is my count if $H_0$ holds? |
| Bootstrap | Your own 50 results, with replacement, so centred near $\hat p$ | How much might my estimate vary? |
| Label shuffling | Your data, with group labels mixed | Do groups differ? Here there is one group, so there is nothing to shuffle. |

A raw bootstrap distribution centred near 0.16 is **not** a null distribution for $p_0=0.30$.

**Boundary condition for all three methods.** They assume independent trials with the same success probability. If one applicant files 20 of the 50 forms with the same mistake, the binomial model is wrong, and the exact test is then "exact" only for the wrong model.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] Exit 1: explain the cause  
> For case B, a classmate computes the standard error with $\hat p=0.06$ instead of $p_0=0.02$. Compute their $z$. Then explain why this answers the wrong question.

> [!check]- Answer & Why  
> Their SE is $\sqrt{0.06\times0.94/50}=0.0336$, so $z=0.04/0.0336=1.19$ (p about 0.23, compared with 0.043 using $p_0$).
>
> **Why:** a test measures the data against the spread the *null world* would produce. $\hat p$ describes the data's world, not the null's. Use $\hat p$ when estimating the uncertainty of your estimate, and $p_0$ for this test. Fixing the SE still leaves the rare-event problem: the exact value is 0.078.

> [!question] Exit 2: transfer  
> Study M has $n=2000$, $p_0=0.002$. Study N has $n=40$, $p_0=0.5$, $x=31$.
>
> 1. In which study would you trust the z shortcut more? Why?
> 2. Compute $z$ for study N.

> [!check]- Answer & Why
>
> 1. Study N. It expects 20 successes and 20 failures. Study M has 50 times as many trials but expects only 4 successes.
> 2. $\hat p=0.775$, $\text{SE}_0=\sqrt{0.25/40}=0.0791$, $z=0.275/0.0791=3.48$.
>
> **Why:** the shape of the bars depends on expected counts, not on $n$ alone. Even in study N the methods are not identical (z gives 0.0005, exact gives 0.0007), though both lead to the same decision at 0.05.

> [!question] Exit 3: audit a report  
> A report on $n=500$, $p_0=0.006$, $x=7$ says: "$z=2.32$, p = 0.021. So there is only a 2.1% chance the old rate still holds. With 500 cases the shortcut is fine."
>
> A simulation of 20,000 runs found 659 counts at least as far from expected.
>
> 1. Compute the simulated p-value.
> 2. Find two errors in the report.
> 3. Write a correct conclusion.

> [!check]- Answer & Why
>
> 1. $(659+1)/(20000+1)=0.033$.
> 2. First, a p-value is not the chance that $H_0$ is true. Second, $np_0=3$, so 500 cases do not make the shortcut safe.
> 3. "If the rate were still 0.006 and cases were independent, a count at least this far from 3 would occur with probability about 0.033. At $\alpha=0.05$ we reject that rate. The observed rate is 1.4%, against 0.6%."
>
> **Why:** the simulation builds the count's lopsided shape directly, so it does not depend on a bell curve. Its Monte Carlo standard error is about 0.0013, too small to explain the gap from 0.021. Whether a rise of 0.8 percentage points matters is a practical judgement that the p-value cannot make.

### Retention Anchors

**Core primitives**

- **Exact:** add the null binomial probabilities of all qualifying counts.
- **Simulated:** $(\text{hits}+1)/(\text{runs}+1)$.
- **z:** $(\hat p-p_0)/\sqrt{p_0(1-p_0)/n}$.

**Causal edges**

- Null hypothesis fixes $p_0$ → $p_0$ fixes the null spread → the spread goes in the test's standard error.
- Few expected successes *or* failures → lopsided bars → the bell curve drifts from the exact value.
- More simulation runs → less Monte Carlo error, with no effect on z's approximation error.

**Boundary conditions**

- All three need independent trials with one common probability.
- z needs adequate $np_0$ and $n(1-p_0)$, and any cutoff is only a screen.
- State the method and the two-sided rule before looking at results.

**One sentence to keep:** same null, same extremeness rule, three calculators, and the bell-curve one is weakest when something is rare.
