## Lines, slope, and secant lines: average rate of change

### Advance Organizer

**Where this sits.** Calculus studies one question: *how fast does an output change when its input changes?* Before you can ask that about a curve at a single instant (later units), you need to answer it for a straight line and for a curve over a whole stretch. This unit builds that foundation.

**What you already have (one-line refreshers).**

- A function $f(x)$ gives exactly one output for each input, and its **graph** is the set of points $(x, f(x))$.
- You can plot and read points $(x, y)$ on the coordinate plane.
- You can rearrange a linear equation to isolate one unknown, which you will do once below.

**The problem solved.** "How steep is this?" needs a single number that does not depend on how you drew the picture. That number is the **slope**. This unit introduces three ideas:

1. **Slope** as rise over run, $\Delta y / \Delta x$, carrying units.
2. **Point-slope form** of a line.
3. The **secant line**, whose slope is the *average rate of change* over an interval.

> [!question] Entry Prediction  
> A bus is 60 km from its starting depot at hour 2 and 210 km from it at hour 5. Before reading further, commit to a number for its *average speed* between hour 2 and hour 5 (with units). Two students disagree. Student A says $210 \div 5 = 42$. Student B says $(210 - 60) \div (5 - 2)$. Which is right, and what does the other calculation actually measure?

> [!check]- Answer & Why  
> Student B is right: $150 \div 3 = 50$ km/h. Average speed asks how much distance was gained *during the stretch we care about*, so we need the **change** in distance (210 − 60 = 150 km) over the **change** in time (5 − 2 = 3 h). Student A's $210 \div 5 = 42$ divides the *total* distance since departure by the *total* time since departure, which is the average over hours 0 to 5, a different stretch. It also silently assumes the clock started at the depot. The key habit is to subtract before you divide.

### Concrete-to-Abstract Model

**Grounded case: the bus.** An odometer-style log of the bus:

| time $t$ (hours) | distance from depot $d$ (km) |
| --- | --- |
| 2 | 60 |
| 3 | 60 |
| 5 | 210 |

Average speed over each stretch:

| stretch | $\Delta d$ (km) | $\Delta t$ (h) | $\Delta d / \Delta t$ |
| --- | --- | --- | --- |
| hour 2 to hour 5 | $210 - 60 = 150$ | $5 - 2 = 3$ | 50 km/h |
| hour 2 to hour 3 | $60 - 60 = 0$ | $3 - 2 = 1$ | 0 km/h |
| hour 3 to hour 5 | $210 - 60 = 150$ | $5 - 3 = 2$ | 75 km/h |

The bus was parked for the whole of hour 2 to hour 3, then covered 150 km in two hours. The 50 km/h figure describes the *whole stretch*. At no single moment need the bus have been going 50 km/h.

**Naming the pattern.** The Greek capital letter $\Delta$ (delta) is read "change in" and always means *final minus initial*. For two points $(x_1, y_1)$ and $(x_2, y_2)$:

$$
m = \frac{\Delta y}{\Delta x} = \frac{y_2 - y_1}{x_2 - x_1}
$$

Here $\Delta y$ is the **rise**, $\Delta x$ is the **run**, and $m$ is the **slope**. The units of the slope are *units of $y$ per unit of $x$*: kilometers per hour, in the bus case. Subtracting in the opposite order in both numerator and denominator flips both signs and gives the same $m$.

**From line to curve.** On a straight line, any two points give the same slope. On a curve, the answer depends on which two points you pick. Take the graph of $f(x) = x^2$, whose points are $(1, 1)$, $(2, 4)$ and $(3, 9)$:

- From $x = 1$ to $x = 3$: $\dfrac{9 - 1}{3 - 1} = 4$.
- From $x = 1$ to $x = 2$: $\dfrac{4 - 1}{2 - 1} = 3$.
- From $x = 2$ to $x = 3$: $\dfrac{9 - 4}{3 - 2} = 5$.

The curve gets steeper as $x$ grows, so each interval has its own slope. A **secant line** is the straight line through two points of a curve. Its slope is the **average rate of change** of $f$ over the interval between them:

$$
\text{average rate of change from } x = a \text{ to } x = b \;=\; \frac{f(b) - f(a)}{b - a}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 310" role="img" style="max-width:480px;width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>(svg_diagram) Secant line through P(1,1) and Q(3,9) on y = x squared, with run Δx = 2 and rise Δy = 8</title>  
 <line x1="40" y1="280" x2="380" y2="280" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="280" x2="40" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <text x="372" y="298" fill="currentColor">x</text>  
 <text x="22" y="30" fill="currentColor">y</text>  
 <text x="117" y="296" fill="currentColor">1</text>  
 <text x="197" y="296" fill="currentColor">2</text>  
 <text x="277" y="296" fill="currentColor">3</text>  
 <text x="357" y="296" fill="currentColor">4</text>  
 <text x="24" y="164" fill="currentColor">5</text>  
 <text x="18" y="44" fill="currentColor">10</text>  
 <polyline points="40,280 60,278.5 80,274 100,266.5 120,256 140,242.5 160,226 180,206.5 200,184 220,158.5 240,130 260,98.5 280,64 296,34.2" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <line x1="100" y1="280" x2="300" y2="40" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
 <line x1="120" y1="256" x2="280" y2="256" stroke="currentColor" stroke-width="1.5" />  
 <line x1="280" y1="256" x2="280" y2="64" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="120" cy="256" r="4.5" fill="currentColor" />  
 <circle cx="280" cy="64" r="4.5" fill="currentColor" />  
 <text x="112" y="250" text-anchor="end" fill="currentColor">P (1, 1)</text>  
 <text x="270" y="54" text-anchor="end" fill="currentColor">Q (3, 9)</text>  
 <text x="200" y="272" text-anchor="middle" fill="currentColor">run Δx = 2</text>  
 <text x="290" y="165" fill="currentColor">rise Δy = 8</text>  
 <text x="130" y="60" fill="currentColor">slope = 8 / 2 = 4</text>  
</svg>

**Invariant.** Slope is the change in output per **one unit** of input change, measured between two chosen points. The two-point *interval* is part of the answer.

> [!question] Check Before Moving On  
> In the diagram, the curve passes *below* the dashed secant line between $P$ and $Q$. Predict: is the curve steeper than the secant's slope of 4 near $P$ or near $Q$?

> [!check]- Answer & Why  
> Near $Q$. Earlier, the slope from $x = 1$ to $x = 2$ was 3 (below 4) and from $x = 2$ to $x = 3$ was 5 (above 4). The secant slope of 4 sits between these, so the curve is flatter than 4 early in the interval and steeper than 4 late. The average hides that variation.

### Worked → Faded Practice + Misconception Repair

**Point-slope form: derivation.** Suppose a line has slope $m$ and passes through the known point $(x_1, y_1)$. Take any other point $(x, y)$ on the line. The slope between $(x_1, y_1)$ and $(x, y)$ must also equal $m$, because slope on a line does not depend on which pair you pick:

$$
\frac{y - y_1}{x - x_1} = m
$$

Multiply both sides by $x - x_1$ to clear the denominator:

$$
y - y_1 = m\,(x - x_1)
$$

This is **point-slope form**. It works from any one point plus the slope, with no need to find a $y$-intercept first.

**Worked Example 1: line through two points.** Find the slope and equation of the line through $A(2, 3)$ and $B(6, 11)$.

1. *Slope.* $m = \dfrac{11 - 3}{6 - 2} = \dfrac{8}{4} = 2$. (Rise 8 over run 4.)
2. *Choose a point.* Use $A(2, 3)$. Either point works, since both lie on the line.
3. *Point-slope.* $y - 3 = 2(x - 2)$.
4. *Rearrange to isolate $y$.* $y - 3 = 2x - 4$, so $y = 2x - 1$.
5. *Check with the other point.* At $x = 6$: $2(6) - 1 = 11$ ✓.

**Worked Example 2: a secant of a curve.** For $f(x) = x^2 - 2x$, find the secant line from $x = 1$ to $x = 4$.

1. *Get both points.* $f(1) = 1 - 2 = -1$, so the point is $(1, -1)$. $f(4) = 16 - 8 = 8$, so the point is $(4, 8)$.
2. *Average rate of change.* $m = \dfrac{8 - (-1)}{4 - 1} = \dfrac{9}{3} = 3$. Subtracting a negative adds, which is the usual place for sign slips.
3. *Point-slope with $(1, -1)$.* $y - (-1) = 3(x - 1)$, so $y + 1 = 3x - 3$ and $y = 3x - 4$.
4. *Check with $(4, 8)$.* $3(4) - 4 = 8$ ✓.

**Faded Example (you finish it).** For the same $f(x) = x^2 - 2x$, find the secant line from $x = 2$ to $x = 5$. Step 1 is done for you: $f(2) = 4 - 4 = 0$, giving the point $(2, 0)$.

> [!question] Faded Step  
> Complete the remaining steps: find $f(5)$, the slope $m$, the point-slope equation, and $y = \dots$, and then verify with the second point.

> [!check]- Answer & Why  
> $f(5) = 25 - 10 = 15$, so the second point is $(5, 15)$. Slope: $m = \dfrac{15 - 0}{5 - 2} = 5$. Point-slope with $(2, 0)$: $y - 0 = 5(x - 2)$, so $y = 5x - 10$. Check at $x = 5$: $25 - 10 = 15$ ✓. The check matters because it catches a slip in $f(5)$ or in the subtraction order.

