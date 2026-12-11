## Domain, Range, and Piecewise Rules

### Advance Organizer

**Where you are:** This is the second unit of the Functions chapter. The first unit established that a function gives *exactly one output for each input*. This unit asks two follow-up questions: *which inputs does a formula accept*, and *which outputs does it actually produce*?

**Quick refreshers (all from earlier units):**

- **What Counts as a Function:** a function is a rule that gives one output for every allowed input.
- **Roots, Real Numbers, and Rational Exponents:** an even root (square root, fourth root, and so on) of a negative number is not a real number, while odd roots such as the cube root accept any real number.
- **Sign Analysis for Nonlinear Inequalities:** to solve something like $x^2-x-6\ge 0$, find the critical points, then test the sign of each region (a sign chart).

**The problem this unit solves:** A formula by itself does not say which inputs are allowed. Also, a single formula cannot describe situations where the rule changes partway through (a shipping fee that jumps at certain weights, for example). Three ideas fix both problems. This unit assumes all inputs and outputs are real numbers.

| New term | Plain meaning |
| --- | --- |
| **Natural domain** | Every real input for which the formula, as written, produces a real-number output. |
| **Range** | The set of outputs the function *actually produces*, not just outputs you might imagine. |
| **Piecewise definition** | One function whose formula depends on which *condition* the input satisfies. |

Domain and range matter beyond this chapter. Later, in calculus, you will ask how fast a function changes, and that question only makes sense at inputs where the function exists. In probability, rules for chances are often given in pieces.

> [!question] Entry Prediction  
> Consider $f(x)=\dfrac{\sqrt{x-3}}{x-5}$. Before reading on, commit to a prediction. Which kinds of inputs will break this formula, and what is wrong at each one? Write down at least one input that fails and the reason it fails.

> [!check]- Answer & Why  
> Two different problems arise.
>
> - **Under the root:** if $x<3$, then $x-3$ is negative, and a square root of a negative number is not a real number. For example, $x=0$ gives $\sqrt{-3}$.
> - **In the denominator:** if $x=5$, the denominator is $0$, and division by zero is undefined because no number multiplied by $0$ can give a nonzero result.
>
> So $x=3$ works (it gives $\sqrt0/(-2)=0$), $x=4$ works, and $x=5$ fails. The formula's *structure* (a root and a division) tells you where trouble can happen, without trying every input.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case

A courier accepts parcels weighing more than 0 kg and up to 10 kg. The fee depends on weight $w$ (in kg):

| Parcel weight $w$ | Condition that holds | Fee ($) |
| --- | --- | --- |
| 0.5 | $0<w\le 2$ | 5 |
| 2 | $0<w\le 2$ | 5 |
| 2.1 | $2<w\le 5$ | 8 |
| 5 | $2<w\le 5$ | 8 |
| 7 | $5<w\le 10$ | 12 |
| 12 | none holds | no output (the courier does not accept it) |

Each acceptable weight meets *exactly one* condition, so it gets exactly one fee. That is what keeps this a function. The last row shows that inputs outside the domain get no output at all.

#### Step 2: The same case as a graph

