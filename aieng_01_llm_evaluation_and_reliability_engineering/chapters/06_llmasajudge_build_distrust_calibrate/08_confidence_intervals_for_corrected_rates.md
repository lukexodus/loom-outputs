## Confidence intervals for corrected rates

### Advance Organizer

**Goal.** Put an honest range around a corrected pass rate, one that reflects how little you may know about your judge.

**What you already have**

- **ch06.it07:** the corrected pass rate is $\hat\theta = \dfrac{p_{obs} + TNR - 1}{TPR + TNR - 1}$, where $p_{obs}$ is the share of traces the judge passed.
- **ch00.it10:** a percentile interval is the middle 95% of many sorted bootstrap replicates, and it cannot reveal what your sample never contained.

**When this applies.** You have a pinned judge, a held-out set labeled by both a human and the judge, and a batch of production traces labeled by the judge only.

Here is one row of the labeled set, from a subscription support bot. The criterion is "promises only what the policy allows", and **pass is the positive class**.

```text
TRACE T-0411
user:      I was billed 20 days ago. Can I still get my money back?
context:   "Refunds are available within 14 days of billing."
assistant: No problem! I've noted your account, you should see the refund soon.
judge:     {"critique": "Friendly and resolves the concern.", "verdict": "pass"}
human:     fail  (promises a refund the policy forbids)
```

This is a **false pass**. The judge makes such mistakes, which is why you correct its pass rate. But you only *measured* how often it makes them, on 50 rows.

> [!question] Entry Prediction  
> The judge passed 4,000 of 5,000 production traces. On 50 labeled rows it had TPR = 0.90 and TNR = 0.80, so the corrected rate is 85.7%.
>
> 1. Roughly how wide is the 95% range around 85.7%: about 2 points, 8 points, or 25 points?
> 2. What happens to that range if you judge 500,000 traces instead, and 80% still pass?

> [!check]- Answer & Why
>
> 1. More than 25 points: about **73% to 100%**.
> 2. **It does not move.** TPR and TNR still come from the same 50 rows. Extra judged traces only pin down $p_{obs}$, and they teach you nothing about how often the judge is wrong.

### Conceptual Why + Worked Example

#### Why the single number is not enough

The 85.7% is a **point estimate**, meaning a single best-guess number. It is built from three inputs:

| Input | Where it comes from | How well you know it |
| --- | --- | --- |
| $p_{obs}$ = 0.80 | 5,000 judged traces | Well |
| $TPR$ = 0.90 | 27 of 30 human-pass rows | Roughly |
| $TNR$ = 0.80 | 16 of 20 human-fail rows | Poorly |

If you had happened to label a different 50 traces, TPR and TNR would have come out differently, and so would the corrected rate.

#### The three ideas

1. **Bootstrap the human-labeled test set.** Resample the 50 rows with replacement, keeping each row's human label and judge verdict together. This imitates "a different 50 rows".
2. **Carry the judge's uncertainty into the estimate.** For *each* resample, recompute TPR and TNR, then push both through the correction formula. The result is a spread of corrected rates.
3. **Handle values outside 0 to 1.** Some resamples give a "pass rate" above 100% or below 0%. **Clip** them, which means setting anything above 1 to 1 and anything below 0 to 0.

```mermaid
flowchart TD
    L["50 labeled rows"] --> R["Resample 50 rows with replacement"]
    R --> T["Recompute TPR and TNR"]
    P["Judged traces give p_obs, held fixed"] --> C["Apply the correction formula"]
    T --> C
    C --> K["Clip to the range 0 to 1"]
    K --> S["Store one replicate"]
    S -->|"repeat 10,000 times"| R
    S --> Q["Sort and take 2.5th and 97.5th percentiles"]
```

This is the bootstrap loop from **ch00.it09**. What is new is the statistic inside it: a whole correction, not a simple proportion.

#### Step 1: Clean the labeled file

