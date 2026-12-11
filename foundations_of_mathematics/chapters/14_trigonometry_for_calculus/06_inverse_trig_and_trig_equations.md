## Inverse Trig and Trig Equations

### Advance Organizer

**Goal:** solve an equation such as $2\sin x + \sqrt3 = 0$ and find **every** angle that works in the requested range, with a reason for each step.

**Refreshers**

- **Trig graphs:** sine and cosine repeat every $2\pi$ and stay between $-1$ and $1$, while tangent repeats every $\pi$ and can take any value.
- **Core identities:** $\sin^2x+\cos^2x=1$, $\sin 2x = 2\sin x\cos x$ and $\tan x = \dfrac{\sin x}{\cos x}$ let you rewrite an equation without changing its value.
- **Inverse functions:** an inverse undoes a function, and it exists only when each output comes from exactly one input (**one-to-one**).
- **Zero product property:** if $AB=0$, then $A=0$ or $B=0$.

**Words used here**

- A **trig equation** has the unknown angle inside sine, cosine or tangent.
- An **integer** $k$ is $\dots,-2,-1,0,1,2,\dots$; here it counts how many full repeats you add.
- All angles are in **radians** unless stated otherwise.

**Use this procedure when** the unknown is an angle trapped inside a trig function.

> [!question] Entry Prediction  
> A calculator shows $\sin^{-1}(0.5)\approx 0.5236$, which is $\pi/6$.
>
> 1. How many values of $x$ with $0\le x<2\pi$ satisfy $\sin x = 0.5$?
> 2. What will the calculator show for $\sin^{-1}\!\big(\sin(5\pi/6)\big)$?
> 3. Is $\sin^{-1}(0.5)$ the same number as $\dfrac{1}{\sin(0.5)}$?

> [!check]- Answer & Why
>
> 1. **Two:** $\pi/6$ and $5\pi/6$. Both points on the unit circle have height $0.5$.
> 2. **$\pi/6$, not $5\pi/6$.** The inverse sine button only reports angles from $-\pi/2$ to $\pi/2$.
> 3. **No.** $\sin^{-1}(0.5)\approx 0.524$, but $1/\sin(0.5)\approx 2.086$. The $-1$ here means "inverse function", not "one divided by".

### Conceptual Why + Worked Example

#### Idea 1: Inverses on restricted domains

Sine gives the same output for many angles. The horizontal line $y=\tfrac12$ keeps hitting its graph, so sine is **not one-to-one**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" role="img" aria-label="(svg_diagram) Sine graph crossing the line y equals one half at several points, with the restricted piece highlighted" style="width:100%;max-width:640px;color:inherit">  
<title>(svg_diagram) Many angles share one sine value</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Many angles share the value sin x = ½</text>  
<line x1="30" y1="110" x2="615" y2="110" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<line x1="180" y1="35" x2="180" y2="180" stroke="currentColor" stroke-width="1" opacity="0.5" />  
<path d="M40,110 C62.8,140.7 84.7,170 110,170 C135.3,170 157.2,140.7 180,110 C202.8,79.3 224.7,50 250,50 C275.3,50 297.2,79.3 320,110 C342.8,140.7 364.7,170 390,170 C415.3,170 437.2,140.7 460,110 C482.8,79.3 504.7,50 530,50 C555.3,50 577.2,79.3 600,110" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M110,170 C135.3,170 157.2,140.7 180,110 C202.8,79.3 224.7,50 250,50" fill="none" stroke="`#e8590c`" stroke-width="5" />  
<line x1="30" y1="80" x2="615" y2="80" stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="`#1c7ed6`"><circle cx="203.3" cy="80" r="5" /><circle cx="296.7" cy="80" r="5" /><circle cx="483.3" cy="80" r="5" /><circle cx="576.7" cy="80" r="5" /></g>  
<g font-size="12" fill="currentColor" text-anchor="middle"><text x="203" y="72">π/6</text><text x="297" y="72">5π/6</text><text x="483" y="72">13π/6</text><text x="577" y="72">17π/6</text><text x="40" y="195">−π</text><text x="110" y="195">−π/2</text><text x="180" y="195">0</text><text x="250" y="195">π/2</text><text x="320" y="195">π</text><text x="460" y="195">2π</text><text x="600" y="195">3π</text></g>  
<text x="95" y="45" font-size="12" fill="`#e8590c`">thick piece: one-to-one</text>  
</svg>

The fix is **domain restriction**: keep one piece of the graph that hits every output exactly once, and invert only that piece.

