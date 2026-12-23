## Mean Line Versus New Point

*Chapter 8, Regression Inference · Unit 56 of 59 (ch08.it04)*

### Advance Organizer

**Refresher (ch08.it03):** a regression table gives each coefficient's estimate, standard error, test and interval, plus the residual standard error $s$, which is the typical size of a point's vertical miss from the line.

The table describes the **coefficients**. Now you will use the fitted line to answer two questions that sound alike:

| Question | Who asks it | What it is about |
| --- | --- | --- |
| "What is the **average** delivery time for 5 km orders?" | A planner | A point on the true average line |
| "How long will **my** 5 km order take?" | A customer | One new delivery |

Both get the same best guess from the line. They do **not** get the same uncertainty.

### Entry Prediction

A courier records 10 deliveries. The fitted line is **time = 10 + 3 × km**, with $s = 4$ minutes.

| km | 1 | 1 | 3 | 3 | 5 | 5 | 7 | 7 | 9 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| minutes | 11 | 15 | 14 | 24 | 22 | 28 | 26 | 36 | 36 | 38 |

> [!question] Commit before reading on
>
> 1. At 5 km, which range must be wider: one for the average time, or one for a single new delivery?
> 2. With 1,000 deliveries instead of 10, which ranges shrink toward zero width: both, one, or neither?
> 3. A 95% range is drawn around the **average** line. About how many of the 10 data points will fall inside it: 9 or 10, or far fewer?

> [!check]- Answer & Why
>
> 1. **The single delivery.** It carries the line's uncertainty *plus* its own random delay.
> 2. **Only the average's range.** More data pins down the line, but cannot remove the randomness of a delivery that has not happened.
> 3. **Far fewer: 4 of 10 here.** That range is about where the average lies, not where individual deliveries land.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, the ten misses

| km | 1 | 1 | 3 | 3 | 5 | 5 | 7 | 7 | 9 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| line says | 13 | 13 | 19 | 19 | 25 | 25 | 31 | 31 | 37 | 37 |
| miss (actual − line) | −2 | +2 | −5 | +5 | −3 | +3 | −5 | +5 | −1 | +1 |

The squared misses add to 128. With $10 - 2 = 8$ degrees of freedom, $s = \sqrt{128/8} = 4$ minutes.

#### Step 2: Simulate before any formula

Inside a simulation we can do what real life forbids: **know the truth**. Suppose the true rule is time = 10 + 3 × km, plus random noise with standard deviation 4.

Each round, the script below:

1. makes a fresh set of $n$ deliveries and fits a line;
2. records how far the line is from the true average at distance `x0`;
3. sends **one more** delivery and records how far it lands from the line.

Run it. It also tries a lopsided kind of noise, which we will use later.

```python
import random

XS = [1, 3, 5, 7, 9]                      # distances in km

def bell():   return random.gauss(0, 4)                    # symmetric noise
def skewed(): return 4 * (random.expovariate(1) - 1)       # rare long delays

def middle95(values):
    v = sorted(values)
    return f"{v[int(.025*len(v))]:+6.2f} to {v[int(.975*len(v))]:+6.2f}"

def experiment(n, x0, noise, rounds=4000):
    x = XS * (n // 5)
    xbar = sum(x) / n
    sxx = sum((xi - xbar) ** 2 for xi in x)
    truth = 10 + 3 * x0                   # true average time at x0
    line_error, new_miss = [], []
    for _ in range(rounds):
        y = [10 + 3 * xi + noise() for xi in x]          # fresh data
        ybar = sum(y) / n
        b = sum((xi - xbar) * (yi - ybar) for xi, yi in zip(x, y)) / sxx
        guess = ybar + b * (x0 - xbar)                   # fitted line at x0
        new = truth + noise()                            # one new delivery
        line_error.append(guess - truth)
        new_miss.append(new - guess)
    print(f"  n={n:4d} x0={x0:2d} | line: {middle95(line_error)} | new: {middle95(new_miss)}")

random.seed(1)
print("BELL NOISE")
for n in (10, 100, 1000):
    for x0 in (5, 13):
        experiment(n, x0, bell)
print("SKEWED NOISE")
for n in (10, 1000):
    experiment(n, 5, skewed)
```

