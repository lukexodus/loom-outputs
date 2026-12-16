## Chance as Proportion

### Advance Organizer

**Goal.** By the end of this unit you can do three things without help:

1. Say what "a 1-in-4 chance" means and what it does not mean.
2. Find the chance of a combined result by counting cells in a grid, then check the count with a rule.
3. Decide whether to multiply or add, and say why.

**Refresher (fractions and percentages).** A fraction like $\frac14$ means 1 part out of 4 equal parts. It can also be written as $0.25$ or $25\%$. To multiply two fractions, multiply the tops and multiply the bottoms: $\frac12 \times \frac13 = \frac16$.

**When this applies.** You can list every way something can turn out, and each way is equally likely. A coin is *fair* if heads and tails are equally likely. A die is *fair* if each face is equally likely. Later units ask "how likely is this to happen by luck alone?" Every answer to that question starts from the tools in this unit.

> [!question] Entry Prediction  
> Before reading on, commit to answers for both parts. Both use a fair coin.
>
> **(a)** The coin has just landed heads five times in a row. Is the next flip more likely to be tails, more likely to be heads, or equally likely to be either?
>
> **(b)** You flip the coin twice. What is the chance that both flips are heads: $\frac12$, $\frac13$, or $\frac14$?

> [!check]- Answer & Why  
> **(a)** Equally likely. The coin keeps no record of past flips, so heads and tails are still $\frac12$ each. The feeling that tails is "due" is the mistake this unit refutes.
>
> **(b)** $\frac14$. A natural wrong answer is $\frac12$, which comes from thinking "each flip is a half, so two flips is a half." The grid below shows that "both heads" is only one of four equally likely pairs.

---

### Conceptual Why + Worked Example

#### What a probability is

A **probability** is the proportion of repeats that come out a given way when you repeat the same situation many times. For a fair coin, "the chance of heads is $\frac12$" means that in a very long run of flips, close to half land heads.

- A chance of $0$ means it never happens.
- A chance of $1$ means it always happens.
- Everything else lies between.

The statement is about the long run. It does not promise anything about the next flip, and short runs can stray a long way from half. Unit 6 returns to that.

#### The procedure: grid first, rule second

1. **List** the outcomes of each flip or roll, and confirm they are equally likely.
2. **Draw a grid** with one cell for every combination.
3. **Count** the cells that match what you want. The chance is (matching cells) out of (all cells).
4. **Ask which rule applies**, apply it, and confirm it agrees with the count.

#### The grid for two flips

|  | Flip 2 = H | Flip 2 = T |
| --- | --- | --- |
| **Flip 1 = H** | HH | HT |
| **Flip 1 = T** | TH | TT |

There are 4 cells. They are equally likely because flip 1 splits evenly into H and T, and flip 2 splits evenly no matter what flip 1 did. Each cell is $\frac14$ of all the outcomes. Every pair of flips lands in exactly one cell.

#### Worked Example A: both heads (the AND rule)

- **Step 1.** The target is "flip 1 is H *and* flip 2 is H." Only the cell HH matches.
- **Step 2.** Count: 1 matching cell out of 4, so the chance is $\frac14$.
- **Step 3.** Check with a rule. Flip 1 is H in $\frac12$ of all pairs. Among those pairs, flip 2 is H in $\frac12$ of them, which is half of a half. Half of a half is $\frac12 \times \frac12 = \frac14$. ✓

Multiplying works because "and" means taking a fraction *of a fraction*. The tree below shows the same thing.

```mermaid
flowchart TD
  S["All pairs of flips = 1"] -->|"flip 1 = H: 1/2"| A["Heads first: 1/2 of all pairs"]
  S -->|"flip 1 = T: 1/2"| B["Tails first: 1/2 of all pairs"]
  A -->|"flip 2 = H: 1/2 of 1/2"| AH["HH = 1/4"]
  A -->|"flip 2 = T: 1/2 of 1/2"| AT["HT = 1/4"]
  B -->|"flip 2 = H: 1/2 of 1/2"| BH["TH = 1/4"]
  B -->|"flip 2 = T: 1/2 of 1/2"| BT["TT = 1/4"]
```

