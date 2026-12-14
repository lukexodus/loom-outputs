## Solving equations: the zero-product property and systems of two equations

### Advance Organizer

**Goal.** By the end you can solve these two systems by hand and prove each answer is right:

$$
\{x^2-1=0,\;\; y=2x\} \qquad\text{and}\qquad \{2x=\lambda,\;\; 2y=2\lambda,\;\; x+2y=5\}
$$

**Words used in this unit**

| Term | Plain meaning | Example |
| --- | --- | --- |
| Unknown | A letter standing for a number you want to find. $\lambda$ ("lambda") is a Greek letter used as just another unknown. | $x$, $y$, $\lambda$ |
| Equation | A claim that two expressions are equal. It can be true or false. | $y=2x$ |
| System | Several equations that must **all be true at once**. | the braces $\{\dots\}$ above |
| Solution | One value for every unknown that makes every equation true. | a pair $(x,y)$ |
| Candidate | A possible solution you have not yet checked. |  |

All numbers here are ordinary real numbers (integers, fractions, decimals, roots).

**Refreshers**

- **Factoring and completing the square (ch00.it04):** you can rewrite a quadratic as a product such as $x^2-1=(x-1)(x+1)$, and completing the square gives $x=\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$ for $ax^2+bx+c=0$ with $a\neq0$.
- **Isolating an unknown:** doing the same allowed operation to both sides turns $2y=6$ into $y=3$.

**When to use this.** Use it whenever a question asks "which values make all of these conditions true?" Calculus will produce such questions often, and the calculus is only half finished until you solve them.

> [!question] Entry Prediction
>
> 1. A student solves $x^2=3x$ by dividing both sides by $x$ and gets $x=3$. Is anything wrong?
> 2. The pair $(1,5)$ makes $x^2-1=0$ true. Is it a solution of $\{x^2-1=0,\;y=2x\}$?

> [!check]- Answer & Why
>
> 1. **A solution is lost.** $x=0$ also works, because $0^2=0$ and $3\cdot 0=0$. Dividing by $x$ silently assumed $x\neq 0$.
> 2. **No.** It needs $y=2x$ too, but $5\neq 2$. Passing one equation is not enough.

---

### Conceptual Why + Worked Example

#### Idea 1: the zero-product property

**If $a\cdot b=0$, then $a=0$ or $b=0$** (possibly both).

**Why it is true.** There are two cases. Either $a=0$, and we are done, or $a\neq 0$. In the second case dividing by $a$ is allowed:

$$
a\cdot b=0 \;\Rightarrow\; b=\frac{0}{a}=0
$$

So at least one factor must be zero. This turns one hard equation into two easier ones, which we call **branches**.

**Concrete instance.**

| Step | Work | Why |
| --- | --- | --- |
| 1 | $x^2=3x$ | Start. |
| 2 | $x^2-3x=0$ | Subtract $3x$ so one side is $0$. |
| 3 | $x(x-3)=0$ | Factor out the common $x$. |
| 4 | $x=0$ **or** $x-3=0$ | Zero-product property. |
| 5 | $x=0$ or $x=3$ | Solve each branch. |
| 6 | $0=0$ ✓ and $9=9$ ✓ | Check in the original equation. |

**When factoring is not obvious, use the quadratic formula.** For $2x^2+3x-2=0$ we have $a=2$, $b=3$, $c=-2$:

$$
x=\frac{-3\pm\sqrt{9-4(2)(-2)}}{4}=\frac{-3\pm\sqrt{25}}{4}=\frac{-3\pm 5}{4}
$$

So $x=\tfrac12$ or $x=-2$. Check: $2(\tfrac14)+\tfrac32-2=0$ ✓ and $8-6-2=0$ ✓.

#### Idea 2: substitution (Worked Example A)

If one equation says $y$ equals some expression, you may write that expression wherever $y$ appears, because the two name the same number.

**Solve $\{x^2-1=0,\;\; y=2x\}$.**