```text
BELL NOISE
  n=  10 x0= 5 | line:  -2.47 to  +2.42 | new:  -8.52 to  +8.23
  n=  10 x0=13 | line:  -7.41 to  +7.28 | new: -11.04 to +10.83
  n= 100 x0= 5 | line:  -0.81 to  +0.75 | new:  -7.82 to  +7.82
  n= 100 x0=13 | line:  -2.39 to  +2.39 | new:  -8.44 to  +8.26
  n=1000 x0= 5 | line:  -0.24 to  +0.25 | new:  -7.89 to  +7.85
  n=1000 x0=13 | line:  -0.74 to  +0.75 | new:  -8.01 to  +7.90
SKEWED NOISE
  n=  10 x0= 5 | line:  -2.05 to  +2.78 | new:  -5.36 to +10.11
  n=1000 x0= 5 | line:  -0.25 to  +0.26 | new:  -3.93 to +10.65
```

Read the **bell** rows and find three patterns:

- The new-delivery spread is always wider than the line's spread.
- The line's spread collapses as $n$ grows. The new-delivery spread stops near ±7.8.
- Both are wider at 13 km than at 5 km. The data are centered at 5 km.

#### Step 3: Representational

```mermaid
flowchart TD
    N["Random noise in the collected deliveries"] --> H["Line height at the center is uncertain"]
    N --> S["Slope is uncertain"]
    D["Distance of x0 from the center of x"] --> T["Slope error gets multiplied by this distance"]
    S --> T
    H --> M["Uncertainty about the AVERAGE at x0"]
    T --> M
    M --> P["Uncertainty about ONE NEW delivery at x0"]
    E["The new delivery's own noise"] --> P
```

