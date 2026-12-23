## Scatterplots and Correlation

### Advance Organizer

So far you have mostly described **one** number per individual, using a mean, a spread and a histogram. Now each individual gives you **two** numbers, such as the temperature on a day *and* the iced drinks sold that same day. The new question is whether the two move together.

| You can already | This unit adds | Next unit |
| --- | --- | --- |
| Describe one variable | Picture and measure two together | Fit a line by search |

Three refreshers:

- **Standard deviation** ($s$) is the typical distance of values from their mean, in the original units.
- **Dot product** multiplies two lists entry by entry and adds the results, and a list's **length** is the square root of its dot product with itself.
- **Central limit theorem:** averages of many independent draws with finite variance have an approximately bell-shaped sampling distribution.

> [!question] Entry Prediction  
> Dataset A has points lying exactly on a U-shaped curve, $y = x^2$, at $x = -2,-1,0,1,2$.  
> Dataset B has points lying exactly on an almost flat line, $y = 0.01x$, at the same $x$ values.
>
> The **correlation coefficient** $r$ is a number from $-1$ to $1$ that describes how two variables go together. Which dataset do you think has the larger $r$? Commit before opening.

> [!check]- Answer & Why  
> **B has $r = 1$. A has $r = 0$.** The number $r$ measures only how closely points follow a **straight** line. B is perfectly straight, however flat. A is perfectly predictable, but its falling left half cancels its rising right half.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scene

A café records five days. These are **paired data**: each temperature belongs with one particular sales count.

| Day | Temperature $x$ (°C) | Iced drinks $y$ (cups) |
| --- | --- | --- |
| 1 | 28 | 30 |
| 2 | 28 | 50 |
| 3 | 30 | 30 |
| 4 | 32 | 70 |
| 5 | 32 | 70 |

#### Step 2: Picture it

