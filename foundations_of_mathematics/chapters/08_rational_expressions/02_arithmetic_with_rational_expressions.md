## Arithmetic with Rational Expressions

### Advance Organizer

**Goal.** Multiply, divide, add, and subtract fractions that contain variables, including fractions stacked inside other fractions, and justify every line.

A **rational expression** is a fraction whose top (numerator) and bottom (denominator) are polynomials, such as $\frac{x+1}{x^2-4}$.

**What you bring:**

- **Simplifying rational expressions:** factor, record the excluded values (inputs that make a denominator zero), then cancel common *factors*, never terms.
- **Adding and subtracting fractions:** rewrite both over a shared unit (a common denominator), then combine the numerators.
- **Multiplying and dividing fractions:** multiply across, and divide by multiplying by the reciprocal.

**When this applies.** Use it when you have an *expression* to rewrite as a single simplified fraction. A variable stands for a number, so every rule for numeric fractions still holds wherever the expression is defined.

> [!question] Entry Prediction  
> A student writes $\frac1x+\frac1y=\frac{1}{x+y}$.  
> Predict whether this is true. Then test it with $x=2$ and $y=2$.

> [!check]- Answer & Why  
> It is false. The left side is $\frac12+\frac12=1$, but the right side is $\frac14$. One counterexample is enough to defeat a "for all" claim.
>
> The reason is that a denominator names the **size of the pieces**. Adding fractions counts pieces of one size. It does not add the names of the sizes.

### Conceptual Why + Worked Example

#### Part 1: Algebraic products and quotients

Start with numbers:

$$
\frac49\cdot\frac38=\frac{2\cdot2\cdot3}{3\cdot3\cdot2\cdot2\cdot2}=\frac{1}{6}
$$

Factoring first shows which factors form a quotient equal to 1. Polynomials work the same way:

| Operation | Rule | Must be nonzero |
| --- | --- | --- |
| Product | $\frac AB\cdot\frac CD=\frac{AC}{BD}$ | $B,\ D$ |
| Quotient | $\frac AB\div\frac CD=\frac AB\cdot\frac DC$ | $B,\ D,\ C$ |

$C$ appears in the last row because if $C=0$, the divisor $\frac CD$ is zero, and division by zero is undefined.

**Worked Example 1 (product):** $\displaystyle\frac{x^2-9}{x^2+4x}\cdot\frac{x+4}{x-3}$

| Line | Why |
| --- | --- |
| $\frac{(x-3)(x+3)}{x(x+4)}\cdot\frac{x+4}{x-3}$ | Factor to expose common factors |
| $x\ne0,\,-4,\,3$ | Record zeros of denominators before anything disappears |
| $\frac{(x+3)\,(x-3)(x+4)}{x\,(x-3)(x+4)}$ | Multiply across and regroup |
| $\frac{x+3}{x}$ | $\frac{(x-3)(x+4)}{(x-3)(x+4)}=1$ |

**Worked Example 2 (quotient):** $\displaystyle\frac{x^2-4}{x^2+6x+9}\div\frac{x-2}{x+3}$

| Line | Why |
| --- | --- |
| $\frac{(x-2)(x+2)}{(x+3)^2}\div\frac{x-2}{x+3}$ | Factor |
| $x\ne-3,\,2$ | $-3$ breaks a denominator; $2$ makes the divisor zero |
| $\frac{(x-2)(x+2)}{(x+3)^2}\cdot\frac{x+3}{x-2}$ | Division is multiplication by the reciprocal |
| $\frac{x+2}{x+3},\quad x\ne-3,\,2$ | Cancel one $(x-2)$ and one $(x+3)$ |

The answer can be calculated at $x=2$, but the original cannot. The restriction stays with the answer.

#### Part 2: Polynomial common denominators

