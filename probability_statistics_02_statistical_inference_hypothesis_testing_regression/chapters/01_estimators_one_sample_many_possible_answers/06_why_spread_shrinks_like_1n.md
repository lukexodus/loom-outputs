## Why Spread Shrinks Like 1/√n

### Advance Organizer

You already know that an **estimator** (a rule that turns a sample into a guess) gives different answers on different samples. The collection of those answers is its **sampling distribution**, and the standard deviation of that distribution is the **standard error**.

| Step | Question | Status |
| --- | --- | --- |
| Population → sample | Where does data come from? | Known |
| Sample → estimator | How do we guess? | Known |
| Many samples → sampling distribution | How much do guesses vary? | Known, by simulation |
| **Sample size → standard error** | **How fast does the variation shrink as we collect more?** | **This unit** |
| Shape of the sampling distribution | What does its histogram look like? | Next unit |

This answers a practical question: **how much data do you need?**

Three quick refreshers:

- **Brute-force sampling distribution:** draw many samples, compute the estimator on each, and study how those results spread.
- **Independence:** events $A$ and $B$ are independent when learning one does not change the probability of the other, so $P(A \text{ and } B)=P(A)\,P(B)$.
- **Expected value and variance:** the expected value is the probability-weighted average, and the variance is the probability-weighted average squared deviation from it.

| Symbol | Meaning |
| --- | --- |
| $\mu$ ("mu") | population mean |
| $\sigma$ ("sigma") | population standard deviation |
| $\sigma^2$ | population variance |
| $n$ | number of draws in one sample |
| $\bar{x}$ ("x-bar") | mean of one sample |

> [!question] Entry Prediction  
> You roll a fair die 25 times and average the results. Across many repeats of this experiment, the standard error of that average is about 0.34.
>
> Now you average **50** rolls instead. Is the new standard error about **0.17**, **0.24**, or **0.34**? Write down your choice and a reason.

> [!check]- Answer & Why  
> About **0.24**. Doubling the data divides the standard error by $\sqrt{2}\approx1.41$, not by 2.
>
> If you chose 0.17, you used a very natural rule, "twice the data, half the uncertainty". The trace below shows where it fails: **variance** is what follows the simple arithmetic, and standard error is its square root.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one die, then two

One fair die has $\mu = 3.5$.

| Face | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Deviation from 3.5 | −2.5 | −1.5 | −0.5 | 0.5 | 1.5 | 2.5 |
| Squared deviation | 6.25 | 2.25 | 0.25 | 0.25 | 2.25 | 6.25 |

The squared deviations total 17.5, so $\sigma^2 = 17.5/6 = 35/12 \approx 2.917$ and $\sigma \approx 1.708$. We divide by 6 because this describes the die's whole distribution. It is not an estimate from a sample, so Bessel's correction does not apply.

Now roll two dice and **add** them. There are 36 equally likely pairs, with mean sum 7.

| Sum | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Number of pairs | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |
| Squared deviation from 7 | 25 | 16 | 9 | 4 | 1 | 0 | 1 | 4 | 9 | 16 | 25 |

Multiply each column and add: the total is 210. So the variance of the sum is $210/36 = 35/6$.

That is **exactly** $35/12 + 35/12$. The variance doubled.

#### Why it doubled exactly

Call the first die's deviation $a$ and the second's $b$. The sum's deviation is $a+b$, and

$$
(a+b)^2 = a^2 + b^2 + 2ab
$$

Averaged over all 36 pairs, $a^2$ gives $35/12$ and $b^2$ gives $35/12$. What about $ab$, the **cross term**?

Hold $a = 2.5$ and let the second die take all six values:

| $b$ | −2.5 | −1.5 | −0.5 | 0.5 | 1.5 | 2.5 | **Total** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $2.5 \times b$ | −6.25 | −3.75 | −1.25 | 1.25 | 3.75 | 6.25 | **0** |

