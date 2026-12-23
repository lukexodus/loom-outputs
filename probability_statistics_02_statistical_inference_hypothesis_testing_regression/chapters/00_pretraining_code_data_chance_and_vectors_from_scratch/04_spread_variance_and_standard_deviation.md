## Spread: Variance and Standard Deviation

### Advance Organizer

**Goal.** By the end you can compute, by hand and by reading a loop, how spread out a list of numbers is. You can also predict what happens to that spread when every value is shifted or rescaled.

**What you need first.**

- From ch00.it03: the **sample mean** $\bar{x}$ is the total of the values divided by how many there are, and the **median** is the middle value after sorting.
- You also need arithmetic with negative numbers, squares and square roots.

**When this procedure applies.** You have a list of numbers in one unit (minutes, pesos, centimetres), and knowing the center is not enough. You also want to know how far the values typically sit from that center.

Consider two lists of waiting times in minutes. Both have mean 7 and median 7.

| List | Values | What waiting feels like |
| --- | --- | --- |
| A | 6, 6, 7, 8, 8 | Predictable |
| B | 1, 4, 7, 10, 13 | Anything can happen |

The center cannot tell these apart, so we need a second number.

> [!question] Entry Prediction  
> A natural first idea: for each value, compute **value − mean**, then average those results. What do you get for list A? For list B? Write down both guesses before opening the key.

> [!check]- Answer & Why  
> **Both give 0.**
>
> A: $(-1) + (-1) + 0 + 1 + 1 = 0$
>
> B: $(-6) + (-3) + 0 + 3 + 6 = 0$
>
> The values below the mean give negative results, the values above give positive results, and they cancel exactly. B is clearly more spread out, yet this method cannot see it.

### Conceptual Why + Worked Example

#### Idea 1: deviation from the mean

A **deviation** is how far one value sits from the mean, with its direction:

$$
d_i = x_i - \bar{x}
$$

Here $x_i$ means "the value at position $i$ in the list". A negative deviation is below the mean, and a positive one is above it.