Picture a ruler pivoting near the middle of the data. A small tilt barely moves it at the pivot but moves it a lot far away.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" font-family="sans-serif" font-size="12">  
<title>Mean-response band and prediction band (svg_diagram)</title>  
<rect width="640" height="420" fill="`#ffffff`" />  
<polygon points="55,265 75,259 95,252 116,246 136,239 156,232 176,226 196,219 216,211 237,204 257,197 277,189 297,181 317,174 338,166 358,157 378,149 398,141 418,132 438,124 459,115 479,106 499,98 519,89 539,80 559,71 580,61 600,52 620,43 620,177 600,183 580,189 559,194 539,200 519,206 499,212 479,219 459,225 438,231 418,238 398,244 378,251 358,258 338,264 317,271 297,279 277,286 257,293 237,301 216,309 196,316 176,324 156,333 136,341 116,349 95,358 75,366 55,375" fill="`#f4a259`" fill-opacity="0.30" />  
<polygon points="55,290 75,285 95,280 116,274 136,269 156,263 176,257 196,251 216,245 237,238 257,230 277,223 297,215 317,206 338,197 358,188 378,179 398,169 418,160 438,150 459,140 479,131 499,121 519,111 539,101 559,91 580,81 600,71 620,61 620,159 600,164 580,169 559,174 539,179 519,184 499,189 479,194 459,200 438,205 418,210 398,216 378,221 358,227 338,233 317,239 297,245 277,252 257,260 237,267 216,275 196,284 176,293 156,302 136,311 116,321 95,330 75,340 55,350" fill="`#2a6fbb`" fill-opacity="0.40" />  
<line x1="55" y1="320" x2="620" y2="110" stroke="`#14436e`" stroke-width="2" />  
<circle cx="95" cy="315" r="4" fill="`#111111`" />  
<circle cx="95" cy="295" r="4" fill="`#111111`" />  
<circle cx="176" cy="300" r="4" fill="`#111111`" />  
<circle cx="176" cy="250" r="4" fill="`#111111`" />  
<circle cx="257" cy="260" r="4" fill="`#111111`" />  
<circle cx="257" cy="230" r="4" fill="`#111111`" />  
<circle cx="338" cy="240" r="4" fill="`#111111`" />  
<circle cx="338" cy="190" r="4" fill="`#111111`" />  
<circle cx="418" cy="190" r="4" fill="`#111111`" />  
<circle cx="418" cy="180" r="4" fill="`#111111`" />  
<line x1="418" y1="20" x2="418" y2="370" stroke="`#777777`" stroke-dasharray="5 4" />  
<text x="424" y="360" fill="`#555555`">beyond the data</text>  
<line x1="55" y1="370" x2="620" y2="370" stroke="`#333333`" /><line x1="55" y1="20" x2="55" y2="370" stroke="`#333333`" />  
<text x="95" y="388" text-anchor="middle" fill="`#333333`">1</text>  
<text x="176" y="388" text-anchor="middle" fill="`#333333`">3</text>  
<text x="257" y="388" text-anchor="middle" fill="`#333333`">5</text>  
<text x="338" y="388" text-anchor="middle" fill="`#333333`">7</text>  
<text x="418" y="388" text-anchor="middle" fill="`#333333`">9</text>  
<text x="499" y="388" text-anchor="middle" fill="`#333333`">11</text>  
<text x="580" y="388" text-anchor="middle" fill="`#333333`">13</text>  
<text x="48" y="374" text-anchor="end" fill="`#333333`">0</text>  
<text x="48" y="324" text-anchor="end" fill="`#333333`">10</text>  
<text x="48" y="274" text-anchor="end" fill="`#333333`">20</text>  
<text x="48" y="224" text-anchor="end" fill="`#333333`">30</text>  
<text x="48" y="174" text-anchor="end" fill="`#333333`">40</text>  
<text x="48" y="124" text-anchor="end" fill="`#333333`">50</text>  
<text x="48" y="74" text-anchor="end" fill="`#333333`">60</text>  
<text x="48" y="24" text-anchor="end" fill="`#333333`">70</text>  
<text x="338" y="410" text-anchor="middle" fill="`#333333`">distance (km)</text>  
<text x="16" y="195" text-anchor="middle" fill="`#333333`" transform="rotate(-90 16 195)">delivery time (min)</text>  
<rect x="70" y="26" width="14" height="10" fill="`#2a6fbb`" fill-opacity="0.55" /><text x="90" y="35" fill="`#222222`">inner: where the average plausibly is</text>  
<rect x="70" y="44" width="14" height="10" fill="`#f4a259`" fill-opacity="0.55" /><text x="90" y="53" fill="`#222222`">outer: where one new delivery plausibly lands</text>  
</svg>

#### Step 4: Abstract, naming the two intervals

- The **confidence interval for the mean response** is a range for the true *average* $y$ at a chosen $x_0$. Drawn across all $x_0$, it forms the inner band.
- The **prediction interval** is a range for *one new* $y$ at $x_0$. It forms the outer band.
- **Widening away from the center** means both get wider as $x_0$ moves away from $\bar x$, the average of the collected $x$ values.

Here $\hat y_0$ is the line's height at $x_0$, and $t^*$ is the Student's t critical value. $S_{xx} = \sum (x_i-\bar x)^2$ measures how spread out the $x$ values are.

$$
\text{Average: }\quad \hat y_0 \pm t^* s\sqrt{\frac1n + \frac{(x_0-\bar x)^2}{S_{xx}}}
$$

$$
\text{New point: }\quad \hat y_0 \pm t^* s\sqrt{\mathbf{1} + \frac1n + \frac{(x_0-\bar x)^2}{S_{xx}}}
$$

The only difference is the **1**.

#### Worked Example: 9 km

Here $n=10$, $\bar x = 5$, $S_{xx}=80$, $s=4$, and $t^*=2.306$ (8 degrees of freedom).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Best guess | $10 + 3(9) = 37$ | Both intervals share this center |
| 2. Distance penalty | $(9-5)^2/80 = 0.20$ | A slope error matters more 4 km from the center |
| 3. Line uncertainty | $1/10 + 0.20 = 0.30$ | Height error plus tilt error |
| 4. Average half-width | $2.306 \times 4 \times \sqrt{0.30} = 5.05$ | Line uncertainty only |
| 5. New-point half-width | $2.306 \times 4 \times \sqrt{1.30} = 10.52$ | Adds the new delivery's own noise |

