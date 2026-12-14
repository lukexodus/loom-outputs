## Accumulation: Integrals as Sums of Slivers

**Refresher (ch00.it04):** an average rate is change divided by elapsed time, and an instantaneous rate is what that ratio approaches as the time interval shrinks.

### Advance Organizer

In the rates unit you **divided** a small change by a small time to get a rate. Here you know the rate and want an amount, so you **multiply** each rate by a small time and **add** the pieces.

| You know | You want | Operation on each small interval |
| --- | --- | --- |
| Amounts at different times | How fast (rate) | Divide: change ÷ time |
| Rate at different times | How much (amount) | Multiply: rate × time, then add |

Electromagnetism needs this constantly: the charge delivered by a changing current, or the total charge spread unevenly along a wire.

> [!question] Entry Prediction  
> A tap is opened gradually. Its **flow rate** (litres of water per second, L/s) rises steadily from 0 to 0.4 L/s over 4 s. How much water lands in the bucket: **1.6 L**, **0.8 L**, or **0.4 L**? Commit to one, with a reason.

> [!check]- Answer & Why  
> **0.8 L.** The figure 1.6 L assumes the tap ran at its final flow for all 4 s. The flow averaged over this steady rise is halfway between 0 and 0.4, which is 0.2 L/s, and 0.2 L/s × 4 s = 0.8 L. The "halfway" shortcut works because the graph is a straight line. You will now build a method that also works when it is not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: readings from a tap

A meter reads the flow every 2 s. There is no formula, only numbers.

| Time $t$ (s) | 0 | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- | --- |
| Flow $r$ (L/s) | 0.10 | 0.30 | 0.40 | 0.40 | 0.20 |

**Worked Example 1: how much water arrived from 0 to 8 s?**

1. **Cut** the 8 s into four slices of 2 s each. *Why:* the flow changes less during a short slice than during the whole run.
2. **Pretend** the flow stays at its starting value within each slice. *Why:* a constant rate is easy to handle. This is the approximation.
3. **Multiply** flow by duration. *Why:* average rate = volume added ÷ time, so volume added = average rate × time.
4. **Add** the pieces. *Why:* the slices cover the whole run without overlapping, so no water is missed or counted twice.

| Slice (s) | Flow at start (L/s) | × duration (s) | Piece (L) |
| --- | --- | --- | --- |
| 0 to 2 | 0.10 | 2 | 0.20 |
| 2 to 4 | 0.30 | 2 | 0.60 |
| 4 to 6 | 0.40 | 2 | 0.80 |
| 6 to 8 | 0.40 | 2 | 0.80 |
| **Total** |  |  | **2.40** |

Using the flow at the **end** of each slice gives $2(0.30+0.40+0.40+0.20) = 2.60$ L. Both are estimates. Because this flow rises and then falls, the true value is not guaranteed to lie between them.

#### Representational: rectangles under a graph

Return to the steadily opening tap, $r(t) = 0.1t$, where $r(t)$ means "the flow at time $t$". Each slice becomes a rectangle: width = duration, height = flow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" style="max-width:440px;width:100%">  
<title>Left-end rectangles under a rising tap flow (svg_diagram)</title>  
<text x="220" y="18" text-anchor="middle" font-size="14" fill="currentColor">4 slivers using left-end heights (svg_diagram)</text>  
<rect x="140" y="180" width="80" height="40" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="220" y="140" width="80" height="80" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="300" y="100" width="80" height="120" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<line x1="60" y1="220" x2="405" y2="220" stroke="currentColor" />  
<line x1="60" y1="220" x2="60" y2="42" stroke="currentColor" />  
<line x1="60" y1="220" x2="380" y2="60" stroke="currentColor" stroke-width="2.5" />  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="100" y="215">0 L</text><text x="180" y="212">0.1 L</text><text x="260" y="192">0.2 L</text><text x="340" y="172">0.3 L</text>  
<text x="60" y="236">0</text><text x="140" y="236">1</text><text x="220" y="236">2</text><text x="300" y="236">3</text><text x="380" y="236">4</text>  
<text x="42" y="144">0.2</text><text x="42" y="64">0.4</text><text x="60" y="34">r (L/s)</text>  
<text x="220" y="258">time t (s)</text>  
<text x="180" y="70">gaps under the line = missed water</text>  
</g>  
</svg>

