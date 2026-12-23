## The Bell Curve Emerges: Central Limit Theorem

### Advance Organizer

You already know two facts about the **sample mean** $\bar{x}$ across repeated samples of $n$ independent draws: it centers on the population mean $\mu$, and its typical distance from $\mu$ (the **standard error**) is $\sigma/\sqrt{n}$, where $\sigma$ is the population standard deviation.

Those facts give you **center** and **spread**, but not **shape**. Without shape, you cannot answer "How often will the sample mean land more than this far above $\mu$?" This unit supplies the shape.

**Refresher:** in a histogram drawn as shares, the area over a range is the share of values in that range, and a quantile is the cut point with a chosen share below it.

> [!question] Entry Prediction  
> Waiting times at a help counter are **lopsided** (also called *skewed*): many short waits and a few very long ones. You take 25 independent waits, record their mean, and repeat this 100,000 times.
>
> 1. Will the histogram of the 100,000 means be (a) lopsided like the raw waits, (b) flat, or (c) a nearly symmetric hump?
> 2. What percentage of the means will fall within one standard error of $\mu$?
>
> Write down both guesses before reading on.

> [!check]- Answer & Why  
> **(c)**, with about **69%** within one standard error. Averaging lets long and short waits offset each other. A slight lopsidedness remains at $n=25$, which you will measure below.

### Intuition to Formalism (Concreteness Fading)

#### A concrete population

We build a waiting-time population in the computer, so we know its values exactly: $\mu = 1$ minute and $\sigma = 1$ minute.

| Wait (minutes) | 0 to 1 | 1 to 2 | 2 to 3 | over 3 |
| --- | --- | --- | --- | --- |
| Share of waits (rounded) | 63.2% | 23.3% | 8.6% | 5.0% |

Take one sample of $n = 4$ waits: $0.3,\ 0.8,\ 0.2,\ 4.7$.

$$
\bar{x} = \frac{0.3 + 0.8 + 0.2 + 4.7}{4} = 1.5
$$

Is 1.5 far from 1? That depends on how much means of 4 waits usually vary: $\sigma/\sqrt{4} = 0.5$ minutes.

#### New tool: the z-score

A **z-score** says how many standard deviations a value sits from its center. Negative means below, positive means above.

$$
z = \frac{\text{value} - \text{center}}{\text{spread of that kind of value}}
$$

For our sample mean, the spread is the standard error:

$$
z = \frac{\bar{x} - \mu}{\sigma/\sqrt{n}} = \frac{1.5 - 1}{0.5} = +1
$$

This mean is one standard error above $\mu$. Converting to z-scores is called **standardizing**. It puts results from different sample sizes on one common scale.

#### Repeat it many times

Run this script, and audit the line that computes `z`.

```python
import random

random.seed(7)
MU = 1.0      # population mean
SIGMA = 1.0   # population standard deviation

def one_mean(n):
    total = 0.0
    for i in range(n):
        total += random.expovariate(1.0)   # one lopsided wait
    return total / n

def shares(n, reps=100_000):
    se = SIGMA / n**0.5
    within1 = within2 = low = high = 0
    for r in range(reps):
        z = (one_mean(n) - MU) / se
        if -1 <= z <= 1: within1 += 1
        if -2 <= z <= 2: within2 += 1
        if z < -2: low += 1
        if z > 2: high += 1
    print(n, within1/reps, within2/reps, low/reps, high/reps)

for n in [1, 4, 25, 100]:
    shares(n)
```

