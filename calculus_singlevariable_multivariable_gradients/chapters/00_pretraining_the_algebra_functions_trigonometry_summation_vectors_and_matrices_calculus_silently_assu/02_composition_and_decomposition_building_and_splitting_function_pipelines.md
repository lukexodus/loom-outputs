## Composition and decomposition: building and splitting function pipelines

### Advance Organizer

**Where you are.** This is the second unit of the pre-training chapter. It covers the algebra, functions, trigonometry, summation, vectors, and matrices that calculus silently assumes. Last unit you met the **function**: a rule that gives exactly one output for each input, written $f(x)$, with a **domain** (the inputs the rule accepts), a **range** (the outputs it can produce), and a **graph** (the points $(x, f(x))$).

**The problem this unit solves.** Real formulas are rarely one rule. The formula $(3x+1)^5$ does two jobs in sequence: it builds $3x+1$, then raises the result to the fifth power. Almost every derivative you will compute later is a derivative of a formula made of stages like this. Before you can handle the rate of change of a multi-stage formula, you need two skills:

1. **Build** a multi-stage pipeline by feeding one function's output into another.
2. **Split** a given formula back into its stages.

**Four ideas, nothing else:**

- **Composition:** $(f\circ g)(x) = f(g(x))$, evaluated inside-out.
- **Decomposition:** splitting a formula into an *inner* and an *outer* function.
- **Order matters:** $f\circ g$ and $g\circ f$ usually differ.
- **A boundary:** the pipeline works only where the inner output is an input the outer function accepts.

---

> [!question] Entry Prediction  
> Let $g(x) = x + 3$ ("add 3") and $f(x) = x^2$ ("multiply the input by itself"). Write down your guesses, without looking ahead, for:
>
> 1. $f(g(2))$
> 2. $g(f(2))$
>
> Are they the same number or different? Commit to an answer before opening the key.

> [!check]- Answer & Why
>
> 1. $f(g(2))$: the parentheses say $g$ acts first. $g(2) = 5$, then $f(5) = 5\cdot 5 = 25$.
> 2. $g(f(2))$: now $f$ acts first. $f(2) = 4$, then $g(4) = 7$.
>
> They differ ($25$ vs $7$). The innermost parentheses run first, so swapping which function sits inside changes what the other function receives. If you guessed "the same", the intuition came from addition and multiplication of numbers, where order often doesn't matter. Functions fed into each other don't behave that way.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case (a ripple)

A pebble hits still water. A circular ripple spreads out, and its radius is $2$ meters for every second that has passed. Two facts, each a function:

- **Radius from time:** $g(t) = 2t$ (input: seconds, output: meters)
- **Area from radius:** $f(r) = \pi r^2$ (input: meters, output: square meters; from your circle-area formula)

You want the area of the ripple at $t = 3$ seconds. No single step gets there, so you chain two:

| Stage | Computation | Result |
| --- | --- | --- |
| Start with the input | $t = 3$ | $3$ |
| Inner function $g$ | $g(3) = 2\cdot 3$ | $6$ (a radius) |
| Outer function $f$ | $f(6) = \pi\cdot 6^2$ | $36\pi$ (an area) |

The **middle value** (the radius $6$) is the hand-off point. It is $g$'s output and $f$'s input.

#### Step 2: The structure (a picture)

```mermaid
flowchart LR
  A["input x"] --> B["inner function g (runs first)"]
  B --> C["middle value u = g(x)"]
  C --> D["outer function f (runs second)"]
  D --> E["output f(g(x))"]
```

Read it left to right. The only connection between the two machines is the middle value $u$. The outer machine never sees $x$. It sees only what the inner machine handed over.

#### Step 3: The abstract statement

The **composition** of $f$ after $g$ is a new function:

$$
(f\circ g)(x) = f\big(g(x)\big)
$$

Read "$f\circ g$" as "$f$ after $g$". The recipe, always inside-out:

1. Compute $u = g(x)$.
2. Compute $f(u)$.

