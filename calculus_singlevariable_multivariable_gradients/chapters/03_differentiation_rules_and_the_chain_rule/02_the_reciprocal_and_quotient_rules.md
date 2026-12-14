## The reciprocal and quotient rules

### Advance Organizer

**Goal.** Differentiate any fraction $\dfrac{f(x)}{g(x)}$. You will *derive* the rule from two tools you already own, so you can rebuild it from scratch if you forget it.

**Refreshers (one sentence each).**

- *Product rule* (ch03.it01): $(fg)' = f'g + fg'$, found from a rectangle whose two sides both change. The small corner piece $\Delta f\cdot\Delta g$ vanishes in the limit.
- *Fractions with variables* (ch00.it05): subtract fractions by rewriting them over a common denominator, and cancel common **factors**, never common **terms**.
- *Spiral back* (ch02.it01): a derivative at a point is the limit of secant slopes. Every derivation below is secant slopes closing in on a tangent slope.

**Words used.** The *reciprocal* of $g(x)$ is $\dfrac{1}{g(x)}$, which is one divided by it. A *quotient* is one function divided by another. In $\dfrac{f}{g}$, $f$ is the *numerator* (top) and $g$ is the *denominator* (bottom).

**When this procedure applies.** Use it when the formula is a division, both $f$ and $g$ have derivatives at the point you care about, and $g(x)\neq 0$ there.

**Roadmap.** First derive the reciprocal rule from the limit. Then build the quotient rule from the product rule. Finally, test both, find where they stop working, and see the same rule with two inputs.

> [!question] Entry Prediction  
> The sum rule says $(f+g)'=f'+g'$. It is tempting to guess that $\left(\dfrac{f}{g}\right)'=\dfrac{f'}{g'}$. Test that guess where you already know the truth. Take $f=x^5$ and $g=x^2$, so $\dfrac{f}{g}=x^3$ for $x\neq 0$ (cancel the common factor $x^2$).
>
> 1. What derivative does the guess produce?
> 2. What is the true derivative of $x^3$ (use the power rule)?
> 3. Do they match? Then try $f=1$, $g=x$. You derived by hand earlier that $(1/x)'=-1/x^2$. What does the guess say?

> [!check]- Answer & Why
>
> 1. The guess gives $\dfrac{5x^4}{2x}=\dfrac52x^3$.
> 2. The truth is $(x^3)'=3x^2$.
> 3. They do not match, and they do not even have the same degree. For $f=1$, $g=x$, the guess gives $\dfrac{0}{1}=0$, but $1/x$ clearly changes (its slope is $-1/x^2$).
>
> **Why the guess fails:** the sum rule works because changes simply add. A quotient depends on $f$ and $g$ changing *at the same moment*, and $g$ sits underneath. That is the same trap as the product rule, where $(fg)'=f'g'$ also fails. The correct rule must reflect that the bottom changes too.

### Conceptual Why + Worked Example

**What shape should the answer have?** Two pieces of intuition come before any algebra. If the bottom of a fraction grows, the fraction shrinks, so $\frac1g$ should move *opposite* to $g$, which means a minus sign. And dividing by a small number is more sensitive than dividing by a large one, so the effect of a change in $g$ should be scaled by how big $g$ already is. This hints at $g$ appearing in the bottom of the answer. These are guesses about the shape. The derivation settles the details.

#### Part A: Concrete. Secant slopes of $R(x)=\dfrac{1}{x^2+1}$ at $x=1$

Here $R(1)=\tfrac12$. The secant slope over $[1,\,1+h]$ is $\dfrac{R(1+h)-R(1)}{h}$.

| $h$ | $R(1+h)$ | secant slope |
| --- | --- | --- |
| $1$ | $0.20000$ | $-0.30000$ |
| $0.1$ | $0.45249$ | $-0.47511$ |
| $0.01$ | $0.49502$ | $-0.49750$ |
| $0.001$ | $0.49950$ | $-0.49975$ |

The slopes are negative, which is correct because $R$ falls as $x$ grows past $1$. They settle toward $-0.5$. Now we find out *why*, exactly.

#### Part B: Representational. The exact algebra for $R$

Let $g(x)=x^2+1$. Write the secant slope at a general $x$:

$$
\frac{R(x+h)-R(x)}{h}=\frac1h\left(\frac{1}{(x+h)^2+1}-\frac{1}{x^2+1}\right).
$$