The picture shows the shapes this process approaches as you take more and more repetitions. It uses smooth outlines in place of histogram bars.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Standardized sample means approach the normal curve</title>  
<text x="40" y="20" font-size="14" fill="`#808080`">(svg_diagram) Shape of z for n = 1, 4, 25 versus the normal curve</text>  
<line x1="40" y1="250" x2="580" y2="250" stroke="`#808080`" stroke-width="1" />  
<polyline fill="none" stroke="`#d9534f`" stroke-width="2" points="40,250 220,250 220,40 265,123 310,173 355,203 400,222 445,233 490,240 535,244 580,246" />  
<polyline fill="none" stroke="`#e69f00`" stroke-width="2" points="40,250 130,250 175,224 220,174 265,156 310,168 355,191 400,213 445,228 490,238 535,244 580,247" />  
<polyline fill="none" stroke="`#3b82c4`" stroke-width="2" points="40,250 85,249 130,241 175,221 220,191 265,169 310,167 355,183 400,205 445,225 490,238 535,245 580,248" />  
<polyline fill="none" stroke="`#2ca25f`" stroke-width="2" stroke-dasharray="6 4" points="40,249 85,246 130,239 175,223 220,199 265,176 310,166 355,176 400,199 445,223 490,239 535,246 580,249" />  
<g font-size="13" fill="`#808080`" text-anchor="middle">  
<text x="40" y="268">-3</text><text x="130" y="268">-2</text><text x="220" y="268">-1</text><text x="310" y="268">0</text><text x="400" y="268">1</text><text x="490" y="268">2</text><text x="580" y="268">3</text>  
<text x="310" y="286">z (standard errors from μ)</text>  
</g>  
<g font-size="13">  
<text x="440" y="60" fill="`#d9534f`">n = 1 (raw waits)</text>  
<text x="440" y="80" fill="`#e69f00`">n = 4</text>  
<text x="440" y="100" fill="`#3b82c4`">n = 25</text>  
<text x="440" y="120" fill="`#2ca25f`">normal curve (dashed)</text>  
</g>  
</svg>

#### The normal curve as area

The dashed outline is the **standard normal curve**: a symmetric bell centered at 0 with standard deviation 1. Its total area is 1, and **the area over a range is the share of values in that range**, as with a histogram.

The **68–95–99.7 rule** gives its main areas in rounded form:

| Range of $z$ | Area inside | Area in each **tail** (the part beyond, on one side) |
| --- | --- | --- |
| $-1$ to $+1$ | about 68% | about 16% |
| $-2$ to $+2$ | about 95% | about 2.5% |
| $-3$ to $+3$ | about 99.7% | about 0.15% |

Because the curve is symmetric, you can cut it into slices:

| below −2 | −2 to −1 | −1 to 0 | 0 to 1 | 1 to 2 | above 2 |
| --- | --- | --- | --- | --- | --- |
| 2.5% | 13.5% | 34% | 34% | 13.5% | 2.5% |

Now compare the script's quantities with the curve. These table values come from probability calculations for this population, not from a run of the script. Your printed shares should be close to them.

| $n$ | within ±1 | within ±2 | below −2 | above +2 |
| --- | --- | --- | --- | --- |
| 1 | 86.5% | 95.0% | 0% | 5.0% |
| 4 | 70.6% | 95.8% | 0% | 4.2% |
| 25 | 68.6% | 95.6% | 1.1% | 3.2% |
| 100 | 68.3% | 95.5% | 1.7% | 2.8% |
| **Normal** | **68.3%** | **95.4%** | **2.3%** | **2.3%** |

Notice that "within ±2" is near 95% even at $n=1$, where the shape is nothing like a bell. **One matching number does not show that the shape matches.** Check both tails separately.

#### The abstract rule: Central Limit Theorem (CLT)

> Take $n$ **independent** draws from the same population, with mean $\mu$ and **finite variance** $\sigma^2 > 0$ (the variance is an actual, limited number). As $n$ grows, the distribution of
>
> $$
> z = \frac{\bar{x} - \mu}{\sigma/\sqrt{n}}
> $$
>
> approaches the standard normal curve, whatever the population's shape.

In practice: for large enough $n$, $\bar{x}$ is **approximately** normal, centered at $\mu$ with spread $\sigma/\sqrt{n}$.

| Claim about $\bar{x}$ | When it holds |
| --- | --- |
| Centers on $\mu$ | Every $n$ |
| Spread is $\sigma/\sqrt{n}$ | Every $n$, with independent draws |
| Shape is normal | Approximately, improving as $n$ grows |

#### Worked Example

**Question:** For samples of 100 waits, how often will the mean exceed 1.2 minutes?

| Step | Work | Why |
| --- | --- | --- |
| 1. Name the random thing | $\bar{x}$, a mean of 100 independent waits | The CLT applies to means, so confirm the question is about one |
| 2. Find center and spread | $\mu = 1$, $SE = 1/\sqrt{100} = 0.1$ | The curve must be matched to the variation of means |
| 3. Standardize | $z = (1.2 - 1)/0.1 = +2$ | This converts minutes into the curve's scale |
| 4. Read the area | above $+2$ is about 2.5% | The question asks for one tail only |
| 5. Judge the approximation | table value is 2.8% | A little lopsidedness remains |

