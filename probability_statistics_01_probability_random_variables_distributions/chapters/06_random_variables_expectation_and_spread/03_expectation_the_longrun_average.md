## Expectation: The Long-Run Average

### Advance Organizer

**Where you are:** Chapter 6, unit 32 of 48. A probability mass function (PMF) lists every value a random variable can take, with the probability of each.

**The problem:** a game can have several possible results with different chances. You want **one number** that answers, "Over many plays, do I come out ahead?"

**Refreshers**

- **Notation:** $P(X = x)$ is the probability that the random variable $X$ takes the value $x$, and $\Sigma$ means "loop over the items and keep a running total."
- **Long-run frequency:** as trials accumulate, the share of trials giving a result settles near its probability.
- **PMF:** its probabilities are never negative, and they add to 1.

**Two tools needed first.** Our number is an average, and games involve losses.

- A **loss** is written as a negative number. Winning 7 and then losing 2 gives $7 + (-2) = 5$. Losing 2 three times gives $3 \times (-2) = -6$.
- An **average** is the total divided by how many results there are. For results $7, -2, -2$, the total is $3$ and the average is $3 \div 3 = 1$.

> [!question] Warm-up check  
> Your results are $-2, -2, 1, 7$. What is the average per play?

> [!check]- Answer & Why  
> The total is $-2 - 2 + 1 + 7 = 4$, and there are 4 plays, so the average is $1$. No single play has to equal the average for this calculation. Here one play happens to equal it.

### The Game

Roll one die. We **assume it is fair**, so each of the six faces has probability $1/6$. Let $X$ be your **net result** in tokens for one play (what you gain or lose overall).

| Roll | Net result $x$ | $P(X=x)$ |
| --- | --- | --- |
| 1, 2, 3 | $-2$ | $3/6$ |
| 4, 5 | $+1$ | $2/6$ |
| 6 | $+7$ | $1/6$ |

> [!question] Entry Prediction  
> Over 10,000 plays, will your average net result per play be closest to $-2$, $0$, $0.5$ or $2$? Write down your choice **and your reason** before reading on.

> [!check]- Answer & Why  
> It will be close to $0.5$. The value $-2$ is the most frequent result, but it is not the only one, and the rarer $+7$ counts for a lot. The number $2$ is the plain average $(-2+1+7)/3$, which wrongly treats all three results as equally likely.

### Concrete-to-Abstract Model

#### Step 1: Play it 10,000 times

```python
import random

def play():
    roll = random.randint(1, 6)
    if roll <= 3:
        return -2
    elif roll <= 5:
        return 1
    else:
        return 7

random.seed(7)
tally = {-2: 0, 1: 0, 7: 0}
total = 0
for n in range(1, 10001):
    x = play()
    tally[x] += 1
    total += x
    if n in (10, 100, 1000, 10000):
        print(n, total, total / n, tally)
```

This is the output from running it with Python 3.12.3:

| Plays | Count of $-2$ | Count of $1$ | Count of $7$ | Total | Average |
| --- | --- | --- | --- | --- | --- |
| 10 | 6 | 3 | 1 | $-2$ | $-0.2$ |
| 100 | 50 | 40 | 10 | $10$ | $0.1$ |
| 1,000 | 511 | 333 | 156 | $403$ | $0.403$ |
| 10,000 | 5,101 | 3,204 | 1,695 | $4{,}867$ | $0.4867$ |

After 10 plays this run was behind. After 10,000 plays its average was close to $0.5$.

#### Step 2: Regroup the total by value

You don't need to add 10,000 numbers one at a time. Group the equal results:

$$
\text{total} = (-2)(5101) + (1)(3204) + (7)(1695) = 4867
$$

Now divide **each group** by 10,000:

$$
\text{average} = (-2)(0.5101) + (1)(0.3204) + (7)(0.1695) = 0.4867
$$

Each value is multiplied by **the share of plays on which it happened**. Those shares settle near the probabilities $3/6$, $2/6$ and $1/6$. Put the probabilities in their place:

$$
(-2)\tfrac{3}{6} + (1)\tfrac{2}{6} + (7)\tfrac{1}{6} = \tfrac{-6 + 2 + 7}{6} = \tfrac{3}{6} = 0.5
$$

#### Step 3: Name what you just did

- A **probability-weighted average** multiplies each value by its probability, then adds. The probability is the value's **weight**: how much that value counts.
- The **expectation** of $X$, written $E[X]$ and also called the **expected value**, is that weighted average:

$$
E[X] = \sum_x x \cdot P(X = x)
$$

Read it as: "for each possible value $x$, multiply it by its probability, and add everything up." This unit uses random variables with a finite list of values.

```mermaid
flowchart TD
    M["Assumption: fair die"] --> P["PMF: values and probabilities"]
    P --> W["Multiply each value by its probability"]
    W --> E["Add the products to get E of X"]
    S["Simulated plays"] --> C["Share of plays giving each value"]
    C --> A["Multiply each value by its share, then add"]
    A -. "settles near, as plays accumulate" .-> E
    E --> V{"Sign of E of X"}
    V -->|"above 0"| G["Gain on average"]
    V -->|"equal to 0"| F["Break even on average: a fair game"]
    V -->|"below 0"| L["Lose on average"]
```

> [!question] Checkpoint  
> Why is the $-2$ multiplied by $3/6$, while the $7$ is multiplied by only $1/6$?

> [!check]- Answer & Why  
> Over many plays, about 3 in every 6 give $-2$ and only about 1 in every 6 gives $7$. Each value enters the total as often as it occurs, so its probability sets how much it contributes to the average per play.

#### Step 4: See it as a balance point

