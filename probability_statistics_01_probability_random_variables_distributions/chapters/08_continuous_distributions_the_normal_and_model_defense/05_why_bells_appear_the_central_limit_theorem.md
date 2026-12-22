## Why Bells Appear: The Central Limit Theorem

### Advance Organizer

The **Law of Large Numbers** told you *where* an average settles. This unit tells you *what shape* the leftover wobble has.

| Question | Tool |
| --- | --- |
| Where does the average settle as trials pile up? | Law of Large Numbers (ch06.it08) |
| How wide is the wobble around that value? | SD of a sum or mean, σ/√n |
| **What shape is the wobble?** | **Central Limit Theorem (this unit)** |

**The problem it solves:** the chance of at least 60 heads in 100 flips takes 41 binomial terms added together. This unit gets it with one z-score and one table lookup.

**Refreshers**

- **Law of Large Numbers:** with more independent trials, the observed average tends to settle near the expected value.
- **Binomial mean and spread:** a success count with $n$ independent trials and success chance $p$ has mean $np$ and variance $np(1-p)$.
- **Exponential:** a model for waiting times, with many short waits and a few long ones.
- **z-score:** $z = (\text{value} - \text{mean})/\text{SD}$ says how many SDs a value sits from the mean.

One symbol to fix now: **$\Phi(z)$** ("phi of z") is the standard normal table's entry, the area to the **left** of $z$.

> [!question] Entry Prediction  
> Waits at a counter follow an exponential distribution with mean 2 minutes. Their histogram is a steep slide, highest near 0.
>
> 1. You record 10,000 **single** waits. What shape is the histogram?
> 2. You add up waits in groups of 30, and record 10,000 **totals**. What shape is that histogram?

> [!check]- Answer & Why
>
> 1. Still a steep slide. Recording more waits shows the same source shape more clearly.
> 2. Roughly a bell, leaning slightly toward long totals. A very small total needs all 30 waits to be short together, and there are far more ways to get a middling total.
>
> The bell comes from **adding**, not from collecting more data.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Count dice totals

A **histogram** here is a bar chart showing how often each total occurs. The **tails** are its far left and right ends.

- **One die:** each face 1 to 6 has one way. The chart is flat.
- **Two dice:** totals 2 to 12 have 1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1 ways out of 36. The chart is a triangle.
- **Three dice:** a total of 3 has only 1 way (1+1+1). A total of 10 has 27 ways out of 216.

