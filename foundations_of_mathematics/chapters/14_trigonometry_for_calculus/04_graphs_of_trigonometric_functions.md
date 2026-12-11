## Graphs of Trigonometric Functions

### Advance Organizer

Many real quantities repeat: tides, a Ferris wheel's height, a sound wave. Later, calculus will ask how fast such a quantity is changing, and that question only makes sense once you can draw the wave and read its features. This unit turns the moving point on the unit circle into a graph.

Two earlier ideas carry the load:

- **Radians and the unit circle (ch14.it02):** at angle $u$, the point on the unit circle has height $\sin u$ and horizontal position $\cos u$.
- **Transforming graphs (ch11.it03):** adding outside moves a graph up or down, multiplying outside stretches or flips it vertically, and changes made inside the parentheses act on $x$ in the opposite way.

Four new ideas are introduced: **periodicity**, **amplitude and midline**, **period and phase shift**, and **tangent asymptotes**. Each is a feature you can read off the point's motion.

> [!question] Entry Prediction  
> Graph $y=\sin x$ for $x$ from $0$ to $2\pi$: one smooth wave. Now predict the graph of $y=\sin(2x)$ on the same interval. Which is closest?  
> (a) One wave, stretched to twice as wide.  
> (b) Two complete waves, squeezed side by side.  
> (c) One wave, twice as tall.  
> Commit to an answer, then open the check.

> [!check]- Answer & Why  
> (b). In $\sin(2x)$ the inside quantity $2x$ is the angle of the point on the circle. As $x$ goes from $0$ to $2\pi$, the angle goes from $0$ to $4\pi$, which is two full laps. Two laps give two waves. Doubling the inside makes the point travel twice as fast, which squeezes the wave. It does not stretch it, and it does not change the height.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a Ferris wheel

A Ferris wheel has radius $20$ m, and its center is $25$ m above the ground. One lap takes $12$ minutes. A rider starts level with the center and moves upward.

- The unit circle is scaled up by $20$, so the rider's height above the center is $20\sin(\text{angle})$.
- One lap is $2\pi$ radians in $12$ minutes, so the angle grows by $\frac{2\pi}{12}=\frac{\pi}{6}$ radians per minute. After $t$ minutes the angle is $\frac{\pi t}{6}$.
- The height above the ground is $h(t)=25+20\sin\!\left(\frac{\pi t}{6}\right)$.

#### Representational: a table of the motion

| $t$ (min) | angle $\frac{\pi t}{6}$ | $\sin$ of angle | $h(t)$ (m) |
| --- | --- | --- | --- |
| 0 | $0$ | $0$ | $25$ |
| 3 | $\frac{\pi}{2}$ | $1$ | $45$ |
| 6 | $\pi$ | $0$ | $25$ |
| 9 | $\frac{3\pi}{2}$ | $-1$ | $5$ |
| 12 | $2\pi$ | $0$ | $25$ |
| 15 | $\frac{5\pi}{2}$ | $1$ | $45$ |

The row for $t=15$ repeats the row for $t=3$. The point at angle $u+2\pi$ is the same point as at angle $u$, so the height repeats.

#### Abstract: the vocabulary

- **Periodic:** a function is periodic if its graph repeats exactly after some fixed horizontal distance. The smallest such distance is the **period**. Since $\sin(u+2\pi)=\sin u$ and $\cos(u+2\pi)=\cos u$, both have period $2\pi$.
- **Midline:** the horizontal line halfway between the wave's highest and lowest heights. For the Ferris wheel it is $h=25$.
- **Amplitude:** the distance from the midline to a peak (an absolute-value idea). For the Ferris wheel it is $20$.
- **Phase shift:** how far the wave's starting point has slid horizontally.

The general form is

$$
y=A\sin\big(B(x-C)\big)+D\qquad (B>0)
$$

**Amplitude** is $|A|$, the **midline** is $y=D$, the **period** is $\dfrac{2\pi}{B}$, and the **phase shift** is $C$. We take $B>0$ throughout, and the boundary conditions below explain why that loses nothing.