Picture a seesaw along a number line. At each value, place a weight equal to its probability. The **balance point** is where the support must go so that neither side tips.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" width="100%" role="img" aria-label="Balance point of the PMF bar chart (svg_diagram)">  
<title>Balance point of the PMF bar chart (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="265" fill="`#ffffff`" />  
<text x="320" y="24" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Balance point of the PMF bar chart (svg_diagram)</text>  
<rect x="65" y="60" width="30" height="120" fill="`#4a78b5`" />  
<rect x="230" y="100" width="30" height="80" fill="`#4a78b5`" />  
<rect x="560" y="140" width="30" height="40" fill="`#4a78b5`" />  
<line x1="50" y1="180" x2="610" y2="180" stroke="`#111111`" stroke-width="3" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="80" y="52">3/6</text>  
<text x="245" y="92">2/6</text>  
<text x="575" y="132">1/6</text>  
<text x="80" y="199">−2</text>  
<text x="245" y="199">1</text>  
<text x="575" y="199">7</text>  
<text x="217" y="225">balance point 0.5</text>  
<text x="140" y="258">2.5 to the left</text>  
<text x="400" y="258">6.5 to the right</text>  
</g>  
<polygon points="217.5,182 204,207 231,207" fill="`#d9822b`" />  
<line x1="80" y1="240" x2="214" y2="240" stroke="`#111111`" stroke-width="1.5" />  
<line x1="221" y1="240" x2="575" y2="240" stroke="`#111111`" stroke-width="1.5" />  
<line x1="217.5" y1="234" x2="217.5" y2="246" stroke="`#111111`" stroke-width="1.5" />  
</svg>

On a seesaw, a weight's **pull** is its size times its distance from the support. Measuring weight in sixths:

| Value | Weight | Distance from 0.5 | Pull |
| --- | --- | --- | --- |
| $-2$ | 3 | 2.5, left | 7.5 |
| $1$ | 2 | 0.5, right | 1.0 |
| $7$ | 1 | 6.5, right | 6.5 |

The left pull is $7.5$, and the right pull is $1.0 + 6.5 = 7.5$. They balance.

**Why this always works.** Put the support at any number $m$. The quantity $(x - m)$ is negative on the left and positive on the right, so balance means the signed pulls add to zero. Multiply out each bracket, and add the two kinds of terms separately:

$$
\sum (x-m)\,P(X=x) = \sum x\,P(X=x) - m\sum P(X=x) = E[X] - m
$$

The last step uses the fact that the probabilities add to 1. The result is zero exactly when $m = E[X]$. So the balance point **is** the expectation.

> [!question] Checkpoint  
> $X$ is $0$ with probability $0.75$ and $8$ with probability $0.25$. Where is the balance point? Check both pulls.

> [!check]- Answer & Why  
> $E[X] = 0(0.75) + 8(0.25) = 2$. The left pull is $0.75 \times 2 = 1.5$, and the right pull is $0.25 \times 6 = 1.5$. The support sits nearer the heavier weight, because a light weight needs more distance to match it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A bag holds 10 tickets, each equally likely to be drawn. One ticket gives a net $+20$, two give $+5$, and seven give $-5$. The ticket goes back after each play. Does the game pay off on average?

| Step | Work | Why |
| --- | --- | --- |
| 1. Define $X$ | Net result of one draw | The verdict needs gains and losses in one number. |
| 2. Build the PMF | $P(20)=0.1$, $P(5)=0.2$, $P(-5)=0.7$ | Equally likely tickets allow counting: favorable over total. |
| 3. Check it | $0.1+0.2+0.7=1$ | A missing or double-counted case would show here. |
| 4. Weight each value | $2$, $1$, $-3.5$ | Each value counts according to how often it occurs. |
| 5. Add | $E[X] = -0.5$ | This combines gains and losses. |
| 6. Judge | Negative, so it does not pay off | Over many plays you lose about 0.5 per play on average. |

**Sanity check:** $E[X]$ must lie between the smallest and largest values. Here $-0.5$ is between $-5$ and $20$.

**Assumption to defend:** returning the ticket keeps the same PMF on every play. Without replacement, the bag and the probabilities would change from draw to draw.

#### Faded example 1

> [!question] Finish the last steps  
> A spinner has 8 equal sectors. One gives a net $+10$, three give $+2$, and four give $-4$.
>
> The PMF is $P(10)=1/8$, $P(2)=3/8$, $P(-4)=4/8$.
>
> The first product is $10 \times 1/8 = 10/8$. Find the other two products, then $E[X]$, then give the verdict.

> [!check]- Answer & Why  
> The other products are $6/8$ and $-16/8$. So $E[X] = (10+6-16)/8 = 0$. The game breaks even on average. The gains, weighted by their chances, exactly cancel the weighted losses. A result of $0$ never occurs on any single spin.

#### Faded example 2

> [!question] Build the PMF yourself  
> Flip two fair coins, where one flip does not affect the other. Two heads gives a net $+5$, exactly one head gives $0$, and two tails gives $-3$. Find $E[X]$.

> [!check]- Answer & Why  
> The equally likely outcomes are HH, HT, TH and TT. So $P(5)=1/4$, $P(0)=2/4$, $P(-3)=1/4$. Then $E[X] = 1.25 + 0 - 0.75 = 0.5$. The value $0$ still needs its probability in the PMF, even though its product adds nothing.

#### Misconception 1: "The expected value is the most likely value"

In the die game, the most likely value is $-2$, but $E[X] = +0.5$. They even disagree about gaining or losing. "Most likely" looks only at **which bar is tallest**. Expectation uses **every value and every probability**.

#### Misconception 2: "The expected value must be a value X can take"

The die game can give only $-2$, $1$ or $7$, never $0.5$. An expectation is a balance point, and a seesaw's support can sit where there is no weight.

#### Boundary: it does not forecast one play

$E[X] = 0.5$ does **not** say that your next play will give 0.5, or even that you will probably win. In this game you lose on half of all plays.

It also does not say that a win is "due." If rolls do not affect one another, then after five losses the next play still has the same PMF.

#### Weight trap: use the probability over all plays

A ticket has a $0.02$ chance of reaching a bonus round. **Among those that reach it**, $0.9$ win the prize. A winner nets $+95$, and every other ticket nets $-5$.

> [!question] What weight does $+95$ get?

> [!check]- Answer & Why  
> It gets $0.02 \times 0.9 = 0.018$, not $0.9$. Out of 1,000 tickets, about 20 reach the bonus round and about 18 win.
>
> $E[X] = 95(0.018) + (-5)(0.982) = 1.71 - 4.91 = -3.2$.
>
> Using $0.9$ ignores how rarely the bonus round is reached, which is the same kind of error as ignoring a base rate. $0.9$ is the chance of winning *given* that you reached the round, not the chance of winning overall.

### Exit Check (Production & Transfer)

Answer all three without looking back. Move on when you can give both the number and the reason.

> [!question] 1. Explain the cause  
> A friend asks, "Why should multiplying values by probabilities tell me anything about my average over many plays?" Explain using counts.

> [!check]- Answer & Why  
> The total over many plays is each value times the number of times it occurred, all added. Dividing by the number of plays turns each count into a relative frequency. As plays accumulate under the same conditions, relative frequencies settle near the probabilities. So the average settles near the sum of value times probability.

> [!question] 2. New setting: start from a CDF  
> Let $X$ be the number of replacement parts a repair needs. It can be $0, 1, 2$ or $5$. The cumulative distribution function (CDF), $F(x) = P(X \le x)$, is $F(0)=0.50$, $F(1)=0.80$, $F(2)=0.95$, $F(5)=1.00$.
>
> Find $E[X]$. Then explain why "the next repair will need $E[X]$ parts" is wrong.

> [!check]- Answer & Why  
> Each jump in the CDF is a PMF value: $0.50, 0.30, 0.15, 0.05$.
>
> $E[X] = 0(0.50) + 1(0.30) + 2(0.15) + 5(0.05) = 0.85$.
>
> No repair can need 0.85 parts. It is the average per repair over many repairs with this same distribution. The most likely value for any one repair is $0$. Weighting the CDF values themselves would be wrong, because they are running totals rather than the probabilities of single values.

> [!question] 3. New setting: a protection plan  
> A shop sells a phone protection plan for 300 credits. Assume a $0.08$ chance that the phone needs one repair costing the shop 2,500 credits, and otherwise no repair.
>
> (a) Does the plan pay off for the shop on average?
>
> (b) How large can the repair probability be before the shop starts losing on average?

> [!check]- Answer & Why  
> **(a)** The shop's net is $+300$ with probability $0.92$, and $300 - 2500 = -2200$ with probability $0.08$.
>
> $E[X] = 300(0.92) + (-2200)(0.08) = 276 - 176 = 100$. It pays off on average, although an individual plan can lose 2,200.
>
> **(b)** Call the repair probability $p$:
>
> $300(1-p) + (-2200)p = 300 - 2500p$
>
> This is zero when $p = 0.12$. Above $0.12$, the shop loses on average. The verdict depends on the assumed probability, so that assumption needs evidence.

### Retention Anchors

**Your learning arc:** average of results → grouped by value → weighted by relative frequency → weighted by probability → balance point.

**Core primitives**

- **Weighted average:** multiply each value by its weight, then add. With probabilities as weights, they already total 1.
- **Expectation:** $E[X] = \sum_x x \cdot P(X=x)$.
- **Balance point:** the pulls to the left and right of $E[X]$ are equal.

**Causal edges**

- A larger probability gives a value more weight.
- A value far from the others can move the balance point a lot, even with a small probability.
- Repeated plays under the same conditions → shares settle near probabilities → the average settles near $E[X]$.

**Boundary conditions**

- $E[X]$ is not a forecast of a single play.
- It need not be the most likely value, or a possible value at all.
- A short run can average far from it, as the 10-play result did.
- It is only as good as the PMF. A different die, bag or probability can change the answer.
- It does not tell you how widely results swing from play to play.
