## Properties of the integral: signed area, additivity, linearity, bounds

### Advance Organizer

**Where you are.** Chapter 5 is about accumulation. In the last unit you defined the **definite integral** $\int_a^b f(x)\,dx$ as the limit of Riemann sums $\sum f(x_i)\,\Delta x$ as the number of slices $n\to\infty$, where $\Delta x = (b-a)/n$.

**The problem.** Computing every integral from the limit definition is slow. You did it once for $x^2$ and it took the sum-of-squares formula. Before you can compute integrals efficiently, you need rules that let you:

1. Handle graphs that dip below the axis.
2. Cut an interval into pieces.
3. Break a formula into simpler parts.
4. Trap an unknown answer between two safe numbers.

All four rules come straight from the Riemann sum. Each one is a fact about adding up slices.

**Vocabulary used here:**

- **Integrand:** the function inside the integral, here $f(x)$.
- **Interval $[a,b]$:** all numbers from $a$ to $b$, including both ends.
- **$m$ and $M$:** the smallest and largest values of $f$ on the interval.

**Default assumption:** throughout, $f$ and $g$ are continuous on the interval, so every integral below exists.

---

> [!question] Entry Prediction  
> A car's velocity is $v(t) = t - 2$ meters per second for $0 \le t \le 4$ seconds. Negative velocity means moving backward. The quantity $\int_0^4 (t-2)\,dt$ is the car's net change in position. Commit to a guess before reading on:  
> which is the value of $\int_0^4 (t-2)\,dt$: $4$, $0$, $-4$, or $2$?

> [!check]- Answer & Why  
> **0.** The graph of $v$ is a line crossing zero at $t=2$.
>
> - On $[0,2]$ the line is below the axis and forms a triangle with base 2 and height 2. Its area is $\tfrac12\cdot2\cdot2=2$, but the car is moving *backward*, so it contributes $-2$ meters.
> - On $[2,4]$ the line is above the axis and forms an identical triangle. It contributes $+2$ meters.
>
> The car ends where it started, so the net change is $0$. The car still traveled $4$ meters in total, which is why "net" and "total" are different questions.

---

### Concrete-to-Abstract Model

#### Step 1: a grounded case

Take $f(x)=x-2$ on $[0,5]$ and read it as a velocity in m/s over 5 seconds. Here is its graph:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" role="img" aria-label="Graph of f(x) = x - 2 from 0 to 5 with a shaded triangle below the axis labeled -2 and a shaded triangle above the axis labeled +4.5 (svg_diagram)" style="max-width:100%;height:auto;">  
 <title>Signed area of f(x) = x − 2 on [0, 5] (svg_diagram)</title>  
 <line x1="30" y1="150" x2="365" y2="150" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="20" x2="40" y2="255" stroke="currentColor" stroke-width="1.5" />  
 <polygon points="40,150 160,150 40,230" fill="`#d9534f`" fill-opacity="0.35" />  
 <polygon points="160,150 340,150 340,30" fill="`#4a90d9`" fill-opacity="0.35" />  
 <line x1="40" y1="230" x2="340" y2="30" stroke="currentColor" stroke-width="2.5" />  
 <text x="160" y="168" font-size="13" text-anchor="middle" fill="currentColor">2</text>  
 <text x="340" y="168" font-size="13" text-anchor="middle" fill="currentColor">5</text>  
 <text x="30" y="168" font-size="13" text-anchor="middle" fill="currentColor">0</text>  
 <text x="372" y="155" font-size="13" fill="currentColor">x</text>  
 <text x="46" y="16" font-size="13" fill="currentColor">y</text>  
 <text x="58" y="178" font-size="13" fill="currentColor">−2</text>  
 <text x="292" y="135" font-size="13" fill="currentColor">+4.5</text>  
 <text x="105" y="80" font-size="13" fill="currentColor">f(x) = x − 2</text>  
</svg>

