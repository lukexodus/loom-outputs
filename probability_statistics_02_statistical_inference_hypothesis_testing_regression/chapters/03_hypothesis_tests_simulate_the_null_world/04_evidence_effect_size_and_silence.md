## Evidence, Effect Size and Silence

### Advance Organizer

You can already get two things from data:

- **Permutation test (ch03.it03):** shuffle the group labels to see how often a "no difference" world produces a gap at least as large as yours. That share is the **p-value**.
- **Percentile bootstrap (ch02.it02):** resample your data with replacement, recompute the estimate many times, and keep the middle 95% as an **interval**.

This unit puts them together to answer the question people care about: **how big is the difference, how sure are we, and is it big enough to matter?**

```mermaid
flowchart LR
    D["Data from two groups"] --> E["Estimate: how big?"]
    D --> I["Bootstrap interval: how uncertain?"]
    D --> P["Shuffle p-value: how surprising if no difference?"]
    T["Smallest change worth acting on"] --> V["Verdict"]
    E --> V
    I --> V
    P --> V
```

> [!question] Entry Prediction  
> An office tries a new request form and measures minutes per request.
>
> - **Study A:** the new form saves 6 minutes on average, p = 0.19.
> - **Study B:** the new form saves 1 minute on average, p = 0.0011.
>
> (1) Which study saw the bigger saving? (2) Does Study A show that the new form does nothing? Commit to both answers now.

> [!check]- Answer & Why  
> (1) **Study A.** It saw 6 minutes and Study B saw 1. A p-value is not a measure of size.
>
> (2) **No.** p = 0.19 says that a gap like this is not very unusual when labels are shuffled. It does not say the true saving is zero. You need an interval to see which savings remain plausible.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a small study

Sixteen requests are randomly assigned, 8 to each form. These are invented teaching data.

| Form | Minutes per request | Total | Mean |
| --- | --- | --- | --- |
| Old | 34, 41, 52, 29, 47, 38, 55, 40 | 336 | 42 |
| New | 31, 28, 45, 36, 26, 50, 33, 39 | 288 | 36 |

The observed saving is $42 - 36 = 6$ minutes.

Before the study, the office decided two things. It set $\alpha = 0.05$ (the p-value cutoff). It also decided that retraining staff is worthwhile only if the new form saves **at least 5 minutes** per request.

#### Run the experiment

Save this as `evidence.py` and run `python evidence.py` (it needs NumPy). Read it for what it does. You do not need to write it.

```python
import numpy as np

def study(old, new, seed=1, reps=20_000):
    rng = np.random.default_rng(seed)
    old, new = np.array(old, float), np.array(new, float)
    saving = old.mean() - new.mean()            # effect size, in minutes

    # Null world: the form label makes no difference, so shuffle it
    pooled, n = np.concatenate([old, new]), len(old)
    extreme = 0
    for _ in range(reps):
        s = rng.permutation(pooled)
        if abs(s[:n].mean() - s[n:].mean()) >= abs(saving) - 1e-9:
            extreme += 1
    p = (extreme + 1) / (reps + 1)

    # Bootstrap: resample inside each group, keeping the labels
    boot = [rng.choice(old, len(old)).mean() - rng.choice(new, len(new)).mean()
            for _ in range(reps)]
    lo, hi = np.percentile(boot, [2.5, 97.5])
    return saving, lo, hi, p

def show(name, result):
    saving, lo, hi, p = result
    print(f"{name:10s} saving={saving:5.2f}  95% interval=({lo:5.2f}, {hi:5.2f})  p={p:.4g}")

def fake_group(n, mean, sd, seed):              # data with an exact mean and SD
    x = np.random.default_rng(seed).normal(size=n)
    return (x - x.mean()) / x.std(ddof=1) * sd + mean

old = [34, 41, 52, 29, 47, 38, 55, 40]
new = [31, 28, 45, 36, 26, 50, 33, 39]

show("A", study(old, new))
show("B", study(fake_group(2000, 42, 10, 10), fake_group(2000, 41.0, 10, 11)))
show("C", study(fake_group(2000, 42, 10, 20), fake_group(2000, 41.9, 10, 21)))
show("D", study(fake_group(200, 42, 10, 30), fake_group(200, 33, 10, 31)))
for k in (1, 4, 16):
    show(f"A x{k}", study(old * k, new * k))
```

Printed output (other NumPy versions may change the last digits):

