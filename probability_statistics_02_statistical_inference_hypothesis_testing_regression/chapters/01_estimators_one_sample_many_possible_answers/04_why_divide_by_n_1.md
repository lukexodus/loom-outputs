## Why Divide by n − 1

### Advance Organizer

**Where you are.** You have judged estimators by bias, variance and mean squared error (MSE). Now you apply that test to one estimator, the spread computed from a sample.

**The problem.** You want the population variance $\sigma^2$, but you only have a sample. You also don't know the population mean $\mu$, so you measure deviations from the sample mean $\bar{x}$. This unit shows what that substitution costs and how to repair it.

**What we need first, and why:**

- **Variance** is the average squared deviation from the mean. It is the quantity we are estimating.
- **Bias** is an estimator's average value over all possible samples minus the true value. It is how we will detect the problem.
- **Independent draws** means one draw does not change the chances for the next. The repair depends on this.

Two short names for this unit: $SS$ ("sum of squares") is the total of the squared deviations from $\bar{x}$, and $n$ is the sample size.

> [!question] Entry Prediction  
> A population holds three equally likely values: 1, 3, 5. Its mean is 3 and its variance is $\sigma^2 = 8/3$.
>
> You draw two values **with replacement** (put the first back before drawing again). You compute the squared deviations from *that sample's own mean* and divide by 2.
>
> Averaged over every possible sample, will the result be above, equal to, or below $8/3$? Write down your guess and a reason.

> [!check]- Answer & Why  
> **Below.** The average is $4/3$, half the true value. The sample mean sits in the middle of the sample you drew, so the sample looks tighter around $\bar{x}$ than around $\mu$. The table below shows this case by case.

### Concrete-to-Abstract Model

#### Concrete: list every possible sample

There are $3 \times 3 = 9$ ordered samples, all equally likely. This is the whole sampling distribution, so no random simulation is needed.

| Sample | $\bar{x}$ | $SS$ | $SS/2$ (divide by $n$) | $SS/1$ (divide by $n-1$) |
| --- | --- | --- | --- | --- |
| 1, 1 | 1 | 0 | 0 | 0 |
| 1, 3 | 2 | 2 | 1 | 2 |
| 1, 5 | 3 | 8 | 4 | 8 |
| 3, 1 | 2 | 2 | 1 | 2 |
| 3, 3 | 3 | 0 | 0 | 0 |
| 3, 5 | 4 | 2 | 1 | 2 |
| 5, 1 | 3 | 8 | 4 | 8 |
| 5, 3 | 4 | 2 | 1 | 2 |
| 5, 5 | 5 | 0 | 0 | 0 |
| **Average** | **3** | **8/3** | **4/3** | **8/3** |

Dividing by $n$ lands low on average. This is the **downward bias of the divide-by-n variance**, and here the bias is $4/3 - 8/3 = -4/3$.

Dividing by $n-1$ lands on $8/3$ on average. Using $n-1$ is called **Bessel's correction**, and the result is written $s^2$:

$$
s^2 = \frac{SS}{n-1}
$$

Note that no single sample gives exactly $8/3$. **Unbiased** describes the average over all samples, not any one answer.

The same enumeration as a script:

```python
population = [1, 3, 5]
total_ss = 0
count = 0
for a in population:
    for b in population:
        mean = (a + b) / 2
        ss = (a - mean)**2 + (b - mean)**2
        total_ss = total_ss + ss
        count = count + 1
print(total_ss / count / 2)   # 1.3333333333333333
print(total_ss / count / 1)   # 2.6666666666666665
```

#### Representational: see where the missing spread went

