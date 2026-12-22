## Uniform: CDF, Mean and Spread by Slicing

### Advance Organizer

**Goal.** By the end you can do these unaided for a value spread evenly over a range:

- Draw its density and its running-total graph.
- Find interval probabilities and percentiles.
- Approximate its mean and variance by cutting the range into slices.

**Anchor example.** When many clients fail at once and all retry immediately, they hit the server together again. So each client waits a random extra delay first, called **retry jitter**. In our model, one client's wait $X$ is spread evenly from 0 to 10 seconds.

**Two refreshers**

- **Density** is share of probability per unit of width, so probability is *area* under the density curve, the total area is 1, and any single exact value has probability 0.
- **Variance** is the probability-weighted average of squared distances from the mean, and the **standard deviation** is its square root, in the original units.

**When this procedure applies:** the value can be any number in a range, and equal-width pieces of that range are equally likely.

> [!question] Entry Prediction  
> A *different* retry policy has density 0.2 per second from 0 to 4 s, then drops to 1/30 per second from 4 to 10 s. Its **running total** at time $x$ is the probability of waiting $x$ seconds or less.
>
> 1. At 4 s the density drops sharply. Does the running total drop too?
> 2. Both this policy and ours live between 0 and 10 s. Do they have the same chance of waiting 4 s or less?
>
> Commit to an answer before opening.

> [!check]- Answer & Why
>
> 1. **No.** The running total collects area, and after 4 s it is still collecting, only more slowly. Nothing is ever taken back.
> 2. **No.** Ours gives $4 \times 0.1 = 0.4$. This one gives $4 \times 0.2 = 0.8$. Sharing the same minimum and maximum says nothing about how probability is spread between them.

---

### Conceptual Why + Worked Example

#### Step 1: Count first

Picture 1,000 retries spread *perfectly* evenly. These are idealised counts, and real random draws wobble around them. Each 1-second bin holds 100 retries.

| Wait is at most (s) | 0 | 1 | 2 | 3 | … | 7 | … | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Retries collected | 0 | 100 | 200 | 300 | … | 700 | … | 1000 |
| Share collected | 0 | 0.1 | 0.2 | 0.3 | … | 0.7 | … | 1 |

The bottom row answers "what share waited $x$ seconds or less?" You met this in the discrete case as the **cumulative distribution function (CDF)**:

$$
F(x) = P(X \le x)
$$

#### Step 2: Go from bins to area

**Why is the density 0.1?** It is flat because no stretch of time is favoured. The rectangle is 10 s wide and its area must be 1, so its height is $1/10 = 0.1$ per second.

A flat density over a range is called the **uniform distribution**.

**Why is the CDF a straight ramp?** $F(x)$ is the area to the left of $x$. Between 0 and 10 that area is a rectangle of width $x$ and height 0.1:

$$
F(x) = \begin{cases} 0 & x < 0 \\ 0.1x & 0 \le x \le 10 \\ 1 & x > 10 \end{cases}
$$

Each extra second adds the same area, 0.1, so the ramp climbs at a constant rate. **The density height is how fast the CDF climbs.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 410" width="100%" style="max-width:520px" role="img" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Density and CDF of a uniform wait from 0 to 10 seconds (svg_diagram)</title>  
<text x="60" y="24" font-weight="bold">Density f(x): share per second (svg_diagram)</text>  
<rect x="180" y="70" width="160" height="80" fill="currentColor" opacity="0.2" />  
<text x="260" y="115" text-anchor="middle">area = 0.4</text>  
<path d="M60 40 V150 H490" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M60 70 H460 V150" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="52" y="74" text-anchor="end">0.1</text>  
<text x="60" y="167" text-anchor="middle">0</text>  
<text x="180" y="167" text-anchor="middle">3</text>  
<text x="340" y="167" text-anchor="middle">7</text>  
<text x="460" y="167" text-anchor="middle">10</text>  
<text x="60" y="203" font-weight="bold">CDF F(x): area collected so far</text>  
<path d="M60 215 V370 H490" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M60 370 L460 230 H490" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M60 328 H180 V370 M60 272 H340 V370" fill="none" stroke="currentColor" stroke-dasharray="4 4" />  
<path d="M60 328 V272" fill="none" stroke="currentColor" stroke-width="6" />  
<text x="70" y="304">rise = 0.4</text>  
<text x="52" y="234" text-anchor="end">1</text>  
<text x="52" y="276" text-anchor="end">0.7</text>  
<text x="52" y="332" text-anchor="end">0.3</text>  
<text x="52" y="374" text-anchor="end">0</text>  
<text x="60" y="389" text-anchor="middle">0</text>  
<text x="180" y="389" text-anchor="middle">3</text>  
<text x="340" y="389" text-anchor="middle">7</text>  
<text x="460" y="389" text-anchor="middle">10</text>  
<text x="490" y="404" text-anchor="end">seconds</text>  
</svg>

