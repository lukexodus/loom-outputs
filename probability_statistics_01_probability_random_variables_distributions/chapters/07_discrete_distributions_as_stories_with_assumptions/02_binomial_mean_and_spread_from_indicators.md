## Binomial Mean and Spread From Indicators

### Advance Organizer

**Goal.** By the end you can do three things by hand:

- Derive the mean $np$ and the variance $np(1-p)$ of a success count.
- Predict a typical range of counts.
- Say which assumption each step needs.

**Refreshers**

- **Linearity and indicator counting:** an indicator $I$ is 1 if the event happens and 0 if not, so a count is a sum of indicators, and the expectation of a sum is the sum of the expectations.
- **Joint tables and sums:** a joint table gives the probability of each pair of values, and for *independent* random variables, the variance of their sum is the sum of their variances.
- **Binomial setting:** $X$ counts successes in a fixed number $n$ of independent trials with the same success probability $p$, and $P(X=k)=C(n,k)\,p^k(1-p)^{n-k}$.

**When this procedure applies.** You want the center and spread of a success count without adding up all $n+1$ bars of the PMF. "Success" only means *the thing being counted*. It can be something bad, such as a timeout.

> [!question] Entry Prediction  
> A program sends 100 requests. Each times out with probability $0.2$.
>
> 1. If the requests are independent, how often is the timeout count **exactly** 20: nearly always, about half the time, or about 1 run in 10?
> 2. Now suppose all requests share one network link that is sometimes bad and sometimes good, while each request *still* times out 20% of the time overall. What changes: the average count, the spread, both, or neither?
>
> Write down both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **About 1 run in 10** (the exact value is about $0.099$). The value 20 is the center, but the nearby counts 18, 19, 21 and 22 also get substantial probability.
> 2. **The average stays at 20, but the spread can change enormously.** Averages of indicators add whether or not the trials affect each other. Spread depends on whether the trials tend to succeed or fail *together*.

### Conceptual Why + Worked Example

#### Step 1: One trial, two rows

Take one request. Let $I=1$ if it times out and $I=0$ if not, with $p=0.2$.

Picture 1,000 such requests in natural frequencies: 200 give a 1 and 800 give a 0. The average value is $200/1000 = 0.2$. We call this mean $\mu$ (the Greek letter "mu").

| Value of $I$ | Probability | Value × probability | Squared deviation $(I-\mu)^2$ | Squared deviation × probability |
| --- | --- | --- | --- | --- |
| 1 (timeout) | 0.2 | 0.2 | $(1-0.2)^2 = 0.64$ | 0.128 |
| 0 (no timeout) | 0.8 | 0 | $(0-0.2)^2 = 0.04$ | 0.032 |
| **Total** | 1 | **mean = 0.2** |  | **variance = 0.16** |

Notice that $0.16 = 0.2 \times 0.8$. This is not a coincidence. Replace $0.2$ with $p$:

| Value of $I$ | Probability | Squared deviation |
| --- | --- | --- |
| 1 | $p$ | $(1-p)^2$ |
| 0 | $1-p$ | $p^2$ |

The mean is $E[I] = 1\cdot p + 0\cdot(1-p) = p$. The variance is the weighted average of the squared deviations:

$$
\operatorname{Var}(I) = (1-p)^2p + p^2(1-p) = p(1-p)\big[(1-p)+p\big] = p(1-p)
$$

A single success/failure (Bernoulli) trial therefore has **mean $p$** and **variance $p(1-p)$**.

**Sanity check.** If $p=0$ or $p=1$, the variance is 0, because the result never changes.

#### Step 2: Add $n$ copies

The count is a sum of one indicator per request:

$$
X = I_1 + I_2 + \dots + I_n
$$

**Mean.** By linearity, which needs no independence:

$$
E[X] = E[I_1]+\dots+E[I_n] = np
$$

**Variance.** *Because the trials are independent*, their variances add:

$$
\operatorname{Var}(X) = \operatorname{Var}(I_1)+\dots+\operatorname{Var}(I_n) = np(1-p)
$$

