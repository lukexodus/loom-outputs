## Rates of Change: Derivatives from a Stopwatch

### Advance Organizer

**Where this fits:** Electricity and magnetism keep asking *how fast something is changing*. Later you will meet electric current (how fast charge passes a point) and voltages produced by changing magnetic fields. This unit builds the tool for both, using a cart you can picture.

**Two quick refreshers:**

- **Units and prefixes (ch00.it01):** units multiply and divide like algebra, and milli (m) means $10^{-3}$ while micro (µ) means $10^{-6}$.
- **Graphs:** read a point by going across for one quantity and up for the other, and read a trend from whether the curve rises, falls or stays flat.

**One graph word:** the **slope** of a straight line is "rise over run", the vertical change divided by the horizontal change.

**By the end you can** estimate a rate from a table, explain what "rate at one instant" means, sketch the rate graph of a curve, and say when no rate exists.

> [!question] Entry Prediction  
> A cart is pushed up a ramp. It slows, stops for an instant at the top, then rolls back.
>
> 1. At one single instant, no time passes and no distance is covered. Can the cart still have a velocity *at* that instant?
> 2. At the top, where the cart is momentarily stopped, is its acceleration zero?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why
>
> 1. **Yes.** It is defined as the value that average velocities settle toward as the time interval around that instant shrinks. You never divide zero by zero.
> 2. **No.** Velocity is changing from "up the ramp" to "down the ramp" right through that instant. A quantity can equal zero while still changing.
>
> Both ideas are built step by step below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the cart's position table

A cart speeds up along a straight track. A sensor records its **position** $x$ (distance from a zero mark) at time $t$.

| $t$ (s) | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 2 | 8 | 18 |

The symbol $\Delta$ (Greek "delta") means **change in**: the later value minus the earlier value.

The **average rate of change** is the change in one quantity divided by the change in another. For position against time:

$$
\text{average velocity} = \frac{\Delta x}{\Delta t} = \frac{x_\text{later} - x_\text{earlier}}{t_\text{later} - t_\text{earlier}}
$$

#### Worked Example 1: average velocity

| Step | From 1 s to 2 s | Why this step |
| --- | --- | --- |
| Change in position | $\Delta x = 8 - 2 = 6$ m | Only the movement *during* the interval counts |
| Change in time | $\Delta t = 2 - 1 = 1$ s | Same two moments, same order |
| Divide | $6/1 = 6$ m/s | "Metres gained per second" |
| Unit check | m ÷ s = m/s | A velocity must be length over time |

From 1 s to **3** s you get $(18-2)/2 = 8$ m/s. The answer depends on the interval, so what is the velocity *at* $t = 1$ s?

#### Shrinking the interval

These readings follow the rule $x = 2t^2$ (with $x$ in metres and $t$ in seconds). Check: $2 \times 3^2 = 18$. The rule lets us look at much shorter intervals, all starting at 1 s.

| $\Delta t$ (s) | End time (s) | $x$ at end (m) | $\Delta x$ (m) | $\Delta x / \Delta t$ (m/s) |
| --- | --- | --- | --- | --- |
| 1 | 2 | 8 | 6 | **6** |
| 0.5 | 1.5 | 4.5 | 2.5 | **5** |
| 0.1 | 1.1 | 2.42 | 0.42 | **4.2** |
| 0.01 | 1.01 | 2.0402 | 0.0402 | **4.02** |
| 0.001 | 1.001 | 2.002002 | 0.002002 | **4.002** |

$\Delta x$ and $\Delta t$ both get tiny, but their **ratio** closes in on 4 m/s.

The same check as a short script, where `h` stands for $\Delta t$. A negative `h` looks at the interval just *before* 1 s.

```python
def x(t):                      # position in metres, t in seconds
    return 2 * t**2

for h in [1, 0.5, 0.1, 0.01, 0.001, -0.001]:
    rate = (x(1 + h) - x(1)) / h
    print(f"h = {h:>7} s   average velocity = {rate:.4f} m/s")
```

The last two lines print `4.0020` and `3.9980`. Both sides are heading for the same number.

#### Representational: what shrinking looks like

A straight line through two points of a curve is called a **secant line**. Its slope is exactly the average rate between those points.