The shaded **area** on top equals the **rise** in height below.

You can watch the same shares appear from random draws. In Python, adding up `True`/`False` values counts the `True` ones.

```python
import random

random.seed(1)
waits = [random.uniform(0, 10) for _ in range(100_000)]
for x in (3, 7):
    print(x, sum(w <= x for w in waits) / len(waits))
```

Run it: the shares should land close to 0.3 and 0.7.

#### Step 3: Interval probability

*What is the chance of waiting between 3 and 7 seconds?*

$$
P(3 < X \le 7) = F(7) - F(3) = 0.7 - 0.3 = 0.4
$$

**Why subtract?** $F(7)$ collects everything up to 7, including the part up to 3 that we don't want.

**Do the endpoints matter?** Not here. Each single point has probability 0, so $<$ and $\le$ give the same answer.

#### Step 4: Percentile (run the CDF backwards)

The **90th percentile** is the wait with 90% of the probability at or below it. You know the share and want the time:

$$
F(x) = 0.9 \;\Rightarrow\; 0.1x = 0.9 \;\Rightarrow\; x = 9 \text{ s}
$$

So 90% of retries have fired by 9 s. The 50th percentile, also called the **median**, is 5 s.

#### Step 5: Mean and variance from thin slices

**The problem.** For a discrete value you computed $E[X] = \sum x \cdot P(X = x)$. Here every single $x$ has probability 0, so that sum has nothing to work with.

**The fix.** Cut the range into slices. A slice *does* have probability (its area). Pretend all of it sits at the slice's midpoint, then use the discrete formulas you already know.

With 5 slices, each is 2 s wide and holds $2 \times 0.1 = 0.2$.

| Midpoint $m$ | Probability $p$ | $m \cdot p$ | $(m-5)^2$ | $(m-5)^2 \cdot p$ |
| --- | --- | --- | --- | --- |
| 1 | 0.2 | 0.2 | 16 | 3.2 |
| 3 | 0.2 | 0.6 | 4 | 0.8 |
| 5 | 0.2 | 1.0 | 0 | 0 |
| 7 | 0.2 | 1.4 | 4 | 0.8 |
| 9 | 0.2 | 1.8 | 16 | 3.2 |
| **Total** | **1** | **mean = 5** |  | **variance = 8** |

Finish the $m \cdot p$ column first, because the last two columns need the mean.

**Why is 8 only approximate?** Moving each slice's probability to its midpoint erases the spread *inside* the slice, so the variance comes out too small. Thinner slices erase less.

#### Step 6: Many slices in code

```python
def density(x):                 # flat: 0.1 per second on 0..10
    return 0.1

def slice_mean_var(a, b, n):
    width = (b - a) / n
    mids = [a + (i + 0.5) * width for i in range(n)]
    probs = [density(m) * width for m in mids]          # area of each slice
    mean = sum(m * p for m, p in zip(mids, probs))      # zip pairs them up
    var = sum((m - mean) ** 2 * p for m, p in zip(mids, probs))
    return mean, var

for n in (5, 10, 100, 1000):
    mean, var = slice_mean_var(0, 10, n)
    print(n, round(mean, 6), round(var, 6))
```

| Slices $n$ | Mean | Variance |
| --- | --- | --- |
| 5 | 5.0 | 8.0 |
| 10 | 5.0 | 8.25 |
| 100 | 5.0 | 8.3325 |
| 1000 | 5.0 | 8.333325 |

The variance settles toward $8.333\ldots = 100/12$. The standard deviation is $\sqrt{100/12} \approx 2.89$ s.

