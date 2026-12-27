## When the Average Will Not Settle

### Advance Organizer

This is Chapter 6, Unit 35 of 47. You will learn when an average taken from past records can be trusted as a guide to future cost.

You already have two tools:

- **Fat tails:** under a power-law rule, each doubling of size divides the chance of exceeding that size by the same factor, so very large cases stay possible.
- **Simulation:** a function inside a loop can make thousands of random draws and collect the results in a list.

In Expected Value from Repeated Plays, the average payoff moved toward the expected value as plays piled up. In Learning a Failure Rate from a Short Record, seeing zero failures still left several failure rates believable. This unit joins those ideas. **How long must a record be before its average means something, and is any length enough?**

> [!question] Entry Prediction  
> A town pays $1 million for flood repairs in an ordinary year. In each year there is a 1\% chance of a great flood that makes the bill $201 million. Years are independent.
>
> Imagine 1,000 such towns, each with 30 years of records. Will most of them report an average annual cost **near** the expected value, **below** it, or **above** it? Write down a number.

> [!check]- Answer & Why  
> The expected value is $0.99 \times 1 + 0.01 \times 201 = 3$, or $3 million.
>
> Most towns report **$1 million**, below it. The chance of 30 years with no great flood is $0.99^{30} \approx 0.74$, so about 740 of the 1,000 towns never see the event that supplies two of the three million.

### Concrete-to-Abstract Model

#### Concrete: the flood ledger

A **running average** is the average of everything seen so far, recalculated after each new draw. After $n$ draws $x_1, x_2, \dots, x_n$:

$$
\text{running average} = \frac{x_1 + x_2 + \dots + x_n}{n}
$$

```mermaid
flowchart LR
  Y(("One year")) -->|"0.99: cost 1"| O["Adds 0.99 to the expected value"]
  Y -->|"0.01: cost 201"| F["Adds 2.01 to the expected value"]
  R(("30-year record")) -->|"0.74: no great flood"| A["Average reads 1.00"]
  R -->|"0.22: one great flood"| B["Average reads 7.67"]
  R -->|"0.04: two or more"| C["Average reads 14.33 or higher"]
```

No 30-year record can report 3. It reads far too low or far too high.

The **law of large numbers** says: if draws are independent, come from the same unchanging rule, and that rule has a finite expected value (also called its mean), then the running average **converges** to it. "Converges" means it gets close and stays close as draws keep coming.

The law holds for the flood town. It does **not** say that 30 draws, or any particular number, is enough.

#### Why one draw can move everything

The running average can be updated one draw at a time:

$$
\text{new average} = \text{old average} + \frac{x - \text{old average}}{n}
$$

Here $x$ is the newest draw and $n$ counts it. The gap between the draw and the old average is shared across all $n$ draws.

A great flood arriving in year 30, after an average of 1, moves the average by $200/30 \approx 6.67$. The same flood in year 1,000 moves it by only $0.2$. **An average settles when gaps large enough to move it stop arriving.**

#### Representational: code three kinds of draw

`random.gauss(3, 1)` draws from a bell pattern with mean 3 and standard deviation 1. `random.paretovariate(a)` draws a size of at least 1 from a power-law rule in which doubling the size divides the chance of exceeding it by $2^a$. A **seed** fixes the random sequence, so a rerun repeats it.

```python
import random

def running_average(draw, checkpoints):
    total = 0.0
    results = []
    for n in range(1, max(checkpoints) + 1):
        total = total + draw()
        if n in checkpoints:
            results.append((n, round(total / n, 2)))
    return results

def bell():
    return random.gauss(3, 1)

def tail_factor_2_8():
    return random.paretovariate(1.5)   # true mean is 3

def tail_factor_2():
    return random.paretovariate(1.0)   # no finite mean

checkpoints = [10, 100, 1000, 10000, 100000, 1000000]
for draw in [bell, tail_factor_2_8, tail_factor_2]:
    for seed in [1, 2, 3, 4, 5]:
        random.seed(seed)
        print(draw.__name__, seed, running_average(draw, checkpoints))
```

