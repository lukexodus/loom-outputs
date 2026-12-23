## Decoding the Regression Table

### Advance Organizer

**Where you are.** You can fit a line and resample it to see how much the slope moves. This unit shows how a software "regression table" estimates that movement with formulas, and what its columns can and cannot tell you.

**What you need first:**

| Idea | One-sentence refresher |
| --- | --- |
| Resampling a regression | Build many new datasets from the one you have, refit each, and see how much the slope varies. |
| One-sample and paired t-tests | $t$ is (estimate − null value) divided by the estimated standard error, judged against a t curve. |
| Residual | Actual $y$ minus the line's fitted $y$. |
| Signal plus noise | $y = \text{true intercept} + \beta \times x + \text{random noise}$, where $\beta$ (beta) is the unknown true slope. |

A **coefficient** is a fitted number in the line's equation: the intercept or a slope. We write $b$ for the fitted slope, our estimate of $\beta$.

> [!question] Readiness check  
> A line says $\text{time} = 12 + 3 \times \text{distance}$. A 6 km delivery took 17 minutes. What is its residual?

> [!check]- Answer & Why  
> The fitted time is $12 + 3(6) = 30$, so the residual is $17 - 30 = -13$ minutes. The order is actual minus fitted, so a negative value means the point is below the line.

> [!question] Entry Prediction  
> Both studies below model delivery time from distance. In both, a typical miss around the line is about 10 minutes, and distances follow the same pattern.
>
> - Study A: 10 deliveries, slope 3 minutes per km.
> - Study B: 10,000 deliveries, slope 0.2 minutes per km.
>
> Which has the smaller p-value for its slope? In which does distance account for more of the variation in time? Write both answers down.

> [!check]- Answer & Why  
> **B has the far smaller p-value**, but **A's line accounts for far more of the variation**. A huge sample can pin down a tiny slope very precisely. Precision of a slope and closeness of predictions are different things. The numbers appear under Misconception Repair.

### Concrete-to-Abstract Model

#### The case

These are made-up teaching data for 10 deliveries. The computed results below come from running code on them.

| Distance $x$ (km) | 1 | 2 | 3 | 6 | 6 | 6 | 6 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Time $y$ (min) | 12 | 25 | 26 | 17 | 15 | 43 | 26 | 46 | 50 | 40 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" width="100%" role="img">  
<title>(svg_diagram) Delivery times, fitted line and residuals</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M40 15 V200 H345" />  
<path stroke-dasharray="3 3" d="M65 164V155 M90 125V146 M115 122V137 M190 71V155 M265 62V83 M290 50V74 M315 80V65" />  
</g>  
<line x1="65" y1="155" x2="315" y2="65" stroke="`#3b82c4`" stroke-width="2.5" />  
<g fill="currentColor">  
<circle cx="65" cy="164" r="4" /><circle cx="90" cy="125" r="4" /><circle cx="115" cy="122" r="4" /><circle cx="190" cy="149" r="4" /><circle cx="190" cy="155" r="4" /><circle cx="190" cy="71" r="4" /><circle cx="190" cy="122" r="4" /><circle cx="265" cy="62" r="4" /><circle cx="290" cy="50" r="4" /><circle cx="315" cy="80" r="4" />  
</g>  
<g fill="currentColor" font-size="11">  
<text x="60" y="215">1</text><text x="187" y="215">6</text><text x="309" y="215">11</text>  
<text x="150" y="232">distance (km)</text><text x="45" y="20">time (min)</text>  
<text x="20" y="113">30</text><text x="20" y="53">50</text>  
<text x="200" y="180">dashed = residuals</text>  
</g>  
</svg>

#### Simulate first

The fitted slope is 3. Another batch of 10 deliveries would give a different slope. How different? This script answers by simulation, then prints the formula results for comparison. It needs Python with SciPy.