In the figure, the horizontal axis is the z-score, so the panels can be compared. Bar heights are rescaled so that total area stays 1. The orange curve is the standard normal curve.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 365" width="100%" role="img">  
<title>Dice totals approaching a bell (svg_diagram)</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="20" y="25">1 die: flat (svg_diagram)</text><text x="330" y="25">2 dice: triangle</text><text x="20" y="208">3 dice: rounded</text><text x="330" y="208">10 dice: very close to the bell</text>  
<text x="20" y="361">−3 SD</text><text x="155" y="361">mean</text><text x="270" y="361">+3 SD</text><text x="330" y="361">−3 SD</text><text x="465" y="361">mean</text><text x="580" y="361">+3 SD</text>  
</g>  
<g fill="`#6b8fd6`"><rect x="80.1" y="87.8" width="26.0" height="82.2" /><rect x="108.4" y="87.8" width="26.0" height="82.2" /><rect x="136.7" y="87.8" width="26.0" height="82.2" /><rect x="165.0" y="87.8" width="26.0" height="82.2" /><rect x="193.3" y="87.8" width="26.0" height="82.2" /><rect x="221.6" y="87.8" width="26.0" height="82.2" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="20,169 32,167 44,165 56,161 68,154 80,145 92,133 105,117 117,100 129,83 141,68 153,58 165,55 177,58 189,68 201,83 213,100 225,117 238,133 250,145 262,154 274,161 286,165 298,167 310,169" />  
<line x1="20" y1="170" x2="310" y2="170" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="364.9" y="150.6" width="18.4" height="19.4" /><rect x="384.9" y="131.2" width="18.4" height="38.8" /><rect x="405.0" y="111.9" width="18.4" height="58.1" /><rect x="425.0" y="92.5" width="18.4" height="77.5" /><rect x="445.0" y="73.1" width="18.4" height="96.9" /><rect x="465.0" y="53.7" width="18.4" height="116.3" /><rect x="485.0" y="73.1" width="18.4" height="96.9" /><rect x="505.0" y="92.5" width="18.4" height="77.5" /><rect x="525.0" y="111.9" width="18.4" height="58.1" /><rect x="545.0" y="131.2" width="18.4" height="38.8" /><rect x="565.1" y="150.6" width="18.4" height="19.4" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="330,169 342,167 354,165 366,161 378,154 390,145 402,133 415,117 427,100 439,83 451,68 463,58 475,55 487,58 499,68 511,83 523,100 535,117 548,133 560,145 572,154 584,161 596,165 608,167 620,169" />  
<line x1="330" y1="170" x2="620" y2="170" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="34.3" y="341.0" width="15.0" height="4.0" /><rect x="50.6" y="333.1" width="15.0" height="11.9" /><rect x="67.0" y="321.3" width="15.0" height="23.7" /><rect x="83.3" y="305.4" width="15.0" height="39.6" /><rect x="99.6" y="285.7" width="15.0" height="59.3" /><rect x="116.0" y="261.9" width="15.0" height="83.1" /><rect x="132.3" y="246.1" width="15.0" height="98.9" /><rect x="148.7" y="238.2" width="15.0" height="106.8" /><rect x="165.0" y="238.2" width="15.0" height="106.8" /><rect x="181.3" y="246.1" width="15.0" height="98.9" /><rect x="197.7" y="261.9" width="15.0" height="83.1" /><rect x="214.0" y="285.7" width="15.0" height="59.3" /><rect x="230.4" y="305.4" width="15.0" height="39.6" /><rect x="246.7" y="321.3" width="15.0" height="23.7" /><rect x="263.0" y="333.1" width="15.0" height="11.9" /><rect x="279.4" y="341.0" width="15.0" height="4.0" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="20,344 32,342 44,340 56,336 68,329 80,320 92,308 105,292 117,275 129,258 141,243 153,233 165,230 177,233 189,243 201,258 213,275 225,292 238,308 250,320 262,329 274,336 286,340 298,342 310,344" />  
<line x1="20" y1="345" x2="310" y2="345" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="327.3" y="343.8" width="8.2" height="1.2" /><rect x="336.3" y="342.8" width="8.2" height="2.2" /><rect x="345.2" y="341.2" width="8.2" height="3.8" /><rect x="354.2" y="338.7" width="8.2" height="6.3" /><rect x="363.1" y="335.1" width="8.2" height="9.9" /><rect x="372.1" y="330.1" width="8.2" height="14.9" /><rect x="381.0" y="323.6" width="8.2" height="21.4" /><rect x="390.0" y="315.3" width="8.2" height="29.7" /><rect x="398.9" y="305.4" width="8.2" height="39.6" /><rect x="407.9" y="294.1" width="8.2" height="50.9" /><rect x="416.8" y="281.9" width="8.2" height="63.1" /><rect x="425.8" y="269.4" width="8.2" height="75.6" /><rect x="434.7" y="257.4" width="8.2" height="87.6" /><rect x="443.7" y="246.9" width="8.2" height="98.1" /><rect x="452.6" y="238.7" width="8.2" height="106.3" /><rect x="461.6" y="233.4" width="8.2" height="111.6" /><rect x="470.5" y="231.6" width="8.2" height="113.4" /><rect x="479.5" y="233.4" width="8.2" height="111.6" /><rect x="488.4" y="238.7" width="8.2" height="106.3" /><rect x="497.4" y="246.9" width="8.2" height="98.1" /><rect x="506.3" y="257.4" width="8.2" height="87.6" /><rect x="515.3" y="269.4" width="8.2" height="75.6" /><rect x="524.2" y="281.9" width="8.2" height="63.1" /><rect x="533.2" y="294.1" width="8.2" height="50.9" /><rect x="542.1" y="305.4" width="8.2" height="39.6" /><rect x="551.1" y="315.3" width="8.2" height="29.7" /><rect x="560.0" y="323.6" width="8.2" height="21.4" /><rect x="569.0" y="330.1" width="8.2" height="14.9" /><rect x="577.9" y="335.1" width="8.2" height="9.9" /><rect x="586.9" y="338.7" width="8.2" height="6.3" /><rect x="595.8" y="341.2" width="8.2" height="3.8" /><rect x="604.8" y="342.8" width="8.2" height="2.2" /><rect x="613.7" y="343.8" width="8.2" height="1.2" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="330,344 342,342 354,340 366,336 378,329 390,320 402,308 415,292 427,275 439,258 451,243 463,233 475,230 487,233 499,243 511,258 523,275 535,292 548,308 560,320 572,329 584,336 596,340 608,342 620,344" />  
<line x1="330" y1="345" x2="620" y2="345" stroke="currentColor" />  
</svg>

