## When derivatives fail: continuity, corners, cusps, vertical tangents

### Advance Organizer

**Where this fits.** The last unit gave you the core picture: *differentiable* means *locally linear*. Zoom in far enough and the graph is indistinguishable from its tangent line. Before that, you learned *continuity*: $\lim_{x\to a} f(x) = f(a)$, meaning the graph has no tear at $a$. Every derivative shortcut you will meet later quietly assumes that the derivative exists at the point where you use it.

**The problem this unit solves.** The derivative is defined as a limit, and limits can fail to exist. This unit answers two questions:

1. How are continuity and differentiability related?
2. In exactly what ways can the derivative fail to exist, so you can spot each failure by sight and by algebra?

**Terms we will use, defined now:**

| Term | Meaning |
| --- | --- |
| Difference quotient | $\dfrac{f(a+h)-f(a)}{h}$, the slope of the secant line from $x=a$ to $x=a+h$ |
| Right-hand derivative $f'_+(a)$ | the limit of the difference quotient as $h \to 0$ through positive values ($h \to 0^+$) |
| Left-hand derivative $f'_-(a)$ | the limit of the difference quotient as $h \to 0$ through negative values ($h \to 0^-$) |
| Differentiable at $a$ | the two-sided limit of the difference quotient exists and is a **finite number** |

Four ideas are new here: differentiable implies continuous, the four failure modes (corner, cusp, vertical tangent, jump), one-sided derivatives, and the zoom-in test.

### Entry Prediction

> [!question] Entry Prediction  
> Commit to answers before reading on. Write them down.  
> (a) The graph of $y=|x|$ has no gaps. Does it have a single well-defined tangent slope at $x=0$?  
> (b) Suppose a function is differentiable at $a$. Must it also be continuous at $a$?  
> (c) The cube root $y=x^{1/3}$ (the number whose cube is $x$, so $\sqrt[3]{-8}=-2$) is a smooth S-shaped curve with no visible corner. Does it have a derivative at $0$?

> [!check]- Answer & Why  
> (a) **No.** Approaching $0$ from the right, secant slopes are $+1$. From the left, they are $-1$. Two different answers means the limit does not exist.  
> (b) **Yes.** The proof is below: multiply the difference quotient by $h$.  
> (c) **No.** The curve gets steeper and steeper at $0$ and becomes vertical there. A vertical line has no slope, so no finite derivative exists.  
> If you got any of these wrong, that is the normal starting point. The unit derives each one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: read the quotients off numbers

Take $f(x)=|x|$ at $a=0$. Since $f(0)=0$, the difference quotient is $\dfrac{|h|-0}{h}$. Compute it for small $h$ on both sides:

| $h$ | $f(0+h)-f(0)=\lvert h\rvert$ | quotient $\lvert h\rvert / h$ |
| --- | --- | --- |
| $0.1$ | $0.1$ | $+1$ |
| $0.01$ | $0.01$ | $+1$ |
| $0.001$ | $0.001$ | $+1$ |
| $-0.1$ | $0.1$ | $-1$ |
| $-0.01$ | $0.01$ | $-1$ |
| $-0.001$ | $0.001$ | $-1$ |

The rise $|h|$ is never negative, because it is a distance from $0$. But the run $h$ flips sign, so the slope flips sign. The quotient does not settle toward one value as $h \to 0$.

#### Representational: the picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 200" role="img" aria-label="(svg_diagram) V-shaped graph of |x| whose right arm has slope +1 and left arm has slope -1">  
<title>(svg_diagram) Graph of |x|: the left arm has slope -1, the right arm has slope +1, and they meet at (0, 0)</title>  
<line x1="30" y1="150" x2="330" y2="150" stroke="currentColor" stroke-width="1" />  
<line x1="180" y1="15" x2="180" y2="175" stroke="currentColor" stroke-width="1" />  
<polyline points="60,30 180,150 300,30" fill="none" stroke="currentColor" stroke-width="3" />  
<circle cx="180" cy="150" r="4" fill="currentColor" />  
<text x="95" y="78" text-anchor="end" font-size="12" fill="currentColor">left: slope -1</text>  
<text x="262" y="78" font-size="12" fill="currentColor">right: slope +1</text>  
<text x="190" y="168" font-size="12" fill="currentColor">(0, 0)</text>  
<text x="334" y="154" font-size="12" fill="currentColor">x</text>  
<text x="184" y="22" font-size="12" fill="currentColor">y</text>  
</svg>