The row cancels. Every other row cancels too, because independence means each value of $a$ meets the same balanced set of $b$ values. The cross term averages to zero.

#### Representational: a right triangle

You can list the 36 values of $a$ as one vector and the 36 values of $b$ as another. Their dot product is the sum of all the $ab$ products, which is zero. The vectors are **orthogonal**, so their lengths obey Pythagoras. A standard deviation here is a vector's length divided by $\sqrt{36}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 230" width="100%" style="max-width:460px" role="img">  
<title>Independent spreads combine like the sides of a right triangle (svg_diagram)</title>  
<path d="M60 180 L210 180 L210 30 Z" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M195 180 L195 165 L210 165" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="135" y="202" text-anchor="middle" fill="currentColor" font-size="13">die 1 SD = 1.708</text>  
<text x="220" y="108" fill="currentColor" font-size="13">die 2 SD = 1.708</text>  
<text x="125" y="95" text-anchor="end" fill="currentColor" font-size="13">SD of sum = 2.415</text>  
<text x="230" y="222" text-anchor="middle" fill="currentColor" font-size="12">Independent spreads combine as a right triangle (svg_diagram)</text>  
</svg>

The squared sides (variances) add. The sides themselves (standard deviations) do not: $1.708 + 1.708 = 3.416$, but the sum's standard deviation is only 2.415.

#### From the sum to the average

The average of two dice is the sum divided by 2. Dividing every value by 2 divides every deviation by 2, so it divides every **squared** deviation by 4:

$$
\text{Var}(\bar{x}) = \frac{35/6}{4} = \frac{35}{24}\approx 1.458, \qquad \text{standard error} = \sqrt{1.458}\approx 1.208
$$

#### Abstract: the invariant rule

**Variances add for independent draws.** If $X$ and $Y$ are independent random variables with finite variances:

$$
\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)
$$

Now take $n$ independent draws, each with variance $\sigma^2$. Two draws give $2\sigma^2$. A third draw is independent of that running sum, giving $3\sigma^2$. Continuing, the sum of $n$ draws has variance $n\sigma^2$. The average divides the sum by $n$, so it divides the variance by $n^2$:

$$
\text{Var}(\bar{x}) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n}
$$

Take the square root to get the **standard error of the mean**:

$$
\boxed{\text{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}}}
$$

Two forces compete. The sum gets **more** spread out, in proportion to $\sqrt{n}$. Dividing by $n$ shrinks it faster.

| $n$ | SD of the **sum**, $\sigma\sqrt{n}$ | SE of the **average**, $\sigma/\sqrt{n}$ |
| --- | --- | --- |
| 25 | 8.54 | 0.342 |
| 100 | 17.08 | 0.171 |
| 400 | 34.16 | 0.085 |

Each step uses 4 times the data. The sum's spread doubles, and the average's standard error halves.

#### Worked Example: how many rolls for SE = 0.1?

1. **Write the rule**, because it links the target to $n$: $0.1 = \sigma/\sqrt{n}$.
2. **Isolate $\sqrt{n}$**, since that is where the unknown sits: $\sqrt{n} = \sigma/0.1 = 17.08$.
3. **Square both sides** to undo the root: $n = 291.7$.
4. **Round up**, because rolls are whole and 291 would leave the SE slightly above the target: $n = 292$.

#### Faded Example: a three-value spinner

A spinner shows 1, 4, or 7 with equal probability. Spins are independent.

> [!question] Fill the blanks
>
> 1. $\mu = 4$, and the squared deviations are 9, 0, 9, so $\sigma^2 = $ ____.
> 2. The sum of two spins has variance ____.
> 3. The average of two spins has variance ____.
> 4. For 24 spins, $\text{SE}(\bar{x}) = $ ____.
> 5. To halve the answer in step 4, you need ____ spins.