| Step | Work | Why |
| --- | --- | --- |
| 1 | $(x-1)(x+1)=0$ | Difference of squares makes a product equal to $0$. |
| 2 | $x=1$ or $x=-1$ | Zero-product property gives two branches. |
| 3 | Branch $x=1$: $y=2(1)=2$ | Substitute into the second equation. |
| 4 | Branch $x=-1$: $y=2(-1)=-2$ | Each branch keeps its **own** $y$. |
| 5 | $(1,2)$: $1-1=0$ ✓, $2=2\cdot1$ ✓ | Check **every** equation. |
| 6 | $(-1,-2)$: $1-1=0$ ✓, $-2=2\cdot(-1)$ ✓ | Check the other candidate too. |

**Solutions: $(1,2)$ and $(-1,-2)$.**

**The picture.** Each equation is a condition that selects a set of points. $x^2-1=0$ selects two vertical lines, and $y=2x$ selects one slanted line. A solution is a point lying on **both** sets.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 320" width="100%" style="max-width:400px" role="img">  
<title>(svg_diagram) Solutions of the system are the crossing points of the two conditions</title>  
<line x1="20" y1="160" x2="360" y2="160" stroke="currentColor" stroke-width="1" />  
<line x1="180" y1="10" x2="180" y2="310" stroke="currentColor" stroke-width="1" />  
<text x="364" y="164" font-size="13" fill="currentColor">x</text>  
<text x="186" y="18" font-size="13" fill="currentColor">y</text>  
<line x1="240" y1="10" x2="240" y2="310" stroke="`#3b82f6`" stroke-width="2" />  
<line x1="120" y1="10" x2="120" y2="310" stroke="`#3b82f6`" stroke-width="2" />  
<line x1="96" y1="300" x2="264" y2="20" stroke="`#f59e0b`" stroke-width="2" />  
<circle cx="240" cy="60" r="5" fill="`#10b981`" />  
<circle cx="120" cy="260" r="5" fill="`#10b981`" />  
<circle cx="240" cy="260" r="5" fill="none" stroke="`#ef4444`" stroke-width="2" />  
<text x="248" y="64" font-size="12" fill="currentColor">(1, 2) solution</text>  
<text x="24" y="264" font-size="12" fill="currentColor">(−1, −2) solution</text>  
<text x="248" y="264" font-size="12" fill="currentColor">(1, −2) fails y = 2x</text>  
<text x="244" y="300" font-size="12" fill="`#3b82f6`">x = 1</text>  
<text x="70" y="22" font-size="12" fill="`#3b82f6`">x = −1</text>  
<text x="270" y="26" font-size="12" fill="`#f59e0b`">y = 2x</text>  
</svg>

**Run the check as code.** `and` demands that every condition be true, just as a system does.

```python
def is_solution(x, y):
    return x**2 - 1 == 0 and y == 2*x

for point in [(1, 2), (-1, -2), (1, -2), (3, 6)]:
    print(point, is_solution(*point))
# (1, 2) True
# (-1, -2) True
# (1, -2) False   passes only the first equation
# (3, 6) False    passes only the second equation
```

#### Idea 3: elimination (Worked Example B)

**Elimination** adds or subtracts equations so that one unknown cancels. It is valid because if $A=B$ and $C=D$, then $A-C$ and $B-D$ are equal amounts. You may also multiply both sides of an equation by any nonzero number.

**Solve $\{2x=\lambda,\;\; 2y=2\lambda,\;\; x+2y=5\}$.** Three unknowns and three equations use the same moves as two.

