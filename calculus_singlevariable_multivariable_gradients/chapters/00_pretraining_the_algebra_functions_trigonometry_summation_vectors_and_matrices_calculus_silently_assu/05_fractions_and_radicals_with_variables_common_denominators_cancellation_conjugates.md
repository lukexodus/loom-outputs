## Fractions and radicals with variables: common denominators, cancellation, conjugates

### Advance Organizer

**Goal.** By the end of this unit you can take two expressions that look messy,

$$
\frac{\dfrac{1}{x+h}-\dfrac{1}{x}}{h}\qquad\text{and}\qquad\frac{\sqrt{x+h}-\sqrt{x}}{h},
$$

and simplify them to $-\dfrac{1}{x(x+h)}$ and $\dfrac{1}{\sqrt{x+h}+\sqrt{x}}$, justifying every step. Later units use exactly this cleanup, because these expressions are where derivatives begin.

**Refresher (from factoring).** Factoring reverses expansion, so a sum becomes a product, for example $x^2-9=(x-3)(x+3)$.

**Three words to pin down first:**

- A **term** is a piece that is added or subtracted. In $x+3$, the terms are $x$ and $3$.
- A **factor** is a piece that is multiplied. In $3(x+2)$, the factors are $3$ and $(x+2)$.
- A **radical** is an expression with a square-root sign. $\sqrt{a}$ means the non-negative number that multiplies by itself to give $a$, so $\sqrt{16}=4$ because $4\cdot4=16$. In general, $\sqrt{a}\cdot\sqrt{a}=a$.

**When this procedure applies:** a fraction has fractions in its numerator or denominator (a *complex fraction*), or a difference of square roots sits over something.

**Default assumption (stated once):** $x$ and $h$ are ordinary numbers, $h\neq 0$, and any square root is taken of a number that is zero or positive.

### Entry Prediction

> [!question] Entry Prediction: cross out the 3s?  
> A student simplifies $\dfrac{x+3}{3}$ by "crossing out the 3s" and writes $x+1$. Before reading on, test the claim with $x=3$ (evaluate both sides). Does the cross-out work? If not, what could the correct simplification look like?

> [!check]- Answer & Why  
> At $x=3$ the left side is $\frac{3+3}{3}=\frac{6}{3}=2$. The claimed answer $x+1$ gives $4$. They disagree, so one counterexample is enough to refute the move.
>
> The $3$ in the numerator is only one **term** of the sum $x+3$, and the numerator as a whole is the thing being divided by 3. Dividing a sum by 3 divides *each* term: $\frac{x+3}{3}=\frac{x}{3}+\frac{3}{3}=\frac{x}{3}+1$. At $x=3$ that gives $1+1=2$ ✓.

### Conceptual Why + Worked Example

#### Concept 1: Combine fractions over a common denominator

**Concrete first.** Compute $\frac13-\frac12$.

- Fractions can only be subtracted when the pieces are the same size, so rewrite both over $6$.
- $\frac13=\frac{1\cdot 2}{3\cdot 2}=\frac26$. This does not change the value, because we multiplied by $\frac22=1$.
- $\frac12=\frac36$, so $\frac26-\frac36=-\frac16$.

**Representational.** With letters, the same trick works. The denominators are $x+h$ and $x$, and the product $x(x+h)$ is a denominator both can be rewritten over. Multiply each fraction by "the other denominator over itself", which is a form of $1$.

**Complex fractions.** Dividing by $h$ means multiplying by $\frac1h$. So simplify the top first, then multiply by $\frac1h$.

#### Concept 2: Cancel common factors, never common terms

A fraction $\dfrac{c\cdot a}{c\cdot b}$ equals $\dfrac ab$ because it is $\dfrac cc\cdot\dfrac ab=1\cdot\dfrac ab$. This needs $c$ to multiply the *whole* numerator and the *whole* denominator, and it needs $c\neq 0$.