Every secant from $(0,0)$ to a point on the right arm lies *along* the right arm, so its slope is exactly $+1$. Every secant to the left arm has slope exactly $-1$. Shrinking $h$ cannot blend the two.

#### Abstract: the rule

Because the derivative is a limit, the one-sided limit rule from ch01.it04 applies directly: a two-sided limit exists only if both one-sided limits exist and agree.

$$
f'(a)\ \text{exists} \iff f'_+(a)\ \text{and}\ f'_-(a)\ \text{both exist as finite numbers and}\ f'_+(a)=f'_-(a).
$$

Everything else in this unit is a catalogue of how that sentence can fail.

> [!question] Worked → Faded: where else does $|x|$ fail?  
> Using the same method as the table, find $\lim_{h\to0}\dfrac{|2+h|-|2|}{h}$ for $|h|<2$. Is $|x|$ differentiable at $a=2$?

> [!check]- Answer & Why  
> If $|h|<2$, then $2+h>0$, so $|2+h|=2+h$. The quotient is $\dfrac{(2+h)-2}{h}=\dfrac{h}{h}=1$ for every such $h\neq0$, so the limit is $1$. Yes, $|x|$ is differentiable at $2$. Far from $0$ the graph is just the straight line $y=x$. The failure is isolated at the single point where the formula switches from $-x$ to $x$.

### First-Principles Mechanism & Misconceptions

#### Mechanism 1: differentiable implies continuous (derived)

**Claim.** If $f'(a)$ exists, then $f$ is continuous at $a$.

**Step 1: restate the goal.** Continuity means $\lim_{x\to a} f(x)=f(a)$. Write $x=a+h$. Then it says $\lim_{h\to0}\,[f(a+h)-f(a)]=0$: the change in output shrinks to zero when the change in input does.

**Step 2: multiply and divide by $h$.** The limit ignores $h=0$ itself, so for $h\neq0$:

$$
f(a+h)-f(a)=\underbrace{\frac{f(a+h)-f(a)}{h}}_{\text{difference quotient}}\cdot h.
$$

**Step 3: apply the product limit law.** As $h\to0$, the first factor settles toward the finite number $f'(a)$ and the second factor goes to $0$. The product law gives $f'(a)\cdot 0=0$.

**Step 4: conclude.** $\lim_{h\to0}[f(a+h)-f(a)]=0$, which is continuity at $a$.

**Why it makes sense.** Rise = slope × run. If the slope stays near a finite number, a vanishing run forces a vanishing rise. The finiteness of $f'(a)$ is what the proof needs. The product law requires both limits to exist, so an infinite quotient cannot be used this way.

**Contrapositive (equivalent statement).** If $f$ is *not* continuous at $a$, then $f'(a)$ does not exist. So a jump automatically kills the derivative.

#### Misconception 1: "every continuous function is differentiable"

> [!question] Predict  
> The theorem says differentiable $\Rightarrow$ continuous. Does the reverse, continuous $\Rightarrow$ differentiable, also hold? Test it on $|x|$ at $0$: first decide whether $|x|$ is continuous at $0$.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** $|x|$ is continuous at $0$: $\lim_{h\to0}|h|=0=f(0)$, since $|h|$ is the distance from $0$ and shrinks with $h$. But we showed the quotient oscillates between $+1$ and $-1$, so no derivative exists. One example is enough to refute the reverse.  
> **Repair.** Continuity is *necessary* for differentiability but *not sufficient*. Continuity says the rise vanishes. Differentiability demands more: the rise must vanish **proportionally to the run**, at a single consistent rate.

#### Mechanism 2: the zoom-in test

"Locally linear" can be checked by actually zooming. Zooming by a factor $c$ around the origin sends each point $(x,y)$ to $(cx,cy)$.

- **$f(x)=x^2$.** The point $(x,x^2)\mapsto(cx,cx^2)$, which lies on $y=x^2/c$. The parabola flattens as $c$ grows.

| zoom $c$ | curve seen | looks like |
| --- | --- | --- |
| $1$ | $y=x^2$ | parabola |
| $10$ | $y=x^2/10$ | flatter |
| $100$ | $y=x^2/100$ | nearly the line $y=0$, the tangent |

