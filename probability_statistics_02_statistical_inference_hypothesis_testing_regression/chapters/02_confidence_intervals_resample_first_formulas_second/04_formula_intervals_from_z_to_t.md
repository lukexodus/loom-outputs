## Formula Intervals: from z to t

### Advance Organizer

**Where you are:** Chapter 2, unit 23 of 59. You have built intervals by resampling and checked them with coverage experiments. This unit adds a formula shortcut for an interval around a **mean**, then tests it the same way.

**What you need from earlier:**

- **Coverage** is the long-run fraction of intervals, built by one procedure, that contain the true value.
- The **Central Limit Theorem** says that for independent draws from a source with finite spread, the sample mean's distribution gets closer to a normal curve as $n$ grows.
- **Dividing by $n-1$** corrects for the fact that deviations are measured from the sample's own mean, which makes them look too small.

**Problem solved:** $\bar{x} \pm 1.96 \cdot s/\sqrt{n}$ is quick to compute. You will find out when it keeps its "95%" promise and how to repair it when it does not.

> [!question] Entry Prediction  
> A script draws $n = 5$ values from a normal curve with true mean $\mu = 10$. It builds $\bar{x} \pm 1.96 \cdot s/\sqrt{5}$, then repeats this 4,000 times. About what percent of the intervals contain 10?
>
> A) 99 B) 95 C) 88 D) 50
>
> Pick one and write down your reason before continuing.

> [!check]- Answer & Why  
> **C.** The simulation below gives 87.9%. The 1.96 cutoff assumes the only thing varying is $\bar{x}$. Here $s$ also varies from sample to sample, and with 5 values it often comes out too small, which makes the interval too short.

### Concrete-to-Abstract Model

#### A grounded case

Five delivery times, in minutes: **12, 15, 11, 18, 14**.

- The mean is $\bar{x} = 14$.
- The estimated standard error is $s/\sqrt{n} \approx 1.22$ (computed step by step later).

The **margin of error** is the distance the interval reaches on each side of $\bar{x}$:

$$
\text{margin} = \text{critical value} \times \frac{s}{\sqrt{n}}
$$

The **critical value** $c$ is the multiplier. It is chosen so that a particular score lands between $-c$ and $+c$ in 95% of repeated samples. The leftover 5% sits in the two **tails** (the far left and far right ends), 2.5% in each.

With $c = 1.96$, the margin is $1.96 \times 1.22 \approx 2.40$. Is 1.96 the right multiplier here?

#### Run the experiment

This script compares three intervals: the 1.96 formula (`z`), a second formula with a larger multiplier (`t`, explained below), and the bootstrap percentile interval (`boot`). Read it; you do not need to write it.

```python
import random, statistics as st

T_CRIT = {5: 2.776, 10: 2.262, 30: 2.045, 100: 1.984}  # n -> critical value
R, B = 4000, 1000    # experiments per row, resamples per bootstrap

def one_experiment(draw, n):
    x = [draw() for _ in range(n)]
    xbar = st.fmean(x)
    se = st.stdev(x) / n**0.5          # stdev divides by n-1
    boot = sorted(sum(random.choices(x, k=n)) / n for _ in range(B))
    z = (xbar - 1.96*se, xbar + 1.96*se)
    t = (xbar - T_CRIT[n]*se, xbar + T_CRIT[n]*se)
    pct = (boot[int(0.025*B)], boot[int(0.975*B) - 1])
    return z, t, pct

sources = {"normal": (lambda: random.gauss(10, 2), 10),        # (draw rule, true mean)
           "skewed": (lambda: random.expovariate(1.0), 1.0)}

for name, (draw, mu) in sources.items():
    for n in (5, 10, 30, 100):
        random.seed(7)
        hits = [0, 0, 0]
        for _ in range(R):
            for i, (lo, hi) in enumerate(one_experiment(draw, n)):
                hits[i] += lo <= mu <= hi      # True counts as 1
        print(f"{name} n={n:3}  z={hits[0]/R:.3f}  t={hits[1]/R:.3f}  boot={hits[2]/R:.3f}")
```

It may take a few minutes. These are its results for the **normal** source:

| $n$ | 1.96 formula | t formula | bootstrap percentile |
| --- | --- | --- | --- |
| 5 | 87.9% | 94.9% | 84.0% |
| 10 | 91.8% | 95.4% | 89.9% |
| 30 | 93.4% | 94.5% | 92.9% |
| 100 | 94.6% | 94.9% | 94.4% |

Because of Monte Carlo error, treat differences of about 1 point or less as noise. The 1.96 formula falls clearly short at small $n$. The t formula stays at about 95%.

