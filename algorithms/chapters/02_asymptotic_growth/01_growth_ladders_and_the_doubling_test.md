## Growth ladders and the doubling test

### Advance Organizer

In the previous chapter you learned to count steps: a single loop costs about $n$, a nested loop costs about $n \cdot n$, and a loop that keeps halving costs $\log_2 n$ (the number of halvings from $n$ down to 1). Each count gave a cost function $T(n)$, the worst-case number of unit-cost steps on an input of size $n$.

Counting exactly every time is slow, and the exact count depends on details nobody cares about, such as whether a step is one machine instruction or three. What we usually need to know is simpler: **if the input gets bigger, how much worse does the cost get, and which algorithm will still be usable?**

This unit gives you three tools:

1. **The doubling test**: one question to ask any cost function.
2. **The growth ladder**: five common shapes of cost, ordered from gentlest to harshest.
3. **The constant-factor tension**: when a big multiplier in front of a cost matters, and when it stops mattering.

Two quick refreshers. An exponent counts repeated doubling, so $2^n$ is 1 doubled $n$ times. And $\log_2 n$ answers "how many times must I halve $n$ to reach 1?", so $\log_2 1024 = 10$ because $1024 = 2^{10}$.

Here "grows like" is used informally. A later unit turns it into an exact definition.

> [!question] Entry Prediction  
> Four programs work on a list of $n$ items. Their step counts at $n = 1024$ are given in brackets.
>
> - **S** does one step per item. [1,024 steps]
> - **P** does one step for every ordered pair $(i, j)$ of items. [1,048,576 steps]
> - **H** keeps discarding half the list until one item remains, with one step per halving. [10 steps]
>
> The list now doubles to $n = 2048$. **Commit to a step count for each of S, P, and H before opening the answer.**
>
> > [!check]- Answer & Why  
> > **S: 2,048. P: 4,194,304. H: 11.** S has one step per item, so twice the items means twice the steps. P has $n \cdot n$ steps, and $(2n)^2 = 4n^2$, so it multiplies by 4. H gains only one extra halving, because $2048 = 2^{11}$. The same doubling of the input did three different things to the cost: it multiplied by 2, multiplied by 4, and added 1. The rest of this unit explains that pattern.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (five small programs)

Here are five programs. `step()` stands for one unit-cost step. Read them at auditing level and count how many times `step()` runs.

```python
# S: one pass                        -> n steps
for i in range(n):
    step()

# P: every pair                      -> n * n steps
for i in range(n):
    for j in range(n):
        step()

# H: keep half (n a power of two)    -> log2(n) steps
j = n
while j > 1:
    j = j // 2
    step()

# N: H run once per item             -> n * log2(n) steps
for i in range(n):
    j = n
    while j > 1:
        j = j // 2
        step()

# A: every on/off setting of n switches -> 2^n steps
for setting in range(2 ** n):
    step()
```

Program A runs $2^n$ times because each of $n$ switches has 2 states, and the product rule gives $2 \cdot 2 \cdots 2 = 2^n$ settings.

To feel the difference, suppose one step takes one nanosecond (a billionth of a second). Program A at $n = 32$ takes $2^{32}$ nanoseconds, about **4.3 seconds**. Double the input to $n = 64$ and it takes $2^{64}$ nanoseconds, about **585 years**.

#### Stage 2: Representational (the numbers, side by side)

Steps for each program at $n = 16, 32, 64$:

| $n$ | $\log_2 n$ | $n$ | $n\log_2 n$ | $n^2$ | $2^n$ |
| --- | --- | --- | --- | --- | --- |
| 16 | 4 | 16 | 64 | 256 | 65,536 |
| 32 | 5 | 32 | 160 | 1,024 | 4,294,967,296 |
| 64 | 6 | 64 | 384 | 4,096 | about $1.8 \times 10^{19}$ |

Now divide each column's value at $2n$ by its value at $n$:

| Doubling | $\log_2 n$ | $n$ | $n\log_2 n$ | $n^2$ | $2^n$ |
| --- | --- | --- | --- | --- | --- |
| 16 → 32 | 1.25 | 2 | 2.5 | 4 | 65,536 |
| 32 → 64 | 1.20 | 2 | 2.4 | 4 | 4,294,967,296 |

