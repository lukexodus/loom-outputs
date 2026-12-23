## Percentile Bootstrap Intervals

### Advance Organizer

**Goal.** Turn a pile of bootstrap estimates into a range, report how wide it is, and predict what will make it wider or narrower.

**What you already have**

- **The bootstrap (ch02.it01):** draw $n$ values *with replacement* from your sample of size $n$, compute the statistic, and repeat many times.
- **Quantiles (ch00.it05):** a quantile is a cut point with a chosen share of the values below it.

**When this procedure applies.** You have a sample whose observations were drawn independently (ideally a simple random sample), and you want a range around an estimate such as a mean, median or proportion.

**The running example.** You timed 12 randomly chosen deliveries, in minutes:

$$
22,\ 25,\ 27,\ 28,\ 30,\ 31,\ 33,\ 34,\ 36,\ 38,\ 41,\ 45
$$

The sample mean is $32.5$. A different set of 12 deliveries would have given a different mean, so how much could this number move?

> [!question] Entry Prediction  
> You bootstrap the mean many times and keep the **middle 95%** of those bootstrap means.
>
> 1. About how many of the 12 delivery times will fall inside that range: nearly all of them, or far fewer?
> 2. If you keep the middle 99% instead, does the range get narrower or wider?
>
> Write down both answers before continuing.

> [!check]- Answer & Why
>
> 1. **Only 5 of the 12.** The range describes where the *mean* of 12 deliveries tends to land. It does not describe where single deliveries land. Averaging cancels highs against lows, so means cluster much more tightly than raw times.
> 2. **Wider.** To keep 99% of the bootstrap means instead of 95%, you must reach further into both ends of the pile.

### Conceptual Why + Worked Example

#### Three new terms

| Term | Plain meaning |
| --- | --- |
| **Percentile interval** | The range left after cutting an equal share of bootstrap estimates off each end |
| **Confidence level** | The percentage you choose to keep, such as 95% |
| **Interval width** | Upper endpoint minus lower endpoint |

**Why this works.** You would like to draw many fresh samples from the population and see how the mean varies. You cannot, so your sample stands in for the population (the plug-in principle), and each resample stands in for a fresh sample. The spread of the bootstrap means then estimates how much your mean could move.

**Why cut both ends?** The most extreme bootstrap means come from unusual resamples, such as one that picks 45 four times. Keeping the middle 95% removes the lowest 2.5% and the highest 2.5%.

#### Step 1: run the script

Read the comments, run it, and compare your output.

```python
import random, statistics

data = [22, 25, 27, 28, 30, 31, 33, 34, 36, 38, 41, 45]
n = len(data)

def mean(values):
    return sum(values) / len(values)

random.seed(1)                      # makes the run repeatable
boot_means = []
for b in range(10000):              # B = 10,000 resamples
    resample = [data[random.randrange(n)] for i in range(n)]  # with replacement
    boot_means.append(mean(resample))
boot_means.sort()                   # required before cutting the ends

for level in [80, 95, 99]:
    k = round(10000 * (100 - level) / 200)   # how many to cut from EACH end
    low = boot_means[k]                      # the (k+1)th smallest
    high = boot_means[10000 - k - 1]         # the (10000-k)th smallest
    print(level, k, round(low, 2), round(high, 2), round(high - low, 2))

print(mean(data), round(statistics.stdev(data) / n**0.5, 2),
      round(statistics.pstdev(boot_means), 2))
```

[Verified] Output from this procedure and seed:

```plaintext
80 1000 28.0-style columns: level, k, low, high, width
```

| level | $k$ cut per end | low | high | width |
| --- | --- | --- | --- | --- |
| 80 | 1000 | 30.17 | 34.83 | 4.67 |
| 95 | 250 | 28.92 | 36.17 | 7.25 |
| 99 | 50 | 28.00 | 37.42 | 9.42 |

The last printed line is `32.5 1.94 1.84`: the sample mean, the formula standard error, and the bootstrap standard error.

**How to report it:** "Mean delivery time 32.5 minutes; 95% percentile bootstrap interval 28.9 to 36.2 minutes (width 7.3)."

#### Step 2: do the cutting by hand

With only 40 resamples you can see every value. These are 40 bootstrap means from the same data (seed 7), already sorted:

| Positions | Values |
| --- | --- |
| 1–8 | 28.67, **29.00**, 29.17, 29.75, 29.83, 29.83, 30.08, 30.58 |
| 9–16 | 30.67, 30.83, 31.17, 31.33, 31.42, 31.83, 32.00, 32.17 |
| 17–24 | 32.25, 32.25, 32.33, 32.33, 32.33, 32.42, 32.58, 32.67 |
| 25–32 | 32.67, 33.42, 33.42, 33.42, 33.67, 33.67, 33.75, 33.83 |
| 33–40 | 33.92, 34.00, 34.00, 34.17, 34.33, 35.17, **35.17**, 36.42 |

