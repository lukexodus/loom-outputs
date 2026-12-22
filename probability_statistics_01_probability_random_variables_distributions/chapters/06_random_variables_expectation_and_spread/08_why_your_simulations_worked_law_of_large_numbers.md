## Why Your Simulations Worked: Law of Large Numbers

### Advance Organizer

In chapter 1 you flipped and rolled in code, and the relative frequency (successes divided by trials) settled down as the trials piled up. This unit explains **why it settled**, **how fast**, and **when it won't**.

Three short refreshers:

- **Histograms and area:** each bar's share shows what proportion of results landed in that bin, and all the shares add to 1.
- **Long-run frequency:** repeating a random trial many times gives a success proportion that tends to steady.
- **"At least one" with independent trials:** when one trial doesn't change the chances for another, their probabilities multiply.
- **Sums of random variables:** means always add, and variances add when the variables are independent.

Words used in this unit:

| Term | Plain meaning | Coin example |
| --- | --- | --- |
| **Sample** | one batch of $n$ trials | 10 flips |
| **Sample mean** $\bar X_n$ ("X-bar") | add the batch's $n$ results, divide by $n$ | share of heads |
| $\mu$ ("mu") | expected value of **one** trial | 0.5 |
| $\sigma$ ("sigma") | standard deviation (SD) of **one** trial | 0.5 |
| **Wobble** | informal word for how much a result varies from batch to batch; we measure it with SD |  |

For the coin, score each flip $X = 1$ for heads and $0$ for tails. Then $\mu = 0.5$, the variance is $0.5(1-0.5)^2 + 0.5(0-0.5)^2 = 0.25$, and $\sigma = \sqrt{0.25} = 0.5$.

> [!question] Entry Prediction  
> You flip a fair coin 100 times, then in a new experiment 10,000 times (100 times more).
>
> 1. The typical gap between the **share** of heads and 0.5 becomes: about 100 times smaller, about 10 times smaller, or unchanged?
> 2. The typical gap between the **number** of heads and half the flips becomes: smaller, unchanged, or bigger?
>
> Write both answers down before opening.

> [!check]- Answer & Why
>
> 1. **About 10 times smaller.** Independent wobbles partly cancel, but only at a square-root rate, and $\sqrt{100} = 10$.
> 2. **About 10 times bigger.** The typical gap grows from about 5 heads to about 50. The share still tightens because you divide that gap by a number that grew 100 times.
>
> If you missed either one, good: the rest of the unit builds exactly this.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Count every outcome by hand

A sample mean is **itself a random variable**: it is a rule that turns the outcome of a whole batch into one number. Run a new batch and you may get a new number. So it has a PMF, an expectation and an SD.

For 4 fair flips there are $2^4 = 16$ equally likely sequences:

| Heads | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Sample mean $\bar X_4$ | 0 | 0.25 | 0.50 | 0.75 | 1 |
| Sequences | 1 | 4 | 6 | 4 | 1 |
| Squared gap from 0.5 | 0.25 | 0.0625 | 0 | 0.0625 | 0.25 |

Weight each squared gap by its number of sequences:

$$
\text{Var}(\bar X_4)=\frac{1(0.25)+4(0.0625)+6(0)+4(0.0625)+1(0.25)}{16}=\frac{1}{16}
$$

So the SD of $\bar X_4$ is $\sqrt{1/16} = 0.25$.

Doing the same for 1 and 2 flips gives a pattern:

| Flips $n$ | Variance of the mean | SD of the mean | Compare with $\sigma = 0.5$ |
| --- | --- | --- | --- |
| 1 | $1/4$ | 0.500 | $0.5/\sqrt1$ |
| 2 | $1/8$ | 0.354 | $0.5/\sqrt2$ |
| 4 | $1/16$ | 0.250 | $0.5/\sqrt4$ |

Four times as many flips cut the SD **in half**, not to a quarter.

#### Step 2: Simulate what is too big to count

This script runs 10,000 batches for each batch size.

