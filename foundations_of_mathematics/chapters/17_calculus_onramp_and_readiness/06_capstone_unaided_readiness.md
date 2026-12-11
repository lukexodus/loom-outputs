## Capstone: Unaided Readiness

### Advance Organizer

**Where you are:** This is the last unit of the curriculum. Every earlier unit taught one tool: factoring, clearing denominators, logarithms, limits. In each of those units the unit title told you which tool to use. A blank page gives no such hint.

**What this unit adds:** Two skills that make the tools usable on their own.

- **Choosing a method from structure** means deciding what to do by looking at the *shape* of a problem (where the unknown sits, what the last operation is, what breaks if you substitute) instead of at its chapter label.
- **Self-verification without references** means testing your own answer with a check that does not depend on an answer key, a worked solution, or a notes page.

**Tools you will need.** One sentence each:

| Earlier unit | Refresher |
| --- | --- |
| ch17.it04 From Secant to Tangent | The slope between two points on a curve becomes the tangent's slope as the second point slides toward the first. |
| ch17.it05 Accumulation and Area | Adding thinner and thinner rectangles gives an area as a limit. |
| ch16.it06 Random Variables and Expected Value | Expected value is the average of outcomes, each weighted by its probability. |
| ch14.it06 Inverse Trig and Trig Equations | To solve $\sin x = c$, undo with the inverse on its restricted domain, then use symmetry and period for all solutions. |
| ch13.it05 The Number e and the Natural Log | $e$ is the limit of ever-more-frequent compounding, and $\ln$ undoes $e^x$. |
| ch15.it04 Mathematical Induction | Prove a base case, then prove that each case forces the next. |
| ch15.it05 Contrapositive and Contradiction | Prove "if P then Q" by proving "if not Q then not P", or by showing that denying the claim leads to an impossibility. |
| ch05.it06 Counting a System's Solutions | Two lines meet once, never, or everywhere, depending on whether they intersect, are parallel, or coincide. |
| ch12.it01 Quadratic Functions and Optimization | The vertex of a parabola is its highest or lowest point. |

> [!question] Entry Prediction  
> You are handed a blank page with three unlabeled problems. Before reading on, predict which action a skilled solver takes **first**:  
> (a) start computing at once, (b) decide what kind of problem it is by looking at its shape, or (c) try to recall which chapter it came from.

> [!check]- Answer & Why  
> **(b).** Computing at once risks spending ten lines on the wrong method. Recalling the chapter fails because problems on a blank page carry no chapter label. Shape is always visible: where the unknown sits, what the last operation is, and what goes wrong under direct substitution. Those features point to a method, and reading them takes seconds.

### Concrete-to-Abstract Model

**Concrete case.** Here are three problems with no labels:

1. $x^2 - 5x + 6 = 0$
2. $\dfrac{x}{x-2} = \dfrac{2}{x-2} + 3$
3. $\displaystyle\lim_{h\to 0}\frac{(3+h)^2 - 9}{h}$

Each one answers three questions about its structure:

| Question | Problem 1 | Problem 2 | Problem 3 |
| --- | --- | --- | --- |
| Where is the unknown? | Inside a squared term, with a product-shaped sum | In a denominator | In a limit, with $h$ shrinking toward $0$ |
| What does the last operation say? | Something equals $0$, so a *product* can be examined | Fractions are added, then compared | A quotient: top divided by $h$ |
| What breaks under direct substitution? | Nothing, but substituting guesses is slow | $x = 2$ makes a denominator $0$ | $h = 0$ gives $\frac{0}{0}$ |
| **Method** | Factor, then zero product property | Clear denominators, then check excluded values | Rewrite first, then substitute |

Notice that you read each problem the way you read a composed function: peel off the outer layer, then the inner one.

**Representational model.** The table becomes a decision path, and every path ends in the same check.

```mermaid
flowchart TD
  A["Blank-page problem"] --> B["Read structure: where is the unknown, what is the last operation, what breaks under substitution"]
  B -->|"Zero on one side, factorable"| C["Factor, then zero product property"]
  B -->|"Unknown in a denominator"| D["Clear denominators, record excluded values"]
  B -->|"Substitution gives 0 over 0"| E["Rewrite and cancel a factor, then substitute"]
  B -->|"Unknown in an exponent"| F["Take logs, check the domain"]
  C --> G["Verify by a route that does not reuse your path"]
  D --> G
  E --> G
  F --> G
  G -->|"Check fails"| H["Return to the first line whose reason is invalid"]
  G -->|"Check passes"| I["Done"]
```

**Invariant.** The method is determined by structure, and an answer is trusted only after a check that is independent of how you found it.

### Worked → Faded Practice + Misconception Repair

**Worked example: Problem 2.**

*Choice:* The unknown sits in denominators, so I clear them. First I record the excluded value, $x \ne 2$, because I will multiply by $x-2$ and a zero multiplier would destroy information.

