## Limits as Approach

### Advance Organizer

You can already find a function's **value**: put in an input and read the output. Calculus also needs a second question: **what number are the outputs heading toward as the input gets close to some spot?** The answer can exist even when the function has no value at that spot.

| You already have | This unit adds | Next unit |
| --- | --- | --- |
| Values, graphs, holes, asymptotes | Limits and continuity from tables and graphs | Evaluating limits with algebra |

**Three refreshers you need first:**

- **Absolute value as distance:** $\lvert x-a\rvert$ is the distance between $x$ and $a$ on the number line. We need this first, because "close" means "a small distance apart."
- **Domain and piecewise rules:** the domain is the set of allowed inputs, and a piecewise function uses different rules on different parts of it.
- **Rational function graphs:** a canceled factor that makes the original denominator zero can leave a **hole** (one missing point), while a zero that remains in the denominator after cancelling gives a **vertical asymptote** (outputs grow without bound nearby).

The path is: distance → approach from both sides → approach from one side → compare with the value → continuity.

> [!question] Entry Prediction  
> Let $f(x)=\dfrac{x^2-4}{x-2}$. Before reading on, commit to two answers.
>
> 1. What is $f(2)$?
> 2. As $x$ gets close to $2$, do the outputs head toward a number? If so, which one?

> [!check]- Answer & Why
>
> 1. $f(2)$ is undefined, because the denominator is $0$ at $x=2$ and division by zero has no value.
> 2. The outputs head toward $4$. For every $x\neq 2$, $f(x)=x+2$, which is near $4$ when $x$ is near $2$.
>
> The two questions have different answers because the first asks about the point $2$, and the second asks about its neighbors.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bridge with a missing plank

Picture a sloping footbridge with one plank missing. The planks just before the gap are at heights $3.9$, $3.99$, and $3.999$ metres. The planks just after it are at $4.001$, $4.01$, and $4.1$ metres.

You can say the bridge is **aimed at** height $4$ at the gap, even though no plank is there. You learned this from the neighbors.

#### Representational: a table

Use $f(x)=\dfrac{x^2-4}{x-2}$ again.

| $x$ | $1.9$ | $1.99$ | $1.999$ | $2$ | $2.001$ | $2.01$ | $2.1$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | $3.9$ | $3.99$ | $3.999$ | undefined | $4.001$ | $4.01$ | $4.1$ |

Read **inward from both ends** toward the middle column. Both sides head toward $4$.

A table checks only a few inputs, so it suggests an answer without proving it. Here we can prove it. For $x\neq 2$:

$$
f(x)=\frac{(x-2)(x+2)}{x-2}=x+2
$$

Cancelling is allowed because $x-2$ is a factor and is not zero. Now measure how far the output is from $4$:

$$
\lvert f(x)-4\rvert=\lvert (x+2)-4\rvert=\lvert x-2\rvert
$$

The output's distance from $4$ **equals** the input's distance from $2$. To get the output within $0.000001$ of $4$, keep $x$ within $0.000001$ of $2$ (but not equal to $2$). The same works for any positive distance you choose.

#### Abstract: the rule

A **limit** is the number the outputs approach. We write

$$
\lim_{x\to a}f(x)=L
$$

and read it "the limit of $f(x)$ as $x$ approaches $a$ is $L$."

It means: **for every output closeness you demand, there is an input window around $a$ in which every $x$ other than $a$ gives $f(x)$ that close to $L$.**

| Piece | Meaning |
| --- | --- |
| $x\to a$ | $x$ gets close to $a$ from both sides |
| $0<\lvert x-a\rvert$ | $x$ is never $a$ itself |
| $\lvert f(x)-L\rvert$ small | the output is close to $L$ |

In this unit, a two-sided limit requires the function to be defined at inputs near $a$ on both sides. It need not be defined at $a$.

> [!question] Checkpoint 1  
> Let $h(x)=\dfrac{x^2-1}{x+1}$. Find $h(-1)$ and $\lim_{x\to -1}h(x)$. Justify the limit using distance.

> [!check]- Answer & Why  
> $h(-1)$ is undefined because the denominator is $0$.
>
> For $x\neq -1$, $h(x)=\dfrac{(x-1)(x+1)}{x+1}=x-1$. The outputs approach $-2$, since
>
> $$
> \lvert h(x)-(-2)\rvert=\lvert x+1\rvert=\lvert x-(-1)\rvert
> $$
>
> The output's distance from $-2$ equals the input's distance from $-1$, so $\lim_{x\to-1}h(x)=-2$.
>
> Move on once you can explain why $h(-1)$ being undefined does not block the limit.

#### One side at a time

Sometimes the two sides do different things. Consider