#### Why: the denominator wobbles

If you knew the true standard deviation $\sigma$, you would measure the miss with a z-score:

$$
z = \frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

For normal data, this follows the standard normal curve, so 1.96 is exactly right. You usually do not know $\sigma$, so you substitute $s$. Call the result the **t-score**:

$$
t = \frac{\bar{x}-\mu}{s/\sqrt{n}}
$$

The top varies between samples, and now the bottom does too. At $n=5$ with normal data, $s$ is smaller than $\sigma$ in about 59 of 100 samples. When $s$ is much too small, $t$ becomes large, so extreme t-scores are more common than extreme z-scores.

**Student's t distribution** is the distribution of this t-score when the draws are independent and come from a normal curve. It is bell-shaped and centred at 0, with **thicker tails** than the normal curve. ("Student" was the pen name of the statistician W. S. Gosset.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Normal curve and t curve with cutoffs (svg_diagram)">  
<title>Normal curve and t curve with cutoffs (svg_diagram)</title>  
<text x="20" y="18" font-size="13" fill="`#888888`">Cutoffs at n = 5 (svg_diagram)</text>  
<text x="20" y="40" font-size="13" fill="`#2a78d6`">solid: normal curve</text>  
<text x="20" y="58" font-size="13" fill="`#d9622b`">dashed: t curve, 4 degrees of freedom</text>  
<line x1="25" y1="220" x2="615" y2="220" stroke="`#888888`" stroke-width="1" />  
<polyline fill="none" stroke="`#2a78d6`" stroke-width="2" points="27.5,220.0 43.8,220.0 60.0,219.9 76.2,219.8 92.5,219.6 108.8,219.1 125.0,218.0 141.2,215.9 157.5,212.1 173.8,205.7 190.0,195.7 206.2,181.2 222.5,161.7 238.8,137.8 255.0,111.1 271.2,84.5 287.5,61.6 303.8,46.0 320.0,40.5 336.2,46.0 352.5,61.6 368.8,84.5 385.0,111.1 401.2,137.8 417.5,161.7 433.8,181.2 450.0,195.7 466.2,205.7 482.5,212.1 498.8,215.9 515.0,218.0 531.2,219.1 547.5,219.6 563.8,219.8 580.0,219.9 596.2,220.0 612.5,220.0" />  
<polyline fill="none" stroke="`#d9622b`" stroke-width="2" stroke-dasharray="6 4" points="27.5,218.1 43.8,217.6 60.0,217.0 76.2,216.1 92.5,214.9 108.8,213.3 125.0,211.1 141.2,208.1 157.5,203.9 173.8,198.2 190.0,190.2 206.2,179.3 222.5,164.7 238.8,146.0 255.0,123.4 271.2,98.6 287.5,75.0 303.8,57.7 320.0,51.2 336.2,57.7 352.5,75.0 368.8,98.6 385.0,123.4 401.2,146.0 417.5,164.7 433.8,179.3 450.0,190.2 466.2,198.2 482.5,203.9 498.8,208.1 515.0,211.1 531.2,213.3 547.5,214.9 563.8,216.1 580.0,217.0 596.2,217.6 612.5,218.1" />  
<line x1="192.6" y1="100" x2="192.6" y2="220" stroke="`#2a78d6`" stroke-width="1.5" />  
<line x1="447.4" y1="100" x2="447.4" y2="220" stroke="`#2a78d6`" stroke-width="1.5" />  
<line x1="139.6" y1="100" x2="139.6" y2="220" stroke="`#d9622b`" stroke-width="1.5" stroke-dasharray="6 4" />  
<line x1="500.4" y1="100" x2="500.4" y2="220" stroke="`#d9622b`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="139.6" y="240" font-size="13" text-anchor="middle" fill="`#d9622b`">−2.776</text>  
<text x="192.6" y="240" font-size="13" text-anchor="middle" fill="`#2a78d6`">−1.96</text>  
<text x="320" y="240" font-size="13" text-anchor="middle" fill="`#888888`">0</text>  
<text x="447.4" y="240" font-size="13" text-anchor="middle" fill="`#2a78d6`">1.96</text>  
<text x="500.4" y="240" font-size="13" text-anchor="middle" fill="`#d9622b`">2.776</text>  
<text x="320" y="262" font-size="13" text-anchor="middle" fill="`#888888`">score</text>  
</svg>

Under the dashed t curve, the area between $\pm1.96$ is only about 88%. You must go out to $\pm2.776$ to capture 95%.

#### Degrees of freedom for one mean

There is a different t curve for each value of the **degrees of freedom**. For one mean, $\text{df} = n-1$.