| Step | Work | Why |
| --- | --- | --- |
| 1 | (E1) $2x=\lambda$, (E2) $2y=2\lambda$, (E3) $x+2y=5$ | Label the originals. |
| 2 | $2\times$E1: $4x=2\lambda$ | Make the $\lambda$ terms match. |
| 3 | Subtract E2: $4x-2y=0$ | $\lambda$ is eliminated. |
| 4 | $y=2x$ | Isolate $y$. |
| 5 | $x+2(2x)=5$, so $x=1$ | Substitute into E3. |
| 6 | $y=2$, then $\lambda=2x=2$ | Recover **every** unknown. |
| 7 | $2=2$ ✓, $4=4$ ✓, $1+4=5$ ✓ | Check E1, E2 and E3. |

**Solution: $(x,y,\lambda)=(1,2,2)$.**

Substitution gets there too: E2 gives $\lambda=y$, so E1 becomes $2x=y$. Choose whichever method creates less arithmetic.

**Why this system matters later.** In Physics 02 and Machine Learning you will look for the smallest or largest value of a quantity. This system finds the smallest $x^2+y^2$ among points obeying $x+2y=5$. You can spot-check that with arithmetic:

| Point with $x+2y=5$ | $x^2+y^2$ |
| --- | --- |
| $(-1,3)$ | $10$ |
| $(1,2)$ | $\mathbf{5}$ |
| $(3,1)$ | $10$ |

Three points illustrate the claim but do not prove it. A later tool called the **gradient** (not needed yet) will explain where E1 and E2 come from.

Substitution is also composition, which you already know. Putting $y=h(x)=2x$ into $g(x,y)=x+2y$ gives $g(x,h(x))=5x$. The **multivariable chain rule**, later in the course, describes how such composed quantities change.

#### The whole procedure

```mermaid
flowchart TD
    A["Label every original equation"] --> B{"Can you get product = 0?"}
    B -- "yes" --> C["Open one branch per factor"]
    B -- "no" --> D["Substitute or eliminate"]
    C --> E{"All unknowns found in this branch?"}
    D --> E
    E -- "not yet" --> B
    E -- "yes" --> F{"Every original equation true?"}
    F -- "yes" --> G["Keep as a solution"]
    F -- "no" --> H["Reject the candidate"]
```

---

### Faded Example

**Solve $\{y=x-2,\;\; xy=3x\}$.** Fill in each blank before opening the key.

1. Move everything in the second equation to one side and factor: $x(\;\underline{\qquad}\;)=0$
2. The two branches are $\underline{\qquad}$ or $\underline{\qquad}$
3. First branch: substitute into $y=x-2$ to get the pair $\underline{\qquad}$
4. Second branch: substitute to get the pair $\underline{\qquad}$
5. Check both pairs in both equations: $\underline{\qquad}$

> [!question] Complete steps 1 to 5  
> Also say which solution disappears if you divide $xy=3x$ by $x$ at the start.

> [!check]- Answer & Why
>
> 1. $xy-3x=0$ becomes $x(y-3)=0$. The common factor is $x$.
> 2. $x=0$ or $y=3$. A product is zero only if a factor is zero.
> 3. $x=0$ gives $y=-2$, so $(0,-2)$.
> 4. $y=3$ gives $3=x-2$, so $x=5$ and the pair is $(5,3)$.
> 5. $(0,-2)$: $-2=0-2$ ✓ and $0=0$ ✓. $(5,3)$: $3=5-2$ ✓ and $15=15$ ✓.
>
> Dividing by $x$ gives only $y=3$, so **$(0,-2)$ is lost**.

---

### Boundary Conditions & Failure Modes

#### 1. Dividing by something that might be zero

Divide only by what you **know** is nonzero. Dividing by $2$ is safe. Dividing by $x$ is safe only after you have handled the case $x=0$ separately.

#### 2. The product must equal zero

From $(x-1)(x-2)=6$ you **cannot** conclude $x-1=6$. That guess gives $x=7$, but $6\cdot5=30$. Many pairs of numbers multiply to $6$. Instead, expand and move the $6$ across:

$$
x^2-3x-4=0 \;\Rightarrow\; (x-4)(x+1)=0 \;\Rightarrow\; x=4 \text{ or } x=-1
$$

