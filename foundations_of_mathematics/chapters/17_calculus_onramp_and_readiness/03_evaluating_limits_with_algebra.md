## Evaluating Limits with Algebra

### Advance Organizer

**Goal:** Evaluate a limit by first trying substitution, then, if substitution fails in a specific way, rewriting the expression so that substitution works. You will also justify every step.

**What you already have:**

- From *The Difference Quotient*: $\frac{f(x+h)-f(x)}{h}$ is the average rate of change of $f$ over a gap of width $h$.
- From *Limits as Approach*: $\lim_{x\to a} f(x)$ is the number the outputs get close to as $x$ gets close to $a$, whether or not $x$ ever equals $a$.
- From earlier chapters: factoring trinomials, cancelling common *factors*, and excluded values.

**New ideas in this unit (three):**

1. **Substitution when continuous:** if a function has no break at $a$, the limit is just the value there.
2. **Indeterminate form $0/0$:** a substitution result that does not tell you the answer.
3. **Rewrite before substituting:** replace the expression with an equal one that has no problem at $a$.

**Use this when:** you are asked for $\lim_{x\to a}$ of a fraction and plugging in $a$ makes the bottom $0$.

> [!question] Entry Prediction  
> A student evaluates $\lim_{x\to 2}\dfrac{x^2+x-6}{x-2}$ by substituting $x=2$ and gets $\dfrac{0}{0}$. Which conclusion is justified?  
> (a) The limit is $0$. (b) The limit is $1$. (c) The limit does not exist. (d) Nothing can be concluded yet.

> [!check]- Answer & Why  
> **(d).** The symbol $\frac00$ is not a number, so it cannot be the limit, and it cannot be $0$ or $1$ either (see below). It also does not prove the limit fails to exist. It only says that *this way of computing* has stalled. Outputs near $x=2$ can still settle on a number, and the rest of the unit shows how to find it.

---

### Conceptual Why + Worked Example

#### Step 0: When plain substitution is enough

A function is **continuous** at $a$ if its graph has no break there, meaning the limit at $a$ equals the value at $a$. If $f$ is continuous at $a$, then

$$
\lim_{x\to a} f(x)=f(a).
$$

Polynomials are continuous everywhere. A fraction of polynomials is continuous wherever its denominator is not $0$ (those are its allowed inputs).

*Example:* $\lim_{x\to 2}\dfrac{x^2+1}{x+1}$. The denominator at $2$ is $3\ne 0$, so substitute: $\dfrac{4+1}{3}=\dfrac53$.

#### Step 1: Why $0/0$ is "indeterminate"

Division is the inverse of multiplication, so $\frac{0}{0}=q$ would mean $0\cdot q=0$. Every number $q$ satisfies that, so there is no single answer. Compare $\frac{5}{0}=q$, which would need $0\cdot q=5$ (impossible for every $q$). Both are unusable, but for different reasons.

The same thing shows up in limits. Each of these looks like $\frac00$ at $x=0$, yet they behave differently:

| Expression | Simplifies (for $x\neq 0$) to | $\lim_{x\to 0}$ |
| --- | --- | --- |
| $\dfrac{x^2}{x}$ | $x$ | $0$ |
| $\dfrac{x}{x}$ | $1$ | $1$ |
| $\dfrac{3x}{x}$ | $3$ | $3$ |

So "$\frac00$ equals $0$" and "$\frac00$ equals $1$" are both wrong. The top and bottom are both heading to $0$, and the answer depends on *how fast* each one does so. The form alone cannot tell you.

#### Step 2: What the graph looks like

For $x\neq 2$, $\dfrac{x^2+x-6}{x-2}$ equals $x+3$. At $x=2$ the original is undefined, so its graph is the line $y=x+3$ with a single point removed (a hole).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 240" width="340" height="240" role="img" aria-label="(svg_diagram) Graph of y = (x^2 + x - 6)/(x - 2): the line y = x + 3 with a hole at (2, 5)">  
 <title>(svg_diagram) Line y = x + 3 with a hole at (2, 5)</title>  
 <line x1="30" y1="210" x2="320" y2="210" stroke="currentColor" stroke-width="1" />  
 <line x1="85" y1="215" x2="85" y2="15" stroke="currentColor" stroke-width="1" />  
 <line x1="40" y1="162" x2="169.7" y2="92.8" stroke="currentColor" stroke-width="2.5" />  
 <line x1="180.3" y1="87.2" x2="265" y2="42" stroke="currentColor" stroke-width="2.5" />  
 <circle cx="175" cy="90" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="85" y1="90" x2="169" y2="90" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <line x1="175" y1="96" x2="175" y2="210" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <text x="62" y="94" font-size="12" fill="currentColor">5</text>  
 <text x="171" y="226" font-size="12" fill="currentColor">2</text>  
 <text x="190" y="80" font-size="12" fill="currentColor">hole at (2, 5)</text>  
 <text x="225" y="30" font-size="12" fill="currentColor">y = x + 3</text>  
 <text x="322" y="214" font-size="12" fill="currentColor">x</text>  
 <text x="90" y="22" font-size="12" fill="currentColor">y</text>  
