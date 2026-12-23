## The Bootstrap: Resample Your Sample

### Advance Organizer

**Where you are.** You have built a sampling distribution by brute force: draw many fresh samples from a population you know, compute the statistic each time, and look at the pile of results. You have also estimated a mean's standard error from one sample with $s/\sqrt{n}$.

**The problem.** In real work you usually get **one** sample, so you cannot draw thousands of fresh ones. For the mean, $s/\sqrt{n}$ rescues you. For the median and many other statistics, you have no such simple formula in your toolbox.

**The idea.** Let your one sample stand in for the population, and draw from *it* many times. This is called the **bootstrap**.

> [!question] Entry Prediction  
> You have one sample of 50 waiting times. You draw 50 values from it, putting each value back before the next draw, and record the mean. You repeat this 10,000 times.
>
> 1. Where will the pile of means be centered: at the **population** mean or at **your sample's** mean?
> 2. Will its spread be near zero, similar to the spread from 10,000 fresh samples, or far wider?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **At your sample's mean.** The procedure only ever sees your 50 values, so nothing can pull it toward a population value it has never seen.
> 2. **Usually similar.** The spread of a mean depends on how varied the individual values are and how many you average. Your sample gives an estimate of the first, and you keep the second the same (50).

### Concrete-to-Abstract Model

#### A case small enough to do by hand

Five delivery times in minutes: **[4, 6, 7, 9, 14]**. The mean is 8 and the median is 7.

**Resampling with replacement** means drawing one value, writing it down, **putting it back**, and drawing again, until you have as many values as the original sample. The new list is called a **resample**. A value can appear twice, three times, or not at all.

Suppose a random generator picks these list positions (counting from 0):

| Positions drawn | Resample | Mean | Sorted | Median |
| --- | --- | --- | --- | --- |
| 1, 4, 1, 0, 2 | 6, 14, 6, 4, 7 | 7.4 | 4, 6, **6**, 7, 14 | 6 |
| 3, 3, 2, 0, 3 | 9, 9, 7, 4, 9 | 7.6 | 4, 7, **9**, 9, 9 | 9 |
| 4, 2, 4, 1, 3 | 14, 7, 14, 6, 9 | 10.0 | 6, 7, **9**, 14, 14 | 9 |
| 0, 2, 1, 0, 2 | 4, 7, 6, 4, 7 | 5.6 | 4, 4, **6**, 7, 7 | 6 |

The statistic changes from row to row although no new delivery happened. Collect it over many resamples and you have the **bootstrap distribution**. Its standard deviation is the **bootstrap standard error**.

For the four means above:

1. **Center:** $(7.4+7.6+10.0+5.6)/4 = 7.65$
2. **Squared deviations:** $0.0625,\ 0.0025,\ 5.5225,\ 4.2025$
3. **Average, then square root:** $\sqrt{9.79/4} \approx 1.56$

Four resamples are far too few for real work. A computer does thousands, and this unit uses $B = 10{,}000$, where $B$ is the number of resamples.

#### The structure

```mermaid
flowchart TB
    subgraph REAL["Real world: you get one pass"]
        P["Population (unknown)"] -->|"collect n values"| S["Your sample"]
        S --> T["Your statistic"]
    end
    subgraph BOOT["Bootstrap world: repeat B times"]
        F["Sample plays the population"] -->|"draw n WITH replacement"| R["Resample"]
        R --> RS["Resample statistic"]
        RS --> D["Bootstrap distribution: B values"]
        D --> SE["Its SD is the bootstrap SE"]
    end
    S -->|"stands in for"| F
```

**The invariant (what stays true every time):** *resample is to sample as sample is to population.* This is the plug-in principle: put what you have where the unknown thing belongs.

Two details make the copy faithful:

- **With replacement.** Drawing all 5 values *without* putting them back only shuffles them. The mean would always be 8 and the spread would be 0.
- **Same size $n$.** Spread depends on sample size. Resamples of 500 would describe the precision of a study you did not run.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: test the bootstrap against the truth

Here we *build* the population, so we can do something impossible in real work: compare the bootstrap with fresh samples.

```python
import random
from statistics import mean, median, stdev

random.seed(7)
# right-skewed waiting times: most are short, a few are very long
population = [random.lognormvariate(2, 0.8) for _ in range(100_000)]
n = 50
sample = random.sample(population, n)      # the ONE sample we "collected"

def bootstrap(data, stat, B):
    results = []
    for _ in range(B):
        resample = random.choices(data, k=len(data))   # WITH replacement
        results.append(stat(resample))
    return results

def fresh(stat, B):                        # only possible in a simulation
    return [stat(random.sample(population, n)) for _ in range(B)]

for name, stat in [("mean", mean), ("median", median)]:
    b = bootstrap(sample, stat, 10_000)
    f = fresh(stat, 10_000)
    print(name)
    print("  population value  ", round(stat(population), 2))
    print("  our sample's value", round(stat(sample), 2))
    print("  bootstrap: center", round(mean(b), 2), " SE", round(stdev(b), 2))
    print("  fresh:     center", round(mean(f), 2), " SE", round(stdev(f), 2))
print("formula s/sqrt(n):", round(stdev(sample) / n**0.5, 2))
```

