## Confidence Intervals by Bootstrap

### Advance Organizer

**Goal.** You have two systems, A and B, scored on the same questions. You will compute how much B beats A, and how far that number could move if you had drawn a different set of questions.

**Prerequisite refreshers.**

- From Metrics and Scorers: a **scorer** turns each model output into a number, such as 1 for correct and 0 for wrong, and you log it for every example.
- From Variance, Sampling, and Estimators: your questions are a **sample** from a larger **population** of questions you care about, and the **standard error** measures how much a sample average typically moves from one sample to another.

**When this procedure applies.** Use it when both systems were scored on the same examples, and those examples were drawn independently from the kind of input you care about.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| Paired per-example difference | For each question, B's score minus A's score |
| Bootstrap resampling | Redrawing your own sample many times to see how much the average moves |
| Confidence interval | A range of plausible values, built by a method with a stated long-run success rate |

> [!question] Entry Prediction  
> On the same 100 questions, A scores 0.75 and B scores 0.79.
>
> 1. If you drew 100 new questions, would the gap be exactly 0.04 again?
> 2. You shuffle A's scores and B's scores separately, losing track of which question each came from. Have you lost anything useful?

> [!check]- Answer & Why
>
> 1. Probably not. A different set contains a different mix of easy and hard questions, so the gap moves.
> 2. Yes. The averages stay the same, but you can no longer see whether A and B disagree on a few questions or on many. That controls how much the gap can move.

### Conceptual Why + Worked Example

#### Step 1: Subtract question by question

Start with five questions.

| Question | A | B | $d_i = B_i - A_i$ |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 0 |
| 2 | 0 | 1 | +1 |
| 3 | 1 | 1 | 0 |
| 4 | 0 | 1 | +1 |
| 5 | 1 | 0 | −1 |

The mean difference is $\bar d = (0+1+0+1-1)/5 = 0.2$. This equals B's accuracy (0.8) minus A's (0.6).

**Why subtract first?** A very easy question gives both systems 1, and a very hard one gives both 0. Either way $d_i = 0$, so shared difficulty cancels. What remains is where the systems actually differ.

#### Step 2: Resample with replacement

You cannot easily collect thousands of fresh question sets. Your sample is your best available picture of the population, so you imitate "drawing a new set" by drawing from it.

**With replacement** means that after picking a question, you put it back, so it can be picked again. Each redraw has the same size $n$ as the original.

| Resample | Questions drawn | Differences | Mean |
| --- | --- | --- | --- |
| 1 | 2, 2, 4, 1, 3 | 1, 1, 1, 0, 0 | 0.6 |
| 2 | 5, 1, 5, 3, 4 | −1, 0, −1, 0, 1 | −0.2 |
| 3 | 1, 4, 2, 5, 3 | 0, 1, 1, −1, 0 | 0.2 |

**Why replacement?** Drawing 5 of 5 without replacement returns the same set every time, only reordered. The mean would never move.

#### Step 3: Cut off the extremes

Repeat step 2 many times, say $B_{\text{boot}} = 10{,}000$, and sort the means. A **percentile** is a position in that sorted list: the 2.5th percentile has 2.5% of the values below it.

A **95% percentile interval** runs from the 2.5th to the 97.5th percentile. With 10,000 means, that leaves about 250 outside each end.

```mermaid
flowchart TD
    S["Scores for A and B, same n questions"] --> D["d = B - A, shape (n,)"]
    D --> G["d[idx], shape (B_boot, n)"]
    I["Random indices idx, shape (B_boot, n)"] --> G
    G --> M["mean over dim 1, shape (B_boot,)"]
    M --> Q["2.5th and 97.5th percentiles"]
    Q --> C["Interval (low, high)"]
```

#### Step 4: Run it on 100 questions

| Outcome | Count | $d_i$ |
| --- | --- | --- |
| Both right | 70 | 0 |
| Only B right | 9 | +1 |
| Only A right | 5 | −1 |
| Both wrong | 16 | 0 |