#### Step 2: Start from a lopsided shape

**Skew** means one tail is much longer than the other. A single exponential wait is strongly skewed. Here are totals of 1, 4 and 30 waits, again in z-units.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="100%" role="img">  
<title>Summed exponential waits approaching a bell (svg_diagram)</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="15" y="20">1 wait (svg_diagram)</text><text x="222" y="20">Total of 4 waits</text><text x="429" y="20">Total of 30 waits</text>  
<text x="82" y="207">mean</text><text x="289" y="207">mean</text><text x="496" y="207">mean</text>  
</g>  
<g fill="none" stroke="`#6b8fd6`" stroke-width="2.5">  
<polyline points="15,190 64,190 64,40 72,73 80,99 88,119 96,135 104,147 112,157 121,164 129,170 137,174 145,178 153,180 161,183 169,184 178,185 186,186 194,187 202,188 210,188" />  
<polyline points="222,190 230,190 238,190 246,186 254,172 263,152 271,136 279,126 287,123 295,125 303,131 311,139 320,148 328,156 336,163 344,169 352,174 360,178 368,181 376,184 384,186 393,187 401,188 409,188 417,189" />  
<polyline points="429,189 437,187 445,184 453,178 462,169 470,159 478,149 486,139 494,133 502,129 510,130 518,135 526,141 535,149 543,158 551,165 559,172 567,177 575,181 583,184 592,186 600,188 608,189 616,189 624,190" />  
</g>  
<g fill="none" stroke="`#d9702b`" stroke-width="1.5" stroke-dasharray="5 4">  
<polyline points="15,187 23,185 31,182 39,177 48,171 56,163 64,154 72,145 80,137 88,132 96,130 104,132 112,137 121,145 129,154 137,163 145,171 153,177 161,182 169,185 178,187 186,189 194,189 202,190 210,190" />  
<polyline points="222,187 230,185 238,182 246,177 254,171 263,163 271,154 279,145 287,137 295,132 303,130 311,132 320,137 328,145 336,154 344,163 352,171 360,177 368,182 376,185 384,187 393,189 401,189 409,190 417,190" />  
<polyline points="429,187 437,185 445,182 453,177 462,171 470,163 478,154 486,145 494,137 502,132 510,130 518,132 526,137 535,145 543,154 551,163 559,171 567,177 575,182 583,185 592,187 600,189 608,189 616,190 624,190" />  
</g>  
</svg>

Solid blue is the true shape of the total. Dashed orange is the normal curve.

Run this script to see it by simulation. For each group size it prints the share of totals within 1 SD of the mean, above +2 SD, and below −2 SD.

