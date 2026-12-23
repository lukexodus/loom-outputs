## Chapter 0 Synthesis: Pre-Training: Code, Data, Chance and Vectors from Scratch

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L["Loop with a running answer"] -->|"repeats random trials"| S["Seeded simulation: hits divided by trials"]
    L -->|"written compactly as"| SIG["Sigma notation"]
    SIG -->|"total divided by count"| C["Mean and median"]
    C -->|"distances from the mean"| V["Variance and SD"]
    S -->|"produces many values to sort and bin"| H["Histograms, area and percentiles"]
    S -->|"estimates chances of"| E["Events and conditioning"]
    E -->|"does learning B change A?"| I["Independence"]
    E -->|"give outcomes numbers"| RV["Random variables and expectation"]
    C -->|"weights become probabilities"| RV
    V -->|"weighted by probability"| RV
    I -->|"fixed n, constant p"| B["Binomial"]
    RV --> B
    B -->|"long products"| LOG["Exponents and logarithms"]
    LINE["Lines and vectors"] -->|"multiply matches, then add"| DOT["Dot product"]
    DOT -->|"zero means right angle"| P["Projection: closest multiple"]
    DOT -->|"values dot probabilities"| RV
    C -.->|"see the Transfer Challenge"| P
```

One pattern keeps returning: **multiply each item by something, then add**. You see it in loops, Σ, means, expected values and dot products.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| `return` vs `print` | Other code needs the value | A person only needs to see it | Printing inside a function and getting `None` back |
| Same seed vs more trials | You want to replay a run | You want the wobble to tend to shrink | Treating a repeatable answer as an accurate one |
| Mean vs median | Every value's size should count, as in totals | You want the middle of the sorted values | Calling either one "typical" without looking at the data |
| Variance vs SD | You are calculating with spread, such as $np(1-p)$ | You are describing spread in original units | Reporting squared units as if they were original units |
| Bar height vs bar area (density) | Comparing how packed bins are | Finding the share of values in a bin | Reading height as share |
| Percentile vs percent of maximum | You want a position in the sorted list | You want a fraction of the largest value | Computing 0.95 × maximum for the 95th percentile |
| $P(A \mid B)$ vs $P(B \mid A)$ | The group you already know is $B$ | The group you already know is $A$ | Dividing by the wrong group |
| Independent vs no overlap | Knowing one leaves the other's chance unchanged | Both cannot happen together | Treating "cannot both happen" as "unrelated" |
| Binomial vs drawing without replacement | $p$ stays fixed and trials are independent | Each removal changes later chances | Using $np(1-p)$ when trials are dependent |
| Expected value vs most likely value | You want the long-run balance point | You want the single most probable result | Expecting the expected value on one try |
| Gap in logs vs gap in numbers | Comparing order or ratios | Comparing actual differences | Reading a log gap as a plain difference |
| Dot product vs length | Comparing two vectors | Measuring the size of one vector | Forgetting the square root in $\sqrt{v \cdot v}$ |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The code that runs but answers the wrong question  
> This function is meant to estimate the chance that two dice total at least 10, **given that the first die shows 6**.
>
> 
>
```python
import random

def estimate(trials, seed):
    rng = random.Random(seed)
    hits = 0
    for i in range(trials):
        first = rng.randint(1, 6)
        second = rng.randint(1, 6)
        if first == 6 and first + second >= 10:
            hits = hits + 1
    return hits / trials
```
>
> 1. What exact chance is it really estimating?
> 2. What is the exact chance it was meant to estimate?
> 3. Would more trials or a different seed repair it? Fix the code.

> [!check]- Answer & Why
>
> 1. It divides by **all** trials, so it estimates $P(\text{first is 6 and total} \ge 10) = 3/36 = 1/12$.
> 2. Among rolls where the first die is 6, the second must be 4, 5 or 6. The chance is $3/6 = 0.5$.
> 3. No. The rules are wrong, so more trials settle more tightly around the wrong answer. The bottom group must be counted separately:
>
> 
>
```python
import random

def estimate(trials, seed):
    rng = random.Random(seed)
    sixes = 0
    hits = 0
    for i in range(trials):
        first = rng.randint(1, 6)
        second = rng.randint(1, 6)
        if first == 6:
            sixes = sixes + 1
            if first + second >= 10:
                hits = hits + 1
    if sixes == 0:
        return None
    return hits / sixes