The rectangles hold $0 + 0.1 + 0.2 + 0.3 = 0.6$ L. Four small triangles are missed, each $\tfrac12 \times 1\text{ s} \times 0.1\text{ L/s} = 0.05$ L. Together they are 0.2 L, and $0.6 + 0.2 = 0.8$ L.

Now make the slices thinner:

| Number of slices $n$ | Slice width (s) | Left-end sum (L) | Right-end sum (L) |
| --- | --- | --- | --- |
| 2 | 2 | 0.4 | 1.2 |
| 4 | 1 | 0.6 | 1.0 |
| 8 | 0.5 | 0.7 | 0.9 |
| 100 | 0.04 | 0.792 | 0.808 |
| 1000 | 0.004 | 0.7992 | 0.8008 |

Both columns close in on **0.8 L**, the area of the triangle under the line.

#### Abstract: the invariant rule

Take a time interval from $t=a$ to $t=b$ (with $a<b$) and cut it into $n$ equal slices, each of width

$$
\Delta t = \frac{b-a}{n}
$$

Pick one time $t_i$ inside slice number $i$ (its start, middle or end). A **Riemann sum** is the total of all the rate × width pieces:

$$
\sum_{i=1}^{n} r(t_i)\,\Delta t \;=\; r(t_1)\Delta t + r(t_2)\Delta t + \dots + r(t_n)\Delta t
$$

The symbol $\sum$ means "add these up, for $i$ from 1 to $n$".

The **definite integral** is the single number these sums approach as the number of slices grows without bound ($n \to \infty$), so that $\Delta t$ shrinks toward zero:

$$
\int_a^b r(t)\,dt = \lim_{n\to\infty}\sum_{i=1}^{n} r(t_i)\,\Delta t
$$

| Symbol | Read it as |
| --- | --- |
| $\int$ | a stretched "S", for sum |
| $a$, $b$ | where adding starts and stops (the **limits of integration**) |
| $r(t)$ | height of a sliver |
| $dt$ | width of an ever-thinner sliver |
| $\lim$ | the value the sums settle toward |

"Limits of integration" means the two ends $a$ and $b$. "The limit" means the settling process. The integral's unit is the unit of $r$ times the unit of $t$: here (L/s) × s = L.

> [!question] Faded Example  
> A tap is being closed: $r(t) = 0.6 - 0.1t$ in L/s, from 0 to 4 s. Use 4 slices.
>
> - Step 1 (done): $\Delta t = 1$ s.
> - Step 2 (done): left-end times are 0, 1, 2, 3 s.
> - Step 3 (you): find the four flows and the left-end sum.
> - Step 4 (you): find the right-end sum.
> - Step 5 (you): find $\int_0^4 r(t)\,dt$ from the graph's shape, and explain which sum is too big.

> [!check]- Answer & Why  
> Left-end flows are 0.6, 0.5, 0.4, 0.3, so the sum is **1.8 L**. Right-end flows are 0.5, 0.4, 0.3, 0.2, so the sum is **1.4 L**.
>
> The region under the line is a trapezoid (a shape with two parallel sides): $\frac{0.6+0.2}{2}\times 4 = $ **1.6 L**.
>
> The left-end sum is too big because the flow is falling, so each slice's starting value is its largest. For a rising flow the opposite happens.

### First-Principles Mechanism & Misconceptions

#### Why thinner slices help

The only error comes from treating $r$ as constant inside a slice when it is not. In a thinner slice, a smoothly varying $r$ has less time to change, so each rectangle fits better. There are more slices, but the total error still shrinks.

You can see this exactly when $r$ only rises or only falls. The true value is trapped between the left and right sums, and their difference is

$$
\big|\,r(b)-r(a)\,\big|\,\Delta t
$$

The vertical bars mean "size, ignoring sign". Halve $\Delta t$ and this gap halves.

