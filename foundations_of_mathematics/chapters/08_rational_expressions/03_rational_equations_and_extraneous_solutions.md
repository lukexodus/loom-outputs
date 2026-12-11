## Rational Equations and Extraneous Solutions

### Advance Organizer

**Where you are.** This unit sits in Chapter 8 (Rational Expressions). A **rational equation** is an equation where the unknown appears in at least one denominator, such as $\frac{6}{x}=3$.

**What you already have.**

- *Arithmetic with Rational Expressions (ch08.it02):* fractions can be rewritten over a common denominator, and only factors, never terms, can be cancelled.
- *Solving Linear Equations (ch03.it02):* you isolate the unknown by undoing operations from the outside in.

**The problem this unit solves.** Fractions make an equation awkward to solve. There is a legal-looking move that removes them all at once: multiply both sides by the least common denominator (LCD). This is called **clearing denominators**. But the equation you get afterwards can hand you answers that the original equation refuses. Such an answer is an **extraneous solution** ("extraneous" means "coming from outside"). A value the algebra produces but that you have not yet confirmed is called a **candidate**.

**Spiral links.**

- *Moves That Preserve Solutions (ch03.it01)* explains why the problem happens. A move is only safe if you can reverse it.
- *The Zero Product Property (ch07.it05)* will finish the solving for us.

**Scope.** In this unit the cleared equation is always linear or can be solved by factoring.

> [!question] Entry Prediction  
> Solve $\frac{x^2}{x-3}=\dfrac{9}{x-3}$ by multiplying both sides by $x-3$. That gives $x^2=9$. Two numbers satisfy $x^2=9$: $3$ (because $3\cdot 3=9$) and $-3$ (because $(-3)(-3)=9$).
>
> **Commit to a prediction before reading on:** will *both* numbers work when you put them back into the *original* equation? If not, which one fails, and why?

> [!check]- Answer & Why  
> Only $-3$ works. Substituting $x=3$ makes the denominator $x-3$ equal to $0$, so the original equation says $\frac{9}{0}=\frac{9}{0}$, which is meaningless because division by zero is undefined. Substituting $x=-3$ gives $\frac{9}{-6}=\frac{9}{-6}$, which is true. The number $3$ appeared because we multiplied by $x-3$, an expression that equals $0$ at $x=3$. The rest of this unit explains why that matters and how to catch it.

### Concrete-to-Abstract Model

**Case A: a safe clearing.** Solve $\frac{6}{x}=3$.

1. Excluded value: $x\neq 0$, since $x=0$ would put $0$ in a denominator.
2. Multiply both sides by $x$: $x\cdot\frac{6}{x}=3\cdot x$, so $6=3x$.
3. Divide both sides by $3$: $x=2$.
4. Verify by substitution: $\frac{6}{2}=3$ ✓.

This was safe because, for every allowed $x$, the multiplier $x$ is not zero. You can undo the multiplication by dividing by $x$, so each step is reversible.

**Case B: the trouble case.** Here is the entry-prediction equation, tested at three values of $x$.

| $x$ | Original: $\frac{x^2}{x-3}=\frac{9}{x-3}$ | Cleared: $x^2=9$ |
| --- | --- | --- |
| $-3$ | $\frac{9}{-6}=\frac{9}{-6}$: **true** | $9=9$: **true** |
| $3$ | **undefined** (denominator is $0$) | $9=9$: **true** |
| $0$ | $0=-3$: **false** | $0=9$: **false** |

The two equations agree at $-3$ and at $0$. They disagree only at $x=3$, the one value where the multiplier $x-3$ is zero. Multiplying both sides by $0$ turns *anything* into $0=0$, so the cleared equation can be true at a value where the original equation says nothing.

**The structure of the method:**

```mermaid
flowchart TD
  A["Original equation with fractions"] --> B["Step 0: list excluded values (any denominator = 0)"]
  B --> C["Find the LCD of all denominators"]
  C --> D["Multiply both sides by the LCD (clearing denominators)"]
  D --> E["Cleared equation: no fractions"]
  E --> F["Solve it: linear, or factor + zero product property"]
  F --> G["Candidates"]
  G --> H{"Does a candidate equal an excluded value?"}
  H -->|Yes| I["Extraneous: reject"]
  H -->|No| J["Genuine solution of the original equation"]
  D -. "only risky step: the LCD is 0 at excluded values" .-> I
```

