## Chapter 14 Synthesis: Trigonometry for Calculus

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Right-triangle ratios: sin = opp/hyp, cos = adj/hyp, tan = opp/adj"]
    B["Similar triangles: each ratio depends on the angle alone"]
    C["Radians: theta = s/r, one number for every circle"]
    D["Unit circle: cos = x, sin = y, any real angle"]
    E["Special triangles: exact sizes from Pythagoras and symmetry"]
    F["Quadrant: decides the sign"]
    G["Reference angle: decides the size"]
    H["Exact value of sin, cos, tan"]
    I["Graphs: u = B(x - C), period, amplitude, midline"]
    J["Pythagorean identity: x^2 + y^2 = 1"]
    K["Angle formulas: difference, sum, double angle"]
    L["Inverse trig: one angle from a fixed range"]
    M["Trig equations: isolate, partner, add periods, trim, check"]
    N["Ready for calculus: radian-based functions you can solve, simplify and graph"]

    A -->|"similar triangles"| B
    B -->|"hypotenuse = 1"| D
    C -->|"walk arc length from (1,0)"| D
    D -->|"reflect across an axis"| E
    D -->|"signs of x and y"| F
    E --> G
    G -->|"size"| H
    F -->|"sign"| H
    D -->|"angle u as the walking point"| I
    D -->|"circle equation"| J
    J -->|"chord length is rotation invariant"| K
    H --> L
    I -->|"periods give every solution"| M
    K -->|"match functions and angles"| M
    L -->|"starting angle plus its partner"| M
    M --> N
    I --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when... | Reach for B when... | Failure mode to avoid |
| --- | --- | --- | --- |
| **A:** Degrees vs **B:** Radians | **A:** You are reading a protractor or an everyday angle. | **B:** You use $s=r\theta$, graph trig functions, or work toward calculus. | Reading $\pi$ rad as $3.14^\circ$ (it is $180^\circ$). Leaving the calculator in the wrong mode. |
| **A:** Triangle ratios vs **B:** Unit-circle coordinates | **A:** The figure is a right triangle, the angle is acute, and you know a side. | **B:** The angle is negative, larger than $\frac{\pi}{2}$, or appears in a graph. | Saying sine exists only for acute angles. Looking for an "opposite side" at $200^\circ$. |
| **A:** Reference angle vs **B:** Quadrant | **A:** You need the size (the exact value of the ratio). | **B:** You need the sign (left means $x<0$, down means $y<0$). | Using only one of them: the right size with the wrong sign, or the right sign with the wrong size. |
| **A:** Period ($\frac{2\pi}{B}$) vs **B:** Phase shift ($C$) | **A:** You ask how wide one cycle is. | **B:** You ask where the cycle starts, after factoring to $B(x-C)$. | Saying $\sin(2x)$ has double the period (it is $\pi$). Reading $\sin(2x-\pi)$ as a shift of $\pi$ (it is $\frac{\pi}{2}$). |
| **A:** Inside changes ($B$, $C$) vs **B:** Outside changes ($A$, $D$) | **A:** You are moving or speeding up the point on the circle. | **B:** You are stretching or lifting the height afterward. | Mixing them up, e.g. thinking $D$ changes the period or $B$ changes the amplitude. |
| **A:** Identity vs **B:** Equation | **A:** The claim is true wherever both sides are defined. Prove it by transforming one side, or both sides separately. | **B:** The claim is true only for some angles. Solve it. | Starting a proof by assuming the equation. Trying to "solve" an identity. |
| **A:** $\sin^{-1}x$ vs **B:** $\frac{1}{\sin x}$ vs **C:** $\sin^2 x$ | **A:** You need an angle from a ratio. **B:** You need cosecant. **C:** You need $(\sin x)^2$. |  | Treating the $-1$ as a reciprocal. Reading $\sin^2x$ as $\sin(\sin x)$. |
| **A:** Calculator value vs **B:** Full solution set | **A:** You need a starting angle, which is one angle from a fixed range. | **B:** The question says "solve", so you need the partner and every period inside the interval. | Stopping at the calculator's single answer. |
| **A:** Sine/cosine period $2\pi$ vs **B:** Tangent period $\pi$ | **A:** You add $2\pi$ to find more solutions of sine and cosine equations. | **B:** You add $\pi$ for tangent equations. | Using $2\pi$ for tangent and missing half the solutions. |
| **A:** Exact value vs **B:** Decimal value | **A:** The reference angle is $\frac{\pi}{6}$, $\frac{\pi}{4}$ or $\frac{\pi}{3}$, or the angle is on an axis. | **B:** Any other angle. | Hunting for a "nice" exact value that does not exist. |

### Interleaved Practice Set