- **Below the axis, $0\le x\le2$:** the triangle has area $\tfrac12\cdot2\cdot2=2$.
- **Above the axis, $2\le x\le5$:** the triangle has base 3 and height 3, so its area is $\tfrac12\cdot3\cdot3=4.5$.

#### Step 2: why the sign appears (signed area)

Look at one Riemann slice, $f(x_i)\,\Delta x$. Here $\Delta x=(b-a)/n>0$, so the slice has the *sign of $f(x_i)$*. A slice under the axis is a negative number. When you add them up and take the limit, those negative slices stay negative. So:

$$
\int_0^5 (x-2)\,dx = \underbrace{-2}_{\text{below}} + \underbrace{4.5}_{\text{above}} = 2.5
$$

This is the **signed (net) area**. Regions above the axis count positive and regions below count negative. The **total area** ignores signs, so here it is $2+4.5=6.5$. The integral computes the *net* one.

#### Step 3: swapping the limits

What should $\int_b^a f(x)\,dx$ mean when you go from the bigger number to the smaller one? Build the Riemann sum the same way, walking from $b$ to $a$. Then $\Delta x=(a-b)/n$, which is the negative of $(b-a)/n$. Every slice $f(x_i)\Delta x$ flips sign and nothing else changes.

*Check with $f(x)=x$ on $[0,2]$:* $\int_0^2 x\,dx$ is a triangle of area $\tfrac12\cdot2\cdot2=2$, so $\int_2^0 x\,dx=-2$.

Two consequences follow:

- $\displaystyle\int_b^a f\,dx = -\int_a^b f\,dx$
- $\displaystyle\int_a^a f\,dx = 0$, because the width is $0$, so every slice is $0$.

#### Step 4: the structure, and the invariant

Every property below comes from one object, the Riemann sum.

```mermaid
flowchart TD
  R["Riemann sum: add up slices f(x_i)·Δx"]
  R --> S["Each slice has the sign of f(x_i)·Δx"]
  S --> S2["Signed area; swapping limits flips Δx, so flips the sign"]
  R --> C["The list of slices can be cut at a point c"]
  C --> C2["Additivity over intervals"]
  R --> L["Sums split term by term; constants factor out"]
  L --> L2["Linearity"]
  R --> B["Each slice is trapped between m·Δx and M·Δx"]
  B --> B2["Bounds, then average value"]
```

**Invariant:** the integral is "slice heights times widths, added, then taken to the limit," and every rule is a statement about adding.

---

#### Additivity: cutting an interval

Choose a point $c$ between $a$ and $b$. If you pick $n$ so that $c$ falls on a slice boundary, the slices of $[a,b]$ split into two groups. One group covers $[a,c]$ and the other covers $[c,b]$. So the sum is (sum over $[a,c]$) + (sum over $[c,b]$). Taking the limit of each gives:

$$
\int_a^b f\,dx = \int_a^c f\,dx + \int_c^b f\,dx
$$

*Check:* in the concrete case, cut at $c=2$ to get $-2+4.5=2.5$, as before. Thanks to the sign convention in Step 3, this also works when $c$ lies outside $[a,b]$. For example, $\int_0^5 = \int_0^6 + \int_6^5$.

#### Linearity: breaking up a formula

The Riemann sum of $f+g$ is

$$
\sum \big(f(x_i)+g(x_i)\big)\Delta x=\sum f(x_i)\Delta x+\sum g(x_i)\Delta x,
$$

by splitting a sum, which you proved in the sigma-notation unit. Likewise $\sum c\,f(x_i)\Delta x = c\sum f(x_i)\Delta x$, by pulling a constant out. Apply the sum and constant-multiple limit laws to both:

$$
\int_a^b (f+g)\,dx=\int_a^b f\,dx+\int_a^b g\,dx,\qquad \int_a^b c\,f\,dx=c\int_a^b f\,dx
$$

*Check:* $\int_0^3 (x^2+2x)\,dx$. From the definition, $\int_0^3 x^2\,dx = 3^3/3 = 9$. The integral $\int_0^3 x\,dx$ is a triangle of area $4.5$. So the total is $9 + 2(4.5) = 18$.

