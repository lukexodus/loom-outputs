## How Much Would the Slope Wobble?

### Advance Organizer

**Where you are.** You can fit a straight line to data by least squares. That gives you **one** slope. This unit asks how different that slope could have been if the same experiment had been run again.

**What you need from before:**

- **Least squares as projection:** the fitted line makes the sum of squared residuals (vertical misses) as small as possible, and after *centering* $x$ (subtracting its mean from every value) the slope comes from a single projection.
- **Sampling distribution by brute force:** repeat a random process many times, compute the same number each time, and histogram the results.
- **Central limit theorem:** a sum of many independent random draws tends toward a bell shape, though slowly if the draws are strongly skewed, and not at all for some very heavy-tailed ones.

**The scene.** You hang weights on a spring and measure its length with a rough ruler. Suppose you secretly know the truth:

$$
\text{true length (cm)} = 10 + 2 \times \text{weight (kg)}
$$

Each ruler reading misses the true length by a random amount called **noise**.

> [!question] Entry Prediction  
> You take 10 readings, two at each of 3, 4, 5, 6 and 7 kg. Typical noise is about 1 cm.
>
> 1. Will your fitted slope be exactly 2?
> 2. For each change, will slopes from repeated experiments be more tightly or more loosely packed?
>    - A: four times as many readings at the same weights
>    - B: a ruler with half the noise
>    - C: weights spread from 1 to 9 kg
>    - D: weights squeezed between 4.5 and 5.5 kg
>
> Write your answers down before reading on.

> [!check]- Answer & Why
>
> 1. Almost never exactly 2. The noise is different every time, so the fitted line is too.
> 2. A, B and C are each **tighter**, with about half the spread. D is **looser**, with about four times the spread.
>
> D surprises many people. The rest of the unit shows why it happens.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One experiment, by hand

To keep the arithmetic short, take one reading each at 3, 4, 5, 6 and 7 kg. Suppose the noise turns out to be $-1,\ +0.5,\ -0.5,\ 0,\ +1$ cm.

**Worked example**

| Step | Calculation | Why |
| --- | --- | --- |
| True lengths | 16, 18, 20, 22, 24 | Apply $10 + 2x$ |
| Readings $y$ = truth + noise | 15, 18.5, 19.5, 22, 25 | This is all a real experimenter sees |
| Centered weights $c = x - 5$ | −2, −1, 0, 1, 2 | Measures each weight from the middle |
| $c \cdot y$ (multiply in pairs, add) | −30 − 18.5 + 0 + 22 + 50 = 23.5 | How strongly $y$ rises along with $c$ |
| $c \cdot c$ | 4 + 1 + 0 + 1 + 4 = 10 | How spread out the weights are |
| Fitted slope $b_1 = \dfrac{c \cdot y}{c \cdot c}$ | 23.5 / 10 = **2.35** | Projection of $y$ onto $c$ |
| Fitted intercept $b_0 = \bar y - b_1 \bar x$ | 20 − 2.35 × 5 = **8.25** | The line passes through the point of means |

Your fitted line is $8.25 + 2.35x$. The truth is $10 + 2x$.

Now repeat with the **same spring and same weights**, but new noise: $+1,\ 0,\ +0.5,\ -0.5,\ -1$. The readings are 17, 18, 20.5, 21.5, 23. Then $c\cdot y = 15.5$, so the slope is **1.55**.

Nothing about the spring changed, yet the slope moved from 2.35 to 1.55.

**Faded example**

> [!question] Fill the blanks  
> Weights are 2, 4, 6 kg and the noise is $+0.5,\ -1,\ +1.5$.
>
> 1. Readings $y$ = ___
> 2. Centered weights $c$ = ___
> 3. Slope $= c\cdot y \,/\, c\cdot c$ = ___
> 4. Now use weights 0, 4, 8 kg with the **same noise**. Slope = ___. What happened to the miss from 2?

