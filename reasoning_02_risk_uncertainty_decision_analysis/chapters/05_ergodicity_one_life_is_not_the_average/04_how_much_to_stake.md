## How Much to Stake

### Advance Organizer

**Goal.** By the end, you can write code that tries many stake sizes on a repeated bet, finds the one that grows wealth fastest, and shows where larger stakes make wealth shrink.

**Two refreshers.**

- *Growth Along One Path:* the **per-round growth factor** is the single multiplier that, applied every round, reproduces the typical path's result.
- *Lists, Functions and Histograms:* a function packages one calculation so that a loop can run it thousands of times and collect the results.

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Bet fraction**, $f$ | The share of your *current* wealth that you put at risk each round. $f = 0.25$ means a quarter. |
| **Growth-optimal (Kelly) fraction**, $f^*$ | The bet fraction with the largest per-round growth factor. It is named after J. L. Kelly Jr., who described it in 1956. |
| **Overbetting** | Staking more than $f^*$. |

**When this procedure applies.** You face the same kind of bet again and again, your stake scales with your wealth, and you have defensible numbers for the chances and payoffs.

---

> [!question] Entry Prediction  
> A fair coin is tossed 100 times. On heads you gain 50% of your stake. On tails you lose 40% of your stake. You start with 100, and you get exactly 50 heads and 50 tails.
>
> Which bet fraction ends with the most: 0.10, 0.25, 0.50 or 1.00? Can any of them end with less than 100?

> [!check]- Answer & Why  
> **0.25 ends highest**, at about 186. The results are 0.10 → 149, 0.25 → 186, 0.50 → 100 and 1.00 → 0.52.
>
> The bet is favorable on every toss, yet staking everything destroys more than 99% of the money. A loss shrinks the base that the next win has to work on, and this damage grows quickly as the stake gets larger.

---

### Conceptual Why + Worked Example

#### One round as a tree

```mermaid
flowchart LR
    D["Choose bet fraction f"] --> C(("Coin toss"))
    C -->|"Heads, 0.5"| W["Wealth x (1 + 0.5f)"]
    C -->|"Tails, 0.5"| L["Wealth x (1 - 0.4f)"]
```

The square box is your choice, the circle is chance, and each leaf is a multiplier on your wealth.

#### Why the average misleads

The expected gain in one round is

$$
0.5(0.5f) + 0.5(-0.4f) = 0.05f
$$

This rises steadily with $f$, so expected value alone says to stake everything. But expected value describes the **ensemble average**, meaning the average across many separate players. You live one path, with wins and losses compounding in sequence.

On that path, the long-run proportion of heads is near one half, and the order of wins and losses does not matter. So take one win and one loss together:

$$
(1 + 0.5f)(1 - 0.4f) = 1 + 0.1f - 0.2f^2
$$

- $+0.1f$ is the push from the favorable odds. Doubling the stake **doubles** it.
- $-0.2f^2$ is volatility drag, the loss caused by the swings themselves. Doubling the stake **quadruples** it.

For small stakes the push wins. For large stakes the drag wins. The per-round growth factor is the square root of that pair:

$$
g(f) = \sqrt{(1 + 0.5f)(1 - 0.4f)}
$$

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Per-round growth factor against bet fraction (svg_diagram). The curve starts at 1.00, peaks at bet fraction 0.25, returns to 1.00 at 0.50, and falls to 0.949 at 1.00.">  
<title>Growth factor vs bet fraction (svg_diagram)</title>  
<text x="320" y="16" text-anchor="middle" font-size="14" fill="currentColor">Growth factor vs bet fraction (svg_diagram)</text>  
<path d="M70 30 V270 H600" fill="none" stroke="currentColor" />  
<line x1="70" y1="64.3" x2="600" y2="64.3" stroke="currentColor" stroke-dasharray="6 4" opacity="0.5" />  
<line x1="202.5" y1="42.9" x2="202.5" y2="270" stroke="currentColor" stroke-dasharray="3 3" opacity="0.5" />  
<line x1="335" y1="64.3" x2="335" y2="270" stroke="currentColor" stroke-dasharray="3 3" opacity="0.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="70,64.3 96.5,56.6 123,50.6 149.5,46.3 176,43.8 202.5,42.9 229,43.8 255.5,46.3 282,50.6 308.5,56.6 335,64.3 388,84.9 441,112.6 467.5,129.2 494,147.6 547,190 600,240.2" />  
<circle cx="202.5" cy="42.9" r="4" fill="currentColor" />  
<circle cx="335" cy="64.3" r="4" fill="currentColor" />  
<circle cx="600" cy="240.2" r="4" fill="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="202.5" y="34" text-anchor="middle">fastest: 0.25</text>  
<text x="342" y="56">no growth: 0.50</text>  
<text x="594" y="236" text-anchor="end">all-in: 0.949</text>  
<text x="215" y="160">overbetting: above 0.25</text>  
<text x="345" y="220">shrinking: above 0.50</text>  
<text x="62" y="68" text-anchor="end">1.00</text>  
<text x="62" y="137" text-anchor="end">0.98</text>  
<text x="62" y="205" text-anchor="end">0.96</text>  
<text x="62" y="274" text-anchor="end">0.94</text>  
<text x="70" y="288" text-anchor="middle">0</text>  
<text x="202.5" y="288" text-anchor="middle">0.25</text>  
<text x="335" y="288" text-anchor="middle">0.50</text>  
<text x="467.5" y="288" text-anchor="middle">0.75</text>  
<text x="600" y="288" text-anchor="middle">1.00</text>  
<text x="335" y="310" text-anchor="middle">Bet fraction f</text>  
</g>  
</svg>