```mermaid
flowchart TD
  A["Messy expression: fractions or roots inside a sum or difference"] --> B{"What is being subtracted?"}
  B -->|"fractions"| C["Common denominator: multiply each fraction by other-denominator over itself"]
  B -->|"square roots"| D["Multiply top and bottom by the conjugate"]
  C --> E["Combine into ONE fraction, minus sign applies to the whole second numerator"]
  D --> F["Numerator becomes A squared minus B squared, roots vanish"]
  E --> G["Factor h out of the numerator"]
  F --> G
  G --> H["Cancel the common FACTOR h, noting h is not zero"]
  H --> I["Check with numbers"]
```

#### Worked Example 1: $\dfrac{\frac{1}{x+h}-\frac{1}{x}}{h}$

**Anchor:** $x=2,\ h=1$ turns this into $\frac{\frac13-\frac12}{1}=-\frac16$, which is the number case above. Our final formula must give $-\frac16$.

**Step 1: common denominator.** Use $x(x+h)$. *Why:* it contains both original denominators as factors.

$$
\frac1{x+h}=\frac{x}{x(x+h)},\qquad \frac1x=\frac{x+h}{x(x+h)}.
$$

**Step 2: subtract.** *Why:* the minus applies to the *entire* second numerator, so keep parentheses.

$$
\frac{x}{x(x+h)}-\frac{x+h}{x(x+h)}=\frac{x-(x+h)}{x(x+h)}=\frac{x-x-h}{x(x+h)}=\frac{-h}{x(x+h)}.
$$

**Step 3: divide by $h$.** *Why:* dividing by $h$ is multiplying by $\frac1h$.

$$
\frac{-h}{x(x+h)}\cdot\frac1h=\frac{-h}{h\cdot x(x+h)}.
$$

**Step 4: cancel $h$.** *Why:* $-h=(-1)\cdot h$, so $h$ is a **factor** of the entire numerator and of the entire denominator, and $h\neq0$.

$$
=-\frac{1}{x(x+h)}.
$$

**Check:** with $x=2,h=1$, $-\frac{1}{2\cdot3}=-\frac16$ ✓. The result is valid where $x\neq0$ and $x+h\neq0$, since both were denominators in the original.

#### Concept 3: Conjugates remove radicals

The **conjugate** of $A-B$ is $A+B$ (same pieces, opposite sign between them). Expanding as in the distributive law gives

$$
(A-B)(A+B)=A^2+AB-BA-B^2=A^2-B^2,
$$

the difference of squares. If $A=\sqrt p$ and $B=\sqrt q$, then $A^2-B^2=p-q$, so no radicals are left.

#### Worked Example 2: $\dfrac{\sqrt{x+h}-\sqrt{x}}{h}$

**Anchor:** $x=9,\ h=7$ gives $\frac{\sqrt{16}-\sqrt9}{7}=\frac{4-3}{7}=\frac17$.

**Step 1: multiply top and bottom by the conjugate.** *Why:* multiplying by $\frac{\sqrt{x+h}+\sqrt x}{\sqrt{x+h}+\sqrt x}=1$ changes nothing in value. It is allowed because the conjugate is nonzero. It could be zero only if both roots were $0$, forcing $x=0$ and $x+h=0$, so $h=0$, which we excluded.

$$
\frac{\sqrt{x+h}-\sqrt{x}}{h}\cdot\frac{\sqrt{x+h}+\sqrt{x}}{\sqrt{x+h}+\sqrt{x}}
$$

**Step 2: numerator by difference of squares.**

$$
(\sqrt{x+h})^2-(\sqrt x)^2=(x+h)-x=h.
$$

**Step 3: assemble.**

$$
\frac{h}{h\,(\sqrt{x+h}+\sqrt{x})}.
$$

**Step 4: cancel the factor $h$** ($h\neq0$):

$$
=\frac{1}{\sqrt{x+h}+\sqrt{x}}.
$$

**Check:** $x=9,h=7$ gives $\frac{1}{4+3}=\frac17$ ✓.

#### Bridge to gradients and the chain rule

Both expressions have the shape *(formula at $x+h$) minus (formula at $x$), over $h$*. In each, the formula is a composition: the inner function is $x+h$ and the outer function is "reciprocal" or "square root". Later units ask what these expressions do as $h$ becomes tiny. Before that, the $h$ in the denominator must be cancelled, as above. Functions of two inputs use the same algebra: change one input by $h$, treat the other as a fixed number, and simplify. Gradients collect one such result per input, and the chain rule handles nested formulas. Physics 02 (inverse-distance formulas) and machine-learning loss functions (reciprocal and root terms) rely on this skill.