> [!check]- Answer & Why
>
> 1. 14.5, 17, 23.5
> 2. −2, 0, 2
> 3. $(-29 + 0 + 47)/8 = 18/8 = 2.25$. The miss is 0.25.
> 4. Readings are 10.5, 17, 27.5 and $c = -4, 0, 4$. The slope is $68/32 = 2.125$. The miss is 0.125.
>
> Doubling the width of the weights **halved** the miss, with exactly the same ruler errors.

#### Step 2: Representational. Thousands of experiments

Here is the whole process as a picture.

```mermaid
flowchart LR
    T["True line: 10 + 2x (fixed)"] --> Y["Readings y"]
    X["Chosen weights x (fixed)"] --> Y
    E["Fresh random noise (changes every run)"] --> Y
    Y --> F["Least-squares fit"]
    F --> B["One fitted slope b1"]
    B -->|"repeat 10,000 times"| H["Histogram of slopes"]
```

The script below does this for five designs. You only need to run it and read it. `zip` pairs two lists item by item, `** 2` squares, `** 0.5` takes a square root, and `random.gauss(0, sigma)` draws noise from a normal curve with mean 0 and standard deviation (SD) `sigma`.

```python
import random

TRUE_B0, TRUE_B1 = 10, 2          # true line: length = 10 + 2 * weight

def fit_slope(x, y):
    xbar = sum(x) / len(x)
    ybar = sum(y) / len(y)
    top = sum((xi - xbar) * (yi - ybar) for xi, yi in zip(x, y))
    bottom = sum((xi - xbar) ** 2 for xi in x)
    return top / bottom

def simulate(x, sigma, trials=10000):
    slopes = []
    for _ in range(trials):
        y = [TRUE_B0 + TRUE_B1 * xi + random.gauss(0, sigma) for xi in x]
        slopes.append(fit_slope(x, y))
    mean = sum(slopes) / trials
    sd = (sum((b - mean) ** 2 for b in slopes) / trials) ** 0.5
    return slopes, mean, sd

designs = [
    ("baseline",    [3, 4, 5, 6, 7] * 2,              1.0),
    ("4x points",   [3, 4, 5, 6, 7] * 8,              1.0),
    ("half noise",  [3, 4, 5, 6, 7] * 2,              0.5),
    ("2x wider x",  [1, 3, 5, 7, 9] * 2,              1.0),
    ("bunched x",   [4.5, 4.75, 5, 5.25, 5.5] * 2,    1.0),
]

random.seed(1)
results = {}
print("design       mean   SD")
for name, x, sigma in designs:
    slopes, mean, sd = simulate(x, sigma)
    results[name] = slopes
    print(f"{name:11s}  {mean:.2f}  {sd:.3f}")

for name in ["bunched x", "baseline", "2x wider x"]:
    print(f"\n{name}")
    for k in range(9):                      # bins 0.5 wide, centred 0, 0.5, ... 4
        centre = k * 0.5
        low  = -999 if k == 0 else centre - 0.25
        high =  999 if k == 8 else centre + 0.25
        share = sum(low <= b < high for b in results[name]) / len(results[name])
        print(f"{centre:3.1f} {'#' * round(share * 50)}")
```

The printed summary:

```text
design       mean   SD
baseline     2.00  0.222
4x points    2.00  0.111
half noise   2.00  0.111
2x wider x   2.00  0.112
bunched x    2.00  0.902
```

The printed histograms (each `#` is about 2% of runs; the end bins also collect everything beyond them):

```text
bunched x          baseline                                    2x wider x
0.0 #              0.0                                         0.0
0.5 ###            0.5                                         0.5
1.0 ######         1.0                                         1.0
1.5 #########      1.5 ######                                  1.5 #
2.0 ###########    2.0 #####################################   2.0 #################################################
2.5 ##########     2.5 ######                                  2.5 #
3.0 ######         3.0                                         3.0
3.5 ###            3.5                                         3.5
4.0 #              4.0                                         4.0
```

