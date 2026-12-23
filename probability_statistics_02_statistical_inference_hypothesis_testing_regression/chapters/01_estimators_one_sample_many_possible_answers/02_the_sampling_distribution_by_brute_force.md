## The Sampling Distribution by Brute Force

### Advance Organizer

**Where this fits.** You can already tell apart the whole group you care about (the **population**) from the part you observe (the **sample**). A number describing the population is a **parameter**, and a number computed from the sample is a **statistic**.

**The problem this unit solves.** A different sample usually gives a different statistic. So when a study reports "the average is 11 minutes", how different could that number have been?

**The method.** "Brute force" means using no clever formula. We build a population we know completely, take sample after sample from it, and look at all the answers.

```mermaid
flowchart LR
    P["Population<br/>(fixed, fully known here)"] -->|"random draw"| S1["Sample 1"]
    P -->|"random draw"| S2["Sample 2"]
    P -->|"random draw"| S3["... many more samples"]
    S1 -->|"same rule"| E1["Estimate 1"]
    S2 -->|"same rule"| E2["Estimate 2"]
    S3 -->|"same rule"| E3["... many estimates"]
    E1 --> D["Pile of estimates<br/>= sampling distribution"]
    E2 --> D
    E3 --> D
    D -->|"its standard deviation"| SE["Standard error"]
```

Two tools carry over from earlier units. The **standard deviation (SD)** is the square root of the average squared deviation from the mean, measured in the original units. In a **histogram**, the area of the bars shows the proportion of values in each range.

> [!question] Entry Prediction  
> Five people have one-way commutes of **2, 4, 6, 10 and 18 minutes**. Their mean is 8 and their SD is about 5.66.
>
> You pick 2 people at random and average their commutes. Imagine doing this over and over. Will the SD of those **averages** be (a) about 5.66, (b) smaller, or (c) larger?
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b) Smaller.** It works out to about 3.46.
>
> An average of 18 would require both people to have 18-minute commutes, but only one person does. A long commute gets paired with a shorter one, which pulls the average inward. You will compute the 3.46 yourself below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one study

Suppose you draw the people with commutes **4** and **18**. Their average is $(4+18)/2 = 11$.

You have just done two different things:

- You chose a **rule**: "add the sampled values and divide by how many there are." A rule that turns a sample into a guess about a parameter is called an **estimator**.
- You got a **number**: 11. The number the rule produces from one particular sample is called an **estimate**.

The estimator stays the same from study to study. The estimate changes because the sample changes.

#### Worked Example: every possible study

**Step 1. Fix the population.** It is {2, 4, 6, 10, 18}, with parameter $\mu = 8$ ($\mu$, "mu", is the population mean).  
*Why:* knowing the truth lets us watch how the rule behaves around it.

**Step 2. Fix the rule and the sample size.** Use the sample mean with $n = 2$, where $n$ is the number of people in one sample.  
*Why:* changing either one changes the set of answers you can get.

**Step 3. List every sample.** There are 10 possible pairs.  
*Why:* in a simple random sample, each of these pairs is equally likely.

**Step 4. Apply the rule to each pair.**

| Sample | Estimate | Estimate − 8 | Squared |
| --- | --- | --- | --- |
| 2, 4 | 3 | −5 | 25 |
| 2, 6 | 4 | −4 | 16 |
| 2, 10 | 6 | −2 | 4 |
| 2, 18 | 10 | 2 | 4 |
| 4, 6 | 5 | −3 | 9 |
| 4, 10 | 7 | −1 | 1 |
| 4, 18 | 11 | 3 | 9 |
| 6, 10 | 8 | 0 | 0 |
| 6, 18 | 12 | 4 | 16 |
| 10, 18 | 14 | 6 | 36 |

**Step 5. Measure the spread of the estimates.** The ten estimates add to 80, so their mean is 8. The squares add to 120.

$$
\text{SD of the estimates} = \sqrt{120/10} = \sqrt{12} \approx 3.46 \text{ minutes}
$$

*Why:* this says how far estimates typically land from their own center. It describes how much the answer depends on which sample you happened to get.

