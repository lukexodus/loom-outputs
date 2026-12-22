## Variance and Standard Deviation

### Advance Organizer

**Where you are.** You can already compute the **expectation** $E[X]$, the probability-weighted average of a random variable $X$. It tells you where a distribution balances. This unit measures how far the values sit from that balance point.

**Two quick refreshers.**

- **Squares and square roots:** $40^2 = 40 \times 40 = 1600$, and $\sqrt{1600} = 40$ undoes it.
- **Linearity:** the expectation of a sum equals the sum of the expectations, which is also why adding indicator variables counts things on average.

**The problem.** **Latency** is the time a server takes to answer a request, measured here in **milliseconds** (ms, thousandths of a second). These tables are our model of one request to each of two servers.

| Server A: latency $x$ | Requests per 1,000 | $p(x)$ |
| --- | --- | --- |
| 96 ms | 125 | 0.125 |
| 100 ms | 750 | 0.750 |
| 104 ms | 125 | 0.125 |

| Server B: latency $x$ | Requests per 1,000 | $p(x)$ |
| --- | --- | --- |
| 90 ms | 800 | 0.8 |
| 140 ms | 200 | 0.2 |

**Model assumption:** future requests follow these proportions. If conditions change, for example during a traffic surge, the tables may no longer apply.

Both means are 100 ms:

- A: $96(0.125) + 100(0.75) + 104(0.125) = 100$
- B: $90(0.8) + 140(0.2) = 100$

> [!question] Entry Prediction  
> A **deviation** is a value minus the mean. Server B's deviations are $90 - 100 = -10$ and $140 - 100 = +40$.
>
> Before reading on, commit to an answer: is B's probability-weighted average deviation **positive** (because the slow requests are far out), **negative** (because fast requests are more common), or **zero**? Why?

> [!check]- Answer & Why  
> It is **zero**: $0.8(-10) + 0.2(+40) = -8 + 8 = 0$.
>
> The mean is the balance point. The many small misses on the left exactly offset the few large misses on the right. A number that is zero here cannot tell you how spread out B is.

---

### Concrete-to-Abstract Model

#### 1. Concrete: run the experiment

This script draws 100,000 requests from each table. `random.choices` picks a value in proportion to the weights and returns a list, so `[0]` takes the single item out.

```python
import random

random.seed(7)
n = 100_000

def server_a():
    return random.choices([96, 100, 104], weights=[125, 750, 125])[0]

def server_b():
    return random.choices([90, 140], weights=[800, 200])[0]

for name, one_trial in [("A", server_a), ("B", server_b)]:
    total = 0
    signed = 0
    squared = 0
    for _ in range(n):
        x = one_trial()
        total += x                  # for the average latency
        signed += x - 100           # deviation, sign kept
        squared += (x - 100) ** 2   # deviation, squared
    print(name, total / n, signed / n, squared / n)
```

Run it. The three printed averages should be close to these values, though not exactly equal to them:

| Server | Average latency | Average deviation | Average **squared** deviation |
| --- | --- | --- | --- |
| A | 100 | 0 | 4 |
| B | 100 | 0 | 400 |

Only the last column separates the servers.

The script draws each request without regard to earlier ones. That is a choice made for this simulation. Calculating the spread of **one** request from its table needs no independence assumption.

#### 2. Representational: see the squares