(The three histograms are placed side by side here; the script prints them one under another.)

Every design centers on 2. They differ in **how far a single experiment tends to land from 2**.

#### Step 3: Abstract. The rule

The **signal-plus-noise model** says each observation is a fixed line plus a random miss:

$$
y_i = \underbrace{\beta_0 + \beta_1 x_i}_{\text{signal}} + \underbrace{e_i}_{\text{noise}}
$$

- $\beta_0, \beta_1$ ("beta-zero, beta-one") are the **true** intercept and slope. They are parameters.
- $b_0, b_1$ are the **fitted** ones. They are statistics.
- $e_i$ is the noise on reading $i$, with mean 0 and SD $\sigma$ ("sigma").

The **sampling distribution of the slope** is the distribution of $b_1$ over repeated experiments with the same true line, the same $x$ values and fresh noise. The histograms above approximate it.

---

### First-Principles Mechanism & Misconceptions

#### Why the slope wobbles

Start from $b_1 = \dfrac{c\cdot y}{c\cdot c}$ and write $y$ as intercept + slope + noise:

$$
b_1 = \frac{c\cdot(\beta_0\mathbf{1} + \beta_1 x + e)}{c\cdot c} = \beta_1 + \frac{c\cdot e}{c\cdot c}
$$

Here $\mathbf{1}$ is a list of ones. Two facts do the work:

- $c\cdot\mathbf{1} = 0$, because centered values add to zero. So the intercept drops out.
- $c\cdot x = c\cdot c$, so the middle term is exactly $\beta_1$.

**Fitted slope = true slope + the part of the noise that happens to look like a tilt.** In the first worked trial, $c\cdot e = 3.5$ and $3.5/10 = 0.35$, which gives $2 + 0.35 = 2.35$.

This also explains the center and the shape:

- **Center:** noise averages 0, so the extra term averages 0. The slope is **unbiased**.
- **Shape:** the extra term is a weighted sum of noise draws. With normal noise it is exactly bell-shaped. With other noise, the central limit theorem often makes it roughly bell-shaped when there are enough points.

#### The three drivers of slope precision

"Precision" here means how tightly the fitted slopes cluster.

| Change | Top, $c\cdot e$ (typical size) | Bottom, $c\cdot c$ | Spread of slopes |
| --- | --- | --- | --- |
| Half the noise SD | ×½ | same | ×½ |
| $x$ values twice as wide | ×2 | ×4 | ×½ |
| 4× the points, same mix of $x$ | ×2 | ×4 | ×½ |

The last row is your old $1/\sqrt{n}$ rule. Variances add for independent draws, so the noisy sum on top grows only like $\sqrt{n}$ while the bottom grows like $n$. Their ratio shrinks like $1/\sqrt{n}$.

#### Misconception 1: "The fitted line is the true line"

- **Predict:** someone who believes this expects two runs on the same spring to give the same line.
- **Refute:** your two hand trials gave slopes of 2.35 and 1.55. The truth was 2 both times.
- **Repair:** a fitted line is **one draw** from the collection of lines this true line could produce. Report it as an estimate, not as the law of the spring.

#### Misconception 2: "Bunching $x$ values together makes the slope more precise"