| Line | What it does | Why |
| --- | --- | --- |
| `random.sample(population, n)` | Draws without replacement | Models collecting real data: 50 different waits |
| `random.choices(data, k=len(data))` | Draws with replacement | Makes a resample of the same size |
| `stat(resample)` | Applies whatever function you pass | One loop serves mean, median, and others |
| `stdev(b)` | Spread of the results | This is the bootstrap SE |

Printed results, arranged as a table:

|  | Mean | Median |
| --- | --- | --- |
| Population value | 10.19 | 7.39 |
| Our sample's value | 10.39 | 7.31 |
| Bootstrap center | 10.39 | 7.36 |
| Bootstrap SE | **1.50** | **0.67** |
| Fresh-sample center | 10.22 | 7.46 |
| Fresh-sample SE (the benchmark) | **1.39** | **1.03** |
| Formula $s/\sqrt{n}$ | 1.51 | none in our toolbox |

**Read it honestly.** For the mean, the bootstrap SE (1.50) is close to the benchmark (1.39). For the median, it is about a third too small (0.67 against 1.03). A bootstrap SE is itself an **estimate** made from one sample, and it can miss.

#### Why the bootstrap and the formula agree for the mean

In the five-value example, one draw from the sample has variance equal to the average squared deviation:

$$
\frac{16+4+1+1+36}{5} = 11.6
$$

The 5 draws are independent because each value is put back, so variances add, and the mean of a resample has

$$
\text{SE} = \sqrt{11.6/5} \approx 1.52
$$

The formula gives $s/\sqrt{n} \approx 1.70$, because $s$ divides by $n-1=4$ rather than 5. In general, with very many resamples, the bootstrap SE of a mean is $\frac{s}{\sqrt{n}}\sqrt{\frac{n-1}{n}}$. At $n=5$ the gap is noticeable. At $n=50$ it is about 1%.

So for a mean, simulation and formula are two routes to nearly the same number. The bootstrap's advantage is that the same loop also handles the median.

#### Faded step 1: finish the arithmetic

> [!question] Your turn  
> Use the sample [4, 6, 7, 9, 14]. Three resamples use positions **[2, 0, 4, 4, 1]**, **[3, 1, 0, 2, 0]**, and **[4, 3, 3, 1, 2]**. Find each resample's **median**, then the center and bootstrap SE of those three medians (divide by 3).

> [!check]- Answer & Why
>
> - [7, 4, 14, 14, 6] sorts to 4, 6, **7**, 14, 14.
> - [9, 6, 4, 7, 4] sorts to 4, 4, **6**, 7, 9.
> - [14, 9, 9, 6, 7] sorts to 6, 7, **9**, 9, 14.
>
> Center: $(7+6+9)/3 \approx 7.33$. Squared deviations: $0.11,\ 1.78,\ 2.78$. SE $=\sqrt{4.67/3} \approx 1.25$.
>
> **Why:** the SE is the spread of the *statistics*, one number per resample. It is not the spread of the values inside any single resample.

#### Faded step 2: finish the code

> [!question] Fill the two blanks
>
> 
>
```python
def boot_se(data, stat, B):
    results = []
    for _ in range(B):
        resample = random.choices(data, k=______)
        results.append(stat(resample))
    return ______
```

> [!check]- Answer & Why  
> The blanks are `len(data)` and `stdev(results)`.
>
> **Why:** `len(data)` keeps the resample the same size as the study you actually ran. `stdev(results)` measures how much the statistic moves between resamples. Returning `mean(results)` would report the center, which says nothing about precision.

#### Misconception 1: "The bootstrap creates new data"

It only **reuses** your values. Across 10,000 resamples of our 50 waits, no value outside those 50 can ever appear.

A natural follow-up thought is that more resamples must mean more precision. Add this to the bottom of the script, then the two later experiments below it in order:

```python
print("--- A: five new samples")
for i in range(1, 6):
    s = random.sample(population, n)
    for stat in (mean, median):
        r = bootstrap(s, stat, 10_000)
        print(i, stat.__name__, round(stat(s), 2), round(mean(r), 2), round(stdev(r), 2))

print("--- B: more resamples")
for B in (1_000, 10_000, 100_000):
    print(B, round(stdev(bootstrap(sample, mean, B)), 2))
```

Experiment B prints SEs of **1.47, 1.50, 1.50**. A hundred times more resamples does not shrink the SE. Raising $B$ only pins down the answer *this sample* gives. To get a genuinely smaller SE, you typically need a larger $n$: more real observations.

#### Misconception 2: "The bootstrap distribution is centered on the true parameter"

Experiment A takes five new samples from the same population. The true mean stays 10.19 and the true median stays 7.39.