$$
p(x)=\begin{cases}x+1 & x<1\\ 5-x & x\ge 1\end{cases}
$$

| $x$ | $0.9$ | $0.99$ | $0.999$ | $1$ | $1.001$ | $1.01$ | $1.1$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $p(x)$ | $1.9$ | $1.99$ | $1.999$ | $4$ | $3.999$ | $3.99$ | $3.9$ |

A **one-sided limit** uses inputs from only one side of $a$:

- $\displaystyle\lim_{x\to 1^-}p(x)=2$ uses inputs **less than** $1$ (the left).
- $\displaystyle\lim_{x\to 1^+}p(x)=4$ uses inputs **greater than** $1$ (the right).

The small $-$ or $+$ names a **side**. It does not mean the number is negative or positive.

The rule connecting them is:

$$
\lim_{x\to a}f(x)=L \iff \lim_{x\to a^-}f(x)=L \text{ and } \lim_{x\to a^+}f(x)=L
$$

Since $2\neq 4$, $\lim_{x\to1}p(x)$ **does not exist**. The value $p(1)=4$ does not change this.

#### Limit versus value

The **value** $f(a)$ is what happens at $a$. The **limit** is what the neighbors head toward. Let

$$
g(x)=\begin{cases}x+2 & x\neq 2\\ 1 & x=2\end{cases}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="100%" style="max-width:420px" role="img" aria-label="Graph of g with a hole at (2,4) and a filled point at (2,1) (svg_diagram)">  
<title>Limit versus value (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="40" y1="260" x2="345" y2="260" />  
<line x1="98" y1="272" x2="98" y2="12" />  
<line x1="50" y1="226" x2="189" y2="127.5" stroke-width="2.5" />  
<line x1="199" y1="120.5" x2="323.6" y2="32.2" stroke-width="2.5" />  
<line x1="194" y1="260" x2="194" y2="130" stroke-dasharray="4 4" />  
<line x1="98" y1="124" x2="188" y2="124" stroke-dasharray="4 4" />  
<circle cx="194" cy="124" r="6" stroke-width="2" />  
</g>  
<g fill="currentColor" font-size="12">  
<circle cx="194" cy="226" r="6" />  
<polygon points="151.7,154 145.4,165.8 138.4,156" />  
<polygon points="236.3,94 249.6,92 242.6,82.2" />  
<text x="190" y="276">2</text>  
<text x="84" y="128">4</text>  
<text x="84" y="230">1</text>  
<text x="206" y="140">hole: limit is 4</text>  
<text x="206" y="230">dot: g(2) = 1</text>  
<text x="105" y="20">y = g(x) (svg_diagram)</text>  
</g>  
</svg>

Follow the arrows along the line: they lead to height $4$. The filled dot says the actual value is $1$. So $\lim_{x\to2}g(x)=4$ and $g(2)=1$.

#### Continuity

A function is **continuous at $a$** when all three of these are true:

1. $f(a)$ is defined.
2. $\lim_{x\to a}f(x)$ exists.
3. The two are equal: $\lim_{x\to a}f(x)=f(a)$.

In words, the place the neighbors point to is the place where the function actually is.

```mermaid
flowchart TD
    A["Look at inputs near a, not equal to a"] --> B{"Do left outputs approach a number?"}
    B -- No --> N["No limit at a"]
    B -- Yes --> C{"Do right outputs approach a number?"}
    C -- No --> N
    C -- Yes --> D{"Same number L?"}
    D -- No --> N
    D -- Yes --> E["Limit is L"]
    E --> F{"Is f(a) defined and equal to L?"}
    F -- Yes --> G["Continuous at a"]
    F -- No --> H["Not continuous at a"]
    N --> H
```

#### Worked Example: a hole and an asymptote

Study $r(x)=\dfrac{x-2}{(x-2)(x-3)}$ at $x=2$ and at $x=3$.

**Step 1: Find the excluded inputs.** The original denominator is zero at $2$ and $3$, so $r(2)$ and $r(3)$ are undefined. We check the original first because cancelling can hide an excluded input.

**Step 2: Simplify for allowed inputs.** $r(x)=\dfrac{1}{x-3}$ when $x\neq 2,3$. This shows the shape of the graph near each point.

**Step 3: Look near $2$.**

| $x$ | $1.9$ | $1.99$ | $2.01$ | $2.1$ |
| --- | --- | --- | --- | --- |
| $r(x)$ (rounded) | $-0.909$ | $-0.990$ | $-1.010$ | $-1.111$ |

Both sides suggest $-1$.

**Step 4: Justify it.**

$$
\lvert r(x)-(-1)\rvert=\frac{\lvert x-2\rvert}{\lvert x-3\rvert}
$$

If $x$ is within $0.5$ of $2$, then $\lvert x-3\rvert>0.5$, so the output error is at most $2\lvert x-2\rvert$. We can make that as small as we like, so $\lim_{x\to2}r(x)=-1$.

**Step 5: Look near $3$.**

| $x$ | $2.9$ | $2.99$ | $3.01$ | $3.1$ |
| --- | --- | --- | --- | --- |
| $r(x)$ | $-10$ | $-100$ | $100$ | $10$ |

The left side falls without bound and the right side rises without bound. Neither approaches a number, so there is no limit at $3$.

**Conclusion:** $x=2$ is a hole with a limit. $x=3$ is a vertical asymptote with no limit. $r$ is continuous at neither, because it has no value at either.

#### Faded Example

> [!question] Complete steps 2 to 4
>
> $$
> s(x)=\begin{cases}2x & x<3\\ 7 & x=3\\ x^2-3 & x>3\end{cases}
> $$
>
> **Step 1 (done):** Left of $3$, the rule is $2x$. Since $\lvert 2x-6\rvert=2\lvert x-3\rvert$, the left-hand limit is $6$.
>
> **Step 2:** Find the right-hand limit. Make a table at $3.1$, $3.01$, $3.001$.
>
> **Step 3:** Decide whether the two-sided limit exists.
>
> **Step 4:** Decide whether $s$ is continuous at $3$.

> [!check]- Answer & Why  
> **Step 2:** The outputs are $6.61$, $6.0601$, and $6.006001$, suggesting $6$. To justify this, note that $\lvert (x^2-3)-6\rvert=\lvert x-3\rvert\,\lvert x+3\rvert$. For $3<x<4$, $\lvert x+3\rvert<7$, so the error is less than $7\lvert x-3\rvert$, which can be made as small as we like.
>
> **Step 3:** Both sides give $6$, so $\lim_{x\to3}s(x)=6$.
>
> **Step 4:** $s(3)=7\neq 6$, so $s$ is not continuous at $3$. Changing the value at $3$ to $6$ would make it continuous.

### First-Principles Mechanism & Misconceptions

#### Why the limit ignores $f(a)$

The definition checks only inputs with $0<\lvert x-a\rvert$. Changing, adding, or removing the point at $a$ leaves every checked output unchanged, so the limit stays the same.

#### Why there cannot be two limits

Suppose someone claims the limit is both $4$ and $5$. Then nearby outputs must eventually be within $0.4$ of $4$ **and** within $0.4$ of $5$. Those two windows on the number line do not overlap, so no output can be in both.

#### Misconception 1: "The limit is $f(a)$ by definition"

> [!question] Predict  
> Using $g$ from the graph above, suppose we change $g(2)$ from $1$ to $100$. What happens to $\lim_{x\to2}g(x)$?

> [!check]- Answer & Why  
> **Refute:** The limit stays $4$. No input used by the limit changed. If the limit were $f(a)$ by definition, it would have jumped to $100$. The function $f$ from the start also has a limit at $2$ with no value there at all.
>
> **Repair:** Find the limit from the neighbors. Find the value from the point. Compare them only afterward.

#### Misconception 2: "A limit can never actually be reached"

> [!question] Predict  
> Let $c(x)=5$ for every $x$. Does $\lim_{x\to3}c(x)$ exist, given that the outputs already equal $5$?

> [!check]- Answer & Why  
> **Refute:** Yes, the limit is $5$. The distance $\lvert c(x)-5\rvert$ is always $0$, which meets every closeness demand. The outputs reach the limit everywhere.
>
> **Repair:** A limit neither requires nor forbids reaching. The rule $x\neq a$ is about the **input** being checked. It does not stop an **output** from equaling $L$.

**The other case also happens.** When you met $e$, you saw $\left(1+\frac1n\right)^n$ for growing whole numbers $n$:

| $n$ | $1$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- | --- |
| value (rounded) | $2$ | $2.5937$ | $2.7048$ | $2.7169$ |

These values approach $e\approx 2.71828$. None equals it, since each is rational and $e$ is irrational. Here $n$ grows without bound instead of approaching a number, but the idea of approach is the same.

#### Boundary condition: a table can mislead

Take $w(x)=\sin(\pi/x)$ near $0$, using radians.

| $x$ | $0.1$ | $0.01$ | $0.001$ |
| --- | --- | --- | --- |
| $w(x)$ | $0$ | $0$ | $0$ |

This suggests a limit of $0$. Now choose different inputs:

| $x$ | $2/5$ | $2/101$ | $2/1001$ |
| --- | --- | --- | --- |
| $w(x)$ | $1$ | $1$ | $1$ |

Arbitrarily close to $0$, the function keeps hitting both $0$ and $1$. This repeated swinging is called **oscillation**. The outputs never settle, so there is no limit. A table can expose a problem, but a few matching entries do not prove a limit.

### Contrasting Cases

**Same neighbors, different points.**

| Function at $x=2$ | Value | Limit | Continuous? |
| --- | --- | --- | --- |
| $\dfrac{x^2-4}{x-2}$ | undefined | $4$ | No: no value |
| $g(x)$ | $1$ | $4$ | No: they differ |
| $x+2$ | $4$ | $4$, since $\lvert (x+2)-4\rvert=\lvert x-2\rvert$ | Yes |

**Non-examples: three ways to have no limit.**

| Function | Point | What goes wrong |
| --- | --- | --- |
| $p(x)$ | $1$ | **Jump:** the sides approach $2$ and $4$ |
| $1/x^2$ | $0$ | **Unbounded:** both sides grow past every number |
| $\sin(\pi/x)$ | $0$ | **Oscillation:** outputs never settle |

Some books write $\lim_{x\to0}1/x^2=\infty$. This describes **how** the limit fails. The symbol $\infty$ is not a real number.

### Exit Check (Unassisted Production)

Answer without looking back, and write a reason for each claim.

> [!question] 1. Mechanism recall  
> Explain why changing $f(a)$ cannot change $\lim_{x\to a}f(x)$. Then state the three conditions for continuity at $a$.

> [!check]- Answer & Why  
> The limit uses only inputs with $x\neq a$, so changing the output at $a$ changes none of the outputs it examines.
>
> Continuity needs $f(a)$ defined, the limit existing, and the two equal. The last condition is needed because the first two can both hold while giving different numbers.

> [!question] 2. Discrimination  
> Both $m(x)=\dfrac{\lvert x\rvert}{x}$ and $n(x)=\dfrac{x^2}{x}$ are undefined at $0$. Which has a limit there?

> [!check]- Answer & Why  
> For $m$, outputs are $-1$ on the left and $1$ on the right. The sides disagree, so there is **no limit**.
>
> For $n$, outputs equal $x$ when $x\neq0$. Both sides approach $0$, so the limit is **$0$**.
>
> Being undefined at a point does not tell you whether a limit exists. The neighbors decide.

> [!question] 3. Novel transfer  
> A courier charges $50$ credits for a parcel over $0$ kg and up to $1$ kg, including $1$ kg. It charges $80$ credits above $1$ kg and up to $2$ kg. Find both one-sided limits at $1$ kg. Can changing only the price at exactly $1$ kg make the price function continuous there?

> [!check]- Answer & Why  
> The left-hand limit is $50$ and the right-hand limit is $80$. They differ, so there is no two-sided limit.
>
> Changing the price at exactly $1$ kg cannot help. It changes the value, while the disagreement is between the neighbors.

> [!question] 4. Build continuity  
> Choose $k$ so that this function is continuous at $5$:
>
> $$
> q(x)=\begin{cases}\dfrac{x^2-25}{x-5} & x\neq5\\ k & x=5\end{cases}
> $$

> [!check]- Answer & Why  
> For $x\neq5$, $q(x)=x+5$. Also $\lvert (x+5)-10\rvert=\lvert x-5\rvert$, so the limit is $10$.
>
> Continuity requires the value to equal the limit, so $k=10$. This fills the hole at the height the neighbors approach.

> [!question] 5. Spiral link: distance  
> Let $v(x)=\dfrac{2x^2-8}{x-2}$. How close to $2$ is close enough for $x$ (with $x\neq2$) to guarantee that $v(x)$ is within $0.01$ of $8$?

> [!check]- Answer & Why  
> For $x\neq2$, $v(x)=2(x+2)=2x+4$. Therefore
>
> $$
> \lvert v(x)-8\rvert=2\lvert x-2\rvert
> $$
>
> We need $2\lvert x-2\rvert<0.01$, so $0<\lvert x-2\rvert<0.005$ is enough.
>
> The input window is half the output tolerance because this function doubles distances.

### Retention Anchors

**Primitives**

- **Limit:** the number outputs approach as inputs approach $a$.
- **One-sided limit:** the same idea using only the left or only the right.
- **Value:** the output $f(a)$ at the point itself.
- **Continuity at $a$:** the value exists, the limit exists, and they match.

**Causal edges**

- The limit excludes $x=a$ → the value at $a$ cannot affect the limit.
- Both sides approach the same number → the two-sided limit exists.
- A jump, unbounded growth, or oscillation that never settles → no limit.
- Limit equals value → continuous.

**Refuted misconceptions**

- ✗ "The limit is $f(a)$ by definition." ✓ The limit comes from nearby inputs.
- ✗ "A limit can never be reached." ✓ Outputs may or may not equal it.