#### Step 7: Now generalise

For a uniform wait from $a$ to $b$:

| Quantity | Formula | Why |
| --- | --- | --- |
| Density | $\dfrac{1}{b-a}$ on $[a,b]$, else 0 | Rectangle with area 1 |
| CDF inside the range | $\dfrac{x-a}{b-a}$ | Share of the width passed |
| Percentile for share $q$ | $a + q(b-a)$ | CDF solved for $x$ |
| Mean | $\dfrac{a+b}{2}$ | Balance point of a symmetric shape |
| Variance | $\dfrac{(b-a)^2}{12}$ | Scaling the range by $k$ scales variance by $k^2$ |

The 12 comes from the value your slices approach on a width-1 range, which is $1/12$. The table above shows the pattern numerically. It is not a proof, although the result is a standard proven one.

**How this connects to discrete distributions**

|  | Discrete | Continuous |
| --- | --- | --- |
| Probability lives in | separate points (PMF) | area over intervals (density) |
| CDF shape | staircase with jumps | climbs without jumps |
| Mean | $\sum x \cdot p$ | slice sum, then thinner slices |

---

### Faded Example

The policy changes: there is now a fixed 2 s floor, and the wait is **uniform from 2 to 8 s**.

**Step 1 (done for you).** The width is $8 - 2 = 6$, so the density is $1/6$ per second on $[2, 8]$. It is 0 elsewhere, because no wait can fall there.

> [!question] Fill in steps 2 to 5  
> 2. $F(x)$ for $x$ below 2, from 2 to 8, and above 8.  
> 3. $P(3 < X \le 6.5)$  
> 4. The 25th percentile.  
> 5. Mean and variance using **3 slices**. Is your variance above or below the true value?

> [!check]- Answer & Why  
> **2.** $F(x) = 0$ below 2, $(x-2)/6$ from 2 to 8, and 1 above 8. You subtract 2 because area only starts collecting at the floor.
>
> **3.** $F(6.5) - F(3) = 4.5/6 - 1/6 = 7/12 \approx 0.583$. Check: the interval is 3.5 s of a 6 s range.
>
> **4.** $(x-2)/6 = 0.25$ gives $x = 3.5$ s. It is a quarter of the way *from 2*, not a quarter of 8.
>
> **5.** The midpoints are 3, 5 and 7, each with probability $1/3$. The mean is 5. The variance is $(4 + 0 + 4)/3 = 8/3 \approx 2.67$. The true value is $36/12 = 3$, so slicing is **below**, because the spread inside each slice was erased.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "The CDF goes down wherever the density goes down"

Take the two-step policy from your prediction:

| $x$ (s) | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Density just after $x$ | 0.2 | 0.2 | 1/30 | 1/30 | 1/30 | 0 |
| $F(x)$ | 0 | 0.4 | 0.8 | 0.867 | 0.933 | 1 |

$F$ never falls. Density is never negative, so collected area can only grow or stay the same.

- **High density** means a steep climb.
- **Low density** means a gentle climb.
- **Zero density** means the CDF stays flat.

#### Misconception 2: "A fixed minimum and maximum makes it uniform"

| Both live on 0 to 10 s | Uniform | Two-step |
| --- | --- | --- |
| $P(X \le 4)$ | 0.4 | 0.8 |
| Median | 5 s | 2.5 s |
| 90th percentile | 9 s | 7 s |
| Mean | 5 s | 3 s |

The test for uniform is **equal widths, equal probabilities**, and the range limits alone cannot tell you that.

#### Other ways the model breaks

| Code or situation | What happens | Why the uniform density fails |
| --- | --- | --- |
| `random.randint(0, 10)` | 11 whole-number values, each $1/11$ | It is discrete: $P(X=3)$ is not 0 |
| `min(random.uniform(0, 10), 6)` | Exactly 6 occurs with probability 0.4 | All waits above 6 pile onto one point, so the CDF jumps |
| Arrival time at the server, including network delay | The spread depends on the network too | Even jitter at the client does not guarantee even arrivals |

#### A separate assumption: independence

"Each wait is uniform" describes **one** client. It does *not* say different clients' waits are independent.

