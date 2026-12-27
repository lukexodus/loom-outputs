## Why Many Small Pushes Make a Bell

### Advance Organizer

**Where you are:** Chapter 6 asks how extreme results happen and how badly we can misjudge them. Before studying extremes, you need to know where the familiar "bell curve" comes from and when you have no right to assume it.

**What you bring:**

- From *Thousands of Runs*: a function can simulate one trial, a loop can repeat it, and a histogram (bars counting how often each result occurred) shows the shape.
- From *Multiplying Along Paths*: multiply chances along a path, then add the paths that reach the same result.

**Problem solved:** A risk memo says "losses are normally distributed, so a disaster is very unlikely." By the end, you can ask what would have to be true for that to hold.

> [!question] Entry Prediction  
> A ball falls through 12 rows of pegs, bouncing left or right with equal chance at each row. You drop 10,000 balls.
>
> 1. About how many balls land in the far-right bin, and how many in the middle bin?
> 2. Now use a board with only **1 row** and drop 10 million balls. Do the bins form a bell?
>
> Write both answers and your confidence in each (50% to 100%).

> [!check]- Answer & Why
>
> 1. About 2 in the far-right bin and about 2,256 in the middle. Only one path out of 4,096 goes right 12 times, while 924 paths end in the middle.
> 2. No. You get two bars of nearly equal height. More balls show that two-bar shape more clearly, but they cannot create new bins or a hump.
>
> Compare your confidence with whether you were right. Feeling sure is a degree of belief, and only checking against results shows whether it was earned.

### Concrete-to-Abstract Model

#### The case: one ball, many small pushes

A **peg board** (often called a Galton board) is a tilted board with rows of pins. A ball dropped at the top hits one peg per row and bounces left or right. It ends in one of the bins at the bottom.

No single bounce decides much. Where the ball ends up is the **total** of all its bounces.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A peg board with a ball zigzagging down through rows of pegs into bins, where the balls pile high in the middle and very low at the two edges.](Attachments/ch06_it01_v1.jpg)
*Each peg gives a small push; the bin records the total of all the pushes.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

In the picture, follow one ball from the **drop point**. At each **peg** it goes **left or right**. The **bins** fill into a **crowded middle** with a **thin far edge** on each side.

#### The diagram: count the paths

Shrink the board to 4 rows. This is a tree made only of chance nodes, except that paths arriving at the same place are merged. Each box shows how many paths reach it.

```mermaid
flowchart TD
    S["Start: 1 path"]
    S -->|L| A0["1"]
    S -->|R| A1["1"]
    A0 -->|L| B0["1"]
    A0 -->|R| B1["2"]
    A1 -->|L| B1
    A1 -->|R| B2["1"]
    B0 -->|L| C0["1"]
    B0 -->|R| C1["3"]
    B1 -->|L| C1
    B1 -->|R| C2["3"]
    B2 -->|L| C2
    B2 -->|R| C3["1"]
    C0 -->|L| D0["Bin 0: 1 path"]
    C0 -->|R| D1["Bin 1: 4 paths"]
    C1 -->|L| D1
    C1 -->|R| D2["Bin 2: 6 paths"]
    C2 -->|L| D2
    C2 -->|R| D3["Bin 3: 4 paths"]
    C3 -->|L| D3
    C3 -->|R| D4["Bin 4: 1 path"]
```

The bin number is how many times the ball went right. Every full path has chance $0.5^4 = \frac{1}{16}$. Adding across paths gives:

| Bin | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Chance | 6.25% | 25% | 37.5% | 25% | 6.25% |

The middle wins because **there are more ways to get there**. An edge needs every push to agree. The middle only needs the pushes to roughly cancel, and many different orders do that.

#### The simulation: watch it emerge

Three bits of Python are used below: `[0] * 5` makes a list of five zeros (our tally counters), `//` divides and drops the remainder, and `"#" * 3` prints `###`.

