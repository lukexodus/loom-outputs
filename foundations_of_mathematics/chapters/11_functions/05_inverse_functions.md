## Inverse Functions

### Advance Organizer

**Where this fits.** In the last unit you built functions by *composing* them (doing one function's job, then feeding its output into another). Earlier you also learned to *rearrange formulas*, meaning to solve a formula for a different letter. This unit joins the two ideas: an **inverse function** is a function that undoes another function, and you find it by rearranging.

**The problem it solves.** Many real questions run backwards. A formula turns a Celsius temperature into Fahrenheit, but you are holding a Fahrenheit reading and want the Celsius. In algebra, solving $f(x)=15$ means asking, "which input gives output 15?" An inverse answers that question for *every* output at once.

**Four ideas, in order:**

1. **One-to-one:** the condition that makes undoing possible.
2. **Inverse as undoing:** how to build the undoing function and prove it works.
3. **Domain restriction:** a repair for functions that are *not* one-to-one.
4. **Reflection in $y=x$:** what an inverse looks like on a graph.

> [!question] Entry Prediction  
> A machine takes a number, **doubles** it, then **adds 3**. You feed it a mystery number and out comes **11**.  
> (a) What number went in?  
> (b) Describe, in words, a second machine that would take *any* output of the first machine and return the original input. Pay attention to the **order** of its steps.
>
> Commit to answers before opening the check.
>
> > [!check]- Answer & Why  
> > (a) The input was **4**. Working backwards from 11: subtract 3 to get 8, then halve to get 4. Check forward: $2(4)+3=11$ ✓.
> >
> > (b) The second machine **subtracts 3, then halves**. The first machine's steps were *double, then add 3*. The undoing machine reverses both the steps *and their order*, because the last thing done must be the first thing undone. You already used this idea as "undoing operations from the outside in" when solving equations. An inverse function is that same idea packaged as a single function.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: converting temperatures

The formula $F=\tfrac{9}{5}C+32$ turns Celsius into Fahrenheit. Here are a few of its input-output pairs:

| Celsius in ($C$) | Fahrenheit out ($F$) |
| --- | --- |
| 0 | 32 |
| 10 | 50 |
| 100 | 212 |

To go back from Fahrenheit, rearrange the formula to solve for $C$ (the same skill as in "Rearranging Formulas"):

$$
F=\tfrac{9}{5}C+32 \;\Longrightarrow\; F-32=\tfrac{9}{5}C \;\Longrightarrow\; C=\tfrac{5}{9}(F-32).
$$

The result is a *new* function that takes $F$ in and gives $C$ out. It works because every Fahrenheit reading comes from **exactly one** Celsius temperature, so there is never any doubt about where to return to.

#### Representational: swap the columns

Take the table and swap the two columns. The inputs of the original become the outputs of the undoing function, and vice versa:

| In (original) | Out (original) | → | In (undoing) | Out (undoing) |
| --- | --- | --- | --- | --- |
| 0 | 32 |  | 32 | 0 |
| 10 | 50 |  | 50 | 10 |
| 100 | 212 |  | 212 | 100 |

The swapped table is a valid function table only if no input in its first column repeats with two different outputs. That is a condition on the *original* function, and it gets a name.

#### Abstract: the definitions

**One-to-one.** A function $f$ is **one-to-one** if different inputs always give different outputs. Equivalently, each output comes from exactly one input. On a graph, this means any horizontal line meets the graph **at most once**.

**Inverse.** If $f$ is one-to-one, its **inverse function**, written $f^{-1}$, is the function that undoes $f$:

$$
f^{-1}\big(f(x)\big)=x \ \text{ for every } x \text{ in the domain of } f,\qquad f\big(f^{-1}(y)\big)=y \ \text{ for every } y \text{ in the range of } f.
$$

Because the columns swap, the **domain of $f^{-1}$ is the range of $f$**, and the **range of $f^{-1}$ is the domain of $f$**.

#### Worked Example 1: find the inverse of $f(x)=3x-5$

| Step | Work | Why |
| --- | --- | --- |
| 1 | Write $y=3x-5$ | $y$ stands for the output; the goal is to get the input $x$ alone. |
| 2 | Add 5 to both sides: $y+5=3x$ | The last operation applied to $x$ was "subtract 5", so undo it first (outside in). |
| 3 | Divide both sides by 3: $x=\dfrac{y+5}{3}$ | Undo the first operation, "multiply by 3". Dividing by 3 is safe because $3\neq 0$. |
| 4 | Rename the input letter: $f^{-1}(x)=\dfrac{x+5}{3}$ | The letter is only a placeholder for "the input". Using $x$ for the input again is the usual convention. |

**Verify both compositions:**

$$
f^{-1}\big(f(x)\big)=\frac{(3x-5)+5}{3}=\frac{3x}{3}=x\ \checkmark \qquad f\big(f^{-1}(x)\big)=3\cdot\frac{x+5}{3}-5=(x+5)-5=x\ \checkmark
$$

Spot-check with numbers: $f(4)=7$ and $f^{-1}(7)=\frac{12}{3}=4$ ✓.

> [!question] Faded Example 1 — you finish it  
> Find the inverse of $f(x)=\dfrac{2x+1}{5}$. Steps 1 and 2 are done for you:
>
> 1. $y=\dfrac{2x+1}{5}$
> 2. Multiply both sides by 5: $5y=2x+1$
> 3. *(you)* ______
> 4. *(you)* ______
> 5. *(you)* Verify one composition.
>
> > [!check]- Answer & Why  
> > 3. Subtract 1: $5y-1=2x$. The last operation applied to $x$ was dividing by 5 and the one before it was adding 1, so after undoing the division, undo the addition.  
> > 4. Divide by 2: $x=\dfrac{5y-1}{2}$, so $f^{-1}(x)=\dfrac{5x-1}{2}$.  
> > 5. $f^{-1}\big(f(x)\big)=\dfrac{5\cdot\frac{2x+1}{5}-1}{2}=\dfrac{(2x+1)-1}{2}=\dfrac{2x}{2}=x$ ✓. The 5s cancel because $5\cdot\frac{1}{5}=1$, which is the inverse property of multiplication.

#### Representational check: what the swap does to a graph

Points of $f(x)=3x-5$ and the swapped points, which should lie on $f^{-1}(x)=\frac{x+5}{3}$:

| Point on $f$ | Swapped point | Is it on $f^{-1}$? |
| --- | --- | --- |
| $(0,-5)$ | $(-5,0)$ | $f^{-1}(-5)=0$ ✓ |
| $(1,-2)$ | $(-2,1)$ | $f^{-1}(-2)=1$ ✓ |
| $(2,1)$ | $(1,2)$ | $f^{-1}(1)=2$ ✓ |
| $(3,4)$ | $(4,3)$ | $f^{-1}(4)=3$ ✓ |

**The graph of $f^{-1}$ is the graph of $f$ with every ordered pair $(a,b)$ replaced by $(b,a)$.**

### First-Principles Mechanism & Misconceptions

#### Why swapping coordinates is a mirror image

Take any point $P=(a,b)$ and its swap $Q=(b,a)$, with $a\neq b$. Compare them to the line $y=x$:

- The **midpoint** of $PQ$ is $\left(\frac{a+b}{2},\frac{a+b}{2}\right)$. Its two coordinates are equal, so the midpoint lies **on** the line $y=x$.
- The **slope** of $PQ$ is $\dfrac{a-b}{b-a}=-1$. The line $y=x$ has slope $1$, and $1\cdot(-1)=-1$, so the two lines are **perpendicular**.

A line that passes through the midpoint of a segment and is perpendicular to it is that segment's perpendicular bisector, so $Q$ is the mirror image of $P$ across $y=x$. Since this holds for every point, **the graph of $f^{-1}$ is the reflection of the graph of $f$ in the line $y=x$.**

(svg_diagram) The curve $y=x^2$ for $x\ge 0$ and its reflection $y=\sqrt{x}$. Each point $(a,b)$ on one curve has its mirror $(b,a)$ on the other, and the dashed line $y=x$ is the mirror.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 280" role="img" aria-label="Graph of y = x squared for x at least 0, its reflection y = square root of x, and the mirror line y = x">  
 <title>(svg_diagram) y = x² (x ≥ 0) and y = √x are reflections in y = x</title>  
 <line x1="40" y1="240" x2="260" y2="240" stroke="currentColor" stroke-width="1" />  
 <line x1="40" y1="240" x2="40" y2="25" stroke="currentColor" stroke-width="1" />  
 <text x="262" y="244" font-size="12" fill="currentColor">x</text>  
 <text x="30" y="22" font-size="12" fill="currentColor">y</text>  
 <line x1="40" y1="240" x2="240" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
 <text x="222" y="34" font-size="12" fill="currentColor">y = x</text>  
 <polyline fill="none" stroke="currentColor" stroke-width="2" points="40,240 52.5,236.9 65,227.5 77.5,211.9 90,190 102.5,161.9 115,127.5 127.5,86.9 140,40" />  
 <text x="146" y="48" font-size="12" fill="currentColor">y = x² (x ≥ 0)</text>  
 <polyline fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="2 3" points="40,240 43.1,227.5 52.5,215 68.1,202.5 90,190 118.1,177.5 152.5,165 193.1,152.5 240,140" />  
 <text x="196" y="168" font-size="12" fill="currentColor">y = √x</text>  
 <circle cx="115" cy="127.5" r="3.5" fill="currentColor" />  
 <text x="60" y="124" font-size="11" fill="currentColor">(1.5, 2.25)</text>  
 <circle cx="152.5" cy="165" r="3.5" fill="currentColor" />  
 <text x="158" y="185" font-size="11" fill="currentColor">(2.25, 1.5)</text>  
 <line x1="115" y1="127.5" x2="152.5" y2="165" stroke="currentColor" stroke-width="1" stroke-dasharray="1 3" />  
</svg>

#### Why "one-to-one" is exactly the condition

Swapping the columns of a function's table gives a valid function only if no new input (an old output) has two different new outputs. That happens exactly when no output of $f$ came from two different inputs, which is the definition of one-to-one. So:

> **$f$ has an inverse function $\iff$ $f$ is one-to-one.**

If $f$ is not one-to-one, the swapped table breaks the rule "one output per input."

#### Why check both compositions

One check can fool you. Let $f(x)=x^2$ on all real numbers and try $g(x)=\sqrt{x}$ as its "undo":

- $g\big(f(x)\big)=\sqrt{x^2}=|x|$, which is **not** $x$ when $x$ is negative (try $x=-3$: you get $3$).
- $f\big(g(x)\big)=(\sqrt{x})^2=x$ for $x\ge 0$, which looks fine.

Only one of the two compositions exposes the failure, so verify both. Verification also keeps the domains honest, which Worked Example 2 shows.

#### Worked Example 2: the inverse's domain comes from the range

Let $f(x)=\sqrt{x+2}$. Its natural domain is $x\ge -2$ (the radicand must be non-negative), and its outputs are all $\ge 0$, since a principal root is never negative.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $y=\sqrt{x+2}$, with $y\ge 0$ | Record the range now; it will become the inverse's domain. |
| 2 | Square both sides: $y^2=x+2$ | Undo the root. Squaring is irreversible in general, but here $y\ge 0$ is known, so no information is lost. |
| 3 | $x=y^2-2$ | Undo the "+2". |
| 4 | $f^{-1}(x)=x^2-2$, **domain $x\ge 0$** | The domain is the range of $f$, not "all real numbers", even though $x^2-2$ is defined for any $x$. |

Verify: $f^{-1}\big(f(x)\big)=(\sqrt{x+2})^2-2=x$ for $x\ge -2$ ✓. And $f\big(f^{-1}(x)\big)=\sqrt{x^2-2+2}=\sqrt{x^2}=|x|$, which equals $x$ **only because $x\ge 0$**. Without the domain restriction, this check would fail for negative $x$.

#### Misconception 1: "$f^{-1}(x)=\dfrac{1}{f(x)}$"

**Predict.** For $f(x)=2x+3$, a student writes $f^{-1}(x)=\dfrac{1}{2x+3}$. Test it at $f(1)$.

**Refute.** $f(1)=5$. If $f^{-1}$ undoes $f$, then $f^{-1}(5)$ must return $1$. The student's rule gives $\frac{1}{2\cdot5+3}=\frac1{13}\ne 1$. Even more directly, $\frac{1}{f(x)}$ takes the *reciprocal of the output*, which is a different operation from undoing.

**Repair.** The symbol $f^{-1}$ is a name for "the undoing function", **not** a negative exponent. The true inverse is $f^{-1}(x)=\dfrac{x-3}{2}$, and $f^{-1}(5)=1$ ✓. The reciprocal rule $x^{-1}=\frac1x$ applies to numbers, while $f^{-1}$ is notation for a function. When you mean "one over $f(x)$," write $\dfrac{1}{f(x)}$.

#### Misconception 2: "Every function has an inverse function"

**Predict.** Take $f(x)=x^2$ on all real numbers. What does an undoing function return when given $9$?

**Refute.** Both $f(3)=9$ and $f(-3)=9$. An undoing function would have to return $3$ *and* $-3$ for the single input $9$. That violates "one output per input," so no function can do the job. The same failure appears for $f(x)=5$ (a constant), where every input gives output 5, or for $f(x)=|x|$.

**Repair.** Inverse functions exist only for one-to-one functions. When a function fails the test, you can often **restrict its domain** (below) to a piece that passes it.

#### Domain restriction: shrink the inputs until the function is one-to-one

A **domain restriction** means deciding to use only some of the allowed inputs. For $x^2$, keep only $x\ge 0$. Now 3 and $-3$ no longer compete, since only 3 is allowed. Call the restricted function $g(x)=x^2,\ x\ge 0$.

- $g$ is one-to-one (a horizontal line meets the graph at most once).
- Its range is $y\ge 0$.
- Solve $y=x^2$ with $x\ge 0$ using the square-root property: $x=\sqrt{y}$, with no $\pm$ needed because the restriction already chose the non-negative root.
- So $g^{-1}(x)=\sqrt{x}$, with domain $x\ge 0$.

**Default stated:** we restricted to $x\ge 0$. Restricting to $x\le 0$ is equally valid and gives $g^{-1}(x)=-\sqrt{x}$. The restriction is a choice you must declare, and *different restrictions give different inverses*.

```mermaid
flowchart TD
  A["Given f(x) and its domain"] --> B{"Can two different inputs give the same output?"}
  B -- "No: f is one-to-one" --> C["Write y = f(x) and solve for x"]
  C --> D["Rename the input letter to get f inverse"]
  D --> E["Domain of f inverse = range of f"]
  E --> F["Verify BOTH compositions give x"]
  B -- "Yes: not one-to-one" --> G["Restrict the domain to one piece"]
  G --> B
```

### Contrasting Cases

| Function | One-to-one? | Evidence | Inverse |
| --- | --- | --- | --- |
| $f(x)=3x-5$ | Yes | Different inputs always differ after "×3, −5" | $\dfrac{x+5}{3}$ |
| $f(x)=\dfrac1x$, $x\ne 0$ | Yes | $\frac1a=\frac1b$ forces $a=b$ | $\dfrac1x$ — **itself** ("self-inverse"); $x\neq 0$ |
| $g(x)=x^2,\ x\ge 0$ | Yes (after restriction) | Only non-negative inputs allowed | $\sqrt{x}$, $x\ge 0$ |
| **Non-example:** $f(x)=x^2$, all reals | **No** | $f(2)=f(-2)=4$ | none as a function |
| **Non-example:** $f(x)=|x|$ | **No** | $f(1)=f(-1)=1$ | none as a function |

**What to notice.**

- Row 2 is a sharp contrast with Misconception 1: for $f(x)=\frac1x$, the true inverse equals $f$, yet the "reciprocal" rule $\frac{1}{f(x)}$ gives $x$, which is a different function. Both statements can be tested and only one passes.
- Rows 1–3 all pass the horizontal-line test and all can be solved for $x$ uniquely. Both non-examples fail it for the same reason: a repeated output.
- Row 3 and its non-example differ **only in the domain**. The formula $x^2$ is identical, which shows that *the domain is part of the function*.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) Why must an undoing function reverse the *order* of the original steps? (b) What two statements must you verify to prove $g$ is the inverse of $f$?
>
> > [!check]- Answer & Why  
> > (a) The original function does step A, then step B, so the last step applied is B. Only by removing B first do you get back to the value A produced, and then A can be removed. Undoing A first would act on a value that B has already changed. This is "outside in" from solving equations.  
> > (b) Verify $g\big(f(x)\big)=x$ for all $x$ in the domain of $f$, **and** $f\big(g(x)\big)=x$ for all $x$ in the domain of $g$ (which is the range of $f$). Each check can hide a failure the other exposes, as with $\sqrt{x^2}=|x|$.

