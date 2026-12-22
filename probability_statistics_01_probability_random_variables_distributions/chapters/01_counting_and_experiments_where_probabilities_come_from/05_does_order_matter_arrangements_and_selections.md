## Does Order Matter? Arrangements and Selections

### Advance Organizer

**Goal.** You will count the ways to pick items from a group, decide whether the order of picking changes the result, and use that count in a probability.

**Refresher (Counting in Stages).** When a choice happens in stages, multiply the number of options at each stage. *Without replacement* means a picked item is not put back, so the next stage has one option fewer.

**When this procedure applies:**

- The items are **distinct**, meaning you can tell every one apart.
- Each item can be picked **at most once**.
- You pick $k$ items out of $n$.

> [!question] Entry Prediction  
> Four people are available: A, B, C and D.
>
> 1. You pick a **president**, then a **treasurer**. How many different results are there?
> 2. You pick a **2-person clean-up team**. How many different results are there?
>
> Both involve "pick 2 of 4". Will the two counts match? Write your guess before opening the answer.

> [!check]- Answer & Why
>
> 1. **12 results.** There are 4 choices for president, then 3 for treasurer: $4 \times 3 = 12$.
> 2. **6 results.** "A then B" and "B then A" put the same two people on the team.
>
> The naive step is to write $4 \times 3$ for both. That product counts *picking sequences*. For the team, it counts every team twice.

### Conceptual Why + Worked Example

#### Concrete: list everything

Here is every 2-person team from {A, B, C, D}, beside the orders in which it could be picked.

| Team (order ignored) | Picking orders (order recorded) | Orders per team |
| --- | --- | --- |
| {A, B} | (A, B), (B, A) | 2 |
| {A, C} | (A, C), (C, A) | 2 |
| {A, D} | (A, D), (D, A) | 2 |
| {B, C} | (B, C), (C, B) | 2 |
| {B, D} | (B, D), (D, B) | 2 |
| {C, D} | (C, D), (D, C) | 2 |
| **6 teams** | **12 picking orders** |  |

Curly braces `{ }` mean order is ignored. Round brackets `( )` mean order is recorded.

#### Representational: see the grouping

