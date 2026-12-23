## Random Variables and Distributions

### Advance Organizer

The last unit gave you outcomes, events and probabilities. This unit attaches **numbers** to outcomes, so you can compute with chance and draw it.

Machine learning is full of numbers that vary: whether an email is spam, which category a message belongs to, how long a wait lasts, how far off a sensor reading is. For each, you need to say which values are possible and how likely they are.

```mermaid
flowchart LR
    S["Story: something uncertain happens"] --> X["Random variable: outcome becomes a number"]
    X --> D["Distribution: how probability is spread over the numbers"]
    D --> G["Draw values with a seeded generator"]
    D --> P["Predict the histogram"]
    G --> C{"Do counts match the prediction?"}
    P --> C
```

A **histogram** is a bar chart that splits the number line into slots, called **bins**, and counts how many values land in each.

Three refreshers:

- **Exponentials and logs:** $\ln$ undoes $e^{(\cdot)}$, and $\ln(ab) = \ln a + \ln b$ for positive $a, b$.
- **NumPy shapes:** `rng.random(1000)` is a 1-D array of 1000 numbers, and a comparison such as `x < 0.2` produces 1000 True/False values.
- **Probability:** $P(A \mid B) = P(A \text{ and } B) / P(B)$, and for independent events $P(A \text{ and } B) = P(A)P(B)$.

> [!question] Entry Prediction  
> A shuttle arrives at a moment spread perfectly evenly over the next half hour (0 to 0.5 hours). Commit to three answers.
>
> 1. What is the chance it arrives between 0.1 and 0.2 hours?
> 2. What is the chance it arrives at *exactly* 0.25000… hours, with infinitely many zeros?
> 3. You draw a flat line over 0 to 0.5 so that the area under it is 1. How high is the line?

> [!check]- Answer & Why
>
> 1. **0.2.** The window is 0.1 of the 0.5 hours available, which is one fifth.
> 2. **0.** An exact instant is a window of width zero.
> 3. **2.** Width × height must equal 1, and $0.5 \times 2 = 1$.
>
> A height of 2 cannot be a probability, because probabilities never exceed 1. This unit explains what the height is.

### Intuition to Formalism (Concreteness Fading)

#### 1. Random variable: a rule that turns outcomes into numbers

Toss two fair coins. The sample space is {HH, HT, TH, TT}, each with probability $1/4$. Let $X$ be the number of heads.

| Outcome | HH | HT | TH | TT |
| --- | --- | --- | --- | --- |
| Probability | 1/4 | 1/4 | 1/4 | 1/4 |
| Value of $X$ | 2 | 1 | 1 | 0 |

The statement $X = 1$ is just the event {HT, TH}, so $P(X=1) = 1/2$.

**Rule:** a **random variable** is a function that gives each outcome a number. Capital $X$ is the rule. Lowercase $x$ is one particular value it might take.

