## Riemann sums and the definite integral as a limit

### Advance Organizer

**Where we are.** Last unit you estimated distance by slicing time into pieces, treating the speed as constant on each piece, and adding up *rate × time*. That worked, but it left a question open: how do you get from an estimate to an exact answer?

**Prerequisites (one-line refreshers).**

- *Accumulation from rates (ch05.it01):* the area under a rate graph is the accumulated quantity, and a slice of width $\Delta x$ at height $f$ contributes $f\cdot\Delta x$.
- *Summation notation (ch00.it11):* $\sum_{i=1}^{n} a_i$ means "add $a_1+a_2+\dots+a_n$", and $\sum_{i=1}^{n} i^2=\frac{n(n+1)(2n+1)}{6}$.
- *Limits at infinity (ch01.it04):* as $n\to\infty$, $\frac1n\to 0$, and limit laws let you take limits term by term when each piece settles.

**Problem solved.** You will turn "estimate the area under a curve with rectangles" into an exact value, using the same move you used for derivatives: a sequence of better and better approximations whose *limit* is the answer.

**Scope default (stated, not asked).** For this unit, $f$ is continuous and $f(x)\ge 0$ on $[a,b]$, so "area under the curve" is unambiguous. Other cases come in the next unit.

> [!question] Entry Prediction  
> Take $f(x)=x^2$ on $[0,1]$. Cut $[0,1]$ into 4 equal slices and build one rectangle per slice, with the height set by the **right** edge of the slice.  
> (a) Will the total rectangle area be larger than, smaller than, or equal to the true area under the curve?  
> (b) If you use 4000 slices instead of 4, will the rectangle total ever *exactly* equal the true area?  
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> (a) **Larger.** $x^2$ is increasing, so on each slice the right edge is the tallest point. Each rectangle's top corner sits on the curve and the rest of its top edge lies above it, so every rectangle overshoots. (b) We will show the total gets closer and closer but never lands exactly on the true area at any finite number of slices. Exactness only appears in the limit.

### Concrete-to-Abstract Model

#### Step 1: One grounded case, by hand

Slice $[0,1]$ into $n=4$ pieces. Each slice has width $\Delta x=\frac{1-0}{4}=\frac14$. The right edges are $x=\frac14,\frac24,\frac34,\frac44$. Heights are $f(x)=x^2$ at those edges.

| Slice $i$ | Right edge $x_i$ | Height $x_i^2$ | Rectangle area (height × $\frac14$) |
| --- | --- | --- | --- |
| 1 | $\frac14$ | $\frac1{16}$ | $\frac1{64}$ |
| 2 | $\frac24$ | $\frac4{16}$ | $\frac4{64}$ |
| 3 | $\frac34$ | $\frac9{16}$ | $\frac9{64}$ |
| 4 | $\frac44$ | $\frac{16}{16}$ | $\frac{16}{64}$ |

Total: $\frac{1+4+9+16}{64}=\frac{30}{64}=0.46875$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 270" width="100%" role="img">  
 <title>Right-endpoint rectangles for x squared on [0,1] with n = 4 (svg_diagram)</title>  
 <line x1="40" y1="220" x2="350" y2="220" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="220" x2="40" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <rect x="40" y="208.75" width="75" height="11.25" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
 <rect x="115" y="175" width="75" height="45" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
 <rect x="190" y="118.75" width="75" height="101.25" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
 <rect x="265" y="40" width="75" height="180" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
 <polyline points="40,220 77.5,217.19 115,208.75 152.5,194.69 190,175 227.5,149.69 265,118.75 302.5,82.19 340,40" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <circle cx="115" cy="208.75" r="3.5" fill="currentColor" />  
 <circle cx="190" cy="175" r="3.5" fill="currentColor" />  
 <circle cx="265" cy="118.75" r="3.5" fill="currentColor" />  
 <circle cx="340" cy="40" r="3.5" fill="currentColor" />  
 <text x="40" y="240" font-size="12" fill="currentColor" text-anchor="middle">0</text>  
 <text x="115" y="240" font-size="12" fill="currentColor" text-anchor="middle">1/4</text>  
 <text x="190" y="240" font-size="12" fill="currentColor" text-anchor="middle">2/4</text>  
 <text x="265" y="240" font-size="12" fill="currentColor" text-anchor="middle">3/4</text>  
 <text x="340" y="240" font-size="12" fill="currentColor" text-anchor="middle">1</text>  
 <text x="200" y="262" font-size="12" fill="currentColor" text-anchor="middle">Dots = where each height is read (right edge). Tops overshoot the curve.</text>  
 <text x="140" y="80" font-size="13" fill="currentColor">y = x²</text>  