For the ripple, the single formula is $A(t) = f(g(t)) = \pi\,(2t)^2$. At $t = 3$ it gives $\pi\cdot 6^2 = 36\pi$, the same as the table.

**Naming note.** The letter inside a function's brackets is only a placeholder. $f(r) = \pi r^2$ and $f(u) = \pi u^2$ are the same rule. Using $u$ for the middle value just avoids confusing it with the original $x$.

**Invariant to remember:** *the inner function's output becomes the outer function's input, and the inner function always runs first.*

**Why order matters, in the ripple.** $f$ expects a radius in meters. If you reversed the order, you would be feeding an area into a machine that expects a time. The rule still produces numbers, but they mean nothing physical. In general, each function accepts a particular kind of input, so the two orders usually behave differently.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: split $(3x+1)^5$

Goal: find an inner function $g$ and an outer function $f$ so that $f(g(x)) = (3x+1)^5$.

**Step 1: Find the last operation.** Imagine entering $x = 2$ on a calculator. You press: $\times 3$, then $+1$, then raise to the fifth power. The final key pressed is "raise to the fifth power".  
*Why this works:* the last operation is the one that touches everything built so far, so it must be the outer function.

**Step 2: Name the outer function.** The outer rule is "take the middle value and raise it to the fifth power":

$$
f(u) = u^5
$$

**Step 3: Name the inner function.** Whatever feeds the last operation is the inner function. Here that is the stuff in brackets:

$$
g(x) = 3x + 1
$$

**Step 4: Confirm by evaluating both ways at $x = 2$.**

- Original formula: $(3\cdot 2 + 1)^5 = 7^5$.
- Pipeline: $g(2) = 7$, then $f(7) = 7^5$.

Both give $7^5 = 7\cdot7\cdot7\cdot7\cdot7 = 16807$. The pipeline reproduces the formula.

*Note:* you never needed to multiply the brackets out. Decomposition only labels the stages, so it needs no rewriting of the formula.

#### Faded example: split $\dfrac{1}{x^2 + 4}$

Fill in each blank yourself, then open the key.

> [!question] Faded step
>
> 1. The last operation when evaluating at $x = 3$ is: "take $1$ divided by the number so far". Write the outer function $f(u) = \;\_\_\_$.
> 2. Write the inner function $g(x) = \;\_\_\_$.
> 3. Run the pipeline at $x = 3$: $g(3) = \_\_\_$, then $f(g(3)) = \_\_\_$.
> 4. Is there any $x$ for which this pipeline fails? Think about what $f$ cannot accept.

> [!check]- Answer & Why
>
> 1. $f(u) = \dfrac{1}{u}$. Division is the last thing done to the quantity built earlier.
> 2. $g(x) = x^2 + 4$. This is what feeds the division.
> 3. $g(3) = 3\cdot 3 + 4 = 13$, then $f(13) = \dfrac{1}{13}$.
> 4. $f(u) = 1/u$ fails only when $u = 0$ (you cannot divide by zero). The inner output $x^2+4$ is never below $4$, because $x\cdot x$ is never negative. So $u = 0$ never occurs, and the pipeline works for every $x$.

#### The boundary: composition is not always defined

The domain rule for a composition: **$(f\circ g)(x)$ exists only if $x$ is accepted by $g$ *and* $g(x)$ is accepted by $f$.**

Take the outer rule $f(u) = \sqrt{u}$ (square root). In the real numbers we use here, it accepts only $u \ge 0$. Take $g(x) = 1 - x^2$. The composition is $\sqrt{1-x^2}$. Run it on several inputs:

| $x$ | $u = 1 - x^2$ | Does $f$ accept $u$? | $\sqrt{u}$ |
| --- | --- | --- | --- |
| $-2$ | $-3$ | no | undefined |
| $-1$ | $0$ | yes | $0$ |
| $0$ | $1$ | yes | $1$ |
| $0.6$ | $0.64$ | yes | $0.8$ |
| $1$ | $0$ | yes | $0$ |
| $1.1$ | $-0.21$ | no | undefined |
| $2$ | $-3$ | no | undefined |