(svg_diagram) One period of the sine wave, with its parts labeled:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 240" role="img" aria-label="(svg_diagram) One period of y = sin x with midline, amplitude and period marked" style="max-width:100%;height:auto;color:inherit">  
<title>(svg_diagram) One period of y = sin x</title>  
<line x1="30" y1="100" x2="420" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<text x="424" y="104" font-size="11" fill="currentColor">midline</text>  
<line x1="130" y1="100" x2="130" y2="30" stroke="currentColor" stroke-width="1.5" />  
<text x="136" y="22" font-size="11" fill="currentColor">peak height = midline + amplitude</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" points="40,100 70,65 100,39.4 130,30 160,39.4 190,65 220,100 250,135 280,160.6 310,170 340,160.6 370,135 400,100" />  
<line x1="40" y1="96" x2="40" y2="104" stroke="currentColor" />  
<line x1="130" y1="96" x2="130" y2="104" stroke="currentColor" />  
<line x1="220" y1="96" x2="220" y2="104" stroke="currentColor" />  
<line x1="310" y1="96" x2="310" y2="104" stroke="currentColor" />  
<line x1="400" y1="96" x2="400" y2="104" stroke="currentColor" />  
<text x="40" y="192" font-size="11" text-anchor="middle" fill="currentColor">0</text>  
<text x="130" y="192" font-size="11" text-anchor="middle" fill="currentColor">π/2</text>  
<text x="220" y="192" font-size="11" text-anchor="middle" fill="currentColor">π</text>  
<text x="310" y="192" font-size="11" text-anchor="middle" fill="currentColor">3π/2</text>  
<text x="400" y="192" font-size="11" text-anchor="middle" fill="currentColor">2π</text>  
<line x1="40" y1="206" x2="400" y2="206" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="201" x2="40" y2="211" stroke="currentColor" stroke-width="1.5" />  
<line x1="400" y1="201" x2="400" y2="211" stroke="currentColor" stroke-width="1.5" />  
<text x="220" y="228" font-size="11" text-anchor="middle" fill="currentColor">one period = 2π (the pattern repeats after this distance)</text>  
</svg>

### Sketching a Transformed Wave: Track the Point

To sketch $y=A\sin(B(x-C))+D$, you only need five key points. They come from the circle point's quarter-laps.

| Key point | $x$ | $y$ (for $A>0$) |
| --- | --- | --- |
| start (on midline, rising) | $C$ | $D$ |
| quarter lap (peak) | $C+\frac{P}{4}$ | $D+A$ |
| half lap (midline) | $C+\frac{P}{2}$ | $D$ |
| three-quarter lap (trough) | $C+\frac{3P}{4}$ | $D-A$ |
| full lap (midline) | $C+P$ | $D$ |

Here $P=\frac{2\pi}{B}$ is the period. If $A<0$, the wave is reflected, so the peak and trough swap. A cosine wave uses the same pattern, but it starts at its peak, because the point at angle $0$ has horizontal position $1$.

#### Worked Example: sketch $y=-2\sin(2x-\pi)+1$

1. **Factor so $x$ stands alone inside.** $2x-\pi=2\left(x-\frac{\pi}{2}\right)$. The shift is the value of $x$ that makes the inside zero, and factoring exposes it. So $B=2$ and $C=\frac{\pi}{2}$.
2. **Read the outside.** $A=-2$ and $D=1$. The midline is $y=1$, the amplitude is $|{-2}|=2$, and the negative sign means the wave goes down first.
3. **Find the period.** $P=\frac{2\pi}{2}=\pi$. The inside angle must travel $2\pi$ for one lap and advances $2$ per unit of $x$, so the distance needed is $\frac{2\pi}{2}$ (distance ÷ speed).
4. **Place the start.** The inside is $0$ when $x=\frac{\pi}{2}$, so the start is $\left(\frac{\pi}{2},1\right)$, on the midline.
5. **Step by a quarter period $\frac{\pi}{4}$.** The key points are $x=\frac{\pi}{2},\frac{3\pi}{4},\pi,\frac{5\pi}{4},\frac{3\pi}{2}$ with heights $1,\,-1,\,1,\,3,\,1$. The first height after the start is a trough ($1-2$) because $A<0$.
6. **Check one point.** At $x=\frac{5\pi}{4}$ the inside is $\frac{5\pi}{2}-\pi=\frac{3\pi}{2}$. Then $-2(-1)+1=3$ ✓.

#### Faded Example

> [!question] Faded Example: $y=4\sin(3x)-1$  
> Fill in: amplitude, midline, period, start point, and the five key $x$-values with their heights.

> [!check]- Answer & Why  
> Amplitude $4$ (that is $|A|$). Midline $y=-1$ (that is $D$). Period $\frac{2\pi}{3}$. There is no inner subtraction, so $C=0$ and the start is $(0,-1)$. A quarter period is $\frac{\pi}{6}$, so the key $x$-values are $0,\frac{\pi}{6},\frac{\pi}{3},\frac{\pi}{2},\frac{2\pi}{3}$ with heights $-1,\,3,\,-1,\,-5,\,-1$. Peak $=-1+4=3$ and trough $=-1-4=-5$, because $A>0$.

