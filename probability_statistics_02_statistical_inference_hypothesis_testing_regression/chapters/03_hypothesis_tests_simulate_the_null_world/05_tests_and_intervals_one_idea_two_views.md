## Tests and Intervals: One Idea, Two Views

### Advance Organizer

**Where you are.** A hypothesis test asks, "Is this **one** claimed value compatible with my data?" A confidence interval asks, "**Which** values are compatible with my data?" This unit shows how to turn the first machine into the second.

**Two quick refreshers:**

- **Evidence, effect size and silence:** failing to reject a claim does not show that the claim is true.
- **Formula intervals:** a common recipe is estimate ± critical value × estimated standard error.

**Two new ideas:**

- **Test inversion:** run the same test on many claimed values and keep track of which ones survive.
- **Interval as the set of non-rejected values:** the survivors form the confidence interval.

A **candidate value** is one claimed value of the unknown parameter that you put on trial. For a proportion, we write it $p_0$.

### Entry Prediction

> [!question] Commit before reading on  
> You plant 40 randomly sampled seeds and 28 sprout (0.70). You test each candidate true sprout rate $p_0 = 0.40, 0.41, \ldots, 0.95$ at significance level $\alpha = 0.05$. Which candidates survive?
>
> - (a) Only 0.70
> - (b) A band of values around 0.70
> - (c) Everything except values at or below 0.50
>
> Also write down your guess for the lowest and highest survivor.

> [!check]- Answer & Why  
> **(b).** The simulation below keeps 0.54 through 0.82. A sample of 40 is noisy, so a true rate of 0.60 or 0.80 could easily produce 28 sprouts. That rules out (a). Very high rates such as 0.90 would rarely produce as few as 28, which rules out (c).

## Intuition to Formalism

### Concrete: put one candidate on trial

Take $p_0 = 0.50$.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Null world | Pretend the sprout rate really is 0.50 | A test asks what data this claim would produce |
| 2. Test statistic | Gap $= \lvert \text{count} - 40p_0 \rvert$. Observed: $\lvert 28 - 20\rvert = 8$ | It measures distance from what the claim expects, in either direction |
| 3. Simulate | Draw 40 pseudo-random seeds, count sprouts, repeat 20,000 times | This builds the null distribution of the count |
| 4. p-value | (number of fake gaps $\ge 8$, plus 1) / (20,000 + 1) = **0.0171** | This is the add-one Monte Carlo p-value |
| 5. Decide | $0.0171 \le 0.05$, so **reject** 0.50 | Data this far off would be unusual if the rate were 0.50 |

Now change only the candidate. For $p_0 = 0.60$, the expected count is 24, the gap is 4 and the p-value is 0.2564, so 0.60 is **kept**. The data stayed the same. Only the null world changed.

### The same trial, repeated

```python
import random

def p_value(k, n, p0, B=20000, seed=7):
    rng = random.Random(seed)
    observed_gap = abs(k - n * p0)
    extreme = 0
    for _ in range(B):
        count = 0
        for _ in range(n):              # one fake sample from the null world
            if rng.random() < p0:
                count += 1
        if abs(count - n * p0) >= observed_gap - 1e-9:  # allow for rounding
            extreme += 1
    return (extreme + 1) / (B + 1)      # add-one Monte Carlo p-value

kept = []
for i in range(40, 96):                 # candidates 0.40, 0.41, ..., 0.95
    p0 = i / 100
    if p_value(28, 40, p0) > 0.05:
        kept.append(p0)

print(min(kept), max(kept), len(kept))
```

Printed output:

```
0.54 0.82 29
```

There are exactly 29 grid values from 0.54 to 0.82, so the survivors form one unbroken band.

### Representational: the table and the curve