```python
import random

def run(n, trials=20000, seed=1):
    random.seed(seed)
    mean = 2 * n          # expected total, in minutes
    sd = 2 * n ** 0.5     # SD of the total, in minutes
    near = high = low = 0
    for _ in range(trials):
        total = sum(random.expovariate(0.5) for _ in range(n))
        z = (total - mean) / sd
        if -1 <= z <= 1: near += 1
        if z > 2: high += 1
        if z < -2: low += 1
    print(n, round(near/trials, 3), round(high/trials, 3), round(low/trials, 3))

for n in (1, 4, 30):
    run(n)
```

| Waits added | Within 1 SD | Above +2 SD | Below −2 SD |
| --- | --- | --- | --- |
| 1 (script) | 0.864 | 0.051 | 0.000 |
| 4 (script) | 0.702 | 0.045 | 0.000 |
| 30 (script) | 0.680 | 0.031 | 0.013 |
| **Normal curve** | **0.683** | **0.023** | **0.023** |

The middle matches early. The two tails are still unequal at 30.

#### Step 3: The invariant rule

Let $S = X_1 + X_2 + \dots + X_n$, where the terms are independent, come from the same distribution, and each has mean $\mu$ and SD $\sigma$ (a finite number).

**Central Limit Theorem (CLT):** when $n$ is large enough, the z-score of the sum behaves approximately like a standard normal value:

$$
Z = \frac{S - n\mu}{\sigma\sqrt{n}}, \qquad P(S \le s) \approx \Phi\!\left(\frac{s - n\mu}{\sigma\sqrt{n}}\right)
$$

This is the **normal approximation with matched mean and SD**: you replace the true shape with a normal curve that has the same center and spread.

An average is a sum divided by $n$, so the same shape applies to $\bar{X}$, with mean $\mu$ and SD $\sigma/\sqrt{n}$.

The pictures above are supporting examples, not a general argument. The proof needs mathematics beyond this course.

#### Step 4: The half-step (continuity correction)

A head count jumps in whole numbers, but the normal curve is smooth. The bar for "60 heads" covers the stretch from **59.5 to 60.5**. So "at least 60" must start at 59.5.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 235" width="100%" role="img">  
<title>Continuity correction for at least 60 heads (svg_diagram)</title>  
<g fill="`#6b8fd6`" stroke="currentColor" stroke-width="0.5"><rect x="40" y="63" width="50" height="117" /><rect x="90" y="90" width="50" height="90" /><rect x="140" y="113" width="50" height="67" /><rect x="190" y="132" width="50" height="48" /></g>  
<g fill="`#d9702b`" stroke="currentColor" stroke-width="0.5"><rect x="240" y="148" width="50" height="32" /><rect x="290" y="159" width="50" height="21" /><rect x="340" y="167" width="50" height="13" /><rect x="390" y="172" width="50" height="8" /><rect x="440" y="175" width="50" height="5" /></g>  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="40,49 65,64 90,77 115,90 140,102 165,113 190,124 215,133 240,141 265,148 290,154 315,159 340,163 365,167 390,170 415,172 440,174 465,175 490,176" />  
<line x1="240" y1="45" x2="240" y2="180" stroke="`#2e9e5b`" stroke-width="3" />  
<line x1="265" y1="75" x2="265" y2="180" stroke="`#d64545`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="40" y="20">At least 60 heads (svg_diagram)</text><text x="180" y="40">cut at 59.5: whole bar kept</text><text x="270" y="80">cut at 60: half a bar lost</text>  
<text x="57" y="198">56</text><text x="107" y="198">57</text><text x="157" y="198">58</text><text x="207" y="198">59</text><text x="257" y="198">60</text><text x="307" y="198">61</text><text x="357" y="198">62</text><text x="407" y="198">63</text><text x="457" y="198">64</text>  
<text x="215" y="222">number of heads</text>  
</g>  
</svg>

