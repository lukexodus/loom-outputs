## Intervals for a Proportion

### Advance Organizer

**Goal.** Build a 95% confidence interval for a proportion, check by simulation whether it really delivers 95%, and repair it when it doesn't.

**When this procedure applies.** Each draw has a yes/no outcome (failed or not, clicked or not), the draws are independent, and you want to estimate the long-run share of "yes".

| Symbol | Meaning | Example |
| --- | --- | --- |
| $n$ | number of draws | 50 chargers inspected |
| $x$ | number of **successes**, meaning the outcome you are counting, even a bad one | 1 charger failed |
| $p$ | true proportion (the parameter, unknown in real life) | true failure rate |
| $\hat p = x/n$ | sample proportion (the statistic) | $1/50 = 0.02$ |

**Two refreshers.**

- **Coverage** (ch02.it03) is the share of repeated samples whose interval contains the true value, and a "95%" label is a promise about that share.
- **Standard error from one sample** (ch01.it09) estimates how much $\hat p$ varies between samples: $SE = \sqrt{\hat p(1-\hat p)/n}$.

> [!question] Entry Prediction  
> You inspect 50 chargers and **none** fail.
>
> 1. What interval does $\hat p \pm 1.96 \times SE$ give?
> 2. If the true failure rate were 2%, how often would a sample of 50 show zero failures?
>
> Write down a guess for both before opening the answer.

> [!check]- Answer & Why
>
> 1. $\hat p = 0$, so $SE = \sqrt{0 \times 1/50} = 0$. The interval is $[0, 0]$. The formula claims the failure rate is exactly zero, with no uncertainty.
> 2. Each charger passes with chance 0.98, so all 50 pass with chance $0.98^{50} \approx 0.364$. More than one sample in three would show no failures, even though failures are real.
>
> **Why it matters:** "I saw no failures" and "there are no failures" are different claims. The plain formula cannot tell them apart.

### Conceptual Why + Worked Example

#### Step 1: Compute the plain interval

The interval $\hat p \pm 1.96 \times SE$ is called the **Wald interval** (named after the statistician Abraham Wald). The number 1.96 is the critical value for 95% taken from the normal curve.

Take 1 failure in 50 chargers.

| Line | Calculation | Why this step |
| --- | --- | --- |
| Estimate | $\hat p = 1/50 = 0.02$ | Best single guess for $p$ |
| Standard error | $\sqrt{0.02 \times 0.98 / 50} = 0.0198$ | Typical sample-to-sample wobble, with $\hat p$ plugged in for $p$ |
| Margin of error | $1.96 \times 0.0198 = 0.0388$ | Reach about 2 standard errors each way |
| Interval | $[-0.019,\ 0.059]$ | Estimate minus and plus the margin |

A failure rate cannot be negative, so something is off. Cutting the interval to $[0, 0.059]$ tidies the display but leaves coverage unchanged, because the true $p$ was never below zero anyway.

#### Step 2: Trace the coverage, one outcome at a time

Now play the role of someone who **knows** the truth: $p = 0.01$, with $n = 100$. Only a few values of $x$ are likely. For each one, take its binomial probability, build its interval, and ask whether the interval contains 1%.

| $x$ | Chance of this $x$ | Wald interval | Contains 1%? |
| --- | --- | --- | --- |
| 0 | 36.6% | $[0\%, 0\%]$ | **No** |
| 1 | 37.0% | $[0\%, 3.0\%]$ | Yes |
| 2 | 18.5% | $[0\%, 4.7\%]$ | Yes |
| 3 | 6.1% | $[0\%, 6.3\%]$ | Yes |
| 4 | 1.5% | $[0.2\%, 7.8\%]$ | Yes |
| 5 | 0.3% | $[0.7\%, 9.3\%]$ | Yes |
| 6 or more | 0.05% | starts above 1.3% | No |

(Negative lower ends are shown as 0%.)

Coverage is the total chance of the "Yes" rows: $37.0 + 18.5 + 6.1 + 1.5 + 0.3 = 63.4\%$. The label said 95%.

**Why it breaks:**

- **The width collapses.** When $x = 0$, the term $\hat p(1-\hat p)$ is zero, so the interval has no width.
- **The shape is wrong.** The formula assumes $\hat p$ spreads in a smooth, symmetric bell around $p$. The central limit theorem gets there slowly under strong skew, and here $\hat p$ is lumpy (0, 0.01, 0.02, …) and lopsided, piled against zero.