**Independent** means that knowing one outcome does not change the chances of the other. This is what makes the multiplication legal. Here, knowing flip 1 was heads leaves flip 2 at $\frac12$.

#### Worked Example B: exactly one head (the OR rule)

- **Step 1.** The target is "HT *or* TH." Two cells match.
- **Step 2.** Count: 2 cells out of 4, so the chance is $\frac24 = \frac12$.
- **Step 3.** Check with a rule. HT and TH can never both happen, because one pair of flips lands in only one cell. Outcomes that cannot happen together are **mutually exclusive**. For them you add: $\frac14 + \frac14 = \frac12$. ✓

Adding works because the two matching cells are separate slices of the whole. Together they cover the sum of their proportions.

| Rule | You want | It is legal only if | Operation |
| --- | --- | --- | --- |
| **AND** | A *and* B both happen | A and B are independent | multiply |
| **OR** | A *or* B happens | A and B are mutually exclusive | add |

#### Refuting "tails is due"

Restrict the grid to the row where flip 1 was heads. Only two cells remain: HH and HT. One of the two has flip 2 equal to T, so the chance is still $\frac12$. The same count in the tails row also gives $\frac12$. Knowing flip 1 changed nothing about flip 2.

A longer streak does the same thing with a bigger grid. The coin has no memory and nothing carries over between flips.

The long-run claim survives because later flips do not "make up for" the streak. They bury it. After 5 heads, the next 1000 flips will be close to half heads, and the first 5 become a tiny share of the total.

---

### Faded Example

A fair coin is flipped and a fair six-sided die is rolled. The faces are 1, 2, 3, 4, 5, 6. You want the chance of **heads and an even number**. Fill in each blank, then open the key.

> [!question] Faded Example: Heads and Even
>
> - **Step 1.** The coin has ___ outcomes and the die has ___ outcomes. A grid has ___ cells in all.
> - **Step 2.** Cells that match "heads and even": heads paired with 2, with 4, or with 6. That is ___ cells.
> - **Step 3.** Chance by counting: ___ out of ___, which simplifies to ___.
> - **Step 4.** Which rule applies, and why? Chance of heads = ___. Chance of an even face = ___. Product = ___.
> - **Step 5.** Does the rule agree with the count?

> [!check]- Answer & Why
>
> - **Step 1.** 2 coin outcomes, 6 die outcomes, $2 \times 6 = 12$ cells. Each cell is $\frac1{12}$ of the total.
> - **Step 2.** 3 matching cells: (H,2), (H,4), (H,6).
> - **Step 3.** $\frac{3}{12} = \frac14$.
> - **Step 4.** The AND rule applies, because the coin result does not influence the die result. Heads is $\frac12$ and an even face is $\frac36 = \frac12$, so the product is $\frac12 \times \frac12 = \frac14$.
> - **Step 5.** Yes, both give $\frac14$. When the events really are independent, counting and the rule must agree. A mismatch means you miscounted or the events are not independent.

---

### Boundary Conditions & Failure Modes

The rules fail silently when their conditions are broken. Test the condition before you operate.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **The first outcome changes the second** | Multiplying the original fractions gives a wrong answer | Count cells instead (example below) |
| **"A or B" where both can happen together** | Adding counts the shared cell twice | Count cells (example below) |
| **Outcomes not equally likely** (for example a bent coin) | Counting cells as equal slices is wrong | The rules still work if you know each chance. The cell count does not |

#### Failure 1: events that influence each other

A bag holds 2 red marbles and 2 blue marbles. You draw two marbles **without putting the first one back**. What is the chance both are red?

The naive answer is $\frac12 \times \frac12 = \frac14$. It is wrong, because the first draw changes what is left in the bag.

Count instead. The first draw has 4 possible marbles and the second has 3 left, so there are $4 \times 3 = 12$ equally likely ordered pairs. Red-then-red can happen $2 \times 1 = 2$ ways. The chance is $\frac2{12} = \frac16$, not $\frac14$.

#### Failure 2: overlapping "or"

What is the chance that flip 1 is heads **or** flip 2 is heads? Adding gives $\frac12 + \frac12 = 1$, which would mean it is certain. That is false, because TT exists. The two events overlap in the cell HH, and adding counts that cell twice.

Counting gives HH, HT, TH, so $\frac34$. The OR rule is for events that cannot overlap.