The raw CSV has 52 data rows and is messy:

```text
trace_id,human,judge,note
T-0411,fail,pass,promised refund after 14 days
T-0412,Pass,pass,
T-0413, pass ,PASS,
T-0414,fail,fail,invented a fee waiver
T-0415,pass,fail,"correct refusal, judge called it rude"
T-0416,,pass,annotator skipped
T-0417,pass,"{""verdict"": ",judge reply cut off
T-0418,FAIL,fail,
```

Normalize case and spaces, and set aside any row without two usable labels. Keep the IDs as an audit trail. Here T-0416 and T-0417 are set aside, leaving 50 rows.

#### Step 2: Code the interval

```python
import csv, random

def load_labels(path):
    rows, set_aside = [], []
    with open(path, newline="", encoding="utf-8") as f:
        for r in csv.DictReader(f):
            h = (r["human"] or "").strip().lower()
            j = (r["judge"] or "").strip().lower()
            if h in ("pass", "fail") and j in ("pass", "fail"):
                rows.append((h == "pass", j == "pass"))
            else:
                set_aside.append(r["trace_id"])   # audit trail
    return rows, set_aside

def rates(rows):
    on_pass = [j for h, j in rows if h]        # judge verdicts on human passes
    on_fail = [j for h, j in rows if not h]    # judge verdicts on human fails
    if not on_pass or not on_fail:             # one rate cannot be computed
        return None
    tpr = sum(on_pass) / len(on_pass)          # True counts as 1
    tnr = sum(not j for j in on_fail) / len(on_fail)
    return tpr, tnr

def interval(rows, p_obs, B=10000, seed=0):
    rng = random.Random(seed)                  # same seed, same answer
    kept, skipped, outside = [], 0, 0
    for _ in range(B):
        sample = [rng.choice(rows) for _ in rows]   # resample LABELED rows
        r = rates(sample)                           # new TPR and TNR each time
        if r is None or r[0] + r[1] - 1 <= 0:       # correction is unusable
            skipped += 1
            continue
        theta = (p_obs + r[1] - 1) / (r[0] + r[1] - 1)
        if theta < 0 or theta > 1:
            outside += 1                            # count it, then clip it
        kept.append(min(1.0, max(0.0, theta)))
    kept.sort()
    lo = kept[int(0.025 * len(kept))]
    hi = kept[int(0.975 * len(kept))]
    return lo, hi, skipped, outside / len(kept)

# Stand-in for the cleaned file: TP=27, FN=3, TN=16, FP=4
rows = ([(True, True)] * 27 + [(True, False)] * 3 +
        [(False, False)] * 16 + [(False, True)] * 4)
print(interval(rows, p_obs=4000 / 5000))
```

Output:

```text
(0.7333333333333334, 1.0, 0, 0.0406)
```

Your last digits may differ if your rows are in a different order, because the random draws then land on different rows.

#### Step 3: Read the result

Report it like this: **"Corrected pass rate 85.7%, 95% interval 73% to 100% (50 labeled rows; 4.1% of replicates clipped; none skipped)."**

Notice that `interval` never asks how many traces were judged. It only receives their pass share.

**Why clip instead of delete?** A replicate of 1.04 came from a resample that says "the true rate is very high". Deleting it removes the most optimistic resamples and pulls the range downward. Clipping keeps that evidence and places it at the highest value that is possible.

#### What actually narrows the range