</svg>

The outputs approach $5$ from both sides even though nothing sits at $x=2$. This is the same fact as "limit versus value" from the previous unit.

#### The procedure

```mermaid
flowchart TD
  A["Substitute x = a"] --> B{"What comes out?"}
  B -->|"a number"| C["Done: the limit is that number"]
  B -->|"nonzero / 0"| D["Substitution cannot help: no finite limit, check one-sided behavior"]
  B -->|"0 / 0"| E["Rewrite: an equal expression for every x not equal to a"]
  E --> F["Substitute a into the rewritten expression"]
  F --> G["Check with a table of nearby x values"]
```

#### Worked example (every line has its reason)

**Find** $\displaystyle\lim_{x\to 2}\frac{x^2+x-6}{x-2}$.

1. **Substitute.** Numerator: $4+2-6=0$. Denominator: $2-2=0$. We get $\frac00$.  
   *Reason: a fraction of polynomials is continuous only where its denominator is nonzero, and here it is zero, so substitution cannot be trusted. Because the result is $\frac00$, we need to rewrite.*
2. **Factor the numerator.** $x^2+x-6=(x+3)(x-2)$.  
   *Reason: sum-product pattern. We need two numbers with product $-6$ and sum $1$, namely $3$ and $-2$. Factoring is reverse expansion, and the factor $(x-2)$ matches the denominator, as it must when the numerator is $0$ at $x=2$ (factor theorem).*
3. **Rewrite.** $\dfrac{(x+3)(x-2)}{x-2}=x+3$ for all $x\ne 2$.  
   *Reason: cancel the common **factor** $(x-2)$. This is legal only when $x-2\neq 0$, which is exactly the "$x\neq 2$" condition.*
4. **Take the limit of the rewritten form.** $\displaystyle\lim_{x\to2}(x+3)=5$.  
   *Reason: the two expressions agree at every $x\neq 2$, and a limit looks only at $x$ near $2$, never at $2$ itself, so they have the same limit. $x+3$ is a polynomial, hence continuous, so substitute.*
5. **Verify with a table.** At $x=1.9$: $\frac{3.61+1.9-6}{-0.1}=4.9$. At $x=2.1$: $\frac{4.41+2.1-6}{0.1}=5.1$.  
   *Reason: values on both sides close in on $5$, matching the algebra.*

**Answer:** $5$.

---

### Faded Example

**Find** $\displaystyle\lim_{x\to -1}\frac{x^2-x-2}{x+1}$. Fill in each blank.

1. Substitute $x=-1$: numerator $=$ ____, denominator $=$ ____. The form is ____.
2. Factor the numerator: two numbers with product $-2$ and sum $-1$ give $x^2-x-2=$ ________.
3. Rewrite: the expression equals ________ for all $x\neq$ ____.
4. Limit: $\displaystyle\lim_{x\to -1}(\text{rewritten form})=$ ____.
5. Table check: find the output at $x=-0.9$ and at $x=-1.1$.

> [!question] Fill in steps 1 to 5, with a reason beside each.

> [!check]- Answer & Why
>
> 1. Numerator $1+1-2=0$; denominator $-1+1=0$. The form is $\frac00$, so we must rewrite.
> 2. $x^2-x-2=(x-2)(x+1)$, since $-2\cdot 1=-2$ and $-2+1=-1$.
> 3. $\dfrac{(x-2)(x+1)}{x+1}=x-2$ for all $x\neq -1$. Only the common *factor* $(x+1)$ cancels, and only when it is nonzero.
> 4. $\displaystyle\lim_{x\to-1}(x-2)=-3$ (polynomial, so substitute).
> 5. At $x=-0.9$: $\frac{0.81+0.9-2}{0.1}=-2.9$. At $x=-1.1$: $\frac{1.21+1.1-2}{-0.1}=-3.1$. Both sides head to $-3$, which confirms the algebra.
>
> The reason you can substitute into $x-2$ but not into the original is that the rewritten form has no division by zero at $x=-1$.

---

### Boundary Conditions & Failure Modes

**1. Not every $0/0$ has a limit.** Consider $\dfrac{x}{|x|}$ at $x=0$. Substitution gives $\frac00$. For $x>0$ the expression is $1$, and for $x<0$ it is $-1$. The one-sided limits disagree, so $\lim_{x\to0}$ does not exist. The form $\frac00$ never promises a number.

**2. The form must really be $0/0$.** For $\lim_{x\to 2}\dfrac{x+1}{x-2}$, substitution gives $\frac{3}{0}$. No factor cancels, and rewriting cannot rescue it. The outputs grow without bound in size, with opposite signs on the two sides, so there is no finite limit.

