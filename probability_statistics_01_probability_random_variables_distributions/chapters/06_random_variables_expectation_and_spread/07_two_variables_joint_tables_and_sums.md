## Two Variables: Joint Tables and Sums

### Advance Organizer

**Where you are.** You can describe one random variable with a PMF, a mean $E[X]$ and a variance. This unit handles **two** variables measured on the same trial.

**Refreshers**

- **Does Knowing B Change A?** A is independent of B when $P(A \mid B) = P(A)$, so learning that B happened leaves the chance of A unchanged.
- **Variance and Standard Deviation.** Variance is the probability-weighted average of squared distance from the mean, and standard deviation is its square root.

**Problem solved.** Totals are everywhere: two dice, two delays, two costs. Means of totals are easy to add. Spread is different, because it depends on how the two values behave **together**.

> [!question] Entry Prediction  
> All dice here are fair and six-sided. Game A: roll one die and **double** it. Game B: roll two dice and **add** them.  
> Both totals average 7. Which has the larger variance, or are they equal? Write your answer and one causal reason before continuing.

> [!check]- Answer & Why  
> Game A has the larger variance, exactly twice that of Game B.  
> When you double, a high roll counts twice and nothing can offset it. When you use two dice, a high roll on one is often paired with a middle or low roll on the other, so totals bunch near 7. The next section counts this.

### Concrete-to-Abstract Model

#### 1. Count both games

Let $X$ be the first die and $Y$ the second. There are 36 equally likely outcomes for two rolls. For comparison, Game A is also written out of 36.

| Total $t$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ways for $2X$ | 6 | 0 | 6 | 0 | 6 | 0 | 6 | 0 | 6 | 0 | 6 |
| Ways for $X+Y$ | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |
| $(t-7)^2$ | 25 | 16 | 9 | 4 | 1 | 0 | 1 | 4 | 9 | 16 | 25 |

Multiply each squared distance by its number of ways, add, and divide by 36:

$$
\text{Var}(2X) = \frac{420}{36} \approx 11.67 \qquad \text{Var}(X+Y) = \frac{210}{36} \approx 5.83
$$

#### 2. Cross-check by simulation

Run this. The two printed values should land near 11.67 and 5.83.

```python
import random

def variance(values):
    mean = sum(values) / len(values)
    total = 0
    for v in values:
        total += (v - mean) ** 2
    return total / len(values)

random.seed(1)
doubled = []
summed = []
for trial in range(100000):
    x = random.randint(1, 6)
    y = random.randint(1, 6)
    doubled.append(2 * x)
    summed.append(x + y)

print("doubled:", variance(doubled))
print("summed: ", variance(summed))
```

#### 3. See the structure

A **joint table** lists $P(X = x \text{ and } Y = y)$ for every pair of values. Each pair gets one **cell**.

Compare the table for two dice with the table for one die read twice.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 236" role="img" aria-label="(svg_diagram) Two joint tables with the same margins but different cells">  
<title>(svg_diagram) Same margins, different joint tables</title>  
<g font-family="sans-serif" font-size="13" fill="`#808080`" text-anchor="middle">  
<text x="112" y="20">(svg_diagram) Two dice: X, Y</text>  
<text x="112" y="40">every cell 1/36</text>  
<text x="318" y="20">One die twice: X, X</text>  
<text x="318" y="40">diagonal 1/6, rest 0</text>  
<text x="112" y="218">X: 1 to 6</text>  
<text x="318" y="218">X: 1 to 6</text>  
<text x="22" y="128">Y</text>  
<text x="228" y="128">X</text>  
</g>  
<rect x="40" y="52" width="144" height="144" fill="`#4a7bd0`" fill-opacity="0.3" />  
<g fill="`#d0704a`">  
<rect x="246" y="52" width="24" height="24" />  
<rect x="270" y="76" width="24" height="24" />  
<rect x="294" y="100" width="24" height="24" />  
<rect x="318" y="124" width="24" height="24" />  
<rect x="342" y="148" width="24" height="24" />  
<rect x="366" y="172" width="24" height="24" />  
</g>  
<path stroke="`#808080`" stroke-width="1" fill="none" d="M40 52H184M40 76H184M40 100H184M40 124H184M40 148H184M40 172H184M40 196H184M40 52V196M64 52V196M88 52V196M112 52V196M136 52V196M160 52V196M184 52V196M246 52H390M246 76H390M246 100H390M246 124H390M246 148H390M246 172H390M246 196H390M246 52V196M270 52V196M294 52V196M318 52V196M342 52V196M366 52V196M390 52V196" />  
</svg>

The **margins** are the row totals and column totals, traditionally written in the edges of the table. Each margin is the PMF of one variable on its own.

In **both** pictures every row and every column totals $\tfrac{1}{6}$. The insides are completely different. So the margins alone do not tell you how two variables move together.

#### 4. Independent random variables

$X$ and $Y$ are **independent** when **every** cell equals the product of its two margins:

$$
P(X = x \text{ and } Y = y) = P(X = x) \times P(Y = y) \quad \text{for all } x, y
$$

