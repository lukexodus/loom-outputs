## Composing and Decomposing Functions

### Advance Organizer

**Where you are.** Chapter 11 (Functions), unit 4 of the chapter. You already know a function gives exactly one output for each input, and you know how to find its natural domain and range, including when the rule changes by piece (the refresher from *Domain, Range, and Piecewise Rules*: the domain is the set of inputs the rule can accept, the range is the set of outputs it actually produces).

**The problem this unit solves.** Real formulas are rarely one step. Take $h(x) = \sqrt{3x + 1}$. To evaluate it at $x = 5$ you do one thing first (multiply and add), then a second thing (take a root). That is *two functions running in a line*, with the output of the first becoming the input of the second.

This unit gives you three tools:

1. **Composition order:** how to chain two functions, and why the order matters.
2. **Domain of a composite:** which inputs survive the whole chain.
3. **Splitting into inner and outer layers:** reading a single formula as a chain of simpler ones.

The last skill is the one calculus will lean on later: before you can differentiate a layered formula, you must be able to see its layers.

> [!question] Entry Prediction  
> Let $f(x) = x + 2$ ("add 2") and $g(x) = 3x$ ("triple"). Predict, before computing anything: if you start with $4$, is "triple first, then add 2" the same as "add 2 first, then triple"? Commit to an answer, and a reason.
>
> > [!check]- Answer & Why  
> > They are **not** the same. Triple first: $4 \to 12 \to 14$. Add 2 first: $4 \to 6 \to 18$. The second operation acts on whatever the first one produced, so changing which comes first changes what the second one receives. Order is part of the definition of the chain, not a detail.

### Concrete-to-Abstract Model

**Concrete case: a two-stage machine.** Picture two machines on a conveyor belt. Machine $g$ sits first; machine $f$ sits second. A number enters $g$, $g$ outputs a number, and that number rides the belt into $f$.

Take $g(x) = 3x$ and $f(x) = x + 2$ with input $4$:

| Stage | What happens | Value |
| --- | --- | --- |
| Input | start | $4$ |
| After $g$ | $g(4) = 3 \cdot 4$ | $12$ |
| After $f$ | $f(12) = 12 + 2$ | $14$ |

**Structural picture.**

```mermaid
flowchart LR
    X["input x"] -->|"enters inner function g"| G["g(x)"]
    G -->|"becomes the input of outer function f"| F["f( g(x) )"]
    F --> OUT["output of the composite"]
```

**Abstract definition.** The **composite** of $f$ and $g$ is written $f(g(x))$ and read "$f$ of $g$ of $x$." Two words to pre-train:

- The **inner function** is the one touching $x$ first: $g$. It sits inside the parentheses.
- The **outer function** is the one applied last: $f$. It sits outside.

You read $f(g(x))$ from the inside out: do the parentheses first, exactly as you did with *Substitution with parentheses* and *Operation precedence*. The notation $(f \circ g)(x)$ means the same thing as $f(g(x))$; we will use $f(g(x))$ because it shows the nesting.

**Computing a composite as a formula.** Replace the *input slot* of the outer function with the entire inner expression. With $f(x) = x + 2$ and $g(x) = 3x$:

$$
f(g(x)) = f(3x) = 3x + 2
$$

Check against the table: $x = 4$ gives $3(4) + 2 = 14$. ✓

Now the other order, where $g$ is outer and $f$ is inner:

$$
g(f(x)) = g(x + 2) = 3(x + 2) = 3x + 6
$$

At $x = 4$ this is $18$, matching "add 2 first, then triple."

**The invariant.** *In $f(g(x))$, the output of $g$ is fed in as the single input of $f$.* Everything else follows from this one sentence: the order of work, the domain rule, and the way to split a formula.

### The Domain of a Composite

A chain has two places it can break. An input $x$ survives the chain only if **both** of these hold:

1. $x$ is allowed in the inner function $g$ (it is in the domain of $g$).
2. The value $g(x)$ is allowed in the outer function $f$ (it is in the domain of $f$).