Read backward, this says that $\mu + 2 \times SE = 1.2$ is approximately the 0.975 quantile of the sample means.

#### Faded Example

> [!question] Complete the blanks  
> A deck has five cards: $1, 1, 1, 1, 6$. Its mean is $\mu = 2$ and its standard deviation is $\sigma = 2$. You draw 100 cards, returning each card and shuffling before the next draw. About how often is the mean between 1.8 and 2.4?
>
> 1. Standard error $= \sigma/\sqrt{n} =$ ____
> 2. z-score of 1.8 $=$ ____
> 3. z-score of 2.4 $=$ ____
> 4. Add the slices between them: ____

> [!check]- Answer & Why
>
> 1. $2/\sqrt{100} = 0.2$. Returning and shuffling keeps the draws independent.
> 2. $(1.8-2)/0.2 = -1$.
> 3. $(2.4-2)/0.2 = +2$.
> 4. $34 + 34 + 13.5 = 81.5\%$. The range is not symmetric, so you cannot quote 68% or 95% directly.
>
> Here $\bar{x}$ can only move in steps of 0.05, while the curve is smooth. An exact count gives about 85% with both endpoints included and about 77% with both excluded. The curve's answer lies between them.

### First-Principles Mechanism & Misconceptions

#### Why averaging builds a bell

Draw from the five-card deck. One draw equals 6 with probability $0.2$. For the **mean** to equal 6, *every* draw must be 6:

| Draws | Chance the mean is 6 |
| --- | --- |
| 1 | $0.2$ |
| 2 | $0.2^2 = 0.04$ |
| 4 | $0.2^4 = 0.0016$ |

Extreme means require many draws to lean the same way together. Middle means can arise from many different mixtures of high and low draws, so results accumulate there.

```mermaid
flowchart LR
  A["Independent draws"] --> B["High and low draws partly offset"]
  B --> C["Extreme means become rare"]
  B --> D["Lopsidedness of single draws is diluted"]
  C --> E["Means cluster around mu"]
  E --> F["Divide distance by SE to rescale"]
  D --> G["Rescaled shape approaches normal"]
  F --> G
```

Why rescale? By the law of large numbers, means crowd ever closer to $\mu$, so their raw histogram narrows toward a spike. Dividing by the shrinking standard error zooms in by just enough to keep the spread equal to 1, which lets you see the shape.

This is the intuition, not a proof. Showing that the limit is exactly the normal curve takes more advanced mathematics.

#### Misconception 1: "Large samples make the raw data normal"

**Predict:** you collect 10,000 individual waits and draw their histogram. Is it a bell?

> [!question] Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** **Refute:** the histogram will closely resemble the population, with a tall left side and a long right side. About 86.5% of waits lie within one $\sigma$ of $\mu$, not 68%.
>
> **Repair:** collecting more raw data reveals the population's shape more clearly. It does not change that shape. The CLT describes a different histogram: **one mean per sample, across many samples**.

#### Misconception 2: "n = 30 is always enough"

**Predict:** 1 item in 100 is defective. Record 1 for defective and 0 for good. Will means of 30 independent items form a bell?

> [!question] Commit to yes or no. What is the most common value of the mean?

> [!check]- Answer & Why  
> **No.** **Refute:** the chance that all 30 items are good is $0.99^{30} \approx 0.74$. So about 74% of sample means are exactly 0, a single tall bar at the left edge.
>
> A normal curve with the matching center and spread would be symmetric and would put nearly 30% of its area below zero, although a defect share cannot be negative.
>
> **Repair:** no single sample size works for every population. The $n$ you need depends on the population's shape and on how accurate the answer must be, especially in the tails. Simulate to check.

#### Boundary conditions

- **Independence matters.** Draws that move together need not offset each other.
- **Finite variance matters.** The theorem as stated gives no promise without it.
- **Large enough $n$ matters.** Meeting the two conditions above does not make a small sample's mean normal.
- **The claim is about means** (and therefore totals, which are $n \times \bar{x}$), not individual values.

### Contrasting Cases