The vertical axis starts at 0.94 so that the shape is visible. A height of 1.00 means no growth.

#### The sweep in code

A **sweep** means trying every value on a grid, here 0.01, 0.02 and so on up to 1.00.

```python
def growth_factor(stake, p, up, down):
    win = 1 + up * stake        # wealth multiplier after a win
    loss = 1 - down * stake     # wealth multiplier after a loss
    return win ** p * loss ** (1 - p)   # weight each by how often it happens

best_stake = 0.0                # staking nothing is the starting candidate
best_g = 1.0                    # and it gives a factor of exactly 1
first_shrink = None             # None means "not found yet"

for i in range(1, 101):
    stake = i / 100
    g = growth_factor(stake, 0.5, 0.5, 0.4)
    if g > best_g:              # keep the best seen so far
        best_stake = stake
        best_g = g
    if g < 0.999999 and first_shrink is None:   # margin absorbs rounding error
        first_shrink = stake

print("Fastest growth at", best_stake, "factor", round(best_g, 5))
print("First shrinking stake", first_shrink)
```

Output:

```text
Fastest growth at 0.25 factor 1.00623
First shrinking stake 0.51
```

With probability $p = 0.5$, `win ** p * loss ** (1 - p)` is the square root of the pair from above. A stake of 0.50 gives no growth, so 0.51 is the first grid value that shrinks.

#### Check it by simulation

```python
import random

def one_life(stake):
    wealth = 100.0
    for r in range(100):
        if random.random() < 0.5:
            wealth = wealth * (1 + 0.5 * stake)
        else:
            wealth = wealth * (1 - 0.4 * stake)
    return wealth

for stake in [0.25, 0.50, 1.00]:
    results = []
    for run in range(10001):
        results.append(one_life(stake))
    results.sort()                      # order from poorest to richest
    print(stake, round(results[5000], 2))   # middle entry = median player
```

The medians should come out at 186.1, 100.0 and 0.52. Compare them with the **mean** wealth, calculated exactly as $100(1 + 0.05f)^{100}$:

| Bet fraction | Median player | Mean across players |
| --- | --- | --- |
| 0.10 | 149 | 165 |
| 0.25 | **186** | 346 |
| 0.40 | 149 | 724 |
| 0.50 | 100 | 1,181 |
| 0.75 | 15 | 3,970 |
| 1.00 | 0.52 | **13,150** |

The mean keeps rising because a few extremely lucky players become enormously rich and pull it up. The median player, who stands for the typical life, does best at 0.25. Stakes of 0.10 and 0.40 grow equally fast, but 0.40 swings four times as far each round.

#### A shortcut to check your sweep

For a bet with two outcomes, where `up` and `down` are the gain and loss per unit staked:

$$
f^* = \frac{p}{\text{down}} - \frac{1-p}{\text{up}}
$$

Here that is $0.5/0.4 - 0.5/0.5 = 0.25$, which matches the sweep. The derivation needs calculus, so treat the formula as a check.

---

### Faded Example

A coin lands in your favor with probability 0.6. You gain 100% of your stake on a win and lose 100% of it on a loss. Fill in the blanks.

> [!question] Complete the sweep
>
> 
>
```python
def growth_factor(stake):
    win = 1 + 1.0 * stake
    loss = ______                      # (a)
    return win ** ____ * loss ** ____  # (b)
```
>
> (c) With a calculator, find $g(0.2)$ and $g(0.4)$.
>
> (d) The expected value is positive. What does staking 0.4 every round do to the typical path?

> [!check]- Answer & Why  
> **(a)** `1 - 1.0 * stake`, because a loss removes the whole stake and leaves the rest of your wealth.
>
> **(b)** `0.6` and `0.4`. Each multiplier is weighted by how often it occurs on a long path.
>
> **(c)** $g(0.2) = 1.2^{0.6} \times 0.8^{0.4} \approx 1.0203$. $g(0.4) = 1.4^{0.6} \times 0.6^{0.4} \approx 0.9976$.
>
> **(d)** It **shrinks**. The factor is below 1 even though each round has an expected gain of 0.2 per unit staked. The sweep puts the fastest growth at 0.2 and the first shrinking grid value at 0.39. The shortcut agrees on the peak: $0.6 - 0.4 = 0.2$.
>
> In the first example, growth stopped at exactly twice $f^*$. Here it stops a little below twice $f^*$. Find the point by sweeping instead of assuming "double".

