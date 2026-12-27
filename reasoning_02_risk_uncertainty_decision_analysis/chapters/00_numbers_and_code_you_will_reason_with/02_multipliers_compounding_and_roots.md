## Multipliers, Compounding and Roots

### Advance Organizer

**Where this sits:** Chapter 0, *Numbers and Code You Will Reason With*, unit 2 of 47.

**Refresher:** A percentage is a part out of a whole, counted per 100 (30% = 0.30 = 30 out of every 100), so it says nothing until you know *out of what*.

**Problem this unit solves:** A forecast reads "down 30%, then up 40%, then up 10%." You need to know where the value ends, and what steady per-step change would have ended in the same place. Adding the percentages answers neither.

**Why it matters:** In any repeated bet or multi-year plan where each gain or loss applies to whatever is left, this arithmetic separates growth from slow collapse.

> [!question] Entry Prediction  
> A fund holds 100. It loses 50% in year 1 and gains 50% in year 2.
>
> 1. Is the final value above, below or equal to 100? Write down a number.
> 2. If the gain came first and the loss second, would the final value differ?
>
> Commit to both answers and one reason before opening the next block.

> [!check]- Answer & Why
>
> 1. **75, below 100.** The loss is 50% of 100, which removes 50. The gain is 50% of the *remaining 50*, which adds only 25.
> 2. **No difference.** Gain first: 100 → 150 → 75. The size of each change depends on what is there when it happens, but the end value comes out the same.
>
> If you predicted 100, you treated both percentages as being out of the same whole. They are not.

### Concrete-to-Abstract Model

#### Concrete: watch the whole change

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>A 50% loss then a 50% gain ends at 75 (svg_diagram)</title>  
<line x1="30" y1="210" x2="490" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="30" y1="50" x2="490" y2="50" stroke="currentColor" stroke-width="1" stroke-dasharray="6 4" opacity="0.6" />  
<rect x="60" y="50" width="80" height="160" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="220" y="130" width="80" height="80" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="220" y="50" width="80" height="80" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<rect x="380" y="130" width="80" height="80" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="380" y="90" width="80" height="40" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
<rect x="380" y="50" width="80" height="40" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="100" y="135">100</text>  
<text x="260" y="94">lost 50</text>  
<text x="260" y="175">50</text>  
<text x="420" y="74">short 25</text>  
<text x="420" y="115">gained 25</text>  
<text x="420" y="175">75</text>  
<text x="100" y="232">Start</text>  
<text x="260" y="232">After −50%</text>  
<text x="420" y="232">After +50%</text>  
<text x="180" y="28">50% of 100</text>  
<text x="340" y="28">50% of 50</text>  
<text x="260" y="258">(svg_diagram) Dashed line = starting value</text>  
</g>  
</svg>

The same "50%" removed 50 and restored only 25, because the whole it was taken from had halved.

#### Representational: turn each change into a multiplier

A **multiplier** (also called a **factor**) is the number you multiply the old value by to get the new value. A change of rate $r$, written as a decimal and negative for a loss, gives:

$$
\text{new} = \text{old} + r \times \text{old} = \text{old} \times (1 + r)
$$

The "1" keeps what you already had, and the "$r$" adds or removes the change.

| Percentage change | Multiplier $1+r$ | Reading |
| --- | --- | --- |
| +50% | 1.50 | keep all, add half |
| +8% | 1.08 | keep all, add 8 per 100 |
| 0% | 1.00 | unchanged |
| −8% | 0.92 | 92 per 100 remain |
| −50% | 0.50 | half remains |
| −100% | 0 | nothing remains |
| +100% | 2.00 | doubled |

To convert back, percentage change $= (\text{multiplier} - 1) \times 100\%$. A multiplier of 0.75 is a change of −25%.

#### Compounding: multiply the factors in sequence

**Compounding** is when each step's change applies to the result of the step before it. With factors $m_1, m_2, \dots, m_n$ over $n$ steps:

$$
\text{end} = \text{start} \times m_1 \times m_2 \times \dots \times m_n
$$

