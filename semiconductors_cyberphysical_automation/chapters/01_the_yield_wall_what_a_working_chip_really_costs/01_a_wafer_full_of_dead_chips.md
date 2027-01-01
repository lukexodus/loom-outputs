## A wafer full of dead chips

A factory finishes a thin, round slice of silicon covered in hundreds of identical little rectangles. Each one is tested electrically, and some fail. The factory has already paid to process every one of them, dead or alive.

### Advance Organizer

This chapter asks why a *working* chip costs what it does. This unit covers the first cause: some chips come off the production line dead, and **big ones suffer more than small ones**.

Two words come first:

- A **wafer** is the round slice of silicon on which chips are made, often 300 mm across.
- A **die** is one of the identical rectangles built on the wafer. It is later cut out and sealed in a protective case (a *package*) to become the chip you can hold.

You also need two earlier ideas:

- **Small units:** $1 \text{ mm} = 1{,}000 \text{ µm} = 1{,}000{,}000 \text{ nm}$.
- **Chance:** independent chances multiply, and averages over many tries grow steady.

To keep counting easy, we use a **60 mm × 60 mm square patch** from a wafer. The effect of the wafer's round shape comes in the next unit.

> [!question] Entry Prediction  
> A patch has 6 tiny flaws scattered on it, and each one ruins whatever die it lands on. You can cut the patch into **36 small dies** (10 mm × 10 mm) or **9 large dies** (20 mm × 20 mm). The flaws stay where they are.
>
> Which cut loses the bigger **share** of its dies: small, large, or neither? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **The large dies lose the bigger share.** There are still only 6 flaws, so the *number* of dead dies cannot exceed 6 in either cut. But 6 dead out of 36 is a small slice, while even 4 or 5 dead out of 9 is about half.
>
> If you answered "neither", you were treating the flaws as if they removed a fixed percentage. They hit *places*, and each place belongs to a die of some size.

### Intuition to Formalism

#### Concrete: one speck

Two neighbouring metal wires on a die can be only 30 nm apart. A 50 nm metal particle lands across the gap and connects them. Current now flows where it should not (a *short circuit*), and the die fails its test.

Scale that 10 mm die up to a 100 m football pitch, and the particle becomes a grain about 0.5 mm wide. One grain in the wrong spot takes out the whole pitch.

A **defect** is an unwanted flaw, such as a stray particle or a broken line. A **killer defect** is one that makes its die fail. Not every defect is a killer: it depends on how big it is and where it lands. A speck that touches nothing important may do no harm.

#### Representational: the same scatter, two cuts

Here are six killer defects, A to F, placed by their distance in mm from the left and top edges of the patch.

| Flaw | From left, from top | Small die (column, row) | Large die (column, row) |
| --- | --- | --- | --- |
| A | 5, 15 | 1, 2 | 1, 1 |
| B | 15, 5 | 2, 1 | 1, 1 |
| C | 45, 5 | 5, 1 | 3, 1 |
| D | 35, 35 | 4, 4 | 2, 2 |
| E | 5, 55 | 1, 6 | 1, 3 |
| F | 55, 45 | 6, 5 | 3, 3 |

In the picture below, compare the **Small dies** and **Large dies** panels. Both carry the **Same six flaws**, and each shaded square is a **Dead die**.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Two equal square patches with six dots in identical positions. In the 6 by 6 grid, six of 36 cells are shaded. In the 3 by 3 grid, five of nine cells are shaded, forming an X shape.](Attachments/ch01_it01_v1.jpg)
*Identical flaws, different cuts: 6 of 36 small dies are dead, against 5 of 9 large dies.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

#### Worked Example 1: count the dead

**Step 1. Mark each die that holds at least one flaw.** One killer defect is enough to fail a die.

Small-die cut:

| Row / Column | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | · | ✕ B | · | · | ✕ C | · |
| **2** | ✕ A | · | · | · | · | · |
| **3** | · | · | · | · | · | · |
| **4** | · | · | · | ✕ D | · | · |
| **5** | · | · | · | · | · | ✕ F |
| **6** | ✕ E | · | · | · | · | · |

Large-die cut:

| Row / Column | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | ✕ A, B | works | ✕ C |
| **2** | works | ✕ D | works |
| **3** | ✕ E | works | ✕ F |

**Step 2. Count each dead die once.** A and B share a large die. A die that is already dead cannot die again, so the large cut has 5 dead dies, not 6.

