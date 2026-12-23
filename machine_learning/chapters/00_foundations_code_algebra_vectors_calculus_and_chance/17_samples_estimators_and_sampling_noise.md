## Samples, Estimators and Sampling Noise

### Advance Organizer

**Where this sits.** You can already compute an expectation and a variance when you know every possible value and its probability. In real work you usually don't know them. You see a handful of observed values and have to guess.

**The problem it solves.** You average your data and get 5.5. How far from the truth could that be? Every number you compute from limited data, including any later score for your own predictions, needs an answer to this question.

**Two refreshers.**

- **Claims and counterexamples (ch00.it13):** a general claim needs a proof from stated assumptions, and one valid counterexample is enough to defeat it.
- **Expectation, variance, covariance (ch00.it16):** expectation is the probability-weighted average, variance is the expected squared distance from it, and covariance measures how two quantities move together.

One related term: the **standard deviation** is the square root of the variance. It measures spread in the same units as the data.

### Entry Prediction

> [!question] Entry Prediction  
> A jar holds three tickets marked **2, 4, 9**, so the true average is 5. You draw a ticket, put it back, draw again, and average the two numbers.
>
> 1. There are 9 equally likely ordered pairs. How many of them give an average of exactly 5?
> 2. Suppose averages of 25 draws typically miss 5 by about 0.6. Roughly how large is the typical miss with 100 draws?
>
> Write both answers down before reading on.

> [!check]- Answer & Why
>
> 1. **None.** The averages spread around 5, but no pair lands on it.
> 2. **About 0.3**, not 0.15. The typical miss shrinks with the square root of the number of draws.
>
> The rest of the unit shows why.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: a jar small enough to list everything

The jar is the **population**: the whole source you want to learn about. Its true average is

$$
\mu = \frac{2+4+9}{3} = 5, \qquad \sigma^2 = \frac{(-3)^2 + (-1)^2 + 4^2}{3} = \frac{26}{3} \approx 8.67
$$

A **sample** is the set of values you actually draw. Because you put each ticket back:

- no draw influences another (**independent**), and
- every draw uses the same jar with the same chances (**identically distributed**).

Together this is called an **i.i.d. sample**. Here is every possible sample of size 2:

| First \ Second | 2 | 4 | 9 |
| --- | --- | --- | --- |
| **2** | 2 | 3 | 5.5 |
| **4** | 3 | 4 | 6.5 |
| **9** | 5.5 | 6.5 | 9 |

Each cell is the average of that pair, with probability $1/9$.

**Center of these averages:** they add to 45, and $45/9 = 5$.

**Spread of these averages:** the squared distances from 5 are $9, 4, 0.25, 4, 1, 2.25, 0.25, 2.25, 16$. They add to 39, so the variance is $39/9 = 13/3 \approx 4.33$.

Notice that $13/3$ is exactly half of $26/3$. Averaging **two** draws cut the variance by a factor of **two**.

#### Step 2. Representational: let the computer repeat the draw

Listing every sample stops being practical as $n$ (the number of draws per sample) grows. Instead, draw 100,000 samples and look at their averages.

```python
import numpy as np

tickets = np.array([2.0, 4.0, 9.0])
rng = np.random.default_rng(0)

for n in [4, 16, 64]:
    samples = rng.choice(tickets, size=(100_000, n))  # one sample per row
    means = samples.mean(axis=1)                      # one average per row
    predicted = tickets.std() / np.sqrt(n)
    print(n, round(means.mean(), 3), round(means.std(), 3), round(predicted, 3))
```

This output comes from running the code with NumPy 2.5.4. Other versions may differ slightly in the last digits.

| $n$ | Center of the averages | Spread (standard deviation) | $\sigma/\sqrt{n}$ |
| --- | --- | --- | --- |
| 4 | 5.002 | 1.472 | 1.472 |
| 16 | 5.004 | 0.738 | 0.736 |
| 64 | 4.999 | 0.368 | 0.368 |

