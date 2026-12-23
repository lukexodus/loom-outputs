## Maximum Likelihood by Grid Search

### Advance Organizer

**Goal.** You see some coin flips, but you don't know the coin's chance of heads, $p$. By the end you can score possible values of $p$ against the data, pick the best one, and say what that pick does *not* prove.

**What you already have**

- **Judging estimators (ch01.it03):** an estimator is a rule that turns a sample into a guess, and you judge it by its bias (average miss), variance (scatter) and mean squared error.
- **Bernoulli and binomial (ch00.it07):** a Bernoulli trial is one yes/no event with success chance $p$, and a binomial counts the successes in several independent trials.
- **Exponents and logarithms (ch00.it08):** an exponent is repeated multiplication, and a logarithm undoes it and turns products into sums.

**When this procedure applies.** You have data, you are willing to assume a **model** (a stated recipe for how the data were produced), and that recipe has an unknown number in it.

Our data are 10 flips, with H for heads and T for tails:

$$
\text{HHTHTHHHTH} \qquad (7 \text{ heads}, 3 \text{ tails})
$$

Our model is that every flip has the same chance $p$ of heads, and the flips are independent.

> [!question] Entry Prediction
>
> 1. Which value of $p$ gives this exact sequence the highest probability: 0.5, 0.7 or 0.9?
> 2. Suppose you compute that probability for $p = 0.1, 0.3, 0.5, 0.7, 0.9$ and add the five results. Will you get 1?

> [!check]- Answer & Why
>
> 1. **0.7.** A coin with $p=0.7$ produces about 7 heads in 10 more readily than the others do. At $p = 0.9$, getting three tails is hard.
> 2. **No.** The total is about 0.0038. These are five probabilities of the *same* sequence under five *different* coins. They do not split one whole into parts, so nothing forces them to add to 1.

### Conceptual Why + Worked Example

#### Step 1: Simulate first

**Why:** if a candidate coin rarely produces what you saw, it explains your data poorly. So build each candidate coin, run it many times, and count how often it reproduces the exact sequence.

```python
import random

data = "HHTHTHHHTH"
runs = 200_000

def one_sequence(p, n):
    flips = ""
    for i in range(n):
        if random.random() < p:      # happens with chance p
            flips = flips + "H"
        else:
            flips = flips + "T"
    return flips

random.seed(1)                       # makes the run repeatable
for p in [0.1, 0.3, 0.5, 0.7, 0.9]:  # candidate coins
    hits = 0
    for r in range(runs):
        if one_sequence(p, len(data)) == data:
            hits = hits + 1
    print(p, hits, hits / runs)
```

Output:

```plaintext
0.1 0 0.0
0.3 17 8.5e-05
0.5 207 0.001035
0.7 479 0.002395
0.9 106 0.00053
```

(`8.5e-05` means $8.5 \times 10^{-5}$, or 0.000085.) The coin with $p=0.7$ reproduced the data most often.

#### Step 2: Compute the same scores exactly

**Why multiply:** the flips are independent, so the probability of the whole sequence is the product of the probabilities of each flip. Each H contributes $p$ and each T contributes $1-p$:

$$
L(p) = p^7(1-p)^3
$$

| Candidate $p$ | Simulated fraction | Exact $L(p)$ |
| --- | --- | --- |
| 0.1 | 0 | 0.000000073 |
| 0.3 | 0.000085 | 0.000075 |
| 0.5 | 0.001035 | 0.000977 |
| **0.7** | **0.002395** | **0.002224** |
| 0.9 | 0.000530 | 0.000478 |

The simulation is close to the formula but not identical, because it rests on random draws. The zero at $p=0.1$ does not mean "impossible": the exact chance is so small that 200,000 runs will usually miss it.

$L(p)$ is called the **likelihood** of $p$: *the probability of the observed data, calculated as if $p$ were the coin's true value.*

In ch00.it07 you held $p$ fixed and asked about different possible data. Here you **hold the data fixed and vary $p$**. That makes likelihood a function of the parameter.

If you record only "7 heads", the binomial model multiplies every score by 120, the number of orders that give 7 heads. Multiplying every score by the same positive number leaves the winner unchanged.

#### Step 3: Take the peak of the grid

A **grid** is a list of candidate values to try. **Maximizing over the grid** means scoring every candidate and keeping the one with the largest score. The winner is written $\hat p$ ("p-hat", a guess made from data). Here $\hat p = 0.7$.

#### Step 4: Take logs

**Why:** products of many probabilities become extremely small. Logs turn the product into a sum:

$$
\log L(p) = 7\ln p + 3\ln(1-p)
$$

Here $\ln$ is the **natural logarithm**, the logarithm with base $e \approx 2.718$. It is `math.log` in Python.

