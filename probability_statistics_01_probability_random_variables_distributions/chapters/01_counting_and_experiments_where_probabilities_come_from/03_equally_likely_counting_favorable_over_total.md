## Equally Likely Counting: Favorable Over Total

### Advance Organizer

**Position:** Chapter 1, Counting and Experiments · Unit 12 of 48.

**Prerequisite refreshers**

- **Proportion:** a part divided by a whole, so always ask "out of what?"
- **Sample space and event:** the sample space $S$ lists every outcome with no gaps or overlaps, and an event $E$ is a set of outcomes from that list.

**Problem solved:** you can estimate how often something happens by repeating it many times. In some setups you can get the number by **counting**, then use the repeats to catch mistakes in your count.

> [!question] Entry Prediction  
> Two fair coins are tossed together. (**Fair** means heads and tails have the same chance.) You can get 0, 1 or 2 heads. What is the chance of **exactly one head**? Write down a number and a one-sentence reason before continuing.

> [!check]- Answer & Why  
> **$\frac{1}{2}$.** There are four equally likely results (HH, HT, TH, TT), and two of them have exactly one head. An answer of $\frac{1}{3}$ treats "0, 1, 2 heads" as equally likely, which they are not.

### Concrete-to-Abstract Model

#### 1. Concrete: list the two coins

Call them coin A and coin B. They are two different objects, so "A heads, B tails" and "A tails, B heads" are two different outcomes.

| Outcome | Coin A | Coin B | Number of heads | In "exactly one head"? |
| --- | --- | --- | --- | --- |
| HH | H | H | 2 | no |
| HT | H | T | 1 | **yes** |
| TH | T | H | 1 | **yes** |
| TT | T | T | 0 | no |

Two of the four listed outcomes are in the event: $\frac{2}{4} = 0.5 = 50\%$.

#### 2. Why may each row count the same?

A **symmetry** is a swap that changes the names of outcomes but leaves the physical setup the same.

**Explicit assumption:** each coin is balanced, and neither coin affects the other.

- Swapping the names "heads" and "tails" on coin A changes nothing physical. It trades HH with TH, and HT with TT, so each traded pair has the same chance.
- The same swap on coin B trades HH with HT, and TH with TT.

Together, these swaps link all four outcomes, so all four have the same chance. This is the **equally-likely assumption from symmetry**.

#### 3. Picture: what merging does

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img">  
<title>(svg_diagram) Four equally likely outcomes merge into three unequal groups</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="20" y="22">(svg_diagram) Sample space: 4 equally likely outcomes</text>  
<g stroke="`#111111`" stroke-width="1.5">  
<rect x="20" y="34" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="170" y="34" width="150" height="50" fill="`#ffd27f`" />  
<rect x="320" y="34" width="150" height="50" fill="`#ffd27f`" />  
<rect x="470" y="34" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="20" y="134" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="170" y="134" width="300" height="50" fill="`#ffd27f`" />  
<rect x="470" y="134" width="150" height="50" fill="`#e8e8e8`" />  
</g>  
<g text-anchor="middle">  
<text x="95" y="64">HH: 1 of 4</text>  
<text x="245" y="64">HT: 1 of 4</text>  
<text x="395" y="64">TH: 1 of 4</text>  
<text x="545" y="64">TT: 1 of 4</text>  
<text x="95" y="164">2 heads: 1 of 4</text>  
<text x="320" y="164">1 head: 2 of 4</text>  
<text x="545" y="164">0 heads: 1 of 4</text>  
</g>  
<text x="20" y="122">Grouped by number of heads: 3 groups of unequal size</text>  
<text x="20" y="214">Width shows chance. Orange marks "exactly one head".</text>  
</g>  
</svg>

#### 4. Cross-check by simulation

A **simulation** is a program that imitates the experiment many times. To **cross-check** a count is to compare it with the relative frequency (successes ÷ trials) from a simulation.

```python
import random

def one_trial():
    coin_a = random.choice(["H", "T"])   # each face has the same chance
    coin_b = random.choice(["H", "T"])   # a separate draw
    return coin_a + coin_b               # joins the letters, e.g. "HT"

random.seed(1)                           # same seed, same run
trials = 100_000
hits = 0                                 # success counter
for _ in range(trials):
    result = one_trial()
    if result == "HT" or result == "TH":
        hits += 1                        # add 1 for each success

print(hits / trials)
```