#### Representational: two piles on one axis

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 265" width="100%" role="img" font-family="sans-serif" font-size="13"><title>(svg_diagram) Five population values compared with all ten sample means</title><text x="40" y="20" fill="currentColor" font-weight="bold">(svg_diagram) Same axis, different meaning of a dot</text><text x="40" y="52" fill="currentColor">Population: one dot = one person</text><g fill="`#2563eb`"><circle cx="100" cy="72" r="7" /><circle cx="160" cy="72" r="7" /><circle cx="220" cy="72" r="7" /><circle cx="340" cy="72" r="7" /><circle cx="580" cy="72" r="7" /></g><path d="M110 92 H450 M110 86 V98 M450 86 V98" stroke="`#2563eb`" stroke-width="2" fill="none" /><text x="460" y="96" fill="currentColor">± SD of data 5.66</text><text x="40" y="132" fill="currentColor">Sample means, n = 2: one dot = one whole study</text><g fill="`#d97706`"><circle cx="130" cy="158" r="7" /><circle cx="160" cy="158" r="7" /><circle cx="190" cy="158" r="7" /><circle cx="220" cy="158" r="7" /><circle cx="250" cy="158" r="7" /><circle cx="280" cy="158" r="7" /><circle cx="340" cy="158" r="7" /><circle cx="370" cy="158" r="7" /><circle cx="400" cy="158" r="7" /><circle cx="460" cy="158" r="7" /></g><path d="M176 180 H384 M176 174 V186 M384 174 V186" stroke="`#d97706`" stroke-width="2" fill="none" /><text x="394" y="185" fill="currentColor">± standard error 3.46</text><path d="M280 55 V225" stroke="currentColor" stroke-dasharray="4 4" fill="none" /><text x="286" y="52" fill="currentColor">μ = 8</text><path d="M40 225 H640 M40 220 V230 M160 220 V230 M280 220 V230 M400 220 V230 M520 220 V230 M640 220 V230" stroke="currentColor" fill="none" /><g fill="currentColor" text-anchor="middle"><text x="40" y="245">0</text><text x="160" y="245">4</text><text x="280" y="245">8</text><text x="400" y="245">12</text><text x="520" y="245">16</text><text x="640" y="245">20</text><text x="340" y="262">minutes</text></g></svg>

Grouped into bins 4 minutes wide, the orange dots make this histogram:

| Estimate from | up to (not including) | Proportion of studies |
| --- | --- | --- |
| 2 | 6 | 0.3 |
| 6 | 10 | 0.3 |
| 10 | 14 | 0.3 |
| 14 | 18 | 0.1 |

#### Abstract: the invariant rule

- An **estimator** is a rule $g$ applied to the sample values: $t = g(x_1, \dots, x_n)$. It may use only what the sample and study design give you, never the unknown parameter.
- The **sampling distribution** is the distribution of $t$ across all samples the sampling method could produce, counted with their probabilities.
- The **standard error (SE)** is the standard deviation of the sampling distribution.

With $M$ equally likely samples giving estimates $t_1, \dots, t_M$ whose mean is $\bar{t}$:

$$
SE = \sqrt{\frac{1}{M}\sum_{j=1}^{M}(t_j - \bar{t})^2}
$$

#### The same idea as a loop

Listing every sample stops being practical for large populations. Instead, draw many random samples and use the resulting pile as a Monte Carlo approximation.

```python
import random

population = [2, 4, 6, 10, 18]

def mean(values):
    total = 0
    for v in values:
        total = total + v
    return total / len(values)

def sd(values):
    centre = mean(values)
    total = 0
    for v in values:
        total = total + (v - centre) ** 2
    return (total / len(values)) ** 0.5

random.seed(1)
estimates = []
for study in range(10000):
    sample = random.sample(population, 2)   # a fresh simple random sample
    estimates.append(mean(sample))          # apply the rule once

print("centre of estimates:", mean(estimates))
print("standard error     :", sd(estimates))

for low in [2, 6, 10, 14]:                  # histogram as proportions
    count = 0
    for t in estimates:
        if low <= t < low + 4:
            count = count + 1
    print(low, "to", low + 4, ":", count / len(estimates))
```

Run it. The center should be near 8, the SE near 3.46, and the proportions near 0.3, 0.3, 0.3 and 0.1. These targets come from the exact list above, so expect small differences in your printed digits.

Keep two counts separate. **2** is the sample size (people per study). **10,000** is the number of imagined studies.

#### Faded Example

