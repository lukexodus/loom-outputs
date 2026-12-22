## Expectation of a Transformed Value

### Advance Organizer

**Goal.** By the end, you can find the long-run average of something *computed from* a random quantity, such as a bill, a cost or a travel time. You can also say when a popular shortcut is safe.

**Refreshers.**

- $x^2$ ("x squared") means $x \times x$.
- The expectation $E[X] = \sum x \cdot P(X = x)$ is the probability-weighted average of the values of $X$, which is also the balance point of its bar chart.

**Two new phrases.**

- A **transformed value** $g(X)$ is what you get by applying a rule $g$ to the number $X$. If $g(x) = x^2$, a load of 3 becomes a cost of 9.
- A **straight-line rule** has the form $g(x) = ax + b$: multiply by a fixed number $a$, then add a fixed number $b$. Its graph is a straight line.

**When this procedure applies.** You have the list of values $X$ can take and their probabilities, but the quantity you care about is $g(X)$. In this unit the list of values is always finite.

### Entry Prediction

A server's **load** $X$ is the number of requests in one minute, counted in hundreds. A minute at load $x$ costs $x^2$ dollars.

| Load $x$ | 1 | 2 | 3 | 10 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.5 | 0.2 | 0.2 | 0.1 |

The mean load is $E[X] = 2.5$.

> [!question] Entry Prediction  
> Without calculating the full answer, pick one. The long-run average cost per minute is:  
> **A.** exactly $2.5^2 = 6.25$ dollars **B.** less than 6.25 dollars **C.** more than 6.25 dollars  
> Write down your reason.

> [!check]- Answer & Why  
> **C.** It is $13.10, more than twice $6.25. A minute at load 10 is rare, but it costs $100. Squaring makes big loads count far more heavily, and squaring the *average* load misses that.

### Conceptual Why + Worked Example

#### Step 1: Count 1,000 typical minutes

Turn the probabilities into counts out of 1,000, then total the bill.

| Load $x$ | Minutes out of 1,000 | Cost of one such minute $x^2$ | Total cost of those minutes |
| --- | --- | --- | --- |
| 1 | 500 | 1 | 500 |
| 2 | 200 | 4 | 800 |
| 3 | 200 | 9 | 1,800 |
| 10 | 100 | 100 | 10,000 |
| **Sum** | 1,000 |  | **13,100** |

The average cost is $13{,}100 / 1{,}000 = 13.10$ dollars per minute.

#### Step 2: Do the same thing with probabilities

Dividing each row by 1,000 turns "minutes" back into probabilities.

| $x$ | $P(X=x)$ | $g(x)=x^2$ | $g(x)\cdot P(X=x)$ | $x \cdot P(X=x)$ |
| --- | --- | --- | --- | --- |
| 1 | 0.5 | 1 | 0.5 | 0.5 |
| 2 | 0.2 | 4 | 0.8 | 0.4 |
| 3 | 0.2 | 9 | 1.8 | 0.6 |
| 10 | 0.1 | 100 | 10.0 | 1.0 |
| **Sum** | 1.0 |  | $E[X^2] = 13.1$ | $E[X] = 2.5$ |

**Why this works:** squaring relabels each row with a cost. It does not change *how often* that row happens. So each new number keeps its old probability.

In general:

$$
E[g(X)] = \sum_x g(x)\cdot P(X = x)
$$

The order is: **transform each value, weight it, then add.** The expectation you already know is the case $g(x) = x$.

#### Step 3: Compare the two orders

```mermaid
flowchart TD
    D["Table of loads and probabilities"] --> A1["Route A: square each load"]
    A1 --> A2["Weight each cost and add"]
    A2 --> A3["Average cost = 13.10"]
    D --> B1["Route B: weight each load and add"]
    B1 --> B2["Average load = 2.5"]
    B2 --> B3["Square the average = 6.25"]
```

Route A answers "What do I pay on average?" Route B answers "What would I pay for a minute at the average load?" These are different questions.

