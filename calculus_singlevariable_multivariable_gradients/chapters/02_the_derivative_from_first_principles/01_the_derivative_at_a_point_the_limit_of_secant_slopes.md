## The derivative at a point: the limit of secant slopes

### Advance Organizer

**Where you are.** In Chapter 1 you learned to find limits. Now you use a limit to answer one question: **how fast is something changing at one exact instant?**

**The problem.** A speed is a distance divided by a time. At a single instant, no time passes and no distance is covered, so the division gives $0/0$.

**What you need first**, because today's method is built from these three:

- **Slope** is rise over run, $\Delta y/\Delta x$, where $\Delta$ means "change in".
- A **secant line** is a line through two points of a curve, and its slope is the average rate of change between them.
- A **limit** is the value a quantity settles toward, and you can often find it by simplifying first and then substituting.

> [!question] Readiness checkpoint
>
> 1. What is the slope of the line through $(1,1)$ and $(3,9)$?
> 2. What does $\dfrac{6h+h^2}{h}$ approach as $h \to 0$ (as $h$ gets close to $0$)?

> [!check]- Answer & Why
>
> 1. $\dfrac{9-1}{3-1} = 4$. Slope compares the change in height with the change across.
> 2. For $h \neq 0$, factor and cancel: $\dfrac{h(6+h)}{h} = 6+h$, which approaches $6$. The limit uses values of $h$ near $0$, never $h=0$ itself, so canceling $h$ is allowed.
>
> If either step felt shaky, rework it before continuing. Everything below repeats these two moves.

> [!question] Entry Prediction  
> A cart has traveled $s(t) = t^2$ meters after $t$ seconds. What do you predict its speed is at exactly $t=3$? Can you find it by using a time interval of length $0$? Write down both answers and a reason.

> [!check]- Answer & Why  
> The speed is $6$ meters per second. A time interval of length $0$ gives $\dfrac{9-9}{0} = \dfrac{0}{0}$, which is not a number. We have to watch what happens over short intervals that are *not* zero, then find what those results settle toward.

### Concrete-to-Abstract Model

#### Concrete: shrink the interval

Let $h$ be the length of the time step, starting at $t=3$. The average speed is

$$
\frac{s(3+h) - s(3)}{h} = \frac{(3+h)^2 - 9}{h}
$$

A negative $h$ means the other time is *before* $t=3$.

| $h$ (seconds) | average speed (m/s) | $h$ (seconds) | average speed (m/s) |
| --- | --- | --- | --- |
| $1$ | $7$ | $-1$ | $5$ |
| $0.1$ | $6.1$ | $-0.1$ | $5.9$ |
| $0.01$ | $6.01$ | $-0.01$ | $5.99$ |
| $0.001$ | $6.001$ | $-0.001$ | $5.999$ |

Both sides close in on $6$. The table suggests this, and algebra proves it:

$$
\frac{9+6h+h^2-9}{h} = \frac{h(6+h)}{h} = 6+h \quad (h \neq 0)
$$

As $h \to 0$, the expression $6+h$ approaches $6$.

#### Picture: the secant line pivots