**Spiral link (ch02.it02):** this is the integral version of the derivative rules $(f+g)'=f'+g'$ and $(cf)'=c\,f'$. Both come from the limit laws. And just as the derivative of a *product* was not the product of derivatives, the integral of a product is not the product of integrals, as shown below.

#### Bounds and average value

Suppose $m \le f(x) \le M$ for every $x$ in $[a,b]$. Then each slice satisfies $m\,\Delta x \le f(x_i)\,\Delta x \le M\,\Delta x$, because $\Delta x>0$. Adding all $n$ slices, and using the fact that the $n$ widths add up to $n\cdot\Delta x=b-a$:

$$
m(b-a)\;\le\;\sum f(x_i)\Delta x\;\le\;M(b-a)
$$

This holds for every $n$. A limit cannot jump past a number that every term stays on one side of. If it did, the terms would eventually come within the gap, which is a contradiction. So

$$
m(b-a)\;\le\;\int_a^b f\,dx\;\le\;M(b-a).
$$

Divide by the width $b-a$ and you get the **average value**:

$$
f_{\text{avg}}=\frac{1}{b-a}\int_a^b f\,dx,\qquad m\le f_{\text{avg}}\le M.
$$

It is the height of the single rectangle over $[a,b]$ that has the same net area as the graph.

*Check:* for $x^2$ on $[0,3]$, $f_{\text{avg}}=9/3=3$, which lies between $m=0$ and $M=9$. For $v=t-2$ on $[0,5]$, $f_{\text{avg}}=2.5/5=0.5$ m/s. That is the **average velocity**, net displacement divided by elapsed time. This matches the "rise over run" idea of average rate of change.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Compute** $I=\displaystyle\int_{-2}^{2}\Big(3\sqrt{4-x^2}-1\Big)dx$.

**Step 1: split with linearity.** The Riemann sum splits term by term and constants pull out. Treat "$-1$" as $+(-1)\cdot 1$:

$$
I = 3\int_{-2}^{2}\sqrt{4-x^2}\,dx\;-\;\int_{-2}^{2}1\,dx.
$$

**Step 2: identify the shape.** Let $y=\sqrt{4-x^2}$. Squaring gives $y^2=4-x^2$, so $x^2+y^2=4$, a circle of radius $2$. Since a square root is never negative, $y\ge0$, so the graph is the *upper half*. *Check:* at $x=0$, $y=2$, and at $x=\pm2$, $y=0$.

**Step 3: area of the half circle.** The graph is above the axis, so net area equals total area:

$$
\int_{-2}^{2}\sqrt{4-x^2}\,dx=\tfrac12\pi(2)^2=2\pi.
$$

**Step 4: the constant piece.** The function $1$ has a rectangle under it of height $1$ and width $2-(-2)=4$, so $\int_{-2}^{2}1\,dx=4$.

**Step 5: combine.**

$$
I = 3(2\pi) - 4 = 6\pi - 4 \approx 14.85.
$$

**Step 6: sanity check with bounds.** The integrand $3\sqrt{4-x^2}-1$ runs from $3\cdot0-1=-1$ up to $3\cdot2-1=5$. The width is $4$, so $-4\le I\le20$. Since $14.85$ is inside this range, the answer is plausible.

---

#### Faded step

> [!question] Faded step: finish the computation  
> Compute $\displaystyle\int_{-2}^{2}\Big(2x+\sqrt{4-x^2}\Big)dx$.  
> Steps 1 and 3 are done for you: by linearity this equals $2\int_{-2}^{2}x\,dx+\int_{-2}^{2}\sqrt{4-x^2}\,dx$, and the second piece is $2\pi$ (the same half circle as above).  
> **Your job:** find $\int_{-2}^{2}x\,dx$ by looking at the graph of $y=x$, then combine.