| Line | Reason |
| --- | --- |
| $x \ne 2$ | Excluded value: it makes a denominator $0$ |
| $x = 2 + 3(x-2)$ | Multiply both sides by $x-2$, which is nonzero under the line above |
| $x = 2 + 3x - 6$ | Distribute $3$ across the parentheses |
| $x = 3x - 4$ | Combine like terms |
| $-2x = -4$ | Subtract $3x$ from both sides |
| $x = 2$ | Divide both sides by $-2$ |

The candidate $x = 2$ is excluded by line 1, so it is an extraneous solution. **There is no solution.**

*Self-verification by a different route.* Starting from the original equation, subtract $\frac{2}{x-2}$ from both sides:

$$
\frac{x-2}{x-2} = 3 \quad\Rightarrow\quad 1 = 3 \quad (x \ne 2)
$$

This is a contradiction. The second route agrees with the first and shares none of its arithmetic.

> [!question] Faded Step  
> Complete Problem 3, filling in the missing reasons and lines.
>
| Line | Reason |
| --- | --- |
| Direct substitution gives $\frac00$ | Indeterminate form, so rewrite before substituting |
| $\dfrac{9 + 6h + h^2 - 9}{h}$ | Square the binomial |
| $\dfrac{6h + h^2}{h}$ | ? |
| ? | ? |
| ? | ? |
>
> Then check your result using a table of values at $h = 0.1$ and $h = 0.01$.

> [!check]- Answer & Why  
> Line 3 reason: combine like terms ($9 - 9 = 0$). Line 4: $\dfrac{h(6+h)}{h} = 6 + h$ for $h \ne 0$, reason: factor out the common factor $h$ and cancel it, a factor, never a term. The limit only cares about $h \ne 0$, so this cancellation is legitimate. Line 5: $6 + h \to 6$, reason: $6+h$ is continuous, so substitute $h = 0$.
>
> Table check: at $h = 0.1$, $\frac{3.1^2 - 9}{0.1} = \frac{0.61}{0.1} = 6.1$. At $h = 0.01$, $\frac{0.0601}{0.01} = 6.01$. The values approach $6$, which matches. This is also the tangent slope of $x^2$ at $x = 3$, which ties the problem back to the secant-to-tangent picture.

**Misconception repair: "If I can follow a worked solution, I can produce it."**

This is false because following a solution never asks you to make the first decision. In the worked example above, *I* chose to clear denominators, and you only watched. On a blank page that choice is yours, and it is the hardest line. Following feels like understanding because each line looks obvious after you have seen it.

A three-step test shows the difference:

1. Read a solution, then cover it.
2. Write only the first line on a blank page, including the reason for choosing that method.
3. Compare your *decision* with the original, not just your arithmetic.

If step 2 stalls, you followed it but cannot yet produce it, and that stall tells you what to practice.

### Exit Check (Production & Transfer)

> [!question] Explain  
> A classmate reads three worked solutions, nods along, and says, "I've got it." Using the three structure questions, explain what a blank-page attempt demands that reading did not.

> [!check]- Answer & Why  
> Reading supplied the answers to the structure questions for them: where the unknown sits, what the last operation is, and what breaks under substitution. A blank page demands that they answer those questions themselves, then commit to a method, then justify every line, then check independently. The first decision is the part reading skips, and it is the part an unlabeled problem tests.

> [!question] Apply  
> Solve $\log_2 x + \log_2 (x-2) = 3$ on a blank page. State your structure reading, give a reason for every line, and verify by substitution.

> [!check]- Answer & Why  
> *Structure:* The unknown is inside logarithms, so the domain comes first. Both arguments must be positive, so $x > 2$.
>
| Line | Reason |
| --- | --- |
| $x > 2$ | Domain of both logarithms |
| $\log_2\big(x(x-2)\big) = 3$ | Log of a product |
| $x(x-2) = 2^3 = 8$ | A logarithm is an exponent, so rewrite in exponential form |
| $x^2 - 2x - 8 = 0$ | Expand and subtract $8$ |
| $(x-4)(x+2) = 0$ | Factor with the sum-product pattern |
| $x = 4$ or $x = -2$ | Zero product property |
>
> $x = -2$ violates $x > 2$, so it is extraneous. *Check:* $\log_2 4 + \log_2 2 = 2 + 1 = 3$, which is true. The check is independent of the algebra because it uses only the definition of the logarithm.

### Retention Anchors

**Core primitives**

- Structure questions: where is the unknown, what is the last operation, what breaks under substitution?
- The ledger: a reason beside every line.
- Independent check: a second route, substitution, a table of values, or a domain test.

**Causal edges**

- Structure → method, because shape determines which moves are valid and efficient.
- Excluded values or domain recorded *first* → extraneous candidates caught later.
- Independent check → errors found, because a check that reuses the same path repeats the same mistake.

**Boundary conditions**

- Reading worked solutions is a fine place to start, but it is not evidence you can produce them.
- A check that reuses your own arithmetic is not independent.
- Some problems match more than one structure, in which case any method that keeps every move reversible, or checks for extraneous roots, is acceptable.

**Where this leads:** You are now equipped to take the rate-of-change and area limits into calculus, and expected value and Bayes' rule into probability, with no references.