- **Average of 9 km deliveries:** 31.95 to 42.05 minutes.
- **One new 9 km delivery:** 26.48 to 47.52 minutes.

#### Faded Example: 3 km

> [!question] Fill the blanks
>
> 1. Best guess = ____
> 2. Distance penalty $= (3-5)^2/80 =$ ____
> 3. Line uncertainty = ____
> 4. Interval for the average = ____ to ____
> 5. Prediction interval = ____ to ____

> [!check]- Answer & Why
>
> 1. $10+9 = 19$.
> 2. $4/80 = 0.05$. The distance is squared, so being left or right of the center costs the same.
> 3. $0.10 + 0.05 = 0.15$.
> 4. $19 \pm 9.224\sqrt{0.15} = 19 \pm 3.57$, so **15.43 to 22.57**.
> 5. $19 \pm 9.224\sqrt{1.15} = 19 \pm 9.89$, so **9.11 to 28.89**. The added 1 dominates.

#### The widening at a glance

| $x_0$ (km) | 5 (center) | 3 or 7 | 1 or 9 | 13 (beyond data) |
| --- | --- | --- | --- | --- |
| Average, ± minutes | 2.92 | 3.57 | 5.05 | 8.75 |
| New delivery, ± minutes | 9.67 | 9.89 | 10.52 | 12.71 |

### First-Principles Mechanism & Misconceptions

#### Why the terms have this shape

Write the line around the center of the data:

$$
\hat y_0 = \bar y + b\,(x_0-\bar x)
$$

Here $b$ is the fitted slope and $\sigma$ is the true noise standard deviation.

1. The height $\bar y$ has variance $\sigma^2/n$, from averaging $n$ noise draws.
2. The slope $b$ has variance $\sigma^2/S_{xx}$. Multiplying it by the distance $(x_0-\bar x)$ multiplies that variance by the distance squared.
3. Centering makes the columns orthogonal, so the errors in height and slope do not move together. Their variances **add**.
4. A new delivery brings fresh noise, independent of the old data. Its variance $\sigma^2$ adds too.

In practice we estimate $\sigma$ with $s$. We use $t^*=2.306$ instead of about 1.96 to pay for that estimate. This is why the 10-delivery formulas are somewhat wider than the simulation, which used the true noise level.

#### Misconception 1: "The confidence band should contain most data points"

**Predict:** with 1,000 deliveries, what share would fall inside the average's interval near 5 km?

**Refute:** its half-width is about 0.25 minutes, while deliveries scatter with a standard deviation of 4. Only about **5%** fall that close. Even with 10 deliveries, the inner band holds just 4 points, while the outer band holds all 10.

**Repair:** the inner band answers "where is the line?" A dot is one delivery, not an average.

#### Misconception 2: "Enough data shrinks prediction intervals to zero"

At 5 km, holding $s=4$:

| $n$ | 10 | 100 | 1,000 | unlimited |
| --- | --- | --- | --- | --- |
| Average, ± | 2.92 | 0.79 | 0.25 | → 0 |
| New delivery, ± | 9.67 | 7.98 | 7.85 | → 7.84 |

**Repair:** data reduce your ignorance about the **line**. They do not stop traffic lights from being random. The floor is $1.96\,\sigma$ for bell-shaped noise. To narrow it you need less unexplained noise, for example by adding a useful predictor such as rain in a multiple regression.

#### Noise shape: the new point depends on it heavily

Look at the **skewed** rows. Here deliveries are never more than 4 minutes early but are sometimes very late.

| At 5 km, $n=1000$ | Lower miss | Upper miss |
| --- | --- | --- |
| Actual middle 95% (simulation) | −3.93 | +10.65 |
| Bell-based formula | −7.85 | +7.85 |

The formula interval still catches about 95% in total, but its misses are all on one side. In a 4,000-round count, 5.5% of new deliveries landed above it and 0.0% below. A customer promised that upper limit faces more late risk than the "2.5% each side" reading suggests.

The average behaves differently. The line is built from many noise draws, so the central limit theorem pulls its error toward a bell shape: −2.05 to +2.78 at $n=10$, but −0.25 to +0.26 at $n=1000$. A single new delivery is **one draw**, so nothing gets averaged.

