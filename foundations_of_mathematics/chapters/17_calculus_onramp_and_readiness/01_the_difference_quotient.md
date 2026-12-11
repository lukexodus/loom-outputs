## The Difference Quotient

### Advance Organizer

**Goal.** Given a formula $f(x)$, you will turn the expression $\dfrac{f(x+h)-f(x)}{h}$ into a simplified form with no $h$ left in a denominator, for polynomial, reciprocal, and square-root functions, with no reference sheet.

**What you already own (one-line refreshers):**

- **Composing functions (ch11.it04):** $f(\text{anything})$ means "put that whole thing into every input slot of $f$."
- **Slope as rate of change (ch05.it03):** slope is rise over run, the output change per one unit of input.
- **Rational expressions (ch08.it02):** to add or subtract fractions, build a common denominator. Only *factors* cancel, never *terms*.
- **Simplifying radicals (ch06.it04):** $(\sqrt{a})^2=a$ when $a\ge 0$.
- **Multiplying polynomials (ch07.it02):** expand with distribution, for example $(x+h)^2=x^2+2xh+h^2$.

**When this procedure applies.** You have a function given by a formula and want its steady rate of change from a start input $x$ to a later input $x+h$, where $h$ is the step size.

**Default stated once:** throughout, $h$ is a nonzero number. Division by zero is undefined, so $h=0$ is not allowed in a quotient with $h$ underneath.

**Three new ideas this unit introduces:**

| Term | Meaning |
| --- | --- |
| **Average rate of change** | Output change divided by input change over a chosen stretch. |
| **Difference quotient** | The average rate of change from $x$ to $x+h$, with $x$ and $h$ kept as letters: $\dfrac{f(x+h)-f(x)}{h}$. "Difference" is the subtraction on top and "quotient" is the division. |
| **Conjugate multiplication** | Multiplying top and bottom by the *conjugate* (the same two terms with the sign between them flipped) so a difference of square roots becomes a difference of squares. |

---

> [!question] Entry Prediction  
> A student reasons: "$f(x+h)$ just means *add $h$*, so $f(x+h)=f(x)+h$." Take $f(x)=x^2$ with $x=3$ and $h=1$. Predict what goes wrong by computing both sides. Then say what the student's rule would make the difference quotient equal.

> [!check]- Answer & Why  
> The true value is $f(3+1)=f(4)=16$. The student's rule gives $f(3)+1=9+1=10$, so it fails. Under the student's rule, $f(x+h)-f(x)$ would always equal $h$, and the quotient would always be $\dfrac{h}{h}=1$. But the real change from 9 to 16 is 7, so the real rate is $\dfrac{7}{1}=7$.
>
> The reason is that $f(x+h)$ means the *input slot* is replaced by $x+h$, so the whole $x+h$ gets squared. It is not "the old output plus $h$."

---

### Conceptual Why + Worked Example

#### Concrete: numbers first

Let $f(x)=x^2$, the area of a square with side $x$. Grow the side from $3$ to $5$. The area goes from $9$ to $25$, a change of $16$ over an input change of $2$:

$$
\frac{25-9}{5-3}=8 \text{ area units per unit of side}.
$$

It is called *average* because the area does not grow at a steady pace. The $8$ is the steady pace that would produce the same total change over the same stretch. This is the slope idea from ch05.it03, the same rise over run, with units "output per input."

#### Representational: the picture

Keep the start as a letter $x$ and the width as a letter $h$. The end is then $x+h$. One formula now covers *every* start and *every* width.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 260" role="img" aria-labelledby="dq-title">  
 <title id="dq-title">Difference quotient as rise over run (svg_diagram)</title>  
 <line x1="40" y1="230" x2="375" y2="230" stroke="currentColor" stroke-width="1.5" />  
 <path d="M 50 210 Q 180 200 340 50" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="90" y1="213.6" x2="290" y2="103.3" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 3" />  
 <line x1="131" y1="191" x2="247" y2="191" stroke="currentColor" stroke-width="2" />  
 <line x1="247" y1="191" x2="247" y2="127" stroke="currentColor" stroke-width="2" />  
 <line x1="131" y1="191" x2="131" y2="230" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
 <line x1="247" y1="127" x2="247" y2="230" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
 <circle cx="131" cy="191" r="4" fill="currentColor" />  
 <circle cx="247" cy="127" r="4" fill="currentColor" />  
 <text x="131" y="247" text-anchor="middle" font-size="13" fill="currentColor">x</text>  
 <text x="247" y="247" text-anchor="middle" font-size="13" fill="currentColor">x + h</text>  
 <text x="189" y="207" text-anchor="middle" font-size="13" fill="currentColor">run = h</text>  
 <text x="253" y="163" font-size="13" fill="currentColor">rise = f(x+h) − f(x)</text>  
 <text x="60" y="180" font-size="13" fill="currentColor">(x, f(x))</text>  
 <text x="258" y="122" font-size="13" fill="currentColor">(x+h, f(x+h))</text>  