| You want | Use this boundary |
| --- | --- |
| $S \ge k$ | $k - 0.5$ and above |
| $S > k$ | $k + 0.5$ and above |
| $S \le k$ | $k + 0.5$ and below |
| $S < k$ | $k - 0.5$ and below |
| $S = k$ | from $k - 0.5$ to $k + 0.5$ |

Use it when $S$ moves in steps of 1. A continuous total, such as minutes of waiting, gets **no** correction.

#### Worked Example 1: at least 60 heads in 100 fair flips

| Step | Calculation | Why |
| --- | --- | --- |
| 1. See the sum | $X$ = 100 indicators, 1 for each head | The CLT is about sums |
| 2. Check trust | Independent flips; $np = 50$, $n(1-p) = 50$ | No shared cause, no skew |
| 3. Match center | $\mu_X = 100 \times 0.5 = 50$ | Curve sits where the count sits |
| 4. Match spread | SD $= \sqrt{100 \times 0.5 \times 0.5} = 5$ | Curve is as wide as the count |
| 5. Correct | $X \ge 60$ becomes 59.5 and above | Keep the whole bar for 60 |
| 6. Standardize | $z = (59.5 - 50)/5 = 1.90$ | Convert to table units |
| 7. Take right area | $1 - \Phi(1.90) = 1 - 0.9713 = 0.0287$ | The table gives left area |

The exact binomial value is **0.0284**. Without the half-step, $z = 2.00$ gives 0.0228, which is clearly worse.

#### Worked Example 2: a continuous total

36 customers have independent exponential service times, each with mean 2 minutes. For an exponential, the SD equals the mean, so $\sigma = 2$. Find the chance the total exceeds 90 minutes.

1. **Center:** $36 \times 2 = 72$ minutes, because expectations add.
2. **Spread:** $2 \times \sqrt{36} = 12$ minutes, because variances of independent terms add.
3. **No correction:** time is continuous.
4. **z-score:** $(90 - 72)/12 = 1.50$.
5. **Right area:** $1 - 0.9332 = 0.0668$.

The exact value is **0.0742**. The approximation is usable but a little low, because some of the right skew remains.

#### Faded Example

> [!question] Fill in the blanks  
> A process has 150 independent trials, each with success chance 0.4. Estimate $P(X \ge 70)$.
>
> - Expected successes on each side: $np = $ ____, $n(1-p) = $ ____
> - Mean $=$ ____, SD $=$ ____
> - Boundary after correction $=$ ____
> - $z = $ ____
> - Using $\Phi(1.58) = 0.9429$, the answer is ____

> [!check]- Answer & Why
>
> - $np = 60$ and $n(1-p) = 90$, both well above 10.
> - Mean $= 60$. SD $= \sqrt{150 \times 0.4 \times 0.6} = \sqrt{36} = 6$.
> - Boundary $= 69.5$, because "at least 70" must include the whole bar for 70.
> - $z = (69.5 - 60)/6 \approx 1.58$.
> - $1 - 0.9429 = 0.0571$. The exact value is 0.0575.

---

### First-Principles Mechanism & Misconceptions

#### Why a bell appears

1. **Middle totals have many recipes.** An extreme total needs nearly every term to lean the same way. A middle total can be made by many mixes of high and low terms.
2. **Highs and lows partly cancel.** So the spread of a sum grows like $\sqrt{n}$, not like $n$.
3. **Single-term quirks fade.** As many comparable, independent terms are added, the flatness of a die or the slide of a wait matters less. The mean and SD set where the bell sits and how wide it is.

Each part depends on a condition. If one term is huge, nothing cancels it. If all terms share a cause, they lean the same way together.

#### When to trust it

```mermaid
flowchart TD
    A{"Is it a sum or average of many terms?"} -->|No| X["The CLT promises no bell"]
    A -->|Yes| B{"Do the terms share a cause?"}
    B -->|Yes| C["Condition on the cause and handle each case separately"]
    B -->|No| D{"Do one or a few terms carry most of the variance?"}
    D -->|Yes| X
    D -->|No| E{"Enough terms for the amount of skew?"}
    E -->|No| F["Use exact calculation or simulation"]
    E -->|Yes| G["Match mean and SD, correct if whole steps, use z"]
    G --> H["Treat far-tail answers as rough"]
```