#### Formula versus resampling

The **residual bootstrap** keeps the fitted line, reshuffles the observed misses *with replacement*, and refits many times. For a new point, it adds one more randomly drawn miss.

```python
import random, math

x = [1, 1, 3, 3, 5, 5, 7, 7, 9, 9]
y = [11, 15, 14, 24, 22, 28, 26, 36, 36, 38]
n = len(x)
xbar = sum(x) / n
sxx = sum((xi - xbar) ** 2 for xi in x)

def fit(ys):
    ybar = sum(ys) / n
    b = sum((xi - xbar) * (yi - ybar) for xi, yi in zip(x, ys)) / sxx
    return ybar - b * xbar, b

a, b = fit(y)
fitted = [a + b * xi for xi in x]
res = [yi - fi for yi, fi in zip(y, fitted)]
scaled = [e * math.sqrt(n / (n - 2)) for e in res]   # undo the shrinkage

def pct(v):
    v = sorted(v)
    return v[int(0.025 * len(v))], v[int(0.975 * len(v))]

random.seed(7)
for x0 in (5, 9, 13):
    means, news = [], []
    for _ in range(20000):
        a2, b2 = fit([f + random.choice(scaled) for f in fitted])
        line = a2 + b2 * x0
        means.append(line)                               # line wobble only
        news.append(line + random.choice(scaled))        # wobble + one new noise
    m, p = pct(means), pct(news)
    print(f"x0={x0:2d}  mean [{m[0]:.1f}, {m[1]:.1f}]   new [{p[0]:.1f}, {p[1]:.1f}]")
```

| $x_0$ | Average: formula | Average: bootstrap | New: formula | New: bootstrap |
| --- | --- | --- | --- | --- |
| 5 | 22.1 to 27.9 | 22.5 to 27.5 | 15.3 to 34.7 | 18.0 to 32.2 |
| 9 | 32.0 to 42.1 | 32.9 to 41.1 | 26.5 to 47.5 | 28.8 to 45.2 |
| 13 | 40.3 to 57.8 | 41.7 to 56.3 | 36.3 to 61.7 | 38.6 to 59.5 |

The bootstrap does not assume a bell shape, but with 10 points it is too narrow here. It has no $t^*$ allowance, and it can never draw a miss larger than those already seen. With much more data it can learn a lopsided shape that the bell formula ignores.

A **permutation test** is a different tool. Shuffling $y$ against $x$ asks whether there is any association. It does not directly give either interval.

#### Two evidence traps

**"The slope's p-value is tiny, so predictions are precise."** The slope is $3 \pm 1.03$, with $t = 6.71$ and $p \approx 0.00015$. Yet one delivery at 5 km is still uncertain by ±9.67 minutes. The p-value addresses "is a zero slope compatible with these data?", not "how close will the next delivery be?"

**"A 95% band means 95% confidence that the whole true line is inside."** The 95% applies to **one chosen $x_0$ at a time**. I repeated the 10-delivery experiment 20,000 times:

| What had to be captured | Share of rounds |
| --- | --- |
| True average at 5 km | 94.9% |
| True averages at 1, 3, 5, 7 **and** 9 km | 88.2% |

This is the family-wise error idea again: more chances to miss mean a higher chance of at least one miss.

#### When these intervals break

| Assumption | If it is false |
| --- | --- |
| The true average follows a straight line | More data narrows the interval around the wrong value |
| Noise draws are independent | The variance addition above is not justified |
| Noise spread is the same at every $x$ | One shared $s$ gives wrong widths in places |
| Noise is bell-shaped | Prediction intervals can be badly placed, even with large $n$ |

At 13 km, the widening reflects slope uncertainty **if the same straight line continues**. It cannot tell you whether it does.

### Contrasting Cases

A study relates truck load to fuel used.