Each average rate is the slope of a secant line. The picture uses the same curve, but at the point where the input is $1$, so the lines are easier to tell apart. Point $P$ stays fixed while the second point $Q$ slides toward it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 345" width="100%" style="max-width:420px" role="img" aria-label="(svg_diagram) Secant lines through P pivot toward the tangent line">  
<title>(svg_diagram) Secants pivot toward the tangent</title>  
<text x="10" y="16" font-size="13" fill="`#6b7280`">(svg_diagram) y = x²: secants pivot toward the tangent</text>  
<line x1="50" y1="310" x2="405" y2="310" stroke="`#6b7280`" stroke-width="1" />  
<line x1="50" y1="335" x2="50" y2="28" stroke="`#6b7280`" stroke-width="1" />  
<path d="M50,310 Q210,310 370,23" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<line x1="120" y1="316" x2="370" y2="36" stroke="`#d97706`" stroke-width="2" />  
<line x1="110" y1="316" x2="330" y2="131" stroke="`#9333ea`" stroke-width="2" />  
<line x1="90" y1="316" x2="350" y2="170" stroke="`#16a34a`" stroke-width="3" />  
<circle cx="150" cy="282" r="5" fill="`#16a34a`" />  
<circle cx="350" cy="58" r="4" fill="`#d97706`" />  
<circle cx="250" cy="198" r="4" fill="`#9333ea`" />  
<text x="132" y="276" font-size="14" fill="`#6b7280`">P</text>  
<text x="359" y="68" font-size="13" fill="`#6b7280`">Q₁</text>  
<text x="256" y="208" font-size="13" fill="`#6b7280`">Q₂</text>  
<line x1="62" y1="45" x2="86" y2="45" stroke="`#d97706`" stroke-width="3" />  
<text x="92" y="49" font-size="12" fill="`#6b7280`">secant PQ₁: h = 2, slope 4</text>  
<line x1="62" y1="65" x2="86" y2="65" stroke="`#9333ea`" stroke-width="3" />  
<text x="92" y="69" font-size="12" fill="`#6b7280`">secant PQ₂: h = 1, slope 3</text>  
<line x1="62" y1="85" x2="86" y2="85" stroke="`#16a34a`" stroke-width="3" />  
<text x="92" y="89" font-size="12" fill="`#6b7280`">tangent at P: slope 2</text>  
</svg>

#### Abstract: name the pieces

Now replace $3$ with any chosen input $a$, and $s$ with any function $f$.

**1. Difference quotient.** A *quotient* is the result of a division. This one divides a difference in outputs by a difference in inputs:

$$
\frac{f(a+h) - f(a)}{h}
$$

It is the slope of the secant line through $(a, f(a))$ and $(a+h, f(a+h))$.

**2. Derivative at a point.** Written $f'(a)$ and read "f prime of a":

$$
f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}
$$

It exists only if positive and negative $h$ settle on the **same finite number**.

**3. Tangent line.** This is the line the secants settle toward. It passes through $(a, f(a))$ with slope $f'(a)$, so point-slope form gives

$$
y = f(a) + f'(a)(x-a)
$$

**4. Instantaneous rate.** $f'(a)$ is the rate of change at the single input $a$. Its units are **output units per input unit**. For the cart, $s'(3) = 6$ meters per second.

> [!question] Checkpoint: say it in your own words  
> $W(t)$ is the water in a tank, in liters, after $t$ minutes. What does $W'(5) = -2$ mean? What is the difference between that and $W(5)$?

> [!check]- Answer & Why  
> At the instant $t=5$ minutes, the amount of water is **decreasing** at $2$ liters per minute. The negative sign shows the direction of change, and the units are liters divided by minutes. $W(5)$ is how much water there is, in liters. $W'(5)$ is how fast that amount is changing.

### Worked -> Faded Practice + Misconception Repair

The routine is always the same:

```mermaid
flowchart TD
    A["Write the difference quotient with h not equal to 0"] --> B["Use algebra until the troublesome h cancels"]
    B --> C{"Do both sides of h = 0 settle on one finite number?"}
    C -->|Yes| D["That number is f'(a)"]
    D --> E["Tangent: y = f(a) + f'(a)(x - a)"]
    C -->|No| F["No finite derivative at a"]
```

#### Worked Example 1: $f(x) = x^2$

| Step | Algebra | Why |
| --- | --- | --- |
| 1 | $\dfrac{(a+h)^2 - a^2}{h}$ | Put $a+h$ and $a$ into $f$. |
| 2 | $\dfrac{a^2+2ah+h^2-a^2}{h}$ | Expand the square. |
| 3 | $\dfrac{h(2a+h)}{h}$ | $a^2$ cancels, leaving a common factor $h$. |
| 4 | $2a+h$ | Cancel the factor, since $h \neq 0$. |
| 5 | $f'(a) = 2a$ | Let $h \to 0$. |

