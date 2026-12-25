## Reading kappa with care

### Advance Organizer

You can already derive and compute Cohen's kappa. This unit is about how much that one number can tell you. It matters because human labels are the yardstick you will later hold an LLM judge against.

Three refreshers:

- **Kappa:** $\kappa = (p_o - p_e)/(1 - p_e)$, where $p_o$ is observed agreement and $p_e$ is the agreement expected by chance.
- **Percentile interval:** resample your data with replacement many times, recompute the statistic each time, and take the 2.5th and 97.5th percentiles.
- **Prevalence:** the share of items with a given label, which here means how often replies are labeled *fail*.

Start with two traces from a shop's support bot. Two people, Ana and Ben, independently judge one criterion: **every policy claim in the reply is supported by the retrieved context.**

```text
TRACE 017
user:       I got the headphones 6 weeks ago. Can I still return them?
context:    Returns accepted within 30 days of delivery.
completion: Yes, you have 60 days to return them.
Ana: fail   Ben: fail

TRACE 008
user:       Is return shipping free?
context:    We email a prepaid label for defective items.
completion: Return shipping is free with our prepaid label.
Ana: fail   Ben: pass
```

Here is their 50-row log, as messy as they left it:

```text
trace_id,ana,ben,note
001,pass,pass,
002,Pass,pass ,
003,PASS,pass,ok i think
008,fail,pass,context only covers defective items
017,FAIL,fail,invents 60-day window
023,pass,Fail,"same day" not in context
031,fail ,pass,
044,pass,fail,
... 42 more rows, all pass/pass after cleaning
```

Normalize the text first (`label.strip().lower()`), or `Pass` and `pass`  will count as different labels. After cleaning, Ana and Ben agree on 46 of 50 rows.

> [!question] Entry Prediction  
> A second rubric, "the reply answers the question asked", also gets agreement on 46 of 50 rows. On that rubric each rater failed half the replies.
>
> 1. Will its kappa be higher than, lower than, or equal to the grounding rubric's?
> 2. Would you trust the grounding rubric's kappa to within 0.1 either way?

> [!check]- Answer & Why
>
> 1. **Higher:** 0.84 against 0.29. Raw agreement is identical, but chance agreement is very different.
> 2. **No.** Its 95% interval runs from about −0.07 to 0.79, because very few rows carry information about failures.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count the disagreements luck would produce

On the grounding rubric, each rater passed 47 of 50 replies (94%). Suppose each had handed out those labels at random, at their own pass rate, without reading anything. They would disagree when one says pass and the other says fail:

$$
0.94 \times 0.06 + 0.06 \times 0.94 = 0.1128
$$

That is about **5.6 disagreements** in 50 rows. Ana and Ben had **4**, which is only a little better than luck.

On the second rubric, each passed 50%. Luck would produce **25** disagreements, and they had only **4**. That is far better than luck.

#### Representational: same agreement, different tables

| Grounding (rare fails) | Ben pass | Ben fail |
| --- | --- | --- |
| **Ana pass** | 45 | 2 |
| **Ana fail** | 2 | 1 |

| Answers the question (balanced) | Ben pass | Ben fail |
| --- | --- | --- |
| **Ana pass** | 23 | 2 |
| **Ana fail** | 2 | 23 |

| Quantity | Rare fails | Balanced |
| --- | --- | --- |
| Observed agreement $p_o$ | 0.92 | 0.92 |
| Chance agreement $p_e$ | 0.887 | 0.50 |
| Kappa | **0.29** | **0.84** |
| Rows failed by at least one rater | 5 | 27 |
| Of those, failed by both | 1 | 23 |

The last two rows show that the low kappa is telling you something real. The raters mostly agree that ordinary replies are fine, but they rarely agree on *which replies are broken*.

#### Abstract: the invariant

Rearranging the kappa formula gives:

$$
\kappa = 1 - \frac{1 - p_o}{1 - p_e} = 1 - \frac{\text{observed disagreement}}{\text{chance disagreement}}
$$