A **distribution** says how the total probability of 1 is spread over those values. There are two pictures to learn.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" role="img" style="max-width:100%;height:auto">  
<title>Sum of bars versus area under a curve (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="265" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="30" y="22" font-weight="bold">Separate values: add bar heights</text>  
<line x1="40" y1="200" x2="280" y2="200" stroke="`#111111`" />  
<rect x="60" y="135" width="50" height="65" fill="`#cccccc`" />  
<rect x="135" y="70" width="50" height="130" fill="`#3b78c2`" />  
<rect x="210" y="135" width="50" height="65" fill="`#3b78c2`" />  
<text x="72" y="128">0.25</text><text x="149" y="63">0.50</text><text x="222" y="128">0.25</text>  
<text x="81" y="218">0</text><text x="156" y="218">1</text><text x="231" y="218">2</text>  
<text x="60" y="245">P(X ≥ 1) = 0.50 + 0.25 = 0.75</text>  
<text x="350" y="22" font-weight="bold">Continuum: measure area (svg_diagram)</text>  
<line x1="360" y1="200" x2="610" y2="200" stroke="`#111111`" />  
<rect x="360" y="70" width="200" height="130" fill="`#eeeeee`" stroke="`#111111`" />  
<rect x="400" y="70" width="40" height="130" fill="`#3b78c2`" />  
<text x="362" y="62">height 2 per hour</text>  
<text x="356" y="218">0</text><text x="390" y="218">0.1</text><text x="430" y="218">0.2</text><text x="550" y="218">0.5</text>  
<text x="360" y="245">P(0.1 ≤ T ≤ 0.2) = 0.1 × 2 = 0.2</text>  
</g>  
</svg>

#### 2. Separate values: Bernoulli and categorical

A variable is **discrete** when its possible values can be listed one by one. Its distribution is a set of bars, one per value, with heights adding to 1.

**Bernoulli** is the story of one yes/no trial. An email is spam ($X=1$) with probability $p$, or not ($X=0$) with probability $1-p$. The number $p$ is a **parameter**: a setting that picks out which member of the family you mean. One line covers both bars:

$$
P(X=x) = p^{x}(1-p)^{1-x}, \qquad x \in \{0,1\}
$$

Check it: $x=1$ gives $p^1(1-p)^0 = p$, and $x=0$ gives $1-p$. For $0<p<1$, taking logs turns the product into a sum, a form you will meet again:

$$
\ln P(X=x) = x\ln p + (1-x)\ln(1-p)
$$

**Categorical** is the story of one pick from $K$ labels. A support message is billing (0), technical (1) or other (2), with probabilities $0.5, 0.3, 0.2$. The codes are only names, so "2" is not twice "1". For any group of labels, add their bars: $P(\text{technical or other}) = 0.3 + 0.2 = 0.5$.

**Worked example: predict, then draw.**

1. **Choose the story.** One label per message, from three, so categorical.
2. **Predict.** In 1000 draws, expect counts near $1000 \times$ bar height: about 500, 300, 200.
3. **Draw and count.** A seed makes the run repeatable.

```python
import numpy as np

rng = np.random.default_rng(0)
p = np.array([0.5, 0.3, 0.2])
x = rng.choice(3, size=1000, p=p)    # 1000 separate draws of a label
counts = np.bincount(x, minlength=3) # how many 0s, 1s, 2s
print(counts)                        # [473 315 212]
assert counts.sum() == x.size
```

4. **Compare.** The counts are near the prediction but not equal to it. Chance wobbles. (Exact counts may differ across NumPy versions.)

#### 3. A continuum of values: density

A variable is **continuous**, in the sense used here, when it can fall anywhere in a range and probability is described by a curve. For the shuttle time $T$, ask about windows starting at 0.25 and shrink them:

| Window width $h$ | $P(0.25 \le T \le 0.25+h)$ | Probability ÷ width |
| --- | --- | --- |
| 0.1 | 0.2 | 2 |
| 0.01 | 0.02 | 2 |
| 0.001 | 0.002 | 2 |

The probability heads to 0, but probability **per unit width** stays at 2. That limit of a quotient, the same move you used for derivatives, is the **density**:

$$
f(x) = \lim_{h \to 0} \frac{P(x \le X \le x+h)}{h}
$$

To get a probability back, cut the range into thin bars of width $\Delta x$. Each holds about $f(x_i)\,\Delta x$. Add them:

$$
P(a \le X \le b) \approx \sum_i f(x_i)\,\Delta x
$$

As the bars get thinner, this sum becomes the **area under the curve**, written $\int_a^b f(x)\,dx$. Read $\int$ as a sum of infinitely thin bars.

**Rule:** a density is never negative, and its total area is 1.

#### 4. Two named densities

**Uniform** on $[a,b]$: every window of the same width inside the range is equally likely. The curve is flat at $f(x) = \frac{1}{b-a}$ inside and 0 outside.

> [!question] Faded Example: you finish it  
> $X$ is uniform on $[2, 6]$.  
> **Step 1 (done):** total area is 1 and the width is 4, so the height is $0.25$.  
> **Step 2:** find $P(3 \le X \le 4.5)$.  
> **Step 3:** predict how many of 2000 draws land in that window.  
> **Step 4:** fill the blank.
>
> 
>
```python
rng = np.random.default_rng(4)
x = rng.uniform(2, 6, size=2000)
inside = np.count_nonzero(________)
print(inside)
```

> [!check]- Answer & Why  
> **Step 2:** width × height $= 1.5 \times 0.25 = 0.375$. Area of a rectangle is the whole calculation.  
> **Step 3:** $2000 \times 0.375 = 750$. Expect something near it, not exactly it.  
> **Step 4:** `(x >= 3) & (x <= 4.5)`. Each comparison gives True/False per draw, and `&` keeps the draws passing both.

**Gaussian** (also called normal) is a bell-shaped curve with a center $\mu$ and a spread $\sigma > 0$:

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}}\; e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
$$

| Piece | What it does |
| --- | --- |
| $(x-\mu)/\sigma$ | Distance from the center, counted in spreads |
| Squaring it | Makes left and right mirror images |
| $e^{-(\ldots)}$ | Makes the height fall quickly as you move away |
| $1/(\sigma\sqrt{2\pi})$ | Rescales so the total area is 1 (stated here without proof) |

A small $\sigma$ gives a tall, narrow bell, and a large $\sigma$ gives a low, wide one. The area stays 1.