Lowest to highest running average across the five seeds (run on Python 3.12):

| Draws | Bell | Factor 2.8 | Factor 2 |
| --- | --- | --- | --- |
| 10 | 2.58 to 3.36 | 1.59 to 3.32 | 2.12 to 6.89 |
| 100 | 2.75 to 3.06 | 2.63 to 3.94 | 5.95 to 15.58 |
| 1,000 | 2.97 to 3.05 | 2.68 to 2.87 | 6.81 to 8.44 |
| 10,000 | 2.99 to 3.01 | 2.88 to 3.15 | 9.63 to 28.04 |
| 100,000 | 3.00 | 2.87 to 3.57 | 10.28 to 165.58 |
| 1,000,000 | 3.00 | 2.97 to 3.05 | 14.42 to 32.92 |

Notice the factor 2.8 column at 1,000 draws. All five runs sit below 3 and close together. They **agree with each other and are all too low**.

#### See the jump

The chart follows seed 4. It was chosen because it contains an unusually large early draw, so treat it as a vivid case rather than a typical one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 440" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Running averages from seed 4: bell, power-law factor 2.8, power-law factor 2</title>  
<text x="60" y="18" font-weight="bold">(svg_diagram) Top: the mean exists and is 3</text>  
<path d="M60 40V190H580" fill="none" stroke="currentColor" />  
<text x="50" y="194" text-anchor="end">1</text>  
<text x="50" y="144" text-anchor="end">3</text>  
<text x="50" y="94" text-anchor="end">5</text>  
<text x="50" y="44" text-anchor="end">7</text>  
<path d="M60 140H580" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="2" points="60,136 68,138 75,137 81,133 89,135 98,136 105,140 113,141 119,140 127,142 134,140 142,141 149,140 157,139 164,140 171,138 179,137 186,137 194,138 201,138 209,138 216,139 223,139 231,139 238,138 246,138 253,138 261,138 268,139 275,139 283,139 290,140 580,140" />  
<polyline fill="none" stroke="`#ea580c`" stroke-width="2" stroke-dasharray="7 3" points="60,167 68,169 75,171 81,166 89,162 98,164 105,161 113,164 119,159 127,159 134,161 142,144 149,147 157,145 164,146 171,137 179,135 186,134 194,136 201,140 209,142 216,140 223,139 231,138 238,139 246,141 253,140 261,140 268,143 275,144 283,145 290,142 298,143 305,144 313,146 320,146 327,146 335,144 342,144 350,139 357,140 365,141 372,141 379,140 387,140 394,47 402,61 409,74 417,84 424,93 431,101 439,106 446,111 454,115 461,120 469,124 476,126 483,128 491,130 498,132 506,133 513,134 521,136 528,137 535,137 543,138 550,138 558,138 565,138 573,138 580,139" />  
<text x="380" y="48" fill="`#3b82f6`">solid: bell</text><text x="380" y="64" fill="`#ea580c`">dashed: factor 2.8</text>  
<text x="60" y="230" font-weight="bold">Bottom: factor 2, no mean (scale: each step is 10 times more)</text>  
<path d="M60 245V390H580" fill="none" stroke="currentColor" />  
<text x="50" y="394" text-anchor="end">1</text>  
<text x="50" y="347" text-anchor="end">10</text>  
<text x="50" y="301" text-anchor="end">100</text>  
<text x="50" y="254" text-anchor="end">1000</text>  
<polyline fill="none" stroke="`#dc2626`" stroke-width="2" points="60,367 68,369 75,371 81,366 89,364 98,366 105,364 113,366 119,363 127,363 134,364 142,345 149,347 157,347 164,349 171,342 179,341 186,343 194,344 201,346 209,347 216,346 223,346 231,346 238,347 246,348 253,346 261,347 268,349 275,349 283,350 290,347 298,347 305,348 313,349 320,349 327,349 335,344 342,345 350,337 357,338 365,340 372,341 379,337 387,338 394,251 402,254 409,258 417,261 424,264 431,268 439,271 446,274 454,277 461,280 469,283 476,286 483,290 491,293 498,295 506,298 513,301 521,304 528,307 535,309 543,312 550,313 558,315 565,315 573,317 580,319" />  
<text x="60" y="408" text-anchor="middle">10</text>  
<text x="164" y="408" text-anchor="middle">100</text>  
<text x="268" y="408" text-anchor="middle">1,000</text>  
<text x="372" y="408" text-anchor="middle">10,000</text>  
<text x="476" y="408" text-anchor="middle">100,000</text>  
<text x="580" y="408" text-anchor="end">1,000,000</text>  
<text x="320" y="430" text-anchor="middle">number of draws (each step is 10 times more)</text>  
</svg>