| Case | What is in the histogram | Normal curve? | Reason |
| --- | --- | --- | --- |
| Example: lopsided waits | Means of 100 independent waits | Approximately | Many independent draws offset |
| Example: fair coin | Share of heads in 100 flips | Approximately | A share is a mean of 0s and 1s |
| Example: card totals | Totals of 100 independent draws | Approximately | A total is a rescaled mean; standardize with its own center and spread |
| Non-example: raw data | 100 individual waits | No | No averaging happened |
| Non-example: copies | Means of one wait copied 100 times | No | Copies are not independent, so the mean equals the original wait |
| Non-example: too small | Means of 30 items, 1% defective | Poor fit | Conditions hold, but $n$ is too small here |

The formula and the simulation play different roles. The **normal formula** gives a fast approximate answer from $\mu$, $\sigma$, and $n$. The **simulation** builds the actual shape, but you must be able to generate draws from the population. When they disagree materially, check the simulation code and the CLT's conditions, and ask whether $n$ is large enough.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why means of lopsided draws become bell-shaped, and why we divide $\bar{x} - \mu$ by $\sigma/\sqrt{n}$.

> [!check]- Answer & Why  
> Independent high and low draws partly offset. Extreme means need many draws to lean the same way, which is rare, so the lopsidedness of single draws is diluted. Dividing by the standard error rescales the narrowing distribution to spread 1, so its shape can be compared with the standard normal curve.

> [!question] 2. Discrimination  
> Incomes in a large town are very lopsided. Which claim does the CLT support?
>
> A. A histogram of 5,000 residents' incomes will be roughly bell-shaped.  
> B. Means of many separate samples, each of 500 independently chosen incomes, will tend toward a bell shape as the per-sample size is made large.  
> C. One income copied 500 times gives a mean that is roughly normal.

> [!check]- Answer & Why  
> **B.** A describes raw data, which keeps the population's lopsidedness. C has no independent draws. B concerns means, though whether 500 is large *enough* should still be checked.

> [!question] 3. Novel transfer  
> Bottle fills have $\mu = 500$ mL and $\sigma = 12$ mL, with unknown shape. You average 36 independently chosen bottles. Assume the normal approximation is adequate for this mean.
>
> (a) How often is the mean below 496 mL?  
> (b) How often is it between 498 and 504 mL?  
> (c) How often is a **single bottle** below 496 mL?

> [!check]- Answer & Why  
> $SE = 12/\sqrt{36} = 2$.
>
> (a) $z = -2$, so about **2.5%**.  
> (b) $z$ runs from $-1$ to $+2$, so about $34+34+13.5 = $ **81.5%**.  
> (c) **Cannot be determined.** A single bottle follows the population's shape, which is unknown. The CLT does not make individual values normal.

> [!question] 4. Code audit  
> In the script, someone replaces `/ se` with `/ SIGMA`. At $n=100$, what happens to `within1`?

> [!check]- Answer & Why  
> It becomes essentially **100%**. Means of 100 waits typically vary by 0.1, so a band of $\pm 1$ minute is ten standard errors wide on each side. A mean must be standardized by the spread of **means**, not of single waits.

> [!question] 5. Spiral link  
> For the waiting population, a mean is 0.2 minutes above $\mu$. Use the normal curve to estimate the share of means above that point for $n=25$ and for $n=100$. Why do the answers differ?

> [!check]- Answer & Why  
> At $n=25$: $SE=0.2$, so $z=1$ and about **16%** lie above. At $n=100$: $SE=0.1$, so $z=2$ and about **2.5%** lie above. Four times the data halves the standard error, so the same 0.2-minute gap counts as twice as many standard errors. In area terms, much less of the distribution lies beyond it.

### Retention Anchors

**Primitives**

- **Normal curve:** a symmetric bell where area means share.
- **z-score:** distance from center divided by the spread of that same kind of value.
- **CLT:** standardized means of independent, finite-variance draws approach the standard normal curve as $n$ grows.
- **68–95–99.7:** the approximate areas within 1, 2, and 3 standard deviations of a normal curve's center.

**Causal edges**

- Independent draws → partial offsetting → extreme means become rarer.
- Larger $n$ → smaller standard error → a fixed gap has a larger z-score in size.
- Larger $n$ → the shape of standardized means approaches normal.

**Refuted**

- "More data makes raw data normal." It reveals the population's shape.
- "30 is always enough." The required size depends on the population and the accuracy needed.
- "95% within ±2 proves a bell." Check the shape and both tails.

**Next:** *When the Bell Curve Fails* examines where this approximation breaks down.