**Step 3. Divide by the number of dies in that cut.** Shares let us compare cuts with different die counts.

$$
\text{small: } \frac{6}{36} \approx 17\% \qquad \text{large: } \frac{5}{9} \approx 56\%
$$

**Step 4. Check the silicon that survives.** Small cut: $30 \times 100 = 3{,}000 \text{ mm}^2$ of working dies. Large cut: $4 \times 400 = 1{,}600 \text{ mm}^2$. Same patch and same flaws, yet the large cut keeps only about half as much working silicon.

#### Faded Example 1: go bigger still

> [!question] Finish the count  
> Cut the same patch into **4 dies**, each 30 mm × 30 mm.
>
> Done for you: A (5, 15) and B (15, 5) are both in the top-left die.
>
> Your turn: place C, D, E and F, then find the share of dead dies.

> [!check]- Answer & Why  
> C (45, 5) is top-right. D (35, 35) is bottom-right. E (5, 55) is bottom-left. F (55, 45) is bottom-right.
>
> All four dies are hit, so **100% are dead**. Each die now covers a quarter of the patch, which leaves the six flaws very few clean places to miss into.

#### Abstract: the rule

> **A die is dead if at least one killer defect lands anywhere on it. With the same scattered killer defects, a larger die is a bigger target, so larger-die products tend to lose a bigger share.**

Remember that area grows with the **square** of the side. Doubling a die's side from 10 mm to 20 mm makes the target **four** times as large.

### First-Principles Mechanism & Misconceptions

#### Why size matters

```mermaid
flowchart TD
    A["Larger die area"] --> B["Higher chance a flaw lands on this die"]
    B --> C{"Does the flaw break a circuit?"}
    C -- "No" --> D["Die still works"]
    C -- "Yes: killer defect" --> E["Die fails its electrical test"]
    E --> F["Whole die is discarded"]
```

Suppose each flaw lands independently, with every spot on the patch equally likely. The chance that one flaw hits a particular die is that die's share of the patch area. For the die to work, **every** flaw must miss it.

#### Worked Example 2: chance of survival

| Step | 10 mm die | 20 mm die | Why |
| --- | --- | --- | --- |
| One flaw hits it | $100/3600 = 1/36$ | $400/3600 = 1/9$ | Share of the area |
| One flaw misses it | $35/36$ | $8/9$ | Hit or miss, nothing else |
| All six miss | $(35/36)^6 \approx 0.84$ | $(8/9)^6 \approx 0.49$ | Independent chances multiply |
| Average share dead | about **16%** | about **51%** | 1 minus survival |

Our single patch gave 17% and 56%. One patch wobbles around the average, and the average over many patches grows steady.

Notice that four times the area gives about 3.2 times the loss here, not exactly four. A large die can catch two flaws and still only die once.

> [!question] Faded step  
> Do the same for a **30 mm** die. Its chance of being hit by one flaw is $900/3600 = 1/4$. What share is dead on average with six flaws?

> [!check]- Answer & Why  
> It misses one flaw with chance $3/4$. It misses all six with chance $(3/4)^6 \approx 0.18$. So about **82%** are dead on average.
>
> Our patch showed 100%. With only 4 dies per patch, one result can sit far from the average.

#### Where the rule applies

- **No killer defects:** both cuts lose nothing, so size makes no difference.
- **A flood of killer defects:** nearly every die dies in either cut, so the gap shrinks.
- **One large die made of exactly four small positions:** it dies if *any* of the four is hit. On the same patch, its cut can therefore never lose a smaller share than the small cut.
- **The model's limit:** we assumed flaws land evenly and independently. Real flaws do not always behave so neatly, so treat the calculated percentages as estimates.

#### Misconception 1: "Same factory, same share lost"

> [!question] Predict  
> A manager says: "We lose about 16% of our 10 mm chips. The line will be just as clean for our 20 mm chip, so we will lose about 16% of those too." What is wrong?

> [!check]- Answer & Why  
> **Refute:** The same average of six flaws per patch gives about 16% dead for 10 mm dies but about 51% for 20 mm dies.
>
> **Repair:** Cleanliness tells you how many flaws to expect on a given area. The share of dies lost depends on cleanliness **and** die size. A loss figure quoted without a die size cannot be carried over to a new product.

#### Misconception 2: "Just fix the bad spot"

> [!question] Predict  
> A die has one 50 nm particle shorting two wires. The rest of the die is perfect. What does the factory normally do?

