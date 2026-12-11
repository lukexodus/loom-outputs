## Multiplying and Dividing Fractions

### Advance Organizer

**Where you are:** Chapter 0, Unit 7. You can already add and subtract fractions by rewriting them in a shared unit (a common denominator). This unit finishes fraction arithmetic by adding multiplication and division.

**Quick refresher (ch00.it05):** A fraction such as $\frac{3}{5}$ is a single number on the number line, meaning 3 copies of the unit $\frac{1}{5}$.

**Spiral link (ch00.it03):** The sign rules you built for signed numbers still decide whether an answer is positive or negative. This unit adds the other half: deciding the answer's **size**.

**Problem this unit solves:** Later you will rearrange and solve problems with fractions in them, with no reference sheet. That requires knowing *why* the division rule works, so you can rebuild it if you forget it and catch yourself when you misapply it.

**New terms, defined before use:**

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Fraction of a fraction | Taking a part of a part. The word "of" means multiply. | half of a third of a pan |
| Reciprocal | The number you multiply by to get exactly 1. You get it by swapping top and bottom. | the reciprocal of $\frac{3}{4}$ is $\frac{4}{3}$ |
| Divisor | The number you divide **by**, which is the second number. | in $6 \div 2$, the divisor is 2 |
| Dividend | The number being divided, which is the first number. | in $6 \div 2$, the dividend is 6 |

> [!question] Entry Prediction  
> Before reading on, commit to an answer. Is $12 \div \frac{1}{3}$ **bigger** or **smaller** than 12? Then compare it with $12 \times \frac{1}{3}$ and $12 \div 3$. Which two of these three give the same result?

> [!check]- Answer & Why  
> $12 \div \frac{1}{3} = 36$, which is **bigger** than 12. Division asks "how many of these fit?" Each whole holds 3 thirds, so 12 wholes hold $12 \times 3 = 36$ thirds. Both $12 \times \frac{1}{3}$ and $12 \div 3$ equal 4: taking a third of 12 is the same as splitting 12 into 3 equal parts. If you predicted that dividing would make 12 smaller, that is the misconception this unit repairs. Dividing by a number **less than 1** makes the result grow.

### Concrete-to-Abstract Model

#### Stage 1 (Concrete): a part of a part

You have $\frac{3}{4}$ of a pan of brownies left, and you eat $\frac{2}{3}$ **of what is left**. What fraction of the **whole pan** did you eat?

To answer, cut the pan into 4 columns and keep 3 of them (that is the $\frac{3}{4}$). Then cut across into 3 rows and eat 2 rows of the part you kept (that is $\frac{2}{3}$ of it).

#### Stage 2 (Representational): the area picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 230" width="560" role="img" aria-label="Area model of two-thirds of three-fourths (svg_diagram)">  
<title>Two-thirds of three-fourths of a pan (svg_diagram)</title>  
<rect x="20" y="20" width="180" height="180" fill="`#cfe3f7`" />  
<rect x="20" y="20" width="180" height="120" fill="`#3b7dd8`" />  
<rect x="20" y="20" width="240" height="180" fill="none" stroke="#333" stroke-width="2" />  
<line x1="80" y1="20" x2="80" y2="200" stroke="#333" />  
<line x1="140" y1="20" x2="140" y2="200" stroke="#333" />  
<line x1="200" y1="20" x2="200" y2="200" stroke="#333" stroke-width="2" />  
<line x1="20" y1="80" x2="260" y2="80" stroke="#333" />  
<line x1="20" y1="140" x2="260" y2="140" stroke="#333" />  
<text x="20" y="218" font-size="13" fill="#555">kept: 3 of 4 columns</text>  
<text x="280" y="50" font-size="14" fill="#555">Light + dark = 3/4 of the pan (kept)</text>  
<text x="280" y="80" font-size="14" fill="#555">Dark = 2 of 3 rows of the kept part</text>  
<text x="280" y="125" font-size="14" fill="#555">Whole pan: 3 × 4 = 12 small pieces → bottom 12</text>  
<text x="280" y="150" font-size="14" fill="#555">Dark pieces: 2 × 3 = 6 → top 6</text>  
<text x="280" y="185" font-size="14" fill="#555">Eaten: 6/12 = 1/2 of the whole pan</text>  
</svg>

#### Stage 3 (Abstract): multiply tops, multiply bottoms