**Standard deviation** (back in units of "requests"):

$$
\sigma = \sqrt{np(1-p)}
$$

#### Step 3: Why independence matters, in the smallest case

Take $n=2$ and $p=0.2$. Compare independent requests with "copied" requests, where the second always does what the first does.

| Independent | $I_2=0$ | $I_2=1$ |  | Copied | $I_2=0$ | $I_2=1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $I_1=0$ | 0.64 | 0.16 |  | $I_1=0$ | 0.80 | 0 |
| $I_1=1$ | 0.16 | 0.04 |  | $I_1=1$ | 0 | 0.20 |

Both tables have the same margins: each request times out with probability 0.2.

| Count $X$ | 0 | 1 | 2 | Mean | Variance |
| --- | --- | --- | --- | --- | --- |
| Independent | 0.64 | 0.32 | 0.04 | 0.4 | $0.32 = 2(0.16)$ |
| Copied | 0.80 | 0 | 0.20 | 0.4 | $0.64 = 4(0.16)$ |

For the copied pair, $X = 2I_1$, so the scaling rule gives $\operatorname{Var}(X) = 2^2(0.16)$. The mean is unchanged, while the variance doubles.

#### Step 4: Predict a typical range for $n=100$

| Move | Calculation | Why |
| --- | --- | --- |
| Check assumptions | $n=100$ fixed, $p=0.2$ each, independent (assumed) | The variance step depends on all of these |
| Center | $\mu = 100(0.2) = 20$ | Add 100 indicator means |
| Variance | $100(0.2)(0.8) = 16$ | Add 100 indicator variances |
| Spread | $\sigma = \sqrt{16} = 4$ | Return to count units |
| Typical range | $20 \pm 2(4)$, so **12 to 28** | Counts within about 2 standard deviations are treated as ordinary |

"Mean ± 2 standard deviations" is a **working yardstick**. It does not promise a fixed percentage for every distribution. Here, adding the PMF bars from 12 through 28 gives about $0.967$.

**Refuting "the count will almost always be exactly $np$."** Here $P(X=20)\approx 0.099$, so about 9 runs in 10 give some other count. The mean is the balance point of the distribution, not a promised result.

#### Step 5: Simulate it, then break independence

This revisits **shared causes**: trials can be independent *inside* each condition and dependent *overall*. In the second experiment, one draw per batch makes the link bad ($p=0.35$) or good ($p=0.05$), each with probability 0.5. Each request's overall timeout probability is still

$$
0.5(0.35) + 0.5(0.05) = 0.2
$$

```mermaid
flowchart TB
    subgraph A["Independent requests"]
        D1["own chance, p = 0.2"] --> I1["I1"]
        D2["own chance, p = 0.2"] --> I2["I2"]
        D3["own chance, p = 0.2"] --> I3["... I100"]
        I1 --> X1["X = sum of indicators"]
        I2 --> X1
        I3 --> X1
    end
    subgraph B["Shared link condition"]
        L["one link state: bad or good"] --> J1["I1"]
        L --> J2["I2"]
        L --> J3["... I100"]
        J1 --> X2["X = sum of indicators"]
        J2 --> X2
        J3 --> X2
    end
```

```python
import random

def one_batch(n, p):
    count = 0                      # running sum of indicators
    for i in range(n):
        if random.random() < p:    # this request's indicator is 1
            count = count + 1
    return count

def shared_cause_batch(n):
    if random.random() < 0.5:      # ONE draw decides the link for the whole batch
        return one_batch(n, 0.35)  # bad link
    return one_batch(n, 0.05)      # good link

def report(name, counts):
    runs = len(counts)
    mean = sum(counts) / runs
    total = 0
    for x in counts:
        total = total + (x - mean) ** 2
    variance = total / runs
    inside = 0
    for x in counts:
        if 12 <= x <= 28:
            inside = inside + 1
    print(name)
    print("  mean", round(mean, 2), " variance", round(variance, 2), " sd", round(variance ** 0.5, 2))
    print("  exactly 20:", round(counts.count(20) / runs, 3), "  from 12 to 28:", round(inside / runs, 3))
    for low in range(0, 50, 5):
        share = 0
        for x in counts:
            if low <= x <= low + 4:
                share = share + 1
        share = share / runs
        print(f"  {low:2}-{low+4:2} {share:6.1%} " + "#" * round(share * 50))

random.seed(7)
independent = []
shared = []
for run in range(100_000):
    independent.append(one_batch(100, 0.2))
for run in range(100_000):
    shared.append(shared_cause_batch(100))
report("Independent requests", independent)
report("Shared link condition", shared)
```