| Inverse (two names) | Meaning | Input allowed | Angle it reports |
| --- | --- | --- | --- |
| $\sin^{-1}c=\arcsin c$ | the angle whose sine is $c$ | $-1\le c\le 1$ | $[-\pi/2,\ \pi/2]$ |
| $\cos^{-1}c=\arccos c$ | the angle whose cosine is $c$ | $-1\le c\le 1$ | $[0,\ \pi]$ |
| $\tan^{-1}c=\arctan c$ | the angle whose tangent is $c$ | any real $c$ | $(-\pi/2,\ \pi/2)$ |

The single angle reported is called the **principal value**. Cosine needs a different piece because it takes equal values at $x$ and $-x$.

- $\sin(\sin^{-1}c)=c$ for every allowed $c$.
- $\sin^{-1}(\sin x)=x$ **only if** $x$ is already in $[-\pi/2,\pi/2]$.
- $\sin^{-1}x$ is **not** $\dfrac{1}{\sin x}$. The reciprocal has its own name, cosecant: $\csc x=\dfrac{1}{\sin x}$.

#### Idea 2: All solutions from symmetry and period

The inverse gives **one** angle. The unit circle gives the rest. On it, cosine is the horizontal coordinate, sine is the height, and tangent is the slope of the radius.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="(svg_diagram) Three unit circles showing the partner angle for sine, cosine and tangent" style="width:100%;max-width:640px;color:inherit">  
<title>(svg_diagram) Partner angles by symmetry</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="110" cy="125" r="70" /><circle cx="320" cy="125" r="70" /><circle cx="530" cy="125" r="70" /></g>  
<g stroke="currentColor" stroke-width="1" opacity="0.4"><path d="M30,125H190M110,45V205M240,125H400M320,45V205M450,125H610M530,45V205" /></g>  
<g stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="6 4"><line x1="30" y1="90" x2="190" y2="90" /><line x1="355" y1="45" x2="355" y2="205" /><line x1="468" y1="187" x2="592" y2="63" /></g>  
<g stroke="`#e8590c`" stroke-width="2" fill="none"><path d="M170.6,90L110,125L49.4,90" /><path d="M355,64.4L320,125L355,185.6" /><path d="M579.5,75.5L530,125L480.5,174.5" /></g>  
<g fill="`#e8590c`"><circle cx="170.6" cy="90" r="5" /><circle cx="49.4" cy="90" r="5" /><circle cx="355" cy="64.4" r="5" /><circle cx="355" cy="185.6" r="5" /><circle cx="579.5" cy="75.5" r="5" /><circle cx="480.5" cy="174.5" r="5" /></g>  
<g font-size="13" fill="currentColor" text-anchor="middle"><text x="182" y="82">α</text><text x="34" y="82">π − α</text><text x="368" y="58">α</text><text x="372" y="200">−α</text><text x="592" y="58">α</text><text x="458" y="204">α + π</text><text x="110" y="232">sine: same height</text><text x="320" y="232">cosine: same across</text><text x="530" y="232">tangent: same slope</text></g>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Find the partner of the first angle α</text>  
</svg>

A full turn of $2\pi$ returns to the same point, so adding $2\pi k$ keeps the value. For tangent, a half turn already keeps the slope, so add $\pi k$.

| Equation | First angle $\alpha$ | **All** solutions |
| --- | --- | --- |
| $\sin x=c$ | $\sin^{-1}c$ | $x=\alpha+2\pi k$ or $x=(\pi-\alpha)+2\pi k$ |
| $\cos x=c$ | $\cos^{-1}c$ | $x=\alpha+2\pi k$ or $x=-\alpha+2\pi k$ |
| $\tan x=c$ | $\tan^{-1}c$ | $x=\alpha+\pi k$ |

Why is nothing missed? A horizontal or vertical line meets a circle in at most two points, and both are listed. When $c=\pm1$ in sine or cosine, the two points merge into one.

#### The procedure

```mermaid
flowchart TD
A["Get sin, cos or tan alone, factoring if needed"] --> B{"Sine or cosine value outside -1 to 1?"}
B -- Yes --> C["That case has no solutions"]
B -- No --> D["Find one angle: special triangle or inverse"]
D --> E["Find the partner angle by symmetry"]
E --> F["Add whole periods"]
F --> G["Keep only angles in the requested interval"]
G --> H["Check in the original equation"]
```

#### Worked Example 1: the calculator's angle is outside the interval

Solve $2\sin x+\sqrt3=0$ for $0\le x<2\pi$.

| Line | Reason |
| --- | --- |
| $2\sin x=-\sqrt3$ | Subtract $\sqrt3$ from both sides. |
| $\sin x=-\dfrac{\sqrt3}{2}$ | Divide by $2$, which is not zero. |
| Solutions exist | $-\sqrt3/2\approx-0.866$ lies between $-1$ and $1$. |
| $\alpha=\sin^{-1}\!\left(-\dfrac{\sqrt3}{2}\right)=-\dfrac{\pi}{3}$ | The reference angle is $\pi/3$; the principal value is negative. |
| Partner: $\pi-\alpha=\dfrac{4\pi}{3}$ | Same height on the other side of the circle. |
| $-\dfrac{\pi}{3}+2\pi=\dfrac{5\pi}{3}$ | $-\pi/3$ is outside the interval, so add one full turn. |
| $x=\dfrac{4\pi}{3}$ or $x=\dfrac{5\pi}{3}$ | Any other number of turns leaves the interval. |