**Picking orders grouped into teams (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Twelve ordered pairs grouped into six teams (svg_diagram)">  
<title>Twelve ordered pairs grouped into six teams (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="15" text-anchor="middle" fill="`#111111`">  
<text x="320" y="24" font-weight="bold">Each team collects exactly 2 picking orders</text>  
<g fill="none" stroke="`#777777`">  
<rect x="15" y="40" width="190" height="105" rx="8" />  
<rect x="225" y="40" width="190" height="105" rx="8" />  
<rect x="435" y="40" width="190" height="105" rx="8" />  
<rect x="15" y="160" width="190" height="105" rx="8" />  
<rect x="225" y="160" width="190" height="105" rx="8" />  
<rect x="435" y="160" width="190" height="105" rx="8" />  
<path d="M65 78 L110 105 L155 78 M275 78 L320 105 L365 78 M485 78 L530 105 L575 78 M65 198 L110 225 L155 198 M275 198 L320 225 L365 198 M485 198 L530 225 L575 198" />  
</g>  
<text x="65" y="70">(A, B)</text><text x="155" y="70">(B, A)</text><text x="110" y="128" font-weight="bold">team {A, B}</text>  
<text x="275" y="70">(A, C)</text><text x="365" y="70">(C, A)</text><text x="320" y="128" font-weight="bold">team {A, C}</text>  
<text x="485" y="70">(A, D)</text><text x="575" y="70">(D, A)</text><text x="530" y="128" font-weight="bold">team {A, D}</text>  
<text x="65" y="190">(B, C)</text><text x="155" y="190">(C, B)</text><text x="110" y="248" font-weight="bold">team {B, C}</text>  
<text x="275" y="190">(B, D)</text><text x="365" y="190">(D, B)</text><text x="320" y="248" font-weight="bold">team {B, D}</text>  
<text x="485" y="190">(C, D)</text><text x="575" y="190">(D, C)</text><text x="530" y="248" font-weight="bold">team {C, D}</text>  
<text x="320" y="293">12 picking orders ÷ 2 orders per team = 6 teams</text>  
</g>  
</svg>

Division works here for one reason: **every team was counted the same number of times.**

#### Abstract: name the two counts

An **ordered arrangement** is a pick where the order or position matters. Picking $k$ of $n$ distinct items:

$$
\text{ordered count} = n \times (n-1) \times \dots \ (k \text{ factors}) = \frac{n!}{(n-k)!}
$$

For president and treasurer: $\frac{4!}{2!} = \frac{24}{2} = 12$. The division cancels the stages you never performed.

An **unordered selection** is a pick where only *who is in the group* matters. A group of $k$ items can be lined up in $k!$ orders, so the ordered count includes each group $k!$ times. Divide that repetition out.

The result is called **"n choose k"**, written $C(n,k)$ or $\binom{n}{k}$:

$$
C(n,k) = \frac{\text{ordered count}}{\text{orders per group}} = \frac{n!}{(n-k)!\,k!}
$$

Check against the list: $C(4,2) = \frac{24}{2 \times 2} = 6$. ✓

#### The swap test

Take one result, swap two of the picked items, and ask: **is this a different result?**

| Situation | Swap changes the result? | Count with |
| --- | --- | --- |
| Gold and silver medals | Yes | Ordered |
| Two equal tickets given to two friends | No | Unordered |
| A code with no repeated digit | Yes, 27 and 72 differ | Ordered |
| A hand of cards | No | Unordered |

**Misconception: "order always matters" (or "never matters").** Neither is true. The same four people gave 12 results for two named jobs and 6 for a team. The *question* decides, not the items.

#### Worked Example: a probability

**Problem.** Six students (Ana, Ben, Cal, Dee, Eli, Fay) put their names in a hat. Three names are drawn to form a team. What is the probability that Ana and Ben are both on it?

**Step 1: State the assumption.** The hat is well mixed and no name is favored, so every 3-person team is equally likely. *Why:* favorable-over-total only works with equally likely outcomes.

**Step 2: Apply the swap test.** Drawing Ana then Ben gives the same team as Ben then Ana. *So:* count unordered teams.

**Step 3: Count all teams.**

$$
C(6,3) = \frac{6 \times 5 \times 4}{3!} = \frac{120}{6} = 20
$$

*Why divide by 6:* each team of three can be drawn in $3! = 6$ orders.

**Step 4: Count favorable teams.** Ana and Ben take two places. One place remains, and 4 students can fill it: $C(4,1) = 4$.

**Step 5: Divide, using the same kind of outcome top and bottom.**

$$
\frac{4 \text{ favorable teams}}{20 \text{ teams}} = 0.2
$$

#### Same problem, counted with order

You may count picking orders instead, **if you do it in both places**.

| Convention | Favorable | Total | Result |
| --- | --- | --- | --- |
| Unordered / unordered | 4 | 20 | **0.2** ✓ |
| Ordered / ordered | $4 \times 3! = 24$ | $6 \times 5 \times 4 = 120$ | **0.2** ✓ |
| Unordered / ordered ✗ | 4 | 120 | about 0.033, too small |
| Ordered / unordered ✗ | 24 | 20 | 1.2, a part bigger than its whole |

**Misconception: "I can divide an ordered count by an unordered total."** A proportion needs the part and the whole to count the same kind of thing. A mixed fraction does not always look impossible: the 0.033 looks believable and is still wrong.

#### Cross-check by listing and simulation

`combinations` lists each unordered group once. `random.sample` draws different names, without replacement.

```python
import random
from itertools import combinations

people = ["Ana", "Ben", "Cal", "Dee", "Eli", "Fay"]

# Exact listing
total = 0
favorable = 0
for team in combinations(people, 3):
    total = total + 1
    if "Ana" in team and "Ben" in team:
        favorable = favorable + 1
print(favorable, "/", total)

# Simulation
random.seed(7)
trials = 100_000
hits = 0
for i in range(trials):
    team = random.sample(people, 3)
    if "Ana" in team and "Ben" in team:
        hits = hits + 1
print(hits / trials)
```

[Inference] This script was not executed while writing the unit. By the counting above, the first line should read `4 / 20`, and the second should be close to 0.2.

### Faded Example

> [!question] Fill in the blanks  
> You have 5 different books: V, W, X, Y, Z. All picks are random, with every possible result equally likely.
>
> **Part A: put 3 books in a bag.**
>
> 1. Does swapping two picks change the bag? ____
> 2. Picking orders: $5 \times 4 \times 3 =$ ____
> 3. Orders per bag: ____
> 4. Number of bags: ____
> 5. Bags containing V: $C($____$,$ ____$) =$ ____
> 6. Probability that V is in the bag: ____
>
> **Part B: place 3 books on a shelf, in a left, middle and right slot.**
>
> 1. Does swapping two books change the shelf? ____
> 2. Total shelves: ____
> 3. Shelves with V on the left: ____
> 4. Probability that V is on the left: ____

> [!check]- Answer & Why  
> **Part A**
>
> 1. **No.** A bag records only which books are inside.
> 2. **60.**
> 3. $3! = 6$.
> 4. $60 / 6 = 10$.
> 5. $C(4,2) = 6$. V already holds one place, so choose the other 2 books from the remaining 4.
> 6. $6/10 = 0.6$.
>
> **Part B**
>
> 1. **Yes.** The slots are different positions.
> 2. **60.** Do not divide, because each order is its own shelf.
> 3. $4 \times 3 = 12$. V is fixed on the left, then fill the middle and right.
> 4. $12/60 = 0.2$.
>
> The same five books needed different conventions because the questions recorded different information.

### Boundary Conditions & Failure Modes

#### 1. Items can repeat

Pick a letter from {A, B, C, D}, **put it back**, and pick again. The product rule gives $4 \times 4 = 16$ equally likely ordered results.

Dividing by $2!$ suggests 8 unordered results. Listing them gives **10**:

AA, AB, AC, AD, BB, BC, BD, CC, CD, DD

| Unordered result | Ordered results behind it | Probability |
| --- | --- | --- |
| AA | (A, A) only | $1/16$ |
| AB | (A, B) and (B, A) | $2/16$ |

The groups have **unequal sizes**, so dividing by $k!$ fails. The 10 unordered results are also not equally likely, so "1 out of 10" is wrong. Compute the probability from the 16 ordered results.

#### 2. Items are indistinguishable

How many different words can you make from the letters O, O, K?

The formula $3! = 6$ treats the two O's as if they were different. The actual list has **3** words: OOK, OKO, KOO. Before using $n!$, check that all $n$ items can be told apart.

#### 3. Other limits

- **Unequal chances.** If some names have extra slips in the hat, $C(n,k)$ still counts the possible teams, but favorable-over-total no longer gives the probability.
- **Picking more than you have.** Without replacement, you cannot pick $k > n$ items. These formulas are for $0 \le k \le n$.
- **Edge values.** Because $0! = 1$, $C(n,0) = 1$ (one empty group) and $C(n,n) = 1$ (take everyone).

### Exit Check (Unassisted Problem & Transfer)

Work each one on paper before opening its key.

> [!question] Problem 1: Unassisted  
> Cards numbered 1 to 7 are shuffled, and 2 are drawn together. What is the probability that both are odd? State your assumption, then check your answer using the other order convention.

> [!check]- Answer & Why  
> **Assumption:** the shuffle is fair, so every pair of cards is equally likely.
>
> **Unordered** (cards drawn together have no order):
>
> - Total: $C(7,2) = \frac{7 \times 6}{2} = 21$
> - Favorable: the odd cards are 1, 3, 5, 7, so $C(4,2) = \frac{4 \times 3}{2} = 6$
> - Probability: $6/21 = 2/7 \approx 0.286$
>
> **Ordered check:** $\frac{4 \times 3}{7 \times 6} = \frac{12}{42} = 2/7$. ✓
>
> Both work because the top and bottom use the same convention.

> [!question] Problem 2: Transfer (mixed roles)  
> From 5 people, including Dee, you randomly choose **1 presenter** and **2 note-takers**. The note-takers have identical jobs, and nobody holds two jobs. Every possible assignment is equally likely.
>
> 1. How many assignments are there?
> 2. What is the probability that Dee is a note-taker?

> [!check]- Answer & Why  
> Order matters *between* the two kinds of job, but not *within* the note-takers.
>
> 1. Choose the presenter, then the pair: $5 \times C(4,2) = 5 \times 6 = 30$.
> 2. With Dee as a note-taker, choose the other note-taker (4 ways), then the presenter from the 3 people left (3 ways): $4 \times 3 = 12$.
>
> Probability: $12/30 = 0.4$. This makes sense: 2 of the 5 people become note-takers, and no person is favored.
>
> Using $5 \times 4 \times 3 = 60$ as the number of assignments would count each note-taker pair twice.

> [!question] Problem 3: Find the flaw  
> Two fair four-sided dice, each numbered 1 to 4, are rolled. A student says: "Order does not matter, so there are 10 possible results. The chance of getting a 1 and a 2 is $1/10$." Find the error and give the correct probability.

> [!check]- Answer & Why  
> Numbers can **repeat**, and the 10 unordered results are not equally likely.
>
> Picture one red die and one blue die. There are $4 \times 4 = 16$ equally likely ordered results. A 1 and a 2 appear as (1, 2) or (2, 1), so the probability is $2/16 = 0.125$.
>
> A double such as (1, 1) appears only once in the 16. The student treated it as being just as likely as a 1 and a 2.

### Retention Anchors

**Decision path**

```mermaid
flowchart TD
    A{"Can items repeat, or are some identical?"}
    A -->|Yes| B["Do not divide by k!. List the cases and check which are equally likely"]
    A -->|No| C{"Does swapping picks change the result?"}
    C -->|Yes| D["Ordered: n! / (n-k)!"]
    C -->|No| E["Unordered: n! / ((n-k)! k!)"]
    C -->|Only between some roles| F["Count role by role in stages"]
    D --> G["Use the same convention in numerator and denominator"]
    E --> G
    F --> G
```

**Triggers**

- Named jobs, ranks, positions or codes usually signal that order matters.
- Teams, hands, committees or "drawn together" usually signal that it does not.
- Treat these words as hints, and confirm with the swap test.

**Invariants**

- Ordered count $= C(n,k) \times k!$
- Dividing is valid only when every group was counted equally often.
- Favorable and total must count the same kind of outcome, and those outcomes must be equally likely.

**Error traps**

- Writing $n \times (n-1)$ for a team and forgetting to divide.
- Dividing by $k!$ when the positions are different.
- Mixing an ordered numerator with an unordered denominator.
- Dividing by $k!$ when items can repeat.

**If you forget the formula**, rebuild it from the small case: 4 people give $4 \times 3 = 12$ picking orders, each team appears $2! = 2$ times, so there are 6 teams.

**Next:** the Birthday and Hash-Collision Experiment, where you will use counting and simulation to study repeated values.