```text
A          saving= 6.00  95% interval=(-1.88, 13.75)  p=0.1921
B          saving= 1.00  95% interval=( 0.39,  1.62)  p=0.0011
C          saving= 0.10  95% interval=(-0.52,  0.72)  p=0.7499
D          saving= 9.00  95% interval=( 7.05, 10.92)  p=5e-05
A x1       saving= 6.00  95% interval=(-1.88, 13.75)  p=0.1921
A x4       saving= 6.00  95% interval=( 2.00,  9.94)  p=0.00525
A x16      saving= 6.00  95% interval=( 4.02,  7.95)  p=5e-05
```

#### Worked example: report Study A

**Step 1. State the size.** The new form saved an estimated 6 minutes per request.  
*Why first:* size is what the office will act on.

**Step 2. State the uncertainty.** The 95% interval runs from about −1.9 to 13.8 minutes. A negative saving means the new form is slower.  
*Why:* another 16 requests would give a different estimate.

**Step 3. State the test.** p = 0.19, which is above 0.05, so we **fail to reject** the null hypothesis of no difference.  
*Why that wording:* the study did not produce enough evidence against "no difference." It also did not establish "no difference."

**Step 4. Compare with what matters.** The interval includes a slight slowdown, zero, savings under 5 minutes and savings well over 5 minutes.  
*Why:* these lead to different decisions, and this study cannot separate them.

**Report:** "The new form saved an estimated 6 minutes per request (95% interval −1.9 to 13.8; p = 0.19). The study is inconclusive about whether it saves the 5 minutes needed to justify retraining."