This is **coverage failure near 0 and 1**: the actual coverage falls far below the label when the outcome is rare or nearly certain.

#### Step 3: Check it by simulation

Save this as `coverage.py` and run it. You only need to read it. `add` is the number of extra successes, and also of extra failures, mixed in before computing: `0` gives the Wald interval, and `2` gives a repair explained in Step 5.

```python
import random, math

def interval(x, n, add):
    n_new = n + 2 * add
    p_new = (x + add) / n_new
    moe = 1.96 * math.sqrt(p_new * (1 - p_new) / n_new)
    return p_new - moe, p_new + moe

def coverage(p, n, add, reps):
    hits = 0
    for _ in range(reps):
        x = 0
        for _ in range(n):
            if random.random() < p:
                x += 1
        low, high = interval(x, n, add)
        if low <= p <= high:
            hits += 1
    return hits / reps

random.seed(1)
print("p     n    plain  add2")
for p in [0.5, 0.1, 0.01]:
    for n in [30, 100, 500]:
        a = coverage(p, n, 0, 10000)
        b = coverage(p, n, 2, 10000)
        print(f"{p:<5} {n:<4} {a:.3f}  {b:.3f}")
```

Printed output:

```text
p     n    plain  add2
0.5   30   0.957  0.958
0.5   100  0.940  0.943
0.5   500  0.945  0.946
0.1   30   0.809  0.974
0.1   100  0.930  0.954
0.1   500  0.941  0.952
0.01  30   0.257  0.996
0.01  100  0.635  0.982
0.01  500  0.866  0.960
```

Read the `plain` column. It is fine at $p = 0.5$, weak at $p = 0.1$ with small $n$, and badly broken at $p = 0.01$, even with 500 draws. The simulated 0.635 agrees with the hand trace of 63.4%; the small gap is Monte Carlo error.

#### Step 4: Map coverage across many values of p