The picture below is a **histogram**: each bar's height is the share of samples whose average fell in that range. It is computed from the exact probabilities.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" font-family="sans-serif" font-size="13">  
<title>Spread of the sample mean shrinks as n grows (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" fill="#888">Distribution of the sample mean (svg_diagram)</text>  
<text x="12" y="90" fill="#888">n = 4</text>  
<text x="12" y="108" fill="#888">SE ≈ 1.47</text>  
<rect x="111" y="127.5" width="33" height="2.5" fill="`#4a90d9`" />  
<rect x="146" y="120.1" width="33" height="9.9" fill="`#4a90d9`" />  
<rect x="181" y="115.2" width="33" height="14.8" fill="`#4a90d9`" />  
<rect x="216" y="110.2" width="33" height="19.8" fill="`#4a90d9`" />  
<rect x="251" y="97.9" width="33" height="32.1" fill="`#4a90d9`" />  
<rect x="286" y="100.4" width="33" height="29.6" fill="`#4a90d9`" />  
<rect x="321" y="120.1" width="33" height="9.9" fill="`#4a90d9`" />  
<rect x="356" y="115.2" width="33" height="14.8" fill="`#4a90d9`" />  
<rect x="391" y="100.4" width="33" height="29.6" fill="`#4a90d9`" />  
<rect x="426" y="115.2" width="33" height="14.8" fill="`#4a90d9`" />  
<rect x="461" y="120.1" width="33" height="9.9" fill="`#4a90d9`" />  
<rect x="496" y="120.1" width="33" height="9.9" fill="`#4a90d9`" />  
<rect x="566" y="127.5" width="33" height="2.5" fill="`#4a90d9`" />  
<line x1="110" y1="130" x2="600" y2="130" stroke="#888" />  
<text x="12" y="195" fill="#888">n = 16</text>  
<text x="12" y="213" fill="#888">SE ≈ 0.74</text>  
<rect x="146" y="234.7" width="33" height="0.3" fill="`#4a90d9`" />  
<rect x="181" y="232.4" width="33" height="2.6" fill="`#4a90d9`" />  
<rect x="216" y="221.6" width="33" height="13.4" fill="`#4a90d9`" />  
<rect x="251" y="204.3" width="33" height="30.7" fill="`#4a90d9`" />  
<rect x="286" y="182.6" width="33" height="52.4" fill="`#4a90d9`" />  
<rect x="321" y="186.6" width="33" height="48.4" fill="`#4a90d9`" />  
<rect x="356" y="203" width="33" height="32" fill="`#4a90d9`" />  
<rect x="391" y="219.5" width="33" height="15.5" fill="`#4a90d9`" />  
<rect x="426" y="231.2" width="33" height="3.8" fill="`#4a90d9`" />  
<rect x="461" y="234.2" width="33" height="0.8" fill="`#4a90d9`" />  
<rect x="496" y="234.9" width="33" height="0.1" fill="`#4a90d9`" />  
<line x1="110" y1="235" x2="600" y2="235" stroke="#888" />  
<text x="12" y="300" fill="#888">n = 64</text>  
<text x="12" y="318" fill="#888">SE ≈ 0.37</text>  
<rect x="216" y="339.5" width="33" height="0.5" fill="`#4a90d9`" />  
<rect x="251" y="323.9" width="33" height="16.1" fill="`#4a90d9`" />  
<rect x="286" y="257.4" width="33" height="82.6" fill="`#4a90d9`" />  
<rect x="321" y="257.5" width="33" height="82.5" fill="`#4a90d9`" />  
<rect x="356" y="322.4" width="33" height="17.6" fill="`#4a90d9`" />  
<rect x="391" y="339.2" width="33" height="0.8" fill="`#4a90d9`" />  
<line x1="110" y1="340" x2="600" y2="340" stroke="#888" />  
<line x1="320" y1="35" x2="320" y2="345" stroke="`#e0803a`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="110" y="360" text-anchor="middle" fill="#888">2</text>  
<text x="180" y="360" text-anchor="middle" fill="#888">3</text>  
<text x="250" y="360" text-anchor="middle" fill="#888">4</text>  
<text x="320" y="360" text-anchor="middle" fill="#888">5</text>  
<text x="390" y="360" text-anchor="middle" fill="#888">6</text>  
<text x="460" y="360" text-anchor="middle" fill="#888">7</text>  
<text x="530" y="360" text-anchor="middle" fill="#888">8</text>  
<text x="600" y="360" text-anchor="middle" fill="#888">9</text>  
<text x="355" y="382" text-anchor="middle" fill="#888">value of the sample mean (dashed line: μ = 5)</text>  
</svg>

The center stays at 5. The width halves each time $n$ is multiplied by 4.

#### Step 3. Abstract: the four ideas

```mermaid
flowchart TD
    P["Population: fixed target θ"] -->|random i.i.d. draws| S["Sample: X1 ... Xn"]
    S -->|apply a fixed rule| E["Estimator θ̂"]
    E -->|one run| V["One estimate: a number"]
    E -->|over all possible samples| D["Sampling distribution"]
    D --> B["Center minus θ = bias"]
    D --> W["Squared width = variance"]
    W -->|square root| SE["Standard error"]
```

| Idea | Meaning | Jar example, $n=2$ |
| --- | --- | --- |
| **Target** $\theta$ | The fixed population number you want | $\mu = 5$ |
| **Estimator** $\hat\theta$ | A *rule* that turns a sample into a guess. The sample is random, so the guess is a random variable | "Average the two draws" |
| **Estimate** | The number the rule gave on one particular sample | 5.5 |
| **Sampling distribution** | All values the estimator can take, with their probabilities | The 9-cell table |
| **Bias** | $E[\hat\theta] - \theta$ | $5 - 5 = 0$ |
| **Variance** | $E\big[(\hat\theta - E[\hat\theta])^2\big]$ | $13/3$ |
| **Standard error (SE)** | $\sqrt{\text{variance of the estimator}}$ | $\approx 2.08$ |

The hat in $\hat\theta$ means "a guess at $\theta$". An estimator with zero bias is called **unbiased**.

In real life you get **one** sample. The sampling distribution describes what *could* have happened, and the SE tells you how much your one number depends on the luck of the draw.

### First-Principles Mechanism & Misconceptions

#### Worked proof: the sample mean

**Assumptions:** $X_1, \dots, X_n$ are i.i.d. with mean $\mu$ and finite variance $\sigma^2$. The sample mean is

$$
\bar X = \frac{1}{n}\sum_{i=1}^{n} X_i
$$

**Claim 1: it is unbiased.**

$$
E[\bar X] = \frac{1}{n}\sum_{i=1}^n E[X_i] = \frac{1}{n}\cdot n\mu = \mu
$$

The first step is linearity of expectation. The second uses "identically distributed". Independence was **not** needed.

**Claim 2: its variance is $\sigma^2/n$.**

1. Constants come out squared: $\text{Var}(aS) = a^2\,\text{Var}(S)$, because every distance from the center is multiplied by $a$ and then squared.
2. Expanding the square of a sum gives each term's own variance plus every cross pair:

$$
\text{Var}\Big(\sum_i X_i\Big) = \sum_i \text{Var}(X_i) + \sum_{i \ne j} \text{Cov}(X_i, X_j)
$$

3. Independent draws have covariance 0, so the cross pairs vanish.
4. What remains is $n\sigma^2$. Apply step 1 with $a = 1/n$:

$$
\text{Var}(\bar X) = \frac{1}{n^2}\cdot n\sigma^2 = \frac{\sigma^2}{n}, \qquad \text{SE}(\bar X) = \frac{\sigma}{\sqrt n}
$$

**The causal story:** the total's variance grows like $n$, so its spread grows like $\sqrt n$. Dividing by $n$ leaves a spread of $1/\sqrt n$. High and low draws partly cancel, but not completely.

#### Faded example: a biased estimator

Now estimate the **largest ticket** ($\theta = 9$) with "the larger of my two draws".

> [!question] Fill in the blanks  
> Reading the nine pairs, the larger value is 2 once, 4 three times and 9 five times.
>
> 1. $E[\hat\theta] = (2\cdot 1 + 4\cdot 3 + 9\cdot 5)/9 =$ ____
> 2. Bias $= E[\hat\theta] - 9 =$ ____
> 3. $E[\hat\theta^2] = 457/9$, so the variance is ____
> 4. Why can the bias never be positive here?

> [!check]- Answer & Why
>
> 1. $59/9 \approx 6.56$
> 2. $-22/9 \approx -2.44$
> 3. $457/9 - (59/9)^2 = 632/81 \approx 7.80$
> 4. A sample's maximum can never exceed the population's maximum. It can only hit it or fall short, so on average it falls short. The error has a built-in direction.

#### Bias and variance add up

To score an estimator, ask for its **average squared miss** from the target, $E[(\hat\theta - \theta)^2]$. Write $m = E[\hat\theta]$ and split the miss into two parts:

$$
\hat\theta - \theta = \underbrace{(\hat\theta - m)}_{\text{random scatter}} + \underbrace{(m - \theta)}_{\text{fixed offset}}
$$

Square it and take the expectation. The cross term is $2(m-\theta)\,E[\hat\theta - m] = 0$. Therefore

$$
E[(\hat\theta - \theta)^2] = \text{variance} + \text{bias}^2
$$

For the maximum: $632/81 + 484/81 = 1116/81 \approx 13.8$.

More draws from the same source reduce random scatter. They do **not** automatically remove a fixed offset. For the sample maximum the offset does shrink as $n$ grows, but an estimator such as "sample mean + 1" stays off by 1 forever.

#### Misconception 1: "Unbiased means correct"

> [!question] Predict  
> A classmate says: "The sample mean is unbiased, so my average of 5.5 is the true mean." Is this right? Give evidence from the jar.

> [!check]- Answer & Why  
> **Refute:** with $n=2$ the possible averages are 2, 3, 4, 5.5, 6.5 and 9. The estimator is unbiased, yet it is correct on **zero** of the nine samples.
>
> **Repair:** unbiased describes the *rule averaged over all samples*. It says nothing about the error of your one estimate. Report the SE alongside the estimate.

#### Misconception 2: "Four times the data, a quarter of the error"

> [!question] Predict  
> Your SE is 0.8 with 100 i.i.d. draws. How many draws give an SE of 0.2?

> [!check]- Answer & Why  
> **Refute:** 400 draws give $0.8/\sqrt{4} = 0.4$. That only halves the SE.
>
> **Repair:** you want the SE divided by 4, so you need $4^2 = 16$ times the data: **1,600 draws**. Each extra digit of precision (SE divided by 10) costs 100 times the data.

### From One Sample to a Standard Error

The formula $\sigma/\sqrt n$ needs $\sigma$, which you usually don't know. You estimate it from the same sample.

The tempting rule "average the squared distances from $\bar X$ (divide by $n$)" is **biased low**. On the jar with $n=2$, the pair $(a,b)$ gives $(a-b)^2/4$. Over all nine pairs this averages $13/3$, only **half** of $\sigma^2 = 26/3$.

**Why.** $\bar X$ is computed from the data, so it sits closer to those data than $\mu$ does. Expanding the square shows exactly how much closer:

$$
\sum (X_i - \bar X)^2 = \sum (X_i - \mu)^2 - n(\bar X - \mu)^2
$$

The expectation of the right side is $n\sigma^2 - n\cdot\sigma^2/n = (n-1)\sigma^2$. So dividing by $n-1$ gives an unbiased estimator of $\sigma^2$:

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \bar X)^2, \qquad \widehat{\text{SE}} = \frac{s}{\sqrt n}
$$

