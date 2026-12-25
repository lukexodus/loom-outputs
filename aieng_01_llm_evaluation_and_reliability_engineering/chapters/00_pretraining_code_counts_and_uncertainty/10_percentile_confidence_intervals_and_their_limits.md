## Percentile confidence intervals and their limits

### Advance Organizer

**Where you are:** Chapter 0, unit 10. You already treat a pass rate as an estimate from a sample. This unit attaches a range to that estimate.

**Refresher:** The bootstrap loop draws $n$ results from your $n$ results, with replacement, computes the pass rate of that resample, and repeats many times. Each computed rate is one replicate.

**Problem solved:** "Our assistant passes 80%" hides how much that number could move if you had collected a different set of cases.

> [!question] Entry Prediction  
> Your log has 50 graded cases and 40 pass (80%). A teammate collects 200 cases from the same source, and 160 pass (also 80%).
>
> 1. Is the teammate's range of uncertainty the same width, about half as wide, or about a quarter as wide?
> 2. If your 95% range is 68% to 90%, does that mean 95% of future test runs will score inside it?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **About half as wide.** The width shrinks with the *square root* of the number of cases. You have 4 times the cases, and $\sqrt{4} = 2$.
> 2. **No.** The 95% describes how often the *method* captures the true rate. It is not a forecast of later scores.

### Concrete-to-Abstract Model

#### The raw log

A shop's support assistant answers customer messages. A person has graded each answer. Here are four of the 50 rows. The shop's policy says opened earbuds cannot be returned.

```csv
id,user_input,model_output,grade
7,"Can I return opened earbuds?","Yes, any item can be returned within 30 days.",fail
8,"where is my order??","You can track it from the Orders page.",PASS
9,"Cancel my subscription","",FAIL 
10,"Do you ship overseas?","Yes. Delivery takes 7 to 14 days.", Pass
```

Row 7 states a false policy. Row 9 returned nothing. The grade column mixes capital letters and stray spaces. After cleaning, the whole file holds 40 passes and 10 fails.

#### From replicates to percentiles

Suppose you ran the bootstrap loop only 40 times and sorted the 40 replicate pass rates (illustrative values):

```text
[0.66] 0.70 0.70 0.72 0.72 0.74 0.74 0.74 0.76 0.76
 0.76  0.76 0.78 0.78 0.78 0.78 0.80 0.80 0.80 0.80
 0.80  0.80 0.80 0.82 0.82 0.82 0.82 0.82 0.84 0.84
 0.84  0.84 0.86 0.86 0.86 0.86 0.88 0.88 0.90 [0.92]
```

A **percentile** is a cut point in a sorted list. The 2.5th percentile has about 2.5% of the list at or below it. The 97.5th has about 97.5% at or below it.

Here 2.5% of 40 is 1 value. Set aside 1 value at each end (in brackets), and the middle 38, which is 95% of the list, runs from **0.70 to 0.90**.

That range is a **95% percentile confidence interval**: a range for the true pass rate, built by keeping the middle 95% of the replicates. The **true rate** is the pass rate you would see over *all* inputs from the source your cases were drawn from.

Forty replicates give jumpy end points, so real code uses thousands.

#### The same idea with 10,000 replicates

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="Distribution of replicate pass rates for 40 passes in 50 cases, with the interval from 0.68 to 0.90 highlighted">  
 <title>(svg_diagram) Replicate pass rates for 40 of 50 passing</title>  
 <text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Replicate pass rates, 40 of 50 passing</text>  
 <g fill="`#d9822b`">  
 <rect x="60" y="235.2" width="26" height="4.8" />  
 <rect x="92" y="229.5" width="26" height="10.5" />  
 <rect x="508" y="223.5" width="26" height="16.5" />  
 <rect x="540" y="234.4" width="26" height="5.6" />  
 <rect x="572" y="238.6" width="26" height="1.4" />  
 </g>  
 <g fill="`#4a7fd4`">  
 <rect x="124" y="218.9" width="26" height="21.1" />  
 <rect x="156" y="201.5" width="26" height="38.5" />  
 <rect x="188" y="175.8" width="26" height="64.2" />  
 <rect x="220" y="142.8" width="26" height="97.2" />  
 <rect x="252" y="107" width="26" height="133" />  
 <rect x="284" y="76.3" width="26" height="163.7" />  
 <rect x="316" y="60" width="26" height="180" />  
 <rect x="348" y="64.3" width="26" height="175.7" />  
 <rect x="380" y="89.4" width="26" height="150.6" />  
 <rect x="412" y="128" width="26" height="112" />  
 <rect x="444" y="168.7" width="26" height="71.3" />  
 <rect x="476" y="202" width="26" height="38" />  
 </g>  
 <line x1="55" y1="240" x2="605" y2="240" stroke="currentColor" />  
 <g font-size="12" text-anchor="middle" fill="currentColor">  
 <text x="73" y="257">0.64</text>  
 <text x="137" y="257">0.68</text>  
 <text x="201" y="257">0.72</text>  
 <text x="265" y="257">0.76</text>  
 <text x="329" y="257">0.80</text>  
 <text x="393" y="257">0.84</text>  
 <text x="457" y="257">0.88</text>  
 <text x="521" y="257">0.92</text>  
 <text x="585" y="257">0.96</text>  
 <text x="137" y="280">lower end 0.68</text>  
 <text x="489" y="280">upper end 0.90</text>  
 </g>  