| Question | Right tool | Width with ever more varied data |
| --- | --- | --- |
| A: "Average fuel for all 8-tonne trips?" | Interval for the mean response | Shrinks toward 0 |
| B: "Fuel for tomorrow's 8-tonne trip?" | Prediction interval | Stops at the noise floor |
| Non-example C: "Extra fuel per extra tonne, on average?" | Interval for the slope, not either band | Shrinks toward 0 |
| Non-example D: "Is load associated with fuel at all?" | A test, such as a permutation test | A p-value, not a range for fuel |

A and B use the same $x_0$ and the same best guess. Only the **target** differs.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking, explain (a) which term makes a prediction interval wider, (b) why it survives unlimited data, and (c) why both bands flare at the ends.

> [!check]- Answer & Why  
> (a) The extra **1** under the square root, which stands for the new point's own noise variance. (b) It has no $n$ in it, because old data cannot reveal a future random delay. (c) Slope error is multiplied by the distance from $\bar x$, so its variance grows with that distance squared.

> [!question] 2. Discrimination  
> Name the right interval for each.  
> (a) A manager staffs for the typical duration of 6 km orders.  
> (b) An app promises one customer an arrival window.  
> (c) A report states how many minutes each extra km adds.

> [!check]- Answer & Why  
> (a) **Mean response:** the target is a long-run average.  
> (b) **Prediction:** the target is one outcome, so its own noise counts.  
> (c) **Slope interval:** the target is a rate of change, not a height on the line.

> [!question] 3. Novel transfer  
> Using the 10-delivery fit, give a 95% interval for the **average of the next 4 deliveries** at 5 km. Assume independent bell-shaped noise. Which part of the formula changes?

> [!check]- Answer & Why  
> The new noise is averaged over 4 deliveries, so **1 becomes 1/4**:
>
> $$
> 25 \pm 2.306(4)\sqrt{\tfrac14 + \tfrac1{10}} = 25 \pm 5.46
> $$
>
> That is **19.54 to 30.46**. It sits between ±2.92 (the long-run average) and ±9.67 (one delivery), because averaging cancels some noise but not all.

> [!question] 4. Where "more data" fails  
> You add 1,000 deliveries, **all at 5 km**. Assume $\bar x=5$, $s=4$, and $t^*\approx1.962$. What happens to the interval for the average at 5 km and at 13 km?

> [!check]- Answer & Why  
> At 5 km: $1.962(4)\sqrt{1/1010} \approx$ **±0.25**, a large gain.  
> At 13 km: $S_{xx}$ is still 80, so $1.962(4)\sqrt{1/1010 + 64/80} \approx$ **±7.02**, down from ±8.75 but still wide.  
> Repeating one distance teaches the height there and nothing new about the tilt. Shrinking everywhere needs both $n$ and the spread of $x$ to grow.

> [!question] 5. Spiral link to ch02.it03 and ch07.it04  
> (a) What does "95%" mean for a prediction interval, thinking of the coverage experiment?  
> (b) This fit has $R^2 = 0.849$. Does that guarantee a narrow delivery window?

> [!check]- Answer & Why  
> (a) Repeat the whole process many times: collect data, build the interval, observe one new delivery. About 95% of rounds capture it, if the assumptions hold. It does not promise that exactly 95% of future deliveries fall inside this one fitted interval.  
> (b) **No.** $R^2$ is the share of variation the line accounts for. The window's width is in minutes and depends on $s$ and the distance penalty. An $R^2$ of 0.849 sits beside a window of about 19 minutes at 5 km.

### Retention Anchors

**Primitives**

- Mean-response interval: where is the **average** at $x_0$?
- Prediction interval: where will **one new** outcome at $x_0$ land?
- Both are centered on $\hat y_0$; the prediction interval adds **1** under the root.

**Causal edges**

- More data with enough spread in $x$ → line pinned down → mean-response interval shrinks.
- New point's own noise → a floor under the prediction interval.
- Farther from $\bar x$ → slope error magnified → both bands widen.
- One draw, no averaging → prediction interval depends on the noise shape.

**Refuted**

- ✗ The inner band should hold most points.
- ✗ Enough data makes predictions exact.
- ✗ A tiny slope p-value means precise predictions.
- ✗ A 95% band gives 95% confidence for all $x$ at once.

**Next:** ch08.it05, Residual Diagnostics: using the misses to check whether these assumptions are believable.