In NumPy this is `x.std(ddof=1)`, where `ddof=1` means "divide by $n-1$". The default divides by $n$, which is right when the array *is* the whole population, as `tickets` was above.

A fine point: $s^2$ is unbiased, but $s$ is generally slightly low for $\sigma$, because a square root does not pass through an expectation.

**Worked.** Sample $(2,4,9,9)$: $\bar x = 6$. Squared distances are $16, 4, 9, 9$, totalling 38. So $s^2 = 38/3 \approx 12.67$, $s \approx 3.56$, and $\widehat{\text{SE}} = 3.56/\sqrt4 \approx 1.78$.

> [!question] Faded  
> Sample $(3, 7, 7, 11)$. Find $\bar x$, $s^2$ and $\widehat{\text{SE}}$.

> [!check]- Answer & Why  
> $\bar x = 7$. Squared distances are $16, 0, 0, 16$, so $s^2 = 32/3 \approx 10.67$. Then $s \approx 3.27$ and $\widehat{\text{SE}} \approx 1.63$. Divide by 3 to estimate the spread, then by $\sqrt4$ to get the spread of the *mean*.

### Boundary: When σ/√n Breaks

#### Duplicated rows

Take 4 real draws and copy each one 4 times. You now have 16 rows and no new information.

```python
import numpy as np

tickets = np.array([2.0, 4.0, 9.0])
rng = np.random.default_rng(1)
base = rng.choice(tickets, size=(100_000, 4))   # 4 real draws
rows = np.repeat(base, 4, axis=1)               # each copied 4 times
actual = rows.mean(axis=1).std()
claimed = (rows.std(axis=1, ddof=1) / np.sqrt(16)).mean()
print(round(actual, 3), round(claimed, 3))      # 1.472 0.614
```