</svg>

The blue bars run from the lower end to the upper end. Pass rates from 50 cases move in steps of 0.02, so the blue region holds slightly more than 95% (about 97%).

#### The procedure and its invariant

```mermaid
flowchart TD
    A["CSV log of 50 graded cases"] --> B["Clean grades into 1s and 0s"]
    B --> C["Resample 50 with replacement"]
    C --> D["Record the resample's pass rate"]
    D -->|"repeat until 10,000 rates"| C
    D --> E["Sort the 10,000 rates"]
    E --> F["Read the 2.5th and 97.5th percentiles"]
    F --> G["Report n, pass rate, interval, source of cases"]
```

**Invariant:** every resample has the same size $n$ as your original data. If you resample a different number of cases, the range describes a different experiment.

### Worked → Faded Practice + Misconception Repair

#### Worked example: code the interval

First make a stand-in `log.csv`. It keeps only `id` and `grade`, because the calculation reads nothing else.

```python
import csv

grades = ["pass"] * 30 + ["PASS"] * 6 + [" Pass "] * 4 + ["fail"] * 7 + ["FAIL "] * 3

with open("log.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["id", "grade"])
    for number, grade in enumerate(grades, start=1):
        writer.writerow([number, grade])
```

`enumerate` hands you a running row number with each grade. Now save this as `interval.py` in the same folder and run it:

```python
import csv
import random

def load_results(path):
    results = []
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            grade = (row["grade"] or "").strip().lower()
            assert grade in ("pass", "fail"), f"bad grade in row {row['id']}: '{grade}'"
            if grade == "pass":
                results.append(1)
            else:
                results.append(0)
    return results

def bootstrap_interval(results, replicates=10_000, seed=0):
    rng = random.Random(seed)
    n = len(results)
    rates = []
    for _ in range(replicates):
        resample = rng.choices(results, k=n)
        rates.append(sum(resample) / n)
    rates.sort()
    cut = int(replicates * 0.025)
    return rates[cut], rates[-cut - 1]

results = load_results("log.csv")
n = len(results)
rate = sum(results) / n
low, high = bootstrap_interval(results)
print(f"n={n} rate={rate:.2f} interval=[{low:.2f}, {high:.2f}] width={high - low:.2f}")
```

Expected output:

```text
n=50 rate=0.80 interval=[0.68, 0.90] width=0.22
```

| Step | Why it is there |
| --- | --- |
| `.strip().lower()` | `" Pass "` and `"PASS"` mean the same grade. |
| `assert` | A blank or misspelled grade stops the run instead of silently counting as a fail. |
| 1 and 0 | The sum is the number of passes, so sum divided by $n$ is the pass rate. |
| `rng.choices(..., k=n)` | Draws with replacement, at the original size. |
| `rates.sort()` | Percentiles are positions in a *sorted* list. |
| `cut` | 2.5% of 10,000 is 250 values set aside at each end. |
| `rates[-cut - 1]` | Negative positions count from the end, so this mirrors `rates[cut]`. |
| `seed` | The same data and seed give the same result on the same setup. |

Other tools may pick percentile positions slightly differently, so end points can differ by a small step.

#### Faded step: width versus sample size

> [!question] Complete and predict  
> Add this below `interval.py`. Fill in the blank so each list has $n$ results with 80% passes. **Before running**, predict the three widths, given that the first is 0.22.
>
> 
>
```python
for size in (50, 200, 800):
    made_up = ________________________
    low, high = bootstrap_interval(made_up)
    print(size, f"{high - low:.3f}")
```

> [!check]- Answer & Why
>
> 
>
```python
made_up = [1] * (size * 8 // 10) + [0] * (size * 2 // 10)
```
>
> (`//` divides and keeps a whole number.)
>
> The widths come out near **0.22, 0.11, 0.055**. The last digit can shift with the seed. Each 4× step in cases roughly halves the width.
>
> **Why:** a replicate is an average of $n$ draws. With more draws, unusually lucky and unlucky picks cancel more completely, so replicates cluster closer to the observed rate. That clustering tightens in proportion to $1/\sqrt{n}$.