A **scatterplot** draws one dot per individual (here, per day), placed across by $x$ and up by $y$. The dashed lines mark the two means, 30 °C and 50 cups.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 310" width="100%" style="max-width:520px" role="img">  
<title>Café scatterplot split at the means (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="310" fill="`#ffffff`" />  
<line x1="60" y1="260" x2="430" y2="260" stroke="`#222222`" />  
<line x1="60" y1="20" x2="60" y2="260" stroke="`#222222`" />  
<line x1="240" y1="20" x2="240" y2="260" stroke="`#777777`" stroke-dasharray="5 4" />  
<line x1="60" y1="140" x2="430" y2="140" stroke="`#777777`" stroke-dasharray="5 4" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="300" y="112">product +</text>  
<text x="140" y="180">product +</text>  
<text x="120" y="60">product −</text>  
<text x="315" y="200">product −</text>  
<text x="128" y="224">+40</text>  
<text x="128" y="134">0</text>  
<text x="248" y="224">0</text>  
<text x="370" y="56">+40 each (2 days)</text>  
<text x="112" y="276">28</text>  
<text x="232" y="276">30</text>  
<text x="352" y="276">32</text>  
<text x="36" y="224">30</text>  
<text x="36" y="144">50</text>  
<text x="36" y="64">70</text>  
<text x="200" y="298">temperature (°C)</text>  
<text x="66" y="16">cups (svg_diagram)</text>  
</g>  
<g fill="`#1f5fbf`">  
<circle cx="120" cy="220" r="6" />  
<circle cx="120" cy="140" r="6" />  
<circle cx="240" cy="220" r="6" />  
<circle cx="360" cy="60" r="7" />  
</g>  
</svg>

When you read any scatterplot pattern, ask four questions:

| Feature | Question | Café answer |
| --- | --- | --- |
| Direction | As $x$ rises, does $y$ tend to rise or fall? | Rises |
| Form | Straight, curved or clumped? | Roughly straight |
| Strength | How tightly do dots follow that form? | Fairly tightly, with scatter |
| Unusual points | Does any dot sit far from the rest? | None |

An **association** means that knowing one variable tells you something about the other. The plot shows it; next we put a number on the straight-line part of it.

#### Step 3: Worked example, from dots to one number

**3a. Measure each dot from the centre.** Take each value's deviation (value minus mean), written $dx$ and $dy$.

**3b. Multiply the two deviations.** *Why?* The product's sign says whether the day agrees with "both go up together."

- Both above average: $(+)(+)$ is positive.
- Both below average: $(-)(-)$ is also positive.
- One above and one below: the product is negative.

| Day | $dx$ | $dy$ | $dx \cdot dy$ |
| --- | --- | --- | --- |
| 1 | $-2$ | $-20$ | $40$ |
| 2 | $-2$ | $0$ | $0$ |
| 3 | $0$ | $-20$ | $0$ |
| 4 | $2$ | $20$ | $40$ |
| 5 | $2$ | $20$ | $40$ |
| **Sum** | 0 | 0 | **120** |

**3c. Average the products.** This average is the **covariance**. We divide by $n-1$, matching Bessel's correction for sample variance:

$$
\text{cov}(x,y)=\frac{120}{5-1}=30 \text{ (°C × cups)}
$$

It is positive, so the two tend to move in the same direction. But is 30 large? You cannot tell, because its size depends on the units. In Fahrenheit the same days give a covariance of 54.

**3d. Remove the units.** *Why?* Dividing each deviation by its standard deviation gives a **z-score**, which counts "how many standard deviations from the mean." A z-score has no units.

$$
s_x=\sqrt{\tfrac{16}{4}}=2 \text{ °C}, \qquad s_y=\sqrt{\tfrac{1600}{4}}=20 \text{ cups}
$$

| Day | $z_x = dx/2$ | $z_y = dy/20$ | $z_x z_y$ |
| --- | --- | --- | --- |
| 1 | $-1$ | $-1$ | $1$ |
| 2 | $-1$ | $0$ | $0$ |
| 3 | $0$ | $-1$ | $0$ |
| 4 | $1$ | $1$ | $1$ |
| 5 | $1$ | $1$ | $1$ |

$$
r=\frac{1+0+0+1+1}{4}=0.75
$$

**Check by the other route:** $r = \dfrac{\text{cov}}{s_x s_y} = \dfrac{30}{2 \times 20} = 0.75$. In Fahrenheit, $\dfrac{54}{3.6 \times 20} = 0.75$. The units changed and $r$ did not.

#### Step 4: Faded example

> [!question] Your turn: finish the calculation  
> Five learners report practice hours $x$ and typing errors $y$.
>
| $x$ | $y$ | $dx$ | $dy$ |
| --- | --- | --- | --- |
| 3 | 13 | $-2$ | $3$ |
| 3 | 10 | $-2$ | $0$ |
| 5 | 7 | $0$ | $-3$ |
| 7 | 7 | $2$ | $-3$ |
| 7 | 13 | $2$ | $3$ |
>
> You are given $s_x = 2$ and $s_y = 3$. Find the five z-score products, then $r$. Which learner disagrees with the overall direction?

> [!check]- Answer & Why  
> $z_x = (-1,-1,0,1,1)$ and $z_y = (1,0,-1,-1,1)$.
>
> Products: $(-1, 0, 0, -1, 1)$, with sum $-1$. So $r = -1/4 = -0.25$.
>
> The sign is negative, so more practice tends to go with fewer errors, but only weakly in a straight-line sense. The last learner (7 hours, 13 errors) has a **positive** product: above average on both, pulling against the negative direction.

#### Step 5: The abstract rule

For $n$ pairs $(x_i, y_i)$:

$$
\text{cov}(x,y)=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)(y_i-\bar y)
$$

$$
r=\frac{\text{cov}(x,y)}{s_x s_y}=\frac{1}{n-1}\sum_{i=1}^{n} z_{x,i}\,z_{y,i}
$$

Read it as: **$r$ is the (nearly) average product of z-scores.** Use the same divisor in $s_x$, $s_y$ and the covariance. Using $n$ in all three gives the same $r$, but mixing $n$ and $n-1$ gives a wrong one.

The sample value $r$ is a **statistic**. The matching population **parameter** is written $\rho$ ("rho"):

$$
\rho=\frac{E[(X-\mu_X)(Y-\mu_Y)]}{\sigma_X\,\sigma_Y}
$$