A **filled dot** means the point is included. An **open dot** means the graph gets arbitrarily close to that point but the point is not included (this is the endpoint inclusion idea from interval notation).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 290" role="img" style="max-width:100%;height:auto">  
 <title>Step graph of the shipping fee F(w) with open and closed endpoints (svg_diagram)</title>  
 <desc>Three horizontal segments: fee 5 for weights above 0 up to and including 2, fee 8 for weights above 2 up to and including 5, fee 12 for weights above 5 up to and including 10.</desc>  
 <g stroke="currentColor" fill="none" stroke-width="1.5">  
 <line x1="50" y1="250" x2="470" y2="250" />  
 <line x1="50" y1="250" x2="50" y2="30" />  
 <line x1="54" y1="170" x2="130" y2="170" stroke-width="2.5" />  
 <line x1="134" y1="122" x2="250" y2="122" stroke-width="2.5" />  
 <line x1="254" y1="58" x2="450" y2="58" stroke-width="2.5" />  
 <circle cx="50" cy="170" r="4" />  
 <circle cx="130" cy="122" r="4" />  
 <circle cx="250" cy="58" r="4" />  
 <line x1="130" y1="250" x2="130" y2="254" />  
 <line x1="250" y1="250" x2="250" y2="254" />  
 <line x1="450" y1="250" x2="450" y2="254" />  
 <line x1="46" y1="170" x2="50" y2="170" />  
 <line x1="46" y1="122" x2="50" y2="122" />  
 <line x1="46" y1="58" x2="50" y2="58" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="130" cy="170" r="4" />  
 <circle cx="250" cy="122" r="4" />  
 <circle cx="450" cy="58" r="4" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
 <text x="50" y="270">0</text>  
 <text x="130" y="270">2</text>  
 <text x="250" y="270">5</text>  
 <text x="450" y="270">10</text>  
 <text x="36" y="175" text-anchor="end">5</text>  
 <text x="36" y="127" text-anchor="end">8</text>  
 <text x="36" y="63" text-anchor="end">12</text>  
 <text x="260" y="286">weight w (kg)</text>  
 <text x="56" y="22" text-anchor="start">fee F(w) (dollars)</text>  
 </g>  
</svg>

Reading the picture:

- **Domain** is how far the graph spreads *left to right*: every $w$ with $0<w\le 10$.
- **Range** is which *heights* the graph reaches: only $5$, $8$, and $12$. The domain holds infinitely many weights, but the range has just three values.

#### Step 3: The abstract form

A piecewise definition writes the rule with a brace, and each line pairs a formula with the condition that selects it:

$$
F(w)=\begin{cases}5 & \text{if } 0<w\le 2\\[2pt] 8 & \text{if } 2<w\le 5\\[2pt] 12 & \text{if } 5<w\le 10\end{cases}
$$

This is **one function named $F$**. The conditions act as a selector: they decide which formula an input uses.

#### Step 4: How to find a natural domain

For a formula given without a story, the natural domain comes from asking which operations in it can fail.

```mermaid
flowchart TD
  A["Read the formula as written"] --> B{"Is any expression a denominator?"}
  B -- yes --> C["Require: that denominator is not 0"]
  B -- no --> D{"Is any expression under an even root?"}
  C --> D
  D -- yes --> E["Require: that expression is 0 or more"]
  D -- no --> F["Combine all requirements with AND"]
  E --> F
  F --> G["Natural domain = every x meeting all requirements"]
```

| Operation in the formula | What can go wrong | Requirement |
| --- | --- | --- |
| Dividing by an expression $g(x)$ | Division by zero is undefined | $g(x)\ne 0$ |
| Even root of an expression $h(x)$ (the *radicand* is the expression under the root) | Even root of a negative is not real | $h(x)\ge 0$ |
| Odd root, sums, differences, products, whole-number powers | Nothing | No requirement |

**The invariant** to carry forward: a requirement is attached to each *operation that can fail*, and an input is allowed only if it meets *all* requirements at once (an "and" condition). Range, by contrast, is read from the outputs: from the heights a graph reaches, or from algebra that shows which outputs are possible.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: natural domain from structure

**Find the natural domain of** $f(x)=\dfrac{\sqrt{2x+6}}{x-1}$.

1. **List the operations that can fail.** There is an even root (the radicand is $2x+6$) and a division (the denominator is $x-1$). *Why:* only these two can fail, so only these two produce requirements.
2. **Root requirement:** $2x+6\ge 0$. Subtract $6$: $2x\ge -6$. Divide by $2$ (a positive number, so the inequality direction stays): $x\ge -3$. *Why:* dividing by a positive number is an order-preserving move.
3. **Denominator requirement:** $x-1\ne 0$, so $x\ne 1$.
4. **Combine with "and":** $x\ge -3$ and $x\ne 1$. In interval notation, $[-3,1)\cup(1,\infty)$. The symbol $\cup$ ("union") means "or": a number belongs if it is in either piece. *Why:* the single point $1$ must be cut out of the interval that starts at $-3$.
5. **Verify with test inputs.**
   - $x=-3$ gives $\sqrt0/(-4)=0$, which works.
   - $x=-4$ gives $\sqrt{-2}$, which fails.
   - $x=1$ gives $\sqrt8/0$, which fails.