For binomial counts, a common **rule of thumb** is $np \ge 10$ and $n(1-p) \ge 10$. It is a screening check, not a guarantee. For other sums, look at a simulated histogram.

#### Misconception 1: "With a large sample, the raw data becomes normal"

**Predict:** you go from 100 recorded waits to 1,000,000. Does the share of waits under 1 minute move toward a bell's shape?

**Refute:** each bin settles toward its own exponential probability.

| Wait (minutes) | 0 to 1 | 1 to 2 | 2 to 3 | 3 to 4 |
| --- | --- | --- | --- | --- |
| Long-run share | 0.393 | 0.239 | 0.145 | 0.088 |

The first bin stays tallest. A normal shape would peak near the mean of 2.

**Repair:** more data makes the histogram look more like **its source**. The CLT concerns the histogram of **sums or means from many repeated samples**.

#### Misconception 2: "n = 30 is always enough"

**Predict:** 100 items, each independently defective with chance 0.01. With $n$ far above 30, how good is the normal estimate of $P(X \ge 4)$?

**Refute:**

- Mean $= 1$, SD $= \sqrt{0.99} = 0.995$
- $z = (3.5 - 1)/0.995 = 2.51$, giving **0.0060**
- The exact value is **0.0184**, about three times larger.
- The matched curve also puts about 6.6% of its area below −0.5, where no defect count can exist.

**Repair:** the needed $n$ depends on the shape of each term. Here $np = 1$, so the count is still strongly skewed. Dice totals look bell-shaped with very few terms; rare events need many more.

---

### Contrasting Cases

| Case | What is added | Bell? | Deciding feature |
| --- | --- | --- | --- |
| **A.** Total of 100 dice | 100 similar, independent, symmetric terms | Yes, very good | All conditions hold |
| **B.** Defects among 100, $p = 0.01$ | 100 independent, very skewed terms | No | Too few expected defects |
| **C.** 99 flips paying 1 peso and 1 flip paying 1,000 pesos | 100 independent terms | No, two separate humps | One term dominates |
| **D.** 100 people late, all affected by the same rain | 100 linked terms | No, two humps | Shared cause |
| **Non-example.** 10,000 single waits plotted | Nothing is added | CLT does not apply to this plot | Raw data, not sums |

**Case C in numbers:** each small flip has variance 0.25, so 99 of them give 24.75. The big flip alone has variance $1000^2 \times 0.25 = 250{,}000$.

**Case D in numbers:** it rains with chance 0.2. Each person is late with chance 0.6 if it rains and 0.1 if not, independently **given the weather**.

- The average count is $100 \times (0.2 \times 0.6 + 0.8 \times 0.1) = 20$.
- The true $P(X \ge 30)$ is about **0.20**, almost entirely from rainy days.
- Wrongly treating people as independent with $p = 0.2$ gives $z = (29.5 - 20)/4 \approx 2.38$, or about **0.009**.

The marginal chance of 0.2 per person was right. The independence assumption was wrong, and it made the answer about 20 times too small.

---

### Exit Check (Unassisted Production)

Answer on paper before opening each key. Useful table values: $\Phi(1.73) = 0.9582$, $\Phi(1.90) = 0.9713$.

> [!question] 1. Mechanism recall  
> Explain to a classmate why adding many terms tends to give a bell, and name the two numbers you need to place and size it.

> [!check]- Answer & Why  
> Middle totals can be formed in many ways, while extreme totals need most terms to lean the same way. With many comparable, independent terms, the quirks of one term's shape fade. You need the **mean of the sum** ($n\mu$) and its **SD** ($\sigma\sqrt{n}$). The SD uses $\sqrt{n}$ because independent variances add.