```python
import random

random.seed(1)

def proportion_of_heads(n):              # one batch of n flips
    heads = 0
    for flip in range(n):
        if random.random() < 0.5:
            heads = heads + 1
    return heads / n                     # the sample mean

for n in [10, 100, 1000]:
    means = []
    for experiment in range(10000):
        means.append(proportion_of_heads(n))

    average = sum(means) / len(means)
    total = 0
    for m in means:
        total = total + (m - average) ** 2
    sd = (total / len(means)) ** 0.5     # power 0.5 = square root

    near = 0
    for m in means:
        if abs(m - 0.5) <= 0.0500001:    # abs = distance; tiny extra absorbs rounding
            near = near + 1

    print(n, round(average, 4), round(sd, 4), near / len(means))
```

Output:

| $n$ | Average of the means | SD of the means | Formula $0.5/\sqrt n$ | Share of batches within 0.05 of 0.5 |
| --- | --- | --- | --- | --- |
| 10 | 0.5004 | 0.1595 | 0.1581 | 0.248 |
| 100 | 0.4998 | 0.0503 | 0.0500 | 0.725 |
| 1,000 | 0.5000 | 0.0158 | 0.0158 | 0.999 |

The **center stays put** while the **spread shrinks**.

#### Step 3: See it

The histograms below come from the same simulation. All three share one horizontal scale and one height scale, with bins 0.05 wide.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 460" role="img" aria-label="Histograms of simulated sample means (svg_diagram)" style="max-width:100%;font-family:sans-serif">  
<title>Sample means for n = 10, 100, 1000 (svg_diagram)</title>  
<text x="60" y="20" font-size="14" fill="#888">n = 10 flips per batch (SD 0.160)</text>  
<line x1="45" y1="140" x2="615" y2="140" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="47.5" y="139.96" width="25" height="0.04" /><rect x="101.5" y="138.9" width="25" height="1.1" /><rect x="155.5" y="135.4" width="25" height="4.6" /><rect x="209.5" y="128" width="25" height="12" /><rect x="263.5" y="120.3" width="25" height="19.7" /><rect x="317.5" y="115.2" width="25" height="24.8" /><rect x="371.5" y="120.1" width="25" height="19.9" /><rect x="425.5" y="127.8" width="25" height="12.2" /><rect x="479.5" y="135.4" width="25" height="4.6" /><rect x="533.5" y="139" width="25" height="1" /><rect x="587.5" y="139.9" width="25" height="0.1" />  
</g>  
<text x="330" y="109" font-size="12" text-anchor="middle" fill="#888">0.248</text>  
<text x="60" y="165" font-size="14" fill="#888">n = 100 (SD 0.050)</text>  
<line x1="45" y1="270" x2="615" y2="270" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="209.5" y="269.97" width="25" height="0.03" /><rect x="236.5" y="269.4" width="25" height="0.6" /><rect x="263.5" y="263.6" width="25" height="6.4" /><rect x="290.5" y="246.1" width="25" height="23.9" /><rect x="317.5" y="231.7" width="25" height="38.3" /><rect x="344.5" y="246" width="25" height="24" /><rect x="371.5" y="263.9" width="25" height="6.1" /><rect x="398.5" y="269.4" width="25" height="0.6" /><rect x="425.5" y="269.96" width="25" height="0.04" />  
</g>  
<text x="330" y="225" font-size="12" text-anchor="middle" fill="#888">0.383</text>  
<text x="60" y="305" font-size="14" fill="#888">n = 1,000 (SD 0.016)</text>  
<line x1="45" y1="420" x2="615" y2="420" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="290.5" y="414.8" width="25" height="5.2" /><rect x="317.5" y="331.4" width="25" height="88.6" /><rect x="344.5" y="413.8" width="25" height="6.2" />  
</g>  
<text x="330" y="325" font-size="12" text-anchor="middle" fill="#888">0.886</text>  
<g font-size="12" text-anchor="middle" fill="#888">  
<text x="60" y="438">0</text><text x="195" y="438">0.25</text><text x="330" y="438">0.5</text><text x="465" y="438">0.75</text><text x="600" y="438">1</text>  
<text x="330" y="456">share of heads in one batch</text>  
</g>  
</svg>

#### Step 4: The general rule

Take $n$ independent trials with the same distribution, so each has mean $\mu$ and SD $\sigma$:

$$
\bar X_n = \frac{X_1 + X_2 + \dots + X_n}{n}
$$

| Quantity | Expectation | Variance |
| --- | --- | --- |
| One trial | $\mu$ | $\sigma^2$ |
| Sum of $n$ trials | $n\mu$ (linearity) | $n\sigma^2$ (**needs independence**) |
| Sum divided by $n$ | $\mu$ | $n\sigma^2 / n^2 = \sigma^2/n$ |

Take the square root to get the **standard deviation of the mean**:

$$
\text{SD}(\bar X_n)=\frac{\sigma}{\sqrt n}
$$

To make the SD 10 times smaller, you need **100 times** as many trials.

#### Worked example: rolling a die

A fair die has $\mu = 3.5$ and variance $35/12 \approx 2.917$, so $\sigma \approx 1.708$. Find the wobble of the average of 100 rolls, then of 10,000 rolls.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the assumptions | Same die each time; one roll doesn't affect another | Otherwise variances may not simply add |
| 2. Find one-roll spread | $\sigma \approx 1.708$ | The formula starts from a single trial |
| 3. Use $n = 100$ | $1.708/\sqrt{100} = 0.171$ | Averaging divides spread by $\sqrt n$ |
| 4. Use $n = 10{,}000$ | $1.708/\sqrt{10{,}000} = 0.0171$ | 100 times the rolls gives one tenth the spread |
| 5. Interpret | Averages of 100 rolls typically land within a few tenths of 3.5 | SD is a typical distance, not a hard limit |

#### Faded example: a points game

> [!question] Complete steps 2 to 4  
> A game pays 10 points with probability 0.2 and 0 points otherwise. Plays are independent.
>
> 1. **Given:** $\mu = 0.2(10) + 0.8(0) = 2$.
> 2. Find the variance and SD of one play.
> 3. Find the SD of the average over 64 plays.
> 4. How many plays make the SD of the average equal to 0.1?

> [!check]- Answer & Why  
> 2. Variance $= 0.2(10-2)^2 + 0.8(0-2)^2 = 12.8 + 3.2 = 16$, so $\sigma = 4$. We square the gaps so that misses above and below the mean both count as spread.  
> 3. $4/\sqrt{64} = 0.5$ points.  
> 4. Solve $4/\sqrt n = 0.1$. Then $\sqrt n = 40$, so $n = 1{,}600$. Cutting the SD to one fifth (0.5 to 0.1) took 25 times the plays.

### First-Principles Mechanism & Misconceptions

#### Why averaging settles

In one batch, some results land above $\mu$ and some below. In the average, they partly cancel. It would take many results leaning the same way to drag the average far off, and independent trials have nothing pushing them to lean together.

```mermaid
flowchart TD
    A["Independent trials, same distribution"] --> B["Variance of the sum is n × σ²"]
    B --> C["Dividing by n divides variance by n²"]
    C --> D["Variance of the mean is σ² / n"]
    D --> E["SD of the mean is σ / √n"]
    E --> F["Large misses from μ become rare"]
    G["Shared cause across all trials"] -. "breaks the first link" .-> A
```

The **law of large numbers** states the last link:

> Pick any margin, however small. With independent trials from the same distribution (here, one with finitely many values), the probability that $\bar X_n$ misses $\mu$ by at least that margin approaches 0 as $n$ grows.

**Why a small variance forces this:** suppose a fraction $f$ of batches miss by at least $d$. Each contributes at least $d^2$ to the average squared gap, so the variance is at least $f d^2$. Therefore:

$$
f \le \frac{\sigma^2}{n\,d^2}
$$

The right side shrinks to 0 as $n$ grows. For the coin with $d = 0.05$ and $n = 1{,}000$, it promises $f \le 0.1$. The simulation found about 0.001, so this is a safe ceiling and often a generous one.

Chapter 1 showed one run settling as it grew. The statement above is about the chance of a miss at each size $n$. A stronger theorem, not proved here, covers the single running record too.

#### Misconception 1: "Later trials make up for an early imbalance"

> [!question] Predict  
> Your first 10 fair flips give 8 heads. Over the next 990 flips, how many heads should you expect: fewer than 495, exactly 495, or more?