> [!check]- Answer & Why  
> The line $y=x$ on $[-2,2]$ forms two triangles. The one on $[-2,0]$ lies *below* the axis with base 2 and height 2, so it contributes $-\tfrac12\cdot2\cdot2=-2$. The one on $[0,2]$ lies above and contributes $+2$. Net area: $0$.
>
> So the integral is $2(0)+2\pi=2\pi\approx6.28$.
>
> Notice that $x$ has *zero* net area but *positive* total area ($4$). Cancellation is what signed area does, and it is why the $2x$ term vanishes here.

---

#### Misconception repair 1: "the integral of a product is the product of integrals"

**The claim:** $\int fg\,dx = \left(\int f\,dx\right)\left(\int g\,dx\right)$.

**Counterexample.** Take $f(x)=g(x)=x$ on $[0,3]$.

- Left side: $\int_0^3 x\cdot x\,dx=\int_0^3 x^2\,dx=9$.
- Right side: $\left(\int_0^3 x\,dx\right)^2=(4.5)^2=20.25$.

These are not equal, so the claim is false. An even simpler test is $f=g=1$ on $[0,2]$, which gives $2$ versus $2\cdot2=4$.

**Why it fails.** Look at two slices. Product of sums: $(a_1+a_2)(b_1+b_2)=a_1b_1+a_2b_2+\underbrace{a_1b_2+a_2b_1}_{\text{cross terms}}$. The Riemann sum for $fg$ keeps only the matched terms $a_ib_i$. Multiplying the two integrals creates cross terms that pair slice $i$ of $f$ with slice $j$ of $g$. Linearity works because sums *split*. It cannot work for products because products of sums *don't* split.

#### Misconception repair 2: "an integral can't be negative because area is never negative"

**The claim:** since area is positive, $\int_a^b f\,dx\ge0$.

**Counterexample.** $\int_0^2 (x-2)\,dx=-2$. The graph is entirely below the axis, so every slice $f(x_i)\Delta x$ is a negative number, and a sum of negatives is negative.

**The repair.** "Area" in the integral means *signed* area. Geometric area is always positive, but the integral measures net accumulation, and backward motion, outflow, or loss all count as negative.

**Boundary condition:** net area can be $0$ while total area is not. For example, $\int_0^4(x-2)\,dx=0$, but the total area is $4$. If a problem asks for *total* area, split at each sign change and add absolute values:

$$
\text{total}=\left|\int_0^2\right|+\left|\int_2^4\right|.
$$

> [!note] Bridge to Physics and Machine Learning
>
> - **Physics:** signed area is net displacement (velocity), net charge, or net work. A force that opposes motion contributes negative area. Because of the additivity rule, you can compute a trip in legs and add.
> - **Machine learning:** a loss over many training examples is often an *average of per-example pieces*. Linearity (for derivatives now, for integrals today) says the rate of change or accumulation of a sum is the sum of the pieces' rates or accumulations. You can handle each piece separately and add. The "average value" formula is the continuous version of a mean. Later units extend rate-of-change to functions with several inputs, and this same linearity carries over.

---

### Exit Check (Production & Transfer)

> [!question] Exit check 1: causal explanation  
> (a) In your own words, why can $\int_a^b f\,dx$ equal $0$ even though the region between the graph and the axis has positive area?  
> (b) Why does linearity hold for sums but *not* for products? Refer to what happens inside the Riemann sum.

> [!check]- Answer & Why  
> **(a)** Each slice $f(x_i)\Delta x$ carries the sign of $f(x_i)$, because $\Delta x>0$. Slices from regions below the axis are negative and those from regions above are positive. If the negative total equals the positive total, they cancel and the limit is $0$. The *geometric* area ignores signs. The integral does not.
>
> **(b)** The Riemann sum of $f+g$ is $\sum f(x_i)\Delta x+\sum g(x_i)\Delta x$, because a sum of sums can be regrouped. The Riemann sum of $fg$ is $\sum f(x_i)g(x_i)\Delta x$, which keeps only the *matched* slice pairs. The product of the two separate integrals would include cross terms $f(x_i)g(x_j)$ for $i\neq j$ as well, so the two sides are different quantities.