</svg>

#### Step 2: Name the pattern

The recipe you just ran has a name.

- **Riemann sum** (say "REE-mahn"): add up rectangle areas, one per slice. For $n$ equal slices on $[a,b]$:

$$
\Delta x=\frac{b-a}{n},\qquad x_i=a+i\,\Delta x,\qquad R_n=\sum_{i=1}^{n} f(x_i)\,\Delta x .
$$

Here $x_i$ is the right edge of slice $i$ (so this is a *right-endpoint* sum). A left-endpoint sum uses $x_{i-1}$ instead.

- **Definite integral:** the number that these sums settle toward as $n\to\infty$, written $\int_a^b f(x)\,dx$. The symbol $\int$ is a stretched "S" for "sum", and $dx$ is the slice width $\Delta x$ after it has been shrunk toward zero.

$$
\int_a^b f(x)\,dx=\lim_{n\to\infty}\sum_{i=1}^{n} f(x_i)\,\Delta x .
$$

```mermaid
flowchart LR
  A["Slice [a,b] into n pieces<br/>Δx = (b−a)/n"] --> B["Read a height per slice<br/>f(x_i)"]
  B --> C["Add rectangles<br/>R_n = Σ f(x_i)Δx"]
  C --> D["Simplify R_n to a formula in n<br/>(sum formulas)"]
  D --> E["Take n → ∞<br/>limit laws"]
  E --> F["Definite integral"]
```

#### Step 3: The invariant

**Invariant.** Each $R_n$ is an *approximation* (a finite sum of rectangles). The integral is the *limit* of the sequence $R_4, R_{10}, R_{100},\dots$, a different object, just as the derivative is the limit of secant slopes rather than any one secant. **No finite sum, however large $n$, is the integral.**

**Spiral link.**

|  | Derivative at a point | Definite integral |
| --- | --- | --- |
| Finite object | secant slope $\frac{f(a+h)-f(a)}{h}$ | Riemann sum $R_n$ |
| Knob turned | $h\to0$ | $n\to\infty$ |
| Answer | the limit | the limit |
| Not the answer | any single secant | any single $R_n$ |

**A small bridge to later multivariable work.** Using the dot product you already know, a Riemann sum is a dot product. Let $\mathbf h=(f(x_1),\dots,f(x_n))$ be the vector of heights and $\mathbf w=(\Delta x,\dots,\Delta x)$ the vector of widths. Then $R_n=\mathbf h\cdot\mathbf w$. Averaging a loss over many data points in machine learning has this same "weighted sum of values" shape. Partial derivatives and gradients are introduced later in this chapter, so this unit uses only the dot-product view.

### Worked → Faded Practice + Misconception Repair

#### Worked example: $\int_0^b x^2\,dx$ from the definition

We want the exact area under $y=x^2$ from $0$ to a general $b>0$. Each step has its reason attached.

**Step 1: widths and sample points.** $\Delta x=\frac{b-0}{n}=\frac bn$ and $x_i=0+i\cdot\frac bn=\frac{ib}{n}$. *Reason: equal slices make every width identical, so $\Delta x$ can be pulled out of the sum.*

**Step 2: one term.**

$$
f(x_i)\,\Delta x=\left(\frac{ib}{n}\right)^2\cdot\frac bn=\frac{i^2b^2}{n^2}\cdot\frac bn=\frac{b^3}{n^3}\,i^2 .
$$

*Reason: the only thing that changes from slice to slice is $i^2$. Everything else is constant.*

**Step 3: add all terms and pull out the constant** (linearity of sigma notation):

$$
R_n=\sum_{i=1}^{n}\frac{b^3}{n^3}\,i^2=\frac{b^3}{n^3}\sum_{i=1}^{n}i^2 .
$$

**Step 4: replace the sum by its closed form** $\sum_{i=1}^{n} i^2=\frac{n(n+1)(2n+1)}{6}$:

$$
R_n=\frac{b^3}{n^3}\cdot\frac{n(n+1)(2n+1)}{6}=\frac{b^3(n+1)(2n+1)}{6\,n^2}.
$$

*Reason: one $n$ cancels from $n^3$ (a common factor, not a common term). This turns "add $n$ things" into one formula in $n$.*

**Step 5: prepare the limit.** Split the denominator $n^2=n\cdot n$:

$$
R_n=\frac{b^3}{6}\cdot\frac{n+1}{n}\cdot\frac{2n+1}{n}=\frac{b^3}{6}\left(1+\frac1n\right)\left(2+\frac1n\right).
$$

**Step 6: take $n\to\infty$.** Since $\frac1n\to0$, the product law gives $\left(1+\frac1n\right)\to1$ and $\left(2+\frac1n\right)\to2$:

$$
\int_0^b x^2\,dx=\lim_{n\to\infty}R_n=\frac{b^3}{6}\cdot1\cdot2=\frac{b^3}{3}.
$$

**Sanity check.** At $b=1$ this gives $\frac13\approx0.3333$. Our $n=4$ sum was $0.46875$, an overshoot, as predicted. With $b=1$ the formula gives $R_n=\frac{(n+1)(2n+1)}{6n^2}$:

| $n$ | $R_n$ (right) | $L_n$ (left) |
| --- | --- | --- |
| 4 | 0.46875 | 0.21875 |
| 10 | 0.385 | 0.285 |
| 100 | 0.33835 | 0.32835 |
| 1000 | 0.3338335 | 0.3328335 |

The right sums fall toward $\frac13$ from above and the left sums rise toward $\frac13$ from below.

#### Faded step (you do the left-endpoint version)

> [!question] Faded Practice  
> Now use **left** endpoints for $x^2$ on $[0,b]$: $x_i=\frac{(i-1)b}{n}$ for $i=1,\dots,n$.  
> (a) Write one term $f(x_i)\Delta x$ using $k=i-1$, so $k$ runs from $0$ to $n-1$.  
> (b) The needed sum is $\sum_{k=0}^{n-1}k^2$. Get a closed form by taking the sum-of-squares formula and replacing $n$ by $n-1$ (the $k=0$ term adds nothing).  
> (c) Simplify $L_n$ and take $n\to\infty$. Do you get the same limit as the right-endpoint sum?

> [!check]- Answer & Why  
> (a) $f(x_i)\Delta x=\left(\frac{kb}{n}\right)^2\frac bn=\frac{b^3}{n^3}k^2$.  
> (b) $\sum_{k=0}^{n-1}k^2=\frac{(n-1)n(2n-1)}{6}$. The sum-of-squares formula ran up to $n$, and our sum stops one step earlier, at $n-1$.  
> (c) $L_n=\frac{b^3}{n^3}\cdot\frac{(n-1)n(2n-1)}{6}=\frac{b^3}{6}\left(1-\frac1n\right)\left(2-\frac1n\right)\to\frac{b^3}{6}\cdot1\cdot2=\frac{b^3}{3}$.  
> **Same limit.** The sums differ at every finite $n$ (compare the table), but they are squeezed toward one number.

#### Misconception repair

**Misconception 1: "Left and right endpoint sums converge to different values."**  
For $x^2$ on $[0,b]$, the right sum minus the left sum is

$$
R_n-L_n=\frac{b^3}{6}\left[\left(1+\tfrac1n\right)\left(2+\tfrac1n\right)-\left(1-\tfrac1n\right)\left(2-\tfrac1n\right)\right]=\frac{b^3}{6}\cdot\frac{6}{n}=\frac{b^3}{n}.
$$

*Cause of the gap:* the two sums differ only by one rectangle's worth of height difference, $(f(b)-f(0))\Delta x=b^2\cdot\frac bn$. This gap goes to $0$, so both sums close in on the same number. For any continuous $f$ on $[a,b]$, the limit exists and does not depend on which point of each slice you sample (stated here as a standard fact; we verified it by hand only for $x^2$).

