## Where Resampling and Formulas Break

### Advance Organizer

So far you have two ways to build a confidence interval:

- **Formula interval:** estimate ± critical value × standard error, using Student's t for a mean because the spread is itself estimated.
- **Bootstrap interval:** resample your data with replacement many times, then take the middle 95% of the results.

You also saw that bell-curve reasoning can fail under strong skew, heavy tails or dependence. This unit asks **how each interval method fails, and what to use instead.**

Terms used here:

| Term | Plain meaning |
| --- | --- |
| **Model** | An assumed recipe for how the data are produced |
| **Parametric** | The recipe has a few adjustable numbers (parameters) |
| **Extreme** | The largest or smallest value |
| **Cluster** | A group of rows that share a source, such as one person's repeated readings |

> [!question] Entry Prediction  
> A shuttle leaves every $\theta$ ("theta") minutes. You arrive at random moments, so your wait is equally likely to be anywhere from 0 to $\theta$. Secretly, $\theta = 10$. Your 10 recorded waits are:
>
> `2.3, 7.8, 0.9, 5.5, 9.1, 3.4, 6.2, 1.7, 8.0, 4.6`
>
> You bootstrap the **maximum** 100,000 times. Can the 95% percentile interval contain 10? Would more resamples help?

> [!check]- Answer & Why  
> No, and no. A resample only reuses recorded waits, so its maximum can never exceed 9.1. More resamples reduce Monte Carlo error, but they cannot create a value your data do not contain.

### Intuition to Formalism

#### Scene 1: the ordinary bootstrap hits a ceiling

A resample misses the value 9.1 only if all 10 draws avoid it. So:

$$
P(\text{resample max} = 9.1) = 1 - 0.9^{10} \approx 0.65
$$

About 65% of bootstrap maxima are *exactly* 9.1. The real maximum of 10 new waits would essentially never land exactly on any chosen number. The bootstrap picture has a large spike where the real sampling distribution is smooth.

This is **bootstrap failure for extremes**: resampling cannot show what lies beyond the edge of your sample, and the edge is exactly what you are asking about.

#### Scene 2: simulate from a model instead

Here you know something extra: random arrivals at a regular shuttle give waits spread evenly from 0 to $\theta$. That is a model with one parameter.

A **parametric bootstrap** fits the model to the data, then draws *new* samples from the fitted model rather than from the data.

**Worked example**

| Step | Action | Why |
| --- | --- | --- |
| 1. Fit | Estimate $\hat\theta = 9.1$ ("theta-hat") | The largest wait is our estimate of the limit |
| 2. Simulate | Draw 10 fresh waits from 0 to 9.1, keep the max, repeat | This imitates rerunning the study |
| 3. Compare | 95% of maxima fall between 0.692 and 0.997 **of the limit used** | Inside the simulation, the limit is known |
| 4. Transfer | Assume $0.692 \le 9.1/\theta \le 0.997$ | Stretching $\theta$ stretches every wait equally, so these fractions hold for any $\theta$ |
| 5. Solve | $9.12 \le \theta \le 13.16$ | Rearrange each end for $\theta$ (computed from unrounded fractions) |

Step 4 matters. The plain middle 95% of simulated maxima is about $[6.29, 9.08]$, which also misses 10. Those are likely values of the **maximum**, not of the **limit**. Simulating from a model does not by itself repair an interval.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 175" role="img" style="max-width:100%;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>Two intervals for the shuttle limit (svg_diagram)</title>  
<text x="40" y="18">Two intervals for the shuttle limit (svg_diagram)</text>  
<line x1="340" y1="32" x2="340" y2="140" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="346" y="42">true θ = 10</text>  
<text x="112" y="55">ordinary bootstrap: 6.2 to 9.1</text>  
<line x1="112" y1="65" x2="286" y2="65" stroke="currentColor" stroke-width="6" />  
<text x="360" y="92">model-based: 9.12 to 13.16</text>  
<line x1="287" y1="104" x2="530" y2="104" stroke="currentColor" stroke-width="6" />  
<line x1="40" y1="140" x2="590" y2="140" stroke="currentColor" />  
<text x="96" y="158">6</text><text x="216" y="158">8</text><text x="333" y="158">10</text><text x="453" y="158">12</text><text x="573" y="158">14</text>  
</svg>

