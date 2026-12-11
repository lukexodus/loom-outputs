## Multiplying Polynomials

### Advance Organizer

**Goal.** Multiply any two polynomials, and use two shortcuts that come out of that skill: the square of a binomial, $(a+b)^2$, and the difference of squares, $(a-b)(a+b)$. A **binomial** is a polynomial with exactly two terms, such as $x+3$.

**What you need (one-line refresher).** From the last unit: a polynomial is a sum of terms, each a coefficient times a power of the variable, and only like terms (same variable, same power) can be combined by adding coefficients.

**When this applies.** Any time two sums sit side by side with no operation written between them, as in $(x+2)(x+5)$, and you want one expanded polynomial.

**Defaults stated.** "Recognizing both directions" here means spotting each pattern whichever order or sign it arrives in, for example $(x-6)(x+6)$ and $(x+6)(x-6)$ both count. Running a pattern backward, starting from the expanded form, is left for later units. This unit only goes from product to expanded form.

---

> [!question] Entry Prediction  
> A student writes $(x+3)^2 = x^2 + 9$. Without expanding anything, test this claim by substituting $x = 1$ into both sides. What do you find, and what does it tell you about the claim?

> [!check]- Answer & Why  
> The left side is $(1+3)^2 = 4^2 = 16$. The right side is $1^2 + 9 = 10$. Since $16 \neq 10$, the claim is false. One substitution that fails is a **counterexample**, and one counterexample is enough to kill a "for all $x$" claim. The student squared each piece separately, but "squared" means the *whole* sum multiplied by itself. The missing $6$ in $16 = 10 + 6$ is the $6x$ at $x=1$. The rest of this unit explains where that $6x$ comes from.

---

### Conceptual Why + Worked Example

#### Why every term meets every term

You already know distribution: $p(c+d) = pc + pd$. The letter $p$ stands for *any* expression, including a sum. Let $p = (a+b)$, and distribute it over $(c+d)$:

| Line | Work | Reason |
| --- | --- | --- |
| 1 | $(a+b)(c+d)$ | start |
| 2 | $(a+b)c + (a+b)d$ | distribute the chunk $(a+b)$ over $(c+d)$ |
| 3 | $ac + bc + ad + bd$ | distribute $c$, and then $d$, over $(a+b)$ |

```mermaid
flowchart TD
  P["(a + b)(c + d)"] -->|"split the second factor"| L["(a + b)·c"]
  P -->|"split the second factor"| R["(a + b)·d"]
  L -->|"distribute c"| L2["a·c + b·c"]
  R -->|"distribute d"| R2["a·d + b·d"]
```

Each term of the first factor ends up multiplied by each term of the second. A factor with $m$ terms times a factor with $n$ terms gives $m \times n$ separate products *before* you combine like terms. This is **term-by-term distribution**.

#### Worked Example 1: two binomials

Expand $(x+2)(x+5)$. Count first: $2 \times 2 = 4$ products.

| Product | Value | Reason |
| --- | --- | --- |
| $x \cdot x$ | $x^2$ | counting factors: one $x$ times one $x$ is two $x$'s (exponent laws, ch06) |
| $x \cdot 5$ | $5x$ | commutative property |
| $2 \cdot x$ | $2x$ | commutative property |
| $2 \cdot 5$ | $10$ | whole-number arithmetic |

Sum the products: $x^2 + 5x + 2x + 10$. The two middle terms are like terms, so $5x + 2x = 7x$. The result is $x^2 + 7x + 10$.

**Check by substitution** at $x=1$: left $= 3 \cdot 6 = 18$, right $= 1 + 7 + 10 = 18$. ✓

#### Worked Example 2: a binomial times a trinomial

A **trinomial** has three terms. Expand $(2x-3)(x^2+4x-1)$. Count first: $2 \times 3 = 6$ products.