$$
\frac{2}{3} \times \frac{3}{4} = \frac{2 \times 3}{3 \times 4} = \frac{6}{12} = \frac{1}{2}
$$

**Invariant (why the rule works):** The **bottoms multiply** because cutting the whole one way and then the other way produces bottom-times-bottom small pieces. The **tops multiply** because the pieces you keep form a block that is top-times-top pieces in size. The rule records the picture; it is not an arbitrary trick.

A whole number is a fraction with bottom 1, so $5 = \frac{5}{1}$ and $5 \times \frac{2}{7} = \frac{10}{7}$.

**Reduce first (same answer, smaller numbers).** In $\frac{8}{15} \times \frac{5}{12}$, the product's top is $8 \times 5$ and its bottom is $15 \times 12$. You may cancel any common factor between a top and a bottom *before* multiplying. This is just reducing by a common factor, done early. Here 8 and 12 share 4, and 5 and 15 share 5:

$$
\frac{8}{15} \times \frac{5}{12} = \frac{2}{3} \times \frac{1}{3} = \frac{2}{9}
$$

As a check, the long way gives $\frac{40}{180}$, which also reduces to $\frac{2}{9}$.

#### Grow or shrink?

The multiplier's relationship to 1 decides what happens to the starting number:

| Multiplier | What happens to the starting number | Example |
| --- | --- | --- |
| greater than 1 | grows | $6 \times \frac{3}{2} = 9$ |
| exactly 1 | stays the same | $6 \times \frac{4}{4} = 6$ |
| between 0 and 1 | shrinks | $6 \times \frac{1}{2} = 3$ |

For negative numbers, apply the same rule to **distance from zero** (absolute value), and let the sign rules from ch00.it03 decide the direction. For example, $-6 \times \frac{1}{2} = -3$: the distance from zero shrinks from 6 to 3.

#### The reciprocal

Two numbers are **reciprocals** when their product is 1. For example, $\frac{3}{4} \times \frac{4}{3} = \frac{12}{12} = 1$. Swapping top and bottom always works, because the product's top and bottom become the same two numbers multiplied together.

| Number | Reciprocal | Why the product is 1 |
| --- | --- | --- |
| $\frac{2}{5}$ | $\frac{5}{2}$ | $\frac{10}{10}$ |
| $7 = \frac{7}{1}$ | $\frac{1}{7}$ | $\frac{7}{7}$ |
| $-\frac{2}{3}$ | $-\frac{3}{2}$ | a negative times a negative is positive, giving $\frac{6}{6}$ |
| $0$ | **none** | 0 times anything is 0, never 1 |

The missing reciprocal of 0 is the same fact you met in ch00.it03: **division by zero is undefined.**

#### Division: "how many fit?"

**Concrete case.** $3 \div \frac{1}{4}$ asks how many quarters fit in 3. Each whole holds 4 quarters, so 3 wholes hold 12. That means $3 \div \frac{1}{4} = 3 \times 4$, and dividing by $\frac{1}{4}$ gave the same result as multiplying by its reciprocal.

**Harder case, using only tools you already have.** To find $\frac{2}{3} \div \frac{4}{5}$, put both fractions in a shared unit, fifteenths:

$$
\frac{2}{3} = \frac{10}{15}, \qquad \frac{4}{5} = \frac{12}{15}
$$

Now the question is "how many groups of 12 fifteenths fit in 10 fifteenths?" One full group would need 12 fifteenths. Each fifteenth is $\frac{1}{12}$ of a group, so 10 fifteenths make $\frac{10}{12}$ of a group.

Now trace where the numbers came from. The 10 is $2 \times 5$ and the 12 is $3 \times 4$, so:

$$
\frac{2}{3} \div \frac{4}{5} = \frac{2 \times 5}{3 \times 4} = \frac{2}{3} \times \frac{5}{4}
$$

The divisor flipped by itself. In general:

$$
\text{dividing by } \frac{\text{top}}{\text{bottom}} \;\text{ means multiplying by }\; \frac{\text{bottom}}{\text{top}}
$$

**Check with the inverse.** Division undoes multiplication, so the answer times the divisor should give back the dividend: $\frac{10}{12} \times \frac{4}{5} = \frac{40}{60} = \frac{2}{3}$. ✓

