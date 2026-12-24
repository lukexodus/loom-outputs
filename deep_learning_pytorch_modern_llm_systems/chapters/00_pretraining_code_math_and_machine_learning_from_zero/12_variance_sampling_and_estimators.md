## Variance, Sampling, and Estimators

### Advance Organizer

**Refresher (ch00.it11):** a discrete distribution lists each possible value with its probability, and the expectation $E[X]$ is the probability-weighted average of those values.

Suppose a chatbot answers 84 of 100 quiz questions correctly. Is it "84% accurate"? A different 100 questions would probably give a different score. This unit is about **how far a number computed from limited data can be from the truth, and why**.

| You already have | This unit adds | It lets you |
| --- | --- | --- |
| Mean as a normalized sum | Variance and standard deviation | Measure spread |
| Distributions and expectation | Sample versus population | Separate what you saw from what you want |
| Functions as input-output rules | Estimator and bias | Judge a guessing rule |
| Square roots as powers | Standard error | Say how much a result would change on a rerun |

These ideas sit underneath every evaluation score you will report later in the course.

### Entry Prediction

> [!question] Commit before reading on  
> A chatbot is truly correct on 80% of a huge pool of questions. You do not know this, so you quiz it.
>
> 1. With 100 random questions, its score typically misses 80% by about 4 percentage points. You want a typical miss of about 2 points. How many questions do you need: **200, 400, or 800**?
> 2. You instead draw 1,000,000 questions from only the *easy* half of the pool. There it is correct 95% of the time, and on the hard half 65%. What score do you expect, and how far is it from the truth?

> [!check]- Answer & Why
>
> 1. **400.** The typical miss shrinks with the *square root* of the number of questions. Halving it needs four times the data.
> 2. **About 95%**, roughly 15 points too high. The score barely changes between reruns, but it is consistently wrong. More questions make it *steadier*, not more correct.
>
> If you chose 200, keep that guess in mind. You will test it by hand below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Same average, different spread

Two servers each handled four requests. Times are in seconds.

- Server A: 4, 5, 5, 6
- Server B: 1, 2, 8, 9

Both have mean 5, but B is far less predictable. To measure that, take each value's **deviation** (value minus mean).

| Server A value | Deviation | Squared | Server B value | Deviation | Squared |
| --- | --- | --- | --- | --- | --- |
| 4 | −1 | 1 | 1 | −4 | 16 |
| 5 | 0 | 0 | 2 | −3 | 9 |
| 5 | 0 | 0 | 8 | +3 | 9 |
| 6 | +1 | 1 | 9 | +4 | 16 |
| **Sum** | **0** | **2** | **Sum** | **0** | **50** |

The plain deviations always sum to zero, because positives cancel negatives. Squaring removes the signs.

The average squared deviation is the **variance**: $2/4 = 0.5$ for A and $50/4 = 12.5$ for B.

Variance is in *seconds squared*, which is hard to picture. Its square root, the **standard deviation (SD)**, is back in seconds: about $0.71$ s for A and $3.54$ s for B. Read SD as "the typical distance of one value from the mean."

#### Step 2: Variance of a chance quantity

A **random variable** is a number produced by chance. Write its mean as $\mu = E[X]$ (Greek "mu"). Its variance is the expected squared deviation:

$$
\text{Var}(X) = E\big[(X-\mu)^2\big] = \sum_x P(X=x)\,(x-\mu)^2
$$

The standard deviation is $\sigma = \sqrt{\text{Var}(X)}$ ("sigma"), so the variance is also written $\sigma^2$.

**Worked example: one quiz question.** Score it $X = 1$ if correct and $X = 0$ if wrong, with $P(X=1) = 0.8$.

1. Mean: $\mu = 0.8 \cdot 1 + 0.2 \cdot 0 = 0.8$.
2. Variance: $0.8\,(1-0.8)^2 + 0.2\,(0-0.8)^2 = 0.032 + 0.128 = 0.16$.
3. SD: $\sqrt{0.16} = 0.4$.

For any yes/no quantity with success probability $p$, factoring gives:

$$
p(1-p)^2 + (1-p)p^2 = p(1-p)\big[(1-p)+p\big] = p(1-p)
$$

> [!question] Faded step  
> A population has four equally likely values: 3, 5, 5, 7. Fill in: mean = ___, variance = ___, SD = ___.