Subtraction is adding the opposite, so rewrite the factors as sums: $(2x + (-3))(x^2 + 4x + (-1))$. Now every term carries its own sign, and the sign rules handle the rest.

| Product | Value |
| --- | --- |
| $2x \cdot x^2$ | $2x^3$ |
| $2x \cdot 4x$ | $8x^2$ |
| $2x \cdot (-1)$ | $-2x$ |
| $(-3)\cdot x^2$ | $-3x^2$ |
| $(-3)\cdot 4x$ | $-12x$ |
| $(-3)\cdot(-1)$ | $+3$ |

Collect like terms by power:

- $x^3$: only $2x^3$.
- $x^2$: $8x^2 - 3x^2 = 5x^2$.
- $x$: $-2x - 12x = -14x$.
- constant: $3$.

Result: $2x^3 + 5x^2 - 14x + 3$.

**Check at $x=1$:** left $= (2-3)(1+4-1) = (-1)(4) = -4$. Right $= 2+5-14+3 = -4$. ✓

---

#### Square of a binomial

"Squared" means multiplied by itself, so use term-by-term distribution:

$$
(a+b)^2 = (a+b)(a+b) = a\cdot a + a\cdot b + b\cdot a + b\cdot b = a^2 + 2ab + b^2
$$

The two middle products, $ab$ and $ba$, are equal by the commutative property, so they combine into $2ab$. The middle term $2ab$ is what the student in the entry prediction left out.

The area picture shows the same thing. A square with side $a+b$ has area $(a+b)^2$, and cutting it along the split in each side gives four regions:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 280" width="280" role="img" aria-label="(svg_diagram) Square with side a plus b, split into a squared, two ab rectangles, and b squared">  
<title>(svg_diagram) Square with side a + b split into four regions</title>  
<rect x="30" y="30" width="150" height="150" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="180" y="30" width="70" height="150" fill="`#e0a030`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="30" y="180" width="150" height="70" fill="`#e0a030`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="180" y="180" width="70" height="70" fill="`#5aa469`" fill-opacity="0.35" stroke="currentColor" />  
<text x="105" y="110" text-anchor="middle" font-size="16" fill="currentColor">a²</text>  
<text x="215" y="110" text-anchor="middle" font-size="16" fill="currentColor">ab</text>  
<text x="105" y="220" text-anchor="middle" font-size="16" fill="currentColor">ab</text>  
<text x="215" y="220" text-anchor="middle" font-size="16" fill="currentColor">b²</text>  
<text x="105" y="22" text-anchor="middle" font-size="14" fill="currentColor">a</text>  
<text x="215" y="22" text-anchor="middle" font-size="14" fill="currentColor">b</text>  
<text x="14" y="110" text-anchor="middle" font-size="14" fill="currentColor">a</text>  
<text x="14" y="220" text-anchor="middle" font-size="14" fill="currentColor">b</text>  
</svg>

The regions are $a^2$, two copies of $ab$, and $b^2$. The student's answer $a^2 + b^2$ drops the two $ab$ rectangles.

For the subtraction version, write $a - b$ as $a + (-b)$ and use the same result with $b$ replaced by $-b$:

$$
(a-b)^2 = a^2 + 2a(-b) + (-b)^2 = a^2 - 2ab + b^2
$$

Squaring $-b$ gives $+b^2$ (negative times negative), so the last term is always positive. Only the middle term changes sign.

**Example.** $(3x-4)^2$ with $a = 3x$, $b = 4$:

- $a^2 = (3x)^2 = 9x^2$ (the exponent applies to the 3 *and* the $x$).
- $-2ab = -2(3x)(4) = -24x$.
- $b^2 = 16$.

Result: $9x^2 - 24x + 16$. **Check at $x=1$:** $(3-4)^2 = 1$ and $9-24+16 = 1$. ✓

#### Difference of squares

Multiply a difference by the matching sum:

$$
(a-b)(a+b) = a\cdot a + a\cdot b - b\cdot a - b\cdot b = a^2 + ab - ab - b^2 = a^2 - b^2
$$

The two middle terms $+ab$ and $-ab$ are opposites, and an opposite pair adds to zero (inverses), so they vanish. That leaves a square minus a square.

**Example.** $(5x-2)(5x+2)$ has $a = 5x$, $b = 2$, so the result is $25x^2 - 4$.

**Mental-math use.** $41 \times 39 = (40+1)(40-1) = 40^2 - 1^2 = 1600 - 1 = 1599$.

---

### Faded Example

> [!question] Fill in the blanks  
> **Part A.** Expand $(x-2)(x^2+3x+4)$, which gives $2 \times 3 = 6$ products.
>
> - Row for $x$: $x\cdot x^2 = x^3$, $\;x\cdot 3x = 3x^2$, $\;x \cdot 4 = \underline{\;\;\;}$
> - Row for $-2$: $(-2)\cdot x^2 = \underline{\;\;\;}$, $\;(-2)\cdot 3x = -6x$, $\;(-2)\cdot 4 = \underline{\;\;\;}$
> - Combine like terms: $\underline{\qquad\qquad\qquad\qquad}$
>
> **Part B.** Expand $(2x+5)^2$ using $a = 2x$ and $b = 5$: $a^2 = \underline{\;\;\;}$, $2ab = \underline{\;\;\;}$, $b^2 = \underline{\;\;\;}$.

> [!check]- Answer & Why  
> **Part A.** The blanks are $4x$, $-2x^2$, and $-8$.
>
> Combining: $x^3 + (3-2)x^2 + (4-6)x - 8 = x^3 + x^2 - 2x - 8$.
>
> The $-2$ is multiplied by every term of the trinomial, and each product carries the sign of the negative. Check at $x=1$: left $= (-1)(8) = -8$, right $= 1+1-2-8 = -8$ ✓.
>
> **Part B.** $a^2 = (2x)^2 = 4x^2$, $\;2ab = 2(2x)(5) = 20x$, $\;b^2 = 25$. The result is $4x^2 + 20x + 25$.
>
> The $2$ in $2x$ gets squared too, giving $4$ and not $2$. Check at $x=1$: $(2+5)^2 = 49$ and $4+20+25 = 49$ ✓.

---

### Boundary Conditions & Failure Modes

**1. $(a+b)^2 \neq a^2+b^2$.** The middle term $2ab$ is zero only when $a=0$ or $b=0$. Numerically, $(10+2)^2 = 144$, but $10^2 + 2^2 = 104$. The missing $40$ is the $2ab = 2\cdot10\cdot2$.

**2. FOIL covers only one case.** FOIL (First, Outer, Inner, Last) is a memory trick for the four products in *binomial times binomial*. It has no step for a third term. For $(2x-3)(x^2+4x-1)$ there are six products, and FOIL's four would miss two of them. The reliable rule is that every term of one factor multiplies every term of the other, with $m \times n$ products to account for.

**3. The shortcuts have exact shapes.**

- $(a+b)^2$ and $(a-b)^2$ need the *same* binomial multiplied by itself. $(x+3)(x+5)$ is not a square, and its middle term is $8x$, not $2\cdot3\cdot5x$.
- The difference-of-squares result needs the *same two pieces with opposite signs between them*. $(x-3)(x+5)$ does not qualify, because the middle terms $5x$ and $-3x$ do not cancel.
- The formula $a^2 + 2ab + b^2$ is for exponent 2 only. For $(a+b)^3$, expand term by term, using $(a+b)^2$ as one of the factors.

**4. Sign slips.** In $(a-b)^2$, the last term is $+b^2$, not $-b^2$. Writing $a-b$ as $a+(-b)$ before multiplying keeps this visible.