> [!question] Faded Example  
> Five waits from a different shuttle have a maximum of 12. Simulation shows that for 5 waits, the max is between **0.478** and **0.995** of the limit 95% of the time.
>
> 1. Write the inequality for $12/\theta$.
> 2. Solve for $\theta$.
> 3. What share of ordinary bootstrap maxima would equal 12?

> [!check]- Answer & Why
>
> 1. $0.478 \le 12/\theta \le 0.995$
> 2. $12/0.995 \le \theta \le 12/0.478$, so about $12.06 \le \theta \le 25.1$. The interval is wide because 5 waits say little about where the limit is.
> 3. $1 - 0.8^5 \approx 0.67$. This is the chance that at least one of 5 draws picks the largest value.

#### Scene 3: 20 rows, but only 5 people

Five people each have their reaction time measured 4 times (milliseconds). You want the average for the wider population of people.

| Person | Readings | Person mean |
| --- | --- | --- |
| A | 197, 199, 201, 203 | 200 |
| B | 227, 229, 231, 233 | 230 |
| C | 247, 249, 251, 253 | 250 |
| D | 267, 269, 271, 273 | 270 |
| E | 297, 299, 301, 303 | 300 |

Readings from one person barely differ, while people differ a lot. A fifth reading from person A tells you little about anyone else.

**Cluster resampling** draws whole clusters with replacement and keeps each drawn cluster's rows together.

```text
Ordinary (rows):   199, 301, 249, 271, 197, ...   20 separate draws
Cluster (people):  B, E, E, A, C                  5 draws, each bringing 4 readings
```

**Worked trace** for that cluster draw: the person means are 230, 300, 300, 200, 250. Every person has 4 readings, so the resample mean is $(230+300+300+200+250)/5 = 256$. Repeat many times and take the spread of these means.

> [!question] Faded Example  
> Riders have unequal numbers of deliveries (minutes): A: `20, 22`; B: `30, 32`; C: `40, 42, 44`. A cluster draw gives **B, B, C**. Which rows are in the resample, and what is its mean?

> [!check]- Answer & Why  
> Rows: `30, 32, 30, 32, 40, 42, 44`. Mean: $250/7 \approx 35.7$. B appears twice and brings all its rows both times. Divide by the rows actually drawn (7), because cluster sizes differ.

#### Run it and audit it

```python
import random

def mean(xs): return sum(xs) / len(xs)

def sd(xs):
    m = mean(xs)
    return (sum((x - m) ** 2 for x in xs) / (len(xs) - 1)) ** 0.5

def middle95(values):
    v = sorted(values)
    return v[int(0.025 * len(v))], v[int(0.975 * len(v))]

def resample(xs):
    return [random.choice(xs) for _ in xs]

B = 100_000
random.seed(7)

# Demo 1: shuttle waits (minutes)
waits = [2.3, 7.8, 0.9, 5.5, 9.1, 3.4, 6.2, 1.7, 8.0, 4.6]
top, n = max(waits), len(waits)

boot = [max(resample(waits)) for _ in range(B)]
print("share of resample maxima equal to 9.1:", round(boot.count(top) / B, 3))
print("ordinary bootstrap interval:", middle95(boot))

sim = [max(random.uniform(0, top) for _ in range(n)) for _ in range(B)]
lo, hi = middle95(sim)
print("middle 95% of simulated maxima:", round(lo, 2), round(hi, 2))
a, b = lo / top, hi / top
print("fractions of the limit:", round(a, 3), round(b, 3))
print("interval for theta:", round(top / b, 2), round(top / a, 2))

# Demo 2: 5 people, 4 reaction times each (ms)
people = [[197,199,201,203], [227,229,231,233], [247,249,251,253],
          [267,269,271,273], [297,299,301,303]]
flat = [x for p in people for x in p]
print("mean:", mean(flat))
print("formula SE, 20 rows:", round(sd(flat) / len(flat) ** 0.5, 2))

rows = [mean(resample(flat)) for _ in range(B)]
print("row bootstrap SE:", round(sd(rows), 2), middle95(rows))

clus = [mean([x for p in resample(people) for x in p]) for _ in range(B)]
print("cluster bootstrap SE:", round(sd(clus), 2), middle95(clus))

pm = [mean(p) for p in people]
se = sd(pm) / len(pm) ** 0.5
print("t interval on 5 person means:", round(se,2),
      round(mean(pm) - 2.776 * se, 1), round(mean(pm) + 2.776 * se, 1))
```

