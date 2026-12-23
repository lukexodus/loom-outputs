## Many Tests and Family-Wise Error

### Advance Organizer

**Position.** In Chapter 6 you asked what one significant result is worth. This unit asks what happens when one study runs many tests.

**Prerequisite refreshers**

- **What a significant result is worth:** how often it is false depends on the share of tested effects that are real and on the power, not on α alone.
- **Permutation test:** shuffle the group labels many times to see which statistics arise when the labels do not matter.
- **p-value:** the tail proportion of the null distribution at least as extreme as what you observed.
- **Type I and Type II errors:** a false alarm and a miss.

**Problem solved.** A rule that raises a false alarm 5% of the time per test can raise at least one false alarm far more often per study.

| New term or symbol | Meaning |
| --- | --- |
| **Family** | The set of tests whose false alarms you want to limit *together*, chosen before seeing results |
| $m$ | Number of tests in the family |
| **Family-wise error rate (FWER)** | The long-run chance of **at least one** false alarm in the family |

> [!question] Entry Prediction  
> Twenty supplements are tested for an effect on memory, each on its own separate group. **None works.** Each test uses α = 0.05.
>
> 1. The chance of at least one "significant" supplement is closest to 5%, 35%, 65%, or 100%?
> 2. Across many such tests, do the p-values bunch near 1, bunch near 0.5, or spread evenly?

> [!check]- Answer & Why
>
> 1. **About 64%.** Each test is another opportunity for a false alarm, and you count the study as "having a finding" if any one opportunity succeeds.
> 2. **Spread evenly** from 0 to 1, given an exact null and a continuous statistic. A true null does not push p towards "very non-significant".

### Concrete-to-Abstract Model

#### Simulate first

Each test measures the change in score for 25 people. The changes are normally distributed with a known standard deviation of 1. A true mean of 0 means the supplement does nothing. Part B makes 5 of the 20 supplements work.

```python
import random
from math import erfc, sqrt

def p_value(true_mean):                    # one test: 25 people, sd known to be 1
    total = 0
    for i in range(25):
        total += random.gauss(true_mean, 1)
    z = total / sqrt(25)                   # sample mean's distance from 0, in SEs
    return erfc(abs(z) / sqrt(2))          # two-sided normal tail area

def holm(pairs):                           # pairs of (p, is_real)
    rejected = []
    left = len(pairs)
    for p, is_real in sorted(pairs):       # smallest p first
        if p > 0.05 / left:
            break                          # first miss: stop for good
        rejected.append(is_real)
        left -= 1
    return rejected

def run(n_real, studies=10_000):
    alarms = {"none": 0, "Bonferroni": 0, "Holm": 0}
    found = {"none": 0, "Bonferroni": 0, "Holm": 0}
    tenths = [0] * 10                      # histogram of true-null p-values
    for s in range(studies):
        pairs = []
        for t in range(20):
            is_real = t < n_real
            p = p_value(0.56 if is_real else 0.0)
            pairs.append((p, is_real))
            if not is_real:
                tenths[min(int(p * 10), 9)] += 1
        rejected = {
            "none":       [r for p, r in pairs if p <= 0.05],
            "Bonferroni": [r for p, r in pairs if p <= 0.05 / 20],
            "Holm":       holm(pairs),
        }
        for rule, hits in rejected.items():
            if False in hits:              # at least one true null rejected
                alarms[rule] += 1
            found[rule] += sum(hits)       # True counts as 1
    for rule in alarms:
        line = f"  {rule:10s} FWER={alarms[rule] / studies:.3f}"
        if n_real > 0:
            line += f"  power={found[rule] / (studies * n_real):.3f}"
        print(line)
    return tenths

random.seed(2)
print("A) 20 true nulls")
tenths = run(0)
print("  share of null p-values in each tenth:")
print(" ", " ".join(f"{c / sum(tenths):.3f}" for c in tenths))
print("B) 5 real effects, 15 true nulls")
run(5)
```

Printed output:

```text
A) 20 true nulls
  none       FWER=0.643
  Bonferroni FWER=0.049
  Holm       FWER=0.049
  share of null p-values in each tenth:
  0.100 0.101 0.101 0.099 0.100 0.100 0.101 0.099 0.100 0.100
B) 5 real effects, 15 true nulls
  none       FWER=0.531  power=0.796
  Bonferroni FWER=0.036  power=0.412
  Holm       FWER=0.040  power=0.423
```