**The invariant.** For every value of $x$ that is *not* excluded, the LCD is nonzero, so the original and cleared equations are true or false *together*. Therefore:

$$
\text{solutions of the original} \;=\; \text{candidates} \;-\; \text{excluded values}.
$$

An extraneous solution is a candidate that equals an excluded value. It is the one place where the cleared equation can be true while the original equation is undefined.

### Worked → Faded Practice + Misconception Repair

**Worked example.** Solve $\dfrac{x}{x-3}-\dfrac{1}{x}=\dfrac{3}{x(x-3)}$.

| # | Work | Reason |
| --- | --- | --- |
| 0 | $x\neq 0,\ x\neq 3$ | Excluded values: each makes a denominator $0$. Written *before* any algebra. |
| 1 | LCD $=x(x-3)$ | Every denominator ($x-3$, $x$, $x(x-3)$) divides into it. |
| 2 | $x(x-3)\cdot\frac{x}{x-3}-x(x-3)\cdot\frac{1}{x}=x(x-3)\cdot\frac{3}{x(x-3)}$ | Same operation on both sides, distributed to each term. This is the clearing step. |
| 3 | $x\cdot x-(x-3)\cdot 1=3$ | Each denominator cancels its matching *factor* in the LCD. |
| 4 | $x^2-x+3=3$ | Expand, distributing the minus sign over $(x-3)$. |
| 5 | $x^2-x=0$ | Subtract $3$ from both sides. |
| 6 | $x(x-1)=0$ | Factor out the common factor $x$. |
| 7 | $x=0$ or $x=1$ | Zero product property. These are the candidates. |
| 8 | $x=0$ matches line 0: **extraneous, reject**. $x=1$ is not excluded: **keep**. | Compare candidates with the excluded values. |
| 9 | At $x=1$: left side $=\frac{1}{-2}-\frac{1}{1}=-\frac{3}{2}$; right side $=\frac{3}{1\cdot(-2)}=-\frac{3}{2}$ ✓ | Verification by substitution. |

**Which step introduced $x=0$?** Line 2. We multiplied by $x(x-3)$, which is $0$ at $x=0$. At $x=0$, line 3 reads $0-(-3)=3$, which is true, even though the original equation is undefined there. Solution set: $\{1\}$.

> [!question] Faded Step: you finish it  
> Solve $\dfrac{x}{x-1}-\dfrac{2}{x+1}=\dfrac{2}{x^2-1}$.
>
> **Given:**
>
> - Line 0: $x\neq 1,\ x\neq -1$, because $x^2-1=(x-1)(x+1)$.
> - LCD: $(x-1)(x+1)$.
> - Cleared equation: $x(x+1)-2(x-1)=2$.
>
> **Your job:**
>
> 1. Expand and simplify until $0$ is on one side.
> 2. Factor and use the zero product property.
> 3. Compare the candidates with line 0.
> 4. Verify any survivor in the original equation.

> [!check]- Answer & Why  
> Expand: $x^2+x-2x+2=2$, so $x^2-x+2=2$, so $x^2-x=0$. Factor: $x(x-1)=0$, so the candidates are $x=0$ and $x=1$.
>
> $x=1$ is excluded, so it is extraneous. The multiplier $(x-1)(x+1)$ is $0$ there, and the cleared equation is true at $x=1$ ($1\cdot2-0=2$) even though the original is undefined.
>
> $x=0$ is not excluded. Verify: left side $\frac{0}{-1}-\frac{2}{1}=-2$, right side $\frac{2}{0-1}=-2$ ✓. Solution set: $\{0\}$.
>
> The reason to compare with line 0 *first* is that it is quick and decides every candidate. Substitution then confirms that the arithmetic was right.

**Misconception to refute: "Every value the algebra produces is a solution."**

*Why it feels true.* In earlier linear equations every legal-looking step led to an answer that verified. Each step also looks legal here, because we did "the same thing to both sides."