The curves below add up binomial probabilities, as in Step 2, for every $p$ from 0.003 to 0.2.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 345" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Coverage versus true p at n = 100 (svg_diagram)</title>  
<text x="60" y="16" fill="#888" font-size="13">Actual coverage of a "95%" interval, n = 100 (svg_diagram)</text>  
<line x1="60" x2="610" y1="290" y2="290" stroke="#888" stroke-opacity="0.25" /><text x="52" y="294" text-anchor="end" fill="#888">20%</text>  
<line x1="60" x2="610" y1="225" y2="225" stroke="#888" stroke-opacity="0.25" /><text x="52" y="229" text-anchor="end" fill="#888">40%</text>  
<line x1="60" x2="610" y1="160" y2="160" stroke="#888" stroke-opacity="0.25" /><text x="52" y="164" text-anchor="end" fill="#888">60%</text>  
<line x1="60" x2="610" y1="95" y2="95" stroke="#888" stroke-opacity="0.25" /><text x="52" y="99" text-anchor="end" fill="#888">80%</text>  
<line x1="60" x2="610" y1="30" y2="30" stroke="#888" stroke-opacity="0.25" /><text x="52" y="34" text-anchor="end" fill="#888">100%</text>  
<text x="60" y="308" text-anchor="middle" fill="#888">0</text>  
<text x="198" y="308" text-anchor="middle" fill="#888">0.05</text>  
<text x="335" y="308" text-anchor="middle" fill="#888">0.1</text>  
<text x="472" y="308" text-anchor="middle" fill="#888">0.15</text>  
<text x="610" y="308" text-anchor="middle" fill="#888">0.2</text>  
<line x1="60" x2="610" y1="46.2" y2="46.2" stroke="#888" stroke-dasharray="5 4" />  
<polyline fill="none" stroke="`#d9534f`" stroke-width="1.8" points="68,271 71,248 74,227 76,208 79,191 82,176 85,162 88,149 90,138 93,128 96,118 98,110 101,102 104,95 107,89 110,84 112,79 115,73 118,69 120,66 123,62 126,60 129,57 132,55 134,52 137,50 140,48 142,94 145,90 148,86 151,82 154,77 156,74 159,70 162,68 164,65 167,63 170,61 173,59 176,55 178,53 181,52 184,50 186,49 189,48 192,77 195,72 198,70 200,67 203,65 206,63 208,61 211,60 214,58 217,55 220,53 222,52 225,51 228,50 230,49 233,48 236,70 239,65 242,64 244,62 247,60 250,59 253,57 255,56 258,53 261,52 264,51 266,50 269,49 272,48 274,47 277,65 280,64 283,60 286,58 288,57 291,56 294,55 296,54 299,53 302,52 305,49 308,48 310,47 313,47 316,62 318,61 321,60 324,59 327,55 330,54 332,53 335,52 338,51 340,50 343,50 346,49 349,46 351,46 354,59 357,58 360,57 362,56 365,55 368,54 371,54 374,50 376,49 379,49 382,48 384,48 387,47 390,47 393,59 396,55 398,54 401,53 404,52 406,52 409,51 412,50 415,50 418,50 420,46 423,46 426,45 428,56 431,55 434,55 437,54 440,53 442,50 445,49 448,49 450,48 453,48 456,47 459,47 461,47 464,57 467,53 470,52 472,52 475,51 478,51 481,50 483,50 486,49 489,49 492,46 494,45 497,55 500,54 503,53 505,53 508,52 511,52 514,51 516,48 519,48 522,47 525,47 528,46 530,46 533,55 536,55 538,54 541,51 544,50 547,49 550,49 552,49 555,48 558,48 560,48 563,45 566,53 569,52 572,52 574,51 577,51 580,50 582,50 585,50 588,46 591,46 594,46 596,45 599,54 602,53 604,53 607,52 610,52" />  
<polyline fill="none" stroke="`#2f80c9`" stroke-width="1.8" points="68,31 71,33 74,35 76,37 79,32 82,33 85,34 88,36 90,38 93,41 96,33 98,34 101,36 104,37 107,39 110,41 112,44 115,35 118,36 120,38 123,39 126,41 129,43 132,35 134,36 137,37 140,39 142,40 145,42 148,44 151,36 154,37 156,38 159,39 162,41 164,42 167,44 170,36 173,37 176,38 178,39 181,41 184,42 186,46 189,39 192,40 195,40 198,41 200,42 203,43 206,44 208,38 211,38 214,39 217,40 220,41 222,42 225,43 228,44 230,41 233,41 236,42 239,43 242,43 244,44 247,45 250,46 253,39 255,40 258,41 261,41 264,42 266,43 269,48 272,42 274,42 277,42 280,43 283,43 286,44 288,45 291,46 294,39 296,40 299,41 302,41 305,42 308,47 310,47 313,48 316,42 318,42 321,42 324,43 327,43 330,44 332,45 335,46 338,40 340,40 343,45 346,45 349,46 351,46 354,46 357,47 360,41 362,42 365,42 368,42 371,43 374,44 376,44 379,49 382,43 384,44 387,44 390,44 393,44 396,45 398,45 401,46 404,41 406,41 409,41 412,42 415,46 418,47 420,47 423,47 426,48 428,42 431,43 434,43 437,43 440,44 442,44 445,45 448,50 450,44 453,44 456,44 459,45 461,45 464,45 467,46 470,46 472,41 475,41 478,42 481,46 483,46 486,47 489,47 492,47 494,48 497,43 500,43 503,43 505,43 508,44 511,44 514,49 516,49 519,44 522,44 525,44 528,44 530,45 533,45 536,45 538,46 541,46 544,41 547,46 550,46 552,46 555,46 558,46 560,47 563,47 566,42 569,42 572,43 574,43 577,43 580,48 582,48 585,48 588,48 591,43 594,44 596,44 599,44 602,44 604,44 607,45 610,45" />  
<text x="335" y="325" text-anchor="middle" fill="#888">true proportion p</text>  
<text x="340" y="220" fill="`#d9534f`">red: plain formula</text><text x="340" y="238" fill="`#2f80c9`">blue: add 2 successes and 2 failures</text><text x="340" y="256" fill="#888">dashed: the promised 95%</text>  
</svg>

**How to read it:**

- On the left, where events are rare, the red curve collapses.
- The curve is jagged because $x$ must be a whole number. As $p$ shifts, one outcome's interval suddenly starts or stops containing $p$, and that outcome's whole probability jumps in or out.
- Near $p = 1$ the picture mirrors this one, since rare failures and rare successes are the same problem.

#### More data does not rise smoothly to 95%