The output should lie between 0.495 and 0.505. **Working rule for this unit:** with 100,000 trials, a correct count and a correct simulation should differ by less than about 0.005.

#### 5. Abstract: the invariant

The **probability** of an event, written $P(E)$, is the value its relative frequency settles toward over many trials. When every outcome in $S$ is equally likely:

$$
P(E)=\frac{\text{number of outcomes in }E}{\text{number of outcomes in }S}
$$

This is **favorable over total**. "Favorable" means "in the event", even if the event is something bad. The invariant: **every outcome you count as 1 must have the same chance.**

```mermaid
flowchart TD
    A["Describe the experiment"] --> B["List the sample space:<br/>no gaps, no overlaps"]
    B --> C{"Does a symmetry give every<br/>listed outcome the same chance?"}
    C -- "No" --> D["Look for finer outcomes<br/>that are symmetric"]
    D -- "Found" --> B
    D -- "None exist" --> R["Counting does not apply:<br/>repeat the real experiment"]
    C -- "Yes, and I can state it" --> E["Favorable count divided<br/>by total count"]
    E --> F["Simulate many trials"]
    F --> G{"Do count and<br/>simulation agree?"}
    G -- "Yes" --> H["Count is supported,<br/>not proved"]
    G -- "No" --> I["Check the list, the<br/>symmetry and the code"]
    I --> B
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: two dice sum to 5

A red die and a blue die, each with faces 1 to 6, are rolled. Find $P(\text{sum is }5)$.

**Step 1, list.** Each cell is one outcome, and the number in it is the sum.

| Red \ Blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | **5** | 6 | 7 |
| **2** | 3 | 4 | **5** | 6 | 7 | 8 |
| **3** | 4 | **5** | 6 | 7 | 8 | 9 |
| **4** | **5** | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

**Step 2, justify equal chances.** Each die is balanced, so its face labels are interchangeable, and neither die affects the other. All 36 cells are therefore equally likely.

**Step 3, count.** Four cells show 5, out of 36 cells: $P=\frac{4}{36}=\frac{1}{9}\approx 0.111$.

**Step 4, cross-check.**

```python
import random

def one_trial():
    red = random.randint(1, 6)    # whole number 1 to 6, each equally likely
    blue = random.randint(1, 6)
    return red + blue

random.seed(2)
trials = 100_000
hits = 0
for _ in range(trials):
    if one_trial() == 5:
        hits += 1