A **squared deviation** $(x - \text{mean})^2$ can be drawn as a square whose side is the distance from the mean.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 420" width="100%" role="img" aria-label="Variance as weighted square area (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Variance as weighted square area (svg_diagram)</title>  
<text x="20" y="28" fill="currentColor" font-weight="bold">Server B: a square on each deviation (svg_diagram)</text>  
<rect x="160" y="50" width="240" height="240" fill="currentColor" fill-opacity="0.10" stroke="currentColor" />  
<rect x="100" y="230" width="60" height="60" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<text x="280" y="140" text-anchor="middle" fill="currentColor">side 40 ms</text>  
<text x="280" y="160" text-anchor="middle" fill="currentColor">area 1600 ms²</text>  
<text x="280" y="180" text-anchor="middle" fill="currentColor">0.2 × 1600 = 320</text>  
<text x="95" y="202" text-anchor="middle" fill="currentColor">area 100 ms²</text>  
<text x="95" y="220" text-anchor="middle" fill="currentColor">0.8 × 100 = 80</text>  
<line x1="40" y1="290" x2="480" y2="290" stroke="currentColor" stroke-width="2" />  
<text x="100" y="308" text-anchor="middle" fill="currentColor">90</text>  
<text x="160" y="308" text-anchor="middle" fill="currentColor">100 (mean)</text>  
<text x="400" y="308" text-anchor="middle" fill="currentColor">140</text>  
<text x="20" y="348" fill="currentColor" font-weight="bold">Server A (same scale)</text>  
<rect x="136" y="366" width="24" height="24" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<rect x="160" y="366" width="24" height="24" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<line x1="40" y1="390" x2="480" y2="390" stroke="currentColor" stroke-width="2" />  
<text x="134" y="408" text-anchor="middle" fill="currentColor">96</text>  
<text x="160" y="408" text-anchor="middle" fill="currentColor">100</text>  
<text x="188" y="408" text-anchor="middle" fill="currentColor">104</text>  
<text x="210" y="380" fill="currentColor">0.125 × 16 + 0.125 × 16 = 4</text>  
</svg>

Think back to histograms, where bar area shows proportion. Moving area farther from the balance point makes these squares larger.

#### 3. Abstract: name the invariant

Write $\mu$ (the Greek letter "mu") as a short name for $E[X]$.

The **variance** of $X$ is the expected squared deviation from the mean:

$$
\text{Var}(X) = E\big[(X-\mu)^2\big] = \sum_x (x-\mu)^2\,p(x)
$$

This is $E[g(X)]$, which you already know, with $g(x) = (x-\mu)^2$: transform each value, then take the weighted average.

Squaring makes latency units into **ms²**, which is not a length of time. The square root brings us back to ms. The result is the **standard deviation** (SD), written $\sigma$ (the Greek letter "sigma"):

$$
\sigma = \sqrt{\text{Var}(X)}
$$

So A has $\sigma = \sqrt{4} = 2$ ms, and B has $\sigma = \sqrt{400} = 20$ ms.

#### 4. A second route to the same number

Because $\mu$ is a fixed number, linearity gives:

$$
E[(X-\mu)^2] = E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu E[X] + \mu^2
$$

Since $E[X] = \mu$, the last two terms become $-2\mu^2 + \mu^2 = -\mu^2$. Therefore:

$$
\text{Var}(X) = E[X^2] - (E[X])^2
$$

You saw earlier that $E[g(X)]$ and $g(E[X])$ can differ. For squaring, the gap between them **is** the variance.

```mermaid
flowchart TD
  A["PMF: values x with probabilities p(x)"] --> B["Mean: add x times p(x)"]
  B --> C["Deviation: x minus mean"]
  C --> D["Square each deviation"]
  D --> E["Weight by p(x) and add: variance"]
  E --> F["Square root: standard deviation"]
  A --> G["Add x squared times p(x)"]
  G --> H["Subtract the mean squared"]
  B --> H
  H -. "same number" .-> E
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Server B

**Step 1: find the mean.** Every deviation is measured from it.

$$
\mu = 90(0.8) + 140(0.2) = 72 + 28 = 100 \text{ ms}
$$

**Steps 2 to 4: build one row per value.**

| $x$ | $p(x)$ | Step 2: $x-\mu$ | Step 3: $(x-\mu)^2$ | Step 4: $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 90 | 0.8 | $-10$ | 100 | 80 |
| 140 | 0.2 | $+40$ | 1600 | 320 |
| **Total** | 1.0 |  |  | **400 ms²** |

- **Why subtract?** Spread is about position relative to the center.
- **Why square?** It removes the sign and gives far misses extra influence.
- **Why multiply by $p(x)$?** A common miss must count more than a rare one. Ignoring the weights gives $(100 + 1600)/2 = 850$, which is wrong. It is the same kind of mistake as ignoring base rates.

**Step 5: take the square root** to return to ms: $\sigma = \sqrt{400} = 20$ ms.

**Step 6: check by the second route.** Square the **values**, then weight them.

$$
E[X^2] = 8100(0.8) + 19600(0.2) = 6480 + 3920 = 10400
$$

$$
10400 - 100^2 = 400 \checkmark
$$

**Interpretation:** an SD of 20 ms describes the scale of B's typical misses from its 100 ms mean, with large misses counting extra.

It is **not** the plain average distance, which here is $0.8(10) + 0.2(40) = 16$ ms. That is also a valid measure of spread, but a different one. Nor is the SD the largest miss, which is 40 ms.

#### Faded example: Server D

Server D has mean $7 + 60 + 33 = 100$ ms.

> [!question] Complete the table
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 70 | 0.1 | $-30$ | ? | ? |
| 100 | 0.6 | ? | ? | ? |
| 110 | 0.3 | ? | ? | ? |
>
> Then find the variance and SD with units, and check the variance with $E[X^2] - \mu^2$.

> [!check]- Answer & Why
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 70 | 0.1 | $-30$ | 900 | 90 |
| 100 | 0.6 | 0 | 0 | 0 |
| 110 | 0.3 | $+10$ | 100 | 30 |
>
> $\text{Var}(X) = 120$ ms² and $\sigma = \sqrt{120} \approx 10.95$ ms.
>
> Check: $E[X^2] = 490 + 6000 + 3630 = 10120$, and $10120 - 10000 = 120$.
>
> **Why:** the value at the mean adds nothing to the variance, but its probability still matters. The 0.6 sitting at the center leaves only 0.4 to be spread away from it.

#### Misconception 1: "Variance is the average signed deviation"

It cannot be. For **every** random variable with a finite list of values:

$$
E[X - \mu] = E[X] - \mu = 0
$$

The average signed deviation is 0 for A, B, D and any other such table, however spread out. Variance averages the **squared** deviations. It is never negative, and it equals 0 only when all the probability sits on one value.

#### Misconception 2: "Equal means imply similar behaviour"

Suppose a request fails if it takes **more than** 120 ms.

- Server A: $P(X > 120) = 0$
- Server B: $P(X > 120) = 0.2$, or 200 failures per 1,000 requests

The means are identical, yet users of these servers would have very different experiences.

#### Where the summary breaks: equal variance too

Now meet Server C, the mirror image of B:

| Server | Values (probability) | Mean | Variance | $P(X > 120)$ |
| --- | --- | --- | --- | --- |
| B | 90 (0.8), 140 (0.2) | 100 | 400 | 0.2 |
| C | 60 (0.2), 110 (0.8) | 100 | 400 | 0 |

B has occasional **slow** requests. C has occasional **fast** ones. Squaring erased the direction. Mean and variance are two summaries of a distribution, not the whole distribution. When a threshold matters, go back to the PMF.

---

### Exit Check (Production & Transfer)

> [!question] Do all three parts without looking back  
> **1. Explain.** Why can't the average signed deviation measure spread? Why does the SD have the same units as $X$?
>
> **2. Compute.** Delivery time $X$ on Route P is 20 minutes with probability 0.5, 35 minutes with probability 0.4, and 60 minutes with probability 0.1. Find the variance from the definition, check it with $E[X^2] - (E[X])^2$, and interpret the SD.
>
> **3. Transfer.** Route Q takes 15, 30 or 45 minutes, each with probability $\tfrac13$. A delivery is late if it takes **more than** 45 minutes. Compare the two routes' means, variances and chances of being late. Would your choice change if "late" meant **45 minutes or more**?

> [!check]- Answer & Why  
> **1.** Positive and negative deviations cancel exactly, because $E[X-\mu] = \mu - \mu = 0$. Variance is in squared units, and taking the square root returns the original units.
>
> **2.** $\mu = 10 + 14 + 6 = 30$ minutes.
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | weighted |
| --- | --- | --- | --- | --- |
| 20 | 0.5 | $-10$ | 100 | 50 |
| 35 | 0.4 | $+5$ | 25 | 10 |
| 60 | 0.1 | $+30$ | 900 | 90 |
>
> $\text{Var}(X) = 150$ minutes².
>
> Check: $E[X^2] = 200 + 490 + 360 = 1050$, and $1050 - 900 = 150$.
>
> $\sigma = \sqrt{150} \approx 12.2$ minutes. This is the scale of a typical miss from the 30-minute mean, with large misses counting extra. It is not a maximum or a guaranteed range. Notice that the rare 60-minute trip supplies 90 of the 150.
>
> **3.** Route Q has mean $(15+30+45)/3 = 30$ and variance $(225+0+225)/3 = 150$. Both summaries match Route P.
>
| Late rule | Route P | Route Q | Better choice |
| --- | --- | --- | --- |
| more than 45 | 0.1 | 0 | Q |
| 45 or more | 0.1 | $\tfrac13$ | P |
>
> **Why:** equal mean and variance do not fix the shape. The better route depends on exactly which outcomes count as late, so you need the PMF. These answers also assume that the stated probabilities describe the trip you are about to make.

If you missed part 2, redo the Server D table from a blank page. If you missed part 3, redraw both PMFs as bar charts and shade the late outcomes under each rule.

---

### Retention Anchors

**Core primitives**

- **Squared deviation:** $(x-\mu)^2$
- **Variance:** $\text{Var}(X) = \sum_x (x-\mu)^2 p(x)$, in squared units
- **Standard deviation:** $\sigma = \sqrt{\text{Var}(X)}$, in original units
- **Check:** $\text{Var}(X) = E[X^2] - (E[X])^2$

**Causal edges**

- Signed deviations cancel → square them before averaging.
- Squaring → far values have a strong influence, and direction is lost.
- Squared units → take the square root for an interpretable scale.

**Boundary conditions**

- The results describe the PMF you assumed. A wrong or outdated model gives a misleading spread.
- SD is not the plain average distance or the largest distance.
- SD alone does not tell you what fraction of outcomes lies near the mean.
- Equal means and variances can hide different shapes and different threshold risks.