The second condition is the new one. The inner function may accept $x$ happily and still produce a value the outer function cannot take.

**Worked example.** Let $g(x) = x - 5$ and $f(x) = \sqrt{x}$. Find the domain of $f(g(x))$.

- **Step 1, the inner function.** $g(x) = x - 5$ accepts every real number. No restriction yet. *Reason: a subtraction never fails.*
- **Step 2, the outer function's requirement.** $f$ is a square root, so its input must be at least $0$ (otherwise the square root is not a real number). The input of $f$ is $g(x)$, so we need $g(x) \ge 0$. *Reason: the "input slot" of $f$ is being filled by $g(x)$, so the rule on $f$'s input becomes a rule on $g(x)$.*
- **Step 3, translate into a condition on $x$.** $x - 5 \ge 0$, so $x \ge 5$. *Reason: solving an inequality is a task you already have, using order-preserving moves.*
- **Step 4, state the domain.** $[5, \infty)$.

Verify with two test inputs: $x = 9$ gives $g(9) = 4$ and $f(4) = 2$ ✓. $x = 1$ gives $g(1) = -4$, and $\sqrt{-4}$ is not a real number ✗, consistent with $1 \notin [5, \infty)$.

**A second case where the order flips the domain.** Using the same two functions in the opposite order, $g(f(x)) = \sqrt{x} - 5$. Now the inner function is the square root, so $x \ge 0$ is required, and the outer function $g$ accepts anything. Domain: $[0, \infty)$.

| Composite | Inner | Outer | Domain |
| --- | --- | --- | --- |
| $f(g(x)) = \sqrt{x - 5}$ | $x - 5$ | $\sqrt{\ \ }$ | $[5, \infty)$ |
| $g(f(x)) = \sqrt{x} - 5$ | $\sqrt{x}$ | subtract 5 | $[0, \infty)$ |

Same two functions, different order, different formula, different domain.

**A caution about simplifying first.** Always find the domain from the *chain*, before simplifying the formula. If you simplify first, a restriction can vanish from view. For example, $f(x) = x^2$ and $g(x) = \sqrt{x}$ give $f(g(x)) = (\sqrt{x})^2$, which looks like it simplifies to $x$ for all $x$. But the inner $\sqrt{x}$ already forbids negative $x$, so the domain is $[0, \infty)$, not all real numbers. The formula $x$ alone would wrongly accept $-3$.

### Splitting into Inner and Outer Layers

Decomposing is the reverse of composing: given one formula, find $f$ and $g$ so that the formula equals $f(g(x))$.

**The method: ask what you would do to $x$ first.**

Evaluate the formula at a specific number in your head and notice the *order of operations*. The **first** operation applied to $x$ (the one that finishes before anything else can start) is the inner layer. The **last** operation is the outer layer. This is the same idea as *Last operation names the expression* from your expression-tree work: the outermost layer of the tree is the last operation performed.

**Worked example.** Decompose $h(x) = (4x - 7)^3$.

- **Step 1, evaluate in order.** At $x = 2$: first $4(2) - 7 = 1$, then $1^3 = 1$. *Reason: you cannot cube until the bracket has a value, so the bracket is computed first.*
- **Step 2, name the inner layer.** The first thing done to $x$ is $4x - 7$. So $g(x) = 4x - 7$.
- **Step 3, name the outer layer.** What is done to that result is cubing. So $f(x) = x^3$. *Reason: the outer function describes what happens to "whatever came out of the inner," so we write it with a plain $x$ as its placeholder input.*
- **Step 4, verify by recomposing.** $f(g(x)) = f(4x - 7) = (4x - 7)^3$ ✓.

**The layers as a tree.**

```mermaid
flowchart TB
    H["h(x) = (4x - 7)^3"] --> O["outer layer f: cube it"]
    O --> I["inner layer g: 4x - 7"]
    I --> X["x"]
```

**A decomposition is a choice, not a unique answer.** For $h(x) = (4x - 7)^3$ you could also use three layers: $x \to 4x \to 4x - 7 \to (\ )^3$. Both are correct. The standard choice, and the one calculus will want, is to peel off **one outer layer at a time**: the outer function should be as simple as possible, and the inner function is "everything inside."