"none" means no correction. Here **power** is the share of real effects detected. The two corrections are explained below.

#### Why 0.643: twenty 20-sided dice

One true null at α = 0.05 behaves like a 20-sided die on which face 1 means "false alarm". Twenty independent tests are twenty such dice.

"At least one" is easiest to find through its opposite, "none":

$$
P(\text{no false alarm}) = 0.95^{20} \approx 0.358
$$

$$
\text{FWER} = 1 - 0.95^{20} \approx 0.642
$$

The simulated 0.643 differs only by Monte Carlo error. The *average* number of false alarms is $20 \times 0.05 = 1$, but some studies get none and others get two or more.

| Tests $m$ (all null, independent) | 1 | 2 | 5 | 10 | 20 | 100 |
| --- | --- | --- | --- | --- | --- | --- |
| FWER, no correction | 0.050 | 0.098 | 0.226 | 0.401 | 0.642 | 0.994 |

```mermaid
flowchart TD
    A["Each true null: 0.05 chance of a false alarm"] --> B["20 independent true nulls: 20 chances"]
    B --> C["At least one false alarm: about 0.64"]
    C --> D["Correction: demand a smaller p from each test"]
    D --> E["Family-wise error rate at most 0.05"]
    D --> F["Real effects clear the bar less often"]
    F --> G["More Type II errors"]
```

**Invariant:** FWER is the chance that *at least one true null* is rejected. Rejecting a false null never counts against it.

#### Why true-null p-values are uniform

Picture a null distribution made of 100 equally likely statistic values with no ties, lined up from most extreme to least. An observed value in position 7 has $p = 7/100$.

If the null is true, your observed statistic is just one more draw from that same distribution, so every position is equally likely. Therefore $p \le 0.05$ happens for positions 1 to 5, which is 5% of the time. Likewise $p \le 0.50$ happens 50% of the time:

$$
P(p \le u) = u \quad \text{for every } u \text{ from 0 to 1}
$$

This is what **uniform** means: equal-width intervals get equal shares, as in the ten values of 0.100 above.

**Boundary conditions**

| Situation | What true-null p-values do |
| --- | --- |
| Exact null, continuous statistic (the simulation) | Exactly uniform |
| Exact binomial test, 20 coin flips | Move in jumps; $P(p \le 0.05) = 0.041$, so FWER for 20 such tests is 0.57 |
| Permutation test, 3 versus 3, difference in means | Smallest two-sided p is $2/20 = 0.10$; never significant at 0.05 |
| Normal curve used with estimated $s$, $n = 5$ | Too many small values; $P(p \le 0.05) = 0.12$, FWER for 20 tests is 0.93 |
| One-sided test, truth far in the opposite direction | Bunch near 1 |
| Real effect in the tested direction | Bunch near 0 |

#### Formula versus simulation as the source of p

| Route | p-value under a true null | Floor on p |
| --- | --- | --- |
| z formula, normal data, σ known | Exactly uniform | None |
| t formula | Exactly uniform for normal data; otherwise approximate | None |
| Permutation, $B$ random shuffles, add-one | Steps of $1/(B+1)$; valid if labels are exchangeable | $1/(B+1)$ |
| Bootstrap interval, inverted into a test | Only approximately uniform; can be poor for small samples or extremes | Limited by the number of resamples |

#### Two corrections

**Bonferroni:** reject a test only if $p \le \alpha/m$. With 20 tests the bar is $0.05/20 = 0.0025$.

*Why it works:* the chance of "A or B or C" can never exceed the sum of their separate chances, because the sum counts overlaps more than once. With $m_0$ true nulls:

$$
\text{FWER} \le m_0 \times \frac{\alpha}{m} \le \alpha
$$

No independence is needed.

**Holm:** sort the p-values from smallest to largest. Compare them in turn with $\alpha/m$, then $\alpha/(m-1)$, then $\alpha/(m-2)$, and so on. **Stop at the first failure.** Reject everything before it and nothing from it onwards.