Output:

```text
Independent requests
  mean 19.99  variance 16.02  sd 4.0
  exactly 20: 0.097   from 12 to 28: 0.967
   0- 4   0.0%
   5- 9   0.2%
  10-14   7.7% ####
  15-19  38.3% ###################
  20-24  40.6% ####################
  25-29  12.0% ######
  30-34   1.1% #
  35-39   0.0%
  40-44   0.0%
  45-49   0.0%
Shared link condition
  mean 19.96  variance 238.87  sd 15.46
  exactly 20: 0.0   from 12 to 28: 0.045
   0- 4  21.9% ###########
   5- 9  26.8% #############
  10-14   1.4% #
  15-19   0.0%
  20-24   0.6%
  25-29   5.5% ###
  30-34  16.9% ########
  35-39  18.1% #########
  40-44   7.4% ####
  45-49   1.2% #
```

**Read the result.** Both experiments average about 20. The shared-link counts form two clumps, one near 5 and one near 35, and 20 itself almost never occurs.

**Refuting "$np(1-p)$ holds even when trials are dependent."** The formula predicts variance 16, but the shared-link runs give about 239. Seeing one timeout makes a bad link more likely, which makes other timeouts more likely. The indicators are therefore not independent.

### Faded Example

A sensor records 400 readings. Assume each is corrupted with probability $0.1$, independently of the others. Fill every blank.

> [!question] Complete the procedure
>
> 1. One indicator: $I=$ ______ if the reading is corrupted, otherwise ______.
> 2. Two-row table:
>
| $I$ | Probability | $(I-\mu)^2$ | Product |
| --- | --- | --- | --- |
| 1 | ______ | ______ | ______ |
| 0 | ______ | ______ | ______ |
>
> 3. $E[I]=$ ______ and $\operatorname{Var}(I)=$ ______
> 4. $E[X]=$ ______. The rule that lets these add is ______.
> 5. $\operatorname{Var}(X)=$ ______. The extra assumption needed is ______.
> 6. $\sigma=$ ______, so the typical range is ______ to ______.

> [!check]- Answer & Why
>
> 1. $I=1$ if corrupted, otherwise $0$. This makes the sum of the indicators equal to the count.
> 2. Table:
>
| $I$ | Probability | $(I-\mu)^2$ | Product |
| --- | --- | --- | --- |
| 1 | 0.1 | 0.81 | 0.081 |
| 0 | 0.9 | 0.01 | 0.009 |
>
> 3. $E[I]=0.1$ and $\operatorname{Var}(I)=0.081+0.009=0.09=(0.1)(0.9)$.
> 4. $E[X]=400(0.1)=40$, by **linearity of expectation**.
> 5. $\operatorname{Var}(X)=400(0.09)=36$, which needs **independence**.
> 6. $\sigma=\sqrt{36}=6$, so the range is $40\pm12$, or **28 to 52**. The exact binomial probability of this range is about $0.963$. The probability of exactly 40 is only about $0.066$.

### Boundary Conditions & Failure Modes

| Situation | Is mean $=np$? | Is variance $=np(1-p)$? | What to do |
| --- | --- | --- | --- |
| Fixed $n$, same $p$, independent | Yes | Yes | Use both formulas |
| Dependent trials, each with probability $p$ | **Yes** | **Not guaranteed** | Keep the mean and find the spread from the joint behavior or a simulation |
| Independent trials with different probabilities $p_i$ | Use $\sum p_i$ | Use $\sum p_i(1-p_i)$ | Add indicator by indicator (the count is no longer binomial) |
| The number of trials is not fixed in advance | This setup does not apply | This setup does not apply | Do not substitute a made-up $n$ |

