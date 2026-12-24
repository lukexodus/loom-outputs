## Derivatives as Local Sensitivity

### Advance Organizer

A neural network is a very long calculation with many adjustable numbers inside it. To improve it, you need to answer one question about each number: **if I nudge it slightly, does the output go up or down, and how strongly?**

A **nudge** is a small change added to an input. **Sensitivity** means how strongly the output reacts to that nudge. This unit answers the question for one input. The next unit gives shortcut rules, and later, *backpropagation* (the method for computing these answers throughout a network) builds on them.

**Two refreshers:**

- **Functions and algebra (ch00.it03):** composition feeds one function's output into another, and algebra moves such as distributing let you rewrite the result without changing its value.
- **Floating-point numbers (ch00.it06):** a float keeps a limited number of mantissa bits, so there are gaps between storable numbers, and results are rounded to a storable one.

> [!question] Entry Prediction  
> Let $f(w) = (3w-5)^2$. At $w = 2$ the output is $1$. You change $w$ from $2$ to $2.01$. About how much does the output change?
>
> (a) $+0.005$ (b) $+0.01$ (c) $+0.03$ (d) $+0.06$
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **(d).** The inside, $3w-5$, goes from $1$ to $1.03$. Squaring gives $1.0609$, so the change is $+0.0609$, about **6 times** the nudge.
>
> - (a) uses output ÷ input ($1/2$), which is not how changes work.
> - (b) assumes the output moves as much as the input.
> - (c) stops after the inside step and forgets the squaring.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: turn the dial by less and less

Picture a machine with a dial $w$ and a meter showing $(3w-5)^2$. The dial sits at $2$. Call the nudge $h$. For each $h$, record how far the meter moves **per unit of dial movement**.

| $h$ (nudge) | new input $2+h$ | new output | output change | change ÷ $h$ |
| --- | --- | --- | --- | --- |
| $1$ | $3$ | $16$ | $15$ | $15$ |
| $0.1$ | $2.1$ | $1.69$ | $0.69$ | $6.9$ |
| $0.01$ | $2.01$ | $1.0609$ | $0.0609$ | $6.09$ |
| $0.001$ | $2.001$ | $1.006009$ | $0.006009$ | $6.009$ |
| $-0.001$ | $1.999$ | $0.994009$ | $-0.005991$ | $5.991$ |
| $-0.1$ | $1.9$ | $0.49$ | $-0.51$ | $5.1$ |

As the nudge shrinks from either side, the last column closes in on $6$.

#### Representational: what the table looks like on a graph

Each "change ÷ $h$" is the steepness of a straight line through two points of the curve. Such a line is called a **secant**. As the second point slides toward $(2, 1)$, the secant swings toward one particular line, called the **tangent**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 330" width="100%" font-family="sans-serif" font-size="12">  
<title>Secant lines settling toward slope 6 (svg_diagram)</title>  
<rect x="0" y="0" width="580" height="330" fill="`#ffffff`" />  
<text x="60" y="16" fill="`#111111`" font-size="13">Secants settle toward slope 6 (svg_diagram)</text>  
<line x1="60" y1="275" x2="480" y2="275" stroke="`#555555`" />  
<line x1="60" y1="25" x2="60" y2="290" stroke="`#555555`" />  
<g fill="`#333333`">  
<text x="194" y="307">w = 2</text><text x="309" y="307">2.5</text><text x="429" y="307">3</text>  
<text x="44" y="279">0</text><text x="44" y="204">5</text><text x="37" y="129">10</text><text x="37" y="54">15</text>  
</g>  
<polyline fill="none" stroke="`#111111`" stroke-width="2.5" points="60,265 83,271 122,275 153,273 177,268 200,260 223,250 247,237 270,221 293,202 317,181 340,157 363,131 387,102 410,70 433,35" />  
<line x1="200" y1="260" x2="433" y2="35" stroke="`#c0392b`" stroke-width="1.5" />  
<line x1="200" y1="260" x2="433" y2="102" stroke="`#d68910`" stroke-width="1.5" />  
<line x1="142" y1="283" x2="433" y2="170" stroke="`#1f618d`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="200" cy="260" r="4.5" fill="`#111111`" />  
<text x="171" y="250" fill="`#111111`">(2, 1)</text>  
<text x="415" y="38" text-anchor="end" fill="`#c0392b`">h = 1: slope 15</text>  
<text x="440" y="104" fill="`#a35f00`">h = 0.5: slope 10.5</text>  
<text x="440" y="173" fill="`#1f618d`">tangent: slope 6</text>  
</svg>

#### Abstract: the invariant rule

**1. Difference quotient.** The output change divided by the input change:

$$
\frac{f(w+h) - f(w)}{h}, \qquad h \neq 0
$$

It is a *difference* (of outputs) over a *quotient's* divisor, the difference in inputs.

**2. Limit.** The single number that an expression gets as close to as you like, provided $h$ is close enough to $0$ (but not equal to $0$), from **both** the positive and negative sides. It is written $\lim_{h \to 0}$, read "the limit as $h$ goes to zero".

**3. Derivative: the local slope.** The limit of the difference quotient, written $f'(w)$ ("f prime of w"):

$$
f'(w) = \lim_{h \to 0} \frac{f(w+h) - f(w)}{h}
$$

It is the slope of the tangent at that one point. You may also see it written $\dfrac{df}{dw}$.

**4. Finite-difference estimate.** A difference quotient computed with a small but not vanishing ("finite") $h$, used as an approximation of $f'(w)$. The value $6.009$ is such an estimate. The value $6$ is the derivative.

#### Worked Example: prove that $f'(2) = 6$

A table only suggests where the numbers are heading. Algebra settles it.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Current output | inside: $3(2)-5 = 1$; square: $1^2 = 1$ | You need a baseline to measure change from. |
| 2. Nudged output | inside: $3(2+h)-5 = 1+3h$; square: $(1+3h)^2$ | Send the nudged input through both stages of the composition. |
| 3. Expand | $(1+3h)^2 = 1 + 6h + 9h^2$ | Distributing exposes the parts that depend on $h$. |
| 4. Subtract baseline | $6h + 9h^2$ | Keep only the change. |
| 5. Divide by $h$ | $6 + 9h$ | Allowed because $h \neq 0$. This gives change per unit of nudge. |
| 6. Take the limit | $9h$ shrinks to $0$, leaving $6$ | No choice of tiny positive or negative $h$ leads anywhere else. |

**Use it:** near $w=2$, output change $\approx 6 \times$ input change. Nudge up, and the output goes up. Nudge down, and it goes down.

#### Faded Example: your turn at $w = 1$

> [!question] Fill the blanks, then predict  
> Same function, $f(w) = (3w-5)^2$.
>
> 1. $f(1) = $ ____
> 2. f(1+h) = (\text{____} + 3h)^2
> 3. Expanded: ____
> 4. Difference quotient: ____
> 5. $f'(1) = $ ____
> 6. If $w$ moves from $1$ to $1.01$, the output goes (up / down) by about ____.

> [!check]- Answer & Why
>
> 1. $f(1) = (-2)^2 = 4$
> 2. $(-2+3h)^2$
> 3. $4 - 12h + 9h^2$
> 4. $(-12h + 9h^2)/h = -12 + 9h$
> 5. $f'(1) = -12$
> 6. **Down** by about $0.12$.
>
> **Why down:** the inside is negative ($-2$). Raising $w$ moves it toward $0$, which makes its square smaller. The actual change is $3.8809 - 4 = -0.1191$, close to the prediction.

### First-Principles Mechanism & Misconceptions

#### Why a limit, and why not just set $h = 0$?

At $h = 0$ both the output change and the input change are zero, and $0/0$ has no value. The limit asks a different question: what value does the quotient *approach* while the nudge is still nonzero?

#### Why one slope predicts nearby changes

From the worked example:

$$
f(2+h) - f(2) = \underbrace{6h}_{\text{prediction}} + \underbrace{9h^2}_{\text{leftover}}
$$

| $h$ | predicted change $6h$ | actual change | leftover $9h^2$ |
| --- | --- | --- | --- |
| $0.1$ | $0.6$ | $0.69$ | $0.09$ |
| $0.01$ | $0.06$ | $0.0609$ | $0.0009$ |
| $0.001$ | $0.006$ | $0.006009$ | $0.000009$ |

Make the nudge $10$ times smaller and the leftover becomes $100$ times smaller. Close to the point, the curve behaves almost like its tangent line.

#### Boundary 1: a slope describes only nearby points

Use $f'(2) = 6$ for a big jump, from $w=2$ down to $w=0$ ($h=-2$). It predicts a change of $-12$, giving an output of $-11$. A square can never be negative, and the true output is $f(0) = 25$. The leftover $9h^2 = 36$ is now far larger than the prediction.

#### Misconception 1: "The derivative is the output divided by the input"

> [!question] Predict  
> Someone computes $f(2)/2 = 0.5$ and calls it the slope. What change does that predict for a nudge of $+0.01$? What is $f(w)/w$ at $w = 0$?