At $a=3$, the slope is $6$, which matches the table. The tangent line is $y = 9 + 6(x-3)$.

#### Worked Example 2: $f(x) = 1/x$, with $a \neq 0$

Keep $h$ small enough that $a+h$ is not $0$ either.

**Step 1: write the quotient.**

$$
\frac{\dfrac{1}{a+h} - \dfrac{1}{a}}{h}
$$

**Step 2: combine the top over a common denominator.** This is needed because the $h$ is hidden inside two separate fractions.

$$
\frac{1}{a+h} - \frac{1}{a} = \frac{a - (a+h)}{a(a+h)} = \frac{-h}{a(a+h)}
$$

**Step 3: divide by $h$ and cancel.**

$$
\frac{-h}{a(a+h)} \cdot \frac{1}{h} = \frac{-1}{a(a+h)}
$$

**Step 4: take the limit.** As $h \to 0$, the factor $a+h$ approaches $a$:

$$
f'(a) = -\frac{1}{a^2}
$$

**Step 5: interpret.** At $a=2$, the slope is $-\tfrac14$ and the tangent line is $y = \tfrac12 - \tfrac14(x-2)$. The negative slope fits the graph: as positive inputs grow, $1/x$ gets smaller.

#### Faded Example: $f(x) = \sqrt{x}$, with $a > 0$

Here the $h$ is trapped under a square root. The **conjugate** of $\sqrt{a+h} - \sqrt{a}$ is the same expression with the middle sign flipped. Multiplying by it removes the roots from the top.

> [!question] Finish the derivation  
> You are given the first move:
>
> $\dfrac{\sqrt{a+h}-\sqrt{a}}{h} \cdot \dfrac{\sqrt{a+h}+\sqrt{a}}{\sqrt{a+h}+\sqrt{a}}$
>
> (a) Simplify and cancel. (b) Take the limit. (c) Write the tangent line at $a=9$.

> [!check]- Answer & Why  
> (a) The top is a difference of squares: $(a+h) - a = h$. So the quotient is $\dfrac{h}{h(\sqrt{a+h}+\sqrt{a})} = \dfrac{1}{\sqrt{a+h}+\sqrt{a}}$.
>
> (b) As $h \to 0$, $\sqrt{a+h}$ approaches $\sqrt{a}$, so $f'(a) = \dfrac{1}{2\sqrt{a}}$. The denominator approaches a nonzero number because $a>0$.
>
> (c) $f(9)=3$ and $f'(9)=\tfrac16$, so $y = 3 + \tfrac16(x-9)$.
>
> **Why the conjugate works:** it turns the root difference on top into a plain $h$, which cancels the $h$ that was causing $0/0$.

#### Boundary: where $\sqrt{x}$ has no derivative

At $a=0$, the difference quotient is $\dfrac{\sqrt{h}}{h} = \dfrac{1}{\sqrt{h}}$, for $h>0$.

| $h$ | $0.01$ | $0.0001$ | $0.000001$ |
| --- | --- | --- | --- |
| secant slope | $10$ | $100$ | $1000$ |

The slopes grow without bound, and the secant lines tilt toward the vertical line $x=0$. This is called a **vertical tangent**: a tangent line exists as a picture, but it has no finite slope, so $f'(0)$ does not exist. Also, $\sqrt{h}$ is not a real number for $h<0$, so there is no two-sided limit to take.

#### Misconception Repair 1: "A tangent touches only once and never crosses"

That description fits a tangent to a circle. It is not the definition for curves in general. Test it on $f(x)=x^3$.

**At $a=0$:** the quotient is $h^3/h = h^2 \to 0$, so the tangent is $y=0$. The curve is below this line when $x<0$ and above it when $x>0$. **The tangent crosses the curve at the point of tangency.**

**At $a=1$:** expand, subtract, and cancel:

$$
\frac{(1+h)^3 - 1}{h} = 3 + 3h + h^2 \to 3
$$

The tangent is $y = 3x-2$. At $x=-2$, both $x^3$ and $3x-2$ equal $-8$. **The same tangent meets the curve a second time.**

