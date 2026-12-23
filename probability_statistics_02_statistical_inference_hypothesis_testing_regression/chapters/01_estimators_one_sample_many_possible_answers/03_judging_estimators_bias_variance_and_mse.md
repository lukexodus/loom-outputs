## Judging Estimators: Bias, Variance and MSE

### Advance Organizer

**Where you are.** You know that an **estimator** is a rule that turns a sample into a guess. Now you will learn how to score rules against each other.

**Two refreshers:**

- **Sampling distribution (ch01.it02):** if you draw many samples and apply the same rule to each, the collection of answers is that rule's sampling distribution, and its standard deviation is the **standard error**.
- **Expected value (ch00.it07):** $E[X]$ is the probability-weighted, long-run average of a random quantity $X$, and an estimator's answer is such a quantity because it depends on which sample you drew.

**Words used throughout:**

| Word | Meaning | Symbol |
| --- | --- | --- |
| Parameter | The fixed, true number about the population | $\theta$ ("theta") |
| Estimator | The rule applied to a sample | $\hat\theta$ ("theta-hat") |
| Estimate | The rule's answer for one sample | one value of $\hat\theta$ |

**The problem solved here:** three rules give three different answers. Which rule should you trust?

> [!question] Entry Prediction  
> Rule S takes the sample mean and multiplies it by 0.8, pulling every answer toward zero. If $\theta \neq 0$, Rule S is off target on average.
>
> Can Rule S ever beat the plain sample mean? Would your answer differ between $\theta = 2$ and $\theta = 10$? Write down a yes or no and one reason.

> [!check]- Answer & Why  
> Yes, it can, and $\theta$ matters. Multiplying by 0.8 makes the answers less spread out (a gain) but drags their center away from $\theta$ (a cost). The drag is $0.2\theta$, so it is small when $\theta = 2$ and large when $\theta = 10$. You will measure both below.

---

### Concrete-to-Abstract Model

#### Two weighing scales

An object truly weighs 50 kg, so $\theta = 50$. Each scale is used four times. Treat the four readings as four equally likely results.

|  | Readings | Average reading |
| --- | --- | --- |
| Scale A | 49, 53, 47, 51 | 50 |
| Scale B | 51, 52, 52, 53 | 52 |

Scale A is centered on the truth but jumpy. Scale B is steady but reads high.

#### Idea 1: Bias (is the center in the right place?)

**Bias** is the average estimate minus the truth.

- A: $50 - 50 = 0$. A rule with zero bias is called **unbiased**.
- B: $52 - 50 = +2$. It reads 2 kg too high on average.

$$
\text{Bias}(\hat\theta) = E[\hat\theta] - \theta
$$

#### Idea 2: Variance of an estimator (how much do the answers move?)

This is the variance you already know, applied to the estimates. Measure each answer's deviation from the **average estimate**, square it, and average.

- A: deviations $-1, 3, -3, 1$, so variance $= (1+9+9+1)/4 = 5$
- B: deviations $-1, 0, 0, 1$, so variance $= (1+0+0+1)/4 = 0.5$

$$
\text{Var}(\hat\theta) = E\big[(\hat\theta - E[\hat\theta])^2\big]
$$

Its square root is the standard error. Notice that $\theta$ does not appear: variance says nothing about whether the answers are correct.

#### Idea 3: Mean squared error (how far from the truth?)

**Mean squared error (MSE)** is the average squared distance from the **truth**.

- A: misses $-1, 3, -3, 1$, so MSE $= 20/4 = 5$
- B: misses $1, 2, 2, 3$, so MSE $= (1+4+4+9)/4 = 4.5$

$$
\text{MSE}(\hat\theta) = E\big[(\hat\theta - \theta)^2\big]
$$

**Lower is better.** By this score, biased Scale B beats unbiased Scale A.

> [!question] Checkpoint  
> Scale C is stuck and always reads 52. Find its bias, variance and MSE. Where does it rank by MSE?

> [!check]- Answer & Why  
> Bias $= +2$, variance $= 0$, MSE $= 4$. It ranks first, ahead of B (4.5) and A (5). It never moves, so its whole error comes from bias. But it ignores the object: if the true weight were 80 kg, its MSE would be $(52-80)^2 = 784$. A ranking holds for the situation in which you computed it.

#### The structure