**Step 1: common denominator.** Fractions can only be subtracted over matching bottoms:

$$
=\frac1h\cdot\frac{(x^2+1)-\big((x+h)^2+1\big)}{\big((x+h)^2+1\big)\,(x^2+1)}.
$$

**Step 2: simplify the top.** Expand $(x+h)^2=x^2+2xh+h^2$. The top becomes $x^2+1-x^2-2xh-h^2-1=-2xh-h^2=-h(2x+h)$:

$$
=\frac1h\cdot\frac{-h(2x+h)}{\big((x+h)^2+1\big)(x^2+1)}.
$$

**Step 3: cancel the common factor $h$.** This is the "$0/0$ means simplify first" move. In the limit game $h\neq0$, so cancelling is legal:

$$
=\frac{-(2x+h)}{\big((x+h)^2+1\big)(x^2+1)}.
$$

**Step 4: let $h\to 0$.** The bottom is at least $1\cdot 1$, so it is safely nonzero and direct substitution works:

$$
R'(x)=\frac{-2x}{(x^2+1)^2}.\qquad\text{At }x=1:\ \frac{-2}{4}=-\frac12\ \checkmark
$$

**Pattern to notice.** The top, $-(2x+h)$, is minus the secant slope of $g$ itself, since $g(x+h)-g(x)=2xh+h^2$ and dividing by $h$ gives $2x+h$. The bottom is $g(x+h)\cdot g(x)$.

#### Part C: Abstract. Any denominator $g$

Repeat Steps 1 to 3 with a general $g$:

$$
\frac1h\left(\frac{1}{g(x+h)}-\frac{1}{g(x)}\right)=\frac1h\cdot\frac{g(x)-g(x+h)}{g(x+h)\,g(x)}=-\,\frac{g(x+h)-g(x)}{h}\cdot\frac{1}{g(x+h)\,g(x)}.
$$

The last step uses $g(x)-g(x+h)=-\big(g(x+h)-g(x)\big)$. That rewriting exposes $g$'s own secant slope.

Now let $h\to0$:

- The first factor tends to $g'(x)$, by the definition of the derivative.
- In the second factor, $g(x+h)\to g(x)$, because a differentiable function is continuous. So it tends to $\dfrac1{g(x)^2}$. This needs $g(x)\neq0$, since the limit law for quotients requires a nonzero denominator.
- The product law combines them:

$$
\boxed{\left(\frac1g\right)'=-\frac{g'}{g^{2}}\qquad (g(x)\neq 0)}
$$

**Sanity checks.** With $g=x$ it gives $-1/x^2$, matching your hand derivation. With $g=x^2+1$ it gives $-2x/(x^2+1)^2$, matching Part B. For a small-change reading, take $g=2$ and bump it up by $0.1$. Then $\frac1g$ drops from $0.5$ to $0.4762$, a change of $-0.0238$, close to $-\Delta g/g^2=-0.1/4=-0.025$.

#### Part D: The quotient rule from the product rule

Dividing by $g$ is multiplying by $\frac1g$, so $\dfrac fg=f\cdot\dfrac1g$. That turns a quotient into a product of two things we can differentiate.

```mermaid
flowchart TD
  A["f/g, where g is not zero"] --> B["Rewrite as f times (1/g)"]
  B --> C["Product rule: f' times (1/g) plus f times (1/g)'"]
  D["Reciprocal rule: (1/g)' = -g'/g^2"] --> C
  C --> E["f'/g - f g'/g^2"]
  E --> F["Common denominator g^2"]
  F --> G["(f' g - f g') / g^2"]
```

The diagram shows two inputs feeding the middle step: the product rule and the reciprocal rule. Here are the steps with reasons.