Two further cautions:

- **The range is rough.** When $np$ or $n(1-p)$ is small, the distribution can be very lopsided. Compute the PMF bars directly when the probability matters.
- **A formula cannot establish its assumptions.** "Each request fails 20% of the time" says nothing about whether the requests fail independently.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> A quiz has 25 questions, each with 5 choices and one correct answer. A student guesses every question uniformly at random, with each guess independent.
>
> 1. Derive the mean and variance of the number correct, starting from one indicator. Do not begin with the final formulas.
> 2. Mark the exact line where independence is used.
> 3. Give the standard deviation and a typical range.
> 4. The student scores 11. Is that ordinary under these assumptions?

> [!check]- Answer & Why
>
> 1. Let $I_i=1$ if question $i$ is correct and $0$ otherwise, with $p=1/5=0.2$. Then $E[I_i]=0.2$ and
>
>    $$
>    \operatorname{Var}(I_i)=(0.8)^2(0.2)+(0.2)^2(0.8)=0.16
>    $$
>
>    With $X=I_1+\dots+I_{25}$, linearity gives $E[X]=25(0.2)=5$.
> 2. Independence is used on this line: $\operatorname{Var}(X)=\sum\operatorname{Var}(I_i)=25(0.16)=4$. It is not needed for the mean.
> 3. $\sigma=\sqrt4=2$, so the typical range is $5\pm4$, or **1 to 9**.
> 4. **No, it is unusual.** It is $3$ standard deviations above the mean, and $P(X\ge 11)\approx 0.0056$. This does not prove the student was not guessing. It shows that such a score would be rare if the assumptions held.

> [!question] Transfer: a new dependence  
> A box holds 4 chips, exactly 2 of them defective. You draw 2 **without replacement**, with every pair equally likely. Let $X$ be the number of defective chips drawn.
>
> 1. What is the probability that each draw, viewed on its own, is defective?
> 2. Find the distribution of $X$, then its mean and variance.
> 3. Compare with $np$ and $np(1-p)$. Explain any difference.

> [!check]- Answer & Why
>
> 1. Each draw has probability $1/2$. For the second draw, add the two paths: $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac23=\tfrac12$.
> 2. Multiply along the branches:
>
| $X$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Probability | $\tfrac12\cdot\tfrac13=\tfrac16$ | $\tfrac46$ | $\tfrac12\cdot\tfrac13=\tfrac16$ |
>
> The mean is $0\cdot\tfrac16+1\cdot\tfrac46+2\cdot\tfrac16=1$. The variance is $(0-1)^2\tfrac16+0+(2-1)^2\tfrac16=\tfrac13$.
>
> 3. The mean matches $np=2(0.5)=1$, but the variance $1/3$ is **smaller** than $np(1-p)=0.5$. After one defective chip is drawn, another becomes less likely, so the draws offset each other. Dependence can widen the spread (shared link) or narrow it (this box).

### Retention Anchors

**Decision triggers**

- "How many of these $n$ things happen?" → define one indicator per thing.
- "What is the average count?" → add the probabilities.
- "How much does the count vary?" → **check independence first**, then add the variances.
- "What count should I expect to see?" → give a range around $np$, not a single number.

**Invariants**

| Quantity | One trial | $n$ independent trials with the same $p$ |
| --- | --- | --- |
| Mean | $p$ | $np$ |
| Variance | $p(1-p)$ | $np(1-p)$ |
| Standard deviation | $\sqrt{p(1-p)}$ | $\sqrt{np(1-p)}$ |

**Error traps**

- Treating $np$ as the count that will happen.
- Reporting the variance when asked for the standard deviation.
- Multiplying the standard deviation by $n$. Variances add under independence, and you take the square root **afterward**.
- Concluding that trials are independent because they share the same $p$.

**One-line rebuild:** make the two-row table, add $n$ copies for the mean, and check independence before adding the variances.