With $p = 0.005$, the Wald interval covers 94.5% at $n = 591$ but only **79.2%** at $n = 592$ (an example highlighted by Brown, Cai and DasGupta, 2001).

The cause is the single outcome $x = 1$. Its upper end is just above 0.005 at $n = 591$ and just below it at $n = 592$. That outcome has about a 15% chance, so coverage drops by about 15 points after **one extra observation**.

#### Step 5: Apply the repair

The **Agresti–Coull adjustment**, in its simple 95% form, adds 2 successes and 2 failures, then uses the same formula:

$$
\tilde n = n + 4, \qquad \tilde p = \frac{x+2}{n+4}, \qquad \tilde p \pm 1.96\sqrt{\frac{\tilde p(1-\tilde p)}{\tilde n}}
$$

For 1 failure in 50:

| Line | Calculation | Why this step |
| --- | --- | --- |
| Adjusted count | $\tilde n = 54$, with 3 successes | 2 extra successes and 2 extra failures |
| Center | $\tilde p = 3/54 = 0.0556$ | Pulled toward 0.5, giving room on the long side of the skew |
| Standard error | $\sqrt{0.0556 \times 0.9444/54} = 0.0312$ | Cannot be zero, even when $x = 0$ |
| Margin | $1.96 \times 0.0312 = 0.0611$ | Same critical value |
| Interval | $[-0.006,\ 0.117]$, reported as $[0,\ 0.117]$ | Clip to the possible range, 0 to 1 |

The four extra observations are **not data**. They are a device that makes the procedure behave better. Still report the real counts ("1 failure in 50").

Why 2 and 2? The general method adds $1.96^2/2 \approx 1.92$ of each (Agresti and Coull, 1998), which rounds to 2.

```mermaid
flowchart TD
    A["Record x successes in n draws"] --> B{"Draws independent and representative?"}
    B -- "No" --> C["Stop: no formula here repairs the sampling"]
    B -- "Yes" --> D{"Want a 95% interval?"}
    D -- "No" --> E["The add 2 and 2 shortcut does not apply"]
    D -- "Yes" --> F["Set n-new = n + 4 and p-new = (x + 2) / (n + 4)"]
    F --> G["p-new plus or minus 1.96 x SE"]
    G --> H["Clip to the range 0 to 1"]
    H --> I["Report real x, n, and the interval"]
```

### Faded Example

> [!question] Fill in the blanks  
> An app crashed in 2 of 80 independent sessions.
>
> **Part A: intervals**
>
> 1. $\hat p = 2/80 = 0.025$
> 2. Wald: $SE = 0.0175$, margin $= 0.0342$, clipped interval $= [\_\_\_,\ \_\_\_]$
> 3. Adjusted: $\tilde n = \_\_\_$ and $\tilde p = \_\_\_$
> 4. $SE = \_\_\_$, margin $= \_\_\_$
> 5. Clipped interval $= [\_\_\_,\ \_\_\_]$
>
> **Part B: coverage ceiling.** Suppose the true crash rate is 1% and you collect only 50 sessions. Find the chance of $x = 0$. What is the **highest** coverage the Wald interval could possibly have?

> [!check]- Answer & Why  
> **Part A**
>
> - Wald: $0.025 \pm 0.0342$ gives $[0,\ 0.059]$.
> - $\tilde n = 84$, $\tilde p = 4/84 = 0.0476$.
> - $SE = \sqrt{0.0476 \times 0.9524/84} = 0.0232$, margin $= 0.0455$.
> - Interval: $[0.002,\ 0.093]$.
>
> The adjusted upper end is much higher. With only 2 crashes, a rate around 8% or 9% has not been ruled out as firmly as the Wald interval suggests.
>
> **Part B:** $P(x=0) = 0.99^{50} = 0.605$. Those samples give $[0,0]$, which misses 1%. So coverage is at most $1 - 0.605 = 39.5\%$.
>
> **Why this shortcut is useful:** you can expose a broken "95%" with one power calculation, before running any simulation.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Rare or near-certain outcome | Wald coverage can collapse | Use the adjustment and report the counts |
| Very rare outcome, adjusted interval | It can cover far more than 95% (about 99.7% at $p=0.01$, $n=30$), so it is wider than needed | Say the interval is cautious |
| Adjusted interval in general | It is approximate, and dips to about 93% for some $p$ (checked at $n = 30, 50, 100$) | Do not call it exactly 95% |
| 90% or 99% confidence | "2 and 2" was chosen for 95% | Do not reuse it unchanged |
| Draws cluster (same batch, same user) | Effective sample size is smaller than $n$, so intervals are too narrow | Neither formula fixes dependence |
| Unrepresentative sample | The interval centers on the wrong quantity | Fix the sampling |