```
>
> Both counters start before the loop, update inside it and are used after it. The `sixes == 0` check prevents division by zero.

> [!question] Problem 2: The "average" delivery  
> Eight delivery times in minutes are 12, 14, 15, 15, 17, 19, 20 and 48.
>
> 1. Find the mean, median, SD (divide by $n$) and 75th percentile.
> 2. A sign says "Half our orders take longer than the average of 20 minutes." Is it right?
> 3. Draw density bars for the bins 10 to under 20, and 20 to under 50. What are their heights?

> [!check]- Answer & Why
>
> 1. **Mean:** $160/8 = 20$. **Median:** $(15+17)/2 = 16$.  
>    **SD:** the squared deviations are 64, 36, 25, 25, 9, 1, 0 and 784, totalling 944. So the variance is $944/8 = 118$ and the SD is about $10.9$ minutes.  
>    **75th percentile:** $75 \times 8/100 = 6$, so read position 6, which is **19**.
> 2. No. Only 1 of the 8 orders takes longer than 20 minutes. The mean need not split the data in half, and the value 48 pulls it upward.
> 3. The first bin has share $6/8 = 0.75$ and width 10, so its height is $0.075$. The second has share $0.25$ and width 30, so its height is about $0.0083$. The areas add to 1. The first bin has 3 times as many values but is **9 times** as tall, because it is also 3 times narrower.

> [!question] Problem 3: Parts, boxes and tiny numbers
>
> 1. Each part is defective with chance 0.2, independently. For 5 parts, find the expected number of defects, the variance and the chance of exactly one defect.
> 2. Instead, you draw 2 parts without replacement from a box of 10 that holds exactly 2 defective ones. Are the two draws independent?
> 3. A computer shows both $0.8^{5000}$ and $0.5^{1600}$ as `0.0`. Which is larger? Use $\ln 0.8 \approx -0.223144$ and $\ln 0.5 \approx -0.693147$.

> [!check]- Answer & Why
>
> 1. $E[X] = np = 1$ and the variance is $np(1-p) = 0.8$. Also, $P(X=1) = 5 \times 0.2 \times 0.8^4 = 0.4096$. The 5 counts the positions where the one defect can occur.
> 2. No. Before any draw, the chance that the second part is defective is $2/10$. If you learn that the first was defective, it becomes $1/9$. Knowing one result changes the other's chance.
> 3. The logs are $5000 \times (-0.223144) \approx -1115.72$ and $1600 \times (-0.693147) \approx -1109.04$. The second is greater (less negative), so **$0.5^{1600}$ is larger**. The log gap of about 6.68 means it is roughly $e^{6.68} \approx 800$ times larger, not 6.68 units larger.

> [!question] Problem 4: A game worth playing?  
> A game pays 0, 10 or 50 points with probabilities 0.70, 0.25 and 0.05.
>
> 1. Write the expected payout as a dot product, then find it and the SD.
> 2. A new version doubles every payout and charges 8 points to play. Find the mean and SD of your net gain.
> 3. Since that mean is positive, are you likely to gain on one play?
> 4. In 20 independent plays, what is the chance you never hit the top prize?

> [!check]- Answer & Why
>
> 1. $E[X] = (0, 10, 50) \cdot (0.70, 0.25, 0.05) = 5$. The variance is $0.70(25) + 0.25(25) + 0.05(2025) = 125$, so the SD is about $11.18$.
> 2. The net gain is $Y = 2X - 8$. Its mean is $2(5) - 8 = 2$ and its SD is $2 \times 11.18 \approx 22.36$. Subtracting 8 moves the center but not the spread.
> 3. No. You lose 8 points with probability 0.70. A rare large prize lifts the mean above zero.
> 4. $0.95^{20} \approx 0.358$. A "1 in 20" prize is **not** guaranteed in 20 plays.

### Novel Transfer Challenge

> [!question] One number for a shaky scale  
> You weigh the same sachet five times and read 8, 9, 10, 12 and 16 grams. You want to replace all five readings with one repeated number $t$.
>
> Treat the readings as the vector $b = (8, 9, 10, 12, 16)$, and use $a = (1, 1, 1, 1, 1)$, so that $t\,a = (t, t, t, t, t)$.
>
> 1. Use projection to find the closest $t\,a$. Which familiar summary is $t$?
> 2. Find the residual $r$. What does $r \cdot a = 0$ say, and how is the length of $r$ related to the SD?
> 3. A friend prefers $t = 10$, the median. Compare the two choices using (i) the sum of squared gaps and (ii) the sum of gaps with minus signs dropped.
> 4. Later you find that the scale always reads 2 grams heavy. Would thousands more readings remove this error?

> [!check]- Answer & Why
>
> 1. $t = \dfrac{b \cdot a}{a \cdot a} = \dfrac{55}{5} = 11$. This is the **mean**: $b \cdot a$ adds the readings and $a \cdot a$ counts them.
> 2. $r = (-3, -2, -1, 1, 5)$. These are the deviations from the mean, and $r \cdot a = 0$ says that they add to zero. Also, $r \cdot r = 40$, so the variance is $40/5 = 8$ and
>
>    $$
>    \text{SD} = \sqrt{8} = \frac{\lVert r\rVert}{\sqrt{5}} \approx 2.83 \text{ grams}
>    $$
> 3. | Choice | Squared gaps | Gaps without signs |
| --- | --- | --- |
| Mean, 11 | **40** | 12 |
| Median, 10 | 45 | **11** |
>
>    Each wins under one measure. Projection uses squared length, so it picks the mean. The extra 5 for the median is $h^2(a \cdot a) = 1^2 \times 5$. "Closest" depends on how you measure distance.
> 4. No. Every reading carries the same 2 gram error, so more readings do not average it away. You would settle more steadily on a value that is 2 grams too high. Subtracting 2 from every reading fixes the mean (11 becomes 9) and leaves the SD unchanged. This correction works because you learned the size of the error, not because you collected more data.