The reason: deviations from $\bar{x}$ always add to zero. In the delivery data they are $-2, 1, -3, 4, 0$. Once you know the first four, the fifth is forced. Only 4 of them are free to carry information about spread. More degrees of freedom give a steadier $s$, so the t curve moves toward the normal curve.

| $n$ | df | 95% critical value |
| --- | --- | --- |
| 3 | 2 | 4.303 |
| 5 | 4 | 2.776 |
| 8 | 7 | 2.365 |
| 10 | 9 | 2.262 |
| 16 | 15 | 2.131 |
| 30 | 29 | 2.045 |
| 100 | 99 | 1.984 |
| very large | very large | approaches 1.960 |

These are values from the standard t table.

#### The structure and its invariant

```mermaid
flowchart TD
    A["Sample of n draws"] --> B["x̄ : centre of the interval"]
    A --> C["s : varies between samples"]
    C --> D["SE = s / √n"]
    B --> E["t-score = (x̄ − μ) / SE"]
    D --> E
    E --> F{"Is t between −c and +c?"}
    F -->|yes| G["x̄ ± c·SE contains μ"]
    F -->|no| H["x̄ ± c·SE misses μ"]
```

**The invariant**, a fact that holds for every sample with $s>0$, comes from rearranging:

$$
\bar{x} - c\cdot SE \le \mu \le \bar{x} + c\cdot SE \iff |\bar{x}-\mu| \le c\cdot SE \iff |t| \le c
$$

So **coverage is the fraction of t-scores that fall between $-c$ and $+c$**. To get 95% coverage, $c$ has to match the distribution the t-score actually follows.

### Worked → Faded Practice + Misconception Repair

#### Worked example: delivery times

Data: 12, 15, 11, 18, 14. Assume these are independent random draws of delivery times from a roughly normal population. Five values cannot confirm that shape, so it remains an assumption.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Mean | $70/5 = 14$ | Centre of the interval |
| 2. Squared deviations | $4+1+9+16+0 = 30$ | Raw material for spread |
| 3. Variance | $s^2 = 30/4 = 7.5$ | Divide by $n-1$ |
| 4. Standard error | $\sqrt{7.5/5} \approx 1.225$ | How much the mean typically varies |
| 5. Degrees of freedom | $5-1 = 4$ | Selects the t curve |
| 6. Critical value | $2.776$ | Captures 95% under that curve |
| 7. Margin | $2.776 \times 1.225 \approx 3.40$ | Reach on each side |
| 8. Interval | $14 \pm 3.40 = [10.60,\ 17.40]$ | Report in minutes |

**Interpretation:** this procedure captures the true mean delivery time in 95% of repeated samples, *if the assumptions hold*. It does not say that 95% of deliveries take 10.6 to 17.4 minutes.

On the same data:

| Method | Interval |
| --- | --- |
| t formula | [10.6, 17.4] |
| 1.96 formula | [11.6, 16.4] |
| bootstrap percentile | [12.0, 16.2] |

The narrower intervals look more precise, but the experiment shows they miss too often at this $n$.

**Why the bootstrap is short here:** resampling treats the sample as the population, so its spread effectively divides by $n$ instead of $n-1$. It also adds no extra width for uncertainty about that spread. For roughly symmetric data at $n=5$, it behaves approximately like a multiplier of $1.96\sqrt{4/5} \approx 1.75$.

#### Faded example: you finish it

Ten measurements: 15, 16, 18, 20, 20, 20, 20, 22, 24, 25. Assume independent draws from a roughly normal population.

- Given: $\bar{x} = 20$
- Given: sum of squared deviations $= 90$

> [!question] Complete the interval  
> Find $s^2$, the standard error, df, the critical value, the margin and the 95% interval. Say why you chose that critical value.

> [!check]- Answer & Why
>
> - $s^2 = 90/9 = 10$, dividing by $n-1$.
> - $SE = \sqrt{10/10} = 1$.
> - $\text{df} = 9$, so $c = 2.262$.
> - Margin $= 2.262$, giving **[17.74, 22.26]**.
>
> You use 2.262 because $s$ was estimated from 10 values. The t curve with 9 degrees of freedom accounts for how much $s$ varies. Using 1.96 would give [18.04, 21.96], which is too short.

#### Misconception 1: "1.96 is right for every 95% interval"

1.96 is the cutoff **for the normal curve**. It fits a mean when the data are normal and $\sigma$ is known, and it is a good approximation when $n$ is large. With estimated $s$ and normal data at $n=5$, it delivered about 88%. Labelling an interval "95%" does not give it 95% coverage.