</svg>

The dashed line joins two points on the graph. Its slope is rise over run:

$$
\frac{f(x+h)-f(x)}{h}
$$

#### Abstract: the four-move routine

| Move | Action | Why |
| --- | --- | --- |
| 1 | Write $f(x+h)$ by substituting $(x+h)$ **in parentheses** for every $x$. | Parentheses keep the whole input together (Substitution with parentheses). |
| 2 | Write $f(x+h)-f(x)$ with $f(x)$ **in parentheses**. | The minus sign must reach every term of $f(x)$. |
| 3 | Simplify the top. | Terms without $h$ should cancel. A survivor means an earlier slip. |
| 4 | Factor $h$ out of the top and cancel it against the bottom. | You may cancel a *factor*, never a *term*. This is valid because $h\neq 0$. |

---

#### Worked Example 1: a polynomial, $f(x)=x^2+3x$

**Move 1.** Replace each $x$ by $(x+h)$:

$$
f(x+h)=(x+h)^2+3(x+h)=x^2+2xh+h^2+3x+3h.
$$

The binomial square comes from $(x+h)(x+h)$, and $3(x+h)$ is distribution.

**Move 2.** Subtract all of $f(x)$:

$$
f(x+h)-f(x)=\big(x^2+2xh+h^2+3x+3h\big)-\big(x^2+3x\big).
$$

**Move 3.** The $x^2$ and $3x$ terms have no $h$ and they cancel, as predicted. What remains is

$$
2xh+h^2+3h.
$$

**Move 4.** Every remaining term contains the factor $h$, so factor it out:

$$
\frac{2xh+h^2+3h}{h}=\frac{h(2x+h+3)}{h}=2x+h+3 \quad (h\neq 0).
$$

**Numeric check** (verification by substitution): take $x=1$, $h=2$. Directly, $f(3)=18$ and $f(1)=4$, so $\dfrac{14}{2}=7$. By formula, $2(1)+2+3=7$. ✓

**Legal versus illegal cancelling.** This is where the misconception "$h$ cancels even when a term lacks it" does damage.

| Expression | Result | Verdict |
| --- | --- | --- |
| $\dfrac{2xh+h^2+3h}{h}$ | $2x+h+3$ | ✓ Every term has the factor $h$. |
| $\dfrac{2xh+3}{h}$ | **not** $2x+3$ | ✗ The $3$ has no $h$. Test $x=1,h=3$: $\dfrac{6+3}{3}=3$, but $2+3=5$. |

An $h$-free term in the simplified top is a warning sign. The $h$-free parts of $f(x+h)$ equal $f(x)$ again, so they should have cancelled in Move 3. Go back and find the error.

---

#### Worked Example 2: a reciprocal, $f(x)=\dfrac{1}{x}$

**Moves 1 and 2.** Substitute and subtract:

$$
f(x+h)-f(x)=\frac{1}{x+h}-\frac{1}{x}.
$$

**Move 3.** This is a fraction subtraction, so use the common denominator $x(x+h)$ (Polynomial common denominators):

$$
\frac{x}{x(x+h)}-\frac{x+h}{x(x+h)}=\frac{x-(x+h)}{x(x+h)}=\frac{-h}{x(x+h)}.
$$

The parentheses around $x+h$ matter: the minus sign flips *both* terms.

**Move 4.** The full quotient is a complex fraction. Dividing by $h$ means multiplying by the reciprocal $\dfrac{1}{h}$:

$$
\frac{-h}{x(x+h)}\cdot\frac{1}{h}=\frac{-1}{x(x+h)} \quad (h\neq 0).
$$

Excluded values are $x\neq 0$ and $x+h\neq 0$, because both appeared in denominators.

**Numeric check:** $x=1$, $h=1$. Directly, $\dfrac{\tfrac12-1}{1}=-\tfrac12$. By formula, $\dfrac{-1}{1\cdot 2}=-\tfrac12$. ✓

---

#### Worked Example 3: a square root, $f(x)=\sqrt{x}$

$$
\frac{\sqrt{x+h}-\sqrt{x}}{h}
$$

**The obstacle.** The top is a difference of two roots, and there is no common factor $h$ to pull out. So we need to change the *form* of the top.