- **Predict:** tidy, similar weights should give a steadier slope.
- **Refute:** the spread went from 0.222 (weights 3 to 7) to 0.902 (weights 4.5 to 5.5), with the same ruler and the same number of readings.
- **Repair:** a slope is a change in $y$ **per change in $x$**. If $x$ barely changes, a small ruler error gets divided by a small distance and becomes a large tilt.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 290" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Same ruler error, different slope uncertainty (svg_diagram)</title>  
<text x="150" y="282" text-anchor="middle" fill="currentColor">Bunched x: line can tilt a lot</text>  
<text x="450" y="282" text-anchor="middle" fill="currentColor">Wide x: line is pinned down</text>  
<line x1="300" y1="10" x2="300" y2="260" stroke="`#888888`" stroke-width="1" />  
<line x1="35" y1="170.25" x2="265" y2="89.75" stroke="currentColor" stroke-width="2" />  
<line x1="35" y1="243.85" x2="265" y2="16.15" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="35" y1="96.65" x2="265" y2="163.35" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="125" y1="122.75" x2="125" y2="154.75" stroke="`#3b82c4`" stroke-width="5" />  
<line x1="175" y1="105.25" x2="175" y2="137.25" stroke="`#3b82c4`" stroke-width="5" />  
<line x1="335" y1="170.25" x2="565" y2="89.75" stroke="currentColor" stroke-width="2" />  
<line x1="335" y1="188.65" x2="565" y2="71.35" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="335" y1="151.85" x2="565" y2="108.15" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="350" y1="149" x2="350" y2="181" stroke="`#3b82c4`" stroke-width="5" />  
<line x1="550" y1="79" x2="550" y2="111" stroke="`#3b82c4`" stroke-width="5" />  
</svg>

*(svg_diagram)* Blue bars show the same ruler error at two weights. Solid is the true line. Dashed lines are the steepest and flattest lines that still pass through both bars.

#### A luck trap: a steep slope is not automatically evidence

Suppose the true slope were **0** (the weight does nothing), measured with the bunched design. The noise is the same, so the slopes still have a spread of about 0.9, now centered on 0.

- A fitted slope of size 1.5 or more, up or down, then happens in about **9 of 100** experiments by luck alone. That 9% is a two-sided p-value computed assuming this model. It is **not** the chance that the true slope is 0.
- Now try 20 unrelated quantities, each with true slope 0, the same design and independent noise. The chance that **at least one** reaches 1.5 is $1 - 0.91^{20}$, about **85%**.

