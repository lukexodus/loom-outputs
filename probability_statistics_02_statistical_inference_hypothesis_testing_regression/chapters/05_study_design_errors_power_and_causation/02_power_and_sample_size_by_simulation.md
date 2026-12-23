## Power and Sample Size by Simulation

### Advance Organizer

**Goal.** Before collecting data, choose how many observations you need so that a gain you care about is unlikely to be missed.

**When it applies.** You are planning a study, you know which test you will run, and you can describe how the data will probably vary.

**Refreshers**

- **Two ways to be wrong:** a Type I error rejects a true null, and a Type II error fails to reject a false one.
- **Welch's t-test:** it compares two group means without assuming equal spreads, and the label shuffle asks the same kind of question by re-dealing group labels.
- **1/√n shrinkage:** the standard error of a mean is $\sigma/\sqrt{n}$, so four times the data halves it.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Statistical power** | The chance your test rejects the null, *if* the true effect is a stated size |
| **Smallest effect worth detecting** | The smallest gain that would change what you do, chosen before seeing data |
| **Sample size from a power curve** | Plot power against $n$, then read off the $n$ that reaches your target |

Power equals 1 minus the Type II error rate at that stated effect.

---

> [!question] Entry Prediction  
> A new study guide **truly** raises the average quiz score by 5 points. Scores have standard deviation (SD) 10. You test 20 learners with the old guide and 20 others with the new one.
>
> 1. How often will Welch's test give $p < 0.05$: about 95%, 70% or 35%?
> 2. To detect a 2.5-point gain equally reliably, do you need 1.4, 2 or 4 times as many learners?

> [!check]- Answer & Why
>
> 1. **About 35%.** A real effect does not guarantee a significant result. The standard error of the difference is $10\sqrt{2/20} \approx 3.16$, so the true gain is only about 1.6 standard errors from zero.
> 2. **About 4 times.** Half the gain needs half the standard error to stand out as clearly, and standard error shrinks like $1/\sqrt{n}$.

---

### Conceptual Why + Worked Example

#### The idea: invent the truth, then see how often you find it

In a real study you do not know the true effect. In a simulation you set it yourself. So you can create thousands of fake studies in which the gain really is 5, run your planned test on each, and count how often it notices.

```mermaid
flowchart TD
    A["Fix smallest effect, spread, alpha and test"] --> B["Choose n per group"]
    B --> C["Draw one fake study with the effect planted"]
    C --> D["Run the test"]
    D --> E{"p below alpha?"}
    E -->|Yes| F["Count a hit"]
    E -->|No| G["Count a miss: Type II error"]
    F --> H["After 10000 studies: power = hits / 10000"]
    G --> H
    H --> I{"Power reaches 0.80?"}
    I -->|No, raise n| B
    I -->|Yes| J["Report n and every assumption"]
```

#### Step 1: write down the decisions

| Decision | Value | Why |
| --- | --- | --- |
| Smallest gain worth detecting | 5 points | Suppose rewriting the course is only worth it for at least this much |
| SD of scores | 10 | Assumed from earlier quizzes |
| Significance level α | 0.05, two-sided | A change in either direction matters |
| Test | Welch | Two separate groups |
| Target power | 0.80 | A common convention, not a law of nature |

The smallest effect comes from the **consequences of the decision**. It is not the effect you hope for, or the one a small trial run happened to show.

#### Step 2: look at a few fake studies

With 20 per group and a true gain of 5, the first six simulated studies (seed 1) give:

| Study | Observed gain | p-value | Detected? |
| --- | --- | --- | --- |
| 1 | 4.3 | 0.164 | No |
| 2 | 5.1 | 0.038 | Yes |
| 3 | 6.4 | 0.026 | Yes |
| 4 | 5.8 | 0.079 | No |
| 5 | 2.9 | 0.395 | No |
| 6 | 2.1 | 0.467 | No |

The truth is identical in all six. Only the luck of the draw differs. Power is the long-run share of "Yes" rows.

#### Step 3: let the computer repeat it

NumPy is a Python library for working with whole lists of numbers, and SciPy supplies the test.