```mermaid
flowchart TD
    A["Rate r changes during the interval a to b"] --> B["Cut into n slices of width Δt"]
    B --> C["Within a thin slice, r changes little"]
    C --> D["Piece = r × Δt, with the sign of r"]
    D --> E["Add all pieces: Riemann sum"]
    E --> F{"Do sums settle on one number as Δt shrinks?"}
    F -->|Yes| G["That number is the definite integral"]
    F -->|No| H["These sums give no integral value"]
```

**Boundary conditions**

- A finite sum is **approximate in general**. Some special cases are exact, such as a constant rate.
- The sums are guaranteed to settle if the graph is unbroken on $a$ to $b$, or has only a finite number of jumps and never runs off to infinity.
- With measured data, you cannot shrink $\Delta t$ below the spacing of your readings. A brief spurt between two readings is invisible to the sum.

#### Misconception 1: "An integral is just a symbol rule"

> [!question] Predict  
> The meter in Worked Example 1 gave five numbers and no formula. Is there any meaning to "the integral of the flow from 0 to 8 s"?

> [!check]- Refute and Repair  
> **Yes.** The tap had some flow at every instant, and a definite amount of water arrived. The integral is that accumulated number. Your five readings **estimate** it (2.4 L or 2.6 L), and more frequent readings would estimate it better.
>
> **Repair:** an integral is defined by sums. A symbol rule, when one exists, is only a shortcut to the same number.

#### Signed area: when the slivers are negative

Let positive flow mean water entering the bucket and negative flow mean water being pumped out. The bucket already holds enough water that it never runs dry.

> [!question] Predict  
> Water flows in at +0.3 L/s for 4 s, then is pumped out, $r = -0.2$ L/s, for the next 6 s. What is $\int_0^{10} r\,dt$?

> [!check]- Refute and Repair  
> If you said 2.4 L, you counted the area below the axis as positive.
>
| Part | $r \times$ duration | Signed piece |
| --- | --- | --- |
| 0 to 4 s | $(+0.3)\times 4$ | $+1.2$ L |
| 4 to 10 s | $(-0.2)\times 6$ | $-1.2$ L |
| **Integral** |  | **0 L** |
>
> **Why:** widths are positive (we move forward in time), so each piece takes the sign of its height. A negative number times a positive number is negative.
>
> **Repair:** the integral is **signed area**: above the axis adds, below subtracts. The 2.4 L is a different, also useful, question: the total water moved in either direction, $\int_0^{10}|r|\,dt$.

A zero integral does not mean nothing happened. It also says nothing about how much water was in the bucket beforehand.

### Contrasting Cases

#### Four valid cases

| Flow from 0 to 4 s | Graph | How to evaluate | Result |
| --- | --- | --- | --- |
| $r = 0.3$ | flat | one rectangle, exact | 1.2 L |
| $r = 0.1t$ | rising line | triangle area | 0.8 L |
| $r = 0.2 - 0.1t$ | line crossing zero | two triangles, opposite signs | 0 L |
| $r = 0.05t^2$ | curve | shrinking Riemann sums | about 1.07 L |

For the curve, rectangle and triangle formulas do not give the area, but the sums still work. Run this:

```python
def riemann(f, a, b, n, shift):
    dt = (b - a) / n
    total = 0.0
    for i in range(n):              # i counts 0, 1, ..., n-1
        t = a + (i + shift) * dt    # shift: 0 = left end, 1 = right end
        total += f(t) * dt
    return total

def curve(t):
    return 0.05 * t**2              # flow in L/s

for n in [4, 8, 1000]:
    left = riemann(curve, 0, 4, n, 0)
    right = riemann(curve, 0, 4, n, 1)
    print(n, round(left, 4), round(right, 4))
```

Expected output:

```text
4 0.7 1.5
8 0.875 1.275
1000 1.0651 1.0683
```

#### Two non-examples