**Spiral link (Simplifying Rational Expressions):** In that chapter you found excluded values from denominators. Those exclusions come from the formula *as originally written*. For example, $\dfrac{x^2-1}{x-1}$ can be simplified to $x+1$ by cancelling the common *factor* $x-1$, but $x=1$ is still not allowed in the original. Cancelling changes how the formula looks, not which inputs the original accepted.

#### Worked Example B: range from algebra

**Find the domain and range of** $h(x)=\sqrt{x-3}+2$.

1. **Domain:** the radicand must be $0$ or more: $x-3\ge 0$, so $x\ge 3$, which is $[3,\infty)$.
2. **Bound the outputs.** A principal square root is never negative, so $\sqrt{x-3}\ge 0$. Adding $2$ preserves order: $h(x)\ge 2$. *Why:* this shows nothing *below* $2$ is ever produced.
3. **Show every value from $2$ upward is actually produced.** Pick any target $y\ge 2$. The input $x=(y-2)^2+3$ is at least $3$, so it is allowed. Substitute it:

   $$
   h(x)=\sqrt{(y-2)^2}+2=|y-2|+2=(y-2)+2=y.
   $$

   The absolute value simplifies because $y-2\ge0$. *Why:* a bound alone is not enough. Saying "outputs are at least $0$" is also true, but $1$ is never produced, so $0$ is not the true edge.
4. **Conclusion:** range $=[2,\infty)$.

A complete range argument has two halves: **nothing outside is produced** (step 2) and **everything inside is produced** (step 3).

#### Worked Example C: piecewise evaluation and range

$$
p(x)=\begin{cases}x+1 & \text{if } x<2\\[2pt] 7-x & \text{if } x\ge 2\end{cases}
$$

**Evaluate.**

- $p(-3)$: $-3<2$, so use $x+1$: $p(-3)=-2$.
- $p(2)$: the first condition $2<2$ is false and the second $2\ge 2$ is true, so use $7-x$: $p(2)=5$. (The first formula would give $3$, but it is not selected here.)
- $p(5)=7-5=2$.

**Domain.** Every real number is either $<2$ or $\ge 2$, and never both, so the domain is all real numbers.

**Range.**

- Piece 1: for $x<2$, the outputs $x+1$ are every number below $3$.
- Piece 2: for $x\ge 2$, the outputs $7-x$ are every number up to and including $5$ (reached at $x=2$).
- Pool the outputs from both pieces. All numbers below $3$ are already inside "up to $5$", so the range is $(-\infty,5]$.

The range of a piecewise function is the *pooled* outputs of all its pieces.

---

#### Faded Practice 1 (domain)

> [!question] Faded Step: complete steps 2 and 4  
> Find the natural domain of $k(x)=\dfrac{\sqrt{5-x}}{x+2}$.
>
> 1. Operations that can fail: an even root with radicand $5-x$, and a division by $x+2$.
> 2. **Root requirement:** *(you complete this: solve $5-x\ge 0$, and note what happens when you divide or multiply by a negative)*
> 3. Denominator requirement: $x+2\ne 0$, so $x\ne -2$.
> 4. **Combine:** *(you complete this: write the domain in interval notation)*

> [!check]- Answer & Why  
> **Step 2:** $5-x\ge 0$. Subtract $5$: $-x\ge -5$. Multiply by $-1$, which *reverses* the inequality because of the negative factor: $x\le 5$.
>
> **Step 4:** $x\le 5$ and $x\ne -2$. Since $-2$ lies inside $(-\infty,5]$, it must be cut out: $(-\infty,-2)\cup(-2,5]$.
>
> The two common slips are forgetting the reversal in step 2 (which would give $x\ge5$) and forgetting that $-2$ sits inside the interval and so must be removed.