```python
import random

def drop_ball(rows):
    rights = 0
    for row in range(rows):
        if random.random() < 0.5:   # random draw: bounce right
            rights = rights + 1     # each push ADDS to the total
    return rights

def run_board(balls, rows):
    bins = [0] * (rows + 1)
    for ball in range(balls):
        landed = drop_ball(rows)
        bins[landed] = bins[landed] + 1
    return bins

bins = run_board(10000, 12)
for slot in range(13):
    print(slot, bins[slot], "#" * (bins[slot] // 50))
```

Your run will differ a little, but it should be close to these expected counts:

```text
 0     2
 1    29
 2   161  ###
 3   537  ##########
 4  1208  ########################
 5  1934  ######################################
 6  2256  #############################################
 7  1934  ######################################
 8  1208  ########################
 9   537  ##########
10   161  ###
11    29
12     2
```

#### The invariant: name what you saw

A **sum of many small independent effects** is a result built by adding lots of little pushes, where no push tells you anything about the others.

Such sums tend toward the **bell-shaped (normal) pattern**: one hump in the middle, roughly matching sides, and results that get rarer the farther out you go. "Normal" is a technical name here. It does not mean "usual" or "what we should expect of any data." Mathematicians have proved this tendency (the *central limit theorem*).

The **tail** of a distribution is its part far out from the middle, toward either end. A tail share is just a proportion. Here, 10 or more rights happens with chance $\frac{66+12+1}{4096} \approx 1.9\%$.

#### The four conditions, and what breaks without each

For a real quantity to earn a bell for this reason, check all four. Try each change in your code.

| Condition | Meaning | Break it like this | What you see |
| --- | --- | --- | --- |
| **Added** | Pushes are summed | Start with 100; each row multiplies by 1.5 or 0.6 | A lopsided pile with a long stretch to the right |
| **Many** | Each single result has many pushes | Set rows to 1 | Two bars |
| **Small** | No one push can decide the result | After 12 pegs, add 20 on a coin flip (use 33 bins) | Two separate humps |
| **Independent** | Pushes do not share a cause | One "wind" flip sends all 12 bounces the same way | Everything in bins 0 and 12 |

The first row links back to repeated bets. After 12 rounds, the mean (average) player has about $100 \times 1.05^{12} \approx 180$. The median (middle) player has $100 \times 0.9^6 \approx 53$, and about 61% of players end below 100. The average does not describe what a typical player lives through.

These conditions give you a **reason** to expect a bell. If one fails, you lose that reason and need other evidence for the shape.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a courier's late penalty

A courier has 12 stops. Each stop has a 50% chance of a 5-minute hold-up. The firm pays $400 if total delay reaches 50 minutes (10 or more hold-ups). Penalty cover costs $20 per day and pays the whole penalty.

**Step 1. Ask what one result is made of.** Total delay is 12 hold-ups added together. *Why:* the shape comes from how a single day is built.

**Step 2. Check the conditions.** Added: yes. Many: 12 is modest but workable. Small: each is at most 5 of 60 minutes. Independent: assumed so far. *Why:* this last one is an assumption and needs challenging.

**Step 3. Read the tail under that assumption.**

$$
P(\text{penalty}) = \frac{79}{4096} \approx 1.9\%
$$

The expected penalty is $0.0193 \times 400 \approx \$7.71$. Cover at $20 looks like a poor buy.

**Step 4. Search for a common cause.** Records show that on 1 day in 10, a storm delays **all** stops. *Why:* one cause now moves all 12 pushes together. Put it first in the tree, then add the two paths:

$$
P(\text{penalty}) = (0.1 \times 1) + (0.9 \times 0.0193) \approx 11.7\%
$$

**Step 5. Decide again.** The expected penalty is about $47, so on expected value the $20 cover is now worth buying. About 85% of penalty days are storm days ($0.1 / 0.117$). Ordinary days form a neat bell, but most of the trouble comes from outside it.

#### Faded practice: your turn