> [!question] 2. Discrimination  
> For each, state whether it has an inverse function *as written*. If not, say how to repair it.  
> (a) $f(x)=5-2x$  
> (b) $h(x)=x^2-3$, all real $x$  
> (c) $k(x)=x^2-3$, with $x\ge 0$  
> (d) $m(x)=|x|$
>
> > [!check]- Answer & Why  
> > (a) **Yes.** It is "multiply by $-2$, then add 5", which never gives the same output for different inputs.  
> > (b) **No.** $h(2)=h(-2)=1$. Repair: restrict to $x\ge 0$ or to $x\le 0$.  
> > (c) **Yes.** The restriction removes the repeats. Solving $y=x^2-3$ gives $x=\sqrt{y+3}$, so $k^{-1}(x)=\sqrt{x+3}$ with domain $x\ge -3$ (the range of $k$).  
> > (d) **No.** $m(1)=m(-1)=1$. Repair: restrict to $x\ge 0$, where $m(x)=x$ and $m$ is its own inverse.

> [!question] 3. Novel transfer  
> Let $f(x)=\dfrac{3}{x+2}$ with $x\neq -2$. Find $f^{-1}(x)$, state its domain, and verify $f^{-1}\big(f(x)\big)=x$.
>
> > [!check]- Answer & Why  
> > Write $y=\dfrac{3}{x+2}$. A fraction is $0$ only when its numerator is $0$, and $3\ne 0$, so $y\ne 0$ (the range is all $y\ne 0$).  
> > Multiply both sides by $x+2$ (nonzero by the domain): $y(x+2)=3$. Divide by $y$ (nonzero, shown above): $x+2=\dfrac{3}{y}$. So $x=\dfrac{3}{y}-2$.  
> > Therefore $f^{-1}(x)=\dfrac{3}{x}-2$, with domain $x\ne 0$.  
> > Verify: $f^{-1}\big(f(x)\big)=\dfrac{3}{\frac{3}{x+2}}-2=(x+2)-2=x$ ✓. The excluded values in the domain of $f^{-1}$ come from the range of $f$, and the "hidden division by zero" rule explains why dividing by $y$ was allowed.