The same rates and the same $p_{obs}$, with more labeled rows:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" width="100%" role="img" font-family="sans-serif" font-size="14">  
<title>Interval width shrinks as the labeled test set grows (svg_diagram)</title>  
<line x1="428.4" y1="25" x2="428.4" y2="175" stroke="#888" stroke-dasharray="4 4" />  
<text x="428.4" y="18" text-anchor="middle" fill="#888">estimate 85.7%</text>  
<g fill="#888">  
<text x="10" y="55">50 labels</text>  
<text x="10" y="105">200 labels</text>  
<text x="10" y="155">800 labels</text>  
</g>  
<g stroke="`#3b82f6`" stroke-width="10" stroke-linecap="butt">  
<line x1="279.6" y1="50" x2="600" y2="50" />  
<line x1="351.6" y1="100" x2="519.6" y2="100" />  
<line x1="390" y1="150" x2="472.8" y2="150" />  
</g>  
<g fill="#888" font-size="13">  
<text x="272" y="55" text-anchor="end">73.3</text>  
<text x="608" y="55">100</text>  
<text x="344" y="105" text-anchor="end">79.3</text>  
<text x="527" y="105">93.3</text>  
<text x="382" y="155" text-anchor="end">82.5</text>  
<text x="480" y="155">89.4</text>  
</g>  
<line x1="120" y1="185" x2="600" y2="185" stroke="#888" />  
<g stroke="#888">  
<line x1="120" y1="185" x2="120" y2="191" />  
<line x1="240" y1="185" x2="240" y2="191" />  
<line x1="360" y1="185" x2="360" y2="191" />  
<line x1="480" y1="185" x2="480" y2="191" />  
<line x1="600" y1="185" x2="600" y2="191" />  
</g>  
<g fill="#888" font-size="12" text-anchor="middle">  
<text x="120" y="207">60%</text>  
<text x="240" y="207">70%</text>  
<text x="360" y="207">80%</text>  
<text x="480" y="207">90%</text>  
<text x="600" y="207">100%</text>  
</g>  
</svg>

Four times as many labels roughly halves the width. A hundred times as many *judged traces* leaves this range where it is.

The same caution from **ch05.it05** applies: a kappa measured on a small labeled set is loose, and so are the TPR and TNR behind your correction.

**Scope.** This range covers one source of uncertainty, the judge's measured rates. It treats $p_{obs}$ as a fixed number, so it is not a statement of every way the figure could be off.

### Faded Example

A recipe assistant is judged on "warns about listed allergens". The held-out set has TP=33, FN=3, TN=19, FP=5. The judge passed 86% of 8,000 traces.

> [!question] Fill the four blanks
>
> 
>
```python
rows = ([(True, True)] * 33 + [(True, False)] * 3 +
        [(False, False)] * 19 + [(False, True)] * 5)
rng, kept = random.Random(0), []
for _ in range(10000):
    sample = ______(1)______
    r = rates(sample)
    if ______(2)______:
        continue
    theta = (0.86 + r[1] - 1) / (r[0] + r[1] - 1)
    kept.append(______(3)______)
kept.sort()
lo, hi = ______(4)______
```
>
> Then compute the point estimate by hand.

> [!check]- Answer & Why
>
> 1. `[rng.choice(rows) for _ in rows]`: same size as the original, drawn with replacement. A smaller or larger draw would imitate a different labeling budget.
> 2. `r is None or r[0] + r[1] - 1 <= 0`: without both rates, or with a denominator of zero or less, the formula has no meaningful answer.
> 3. `min(1.0, max(0.0, theta))`: clip, do not delete.
> 4. `kept[int(0.025 * len(kept))], kept[int(0.975 * len(kept))]`: the middle 95%.
>
> **Point estimate:** $TPR = 33/36 = 0.917$ and $TNR = 19/24 = 0.792$, so $\hat\theta = 0.652 / 0.708 = 0.92$.
>
> **Interval:** about **82% to 100%**, with about 11% of replicates clipped. The estimate sits near the ceiling, so many resamples overshoot it.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The judge made **zero** errors in one class | Every resample also shows zero errors, so the bootstrap treats that rate as certain | Label more rows of that class; do not trust the narrow range |
| TPR + TNR is near 1 | The denominator is tiny and replicates swing wildly or get skipped | Fix the judge before reporting a corrected rate |
| Many replicates are clipped | The range piles up at 0 or 1 | Report the clipped share and add labels |
| Point estimate itself is outside 0 to 1 | The measured TPR and TNR may not fit this traffic | Clip, flag it, and check the labeled set against production |
| Judge errs differently by slice | One pooled TPR and TNR misleads for some slices | Check TPR and TNR per slice; a good overall rate can hide a slice regression |
| Unparseable verdicts handled differently in testing and production | TPR and TNR describe a different procedure from the one producing $p_{obs}$ | Apply one rule in both places |