> [!question] Faded Step  
> Decompose $k(x) = \dfrac{1}{x^2 + 1}$ into an inner function $g$ and an outer function $f$ so that $k(x) = f(g(x))$.  
> Fill in: first, evaluate at $x = 3$ and list the operations in order. Then name $g$ and $f$. (Hint: the fraction bar is the *last* operation.)
>
> > [!check]- Answer & Why  
> > At $x = 3$: first square, $9$; then add $1$, giving $10$; then take the reciprocal, $\tfrac{1}{10}$. The last operation is "take $1$ over it," so the outer function is $f(x) = \dfrac{1}{x}$ and the inner function is $g(x) = x^2 + 1$. Check: $f(g(x)) = \dfrac{1}{x^2 + 1}$ ✓. The fraction bar is a grouping symbol, so everything beneath it is "inside," and the reciprocal is applied to the whole bottom at the end.

### Worked → Faded Practice + Misconception Repair

**Worked example: domain of a composite, fully annotated.**

Let $g(x) = \dfrac{1}{x - 2}$ and $f(x) = \sqrt{x}$. Find $f(g(x))$ and its domain.

1. **Build the formula.** $f(g(x)) = \sqrt{\dfrac{1}{x - 2}}$. *Reason: put the whole inner expression into $f$'s input slot.*
2. **Check the inner function.** $g$ divides by $x - 2$, and division by zero is undefined, so $x \ne 2$. *Reason: first break point: the inner function must accept $x$.*
3. **Check the outer function's requirement on $g(x)$.** $f$ needs a nonnegative input, so $\dfrac{1}{x - 2} \ge 0$. *Reason: second break point: the value $g(x)$ must be allowed in $f$.*
4. **Solve the condition.** A fraction with numerator $1$ (positive) is positive exactly when its denominator is positive, so $x - 2 > 0$, i.e. $x > 2$. (It can never equal $0$, since $1 \div (\ )$ is never $0$.) *Reason: the sign of a quotient is decided by the signs of its parts; this is the same sign reasoning you used in sign charts.*
5. **Combine.** $x > 2$ already excludes $x = 2$. Domain: $(2, \infty)$.

**Test.** $x = 3$: $g(3) = 1$, $f(1) = 1$ ✓. $x = 0$: $g(0) = -\tfrac12$, and $\sqrt{-\tfrac12}$ is not real ✗ (consistent with $0 \notin (2, \infty)$).

> [!question] Faded Step  
> Let $g(x) = 4 - x$ and $f(x) = \sqrt{x}$. (a) Write $f(g(x))$. (b) Find its domain by checking both break points.
>
> > [!check]- Answer & Why  
> > (a) $f(g(x)) = \sqrt{4 - x}$. (b) The inner function $4 - x$ accepts every real number. The outer square root needs its input nonnegative: $4 - x \ge 0$. Subtracting $4$ gives $-x \ge -4$; multiplying by $-1$ **reverses** the inequality, giving $x \le 4$. Domain: $(-\infty, 4]$. Test: $x = 0$ gives $\sqrt 4 = 2$ ✓; $x = 6$ gives $\sqrt{-2}$ ✗.

**Misconception repair 1: "$f(g(x)) = f(x) \cdot g(x)$."**

This confuses *composing* with *multiplying*. Use $f(x) = x + 2$ and $g(x) = 3x$ at $x = 4$ again:

- Composite: $f(g(4)) = f(12) = 14$.
- Product: $f(4) \cdot g(4) = 6 \cdot 12 = 72$.

These are different numbers. The reason: in $f(x) \cdot g(x)$, **both** functions receive the *same* input $x$, side by side, and then their outputs are multiplied (a *factor* picture from expression trees). In $f(g(x))$, the functions run **in series**: $f$ receives $g$'s output, not $x$. Parentheses written next to a function name mean "feed this in," not "multiply by."