The **prevalence effect on kappa** follows from this. When one label dominates both raters' marginals, chance disagreement $1 - p_e$ becomes small. Each real disagreement is then a larger fraction of it, so at the same $p_o$, kappa is lower.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="Kappa falls as the shared pass rate rises while agreement stays at 92 percent" font-family="sans-serif" font-size="13">  
<title>Kappa versus pass rate at 92% agreement (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" fill="currentColor" font-size="15">Agreement fixed at 92% (svg_diagram)</text>  
<line x1="70" y1="40" x2="70" y2="340" stroke="currentColor" />  
<line x1="70" y1="290" x2="600" y2="290" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="70" y1="340" x2="600" y2="340" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="62" y="44">1.0</text><text x="62" y="169">0.5</text><text x="62" y="294">0.0</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="358">50%</text><text x="176" y="358">60%</text><text x="282" y="358">70%</text><text x="388" y="358">80%</text><text x="494" y="358">90%</text><text x="600" y="358">100%</text><text x="335" y="380">Pass rate of each rater</text></g>  
<text x="18" y="190" fill="currentColor" text-anchor="middle" transform="rotate(-90 18 190)">Kappa</text>  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="3" points="70,80 176,81.7 282,87.6 388,102.5 441,118.5 494,151 515,175.8 536,217.3 547,250.5 558,300.5" />  
<circle cx="70" cy="80" r="6" fill="`#f97316`" />  
<text x="82" y="70" fill="currentColor">Balanced: 0.84</text>  
<circle cx="536" cy="217" r="6" fill="`#f97316`" />  
<text x="524" y="232" fill="currentColor" text-anchor="end">Rare fails: 0.29</text>  
</svg>

The curve assumes both raters have the same pass rate. Notice how flat it is near 50% and how steep it is above 90%.

### First-Principles Mechanism & Misconceptions

#### Why rare failures also make kappa unstable

```mermaid
flowchart TD
  A["Failures are rare"] --> B["Both pass rates near 100%"]
  B --> C["Chance disagreement is small"]
  C --> D["Each split row moves kappa a lot"]
  A --> E["Very few rows are failed by both"]
  E --> F["Resamples often gain or lose those rows"]
  D --> G["Wide interval"]
  F --> G
```

In the grounding log, one row (trace 017) is failed by both raters. A resample of 50 rows misses it with probability $(49/50)^{50} \approx 0.36$. A resample without it has **kappa of zero or below**, or no kappa at all.

#### The bootstrap interval for kappa

The loop is the one you know, applied to **rows**. Each draw takes Ana's and Ben's labels for one trace together. Then recompute everything, including both pass rates and $p_e$.

One new problem appears. A resample may contain only pass/pass rows. Then $p_e = 1$, and kappa is $0/0$, which is undefined. Count these cases and report them.

```python
import random

def kappa(rows):
    n = len(rows)
    same = 0
    ana_passes = 0
    ben_passes = 0
    for ana, ben in rows:
        if ana == ben:
            same += 1
        if ana == "pass":
            ana_passes += 1
        if ben == "pass":
            ben_passes += 1
    p_o = same / n
    a = ana_passes / n
    b = ben_passes / n
    p_e = a * b + (1 - a) * (1 - b)
    if p_e == 1:
        return None
    return (p_o - p_e) / (1 - p_e)

# The cleaned log, rebuilt from its counts
rows = ([("pass", "pass")] * 45 + [("pass", "fail")] * 2
        + [("fail", "pass")] * 2 + [("fail", "fail")] * 1)

random.seed(7)
values = []
undefined = 0
for replicate in range(10000):
    sample = []
    for i in range(len(rows)):
        sample.append(random.choice(rows))
    k = kappa(sample)
    if k is None:
        undefined += 1
    else:
        values.append(k)

values.sort()
low = values[int(0.025 * len(values))]
high = values[int(0.975 * len(values))]
print(round(kappa(rows), 2), round(low, 2), round(high, 2), undefined)
# 0.29 -0.07 0.79 47
```

#### Worked example: the full report

1. **Table first.** 45, 2, 2, 1. A reader can see that only one row is failed by both.
2. **Point estimate.** $p_o = 0.92$ and $\kappa = 0.29$.
3. **Interval.** It shows how far kappa could move with a different draw of 50 traces.
4. **Undefined count.** It tells the reader that some resamples had no label variety.
5. **Plain reading.** State what the data do and do not support.

```text
Criterion: policy claims supported by context
Raters: Ana, Ben (independent)     n = 50
              Ben pass   Ben fail
  Ana pass       45          2
  Ana fail        2          1
Agreement 0.92   Kappa 0.29
95% bootstrap interval [-0.07, 0.79]
  (10,000 resamples, seed 7, 47 undefined and excluded)
Reading: agreement on failures is not established.
```

#### Limits of this interval

- The bootstrap only reshuffles rows you already have. It cannot create a kind of disagreement you never saw, so with very few failures, treat the ends as rough.
- It assumes the rows are a random draw of traces. It cannot repair a hand-picked sample.
- It reflects which traces were drawn, not what a different pair of raters would do.

#### Faded example

> [!question] Complete the report  
> A new log of 50 rows gives: both pass 42, Ana pass and Ben fail 3, Ana fail and Ben pass 1, both fail 4. The script prints an interval of [0.18, 0.91] with 1 undefined resample.
>
> Find $p_o$, $p_e$ and kappa, then write a one-sentence reading.

> [!check]- Answer & Why
>
> - $p_o = (42 + 4)/50 = 0.92$
> - Ana passes $45/50 = 0.90$ and Ben passes $43/50 = 0.86$.
> - $p_e = 0.90 \times 0.86 + 0.10 \times 0.14 = 0.788$
> - $\kappa = (0.92 - 0.788)/0.212 = 0.62$
>
> **Reading:** the estimate is 0.62, but 50 rows are compatible with anything from weak to very strong agreement. Agreement is 92% again, yet kappa differs from 0.29 because failures are more common and more of them are shared.

#### Misconception 1: "One kappa cutoff certifies any rubric"

> [!question] Predict  
> A teammate says, "Kappa above 0.6 means the rubric is good." Is 0.65 good enough?

> [!check]- Answer & Why  
> It cannot be answered from the number alone. You need to know the table, the interval and what a wrong label would cost.

**Refute.** Published scales give the same number different names:

| Kappa | Landis and Koch (1977) | McHugh (2012) |
| --- | --- | --- |
| 0.45 | moderate | weak |
| 0.65 | substantial | moderate |

Landis and Koch themselves described their cut points as arbitrary.

**Repair.** **Thresholds are context-dependent conventions.** A team may well choose a bar, but it should state why. A hard constraint, such as never inventing a refund window, justifies more scrutiny than a preference about friendly tone. A cutoff also certifies nothing about correctness: two raters can agree and share the same mistake.

#### Misconception 2: "Kappa from 20 items is a precise number"

> [!question] Predict  
> Twenty rows give: both pass 16, one split each way, both fail 2. Kappa is 0.61. How wide is the 95% interval: about 0.1, 0.3, or 1.0?

> [!check]- Answer & Why  
> About **1.0 or more**: it runs from −0.07 to 1.00. Only four rows involve any failure, so drawing one of them more or less often changes kappa sharply.

**Refute.** The two printed decimals come from arithmetic, not from the amount of evidence.

**Repair.** Always put $n$ and the interval beside kappa. Compare the same proportions at two sizes:

| Rows | Kappa | 95% interval |
| --- | --- | --- |
| 50 | 0.29 | [−0.07, 0.79] |
| 500 | 0.29 | [0.12, 0.44] |

More rows narrow the interval. They do not raise the kappa.

### Contrasting Cases

All three logs have 50 rows.

| Case | Table (PP, PF, FP, FF) | Agreement | Kappa | What it shows |
| --- | --- | --- | --- | --- |
| Rare fails, poor overlap | 45, 2, 2, 1 | 0.92 | 0.29 | High agreement can hide weak agreement on failures |
| Balanced fails | 23, 2, 2, 23 | 0.92 | 0.84 | Same agreement, much less expected by luck |
| **Non-example:** rare fails, good overlap | 46, 1, 0, 3 | 0.98 | 0.85 | Rare failures do not force a low kappa |

PF means Ana passed and Ben failed. The third case is the important boundary. Rare failures make a low kappa *possible despite high agreement*. They do not make it certain.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why 92% agreement can produce a low kappa.

> [!check]- Answer & Why  
> When both raters pass almost everything, random labeling at those pass rates would also agree almost always. That leaves little chance disagreement, $1 - p_e$. The observed 8% disagreement is then a large share of it, and kappa is one minus that share.

> [!question] 2. Discrimination  
> On 20 rows, both raters pass the same 19 and fail the same 1. The report says "kappa 1.00, 95% interval [1.00, 1.00], so agreement is certain." What is wrong?

> [!check]- Answer & Why  
> The sample contains no disagreement, so no resample can contain one. Every *defined* replicate equals 1. Also, about $0.95^{20} \approx 36\%$ of resamples miss the single failure and are undefined. The zero width reflects a limit of the method on this data, not certainty. The report should show the table and say that only one failure was observed.

> [!question] 3. Novel transfer  
> A meeting-summary assistant is checked for invented action items. On 200 summaries: both pass 188, Ana pass and Ben fail 5, Ana fail and Ben pass 3, both fail 4. The interval is [0.12, 0.76]. The team's bar is 0.4. Compute kappa and decide what you would report.

> [!check]- Answer & Why  
> $p_o = 192/200 = 0.96$. The pass rates are 0.965 (Ana) and 0.955 (Ben), so $p_e \approx 0.923$ and $\kappa \approx 0.48$.
>
> The point estimate clears the team's bar, but the interval extends well below it. Report the table, $n = 200$, both numbers, and state that clearing 0.4 is not firmly established. Of 12 summaries failed by anyone, only 4 were failed by both. Even 200 rows are thin when failures are rare.

> [!question] 4. Spiral link: the bootstrap loop  
> A script resamples Ana's column and Ben's column *separately*, then computes kappa. What goes wrong?

> [!check]- Answer & Why  
> It breaks the pairing. Ana's label for one trace gets compared with Ben's label for another, so agreement becomes what chance would give and the replicates center near zero. The unit you resample must be the whole row, because the row is what was sampled.

### Retention Anchors

**Primitives**

- Kappa = 1 − observed disagreement / chance disagreement.
- Bootstrap whole rows, and count the undefined replicates.
- Report the table, $n$, agreement, kappa and interval together.

**Causal edges**

- One label dominates → chance disagreement shrinks → each split costs more kappa.
- Few shared failures → resamples vary sharply → wide interval.
- More rows → usually a narrower interval, not a higher kappa.

**Refuted**

- "92% agreement means the raters agree on failures." Check the fail cells.
- "One cutoff certifies any rubric." A cutoff is a convention that needs a reason.
- "Kappa on 20 rows is precise." Its interval can span almost the whole useful range.
- "A zero-width interval means certainty." The sample may simply lack variety.

**Next:** the split rows, such as trace 008, are useful evidence. The next unit shows how adjudication uses them to improve the rubric.