> [!question] **Problem 1**  
> The angle $\theta=\frac{7\pi}{6}$ is given in radians.  
> (a) Convert it to degrees.  
> (b) Name its quadrant and its reference angle.  
> (c) Give the exact values of $\sin\theta$, $\cos\theta$ and $\tan\theta$.  
> (d) Confirm your sine and cosine with an identity.

> [!check]- Answer & Why  
> (a) $\frac{7\pi}{6}\cdot\frac{180^\circ}{\pi}=210^\circ$.
>
> (b) $210^\circ$ is between $180^\circ$ and $270^\circ$, so the point is in Quadrant III. The reference angle is $\frac{7\pi}{6}-\pi=\frac{\pi}{6}$.
>
> (c) The reference angle $\frac{\pi}{6}$ gives sizes $\frac12$ (sine) and $\frac{\sqrt3}{2}$ (cosine). Quadrant III has $x<0$ and $y<0$, so both are negative:  
> $\sin\theta=-\frac12$ and $\cos\theta=-\frac{\sqrt3}{2}$.  
> Tangent is sine over cosine, so the negatives cancel: $\tan\theta=\frac{1/2}{\sqrt3/2}=\frac{1}{\sqrt3}=\frac{\sqrt3}{3}$. This is positive, matching "tangent is positive in Quadrants I and III."
>
> (d) $\left(-\frac12\right)^2+\left(-\frac{\sqrt3}{2}\right)^2=\frac14+\frac34=1$ ✓.
>
> **Why:** Size comes from the reference angle and sign comes from the quadrant. The circle identity gives a quick check that the sizes are right.

> [!question] **Problem 2**  
> Consider $y=3\sin\left(2\left(x-\frac{\pi}{4}\right)\right)+1$.  
> (a) Find the amplitude, period, midline and phase shift.  
> (b) List the five key points of one period, starting at $x=\frac{\pi}{4}$.  
> (c) In that one period, $\left[\frac{\pi}{4},\frac{5\pi}{4}\right)$, find every $x$ where $y=\frac52$.

> [!check]- Answer & Why  
> (a) Amplitude $3$, midline $y=1$, period $\frac{2\pi}{2}=\pi$, phase shift $\frac{\pi}{4}$ (the expression is already factored).
>
> (b) Key points are spaced a quarter period ($\frac{\pi}{4}$) apart:  
> $\left(\frac{\pi}{4},1\right)$, $\left(\frac{\pi}{2},4\right)$, $\left(\frac{3\pi}{4},1\right)$, $\left(\pi,-2\right)$, $\left(\frac{5\pi}{4},1\right)$.
>
> (c) Set $3\sin u+1=\frac52$ with $u=2\left(x-\frac{\pi}{4}\right)$. Then $\sin u=\frac12$. One period of $x$ means $u$ runs over $[0,2\pi)$. The starting angle is $u=\frac{\pi}{6}$, and the sine partner is $\pi-\frac{\pi}{6}=\frac{5\pi}{6}$.  
> Solving $x=\frac{\pi}{4}+\frac{u}{2}$:  
> $x=\frac{\pi}{4}+\frac{\pi}{12}=\frac{\pi}{3}$ and $x=\frac{\pi}{4}+\frac{5\pi}{12}=\frac{2\pi}{3}$.  
> Both lie in the interval ✓.
>
> **Why:** The inside $B(x-C)$ is the circle angle $u$, so you solve for $u$ first, then convert back to $x$. The sine partner $\pi-\alpha$ gives the second solution.

> [!question] **Problem 3**  
> A right triangle has an acute angle $\theta$ with opposite side $3$ and hypotenuse $5$.  
> (a) Find $\cos\theta$ in two ways: from the triangle, and from an identity.  
> (b) Find $\sin2\theta$ and $\cos2\theta$.  
> (c) A classmate says $\sin2\theta=2\sin\theta=\frac65$. Explain why this cannot be right.

> [!check]- Answer & Why  
> (a) Triangle: the adjacent side is $\sqrt{5^2-3^2}=4$, so $\cos\theta=\frac45$.  
> Identity: $\cos^2\theta=1-\sin^2\theta=1-\frac{9}{25}=\frac{16}{25}$. The square root gives $|\cos\theta|=\frac45$, and $\theta$ is acute (Quadrant I), so $\cos\theta=+\frac45$.
>
> (b) $\sin2\theta=2\sin\theta\cos\theta=2\cdot\frac35\cdot\frac45=\frac{24}{25}$.  
> $\cos2\theta=\cos^2\theta-\sin^2\theta=\frac{16}{25}-\frac{9}{25}=\frac{7}{25}$.  
> Check: $\left(\frac{24}{25}\right)^2+\left(\frac{7}{25}\right)^2=\frac{576+49}{625}=1$ ✓.
>
> (c) $\frac65>1$, but a sine value can never exceed $1$ (it is a $y$-coordinate on the unit circle). Also, $2\theta$ is a different angle, so $\sin2\theta\ne2\sin\theta$ in general.
>
> **Why:** The triangle and the identity agree, and the square root only gives the size, so the quadrant supplies the sign. Double-angle formulas replace the tempting "pull out the 2" mistake.