**Check:** both angles are below the horizontal axis with reference angle $\pi/3$, so each has sine $-\sqrt3/2$. ✓

#### Worked Example 2: factor first

Solve $2\cos^2x-\cos x-1=0$ for $0\le x<2\pi$.

| Line | Reason |
| --- | --- |
| $2u^2-u-1=0$ | Let $u=\cos x$, so $\cos^2x=u^2$. |
| $(2u+1)(u-1)=0$ | Factor; expanding gives back $2u^2-u-1$. |
| $\cos x=-\tfrac12$ or $\cos x=1$ | Zero product property. |
| $\cos x=-\tfrac12$ gives $x=\dfrac{2\pi}{3},\ \dfrac{4\pi}{3}$ | $\alpha=2\pi/3$; the partner $-2\pi/3$ plus $2\pi$ is $4\pi/3$. |
| $\cos x=1$ gives $x=0$ | Only one point on the circle; $2\pi$ is excluded. |
| $x=0,\ \dfrac{2\pi}{3},\ \dfrac{4\pi}{3}$ | "Or" means collect the solutions from both cases. |

**Check:** at $\cos x=-\tfrac12$, $2\cdot\tfrac14+\tfrac12-1=0$ ✓. At $\cos x=1$, $2-1-1=0$ ✓.

#### Worked Example 3: a doubled angle

Solve $\sin 2x=\tfrac12$ for $0\le x<2\pi$.

| Line | Reason |
| --- | --- |
| Let $u=2x$, so $0\le u<4\pi$ | Doubling $x$ also doubles the interval. |
| $\sin u=\tfrac12$ | Substitute. |
| $u=\dfrac{\pi}{6},\dfrac{5\pi}{6},\dfrac{13\pi}{6},\dfrac{17\pi}{6}$ | Two per turn, over two turns. |
| $x=\dfrac{\pi}{12},\dfrac{5\pi}{12},\dfrac{13\pi}{12},\dfrac{17\pi}{12}$ | Divide **every** value by $2$. |

**Check:** doubling each $x$ returns a listed $u$, and each has sine $\tfrac12$. ✓

### Faded Example

> [!question] Fill the blanks: solve $\sin 2x=\cos x$ for $0\le x<2\pi$
>
| Line | Reason |
| --- | --- |
| $\underline{\qquad}=\cos x$ | Double-angle formula |
| $\underline{\qquad}=0$ | Subtract $\cos x$ |
| $\cos x\,(\underline{\qquad})=0$ | Factor out the common factor |
| $\cos x=0$ or $\sin x=\underline{\qquad}$ | $\underline{\qquad}$ |
| From $\cos x=0$: $x=\underline{\qquad}$ | Unit circle |
| From the other case: $x=\underline{\qquad}$ | Symmetry of sine |
>
> Before opening the answer, say why you should **not** divide both sides by $\cos x$.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $2\sin x\cos x=\cos x$ | Rewrites both sides in terms of the same angle $x$. |
| $2\sin x\cos x-\cos x=0$ | Makes one side zero. |
| $\cos x\,(2\sin x-1)=0$ | Turns the difference into a product. |
| $\cos x=0$ or $\sin x=\tfrac12$ | Zero product property. |
| $x=\dfrac{\pi}{2},\ \dfrac{3\pi}{2}$ | The top and bottom of the circle. |
| $x=\dfrac{\pi}{6},\ \dfrac{5\pi}{6}$ | $\alpha$ and $\pi-\alpha$. |
>
> **All solutions:** $\dfrac{\pi}{6},\ \dfrac{\pi}{2},\ \dfrac{5\pi}{6},\ \dfrac{3\pi}{2}$.
>
> **Why not divide:** $\cos x$ might be zero. Dividing would silently delete $\pi/2$ and $3\pi/2$, which both satisfy the original equation.

> [!question] Fill the blanks: solve $\tan x=-1$ for $0\le x<2\pi$  
> The principal value is $\alpha=\underline{\qquad}$. Tangent repeats every $\underline{\qquad}$. The solutions in the interval are $\underline{\qquad}$.