**Worked example: predict a Gaussian histogram.** Suppose a sensor's error is Gaussian with $\mu=0$, $\sigma=1$. The predicted count in a bin is (number of draws) × (area over that bin). Compute areas with thin bars:

```python
import numpy as np

def gauss(x, mu, sigma):
    z = (x - mu) / sigma
    return np.exp(-0.5 * z**2) / (sigma * np.sqrt(2 * np.pi))

def area(a, b, mu=0.0, sigma=1.0, n=1000):
    w = (b - a) / n                      # width of one thin bar
    mids = a + w * (np.arange(n) + 0.5)  # middle of each bar
    return np.sum(gauss(mids, mu, sigma) * w)

rng = np.random.default_rng(1)
draws = rng.normal(loc=0.0, scale=1.0, size=10_000)  # loc = mu, scale = sigma
edges = np.array([-3, -2, -1, 0, 1, 2, 3])
observed, _ = np.histogram(draws, bins=edges)
predicted = [10_000 * area(a, b) for a, b in zip(edges[:-1], edges[1:])]
print(np.round(predicted).astype(int))
print(observed)
assert np.isclose(area(-8, 8), 1.0)
```

| Bin | −3 to −2 | −2 to −1 | −1 to 0 | 0 to 1 | 1 to 2 | 2 to 3 |
| --- | --- | --- | --- | --- | --- | --- |
| Predicted | 214 | 1359 | 3413 | 3413 | 1359 | 214 |
| Observed | 209 | 1376 | 3447 | 3421 | 1318 | 197 |

The two middle bins show that about 68% of the area lies within one spread of the center.

### First-Principles Mechanism & Misconceptions

**Why area?** Non-overlapping windows cannot both happen, so their probabilities add. Area adds the same way: two side-by-side strips have the total of their areas.

**Why does a single point get zero?** It is a strip of width 0. The variable still lands somewhere: "probability 0" for one exact point in a continuum does not mean "impossible".

**Why do histograms look like the curve?** With many separate draws, the fraction in each bin tends to settle near that bin's area.

#### Misconception 1: "A density value is a probability"

> [!question] Predict  
> For the shuttle, $f(0.25) = 2$. Now measure time in **minutes**, uniform on 0 to 30. What is the new height? Did the chance of any real event change?

> [!check]- Answer & Why (Refute, then Repair)  
> The new height is $1/30 \approx 0.033$ per minute.  
> **Refute:** the arrival process is identical, yet the height changed from 2 to 0.033. A probability of a fixed event cannot depend on your choice of units, and it can never equal 2.  
> **Repair:** density is probability **per unit of width**. Only density × width, or area, is a probability. The window "6 to 12 minutes" has area $6 \times 1/30 = 0.2$, the same as "0.1 to 0.2 hours".

#### Misconception 2: "Measured data is Gaussian by default"

> [!question] Predict  
> Here are 10,000 **synthetic** waiting times in minutes, built to be lopsided. Someone describes them as Gaussian with center 2 and spread 2. Which bin gives this away first?
>
> 
>
```python
rng = np.random.default_rng(2)
wait = 10 * rng.random(10_000) ** 3
```

> [!check]- Answer & Why (Refute, then Repair)  
> Using `area(a, b, mu=2.0, sigma=2.0)` from above:
>
| Bin (minutes) | −2 to 0 | 0 to 2 | 2 to 4 | 4 to 6 | 6 to 8 | 8 to 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Gaussian predicts | 1359 | 3413 | 3413 | 1359 | 214 | 13 |
| Data shows | 0 | 5829 | 1488 | 1063 | 872 | 748 |
>
> **Refute:** the Gaussian puts about 16% of its probability below zero, where no waiting time exists. It also demands mirror-image sides, but the data has a pile at 0 to 2 and a long tail to the right.  
> **Repair:** a distribution is an **assumption**. Plot the data, compare predicted with observed counts, and check which values are physically possible. Changing $\mu$ and $\sigma$ moves or stretches a bell but never makes it lopsided.

#### Boundary conditions

| Assumption | Applies when | Breaks when |
| --- | --- | --- |
| Bernoulli | Exactly two results, with a stated $p$ for this trial | There is a third result, or one $p$ is used for trials whose chances differ |
| Categorical | Exactly one label from a fixed list | An item can carry two labels, or a new label appears |
| Uniform | Equal widths in a fixed range are equally likely | Values cluster, or fall outside the range |
| Gaussian | One symmetric peak, with large deviations very rare | Data is lopsided, two-peaked, strictly bounded or prone to extreme values |

Some quantities are a mix of both kinds. Daily rainfall can be exactly 0 with positive probability and otherwise any positive amount, so neither bars alone nor a density alone describes it.