```python
import numpy as np
from scipy.stats import ttest_ind

def power(n, effect, sd=10, reps=10_000, alpha=0.05, seed=1):
    rng = np.random.default_rng(seed)        # seeded, so reruns match
    hits = 0                                 # accumulator
    for _ in range(reps):                    # one pass = one fake study
        old = rng.normal(70, sd, n)          # n scores, true mean 70
        new = rng.normal(70 + effect, sd, n) # plant the true gain
        p = ttest_ind(new, old, equal_var=False).pvalue  # Welch
        if p < alpha:                        # did the test notice?
            hits += 1
    return hits / reps                       # relative frequency

print(power(64, 0))                          # sanity check: no real gain
for n in [10, 20, 40, 60, 64, 80, 100]:
    print(n, power(n, 5))
```

The baseline of 70 is arbitrary, because only the difference between groups matters to the test.

#### Step 4: check the code, then read the curve

With **no** real gain, the result is 0.047, close to α = 0.05. That is what a correct Type I error rate looks like.

| n per group | 10 | 20 | 40 | 60 | 64 | 80 | 100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Power | 0.18 | 0.34 | 0.60 | 0.78 | 0.798 | 0.88 | 0.94 |

**Choose about 64 per group** (128 learners in total). The printed 0.798 is not meaningfully below 0.80, because the Monte Carlo error here is $\sqrt{0.8 \times 0.2 / 10000} = 0.004$. Choosing 65 would be equally defensible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 240" role="img" width="100%" font-size="12">  
<title>Power curves for gains of 5 and 2.5 points (svg_diagram)</title>  
<text x="300" y="16" text-anchor="middle" fill="currentColor">Power against n per group (svg_diagram)</text>  
<path d="M50,30 L50,200 L550,200" fill="none" stroke="currentColor" />  
<path d="M50,64 L550,64" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<path d="M58,182 L67,169 L75,155 L83,143 L100,119 L117,98 L133,82 L157,64 L183,50 L217,40 L258,34 L300,32 L342,31 L383,30 L425,30 L472,30 L508,30 L550,30" fill="none" stroke="`#2f7ed8`" stroke-width="2.5" />  
<path d="M58,189 L67,186 L75,183 L83,180 L100,173 L117,166 L133,160 L157,151 L183,141 L217,129 L258,114 L300,102 L342,90 L383,80 L425,72 L472,64 L508,58 L550,53" fill="none" stroke="`#e8710a`" stroke-width="2.5" />  
<path d="M157,64 L157,200 M472,64 L472,200" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="44" y="34" text-anchor="end" fill="currentColor">1.0</text>  
<text x="44" y="68" text-anchor="end" fill="currentColor">0.8</text>  
<text x="44" y="204" text-anchor="end" fill="currentColor">0</text>  
<text x="157" y="215" text-anchor="middle" fill="currentColor">64</text>  
<text x="472" y="215" text-anchor="middle" fill="currentColor">253</text>  
<text x="550" y="215" text-anchor="middle" fill="currentColor">300</text>  
<text x="300" y="232" text-anchor="middle" fill="currentColor">n per group</text>  
<text x="245" y="51" fill="`#2f7ed8`">gain 5</text>  
<text x="330" y="115" fill="`#e8710a`">gain 2.5</text>  
</svg>

Halving the gain moves the required $n$ from about 64 to about 253, roughly **four times** as much.

#### Why it works: two hills and a cutoff