A is right on 75, B on 79, so $\bar d = 0.04$.

```python
import torch

def bootstrap_ci(d, B_boot=10_000, seed=0):
    d = d.float()                        # mean and quantile need floats
    n = d.numel()                        # number of questions
    g = torch.Generator().manual_seed(seed)   # makes the run repeatable
    idx = torch.randint(0, n, (B_boot, n), generator=g)  # with replacement
    means = d[idx].mean(dim=1)           # (B_boot, n) -> (B_boot,)
    q = torch.tensor([0.025, 0.975])     # middle 95%
    lo, hi = torch.quantile(means, q).tolist()
    return lo, hi

d = torch.cat([torch.ones(9), -torch.ones(5), torch.zeros(86)])
print(d.mean().item())    # 0.04
print(bootstrap_ci(d))    # roughly (-0.03, 0.11)
```

Each row of `idx` is one imaginary evaluation set. `dim=1` averages across questions, leaving one mean per resample.

**Reading the result.** The observed gap is +0.04, but the interval runs from about −0.03 to +0.11. These data are compatible with B being slightly worse, equal, or clearly better.

#### Step 5: Check it with arithmetic

The average of $d_i^2$ is $14/100 = 0.14$, so the variance of $d$ is $0.14 - 0.04^2 = 0.1384$.

$$
\text{SE} = \sqrt{\frac{0.1384}{100}} \approx 0.0372
$$

For large samples, about 95% of sample averages land within 1.96 standard errors of the true mean. This gives the shortcut $0.04 \pm 1.96 \times 0.0372$, or about $[-0.033,\ 0.113]$, which agrees with the bootstrap.

**What pairing bought.** If you treated A and B as scored on unrelated question sets, the same shortcut would give about $0.04 \pm 0.117$. Pairing gives $0.04 \pm 0.073$. The gain comes from A and B tending to succeed and fail on the same questions.

#### Step 6: Four times more examples

The standard error has $\sqrt{n}$ underneath:

$$
\text{SE}_{4n} = \frac{\sigma}{\sqrt{4n}} = \frac{1}{2}\cdot\frac{\sigma}{\sqrt{n}}
$$