- **$f(x)=|x|$.** The point $(x,|x|)\mapsto(cx,c|x|)=(cx,|cx|)$, which is *still on $y=|x|$*. The V is identical at every zoom level, so it never straightens.

So the zoom test is a precise statement: the graph straightens if and only if the one-sided slopes agree and are finite.

#### Mechanism 3: vertical tangent (worked)

**Example: $f(x)=x^{1/3}$ at $a=0$.** Here $f(0)=0$, so the quotient is

$$
\frac{h^{1/3}}{h}=h^{1/3-1}=h^{-2/3}=\frac{1}{\left(h^{1/3}\right)^2}.
$$

(Step 1: exponent laws combine the powers. Step 2: write $h^{2/3}$ as $(h^{1/3})^2$.)

The denominator is a square, so it is positive on **both** sides of $0$, and it shrinks toward $0$. So the quotient is positive and growing without bound on both sides.

| $h$ | $h^{1/3}$ | $(h^{1/3})^2$ | quotient $=1/(h^{1/3})^2$ |
| --- | --- | --- | --- |
| $0.001$ | $0.1$ | $0.01$ | $100$ |
| $10^{-6}$ | $0.01$ | $10^{-4}$ | $10{,}000$ |
| $-0.001$ | $-0.1$ | $0.01$ | $100$ |
| $-10^{-6}$ | $-0.01$ | $10^{-4}$ | $10{,}000$ |

**Interpretation.** Secants from both sides tilt toward vertical, and they tilt the same way. The graph passes straight through $(0,0)$ going up, with a vertical tangent line $x=0$. A vertical line has run $=0$, so its "rise over run" is undefined. The derivative must be a finite slope, so $f'(0)$ does not exist.

**Is the function still continuous at $0$?** Yes. Given a tolerance $\varepsilon$, if $|x|<\delta=\varepsilon^3$ then $|x^{1/3}|<\varepsilon$. This is the case where continuity holds and differentiability fails, with no corner in sight.

#### Mechanism 4: cusp (faded)

**Example: $f(x)=x^{2/3}$** (meaning $\left(x^{1/3}\right)^2$, which is $\ge0$ for all $x$). Your turn to complete the steps.

> [!question] Faded Step 1  
> Write the difference quotient at $a=0$ and simplify it to a single power of $h$.

> [!check]- Answer & Why  
> $f(0)=0$, so the quotient is $\dfrac{h^{2/3}}{h}=h^{2/3-1}=h^{-1/3}=\dfrac{1}{h^{1/3}}$. Subtracting exponents is the exponent law for dividing powers of the same base.

> [!question] Faded Step 2  
> Decide the sign of $\dfrac{1}{h^{1/3}}$ for $h>0$ and for $h<0$. What does each one-sided limit do? Test with $h=\pm0.001$ and $h=\pm10^{-6}$.

> [!check]- Answer & Why  
> For $h>0$, $h^{1/3}>0$, so the quotient is positive: $h=0.001$ gives $10$ and $h=10^{-6}$ gives $100$, growing without bound toward $+\infty$. For $h<0$, $h^{1/3}<0$, so the quotient is negative: $h=-0.001$ gives $-10$ and $h=-10^{-6}$ gives $-100$, heading toward $-\infty$. The one-sided slopes blow up with **opposite** signs.

> [!question] Faded Step 3  
> The graph is continuous at $0$ and lies above the $x$-axis. Describe its shape at $0$ and name the failure.

> [!check]- Answer & Why  
> Both arms rise ever more steeply into the origin from opposite sides, forming a sharp spike pointing downward, like a beak. Slopes $-\infty$ from the left and $+\infty$ from the right is the signature of a **cusp**. Contrast with $x^{1/3}$, where both sides head to the *same* infinity and the graph passes through smoothly.

#### Misconception 2: "no visible corner means differentiable"

> [!question] Predict  
> $y=x^{1/3}$ looks like a smooth S-curve. By the visible-corner rule it should be differentiable at $0$. Is it? What does the difference quotient say?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** We computed that the quotient is $1/(h^{1/3})^2\to+\infty$ from both sides. There is no finite slope, so no derivative exists, even though the curve is smooth to the eye.  
> **Repair.** "Looks smooth" is a visual guess. The definition asks whether a **finite** limit of the quotient exists. A vertical tangent is smooth but steep without bound. Always check the quotient, not the look.

#### Decision procedure