**3. Cancel factors, never terms.** In $\dfrac{x^2+x-6}{x-2}$, you cannot cancel the "$x$" in $x^2$ against the "$x$" in $x-2$, because those are parts of *sums*. Only whole multiplied pieces cancel.

**4. A rewrite may need to be repeated.** Sometimes the answer after one rewrite is still $\frac00$ (for example, when a squared factor is involved), so test substitution again and, if it fails, rewrite again. Also, a limit can come out as $0$ *after* rewriting. For $\lim_{x\to2}\dfrac{x^2-4x+4}{x^2-4}$, we get $\frac{(x-2)^2}{(x-2)(x+2)}=\frac{x-2}{x+2}\to\frac04=0$. The $0$ comes from the algebra, not from the $\frac00$.

**5. Factoring is not the only legal rewrite.** Any expression that equals the original for all $x\ne a$ is valid. For $\lim_{x\to 9}\dfrac{\sqrt{x}-3}{x-9}$, multiply top and bottom by the conjugate $\sqrt x+3$ (multiplying by $1$). The top becomes $x-9$, so the fraction is $\dfrac{1}{\sqrt x+3}$ for $x\neq 9$, and the limit is $\dfrac16$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] **Unassisted problem.** Evaluate $\displaystyle\lim_{x\to 5}\frac{x^2-25}{x^2-3x-10}$. Write the reason beside each line and finish with a table check.

> [!check]- Answer & Why
>
> 1. Substitute: numerator $25-25=0$, denominator $25-15-10=0$. The form is $\frac00$, so rewrite.
> 2. Factor: $x^2-25=(x-5)(x+5)$ (difference of squares). $x^2-3x-10=(x-5)(x+2)$ (product $-10$, sum $-3$ gives $-5$ and $2$).
> 3. Rewrite: $\dfrac{(x-5)(x+5)}{(x-5)(x+2)}=\dfrac{x+5}{x+2}$ for $x\neq 5$. Cancelling the common factor $(x-5)$ is legal when $x-5\ne0$.
> 4. Substitute into the rewritten form, which is continuous at $5$ because its denominator is $7\neq 0$: $\dfrac{10}{7}$.
> 5. Check: at $x=5.1$, $\frac{1.01}{0.71}\approx1.42$, and $\frac{10}{7}\approx 1.43$.
>
> **Answer:** $\dfrac{10}{7}$.

> [!question] **Transfer.** The difference quotient of $f(x)=x^2$ between $x=3$ and $x=3+h$ is $\dfrac{(3+h)^2-9}{h}$. Evaluate $\displaystyle\lim_{h\to 0}\dfrac{(3+h)^2-9}{h}$. The variable is now $h$ and the approach value is $0$. Also explain why "the top is $0$ at $h=0$, so the answer is $0$" is wrong.

> [!check]- Answer & Why
>
> 1. Substitute $h=0$: top $=(3)^2-9=0$, bottom $=0$. The form is $\frac00$, so rewrite.
> 2. Expand the top: $(3+h)^2-9=9+6h+h^2-9=6h+h^2$ (square of a binomial).
> 3. Factor out the common factor $h$: $\dfrac{h(6+h)}{h}=6+h$ for $h\neq 0$.
> 4. $\displaystyle\lim_{h\to0}(6+h)=6$ (polynomial, so substitute).
>
> **Answer:** $6$. The claim "top is $0$ so the answer is $0$" ignores that the bottom is also $0$. The top shrinks like $6h$ and the bottom shrinks like $h$, so their ratio settles at $6$, not $0$. This is the same "how fast" idea from the table of $\frac{x^2}{x}$, $\frac{x}{x}$, $\frac{3x}{x}$.

---

### Retention Anchors

**Decision triggers**

- Always try substitution first.
- A number comes out: you are done. A nonzero number over $0$ comes out: no finite limit, so look at the two sides separately. $\frac00$ comes out: rewrite, then substitute again.

**Invariants (what must stay true)**

- The rewritten expression equals the original for every $x\neq a$. This is the only reason the limits agree.
- A limit never uses the value at $x=a$, so removing a point (a hole) does not change it.
- Every cancellation is of a **factor**, and every cancelled factor is nonzero for $x\ne a$.

**Common error traps**

- Writing "$\frac00=0$" or "$\frac00=1$". It is neither, and the examples $\frac{3x}{x}$ and $\frac{x^2}{x}$ show why.
- Cancelling terms inside a sum instead of factors.
- Concluding "limit does not exist" just because the form is $\frac00$ (it only means substitution stalled).
- Skipping the justification that the rewrite is equal for $x\ne a$.
- Forgetting a final table check of values on both sides of $a$.

**Looking ahead:** The next unit takes difference quotients like the one in your transfer problem and lets the gap $h$ shrink in order to compare secant lines with something closer to a single line at a point.