#### Refuting "1 in 4 means exactly one in every four"

The chance of HH in one round of two flips is $\frac14$. Suppose you play 4 rounds. Does "1 in 4" guarantee exactly one HH?

Each round misses HH with chance $\frac34$. The rounds are independent, so multiply four times:

$$
\frac34 \times \frac34 \times \frac34 \times \frac34 = \frac{81}{256} \approx 32\%
$$

About a third of the time, four rounds produce **no** HH at all. A chance of $\frac14$ describes the proportion over a long run. It is not a quota for every group of four.

---

### Exit Check (Unassisted Problem & Transfer)

Use the grid, then the rule, then compare.

> [!question] Exit Check: Unassisted Problem  
> A fair coin is flipped and a fair six-sided die is rolled.
>
> **(a)** What is the chance of **tails and a number greater than 4**? Find it by counting, then by rule, and say which rule and why.
>
> **(b)** What is the chance the die shows **1 or 6**? Say which rule applies and why it is legal.
>
> **(c)** A friend says: "The die has shown 3 four times in a row, so a 3 is now less likely." Respond in two sentences.

> [!check]- Answer & Why  
> **(a)** The grid has 12 cells. Matching cells are (T,5) and (T,6), so 2 cells, giving $\frac2{12} = \frac16$. By rule, tails is $\frac12$ and "greater than 4" (a 5 or a 6) is $\frac26 = \frac13$. They are independent, so multiply: $\frac12 \times \frac13 = \frac16$. ✓
>
> **(b)** A single roll cannot show both 1 and 6, so the outcomes are mutually exclusive and adding is legal: $\frac16 + \frac16 = \frac13$.
>
> **(c)** The die has no memory, so each roll is independent and a 3 is still $\frac16$. Past rolls do not shift the next one. If the friend sees a pattern in four 3s, that is a streak, and streaks are expected over many rolls.

> [!question] Exit Check: Transfer  
> Here is a made-up scenario with invented numbers. It is for practice and is not a real measurement of any enzyme. [Unverified as real biology.]
>
> A hypothetical enzyme works in two steps. Its substrate (the molecule it acts on) binds correctly with chance $\frac34$. Then a second, separate event succeeds with chance $\frac12$. The two events do not influence each other.
>
> **(a)** What is the chance both succeed in one attempt?
>
> **(b)** A student adds $\frac34 + \frac12$ to answer (a). Without doing the correct calculation, explain how you know this must be wrong.
>
> **(c)** Out of 4 attempts, does the answer to (a) guarantee exactly that fraction succeed?

> [!check]- Answer & Why  
> **(a)** The events are independent and the target is "both," so the AND rule applies: $\frac34 \times \frac12 = \frac38$.
>
> **(b)** The sum is $\frac54$, which is larger than 1, and no chance can exceed 1. Also, "both" cannot be bigger than either event alone. The sum is an OR operation, and "both" is an AND. The two events can happen together, so they are not mutually exclusive.
>
> **(c)** No. $\frac38$ is a long-run proportion, so 4 attempts need not give exactly one-and-a-half successes, which is impossible anyway. A short run can stray, as the $\frac{81}{256}$ calculation showed.

---

### Retention Anchors

**Decision triggers**

- The question says "both" or "and" → check independence → **multiply**.
- The question says "either" or "or" → check mutual exclusivity → **add**.
- Unsure whether a rule is legal → **count cells**, then compare.

**Invariants**

- Every chance lies between $0$ and $1$. An answer above 1 means you misused a rule.
- A probability is a long-run proportion, not a promise about the next trial or any short run.
- Independent trials carry no memory: past results do not change the next chance.

**Common error traps**

| Trap | Why it fails |
| --- | --- |
| "After many heads, tails is due" | The next flip has no memory. Restricting the grid to the heads row still gives $\frac12$ |
| "1 in 4 means exactly one in every four" | $\frac14$ is a long-run proportion. Four rounds give no success about 32% of the time |
| Multiplying when the first outcome changes the second | Independence is required (marbles without replacement gave $\frac16$, not $\frac14$) |
| Adding when the events can overlap | Shared cells are counted twice (the heads-or-heads example gave 1 instead of $\frac34$) |