**5. Checks can be fooled.** A single substitution can pass by accident. For example, a wrong answer might agree with the right one at $x=1$ but not at $x=2$. Test two different values, and use $x = 0$ only as a quick extra, since it checks just the constant term.

**6. Sanity check on size.** The leading term of a product is the product of the leading terms, and the degree of the product is the sum of the degrees. $(2x-3)(x^2+\dots)$ must start with $2x^3$. If your answer's leading term is anything else, something went wrong.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Work these without looking back  
> **(a) Unassisted problem.** Expand $(3x-2)(x^2-5x+6)$ and verify it with two substitution values.
>
> **(b) Unassisted problem.** Expand $(5-2x)^2$.
>
> **(c) Transfer.** (i) Expand $(a-b)(a+b)(a^2+b^2)$. *Hint: multiply the first two factors first, then treat the result as a new difference of squares.* (ii) Compute $98^2$ using $(100-2)^2$, and say why $100^2 + 2^2$ would be wrong. (iii) Use the difference-of-squares pattern to compute $52 \times 48$.

> [!check]- Answer & Why  
> **(a)** There are $2\times3 = 6$ products: $3x^3,\; -15x^2,\; 18x,\; -2x^2,\; 10x,\; -12$.
>
> Combining like terms gives $3x^3 - 17x^2 + 28x - 12$.
>
> Check at $x=1$: left $= (1)(2) = 2$, right $= 3-17+28-12 = 2$ ✓. Check at $x=2$: left $= (4)(0) = 0$, right $= 24-68+56-12 = 0$ ✓. Two agreeing values give much stronger evidence than one.
>
> **(b)** Here $a = 5$, $b = 2x$. The result is $25 - 20x + 4x^2$, which can also be written $4x^2 - 20x + 25$. The middle term is negative because of the subtraction, and the last term is positive because $(−2x)^2 = 4x^2$. Check at $x=1$: $(5-2)^2 = 9$ and $25-20+4 = 9$ ✓.
>
> **(c)(i)** First, $(a-b)(a+b) = a^2 - b^2$. Then $(a^2-b^2)(a^2+b^2)$ is again a difference times the matching sum, now with $a^2$ in the role of the first piece and $b^2$ in the role of the second. Applying the pattern gives $(a^2)^2 - (b^2)^2 = a^4 - b^4$. The power of a power rule gives the exponents.
>
> **(c)(ii)** $(100-2)^2 = 100^2 - 2\cdot100\cdot2 + 2^2 = 10000 - 400 + 4 = 9604$. Using $100^2 + 2^2 = 10004$ would drop the middle term $-2ab = -400$, which is the same error as in the entry prediction.
>
> **(c)(iii)** $52 \times 48 = (50+2)(50-2) = 50^2 - 2^2 = 2500 - 4 = 2496$. The pattern works here because the factors sit the same distance on either side of $50$.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| Two sums multiplied | Count $m \times n$ products, write each with its sign, then combine like terms |
| A binomial raised to the power 2 | Write $a^2 \pm 2ab + b^2$, with the middle sign matching the sign inside |
| $(a-b)(a+b)$ in either order | The middle terms cancel, leaving $a^2 - b^2$ |
| Any expansion you want to trust | Substitute two different values into both sides |

**Invariants**

- Every term of one factor meets every term of the other. Nothing is skipped and nothing is paired off.
- Multiplying never changes what you started with, only how it is written, so both forms give the same number for every $x$.
- The leading term of the product is the product of the leading terms.

**Common error traps**

- $(a+b)^2 = a^2 + b^2$ is wrong because it loses $2ab$.
- Using FOIL on a trinomial is wrong because it misses products.
- Writing $(3x)^2 = 3x^2$ is wrong. The correct result is $9x^2$.
- Writing the last term of $(a-b)^2$ as $-b^2$ is wrong. It is $+b^2$.
- Applying difference of squares to $(a-b)(a+c)$ is wrong. It needs the same two pieces with opposite signs.