The real spread is that of **4** draws. The formula, fed 16 rows, claims an error about 2.4 times too small. Nothing crashes and no warning appears.

#### Grouped rows

Duplication is the extreme case. More often, rows from the same source are merely *similar*: several measurements from one person, or several messages from one sender.

Suppose there are $g$ independent groups of $m$ rows each ($n = gm$), every row has variance $\sigma^2$, and two rows in the same group have correlation $\rho$. Each group contributes $m(m-1)$ ordered cross pairs, each with covariance $\rho\sigma^2$. Putting these into step 2 of the proof gives

$$
\text{Var}(\bar X) = \frac{\sigma^2}{n}\,\big[1 + (m-1)\rho\big]
$$

| Case | Bracket | Meaning |
| --- | --- | --- |
| $\rho = 0$ | 1 | The usual $\sigma^2/n$ |
| $\rho = 1$ | $m$ | Variance is $\sigma^2/g$: each group counts as one row |
| $0 < \rho < 1$ | between 1 and $m$ | Each row adds less than a full row of information |

#### Other conditions to check

| Condition | If it fails |
| --- | --- |
| Independent draws | Positive correlation makes the naive SE too small |
| Draws come from the population you care about | The estimate can be biased, and a tiny SE will not reveal it |
| Draws are with replacement, or the population is huge compared with $n$ | Without replacement from a small population, $\sigma/\sqrt n$ is somewhat too large |
| The variance is finite | The formula has no meaning |