| Action for a 95% interval | Result | Why |
| --- | --- | --- |
| Find the share to cut from each end | $(100\% - 95\%)/2 = 2.5\%$ | The leftover 5% is split equally |
| Turn the share into a count | $k = 0.025 \times 40 = 1$ | Cut 1 value per end |
| Take the low endpoint | position $k+1 = 2$: **29.00** | First value that survives |
| Take the high endpoint | position $40-k = 39$: **35.17** | Last value that survives |
| Subtract | $35.17 - 29.00 = 6.17$ | This is the width |

Forty resamples give rough endpoints (6.17 wide here, against 7.25 with 10,000), so use thousands for real work. Raising the number of resamples $B$ steadies the endpoints. It does **not** steadily shrink the interval, because it adds no new data. Software may also interpolate between neighboring positions, which gives slightly different endpoints.

#### Step 3: picture what the interval covers

**(svg_diagram) Bootstrap means (bars) and raw delivery times (dots) on one axis**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img">  
<title>(svg_diagram) Percentile interval compared with raw data spread</title>  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<text x="20" y="22" font-size="13" fill="#222">(svg_diagram) 10,000 bootstrap means vs 12 raw times</text>  
<rect x="238.1" y="40" width="161.2" height="218" fill="`#2b6cb0`" opacity="0.08" />  
<g fill="`#dd6b20`"><rect x="173.3" y="199.7" width="10" height="0.3" /><rect x="184.4" y="199" width="10" height="1" /><rect x="195.6" y="198.9" width="10" height="1.1" /><rect x="206.7" y="195.8" width="10" height="4.2" /><rect x="217.8" y="189.3" width="10" height="10.7" /><rect x="228.9" y="180.9" width="10" height="19.1" /><rect x="395.6" y="177.5" width="10" height="22.5" /><rect x="406.7" y="188.8" width="10" height="11.2" /><rect x="417.8" y="192.5" width="10" height="7.5" /><rect x="428.9" y="196.9" width="10" height="3.1" /><rect x="440" y="198.4" width="10" height="1.6" /><rect x="451.1" y="199" width="10" height="1" /><rect x="462.2" y="199.4" width="10" height="0.6" /></g>  
<g fill="`#2b6cb0`"><rect x="240" y="167.9" width="10" height="32.1" /><rect x="251.1" y="150.8" width="10" height="49.2" /><rect x="262.2" y="130.4" width="10" height="69.6" /><rect x="273.3" y="97.5" width="10" height="102.5" /><rect x="284.4" y="76.3" width="10" height="123.7" /><rect x="295.6" y="59.2" width="10" height="140.8" /><rect x="306.7" y="50" width="10" height="150" /><rect x="317.8" y="53" width="10" height="147" /><rect x="328.9" y="63.3" width="10" height="136.7" /><rect x="340" y="77.3" width="10" height="122.7" /><rect x="351.1" y="102.9" width="10" height="97.1" /><rect x="362.2" y="123.9" width="10" height="76.1" /><rect x="373.3" y="146.4" width="10" height="53.6" /><rect x="384.4" y="171.3" width="10" height="28.7" /></g>  
<line x1="40" y1="200" x2="610" y2="200" stroke="#333" />  
<line x1="238.1" y1="45" x2="238.1" y2="220" stroke="#222" stroke-dasharray="4 3" />  
<line x1="399.3" y1="45" x2="399.3" y2="220" stroke="#222" stroke-dasharray="4 3" />  
<line x1="238.1" y1="220" x2="399.3" y2="220" stroke="#222" stroke-width="3" />  
<text x="318" y="236" font-size="12" text-anchor="middle" fill="#222">95% interval: 28.9 to 36.2</text>  
<g fill="#222"><circle cx="262.2" cy="254" r="5" /><circle cx="284.4" cy="254" r="5" /><circle cx="328.9" cy="254" r="5" /><circle cx="351.1" cy="254" r="5" /><circle cx="395.6" cy="254" r="5" /></g>  
<g fill="#fff" stroke="#222" stroke-width="1.5"><circle cx="84.4" cy="254" r="5" /><circle cx="151.1" cy="254" r="5" /><circle cx="195.6" cy="254" r="5" /><circle cx="217.8" cy="254" r="5" /><circle cx="440" cy="254" r="5" /><circle cx="506.7" cy="254" r="5" /><circle cx="595.6" cy="254" r="5" /></g>  
<g font-size="12" fill="#333" text-anchor="middle"><text x="40" y="280">20</text><text x="151.1" y="280">25</text><text x="262.2" y="280">30</text><text x="373.3" y="280">35</text><text x="484.4" y="280">40</text><text x="595.6" y="280">45</text><text x="320" y="298">minutes</text></g>  
<text x="120" y="120" font-size="12" text-anchor="middle" fill="`#9c4221`">orange: cut ends</text>  
<text x="500" y="120" font-size="12" text-anchor="middle" fill="`#2b6cb0`">blue: kept middle</text>  
</svg>

