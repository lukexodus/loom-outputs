## What Counts as a Function

### Advance Organizer

Until now, an equation like $y = 2x + 1$ has been a *condition*: a statement that is true for some pairs $(x, y)$ and false for others. Its graph is the set of all pairs that make it true. Some conditions are very predictable: pick $x$, and exactly one $y$ fits. Others are not. With $y^2 = x$, picking $x = 4$ leaves both $y = 2$ and $y = -2$ fitting.

This unit names the predictable kind. A **function** is a rule where every input you feed in produces exactly one output. That guarantee lets us compute, compare, and predict. It is the base for calculus, which studies how an output changes when the input moves a little, and for probability, which attaches one definite number to each outcome.

Two earlier ideas, in one sentence each:

- **The Coordinate Plane and Graphs (ch05.it01):** an ordered pair $(x, y)$ is a point, and the graph of a relationship is the set of all points whose pairs make it true.
- **Variables and Substitution (ch01.it01):** to use a formula, replace the variable with a number or expression written in parentheses, then follow the order of operations.

Three new ideas arrive here: **one output per input**, **function notation** $f(x)$, and **formula, table, and graph** as three views of one rule.

Some rules cannot process every number, such as dividing by $0$. The next unit studies which inputs a rule accepts. Here, every rule is run only on inputs it can handle.

> [!question] Entry Prediction  
> A school keeps two lists. **List 1** takes a student and reports that student's homeroom teacher. **List 2** takes a teacher and reports that teacher's students. You will ask each list the same kind of question many times and want one definite answer every time. Which list can you trust to give one definite answer? What goes wrong with the other? Commit to an answer before opening the check.

> [!check]- Answer & Why  
> List 1 is the trustworthy one. Each student has exactly one homeroom teacher, so asking about a student always gives one definite answer. List 2 fails because a teacher with 28 students has no single answer. What separates the lists is not whether they involve numbers, but whether the input *determines* a single output. That property is what we will call being a function.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: a copy shop

A copy shop charges 5 credits to set up a job plus 2 credits per page. You tell the clerk how many pages. The clerk tells you the price. For 10 pages the price is $2(10) + 5 = 25$ credits.

Suppose the same 10-page job were sometimes priced 25 and sometimes 27. You could not budget, compare quotes, or check a receipt. The shop's pricing is only usable because the same request always gets the same single answer.

Three words to pin down:

- **Input:** the value you hand in (pages).
- **Output:** the value that comes back (price).
- **Rule:** the procedure that turns one into the other.

#### Stage 2 — Representational: a table and arrow pictures

The shop's rule, computed for a few inputs:

| Input $n$ (pages) | Rule: $2n + 5$ | Output (credits) |
| --- | --- | --- |
| 1 | $2(1) + 5$ | 7 |
| 2 | $2(2) + 5$ | 9 |
| 5 | $2(5) + 5$ | 15 |
| 10 | $2(10) + 5$ | 25 |

Arrows can show the structure. Each arrow goes from an input to the output the rule gives it.

```mermaid
flowchart LR
  subgraph FN["Function (rule: square the input)"]
    a1["input -2"] --> o1["output 4"]
    a2["input 2"] --> o1
    a3["input 3"] --> o2["output 9"]
  end
  subgraph NF["Not a function (rule: y squared equals x)"]
    b1["input 4"] --> p1["output 2"]
    b1 --> p2["output -2"]
    b2["input 0"] --> p3["output 0"]
  end
```

On the left, two inputs ($-2$ and $2$) land on the same output $4$. That is allowed, because every input still has exactly one arrow leaving it. On the right, input $4$ has two arrows leaving it. One such input is enough to sink the whole rule, even though input $0$ behaves well.

#### Stage 3 — Abstract: the definition and the notation

> **One output per input.** A *function* is a rule that assigns to each input exactly one output.