### Contrasting Cases

All four rules below guess $\mu = 5$ from two jar draws.

| Estimator | Bias | Variance | Average squared miss | Lesson |
| --- | --- | --- | --- | --- |
| Sample mean | 0 | 4.33 | 4.33 | Unbiased and uses both draws |
| First draw only | 0 | 8.67 | 8.67 | Unbiased but noisy |
| Sample mean + 1 | 1 | 4.33 | 5.33 | Same scatter, shifted |
| Always say 4 | −1 | 0 | 1.00 | No scatter, but ignores the data |

"Always say 4" scores best **only because the truth happens to be near 4**. If $\mu$ were 20, its squared miss would be 256. Low variance alone is no sign of quality.

**Look-alikes that are not the same thing:**

| Not this | But this |
| --- | --- |
| Standard deviation of the tickets (2.94): spread of **single values**, unaffected by $n$ | Standard error: spread of an **estimator**, which for the mean shrinks with $n$ |
| "5.5": one **estimate**, a fixed number with no variance | "Average the draws": the **estimator**, a random variable |

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> Why is the variance of the sample mean $\sigma^2/n$ and not $\sigma^2/n^2$? Name the assumption that removes the extra terms.

> [!check]- Answer & Why  
> Dividing the sum by $n$ contributes $1/n^2$. The sum itself has variance $n\sigma^2$, one $\sigma^2$ per draw. The product is $\sigma^2/n$. Independence removes the covariance terms. Without it, the sum's variance can be much larger than $n\sigma^2$.

> [!question] 2. Discrimination  
> True or false, with a reason for each.
>
> - (a) Collecting more i.i.d. data shrinks the population's standard deviation.
> - (b) An estimator can be unbiased and still have a large standard error.
> - (c) Duplicating every row makes the sample mean biased.
> - (d) A very small SE shows that the estimate is close to the truth.

> [!check]- Answer & Why
>
> - (a) **False.** $\sigma$ belongs to the population. Only the estimator's spread shrinks.
> - (b) **True.** "First draw only" is an example: centered correctly, widely scattered.
> - (c) **False.** Every original row keeps the same relative weight, so the mean is unchanged. What goes wrong is the *claimed SE*.
> - (d) **False.** SE measures scatter around the estimator's own center. If that center is offset from the truth, you get a precise wrong answer.

