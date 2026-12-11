## Powers, Grouping, and Order of Operations

### Advance Organizer

**Goal:** Work out the single number that any multi-step calculation stands for, and know which step happens first and which happens last. By the end you will be able to explain why $-3^2$ and $(-3)^2$ are different numbers.

**Prerequisite refresher (multiplying signed numbers):** Two numbers with the same sign multiply to a positive number, and two numbers with different signs multiply to a negative number. For example, $(-3)\times(-3) = 9$ and $(-3)\times 3 = -9$.

**Plain-language terms used below:**

- An **operation** is an action on numbers: add, subtract, multiply, divide, and the new one introduced here, taking a power.
- To **evaluate** a calculation is to carry out all its operations and end with one number.

**When this procedure applies:** whenever a calculation contains more than one operation. If you read left to right and just do each operation as you meet it, you will sometimes get a different number than another careful reader. This unit gives everyone one shared set of rules so that they all get the same number.

**Three new ideas:**

1. **Powers**, a compact way to write repeated multiplication.
2. **Operation precedence**, which operation goes before which.
3. **Grouping symbols**, including the fraction bar, which override the default order.

---

> [!question] Entry Prediction  
> Before reading on, write your best guess for each:
>
> 1. $2 + 3 \times 4$
> 2. $-3^2$
> 3. $12 \div 3 \times 2$

> [!check]- Answer & Why
>
> 1. **14.** Multiplication packages $3 \times 4$ into one number, 12, before the addition. A left-to-right reader gets $5 \times 4 = 20$, which is wrong.
> 2. **−9.** The small raised 2 acts on the 3 only. The minus sign (the opposite of a number) is applied afterward. Many people answer 9, which is the misconception this unit refutes.
> 3. **8.** Multiplication and division share one level, so you go left to right: $12 \div 3 = 4$, then $4 \times 2 = 8$. Multiplying first gives $12 \div 6 = 2$, which is wrong.
>
> The next section explains why each rule is what it is.

---

### Conceptual Why + Worked Example

#### Idea 1: A power is repeated multiplication

**Concrete picture:** Arrange dots in 3 rows with 3 dots in each row. The total is $3 \times 3 = 9$. Mathematicians shorten "multiply 3 by itself, using 3 copies" to $3^2$.

**Vocabulary:**

- The **base** is the number being multiplied by itself (here, 3).
- The **exponent** is the small raised number. It tells you how many copies of the base to multiply together (here, 2).
- The whole thing, such as $3^2$, is called a **power**.

| Written | Meaning (copies multiplied) | Value |
| --- | --- | --- |
| $5^1$ | one copy of 5 | 5 |
| $3^2$ | $3 \times 3$ | 9 |
| $2^3$ | $2 \times 2 \times 2$ | 8 |
| $2^4$ | $2 \times 2 \times 2 \times 2$ | 16 |
| $10^3$ | $10 \times 10 \times 10$ | 1000 |

The last row connects to place value: each place in a whole number is worth ten times the one to its right, so the places are worth $10^1, 10^2, 10^3,\dots$

> **Common slip:** $2^4$ means four copies of 2 multiplied, which is 16. It does **not** mean $2 \times 4 = 8$.

**Negative bases.** Apply the sign rules one multiplication at a time:

| Power | Built up step by step | Value |
| --- | --- | --- |
| $(-2)^1$ | $-2$ | $-2$ |
| $(-2)^2$ | $(-2)(-2)$, same signs | $4$ |
| $(-2)^3$ | $4 \times (-2)$, different signs | $-8$ |
| $(-2)^4$ | $-8 \times (-2)$, different signs | $16$ |

Each extra copy of $-2$ flips the sign, so the sign alternates. That pattern comes straight from the sign rules.

#### Idea 2: Precedence, with a reason

**Precedence** means which operation goes first. Here is the reasoning behind the ranking, with one honest caveat: the exact ranking is an agreed **convention**. It was chosen to match what the shorthand symbols mean.

- Multiplication is shorthand for repeated addition: $3 \times 4$ means $4+4+4$. So in $2 + 3 \times 4$, the $3 \times 4$ is one package worth 12, and the calculation is really $2 + 12 = 14$.
- A power is shorthand for repeated multiplication, so it is an even tighter package. In $2 \times 3^2$, the $3^2$ is one package worth 9, so the result is $2 \times 9 = 18$.

```mermaid
flowchart TD
  S["Scan the whole calculation"] --> G["Level 1: grouping symbols, innermost first"]
  G --> P["Level 2: powers"]
  P --> M["Level 3: multiplication and division, left to right"]
  M --> A["Level 4: addition and subtraction, left to right"]
  A --> R["One number remains"]
```

**Why "left to right" within a level:**