> [!question] Fill in the gaps  
> New population: {1, 3, 5, 11}. Rule: sample mean. Sample size: $n = 2$.
>
> 1. $\mu = $ ____
> 2. The samples and estimates are: (1,3)→2, (1,5)→3, (1,11)→6, (3,5)→____, (3,11)→____, (5,11)→____
> 3. The mean of the six estimates is ____
> 4. SE = \sqrt{\text{____}/6} \approx ____

> [!check]- Answer & Why
>
> 1. $\mu = 20/4 = 5$.
> 2. The missing estimates are 4, 7 and 8.
> 3. $30/6 = 5$.
> 4. The deviations are −3, −2, 1, −1, 2, 3. Their squares add to 28, so SE $= \sqrt{28/6} \approx 2.16$.
>
> **Why divide by 6?** You are measuring the spread of six *estimates*, one for each possible study. The 4 (population size) and the 2 (sample size) are not the number of things on this list.

---

### First-Principles Mechanism & Misconceptions

#### Why is there a distribution at all?

The population is fixed, so $\mu$ is fixed. The rule is fixed too. The only random step is **which sample gets drawn**.

That chance choice feeds into the estimate, so before you draw, the estimator's output is a random variable. Its distribution is the sampling distribution.

For the sample mean, a larger sample shares more of its members with any other sample. Samples then differ less from one another, and so do their averages.

#### Misconception 1: "Standard error and the SD of the data are the same thing"

> [!question] Predict  
> You now sample **everyone** ($n = 5$) and repeat that study many times. What is the SD of the data in each sample? What is the SE of the sample mean?

> [!check]- Answer & Why  
> **Refute:** the SD of the data is about 5.66, but the SE is **0**. Every study contains the same five people and reports exactly 8. The commutes still differ from each other, while the answers do not differ at all.
>
> **Repair:** ask what is varying.
>
> - **SD of the data:** individual values differ *within one sample*.
> - **SE:** estimates differ *between possible samples*.

#### Misconception 2: "A histogram of one sample is the sampling distribution"

> [!question] Predict  
> Your one study drew commutes 4 and 18. You plot those two values. Does this picture show which sample means were possible?

> [!check]- Answer & Why  
> **Refute:** it shows bars at 4 and 18. A sample mean of 18 is impossible here, and most possible means (such as 7 or 8) are absent from the picture.
>
> **Repair:** ask what **one item in the histogram** is. If it is one person, you have a histogram of data. If it is one whole study's estimate, you have a picture of a sampling distribution. Your study contributes a single item to that second pile: 11.
>
> Sampling 100 people instead of 2 would give a fuller data histogram, but its items would still be people.

#### Boundary conditions

- **You usually get one draw.** A real study typically has one sample and an unknown population. It cannot run this loop on the true population. The simulation is a laboratory for learning how rules behave. Getting a handle on SE from a single sample comes later in the course.
- **The loop must copy the real sampling method.** `random.sample` imitates a simple random sample. If a real study surveys only volunteers, this loop does not describe it.
- **More repeats do not shrink the SE.** Going from 10,000 to 100,000 imagined studies gives a steadier picture of the same distribution. Changing $n$ changes the distribution itself.
- **An SE belongs to a whole setup:** this population, this sampling method, this rule and this $n$.

---

### Contrasting Cases

All cases use the population {2, 4, 6, 10, 18}.

**Case A (above):** sample mean, $n = 2$. SE ≈ 3.46.

**Case B (same rule, larger sample):** sample mean, $n = 4$. There are five samples, each leaving out one person. The estimates are 9.5, 9, 8.5, 7.5 and 5.5. Their mean is 8 and their squared deviations add to 10.

$$
SE = \sqrt{10/5} \approx 1.41
$$

**Case C (different rule):** sample median (the middle value), $n = 3$. Across the 10 possible samples, the median is 4 in three, 6 in four and 10 in three. These estimates have mean 6.6.

$$
SE = \sqrt{\frac{3(4-6.6)^2 + 4(6-6.6)^2 + 3(10-6.6)^2}{10}} = \sqrt{5.64} \approx 2.37
$$

A median has a sampling distribution and an SE too. Do not compare 2.37 with A or B as if only the rule had changed, because $n$ differs.