| $p$ | $7\ln p$ | $3\ln(1-p)$ | $\log L(p)$ |
| --- | --- | --- | --- |
| 0.1 | −16.12 | −0.32 | −16.43 |
| 0.3 | −8.43 | −1.07 | −9.50 |
| 0.5 | −4.85 | −2.08 | −6.93 |
| **0.7** | **−2.50** | **−3.61** | **−6.11** |
| 0.9 | −0.74 | −6.91 | −7.65 |

The logs are negative because the likelihoods are below 1. "Largest" means closest to zero here, so −6.11 wins.

**Why the winner cannot change:** $\ln$ is always increasing. If one positive score is bigger than another, its log is bigger too. The heights change, but the ranking does not.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 410" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Likelihood and log-likelihood peak at the same p (svg_diagram)</title>  
<text x="70" y="18" font-weight="bold">Likelihood L(p) (svg_diagram)</text>  
<text x="70" y="215" font-weight="bold">Log-likelihood, ln L(p)</text>  
<path d="M70 30V160H530 M70 230V370H530" fill="none" stroke="currentColor" />  
<text x="62" y="164" text-anchor="end">0</text>  
<text x="62" y="112" text-anchor="end">0.001</text>  
<text x="62" y="60" text-anchor="end">0.002</text>  
<text x="62" y="275" text-anchor="end">−10</text>  
<text x="62" y="358" text-anchor="end">−20</text>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="2.5" points="70,160 81.5,160 93,160 104.5,160 116,160 127.5,160 139,159.9 150.5,159.9 162,159.7 173.5,159.3 185,158.7 196.5,157.6 208,156.1 219.5,153.9 231,150.8 242.5,146.8 254,141.6 265.5,135.2 277,127.7 288.5,118.9 300,109.2 311.5,98.7 323,87.9 334.5,77 346,66.8 357.5,57.8 369,50.7 380.5,46 392,44.4 403.5,46.1 415,51.5 426.5,60.5 438,72.8 449.5,87.5 461,103.7 472.5,120.1 484,135.1 495.5,147.3 507,155.5 518.5,159.3 530,160" />  
<polyline fill="none" stroke="`#d97706`" stroke-width="2.5" points="93,362.8 104.5,340.1 116,324.2 127.5,312 139,302.2 150.5,294.1 162,287.1 173.5,281.1 185,275.8 196.5,271.2 208,267 219.5,263.3 231,260 242.5,257 254,254.3 265.5,251.8 277,249.6 288.5,247.7 300,245.9 311.5,244.4 323,243 334.5,241.9 346,240.9 357.5,240.2 369,239.6 380.5,239.2 392,239.1 403.5,239.3 415,239.7 426.5,240.4 438,241.4 449.5,243 461,245.1 472.5,247.9 484,251.8 495.5,257.3 507,265.8" />  
<line x1="392" y1="30" x2="392" y2="370" stroke="currentColor" stroke-dasharray="5 4" />  
<g fill="`#2563eb`"><circle cx="116" cy="160" r="4" /><circle cx="208" cy="156.1" r="4" /><circle cx="300" cy="109.2" r="4" /><circle cx="392" cy="44.4" r="5" /><circle cx="484" cy="135.1" r="4" /></g>  
<g fill="`#d97706`"><circle cx="116" cy="324.2" r="4" /><circle cx="208" cy="267" r="4" /><circle cx="300" cy="245.9" r="4" /><circle cx="392" cy="239.1" r="5" /><circle cx="484" cy="251.8" r="4" /></g>  
<g text-anchor="middle"><text x="116" y="387">0.1</text><text x="208" y="387">0.3</text><text x="300" y="387">0.5</text><text x="392" y="387">0.7</text><text x="484" y="387">0.9</text><text x="300" y="405">candidate p</text></g>  
</svg>

#### Step 5: Let a loop search a finer grid

```python
import math

best_p = None
best_score = -math.inf            # lower than any real score
for i in range(1, 100):           # p = 0.01, 0.02, ..., 0.99
    p = i / 100
    score = 7 * math.log(p) + 3 * math.log(1 - p)
    if score > best_score:        # keep the best seen so far
        best_p = p
        best_score = score
print(best_p, best_score)
```

It prints `0.7 -6.108643020548935`. For this coin model the peak lands at (number of heads)/(number of flips). I state that pattern without proof, and you can check it against any grid.

The whole procedure:

```mermaid
flowchart TD
    D["Data, held fixed"] --> S["Score each p: probability of the data"]
    M["Assumed model: same p, independent flips"] --> S
    G["Grid of candidate p values"] --> S
    S --> L["Take logs: same ranking"]
    L --> W["Keep the largest: p-hat"]
    M -. "model flaws pass through" .-> W
```