The pipeline works exactly when $x\cdot x \le 1$, which happens when $x$ lies between $-1$ and $1$ inclusive. Once $x$ is bigger than $1$ in size, $x\cdot x$ is bigger than $1$, which makes $1 - x^2$ negative.

**Geometric meaning.** Picture a circle of radius $1$ centered at the origin. A point at horizontal position $x$ and height $y$ on its upper half is at distance $1$ from the origin. By the Pythagorean theorem, $x^2 + y^2 = 1$, so $y = \sqrt{1-x^2}$. So $\sqrt{1-x^2}$ is the *height of the upper half-circle above position $x$*, and the circle only exists for $x$ from $-1$ to $1$. The algebraic domain restriction and the geometric picture are the same fact.

#### Misconception repair

**Misconception A: "$f(g(x))$ means $f(x)\cdot g(x)$."**  
The brackets signal *input*, not multiplication. Compare the two structures:

```mermaid
flowchart TB
  subgraph COMP["Composition f(g(x)): machines in series"]
    x1["x"] --> g1["g"] --> u1["u"] --> f1["f"] --> y1["f(g(x))"]
  end
  subgraph PROD["Product f(x)*g(x): machines in parallel"]
    x2["x"] --> f2["f"] --> a2["f(x)"]
    x2 --> g2["g"] --> b2["g(x)"]
    a2 --> m2["multiply"]
    b2 --> m2
    m2 --> y2["f(x) times g(x)"]
  end
```

With $f(x) = x^2$, $g(x) = x+3$, at $x = 2$:

- Composition: $f(g(2)) = f(5) = 25$.
- Product: $f(2)\cdot g(2) = 4\cdot 5 = 20$.

Different numbers, because the structures are different. In the product, both machines get the same input $x$. In the composition, $f$ never sees $x$.

**Misconception B: "$f(g(x)) = g(f(x))$."**  
The entry prediction already refuted this: $f(g(2)) = 25$ but $g(f(2)) = 7$. As formulas, $f(g(x)) = (x+3)^2$ ("add 3, then multiply by itself") while $g(f(x)) = x^2 + 3$ ("multiply by itself, then add 3"). Different instruction sequences give different results. **Boundary:** some special pairs *do* agree, for instance $f(x) = x+1$ and $g(x) = x+2$ give $x+3$ either way. So equality is a coincidence of particular functions, never something you may assume.

---

#### Looking ahead: why this skill carries so much weight

[Preview only; none of this is needed to finish the unit.] Later, you will measure how fast an output changes when its input is nudged. Called the *derivative*, this idea gets defined carefully in a later chapter. The **chain rule** will say that for a pipeline, the rate of the whole equals the rates of the stages *combined*, and you can only apply it if you can first identify the stages. This unit builds exactly that identification skill. It matters well beyond single-input formulas:

- **Physics:** a ball's height depends on time, $h(t)$, and its stored energy depends on height. The energy over time is a composition: height after time.
- **Machine learning:** a model with parameters is a pipeline. A tiny three-stage example is $z = 2x - 1$, then $a = \max(0, z)$ (keep $z$ if positive, else $0$), then $\text{loss} = (a - 3)^2$. At $x = 4$: $z = 7$, $a = 7$, loss $= 16$. Training adjusts parameters using the rate of the *whole* chain, which the multivariable chain rule (later) builds from the rates of each stage.
- **Several inputs:** a stage can take several numbers, like $g(x, y)$, and still output one number to hand to the next stage. The composition idea is identical.

---

### Exit Check (Production & Transfer)

Attempt each question unaided before opening its key.

> [!question] Exit Check 1 (causal explanation)  
> A classmate says: "$f(g(x))$ and $g(f(x))$ are the same, since you're just using both functions." Using $f(x) = x^2$ and $g(x) = x+3$ at $x = 1$, show what goes wrong, and explain in one sentence *why* swapping the order changes the result.