```mermaid
flowchart TD
    P["Population with true parameter θ"] -->|"draw many samples"| S["Sample 1, Sample 2, ... Sample R"]
    S -->|"apply the same rule"| E["R estimates"]
    E --> C["Center: average estimate"]
    C -->|"minus θ"| B["Bias"]
    E -->|"squared distance from center"| V["Variance"]
    E -->|"squared distance from θ"| M["MSE"]
    B -->|"squared"| I["bias² + variance = MSE"]
    V --> I
    I --- M
```

#### The invariant: MSE = bias² + variance

An **invariant** is a relationship that stays true when the numbers change. Check the scales:

- A: $0^2 + 5 = 5$
- B: $2^2 + 0.5 = 4.5$

**Why it holds.** Let $m$ be the average estimate. Split each miss into two parts:

$$
\hat\theta - \theta = \underbrace{(\hat\theta - m)}_{\text{wobble}} + \underbrace{(m - \theta)}_{\text{bias, the same every time}}
$$

Now use your linear algebra. Write Scale B's misses as a vector:

$$
(1,2,2,3) = (-1,0,0,1) + (2,2,2,2)
$$

The dot product of the two parts is $-2+0+0+2 = 0$, so they are **orthogonal** (at right angles). This always happens, because deviations from an average sum to zero. For right-angled vectors, squared lengths add: $18 = 2 + 16$. Divide by the 4 readings: $4.5 = 0.5 + 4$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 170" width="100%" style="max-width:420px" role="img" aria-label="Right triangle linking bias, standard error and root MSE (svg_diagram)">  
 <title>Scale B error triangle (svg_diagram)</title>  
 <path d="M40 120 L240 120 L240 49 Z" fill="none" stroke="currentColor" stroke-width="2" />  
 <path d="M228 120 L228 108 L240 108" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="140" y="142" text-anchor="middle" font-size="13" fill="currentColor">|bias| = 2</text>  
 <text x="250" y="89" font-size="13" fill="currentColor">√variance ≈ 0.71</text>  
 <text x="122" y="70" text-anchor="middle" font-size="13" fill="currentColor">√MSE ≈ 2.12</text>  
</svg>

The longest side is the typical size of a miss, in kilograms. You can shorten it by shortening either of the other two sides.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: rank three rules by simulation

**Goal:** estimate the population mean from 5 independent draws, using three rules:

- **mean**: the sample mean
- **median**: the middle value of the sorted sample
- **shrunk**: 0.8 times the sample mean

Each population is $\theta$ plus one of a list of offsets, each list entry equally likely. All three lists average to zero, so the population mean is exactly $\theta$.

```python
import random

def mean(xs):
    return sum(xs) / len(xs)

def median(xs):
    return sorted(xs)[len(xs) // 2]          # works for an odd-length list

def score(estimates, theta):
    R = len(estimates)
    avg = mean(estimates)
    bias = avg - theta
    var = sum((e - avg) ** 2 for e in estimates) / R     # distance from center
    mse = sum((e - theta) ** 2 for e in estimates) / R   # distance from truth
    return bias, var, mse

def run(label, offsets, theta, n=5, R=100_000):
    random.seed(1)
    pop = [theta + d for d in offsets]
    results = {"mean": [], "median": [], "shrunk": []}
    for _ in range(R):
        sample = random.choices(pop, k=n)    # n independent draws
        m = mean(sample)
        results["mean"].append(m)
        results["median"].append(median(sample))
        results["shrunk"].append(0.8 * m)
    print(label, "theta =", theta)
    for name, est in results.items():
        bias, var, mse = score(est, theta)
        print(f"  {name:6s} bias={bias:6.3f} var={var:6.3f} "
              f"bias^2+var={bias**2+var:6.3f} mse={mse:6.3f}")

flat     = [-3, -2, -1, 0, 1, 2, 3]            # evenly spread
spiky    = [-10, -1, -1, 0, 0, 0, 1, 1, 10]    # mostly close, rarely wild
lopsided = [-2, -2, -2, -2, 8]                 # not symmetric

run("flat", flat, 2)
run("flat", flat, 10)
run("spiky", spiky, 10)
run("lopsided", lopsided, 10)
```

#### Printed output (Python 3.12.3)