- For two dice, each cell is $\tfrac{1}{36} = \tfrac16 \times \tfrac16$. All pass. This rests on an explicit assumption: neither roll affects the other.
- For one die read twice, the cell (1, 1) is $\tfrac16$, not $\tfrac1{36}$. One failing cell is a counterexample, so the pair is dependent.

#### 5. The two variance rules

**Scaling.** $\text{Var}(aX) = a^2\,\text{Var}(X)$.

Multiplying by $a$ multiplies the mean by $a$, so every distance from the mean is also multiplied by $a$. Squaring turns that into $a^2$. A shift $+b$ moves values and mean together, so $\text{Var}(aX + b) = a^2\,\text{Var}(X)$.

**Check:** one die has variance $\tfrac{35}{12}$, and $4 \times \tfrac{35}{12} \approx 11.67$. ✓

**Sums.** Let $D = X - E[X]$ and $F = Y - E[Y]$ be the two distances from the means. The total's distance from its mean is $D + F$. Square it and average:

$$
\text{Var}(X+Y) = \text{Var}(X) + 2\,E[DF] + \text{Var}(Y)
$$

$E[DF]$ is the **cross term**: multiply $D \times F$ in each cell, weight by the cell's probability, and add. It is positive when the variables tend to be high together, and negative when one tends to be high while the other is low.

Under independence each cell weight splits into $P(x) \times P(y)$, so the cross term splits too:

$$
E[DF] = \Big(\sum_x P(x)\,d\Big)\Big(\sum_y P(y)\,f\Big) = 0 \times 0
$$

Each bracket is zero because the mean is the balance point. Therefore, **for independent variables**:

$$
\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)
$$

**Check:** $\tfrac{35}{12} + \tfrac{35}{12} \approx 5.83$. ✓