**Boundary: the vertical line.** Take the points $(3, 1)$ and $(3, 7)$. Then $\Delta x = 3 - 3 = 0$, and $\Delta y / \Delta x = 6/0$ is undefined. A vertical line (here $x = 3$) has **no slope**. This never happens for a secant of a function's graph, because a function gives one output per input, so two graph points cannot share the same $x$.

**Misconception 1: "slope is $y / x$."** Test it. On the line $y = 2x - 1$, the point $(2, 3)$ gives $y/x = 1.5$ and the point $(6, 11)$ gives $y/x \approx 1.83$. One line cannot have two different slopes, yet its true slope is 2 at both. The ratio $y/x$ only equals the slope for a line through the origin $(0, 0)$, where $\Delta y = y - 0$ and $\Delta x = x - 0$. In general, slope compares *changes*, so you must subtract first.

**Misconception 2: "the average rate holds at every moment."** The bus averaged 50 km/h from hour 2 to hour 5, but was at 0 km/h for all of hour 2 to hour 3 and averaged 75 km/h over hour 3 to hour 5. A secant slope summarizes an *interval*. It does not describe any single instant. Shrinking the interval toward one instant is the work of the upcoming limit units.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> A phone battery reads 80% at 1:00 pm and 35% at 4:00 pm. (a) Compute the average rate of change with units. (b) A friend says "so at 2:00 pm it was draining at exactly that rate." Explain, using the bus example, why the data cannot support that claim. (c) Why would "$35 \div 4$" be the wrong calculation here?

> [!check]- Answer & Why  
> (a) $\Delta B = 35 - 80 = -45$ percentage points and $\Delta t = 3$ hours, so the rate is $-15$ percentage points per hour. The negative sign means the battery level falls as time increases. (b) Two readings tell us only the *net* change over three hours. As with the parked bus, the phone could have drained quickly during a video call and barely at all while idle. The secant slope averages over the interval, so it cannot reveal the rate at 2:00 pm. (c) $35 \div 4$ divides a level by a clock reading. Neither is a change, and the 4 is arbitrary, since it depends on a clock label. Slope requires subtracting both coordinates first.

> [!question] Exit Check 2: Novel Application  
> Let $g(x) = x^2 - 3x$. (a) Find the average rate of change of $g$ from $x = 1$ to $x = 3$. (b) Write the equation of the secant line in the form $y = \dots$ and verify it. (c) State why no secant line of $y = g(x)$ can be vertical.

> [!check]- Answer & Why  
> (a) $g(1) = 1 - 3 = -2$ and $g(3) = 9 - 9 = 0$, so $m = \dfrac{0 - (-2)}{3 - 1} = \dfrac{2}{2} = 1$. (b) Using $(3, 0)$: $y - 0 = 1(x - 3)$, so $y = x - 3$. Check with $(1, -2)$: $1 - 3 = -2$ ✓. (c) A vertical line needs two graph points with the same $x$ and different $y$. A function assigns exactly one output to each input, so such a pair does not exist and $\Delta x$ can never be 0 for two distinct graph points.

### Retention Anchors

| Primitive | Meaning |
| --- | --- |
| Slope $m = \Delta y/\Delta x$ | Change in output per one unit of input; units are $y$-units per $x$-unit |
| Point-slope form | $y - y_1 = m(x - x_1)$, from the slope between $(x_1, y_1)$ and a general $(x, y)$ |
| Secant line | The line through two graph points; its slope is the average rate of change over that interval |

**Causal edges.**

- Subtracting coordinates in the same order in numerator and denominator keeps the sign right, so the choice of order does not change $m$.
- On a straight line, every point pair gives one slope. On a curve, each interval gives its own, which is why a secant needs both endpoints stated.
- A function has one output per input, so its graph has no two points above the same $x$, and so none of its secants is vertical.

**Boundary conditions.**

- A vertical line has $\Delta x = 0$ and **no slope** (undefined, not zero).
- A secant slope describes an **interval**, not an instant. The bus averaged 50 km/h while being parked for an hour.
- $y/x$ equals the slope only for lines through the origin.

**Bridge forward (preview only; nothing here is used yet).**

- *Single-variable:* shrinking the interval between the two points toward one point turns the secant into a tangent. Its slope is the **derivative**, the instantaneous rate, and this is the subject of the limit units.
- *Multivariable:* a function with two inputs, such as the height of a hillside by east-west and north-south position, has one slope for each input when you hold the other fixed. Collected together, those slopes form the **gradient**, which gives the direction of steepest ascent.
- *Physics and Machine Learning:* velocity is the slope of position against time. In training a model, the slope tells you how much the error changes per unit change in a parameter, which tells you which way to adjust it.

**Next unit preview:** ch00.it08 covers exponent laws, inverse functions, and logarithms.