| Item | What is it? | Why |
| --- | --- | --- |
| "Take the sample median" | Estimator | It is a rule that works on any sample |
| "11 minutes" from your study | Estimate | It is one output of a rule |
| Plot of the values 4 and 18 | **Not** a sampling distribution | Its items are people |
| "Sample mean minus $\mu$" | **Not** an estimator | It needs the unknown parameter |
| "Always report 7" | An estimator, though a useless one | It ignores the data, yet it is still a rule |

> [!question] Check the edge case  
> What is the SE of "always report 7"? Does that make it trustworthy?

> [!check]- Answer & Why  
> Its SE is **0**, because every study says 7. The truth is 8, so it is wrong every time.
>
> A small SE means answers are **consistent** across samples. It does not show that they are close to the truth. How to judge estimators is the subject of the next unit.

---

### Exit Check (Unassisted Production)

Answer from memory before opening any key.

> [!question] 1. Mechanism recall  
> The population and the rule are both fixed. Explain why two studies can report different estimates, then define standard error in your own words.

> [!check]- Answer & Why  
> The studies can draw **different random samples**, and the rule turns different inputs into different outputs. The standard error is the SD of those outputs across all samples the method could produce, weighted by how likely they are.
>
> A complete answer names the source of randomness (which sample) and what is being spread out (estimates).

> [!question] 2. Discrimination  
> A lab knows its population of service times. It reports:
>
> - (i) One sample of 50 customers has times with SD 4 minutes.
> - (ii) In 5,000 simulated studies of 50 customers each, the 5,000 averages have SD 0.6 minutes.
>
> Which number is the standard error? If the lab runs 50,000 studies instead, what do you expect to happen to it?

> [!check]- Answer & Why  
> **0.6 minutes** is the simulated standard error, because its items are study averages. The 4 minutes describes differences between customers in one sample.
>
> With 50,000 studies it should stay **about 0.6**. More repeats give a better approximation of the same sampling distribution. The number of customers per study is still 50.

> [!question] 3. Novel transfer  
> Population: {3, 5, 9, 11}. Rule: the **largest** value in the sample. Sample size: $n = 2$.
>
> Find the sampling distribution and the SE. Then say which line of the script's study loop applies the rule, what it should become, and what else must change to simulate this case (you can skip the histogram lines).

> [!check]- Answer & Why  
> The six samples give maximums 5, 9, 11, 9, 11, 11. So the sampling distribution is:
>
| Estimate | 5 | 9 | 11 |
| --- | --- | --- | --- |
| Probability | 1/6 | 2/6 | 3/6 |
>
> The mean is $56/6 \approx 9.33$. The average squared deviation is about 4.56, so SE ≈ **2.13 minutes**.
>
> The rule line becomes `estimates.append(max(sample))`. The population line must also become `[3, 5, 9, 11]`. The sample size stays 2.
>
> **Why this transfers:** the procedure (draw, apply the rule, collect, take the SD) does not depend on the rule being an average.

> [!question] 4. Spiral link: spread and proportion  
> Use the ten sample means from the worked example (3, 4, 5, 6, 7, 8, 10, 11, 12, 14). What proportion of studies land within one SE (3.46 minutes) of 8? Why is the SE measured in minutes rather than minutes squared?

> [!check]- Answer & Why  
> The range is 4.54 to 11.46. It contains 5, 6, 7, 8, 10 and 11, so the proportion is **0.6**. This figure belongs to this example and is not a general rule about SEs.
>
> The SE is in minutes because it is an SD: you average the squared deviations (minutes squared), then take the square root.

---

### Retention Anchors

**Primitives**

- **Estimator:** a rule that turns a sample into a guess. Its output for one sample is an **estimate**.
- **Sampling distribution:** the distribution of that guess across possible samples.
- **Standard error:** the SD of the sampling distribution.

**Causal edges**

- Random sample → the estimate can change → the estimator has a distribution.
- Draw, apply the rule, repeat → a pile of estimates → its SD approximates the SE.
- Larger $n$ (sample mean, simple random sampling) → samples differ less → smaller SE.
- More simulation repeats → a steadier approximation, **not** a smaller true SE.

**Refuted misconceptions**

- ✗ "SE is the SD of the data." → The data SD compares individuals; the SE compares possible studies.
- ✗ "My sample's histogram is the sampling distribution." → Your whole sample gives just one estimate.

**One question to carry forward:** *What is one dot in this picture?*