```mermaid
flowchart LR
  A["Divide by a positive fraction"] --> B{"Compare the divisor with 1"}
  B -->|"less than 1"| C["Reciprocal is greater than 1"] --> D["Result GROWS"]
  B -->|"equal to 1"| E["Reciprocal is 1"] --> F["Result UNCHANGED"]
  B -->|"greater than 1"| G["Reciprocal is less than 1"] --> H["Result SHRINKS"]
```

**Invariant:** Every division by a fraction is a multiplication by that fraction's reciprocal. So the grow-or-shrink rule for multiplication predicts division too: you apply the rule to the reciprocal.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $-\frac{5}{6} \div \frac{10}{9}$

| Step | Action | Why |
| --- | --- | --- |
| 1. Predict | The divisor $\frac{10}{9}$ is greater than 1, so the distance from zero should **shrink** below $\frac{5}{6}$. The sign should be negative, because a negative divided by a positive is negative. | A prediction lets you catch errors at the end. |
| 2. Find the divisor | The divisor is $\frac{10}{9}$, the second number. | Only the divisor gets flipped. |
| 3. Flip it | $-\frac{5}{6} \times \frac{9}{10}$ | Dividing by a fraction is multiplying by its reciprocal. |
| 4. Reduce first | 5 and 10 share 5, giving 1 and 2. 9 and 6 share 3, giving 3 and 2. The problem becomes $-\frac{1}{2} \times \frac{3}{2}$. | Smaller numbers mean fewer arithmetic errors. |
| 5. Multiply | $-\frac{3}{4}$ | Multiply the tops, multiply the bottoms, and apply the sign rule. |
| 6. Verify | Check the inverse: $-\frac{3}{4} \times \frac{10}{9} = -\frac{30}{36} = -\frac{5}{6}$ ✓. Check the size: $\frac{3}{4} = \frac{9}{12}$ is less than $\frac{10}{12} = \frac{5}{6}$ ✓. | Both of the step 1 predictions hold. |

#### Faded example (you finish it)

> [!question] Faded Step  
> Find $\frac{4}{9} \div \frac{2}{3}$.  
> Step 1 (done for you): The divisor $\frac{2}{3}$ is less than 1, so predict that the result **grows**.  
> Step 2 (done for you): Flip the divisor to get $\frac{4}{9} \times \frac{3}{2}$.  
> Steps 3 to 5 (your turn): Reduce first, multiply, and then verify both the inverse check and your size prediction.

> [!check]- Answer & Why  
> **Reduce:** 4 and 2 share 2, giving 2 and 1. 3 and 9 share 3, giving 1 and 3. The problem becomes $\frac{2}{3} \times \frac{1}{1} = \frac{2}{3}$.  
> **Inverse check:** $\frac{2}{3} \times \frac{2}{3} = \frac{4}{9}$ ✓  
> **Size check:** $\frac{2}{3} = \frac{6}{9}$, which is greater than $\frac{4}{9}$, so the result grew as predicted. It grew because the divisor's reciprocal, $\frac{3}{2}$, is greater than 1.

#### Misconception 1: "Multiplication always makes bigger, and division always makes smaller"

**Why it feels true:** With whole numbers, every multiplier you used (other than 0 and 1) was at least 2. So "times" always grew things and "divided by" always shrank them.

**Counterexamples:** $12 \times \frac{1}{3} = 4$ (multiplying shrank 12), and $12 \div \frac{1}{3} = 36$ (dividing grew it).

**Repair:** The operation alone does not decide the size. **The number's relationship to 1 decides it.** Multiplying by a number less than 1 takes only part of the starting number. Dividing by a number less than 1 asks how many small pieces fit, and many small pieces fit.

#### Misconception 2: "When dividing, you can flip either fraction"

**What goes wrong:** Take $\frac{2}{3} \div \frac{4}{5}$, which correctly equals $\frac{5}{6}$. If you flip the *first* fraction instead, you get $\frac{3}{2} \times \frac{4}{5} = \frac{12}{10} = \frac{6}{5}$. That is the reciprocal of the correct answer: you actually computed $\frac{4}{5} \div \frac{2}{3}$.

**Repair:** In division, the order of the numbers matters: $6 \div 2 = 3$, but $2 \div 6 = \frac{1}{3}$. The derivation above flips the divisor because it is the size of the *group being counted*. The inverse check always catches this mistake: $\frac{6}{5} \times \frac{4}{5} = \frac{24}{25}$, which is not $\frac{2}{3}$.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Explain the cause  
> Without using the words "flip" or "reciprocal," explain why $6 \div \frac{2}{3} = 9$. Then use your explanation to show that this equals $6 \times \frac{3}{2}$.