```mermaid
flowchart TD
    J["Joint table: probability in every cell"] --> M["Margins: total each row and column"]
    M --> T{"Does every cell equal row total x column total?"}
    T -->|"Yes, all cells"| I["Independent: add the two variances"]
    T -->|"No, at least one cell"| D["Dependent: find the PMF of X + Y from the cells, then its variance"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: drinks and snacks

Out of 100 customers, $X$ is the number of drinks bought and $Y$ the number of snacks. Each count divided by 100 is a probability.

|  | $Y=0$ | $Y=1$ | $Y=2$ | Row total |
| --- | --- | --- | --- | --- |
| $X=0$ | 30 | 15 | 5 | 50 |
| $X=1$ | 10 | 15 | 25 | 50 |
| Column total | 40 | 30 | 30 | 100 |

**Step 1: read the margins**, because each variable's mean and variance use only its own PMF. $X$ has probabilities 0.5, 0.5. $Y$ has probabilities 0.4, 0.3, 0.3.

**Step 2: means and variances.**

- $E[X] = 0.5$ and $\text{Var}(X) = 0.5(0.25) + 0.5(0.25) = 0.25$
- $E[Y] = 0.3(1) + 0.3(2) = 0.9$
- $\text{Var}(Y) = 0.4(0.81) + 0.3(0.01) + 0.3(1.21) = 0.69$

**Step 3: test independence cell by cell.**

| Cell $(x, y)$ | Row × column | Actual | Match? |
| --- | --- | --- | --- |
| (0, 0) | 0.5 × 0.4 = 0.20 | 0.30 | No |
| (0, 1) | 0.5 × 0.3 = 0.15 | 0.15 | Yes |
| (0, 2) | 0.5 × 0.3 = 0.15 | 0.05 | No |
| (1, 0) | 0.5 × 0.4 = 0.20 | 0.10 | No |
| (1, 1) | 0.5 × 0.3 = 0.15 | 0.15 | Yes |
| (1, 2) | 0.5 × 0.3 = 0.15 | 0.25 | No |

The variables are dependent. Notice that two cells pass anyway, so one matching cell proves nothing.

**Step 4: see the direction with Filter, Then Recount.** Keep only the $X=1$ row: $P(Y=2 \mid X=1) = 25/50 = 0.50$, compared with $P(Y=2) = 0.30$. Knowing about the drink changes the snack probabilities.

Do not flip the condition. Filtering to the $Y=2$ column instead gives $P(X=1 \mid Y=2) = 25/30 \approx 0.83$. It has a different reference whole, so it is a different number.

**Step 5: the total $S = X + Y$.** Add the cells that give the same total.

| $s$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(S=s)$ | 0.30 | 0.15 + 0.10 = 0.25 | 0.05 + 0.15 = 0.20 | 0.25 |

$E[S] = 0.25 + 0.40 + 0.75 = 1.40$, which equals $0.5 + 0.9$. Means add even under dependence.

$$
\text{Var}(S) = 0.30(1.96) + 0.25(0.16) + 0.20(0.36) + 0.25(2.56) = 1.34
$$

But $\text{Var}(X) + \text{Var}(Y) = 0.94$. The gap of 0.40 is twice the cross term: more drinks tends to come with more snacks, which stretches the totals apart.

#### Faded practice: you finish it

|  | $Y=0$ | $Y=1$ | Row total |
| --- | --- | --- | --- |
| $X=0$ | 0.10 | 0.40 | 0.50 |
| $X=1$ | 0.40 | 0.10 | 0.50 |
| Column total | 0.50 | 0.50 | 1.00 |

Given: $E[X] = E[Y] = 0.5$ and $\text{Var}(X) = \text{Var}(Y) = 0.25$.

> [!question] Your steps
>
> 1. Test cell (0, 0) for independence.
> 2. Build the PMF of $S = X + Y$.
> 3. Find $\text{Var}(S)$ and compare it with 0.50. Explain the direction of the gap.
> 4. Find $\text{Var}(3X - 2)$.

> [!check]- Answer & Why
>
> 1. $0.5 \times 0.5 = 0.25$, but the cell is 0.10. One failure is enough: dependent.
> 2. $P(S=0) = 0.10$, $P(S=1) = 0.80$, $P(S=2) = 0.10$.
> 3. $E[S] = 1$, so $\text{Var}(S) = 0.10(1) + 0.80(0) + 0.10(1) = 0.20$. This is **below** 0.50 because a high $X$ usually comes with a low $Y$. They offset each other, and totals bunch at 1.
> 4. $3^2 \times 0.25 = 2.25$. The $-2$ shifts every value and the mean equally, so it adds no spread.

#### Misconception repair

**"Var(X + Y) always equals Var(X) + Var(Y)."** Let $X$ be a die and $Y = 7 - X$. The total is **always 7**, so its variance is 0. Yet $\text{Var}(X) + \text{Var}(Y) \approx 5.83$. The rule needs a justification for the cross term being zero, and independence is one.

**"X + X spreads like two independent copies."** $X$ and $Y$ can have identical PMFs and still be different variables. $X + X$ is $2X$, with variance $4\,\text{Var}(X)$. An independent sum $X + Y$ has variance $2\,\text{Var}(X)$, because the second die can offset the first.

**Boundary: the reverse claim is false.** Variances adding does not prove independence. Let $X$ be $-1, 0, 1$ with equal chances and $Y = X^2$. Then $Y$ is completely determined by $X$, yet the cross term works out to zero. Test independence with the cells, not with variances.

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a classmate why doubling one die spreads totals more than adding two independent dice, even though both average 7.

> [!check]- Answer & Why  
> A good answer says that doubling makes the second amount copy the first, so a high value is always reinforced and a low value too. With independent dice, a high first roll can be paired with any second roll, often a middle or low one. That partial offsetting puts more probability near 7, giving variance 5.83 instead of 11.67.

> [!question] 2. New game  
> Roll a fair die $X$. Separately flip a fair coin, with $Y = 1$ for heads and $0$ for tails. The score is $S = 2X + 10Y$. Find $E[S]$, $\text{Var}(S)$ and the standard deviation. State the assumption you used.

> [!check]- Answer & Why  
> $E[S] = 2(3.5) + 10(0.5) = 12$. Means add with or without independence.  
> Assume the die and coin do not affect each other. Then the variances of $2X$ and $10Y$ add:  
> $\text{Var}(S) = 4 \times \tfrac{35}{12} + 100 \times 0.25 \approx 11.67 + 25 = 36.67$.  
> The standard deviation is $\sqrt{36.67} \approx 6.06$. Add variances first and take the square root last, because standard deviations do not add this way.

> [!question] 3. Two servers, one network  
> $X = 1$ if server A fails today and $Y = 1$ if server B fails, otherwise 0.
>
|  | $Y=0$ | $Y=1$ |
| --- | --- | --- |
| $X=0$ | 0.85 | 0.05 |
| $X=1$ | 0.05 | 0.05 |
>
> A colleague says: "Each fails with probability 0.1, so both fail with probability 0.01, and the variance of the number of failures is $0.09 + 0.09 = 0.18$." Check both claims and name a plausible cause of any error.

> [!check]- Answer & Why  
> The margins are indeed 0.1 each. But $P(\text{both}) = 0.05$, five times the claimed 0.01, so the servers are dependent.  
> $S = X + Y$ takes values 0, 1, 2 with probabilities 0.85, 0.10, 0.05, so $E[S] = 0.2$.  
> $\text{Var}(S) = 0.85(0.04) + 0.10(0.64) + 0.05(3.24) = 0.26$, not 0.18.  
> A **common cause**, such as the shared network going down, would make failures arrive together. The table shows the dependence, but it cannot by itself prove which cause produced it.

### Retention Anchors

**Core primitives**

- A **joint table** gives a probability to every pair of values.
- **Margins** give each variable's own PMF.
- **Independence** means every cell equals row total × column total.

**Causal edges**

- Margins do not determine the inside of the table.
- Scaling by $a$ scales distances by $a$, so variance scales by $a^2$.
- Independence makes the cross term zero, so variances add.
- Moving together makes the cross term positive and the total spread larger. Opposite movement makes it negative and the spread smaller.

**Boundary conditions**

- $E[X+Y] = E[X] + E[Y]$ needs no independence.
- $\text{Var}(aX + b) = a^2\,\text{Var}(X)$ holds for any random variable with a finite list of values.
- $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)$ can fail when the variables move together or in opposite directions.
- Matching variances do not prove independence.
