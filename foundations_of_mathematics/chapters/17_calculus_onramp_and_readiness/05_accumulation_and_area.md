## Accumulation and Area

### Advance Organizer

**Where this fits.** In the last units you measured how fast a quantity changes (slopes and derivatives). This unit runs the other way. It asks how much has built up when you know the rate. The picture that answers it is the area under a graph.

**Quick refreshers.**

- *Limits as approach (ch17.it02):* a limit is the single number a quantity gets closer and closer to as its input approaches a target.
- *Arithmetic series (ch15.it03):* the pairing argument gives $1+2+\dots+n=\frac{n(n+1)}{2}$.
- *Area formulas (ch10.it03):* a rectangle has area width × height, a triangle $\tfrac12 bh$, and a trapezoid uses the average of its two parallel sides.

**What is new.** Three ideas, in this order:

1. **Rectangle sum:** an estimate of an area built by adding up the areas of thin rectangles.
2. **Refinement:** redoing the estimate with more, thinner rectangles.
3. **Area as a limit:** the exact area is the number the refined estimates approach.

**Problem solved.** Curved regions have no area formula from rectangles and triangles. Rectangle sums give a way to measure them, and in the limit the answer is exact.

> [!question] Entry Prediction  
> A car's speed (in m/s) equals the clock time $t$ (in s) for $0\le t\le 2$, so it speeds up steadily from 0 to 2 m/s. You estimate the distance by splitting the 2 seconds into four half-second steps. In each step you pretend the speed stays at its value at the **start** of that step. Will your estimate be too high, too low, or exact? What is the true distance?
>
> > [!check]- Answer & Why  
> > **Too low.** The car is always speeding up, so its real speed during each step is at least its starting speed. Pretending otherwise leaves out some distance. The estimate is $0.5\,(0+0.5+1+1.5)=1.5$ m. The true distance is the area of the triangle under the line $v=t$ from $t=0$ to $t=2$. That area is $\tfrac12\cdot 2\cdot 2=2$ m.

### Intuition to Formalism (Concreteness Fading)

**Step 1: Concrete.** At a constant speed, distance = speed × time. On a speed-versus-time graph that product is the area of a rectangle: height is speed, width is time. Accumulated distance is therefore an area.

When speed changes, no single rectangle fits. So use several thin ones, each holding the speed fixed for a short time.

| Step (s) | Speed at start | Distance (start speed) | Speed at end | Distance (end speed) |
| --- | --- | --- | --- | --- |
| 0 to 0.5 | 0 | 0 | 0.5 | 0.25 |
| 0.5 to 1 | 0.5 | 0.25 | 1 | 0.5 |
| 1 to 1.5 | 1 | 0.5 | 1.5 | 0.75 |
| 1.5 to 2 | 1.5 | 0.75 | 2 | 1 |
| **Total** |  | **1.5** |  | **2.5** |

The start-speed total is too low (1.5) and the end-speed total is too high (2.5). The true value, 2, lies between them.

**Step 2: Representational.** Here are both estimates drawn on the graph of $f(x)=x$ on $[0,2]$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Left-endpoint and right-endpoint rectangle sums for f(x)=x on [0,2] with four rectangles</title>  
<g stroke="currentColor" fill="none">  
<line x1="40" y1="220" x2="230" y2="220" /><line x1="40" y1="30" x2="40" y2="220" />  
<line x1="40" y1="220" x2="220" y2="40" stroke-width="2" />  
<rect x="85" y="175" width="45" height="45" fill="currentColor" fill-opacity="0.2" />  
<rect x="130" y="130" width="45" height="90" fill="currentColor" fill-opacity="0.2" />  
<rect x="175" y="85" width="45" height="135" fill="currentColor" fill-opacity="0.2" />  
<line x1="290" y1="220" x2="480" y2="220" /><line x1="290" y1="30" x2="290" y2="220" />  
<line x1="290" y1="220" x2="470" y2="40" stroke-width="2" />  
<rect x="290" y="175" width="45" height="45" fill="currentColor" fill-opacity="0.2" />  
<rect x="335" y="130" width="45" height="90" fill="currentColor" fill-opacity="0.2" />  
<rect x="380" y="85" width="45" height="135" fill="currentColor" fill-opacity="0.2" />  
<rect x="425" y="40" width="45" height="180" fill="currentColor" fill-opacity="0.2" />  
</g>  
<g fill="currentColor">  
<text x="36" y="236">0</text><text x="216" y="236">2</text><text x="22" y="44">2</text>  
<text x="286" y="236">0</text><text x="466" y="236">2</text><text x="272" y="44">2</text>  
<text x="40" y="258">Left endpoints: sum = 1.5 (under)</text>  
<text x="290" y="258">Right endpoints: sum = 2.5 (over)</text>  
</g>  
</svg>