Treat the sample $(1, 3)$ as a vector, a point in the plane. Replacing both entries with one common number means picking a point on the diagonal line. The closest such point is the projection, $(\bar{x}, \bar{x}) = (2, 2)$. The truth, $(\mu, \mu) = (3, 3)$, is somewhere else on that line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 285" width="100%" style="max-width:420px" role="img">  
<title>Residual, sample mean and true mean form a right triangle (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<path d="M40 20 V260 H300" opacity="0.4" />  
<path d="M40 260 L265 35" stroke-dasharray="5 4" />  
<path d="M85 125 L130 170" stroke-width="3" />  
<path d="M130 170 L175 125" stroke-width="3" />  
<path d="M85 125 H175" stroke-width="3" />  
<path d="M123 163 L130 156 L137 163" />  
</g>  
<g fill="currentColor" font-size="12">  
<circle cx="85" cy="125" r="4" /><circle cx="130" cy="170" r="4" /><circle cx="175" cy="125" r="4" />  
<text x="80" y="112" text-anchor="end">x = (1, 3)</text>  
<text x="138" y="187">(2, 2)</text>  
<text x="182" y="130">(3, 3) truth</text>  
<text x="130" y="116" text-anchor="middle">length² = 4</text>  
<text x="102" y="160" text-anchor="end">SS = 2</text>  
<text x="160" y="160">missed = 2</text>  
<text x="268" y="34">all-equal line</text>  
<text x="290" y="276">first draw</text>  
<text x="46" y="24">second draw</text>  
<text x="40" y="283">Right triangle (svg_diagram)</text>  
</g>  
</svg>

Orthogonality at the closest point gives a right angle, so Pythagoras applies:

$$
\underbrace{\sum (x_i-\mu)^2}_{4} = \underbrace{\sum (x_i-\bar{x})^2}_{SS\,=\,2} + \underbrace{n(\bar{x}-\mu)^2}_{2}
$$

$SS$ can never exceed the squared distance to the truth. It falls short whenever $\bar{x} \neq \mu$.

Averaged over all nine samples, the three terms are $16/3 = 8/3 + 8/3$. The squared distance to the truth averages $2\sigma^2$, but $SS$ keeps only one $\sigma^2$ of it.

```mermaid
flowchart TD
    A["Draw a sample"] --> B["Compute x̄ from that same sample"]
    B --> C["x̄ is the closest common value to the data"]
    C --> D["SS around x̄ is never larger than SS around μ"]
    D --> E["SS / n runs low on average"]
    E --> F["For independent draws, average SS = (n − 1)σ²"]
    F --> G["SS / (n − 1) is unbiased for σ²"]
```

#### Degrees of freedom: why the count is n − 1

Deviations from $\bar{x}$ always add to zero. In the sample $(1, 3)$ they are $-1$ and $+1$. Once you know the first, the second is forced.

With three values, if two deviations are $-4$ and $+1$, the third must be $+3$.

**Degrees of freedom** is the number of values still free to vary after the constraints are applied. Here there are $n$ deviations and one constraint, leaving $n - 1$. In vector terms, the residual vector must be orthogonal to $(1, 1, \dots, 1)$.

This tells you *which* count to expect. The next argument shows that it is exactly right.

#### Abstract: why it works for any n

We need a way to write $SS$ without $\bar{x}$, because $\bar{x}$ is what makes the average awkward. Use the gaps between pairs of data points.

**Step 1.** Call the deviations $d_i = x_i - \bar{x}$. Each gap $x_i - x_j$ equals $d_i - d_j$. Square it and add over all pairs:

$$
\sum_i\sum_j (d_i-d_j)^2 = nSS + nSS - 2\Big(\sum_i d_i\Big)\Big(\sum_j d_j\Big) = 2n\,SS
$$

The last term vanishes because deviations add to zero.

*Check with (1, 3, 5):* the squared gaps over all ordered pairs total 48, and $48 / (2 \times 3) = 8 = SS$.

**Step 2.** Find the average squared gap between two *different, independent* draws. Let $a$ and $b$ be their deviations from $\mu$:

$$
E[(a-b)^2] = E[a^2] + E[b^2] - 2E[ab] = \sigma^2 + \sigma^2 - 0
$$

$E[ab] = 0$ because of independence: whatever $a$ turns out to be, $b$ still averages to zero.

**Step 3.** A point paired with itself has gap 0. That leaves $n(n-1)$ pairs that each average $2\sigma^2$:

$$
E[SS] = \frac{n(n-1)\cdot 2\sigma^2}{2n} = (n-1)\,\sigma^2
$$

So $E[SS/(n-1)] = \sigma^2$. The $n-1$ comes from the pairs that can actually differ.

> [!question] Checkpoint  
> A sample of size 4 has three deviations equal to $2, -5, 1$. Find the fourth, then compute $s^2$.

> [!check]- Answer & Why  
> The fourth is $+2$, because the deviations must add to zero. $SS = 4 + 25 + 1 + 4 = 34$, so $s^2 = 34/3 \approx 11.33$. All four squares go into $SS$. The divisor is 3 because only three deviations were free.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Task:** for the sample $(2, 4, 9)$, estimate the population variance, assuming independent draws and unknown $\mu$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Mean | $(2+4+9)/3 = 5$ | $\mu$ is unknown, so $\bar{x}$ stands in |
| 2. Deviations | $-3, -1, 4$ | They add to 0, which checks step 1 |
| 3. $SS$ | $9+1+16 = 26$ | Squaring stops signs from cancelling |
| 4. Divide | $26/2 = 13$ | Two free deviations |

#### Faded example

> [!question] Complete the enumeration  
> The population is 0 and 6, equally likely, so $\mu = 3$ and $\sigma^2 = 9$. Take all samples of size 2 with replacement.
>
| Sample | $\bar{x}$ | $SS$ |
| --- | --- | --- |
| 0, 0 | 0 | 0 |
| 0, 6 | 3 | 18 |
| 6, 0 | ? | ? |
| 6, 6 | ? | ? |
>
> Find the average of $SS/n$ and the average of $SS/(n-1)$.

> [!check]- Answer & Why  
> The missing rows are $(3, 18)$ and $(6, 0)$. Average $SS = 36/4 = 9$.
>
> Dividing by 2 gives $4.5$, which is biased low. Dividing by 1 gives $9 = \sigma^2$.
>
> The two matching-value samples report zero spread even though the population has spread. The unbiased divisor makes the other two samples large enough to balance them on average.

#### Misconception 1: "n − 1 is an arbitrary convention"

Test other divisors on the population 1, 3, 5:

| Divide $SS$ by | Average result | Matches $8/3$? |
| --- | --- | --- |
| $1 = n-1$ | $8/3$ | Yes |
| $2 = n$ | $4/3$ | No |
| $3 = n+1$ | $8/9$ | No |

Once you require zero bias (with independent draws), the divisor is **forced**.

Requiring zero bias is still a choice. Compare MSE in this example:

| Estimator | Bias² | Variance | MSE |
| --- | --- | --- | --- |
| $SS/(n-1)$ | 0 | $80/9$ | $80/9 \approx 8.89$ |
| $SS/n$ | $16/9$ | $20/9$ | $4$ |

Here the biased estimator has the smaller MSE. "Unbiased" does not mean "best by every measure."

#### Misconception 2: "s² is unbiased, so s is too"

> [!question] Predict, then compute  
> Using the last column of the nine-sample table, take square roots to get $s$. Is the average of $s$ equal to $\sigma = \sqrt{8/3} \approx 1.633$?

> [!check]- Answer & Why  
> The nine values of $s$ are: 0 (three times), $\sqrt{2}$ (four times) and $\sqrt{8}$ (twice).
>
> $$
> E[s] = \frac{4\sqrt{2} + 2\sqrt{8}}{9} = \frac{8\sqrt{2}}{9} \approx 1.257
> $$
>
> That is **below** 1.633. Averaging and square-rooting cannot be swapped. Apply the definition of variance to $s$ itself:
>
> $$
> \text{Var}(s) = E[s^2] - (E[s])^2 \ge 0
> $$
>
> So $(E[s])^2 \le E[s^2] = \sigma^2$, which means $E[s] \le \sigma$. Equality needs $s$ to be the same for every sample. Bessel's correction removes the bias in $s^2$, **not** in $s$.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences, explain to someone why $SS/n$ runs low. Then say what "one degree of freedom is lost" means.

> [!check]- Answer & Why  
> The sample mean is calculated from the same data and is the closest common value to them. So deviations from $\bar{x}$ are, in total squared size, never larger than deviations from $\mu$, and usually smaller.
>
> One degree of freedom is lost because the deviations must add to zero. After $n-1$ of them are known, the last is fixed.
>
> A complete answer names the *reuse of the data*. "Because the formula says n − 1" explains nothing.

> [!question] 2. New sampling method  
> Draw two values from 1, 3, 5 **without** replacement. Compute the average of $s^2$ over the three possible pairs. Is it unbiased for $\sigma^2 = 8/3$? Which step of the argument breaks?

> [!check]- Answer & Why  
> The pairs $(1,3), (1,5), (3,5)$ give $s^2 = 2, 8, 2$. The average is $4$, which is **too high**.
>
> Independence fails: removing a value changes what can be drawn next. So $E[ab]$ is no longer zero. Here it is $-4/3$, because the two draws are forced to differ. Bessel's correction is not a universal repair.

> [!question] 3. New information  
> Suppose $\mu = 3$ is *known*, and your two independent draws are both 1. A classmate says $s^2 = 0$, so the estimated spread is zero. Give a better unbiased estimate and justify the divisor.

> [!check]- Answer & Why  
> Measure from the known mean and divide by $n$:
>
> $$
> \frac{(1-3)^2 + (1-3)^2}{2} = 4
> $$
>
> No mean was fitted to the data, so the deviations from $\mu$ have no forced sum. Both are free. Each squared deviation averages $\sigma^2$, so their average is unbiased.
>
> The classmate's $s^2 = 0$ is a correct calculation of $s^2$, but it ignores useful information.

**Ready to move on** when you can do all three and explain each divisor in your own words. If question 1 is hard, revisit the triangle diagram. If question 2 is hard, revisit Step 2 of the general argument.

### Retention Anchors

**Core primitives**

- $SS = \sum (x_i - \bar{x})^2$
- $s^2 = SS/(n-1)$, using Bessel's correction
- Degrees of freedom: $n$ deviations minus 1 constraint

**Causal edges**

- Fitting $\bar{x}$ to the data → deviations look too small → $SS/n$ is biased low
- Independent draws → $E[SS] = (n-1)\sigma^2$ → $s^2$ is unbiased
- Square root after averaging differs from averaging square roots → $s$ is generally biased low

**Boundary conditions**

| Situation | What applies |
| --- | --- |
| Independent draws, $\mu$ unknown, $n \ge 2$ | $SS/(n-1)$ is unbiased for $\sigma^2$ |
| $\mu$ known | Deviate from $\mu$ and divide by $n$ |
| Your list *is* the whole population | Divide by the population size; nothing is being estimated |
| $n = 1$ | $s^2$ is undefined, since one value shows no spread |
| Draws are not independent | The unbiasedness guarantee no longer follows |
| Goal is smallest MSE | $n-1$ is not automatically the best divisor |

**In code:** check which divisor a function uses. In Python's `statistics` module, `variance` divides by $n-1$ and `pvariance` divides by $n$.