> [!check]- Answer & Why  
> **It discards the die.**
>
> **Refute:** The flaw must first be found among an enormous number of tiny parts. Chips are built in many layers, so later layers may bury it. Fixing it would take extremely fine work, separately for every damaged die. Special lab tools can rewire a spot to help engineers study a design, but that is slow and is not a normal production fix.
>
> **Repair:** Treat a killer defect as the loss of the **whole die**, not just the damaged spot. Later units cover design choices that let some hit chips still be used, but these do not repair the flaw.

### Contrasting Cases

All dies below come from the same 60 mm patch.

| Case | Die | Chance one flaw hits it | What it shows |
| --- | --- | --- | --- |
| Small square | 10 × 10 mm = 100 mm² | 1/36 | The baseline |
| Large square | 20 × 20 mm = 400 mm² | 1/9 | Twice the side, four times the target |
| Long strip | 5 × 20 mm = 100 mm² | 1/36 | Same area as the small square, so the same target for point-like flaws |
| **Non-example:** an oven runs far too hot and ruins the whole wafer | Any size | Not a scattered flaw | Every die fails, so die size changes nothing |

The deciding quantity is **area**, and the rule is about **local, scattered** flaws.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain, from the flaw to the discarded die, why a large-die product loses a bigger share of its chips.

> [!check]- Answer & Why  
> A larger die covers more area, so it has a higher chance of catching at least one killer defect. One is enough to fail the whole die, and it is normally not repaired. So a larger share of large dies is thrown away.
>
> A complete answer links **area → chance of a hit → whole die lost**.

> [!question] 2. Discrimination  
> Rank these dies by expected share lost on the same line: X is 6 × 24 mm, Y is 14 × 14 mm, Z is 12 × 12 mm.

> [!check]- Answer & Why  
> Areas are X = 144 mm², Y = 196 mm², Z = 144 mm². So **Y loses the most, and X and Z tie**.
>
> X has the longest side, but a flaw hit depends on the area covered in our model.

> [!question] 3. Novel transfer: a roadmap claim  
> "Our next processor grows from a 15 mm die to a 30 mm die. It uses the same factory, so losses will not change." A 60 mm patch there carries 4 killer defects on average. Test the claim.

> [!check]- Answer & Why  
> The claim is false.
>
> - 15 mm die: hit chance $225/3600 = 1/16$. Survival is $(15/16)^4 \approx 0.77$, so about **23%** are dead.
> - 30 mm die: hit chance $900/3600 = 1/4$. Survival is $(3/4)^4 \approx 0.32$, so about **68%** are dead.
>
> Doubling the side quadrupled the target, although the factory stayed the same.

> [!question] 4. Novel transfer: split the large die  
> Return to flaws A to F. A team proposes building each large product from **any four good 10 mm dies**, tested first and then joined in one package, in place of one 20 mm die. Assume the joined dies do the same job and joining never fails. How many products does each plan give, and what would you check before believing it in real life?

> [!check]- Answer & Why
>
> - One large die per product: **4** products.
> - Four small dies per product: there are 30 good small dies, and $30 / 4 = 7.5$, so **7** complete products with 2 dies left over.
>
> A flaw now wastes 100 mm² instead of 400 mm², and good small dies can be gathered from anywhere on the patch.
>
> Check the assumptions. Joining costs money and can fail, the connections take up die area, and four joined dies may not perform as well as one. Fewer dead dies alone does not prove the plan is cheaper.

> [!question] 5. Spiral link: chances and averages  
> The calculation gave 51% dead for 20 mm dies, but our patch showed 56%. Is the calculation wrong? What would you expect over 100 patches, each with six randomly placed flaws?

> [!check]- Answer & Why  
> It is not wrong. A patch with 9 dies can only show steps of about 11%, so it cannot show exactly 51%. Over 100 such patches, lucky and unlucky scatters should largely balance, and the average share dead should be **close to 51%**, though not necessarily exact.

### Retention Anchors

**Primitives**

- **Wafer:** the round silicon slice on which chips are made.
- **Die:** one rectangle on the wafer that becomes a chip, or part of one.
- **Killer defect:** a flaw that makes its die fail.

**Causal edges**

- Larger area → higher chance of at least one hit → larger expected share of dead dies.
- Side doubles → area, and so the target, becomes four times as large.
- One killer defect → the whole die is normally lost.

**Refuted**

- ✗ "The same line loses the same share at any die size." Die size changes the share.
- ✗ "A damaged spot can usually be repaired." The die is normally discarded.