**Function notation** gives the rule a name, usually $f$. We write $f(x)$, read "$f$ of $x$", for *the output that rule $f$ produces from input $x$*. The copy shop becomes $C(n) = 2n + 5$, and the 10-page job is $C(10) = 25$. The equation $y = f(x)$ says "$y$ is the output".

The notation helps in two ways. It names the rule so we can talk about it. It also puts the input inside the parentheses, so outputs at different inputs sit side by side: $f(2)$, $f(-2)$, $f(x + h)$. The letter inside is only a placeholder, so $f(x) = 2x + 1$ and $f(t) = 2t + 1$ are the same rule.

**Worked Example A.** Evaluate $f(-2)$ for $f(x) = 3x^2 - 2x + 1$.

| Line | Reason |
| --- | --- |
| $f(-2) = 3(-2)^2 - 2(-2) + 1$ | Substitution with parentheses: every $x$ is replaced by $(-2)$. Parentheses keep the sign attached to the whole input. |
| $= 3(4) - 2(-2) + 1$ | Operation precedence: powers first, and $(-2)^2 = 4$ because the exponent applies to the whole parenthesized number. |
| $= 12 + 4 + 1$ | Multiply. Subtracting $2(-2)$ means adding $4$ (subtraction as adding the opposite). |
| $= 17$ | Add. The rule gives exactly one output for input $-2$. |

#### Stage 3b — Three views of one rule

The function $f(x) = 2x + 1$ can be shown three ways. Each view answers a different question.

| View | What it looks like | Best for |
| --- | --- | --- |
| **Formula** | $f(x) = 2x + 1$ | Computing any output exactly, including $f(x + h)$ |
| **Table** | $x$: $-1, 0, 1, 2$ and $f(x)$: $-1, 1, 3, 5$ | Seeing specific input–output pairs |
| **Graph** | The points $(x, f(x))$ plotted | Seeing the overall behavior at a glance |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 230" width="100%" style="max-width:320px" role="img">  
<title>(svg_diagram) Graph of f(x) = 2x + 1 passing through the four table points</title>  
<line x1="20" y1="160" x2="245" y2="160" stroke="currentColor" stroke-width="1" />  
<line x1="100" y1="10" x2="100" y2="215" stroke="currentColor" stroke-width="1" />  
<line x1="62" y1="210" x2="162" y2="10" stroke="currentColor" stroke-width="2" />  
<circle cx="75" cy="185" r="4" fill="currentColor" />  
<circle cx="100" cy="135" r="4" fill="currentColor" />  
<circle cx="125" cy="85" r="4" fill="currentColor" />  
<circle cx="150" cy="35" r="4" fill="currentColor" />  
<text x="80" y="198" font-size="11" fill="currentColor">(−1, −1)</text>  
<text x="106" y="148" font-size="11" fill="currentColor">(0, 1)</text>  
<text x="131" y="98" font-size="11" fill="currentColor">(1, 3)</text>  
<text x="156" y="48" font-size="11" fill="currentColor">(2, 5)</text>  
<text x="248" y="164" font-size="11" fill="currentColor">x</text>  
<text x="106" y="16" font-size="11" fill="currentColor">y</text>  
</svg>

Each table row is one point on the graph. The horizontal position is the input and the vertical position is the output. This is the coordinate plane from ch05.it01, now with the rule behind the points named $f$.

### First-Principles Mechanism & Misconceptions

#### Why "exactly one" matters

Suppose a rule gave two outputs for input $2$, say $f(2) = 7$ and $f(2) = 8$. Equality is chainable, so $7 = f(2) = 8$, which forces $7 = 8$. Writing $f(2)$ would no longer name a single number, and substitution, solving, and checking would all break. "Exactly one" is what makes $f(2)$ a legitimate number you can calculate with.

**Boundary conditions:**

- **Shared outputs are fine.** $f(x) = x^2$ gives $f(2) = f(-2) = 4$. Only a *single input* with *two outputs* is forbidden.
- **A repeated input with the same output is harmless.** Seeing $(2, 6)$ twice in a table does not break anything.
- **One failure is enough.** "Is a function" is a *for all inputs* claim, so one counterexample defeats it: *there exists* an input with two different outputs. Showing that a rule *is* a function needs an argument that covers every input, not just a few.