Reporting only the steepest of the 20 would be selective reporting, and its size would exaggerate the truth (the winner's curse).

#### Boundary conditions: when this picture holds

The simulation describes your data only as far as its assumptions do:

| Assumption | If it fails |
| --- | --- |
| The true relation is a straight line over your $x$ range | An overloaded spring bends. Widening $x$ then measures a different thing |
| Noise averages 0 at every $x$ | A ruler reading 0.3 cm extra per kg centers slopes on 2.3, not 2. More data only tightens them around the wrong value |
| Noise SD is the same at every $x$ | The simulated spread may be too small or too large |
| Noise draws are independent | The "more points" gain may be much smaller, because the effective sample size is lower |

Two more cautions:

- **"More points" depends on where they go.** A reading taken exactly at the mean weight has $c = 0$. In this model, adding such readings does not tighten the slope at all.
- **Precision is not the only goal.** Putting every weight at the two ends gives a tight slope but no middle readings to show whether the relation bends.

#### Where this simulation sits

| Method | What it starts from | What it tells you |
| --- | --- | --- |
| This unit's simulation | A true line and noise model **you choose** | How slopes would wobble if the world were like that |
| Bootstrap (met earlier) | **One real dataset**, resampled with replacement | An estimate of wobble when the truth is unknown |

With real data you do not know $\beta_1$ or $\sigma$. The simulation is therefore most directly a **design tool**: it compares plans before you collect anything.

---

### Contrasting Cases

|  | Case 1: spring lab | Case 2: commute times | Non-example: refit one dataset |
| --- | --- | --- | --- |
| $x$ | Weights you choose | Distances you happen to record | One fixed list |
| $y$ | Length | Travel time | One fixed list |
| What changes between repeats | Ruler noise | Traffic and waiting noise | **Nothing** |
| Slopes over 1,000 repeats | A spread | A spread, wide if distances are similar and traffic is erratic | 1,000 identical values |
| Is it a sampling distribution of the slope? | Yes, under the model | Yes, if a line plus independent noise is a fair model | **No** |

Refitting the same numbers checks that your code is consistent. It says nothing about wobble, because no new noise ever enters.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain, using "true slope" and "noise", why a fitted slope differs from the true one, and why doubling the noise doubles that difference.

> [!check]- Answer & Why  
> $b_1 = \beta_1 + (c\cdot e)/(c\cdot c)$. The second term is the part of the noise that looks like a tilt. If every noise value doubles while $x$ stays put, $c\cdot e$ doubles and $c\cdot c$ does not change, so the miss doubles.
>
> A good answer also says that noise averages zero, so the misses cancel over many experiments, though not within any one of them.

> [!question] 2. Discrimination  
> Start with the 10-reading baseline (two each at 3 to 7 kg). Which of these tightens the slope, and which tightens it most?
>
> - (a) Add 30 readings, all at 5 kg
> - (b) Run the fitting code on the same data 30 times
> - (c) Add 10 readings, five at 3 kg and five at 7 kg

> [!check]- Answer & Why  
> Only **(c)**.
>
> - (a) Each new reading sits at the mean weight, so $c = 0$ and $c\cdot c$ stays at 20.
> - (b) No new information and no new noise.
> - (c) Each new reading has $c = \pm 2$, so $c\cdot c$ rises from 20 to $20 + 10 \times 4 = 60$. The spread falls.
>
> Counting readings is not enough. You have to ask **where** they are.

> [!question] 3. Novel transfer  
> A courier company studies delivery time against distance using 20 trips between 4 and 6 km. A simulation under its assumed model gives a slope spread of 0.8 minutes per km.
>
> 1. What spread would you expect with 80 trips and the same mix of distances?
> 2. With 20 trips, distances twice as widely spread (3 to 7 km)?
> 3. With both changes?
> 4. A manager says, "Our fit gave 3.1, so each km adds exactly 3.1 minutes." Reply in two sentences.
> 5. Name one thing to check before trusting the gain from question 2.

> [!check]- Answer & Why
>
> 1. About **0.4**: four times the points halves the spread.
> 2. About **0.4**: twice the width halves it.
> 3. About **0.2**: the two halvings multiply.
> 4. Sample reply: "3.1 is our estimate from one set of trips, and another set would give a different number. If our assumed model is right, a spread of 0.8 means misses of around 1 minute per km would not be unusual."
> 5. That the relation stays straight, with similar noise, from 3 to 7 km. For example, longer trips might use faster roads.

> [!question] 4. Spiral link  
> (a) How is building the slope's histogram the same recipe you used for the sample mean, and what plays the role of "drawing a new sample"?  
> (b) Why does it take 4 times the points, but only 2 times the width, to halve the spread?

> [!check]- Answer & Why  
> (a) The recipe is the same: repeat the random process, compute the statistic, histogram it. Here a new sample means **new noise added to the same line at the same $x$ values**, and the statistic is $b_1$ instead of the mean.
>
> (b) Extra points add independent noise along with extra information. The top grows like $\sqrt{n}$ and the bottom like $n$, leaving $1/\sqrt{n}$. Widening $x$ scales every $c$ directly: the top doubles and the bottom quadruples, leaving $1/2$. The noise on each reading is no bigger, but it is spread over a longer run.

---

### Retention Anchors

**Primitives**

- Signal plus noise: $y = \beta_0 + \beta_1 x + e$
- $\beta_1$ is fixed and usually unknown; $b_1$ changes from experiment to experiment
- Slope sampling distribution: same line, same $x$, fresh noise, refit, histogram

**Causal edges**

- Fresh noise → different $b_1$
- Less noise → tighter slopes
- Wider $x$ → tighter slopes, as long as the model still holds there
- More points at the same mix of $x$ → tighter slopes, like $1/\sqrt{n}$
- Wrong model → a tight spread can sit around the wrong value

**Refuted**

- ✗ "The fitted line is the true line." It is one estimate.
- ✗ "Bunched $x$ gives a steadier slope." It gives a wobblier one.
- ✗ "A steep slope proves a relationship." Luck can produce one, especially after many tries.