Each rectangle's height comes from the graph at one **endpoint** (an edge of its strip). Left endpoints put the height at the strip's left edge. Right endpoints put it at the right edge. In the left panel every rectangle sits under the line, which is why that sum is too low. In the right panel every rectangle pokes above it.

### Intuition to Formalism, continued: the abstract rule

**Step 3: Abstract.** Take a function $f$ with $f(x)\ge 0$ on an interval $[a,b]$. This unit stays with non-negative functions. Split the interval into $n$ strips of equal width

$$
\Delta x=\frac{b-a}{n},
$$

where $\Delta x$ is read "the width of one strip". The strip edges are $x_i=a+i\,\Delta x$ for $i=0,1,\dots,n$. Each rectangle has area height × width, and the **rectangle sum** adds those areas using sigma notation, with index $i$ and bounds $1$ to $n$:

$$
\text{Left sum: } L_n=\sum_{i=1}^{n} f(x_{i-1})\,\Delta x \qquad \text{Right sum: } R_n=\sum_{i=1}^{n} f(x_i)\,\Delta x
$$

**Worked Example: the right sum for $f(x)=x$ on $[0,2]$, for any $n$.**

1. $\Delta x=\frac{2-0}{n}=\frac2n$. *Reason: the formula for strip width.*
2. $x_i=0+i\cdot\frac2n=\frac{2i}{n}$. *Reason: the $i$-th right edge sits $i$ strips from $a=0$.*
3. $R_n=\sum_{i=1}^{n}\frac{2i}{n}\cdot\frac2n$. *Reason: height $f(x_i)=x_i$, times width.*
4. $R_n=\frac{4}{n^2}\sum_{i=1}^{n} i$. *Reason: $\frac4{n^2}$ does not depend on $i$, so linearity of sums lets it move outside.*
5. $R_n=\frac{4}{n^2}\cdot\frac{n(n+1)}{2}$. *Reason: the pairing argument for $1+2+\dots+n$.*
6. $R_n=\frac{2(n+1)}{n}=2+\frac2n$. *Reason: cancel one $n$, then split the fraction.*

The same steps with left edges $x_{i-1}=\frac{2(i-1)}{n}$ give $L_n=2-\frac2n$. Check $n=4$: $R_4=2+0.5=2.5$ and $L_4=2-0.5=1.5$, matching the table.

> [!question] Faded Example 1  
> Fill in the blanks for $f(x)=x^2$ on $[0,1]$ with $n=4$ right-endpoint rectangles. First $\Delta x=\_\_\_$. Then $R_4=\sum_{i=1}^{4}\big(\_\_\_\big)^2\cdot\_\_\_$. Evaluate it. Before you compute, predict whether it is above or below the true area.
>
> > [!check]- Answer & Why  
> > $\Delta x=\frac14$, and the right edges are $\frac i4$, so $R_4=\sum_{i=1}^{4}\left(\frac i4\right)^2\cdot\frac14=\frac14\cdot\frac{1+4+9+16}{16}=\frac{30}{64}=0.46875$. The function $x^2$ is increasing on $[0,1]$, so the right edge is always the tallest point in its strip. Every rectangle covers its strip and more, so the sum is an **over**-estimate.

> [!question] Faded Example 2  
> Use the pattern $L_n=2-\frac2n$ to find $L_8$ for $f(x)=x$ on $[0,2]$. Then say what happens to $L_n$ as $n$ grows without bound.
>
> > [!check]- Answer & Why  
> > $L_8=2-\frac28=1.75$. As $n$ grows, $\frac2n$ approaches $0$, so $L_n$ approaches $2$. That is exactly the triangle's area, $\tfrac12\cdot2\cdot2$.

### First-Principles Mechanism & Misconceptions