Addition needs pieces of one size. The picture shows this with $x=2$ and $y=3$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 190" width="100%" role="img" aria-label="Area model of one half plus one third (svg_diagram)">  
<title>Area model of 1/2 + 1/3 (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="190" fill="`#ffffff`" />  
<text x="280" y="24" text-anchor="middle" font-size="15" fill="`#111111`">One whole cut into 2 × 3 = 6 equal cells (svg_diagram)</text>  
<rect x="40" y="45" width="120" height="40" fill="`#7db3e8`" />  
<rect x="220" y="45" width="40" height="80" fill="`#f4b860`" />  
<rect x="400" y="45" width="120" height="40" fill="`#7db3e8`" />  
<rect x="400" y="85" width="80" height="40" fill="`#f4b860`" />  
<path d="M40 45h120v80H40z M80 45v80 M120 45v80 M40 85h120" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<path d="M220 45h120v80H220z M260 45v80 M300 45v80 M220 85h120" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<path d="M400 45h120v80H400z M440 45v80 M480 45v80 M400 85h120" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<text x="190" y="92" text-anchor="middle" font-size="24" fill="`#111111`">+</text>  
<text x="370" y="92" text-anchor="middle" font-size="24" fill="`#111111`">=</text>  
<text x="100" y="148" text-anchor="middle" font-size="14" fill="`#111111`">1/2 = 3/6</text>  
<text x="280" y="148" text-anchor="middle" font-size="14" fill="`#111111`">1/3 = 2/6</text>  
<text x="460" y="148" text-anchor="middle" font-size="14" fill="`#111111`">5/6</text>  
<text x="280" y="176" text-anchor="middle" font-size="13" fill="`#111111`">1/(2+3) = 1/5 is smaller than 1/2 alone, so it cannot be the sum</text>  
</svg>

The same steps with letters, where $x\ne0$ and $y\ne0$:

$$
\frac1x+\frac1y=\frac1x\cdot\frac yy+\frac1y\cdot\frac xx=\frac{y}{xy}+\frac{x}{xy}=\frac{x+y}{xy}
$$

Each multiplier ($\frac yy$ or $\frac xx$) equals 1, so the value is unchanged and only the piece size changes.

#### Building the least common denominator (LCD)

Factor every denominator. Then take each different factor the **greatest number of times it appears in any one denominator**.

| Denominators | LCD | Reason |
| --- | --- | --- |
| $6,\ 4$ | $2^2\cdot3$ | Highest power of each prime |
| $x^2,\ x(x+1)$ | $x^2(x+1)$ | $x$ is needed twice |
| $(x-2)^2,\ x-2$ | $(x-2)^2$ | Already contains $x-2$ |
| $x+1,\ x-1$ | $(x+1)(x-1)$ | No shared factor |

**Worked Example 3:** $\displaystyle\frac{2x}{x^2-1}-\frac{1}{x-1}$

| Line | Why |
| --- | --- |
| $\frac{2x}{(x-1)(x+1)}-\frac{1}{x-1},\quad x\ne1,-1$ | Factor and record exclusions |
| $\frac{2x}{(x-1)(x+1)}-\frac{1(x+1)}{(x-1)(x+1)}$ | Supply the missing factor by multiplying by $\frac{x+1}{x+1}$ |
| $\frac{2x-(x+1)}{(x-1)(x+1)}$ | Subtract the **whole** second numerator |
| $\frac{x-1}{(x-1)(x+1)}$ | Distribute the negative and combine like terms |
| $\frac{1}{x+1},\quad x\ne1,-1$ | Cancel the factor $x-1$; a factor of 1 remains on top |

#### Part 3: Complex fractions

A **complex fraction** has a fraction inside its numerator, its denominator, or both. The longest bar is a grouping symbol meaning (everything above) ÷ (everything below).

So the plan is:

1. Make the top a single fraction.
2. Make the bottom a single fraction.
3. Divide, using the reciprocal.

**Worked Example 4:** $\displaystyle\frac{\frac1x-\frac13}{x-3}$

| Line | Why |
| --- | --- |
| $x\ne0,\,3$ | $x$ is an inner denominator; $x-3$ is the main denominator |
| Top: $\frac{3}{3x}-\frac{x}{3x}=\frac{3-x}{3x}$ | Combine over the LCD $3x$ |
| $\frac{3-x}{3x}\cdot\frac{1}{x-3}$ | Dividing by $x-3$ is multiplying by its reciprocal |
| $\frac{-(x-3)}{3x(x-3)}$ | $3-x$ is the opposite of $x-3$ |
| $-\frac{1}{3x},\quad x\ne0,\,3$ | Cancel the common factor |

This expression is a rate: the change in $\frac1x$ from input $3$ to input $x$, per unit of input. Calculus uses this shape often.

**Check one value.** At $x=1$, the original is $\frac{2/3}{-2}=-\frac13$, and the answer is also $-\frac13$. A check like this can catch errors, but it does not prove the two forms agree everywhere. The justified lines do that.

### Faded Example

Fill in each step before opening its answer.

**A.** $\displaystyle\frac{1}{x+3}+\frac{6}{x^2-9}$

> [!question] Step A1  
> Factor the denominators. State the LCD and the excluded values.

> [!check]- Answer & Why  
> $x^2-9=(x-3)(x+3)$, so the LCD is $(x-3)(x+3)$ and $x\ne3,-3$. The second denominator already contains $x+3$, so it is not repeated.

> [!question] Step A2  
> Rewrite over the LCD, add, and simplify.

> [!check]- Answer & Why
>
> $$
> \frac{(x-3)+6}{(x-3)(x+3)}=\frac{x+3}{(x-3)(x+3)}=\frac{1}{x-3},\quad x\ne3,-3
> $$
>
> Only the first fraction needed the factor $x-3$. Cancelling became possible after the numerators were combined into the factor $x+3$.

**B.** $\displaystyle\frac{1+\frac1x}{1-\frac1{x^2}}$

> [!question] Step B1  
> Write the top and the bottom each as a single fraction.

> [!check]- Answer & Why  
> Top: $\frac{x+1}{x}$. Bottom: $\frac{x^2-1}{x^2}$. In each case, $1$ is rewritten as a fraction with the needed denominator.

> [!question] Step B2  
> Divide, simplify, and list **all** excluded values.

> [!check]- Answer & Why
>
> $$
> \frac{x+1}{x}\cdot\frac{x^2}{(x-1)(x+1)}=\frac{x}{x-1},\quad x\ne0,\,1,\,-1
> $$
>
> $x=0$ breaks the inner fractions. $x=\pm1$ makes the whole bottom zero.

### Boundary Conditions & Failure Modes

| Failure | Wrong move | Correct idea |
| --- | --- | --- |
| Adding denominators | $\frac1x+\frac1y=\frac{1}{x+y}$ | Build a shared unit: $\frac{x+y}{xy}$ |
| Cancelling terms | $\frac{x+3}{x}=3$ | $x$ is a term on top, not a factor of the whole numerator |
| Losing a sign | $2x-(x+1)=x+1$ | $2x-(x+1)=x-1$ |
| Flipping the wrong fraction | Taking the reciprocal of the dividend (first fraction) | Flip only the divisor (what you divide by) |
| Splitting a divisor | $\frac{1}{\frac1x+\frac1y}=x+y$ | Combine first: $\frac{xy}{x+y}$ |
| Dropping restrictions | Reading exclusions from the answer only | Check the original and every divisor |
| Removing a denominator | Multiplying the expression by its LCD alone | That changes its value; multiply only by forms of 1 |

**Where the procedure stops.** If a divisor is zero for *every* input, as in $\frac{1}{x}\div\frac{x-x}{5}$, the expression is never defined and there is nothing to simplify.

**A hidden restriction.** In $\frac{1}{\frac1x+\frac1y}=\frac{xy}{x+y}$, you need $x\ne0$, $y\ne0$, and $x+y\ne0$. The right side alone shows only the last one.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. Write a reason beside every line.

> [!question] Unassisted Problem  
> Simplify and state all excluded values:
>
> $$
> \left(\frac{x}{x-2}-\frac{4}{x^2-2x}\right)\div\frac{x+2}{x^2}
> $$

> [!check]- Answer & Why  
> **Exclusions:** $x\ne2,\,0$ (denominators) and $x\ne-2$ (the divisor would be zero).
>
> **Subtract inside the parentheses first,** using the LCD $x(x-2)$:
>
> $$
> \frac{x^2-4}{x(x-2)}=\frac{(x-2)(x+2)}{x(x-2)}=\frac{x+2}{x}
> $$
>
> **Divide** by multiplying by the reciprocal:
>
> $$
> \frac{x+2}{x}\cdot\frac{x^2}{x+2}=x,\quad x\ne0,\,2,\,-2
> $$
>
> The result looks like it accepts every number, but the original expression does not.

> [!question] Transfer: A Round Trip  
> You travel $d$ km at $u$ km/h, then return the same $d$ km at $v$ km/h, with $d,u,v>0$.  
> **Average speed** means total distance divided by total time.
>
> 1. Write the average speed and simplify it.
> 2. Evaluate it for $u=60$ and $v=40$. Explain why it is not $50$.

> [!check]- Answer & Why  
> Each leg takes distance ÷ speed, so the average speed is
>
> $$
> \frac{2d}{\frac du+\frac dv}=\frac{2d}{\frac{d(u+v)}{uv}}=2d\cdot\frac{uv}{d(u+v)}=\frac{2uv}{u+v}
> $$
>
> The factor $d$ cancels because $d>0$, so the trip length does not matter. The units are km/h.
>
> For $60$ and $40$: $\frac{4800}{100}=48$ km/h. You spend **more time** at the slower speed, so it pulls the average below $50$.

### Retention Anchors

**Decision triggers**

| You see | First move |
| --- | --- |
| $\times$ | Factor, record exclusions, cancel common factors |
| $\div$ | Record that the divisor is nonzero, then multiply by its reciprocal |
| $+$ or $-$ | Factor denominators and build the LCD |
| Stacked fractions | Make one fraction on top and one on the bottom, then divide |

**Invariants (what must stay true)**

- Every rewrite keeps the same value for every allowed input.
- Excluded values travel with the expression to the final line.
- Cancelling requires a factor of the **entire** numerator and the **entire** denominator.

**Error traps**

- $\frac1x+\frac1y$ is $\frac{x+y}{xy}$, **not** $\frac{1}{x+y}$.
- Put parentheses around any numerator you subtract.
- When unsure about a rule, test it with small allowed numbers.

**Next:** rational expressions will appear inside equations, where the excluded values you record will help decide which answers are allowed.
