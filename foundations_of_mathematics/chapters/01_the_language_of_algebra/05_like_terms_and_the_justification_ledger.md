## Like Terms and the Justification Ledger

### Advance Organizer

**Goal.** Take a long sum such as $5x + 4 - 2x + 3x - 9$ and rewrite it as a shorter one. **Simplify** here means rewriting so the expression gives the same number for any value of $x$, but with fewer parts. Every rewrite gets a written **reason** beside it. Each reason names a property you already know. You finish by testing the result with a number.

**What you already have.** The distributive property says $a(b + c)$ has the same value as $ab + ac$. In the area picture, one rectangle splits into two side-by-side rectangles. This unit runs that picture in reverse: two rectangles that share a side are pushed back into one.

**Two new terms.**

- **Coefficient:** the number multiplied onto the variable in a term. In $5x$ the coefficient is $5$. A lone $x$ has coefficient $1$, because $1 \cdot x$ is $x$ (the multiplicative identity). A term like $-x$ has coefficient $-1$.
- **Like terms:** terms whose variable parts are exactly the same, such as $5x$ and $3x$. A plain number such as $4$ or $-9$ is also called a **constant term**, and constants are like terms with each other.

**When this applies.** Use this procedure when an expression has several added terms, some of which share the same variable part.

**Notation note.** To avoid mixing up two kinds of "equals," the ledger below uses a table. Each line is the line above rewritten so that it gives the same number.

> [!question] Entry Prediction  
> A classmate looks at $3x + 2$ and writes $5x$, because "3 plus 2 is 5." Pick $x = 2$ and work out both $3x + 2$ and $5x$ using parentheses, for example $3(2) + 2$. Do they agree? What does that tell you about the classmate's rewrite?

> [!check]- Answer & Why  
> $3(2) + 2 = 8$, but $5(2) = 10$. They disagree, so the rewrite changed the value and is wrong.
>
> The reason: $3x$ means three copies of the unknown number, and $2$ means two ones. Three copies of something plus two ones is not five copies of that something. This also explains why $x = 1$ would have hidden the mistake. At $x = 1$ both give $5$, which is a lucky match. Spot-checks should use numbers like $2$ or $3$, not $0$ or $1$.

### Conceptual Why + Worked Example

#### Why like terms combine (concrete, then picture, then rule)

**Concrete.** Each box holds $x$ pencils, and $x$ is an unspecified number. Three boxes and five more boxes make $8$ boxes, which is $8x$ pencils. But three boxes plus $2$ loose pencils cannot be called "5 of anything," because the boxes and the loose pencils are different sizes of thing.

**Picture.** Draw each term as a rectangle of height $x$. The width is the coefficient.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 170" role="img" aria-labelledby="t1 d1">  
 <title id="t1">(svg_diagram) 3x + 5x as two rectangles joined into one rectangle of width 3 + 5</title>  
 <desc id="d1">Two rectangles of equal height x sit side by side. The left has width 3 and area 3x. The right has width 5 and area 5x. Together they form one rectangle of width 3 plus 5, with area (3 + 5)x, which is 8x.</desc>  
 <rect x="40" y="50" width="120" height="60" fill="none" stroke="currentColor" stroke-width="2" />  
 <rect x="160" y="50" width="200" height="60" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="100" y="85" text-anchor="middle" fill="currentColor" font-size="16">3x</text>  
 <text x="260" y="85" text-anchor="middle" fill="currentColor" font-size="16">5x</text>  
 <text x="100" y="42" text-anchor="middle" fill="currentColor" font-size="14">width 3</text>  
 <text x="260" y="42" text-anchor="middle" fill="currentColor" font-size="14">width 5</text>  
 <text x="26" y="85" text-anchor="end" fill="currentColor" font-size="16">x</text>  
 <line x1="40" y1="125" x2="360" y2="125" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="120" x2="40" y2="130" stroke="currentColor" stroke-width="1.5" />  
 <line x1="360" y1="120" x2="360" y2="130" stroke="currentColor" stroke-width="1.5" />  
 <text x="200" y="148" text-anchor="middle" fill="currentColor" font-size="14">one rectangle: width (3 + 5), height x, area 8x</text>  
</svg>

The shared height $x$ is what lets the two pieces merge into one rectangle. Pieces with different heights, like $x$ and $y$, cannot merge this way.

**Rule.** The picture is the distributive property read backward, which is **factoring out a common factor**:

$$
3x + 5x \;\text{has the same value as}\; (3 + 5)x \;\text{, which is}\; 8x.
$$

So combining like terms means adding the coefficients and keeping the shared variable part.

> [!note] Why we pick a plan first  
> Several steps are needed, so here is the order. Do the sign handling and expanding first, then the grouping.

```mermaid
flowchart TD
  A[Start: a sum of terms] --> B[Rewrite each subtraction as adding the opposite]
  B --> C[Expand any parentheses by distribution]
  C --> D[Group terms with the same variable part]
  D --> E[Add each group's coefficients and keep the variable part]
  E --> F[Spot-check with a number that is not 0 or 1]
```

#### Worked example

Simplify $5x + 4 - 2x + 3x - 9$.

| Line | Expression | Reason written beside it |
| --- | --- | --- |
| 1 | $5x + 4 - 2x + 3x - 9$ | Given. |
| 2 | $5x + 4 + (-2x) + 3x + (-9)$ | Subtraction is adding the opposite. This attaches each minus sign to its own term, so the sign travels with the term when we move it. |
| 3 | $5x + (-2x) + 3x + 4 + (-9)$ | Commutative and associative properties: added terms can be reordered and regrouped. This puts the $x$-terms together and the constants together. |
| 4 | $\big(5 + (-2) + 3\big)x + \big(4 + (-9)\big)$ | Distribution run backward: $x$ is a common factor of the three $x$-terms. The constants have no $x$ to pull out, so they stay as a group. |
| 5 | $6x + (-5)$ | Signed arithmetic: $5 - 2 + 3 = 6$ and $4 + (-9) = -5$. |
| 6 | $6x - 5$ | Adding the opposite is written as subtraction. |

**Spot-check with $x = 2$.** The original gives $5(2) + 4 - 2(2) + 3(2) - 9 = 10 + 4 - 4 + 6 - 9 = 7$. The result gives $6(2) - 5 = 7$. They match. Agreement does not prove the work correct, but a mismatch would prove there is an error.

### Faded Example

Simplify $7a + 2 - 3a - 8 + a$. Lines 1 and 2 are done for you. Fill in the rest, including the reasons.

| Line | Expression | Reason |
| --- | --- | --- |
| 1 | $7a + 2 - 3a - 8 + a$ | Given. |
| 2 | $7a + 2 + (-3a) + (-8) + a$ | Subtraction is adding the opposite. |
| 3 | ? | ? (Hint: group the $a$-terms, and remember the lone $a$.) |
| 4 | ? | ? |
| 5 | ? | ? |

> [!question] Your turn  
> Complete lines 3 to 5, with a reason beside each. Then spot-check with $a = 3$.

> [!check]- Answer & Why
>
| Line | Expression | Reason |
| --- | --- | --- |
| 3 | $7a + (-3a) + a + 2 + (-8)$ | Commutative and associative properties: bring like terms together. |
| 4 | $\big(7 + (-3) + 1\big)a + \big(2 + (-8)\big)$ | Distribution backward. The lone $a$ is $1 \cdot a$ (multiplicative identity), so its coefficient is $1$. |
| 5 | $5a - 6$ | Signed arithmetic: $7 - 3 + 1 = 5$ and $2 - 8 = -6$. |
>
> **Spot-check, $a = 3$.** Original: $7(3) + 2 - 3(3) - 8 + 3 = 21 + 2 - 9 - 8 + 3 = 9$. Result: $5(3) - 6 = 9$. They match.
>
> **Why the hint matters.** Forgetting the "invisible 1" gives $6a$ instead of $7a - 3a + a = 5a$, a classic slip. The ledger catches it, because line 4 forces you to write the coefficient of every $a$.

### Boundary Conditions & Failure Modes

The procedure applies only when the terms share exactly the same variable part.

| Situation | Why the rule stops | What to do |
| --- | --- | --- |
| $3x + 2y$ | $x$ and $y$ are different unknowns, so there is no common height to pull out. | Leave it as it is. |
| $4x^2 + 3x$ | $x^2$ is $x \cdot x$ (a power is repeated multiplication), so the pieces differ in kind. | Leave it as it is. |
| $3x + 2$ | One term has the variable and one is a plain number. | Leave it as it is. |
| $3x \cdot 2x$ | This is a product of factors, not a sum of terms, so it has nothing to do with coefficients being added. | Regroup the factors: $(3 \cdot 2)(x \cdot x) = 6x^2$. |
| $2(x + 3) + 4x$ | Parentheses hide the terms. | Expand first (distribution), then combine: $2x + 6 + 4x$, which gives $6x + 6$. |
| $5x - (2x + 1)$ | The minus sign applies to the whole group. | Add the opposite of each part: $5x + (-2x) + (-1)$, which gives $3x - 1$. |