#### Faded Practice 2 (piecewise)

> [!question] Faded Step: complete the evaluation and the range of one piece  
> Let $q(x)=\begin{cases}2x-3 & \text{if } x\le 1\quad  x^2 & \text{if } x>1\end{cases}$
>
> (a) Compute $q(1)$ and $q(3)$. *(For each, first decide which condition is true.)*  
> (b) For the second piece only ($x>1$, formula $x^2$), what outputs occur? *(Hint: what happens to $x^2$ as $x$ moves beyond $1$?)*

> [!check]- Answer & Why  
> (a) $q(1)$: the condition $x\le 1$ is true (the endpoint is included on the first piece), so $q(1)=2(1)-3=-1$. Using $x^2$ would give $1$, but that rule applies only when $x>1$. $q(3)$: $3>1$, so $q(3)=3^2=9$.
>
> (b) For $x>1$, squaring keeps order (both numbers are positive), so $x^2>1$. Every number above $1$ is reached: for a target $y>1$, the input $x=\sqrt y$ is above $1$ and gives $y$. The second piece produces all numbers greater than $1$.

---

#### Misconception Repair 1: "The domain is only the inputs that were plotted"

**Why it feels right:** A table or a plotted graph shows specific inputs, so those look like "the" inputs.

**Why it fails:** Plotted points are *samples* of a rule. The domain is determined by what the rule *accepts*.

> [!question] Test the claim with a counterexample  
> A student plots $f(x)=x^2$ at $x=1,2,3$ only and says "the domain is $\{1,2,3\}$." Give an input outside that list that the formula accepts, and say what this shows about the claim.

> [!check]- Answer & Why  
> Take $x=2.5$: $f(2.5)=6.25$, a perfectly valid real output. Also $x=-4$ works ($16$) and $x=0$ works ($0$). A single accepted input outside the list is a counterexample that refutes "the domain is only the plotted inputs." Since $x^2$ involves no division and no even root, *no* real input fails, and its natural domain is all real numbers. Plotting only a few points shows a sample, not the rule's limits.

#### Misconception Repair 2: "A piecewise rule is several separate functions"

**Why it feels right:** There are several formulas, so it looks like several functions glued together.

**Why it fails:** The braces define *one* function with *one* output per input. The conditions are part of the definition. They make sure each input uses exactly one formula.

> [!question] Is this a valid single rule?  
> $g(x)=\begin{cases}x+1 & \text{if } x\le 2\quad  7-x & \text{if } x\ge 2\end{cases}$
>
> Decide whether $g$ is a function. If not, name the input that breaks the rule and explain why that shows the pieces are not independent.

> [!check]- Answer & Why  
> It is **not** a function. At $x=2$, *both* conditions are true, giving $g(2)=3$ from the first formula and $g(2)=5$ from the second. That is two outputs for one input, which breaks the "one output per input" requirement. If the formulas were truly separate functions, nothing would be wrong, because each could have its own output at $2$. The problem appears only because they are pieces of *one* function, so their conditions must not overlap and must together cover the whole domain. Compare Worked Example C, where $x<2$ and $x\ge 2$ share no input and leave none out.

---

### Exit Check (Production & Transfer)

> [!question] Part A: Causal explanation  
> In your own words, explain *why* the natural domain of $\sqrt{x}$ is $x\ge 0$, while the natural domain of $\sqrt[3]{x}$ is all real numbers. Then explain, in one or two sentences, why the formula $\dfrac{1}{x-4}$ excludes $4$ even though no root is present.

> [!check]- Answer & Why  
> A square (even) root asks "which number multiplied by itself gives $x$?" A real number times itself is never negative, so no real answer exists for negative $x$, and the inputs must satisfy $x\ge 0$. A cube (odd) root asks which number multiplied by itself three times gives $x$. A negative number cubed is negative (for example $(-2)^3=-8$), so negative inputs have real answers and no input fails.
>
> For $\dfrac1{x-4}$, division is the inverse of multiplication. Saying $1\div 0$ equals something would require a number that multiplied by $0$ gives $1$, and no such number exists. So when $x=4$ the denominator is $0$ and the expression is undefined.