**Why does refinement work?** Compare the left and right sums for an increasing function. They use the same list of heights $f(x_0),f(x_1),\dots,f(x_n)$ shifted by one place. The left sum uses all of them except the last, $f(x_n)$. The right sum uses all of them except the first, $f(x_0)$. Subtract and everything in the middle cancels:

$$
R_n-L_n=\big[f(b)-f(a)\big]\,\Delta x .
$$

The gap between the over-estimate and the under-estimate is one thin sliver. For $f(x)=x$ on $[0,2]$, this gives $2\cdot\frac2n=\frac4n$, which agrees with $(2+\frac2n)-(2-\frac2n)$.

```mermaid
flowchart LR
  A["More rectangles: n grows"] --> B["Strip width Δx shrinks"]
  B --> C["Gap R_n − L_n = Δx · (f(b) − f(a)) shrinks"]
  C --> D["Under-estimate and over-estimate squeeze together"]
  D --> E["One number remains: the area"]
```

Here is the same squeeze on $f(x)=x^2$, $[0,1]$. For this function $L_n=\frac{(n-1)(2n-1)}{6n^2}$ and $R_n=\frac{(n+1)(2n+1)}{6n^2}$. These come from the sum-of-squares identity $\sum i^2=\frac{n(n+1)(2n+1)}{6}$, which can be proved by induction.

| $n$ | $L_n$ (under) | $R_n$ (over) | Gap $=\frac1n$ |
| --- | --- | --- | --- |
| 2 | 0.125 | 0.625 | 0.5 |
| 4 | 0.21875 | 0.46875 | 0.25 |
| 10 | 0.285 | 0.385 | 0.1 |
| 100 | 0.32835 | 0.33835 | 0.01 |

Both columns close in on $\tfrac13\approx0.3333$. Rewriting $R_n=\frac13+\frac1{2n}+\frac1{6n^2}$ and $L_n=\frac13-\frac1{2n}+\frac1{6n^2}$ shows why: the extra terms vanish as $n$ grows. By the limit idea you already know, the area is $\lim_{n\to\infty}R_n=\lim_{n\to\infty}L_n=\tfrac13$.

**Misconception: "Area under a curve can only ever be approximate."**

*Predict.* Notice that $R_n=2+\frac2n$ is never exactly $2$ for any whole number $n$. It is tempting to conclude the true area can never be pinned down.

*Refute.* Every individual rectangle sum is an approximation. The **area** is not a rectangle sum. It is the number all the sums approach. For $f(x)=x$ on $[0,2]$ that number is exactly $2$, matching the triangle formula. A limit is an exact value, not a rough one. Your circle-area formula $\pi r^2$ has the same character, since curved boundaries are handled by exactly this kind of approach.

*Repair.* Replace "area is approximate" with: **each sum is an estimate, and the area is the exact limit of the estimates as the strips get thinner.** Such a limit is guaranteed to exist for continuous functions, and we rely on that here.

**Boundary conditions.** The over/under rule needs $f$ to be steadily rising or steadily falling on the interval. We also assume $f\ge0$, so that heights are non-negative and the sum measures area.

### Contrasting Cases

| Case | Function on interval | Left sum | Right sum | True area |
| --- | --- | --- | --- | --- |
| A (rising) | $x^2$ on $[0,1]$ | under | over | $\tfrac13$ |
| B (falling) | $2-x$ on $[0,2]$ | over: $2+\frac2n$ | under: $2-\frac2n$ | $2$ |
| C (flat) | $3$ on $[0,2]$ | $6$ | $6$ | $6$ (exact for every $n$) |
| **Non-example** | $x(2-x)$ on $[0,2]$ | $1.25$ ($n=4$) | $1.25$ ($n=4$) | $\tfrac43\approx1.333$ |

**What the cases show.**

