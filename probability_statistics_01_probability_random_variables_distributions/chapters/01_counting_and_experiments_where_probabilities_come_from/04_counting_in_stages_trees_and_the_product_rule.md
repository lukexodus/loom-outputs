## Counting in Stages: Trees and the Product Rule

### Advance Organizer

**Goal.** Count the results of a process that happens in several steps, without writing out every result.

**What you need from before**

- A **power** is repeated multiplication: $3^2 = 3 \times 3 = 9$.
- When all outcomes are equally likely, probability is **favorable outcomes divided by total outcomes**.

This unit helps you find that total.

**When the procedure applies.** Each outcome is built by a fixed series of **stages** (steps where one choice or draw happens). Examples are the characters of a code, or the dials on a lock.

---

> [!question] Entry Prediction  
> A bag holds three tiles: **a**, **b**, **c**. You make a 2-character code by drawing one tile, writing its letter, then drawing again. The position matters, so `ab` and `ba` are different codes.
>
> Write down a number for each case, and the calculation you used:
>
> 1. You **put the first tile back** before the second draw.
> 2. You **keep the first tile out**.

> [!check]- Answer & Why
>
> 1. **9 codes:** aa, ab, ac, ba, bb, bc, ca, cb, cc.
> 2. **6 codes:** ab, ac, ba, bc, ca, cb.
>
> A common first guess for case 1 is $3 + 3 = 6$, "three choices, then three more". The list shows 9. Each first letter can be followed by **all three** second letters, so there are three groups of three.

---

### Conceptual Why + Worked Example

#### Draw it: the counting tree

A **counting tree** is a diagram that splits once for each choice. Each line is a **branch**. Each end point is a **leaf**, and each leaf is one complete outcome.

**Case 1: the tile goes back**

```mermaid
flowchart LR
  S["start"] --> A["a"]
  S --> B["b"]
  S --> C["c"]
  A --> AA["aa"]
  A --> AB["ab"]
  A --> AC["ac"]
  B --> BA["ba"]
  B --> BB["bb"]
  B --> BC["bc"]
  C --> CA["ca"]
  C --> CB["cb"]
  C --> CC["cc"]
```

**Case 2: the tile stays out**

```mermaid
flowchart LR
  S["start"] --> A["a"]
  S --> B["b"]
  S --> C["c"]
  A --> AB["ab"]
  A --> AC["ac"]
  B --> BA["ba"]
  B --> BC["bc"]
  C --> CA["ca"]
  C --> CB["cb"]
```

#### Worked Example A: count from the tree's shape

| Step | Tile goes back | Tile stays out | Why |
| --- | --- | --- | --- |
| 1. Name the stages | draw 1, draw 2 | draw 1, draw 2 | One tree level per stage |
| 2. Choices at stage 1 | 3 | 3 | The bag is full |
| 3. Choices at stage 2, **on each branch** | 3 | 2 | A returned tile can be drawn again; a removed one cannot |
| 4. Is that number the same on every branch? | yes | yes | This permits multiplying |
| 5. Total leaves | $3 \times 3 = 9$ | $3 \times 2 = 6$ | 3 equal groups |

**Why multiply?** With the tile returned, the leaves come in 3 groups of 3:

$$
3 + 3 + 3 = 3 \times 3 = 9
$$

You do add, but you add **one group for every first choice**. You do not add the number of choices at stage 1 to the number at stage 2.

The same picture works as a grid. Rows are the first draw and columns are the second. A dash marks a code that cannot happen when the tile stays out.

| first \ second | a | b | c |
| --- | --- | --- | --- |
| **a** | aa / — | ab | ac |
| **b** | ba | bb / — | bc |
| **c** | ca | cb | cc / — |

With replacement, every row has 3 codes. Without it, every row has 2.

#### Name the ideas