> [!check]- Answer & Why  
> **Predicted change:** $0.005$. **Actual:** $0.0609$, about 12 times larger. **Refuted.**
>
> At $w=0$, $f(w)/w = 25/0$ has no value. Yet the derivative exists: the quotient there is $-30 + 9h$, so $f'(0) = -30$.
>
> **Repair:** $f(w)/w$ compares two *totals*, each measured from zero. A derivative compares two *changes*, measured from where you are now. The two agree for straight lines through the origin, such as $f(w) = 4w$, but not in general.

#### Misconception 2: "A smaller $h$ always gives a better estimate"

In exact math, the error here is $9h$, so smaller looks strictly better. Predict what a computer does, then run this.

```python
def f(w):
    return (3 * w - 5) ** 2          # ** means "to the power of"

w = 2.0
for h in [1e-2, 1e-4, 1e-8, 1e-12, 1e-14, 1e-15, 1e-16]:
    estimate = (f(w + h) - f(w)) / h
    print(f"h={h:.0e}  estimate={estimate:.10f}")
```

> [!question] Predict  
> Which $h$ in that list gives the estimate closest to $6$? What happens at $10^{-16}$?

> [!check]- Answer & Why  
> Output in standard Python (64-bit floats):
>
| $h$ | estimate | distance from 6 |
| --- | --- | --- |
| `1e-02` | 6.0900000000 | about 0.09 |
| `1e-04` | 6.0009000000 | about 0.0009 |
| `1e-08` | 6.0000000524 | about 0.00000005 (**best**) |
| `1e-12` | 6.0005334035 | about 0.0005 |
| `1e-14` | 6.0396132540 | about 0.04 |
| `1e-15` | 5.3290705182 | about 0.67 |
| `1e-16` | 0.0000000000 | 6 (useless) |
>
> **At $10^{-16}$:** storable numbers near $2$ are about $4.4 \times 10^{-16}$ apart. The sum `2.0 + 1e-16` rounds back to `2.0`, so the numerator is exactly zero.
>
> **At $10^{-15}$:** the nudge actually stored is about $8.9 \times 10^{-16}$, but the code still divides by $10^{-15}$. That is why the answer is near $5.33$.

**Repair:** two errors pull in opposite directions.

```mermaid
flowchart TD
    A["Make h smaller"] --> B["Leftover term in the formula shrinks"]
    B --> C["Estimate improves"]
    A --> D["f(w+h) and f(w) become nearly equal"]
    D --> E["Subtracting them leaves few reliable digits"]
    E --> F["Dividing by tiny h magnifies rounding error"]
    F --> G["Estimate gets worse"]
    A --> H["w + h rounds back to w"]
    H --> I["Numerator is 0, estimate is 0"]
```

The best $h$ is **small but not too small**. It depends on the function, the size of the input, and the float format.

#### A better estimate: nudge both ways

A finite-difference estimate can also straddle the point. This is the **two-sided** (or *central*) version. The inputs are $2h$ apart, so divide by $2h$:

$$
\frac{f(w+h) - f(w-h)}{2h}
$$

For our function at $w=2$: $\dfrac{(1+6h+9h^2) - (1-6h+9h^2)}{2h} = 6$. The leftovers cancel. That exact cancellation is special to expressions like this one, but the two-sided version is usually more accurate for smooth curves. It still suffers rounding error on a computer. For inputs of size around $1$ in 64-bit floats, $h = 10^{-5}$ is a sensible starting choice.

#### Boundary 2: no derivative at a kink

The **absolute value** $|x|$ is a number's distance from zero, so $|3| = 3$ and $|-3| = 3$. Its graph is a V with a sharp corner, or **kink**, at $0$.

> [!question] Predict  
> Compute the difference quotient of $|x|$ at $0$ for $h = 0.001$ and for $h = -0.001$. Then compute the two-sided estimate with $h = 0.001$.

> [!check]- Answer & Why
>
> - $h = 0.001$: $(0.001 - 0)/0.001 = +1$
> - $h = -0.001$: $(0.001 - 0)/(-0.001) = -1$
> - Two-sided: $(0.001 - 0.001)/0.002 = 0$
>
> The two sides never agree, however small $h$ gets, so the limit and the derivative **do not exist**. The two-sided code still returns a tidy `0.0`. A number printed by an estimator does not prove that a derivative exists.

### Contrasting Cases

| Function and point | Exact difference quotient | Derivative | What a small nudge does |
| --- | --- | --- | --- |
| $3w-5$ at $w=2$ (straight line) | $3$ for every $h \neq 0$ | $3$ | Output moves 3 times as far, same direction. |
| $(3w-5)^2$ at $w=2$ | $6+9h$ | $6$ | Moves about 6 times as far, same direction. |
| $(3w-5)^2$ at $w=1$ | $-12+9h$ | $-12$ | Moves about 12 times as far, **opposite** direction. |
| $(3w-5)^2$ at $w=5/3$ | $9h$ | $0$ | Barely moves (bottom of the curve). |
| $\lvert x\rvert$ at $x=3$ | $1$ for small $h$ | $1$ | Moves equally, same direction. |
| **Non-example:** $\lvert x\rvert$ at $x=0$ | $+1$ if $h>0$, $-1$ if $h<0$ | **none** | No single slope describes both directions. |