Counterexample: suppose every client seeds its random generator with the same number and runs the same code. Across many possible seeds, one client's wait can still look uniform. But all clients pick the **same** wait and collide anyway. The shared seed is a common cause, so you must justify independence separately.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and use paper and a calculator.

> [!question] Problem: a short jitter  
> A wait is uniform from **0 to 0.5 s**.
>
> 1. Draw the density and the CDF, labelling heights.
> 2. Find $P(0.1 < X < 0.25)$ and $P(X = 0.2)$.
> 3. Find the 80th percentile.
> 4. Approximate the mean and variance with 5 slices.
> 5. A teammate says "your density is above 1, so it's a bug." Respond.

> [!check]- Answer & Why  
> **1.** The density is flat at $1/0.5 = 2$ per second on $[0, 0.5]$. The CDF is 0 before 0, ramps as $F(x) = 2x$, reaches 1 at 0.5 and stays there.
>
> **2.** $F(0.25) - F(0.1) = 0.5 - 0.2 = 0.3$. $P(X = 0.2) = 0$, because a single point has no width and so no area.
>
> **3.** $2x = 0.8$, so $x = 0.4$ s.
>
> **4.** The midpoints are 0.05, 0.15, 0.25, 0.35 and 0.45, each with probability 0.2. The mean is 0.25 s. The squared distances are 0.04, 0.01, 0, 0.01 and 0.04, so the variance is $0.1 \times 0.2 = 0.02$ s². This is slightly under the true $0.25/12 \approx 0.0208$.
>
> **5.** Density is not a probability. It is probability *per second*. The area is $2 \times 0.5 = 1$, which is exactly right.

> [!question] Transfer: three kinds of retry  
> A wait has density 0.3 per second on 0 to 2 s, 0.025 on 2 to 6 s, and 0.15 on 6 to 8 s.
>
> 1. Check that this is a valid density.
> 2. Find $F(2)$, $F(6)$ and $F(8)$. Does $F$ ever decrease?
> 3. Find the median and the 80th percentile.
> 4. Using one slice per flat piece, find the mean and variance. Which of the two is exact, and why?

> [!check]- Answer & Why  
> **1.** The areas are $0.6 + 0.1 + 0.3 = 1$, and no height is negative.
>
> **2.** $F(2) = 0.6$, $F(6) = 0.7$, $F(8) = 1$. It never decreases. In the low-density middle it just climbs slowly.
>
> **3.** The median falls in the first piece: $0.3x = 0.5$, so $x \approx 1.67$ s. For the 80th percentile, 0.7 is collected by 6 s, so you need 0.1 more at 0.15 per second: $6 + 0.1/0.15 \approx 6.67$ s.
>
> **4.** The midpoints are 1, 4 and 7, with probabilities 0.6, 0.1 and 0.3.
>
> - Mean: $0.6 + 0.4 + 2.1 = 3.1$ s. This is **exact**, because each flat piece balances at its own midpoint.
> - Variance: $0.6(2.1^2) + 0.1(0.9^2) + 0.3(3.9^2) = 7.29$ s². This is **too small**, because the spread inside each piece was erased. Thinner slices give about 7.72.
>
> The trap is using $(a+b)/2 = 4$ for the mean. That formula is only for a uniform wait, and this one is uniform *within pieces*, not overall.

---

### Retention Anchors

**Decision triggers**

| When you hear… | Do this |
| --- | --- |
| "Evenly spread between $a$ and $b$" | Draw a rectangle of height $1/(b-a)$ |
| "Chance of at most $x$" | Evaluate $F(x)$ |
| "Chance between $c$ and $d$" | Compute $F(d) - F(c)$ |
| "Time by which a share $q$ has happened" | Solve $F(x) = q$ |
| "Mean or spread of a density" | Slice, weight by area, refine |

**Invariants**

- Total area under a density is 1.
- A CDF starts at 0, ends at 1 and never decreases.
- Area between two points on the density equals the rise of the CDF between them.

**Error traps**

- Reading a density height as a probability.
- Assuming uniform just because there is a minimum and a maximum.
- Using $1/n$ as every slice's probability when the density is not flat.
- Treating a coarse slice variance as exact.
- Treating "each client is uniform" as "clients are independent".

**Say it from memory:** *The CDF is the area collected so far, and the density is how fast it is being collected.*
