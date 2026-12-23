## Standard Error from One Sample

### Advance Organizer

**Goal.** You have **one** sample. You want to say how far its mean or proportion would typically move if you had drawn a different sample. You will compute that number by hand and check it against a simulation where the truth is known.

**What you already have**

- **Standard error (SE):** the standard deviation of an estimator's sampling distribution, which you built by brute force in ch01.it02.
- **Why divide by $n-1$ (ch01.it04):** dividing squared deviations by $n$ makes the sample variance too small on average, and $n-1$ corrects that.
- **Central limit theorem (ch01.it07):** for independent draws with finite variance, sample means pile up in a roughly bell-shaped curve with spread $\sigma/\sqrt{n}$ as $n$ grows.

**The new problem.** $\sigma/\sqrt{n}$ needs $\sigma$, the population standard deviation. In real work you don't know it.

**When this procedure applies.** You have a simple random sample, the draws are independent (or close to it), and you are estimating a mean or a proportion.

Two symbols to learn first:

- $p$ is the true proportion of "yes" in the population.
- $\hat p$ (read "p-hat") is the proportion of "yes" in your sample. A hat means "estimated from data."

> [!question] Entry Prediction  
> (a) You measured 9 waiting times once, so you have one mean. Standard error describes how means vary across samples. Can one sample tell you anything about that?
>
> (b) You ask 20 people and none say "yes." A formula reports a standard error of 0. Does that mean the true proportion is certainly 0?

> [!check]- Answer & Why  
> (a) **Yes, approximately.** The spread of means is tied to the spread of individuals by $\sigma/\sqrt{n}$. Your one sample contains 9 individuals, so it gives a rough reading of the spread of individuals.
>
> (b) **No.** If the true proportion were 0.05, the chance that 20 independent people all say "no" is $0.95^{20} \approx 0.358$. That happens more than a third of the time. The 0 comes from the sample having no variety, not from the population having none.

### Conceptual Why + Worked Example

#### The plug-in principle

The **plug-in principle** says: when a formula needs an unknown population quantity, put in the same quantity computed from your sample.

| Formula needs (parameter) | Plug in (statistic) | Result |
| --- | --- | --- |
| $\sigma$ | $s$, the sample SD with $n-1$ | **Estimated standard error** $s/\sqrt{n}$ |
| $p$ | $\hat p$ | **Standard error of a proportion**, estimated: $\sqrt{\hat p(1-\hat p)/n}$ |

Why is this reasonable? A random sample tends to resemble its population, and by the law of large numbers the resemblance improves as $n$ grows. "Tends to" matters: the plugged-in value is a statistic, so it changes from sample to sample.

```mermaid
flowchart TD
    P["Population with unknown sigma or p"]
    P -->|"draw ONE sample of size n"| S["Your sample"]
    S -->|"compute"| E["s or p-hat"]
    E -->|"plug in"| H["Estimated SE, changes with the sample"]
    P -->|"visible only in a simulation"| T["True SE, one fixed number"]
    H -.->|"check against"| T
```

#### Worked example 1: a mean

Nine waiting times in minutes (chosen so the arithmetic comes out clean):

$$
4,\ 6,\ 7,\ 9,\ 12,\ 15,\ 15,\ 18,\ 22
$$

**Step 1: mean.** $\bar x = 108/9 = 12$.  
*Why:* spread is measured around the center, so we need the center first.

**Step 2: squared deviations.**

| $x$ | 4 | 6 | 7 | 9 | 12 | 15 | 15 | 18 | 22 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x-\bar x$ | −8 | −6 | −5 | −3 | 0 | 3 | 3 | 6 | 10 |
| squared | 64 | 36 | 25 | 9 | 0 | 9 | 9 | 36 | 100 |

The squares add to $288$.  
*Why:* squaring stops positive and negative deviations from cancelling.

**Step 3: sample SD.** $s^2 = 288/8 = 36$, so $s = 6$ minutes.  
*Why $8$:* the deviations are taken from the sample's own mean, which makes them too small on average. This is Bessel's correction.

**Step 4: estimated SE.** $s/\sqrt{9} = 6/3 = 2$ minutes.  
*Why $\sqrt n$:* variances of independent draws add, so the variance of the mean is $\sigma^2/n$. The square root returns us to minutes.

**Step 5: say what it means.**

- $s = 6$: an individual wait is typically about 6 minutes from the average.
- $\text{SE} = 2$: a mean of 9 waits is typically off from the true mean by roughly 2 minutes. This is an estimate.

#### Worked example 2: a proportion

In a simple random sample of 100 residents from a large town, 36 say "yes."

**Step 1.** $\hat p = 36/100 = 0.36$.  
*Why:* if you code yes as 1 and no as 0, the proportion is just the sample mean.