- **With replacement:** the drawn item goes back, so the next stage chooses from the same **pool** (the collection you pick from).
- **Without replacement:** the item stays out, so the pool is one smaller at the next stage.
- **Multiplication principle** (also called the product rule): if stage 1 has $n_1$ choices, and **every** branch then has $n_2$ choices, and so on for $k$ stages, then

$$
\text{number of outcomes} = n_1 \times n_2 \times \cdots \times n_k
$$

The small number in $n_1$ is only a label meaning "stage 1".

#### Two misconceptions to remove

**"Add the choices at each stage."** For case 1 this gives $3 + 3 = 6$, but we listed 9 codes. This trap is sneaky because 6 is the correct answer to case 2. A familiar-looking number does not show that the method was right.

**"There are still 3 choices on the second draw."** If you drew `a` and kept it out, the bag holds only `b` and `c`. There are 2 choices.

#### Worked Example B: a tree too big to draw

A lock has 3 dials, each showing a digit from 0 to 9.

**Question 1: how many settings are there?**

- There are 3 stages, one per dial.
- Each dial has 10 choices, whatever the earlier dials show.
- Total: $10 \times 10 \times 10 = 10^3 = 1000$.

**Question 2: how many settings have three different digits?**

- Dial 1 has 10 choices.
- Dial 2 has 9, because one digit is already used.
- Dial 3 has 8, because two digits are used.
- Total: $10 \times 9 \times 8 = 720$.

**Question 3: what is the probability of three different digits?**  
Assume each dial is spun so that all ten digits are equally likely, and no dial affects another. Symmetry then makes all 1000 settings equally likely:

$$
\frac{720}{1000} = 0.72 = 72\%
$$

**The pattern.** Drawing $k$ times from $n$ items with replacement gives $n^k$. Without replacement, the factors go down: $n$, then $n-1$, then $n-2$. If you empty the three-tile bag, you get $3 \times 2 \times 1 = 3!$, the factorial you met earlier.

#### Check the count by simulation

This script draws codes at random many times and keeps track of which ones appear. A **set** is a Python collection that keeps only one copy of each item.

```python
import random

random.seed(1)
with_back = set()
without_back = set()

for trial in range(10000):
    first = random.choice("abc")
    second = random.choice("abc")         # first tile was returned
    with_back.add(first + second)

    first = random.choice("abc")
    left = "abc".replace(first, "")       # remove the drawn letter
    second = random.choice(left)
    without_back.add(first + second)

print(len(with_back), len(without_back))  # len = number of items
```

Expected output: `9 6`

This supports the tree. It is not a proof, because a simulation can miss an outcome that never happens to be drawn. With 10,000 trials and so few codes, a miss is practically impossible. The tree gives the reason the counts must be 9 and 6.

---

### Faded Example

> [!question] Fill in the missing steps  
> A club has 5 members. It fills three jobs in turn: president, then secretary, then treasurer. **Nobody may hold two jobs.** How many ways can the jobs be filled?
>
> 1. Stages: president, secretary, treasurer (3 stages).
> 2. President: 5 choices.
> 3. Secretary: ____ choices, because ____.
> 4. Treasurer: ____ choices, because ____.
> 5. Total: ____ × ____ × ____ = ____.
> 6. The rule changes so that one person **may** hold several jobs. New total: ____.

> [!check]- Answer & Why  
> 3. **4**, because the president is no longer available.  
> 4. **3**, because two different members are already used.  
> 5. $5 \times 4 \times 3 = 60$. Different presidents leave different people available, but there are always **4** of them, and then **3**. Equal numbers are what the rule needs.  
> 6. $5^3 = 125$. Every job can go to any of the 5 members, so this is choosing with replacement.
>
> If you got 12, you added $5 + 4 + 3$. Each president needs a whole set of secretary choices, so the groups multiply.

---

### Boundary Conditions & Failure Modes

#### 1. Branches offer different numbers of choices

A stall sells rice with egg, tofu or fish. It sells noodles with only egg or tofu.