```text
share of resample maxima equal to 9.1: 0.65
ordinary bootstrap interval: (6.2, 9.1)
middle 95% of simulated maxima: 6.29 9.08
fractions of the limit: 0.692 0.997
interval for theta: 9.12 13.16
mean: 250.0
formula SE, 20 rows: 7.83
row bootstrap SE: 7.66 (235.0, 264.9)
cluster bootstrap SE: 15.25 (220.0, 280.0)
t interval on 5 person means: 17.03 202.7 297.3
```

#### The invariant rule

> **An interval is only as good as its imitation of how the data arose.** Simulate the independent units that were actually sampled, from a stand-in population that can produce the behaviour your estimate depends on.

```mermaid
flowchart TD
    A["What was sampled independently?"] --> B{"Rows grouped by a shared source?"}
    B -- Yes --> C["Keep clusters whole; check how many clusters"]
    B -- No --> D{"Target is a max or min?"}
    D -- Yes --> E{"Defensible model?"}
    E -- Yes --> F["Parametric bootstrap, correctly converted to the parameter"]
    E -- No --> G["Report the observed extreme; claim no interval beyond it"]
    D -- No --> H{"Very small sample or rare huge values?"}
    H -- Yes --> I["State model assumptions or collect more data"]
    H -- No --> J["Formula or bootstrap"]
```

### First-Principles Mechanism & Misconceptions

The ordinary bootstrap uses your sample as a **stand-in population**. That works when the stand-in resembles the real population in the ways that affect your estimate. A mean draws on every value, so it often does well with moderate or large samples. A maximum depends on the edge, where the stand-in simply stops.

#### Misconception 1: "The bootstrap is assumption-free"

> [!question] Predict  
> Your sample is `2, 5, 11`. What is the lowest and highest mean any resample can have? How does the bootstrap standard error compare with $s/\sqrt{n}$?

> [!check]- Refute  
> Resample means can only run from 2 to 11. There are $3^3 = 27$ equally likely ordered resamples. "All 2s" and "all 11s" each have chance $1/27 \approx 3.7\%$, more than 2.5%, so the percentile interval is $[2, 11]$.
>
> The bootstrap standard error is about **2.16**, while $s/\sqrt{n} \approx 2.65$. The bootstrap divides squared deviations by $n$ rather than $n-1$, the downward bias you met earlier. The t interval, $6 \pm 4.303 \times 2.65 \approx [-5.4, 17.4]$, is far wider. It gets that width by assuming a roughly bell-shaped population.

**Repair:** the bootstrap drops the bell-shape formula but still assumes that:

1. The sample is a good picture of the population.
2. The unit you resample is the unit that was independently sampled.
3. The estimate does not hinge on something the sample cannot show, such as the true edge.

A parametric bootstrap adds an explicit model, and it inherits that model's errors. Suppose long waits near 10 are actually rare, thinning to nothing at the limit. The even-spread method above then covers the true limit only about 63% of the time.

#### Misconception 2: "Bootstrap and formula agree, so both are right"

> [!question] Predict  
> For the reaction times, the formula gives SE 7.83 and the row bootstrap gives 7.66. Is this agreement good evidence?

> [!check]- Refute  
> No. Both treat 20 rows as 20 independent pieces of information. They share the same wrong assumption, so they make the same mistake. Resampling people gives SE 15.25, about twice as large.

**Repair:** agreement shows that two calculations are consistent with each other. It does not check what they both assume.

A sharper case: each value is 1 with chance 0.99 and 1000 with chance 0.01, so the true mean is 10.99. With 30 draws, the chance of seeing no 1000 is $0.99^{30} \approx 0.74$. Your data are then thirty 1s, and **both methods give exactly $[1, 1]$**. They agree perfectly and miss completely.

#### What "95%" actually delivered

These figures come from a separate simulation: 4,000 artificial datasets per situation and 4,000 resamples per bootstrap. Coverage near 95% has Monte Carlo error of roughly ±0.7 percentage points (two standard errors).

| Situation | Method | Actual coverage |
| --- | --- | --- |
| Even-spread maximum, 10 values | Ordinary bootstrap percentile | 0% |
| Same | Model-based, converted to the limit | 95% |
| Thinning edge, wrong model | Model-based, converted to the limit | 63% |
| Bell-shaped mean, 3 values | Bootstrap / t | 75% / 95% |
| Bell-shaped mean, 5 values | Bootstrap / t | 84% / 95% |
| Bell-shaped mean, 30 values | Bootstrap / t | 94% / 95% |
| Rare 1000s, 30 values | Bootstrap / t | about 26% each |
| 5 people × 4 readings | Row t / row bootstrap | 61% / 57% |
| Same | Cluster bootstrap / t on person means | 85% / 96% |
| 30 people × 4 readings | Cluster bootstrap / t on person means | 93% / 95% |