The reverse idea fails too: the vertical line $x=1$ meets $y=x^2$ exactly once but is not tangent there. A tangent is decided by **what the nearby secants settle toward**, not by counting meeting points.

#### Misconception Repair 2: "A tiny $h$ gives the derivative"

For $x^2$ at $3$, the quotient is $6+h$. With $h=0.001$ it equals $6.001$, which is close to $6$ but is not $6$.

"Small" can also mislead. Take $f(x)=1/x$ at $a = 0.001$ with $h=0.001$:

- The difference quotient is $-500{,}000$.
- The derivative is $-1/a^2 = -1{,}000{,}000$.

The quotient is off by a factor of two, because this $h$ is as large as $a$ itself. **A quotient is one secant slope. The derivative is the limit of all such slopes as $h \to 0$.**

### Exit Check (Production & Transfer)

Work on paper with the examples hidden.

> [!question] 1. Explain the cause  
> Why can't you find $f'(a)$ by putting $h=0$ into the difference quotient at the start? Why is it valid to let $h \to 0$ after canceling?

> [!check]- Answer & Why  
> At $h=0$, the two points are the same point, so rise and run are both $0$. One point does not fix a secant slope, and $0/0$ is not a number.
>
> Canceling is done while $h \neq 0$, where the original and simplified expressions are equal. The limit depends only on values near $h=0$, so both expressions have the same limit.

> [!question] 2. Apply it to a new case  
> A tank holds $V(t) = 12/t$ liters at time $t$ minutes, for $t \geq 1$. From the limit definition:  
> (a) find $V'(2)$; (b) state its meaning with units; (c) write the tangent line at $t=2$.

> [!check]- Answer & Why  
> (a) $V(2)=6$. The quotient is $\dfrac{\frac{12}{2+h}-6}{h}$. The top is $\dfrac{12-6(2+h)}{2+h} = \dfrac{-6h}{2+h}$. Dividing by $h$ gives $\dfrac{-6}{2+h}$, so $V'(2) = -3$.
>
> (b) At $t=2$ minutes, the water is decreasing at $3$ liters per minute.
>
> (c) $y = 6 - 3(t-2)$. The line needs both the height $V(2)=6$ and the slope $V'(2)=-3$.

> [!question] 3. Test the boundary  
> A classmate says, "$\sqrt{x}$ is defined at $0$, so it must have a derivative there." Judge this claim using secant slopes.

> [!check]- Answer & Why  
> The claim is false. Being defined at a point gives a height, not a slope. The secant slopes from $0$ are $1/\sqrt{h}$, which grow without bound. They do not settle on a finite number, so there is no finite derivative.

**Ready to advance** when you can derive all three results without looking, explain each cancellation, and solve question 2 unaided. If canceling is the sticking point, return to limits by algebra first, because every derivation here depends on it.

### Retention Anchors

**Core primitives**

| Function | Algebra that removes $0/0$ | $f'(a)$ | Condition |
| --- | --- | --- | --- |
| $x^2$ | expand, then factor | $2a$ | any $a$ |
| $1/x$ | common denominator | $-1/a^2$ | $a \neq 0$ |
| $\sqrt{x}$ | conjugate | $1/(2\sqrt{a})$ | $a > 0$ |

**Causal chain:** two points give a secant slope → shrinking $h$ pivots the secant → the limit of the slopes is $f'(a)$ → $f'(a)$ and the point give the tangent line.

**Boundary conditions:** the two-sided limit must exist and be finite. A vertical tangent has no finite derivative.

**Bridge to many inputs.** Suppose $g(x,y) = x^2 + y$, and you stand at $x=3$, $y=4$. You can change one input while holding the other fixed:

- Change only $x$: $\dfrac{(3+h)^2+4-13}{h} = 6+h \to 6$.
- Change only $y$: $\dfrac{9+(4+h)-13}{h} = 1 \to 1$.

Later chapters collect these one-input slopes, here $(6, 1)$, into a list called the **gradient**. The engine is the same difference quotient you used today.