#### Representational: four studies on one line

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 260" width="100%" role="img">  
<title>Four intervals against zero and the 5-minute threshold (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="130" y1="215" x2="600" y2="215" stroke-width="1" />  
<line x1="252" y1="40" x2="252" y2="215" stroke-width="1" opacity="0.4" />  
<line x1="142" y1="40" x2="142" y2="215" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="362" y1="40" x2="362" y2="215" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="210.6" y1="65" x2="554.5" y2="65" stroke-width="4" />  
<line x1="260.6" y1="105" x2="287.6" y2="105" stroke-width="4" />  
<line x1="240.6" y1="145" x2="267.8" y2="145" stroke-width="4" />  
<line x1="407.1" y1="185" x2="492.2" y2="185" stroke-width="4" />  
</g>  
<g fill="currentColor">  
<circle cx="384" cy="65" r="6" />  
<circle cx="274" cy="105" r="5" />  
<circle cx="254.2" cy="145" r="5" />  
<circle cx="450" cy="185" r="6" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="20">Saving in minutes, with 95% intervals (svg_diagram)</text>  
<text x="10" y="70">A: 8 per group</text>  
<text x="10" y="110">B: 2000 per group</text>  
<text x="10" y="150">C: 2000 per group</text>  
<text x="10" y="190">D: 200 per group</text>  
<text x="590" y="70">p = 0.19</text>  
<text x="590" y="110">p = 0.0011</text>  
<text x="590" y="150">p = 0.75</text>  
<text x="590" y="190">p = 0.00005</text>  
<text x="142" y="232" text-anchor="middle">−5</text>  
<text x="252" y="232" text-anchor="middle">0</text>  
<text x="362" y="232" text-anchor="middle">+5</text>  
<text x="472" y="232" text-anchor="middle">10</text>  
<text x="582" y="232" text-anchor="middle">15</text>  
<text x="362" y="252" text-anchor="middle">dashed lines: smallest change that matters</text>  
</g>  
</svg>

#### Abstract: the invariant rule

- **Effect size:** how large the difference is, in meaningful units, such as minutes or percentage points. What you compute from data is an **estimate** of it.
- **Statistical significance:** $p \le \alpha$. The data would be unusual in the null world.
- **Practical significance:** the effect is large enough to matter for the decision. You judge this with a threshold from the real situation, ideally set before seeing the data.
- **Failing to reject:** $p > \alpha$. The test has not ruled against the null. This is not proof of the null.

So replace a bare "p < 0.05" with: **estimate, interval, p-value, and comparison with the threshold.**

```mermaid
flowchart TD
    Q1{"Whole interval at or above +5?"} -->|yes| W["Saving large enough to matter"]
    Q1 -->|no| Q2{"Whole interval strictly between -5 and +5?"}
    Q2 -->|yes| S["Any effect is too small to matter"]
    Q2 -->|no| Q3{"Whole interval at or below -5?"}
    Q3 -->|yes| H["Slowdown large enough to matter"]
    Q3 -->|no| U["Practical question still undecided"]
```

These verdicts are only as trustworthy as the interval and the data behind it.

### First-Principles Mechanism & Misconceptions

#### Why p is not the size of the effect

The p-value asks: "How often does shuffling produce a gap at least this large?" The answer depends on three things:

1. **The gap.** Bigger gaps are harder to get by shuffling.
2. **The spread.** Noisier data make big shuffled gaps more common.
3. **The sample size.** Averages of more observations wander less.

The formula you know shows the third effect: the standard error of one group's mean is $\sigma/\sqrt{n}$. Four times the data gives **half** the standard error.

The `A x1`, `x4` and `x16` rows show this. They repeat Study A's values to mimic hypothetical larger studies with the same gap and almost the same spread.

| Per group | Saving | Interval width | p |
| --- | --- | --- | --- |
| 8 | 6 | about 15.6 | 0.19 |
| 32 | 6 | about 7.9 | 0.0053 |
| 128 | 6 | about 3.9 | 0.00005 |

The saving never changed. The p-value fell and the interval narrowed.

**Never do this with real results.** Copied rows are not new, independent observations. This is a thought experiment only.

#### Misconception 1: "Not significant means no effect"

> [!question] Predict  
> Studies A and C both have p above 0.05. A colleague says, "Both show the new form has no effect." Is the conclusion equally bad for both?

> [!check]- Answer & Why  
> **Refute:** No. A's interval (−1.9 to 13.8) still includes large savings. C's interval (−0.5 to 0.7) lies far inside the ±5 minute limits.
>
> **Repair:** A is **inconclusive**. C supports "any effect of this form is too small to matter here." Even C does not prove the effect is exactly zero. The interval, not the large p-value, carries the information about size.

The reason is built into the calculation. The p-value is computed **by assuming** the null is true. It therefore cannot be the probability that the null is true. p = 0.19 does not mean "a 19% chance the form does nothing."

#### Misconception 2: "A smaller p means a bigger effect"

> [!question] Predict  
> Study D and the `A x16` study both print p = 5e-05. Must their savings be equal?

> [!check]- Answer & Why  
> **Refute:** No. D saved 9 minutes and `A x16` saved 6. With 20,000 shuffles, the smallest possible add-one p-value is $1/20{,}001 \approx 0.00005$. Both studies hit that floor because no shuffle reached their gap.
>
> **Repair:** read size from the estimate and its interval. Read p only as surprise under the null. Note also that `A x16` has an interval of 4.0 to 7.9: the saving is clearly different from zero, yet whether it reaches 5 minutes is **still undecided**.

#### Contrast with a formula

For the old-form group alone (mean 42, $s = 8.85$, $n = 8$), Student's t gives:

$$
42 \pm 2.365 \times \frac{8.85}{\sqrt{8}} = 42 \pm 7.4 \quad\Rightarrow\quad (34.6,\ 49.4)
$$

Bootstrapping that same group (20,000 resamples, seed 1) gives about (36.4, 47.8), which is narrower. With very small samples, the percentile bootstrap tends to be **too narrow**. Simulation does not create information that 8 values lack. The formula has its own assumption: with so few values, the data should be roughly bell-shaped.

This comparison describes one group's mean. It is not an interval for the saving.

#### Boundary conditions

- **Design comes first.** Random assignment supports reading the gap as caused by the form. If slow requests were mostly sent to the old form, neither p nor the interval repairs that.
- **Dependence matters.** If one clerk handles a whole batch, shuffling or resampling single requests can overstate the evidence.
- **95% describes the procedure.** Over repeated studies, a well-behaved method captures the true value about 95% of the time. It is not a 95% probability for this one interval.
- **0.05 is not a cliff.** p = 0.049 and p = 0.051 are nearly the same evidence. A simulated p-value also has Monte Carlo error.
- **Fishing breaks the meaning.** Suppose you make 20 independent comparisons and no real differences exist. The chance that at least one gives $p \le 0.05$ is about $1 - 0.95^{20} \approx 0.64$. Reporting only that one is badly misleading. State how many comparisons you tried.

### Contrasting Cases

| Study | Statistically significant? | What the interval says | Verdict |
| --- | --- | --- | --- |
| A: 6 min, (−1.9, 13.8) | No | Very different savings remain plausible | Inconclusive |
| B: 1 min, (0.4, 1.6) | Yes | Saving is well below 5 | Detectable but too small to matter |
| C: 0.1 min, (−0.5, 0.7) | No | Effect is well inside ±5 | No practically important effect indicated |
| D: 9 min, (7.1, 10.9) | Yes | Saving is above 5 | Detectable and large enough |

**Is it an effect size?**

| Statement | Effect size? | Why |
| --- | --- | --- |
| "6 minutes faster" | Yes | Gives amount and direction |
| "On-time completion rose 4 percentage points" | Yes | Gives amount and direction |
| "p = 0.0011" | **No** | Measures surprise under the null |
| "2,000 requests per group" | **No** | Measures the amount of data |

#### Faded example

A hypothetical Study F prints: `saving=4.20 95% interval=(1.10, 7.30) p=0.008`. The threshold is still 5 minutes.

**Step 1 (done).** The new form saved an estimated 4.2 minutes per request.

> [!question] Complete steps 2 to 4  
> State the uncertainty, the test result and the practical verdict. Then finish this sentence: "It would be wrong to say the form is not worthwhile because…"

> [!check]- Answer & Why  
> **Step 2:** the 95% interval is 1.1 to 7.3 minutes.
>
> **Step 3:** p = 0.008 is below 0.05, so we reject the null of no difference.
>
> **Step 4:** the interval includes savings both below and above 5, so the practical question is undecided.
>
> It would be wrong to call it not worthwhile because savings up to about 7 minutes remain plausible, even though the estimate is below 5. Calling it worthwhile would also go too far.

### Exit Check (Unassisted Production)

Answer each one in writing before opening its key.

> [!question] 1. Mechanism recall  
> Explain why the same 6-minute saving can give p = 0.19 in one study and a very small p in another.

> [!check]- Answer & Why  
> The p-value depends on the gap **relative to how much gaps vary by chance**. More data (or less spread) makes shuffled gaps cluster closer to zero, so a 6-minute gap becomes more unusual. The saving itself need not change.

> [!question] 2. Discrimination  
> Two tutoring methods are compared, and 3 marks is the smallest difference that matters. Positive numbers favour the new method.
>
> - Study G: 0.4 marks, interval (−0.9, 1.7), p = 0.55
> - Study H: 2.0 marks, interval (−6, 10), p = 0.62
>
> Which supports "no important difference"?

> [!check]- Answer & Why  
> **G only.** Its whole interval lies inside ±3. H allows a large advantage for either method, so it is inconclusive. The two large p-values look alike, but the intervals answer different amounts of the question.

> [!question] 3. Novel transfer  
> A school sends reminders to 40 randomly chosen students and none to 40 others. On-time submission is 70% with reminders and 60% without. The interval for the difference is (−11, 31) percentage points and p = 0.48. The school would adopt reminders for a gain of at least 5 points. A report says, "Reminders do not work." Rewrite that sentence.

> [!check]- Answer & Why  
> "On-time submission was an estimated 10 percentage points higher with reminders (95% interval −11 to 31; p = 0.48). The study is inconclusive: it is compatible with harm, no effect or a worthwhile gain."
>
> The estimate being above 5 does not justify adoption on its own, because the interval extends far below 5. A larger randomized study would narrow the uncertainty.

> [!question] 4. Spiral link (ch02.it02)  
> Describe how to build the percentile interval for Study A's saving. Why are labels kept here but shuffled in the permutation test? With four times as much similar data, roughly what happens to the width?

> [!check]- Answer & Why  
> Resample 8 old values with replacement from the old group and 8 new values from the new group. Subtract the new mean from the old mean. Repeat many times and take the 2.5% and 97.5% quantiles.
>
> Labels are kept because the bootstrap imitates **repeating the study with whatever difference the data show**. Shuffling imitates **a world with no difference**.
>
> The width roughly halves, since uncertainty scales about like $1/\sqrt{n}$. In the output it went from about 15.6 to 7.9.

### Retention Anchors

**Primitives**

- **Effect size:** how much, in real units.
- **Interval:** how uncertain the estimate is.
- **p-value:** how surprising the data are in the null world.
- **Threshold:** how much is enough to matter.

**Causal edges**

- More data → narrower interval.
- More data, same nonzero gap and spread → usually a smaller p.
- More spread → wider interval and weaker evidence.

**Refuted**

- "p > 0.05, so there is no effect." Check what the interval still allows.
- "Smaller p, so bigger effect." Check the estimate.
- "Significant, so important." Compare the interval with the threshold.

**One-line habit:** say how big, how uncertain, how surprising, and whether it matters.