| $p_0$ | Expected count | Gap | p-value | Verdict |
| --- | --- | --- | --- | --- |
| 0.50 | 20.0 | 8.0 | 0.0171 | reject |
| 0.53 | 21.2 | 6.8 | 0.0380 | reject |
| 0.54 | 21.6 | 6.4 | 0.0547 | **keep** |
| 0.60 | 24.0 | 4.0 | 0.2564 | **keep** |
| 0.70 | 28.0 | 0.0 | 1.0000 | **keep** |
| 0.80 | 32.0 | 4.0 | 0.1670 | **keep** |
| 0.82 | 32.8 | 4.8 | 0.0649 | **keep** |
| 0.83 | 33.2 | 5.2 | 0.0375 | reject |
| 0.90 | 36.0 | 8.0 | 0.0004 | reject |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img">  
<title>p-value for each candidate (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="`#222222`">p-value for each candidate p0 (svg_diagram)</text>  
<rect x="200" y="30" width="280" height="240" fill="`#dbeafe`" />  
<line x1="60" y1="270" x2="610" y2="270" stroke="`#222222`" />  
<line x1="60" y1="30" x2="60" y2="270" stroke="`#222222`" />  
<line x1="60" y1="258" x2="610" y2="258" stroke="`#b91c1c`" stroke-dasharray="6 4" />  
<text x="608" y="252" text-anchor="end" font-size="12" fill="`#b91c1c`">alpha = 0.05</text>  
<polyline fill="none" stroke="`#1d4ed8`" stroke-width="2" points="60,270 70,270 80,270 90,270 100,270 110,270 120,270 130,269 140,268 150,268 160,266 170,266 180,264 190,261 200,257 210,251 220,251 230,243 240,234 250,223 260,209 270,208 280,191 290,170 300,147 310,121 320,121 330,93 340,63 350,30 360,30 370,30 380,63 390,96 400,127 410,129 420,159 430,187 440,210 450,228 460,230 470,245 480,254 490,261 500,265 510,266 520,268 530,269 540,269 550,270 560,270 610,270" />  
<g font-size="12" fill="`#222222`" text-anchor="middle">  
<text x="60" y="287">0.40</text>  
<text x="160" y="287">0.50</text>  
<text x="260" y="287">0.60</text>  
<text x="360" y="287">0.70</text>  
<text x="460" y="287">0.80</text>  
<text x="560" y="287">0.90</text>  
<text x="340" y="315">kept set (shaded): 0.54 to 0.82</text>  
</g>  
<g font-size="12" fill="`#222222`" text-anchor="end">  
<text x="52" y="274">0</text>  
<text x="52" y="154">0.5</text>  
<text x="52" y="34">1.0</text>  
</g>  
</svg>

Read the picture as a horizontal cut: every candidate whose p-value is **above** the dashed line is in the interval.

### Abstract: the invariant rule

Let $\theta$ ("theta") stand for any unknown parameter and $\theta_0$ for a candidate value of it. Let $p(\theta_0)$ be the p-value from testing that candidate.

$$
\text{confidence set} = \{\theta_0 : p(\theta_0) > \alpha\}
$$

Read this as "all candidates whose p-value exceeds $\alpha$." Its confidence level is $1-\alpha$, so $\alpha = 0.05$ gives 95%.

The two views are:

$$
\theta_0 \text{ is inside the set} \iff \text{this test does not reject } \theta_0
$$

The symbol $\iff$ means each side is true exactly when the other is.

```mermaid
flowchart TD
    D["Observed data"] --> C["Pick a candidate value"]
    C --> W["Build the null world for that candidate"]
    W --> P["Compare observed statistic with null distribution"]
    P --> Q{"p-value above alpha?"}
    Q -->|yes| K["Keep the candidate"]
    Q -->|no| R["Reject the candidate"]
    K --> N{"More candidates?"}
    R --> N
    N -->|yes| C
    N -->|no| I["Kept values form the confidence set"]
```

This resembles maximizing likelihood over a grid: you visit the same kind of grid, but you keep **every value that passes** instead of only the best one.

### Faded Example: your turn to finish

> [!question] 9 of 30 sampled seeds sprout  
> The same script, with candidates on a 0.01 grid, gives these p-values. Mark each keep or reject at $\alpha=0.05$, then state the 95% set.
>
| $p_0$ | 0.14 | 0.16 | 0.17 | 0.30 | 0.48 | 0.49 |
| --- | --- | --- | --- | --- | --- | --- |
| p-value | 0.0164 | 0.0430 | 0.0811 | 1.0000 | 0.0653 | 0.0425 |
>
> Assume the survivors form one unbroken band.

> [!check]- Answer & Why  
> Reject, reject, **keep, keep, keep**, reject. The set is **0.17 to 0.48**. The endpoints are the last survivors before the p-value drops to 0.05 or below. The set is not centered on 0.30: it reaches 0.13 below and 0.18 above, because the null world's spread changes with the candidate.

## First-Principles Mechanism & Misconceptions

### Why the survivors have 95% coverage

Recall the coverage experiment: fix the truth, draw many samples, build an interval from each and count how often it contains the truth.

With test inversion, one sample's set misses the truth **exactly when** the test run on the true value rejects it. In a world where that value is true, a p-value of 0.05 or less turns up in at most about 5% of samples. So at least about 95% of samples keep the truth.

For counts, coverage can be somewhat above 95%, because counts move in whole steps. The 95% describes the **procedure across repeated samples**, not the chance that the truth is in your one computed set.

### When test and interval agree exactly

Suppose 64 sampled deliveries average $\bar{x} = 52$ minutes with $s = 16$. The estimated standard error is $16/\sqrt{64} = 2$. The t critical value with 63 degrees of freedom is about 2.00, so the margin is 4.

Define the test as: **reject $\mu_0$ if the estimate is more than 4 away from it.** Here $\mu_0$ is a candidate mean. A value survives when:

$$
\lvert 52 - \mu_0 \rvert \le 4 \iff -4 \le 52-\mu_0 \le 4 \iff 48 \le \mu_0 \le 56
$$

The survivors are exactly estimate ± margin. This is algebra: the test and the interval use the same distance, standard error and cutoff.

### Misconception 1: "Any test and any interval must agree"

> [!question] Predict  
> For 28 of 40, the Wald interval is $0.70 \pm 1.96\sqrt{0.70 \times 0.30/40}$, or $[0.558, 0.842]$. Will the simulated test reject 0.55, which is outside it? Will it keep 0.84, which is inside it?

> [!check]- Answer & Why  
> **Both guesses of "they must agree" fail.** The simulated test *keeps* 0.55 (p = 0.0801) and *rejects* 0.84 (p = 0.0225).

**Refutation in one view.** The two recipes use different spreads:

| Candidate | Spread in the simulated test, $\sqrt{p_0(1-p_0)/40}$ | Spread used by Wald | Result |
| --- | --- | --- | --- |
| 0.55 | 0.079 (wider) | 0.072 | A gap of 0.15 looks less surprising to the simulation |
| 0.84 | 0.058 (narrower) | 0.072 | A gap of 0.14 looks more surprising to the simulation |

**Repair.** A test and interval are guaranteed to be two views of each other when one is **built by inverting the other**. If a test used the Wald spread of 0.072 for every candidate and rejected gaps larger than $1.96 \times 0.072$, inverting it would return the Wald interval exactly.

**Link to proportion intervals.** The Agresti–Coull interval for these data is $[0.545, 0.820]$. It lands much closer to the simulated set than Wald does, although it is a different recipe and need not match.

### Misconception 2: "Overlapping 95% intervals mean no significant difference"

> [!question] Predict  
> Seedling heights (cm) under two lamps, with 20 independent seedlings per lamp:
>
| Lamp | Mean | 95% t interval for that mean |
| --- | --- | --- |
| A | 33.5 | [31.8, 35.2] |
| B | 36.5 | [34.6, 38.4] |
>
> The intervals overlap from 34.6 to 35.2. Would a two-sided label-shuffling test on the difference in means give p above or below 0.05?

> [!check]- Answer & Why  
> **Below: p = 0.0212.** A bootstrap percentile interval for the difference B − A (20,000 resamples, each lamp resampled separately) is [0.75, 5.35], which excludes 0.

**Why overlap misleads.** The two separate intervals allow A's true mean to be high **and**, at the same time, B's to be low. Needing both samples to err substantially in opposite directions is less likely than one of them erring. So adding the two margins end to end $(1.7 + 1.9 = 3.6)$ overstates the uncertainty in the difference.

**Repair.** To ask about a difference, build a test or interval **for the difference**. Non-overlap of two such intervals from independent groups is usually strong evidence of a difference. Overlap alone does not settle it.

### Two traps with p-values

> [!question] The p-value at 0.69, 0.70 and 0.71 is 1.0. Is each of them 100% likely to be true?

> [!check]- Answer & Why  
> **No.** Three different values cannot each be certain. A p-value says how often the null world at $p_0$ produces data at least this extreme. It is computed by *assuming* $p_0$, so it is not the probability *of* $p_0$. At these three values, the observed count is as close to the expected count as a whole number can get.

> [!question] The script ran 56 tests. Does that inflate the chance of a wrong conclusion?

> [!check]- Answer & Why  
> **Not for the coverage of this set.** There is only one true value, so only the test at that value can cause the set to miss it. (A truth between grid points behaves like its neighbors, up to grid resolution.)
>
> Testing 20 **different questions** and announcing whichever gives $p \le 0.05$ is another matter. If nothing is going on, the tests are independent and each has a 5% chance of a false alarm, the chance of at least one is $1 - 0.95^{20} \approx 0.64$.

### Where the model applies and where it breaks

| Condition | If it fails |
| --- | --- |
| The null world matches how the data arose, for example independent seeds | Seeds clustered in trays make this simulation too optimistic, and the set inherits the error |
| You can build a null world for **every** candidate | A test of one special value alone cannot be inverted without more assumptions |
| The test is two-sided | A one-sided test inverts to a one-sided bound, such as "at least this much" |
| The survivors are unbroken | This is not guaranteed for every test, so inspect the whole grid |
| Grid and simulation are fine enough | Endpoints can move by a grid step because of spacing or Monte Carlo error |

## Contrasting Cases

| Case | How the set is built | Agrees exactly with which test? |
| --- | --- | --- |
| Delivery mean, 52 ± 4 | Formula | The margin rule with the same standard error and cutoff |
| 28 of 40, simulated set | Test inversion | The simulated gap test, on the values tried |
| 28 of 40, Wald | Formula with spread fixed at $\hat{p}$ | A fixed-spread test, not the simulated one |
| Bootstrap percentile interval | Resampling the observed data | Not built from a test, so agreement is not guaranteed |

Here $\hat{p}$ ("p-hat") is the observed proportion.

**Non-example:** testing only $p_0 = 0.50$ and reporting $p = 0.0171$. That is a useful test, but it is not an interval. It says nothing yet about whether 0.60 or 0.90 survives.

**What the set adds:** it shows the **size** of the compatible effects in original units. For the lamps, a difference near 1 cm and one near 5 cm may matter very differently in practice, even though both are nonzero.

## Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how to get a **90%** set for the 28-of-40 data. Then find it using: p(0.56) = 0.0805, p(0.57) = 0.1116, p(0.81) = 0.1060, p(0.82) = 0.0649. Is it wider or narrower than the 95% set, and why?

> [!check]- Answer & Why  
> Set $\alpha = 0.10$ and keep candidates with $p > 0.10$. The set is **0.57 to 0.81**. It is narrower because a higher cutoff rejects more candidates. You get less width in exchange for lower coverage.

> [!question] 2. Discrimination  
> The delivery interval is [48, 56]. Which statements are supported?
>
> - (a) The matching margin test keeps $\mu_0 = 50$.
> - (b) The true mean has been shown to be 50.
> - (c) Every other 5% test must keep 55.9.
> - (d) The matching margin test rejects $\mu_0 = 57$.
> - (e) There is a 95% probability that the true mean is in this computed interval.

> [!check]- Answer & Why  
> **(a) and (d) only.** The distances from 52 are 2 and 5, compared with a margin of 4. (b) confuses "not rejected" with "proven". (c) fails because another test may use a different statistic or spread. (e) assigns the procedure's repeated-sampling coverage to one realized interval.

> [!question] 3. Novel transfer: zero events  
> You inspect 20 sampled parts and find 0 defects. The Wald interval is [0, 0]. The simulated test gives p(0.00) = 1, p(0.15) = 0.1042, p(0.17) = 0.0624, p(0.18) = 0.0345 and p(0.19) = 0.0384, and the survivors are unbroken. State the 95% set on this grid and what you can defend.

> [!check]- Answer & Why  
> **0 to 0.17.** The data remain compatible with defect rates up to about 17%. They do not show that the rate is zero. Wald collapses because its spread is computed at $\hat{p}=0$, giving a standard error of 0. The inverted test computes a new spread for each candidate.

> [!question] 4. Novel transfer: invert a shuffle test  
> For the lamps, design a way to test the claim "lamp B adds exactly $d_0$ cm," then turn it into a 95% interval. State the assumption you need.

> [!check]- Answer & Why  
> Subtract $d_0$ from every B height. If the claim is true and the lamp only **shifts** heights (same shape and spread), the labels are now exchangeable. Shuffle them, then repeat for many values of $d_0$.
>
> 
>
```python
import random
from statistics import fmean

def shuffle_p(A, B, d0, R=20000, seed=7):
    rng = random.Random(seed)
    shifted = [b - d0 for b in B]
    observed = abs(fmean(shifted) - fmean(A))
    pool = A + shifted
    n, total, extreme = len(A), sum(pool), 0
    for _ in range(R):
        rng.shuffle(pool)
        sum_a = sum(pool[:n])
        diff = abs((total - sum_a) / len(shifted) - sum_a / n)
        if diff >= observed - 1e-9:
            extreme += 1
    return (extreme + 1) / (R + 1)
```
>
> With these lamp data on a 0.1 cm grid, the survivors run from **0.6 to 5.4 cm**. This excludes 0, matching the shuffle test by construction. It is close to, but not the same as, the bootstrap interval [0.75, 5.35].
>
> The lower end is delicate: p(0.5) = 0.0495, just under the cutoff. Report it with that Monte Carlo uncertainty in mind.

> [!question] 5. Spiral link: check the 95%  
> How would you use a coverage experiment to check the simulated proportion set with $n=40$? Is there a shortcut that avoids building each whole set?

> [!check]- Answer & Why  
> Choose a true rate. Repeatedly draw 40 seeds from it, then record whether the true value survives. The shortcut is to check only `p_value(k, 40, p_true) > 0.05` for each sample count `k`, because the set contains the truth exactly when that test keeps it. The fraction kept estimates coverage. Expect about 95% or somewhat more, subject to Monte Carlo error.

## Retention Anchors

**Primitives**

- **Candidate value:** one claimed parameter value put on trial.
- **Test inversion:** test many candidates using one consistent rule.
- **Confidence set:** the candidates that are not rejected.

**Causal edges**

- Candidate changes → null world changes → p-value changes.
- Smaller $\alpha$ → fewer rejections → a set at least as wide and higher confidence.
- Same statistic, standard error and cutoff → the formula test and formula interval agree.
- Different spread → possible disagreement near the endpoints.

**Refuted misconceptions**

- "Overlap means no difference." Examine the difference itself.
- "Every test matches every interval." Exact agreement comes from building one from the other.
- "Kept means true" and "the p-value is the probability of the candidate." Both are false.

**One sentence to keep:** a confidence interval is the list of values that your test could not rule out.