**Figure 1 (svg_diagram): secant lines swinging toward the tangent line at point P**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 330" width="100%" role="img">  
<title>Secant lines approaching the tangent line (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<line x1="60" y1="290" x2="450" y2="290" />  
<line x1="60" y1="290" x2="60" y2="25" />  
<line x1="220" y1="286" x2="220" y2="294" />  
<line x1="380" y1="286" x2="380" y2="294" />  
<line x1="56" y1="234" x2="64" y2="234" />  
<line x1="56" y1="66" x2="64" y2="66" />  
<path d="M60,290 Q228,290 396,43" stroke-width="3" />  
</g>  
<line x1="190" y1="265.5" x2="400" y2="45" stroke="`#d97706`" stroke-width="2" stroke-dasharray="8 4" />  
<line x1="180" y1="269" x2="380" y2="94" stroke="`#2563eb`" stroke-width="2" stroke-dasharray="3 3" />  
<line x1="150" y1="283" x2="400" y2="108" stroke="`#dc2626`" stroke-width="2.5" />  
<circle cx="220" cy="234" r="5" fill="`#dc2626`" />  
<circle cx="300" cy="164" r="4" fill="`#2563eb`" />  
<circle cx="380" cy="66" r="4" fill="`#d97706`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="455" y="294">t (s)</text>  
<text x="44" y="18">x (m)</text>  
<text x="216" y="310">1</text>  
<text x="376" y="310">2</text>  
<text x="40" y="238">2</text>  
<text x="40" y="70">8</text>  
<text x="230" y="254">P</text>  
<text x="405" y="49" fill="`#d97706`">1 to 2 s: 6 m/s</text>  
<text x="386" y="95" fill="`#2563eb`">1 to 1.5 s: 5 m/s</text>  
<text x="405" y="120" fill="`#dc2626`">tangent: 4 m/s</text>  
</g>  
</svg>

The **tangent line** at P is the line the secants swing toward. It shows the direction the curve is heading right at P. (This is a different use of the word "tangent" from the side ratio in trigonometry.)

#### Why it lands on exactly 4

A table only suggests the answer, and algebra shows why. Write $h$ for the small time step.

| Step | Result | Why |
| --- | --- | --- |
| Position at $1+h$ | $2(1+h)^2 = 2 + 4h + 2h^2$ | $(1+h)(1+h) = 1 + 2h + h^2$ |
| Subtract position at 1 s | $\Delta x = 4h + 2h^2$ | The starting 2 m cancels |
| Divide by $h$ (not zero) | $\Delta x / h = 4 + 2h$ | Every term had an $h$ in it |
| Let $h$ shrink toward 0 | $4$ m/s | The leftover $2h$ becomes negligible |

We simplify **while $h$ is not zero**, then ask where the result is heading.

#### Abstract: the invariant rule

A **limit** is the value an expression settles toward as some input gets closer and closer to a target. The **instantaneous rate of change** is the limit of the average rate as the interval shrinks. It is called the **derivative**:

$$
\frac{dx}{dt} = \lim_{\Delta t \to 0} \frac{x(t+\Delta t) - x(t)}{\Delta t}
$$

- $x(t)$ means "the position at time $t$".
- $\lim_{\Delta t \to 0}$ means "where this heads as $\Delta t$ shrinks toward zero".
- $\frac{dx}{dt}$ is read "dee x dee t". Treat it as one name; do not cancel the letters d.
- On a graph, **the derivative at a point is the slope of the tangent line there**.

Two derivatives of motion have their own names:

| Quantity | Meaning | Unit | Sign tells you |
| --- | --- | --- | --- |
| **Velocity** $v = dx/dt$ | rate of change of position | m/s | which way it moves |
| **Acceleration** $a = dv/dt$ | rate of change of velocity | (m/s)/s = m/s² | which way velocity is being changed |

**Speed** is the size (magnitude) of velocity, ignoring direction.

```mermaid
flowchart LR
    X["Position x (m): where is it?"] -->|"slope of x-t graph"| V["Velocity v (m/s): how is x changing?"]
    V -->|"slope of v-t graph"| A["Acceleration a (m/s²): how is v changing?"]
    Z["Choice of zero mark"] -.->|"shifts x only, cancels in Δx"| X
```

#### Worked Example 2: sketch the rate graphs for the ramp cart

The ramp cart from your prediction has $x = 4t - t^2$ (metres, seconds), with positive $x$ pointing up the ramp.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 3 | 4 | 3 | 0 |

**Step 1: estimate velocity.** Use one reading before and one after the moment you care about. This centres the interval on that moment.

- At 1 s: $v \approx (4-0)/2 = +2$ m/s
- At 2 s: $v \approx (3-3)/2 = 0$ m/s
- At 3 s: $v \approx (0-4)/2 = -2$ m/s

For this curve shape the centred estimate happens to be exact. In general it is only an estimate.

**Step 2: handle the ends.** At $t = 0$ there is no earlier reading, so use a very short step: $x(0.01) = 0.0399$ m, giving $3.99$ m/s, which points to $+4$ m/s. By symmetry the end value at 4 s is $-4$ m/s.

**Step 3: plot velocity.** The values $+4, +2, 0, -2, -4$ form a straight falling line.

**Step 4: take the rate again.** Velocity drops by 2 m/s every second, so $a = -2$ m/s² at every instant shown.

**Figure 2 (svg_diagram): position, velocity and acceleration lined up on one time axis**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 430" width="100%" role="img">  
<title>Position, velocity and acceleration of the ramp cart (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="60" y1="130" x2="430" y2="130" />  
<line x1="60" y1="240" x2="430" y2="240" />  
<line x1="60" y1="350" x2="430" y2="350" />  
<line x1="60" y1="20" x2="60" y2="400" />  
<line x1="240" y1="30" x2="240" y2="400" stroke-dasharray="4 4" />  
</g>  
<path d="M60,130 Q240,-70 420,130" stroke="`#2563eb`" stroke-width="3" fill="none" />  
<line x1="60" y1="180" x2="420" y2="300" stroke="`#d97706`" stroke-width="3" />  
<line x1="60" y1="390" x2="420" y2="390" stroke="`#dc2626`" stroke-width="3" />  
<circle cx="240" cy="30" r="4" fill="`#2563eb`" />  
<circle cx="240" cy="240" r="4" fill="`#d97706`" />  
<circle cx="240" cy="390" r="4" fill="`#dc2626`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="320" y="20">position x (m)</text>  
<text x="300" y="185">velocity v (m/s)</text>  
<text x="290" y="340">acceleration a (m/s²)</text>  
<text x="42" y="34">4</text>  
<text x="42" y="134">0</text>  
<text x="36" y="184">+4</text>  
<text x="42" y="244">0</text>  
<text x="36" y="304">−4</text>  
<text x="42" y="354">0</text>  
<text x="36" y="394">−2</text>  
<text x="248" y="48">top: flat slope</text>  
<text x="248" y="232">v = 0</text>  
<text x="248" y="380">a = −2, not zero</text>  
<text x="56" y="418">0</text>  
<text x="146" y="418">1</text>  
<text x="236" y="418">2</text>  
<text x="326" y="418">3</text>  
<text x="416" y="418">4 s</text>  
</g>  
</svg>

**Sketching rule:** the *height* of the rate graph equals the *slope* of the original graph.

| Original curve | Rate graph |
| --- | --- |
| Rising | Above zero |
| Falling | Below zero |
| Flat | At zero |
| Steeper | Farther from zero |
| Straight segment | Level line |

#### Faded Example: you fill the gaps

A different cart has $x = 10 + 3t^2$ (metres, seconds). Find its velocity at $t = 2$ s.

> [!question] Fill in the blanks
>
> 1. Given: $x(2) = 10 + 3(4) = 22$ m.
> 2. $x(2.1) =$ ____, so the average velocity from 2 to 2.1 s is ____.
> 3. $x(2.01) =$ ____, so the average velocity from 2 to 2.01 s is ____.
> 4. Algebra: $x(2+h) - x(2) =$ ____, so $\Delta x / h =$ ____.
> 5. Therefore $v(2) =$ ____. Did the "10" matter?

> [!check]- Answer & Why  
> 2. $x(2.1) = 23.23$ m, average $= 1.23/0.1 = 12.3$ m/s.  
> 3. $x(2.01) = 22.1203$ m, average $= 0.1203/0.01 = 12.03$ m/s.  
> 4. $x(2+h) = 10 + 3(4 + 4h + h^2) = 22 + 12h + 3h^2$. Subtracting 22 gives $12h + 3h^2$, so $\Delta x / h = 12 + 3h$.  
> 5. $v(2) = 12$ m/s. The 10 did not matter: it appears in both positions and cancels when you subtract. It only says where the cart started.

---

### First-Principles Mechanism & Misconceptions

#### Why the averages settle

Zoom in on a smooth curve and it looks more and more like a straight line. A straight line has the same slope over every interval. So once you are zoomed in far enough, all short intervals around the point give nearly the same ratio. That shared value is the derivative.

This also tells you when the method fails: when zooming in **never** produces a single straight line.

#### Misconception 1: "A large value means a large rate of change"

> [!question] Predict  
> Cart A sits motionless at $x = 500$ m. Cart B is at $x = 0.2$ m, and 0.1 s ago it was at $0$ m. Which has the larger velocity?

> [!check]- Answer & Why  
> **Refute:** A has $\Delta x = 0$, so $v = 0$. B has $v = 0.2/0.1 = 2$ m/s. The far larger position goes with the smaller rate.
>
> **Repair:** The value answers "how much right now?" The rate answers "how much does it *change* per unit time?" To find a rate you need at least two nearby values. Moving the zero mark changes every position but no velocity.

#### Misconception 2: "Zero velocity means zero acceleration"

> [!question] Predict  
> For the ramp cart, find $v$ at 1.9 s, 2.0 s and 2.1 s using $v = 4 - 2t$ (the straight line from Worked Example 2). What is the acceleration across this window?

> [!check]- Answer & Why  
> **Refute:** $v = +0.2,\ 0,\ -0.2$ m/s. So $a = (-0.2 - 0.2)/0.2 = -2$ m/s².
>
> **Repair:** Zero velocity is one value on the $v$ graph. Acceleration is that graph's *slope*, and a line can cross zero while sloping steeply. If $v$ and $a$ were both zero and stayed so, the cart would remain parked at the top.

**A sign trap:** negative acceleration does not always mean "slowing down". After 2 s the ramp cart has negative $v$ and negative $a$, and it is **speeding up** downhill. Matching signs mean speed increases; opposite signs mean speed decreases.

#### Boundary conditions: where no derivative exists

**A jump.** Picture an idealized switch. Voltage (the electrical "push", in volts, V, covered in a later unit) is 0 V before $t = 0$ and 5 V from $t = 0$ onward. Look just before the switching instant:

$$
\frac{5\ \text{V} - 0\ \text{V}}{h}
$$

With $h$ = 1 ms this is $5 \times 10^3$ V/s. With $h$ = 1 µs it is $5 \times 10^6$ V/s. It grows without limit, so there is no derivative at the jump.

**A sharp corner.** A ball moves toward a wall at 3 m/s and, in an idealized instant bounce, leaves at 3 m/s. Taking "away from the wall" as positive, the slope is $-3$ m/s just before and $+3$ m/s just after. The two sides disagree, so there is no velocity at the bounce instant, however far you zoom.

**The idealization matters.** A real switch takes some time to rise. If it takes 1 ns ($10^{-9}$ s) and rises evenly, the rate is huge but finite: $5 \times 10^9$ V/s.

**Real data has a limit too.** If each position reading can be off by 1 mm and the readings are 1 ms apart, the velocity estimate can be off by $2\ \text{mm} / 1\ \text{ms} = 2$ m/s. With measurements, an interval that is too short magnifies noise. An interval that is too long blurs real changes.

---

### Contrasting Cases

| Case | Position rule or behaviour | Velocity | Acceleration | What to notice |
| --- | --- | --- | --- | --- |
| Steady motion | $x = 5 + 3t$ | $3$ m/s always | $0$ | Moving, but velocity is not changing |
| Parked far away | $x = 500$ m | $0$ | $0$ | Large value, zero rate |
| Top of the ramp | $x = 4t - t^2$ at $t = 2$ s | $0$ | $-2$ m/s² | Zero velocity, velocity still changing |
| **Non-example:** ideal bounce | slope flips from $-3$ to $+3$ m/s | none at the corner | none at the corner | No single tangent line |

**Average versus instantaneous:** over 0 to 4 s the ramp cart starts and ends at $x = 0$, so its *average* velocity is $0$. It was still moving for almost the whole trip. An average over a long interval can hide everything that happened inside it.

---

### Exit Check (Unassisted Production)

Work on paper before opening any answer.

> [!question] 1. Mechanism recall  
> Explain to a friend how a velocity can exist "at one instant" without dividing zero by zero. Say what has to be true of the graph.

> [!check]- Answer & Why  
> Compute average velocities over shorter and shorter **non-zero** intervals around the instant. If they settle toward one number from both sides, that limit is the velocity. This works when the graph looks like a single straight line under enough zoom. The slope of that line is the answer. At a jump or corner the averages do not settle on one value.

> [!question] 2. Discrimination  
> True or false? Give a counterexample for each false one.
>
> - (a) If $x$ is negative, $v$ is negative.
> - (b) If $v$ is negative, the object is slowing down.
> - (c) If $a = 0$, the object is at rest.

> [!check]- Answer & Why  
> All three are **false**.
>
> - (a) An object at $x = -10$ m heading toward $x = 0$ has positive $v$. Position and its rate are separate facts.
> - (b) The ramp cart after 2 s has negative $v$ and is speeding up. The sign of $v$ gives direction only.
> - (c) Steady motion $x = 5 + 3t$ has $a = 0$ while moving. Zero acceleration means velocity is constant, and that constant need not be zero.

> [!question] 3. Sketch the derivative graph  
> A cart moves in straight-line pieces on its $x$-$t$ graph: from $(0\text{ s}, 0\text{ m})$ to $(2\text{ s}, 6\text{ m})$, stays at 6 m until 4 s, then goes to $(5\text{ s}, 0\text{ m})$. Sketch $v$ against $t$. Are there instants with no velocity?

> [!check]- Answer & Why  
> Three level segments: $v = +3$ m/s (0 to 2 s), $0$ (2 to 4 s), $-6$ m/s (4 to 5 s). Each straight piece has one constant slope.
>
> At 2 s and 4 s the $x$ graph has corners, so $v$ is undefined there. Your $v$ graph should show gaps or open circles, not vertical connecting lines that pretend to be values.

> [!question] 4. Novel transfer  
> Electric **charge** is a property of matter, measured in coulombs (C). A metal plate collects charge $Q$:
>
| $t$ (ms) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $Q$ (µC) | 0 | 8 | 12 | 14 | 15 |
>
> Estimate the rate $dQ/dt$ at 1, 2 and 3 ms, in C/s. Describe the rate graph. Is the rate largest where $Q$ is largest?

> [!check]- Answer & Why  
> Use centred intervals:
>
> - 1 ms: $(12-0)/2 = 6$ µC/ms
> - 2 ms: $(14-8)/2 = 3$ µC/ms
> - 3 ms: $(15-12)/2 = 1.5$ µC/ms
>
> Since µC/ms $= 10^{-6}\text{ C} / 10^{-3}\text{ s} = 10^{-3}$ C/s, the rates are $6\times10^{-3}$, $3\times10^{-3}$ and $1.5\times10^{-3}$ C/s.
>
> The rate graph stays **positive** (charge keeps rising) but **falls toward zero** (the curve flattens). The rate is *smallest* among these where $Q$ is largest. These are estimates, because we only have samples.

> [!question] 5. Spiral link: units and scaling (ch00.it01)  
> For the first cart, $x = (2\ \text{m/s}^2)\,t^2$ and $v = (4\ \text{m/s}^2)\,t$.
>
> - (a) Check the units of both.
> - (b) If $t$ doubles from 1 s to 2 s, by what factor does each of $x$, $v$ and $a$ change?

> [!check]- Answer & Why  
> (a) $(\text{m/s}^2)(\text{s}^2) = \text{m}$ for position, and $(\text{m/s}^2)(\text{s}) = \text{m/s}$ for velocity. Both are correct.
>
> (b) $x$ goes from 2 to 8 m (**×4**, square scaling). $v$ goes from 4 to 8 m/s (**×2**, linear scaling). $a$ stays 4 m/s² (**×1**, constant). A quantity and its rate can scale differently with time.

---

### Retention Anchors

**Primitives**

- Average rate $= \Delta(\text{quantity}) / \Delta t$, which is the slope of a secant line.
- Derivative $=$ limit of the average rate, which is the slope of the tangent line.
- $v = dx/dt$ and $a = dv/dt$.
- The units of a rate are the units of the top divided by the units of the bottom.

**Causal edges**

- Smooth curve → looks straight when zoomed in → short-interval ratios agree → derivative exists.
- Starting value appears in both readings → cancels on subtraction → does not affect the rate.
- Jump or corner → ratios do not settle on one value → no derivative.

**Refuted**

- ✗ "Big value, big rate." ✓ A rate depends on *change*.
- ✗ "$v = 0$, so $a = 0$." ✓ Velocity can be passing through zero.
- ✗ "Negative $a$ means slowing down." ✓ Compare the signs of $v$ and $a$.

**Next:** force, acceleration and circular motion, where you ask what *causes* velocity to change.