#### Sketching a cloud from $r$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 195" width="100%" role="img">  
<title>Point clouds with r equal to 0, 0.6, 0.95 and minus 0.8 (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="195" fill="`#ffffff`" />  
<g fill="none" stroke="`#999999`">  
<rect x="5" y="15" width="150" height="150" />  
<rect x="165" y="15" width="150" height="150" />  
<rect x="325" y="15" width="150" height="150" />  
<rect x="485" y="15" width="150" height="150" />  
</g>  
<g fill="`#1f5fbf`">  
<circle cx="147.2" cy="70.4" r="3" /><circle cx="147.2" cy="109.6" r="3" /><circle cx="12.8" cy="70.4" r="3" /><circle cx="12.8" cy="109.6" r="3" /><circle cx="99.6" cy="22.8" r="3" /><circle cx="99.6" cy="157.2" r="3" /><circle cx="60.4" cy="22.8" r="3" /><circle cx="60.4" cy="157.2" r="3" /><circle cx="122" cy="48" r="3" /><circle cx="122" cy="132" r="3" /><circle cx="38" cy="48" r="3" /><circle cx="38" cy="132" r="3" /><circle cx="105.2" cy="84.4" r="3" /><circle cx="105.2" cy="95.6" r="3" /><circle cx="54.8" cy="84.4" r="3" /><circle cx="54.8" cy="95.6" r="3" /><circle cx="85.6" cy="64.8" r="3" /><circle cx="85.6" cy="115.2" r="3" /><circle cx="74.4" cy="64.8" r="3" /><circle cx="74.4" cy="115.2" r="3" />  
<circle cx="307.2" cy="34" r="3" /><circle cx="307.2" cy="65.4" r="3" /><circle cx="172.8" cy="114.6" r="3" /><circle cx="172.8" cy="146" r="3" /><circle cx="259.6" cy="24.5" r="3" /><circle cx="259.6" cy="132" r="3" /><circle cx="220.4" cy="48" r="3" /><circle cx="220.4" cy="155.5" r="3" /><circle cx="282" cy="31.2" r="3" /><circle cx="282" cy="98.4" r="3" /><circle cx="198" cy="81.6" r="3" /><circle cx="198" cy="148.8" r="3" /><circle cx="265.2" cy="70.4" r="3" /><circle cx="265.2" cy="79.4" r="3" /><circle cx="214.8" cy="100.6" r="3" /><circle cx="214.8" cy="109.6" r="3" /><circle cx="245.6" cy="66.5" r="3" /><circle cx="245.6" cy="106.8" r="3" /><circle cx="234.4" cy="73.2" r="3" /><circle cx="234.4" cy="113.5" r="3" />  
<circle cx="467.2" cy="20" r="3" /><circle cx="467.2" cy="32.3" r="3" /><circle cx="332.8" cy="147.7" r="3" /><circle cx="332.8" cy="160" r="3" /><circle cx="419.6" cy="50.4" r="3" /><circle cx="419.6" cy="92.4" r="3" /><circle cx="380.4" cy="87.6" r="3" /><circle cx="380.4" cy="129.6" r="3" /><circle cx="442" cy="37" r="3" /><circle cx="442" cy="63.2" r="3" /><circle cx="358" cy="116.8" r="3" /><circle cx="358" cy="143" r="3" /><circle cx="425.2" cy="64.3" r="3" /><circle cx="425.2" cy="67.8" r="3" /><circle cx="374.8" cy="112.2" r="3" /><circle cx="374.8" cy="115.7" r="3" /><circle cx="405.6" cy="76.8" r="3" /><circle cx="405.6" cy="92.5" r="3" /><circle cx="394.4" cy="87.5" r="3" /><circle cx="394.4" cy="103.2" r="3" />  
<circle cx="627.2" cy="132" r="3" /><circle cx="627.2" cy="155.5" r="3" /><circle cx="492.8" cy="24.5" r="3" /><circle cx="492.8" cy="48" r="3" /><circle cx="579.6" cy="65.4" r="3" /><circle cx="579.6" cy="146" r="3" /><circle cx="540.4" cy="34" r="3" /><circle cx="540.4" cy="114.6" r="3" /><circle cx="602" cy="98.4" r="3" /><circle cx="602" cy="148.8" r="3" /><circle cx="518" cy="31.2" r="3" /><circle cx="518" cy="81.6" r="3" /><circle cx="585.2" cy="106.8" r="3" /><circle cx="585.2" cy="113.5" r="3" /><circle cx="534.8" cy="66.5" r="3" /><circle cx="534.8" cy="73.2" r="3" /><circle cx="565.6" cy="79.4" r="3" /><circle cx="565.6" cy="109.6" r="3" /><circle cx="554.4" cy="70.4" r="3" /><circle cx="554.4" cy="100.6" r="3" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle">  
<text x="80" y="185">r = 0</text>  
<text x="240" y="185">r = 0.6</text>  
<text x="400" y="185">r = 0.95</text>  
<text x="560" y="185">r = −0.8 (svg_diagram)</text>  
</g>  
</svg>

To sketch a simple oval cloud: the **sign** of $r$ sets the tilt (up or down), and the **size** $|r|$ sets how narrow the oval is when both axes are drawn in z-score units. These pictures are typical shapes, not the only ones: very different clouds can share one $r$.

---

### First-Principles Mechanism & Misconceptions

#### Why $r$ can never pass $\pm 1$

Treat the café deviations as two vectors (ordered lists):

$$
u=(-2,-2,0,2,2), \qquad v=(-20,0,-20,20,20)
$$

The factors of $n-1$ cancel, leaving

$$
r=\frac{u\cdot v}{\text{length}(u)\times\text{length}(v)}=\frac{120}{4\times 40}=0.75
$$

Now project $v$ onto $u$, which means finding the "shadow" of $v$ along the direction of $u$. The shadow has length $|u\cdot v| / \text{length}(u) = 30$. The leftover part of $v$ is at a right angle to the shadow, so by Pythagoras the shadow cannot be longer than $v$ itself (40).

So **$|r|$ is shadow length divided by full length**, here $30/40$. It cannot exceed 1.

| Arrows $u$ and $v$ | $r$ | On the scatterplot |
| --- | --- | --- |
| Same direction | $1$ | All dots exactly on a rising line |
| Right angle | $0$ | No straight-line tilt |
| Opposite direction | $-1$ | All dots exactly on a falling line |

#### Misconception 1: "$r = 0$ means no relationship"

> [!question] Predict  
> Take $x = (-2,-1,0,1,2)$ and $y = x^2 = (4,1,0,1,4)$. Knowing $x$ tells you $y$ exactly. What is $r$?

> [!check]- Answer & Why  
> **Refute:** $\bar y = 2$, so $dy = (2,-1,-2,-1,2)$. With $dx = (-2,-1,0,1,2)$, the products are $(-4,1,0,-1,4)$, which sum to 0. So $r = 0$.
>
> **Repair:** $r = 0$ means **no straight-line association**. It does not mean no association.

The link with independence runs in one direction only. If $X$ and $Y$ are independent (and have finite variances), their population covariance is 0. A covariance of 0 does **not** make them independent, as the U-shape shows.

#### Misconception 2: "$r$ is the slope of the line"

> [!question] Predict  
> The café now counts sales in millilitres, at 300 mL per cup. The line the dots follow becomes 300 times as steep in the new units. What happens to $r$?

> [!check]- Answer & Why  
> **Refute:** $r$ stays at 0.75. Every $dy$ and also $s_y$ are multiplied by 300, so every $z_y$ is unchanged.
>
> **Repair:** **Slope** says how steep a line is, and carries units ($y$ per $x$). **$r$** says how tightly dots hug a straight line, and has no units. A nearly flat line with no scatter has $|r|=1$; a steep trend buried in scatter can have a small $r$.

#### When $r$ applies and when it breaks

```mermaid
flowchart TD
    A{"One x number and one y number per individual?"} -->|No| B["r does not apply"]
    A -->|Yes| C["Draw the scatterplot"]
    C --> D{"Do both variables vary?"}
    D -->|No| E["r is undefined: division by zero"]
    D -->|Yes| F{"Curve, separate clumps, or a dominating point?"}
    F -->|Yes| G["Describe the pattern; r alone misleads"]
    F -->|No| H["Report r with n and the plot"]
```

A strong $r$ also does not show that $x$ **causes** $y$. A third factor (a confounder) can drive both. Causal claims need support from the design, such as random assignment.

#### Can chance alone produce a big $r$? Simulation against formula

Build a world where $x$ and $y$ have **no link**, sample 10 pairs, compute $r$, and repeat many times. That gives the sampling distribution of $r$ by simulation. Here `random.gauss(0, 1)` draws from a normal curve with mean 0 and standard deviation 1.

```python
import random

def corr(x, y):
    n = len(x)
    mx = sum(x) / n
    my = sum(y) / n
    top, xx, yy = 0, 0, 0
    for i in range(n):
        dx = x[i] - mx
        dy = y[i] - my
        top += dx * dy
        xx += dx * dx
        yy += dy * dy
    return top / (xx * yy) ** 0.5      # the (n-1) factors cancel

random.seed(47)
reps = 20000
rs = []
for k in range(reps):
    x = [random.gauss(0, 1) for i in range(10)]   # list of 10 draws
    y = [random.gauss(0, 1) for i in range(10)]   # drawn separately from x
    rs.append(corr(x, y))

mean_r = sum(rs) / reps
total, big = 0, 0
for v in rs:
    total += (v - mean_r) ** 2
    if abs(v) > 0.632:
        big += 1
print("spread of r:", (total / reps) ** 0.5)
print("share with |r| > 0.632:", big / reps)

hits = 0                                # batches of 20 unrelated pairs
for start in range(0, reps, 20):
    found = False
    for v in rs[start:start + 20]:
        if abs(v) > 0.632:
            found = True
    if found:
        hits += 1
print("batches with at least one big r:", hits / 1000)
```

> [!question] Predict before running  
> Roughly what will the last line print: 0.05, 0.25 or 0.65?

> [!check]- Answer & Why  
> Close to **0.64**. Probability theory gives these targets, and your simulated values should land near them:
>
| Quantity | Formula result for normal data with no link |
| --- | --- |
| Spread (standard error) of $r$ | $1/\sqrt{n-1} = 1/3 \approx 0.333$ |
| Share with $\lvert r\rvert > 0.632$ when $n=10$ | $0.05$ |
| At least one such value among 20 unrelated pairs | $1-0.95^{20}\approx 0.64$ |
>
> Each single comparison has a 5% false-alarm rate, but 20 comparisons give 20 chances. Small gaps between your output and the formula are Monte Carlo error.

Two traps follow from this:

- **A p-value trap.** The 5% is the chance of so large an $|r|$ *assuming no link*. It is **not** the chance that there is no link, given your $r$.
- **"Significant" is not "strong."** With $n = 10{,}000$ the standard error under no link is about 0.01, so $r = 0.03$ would be statistically detectable and still a very weak straight-line association.

The formula is quick but leans on assumptions (here, normal data with no link). Simulation lets you change the data-generating world and see what happens.

---

### Contrasting Cases

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 200" width="100%" style="max-width:480px" role="img">  
<title>Two ways r misleads: a curve and a single far point (svg_diagram)</title>  
<rect x="0" y="0" width="420" height="200" fill="`#ffffff`" />  
<g fill="none" stroke="`#999999`">  
<rect x="10" y="10" width="180" height="155" />  
<rect x="220" y="10" width="190" height="155" />  
</g>  
<g fill="`#1f5fbf`">  
<circle cx="30" cy="30" r="5" /><circle cx="65" cy="120" r="5" /><circle cx="100" cy="150" r="5" /><circle cx="135" cy="120" r="5" /><circle cx="170" cy="30" r="5" />  
<circle cx="234" cy="158" r="5" /><circle cx="234" cy="134" r="5" /><circle cx="262" cy="158" r="5" /><circle cx="262" cy="134" r="5" /><circle cx="388" cy="26" r="5" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle">  
<text x="100" y="188">Curve: r = 0</text>  
<text x="315" y="188">One far point: r ≈ 0.95 (svg_diagram)</text>  
</g>  
</svg>

| Case | What the plot shows | $r$ | Correct reading |
| --- | --- | --- | --- |
| Café | Roughly straight, rising | $0.75$ | Useful summary |
| $y=x^2$ above | Exact curve | $0$ | Strong association that $r$ misses |
| Square $(1,1),(1,3),(3,1),(3,3)$ | No tilt | $0$ | No straight-line association |
| Same square plus $(12,12)$ | One point far away | $\approx 0.95$ | One point creates the value |
| $(1,1),(2,2),(3,3),(4,4),(5,-5)$ | Perfect rising line, then one stray | $\approx -0.45$ | One point reverses the sign |
| **Non-example:** city and favourite colour | Unordered categories | Not defined | Use a table of counts and chi-square |

With a dominating point, check whether it is a recording error. Without a documented reason to remove it, keep it and report $r$ both with and without it.

---

### Exit Check (Unassisted Production)

Work each one on paper before opening its key.

> [!question] 1. Mechanism recall  
> Explain (a) why a dot below **both** means raises $r$, and (b) why we divide the covariance by $s_x s_y$.

> [!check]- Answer & Why  
> (a) Both deviations are negative, so their product is positive. The dot agrees with "the two move together."
>
> (b) Covariance carries the units of $x$ times the units of $y$, so its size changes when units change. Dividing by the two standard deviations cancels the units and confines the result to $[-1, 1]$.

> [!question] 2. Compute from nothing  
> $x = (1,2,3,4,5)$ and $y = (2,4,5,4,5)$. Find the covariance and $r$.

> [!check]- Answer & Why  
> Means are 3 and 4. So $dx = (-2,-1,0,1,2)$ and $dy = (-2,0,1,0,1)$. Products $(4,0,0,0,2)$ sum to 6, giving covariance $6/4 = 1.5$.
>
> $s_x = \sqrt{10/4}$ and $s_y = \sqrt{6/4}$, so $r = 6/\sqrt{10 \times 6} \approx 0.77$.

> [!question] 3. Sketch  
> Draw three clouds: (a) $r \approx -0.9$; (b) a clear relationship with $r \approx 0$; (c) $r \approx 0.9$ even though most points show no tilt.

> [!check]- Answer & Why  
> (a) A narrow falling oval. $r$ is negative and near $-1$.
>
> (b) A symmetric U or upside-down U. The rising and falling halves cancel.
>
> (c) A round blob plus one point far to the upper right. That point has very large z-scores in both directions, so its product dominates the sum.

> [!question] 4. Discriminate  
> Study A: every point lies exactly on $y = 0.02x$. Study B: points scatter widely around a trend of steepness 5, with $r = 0.4$. Both use the same units. Which has the steeper trend, and which has the stronger straight-line association?

> [!check]- Answer & Why  
> **B is steeper; A is stronger** ($r = 1$). Steepness and tightness are separate properties.

> [!question] 5. Novel transfer  
> An analyst compares 40 unrelated-looking pairs of variables, each with $n = 10$. The largest result is $r = 0.70$, reported alone as "a strong link, $p < 0.05$." What is wrong?

> [!check]- Answer & Why  
> If all 40 pairs were truly unlinked, independent and normal, about $40 \times 0.05 = 2$ false alarms would be expected, and the chance of at least one is $1 - 0.95^{40} \approx 0.87$.
>
> Choosing the winner and hiding the other 39 is selective reporting, and the winning $r$ is likely to overstate any real link (winner's curse). Report all 40, apply a correction (Bonferroni uses $0.05/40 = 0.00125$ per test), or treat the pair as exploratory and test it on **new** data. None of this proves the link is false; the evidence is simply far weaker than claimed.

> [!question] 6. Spiral link: vectors and the bell curve  
> (a) Deviation vectors are $u = (-1,0,1)$ and $v = (1,-2,1)$. What is $r$, and what is the geometry?  
> (b) In the no-link normal world, how does the standard error of $r$ change from $n = 10$ to $n = 37$? Does a large $n$ guarantee a bell-shaped sampling distribution for $r$ in every setting?

> [!check]- Answer & Why  
> (a) $u \cdot v = -1 + 0 + 1 = 0$, so $r = 0$. The arrows are at right angles and $v$ casts no shadow on $u$. The points still form a V shape, so there is a relationship.
>
> (b) It halves, from $1/3$ to $1/6$. A bell shape is **not** guaranteed everywhere. The central limit theorem idea needs conditions such as independent pairs and tails that are not too heavy. When $\rho$ is near $\pm 1$, the distribution of $r$ is lopsided because $r$ cannot pass the limit, and it approaches the bell shape slowly.

---

### Retention Anchors

**Primitives**

- **Scatterplot:** one dot per individual. Read direction, form, strength and unusual points.
- **Covariance:** averaged product of deviations (divide by $n-1$). Its sign gives direction; its size depends on units.
- **Correlation:** averaged product of z-scores. It has no units and lies between $-1$ and $1$.

**Causal edges**

- Both deviations on the same side → positive product → pushes $r$ up.
- Divide by $s_x s_y$ → units cancel → rescaling $y$ by a positive factor leaves $r$ unchanged.
- One extreme point → very large product → can create, destroy or reverse $r$.
- Many comparisons → many chances → some large $r$ values appear without any real link.

**Refuted**

- "$r = 0$ means no relationship." It means no straight-line association.
- "$r$ is the slope." Slope is steepness; $r$ is tightness around a straight line.

**Habit:** plot first, then compute.
