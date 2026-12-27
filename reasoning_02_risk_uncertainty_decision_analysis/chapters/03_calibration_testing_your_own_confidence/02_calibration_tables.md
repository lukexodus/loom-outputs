## Calibration Tables

### Advance Organizer

**Goal.** You will turn a log of past forecasts into a table that shows where stated confidence and results disagree. You will then decide whether each disagreement means something.

**What you already have (ch03.it01).** A *resolvable forecast* is a claim that will clearly turn out true or false. You attach a *confidence level* to it, and later compute your *hit rate*, the share that came true. A forecaster is **calibrated** at 80% if, over the long run, about 80% of their "80%" claims come true.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Confidence bin** | A group of forecasts with the same or similar stated confidence |
| **Calibration gap** | A bin's hit rate minus its average stated confidence |
| **Small-sample noise** | The wobble in hit rate that luck produces when a bin holds few forecasts |

**When to use this.** Use it when someone has a record of resolved forecasts and you must decide how far to trust their next "90% sure".

> [!question] Entry Prediction  
> Ana said "80%" on 5 forecasts, and 2 came true.  
> Ben said "90%" on 40 forecasts, and 28 came true.
>
> Ana missed her target by 40 points and Ben by 20. Whose record is **stronger evidence** of overconfidence? Commit to an answer before opening.

> [!check]- Answer & Why  
> **Ben's.** A calibrated 80% forecaster gets 2 or fewer out of 5 about 5.8% of the time. A calibrated 90% forecaster gets 28 or fewer out of 40 only about 0.04% of the time.
>
> Ana's gap is bigger, but 5 forecasts leave a lot of room for luck. The size of a gap and the strength of the evidence are different things.

---

### Conceptual Why + Worked Example

#### Why a calibrated forecaster still misses

Feeling 90% sure does not make you right 90% of the time. Only a record can check that. But the record has to be read with care.

Picture a perfectly calibrated forecaster. Each "90%" claim is like drawing from a bag with 9 green marbles and 1 red, then putting the marble back. Green means the claim came true. Assume the draws are independent.

Make 10 such claims:

- **All 10 true:** multiply along the path, $0.9^{10} = 0.349$.
- **Exactly 9 true:** each such path has probability $0.9^9 \times 0.1$. The miss can fall in any of 10 places, so add 10 paths to get $0.387$.
- **8 or fewer true:** use the complement rule, $1 - 0.349 - 0.387 = 0.264$.

So about **26 of every 100 perfectly calibrated forecasters** would have two or more surprises in 10 claims. A couple of surprises does not prove miscalibration.

#### The same gap with more cases

Now hold the result fixed at "said 90%, got 80%" and add forecasts.

| Forecasts | Came true | Gap (points) | Chance a calibrated forecaster does this badly or worse |
| --- | --- | --- | --- |
| 10 | 8 | −10 | 26% |
| 40 | 32 | −10 | 4.2% |
| 100 | 80 | −10 | 0.2% |

*Points* means percentage points, the plain difference between two percents. The gap never changes, but luck becomes a weaker explanation as the bin fills up.

#### The procedure

```mermaid
flowchart TD
    A["Forecast log: confidence and result"] --> B["Sort into confidence bins"]
    B --> C["Per bin: count, hits, hit rate"]
    C --> D["Gap = hit rate minus average stated confidence"]
    D --> E{"Would a calibrated forecaster land this far out, on the same side, under 5% of the time?"}
    E -- "No" --> F["Not enough evidence"]
    E -- "Yes, gap below 0" --> G["Signal of overconfidence"]
    E -- "Yes, gap above 0" --> H["Signal of underconfidence"]
```

In symbols:

$$
\text{gap} = \text{hit rate} - \text{average stated confidence}
$$

The **5% cutoff** is a working convention, not a law of nature. Choose it before looking at the results.

#### Worked example: code the table

A team lead logged 75 forecasts. You met the tools for this in *Making Chance Happen in Code* and *Thousands of Runs*: random draws, tallies, lists and functions. Here they build thousands of pretend forecasters who are calibrated **by construction**, so you can see what luck alone does.