print(hits / trials)
```

The output should be near 0.111. A tempting wrong count says "there are 11 sums (2 to 12), so $\frac{1}{11}\approx 0.091$." The gap is about 0.020, well outside 0.005, so the simulation exposes it.

#### Faded example: sum at least 10

> [!question] Complete the missing steps  
> Using the same two dice:
>
> 1. Which cells have a sum of at least 10? Write them as (red, blue).
> 2. What is $P(\text{sum at least }10)$?
> 3. What should replace `one_trial() == 5` in the program?
> 4. What range should the output fall in?

> [!check]- Answer & Why
>
> 1. (4,6), (5,5), (6,4), (5,6), (6,5), (6,6). "At least 10" includes 10, 11 and 12.
> 2. $\frac{6}{36}=\frac{1}{6}\approx 0.167$. The six cells and the 36 cells are equally likely, so dividing the counts is valid.
> 3. `one_trial() >= 10`. The test must describe the same event you counted.
> 4. About 0.162 to 0.172. Counting three sums out of 11 would give $\frac{3}{11}\approx 0.273$, which the simulation rejects.

#### Misconception 1: "Two possibilities means 50–50"

**Counterexample:** roll one die and ask "six or not six?" There are two descriptions, but "six" covers 1 face and "not six" covers 5. So $P(\text{six})=\frac{1}{6}$, not $\frac{1}{2}$. The number of *names* you use says nothing about their chances.

#### Misconception 2: "HT and TH are the same outcome, so P(exactly one head) = 1/3"

The coins may look identical, but they are still two objects. Paint one red: HT and TH are now visibly different, and the paint (assumed not to affect balance) changes no chances. "One head" is a **group of two outcomes**. The simulation gives about 0.5, not 0.333.

#### Where it breaks: linked coins

Suppose a mechanism forces coin B to land the same way as coin A. Each coin alone is still heads half the time.

> [!question] Predict before running  
> In the two-coin program, replace the `coin_b` line with `coin_b = coin_a`. What will it print for "exactly one head"?

> [!check]- Answer & Why  
> **Exactly 0.0.** Only HH and TT can occur, so HT and TH never happen. Balanced coins are not enough: the four-outcome symmetry also needs the coins not to affect each other. Swapping names on coin B alone is no longer allowed, because B's result is tied to A's.

**What a cross-check cannot do:** `random.choice` already builds fairness into the program. The simulation checks your counting **under that assumption**. It cannot tell you whether a real coin is balanced. For that, you must toss the real coin many times.

### Exit Check (Production & Transfer)

Work all three without looking above.

> [!question] 1. Explain the cause  
> A classmate says: "If my list has no gaps and no overlaps, favorable over total always works." Give a counterexample and state the missing condition.

> [!check]- Answer & Why  
> For two fair coins, the list {0 heads, 1 head, 2 heads} has no gaps or overlaps, yet "1 head" has chance $\frac{1}{2}$, not $\frac{1}{3}$. The missing condition is that **every listed outcome is equally likely**, supported by a symmetry. Division counts each outcome as one identical share, so unequal outcomes give the wrong share.

> [!question] 2. Produce and catch an error  
> Two fair four-sided dice (faces 1 to 4) are rolled. You win if the two numbers differ by exactly 1. A classmate says: "The differences can be 0, 1, 2 or 3, so the chance is $\frac{1}{4}$."
>
> 1. List the outcomes and name the symmetry.
> 2. Compute the correct probability.
> 3. Write a simulation from a blank file that shows which answer is wrong.

> [!check]- Answer & Why  
> **Symmetry:** the four faces of each balanced die are interchangeable, and neither die affects the other. So all 16 (first, second) pairs are equally likely.
>
> **Winning pairs:** (1,2), (2,1), (2,3), (3,2), (3,4), (4,3). So $P=\frac{6}{16}=0.375$.
>
> 
>
```python
import random

def one_trial():
    first = random.randint(1, 4)
    second = random.randint(1, 4)
    return first - second

random.seed(3)
trials = 100_000
hits = 0
for _ in range(trials):
    difference = one_trial()
    if difference == 1 or difference == -1:
        hits += 1

print(hits / trials)
```
>
> The output should be about 0.370 to 0.380, far from 0.25. The classmate treated four groups of different sizes as equal outcomes. Your code may differ in wording, but it must draw two dice separately, test both directions of the difference and divide successes by trials.

> [!question] 3. Transfer to a new setup  
> A fair spinner is a circle that is half red, one quarter blue and one quarter green. A classmate says $P(\text{red})=\frac{1}{3}$ because there are three colors. Repair the list, name the symmetry and find the probability.

> [!check]- Answer & Why  
> Cut the red half into two quarters. The sectors are now {red 1, red 2, blue, green}, all the same size. If the pointer is equally free to stop in any direction, turning the circle by a quarter maps one sector onto the next, so the four are equally likely. Then $P(\text{red})=\frac{2}{4}=\frac{1}{2}$.
>
> Three colors are not three equal outcomes. This repair works because equal pieces exist. A tossed thumbtack (point up or on its side) has no obvious equal pieces, so record its relative frequency instead.

### Retention Anchors

**Core primitives**

| Idea | Meaning |
| --- | --- |
| Equally-likely assumption | A stated symmetry gives each listed outcome the same chance |
| Favorable over total | Outcomes in $E$ divided by outcomes in $S$ |
| Cross-check by simulation | Compare the count with successes ÷ trials |

**Causal edges**

- Interchangeable outcomes → equal chances → dividing counts is valid.
- Merging outcomes into groups → possibly unequal chances → wrong fraction.
- Count and simulation disagree → inspect the list, the assumption and the code.
- Count and simulation agree → support for the count, not a proof.

**Boundary conditions**

- **Applies:** a finite list of outcomes, with equal chances you can justify.
- **Breaks:** loaded or biased objects (some results favored), outcomes merged into unequal groups, or objects that affect each other in a way that makes listed outcomes unequal.
- **Before dividing, ask:** "Out of what, and why does each one count the same?"