### Tangent Asymptotes

Recall that tangent of an angle is the point's **height divided by its horizontal position**, $y/x$. This is the slope of the radius. Watch what happens as the point nears the top of the circle.

(svg_diagram) Tangent grows as the horizontal position shrinks:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 235" role="img" aria-label="(svg_diagram) Point at 5π/12 on the unit circle with y about 0.97 and x about 0.26" style="max-width:100%;height:auto;color:inherit">  
<title>(svg_diagram) Point near the top of the unit circle: small x makes y/x large</title>  
<line x1="10" y1="110" x2="230" y2="110" stroke="currentColor" stroke-width="1" />  
<line x1="110" y1="10" x2="110" y2="210" stroke="currentColor" stroke-width="1" />  
<circle cx="110" cy="110" r="80" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="110" y1="110" x2="130.7" y2="32.7" stroke="currentColor" stroke-width="2" />  
<line x1="130.7" y1="32.7" x2="130.7" y2="110" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
<line x1="110" y1="110" x2="130.7" y2="110" stroke="currentColor" stroke-width="4" />  
<circle cx="130.7" cy="32.7" r="3.5" fill="currentColor" />  
<text x="138" y="75" font-size="11" fill="currentColor">y ≈ 0.97</text>  
<text x="112" y="128" font-size="11" fill="currentColor">x ≈ 0.26</text>  
<text x="12" y="226" font-size="11" fill="currentColor">angle 5π/12: y/x ≈ 3.7. Closer to the top, x → 0.</text>  
</svg>

| angle | point $(x,y)$ | $y/x$ |
| --- | --- | --- |
| $-\frac{\pi}{4}$ | $\left(\frac{\sqrt2}{2},-\frac{\sqrt2}{2}\right)$ | $-1$ |
| $0$ | $(1,0)$ | $0$ |
| $\frac{\pi}{4}$ | $\left(\frac{\sqrt2}{2},\frac{\sqrt2}{2}\right)$ | $1$ |
| $\frac{\pi}{3}$ | $\left(\frac12,\frac{\sqrt3}{2}\right)$ | $\sqrt3\approx1.73$ |
| $1.5$ rad | about $(0.07,\,1.00)$ | about $14$ |
| $\frac{\pi}{2}$ | $(0,1)$ | undefined |

At angle $\frac{\pi}{2}$ the horizontal position is $0$, so $y/x$ is a division by zero, which is undefined. Just before $\frac{\pi}{2}$, $x$ is a tiny positive number and the ratio is huge and positive. Just after, $x$ is a tiny negative number and the ratio is huge and negative. The graph has a **vertical asymptote** at $x=\frac{\pi}{2}$.

This matches rational function graphs (ch12.it03): a vertical asymptote appears where the denominator is zero and the numerator is not. A hole would need both to vanish. Here the point is on the unit circle, so $x$ and $y$ are never both $0$. Tangent therefore has asymptotes and no holes.

The point at angle $u+\pi$ is directly opposite, at $(-x,-y)$, and $\frac{-y}{-x}=\frac{y}{x}$. So tangent has **period $\pi$**, and its asymptotes repeat every $\pi$: $\ldots,-\frac{\pi}{2},\frac{\pi}{2},\frac{3\pi}{2},\ldots$

For $y=A\tan(B(x-C))+D$ (with $B>0$):

- The period is $\frac{\pi}{B}$.
- The nearest asymptotes to the center point are $x=C\pm\frac{\pi}{2B}$.
- The graph passes through the center point $(C,D)$.
- There is **no amplitude**, because the heights are unbounded. $A$ only makes the climb steeper.

> [!question] Faded Example: sketch one branch of $y=\tan(2x-\frac{\pi}{2})$  
> Factor the inside, then give $C$, the period, the two asymptotes around the center, and one extra point to check the shape.

> [!check]- Answer & Why  
> $2x-\frac{\pi}{2}=2\left(x-\frac{\pi}{4}\right)$, so $B=2$ and $C=\frac{\pi}{4}$. The period is $\frac{\pi}{2}$. The asymptotes are at $\frac{\pi}{4}\pm\frac{\pi}{4}$, which is $x=0$ and $x=\frac{\pi}{2}$. The branch rises through the center $\left(\frac{\pi}{4},0\right)$, because the inside is $0$ there and $\tan 0=0$. Check: at $x=\frac{3\pi}{8}$ the inside is $\frac{3\pi}{4}-\frac{\pi}{2}=\frac{\pi}{4}$, and $\tan\frac{\pi}{4}=1$, so the point $\left(\frac{3\pi}{8},1\right)$ is on the branch.