**Boundary conditions**

- **Cluster resampling** assumes the clusters are independent of one another. With only 5, it is still too narrow. More readings per person do not fix a shortage of people.
- **The t interval on person means** did well here partly because person levels were generated from a bell curve, with equal readings per person.
- **Heavy tails with no mean** leave a "mean interval" with no target at all. The software will still print numbers.

### Contrasting Cases

| Case | What matters | Sensible choice |
| --- | --- | --- |
| Mean of 200 independent, mildly skewed waits | Many independent values, ordinary target | Formula or bootstrap (**non-failure case**) |
| 30 people, one reading each | Each row is its own unit | Ordinary bootstrap; clustering changes nothing |
| 30 people, 50 readings each | 30 independent units, not 1,500 | Cluster by person |
| Longest possible wait, shuttle mechanism known | Extreme with a defensible model | Parametric bootstrap |
| Longest possible wait, mechanism unknown | Extreme with no model | Report the largest seen; the true limit may be higher |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the ordinary bootstrap fails for a maximum but can work well for a mean.

> [!check]- Answer & Why  
> The bootstrap samples from your data, so nothing can exceed the observed maximum, and many resample maxima pile up exactly on it. The true limit lies beyond. A mean combines all the values and varies much more like its real sampling distribution when the sample is reasonably large and well behaved.

> [!question] 2. Discrimination  
> Choose an approach for each:  
> (a) The average daily sales across shops, from 12 randomly chosen shops with 30 days each.  
> (b) The share of defective items, after finding 0 defects in 40 independent items.

> [!check]- Answer & Why  
> (a) Resample whole shops, or use a t interval on the 12 shop means as a comparison. The independent units are shops, not 360 days. With only 12 clusters, treat the interval as possibly too narrow.  
> (b) Every bootstrap resample has 0 defects, giving $[0,0]$, and the Wald interval does the same. Use the Agresti–Coull adjustment, which does not claim certainty from a finite sample.

> [!question] 3. Novel transfer  
> Raffle tickets are numbered 1 to $N$, with $N$ unknown. In 8 draws **with replacement**, the largest number seen is 412. Describe a parametric bootstrap that shows how far below $N$ the largest draw tends to fall. State one way it could mislead you.

> [!check]- Answer & Why  
> Model each draw as equally likely from 1 to $N$. Set $\hat N = 412$. Repeatedly draw 8 whole numbers from 1 to 412, record each maximum divided by 412, and take the middle 95% of those fractions, from $a$ to $b$. An approximate interval is $412/b \le N \le 412/a$; round sensibly because $N$ is a whole number, and it cannot be below 412. It misleads if the model is wrong, for example if higher-numbered tickets are less likely to be drawn.

> [!question] 4. Spiral link: effective sample size  
> The row bootstrap SE was 7.66 and the cluster SE 15.25. Standard error shrinks like $1/\sqrt{n}$. Roughly how many independent readings are the 20 rows worth? What does this say about what the bootstrap "resamples"?

> [!check]- Answer & Why  
> The SE is about 2 times larger, so the information is about $2^2 = 4$ times smaller: $20/4 = 5$. That matches the 5 people. Resampling your sample works only when the pieces you resample reflect how independent information entered the study.

### Retention Anchors

**Primitives**

- **Parametric bootstrap:** fit a model, simulate new samples from it, then convert the results into a statement about the parameter.
- **Cluster resampling:** draw whole independent groups with replacement.
- **Extreme-value failure:** the ordinary bootstrap cannot go beyond the observed edge.

**Causal edges**

- Resampling only observed values → a hard ceiling → no coverage of a higher limit.
- Dependent rows treated as independent → SE too small → intervals too narrow.
- Very few units → a poor stand-in population → bootstrap undercoverage.
- Wrong model → confident simulation of the wrong world.

**Refuted**

- ~~The bootstrap is assumption-free.~~ It assumes a representative sample, the right resampling unit and a suitable target.
- ~~Agreement proves correctness.~~ Two methods can share one mistake.