```plaintext
flat theta = 2
  mean   bias= 0.001 var= 0.803 bias^2+var= 0.803 mse= 0.803
  median bias= 0.003 var= 1.839 bias^2+var= 1.839 mse= 1.839
  shrunk bias=-0.399 var= 0.514 bias^2+var= 0.673 mse= 0.673
flat theta = 10
  mean   bias= 0.001 var= 0.803 bias^2+var= 0.803 mse= 0.803
  median bias= 0.003 var= 1.839 bias^2+var= 1.839 mse= 1.839
  shrunk bias=-1.999 var= 0.514 bias^2+var= 4.511 mse= 4.511
spiky theta = 10
  mean   bias=-0.002 var= 4.539 bias^2+var= 4.539 mse= 4.539
  median bias= 0.000 var= 2.656 bias^2+var= 2.656 mse= 2.656
  shrunk bias=-2.001 var= 2.905 bias^2+var= 6.910 mse= 6.910
lopsided theta = 10
  mean   bias=-0.002 var= 3.187 bias^2+var= 3.187 mse= 3.187
  median bias=-1.422 var= 5.446 bias^2+var= 7.468 mse= 7.468
  shrunk bias=-2.001 var= 2.040 bias^2+var= 6.045 mse= 6.045
```

#### Reading the output step by step

**Step 1: check the invariant.** In every row, `bias^2+var` matches `mse`.

**Step 2: rank by MSE** (best first).

| Situation | 1st | 2nd | 3rd |
| --- | --- | --- | --- |
| flat, $\theta=2$ | shrunk | mean | median |
| flat, $\theta=10$ | mean | median | shrunk |
| spiky, $\theta=10$ | median | mean | shrunk |
| lopsided, $\theta=10$ | mean | shrunk | median |

**Step 3: explain each cause.**

- **Shrunk, flat.** Every estimate is multiplied by 0.8, so every deviation is too, and variance is multiplied by $0.8^2 = 0.64$. Bias is $0.8\theta - \theta = -0.2\theta$. A small $\theta$ makes this a good trade.
- **Median, spiky.** One wild draw of $\pm 10$ moves a five-value mean by 2. It barely affects the middle value.
- **Median, lopsided.** Most draws are 8, so the median is usually 8, while the population mean is 10. The rule is aimed at the wrong place for this target.

**Step 4: know the limits of simulation.** These are Monte Carlo estimates, so they carry some random error. Listing every possible sample gives an exact spiky median MSE of about 2.703, compared with 2.656 simulated. The gap does not change the ranking here, but it could when two rules are very close.

#### Faded step: your turn

> [!question] Complete the calculation  
> For the flat population, use the exact values for the sample mean: bias $0$, variance $0.8$.
>
> 1. For **shrunk** at $\theta = 5$, fill in: bias $=$ ___, variance $=$ ___, MSE $=$ ___. Which rule wins, mean or shrunk?
> 2. For which values of $\theta$ does shrunk beat the mean?

> [!check]- Answer & Why
>
> 1. Bias $= -0.2 \times 5 = -1$. Variance $= 0.64 \times 0.8 = 0.512$. MSE $= (-1)^2 + 0.512 = 1.512$. The **mean wins**, because $0.8 < 1.512$.
> 2. Require $(0.2\theta)^2 + 0.512 < 0.8$. Then $0.04\theta^2 < 0.288$, so $\theta^2 < 7.2$. Shrunk wins when $\theta$ is between about $-2.68$ and $2.68$.
>
> Why this matters: in real work you do not know $\theta$, which is why you are estimating it. Shrinking toward zero helps only if the truth really is near enough to zero, and that judgment has to come from outside this calculation.

#### Misconception 1: "An unbiased estimator is always best"

**Refuted** by the flat, $\theta = 2$ case. The biased shrunk rule has MSE 0.673, lower than the unbiased mean's 0.803. Unbiasedness describes only the center, while MSE counts both center and spread.

The opposite claim, "a little bias always helps", is also false: at $\theta = 10$ the same rule has MSE 4.511.

#### Misconception 2: "More data removes bias"

Suppose the population is the flat one with $\theta = 10$ (values 7 to 13), but your collection method **never reaches** the values 12 and 13. You use the sample mean.

```python
def collect(n, R=100_000):
    random.seed(1)
    theta = 10
    reachable = [7, 8, 9, 10, 11]      # 12 and 13 are never collected
    est = [mean(random.choices(reachable, k=n)) for _ in range(R)]
    bias, var, mse = score(est, theta)
    print(f"n={n:3d} bias={bias:6.3f} var={var:6.3f} mse={mse:6.3f}")

for n in (5, 20, 100):
    collect(n)
```