> [!check]- Answer & Why
>
> 1. $\sigma^2 = 18/3 = 6$.
> 2. $6+6 = 12$, because independent variances add.
> 3. $12/4 = 3$, because halving values quarters the variance.
> 4. $\sqrt{6/24} = \sqrt{0.25} = 0.5$.
> 5. **96**. The $n$ sits under a square root, so halving the SE takes 4 times the data: $\sqrt{6/96} = 0.25$.

#### Check the formula by brute force

This script builds sampling distributions the way you did before, then compares them with the formula. The **random seed** makes the run replayable.

```python
import random

def mean(values):
    total = 0
    for v in values:
        total = total + v
    return total / len(values)

def spread(values):
    center = mean(values)
    total = 0
    for v in values:
        total = total + (v - center) ** 2
    return (total / len(values)) ** 0.5

random.seed(7)
sigma = (35 / 12) ** 0.5
repeats = 20000

for n in [1, 4, 16, 64, 256]:
    means = []
    far = 0
    for r in range(repeats):
        sample = []
        for i in range(n):
            sample.append(random.randint(1, 6))
        m = mean(sample)
        means.append(m)
        if abs(m - 3.5) > 0.5:
            far = far + 1
    print(n, round(spread(means), 3), round(sigma / n ** 0.5, 3), far / repeats)
```

A run with this seed prints the numbers in the first four columns:

| $n$ | SE by simulation | SE by formula | Fraction of averages more than 0.5 from 3.5 | Ceiling (explained next) |
| --- | --- | --- | --- | --- |
| 1 | 1.709 | 1.708 | 0.668 | above 1 (says nothing) |
| 4 | 0.849 | 0.854 | 0.475 | above 1 (says nothing) |
| 16 | 0.426 | 0.427 | 0.210 | 0.729 |
| 64 | 0.214 | 0.213 | 0.016 | 0.182 |
| 256 | 0.106 | 0.107 | 0.000 | 0.046 |

| Method | What it needs | What it gives |
| --- | --- | --- |
| Brute force | a population you can draw from repeatedly | the whole histogram of averages, approximately |
| Formula | $\sigma$, $n$, independent draws | the width (SE) only, with no repeated sampling |

We know $\sigma$ here because we built the population ourselves.

#### The Law of Large Numbers

The fourth column is heading toward zero. Here is why it must.

Suppose a fraction $p$ of all possible sample averages lie more than a distance $d$ from $\mu$. Each of those has a squared deviation greater than $d^2$. So they alone contribute at least $p \times d^2$ to the variance:

$$
p\,d^2 \le \frac{\sigma^2}{n} \qquad\Longrightarrow\qquad p \le \frac{\sigma^2}{n\,d^2}
$$

For our die with $d = 0.5$, the ceiling is about $11.67/n$. It is a generous upper limit, not the actual fraction.

**Law of large numbers:** take independent draws from one distribution with mean $\mu$ and finite variance. For any fixed distance $d>0$, however small, the probability that $\bar{x}$ lands more than $d$ from $\mu$ approaches 0 as $n$ grows.

It does **not** promise that every extra draw moves your average closer, or that any particular finite sample is accurate.

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Draws are independent"] --> B["Cross terms average to zero"]
    B --> C["Variance of the sum = n times sigma squared"]
    C --> D["Divide the sum by n: variance divides by n squared"]
    D --> E["Variance of the mean = sigma squared / n"]
    E --> F["SE = sigma / square root of n"]
    E --> G["Far-off fraction is at most sigma squared / (n d squared)"]
    G --> H["Law of large numbers"]
    X["Draws are dependent"] --> Y["Cross terms need not be zero"]
    Y --> Z["This derivation stops here"]