| Cases | Passes | 95% interval (approx.) | Width |
| --- | --- | --- | --- |
| 10 | 8 | 0.50 to 1.00 | 0.50 |
| 50 | 40 | 0.68 to 0.90 | 0.22 |
| 200 | 160 | 0.745 to 0.855 | 0.11 |
| 800 | 640 | 0.77 to 0.83 | 0.055 |

The first row shows why a quick 10-case spot check settles very little. The halving rule assumes the cases come from the same source and the pass rate stays about the same.

#### Misconception 1: "95% of future runs will score inside this interval"

Pretend you know the true rate is 0.80. Your 50 cases happened to give 44 passes (0.88), and the code reports about **[0.78, 0.96]**. How often will *new* sets of 50 cases score inside that range?

```python
import random

rng = random.Random(1)
inside = 0
for run in range(10_000):
    passes = 0
    for case in range(50):
        if rng.random() < 0.80:   # true about 80% of the time
            passes += 1
    if 0.78 <= passes / 50 <= 0.96:
        inside += 1
print(inside / 10_000)            # close to 0.71
```

Only about **71%**, with the system completely unchanged. This interval is centered on a lucky sample, and each new run has its own luck.

**Repair:** "95%" means that if you repeatedly collected fresh cases and built a new interval each time, *about 95% of those intervals* would contain the true rate. Your one interval either contains it or does not, and you cannot tell which from the sample. With few cases, or rates near 0% or 100%, this method often captures the true rate less than 95% of the time.

If you change the prompt or model, the old interval does not describe the new system.

#### Misconception 2: "A narrow interval shows the sample was representative"

Suppose you collect 800 cases, all about order tracking, and 768 pass (96%). The interval is narrow, about 0.95 to 0.97.

Real customers, though, split evenly between order tracking (96% pass) and refunds (60% pass). Their true rate is:

$$
0.5 \times 0.96 + 0.5 \times 0.60 = 0.78
$$

The narrow interval is nowhere near 0.78. **Resampling can only reuse rows that are in your file.** It never invents the missing refund questions.

**Repair:** width tells you about wobble from sample size. Whether the cases match real use depends on *how you collected them*, which you must check and report separately. The same applies to grading: if the grades are wrong, you get a range around wrong numbers.

#### Limit: the all-pass file

> [!question] Predict  
> All 10 of your cases pass. What interval does the code print, and is the system proven perfect?

> [!check]- Answer & Why  
> It prints **[1.00, 1.00]**. Every resample draws only from 1s, so every replicate equals 1.0.
>
> The system is **not** proven perfect. The bootstrap cannot produce a failure that the file does not contain. Report "0 failures in 10 cases" and collect more cases. Other interval formulas handle this situation better, such as the Wilson interval, which is outside this unit.

### Exit Check (Production & Transfer)

> [!question] A new feature: meeting-note summaries  
> You have 100 graded summaries and 90 pass. The interval is about [0.84, 0.95].
>
> 1. **Explain:** why would more cases narrow this interval?
> 2. **Code:** for a **90%** interval with 2,000 replicates, which positions in the sorted list do you read? Is it wider or narrower than the 95% one?
> 3. **Plan:** you want a 95% width of about 0.04 instead of about 0.12. Roughly how many cases do you need?
> 4. **Correct the claim:** "95% of nightly runs will score 84 to 95, and the range is tight, so our 100 cases reflect real users." All 100 cases were typed by one developer.

> [!check]- Answer & Why
>
> 1. Each replicate averages more results, so extreme draws cancel more and the replicates bunch together. The middle 95% therefore spans less.
> 2. Set aside 5% at each end: $0.05 \times 2000 = 100$. Read `rates[100]` and `rates[-101]`. It is **narrower**, because keeping less of the list trims more from both ends. The price is that the method captures the true rate less often.
> 3. About **900**. You want one third of the width, so you need $3^2 = 9$ times the cases. This assumes a similar pass rate and source.
> 4. A sound report: "90 of 100 developer-written cases passed (95% bootstrap interval about 84% to 95%). This does not predict nightly scores, and we have not shown that these cases resemble real user input."

### Retention Anchors

**Core primitives**

- **Percentile:** a cut point in a sorted list.
- **95% percentile interval:** the 2.5th to 97.5th percentile of the bootstrap replicates.
- **95% confidence:** the approximate long-run success rate of the method at capturing the true rate.

**Causal edges**

- More cases → replicates cluster more tightly → narrower interval.
- 4× the cases → about half the width.
- Higher confidence level → more of the list kept → wider interval.

**Boundary conditions**

- It is not a forecast of future scores.
- It cannot detect unrepresentative cases or wrong grades.
- All passes or all fails gives zero width, which does not mean certainty.
- An interval on one overall rate says nothing about how a particular kind of question performed.