> [!check]- Answer & Why  
> **Exactly 495** is the expected value. The coin keeps no record of the first 10 flips, so each later flip still has probability 0.5.

**Refute:** "tails is due" would require the next flip's probability to depend on earlier flips. That contradicts independence.

**Repair:** early imbalance is **diluted**, not repaid. Starting from 8 heads in 10:

| Total flips | Expected total heads | Excess over half | Expected share |
| --- | --- | --- | --- |
| 10 | 8 (observed) | 3 | 0.8 |
| 100 | $8 + 45 = 53$ | 3 | 0.53 |
| 1,000 | $8 + 495 = 503$ | 3 | 0.503 |
| 10,000 | $8 + 4{,}995 = 5{,}003$ | 3 | 0.5003 |

The expected excess stays at 3. Only the denominator grows.

#### Misconception 2: "The head count gets closer to exactly half"

> [!question] Predict  
> Which is more likely: exactly 2 heads in 4 flips, or exactly 5 heads in 10 flips?

> [!check]- Answer & Why  
> **2 heads in 4.** It has probability $6/16 = 0.375$. Exactly 5 in 10 has $252/1024 \approx 0.246$. More flips spread the probability over more possible counts.

**Refute:** the head count is the sum, with variance $n(0.25)$, so its SD is $0.5\sqrt n$. That **grows**.

**Repair:** the law is about the **share**, not the count.

| Flips | SD of head count | SD of head share |
| --- | --- | --- |
| 100 | 5 | 0.05 |
| 10,000 | 50 | 0.005 |
| 1,000,000 | 500 | 0.0005 |

#### Boundary: trials that share a cause

Pick one of two bent coins at random, with heads probability 0.2 or 0.8. Then use **that same coin** for the whole batch. Before the pick, each flip has heads probability 0.5.

The simulation changes by choosing `chance = random.choice([0.2, 0.8])` once per batch and testing `random.random() < chance`. With seed 2 and 2,000 batches per size:

| Flips per batch | SD of the share | Share of batches within 0.05 of 0.5 |
| --- | --- | --- |
| 10 | 0.329 | 0.025 |
| 100 | 0.304 | 0.000 |
| 1,000 | 0.300 | 0.000 |
| 10,000 | 0.300 | 0.000 |

The flips are independent **once you know the coin**, but dependent overall. Each batch settles near 0.2 or 0.8, never near 0.5. More flips remove the flip-to-flip noise but not the uncertainty from the one shared pick.

Drifting conditions also break the setup. If a sensor's error rate changes during the day, a long average blends old and new rates and need not describe the rate right now.

#### Which direction does the law point?

The law starts from a **known model** and describes data. It does not by itself give the probability of a model after seeing data.

Take 1,000 coins: 999 fair and 1 double-headed. Pick one at random and get 5 heads in 5 flips.

- $P(\text{5 heads} \mid \text{fair}) = 1/32 \approx 0.03$.
- Expected count of all-heads cases from fair coins: $999/32 \approx 31.2$. From the double-headed coin: $1$.
- $P(\text{fair} \mid \text{5 heads}) \approx 31.2/32.2 \approx 0.97$.

Reading "3%" as "only a 3% chance the coin is fair" swaps the condition. It also ignores the base rate: fair coins vastly outnumber the double-headed one.

### Contrasting Cases

| Case | What is averaged | Same distribution and independent? | What happens as $n$ grows |
| --- | --- | --- | --- |
| Fair coin | 1 for heads, 0 for tails | Yes | Share concentrates near 0.5 |
| Fair die | Face value | Yes | Average concentrates near 3.5, a value no single roll shows |
| **Non-example:** head count | Nothing; it is a total | Trials qualify, but you never divided by $n$ | Typical gap from $n/2$ grows |
| **Non-example:** one bent coin picked for the batch | 1 or 0 | Not independent overall | Share settles near the chosen coin's 0.2 or 0.8 |
| **Non-example:** drifting sensor | 1 for error, 0 otherwise | Distribution changes | No single fixed rate to settle on |

The die shows that the "expected value" need not be an expected single result. It is where long averages gather.

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening anything.

