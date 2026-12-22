## From Histograms to Density

### Advance Organizer

**Where this fits.** You can already describe a random variable whose values you can list, such as a die roll (1, 2, …, 6) or the number of successes in 10 trials. A wait time is different. It could be 2 minutes, 2.4 minutes, 2.4137 minutes, or any number in between.

**The problem it solves.** You can't make a table with one row for every possible wait. This unit gives you a replacement for that table: a curve whose **areas** are probabilities.

**Two refreshers:**

- **Histograms and area:** if each bar's *area* equals the share of the data in that bin, all the bar areas add to 1.
- **PMF and CDF:** a PMF gives $P(X = x)$ for each listable value $x$, and a CDF gives $P(X \le x)$ by adding up PMF values.

> [!question] Entry Prediction  
> A computer creates 100,000 random wait times between 0 and 10 minutes. You count the waits in a bin that starts at 2 minutes. Then you make the bin 10 times narrower, from 1 minute wide to 0.1 minute wide. Predict what happens to:
>
> 1. the **share** of waits in the bin
> 2. the **share divided by the bin width**

> [!check]- Answer & Why
>
> 1. The share drops to roughly a tenth. A bin that is a tenth as wide catches roughly a tenth as many waits.
> 2. The share divided by width stays roughly the same. The top and bottom of the fraction shrink together.
>
> The second number is the key to this unit.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: shrink the bins

Let $T$ be the wait at a help desk, in minutes. We **assume** that short waits are more common than long ones and that no wait exceeds 10 minutes. This is a teaching model, not a fact about real help desks.

```python
import random

random.seed(43)
N = 100_000
waits = []
for i in range(N):
    waits.append(random.triangular(0, 10, 0))

for width in [2, 1, 0.5, 0.1, 0.01, 0.001]:
    count = 0
    for t in waits:
        if 2 <= t < 2 + width:
            count = count + 1
    share = count / N
    print(width, count, share, share / width)

exact = 0
for t in waits:
    if t == 2:
        exact = exact + 1
print("exactly 2:", exact)
```

How to read it:

- `100_000` is just 100000.
- `random.triangular(0, 10, 0)` draws a number from 0 to 10. The last input says where draws are most crowded (here, at 0). The crowding falls off in a straight line to 10.
- `2 <= t < 2 + width` asks whether the wait is in the bin that starts at 2.

Output from Python 3.13, arranged as a table:

| Bin width | Count | Share | Share ÷ width |
| --- | --- | --- | --- |
| 2 | 27,793 | 0.27793 | 0.139 |
| 1 | 14,975 | 0.14975 | 0.150 |
| 0.5 | 7,821 | 0.07821 | 0.156 |
| 0.1 | 1,593 | 0.01593 | 0.159 |
| 0.01 | 149 | 0.00149 | 0.149 |
| 0.001 | 22 | 0.00022 | 0.220 |
| exactly 2 | 0 | 0 | no width to divide by |

Notice three things:

1. The **share** heads toward 0 as the bin narrows.
2. The **share ÷ width** heads toward about 0.16.
3. The last two rows wobble because only 149 and 22 waits landed there. Very narrow bins need far more runs to settle.

#### Representational: from bars to a line

With more runs and narrower bins, the tops of the bars trace a smooth shape. In this model it is a straight line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 260" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Wide histogram bars become a density line with shaded area (svg_diagram)</title>  
<g fill="`#5b8def`" fill-opacity="0.35" stroke="`#5b8def`">  
<rect x="50" y="56" width="50" height="144" />  
<rect x="100" y="88" width="50" height="112" />  
<rect x="150" y="120" width="50" height="80" />  
<rect x="200" y="152" width="50" height="48" />  
<rect x="250" y="184" width="50" height="16" />  
</g>  
<polygon points="430,200 430,72 505,120 505,200" fill="`#f0a030`" fill-opacity="0.55" />  
<line x1="380" y1="40" x2="630" y2="200" stroke="`#5b8def`" stroke-width="3" />  
<g stroke="#888" stroke-width="1.5">  
<line x1="50" y1="200" x2="305" y2="200" />  
<line x1="50" y1="200" x2="50" y2="30" />  
<line x1="380" y1="200" x2="635" y2="200" />  
<line x1="380" y1="200" x2="380" y2="30" />  
</g>  
<g fill="#888">  
<text x="46" y="218">0</text>  
<text x="96" y="218">2</text>  
<text x="196" y="218">6</text>  
<text x="290" y="218">10</text>  
<text x="376" y="218">0</text>  
<text x="426" y="218">2</text>  
<text x="501" y="218">5</text>  
<text x="620" y="218">10</text>  
<text x="18" y="44">0.2</text>  
<text x="348" y="44">0.2</text>  
<text x="110" y="240">Bins 2 minutes wide</text>  
<text x="420" y="240">Density line (svg_diagram)</text>  
<text x="440" y="170">area</text>  
<text x="440" y="186">0.39</text>  
</g>  
</svg>