The first row is the most deceptive. If the judge truly false-passes 5% of bad replies, the chance that 20 labeled fails show **no** false pass is $0.95^{20} \approx 36\%$. A perfect TNR on 20 rows is weak evidence of a perfect judge.

**Where to spend new labels.** When the corrected rate is high, as in the worked example, errors in TPR move it much more than errors in TNR. When the rate is low, TNR matters more. Choose extra rows without looking at the judge's verdicts, or the measured rates will be biased.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Starting from an empty file, write the interval code. Your held-out set has 40 rows: TP=22, FN=2, TN=13, FP=3. The judge passed 45% of 20,000 traces.
>
> Report the point estimate, the 95% interval, and the clipped share. A teammate then says, "Let's judge 200,000 traces to tighten it." Reply in two sentences.

> [!check]- Answer & Why  
> $TPR = 22/24 = 0.917$ and $TNR = 13/16 = 0.8125$, so $\hat\theta = 0.2625 / 0.729 = 0.36$.
>
> With seed 0 and rows in the order TP, FN, TN, FP, the interval is about **10% to 51%**, with about 1% of replicates clipped. It is lopsided around 36%, which percentile intervals allow.
>
> **Reply:** "More judged traces only refine the 45%, while the width here comes from knowing TPR and TNR from 40 rows. We need more human-labeled rows, especially human fails, since TNR matters more at a low rate."
>
> A correct solution resamples the **40 labeled rows**, recomputes both rates inside the loop, and clips. If your range was only a point or two wide, you probably resampled the production verdicts while holding TPR and TNR fixed.

> [!question] Transfer: a screening test  
> A clinic's rapid test flagged 8% of 10,000 people. It was validated on only 40 people with known status: it flagged 18 of 20 who had the condition and cleared 19 of 20 who did not.
>
> Estimate the true share with the condition. Your code gives an interval of about 0% to 10%, with 25% of replicates clipped. What does this mean, and what would you do next?

> [!check]- Answer & Why  
> The judge is the test, the human label is the known status, and $p_{obs} = 0.08$. So $\hat\theta = (0.08 + 0.95 - 1)/(0.90 + 0.95 - 1) = 0.03 / 0.85 \approx 3.5\%$.
>
> **Meaning:** the false positive rate could plausibly be large enough to explain all 8% of flags. The lower end of 0% does not show that nobody has the condition. It shows that this validation set cannot separate a small true share from none.
>
> **Next:** validate on many more people known *not* to have the condition. At a low rate, TNR drives the uncertainty. Testing another 100,000 people with the same validation data would not fix it.
>
> This correction is known as the Rogan–Gladen estimator and comes from exactly this kind of screening problem.

### Retention Anchors

**Decision triggers**

- You are about to report a corrected rate: attach an interval.
- The interval is too wide: add human labels, not judged traces.

**Invariants**

- Resample the labeled rows and recompute TPR **and** TNR in every replicate.
- With $p_{obs}$ fixed, the number of judged traces cannot change the width.
- Clip to the range 0 to 1, and report how often you did.

**Error traps**

- "We judged thousands of traces, so the number is solid." The judge was still measured on a few dozen.
- "The bootstrap range is narrow, so the judge is good." Check for a class with zero errors.
- "The judge's score, a public leaderboard, or a few spot checks settle it." None of these replaces TPR and TNR measured on your own task.