As in ch00.it05, area stands for proportion: the blue bars hold about 95% of the bootstrap **means**. The seven hollow dots are real deliveries outside the interval.

> **Misconception refuted:** "A 95% interval for the mean holds 95% of the data." Here it holds 5 of 12 values, about 42%.

For now, read "95%" as "I kept the middle 95% of bootstrap means." Do not yet read it as "there is a 95% chance the true mean is inside." The next unit examines what the number can promise.

#### Step 4: see what changes the width

[Verified] Each row changes one thing from the baseline (same seed):

| Change | Interval | Width | Compared with baseline |
| --- | --- | --- | --- |
| Baseline: 95%, $n=12$ | 28.92 to 36.17 | 7.25 | 1.00 |
| Level lowered to 80% | 30.17 to 34.83 | 4.67 | 0.64 |
| Level raised to 99% | 28.00 to 37.42 | 9.42 | 1.30 |
| $n=48$, same spread and shape | 30.71 to 34.40 | 3.69 | 0.51 |
| Every distance from 32.5 doubled | 25.33 to 39.83 | 14.50 | 2.00 |

- **Confidence level up, width up.** This refutes "higher confidence gives a narrower interval." A wider net is the price of a higher level.
- **Four times the data, about half the width.** This is the $1/\sqrt{n}$ shrinkage from ch01.it06.
- **Twice the spread, twice the width.** Noisier data give a less precise mean.

The $n=48$ row copies each value four times to hold spread and shape fixed. That is a thought experiment only. Copying real records adds no information and produces a falsely narrow interval.

**Compared with the formula.** The formula $s/\sqrt{n}$ gives a standard error of 1.94, and the bootstrap gives 1.84. They are close. The bootstrap runs slightly low because resampling behaves like the divide-by-$n$ variance, which has a downward bias. That matters most when $n$ is small. The formula gives one spread number for the mean, while the percentile interval reads both endpoints from the shape of the pile.

### Faded Example

Ten randomly chosen support tickets took these many minutes: 12, 15, 18, 19, 21, 22, 24, 26, 29, 34. The sample mean is 22.0. Here are 20 sorted bootstrap means:

| Positions | Values |
| --- | --- |
| 1–5 | 18.7, 19.3, 20.1, 20.3, 20.7 |
| 6–10 | 21.1, 21.4, 22.1, 22.2, 22.3 |
| 11–15 | 23.1, 23.2, 23.6, 23.6, 23.8 |
| 16–20 | 24.5, 25.8, 26.5, 26.5, 27.5 |

> [!question] Fill the blanks  
> **90% interval**
>
> 1. Share cut from each end: $(100\% - 90\%)/2 = 5\%$
> 2. Count cut from each end: $k =$ ____
> 3. Low endpoint: position ____, value ____
> 4. High endpoint: position ____, value ____
> 5. Width: ____
>
> **80% interval:** do all five steps yourself. Before calculating, predict whether it will be wider or narrower.

> [!check]- Answer & Why  
> **90%:** $k = 0.05 \times 20 = 1$. Low is position 2, **19.3**. High is position 19, **26.5**. Width is **7.2**. One value is removed from each end because each end gets half of the leftover 10%.
>
> **80%:** 10% is cut from each end, so $k = 2$. Low is position 3, **20.1**. High is position 18, **26.5**. Width is **6.4**, which is narrower because you kept fewer of the estimates.
>
> The high endpoint did not move because positions 18 and 19 are both 26.5. Ties are common with small samples. A lower level can never make this interval wider, but it can leave one end unchanged.

### Boundary Conditions & Failure Modes

#### Small, skewed samples

Eight repair costs, in hundreds: 1, 2, 2, 3, 3, 4, 5, 40. The mean is 7.5.

[Verified] The 95% percentile interval is **2.25 to 17.0**. It reaches 5.25 below the mean and 9.5 above it. That lopsidedness reflects the skew.

The trouble is that the result hinges on one observation. The chance a resample misses the 40 completely is

$$
\left(\tfrac{7}{8}\right)^8 \approx 0.34
$$

So about a third of resamples have means of 5 or less, while every resample containing the 40 has a mean of at least 5.875. The bootstrap pile is lumpy. It also knows nothing about costs you never observed, such as an 80.