```

#### Misconception 1: "Doubling the sample halves the uncertainty"

**Predict:** this belief says going from 25 to 50 rolls takes the SE from 0.342 to 0.171.

**Refute:** $1.708/\sqrt{50} = 0.242$. The value 0.171 is reached only at $n=100$.

**Repair:** data buys precision at a **square-root** rate.

| To divide the SE by | Multiply the data by |
| --- | --- |
| 2 | 4 |
| 3 | 9 |
| 10 | 100 |

#### Misconception 2: "Later draws compensate for earlier ones"

**Predict:** your first 10 rolls are all sixes. Does the die now owe you some low rolls?

> [!question] Commit first  
> What is the expected value of roll 11? What average do you expect after 1,000 total rolls?

> [!check]- Answer & Why  
> Roll 11 has expected value **3.5**. The die has no memory: independence means past rolls do not change its probabilities.
>
> The first 10 rolls total 60, which is 25 above the expected 35. The other 990 rolls are expected to add $990 \times 3.5$, so the surplus is expected to **stay at 25**. The expected average is $3.5 + 25/1000 = 3.525$.

**Refute:** the surplus does not need to be repaid for the average to settle.

| Total rolls | Expected surplus, given 10 opening sixes | Expected average |
| --- | --- | --- |
| 10 | 25 | 6.000 |
| 20 | 25 | 4.750 |
| 100 | 25 | 3.750 |
| 1,000 | 25 | 3.525 |
| 10,000 | 25 | 3.5025 |

**Repair:** averages settle by **dilution**, not compensation. A fixed surplus is divided by an ever larger $n$.

A separate simulation with a shorter streak agrees: among 20,000 sequences that opened with three sixes, the fourth roll averaged 3.515.

#### Boundary conditions

| Condition | What goes wrong if it fails |
| --- | --- |
| **Independent** draws | Cross terms may not cancel, so $\sigma/\sqrt{n}$ can be far too small or too large. |
| **Finite** variance | $\sigma^2$ must be an actual finite number, or there is nothing to divide by $n$. Dice and finite lists of numbers satisfy this. |
| Same $\mu$ and $\sigma^2$ for each draw | The formula's single $\mu$ and single $\sigma$ no longer describe the data. |
| The estimator is the **mean** | The formula was derived for a sum divided by $n$. It does not automatically apply to the median. |
| No **bias** in measurement | A scale that always reads 2 g heavy gives averages that settle 2 g too high. More data shrinks variance, not this bias. |

Drawing **with replacement** gives independent draws. A simple random sample taken without replacement is not exactly independent, but it is very nearly so when the population is far larger than the sample.

Recall that mean squared error equals variance plus bias squared. Increasing $n$ attacks only the first part in the scale example.

### Contrasting Cases

All four cases involve two values from a fair die and their average. Each single value has variance $35/12$.

| Case | How the second value arises | Cross term | Variance of the sum | SD of the average |
| --- | --- | --- | --- | --- |
| **A. Independent** | a fresh roll | zero | $35/6$ | 1.208 |
| **B. Copy** (non-example) | write down the first roll again | positive | $35/3$ | 1.708 (no improvement) |
| **C. Mirror** (non-example) | 7 minus the first roll | negative | 0 | 0 (always 3.5) |
| **D. Two different independent objects** | a die, then the 1-4-7 spinner | zero | $35/12 + 6$ | 1.493 |

- **A versus B:** both give you two numbers, but B gives no new information. Counting recorded values is not enough.
- **B versus C:** dependence can raise or lower the spread. You cannot assume which.
- **A versus D:** variances add even when the two distributions differ. The shortcut $\sigma/\sqrt{n}$ additionally needs a common $\sigma$, so D has to be added term by term. Its average also estimates the midpoint of two different means.

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Derive $\sigma/\sqrt{n}$ from single independent draws. Say which step uses independence and why the sum and the average behave differently.

> [!check]- Answer & Why  
> For two draws, $(a+b)^2 = a^2+b^2+2ab$. **Independence** makes the average of $ab$ zero, so variances add. Repeating this gives $n\sigma^2$ for the sum. Dividing the sum by $n$ divides the variance by $n^2$, leaving $\sigma^2/n$. The square root gives $\sigma/\sqrt{n}$.
>
> The sum spreads out as $n$ grows. The average narrows because division by $n$ outpaces that growth. In vector language, independent deviations are orthogonal, so squared lengths add.

> [!question] 2. Discrimination  
> For which of these is $\sigma/\sqrt{n}$ justified? Assume $\sigma$ is known.
>
> (a) The mean weight of 40 packages drawn at random with replacement.  
> (b) One sensor reading copied 40 times.  
> (c) The median of 40 independent draws.  
> (d) 10 people each answer the same question 4 times, mostly repeating themselves, and you set $n=40$.

> [!check]- Answer & Why  
> **Only (a).** It is a mean of independent draws.
>
> (b) Copies are completely dependent, so the spread stays at $\sigma$.  
> (c) The derivation is about sums and means, not medians.  
> (d) Repeated answers from one person are dependent, so the 40 values do not supply 40 independent pieces of information.

> [!question] 3. Novel transfer  
> Delivery times have $\sigma = 12$ minutes, and draws are independent. Your study of 36 deliveries has what SE? A manager wants an SE of 0.5 minutes and budgets for "4 times the data, since we need 4 times the precision". Is that enough?

> [!check]- Answer & Why  
> At $n=36$: $12/6 = 2$ minutes.
>
> Going from 2 to 0.5 divides the SE by 4, which needs $4^2 = 16$ times the data: $n = (12/0.5)^2 = 576$. The manager's 144 deliveries would give $12/12 = 1$ minute, only halfway in SE terms.

> [!question] 4. Refute the reasoning  
> After 100 die rolls the average is 4.0. A friend says, "The law of large numbers means low rolls are now due, so the average after 400 rolls should be 3.5." What do you expect, and why?

> [!check]- Answer & Why  
> The surplus is $400 - 350 = 50$. The next 300 rolls are independent with mean 3.5, so the expected surplus stays 50. The expected average after 400 rolls is $3.5 + 50/400 = 3.625$.
>
> It moves toward 3.5 through **dilution**. No low rolls are "due". The law describes what happens to probabilities as $n$ grows and makes no correction to particular past outcomes.

> [!question] 5. Spiral link: replay and brute force  
> You rerun the script with seed 7, then with seed 8, using the same Python version. What happens to the simulated SE column and the formula column? What distribution is the list `means` approximating?

> [!check]- Answer & Why  
> With seed 7 again, the pseudo-random draws replay, so the output matches. With seed 8, the simulated values will generally change slightly because a different finite set of samples is drawn. The formula column is unchanged: it depends only on $\sigma$ and $n$.
>
> `means` approximates the **sampling distribution of the sample mean**. Its standard deviation approximates the standard error.

> [!question] 6. Spiral link: binomial variance  
> In 60 independent die rolls, record 1 for a six and 0 otherwise. Each record has variance $p(1-p)$ with $p=1/6$. What is the variance of the **count** of sixes?

> [!check]- Answer & Why  
> Each record has variance $\frac16 \times \frac56 = \frac{5}{36}$. The count is a sum of 60 independent records, so its variance is $60 \times \frac{5}{36} = \frac{25}{3} \approx 8.33$.
>
> This is the binomial variance $np(1-p)$, obtained by adding variances. You do not divide by $n^2$ because the question asks about a count, not an average.

### Retention Anchors

**Primitives**

- Independent → variances add.
- Sum of $n$ draws: variance $n\sigma^2$.
- Mean of $n$ draws: variance $\sigma^2/n$, standard error $\sigma/\sqrt{n}$.
- Law of large numbers: large misses of $\bar{x}$ become increasingly improbable.

**Causal edges**

- Independence → zero cross term → right-triangle addition of spreads.
- 4 times the data → half the standard error.
- Larger $n$ → a fixed early surplus is diluted.

**Refuted**

- "Twice the data, half the uncertainty." It divides the SE by $\sqrt{2}$.
- "Later draws compensate." Independent draws have no memory.
- "More recorded numbers always means more information." Copies add none.