> [!check]- Answer & Why  
> Mean $= 5$. Squared deviations are $4, 0, 0, 4$, so variance $= 8/4 = 2$ and SD $= \sqrt{2} \approx 1.41$. You square *before* averaging. Averaging the raw deviations would give 0 for every list.

#### Step 3: Population versus sample

The **population** is everything you want to make a claim about: here, the chatbot's behavior on the whole question pool. A **sample** is the $n$ items you actually observed.

```mermaid
flowchart LR
    P["Population<br/>true value: mu = 0.80<br/>fixed, unknown"] -->|"draw n at random"| S["Sample<br/>n scored answers<br/>changes every draw"]
    S -->|"apply a rule"| E["Estimator<br/>e.g. take the mean"]
    E --> G["Estimate<br/>e.g. 0.84"]
    G -.->|"used as a guess for"| P
```

- An **estimator** is the *rule* that turns a sample into a guess, such as "average the scores."
- An **estimate** is the *number* the rule gives for one particular sample, such as 0.84.
- The **sample mean** $\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$ is the ch00.it05 mean, now used as an estimator of $\mu$.

Because the sample is random, the estimate is random too. So an estimator has its own expectation and its own spread.

The **bias** of an estimator is its average result over all possible samples, minus the true value:

$$
\text{bias} = E[\text{estimator}] - \text{true value}
$$

An estimator with zero bias is **unbiased**. A single estimate can still miss; unbiased means the misses balance out on average.

#### Step 4: Worked example, listing every possible sample

The population is a fair coin scored 0 or 1, so $\mu = 0.5$ and $\sigma^2 = 0.25$. Take $n = 2$ independent flips. There are four equally likely samples.

We test two estimators of $\mu$ and $\sigma^2$: the sample mean, and "average squared deviation from the *sample* mean, dividing by $n$."

| Sample | $\bar{x}$ | Squared deviations from $\bar{x}$ | Divide by $n=2$ | Divide by $n-1=1$ |
| --- | --- | --- | --- | --- |
| 0, 0 | 0 | 0, 0 | 0 | 0 |
| 0, 1 | 0.5 | 0.25, 0.25 | 0.25 | 0.5 |
| 1, 0 | 0.5 | 0.25, 0.25 | 0.25 | 0.5 |
| 1, 1 | 1 | 0, 0 | 0 | 0 |
| **Average over samples** | **0.5** |  | **0.125** | **0.25** |

- The sample mean averages to $0.5 = \mu$. It is **unbiased**.
- Dividing by $n$ averages to $0.125$, but the truth is $0.25$. It is **biased low**.
- Dividing by $n-1$ averages to exactly $0.25$.

So the usual **sample variance** is

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

Step 7 shows why $n-1$ works for every population with finite variance.

#### Step 5: How much does the mean itself wobble?

The **standard error (SE)** of an estimator is the standard deviation of its results over repeated sampling. It answers: "If I redid the whole study, how much would my number typically move?"

Keep the fair coin and list every possible sample for $n = 1, 2, 4$.

| $n$ | Possible means (chance of each) | Variance of the mean | SE |
| --- | --- | --- | --- |
| 1 | 0 (1/2), 1 (1/2) | 0.25 | 0.500 |
| 2 | 0 (1/4), 0.5 (2/4), 1 (1/4) | 0.125 | 0.354 |
| 4 | 0 (1/16), 0.25 (4/16), 0.5 (6/16), 0.75 (4/16), 1 (1/16) | 0.0625 | 0.250 |

Doubling $n$ halves the **variance**. It takes four times the data to halve the **SE**. With more flips, extreme means become rare, because they require every flip to agree.

#### Step 6: The invariant rule

Now we show the table's pattern is general. Two facts about expectation come first. Both follow because a sum can be split apart and a constant factored out: $E[X+Y] = E[X]+E[Y]$ and $E[cX] = c\,E[X]$.

**Scaling.** Multiplying $X$ by $c$ multiplies every deviation by $c$, so every squared deviation by $c^2$:

$$
\text{Var}(cX) = c^2\,\text{Var}(X)
$$

**Adding independent quantities.** Let $a$ and $b$ be the deviations of $X$ and $Y$ from their means. Then