> [!check]- Answer & Why  
> The division asks how many groups of $\frac{2}{3}$ fit in 6. Six wholes contain $6 \times 3 = 18$ thirds, and each group uses 2 thirds, so $18 \div 2 = 9$ groups fit. Notice what happened: you **multiplied by the bottom** (3) and **divided by the top** (2). That is exactly what multiplying by $\frac{3}{2}$ does: $6 \times \frac{3}{2} = \frac{18}{2} = 9$. The answer is larger than 6 because the groups are smaller than one whole.

> [!question] Exit 2: Predict before computing  
> Without calculating, rank these from largest to smallest, and spot the two that are equal: $\frac{7}{8} \div \frac{3}{4}$, $\quad \frac{7}{8} \times \frac{3}{4}$, $\quad \frac{7}{8} \div \frac{4}{3}$. Then compute all three to confirm.

> [!check]- Answer & Why  
> $\frac{7}{8} \div \frac{3}{4}$ is the **largest**, because its divisor is less than 1, so the result grows above $\frac{7}{8}$. It equals $\frac{7}{8} \times \frac{4}{3} = \frac{28}{24} = \frac{7}{6}$.  
> The other two are **equal**. Dividing by $\frac{4}{3}$ *is* multiplying by $\frac{3}{4}$, so both equal $\frac{21}{32}$, which is smaller than $\frac{7}{8}$ because each one multiplies by a number less than 1.

> [!question] Exit 3: Signs and size together  
> Compute $-\frac{9}{10} \div -\frac{3}{5}$. State its sign and size *before* computing, then verify.

> [!check]- Answer & Why  
> **Prediction:** The result is positive, because a negative divided by a negative is positive (ch00.it03). The divisor's distance from zero, $\frac{3}{5}$, is less than 1, so the result should be farther from zero than $\frac{9}{10}$.  
> **Compute:** $-\frac{9}{10} \times -\frac{5}{3}$. Reducing, 9 and 3 give 3 and 1, and 5 and 10 give 1 and 2. That leaves $\frac{3}{2}$, positive.  
> **Verify:** $\frac{3}{2}$ is greater than $\frac{9}{10}$ ✓. The inverse check gives $\frac{3}{2} \times -\frac{3}{5} = -\frac{9}{10}$ ✓.

> [!question] Exit 4: Boundary  
> A classmate writes $\frac{4}{7} \div \frac{0}{5} = \frac{4}{7} \times \frac{5}{0}$. Where exactly does this break, and why?

> [!check]- Answer & Why  
> $\frac{0}{5}$ is just 0, and 0 has **no reciprocal**: 0 times any number is 0, never 1. The expression $\frac{5}{0}$ would mean $5 \div 0$, which is undefined. So the flip rule is valid only for divisors that are not zero. This is the same boundary as "division by zero is undefined."

### Retention Anchors

**Core primitives**

- **"Of" means multiply.** A fraction of a fraction is found by multiplying the tops and multiplying the bottoms.
- **Reciprocal:** the number whose product with the original is 1. You get it by swapping top and bottom.
- **Dividing by a fraction is multiplying by its reciprocal.** Keep the dividend as it is and flip only the divisor.

**Causal edges**

- The bottoms multiply because two cuts make bottom × bottom small pieces, and the tops multiply because the kept block is top × top pieces.
- The divisor flips because, with a shared unit, division counts how many divisor-sized groups fit. That count works out to multiplying by the divisor's bottom and dividing by its top.
- The size of the result follows the multiplier's relationship to 1: less than 1 shrinks, more than 1 grows. For division, compare the **reciprocal** to 1. Equivalently, dividing by a divisor less than 1 makes the result grow.

**Boundary conditions**

- Zero has no reciprocal, so you can never divide by 0 or by any fraction equal to 0.
- For negative numbers, the grow-or-shrink rule applies to distance from zero, and the sign rules decide the direction.
- Cancelling common factors between a top and a bottom is allowed only across **multiplication**, never across addition. In $\frac{1}{2} + \frac{2}{3}$, nothing cancels.
- Always verify by multiplying the answer by the divisor. You should get back the number you started with.

**Next (ch00.it08):** Decimals, percents, and proportion will reuse every rule from this unit.