```mermaid
flowchart LR
  S["start"] --> R["rice"]
  S --> N["noodles"]
  R --> R1["rice + egg"]
  R --> R2["rice + tofu"]
  R --> R3["rice + fish"]
  N --> N1["noodles + egg"]
  N --> N2["noodles + tofu"]
```

"2 bases × 3 toppings = 6" counts noodles with fish, which is not sold. Count each branch separately, then add the groups: $3 + 2 = 5$.

What matters is **how many** choices each branch has, not **which** choices. In the tile example without replacement, the branches offered different letters but always 2 of them, so multiplying was valid.

#### 2. Counting leaves does not make them equally likely

A dropped thumbtack lands "point up" or "on its side". That is 2 leaves, but the two shapes are not symmetrical, so you cannot claim each has probability $\frac{1}{2}$. The tree tells you what can happen. Equal likelihood needs a separate reason.

#### 3. Different leaves must mean different results for your question

The tree treats `ab` and `ba` as two leaves. That is right for a code. If your question only asks **which two tiles** you hold, those leaves describe the same result, and the leaf count is too big. The next unit deals with this.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem  
> A machine makes a label. It draws **one letter** from tiles P, Q, R, S. It then draws **two digits**, one at a time, from tiles 1, 2, 3, 4, 5, **keeping the first digit tile out**. Every tile in a bag is equally likely to be drawn.
>
> 1. How many labels are possible? Justify the number of choices at each stage.
> 2. What is the probability that a label ends in 5? Say why you may use favorable over total.

> [!check]- Answer & Why  
> **1.** $4 \times 5 \times 4 = 80$.
>
> - The letter has 4 choices.
> - The first digit has 5 choices. Drawing a letter does not change the digit bag.
> - The second digit has 4 choices, because one digit tile was kept out.
>
> **2.** For a label ending in 5, there are 4 letters, then 4 first digits (1 to 4), then 1 last digit (5): $4 \times 4 \times 1 = 16$.
>
> $$
> \frac{16}{80} = 0.2 = 20\%
> $$
>
> Favorable over total is allowed because at every stage the tiles are equally likely, and every branch has the same number of them. No complete label is favored over another.
>
> **Common errors:** 100 means you treated the digits as returned. 13 means you added the stages.

> [!question] B. Transfer to a new case  
> Make 2-letter codes from a, b, c. **Only `a` may appear twice.** So `aa` is allowed, but `bb` and `cc` are not.
>
> How many codes are there? Can you use one single product? Explain.

> [!check]- Answer & Why  
> **7 codes.**
>
> - First letter `a`: the second can be a, b or c (3 codes).
> - First letter `b`: the second can be a or c (2 codes).
> - First letter `c`: the second can be a or b (2 codes).
>
> Total: $3 + 2 + 2 = 7$.
>
> No single product of stage choices works, because the branches do not all have the same number of choices. $3 \times 3 = 9$ includes the banned `bb` and `cc`. $3 \times 2 = 6$ misses `aa`.
>
> You can still multiply **within equal branches**: the `b` and `c` branches give $2 \times 2 = 4$, and adding the 3 from the `a` branch gives 7.

---

### Retention Anchors

**Decision triggers**

| Ask yourself | If yes |
| --- | --- |
| Is each outcome built in stages? | Picture a tree |
| Does every branch have the same number of next choices? | Multiply |
| Do the numbers differ between branches? | Count the branches separately, then add the group totals |
| Is the drawn item unavailable afterwards? | Reduce the choices for later draws from that pool |

**Invariant.** Each leaf is exactly one complete path, and every allowed path appears once.

**Error traps**

- **Adding stage choices:** "3, then 3" means 3 groups of 3, which is 9.
- **Forgetting the removed item:** ask what is in the pool **now**.
- **Assuming leaves are equally likely:** counting them is not enough; state why.

**One-line recall.** Count the choices at each stage, check that every branch matches, then multiply.