With 64 per group, the standard error of the difference is $10\sqrt{2/64} = 1.77$. The test declares significance when the observed gain is more than about $1.96 \times 1.77 = 3.5$ points from zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 210" role="img" width="100%" font-size="12">  
<title>Power as the area beyond the cutoff (svg_diagram)</title>  
<path d="M330,170 L330,81 L343,63 L357,48 L370,41 L384,41 L397,49 L411,64 L424,82 L438,102 L452,120 L465,136 L479,148 L492,157 L506,163 L519,166 L533,168 L546,169 L560,170 Z" fill="`#e8710a`" opacity="0.3" />  
<path d="M40,170 L86,165 L101,160 L116,152 L132,139 L147,122 L162,101 L178,79 L193,59 L208,45 L224,40 L239,45 L254,59 L269,79 L285,101 L300,122 L315,139 L331,152 L346,160 L361,165 L407,170 L560,170" fill="none" stroke="`#2f7ed8`" stroke-width="2" />  
<path d="M40,170 L193,170 L239,165 L254,160 L269,152 L285,139 L300,122 L315,101 L331,79 L346,59 L361,45 L376,40 L392,45 L407,59 L422,79 L438,101 L453,122 L468,139 L484,152 L499,160 L514,165 L560,170" fill="none" stroke="`#e8710a`" stroke-width="2" />  
<path d="M40,170 L560,170" stroke="currentColor" />  
<path d="M330,25 L330,170 M118,25 L118,170" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="185" y="35" text-anchor="end" fill="`#2f7ed8`">true gain 0</text>  
<text x="415" y="35" fill="`#e8710a`">true gain 5</text>  
<text x="330" y="18" text-anchor="middle" fill="currentColor">cutoff +3.5</text>  
<text x="118" y="18" text-anchor="middle" fill="currentColor">cutoff −3.5</text>  
<text x="224" y="186" text-anchor="middle" fill="currentColor">0</text>  
<text x="376" y="186" text-anchor="middle" fill="currentColor">5</text>  
<text x="470" y="100" fill="currentColor">shaded = power</text>  
<text x="300" y="204" text-anchor="middle" fill="currentColor">observed gain across repeated studies (svg_diagram)</text>  
</svg>

Raising $n$ narrows both hills and pulls the cutoff toward zero, so more of the orange hill lies beyond it.

#### The formula version

For 80% power, the true gain $\Delta$ must sit $1.96 + 0.84 = 2.80$ standard errors from zero. The 1.96 sets the two-sided cutoff, and 0.84 is the z-value with 80% of a standard Normal curve below it. So:

$$
\frac{\Delta}{\sigma\sqrt{2/n}} = 2.80 \quad\Longrightarrow\quad n = \frac{2 \times 2.80^2 \times \sigma^2}{\Delta^2}
$$

Here $n = 2 \times 7.84 \times 100 / 25 = 62.7$, rounded up to 63 per group. Because $\Delta$ is squared in the denominator, halving it multiplies $n$ by 4.

#### Cross-check with a shuffle test

Replacing Welch with a label shuffle inside each fake study tests whether the answer depends on the method.

```python
def shuffle_power(n, effect, sd=10, reps=2000, shuffles=999, seed=3):
    rng = np.random.default_rng(seed)
    hits = 0
    for _ in range(reps):
        old = rng.normal(70, sd, n)
        new = rng.normal(70 + effect, sd, n)
        observed = abs(new.mean() - old.mean())
        pool = np.concatenate([old, new])          # join the groups
        extreme = 0
        for _ in range(shuffles):
            mixed = rng.permutation(pool)          # re-deal the labels
            if abs(mixed[n:].mean() - mixed[:n].mean()) >= observed:
                extreme += 1
        if (extreme + 1) / (shuffles + 1) < 0.05:  # add-one p-value
            hits += 1
    return hits / reps

print(shuffle_power(64, 5))   # 0.795
```

| Method | Result at or near the target |
| --- | --- |
| Simulation with Welch | 0.798 power at n = 64 |
| Simulation with shuffle | 0.795 power at n = 64 |
| Formula with Normal cutoffs | n ≈ 63 for 0.80 power |

They agree closely. The formula is quick, while simulation can also handle designs and data shapes for which you have no formula.

---

### Faded Example

A typing app is worth releasing if it adds at least **4 words per minute**. The SD is assumed to be **12**. You want 80% power with α = 0.05.

> [!question] Step 1: fill the three blanks
>
> 
>
```python
for _ in range(reps):
    old = rng.normal(70, sd, n)
    new = rng.normal(70 + ______, sd, n)
    if ttest_ind(new, old, equal_var=False).pvalue < ______:
        hits += 1
return ______ / reps
```

> [!check]- Answer & Why  
> The blanks are `effect`, `alpha` and `hits`.
>
> - `effect` plants the truth you want to be able to detect.
> - `alpha` applies the same decision rule you will use on real data.
> - `hits / reps` is the relative frequency of detection, which estimates power.