### Contrasting Cases

| Story | Choice | Probability is | Deciding feature |
| --- | --- | --- | --- |
| One login attempt fails or succeeds | Bernoulli | A bar height | Two values |
| One uploaded file is PDF, image or text | Categorical | A sum of bar heights | Several names, no order needed |
| A spinner stops at an angle, no angle favored | Uniform | A rectangle's area | Flat over a fixed range |
| A reading error that behaves symmetrically around 0 | Gaussian, as an assumption to check | Area under a bell | One symmetric peak |
| **Non-example:** waiting times piled near 0 | Not Gaussian | — | Lopsided and never negative |

One more contrast separates **height** from **area**:

| Curve | Tallest value | Total area | A valid density? |
| --- | --- | --- | --- |
| Height 2 on $[0, 0.5]$ | Above 1 | $0.5 \times 2 = 1$ | **Yes** |
| Height 0.5 on $[0, 4]$ | Below 1 | $4 \times 0.5 = 2$ | **No** |

### Exit Check (Unassisted Production)

Answer on paper or in a blank script before opening anything.

> [!question] 1. Mechanism recall  
> Explain why a continuous $X$ can satisfy $P(X = 0.3) = 0$, yet have density greater than 1 at 0.3.

> [!check]- Answer & Why  
> A single point has width 0, so the area above it is 0. Density is probability divided by width, in the limit. That ratio can be large when much probability is packed into a narrow region. Only the total area is capped, at 1.

> [!question] 2. Discrimination  
> Name a suitable distribution, or say why the obvious one fails.  
> (a) Whether a server request times out.  
> (b) The number of heads in two fair tosses.  
> (c) Household water use per day, which is never negative and has a few huge values.

> [!check]- Answer & Why  
> (a) **Bernoulli:** two results.  
> (b) **Categorical** on {0, 1, 2} with probabilities 0.25, 0.5, 0.25. It is not Bernoulli, because there are three values.  
> (c) **Not Gaussian** as stated: a bell is symmetric and allows negative values. None of this unit's four is justified without looking at the data.

> [!question] 3. Novel transfer  
> A variable has density $f(x) = 2x$ on $[0,1]$ and 0 elsewhere.  
> (a) Show it is a valid density.  
> (b) Find $P(0.5 \le X \le 1)$.  
> (c) Predict the counts below and above 0.5 in 4000 draws.  
> (d) From a blank file, write thin-bar code that checks (a) and (b) with `assert`.

> [!check]- Answer & Why  
> (a) It is never negative, and the area is a triangle: $\frac12 \times 1 \times 2 = 1$.  
> (b) The area below 0.5 is $\frac12 \times 0.5 \times 1 = 0.25$, so the rest is **0.75**. Equal widths do not mean equal probability, because the curve is higher on the right.  
> (c) About **1000** and **3000**.  
> (d)
>
> 
>
```python
import numpy as np
n = 1000
w = 1 / n
mids = w * (np.arange(n) + 0.5)
heights = 2 * mids
assert np.isclose(np.sum(heights * w), 1.0)
assert np.isclose(np.sum(heights[mids > 0.5] * w), 0.75)
```
>
> To see (c) happen, `np.sqrt(np.random.default_rng(3).random(4000))` produces draws with this density (taken as given here). In one run it gave 1035 below 0.5 and 2965 at or above.

> [!question] 4. Spiral link: probability, conditioning and independence  
> $A$ and $B$ are independent Bernoulli variables, each with $p = 0.3$. Let $X = A + B$. Find the distribution of $X$, then $P(X = 2 \mid X \ge 1)$.

> [!check]- Answer & Why  
> Independence lets you multiply:  
> $P(X=0) = 0.7 \times 0.7 = 0.49$  
> $P(X=1) = 0.3 \times 0.7 + 0.7 \times 0.3 = 0.42$  
> $P(X=2) = 0.3 \times 0.3 = 0.09$  
> The bars add to 1. Conditioning keeps only the bars with $X \ge 1$ and rescales by their total: $0.09 / (0.42 + 0.09) = 3/17 \approx 0.176$.

### Retention Anchors

**Primitives**

- A random variable turns each outcome into a number.
- Discrete: probability is a bar height, and groups of values add.
- Density: probability is area, and total area is 1.

**Causal edges**

- Story → choice of distribution → predicted histogram → comparison with data.
- Window width → 0 ⇒ probability → 0, while probability ÷ width → density.
- Predicted bin count = number of draws × probability of the bin.

**Refuted**

- ~~A density value is a probability.~~ It is probability per unit width.
- ~~Measured data is Gaussian by default.~~ Every named distribution is an assumption to test.