### Faded Example

> [!question] Faded Example A: fractions  
> Simplify $\dfrac{\frac{1}{x+h+1}-\frac{1}{x+1}}{h}$. Fill each ▢.
>
> 1. Common denominator: $(x+h+1)(x+1)$. *(given)*
> 2. Rewrite: $\dfrac{▢}{(x+h+1)(x+1)}-\dfrac{▢}{(x+h+1)(x+1)}$
> 3. Combine, keeping parentheses: numerator $=▢$, which simplifies to $▢$.
> 4. Multiply by $\frac1h$ and cancel the factor $▢$.

> [!check]- Answer & Why  
> 2. First fraction: multiply by $\frac{x+1}{x+1}$, giving numerator $x+1$. Second: multiply by $\frac{x+h+1}{x+h+1}$, giving numerator $x+h+1$.  
> 3. $(x+1)-(x+h+1)=x+1-x-h-1=-h$. The minus must distribute across both terms of the parentheses; dropping it would give $+h$, a sign error.  
> 4. Dividing by $h$ gives $\dfrac{-h}{h\,(x+h+1)(x+1)}$. Cancel the factor $h$:
>
> $$
> -\frac{1}{(x+h+1)(x+1)}.
> $$
>
> Check: $x=1,h=1$ gives $\frac{\frac13-\frac12}{1}=-\frac16$ and $-\frac{1}{3\cdot2}=-\frac16$ ✓.

> [!question] Faded Example B: radicals  
> Simplify $\dfrac{\sqrt{x+4}-2}{x}$ for $x\neq0$. Fill each ▢.
>
> 1. The conjugate of $\sqrt{x+4}-2$ is $▢$. Multiply top and bottom by it.
> 2. Numerator: $(\sqrt{x+4})^2-2^2=▢-▢=▢$.
> 3. Denominator: $x\cdot(▢)$. Cancel the factor $▢$.

> [!check]- Answer & Why
>
> 1. The conjugate is $\sqrt{x+4}+2$.
> 2. $(x+4)-4=x$. The radical disappears because squaring undoes the square root.
> 3. The fraction is $\dfrac{x}{x(\sqrt{x+4}+2)}$, and cancelling the factor $x$ gives $\dfrac{1}{\sqrt{x+4}+2}$.
>
> Check: $x=5$ gives $\frac{3-2}{5}=\frac15$ and $\frac{1}{3+2}=\frac15$ ✓. This needs $x+4$ not negative, so the root has an output.

### Boundary Conditions & Failure Modes

**Refuting the second misconception:** $\sqrt{a+b}=\sqrt a+\sqrt b$. Test $a=9,b=16$: $\sqrt{25}=5$, but $3+4=7$. Algebra explains why. Squaring the right side gives $(\sqrt a+\sqrt b)^2=a+2\sqrt a\sqrt b+b$, which has an extra cross term. Square roots do not distribute over addition.

| Move | Valid? | Test / reason |
| --- | --- | --- |
| $\dfrac{3x}{3}\to x$ | Yes | 3 multiplies the whole numerator (it is a factor) |
| $\dfrac{x+3}{3}\to x+1$ | **No** | cancels a term; $x=3$ gives $2\neq4$ |
| $\dfrac{a+b}{c}\to\dfrac ac+\dfrac bc$ | Yes | distributive law |
| $\dfrac{a}{b+c}\to\dfrac ab+\dfrac ac$ | **No** | $a=b=c=1$: $\frac12\neq2$ |
| $\sqrt{a+b}\to\sqrt a+\sqrt b$ | **No** | $a=9,b=16$: $5\neq7$ |

**Failure modes:**