Look for the trends. The $\log_2 n$ ratio is sinking toward 1. The $n\log_2 n$ ratio is sinking toward 2 from above. The $n$ and $n^2$ ratios never move. The $2^n$ ratio is enormous and itself keeps growing.

#### Stage 3: Abstract (the rule)

Compute the ratio exactly for each rung, using $\log_2(2n) = 1 + \log_2 n$ and $(2n)^2 = 4n^2$:

| Rung | $T(n)$ | $T(2n)/T(n)$ | What doubling does |
| --- | --- | --- | --- |
| logarithmic | $\log_2 n$ | $1 + \dfrac{1}{\log_2 n}$ | adds 1 to the cost |
| linear | $n$ | $2$ | doubles the cost |
| "n log n" | $n\log_2 n$ | $2\left(1 + \dfrac{1}{\log_2 n}\right)$ | a bit more than doubles |
| quadratic | $n^2$ | $4$ | quadruples the cost |
| exponential | $2^n$ | $2^n$ | squares the cost |

```mermaid
flowchart LR
    D["n doubles: n becomes 2n"] --> L["log n: cost rises by 1, ratio near 1"]
    D --> N["n: cost x2"]
    D --> NL["n log n: cost x2 plus a little, ratio just above 2"]
    D --> Q["n squared: cost x4"]
    D --> E["2 to the n: cost is squared, ratio is 2 to the n"]
```

**The doubling test:** for large $n$, compute or measure $T(2n)/T(n)$. The ratio tells you which rung the cost sits on.

**The growth ladder** is the order $\log n,\ n,\ n\log n,\ n^2,\ 2^n$, from gentlest to harshest. Each rung is eventually worse than every rung below it. This unit shows that with numbers. A proof comes later.

#### Worked Example 1: a 1000× handicap

Algorithm A costs $T_A(n) = 1000n$ steps. Algorithm B costs $T_B(n) = n^2$ steps. B has a 1000× smaller multiplier on the front. Which is better?

1. **Doubling test.** A has ratio 2 and B has ratio 4. *Why this matters:* B's cost compounds faster with every doubling.
2. **Find the tie.** Set $1000n = n^2$. Since $n > 0$, divide both sides by $n$ to get $n = 1000$. *Why:* at the tie, neither is ahead, so it marks where the winner flips.
3. **Check below the tie.** At $n = 10$, A costs 10,000 and B costs 100, so B wins. *Why:* the small multiplier helps while $n$ is small.
4. **Check above the tie.** At $n = 10^6$, A costs $10^9$ and B costs $10^{12}$, so A is 1000× cheaper. *Why:* the ratio $T_B/T_A = n/1000$ doubles every time $n$ doubles, so the 1000× handicap is erased after about 10 doublings ($2^{10} = 1024$) and then reversed.

**Conclusion:** B wins only for $n < 1000$. A wins for every larger input.

#### Worked Example 2: reading the rung from timings

A program takes 5 s on 10,000 items and 20 s on 20,000 items. Predict the time for 80,000 items.

1. **Ratio.** $20/5 = 4$. *Why:* the doubling test ratio is the evidence.
2. **Match the rung.** A ratio of 4 means quadratic. *Why:* only the $n^2$ rung multiplies by exactly 4 per doubling.
3. **Count doublings.** 20,000 → 40,000 → 80,000 is two doublings.
4. **Multiply.** $20 \times 4 \times 4 = 320$ s. *Why:* each doubling multiplies the cost by 4.

#### Faded Example 1

A program takes 2 s on 50,000 items and 4.2 s on 100,000 items. Predict its time on 400,000 items.

> [!question]  
> Step 1: Compute the ratio $4.2/2$. Step 2: Say which rung it matches. Step 3: Decide how much each *further* doubling multiplies the time by. Step 4: Predict the time.
>
> > [!check]- Answer & Why  
> > The ratio is 2.1, slightly above 2, so the rung is $n\log_2 n$. Each further doubling multiplies the time by a bit more than 2 (about 2.12 and 2.11). From 100,000 to 400,000 is two doublings, so $4.2 \times 2.1 \times 2.1 \approx 19$ s. A plain linear program would give about 17 s. The small extra from the $\log_2 n$ factor is the signature of this rung.

#### Faded Example 2