**Testing in each view.** Each test hunts for the same thing, one input with two outputs.

| View | Check | What failure looks like |
| --- | --- | --- |
| Formula | Does any one input leave two outputs that fit? | $y^2 = x$: input $4$ fits $y = 2$ and $y = -2$ |
| Table | Is any input repeated with different outputs? | $(2, 6)$ and $(2, 8)$ |
| Graph | Does any vertical line hit the graph twice? | Vertical line $x = 3$ meets $x^2 + y^2 = 25$ twice |

The vertical-line check works because all points with the same input share one $x$-coordinate, so they sit on one vertical line. Two different points on that line means two different outputs for one input.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 240" width="100%" style="max-width:560px" role="img">  
<title>(svg_diagram) A vertical line meets y = x² once but meets the circle x² + y² = 25 twice</title>  
<line x1="20" y1="210" x2="220" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="120" y1="20" x2="120" y2="215" stroke="currentColor" stroke-width="1" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="60,30 70,85 80,130 90,165 100,190 110,205 120,210 130,205 140,190 150,165 160,130 170,85 180,30" />  
<line x1="160" y1="20" x2="160" y2="215" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<circle cx="160" cy="130" r="4" fill="currentColor" />  
<text x="168" y="138" font-size="11" fill="currentColor">(2, 4)</text>  
<text x="120" y="234" font-size="12" text-anchor="middle" fill="currentColor">y = x² (line x = 2: one point)</text>  
<line x1="250" y1="120" x2="470" y2="120" stroke="currentColor" stroke-width="1" />  
<line x1="360" y1="15" x2="360" y2="225" stroke="currentColor" stroke-width="1" />  
<circle cx="360" cy="120" r="100" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="420" y1="15" x2="420" y2="225" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<circle cx="420" cy="40" r="4" fill="currentColor" />  
<circle cx="420" cy="200" r="4" fill="currentColor" />  
<text x="426" y="36" font-size="11" fill="currentColor">(3, 4)</text>  
<text x="426" y="214" font-size="11" fill="currentColor">(3, −4)</text>  
<text x="360" y="236" font-size="12" text-anchor="middle" fill="currentColor">x² + y² = 25 (line x = 3: two points)</text>  
</svg>

#### Misconception 1: "$f(x)$ means $f$ times $x$"

> [!question] Predict  
> A student reads $f(3)$ for $f(x) = 2x + 1$ as "$f$ times $3$" and writes $3f$. Look at the formula $2x + 1$. Does it contain any number called $f$? What does that suggest about this reading?

> [!check]- Answer & Why (Refute and Repair)  
> The formula contains no $f$ to multiply by. Here $f$ is the *name of the rule*, not a number. The symbol $f(3)$ means "feed $3$ into rule $f$", which gives $2(3) + 1 = 7$. **Repair:** read $f(x)$ as one unit, "the output of $f$ at input $x$". A number next to parentheses multiplies, as in $3(x + 2)$. A function name next to parentheses means "apply the rule", and we always announce which letters are function names, as in "let $f$ be the function...".

#### Misconception 2: "$f(a + b) = f(a) + f(b)$"

> [!question] Predict  
> Let $f(x) = x^2$. Compute $f(1 + 2)$ and $f(1) + f(2)$. Do they agree?

> [!check]- Answer & Why (Refute and Repair)  
> $f(1 + 2) = f(3) = 9$, but $f(1) + f(2) = 1 + 4 = 5$. One counterexample is enough to refute the claim. The parentheses of $f(\ )$ are not a multiplier that distributes. $f(a + b)$ means "put the *entire sum* $a + b$ into the rule", so the rule acts on the sum as a single input. **Repair:** substitute the whole input in parentheses, then simplify. The claim holds only when the rule itself is built from distribution: $f(x) = 3x$ works because $3(a + b) = 3a + 3b$. Even $f(x) = 3x + 1$ fails, since $f(a + b) = 3a + 3b + 1$ but $f(a) + f(b) = 3a + 3b + 2$.