| Sample | Sample mean | Bootstrap center | Bootstrap SE | Sample median | Bootstrap center | Bootstrap SE |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 8.79 | 8.76 | 1.04 | 6.65 | 6.50 | 1.17 |
| 2 | 9.20 | 9.19 | 0.94 | 7.36 | 7.27 | 1.15 |
| 3 | 9.29 | 9.29 | 0.90 | 7.35 | 7.40 | 1.42 |
| 4 | **13.73** | **13.74** | 1.92 | 9.40 | 9.40 | 0.77 |
| 5 | 11.70 | 11.71 | 1.89 | 6.93 | 7.59 | 1.11 |

Look at sample 4. Its mean is far above 10.19, and the bootstrap pile sits right there with it. The center follows **the sample**. For medians it can sit a little away from the sample's median (sample 5), but it still has no access to the truth.

So use the bootstrap for its **spread**. Averaging the resample means does not give a better estimate than the sample mean you already had.

The SEs also differ from sample to sample (0.90 to 1.92 for the mean). With skewed data, whether your sample happens to catch the rare long waits matters a lot.

#### The bootstrap repairs no collection bias

Suppose the logging app silently drops every wait longer than 12 minutes. About 73% of the population survives that filter.

```python
print("--- C: biased collection")
short_only = [x for x in population if x <= 12]
s = random.sample(short_only, n)
r = bootstrap(s, mean, 10_000)
print(round(mean(s), 2), round(mean(r), 2), round(stdev(r), 2))
```

It prints sample mean **6.04**, bootstrap center **6.03**, SE **0.43**. The truth is 10.19. The result looks *more* precise than the honest sample's (SE 1.50), yet it misses by almost ten of its own SEs. The missing long waits are in no resample.

#### When this simple bootstrap breaks

| Situation | What goes wrong |
| --- | --- |
| Biased collection | The pile centers on a biased value, and its SE says nothing about the bias |
| Dependent values (e.g., back-to-back waits in one rush) | Drawing values one at a time destroys the dependence; with positive dependence the SE is typically too small |
| Very small $n$ | Few distinct values; the pile can be lumpy and the SE unreliable |
| Strong skew | A sample that misses the long tail gives too small an SE |
| Heavy tails with no mean | The code still prints a number, but it does not describe a stable precision for the mean |

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Produce and explain  
> Write, from a blank page, code or numbered steps that estimate the standard error of a **median** from one sample. Then explain in 2–3 sentences why the resample medians' spread can stand in for the spread across fresh samples, and why their center cannot reveal the true median.

> [!check]- Answer & Why
>
> 1. Start with an empty list.
> 2. Repeat $B$ times: draw $n$ values from the sample **with replacement**, take their median, and append it.
> 3. Return the standard deviation of the list.
>
> **Why the spread works:** drawing from the sample imitates drawing from the population, because the sample's values and their relative frequencies approximate the population's. Keeping size $n$ imitates the same amount of averaging. The imitation is approximate, so the SE is an estimate.
>
> **Why the center fails:** every resample is built from your sample alone. If your sample happens to run high, the whole pile runs high.

> [!question] 2. Transfer: audit two colleagues  
> A gardener plants 40 seeds from **one packet**, and 30 sprout. The data are thirty 1s and ten 0s, so the mean is the sprouting proportion. Colleague A writes `random.sample(data, k=len(data))`. Colleague B writes `random.choices(data, k=1000)`. Both report the SD of the resample means.
>
> 1. What SE does A get, and why?
> 2. Is B's SE too big or too small, and by what factor?
> 3. What should a correct bootstrap SE be close to?
> 4. With correct code, what can you claim about *all packets of this brand*?

> [!check]- Answer & Why
>
> 1. **Zero.** Drawing all 40 without replacement only reorders them, so the proportion is 0.75 every time. A zero SE here is a bug, not perfect certainty.
> 2. **Too small, by about $\sqrt{1000/40} = 5$.** B gets about 0.014, which describes a 1,000-seed study that never happened.
> 3. About $\sqrt{0.75 \times 0.25/40} \approx 0.068$, the standard error of a proportion. For 0/1 data, the bootstrap with very many resamples targets exactly this plug-in formula.
> 4. **Very little.** The SE describes seed-to-seed sampling variation, treating the seeds as independent random draws from the same source. That source is one packet. Differences between packets never entered the data, so no amount of resampling can measure them.

### Retention Anchors

**Core primitives**

- **Resample with replacement:** $n$ draws from your $n$ values, putting each back.
- **Bootstrap distribution:** the statistic computed on many resamples.
- **Bootstrap SE:** the standard deviation of that distribution.

**Causal edges**

- Sample stands in for population → resampling imitates sampling → spread estimates the SE.
- Every resample comes from the sample → the pile follows the sample, including its luck and its bias.
- More resamples ($B$) → steadier computation, **not** more information.
- More real observations ($n$) → typically a smaller SE.

**Boundary conditions**

- Use this version for independent draws from the population you care about.
- Distrust it for biased or dependent data, very small samples, and extreme tails.
- For a mean, check it against $s/\sqrt{n}$. A large gap at moderate $n$ suggests a code error.