> [!question] 3. Novel transfer  
> You estimate the share of spam among messages. Code spam as 1 and other messages as 0, so the share is a sample mean of Bernoulli values with $\sigma^2 = p(1-p)$. You have 400 messages: 10 from each of 40 independent senders. The observed share is 0.30, and within-sender correlation is assumed to be $\rho = 0.2$.
>
> - (a) What SE would you get by wrongly treating the messages as independent?
> - (b) What is the corrected SE?
> - (c) With the same 40 senders but endlessly many messages from each, can the SE approach 0?

> [!check]- Answer & Why  
> Use 0.30 as the estimate of $p$, so $\sigma^2 \approx 0.21$.
>
> - (a) $\sqrt{0.21/400} \approx 0.023$
> - (b) The bracket is $1 + 9(0.2) = 2.8$, so the SE is $\sqrt{0.21 \times 2.8/400} \approx 0.038$. The 400 rows are worth about $400/2.8 \approx 143$ independent ones.
> - (c) **No.** With $n = gm$, the variance is $\sigma^2[1+(m-1)\rho]/(gm)$, which approaches $\sigma^2\rho/g$ as $m$ grows. The SE floor is $\sqrt{0.21 \times 0.2/40} \approx 0.032$. To go lower you need **more senders**.

> [!question] 4. Code it  
> Write `spread_of_means(values, n, reps, seed)` returning the center and standard deviation of `reps` sample means, each from `n` draws with replacement. Add two `assert` self-checks on `values = [0, 0, 10]` with `n=25`.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np

def spread_of_means(values, n, reps, seed):
    rng = np.random.default_rng(seed)
    samples = rng.choice(values, size=(reps, n))
    means = samples.mean(axis=1)
    return means.mean(), means.std()

values = np.array([0.0, 0.0, 10.0])
center, spread = spread_of_means(values, n=25, reps=100_000, seed=0)
assert abs(center - values.mean()) < 0.02
assert abs(spread - values.std() / np.sqrt(25)) < 0.02
```
>
> `axis=1` averages within each sample. `values.std()` keeps the default divisor because `values` is the whole population. The tolerance is needed because a simulation is itself a random estimate.

> [!question] 5. Spiral link: proof or counterexample
>
> - (a) Claim: "Every unbiased estimator has a smaller average squared miss than every biased one." Test it with $0.8\bar X$ on the jar with $n=2$.
> - (b) Two draws each have variance $\sigma^2$ and correlation $\rho$. Derive the variance of their average, and evaluate it at $\rho = 0$ and $\rho = 1$.

> [!check]- Answer & Why
>
> - (a) **False.** The bias is $0.8(5) - 5 = -1$. The variance is $0.64 \times 13/3 \approx 2.77$. The squared miss is about $3.77$, which beats the unbiased mean's $4.33$. A little bias bought a larger drop in variance. This is a counterexample to the universal claim, not proof that shrinking always helps.
> - (b) $\text{Var}\big((X_1+X_2)/2\big) = \frac14(\sigma^2 + \sigma^2 + 2\rho\sigma^2) = \sigma^2(1+\rho)/2$. At $\rho=0$ it is $\sigma^2/2$. At $\rho=1$ it is $\sigma^2$, so the second draw adds nothing.

### Retention Anchors

**Primitives**

- Population: the source. Sample: what you saw.
- Estimator: a rule, and a random variable. Estimate: one number it produced.
- Bias: $E[\hat\theta] - \theta$. Variance: scatter of $\hat\theta$. SE: square root of that variance.
- For i.i.d. draws, $\text{SE}(\bar X) = \sigma/\sqrt n$, estimated by $s/\sqrt n$ with divisor $n-1$ inside $s$.

**Causal edges**

- Random sample → random estimate → sampling distribution.
- Independent draws → covariances vanish → variance of the mean is $\sigma^2/n$.
- Correlated rows (positive) → extra covariance terms → naive SE too small.
- Average squared miss = variance + bias².

**Refuted**

- ~~Unbiased means correct on my sample.~~ It means correct *on average* over samples.
- ~~4× data gives ¼ the SE.~~ It gives ½. A quarter needs 16× the data.
- ~~More rows always mean more information.~~ Copies and near-copies add less than their count suggests.