#### Trap 1: "$L(p)$ is the probability that $p$ is true"

It is not. $L(p)$ is $P(\text{data} \mid p)$, the chance of the data *given* $p$. The claim asks for $P(p \mid \text{data})$, which has the condition the other way round.

A bag holds 99 fair coins and 1 two-headed coin. You draw one at random, flip it 5 times and get HHHHH.

- The likelihood of $p = 1$ (two-headed) is $1$.
- The likelihood of $p = 0.5$ (fair) is $(0.5)^5 = 1/32$.

The two-headed coin has 32 times the likelihood. Now count what you would expect from 3,200 repeats of the whole experiment:

| Coin drawn | Times drawn | Times it shows HHHHH |
| --- | --- | --- |
| Two-headed | 32 | 32 |
| Fair | 3,168 | 99 |
| Total | 3,200 | 131 |

So $P(\text{two-headed} \mid \text{HHHHH}) = 32/131 \approx 0.24$. The candidate with the highest likelihood is still probably *not* the coin in your hand. The answer depended on the mix of coins in the bag, which likelihood never used.

#### Trap 2: "Likelihoods across all values of $p$ must sum to 1"

Take just 2 flips and list every possible outcome for three coins:

|  | HH | HT | TH | TT | **Row sum** |
| --- | --- | --- | --- | --- | --- |
| $p=0.2$ | 0.04 | 0.16 | 0.16 | 0.64 | **1** |
| $p=0.5$ | 0.25 | 0.25 | 0.25 | 0.25 | **1** |
| $p=0.8$ | 0.64 | 0.16 | 0.16 | 0.04 | **1** |
| **Column sum** | **0.93** | **0.57** | **0.57** | **0.93** |  |

A **row** fixes the coin and covers all outcomes, so it must sum to 1. A likelihood is read down a **column**: one observed outcome across different coins. Nothing requires a column to sum to 1, and adding more candidates changes its total.

### Faded Example

New data: **TTHTTTHT** (8 flips). Candidates: $p = 0.1, 0.2, 0.3, 0.4, 0.5$.

> [!question] Fill the blanks  
> **Step A.** Count: heads = ____, tails = ____.
>
> **Step B.** Write the model's score: $L(p) = $ ____, so $\log L(p) = $ ____.
>
> **Step C.** Complete the table.
>
| $p$ | $\ln p$ | $\ln(1-p)$ | $\log L(p)$ |
| --- | --- | --- | --- |
| 0.1 | −2.3026 | −0.1054 | −5.24 |
| 0.2 | −1.6094 | −0.2231 | ____ |
| 0.3 | −1.2040 | −0.3567 | ____ |
| 0.4 | −0.9163 | −0.5108 | ____ |
| 0.5 | −0.6931 | −0.6931 | −5.54 |
>
> **Step D.** $\hat p$ on this grid = ____.
>
> **Step E.** Is $\hat p$ certainly the best of *all* values from 0 to 1? Why or why not?

> [!check]- Answer & Why  
> **A.** 2 heads, 6 tails.
>
> **B.** $L(p) = p^2(1-p)^6$ and $\log L(p) = 2\ln p + 6\ln(1-p)$. The exponents count how often each face appeared.
>
> **C.** 0.2 gives **−4.56**, 0.3 gives **−4.55**, and 0.4 gives **−4.90**.
>
> **D.** $\hat p = 0.3$, narrowly, because −4.55 is slightly closer to zero than −4.56.
>
> **E.** No. A grid only compares the values on its list. The heads fraction is $2/8 = 0.25$, which is not listed. It scores $2\ln 0.25 + 6\ln 0.75 = -4.50$, beating both 0.2 and 0.3. Near-equal neighbors are a good reason to search more finely between them.

### Boundary Conditions & Failure Modes

#### The model is wrong

Compare **HHTHTHHHTH** with **HHHHHHHTTT**. Both have 7 heads and 3 tails, so both get exactly $p^7(1-p)^3$ and $\hat p = 0.7$.

The second sequence might come from a "sticky" process, where each flip tends to repeat the one before. Our model assumes independence, so it cannot register that pattern. A finer grid or a log will not help. **The answer inherits the flaws of the assumed model.** The peak is the best candidate *within* the model, not evidence that the model is right.

#### The numbers or the grid mislead

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Coarse grid | With 5 heads in 8, the grid 0.1, 0.3, 0.5, 0.7, 0.9 picks 0.7, though 0.625 scores higher | Search finer near the winner |
| All heads (3 of 3) | The score rises all the way to $p=1$, so a grid stopping at 0.99 picks its edge | Report the edge; 3 flips do not show that tails are impossible |
| $p = 0$ or $1$ with logs | `math.log(0)` raises an error | Keep the grid inside 0 and 1, or handle those ends separately |
| Very long data | The product becomes too small for the computer and turns into 0 (**underflow**) | Add logs instead of multiplying |