- *Multiplication and division tie.* Division undoes multiplication, and $\div 3$ means the same as multiplying by the reciprocal $\tfrac{1}{3}$. So $12 \div 3 \times 2$ is $12 \times \tfrac{1}{3} \times 2 = 8$, and the $\div 3$ attaches to the 12 in front of it. Some mnemonics list "M" before "D" and suggest multiplication always goes first. That is the misconception to avoid.
- *Addition and subtraction tie.* Subtraction is adding the opposite, so $10 - 4 + 3$ is $10 + (-4) + 3 = 9$. The minus sign belongs with the 4 that follows it, and you must not add $4 + 3$ first.

#### Idea 3: Grouping symbols and the fraction bar

A **grouping symbol** says "finish everything in here first, then treat the result as one number." The main ones:

| Symbol | Example | Evaluates as |
| --- | --- | --- |
| Parentheses $( \ )$, brackets $[ \ ]$ | $(8 - 5)$ | $3$ |
| Absolute value bars $\lvert \ \rvert$ | $\lvert 3 - 7 \rvert$ | inside is $-4$, whose distance from zero is $4$ |
| **Fraction bar** | $\dfrac{6+4}{2+3}$ | top is $10$, bottom is $5$, then $10 \div 5 = 2$ |

The fraction bar is division, and it also groups: the whole top and the whole bottom are each evaluated completely before the division happens. When groups are nested, work from the **innermost** outward.

Now the sign trap. The minus in $-3^2$ is the "opposite of" operation, and the power ranks above it. Parentheses change what the exponent can see.

```mermaid
flowchart LR
  A1["−3²"] --> A2["Power first: the exponent sees only 3, so 3² = 9"]
  A2 --> A3["Then take the opposite: −9"]
  B1["(−3)²"] --> B2["Group first: the number is −3"]
  B2 --> B3["Exponent sees −3: (−3)(−3) = 9"]
```

#### Worked Example 1: all four levels

Evaluate $20 - 3 \times 2^2 + (8 - 5)$.

| Step | Work | Why this step now |
| --- | --- | --- |
| 1 | $(8 - 5) = 3$, giving $20 - 3 \times 2^2 + 3$ | Grouping is level 1. |
| 2 | $2^2 = 4$, giving $20 - 3 \times 4 + 3$ | Powers are level 2. The 2 is squared, not the 3. |
| 3 | $3 \times 4 = 12$, giving $20 - 12 + 3$ | Multiplication is level 3. |
| 4 | $20 - 12 = 8$, then $8 + 3 = 11$ | Level 4, left to right. |

**Result: 11.**

#### Worked Example 2: the fraction bar

Evaluate $\dfrac{3^2 + 7}{10 - 2 \times 3}$.

1. **Top, on its own:** $3^2 = 9$, then $9 + 7 = 16$. The power comes before the addition.
2. **Bottom, on its own:** $2 \times 3 = 6$, then $10 - 6 = 4$. The multiplication comes before the subtraction.
3. **Divide the two results:** $16 \div 4 = 4$. The division happens last because the bar groups everything above and below it.

**Result: 4.**

**Check on the bar's power:** if you wrote this on one line as $3^2 + 7 \div 10 - 2 \times 3$, the rules would give $9 + 0.7 - 6 = 3.7$. A single line needs parentheses to say the same thing: $(3^2 + 7) \div (10 - 2 \times 3)$.

---

### Faded Example

> [!question] Faded Example A: nested grouping  
> Evaluate $5 + 2 \times [\,(9 - 6)^2 - 4\,]$. Fill in each blank.
>
> 1. Innermost group: $(9 - 6) = \_\_\_$, so the calculation becomes $5 + 2 \times [\,\_\_\_^2 - 4\,]$.
> 2. Power inside the brackets: $\_\_\_^2 = \_\_\_$.
> 3. Finish the brackets: $\_\_\_ - 4 = \_\_\_$.
> 4. Now $5 + 2 \times ___$. Which operation goes first, and what is the final value?

> [!check]- Answer & Why
>
> 1. $(9-6) = 3$, giving $5 + 2 \times [\,3^2 - 4\,]$. Nested groups go innermost first.
> 2. $3^2 = 9$. The power sits inside the brackets and ranks above the subtraction there.
> 3. $9 - 4 = 5$. The brackets are now finished and count as the single number 5.
> 4. $2 \times 5 = 10$ goes first, because multiplication ranks above addition. Then $5 + 10 = \mathbf{15}$.

> [!question] Faded Example B: both traps at once  
> Evaluate $-4^2 + 18 \div 3 \times 2$. This time you decide the steps.
>
> - What happens to the 4 first, and what happens to the minus sign afterward?
> - In what order do $18 \div 3 \times 2$ go?
> - What is the final sum?