#### Abstract: the rule

A **density** $f$ is a curve (straight pieces count) that obeys three rules:

1. It never goes below zero: $f(t) \ge 0$.
2. The total area between it and the horizontal axis is 1.
3. $P(a < T < b)$ is the area under it between $a$ and $b$. This is what **area under the curve** means.

The height is measured in **proportion per unit width**, here "share of waits per minute."

For our help desk:

$$
f(t) = 0.2 - 0.02t \quad \text{for } 0 \le t \le 10, \qquad f(t) = 0 \text{ otherwise}
$$

Check the total area: it is a triangle, so $\tfrac12 \times 10 \times 0.2 = 1$. ✓

At $t = 2$ the height is $f(2) = 0.2 - 0.04 = 0.16$, which is what the shrinking bins were heading toward.

#### Worked Example 1: triangular density

**Find $P(2 < T < 5)$.**

| Step | Work | Why |
| --- | --- | --- |
| 1. Find the edge heights | $f(2) = 0.16$, $f(5) = 0.10$ | The region's top is a straight line between these |
| 2. Cut off a rectangle | $3 \times 0.10 = 0.30$ | Width 3, up to the lower height |
| 3. Add the triangle on top | $\tfrac12 \times 3 \times 0.06 = 0.09$ | The leftover height is $0.16 - 0.10$ |
| 4. Add | $0.30 + 0.09 = 0.39$ | The two pieces don't overlap |

**Check against the simulation:** the share of the 100,000 waits between 2 and 5 was 0.38749. That is close to 0.39.

#### Worked Example 2: flat density

A sensor responds after a delay $D$ between 0 and 0.25 seconds. Assume no part of that range is favored, so the density is **flat** (the same height everywhere).

**Find the height, then $P(0.05 < D < 0.15)$.**

1. The total area must be 1, so $0.25 \times \text{height} = 1$, which gives height $= 4$.
2. The region is a rectangle of width $0.15 - 0.05 = 0.10$.
3. Its area is $0.10 \times 4 = 0.4$.

The height is 4, yet every probability is at most 1, because the width is small.

#### Faded Example A

> [!question] Fill the blanks  
> A delay $W$ has a flat density from 0 to 5 seconds.
>
> 1. Height: $5 \times \text{height} = 1$, so height $=$ ____
> 2. $P(1 < W < 2.5) =$ width ____ $\times$ height ____ $=$ ____

> [!check]- Answer & Why  
> Height $= 0.2$, because the whole rectangle must have area 1. The width is 1.5, so $P = 1.5 \times 0.2 = 0.3$. You multiply by the height because height is probability *per second* and you have 1.5 seconds.

#### Faded Example B

> [!question] Fill the blanks  
> $X$ lies between 0 and 4. Its density is a triangle that starts at height 0 at $x = 0$, rises in a straight line to a peak at $x = 2$, and falls back to 0 at $x = 4$. Find $P(1 < X < 3)$.
>
> 1. Peak height: ____
> 2. Heights at $x = 1$ and $x = 3$: ____
> 3. $P(1 < X < 3) =$ ____