```mermaid
flowchart TD
  A["Is f continuous at a?"] -->|"No: jump, gap, or blow-up"| B["Not differentiable"]
  A -->|Yes| C["Compute the quotient (f(a+h) - f(a))/h for h to 0+ and h to 0-"]
  C --> D{"Both one-sided limits finite and equal?"}
  D -->|Yes| E["Differentiable: f'(a) is the common value"]
  D -->|"Finite but different"| F["Corner, e.g. |x| at 0"]
  D -->|"Both +infinity or both -infinity"| G["Vertical tangent, e.g. x^(1/3) at 0"]
  D -->|"One +infinity, the other -infinity"| H["Cusp, e.g. x^(2/3) at 0"]
```

(One more failure is possible: the quotient oscillates and settles toward nothing. We will not need it here.)

#### Forward bridge: why this matters for Physics and Machine Learning

This is a preview. Full multivariable definitions come in later units.

- **Machine learning.** The popular activation $\max(0,x)$ equals $0$ for $x\le0$ and $x$ for $x\ge0$. Its left slope at $0$ is $0$ and its right slope is $1$, a corner. Training software simply picks a convention for that single point (commonly $0$).
- **Physics.** A V-shaped potential energy $V(x)=|x|$ gives a force that is the negative slope: constant in magnitude, flipping direction at $0$. At $0$ the force is undefined, so real systems round off such corners.
- **Several variables.** Freeze all inputs but one, and you have a one-variable function, so every test in this unit applies along each axis direction. For $f(x,y)=|x|+y^2$, the $y$-direction is smooth but the $x$-direction has a corner at $x=0$. "Locally linear" in several variables means zooming in gives a flat tilted plane, and a single bad direction breaks it. Having a slope along each axis separately is a weaker condition than the surface looking flat; that distinction is developed later.

### Contrasting Cases

Every row is checked at $a=0$ using the quotient with $f(0)$ subtracted.

| Function | Quotient simplified | Right limit | Left limit | Continuous at $0$? | Verdict |
| --- | --- | --- | --- | --- | --- |
| $x^2$ *(non-example of failure)* | $h$ | $0$ | $0$ | yes | differentiable, $f'(0)=0$ |
| $x\lvert x\rvert$ *(non-example of failure)* | $\lvert h\rvert$ | $0$ | $0$ | yes | differentiable, $f'(0)=0$ |
| $\lvert x\rvert$ | $\lvert h\rvert/h$ | $+1$ | $-1$ | yes | **corner** |
| $x^{1/3}$ | $h^{-2/3}$ | $+\infty$ | $+\infty$ | yes | **vertical tangent** |
| $x^{2/3}$ | $h^{-1/3}$ | $+\infty$ | $-\infty$ | yes | **cusp** |
| $0$ for $x<0$, $1$ for $x\ge0$ | right: $0$; left: $-1/h$ | $0$ | $+\infty$ | no (left limit $0\ne f(0)=1$) | **jump**, not differentiable |

**What separates them:**

- Having an absolute value in the formula does not decide anything. $x|x|$ contains $|x|$ yet is smooth at $0$, because the quotient $|h|$ goes to $0$ from both sides. Always compute.
- Corner, vertical tangent, and cusp are all *continuous*. They differ only in what the one-sided slopes do: two different finite values, the same infinity, or opposite infinities.
- The jump fails for a different, earlier reason: continuity itself is gone, so the theorem rules it out before any quotient is needed.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, derive that differentiability at $a$ implies continuity at $a$. Name the limit law you use, and say what would go wrong if $f'(a)$ were infinite.

> [!check]- Answer & Why  
> Write $f(a+h)-f(a)=\dfrac{f(a+h)-f(a)}{h}\cdot h$ for $h\neq0$. The product limit law gives $f'(a)\cdot0=0$, so $\lim_{h\to0}f(a+h)=f(a)$, which is continuity. The product law needs both factor limits to exist. If the quotient diverges (as for $x^{1/3}$), the argument does not apply, and indeed the function can be continuous without being differentiable. The finiteness of $f'(a)$ is the engine of the proof.

> [!question] 2. Discrimination  
> Classify each at the stated point as differentiable, corner, vertical tangent, cusp, or jump, and justify with the quotient: (i) $f(x)=|x-3|$ at $a=3$; (ii) $g(x)=(x+2)^{1/3}$ at $a=-2$; (iii) $k(x)=(x-5)^{2/3}$ at $a=5$; (iv) $m(x)=x|x|$ at $a=0$.