**Misconception repair 2: "$f(g(x)) = g(f(x))$."**

We already saw $f(g(x)) = 3x + 2$ but $g(f(x)) = 3x + 6$. Since a single input already shows a difference ($14$ versus $18$ at $x = 4$), one example is enough to refute the claim in general: this is a **counterexample**, the tool you already use to disprove "for all" statements. (Occasionally two particular functions *do* happen to give equal results in both orders, but that is a coincidence of those functions, not a rule.)

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words, explain *why* the domain of $f(g(x))$ requires two conditions rather than one. Which function's domain does each condition come from, and why does the second condition involve $g(x)$ rather than $x$?
>
> > [!check]- Answer & Why  
> > The chain has two stages, and either can fail. First, $x$ must be accepted by the inner function $g$, so $x$ must lie in $g$'s domain. Second, the *output* $g(x)$ becomes the input of $f$, so it must lie in $f$'s domain. The second condition is stated about $g(x)$, not $x$, because $f$ never sees $x$: it only sees what $g$ hands it. We then translate that condition back into a statement about $x$ by solving.

> [!question] Novel Application  
> Let $g(x) = x + 1$ and $f(x) = \dfrac{6}{x - 3}$.  
> (a) Write $f(g(x))$ in simplest form.  
> (b) Find its domain.  
> (c) Decompose $m(x) = \sqrt{2x - 9} + 4$ into a *two-layer* chain $f(g(x))$, where the outer function adds $4$ to a square root. Use $g(x) = 2x - 9$ as the inner function, and write $f$.
>
> > [!check]- Answer & Why  
> > (a) $f(g(x)) = \dfrac{6}{(x + 1) - 3} = \dfrac{6}{x - 2}$.  
> > (b) The inner function $x + 1$ accepts all reals. The outer function needs its input $\ne 3$, so $x + 1 \ne 3$, giving $x \ne 2$. Domain: all reals except $2$, which matches the simplified denominator $x - 2 \ne 0$. (Here the two conditions agree with the simplified formula because nothing was cancelled.)  
> > (c) At $x = 5$: $2(5) - 9 = 1$, then $\sqrt{1} = 1$, then $1 + 4 = 5$. With inner $g(x) = 2x - 9$, the outer layer takes $g(x)$ and applies "square root, then add 4," so $f(x) = \sqrt{x} + 4$. Check: $f(g(x)) = \sqrt{2x - 9} + 4$ ✓. (Its domain requires $2x - 9 \ge 0$, i.e. $x \ge 4.5$.)

### Retention Anchors

**Core primitives**

- $f(g(x))$: $g$ is **inner** (touches $x$ first), $f$ is **outer** (applied last). Read from the inside out.
- A composite is built by **substituting the whole inner expression into the outer function's input slot**, using parentheses.
- Decomposing: evaluate at a number, find the **first** operation (inner) and the **last** operation (outer); verify by recomposing.

**Causal edges**

- Output of $g$ becomes the input of $f$ → order matters → $f(g(x)) \ne g(f(x))$ in general.
- Output of $g$ becomes the input of $f$ → the domain of $f$ constrains $g(x)$ → solve a condition on $g(x)$, then translate into $x$.
- $f(g(x)) \ne f(x) \cdot g(x)$: composing is *in series*, multiplying is *side by side*.
- Calculus link: a layered formula can only be handled one layer at a time, so seeing the layers is the prerequisite skill.

**Boundary conditions**

- The domain of a composite is $\{x : x \in \text{dom}(g)\ \text{and}\ g(x) \in \text{dom}(f)\}$. Find it from the chain, **before** simplifying.
- Decompositions are not unique; prefer the standard choice: simplest outer layer, everything inside as the inner layer.
- When solving a condition like $4 - x \ge 0$, multiplying or dividing by a negative **reverses** the inequality.

**Spiral links.** *Expression Trees: Terms and Factors* (ch01.it02): the last operation names the outer layer, and each layer is one level of the tree. *What Counts as a Function* (ch11.it01): each layer is itself a function, one output per input, which is why the chain still gives one output per input.