> [!question] Exit check 2: novel application  
> A tank's flow rate is $r(t)=2t-6$ liters per minute for $0\le t\le8$ minutes. A positive rate means filling and a negative rate means draining. The tank starts with $20$ liters.  
> (a) Sketch the graph and find $\int_0^8 r(t)\,dt$ by splitting at the zero of $r$.  
> (b) How much water is in the tank at $t=8$?  
> (c) Find the total liters that moved in or out (filled plus drained).  
> (d) Find the average flow rate over $[0,8]$.  
> (e) Use only the minimum and maximum of $r$ to write bounds for $\int_0^8 r\,dt$, and confirm your answer from (a) satisfies them.

> [!check]- Answer & Why  
> **(a)** The zero is where $2t-6=0$, so $t=3$.
>
> - On $[0,3]$ the line starts at $r(0)=-6$, which is below the axis. The triangle has base 3 and height 6, so its signed area is $-\tfrac12\cdot3\cdot6=-9$.
> - On $[3,8]$ the line rises to $r(8)=10$. The triangle has base 5 and height 10, so its area is $+\tfrac12\cdot5\cdot10=25$.
>
> By additivity, $\int_0^8 r\,dt=-9+25=16$ liters (net).
>
> **(b)** Starting amount plus net accumulation: $20+16=36$ liters.
>
> **(c)** Total moved ignores signs: $|-9|+25=34$ liters. Net (16) and total (34) differ because water drained first and then refilled.
>
> **(d)** $r_{\text{avg}}=\dfrac{16}{8}=2$ liters per minute.
>
> **(e)** The smallest value of $r$ is $m=-6$ (at $t=0$) and the largest is $M=10$ (at $t=8$). The width is $8$, so $-6(8)=-48\le\int_0^8 r\,dt\le10(8)=80$. Since $16$ is between $-48$ and $80$, it is consistent. The bounds are loose, but they are a quick safety net that catches big arithmetic errors.

---

### Retention Anchors

**Core primitives**

| Idea | Statement |
| --- | --- |
| Signed (net) area | Above the axis counts $+$, below counts $-$. Total area uses $\lvert\cdot\rvert$ per region. |
| Swapping limits | $\int_b^a f=-\int_a^b f$, and $\int_a^a f=0$. |
| Additivity | $\int_a^b f=\int_a^c f+\int_c^b f$. |
| Linearity | $\int(f+g)=\int f+\int g$, and $\int cf=c\int f$. |
| Bounds | If $m\le f\le M$ on $[a,b]$, then $m(b-a)\le\int_a^b f\le M(b-a)$. |
| Average value | $f_{\text{avg}}=\dfrac{1}{b-a}\int_a^b f\,dx$, and $m\le f_{\text{avg}}\le M$. |

**Causal edges**

- The sign of a slice follows $f(x_i)$ because $\Delta x>0$, so the integral is signed.
- Reversing direction flips $\Delta x$, so swapping limits flips the sign.
- Slices form a list that can be cut anywhere, so additivity holds.
- Sums split and constants factor out of sums, so linearity holds. Products don't split, so there is no product rule for integrals.
- Each slice is trapped between $m\Delta x$ and $M\Delta x$, so the whole integral is trapped, and dividing by width gives the average value.

**Boundary conditions**

- Linearity covers sums and constant multiples only. $\int fg\neq\int f\cdot\int g$ (e.g. $9\neq20.25$).
- Net area can be $0$ while total area is positive (e.g. $\int_0^4(x-2)\,dx=0$ but total area $=4$).
- The bound formula assumes $m\le f\le M$ on the *entire* interval, and a tighter fit comes from splitting with additivity.
- All properties here assume the integrals exist, which holds for continuous $f$.

**Looking ahead:** the next unit (ch05.it04, The Fundamental Theorem, part 1) asks how fast the net area changes when one edge of the interval moves, which is a direct meeting point of derivatives and integrals.