> [!check]- Answer & Why  
> $f(g(1))$: $g(1) = 4$, then $f(4) = 16$. $g(f(1))$: $f(1) = 1$, then $g(1) = 4$. So $16 \ne 4$. Swapping the order changes what the second machine receives. The outer function only ever sees the inner function's *output*, so a different inner function means a different input to the outer one. A common slip here is computing $f(1)\cdot g(1) = 1\cdot 4 = 4$. That is the product structure, not either composition.

> [!question] Exit Check 2 (novel decomposition + boundary)  
> Consider $\sqrt{25 - x^2}$.  
> (a) Name an inner function $g$ and an outer function $f$.  
> (b) Evaluate the pipeline at $x = 3$.  
> (c) Is $x = 6$ allowed? Explain using $f$'s domain.  
> (d) The Pythagorean theorem gives a geometric reading of the answer to (b). What is it?

> [!check]- Answer & Why  
> (a) The last operation is the square root, so $f(u) = \sqrt{u}$ and $g(x) = 25 - x^2$.  
> (b) $g(3) = 25 - 9 = 16$, then $f(16) = 4$.  
> (c) No. $g(6) = 25 - 36 = -11$, which is negative, and $f$ accepts only $u \ge 0$. The composition is defined only where $x\cdot x \le 25$, that is, $x$ from $-5$ to $5$.  
> (d) $\sqrt{25 - x^2}$ is the height of the upper half of a circle of radius $5$ at horizontal position $x$. At $x = 3$ the height is $4$, which matches the right triangle with legs $3$ and $4$ and hypotenuse $5$ ($9 + 16 = 25$).

> [!question] Exit Check 3 (transfer: three stages)  
> A pipeline has three stages: $z = 2x - 1$, then $a = \max(0, z)$, then $\text{loss} = (a-3)^2$.  
> (a) Evaluate it at $x = 1$ and at $x = 0$.  
> (b) Write it as a composition of three functions $h\circ k\circ m$, stating which one runs first.  
> (c) At $x = 0$, the middle value $z$ is $-1$ but $a$ is $0$. What does that tell you about how information moves through the pipeline?

> [!check]- Answer & Why  
> (a) At $x = 1$: $z = 1$, $a = 1$, loss $= (1-3)^2 = 4$. At $x = 0$: $z = -1$, $a = \max(0,-1) = 0$, loss $= (0-3)^2 = 9$.  
> (b) $m(x) = 2x - 1$ runs first, $k(z) = \max(0, z)$ second, $h(a) = (a-3)^2$ last. So $\text{loss} = h(k(m(x)))$, evaluated innermost first.  
> (c) The last stage sees only $a$, never $z$ or $x$. A stage that clips a value to $0$ hides the original from everything after it. This is a direct consequence of "the outer function sees only the inner output".

---

### Retention Anchors

**Core primitives**

- $(f\circ g)(x) = f(g(x))$: run $g$ first, hand its output to $f$.
- **Inner function** runs first; **outer function** runs last. The **middle value** is the only link between them.
- **Decomposing:** the last operation of the formula is the outer function; what feeds it is the inner function.

**Causal edges**

- The outer function sees only the inner function's output, never the original input.
- Swapping the order changes what each function receives, so $f\circ g \ne g\circ f$ in general (e.g. $(x+3)^2$ vs $x^2+3$).
- $f(g(x))$ is *series* (output feeds input); $f(x)\cdot g(x)$ is *parallel* (same input, outputs multiplied).

**Boundary conditions**

- $(f\circ g)(x)$ exists only if $x$ is in $g$'s domain **and** $g(x)$ is in $f$'s domain (e.g. $\sqrt{1-x^2}$ needs $-1\le x\le 1$).
- Equality $f\circ g = g\circ f$ can occur for special pairs, but it must never be assumed.
- Decomposition is not unique in general. We take the *last operation* as the outer function so that each stage is as simple as possible.

**Bridge forward:** every stage in a pipeline contributes its own rate of change, so identifying the stages correctly is the first step of the chain rule used in physics and machine learning.