```python
import random, math
from scipy.stats import t as student_t

x = [1, 2, 3, 6, 6, 6, 6, 9, 10, 11]             # distance, km
y = [12, 25, 26, 17, 15, 43, 26, 46, 50, 40]     # time, minutes

def fit(x, y):
    n = len(x); mx = sum(x)/n; my = sum(y)/n
    sxx = sum((v-mx)**2 for v in x)
    b = sum((u-mx)*(v-my) for u, v in zip(x, y))/sxx
    return my - b*mx, b, sxx

a, b, sxx = fit(x, y)
n = len(x); df = n - 2
res = [v - (a + b*u) for u, v in zip(x, y)]
s = math.sqrt(sum(e*e for e in res)/df)
se_b = s/math.sqrt(sxx)
se_a = s*math.sqrt(1/n + (sum(x)/n)**2/sxx)
crit = student_t.ppf(0.975, df)
for name, est, se in [("intercept", a, se_a), ("distance", b, se_b)]:
    t = est/se
    p = 2*student_t.sf(abs(t), df)
    print(f"{name:10s} est={est:.3f} se={se:.3f} t={t:.3f} p={p:.4f} CI=[{est-crit*se:.3f}, {est+crit*se:.3f}]")
sst = sum((v-sum(y)/n)**2 for v in y)
print("s", s, "df", df, "R2", 1-sum(e*e for e in res)/sst, "crit", crit)

random.seed(2026)
B = 100_000
def sd(v):
    m = sum(v)/len(v); return math.sqrt(sum((i-m)**2 for i in v)/(len(v)-1))
def pct(v):
    v = sorted(v); return v[int(0.025*len(v))], v[int(0.975*len(v))]

# permutation test
hits = 0; yy = y[:]
for _ in range(B):
    random.shuffle(yy)
    if abs(fit(x, yy)[1]) >= abs(b) - 1e-9: hits += 1
print("perm p", (hits+1)/(B+1))

# residual bootstrap
rb = []
for _ in range(B):
    ys = [a + b*u + random.choice(res) for u in x]
    rb.append(fit(x, ys)[1])
print("resid boot SE", sd(rb), pct(rb))

# pairs bootstrap
pb = []; skipped = 0
pairs = list(zip(x, y))
while len(pb) < B:
    smp = random.choices(pairs, k=n)
    xs = [p[0] for p in smp]; ys = [p[1] for p in smp]
    if len(set(xs)) == 1: skipped += 1; continue
    pb.append(fit(xs, ys)[1])
print("pairs boot SE", sd(pb), pct(pb), "skipped", skipped)
```

Output:

```plaintext
intercept  est=12.000 se=6.782 t=1.769 p=0.1148 CI=[-3.640, 27.640]
distance   est=3.000 se=1.000 t=3.000 p=0.0171 CI=[0.694, 5.306]
s 10.0 df 8 R2 0.5294117647058824 crit 2.306004135204166
perm p 0.02011979880201198
resid boot SE 0.8928676654903518 (1.26, 4.74)
pairs boot SE 0.8402795372928215 (1.452054794520548, 4.595890410958904) skipped 10
```

#### The regression table

| Term | Estimate | Standard error | t | p | Stars |
| --- | --- | --- | --- | --- | --- |
| Intercept | 12.0 | 6.78 | 1.77 | 0.115 |  |
| Distance | 3.0 | 1.00 | 3.00 | 0.017 | * |

- **Estimate:** the fitted coefficient.
- **Standard error of a coefficient:** the estimated typical amount that coefficient would vary from sample to sample.
- **t:** how many standard errors the estimate is from 0.
- **p:** how often a $t$ at least this far from 0, in either direction, would occur if the true coefficient were 0 and the noise assumptions held.
- **Stars:** shorthand for p. A common convention is `***` below 0.001, `**` below 0.01 and `*` below 0.05.

The intercept row is read the same way, though its standard error uses a different formula (visible in the script). This unit rebuilds the slope row.

#### How the slope row is built