At draw 14,384, the factor 2.8 average stood at 3.00 and looked finished. One draw of size 61,656 lifted it to 7.29. A draw that large this early happens in only about 1 run in 1,000.

Under the factor 2 rule, the same underlying random number produced a draw of about 15.3 million, and the average went from 12.96 to 1,077.

#### Abstract: the doubling ladder

Picture sizes as rungs: 1 to 2, 2 to 4, 4 to 8, and so on. Moving up a rung doubles the size and divides the chance by the doubling factor $d$. So each rung adds $2/d$ times as much to the mean as the rung below.

| Factor $d$ | Each higher rung adds | Running average |
| --- | --- | --- |
| More than 4 | Less than half as much | Behaves much like the bell case in the very long run |
| Above 2, up to 4 | Less, but at least half as much | **Slow convergence:** a mean exists, but rare draws keep it off target for a very long time |
| 2 or less | As much or more | **Failed convergence:** the rungs never add to a finite total, so there is no mean to reach |

**Invariant:** check whether a finite mean exists, then whether your record is long enough to have sampled the sizes that build it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit a memo

> "Flood repairs averaged $1 million over 30 years. The record is long, so reject insurance costing $4 million a year."

The town has a $20 million reserve. Comparable river towns suggest a 1\% yearly chance of a $201 million year. A consultant argues this town's chance is 0.1%. Give the two claims even starting odds. These are illustrative figures.

**1. Separate the record from the rule.** The $1 million describes what happened. The decision depends on what can happen.

**2. Ask how strongly the calm record favors the consultant.** The likelihood of 30 calm years is $0.99^{30} = 0.740$ at 1%, and $0.999^{30} = 0.970$ at 0.1%. The likelihood ratio is $0.740 / 0.970 = 0.76$.

*Why:* both claims predict calm, so calm barely separates them. Odds of 1:1 become 0.76:1, leaving a probability of about 0.43 for the 1% claim.

**3. Compute expected cost.** It is $3 million at 1\% and $1.2 million at 0.1%. Weighted by belief:

$$
0.43 \times 3 + 0.57 \times 1.2 \approx 2.0
$$

*Why:* even after crediting the calm years, the estimate is double the memo's figure.

**4. Check survival.** A $201 million bill exceeds the reserve. The chance of at least one in the next 30 years is $0.43 \times 0.26 + 0.57 \times 0.03 \approx 0.13$.

*Why:* an expected value includes paths the town may be unable to live through. Ruin is an absorbing state.

**5. State the judgment.** Insurance costs more than the expected repair bill. Its case rests on removing a roughly 13% chance of an unpayable bill, assuming the insurer can pay. The memo's "$4 million versus $1 million" comparison misses both the true size of the estimate and the risk of ruin.

#### Faded practice: your turn

> [!question] Faded Step 1: the recall record  
> A firm pays $2 million in an ordinary month. With chance 0.005 a month, a recall makes the bill $802 million. Its 60-month record has no recall.
>
> The branches are 0.995 and 0.005, which cover every case. Now find:
>
> 1. The expected monthly cost.
> 2. The chance of a 60-month record with no recall.
> 3. The running average if month 60 had instead brought the first recall.

> [!check]- Answer & Why
>
> 1. $0.995 \times 2 + 0.005 \times 802 = 6.0$, or $6 million. The rare branch supplies about $4 million of it.
> 2. $0.995^{60} \approx 0.74$. A record reading one third of the true mean is the most likely record.
> 3. $2 + (802 - 2)/60 \approx 15.33$, or $15.33 million. One month turns a large underestimate into a large overestimate.