> [!question] 1. Mechanism recall  
> Derive the SD of $\bar X_n$ starting from one-trial variance $\sigma^2$. Say where independence is used and why the answer has $\sqrt n$ rather than $n$.

> [!check]- Answer & Why  
> Independence lets variances add, so the sum has variance $n\sigma^2$. Dividing the sum by $n$ divides variance by $n^2$, leaving $\sigma^2/n$. SD is the square root of variance, giving $\sigma/\sqrt n$. The square root appears because it is the **variance**, not the SD, that shrinks in proportion to $1/n$.

> [!question] 2. Compute and predict  
> Each bolt is defective with probability 0.1, independently. Score 1 for defective and 0 otherwise. Find the SD of the defective **share** for 900 bolts and for 90,000 bolts. Then find the SD of the defective **count** for both.

> [!check]- Answer & Why  
> One bolt: $\mu = 0.1$ and variance $= 0.1(0.9)^2 + 0.9(0.1)^2 = 0.09$, so $\sigma = 0.3$.
>
> Share: $0.3/30 = 0.01$, then $0.3/300 = 0.001$. That is 10 times smaller.
>
> Count: multiply the share's SD by $n$, giving 9, then 90. That is 10 times bigger. The total accumulates wobble, while dividing by $n$ makes the share tighten.

> [!question] 3. Discriminate  
> A fair coin is flipped independently. Which claims are sound?
>
> - (a) After 10 tails in a row, heads is more likely next.
> - (b) After 10,000 flips, the head count will very likely be within 5 of 5,000.
> - (c) After 10,000 flips, the head share will very likely be within 0.02 of 0.5.
> - (d) The law guarantees that 20 flips will give a share near 0.5.

> [!check]- Answer & Why  
> **Only (c).** The SD of the share is 0.005, so a margin of 0.02 is 4 SDs. The ceiling $\sigma^2/(n d^2)$ already limits the chance of a miss that large to about 0.063, and the actual chance is far smaller.
>
> (a) fails because independent flips keep probability 0.5. (b) fails because the count's SD is 50, so a window of 5 is narrow. (d) fails because the law describes what happens as $n$ grows and guarantees no particular small batch.

> [!question] 4. Novel transfer  
> A thermometer is bought from a box where half read 1.5 degrees high and half 1.5 degrees low. You don't know which you got. Each reading also has independent random noise with mean 0 and SD 2. The true temperature stays fixed, and you average 400 readings from your one thermometer. What gets smaller, and what doesn't?

> [!check]- Answer & Why  
> The random noise in the average has SD $2/\sqrt{400} = 0.1$ degrees. The 1.5 degree offset stays in full, because every reading shares it. Your average settles near the true temperature plus or minus 1.5. A tightly repeating number can still be wrong.

> [!question] 5. Spiral link  
> In chapter 1, a simulated success share settled as trials accumulated. In chapter 5, you saw trials that were independent inside a condition but dependent overall. Explain the first result, and name what you must check so the second doesn't undermine it.

> [!check]- Answer & Why  
> The success share is a sample mean of 1s and 0s. With independent trials and a fixed success probability, its SD is $\sigma/\sqrt n$, so large misses become rare. You must check whether some shared cause, picked once or changing over time, affects many trials together. If it does, adding variances as though trials were independent is unjustified, and the share may settle on a condition-specific value or keep shifting.

### Retention Anchors

**Primitives**

- A sample mean is a random variable: a new batch can give a new value.
- $E[\bar X_n] = \mu$.
- $\text{SD}(\bar X_n) = \sigma/\sqrt n$ for independent trials with the same distribution.
- Law of large numbers: for any fixed margin, the chance of the mean missing $\mu$ by that much approaches 0.

**Causal edges**

- Independence → variances add → dividing by $n$ → spread of the mean shrinks.
- 100 times the trials → one tenth the wobble of the mean → 10 times the wobble of the total.
- Shared cause → trials lean together → more trials may not remove the error.

**Refuted**

- "Tails is due." Imbalance gets diluted, not repaid.
- "The head count closes in on half." The share closes in; the count's typical gap grows.
- "More data always finds the truth." Not with a shared offset or drifting conditions.