Here $\sigma$ is the standard deviation of the differences. **Four times the examples gives about half the width.** At $n = 400$, with the same observed mix of outcomes, the interval is about $[0.005,\ 0.075]$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" style="font-family:sans-serif;font-size:13px">  
<title>Interval width at 100 and 400 examples (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" fill="currentColor">Same observed gap, 4× the examples, half the width (svg_diagram)</text>  
<line x1="200" y1="35" x2="200" y2="165" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="200" y="35" text-anchor="middle" fill="currentColor">no difference</text>  
<text x="20" y="75" fill="currentColor">n = 100</text>  
<line x1="110" y1="70" x2="530" y2="70" stroke="currentColor" stroke-width="4" />  
<line x1="110" y1="60" x2="110" y2="80" stroke="currentColor" stroke-width="3" />  
<line x1="530" y1="60" x2="530" y2="80" stroke="currentColor" stroke-width="3" />  
<circle cx="320" cy="70" r="6" fill="currentColor" />  
<text x="20" y="130" fill="currentColor">n = 400</text>  
<line x1="215" y1="125" x2="425" y2="125" stroke="currentColor" stroke-width="4" />  
<line x1="215" y1="115" x2="215" y2="135" stroke="currentColor" stroke-width="3" />  
<line x1="425" y1="115" x2="425" y2="135" stroke="currentColor" stroke-width="3" />  
<circle cx="320" cy="125" r="6" fill="currentColor" />  
<line x1="80" y1="170" x2="560" y2="170" stroke="currentColor" />  
<text x="80" y="190" text-anchor="middle" fill="currentColor">−0.04</text>  
<text x="200" y="190" text-anchor="middle" fill="currentColor">0</text>  
<text x="320" y="190" text-anchor="middle" fill="currentColor">0.04</text>  
<text x="440" y="190" text-anchor="middle" fill="currentColor">0.08</text>  
<text x="560" y="190" text-anchor="middle" fill="currentColor">0.12</text>  
</svg>

This is a planning prediction. With 300 new questions, the observed gap itself will probably change.

**Never copy rows to get there.** `bootstrap_ci(d.repeat(4))` also prints a narrower interval, but it contains no new information. The code cannot tell that the rows are duplicates.

#### What "95%" means

**Misconception: "There is a 95% chance that this interval contains the truth."**

The **truth** here is the mean difference over the whole population. It is one fixed number. Once you compute an interval, it either contains that number or it does not.

The 95% describes the **method**: if you repeated the whole experiment many times, each time with fresh questions and a new interval, about 95% of those intervals would contain the truth. For the bootstrap this rate is approximate, and it can be noticeably off for small samples.

You can watch this happen by inventing a population where you know the truth is 0.04:

```python
g = torch.Generator().manual_seed(1)
hits = 0
for trial in range(200):
    u = torch.rand(100, generator=g)     # 100 fresh questions
    d = (u < 0.09).float() - ((u >= 0.09) & (u < 0.14)).float()
    lo, hi = bootstrap_ci(d, B_boot=2000, seed=trial)
    hits += (lo <= 0.04 + 1e-6) and (hi >= 0.04 - 1e-6)
print(hits / 200)   # expect a value near 0.95, not exactly 0.95
```

In real work you run one trial and never learn whether it was a hit or a miss.

### Faded Example

Eight questions:

- A = `[1, 0, 1, 1, 0, 0, 1, 0]`
- B = `[1, 1, 1, 0, 1, 0, 1, 1]`

> [!question] Fill the missing steps
>
> 1. Write `d` and its mean.
> 2. A resample draws questions 2, 2, 5, 4, 8, 1, 7, 6 (counting from 1). What is its mean?
> 3. Fill the blanks to get a **90%** interval:
>
> 
>
```python
idx = torch.randint(0, ____, (B_boot, ____), generator=g)
means = d[idx].mean(dim=____)
lo, hi = torch.quantile(means, torch.tensor([____, ____]))
```
>
> 4. With the same outcome mix at 32 questions, what happens to the width?

> [!check]- Answer & Why
>
> 1. `d = [0, 1, 0, -1, 1, 0, 0, 1]`, with mean $2/8 = 0.25$. This matches 0.75 − 0.50.
> 2. The drawn values are 1, 1, 1, −1, 1, 0, 0, 0, so the mean is $3/8 = 0.375$. Repeated picks count each time.
> 3. `n`, `n`, `1`, `0.05`, `0.95`. Indices range over the $n$ questions, each resample has $n$ draws, and averaging over `dim=1` removes the question axis. A 90% interval leaves 5% outside each end.
> 4. It roughly halves, since 32 is 4 × 8. With only 8 questions, treat this as a rough guide because the bootstrap has little data to imitate the population with.

### Boundary Conditions & Failure Modes

**Misconception: "Resampling will correct for a biased evaluation set."**

Suppose all 100 questions are arithmetic, but your users mostly ask reading questions. Every resample draws only from those 100 arithmetic questions. No reading question can ever appear.

Adding more arithmetic questions narrows the interval around the arithmetic gap, which may be the wrong target. **The interval reflects sampling noise, not a biased or unrepresentative set.** The fix is to collect questions that match real use.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| 10 rewordings of each base question | Rows are not independent, so the interval is too narrow | Resample whole groups of rewordings |
| A and B never disagree | Every resample mean is 0, giving `(0, 0)` | Collect more varied examples; this does not prove the systems are identical |
| Very few examples | The sample is a poor picture of the population | Report $n$ and treat the interval as rough |
| Metric is F1 | F1 is not an average of per-question scores | Draw `idx`, compute F1 for A and B on those same rows, then subtract |
| Large $n$ and `B_boot` | `idx` uses $B_{\text{boot}} \times n \times 8$ bytes | Resample in chunks |

**Noise this interval does not cover.** It varies only which questions were drawn, with the two sets of scores held fixed. Recall your Conv2d versus MLP comparison: retraining with another seed can change the scores themselves. The same holds for text generated with random sampling. Measure those by running again with different seeds.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without looking back, do the following.
>
> 1. Write `paired_bootstrap_ci(a, b, level=0.95, B_boot=10_000, seed=0)`, returning the interval for B − A.
> 2. Add `assert` tests for `a == b` and for `b` being all ones while `a` is all zeros.
> 3. On 200 questions: 110 both right, 30 only B right, 14 only A right, 46 both wrong. Estimate the 95% interval by arithmetic.
> 4. Predict the width at 800 questions.

> [!check]- Answer & Why
>
> 
>
```python
def paired_bootstrap_ci(a, b, level=0.95, B_boot=10_000, seed=0):
    assert a.shape == b.shape and a.ndim == 1
    d = b.float() - a.float()          # pair first
    n = d.numel()
    g = torch.Generator().manual_seed(seed)
    idx = torch.randint(0, n, (B_boot, n), generator=g)
    means = d[idx].mean(dim=1)
    tail = (1 - level) / 2
    q = torch.tensor([tail, 1 - tail])
    lo, hi = torch.quantile(means, q).tolist()
    return lo, hi

a = torch.tensor([1, 0, 1, 0])
assert paired_bootstrap_ci(a, a) == (0.0, 0.0)
assert paired_bootstrap_ci(torch.zeros(4), torch.ones(4)) == (1.0, 1.0)
```
>
> **Tests:** identical scores make every difference 0. In the second case every difference is 1, so every resample mean is 1.
>
> **Arithmetic:** $\bar d = 16/200 = 0.08$. The variance is $44/200 - 0.08^2 = 0.2136$, and $\text{SE} = \sqrt{0.2136/200} \approx 0.0327$. The interval is $0.08 \pm 0.064$, or about $[0.016,\ 0.144]$.
>
> **At 800:** the width falls from about 0.128 to about 0.064, assuming the new questions behave like the old ones.

> [!question] Transfer: review this claim  
> A teammate has 500 math questions, made of 10 rewordings each of 50 base questions. Resampling all 500 rows gives a 95% interval of [0.02, 0.05] for B − A. They write: "There is a 95% chance B is 2 to 5 points better on our users' traffic, which is mostly writing requests." Name three problems and a fix for each.

> [!check]- Answer & Why
>
> 1. **Rows are grouped.** Rewordings of one question tend to succeed or fail together. Resample the 50 base questions, keeping all 10 rewordings together each time. The interval will likely widen.
> 2. **Wrong population.** Math questions cannot show how B does on writing requests. Collect a representative set of writing requests with a suitable scorer. More resampling will not help.
> 3. **Wrong reading of 95%.** It is the approximate long-run success rate of the method, not a probability for this one interval. Report it as: "95% bootstrap interval for B − A on this question source: [low, high]."

### Retention Anchors

**Decision triggers**

- Same examples for both systems: subtract per example first.
- Metric is an average: resample `d`. Otherwise, resample rows and recompute the metric for both systems.
- Examples come in related groups: resample groups.

**Invariants**

- Resample size equals $n$, drawn with replacement.
- Shapes go `(n,)` → `(B_boot, n)` → `(B_boot,)` → two numbers.
- 4× the examples gives about ½ the width.
- Raising `B_boot` steadies the endpoints but does not systematically narrow the interval. Only more independent examples add information.

**Error traps**

- Using different indices for A and B, which throws away the pairing.
- Duplicating rows to shrink the interval.
- Reading 95% as the probability for one computed interval.
- Treating a narrow interval as proof that the evaluation set is representative.