```python
import random

# Each entry is a pair: (stated confidence in %, did it come true?)
# [x] * 7 means "seven copies of x", and + joins lists.
log = ([(60, True)] * 7  + [(60, False)] * 3  +
       [(70, True)] * 13 + [(70, False)] * 7  +
       [(80, True)] * 2  + [(80, False)] * 3  +
       [(90, True)] * 28 + [(90, False)] * 12)

def chance_if_calibrated(confidences, hits, runs=10000):
    expected = sum(confidences) / 100      # hits expected on average
    extreme = 0
    for run in range(runs):
        sim_hits = 0
        for c in confidences:              # same claims, pure luck
            if random.random() < c / 100:
                sim_hits = sim_hits + 1
        # Count runs at least as far out as the real record, same side
        if hits < expected and sim_hits <= hits:
            extreme = extreme + 1
        if hits >= expected and sim_hits >= hits:
            extreme = extreme + 1
    return extreme / runs

random.seed(1)   # makes your runs repeatable
for low, high in [(50, 65), (65, 75), (75, 85), (85, 101)]:
    confs = []
    hits = 0
    for conf, came_true in log:            # fill this bin
        if low <= conf < high:
            confs.append(conf)
            if came_true:
                hits = hits + 1
    n = len(confs)                         # number of items in the list
    if n == 0:
        continue                           # skip an empty bin
    said = sum(confs) / n
    got = 100 * hits / n
    gap = got - said
    chance = chance_if_calibrated(confs, hits)
    if chance >= 0.05:
        verdict = "not enough evidence"
    elif gap < 0:                          # elif means "otherwise, if"
        verdict = "overconfident"
    else:
        verdict = "underconfident"
    print(low, n, hits, round(said), round(got), round(gap),
          round(100 * chance, 1), verdict)
```

**Why each step is there**

1. **Bin first.** "60%" and "90%" are different promises, so each needs its own check.
2. **Keep the count `n`.** A hit rate without a count hides how much luck could matter.
3. **Subtract to get the gap.** The sign gives the direction of the miss.
4. **Simulate the same claims.** The pretend forecaster faces the same count and confidence levels as the real one.
5. **Apply the cutoff.** A verdict needs a gap that luck rarely produces.

#### Reading the result

The chances below are exact values. Your simulation should land close to them.

| Bin | n | Hits | Said | Got | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 50–64 | 10 | 7 | 60% | 70% | +10 | about 38% | Not enough evidence |
| 65–74 | 20 | 13 | 70% | 65% | −5 | about 39% | Not enough evidence |
| 75–84 | 5 | 2 | 80% | 40% | **−40** | about 5.8% | Not enough evidence |
| 85–100 | 40 | 28 | 90% | 70% | −20 | about 0.04% | **Overconfident** |

The 75–84 bin has the largest gap and still does not pass. Here is what 5 calibrated "80%" claims produce:

```text
Hits of 5   Share
    0        0.0%
    1        0.6%  ▏
    2        5.1%  ██▌                   <- observed
    3       20.5%  ██████████
    4       41.0%  ████████████████████
    5       32.8%  ████████████████
```

Adding the bars for 2 or fewer gives about 5.8%. That is unusual, but not rare enough for our cutoff. The honest next step is to watch this bin and collect more forecasts.

---

### Faded Example

A supply planner has this record. Bins and counts are done for you.

| Bin | n | Hits | Hit rate | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Said 60% | 25 | 22 | ? | ? | 0.2% (simulated) | ? |
| Said 80% | 4 | 2 | ? | ? | ? | ? |
| Said 90% | 10 | 7 | ? | ? | 7.0% (simulated) | ? |

> [!question] Fill every blank  
> For the 80% bin, find the chance by hand. Work out the chance of 4 hits and of exactly 3 hits, then use the complement rule.

> [!check]- Answer & Why
>
| Bin | Hit rate | Gap | Chance | Verdict |
| --- | --- | --- | --- | --- |
| 60% | 88% | +28 | 0.2% | **Underconfident** |
| 80% | 50% | −30 | about 18% | Not enough evidence |
| 90% | 70% | −20 | 7.0% | Not enough evidence |
>
> **The 80% bin:** 4 hits is $0.8^4 = 0.4096$. Exactly 3 hits is $4 \times 0.8^3 \times 0.2 = 0.4096$. So 2 or fewer is $1 - 0.8192 = 0.1808$.
>
> **Why the verdicts differ:** the 60% bin beat its stated confidence by far more than luck usually allows, so this planner is more reliable there than they claim. The other two bins have negative gaps, but their counts are too small to rule out luck under our cutoff.

---

### Boundary Conditions & Failure Modes

#### "Not enough evidence" does not mean "calibrated"

Suppose someone says 90% but their long-run hit rate is really 80%. With 10 forecasts, our rule flags them only about **12%** of the time. A small table usually misses a real problem of this size.