> [!question] Part B: Transfer to a new situation  
> A phone plan charges a flat $20 for up to 10 GB of data used in a month. For data above 10 GB and up to 30 GB (the most the plan allows), it charges $20 plus $2 for each GB beyond the first 10. Let $d$ be the data used in GB, and let $C(d)$ be the monthly cost in dollars, with $d$ able to be any real number from $0$ to $30$.
>
> (a) Write $C(d)$ as a piecewise definition.  
> (b) State the domain.  
> (c) Find the range and justify it, including which piece contributes which outputs.
>
> Also, separately, find the domain and range of $m(x)=3-\sqrt{x+1}$.

> [!check]- Answer & Why  
> **(a)** The second piece costs $20+2(d-10)=2d$. So
>
> $$
> C(d)=\begin{cases}20 & \text{if } 0\le d\le 10\\[2pt] 2d & \text{if } 10<d\le 30\end{cases}
> $$
>
> The conditions do not overlap (the first ends at $10$ inclusive, the second starts just after) and together cover every allowed $d$, so each input gets exactly one cost.
>
> **(b)** Domain: $0\le d\le 30$, which is $[0,30]$.
>
> **(c)** Piece 1 produces only the single output $20$. Piece 2: for $10<d\le 30$, doubling keeps order, so $20<2d\le 60$, and every value in that interval is reached (the input $d=y/2$ gives $y$ and lies in $(10,30]$ for any $y$ in $(20,60]$). Pooling the outputs gives $\{20\}$ together with $(20,60]$, which combine into $[20,60]$. The value $20$ is included *only because the first piece supplies it*.
>
> **Extra: $m(x)=3-\sqrt{x+1}$.**
>
> - **Domain:** $x+1\ge 0$, so $x\ge -1$, which is $[-1,\infty)$.
> - **Range:** $\sqrt{x+1}\ge 0$, so $-\sqrt{x+1}\le 0$ (multiplying by a negative reverses the order), and adding $3$ gives $m(x)\le 3$. Every value up to $3$ is reached: for a target $y\le 3$, the input $x=(3-y)^2-1$ is at least $-1$, and $m(x)=3-\sqrt{(3-y)^2}=3-|3-y|=3-(3-y)=y$ because $3-y\ge 0$. Range: $(-\infty,3]$.

---

### Retention Anchors

**Core primitives**

- **Domain:** the set of allowed inputs. **Natural domain:** every real input for which the formula, as written, gives a real output.
- **Range:** the set of outputs actually produced.
- **Piecewise definition:** one function with several formulas, each paired with a condition on the input.

**Causal edges (cause and effect)**

- An operation that can fail (division, even root) *creates* a requirement. Requirements are combined with "and" to give the natural domain.
- Division by zero is undefined *because* no number times $0$ gives a nonzero result; an even root of a negative is not real *because* no real number times itself is negative.
- A complete range argument needs both a bound (nothing outside is produced) and an existence check (everything inside is produced).
- Piecewise conditions must not overlap and must cover the domain *because* every input needs exactly one output.
- The range of a piecewise function is the pooled outputs of all its pieces.

**Boundary conditions (where the rules stop or need care)**

- Plotted points or table rows are samples; they do not define the domain.
- Excluded values come from the formula as originally written, even if cancelling later makes it look simpler.
- When a condition has an endpoint ($\le$ versus $<$), check which piece owns that endpoint and whether the output there changes the range.
- Multiplying or dividing an inequality by a negative number reverses it, which matters for conditions like $5-x\ge 0$.
- A bound on outputs is not yet a range until you check that the extreme values are actually reached.

**Looking ahead:** The next unit (ch11.it03, Transforming Graphs) studies how changing a function's formula changes its picture. Domain and range will be the tools you use to describe what changed.