**Misconception 2: "A very large finite $n$ gives the exact integral."**  
For $b=1$, expand $R_n=\frac{2n^2+3n+1}{6n^2}=\frac13+\frac1{2n}+\frac1{6n^2}$. The two extra terms are positive for every positive integer $n$, so $R_n>\frac13$ always, even at $n=10^{9}$. Likewise $L_n=\frac13-\frac1{2n}+\frac1{6n^2}$. Setting $L_n=\frac13$ would need $1-3n=0$, i.e. $n=\frac13$, which is not a whole number of slices. **The integral is what the sums approach, and no finite $n$ reaches it.** A large $n$ gives a very good *approximation*, and the limit gives the exact value.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words: (a) why does the right-endpoint sum for $x^2$ overshoot while the left-endpoint sum undershoots? (b) Why does taking $n\to\infty$ make both land on the same value? (c) A classmate says "$n=10^{9}$ slices, so the integral is $R_{10^9}$." What is wrong with the claim?

> [!check]- Answer & Why  
> (a) $x^2$ is increasing, so on each slice the right edge is its tallest point (rectangle pokes above the curve) and the left edge is its lowest (rectangle sits under the curve). (b) The gap $R_n-L_n=\frac{b^3}{n}$ shrinks to $0$, and the true area is trapped between the two sums at every $n$, so both are squeezed toward it. (c) $R_{10^9}=\frac{b^3}{3}+\frac{b^3}{2\cdot10^9}+\dots$ is still slightly larger than $\frac{b^3}{3}$. It is an excellent approximation, but the integral is defined as the limit, which no finite $n$ attains.

> [!question] Exit Check 2: Novel application (unaided)  
> Let $f(x)=2x+1$ on $[0,3]$.  
> (a) Write $\Delta x$ and $x_i$ for the right-endpoint sum.  
> (b) Write one term, then sum it using $\sum_{i=1}^{n}i=\frac{n(n+1)}{2}$ and $\sum_{i=1}^{n}1=n$.  
> (c) Take $n\to\infty$ to get $\int_0^3(2x+1)\,dx$.  
> (d) Check your result against the area of the trapezoid-shaped region under the line (use the rectangle-plus-triangle areas you know).

> [!check]- Answer & Why  
> (a) $\Delta x=\frac3n$, $x_i=\frac{3i}{n}$.  
> (b) One term: $\left(\frac{6i}{n}+1\right)\frac3n=\frac{18i}{n^2}+\frac3n$. Sum: $\frac{18}{n^2}\cdot\frac{n(n+1)}{2}+\frac3n\cdot n=\frac{9(n+1)}{n}+3=9\left(1+\frac1n\right)+3$.  
> (c) As $n\to\infty$, $\frac1n\to0$, so the limit is $9+3=12$.  
> (d) The region under the line from $x=0$ to $x=3$ is a $3\times1$ rectangle (area $3$) plus a triangle with base $3$ and height $6$ (area $\frac12\cdot3\cdot6=9$), total $12$. ✓ The limit of the sums matches the geometric area, which confirms the method on a case where you can check the answer independently.

### Retention Anchors

**Core primitives.**

- $\Delta x=\frac{b-a}{n}$, $x_i=a+i\Delta x$ (right edge of slice $i$).
- Riemann sum $R_n=\sum_{i=1}^{n}f(x_i)\Delta x$ is a sum of rectangle areas, or equivalently a dot product of heights and widths.
- $\int_a^b f(x)\,dx=\lim_{n\to\infty}R_n$.
- Computation recipe: term → pull out constants → closed-form sum → simplify to a formula in $n$ → limit laws.
- $\int_0^b x^2\,dx=\frac{b^3}{3}$.

**Causal edges.**

- Equal slices make $\Delta x$ constant, so it factors out of the sum.
- A closed-form sum turns "$n$ additions" into one formula, which is what makes a limit computable.
- The left-right gap is one rectangle's height difference times $\Delta x$, so it shrinks to $0$ and traps the limit.
- Derivative and integral share one move: approximate with a finite object, then take a limit.

**Boundary conditions.**

- The limit exists, and is independent of the sample points, for continuous $f$ on $[a,b]$. Here we also restricted to $f\ge0$ so the result reads as area.
- No finite $n$ gives the integral. $R_n$ is only the $n$-th approximation.
- Left and right sums agree *in the limit*, never at finite $n$ (unless $f$ is constant).
- Coming next (ch05.it03): what the integral means when $f$ dips below the axis, and the rules for combining integrals.