> [!question] **Problem 4**  
> Solve $2\sin^2x+\cos x=2$ for $0\le x<2\pi$. Give exact answers.

> [!check]- Answer & Why  
> The equation mixes sine and cosine, so use $\sin^2x=1-\cos^2x$:  
> $2(1-\cos^2x)+\cos x=2$, which simplifies to $-2\cos^2x+\cos x=0$, or $\cos x\,(1-2\cos x)=0$.  
> (Factor instead of dividing by $\cos x$, because $\cos x$ could be $0$.)
>
> Case 1: $\cos x=0$, so $x=\frac{\pi}{2}$ and $x=\frac{3\pi}{2}$ (axis angles).  
> Case 2: $\cos x=\frac12$. The starting angle is $\frac{\pi}{3}$ and the cosine partner is $-\frac{\pi}{3}$, which is $\frac{5\pi}{3}$ after adding $2\pi$.
>
> Solutions: $x=\frac{\pi}{3},\ \frac{\pi}{2},\ \frac{3\pi}{2},\ \frac{5\pi}{3}$.  
> Check $x=\frac{\pi}{3}$: $2\cdot\frac34+\frac12=2$ ✓. Check $x=\frac{\pi}{2}$: $2\cdot1+0=2$ ✓.
>
> **Why:** An identity matches the functions, factoring (not dividing) keeps the $\cos x=0$ solutions, and partners plus periods fill in the rest.

### Novel Transfer Challenge

> [!question] **The Ferris Wheel**  
> A Ferris wheel has radius $10$ m, and its center is $12$ m above the ground. It makes one full turn every $8$ minutes, counterclockwise. A rider boards at the lowest point at time $t=0$ (minutes).  
> (a) Write a formula for the rider's height $h(t)$ in the form $h(t)=D-A\cos(Bt)$ and identify $A$, $B$ and $D$.  
> (b) Find the height at $t=1$ in exact form.  
> (c) When, during the first turn $0\le t<8$, is the rider exactly $17$ m high?  
> (d) How far has the rider traveled along the rim after $2$ minutes?

> [!check]- Answer & Why  
> (a) The midline is the center height, so $D=12$. The amplitude is the radius, so $A=10$. One turn takes $8$ minutes, so the period is $8=\frac{2\pi}{B}$ and $B=\frac{\pi}{4}$. At $t=0$ the rider should be at the bottom: $h(0)=12-10\cos0=2$ m ✓ (the minimum height, $12-10$). So  
> $h(t)=12-10\cos\left(\frac{\pi t}{4}\right)$.
>
> (b) $h(1)=12-10\cos\frac{\pi}{4}=12-10\cdot\frac{\sqrt2}{2}=12-5\sqrt2\approx4.93$ m. (The decimal is an approximation; the exact form is $12-5\sqrt2$.)
>
> (c) Set $12-10\cos\left(\frac{\pi t}{4}\right)=17$, so $\cos\left(\frac{\pi t}{4}\right)=-\frac12$. The starting angle is $\frac{2\pi}{3}$ and the cosine partner is $-\frac{2\pi}{3}$, which is $\frac{4\pi}{3}$ after adding $2\pi$. Over one turn, $\frac{\pi t}{4}$ runs over $[0,2\pi)$, so both are valid:  
> $\frac{\pi t}{4}=\frac{2\pi}{3}\Rightarrow t=\frac83\approx2.67$ min, and $\frac{\pi t}{4}=\frac{4\pi}{3}\Rightarrow t=\frac{16}{3}\approx5.33$ min.  
> These are one on the way up and one on the way down, which matches a rider passing $17$ m twice per turn.
>
> (d) After $2$ minutes the angle turned is $\frac{\pi\cdot2}{4}=\frac{\pi}{2}$ radians. Arc length is $s=r\theta=10\cdot\frac{\pi}{2}=5\pi\approx15.7$ m. This is a quarter of the circumference, which fits $2$ minutes out of $8$.
>
> **Why:** The wheel is a circle of radius $r$ (so heights scale by $10$), the graph parameters come straight from amplitude, midline and period, the equation needs a starting angle plus its partner, and $s=r\theta$ only works because the angle is in radians.