*Why it works:* consider the first true null in the sorted list. At most $m - m_0$ false nulls can sit ahead of it, so the bar it faces is no looser than $\alpha/m_0$. A false alarm therefore requires some true null to have $p \le \alpha/m_0$. The chance of that is at most $m_0 \times \alpha/m_0 = \alpha$. This also needs no independence.

Holm's first bar equals Bonferroni's and its later bars are looser, so **Holm rejects everything Bonferroni rejects, and sometimes more**. When every null is true, both raise an alarm exactly when the smallest p is at most $\alpha/m$, which explains the matching 0.049.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: five tests, α = 0.05

The raw p-values are A = 0.040, B = 0.002, C = 0.300, D = 0.014, E = 0.011.

**Step 1: fix the family.** All five were planned outcomes, so $m = 5$. *Why first:* choosing the family after seeing p-values lets the results set their own bar.

**Step 2: Bonferroni.** The bar is $0.05/5 = 0.01$. Only B passes.

**Step 3: sort for Holm, then walk down.** *Why sort:* the strongest evidence must pass the strictest bar, and each rejection loosens the next one.

| Order | Test | p | Holm bar | Decision |
| --- | --- | --- | --- | --- |
| 1 | B | 0.002 | 0.05/5 = 0.0100 | Reject |
| 2 | E | 0.011 | 0.05/4 = 0.0125 | Reject |
| 3 | D | 0.014 | 0.05/3 = 0.0167 | Reject |
| 4 | A | 0.040 | 0.05/2 = 0.0250 | **Fail: stop** |
| 5 | C | 0.300 | not tested | Retain |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 370" width="100%" role="img" aria-label="Holm staircase (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Holm staircase versus Bonferroni bar (svg_diagram)</title>  
<path d="M65 30 V320 H485" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="56" y="324" text-anchor="end">0</text>  
<text x="56" y="271" text-anchor="end">.01</text>  
<text x="56" y="192" text-anchor="end">.025</text>  
<text x="56" y="60" text-anchor="end">.05</text>  
<line x1="65" y1="267.3" x2="485" y2="267.3" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<path d="M65 267.3 H147.5 V254.1 H232.5 V232.1 H317.5 V188.2 H402.5 V56.4 H485" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="105" cy="309.5" r="4" />  
<circle cx="190" cy="262" r="4" />  
<circle cx="275" cy="246.2" r="4" />  
<circle cx="360" cy="109.1" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="445" cy="30" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="445" y="18" text-anchor="middle">.300 (off scale)</text>  
<text x="105" y="338" text-anchor="middle">B .002</text>  
<text x="190" y="338" text-anchor="middle">E .011</text>  
<text x="275" y="338" text-anchor="middle">D .014</text>  
<text x="360" y="338" text-anchor="middle">A .040</text>  
<text x="445" y="338" text-anchor="middle">C .300</text>  
<text x="275" y="362" text-anchor="middle">Solid: Holm bar. Dashed: Bonferroni bar. Filled dot: Holm rejects.</text>  
</svg>

**Result:** with no correction there are 4 rejections (B, E, D, A), with Holm 3, and with Bonferroni 1.

#### Faded practice

> [!question] Complete the missing steps
>
> 1. Eight independent true nulls are each tested at 0.05. FWER = $1 - (___)^{__} = ___$. What is the Bonferroni bar?
> 2. Four tests have P = 0.022, Q = 0.200, R = 0.010, S = 0.019. Sort them, write Holm's four bars, and list the rejections.

> [!check]- Answer & Why
>
> 1. $1 - 0.95^8 \approx 0.337$. The Bonferroni bar is $0.05/8 = 0.00625$. The exponent is 8 because all eight tests must stay quiet for the family to stay quiet.
> 2. Sorted: R 0.010, S 0.019, P 0.022, Q 0.200. Bars: 0.0125, 0.0167, 0.025, 0.05. **Only R is rejected.** S fails at 0.0167, so the procedure stops. P is below 0.025, but that bar is never reached: it is earned only by rejecting S first.

#### Misconception repair

**Misconception 1: "Each test used 0.05, so the study's risk is 0.05."**  
α = 0.05 limits one rule applied to one true null. "Something in the study came out significant" is a different rule with many routes to success. With 20 independent nulls its false-alarm rate is 0.64.

The exact figure depends on how the tests are related. If all 20 were identical copies of one test, FWER would stay at 0.05. In general, with each test at exactly 0.05 and all nulls true, FWER lies between 0.05 and $\min(1, 0.05m)$. Bonferroni and Holm remain valid under dependence, though they may be stricter than necessary.

**Misconception 2: "If nothing is going on, p should be close to 1."**  
Under an exact null with a continuous statistic, p between 0.00 and 0.10 is as likely as p between 0.90 and 1.00. One p of 0.93 is not stronger support for the null than one p of 0.43. Neither establishes that there is no effect.

#### What the correction costs

In simulation B, Bonferroni cut power from 0.796 to 0.412: real effects were detected about half as often. Holm recovered a little, to 0.423. To keep power under a stricter bar, plan a larger sample before collecting data.

A correction also cannot repair an invalid p-value. It assumes each true null satisfies $P(p \le u) \le u$. The $n = 5$ normal-curve shortcut above breaks that condition.

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the mechanism  
> A colleague ran 15 independent tests at 0.05, found one with p = 0.03, and says, "My false-alarm risk is 5%." In your own words, explain what is wrong, what correction you would apply, and what it costs.

> [!check]- Answer & Why  
> The 5% applies to each test separately. The claim "at least one of my tests worked" had 15 chances to succeed: if all nulls are true, its false-alarm rate is $1 - 0.95^{15} \approx 0.54$.
>
> Bonferroni's bar is $0.05/15 \approx 0.0033$, and 0.03 does not pass. Holm's first bar is the same, so if 0.03 is the smallest p-value, Holm rejects nothing.
>
> The cost is power: a smaller bar makes real effects harder to detect. Failing to reject after correction does not show that the effect is zero.

> [!question] 2. Transfer to a new design  
> An office tests whether a new form layout changes completion time, separately in 6 departments. Each permutation test uses $B = 99$ random shuffles with the add-one p-value. The report says: "After Bonferroni, no department was significant, so the layout makes no difference."
>
> a. Find the flaw and give a fix.  
> b. A rerun with $B = 9999$ gives 0.0004, 0.0095, 0.0110, 0.0300, 0.2100, 0.7400. Apply Holm at 0.05.  
> c. State what the result supports, given that layouts were randomly assigned to people within each department.

> [!check]- Answer & Why  
> **a.** The smallest possible p is $1/100 = 0.01$, but the bar is $0.05/6 \approx 0.0083$. No data could have passed, so "none significant" says nothing about the layout. At least $B = 119$ is needed to make passing possible. A much larger value such as 9999 is better, because it gives finer steps and less Monte Carlo error. Holm would not have helped, since its first bar is the same.
>
> **b.** Bars are 0.0083, 0.0100, 0.0125, 0.0167, 0.025, 0.05. The first three pass (0.0004, 0.0095, 0.0110). The fourth fails (0.0300 > 0.0167), so stop. **Three departments are rejected.** Bonferroni would reject one.
>
> **c.** Random assignment supports a causal claim that the layout changed completion time in those three departments, with the chance of any false rejection across the six held to 0.05. Report effect sizes and intervals to judge whether the changes matter in practice. It does not show zero effect in the other three, and it does not by itself extend to offices that were not sampled.

### Retention Anchors

**Core primitives**

- **FWER:** the chance of at least one false rejection in the family.
- **Uniform null p-values:** $P(p \le u) = u$.
- **Bonferroni:** every test faces $\alpha/m$.
- **Holm:** sort, use bars $\alpha/m, \alpha/(m-1), \ldots, \alpha$, and stop at the first failure.

**Causal edges**

- More true nulls tested → more chances for a false alarm → higher FWER (identical copies are the exception).
- Stricter bar → fewer false alarms → more misses → larger samples needed for the same power.

**Boundary conditions**

- $1 - 0.95^m$ requires independent tests, all nulls true, and each rejecting with chance exactly 0.05.
- Exact uniformity requires an exact null and a continuous statistic. Discrete tests move in jumps.
- Both corrections work under dependence, but only with valid p-values.
- Decide the family before seeing results. Label anything outside the planned family as exploratory.
- With simulated p-values, check that the smallest possible p can get below $\alpha/m$.