For the fund, $100 \times 0.50 \times 1.50 = 75$. The whole two-year run is one **total factor** of 0.75. Swapping the order changes nothing, because multiplication gives the same product in any order.

#### Powers: the same factor repeated

A **power** $m^n$ is $m$ multiplied by itself $n$ times. Growth of 10% for three steps is:

$$
1.10^3 = 1.10 \times 1.10 \times 1.10 = 1.331
$$

That is +33.1%, not +30%. The extra 3.1 points come from later steps applying 10% to earlier gains. On a calculator, use the `^` or $x^y$ key.

#### Roots: find the single per-step factor

Now reverse the question. **Which one factor, applied at every step, reaches the same end value?** Call it $g$, the **per-step factor**, and call the total factor $M$:

$$
g^n = M \quad\Longrightarrow\quad g = \sqrt[n]{M} = M^{1/n}
$$

A **root** undoes a power: the $n$-th root of $M$ is the number that, multiplied by itself $n$ times, gives $M$. On a calculator, type `M ^ (1 / n)` and keep the brackets.

For the fund, $g = 0.75^{1/2} \approx 0.8660$. A steady change of about **−13.4% per year** produces the same two-year result. Adding −50% and +50% suggested 0% per year.

```mermaid
flowchart LR
    subgraph Actual["Actual run"]
        A1["100"] -->|"× 0.50"| A2["50"]
        A2 -->|"× 1.50"| A3["75"]
    end
    subgraph Steady["Steady equivalent"]
        B1["100"] -->|"× 0.866"| B2["86.6"]
        B2 -->|"× 0.866"| B3["75"]
    end
```

**Invariant:** the two runs share a start, a number of steps and an end. Their middle values can differ greatly (50 against 86.6).

$$
\text{start} \times m_1 \times m_2 \times \dots \times m_n = \text{start} \times g^n
$$

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a bet that can ruin you slowly

A seller offers a repeated bet on your whole **bankroll** (all the money you are playing with). A win raises it by 50% and a loss cuts it by 40%. The pitch is "wins are bigger than losses." You start with 1,000. Evaluate a record of 10 rounds containing 5 wins and 5 losses.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert to factors | win 1.50, loss 0.60 | Factors can be multiplied; signed percentages cannot simply be added. |
| 2. Combine one win and one loss | $1.50 \times 0.60 = 0.90$ | Each such pair keeps 90 per 100, a 10% loss. |
| 3. Repeat for 5 pairs | $0.90^5 = 0.59049$ | Order does not affect the product, so wins and losses can be paired. |
| 4. Apply to the start | $1000 \times 0.59049 = 590.49$ | The total factor acts on the starting value. |
| 5. Find the per-round factor | $0.59049^{1/10} \approx 0.9487$ | There were 10 rounds, so take the 10th root, not the 5th. |
| 6. Convert back | $(0.9487 - 1) \times 100\% \approx -5.13\%$ | This states the result as a steady change per round. |

**Verdict:** this record loses about 41% of the money, although each win is a larger percentage than each loss. Stretch it to 50 wins and 50 losses and the total factor is $0.90^{50} \approx 0.0052$, leaving about 5 of the original 1,000.

This is a form of **ruin**: losing so much that realistic recovery is out of reach, even though no single round took everything.

#### Faded practice

> [!question] Complete the calculation  
> A revenue line starts at 200 (thousand). It changes by +20%, then −25%, then +10%.
>
> 1. Factors: $1.20$, ____, ____
> 2. Total factor: $1.20 \times$ ____ $\times$ ____ $=$ ____
> 3. End value: ____
> 4. Per-step factor and percentage change: ____
> 5. A colleague says, "+20 − 25 + 10 = +5, so we end at 210." What went wrong?