*Counterexample.* Solve $\frac{1}{x-2}+\frac{1}{x+2}=\frac{4}{x^2-4}$. Multiplying both sides by $(x-2)(x+2)$ gives $(x+2)+(x-2)=4$, so $2x=4$ and $x=2$. But $x=2$ makes $x-2$ equal to $0$. The algebra produced a value, and the equation has **no solutions at all**. One counterexample refutes "every value."

*Repair.* A value the algebra produces is only a *candidate*. "Same operation on both sides" keeps solutions only if the operation is reversible. Multiplying by a number or expression that is never $0$ is reversible, but multiplying by an expression that can be $0$ is not, because undoing it would mean dividing by zero.

*Guard against over-correcting.* Do not throw away every candidate. Reject only a candidate that equals an excluded value. The others survive, as $x=1$ and $x=0$ did above.

### Exit Check (Production & Transfer)

> [!question] Part A: Causal explanation  
> A classmate says: "Multiplying both sides by $5$ is fine, so multiplying both sides by $x-3$ is fine too."
>
> In two or three sentences, explain what is wrong with this reasoning. Use the word *reversible*. Then name the one line of the worked example where the extraneous candidate $x=0$ entered.

> [!check]- Answer & Why  
> Multiplying by $5$ can always be undone by dividing by $5$, so it preserves the solution set. Multiplying by $x-3$ is reversible only where $x-3\neq0$. At $x=3$ it multiplies both sides by $0$, which cannot be undone (that would require dividing by zero), and it makes the cleared equation true whatever the original says.
>
> In the worked example, the candidate $x=0$ entered on line 2, when both sides were multiplied by $x(x-3)$, an expression that is $0$ at $x=0$.
>
> The key point is that the problem lives in the *multiplier*, not in the later solving steps.

> [!question] Part B: Novel application  
> Solve $\dfrac{x}{x-2}+\dfrac{3}{x+2}=\dfrac{8}{x^2-4}$.
>
> Write down the excluded values first. Then name each candidate and state whether it stays or is rejected.

> [!check]- Answer & Why  
> Excluded values: $x\neq 2$ and $x\neq -2$, since $x^2-4=(x-2)(x+2)$. The LCD is $(x-2)(x+2)$.
>
> Clear the denominators: $x(x+2)+3(x-2)=8$. Expand: $x^2+2x+3x-6=8$, so $x^2+5x-14=0$. Factor: $(x+7)(x-2)=0$, so the candidates are $x=-7$ and $x=2$.
>
> $x=2$ equals an excluded value, so it is **extraneous: reject**. $x=-7$ is not excluded, so it **stays**. Verify: left side $\frac{-7}{-9}+\frac{3}{-5}=\frac{7}{9}-\frac{3}{5}=\frac{8}{45}$, and right side $\frac{8}{49-4}=\frac{8}{45}$ ✓. Solution set: $\{-7\}$.
>
> This problem has two candidates, and exactly one is rejected. This shows that screening is a decision for each candidate, not an automatic "throw out everything."

### Retention Anchors

**Core primitives**

- **Excluded value:** a value of the unknown that makes some denominator $0$. List these *before* doing algebra.
- **Clearing denominators:** multiplying both sides by the LCD so every fraction disappears.
- **Candidate:** a value produced by the cleared equation, not yet confirmed.
- **Extraneous solution:** a candidate that fails the original equation, because it is an excluded value.

**Causal edges**

- Multiply by the LCD → no fractions → familiar tools (linear solving, factoring plus zero product) apply.
- The LCD is $0$ at an excluded value → the multiplication cannot be reversed there → the cleared equation may be true where the original is undefined.
- Candidate equals an excluded value → extraneous → reject. Candidate is not excluded → it is a genuine solution.

**Boundary conditions**

- Extraneous solutions arise from multiplying by an expression that can be zero, here the LCD. Adding or subtracting the same quantity on both sides stays reversible.
- All candidates can be extraneous (no solution at all, as in the counterexample), or none can be.
- Substitution into the original equation remains the final safeguard against arithmetic slips.
- The only cleared equations used here were linear or factorable. Unit ch09.it01 (Completing the Square in Quadratics and Nonlinear Equations) will extend your tools for harder cleared equations.