**Worked Example B.** For $f(x) = x^2 - 2x$, find $f(x + h)$ and compare it with $f(x) + f(h)$.

| Line | Reason |
| --- | --- |
| $f(x + h) = (x + h)^2 - 2(x + h)$ | Substitution with parentheses: the whole input $(x + h)$ replaces each $x$. |
| $= x^2 + 2xh + h^2 - 2x - 2h$ | Square of a binomial for the first term, and term-by-term distribution of $-2$ for the second. |
| $f(x) + f(h) = x^2 - 2x + h^2 - 2h$ | Evaluate the rule separately at $x$ and at $h$, then add. |
| Difference: $2xh$ | Subtracting the two lines leaves $2xh$, which is not $0$. The two sides are different expressions, which confirms the refutation. |

Numeric check with $x = 3$, $h = 1$: $f(4) = 16 - 8 = 8$ and the expansion gives $9 + 6 + 1 - 6 - 2 = 8$. Meanwhile $f(3) + f(1) = 3 + (-1) = 2$.

#### Faded practice

**Faded Example C.** For $g(x) = x^2 - 3x$, find $g(a + 2)$.

- *Step 1 (given):* Replace $x$ with the whole input in parentheses: $g(a + 2) = (a + 2)^2 - 3(a + 2)$.
- *Step 2 (given):* Expand each piece: $(a + 2)^2 = a^2 + 4a + 4$ and $-3(a + 2) = -3a - 6$.

> [!question] Step 3  
> Combine like terms to finish $g(a + 2)$. Then test your answer with $a = 1$.

> [!check]- Answer & Why  
> $a^2 + 4a + 4 - 3a - 6 = a^2 + a - 2$. Only the $a$ terms ($4a - 3a$) and the constants ($4 - 6$) are like terms. Check with $a = 1$: $g(3) = 9 - 9 = 0$, and $1 + 1 - 2 = 0$. ✓

**Faded Example D.** For $p(x) = 2x^2 + x$, find $p(x - 1)$.

- *Step 1 (given):* $p(x - 1) = 2(x - 1)^2 + (x - 1)$.

> [!question] Steps 2–3  
> Expand $(x - 1)^2$, distribute the $2$, and combine like terms. Check your result at $x = 2$.

> [!check]- Answer & Why  
> $2(x^2 - 2x + 1) + x - 1 = 2x^2 - 4x + 2 + x - 1 = 2x^2 - 3x + 1$. At $x = 2$: $p(1) = 2 + 1 = 3$ and $2(4) - 6 + 1 = 3$. ✓ The expansion of $(x - 1)^2$ must keep the middle term $-2x$, because squaring a binomial does not square each term separately.

### Contrasting Cases

Each row pairs a function with a close non-example. The deciding observation is always the same: does any single input have two outputs?

| Pair | Function | Non-example | Deciding observation |
| --- | --- | --- | --- |
| Roles swapped | $y = x^2$ | $x = y^2$ | Input $4$ gives only $16$ in the first rule. In the second, input $4$ gives $y = 2$ and $y = -2$. |
| Graph shapes | $y = 3$ (horizontal line) | $x = 3$ (vertical line) | Every input gives $3$ in the first. In the second, input $3$ pairs with every $y$ and no other input works at all. |
| Table repeats | $(1,5), (2,6), (3,7), (2,6)$ | $(1,5), (2,6), (3,7), (2,8)$ | Input $2$ repeats in both, but only the second gives it two outputs, $6$ and $8$. |
| Real-world lists | Student $\to$ homeroom teacher | Teacher $\to$ students | A student has one teacher. A teacher has many students. |
| Equation | $y = 2x + 1$ | $x^2 + y^2 = 25$ | A formula that can be solved for one value of $y$ passes. At input $3$ the circle gives $y = 4$ and $y = -4$. |