**Step 2.** $\hat p(1-\hat p) = 0.36 \times 0.64 = 0.2304$.  
*Why:* a Bernoulli (single yes/no) variable has variance $p(1-p)$ (ch00.it07). We plug in $\hat p$.

**Step 3.** $\sqrt{0.2304/100} = 0.048$.  
*Why:* this is the same "SD divided by $\sqrt n$" rule, applied to zeros and ones.

So a sample of this size typically misses $p$ by about 4.8 percentage points.

#### Check it against simulated truth (run this)

Here we build the population ourselves, so the true SE is known. Run it with Python 3.

```python
import math
import random

random.seed(7)

# 100,000 waiting times with a long right tail (the recipe's details don't matter)
population = [random.gammavariate(4, 3) for _ in range(100_000)]

def mean(xs):
    return sum(xs) / len(xs)

def spread(xs, divide_by):
    m = mean(xs)
    return math.sqrt(sum((x - m) ** 2 for x in xs) / divide_by)

sigma = spread(population, len(population))     # truth
print("true mean", round(mean(population), 3), "true sd", round(sigma, 3))

for n in [9, 100]:
    means = []
    estimated_ses = []
    for _ in range(10_000):
        sample = random.sample(population, n)   # simple random sample
        means.append(mean(sample))
        estimated_ses.append(spread(sample, n - 1) / math.sqrt(n))

    print("n =", n)
    print("  true SE, formula      ", round(sigma / math.sqrt(n), 3))
    print("  true SE, brute force  ", round(spread(means, len(means)), 3))
    print("  first five estimates  ", [round(v, 2) for v in estimated_ses[:5]])
    ordered = sorted(estimated_ses)
    print("  10th / 50th / 90th pct",
          [round(ordered[i], 2) for i in (1000, 5000, 9000)])
    print("  average estimate      ", round(mean(estimated_ses), 3))

# Proportions: true p = 0.05, samples of 20 people
p, n = 0.05, 20
p_hats = []
for _ in range(10_000):
    yes = sum(1 for _ in range(n) if random.random() < p)
    p_hats.append(yes / n)
zero = sum(1 for v in p_hats if v == 0) / len(p_hats)
print("proportion: true SE", round(math.sqrt(p * (1 - p) / n), 4))
print("  brute force SE", round(spread(p_hats, len(p_hats)), 4))
print("  share of samples with estimated SE exactly 0:", zero)
```

#### Read the output

The true mean is 11.982 and the true SD is 6.008.

| Quantity | $n=9$ | $n=100$ |
| --- | --- | --- |
| True SE, formula | 2.003 | 0.601 |
| True SE, brute force | 1.986 | 0.600 |
| First five estimated SEs | 2.04, 2.06, 1.38, 1.52, 1.64 | 0.58, 0.62, 0.53, 0.65, 0.55 |
| 10th to 90th percentile of estimates | 1.20 to 2.71 | 0.53 to 0.67 |
| Average estimate | 1.908 | 0.598 |

**Misconception: "The standard error I computed is the true one."** It is not. There is one true SE for a given population and $n$, but every sample hands you a different estimate of it. At $n=9$, one estimate in ten is below 1.20 and one in ten is above 2.71, while the truth is about 2.00. At $n=100$ the estimates cluster much more tightly.

The average estimate also sits a little low. Although $s^2$ is unbiased for $\sigma^2$, taking its square root brings back a small downward bias.

For the proportion, the true SE is 0.0487, yet **35.3%** of samples reported exactly 0. That is close to the exact value, $0.95^{20} \approx 0.358$.

### Faded Example

> [!question] Faded A: a mean  
> A sample has $n=16$, $\bar x = 50$, and squared deviations adding to $960$.
>
> 1. (Given) The squared deviations are already summed: $960$.
> 2. $s^2 = 960 / \_\_\_ = \_\_\_$
> 3. $s = \_\_\_$
> 4. Estimated SE $= \_\_\_ / \_\_\_ = \_\_\_$

> [!check]- Answer & Why  
> $s^2 = 960/15 = 64$, so $s = 8$. Estimated SE $= 8/\sqrt{16} = 8/4 = 2$.
>
> Divide by 15 to estimate the population variance. Then divide by $\sqrt{16}$ to move from the spread of individuals to the spread of means. These are two different divisions with two different jobs.

> [!question] Faded B: a proportion  
> 80 of 400 sampled households own a generator.
>
> 1. $\hat p = \_\_\_$
> 2. $\hat p(1-\hat p) = \_\_\_$
> 3. Estimated SE $= \sqrt{\_\_\_ / \_\_\_} = \_\_\_$

> [!check]- Answer & Why  
> $\hat p = 0.2$, the product is $0.2 \times 0.8 = 0.16$, and SE $= \sqrt{0.16/400} = 0.02$.
>
> The divisor is the number of households asked (400), not the number who said yes (80). The SE describes how $\hat p$ varies across samples of 400.