```mermaid
flowchart TD
    D["10 data pairs"] --> L["Fitted slope b = 3"]
    L --> R["Residuals: sum of squares = 800"]
    R -->|"divide by n − 2, then square root"| S["Residual standard error s = 10"]
    X["Spread of x values: 100"] --> SE["Standard error of slope = 1"]
    S --> SE
    L --> T["t = 3"]
    SE --> T
    T -->|"t curve, 8 df"| P["p = 0.017"]
    L --> CI["95% interval: 0.69 to 5.31"]
    SE --> CI
```

**The invariant:** uncertainty about a slope grows with noise around the line and shrinks as the $x$ values give more spread to work with.

### Worked -> Faded Practice + Misconception Repair

#### Step 1: Residual standard error (how big is the noise?)

| $x$ | 1 | 2 | 3 | 6 | 6 | 6 | 6 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fitted | 15 | 18 | 21 | 30 | 30 | 30 | 30 | 39 | 42 | 45 |
| Residual | −3 | 7 | 5 | −13 | −15 | 13 | −4 | 7 | 8 | −5 |
| Squared | 9 | 49 | 25 | 169 | 225 | 169 | 16 | 49 | 64 | 25 |

The squares add to the sum of squared errors, SSE = 800. The **residual standard error**, $s$, is

$$
s=\sqrt{\frac{\text{SSE}}{n-2}}=\sqrt{\frac{800}{8}}=10 \text{ minutes}
$$

- **Why square?** Positive and negative residuals would otherwise cancel.
- **Why $n-2$?** We used the data to choose two numbers, intercept and slope. A line through only 2 points with different $x$ values has zero residuals whatever the noise, so those 2 points reveal nothing about it. This leaves $n-2=8$ degrees of freedom.
- **Why the square root?** It returns the answer to minutes.

Read it as: points typically miss the line by something like 10 minutes.

> [!question] Checkpoint 1  
> SSE = 180 from $n = 22$ points. What is $s$?

> [!check]- Answer & Why  
> $s=\sqrt{180/20}=3$. Divide by 20 because two fitted numbers cost two degrees of freedom.

#### Step 2: Standard error of the slope (how much would $b$ wobble?)

Picture balancing a ruler on two fingers to set its tilt. Fingers far apart hold the tilt steady. Fingers close together let a small bump swing it. Spread-out $x$ values work like widely spaced fingers.

Measure that spread as $S_{xx}=\sum (x_i-\bar x)^2$, the sum of squared distances of the $x$ values from their mean. Here $\bar x = 6$:

$$
S_{xx}=25+16+9+0+0+0+0+9+16+25=100
$$

$$
\text{SE}(b)=\frac{s}{\sqrt{S_{xx}}}=\frac{10}{\sqrt{100}}=1 \text{ minute per km}
$$

- **$s$ on top:** noisier points give a shakier slope.
- **$S_{xx}$ underneath:** wider spread, or more points away from the mean, gives a steadier slope.

**Compare with simulation.** The formula gives 1.00, the residual bootstrap 0.89 and the pairs bootstrap 0.84.

The residual bootstrap has a clear reason to be smaller here. It redraws from the 10 residuals, whose average square is $800/10=80$, while the formula uses $800/8=100$. Since $\sqrt{80/100}\approx 0.89$, this is the divide-by-$n$ shortfall you met with variance.

The pairs bootstrap resamples whole deliveries, so it does not assume equal noise at every distance. With only 10 points it is also a rough estimate. Agreement in general size is reassuring, but none of the three is the true wobble.

> [!question] Checkpoint 2  
> With $s$ unchanged, $S_{xx}$ rises from 100 to 400. What happens to the standard error?

> [!check]- Answer & Why  
> It halves, from $10/10=1$ to $10/20=0.5$. The spread enters through its square root, so four times the $S_{xx}$ buys twice the precision.

#### Step 3: Coefficient t-test

The null hypothesis is $\beta = 0$: distance has no linear link with average time.

$$
t=\frac{b-0}{\text{SE}(b)}=\frac{3}{1}=3
$$