1. **Product rule** with first factor $f$ and second factor $\frac1g$: $\ \left(f\cdot\frac1g\right)'=f'\cdot\frac1g+f\cdot\left(\frac1g\right)'$.
2. **Insert the reciprocal rule:** $\ =\dfrac{f'}{g}+f\cdot\left(-\dfrac{g'}{g^2}\right)=\dfrac{f'}{g}-\dfrac{fg'}{g^2}$.
3. **Common denominator.** Multiply the first fraction's top and bottom by $g$ so both have bottom $g^2$: $\ \dfrac{f'g}{g^2}-\dfrac{fg'}{g^2}$.
4. **Combine:**

$$
\boxed{\left(\frac fg\right)'=\frac{f'g-fg'}{g^2}\qquad (g(x)\neq0)}
$$

**Memory trick.** Call the top "hi" and the bottom "lo" (and "d" means "derivative of"). The rule reads "lo d-hi minus hi d-lo, over lo squared." That is $g\,f'-f\,g'$ over $g^2$.

#### Part E: Test it, and refute the order swap

Take $f=x^5$, $g=x^2$, so $f'=5x^4$ and $g'=2x$:

$$
\frac{5x^4\cdot x^2-x^5\cdot 2x}{(x^2)^2}=\frac{5x^6-2x^6}{x^4}=\frac{3x^6}{x^4}=3x^2.
$$

This matches $(x^3)'=3x^2$, and it differs from the false $\frac{5}{2}x^3$ from the Entry Prediction.

Now try the *swapped* numerator $f g'-f'g$ that some people write. It gives $2x^6-5x^6=-3x^6$ over $x^4$, which is $-3x^2$, the wrong sign. A second test needs no algebra. Since $1/x$ falls for $x>0$, its slope must be negative. The correct rule with $f=1$ gives $\dfrac{0\cdot x-1\cdot1}{x^2}=-\dfrac1{x^2}$, while the swapped version gives $+\dfrac1{x^2}$.

#### Part F: A full worked example, $y=\dfrac{x^2}{x+1}$

**Step 1: list the four ingredients in a column.** Doing this first prevents slips.

$$
f=x^2,\quad g=x+1,\quad f'=2x,\quad g'=1.
$$

**Step 2: substitute into the template with parentheses.** The minus sign applies to the *whole* product $f g'$:

$$
\frac{(2x)(x+1)-(x^2)(1)}{(x+1)^2}.
$$

**Step 3: expand and combine.** $2x^2+2x-x^2=x^2+2x$, so

$$
y'=\frac{x^2+2x}{(x+1)^2}=\frac{x(x+2)}{(x+1)^2}.
$$

Nothing cancels, because $(x+1)$ is not a factor of the top.

**Step 4: domain.** The result is valid where $g\neq0$, so for $x\neq-1$.

**Step 5: check with one secant.** At $x=1$ the formula gives $\tfrac34=0.75$. Directly, $y(1)=0.5$ and $y(1.001)=\dfrac{1.002001}{2.001}\approx0.500750$, so the secant slope is about $0.7501$ ✓.

#### Bridge: the same rule with two inputs (for Physics 02 and Machine Learning)

*Default taken:* the full gradient and the multivariable chain rule belong to later units, so this bridge only computes with what you have today.

A function of two inputs, such as the height $V(x,y)=\dfrac{1}{x^2+y^2+1}$ of a hill above the floor point $(x,y)$, has a *partial derivative* for each input. $\dfrac{\partial V}{\partial x}$ is the slope when you walk in the $x$-direction only, while $y$ is held fixed as an ordinary number. The reason this works is that the secant slope $\dfrac{V(x+h,y)-V(x,y)}{h}$ changes only $x$. With $y$ frozen, $V$ is a one-variable function of $x$, so every rule from today applies unchanged.

Use the reciprocal rule with $g=x^2+y^2+1$. Treating $y^2$ as a constant (its derivative is $0$), $g_x=2x$, so

$$
\frac{\partial V}{\partial x}=-\frac{2x}{(x^2+y^2+1)^2},\qquad \frac{\partial V}{\partial y}=-\frac{2y}{(x^2+y^2+1)^2}.
$$

The **gradient** $\nabla V$ is the list of these partials: $\nabla V=\dfrac{-2}{(x^2+y^2+1)^2}\,(x,\,y)$. At $(1,1)$ the denominator is $3^2=9$, so $\nabla V=\left(-\tfrac29,-\tfrac29\right)$. Both slopes are negative, so walking outward lowers the hill. That fits $V(0,0)=1$ and $V(1,1)=\tfrac13$. The gradient arrow points toward the peak, which is the *uphill* direction. Machine learning training uses this same arrow, stepping the opposite way to reduce a loss.

The domain caveat carries over. Here $g\ge1$, so the formula holds everywhere. For $\frac{1}{x^2+y^2-1}$ it would fail along the whole circle $x^2+y^2=1$. The next unit (the chain rule) adds the tool for formulas that nest one function inside another.

### Faded Example

> [!question] Fill in the blanks: differentiate $F(x)=\dfrac{3x+1}{x^2+1}$
>
> 1. Ingredients: $f=3x+1$, $g=x^2+1$, $f'=\ \_\_\_$, $g'=\ \_\_\_$.
> 2. Template: $\ \dfrac{(\_\_\_)(x^2+1)-(3x+1)(\_\_\_)}{(x^2+1)^2}$.
> 3. Expand the top: $\ \_\_\_\ -\ (\_\_\_)\ =\ \_\_\_$. Careful with the minus sign.
> 4. Where is your final formula valid, and why?
> 5. Check your answer at $x=0$ with one secant slope using $h=0.001$.

> [!check]- Answer & Why
>
> 1. $f'=3$ and $g'=2x$.
> 2. $\dfrac{(3)(x^2+1)-(3x+1)(2x)}{(x^2+1)^2}$.
> 3. $3x^2+3-(6x^2+2x)=3x^2+3-6x^2-2x=-3x^2-2x+3$. The minus must distribute over **both** terms of $(3x+1)(2x)=6x^2+2x$. Dropping the sign on $2x$ is the most common slip.
> 4. $F'(x)=\dfrac{-3x^2-2x+3}{(x^2+1)^2}$, valid for all real $x$. The denominator $x^2+1\ge1$ is never $0$, so the domain caveat never bites.
> 5. The formula gives $F'(0)=3$. Directly, $F(0)=1$ and $F(0.001)=\dfrac{1.003}{1.000001}\approx1.002999$, so the secant slope is about $2.999\approx3$ ✓.

### Boundary Conditions & Failure Modes

| Situation | What happens | Why |
| --- | --- | --- |
| $g(x)=0$, e.g. $\dfrac{1}{x-1}$ at $x=1$ | No derivative. The function itself is undefined there. | The derivation needed $g(x)\neq0$. The formula $-\dfrac1{(x-1)^2}$ holds only for $x\neq1$. |
| Removable gap, $\dfrac{x^2-1}{x-1}$ | For $x\neq1$ the rule gives $\dfrac{2x(x-1)-(x^2-1)}{(x-1)^2}=\dfrac{(x-1)^2}{(x-1)^2}=1$, matching $(x+1)'=1$. At $x=1$ the expression is undefined, so the rule is silent. | The expression equals $x+1$ only away from $x=1$. |
| $g$ not differentiable at the point, e.g. $\dfrac{1}{|x|+1}$ at $0$ | The rule needs $g'(0)$, which does not exist (a corner). The function has a corner there too. | Rules take derivatives as *inputs*. |
| Constant top, $f=c$ | Collapses to $-\dfrac{c\,g'}{g^2}$, the reciprocal rule times $c$. | $f'=0$ kills the first term. |
| Constant bottom, $g=c$ | Collapses to $\dfrac{f'}{c}$. The false $f'/g'$ guess would divide by $0$. | $g'=0$, so the top is $f'c$ over $c^2$. |
| Simplify first, as in $\dfrac{x^5}{x^2}=x^3$ | Both routes agree at every $x\neq0$. The original is undefined at $0$ even though $x^3$ is fine. | State the domain from the **original** expression, not the simplified result. |

**Two misconceptions, refuted.**

- $\left(\dfrac fg\right)'=\dfrac{f'}{g'}$ is false. For $\dfrac{x^5}{x^2}$ it gives $\frac52x^3$, but the truth is $3x^2$.
- $f g'-f'g$ on top is also false. It flips the sign, giving $-3x^2$ on the same test. Derivative of the top goes first: $f'g-fg'$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted)  
> Let $F(x)=\dfrac{2x+3}{x^2-1}$.
>
> (a) Find $F'(x)$ and simplify the top.  
> (b) State exactly where your formula is valid, factoring the bottom.  
> (c) Evaluate $F'(0)$. A classmate used the numerator $f g'-f'g$ instead. What value do they get at $x=0$, and how can one secant slope near $0$ expose the error? ($F(0.001)\approx-3.002003$.)

> [!check]- Answer & Why  
> (a) $f=2x+3$, $g=x^2-1$, $f'=2$, $g'=2x$. The top is $2(x^2-1)-(2x+3)(2x)=2x^2-2-4x^2-6x=-2x^2-6x-2$. So
>
> $$
> F'(x)=\frac{-2x^2-6x-2}{(x^2-1)^2}=\frac{-2(x^2+3x+1)}{(x^2-1)^2}.
> $$
>
> (b) The bottom is zero when $x^2-1=(x-1)(x+1)=0$. The formula is valid for $x\neq1$ and $x\neq-1$, because the original $F$ is undefined at those two points.  
> (c) $F'(0)=\dfrac{-2}{1}=-2$. The classmate's top is $(2x+3)(2x)-2(x^2-1)$, which equals $0+2=+2$ at $x=0$, so they get $+2$. The numeric test: $F(0)=-3$ and $F(0.001)\approx-3.002003$, so the secant slope is about $-2.003$. It is negative and near $-2$, which confirms the correct formula and exposes the sign flip. One numeric slope is enough to detect an order swap.

> [!question] Transfer (new setting: two inputs)  
> Let $T(x,y)=\dfrac{x}{1+y^2}$ be the temperature at the point $(x,y)$ of a plate. Find $\dfrac{\partial T}{\partial x}$ and $\dfrac{\partial T}{\partial y}$, then the gradient $\left(\dfrac{\partial T}{\partial x},\dfrac{\partial T}{\partial y}\right)$ at $(2,1)$. Check one component with a secant slope.

> [!check]- Answer & Why  
> **$x$-partial (freeze $y$):** $f=x$, $f'=1$, and $g=1+y^2$ is a constant here, so $g'=0$. The rule gives $\dfrac{1\cdot(1+y^2)-x\cdot0}{(1+y^2)^2}=\dfrac{1}{1+y^2}$. This is the "constant bottom" case, $f'/c$.
>
> **$y$-partial (freeze $x$):** now $f=x$ is a constant, so $f'=0$, and $g=1+y^2$ has $g'=2y$. The rule gives $\dfrac{0\cdot g-x\cdot2y}{(1+y^2)^2}=\dfrac{-2xy}{(1+y^2)^2}$.
>
> **At $(2,1)$:** $\dfrac{\partial T}{\partial x}=\dfrac12$ and $\dfrac{\partial T}{\partial y}=\dfrac{-4}{4}=-1$, so the gradient is $\left(\tfrac12,-1\right)$.
>
> **Check:** $T(2,1)=1$. Stepping $x$ by $0.001$ gives $T=2.001/2=1.0005$, a slope of $0.5$ ✓. Stepping $y$ by $0.001$ gives $T=2/2.002001\approx0.999000$, a slope of about $-0.9995\approx-1$ ✓. The gradient says the temperature rises moving in $+x$ and falls moving in $+y$. Freezing one input turns each partial into the one-variable rule you already know.

### Retention Anchors

**Decision triggers**

- A division of two differentiable pieces with a nonzero bottom at the point calls for the quotient rule.
- A bare $\dfrac1g$ calls for the reciprocal rule alone, with no product rule needed.
- If the fraction simplifies first, as with $\dfrac{x^5}{x^2}$, do that and use the quotient rule as a check.
- Before any algebra, write $f,\ g,\ f',\ g'$ in a column.
- With two inputs, freeze the other variable and run the same rule.

**Invariants**

- The top is always $f'g-fg'$ (low d-high minus high d-low). The bottom is always the **entire** $g$, squared.
- $\left(\dfrac1g\right)'=-\dfrac{g'}{g^2}$. A growing bottom shrinks the fraction, hence the minus sign.
- The result is valid only where $g\neq0$ in the **original** expression.
- Every correct answer passes one numeric secant slope.

**Error traps**

| Trap | Symptom | Fix |
| --- | --- | --- |
| $f'/g'$ | Wrong degree, e.g. $\frac52x^3$ for $x^5/x^2$ | Test on $x^5/x^2$ and use the rule |
| $fg'-f'g$ order | Sign is flipped, e.g. $-3x^2$ | Check against a falling function like $1/x$ |
| Minus not distributed | Missing sign on the second term of $f g'$ | Put $f\,g'$ in parentheses before expanding |
| Squaring only part of $g$ | Wrong bottom | Square the whole $g$, written $(\ldots)^2$ |
| Cancelling terms across a sum | Impossible "simplifications" | Cancel only common **factors** |
| Quoting the domain from the simplified result | Claims the point $x=0$ works for $x^5/x^2$ | Read the domain off the original $g$ |