---

### Boundary Conditions & Failure Modes

#### The probability is wrong

In *Flip Points* you asked how wrong a number can be before the decision changes. Ask the same of $p$. In the first bet you stake 0.25, believing $p = 0.5$.

| True $p$ | Actual $f^*$ | Growth factor at 0.25 | Growth factor at 0.125 |
| --- | --- | --- | --- |
| 0.50 | 0.25 | 1.0062 | 1.0047 |
| 0.45 | 0.025 | 0.9951 | 0.9991 |

The flip point for a stake of 0.25 is about $p = 0.472$. An error of three percentage points turns growth into shrinkage.

This is why calibration matters. $p$ is often a degree of belief, and feeling confident does not show that the belief is accurate. If your hit rate runs below your stated confidence, your "optimal" stake is an overbet.

Staking half of $f^*$ gives up some growth and leaves more room for error. **[Inference]** When $p$ is a judgment call, a fraction of the Kelly stake is usually the more defensible choice.

#### Other limits

| Situation | What changes |
| --- | --- |
| Expected value is zero or negative | The best stake is 0. No bet size creates an edge. |
| One decision that will never repeat | A long-path growth factor is a weak guide. Look directly at each leaf and whether you can bear it. |
| Stake is a fixed amount | It does not scale with wealth, so losses can reach ruin, an absorbing state. |
| More than two outcomes | Multiply every outcome's factor raised to its probability, then sweep. The two-outcome shortcut no longer applies. |
| You need the money soon | Fastest long-run growth is not the same as safety. |

"Growth-optimal" does not promise a profit. In the first bet at 0.25, you need at least 48 heads in 100 tosses to finish ahead. About **31% of players** get fewer and end below 100.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A repeated bet wins with probability 0.4. A win gains 200% of the stake, and a loss takes all of the stake.
>
> 1. Write the sweep. Report the fastest-growth fraction and the first shrinking fraction.
> 2. A colleague says, "Expected value is positive, so stake half every time." Starting from 100, what does the typical path hold after 50 rounds?

> [!check]- Answer & Why  
> **1.** Call `growth_factor(stake, 0.4, 2.0, 1.0)` inside the worked example's loop. The fastest growth is at **0.10** (factor about 1.0098). The first shrinking grid value is **0.21**. The shortcut gives $0.4 - 0.6/2 = 0.10$.
>
> **2.** A typical 50 rounds has 20 wins and 30 losses. At a stake of 0.5, a win multiplies wealth by 2 and a loss by 0.5:
>
> $$
> 100 \times 2^{20} \times 0.5^{30} = \frac{100}{1024} \approx 0.10
> $$
>
> The expected value is $+0.2$ per unit staked, so the mean across players rises to about 11,700. The typical player loses 99.9%. The colleague used the ensemble average to answer a question about one path.

> [!question] Transfer: a strategy memo  
> A memo says: "We will put 60% of our capital into each project, one after another. The team is 70% confident of success. Success returns a 60% gain on the money put in, and failure loses all of it. Expected value is positive, so this maximizes growth."
>
> Records show that of 100 past projects the team rated "70%", 65 succeeded. Evaluate the memo.

> [!check]- Answer & Why  
> **The 60% stake shrinks capital even if the team is right.** At $p = 0.7$, $f^* = 0.7 - 0.3/0.6 = 0.20$, and the growth factor at 0.6 is about 0.942 per project.
>
> **The record makes it worse.** At $p = 0.65$, $f^*$ falls to about **0.07**. The factor at 0.6 is about 0.886. Even a stake of 0.20 now shrinks (about 0.996).
>
> **Recommendation:** stake no more than about 0.07, and consider less. A rate from 100 cases still carries sample noise, and a somewhat lower true rate would remove the edge entirely: expected value reaches zero at $p = 0.625$.
>
> **Also check:** are these past projects a fair reference class for the new ones? Does one project's outcome change the chance of the next? The calculation assumes it does not.

---

### Retention Anchors

**Decision triggers**

- "Positive expected value, so bet big": ask how much, how often, and on whose path.
- "We are confident": ask for the hit rate at that confidence level.
- A repeated stake that scales with wealth: sweep the fraction.

**Invariants**

- Expected value answers *whether* there is an edge. The growth factor helps answer *how much* to stake.
- A growth factor above 1 grows the typical path, and below 1 shrinks it.
- Past $f^*$, a bigger stake means slower growth **and** bigger swings.

**Common error traps**

- Believing a bigger stake on a favorable bet always builds more long-run wealth.
- Reading the mean player's wealth as your own likely result.
- Treating "twice Kelly" as the exact shrinking point for every bet.
- Treating $f^*$ as precise when $p$ is a guess.