> [!question] 2. Discrimination  
> Which can use a normal approximation? Give a reason for each.
>
> - (a) Heads in 400 fair flips
> - (b) Winners among 500 tickets, each independently winning with chance 0.002
> - (c) The histogram of 5,000 individual incomes, which has a long right tail
> - (d) The number of 200 houses without power, when one storm can cut a whole street or town

> [!check]- Answer & Why
>
> - (a) **Yes.** Independent terms, $np = n(1-p) = 200$.
> - (b) **No.** $np = 1$, so the count is strongly skewed despite $n = 500$.
> - (c) **No.** These are raw values, not sums or means. More incomes would show the skew more clearly.
> - (d) **Not as independent terms.** The storm is a shared cause. Condition on what the storm did, then ask whether the remaining failures are independent.

> [!question] 3. Novel transfer  
> You roll 100 fair dice. One die has mean 3.5 and variance $35/12$. Estimate the chance the total is at least 380.

> [!check]- Answer & Why
>
> - Mean $= 350$.
> - Variance $= 100 \times 35/12 \approx 291.7$, so SD $\approx 17.08$.
> - Totals move in steps of 1, so use 379.5.
> - $z = (379.5 - 350)/17.08 \approx 1.73$.
> - $1 - 0.9582 = 0.0418$, or about **4.2%**. The exact value is 0.0420.
>
> Variances add, SDs do not: $100 \times 1.708$ would badly overstate the spread.

> [!question] 4. Spiral link: inversion and base rates  
> A box holds 10,000 coins: 100 are biased with $P(\text{heads}) = 0.7$, and the rest are fair. You pick one at random, flip it 100 times and see at least 60 heads. For a biased coin this has chance about 0.99. For a fair coin it has chance about 0.029.
>
> A friend says, "A fair coin does this only 2.9% of the time, so there is a 97.1% chance this coin is biased." Find the correct probability.

> [!check]- Answer & Why  
> Use natural frequencies:
>
> - Biased coins showing at least 60 heads: $100 \times 0.99 = 99$
> - Fair coins showing at least 60 heads: $9{,}900 \times 0.029 \approx 287$
> - $P(\text{biased} \mid \ge 60) = 99/(99 + 287) \approx 0.26$
>
> The friend made two errors. They swapped $P(\text{result} \mid \text{fair})$ with $P(\text{fair} \mid \text{result})$, and they ignored the **base rate**: only 1 coin in 100 is biased. The normal curve gives the likelihood of the evidence; Bayes' rule is still needed to get the posterior.

> [!question] 5. Spiral link: shared causes and long runs  
> In Case D, imagine 1,000,000 people under the same one day of weather. Does the late share settle near 0.2? Is the count bell-shaped across many such days?

> [!check]- Answer & Why  
> **No to both.** On a rainy day the share settles near 0.6, and on a dry day near 0.1. Adding people averages away individual luck but not the common weather. Across many days you get two narrow humps.
>
> The Law of Large Numbers and the CLT can each be applied **within** one weather condition, where the people are independent.

---

### Retention Anchors

**Primitives**

- CLT: sums and means of many comparable, independent terms are approximately normal.
- Matched curve for a sum: mean $n\mu$, SD $\sigma\sqrt{n}$. For a mean: $\mu$ and $\sigma/\sqrt{n}$.
- Whole-step counts need the half-step; continuous totals do not.

**Causal edges**

- Many recipes for middle totals → a peak in the middle.
- Stronger skew → more terms needed.
- A dominant term or a shared cause → the bell can fail at any $n$.
- Farther into the tail → trust the approximate value less.

**Refuted**

- ✗ "Big samples make raw data normal." Raw data keeps its source shape.
- ✗ "30 is always enough." $n = 100$ with $p = 0.01$ is still badly skewed.
- ✗ "A small $P(\text{data} \mid \text{fair})$ is a small $P(\text{fair} \mid \text{data})$." Base rates still count.