$$
\text{Var}(X+Y) = E[(a+b)^2] = E[a^2] + 2E[ab] + E[b^2]
$$

Independence means the joint probability is a product, so the double sum factors:

$$
E[ab] = \sum_a\sum_b P(a)P(b)\,ab = \Big(\sum_a P(a)\,a\Big)\Big(\sum_b P(b)\,b\Big) = 0 \cdot 0
$$

Therefore $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)$.

**Put them together.** For $n$ independent draws from the same population:

$$
\text{Var}(\bar{x}) = \frac{1}{n^2}\big(\underbrace{\sigma^2 + \dots + \sigma^2}_{n\text{ times}}\big) = \frac{\sigma^2}{n}, \qquad \text{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}}
$$

The sample mean is also unbiased: $E[\bar{x}] = \frac{1}{n}\cdot n\mu = \mu$.

#### Step 7: Why $n-1$?

The sample mean sits closer to *its own sample* than $\mu$ does. To see this, ask which center $c$ makes $\sum(x_i-c)^2$ smallest. Set the derivative to zero:

$$
-2\sum_i (x_i - c) = 0 \;\Rightarrow\; c = \bar{x}
$$

So deviations measured from $\bar{x}$ come out too small. To find by how much, write $x_i-\mu = (x_i-\bar{x}) + (\bar{x}-\mu)$, square, and sum. The cross term vanishes because $\sum(x_i-\bar{x}) = 0$:

$$
\sum(x_i-\mu)^2 = \sum(x_i-\bar{x})^2 + n(\bar{x}-\mu)^2
$$

Take expectations, using Step 6 on the last term:

$$
n\sigma^2 = E\Big[\sum(x_i-\bar{x})^2\Big] + n\cdot\frac{\sigma^2}{n}
$$

So the expected sum is $(n-1)\sigma^2$, and dividing by $n-1$ removes the bias.

#### Step 8: Estimating the SE from one sample

In real work you do not know $\sigma$. Substitute the sample's $s$:

$$
\widehat{\text{SE}} = \frac{s}{\sqrt{n}}
$$

The hat means "estimated from data."

**Worked example: 84 correct out of 100.**

1. Estimate the accuracy: $\hat{p} = 84/100 = 0.84$.
2. Find the sample variance. For 0/1 data, the divide-by-$n$ spread is $\hat{p}(1-\hat{p}) = 0.1344$. Correct it: $s^2 = \frac{100}{99}(0.1344) \approx 0.1358$. This step matters because of Step 7.
3. Take the root: $s \approx 0.368$.
4. Divide by $\sqrt{100}$: $\widehat{\text{SE}} \approx 0.037$.

Report: **accuracy 84%, standard error about 3.7 points.** The SE is a typical size of wobble, not a maximum.

> [!question] Faded example  
> A sample of response times is 2, 4, 4, 6 seconds. Complete the steps.
>
> 1. $\bar{x} = 4$
> 2. Sum of squared deviations = ___
> 3. $s^2 = $ ___
> 4. $\widehat{\text{SE}} = $ ___

> [!check]- Answer & Why  
> Sum $= 4+0+0+4 = 8$. Then $s^2 = 8/3 \approx 2.667$, using $n-1$ because the center was estimated from these same values. Then $\widehat{\text{SE}} = \sqrt{2.667/4} \approx 0.816$ s. You divide by $n$ inside that last root because the question is now about the wobble of the *mean*.

### First-Principles Mechanism & Misconceptions

#### Run the repeated-sampling experiment

In real life you get one sample. In a simulation you can run thousands and watch the estimate move. A **seed** is the starting number for the random generator; the same seed reproduces the same draws.