> [!check]- Answer & Why
>
> 1. $1.20$, $0.75$, $1.10$. A 25% fall keeps 75 per 100.
> 2. $1.20 \times 0.75 \times 1.10 = 0.99$. Each change acts on the previous result.
> 3. $200 \times 0.99 = 198$.
> 4. $0.99^{1/3} \approx 0.99666$, about **−0.33% per step**. Three steps require a cube root.
> 5. The three percentages are out of three different wholes: 200, then 240, then 180. Adding them treats all three as out of 200. Here the error even reverses the direction, reporting a gain where there was a loss.

#### Misconception repair: "a 50% gain cancels a 50% loss"

**Why it feels right:** +50 and −50 add to zero.

**Why it is false:** the loss is 50 out of every 100 of the *original*. The gain is 50 out of every 100 of the *smaller amount left*.

**Correct rule:** a gain cancels a loss only when the two factors multiply to 1. If a fraction $L$ is lost, solve for the repair factor $m$:

$$
(1 - L) \times m = 1 \quad\Longrightarrow\quad m = \frac{1}{1 - L}
$$

| Loss | Factor left | Gain needed to get back |
| --- | --- | --- |
| 10% | 0.90 | about 11.1% |
| 20% | 0.80 | 25% |
| 50% | 0.50 | 100% |
| 80% | 0.20 | 400% |
| 90% | 0.10 | 900% |
| 100% | 0 | **no gain works** |

The required gain grows much faster than the loss. At a factor of 0 the formula has no answer, and every later factor multiplies zero: $0 \times m = 0$.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A. Explain.** Without using the fund example, say why a 30% rise followed by a 30% fall does not return to the start. Name the whole that each percentage is taken from.
>
> **B. Audit a memo.** "Users will grow 80% in year 1 and shrink 40% in year 2. That is net +40%, or 20% a year." Find the correct total change and per-year change.
>
> **C. Change the bet.** In the worked example, you now stake only **half** your bankroll each round. The other half is set aside and does not change. For one win plus one loss, what happens to the whole bankroll?

> [!check]- Answer & Why  
> **A.** Start at any value, say 100 units. The 30% rise is taken from 100 and adds 30. The 30% fall is taken from 130 and removes 39, leaving 91. The fall acts on a larger whole than the rise did. In factors, $1.30 \times 0.70 = 0.91$.
>
> **B.** $1.80 \times 0.60 = 1.08$, so the total change is **+8%**, not +40%. The per-year factor is $\sqrt{1.08} \approx 1.0392$, about **+3.9% a year**, not 20%. The memo added percentages with different wholes and then split the sum evenly across the years.
>
> **C.** A win gains 50% on half the money, which is +25% of the whole: factor 1.25. A loss takes 40% of half, which is −20% of the whole: factor 0.80. Then $1.25 \times 0.80 = 1.00$, so the pair **breaks even** instead of losing 10%. The wins and losses on offer are the same, but the amount exposed changed the factors. Stake size is therefore part of the risk, not a detail.

### Retention Anchors

**Core primitives**

| Idea | Form |
| --- | --- |
| Multiplier | $m = 1 + r$ |
| Compounding | $\text{end} = \text{start} \times m_1 \times m_2 \times \dots \times m_n$ |
| Repeated factor (power) | $m^n$ |
| Per-step factor (root) | $g = (\text{end} / \text{start})^{1/n}$ |
| Factor that repairs a loss $L$ | $1 / (1 - L)$ |

**Causal edges**

- A loss shrinks the whole → the same percentage gain restores less than was lost.
- Each step acts on the last result → factors multiply, and percentages do not simply add.
- A larger loss leaves a smaller base → the gain needed to recover rises steeply.
- One factor of 0 → the product is 0, whatever comes before or after.

**Boundary conditions**

- Multiply factors when each change is a proportion of the current value. Fixed amounts (such as −20 units every year) are added or subtracted.
- Money added or withdrawn partway must be applied at the step where it happens. A single product of factors no longer covers the whole run.
- Order does not change the end value of a pure run of factors. It does change the values along the way, which matters if falling below some level forces you to stop.
- The per-step factor reproduces the end value, not the path taken to reach it.
- These rules assume the value cannot drop below zero, so no factor is negative.