### First-Principles Mechanism & Misconceptions

#### The causal chain

The inside expression $u=B(x-C)$ is the **angle** of the point on the circle. $B$ is its speed in radians per unit of $x$, and $x$ plays the role of time. One lap needs $u$ to travel $2\pi$, so

$$
\text{period}=\frac{\text{distance}}{\text{speed}}=\frac{2\pi}{B}.
$$

The start is where $u=0$, which is $x=C$.

```mermaid
flowchart LR
  X["input x"] --> S["slide: x − C"]
  S --> Z["speed: u = B(x − C)"]
  Z --> P["point at angle u on the circle"]
  P --> H["height of point = sin u"]
  H --> V["stretch by A, lift by D"]
  V --> Y["output y"]
```

The changes inside ($C$, $B$) decide *where along the circle* the point is. The changes outside ($A$, $D$) only rescale the height afterward.

**Boundary conditions.**

- A negative $B$ runs the point backward. Because the point at angle $-u$ is the mirror image of the point at angle $u$, $\sin(-u)=-\sin u$, so for sine the sign moves into $A$. We lose nothing by assuming $B>0$.
- $B=0$ freezes the point, which gives a constant, not a wave.
- $A=0$ gives a flat line at $y=D$, with amplitude $0$.

#### Misconception 1: "$\sin(2x)$ has double the period"

> [!question] Predict  
> A friend says: "The 2 doubles things, so $\sin(2x)$ takes twice as long, $4\pi$, to repeat." Test the claim at $x=\frac{\pi}{4}$ and $x=\pi$. What do you find?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** at $x=\frac{\pi}{4}$, $\sin\frac{\pi}{2}=1$, a peak that already arrives at $\frac{\pi}{4}$ instead of $\frac{\pi}{2}$. At $x=\pi$, $\sin 2\pi=0$, and the point is back at its start after one lap. The wave finished at $\pi$, not $4\pi$. **Repair:** the 2 multiplies the *speed* of the point, and more speed means *less* time per lap. The period is $\frac{2\pi}{2}=\pi$, which is half of $2\pi$. Multiplying inside divides the period.

#### Misconception 2: "$\sin(2x-\pi)$ is shifted right by $\pi$"

> [!question] Predict  
> Where does the wave $y=\sin(2x-\pi)$ start rising from the midline? Is it $x=\pi$?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** at $x=\pi$ the inside is $2\pi-\pi=\pi$, so $y=\sin\pi=0$. The wave is on the midline there, but it is not at its *start*. The inside is $0$ at $x=\frac{\pi}{2}$, and $\sin 0=0$ with the point about to rise. **Repair:** "$-\pi$" is subtracted from $2x$, not from $x$. Factor first: $2x-\pi=2\left(x-\frac{\pi}{2}\right)$, so the shift is $\frac{\pi}{2}$. The shift is always the number left after pulling $B$ out.

### Contrasting Cases

| Function | Amplitude | Midline | Period | Start point | What changed |
| --- | --- | --- | --- | --- | --- |
| $y=\sin x$ | $1$ | $y=0$ | $2\pi$ | $(0,0)$ | parent wave |
| $y=3\sin x$ | $3$ | $y=0$ | $2\pi$ | $(0,0)$ | taller only (outside multiplier) |
| $y=\sin(3x)$ | $1$ | $y=0$ | $\frac{2\pi}{3}$ | $(0,0)$ | faster point, narrower waves |
| $y=\sin\left(x-\frac{\pi}{3}\right)$ | $1$ | $y=0$ | $2\pi$ | $\left(\frac{\pi}{3},0\right)$ | slid right, shape unchanged |
| $y=\sin x+2$ | $1$ | $y=2$ | $2\pi$ | $(0,2)$ | lifted, shape unchanged |
| **Non-example:** $y=\tan x$ | none (unbounded) | none | $\pi$ | center $(0,0)$ | has asymptotes, so amplitude does not apply |
| **Non-example:** $y=x\sin x$ | none | none | none | $(0,0)$ | it swings up and down, but the swings grow with $\lvert x\rvert$, so the graph never repeats exactly |

The first five rows differ in exactly one parameter each, so you can see which parameter controls which feature. The non-examples show the two ways a graph can fail: unbounded (tangent) or never repeating ($x\sin x$).

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, using the point on the circle, explain why $y=\sin(Bx)$ has period $\frac{2\pi}{B}$.

> [!check]- Answer & Why  
> The inside $Bx$ is the point's angle. It grows by $B$ radians per unit of $x$. One full lap is $2\pi$ radians, so the distance in $x$ needed is $\frac{2\pi}{B}$ (distance ÷ speed). After that the point is back where it started, so the height repeats.