Watch the notation: $E[X^2]$ means *square first, then average*. $(E[X])^2$ means *average first, then square*.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 400" width="100%" role="img" font-family="sans-serif" font-size="12">  
 <title>Weighted points on the cost curve (svg_diagram)</title>  
 <text x="70" y="20" fill="currentColor" font-size="14">Average of costs vs cost of average (svg_diagram)</text>  
 <text x="70" y="46" fill="currentColor">Round dots are (load, cost) pairs on the curve.</text>  
 <text x="70" y="64" fill="currentColor">Probabilities, left to right: 0.5, 0.2, 0.2, 0.1</text>  
 <line x1="60" y1="350" x2="490" y2="350" stroke="currentColor" />  
 <line x1="60" y1="350" x2="60" y2="80" stroke="currentColor" />  
 <path d="M 60 350 Q 260 350 460 30" fill="none" stroke="`#888888`" stroke-width="2" />  
 <circle cx="100" cy="346.8" r="4" fill="currentColor" />  
 <circle cx="140" cy="337.2" r="4" fill="currentColor" />  
 <circle cx="180" cy="321.2" r="4" fill="currentColor" />  
 <circle cx="460" cy="30" r="4" fill="currentColor" />  
 <line x1="160" y1="350" x2="160" y2="308" stroke="currentColor" stroke-dasharray="4 3" />  
 <circle cx="160" cy="330" r="5" fill="`#2b8cbe`" />  
 <rect x="154" y="302" width="12" height="12" fill="`#d9534f`" />  
 <line x1="160" y1="301" x2="160" y2="262" stroke="`#d9534f`" />  
 <text x="100" y="254" fill="`#d9534f`">E[g(X)] = 13.1 (square marker)</text>  
 <line x1="166" y1="331" x2="246" y2="337" stroke="`#2b8cbe`" />  
 <text x="250" y="341" fill="`#2b8cbe`">g(E[X]) = 6.25 (on the curve)</text>  
 <text x="100" y="367" text-anchor="middle" fill="currentColor">1</text>  
 <text x="140" y="367" text-anchor="middle" fill="currentColor">2</text>  
 <text x="160" y="381" text-anchor="middle" fill="currentColor">2.5</text>  
 <text x="180" y="367" text-anchor="middle" fill="currentColor">3</text>  
 <text x="460" y="367" text-anchor="middle" fill="currentColor">10</text>  
 <text x="52" y="194" text-anchor="end" fill="currentColor">50</text>  
 <text x="52" y="34" text-anchor="end" fill="currentColor">100</text>  
 <text x="300" y="394" text-anchor="middle" fill="currentColor">load x</text>  
 <text x="20" y="200" text-anchor="middle" transform="rotate(-90 20 200)" fill="currentColor">cost (dollars)</text>  
</svg>

The square marker is the weighted average of the four points. The curve bends upward, so this balance point sits **above** the curve.

#### Step 4: Check by simulation

`x ** 2` is Python for $x^2$. The function draws one minute's load with the table's probabilities.

```python
import random

def one_minute():
    r = random.randrange(10)   # 0..9, equally likely
    if r < 5:
        return 1               # 5 chances in 10
    elif r < 7:
        return 2               # 2 chances in 10
    elif r < 9:
        return 3               # 2 chances in 10
    else:
        return 10              # 1 chance in 10

random.seed(7)
trials = 100_000
total_load = 0
total_cost = 0
for t in range(trials):
    x = one_minute()
    total_load += x
    total_cost += x ** 2       # transform inside the loop

mean_load = total_load / trials
print("average load:        ", round(mean_load, 3))
print("average cost:        ", round(total_cost / trials, 3))
print("cost of average load:", round(mean_load ** 2, 3))
```

Output:

```plaintext
average load:         2.496
average cost:         13.032
cost of average load: 6.23
```

The simulated 13.032 is close to the predicted 13.1. The shortcut's 6.23 is nowhere near it, and running more trials will not close that gap, because it computes a different quantity.

#### Step 5: When the rule is a straight line

Now change the price: $3 per hundred requests plus a $2 fixed fee each minute, so $g(x) = 3x + 2$.

| $x$ | $P(X=x)$ | $3x+2$ | $(3x+2)\cdot P(X=x)$ |
| --- | --- | --- | --- |
| 1 | 0.5 | 5 | 2.5 |
| 2 | 0.2 | 8 | 1.6 |
| 3 | 0.2 | 11 | 2.2 |
| 10 | 0.1 | 32 | 3.2 |
| **Sum** | 1.0 |  | **9.5** |

The shortcut gives $3(2.5) + 2 = 9.5$. They match, and here is why they *must*. Each row contributes $(ax+b)\cdot P(X=x)$, so split every row into two pieces and add each kind of piece separately:

$$
E[aX+b] = a\underbrace{\sum x\,P(X=x)}_{E[X]} + b\underbrace{\sum P(X=x)}_{1} = aE[X] + b
$$

This is the **rescaling rule**. The multiplier $a$ factors out of every row. The added $b$ survives whole because the probabilities total 1.

> **Misconception to drop: "Adding a constant leaves the expectation unchanged."** The $2 fee is paid *every* minute, so the average bill rises by exactly $2, from $7.50 to $9.50. Every bar shifts by 2, so the balance point shifts by 2.

### Faded Example

A new service has this load table. A minute at load $x$ costs $x^2$ dollars.

> [!question] Fill the blanks
>
| $x$ | $P(X=x)$ | $x^2$ | $x^2 \cdot P(X=x)$ |
| --- | --- | --- | --- |
| 1 | 0.4 | 1 | 0.4 |
| 2 | 0.3 | 4 | ____ |
| 4 | 0.2 | ____ | ____ |
| 6 | 0.1 | ____ | ____ |
>
> 1. $E[X^2] =$ ____
> 2. Given $E[X] = 2.4$, find $(E[X])^2 =$ ____
> 3. The price changes to $2x^2 + 5$. Treat $X^2$ as the random quantity being rescaled and find $E[2X^2 + 5] =$ ____