Read a derivative in two parts: its **sign** gives the direction, and its **size** gives the sensitivity. A derivative of $0$ does not mean the output is frozen. At $w=5/3$ it still changes by $9h^2$, which is very small compared with $h$.

### Exit Check (Unassisted Production)

Answer from memory, on paper or in a code cell, before opening any key.

> [!question] 1. Mechanism recall  
> Explain what a derivative is in your own words. Why is the difference quotient not simply evaluated at $h=0$?

> [!check]- Answer & Why  
> The derivative is the number that "output change ÷ input change" approaches as the nudge shrinks toward zero from both sides. It is the local slope. At $h=0$ the quotient is $0/0$, which has no value, so we study where it is heading while $h \neq 0$.

> [!question] 2. Discrimination  
> Let $p(x) = |2x-6|$ and $q(x) = (x-3)^2$. Both equal $0$ at $x=3$ and are never negative. Which has a derivative at $x=3$? Show the quotients.

> [!check]- Answer & Why  
> **Only $q$.**
>
> - For $p$: the quotient is $|2h|/h$, which is $+2$ for positive $h$ and $-2$ for negative $h$. The sides disagree, so there is a kink and no derivative.
> - For $q$: the quotient is $h^2/h = h$, which approaches $0$ from both sides, so $q'(3) = 0$.
>
> Having the same lowest point does not mean having the same shape there. One is sharp and one is rounded.

> [!question] 3. Novel transfer: derive, predict, implement  
> Let $g(t) = t^2 - 4t$.
>
> 1. Derive $g'(3)$ using the difference quotient.
> 2. Predict the output change when $t$ moves from $3$ to $2.98$.
> 3. Write `central_slope(f, w, h)` and an `assert` that tests it on your answer to part 1.

> [!check]- Answer & Why  
> **1.** $g(3) = -3$ and $g(3+h) = 9+6h+h^2-12-4h = -3+2h+h^2$. The quotient is $2+h$, so $g'(3) = 2$.
>
> **2.** The nudge is $-0.02$, so the change is about $2 \times (-0.02) = -0.04$. The actual change is $-0.0396$.
>
> **3.**
>
> 
>
```python
def central_slope(f, w, h):
    return (f(w + h) - f(w - h)) / (2 * h)

def g(t):
    return t * t - 4 * t

assert abs(central_slope(g, 3.0, 1e-5) - 2) < 1e-6
```
>
> The test allows a small tolerance because floats are rounded, so demanding exact equality would be fragile. Note that `g(3)` is negative while the slope is positive: the output's value and its direction of change are separate facts.

> [!question] 4. Spiral link to floating point  
> For $f(w) = (3w-5)^2$, a classmate computes `(f(w + h) - f(w)) / h` with `w = 1e8` and `h = 1e-9`. It prints `0.0`, and they conclude that the slope is zero. Diagnose this and propose a fix.

> [!check]- Answer & Why  
> **The conclusion is wrong.** Storable numbers near $10^8$ are about $1.5 \times 10^{-8}$ apart, so `1e8 + 1e-9` rounds back to `1e8`. The code subtracts an output from itself.
>
> Algebra gives the quotient $6(3w-5) + 9h$, so the true slope is $6(3w-5)$, about $1.8 \times 10^9$.
>
> **Fix:** use an $h$ well above the gap between floats at that size. Here `h = 1.0` works well, since it is still tiny compared with $10^8$. "Small" is relative to the input you are nudging.

### Retention Anchors

**Primitives**

- **Difference quotient:** $\dfrac{f(w+h)-f(w)}{h}$, the change in output per change in input.
- **Limit:** where an expression is heading as $h$ approaches $0$ from both sides.
- **Derivative:** the limit of the difference quotient, which is the local slope.
- **Finite-difference estimate:** the quotient at a chosen small $h$, one-sided or two-sided.

**Causal edges**

- Positive derivative → a small increase in input raises the output. Negative derivative → it lowers the output.
- Smaller $h$ → less formula error, but eventually more rounding error.
- Larger jump → the tangent-line prediction can fail badly.
- Kink → the two sides disagree → no derivative.

**Refuted**

- ~~Derivative = output ÷ input.~~ It is about changes near a point.
- ~~Smaller $h$ is always better on a computer.~~ At the extreme, $w+h$ is just $w$.