> [!question] Faded Step 2: complete the code  
> Fill in the blank so that `average` is always the running average.
>
> 
>
```python
def running_average(draw, n):
    average = 0.0
    for i in range(1, n + 1):
        x = draw()
        average = average + __________
    return average
```

> [!check]- Answer & Why  
> `(x - average) / i`
>
> The new draw's gap from the old average is shared across all `i` draws seen so far. Dividing by the final count `n` would give the wrong running value inside the loop.

#### Misconception repair

**Tempting claim:** "A long quiet track record reveals the true average risk."

It feels right because averages do settle for many familiar quantities, and the law of large numbers sounds like a promise. Repair it in four parts:

- **Length depends on rarity.** Thirty years is short for an event with a 1% yearly chance.
- **Bell intuition does not carry over.** In a bell pattern, common values and modest departures build the mean. In a fat tail, very rare sizes can supply much of it.
- **Confidence is not accuracy.** More calm years may make a forecaster surer. Yet about 740 of the 1,000 towns would report $1 million, agree with one another, and be wrong by a factor of three.
- **The average is not your experience.** The $3 million is an average across many possible town-years. A town's own 30 years can read 1.00 or 7.67, never 3. If one bill ruins it, later calm years cannot repair its path.

Slow convergence also shows up without a chosen seed. In a separate check of 10,000 runs of the factor 2.8 rule, about 72% of 30-draw averages fell below the true mean. At 1,000 draws, about 69% still did.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "The law of large numbers guarantees our 40-year average is close to the true mean." Give two separate reasons this does not follow.

> [!check]- Answer & Why  
> Any two of these:
>
> - The law describes what happens as draws keep accumulating. It does not promise that 40 is enough.
> - It requires a finite mean, which a factor of 2 or less does not provide.
> - It requires independent draws from an unchanging rule. If conditions have shifted, old years may describe a different rule.

> [!question] 2. Compute the jump  
> After 199 draws the running average is 5. The 200th draw is 1,005. What is the new average, and what does this show?

> [!check]- Answer & Why  
> $5 + (1005 - 5)/200 = 10$.
>
> One draw doubled an average built from 199 others. A long stable stretch does not limit the size of the next gap.

> [!question] 3. Transfer: a risk memo  
> "Our data-incident cost has averaged $0.3 million for eight stable years. Budget that per incident; no extra protection is needed." Data from many similar organizations suggest that each doubling of incident cost halves the chance of exceeding it.
>
> What is wrong, and what should a better memo do?

> [!check]- Answer & Why  
> A factor of 2 means the fitted rule has **no finite mean**. The stable $0.3 million summarizes past incidents but is not a dependable long-run budget figure.
>
> Real losses may have an upper limit, which would make a mean exist. That mean could depend heavily on sizes near the limit, which eight calm years may never have tested.
>
> A better memo would:
>
> - check whether the outside data fit this organization, updating the belief as evidence arrives
> - report typical cost and large-loss exposure separately
> - name any real limit on loss and how it is enforced
> - test whether the organization survives an incident many times larger than any seen
> - consider insurance or a contractual cap, comparing its cost with the ruin it prevents

### Retention Anchors

**Core primitives**

- **Running average:** total so far divided by draws so far.
- **Law of large numbers:** with independent draws, one unchanging rule and a finite mean, the running average converges to that mean.
- **Slow convergence:** the target exists, but practical record lengths can stay far from it.
- **Failed convergence:** there is no finite mean for the average to reach.

**Causal edges**

- A new draw moves the average by its gap from the old average divided by $n$.
- Rare large case missing from the record → average reads low.
- Rare large case appears early → average may read high for a long time.
- Calm record → only weak evidence between two claims that both predict calm.

**Boundary conditions**

- A stable-looking line is not proof of convergence.
- A finite mean does not guarantee that a short record finds it.
- A correct expected value does not show that one decision-maker can survive the path.

**Next:** what makes some tails fatter than others.