> [!check]- Answer & Why  
> Row 2: $4 \times 0.3 = 1.2$. Row 4: $16$ and $16 \times 0.2 = 3.2$. Row 6: $36$ and $36 \times 0.1 = 3.6$.
>
> 1. $E[X^2] = 0.4 + 1.2 + 3.2 + 3.6 = 8.4$. Each cost keeps the probability of the load that produced it.
> 2. $2.4^2 = 5.76$, which is not 8.4.
> 3. $2(8.4) + 5 = 21.8$. The price is a straight-line rule **applied to $X^2$**, so you may rescale $E[X^2]$. You may not rescale $(E[X])^2$: $2(5.76) + 5 = 16.52$ is wrong.

### Boundary Conditions & Failure Modes

| Rule $g(x)$ | Straight line? | Is $E[g(X)] = g(E[X])$ guaranteed? |
| --- | --- | --- |
| $3x + 2$ | Yes | Yes |
| $7 - 2x$ | Yes ($a$ is negative) | Yes |
| $5$ (flat fee) | Yes ($a = 0$) | Yes |
| $x^2$ | No | No |
| $60/x$ | No | No |
| $\min(x, 3)$, the smaller of $x$ and 3 | No (it flattens) | No |

**The error can go either way.** Return to the first load table and bill at most 3 units: $g(x) = \min(x,3)$. The values become 1, 2, 3, 3, so

$$
E[g(X)] = 1(0.5) + 2(0.2) + 3(0.2) + 3(0.1) = 1.8
$$

The shortcut gives $\min(2.5, 3) = 2.5$, which is too **high**. With $x^2$ it was too low.

> **Misconception to drop: "$E[g(X)]$ equals $g(E[X])$ for every $g$."** One counterexample, $13.1 \neq 6.25$, is enough to defeat an "always" claim.

**A match can be a coincidence of the data.** If $X$ is always 3, then $E[X^2] = 9 = (E[X])^2$. One matching example does not prove the shortcut. Only the straight-line argument above covers every distribution.

**Assumptions to state.**

- The probabilities must be right for the period you care about. If day and night loads differ, a daytime table does not describe the whole day.
- The formula needs no assumption that one minute's load is independent of the next. It uses only the probabilities for a single minute.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work these on paper.

> [!question] Problem 1: batch processing  
> A worker receives $X$ files per batch.
>
| $x$ | 2 | 4 | 9 |
| --- | --- | --- | --- |
| $P(X=x)$ | 0.5 | 0.3 | 0.2 |
>
> A batch needs $x^2$ MB of memory.  
> (a) Find $E[X]$.  
> (b) Find the average memory per batch.  
> (c) A colleague squares your answer to (a). What do they get, and what is wrong with it?  
> (d) Processing time is $5x + 20$ seconds. Find its expectation two ways.

> [!check]- Answer & Why  
> (a) $2(0.5) + 4(0.3) + 9(0.2) = 1 + 1.2 + 1.8 = 4$ files.
>
> (b) $4(0.5) + 16(0.3) + 81(0.2) = 2 + 4.8 + 16.2 = 23$ MB.
>
> (c) $4^2 = 16$ MB. That is the memory for a batch of average size, not the average memory. It misses how heavily 9-file batches count once squared.
>
> (d) By table: $30(0.5) + 40(0.3) + 65(0.2) = 15 + 12 + 13 = 40$ s. By the rule: $5(4) + 20 = 40$ s. They agree because the rule is a straight line. The fixed 20 s is included in full.

> [!question] Problem 2: transfer  
> A delivery route is 60 km. Each trip is made entirely at 20 km/h or entirely at 60 km/h, each with probability 0.5. A planner says: "The average speed is 40 km/h, so the average trip takes $60/40 = 1.5$ hours." Is this right? Defend your answer with 100 trips.

> [!check]- Answer & Why  
> **No.** Trip time is $g(s) = 60/s$, which is not a straight-line rule.
>
> Out of 100 trips, 50 take $60/20 = 3$ hours and 50 take $60/60 = 1$ hour. The total is $150 + 50 = 200$ hours, so the average is **2 hours**.
>
> The planner computed $g(E[S])$, but the question asks for $E[g(S)]$. A slow trip adds 1.5 hours compared with the planner's figure, while a fast trip saves only 0.5 hours.

### Retention Anchors

**Decision triggers**

- "What is the average *cost, time or size* computed from $X$?" Add a $g(x)$ column, multiply by $P(X=x)$, and add.
- "Is $g$ of the form $ax+b$?" If yes, $aE[X]+b$ is guaranteed. If no, build the table.

**Invariants**

- Transforming the values leaves their probabilities unchanged.
- Probabilities total 1, so an added constant $b$ raises the expectation by exactly $b$.

**Error traps**

- Plugging the mean into a curved or capped rule.
- Reading $E[X^2]$ as $(E[X])^2$.
- Transforming the probability, for example squaring 0.1 along with 10.
- Dropping the fixed fee.
- Treating one matching example as proof.