> [!check]- Answer & Why  
> (i) **Corner.** The quotient is $|h|/h$, which is $+1$ on the right and $-1$ on the left. The graph is $|x|$ shifted right by $3$.  
> (ii) **Vertical tangent.** The quotient is $h^{1/3}/h=h^{-2/3}\to+\infty$ from both sides.  
> (iii) **Cusp.** The quotient is $h^{2/3}/h=h^{-1/3}$, which goes to $+\infty$ for $h>0$ and $-\infty$ for $h<0$.  
> (iv) **Differentiable** with $m'(0)=0$. The quotient is $h|h|/h=|h|\to0$ from both sides.  
> Shifting the input by a constant moves the trouble spot but not its type, since $h$ is measured from the point $a$.

> [!question] 3. Novel transfer  
> Let $f(x)=x^2$ for $x\le1$ and $f(x)=ax+b$ for $x>1$. Find $a$ and $b$ so that $f$ is differentiable at $x=1$.

> [!check]- Answer & Why  
> **Left side ($h<0$).** $f(1+h)=(1+h)^2$ and $f(1)=1$, so the quotient is $\dfrac{(1+h)^2-1}{h}=\dfrac{2h+h^2}{h}=2+h\to2$.  
> **Right side ($h>0$).** The quotient is $\dfrac{a(1+h)+b-1}{h}=\dfrac{a+b-1}{h}+a$. If $a+b\neq1$, the first term blows up, so no limit exists. Therefore $a+b=1$. This is exactly the continuity condition, forced by differentiability. Then the quotient equals $a$, so the right-hand derivative is $a$.  
> **Match.** Setting $a=2$ and $b=1-a=-1$ gives right and left slopes both equal to $2$. Check: $a+b=1$ and the value $2(1)-1=1=f(1)$. ✓

> [!question] 4. Spiral link: one-sided limits (ch01.it04)  
> Let $f(x)=x$ for $x<2$ and $f(x)=x+1$ for $x\ge2$. (a) Use one-sided limits to decide whether $f$ is continuous at $2$. (b) What does the theorem then tell you about $f'(2)$? (c) Confirm with the one-sided difference quotients.

> [!check]- Answer & Why  
> (a) The left limit is $2$ and the right limit is $3$. They disagree, so the two-sided limit does not exist and $f$ is not continuous at $2$ (also $f(2)=3\neq2$).  
> (b) By the contrapositive of differentiable $\Rightarrow$ continuous, $f'(2)$ does not exist.  
> (c) Right ($h>0$): $\dfrac{(2+h+1)-3}{h}=1$. Left ($h<0$): $\dfrac{(2+h)-3}{h}=\dfrac{h-1}{h}=1-\dfrac1h\to+\infty$, because $h<0$ makes $-1/h$ large and positive. The left quotient diverges, consistent with the theorem. Note the right-hand derivative still exists and equals $1$. Differentiability needs *both* sides.

### Retention Anchors

**Lean primitives**

- Derivative $=$ finite limit of the difference quotient; it exists iff $f'_+(a)=f'_-(a)$, both finite.
- Four failure modes: corner (two different finite slopes), vertical tangent (same infinity both sides), cusp (opposite infinities), jump (discontinuity).
- Zoom test: a differentiable graph straightens under zoom; $|x|$ stays a V at every scale.

**Causal edges**

- Finite slope $\times$ vanishing run $\Rightarrow$ vanishing rise, so differentiable $\Rightarrow$ continuous.
- Contrapositive: any discontinuity kills the derivative.
- Continuity says the rise vanishes; differentiability says it vanishes at a consistent proportional rate. That is why continuity is necessary but not sufficient.
- For piecewise functions, matching values (continuity) and matching slopes are separate conditions, and the first is forced by the second.

**Refuted misconceptions**

- "Every continuous function is differentiable" is false: $|x|$ is continuous at $0$ with slopes $\pm1$.
- "No visible corner means differentiable" is false: $x^{1/3}$ looks smooth, yet its slope at $0$ is infinite.

**Boundary.** Everything above is a statement about *one point*. $|x|$ is perfectly differentiable everywhere except $0$. The next chapter's rules for combining functions all assume the derivative exists at the point where they are applied.