> [!check]- Answer & Why
>
> - $4^2 = 16$ first, because the power sees only the 4. Then the opposite gives $-16$.
> - $18 \div 3 = 6$, then $6 \times 2 = 12$. Division and multiplication tie, so you go left to right.
> - $-16 + 12 = \mathbf{-4}$. Starting at $-16$ on the number line and moving 12 to the right lands at $-4$.

---

### Boundary Conditions & Failure Modes

| Trap | Wrong move | Right move | Why |
| --- | --- | --- | --- |
| Sign and power | $-3^2 = 9$ | $-3^2 = -9$ | The exponent attaches to the 3 only. |
| Power reach | $2 \times 3^2 = 36$ | $2 \times 9 = 18$ | The exponent acts on the number directly beside it, not on a product. |
| Tie at level 3 | "multiply before divide" | go left to right | Multiplication and division are the same rank. |
| Tie at level 4 | $10 - 4 + 3 = 10 - 7$ | $6 + 3 = 9$ | The minus belongs to the 4 that follows it. |
| One-line fractions | $8 \div 2 + 2$ typed for $\tfrac{8}{2+2}$ | $8 \div (2 + 2)$ | The bar groups, and a one-line version needs parentheses. |

**Where the procedure stops:**

- **Division by zero.** If a group in a denominator evaluates to 0, as in $\dfrac{5}{3 - 3}$, the whole calculation is undefined. Stop and report that.
- **Levels with nothing in them.** If a calculation has only addition and subtraction, just go left to right. Skip any level that is absent.
- **Ambiguous notation.** Some written forms, such as a number directly beside a parenthesis in a longer line, are read differently by different sources. In your own work, add explicit symbols so the meaning is unmistakable. [Inference: this is why most textbooks avoid such forms.]
- **Powers outside scope.** This unit uses only whole-number exponents 1 or larger. Zero, negative, and fractional exponents have not been introduced, so do not guess at them.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Evaluate, showing each step:
>
> $$
> \frac{(-2)^3 + 4 \times 5}{3^2 - 7}
> $$

> [!check]- Answer & Why
>
> - **Top:** $(-2)^3 = (-2)(-2)(-2) = -8$. The parentheses put the whole $-2$ under the exponent, and the sign alternates with each copy. Then $4 \times 5 = 20$, and $-8 + 20 = 12$.
> - **Bottom:** $3^2 = 9$, then $9 - 7 = 2$.
> - **Divide:** $12 \div 2 = \mathbf{6}$.
>
> If you got a different value, check whether you wrote $(-2)^3$ as $-8$ (right) or $-6$ (copies added instead of multiplied).

> [!question] Transfer: new situations  
> **(a)** Evaluate $10 - 2 \times \lvert 3 - 5 \rvert^2$. (Absolute value bars are a grouping symbol, and the power sits outside them.)  
> **(b)** Insert one pair of parentheses into $2 + 3 \times 4 - 1$ so that it equals 19.  
> **(c)** A student claims $-5^2 = 25$ "because a negative times a negative is positive." Find the flaw in that claim.

> [!check]- Answer & Why  
> **(a)** The bars come first: $3 - 5 = -2$, and $\lvert -2 \rvert = 2$ because absolute value is distance from zero. The power is next: $2^2 = 4$. Then $2 \times 4 = 8$, and $10 - 8 = \mathbf{2}$.  
> **(b)** $(2 + 3) \times 4 - 1 = 5 \times 4 - 1 = 20 - 1 = \mathbf{19}$. Parentheses force the addition to go first. Without them the value is 13.  
> **(c)** The sign rule needs two negative numbers being multiplied. In $-5^2$ only the 5 is squared, so there is just $5 \times 5 = 25$ with no negative inside the power. The minus is applied afterward, giving $\mathbf{-25}$. The student would be right for $(-5)^2$.

---

### Retention Anchors

**Decision triggers (scan for these first):**

- Any bracket, parenthesis, absolute value bar, or fraction bar means finish that group before anything outside it.
- A raised number means repeat the base that many times, attached to the thing directly beside it.
- Same-level operations mean go left to right.

**Invariants (always true):**

- The levels run grouping, then powers, then $\times$ and $\div$, then $+$ and $-$.
- $\times$ and $\div$ tie, and $+$ and $-$ tie.
- A fraction bar is both division and grouping.

**Error traps:**

- $-3^2$ is $-9$, but $(-3)^2$ is $9$.
- $2^4$ is 16, not 8.
- "Multiplication before division" is a false shortcut.
- On a one-line fraction, forgetting parentheses changes the answer.

**Looking ahead:** the next unit lets a letter hold the place of a number. Every ordering rule you just practiced will apply there unchanged.