#### 3. Some steps create false candidates

Solve $\sqrt{x+6}=x$, where $\sqrt{\;}$ means the non-negative root. Squaring gives $x^2-x-6=0$, so $x=3$ or $x=-2$.

- $x=3$: $\sqrt{9}=3$ ✓
- $x=-2$: $\sqrt{4}=2\neq-2$ ✗

Squaring hides the sign, so the check is part of the solution.

#### 4. There may be no solution, or endlessly many

| System | After elimination | Meaning |
| --- | --- | --- |
| $x+y=2,\;\;x+y=5$ | $0=3$ (false) | No solutions |
| $x+y=2,\;\;2x+2y=4$ | $0=0$ (always true) | Every pair with $x+y=2$ works |
| $x^2+1=0$ | A square cannot equal $-1$ | No real solutions |

#### 5. The number system matters

The zero-product property holds for real numbers. It can fail in fixed-width computer arithmetic: in unsigned 8-bit integers, $16\cdot16=256$ wraps around to $0$, although neither factor is $0$.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper without looking back. Verify every candidate in every equation.

> [!question] Problem 1  
> Solve $\{y=x+2,\;\; y=x^2\}$.

> [!check]- Answer & Why  
> Both right sides equal $y$, so substitute: $x^2=x+2$. Then $x^2-x-2=0$, which factors as $(x-2)(x+1)=0$. So $x=2$ or $x=-1$.
>
> The pairs are $(2,4)$ and $(-1,1)$.
>
> Checks: $4=2+2$ ✓ and $4=2^2$ ✓. $1=-1+2$ ✓ and $1=(-1)^2$ ✓.

> [!question] Problem 2  
> Solve $\{2x=3\lambda,\;\; 2y=\lambda,\;\; 3x+y=20\}$.

> [!check]- Answer & Why  
> The second equation gives $\lambda=2y$. The first then becomes $2x=6y$, so $x=3y$. The third becomes $9y+y=20$, so $y=2$, $x=6$ and $\lambda=4$.
>
> Checks: $12=12$ ✓, $4=4$ ✓, $18+2=20$ ✓.
>
> The unknown $\lambda$ was a helper linking the first two equations. You still report it and check it.

> [!question] Transfer: two products at once  
> Solve $\{x(y-1)=0,\;\; y(x-2)=0\}$. Then explain why $(0,1)$ is or is not a solution.

> [!check]- Answer & Why  
> Start with the first equation, which gives two branches.
>
> - **Branch $x=0$:** the second equation becomes $y(-2)=0$, so $y=0$. This gives $(0,0)$.
> - **Branch $y=1$:** the second equation becomes $1\cdot(x-2)=0$, so $x=2$. This gives $(2,1)$.
>
> Checks: $(0,0)$ gives $0=0$ and $0=0$ ✓. $(2,1)$ gives $2\cdot0=0$ and $1\cdot0=0$ ✓.
>
> $(0,1)$ is **not** a solution. It satisfies the first equation, but the second gives $1\cdot(0-2)=-2\neq0$. You cannot pick one factor from each equation without checking that the choices work together.

**Pass standard:** all three solved unaided, with no missing and no extra solutions. If you lost a solution, redo the Faded Example. If you gained one, revisit Worked Example A and check each branch separately.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A product equal to $0$ | Branch: each factor equals $0$ |
| The same factor on both sides | Move to one side and factor; do not cancel it |
| A quadratic that will not factor easily | Use the quadratic formula |
| An isolated unknown, such as $y=\dots$ | Substitute |
| Matching or easily matched terms | Eliminate |

**Invariants**

- A solution makes **all** original equations true at the same time.
- Every branch must be followed to the end, with its own values.

**Error traps**

- $x^2=3x \;\not\Rightarrow\;$ only $x=3$. You lost $x=0$.
- "It works in one equation" does not mean "it solves the system."
- A product equal to $6$ tells you nothing about either factor on its own.