**What stays the same across all five pairs:** the test only ever looks for one input with two outputs. It does not care whether different inputs share an output, whether a table repeats a pair, or whether the rule is a formula, a list, or a picture.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> State in your own words what a rule must satisfy to be a function. Then explain, using equality, what goes wrong if a rule gives both $f(2) = 7$ and $f(2) = 8$.

> [!check]- Answer & Why  
> A function assigns to each input exactly one output. If $f(2) = 7$ and $f(2) = 8$, then chaining equalities gives $7 = f(2) = 8$, so $7 = 8$, which is false. The symbol $f(2)$ would no longer name one number, so substitution and solving break down.

> [!question] Discrimination  
> Which of these are functions, with the input being the first coordinate or the number being fed in?  
> (a) The table $(1,5), (2,6), (3,7), (2,6), (4,9)$.  
> (b) The rule "the output is any number larger than the input".  
> (c) $y = |x| - 1$.  
> (d) A graph shaped like a parabola opening to the right, given by $x = y^2$.

> [!check]- Answer & Why  
> (a) **Yes.** Input $2$ repeats, but always with output $6$. (b) **No.** Input $5$ could give $6$ or $100$, so the output is not determined. (c) **Yes.** Inputs $-3$ and $3$ both give $2$, which is a shared output and allowed. (d) **No.** The vertical line $x = 4$ meets the graph at $y = 2$ and $y = -2$.

> [!question] Novel transfer  
> Let $k(x) = x^2 + 2x$. Compute $k(t - 1)$ and $k(t) - 1$ in simplified form. Why are they different?

> [!check]- Answer & Why  
> $k(t - 1) = (t - 1)^2 + 2(t - 1) = t^2 - 2t + 1 + 2t - 2 = t^2 - 1$. By contrast, $k(t) - 1 = t^2 + 2t - 1$. In $k(t - 1)$ the input $t - 1$ goes through the rule before anything else. In $k(t) - 1$ the rule runs first and $1$ is subtracted from the output. Check with $t = 2$: $k(1) = 3 = 2^2 - 1$, while $k(2) - 1 = 8 - 1 = 7$.

> [!question] Spiral link (slope and substitution)  
> A line has slope $3$ and passes through $(0, 2)$, so $f(x) = 3x + 2$ (slope-intercept form). Compute $f(x + h) - f(x)$, then divide by $h$, assuming $h \neq 0$. What familiar quantity do you get?

> [!check]- Answer & Why  
> $f(x + h) = 3(x + h) + 2 = 3x + 3h + 2$, so $f(x + h) - f(x) = 3h$. Dividing by $h$ (nonzero, so the division is defined) gives $3$, which is the slope. This is *output change per unit of input*, now written with function notation. Slope compares two outputs at inputs $x$ and $x + h$, which is why naming $f(x + h)$ is useful.

### Retention Anchors

**Lean primitives**

- A function is a rule giving each input exactly one output.
- $f(x)$ is the output of rule $f$ at input $x$. The letter $f$ names the rule and is not a number.
- Formula, table, and graph are three views of one rule: compute with the formula, list pairs in the table, see the shape in the graph.

**Causal edges**

- One output per input is what makes $f(2)$ a single number, because otherwise $7 = f(2) = 8$ would force $7 = 8$.
- Same $x$-coordinate means same vertical line, so two points on one vertical line mean two outputs for one input.
- One input with two outputs is a counterexample, and a counterexample is enough to show a rule is not a function.
- Substituting the whole input in parentheses is why $f(x + h)$ requires expanding, and why it differs from $f(x) + f(h)$.

**Refuted misconceptions**

- $f(x)$ is **not** "$f$ times $x$". It reads "apply rule $f$ to $x$".
- $f(a + b) \neq f(a) + f(b)$ in general. Counterexample: $f(x) = x^2$ gives $f(3) = 9$ but $f(1) + f(2) = 5$.