> [!question] Step 2: choose n  
> Running `power(n, 4, sd=12)` gives the table below. What $n$ per group do you choose, and how many people is that in total?
>
| n | 50 | 100 | 140 | 143 | 150 | 200 |
| --- | --- | --- | --- | --- | --- | --- |
| Power | 0.38 | 0.64 | 0.787 | 0.801 | 0.819 | 0.91 |

> [!check]- Answer & Why  
> **About 143 per group, 286 in total.** It is where the curve reaches 0.80. The $n$ in the function counts one group, so forgetting to double it halves your recruitment plan.

> [!question] Step 3: predict before running  
> The app team now says a 2-word gain would be worth it. Roughly what $n$ per group is needed? What should `power(143, 0, sd=12)` return?

> [!check]- Answer & Why
>
> - **About 570 per group** ($4 \times 143$), because half the effect needs a standard error half as large.
> - **About 0.05** (the run gives 0.049). With no true gain, every rejection is a Type I error, so this is α and not useful "power".

---

### Boundary Conditions & Failure Modes

#### The answer is only as good as its assumptions

Here is the 64-per-group plan for a 5-point gain when the SD guess is wrong:

| True SD | 8 | **10 (assumed)** | 12 | 15 |
| --- | --- | --- | --- | --- |
| Actual power | 0.94 | **0.80** | 0.64 | 0.47 |

Run a range of plausible spreads. If the true gain is smaller than the one you planned for, power is also lower.

#### Skewed data: resample a pilot

A pilot is a small preliminary batch of data. If it is lopsided, draw fake studies from it **with replacement**, as in the bootstrap, instead of from a Normal curve.

```python
pilot = np.array([3,4,4,5,5,6,6,7,7,8,9,10,11,12,14,16,19,24,31,49])  # practice minutes

def pilot_power(n, effect=4, reps=10_000, seed=4):
    rng = np.random.default_rng(seed)
    hits = 0
    for _ in range(reps):
        old = rng.choice(pilot, n, replace=True)
        new = rng.choice(pilot, n, replace=True) + effect
        if ttest_ind(new, old, equal_var=False).pvalue < 0.05:
            hits += 1
    return hits / reps

print(pilot_power(120))   # 0.806
```

The pilot SD is 11.2, so the formula gives 124 per group. Resampling reaches 80% near 120. Here skew changes little, but with smaller samples or more extreme tails, check by simulation, including the zero-effect case.

This method assumes the pilot shows the real shape, and that the change adds the same amount to everyone. A 20-value pilot can easily miss rare large values.

#### Other limits

- **Clumped data:** learners who share a classroom may score alike, lowering the effective sample size. Simulate the clumps.
- **Counts:** power for yes/no data can zigzag as $n$ rises, as the exit check shows.
- **No promise:** 80% power still means 1 study in 5 misses the planned effect, even when every assumption is right.

#### Trap 1: "It was not significant, and observed power explains why"

**Observed power** plugs the study's own estimated effect back into the power calculation. It is just the p-value in another costume:

| p-value | 0.05 | 0.20 | 0.50 | 0.80 |
| --- | --- | --- | --- | --- |
| Observed power (Normal approximation) | 0.50 | 0.25 | 0.10 | 0.06 |

A larger p-value **always** gives lower observed power. So "not significant because observed power was low" is circular. Report the confidence interval, and compare it with the smallest effect worth detecting.

#### Trap 2: "Significant even in a tiny study, so it must be strong"

Simulate a true gain of 5 (SD 10), then keep **only the significant studies**:

| n per group | Power | Average estimated gain among significant studies |
| --- | --- | --- |
| 10 | 0.18 | 11.0 |
| 20 | 0.33 | 8.4 |
| 64 | 0.80 | 5.6 |
| 200 | over 0.99 | 5.0 |

A tiny study can only reach significance with a large observed gap. At $n = 10$, every significant result in this run overstated the size of the gain (the smallest was 5.2 points), and about 0.6% even had the wrong direction.

```python
winners = []
rng = np.random.default_rng(2)
for _ in range(20_000):
    old, new = rng.normal(70, 10, 10), rng.normal(75, 10, 10)
    if ttest_ind(new, old, equal_var=False).pvalue < 0.05:
        winners.append(new.mean() - old.mean())
print(len(winners) / 20_000, np.mean(winners))
```