#### Misconception 2: "The t interval is exact for any data shape"

Here is the same script's output for the **skewed** source. Picture waiting times: many short ones and a few very long ones.

| $n$ | 1.96 formula | t formula | bootstrap percentile |
| --- | --- | --- | --- |
| 5 | 82.1% | **89.0%** | 79.4% |
| 10 | 87.6% | **90.5%** | 86.6% |
| 30 | 92.4% | **93.4%** | 92.2% |
| 100 | 93.4% | **93.8%** | 93.3% |

The t formula does best of the three in these runs, but it misses its 95% target. A small sample from this source often contains none of the rare large values. Then $\bar{x}$ is too low **and** $s$ is too small at the same time, so a short interval sits entirely below $\mu$. The t curve was derived for normal data and does not describe this pattern.

Coverage improves as $n$ grows, but it is still a little short at 100. Neither a formula nor resampling can reliably recover what a small sample failed to show.

#### When the model applies

| Condition | If it fails |
| --- | --- |
| Draws are independent | With positively dependent data, the effective sample size is smaller and the interval is usually too narrow |
| Sampling represents the target population | The interval can be centred on the wrong quantity; a larger $c$ does not remove bias |
| The source has a mean and finite variance | Heavy-tailed sources may break the method; with no mean, there is no $\mu$ to cover |
| Data are normal | Coverage is no longer exact; strong skew with small $n$ is a particular concern |

### Exit Check (Production & Transfer)

Answer all three without looking back. The critical value you need is given in the question.

> [!question] 1. Explain the cause  
> A classmate says: "My 5 values come from a normal curve, so $\bar{x} \pm 1.96\cdot s/\sqrt{n}$ is a 95% interval." Explain what is wrong and why a larger multiplier repairs it.

> [!check]- Answer & Why  
> The data are normal, but the score built with $s$ does not follow the normal curve. Because $s$ varies and is often too small at $n=5$, large t-scores occur more often than large z-scores. The t-score follows Student's t with 4 degrees of freedom. Its middle 95% lies within $\pm2.776$, so that multiplier contains $\mu$ whenever $|t| \le 2.776$, which happens 95% of the time.

> [!question] 2. New situation  
> You have 16 independent, randomly sampled file download times. All are positive, with $\bar{x} = 8.0$ seconds and $s = 6.0$ seconds. The critical value for 15 degrees of freedom is 2.131. Compute the interval. What can you defend, and what would you check next?

> [!check]- Answer & Why  
> $SE = 6/\sqrt{16} = 1.5$ and the margin is $2.131 \times 1.5 \approx 3.20$, giving **[4.80, 11.20] seconds**.
>
> You can report this as a nominal 95% t interval for the mean download time. "Nominal" means the advertised level, which may differ from the actual coverage. Positive values with a standard deviation this large relative to the mean suggest right skew, so actual coverage is probably below 95% [Inference]. Summary numbers alone cannot establish the shape.
>
> Next, plot a histogram and run a coverage experiment at $n=16$ using a plausible skewed source. That tests the method under an assumed shape; it does not prove what the real shape is.

> [!question] 3. Audit a change  
> In the script, for the **normal source only**, someone replaces `st.stdev(x)` with `2`, the true $\sigma$. Predict the `z` and `t` coverage at $n=5$, and explain the difference.

> [!check]- Answer & Why
>
> - `z` is about **95%**. With $\sigma$ known and normal data, the score is a true z-score, so 1.96 is the matching cutoff.
> - `t` is about **99.5%**. It still uses 2.776, a multiplier meant to compensate for an uncertain $s$. That uncertainty is gone, so the interval is wider than needed.
>
> The right multiplier depends on the distribution of the score you actually built. Simulated values will differ slightly because of Monte Carlo error.

**Ready to move on** if you got all three, including the reasons. If not, redraw the structure from "sample" to "contains $\mu$" and retry the question you missed.

### Retention Anchors

**Core primitives**

- Margin of error = critical value × standard error.
- t-score = $(\bar{x}-\mu)\,/\,(s/\sqrt{n})$.
- Degrees of freedom for one mean = $n-1$.

**Causal edges**

- Estimating $\sigma$ with $s$ adds variation, which thickens the tails and calls for a larger critical value.
- Larger $n$ gives a steadier $s$, so the t critical value approaches 1.96.
- Coverage equals the fraction of t-scores between $-c$ and $+c$.

**Boundary conditions**

- The t interval is exact for independent draws from a normal curve.
- For skewed data it is approximate and can under-cover badly at small $n$.
- A percentile bootstrap does not automatically fix a small sample.
- No multiplier repairs biased sampling.