> [!check]- Answer & Why
>
> 1. $\tfrac12 \times 4 \times h = 1$, so $h = 0.5$.
> 2. Each is halfway up a side, so both are 0.25.
> 3. Cut off the two small end triangles: each has area $\tfrac12 \times 1 \times 0.25 = 0.125$. So $P = 1 - 0.25 = 0.75$.
>
> Using the complement (1 minus what you don't want) is often less work than adding up the middle region.

### First-Principles Mechanism & Misconceptions

#### Why divide by width?

A raw share depends on your bin choice: a wider bin collects more waits. Dividing by width removes most of that effect and tells you how **crowded** the waits are near a spot. To get a probability back, multiply crowding by width:

$$
P(t \le T < t + w) \approx f(t) \times w \quad \text{for small } w
$$

```mermaid
flowchart TD
    A["Share of runs in a bin"] --> B["Divide by bin width"]
    B --> C["Height: crowding near a spot"]
    C --> D["Narrow the bins with many runs"]
    D --> E["Density curve f"]
    E --> F["Area from a to b = P of a to b"]
    E --> G["One point has width 0, so area 0"]
```

#### Why any single exact value has probability zero

The event $T = 2$ sits inside the bin from 2 to $2 + w$, however small $w$ is. So:

$$
P(T = 2) \le P(2 \le T \le 2 + w) \approx 0.16 \times w
$$

Choose $w = 0.001$ and the bound is 0.00016. Choose $w = 0.000001$ and it is 0.00000016. The only number that is at least 0 and below every such bound is **0**.

A useful result follows: adding or removing an endpoint changes nothing.

$$
P(a < T < b) = P(a \le T \le b)
$$

#### Misconception 1: "The height at $x$ is $P(X = x)$"

> [!question] Predict  
> The help desk has $f(2) = 0.16$. Does that mean 16% of waits are exactly 2 minutes? What count would you expect out of 100,000?

> [!check]- Answer & Why  
> **Refute:** that belief predicts about 16,000 waits of exactly 2. The simulation found **0**.
>
> **Repair:** 0.16 is a rate, "probability per minute" near 2. It becomes a probability only after you multiply by a width: about $0.16 \times 0.1 = 0.016$ for the bin from 2 to 2.1. The simulation gave 0.01593.

**A second proof that height is not probability.** Measure the same waits in hours. The range 0 to 10 minutes becomes 0 to $\tfrac16$ hour. The width shrinks by a factor of 60, so the heights must grow by 60 to keep the area at 1. The peak goes from 0.2 per minute to **12 per hour**. A probability can't be 12, but a density height can.

#### Misconception 2: "Probability zero means impossible"

> [!question] Predict  
> Your first simulated wait is some specific number. Before you drew it, what was the model's probability of exactly that number? Did it happen?

> [!check]- Answer & Why  
> **Refute:** its probability was 0, and it happened. All 100,000 draws did this.
>
> **Repair:** separate two cases.
>
| Value | $P(T = \text{value})$ | Nearby intervals | Status |
| --- | --- | --- | --- |
| 2 | 0 | Have positive probability | Possible |
| 12 | 0 | Small ones have zero probability | Outside the model |
>
> "Why don't all those zeros add to zero?" The addition rule covers events you can list as first, second, third, and so on. The numbers between 2 and 3 can't be listed that way, so you can't add point by point. You measure area instead.

(A computer stores only finitely many digits, so it has a very large but limited set of values. The zero is a property of the continuous model that the computer approximates.)

#### Boundary condition: a lump breaks the model

Suppose 30% of callers are answered instantly, so their wait is exactly 0. The other 70% follow the triangular model. Shrink a bin starting at 0:

| Width $w$ | Share in the bin | Share ÷ width |
| --- | --- | --- |
| 1 | $0.3 + 0.7 \times 0.19 = 0.433$ | 0.433 |
| 0.1 | $0.3 + 0.7 \times 0.0199 \approx 0.3139$ | about 3.14 |
| 0.01 | $0.3 + 0.7 \times 0.001999 \approx 0.3014$ | about 30.1 |

The share settles at 0.3 instead of 0, and the height grows without limit. No density can describe this.

**Repair:** handle the two parts separately. Put probability 0.3 on the single value 0, as in a PMF. Spread the other 0.7 with the heights $0.7 \times f(t)$. Here endpoints matter: $P(T \le 0) = 0.3$, but $P(T < 0) = 0$.

**Test to use:** shrink a bin around a suspicious value. If the share heads to 0, a density can work there. If it stalls above 0, there is a lump.

### Contrasting Cases

| Case | Total check | Density? | What a height means |
| --- | --- | --- | --- |
| Flat, height 0.2 on 0 to 5 | $5 \times 0.2 = 1$ | Yes | Same crowding everywhere |
| Flat, height 4 on 0 to 0.25 | $0.25 \times 4 = 1$ | Yes, although height > 1 | 4 per second |
| Triangle, $0.2 - 0.02t$ on 0 to 10 | $\tfrac12 \times 10 \times 0.2 = 1$ | Yes | Short waits more crowded |
| **Non-example:** height 0.5 on 0 to 3 | area 1.5 | No, total is not 1 | Not a probability model |
| **Non-example:** fair die bars | six values of $\tfrac16$ add to 1 | No, this is a PMF | The height *is* $P(X = x)$ |
| **Non-example:** instant-answer lump | density part has area 0.7 | Not by density alone | The other 0.3 sits on one point |

### Exit Check (Unassisted Production)

Answer each on paper before opening its key.

> [!question] 1. Mechanism recall  
> Explain in your own words why $P(T = 7) = 0$ under the triangular model, although a wait near 7 minutes can certainly occur.

> [!check]- Answer & Why  
> The value 7 fits inside every bin from 7 to $7 + w$. That bin's probability is about $f(7) \times w = 0.06w$, which can be made as small as you like. So the point itself can only have probability 0. Intervals around 7 still have positive area, so waits near 7 occur.

> [!question] 2. Discrimination  
> Which of these can be densities?
>
> - (a) Height 5 on 0 to 0.2
> - (b) A triangle with base from 0 to 1 and peak height 2
> - (c) Height 1 on 0 to 2
> - (d) A line that dips below zero but has net area 1

> [!check]- Answer & Why  
> (a) Yes: area $0.2 \times 5 = 1$. (b) Yes: area $\tfrac12 \times 1 \times 2 = 1$. (c) No: area 2. (d) No: a negative height would give some interval a negative probability. Heights above 1 are fine; wrong total area or negative heights are not.

> [!question] 3. Novel transfer  
> A crack appears at position $X$ along a 0.5 m rod. The density is 0 at the left end and rises in a straight line to height $h$ at the right end. Find $h$, then $P(0.2 < X < 0.4)$, then $P(X = 0.3)$.

> [!check]- Answer & Why
>
> - **Height:** $\tfrac12 \times 0.5 \times h = 1$, so $h = 4$ and $f(x) = 8x$.
> - **Edge heights:** $f(0.2) = 1.6$ and $f(0.4) = 3.2$.
> - **Area:** rectangle $0.2 \times 1.6 = 0.32$, plus triangle $\tfrac12 \times 0.2 \times 1.6 = 0.16$, for a total of **0.48**.
> - **Single point:** $P(X = 0.3) = 0$, because it has no width. The height there, 2.4, is a rate per meter.

> [!question] 4. Spiral link: PMF versus density  
> For a fair die $X$, compare $P(2 < X < 5)$ with $P(2 \le X \le 5)$. Why does the help desk wait $T$ behave differently?

> [!check]- Answer & Why  
> The die gives $P(2 < X < 5) = \tfrac26$ (values 3 and 4) but $P(2 \le X \le 5) = \tfrac46$. The endpoints carry their own probability, $\tfrac16$ each. For $T$, each endpoint has probability 0, so both versions equal 0.39.

> [!question] 5. Spiral link: base rates and the direction of conditioning  
> 90% of callers use the staffed line (the triangular model). 10% use a callback line whose wait has a flat density from 0 to 10. A caller waited more than 8 minutes. What is the probability they used the callback line?

> [!check]- Answer & Why  
> Areas to the right of 8:
>
> - Staffed: $\tfrac12 \times 2 \times 0.04 = 0.04$
> - Callback: $2 \times 0.1 = 0.2$
>
> Out of 1,000 callers, 36 of the 900 staffed callers and 20 of the 100 callback callers wait over 8 minutes. So $P(\text{callback} \mid T > 8) = \tfrac{20}{56} \approx 0.36$.
>
> A long wait is 5 times as likely on the callback line, yet most long waits are still staffed calls. Ignoring the 90/10 split is **base-rate neglect**. Also, $P(T > 8 \mid \text{callback}) = 0.2$ is not the same as $P(\text{callback} \mid T > 8) \approx 0.36$.

> [!question] 6. Spiral link: independence  
> Under the triangular model, $P(T > 5) = 0.25$. Two friends call. Is the probability that both wait more than 5 minutes equal to $0.25 \times 0.25$?

> [!check]- Answer & Why  
> Only if their waits are **independent**, and the model for one wait doesn't say whether they are. Counterexample: the friends share one phone call, so their waits are identical. Then $P(\text{both} > 5) = 0.25$, not 0.0625. A long queue affecting both of them would also link their waits. State and defend independence before you multiply.

### Retention Anchors

**Primitives**

- Density height = share per unit width (a rate).
- Probability = area under the density over an interval.
- Total area = 1, and height is never negative.

**Causal edges**

- Narrower bin → smaller share → but share ÷ width settles.
- Width 0 → area 0 → a single exact value has probability 0.
- Narrower range of values → taller density, possibly above 1.
- Lump on one value → share stalls above 0 → a density alone fails.

**Refuted misconceptions**

- ✗ "$f(x)$ is $P(X = x)$." ✓ $f(x) \times$ small width ≈ probability near $x$.
- ✗ "Probability 0 means impossible." ✓ In a continuous model, each value that occurs had probability 0.