```python
import random

def quiz_accuracy(rng, n, p_correct):
    """One quiz of n independent questions. Returns the fraction correct."""
    correct = 0
    for _ in range(n):          # _ means "loop counter we do not use"
        if rng.random() < p_correct:   # true with probability p_correct
            correct += 1
    return correct / n

def repeat_quizzes(n, p_sampled, p_target, trials=4000, seed=0):
    """Run many quizzes. Return (average score, spread, typical miss)."""
    rng = random.Random(seed)
    total = 0.0
    total_sq_spread = 0.0
    total_sq_miss = 0.0
    for _ in range(trials):
        score = quiz_accuracy(rng, n, p_sampled)
        total += score
        total_sq_spread += (score - p_sampled) ** 2  # around what we sample
        total_sq_miss += (score - p_target) ** 2     # around what we want
    average = total / trials
    spread = (total_sq_spread / trials) ** 0.5
    miss = (total_sq_miss / trials) ** 0.5
    return average, spread, miss

for label, p_sampled in (("random", 0.80), ("easy-only", 0.95)):
    for n in (25, 100, 400, 1600):
        average, spread, miss = repeat_quizzes(n, p_sampled, 0.80)
        formula = (p_sampled * (1 - p_sampled) / n) ** 0.5
        print(f"{label:9s} n={n:4d} average={average:.4f} "
              f"spread={spread:.4f} formula={formula:.4f} miss={miss:.4f}")

_, spread_100, _ = repeat_quizzes(100, 0.80, 0.80)
_, spread_400, _ = repeat_quizzes(400, 0.80, 0.80)
assert 1.8 < spread_100 / spread_400 < 2.2
```

> [!question] Predict before running  
> As $n$ goes from 25 to 1600 in the `easy-only` rows, what happens to `spread`? What happens to `miss`?

> [!check]- Answer & Why  
> `spread` falls by about 8 times, since $\sqrt{1600/25} = 8$. `miss` stays near 0.15, because every quiz is aimed at 0.95 instead of 0.80.

Output:

```text
random    n=  25 average=0.7991 spread=0.0798 formula=0.0800 miss=0.0798
random    n= 100 average=0.7994 spread=0.0396 formula=0.0400 miss=0.0396
random    n= 400 average=0.8002 spread=0.0198 formula=0.0200 miss=0.0198
random    n=1600 average=0.8000 spread=0.0099 formula=0.0100 miss=0.0099
easy-only n=  25 average=0.9504 spread=0.0431 formula=0.0436 miss=0.1564
easy-only n= 100 average=0.9503 spread=0.0215 formula=0.0218 miss=0.1519
easy-only n= 400 average=0.9503 spread=0.0109 formula=0.0109 miss=0.1507
easy-only n=1600 average=0.9501 spread=0.0054 formula=0.0054 miss=0.1502
```