**The tool, conjugate multiplication.** The conjugate of $\sqrt{x+h}-\sqrt{x}$ is $\sqrt{x+h}+\sqrt{x}$. By the difference-of-squares pattern $(a-b)(a+b)=a^2-b^2$,

$$
\big(\sqrt{x+h}-\sqrt{x}\big)\big(\sqrt{x+h}+\sqrt{x}\big)=(x+h)-x=h,
$$

because $(\sqrt{a})^2=a$ for $a\ge 0$.

**Applying it.** Multiply top **and** bottom by the conjugate. This is multiplication by $1$, so the value is unchanged (Equivalent fractions as multiplication by 1):

$$
\frac{\sqrt{x+h}-\sqrt{x}}{h}\cdot\frac{\sqrt{x+h}+\sqrt{x}}{\sqrt{x+h}+\sqrt{x}}=\frac{h}{h\big(\sqrt{x+h}+\sqrt{x}\big)}=\frac{1}{\sqrt{x+h}+\sqrt{x}}.
$$

The factor $h$ now exists on top, so it cancels legally. The domain requires $x\ge 0$ and $x+h\ge 0$.

**Numeric check:** $x=1$, $h=3$. Directly, $\dfrac{\sqrt4-\sqrt1}{3}=\dfrac13$. By formula, $\dfrac{1}{2+1}=\dfrac13$. ✓

---

### Faded Example

> [!question] Faded Example A: $f(x)=2x^2-x$  
> Fill in each blank.
>
> **Move 1:** $f(x+h)=2(x+h)^2-(x+h)=2x^2+\underline{\;\;(a)\;\;}-x-h$
>
> **Move 2–3:** $f(x+h)-f(x)=\underline{\;\;(b)\;\;}$ (after cancelling the $h$-free terms)
>
> **Move 4:** $\dfrac{(b)}{h}=\underline{\;\;(c)\;\;}$

> [!check]- Answer & Why  
> **(a)** $4xh+2h^2$. Expanding $2(x+h)^2=2(x^2+2xh+h^2)$ gives $2x^2+4xh+2h^2$.
>
> **(b)** $4xh+2h^2-h$. The terms $2x^2$ and $-x$ match $f(x)$ exactly and cancel. Every survivor has an $h$, which is the check that Move 3 went well.
>
> **(c)** $\dfrac{h(4x+2h-1)}{h}=4x+2h-1$. Factor $h$ out of every term, then cancel it as a factor.
>
> Check with $x=1$, $h=1$: $f(2)=6$, $f(1)=1$, so the rate is $5$. By formula, $4+2-1=5$. ✓

> [!question] Faded Example B: $f(x)=\dfrac{1}{x+1}$  
> **Move 1–2:** $\dfrac{1}{x+h+1}-\dfrac{1}{x+1}$. A common denominator is $\underline{\;\;(a)\;\;}$.
>
> **Move 3:** the top becomes $\underline{\;\;(b)\;\;}$, so the difference is $\underline{\;\;(c)\;\;}$.
>
> **Move 4:** divide by $h$ to get $\underline{\;\;(d)\;\;}$.

> [!check]- Answer & Why  
> **(a)** $(x+1)(x+h+1)$. Each fraction needs the other's denominator as its missing factor.
>
> **(b)** $(x+1)-(x+h+1)=-h$. The parentheses are essential, since the minus sign reaches both $x+h$ and $1$.
>
> **(c)** $\dfrac{-h}{(x+1)(x+h+1)}$.
>
> **(d)** $\dfrac{-1}{(x+1)(x+h+1)}$, valid for $h\neq 0$. Multiplying by $\dfrac1h$ cancels the *factor* $h$.
>
> Check with $x=0$, $h=1$: $f(1)=\tfrac12$, $f(0)=1$, so the rate is $-\tfrac12$. By formula, $\dfrac{-1}{1\cdot 2}=-\tfrac12$. ✓

---

### Boundary Conditions & Failure Modes

| Failure | Symptom | Fix |
| --- | --- | --- |
| $f(x+h)=f(x)+h$ | Everything collapses to $1$. | Substitute $(x+h)$ into *every* $x$, in parentheses. |
| Forgetting parentheses around $f(x)$ | Signs wrong, so $h$-free terms fail to cancel. | Write $-\big(f(x)\big)$ and distribute the minus. |
| Cancelling $h$ from only some terms | The numeric check fails. | Cancel only after factoring $h$ out of **every** term on top. |
| A surviving $h$-free term in the top | The top is not divisible by $h$. | Re-expand. An earlier sign or expansion error is the cause. |
| Conjugate on top only | The value changes. | Multiply the **same** conjugate on top and bottom, which is multiplying by $1$. |
| Conjugate with the wrong sign | The roots do not vanish. | Flip only the sign *between* the two roots. |
| Writing the answer without $h\neq 0$ | Hidden division by zero. | The simplified form is equivalent only for $h\neq 0$. |