```plaintext
n=  5 bias=-1.000 var= 0.402 mse= 1.402
n= 20 bias=-1.000 var= 0.100 mse= 1.101
n=100 bias=-1.000 var= 0.020 mse= 1.020
```

**Refuted.** More data reduced the variance, but the bias stayed at $-1$. The answers cluster more and more tightly around 9, the wrong number. MSE cannot drop below $(-1)^2 = 1$. The fix is to change **how** you collect, or to correct for the gap using trustworthy outside information.

#### When these tools apply, and when they mislead

- **Name the target first.** The median's bias above is as an estimator of the population **mean**. Scored against the population median (8), it would be a different calculation.
- **Scoring needs the truth.** In a simulation you choose $\theta$. With one real dataset you cannot compute the actual miss.
- **MSE is one choice of score.** Squaring punishes large misses heavily. By average *unsquared* miss, Scale A and Scale B both score 2, a tie.

---

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> In your own words, why can a biased rule have a lower MSE than an unbiased one?

> [!check]- Answer & Why  
> MSE $=$ bias² $+$ variance, so error has two sources. A biased rule wins when the variance it saves is **larger than** the squared bias it adds. An answer that only says "it has less variance" is incomplete, because the size of the trade decides it.

> [!question] 2. New situation: two thermometers  
> Each thermometer reports an average of several readings.
>
> - Thermometer A: bias 0, variance 1.00
> - Thermometer B: bias $+0.5$ °C, variance 0.25
>
> (a) Which has the lower MSE?  
> (b) Both take many more readings. A's variance falls to 0.04 and B's to 0.01, with the same biases. Which wins now?  
> (c) Can more readings ever push B's MSE below 0.25?

> [!check]- Answer & Why  
> (a) A: $0 + 1.00 = 1.00$. B: $0.25 + 0.25 = 0.50$. **B wins.**  
> (b) A: $0.04$. B: $0.25 + 0.01 = 0.26$. **A wins.** Once variance is small, the remaining bias dominates.  
> (c) **No.** Variance cannot be negative, so MSE is at least bias² $= 0.25$. More readings of the same offset instrument do not remove the offset.

> [!question] 3. Audit the code  
> A classmate writes this line inside `score`:
>
> 
>
```python
var = sum((e - theta) ** 2 for e in estimates) / R
```
>
> What goes wrong, and why might a test using only the sample mean in `flat` fail to reveal it?

> [!check]- Answer & Why  
> The line measures distance from the truth, so it computes **MSE**, not variance. Then `bias^2+var` counts bias² twice and exceeds `mse` by that amount. The sample mean there has bias near 0, so center and truth almost coincide and the error barely shows. Test with a clearly biased rule, such as shrunk at $\theta = 10$.

> [!question] 4. Produce a verdict  
> A colleague says: "Over thousands of simulated samples, my rule averages exactly the true value, so it is the best rule." Write two or three sentences replying.

> [!check]- Answer & Why  
> A good reply: "That shows your rule has little or no bias in the setting you simulated. It says nothing about how widely single estimates scatter. Compare MSE across rules, in the populations and parameter values we realistically expect." This matters because you get **one** sample in practice, and a rule can be right on average while usually being far off.

**Gate to move on:** you can answer all four unaided, including the reasons. If question 2 or 3 was hard, redo the two weighing scales by hand first, because both rest on the difference between *distance from the center* and *distance from the truth*.

---

### Retention Anchors

| Primitive | Question it answers | Formula |
| --- | --- | --- |
| Bias | Is the center right? | $E[\hat\theta] - \theta$ |
| Variance | How much do answers move? | $E[(\hat\theta - E[\hat\theta])^2]$ |
| MSE | How far from the truth, squared? | $E[(\hat\theta - \theta)^2] = \text{bias}^2 + \text{variance}$ |

**Causal links**

- Changing the rule can change both bias and variance.
- In the examples here, more draws reduced variance.
- More draws from a flawed collection method did not remove its bias.

**Boundary conditions**

- A ranking belongs to a particular target, population, parameter value, sample size and score.
- Unbiased does not mean best, and low variance does not mean correct.

**One line to keep:** *Aim and steadiness both count, and MSE adds up their costs.*