> [!check]- Answer & Why  
> $\alpha=-\pi/4$, and tangent repeats every $\pi$. Adding $\pi$ once gives $3\pi/4$; adding it twice gives $7\pi/4$. The value $\alpha$ itself is outside the interval, so it is not listed.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $\sin x=2$ or $\cos x=-3$ | No angle works, and the inverse is undefined. | State that this case has no solutions. |
| Dividing by $\sin x$ or $\cos x$ | Solutions where it equals zero disappear. | Move everything to one side and factor. |
| Squaring both sides | False solutions can appear. | Check every candidate in the original. |
| $\tan x$ or a denominator | Some angles make it undefined. | Exclude those angles first. |
| $\sin 2x$ or $\cos 3x$ | You find too few angles. | Widen the interval for $u$ before solving. |
| Calculator in degree mode | Degrees get mixed with radians. | Set the mode to match the problem. |
| Interval endpoints | An endpoint is wrongly kept or dropped. | $[\;]$ includes it; $(\;)$ excludes it. |

**Squaring in action.** Start with $\sin x+\cos x=1$ on $[0,2\pi)$. Squaring and using $\sin^2x+\cos^2x=1$ gives $2\sin x\cos x=0$, with candidates $0,\ \pi/2,\ \pi,\ 3\pi/2$. In the original equation, $\pi$ and $3\pi/2$ give $-1$. Only $x=0$ and $x=\pi/2$ survive, because squaring cannot tell $1$ from $-1$.

**Non-special values.** For $\sin x=0.3$ on $[0,2\pi)$, the calculator gives $\alpha\approx0.305$. The second solution is $\pi-\alpha\approx2.837$. The method is the same; only the answers are rounded.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back, and write a reason beside every line.

> [!question] Unassisted problem  
> Solve $2\sin^2x+3\cos x-3=0$ for $0\le x<2\pi$.

> [!check]- Answer & Why
>
| Line | Reason |
| --- | --- |
| $2(1-\cos^2x)+3\cos x-3=0$ | Pythagorean identity, leaving only cosine. |
| $-2\cos^2x+3\cos x-1=0$ | Expand and combine like terms. |
| $2\cos^2x-3\cos x+1=0$ | Multiply both sides by $-1$. |
| $(2\cos x-1)(\cos x-1)=0$ | Factor. |
| $\cos x=\tfrac12$ or $\cos x=1$ | Zero product property. |
| $x=0,\ \dfrac{\pi}{3},\ \dfrac{5\pi}{3}$ | $\pm\pi/3$ moved into the interval, plus $0$. |
>
> **Check:** at $x=0$, $0+3-3=0$ ✓. At $\pi/3$ and $5\pi/3$, $2\cdot\tfrac34+\tfrac32-3=0$ ✓.

> [!question] Transfer: water depth in a harbour  
> The depth in metres, $t$ hours after midnight, is modelled by $h(t)=5+3\sin\!\left(\dfrac{\pi t}{6}\right)$. A boat needs a depth of **at least** $6.5$ m. During which times in $0\le t<24$ can it enter?

> [!check]- Answer & Why  
> **Find the boundary times.** $5+3\sin(\pi t/6)=6.5$ gives $\sin(\pi t/6)=\tfrac12$.
>
> **Change the variable.** Let $u=\pi t/6$. Since $0\le t<24$, we get $0\le u<4\pi$.
>
> **Solve over two turns.** $u=\dfrac{\pi}{6},\dfrac{5\pi}{6},\dfrac{13\pi}{6},\dfrac{17\pi}{6}$, so $t=1,\ 5,\ 13,\ 17$.
>
> **Choose the intervals.** At $t=3$ the depth is $8$ m, which is enough. At $t=9$ it is $2$ m, which is not. The pattern repeats every $12$ hours.
>
> **Answer:** $[1,5]$ or $[13,17]$, meaning 1:00 to 5:00 and 13:00 to 17:00. Endpoints are included because "at least" allows exactly $6.5$ m.
>
> **Why it matters:** the inverse sine alone would give only $t=1$, missing when the window closes and the whole second window.

### Retention Anchors

**Decision triggers**

| When you see | Do this first |
| --- | --- |
| One trig function, first power | Isolate it. |
| Squares or products | Make one side zero, then factor. |
| Both sine and cosine, or different angles | Use an identity to match them. |
| A multiple angle such as $3x$ | Substitute $u$ and widen the interval. |

**Invariants**

- An inverse trig function returns **one** angle from a fixed range.
- An equation can have two, many or no solutions.
- Partners: sine uses $\pi-\alpha$, cosine uses $-\alpha$, tangent uses $\alpha+\pi$.
- Periods: $2\pi$ for sine and cosine, $\pi$ for tangent.

**Error traps**

- $\sin^{-1}x\ne 1/\sin x$.
- The calculator's value is a **starting point**, not the full answer.
- Never divide by something that could be zero.
- Check candidates after squaring.

**One-line memory:** *isolate, find one, find its partner, add periods, trim to the interval, check.*