**Resampling does not rescue zero events.** If all 50 observations are zeros, every bootstrap resample is also all zeros, so the percentile interval is $[0,0]$. Resampling with replacement cannot produce a failure that was never observed. When $x$ is far from both 0 and $n$, a bootstrap and the formula often roughly agree. At the edges, both the plain formula and the bootstrap can fail together, so their agreement proves nothing.

#### Two traps, refuted

- **"Zero observed failures means the failure rate is zero."** False. A 2% rate gives zero failures in 50 draws about 36% of the time. The adjusted interval for 0 of 50 is $[0,\ 0.087]$.
- **"A 95% formula always delivers 95% coverage."** False. The label states the design target. Actual coverage depends on $n$ and $p$, and you saw it reach 26% in the hand-checkable case $p = 0.01$, $n = 30$.

### Exit Check (Unassisted Problem & Transfer)

Close the worked examples before you start.

> [!question] Problem 1: a perfect record  
> All 30 of 30 independent parachute-buckle samples passed.
>
> 1. Compute the Wald and adjusted 95% intervals for the pass rate.
> 2. If the true pass rate were 95%, what is the most the Wald interval's coverage could be?
> 3. Write one sentence stating what the evidence supports and what it does not.

> [!check]- Answer & Why
>
> 1. **Wald:** $\hat p = 1$, $SE = 0$, interval $[1, 1]$. **Adjusted:** $\tilde n = 34$, $\tilde p = 32/34 = 0.941$, $SE = 0.0404$, margin $= 0.079$, giving $[0.862,\ 1.020]$, reported as $[0.862,\ 1]$.
> 2. All 30 pass with chance $0.95^{30} = 0.215$, and $[1,1]$ misses 0.95. Coverage is at most about $78.5\%$.
> 3. For example: "All 30 passed; the adjusted 95% interval for the pass rate is about 86% to 100%, so these data do not show that buckles never fail."
>
> **Why:** near 1 is the mirror image of near 0. A perfect record shrinks the Wald width to nothing just when the hidden failures matter most.

> [!question] Problem 2: transfer  
> Team A has $n = 40$ with a true proportion near 0.5. Team B has $n = 1000$ with a true proportion near 0.002. A colleague says: "B has 25 times the data, so B's plain 95% interval is the trustworthy one."
>
> Evaluate the claim. Use expected counts and at least one calculation.

> [!check]- Answer & Why  
> The claim is wrong about coverage.
>
> - **Expected successes:** A has $40 \times 0.5 = 20$. B has $1000 \times 0.002 = 2$.
> - **B's ceiling:** $P(x=0) = 0.998^{1000} \approx 0.135$, so Wald coverage for B is at most about $86.5\%$.
> - **Binomial sums:** Wald coverage is about $91.9\%$ for A and $86.4\%$ for B. With the adjustment it is about $96.2\%$ and $98.4\%$.
>
> **Why:** what matters is how many of **each** outcome you can expect to see, not $n$ alone. B's interval is numerically narrower, but a narrow interval is not the same as one that keeps its promise. A is also below 95%, so "better" does not mean "exact".

**Pass standard:** both problems solved unaided, including the reason in words. If Problem 1 gave you trouble, redo Step 5. If Problem 2 did, redo the table in Step 2.

### Retention Anchors

**Decision triggers**

- $x = 0$ or $x = n$: never report the Wald interval.
- Few successes or few failures: add 2 and 2 for a 95% interval.
- A new $p$, $n$ or formula you doubt: simulate its coverage.

**Invariants**

- Coverage belongs to the **procedure** across repeated samples, not to one computed interval.
- Proportions live between 0 and 1.
- Always report $x$ and $n$ beside the interval.

**Error traps**

- Treating a zero-width interval as certainty.
- Assuming a large $n$ alone makes the formula safe.
- Treating the four added observations as real data.
- Expecting the adjustment to fix biased or dependent sampling.