- **Cancelling zero.** The original expressions are undefined at $h=0$ (division by $0$). Every cancellation of $h$ is justified only for $h\neq0$.
- **Domain shift.** $\frac{x^2-1}{x-1}=\frac{(x-1)(x+1)}{x-1}=x+1$ holds only for $x\neq1$. The right side has an output at $x=1$, and the original does not.
- **Wrong conjugate.** Multiplying $A-B$ by $A-B$ gives $A^2-2AB+B^2$, so the roots remain. Flip the sign between the pieces.
- **Lost minus sign.** $x-(x+h)$ is $-h$, not $+h$ or $x-x+h$.
- **Roots of negative numbers.** $\sqrt{x}$ has no output for negative $x$ here, so the expressions are only usable where the number under each root is not negative.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Simplify, justify each step, and verify with numbers:
>
> (a) $\dfrac{\frac{1}{2(x+h)}-\frac{1}{2x}}{h}$
>
> (b) $\dfrac{\sqrt{x+h+1}-\sqrt{x+1}}{h}$

> [!check]- Answer & Why  
> **(a)** Common denominator $2x(x+h)$:
>
> $$
> \frac{x}{2x(x+h)}-\frac{x+h}{2x(x+h)}=\frac{-h}{2x(x+h)}.
> $$
>
> Multiply by $\frac1h$ and cancel the factor $h$, giving $\;-\dfrac{1}{2x(x+h)}$. The condition is $x\neq0$, $x+h\neq0$, $h\neq0$.  
> Check: $x=1,h=1$ gives $\frac{\frac14-\frac12}{1}=-\frac14$ and $-\frac{1}{2\cdot1\cdot2}=-\frac14$ ✓.
>
> **(b)** Multiply top and bottom by $\sqrt{x+h+1}+\sqrt{x+1}$. The numerator is $(x+h+1)-(x+1)=h$. Cancel the factor $h$, giving $\;\dfrac{1}{\sqrt{x+h+1}+\sqrt{x+1}}$.  
> Check: $x=3,h=5$ gives $\frac{\sqrt9-\sqrt4}{5}=\frac15$ and $\frac{1}{3+2}=\frac15$ ✓.
>
> *Why it works:* (a) uses a common denominator and then cancels a factor; (b) uses the conjugate and the difference of squares.

> [!question] Transfer: two inputs  
> A quantity depends on two inputs: $f(x,y)=\dfrac{1}{xy}$. Change only $x$ by $h$, holding $y$ fixed (treat $y$ as an ordinary nonzero number). Simplify
>
> $$
> \frac{\dfrac{1}{(x+h)\,y}-\dfrac{1}{x\,y}}{h}.
> $$

> [!check]- Answer & Why  
> Common denominator $x(x+h)y$:
>
> $$
> \frac{x}{x(x+h)y}-\frac{x+h}{x(x+h)y}=\frac{-h}{x(x+h)y}.
> $$
>
> Multiply by $\frac1h$ and cancel the factor $h$, giving $\;-\dfrac{1}{x(x+h)\,y}$.
>
> Check: $x=1,h=1,y=2$ gives $\frac{\frac14-\frac12}{1}=-\frac14$ and $-\frac{1}{1\cdot2\cdot2}=-\frac14$ ✓.
>
> *Why it transfers:* $y$ rides along as a constant factor and never gets in the way. This is the same algebra as Worked Example 1. Changing one input while holding the others fixed is the idea behind partial derivatives.

### Retention Anchors

**Decision triggers**

- Fractions inside a sum or difference: build a common denominator, then combine into one fraction.
- A difference of square roots over something: multiply by the conjugate, with the opposite sign between the roots.
- Before cancelling anything, ask: *Is it a factor of the whole numerator and the whole denominator?* If it is a term in a sum, factor first or do not cancel.

**Invariants**

- Multiplying by $\frac{c}{c}$ ($c\neq0$) never changes a value.
- $(A-B)(A+B)=A^2-B^2$, and $\sqrt p\cdot\sqrt p=p$.
- A cancellation is valid only where the cancelled factor is nonzero.

**Error traps**

- Cancelling terms: $\frac{x+3}{3}\neq x+1$.
- Splitting roots over sums: $\sqrt{a+b}\neq\sqrt a+\sqrt b$.
- Splitting denominators: $\frac{a}{b+c}\neq\frac ab+\frac ac$.
- Losing the minus sign across a parenthesis.
- Using the wrong conjugate, so the roots do not vanish.
- Always finish with a quick numeric check.