#### Why spread shrinks but bias stays

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 290" role="img" font-family="sans-serif" font-size="13">  
<title>Spread shrinks, offset stays (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="290" fill="`#ffffff`" />  
<text x="10" y="20" fill="`#111111`" font-weight="bold">Average score ± 1 SE (svg_diagram)</text>  
<line x1="330" y1="35" x2="330" y2="250" stroke="`#111111`" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="336" y="40" fill="`#111111`">truth 0.80</text>  
<g fill="`#111111`">  
<text x="10" y="64">random, n=100</text>  
<text x="10" y="99">random, n=400</text>  
<text x="10" y="134">random, n=1600</text>  
<text x="10" y="184">easy-only, n=100</text>  
<text x="10" y="219">easy-only, n=1600</text>  
</g>  
<g stroke="`#1f6fb2`" stroke-width="4" fill="`#1f6fb2`">  
<line x1="270" y1="60" x2="390" y2="60" /><circle cx="330" cy="60" r="5" />  
<line x1="300" y1="95" x2="360" y2="95" /><circle cx="330" cy="95" r="5" />  
<line x1="315" y1="130" x2="345" y2="130" /><circle cx="330" cy="130" r="5" />  
</g>  
<g stroke="`#c0571b`" stroke-width="4" fill="`#c0571b`">  
<line x1="522" y1="180" x2="588" y2="180" /><circle cx="555" cy="180" r="5" />  
<line x1="547" y1="215" x2="563" y2="215" /><circle cx="555" cy="215" r="5" />  
</g>  
<line x1="330" y1="155" x2="555" y2="155" stroke="`#c0571b`" stroke-width="1.5" />  
<text x="385" y="150" fill="`#111111`">bias = +0.15</text>  
<line x1="180" y1="250" x2="630" y2="250" stroke="`#111111`" />  
<g stroke="`#111111`">  
<line x1="180" y1="250" x2="180" y2="256" /><line x1="330" y1="250" x2="330" y2="256" /><line x1="480" y1="250" x2="480" y2="256" /><line x1="630" y1="250" x2="630" y2="256" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="180" y="272">0.70</text><text x="330" y="272">0.80</text><text x="480" y="272">0.90</text><text x="630" y="272">1.00</text>  
</g>  
</svg>

**Spread** comes from luck that differs between draws. Some draws land high and some low, so averaging lets them partly cancel. The cancellation is only partial: the *sum* of $n$ draws has SD $\sigma\sqrt{n}$, and dividing by $n$ leaves $\sigma/\sqrt{n}$.

**Bias** comes from the procedure aiming at the wrong target. That offset is in the expectation of the procedure itself, so averaging keeps it.

#### Misconception 1: "Doubling the sample size halves the error"

- **Predict:** a study with $n=100$ has SE 0.04. What is the SE at $n=200$?
- **Refute:** it is $0.4/\sqrt{200} \approx 0.028$, not 0.02. The coin table showed the same thing: $0.500 \to 0.354$.
- **Repair:** variances add, SDs do not. Variance of the mean goes like $1/n$, SE like $1/\sqrt{n}$. For half the SE, use $4n$. For one tenth, use $100n$.

#### Misconception 2: "A large enough sample removes bias"

- **Predict:** does the easy-only estimate reach 0.80 at a billion questions?
- **Refute:** it settles on 0.95. The SE becomes tiny, so you get a very steady wrong answer.
- **Repair:** fix bias by changing *how* you sample or measure. Some particular biases do shrink with $n$: the divide-by-$n$ variance averages $\frac{n-1}{n}\sigma^2$. That happens because of its formula, and it is not a property of bias in general.

#### Boundary conditions: when $\sigma/\sqrt{n}$ breaks

| Condition | What goes wrong if it fails |
| --- | --- |
| Draws are **independent** | The $E[ab]$ term need not be zero. Positively related items give less new information, so the formula understates the SE. |
| Variance is **finite** | There is no $\sigma$ to divide, and the $1/\sqrt{n}$ rule is not guaranteed. |
| Draws come from the **target population** | The formula describes wobble around the wrong center. It says nothing about bias. |

A finite mean does not guarantee finite variance. Let $X = 2^k$ with probability $3/4^k$ for $k = 1, 2, 3, \dots$. Then $E[X] = \sum 3/2^k = 3$, but $E[X^2] = \sum 3$ grows without limit. Rare, huge values dominate the spread.

The *estimated* SE also has a weak spot. If a chatbot gets 20 of 20 correct, then $s = 0$ and $\widehat{\text{SE}} = 0$. That does not prove it is perfect: a chatbot with true accuracy 90% gets 20 of 20 about 12% of the time ($0.9^{20} \approx 0.12$).

### Contrasting Cases

**Case 1: SD versus SE** (random questions, true accuracy 0.8)

| $n$ | SD of one question's score | SE of the mean score |
| --- | --- | --- |
| 100 | 0.4 | 0.04 |
| 10,000 | 0.4 | 0.004 |

SD describes how individual values differ, and more data does not change the population's SD. SE describes how the *mean* differs between studies.

**Case 2: unbiased but noisy, versus steady but biased**

| Procedure | Bias | SE | Typical miss |
| --- | --- | --- | --- |
| 25 random questions | 0 | 0.080 | about 0.08 |
| 1600 easy-only questions | +0.15 | 0.0054 | about 0.15 |

Here the small random quiz is the better guide. A small SE alone does not mean a trustworthy result.

**Non-example: 100 rows that are not 100 independent draws.** You write 25 questions and include each one 4 times. Assume the chatbot gives the same result on every copy.

The mean of the 100 rows equals the mean of the 25 originals. So the true SE is $0.4/\sqrt{25} = 0.08$. The naive formula with $n=100$ claims $0.04$, which is falsely confident by a factor of 2.

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Without looking up, explain why the SE of a mean is $\sigma/\sqrt{n}$. State the assumption used at each key step.

> [!check]- Answer & Why  
> The mean is $\frac1n$ times a sum. For **independent** draws the cross terms $E[ab]$ are zero, so variances add to $n\sigma^2$, assuming **finite variance** and the same population. Scaling by $\frac1n$ multiplies variance by $\frac1{n^2}$, giving $\sigma^2/n$. The square root gives $\sigma/\sqrt{n}$.

> [!question] 2. Discrimination  
> You measure response times. For each change, say what happens to the SD of the times, the true SE of the mean, and the bias.
>
> - (a) Collect 4 times as many random requests.
> - (b) The timer adds 0.5 s to every reading.
> - (c) Copy the existing data file 4 times.

> [!check]- Answer & Why
>
> - (a) SD stays about the same, SE is halved, and bias is unchanged.
> - (b) SD and SE are unchanged, and bias rises by 0.5 s. A constant shift moves the mean too, so deviations do not change.
> - (c) Nothing real changes: copies bring no new information. The formula $s/\sqrt{n}$ would report roughly half the SE, which is false because independence fails.

> [!question] 3. Novel transfer  
> Chatbot A scores 81% and chatbot B scores 83%, each on its own separate set of 100 random questions. A colleague says B is clearly better. Estimate the SE of the difference and respond. You may use $\hat{p}(1-\hat{p})/n$ for each variance. Roughly what $n$ per chatbot would give an SE of the difference near 1 point?

> [!check]- Answer & Why  
> $\text{Var}(B - A) = \text{Var}(B) + (-1)^2\,\text{Var}(A)$, because the two samples are independent. That is $\frac{0.83 \cdot 0.17}{100} + \frac{0.81\cdot 0.19}{100} \approx 0.00295$, so SE $\approx 0.054$.
>
> The 2-point gap is well under one SE of 5.4 points, so this data cannot support "clearly better." It also does not show the two are equal.
>
> Shrinking 5.4 to 1 needs about $5.4^2 \approx 30$ times the data, so roughly **3,000 questions each**.
>
> Boundary: if both answered the *same* questions, the two scores would not be independent, and this addition rule would not apply directly.

> [!question] 4. Code production  
> From a blank cell, write `standard_error(values)` for a list of at least two numbers, using only loops and accumulators. Add an `assert` test with the data 1, 3, 5, 7.

> [!check]- Answer & Why
>
> 
>
```python
def standard_error(values):
    n = len(values)
    total = 0.0
    for x in values:
        total += x
    mean = total / n
    squares = 0.0
    for x in values:
        squares += (x - mean) ** 2
    sample_variance = squares / (n - 1)
    return (sample_variance / n) ** 0.5

assert abs(standard_error([1, 3, 5, 7]) - 1.291) < 0.001
```
>
> Two passes are needed because the mean must be known before deviations can be measured. By hand: squares sum to 20, $s^2 = 20/3$, and $\sqrt{s^2/4} \approx 1.291$. A list with one value fails with division by zero, which is sensible: one value shows no spread.

> [!question] 5. Spiral link (ch00.it11 and ch00.it05)  
> The real pool is half easy (95% correct) and half hard (65% correct). Your sampling picks an easy question with probability 0.7.
>
> - (a) What is the bias of the plain mean score?
> - (b) Design an unbiased estimator from the same kind of data.

> [!check]- Answer & Why
>
> - (a) By conditioning on difficulty, $E[X] = 0.7(0.95) + 0.3(0.65) = 0.86$. The bias is $0.86 - 0.80 = +0.06$.
> - (b) Average the easy scores and the hard scores separately, then combine them as $0.5\,\bar{x}_{\text{easy}} + 0.5\,\bar{x}_{\text{hard}}$. Fix in advance how many of each you draw, with at least one of each. Each group mean is unbiased for its group, so the weighted sum has expectation $0.5(0.95)+0.5(0.65) = 0.80$. This works because you *know* the true proportions of the pool.

### Retention Anchors

**Primitives**

- Variance: $\sigma^2 = E[(X-\mu)^2]$. SD is its square root.
- Sample variance: $s^2 = \frac{1}{n-1}\sum(x_i-\bar{x})^2$.
- Population is what you want; sample is what you saw.
- Bias: $E[\text{estimator}] - \text{truth}$.
- SE: the SD of an estimator across repeated sampling.

**Causal edges**

- Independent draws → variances add → $\text{SE}(\bar{x}) = \sigma/\sqrt{n}$.
- Four times the data → half the SE.
- Center estimated from the same data → deviations too small → divide by $n-1$.
- Wrong sampling procedure → wrong center → more data only makes it steadier.

**Refuted**

- "Twice the data, half the error." It takes four times.
- "Big samples remove bias." A sampling or measurement offset remains.