Notice the table's first lesson: what looks like a sum is sometimes a product, and the last operation names the expression. $3x \cdot 2x$ is a product, so combining coefficients by adding is the wrong move.

> [!question] Second misconception  
> A student claims $x + x$ simplifies to $x^2$. Test $x = 3$. What do you find? Why is $x = 2$ a poor test number here? Then use the ledger idea to say what $x + x$ actually becomes.

> [!check]- Answer & Why  
> At $x = 3$: $x + x = 3 + 3 = 6$, but $x^2 = 3 \cdot 3 = 9$. They disagree, so $x + x = x^2$ is wrong.
>
> At $x = 2$ both give $4$, a coincidence, just as $x = 1$ hid the earlier mistake. A single agreeing number never proves a rewrite. A single disagreeing number does reject it.
>
> The correct rewrite: $x + x$ is $1x + 1x$, and distribution backward gives $(1 + 1)x = 2x$. The $x^2$ idea mixes up adding with multiplying. $x \cdot x$ is $x^2$, but $x + x$ is only two copies of $x$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> Work on a blank page, with a reason beside every line and a spot-check at the end.
>
> **A. Unassisted.** Simplify $3(2m - 1) + 4 - m + 5m$.
>
> **B. Transfer.** Simplify $4(x + 2) - 3x + 5 - x$. Then spot-check with two different numbers. Something unusual happens in the answer. Explain it using the ledger.

> [!check]- Answer & Why  
> **A.** Expand first, using distribution: $3(2m - 1)$ becomes $6m + (-3)$. Then:
>
| Line | Expression | Reason |
| --- | --- | --- |
| 1 | $3(2m - 1) + 4 - m + 5m$ | Given. |
| 2 | $6m + (-3) + 4 + (-m) + 5m$ | Distribution (expanding), and subtraction as adding the opposite. |
| 3 | $6m + (-m) + 5m + (-3) + 4$ | Commutative and associative properties. |
| 4 | $\big(6 + (-1) + 5\big)m + \big(-3 + 4\big)$ | Distribution backward. The term $-m$ has coefficient $-1$. |
| 5 | $10m + 1$ | Signed arithmetic. |
>
> Spot-check $m = 2$: the original gives $3(3) + 4 - 2 + 10 = 21$, and $10(2) + 1 = 21$. They match.
>
> **B.** Expanding gives $4x + 8$. Then the $x$-terms are $4x + (-3x) + (-x)$, with coefficients $4 - 3 - 1 = 0$. The constants are $8 + 5 = 13$. So the result is $0x + 13$. Since $0 \cdot x$ is $0$ (anything times zero is zero), the result is just $13$.
>
> Spot-checks: at $x = 2$, $4(4) - 6 + 5 - 2 = 13$. At $x = 5$, $4(7) - 15 + 5 - 5 = 13$. Both give $13$.
>
> **The unusual thing:** the variable disappeared. A coefficient total of $0$ is allowed. It means the expression gives the same number no matter what $x$ is, and the checks agree with that.

### Retention Anchors

**Decision triggers**

- Several added parts and some share a variable part: use this procedure.
- Parentheses present: expand first.
- A minus sign: convert it to adding the opposite so the sign stays attached to its term.
- Any rewrite step: write the reason beside it before moving on.

**Invariants**

- Every line must give the same number as the line above, whatever number is put in the variable.
- Only the coefficient changes when like terms combine. The variable part stays the same.
- Coefficients carry their signs, and a lone $x$ has coefficient $1$.

**Error traps**

- $3x + 2$ is not $5x$. Different kinds of term do not merge.
- $x + x$ is $2x$, not $x^2$. Adding two copies is not multiplying.
- Testing with $0$ or $1$ can hide mistakes. Use $2$ or $3$.
- A matching check is only a sanity check. A mismatch always means an error.

**Looking ahead.** The reason you wrote beside each line is the habit the next chapter builds on. There we ask exactly what makes a step trustworthy, so that a long chain of steps can be defended from start to finish.