The slope is 3 standard errors from zero. Because $s$ is itself estimated, we use Student's t curve with 8 degrees of freedom. The two-sided p-value is **0.017**.

The permutation test gave **0.020**. It shuffles times across distances and relies on exchangeability (under the null, any time could have gone with any distance). The formula relies on a noise model. Their assumptions differ, so their answers need not match exactly.

**p-value trap:** 0.017 is *not* the probability that the true slope is zero. The calculation starts by assuming it is zero.

#### Step 4: Coefficient interval

The critical value $t^*$ is the cutoff that leaves the middle 95% of the t curve. For 8 degrees of freedom it is 2.306.

$$
b \pm t^*\,\text{SE}(b)=3 \pm 2.306(1) = [0.69,\ 5.31]
$$

These are the slopes that the two-sided 5% test would not reject. "95%" describes the procedure: over repeated samples, with the assumptions true, 95% of such intervals contain $\beta$.

The data are compatible with a modest effect (under 1 minute per km) or a large one (over 5). One star hides that width.

> [!question] Checkpoint 3  
> Does the interval tell you whether the two-sided test of $\beta = 6$ rejects at 5%?

> [!check]- Answer & Why  
> Yes, it rejects, because 6 lies outside [0.69, 5.31]. Check: $t=(3-6)/1=-3$, which is beyond 2.306 in size.

#### Faded practice

A study of 18 people relates practice sessions ($x$) to seconds needed to finish a puzzle ($y$). You are given $b=-0.9$, SSE = 576, $S_{xx}=400$ and $t^*=2.120$.

> [!question] Complete the slope row  
> Degrees of freedom: $18-2=16$.
>
> 1. $s = $ ?
> 2. $\text{SE}(b) = $ ?
> 3. $t = $ ?
> 4. 95% interval = ?
> 5. Interpret the interval with units.

> [!check]- Answer & Why
>
> 1. $s=\sqrt{576/16}=6$ seconds, the size of the noise around the line.
> 2. $\text{SE}(b)=6/\sqrt{400}=0.3$ seconds per session.
> 3. $t=-0.9/0.3=-3$. The sign records direction. The two-sided p is about 0.0085.
> 4. $-0.9 \pm 2.120(0.3) = [-1.54,\ -0.26]$.
> 5. Each extra session goes with a predicted time about 0.26 to 1.54 seconds shorter. This does not by itself show that practice *causes* the difference, unless sessions were randomly assigned.

#### Misconception repair

**Trap 1: "Stars mark the important predictors."**  
**Trap 2: "A smaller p-value means better predictions."**

Return to the entry prediction:

|  | Study A | Study B |
| --- | --- | --- |
| $n$ | 10 | 10,000 |
| Slope (min per km) | 3 | 0.2 |
| Residual standard error | 10 min | 10 min |
| SE of slope | 1.00 | 0.032 |
| p | 0.017 | about $3\times10^{-10}$ |
| Stars | * | *** |
| $R^2$ (share of variation accounted for) | 0.53 | 0.004 |

B earns three stars because its slope is precisely estimated. Yet an extra km changes its prediction by only 12 seconds, and its typical miss is still about 10 minutes.

- **For importance,** look at the slope, its units, its interval and what size of change matters for the decision. Recording distance in metres turns 3 into 0.003 without changing $t$, p or the stars.
- **For closeness of fit,** look at $s$ and $R^2$. These describe the data used to fit the line.

**Trap 3: "Any star is a discovery."** Suppose you test 20 predictors that are all truly unrelated to the outcome, each at 0.05. You should expect 1 false star on average. If the tests are independent, the chance of at least one is $1-0.95^{20}\approx 64\%$.

A Bonferroni correction would require $p < 0.05/20 = 0.0025$. Our 0.017 would not pass if distance had been one of those 20 tries. The Holm correction also controls this family-wise error and is never stricter than Bonferroni.

#### When the formulas break

The formulas assume a straight-line signal and noise that is:

- **independent** from one observation to another,
- **equally spread** at every $x$, and
- **roughly normal**, which matters most when $n$ is small.

I simulated 200,000 datasets at our 10 distances to check the 95% interval:

| Noise used | Intervals containing the true slope |
| --- | --- |
| Normal, spread 10 minutes everywhere | 95.0% |
| Normal, spread 2 minutes at 6 km, rising to 22 minutes at 1 and 11 km | 82.5% |

In the second case the table still prints neat numbers, but "95%" is no longer true. The software does not certify its own assumptions.

In multiple regression (several predictors at once), each row is still estimate, SE, t and p. However, the degrees of freedom are $n$ minus the number of fitted coefficients, and collinearity affects the standard errors. Do not use the one-predictor SE formula there.

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain the cause  
> Two teams each record 10 deliveries with the same noise level. Team P uses distances from 5 to 7 km. Team Q uses distances from 1 to 11 km. Whose slope standard error would you expect to be smaller, and why? Why does $s$ divide by $n-2$?

> [!check]- Answer & Why  
> **Team Q's.** Its distances are more spread out, so $S_{xx}$ is larger. A change of a few minutes in one delivery tilts a line spanning 10 km less than a line spanning 2 km.
>
> We divide by $n-2$ because the line's two coefficients were fitted to the same data. The fitting pulls the line toward the points, leaving $n-2$ degrees of freedom to estimate the noise.

> [!question] 2. Rebuild and judge  
> A café records 6 days of temperature ($x$, °C) and iced drinks sold ($y$). You get $b=4$, SSE = 400, $S_{xx}=25$ and $t^*=2.776$. The p-value is 0.116. Find $s$, the SE, $t$ and the interval. The owner says, "No star, so temperature has no effect." Reply.

> [!check]- Answer & Why  
> $s=\sqrt{400/4}=10$ drinks. $\text{SE}=10/5=2$. $t=4/2=2$. The interval is $4\pm 2.776(2)=[-1.55,\ 9.55]$ drinks per °C.
>
> Failing to reject is not evidence of no effect. The interval includes zero, but also increases of 9 drinks per degree. Six days leave the question open.

> [!question] 3. Transfer  
> An analyst screens 12 predictors of customer spending using 40,000 records. One has $p=0.03$. The model using that predictor has $R^2=0.003$. The report calls it "important, with accurate predictions". What can you defend?

> [!check]- Answer & Why  
> **Neither claim is supported.**
>
> - With 12 tests, the Bonferroni cutoff is $0.05/12\approx0.0042$, and 0.03 does not pass. If all 12 nulls were true and the tests independent, the chance of at least one star would be about 46%.
> - $R^2=0.003$ means the line accounts for 0.3% of the variation in spending. The p-value does not measure predictive accuracy.
> - Importance needs the slope, units, interval and a practically meaningful size. None is given by the p-value.
>
> A defensible statement is that this is an exploratory lead to test on new data, with that predictor chosen in advance.

### Retention Anchors

**Core primitives**

| Quantity | Formula | Question it answers |
| --- | --- | --- |
| Residual standard error | $s=\sqrt{\text{SSE}/(n-2)}$ | How large is the noise around the line? |
| SE of the slope | $s/\sqrt{S_{xx}}$ | How much would the slope vary between samples? |
| t statistic | $b/\text{SE}(b)$ | How many SEs is the slope from zero? |
| Interval | $b\pm t^*\,\text{SE}(b)$ | Which slopes are compatible with the data? |

**Causal edges**

- More noise → larger $s$ → larger SE → wider interval.
- More spread in $x$ → larger $S_{xx}$ → smaller SE.
- Smaller SE with the same slope → larger $t$ in size → smaller p.

**Boundary conditions**

- The formulas lean on a straight-line signal and independent, equal-spread noise, roughly normal at small $n$.
- Stars do not measure importance, predictive accuracy or causation.
- Many tests create more chances for a false star.
- No star does not mean no effect.