For 1,400 heads and 600 tails, a search using `p**1400 * (1-p)**600` reports `0.01` with score `0.0`. Every candidate became zero, so the first one stayed "best". The log version correctly reports `0.7`, with score about −1221.7. Logs keep the same peak in exact arithmetic, and on a computer they also preserve it.

#### One sample is one answer

$\hat p$ comes from an estimator, so another sample can give another value. A coin with true $p=0.7$ can produce 5 heads in 10, and then $\hat p = 0.5$. "Most likely" does not mean "close to the truth" in every sample.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the keys.

> [!question] Problem: a new set of flips  
> Data: **HHHTHH**. Candidates: $p = 0.5, 0.7, 0.8, 0.9$. Assume independent flips with the same $p$. Use the logarithm values from the tables and facts below: $\ln 0.8 = -0.2231$, $\ln 0.2 = -1.6094$, $\ln 0.9 = -0.1054$, $\ln 0.1 = -2.3026$, $\ln 0.7 = -0.3567$, $\ln 0.3 = -1.2040$, $\ln 0.5 = -0.6931$.
>
> 1. Score each candidate with $L(p)$ and pick the winner.
> 2. Confirm the winner using $\log L(p)$.
> 3. Is your winner the best value anywhere between 0 and 1?
> 4. A friend says: "$L(0.8)$ divided by the sum of all four scores is 0.34, so there is a 34% chance that $p = 0.8$." What is wrong?

> [!check]- Answer & Why  
> There are 5 heads and 1 tail, so $L(p) = p^5(1-p)$.
>
| $p$ | $L(p)$ | $\log L(p)$ |
| --- | --- | --- |
| 0.5 | 0.0156 | −4.16 |
| 0.7 | 0.0504 | −2.99 |
| **0.8** | **0.0655** | **−2.72** |
| 0.9 | 0.0590 | −2.83 |
>
> 1. and 2. $\hat p = 0.8$ on both scales, because taking the log preserves order.
> 2. No. The heads fraction $5/6 \approx 0.833$ lies between grid points and scores slightly higher, about 0.0670.
> 3. Likelihood is the chance of the data given $p$, not the chance of $p$. Dividing by the sum makes four numbers add to 1, but that does not by itself make them probabilities of truth. The friend's figure treats the four listed values as the only options, equally plausible before the flips. Neither assumption came from the data. Adding candidates would change the 34%.

> [!question] Transfer: tickets in a box  
> A box holds tickets numbered $1, 2, \ldots, N$, and $N$ is unknown. You draw three times, putting each ticket back, and see **4, 11, 7**. Assume every ticket is equally likely on every draw and the draws are independent. Candidates: $N = 5, 10, 11, 15, 20$.
>
> 1. What is $L(N)$? Consider what happens if $N$ is smaller than a ticket you saw.
> 2. Which candidate wins?
> 3. Across many repeated samples, does "take the peak" tend to guess $N$ too high, too low or neither?
> 4. Name one way the model could be wrong.

> [!check]- Answer & Why
>
> 1. If $N \ge 11$, each observed ticket has chance $1/N$, so $L(N) = (1/N)^3$. If $N < 11$, drawing 11 is impossible, so $L(N) = 0$.
> 2. The scores are 0 for $N=5$ and $N=10$, about 0.00075 for 11, 0.00030 for 15 and 0.00013 for 20. So $\hat N = 11$. The smallest box that can hold everything you saw makes those particular draws most probable.
> 3. **Too low.** The peak is always the largest ticket drawn, which can never exceed the true $N$ and is often below it. Its average is therefore below $N$: the rule is biased downward. Maximum likelihood does not guarantee an unbiased estimator.
> 4. For example, high-numbered tickets might be stuck at the bottom of the box. Then "equally likely" is false, and the calculation cannot detect that by itself.

### Retention Anchors

**Decision trigger:** "I have data and a model with an unknown number. Which value makes these data most probable?"

**The procedure**

1. State the model.
2. Hold the data fixed.
3. Score each candidate by the probability of the data, or by its log.
4. Keep the largest score.
5. Check the grid's spacing and edges, then question the model.

**Invariants**

- Logs change the heights of positive scores, never their ranking.
- Multiplying every score by the same positive number never moves the peak.

**Error traps**

- $L(p)$ is $P(\text{data} \mid p)$, **not** $P(p \mid \text{data})$.
- Likelihoods across values of $p$ **need not sum to 1**.
- The best grid point is only the best point you tried.
- The best value inside a wrong model can still be a bad answer.