- **A versus B:** the same method gives opposite labels. For a rising function the left sum is the under-estimate. For a falling function it is the over-estimate, because the tallest point in each strip moves to the other edge. Decide the label from the direction the graph is heading, not from the word "left."
- **C:** a constant function has no sliver, since $f(b)-f(a)=0$. The sum is exact immediately.
- **The non-example:** $x(2-x)$ rises to a peak at $x=1$ and then falls. With $n=4$ the heights at the edges are $0,\,0.75,\,1,\,0.75,\,0$. Both sums come to $1.25$, and both are under the true area. The peak lies at a strip edge, so neither endpoint rule catches it. The area $\tfrac43$ comes from the standard result that a parabola segment fills $\tfrac23$ of its bounding rectangle, $\tfrac23\cdot(2\cdot1)$. The rule "left = under, right = over" belongs only to functions that rise the whole way.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why, for a rising function, the gap $R_n-L_n$ becomes $\big[f(b)-f(a)\big]\Delta x$ and why that forces the estimates toward one number.
>
> > [!check]- Answer & Why  
> > $R_n$ and $L_n$ use the same heights except that $R_n$ includes $f(b)$ and leaves out $f(a)$, while $L_n$ does the reverse. Everything else cancels, so the gap is one rectangle's worth, $[f(b)-f(a)]\Delta x$. Since $f(b)-f(a)$ is a fixed number and $\Delta x=\frac{b-a}{n}\to0$, the gap shrinks to $0$. The area lies between the two sums, so it is squeezed to a single value.

> [!question] 2. Discrimination  
> Take $f(x)=\frac1x$ on $[1,3]$ with $n=2$ and **right** endpoints. Write the sum in sigma notation, evaluate it, and say whether it is an over- or under-estimate. The true area is $\ln 3\approx1.099$.
>
> > [!check]- Answer & Why  
> > $\Delta x=1$, so $R_2=\sum_{i=1}^{2}f(1+i)\cdot1=\frac12+\frac13=\frac56\approx0.833$. The function $\frac1x$ is falling, so the right edge of each strip is its lowest point. Each rectangle sits under the curve, so the sum is an **under**-estimate, and $0.833<1.099$ agrees.

> [!question] 3. Novel transfer  
> Predict whether the **left** sum for $f(x)=6-2x$ on $[0,3]$ is an over- or under-estimate. Then find $L_n$ in closed form and its limit. (Hint: $x_{i-1}=\frac{3(i-1)}{n}$ and $\sum_{i=1}^{n}(i-1)=\frac{n(n-1)}2$.)
>
> > [!check]- Answer & Why  
> > The function is falling and the left edge is the tall edge, so $L_n$ is an **over**-estimate. Here $\Delta x=\frac3n$, so $L_n=\sum_{i=1}^{n}\Big(6-\frac{6(i-1)}n\Big)\frac3n=18-\frac{18}{n^2}\cdot\frac{n(n-1)}2=18-\frac{9(n-1)}{n}=9+\frac9n$. This is always above $9$, which is consistent with an over-estimate. As $n\to\infty$, $L_n\to9$. The region is a triangle with base 3 and height 6, so $\tfrac12\cdot3\cdot6=9$ confirms it.

> [!question] 4. Spiral link (area formulas and sigma notation)  
> The region under $f(x)=x+1$ on $[0,3]$ is a trapezoid. Use the area formula from ch10.it03 to predict the limit of the right sums. Then confirm it by simplifying $R_n=\sum_{i=1}^{n}\big(\tfrac{3i}{n}+1\big)\tfrac3n$ with linearity of sums.
>
> > [!check]- Answer & Why  
> > The parallel sides have lengths $f(0)=1$ and $f(3)=4$, and the width is $3$. So the area is $\frac{1+4}{2}\cdot3=7.5$. Linearity lets you split the sum and pull out the constants: $R_n=\frac9{n^2}\sum i+\frac3n\sum 1=\frac9{n^2}\cdot\frac{n(n+1)}2+\frac3n\cdot n=\frac{9(n+1)}{2n}+3=7.5+\frac{4.5}n$. As $n\to\infty$ this approaches $7.5$. The two routes agree because the limit gives the exact area.

### Retention Anchors

- **Rectangle sum:** $\sum_{i=1}^{n}f(x_i)\,\Delta x$ with $\Delta x=\frac{b-a}{n}$ (right edges) or $x_{i-1}$ (left edges). Height × width, added up.
- **Over or under:** for a rising function, left is under and right is over. For a falling function the labels swap. A function that rises and then falls breaks the rule.
- **Refinement shrinks the gap:** $R_n-L_n=[f(b)-f(a)]\Delta x\to0$ as $n\to\infty$.
- **Area as a limit:** the area is the exact number the sums approach, and it is not any one sum.
- **Refuted misconception:** "Area under a curve can only be approximate" is false. Each sum is an estimate, and the limit is exact.
- **Cross-check:** when the region is a triangle, trapezoid, or rectangle, the limit must match the geometry formula.