A school bus passes 10 traffic lights. Each is red with a 50% chance, adding 1 minute. The operator pays $300 if 9 or more are red. On 1 day in 20, a controller fault turns **all ten** red. Penalty cover costs $12 per day and pays the whole penalty.

Steps 1 to 3 are done: delay is a sum, and without faults $P(\text{penalty}) = \frac{10 + 1}{1024} \approx 1.07\%$, an expected penalty of about $3.22.

> [!question] Complete Steps 4 and 5  
> Include the fault. Find the chance of a penalty and the expected penalty. Should the operator buy the cover on expected value? Which condition did the fault break?

> [!check]- Answer & Why
>
> $$
> P(\text{penalty}) = (0.05 \times 1) + (0.95 \times 0.0107) \approx 6.0\%
> $$
>
> The expected penalty is $0.060 \times 300 \approx \$18$. That exceeds $12, so buy the cover.
>
> The fault breaks **independence**: one cause sets all ten lights. You cannot keep the original calculation and treat the fault as just one more small push.

#### Misconception repair: "Measure it enough times and you get a bell"

This mixes up two different numbers in your code:

| Number | What it controls | Raising it does what? |
| --- | --- | --- |
| `rows` | Pushes that build **one** result | Can turn two bars into a bell, if the other conditions hold |
| `balls` | How many results you **record** | Shows the existing shape more clearly |

One die rolled 60,000 times gives six roughly equal bars, about 10,000 each. Household incomes have been recorded many millions of times and remain strongly lopsided. **Collecting data reveals a shape; it does not make that shape a bell.**

A related trap is that a good bell fit in the middle does not prove the tail is right. Most records sit in the middle, while a rare common cause may control the far end.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why does a 12-row board fill the middle more than the edges? Why can't extra balls do the same job as extra rows?

> [!check]- Answer & Why  
> Many different left-right orders add up to a middle bin, but only one order reaches each far edge. So the middle collects more paths, and more chance.
>
> Rows change what can happen to **one** ball, adding pushes and ways of combining them. Balls only repeat the same experiment. With one row, every ball still has just two places to go.

> [!question] 2. Judge a new memo  
> "Daily electricity demand is the total use of 8,000 homes. We recorded 1,000 days, and the middle looks like a bell. We are 99% confident that overload is negligible: 0.1% per day."
>
> You learn that 1 day in 25 is a heatwave, when the overload chance is 30%. Assume 0.1% applies to other days. What is wrong with the memo, what is the daily risk, and what would you ask for?

> [!check]- Answer & Why  
> **What holds:** demand is added up from many homes, each small.
>
> **What fails:** independence. A heatwave pushes many homes to use more power at once. The 1,000 days do not remove this problem, and a good fit in the middle does not check the tail.
>
> **Daily risk:** $(0.96 \times 0.001) + (0.04 \times 0.30) \approx 1.3\%$, about 13 times the memo's figure.
>
> **Repeated exposure:** if days were independent, the chance of at least one overload in 100 days would be $1 - 0.987^{100} \approx 73\%$. Heatwave days tend to come in runs, so treat this as a rough figure.
>
> **Ask for:** heatwave and other days analysed separately, the number of high-demand days actually observed, what an overload damages and whether it can be undone, and the track record of the team's earlier "99% confident" claims. Stated confidence alone does not show accuracy.

### Retention Anchors

**Core ideas**

- **Sum of many small independent effects:** one result built from many little pushes.
- **Bell-shaped (normal) pattern:** crowded middle, thinning toward both sides.
- **Tail:** the part far from the middle.

**Causal links**

- More paths to the middle → more results in the middle.
- Edge results → nearly all pushes must agree.
- A common cause → pushes agree together → a tail can grow far beyond the independent-push estimate.

**Boundary conditions**

- Check **added, many, small, independent** before assuming a bell.
- More records reveal the shape; they do not turn it into a bell.
- A bell in the middle is not proof about the extremes.
- When pushes multiply, the average result can sit far above the typical one.