---

### Exit Check (Unassisted Problem & Transfer)

Attempt all three before opening any key.

> [!question] A. Size a study from scratch  
> A workshop is worthwhile if it raises scores by at least 8 points. The SD is about 20. Use α = 0.05 and 80% power.
>
> 1. Estimate $n$ with the formula.
> 2. Run `power` at $n$ = 50, 75, 100 and 125, then choose $n$.
> 3. Predict $n$ for a 4-point gain before running it.
> 4. What happens to the 8-point plan if the SD is really 25?

> [!check]- Answer & Why
>
> 1. $n = 2 \times 7.84 \times 400 / 64 = 98$ per group.
> 2. `power(n, 8, sd=20)` gives 0.51, 0.69, 0.798 and 0.88. **Choose about 100 per group.** The 0.798 is within Monte Carlo error of 0.80, and 105 (0.817) is a cautious alternative.
> 3. **About 400.** Half the effect needs four times the data. The simulation gives 0.81 at 400.
> 4. Required $n$ scales with variance: $100 \times (25/20)^2 \approx 156$ per group.

> [!question] B. Novel case: one error rate  
> A form currently has errors on 10% of submissions. A redesign is worthwhile if it lowers this to 5%. You will run a two-sided exact binomial test against 10% on $n$ new submissions.
>
> Write a power simulation and choose $n$. Try 100, 200, 250 and 300, then inspect nearby values.

> [!check]- Answer & Why
>
> 
>
```python
from scipy.stats import binomtest

def power_rate(n, reps=10_000, seed=5):
    rng = np.random.default_rng(seed)
    hits = 0
    for _ in range(reps):
        errors = rng.binomial(n, 0.05)                    # plant the new truth
        if binomtest(int(errors), n, 0.10).pvalue < 0.05: # test the old rate
            hits += 1
    return hits / reps
```
>
> Exact power is 0.44, 0.70, 0.81 and 0.88. Your simulation should be close, within about 0.01.
>
> Power zigzags because error counts are whole numbers and the rejection cutoff jumps. It is 0.825 at $n = 229$, falls to 0.799 at 235, and stays at or above 0.80 only from **254** onward. An answer near 255 is well defended. Simulation noise cannot resolve such fine differences reliably.
>
> The structure is unchanged: plant the truth, run the planned test, count rejections.

> [!question] C. Defend or reject two claims  
> A gain of 8 points is the smallest worth having, and both studies have an observed SD of 20 in each group.
>
> 1. With 15 per group: gain 6, p = 0.42, 95% interval −9 to 21. Claim: "Observed power was only 13%, so the effect is real but we missed it."
> 2. With 8 per group: gain 24, p = 0.03, 95% interval 2.6 to 45.4. Claim: "Significant with so few people, so the effect is huge."

> [!check]- Answer & Why
>
> 1. **Reject.** The study is inconclusive. The interval includes 0, 8 and much larger gains, and also losses. Observed power only restates p = 0.42. The useful design fact is that power *for an 8-point gain*, with 15 per group and SD 20, was only about 0.18.
> 2. **Reject the size claim.** Under the test's assumptions, this is evidence against a zero gain. But with SD 20 and 8 per group, only gaps of about 21 points or more can be significant. A significant estimate is therefore forced to be large. The interval allows gains well below 8. A larger new study is needed to pin down the size.

---

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "How many do we need?" | Ask what effect matters, how much data vary, and which test will run |
| "It was not significant" | Read the interval against the smallest worthwhile effect |
| "Significant with a tiny sample" | Suspect an exaggerated estimate |
| "No formula fits this design" | Simulate the design and the test |

**Invariants**

- Power always refers to a **specific assumed effect**, spread, $n$, α and test.
- Raising $n$ or the true effect raises power. Raising the spread lowers it.
- For comparing two means, halving the target effect needs about four times the data.

**Error traps**

- Choosing the target effect from a noisy pilot estimate.
- Reading per-group $n$ as the total.
- Treating 80% power as an 80% chance that a significant result is true. It is the chance of rejecting when the assumed effect is real.
- Reporting $n$ without the assumptions that produced it.