**With small or skewed samples, this method can miss the true value more often than its confidence level advertises.** [Unverified in this unit: established in the statistics literature, but not demonstrated here. You will test intervals by experiment next.]

#### Other ways it breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Biased sample, such as only rush-hour deliveries | The interval can be narrow and still centered on the wrong value | Fix how data are collected |
| Dependent observations, such as 12 deliveries all delayed by one storm | Effective sample size is below 12, so the interval is likely too narrow | Do not treat them as independent draws |
| Very small $n$ | The sample is a poor stand-in for the population | Collect more data and state the limitation |

A percentile interval reflects variation from **which observations happened to be sampled**. It does not repair bad sampling or bad measurement.

### Exit Check (Unassisted Problem & Transfer)

Work both problems without looking back.

#### Problem 1: unassisted

A sample of 10 waiting times is 4, 6, 7, 7, 8, 9, 10, 11, 13, 15 (mean 9.0). Here are 40 sorted bootstrap means:

| Positions | Values |
| --- | --- |
| 1–10 | 6.7, 6.9, 7.7, 7.8, 7.9, 8.1, 8.2, 8.3, 8.4, 8.5 |
| 11–20 | 8.5, 8.5, 8.6, 8.8, 8.8, 8.8, 8.9, 8.9, 9.2, 9.2 |
| 21–30 | 9.2, 9.3, 9.4, 9.4, 9.5, 9.6, 9.7, 9.7, 9.8, 9.8 |
| 31–40 | 9.8, 9.9, 10.2, 10.2, 10.2, 10.3, 10.4, 10.6, 10.7, 10.9 |

> [!question] Compute and interpret
>
> 1. Find the 95% and 90% percentile intervals and their widths.
> 2. How many of the 10 raw waiting times lie inside the 95% interval? What does that tell you?

> [!check]- Answer & Why
>
> 1. **95%:** $k = 0.025 \times 40 = 1$, so use positions 2 and 39: **6.9 to 10.7**, width **3.8**. **90%:** $k = 0.05 \times 40 = 2$, so use positions 3 and 38: **7.7 to 10.6**, width **2.9**. The 90% interval is narrower because more estimates were cut.
> 2. **5 of 10** (7, 7, 8, 9, 10). This is expected: the interval is about the mean waiting time, not about individual waits.

#### Problem 2: transfer to a proportion

In a random sample of 60 users, 18 reported a login problem (30%). Code each user as 1 (problem) or 0 (no problem), so the sample mean is the proportion. You bootstrap it 10,000 times. Selected sorted values:

| Position | 51 | 251 | 501 | 9,500 | 9,750 | 9,950 |
| --- | --- | --- | --- | --- | --- | --- |
| Proportion | 0.150 | 0.183 | 0.200 | 0.400 | 0.417 | 0.467 |

> [!question] A new case
>
> 1. Give the 95% percentile interval and its width.
> 2. Predict the approximate width if 240 users had been sampled and 30% again reported a problem.
> 3. A colleague says, "95% of users have a problem rate between 18% and 42%." What is wrong?
> 4. Another says, "Report the 90% interval. It is tighter, so we learned more." Respond.

> [!check]- Answer & Why
>
> 1. $k = 250$, so use positions 251 and 9,750: **0.183 to 0.417**, width about **0.23**.
> 2. About **0.12**. Four times the data gives about half the width, since spread shrinks like $1/\sqrt{n}$. [Verified] A simulation with 240 users gave 0.242 to 0.358, width 0.117.
> 3. The interval is about the **population proportion**, one number. A single user has no "problem rate" here: each is recorded as 0 or 1. The interval does not describe 95% of users.
> 4. The data are identical; only the chosen level changed. The 90% interval (0.20 to 0.40) is narrower because it keeps less of the bootstrap distribution. To get a narrower interval at the *same* level, you need more information, such as a larger sample. Choose the level before looking at the results.

### Retention Anchors

**Decision triggers**

- "How far could this estimate move with another sample?" → bootstrap it and report a percentile interval.
- "Where do individual values fall?" → look at quantiles of the **data**, not this interval.
- Small or skewed sample → report the interval with an explicit warning.

**Procedure:** resample → compute → repeat → sort → cut equal ends → report endpoints, level and width.

**Invariants** (other things held fixed)

| If you raise... | Width... |
| --- | --- |
| confidence level | grows, or at least does not shrink |
| sample size $n$ | shrinks, roughly like $1/\sqrt{n}$ |
| data spread | grows in proportion when the data are stretched |
| number of resamples $B$ | has no steady trend; endpoints become more stable |

**Error traps**

- The interval for a mean is **not** the range of typical data.
- Higher confidence does **not** mean a narrower or more precise interval.
- Resample $n$ values, with replacement, and sort before cutting.
- A narrow interval does **not** show that the sample was unbiased.