#### When the procedure misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Linked forecasts**, such as ten claims that all depend on one launch | They succeed or fail together, so luck swings more than the simulation shows | Count linked claims as much less than ten separate tests |
| **A stated 100% or 0%** | These claim no exceptions, so one miss does disprove the statement | Treat that single miss as decisive |
| **Mixed directions**, where some entries are below 50% | The sign of the gap no longer reads cleanly as over or under | Flip them: "30% it happens" becomes "70% it does not" |
| **Selective logging** | Dropping awkward misses inflates the hit rate | Write forecasts down before outcomes are known |
| **Pooling all bins** | A +10 and a −10 can cancel to zero | Read bins separately |
| **Many bins** | One may be flagged by luck alone | Treat a lone, borderline flag as a lead to follow up |
| **A new kind of question** | A record on delivery dates may say little about a market crash | Trust the table only for questions like those logged |

On many bins: if 5 independent bins each had a 5% chance of being wrongly flagged, the chance of at least one flag would be $1 - 0.95^5 \approx 23\%$.

#### Calibration does not make a bet safe

A calibration table says nothing about stakes. Take a truly 90% bet where you stake everything, a win doubles your money and a loss leaves zero. After 10 rounds, you still have money with probability $0.9^{10} \approx 35\%$. Ruin takes the other 65%.

The *mean* across many players keeps growing because a few survivors become very rich. The *median* player ends with nothing. What happens on average across players is not what happens to one player over time.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build the verdicts  
> A forecaster's log summarizes as follows.
>
| Said | n | Hits |
| --- | --- | --- |
| 60% | 40 | 25 |
| 80% | 50 | 31 |
| 95% | 6 | 5 |
>
> For each bin, find the gap, judge the role of luck (use your function, or paths where practical) and give a verdict. Then say which single bin you would act on.

> [!check]- Answer & Why
>
| Said | Hit rate | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- |
| 60% | 62.5% | +2.5 | about 44% | Not enough evidence |
| 80% | 62% | −18 | about 0.25% | **Overconfident** |
| 95% | 83% | −12 | $1 - 0.95^6 \approx 26\%$ | Not enough evidence |
>
> Act on the **80% bin**. It has a large gap and enough cases that luck is a poor explanation. A practical response is to stop treating this forecaster's "80%" as 80% in decisions, and to keep logging.
>
> The single miss in the 95% bin looks dramatic, but a calibrated forecaster has at least one miss in 6 such claims about a quarter of the time.

> [!question] Problem 2: The board memo  
> A memo reads: "Our finance chief's 90% calls came true 18 of 20 times. She is proven calibrated. We should therefore put the entire cash reserve on her next 90% call, and keep doing so. Each win doubles the money and a loss takes all of it."
>
> Evaluate both claims. You may use this: a forecaster whose long-run hit rate is really 80% gets 18 or more out of 20 about 21% of the time.

> [!check]- Answer & Why  
> **"Proven calibrated" is not supported.** The gap is zero, which is *consistent with* 90%. It is also consistent with 80%, since an 80% forecaster produces a record this good about 1 time in 5. Twenty cases cannot separate the two well.
>
> **The all-in plan does not follow, even if she is calibrated.** One round has a positive expected value: each $1 returns $0.9 \times 2 = 1.80$ on average. Repeating it all-in is different, because one loss ends everything.
>
| Real hit rate | Chance of surviving 10 rounds |
| --- | --- |
| 90% | $0.9^{10} \approx 35\%$ |
| 80% | $0.8^{10} \approx 11\%$ |
>
> A better memo would keep part of the reserve out of the bet, ask whether her past calls resemble this one and whether they were linked, and keep extending the log.

---

### Retention Anchors

**Decision triggers**

- Someone quotes a hit rate: ask **"out of how many?"**
- Someone cites one or two surprises: ask **"how often would luck do that to a calibrated forecaster?"**
- A record is used to justify a large stake: ask **"what happens to us on a miss?"**

**Invariants**

- Gap = hit rate − average stated confidence.
- Negative gap points toward overconfidence, positive toward underconfidence, when all confidences are 50% or higher.
- The sign gives direction. The count and the gap together determine how strong the evidence is.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Two misses at 90%, so she's miscalibrated." | In 10 claims, two or more misses happen about 26% of the time by luck. |
| "No flag, so he's calibrated." | A small bin can hide a real problem. |
| "Biggest gap, so strongest evidence." | A tiny bin can show a huge gap by chance. |
| "Calibrated, so bet big." | Calibration does not protect against ruin. |