> [!question] 4. Spiral link — linear equations and the coordinate plane  
> Let $f(x)=2x+7$. (a) Solve $2x+7=15$ the usual way. (b) Find $f^{-1}$ and use it on 15. (c) Name one point on the graph of $f$ and its mirror point on the graph of $f^{-1}$, and say what line they reflect across.
>
> > [!check]- Answer & Why  
> > (a) Subtract 7: $2x=8$; divide by 2: $x=4$.  
> > (b) $f^{-1}(x)=\dfrac{x-7}{2}$, so $f^{-1}(15)=\dfrac{8}{2}=4$. The two methods agree because **solving $f(x)=c$ is the same as applying $f^{-1}$ to both sides**: the "same operation on both sides" rule performed by the inverse.  
> > (c) $(4,15)$ is on the graph of $f$ and $(15,4)$ is on the graph of $f^{-1}$. They are mirror images across the line $y=x$.

### Retention Anchors

**Lean primitives**

- **One-to-one:** different inputs always give different outputs; a horizontal line meets the graph at most once.
- **Inverse:** the function $f^{-1}$ with $f^{-1}(f(x))=x$ and $f(f^{-1}(y))=y$.
- **Domain restriction:** choose a piece of the domain on which the function is one-to-one; the choice must be declared.
- **Reflection:** $(a,b)\leftrightarrow(b,a)$; the graph of $f^{-1}$ is the graph of $f$ mirrored in $y=x$.

**Causal edges**

- Undo operations *outside in* because the last-applied step must be removed first.
- Swapping columns gives a function **only if** $f$ is one-to-one, since otherwise an input would get two outputs.
- Domain of $f^{-1}$ = range of $f$; range of $f^{-1}$ = domain of $f$.
- Midpoint on $y=x$ plus slope $-1$ means the swapped points are mirror images.
- Verify **both** compositions; one can pass while the other fails.

**Refuted misconceptions**

- $f^{-1}(x)\ne\dfrac{1}{f(x)}$; the $-1$ is notation for "undoes", not a power. (Test: $f(x)=2x+3$ at $x=1$.)
- Not every function has an inverse function; $x^2$ on all reals and $|x|$ fail because two inputs share an output. Restricting the domain can repair them.

**Looking ahead.** The next unit studies quadratic functions in depth. The restricted-$x^2$ and $\sqrt{x}$ pair from this unit is one tool you will reuse there.