| Attempt | Why it fails |
| --- | --- |
| Adding readings only: $0.10+0.30+0.40+0.40$ | The result is in L/s, not L. It also grows just because you take more readings. |
| Summing $r = 1/t^2$ from 0 to 1 | The graph shoots up without bound near 0. Right-end sums with 10, 100, 1000 slices give about 15.5, 163.5, 1644. They never settle. |

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking back, write the definite integral of $r$ from $a$ to $b$ as a limit of sums. Then explain why each piece is a product and why thinner slices reduce error.

> [!check]- Answer & Why
>
> $$
> \int_a^b r(t)\,dt=\lim_{n\to\infty}\sum_{i=1}^{n}r(t_i)\,\Delta t,\qquad \Delta t=\frac{b-a}{n}
> $$
>
> Each piece is a product because a nearly constant rate times a duration gives an amount. Thinner slices help because the rate has less time to change within each one, so "constant" is a better description.

> [!question] 2. Discrimination  
> Let $r(t) = 0.2 - 0.1t$ in L/s, from 0 to **6** s. Sketch it. Predict the sign of the integral **before** calculating. Then find both the integral and the total water moved.

> [!check]- Answer & Why  
> The line starts at $+0.2$, crosses zero at 2 s and ends at $-0.4$. The triangle below the axis is both longer and deeper, so the integral is **negative**.
>
> - Above: $\tfrac12\times2\times0.2 = 0.2$ L
> - Below: $\tfrac12\times4\times0.4 = 0.8$ L
> - Integral: $0.2-0.8 = $ **−0.6 L**
> - Total moved: $0.2+0.8 = $ **1.0 L**

> [!question] 3. Novel transfer: slicing along a length  
> **Electric charge** is a property of matter measured in coulombs (C), and it can be positive or negative. A thin rod runs from $x=0$ to $x=0.30$ m. Its **charge per metre** is $\lambda(x)=20x-3$, in nC/m, with $x$ in metres.
>
> - (a) Write the total charge as an integral.
> - (b) Estimate it with 3 slices, using the middle of each slice.
> - (c) Find the charge on each half of the rod. Does a zero total mean every piece is uncharged?

> [!check]- Answer & Why  
> **(a)** $Q=\int_0^{0.30}(20x-3)\,dx$. A short piece of length $\Delta x$ carries about $\lambda\,\Delta x$, and (nC/m) × m = nC.
>
> **(b)** $\Delta x=0.10$ m. The middles are 0.05, 0.15, 0.25 m, where $\lambda=-2, 0, +2$ nC/m. The sum is $(-2+0+2)(0.10)=$ **0 nC**.
>
> **(c)** The line crosses zero at $x=0.15$ m. Each triangle has area $\tfrac12\times0.15\times3=0.225$ nC. The left half carries **−0.225 nC** and the right half **+0.225 nC**.
>
> **No.** Opposite charges cancel in the total while still sitting in different places. The slices now run along position instead of time, but the rule is identical.

> [!question] 4. Spiral link to rates  
> An instantaneous rate and a definite integral both use shrinking intervals. How do they differ in (i) the arithmetic done on an interval and (ii) the number of intervals used?

> [!check]- Answer & Why
>
|  | Instantaneous rate | Definite integral |
| --- | --- | --- |
| Arithmetic | **divide** change by $\Delta t$ | **multiply** rate by $\Delta t$, then add |
| Intervals | **one**, shrinking around an instant | **many**, together covering $a$ to $b$ |
| Answer describes | how fast at one moment | how much over a whole interval |
>
> As a unit check, a rate in L/s comes from dividing litres by seconds, and multiplying by seconds in a sum returns litres.

### Retention Anchors

**Primitives**

- **Riemann sum:** add (height × width) over slices.
- **Definite integral:** the value those sums settle toward, between limits $a$ and $b$.
- **Signed area:** above the axis is positive, below is negative (for $a<b$).

**Causal edges**

- Thinner slice → less change inside it → better rectangle → smaller error (for well-behaved graphs).
- Negative height × positive width → negative contribution.
- Units of integral = units of height × units of width.

**Refuted**

- "An integral is only a symbol rule." It is a limit of sums, meaningful even when you only have data to estimate it.
- "Area is always positive." The integral is net; use $|r|$ when you want the total amount moved.