> [!question] Faded C: audit a line of code  
> A colleague writes `se = spread(sample, n - 1) / n`. What is wrong, and is the result too big or too small when $n = 100$?

> [!check]- Answer & Why  
> The divisor should be `math.sqrt(n)`. Dividing by 100 instead of 10 makes the SE **10 times too small**. Independent variances add, so it is the *variance* of the mean that shrinks like $1/n$. The SE is its square root and shrinks like $1/\sqrt n$.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $\hat p = 0$ or $1$ | Formula returns 0 | Report the count and $n$. Do not report certainty. |
| $n = 1$ | $s$ requires dividing by 0 | One value carries no information about spread. |
| Dependent draws | $n$ overstates your information, usually making SE too small when similar values travel together | Use the effective sample size. |
| Strong skew, small $n$ | Many samples miss the tail, so $s$ is often too low | Treat the SE as rough. |
| Heavy tails with no mean | $s/\sqrt n$ still prints a number, but it describes nothing stable | Do not use it for a mean. |
| Biased sampling | SE measures sample-to-sample wobble only | Fix the sampling. A larger $n$ will not remove the bias. |

#### Why zero is misleading

**Misconception: "A standard error of zero means certainty."** The plug-in step assumes the sample resembles the population. When every answer in your sample is "no," plugging in $\hat p = 0$ amounts to assuming that "yes" is impossible. The formula then returns your assumption back to you.

#### A small difference you may see in code

For yes/no data, computing $s/\sqrt n$ on the zeros and ones gives $\sqrt{\hat p(1-\hat p)/(n-1)}$. In worked example 2 that is 0.0482 instead of 0.0480. The gap comes from $n-1$ versus $n$ and shrinks as $n$ grows. This unit uses $n$ for proportions.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Problem 1  
> A simple random sample gives the values $3, 7, 7, 11$. Find $\bar x$, $s$ and the estimated SE. How much should you trust that SE?

> [!check]- Answer & Why  
> $\bar x = 7$. Squared deviations are $16, 0, 0, 16$, which add to $32$. So $s^2 = 32/3 \approx 10.67$, $s \approx 3.27$, and SE $\approx 3.27/2 = 1.63$.
>
> Trust it only roughly. With 4 values, a different sample could easily give a much larger or smaller $s$.

> [!question] Problem 2  
> In a simple random sample of 60 customers from a very large customer list, 9 report a billing error. Compute the estimated SE and state what it describes.

> [!check]- Answer & Why  
> $\hat p = 9/60 = 0.15$. SE $= \sqrt{0.15 \times 0.85/60} \approx 0.046$.
>
> It estimates how much $\hat p$ would typically vary across samples of 60, about 4.6 percentage points. It does not describe how much individual customers differ, and it is not a guaranteed limit on the error.

> [!question] Transfer 1: "zero defects, zero uncertainty"  
> A report says: "We tested 30 randomly chosen chips from a large batch and found no defects. The standard error is 0, so the batch is certainly defect-free." What can the evidence support?

> [!check]- Answer & Why  
> It supports: "No defects were observed in 30 chips."
>
> It does not support "the defect rate is 0." With independent draws, a 5% defect rate gives no defects with probability $0.95^{30} \approx 0.215$. A 2% rate does so with probability $0.98^{30} \approx 0.545$, more often than not. Both are quite compatible with what was seen.

> [!question] Transfer 2: 200 answers, 20 households  
> A survey collects 200 answers from 20 randomly chosen households of 10 people each. Everyone in a household gives the same answer, and $\hat p = 0.5$. A script uses $n=200$. What should you use, and how much does it matter?

> [!check]- Answer & Why  
> There are only 20 independent pieces of information, so the effective sample size is 20.
>
> - With $n=200$: $\sqrt{0.25/200} \approx 0.035$.
> - With $n=20$: $\sqrt{0.25/20} \approx 0.112$.
>
> The script's SE is more than three times too small. Copying one person's answer nine times adds rows but no information.

### Retention Anchors

**Decision triggers**

- Estimating a **mean** from one sample: $s/\sqrt n$.
- Estimating a **proportion**: $\sqrt{\hat p(1-\hat p)/n}$.
- Before either one, ask whether the sample was random and the draws independent.

**Invariants**

- SD describes individuals. SE describes an estimator across samples.
- A computed SE is itself an estimate and has its own sampling distribution.
- For the same population, 4 times as many independent draws cuts the true SE in half.

**Error traps**

- Dividing by $n$ instead of $\sqrt n$.
- Reading SE = 0 as certainty.
- Counting rows instead of independent pieces of information.
- Expecting a small SE to repair a biased sample.