> [!question]  
> Algorithm C costs $200n$ steps and Algorithm D costs $2n^2$ steps. Find where they tie, and say who wins at $n = 100{,}000$ and by how much.
>
> > [!check]- Answer & Why  
> > Set $200n = 2n^2$ and divide by $2n$ to get $n = 100$. For $n > 100$, D's higher rung has overtaken C. At $n = 10^5$, C costs $2 \times 10^7$ and D costs $2 \times 10^{10}$, so C wins by a factor of 1000. The ratio $T_D/T_C = n/100$ has grown to 1000.

### First-Principles Mechanism & Misconceptions

**Why the doubling test sees growth and ignores constants.** Write a cost as $T(n) = a \cdot f(n)$, where $a$ is a fixed multiplier (the *constant factor*) and $f$ is the shape. Then

$$
\frac{T(2n)}{T(n)} = \frac{a\, f(2n)}{a\, f(n)} = \frac{f(2n)}{f(n)}.
$$

The $a$ cancels. The ratio reports only the shape, which is the *growth rate*. Constant factors do not disappear from the cost. The doubling test just cannot see them.

**Why a higher rung eventually loses.** A constant factor is a *one-time* gap, like 1000×. A higher rung adds a *repeating* penalty. Going from linear to quadratic, every doubling of $n$ makes the quadratic one lose another factor of 2. A one-time gap cannot survive a repeating penalty.

**Boundary condition: the test needs large $n$.** Take $T(n) = n^2 + 100n$. The $100n$ is a *lower-order term*, a smaller piece added on. At $n = 10$ the cost is 1,100, and at $n = 20$ it is 2,400, a ratio of 2.18. That looks linear, but it is misleading. At $n = 100{,}000$ the ratio is about 3.998. Small inputs are dominated by the smaller piece, so read the ratio at large $n$.

#### Misconception 1: "The smaller constant is always faster"

> [!question]  
> **Predict:** A costs $1000n$ and B costs $n^2$. A learner says, "B's multiplier is 1000× smaller, so B is faster." Is that true at $n = 100$? At $n = 10^6$?
>
> > [!check]- Answer & Why  
> > **Refute:** At $n = 100$, B costs 10,000 and A costs 100,000, so B wins. At $n = 10^6$, B costs $10^{12}$ and A costs $10^9$, so A wins by 1000×. **Repair:** the constant factor decides the winner for small $n$, but growth rate decides for large $n$. There is always a crossover when the rungs differ (here at $n = 1000$).

#### Misconception 2: "log n is a big factor, comparable to n"

> [!question]  
> **Predict:** How many halvings does it take to shrink a list of one billion ($\approx 2^{30}$) items to 1? Is that closer to 30 or to a million?
>
> > [!check]- Answer & Why  
> > **Refute:** It takes about 30 halvings, because $2^{30} \approx 10^9$. Each doubling of $n$ adds just 1 to $\log_2 n$, so $\log_2 n$ crawls: about 10 at a thousand, 20 at a million, 30 at a billion. **Repair:** $\log n$ is nearly flat. Even a 1000× handicap on it ($1000\log_2 n$) falls below $n$ once $n$ reaches 16,384: at $n = 16{,}384 = 2^{14}$ that is 14,000 versus 16,384.

### Contrasting Cases

| Case | Costs | Doubling ratios | Small-$n$ winner | Large-$n$ winner | Tie near |
| --- | --- | --- | --- | --- | --- |
| 1 | $1000n$ vs $n^2$ | 2 vs 4 | $n^2$ | $1000n$ | $n = 1000$ |
| 2 | $1000\log_2 n$ vs $n$ | about 1.0 vs 2 | $n$ | $1000\log_2 n$ | $n \approx 14{,}000$ |
| 3 | $10^6 n^2$ vs $2^n$ | 4 vs $2^n$ | $2^n$ | $10^6 n^2$ | $n = 30$ |
| **Non-example** | $3n$ vs $1000n$ | 2 vs 2 | $3n$ | $3n$ | none |

In case 3, check the tie directly. At $n = 29$, $2^{29} = 536{,}870{,}912$ is below $10^6 \cdot 29^2 = 841{,}000{,}000$. At $n = 30$, $2^{30} = 1{,}073{,}741{,}824$ is above $9 \times 10^8$. A million-fold handicap is erased in about 30 items.

**What the cases share:** every winner flip is caused by a difference in doubling ratio. Across all three, the higher-ratio cost starts ahead because of a better constant and ends behind.