> [!question] 2. Discrimination  
> Which function is the parent sine wave shifted right by $\frac{\pi}{4}$ with the same shape: $\sin(2x-\frac{\pi}{4})$, $\sin\left(2\left(x-\frac{\pi}{4}\right)\right)$, or $\sin(2x)-\frac{\pi}{4}$?

> [!check]- Answer & Why  
> None of the three has the parent's period, because all of them contain a $2$ inside. Of those with a horizontal shift, only $\sin\left(2\left(x-\frac{\pi}{4}\right)\right)$ has $C=\frac{\pi}{4}$, and it is a squeezed wave. The first one is shifted by $\frac{\pi}{8}$, because $2x-\frac{\pi}{4}=2\left(x-\frac{\pi}{8}\right)$. The third shifts the *height* down by $\frac{\pi}{4}$, not the wave sideways. The question has no exact match. The key skill is to factor first and read $C$ from the factored form.

> [!question] 3. Novel transfer  
> A harbor's water depth varies between $2$ m and $10$ m. High tide, at $t=0$ hours, is $10$ m, and the cycle repeats every $12$ hours. Write a formula $d(t)$ and verify two values.

> [!check]- Answer & Why  
> Midline $=\frac{10+2}{2}=6$ and amplitude $=\frac{10-2}{2}=4$. Depth starts at its peak, so use cosine, which starts at its peak. The speed is $B=\frac{2\pi}{12}=\frac{\pi}{6}$. So $d(t)=4\cos\!\left(\frac{\pi t}{6}\right)+6$. Check: $d(0)=4+6=10$ ✓, and $d(6)=4\cos\pi+6=2$ ✓ (low tide after half a cycle).

> [!question] 4. Tangent  
> For $y=\tan\left(\frac{x}{2}\right)$, find the period and the asymptotes nearest the origin. Explain why they are asymptotes rather than holes.

> [!check]- Answer & Why  
> Here $B=\frac12$, so the period is $\frac{\pi}{1/2}=2\pi$. The asymptotes are at $x=\pm\frac{\pi}{2B}=\pm\pi$ (check: $\frac{x}{2}=\frac{\pi}{2}$ at $x=\pi$). They are asymptotes because at those angles the horizontal position $x$ of the circle point is $0$ while the height is $\pm1$, which is not $0$. A nonzero amount divided by zero blows up. A hole needs both parts to vanish together, which is impossible for a point on the unit circle.

> [!question] 5. Spiral link (ch11.it03 Transforming Graphs)  
> In $y=2f\big(3(x-1)\big)+4$ for any parent $f$, which changes move $x$-positions and which move heights? For $f=\sin$, where does the parent's peak $\left(\frac{\pi}{2},1\right)$ land?

> [!check]- Answer & Why  
> The inside changes ($-1$ and the factor $3$) act on $x$: slide right by $1$, then compress horizontally by $3$. The outside changes ($2$ and $+4$) act on heights: stretch by $2$, lift by $4$. For the peak, solve for the $x$ where the inside equals the parent's $x$: $3(x-1)=\frac{\pi}{2}$ gives $x=1+\frac{\pi}{6}$. The height is $2(1)+4=6$. The peak lands at $\left(1+\frac{\pi}{6},\,6\right)$. This is the same recipe as in ch11, with sine as the parent.

### Retention Anchors

**Primitives**

- Periodic: the graph repeats after a fixed horizontal distance. Sine and cosine have period $2\pi$, and tangent has period $\pi$.
- $y=A\sin(B(x-C))+D$: amplitude $|A|$, midline $y=D$, period $\frac{2\pi}{B}$, phase shift $C$.
- Five key points per period, spaced a quarter period apart, starting at $x=C$.
- Tangent is height over horizontal position. Its asymptotes are where the horizontal position is $0$.

**Causal edges**

- $x$ is the "time", and $u=B(x-C)$ is the angle of the circle point.
- Bigger $B$ means a faster point, hence a shorter period.
- The inside changes move the point along the circle, and the outside changes rescale the height afterward.
- A zero horizontal position with nonzero height gives an asymptote (a nonzero value divided by $0$), and holes cannot occur on the unit circle.

**Refuted misconceptions**

- ✗ "$\sin(2x)$ has double the period." The period is $\frac{2\pi}{2}=\pi$. The 2 speeds the point up.
- ✗ "$\sin(2x-\pi)$ is shifted by $\pi$." Factor first: $2\left(x-\frac{\pi}{2}\right)$ gives a shift of $\frac{\pi}{2}$.
