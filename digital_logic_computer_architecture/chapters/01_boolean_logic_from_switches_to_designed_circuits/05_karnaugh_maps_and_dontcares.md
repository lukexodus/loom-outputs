## Karnaugh Maps and Don't-Cares

### Advance Organizer

**Goal.** By the end of this unit you can take a truth table with 3 or 4 inputs, draw it as a grid, circle groups of cells, and read off a **minimal sum of products**. That means an OR of AND terms with as few terms as possible, and then as few literals as possible. A **literal** is one appearance of a variable, either plain ($B$) or inverted ($B'$, meaning NOT $B$).

**What you already have.**

- From ch01.it04 (Simplifying with Boolean Laws and De Morgan): two terms that differ only in one variable's inversion combine, as in $XY + XY' = X$.
- From ch01.it03 (Truth Table to Circuit: Sum of Products): each row with output 1 becomes one **minterm**, an AND that mentions every input, and you OR the minterms together.

**When to use this.** Use it when a sum-of-products circuit straight from a truth table is bigger than it needs to be, and you have only a few inputs. The map lets you *see* which terms combine instead of hunting for them with algebra.

> [!question] Entry Prediction  
> Four inputs $ABCD$ form a binary number, with place values 8, 4, 2, 1.
>
> - Rows 7 (`0111`) and 8 (`1000`) sit next to each other in the truth table.
> - Rows 5 (`0101`) and 7 (`0111`) do not.
>
> Which pair of minterms combines into one shorter term? Predict before opening.

> [!check]- Answer & Why  
> Only rows **5 and 7** combine. They differ in one bit, $C$:
>
> $$
> A'BC'D + A'BCD = A'BD(C' + C) = A'BD
> $$
>
> Rows 7 and 8 differ in all four bits, so no variable can be factored out. Being consecutive numbers says nothing about whether two rows combine. You need a layout where "touching" means "differs in exactly one bit".

### Conceptual Why + Worked Example

#### Idea 1: Neighbors must differ in exactly one bit

A **Karnaugh map** (K-map) is a truth table folded into a grid. Some inputs label the rows and the rest label the columns. Each cell is one truth-table row.

The trick is the order of the labels. We use **Gray-code order**, in which each label differs from the next in exactly one bit:

$$
00,\ 01,\ 11,\ 10
$$

```mermaid
flowchart LR
  A["CD = 00"] -->|"only D changes"| B["CD = 01"]
  B -->|"only C changes"| C["CD = 11"]
  C -->|"only D changes"| D["CD = 10"]
  D -->|"only C changes (wraparound)"| A
```

The order is a loop. The last label, `10`, also differs from the first, `00`, in just one bit. So the left and right edges of the map are neighbors, and so are the top and bottom edges.

**Misconception to drop: "columns count 00, 01, 10, 11."** In counting order, columns `01` and `10` would touch. Both of their bits differ, so combining them gives $C'D + CD'$. That is $C \oplus D$ (XOR), and neither variable disappears. A circle drawn there would be a false promise.

#### The cell numbers

Each cell's number still comes from binary place value (ch00.it01). For example, row `11` with column `01` is `1101`, which is $8 + 4 + 1 = 13$.

| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 0 | 1 | 3 | 2 |
| **01** | 4 | 5 | 7 | 6 |
| **11** | 12 | 13 | 15 | 14 |
| **10** | 8 | 9 | 11 | 10 |

Notice that 3 comes before 2, and that row `11` comes before row `10`. A 3-variable map uses $A$ for two rows and $BC$ for four columns, so its rows read 0, 1, 3, 2 and 4, 5, 7, 6.

#### Idea 2: Groups come in powers of two

| Rule | Why it is true |
| --- | --- |
| A group is a rectangle of 1, 2, 4, 8, or 16 cells | Each combining step merges two equal-sized blocks, so the size doubles |
| A group contains no 0 | Its term would output 1 where the table says 0 |
| Every 1 is in at least one group | A missed 1 would make the circuit output 0 there |
| Make each group as large as possible | Each doubling removes one literal |
| Use as few groups as possible | Each group costs one AND term |
| Groups may overlap and may wrap around edges | Covering a 1 twice changes nothing under OR, and edge cells differ in one bit |

In a 4-variable map, groups of 1, 2, 4, 8, and 16 cells give terms with 4, 3, 2, 1, and 0 literals. A group of 16 means the output is always 1. A group of 3 or 6 is illegal because no single AND term is true on exactly that many cells.

**To read a group,** keep each variable that stays the same across all its cells (plain if it is 1, inverted if it is 0). Drop each variable that changes.

#### The procedure

1. Fill the map from the truth table.
2. Find any 1 that has only one largest group available, and circle that group. You are forced to use it.
3. Cover the remaining 1s with as few large groups as possible.
4. Read one term from each group and OR the terms.
5. Check the result against the truth table.

#### Worked Example A: wraparound and overlap (3 variables)

**Problem.** $F(A,B,C) = 1$ on rows 0, 2, 4, 5, 6. Directly from the table, this takes 5 minterms of 3 literals each, or 15 literals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 200" width="100%" style="max-width:460px" role="img">  
<title>(svg_diagram) Three-variable Karnaugh map with a wraparound group of four and an overlapping pair</title>  
<g stroke="currentColor" stroke-width="1" fill="none" opacity="0.5">  
<path d="M80 60H400V180H80Z M160 60V180 M240 60V180 M320 60V180 M80 120H400" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="240" y="24">BC</text><text x="35" y="125">A</text>  
<text x="120" y="48">00</text><text x="200" y="48">01</text><text x="280" y="48">11</text><text x="360" y="48">10</text>  
<text x="62" y="95">0</text><text x="62" y="155">1</text>  
<text x="120" y="95">1</text><text x="200" y="95">0</text><text x="280" y="95">0</text><text x="360" y="95">1</text>  
<text x="120" y="155">1</text><text x="200" y="155">1</text><text x="280" y="155">0</text><text x="360" y="155">1</text>  
</g>  
<g fill="none" stroke="`#e8590c`" stroke-width="3">  
<path d="M76 66H144Q154 66 154 76V164Q154 174 144 174H76" />  
<path d="M404 66H336Q326 66 326 76V164Q326 174 336 174H404" />  
</g>  
<rect x="90" y="130" width="140" height="38" rx="12" fill="none" stroke="`#1c7ed6`" stroke-width="3" stroke-dasharray="8 4" />  
</svg>

*Solid orange: one group of four that wraps from the right edge to the left. Dashed blue: a pair.*

| Step | Action | Rationale |
| --- | --- | --- |
| 1 | Circle cells 0, 4, 2, 6 as **one** group | Columns `00` and `10` are neighbors. $C = 0$ throughout, while $A$ and $B$ change. Term: $C'$ |
| 2 | Pair cell 5 with cell 4 | Cell 4 is already covered, but reusing it lets 5 join a pair. $A = 1$ and $B = 0$ stay fixed. Term: $AB'$ |
| 3 | OR the terms | $F = C' + AB'$ |
| 4 | Check a 1 and a 0 | Row 5 (`101`): $AB' = 1$, correct. Row 7 (`111`): both terms are 0, correct |

The result has 3 literals instead of 15.

**Misconception to drop: "groups may not overlap or wrap."** Without overlap, cell 5 would be stuck alone as $AB'C$. Without wraparound, the group of four would split into two smaller groups. Both restrictions make the circuit bigger for no reason.

#### Idea 3: Don't-care inputs

**Binary-coded decimal (BCD)** stores one decimal digit, 0 to 9, in 4 bits. Four bits give 16 patterns, so codes 10 to 15 are left over.

If the surrounding system **guarantees** that those codes never arrive, nobody can observe what the circuit does for them. Such an input is called a **don't-care** and is marked **X**. For each X separately, you may treat it as 1 if that enlarges a group, or as 0 otherwise. You never *have* to cover an X.

#### Worked Example B: "Is this digit 5 or more?"

**Problem.** Output 1 for digits 5 to 9 and 0 for digits 0 to 4. Codes 10 to 15 never occur.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 265" width="100%" style="max-width:470px" role="img">  
<title>(svg_diagram) Four-variable Karnaugh map for decimal digits five and above with don't-cares</title>  
<g stroke="currentColor" stroke-width="1" fill="none" opacity="0.5">  
<path d="M90 60H330V252H90Z M150 60V252 M210 60V252 M270 60V252 M90 108H330 M90 156H330 M90 204H330" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="210" y="24">CD</text><text x="30" y="161">AB</text>  
<text x="120" y="48">00</text><text x="180" y="48">01</text><text x="240" y="48">11</text><text x="300" y="48">10</text>  
<text x="70" y="89">00</text><text x="70" y="137">01</text><text x="70" y="185">11</text><text x="70" y="233">10</text>  
<text x="120" y="89">0</text><text x="180" y="89">0</text><text x="240" y="89">0</text><text x="300" y="89">0</text>  
<text x="120" y="137">0</text><text x="180" y="137">1</text><text x="240" y="137">1</text><text x="300" y="137">1</text>  
<text x="120" y="185">X</text><text x="180" y="185">X</text><text x="240" y="185">X</text><text x="300" y="185">X</text>  
<text x="120" y="233">1</text><text x="180" y="233">1</text><text x="240" y="233">X</text><text x="300" y="233">X</text>  
</g>  
<rect x="94" y="160" width="232" height="88" rx="12" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<rect x="155" y="112" width="110" height="88" rx="12" fill="none" stroke="`#1c7ed6`" stroke-width="3" stroke-dasharray="8 4" />  
<rect x="215" y="117" width="110" height="78" rx="12" fill="none" stroke="`#2f9e44`" stroke-width="3" stroke-dasharray="2 4" />  
<g font-family="sans-serif" font-size="14">  
<text x="350" y="130" fill="`#1c7ed6`">dashed: BD</text>  
<text x="350" y="155" fill="`#2f9e44`">dotted: BC</text>  
<text x="350" y="215" fill="`#e8590c`">solid: A</text>  
</g>  
</svg>

| 1s to cover | Largest group | What stays fixed | Term |
| --- | --- | --- | --- |
| 8, 9 | The whole bottom half: cells 8 to 15 | $A = 1$ | $A$ |
| 5 | Cells 5, 7, 13, 15 | $B = 1$, $D = 1$ | $BD$ |
| 6 | Cells 6, 7, 14, 15 | $B = 1$, $C = 1$ | $BC$ |

Each group is forced, because each is the only largest group for at least one 1. Cell 7 is covered by both $BD$ and $BC$, which is fine.

$$
F = A + BD + BC
$$

**Check.** Digit 4 (`0100`) has $A = 0$, $C = 0$, $D = 0$, so $F = 0$. Digit 6 (`0110`) makes $BC = 1$, so $F = 1$.

**What the X's bought you:**

| Design | Expression | Literals |
| --- | --- | --- |
| Straight from the truth table | five 4-literal minterms | 20 |
| Map, treating codes 10 to 15 as 0 | $A'BD + A'BC + AB'C'$ | 9 |
| Map, using don't-cares | $A + BD + BC$ | 5 |

The finished circuit still produces a definite output for codes 10 to 15. Here it is always 1, because $A = 1$ for all of them. "Don't-care" describes your freedom while designing. It does not describe a third voltage or a random output.

### Faded Example

**Problem.** For a BCD input, output 1 for digits **0, 2, 7, 8**. Codes 10 to 15 never occur. The top half of the map is filled in for you.

| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 1 | 0 | 0 | 1 |
| **01** | 0 | 0 | 1 | 0 |
| **11** | ? | ? | ? | ? |
| **10** | ? | ? | ? | ? |

> [!question] Fill the missing steps
>
> 1. Fill rows `11` and `10`.
> 2. Find the largest group containing cell 0. (Look at all four edges.) Which cells are in it, and what is its term?
> 3. Find the largest group containing cell 7. What is its term?
> 4. Write $F$, then check digit 6.

> [!check]- Answer & Why  
> **1.**
>
| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **11** | X | X | X | X |
| **10** | 1 | 0 | X | X |
>
> Row `11` holds codes 12 to 15, all unused. In row `10`, digit 8 is a 1, digit 9 is a 0, and codes 11 and 10 are unused.
>
> **2.** The **four corners**: cells 0, 2, 8, 10. The map wraps left to right and top to bottom at once. Cell 10 is an X, used as 1 to complete the group. $B = 0$ and $D = 0$ stay fixed, so the term is $B'D'$.
>
> **3.** Cells **7 and 15**, giving $BCD$. Cell 15 is an X, used as 1. No group of four works, because each candidate would include a 0.
>
> **4.** $F = B'D' + BCD$. Digit 6 (`0110`) has $B = 1$, so $B'D' = 0$. It has $D = 0$, so $BCD = 0$. Therefore $F = 0$, which is correct.

### Boundary Conditions & Failure Modes

**1. A "never happens" promise that is false.** Suppose code 12 does arrive at the "5 or more" circuit. It outputs 1, with no warning that the input was not a digit. If the specification says invalid codes must give 0, those cells are **0s, not X's**, and the 9-literal design is the correct one. Smaller is only better if it still meets the requirement.

**2. Too many variables.** Each added input doubles the number of cells. Maps work well for 3 or 4 variables. With 5, you must compare two 4-variable maps as stacked layers, and beyond that the neighbors become very hard to see. Larger problems are handed to logic-minimization software.

**3. "Minimal sum of products" is not "smallest possible circuit."** $A + BD + BC$ can be factored into $A + B(C + D)$, which uses fewer gate inputs. The map does not look for that form.

**4. Checkerboard patterns.** For $A \oplus B \oplus C$, no two 1s are neighbors, so nothing groups and you are left with four 3-literal minterms. XOR gates build it far more compactly.

**5. Ties.** Some maps allow two different groupings of equal cost. Both answers are correct. They agree on every 0 and 1 in the specification, though they may treat an X differently.

### Exit Check (Unassisted Problem & Transfer)

Draw your own maps on paper before opening either key.

> [!question] Problem 1: Unassisted  
> For a BCD input $ABCD$, output 1 for digits **2, 3, 4, 5** and 0 for the other digits. Codes 10 to 15 never occur. Find a minimal sum of products.

> [!check]- Answer & Why
>
| AB ↓ CD → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **00** | 0 | 0 | 1 | 1 |
| **01** | 1 | 1 | 0 | 0 |
| **11** | X | X | X | X |
| **10** | 0 | 0 | X | X |
>
> - Cells 2, 3, 10, 11 form a group of four that wraps from the top row to the bottom row. It gives $B'C$.
> - Cells 4, 5, 12, 13 form a group of four. It gives $BC'$.
>
> $$
> F = B'C + BC' = B \oplus C
> $$
>
> **Why.** Without wraparound and the X's, you would get $A'B'C + A'BC'$, which is 6 literals instead of 4. The X's in cells 14 and 15 stay uncovered (treated as 0), because no 1 needs them.

> [!question] Problem 2: Transfer  
> A water tank has three wetness sensors at low ($L$), middle ($M$), and high ($H$) positions. A sensor reads 1 when it is under water. Water fills from the bottom, so working sensors can only read $LMH$ = `000`, `100`, `110`, or `111`.
>
> A warning lamp must light when the tank is **empty** (`000`) or **full** (`111`), and stay off for the other two working readings.
>
> - **(a)** Find a minimal sum of products.
> - **(b)** A broken low sensor produces `011`. What does your lamp do, and what does that reveal about your assumption?

> [!check]- Answer & Why  
> **(a)** The four impossible readings are don't-cares.
>
| L ↓ MH → | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **0** | 1 | X | X | X |
| **1** | 0 | X | 1 | 0 |
>
> - The whole top row is a group of four, giving $L'$.
> - The two middle columns (cells 1, 3, 5, 7) are a group of four, giving $H$.
>
> $$
> F = L' + H
> $$
>
> The middle sensor drops out entirely. Given working sensors, "empty" means the low sensor is dry, and "full" means the high sensor is wet.
>
> **(b)** For `011`, $L' = 1$, so the lamp lights. That happens to be a warning, but only by the way the X was grouped, not because you designed fault detection. The don't-cares assumed the sensors always work. If faults must be handled, state the required output for each faulty reading and put real 0s or 1s in those cells.

### Retention Anchors

**Decision triggers**

- 3 or 4 inputs and a bulky sum of products: draw a map.
- The specification *guarantees* that some inputs never occur: mark them X.
- The inputs can occur but the output matters: use 0 or 1, never X.

**Invariants**

- Labels run `00, 01, 11, 10`, so every neighbor differs in one bit.
- Edges wrap, and groups may overlap.
- Group sizes are powers of two, and each doubling removes one literal.
- Cover every 1, never a 0, and an X only if it helps.

**Common error traps**

| Trap | Self-check |
| --- | --- |
| Labeling columns in counting order | Does each neighboring label differ in exactly one bit? |
| Missing edge or corner groups | Did I look left to right, top to bottom, and at the four corners? |
| Stopping at a small group | Can this group double without taking in a 0? |
| Adding a group just to cover X's | Does this group cover a 1 that no other chosen group covers? |
| Transposing cells 2 and 3, or rows `11` and `10` | Did I place each row number using the labels 8, 4, 2, 1? |