**Where the procedure breaks down:**

- The conjugate trick is built for **square roots**. A cube root needs a different pattern that is not covered here.
- A function given only as a table or graph has no formula to expand. You can compute one average rate numerically, but cannot simplify symbolically.
- Do not substitute $h=0$ into the original quotient. Its denominator would be zero, which is undefined. Simplify first, as above. The next unit, ch17.it02, studies what a simplified expression does as $h$ gets very small.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Simplify the difference quotient for $f(x)=x^3-x$. Show the four moves and verify with $x=1$, $h=1$.

> [!check]- Answer & Why  
> **Move 1:** $f(x+h)=(x+h)^3-(x+h)=x^3+3x^2h+3xh^2+h^3-x-h$. The cube comes from $(x+h)(x+h)^2=(x+h)(x^2+2xh+h^2)$.
>
> **Moves 2–3:** subtracting $x^3-x$ cancels $x^3$ and $-x$, leaving $3x^2h+3xh^2+h^3-h$.
>
> **Move 4:** $\dfrac{h(3x^2+3xh+h^2-1)}{h}=3x^2+3xh+h^2-1$ for $h\neq 0$.
>
> **Check:** $f(2)=6$, $f(1)=0$, so the rate is $6$. By formula, $3+3+1-1=6$. ✓

> [!question] Transfer Problem  
> A new function shape: $f(x)=\sqrt{2x+1}$. Simplify its difference quotient. You will need to decide which tool applies, and notice that the inside of the root is a composite layer (inner $2x+1$, outer root).

> [!check]- Answer & Why  
> **Choose the tool.** The top is $\sqrt{2(x+h)+1}-\sqrt{2x+1}$, a difference of two roots with no common $h$. That is the trigger for conjugate multiplication.
>
> **Substitute with care.** $f(x+h)=\sqrt{2(x+h)+1}=\sqrt{2x+2h+1}$. The whole input $x+h$ is doubled, not just the $x$.
>
> **Multiply by the conjugate** over itself:
>
> $$
> \frac{(2x+2h+1)-(2x+1)}{h\big(\sqrt{2x+2h+1}+\sqrt{2x+1}\big)}=\frac{2h}{h\big(\sqrt{2x+2h+1}+\sqrt{2x+1}\big)}=\frac{2}{\sqrt{2x+2h+1}+\sqrt{2x+1}}.
> $$
>
> The $2h$ on top contains the factor $h$, which cancels legally (for $h\neq 0$).
>
> **Check:** $x=0$, $h=4$. Directly, $f(4)=3$ and $f(0)=1$, so $\dfrac{2}{4}=\dfrac12$. By formula, $\dfrac{2}{3+1}=\dfrac12$. ✓

---

### Retention Anchors

**Decision triggers (pick the move from the structure):**

| You see... | Do this |
| --- | --- |
| A polynomial $f$ | Expand $f(x+h)$, subtract, factor $h$ out of the top, cancel. |
| $f$ has $x$ in a denominator | Common denominator on top, then multiply by $\dfrac1h$. |
| A difference of square roots on top | Multiply top and bottom by the conjugate. |

```mermaid
flowchart TD
  A["Start: write f(x+h) − f(x), all over h"] --> B{"Type of f?"}
  B -->|"Polynomial"| C["Expand, subtract, cancel h-free terms"]
  B -->|"x in a denominator"| D["Common denominator, then multiply by 1/h"]
  B -->|"Square roots"| E["Multiply top and bottom by the conjugate"]
  C --> F["Factor h out of the top"]
  D --> F
  E --> F
  F --> G["Cancel the factor h, state h ≠ 0"]
  G --> H["Verify with small numbers"]
```

**Invariants (always true if you did it right):**

1. $f(x+h)$ puts the whole $x+h$ in every input slot.
2. Terms with no $h$ cancel in the subtraction. If one survives, there is an error upstream.
3. You cancel *factors*, never *terms*, and the result holds for $h\neq 0$.
4. A two-number check, like $x=1,h=2$, catches almost every slip.

**Error traps to watch for:**

- "$f(x+h)=f(x)+h$": test it with $x=3$, $h=1$ on $x^2$ ($16\neq 10$).
- Cancelling $h$ against one term of a sum.
- Dropping the parentheses that carry a minus sign.
- Conjugating the top but not the bottom.