**Why the non-example does not follow the pattern:** $3n$ and $1000n$ have the same doubling ratio, so nothing compounds. The gap stays at $1000/3 \approx 333\times$ for every $n$. The rule "growth rate beats constants" applies only when the rungs *differ*. On the same rung, constants decide everything. Constants also decide when $n$ is stuck small, such as always at most 100.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** State what doubling $n$ does to the cost on each of the five rungs, and explain in one or two sentences why a constant factor $a$ does not change the doubling ratio.
>
> > [!check]- Answer & Why  
> > Logarithmic: adds 1 to the cost. Linear: ×2. $n\log n$: a little more than ×2. Quadratic: ×4. Exponential: the cost is squared (ratio $2^n$). For $T = a\,f(n)$, $T(2n)/T(n) = a f(2n)/(a f(n)) = f(2n)/f(n)$, so $a$ cancels and the ratio depends on the shape alone.

> [!question]  
> **Discrimination.** Three programs are each timed at $n = 10^5$ and $n = 2 \times 10^5$. P: 2 s → 8 s. Q: 2 s → 4.2 s. R: 2 s → 2.1 s. Name the rung of each.
>
> > [!check]- Answer & Why  
> > P: the ratio 4 means quadratic. Q: the ratio 2.1 is just above 2, which means $n\log n$ (the exact ratio at this $n$ is about 2.12, whereas plain linear would be exactly 2). R: the ratio 1.05 is barely above 1, which means logarithmic (the exact ratio is about 1.06). The ratios separate the rungs even though all three programs start at 2 s.

> [!question]  
> **Novel transfer.** Algorithm U costs $5n^2$ steps. Algorithm V costs $200\,n\log_2 n$ steps. Which is cheaper at $n = 16$, and which at $n = 2^{20}$? State the rule that explains the flip.
>
> > [!check]- Answer & Why  
> > At $n = 16$: U costs $5 \cdot 256 = 1{,}280$ and V costs $200 \cdot 16 \cdot 4 = 12{,}800$, so U wins by 10×. At $n = 2^{20}$: U costs $5 \cdot 2^{40} \approx 5.5 \times 10^{12}$ and V costs $200 \cdot 2^{20} \cdot 20 \approx 4.2 \times 10^9$, so V wins by about 1300×. V's rung is lower, so its smaller doubling ratio eventually outweighs its 40× larger constant. For small $n$ the constant decides.

> [!question]  
> **Spiral link.** Count the steps this code performs for $n = 1024$ and for $n = 2048$. Then find the doubling ratio and name the rung.
>
> 
>
```python
count = 0
for i in range(n):
    j = n
    while j > 1:
        j = j // 2
        count += 1
```
>
> > [!check]- Answer & Why  
> > The outer loop runs $n$ times, and each pass of the inner loop halves $j$ from $n$ to 1, which is $\log_2 n$ halvings. So the count is $n\log_2 n$. At $n = 1024$ that is $1024 \times 10 = 10{,}240$. At $n = 2048$ it is $2048 \times 11 = 22{,}528$. The ratio is $22{,}528 / 10{,}240 = 2.2$, so the rung is $n\log n$. This is the nested-loop-as-sum rule from chapter 1 combined with the halving-gives-logarithm rule.

### Retention Anchors

**Lean primitives**

- **Doubling test:** compute $T(2n)/T(n)$ for large $n$.
- **Ladder:** $\log n$ (adds 1), $n$ (×2), $n\log n$ (a bit over ×2), $n^2$ (×4), $2^n$ (squares).
- **Constant factor:** the fixed multiplier $a$ in $T = a\,f(n)$. **Growth rate:** the shape $f$.

**Causal edges**

- Constants cancel in $T(2n)/T(n)$, so the test measures only the shape.
- A constant is a one-time gap, while a higher rung adds a repeating penalty at every doubling. A crossover therefore exists whenever the rungs differ.
- On the same rung, the constant decides forever. For small $n$ it can also decide.
- The ratio is trustworthy only at large $n$, because lower-order terms fade as $n$ grows.

**Refuted misconceptions**

- "A smaller constant is always faster": false. A 1000× handicap on a lower rung is erased by $n = 1000$ (linear vs quadratic), $n \approx 14{,}000$ ($\log n$ vs linear), or $n = 30$ (quadratic vs exponential, with a $10^6$ handicap).
- "$\log n$ is large, like $n$": false. A billion items need only about 30 halvings.