Take five waits: **3, 5, 6, 7, 14**. The total is 35, so the mean is $35 / 5 = 7$. (The median is 6. Deviations here are measured from the **mean**.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 225" width="100%" role="img">  
<title>(svg_diagram) Deviations from the mean on a number line</title>  
<g stroke="currentColor" fill="currentColor" font-family="sans-serif" font-size="14">  
<line x1="40" y1="160" x2="600" y2="160" stroke-width="1.5" />  
<line x1="299" y1="28" x2="299" y2="170" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="299" y1="50" x2="151" y2="50" stroke-width="2" />  
<polygon points="151,50 161,45 161,55" />  
<line x1="299" y1="80" x2="225" y2="80" stroke-width="2" />  
<polygon points="225,80 235,75 235,85" />  
<line x1="299" y1="110" x2="262" y2="110" stroke-width="2" />  
<polygon points="262,110 272,105 272,115" />  
<line x1="299" y1="50" x2="558" y2="50" stroke-width="2" />  
<polygon points="558,50 548,45 548,55" />  
<line x1="151" y1="50" x2="151" y2="160" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="225" y1="80" x2="225" y2="160" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="262" y1="110" x2="262" y2="160" stroke-width="0.7" stroke-dasharray="2 4" />  
<line x1="558" y1="50" x2="558" y2="160" stroke-width="0.7" stroke-dasharray="2 4" />  
<circle cx="151" cy="160" r="5" />  
<circle cx="225" cy="160" r="5" />  
<circle cx="262" cy="160" r="5" />  
<circle cx="299" cy="160" r="5" />  
<circle cx="558" cy="160" r="5" />  
<g stroke="none" text-anchor="middle">  
<text x="299" y="18">mean = 7</text>  
<text x="215" y="42">d = −4</text>  
<text x="258" y="72">d = −2</text>  
<text x="270" y="102">d = −1</text>  
<text x="428" y="42">d = +7</text>  
<text x="151" y="185">3</text>  
<text x="225" y="185">5</text>  
<text x="262" y="185">6</text>  
<text x="299" y="185">7</text>  
<text x="558" y="185">14</text>  
<text x="320" y="213">total reach left: 4 + 2 + 1 = 7 · total reach right: 7</text>  
</g>  
</g>  
</svg>

The picture shows why raw deviations always cancel. The mean is the balance point: the total reach to the left equals the total reach to the right.

In symbols, adding all the deviations means adding all the values and then subtracting the mean $n$ times, where $n$ is the number of values. Since $n \times \bar{x}$ equals the total, the result is total − total = 0.

> **Misconception 1: "Averaging the deviations measures spread."** It gives 0 for every list, whether tightly packed or wildly scattered. (A computer may print a tiny number very close to 0 because of rounding.)

#### Idea 2: variance

To stop the cancelling, **square** each deviation before averaging. A square is never negative, so nothing cancels.

**Variance** is the average squared deviation. In this course we divide by $n$ for now.

$$
\text{variance} = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2
$$

Read it as a loop: for each value, subtract the mean, square the result, add it to a running total, then divide by $n$.

| Value $x_i$ | Deviation $x_i - 7$ | Squared deviation |
| --- | --- | --- |
| 3 | −4 | 16 |
| 5 | −2 | 4 |
| 6 | −1 | 1 |
| 7 | 0 | 0 |
| 14 | +7 | 49 |
| **Total 35** | **0** | **70** |

$$
\text{variance} = 70 / 5 = 14 \text{ square minutes}
$$

Squaring also gives far values extra weight. The single value 14 supplies 49 of the 70.

Dropping the minus signs instead of squaring is also a legitimate way to measure spread. It is a different measure with a different answer (here 2.8). This course uses squares because later tools are built on them.

#### Idea 3: standard deviation

"14 square minutes" is hard to picture. Taking the square root brings us back to plain minutes. The result is the **standard deviation (SD)**:

$$
\text{SD} = \sqrt{\text{variance}} = \sqrt{14} \approx 3.74 \text{ minutes}
$$

Read it as a rough "typical distance from the mean". It is **not** exactly the average distance (that was 2.8), because squaring lets large deviations pull it upward.

```mermaid
flowchart TD
    A["Values (minutes)"] --> B["Find the mean"]
    A --> C["Subtract: deviation = value - mean (minutes)"]
    B --> C
    C --> D["Square each deviation (square minutes)"]
    D --> E["Average them: variance (square minutes)"]
    E --> F["Square root: SD (minutes)"]
```

#### The same procedure as code

Audit this: match each line to a column of the table above.

```python
import math

def spread(values):
    n = len(values)
    total = 0
    for x in values:
        total = total + x
    mean = total / n

    squared_total = 0
    for x in values:
        d = x - mean                        # deviation
        squared_total = squared_total + d * d
    variance = squared_total / n            # average squared deviation
    sd = math.sqrt(variance)                # back to original units
    return mean, variance, sd

print(spread([3, 5, 6, 7, 14]))
# (7.0, 14.0, 3.7416573867739413)
```

There are two loops because the mean must be known **before** any deviation can be computed.

#### Worked extension: shifting and rescaling

**Shift.** Suppose every wait includes an extra 10-minute walk: 13, 15, 16, 17, 24. The mean moves from 7 to 17. The deviations are still −4, −2, −1, 0, +7, because the added 10 cancels in the subtraction:

$$
(x + 10) - (\bar{x} + 10) = x - \bar{x}
$$

So the variance stays 14 and the SD stays 3.74.

> **Misconception 2: "Adding a constant to every value increases the spread."** Bigger values are not more spread-out values. The whole list slides along the number line, and the gaps between values do not change.

**Rescale.** Now convert the original waits to seconds by multiplying by 60: 180, 300, 360, 420, 840.

| Quantity | Minutes | Seconds | Multiplied by |
| --- | --- | --- | --- |
| Mean | 7 | 420 | 60 |
| Each deviation | e.g. +7 | e.g. +420 | 60 |
| Variance | 14 | 50,400 | 60 × 60 = 3600 |
| SD | 3.74 | 224.50 | 60 |

The stretch happens to every gap. Variance is built from squared gaps, so it picks up the factor twice. The square root in the SD brings it back to one factor.

### Faded Example

> [!question] Fill the blanks  
> Data: **2, 9, 4, 9, 6**. The total is 30.
>
> **Step 1.** Mean = ____
>
> **Step 2.** Complete the table.
>
| Value | Deviation | Squared |
| --- | --- | --- |
| 2 | −4 | 16 |
| 9 | +3 | ____ |
| 4 | ____ | ____ |
| 9 | ____ | ____ |
| 6 | ____ | ____ |
>
> **Step 3.** Check: the deviations add to ____
>
> **Step 4.** Variance = ____ / ____ = ____
>
> **Step 5.** SD ≈ ____
>
> **Step 6.** Every value is doubled, **then** 5 is added. Without recomputing the table, give the new mean, variance and SD.

> [!check]- Answer & Why  
> **Mean** = 30 / 5 = 6.
>
| Value | Deviation | Squared |
| --- | --- | --- |
| 2 | −4 | 16 |
| 9 | +3 | 9 |
| 4 | −2 | 4 |
| 9 | +3 | 9 |
| 6 | 0 | 0 |
>
> The deviations add to 0. This checks your arithmetic and the mean, but says nothing about spread.
>
> **Variance** = 38 / 5 = 7.6. **SD** = $\sqrt{7.6} \approx 2.76$.
>
> **After doubling and adding 5:**
>
> - Mean = 2 × 6 + 5 = **17**. The center follows both operations.
> - Variance = 7.6 × 2 × 2 = **30.4**. Doubling stretches each gap, and the gap is squared. Adding 5 does nothing to gaps.
> - SD ≈ 2.76 × 2 ≈ **5.51**.

### Boundary Conditions & Failure Modes

#### One far value can dominate

An **outlier** is a value far from the others. Change only the 14 in the worked example to 9:

| List | Mean | Variance | SD |
| --- | --- | --- | --- |
| 3, 5, 6, 7, **14** | 7 | 14 | 3.74 |
| 3, 5, 6, 7, **9** | 6 | 4 | 2 |

One changed value cut the variance from 14 to 4. A large SD may mean "everything is scattered" or "one value is far away". Look at the values to find out which.

#### One number hides the arrangement

| List | Values | Mean | SD | Arrangement |
| --- | --- | --- | --- | --- |
| P | 2, 7, 7, 7, 7 | 6 | 2 | one low value, four identical |
| Q | 3, 5, 6, 7, 9 | 6 | 2 | balanced around the middle |
| R | 5, 5, 5, 5, 10 | 6 | 2 | one high value, four identical |

Matching mean and SD do **not** mean matching data. SD also loses direction: P and R are mirror images with the same SD.

#### Other limits

- **SD = 0** happens exactly when all values are identical.
- **A negative variance or SD** is impossible. If you see one, there is a bug.
- **Comparing SDs** of different quantities or units can mislead. The same waits have SD 3.74 in minutes and 224.50 in seconds.
- **An empty list** has no mean, and the code above fails by dividing by zero. A list with one value gives 0, which tells you nothing about how much such values vary.
- **Some tools divide by $n - 1$** instead of $n$. In Python, `statistics.pvariance` divides by $n$ and gives 14 for the worked data. `statistics.variance` divides by $n - 1$ and gives 17.5. A later unit revisits which to use.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example first. Write full answers before opening any key.

> [!question] Exit Problem: compute and predict  
> Data: **12, 15, 11, 18, 14**.
>
> 1. Find the mean, variance (divide by $n$) and SD.
> 2. Subtract 10 from every value. What are the new variance and SD?
> 3. Starting from the original list, multiply every value by −3. What are the new variance and SD?

> [!check]- Answer & Why  
> **1.** Total 70, so the mean is 14. Deviations: −2, +1, −3, +4, 0 (they add to 0). Squares: 4, 1, 9, 16, 0, with total 30. Variance = 30 / 5 = **6**. SD = $\sqrt{6} \approx$ **2.45**.
>
> **2.** Variance **6**, SD **2.45**. A shift cancels inside every deviation.
>
> **3.** Variance = 6 × (−3) × (−3) = **54**. SD = $\sqrt{54} \approx$ **7.35**, which is 3 times the old SD. The minus sign flips the list left to right but does not make distances negative. The SD is multiplied by 3, not −3.

> [!question] Transfer 1: new setting  
> A week of temperatures has mean 30 °C and SD 2 °C. To convert to °F, multiply by 1.8 and then add 32. What are the mean, SD and variance in °F? You do not have the individual temperatures. Why can you still answer?

> [!check]- Answer & Why  
> **Mean** = 1.8 × 30 + 32 = **86 °F**.
>
> **SD** = 1.8 × 2 = **3.6 °F**.
>
> **Variance** = 3.6 × 3.6 = **12.96** (square °F).
>
> You do not need the raw values because the effects of multiplying and adding apply to every deviation in the same way. The 32 moves the center only.

> [!question] Transfer 2: audit a bug  
> A classmate changes the second loop to this:
>
> 
>
```python
running = 0
for x in values:
    running = running + (x - mean)
variance = (running * running) / n
```
>
> What does it report for any list, ignoring tiny rounding leftovers? Which line order is wrong, and what is the fix?

> [!check]- Answer & Why  
> It reports **0** (or something extremely close) for every list. It adds the raw deviations first, so they cancel, and only then squares the total.
>
> The order must be **square each deviation, then add**:
>
> 
>
```python
running = running + (x - mean) * (x - mean)
variance = running / n
```
>
> Squaring after adding is too late, because the information about spread has already cancelled.

> [!question] Transfer 3: defend a claim  
> Two delivery services both average 30 minutes. Service X has SD 2 minutes and service Y has SD 10 minutes, based on their recorded deliveries. A friend says: "Every X delivery is faster than every slow Y delivery, and X never takes more than 32 minutes." What can you support?

> [!check]- Answer & Why  
> You **can** say that Y's recorded times are more spread around 30 minutes than X's.
>
> You **cannot** say that X never exceeds 32 minutes. SD is a rough typical distance, not a maximum. For example, the list 27, 30, 30, 30, 33 has mean 30 and SD about 1.9, yet one value is 33.
>
> You also cannot compare "every" delivery from the mean and SD alone, because they hide the individual values. You need the recorded times.

### Retention Anchors

**Decision triggers**

- "Where is the center?" → mean or median.
- "How far from the mean do values typically sit?" → SD.
- "Are two datasets really alike?" → look at the values, not only the mean and SD.

**Procedure:** mean → deviations → square → average → square root.

**Invariants**

| Change to every value | Mean | Variance | SD |
| --- | --- | --- | --- |
| Add $c$ | add $c$ | unchanged | unchanged |
| Multiply by $k$ | times $k$ | times $k^2$ | times $k$ with any minus sign dropped |

**Error traps**

- Averaging raw deviations always gives 0.
- Square first, then add.
- Variance is in squared units, and SD is in original units.
- A shift never changes spread.
- One far value can inflate the SD.
- Before comparing answers, check whether a tool divided by $n$ or $n - 1$.

**Next:** ch00.it05 builds a picture that shows the arrangement of values, which a single spread number hides.
